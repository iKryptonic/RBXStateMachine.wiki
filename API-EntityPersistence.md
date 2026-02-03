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

### 2. Deserializing (Preparing to Load)
When you call `persistence:Load(entity)`, the framework:
1.  Fetches the data from the DataStore.
2.  Validates that the saved keys still exist in the current Entity Schema.
3.  Injects the values into the entity's `Data` table.
4.  Triggers `entity:ApplyChanges()` locally to sync the visuals with the loaded state.

---

## 🔧 Core Methods

### `Save(entity, key, metadata)`
Saves the entity's persistent fields to the configured DataStore.
*   **entity**: The BaseEntity instance.
*   **key**: The unique DataStore key (e.g., `Player_12345`).
*   **metadata**: (Optional) Additional data to save alongside the properties (e.g., `MapName`).

### `Load(entity, key)`
Loads data from the store and applies it to the entity.
*   **Returns**: `(ok, data, error)`. If `ok` is true, the entity has already been updated.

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

## ⚠️ Edge Cases & Safety

### Data Inconsistency (The Racing Load)
If you attempt to load an entity while a save is currently being throttled (due to the 7-second rule), the load might return stale data. 
> [!IMPORTANT]
> The framework uses `UpdateAsync` internally for saves, which is more reliable than `SetAsync` because it handles write conflicts by running a transformation function.

### Schema Changes
If you remove a property from your Registry but old data still exists in the DataStore:
1.  The `Load` process will see the data.
2.  It will check the current Schema.
3.  It will **drop** the old data and log a warning.
This ensures your live code never crashes due to "Legacy Data" from old versions of your game.
