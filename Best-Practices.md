# Best Practices & Patterns

This page documents the recommended architectural patterns for building complex systems with RBXStateMachine. These strategies are born from the internal mechanics of the framework.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Added explicit production security guidance, new patterns, and a comprehensive Anti-Patterns section. Corrected cleanup semantics to match the current runtime.

---

## 🔗 The "Context Pattern" (Linking Brain to Body)

A common question is: *How do I give my FSM access to its Entity?*

### The Strategy
Always use the `Context` parameter during creation. The Orchestrator injects the context into both objects, and the FSM's [Context Shadowing](API-BaseStateMachine) makes access seamless.

```lua
-- In your Spawner Script
local entity = Orchestrator.CreateEntity({ EntityClass = "GuardEntity", ... })

local fsm = Orchestrator.CreateStateMachine({
    StateMachineClass = "GuardAI",
    Context = { 
        Entity = entity,  -- Link here
        TargetPart = workspace.Goal 
    }
})

-- In your FSM Implementation (GuardAI.luau)
function GuardAI:RegisterStates()
    self:AddState("Identify", function(fsm)
        -- 'fsm.Entity' shadow-loads from Context automatically!
        fsm.Entity.IsAlert = true 
        fsm.Entity:UpdateEntity()
        
        print("Moving to:", fsm.TargetPart.Name)
    end)
end
```

---

## 🛡️ Handling Failure & Retries

FSMs can fail for many reasons (logic errors, targets becoming nil, timeouts).

### 1. The `Failed` Signal
Always listen to the `Failed` signal when spawning critical AI.
```lua
local brain = Orchestrator.CreateStateMachine({ ... })
brain.Failed:Connect(function(reason)
    warn("AI Crashed:", reason)
    -- Logic to respawn or alert a fallback system
end)
```

### 2. Automatic Retries
The Orchestrator provides a helper to "reboot" a crashed machine while preserving its context.
```lua
Orchestrator.RetryStateMachine(fsmId)
```
> [!TIP]
> Use this for transient failures like pathfinding failing due to a temporary obstacle.

---

## 🧊 Avoiding "Mega-States"

If a state function is more than 50 lines long, you are likely working against the framework.

### Recommended Pattern: Sub-Machines
Instead of one giant `Combat` state with 10 `if` statements, use `AddSubMachine`.
- **Parent**: Combat
- **Children**: Approaching, Attacking, Retreating.
- The parent only cares that Combat "Completed" or "Failed". It doesn't care *how* the child reached that outcome.

---

## 📡 Networking Efficiency

### The "Batch Commit" Pattern
Do not call `UpdateEntity()` after every property change. Change all properties first, then commit once.

```lua
-- ❌ BAD (Multiple network packets)
entity.Health = 50
entity:UpdateEntity()
entity.IsDead = true
entity:UpdateEntity()

-- ✅ GOOD (One network packet)
entity.Health = 0
entity.IsDead = true
entity:UpdateEntity()
```

---

## 🧹 Cleanup Zen

Memory leaks in Roblox are often caused by zombie connections.
- If you create a `RunService.Heartbeat` connection inside an FSM, **always** use `self:Manage(conn)`.
- `Manage(...)` cleanup runs when the FSM is destroyed (Finish/Fail/Cancel/Destroy), not automatically on every transition.
- If you need transition-level cleanup, use StateObjects and implement `OnLeave`.

---

## 🔒 Production Remote Safety

Treat all client→server input as untrusted.

- `Orchestrator.RegisterEntityCommandCallback(...)` handlers must validate permissions and arguments.
- Do not rely on "automatic permission validation" for entity commands; it is not provided by the framework.
- Prefer server-authoritative state changes: clients request, servers verify, then servers commit via `UpdateEntity()`.

---

## 🔐 Pattern: Server-Authority Command Validation

Register a command handler that validates the player, entity state, and arguments before executing any mutation.

```lua
-- Server: GuardCommandHandler.luau
Orchestrator.RegisterEntityCommandCallback(entityId, "SetAlert", function(player, entityId, newLevel)
    -- 1. Validate player identity / ownership
    local data = PlayerData:Get(player)
    if not data or not data.IsAdmin then
        warn(player.Name .. " attempted unauthorized SetAlert")
        return
    end

    -- 2. Validate argument types and ranges
    if type(newLevel) ~= "number" or newLevel < 0 or newLevel > 3 then
        warn("SetAlert: invalid level", newLevel)
        return
    end

    -- 3. Validate entity exists and is in a valid state
    local entity = Orchestrator.GetEntity(entityId)
    if not entity then return end
    if entity.IsDead then return end

    -- 4. Server-authoritative commit — clients never write directly
    entity.AlertLevel = newLevel
    entity:UpdateEntity()
end)
```

```lua
-- Client: fires the command; never mutates entity data locally
Orchestrator.ServerCommandEntity(entityId, "SetAlert", 2)
```

> [!CAUTION]
> Never trust `player.UserId` alone for authorization. Add proximity checks, team checks, or a data-store-backed permission table depending on the feature's risk level.

---

