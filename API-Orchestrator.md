# API: Orchestrator

The **Orchestrator** is the central nervous system of the framework. It manages the registry, handles networking, and acts as the factory for all dynamic objects.

---

## 🛠️ The Discovery & Registration Process

The most complex "block of code" in the Orchestrator is `RegisterComponents()`. Understanding this is key to using the framework's automatic discovery features.

### The Registration Lifecycle:
1.  **Scanning**: The Orchestrator looks for `EntityRegistry` and `StateMachineRegistry` modules in your project.
2.  **Compilation**: It reads the data tables and uses the `Factory` to create "Class Proxies".
3.  **Inheritance Linking**: It ensures every Entity inherits from `BaseEntity` and every StateMachine from `BaseStateMachine`.
4.  **Shadow Loading**: It looks for implementation modules (the ones where you write your logic) and "injects" them into the compiled classes.
5.  **Global Injection**: Finally, it populates `shared.Entity` and `shared.StateMachine` so you can access your classes from anywhere.

---

## 🔧 Instance Management

### `CreateEntity(params)`
Creates a new `BaseEntity` instance.
*   **Edge Case: ID Collisions**: If you provide a `EntityId` that already exists, the Orchestrator will return the **existing** entity instead of creating a new one. This acts as a "GetOrCreate" pattern.
*   **Registration Enforcement**: You cannot create an entity for a class that hasn't been registered.

#### ✅ Best Use Cases
*   **Player Characters**: Creating entities for players with their UserId as the ID.
*   **World Objects**: Spawning interactive objects, NPCs, or vehicles.
*   **Dynamic Content**: Creating entities based on gameplay events.
*   **ID-Based Lookup**: Using explicit IDs for entities that need to be found later.

#### 💡 Suggested Use Cases
*   **GetOrCreate Pattern**: Leveraging ID collision behavior to ensure singleton entities.
*   **Prefab Instantiation**: Creating entities from templates or configuration.
*   **Network Spawning**: Creating entities that need cross-server identification.

#### ❌ Poor Use Cases
*   **Before Registration**: Calling before `RegisterComponents()` completes.
*   **Unregistered Classes**: Trying to create entities not in any registry.
*   **Excessive Spawning**: Creating thousands of entities per second (use pooling instead).
*   **Client-Side**: Creating authoritative entities on client (breaks server authority model).

### `CreateStateMachine(params)`
Creates a new `BaseStateMachine` instance.
*   **Context Linking**: It is best practice to pass the `Entity` into the `Context` of the StateMachine during creation.

#### ✅ Best Use Cases
*   **AI Controllers**: Creating behavior controllers for NPCs and entities.
*   **Entity Brains**: Linking machines to entities for decision-making logic.
*   **Game Systems**: Creating state machines for complex game mechanics (doors, elevators).
*   **Player Controllers**: Managing player-specific logic and input handling.

#### 💡 Suggested Use Cases
*   **Hierarchical AI**: Creating parent machines that spawn child sub-machines.
*   **Shared Context**: Multiple machines sharing the same context data.
*   **Controller Separation**: Separate machines for different aspects (movement, combat, dialogue).

#### ❌ Poor Use Cases
*   **Without Entity**: Creating machines without linking to relevant entities (loses context).
*   **Duplicate Logic**: Creating multiple machines for same purpose on same entity (conflicts).
*   **Never Started**: Creating machines but never calling Start() (wastes memory).
*   **Client Heavy Logic**: Running complex state machines on client (should be server-authoritative).

---

## 📡 Networking & Replication

The Orchestrator implements a custom, high-performance networking protocol over a single `RemoteEvent`.

### 1. The Command Layer (Client → Server)
Use `SendCommand` for fire-and-forget actions and `Request` for request-response patterns.
*   **Security**: Only the Server can register a `CommandHandler`. If a client tries to fire a command that hasn't been registered on the server, the Orchestrator logs a warning and drops the packet.

### 2. The Replication Layer (Server → Client)
The Orchestrator automatically listens to `StateUpdated` signals from every active entity.
*   **Packet Batching**: The Orchestrator collects entity changes and sends them in batches to reduce overhead.
*   **Delta Sync**: It only sends properties that have actually changed.

---

## 🏊 Entity Pooling

For systems like projectiles or visual effects, `DeleteEntity` can be expensive because it triggers Garbage Collection. Instead, use the **Pooling API**.

