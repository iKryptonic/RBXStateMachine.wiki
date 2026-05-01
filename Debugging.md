# Debugging

A field guide to debugging the rewritten RBXStateMachine runtime.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects the current Logger, Scheduler, BaseStateMachine, NetworkManager, and ServiceManager behavior.

---

## 🎯 Overview

The fastest debugging workflow is usually:
1. check logs
2. open ServiceManager
3. switch between client/server context as needed
4. inspect transition history / remote payloads / task status

Because the rewrite added native timers, timeout metadata, shadow FSM history, and structured remote args, the dashboard is now much more useful than ad-hoc `print()` spam.

---

## 🖥️ Launching the dashboard

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
local sm = FSM.Orchestrator:StartServiceManager()
```

Useful calls:

```lua
sm.SwitchSubsystem("FSM")
sm.SetContextMode("server")
sm.Toggle()
```

---

## 🧩 What each subsystem is good for

| Subsystem | Best for |
| :--- | :--- |
| `TASKS` | scheduler health, active/idle task status, perf strip |
| `FSM` | current state, transition history, completed-machine inspection |
| `ENTITY` | live schema values and replication sanity checks |
| `NETWORK` | remote/event traffic, inline args, structured `ArgsStruct` |
| `DATASTORE` | persistence-related visibility |
| `INSIGHTS` | cross-system summaries |
| `CONSOLE` | runtime debug output and context boundaries |
| `LOGS` | structured history browsing |
| `PROFILER` | profiler-oriented views |

---

## 🔀 Client/server context toggle

The dashboard now has strict client/server modes.

Use this when a bug only exists on one side:
- `client` mode reads local runtime state
- `server` mode reads the latest `ServiceManager_ServerSnapshot`

When you switch modes, drill-down views are intentionally rebuilt so stale data does not survive the mode change.

---

## ⏱️ Debugging timers and stuck states

### Use `FSM` when debugging:
- `ScheduleTransition()` not firing
- `Timeout` / `OnTimeout` behavior
- repeated self-reentry via `WaitSpan`
- unexpected rapid transitions

The transition history can preserve:
- `From`
- `To`
- `Args`
- `WaitSpan`
- `ContextSnapshot`

That makes it much easier to answer "what state did this machine think it was in when it transitioned?"

---

## 📡 Debugging remotes

Use the `NETWORK` subsystem when payloads look wrong.

The rewrite added:
- inline `Args` previews for list views
- structured `ArgsStruct` payloads for drill-downs
- bounded recent-call history

This is especially useful for nested table payloads that used to show up as useless `{table}` strings.

---

## ⚠️ Common failure patterns

### 1. Timer code uses `task.delay` inside a state
Prefer `ScheduleTransition()` so the timer is cancelled automatically if the state changes.

### 2. A deferred `OnEnter` seems to "never run"
That may be correct. The rewrite intentionally drops stale deferred entry work if the machine has already moved on.

### 3. A task looks idle even though it is recurring
Check the TASKS view's last-run information. Status is smoothed with an adaptive active window; it is not just a raw `_running` snapshot.

### 4. Remote payload looks truncated
That is usually dashboard sanitization working as intended. Inspect `ArgsStruct` and remember nested data is depth/breadth capped for safety.

---

## 🔗 See Also

- [API: ServiceManager](API-ServiceManager)
- [API: BaseStateMachine](API-BaseStateMachine)
- [API: NetworkManager](API-NetworkManager)
- [Production Readiness](Production-Readiness)
