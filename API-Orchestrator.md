# API: Orchestrator



The **Orchestrator** is the framework kernel. It boots the runtime, exposes Factory/Network/Scheduler services, and owns the high-level lifecycle API.



> [!IMPORTANT]

> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/init.luau` in the rewritten framework.



---



## 🎯 Overview



`Orchestrator:RegisterComponents()` is still the one-call bootstrap, but the developer dashboard is now **lazy-launched**:



- `RegisterComponents()` bootstraps the framework and, on the server, registers ServiceManager snapshot handlers.

- `Orchestrator:StartServiceManager()` initializes and shows the dashboard only when you actually want it.

- `Orchestrator:GetServiceManager()` returns the cached ServiceManager module, or `nil` if it has not been started.



---



## 🏗️ Bootstrap & Dashboard



### `RegisterComponents()`

Initializes Logger, NetworkManager, Factory, Scheduler, shared globals, replication callbacks, and entity snapshot wiring.



Server behavior:

- starts the Scheduler

- hooks `GlobalStateMachineHeartbeat`

- registers entity snapshot callbacks

- registers `ServiceManager.RegisterServerHandlers(self)` once and caches the module in `_serviceManager`



Client behavior:

- starts the Scheduler

- wires replication listeners

- creates the pending-update buffer

- pulls the initial entity snapshot from the server



Idempotent and re-entrance guarded.



### `StartServiceManager()`

Lazily starts the client dashboard.



```lua

local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)

FSM.Orchestrator:RegisterComponents()



local serviceManager = FSM.Orchestrator:StartServiceManager()

```



Behavior:

- returns the existing `_serviceManager` if already started

- otherwise requires `script.ServiceManager`

- calls `ServiceManager.Initialize(self)`

- calls `ServiceManager.Show()`

- stores and returns the module



Use this in Studio/dev bootstraps instead of eagerly attaching the dashboard during startup.



### `GetServiceManager()`

Returns the cached ServiceManager module reference.



```lua

local serviceManager = FSM.Orchestrator:GetServiceManager()

if serviceManager then

    serviceManager.Toggle()

end

```



Returns `nil` if the dashboard has not been started yet.



---



## 📦 Entity API



| Method | Summary |

| :--- | :--- |

| `CreateEntity(params)` | Create or retrieve an entity instance |

| `GetEntity(id)` | Get active entity by ID |

| `GetEntities()` | Snapshot of active entities |

| `DeleteEntity(id)` | Destroy one entity |

| `DeleteAllEntities()` | Destroy all entities |

| `PoolEntity(id)` | Move entity into its class pool |



`CreateEntity()` forwards to `Factory.CreateEntity()`; duplicate IDs return the existing instance and log a warning in Factory.



---



## 🧠 StateMachine API



| Method | Summary |

| :--- | :--- |

| `CreateStateMachine(params)` | Create or retrieve a state machine |

| `GetStateMachine(id)` | Get active FSM by ID |

| `GetStateMachines()` | Snapshot of active FSMs |

| `CancelStateMachine(id)` | Cancel one FSM |

| `RetryStateMachine(id)` | Recreate an FSM from its old context |

| `CancelAll()` | Cancel all active FSMs |



`RetryStateMachine()` deep-clones the old context before recreating the machine.



---



## 📡 Networking API



| Method | Layer | Summary |

| :--- | :--- | :--- |

| `RegisterEntityCommandCallback(entityId, command, handler)` | Shared | Register entity command handler |

| `ServerCommandEntity(entityId, command, ...)` | Client | Fire entity command to server |

| `RegisterServerRequestCallback(name, handler, isAsync?)` | Server | Register named RPC handler |

| `ServerRequest(name, ...)` | Client | Sync request/response |

| `ServerRequestAsync(name, ...)` | Client | Fire-and-forget request |

| `BroadcastEntityCommand(requestType, entityId, ...)` | Server | Broadcast command to all clients |



Security note: entity/server request handlers are application-owned. The framework does **not** add permission validation for you.



---



## 📢 EventBus API



| Method | Summary |

| :--- | :--- |

| `RegisterEventBus(name)` | Create or return named bus |

| `GetEventBus(name)` | Read existing bus |

| `FireEventBus(name, ...)` | Fire named bus |

| `AwaitEventBus(name, timeout?)` | Yield until bus exists |

| `UnregisterEventBus(name)` | Remove bus reference |



---



## 🚀 Recommended startup sequence



### Server bootstrap



```lua

local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)

FSM.Orchestrator:RegisterComponents()

```



### Client bootstrap (with lazy dashboard launch)



```lua

local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)

FSM.Orchestrator:RegisterComponents()



if game:GetService("RunService"):IsStudio() then

    FSM.Orchestrator:StartServiceManager()

end

```



---



## 📋 Method Inventory



| Category | Methods |

| :--- | :--- |

| Bootstrap | `RegisterComponents`, `StartServiceManager`, `GetServiceManager` |

| Entity | `CreateEntity`, `GetEntity`, `GetEntities`, `DeleteEntity`, `DeleteAllEntities`, `PoolEntity` |

| FSM | `CreateStateMachine`, `GetStateMachine`, `GetStateMachines`, `CancelStateMachine`, `RetryStateMachine`, `CancelAll` |

| Network | `RegisterEntityCommandCallback`, `ServerCommandEntity`, `RegisterServerRequestCallback`, `ServerRequest`, `ServerRequestAsync`, `BroadcastEntityCommand` |

| EventBus | `RegisterEventBus`, `GetEventBus`, `FireEventBus`, `AwaitEventBus`, `UnregisterEventBus` |



---



## ⚠️ Notes



- `StartServiceManager()` is the new dashboard entry point.

- `GetServiceManager()` only returns something after the dashboard has been registered or started.

- `RegisterComponents()` still performs server-side ServiceManager handler registration automatically.

- The old eager-attach workflow should be replaced with lazy startup in docs and examples.



---



## 🔗 See Also



- [API: ServiceManager](API-ServiceManager)

- [API: Factory](API-Factory)

- [Architecture](Architecture)

- [Getting Started](Getting-Started)

