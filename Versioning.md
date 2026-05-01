# Versioning

Comprehensive guide to RBXStateMachine's runtime entity versions, in-memory history, and how that differs from persistence-envelope versioning.

> [!IMPORTANT]
> **Audit scope (2026-05):** This page was verified against:
> - `FSM/Orchestrator/Core/Factory/BaseEntity.luau`
> - `FSM/Orchestrator/Core/Factory/init.luau`
> - `FSM/Orchestrator/init.luau`
> - `FSM/Orchestrator/Core/Factory/PersistenceManager/EntityPersistence.luau`
>
> There are **two separate version systems** in the audited source:
> 1. **Runtime entity versioning** — `entity._privateProperties.Version`, packet `_v`, `_versionHistory`
> 2. **Persistence envelope versioning** — JSON field `version = 1` written by `EntityPersistence.encodePayload(...)`
>
> They are not automatically linked.

---

## 🎯 Overview

Every successful `BaseEntity:UpdateEntity()` commit increments a runtime version counter. That version:

- becomes `entity.Version` via proxy access,
- is appended to outgoing replication payloads as `_v`,
- is recorded in `_versionHistory`,
- is used by clients to reject stale deltas.

Separately, every persistence save writes a JSON envelope with:

```json
{ "version": 1, "updatedAt": 1706240000, "data": { ... }, "meta": { ... } }
```

That persistence `version` is currently a fixed marker, not a runtime conflict token.

---

## 🧭 Version Domains

| Domain | Storage location | Incremented by | Used for |
| :--- | :--- | :--- | :--- |
| Runtime entity version | `entity._privateProperties.Version` | `BaseEntity:UpdateEntity()` | ordering commits and replication packets |
| Replication packet version | `changes._v` | server `UpdateEntity()` / snapshot seeding | stale-packet rejection on clients |
| Version history | `entity._privateProperties._versionHistory` | server commits + client inbound delta apply | debugging / diff inspection |
| Persistence envelope version | JSON `version` field | `EntityPersistence.encodePayload(...)` | static envelope marker only |

---

## 🔧 Exact Runtime Structures

### Runtime version counter

```luau
privateProperties.Version = 0 :: number
```

- Starts at `0` for new entities.
- Increments only on successful `UpdateEntity()`.
- Can be seeded from `InitialData._v` during snapshot create / pooled reuse.

### Version history buffer

```luau
privateProperties._versionHistory = {} :: {
    {
        Version: number,
        Time: number,
        Changes: {
            [string]: {
                From: any,
                To: any,
            },
        },
    },
}
privateProperties._versionHistoryMax = 50
```

- `Time` uses `os.clock()`.
- History is capped at **50** entries.
- Oldest entries are removed FIFO when the cap is exceeded.
- Pool reuse clears the history.

Example entry:

```lua
{
    Version = 12,
    Time = 1532.443,
    Changes = {
        Health = { From = 80, To = 65 },
        LastDamagedBy = { From = nil, To = "NPC_09" },
    },
}
```

---

## 🔼 Version Bump Flow

```text
┌─────────────────────────────────┐
│ Schema writes staged in Pending │
└───────────────┬─────────────────┘
                ▼
┌────────────────┐
│ UpdateEntity() │
└───────┬────────┘
        ▼
┌────────────────────────────────┐
│ Build history snapshot From->To│
└───────────────┬────────────────┘
                ▼
┌────────────────────────┐
│ Commit Pending into Data │
└───────────────┬────────┘
                ▼
┌────────────────────────┐
│ Clear Pending / cache  │
└───────────────┬────────┘
                ▼
┌───────────────┐
│ Version += 1  │
└───────┬───────┘
        ▼
┌──────────────────────┐
│ changes._v = Version │
└──────────┬───────────┘
           ▼
┌──────────────────────────────┐
│ Append _versionHistory entry │
└──────────────┬───────────────┘
               ▼
┌────────────────────────────────────┐
│ StateUpdated:Fire(changes, changedKeys) │
└──────────────────┬─────────────────┘
                   ▼
┌───────────────────────────────────────┐
│ Server replication listener broadcasts _v │
└───────────────────────────────────────┘
```

---

