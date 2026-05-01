# Best Practices & Patterns

Recommended patterns for the rewritten RBXStateMachine runtime.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page adds guidance for `ScheduleTransition()`, declarative state timeouts, and the lazy ServiceManager workflow.

---

## 🔗 Context pattern

Pass shared references through `Context` during creation instead of doing registry lookups inside every heartbeat.

```lua
local entity = Orchestrator.CreateEntity({ EntityClass = "GuardEntity", Context = { Instance = npc } })
local fsm = Orchestrator.CreateStateMachine({
    StateMachineClass = "GuardAI",
    Context = { Entity = entity, TargetPart = workspace.Goal },
})
```

---

## ⏱️ Choose the right timing tool

### Decision table

| Use this | When you want | Why |
| :--- | :--- | :--- |
| `ScheduleTransition(seconds, targetState, args?)` | a fixed timed exit from the **current state** | framework-native, auto-cancelled on state change |
| `Timeout` + `OnTimeout` | the timeout to be part of the state definition itself | declarative and self-documenting |
| `Transitions[].Condition` | data-driven exits based on health, distance, flags, or external state | evaluated every update |
| `WaitSpan` | legacy/self-reentry timing or a delayed `ChangeState` you already rely on | still supported, but no longer the default recommendation |

### Rule of thumb
- prefer `ScheduleTransition()` over hand-written `task.delay` guards
- prefer `Timeout` for "this state expires after N seconds"
- prefer `Transitions[].Condition` for reactive exits
- keep `WaitSpan` when maintaining older patterns or when delayed re-entry is the clearest expression

---

## 🧠 Keep states small

If a state starts accumulating multiple timing systems, extract the policy:
- one fixed timer → `ScheduleTransition()`
- one expiry rule → `Timeout`
- many branching conditions → `Transitions[]` or a BehaviorTree

---

## 🖥️ Launch the dashboard lazily

Use this in development:

```lua
Orchestrator:RegisterComponents()
Orchestrator:StartServiceManager()
```

Do **not** assume the dashboard is always present in gameplay code.

---

## 📡 Network observability

When debugging remotes, use the ServiceManager `NETWORK` view. It now shows both:
- compact `Args`
- structured `ArgsStruct`

That makes it much easier to inspect nested payloads without sprinkling `print()` calls through your remotes.

---

## 🚫 Anti-patterns

- **Using `task.delay` inside states for simple timers** when `ScheduleTransition()` already solves it.
- **Encoding every timeout in `OnHeartbeat` math** when `Timeout` + `OnTimeout` would be clearer.
- **Treating `WaitSpan` as the default timing primitive** for all new code.
- **Leaving ServiceManager always-on in production**.
- **Creating duplicate entity/FSM IDs on purpose** and expecting the new params to apply; Factory now warns and returns the existing instance.

---

## 🔗 See Also

- [API: BaseStateMachine](API-BaseStateMachine)
- [API: ServiceManager](API-ServiceManager)
- [Examples](Examples)
- [Production Readiness](Production-Readiness)
