# API: EntityPersistence

**EntityPersistence** is the high-level manager that connects [BaseEntity](API-BaseEntity) instances to the [DataStoreHandler](API-DataStoreHandler). It automates the process of saving and loading game state.

---

## 🏗️ The Persistence Flow

Unlike manually calling `SetAsync`, EntityPersistence understands the **Structure** of your entities.

### 1. Serializing (Preparing to Save)
When you call `persistence:Save(entity)`, the framework:
1.  Accesses the entity's **Schema**.
2.  Finds every property marked `Persist = true`.
3.  Grabs the current value from the entity's internal `Data` table.
4.  Constructs a clean Lua table containing only these persistent fields.
5.  Adds **Metadata** (Timestamp, Version) to the packet.

#### ✅ Best Use Cases
*   **Selective Persistence**: Automatically excluding temporary/calculated fields from saves.
*   **Bandwidth Optimization**: Only saving what needs to persist, reducing DataStore usage.
*   **Version Tracking**: Using metadata timestamps for data migration and debugging.

#### ❌ Poor Use Cases
*   **Saving Everything**: Marking all fields as `Persist = true` (includes unnecessary data).
*   **Ignoring Schema**: Attempting to save fields not in schema (silently dropped).

### 2. Deserializing (Preparing to Load)
When you call `persistence:Load(entity)`, the framework:
1.  Fetches the data from the DataStore.
2.  Validates that the saved keys still exist in the current Entity Schema.
3.  Injects the values into the entity's `Data` table.
4.  Triggers `entity:ApplyChanges()` locally to sync the visuals with the loaded state.

#### ✅ Best Use Cases
*   **Schema Evolution**: Gracefully handling removed fields from old saves.
*   **Data Validation**: Ensuring loaded data matches current game version.
*   **Automatic Sync**: ApplyChanges updates visuals immediately after load.

#### ❌ Poor Use Cases
*   **Without Validation**: Loading untrusted data without additional checks.
*   **Blocking Load**: Yielding for long periods during load (players wait).

---

## 🔧 Core Methods

### `Save(entity, key, metadata)`
Saves the entity's persistent fields to the configured DataStore.
*   **entity**: The BaseEntity instance.
*   **key**: The unique DataStore key (e.g., `Player_12345`).
*   **metadata**: (Optional) Additional data to save alongside the properties (e.g., `MapName`).

#### ✅ Best Use Cases
*   **Player Progress**: Saving character stats, inventory, and quest progress.
*   **World State**: Persisting building placements, resource nodes, or dynamic world changes.
*   **Checkpoint Systems**: Saving player state at key moments.
*   **Session End**: Final save when player leaves or entity is destroyed.

#### 💡 Suggested Use Cases
*   **Auto-Save**: Periodic saves during gameplay (with throttle awareness).
*   **Achievement Unlocks**: Saving when important milestones are reached.
*   **Transaction Completion**: Saving after purchases or trades.

#### ❌ Poor Use Cases
*   **Every Property Change**: Saving after every single entity update (violates rate limits).
*   **Non-Persistent Entities**: Saving entities with no `Persist = true` fields (wastes API calls).
*   **Client-Side**: Attempting to save from client (security risk, will fail).
*   **Temporary Data**: Saving data that's only needed for current session.

### `Load(entity, key)`
Loads data from the store and applies it to the entity.
*   **Returns**: `(ok, data, error)`. If `ok` is true, the entity has already been updated.

#### ✅ Best Use Cases
*   **Player Join**: Loading saved character data when player enters game.
*   **World Initialization**: Restoring persistent world state on server start.
*   **Session Resume**: Recovering player state after disconnect and rejoin.
*   **Migration**: Loading data for validation or upgrade between game versions.

#### 💡 Suggested Use Cases
*   **Soft Reset**: Loading to check data validity before applying.
*   **Preview Systems**: Loading data to display without applying to active entity.
*   **Rollback**: Loading previous state after failed operation.

