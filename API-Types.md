# API: Types (Technical Reference)

Type contracts exported by the framework for use in `--!strict` modules.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Types.luau` (704 lines). If there is ever a mismatch between this page and the source, trust the source.

---

## 🎯 Overview

`Types.luau` exports the full public type surface of RBXStateMachine. Import it in any module that needs type-safe access to framework objects:

```luau
--!strict
local Types = require(game:GetService("ReplicatedStorage").RBXStateMachine.Types)

-- Annotate your own variables
type MyEntity = Types.BaseEntity
type MyFSM    = Types.BaseStateMachine

-- Use in function signatures
local function healEntity(entity: Types.BaseEntity, amount: number)
    entity.Data.Health = (entity.Data.Health or 0) + amount
    entity:UpdateEntity()
end

-- Use as a module return type
export type MyModuleAPI = {
    createSession: (playerId: string) -> Types.BaseEntity,
    getSessions:   () -> { [string]: Types.BaseEntity },
}
```

> [!TIP]
> You never need to import `Types` to call framework methods — it is only required when you want to **annotate** variables or function signatures with framework types.

---

## 🧾 Foundation Types

### `LogLevel`
```luau
export type LogLevel = "INFO" | "WARN" | "ERROR" | "DEBUG"
```

**Usage:**
```luau
local function logIfWarn(logger: Types.LoggerInstance, level: Types.LogLevel, msg: string)
    if level == "WARN" or level == "ERROR" then
        logger:Log({ Level = level, Message = msg })
    end
end
```

---

### `BehaviorTreeStatus`
```luau
export type BehaviorTreeStatus = "Success" | "Failure" | "Running"
```

**Usage:**
```luau
-- Type-annotate a custom BT leaf node
local function targetVisibleLeaf(fsm: Types.BaseStateMachine): Types.BehaviorTreeStatus
    if fsm.Context.TargetVisible then
        return "Success"
    end
    return "Failure"
end
```

---

### `Disposable`

```luau
export type Disposable = Instance | RBXScriptConnection | { Destroy: (any) -> () } | () -> ()
```

`Disposable` is the union type accepted by `entity:Manage()` and `fsm:Manage()`. Any value that matches one of the four shapes is valid:

| Shape | Example | Cleanup action |
| :--- | :--- | :--- |
| `Instance` | `workspace.Part` | `:Destroy()` called |
| `RBXScriptConnection` | `RunService.Heartbeat:Connect(...)` | `:Disconnect()` called |
| `{ Destroy: (any) -> () }` | A Signal or custom object | `.Destroy(obj)` called |
| `() -> ()` | A cleanup function | The function is called |

**Usage — all four shapes with `Manage`:**
```luau
function MyEntity:OnInitialized()
    -- Shape 1: Instance
    local part = Instance.new("Part")
    part.Parent = workspace
    self:Manage(part) -- part:Destroy() on entity cleanup

    -- Shape 2: RBXScriptConnection
    local conn = RunService.Heartbeat:Connect(function(dt)
        self:Log({ Level = "DEBUG", Message = "tick " .. dt })
    end)
    self:Manage(conn) -- conn:Disconnect() on cleanup

    -- Shape 3: table with Destroy method (e.g. a Signal)
    local signal = Signal.new()
    self:Manage(signal) -- signal:Destroy() on cleanup

    -- Shape 4: cleanup function
    self:Manage(function()
        print(self.Name, "custom cleanup ran")
    end)
end
```
---

## 📣 Signal Types

### `Signal`
```luau
export type Signal = {
    Connect: (self: any, handler: (...any) -> ()) -> any,
    Once: (self: any, handler: (...any) -> ()) -> any,
    Fire: (self: any, ...any) -> (),
    Wait: (self: any) -> ...any,
    Destroy: (self: any) -> (),
}
```

**Usage:**
```luau
-- Annotate a function that accepts any Signal-shaped object
local function waitForEvent(signal: Types.Signal, timeout: number): boolean
    local fired = false
    signal:Once(function() fired = true end)
    local deadline = os.clock() + timeout
    while not fired and os.clock() < deadline do task.wait() end
    return fired
