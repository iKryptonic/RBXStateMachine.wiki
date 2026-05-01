# Frequently Asked Questions

Common questions and troubleshooting patterns for RBXStateMachine.

---

## 🚀 Setup & Initialization

### Q: What is the minimum code to get the framework running?

**Server:**
```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
```

**Client:**
```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
```

That's it. The Orchestrator auto-discovers modules from `ReplicatedStorage/Entity/` and `ReplicatedStorage/StateMachine/`.

---

### Q: Do I need to start the Scheduler?

Only if you use it. The Scheduler is **not** auto-started. State machines run on their own centralized `RunService.Heartbeat` loop and do not depend on the Scheduler.

```lua
-- Only if you call Scheduler:Schedule(...)
shared.FSM.Scheduler:Start()
```

See: [Scheduler API](API-Scheduler), [Production Readiness](Production-Readiness)

---

### Q: Where do I put my Entity and StateMachine modules?

```
ReplicatedStorage/
├── Entity/
│   ├── DoorEntity.luau
│   └── NPCEntity.luau
└── StateMachine/
    ├── DoorAI.luau
    └── NPCAI.luau
```

The built-in Factory auto-discovers all ModuleScripts in these folders. No manual registration is needed.

See: [Getting Started](Getting-Started), [Registration Guide](Registration-Guide)

---

### Q: Can I use custom folders instead of ReplicatedStorage/Entity and /StateMachine?

Not without forking the Factory. The current framework hard-codes those discovery paths.

---

## 🧠 State Machines

### Q: How do I pass data to a state machine?

Use the `Context` parameter when creating the state machine. Context values are accessible directly on the FSM via [Context Shadowing](API-BaseStateMachine):

```lua
local fsm = Orchestrator.CreateStateMachine({
    StateMachineClass = "GuardAI",
    Context = { Entity = myEntity, PatrolRadius = 50 }
})

-- Inside GuardAI states:
function GuardAI:RegisterStates()
    self:AddState("Patrol", function(fsm)
        print(fsm.PatrolRadius)  -- 50 (resolved via Context)
        print(fsm.Entity.Name)   -- Entity reference
    end)
end
```

See: [Best Practices - Context Pattern](Best-Practices)

---

### Q: What's the difference between a function state and a StateObject?

**Function state** (simple, one-shot):
```lua
self:AddState("Initialize", function(fsm)
    fsm.Entity.IsReady = true
    fsm.Entity:UpdateEntity()
    fsm.State = "Idle"
end)
```

**StateObject** (rich lifecycle):
```lua
self:AddState("Patrol", {
    OnEnter = function(fsm)
        -- Runs once on state entry
    end,
    OnHeartbeat = function(fsm, dt)
        -- Runs every frame while in this state
    end,
    OnLeave = function(fsm)
        -- Cleanup when leaving this state
    end,
    Transitions = {
        { TargetState = "Chase", Condition = function(fsm) return fsm.Entity.TargetVisible end }
    }
})
```

Use function states for simple transitions. Use StateObjects for ongoing behavior with per-frame logic and cleanup.

