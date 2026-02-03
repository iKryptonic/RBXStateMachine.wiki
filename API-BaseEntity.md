# API: BaseEntity

The **BaseEntity** is the authoritative data layer. It acts as a "Schema-Validated Proxy" for a physical Roblox Instance.

---

## 🛡️ The Schema Concept

Unlike standard Roblox Instances, you cannot add ad-hoc properties to an Entity. Every field must be defined in the [Registry](Registration-Guide).

### Why use a Schema?
1.  **Type Safety**: Prevents setting a string to a field that expects a number.
2.  **Typo Protection**: Setting `entity.Hleath = 50` will throw an error instead of silently creating a new variable.
3.  **Efficiency**: Only fields marked `Replicate = true` are sent over the network.

---

## 🔧 Core Methods

### `UpdateEntity(callerId)`
This is the most important method. It **commits** all your property changes.
*   **Stage**: Setting `entity.Health = 100` does not change the entity's internal "Data" table immediately. It goes into a "Pending" table.
*   **Commit**: Calling `UpdateEntity()` moves "Pending" to "Data" and starts the replication process.
*   **Returns**: `true` if changes were committed; `false` if the entity is locked or no changes were found.

#### ✅ Best Use Cases
*   **Atomic Updates**: Batching multiple property changes before replication (e.g., updating `Health`, `MaxHealth`, and `Shield` in one transaction).
*   **Combat Systems**: Applying damage where multiple stats change simultaneously (health, last damage time, is alive).
*   **Player Data**: Updating inventory, currency, and stats that need to stay synchronized.
*   **State Synchronization**: Ensuring server and client see the exact same entity state at the same time.

#### 💡 Suggested Use Cases
*   **Quest Progress**: Updating quest-related entity properties when objectives are completed.
*   **Building Systems**: Updating position, rotation, and material properties of placeable objects.
*   **NPC Behavior**: Changing NPC states like aggression level, target, and movement speed.

#### ❌ Poor Use Cases
*   **High-Frequency Updates**: Calling `UpdateEntity()` in a loop or every frame (causes excessive network traffic and replication overhead).
*   **Single Property Changes**: Using `UpdateEntity()` for trivial one-property updates when batching would be more efficient.
*   **Read-Only Operations**: Calling `UpdateEntity()` when no properties have actually changed.
*   **Client-Side Only**: Attempting to use on clients without server authority (breaks security model).

### `AcquireLock(callerId) / ReleaseLock(callerId)`
Enables simple concurrency control.
*   When locked, any `UpdateEntity()` call that does not provide the matching `callerId` will be rejected.
*   **Edge Case**: If a system crashes while holding a lock, the entity remains un-mutable. Always use a `pcall` or a timeout when using locks.

#### ✅ Best Use Cases
*   **Multi-Step Transactions**: Locking an entity during complex operations that span multiple function calls (e.g., crafting system with validation).
*   **Async Operations**: Protecting entity state during DataStore loads or HTTP requests.
*   **Critical State Changes**: Preventing race conditions during important state transitions (e.g., player death, item transfer).
*   **Resource Management**: Ensuring only one system can modify limited resources (e.g., door can only be opened by one player at a time).

#### 💡 Suggested Use Cases
*   **Trading Systems**: Locking player inventories during trade transactions.
*   **Minigames**: Locking player entities during minigame participation to prevent external interference.
*   **Admin Tools**: Temporarily locking entities while admins inspect or modify them.

#### ❌ Poor Use Cases
*   **Long-Duration Locks**: Holding locks for extended periods (>5 seconds) without timeout mechanisms.
*   **Nested Locks**: Acquiring multiple locks on the same entity from different systems (deadlock risk).
*   **Without Error Handling**: Not using `pcall` when acquiring locks (crashes leave entity permanently locked).
*   **Read Operations**: Locking entities just to read their data (unnecessary contention).

### `Manage(object)`
Similar to the StateMachine version, this tracks objects for cleanup.
*   If the underlying `entity.Instance` is destroyed, the Entity proxy calls `Destroy()` on all managed objects automatically.

#### ✅ Best Use Cases
*   **Visual Effects**: Managing particle emitters, beams, or highlight instances attached to entities.
*   **Event Connections**: Auto-disconnecting `Changed`, `Touched`, or custom signal connections.
*   **Temporary Instances**: Managing billboard GUIs, lights, or sound instances created for the entity.
*   **Child Objects**: Tracking dynamically created attachments, parts, or models.