end
```

---

## 🏛️ Entity Schema Types

### `PropertyDef`
Defines a single field in an Entity Registry.
```luau
export type PropertyDef = {
    Type: string,        -- Luau/Roblox type (e.g. "number", "Vector3", "Part")
    Description: string?,
    Replicate: boolean?, -- Sync server → client
    Persist: boolean?    -- Save to DataStore
}
```

**Usage:**
```luau
-- Define a schema using PropertyDef shapes
local schema: { [string]: Types.PropertyDef } = {
    Health   = { Type = "number",  Persist = true,  Replicate = true,  Description = "Current HP" },
    Position = { Type = "Vector3", Persist = false, Replicate = true,  Description = "World position" },
    Token    = { Type = "string",  Persist = true,  Replicate = false, Description = "Server-only auth token" },
}
-- Only "Health" and "Position" are sent to clients; "Token" stays server-side.
```

---

## 🛡️ Entity Types

### `BaseEntity`

`BaseEntity` is the runtime interface for all entity instances. Annotate variables that hold entities created by the framework or `BaseEntity.Extend`.

```luau
export type BaseEntity = {
    Name: string,
    Instance: Instance,
    IsValid: boolean,
    OwnerId: string?,

    StateUpdated: RBXScriptSignal,
    Destroyed: RBXScriptSignal,

    Log: (self: BaseEntity, params: { Level: LogLevel, Message: string }) -> (),
    DefineSchema: (self: BaseEntity, schema: { [string]: PropertyDef }) -> (),
    SetContext: (self: BaseEntity, key: any, value: any) -> (),
    Manage: (self: BaseEntity, object: any) -> any,
    UpdateEntity: (self: BaseEntity, lockingCallerId: string?) -> boolean,
    ApplyChanges: (self: BaseEntity, changes: { [string]: any }) -> (),
    GetValidProperties: (self: BaseEntity) -> { [string]: PropertyDef },
    Serialize: (self: BaseEntity) -> { [string]: any },
    Deserialize: (self: BaseEntity, data: { [string]: any }) -> (),
    AcquireLock: (self: BaseEntity, callerId: string) -> boolean,
    ReleaseLock: (self: BaseEntity, callerId: string) -> boolean,
    Destroy: (self: BaseEntity) -> (),
}
```

**Usage:**
```luau
--!strict
local Types = require(path.to.Types)

-- Type-annotate a helper that works on any entity
local function printEntityInfo(entity: Types.BaseEntity)
    print(entity.Name, "valid:", entity.IsValid, "owner:", entity.OwnerId)
end

