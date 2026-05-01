# Persistence Versions & Migrations

How to evolve entity schemas over time without losing saved player data.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Envelope format is defined in `EntityPersistence.luau` (`encodePayload`/`decodePayload`). The `version` field in the envelope is always `1` in the current implementation and is not auto-incremented by the framework — it is a reserved field for your migration dispatch logic. You are responsible for bumping and checking it inside your `Deserialize` override.

---

## 🎯 Overview

Every time you call `EntityPersistence:Save(entity, key)`, the entity's serialised data is wrapped in a versioned envelope before being written to the DataStore. When you call `Load`, the envelope is decoded and its `data` field is passed to `entity:Deserialize(data)`. This decoding step is your primary migration hook.

Schema changes fall into two categories:

- **Non-breaking** (adding new optional fields, widening types): the default-value strategy handles these with zero code.
- **Breaking** (renaming fields, changing types, removing required fields, restructuring tables): these require explicit transform logic in `Deserialize`.

The framework never runs migrations automatically. You are responsible for writing and versioning that logic. The payoff is full control: a single `Deserialize` override can handle every historical schema version ever shipped.

---

## 📦 The Persistence Envelope

Every DataStore key written by `EntityPersistence:Save` contains a JSON object with this exact structure:

```json
{
    "version": 1,
    "updatedAt": 1706240000,
    "data": { "...entity fields..." },
    "meta": { "...caller-supplied metadata..." }
}
```

### Field Reference

| Field | Type | Set By | Description |
| :--- | :--- | :--- | :--- |
| `version` | `number` | `encodePayload` (always `1`) | Reserved migration discriminator. The framework always writes `1`. You can overwrite this inside your own `Serialize`/migration logic if you want version-aware envelopes, but nothing in the framework reads it for dispatch. |
| `updatedAt` | `number` | `encodePayload` (always `os.time()`) | Unix timestamp of the write. Useful for diagnosing stale saves or calculating time-since-last-login. |
| `data` | `table` | `entity:Serialize()` return value | The entity's persisted property values. Only schema fields with `Persist = true` are included. |
| `meta` | `table` | `metadata` arg to `Save(entity, key, metadata)` | Arbitrary caller-supplied data. Defaults to `{}`. Preserved across `Update(...)` calls. |

> [!NOTE]
> `Load` extracts `decoded.data` and passes it to `Deserialize`. The `meta` and `version` fields are available as the second return value of `decodePayload` internally, but are not forwarded to `Deserialize`. If you need to migrate based on `version`, embed it inside `data` in your `Serialize` override.

---

## 📚 Concepts / Patterns

### Pattern 1: Default-Value Strategy (Non-breaking Additions)

When you add a new field to a schema that has never existed in any saved data, define its `Default` in the schema. If `Deserialize` encounters saved data that doesn't contain the field, the schema default is used:

```lua
local PlayerEntity = BaseEntity:Extend({
    Schema = {
        Coins       = { Type = "number", Default = 0,   Persist = true },
        Level       = { Type = "number", Default = 1,   Persist = true },
        -- New field added in v1.5 — older saves simply won't have it
        Prestige    = { Type = "number", Default = 0,   Persist = true },
    }
})
-- No Deserialize override needed; 'Prestige' defaults to 0 for existing players.
```

**When to use**: Any time you add a new field that existing players can safely start at its default value.

**When NOT to use**: When the new field must be derived from existing saved data (e.g. computing `Experience` from an existing `Level`). That requires explicit migration logic.

---

### Pattern 2: Field Rename Migration

The most common breaking change: a field is renamed. Old saves contain the old name; new code expects the new name.

```lua
-- Schema: 'Level' renamed to 'Experience' in game version 2.0
local WarriorEntity = BaseEntity:Extend({
    Schema = {
        Experience = { Type = "number", Default = 0, Persist = true },
        -- 'Level' is removed from schema
    }
})

function WarriorEntity:Deserialize(data)
    -- v1 → v2: rename Level → Experience (1 Level = 1000 XP)
    if data.Level ~= nil and data.Experience == nil then
        data.Experience = data.Level * 1000
        data.Level = nil
    end

    self.Super:Deserialize(data)
end
```

> [!CAUTION]
> Do not remove `data.Level` before confirming `data.Experience` is absent. If a player saved after the migration already ran, `data.Experience` is populated and `data.Level` is nil — the guard `data.Level ~= nil` prevents double-conversion.

---

### Pattern 3: Adding a New Field With a Computed Default

When a new field must be seeded from other saved data (not from a static default):

```lua
-- New field 'Rank' must be computed from saved 'Wins' on first load
function PlayerEntity:Deserialize(data)
    -- Seed Rank from Wins if Rank is absent
    if data.Rank == nil and data.Wins ~= nil then
        if data.Wins >= 100 then
            data.Rank = "Gold"
        elseif data.Wins >= 10 then
            data.Rank = "Silver"
        else
            data.Rank = "Bronze"
        end
    end

    self.Super:Deserialize(data)
end
```

---

### Pattern 4: Type Change

