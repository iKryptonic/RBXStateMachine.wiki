# API: DataStoreHandler

A safe `DataStoreService` wrapper that adds a 7-second write throttle, optional exponential-backoff retry, and a read-side TTL cache.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `Types.luau` (`DataStore` and `DataStoreHandler` types) and `Settings.luau` (DataStore section). The concrete implementation lives in the `DataStoreSystem` entity, which exposes these types as its public surface. Retry behavior is opt-in; nothing retries unless you call `EnableRetry(true)`.

---

## 🎯 Overview

`DataStoreHandler` is the low-level DataStore facade used throughout RBXStateMachine. You obtain a `DataStoreWrapper` (`DataStore` type) by calling `DataStoreHandler.get(name, scope?, ordered?)`. All reads and writes go through this wrapper, which enforces two key protections:

**7-second write throttle**: `SetAsync`, `UpdateAsync`, `IncrementAsync`, and `RemoveAsync` on the same key within 7 seconds of the last write return `(false, nil, "Throttled")` immediately, without making a DataStore call. This keeps the game within Roblox's per-key rate limits without your code needing to track timing.

**Optional retry / exponential backoff**: Disabled by default. When enabled via `EnableRetry(true)` and configured via `SetRetryConfig(...)`, transient DataStore errors are retried automatically with jitter. Useful for high-traffic keys or keys expected to hit the global request budget occasionally.

`DataStoreHandler` sits below [EntityPersistence](API-EntityPersistence): `EntityPersistence` serialises entity state and calls the wrapper; `DataStoreHandler` handles the raw DataStore mechanics. You should use `EntityPersistence` for entity save/load workflows. Reach for `DataStoreHandler` directly only for custom DataStore access outside the entity system — for example, a leaderboard, a global config store, or a migration script.

> [!NOTE]
> All wrapper data methods return a three-value tuple: `(ok: boolean, value: any, err: string?)`. Always check `ok` before using `value`.

---

## 🔧 API Reference

### `DataStoreHandler.get(databaseName, scope?, ordered?)`

- **Summary**: Returns (or creates) a `DataStoreWrapper` for the named store.
- **Layer**: Server only. `DataStoreService` is not accessible on the client.
- **Parameters**:
  - `databaseName` (`string`): The DataStore name as it appears in Roblox Studio.
  - `scope` (`string?`): Optional DataStore scope. Defaults to global scope when `nil`.
  - `ordered` (`boolean?`): When `true`, returns an `OrderedDataStore` wrapper that additionally exposes `GetSortedAsync`. Defaults to `false`.
- **Returns**: `DataStore` wrapper instance.
- **Behavior / Edge Cases**:
  - Calling `get` with the same `databaseName` + `scope` + `ordered` combination repeatedly returns a cached wrapper (the same instance).
  - The wrapper's `CachingTime` and `RetryConfig` properties are per-instance. Two calls to `get("MyStore")` return the same instance, so `SetCachingTime` on one affects the other.

```lua
local db = DataStoreHandler.get("PlayerData")
local orderedDb = DataStoreHandler.get("Leaderboard", nil, true)
```

---

### `DataStoreHandler.ResetAccessCount()`

- **Summary**: Resets the internal write-access counter used for rate-limit telemetry.
- **Layer**: Server only.
- **Returns**: `()`.
- **Behavior / Edge Cases**:
  - Called automatically on a `ResetDataStoreAccessCountIntervalInSeconds`-second interval (default: 60 seconds, from `Settings.DataStore.ResetAccessCountIntervalInSeconds`).
  - You generally do not need to call this manually.

---

### `DataStore:GetAsync(key)`

- **Summary**: Reads a value from the DataStore. Returns the cached value if within the TTL.
- **Parameters**:
  - `key` (`string`): DataStore key to read.
- **Returns**: `(ok: boolean, value: any, err: string?)`.
- **Behavior / Edge Cases**:
  - When `CachingTime > 0` and the key was read within the last `CachingTime` seconds, returns the cached value without a DataStore call.
  - Returns `(true, nil, nil)` when the key does not exist.
  - Returns `(false, nil, errMessage)` on DataStore failure.
- **Errors / Failure Modes**:
  - With retry enabled and all retries exhausted, returns `(false, nil, lastErrorMessage)`.

```lua
local ok, value, err = db:GetAsync("Player_123")
if not ok then
    warn("Read failed:", err)
end
```

---

### `DataStore:SetAsync(key, value)`

- **Summary**: Writes a value. Enforces the 7-second same-key throttle.
- **Parameters**:
  - `key` (`string`): DataStore key to write.
  - `value` (`any`): Value to store. Must be JSON-serialisable.
