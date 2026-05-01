# API: Factory

Factory compiles entity/FSM classes and owns the creation pipeline used by the Orchestrator.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/Core/Factory/init.luau` and `Registry.luau`.

---

## 🎯 Overview

Factory does three jobs:
1. compile module definitions into runtime classes
2. store those classes in lookup tables
3. create/reuse entity and state machine instances

Use `Orchestrator.CreateEntity()` / `Orchestrator.CreateStateMachine()` in game code. Reach for `Factory` directly when building tooling, tests, or dynamic loaders.

---

## 🔧 Key Methods

### `Factory.Initialize(Util)`
Initializes base modules, registry, persistence helpers, and auto-compiles matching folders.

### `Factory.Get(typeName, name)`
Returns a compiled class by name.

### `Factory.GetAll(typeName)`
Returns the compiled class map for a type.

### `Factory.CompileFolder(folder)`
Compiles all `ModuleScript` children of a recognized folder:
- `Entity`, `Entities`
- `StateMachine`, `StateMachines`, `SM`, `FSM`

---

## 🧱 `Factory.CreateEntity(params)`

Creates or reuses an entity.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `EntityClass` | `string \| class` | Required |
| `EntityId` | `string?` | Defaults to GUID |
| `Context` | `table?` | Cloned/reapplied |
| `InitialData` | `table?` | Used for initial schema data |
| `Persistent` | `boolean?` | Server persistence toggle |
| `PersistenceKey` | `string?` | Custom persistence key |

### Duplicate-ID behavior
If an entity with the same `EntityId` already exists, Factory now logs a **warning** and returns the existing instance.

Exact behavior:
- no exception is thrown
- the existing instance wins
- new `Context`, `InitialData`, `Persistent`, and other creation params are **not** applied
- the log explicitly tells you to use a unique ID or call `Factory.GetEntity(...)` / `Orchestrator.GetEntity(...)`

This is deliberate deduplication, not an error path.

### Pool reuse
If a pooled entity exists for the class, it is reset and reused before allocating a new instance.

---

## 🧠 `Factory.CreateStateMachine(params)`

Creates or reuses an FSM.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `StateMachineClass` | `string \| class` | Required |
| `StateMachineId` | `string?` | Defaults to GUID |
| `Context` | `table?` | Injected into the new FSM |
| `AutoStart` | `boolean?` | Defaults to `true` |
| `InitialState` | `string?` | Forwarded to `Start()` |

### Duplicate-ID behavior
If an FSM with the same `StateMachineId` already exists, Factory logs a **warning** and returns the existing instance.

Important:
- no new instance is created
- new `Context`, `AutoStart`, and `InitialState` values are **not** applied
- use a unique ID if you need a distinct machine

---

## 🗄️ Registry summary

Factory exposes `Factory.Registry` for live-object lookup and pooling.

| Method | Summary |
| :--- | :--- |
| `GetEntity(id)` | Read active entity |
| `GetStateMachine(id)` | Read active FSM |
| `GetAllEntities()` | Read live entity map |
| `GetAllStateMachines()` | Read live FSM map |
| `PoolEntity(className, entity)` | Return entity to class pool |
| `GetPooledEntity(className)` | Pull entity from class pool |

---

## ⚠️ Notes

- duplicate IDs are now explicitly documented, warned, and non-fatal
- Factory is resilient: one bad module compile logs an error and does not stop the rest of the folder
- pooled entities are reset before reuse, but your schema/context still needs sane defaults

---

## 🔗 See Also

- [API: Orchestrator](API-Orchestrator)
- [API: BaseEntity](API-BaseEntity)
- [API: BaseStateMachine](API-BaseStateMachine)
- [Registration Guide](Registration-Guide)