-- Type-annotate your own module's return shape
export type PlayerSystem = {
    getPlayer: (id: string) -> Types.BaseEntity?,
    createPlayer: (id: string, instance: Instance) -> Types.BaseEntity,
}
```

---

## 🧠 StateMachine Types

### `StateObject`
```luau
export type StateObject = {
    Machine: BaseStateMachine?,
    OnEnter: (any, ...any) -> (),
    OnHeartbeat: ((any, number) -> ())?,
    OnLeave: ((any) -> ())?,
    Transitions: { Transition }?,
}
```

**Usage:**
```luau
-- Define a fully-typed state object
local patrolState: Types.StateObject = {
    OnEnter = function(fsm)
        print("Entering Patrol")
        fsm.Context.PatrolIndex = 1
    end,
    OnHeartbeat = function(fsm, dt)
        fsm.Context.PatrolTimer = (fsm.Context.PatrolTimer or 0) + dt
    end,
    OnLeave = function(fsm)
        fsm.Context.PatrolTimer = 0
    end,
    Transitions = {
        { TargetState = "Chase", Condition = function(fsm, _dt) return fsm.Context.Target ~= nil end },
    },
}
```

### `Transition`
```luau
export type Transition = {
    TargetState: string,
    Condition: (fsm: any, dt: number) -> boolean
}
```

**Usage:**
```luau
-- Declare transitions inline with full type safety
local transitions: { Types.Transition } = {
    { TargetState = "Attack", Condition = function(fsm, _dt) return fsm.Context.Target ~= nil end },
    { TargetState = "Idle",   Condition = function(fsm, _dt) return fsm.Context.Health > 0 end },
}
```

### `SubStateConfig`
```luau
export type SubStateConfig = {
    InitialState: string,
    Transitions: {
        OnCompleted: string,
        OnFailed: string,
        OnCancelled: string?
    },
    StoreReference: string?
}
```

**Usage:**
```luau
-- Configure a sub-machine inside an FSM state
local craftingConfig: Types.SubStateConfig = {
    InitialState = "GatherMaterials",
    Transitions = {
        OnCompleted  = "Deposit",      -- parent FSM goes here when sub-machine finishes
        OnFailed     = "Idle",         -- parent FSM goes here on failure
        OnCancelled  = "Idle",
    },
    StoreReference = "CraftingFSM",   -- stores the sub-machine in fsm.Context.CraftingFSM
}
-- Then: self:AddSubMachine("Craft", CraftingFSMClass, craftingConfig)
```

### `State`
```luau
export type State = ((any, ...any) -> (() -> ())?) | StateObject
```

### `BaseStateMachine`

`BaseStateMachine` is the runtime interface for all FSM instances. Use it to annotate function parameters, return types, or context fields that hold an FSM reference.

```luau
export type BaseStateMachine = {
    Id: string,
    Name: string,
    Context: { [any]: any },
    IsActive: boolean,
    State: string?,
    StateDuration: number,
    TotalDuration: number,
    WaitSpan: number,
    TransitionCount: number,
    Priority: number,

    Completed: RBXScriptSignal,
    Failed: RBXScriptSignal,
    Cancelled: RBXScriptSignal,
    StateChanged: RBXScriptSignal,

    Start: (self: BaseStateMachine, params: { State: string, Args: {any}? }) -> (),
    ChangeState: (self: BaseStateMachine, params: { Name: string, Args: {any}? }) -> (),
    Finish: (self: BaseStateMachine) -> (),
    Fail: (self: BaseStateMachine, reason: string) -> (),
    Cancel: (self: BaseStateMachine) -> (),
    Destroy: (self: BaseStateMachine) -> (),
    Manage: (self: BaseStateMachine, object: Disposable) -> Disposable,
    AddSubMachine: (self: BaseStateMachine, name: string, subMachineClass: any, config: SubStateConfig) -> (),
    AddState: (self: BaseStateMachine, name: string, state: State, validOutcomes: {string}?) -> (),
    Log: (self: BaseStateMachine, params: { Level: LogLevel, Message: string, Data: any? }) -> (),
    OnCleanup: (self: BaseStateMachine) -> (),
    RegisterStates: (self: BaseStateMachine) -> (),
}
```

**Usage:**
```luau
--!strict
local Types = require(path.to.Types)

-- Accept any FSM in a helper function
local function cancelIfRunning(fsm: Types.BaseStateMachine)
    if fsm.IsActive then
        fsm:Cancel()
    end
end

-- Store an FSM in context with a typed accessor
type CombatContext = {
    FSM: Types.BaseStateMachine,
    Target: Instance?,
    Health: number,
}

-- Listen to lifecycle signals
local function onFSMComplete(fsm: Types.BaseStateMachine)
    fsm.Completed:Connect(function()
        print(fsm.Name, "completed after", fsm.TotalDuration, "seconds and", fsm.TransitionCount, "transitions")
    end)
end
```

---

## ⚡ Scheduler Types

### `Task`
```luau
export type Task = {
    Name: string,
    Action: () -> (),
    NextRun: number,
    Delay: number,
    IsRecurringTask: boolean,
    Priority: number,
    Event: string,
    RunCount: number,
    TotalRunTime: number,
    MaxRunTime: number,
    CreationTime: number,
    Reset: () -> ()
}
```

**Usage:**
```luau
-- Inspect a scheduled task's performance after it runs
local function logTaskStats(task: Types.Task)
    print(task.Name,
        "runs:", task.RunCount,
        "avg ms:", task.RunCount > 0 and (task.TotalRunTime / task.RunCount * 1000) or 0,
        "max ms:", task.MaxRunTime * 1000
    )
