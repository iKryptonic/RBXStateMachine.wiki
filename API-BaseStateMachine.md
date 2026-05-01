# API: BaseStateMachine

The **BaseStateMachine** is the foundation for framework-controlled logic. It owns state registration, transition safety, timing, lifecycle signals, and state history.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/Core/Factory/BaseStateMachine.luau` from the rewritten framework.

---

## 🎯 Overview

`BaseStateMachine` now has a **framework-native timing model**:

- `StateDuration` tracks how long the current state has been active.
- `ScheduleTransition()` schedules a future transition against `StateDuration`, not wall-clock `task.delay`.
- object states can declare `Timeout` + `OnTimeout` without writing manual timer code.
- legacy `WaitSpan` keeps the same API, but same-state re-entry now uses the same `StateDuration` polling path internally.

The result is safer delayed transitions: timers are cancelled automatically when the machine leaves the state, and stale deferred work is ignored.

---

## 🏗️ Creation & Validation

### `Initialize(Util)`
- Static initializer called by `Orchestrator:RegisterComponents()`.
- Sets shared `Logger`, `Signal`, and `Settings` references.
- Idempotent.

### `new(params)`
Creates an FSM instance.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `Id` | `string` | Unique instance ID. |
| `Name` | `string` | Logger/display name. |
| `ValidStates` | `{string}?` | Optional allowed-state list. |
| `TerminalStates` | `{string}?` | Optional auto-terminal states. |
| `InitialState` | `string?` | Default start state. |
| `Context` | `table?` | Must be a table; non-tables log `WARN` and become `{}`. |
| `Priority` | `number?` | Must be a positive number; invalid values are clamped to `1` then `math.floor`'d. |

### Priority levels

| Constant | Value | Meaning |
| :--- | :--- | :--- |
| `Priorities.Render` | `1` | Every frame |
| `Priorities.High` | `2` | Every ~2 frames |
| `Priorities.Medium` | `5` | Every ~5 frames |
| `Priorities.Low` | `10` | Every ~10 frames |
| `Priorities.Background` | `30` | Background cadence |

Each machine gets a random `_offset`, so machines with the same priority are spread across frames instead of bursting together.

### `Extend(extensionParams)`
Creates a subclass definition for Factory compilation.

Common keys:
- `className`
- `validStates`
- `terminalStates`
- `InitialState`
- `context`
- `Priority`

---

## 🔧 Core State API

### `RegisterStates()`
Override this and call `AddState()` for every state.

### `AddState(name, state, validOutcomes?)`
Registers a function-state or state object.

### `Start(params?)`
Starts the machine.

```lua
fsm:Start({
    State = "Idle",
    Args = { player },
})
```

If `State` is omitted, the class `InitialState` is used.

### `ChangeState(params)`
Transitions to another state.

```lua
fsm:ChangeState({
    Name = "Patrol",
    Args = { waypoint },
    WaitSpan = 0.25,
})
```

Key behavior:
- Re-entrance safe: nested calls are queued and replayed after the active transition finishes.
- `StateChanged` fires **after** the new state is committed.
- leaving a state automatically clears any pending `ScheduleTransition()` timer.
- deferred `OnEnter` / function-state execution is guarded against stale states with `IsActive`, active-state-name, and transition-ID checks.

---

## ⏱️ Native Timed Transitions

### `ScheduleTransition(seconds, targetState, args?)`
Schedules a one-shot transition using the framework's own timing loop.

```lua
self:AddState("Red", function(fsm)
    fsm:ScheduleTransition(4, "Green")
end, { "Green" })
```

Behavior:
- `seconds` must be a non-negative number.
- `targetState` must be a non-empty string.
- the timer is stored as `{ TargetState, FireAt, Args }` in `_pendingTimedTransition`.
- `FireAt` is computed from `StateDuration + seconds`, so timing is tied to the state's runtime instead of wall-clock delay.
- scheduling the exact same timer repeatedly is ignored.
- leaving the state cancels the timer automatically.

Use this when the machine should move after a fixed amount of time in the **current** state.

### `CancelScheduledTransition()`
Cancels the pending timed transition.

```lua
local cancelled = fsm:CancelScheduledTransition()
```

Returns:
- `true` if a timer was cancelled
- `false` if there was no timer

Safe to call repeatedly.

---

## 🕰️ Declarative State Timeouts

Object states can declare `Timeout` and `OnTimeout` directly.

```lua
self:AddState("Spinning", {
    OnEnter = function(fsm)
        fsm.Entity.IsSpinning = true
        fsm.Entity:UpdateEntity()
    end,
    OnHeartbeat = function(fsm, dt)
        fsm.Entity.Instance.CFrame *= CFrame.Angles(0, math.rad(90) * dt, 0)
    end,
    Timeout = 3,
    OnTimeout = "Idle",
})
```

### `Timeout`
- Number of seconds in the current state.
- Evaluated against `StateDuration`.
- Fires once per state entry.

### `OnTimeout`
May be either:
- a **string** → `ChangeState({ Name = thatString })`
- a **function** → called as `(currentState, fsm)`

Notes:
- a `_timeoutFired` flag prevents repeated firing.
- the flag resets every time the state is entered.
- throwing timeout handlers are caught and logged as `ERROR`.

Use `Timeout` + `OnTimeout` when the timeout is part of the state's definition, not ad-hoc game logic.

---

## ⌛ `WaitSpan` (same API, improved internals)

`WaitSpan` still works, but its same-state re-entry path is now implemented with the same `StateDuration` polling used by `ScheduleTransition()`.

```lua
self:AddState("Blink", function(fsm)
    -- legacy pattern still supported
    fsm.WaitSpan = 0.5
    fsm.State = "Blink"
end)
```

Current behavior:
- reading `fsm.WaitSpan` is nil-safe.
- same-state re-entry no longer relies on orphanable delay closures.
- when the machine leaves the state, the pending timed re-entry is cleared automatically.
- `ChangeState({ Name = "X", WaitSpan = n })` is still supported for deferred transitions.

**Rule of thumb**:
- use `ScheduleTransition()` for most fixed delays,
- use `Timeout` + `OnTimeout` for state-owned deadlines,
- keep `WaitSpan` for legacy/self-reentry patterns or when you specifically want delayed `ChangeState` semantics.

---

## 🧾 Transition History

Each FSM keeps a bounded `TransitionHistory` ring buffer.

Each entry can include:
- `From`
- `To`
- `Time`
- `Args`
- `WaitSpan`
- `ContextSnapshot`
- `TransitionId`

This history powers the ServiceManager FSM visualizer and transition drill-downs.

---

## 🏁 Completion & Cleanup

### `Finish()` / `Fail(reason?)` / `Cancel()`
Terminal methods that tear the machine down and fire the corresponding signal.

### `Manage(object)`
Registers a disposable for cleanup on destroy.

### `Destroy()`
Idempotent full teardown.

### `OnCleanup()`
Override for custom cleanup work.

---

## 📋 Method Inventory

| Method | Summary |
| :--- | :--- |
| `Initialize(Util)` | Static module init |
| `new(params)` | Create instance |
| `Extend(extensionParams)` | Create subclass |
| `RegisterStates()` | Override to register states |
| `AddState(name, state, validOutcomes?)` | Register state |
| `AddSubMachine(name, class, config)` | Register hierarchical child FSM |
| `Start(params?)` | Start machine |
| `ChangeState(params)` | Transition machine |
| `ScheduleTransition(seconds, targetState, args?)` | Native timed transition |
| `CancelScheduledTransition()` | Cancel pending timer |
| `Finish()` | Successful terminal teardown |
| `Fail(reason?)` | Failure terminal teardown |
| `Cancel()` | Cancel terminal teardown |
| `Manage(object)` | Register cleanup disposable |
| `Destroy()` | Permanent teardown |
| `Log(params)` | Structured logging |
| `DisableInternalLoop()` | Static test/standalone helper |
| `EnableInternalLoop()` | Static test/standalone helper |
| `Step(dt)` | Static manual tick driver |

---

## ⚠️ Common Pitfalls

1. **Using `task.delay` inside states for simple timers** — prefer `ScheduleTransition()` so cancellation is automatic.
2. **Using non-table `Context`** — the constructor will warn and replace it with `{}`.
3. **Passing `Priority = 0` or a non-number** — it is clamped to `1`.
4. **Assuming deferred `OnEnter` always runs** — stale-state guards intentionally drop deferred entry work after rapid transitions.
5. **Mixing `WaitSpan` and manual repeated `ChangeState` calls carelessly** — later transitions can invalidate earlier delayed ones.

---

## 🔗 See Also

- [API: Orchestrator](API-Orchestrator)
- [API: Scheduler](API-Scheduler)
- [Best Practices](Best-Practices)
- [Debugging](Debugging)
