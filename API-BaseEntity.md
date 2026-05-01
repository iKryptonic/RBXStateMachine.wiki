# API: BaseEntity

The **BaseEntity** is the authoritative data layer. It acts as a "Schema-Validated Proxy" for a physical Roblox Instance.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Factory/BaseEntity.luau`.

---

## 🔧 Core Methods

### `Extend(extensionParams)`
*   **Layer**: Internal/Factory
*   **Summary**: Creates a new Entity subclass (class table) from a definition. Called internally by the Factory during compilation.
*   **Parameters**:
    *   `extensionParams.Name` (string): Entity class name.
    *   `extensionParams.Schema` ({[string]: PropertyDef}?): Optional schema definition.
*   **Return**: Subclass table with a `.new` constructor.

### `new(params, class?)`
*   **Layer**: Internal/Shared
*   **Summary**: Creates the proxy object.
*   **Parameters**:
    *   `params.Name` (string): Entity class name.
    *   `params.Instance` (Instance): The underlying Roblox object.
    *   `params.OwnerId` (string?): Optional owner metadata.
    *   `params.Context` (table?): Optional initial context table.
    *   `params.InitialData` (table?): Optional table of schema-valid key/value pairs to pre-populate `Data` **before** `GetContext` runs. This allows `GetContext` to read schema fields via the normal proxy and see correct values (e.g., client-side sync where server data must be visible during context derivation). Keys not present in the schema are ignored. The internal `_v` key is extracted and synced to `Version`.
    *   `class` (table?): The subclass defining methods.

### `UpdateEntity(lockingCallerId?)`
*   **Layer**: Shared (Server-Auth)
*   **Summary**: Commits all staged property changes. Nil writes are tracked via `_pendingKeys` — setting `entity.Prop = nil` is a real change that clears the field in committed `Data` and is included in the changes table and replication.
*   **Parameters**:
    *   `lockingCallerId` (string?): If the entity is locked, you **must** provide the matching ID to commit changes. The lock check only rejects if the entity **is** locked and the caller doesn't hold the lock — unlocked entities accept any caller.
*   **Return**: `boolean` (Success)

> [!NOTE]
> `UpdateEntity()` is a **fast-fail** API: it logs an ERROR message and returns `false` if any precondition fails (destroyed, lock mismatch, no pending changes, or immutable).

> [!NOTE]
> The internal `_v` version stamp is included in the changes table passed to `StateUpdated` (for replication), but is **stripped** before `ApplyChanges` is called. Subclasses iterating `changes` in `ApplyChanges` will never see `_v`.

### Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `Name` | `string` | The display name of the entity. |
| `ClassName` | `string` | The class definition name (from `Definition.Name`). Falls back to `Name`. |
| `Instance` | `Instance` | The underlying Roblox Instance being managed. |
| `IsValid` | `boolean` | Whether the entity is active (not destroyed/pooled). |
| `OwnerId` | `string?` | The ID of the system that owns/created this entity. |
| `Version` | `number` | Incremented on each successful `UpdateEntity()` commit. Used for replication ordering. |
| `StateUpdated` | `Signal` | Fired when `UpdateEntity()` successfully commits. Receives `(changes, changedKeys)` where `changedKeys` is an array of all changed key names (including nil-cleared ones). |
| `Destroyed` | `Signal` | Fired when the entity is destroyed. |

### `AcquireLock(callerId)`
*   **Layer**: Shared
*   **Summary**: Prevents other systems from calling `UpdateEntity` on this instance. Uses `not EntityLocked` to check availability — succeeds when `EntityLocked` is `nil` or `false`.
*   **Parameters**:
    *   `callerId` (string): Unique ID for the lock owner.
*   **Return**: `boolean` (True if acquired).

#### Lock Contention Examples

**Two callers competing for the same entity:**
```lua
-- System A acquires first
local okA = entity:AcquireLock("SystemA")  -- true, lock is free
local okB = entity:AcquireLock("SystemB")  -- false, "SystemA" holds the lock

if okA then
    entity.Gold = entity.Gold + 100
    entity:UpdateEntity("SystemA")     -- succeeds: caller holds lock
    entity:ReleaseLock("SystemA")      -- unlock so SystemB can proceed
