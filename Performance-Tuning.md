# Performance Tuning
Five concrete levers for controlling CPU cost, replication bandwidth, and memory allocation.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Scheduler/init.luau`, `FSM/Orchestrator/Core/Scheduler/PerformanceManager.luau`, `FSM/Orchestrator/Core/Factory/BaseStateMachine.luau` (Priority + frame skipping), and `FSM/Orchestrator/Core/Settings.luau` (default `FrameBudget = 0.015`).

---

## 🎯 Overview

RBXStateMachine is designed to run efficiently at scale, but the defaults are conservative. A single-player experience and a 200-NPC server have very different requirements. Understanding the five performance levers — frame budget, FSM priority, task pool sizing, replication batching, and entity pooling — lets you tune the system precisely for your workload.

The Scheduler is the primary cost center: it drives all recurring tasks (including FSM `Step` calls) on a frame-budgeted min-heap. The FSM priority system adds a second level of control: each machine declares how many frames it skips between updates. Together, these two mechanisms let you pack thousands of state machines onto a single server without saturating the main thread.

Use `PerformanceManager:GetStatsSnapshot()` to get per-task runtime data and identify actual hot spots before making changes. Always measure first.

---

## 📚 Concepts / Patterns

### Pattern 1: FrameBudget

`FrameBudget` (in `Settings.Scheduler`, default **0.015 s = 15 ms**) is the wall-clock time the Scheduler is allowed to spend per frame executing tasks. When the budget is exhausted mid-frame, unfinished tasks are pushed back to the min-heap and deferred to the next frame.

```lua
-- Settings.luau (your project's copy)
return {
    Scheduler = {
        FrameBudget = 0.010  -- tighten to 10ms on a busy server
    },
    -- ...
}
```

**Tradeoff chart:**

| FrameBudget | Headroom for Roblox engine | Max throughput | Risk |
|---|---|---|---|
| 5 ms | Highest — plenty of room for physics, rendering | Low | Task starvation on spiky workloads |
| 10 ms | Comfortable for most experiences | Medium | Acceptable for most servers |
| **15 ms (default)** | **Moderate** | **High** | Suitable when other server workload is light |
| 20 ms+ | Tight — can cause frame drops on loaded servers | Very high | Not recommended without profiling |

> [!CAUTION]
> Total server frame time is ~33 ms at 30 FPS. A 15 ms budget leaves only 18 ms for physics, Roblox engine, and your other scripts. On a server running Humanoids and pathfinding, 10 ms is safer.

### Pattern 2: FSM Priority levels

Each FSM declares a `Priority` that controls how many frames it skips between `Step` calls. Priorities are defined as constants on `BaseStateMachine.Priorities`:

| Priority name | Value | Update cadence at 60 fps | Typical use case |
|---|---|---|---|
| `Render` | 1 | Every frame (~60/s) | Player character, camera, real-time effects |
| `High` | 2 | Every 2 frames (~30/s) | Active combat AI, physics-driven objects |
| `Medium` | 5 | Every 5 frames (~12/s) | Patrol AI, general NPC behavior |
| `Low` | 10 | Every 10 frames (~6/s) | Ambient NPCs, distant AI |
| `Background` | 30 | Every 30 frames (~2/s) | Idle NPCs, cooldown timers, world state |

```lua
local PatrolFSM = BaseStateMachine.Extend({
    className  = "PatrolFSM",
    validStates = { "Walk", "Wait", "Alert" },
    Priority   = BaseStateMachine.Priorities.Medium,  -- ~12 updates/sec
})
```

Delta time is **accumulated** across skipped frames. A `Background` FSM that skips 29 frames receives `dt ≈ 0.5 s` on its next `OnHeartbeat` call — it does not miss time, it receives it in bulk.

**Capacity rule of thumb at 60 fps with 15 ms budget:**

- `Render` (Priority 1): ≈ **250 FSMs** if each `OnHeartbeat` averages ≤ 60 µs
- `Medium` (Priority 5): ≈ **1 250 FSMs** (same budget, 5× fewer updates)
- `Background` (Priority 30): ≈ **5 000 FSMs** (same budget, 30× fewer updates)

These are rough estimates. Measure with `GetStatsSnapshot()`.

### Pattern 3: Per-task profiling with `PerformanceManager`

Every `Scheduler` instance owns a `PerformanceManager`. Call `GetStatsSnapshot()` to get a per-task breakdown:

```lua
-- Returns { [taskName] = { Runs: number, Avg: number, Max: number } }
local stats = Scheduler.PerformanceManager:GetStatsSnapshot()

for name, s in pairs(stats) do
    print(string.format(
        "[%s] runs=%d  avg=%.3fms  max=%.3fms",
        name, s.Runs, s.Avg * 1000, s.Max * 1000
    ))
end
```

- `Runs` — total times this task has executed since last `ResetTask`.
- `Avg` — average wall-clock time per execution (seconds). Multiply by 1000 for ms.
- `Max` — worst-case single execution time.

Use `Max` to detect spiky tasks that occasionally blow the budget; use `Avg` to estimate steady-state load.

### Pattern 4: Scheduler load math

Before deploying, estimate whether your task mix fits within the budget:

```
Budget utilization = Σ(task_avg_s × executions_per_frame) ≤ FrameBudget
```

Example for a 200-NPC server:

```
200 NPC FSMs × 0.00005 s avg × (1/5 frames) = 0.002 s = 2 ms per frame
1 replication task × 0.0008 s avg × 1 = 0.0008 s = 0.8 ms per frame
Total ≈ 2.8 ms   (well within 15 ms budget)
```

If the estimate exceeds the budget, either lower priority (skip more frames), reduce per-update work, or increase FrameBudget after verifying headroom.

### Pattern 5: Replication batching

Entity state changes are queued in `ReplicationState.Pending` and flushed as a single network event per entity per frame. You can further reduce bandwidth by setting a rate limit in the entity's `Definition.Replication`:

```lua
local ProjectileEntity = {
    Name = "ProjectileEntity",
    Definition = {
        Replication = {
            Enabled   = true,
            RateLimit = 0.05,  -- max one replication event per 50ms per entity
        }
    },
    Schema = {
        Position = { Type = "Vector3", Replicate = true },
    },
}
```

For projectiles that update every frame, a 50 ms rate limit cuts replication events from 60/s to 20/s with almost no visible impact on clients.

### Pattern 6: Pool warmup for burst workloads

Pre-populate pools at server start so the first burst of `CreateEntity` calls hits the pool instead of the constructor. See [Pooling Strategy](Pooling-Strategy) for the full pattern.

```lua
-- In a server Script, before the round starts:
for i = 1, 40 do
    local e = Orchestrator.CreateEntity({ EntityClass = BulletEntity, EntityId = "BulletWarm_" .. i })
    if e then Orchestrator.PoolEntity("BulletWarm_" .. i) end
end
```

---

## 🚀 Examples

### Example 1: Tuning a 200-NPC server

```lua
-- All combat NPCs: High priority while in combat range, Medium otherwise.
-- Toggle priority at runtime by re-scheduling the FSM step task.

local NpcFSM = BaseStateMachine.Extend({
    className   = "NpcFSM",
    validStates = { "Patrol", "Combat", "Idle" },
    Priority    = BaseStateMachine.Priorities.Medium,  -- default: 12 updates/sec
})

-- When an NPC enters combat, bump it to High priority
function NpcFSM:OnCombatEnter()
    self.Priority = BaseStateMachine.Priorities.High
    self._offset  = math.random(0, self.Priority - 1)
end

-- When NPC leaves combat, demote back to Medium
function NpcFSM:OnCombatLeave()
    self.Priority = BaseStateMachine.Priorities.Medium
    self._offset  = math.random(0, self.Priority - 1)
end

-- Profile after 5 minutes of play:
task.delay(300, function()
    local stats = Scheduler.PerformanceManager:GetStatsSnapshot()
    for name, s in pairs(stats) do
        if s.Avg * 1000 > 1 then  -- flag tasks averaging > 1ms
            warn(string.format("Hot task: %s  avg=%.2fms", name, s.Avg * 1000))
        end
    end
end)
```

### Example 2: Reducing replication frequency for projectiles

```lua
-- Projectile that fires 10× per second but only needs to replicate position at 20 Hz
local ProjectileEntity = {
    Name = "ProjectileEntity",
    Definition = {
        Replication = {
            Enabled   = true,
            RateLimit = 0.05,  -- 20 updates/sec max
        }
    },
    Schema = {
        Position = { Type = "Vector3", Default = Vector3.zero, Replicate = true },
        Active   = { Type = "boolean", Default = false,         Replicate = true },
    },
}

-- Even if ApplyChanges is called 60×/sec, clients receive at most 20 updates/sec.
-- Reduces per-projectile bandwidth by ~67%.
```

### Example 3: Demoting an FSM from Render to Medium

```lua
-- Before: all FSMs default to Render priority (every frame)
local WeatherFSM = BaseStateMachine.Extend({
    className   = "WeatherFSM",
    validStates = { "Clear", "Cloudy", "Rain", "Storm" },
    -- Priority defaults to Render (1) — unnecessary for weather
})

-- After: weather state changes at ~12 Hz, freeing ~80% of per-frame budget
local WeatherFSM = BaseStateMachine.Extend({
    className   = "WeatherFSM",
    validStates = { "Clear", "Cloudy", "Rain", "Storm" },
    Priority    = BaseStateMachine.Priorities.Medium,  -- runs every 5 frames
})
```

At 60 fps and 50 weather-related FSMs, this change reduces their combined CPU impact by a factor of 5 with no functional difference — weather transitions don't need per-frame precision.

---

## ✅ Best Practices

- **Measure before tuning.** Run `GetStatsSnapshot()` in Studio with a representative load before changing any settings. Optimizing an already-fast path wastes time.
- **Match priority to visual granularity.** If the player can't perceive a difference at 12 Hz vs 60 Hz for a given FSM, use `Medium`. Reserve `Render` for camera, player input, and VFX machines.
- **Lower FrameBudget on heavily loaded servers.** A dedicated simulator server running 500+ AI agents should use 8–10 ms to leave headroom for physics and engine overhead.
- **Use pool warmup for predictable bursts.** Round-start entity creation spikes are a common cause of lag. Warm the pools during the loading screen.
- **Reset per-task stats periodically.** Call `Scheduler:ResetTask(name)` after a significant workload change (e.g., mid-round phase switch) so averages reflect current behavior, not a stale warmup period.

---

## ❌ Anti-Patterns

- **Scheduling every-frame recurring tasks that do non-trivial work.** A recurring task with `IsRecurringTask = true` and no delay runs every `Heartbeat`. If its `Action` takes 2 ms, it consumes 2 ms of budget every frame regardless of other tasks. Use FSM `OnHeartbeat` (which is priority-gated) instead.
- **Giving all FSMs `Render` priority.** At 200 FSMs, `Render` priority means 200 `_Update` calls per frame. Even at 50 µs each, that's 10 ms — two-thirds of a 15 ms budget. Use `Medium` or `Low` for any FSM that is not player-facing.
- **Ignoring `Max` in profiling output.** An FSM that averages 0.1 ms but spikes to 8 ms once per second will cause periodic hitches that `Avg` hides. Always inspect `Max` for spiky tasks.
- **Setting `FrameBudget` above 20 ms.** Values above 20 ms risk frame drops on servers with other workloads (pathfinding, physics, DataStore callbacks). If you need more throughput, lower task priority or increase task pool size instead.
- **Changing `Priority` on a running FSM without resetting `_offset`.** `_offset` is computed once in `new()`. Changing `Priority` at runtime without updating `_offset` can accidentally synchronize many FSMs to the same frame, causing a burst rather than spreading load evenly.

---

## 🚨 Common Mistakes

1. **Treating `FrameBudget` as a hard cap on all Luau time** — It only caps the Scheduler's own `Step` loop. Work done outside the Scheduler (DataStore callbacks, network events, `task.spawn`) is not counted. You can still exceed total frame time if those other systems are heavy.

2. **Using `Background` priority for player-critical FSMs** — A `Background` FSM updates every ~0.5 s. If you put a player's interaction state machine at `Background` priority, input lag will be noticeable. Match priority to the responsiveness requirement.

3. **Calling `PerformanceManager:GetStatsSnapshot()` every frame** — `GetStatsSnapshot` iterates all active tasks and builds a new table each call. Call it at debug time or on a timer (e.g., every 5 s), not in a hot loop.

---

## 🔗 See Also

- [Pooling Strategy](Pooling-Strategy)
- [API: Scheduler](API-Scheduler)
- [Architecture](Architecture)
- [Best Practices](Best-Practices)
- [API: Settings](API-Settings)
- [Glossary](Glossary)
