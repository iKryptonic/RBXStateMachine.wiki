# API: BehaviorTree

A functional, lightweight AI decision tree module. BehaviorTrees complement FSMs by providing priority-based, composable decision logic. Use them inside state machine `OnHeartbeat` callbacks or standalone.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: BehaviorTree nodes are pure functions. Each node returns `"Success"`, `"Failure"`, or `"Running"` when evaluated.

---

## 🧩 How It Works

A BehaviorTree is a tree of **nodes**. When you call the tree with an FSM, it evaluates nodes top-down:

1. **Composites** (`Selector`, `Sequence`) control flow by iterating over children.
2. **Decorators** (`Inverter`, `Succeeder`) modify the result of a child.
3. **Leaf Actions** (`Condition`, `SetState`) perform checks or side effects.

The tree returns a result (`"Success"` or `"Failure"`) that you can use to drive FSM transitions.

```
Selector (OR — first success wins)
├── Sequence (AND — all must succeed)
│   ├── Condition: Health < 15?
│   └── SetState: "Flee"
├── Sequence
│   ├── Condition: Target visible?
│   └── SetState: "Attack"
└── SetState: "Patrol"       ← Fallback
```

---

## 🔧 Node Types

### Composites

#### `Selector(children)`
*   **Summary**: Evaluates children left-to-right. Returns `"Success"` on the **first** child that succeeds. Returns `"Failure"` only if **all** children fail.
*   **Analogy**: OR gate / priority list.
*   **Parameters**: `children` — array of nodes.

#### `Sequence(children)`
*   **Summary**: Evaluates children left-to-right. Returns `"Failure"` on the **first** child that fails. Returns `"Success"` only if **all** children succeed.
*   **Analogy**: AND gate / checklist.
*   **Parameters**: `children` — array of nodes.

#### ✅ Best Use Cases
*   **Priority Decisions**: `Selector` picks the first viable action from a ranked list.
*   **Multi-Condition Gates**: `Sequence` ensures all preconditions pass before an action.
*   **Fallback Chains**: Nested Selectors provide graceful degradation (try A, else B, else C).

#### ❌ Poor Use Cases
*   **Single-Action Logic**: Don't wrap one action in a Selector/Sequence — just use the action directly.
*   **Deeply Nested Trees**: Beyond 4-5 levels, consider sub-machines instead.

---

### Decorators

#### `Inverter(child)`
*   **Summary**: Flips the child's result: `"Success"` → `"Failure"` and vice versa.
*   **Parameters**: `child` — a single node.
*   **Use case**: "If the target is NOT visible, patrol."

#### `Succeeder(child)`
*   **Summary**: Runs the child but always returns `"Success"`, regardless of the child's result.
*   **Parameters**: `child` — a single node.
*   **Use case**: Optional side effects that shouldn't block a Sequence.

---

### Leaf Actions

#### `Condition(predicate)`
*   **Summary**: Evaluates `predicate(fsm)`. Returns `"Success"` if truthy, `"Failure"` otherwise.
*   **Parameters**: `predicate` — `(fsm: any) -> boolean`.
*   **Notes**: Should be a pure check with no side effects.

#### `SetState(name)`
*   **Summary**: Calls `fsm:ChangeState({ Name = name })` and returns `"Success"`.
*   **Parameters**: `name` — the target state name (string).
*   **Notes**: This triggers a real FSM transition. Place at the end of a Sequence after all conditions pass.

---

## 🚀 Usage Examples

### Basic Priority AI
```lua
local BT = require(game:GetService("ReplicatedStorage").RBXStateMachine).BehaviorTree

local soldierBT = BT.Selector({
    -- Priority 1: Flee if health is critical
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Entity.Health < 10 end),
        BT.SetState("Retreat"),
    }),
    -- Priority 2: Attack if target is nearby
    BT.Sequence({
        BT.Condition(function(fsm) return fsm._target ~= nil end),
        BT.Condition(function(fsm)
            return (fsm._target.Position - fsm.Entity.Instance.PrimaryPart.Position).Magnitude < 20
        end),
        BT.SetState("Attack"),
    }),
    -- Fallback: Idle
    BT.SetState("Idle"),
})
```