See: [BaseStateMachine API](API-BaseStateMachine), [Types - StateObject](API-Types#stateobject)

---

### Q: My FSM seems "stuck" — OnHeartbeat isn't firing. What's wrong?

Common causes:
1. **Never called `:Start()`** — the FSM won't tick until started.
2. **State function didn't transition** — if using a function state (not StateObject), the function runs once and the FSM waits until you call `ChangeState` or set `fsm.State`.
3. **FSM already finished/failed/cancelled** — check `fsm.IsActive`.

See: [Debugging - Stuck FSM](Debugging)

---

### Q: How does WaitSpan work exactly?

Setting `fsm.WaitSpan = N` before `fsm.State = "X"` delays the transition by `N` seconds. The WaitSpan value is consumed immediately (reset to 0) once the delay is scheduled. If you call `ChangeState` again before the delay fires, the previous delayed transition is cancelled (via transition token invalidation).

```lua
fsm.WaitSpan = 2       -- Wait 2 seconds...
fsm.State = "Attack"   -- ...before transitioning to Attack
-- WaitSpan is now 0
```

See: [BaseStateMachine API - WaitSpan](API-BaseStateMachine)

---

## 🛡️ Entities

### Q: Why does UpdateEntity() return false?

`UpdateEntity()` is a fast-fail API. It returns `false` (and logs an error) when:
- The entity has been destroyed (`IsValid == false`)
- The entity is locked by a different caller (lock mismatch)
- There are no pending/staged changes
- The entity is immutable (no `ApplyChanges` override)

See: [BaseEntity API - UpdateEntity](API-BaseEntity)

---

### Q: What does "immutable entity" mean?

By default, entities are treated as immutable unless you override the `ApplyChanges` method. If you try to call `UpdateEntity()` on an entity without `ApplyChanges`, it logs an error and returns `false`. This prevents headless (schema-only) entities from accidentally performing authoritative commits.

```lua
-- Must override ApplyChanges to make entity mutable:
function MyEntity:ApplyChanges(changes)
    -- React to committed changes here
end
```

See: [BaseEntity API - ApplyChanges](API-BaseEntity)

---

### Q: How do I clean up connections and resources?

Use `self:Manage(object)` to register disposables for automatic cleanup:

```lua
local conn = workspace.Part.Touched:Connect(function() end)
self:Manage(conn)  -- Auto-disconnected on entity/FSM Destroy()
```

`Manage()` supports: `Instance`, `RBXScriptConnection`, tables with `:Destroy()`, and bare functions.

Cleanup runs on `Destroy()`, **not** on state transitions. For per-state cleanup, use StateObject's `OnLeave`.

See: [Best Practices - Cleanup](Best-Practices), [BaseEntity - Manage](API-BaseEntity)

---

### Q: How does replication work?

1. Mark schema fields with `Replicate = true` in your entity definition.
2. Call `UpdateEntity()` on the server to commit changes.
3. The Orchestrator automatically sends only the changed (delta) fields to all connected clients.
4. On the client, `ApplyChanges(changes)` is called with the replicated delta.

Clients are a **read-only mirror**. They cannot call `UpdateEntity()`.

See: [Architecture](Architecture), [API-Orchestrator - Replication](API-Orchestrator)

---

## 💾 Persistence

### Q: How do I save entity data?

Set `Persistent = true` when creating the entity:

```lua
local entity = Orchestrator.CreateEntity({
    EntityClass = "PlayerData",
    EntityId = tostring(player.UserId),
    Context = { Instance = playerModel },
    Persistent = true,
    PersistenceKey = "Player_" .. player.UserId
})
```

Only schema fields marked `Persist = true` are saved. Auto-save triggers on each successful `UpdateEntity()` commit and on `DeleteEntity()`.

See: [EntityPersistence API](API-EntityPersistence), [Versioning](Versioning)

---

### Q: How do I handle schema changes without losing data?

Use the **Default Value Strategy** for new fields (missing data uses the schema default) or override `Deserialize` for reshaping existing data:

```lua
function MyEntity:Deserialize(data)
    if data.Level and not data.Experience then
        data.Experience = data.Level * 1000
        data.Level = nil
    end
    self.Super:Deserialize(data)
end
```

See: [Versioning & Migrations](Versioning)

---

## 📡 Networking

### Q: Are entity commands secure?

**No — not by default.** `RegisterEntityCommandCallback` handlers are **not** permission-checked by the framework. You must validate the `Player`, arguments, and entity state in every handler:

```lua
Orchestrator.RegisterEntityCommandCallback(entityId, "Open", function(player, ...)
    -- YOU must validate:
    if not isNearDoor(player, entityId) then return end
    if not canPlayerOpen(player) then return end
    -- Safe to proceed
    local entity = Orchestrator.GetEntity(entityId)
    entity.IsOpen = true
    entity:UpdateEntity()
end)
```

See: [Production Readiness](Production-Readiness)

---

### Q: What's the difference between ServerCommandEntity and ServerRequest?

| | `ServerCommandEntity` | `ServerRequest` |
|---|---|---|
| **Direction** | Client → Server | Client → Server → Client |
| **Yielding** | No (fire-and-forget) | Yes (waits for response) |
| **Return value** | None | Server handler's return value |
| **Use case** | Actions (open door, attack) | Queries (get inventory, check price) |

> [!NOTE]
> There is also `ServerRequestAsync` which is fire-and-forget (non-yielding) variant of `ServerRequest`.

See: [Orchestrator API - Networking](API-Orchestrator)

---

## ⚡ Performance

### Q: How many entities/state machines can I run?

The framework is designed for hundreds of concurrent entities. Key performance strategies:
- **Scheduler frame budgeting** for background tasks
- **Centralized Heartbeat loop** for all FSMs (not per-instance connections)
- **Delta replication** (only changed fields are sent)
- **Entity pooling** (`PoolEntity` / `CreateEntity` with pooling) for recycling

See: [Scheduler API](API-Scheduler), [Architecture - Performance](Architecture)

---

### Q: When should I use the Scheduler vs. direct RunService connections?

| Use Scheduler for... | Use direct RunService for... |
|---|---|
| Non-critical background work | Frame-critical visual updates |
| Batch processing large datasets | Player input handling |
| Periodic tasks (auto-save, analytics) | Camera/animation updates |
| Tasks that can tolerate being deferred | Anything requiring every-frame consistency |

State machines already have their own Heartbeat loop — you don't need to schedule FSM ticks.

See: [Scheduler API](API-Scheduler), [Best Practices](Best-Practices)

---

## 🐛 Common Errors

### "attempt to index nil (shared.Entity)"
**Cause:** You're requiring an implementation module before `RegisterComponents()` has run.
**Fix:** Always call `Orchestrator:RegisterComponents()` first.

### "Entity is immutable — override ApplyChanges"
**Cause:** Calling `UpdateEntity()` on an entity class without an `ApplyChanges` method.
**Fix:** Add an `ApplyChanges(changes)` override to your entity implementation.

### "Lock mismatch"
**Cause:** Calling `UpdateEntity(callerId)` with a different ID than the one used in `AcquireLock`.
**Fix:** Ensure the same `callerId` string is used for both `AcquireLock` and `UpdateEntity`.

### "Throttled" from DataStore
**Cause:** Writing to the same key within 7 seconds.
**Fix:** Reduce save frequency or batch updates.

---

> [!TIP]
> Can't find your answer? Check the [Debugging](Debugging) page for advanced diagnostic strategies, or the [Glossary](Glossary) for term definitions.

---

## 🔗 See Also

- [Debugging](Debugging) — advanced diagnostic strategies, Logger usage, and ServiceManager panel
- [Glossary](Glossary) — definitions for every framework term
- [Best Practices](Best-Practices) — patterns that prevent the issues covered here
- [Production Readiness](Production-Readiness) — pre-launch checklist and security hardening
- [Migration Guide](Migration-Guide) — breaking changes and upgrade steps between versions
- [API: Logger](API-Logger) — structured log output and history retrieval
