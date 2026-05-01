# Best Practices

Practical guidance for writing FSMs, Entities, and debugging tooling that fit the way the current runtime actually works.

> [!IMPORTANT]
> This page is based on the current implementations of `BaseEntity`, `BaseStateMachine`, `Factory`, `Scheduler`, `ServiceManager`, and the reference modules in `example/`.

---

## 1. Start with the right mental split

The cleanest RBXStateMachine code always separates these concerns:

- **Entity schema** → authoritative, validated game state
- **Entity context** → runtime-only references like `Instance`, `Humanoid`, `Animator`
- **FSM context** → decision inputs, shared references, and orchestration state
- **state logic** → transitions, timers, and behavior
- **cleanup** → resource release and lifecycle teardown

If you keep those responsibilities distinct, the rest of the framework becomes predictable.

---

## 2. Choose the right timing primitive

The current runtime gives you four timing styles. Use them intentionally.

### Decision table

| Tool | Best for | How it fires | Best example |
| --- | --- | --- | --- |
| `ScheduleTransition(seconds, targetState, args?)` | one-shot delayed exit from the current state | polled in `_Update()` against `StateDuration` | `TrafficLightFSM` `Red -> Green` |
| `Timeout` + `OnTimeout` | state-owned expiry rule | once per state entry | `Spinning` / timed combat states |
| `Transitions[].Condition` | reactive branching based on data | every `_Update()` tick | distance checks, flags, health gates |
| `WaitSpan` | delayed **same-state re-entry** / polling loop | consumed by `ChangeState()` / same-state re-entry path | `DoorStateMachineExample` |

### 2.1 Use `ScheduleTransition()` for fixed exits

`example/TrafficLightFSMExample.luau` is the model pattern:

```lua
self:AddState("Red", function(fsm)
    fsm.Context.Cycles = (fsm.Context.Cycles or 0) + 1
    fsm:ScheduleTransition(4, "Green")
end, { "Green", "Maintenance" })
```

Use this when the state should deterministically leave after a known duration.

**Why it is preferred:**

- auto-cancels when the FSM leaves the state
- no stray `task.delay` closures
- shows up cleanly in transition history and debugging
- matches the engine's own `StateDuration` timing model

### 2.2 Use `Timeout` for state-owned deadlines

When the timeout belongs to the state definition itself, make that explicit:

```lua
self:AddState("Spin", {
    OnEnter = function(state, fsm)
        fsm.Entity.IsActive = true
        fsm.Entity:UpdateEntity()
    end,

    OnHeartbeat = function(state, fsm, dt)
        -- live work while in state
    end,

    Timeout = 2,
    OnTimeout = "Idle",
}, { "Idle" })
```

Use this when the question is:

> “How long may the machine stay in this state?”

not:

> “How long from now until I want a one-shot transition?”

### 2.3 Use `Transitions[].Condition` for reactive exits

Table states support declarative transition conditions that are evaluated each update:

```lua
self:AddState("Patrol", {
    OnHeartbeat = function(state, fsm, dt)
        -- movement logic
    end,
    Transitions = {
        {
            TargetState = "Chase",
            Condition = function(fsm)
                return fsm.Context.TargetVisible == true
            end,
        },
    },
}, { "Chase" })
```

This is the right tool when exits depend on live data rather than a timer.

### 2.4 Use `WaitSpan` for deliberate same-state re-entry

`example/DoorStateMachineExample.luau` shows the clearest valid `WaitSpan` use:

```lua
self:AddState("Opening", function(fsm)
    if fsm.DoorEntity and not fsm.DoorEntity.IsOpen then
        local result = fsm.DoorEntity:Open()
        if not result then
            fsm.State = "Failed"
            return
        end
    end

    fsm.WaitSpan = 0.5
    fsm.State = (fsm.StateDuration < 5 and fsm.State or "Completed")
end, { "Completed", "Failed", "Opening" })
```

That pattern means:

- do work now
- wait 0.5 seconds
- re-enter the **same** state
- re-check whether the job is done

### 2.5 Rule of thumb

