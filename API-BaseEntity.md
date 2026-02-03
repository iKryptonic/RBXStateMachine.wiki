# API: BaseEntity

The **BaseEntity** is the authoritative data layer. It acts as a "Schema-Validated Proxy" for a physical Roblox Instance.

---

## 🛡️ The Schema Concept

Unlike standard Roblox Instances, you cannot add ad-hoc properties to an Entity. Every field must be defined in the [Registry](Registration-Guide).

### Why use a Schema?
1.  **Type Safety**: Prevents setting a string to a field that expects a number.
2.  **Typo Protection**: Setting `entity.Hleath = 50` will throw an error instead of silently creating a new variable.
3.  **Efficiency**: Only fields marked `Replicate = true` are sent over the network.

---

## 🔧 Core Methods

### `UpdateEntity(callerId)`
This is the most important method. It **commits** all your property changes.
*   **Stage**: Setting `entity.Health = 100` does not change the entity's internal "Data" table immediately. It goes into a "Pending" table.
*   **Commit**: Calling `UpdateEntity()` moves "Pending" to "Data" and starts the replication process.
*   **Returns**: `true` if changes were committed; `false` if the entity is locked or no changes were found.

### `AcquireLock(callerId) / ReleaseLock(callerId)`
Enables simple concurrency control.
*   When locked, any `UpdateEntity()` call that does not provide the matching `callerId` will be rejected.
*   **Edge Case**: If a system crashes while holding a lock, the entity remains un-mutable. Always use a `pcall` or a timeout when using locks.

### `Manage(object)`
Similar to the StateMachine version, this tracks objects for cleanup.
*   If the underlying `entity.Instance` is destroyed, the Entity proxy calls `Destroy()` on all managed objects automatically.

---

## ⚡ The `ApplyChanges` Lifecycle

When `UpdateEntity()` is called (on the Server) or a replication packet arrives (on the Client), the `ApplyChanges(changes)` method is invoked.

### Internal Order of Operations:
1.  **Server**: Logic mutates proxy fields.
2.  **Server**: `UpdateEntity()` is called.
3.  **Server**: `ApplyChanges` runs (Server-side side effects).
4.  **Network**: Snapshot is sent to clients.
5.  **Client**: Proxy updates its internal table.
6.  **Client**: `ApplyChanges` runs (Visual updates, animations).

```lua
function MyEntity:ApplyChanges(changes)
    -- 'changes' contains ONLY the keys that were modified in this transaction
    if changes.Health then
        print("Health changed to:", self.Health)
        if RunService:IsClient() then
            self:AnimateHealthBar() -- Visuals only run on client
        end
    end
end
```

---

## 💾 Persistence (DataStores)

BaseEntity integrates directly with the framework's persistence layer.

### How to Persist Data:
1.  In the Registry, mark properties with `Persist = true`.
2.  Assign a `PersistenceKey` when creating the entity.
3.  The framework will automatically handle the `Serialize` (data → table) and `Deserialize` (table → property) flow.

```lua
-- Registry Entry
Score = { Type = "number", Persist = true, Replicate = true }
```

> [!IMPORTANT]
> **Data Stripping**: When an entity is serialized for saving, the framework automatically ignores any field not marked with `Persist = true` in the schema. This ensures your DataStore entries stay small and relevant.

---

## 🧩 Internal Mechanics: The Metadata Proxy

Entities use a double-metatable approach:
1.  The **Instance Proxy**: Intercepts `__index` and `__newindex`.
2.  The **Private Store**: Holds `Data`, `Pending`, `Context`, and `Schema`.

### Transactional Guardrails
If you attempt to set `entity.SomeField = "Value"` but `SomeField` is not in the schema, the framework will:
1.  Check if `SomeField` exists in your **Implementation Module** (as a method).
2.  Check if it's a reserved framework field.
3.  Throw a "Property not found in schema" error.

This strictness is what makes RBXStateMachine projects stable at 100k+ lines of code.

---

## 🗑️ Destruction

An Entity is destroyed if:
1.  `entity:Destroy()` is called manually.
2.  `entity.Instance` is removed from the DataModel (parent becomes nil).
3.  The Server calls `Orchestrator.DeleteEntity(id)`.

Upon destruction, the `entity.Destroyed` signal fires, allowing other systems (like FSMs) to stop their logic.