end
```

### `ScheduleTaskParams`
```luau
export type ScheduleTaskParams = {
    TaskName: string,
    TaskAction: () -> (),
    TaskExecutionDelay: number?,
    IsRecurringTask: boolean?,
    Priority: number?,
    Event: string?
}
```

**Usage:**
```luau
-- Schedule a recurring cleanup task
local params: Types.ScheduleTaskParams = {
    TaskName         = "SessionCleanup",
    TaskAction       = function() cleanupExpiredSessions() end,
    TaskExecutionDelay = 60,   -- first run after 60s
    IsRecurringTask  = true,
    Priority         = 1,
    Event            = "Heartbeat",
}
scheduler:Schedule(params)
```

### `Scheduler`
```luau
export type Scheduler = {
    Settings: any,
    History: {any},
    LastFrameStats: { FrameTime: number, TaskCount: number, Budget: number },

    Initialize: (self: Scheduler, settings: any?) -> Scheduler,
    Clear: (self: Scheduler) -> (),
    Schedule: (self: Scheduler, params: ScheduleTaskParams) -> Task?,
    Deschedule: (self: Scheduler, name: string) -> (),
    GetTask: (self: Scheduler, name: string) -> Task?,
    GetTaskCount: (self: Scheduler) -> number,
    ExecuteTask: (self: Scheduler, taskOrName: string | Task) -> (),
    GetSyncData: (self: Scheduler) -> any,
    ResetTask: (self: Scheduler, name: string) -> (),
    GenerateKey: (self: Scheduler) -> string,
    Start: (self: Scheduler) -> (),
}
```

---

## 💾 Persistence Config

### `PersistenceConfig`
```luau
export type PersistenceConfig = {
    DataStoreName: string,
    Scope: string?,
    KeyPrefix: string?,
    DataStoreHandler: any,
    EnableRetry: boolean?,
    RetryConfig: any?,
}
```

**Usage:**
```luau
-- Configure persistence for an entity controller
local config: Types.PersistenceConfig = {
    DataStoreName  = "PlayerSessions",
    KeyPrefix      = "ps",           -- keys stored as "ps:<entityId>"
    DataStoreHandler = DataStoreHandler,
    EnableRetry    = true,
    RetryConfig    = { retries = 3, baseDelay = 1, jitter = 0.2 },
}
```

### `EntityPersistence`
```luau
export type EntityPersistence = {
    Save: (self: EntityPersistence, entity: any, key: string, metadata: { [string]: any }?) -> (boolean, string?),
    Load: (self: EntityPersistence, entity: any, key: string) -> (boolean, { [string]: any }?, string?),
    Delete: (self: EntityPersistence, key: string) -> (boolean, string?),
    Update: (self: EntityPersistence, key: string, mutateFn: (data: { [string]: any }) -> { [string]: any }) -> (boolean, string?),
}
```

**Usage:**
```luau
-- Use EntityPersistence in a typed save helper
local function saveWithFallback(
    controller: Types.EntityPersistence,
    entity: Types.BaseEntity,
    key: string
): boolean
    local ok, err = controller:Save(entity, key)
    if not ok then
        warn("Save failed:", err)
        return false
    end
    return true
