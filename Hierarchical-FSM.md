# Hierarchical FSM
Nest one state machine inside another to decompose complex behaviors into focused, reusable sub-machines.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Factory/BaseStateMachine.luau` — specifically `AddSubMachine`, `SubStateConfig`, and terminal-state propagation logic.

---

## 🎯 Overview

A hierarchical FSM (HFSM) allows a parent state machine to delegate one of its states to a child state machine. When the parent enters that state, a new sub-machine instance is created and started. The parent waits for the sub-machine to reach a terminal outcome and then transitions accordingly.

Sub-machines share the parent's `Context` table **by reference**. Any key written into `Context` inside the sub-machine is immediately visible to the parent — and vice versa. The sub-machine maintains its own independent `_state` variable and lifecycle signals (`Completed`, `Failed`, `Cancelled`).

When the sub-machine finishes, it fires the appropriate lifecycle signal. The parent's `Transitions` map intercepts that signal and drives the parent to the configured next state. If a transition target is not configured for a given outcome, the outcome **propagates up** — e.g., a sub-machine failure calls `parent:Fail(reason)`.

Cleanup is automatic: when the parent leaves the sub-machine state (`OnLeave`), the sub-machine is cancelled (if still active) and its signals are disconnected. A parent `Destroy()` cascades through all `_cleanupTasks`, which includes any objects registered via `Manage()`.

---

## 📚 Concepts / Patterns

### Pattern 1: `SubStateConfig` shape

`AddSubMachine` accepts a `config` table that controls how the sub-machine is created and how its outcomes map to parent transitions.

```lua
-- SubStateConfig shape:
-- {
--   InitialState  : string         -- required; first state for the sub-machine
--   Transitions   : {
--     OnCompleted : string?        -- parent state to enter on sub-machine Finish()
--     OnFailed    : string?        -- parent state to enter on sub-machine Fail()
--     OnCancelled : string?        -- parent state to enter on sub-machine Cancel()
--   }
--   StoreReference: string?        -- if set, writes the sub-machine into Context[StoreReference]
-- }
self:AddSubMachine("CombatState", CombatFSM, {
    InitialState = "Approach",
    Transitions = {
        OnCompleted  = "Retreat",
        OnFailed     = "Flee",
        OnCancelled  = "Idle",
    },
    StoreReference = "CombatMachine",
})
```

If `OnCompleted` is omitted and the sub-machine calls `Finish()`, the parent itself calls `Finish()` — completion propagates upward automatically.

### Pattern 2: Parent-child context sharing

The sub-machine receives `Context = fsm.Context` — the exact same table reference. This is intentional: it lets sub-states read shared data like `Target`, `Health`, and `PhaseIndex` without serialization.

```lua
-- Parent sets up shared context
local BossFSM = BaseStateMachine.Extend({
    className = "BossFSM",
    validStates = { "Phase1", "Phase2", "Dead" },
    terminalStates = { "Dead" },
})

function BossFSM:RegisterStates()
    -- Sub-machine for Phase1 reads/writes self.Context.PhaseIndex
    self:AddSubMachine("Phase1", Phase1FSM, {
        InitialState = "Engage",
        Transitions  = { OnCompleted = "Phase2", OnFailed = "Dead" },
        StoreReference = "Phase1Machine",
    })
    self:AddSubMachine("Phase2", Phase2FSM, {
        InitialState = "Enrage",
        Transitions  = { OnCompleted = "Dead" },
    })
    self:AddState("Dead", function(fsm) fsm:Finish() end)
end
```

> [!CAUTION]
> Do **not** write mutable state into the shared `Context` from multiple concurrent sub-machines. Because the context is a shared reference, race conditions are possible if two sub-machines are active simultaneously (which should not happen — an FSM can only be in one state at a time, but async operations inside `OnHeartbeat` can overlap).

### Pattern 3: Terminal state propagation

If the sub-machine completes and the `Transitions` map does not specify a target, the outcome propagates automatically:

| Sub-machine outcome | `Transitions` key | Parent behavior |
|---|---|---|
| `Finish()` | `OnCompleted` present | `parent.State = OnCompleted` |
| `Finish()` | `OnCompleted` absent | `parent:Finish()` |
| `Fail(reason)` | `OnFailed` present | `parent.State = OnFailed` |
| `Fail(reason)` | `OnFailed` absent | `parent:Fail(reason)` |
| `Cancel()` | `OnCancelled` present | `parent.State = OnCancelled` |
| `Cancel()` | `OnCancelled` absent | `parent:Cancel()` |

### Pattern 4: Cleanup and destroy cascade

When the parent **leaves** a sub-machine state (e.g., `OnLeave` fires), the sub-machine is cancelled and its signal connections are cleaned up:

```lua
-- Handled internally by AddSubMachine:
function subMachineState:OnLeave(fsm)
    for _, conn in ipairs(self._connections) do conn:Disconnect() end
    if self.Machine and self.Machine.IsActive then
        self.Machine:Cancel()
    end
    self.Machine = nil