```text
┌────────────────────────────┐
│ Need a delay or transition?│
└──────────────┬─────────────┘
               ▼
┌──────────────────────────────┐
│ Is it a fixed one-shot exit? │
└───────┬───────────────┬──────┘
        │ Yes           │ No
        ▼               ▼
┌────────────────────┐  ┌────────────────────────────────────┐
│ ScheduleTransition │  │ Is the deadline part of the state itself? │
└────────────────────┘  └───────────┬───────────────┬────────┘
                                     │ Yes           │ No
                                     ▼               ▼
                        ┌─────────────────────┐   ┌────────────────────────────────────┐
                        │ Timeout + OnTimeout │   │ Does it depend on live data every tick? │
                        └─────────────────────┘   └───────────┬───────────────┬────────┘
                                                               │ Yes           │ No
                                                               ▼               ▼
                                             ┌────────────────────────┐   ┌──────────────────────────────────────────┐
                                             │ Transitions[].Condition │   │ Do you want delayed re-entry into the same state? │
                                             └────────────────────────┘   └───────────┬───────────────┬─────────────┘
                                                                                        │ Yes           │ No
                                                                                        ▼               ▼
                                                                              ┌──────────┐   ┌──────────────────────────┐
                                                                              │ WaitSpan │   │ Refactor the state shape │
                                                                              └──────────┘   └──────────────────────────┘
```

---

## 3. Context management: put data in the right place

Context misuse is the fastest way to make a good codebase feel random.

### 3.1 Put replicated or persistent game state in schema

Good schema fields:

- `Health`
- `IsOpen`
- `CurrentTargetId`
- `PhaseIndex`
- `Coins`

If the server authoritatively owns it and clients may need to observe it, it belongs in schema.

### 3.2 Put runtime references in context

Good context values:

- `Instance`
- `Humanoid`
- `Path`
- `DoorEntity`
- `SpawnPoint`
- `TargetPart`

These are usually not serializable, not meaningful to persist, and not appropriate for direct replication.

### 3.3 Keep FSM context narrow

A clean FSM creation call looks like this:

```lua
local fsm = Orchestrator.CreateStateMachine({
    StateMachineClass = "GuardFSM",
    StateMachineId = "Guard_42_FSM",
    Context = {
        Entity = guardEntity,
        EntityId = "Guard_42",
        PatrolPoints = patrolPoints,
        SpawnPosition = spawnPosition,
    },
})
```

A messy one looks like this:

```lua
Context = {
    Everything = workspace,
    PlayerList = Players:GetPlayers(),
    RawServices = game:GetChildren(),
    FullConfig = giantTable,
}
```

Prefer small, intention-revealing context.

### 3.4 Remember that sub-machines share parent context **by reference**

`AddSubMachine()` creates child machines with:

```lua
Context = fsm.Context
```

That means parent and child see the same table. This is powerful, but it means you should:

- add new keys instead of clobbering shared keys
- avoid “god context” tables that many machines mutate simultaneously
- treat context like shared orchestration state, not a global junk drawer

---

## 4. Build Entities for commit clarity

### 4.1 Declare `Mutable = true` when the entity should commit

If the entity is ever going to call `UpdateEntity()`, declare it explicitly:

```lua
local DoorEntity = {
    Name = "DoorEntity",
    Mutable = true,
    Schema = {
        IsOpen = { Type = "boolean", Replicate = true },
    },
}
```

Without `Mutable = true`, `BaseEntity:UpdateEntity()` returns `false` and logs an error.

### 4.2 Keep `ApplyChanges()` side-effect focused

`ApplyChanges()` should react to commits, not re-authorize or re-commit them.

**Good:**

```lua
function DoorEntity:ApplyChanges(changes)
    if changes.IsOpen ~= nil then
        self.Instance.StatusLight.Color = changes.IsOpen
            and Color3.fromRGB(0, 255, 0)
            or Color3.fromRGB(255, 0, 0)
    end
end
```

**Bad:**

```lua
function DoorEntity:ApplyChanges(changes)
    self.IsOpen = changes.IsOpen
    self:UpdateEntity()
end
```

The framework already committed the data before `ApplyChanges()` runs.