end

-- Now SystemB can retry
local okB2 = entity:AcquireLock("SystemB")  -- true, lock is now free
```

**Ownership transfer (trading system):**
```lua
-- Buyer FSM acquires both player entities before modifying either
local buyerOk  = buyer:AcquireLock("TradeSystem")
local sellerOk = seller:AcquireLock("TradeSystem")

if buyerOk and sellerOk then
    buyer.Gold  = buyer.Gold  - price
    seller.Gold = seller.Gold + price
    buyer:UpdateEntity("TradeSystem")
    seller:UpdateEntity("TradeSystem")
    buyer:ReleaseLock("TradeSystem")
    seller:ReleaseLock("TradeSystem")
else
    -- Rollback: release any lock we did acquire
    if buyerOk  then buyer:ReleaseLock("TradeSystem")  end
    if sellerOk then seller:ReleaseLock("TradeSystem") end
    warn("Trade aborted — could not acquire both locks")
end
```

> [!CAUTION]
> Always `ReleaseLock` in a `pcall`-protected block or a `finally`-pattern. An uncaught error between `AcquireLock` and `ReleaseLock` leaves the entity permanently locked until `Destroy()` resets it.

### `ReleaseLock(callerId)`
*   **Layer**: Shared
*   **Summary**: Releases a held lock. Sets `EntityLocked` to `nil` (not `false`).
*   **Parameters**:
    *   `callerId` (string): Must match the ID used to acquire the lock.

---

## ⚙️ Data & Schema

### Schema Property Definitions

Each schema field is defined as a `PropertyDef` table with the following keys:

| Key | Type | Description |
| :--- | :--- | :--- |
| `Type` | `string` | The expected Luau type (e.g., `"number"`, `"string"`, `"Instance"`). Use `"any"` to accept any value type and bypass type checking. |
| `Default` | `any?` | Fallback value returned when the field is `nil` in all data tiers (Pending, Data, Context). |
| `Persist` | `boolean?` | If `true`, the field is included in `Serialize()` / `Deserialize()`. |
| `Replicate` | `boolean?` | If `true`, the field is sent to clients during replication. |

### `DefineSchema(schema)`
*   **Summary**: Sets the valid properties for the entity. Use this in your Implementations if forgoing the Registry.
*   **Parameters**: `schema: { [string]: PropertyDef }`

### `SetContext(key, value)`
*   **Summary**: Stores non-schema, non-replicated data on the proxy.
*   **Shortcut**: You can also use `entity({ Key = Value })` via the `__call` metamethod.

### `__call` Syntax: `entity({ Key = Value })`
*   **Summary**: Entities support function-call syntax for batch-setting context values.
*   **Example**:
    ```lua
    entity({ DamageMultiplier = 1.5, IsVulnerable = true })
        :SetContext("Extra", true)  -- chainable
    ```
*   **Behavior**: Iterates the provided table and writes each key into the entity's Context (via `rawset`).
*   **Return**: The entity itself (`self`), enabling method chaining.

> [!IMPORTANT]
> **Behavioral change**: Previous versions returned the context table. `__call` now returns `self` to support chaining. If you previously relied on the returned table reference, capture the table you pass in instead.

### `Serialize() / Deserialize(data)`
*   **Summary**: Handles the conversion of persistent schema fields into a Lua table for saving/loading.
*   **`Serialize()`**: Returns a table containing only schema properties marked with `Persist = true`.
*   **`Deserialize(data)`**: Loads values from a table into the entity, only applying keys that exist in the schema and are marked `Persist = true`.

#### Serialize / Deserialize with metadata

When persisted via `EntityPersistence`, the payload includes a `metadata` envelope alongside the serialized data. Your entity's `Serialize` and `Deserialize` are called with the raw `data` field; metadata is handled by the persistence layer, not the entity. However, if you need to inspect or attach metadata manually:

```lua
-- Serialize returns only Persist = true schema fields
local snapshot = entity:Serialize()
-- snapshot = { Health = 80, Gold = 250 }  (only Persist = true keys)

