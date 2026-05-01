# Examples & Cookbook

Real-world patterns and complete examples for building systems with RBXStateMachine.

---

## 🚪 Interactive Door

A complete door system with open/close states, proximity detection, and replication.

### Entity Definition
```lua
-- ReplicatedStorage/Entity/DoorEntity.luau
return {
    DoorEntity = {
        Name = "DoorEntity",
        Schema = {
            IsOpen = { Type = "boolean", Replicate = true, Persist = false },
            IsLocked = { Type = "boolean", Replicate = true, Persist = true },
        }
    }
}
```

### Entity Implementation
```lua
-- ReplicatedStorage/Entity/DoorEntityImpl.luau
local TweenService = game:GetService("TweenService")

local DoorEntity = assert(shared.Entity and shared.Entity.DoorEntity,
    "Orchestrator:RegisterComponents() must run first!")

function DoorEntity:ApplyChanges(changes)
    if changes.IsOpen ~= nil then
        local goal = changes.IsOpen and self._openCFrame or self._closedCFrame
        TweenService:Create(self.Instance.PrimaryPart, TweenInfo.new(0.5), { CFrame = goal }):Play()
    end
end

function DoorEntity:GetContext(params)
    return {
        _openCFrame = self.Instance.PrimaryPart.CFrame * CFrame.new(0, 0, -5),
        _closedCFrame = self.Instance.PrimaryPart.CFrame,
    }
end

function DoorEntity:OnCleanup()
    -- Framework handles internal cleanup automatically
end

return DoorEntity
```

### State Machine
```lua
-- ReplicatedStorage/StateMachine/DoorAI.luau
local DoorAI = assert(shared.StateMachine and shared.StateMachine.DoorAI,
    "Orchestrator:RegisterComponents() must run first!")

function DoorAI:RegisterStates()
    self:AddState("Closed", {
        OnEnter = function(fsm)
            fsm.Entity.IsOpen = false
            fsm.Entity:UpdateEntity()
        end,
    }, { "Opening" })  -- Can only go to Opening

    self:AddState("Opening", function(fsm)
        fsm.Entity.IsOpen = true
        fsm.Entity:UpdateEntity()
        fsm.WaitSpan = 0.5
        fsm.State = "Open"
    end, { "Open" })

    self:AddState("Open", {
        OnEnter = function(fsm)
            fsm._openTimer = 5  -- Stay open for 5 seconds
        end,
        OnHeartbeat = function(fsm, dt)
            fsm._openTimer = fsm._openTimer - dt
        end,
        Transitions = {
            { TargetState = "Closing", Condition = function(fsm) return fsm._openTimer <= 0 end }
        }
    }, { "Closing" })

    self:AddState("Closing", function(fsm)
        fsm.Entity.IsOpen = false
        fsm.Entity:UpdateEntity()
        fsm.WaitSpan = 0.5
        fsm.State = "Closed"
    end, { "Closed" })
end

return DoorAI
```

### Server-Side Command
```lua
-- ServerScriptService/DoorServer.server.luau
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

-- Spawn doors
for _, doorModel in workspace.Doors:GetChildren() do
    local entity = FSM.Orchestrator.CreateEntity({
        EntityClass = "DoorEntity",
        EntityId = "Door_" .. doorModel.Name,
        Context = { Instance = doorModel },
    })

    local ai = FSM.Orchestrator.CreateStateMachine({
        StateMachineClass = "DoorAI",
        Context = { Entity = entity },
    })
    ai:Start({ State = "Closed" })

    -- Client can request to open the door
    FSM.Orchestrator.RegisterEntityCommandCallback(entity.Id, "Open", function(player)
        local e = FSM.Orchestrator.GetEntity(entity.Id)
        if not e or e.IsLocked then return end

        -- Proximity check
        local dist = (player.Character.PrimaryPart.Position - e.Instance.PrimaryPart.Position).Magnitude
        if dist > 15 then return end

        local sm = FSM.Orchestrator.GetStateMachine(ai.Id)
        if sm and sm.State == "Closed" then
            sm:ChangeState({ Name = "Opening" })
        end
    end)
end
```

---

## 🤖 NPC with Patrol & Chase AI

A patrol/chase NPC using sub-machines for combat behavior.

### Entity Definition
```lua
-- ReplicatedStorage/Entity/NPCEntity.luau
return {
    NPCEntity = {
        Name = "NPCEntity",
        Schema = {
            Health = { Type = "number", Replicate = true, Persist = true },
            State = { Type = "string", Replicate = true },
            TargetId = { Type = "string", Replicate = false },
        }
    }
}
```