1.  **`PoolEntity(id)`**:
    *   Makes the entity `IsValid = false`.
    *   Removes it from the active list.
    *   Puts it into a `ClassName`-specific stack (pool).
    *   Fires a signal to all clients to "hide" their local visuals.
2.  **`GetPooledEntity(params)`**:
    *   Checks the stack for an existing, inactive entity.
    *   If found: **Clears its data**, updates its `Context`, and reactivates it.
    *   If not found: Calls `CreateEntity` to spawn a fresh one.

### ✅ Best Use Cases
*   **Projectiles**: Bullets, arrows, spells that spawn and despawn frequently.
*   **Visual Effects**: Particles, explosions, or temporary visual entities.
*   **Collectibles**: Items that spawn regularly (coins, powerups).
*   **High-Frequency Objects**: Any entity created/destroyed >1 time per minute.

### 💡 Suggested Use Cases
*   **Damage Numbers**: Floating combat text entities.
*   **Temporary NPCs**: Summoned creatures or spawned enemies.
*   **Building Pieces**: Frequently placed and removed construction elements.

### ❌ Poor Use Cases
*   **Unique Entities**: One-off entities like boss enemies or quest objects.
*   **Player Entities**: Player characters (should persist, not be pooled).
*   **State-Heavy Objects**: Entities with complex state that's hard to clear.
*   **Long-Lived Objects**: Entities that exist for minutes/hours (defeats pooling purpose).

> [!TIP]
> Use Pooling for any object that is created and destroyed more than once per minute. It significantly reduces memory fragmentation.

---

## 📢 Event Bus (Decoupling)

The Orchestrator provides a "Service Bus" pattern to allow decoupled modules to talk to each other without `require` chains.

*   **`RegisterEventBus(name)`**: Creates a global Signal that any script can listen to.
*   **`FireEventBus(name, ...)`**: Broadcasts data to all listeners.
*   **`AwaitEventBus(name, timeout)`**: A yielding helper that waits for a bus to be created. This solves the "Race Condition" where a script tries to listen to a bus that hasn't been registered by the main bootstrap yet.

---

## 📋 Full Method Reference

| Method | Role | Layer | Edge Case Note |
| :--- | :--- | :--- | :--- |
| `RegisterComponents`| Initialization | Both | Must be called before any `Create*` calls. |
| `GetEntity` | Discovery | Both | Returns `nil` if the entity is in the pool. |
| `DeleteAllEntities` | Cleanup | Server | Does NOT trigger persistence saves by default. |
| `RetryStateMachine` | Recovery | Server | Destroys the old machine but **clones the Context** to the new one. |
| `SendCommand` | Input | Client | Will fail silently if the entity was destroyed mid-transit. |

---

## 🔒 Internal Security

The Orchestrator's `ServiceManager` API is protected.
*   Commands fired from clients are checked against the `CommandHandlers` table.
*   If you attempt to `DeleteEntity(id)` from a client script, it will fail because the method is not exposed to the networking layer.
*   Authoritative snapshots are only accepted from the Server ID.

---

## 📚 Comprehensive Usage Examples

### Example 1: Full Registration Flow

This example demonstrates the complete registration process from bootstrap to component creation.