#### 💡 Suggested Use Cases
*   **Animation Tracks**: Managing loaded animation tracks that need cleanup.
*   **Tween Objects**: Tracking active tweens for cancellation on entity destruction.
*   **Debounce Timers**: Managing thread references or timer connections.

#### ❌ Poor Use Cases
*   **Static Workspace Objects**: Managing workspace parts that should persist after entity destruction.
*   **Shared Resources**: Managing objects used by multiple entities (creates ownership conflicts).
*   **Unrelated Objects**: Managing instances that have no logical connection to the entity's lifecycle.

---

## ⚡ The `ApplyChanges` Lifecycle

When `UpdateEntity()` is called (on the Server) or a replication packet arrives (on the Client), the `ApplyChanges(changes)` method is invoked.

### Internal Order of Operations:
1.  **Server**: Logic mutates proxy fields.
2.  **Server**: `UpdateEntity()` is called.
3.  **Server**: `ApplyChanges` runs (Server-side side effects).
4.  **Network**: Snapshot is sent to clients.
5.  **Client**: Proxy updates its internal table.
6.  **Client**: `ApplyChanges` runs (Visual updates, animations).

```lua
function MyEntity:ApplyChanges(changes)
    -- 'changes' contains ONLY the keys that were modified in this transaction
    if changes.Health then
        print("Health changed to:", self.Health)
        if RunService:IsClient() then
            self:AnimateHealthBar() -- Visuals only run on client
        end
    end
end
```

### ✅ Best Use Cases
*   **Visual Synchronization**: Updating UI, animations, and VFX on clients when data changes.
*   **Server-Side Logic**: Triggering combat calculations, achievement checks, or quest updates on the server.
*   **Separation of Concerns**: Keeping data mutation logic separate from presentation logic.
*   **Delta-Based Updates**: Efficiently handling only the properties that changed instead of re-processing all entity data.

### 💡 Suggested Use Cases
*   **Health Bar Updates**: Refreshing health displays when health properties change.
*   **Status Effects**: Applying visual indicators when status flags change.
*   **Sound Effects**: Playing sounds when specific properties reach thresholds.
*   **Analytics**: Logging important state changes for debugging or telemetry.

### ❌ Poor Use Cases
*   **Heavy Computations**: Running expensive operations every time any property changes (should use specific property checks).
*   **Mutation Within ApplyChanges**: Calling `UpdateEntity()` from within `ApplyChanges` (creates infinite loops).
*   **Synchronous Network Calls**: Making HTTP requests or DataStore calls directly in `ApplyChanges` (blocks replication).
*   **Creating New Entities**: Spawning child entities in `ApplyChanges` without proper guards (can cause cascading spawns).

---

## 💾 Persistence (DataStores)

BaseEntity integrates directly with the framework's persistence layer.

### How to Persist Data:
1.  In the Registry, mark properties with `Persist = true`.
2.  Assign a `PersistenceKey` when creating the entity.
3.  The framework will automatically handle the `Serialize` (data → table) and `Deserialize` (table → property) flow.

```lua
-- Registry Entry
Score = { Type = "number", Persist = true, Replicate = true }
```

> [!IMPORTANT]
> **Data Stripping**: When an entity is serialized for saving, the framework automatically ignores any field not marked with `Persist = true` in the schema. This ensures your DataStore entries stay small and relevant.

---

## 🧩 Internal Mechanics: The Metadata Proxy

Entities use a double-metatable approach:
1.  The **Instance Proxy**: Intercepts `__index` and `__newindex`.
2.  The **Private Store**: Holds `Data`, `Pending`, `Context`, and `Schema`.

### Transactional Guardrails
If you attempt to set `entity.SomeField = "Value"` but `SomeField` is not in the schema, the framework will:
1.  Check if `SomeField` exists in your **Implementation Module** (as a method).
2.  Check if it's a reserved framework field.
3.  Throw a "Property not found in schema" error.

This strictness is what makes RBXStateMachine projects stable at 100k+ lines of code.

---

## 🗑️ Destruction

An Entity is destroyed if:
1.  `entity:Destroy()` is called manually.
2.  `entity.Instance` is removed from the DataModel (parent becomes nil).
3.  The Server calls `Orchestrator.DeleteEntity(id)`.

Upon destruction, the `entity.Destroyed` signal fires, allowing other systems (like FSMs) to stop their logic.

---

## 📚 Comprehensive Usage Examples

### Example 1: Schema Definition vs Implementation

This example shows the complete workflow for creating an entity with a proper schema and implementation.