#### ❌ Poor Use Cases
*   **Every Spawn**: Loading data multiple times for same entity in short period.
*   **Without Save**: Loading when entity was never saved (returns empty data).
*   **Overwrite Pending**: Loading while entity has uncommitted changes (loses pending data).
*   **Real-time Sync**: Using as synchronization mechanism between servers (not designed for cross-server).

---

## ⚡ Automated Orchestrator Integration

In most scenarios, you won't call EntityPersistence methods directly. Instead, you configure the **Orchestrator** to handle it.

```lua
-- When creating an entity
Orchestrator.CreateEntity({
    EntityClass = "PlayerEntity",
    EntityId = "Player_" .. player.UserId,
    Persistent = true, -- <--- TELLS ORCHESTRATOR TO SETUP PERSISTENCE
    PersistenceKey = "PlayerData_" .. player.UserId
})
```

### When does the data save?
1.  **Manual**: Call `entity:Save()`.
2.  **Automatic**: When `Orchestrator.DeleteEntity(id)` is called, if the entity was marked as `Persistent`, the Orchestrator performs a final `Save` before destroying the proxy.

---

## 🛠️ Persistence Configuration

You can configure how the framework talks to the database during the bootstrap phase:

```lua
local config = {
    DataStoreName = "WorldState_01",
    Scope = "Global",
    EnableRetry = true,
    KeyPrefix = "Ent_"
}
```

*   **KeyPrefix**: Automatically prepends a string to every save key. If the prefix is `Room_` and your ID is `10`, the actual DataStore key will be `Room_10`. This prevents key collisions between different entity types sharing the same DataStore.

---

## 🔄 Data Versioning & Migration Strategy

Managing persistent data across game updates is critical for live games. This section explains how to handle schema changes safely.

### Understanding the Version Metadata

Every save operation automatically includes version metadata:

```lua
-- Automatically added to each save
{
    _metadata = {
        Timestamp = os.time(),
        Version = "1.0",  -- From your configuration
        SchemaVersion = 1  -- Optional: for tracking schema changes
    },
    -- Your entity data...
    Health = 100,
    Gold = 500
}
```

### Schema Evolution Patterns

#### Pattern 1: Adding New Fields (Safe)
**Scenario**: You add a new property to your entity schema.

```lua
-- OLD SCHEMA (v1.0)
PlayerEntity = {
    Schema = {
        Health = { Type = "number", Persist = true },
        Gold = { Type = "number", Persist = true }
    }
}

-- NEW SCHEMA (v1.1) - Added MaxHealth
PlayerEntity = {
    Schema = {
        Health = { Type = "number", Persist = true },
        MaxHealth = { Type = "number", Persist = true },  -- NEW FIELD
        Gold = { Type = "number", Persist = true }
    }
}
```

**What Happens**: When loading old data, new fields initialize to their default values.

**Implementation**:
```lua
-- In your PlayerEntity implementation
function PlayerEntity:OnLoad()
    -- Provide defaults for new fields
    if self.MaxHealth == nil then
        self.MaxHealth = 100  -- Default for legacy saves
    end
end
```

#### Pattern 2: Removing Fields (Safe)
**Scenario**: You remove a property that's no longer needed.

**What Happens**: The framework automatically drops unknown fields during load and logs a warning.

```lua
-- Old saved data: { Health = 100, Mana = 50, Gold = 500 }
-- New schema: Only has Health and Gold
-- Result: Mana is dropped, no errors occur
```

#### Pattern 3: Renaming Fields (Requires Migration)
**Scenario**: You rename `Health` to `HitPoints`.

**Solution**: Implement a migration function:

