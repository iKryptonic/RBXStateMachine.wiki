# API: BehaviorTree

A functional, composable AI decision tree module. Use inside state machine `OnHeartbeat` callbacks to drive behavior selection, or standalone to encode any priority-based logic.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Factory/BehaviorTree.luau` (116 lines). All node constructors call `ValidateRequest()` and require `BehaviorTree.Initialize(Util)` to have been called first (done automatically by `Factory.Initialize`).

---

## 🎯 Overview

A BehaviorTree is a tree of **nodes**. When you call the tree root as a function with an FSM (or any context table), it evaluates nodes top-down and returns one of three statuses:

| Status | Meaning |
| :--- | :--- |
| `"Success"` | The node completed its goal. |
| `"Failure"` | The node could not complete its goal. |
| `"Running"` | The node is in progress; re-evaluate next frame. |

There are three node categories:

1. **Composites** (`Selector`, `Sequence`) — control flow; iterate children and short-circuit on a specific result.
2. **Decorators** (`Inverter`, `Succeeder`) — wrap a single child and modify or ignore its result.
3. **Leaf Actions** (`Condition`, `SetState`) — perform checks or side effects.

```
Selector (OR — first non-Failure wins)
├── Sequence (AND — all must succeed)
│   ├── Condition: Health < 15?
│   └── SetState: "Flee"
├── Sequence
│   ├── Condition: Target visible?
│   └── SetState: "Attack"
└── SetState: "Patrol"       ← Fallback
```

BehaviorTrees complement FSMs: use a BT to decide *which* behavior to run, and an FSM state to *execute* that behavior.

---

## 🔧 API Reference

### `BehaviorTree.Initialize(Util)`
- **Summary**: Initializes the module. Called automatically by `Factory.Initialize`; do not call manually.
- **Parameters**:
  - `Util` (`table`): The shared utility table providing `Logger`, `Signal`, and `Settings`.
- **Returns**: Nothing.
- **Behavior / Edge Cases**:
  - Idempotent — subsequent calls are no-ops (`if Initialized then return end`).
  - All node constructors (`Selector`, `Sequence`, etc.) assert `Initialized` via `ValidateRequest()`. Calling them before `Initialize` throws an error.

---

### `BehaviorTree.Selector(children)`
- **Summary**: Evaluates children left-to-right. Returns on the **first child that is not `"Failure"`** (i.e., `"Success"` or `"Running"`). Returns `"Failure"` only if **all** children return `"Failure"`.
- **Parameters**:
  - `children` (`{ (context: any) -> string }`): Ordered array of child nodes.
- **Returns**: A node function `(context: any) -> string`.
- **Behavior / Edge Cases**:
  - **Short-circuits** on the first non-`"Failure"` result — remaining children are not evaluated.
  - A child returning `"Running"` is treated as a non-failure and immediately propagated up (short-circuit).
  - Use for OR logic / priority lists: highest-priority option first, fallback last.

```luau
local tree = BT.Selector({
    BT.Sequence({ BT.Condition(isFleeing), BT.SetState("Flee") }),
    BT.Sequence({ BT.Condition(hasTarget), BT.SetState("Attack") }),
    BT.SetState("Patrol"), -- fallback
})
```

---

### `BehaviorTree.Sequence(children)`
- **Summary**: Evaluates children left-to-right. Returns on the **first child that is not `"Success"`** (i.e., `"Failure"` or `"Running"`). Returns `"Success"` only if **all** children return `"Success"`.
- **Parameters**:
  - `children` (`{ (context: any) -> string }`): Ordered array of child nodes.
- **Returns**: A node function `(context: any) -> string`.
- **Behavior / Edge Cases**:
  - **Short-circuits** on the first non-`"Success"` result — remaining children are not evaluated.
  - A child returning `"Running"` causes early exit with `"Running"` propagated up.
  - Use for AND logic / prerequisite chains: all conditions must pass before the action.

```luau
local attackSequence = BT.Sequence({
    BT.Condition(hasTarget),   -- gate 1
    BT.Condition(isInRange),   -- gate 2
    BT.SetState("Attack"),     -- action
})
```

---

### `BehaviorTree.Inverter(child)`
- **Summary**: Flips `"Success"` ↔ `"Failure"`. Passes `"Running"` through unchanged.
- **Parameters**:
  - `child` (`(context: any) -> string`): A single child node.
- **Returns**: A node function `(context: any) -> string`.
- **Behavior / Edge Cases**:
  - `"Success"` → `"Failure"`.
  - `"Failure"` → `"Success"`.
  - `"Running"` → `"Running"` (no inversion).

```luau
-- Only proceed if NOT stunned
BT.Inverter(BT.Condition(function(fsm) return fsm.Entity.IsStunned end))
```

---

### `BehaviorTree.Succeeder(child)`
- **Summary**: Always returns `"Success"`, regardless of child result — **unless** the child returns `"Running"`, in which case `"Running"` is passed through.
- **Parameters**:
  - `child` (`(context: any) -> string`): A single child node.
- **Returns**: A node function `(context: any) -> string`.
- **Behavior / Edge Cases**:
  - Child returns `"Success"` → `"Success"`.
  - Child returns `"Failure"` → `"Success"` (the child's failure is swallowed).
  - Child returns `"Running"` → `"Running"` (propagated, not overridden).
  - Use to wrap optional side-effect actions that should never block a `Sequence`.

> [!IMPORTANT]
> `Succeeder` does **not** always return `"Success"` — it passes `"Running"` through. Do not assume it is an unconditional success gate.

```luau
-- Log a diagnostic without risking Sequence failure
BT.Succeeder(BT.Condition(function(fsm)
    fsm:Log({ Level = "DEBUG", Message = "Evaluating patrol route" })
    return true
end))
```

---

### `BehaviorTree.SetState(stateName)`
- **Summary**: Sets `fsm.State = stateName` (direct assignment) if the current state differs, then returns `"Success"`.
- **Parameters**:
  - `stateName` (`string`): Target state name.
- **Returns**: A node function `(fsm: any) -> string`.
- **Behavior / Edge Cases**:
  - **Directly assigns** `fsm.State = stateName` — this is not the same as `fsm:ChangeState()`.
  - Assignment is skipped if `fsm.State` already equals `stateName` (no-op guard).
  - Always returns `"Success"`. Use at the end of a `Sequence` after all preconditions pass.

> [!CAUTION]
> `SetState` assigns `fsm.State` directly. If you need the full `ChangeState` lifecycle (OnLeave, OnEnter callbacks, transition validation), call `fsm:ChangeState()` manually inside a `Condition` or action function rather than relying on `SetState` for complex transitions.

```luau
BT.SetState("Patrol") -- sets fsm.State = "Patrol" if different
```

---

### `BehaviorTree.Condition(predicate)`
- **Summary**: Evaluates `predicate(context)`. Returns `"Success"` if truthy, `"Failure"` otherwise.
- **Parameters**:
  - `predicate` (`(context: any) -> boolean`): A function that inspects the context and returns true/false.
- **Returns**: A node function `(context: any) -> string`.
- **Behavior / Edge Cases**:
  - The predicate should be a **pure read** — no writes to state, no `task.spawn`, no yielding.
  - Side effects in predicates make the tree non-deterministic and hard to debug.

```luau
BT.Condition(function(fsm)
    return fsm.Context.TargetEntity ~= nil
end)
```

---

## 📋 Method Inventory

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `Initialize(Util)` | `(Util: table) -> ()` | — |
| `Selector(children)` | `({ node }) -> node` | Node function |
| `Sequence(children)` | `({ node }) -> node` | Node function |
| `Inverter(child)` | `(node) -> node` | Node function |
| `Succeeder(child)` | `(node) -> node` | Node function |
| `SetState(stateName)` | `(string) -> node` | Node function |
| `Condition(predicate)` | `((ctx)->boolean) -> node` | Node function |

**Result propagation summary:**

| Node | On `"Success"` | On `"Failure"` | On `"Running"` |
| :--- | :--- | :--- | :--- |
| `Selector` | Short-circuit → `"Success"` | Continue to next child | Short-circuit → `"Running"` |
| `Sequence` | Continue to next child | Short-circuit → `"Failure"` | Short-circuit → `"Running"` |
| `Inverter` | Returns `"Failure"` | Returns `"Success"` | Passes through `"Running"` |
| `Succeeder` | Returns `"Success"` | Returns `"Success"` | Passes through `"Running"` |

---

## 🚀 Examples

### Example 1: NPC Patrol → Detect → Engage Tree

Full NPC decision loop: patrol until a target is detected, then approach, then attack.

```luau
local BT = require(game:GetService("ReplicatedStorage").RBXStateMachine).BehaviorTree

