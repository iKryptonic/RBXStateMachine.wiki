# API: EntityPersistence

High-level entity serialisation manager that saves and loads `BaseEntity` state to and from a `DataStoreHandler` wrapper.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `EntityPersistence.luau` (204 lines) and `PersistenceManager/init.luau` (108 lines). Method return values are tuples. Auto-save via `Persistent = true` is handled by `PersistenceManager.SaveState`, not by `EntityPersistence` itself.

---

## 🎯 Overview

`EntityPersistence` bridges the entity system and DataStore storage. It knows how to serialise an entity into a versioned JSON envelope, write it to a DataStore key, read it back, and feed the decoded data into the entity's `Deserialize` method.

In normal usage you do not call `EntityPersistence.new()` directly. The **`PersistenceManager`** (a singleton accessed via `Orchestrator.Persistence`) wraps it and exposes two convenience methods — `LoadState(entity, key)` and `SaveState(entity)` — that handle controller lifecycle, key stamping, and `_IsPersistent` context marking automatically. Use `PersistenceManager` unless you need a custom DataStore configuration that differs from the global `Settings.DataStore` values.

The **envelope** written to every key has this JSON shape:

```json
{
    "version": 1,
    "updatedAt": 1706240000,
    "data": { "...entity fields..." },
    "meta": { "...optional metadata..." }
}
```

Key composition follows the pattern `KeyPrefix:key`. The global defaults are `KeyPrefix = "Entity"` and `DataStoreName = "EntityPersistence"` (both in `Settings.DataStore`), so the default key for `"Player_123"` is `"Entity:Player_123"`.

`EntityPersistence` is **server-only**. `PersistenceManager.Initialize` returns early on the client; all `LoadState`/`SaveState` calls assert `RunService:IsServer()`.

---

## 🔧 API Reference

### `EntityPersistence.new(config)`

- **Summary**: Creates a new persistence controller bound to a specific DataStore reference and configuration.
- **Parameters**:
  - `config` (`PersistenceConfig`): Table with fields:
    - `DataStoreName` (`string`): The DataStore name to read/write.
    - `KeyPrefix` (`string?`): Prefix prepended to all keys as `prefix:key`. Empty string or `nil` = no prefix.
    - `DataStoreReference` (`any`): A `DataStore` wrapper (from `DataStoreHandler.get(...)`). Must expose `GetAsync`, `SetAsync`, `UpdateAsync`, and `RemoveAsync`.
- **Returns**: `EntityPersistence` controller instance with `Save`, `Load`, `Update`, and `Delete` methods.
- **Behavior / Edge Cases**:
  - Asserts `Initialized`, `config.DataStoreName`, and `config.DataStoreReference` via `ValidateRequest()`. Missing either will error.
  - Logs INFO on creation.
  - Calling `new(...)` before `EntityPersistence.Initialize(Util)` has been called will error.

```lua
local controller = EntityPersistence.new({
    DataStoreName = "PlayerSaves",
    KeyPrefix = "Player",
    DataStoreReference = DataStoreHandler.get("PlayerSaves"),
})
```

---

### `controller:Save(entity, key, metadata?)`

- **Summary**: Serialises the entity and writes the versioned envelope to the DataStore under the composed key.
- **Parameters**:
  - `entity` (`any`): Entity instance. Must have a `Serialize()` method.
  - `key` (`string`): The base key. Stored as `KeyPrefix:key` (e.g. `"Player:Player_123"`).
  - `metadata` (`{ [string]: any }?`): Optional data to include in the envelope's `meta` field.
- **Returns**: `(ok: boolean, err: string?)`.
- **Behavior / Edge Cases**:
  - Calls `entity:Serialize()` to obtain the data table. If `Serialize` is missing, returns `(false, "EntityMissingSerialize")` without making a DataStore call.
  - Encodes the payload with `HttpService:JSONEncode`. If encoding fails (e.g. non-serialisable value), returns `(false, "SerializeFailed")`.
  - Calls `DataStore:SetAsync(DataStoreName, composedKey, encodedPayload)`. If the DataStore call returns a falsy result, returns `(false, "DatastoreFail")`.
  - Subject to the DataStoreHandler 7-second throttle on `composedKey`. If throttled, `SetAsync` returns `(false, nil, "Throttled")`, which `Save` surfaces as `(false, "DatastoreFail")`.
  - Logs INFO on success.