Changing a field from one type to another is always a breaking change. The framework's schema validator will reject the old type if it doesn't match the new schema definition.

```lua
-- 'Inventory' changed from string (comma-separated IDs) to table (array of IDs)
function PlayerEntity:Deserialize(data)
    if type(data.Inventory) == "string" then
        -- Convert legacy "sword,shield,potion" to { "sword", "shield", "potion" }
        local items = {}
        for item in data.Inventory:gmatch("[^,]+") do
            table.insert(items, item)
        end
        data.Inventory = items
    end

    self.Super:Deserialize(data)
end
```

> [!WARNING]
> If you deploy a type change without a `Deserialize` migration and an existing player loads, `Deserialize` will attempt to write the old-type value into a new-type property. The schema validator will reject it, leaving the field at its schema default. The old data is **silently discarded**. Always write the migration first.

---

### Pattern 5: Field Removal

When removing a field from the schema, the framework **automatically drops** unknown fields during `Deserialize` (properties not present in the current schema are not applied to the proxy). The field remains in the raw DataStore value until the player's data is next saved with `Save`.

```lua
-- 'OldBadgeId' is removed from schema in v3.
-- No Deserialize override needed — the framework discards it on load.
-- The field will be absent from the envelope on next Save.
```

> [!CAUTION]
> The data is not physically removed from the DataStore until the next successful `Save`. If you accidentally remove a field and need to recover it, add it back to the schema immediately. The raw value is still in the DataStore.

---

### Pattern 6: Chained Migration (v1 → v2 → v3)

When a schema has gone through multiple breaking changes, chain migrations sequentially in a single `Deserialize`:

```lua
-- Game version history:
--   v1: { Level, Mana, Stamina }
--   v2: { Experience, Mana, Stamina }  (Level → Experience)
--   v3: { Experience, Energy }         (Mana + Stamina merged into Energy)

function PlayerEntity:Deserialize(data)
    -- v1 → v2: rename Level to Experience
    if data.Level ~= nil and data.Experience == nil then
        data.Experience = data.Level * 1000
        data.Level = nil
    end

    -- v2 → v3: merge Mana + Stamina into Energy
    if (data.Mana ~= nil or data.Stamina ~= nil) and data.Energy == nil then
        local mana    = data.Mana    or 0
        local stamina = data.Stamina or 0
        data.Energy   = math.floor((mana + stamina) / 2)
        data.Mana     = nil
        data.Stamina  = nil
    end

    self.Super:Deserialize(data)
end
```

The key principle: each migration block is guarded by conditions that check for the *source* fields and the *absence* of the *target* fields. This makes the migrations **idempotent** — running them on already-migrated data is a no-op.

---

### Pattern 7: Embedded Version Discriminator

If you want to dispatch migrations based on an explicit version number rather than field-presence heuristics, embed `_schemaVersion` in `data` via a `Serialize` override:

```lua
function PlayerEntity:Serialize()
    local data = self.Super:Serialize()
    data._schemaVersion = 3  -- current schema version
    return data
end

function PlayerEntity:Deserialize(data)
    local v = data._schemaVersion or 1  -- assume v1 if absent (legacy save)

    if v < 2 then
        -- v1 → v2 migrations
        if data.Level ~= nil then
            data.Experience = data.Level * 1000
            data.Level = nil
        end
    end

    if v < 3 then
        -- v2 → v3 migrations
        if data.Mana ~= nil or data.Stamina ~= nil then
            data.Energy = math.floor(((data.Mana or 0) + (data.Stamina or 0)) / 2)
            data.Mana, data.Stamina = nil, nil
        end
    end

    data._schemaVersion = nil  -- don't expose as a schema property
    self.Super:Deserialize(data)
end
```

---

### Pattern 8: Global Patch via `Update()`

Use `EntityPersistence:Update(key, mutateFn)` to patch stored data for players who are not currently logged in — without needing to load an entity into memory. Useful for fixing a data bug across your entire playerbase.

```lua
-- Standalone server Script: fix negative-coin balances
local controller = EntityPersistence.new({
    DataStoreName    = "PlayerSaves",
    KeyPrefix        = "Player",
    DataStoreReference = DataStoreHandler.get("PlayerSaves"),
})

local affectedPlayers = { "12345", "67890", "11111", "99999" }

for _, userId in ipairs(affectedPlayers) do
    local ok, err = controller:Update(userId, function(data)
        if type(data.Coins) == "number" and data.Coins < 0 then
            data.Coins = 0
        end
        return data
    end)

    if not ok then
        warn("Patch failed for Player_" .. userId .. ":", err)
    end

    task.wait(8) -- respect the 7-second write throttle per key
end

print("Patch complete")
```

> [!TIP]
> `Update` uses `UpdateAsync` internally, which is atomic. The `mutateFn` may be called multiple times on contention — ensure it is pure and deterministic.

---

## 📊 Schema Change Matrix