local function hasTarget(fsm) return fsm.Context.Target ~= nil end
local function isInAttackRange(fsm)
    if not fsm.Context.Target then return false end
    local npc = fsm.Context.NpcModel
    return (fsm.Context.Target.Position - npc.PrimaryPart.Position).Magnitude < 8
end
local function isLowHealth(fsm) return fsm.Context.Health < 20 end

local npcBT = BT.Selector({
    -- Priority 1: Flee if critically low health
    BT.Sequence({
        BT.Condition(isLowHealth),
        BT.SetState("Flee"),
    }),
    -- Priority 2: Attack if in range
    BT.Sequence({
        BT.Condition(hasTarget),
        BT.Condition(isInAttackRange),
        BT.SetState("Attack"),
    }),
    -- Priority 3: Chase if target detected but out of range
    BT.Sequence({
        BT.Condition(hasTarget),
        BT.SetState("Chase"),
    }),
    -- Fallback: Patrol
    BT.SetState("Patrol"),
})

-- Evaluate every heartbeat from the "Decide" state
function NpcFSM:RegisterStates()
    self:AddState("Decide", {
        OnHeartbeat = function(fsm, _dt)
            npcBT(fsm)
        end,
    })
    self:AddState("Patrol", { OnEnter = function(fsm) fsm.Context.PatrolIndex = 1 end })
    self:AddState("Chase",  { OnEnter = function(fsm) print("Chasing target") end })
    self:AddState("Attack", { OnEnter = function(fsm) print("Attacking target") end })
    self:AddState("Flee",   { OnEnter = function(fsm) print("Fleeing!") end })
