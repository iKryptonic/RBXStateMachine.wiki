# System Architecture

RBXStateMachine follows a **Kernel-Subsystem** architecture. The **Orchestrator** acts as the kernel, managing all entities and state machines through a Factory, Registry, Scheduler, and NetworkManager.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: When the Scheduler is started (`Scheduler:Start()`), it takes over BaseStateMachine ticking by calling `BaseStateMachine.DisableInternalLoop()` and scheduling a `GlobalStateMachineHeartbeat` task at Priority 1. Without the Scheduler, BaseStateMachine uses its own internal `RunService.Heartbeat` connection. The Scheduler is optional but recommended for production.

<details>
<summary>🔰 <b>Beginner: What is Kernel-Subsystem Architecture?</b></summary>

Think of the Orchestrator as the **Operating System** of your game:
- **Windows/macOS** manages applications → **Orchestrator** manages Entities/StateMachines
- **Task Manager** tracks running programs → **Orchestrator** tracks active components
- **File System** organizes files → **Orchestrator** organizes game logic

**Why this matters**: When you destroy a door Part, the Orchestrator automatically cleans up the door's logic controller. You don't need to manually track connections or worry about memory leaks.
</details>

<details>
<summary>💡 <b>Intermediate: How is this different from OOP inheritance?</b></summary>

Traditional Roblox code often uses deep inheritance (`NPC → Character → BaseEntity → Model`). This creates tight coupling and fragile hierarchies.

**RBXStateMachine uses composition instead**:
- The **Entity** is just data (a wrapper around a Part/Model)
- The **StateMachine** is just logic (a decision controller)
- They're loosely coupled via the Orchestrator

**Benefits**:
- Swap AI behaviors without changing entity schemas
- Share entity data between multiple state machines
- Test components in isolation
</details>

<details>
<summary>🎓 <b>Expert: Performance implications</b></summary>

The kernel-subsystem approach enables several optimizations:

