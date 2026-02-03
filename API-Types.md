# API: Types (Technical Reference)

This page provides the full technical specification for the Luau types exported by `Types.luau`. If you are using `--!strict` mode, you should reference these types to ensure compile-time safety.

---

## 🧾 Foundation Types

### `LogLevel`
Used by the internal Logger and Orchestrator.
```lua
type LogLevel = "INFO" | "WARN" | "ERROR" | "DEBUG"
```

### `Disposable`
Represents any object that can be cleaned up by the framework's `Manage()` system.
```lua
type Disposable = 
    Instance | 
    RBXScriptConnection | 
    { Destroy: (any) -> () } | 
    () -> () -- A cleanup function
```

---

## 🏛️ Entity Schema Types

### `PropertyDef`
Defines a single field in an Entity Registry.
```lua
type PropertyDef = {
    Type: string,       -- The expected Luau type (e.g. "number", "Vector3")
    Description: string?, -- Documentation for why this property exists
    Replicate: boolean?, -- If true, changes are synced to all clients
    Persist: boolean?    -- If true, changes are saved to the DataStore
}
```

---

## 🧠 StateMachine Types

### `StateObject`
The advanced definition for a state. 
```lua
type StateObject = {
    OnEnter: (fsm: any, ...any) -> (),     -- Logic to run when state starts
    OnHeartbeat: ((fsm: any, dt: number) -> ())?, -- Optional per-tick logic
    OnLeave: ((fsm: any) -> ())?,          -- Cleanup logic before exit
    Transitions: { Transition }?,          -- Automatic transition rules
}
```

### `Transition`
A rule handled by the StateMachine's internal update loop.
```lua
type Transition = {
    TargetState: string, -- State to jump to if condition is met
    Condition: (fsm: any, dt: number) -> boolean -- Validated every Priority ticks
}
```

### `SubStateConfig`
Config for Hierarchical Machines.
```lua
type SubStateConfig = {
    InitialState: string,
    Transitions: {
        OnCompleted: string, -- Map child :Finish() to this state
        OnFailed: string,    -- Map child :Fail() to this state
        OnCancelled: string? -- Map child :Cancel() to this state
    },
    StoreReference: string? -- Key in Context to store child instance
}
```

---

## ⚡ Scheduler Types

### `Task`
The runtime object created for every scheduled function.
```lua
type Task = {
    Name: string,
    Action: () -> (),
    NextRun: number,      -- Os.clock() time for next run
    Delay: number,        -- Seconds between runs
    IsRecurringTask: boolean,
    Priority: number,
    Event: string,        -- RunService signal name
    -- Performance Stats (ReadOnly)
    RunCount: number,
    TotalRunTime: number,
    MaxRunTime: number,
    CreationTime: number,
    Reset: () -> ()       -- Function to zero out performance stats
}
```

### `ScheduleTaskParams`
The table you pass to `Scheduler:Schedule()`.
```lua
type ScheduleTaskParams = {
    TaskName: string,
    TaskAction: () -> (),
    TaskExecutionDelay: number?, -- Initial delay before starting
    IsRecurringTask: boolean?,
    Priority: number?,
    Event: string?
}
```

---

## 💾 Persistence Config

### `PersistenceConfig`
Used to initialize the persistence layer during bootstrap.
```lua
type PersistenceConfig = {
    DataStoreName: string,
    Scope: string?,
    KeyPrefix: string?,
    EnableRetry: boolean?,
    RetryConfig: RetryConfig?,
}
```

### `RetryConfig`
Settings for exponential backoff on DataStore failure.
```lua
type RetryConfig = {
    enabled: boolean?,
    retries: number?,     -- Max attempts before giving up
    baseDelay: number?,   -- Wait time before first retry
    jitter: number?,      -- Randomization factor to prevent "Staggered Thundering Herd"
}
```

---

## 📡 Networking Types

### `DataStore`
The interface for the wrapped database object returned by `DataStoreHandler.get()`.
```lua
type DataStore = {
    CachingTime: number,
    RetryConfig: RetryConfig,
    GetAsync: (self: DataStore, Key: string) -> (boolean, any, string?),
    SetAsync: (self: DataStore, Key: string, value: any) -> (boolean, nil, string?),
    UpdateAsync: (self: DataStore, Key: string, transform: (any) -> any) -> (boolean, any, string?),
    -- ... plus Increment, Remove, and GetSorted
}
```