end
```

---

### Example 2: Resource Gathering Tree

Worker NPC: gather resources if available, deposit if inventory is full, rest if tired.

```luau
local function hasResource(fsm)    return fsm.Context.NearbyResource ~= nil end
local function inventoryFull(fsm)  return fsm.Context.Inventory >= fsm.Context.MaxInventory end
local function isTired(fsm)        return fsm.Context.Stamina < 10 end
local function depositNearby(fsm)  return fsm.Context.DepositPoint ~= nil end

local gatherBT = BT.Selector({
    -- Rest if too tired to work
    BT.Sequence({
        BT.Condition(isTired),
        BT.SetState("Rest"),
    }),
    -- Deposit if inventory full
    BT.Sequence({
        BT.Condition(inventoryFull),
        BT.Condition(depositNearby),
        BT.SetState("Deposit"),
    }),
    -- Gather if resource is available and inventory has space
    BT.Sequence({
        BT.Inverter(BT.Condition(inventoryFull)),
        BT.Condition(hasResource),
        BT.SetState("Gather"),
    }),
    -- Wander to find resources
    BT.SetState("Wander"),
})
```

---

### Example 3: BehaviorTree Composed Inside an FSM State

A single FSM state delegates all sub-decisions to a BT, returning control to the FSM via `SetState`.

```luau
local BT = require(game:GetService("ReplicatedStorage").RBXStateMachine).BehaviorTree
local BaseStateMachine = require(path.to.BaseStateMachine)

-- Build the sub-decision tree once (outside RegisterStates — nodes are reusable closures)
local combatDecisionBT = BT.Selector({
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Context.ShieldHP > 0 end),
        BT.SetState("BlockAndCounter"),
    }),
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Context.Ammo > 0 end),
        BT.SetState("Shoot"),
    }),
    BT.SetState("Melee"),
})

local BossFSM = BaseStateMachine.Extend({
    Name = "BossFSM",
    className = "BossFSM",
})

