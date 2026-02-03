# API: BehaviorTree

The **BehaviorTree (BT)** module provides a functional, lightweight implementation of AI decision logic. Unlike object-oriented BT libraries, this one is **Functional**: nodes are functions that you compose together.

---

## 🌳 How Behavior Trees Work

A Behavior Tree is a tree of nodes that returns one of three statuses:
1.  **Success**: The task was completed.
2.  **Failure**: The task could not be completed.
3.  **Running**: The task is still in progress (e.g., walking to a target).

### The Heartbeat of BT
You typically run your tree inside an FSM state's `OnHeartbeat` or a Scheduler task.

---

## 🔧 Node Types

### 1. Composite Nodes (The Decision Makers)

#### `Selector(children)`
Runs children in order until one returns **Success** or **Running**.
*   It acts like an **OR** gate.
*   If child A fails, it tries child B.
*   If child B succeeds, the Selector returns Success.

#### `Sequence(children)`
Runs children in order until one returns **Failure** or **Running**.
*   It acts like an **AND** gate.
*   If child A succeeds, it tries child B.
*   If child B fails, the whole Sequence fails.

---

### 2. Decorator Nodes (The Logic Modifiers)

#### `Inverter(child)`
Flips Success to Failure and vice versa. **Running** remains unchanged.
*   Use this for "Not" logic (e.g., `Inverter(IsHungry)`).

#### `Succeeder(child)`
Always returns **Success** (unless the child is Running).
*   Use this for optional tasks that shouldn't break a sequence.

---

### 3. Leaf Nodes (The Action Takers)

#### `Condition(predicate)`
Returns Success if the predicate function returns true; otherwise returns Failure.
```lua
BT.Condition(function(fsm) return fsm.Health < 20 end)
```

#### `SetState(stateName)`
A utility node specifically for this framework. It changes the FSM state and returns **Success**.

---

## 🚀 Advanced Example: Soldier AI

Here is how you compose these nodes to create complex behaviors.

```lua
local BT = shared.FSM.BehaviorTree

local soldierAI = BT.Selector({
    -- 1. Check for danger first
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.IsUnderFire end),
        BT.SetState("SeekCover")
    }),

    -- 2. Attack if an enemy is visible
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.CanSeeEnemy end),
        BT.SetState("EngageTarget")
    }),

    -- 3. Default behavior: Patrol
    BT.SetState("Patrol")
})

-- RUNNING THE BT
-- Put this in your StateMachine implementation
function MyStateMachine:OnHeartbeat(fsm, dt)
    soldierAI(fsm) -- The context is passed through every node
end
```

---

## ⚠️ Internal Mechanics: The Context Passing

Every node in the tree is a specialized function that takes a `context` (usually the `fsm`). 
When you call `soldierAI(fsm)`, the `Selector` function is invoked. It then invokes its children, passing the `fsm` down the chain. 

### Why is this better than objects?
1.  **Tiny Footprint**: You can have 1,000 NPCs sharing the **exact same tree function**. Only the `fsm` (context) is unique to each NPC.
2.  **No Allocation**: Running the tree doesn't create new tables or objects, making it safe for 60FPS high-frequency updates.

---

## 📋 Status Constants

Check these in your leaf functions to tell the tree what to do next:
*   `BT.BehaviorTreeStatus.Success`
*   `BT.BehaviorTreeStatus.Failure`
*   `BT.BehaviorTreeStatus.Running`
