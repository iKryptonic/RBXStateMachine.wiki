# API: BehaviorTree

A small functional behavior-tree helper for composing priority logic around FSMs.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/Core/Factory/BehaviorTree.luau`.

---

## 🎯 Overview

BehaviorTree exposes:
- `Selector`
- `Sequence`
- `Inverter`
- `Succeeder`
- `SetState`
- `Condition`

Statuses are:
- `Success`
- `Failure`
- `Running`

---

## ✅ Normalization behavior

The current implementation normalizes any invalid child result to `Failure`.

That includes:
- `nil`
- unexpected strings
- any other unsupported return value

So if a child accidentally returns `nil`, the parent composite treats it as `Failure` instead of crashing.

---

## 🔧 API Reference

### `Initialize(Util)`
Static one-time init. Called by Factory.

### `Selector(children)`
Returns the first child that is **not** `Failure`.

### `Sequence(children)`
Returns the first child that is **not** `Success`.

### `Inverter(child)`
Flips `Success` ↔ `Failure`; passes `Running` through.

### `Succeeder(child)`
Returns `Success` for final results; passes `Running` through.

### `SetState(stateName)`
Writes `fsm.State = stateName` directly if needed, then returns `Success`.

> [!CAUTION]
> `SetState` assigns `fsm.State` directly. If you need full guarded transition behavior, call `fsm:ChangeState()` inside your own action function instead.

### `Condition(predicate)`
Returns `Success` when the predicate is truthy, else `Failure`.

---

## 🚀 Example

```lua
local BT = shared.fsm.BehaviorTree

local combatTree = BT.Selector({
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Context.Health < 15 end),
        BT.SetState("Flee"),
    }),
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Context.Target ~= nil end),
        BT.SetState("Attack"),
    }),
    BT.SetState("Patrol"),
})
```

---

## 🔗 See Also

- [API: BaseStateMachine](API-BaseStateMachine)
- [Best Practices](Best-Practices)
- [Examples](Examples)
