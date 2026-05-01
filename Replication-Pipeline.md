# Replication Pipeline

End-to-end walkthrough of how a server-side `UpdateEntity()` commit propagates to every connected client's mirror entity.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects the replication wiring in `FSM/Orchestrator/Core/Factory/init.luau` (lines 390–499), the client-side handler in `FSM/Orchestrator/init.luau` (lines 462–584), and the schema contract in `FSM/Orchestrator/Core/Factory/BaseEntity.luau`.

---

## 🎯 Overview

Every `BaseEntity` carries a schema — a field-by-field definition of what the entity stores. Fields marked `Replicate = true` in that schema are the only fields that ever cross the network. When the server commits a change via `UpdateEntity()`, the framework automatically:

1. Increments the entity's internal `Version` counter.
2. Filters the changed set to `Replicate = true` fields only.
3. Appends the version stamp (`_v`) to the payload.
4. Broadcasts the delta to all clients via `EntityUpdateEvent:FireAllClients`.

On the client, the incoming delta is validated against the entity's local schema copy, applied to `_privateProperties.Data`, and forwarded to `ApplyChanges` so the entity can update its visual representation (Part colors, BillboardGui text, etc.).

Because only deltas travel over the wire — not full entity snapshots — bandwidth scales with the *number of changed fields per commit*, not with the entity's total schema size.

---

## 📚 Concepts / Patterns

### Pattern 1: The `Replicate` Flag

Each schema field is declared as a `PropertyDef` table inside `DefineSchema`. Setting `Replicate = true` opts that field into the pipeline.

```lua
-- Inside an entity class (server or shared module)
function DoorEntity:Initialize()
    self:DefineSchema({
        IsOpen    = { Type = "boolean", Default = false, Replicate = true  },
        LastActor = { Type = "string",  Default = "",    Replicate = true  },
        _DebugTag = { Type = "string",  Default = "",    Replicate = false }, -- server-only
    })
end
```

> [!NOTE]
> Fields without `Replicate = true` are invisible to clients. Use this to keep server-only bookkeeping fields (debug tags, persistence keys, internal counters) off the wire entirely.

---

### Pattern 2: Server Commit Flow

```
entity.IsOpen = true
entity.LastActor = player.Name
entity:UpdateEntity()
```

Internally `UpdateEntity()`:

1. **Validates** — entity must not be destroyed, must not be locked by another caller, must have pending changes, and must have an `ApplyChanges` override.
2. **Increments version** — `_privateProperties.Version += 1`.
3. **Stamps changes** — appends `changes._v = Version` to the pending changes table.
4. **Fires `StateUpdated`** — the signal carries `(changes, changedKeys)`.
5. **Calls `ApplyChanges(changes)`** — your entity receives the changes table (with `_v` stripped) to perform any local server-side side effects (logging, physics updates).

The `Factory` has connected its own listener to `StateUpdated` during `CreateEntity`. That listener:

1. Walks every key in `changes`, skipping `_v`.
2. For each key, checks `Schema[key].Replicate`. Non-replicated keys are dropped.
3. If `Definition.Replication.Enabled == false`, the entire entity is skipped.
4. If `Definition.Replication.RateLimit` is set (updates per second), rate-limited fields go into a `Pending` buffer that flushes on its own loop; non-rate-limited fields go into `processNow`.
5. Appends `_v = entity.Version` to the broadcast packet.
6. Calls `NetworkManager.BroadcastEntityUpdate(entityId, packet)` → `EntityUpdateEvent:FireAllClients(entityId, packet)`.

```
UpdateEntity()
  └─ _privateProperties.Version += 1
  └─ StateUpdated:Fire(changes)
       └─ Factory listener
            └─ filter: Replicate=true keys only
            └─ attach _v
            └─ BroadcastEntityUpdate(entityId, { IsOpen=true, LastActor="Alice", _v=7 })
```

---

### Pattern 3: Wire Format

The packet sent via `EntityUpdateEvent` is a flat table:

```
{ [fieldName]: value, ..., _v: number }
```

| Key | Type | Description |
| :--- | :--- | :--- |
| `fieldName` (1…N) | `any` | Only fields with `Replicate = true` that changed in this commit |
| `_v` | `number` | Version stamp of this commit on the server entity |

Example packet for the door entity above:

```lua
{ IsOpen = true, LastActor = "Alice", _v = 7 }
```

The `EntityId` is passed as the **first** positional argument to `FireAllClients`, **not** inside the table. Clients receive `(entityId: string, changes: table)`.

---

### Pattern 4: Client Receiver and `ApplyChanges`

The Orchestrator's client-side initialization connects `EntityUpdateEvent.OnClientEvent`. For each incoming packet:

1. **Entity lookup** — if the entity doesn't exist locally yet (late-join race), the packet is buffered in `_pendingUpdates[entityId]` (capped at 64 packets per entity) and replayed after the entity is created.
2. **Version check** — `if newVersion <= currentVersion then return end`. Older or duplicate packets are discarded immediately.
3. **Version gap warning** — if `newVersion - currentVersion > 1`, a `WARN` is logged: `"Entity X version gap: jumped from vN to vM"`. This signals lossy replication (packets dropped or arrive out of order).
4. **Schema validation** — each key in the packet is checked against the local `Schema`:
   - Unknown keys (not in schema) → `WARN` logged, field dropped.
   - Type mismatch (e.g., sent `number`, schema says `boolean`) → `WARN` logged, field dropped. Exception: `Instance` subtypes are validated with `:IsA`.
5. **Data write** — validated fields are written to `entity._privateProperties.Data[key]`.
6. **`ApplyChanges` call** — `_v` is stripped from the changes table, then `entity:ApplyChanges(changes)` is called. Your client-side entity overrides this to update visuals.

```lua
-- Client-side entity override
function DoorEntity:ApplyChanges(changes)
    if changes.IsOpen ~= nil then
        self.Instance.Door.CFrame = changes.IsOpen
            and OPEN_CFRAME
            or CLOSED_CFRAME
    end
end
```

> [!IMPORTANT]
> `ApplyChanges` on the **client** is where all visual and physical side effects must live. Do not call `UpdateEntity()` inside `ApplyChanges` — it creates an infinite loop.

---

### Pattern 5: Out-of-Order Rejection

Roblox `RemoteEvent` does **not** guarantee delivery order across separate `FireAllClients` calls. The version stamp is the guard:

- Each client tracks `entity.Version` (the last successfully applied version).
- Any packet with `_v <= entity.Version` is discarded.
- Packets with a gap (`_v > entity.Version + 1`) are applied but trigger a `WARN`.

This means replication is **eventually consistent** under packet loss, and **monotone** — state never regresses to an older version. If two commits happen in rapid succession, the client may miss the intermediate state and jump directly to the latest.

---

### Pattern 6: Sanitization Depth Limit

Before any payload leaves the server, tables are sanitized recursively. The maximum nesting depth is:

```
Settings.Orchestrator.MaxSanitizationDepth = 8   -- FSM/Orchestrator/Core/Settings.luau
```

Tables nested deeper than 8 levels are silently truncated. Keep replicated schema fields **primitive** (booleans, numbers, strings, `Vector3`, `CFrame`) or shallow tables. Deeply nested structures will arrive corrupted on the client with no error.

---

### Pattern 7: Rate-Limited Replication

If an entity's `Definition.Replication.RateLimit` is set (e.g., `10` = 10 updates per second), changed fields are batched into a `Pending` buffer and flushed at most `RateLimit` times per second instead of immediately. This prevents high-frequency state machines (e.g., an NPC moving every frame) from flooding the network.

Fields with no rate limit are sent immediately in `processNow`. Fields subject to a rate limit go into `processLater`. Both paths include the `_v` stamp.

---

### Pattern 8: Late-Joiner Snapshot Pulling

When a new client connects, `SyncEntitiesFromServer()` fires a `ServerRequest("RequestEntitySnapshot")`. The server handler (`RegisterCallbacks` in `init.luau`) iterates all live entities, extracts only `Replicate = true` fields, and returns a snapshot array:

```lua
{
  { Id = "Door_01", ClassName = "DoorEntity", Instance = <Model>, Data = { IsOpen = false, _v = 3 }, Version = 3 },
  -- ...
}
```

The client uses this snapshot to create mirror entities via `Factory.CreateEntity` with `InitialData`. Because entities may have accumulated `_pendingUpdates` while the snapshot was in-flight, those buffered packets are drained and replayed after the entity is created.

---

## ✅ Best Practices

- **Only replicate what the client renders or needs for UI.** Every `Replicate = true` field adds to every broadcast. Server-only bookkeeping fields (`_PersistenceKey`, `_DebugTag`, internal counters) must have `Replicate = false` or be omitted from the schema entirely.
- **Keep schema fields primitive.** Use `boolean`, `number`, `string`, `Vector3`, `CFrame` — types that serialize cheaply. Avoid `Instance` references in replicated fields; send the `Instance.Name` or a stable ID instead, and resolve the reference client-side.
- **Batch via a single `UpdateEntity()` per logical tick.** Every call to `UpdateEntity()` triggers a separate broadcast. If you update five fields, do it in one transaction: assign all five, then call `UpdateEntity()` once. See [Best-Practices](Best-Practices) for the batch commit pattern.
- **Use `RateLimit` for high-frequency entities.** NPC positions, health bars, and counters that change every frame should carry a `RateLimit` on their entity's `Definition.Replication` so clients receive at most N packets per second.
- **Override `ApplyChanges` on the client.** An entity without an `ApplyChanges` override is immutable — `UpdateEntity()` will fail. Every entity that replicates state must implement `ApplyChanges` to consume the delta on both server and client.
- **Check the `Version` property, not field equality, to detect stale data.** The version stamp is the canonical ordering signal; field values may be equal across versions if multiple commits carry the same value.