| Change Type | Strategy | `Deserialize` override? | Data at risk? |
| :--- | :--- | :--- | :--- |
| Add new field, static default | Schema `Default` field | ❌ No | No |
| Add new field, computed default | `Deserialize` migration | ✅ Yes | No |
| Rename field | `Deserialize` migration | ✅ Yes | Yes if skipped |
| Remove field | None (framework drops it) | ❌ No (optional cleanup) | Until next `Save` |
| Change type | `Deserialize` migration | ✅ Yes | Yes if skipped |
| Restructure nested table | `Deserialize` migration | ✅ Yes | Yes if skipped |
| Split one field into many | `Deserialize` migration | ✅ Yes | Yes if skipped |
| Merge many fields into one | `Deserialize` migration | ✅ Yes | Yes if skipped |

---

## ✅ Best Practices

- **Use `_schemaVersion` if your schema evolves rapidly.** Embedding an explicit version number in serialised data makes migration dispatch unambiguous and avoids heuristic field-presence checks becoming tangled over many game versions.
- **Write migrations before deploying schema changes.** Deploy the updated entity module (with the new schema + migration in `Deserialize`) before any code that writes the new schema. This ensures `Load` can always handle both old and new data shapes.
- **Test migrations with synthetic `data` tables.** In a unit test, construct a fake `data` table representing a v1 save and call `entity:Deserialize(data)` directly. Assert that the resulting entity state matches your expectations — no DataStore required.
- **Preserve `meta` across `Update` calls.** `EntityPersistence:Update` re-encodes the envelope and preserves the existing `meta` field. Never overwrite `meta` inside a `mutateFn` unless you explicitly intend to.
- **Document your `_schemaVersion` history.** Keep a comment block above `Serialize`/`Deserialize` listing what changed at each version bump.

## ❌ Anti-Patterns

- **Deploying a type change without a `Deserialize` migration.** Old-type values will be silently discarded by the schema validator on load. Players lose data. Always write the transform first.
- **Bumping `version` in the envelope via `encodePayload` — the framework ignores it.** The envelope `version` field is always written as `1` by the framework. Use `_schemaVersion` embedded in `data` if you need version dispatch.
- **Writing to `data.Level = nil` before confirming it exists.** Setting a non-existent field to `nil` in Lua is harmless, but setting it after already setting `data.Experience` means you can't guard correctly on the second migration pass.
- **Running a `for ... Update` loop without `task.wait(8)` between iterations.** `Update` calls `UpdateAsync`, which is throttled at 7 seconds per key. Without the delay, subsequent keys on the same DataStore partition may hit budget limits.
- **Nesting migrations inside `if v == 1 then ... elseif v == 2 then ... end` without chaining.** A player who skipped from v1 to v3 (never logged in during v2) won't pass the `v == 2` branch. Use `v < 2`, `v < 3` chains so all intermediate migrations fire.

---

## 🚨 Common Mistakes

1. **`version` field in envelope vs `_schemaVersion` in data** — The envelope `version` (always `1`) and a user-defined `_schemaVersion` embedded in `data` are different things. The framework never auto-increments the envelope `version`. If you read `data.version` expecting a migration discriminator, you'll always get `nil` (it's one level up in the envelope, not in `data`). Put your version number inside `data` explicitly.

2. **Migration fires twice** — A migration that isn't guarded by an absence check (e.g. `if data.Level ~= nil and data.Experience == nil`) will convert the same value twice if a player saves mid-session (first `Load` converts it, then a later `Load` after a crash-save tries again). Always guard by checking the *target* field is absent.

3. **Missing `self.Super:Deserialize(data)`** — Overriding `Deserialize` without calling the base implementation means schema validation and property assignment never happen. The entity loads empty even though the data is correct. Always end your override with `self.Super:Deserialize(data)`.

4. **Removing a schema field and reusing its name for a different type** — If you had `Level: number` in v1, removed it in v2, and add `Level: string` in v3, old saves that still contain `Level` (a number) will fail the type check in v3's schema validator. Treat removed field names as permanently retired until all saves have been written at the new schema version.

5. **Patching live players with `Update`** — `EntityPersistence:Update` calls `UpdateAsync` on the DataStore. If a player is online and their save is being actively written by the server via `SaveState`, there is a race condition. Run batch patch scripts during a maintenance window or limit them to known-offline player IDs.

6. **No `task.wait` between `Update` calls in a batch** — `UpdateAsync` is subject to the same 7-second per-key throttle as `SetAsync`. In a batch loop, add `task.wait(8)` between each key, or group keys from different players (each key has its own throttle window).

---

## 🔗 See Also

- [API: EntityPersistence](API-EntityPersistence) — `Save`, `Load`, `Update`, `Delete` method reference and envelope schema
- [API: DataStoreHandler](API-DataStoreHandler) — low-level DataStore wrapper, throttle, and retry configuration
- [API: BaseEntity](API-BaseEntity) — `Serialize`, `Deserialize`, and `Persist` schema flag
- [API: Settings](API-Settings) — `DataStore.DataStoreName`, `DataStore.KeyPrefix`, `DataStore.PersistenceEnabled`
- [FAQ](FAQ) — common persistence questions
