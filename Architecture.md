# Architecture

A source-driven map of how the current runtime fits together: boot, compilation, registration, scheduling, replication, snapshotting, and ServiceManager inspection.

> [!IMPORTANT]
> This page is based on the current code in:
> 
> - `FSM/Orchestrator/init.luau`
> - `FSM/Orchestrator/Core/Factory/init.luau`
> - `FSM/Orchestrator/Core/Factory/BaseEntity.luau`
> - `FSM/Orchestrator/Core/Factory/BaseStateMachine.luau`
> - `FSM/Orchestrator/Core/Factory/Registry.luau`
> - `FSM/Orchestrator/Core/Scheduler/*`
> - `FSM/Orchestrator/ServiceManager/*`

---

## 1. The runtime in one picture

```mermaid
flowchart LR
    subgraph Boot[Boot Layer]
        O[Orchestrator]
        S[Settings]
        L[Logger]
        N[NetworkManager]
    end

    subgraph Runtime[Runtime Layer]
        F[Factory]
        R[Registry]
        E[BaseEntity]
        M[BaseStateMachine]
        B[BehaviorTree]
        P[PersistenceManager]
        SCH[Scheduler]
        PM[PerformanceManager]
    end

    subgraph Debug[Debug Layer]
        SM[ServiceManager]
        Tabs[TASKS / FSM / ENTITY / NETWORK / DATASTORE / INSIGHTS / CONSOLE / LOGS / PROFILER]
    end

    O --> S
    O --> L
    O --> N
    O --> F
    O --> SCH
    F --> R
    F --> E
    F --> M
    F --> B
    F --> P
    SCH --> PM
    O --> SM
    SM --> Tabs
    N --> SM
    R --> SM
    SCH --> SM
```

The core idea is simple:

- **Orchestrator** is the public entry point
- **Factory** compiles and creates classes/instances
- **Registry** stores live Entities and FSMs
- **Scheduler** provides the shared timed execution backbone
- **BaseStateMachine** consumes that shared heartbeat
- **BaseEntity** owns schema, staged writes, versioning, and replication hooks
- **ServiceManager** gives you a live x-ray of all of the above

---

## 2. Bootstrap sequence

`Orchestrator:RegisterComponents()` is the public boot call. Internally, `Initialize()` in `init.luau` performs the following sequence.

### 2.1 Boot order

1. `Core.Logger.Initialize(Core)`
2. create `Orchestrator.Logger`
3. `SetSharedVariables()` creates `shared.fsm`
4. `Core.NetworkManager.Initialize(Core)`
5. `Core.Factory.Initialize(Core)`
6. `Core.Scheduler.Initialize(Core)`
7. create `Orchestrator.Scheduler = Core.Scheduler.new()`
8. expose `Orchestrator.Factory` and `Orchestrator.NetworkManager`
9. snapshot `Registry.GetAllStateMachines()` and `Registry.GetAllEntities()` into `Orchestrator.StateMachines` and `Orchestrator.Entities`
10. if persistence is enabled on the server, create `DataStoreSystem`
11. `Orchestrator.Scheduler:Start()`
12. `BaseStateMachine.DisableInternalLoop()`
13. schedule `GlobalStateMachineHeartbeat`
14. register server-side callbacks such as `RequestEntitySnapshot`
15. on the client, connect the pending update buffer and request entity sync
16. after `Initialize()` returns, `RegisterComponents()` calls `ServiceManager.RegisterServerHandlers(self)` on the server

