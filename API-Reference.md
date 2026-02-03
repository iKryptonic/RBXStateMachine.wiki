# API Reference (Cheatsheet)

This is a high-level summary of the framework's methods. For deep dives into logic and edge cases, click the links in the sidebar.

---

## 🛠️ Orchestrator (The Factory)

| Method | Signature | Returns | Description |
| :--- | :--- | :--- | :--- |
| `RegisterComponents` | `()` | `void` | Compiles registries and Implementation modules. |
| `CreateEntity` | `(params)` | `Entity` | [Authoritative creator](API-BaseEntity). Returns existing if ID exists. |
| `CreateStateMachine`| `(params)` | `FSM` | [Logic creator](API-BaseStateMachine). |
| `Sync` | `(player)` | `void` | (Server) Force sends current entity snapshots to a player. |
| `PoolEntity` | `(id)` | `void` | Moves an entity to the [High Performance Pool](API-Orchestrator#pooling). |

---

## 🧠 StateMachine (The Logic)

| Method | Signature | Returns | Description |
| :--- | :--- | :--- | :--- |
| `Start` | `(params)` | `void` | Begins the FSM Heartbeat loop. |
| `ChangeState` | `(params)` | `void` | Triggers a transition (manual or via `.State`). |
| `AddState` | `(n, s, v)` | `void` | Registers a function or StateObject. |
| `AddSubMachine` | `(n, c, x)`| `void` | Adds a [Hierarchical FSM](API-BaseStateMachine#sub-machines). |
| `Manage` | `(obj)` | `obj` | Tracks objects for automated cleanup. |

---

## 🛡️ BaseEntity (The Body)

| Method | Signature | Returns | Description |
| :--- | :--- | :--- | :--- |
| `UpdateEntity` | `(callerId?)` | `boolean` | [Transactional commit](API-BaseEntity#update-lifecycle) of staged changes. |
| `AcquireLock` | `(callerId)` | `boolean` | Locks the entity from other mutations. |
| `Manage` | `(obj)` | `obj` | Cleanup automation (connection/instances). |
| `Destroy` | `()` | `void` | Full cleanup of proxy and managed objects. |

---

## ⚡ Scheduler (The Timing)

| Method | Signature | Returns | Description |
| :--- | :--- | :--- | :--- |
| `Schedule` | `(params)` | `Task?` | Adds a [Budgeted Task](API-Scheduler) to the heap. |
| `Deschedule` | `(name)` | `void` | Removes a pending task by name. |
| `ExecuteTask` | `(task)` | `void` | Runs immediately (Bypasses budget). Use with caution. |
| `Start` | `()` | `void` | Connects the Scheduler to RunService events. |

---

## 💾 Persistence & Data

| Method | Signature | Returns | Description |
| :--- | :--- | :--- | :--- |
| `get` | `(name, sc, ord)`| `DBStore` | Returns a [Safeguarded Database](API-DataStoreHandler). |
| `Save` | `(ent, key)` | `boolean` | Serializes and saves persistent entity fields. |
| `Load` | `(ent, key)` | `(ok, d, e)`| Fetches and deserializes data into an entity. |

---

## 📡 Signals & Events

| Method | Signature | Returns | Description |
| :--- | :--- | :--- | :--- |
| `Connect` | `(handler)` | `Conn` | Listen for a signal. |
| `Fire` | `(...args)` | `void` | Firing is **Asynchronous** (`task.spawn`). |
| `Once` | `(handler)` | `Conn` | Fires then self-destructs. |
| `Wait` | `()` | `...args` | Yields current thread until fired. |

---

> [!TIP]
> **Ergonomic Shorthands**:
> - `fsm.State = "Foo"` → Equivalent to `fsm:ChangeState({ Name = "Foo" })`
> - `entity.Prop = val` → Stages a change. You **must** call `entity:UpdateEntity()` to commit.
> - `entity({ Key = Val })` → Sets non-schema data in the entity's internal `Context`.