1. **Centralized FSM ticking**: Instead of each NPC running `while true do wait()`, BaseStateMachine instances register into a shared `RunService.Heartbeat` connection (or the Scheduler's Heartbeat heap when started)
2. **Optional background scheduling**: The Scheduler batches non-FSM background work under a per-event frame budget (default `FrameBudget = 0.015` seconds)
3. **Lazy Replication**: Entity changes are batched and sent via `EntityUpdateEvent` with version stamps, not per-mutation
4. **Pooling**: The Registry pools inactive entities per class (max `MAX_POOL_SIZE = 64`) for instant reuse
5. **GC Cooperation**: Centralized teardown ensures proper cleanup order, reducing garbage collection spikes

**Trade-off**: Slight indirection overhead (entity method calls route through a metatable proxy). This is negligible compared to the benefits.
</details>

---

## 🖼️ The 4 Pillars

```mermaid
graph TD
    S[Scheduler] -- "Budgeted Background Tasks" --> BG[Background Work]
    O[Orchestrator] -- "Lifecycle" --> FSM
    O -- "Management" --> E[BaseEntity]
    FSM -- "Mutates" --> E
    E -- "Replicates" --> Clients((Clients))
```

### 1. Orchestrator (Kernel)
The single source of truth for component lifecycle, networking, event buses, and persistence wiring. Exposes 25 public methods across Entity, FSM, Network, EventBus, and Client categories.

### 2. BaseStateMachine (Brain)
Pure logical controller. Deterministic and transition-safe via a reentrance guard. All active FSMs share one `RunService.Heartbeat` connection through a `GlobalFrameCount`-based priority skip system.

### 3. BaseEntity (Body)
Schema-driven, authoritative data proxy. Properties are validated on write via `__newindex`. Replicated fields are delta-sent to all clients on `UpdateEntity()`.

### 4. Scheduler (Pulse)
Frame-budgeted, priority-weighted task runner. Maintains per-event min-heaps sorted by `NextRun` timestamp. Connects to `Heartbeat`, `Stepped`, `PreAnimation`, `RenderStepped`, and `PreRender`.

---

## 🗂️ Subsystem Diagram

```mermaid
graph LR
    subgraph Orchestrator [Orchestrator — Kernel]
        ORC[init.luau]
    end

    subgraph Factory [Factory Layer]
        FAC[Factory/init.luau]
        REG[Registry.luau]
        BE[BaseEntity]
        BSM[BaseStateMachine]
        PM[PersistenceManager]
    end

    subgraph Network [Network Layer]
        NM[NetworkManager.luau]
        OE[OrchestratorEvent :RemoteEvent]
        OF[OrchestratorFunction :RemoteFunction]
        EU[EntityUpdateEvent :RemoteEvent]
        EC[EntityCommandEvent :RemoteEvent]
    end

    subgraph Runtime [Runtime Support]
        SCH[Scheduler]
        LOG[Logger]
        SIG[Signal]
        CFG[Settings]
        AP[ActorPool]
        SM[ServiceManager]
    end

    ORC --> FAC
    ORC --> NM
    ORC --> SCH
    FAC --> REG
    FAC --> BE
    FAC --> BSM
    FAC --> PM
    NM --> OE
    NM --> OF
    NM --> EU
    NM --> EC
    ORC --> SM
```

### NetworkManager Remote Graph

| Remote | Type | Direction | Purpose |
| :--- | :--- | :--- | :--- |
| `OrchestratorEvent` | `RemoteEvent` | Client → Server | Fire-and-forget async server requests (`AppRequestAsync`) |
| `OrchestratorFunction` | `RemoteFunction` | Client → Server | Blocking sync server requests (`AppRequestSync`) |
| `EntityUpdateEvent` | `RemoteEvent` | Server → Client | Delta-replicate entity property changes (version-stamped) |
| `EntityCommandEvent` | `RemoteEvent` | Both | Server → Client broadcast commands; Client → Server entity actions |

---

## ⏱️ Scheduler Heap Layout

The Scheduler maintains a **separate min-heap per RunService event**. Each heap stores `Task` objects sorted by `NextRun` (a weighted timestamp).

```
_heaps = {
  Heartbeat     = [ min-heap of Task objects sorted by NextRun ]
  Stepped       = [ min-heap ]
  PreAnimation  = [ min-heap ]
  RenderStepped = [ min-heap ] ← client only
  PreRender     = [ min-heap ] ← client only
}
```

**Task object fields** (from `TaskPool`):

| Field | Type | Description |
| :--- | :--- | :--- |
| `TaskName` | `string` | Unique key for `Deschedule` / `GetTask` |
| `Priority` | `number` | Lower = runs more often. 1 = every frame, 5 = approx every 5th frame |
| `Event` | `string` | Target heap: `"Heartbeat"`, `"Stepped"`, etc. Defaults to `"Heartbeat"` |
| `Delay` | `number` | Minimum seconds between executions |
| `NextRun` | `number` | `os.clock()` + weighted delay (computed by `GetWeightedTime`) |
| `IsRecurringTask` | `boolean` | If true, re-queued after execution |
| `TaskAction` | `function` | The work to perform |

**Frame budget**: `Settings.Scheduler.FrameBudget = 0.015` seconds (15 ms). `ExecuteTask` processes the heap until the budget is exhausted or the heap is empty.

**Priority weight formula**: `NextRun = os.clock() + Delay + Priority * PriorityWeight` where `PriorityWeight = 0.001` by default. Higher Priority values push tasks further into the future, yielding time to lower-numbered priorities.

**TaskPool**: Tasks are recycled via an object pool (`TaskPool.Get()` / `TaskPool.Release()`). The pool is pruned to 20 objects when it exceeds 100 entries (`PrunePool`).

---

## 🔌 Initialization Order

`Orchestrator:RegisterComponents()` calls `Initialize()` which executes in this exact order:

```
1. Logger.Initialize(Util)          → creates module-scoped Logger
2. SetSharedVariables()             → populates shared.FSM, shared.Entity, shared.StateMachine
3. Scheduler:Start()                → connects RunService heaps (if Scheduler present)
   └─ BaseStateMachine.DisableInternalLoop()
   └─ Schedule "GlobalStateMachineHeartbeat" at Priority=1, Event="Heartbeat"
4. NetworkManager.Initialize(Settings)
   └─ Creates 4 RemoteEvents/Functions (server) or finds them (client)
   └─ Registers server listeners (OrchestratorFunction.OnServerInvoke, etc.)
5. Factory.CompileFolder(ReplicatedStorage/Entity/)
   └─ Factory.CompileFolder(ReplicatedStorage/StateMachine/)
   └─ Requires each ModuleScript → populates Factory cache
6. RegisterCallbacks()              → wires EntityUpdateEvent, EntityCommandEvent listeners
7. (Server) DataStore/Persistence wiring if Settings.DataStore.PersistenceEnabled
8. (Server) ServiceManager init     if Settings.ServiceManager.Enabled
9. (Client) SyncEntitiesFromServer  → pulls initial entity snapshot
```

> [!IMPORTANT]
> `RegisterComponents()` is re-entrant-guarded. Calling it twice is a no-op after the first call succeeds. The `_initializing` flag prevents recursive calls during setup.

---

## 🧠 The 4 Pillars — Runtime Detail

### Brain: BaseStateMachine

Each FSM instance tracks:
- `_currentState` — name of the active state
- `_states` — map of state name → handler function
- `_inTransition` — reentrance guard flag
- `_pendingTransition` — queued `ChangeState` params when `_inTransition` is true
- `Context` — shared data bag, shadow-loaded via `__index`
- `Signals` — `Started`, `Finished`, `Failed`, `Cancelled`, `StateChanged`

All FSMs share one static `GlobalFrameCount` counter. Each FSM is assigned a `_frameOffset`. On `Step(dt)`, only FSMs whose `(GlobalFrameCount - _frameOffset) % Priority == 0` execute. This spreads CPU load across frames at higher Priority values.

**Terminal states**: States listed in `TerminalStates` automatically call `Finish()` after `OnEnter` runs. States named `"Failed"` or `"Cancelled"` call `Fail()` or `Cancel()` respectively.

### Body: BaseEntity

Each entity instance tracks:
- `_privateProperties.Data` — map of schema property name → current value
- `_privateProperties.Schema` — property definitions with `Type`, `Persist`, `Replicate`, `Description`
- `_privateProperties.Version` — incremented on every `UpdateEntity()` call; used for replication ordering
- `_privateProperties.Lock` — caller ID string when locked, nil when free
- `context` — arbitrary key/value bag set via `SetContext()`
- `_managedObjects` — array of cleanup tasks registered via `Manage()`

`__newindex` on the entity proxy validates the incoming value against `Schema[key].Type` before writing to `_privateProperties.Data`. If a lock is held by a different caller, the write is rejected.

### Pulse: Scheduler

See [Scheduler Heap Layout](#%EF%B8%8F-scheduler-heap-layout) above. The Scheduler does **not** tick FSMs unless it is `Start()`-ed and the `GlobalStateMachineHeartbeat` task is registered.

### Nervous System: NetworkManager + EventBus

`NetworkManager` owns all Roblox remotes. `EventBus` channels are `Signal` instances stored in `NetworkManager.EventBuses[name]`. Registering a bus fires `EventBusRegistered` so any late subscribers can self-wire.

---

## 🔄 Lifecycle of an Entity

```
CreateEntity({ EntityClass, EntityId, Context, Persistent?, PersistenceKey? })
│
├─ Factory.CreateEntity()
│   ├─ Resolve class (string name → Factory cache, or direct class table)
│   ├─ Schema validation setup (DefineSchema merges class schema into instance)
│   ├─ new() → metatable proxy created (_privateProperties initialized)
│   └─ Registry.RegisterEntity(entityId, instance)
│
├─ (Server, Persistent=true) PersistenceManager.LoadState(entity, key)
│   └─ EntityPersistence:Load() → Deserialize() applied to entity
│
├─ (Server) NetworkManager.BroadcastEntityCommand(entityId, "OnEntityCreated", {...})
│   └─ Clients receive entityId + class name + InitialData snapshot
│   └─ Client calls Factory.CreateEntity locally (mirrors server instance)
│
├─ UpdateEntity() [first time or on mutation]
│   ├─ AcquireLock guard (if lock is held by another caller, rejects)
│   ├─ Collect all Replicate=true fields with current values + _v (version)
│   └─ NetworkManager.BroadcastEntityUpdate(entityId, deltaChanges)
│       └─ EntityUpdateEvent:FireAllClients(entityId, { field=value, ..., _v=N })
│
├─ Client receives EntityUpdateEvent
│   ├─ Version check: discard if newVersion ≤ currentVersion
│   ├─ Warn if version gap > 1 (lossy replication)
│   ├─ Schema-validate each field (drop unknown keys, drop type mismatches)
│   ├─ Write to entity._privateProperties.Data
│   └─ entity:ApplyChanges(changes) — subclass hook for visual updates
│
└─ Destroy / DeleteEntity
    ├─ Registry.UnregisterEntity(entityId)
    ├─ (Persistent) PersistenceManager.SaveState(entity) — final save
    ├─ Run all _managedObjects cleanup (Disconnect, Destroy, function calls)
    └─ entity:OnCleanup() — subclass hook
```

**Pooling path**: `Orchestrator.PoolEntity(entityId)` calls `Registry.PoolEntity(className, entity)` which stores the instance in a per-class pool (capped at `MAX_POOL_SIZE = 64`). The next `CreateEntity` for that class calls `Registry.GetPooledEntity(className)` and reinitializes rather than allocating a new table.

**Pending update buffer**: On the client, `EntityUpdateEvent` frames that arrive before the entity is created are stored in `Orchestrator._pendingUpdates[entityId]` (capped at 64 per entity). They are sorted by `_v` and replayed once the entity is created via `OnEntityCreated`.

---

## 🔄 Lifecycle of a StateMachine

```
CreateStateMachine({ StateMachineClass, StateMachineId?, Context? })
│
├─ Factory.CreateStateMachine()
│   ├─ Resolve class
│   ├─ new(params) → instance created, Context merged
│   ├─ RegisterStates() called — populates _states map
│   └─ Registry.RegisterStateMachine(id, instance)
│
Start({ State?, Args? })
│   ├─ Sets _isRunning = true
│   ├─ Fires Started signal
│   └─ ChangeState({ Name = initialState or params.State })
│
ChangeState({ Name, Args?, WaitSpan? })
│   ├─ If _inTransition: enqueue to _pendingTransition and return
│   ├─ Set _inTransition = true
│   ├─ Run current state's OnLeave (xpcall-wrapped)
│   ├─ Update _currentState
│   ├─ Fire StateChanged signal
│   ├─ Run new state's OnEnter / handler (xpcall-wrapped)
│   ├─ If state is in TerminalStates → call Finish()
│   ├─ If state name == "Failed" → call Fail(reason)
│   ├─ If state name == "Cancelled" → call Cancel()
│   ├─ Set _inTransition = false
│   └─ Drain _pendingTransition queue (one deferred ChangeState)
│
Finish() / Fail(reason) / Cancel()
│   ├─ Fire respective signal (Finished / Failed / Cancelled)
│   └─ Destroy()
│
Destroy()
    ├─ Registry.UnregisterStateMachine(id)
    ├─ Run all _managedObjects cleanup
    └─ fsm:OnCleanup()
```

> [!NOTE]
> The reentrance queue holds **one** pending transition at a time. If multiple `ChangeState` calls arrive while `_inTransition` is true, only the last one is remembered. Design state handlers to be fast (no long yields) to minimize queue collisions.

---

## 🧬 Memory Model

| Mechanism | Detail |
| :--- | :--- |
| **Entity pool** | Per-class `Registry._pool[className]`, max 64 entries. `PoolEntity` / `GetPooledEntity`. |
| **TaskPool** | Flat array of recycled `Task` tables. Capped at 100; pruned to 20 via `PrunePool`. |
| **Signal cleanup** | Every `Signal` instance is added to `_managedObjects`; `Destroy()` calls `Signal:Destroy()` which disconnects all listeners. |
| **Managed disposables** | `Manage(obj)` accepts `Instance` (`:Destroy()`), `RBXScriptConnection` (`:Disconnect()`), `function` (called directly), or `table` with `:Destroy()`. All run in a single pass during `Destroy()`, each wrapped in `pcall`. |
| **Free thread pool** | Luau coroutine recycling is handled by the runtime; the framework does not maintain its own thread pool. `task.spawn` is used for deferred operations. |
| **Logger history** | Circular buffer of 500 entries per Logger instance. Oldest entries are evicted automatically. |
| **Pending update buffer** | Client-side `Orchestrator._pendingUpdates[entityId]`, capped at 64 packets per entity before the entity is created. |

---

## 📊 Runtime Sequence Diagrams

### Sequence 1 — Entity Creation and First Replication

```
Server Script          Orchestrator            Factory/Registry        Clients
     │                      │                        │                    │
     │  CreateEntity(params) │                        │                    │
     │──────────────────────>│                        │                    │
     │                       │  Factory.CreateEntity()│                    │
     │                       │───────────────────────>│                    │
     │                       │                        │ new() + Register   │
     │                       │<───────────────────────│                    │
     │                       │  BroadcastEntityCommand│                    │
     │                       │  ("OnEntityCreated")   │                    │
     │                       │────────────────────────────────────────────>│
     │                       │                        │   CreateEntity()   │
     │                       │                        │<────────────────── │
     │  entity.Health = 50   │                        │                    │
     │──────────────────────>│  (proxy __newindex)    │                    │
     │  entity:UpdateEntity()│                        │                    │
     │──────────────────────>│  BroadcastEntityUpdate │                    │
     │                       │  ({Health=50, _v=1})   │                    │
     │                       │────────────────────────────────────────────>│
     │                       │                        │  ApplyChanges()    │
     │                       │                        │<────────────────── │
```

### Sequence 2 — FSM State Transition with Reentrance Guard

```
Caller             FSM._Update()           ChangeState()         _pendingTransition
  │                     │                       │                        │
  │  ChangeState("B")   │                       │                        │
  │────────────────────────────────────────────>│                        │
  │                     │   _inTransition=true  │                        │
  │                     │   OnLeave("A") xpcall │                        │
  │                     │   OnEnter("B") xpcall │                        │
  │  ChangeState("C")   │   [still in OnEnter]  │                        │
  │────────────────────────────────────────────>│  enqueue "C"           │
  │                     │                       │───────────────────────>│
  │                     │   OnEnter("B") done   │                        │
  │                     │   _inTransition=false │                        │
  │                     │   drain queue         │<───────────────────────│
  │                     │   ChangeState("C")    │                        │
  │                     │────────────────────────────────────────────────│
```

### Sequence 3 — Scheduler Frame Execution

```
RunService.Heartbeat       Scheduler.ExecuteTask("Heartbeat")     TaskPool
      │                              │                                │
      │  OnHeartbeat(dt)             │                                │
      │─────────────────────────────>│                                │
      │                              │  budget = 0.015s               │
      │                              │  peek heap[1] (min NextRun)    │
      │                              │  if NextRun ≤ now:             │
      │                              │    heapPop()                   │
      │                              │    task.TaskAction()           │
      │                              │    if recurring: heapPush()    │
      │                              │    else: TaskPool.Release()───>│
      │                              │  repeat until budget exhausted │
      │                              │  record FrameTime stat         │
      │<─────────────────────────────│                                │
```

---

## 🔗 See Also

- [Getting Started](Getting-Started) — bootstrap walkthrough and project structure
- [Best Practices](Best-Practices) — architectural patterns built on top of these subsystems
- [Production Readiness](Production-Readiness) — capacity limits, security, and graceful shutdown
- [Replication Pipeline](Replication-Pipeline) — detailed walkthrough of the server-to-client replication sequence
- [Performance Tuning](Performance-Tuning) — frame budget tuning, pool sizing, and profiling
- [API: Orchestrator](API-Orchestrator) — full 25-method reference
- [API: BaseEntity](API-BaseEntity) — schema, locking, persistence
- [API: BaseStateMachine](API-BaseStateMachine) — state registration, transitions, sub-machines
- [API: Scheduler](API-Scheduler) — task scheduling, frame budgets
- [Glossary](Glossary) — definitions for Kernel, Entity, FSM, Reentrance, TaskPool