### 2.2 Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Orchestrator
    participant Factory
    participant Registry
    participant Scheduler
    participant BaseStateMachine
    participant ServiceManager

    Caller->>Orchestrator: RegisterComponents()
    Orchestrator->>Orchestrator: Initialize Logger
    Orchestrator->>Orchestrator: SetSharedVariables()
    Orchestrator->>Factory: Initialize(Core)
    Factory->>Factory: CompileFolder(Entity / StateMachine aliases)
    Factory->>Registry: Initialize signals and storage
    Orchestrator->>Scheduler: Initialize(Core)
    Orchestrator->>Scheduler: new()
    Orchestrator->>Scheduler: Start()
    Orchestrator->>BaseStateMachine: DisableInternalLoop()
    Orchestrator->>Scheduler: Schedule(GlobalStateMachineHeartbeat)
    Orchestrator->>Orchestrator: RegisterCallbacks()
    Orchestrator->>ServiceManager: RegisterServerHandlers(self)
```

### 2.3 Why this matters

Most “the framework is broken” reports are really one of these:

- the framework module was required from the wrong path
- the Entity or StateMachine folders were not synced yet when boot ran
- the user created classes in a folder whose name does not match the alias scan
- ServiceManager was expected to appear automatically without a client `StartServiceManager()` call

---

## 3. Factory, compilation, and registration

The runtime has **two different kinds of registration**:

1. **class compilation** — module definitions become compiled classes
2. **instance registration** — live entities/FSMs are stored in the registry under unique IDs

### 3.1 Class compilation pipeline

`Factory.Initialize()` scans all game descendants for folders named:

- `Entity`, `Entities`
- `StateMachine`, `StateMachines`, `SM`, `FSM`

For each matching folder it calls `Factory.CompileFolder(folder)`, which:

- walks the folder and nested folders
- `require`s each `ModuleScript`
- calls `StaticInit(Utility)` if present
- falls back to `Initialize(Utility)` if `StaticInit` is absent
- compiles the returned table using `BaseEntity.Extend()` or `BaseStateMachine.Extend()`
- stores the compiled class in `CompiledClasses.Entities[...]` or `CompiledClasses.StateMachines[...]`

### 3.2 Runtime instance registration

`CreateEntity()` and `CreateStateMachine()` then register **instances** in `Factory.Registry`:

- `Registry.RegisterEntity(id, entity)`
- `Registry.RegisterStateMachine(id, sm)`

The registry also emits signals such as:

- `EntityRegistered`
- `EntityUnregistered`
- `StateMachineRegistered`

### 3.3 Why the distinction matters

If compilation fails, `CreateEntity({ EntityClass = "SpinnerEntity" })` cannot resolve the class.

If compilation succeeds but instance creation fails, the class exists but the runtime object does not.

That is why the architecture separates these questions:

- “did the framework discover my module?”
- “did the framework create my live entity/FSM?”

---

## 4. Entity architecture

`BaseEntity` is not just a data bag. It is a staged-write, schema-validated state object with versioning and lifecycle hooks.

### 4.1 Read path

The proxy resolution order in `BaseEntity.new()` is:

1. `_cache`
2. committed `Data`
3. `Context`
4. subclass/class methods
5. base class methods
6. private properties
7. schema `Default`

This is why a field like `entity.Health` can transparently read committed data, fall back to context, and finally fall back to a schema default.

### 4.2 Write path

When you do:

```lua
entity.Health = 80
```

the value is validated against the schema and staged into:

- `Pending`
- `_pendingKeys`
- `_cache`

Nothing is committed until:

```lua
entity:UpdateEntity()
```

### 4.3 Commit path

`UpdateEntity()`:

- validates that the entity is valid, mutable, and not lock-mismatched
- copies staged keys into committed `Data`
- increments `Version`
- appends a `_versionHistory` entry
- fires `StateUpdated(changes, changedKeys)`
- strips `_v` from the visual payload
- calls `ApplyChanges(visualChanges)`

### 4.4 Entity lifecycle diagram

```mermaid
flowchart TD
    A[entity.Field = value] --> B[Schema validation]
    B --> C[Pending + _pendingKeys + _cache]
    C --> D[entity:UpdateEntity()]
    D --> E[Commit to Data]
    E --> F[Version += 1]
    F --> G[StateUpdated fires]
    G --> H[Replication filter Replicate=true]
    G --> I[ApplyChanges visual hook]