```lua
--[[
    File: ReplicatedStorage/Entity/EntityRegistry.luau
    The registry defines the entity's data contract (schema)
]]

return {
    -- A player character entity
    PlayerEntity = {
        Schema = {
            -- Health system
            Health = { 
                Type = "number", 
                Replicate = true,  -- Clients see health changes
                Persist = true     -- Saved to DataStore
            },
            MaxHealth = { 
                Type = "number", 
                Replicate = true, 
                Persist = true 
            },
            
            -- Combat stats
            Damage = { 
                Type = "number", 
                Replicate = false, -- Server-only (anti-cheat)
                Persist = true 
            },
            AttackSpeed = { 
                Type = "number", 
                Replicate = false, 
                Persist = true 
            },
            
            -- Character state
            IsAlive = { 
                Type = "boolean", 
                Replicate = true, 
                Persist = false    -- Don't save death state
            },
            Position = { 
                Type = "Vector3", 
                Replicate = true, 
                Persist = false    -- Don't save position
            },
            
            -- Inventory
            Gold = { 
                Type = "number", 
                Replicate = true, 
                Persist = true 
            },
            EquippedWeapon = { 
                Type = "string", 
                Replicate = true, 
                Persist = true 
            },
            
            -- Metadata (not replicated or persisted)
            LastDamageTime = { 
                Type = "number", 
                Replicate = false, 
                Persist = false 
            }
        }
    },
    
    -- A weapon entity
    WeaponEntity = {
        Schema = {
            WeaponType = { Type = "string", Replicate = true, Persist = true },
            BaseDamage = { Type = "number", Replicate = true, Persist = true },
            Durability = { Type = "number", Replicate = true, Persist = true },
            MaxDurability = { Type = "number", Replicate = true, Persist = true },
            IsEquipped = { Type = "boolean", Replicate = true, Persist = false },
            OwnerEntityId = { Type = "string", Replicate = false, Persist = true }
        }
    }
}
```

```lua
--[[
    File: ReplicatedStorage/Entity/PlayerEntity.luau
    The implementation defines the entity's behavior
]]

-- Assert that registration has completed
assert(shared.Entity and shared.Entity.PlayerEntity, 
    "Orchestrator:RegisterComponents must run before requiring this module")

local RunService = game:GetService("RunService")
local PlayerEntity = shared.Entity.PlayerEntity

-- Initialize is called when the entity is created
function PlayerEntity:Initialize()
    -- Set default values
    self.Health = self.MaxHealth or 100
    self.IsAlive = true
    self.Gold = 0
    self.Damage = 10
    self.AttackSpeed = 1.0
    
    -- Don't call UpdateEntity here - the framework handles initial sync
    print("[PlayerEntity] Initialized:", self.Id)
end

-- ApplyChanges runs whenever properties are committed
-- On server: After UpdateEntity()
-- On client: When replication packet arrives
function PlayerEntity:ApplyChanges(changes)
    -- 'changes' is a table containing ONLY the modified keys
    
    -- Handle health changes
    if changes.Health then
        print("[PlayerEntity] Health changed:", self.Health)
        
        -- Server-side logic
        if RunService:IsServer() then
            -- Check for death
            if self.Health <= 0 and self.IsAlive then
                self:Die()
            end
        end
        
        -- Client-side visuals
        if RunService:IsClient() then
            self:UpdateHealthBar()
            
            -- Play damage effect if health decreased
            if changes.Health < 0 then
                self:PlayDamageEffect()
            end
        end
    end
    
    -- Handle equipment changes
    if changes.EquippedWeapon then
        print("[PlayerEntity] Weapon changed to:", self.EquippedWeapon)
        
        if RunService:IsClient() then
            self:UpdateWeaponModel()
        end
    end
    
    -- Handle position updates (client prediction)
    if changes.Position and RunService:IsClient() then
        if self.Context.Instance then
            self.Context.Instance.CFrame = CFrame.new(self.Position)
        end
    end
end

-- Custom method: Take damage
function PlayerEntity:TakeDamage(amount, source)
    -- Only server can modify health
    if not RunService:IsServer() then 
        warn("[PlayerEntity] TakeDamage called on client!")
        return 
    end
    
    -- Can't damage dead players
    if not self.IsAlive then return end
    
    -- Apply damage
    self.Health = math.max(0, self.Health - amount)
    self.LastDamageTime = tick()
    
    -- CRITICAL: Commit the changes
    self:UpdateEntity()
    
    print("[PlayerEntity] Took", amount, "damage from", source)
end

-- Custom method: Heal
function PlayerEntity:Heal(amount)
    if not RunService:IsServer() then return end
    if not self.IsAlive then return end
    
    -- Apply healing (capped at MaxHealth)
    self.Health = math.min(self.MaxHealth, self.Health + amount)
    
    -- Commit changes
    self:UpdateEntity()
    
    print("[PlayerEntity] Healed for", amount)
end

-- Custom method: Handle death
function PlayerEntity:Die()
    if not RunService:IsServer() then return end
    
    print("[PlayerEntity] Died:", self.Id)
    
    -- Update state
    self.IsAlive = false
    self.Health = 0
    
    -- Commit death state
    self:UpdateEntity()
    
    -- Trigger death logic (drop items, respawn timer, etc.)
    -- You might fire a signal here for other systems to react
end

-- Client-only methods
function PlayerEntity:UpdateHealthBar()
    -- Find or create health bar UI
    -- Update based on self.Health / self.MaxHealth ratio
    print("[PlayerEntity] Updating health bar")
end

function PlayerEntity:PlayDamageEffect()
    -- Play damage animation, screen flash, etc.
    print("[PlayerEntity] Playing damage effect")
end

function PlayerEntity:UpdateWeaponModel()
    -- Change the visual weapon model on the character
    print("[PlayerEntity] Updating weapon model to:", self.EquippedWeapon)
end

return PlayerEntity
```

