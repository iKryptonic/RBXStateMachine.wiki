# Glossary & Terminology

A quick reference for the key terms and concepts used throughout the RBXStateMachine framework and documentation.

---

## 🏛️ Core Concepts

| Term | Definition |
| :--- | :--- |
| **Brain** | Nickname for `BaseStateMachine`. The decision-making layer that controls state transitions. |
| **Body** | Nickname for `BaseEntity`. The data layer that wraps a Roblox `Instance` and manages schema-validated properties. |
| **Pulse** | Nickname for `Scheduler`. The frame-budgeted task runner that ensures performance-safe execution of background work. |
| **Kernel** | The `Orchestrator`. The central manager for all entities, state machines, networking, and lifecycle events. |
| **Pillar** | One of the four core subsystems: Orchestrator, BaseStateMachine, BaseEntity, Scheduler. |

---

## 📐 Architecture Terms

| Term | Definition |
| :--- | :--- |
| **Kernel-Subsystem Architecture** | The design pattern where the Orchestrator acts as an operating-system-like kernel managing all subsystems. |
| **Registry** | The schema definition (data contract) for an entity or state machine class — defines *what* a component is. |
| **Implementation** | The behavior code (methods) attached to a registered class — defines *how* a component acts. |
| **Registry-Implementation Split** | The separation of schema definitions from behavioral logic, enabling hot-swapping and A/B testing. |
| **Server-Authoritative** | The design principle where the server is the single source of truth. Clients receive replicated data but cannot commit changes. |
| **Composition over Inheritance** | The design choice of loosely coupling entities and state machines rather than using deep OOP inheritance hierarchies. |

---

## 🧠 StateMachine Terms

| Term | Definition |
| :--- | :--- |
| **FSM** | Finite State Machine. A logic controller that transitions between discrete states. |
| **HFSM** | Hierarchical Finite State Machine. An FSM with nested sub-machines for complex behavior decomposition. |
| **State** | A discrete behavior within a state machine (e.g., `Idle`, `Patrol`, `Attack`). Can be a function or a `StateObject`. |
| **StateObject** | A table-based state definition with lifecycle hooks: `OnEnter`, `OnHeartbeat`, `OnLeave`, and optional `Transitions`. |
| **Transition** | A change from one state to another, optionally constrained by `validOutcomes`. |
| **WaitSpan** | A delay (in seconds) before a state transition executes. Consumed on use. |
| **Valid Outcomes** | An optional whitelist of states that a given state is allowed to transition to. |
| **Terminal State** | A state that ends the state machine (triggers `Finish()`, `Fail()`, or `Cancel()`). Defined via the `terminalStates` table in `Extend()`. |
| **Sub-Machine** | A child state machine nested within a parent via `AddSubMachine()`. Enables HFSM composition. |
| **Context Shadowing** | The mechanism where `fsm.SomeKey` automatically resolves through `fsm.Context` if the key isn't a built-in method or field. |
| **Property Hierarchy** | The lookup order: built-in fields → class methods → Context keys. |
| **Transition Token** | An internal counter that invalidates previously queued `WaitSpan` transitions when a new `ChangeState` is called. |
| **Priority (FSM)** | Execution frequency of a state machine in the centralized heartbeat loop. `1` = every frame, `2` = every 2nd frame, etc. Defined via `Priorities` static table or per-instance. |
| **Centralized Loop** | The single `RunService.Heartbeat` connection managed by `BaseStateMachine` that iterates all active FSMs, replacing per-instance connections. |

---

## 🛡️ Entity Terms