```

---

## 5. FSM architecture

`BaseStateMachine` is the execution engine for states, transitions, timing, lifecycle signals, performance telemetry, and hierarchical composition.

### 5.1 Construction

A compiled FSM class is created through `BaseStateMachine.Extend()`.

A live FSM instance is then constructed with:

```lua
local sm = Factory.CreateStateMachine({
    StateMachineClass = "SpinnerFSM",
    StateMachineId = "SpinnerPart_01_FSM",
    Context = {
        Entity = spinnerEntity,
    },
})
```

During creation the factory:

- resolves the class by string or class table
- clones the incoming context
- injects `Context.FSM = newSM`
- injects `Context.StateMachineId = smId`
- registers the instance in `Registry`
- auto-starts it unless `AutoStart = false`
- connects `Completed`, `Failed`, and `Cancelled` to cleanup/unregistration

### 5.2 Shared global heartbeat

The crucial design choice is that individual FSMs do **not** own independent heartbeat connections.

Instead:

- `BaseStateMachine.DisableInternalLoop()` turns off the built-in `RunService.Heartbeat` connection
- the scheduler runs a single recurring task named `GlobalStateMachineHeartbeat`
- that task calls `BaseStateMachine.Step(dt)`
- `Step(dt)` iterates all active machines and dispatches their `_Update(dt)` calls

### 5.3 Priority-based frame skipping

The priority table is defined directly in `BaseStateMachine.luau`:

| Priority | Value | Meaning |
| --- | ---: | --- |
| `Render` | 1 | every frame |
| `High` | 2 | every 2 frames |
| `Medium` | 5 | every 5 frames |
| `Low` | 10 | every 10 frames |
| `Background` | 30 | every 30 frames |

Machines accumulate skipped `dt` in `_accumulatedDt`. When their turn arrives, `_Update()` receives the full accumulated delta.

### 5.4 Timing tools inside `_Update()`

`_Update()` coordinates all of the current timing styles:

- external `fsm.State = "NextState"` deferred transitions
- same-state re-entry via `WaitSpan`
- one-shot timers via `ScheduleTransition()`
- declarative timeouts via `Timeout` + `OnTimeout`
- data-driven transitions via `Transitions[].Condition`
- continuous logic via `OnHeartbeat`

### 5.5 Transition bookkeeping

Every `ChangeState()` call updates:

- `StateDuration`
- `TotalDuration`
- `TransitionCount`
- `_transitionId`
- `TransitionHistory`
- `StateChanged` signal

The transition history is especially important because ServiceManager uses it to render graph playback and context snapshots.

---

## 6. Factory → Registry → Scheduler → Heartbeat → FSM._Update pipeline

This is the most important runtime path to understand.

```mermaid
sequenceDiagram
    participant Caller
    participant Factory
    participant Registry
    participant Scheduler
    participant HeartbeatTask as GlobalStateMachineHeartbeat
    participant FSM

    Caller->>Factory: CreateStateMachine(...)
    Factory->>Registry: RegisterStateMachine(id, fsm)
    Factory->>FSM: Start()
    Scheduler->>HeartbeatTask: run every Heartbeat
    HeartbeatTask->>FSM: BaseStateMachine.Step(dt)
    FSM->>FSM: priority gate / accumulate dt
    FSM->>FSM: _Update(dt)
    FSM->>FSM: evaluate WaitSpan / ScheduleTransition / Timeout / Conditions
    FSM->>FSM: OnHeartbeat or ChangeState
