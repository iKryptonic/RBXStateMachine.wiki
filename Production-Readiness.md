# Production Readiness

Checklists, threat models, observability hooks, capacity math, and graceful shutdown patterns for running RBXStateMachine in a live game.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This guidance reflects the current implementation in `FSM/Orchestrator/init.luau`, `NetworkManager.luau`, `Scheduler/init.luau`, `Settings.luau`, and `PersistenceManager/init.luau`.

---

## 🎯 Overview

A framework that passes local tests can still fail in production from untrusted client input, DataStore throttling, unbounded memory growth, or ungraceful shutdown. This page covers each risk area with concrete countermeasures and configuration guidance.

---

## 🔒 Network / Security

### What is and is not permission-checked

- **Scheduler remote actions** are admin-gated via `Scheduler:CheckAdmin(player)` — only admins can trigger scheduler control commands through the ServiceManager panel.
- **Entity commands** via `Orchestrator.RegisterEntityCommandCallback` + client `ServerCommandEntity` are **not** permission-checked by the framework. Every registered handler receives raw `Player` and payload.
- **Server requests** via `OrchestratorFunction` / `OrchestratorEvent` route to your `RegisterServerRequestCallback` handlers with no built-in rate limiting.

### Security Checklist

- [ ] Every `RegisterEntityCommandCallback` handler validates `Player` (identity, ownership, proximity, or team) before mutating any entity.
- [ ] Every `RegisterServerRequestCallback` handler validates argument types and value ranges.
- [ ] No schema field is marked `Replicate = true` unless the client legitimately needs to read it.
- [ ] `Settings.ServiceManager.Enabled = false` in production (see [ServiceManager](#-servicemanager)).
- [ ] Long-lived locks always have a `pcall`-guarded release path (no permanent lock on crash).

### Threat Model

| Threat | Vector | Countermeasure |
| :--- | :--- | :--- |
| **Untrusted client commands** | `EntityCommandEvent:FireServer` with arbitrary `entityId` / `command` / payload | Validate entity ownership in every command handler; reject unknown entity IDs |
| **Replay attacks** | Client fires the same command repeatedly to trigger duplicate side effects | Track command nonces or rate-limit per player in your handler |
| **Schema poisoning** | Client sends `EntityUpdateEvent` — impossible: the event is **server → client** only | By design safe; clients cannot fire `EntityUpdateEvent` |
| **Lock starvation** | A crashed handler holds `AcquireLock` indefinitely | Wrap all locked code in `pcall`; always call `ReleaseLock` in error path |
| **EventBus abuse** | Client calls `FireEventBus` — impossible: `FireEventBus` is server-only API | `FireEventBus` is not exposed via any remote; EventBus is internal to the server process |
| **`OrchestratorFunction` DoS** | Clients spam `InvokeServer` with expensive sync requests | Your `RegisterServerRequestCallback` handlers should be fast or hand off to async; add per-player debounce |

---

## 💾 Persistence

### Checklist

- [ ] Only entities that must survive server restarts use `Persistent = true` in `CreateEntity`.
- [ ] `Settings.DataStore.PersistenceEnabled = true` is set (default: `true`).
- [ ] `Settings.DataStore.DataStoreName` is set to a stable, version-controlled name.
- [ ] `Settings.DataStore.KeyPrefix` is scoped by feature (e.g., `"Entity_v2"`) to allow safe key migrations.
- [ ] All schema fields that should be saved are marked `Persist = true`.
- [ ] `EntityPersistence` controller is constructed with a DataStore reference that has `GetAsync`, `SetAsync`, `UpdateAsync`, `RemoveAsync`.
- [ ] Save-on-leave is implemented via `game:BindToClose` (see [Graceful Shutdown](#-graceful-shutdown)).

### Code Snippet: Persistent Entity Creation

```lua
local entity = Orchestrator.CreateEntity({
    EntityClass = "PlayerInventory",
    EntityId    = "inventory_" .. player.UserId,
    Persistent  = true,
    PersistenceKey = tostring(player.UserId),
    Context     = { Player = player }
})
-- PersistenceManager.LoadState is called automatically inside CreateEntity
-- when Persistent=true and PersistenceEnabled=true
```

> [!NOTE]
> `PersistenceManager` lazy-loads the `DataStoreSystem` entity on first `LoadState`/`SaveState` call. If the `DataStoreSystem` entity is not found in the Registry, operations become silent no-ops and a `WARN` is logged.

---

## ⏱️ Scheduler

### Checklist

- [ ] `shared.FSM.Scheduler:Start()` is called after `RegisterComponents()` if any tasks are scheduled.
- [ ] `Settings.Scheduler.FrameBudget` is tuned for your server tick rate (default `0.015` = 15 ms at 60 fps = 90% budget; leave headroom for Roblox internals).
- [ ] Tasks that must not be skipped use `Priority = 1` (runs every frame).
- [ ] Background cleanup tasks use `Priority ≥ 3` to yield time to higher-priority work.
- [ ] Task names are unique — duplicate names cause `Deschedule` to remove the wrong task.
- [ ] Recurring tasks (`IsRecurringTask = true`) have a `Delay` > 0 to prevent tight loops.
- [ ] `PrunePool` is called periodically if TaskPool grows beyond 100 entries (auto-triggered in `ExecuteTask`).

### Capacity Planning: Scheduler Load Math

The Scheduler processes tasks until `FrameBudget` is exhausted per event per frame.

```
Sustainable task load = FrameBudget / avg_task_runtime

Example (at 60 fps, FrameBudget = 0.015s):
  avg_task_runtime = 0.0001s (0.1 ms)
  → max ~150 tasks per Heartbeat frame

At Priority = 2 (runs every other frame):
  → effective capacity doubles to ~300 logical tasks
```

> [!CAUTION]
> If `avg_task_runtime * active_task_count > FrameBudget`, the Scheduler will never drain its heap and lag will compound across frames. Profile task runtimes with `GetTask(name).FrameTime` before deploying high-frequency tasks.

### Code Snippet: Scheduled Background Job

```lua
shared.FSM.Scheduler:Schedule({
    TaskName         = "DataStoreAccessReset",
    Priority         = 5,          -- Low priority; background work
    Event            = "Heartbeat",
    IsRecurringTask  = true,
    TaskExecutionDelay = 60,       -- Run every ~60 seconds
    TaskAction       = function()
        -- Reset rate-limit counters, flush write queue, etc.
    end
})
```

---

## 🧩 ServiceManager

The `ServiceManager` is a **development-time** panel for inspecting entities, FSMs, scheduler tasks, logs, and performance metrics. It is **not** a production monitoring solution.

### Checklist

- [ ] `Settings.ServiceManager.Enabled = false` in production builds.
- [ ] If enabled in staging, restrict access via `Scheduler:CheckAdmin(player)` — by default any player can open the panel.
- [ ] Do not depend on `ServiceManager` pages being present at runtime in production code.

### How to Disable

In `FSM/Orchestrator/Core/Settings.luau`:

```lua
ServiceManager = {
    Enabled = false  -- Prevents ServiceManager initialization entirely
}
```

When disabled, `Orchestrator:RegisterComponents()` skips `ServiceManager` setup entirely (conditional check at line ~232 of `Orchestrator/init.luau`).

---

## 📊 Observability

### Log Retention

Each `Logger` instance holds a **circular buffer of 500 entries** (`Logger` history capacity). Entries beyond 500 are evicted FIFO. For persistent log retention, forward `ERROR`-level lines to an external sink (see [Best Practices — Observability](Best-Practices#-pattern-observability-via-logger--signal-hooks)).

### ServiceManager Performance Page

When `ServiceManager.Enabled = true`, the Performance page shows:
- Server tick rate and task queue depth
- Per-task `FrameTime` statistics
- FSM state distribution across all active machines

Use this during load testing on a private server, not in production.

### Custom Telemetry via Signal

Subscribe to framework signals for lightweight, zero-dependency telemetry:

```lua
-- Track entity replication latency
local entity = Orchestrator.GetEntity(entityId)
-- (no built-in signal for replication; instrument UpdateEntity call-sites instead)

-- Track FSM churn rate
local fsm = Orchestrator.CreateStateMachine({ ... })
fsm.StateChanged:Connect(function(from, to)
    Metrics:Increment("fsm.transition", { from = from, to = to })
end)
fsm.Failed:Connect(function(reason)
    Metrics:Increment("fsm.failure", { reason = reason })
end)
```

### Replication Bandwidth Budget

Each `UpdateEntity()` call fires `EntityUpdateEvent:FireAllClients(entityId, changes)`. Estimate per-entity bandwidth:

```
bytes_per_packet ≈ 8 (entityId) + sum(field_sizes) + 4 (_v version stamp)

At 60 updates/s with 10 replicated fields (avg 8 bytes each):
  ≈ 60 * (8 + 80 + 4) = 60 * 92 = 5,520 bytes/s per entity
  × 50 entities = ~270 KB/s server → all clients

Countermeasures:
  - Only mark essential fields Replicate = true
  - Use Batch Commit (one UpdateEntity per tick, not per mutation)
  - Increase state machine tick interval via Priority > 1
```

---

## 🚦 Graceful Shutdown

### Checklist

- [ ] `game:BindToClose` saves all persistent entities before server shuts down.
- [ ] `Orchestrator.CancelAll()` is called to terminate all running FSMs cleanly.
- [ ] `Orchestrator.DeleteAllEntities()` is called after `CancelAll()` to run all entity `OnCleanup` hooks.
- [ ] `BindToClose` handler completes within Roblox's shutdown window (~30 seconds).

### Code Snippet: Save-on-Leave + Shutdown

```lua
-- In a server Script that runs after bootstrap
local PersistenceManager = shared.FSM.PersistenceManager

-- Per-player save on leave
game.Players.PlayerRemoving:Connect(function(player)
    local entity = Orchestrator.GetEntity("inventory_" .. player.UserId)
    if entity then
        PersistenceManager.SaveState(entity)
        Orchestrator.DeleteEntity("inventory_" .. player.UserId)
    end
end)

-- Full shutdown: save everything, then tear down
game:BindToClose(function()
    -- 1. Save all persistent entities
    for id, entity in pairs(Orchestrator.GetEntities()) do
        local ok, err = pcall(function()
            PersistenceManager.SaveState(entity)
        end)
        if not ok then
            warn("[Shutdown] Failed to save entity", id, err)
        end
    end

    -- 2. Cancel all running state machines
    Orchestrator.CancelAll()

    -- 3. Delete all entities (runs OnCleanup hooks)
    Orchestrator.DeleteAllEntities()

    print("[Shutdown] ✅ All entities saved and torn down.")
end)
```

> [!CAUTION]
> `CancelAll()` and `DeleteAllEntities()` both use snapshot iteration internally — they copy the registry before iterating so that mid-loop `Destroy()` calls don't corrupt the iterator. Each deletion is `pcall`-wrapped to prevent a single failure from blocking the rest of shutdown.

---

## ✅ Pre-Flight Launch Checklist

### Security
- [ ] Every `RegisterEntityCommandCallback` handler validates `Player` identity and arguments
- [ ] Every `RegisterServerRequestCallback` handler validates types, ranges, and rate limits
- [ ] No `Replicate = true` fields expose private server data to clients
- [ ] `Settings.ServiceManager.Enabled = false`

### Network
- [ ] Only replicated fields clients actually render are marked `Replicate = true`
- [ ] `UpdateEntity()` is called at most once per tick per entity (Batch Commit pattern)
- [ ] Replication bandwidth budget is within acceptable limits for your player count

### Scheduler
- [ ] `Scheduler:Start()` is called if any tasks are scheduled
- [ ] `Settings.Scheduler.FrameBudget` is set to ≤ 50% of frame time (leave headroom)
- [ ] All recurring tasks have `Delay > 0`
- [ ] Task names are unique

### Persistence
- [ ] `Settings.DataStore.PersistenceEnabled` matches your DataStore policy
- [ ] `Settings.DataStore.DataStoreName` and `KeyPrefix` are version-controlled
- [ ] `game:BindToClose` save handler is present and tested
- [ ] Schema `Persist = true` fields match what you actually want to serialize

### Memory
- [ ] All `RunService` connections inside FSMs use `self:Manage(conn)`
- [ ] Entity pool size (`MAX_POOL_SIZE = 64`) is appropriate for your entity churn rate
- [ ] Long-lived locks always release via `pcall`-guarded code paths

### Operational
- [ ] Bootstrap errors are surfaced (wrapped in `pcall` + explicit error logging)
- [ ] At least one `Logger` per subsystem so log lines are attributable
- [ ] FSM `Failed` signals are connected and logged for all critical machines
- [ ] Load tested with representative entity + FSM counts at peak player count

---

## 🔗 See Also

- [Best Practices](Best-Practices) — patterns and anti-patterns, including the security command validation pattern
- [Architecture](Architecture) — memory model, replication sequence diagrams, initialization order
- [Performance Tuning](Performance-Tuning) — frame budget tuning, pool sizing, and capacity planning
- [Getting Started](Getting-Started) — bootstrap configuration and verification
- [Debugging](Debugging) — diagnostic strategies, ServiceManager panel
- [API: NetworkManager](API-NetworkManager) — remote event wiring, EventBus, and rate-limiting details
- [API: Settings](API-Settings) — full configuration reference with defaults
- [API: Orchestrator](API-Orchestrator) — `CancelAll`, `DeleteAllEntities`, `RegisterEntityCommandCallback`
- [FAQ](FAQ) — common questions and error reference
