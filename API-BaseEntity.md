# API: BaseEntity

The **BaseEntity** is the authoritative data layer. It acts as a "Schema-Validated Proxy" for a physical Roblox Instance.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Factory/BaseEntity.luau`.

---

## 🔧 Core Methods

### `new(params, class?)`
*   **Layer**: Internal/Shared
*   **Summary**: Creates the proxy object.
*   **Parameters**:
    *   `params.Name` (string): Entity class name.
    *   `params.Instance` (Instance): The underlying Roblox object.
    *   `params.OwnerId` (string?): Optional owner metadata.
    *   `class` (table?): The subclass defining methods.

### `UpdateEntity(lockingCallerId?)`
*   **Layer**: Shared (Server-Auth)
*   **Summary**: Commits all staged property changes.
*   **Parameters**:
    *   `lockingCallerId` (string?): If the entity is locked, you **must** provide the matching ID to commit changes.
*   **Return**: `boolean` (Success)

> [!NOTE]
> `UpdateEntity()` is a **fast-fail** API: it logs an ERROR message and returns `false` if any precondition fails (destroyed, lock mismatch, no pending changes, or immutable).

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
*   **Shortcut**: You can also use `entity({ Key = Value })`.

### `Serialize() / Deserialize(data)`
*   **Summary**: Handles the conversion of persistent schema fields into a Lua table for saving/loading.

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

### `Cleanup()`
*   **Summary**: Abstract method. Subclasses should override this for custom teardown logic.

> [!NOTE]
> Some internal warning strings still say `OnCleanup`, but the hook name you override is `Cleanup`.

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

## 📋 Full Method Inventory

| Method | Role |
| :--- | :--- |
| `Log(params)` | [Logging API](API-Orchestrator#logging) |
| `GetValidProperties` | Returns the Schema table. |
| `__tostring` | Debug representation. |

> [!CAUTION]
> **Immutability**: By default, Entities are immutable unless you override `ApplyChanges`. Attempting to call `UpdateEntity` without an `ApplyChanges` override will **log an error and return `false`** (it does not throw).
