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

#### ✅ Best Use Cases
*   **Auto-Save Systems**: Preventing rapid-fire saves from players triggering the same save key.
*   **High-Traffic Keys**: Protecting frequently updated global data.
*   **Graceful Degradation**: Handling throttling without crashing player sessions.

#### ❌ Poor Use Cases
*   **Time-Critical Saves**: When data MUST be saved immediately regardless of throttle (risks data loss).
*   **Bypassing Safety**: Trying to circumvent by using different keys for same data (creates consistency issues).

### 2. Automatic Retries (Exponential Backoff)
DataStore operations often fail due to transient network issues.
*   The handler uses a `retryCall` helper.
*   It will attempt the operation up to **5 times** (default).
*   Between tries, it yields for a duration calculated as: `baseDelay + jitter * random()`.
*   This ensures that a momentary Roblox outage doesn't crash your player's data session.

#### ✅ Best Use Cases
*   **Critical Data**: Ensuring important player progress is saved despite network hiccups.
*   **Production Resilience**: Handling Roblox service degradation gracefully.
*   **Player Experience**: Preventing "data lost" scenarios from temporary failures.

#### ❌ Poor Use Cases
*   **Debugging**: Retries can mask persistent issues during development (disable for debugging).
*   **Immediate Feedback**: When you need instant success/failure response (retries add latency).

### 3. Read Caching
To save on "Get" budget, you can enable TTL (Time-To-Live) caching.
*   If `CachingTime > 0`, the handler stores the result of `GetAsync` in an internal Lua table.
*   Future calls within that time window will return the **cached value** without hitting the Roblox API.

#### ✅ Best Use Cases
*   **Reference Data**: Caching configuration, item definitions, or game constants.
*   **Leaderboards**: Reducing API calls for frequently viewed but infrequently changed data.
*   **Repeated Reads**: When same data is accessed multiple times in short period.

#### ❌ Poor Use Cases
*   **Real-time Data**: Caching frequently changing data (cache becomes stale).
*   **Cross-Server Consistency**: When multiple servers need to see updates immediately (cache delays propagation).
*   **Write-Heavy Keys**: Caching data that's written more often than read (wasted memory).

---

## 🔧 Core Methods

### `get(databaseName, scope, orderedBool)`
Retrieves a wrapped DataStore object.
*   **databaseName**: The name of the store.
*   **scope**: (Optional) Standard Roblox scope.
*   **orderedBool**: (Optional) Set to `true` to get an `OrderedDataStore`.

#### ✅ Best Use Cases
*   **Player Data**: Creating separate stores for player profiles, inventory, and stats.
*   **Global State**: Accessing server-wide configuration or leaderboard data.
*   **Scoped Data**: Using scope parameter to separate data by region, game mode, or version.
*   **Ordered Leaderboards**: Using `orderedBool = true` for ranked player statistics.

#### 💡 Suggested Use Cases
*   **Multi-Tenant Systems**: Using scopes to isolate data for different groups or servers.
*   **Feature Flags**: Storing and retrieving server configuration.
*   **Analytics Storage**: Persisting gameplay metrics and statistics.

#### ❌ Poor Use Cases
*   **Real-time Data**: Using DataStores for data that changes every second (exceeds rate limits).
*   **Large Blobs**: Storing massive amounts of data in single keys (4MB limit, performance issues).
*   **Client Access**: Attempting to use on client (DataStores are server-only).
*   **Temporary Data**: Using for data that could be stored in memory (unnecessary API calls).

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
