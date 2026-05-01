# Welcome to RBXStateMachine

**RBXStateMachine** is a Roblox gameplay framework built around entities, state machines, a budgeted scheduler, and a first-class developer dashboard.

---

## 🌟 What changed in the rewrite?

The current framework adds several major capabilities:

- **Lazy ServiceManager launch** via `Orchestrator:StartServiceManager()`
- **Framework-native timers** via `BaseStateMachine:ScheduleTransition()`
- **Timer cancellation** via `CancelScheduledTransition()`
- **Declarative state timeouts** with `Timeout` + `OnTimeout`
- **Improved `WaitSpan` internals** using state-duration polling for same-state re-entry
- **9-subsystem dashboard**: TASKS, FSM, ENTITY, NETWORK, DATASTORE, INSIGHTS, CONSOLE, LOGS, PROFILER
- **Context-strict client/server filtering** in the dashboard
- **Better factory safety** with duplicate-ID warnings
- **Constructor validation** for bad `Priority` / `Context` values
- **Deferred `OnEnter` stale-state guards**

---

## 🧱 Core model

### Brain — BaseStateMachine
Owns state transitions, timing, and decision flow.

### Body — BaseEntity
Owns schema-validated data, replication, and persistence hooks.

### Pulse — Scheduler
Keeps work inside a frame budget and drives the global FSM heartbeat.

### Dashboard — ServiceManager
Gives you live visibility into tasks, FSMs, entities, remotes, logs, and profiler data during development.

---

## 🚀 Where to start

### Beginner path
1. [Getting Started](Getting-Started)
2. [Quick Start](Quick-Start)
3. [Examples](Examples)
4. [API: BaseStateMachine](API-BaseStateMachine)

### Runtime internals
1. [Architecture](Architecture)
2. [API: Orchestrator](API-Orchestrator)
3. [API: Scheduler](API-Scheduler)
4. [API: NetworkManager](API-NetworkManager)

### Development & shipping
1. [API: ServiceManager](API-ServiceManager)
2. [Debugging](Debugging)
3. [Best Practices](Best-Practices)
4. [Production Readiness](Production-Readiness)

---

## 💡 Recommended dev bootstrap

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

if game:GetService("RunService"):IsStudio() then
    FSM.Orchestrator:StartServiceManager()
end
```

---

## 🔗 Quick links

- [Getting Started](Getting-Started)
- [Quick Start](Quick-Start)
- [Architecture](Architecture)
- [API: ServiceManager](API-ServiceManager)
- [Production Readiness](Production-Readiness)