function BossFSM:RegisterStates()
    -- "Combat" is the hub state; BT picks the sub-action each frame
    self:AddState("Combat", {
        OnHeartbeat = function(fsm, _dt)
            combatDecisionBT(fsm)
        end,
    })
    self:AddState("BlockAndCounter", {
        OnEnter = function(fsm) print("Blocking!") end,
        Transitions = {
            { TargetState = "Combat", Condition = function(fsm) return fsm.Context.ShieldHP <= 0 end },
        },
    })
    self:AddState("Shoot",  { OnEnter = function(fsm) print("Shooting!") end })
    self:AddState("Melee",  { OnEnter = function(fsm) print("Melee attack!") end })
end
```

---

## ✅ Best Use Cases
- **Priority-based AI decisions**: `Selector` encodes a ranked list of behaviors with automatic fallback.
- **Multi-condition prerequisite chains**: `Sequence` gates an action behind all required checks.
- **Reusable condition predicates**: Small, named predicate functions shared across multiple trees.
- **FSM state hub pattern**: A `Decide` state evaluates the BT every heartbeat to pick the next FSM state.

## 💡 Suggested Use Cases
- **Nested priority sub-trees**: A `Selector` child can itself be a full sub-tree (see combatBT example above).
- **Optional diagnostic side effects**: `Succeeder` wraps logging or telemetry that must not fail a `Sequence`.
- **Negation guards**: `Inverter` cheaply converts a positive condition predicate into a negative gate.

## ❌ Poor Use Cases / Anti-Patterns
- **Deep nesting beyond 5 levels**: Trees deeper than 5 levels become hard to read and debug. Extract named sub-trees into variables or decompose into FSM sub-machines instead.
- **Side effects inside `Condition` predicates**: `Condition` should be a pure read. Writing to `fsm.Context` or calling `fsm:ChangeState()` inside a predicate makes the tree non-deterministic — the same tree evaluated twice may leave the FSM in different states depending on short-circuit behavior.
- **Mixing action and condition semantics in the same node**: A `Condition` that performs an action (e.g., spawning a projectile) means the action fires even when the parent `Sequence` discards the result. Separate "check" nodes from "do" nodes.
- **Infinite trees without an exit**: A tree that always returns `"Running"` and never transitions via `SetState` will evaluate every frame forever. Ensure at least one leaf always produces `"Success"` or `"Failure"`.
- **Constructing nodes inside `OnHeartbeat`**: Every call to `BT.Selector(...)` allocates a new closure. Build the tree once outside `RegisterStates` and store it as a variable; evaluate by calling the root function.

---

## ⚠️ Common Pitfalls

1. **Calling node constructors before `Initialize`.** All constructors call `ValidateRequest()` internally. If you construct nodes before `Factory.Initialize` runs, you get an assertion error. Build trees in `RegisterStates` or after initialization.

2. **Expecting `Succeeder` to always return `"Success"`.** `Succeeder` passes `"Running"` through unchanged. If your child can return `"Running"`, the `Sequence` above will still short-circuit with `"Running"` even though you expected success.

3. **`SetState` bypasses `ChangeState` lifecycle.** `SetState` directly writes `fsm.State`. `OnLeave` of the current state and `OnEnter` of the new state are still triggered by the FSM's internal loop, but transition validation (`validOutcomes`) is not checked. If you need guarded transitions, use a `Condition` predicate + `ChangeState` inside the handler instead.

4. **Re-building the tree every heartbeat.** Storing `BT.Selector({...})` inside `OnHeartbeat` allocates new closures every frame. Build the tree once and reuse it.

5. **Relying on Selector for strict OR without considering `"Running"`.** A child that returns `"Running"` short-circuits the `Selector`, preventing lower-priority children from running. If a background action can return `"Running"`, it will block all lower branches until it resolves.

---

## 🔗 See Also
- [API-BaseStateMachine](API-BaseStateMachine) — adding states, `ChangeState`, `OnHeartbeat` for BT integration
- [Best-Practices](Best-Practices) — state machine design patterns and avoiding mega-states
