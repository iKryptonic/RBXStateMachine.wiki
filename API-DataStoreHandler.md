# API: DataStoreHandler

The **DataStoreHandler** is a robust, high-level wrapper around Roblox's `DataStoreService`. It is designed to handle the "Flakiness" of the standard API by providing automatic retries, throttling, and caching.

---

## 🛡️ Built-in Safeguards

Roblox DataStores have strict rate limits. The DataStoreHandler implements three layers of protection:

### 1. The 7-Second Key Throttle
Roblox allows writing to the same key only once every 6 seconds. 
*   **The Problem**: If your code calls `SetAsync` too quickly, the script throws an error.
*   **The Solution**: DataStoreHandler maintains a `lastUsage` timestamp for every key. If you try to write to a key within 7 seconds of the last write, the method **immediately returns `false, nil, "Throttled"`**.
*   This prevents your script from ever hitting the actual Roblox error.

### 2. Automatic Retries (Exponential Backoff)
DataStore operations often fail due to transient network issues.
*   The handler uses a `retryCall` helper.
*   It will attempt the operation up to **5 times** (default).
*   Between tries, it yields for a duration calculated as: `baseDelay + jitter * random()`.
*   This ensures that a momentary Roblox outage doesn't crash your player's data session.

### 3. Read Caching
To save on "Get" budget, you can enable TTL (Time-To-Live) caching.
*   If `CachingTime > 0`, the handler stores the result of `GetAsync` in an internal Lua table.
*   Future calls within that time window will return the **cached value** without hitting the Roblox API.

---

## 🔧 Core Methods

### `get(databaseName, scope, orderedBool)`
Retrieves a wrapped DataStore object.
*   **databaseName**: The name of the store.
*   **scope**: (Optional) Standard Roblox scope.
*   **orderedBool**: (Optional) Set to `true` to get an `OrderedDataStore`.

---

## 📦 The DataStore Wrapper API

Once you have a store via `get()`, it provides methods identical to the Roblox API, but with the safeguards mentioned above.

| Method | Returns | Features |
| :--- | :--- | :--- |
| `GetAsync(Key)` | `(ok, val, err)` | Checks cache first. |
| `SetAsync(Key, val)` | `(ok, nil, err)` | Enforces 7s throttle. |
| `UpdateAsync(Key, fn)` | `(ok, val, err)` | Enforces 7s throttle. |
| `IncrementAsync(Key, d)` | `(ok, val, err)` | Enforces 7s throttle. Updates cache. |
| `RemoveAsync(Key)` | `(ok, val, err)` | Enforces 7s throttle. Clears cache. |

---

## ⚙️ Configuration

### `EnableRetry(enabled)`
Toggle the automatic retry logic. It is recommended to keep this `true` for production and `false` for debugging.

### `SetCachingTime(seconds)`
Sets the TTL for read operations. 
*   **Default**: `0` (Disabled).
*   **Recommended**: `30` to `60` for data that doesn't change often (like player settings).

---

## ⚠️ Edge Cases & Gotchas

*   **Studio Behavior**: The retry logic includes a check for `RunService:IsStudio()`. In Studio, the handler will not wait between retries, allowing for faster debugging cycles.
*   **Ordered Stores**: If `orderedBool` was true, the wrapper also exposes `GetSortedAsync`. Attempting to call this on a normal store will return an error.
*   **Context Collision**: The internal cache is shared across the entire server. If two different modules access the same DataStore via `DataStoreHandler.get()`, they share the same cache and throttle timestamps.