- **Errors / Failure Modes**:
  - `"EntityMissingSerialize"` — entity has no `Serialize` method.
  - `"SerializeFailed"` — `JSONEncode` threw (likely a non-serialisable value in entity data).
  - `"DatastoreFail"` — DataStore write returned nil/false or was throttled.

```lua
local ok, err = controller:Save(playerEntity, "Player_123")
if not ok then
    warn("Save failed:", err)
end
```

---

### `controller:Load(entity, key)`

- **Summary**: Reads the raw DataStore value, decodes the envelope, and calls `entity:Deserialize(data)` to restore state.
- **Parameters**:
  - `entity` (`any`): Entity instance. Should have a `Deserialize(data)` method (called if present).
  - `key` (`string`): Base key (composed to `KeyPrefix:key` internally).
- **Returns**: `(ok: boolean, data: { [string]: any }?, err: string?)`.
- **Behavior / Edge Cases**:
  - Returns `(true, nil, nil)` when the key does not exist in the DataStore (first-time player). This is not an error.
  - Wraps `decodePayload` in `pcall`. If decoding fails (malformed JSON), returns `(false, nil, "DecodeFailed: <detail>")`.
  - If the raw value is already a table (not a JSON string), treats it as pre-decoded and skips `JSONDecode`.
  - After decoding, calls `entity:Deserialize(data)` if the method exists. This is where migration logic lives.
  - Logs INFO on success.
- **Errors / Failure Modes**:
  - `"DecodeFailed: <reason>"` — envelope was not valid JSON or decoding raised an error.

```lua
local ok, data, err = controller:Load(playerEntity, "Player_123")
if not ok then
    warn("Load failed:", err)
elseif data == nil then
    print("No save found — using defaults")
end
```

---

### `controller:Update(key, mutateFn)`

- **Summary**: Performs a transactional read-modify-write on the envelope's `data` field without loading the full entity.
- **Parameters**:
  - `key` (`string`): Base key.
  - `mutateFn` (`(data: { [string]: any }) -> { [string]: any }`): Receives the current decoded `data` table (or `{}` if key is empty); must return the new data table to write back.
- **Returns**: `(ok: boolean, err: string?)`.
- **Behavior / Edge Cases**:
  - Internally calls `DataStore:UpdateAsync(...)`, which is atomic on the DataStore level.
  - The Roblox transform function decodes the old value, calls `mutateFn`, and re-encodes the result inside the envelope (preserving the `meta` field).
  - `mutateFn` may be called multiple times on contention — keep it pure.
  - Returns `(false, "DatastoreFail")` if `UpdateAsync` returns `nil`.
  - Subject to the 7-second throttle on the composed key.

```lua
local ok, err = controller:Update("Player_123", function(data)
    data.totalPlaytime = (data.totalPlaytime or 0) + sessionSeconds
    return data
end)
```

---

### `controller:Delete(key)`

- **Summary**: Removes the key from the DataStore.
- **Parameters**:
  - `key` (`string`): Base key.
- **Returns**: `(ok: boolean, err: string?)`.
- **Behavior / Edge Cases**:
  - Calls `DataStore:RemoveAsync(DataStoreName, composedKey)`.
  - Logs INFO on deletion.
  - Always returns `(true, nil)` in the current implementation (even if the key did not exist).

```lua
local ok, err = controller:Delete("Player_123")
```

---

## 📋 Method Inventory

### `EntityPersistence` (static)

| Method | Signature | Returns | Notes |
| :--- | :--- | :--- | :--- |
| `Initialize` | `(Util) -> ()` | `()` | Framework internal; creates Logger |
| `new` | `(config: PersistenceConfig) -> EntityPersistence` | Controller | Validates config; asserts DataStoreReference present |

### Controller Instance Methods

| Method | Signature | Returns | Error Codes |
| :--- | :--- | :--- | :--- |
| `Save` | `(entity, key, metadata?) -> (boolean, string?)` | Tuple | `EntityMissingSerialize`, `SerializeFailed`, `DatastoreFail` |
| `Load` | `(entity, key) -> (boolean, {...}?, string?)` | Tuple | `DecodeFailed: <detail>` |
| `Update` | `(key, mutateFn) -> (boolean, string?)` | Tuple | `DatastoreFail` |
| `Delete` | `(key) -> (boolean, string?)` | Tuple | — (always `true` currently) |