-- Deserialize from a raw data table (e.g., loaded from DataStore)
entity:Deserialize({ Health = 80, Gold = 250 })
-- Only schema fields with Persist = true are applied; others are silently ignored

-- When EntityPersistence wraps these calls the stored JSON is:
-- { version = 1, updatedAt = 1700000000, data = { Health=80, Gold=250 }, meta = { SavedBy="Server" } }
-- Your Serialize/Deserialize only see the inner `data` table.
```

> [!NOTE]
> `Deserialize` does **not** call `UpdateEntity`. It writes directly into the entity's `Data` table. No `StateUpdated` signal fires and no `ApplyChanges` call is made. This is intentional for initial hydration where you want to set baseline data without triggering downstream effects.

### `GetRawData()`
*   **Summary**: Returns the internal committed data table directly (not the pending changes). This allows fast lookups without going through the proxy `__index` chain.
*   **Return**: `{ [string]: any }` — the raw data table.

> [!CAUTION]
> Do not mutate the table returned by `GetRawData()` directly. Always use property assignment + `UpdateEntity()` for state changes.

### Property Access Resolution Order

When you access `entity.SomeKey`, the proxy resolves the value in this order:

1. **Cache** — recently-set values (cleared on commit)
2. **Class methods** — subclass methods, then BaseEntity methods
3. **Pending changes** — staged but uncommitted values
4. **Committed data** — authoritative data table
5. **Context** — non-schema metadata
6. **Schema default** — if the key is a schema field with a `Default` property, returns that default
7. **Schema instance read** — attempts `Instance[key]` via pcall
8. **Core properties** — `IsValid`, `Name`, `ClassName`, `OwnerId`, `Instance`, `Version`

When you write `entity.SomeKey = value`, the proxy:
1. Validates the key exists in the Schema.
2. Validates the type matches `PropertyDef.Type` (skipped for `Type = "any"` and nil writes).
3. Stores the value in the **Pending** table (not yet committed).
4. Tracks the key in `_pendingKeys` so that nil writes are not silently lost.
5. Values are committed only when `UpdateEntity()` is called.

---

## 🧹 Cleanup & Management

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
*   **Summary**: Registers a disposable object to be cleaned up when the entity is destroyed. Accepts four shapes:
    *   **`Instance`** — calls `:Destroy()` on teardown.
    *   **`RBXScriptConnection`** — calls `:Disconnect()` on teardown.
    *   **`() -> ()`** — calls the function directly on teardown.
    *   **`{ Destroy: (any) -> () }`** — any table with a `Destroy` method (e.g., custom Signal, FSM, entity) — calls `obj:Destroy()` on teardown.
*   **Return**: `object` (the same object, enabling inline registration)

```lua
-- Instance
entity:Manage(workspace:FindFirstChild("Marker"))

-- RBXScriptConnection
entity:Manage(workspace.ChildAdded:Connect(function(child)
    print("new child:", child.Name)
end))

-- Plain function (teardown callback)
entity:Manage(function()
    print("Entity", entity.Name, "is being destroyed")
end)