### State Machine (with Sub-Machine)
```lua
-- ReplicatedStorage/StateMachine/PatrolAI.luau
local PatrolAI = assert(shared.StateMachine and shared.StateMachine.PatrolAI,
    "Orchestrator:RegisterComponents() must run first!")

function PatrolAI:RegisterStates()
    -- PATROL: Walk between waypoints
    self:AddState("Patrol", {
        OnEnter = function(fsm)
            fsm._waypointIndex = 1
            fsm.Entity.State = "Patrolling"
            fsm.Entity:UpdateEntity()
        end,
        OnHeartbeat = function(fsm, dt)
            local target = fsm.Waypoints[fsm._waypointIndex]
            local pos = fsm.Entity.Instance.PrimaryPart.Position
            local dist = (target.Position - pos).Magnitude

            if dist < 3 then
                fsm._waypointIndex = (fsm._waypointIndex % #fsm.Waypoints) + 1
            end
            -- Move toward waypoint (simplified)
            fsm.Entity.Instance.Humanoid:MoveTo(target.Position)
        end,
        Transitions = {
            { TargetState = "Chase", Condition = function(fsm)
                return fsm._detectedTarget ~= nil
            end}
        }
    }, { "Chase", "Dead" })

    -- CHASE: Pursue a target
    self:AddState("Chase", {
        OnEnter = function(fsm)
            fsm.Entity.State = "Chasing"
            fsm.Entity:UpdateEntity()
        end,
        OnHeartbeat = function(fsm, dt)
            local target = fsm._detectedTarget
            if not target or not target.Parent then
                fsm._detectedTarget = nil
                return
            end
            fsm.Entity.Instance.Humanoid:MoveTo(target.Position)
        end,
        Transitions = {
            { TargetState = "Patrol", Condition = function(fsm)
                return fsm._detectedTarget == nil
            end},
            { TargetState = "Attack", Condition = function(fsm)
                if not fsm._detectedTarget then return false end
                local dist = (fsm._detectedTarget.Position - fsm.Entity.Instance.PrimaryPart.Position).Magnitude
                return dist < 5
            end}
        }
    }, { "Patrol", "Attack", "Dead" })

    -- ATTACK: Deal damage (as a sub-machine, shown inline for brevity)
    self:AddState("Attack", {
        OnEnter = function(fsm)
            fsm.Entity.State = "Attacking"
            fsm.Entity:UpdateEntity()
            fsm._attackCooldown = 0
        end,
        OnHeartbeat = function(fsm, dt)
            fsm._attackCooldown = fsm._attackCooldown - dt
            if fsm._attackCooldown <= 0 then
                -- Deal damage to target (simplified)
                fsm._attackCooldown = 1.5
            end
        end,
        Transitions = {
            { TargetState = "Chase", Condition = function(fsm)
                if not fsm._detectedTarget then return true end
                local dist = (fsm._detectedTarget.Position - fsm.Entity.Instance.PrimaryPart.Position).Magnitude
                return dist > 8
            end}
        }
    }, { "Chase", "Dead" })

    -- DEAD: Terminal state
    self:AddState("Dead", function(fsm)
        fsm.Entity.State = "Dead"
        fsm.Entity.Health = 0
        fsm.Entity:UpdateEntity()
        fsm:Finish()
    end)
end

return PatrolAI
```

---

## 🎯 Behavior Tree: Priority AI

Using BehaviorTree nodes for priority-based decision making.

```lua
local BT = require(game:GetService("ReplicatedStorage").RBXStateMachine).BehaviorTree

local guardBT = BT.Selector({
    -- Priority 1: Flee if critically low health
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Entity.Health < 15 end),
        BT.SetState("Flee"),
    }),

    -- Priority 2: Attack if target is close
    BT.Sequence({
        BT.Condition(function(fsm) return fsm._detectedTarget ~= nil end),
        BT.Condition(function(fsm)
            local dist = (fsm._detectedTarget.Position - fsm.Entity.Instance.PrimaryPart.Position).Magnitude
            return dist < 20
        end),
        BT.SetState("Attack"),
    }),

    -- Priority 3: Patrol as default
    BT.SetState("Patrol"),
})

-- Use in a state's OnHeartbeat:
self:AddState("DecisionLoop", {
    OnHeartbeat = function(fsm, dt)
        guardBT(fsm)
    end,
})
```

---

## 💾 Persistent Player Data

A player data entity that auto-saves stats.