### `PersistenceManager` (singleton convenience wrapper)

| Method | Signature | Notes |
| :--- | :--- | :--- |
| `LoadState` | `(entity, key) -> ()` | Sets `_IsPersistent` + `_PersistenceKey`; calls `Load` |
| `SaveState` | `(entity) -> ()` | Reads `_IsPersistent` from context; calls `Save` if set |

---

## 🏗️ Architecture Notes

### Envelope Schema (every field)

| Field | Type | Description |
| :--- | :--- | :--- |
| `version` | `number` | Always `1` in the current implementation. Reserved for future migration dispatch. |
| `updatedAt` | `number` | Unix timestamp (`os.time()`) at the moment of write. |
| `data` | `table` | The entity's serialised properties — whatever `entity:Serialize()` returns. |
| `meta` | `table` | Caller-supplied metadata passed to `Save(..., metadata)`. Defaults to `{}`. |

### Key Composition

`makeKey(prefix, key)` concatenates as `prefix .. ":" .. key`. If `prefix` is empty or `nil`, the raw `key` is used without modification. The global settings defaults (`KeyPrefix = "Entity"`) mean a call with `key = "Player_123"` writes to DataStore key `"Entity:Player_123"`.

### Lazy Controller in PersistenceManager

`PersistenceManager` does not create the `EntityPersistence` controller at `Initialize` time. Instead, `GetController()` defers creation to the first `LoadState` or `SaveState` call, at which point it retrieves the `DataStoreSystem` entity from the Registry and uses it as `DataStoreReference`. This avoids a dependency cycle during startup. If `DataStoreSystem` is not registered, operations log a WARN and become no-ops.

---

## 🚀 Examples

### Example 1: Explicit Save on Player Leaving

```lua
-- Server Script
game.Players.PlayerRemoving:Connect(function(player)
    local entity = Orchestrator.GetEntity("Player_" .. player.UserId)
    if not entity then return end

    local ok, err = controller:Save(entity, "Player_" .. player.UserId)
    if not ok then
        warn(string.format("[PlayerSave] Failed for %s: %s", player.Name, tostring(err)))
    end
end)
```

### Example 2: Auto-Save via `Persistent = true`

When you create an entity with `Persistent = true` in `Orchestrator.CreateEntity`, the framework calls `PersistenceManager.LoadState` at creation and `PersistenceManager.SaveState` on each committed entity update automatically. You don't call `Save`/`Load` manually:

```lua
-- Entity module definition (in the Entities/ folder)
local PlayerEntity = {
    Schema = {
        Coins   = { Type = "number", Default = 0,    Persist = true, Replicate = true },
        Level   = { Type = "number", Default = 1,    Persist = true, Replicate = true },
        Session = { Type = "string", Default = "",   Persist = false, Replicate = false },
    }
}

-- Creating the entity (Server Script)
Orchestrator.CreateEntity({
    Name        = "PlayerEntity",
    EntityId    = "Player_" .. player.UserId,
    Persistent  = true,   -- triggers LoadState on creation, SaveState on commit
    Context     = { Instance = player },
})
```

> [!NOTE]
> Only schema fields with `Persist = true` are included in the serialised output. Fields with `Persist = false` (like `Session` above) are never written to the DataStore.

### Example 3: Batch Update Across Many Keys

Use `Update` to patch stored data without loading entities into memory — ideal for data migrations or backend corrections:

```lua
-- Script run from a standalone server (not during normal gameplay)
local controller = EntityPersistence.new({
    DataStoreName    = "PlayerSaves",
    KeyPrefix        = "Player",
    DataStoreReference = DataStoreHandler.get("PlayerSaves"),
})

local playerIds = { "12345", "67890", "11111" } -- batch of player IDs

for _, id in ipairs(playerIds) do
    local ok, err = controller:Update(id, function(data)
        -- Fix a negative-coins bug
        if type(data.Coins) == "number" and data.Coins < 0 then
            data.Coins = 0
        end
        return data
    end)

    if not ok then
        warn("Patch failed for", id, ":", err)
    end

    task.wait(8) -- respect the 7-second throttle per key
end
```

### Example 4: Load with Migration in Deserialize Override

Override `Deserialize` in an entity subclass to handle schema changes between game versions. The `version` field in the envelope is available via the `meta` field in Load, but migration logic is typically driven by inspecting the `data` shape itself:

```lua
-- In WarriorEntity.luau
local WarriorEntity = BaseEntity:Extend({
    Name = "WarriorEntity",
    Schema = {
        Experience = { Type = "number", Default = 0, Persist = true },
        -- 'Level' was removed in v2; renamed to 'Experience'
    }
})

function WarriorEntity:Deserialize(data)
    -- v1 → v2 migration: rename 'Level' to 'Experience'
    if data.Level ~= nil and data.Experience == nil then
        data.Experience = data.Level * 1000
        data.Level = nil
    end

    -- Delegate to base implementation to apply validated fields
    self.Super:Deserialize(data)
end
```

> [!TIP]
> See [Versioning](Versioning) for a full treatment of chained migrations (v1 → v2 → v3) and the migration matrix for add/remove/rename/type-change operations.

---

## ✅ Best Use Cases

- **Player join / leave persistence**: Load on `PlayerAdded`, save on `PlayerRemoving`. The 7-second throttle prevents accidental duplicate writes.
- **Auto-save with `Persistent = true`**: Let the framework handle save timing. No explicit calls needed.
- **Versioned data migrations**: Override `Deserialize` to transform legacy data shapes before they are applied to the entity proxy.
- **Explicit metadata**: Pass a `metadata` table to `Save` to store auxiliary information (last login, client version, server ID) alongside entity data.

## 💡 Suggested Use Cases

- **Selective saves**: Call `Save` only on the subset of entities that actually changed during a session, rather than saving all persistent entities on shutdown.
- **Corruption recovery**: On a `"DecodeFailed"` error from `Load`, log the raw DataStore value and fall back to defaults rather than blocking the player.
- **Admin batch corrections**: Use `Update` in a one-off server script to patch bad data across many player saves without requiring players to log in.

## ❌ Poor Use Cases / Anti-Patterns

- **Calling `Save` after every property change**: Each `Save` goes through `SetAsync`, which is throttled at 7 seconds per key. Saving on every `UpdateEntity` commit will hit the throttle immediately. Use `Persistent = true` auto-save or save only on session boundaries.
- **Running on the client**: `PersistenceManager` asserts `RunService:IsServer()`. Client-side persistence calls will error. Use server-authoritative save/load only.
- **Saving non-persistent entities**: Entities without `Persist = true` schema fields will serialize an empty `data` table. Calling `Save` on them wastes a DataStore write.
- **Treating `(true, nil)` from `Load` as an error**: A `nil` data return from `Load` means the key doesn't exist yet (new player). This is expected and correct — do not warn or retry.

---

## ⚠️ Common Pitfalls

1. **Missing `DataStoreReference`**: `EntityPersistence.new` asserts `config.DataStoreReference`. Passing only `DataStoreName` and `KeyPrefix` without the reference will error. When using `PersistenceManager`, this is handled for you via the lazy-loaded `DataStoreSystem` entity.

2. **Throttle cascades from `Save`**: `Save` calls `SetAsync` internally. If you call `Save` and then `Update` on the same key within 7 seconds, `Update` will return `(false, "DatastoreFail")` due to the throttle. Space out writes or batch changes into a single `Update`.

3. **`Deserialize` not called on new entities**: `Load` only calls `entity:Deserialize(data)` when `raw ~= nil`. For brand-new players (no save), `Deserialize` is never called, so entity defaults must be set in the schema `Default` fields, not in `Deserialize`.

4. **`meta` is not the envelope version**: The `meta` field in the envelope stores whatever you pass as `metadata` to `Save`. The `version` field (always `1`) is a separate envelope-level field. Do not conflate the two when writing migration logic.

5. **`Delete` always returns `(true, nil)`**: The current implementation doesn't surface `RemoveAsync` errors. Do not rely on the return value of `Delete` to confirm the key was actually removed.

---

## 🔗 See Also

- [API: DataStoreHandler](API-DataStoreHandler) — the underlying `DataStore` wrapper used as `DataStoreReference`
- [Versioning](Versioning) — envelope schema details, migration patterns, `Deserialize` override recipes
- [API: BaseEntity](API-BaseEntity) — `Serialize`, `Deserialize`, and `Persist` schema flag documentation
- [API: Settings](API-Settings) — `DataStore.DataStoreName`, `DataStore.KeyPrefix`, `DataStore.PersistenceEnabled`