end
```

Calling `parent:Destroy()` also cascades: the parent iterates `_cleanupTasks` (populated by `Manage()`), destroying every tracked object. Register sub-machines via `self:Manage(subMachine)` if you create them outside `AddSubMachine`.

---

## 🚀 Examples

### Example 1: NPC Combat (Approach / Attack / Retreat)

```lua
local CombatFSM = BaseStateMachine.Extend({
    className    = "CombatFSM",
    validStates  = { "Approach", "Attack", "Done", "Fail" },
    terminalStates = { "Done", "Fail" },
    InitialState = "Approach",
})

function CombatFSM:RegisterStates()
    self:AddState("Approach", {
        OnEnter = function(state, fsm)
            -- Move toward target; transition to Attack when close
        end,
        OnHeartbeat = function(state, fsm, dt)
            if fsm.Context.DistanceToTarget < 5 then
                fsm.State = "Attack"
            end
        end,
    }, { "Attack", "Fail" })

    self:AddState("Attack", {
        OnEnter = function(state, fsm)
            -- Swing weapon
        end,
        OnHeartbeat = function(state, fsm, dt)
            if fsm.Context.TargetDead then fsm:Finish() end
            if fsm.Context.SelfHealth <= 0 then fsm:Fail("died") end
        end,
    })

    self:AddState("Done",  function(fsm) fsm:Finish() end)
    self:AddState("Fail",  function(fsm) fsm:Fail("combat failed") end)
end

-- Parent NPC FSM uses CombatFSM as a sub-machine state
local NpcFSM = BaseStateMachine.Extend({
    className   = "NpcFSM",
    validStates = { "Idle", "Combat", "Retreat", "Flee" },
})

function NpcFSM:RegisterStates()
    self:AddState("Idle", {
        OnHeartbeat = function(state, fsm, dt)
            if fsm.Context.EnemyDetected then fsm.State = "Combat" end
        end,
    }, { "Combat" })

    self:AddSubMachine("Combat", CombatFSM, {
        InitialState = "Approach",
        Transitions  = { OnCompleted = "Retreat", OnFailed = "Flee" },
    })

    self:AddState("Retreat", { OnEnter = function(state, fsm) print("Retreating") end })
    self:AddState("Flee",    { OnEnter = function(state, fsm) print("Fleeing!")   end })
end
```

### Example 2: Boss multi-phase fight

```lua
local BossFSM = BaseStateMachine.Extend({
    className      = "BossFSM",
    validStates    = { "Phase1", "Phase2", "Death" },
    terminalStates = { "Death" },
    InitialState   = "Phase1",
})

function BossFSM:RegisterStates()
    -- Phase1 sub-machine: keep a reference for health thresholds
    self:AddSubMachine("Phase1", Phase1CombatFSM, {
        InitialState   = "Idle",
        Transitions    = { OnCompleted = "Phase2" },
        StoreReference = "Phase1Machine",  -- accessible as fsm.Context.Phase1Machine
    })

    self:AddSubMachine("Phase2", Phase2EnrageFSM, {
        InitialState = "Enrage",
        Transitions  = { OnCompleted = "Death" },
    })

    self:AddState("Death", function(fsm)
        -- play death animation, then finish
        fsm:Finish()
    end)
end

-- Retrieve Phase1 sub-machine from context after starting:
-- bossFSM.Context.Phase1Machine  -- the running Phase1CombatFSM instance
```

> [!TIP]
> Use `StoreReference` when you need to call methods on the sub-machine after it starts (e.g., to pass it new data or query its current state externally).

### Example 3: Multi-step quest with checkpoints

```lua
-- Each step is a focused sub-machine that knows only about its own objective.
local QuestFSM = BaseStateMachine.Extend({
    className   = "QuestFSM",
    validStates = { "Step1Gather", "Step2Deliver", "Step3Report", "Completed", "Failed" },
    terminalStates = { "Completed", "Failed" },
    InitialState = "Step1Gather",
})