---

### Example 2: UpdateEntity Transactional Logic

This example demonstrates the staging/commit pattern and lock usage for safe concurrent modifications.

```lua
--[[
    Demonstrates the transactional nature of UpdateEntity
]]

local RunService = game:GetService("RunService")
local Orchestrator = shared.FSM.Orchestrator

-- Example: Multiple systems trying to modify the same entity
local function DemonstrateTransactions()
    -- Get a player entity
    local playerEntity = Orchestrator.GetEntity("Player_12345")
    if not playerEntity then return end
    
    print("=== Staging Phase ===")
    
    -- These changes go into the "Pending" table, not "Data"
    playerEntity.Health = 50
    print("Set Health to 50 (staged, not committed)")
    
    playerEntity.Gold = 1000
    print("Set Gold to 1000 (staged, not committed)")
    
    -- At this point, other systems reading the entity still see OLD values
    -- The internal Data table hasn't changed yet
    
    print("Current Health (from Data):", playerEntity.Health) -- Still old value!
    
    print("=== Commit Phase ===")
    
    -- Commit ALL pending changes at once
    local success = playerEntity:UpdateEntity()
    
    if success then
        print("✓ Changes committed successfully")
        print("Health is now:", playerEntity.Health) -- New value
        print("Gold is now:", playerEntity.Gold) -- New value
        
        -- ApplyChanges was called with: { Health = 50, Gold = 1000 }
        -- Replication packet sent to all clients
    else
        print("✗ Changes were rejected (entity might be locked)")
    end
end

-- Example: Using locks for safe concurrent access
local function DemonstrateLocking()
    local entity = Orchestrator.GetEntity("SharedResource")
    if not entity then return end
    
    local systemId = "CombatSystem"
    
    print("=== Acquiring Lock ===")
    
    -- Try to acquire exclusive access
    local locked = entity:AcquireLock(systemId)
    
    if locked then
        print("✓ Lock acquired by", systemId)
        
        -- Now we have exclusive write access
        -- Other systems calling UpdateEntity will fail
        
        -- Perform complex multi-step operation
        entity.Health = entity.Health - 10
        entity.Shield = entity.Shield - 5
        entity.LastHitTime = tick()
        
        -- Commit atomically
        entity:UpdateEntity(systemId) -- Pass systemId to prove we own the lock
        
        print("✓ Changes committed while locked")
        
        -- Release the lock
        entity:ReleaseLock(systemId)
        print("✓ Lock released")
    else
        print("✗ Failed to acquire lock (another system owns it)")
    end
end

-- Example: Safe locking with pcall to prevent stuck locks
local function SafeLockingPattern()
    local entity = Orchestrator.GetEntity("CriticalEntity")
    if not entity then return end
    
    local systemId = "DataSync"
    
    if not entity:AcquireLock(systemId) then
        warn("Failed to acquire lock")
        return
    end
    
    -- Use pcall to ensure lock is always released
    local success, err = pcall(function()
        -- Perform risky operations
        entity.SomeComplexField = CalculateComplexValue()
        entity.AnotherField = MightThrowError()
        
        -- Commit
        entity:UpdateEntity(systemId)
    end)
    
    -- ALWAYS release lock, even if there was an error
    entity:ReleaseLock(systemId)
    
    if not success then
        warn("Operation failed but lock was released:", err)
    end
end
```

