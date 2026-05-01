# Pooling Strategy
Reuse entity instances instead of destroying and recreating them, reducing GC pressure and schema validation cost.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/init.luau` (`PoolEntity`), `FSM/Orchestrator/Core/Factory/init.luau` (pool check in `CreateEntity`), and `FSM/Orchestrator/Core/Factory/Registry.luau` (`PoolEntity`, `GetPooledEntity`, `MAX_POOL_SIZE = 64`).

---

## 🎯 Overview

Creating a new entity every time you need one is expensive: the factory allocates a table, runs schema validation, wires up signals, and may broadcast a replication event to all clients. For short-lived, high-frequency objects like projectiles, hit effects, or respawning NPCs, this cost accumulates fast.

Pooling retains destroyed entity instances in a per-class free list instead of garbage collecting them. When the same class is requested again, the factory returns a recycled instance instead of constructing a fresh one — rewriting only the context and signals, not the full schema.

The pool is stored in `Registry.EntityPools`, keyed by class name. Each class has a cap of **64 entries** (`MAX_POOL_SIZE` in `Registry.luau`). Entities returned when the pool is full are not added to the pool — they are simply discarded (and will be garbage collected normally).

> [!NOTE]
> Schema **defaults are not automatically reset** when an entity is recycled. The factory clears the internal `_privateProperties` (`Data`, `Pending`, `_cache`, `Context`, `Version`) but any application-level state your `OnCleanup` method or entity code wrote is your responsibility to reset before the entity is reused.

---

## 📚 Concepts / Patterns

### Pattern 1: Entity pooling lifecycle

```
alive (registered) → PoolEntity(id) → idle in pool → CreateEntity (same class) → reset + re-registered
```

**Step by step:**

1. **Pool** — Call `Orchestrator.PoolEntity(entityId)`. The entity is unregistered from `Registry.Entities`, marked `IsValid = false`, and appended to `Registry.EntityPools[className]`. A `"OnEntityPooled"` broadcast is sent to clients.

2. **Wait** — The entity sits in the pool array. No signals fire. No memory is allocated. The instance count stays the same.

3. **Reuse** — Call `Orchestrator.CreateEntity` (or `Factory.CreateEntity`) with the same `EntityClass`. The factory calls `Registry.GetPooledEntity(className)` before constructing a new instance. If a pooled entity is found, it is retrieved via `table.remove` (LIFO).

4. **Reset** — The factory clears `Data`, `Pending`, `_cache`, `Context`, `Version` and `EntityLocked`. Old signals (`StateUpdated`, `Destroyed`) are destroyed and recreated. The new `Context` and `EntityId` are applied. The entity is re-registered.

```lua
-- Pool an entity when done with it
Orchestrator.PoolEntity("Bullet_001")

-- Next CreateEntity call for the same class retrieves the pooled instance
local bullet = Orchestrator.CreateEntity({
    EntityClass = BulletEntity,
    EntityId    = "Bullet_002",
    Context     = { Direction = Vector3.new(0, 0, 1), Speed = 100 },
})
-- bullet is the previously pooled instance, reset and re-registered as "Bullet_002"
```

### Pattern 2: `MAX_POOL_SIZE` overflow

Each class pool holds at most **64 entities** (defined as `MAX_POOL_SIZE` in `Registry.luau`). If `PoolEntity` is called when the pool is already full, the call is a no-op — the entity is not added and is released to the garbage collector.

```lua
-- If you pool 65 BulletEntity instances, the 65th is silently dropped.
-- This is intentional: large pools waste memory without proportional benefit.
for i = 1, 65 do
    Orchestrator.PoolEntity("Bullet_" .. i)
end
-- Only 64 survive in the pool. Entity 65 is GC'd.
```

To avoid this, size your active entity population to stay within 64 per class, or restructure into multiple entity classes if you genuinely need more.

### Pattern 3: `Reset` pattern using `ApplyChanges`

Because schema data is **not** auto-reset, define a `Reset()` method on your entity class and call it before reuse — either in `OnCleanup` (called by `Destroy`) or immediately after `CreateEntity` returns.

```lua
local BulletEntity = {
    Name = "BulletEntity",
    Schema = {
        Direction  = { Type = "Vector3",  Default = Vector3.new(0,0,1), Replicate = true },
        Speed      = { Type = "number",   Default = 50,                  Replicate = true },
        HitTarget  = { Type = "Instance", Default = nil,                 Replicate = false },
        Lifetime   = { Type = "number",   Default = 3,                   Replicate = false },
    },
}

function BulletEntity:Reset()
    self:ApplyChanges({
        Direction = Vector3.new(0, 0, 1),
        Speed     = 50,
        HitTarget = nil,
        Lifetime  = 3,
    })
end

function BulletEntity:OnCleanup()
    -- Disconnect physics connections, detach from Workspace
    if self.Context.RootPart then
        self.Context.RootPart.Parent = nil
    end
end
```

Then at the call site:

```lua
local bullet = Orchestrator.CreateEntity({ EntityClass = BulletEntity, Context = { ... } })
bullet:Reset()   -- ensure schema fields are at defaults before logic runs
bullet:ApplyChanges({ Direction = fireDir, Speed = 200 })
```

### Pattern 4: Pool warmup

Pre-create and immediately pool N entities at server start so the first wave of requests hits the pool instead of the constructor.

```lua
-- In a server Script, before gameplay begins:
local WARM_COUNT = 30