```

### Why this pipeline scales

- one scheduler task drives all FSMs
- low-priority FSMs skip frames intentionally
- render-priority FSMs run inline for minimal overhead
- higher skip values spread work across frames with `_offset`
- transitions are validated before side effects
- reentrant `ChangeState()` calls are queued instead of colliding

---

## 7. Replication and snapshot pipeline

The server owns entities. Clients build mirror copies from a snapshot and then consume deltas.

### 7.1 Initial snapshot

On the server, `RegisterCallbacks()` exposes `RequestEntitySnapshot`.

For each registered entity it returns:

- `Id`
- `ClassName`
- `Instance`
- `Data` filtered to `Replicate = true` fields only
- `_v` and `Version`

### 7.2 Client bootstrap sync

On the client, `SyncEntitiesFromServer()`:

1. calls `ServerRequest("RequestEntitySnapshot")`
2. resolves each compiled entity class through `Factory.Get("Entity", className)`
3. creates the local entity with `InitialData = data.Data`
4. replays buffered early updates if they arrived before creation

### 7.3 Continuous replication

After the initial snapshot, replication is delta-based:

1. entity commits on the server
2. `StateUpdated` fires
3. the server-side lifecycle hook filters fields to `Replicate = true`
4. optional rate-limiting batches per-entity packets
5. `BroadcastEntityUpdate(entityId, changes)` sends the delta
6. the client version-checks `_v`
7. the client writes the new data and calls `ApplyChanges()` locally

### 7.4 Sequence diagram

```mermaid
sequenceDiagram
    participant ServerEntity
    participant Factory
    participant NetworkManager
    participant Client
    participant ClientEntity

    ServerEntity->>ServerEntity: UpdateEntity()
    ServerEntity->>Factory: StateUpdated(changes, changedKeys)
    Factory->>Factory: keep Replicate=true fields only
    Factory->>NetworkManager: BroadcastEntityUpdate(entityId, packet)
    NetworkManager-->>Client: EntityUpdateEvent(entityId, packet)
    Client->>ClientEntity: version check
    Client->>ClientEntity: commit replicated fields
    Client->>ClientEntity: ApplyChanges(visualChanges)
```

### 7.5 Pending update buffer

A subtle but important part of the design lives on the client.

If an `EntityUpdateEvent` arrives **before** the entity exists locally:

- the update is stored in `Orchestrator._pendingUpdates[entityId]`
- the queue is capped to avoid unbounded memory growth
- once the entity is created from the snapshot, the queue is sorted by version and replayed

This is how the runtime survives the race between “first snapshot build” and “early live traffic”.

---

## 8. ServiceManager integration

ServiceManager is not a separate product bolted on at the edge. It is integrated directly into the runtime.

### 8.1 Client-side launch

```lua
local sm = Orchestrator:StartServiceManager()
sm.SwitchSubsystem("FSM")
sm.SetContextMode("server")
```

`StartServiceManager()`:

- requires `script.ServiceManager`
- calls `ServiceManager.Initialize(self)`
- calls `ServiceManager.Show()`
- stores the module in `Orchestrator._serviceManager`

### 8.2 Server-side snapshot registration

On the server, `RegisterComponents()` calls `ServiceManager.RegisterServerHandlers(self)`.

That function:

- seeds a shadow FSM registry
- listens to `Registry.StateMachineRegistered`
- records transition history snapshots that outlive destroyed FSM instances
- registers `ServiceManager_ServerSnapshot`

### 8.3 Polling model

The client polls the server snapshot loop continuously:

- every **2 seconds** in server mode
- every **5 seconds** in client mode

This keeps server detail drill-downs responsive without forcing constant full-refresh traffic when the user is not actively inspecting server state.

### 8.4 Context-strict browsing

`SetContextMode("client" | "server")` does more than flip a flag.
It also:

- updates the store and status bar
- forces an immediate server poll when switching to server mode
- drops stale drill-down stacks
- inserts a context divider into the console output
- resets perf-strip smoothing so client FPS and server snapshot data do not smear together visually

### 8.5 The 9 root subsystems

ServiceManager registers these root layers:

- `TASKS`
- `FSM`
- `ENTITY`
- `NETWORK`
- `DATASTORE`
- `INSIGHTS`
- `CONSOLE`
- `LOGS`
- `PROFILER`

---

## 9. Module dependency graph

The require graph is simple enough to reason about if you keep it at the module-family level.

```mermaid
graph TD
    O[Orchestrator/init.luau] --> CF[Core/Factory/init.luau]
    O --> CL[Core/Logger.luau]
    O --> CN[Core/NetworkManager.luau]
    O --> CS[Core/Scheduler/init.luau]
    O --> CSET[Core/Settings.luau]
    O --> SIG[Core/Signal.luau]
    O --> SM[ServiceManager/init.luau]

    CF --> BE[Core/Factory/BaseEntity.luau]
    CF --> BSM[Core/Factory/BaseStateMachine.luau]
    CF --> BT[Core/Factory/BehaviorTree.luau]
    CF --> REG[Core/Factory/Registry.luau]
    CF --> PM[Core/Factory/PersistenceManager/init.luau]

    CS --> PERF[Core/Scheduler/PerformanceManager.luau]
    CS --> TP[Core/Scheduler/TaskPool.luau]

    SM --> Brain[ServiceBrain.luau]
    SM --> Store[ReactiveStore.luau]
    SM --> Nav[ZAxisNavigator.luau]
    SM --> Anim[AnimationController.luau]
    SM --> Analytics[AnalyticsEngine.luau]
    SM --> Subsystems[Subsystem modules]