```lua
function PlayerEntity:ApplyChanges(changes)
    -- Migration logic in ApplyChanges
    if self._migrated ~= true then
        self:MigrateDataIfNeeded()
        self._migrated = true
    end
end

function PlayerEntity:MigrateDataIfNeeded()
    -- Check if we have old field name
    local rawData = self:GetRawData()  -- Hypothetical method
    
    if rawData.Health ~= nil and rawData.HitPoints == nil then
        -- Migrate from old name to new name
        self.HitPoints = rawData.Health
        self:UpdateEntity()  -- Save migrated data
        
        print("[Migration] Converted Health to HitPoints")
    end
end
```

#### Pattern 4: Changing Field Types (Complex Migration)
**Scenario**: Changing `Inventory` from an array to a dictionary.

**Step-by-Step Migration**:

```lua
-- STEP 1: Add schema version tracking
PlayerEntity = {
    Schema = {
        SchemaVersion = { Type = "number", Persist = true },
        Inventory = { Type = "table", Persist = true }
    }
}

-- STEP 2: Implement version-aware migration
function PlayerEntity:OnLoad()
    local version = self.SchemaVersion or 1
    
    if version < 2 then
        self:MigrateToVersion2()
    end
    
    if version < 3 then
        self:MigrateToVersion3()
    end
    
    self.SchemaVersion = 3  -- Current version
end

function PlayerEntity:MigrateToVersion2()
    -- Old: Inventory = {"Sword", "Shield", "Potion"}
    -- New: Inventory = {Sword = 1, Shield = 1, Potion = 3}
    
    if type(self.Inventory) == "table" and #self.Inventory > 0 then
        local newInventory = {}
        for _, itemName in ipairs(self.Inventory) do
            newInventory[itemName] = (newInventory[itemName] or 0) + 1
        end
        self.Inventory = newInventory
        print("[Migration] Converted Inventory to v2 format")
    end
end
```

### Best Practices for Versioning

#### 1. Always Use Schema Versions
```lua
-- In your registry
PlayerEntity = {
    Schema = {
        SchemaVersion = { Type = "number", Persist = true },
        -- ... other fields
    }
}

-- In your implementation
local CURRENT_SCHEMA_VERSION = 3

function PlayerEntity:OnLoad()
    self.SchemaVersion = self.SchemaVersion or 1
    
    if self.SchemaVersion < CURRENT_SCHEMA_VERSION then
        self:PerformMigrations()
        self.SchemaVersion = CURRENT_SCHEMA_VERSION
        self:UpdateEntity()  -- Save migrated data
    end
end
```

#### 2. Keep Migration Code
Don't delete migration functions from old versions. Players may return after months.

```lua
-- Keep all migration paths
function PlayerEntity:PerformMigrations()
    local version = self.SchemaVersion or 1
    
    -- v1 -> v2: Added MaxHealth
    if version < 2 then
        self.MaxHealth = self.Health or 100
    end
    
    -- v2 -> v3: Changed Inventory format
    if version < 3 then
        self:MigrateInventoryFormat()
    end
    
    -- v3 -> v4: Split Stats into multiple fields
    if version < 4 then
        self:MigrateStatsTable()
    end
end
```

#### 3. Test Migrations with Real Data
```lua
-- Create test data at each schema version
local function CreateTestDataV1()
    return {
        Health = 100,
        Gold = 500,
        Inventory = {"Sword", "Shield"}
    }
end

local function CreateTestDataV2()
    return {
        Health = 100,
        MaxHealth = 100,
        Gold = 500,
        Inventory = {Sword = 1, Shield = 1}
    }
end

-- Test migration paths
local testData = CreateTestDataV1()
local entity = LoadEntityWithData(testData)
assert(entity.SchemaVersion == CURRENT_VERSION)
assert(type(entity.Inventory) == "table")
assert(entity.Inventory.Sword == 1)
```

#### 4. Log All Migrations
```lua
function PlayerEntity:PerformMigrations()
    local originalVersion = self.SchemaVersion or 1
    
    -- Perform migrations...
    
    if originalVersion < CURRENT_SCHEMA_VERSION then
        local logger = shared.FSM.Logger.new({Name = "Migration"})
        logger:Log({
            Level = "INFO",
            Message = "Data migrated",
            OperationId = self.Id,
            Data = {
                From = originalVersion,
                To = CURRENT_SCHEMA_VERSION,
                EntityType = "PlayerEntity"
            }
        })
    end
end
```

