# API: BaseStateMachine

The **BaseStateMachine** is the abstract foundation for all logic controllers. It manages time, priority-based updates, and transition safety.

---

## 🏗️ The Property Hierarchy (Shadowing)
BaseStateMachine uses a custom `__index` to allow for ergonomic coding. When you access `fsm.SomeKey`, the framework checks in this order:

1.  **Reserved Fields**: Check if the key is a built-in property like `State` or `Id`.
2.  **Class Methods**: Check if the key is a function you defined in your implementation module (e.g., `fsm:MyHelper()`).
3.  **Context Shortcut**: Check if the key exists in `fsm.Context`. This allows you to write `fsm.Player` instead of `fsm.Context.Player`.
4.  **Raw Table**: Check the instance table itself.

---

## 🔧 Core Methods

### `Start(params)`
Initiates the state machine and registers it with the [Global Heartbeat Loop](Architecture#stage-3-runtime-loop).
*   **params.State**: The string name of the initial state.
*   **params.Args**: (Optional) An array of arguments to pass to the initial state's `OnEnter` function.
> [!IMPORTANT]
> Calling `Start` on an already active machine is a no-op.

### `AddState(name, state, validOutcomes)`
Registers a state.
*   **name**: Unique identifier.
*   **state**: Either a `function` or a `StateObject` (see below).
*   **validOutcomes**: (Optional) A list of state names this state is allowed to transition to. If provided, any transition to an unlisted state will trigger an `ERROR` log and fail.

### `ChangeState(params)`
Triggers a transition.
*   **params.Name**: Target state.
*   **params.Args**: (Optional) Arguments for `OnEnter`.
> [!NOTE]
> You can also use the shorthand `fsm.State = "NewState"`.

---

## 🧠 State Definitions

### 1. Simple Function States
Best for one-off logic.
```lua
fsm:AddState("Idle", function(fsm, player)
    print("Player entered:", player.Name)
    fsm.State = "Running"
end)
```

### 2. StateObjects (Full Lifecycle)
Best for persistent behaviors.
```lua
fsm:AddState("Patrol", {
    OnEnter = function(self, fsm, waitTime) 
        fsm.WaitSpan = waitTime 
    end,
    OnHeartbeat = function(self, fsm, dt) 
        -- Runs every (Priority) frames
    end,
    OnLeave = function(self, fsm) 
        -- Runs right before transitioning out
    end,
    Transitions = {
        { 
            TargetState = "Alert", 
            Condition = function(fsm, dt) return fsm.CanSeeEnemy end 
        }
    }
})
```

---

## 🔗 Hierarchical FSMs (Sub-Machines)

`AddSubMachine` allows you to treat an entire StateMachine class as a single state in a parent machine.

```lua
fsm:AddSubMachine("Combat", CombatAIClass, {
    InitialState = "Approach",
    Transitions = {
        OnCompleted = "Victory",
        OnFailed = "Retreat",
    },
    StoreReference = "ActiveCombat" -- self.ActiveCombat will point to the child
})
```

*   **Context Passing**: The child FSM **inherits the parent's Context table**. Any data you put in `fsm.Context` on the parent is instantly available to the child.
*   **Lifecycle Sync**: If the parent transitions out of the "SubMachine" state, the child is automatically `Cancelled`.

---

## ⏳ Critical Logic: The `WaitSpan`

The `WaitSpan` is a built-in "wait" mechanic that prevents state-transition race conditions.

### How it works internally:
1.  When you set `fsm.WaitSpan = 5`, the machine sets a timer.
2.  It increments an internal `_transitionId`.
3.  Even if you call `fsm.State = "Foo"` multiple times, only the **latest** call is executed when the timer expires.

### ⚠️ Edge Case: The Race Condition
If you set `fsm.WaitSpan = 5` and then immediately (within the same Lua thread) call `fsm.ChangeState`, the second call will **invalidiate** the WaitSpan. 
> [!CAUTION]
> Setting `fsm.State` always resets `fsm.WaitSpan` to `0` immediately to ensure clean transitions.

---

## ⚖️ Update Priorities

The `Priority` setting determines how often `OnHeartbeat` and `Transitions` are checked.

| Priority | Interval (60fps) | Best Use Case |
| :--- | :--- | :--- |
| **1 (Render)** | ~16ms | Camera control, smooth VFX |
| **5 (Medium)** | ~83ms | Standard AI, Pathfinding checks |
| **30 (Background)**| ~500ms | Telemetry, hunger/thirst loops |

> [!TIP]
> Each FSM is assigned a random **Frame Offset**. This ensures that if you have 100 FSMs with Priority 10, only 10 will run on any single frame, perfectly distributing the CPU load.

---

## 🧹 Managed Cleanup

Always use `self:Manage(object)` for any scratch instances, connections, or child objects.
*   When the FSM is `Destroyed`, it will automatically call `:Disconnect()` on connections and `:Destroy()` on Instances.
*   This prevents memory leaks in long-running servers.