function QuestFSM:RegisterStates()
    self:AddSubMachine("Step1Gather", GatherItemsFSM, {
        InitialState = "Searching",
        Transitions  = {
            OnCompleted = "Step2Deliver",
            OnFailed    = "Failed",
            OnCancelled = "Failed",
        },
    })

    self:AddSubMachine("Step2Deliver", DeliverItemsFSM, {
        InitialState = "Travelling",
        Transitions  = { OnCompleted = "Step3Report", OnFailed = "Failed" },
    })

    self:AddSubMachine("Step3Report", ReportToNpcFSM, {
        InitialState = "WalkToNPC",
        Transitions  = { OnCompleted = "Completed" },
    })

    self:AddState("Completed", function(fsm) fsm:Finish() end)
    self:AddState("Failed",    function(fsm) fsm:Fail("quest failed") end)
end
```

Each sub-machine writes its progress into the shared `Context` (`Context.ItemsGathered`, `Context.DeliveryLocation`, etc.), making the data available to all sibling steps.

---

## ✅ Best Practices

- **One responsibility per sub-machine.** A sub-machine that does too many things is just a regular mega-state. If a sub-machine has more than ~6 states, consider splitting it further.
- **Use `StoreReference` only when you need the running instance externally.** Don't store references by default — it adds coupling between the parent and the sub-machine's internals.
- **Always define all three `Transitions` keys** (`OnCompleted`, `OnFailed`, `OnCancelled`). Missing keys silently propagate the outcome upward, which may surprise callers.
- **Keep sub-machine context writes additive.** Write new keys; don't overwrite keys that the parent or siblings depend on (e.g., do not reset `Context.Health` inside a combat sub-machine).
- **Register disposable objects with `Manage()`.** Anything created in `OnEnter` that is not cleaned up by `OnLeave` (connections, instances) should be tracked via `fsm:Manage(obj)` so parent `Destroy()` catches it.

---

## ❌ Anti-Patterns

- **Nesting deeper than 4 levels.** Each level adds one more hop in the signal chain. Beyond 4 levels, debugging state propagation becomes impractical and call stacks grow. Flatten the design instead.
- **Circular sub-machines.** A sub-machine whose `OnCompleted` target is itself (or an ancestor) creates an infinite loop. The engine will not detect this — you will see runaway creation of new instances.
- **Sharing mutable state outside Context.** Passing a table reference other than `Context` into a sub-machine (e.g., `subConfig.SharedTable = someTable`) creates invisible coupling. Use `Context` exclusively for shared data.
- **Yielding inside `Render`-priority state machines.** Render-priority (Priority = 1) machines run inline on `Heartbeat` without `task.spawn`. Any yield in `OnEnter`/`OnHeartbeat` will stall the entire step. Use `Medium` or higher priority if your sub-machine states yield.
- **Creating sub-machines outside `AddSubMachine` and forgetting `Manage()`.** Sub-machines created manually and not registered via `Manage()` will leak if the parent is destroyed before the sub-machine reaches a terminal state.

---

## 🚨 Common Mistakes

1. **`AddSubMachine` called without `InitialState`** — The call logs an ERROR and returns without registering the state. The parent FSM will error when it attempts to transition into that state name. Always provide `config.InitialState`.

2. **`AddSubMachine` called without `Transitions`** — Same result: logged ERROR, no state registered. Even if you want all outcomes to propagate, pass `Transitions = {}`.

3. **Forgetting that `Context` is shared by reference** — Writing `fsm.Context = {}` inside a sub-machine replaces the reference for that machine only (due to `rawset`). Use `fsm.Context.MyKey = value` instead.

4. **Calling `parent:Destroy()` while a sub-machine is mid-transition** — The `OnLeave` guard calls `Machine:Cancel()`, which is safe. But if you call `parent:Destroy()` from inside the sub-machine's `OnEnter` callback, the parent may not have committed the new state yet. Always defer destroy calls with `task.defer`.

---

## 🔗 See Also

- [API: BaseStateMachine](API-BaseStateMachine)
- [Best Practices](Best-Practices)
- [Architecture](Architecture)
- [Glossary](Glossary)