### 4.3 Use explicit domain methods on entities

`example/DoorEntityExample.luau` is a good pattern:

```lua
function DoorEntity:Open()
    self.IsOpen = true
    self.Color = Color3.fromRGB(0, 255, 0)
    self.Locked = false
    return self:UpdateEntity()
end
```

This is much cleaner than sprinkling field writes everywhere in gameplay scripts.

### 4.4 Reserve schema for meaningful state

Do **not** flood schema with short-lived scratch values unless they matter for replication, persistence, or inspection.

Good scratch storage:

- local variables inside a state
- FSM context
- cached private runtime objects derived in `GetContext()`

---

## 5. Handle errors where they happen

The framework protects many internal paths, but you still own your domain logic.

### 5.1 Fail fast when preconditions are wrong

Example:

```lua
self:AddState("Validate", function(fsm)
    if not fsm.Context.DesiredState then
        fsm:Fail("No desired state provided")
        return
    end

    if fsm.Context.IsSealedForcefield then
        fsm:Fail("Door is sealed by forcefield")
        return
    end

    fsm.State = "Opening"
end, { "Opening", "Failed" })
```

Prefer explicit `Fail(reason)` over silent returns when the caller needs a real failure signal.

### 5.2 Wrap external service boundaries

The framework catches many state callback failures, but risky operations should still be isolated:

- `DataStoreService`
- pathfinding
- custom networking
- assets that may not exist yet
- any code that yields unpredictably

```lua
local ok, result = pcall(function()
    return expensiveOrFragileCall()
end)

if not ok then
    fsm:Fail(result)
    return
end
```

### 5.3 Connect lifecycle signals where the caller cares

`CreateStateMachine()` gives you real lifecycle hooks:

```lua
local job = Orchestrator.CreateStateMachine({
    StateMachineClass = "DoorStateMachine",
    StateMachineId = "DoorJob_001",
    Context = { DoorEntity = door },
})

job.Completed:Connect(function()
    print("Door workflow completed")
end)

job.Failed:Connect(function(reason)
    warn("Door workflow failed:", reason)
end)
```

### 5.4 Let the runtime's reentrance guard work for you

`ChangeState()` already queues transitions that occur during an in-flight transition. Do not build your own ad-hoc “am I transitioning?” flag unless you truly need higher-level domain coordination.

---

## 6. Cleanup patterns that do not leak

### 6.1 Use `Manage()` for disposables

Both entities and FSMs support `Manage()`.

Register these:

- `RBXScriptConnection`
- `Instance`
- functions
- tables with `:Destroy()`

Example:

```lua
local conn = button.Activated:Connect(function()
    -- ...
end)

fsm:Manage(conn)
```

### 6.2 Use `OnLeave` for state-scoped cleanup

If something only lives for a single state, clean it up in `OnLeave`.

```lua
self:AddState("Charging", {
    OnEnter = function(state, fsm)
        state.Sound = Instance.new("Sound")
        state.Sound.Parent = fsm.Entity.Instance
        state.Sound:Play()
    end,
    OnLeave = function(state, fsm)
        if state.Sound then
            state.Sound:Destroy()
            state.Sound = nil
        end
    end,
})
```

### 6.3 Use `OnCleanup` for FSM-wide teardown

The base class calls `OnCleanup()` during teardown. `example/DoorStateMachineExample.luau` uses it to reset the door state on exit.

### 6.4 Use `Cleanup` for Entity-wide teardown

`BaseEntity` uses `Cleanup()` rather than `OnCleanup()`.

If you are cleaning custom entity resources, override `Cleanup()`.

### 6.5 Avoid unmanaged background loops

If you spawn a loop or schedule background work, make sure something can cancel it when the owning entity or FSM is destroyed.

---

## 7. Testing patterns that match the codebase

The repository's automated tests show a clear pattern: isolate behavior, assert contract, and write targeted guards around regression-prone internals.

### 7.1 Keep transition logic small enough to test

Good tests are easiest when your conditions are tiny and pure:

```lua
local function shouldChase(fsm)
    return fsm.Context.TargetVisible and fsm.Context.Distance < 20
end
```

