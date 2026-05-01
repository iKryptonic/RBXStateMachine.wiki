# API Reference (Cheatsheet)

Quick-reference for every public method in RBXStateMachine. Click module names for full documentation.

---

## 🛠️ [Orchestrator](API-Orchestrator)

### Lifecycle
| Method | Signature | Returns |
| :--- | :--- | :--- |
| `RegisterComponents` | `()` | `void` |
| `CreateEntity` | `(params: { EntityClass, EntityId, Context?, Persistent?, PersistenceKey? })` | `Entity?` |
| `CreateStateMachine` | `(params: { StateMachineClass, StateMachineId, Context? })` | `StateMachine?` |
| `GetEntity` | `(id: string)` | `Entity?` |
| `GetStateMachine` | `(id: string)` | `StateMachine?` |
| `GetEntities` | `()` | `{ [string]: Entity }` |
| `GetStateMachines` | `()` | `{ [string]: StateMachine }` |
| `DeleteEntity` | `(id: string)` | `void` |
| `DeleteAllEntities` | `()` | `void` |
| `CancelStateMachine` | `(id: string)` | `boolean` |
| `CancelAll` | `()` | `void` |
| `RetryStateMachine` | `(id: string)` | `void` |

### Networking (Client-Server)
| Method | Signature | Layer |
| :--- | :--- | :--- |
| `RegisterEntityCommandCallback` | `(entityId, command, handler)` | Shared |
| `RegisterServerRequestCallback` | `(requestName, handler, aSync?)` | Server |
| `ServerCommandEntity` | `(entityId, command, ...)` | Client |
| `ServerRequest` | `(requestName, ...)` → `any?` | Client |
| `ServerRequestAsync` | `(requestName, ...)` | Client |
| `BroadcastEntityCommand` | `(requestType, entityId, ...)` | Server |

### Client
| Method | Signature | Notes |
| :--- | :--- | :--- |
| `AttachServiceManager` | `()` | Client-only; attaches dev ServiceManager UI |

### Pooling
| Method | Signature | Returns |
| :--- | :--- | :--- |
| `PoolEntity` | `(id: string)` | `boolean` |

### Event Bus
| Method | Signature | Returns |
| :--- | :--- | :--- |
| `RegisterEventBus` | `(name: string)` | `Signal` |
| `GetEventBus` | `(name: string)` | `Signal?` |
| `FireEventBus` | `(name: string, ...any)` | `void` |
| `AwaitEventBus` | `(name: string, timeout?: number)` | `Signal?` |
| `UnregisterEventBus` | `(name: string)` | `void` |

---

## 🧠 [BaseStateMachine](API-BaseStateMachine)

### Core
| Method | Signature | Notes |
| :--- | :--- | :--- |
| `Extend` | `(definition: table)` | Factory: creates new FSM class |
| `RegisterStates` | `()` | **Must override** |
| `Start` | `(params: { State, Args? })` | Begins the FSM |
| `ChangeState` | `(params: { Name, Args? })` | Or `fsm.State = "X"` |
| `AddState` | `(name, state, validOutcomes?)` | Register a state |
| `AddSubMachine` | `(name, class, config)` | Hierarchical FSM |

### Completion
| Method | Signature | Notes |
| :--- | :--- | :--- |
| `Finish` | `()` | Fires `Completed` signal |
| `Fail` | `(reason: string)` | Fires `Failed` signal |
| `Cancel` | `()` | Fires `Cancelled` signal |

### Cleanup & Properties
| Property/Method | Type | Notes |
| :--- | :--- | :--- |
| `WaitSpan` | `number` | Delay next transition (consumed on use) |
| `State` | `string?` | Current state name |
| `IsActive` | `boolean` | Whether the FSM is running |
| `StateDuration` | `number` | Time in current state |
| `TotalDuration` | `number` | Time since Start() |
| `TransitionCount` | `number` | Total state changes |
| `Priority` | `number` | Execution priority (1=every frame, 2=every 2 frames, etc.) |
| `Manage` | `(object: Disposable)` → `Disposable` | Auto-cleanup on Destroy |
| `OnCleanup` | `()` | Override for custom teardown |
| `Destroy` | `()` | Full teardown |

### Static (Manual Stepping)
| Method | Signature | Notes |
| :--- | :--- | :--- |
| `DisableInternalLoop` | `()` | Stop the built-in `Heartbeat` loop |
| `EnableInternalLoop` | `()` | Re-enable the built-in `Heartbeat` loop |
| `Step` | `(dt: number)` | Manually advance all active FSMs by `dt` seconds |