```lua
--[[
    File: ServerScriptService/InitializeFSM.server.luau
    This script initializes the framework on the server
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- STEP 1: Configure Settings (Optional)
-- Adjust framework behavior before registration
FSM.Settings.Scheduler.FrameBudget = 0.004 -- 4ms budget for server-side logic
FSM.Settings.FSMSettings.Debug = true -- Enable verbose logging during development
FSM.Settings.DataStore.KeyPrefix = "Prod_" -- Use different prefix for production

print("[FSM Bootstrap] Settings configured")

-- STEP 2: Register All Components
-- This scans your Entity and StateMachine folders and compiles them
FSM.Orchestrator:RegisterComponents()
print("[FSM Bootstrap] Components registered")

-- At this point, shared.Entity and shared.StateMachine are populated
-- You can now access classes like: shared.Entity.MyEntity, shared.StateMachine.MyFSM

-- STEP 3: Start Networking Layer (Server Only)
-- This creates the RemoteEvents and starts listening for client commands
FSM.Orchestrator:StartServiceManagerAPI()
print("[FSM Bootstrap] ServiceManager API started")

-- STEP 4: Verify Registration (Optional - Good for debugging)
local function VerifyRegistration()
    -- Check if our expected classes exist
    local expectedEntities = {"PlayerEntity", "NPCEntity", "DoorEntity"}
    local expectedFSMs = {"PlayerAI", "NPCAI", "DoorController"}
    
    for _, entityName in expectedEntities do
        if not shared.Entity[entityName] then
            warn("[FSM Bootstrap] Missing entity:", entityName)
        else
            print("[FSM Bootstrap] ✓ Registered entity:", entityName)
        end
    end
    
    for _, fsmName in expectedFSMs do
        if not shared.StateMachine[fsmName] then
            warn("[FSM Bootstrap] Missing FSM:", fsmName)
        else
            print("[FSM Bootstrap] ✓ Registered FSM:", fsmName)
        end
    end
end

VerifyRegistration()

-- STEP 5: Create Initial World Entities (Example)
-- Now that registration is complete, we can create game objects
local function InitializeGameWorld()
    -- Example: Create a door entity
    local doorPart = workspace:FindFirstChild("MainDoor")
    if doorPart then
        local doorEntity = FSM.Orchestrator.CreateEntity({
            EntityClass = "DoorEntity",
            EntityId = "MainDoor", -- Explicit ID for easy lookup
            Context = {
                Instance = doorPart,
                IsLocked = false
            }
        })
        
        -- Create the door's controller (brain)
        local doorController = FSM.Orchestrator.CreateStateMachine({
            StateMachineClass = "DoorController",
            Context = {
                Entity = doorEntity
            }
        })
        
        -- Start the controller
        doorController:Start({ State = "Closed" })
        
        print("[FSM Bootstrap] Main door initialized:", doorEntity.Id)
    end
end

InitializeGameWorld()

print("✅ [FSM Bootstrap] Initialization complete")
```

```lua
--[[
    File: StarterPlayer/StarterPlayerScripts/ClientFSM.client.luau
    This script initializes the framework on the client
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- STEP 1: Register Components (Client must also register to build entity proxies)
FSM.Orchestrator:RegisterComponents()
print("[Client FSM] Components registered")

-- STEP 2: Initialize Client Listeners
-- This connects to the server's replication events
FSM.Orchestrator:InitClientListeners()
print("[Client FSM] Listening for server updates")

-- STEP 3: Optional - Wait for initial sync
-- Useful if you need to ensure entities are loaded before UI displays
task.wait(1) -- Give server time to send initial entity snapshots

-- STEP 4: Access replicated entities
local function SetupClientUI()
    -- Example: Find the main door entity on client
    local doorEntity = FSM.Orchestrator.GetEntity("MainDoor")
    
    if doorEntity then
        -- Listen for changes to the door
        doorEntity.StateUpdated:Connect(function(changes)
            if changes.IsOpen then
                print("[Client] Door is now:", doorEntity.IsOpen and "Open" or "Closed")
                -- Update UI or play animations
            end
        end)
        
        print("[Client FSM] Monitoring door:", doorEntity.Id)
    end
end

SetupClientUI()

print("✅ [Client FSM] Initialization complete")
```

---

### Example 2: Command Handling (Server/Client Patterns)

This example shows the complete pattern for client-server communication using the command system.

```lua
--[[
    SERVER: Register command handlers
    File: ServerScriptService/Commands/DoorCommands.server.luau
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- Wait for framework initialization
repeat task.wait() until shared.FSM.Orchestrator

local Orchestrator = shared.FSM.Orchestrator

-- Register a command handler for door interactions
Orchestrator.RegisterCommandHandler("InteractWithDoor", function(player, doorId)
    -- This function runs on the SERVER when a client sends the command
    
    print("[Server] Player", player.Name, "interacting with door:", doorId)
    
    -- Get the entity
    local doorEntity = Orchestrator.GetEntity(doorId)
    if not doorEntity then
        warn("[Server] Door not found:", doorId)
        return { Success = false, Error = "Door not found" }
    end
    
    -- Validate player permissions
    local canInteract = true -- Add your permission logic here
    if not canInteract then
        return { Success = false, Error = "No permission" }
    end
    
    -- Toggle the door state
    local currentState = doorEntity.IsOpen
    doorEntity.IsOpen = not currentState
    doorEntity:UpdateEntity()
    
    -- Return success response
    return { 
        Success = true, 
        NewState = doorEntity.IsOpen 
    }
end)

print("[Server] Door interaction command registered")

-- Register a request handler (two-way communication)
Orchestrator.RegisterRequestHandler("GetDoorStatus", function(player, doorId)
    -- This returns data back to the client
    
    local doorEntity = Orchestrator.GetEntity(doorId)
    if not doorEntity then
        return { Success = false, Error = "Door not found" }
    end
    
    return {
        Success = true,
        DoorId = doorEntity.Id,
        IsOpen = doorEntity.IsOpen,
        IsLocked = doorEntity.IsLocked
    }
end)

print("[Server] Door status request handler registered")
```

