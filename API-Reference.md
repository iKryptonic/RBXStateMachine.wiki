# API Reference (Cheatsheet)

---

## 🛠️ Orchestrator
*   `CreateEntity(params)` -> `Entity`
*   `CreateStateMachine(params)` -> `FSM`
*   `GetEntity(id)` / `GetStateMachine(id)`
*   `GetEntities()` / `GetStateMachines()`
*   `DeleteEntity(id)` / `CancelStateMachine(id)`
*   `RegisterEntityCommand(id, cmd, h)` (Server)
*   `RegisterRequestHandler(name, h)` (Server)
*   `ServerCommandEntity(id, cmd, ...)` (Client)
*   `Request(name, ...)` (Client)
*   `PoolEntity(id)` / `GetPooledEntity(params)`
*   `RegisterEventBus(name)` / `FireEventBus(name, ...)` / `AwaitEventBus(name, timeout?)`

## 🧠 StateMachine
*   `Start(params)`
*   `ChangeState(params)` (or `fsm.State = x`)
*   `AddState(name, behavior, outcomes?)`
*   `AddSubMachine(name, class, config)`

## 🛡️ BaseEntity
*   `UpdateEntity(callerId?)` -> `bool`
*   `AcquireLock(callerId)` / `ReleaseLock(id)`
*   `SetContext(key, value)` (or call-syntax `entity({ k = v })`)

## ⚡ Scheduler
*   `Schedule(params)` -> `Task`
*   `Deschedule(name)`
*   `ExecuteTask(task)`

---

> [!TIP]
> Use the sidebar for detailed parameter definitions for each module.