## 🌳 Pattern: Behavior Tree Inside an FSM

For complex AI with many conditional branches, compose a `BehaviorTree` as the logic driver inside a single FSM state. The FSM handles the lifecycle (Start, Fail, Finish); the tree handles per-tick decision-making.

```lua
local BehaviorTree = shared.FSM.BehaviorTree

function CombatAI:RegisterStates()
    -- Build the tree once at registration time
    local attackTree = BehaviorTree.Selector({
        BehaviorTree.Sequence({
            BehaviorTree.Condition(function(fsm) return fsm.Target ~= nil end),
            BehaviorTree.Condition(function(fsm) return fsm.Target:IsDescendantOf(workspace) end),
            BehaviorTree.SetState("Attack"),
        }),
        BehaviorTree.Sequence({
            BehaviorTree.Condition(function(fsm) return fsm.LastKnownPosition ~= nil end),
            BehaviorTree.SetState("Investigate"),
        }),
        BehaviorTree.SetState("Patrol"),
    })

    self:AddState("Decide", function(fsm)
        local nextState = attackTree(fsm)
        if nextState then
            fsm:ChangeState({ Name = nextState })
        end
    end)

    self:AddState("Attack", function(fsm)
        -- Attack logic
        fsm:ChangeState({ Name = "Decide" })
    end)

    self:AddState("Investigate", function(fsm)
        -- Investigate logic
        fsm:ChangeState({ Name = "Decide" })
    end)

    self:AddState("Patrol", function(fsm)
        -- Patrol logic
        fsm:ChangeState({ Name = "Decide" })
    end)
end
```

> [!NOTE]
> `BehaviorTree.Selector` short-circuits on the first non-Failure child. `Sequence` short-circuits on the first non-Success. `Running` is treated as success-ish in Selector and failure-ish in Sequence.

---

## 🏊 Pattern: Pooling for High-Churn Entities

Projectiles, hit effects, and other short-lived objects can saturate the allocator. Use `PoolEntity` to return them to the pool instead of fully destroying them.

```lua
-- On hit: pool the projectile instead of deleting it
local function OnProjectileHit(entityId)
    local entity = Orchestrator.GetEntity(entityId)
    if not entity then return end

    entity.IsActive = false
    entity.Velocity = Vector3.zero
    entity:UpdateEntity()

    -- Returns to pool; the next CreateEntity for "Projectile" reuses this instance
    Orchestrator.PoolEntity(entityId)
end

-- On fire: CreateEntity pulls from pool if available (max 64 per class)
local function FireProjectile(origin, direction)
    local entity = Orchestrator.CreateEntity({
        EntityClass = "Projectile",
        Context = { Origin = origin, Direction = direction }
    })
    entity.IsActive = true
    entity:UpdateEntity()
end
```

> [!NOTE]
> The pool is keyed by `EntityClass` name and capped at `MAX_POOL_SIZE = 64` per class. Entities are **not** reset by the framework when pooled — reset all state yourself before calling `PoolEntity`.

---

## 🪵 Pattern: Context-Scoped Logging with OperationId

Tag every log line from a single operation with a consistent `OperationId` so you can filter a full trace from start to finish.

```lua
function GuardAI:RegisterStates()
    self:AddState("Patrol", function(fsm)
        local operationId = tostring(fsm.EntityId) .. "_Patrol_" .. os.clock()

        fsm:Log({ Level = "INFO", Message = "Patrol started", Data = { OperationId = operationId } })

        -- ... patrol logic ...

        fsm:Log({ Level = "INFO", Message = "Patrol complete", Data = { OperationId = operationId } })
        fsm:ChangeState({ Name = "Idle" })
    end)
end
```

The `ServiceManager` Logs page can filter by `OperationId` to isolate a single operation's trace. This is essential for debugging intermittent failures in concurrent FSMs.

---

## 📈 Pattern: Observability via Logger + Signal Hooks

Subscribe to framework signals to build live dashboards or telemetry pipelines without modifying core code.

```lua
-- In a dedicated Telemetry module on the server
local fsm = Orchestrator.CreateStateMachine({ StateMachineClass = "GuardAI", ... })

-- Track every state change for analytics
fsm.StateChanged:Connect(function(from, to)
    Analytics:Record("FSMTransition", {
        MachineId = fsm.StateMachineId,
        From = from,
        To = to,
        Timestamp = os.time(),
    })
end)

-- Alert on any crash
fsm.Failed:Connect(function(reason)
    Alerts:Send("FSM_CRASH", { Id = fsm.StateMachineId, Reason = reason })
end)
```

You can also wrap `Logger.Log` to forward ERROR-level lines to an external sink without forking the framework:

```lua
local originalLog = Logger.Log
function Logger:Log(params)
    originalLog(self, params)
    if params.Level == "ERROR" then
        ErrorReporter:Capture(params.Message)
    end
end
```

---

## ✅ Best Practices Summary