| Term | Definition |
| :--- | :--- |
| **Schema** | The set of typed, validated property definitions for an entity class (e.g., `Health: number`, `IsOpen: boolean`). |
| **Proxy** | The entity object that intercepts property reads/writes and validates them against the schema. |
| **Commit** | The act of calling `UpdateEntity()` to finalize staged property changes and trigger replication. |
| **Delta Replication** | Only changed (dirty) properties are sent to clients, not the full entity state. |
| **Staged Changes** | Property modifications that have been applied to the proxy but not yet committed via `UpdateEntity()`. |
| **Lock** | A mechanism (`AcquireLock` / `ReleaseLock`) to prevent concurrent `UpdateEntity()` calls from competing systems. |
| **Immutable Entity** | An entity without an `ApplyChanges` override. `UpdateEntity()` returns `false` for immutable entities. |
| **Persistent Entity** | An entity created with `Persistent = true` that auto-saves to DataStore on commits and deletion. |
| **Context** | Non-schema, non-replicated data attached to an entity via `SetContext()`. Used for runtime-only metadata. |
| **Version** | An entity's commit counter (incremented on each `UpdateEntity()` call). Used for ordering replication packets on the client. |
| **StaticInit** | An optional static hook (`ClassName.StaticInit(Util)`) called once when the entity class is first compiled by the Factory. |
| **Replication Configuration** | Per-entity settings via `Definition.Replication = { Enabled, RateLimit }` controlling whether and how frequently property changes are broadcast. |

---

## ⚡ Scheduler Terms

| Term | Definition |
| :--- | :--- |
| **Frame Budget** | The maximum time (in seconds) the scheduler is allowed to spend executing tasks per frame. Default: `0.005s` (5ms). |
| **Priority** | A numeric weight determining execution order. Higher values get earlier `NextRun` timestamps via weighted calculation. |
| **Aging** | The mechanism where higher-priority tasks get earlier `NextRun` via `PriorityWeight`, ensuring they execute before lower-priority tasks. |
| **Recurring Task** | A task that re-schedules itself after each execution (`IsRecurringTask = true`). |
| **Heap** | The priority queue data structure used internally to order tasks by effective priority. |

---

## 📡 Networking Terms

| Term | Definition |
| :--- | :--- |
| **Entity Command** | A fire-and-forget message from client to server targeting a specific entity (`ServerCommandEntity`). |
| **Request / ServerRequest** | A yielding client-to-server call that returns a response (`ServerRequest` / `RegisterServerRequestCallback`). Also: `ServerRequestAsync` (fire-and-forget variant). |
| **ServiceManager** | The server-side remote API that exposes framework state for tooling and debugging. |
| **Event Bus** | A global named signal for decoupled inter-system communication (`RegisterEventBus` / `FireEventBus`). |
| **Snapshot** | A full entity state dump sent from server to client on initial connection. |
| **Replication Pipeline** | The system that automatically syncs replicated schema fields from server to connected clients. |

---

## 💾 Persistence Terms

| Term | Definition |
| :--- | :--- |
| **Persistence Envelope** | The versioned wrapper (`{ version, updatedAt, data, meta }`) around saved entity data. |
| **Key Prefix** | A configurable string prepended to all DataStore keys (default: `"Entity"`). |
| **Throttle** | The built-in 7-second minimum interval between write operations on the same DataStore key. |
| **Retry / Backoff** | Optional exponential-backoff retry behavior for failed DataStore operations. |
| **Serialize / Deserialize** | The process of converting entity schema fields to/from a saveable Lua table. |

---

## 🔧 Framework Terms

| Term | Definition |
| :--- | :--- |
| **Factory** | The internal registry compiler that turns module definitions into runtime class tables. |
| **CompileFolder** | A Factory method that compiles all `ModuleScript` children of a named folder (`Entity`/`StateMachine`) into registered class tables. |
| **Manage()** | Registers a disposable object (connection, instance, function) for automatic cleanup on `Destroy()`. |
| **Disposable** | Any object that can be cleaned up: `Instance`, `RBXScriptConnection`, table with `:Destroy()`, or a function. |
| **Pooling** | Deactivating entities for later reuse instead of destroying and recreating them. |
| **Bootstrap** | The initialization phase where `Orchestrator:RegisterComponents()` sets up the runtime. |

---

> [!TIP]
> If you encounter a term not listed here, check the [API Types](API-Types) page for the formal type definition, or the [Architecture](Architecture) page for conceptual explanations.

---

## 🔗 See Also

- [API: Types](API-Types) — formal type definitions for all framework data structures
- [Architecture](Architecture) — conceptual explanations of the subsystems these terms describe
- [Registration Guide](Registration-Guide) — practical usage of Entity, FSM, Schema, and Context terms
- [Best Practices](Best-Practices) — patterns and anti-patterns that use these concepts
- [API Reference](API-Reference) — quick-reference method signatures across all components