```

### Practical reading order

If you are new to the codebase, read it in this order:

1. `Orchestrator/init.luau`
2. `Core/Factory/init.luau`
3. `Core/Factory/BaseEntity.luau`
4. `Core/Factory/BaseStateMachine.luau`
5. `Core/Scheduler/init.luau`
6. `ServiceManager/init.luau`

That sequence matches the actual runtime flow.

---

## 10. Design choices that matter in production

Several low-level design choices show up everywhere in behavior and performance.

### 10.1 Registry getters return shallow clones

`Registry.GetAllEntities()` and `Registry.GetAllStateMachines()` return cloned tables. This prevents iterator invalidation during destroy/cancel flows.

### 10.2 Completed FSMs disappear from the live registry

Factory cleanup unregisters FSMs on `Completed`, `Failed`, and `Cancelled`. ServiceManager solves this by keeping a bounded shadow copy for inspection.

### 10.3 Entity pooling is first-class

`Registry.PoolEntity()` and `Registry.GetPooledEntity()` let the factory recycle entities, including signal recreation and context reset.

### 10.4 History is bounded everywhere

Examples:

- FSM transition history defaults to 100 entries
- entity version history defaults to 50 entries
- ServiceManager console/log buffers cap at 500 entries
- server FSM shadow registry caps at 200 entries

These limits matter because the framework is built for long-running sessions.

### 10.5 Timing is state-duration based whenever possible

`ScheduleTransition()` and same-state `WaitSpan` re-entry are polled against `StateDuration`, not ad-hoc closure timers. This is why timers cancel naturally when states change.

---

## 11. Mental model: how to think about the stack

A good mental model is:

- **Factory** gives you classes and constructs objects
- **Registry** knows what is alive right now
- **Scheduler** decides when work gets CPU time
- **BaseStateMachine** consumes that CPU time to evaluate behavior
- **BaseEntity** commits authoritative state and exposes it safely
- **NetworkManager** carries the replicated delta stream
- **ServiceManager** lets you inspect all of that while the game is running

If you know which layer owns a problem, debugging gets dramatically faster.

---

## Related guides

- [Getting Started](Getting-Started)
- [Quick Start](Quick-Start)
- [Registration Guide](Registration-Guide)
- [Hierarchical FSM](Hierarchical-FSM)
- [Performance Tuning](Performance-Tuning)
- [Debugging](Debugging)