### Using in a StateMachine
```lua
function SoldierAI:RegisterStates()
    -- Decision state uses BT to pick the next behavior
    self:AddState("Decide", {
        OnHeartbeat = function(fsm, dt)
            soldierBT(fsm)  -- Evaluates tree, triggers ChangeState
        end,
    })

    self:AddState("Attack", {
        OnEnter = function(fsm) --[[ attack logic ]] end,
        Transitions = {
            { TargetState = "Decide", Condition = function(fsm)
                return fsm._target == nil  -- Re-evaluate when target is lost
            end},
        },
    })

    self:AddState("Retreat", function(fsm)
        -- Run away logic...
        fsm.WaitSpan = 3
        fsm.State = "Decide"  -- Re-evaluate after retreating
    end)

    self:AddState("Idle", {
        OnHeartbeat = function(fsm, dt)
            -- Periodically re-evaluate
            fsm._decideTimer = (fsm._decideTimer or 0) + dt
            if fsm._decideTimer > 2 then
                fsm._decideTimer = 0
                soldierBT(fsm)
            end
        end,
    })
end
```

### Using Inverter for Negation
```lua
local tree = BT.Sequence({
    BT.Inverter(BT.Condition(function(fsm) return fsm.Entity.IsStunned end)),
    -- ^ Only proceeds if NOT stunned
    BT.Condition(function(fsm) return fsm._target ~= nil end),
    BT.SetState("Attack"),
})
```

### Optional Side Effects with Succeeder
```lua
local tree = BT.Sequence({
    BT.Condition(function(fsm) return fsm.Entity.Health < 50 end),
    BT.Succeeder(BT.Condition(function(fsm)
        -- Log a warning, but don't fail the sequence if it errors
        fsm:Log({ Level = "WARN", Message = "Health below 50%" })
        return true
    end)),
    BT.SetState("Cautious"),
})
```

---

## 🏗️ Composition Patterns

### Nested Selectors (Layered Priorities)
```lua
local combatBT = BT.Selector({
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Entity.Ammo > 0 end),
        BT.SetState("Ranged"),
    }),
    BT.SetState("Melee"),  -- Fallback if no ammo
})

local mainBT = BT.Selector({
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Entity.Health < 10 end),
        BT.SetState("Flee"),
    }),
    BT.Sequence({
        BT.Condition(function(fsm) return fsm._target ~= nil end),
        combatBT,  -- Delegate to combat sub-tree
    }),
    BT.SetState("Patrol"),
})
```

### Reusable Condition Helpers
```lua
local function hasTarget(fsm) return fsm._target ~= nil end
local function isLowHealth(threshold)
    return function(fsm) return fsm.Entity.Health < threshold end
end
local function isInRange(range)
    return function(fsm)
        if not fsm._target then return false end
        return (fsm._target.Position - fsm.Entity.Instance.PrimaryPart.Position).Magnitude < range
    end
end

local bt = BT.Selector({
    BT.Sequence({ BT.Condition(isLowHealth(15)), BT.SetState("Flee") }),
    BT.Sequence({ BT.Condition(hasTarget), BT.Condition(isInRange(10)), BT.SetState("Attack") }),
    BT.Sequence({ BT.Condition(hasTarget), BT.SetState("Chase") }),
    BT.SetState("Patrol"),
})
```

---

## 📋 Quick Reference

| Node | Type | Children | Returns |
| :--- | :--- | :--- | :--- |
| `Selector` | Composite | Array | First child Success, or Failure |
| `Sequence` | Composite | Array | First child Failure, or Success |
| `Inverter` | Decorator | Single | Flipped child result |
| `Succeeder` | Decorator | Single | Always Success |
| `Condition` | Leaf | None | Success if predicate is true |
| `SetState` | Leaf | None | Always Success (triggers transition) |

---

## 💡 When to Use BehaviorTree vs. FSM Transitions

| Use BehaviorTree when... | Use FSM Transitions when... |
| :--- | :--- |
| Multiple competing priorities | Simple linear state flows |
| Priority can change every frame | Transitions are event-driven |
| Complex condition combinations | Few, well-defined transitions |
| AI needs to re-evaluate frequently | States are long-lived |

> [!TIP]
> BehaviorTrees and FSMs work best together. Use BT for high-level decision making (which behavior to run) and FSM states for executing that behavior.
