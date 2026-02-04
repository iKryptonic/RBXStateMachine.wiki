# API: DataStoreHandler

A safe wrapper for Roblox `DataStoreService` with built-in protection against common API errors.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Retry behavior is configurable. The wrapper supports retry/backoff, but it is not necessarily enabled unless configured.

---

## 🛡️ Safeguards

### 1. The 7-Second Throttle
*   Prevents `SetAsync` or `UpdateAsync` on the same key within 7 seconds of the last write.
*   **Result**: Returns `false, nil, "Throttled"` instead of erroring the script.

### 2. Exponential Backoff
*   Optional retry/backoff behavior for failed calls.
*   Can be enabled/disabled and configured (retries, base delay, jitter) via retry config.

#### ✅ Best Use Cases
*   **Reference Data**: Caching configuration, item definitions, or game constants.
*   **Leaderboards**: Reducing API calls for frequently viewed but infrequently changed data.
*   **Repeated Reads**: When same data is accessed multiple times in short period.

#### ❌ Poor Use Cases
*   **Real-time Data**: Caching frequently changing data (cache becomes stale).
*   **Cross-Server Consistency**: When multiple servers need to see updates immediately (cache delays propagation).
*   **Write-Heavy Keys**: Caching data that's written more often than read (wasted memory).

---

## 🔧 Methods

### `get(name, scope?, ordered?)`
*   **Return**: `DataStoreWrapper`

### `DataStoreWrapper:GetAsync(key)`
*   **Summary**: Fetches a value. Returns cached data if within TTL.

### `DataStoreWrapper:SetAsync(key, value)` / `UpdateAsync(key, fn)`
*   **Summary**: Authoritative write. Enforces 7s throttle.

> [!NOTE]
> All wrapper calls return a tuple shaped like `(ok: boolean, result: any, error: string?)`.

---

## ⚙️ Configuration

*   **`EnableRetry(bool)`**: Toggle auto-retries.
*   **`SetCachingTime(seconds)`**: Set TTL for read cache.
