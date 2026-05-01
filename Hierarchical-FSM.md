# Hierarchical FSM

How to use `AddSubMachine()` to let one state machine delegate a state to a child machine in the current runtime.

> [!IMPORTANT]
> This page is based on `FSM/Orchestrator/Core/Factory/BaseStateMachine.luau`, especially the `AddSubMachine()` implementation and terminal outcome propagation logic.

---

## 1. What `AddSubMachine()` really does

A hierarchical FSM (HFSM) lets a parent machine treat an entire child FSM as one of its states.

In the current implementation, `AddSubMachine(name, subMachineClass, config)` creates a synthetic state with:

- `OnEnter` → instantiate child machine, share the parent context, connect signals, then `Start()` the child at `config.InitialState`
- `OnLeave` → disconnect signal listeners, cancel the child if it is still active, and clear the reference

The child machine is **not** an abstract concept. It is a real FSM instance with its own:

- ID
- lifecycle signals
- transition history
- current state
- cleanup path

---

## 2. Required config shape

`AddSubMachine()` requires both:

- `InitialState`
- `Transitions`

Supported config shape:

```lua
self:AddSubMachine("Combat", CombatFSM, {
    InitialState = "Approach",
    Transitions = {
        OnCompleted = "Recover",
        OnFailed = "Dead",
        OnCancelled = "Idle",
    },
    StoreReference = "CombatMachine",
})
```

### Meaning of each field

| Field | Required | Meaning |
| --- | --- | --- |
| `InitialState` | yes | state the child machine starts in |
| `Transitions.OnCompleted` | no | parent target when child calls `Finish()` |
| `Transitions.OnFailed` | no | parent target when child calls `Fail(reason)` |
| `Transitions.OnCancelled` | no | parent target when child calls `Cancel()` |
| `StoreReference` | no | context key where the created child instance is stored |

If `InitialState` or `Transitions` is missing, the current implementation logs an error and skips the sub-machine state.

---

## 3. Outcome propagation rules

The parent does not need to manually poll the child. `AddSubMachine()` wires the child lifecycle signals automatically.

| Child outcome | If config target exists | Otherwise |
| --- | --- | --- |
| `Completed` | parent `ChangeState({ Name = OnCompleted })` | parent `Finish()` |
| `Failed(reason)` | parent `ChangeState({ Name = OnFailed, Args = { reason } })` | parent `Fail(reason)` |
| `Cancelled` | parent `ChangeState({ Name = OnCancelled })` | parent `Cancel()` |

This means you can choose between:

- **mapping child outcomes to more parent work**, or
- **letting the child outcome bubble up to the parent's caller**

---

## 4. Parent and child share context by reference

The current implementation creates the child with:

```lua
Context = fsm.Context
```

That is the same table, not a clone.

### Why this is useful

- no serialization step
- no duplicate state table to keep in sync
- child can read the same `Entity`, `Target`, `Path`, or `PhaseIndex`
- parent can inspect child-written values after the child exits

### Why this deserves care

Because it is a shared table:

- parent and child can overwrite the same key
- “temporary” child keys can outlive the child if you do not clean them up
- a badly designed context becomes a hidden shared-global object

### Recommended pattern

Namescope child-specific keys:

```lua
Context = {
    Entity = bossEntity,
    Target = target,
    Combat = {
        BurstCount = 0,
        LastAttackAt = 0,
    },
}
```

---

## 5. Full example: boss phase machine

### Child machine

```lua
local CombatPhaseFSM = {
    Name = "CombatPhaseFSM",
    ValidStates = { "Approach", "Attack", "Done", "Fail" },
    InitialState = "Approach",
    TerminalStates = { "Done", "Fail" },
}

function CombatPhaseFSM:RegisterStates()
    self:AddState("Approach", {
        OnHeartbeat = function(state, fsm, dt)
            if fsm.Context.DistanceToTarget <= 10 then
                fsm.State = "Attack"
            end
        end,
    }, { "Attack", "Fail" })

    self:AddState("Attack", {
        OnEnter = function(state, fsm)
            fsm.Context.Combat.BurstCount += 1
            fsm:ScheduleTransition(1.5, "Done")
        end,
    }, { "Done", "Fail" })

    self:AddState("Done", function(fsm)
        fsm:Finish()
    end)

    self:AddState("Fail", function(fsm)
        fsm:Fail("combat phase failed")
    end)
end

return CombatPhaseFSM
```