end
```

---

## 🗄️ DataStore Types

### `RetryConfig`
```luau
export type RetryConfig = {
    enabled: boolean?,
    retries: number?,
    baseDelay: number?,
    jitter: number?,
}
```

### `DataStore`
```luau
export type DataStore = {
    CachingTime: number,
    RetryConfig: RetryConfig,

    SetRetryConfig: (self: DataStore, config: RetryConfig?) -> (),
    EnableRetry: (self: DataStore, enabled: boolean) -> (),
    SetCachingTime: (self: DataStore, TimeInSeconds: number) -> (),

    GetDBName: (self: DataStore) -> string,

    GetAsync: (self: DataStore, Key: string) -> (boolean, any, string?),
    SetAsync: (self: DataStore, Key: string, value: any) -> (boolean, nil, string?),
    UpdateAsync: (self: DataStore, Key: string, transformFunction: (any) -> any) -> (boolean, any, string?),
    IncrementAsync: (self: DataStore, Key: string, delta: number) -> (boolean, number?, string?),
    RemoveAsync: (self: DataStore, Key: string) -> (boolean, any, string?),

    GetSortedAsync: ((self: DataStore, ascending: boolean, pagesize: number, minValue: number?, maxValue: number?) -> (boolean, any, string?))?,

    OnUpdate: any,
}
```

### `DataStoreHandler`
```luau
export type DataStoreHandler = {
    ResetAccessCount: () -> (),
    get: (databaseName: string, scope: string?, orderedBool: boolean?) -> DataStore
}
```

---

## 🧾 Logger Types

### `LogEntry`
```luau
export type LogEntry = {
    Timestamp: number,
    OperationId: string?,
    Level: LogLevel,
    Message: string,
    Data: any?
}
```

**Usage:**
```luau
-- Filter the logger history for errors
local function getErrors(logger: Types.LoggerInstance): { Types.LogEntry }
    local errors = {}
    for _, entry in logger:GetHistory() do
        if entry.Level == "ERROR" then
            table.insert(errors, entry)
        end
    end
    return errors
end
```

### `LoggerInstance` / `LoggerStatic`
```luau
export type LoggerInstance = {
    Source: string,
    Enabled: boolean,
    History: {LogEntry},
    Log: (self: LoggerInstance, params: { Level: LogLevel, Message: string, OperationId: string?, Data: any? }) -> (),
    GetHistory: (self: LoggerInstance) -> {LogEntry}
}

export type LoggerStatic = {
    new: (params: { Name: string? }) -> LoggerInstance
}
```

**Usage:**
```luau
-- Type-annotate a module that exposes a logger
local MyModule = {}
MyModule.Logger = nil :: Types.LoggerInstance?

function MyModule.Initialize(logger: Types.LoggerStatic)
    MyModule.Logger = logger.new({ Name = "MyModule" })
    MyModule.Logger:Log({ Level = "INFO", Message = "Initialized" })
end
```

---

## 🕸️ Orchestrator Types

### `Orchestrator`
```luau
export type Orchestrator = {
    Logger: any,
    History: {any},

    RegisterComponents: (self: Orchestrator) -> (),
    CreateEntity: (params: { EntityClass: any, EntityId: string, Context: {any}?, Persistent: boolean?, PersistenceKey: string? }) -> any?,
    CreateStateMachine: (params: { StateMachineClass: any, StateMachineId: string, Context: {any}? }) -> any?,
    RetryStateMachine: (stateMachineId: string) -> (),
    GetStateMachine: (stateMachineId: string) -> any?,
    GetEntity: (entityId: string) -> any?,
    CancelStateMachine: (stateMachineId: string) -> boolean,
    DeleteEntity: (entityId: string) -> (),
    DeleteAllEntities: () -> (),
    CancelAll: () -> (),
    GetEntities: () -> { [string]: any },
    GetStateMachines: () -> { [string]: any },
    InitClientListeners: () -> (),
    StartServiceManagerAPI: () -> (),
    HandleReplication: (entityId: string, changes: {[string]: any}, schema: {[string]: any}) -> (),
    RegisterEntityCommandCallback: (entityId: string, command: string, handler: (Player, ...any) -> ()) -> boolean,
    RegisterServerRequestCallback: (requestName: string, handler: (Player, ...any) -> any, aSync: boolean?) -> boolean,
    ServerCommandEntity: (entityId: string, command: string, ...any) -> (),
    ServerRequest: (requestName: string, ...any) -> any?,
    ServerRequestAsync: (requestName: string, ...any) -> (),
    BroadcastEntityCommand: (requestType: string, entityId: string, ...any) -> boolean,
    PoolEntity: (entityId: string) -> boolean,
    RegisterEventBus: (name: string) -> any,
    GetEventBus: (name: string) -> any?,
    FireEventBus: (name: string, ...any) -> (),
    AwaitEventBus: (name: string, timeout: number?) -> any?,
    UnregisterEventBus: (name: string) -> (),
    AttachServiceManager: () -> any?,
}
```

---

## 🏭 Factory Types

### `EntityFactory`
```luau
export type EntityFactory = {
    Register: (entityName: string, entityClassDefinition: any) -> (),
    get: (entityName: string, params: { [any]: any }?) -> any,
}
```

### `StateMachineFactory`
```luau
export type StateMachineFactory = {
    Register: (stateMachineName: string, class: StateMachineClass) -> (),
    get: (stateMachineName: string) -> StateMachineClass,
}
```

### `StateMachineInstance`
```luau
export type StateMachineInstance = {
    Id: string,
    Name: string,
    State: string,
    Context: {[any]: any},
    WaitSpan: number,
    TransitionCount: number,

    Start: (self: StateMachineInstance, params: { State: string, Args: {any}? }) -> (),
    ChangeState: (self: StateMachineInstance, params: { Name: string, Args: {any}? }) -> (),
    AddState: (self: StateMachineInstance, name: string, state: any, validOutcomes: {string}?) -> (),
    AddSubMachine: (self: StateMachineInstance, name: string, subMachineClass: any, config: any) -> (),
    Manage: (self: StateMachineInstance, object: Disposable) -> (),
    Finish: (self: StateMachineInstance) -> (),
    Fail: (self: StateMachineInstance, reason: string) -> (),
    Cancel: (self: StateMachineInstance) -> (),
    Destroy: (self: StateMachineInstance) -> (),
}
```

### `StateMachineClass`
```luau
export type StateMachineClass = {
    Extend: (definition: {[string]: any}) -> StateMachineClass,
    new: (params: {[string]: any}) -> StateMachineInstance,
    [any]: any,
}
```


---

## 🚀 Using `--!strict` with Framework Types

The standard pattern for a typed module that interacts with framework objects:

```luau
--!strict
local Types = require(game:GetService("ReplicatedStorage").RBXStateMachine.Types)