### Signals
| Signal | Fires When |
| :--- | :--- |
| `Completed` | `Finish()` is called |
| `Failed` | `Fail()` is called |
| `Cancelled` | `Cancel()` is called |
| `StateChanged` | Any state transition |

---

## 🛡️ [BaseEntity](API-BaseEntity)

### Core
| Method | Signature | Returns |
| :--- | :--- | :--- |
| `UpdateEntity` | `(lockingCallerId?: string)` | `boolean` |
| `AcquireLock` | `(callerId: string)` | `boolean` |
| `ReleaseLock` | `(callerId: string)` | `boolean` |
| `SetContext` | `(key: any, value: any)` | `void` |
| `DefineSchema` | `(schema: { [string]: PropertyDef })` | `void` |
| `GetValidProperties` | `()` | `{ [string]: PropertyDef }` |
| `Serialize` | `()` | `{ [string]: any }` |
| `Deserialize` | `(data: { [string]: any })` | `void` |

### Properties
| Property | Type | Notes |
| :--- | :--- | :--- |
| `Name` | `string` | Entity display name |
| `ClassName` | `string` | Class definition name |
| `Instance` | `Instance` | Underlying Roblox Instance |
| `IsValid` | `boolean` | Whether entity is active |
| `OwnerId` | `string?` | Owner metadata |
| `Version` | `number` | Commit version counter |

### Lifecycle
| Method | Signature | Notes |
| :--- | :--- | :--- |
| `Manage` | `(object: Disposable)` → `Disposable` | Auto-cleanup on Destroy |
| `OnCleanup` | `()` | Override for custom teardown |
| `ApplyChanges` | `(changes: { [string]: any })` | **Override required** for mutability |
| `Destroy` | `()` | Full teardown |

### Signals
| Signal | Fires When |
| :--- | :--- |
| `StateUpdated` | `UpdateEntity()` commits |
| `Destroyed` | Entity is destroyed |

---

## ⚡ [Scheduler](API-Scheduler)

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `Initialize` | `(settings?: table)` | `Scheduler` |
| `Start` | `()` | `void` |
| `Schedule` | `(params: ScheduleTaskParams)` | `Task?` |
| `Deschedule` | `(name: string)` | `void` |
| `ExecuteTask` | `(taskOrName: string \| Task)` | `void` |
| `GetTask` | `(name: string)` | `Task?` |
| `GetTaskCount` | `()` | `number` |
| `ResetTask` | `(name: string)` | `void` |
| `Clear` | `()` | `void` |
| `GetSyncData` | `()` | `table` (Server) |
| `GenerateKey` | `()` | `string` (GUID) |
| `PrunePool` | `()` | `void` |
| `CheckAdmin` | `(player: Player)` | `boolean` |
| `Stop` | `()` | `void` |
| `AddToHistory` | `(task: Task)` | `void` |

---

## 📣 [Signal](API-Signal)

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `new` | `()` | `Signal` |
| `Connect` | `(handler: (...any) -> ())` | `Connection` |
| `Once` | `(handler: (...any) -> ())` | `Connection` |
| `Fire` | `(...any)` | `void` |
| `Wait` | `()` | `...any` |
| `Destroy` | `()` | `void` |

### Connection
| Method | Signature | Notes |
| :--- | :--- | :--- |
| `Disconnect` | `()` | Unsubscribes the handler; safe to call multiple times |

---

## 🌳 [BehaviorTree](API-BehaviorTree)

| Node | Signature | Returns |
| :--- | :--- | :--- |
| `Selector` | `(children: {Node})` | `Node` (succeeds if any child succeeds) |
| `Sequence` | `(children: {Node})` | `Node` (succeeds if all children succeed) |
| `Inverter` | `(child: Node)` | `Node` (flips result) |
| `Succeeder` | `(child: Node)` | `Node` (always Success) |
| `Condition` | `(predicate: (fsm) -> boolean)` | `Node` |
| `SetState` | `(name: string)` | `Node` |

---

## 💾 [EntityPersistence](API-EntityPersistence)

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `Save` | `(entity, key, metadata?)` | `(boolean, string?)` |
| `Load` | `(entity, key)` | `(boolean, table?, string?)` |
| `Delete` | `(key: string)` | `(boolean, string?)` |
| `Update` | `(key, mutateFn)` | `(boolean, string?)` |

---

## 🗄️ [DataStoreHandler](API-DataStoreHandler)

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `get` | `(name, scope?, ordered?)` | `DataStoreWrapper` |
| `ResetAccessCount` | `()` | `void` |