---

### Example 3: ApplyChanges for Visual and Logic Syncing

This example shows how to properly separate server logic from client visuals.

```lua
--[[
    File: ReplicatedStorage/Entity/DoorEntity.luau
]]

assert(shared.Entity and shared.Entity.DoorEntity, "RegisterComponents required")

local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local DoorEntity = shared.Entity.DoorEntity

function DoorEntity:Initialize()
    -- Server sets initial state
    if RunService:IsServer() then
        self.IsOpen = false
        self.IsLocked = false
    end
end

function DoorEntity:ApplyChanges(changes)
    -- This runs on BOTH server and client
    -- But we handle them differently
    
    if changes.IsOpen ~= nil then
        print("[DoorEntity] Door state changed. IsOpen:", self.IsOpen)
        
        -- SERVER-SIDE: Logic consequences
        if RunService:IsServer() then
            -- Example: Start a timer to auto-close
            if self.IsOpen then
                self:ScheduleAutoClose()
            end
            
            -- Example: Trigger zone activation
            if self.IsOpen then
                self:OnDoorOpened()
            else
                self:OnDoorClosed()
            end
        end
        
        -- CLIENT-SIDE: Visual consequences
        if RunService:IsClient() then
            self:AnimateDoorMovement(self.IsOpen)
            self:PlayDoorSound(self.IsOpen)
        end
    end
    
    -- Handle lock visual on clients
    if changes.IsLocked and RunService:IsClient() then
        self:UpdateLockIndicator(self.IsLocked)
    end
end

-- Server-only logic methods
function DoorEntity:ScheduleAutoClose()
    if not RunService:IsServer() then return end
    
    -- Cancel previous timer if exists
    if self._autoCloseThread then
        task.cancel(self._autoCloseThread)
    end
    
    -- Schedule close after 5 seconds
    self._autoCloseThread = task.delay(5, function()
        if self.IsOpen then
            print("[DoorEntity] Auto-closing door")
            self.IsOpen = false
            self:UpdateEntity()
        end
    end)
end

function DoorEntity:OnDoorOpened()
    print("[DoorEntity] Door opened - server logic")
    -- Example: Activate pressure plates, trigger quests, etc.
end

function DoorEntity:OnDoorClosed()
    print("[DoorEntity] Door closed - server logic")
end

-- Client-only visual methods
function DoorEntity:AnimateDoorMovement(isOpen)
    local instance = self.Context.Instance
    if not instance then return end
    
    print("[DoorEntity] Animating door:", isOpen and "OPEN" or "CLOSED")
    
    -- Calculate target position
    local targetCFrame
    if isOpen then
        -- Move door to open position
        targetCFrame = instance.CFrame * CFrame.new(0, 3, 0)
    else
        -- Move door to closed position
        targetCFrame = self.Context.ClosedCFrame or instance.CFrame
    end
    
    -- Animate with tween
    local tween = TweenService:Create(
        instance,
        TweenInfo.new(0.5, Enum.EasingStyle.Quad),
        { CFrame = targetCFrame }
    )
    
    tween:Play()
    
    -- Track for cleanup
    self:Manage(tween)
end

function DoorEntity:PlayDoorSound(isOpen)
    local instance = self.Context.Instance
    if not instance then return end
    
    local sound = instance:FindFirstChild(isOpen and "OpenSound" or "CloseSound")
    if sound then
        sound:Play()
    end
end

function DoorEntity:UpdateLockIndicator(isLocked)
    print("[DoorEntity] Updating lock indicator:", isLocked)
    -- Update UI, particle effects, etc.
end

-- Public method: Toggle door (called by game logic)
function DoorEntity:Toggle()
    if not RunService:IsServer() then 
        warn("[DoorEntity] Toggle called on client!")
        return 
    end
    
    if self.IsLocked then
        print("[DoorEntity] Cannot toggle - door is locked")
        return false
    end
    
    -- Toggle state
    self.IsOpen = not self.IsOpen
    
    -- Commit change
    self:UpdateEntity()
    
    return true
end

return DoorEntity
```

---

### Example 4: Property Persistence Complete Workflow

This example shows the complete flow from schema definition to DataStore save/load.

