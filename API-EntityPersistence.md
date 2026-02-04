# API: EntityPersistence

The high-level manager connecting Entities to DataStores.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Method return values are tuples and Orchestrator integration includes auto-save on entity commits when `Persistent = true`.

---

## 🔧 Methods

### `Save(entity, key, metadata?)`
*   **Summary**: Serializes persistent schema fields and commits them to the database.
*   **Parameters**:
    *   `entity` (Entity): Target instance.
    *   `key` (string): DB key.
    *   `metadata` (table?): Extra data to save.
*   **Return**: `(ok: boolean, error: string?)`

#### ✅ Best Use Cases
*   **Player Progress**: Saving character stats, inventory, and quest progress.
*   **World State**: Persisting building placements, resource nodes, or dynamic world changes.
*   **Checkpoint Systems**: Saving player state at key moments.
*   **Session End**: Final save when player leaves or entity is destroyed.

#### 💡 Suggested Use Cases
*   **Auto-Save**: Periodic saves during gameplay (with throttle awareness).
*   **Achievement Unlocks**: Saving when important milestones are reached.
*   **Transaction Completion**: Saving after purchases or trades.

#### ❌ Poor Use Cases
*   **Every Property Change**: Saving after every single entity update (violates rate limits).
*   **Non-Persistent Entities**: Saving entities with no `Persist = true` fields (wastes API calls).
*   **Client-Side**: Attempting to save from client (security risk, will fail).
*   **Temporary Data**: Saving data that's only needed for current session.

### `Load(entity, key)`
*   **Summary**: Fetches data and injects it into the entity proxy.
*   **Return**: `(ok, data, error)`

> [!NOTE]
> `Load` returns `(ok: boolean, data: table?, error: string?)`.

#### ✅ Best Use Cases
*   **Player Join**: Loading saved character data when player enters game.
*   **World Initialization**: Restoring persistent world state on server start.
*   **Session Resume**: Recovering player state after disconnect and rejoin.
*   **Migration**: Loading data for validation or upgrade between game versions.

#### 💡 Suggested Use Cases
*   **Soft Reset**: Loading to check data validity before applying.
*   **Preview Systems**: Loading data to display without applying to active entity.
*   **Rollback**: Loading previous state after failed operation.

#### ❌ Poor Use Cases
*   **Every Spawn**: Loading data multiple times for same entity in short period.
*   **Without Save**: Loading when entity was never saved (returns empty data).
*   **Overwrite Pending**: Loading while entity has uncommitted changes (loses pending data).
*   **Real-time Sync**: Using as synchronization mechanism between servers (not designed for cross-server).

---

## 🚀 Orchestrator Integration

Persistence is usually handled automatically if you set `Persistent = true` in `Orchestrator.CreateEntity`.
*   **Auto-Save**:
    * On the server, persistent entities are saved on each successful commit (entity `StateUpdated`).
    * A save is also attempted during `Orchestrator.DeleteEntity(id)` for persistent entities.
*   **Key Prefixing**: Configured in [Settings](API-Settings#datastore-settings).