-- Declare local type aliases for brevity
type Entity     = Types.BaseEntity
type FSM        = Types.BaseStateMachine
type Disposable = Types.Disposable
type LogLevel   = Types.LogLevel

-- Typed factory function
local function createSession(playerId: string, instance: Instance): Entity
    return Orchestrator:CreateEntity({
        EntityClass = "PlayerSession",
        EntityId    = playerId,
        Context     = { Instance = instance },
    }) :: Entity
end

-- Typed event handler
local function onStateChange(fsm: FSM, newState: string, oldState: string)
    fsm:Log({ Level = "INFO" :: LogLevel, Message = "Transition: " .. oldState .. " -> " .. newState })
end
```

> [!TIP]
> Cast framework returns with `:: Types.BaseEntity` when the Orchestrator returns `any?`. This keeps `--!strict` happy while preserving type-narrowing for the rest of the function.

---

## ⚠️ Common Pitfalls

1. **Using `any` instead of specific types.** Annotating a parameter as `any` defeats the purpose of `--!strict`. Use `Types.BaseEntity` or `Types.BaseStateMachine` to get autocomplete and nil-safety.

2. **Casting away `nil` without a guard.** `Orchestrator.CreateEntity` returns `any?` — the `?` matters. Always check `if entity then` before using the result, or cast after a guard: `local e = Orchestrator:CreateEntity(...) :: Types.BaseEntity` only after confirming it is non-nil.

3. **Re-declaring types instead of importing.** Defining your own `type Entity = { Name: string, ... }` instead of using `Types.BaseEntity` leads to structural mismatches. Import the canonical type.

4. **Annotating `Disposable` fields as `Instance`.** `Manage` accepts all four `Disposable` shapes. If you annotate a variable as `Instance` when it might be a connection or function, you'll get type errors on the `Manage` call. Use `Types.Disposable` for catch-all cleanup collections.

---

## 🔗 See Also
- [API-BaseEntity](API-BaseEntity) — `PropertyDef`, `DefineSchema`, `Manage`, `UpdateEntity`
- [API-BaseStateMachine](API-BaseStateMachine) — `StateObject`, `Transition`, `SubStateConfig`, `AddState`
- [API-Scheduler](API-Scheduler) — `Task`, `ScheduleTaskParams`, `Scheduler`