```lua
--[[
    CLIENT: Send commands to server
    File: StarterPlayer/StarterPlayerScripts/DoorInteraction.client.luau
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- Wait for framework initialization
repeat task.wait() until shared.FSM.Orchestrator

local Orchestrator = shared.FSM.Orchestrator
local player = Players.LocalPlayer

-- Example: Interact with a door via click
local function SetupDoorClicks()
    -- Find all door parts in workspace
    for _, doorPart in workspace.Doors:GetChildren() do
        local clickDetector = doorPart:FindFirstChild("ClickDetector")
        if clickDetector then
            clickDetector.MouseClick:Connect(function()
                -- Fire a command to the server (fire-and-forget)
                Orchestrator.SendCommand("InteractWithDoor", doorPart.Name)
                
                print("[Client] Sent door interaction command:", doorPart.Name)
            end)
        end
    end
end

-- Example: Request door status (two-way communication)
local function CheckDoorStatus(doorId)
    print("[Client] Requesting door status for:", doorId)
    
    -- Send a request and wait for response
    local response = Orchestrator.Request("GetDoorStatus", doorId)
    
    if response and response.Success then
        print("[Client] Door status received:")
        print("  IsOpen:", response.IsOpen)
        print("  IsLocked:", response.IsLocked)
        return response
    else
        warn("[Client] Failed to get door status:", response and response.Error or "No response")
        return nil
    end
end

-- Setup interactions
SetupDoorClicks()

-- Example: Check status of main door on startup
task.wait(2) -- Wait for initial sync
local status = CheckDoorStatus("MainDoor")
```

---

### Example 3: Entity Pooling Lifecycle

This example demonstrates the complete pooling workflow for high-frequency objects like projectiles.

```lua
--[[
    File: ServerScriptService/ProjectileManager.server.luau
    Manages bullet entities using the pooling system for performance
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- Wait for framework initialization
repeat task.wait() until shared.FSM.Orchestrator

local Orchestrator = shared.FSM.Orchestrator

-- Module for managing projectiles
local ProjectileManager = {}
ProjectileManager.ActiveProjectiles = {}

-- Create or retrieve a bullet from the pool
function ProjectileManager.SpawnBullet(origin, direction, damage)
    -- Try to get a pooled bullet first (very fast, no allocation)
    local bullet = Orchestrator.GetPooledEntity({
        EntityClass = "BulletEntity",
        -- Context is RESET when pulling from pool, so we set it fresh
        Context = {
            Origin = origin,
            Direction = direction,
            Damage = damage,
            SpawnTime = tick()
        }
    })
    
    -- GetPooledEntity either:
    -- 1. Returns an existing bullet from the pool (reused)
    -- 2. Creates a new bullet if pool is empty
    
    print("[ProjectileManager] Spawned bullet:", bullet.Id)
    
    -- Set initial properties
    bullet.Position = origin
    bullet.Velocity = direction * 100
    bullet.IsActive = true
    
    -- IMPORTANT: Commit the changes
    bullet:UpdateEntity()
    
    -- Track active projectile
    table.insert(ProjectileManager.ActiveProjectiles, bullet.Id)
    
    -- Schedule automatic despawn after 5 seconds
    task.delay(5, function()
        ProjectileManager.DespawnBullet(bullet.Id)
    end)
    
    return bullet
end

-- Return a bullet to the pool (instead of destroying it)
function ProjectileManager.DespawnBullet(bulletId)
    -- Remove from active list
    local index = table.find(ProjectileManager.ActiveProjectiles, bulletId)
    if index then
        table.remove(ProjectileManager.ActiveProjectiles, index)
    end
    
    -- Pool the entity (makes it invisible and reusable)
    -- This is MUCH faster than destroying and recreating
    Orchestrator.PoolEntity(bulletId)
    
    print("[ProjectileManager] Pooled bullet:", bulletId)
end

-- Example: Spawn bullets when player shoots
local function SetupWeaponFiring()
    -- Listen for weapon fire commands from clients
    Orchestrator.RegisterCommandHandler("FireWeapon", function(player, weaponData)
        -- Validate player has weapon, ammo, etc.
        
        -- Spawn a bullet
        local bullet = ProjectileManager.SpawnBullet(
            weaponData.Origin,
            weaponData.Direction,
            weaponData.Damage
        )
        
        -- Bullet will auto-despawn after 5 seconds or on hit
        -- (Hit detection logic would call DespawnBullet early)
        
        return { Success = true, BulletId = bullet.Id }
    end)
end

SetupWeaponFiring()

-- Monitoring: Log pool statistics
task.spawn(function()
    while true do
        task.wait(10)
        print("[ProjectileManager] Active bullets:", #ProjectileManager.ActiveProjectiles)
        -- The actual total count includes pooled (inactive) bullets
        -- Active bullets are the ones currently flying
    end
end)

return ProjectileManager
```

