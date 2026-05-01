# RBXStateMachine

![Wiki Pages](https://img.shields.io/badge/wiki-34_pages-informational)
![API Pages](https://img.shields.io/badge/API-16_pages-blue)
![Tests](https://img.shields.io/badge/tests-267_ServiceManager-success)
![Rojo Ready](https://img.shields.io/badge/Rojo-ready-red?logo=robloxstudio)
![Runtime](https://img.shields.io/badge/runtime-server_authoritative-6f42c1)
![Dashboard](https://img.shields.io/badge/ServiceManager-9_subsystems-8a2be2)

**RBXStateMachine** is a Roblox gameplay runtime for building server-authoritative **Entities**, **finite state machines**, **behavior trees**, **scheduled jobs**, **replication pipelines**, and a first-class **developer dashboard** from one cohesive framework.

It is built for teams shipping multiplayer systems, NPC-heavy gameplay, persistent worlds, and any experience where ad-hoc remotes, `task.delay`, and one-off state logic stop scaling.

---

## 🔎 At a glance

- **What it does** — boots an Orchestrator-centered runtime that compiles Entities and FSMs, schedules work inside a frame budget, replicates schema-backed state, persists data, and exposes live tooling.
- **Who it's for** — Roblox developers building authoritative multiplayer gameplay, reusable framework code, large NPC populations, or production debugging workflows.
- **Why it stands out** — native FSM timing (`ScheduleTransition`, `WaitSpan`, `Timeout`), schema-validated entities, optional persistence, actor-based parallelism, and the ServiceManager dashboard.

---

## 🚀 Quick links

| I want to... | Start here |
| :--- | :--- |
| Install and bootstrap the framework | [Getting Started](Getting-Started) |
| Build a tiny working example fast | [Quick Start](Quick-Start) |
| Look up modules and APIs | [API Reference](API-Reference) |
| Understand the runtime design | [Architecture](Architecture) |
| Learn the framework vocabulary | [Glossary](Glossary) |

---

## 🏗️ Architecture diagram

```mermaid
flowchart TD
    Game["Your game code<br/>Entity / StateMachine modules"] --> Orch["Orchestrator"]
    Orch --> Factory["Factory + Registry"]
    Orch --> Scheduler["Scheduler<br/>frame budget + global heartbeat"]
    Orch --> Network["NetworkManager<br/>requests, commands, replication"]
    Orch --> Persistence["EntityPersistence + DataStoreHandler"]
    Factory --> Entity["BaseEntity<br/>schema, context, versioning"]
    Factory --> FSM["BaseStateMachine<br/>states, transitions, timeouts"]
    FSM --> BT["BehaviorTree<br/>Selector / Sequence"]
    Scheduler --> FSM
    Network --> Entity
    Orch --> Dashboard["ServiceManager<br/>9-subsystem dashboard"]
```

---

## 🌟 Feature highlights

### 🧠 FSM runtime
- Discrete states, transitions, lifecycle hooks, and hierarchical sub-machines.
- Native timing with [ScheduleTransition](Glossary), [WaitSpan](Glossary), and declarative `Timeout` / `OnTimeout`.
- See: [API: BaseStateMachine](API-BaseStateMachine), [Hierarchical FSM](Hierarchical-FSM)

### 🛡️ Entity model
- Schema-validated properties, staged commits, versioned replication, and persistence hooks.
- Server-authoritative updates flow through `UpdateEntity()` instead of ad-hoc remotes.
- See: [API: BaseEntity](API-BaseEntity), [Replication Pipeline](Replication-Pipeline), [Versioning](Versioning)

### 🌳 Behavior trees
- Compose `Selector`, `Sequence`, `Condition`, and state-setting nodes around FSM logic.
- Useful for reusable AI decisions without deeply nested conditionals.
- See: [API: BehaviorTree](API-BehaviorTree)

### ⚡ Scheduler and scale
- Frame-budgeted task execution, priority-aware scheduling, task history, and Actor-backed parallel jobs.
- Designed for large numbers of agents without giving every system its own uncontrolled loop.
- See: [API: Scheduler](API-Scheduler), [API: ActorPool](API-ActorPool), [Performance Tuning](Performance-Tuning)

### 🖥️ ServiceManager dashboard
- Built-in diagnostics for `TASKS`, `FSM`, `ENTITY`, `NETWORK`, `DATASTORE`, `INSIGHTS`, `CONSOLE`, `LOGS`, and `PROFILER`.
- Snapshot-driven inspection with Z-axis drill-down navigation for live debugging.
- See: [API: ServiceManager](API-ServiceManager), [Debugging](Debugging)

---

## 🧭 Learning paths

| Path | Recommended pages |
| :--- | :--- |
| First-time setup | [Getting Started](Getting-Started) → [Quick Start](Quick-Start) → [Registration Guide](Registration-Guide) |
| Gameplay authoring | [Examples](Examples) → [Best Practices](Best-Practices) → [API: BaseEntity](API-BaseEntity) → [API: BaseStateMachine](API-BaseStateMachine) |
| Runtime internals | [Architecture](Architecture) → [API: Orchestrator](API-Orchestrator) → [API: NetworkManager](API-NetworkManager) → [API: Scheduler](API-Scheduler) |
| Production hardening | [Replication Pipeline](Replication-Pipeline) → [Pooling Strategy](Pooling-Strategy) → [Performance Tuning](Performance-Tuning) → [Production Readiness](Production-Readiness) |
| Reference lookup | [API Reference](API-Reference) → [Glossary](Glossary) → [FAQ](FAQ) |

---

## ✅ Recommended bootstrap

```luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local FSM = require(ReplicatedStorage:WaitForChild("RBXStateMachine"))

FSM.Orchestrator:RegisterComponents()

if RunService:IsStudio() then
    FSM.Orchestrator:StartServiceManager()
end
```

---

## 🔗 See also

- [Getting Started](Getting-Started)
- [Quick Start](Quick-Start)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Best Practices](Best-Practices)
- [Glossary](Glossary)