-- Table with :Destroy() — e.g., a child FSM
local fsm = MyFSMClass.new({ Id = "child", Name = "ChildFSM" })
entity:Manage(fsm)   -- fsm:Destroy() called when entity tears down
```

### `OnCleanup()`
*   **Summary**: Abstract method. Subclasses should override this for custom teardown logic.

> [!NOTE]
> The `Destroy()` method calls `self:OnCleanup()` during teardown. Override `OnCleanup()` in your subclass for custom cleanup logic.

### `Destroy()`
*   **Summary**: Fully cleans up the entity, disconnects internal ancestry listeners, and clears all `:Manage()` objects.

#### Destroy Lifecycle Order

1. **Guard** — returns immediately if `IsValid` is already `false`.
2. **Cleanup tasks** — each `:Manage()`'d object is cleaned up. Each task is individually `pcall`-wrapped — one failure does not skip remaining tasks. Failures are logged at `ERROR` level.
3. **OnCleanup** — subclass cleanup hook.
4. **Destroyed signal fires** — `IsValid` is still `true` at this point, so signal handlers can safely read entity state.
5. **IsValid set to `false`** — after the signal fires.
6. **Ancestry listener disconnected**.
7. **Signal teardown deferred** — `StateUpdated` and `Destroyed` signals are destroyed via `task.defer`, allowing any queued listeners to complete.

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

## 🧬 Subclass Hooks

### `ApplyChanges(changes)`
*   **Summary**: Visual/physical updates hook. This runs after `UpdateEntity` commits.
*   **Parameters**: `changes: { [string]: any }` (Contains only the keys that were modified in the current transaction. The internal `_v` version stamp is **stripped** before this call — your implementation will never see `_v` in this table).
*   **Usage**: Place visual tweens and sound triggers here (Client-side) or physics updates (Server-side).

> [!IMPORTANT]
> **Immutability**: Entities are treated as immutable until `ApplyChanges` is overridden.
> - If `ApplyChanges` is not overridden, `UpdateEntity()` will log an error and return `false`.
> - This is intentional: it prevents “headless” entities (schema-only) from accidentally performing authoritative commits.

### `GetContext(params)` (optional)
*   **Summary**: Optional subclass hook called by `Subclass.new(params)` immediately after the entity proxy is constructed.
*   **Signature**: `function MyEntity:GetContext(params) return { ... } end`
*   **Return**: A table of key/value pairs. Each entry is applied via `SetContext(key, value)` on the new entity.
*   **Notes**: If not implemented, the base class logs a warning ("Subclass '...' did not implement 'GetContext'. No context set."). Returning `nil` is allowed and skips the merge.

```lua
function MyEnemy:GetContext(params)
    return {
        Health = params.MaxHealth or 100,
        Target = nil,
    }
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

## 🧠 Advanced: Initialize Hook

Entity and StateMachine module scripts can export a `StaticInit(Util)` or `Initialize(Util)` function. If present, it is called during Factory compilation **before** the class is extended. The factory tries `StaticInit` first and falls back to `Initialize`. This allows modules to access framework internals (Logger, Signal, Settings) at load time.

```lua
-- In your Entity module:
local MyEntity = { ... }

function MyEntity.StaticInit(Util)
    -- Preferred: called first if it exists
    MyEntity._logger = Util.Logger.new({ Name = "MyEntity" })
end

-- OR use the legacy name:
function MyEntity.Initialize(Util)
    -- Fallback: called only if StaticInit doesn't exist
    MyEntity._logger = Util.Logger.new({ Name = "MyEntity" })
end

return MyEntity
```

---

## 📜 Instance Ancestry Listener

When an entity is created with an Instance that has `AncestryChanged`, the entity automatically listens for removal. If the Instance is removed from the game tree (parent becomes `nil`), the entity calls `Destroy()` automatically. This ensures entities are cleaned up if their Instance is removed externally.

---

## ♻️ Pool Reuse Semantics

When an entity is acquired from the entity pool (via `Factory` after a previous `Orchestrator:PoolEntity(id)`), the framework **resets** the proxy before handing it back:

* `IsValid` is restored to `true`.
* `Data`, `Pending`, `Context`, `_cache`, and `_pendingKeys` are cleared via `table.clear`.
* `Version` resets to `0`.
* `EntityLocked` resets to `false`.
* `Context` is re-initialized from `params.Context`.
* The old `StateUpdated` and `Destroyed` signals are `:Destroy()`-ed and **replaced** with fresh `Signal` instances.

> [!CAUTION]
> **Listeners on the previous lifecycle do not survive pool reuse.** Any `:Connect` calls made on the old `StateUpdated` / `Destroyed` signals will *not* fire on the reused instance. Re-attach listeners after acquiring a pooled entity.

---

## 📋 Full Method Inventory