---

## ❌ Anti-Patterns

- **Replicating large blob fields** (e.g., a `CFrame` matrix per bone, a full serialized inventory table, a map of player data) because each packet has Roblox's per-remote size ceiling (~900 KB) and the sanitization depth cap of 8. Send identifiers and let the client reconstruct.
- **Per-property commits** — calling `UpdateEntity()` once per field change (e.g., inside a loop) because each call produces a separate `FireAllClients` packet. Assign all fields first, then commit once.
- **Mass schema replication** — marking every field `Replicate = true` "just in case" inflates every broadcast. Audit your schema; default new fields to `Replicate = false` and only opt in when the client genuinely uses the value.
- **Replicating non-essential debug fields** — fields like `_LastStateChange`, `_DebugReason`, or `_InternalCounter` have no client rendering purpose. Keeping them unreplicated saves bandwidth on every entity update for the lifetime of the game session.
- **Calling `UpdateEntity()` inside `ApplyChanges`** — this creates an infinite loop: commit → `ApplyChanges` → commit → … . Apply visual changes only; do not mutate entity state from within `ApplyChanges`.
- **Sending `Instance` references as replicated field values** — `Instance` objects do not serialize cleanly across the boundary in all cases. Prefer a string identifier and resolve the `Instance` client-side by name or from the entity's `Context.Instance`.

---

## 🚨 Common Mistakes

1. **Version gap warnings in production** — seeing `"Entity X version gap: jumped from v3 to v5"` in the log means a packet was dropped or arrived out of order. This is usually caused by high-frequency updates without a `RateLimit`. Add `Definition.Replication.RateLimit = 20` (or similar) to throttle the entity.

2. **`ApplyChanges` not called on client** — if the entity was created on the server with `Replicate = true` fields but the client-side class doesn't override `ApplyChanges`, `UpdateEntity()` will fail server-side (entity is treated as immutable). Ensure client and server share the same entity class module.

3. **Buffered updates never drained** — if the client receives `EntityUpdateEvent` for an entity that never gets created (because the entity class isn't registered or `SyncEntitiesFromServer` fails), the `_pendingUpdates` buffer fills to 64 packets and then oldest entries are dropped. Check that all entity classes compile correctly on the client.

4. **Snapshot race condition** — `SyncEntitiesFromServer()` calls `ServerRequest("RequestEntitySnapshot")`, which blocks the calling thread until the server responds. If the server is still initializing when the client connects, the snapshot may be empty. Guard with a retry or ensure server initialization completes before `Players.PlayerAdded` fires.

5. **Mutating `_privateProperties.Data` directly on the client** — the client's entity data is a mirror. Writing to it directly (bypassing the replication pipeline) creates a divergence that will be overwritten by the next incoming packet. Always treat client entity data as read-only; use `ServerCommandEntity` to request server-side mutations.

6. **Assuming `ApplyChanges` receives all fields** — `ApplyChanges` only receives the *delta* (the keys that changed in this commit), not the full entity state. If you need the full state, read from `self` via the entity proxy (e.g., `self.IsOpen`) rather than from the `changes` table.

---

## 🗺️ Full Round-Trip Diagram

```
SERVER                                          CLIENT(S)
──────                                          ─────────
entity.HP = 42
entity:UpdateEntity()
  └─ Version: 4 → 5
  └─ StateUpdated:Fire({ HP=42, _v=5 })
       └─ Factory listener
            └─ Schema check: HP.Replicate = true ✓
            └─ processNow = { HP=42, _v=5 }
            └─ BroadcastEntityUpdate("NPC_01", { HP=42, _v=5 })
                 └─ EntityUpdateEvent:FireAllClients("NPC_01", { HP=42, _v=5 })
                                                          │
                                          EntityUpdateEvent.OnClientEvent
                                            entityId = "NPC_01"
                                            changes  = { HP=42, _v=5 }
                                            │
                                            ├─ entity found? yes
                                            ├─ newVersion (5) > currentVersion (4)? yes
                                            ├─ gap > 1? no
                                            ├─ schema["HP"] exists? yes, Type="number" ✓
                                            ├─ entity._privateProperties.Data["HP"] = 42
                                            ├─ strip _v → visualChanges = { HP=42 }
                                            └─ entity:ApplyChanges({ HP=42 })
                                                 └─ HealthBar:SetValue(42)
```

---

## 🔗 See Also

- [API-NetworkManager](API-NetworkManager) — the four remotes, RPC registration, and EventBus API reference
- [API-BaseEntity](API-BaseEntity) — `UpdateEntity`, `ApplyChanges`, schema `PropertyDef`, `Replicate` flag
- [API-Orchestrator](API-Orchestrator) — `CreateEntity`, `RegisterComponents`, client sync behavior
- [Performance-Tuning](Performance-Tuning) — rate limiting, payload sizing, and scheduler budget