### Migration Deployment Checklist

When deploying a schema change to production:

- [ ] **Increment SchemaVersion**: Update the version constant
- [ ] **Write Migration Code**: Implement the migration function
- [ ] **Test with Old Data**: Verify migrations work with saved data from all previous versions
- [ ] **Add Logging**: Log migration operations for monitoring
- [ ] **Deploy Gradually**: Test in a staging environment first
- [ ] **Monitor Errors**: Watch for migration failures in production logs
- [ ] **Keep Rollback Plan**: Be able to revert to previous version if needed

### Common Migration Pitfalls

#### ❌ Pitfall 1: Deleting Old Migration Code
```lua
-- DON'T DO THIS
function PlayerEntity:PerformMigrations()
    -- Removed v1->v2 migration because "everyone updated"
    if self.SchemaVersion < 3 then
        self:MigrateToV3()  -- But what about players who skipped v2?
    end
end
```

#### ❌ Pitfall 2: Not Saving After Migration
```lua
-- DON'T DO THIS
function PlayerEntity:OnLoad()
    self:PerformMigrations()
    -- MISSING: self:UpdateEntity() to save migrated data
end
-- Player will re-migrate every load!
```

#### ❌ Pitfall 3: Assuming Data Exists
```lua
-- DON'T DO THIS
function PlayerEntity:MigrateToV2()
    self.MaxHealth = self.Health  -- What if Health is nil?
end

-- DO THIS
function PlayerEntity:MigrateToV2()
    self.MaxHealth = self.Health or 100  -- Safe default
end
```

---

## ⚠️ Edge Cases & Safety

### Data Inconsistency (The Racing Load)
If you attempt to load an entity while a save is currently being throttled (due to the 7-second rule), the load might return stale data. 

> [!IMPORTANT]
> The framework uses `UpdateAsync` internally for saves, which is more reliable than `SetAsync` because it handles write conflicts by running a transformation function.

**How to Handle**:
```lua
-- Check if a save is pending before loading
if entity.HasPendingChanges then
    warn("Cannot load while changes are pending")
    entity:UpdateEntity()  -- Flush pending changes first
    task.wait(0.5)
end

local success, data = persistence:Load(entity, key)
```

### Corrupted Data Recovery
If saved data becomes corrupted or invalid, implement graceful fallback:

```lua
function PlayerEntity:OnLoad()
    -- Validate loaded data
    if not self:ValidateData() then
        warn("[Recovery] Data validation failed, using defaults")
        self:ResetToDefaults()
        self:UpdateEntity()  -- Save clean data
        return
    end
end

function PlayerEntity:ValidateData()
    -- Check critical fields
    if type(self.Health) ~= "number" or self.Health < 0 then
        return false
    end
    
    if type(self.Gold) ~= "number" or self.Gold < 0 then
        return false
    end
    
    return true
end

function PlayerEntity:ResetToDefaults()
    self.Health = 100
    self.MaxHealth = 100
    self.Gold = 0
    self.SchemaVersion = CURRENT_SCHEMA_VERSION
end
```

### Handling DataStore Failures
When persistence operations fail, provide player feedback and recovery options:

```lua
local success, data, error = persistence:Load(entity, key)

if not success then
    if error:match("Throttled") then
        -- Too many requests, retry after delay
        task.wait(2)
        return persistence:Load(entity, key)
    elseif error:match("Not found") then
        -- New player, use defaults
        entity:ResetToDefaults()
        return true
    else
        -- Critical error, log and notify
        Logger:Log({
            Level = "ERROR",
            Message = "Failed to load player data",
            Data = { Error = error, PlayerId = entity.Id }
        })
        
        -- Give player temporary data or kick
        return false
    end
end
```