```lua
--[[
    CLIENT: Visualize pooled bullets
    File: StarterPlayer/StarterPlayerScripts/BulletVisuals.client.luau
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Orchestrator
local Orchestrator = shared.FSM.Orchestrator

-- Track bullet visuals
local BulletVisuals = {}

-- Listen for bullet entities becoming active/inactive
Orchestrator.EntityPooled:Connect(function(entityId)
    -- Entity was pooled (deactivated)
    local visual = BulletVisuals[entityId]
    if visual then
        -- Hide the visual instead of destroying it
        visual.Parent = nil
        print("[Client] Hid bullet visual:", entityId)
    end
end)

Orchestrator.EntityActivated:Connect(function(entityId)
    -- Entity was activated (either new or from pool)
    local bullet = Orchestrator.GetEntity(entityId)
    if not bullet then return end
    
    -- Check if this is a bullet
    if bullet.ClassName ~= "BulletEntity" then return end
    
    -- Create or reuse visual
    local visual = BulletVisuals[entityId]
    if not visual then
        visual = Instance.new("Part")
        visual.Name = "Bullet_" .. entityId
        visual.Size = Vector3.new(0.2, 0.2, 1)
        visual.Material = Enum.Material.Neon
        visual.BrickColor = BrickColor.new("Bright yellow")
        visual.CanCollide = false
        visual.Anchored = true
        BulletVisuals[entityId] = visual
    end
    
    -- Show and position the visual
    visual.Parent = workspace
    visual.Position = bullet.Position
    
    -- Listen for position updates
    local conn = bullet.StateUpdated:Connect(function(changes)
        if changes.Position then
            visual.Position = bullet.Position
        end
        
        if changes.IsActive == false then
            -- Bullet was deactivated, hide visual
            visual.Parent = nil
        end
    end)
    
    -- Clean up connection when bullet is destroyed or pooled
    bullet.Destroyed:Connect(function()
        conn:Disconnect()
    end)
    
    print("[Client] Showed bullet visual:", entityId)
end)
```

---

### Example 4: Global Event Bus Usage

This example demonstrates decoupled communication between systems using the Event Bus.

```lua
--[[
    File: ServerScriptService/Systems/QuestSystem.server.luau
    A quest system that publishes events for other systems to consume
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Orchestrator
local Orchestrator = shared.FSM.Orchestrator

local QuestSystem = {}

-- Initialize the event bus for quest events
function QuestSystem.Initialize()
    -- Register event buses (creates global signals)
    Orchestrator.RegisterEventBus("QuestCompleted")
    Orchestrator.RegisterEventBus("QuestStarted")
    Orchestrator.RegisterEventBus("QuestFailed")
    
    print("[QuestSystem] Event buses registered")
end

-- Mark a quest as complete and broadcast to all listeners
function QuestSystem.CompleteQuest(player, questId, rewards)
    print("[QuestSystem] Quest completed:", questId, "by", player.Name)
    
    -- Fire the event bus (any system can listen to this)
    Orchestrator.FireEventBus("QuestCompleted", {
        Player = player,
        QuestId = questId,
        Rewards = rewards,
        Timestamp = tick()
    })
    
    -- No direct coupling to other systems!
    -- Whoever is listening will react appropriately
end

QuestSystem.Initialize()

-- Example: Complete a quest when player kills a boss
local function OnBossDefeated(player, bossName)
    if bossName == "DragonBoss" then
        QuestSystem.CompleteQuest(player, "SlayTheDragon", {
            Gold = 1000,
            XP = 5000,
            Item = "DragonSword"
        })
    end
end

return QuestSystem
```