| Method | Role |
| :--- | :--- |
| `Initialize(Util)` | Static module init (called by Orchestrator) |
| `Extend(extensionParams)` | Factory: creates new Entity class |
| `new(params, class?)` | Internal constructor |
| `UpdateEntity(lockingCallerId?)` | Commits pending changes |
| `ApplyChanges(changes)` | **Override required** for mutability |
| `AcquireLock(callerId)` | Entity locking |
| `ReleaseLock(callerId)` | Entity unlocking |
| `DefineSchema(schema)` | Set schema definition |
| `SetContext(key, value)` | Store context data |
| `Serialize()` | Export persistent data |
| `Deserialize(data)` | Import persistent data |
| `GetRawData()` | Direct data table access |
| `GetValidProperties()` | Returns the Schema table |
| `Manage(object)` | Register disposable for cleanup |
| `OnCleanup()` | Custom teardown hook |
| `Destroy()` | Full teardown |
| `GetContext(params)` | Optional creation hook |
| `Log(params)` | [Logger API](API-Logger) |
| `__tostring` | Debug representation |
| `__call({ Key = Value })` | Batch context setter |

> [!CAUTION]
> **Immutability**: By default, Entities are immutable unless you override `ApplyChanges`. Attempting to call `UpdateEntity` without an `ApplyChanges` override will **log an error and return `false`** (it does not throw).

---

## ⚠️ Common Pitfalls

1. **Lock leak on uncaught error** — If code between `AcquireLock` and `ReleaseLock` throws, the entity stays permanently locked. Wrap the critical section in `pcall` and release the lock in the error path.

2. **Mid-iteration mutation in `ApplyChanges`** — Calling `UpdateEntity()` from inside `ApplyChanges` creates a recursive commit cycle: `UpdateEntity → ApplyChanges → UpdateEntity → ...`. Guard with a `_isApplying` flag if you must trigger a secondary commit.

3. **Forgetting to override `ApplyChanges`** — Without an `ApplyChanges` override, `UpdateEntity` always returns `false` and logs an error. This is by design to prevent "headless" entities from making silent commits, but it surprises first-time users.

4. **Writing to a pooled entity's old signals** — After `PoolEntity` and re-acquisition via `CreateEntity`, the old `StateUpdated` / `Destroyed` signals are replaced. Connections made before pooling are dead. Always re-attach listeners after pool reuse.

5. **Mutating `GetRawData()` directly** — `GetRawData()` returns the live internal `Data` table. Writing to it bypasses schema validation, pending-key tracking, and replication. Always use property assignment + `UpdateEntity()`.

6. **Setting a schema property to `nil` and not calling `UpdateEntity`** — `entity.Prop = nil` is staged (tracked in `_pendingKeys`), but the nil-clear is only committed when `UpdateEntity` is called. Reading `entity.Prop` after the assignment but before `UpdateEntity` returns the schema `Default`, not `nil`.

7. **Expecting `Deserialize` to trigger `ApplyChanges`** — `Deserialize` hydrates `Data` directly without invoking the commit pipeline. If you need `ApplyChanges` to run after hydration, call `UpdateEntity()` explicitly on all fields after `Deserialize`.

8. **Using `Type = "Instance"` for transient references** — Instance references are not serialized/replicated in the standard pipeline. `Persist = true` on an Instance field will cause `Serialize()` to try to include a Roblox Instance in a table intended for JSON encoding, which will fail or produce a useless reference.

9. **Not providing an `Instance` in `Context`** — `CreateEntity` passes `Context.Instance` to `new`. If `Instance` is nil, the ancestry listener is skipped (no auto-destroy on removal), and `GetRawData` Instance reads via `pcall` silently return nil.

10. **Calling `Destroy` inside a `StateUpdated` handler** — `StateUpdated` fires while `IsValid` is still `true` (signal fires before `IsValid` is flipped). Calling `Destroy` inside the handler is safe but note that `Destroy` is re-entrant-safe; subsequent `StateUpdated` firings in the same frame will be no-ops.

---

## 🔗 See Also

- [Replication Pipeline](Replication-Pipeline) — how `StateUpdated` changes propagate to clients
- [API: EntityPersistence](API-EntityPersistence) — `Save`, `Load`, `Update`, `Delete` for DataStore integration
- [Pooling Strategy](Pooling-Strategy) — when and how to use `PoolEntity` for entity recycling
- [Architecture](Architecture) — full framework topology and data flow
