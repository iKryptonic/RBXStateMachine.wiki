# Glossary

Definitions for the framework-specific terms used across RBXStateMachine docs and APIs.

> [!TIP]
> This glossary focuses on **RBXStateMachine meanings**, not generic textbook definitions. When a term has more than one framework-specific use (for example, `Priority` or `Version`), that nuance is called out directly.

---

## 🏛️ Core runtime terms

| Term | Definition |
| :--- | :--- |
| **Entity** | A schema-backed runtime object built on `BaseEntity`. It wraps data, optional `Instance` references, replication metadata, persistence hooks, and cleanup behavior. |
| **FSM** | Finite State Machine. In RBXStateMachine this usually means a `BaseStateMachine` instance that owns state changes, timing, lifecycle signals, and transition history. |
| **BehaviorTree** | A functional decision layer used alongside FSMs. Behavior trees compose reusable nodes such as `Selector`, `Sequence`, and `Condition` to decide what an FSM should do next. |
| **Registry** | The runtime catalog of compiled classes and/or live instances. Factory and dashboard systems use registries to discover entities, state machines, and supporting metadata. |
| **Factory** | The compiler and creation pipeline that turns definition modules into runtime classes, then creates or reuses Entity and FSM instances from those classes. |
| **Scheduler** | The frame-budgeted task runner that executes background work, task loops, and the global FSM stepping heartbeat without letting any one subsystem monopolize a frame. |
| **Heartbeat** | The recurring tick used to advance time-sensitive systems. RBXStateMachine centralizes FSM stepping instead of giving every machine its own uncontrolled loop. |
| **ServiceManager** | The framework's diagnostic dashboard. It exposes live views of tasks, FSMs, entities, network activity, persistence state, logs, profiler data, and more. |
| **Subsystem** | A root section inside ServiceManager, such as `TASKS`, `FSM`, `ENTITY`, `NETWORK`, `DATASTORE`, `INSIGHTS`, `CONSOLE`, `LOGS`, or `PROFILER`. |
| **ZAxisNavigator** | The layered navigation helper inside ServiceManager. It manages stack-like drill-down panels so the dashboard can move from summary rows into detailed inspection views. |
| **Drill-down** | A deeper inspection layer reached by clicking into a row, card, or summary view. ServiceManager drill-downs preserve context so you can move from high-level status to object-level detail. |

---

## 🧠 FSM and behavior terms

| Term | Definition |
| :--- | :--- |
| **State** | A named unit of behavior such as `Idle`, `Spinning`, or `Attack`. A state can be implemented as a compact function or as a table with lifecycle hooks. |
| **Transition** | A change from one state to another. Transitions can happen immediately, be delayed, be triggered by conditions, or be driven by a timeout. |
| **Context** | A runtime data table attached to an FSM or Entity. It carries references, flags, and parameters needed during execution, but it is not automatically the same thing as replicated or persisted schema data. |
| **WaitSpan** | A legacy-friendly FSM delay value that defers the next transition. In the rewritten runtime it is tied into the same state-duration timing model as `ScheduleTransition`. |
| **ScheduleTransition** | The framework-native API for delayed state changes. It schedules a future transition against the current state's elapsed time so the timer naturally cancels if the machine leaves that state first. |
| **Timeout** | A declarative state property that says how long the current object state may run before timeout behavior should fire. |
| **OnTimeout** | The handler or target outcome used when a state's `Timeout` expires. Depending on the state definition, this is typically a target state name or timeout behavior hook. |
| **Priority** | A numeric scheduling hint whose meaning depends on subsystem. For FSMs it controls how often a machine is stepped; for Scheduler tasks it affects how aggressively a task is surfaced for execution. |
| **BehaviorTree node** | A single operation inside a behavior tree, such as a composite, decorator, condition, or action. Nodes return statuses like success, failure, or running. |
| **Selector** | A behavior-tree composite that tries children in order and succeeds as soon as one child succeeds. Use it for fallback chains and priority choices. |
| **Sequence** | A behavior-tree composite that runs children in order and succeeds only if every child succeeds. Use it for ordered prerequisites or multi-step flows. |

---

## 🛡️ Entity, data, and persistence terms

| Term | Definition |
| :--- | :--- |
| **Schema** | The typed field contract for an Entity. Schema definitions control validation, defaults, replication, persistence eligibility, and the meaning of property writes. |
| **Snapshot** | A point-in-time data payload captured from the authoritative runtime. RBXStateMachine uses snapshots both for initial entity sync and for ServiceManager dashboard views. |
| **Replication** | The process of sending authoritative entity state from server to client. Only schema fields explicitly marked for replication are transmitted through the replication pipeline. |
| **Pool** | A reusable bucket of previously created objects. In RBXStateMachine, pooling usually means keeping entities or worker resources around for reuse instead of destroying and recreating them. |
| **Version** | A monotonic revision marker. For entities it is the commit counter used to order replicated updates; for persistence it may refer to the version field inside a saved envelope used for migration decisions. |
| **EntityPersistence** | The high-level save/load layer that serializes entity state into a persistence envelope and writes or reads that envelope through a DataStore wrapper. |
| **DataStoreHandler** | The lower-level DataStore wrapper that adds caching, write throttling, and optional retry behavior. It is the persistence transport layer beneath `EntityPersistence`. |

---

## 📡 Events, commands, and messaging terms

| Term | Definition |
| :--- | :--- |
| **Signal** | RBXStateMachine's lightweight custom event primitive. Signals power entity lifecycle events, FSM completion events, and many internal observer patterns without `BindableEvent` overhead. |
| **EventBus** | A named signal channel registered through the Orchestrator for decoupled inter-system communication. It lets unrelated systems publish and subscribe without taking direct dependencies on each other. |
| **Command** | A named instruction dispatched to an entity or system. In networking contexts this often means a client-to-server entity command; in gameplay terms it is a structured request to perform an action. |

---

## 🔗 See also

- [API Reference](API-Reference) — module index for every API page
- [Architecture](Architecture) — how the runtime pieces fit together
- [Replication Pipeline](Replication-Pipeline) — how snapshots and replicated deltas move through the system
- [Versioning](Versioning) — persistence envelope and migration details
- [FAQ](FAQ) — common setup and troubleshooting questions