- **Returns**: `(ok: boolean, nil, err: string?)`.
- **Behavior / Edge Cases**:
  - If a write to `key` occurred within the last 7 seconds, returns `(false, nil, "Throttled")` immediately.
  - On success, resets the throttle timer for `key`.
  - Does **not** update the read cache; a subsequent `GetAsync` will fetch from DataStore (or return stale cache if still within TTL).
- **Errors / Failure Modes**:
  - `(false, nil, "Throttled")` — too soon after last write.
  - `(false, nil, errMessage)` — DataStore call failed.

```lua
local ok, _, err = db:SetAsync("Player_123", { coins = 500 })
if not ok then
    if err == "Throttled" then
        -- Back off and retry later; do not call SetAsync again immediately
    else
        warn("Write failed:", err)
    end
end
```

---

### `DataStore:UpdateAsync(key, transformFunction)`

- **Summary**: Transactional read-modify-write. Enforces the 7-second throttle.
- **Parameters**:
  - `key` (`string`): DataStore key.
  - `transformFunction` (`(any) -> any`): Receives current value (or `nil` if key absent); must return the new value to write. Return `nil` to abort the update.
- **Returns**: `(ok: boolean, value: any, err: string?)` — `value` is the result returned by `transformFunction` after commit.
- **Behavior / Edge Cases**:
  - Roblox may invoke `transformFunction` multiple times on contention; keep it pure (no side effects).
  - Subject to the same 7-second throttle as `SetAsync`. Returns `(false, nil, "Throttled")` if the key was recently written.
  - Return `nil` from `transformFunction` to leave the DataStore unchanged (Roblox native behaviour).

```lua
local ok, newValue, err = db:UpdateAsync("Player_123", function(old)
    old = old or { coins = 0 }
    old.coins += 100
    return old
end)
```

---

### `DataStore:IncrementAsync(key, delta)`

- **Summary**: Atomically increments a numeric value. Enforces the 7-second throttle.
- **Parameters**:
  - `key` (`string`): DataStore key.
  - `delta` (`number`): Amount to add (may be negative).
- **Returns**: `(ok: boolean, number?, err: string?)` — new value after increment.
- **Behavior / Edge Cases**:
  - Subject to the 7-second throttle. Returns `(false, nil, "Throttled")` if key was recently written.
  - Only valid on regular (non-Ordered) DataStores.

```lua
local ok, newCount, err = db:IncrementAsync("TotalLogins", 1)
```

---

### `DataStore:RemoveAsync(key)`

- **Summary**: Deletes a key. Enforces the 7-second throttle.
- **Parameters**:
  - `key` (`string`): DataStore key to delete.
- **Returns**: `(ok: boolean, value: any, err: string?)` — `value` is the value that was removed (Roblox native behaviour).
- **Behavior / Edge Cases**:
  - Subject to the 7-second throttle.

```lua
local ok, removed, err = db:RemoveAsync("Player_123")
```

---

### `DataStore:GetSortedAsync(ascending, pagesize, minValue?, maxValue?)`

- **Summary**: Reads a sorted page from an `OrderedDataStore`. Only available when `ordered = true` was passed to `get(...)`.
- **Parameters**:
  - `ascending` (`boolean`): `true` = lowest-first; `false` = highest-first.
  - `pagesize` (`number`): Entries per page.
  - `minValue` (`number?`): Inclusive lower bound filter.
  - `maxValue` (`number?`): Inclusive upper bound filter.
- **Returns**: `(ok: boolean, DataStorePages?, err: string?)`.
- **Behavior / Edge Cases**:
  - Returns `nil` (and a runtime error at call time) if called on a non-ordered wrapper.
  - Use `DataStorePages:GetCurrentPage()` to iterate returned entries.

```lua
local lb = DataStoreHandler.get("Leaderboard", nil, true)
local ok, pages, err = lb:GetSortedAsync(false, 10) -- top-10
if ok then
    for _, entry in ipairs(pages:GetCurrentPage()) do
        print(entry.key, entry.value)
    end
end
```

---

### `DataStore:SetRetryConfig(config)`

- **Summary**: Configures the retry behaviour for this wrapper instance.
- **Parameters**:
  - `config` (`RetryConfig?`): `{ enabled: boolean?, retries: number?, baseDelay: number?, jitter: number? }`.
    - `enabled`: Whether to retry on transient failures.
    - `retries`: Number of additional attempts (e.g. `3` means 1 initial + 3 retries).
    - `baseDelay`: Base wait time in seconds between retries.
    - `jitter`: Random variance added to `baseDelay` to prevent thundering-herd.
- **Returns**: `()`.

