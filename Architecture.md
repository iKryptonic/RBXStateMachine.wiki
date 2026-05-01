# System Architecture

RBXStateMachine uses an Orchestrator-centered runtime with Factory, Scheduler, NetworkManager, and a lazily launched ServiceManager dashboard layered on top.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/init.luau`, `Core/*`, and `ServiceManager/*` from the rewritten framework.

---

## 🧱 Runtime structure

### 1. Orchestrator (kernel)
Bootstraps the runtime, exposes the public API, creates `shared.fsm`, starts the Scheduler, and wires replication.

### 2. Factory + Registry
Compiles classes and owns live entity/FSM registries plus entity pooling.

### 3. BaseStateMachine
Runs state logic with priority-skipped updates, transition history, native timed transitions, and re-entrance protection.

### 4. BaseEntity
Owns schema-backed data, validation, replication filtering, persistence hooks, and cleanup.

### 5. Scheduler
Drives framework background work and the global FSM heartbeat within a frame budget.

### 6. ServiceManager (developer overlay)
Server snapshot registration happens during `RegisterComponents()`, but the client dashboard is only opened when `Orchestrator:StartServiceManager()` is called.

---

## 🚀 Bootstrap sequence

`Orchestrator:RegisterComponents()` performs the runtime bootstrap in this order:

1. initialize Logger and create the Orchestrator logger
2. create `shared.fsm`
3. initialize NetworkManager, Factory, and Scheduler modules
4. create `Orchestrator.Scheduler`
5. create `Orchestrator.Factory` / `Orchestrator.NetworkManager`
6. optionally create the `DataStoreSystem` entity on the server
7. start the Scheduler
8. disable BaseStateMachine's internal loop
9. schedule `GlobalStateMachineHeartbeat`
10. register entity snapshot callbacks
11. on the client, buffer early entity updates and sync the initial entity snapshot
12. on the server, register ServiceManager snapshot handlers

The dashboard UI itself is **not** opened here.

---

## ⏱️ FSM timing model

The rewritten BaseStateMachine uses three timing styles:

- **native timed transition**: `ScheduleTransition(seconds, targetState, args?)`
- **state-level timeout**: `Timeout` + `OnTimeout` on object states
- **legacy/delayed transition**: `WaitSpan`

`ScheduleTransition()` and same-state `WaitSpan` re-entry both use `StateDuration` polling, which means timers naturally cancel when the machine leaves the state.

---

## 📡 Replication & snapshot flow

### Entity snapshot pipeline
On the server, Orchestrator registers `RequestEntitySnapshot` and builds a sanitized snapshot of every entity:
- only schema fields marked `Replicate = true` are included
- `_v` is included so the client starts with the correct authoritative version

On the client:
1. `SyncEntitiesFromServer()` requests the snapshot
2. entities are created locally with `InitialData`
3. buffered early updates are replayed in version order

### Pending update buffer
If `EntityUpdateEvent` arrives before the entity exists locally, the client stores the update in `_pendingUpdates[entityId]` until snapshot creation catches up.

---

## 🖥️ ServiceManager integration

### Lazy launch
- `RegisterComponents()` on the server calls `ServiceManager.RegisterServerHandlers(self)`
- `StartServiceManager()` on the client calls `ServiceManager.Initialize(self)` and `ServiceManager.Show()`

### Snapshot pipeline
`ServiceManager_ServerSnapshot` returns a dashboard-oriented snapshot built from:
- Scheduler tasks/history/stats
- Factory live registry
- NetworkManager remote stats
- a bounded shadow copy of FSMs, including completed machines and transition history

### Shadow FSM registry
Because Factory unregisters completed/cancelled machines, ServiceManager keeps a bounded server-side shadow registry so the dashboard can still inspect finished FSMs.

---

## 🔀 Context-strict dashboard filtering

ServiceManager runs in one of two explicit modes:
- `client`
- `server`

Switching modes:
- updates the store + UI status
- drops stale drill-down stacks
- forces fresh data fetches
- inserts a context divider in the console view

This prevents client/server data from being loosely mixed in the same inspection layer.

---

## 📊 Scheduler + dashboard coupling

Scheduler records `LastRunTime`, timing counters, history, and task stats.
ServiceManager's TASKS subsystem then derives user-facing statuses (`running`, `active`, `idle`, `error`) from that execution data using an adaptive active window.

---

## 🔒 Hardening highlights

The rewrite added several defensive behaviors that matter architecturally:
- constructor validation for bad `Context` / `Priority`
- duplicate-ID warnings in Factory instead of silent misuse
- stale-state guards around deferred `OnEnter`
- bounded history/shadow buffers for dashboard observability
- sanitized structured network argument snapshots for debug UI

---

## 🔗 See Also

- [API: Orchestrator](API-Orchestrator)
- [API: BaseStateMachine](API-BaseStateMachine)
- [API: ServiceManager](API-ServiceManager)
- [Debugging](Debugging)
