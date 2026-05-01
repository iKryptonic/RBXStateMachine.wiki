# API Reference

The API reference is the index for every `API-*.md` page in the RBXStateMachine wiki. Use it when you know the subsystem you need, but not yet which dedicated page to open.

![API Pages](https://img.shields.io/badge/API-16_pages-blue)
![Strict Luau](https://img.shields.io/badge/Luau---!strict-0ea5e9)
![Dashboard](https://img.shields.io/badge/ServiceManager-9_subsystems-8a2be2)

> [!TIP]
> For setup and conceptual walkthroughs, start with [Getting Started](Getting-Started), [Quick Start](Quick-Start), or [Architecture](Architecture). For terminology, use [Glossary](Glossary).

---

## 🔎 Quick lookup

| If you need to... | Start here |
| :--- | :--- |
| Bootstrap the framework and create runtime objects | [API: Orchestrator](API-Orchestrator) |
| Understand how classes are compiled and registered | [API: Factory](API-Factory) |
| Author states, transitions, and timers | [API: BaseStateMachine](API-BaseStateMachine) |
| Build schema-backed data models | [API: BaseEntity](API-BaseEntity) |
| Schedule work under a frame budget | [API: Scheduler](API-Scheduler) |
| Debug live state in the dashboard | [API: ServiceManager](API-ServiceManager) |
| Work with persistence and DataStores | [API: EntityPersistence](API-EntityPersistence), [API: DataStoreHandler](API-DataStoreHandler) |

---

## 🏗️ Core runtime

| Page | What it covers |
| :--- | :--- |
| [API: Orchestrator](API-Orchestrator) | Runtime bootstrap, object creation, lookup, cancellation, networking wrappers, and ServiceManager launch hooks. |
| [API: Factory](API-Factory) | Module compilation, class lookup, registry ownership, and entity/FSM creation or reuse. |
| [API: BaseStateMachine](API-BaseStateMachine) | State registration, transitions, lifecycle signals, hierarchical FSMs, `WaitSpan`, `ScheduleTransition`, and `Timeout`. |
| [API: BaseEntity](API-BaseEntity) | Schema validation, staged updates, locking, serialization, replication, and cleanup. |
| [API: Scheduler](API-Scheduler) | Frame-budgeted task execution, priority handling, task lifecycle, metrics, and heartbeat integration. |

---

## 🌳 AI, events, and networking

| Page | What it covers |
| :--- | :--- |
| [API: BehaviorTree](API-BehaviorTree) | Functional behavior-tree nodes such as `Selector`, `Sequence`, `Condition`, and `SetState`. |
| [API: Signal](API-Signal) | Lightweight event primitive used throughout the framework for connections, one-shots, and waits. |
| [API: NetworkManager](API-NetworkManager) | Remotes, request/response plumbing, entity commands, event-bus telemetry, and structured remote activity. |
| [API: ServiceManager](API-ServiceManager) | Dashboard boot flow, subsystem layout, snapshot model, drill-downs, and client/server inspection behavior. |
| [API: Logger](API-Logger) | Structured logging, history buffers, level filtering, and component-scoped loggers. |

---

## 💾 Persistence, scaling, and configuration

| Page | What it covers |
| :--- | :--- |
| [API: EntityPersistence](API-EntityPersistence) | Entity save/load envelopes, persistence manager behavior, and DataStore integration patterns. |
| [API: DataStoreHandler](API-DataStoreHandler) | Safe DataStore wrapper with throttling, caching, retry, and wrapper-level configuration. |
| [API: ActorPool](API-ActorPool) | Round-robin Actor workers for CPU-bound parallel jobs that stay out of the main thread. |
| [API: Settings](API-Settings) | Runtime tuning knobs for logging, scheduling, replication, persistence, and other core subsystems. |
| [API: Types](API-Types) | Public type contracts for strict Luau modules and framework-aware annotations. |

---

## ✅ Coverage

This index links every API page currently shipped in the wiki:

- `API-ActorPool`
- `API-BaseEntity`
- `API-BaseStateMachine`
- `API-BehaviorTree`
- `API-DataStoreHandler`
- `API-EntityPersistence`
- `API-Factory`
- `API-Logger`
- `API-NetworkManager`
- `API-Orchestrator`
- `API-Scheduler`
- `API-ServiceManager`
- `API-Settings`
- `API-Signal`
- `API-Types`

With this page included, the API section contains **16 total `API-*.md` pages**.

---

## 🔗 Related concept pages

- [Architecture](Architecture) — subsystem relationships and bootstrap order
- [Replication Pipeline](Replication-Pipeline) — entity sync flow and snapshots
- [Hierarchical FSM](Hierarchical-FSM) — nested state-machine patterns
- [Performance Tuning](Performance-Tuning) — frame budgets, actor pools, and scheduling strategy
- [Versioning](Versioning) — persistence envelopes and migration strategy
- [Glossary](Glossary) — definitions for framework terms used across the API docs
