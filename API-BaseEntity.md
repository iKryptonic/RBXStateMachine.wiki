# API: BaseEntity

The **BaseEntity** is the authoritative data layer. It acts as a "Schema-Validated Proxy" for a physical Roblox Instance.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Factory/BaseEntity.luau`.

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
    *   `class` (table?): The subclass defining methods.

### `UpdateEntity(lockingCallerId?)`
*   **Layer**: Shared (Server-Auth)
*   **Summary**: Commits all staged property changes.
*   **Parameters**:
    *   `lockingCallerId` (string?): If the entity is locked, you **must** provide the matching ID to commit changes.
*   **Return**: `boolean` (Success)

> [!NOTE]
> `UpdateEntity()` is a **fast-fail** API: it logs an ERROR message and returns `false` if any precondition fails (destroyed, lock mismatch, no pending changes, or immutable).

### Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `Name` | `string` | The display name of the entity. |
| `ClassName` | `string` | The class definition name (from `Definition.Name`). Falls back to `Name`. |
| `Instance` | `Instance` | The underlying Roblox Instance being managed. |
| `IsValid` | `boolean` | Whether the entity is active (not destroyed/pooled). |
| `OwnerId` | `string?` | The ID of the system that owns/created this entity. |
| `Version` | `number` | Incremented on each successful `UpdateEntity()` commit. Used for replication ordering. |
| `StateUpdated` | `Signal` | Fired when `UpdateEntity()` successfully commits (receives the changes table). |
| `Destroyed` | `Signal` | Fired when the entity is destroyed. |

### `AcquireLock(callerId)`
*   **Layer**: Shared
*   **Summary**: Prevents other systems from calling `UpdateEntity` on this instance.
*   **Parameters**:
    *   `callerId` (string): Unique ID for the lock owner.
*   **Return**: `boolean` (True if acquired).

### `ReleaseLock(callerId)`
*   **Layer**: Shared
*   **Summary**: Releases a held lock.
*   **Parameters**:
    *   `callerId` (string): Must match the ID used to acquire the lock.

---

## ⚙️ Data & Schema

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
    ```
*   **Behavior**: Iterates the provided table and calls `SetContext(key, value)` for each entry.
*   **Return**: The context table that was passed in.

### `Serialize() / Deserialize(data)`
*   **Summary**: Handles the conversion of persistent schema fields into a Lua table for saving/loading.
*   **`Serialize()`**: Returns a table containing only schema properties marked with `Persist = true`.
*   **`Deserialize(data)`**: Loads values from a table into the entity, only applying keys that exist in the schema and are marked `Persist = true`.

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
6. **Schema instance read** — attempts `Instance[key]` via pcall
7. **Core properties** — `IsValid`, `Name`, `ClassName`, `OwnerId`, `Instance`, `Version`

When you write `entity.SomeKey = value`, the proxy:
1. Validates the key exists in the Schema.
2. Validates the type matches `PropertyDef.Type`.
3. Stores the value in the **Pending** table (not yet committed).
4. Values are committed only when `UpdateEntity()` is called.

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
*   **Summary**: Registers a disposable object (Connection, Instance, Function) to be cleaned up when the entity is destroyed.
*   **Return**: `object`

### `OnCleanup()`
*   **Summary**: Abstract method. Subclasses should override this for custom teardown logic.

> [!NOTE]
> Internally, the base class method is named `Cleanup()`. However, the pattern documented throughout the framework (and recommended for subclasses) is `OnCleanup()`. The `Destroy()` method calls `self:Cleanup()` on the base class. If your subclass defines `OnCleanup()`, it will be resolved via the metatable and called during teardown.

### `Destroy()`
*   **Summary**: Fully cleans up the entity, disconnects internal ancestry listeners, and clears all `:Manage()` objects.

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
*   **Parameters**: `changes: { [string]: any }` (Contains only the keys that were modified in the current transaction).
*   **Usage**: Place visual tweens and sound triggers here (Client-side) or physics updates (Server-side).

> [!IMPORTANT]
> **Immutability**: Entities are treated as immutable until `ApplyChanges` is overridden.
> - If `ApplyChanges` is not overridden, `UpdateEntity()` will log an error and return `false`.
> - This is intentional: it prevents “headless” entities (schema-only) from accidentally performing authoritative commits.

### `GetContext(params)` (optional)
*   **Summary**: Optional hook called during creation. If implemented, it should return a table of context keys/values to be applied via `SetContext`.
*   **Notes**: If not implemented, the base class logs a warning when the hook is invoked.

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

## 🧠 Advanced: StaticInit Hook

Entity and StateMachine module scripts can export a `StaticInit(Util)` function. If present, it is called during Factory compilation **before** the class is extended. This allows modules to access framework internals (Logger, Signal, Settings) at load time.

```lua
-- In your Entity module:
local MyEntity = { ... }

function MyEntity.StaticInit(Util)
    -- Access the framework's Logger, Signal, Settings, etc.
    MyEntity._logger = Util.Logger.new({ Name = "MyEntity" })
end

return MyEntity
```

---

## 📜 Instance Ancestry Listener

When an entity is created with an Instance that has `AncestryChanged`, the entity automatically listens for removal. If the Instance is removed from the game tree (parent becomes `nil`), the entity calls `Destroy()` automatically. This ensures entities are cleaned up if their Instance is removed externally.

---

## 📋 Full Method Inventory

| Method | Role |
| :--- | :--- |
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
| `OnCleanup()` / `Cleanup()` | Custom teardown hook |
| `Destroy()` | Full teardown |
| `GetContext(params)` | Optional creation hook |
| `Log(params)` | [Logger API](API-Logger) |
| `__tostring` | Debug representation |
| `__call({ Key = Value })` | Batch context setter |

> [!CAUTION]
> **Immutability**: By default, Entities are immutable unless you override `ApplyChanges`. Attempting to call `UpdateEntity` without an `ApplyChanges` override will **log an error and return `false`** (it does not throw).