- Batch all property writes before a single `UpdateEntity()` call to minimize replication packets.
- Register every connection, signal, and child instance with `Manage()` to guarantee cleanup on `Destroy()`.
- Pass the Entity in `Context` so the FSM can access it without a registry lookup on every tick.
- Use terminal states (`TerminalStates = {"Complete", "Fail"}`) instead of calling `Finish()`/`Fail()` manually.
- Define schemas with accurate `Type`, `Persist`, and `Replicate` flags — only mark fields `Replicate = true` if clients actually read them.
- Limit state handler execution time. Long yields inside a state block the reentrance queue and delay the next tick.
- Use `AddSubMachine` for parallel or hierarchical behaviors rather than nesting conditionals inside one state.
- Apply `AcquireLock` / `ReleaseLock` for concurrent operations that must not interleave, and always provide a timeout-based fallback.

---

## ❌ Anti-Patterns

### Circular Sub-Machines
Do not create Machine A with a sub-machine B that spawns Machine A again. This produces unbounded recursion and will exhaust the reentrance queue or overflow the stack.

### Infinite Transition Loops
Do not end every state handler with `ChangeState` to the next state if the cycle completes in under one frame — e.g., `A → B → A` every `Heartbeat`. This saturates the transition queue, spins the CPU, and produces thousands of `StateChanged` signals per second. Use `WaitSpan` or task yield guards.

### Client-Side Commits
Do not call `UpdateEntity()` on the client. The entity proxy exists on the client as a **read-only mirror**. Client writes are not replicated and silently diverge server state.

### Long-Held Locks Without Timeouts
Do not call `AcquireLock(callerId)` without a guaranteed `ReleaseLock`. If the lock holder crashes mid-operation, the entity is permanently locked. Always use `pcall` and release in the error path:

```lua
if not entity:AcquireLock("SaveOp") then return end
local ok, err = pcall(function()
    -- ... work ...
end)
entity:ReleaseLock("SaveOp")
if not ok then warn(err) end
```

### Over-Nesting Sub-Machines (> 4 Levels)
Sub-machine depth beyond 4 levels is difficult to trace and produces long `StateChanged` signal chains. Flatten deeply nested behaviors using a BehaviorTree inside a single FSM state instead.

### Connections Not Registered with `Manage`
Do not create `RunService` or `Signal` connections inside FSM state handlers without calling `self:Manage(conn)`. These connections survive `Finish()`/`Fail()` and accumulate as zombie listeners.

### Mega-States (> 50 Lines)
A state handler that exceeds 50 lines is doing too much. Extract sub-behaviors into sub-machines, helper functions, or a BehaviorTree. Mega-states are impossible to trace in the `ServiceManager` FSM visualizer.

### Per-Property `UpdateEntity` Calls
Do not call `entity:UpdateEntity()` after each individual property mutation. Each call broadcasts one network packet. Accumulate all changes, then call `UpdateEntity()` once.

### `ApplyChanges` with Side Effects
`ApplyChanges(changes)` is called on the **client** every time a replication packet arrives. Do not perform DataStore writes, server requests, or state machine transitions inside it. It exists only for visual/UI updates (e.g., updating a HealthBar GUI).

### Polling Instead of Signals/Events
Do not use `while true do task.wait(0.1) end` loops to check entity property changes. Subscribe to `Signal` instances or use `EventBus` channels instead. Polling wastes CPU and adds unnecessary latency.

---

## 🚨 Common Mistakes

1. **Forgetting `Scheduler:Start()`** — Tasks scheduled via `Scheduler:Schedule()` never execute unless you call `shared.FSM.Scheduler:Start()`. The scheduler is not auto-started.

2. **Calling `RegisterComponents()` twice** — The second call is a no-op due to the `Initialized` guard, but it logs a warning. Structure your bootstrap so it runs exactly once per side (server/client).

3. **Mismatched `TerminalStates`** — If `TerminalStates` doesn't include your "Complete" state name, the FSM will never auto-finish. The state handler runs but no teardown occurs.

4. **Mutating `Context` after creation** — `Context` is shared by reference. Modifying it in one FSM affects all FSMs sharing the same context table. Pass a deep copy if contexts should be independent.

5. **Missing `Replicate = true` on schema fields** — Properties not marked `Replicate` are never sent over `EntityUpdateEvent`. Clients always see the default value regardless of server-side changes.

---

## 🔗 See Also

- [Architecture](Architecture) — subsystem internals, entity and FSM lifecycle diagrams
- [Production Readiness](Production-Readiness) — security threat model, capacity planning
- [Performance Tuning](Performance-Tuning) — frame budget tuning, pool sizing, and profiling
- [Pooling Strategy](Pooling-Strategy) — entity pooling patterns and `PoolEntity` lifecycle
- [Examples & Cookbook](Examples) — complete working patterns (doors, NPCs, persistence)
- [API: BaseEntity](API-BaseEntity) — schema, locking, `Manage`, `ApplyChanges`
- [API: BaseStateMachine](API-BaseStateMachine) — state registration, sub-machines, terminal states
- [API: Orchestrator](API-Orchestrator) — `CreateEntity`, `CreateStateMachine`, `RegisterEntityCommandCallback`
- [Glossary](Glossary) — definitions for Context, Terminal State, Reentrance, EventBus