```lua
--[[
    File: ServerScriptService/PlayerDataManager.server.luau
    Handles player data persistence
]]

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Orchestrator
local Orchestrator = shared.FSM.Orchestrator

-- Handle player joining
Players.PlayerAdded:Connect(function(player)
    print("[PlayerData] Player joined:", player.Name)
    
    -- Create the player entity with persistence
    local playerEntity = Orchestrator.CreateEntity({
        EntityClass = "PlayerEntity",
        EntityId = "Player_" .. player.UserId,
        Context = {
            Player = player,
            Instance = player.Character or player.CharacterAdded:Wait()
        },
        -- CRITICAL: Set persistence key to enable auto-save/load
        PersistenceKey = "PlayerData_" .. player.UserId
    })
    
    -- The framework automatically:
    -- 1. Checks DataStore for key "PlayerData_12345"
    -- 2. If found, loads ONLY properties marked Persist=true
    -- 3. Calls ApplyChanges with loaded data
    -- 4. Sets up auto-save on entity updates
    
    print("[PlayerData] Entity created:", playerEntity.Id)
    
    -- Verify loaded data
    task.wait(0.5) -- Give time for async DataStore load
    
    print("[PlayerData] Loaded stats:")
    print("  Health:", playerEntity.Health)
    print("  MaxHealth:", playerEntity.MaxHealth)
    print("  Gold:", playerEntity.Gold)
    print("  Equipped Weapon:", playerEntity.EquippedWeapon)
end)

-- Handle player leaving
Players.PlayerRemoving:Connect(function(player)
    local entityId = "Player_" .. player.UserId
    print("[PlayerData] Player leaving:", player.Name)
    
    -- Get entity
    local playerEntity = Orchestrator.GetEntity(entityId)
    if not playerEntity then return end
    
    -- Manual save before destroying
    -- (The framework also auto-saves, but this ensures immediate save)
    local persistence = shared.FSM.EntityPersistence
    local success, err = persistence:Save(
        playerEntity, 
        "PlayerData_" .. player.UserId
    )
    
    if success then
        print("[PlayerData] ✓ Saved player data")
    else
        warn("[PlayerData] ✗ Failed to save:", err)
    end
    
    -- Clean up entity
    Orchestrator.DeleteEntity(entityId)
end)

-- Manual save command (for testing or admin tools)
Orchestrator.RegisterCommandHandler("SavePlayerData", function(player)
    local entityId = "Player_" .. player.UserId
    local playerEntity = Orchestrator.GetEntity(entityId)
    
    if not playerEntity then
        return { Success = false, Error = "Entity not found" }
    end
    
    local persistence = shared.FSM.EntityPersistence
    local success, err = persistence:Save(
        playerEntity,
        "PlayerData_" .. player.UserId
    )
    
    return { 
        Success = success, 
        Error = err,
        SavedFields = {
            Health = playerEntity.Health,
            Gold = playerEntity.Gold,
            EquippedWeapon = playerEntity.EquippedWeapon
        }
    }
end)

print("[PlayerData] Data manager initialized")
```

```lua
--[[
    What gets persisted vs what doesn't:
    
    Schema field: Health = { Persist = true }
    ✓ Saved to DataStore
    ✓ Loaded on player join
    
    Schema field: Position = { Persist = false }
    ✗ NOT saved to DataStore
    ✗ Always starts at default value
    
    Schema field: LastDamageTime = { Persist = false }
    ✗ Server-only runtime data
    ✗ Not saved, not replicated
]]
```

---

## 🎯 Best Practices

1. **Always Call UpdateEntity**: Setting `entity.Health = 100` stages the change. You MUST call `entity:UpdateEntity()` to commit it.

2. **Separate Server/Client Logic in ApplyChanges**: Use `RunService:IsServer()` checks to ensure server-only logic doesn't run on clients.

3. **Use Locks for Critical Sections**: When multiple systems might modify the same entity, use `AcquireLock` / `ReleaseLock` to prevent race conditions.

4. **Mark Persistence Carefully**: Only mark fields with `Persist = true` if they should be saved. Don't persist temporary runtime state.

5. **Validate Schema**: Never try to set a property that doesn't exist in the schema. This will throw an error (by design).

6. **Handle ApplyChanges on Both Sides**: Remember that ApplyChanges runs on both server (after local update) and client (after replication).

7. **Use Manage for Cleanup**: Always call `entity:Manage(connection)` for any connections or instances created in response to entity changes.