```lua
-- Server bootstrap
local function onPlayerAdded(player)
    local entity = Orchestrator.CreateEntity({
        EntityClass = "PlayerStats",
        EntityId = "Player_" .. player.UserId,
        Context = { Instance = player },
        Persistent = true,
        PersistenceKey = "PlayerStats_" .. player.UserId,
    })

    -- Loaded automatically if previously saved
    -- Modify and commit:
    entity.Coins = entity.Coins + 100  -- Welcome bonus
    entity:UpdateEntity()
end

local function onPlayerRemoving(player)
    local entityId = "Player_" .. player.UserId
    Orchestrator.DeleteEntity(entityId)  -- Auto-saves persistent entities on delete
end

game.Players.PlayerAdded:Connect(onPlayerAdded)
game.Players.PlayerRemoving:Connect(onPlayerRemoving)
```

---

## 🏊 Entity Pooling

Recycling projectiles for high-performance spawning.

```lua
-- Pre-warm the pool
for i = 1, 50 do
    local part = Instance.new("Part")
    part.Size = Vector3.new(1, 1, 1)
    part.Anchored = true
    part.Parent = workspace.ProjectilePool

    local entity = Orchestrator.CreateEntity({
        EntityClass = "Projectile",
        EntityId = "Projectile_" .. i,
        Context = { Instance = part },
    })
    Orchestrator.PoolEntity(entity.Id)
end

-- When firing a projectile:
local function fireProjectile(origin, direction)
    local entity = Orchestrator.CreateEntity({
        EntityClass = "Projectile",
        Context = { Instance = nil }, -- Will reuse pooled instance if available
    })

    if entity then
        entity.Instance.CFrame = CFrame.new(origin, origin + direction)
        entity.Instance.Parent = workspace
        entity.IsActive = true
        entity:UpdateEntity()
    end
end
```

---

## 📡 Event Bus: Decoupled Systems

Using the global event bus to communicate between unrelated systems.

```lua
-- System A: Combat (fires event when damage is dealt)
local damageBus = Orchestrator.RegisterEventBus("DamageDealt")

function CombatSystem:DealDamage(entity, amount)
    entity.Health = math.max(0, entity.Health - amount)
    entity:UpdateEntity()
    Orchestrator.FireEventBus("DamageDealt", entity.Id, amount)
end

-- System B: UI (listens for damage to show floating numbers)
local bus = Orchestrator.AwaitEventBus("DamageDealt", 10)
if bus then
    bus:Connect(function(entityId, amount)
        showFloatingDamage(entityId, amount)
    end)
end

-- System C: Analytics (listens for damage to track stats)
local bus = Orchestrator.AwaitEventBus("DamageDealt", 10)
if bus then
    bus:Connect(function(entityId, amount)
        AnalyticsService:RecordEvent("damage", { entityId = entityId, amount = amount })
    end)
end
```

---

## 🔒 Secure Client Command Pattern

The recommended pattern for handling client-to-server commands safely.

```lua
-- Server: Register a validated command
Orchestrator.RegisterEntityCommandCallback(entityId, "Purchase", function(player, itemId)
    -- 1. Validate player
    local playerEntity = Orchestrator.GetEntity("Player_" .. player.UserId)
    if not playerEntity then return end

    -- 2. Validate arguments
    if type(itemId) ~= "string" then return end
    local itemDef = ItemDatabase[itemId]
    if not itemDef then return end

    -- 3. Validate entity state
    if playerEntity.Coins < itemDef.Price then return end

    -- 4. Server-authoritative mutation
    playerEntity.Coins = playerEntity.Coins - itemDef.Price
    playerEntity:UpdateEntity()
end)

-- Client: Send command
Orchestrator.ServerCommandEntity(entityId, "Purchase", "sword_01")
```

---

> [!TIP]
> These examples are starting points. Combine patterns to build complex systems — e.g., an NPC with patrol AI, persistent health, and entity pooling.
>
> See also: [Best Practices](Best-Practices), [Registration Guide](Registration-Guide), [Architecture](Architecture)

---

## 🔗 See Also

- [Registration Guide](Registration-Guide) — entity and FSM definition patterns used in all examples
- [Best Practices](Best-Practices) — patterns and anti-patterns to keep your code clean
- [Architecture](Architecture) — understand the framework topology these examples are built on
- [Pooling Strategy](Pooling-Strategy) — entity pooling patterns referenced in the projectile example
- [Replication Pipeline](Replication-Pipeline) — how schema changes in examples reach the client
- [API: BaseEntity](API-BaseEntity) — full schema, locking, and `UpdateEntity` reference
- [API: BaseStateMachine](API-BaseStateMachine) — state registration and transitions used in examples
- [API: Orchestrator](API-Orchestrator) — `CreateEntity`, `CreateStateMachine`, command callbacks