for i = 1, WARM_COUNT do
    local e = Orchestrator.CreateEntity({
        EntityClass = BulletEntity,
        EntityId    = "BulletWarm_" .. i,
    })
    if e then
        Orchestrator.PoolEntity("BulletWarm_" .. i)
    end
end
-- Pool now contains 30 BulletEntity instances ready for instant reuse.
```

---

## 🚀 Examples

### Example 1: Bullet / projectile pool

```lua
-- Fire a bullet
local function FireBullet(origin: Vector3, direction: Vector3)
    local id = "Bullet_" .. HttpService:GenerateGUID(false)
    local bullet = Orchestrator.CreateEntity({
        EntityClass = BulletEntity,
        EntityId    = id,
        Context     = { Origin = origin },
    })
    if not bullet then return end
    bullet:Reset()
    bullet:ApplyChanges({ Direction = direction, Speed = 250 })
    -- ... attach part, start physics
end

-- When bullet hits or expires:
local function DestroyBullet(entityId: string)
    Orchestrator.PoolEntity(entityId)
    -- Entity is now idle in the pool, ready for the next shot.
end
```

### Example 2: NPC respawn pool

```lua
-- NPC dies → pool the entity; keep the Model in Workspace separately
local function OnNpcDied(npcEntityId: string)
    local npc = Orchestrator.GetEntity(npcEntityId)
    if npc then
        -- Detach Roblox Model from Workspace before pooling
        if npc.Context.Model then
            npc.Context.Model.Parent = nil
        end
        Orchestrator.PoolEntity(npcEntityId)
    end
end

-- NPC respawn after delay
local function RespawnNpc(spawnPoint: Vector3)
    local id = "NPC_" .. tostring(os.time())
    local npc = Orchestrator.CreateEntity({
        EntityClass = NpcEntity,
        EntityId    = id,
        Context     = { SpawnPoint = spawnPoint },
    })
    if npc then
        npc:Reset()
        -- Re-attach model to Workspace
        npc.Context.Model.Parent = game.Workspace
    end
end
```

### Example 3: Hit-effect particle pool

```lua
-- Particle effects are identical — only position differs.
local function SpawnHitEffect(position: Vector3)
    local id = "HitFX_" .. HttpService:GenerateGUID(false)
    local fx = Orchestrator.CreateEntity({
        EntityClass = HitEffectEntity,
        EntityId    = id,
        Context     = { Position = position },
    })
    if not fx then return end
    fx:Reset()
    fx:ApplyChanges({ Position = position })
    -- Play particle, then pool after duration
    task.delay(0.5, function()
        Orchestrator.PoolEntity(id)
    end)
end
```

---

## ✅ Best Practices

- **Define a `Reset()` method on every pool-able entity class.** Call it immediately after `CreateEntity` returns to guarantee clean state before your logic runs.
- **Clean up `Instance` children in `OnCleanup`.** If your entity's `Context.RootPart` is parented to `Workspace`, un-parent it before pooling. Pooled entities with live `Instance` children leak Roblox memory.
- **Pre-warm the pool on server start.** Pre-creating 10–30 instances of high-frequency classes eliminates first-frame spikes.
- **Use `StoreReference = false` (default).** Do not hold long-lived strong references to pooled entities; the reference is invalidated the moment you call `PoolEntity`.
- **Keep pool-able entity schemas small.** The factory resets `Data` and `Context` on reuse, but large schemas slow down `ApplyChanges`. Keep replication fields to what is strictly necessary.

---

## ❌ Anti-Patterns

- **Pooling unique entities (e.g., player characters).** Player entities have per-player state that is never safely reset. Pooling them risks leaking player-specific data into the next user. Do not pool entities that own player-sensitive information.
- **Pooling with un-cleared `Instance` children.** If a pooled entity's `Context.Model` remains parented to `Workspace`, it stays visible (invisible, but physically present) while idle. Always un-parent Roblox Instances in `OnCleanup`.
- **Leaving stale signal connections on pooled entities.** Any `RunService.Heartbeat` or `player.CharacterAdded` connection created inside the entity and not disconnected in `OnCleanup` will continue firing while the entity is idle in the pool. Use `fsm:Manage(connection)` or explicitly disconnect in `OnCleanup`.
- **Assuming pooled entity ID is the same after reuse.** The factory assigns a new `EntityId` when it re-registers a pooled entity. Never cache the old ID and use it after calling `PoolEntity`.
- **Ignoring pool overflow.** Pooling more than 64 instances of a class silently drops the excess. Profile your entity churn rate; if you need more than 64 simultaneous instances, consider splitting into sub-classes.

---

## 🚨 Common Mistakes

1. **Calling `PoolEntity` before `Destroy` signals fire** — `PoolEntity` marks the entity invalid but does not call `OnCleanup`. If you want `OnCleanup` to run, call `entity:Destroy()` first, then pool — or ensure `OnCleanup` runs explicitly before `PoolEntity`.

2. **Reading pooled entity data before calling `Reset()`** — The factory clears internal state tables but does not reset schema `Data`. After `CreateEntity` returns a recycled instance, its `Data` fields may contain values from the previous use. Always call `Reset()` first.

3. **Storing pooled entity in a local variable and calling methods after pooling** — Once `PoolEntity` is called, the entity's `IsValid` flag is `false`. Method calls on an invalid entity produce undefined behavior. Release all references at the call site before or immediately after `PoolEntity`.

---

## 🔗 See Also

- [API: Orchestrator](API-Orchestrator)
- [API: BaseEntity](API-BaseEntity)
- [Performance Tuning](Performance-Tuning)
- [Best Practices](Best-Practices)
- [Glossary](Glossary)