Then use that function in `Transitions[].Condition` and test it separately.

### 7.2 Use mock harnesses for subsystem tests

The repo ships with:

- `ServiceManager/Tests/Mocks/MockOrchestrator.luau`
- `ServiceManager/Tests/Mocks/MockNexus.luau`

Those mocks let tests exercise UI and orchestration logic without booting the full game.

### 7.3 Write source-level guard tests for bug-prone internals

The current specs intentionally lock in tricky behaviors such as:

- `ChangeState` validation order
- `_pendingKeys` handling for nil writes
- same-state `WaitSpan` re-entry
- timeout single-fire semantics
- context switching in ServiceManager

That is a strong pattern to follow for your own extensions: test the exact contract that once broke.

### 7.4 Prefer explicit assertions over “it did not error”

Bad test:

```lua
it("works", function()
    myFSM:Start()
end)
```

Better test:

```lua
it("enters Idle on start", function()
    myFSM:Start({ State = "Idle" })
    expect(myFSM.State).toEqual("Idle")
end)
```

---

## 8. Performance habits that scale

### 8.1 Choose FSM priority deliberately

Default render-priority is convenient, but not always appropriate.

Use `Render` only when the machine genuinely needs every frame.

Typical mapping:

- player-critical animation/input → `Render`
- active combat AI → `High`
- standard NPC logic → `Medium`
- ambient/background simulation → `Low` or `Background`

### 8.2 Avoid yielding inside render-priority work

Render-priority FSMs run inline in `BaseStateMachine.Step(dt)`. A yield there can stall the whole heartbeat path.

### 8.3 Rate-limit noisy replication

If an entity changes constantly, add a replication rate limit:

```lua
Replication = {
    Enabled = true,
    RateLimit = 20,
}
```

In the current factory implementation, that means “at most 20 packets per second for this entity”.

### 8.4 Pool bursty entities

Projectiles, transient hitboxes, or effect wrappers should prefer pooling over constant allocate/destroy churn.

### 8.5 Measure with the runtime's own tools

Before you optimize, inspect:

- `Scheduler.PerformanceManager:GetStatsSnapshot()`
- `fsm.Perf`
- ServiceManager `TASKS`
- ServiceManager `PROFILER`
- ServiceManager `INSIGHTS`

---

## 9. Anti-patterns to avoid

### Anti-pattern: `task.delay` for simple state timers

```lua
task.delay(3, function()
    if fsm.State == "Idle" then
        fsm.State = "Spin"
    end
end)
```

Prefer `ScheduleTransition(3, "Spin")`.

### Anti-pattern: giant context tables

If every state needs to dig through 20 unrelated keys, the machine is too coupled.

### Anti-pattern: putting `Instance` references in replicated schema

Put them in context or derive them in `GetContext()`.

### Anti-pattern: duplicating unique IDs on purpose

The current factory returns the existing entity/FSM when IDs collide. New parameters are not applied.

### Anti-pattern: relying on stale snippets that manually call `:Start()` after every create

That is no longer the primary pattern. `CreateStateMachine()` auto-starts unless `AutoStart = false`.

### Anti-pattern: mixing entity visualization and decision logic everywhere

Keep visuals in entities, decisions in FSMs.

---

## 10. Practical checklist

Before you consider a new machine/entity pair “done”, check:

- [ ] Entity schema includes only authoritative state
- [ ] Entity has `Mutable = true` if it commits with `UpdateEntity()`
- [ ] Runtime references live in context, not schema
- [ ] FSM timing uses the correct primitive
- [ ] `OnLeave`, `OnCleanup`, and `Cleanup` own cleanup responsibilities
- [ ] duplicate IDs are impossible or intentionally handled
- [ ] lifecycle signals are connected where the caller cares
- [ ] task/FSM cost has been inspected in `PROFILER` or `TASKS`

---

## Related guides

- [Examples](Examples)
- [Hierarchical FSM](Hierarchical-FSM)
- [Performance Tuning](Performance-Tuning)
- [Debugging](Debugging)
- [Production Readiness](Production-Readiness)
- [Tests](Tests)