### Parent machine

```lua
local BossFSM = {
    Name = "BossFSM",
    ValidStates = { "Intro", "Combat", "Recover", "Dead" },
    InitialState = "Intro",
    TerminalStates = { "Dead" },
}

function BossFSM:RegisterStates()
    self:AddState("Intro", function(fsm)
        fsm:ScheduleTransition(2, "Combat")
    end, { "Combat" })

    self:AddSubMachine("Combat", CombatPhaseFSM, {
        InitialState = "Approach",
        Transitions = {
            OnCompleted = "Recover",
            OnFailed = "Dead",
            OnCancelled = "Recover",
        },
        StoreReference = "CombatMachine",
    })

    self:AddState("Recover", function(fsm)
        if fsm.Context.Entity.Health <= 0 then
            fsm.State = "Dead"
            return
        end
        fsm:ScheduleTransition(3, "Combat")
    end, { "Combat", "Dead" })

    self:AddState("Dead", function(fsm)
        fsm:Finish()
    end)
end

return BossFSM
```

### Runtime flow

```text
  [*] ──→ Intro
  Intro ──→ Combat
  Combat ──child Completed──→ Recover
  Combat ──child Cancelled──→ Recover
  Combat ──child Failed─────→ Dead
  Recover ──→ Combat
  Recover ──→ Dead
  Dead ─────→ [*]
```

---

## 6. What `StoreReference` is for

If `StoreReference` is provided, the parent writes the child instance into `Context[StoreReference]`.

Example:

```lua
self:AddSubMachine("Combat", CombatPhaseFSM, {
    InitialState = "Approach",
    Transitions = { OnCompleted = "Recover" },
    StoreReference = "CombatMachine",
})
```

Then elsewhere:

```lua
local child = fsm.Context.CombatMachine
if child and child.State == "Attack" then
    print("child currently attacking")
end
```

Use this when:

- the parent wants to inspect live child state
- debug tooling wants a stable reference
- orchestration code may cancel or monitor the child indirectly

---

## 7. Lifecycle and cleanup

Current `AddSubMachine()` behavior on parent exit:

1. disconnect child signal listeners
2. if child is still active, call `Cancel()`
3. clear `self.Machine`

That means you usually do **not** need to manually cancel the child when the parent leaves the sub-machine state.

### Practical implication

If the child spawns extra resources of its own, it should still manage them through its own cleanup path:

- `Manage()`
- `OnLeave`
- `OnCleanup`

HFSM cleanup is cooperative: the parent cleans up the parent-child connection, and the child cleans up child-owned resources.

---

## 8. When to use HFSM vs plain states

Use HFSM when:

- a single parent state has many internal steps
- that internal logic is meaningful on its own
- multiple parent machines could reuse the same child machine
- you want child success/failure/cancel to map cleanly into parent phases

Do **not** use HFSM when:

- the child would only have one trivial state
- the “sub-machine” is really just a helper function
- the parent and child would constantly fight over the same context keys

---

## 9. Common mistakes

### Mistake: forgetting `InitialState`

The current implementation logs an error and the HFSM state does not work.

### Mistake: assuming the child gets a copied context

It gets the same table reference.

### Mistake: storing per-child scratch keys at the top level forever

Clean them up or nest them.

### Mistake: expecting `StoreReference` to clear the context key automatically

`self.Machine` is cleared internally on leave, but if you care about `Context[StoreReference]` cleanliness, clear that key yourself in parent cleanup logic.

### Mistake: using HFSM where a normal state table would be simpler

HFSM is for phase decomposition, not for every multi-line state.

---

## Related guides

- [Architecture](Architecture)
- [Examples](Examples)
- [Best Practices](Best-Practices)
- [Debugging](Debugging)