```lua
db:SetRetryConfig({ enabled = true, retries = 3, baseDelay = 0.5, jitter = 0.25 })
```

---

### `DataStore:EnableRetry(enabled)`

- **Summary**: Toggle-style shorthand to enable or disable retry without a full config object.
- **Parameters**:
  - `enabled` (`boolean`): `true` to enable retry; `false` to disable.
- **Returns**: `()`.

```lua
db:EnableRetry(true)
```

---

### `DataStore:SetCachingTime(seconds)`

- **Summary**: Sets the TTL (in seconds) for the read-side cache on this wrapper.
- **Parameters**:
  - `seconds` (`number`): `0` disables caching; any positive value caches `GetAsync` results for that duration.
- **Returns**: `()`.
- **Behavior / Edge Cases**:
  - Cache is per-wrapper-instance and per-key.
  - Stale cache will be served until the TTL expires, even if another server wrote a newer value.

```lua
db:SetCachingTime(30) -- cache reads for 30 seconds
```

---

### `DataStore:GetDBName()`

- **Summary**: Returns the `databaseName` string this wrapper was created with.
- **Returns**: `string`.

```lua
print(db:GetDBName()) -- "PlayerData"
```

---

## 📋 Method Inventory

| Method | Signature | Returns | Notes |
| :--- | :--- | :--- | :--- |
| `get` | `(name: string, scope?: string, ordered?: boolean) -> DataStore` | `DataStore` | Cached per name+scope+ordered combo |
| `ResetAccessCount` | `() -> ()` | `()` | Called automatically; rarely needed manually |
| `GetAsync` | `(key: string) -> (boolean, any, string?)` | Tuple | Reads cache first if TTL set |
| `SetAsync` | `(key: string, value: any) -> (boolean, nil, string?)` | Tuple | 7-second throttle per key |
| `UpdateAsync` | `(key: string, fn: (any)->any) -> (boolean, any, string?)` | Tuple | 7-second throttle; fn may run multiple times |
| `IncrementAsync` | `(key: string, delta: number) -> (boolean, number?, string?)` | Tuple | 7-second throttle |
| `RemoveAsync` | `(key: string) -> (boolean, any, string?)` | Tuple | 7-second throttle |
| `GetSortedAsync` | `(asc: boolean, pagesize: number, min?: number, max?: number) -> (boolean, any, string?)` | Tuple | OrderedDataStore only |
| `SetRetryConfig` | `(config: RetryConfig?) -> ()` | `()` | Per-instance config |
| `EnableRetry` | `(enabled: boolean) -> ()` | `()` | Shorthand toggle |
| `SetCachingTime` | `(seconds: number) -> ()` | `()` | Per-instance; `0` = disabled |
| `GetDBName` | `() -> string` | `string` | Returns store name |

---

## ⚙️ Settings Reference

Settings live in `FSM/Orchestrator/Core/Settings.luau` under the `DataStore` key.

| Setting | Type | Default | Effect |
| :--- | :--- | :--- | :--- |
| `DataStoreName` | `string` | `"EntityPersistence"` | Store name used by `EntityPersistence` |
| `KeyPrefix` | `string` | `"Entity"` | Key prefix applied by `EntityPersistence` (e.g. `"Entity:Player_123"`) |
| `PersistenceEnabled` | `boolean` | `true` | When `false`, `PersistenceManager` operations become no-ops |
| `ResetAccessCountIntervalInSeconds` | `number` | `60` | How often the access counter resets |

---

## 🚀 Examples

### Example 1: Basic GetAsync / SetAsync with Error Handling

```lua
local db = DataStoreHandler.get("PlayerCoins")

-- Read
local ok, value, err = db:GetAsync("Player_12345")
if not ok then
    warn("Failed to read coins:", err)
    return
end
local coins = value or 0

-- Write
local writeOk, _, writeErr = db:SetAsync("Player_12345", coins + 50)
if not writeOk then
    if writeErr == "Throttled" then
        -- Too soon after last write; schedule a delayed retry
        task.delay(7, function()
            db:SetAsync("Player_12345", coins + 50)
        end)
    else
        warn("Write error:", writeErr)
    end
end
```

### Example 2: UpdateAsync Transactional Pattern

Use `UpdateAsync` when multiple servers might write the same key concurrently (e.g. a global event counter). The transform function is guaranteed atomic.

```lua
local db = DataStoreHandler.get("GlobalEvents")

local ok, newData, err = db:UpdateAsync("EventSeason_3", function(old)
    old = old or { participants = 0, started = false }

    if not old.started then
        old.started = true
        old.startedAt = os.time()
    end
    old.participants += 1

    return old -- return nil to abort without writing
end)

if ok then
    print("Season 3 now has", newData.participants, "participants")
else
    warn("UpdateAsync failed:", err)
end
```