### DataStoreWrapper
| Method | Signature | Returns |
| :--- | :--- | :--- |
| `GetAsync` | `(key: string)` | `(boolean, any, string?)` |
| `SetAsync` | `(key, value)` | `(boolean, nil, string?)` |
| `UpdateAsync` | `(key, transformFn)` | `(boolean, any, string?)` |
| `IncrementAsync` | `(key, delta)` | `(boolean, number?, string?)` |
| `RemoveAsync` | `(key: string)` | `(boolean, any, string?)` |
| `EnableRetry` | `(enabled: boolean)` | `void` |
| `SetCachingTime` | `(seconds: number)` | `void` |
| `SetRetryConfig` | `(config: RetryConfig?)` | `void` |

---

## 🪵 [Logger](API-Logger)

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `new` | `(params: { Name?: string })` | `LoggerInstance` |
| `Log` | `(params: { Level, Message, OperationId?, Data? })` | `void` |
| `GetHistory` | `()` | `{LogEntry}` |

---

## 🧩 [Factory](API-Factory)

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `Initialize` | `(Util)` | `void` |
| `Get` | `(typeName, name)` | `class table` |
| `GetAll` | `(typeName)` | `{ [string]: class }` |
| `CompileFolder` | `(folder: Folder)` | `void` |
| `CreateEntity` | `(params)` | `Entity?` |
| `CreateStateMachine` | `(params)` | `StateMachine?` |

---

> [!TIP]
> For full parameter details, return types, and use-case guidance, click the module name to visit its dedicated page. For type definitions, see [API Types](API-Types).

---

## 📡 [NetworkManager](API-NetworkManager)

NetworkManager is the internal RPC layer. You typically interact with it through Orchestrator methods (`ServerRequest`, `BroadcastEntityCommand`, `RegisterEntityCommandCallback`, etc.) rather than directly. See [API-NetworkManager](API-NetworkManager) for the full surface and [Replication-Pipeline](Replication-Pipeline) for the data-flow diagram.

---

## 🎭 [ActorPool](API-ActorPool)

Round-robin parallel job dispatcher built on Roblox Actors.

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `new` | `(workers: { Actor })` | `ActorPool` |
| `Submit` | `(job: { name: string, input: any })` | `{ ok: boolean, output: any?, error: string? }` |

> [!NOTE]
> Pool capacity equals the number of `workers` passed to `new()`. This is fixed at construction — it is not a runtime setting. See [API-ActorPool](API-ActorPool) and [Pooling-Strategy](Pooling-Strategy).

---

## 🔧 [ServiceManager](API-ServiceManager)

Client-only dev/debug sidecar UI. Attach it with `Orchestrator:AttachServiceManager()`. See [API-ServiceManager](API-ServiceManager) for all 8 public methods.

| Method | Signature | Notes |
| :--- | :--- | :--- |
| `GetOrchestrator` | `()` | Returns Orchestrator reference |
| `GetFactory` | `()` | Returns Factory reference |
| `Request` | `(requestName, ...)` | Typed server request |
| `GetServerSyncData` | `()` | Latest server sync payload |
| `CreateEntityFromFactory` | `(classOrName, params)` | Client-side entity creation |
| `CreateStateMachineFromFactory` | `(classOrName, params)` | Client-side FSM creation |
| `ClearConnections` | `(connections?)` | Disconnect and nil an array of connections |
| `Toast` | `(Message, Type?)` | Show a toast notification |

---

## 📖 Concept Pages

| Page | What You'll Find |
| :--- | :--- |
| [Architecture](Architecture) | System overview, bootstrap flow, component relationships |
| [Hierarchical-FSM](Hierarchical-FSM) | `AddSubMachine` patterns, nested state machines |
| [Replication-Pipeline](Replication-Pipeline) | Entity replication, NetworkManager internals |
| [Pooling-Strategy](Pooling-Strategy) | `PoolEntity` patterns, ActorPool design |
| [Performance-Tuning](Performance-Tuning) | FrameBudget, Priority, ActorPool sizing, profiling |
| [Best-Practices](Best-Practices) | Anti-patterns, recommended patterns |
| [Production-Readiness](Production-Readiness) | Security, DataStore, logging in production |
| [Debugging](Debugging) | ServiceManager, log inspection, FSM visualizer |
| [Versioning](Versioning) | Entity `Version`, schema migration |
| [FAQ](FAQ) | Common questions and gotchas |

---

## 🔗 See Also

- [API-Settings](API-Settings) — framework configuration and tuning recipes
- [API-Types](API-Types) — shared type definitions
- [Architecture](Architecture) — how all components fit together
- [Best-Practices](Best-Practices) — recommended patterns and anti-patterns
