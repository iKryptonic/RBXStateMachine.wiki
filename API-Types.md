# API: Types (Technical Reference)

This page provides the technical specification for the Luau types exported by the framework.

> [!IMPORTANT]
> **Source of truth**: `FSM/Orchestrator/Core/Types.luau`.
> This page is intended to mirror that file’s exported types. If there is ever a mismatch, trust the code.

---

## 🧾 Foundation Types

### `LogLevel`
```lua
export type LogLevel = "INFO" | "WARN" | "ERROR" | "DEBUG"
```

### `BehaviorTreeStatus`
```lua
export type BehaviorTreeStatus = "Success" | "Failure" | "Running"
```

### `Disposable`
```lua
export type Disposable = Instance | RBXScriptConnection | { Destroy: (any) -> () } | () -> ()
```

---

## 📣 Signal Types

### `Signal`
```lua
export type Signal = {
    Connect: (self: any, handler: (...any) -> ()) -> any,
    Once: (self: any, handler: (...any) -> ()) -> any,
    Fire: (self: any, ...any) -> (),
    Wait: (self: any) -> ...any,
    Destroy: (self: any) -> (),
}
```

---

## 🏛️ Entity Schema Types

### `PropertyDef`
Defines a single field in an Entity Registry.
```lua
export type PropertyDef = {
    Type: string,       -- Luau/Roblox type (e.g. "number", "Vector3", "Part")
    Description: string?, 
    Replicate: boolean?, -- Sync S -> C
    Persist: boolean?    -- Save to DataStore
}
```

---

## 🛡️ Entity Types

### `BaseEntity`
```lua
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

---

## 🧠 StateMachine Types

### `StateObject`
```lua
export type StateObject = {
    Machine: BaseStateMachine?,
    OnEnter: (any, ...any) -> (),
    OnHeartbeat: ((any, number) -> ())?,
    OnLeave: ((any) -> ())?,
    Transitions: { Transition }?, 
}
```

### `Transition`
```lua
export type Transition = {
    TargetState: string,
    Condition: (fsm: any, dt: number) -> boolean
}
```

### `SubStateConfig`
```lua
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

### `State`
```lua
export type State = ((any, ...any) -> (() -> ())?) | StateObject
```

### `BaseStateMachine`
```lua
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

---

## ⚡ Scheduler Types

### `Task`
```lua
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

### `ScheduleTaskParams`
```lua
export type ScheduleTaskParams = {
    TaskName: string,
    TaskAction: () -> (),
    TaskExecutionDelay: number?,
    IsRecurringTask: boolean?,
    Priority: number?,
    Event: string?
}
```

### `Scheduler`
```lua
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
```lua
export type PersistenceConfig = {
    DataStoreName: string,
    Scope: string?,
    KeyPrefix: string?,
    DataStoreHandler: any,
    EnableRetry: boolean?,
    RetryConfig: any?,
}
```

### `EntityPersistence`
```lua
export type EntityPersistence = {
    Save: (self: EntityPersistence, entity: any, key: string, metadata: { [string]: any }?) -> (boolean, string?),
    Load: (self: EntityPersistence, entity: any, key: string) -> (boolean, { [string]: any }?, string?),
    Delete: (self: EntityPersistence, key: string) -> (boolean, string?),
    Update: (self: EntityPersistence, key: string, mutateFn: (data: { [string]: any }) -> { [string]: any }) -> (boolean, string?),
}
```

---

## 🗄️ DataStore Types

### `RetryConfig`
```lua
export type RetryConfig = {
    enabled: boolean?,
    retries: number?,
    baseDelay: number?,
    jitter: number?,
}
```

### `DataStore`
```lua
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
```lua
export type DataStoreHandler = {
    ResetAccessCount: () -> (),
    get: (databaseName: string, scope: string?, orderedBool: boolean?) -> DataStore
}
```

---

## 🧾 Logger Types

### `LogEntry`
```lua
export type LogEntry = {
    Timestamp: number,
    OperationId: string?,
    Level: LogLevel,
    Message: string,
    Data: any?
}
```

### `LoggerInstance` / `LoggerStatic`
```lua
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

---

## 🕸️ Orchestrator Types

### `Orchestrator`
```lua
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
```lua
export type EntityFactory = {
    Register: (entityName: string, entityClassDefinition: any) -> (),
    get: (entityName: string, params: { [any]: any }?) -> any,
}
```

### `StateMachineFactory`
```lua
export type StateMachineFactory = {
    Register: (stateMachineName: string, class: StateMachineClass) -> (),
    get: (stateMachineName: string) -> StateMachineClass,
}
```

### `StateMachineInstance`
```lua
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
```lua
export type StateMachineClass = {
    Extend: (definition: {[string]: any}) -> StateMachineClass,
    new: (params: {[string]: any}) -> StateMachineInstance,
    [any]: any,
}
```