```lua
--[[
    File: ServerScriptService/Systems/RewardSystem.server.luau
    A reward system that listens for quest completions
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Orchestrator
local Orchestrator = shared.FSM.Orchestrator

local RewardSystem = {}

function RewardSystem.Initialize()
    -- Wait for the quest system to register its event bus
    -- This prevents race conditions during startup
    local questCompletedBus = Orchestrator.AwaitEventBus("QuestCompleted", 10)
    
    if not questCompletedBus then
        warn("[RewardSystem] Failed to find QuestCompleted event bus!")
        return
    end
    
    -- Listen for quest completions
    questCompletedBus:Connect(function(data)
        print("[RewardSystem] Processing rewards for player:", data.Player.Name)
        
        -- Grant rewards
        RewardSystem.GrantRewards(data.Player, data.Rewards)
        
        -- Log for analytics
        RewardSystem.LogRewardGranted(data)
    end)
    
    print("[RewardSystem] Listening for quest completions")
end

function RewardSystem.GrantRewards(player, rewards)
    -- Implementation for granting gold, XP, items, etc.
    print("[RewardSystem] Granting rewards:", rewards)
    
    -- Example: Add to player's entity
    local playerEntity = Orchestrator.GetEntity("Player_" .. player.UserId)
    if playerEntity then
        playerEntity.Gold = playerEntity.Gold + (rewards.Gold or 0)
        playerEntity.XP = playerEntity.XP + (rewards.XP or 0)
        playerEntity:UpdateEntity()
    end
end

function RewardSystem.LogRewardGranted(data)
    -- Send to analytics, DataStore, etc.
    print("[RewardSystem] Logged:", data.QuestId, "completed at", data.Timestamp)
end

RewardSystem.Initialize()

return RewardSystem
```

```lua
--[[
    File: ServerScriptService/Systems/AchievementSystem.server.luau
    An achievement system that also listens for quest events
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Orchestrator
local Orchestrator = shared.FSM.Orchestrator

local AchievementSystem = {}

function AchievementSystem.Initialize()
    -- Wait for quest event bus
    local questCompletedBus = Orchestrator.AwaitEventBus("QuestCompleted", 10)
    
    if questCompletedBus then
        questCompletedBus:Connect(function(data)
            -- Check if this quest completion unlocks an achievement
            AchievementSystem.CheckAchievements(data.Player, data.QuestId)
        end)
        
        print("[AchievementSystem] Listening for quest completions")
    end
end

function AchievementSystem.CheckAchievements(player, questId)
    -- Example: Dragon Slayer achievement
    if questId == "SlayTheDragon" then
        print("[AchievementSystem] Unlocked achievement for", player.Name, ": Dragon Slayer")
        
        -- Could fire another event bus for achievement unlocks
        Orchestrator.FireEventBus("AchievementUnlocked", {
            Player = player,
            AchievementId = "DragonSlayer"
        })
    end
end

AchievementSystem.Initialize()

return AchievementSystem
```

**Benefits of Event Bus Pattern:**
1. **No Coupling**: QuestSystem doesn't know about RewardSystem or AchievementSystem
2. **Easy Testing**: Systems can be tested in isolation
3. **Hot Swapping**: Systems can be added/removed without modifying existing code
4. **Race Condition Safety**: `AwaitEventBus` handles initialization order automatically

---

## 🎯 Best Practices

1. **Always RegisterComponents First**: Call `Orchestrator:RegisterComponents()` before any `CreateEntity` or `CreateStateMachine` calls.

2. **Use Explicit IDs for Important Entities**: For singleton entities like the player, use explicit IDs: `"Player_" .. userId` instead of auto-generated GUIDs.

3. **Pool High-Frequency Objects**: Use `PoolEntity` and `GetPooledEntity` for objects created/destroyed more than once per minute (bullets, effects, pickups).

4. **Validate Before Command Handling**: Always validate player permissions and entity existence in command handlers before executing logic.

5. **Use Event Bus for Decoupling**: Prefer Event Bus over direct `require()` chains for cross-system communication.

6. **Handle Network Latency**: Remember that `SendCommand` is fire-and-forget. Use `Request` if you need confirmation or return data.

7. **Clean Startup Order**: Use `AwaitEventBus` to handle race conditions during initialization rather than arbitrary `task.wait()` delays.