### Example 3: Retry + Caching for High-Traffic Reads

For a frequently-read, rarely-written configuration store (e.g. game balance values), enable caching to avoid hitting the DataStore on every request, and enable retry to handle transient failures.

```lua
local configDb = DataStoreHandler.get("GameConfig")
configDb:SetCachingTime(120)         -- cache reads for 2 minutes
configDb:SetRetryConfig({
    enabled   = true,
    retries   = 3,
    baseDelay = 0.5,
    jitter    = 0.25,
})

local function GetBalanceConfig()
    local ok, config, err = configDb:GetAsync("BalanceV2")
    if not ok then
        warn("Could not load balance config:", err)
        return DEFAULT_BALANCE_CONFIG
    end
    return config
end
```

### Example 4: Ordered DataStore Leaderboard

```lua
local lb = DataStoreHandler.get("WeeklyKills", nil, true)

-- Write a player score
lb:SetAsync("Player_" .. player.UserId, score)

-- Read the top 10 (highest first)
local ok, pages, err = lb:GetSortedAsync(false, 10)
if ok and pages then
    local top10 = pages:GetCurrentPage()
    for rank, entry in ipairs(top10) do
        print(rank, entry.key, entry.value)
    end
else
    warn("Leaderboard read failed:", err)
end
```

---

## ✅ Best Use Cases

- **Player data persistence** via `EntityPersistence` (which delegates here) — the throttle protects you automatically on leave-save patterns.
- **Reference / config stores** — cache at a long TTL (`SetCachingTime(120)`) and read freely without hitting the budget.
- **Atomic counters** — use `IncrementAsync` for global stats (total joins, event participation) where the delta is all you need.
- **Transactional updates** — `UpdateAsync` for any key multiple servers might write concurrently.

## 💡 Suggested Use Cases

- **Leaderboards** — ordered stores with `GetSortedAsync` and a periodic refresh cycle.
- **Soft bans / moderation flags** — set once, read frequently with a modest cache TTL.
- **Cross-session configuration** — game settings that admins change in a separate tool and all servers read.

## ❌ Poor Use Cases / Anti-Patterns

- **Writing every property change**: Calling `SetAsync` after every `UpdateEntity` commit will immediately throttle because entity updates can happen faster than 7 seconds. Batch saves via [EntityPersistence](API-EntityPersistence) instead.
- **Reading without caching in hot paths**: `GetAsync` on a key every time a player interacts with a system (e.g. shop opens) will quickly exhaust the DataStore read budget. Use `SetCachingTime` or cache values in a local table.
- **Relying on throttle as a save strategy**: The throttle silently returns `(false, nil, "Throttled")`. If you don't check `ok` and retry, writes are silently lost. Always check the return tuple and handle `"Throttled"`.
- **Cross-server real-time sync**: `GetAsync` with caching enabled will serve stale data when another server writes. Use Roblox `MessagingService` for cross-server events instead of polling DataStores.

---

## ⚠️ Common Pitfalls

1. **Not checking `ok`** — all wrapper methods return a tuple. Accessing `value` when `ok == false` gives `nil`, which silently corrupts player data if you treat it as valid. Always branch on `ok` first.

2. **7-second throttle applies to all write methods** — `UpdateAsync`, `IncrementAsync`, and `RemoveAsync` are throttled the same way as `SetAsync`. If you call any of them on a key, the other three are blocked for 7 seconds on that same key.

3. **`SetRetryConfig` without `EnableRetry`** — calling `SetRetryConfig({ enabled = true, ... })` does configure the retry params, but the `EnableRetry` field in the config is optional. Safer to explicitly call `EnableRetry(true)` afterward to ensure it's active.

4. **`GetSortedAsync` on a regular store** — calling this method on a wrapper created with `ordered = false` (or omitted) will error at runtime. Always pass `true` as the third argument to `get(...)` for ordered stores.

5. **Cache staleness on writes** — `SetAsync` does not invalidate the read cache. If you write a value and immediately read it back, you may get the old cached value until TTL expires. Set `CachingTime = 0` for keys you write and read in quick succession.

---

## 🔗 See Also

- [API: EntityPersistence](API-EntityPersistence) — high-level entity save/load built on top of this wrapper
- [Versioning](Versioning) — envelope schema (`version`, `updatedAt`, `data`, `meta`) and migration patterns
- [API: Settings](API-Settings) — `DataStore.*` settings reference
- [Glossary](Glossary) — definitions for `DataStoreWrapper`, `throttle`, `RetryConfig`