## 🧱 `BaseEntity:UpdateEntity(lockingCallerId: string?) -> boolean`

This is the only built-in place where runtime version bumps occur.

### Exact order of operations

1. Validate:
   - `IsValid == true`
   - entity not locked by another caller
   - pending changes exist
   - entity is mutable
2. Snapshot pending keys.
3. Build `historySnapshot` with `{ From, To }` values **before** commit.
4. Copy pending values into committed `Data`.
5. Clear `Pending`, `_pendingKeys`, `_cache`.
6. Increment `Version`.
7. Set `changes._v = Version`.
8. Append `_versionHistory` entry.
9. Fire `StateUpdated(changes, changedKeys)`.
10. Call `ApplyChanges(visualChanges)` with `_v` stripped out.

### Important edge cases

- Failed validation means **no version bump**.
- `Deserialize(...)` alone does **not** bump version.
- Nil-clears are preserved in history because `_pendingKeys` tracks them explicitly.

---

## 📚 `_versionHistory` on Server and Client

### Server-side population

During `UpdateEntity()` the server records a history entry for every successful commit.

### Client-side population

When a client receives a valid replicated delta, `Orchestrator.init.luau` also appends a history entry locally before writing incoming fields into `Data`.

That means each client mirror keeps its own last-50 diff ring buffer for the subset of changes it actually received.

### What history is good for

- debug HUDs,
- audit trails,
- local rollback tools you write yourself,
- detecting noisy fields,
- understanding why a mirror jumped from one value to another.

### What history is **not**

- persisted to DataStore,
- automatically replicated in full,
- authoritative across servers,
- a built-in undo system.

---

## 🛰️ Replication Versioning and Conflict Resolution

### Server broadcast

Every replicated entity packet includes `_v`:

```lua
{ HP = 42, State = "Aggro", _v = 15 }
```

### Client acceptance rules

When a client receives `changes` for an existing entity:

1. read `newVersion = changes._v`,
2. compare to current local version,
3. drop packet if `newVersion <= currentVersion`,
4. warn if `newVersion - currentVersion > 1`,
5. accept packet and update local `Version` otherwise.

### Practical conflict policy

| Situation | Outcome |
| :--- | :--- |
| duplicate packet | dropped |
| out-of-order older packet | dropped |
| newer packet with version gap | accepted, warning logged |
| same-field writes on server across multiple commits | last accepted `_v` wins on client |
| rate-limited coalesced packet | intermediate versions may be skipped; latest state wins |

This is effectively **server-authoritative last-write-wins with stale-packet rejection**.

---

## 🤝 Optimistic Concurrency

RBXStateMachine gives you the primitives for optimistic concurrency, but not a single built-in CAS helper.

### Pattern 1: Entity-local optimistic check

Capture a version, do work, then verify the entity did not change before committing.

```lua
local observedVersion = entity.Version
local nextHealth = math.max((entity.Health or 0) - 10, 0)

if entity.Version ~= observedVersion then
    return false, "StaleEntityRead"
end

entity.Health = nextHealth
local ok = entity:UpdateEntity()
return ok
```

Use this when your code performs multi-step logic and wants to abort if another system committed first.

### Pattern 2: Lock + version for stricter serialization

`BaseEntity` also exposes:

```luau
BaseEntity:AcquireLock(callerId: string) -> boolean
BaseEntity:ReleaseLock(callerId: string) -> boolean
```

Example:

```lua
local opId = "Damage:" .. tostring(os.clock())
if not entity:AcquireLock(opId) then
    return false, "Busy"
end

local startVersion = entity.Version
entity.Health = math.max((entity.Health or 0) - 25, 0)
local ok = entity:UpdateEntity(opId)
entity:ReleaseLock(opId)

if ok then
    print("Committed version", entity.Version, "from", startVersion)
end
```

### Pattern 3: DataStore-level optimistic concurrency

`EntityPersistence:Update(...)` delegates to Roblox `UpdateAsync`, which is itself an optimistic read-modify-write loop at the key level.

```lua
controller:Update("Player_123", function(data)
    data.Coins = (data.Coins or 0) + 50
    return data
end)
```

That protects the stored payload against concurrent writers at the DataStore key, but it does **not** use `entity.Version` or `_versionHistory`.

---

## 🧨 Conflict Resolution Rules You Should Design Around

### Runtime entity conflicts

If two server systems race to mutate the same entity:

- whoever successfully commits later gets the higher version,
- clients converge to the highest version they receive,
- without locks, shared `Pending` state can still interleave before commit.

**Recommendation:** use `AcquireLock(...)` when multiple subsystems may stage writes concurrently.

### Client/server conflicts

Clients should treat replicated entity data as read-only mirrors.

- local speculative writes are overwritten by the next accepted `_v`,
- there is no client-originated entity-state merge path,
- use `ServerCommandEntity(...)` to request mutation instead of editing mirror data.

### Snapshot vs live delta conflicts

Late joiners can receive deltas before their snapshot-created mirror exists.

Conflict resolution is:

1. buffer packets,
2. create entity from snapshot,
3. sort buffered packets by `_v`,
4. apply only versions newer than the snapshot's `_v`.

---

## 💾 Persistence Versioning

### What `EntityPersistence` writes

```lua
HttpService:JSONEncode({
    version = 1,
    updatedAt = os.time(),
    data = data,
    meta = meta or {},
})
```

### Important distinction

- **Runtime version** (`entity.Version`) changes constantly.
- **Envelope version** (`version`) is currently fixed at `1`.

So if you need persistence-schema migration dispatch, you should embed your own version field inside `data`.

### Recommended persistence schema version pattern

```lua
function PlayerEntity:Serialize()
    local data = self.Super:Serialize()
    data._schemaVersion = 3
    return data
end

function PlayerEntity:Deserialize(data)
    local v = data._schemaVersion or 1

    if v < 2 and data.Level ~= nil and data.Experience == nil then
        data.Experience = data.Level * 1000
        data.Level = nil
    end

    if v < 3 and data.Mana ~= nil and data.Energy == nil then
        data.Energy = data.Mana
        data.Mana = nil
    end

    data._schemaVersion = nil
    self.Super:Deserialize(data)
end
```

That custom `_schemaVersion` is where you should perform schema migration dispatch, not the envelope-level `version` field.

---

## 🧩 Edge Cases

1. **`Deserialize(...)` does not change runtime version.** It stages values but does not increment `Version`.
2. **Snapshot create can seed version without a commit.** `InitialData._v` is copied into `pp.Version` when the entity is created from snapshot/initial data.
3. **Pool reuse resets version state.** Reused pooled entities clear `_versionHistory` and reset `Version` to `0` unless reseeded by `InitialData._v`.
4. **History timestamps are process-local.** `os.clock()` is good for relative ordering inside a server/client process, not for cross-server wall-clock analysis.
5. **Gap warnings do not mean rollback happened.** They only mean the client skipped one or more intermediate versions.
6. **There is no built-in rollback API.** You can inspect `_versionHistory`, but restoring old values is your own code.

---

## 🚀 Real Code Examples

### Example 1: Inspect the last few diffs

```lua
for _, entry in ipairs(entity._privateProperties._versionHistory) do
    print("v" .. entry.Version, entry.Time)
    for key, diff in pairs(entry.Changes) do
        print("  ", key, diff.From, "->", diff.To)
    end
end
```

### Example 2: Abort on stale read

```lua
local seenVersion = entity.Version
local newState = "Flee"

-- expensive decision-making here ...

if entity.Version ~= seenVersion then
    return false, "StateChangedWhileThinking"
end

entity.State = newState
return entity:UpdateEntity()
```

### Example 3: Use versioned replication for UI

```lua
function HealthBarEntity:ApplyChanges(changes)
    if changes.Health ~= nil then
        self.Context.Bar.Size = UDim2.fromScale(changes.Health / self.MaxHealth, 1)
        self.Context.VersionLabel.Text = "v" .. tostring(self.Version)
    end
end
```

---

## 🔗 See Also

- [Replication Pipeline](Replication-Pipeline) — packet `_v`, stale-packet rejection, snapshot replay
- [API: EntityPersistence](API-EntityPersistence) — persistence envelope and `UpdateAsync`
- [API: DataStoreHandler](API-DataStoreHandler) — raw DataStore retry surface
- [Pooling Strategy](Pooling-Strategy) — pooled reuse resets version state
