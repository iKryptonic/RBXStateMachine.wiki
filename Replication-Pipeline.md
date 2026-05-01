# Replication Pipeline

End-to-end audit of how RBXStateMachine moves entity intent and state between client and server.

> [!IMPORTANT]
> **Audit scope (2026-05):** This page was verified against:
> - `FSM/Orchestrator/init.luau`
> - `FSM/Orchestrator/Core/Factory/init.luau`
> - `FSM/Orchestrator/Core/Factory/BaseEntity.luau`
> - `FSM/Orchestrator/Core/NetworkManager.luau`
> - `FSM/Orchestrator/Core/Settings.luau`
>
> There are **three distinct network paths** in the audited source:
> 1. **Client → Server commands** via `EntityCommandEvent:FireServer(...)`
> 2. **Server → Client lifecycle commands** via `EntityCommandEvent:FireAllClients(...)`
> 3. **Server → Client state deltas** via `EntityUpdateEvent:FireAllClients(...)`
>
> Snapshot sync is a fourth bootstrap path using `OrchestratorFunction:InvokeServer(...)` with request name `"RequestEntitySnapshot"`.

---

## 🎯 Overview

RBXStateMachine is **server authoritative**.

Clients do **not** directly replicate entity state upstream. Instead, they send **commands** to the server. The server mutates the authoritative entity, calls `UpdateEntity()`, and the framework broadcasts a filtered delta back out to clients.

### The high-level rules

- Only schema fields with `Replicate = true` are sent to clients.
- Every committed entity update gets a runtime version stamp `_v`.
- Clients reject stale or duplicate packets where `_v <= currentVersion`.
- Late-join clients pull a snapshot first, then replay buffered deltas.
- Entity creation/pooling/destruction is replicated on `EntityCommandEvent`, not `EntityUpdateEvent`.

---

## 🛣️ Replication Channels

| Direction | Transport | Entry point | Payload |
| :--- | :--- | :--- | :--- |
| Client → Server | `EntityCommandEvent` | `Orchestrator.ServerCommandEntity(...)` | `(entityId, command, ...args)` |
| Server → Client | `EntityUpdateEvent` | `NetworkManager.BroadcastEntityUpdate(...)` | `(entityId, changes)` |
| Server → Client | `EntityCommandEvent` | `NetworkManager.BroadcastEntityCommand(...)` | lifecycle + custom commands |
| Client → Server (sync request) | `OrchestratorFunction` | `NetworkManager.ServerRequest(...)` | `("AppRequestSync", requestName, ...args)` |
| Client → Server (async request) | `OrchestratorEvent` | `NetworkManager.ServerRequestAsync(...)` | `("AppRequestAsync", requestName, ...args)` |

---

## 🔧 Key Signatures

```luau
Orchestrator.ServerCommandEntity(entityId: string, command: string, ...: any) -> ()
Orchestrator.RegisterEntityCommandCallback(entityId: string, command: string, handler: (Player, ...any) -> ()) -> boolean

BaseEntity:UpdateEntity(lockingCallerId: string?) -> boolean
NetworkManager.BroadcastEntityUpdate(entityId: string, changes: { [string]: any }) -> ()
NetworkManager.BroadcastEntityCommand(entityId: string, command: string, ...: any) -> ()

NetworkManager.ServerRequest(requestName: string, ...: any) -> any
```

---

## 📦 Wire Formats

### 1. Entity delta (`EntityUpdateEvent`)

```lua
(entityId: string, changes: {
    [fieldName]: any,
    _v: number,
})
```

- `changes` contains only fields that changed in that commit **and** have `Replicate = true`.
- `_v` is the authoritative entity version after the commit.

Example:

```lua
"Door_01", { IsOpen = true, LastActor = "Alice", _v = 7 }
```

### 2. Entity lifecycle command (`EntityCommandEvent`)

```lua
(entityId: string, action: string, data: any?)
```

Built-in lifecycle actions used by `Orchestrator.init.luau`:

- `"OnEntityCreated"`
- `"OnEntityPooled"`
- `"OnEntityDestroyed"`

`OnEntityCreated` data shape:

```lua
{
    EntityId = "Door_01",
    EntityClassName = "DoorEntity",
    InitialData = { IsOpen = false, _v = 3 },
}
```

### 3. Snapshot item (`RequestEntitySnapshot` response)

```lua
{
    Id = "Door_01",
    ClassName = "DoorEntity",
    Instance = <Instance?>,
    Data = { IsOpen = false, _v = 3 },
    Version = 3,
}
```

---

## 🔁 Main Round Trip (Client Intent → Server Commit → All Clients)

```text
  Client          NetworkManager        Server handler         Server entity      Factory replication listener      All clients
    │                    │                     │                     │                           │                        │
    │── ServerCommandEntity("Door_01", "Open") ─→│                 │                     │                           │                        │
    │                    │── EntityCommandEvent:FireServer("Door_01", "Open") ─→│        │                           │                        │
    │                    │                     │── Registered command callback runs           │                           │                        │
    │                    │                     │── mutate fields ───────────────────────────→│                           │                        │
    │                    │                     │── UpdateEntity() ──────────────────────────→│                           │                        │
    │                    │                     │                     │── Version += 1; changes._v = Version              │                        │
    │                    │                     │                     │── StateUpdated:Fire(changes, changedKeys) ──────→│                        │
    │                    │                     │                     │                           │── keep only Replicate=true keys
    │                    │                     │                     │                           │── BroadcastEntityUpdate("Door_01", packet) ─→│
    │                    │── EntityUpdateEvent:FireAllClients("Door_01", packet) ───────────────────────────────────────────────────────→│
    │                    │                     │                     │                           │                        │── reject stale versions, validate schema/types
    │                    │                     │                     │                           │                        │── write Data
    │                    │                     │                     │                           │                        │── ApplyChanges(visualChanges)
```

---

## ⬆️ Client → Server Path

### `Orchestrator.ServerCommandEntity(entityId, command, ...)`

On the client, this is the standard way to ask the server to mutate an entity.

```lua
Orchestrator.ServerCommandEntity("Door_01", "Open")
```

Internally it calls:

```lua
NetworkManager.EntityCommandEvent:FireServer(entityId, command, ...)
```

### Server-side dispatch

`NetworkManager._RegisterServerListeners()` listens for `EntityCommandEvent.OnServerEvent` and routes the call to a registered handler table:

```lua
handlers = NetworkManager.EntityCommandCallbacks[entityId]
handlers[command](player, ...)
```

You register those handlers with:

```lua
Orchestrator.RegisterEntityCommandCallback(entityId, command, handler)
```

### Important constraint

This path only sends **intent**. It does not mutate replicated state by itself. Your server callback must:

1. find the entity,
2. mutate schema fields,
3. call `entity:UpdateEntity()`,
4. let the server→client delta path do the rest.

---

## ⬇️ Server → Client Delta Path (`EntityUpdateEvent`)

### Step 1: server entity commits

`BaseEntity:UpdateEntity()`:

1. validates entity state,
2. copies pending writes into committed `Data`,
3. increments `Version`,
4. appends `_v` to the outgoing `changes` table,
5. records `_versionHistory`,
6. fires `StateUpdated(changes, changedKeys)`.

### Step 2: factory listener filters replicated fields

When `Factory.CreateEntity(...)` wires the entity lifecycle, it attaches a `StateUpdated` listener on the server.

That listener:

- aborts if the entity is invalid or the lifecycle token no longer matches,
- aborts if `Definition.Replication.Enabled == false`,
- iterates `changes`, skipping `_v`,
- keeps only schema fields where `def.Replicate` is truthy,
- either sends immediately or stores in a rate-limited pending buffer,
- appends `_v = entity.Version` right before broadcast.

### Step 3: broadcast to all clients

Immediate path:

```lua
processNow._v = entity.Version
Utility.NetworkManager.BroadcastEntityUpdate(getLiveEntityId(entity), processNow)
```

Rate-limited path:

```lua
packet._v = entity.Version
Utility.NetworkManager.BroadcastEntityUpdate(getLiveEntityId(entity), packet)
```

---

## ⏱️ Rate-Limited Delta Updates

If `entity.Definition.Replication.RateLimit` is greater than `0`, replicated changes are coalesced.

### How it works

- changed replicated fields go into `ReplicationState.Pending`,
- a background loop wakes at `1 / 60` seconds,
- once enough time has elapsed (`1 / RateLimit`), it flushes the current pending packet,
- the packet gets the **current** entity version at flush time.

### Consequences

- intermediate versions can be skipped on clients,
- clients still converge to latest state because `_v` is monotonic,
- this is good for noisy entities (movement, counters, rapidly changing AI state).

> [!NOTE]
> Rate limiting is applied per entity listener, not globally across all entities.

---

## 🧊 Snapshot Sync for Late Joiners

When the client initializes, `SyncEntitiesFromServer()` runs:

```lua
local snapshot = Core.NetworkManager.ServerRequest("RequestEntitySnapshot")
```

### Server snapshot builder

`RegisterCallbacks()` on the server registers `"RequestEntitySnapshot"` and returns one record per live entity.

For each entity it:

- looks at `pp.Schema`,
- copies only `Replicate = true` fields from `pp.Data`,
- stamps `_v = pp.Version`,
- returns `Id`, `ClassName`, `Instance`, `Data`, `Version`.

### Client snapshot apply

For each snapshot record the client:

1. resolves the entity class,
2. calls `Factory.CreateEntity({ EntityClass, EntityId, Context = { Instance = data.Instance }, InitialData = data.Data })`,
3. lets `BaseEntity.Subclass.new(...)` pre-populate `pp.Data` and `pp.Version` from `InitialData` before `GetContext()` runs,
4. drains any buffered deltas for that entity.

---

## 🧺 Buffered Delta Replay (`_pendingUpdates`)

If a delta arrives before the entity exists locally, the client buffers it.

### Limits

- max **256** entity ids in the pending table,
- max **64** queued packets per entity,
- oldest packets are dropped when a per-entity queue exceeds `64`.

### Replay rules

When the entity is finally created (via snapshot or `OnEntityCreated`):

1. queued packets are sorted by `_v`,
2. each packet is applied only if `_v > currentVersion`,
3. schema/type validation runs before writing fields,
4. `_v` is stripped before `ApplyChanges(...)`.

This is the bridge between “snapshot state” and “live stream of deltas”.

---

## 🏷️ Entity Lifecycle Replication (`EntityCommandEvent`)

Lifecycle replication does **not** use `EntityUpdateEvent`.

### `OnEntityCreated`

Sent by `Factory.CreateEntity(...)` on the server with replicated `InitialData`.

Client behavior:

- create local mirror entity,
- seed `InitialData`,
- replay buffered deltas if present.

### `OnEntityPooled`

Sent by `Orchestrator.PoolEntity(...)` on the server.

Client behavior:

- calls `Orchestrator.PoolEntity(entityId)` locally,
- local call does **not** rebroadcast because server broadcast is gated by `RunService:IsServer()`.

### `OnEntityDestroyed`

Sent by the destroy listener wired in `Factory.CreateEntity(...)`.

Client behavior:

- calls `Orchestrator.DeleteEntity(entityId)` locally.

---

## 🔁 StateChanged Replication for State Machines

`Factory.CreateStateMachine(...)` wires this on the server when `ServiceManager.Enabled` is true:

```lua
newSM.StateChanged:Connect(function(newState, oldState)
    Utility.NetworkManager.BroadcastEntityCommand(
        "SyncClient",
        smId,
        "ApplyStateMachineStateChanged",
        newState
    )
end)
```

### What this means

- state-machine transitions are **not** sent over `EntityUpdateEvent`,
- they piggyback on `EntityCommandEvent`,
- the namespace is `entityId = "SyncClient"`,
- the “command” is the state-machine id (`smId`),
- extra payload currently includes `"ApplyStateMachineStateChanged"` and `newState`.

### Important audit note

The built-in lifecycle handler in `Orchestrator.init.luau` only explicitly handles:

- `OnEntityCreated`
- `OnEntityPooled`
- `OnEntityDestroyed`

So this `StateChanged` broadcast is a **lower-level hook** for custom/client listeners registered through `NetworkManager.RegisterEntityCommand(...)` or ServiceManager-side consumers. It is not part of the entity-delta path.

---

## 🛡️ Client-Side Validation and Conflict Resolution

When a client receives a delta packet for an existing entity, it applies these rules in order.

### Version rules

1. Read `newVersion = changes._v`.
2. Compare with `currentVersion = entity._privateProperties.Version or 0`.
3. If `newVersion <= currentVersion`, drop the packet.
4. If `newVersion - currentVersion > 1`, log a version-gap warning.
5. Otherwise set `entity._privateProperties.Version = newVersion`.

### Schema/type rules

For each field except `_v`:

- unknown field → warn and drop,
- type mismatch → warn and drop,
- valid field → write `entity._privateProperties.Data[k] = v`.

### Visual apply

After data writes:

```lua
local visualChanges = table.clone(changes)
visualChanges._v = nil
entity:ApplyChanges(visualChanges)
```

### Resulting conflict policy

- **Server wins**.
- **Latest version wins**.
- **Stale packets are ignored**.
- **Gap packets are accepted but warned**.

---

## ⚠️ Important Edge Cases

1. **Only replicated fields are broadcast.** Non-`Replicate` schema fields never reach clients.
2. **No recursive payload sanitization happens on the actual entity-delta path.** `NetworkManager.sanitizeForReplication(...)` is used for debug/stat snapshots, not for `BroadcastEntityUpdate(...)` payload rewriting.
3. **Snapshot data comes from committed `pp.Data`, not `Pending`.** If a server entity has staged but uncommitted writes, snapshot clients will not see them yet.
4. **`ApplyChanges(...)` receives deltas, not full state.** Read from `self` if you need the committed full state.
5. **Version gaps are expected under rate limiting or packet loss.** The client logs but still moves forward.
6. **Missing client class = stranded buffered updates.** If a client cannot resolve the entity class, queued deltas remain buffered until dropped.

---

## 🚀 Real Code Examples

### Example 1: Client asks server to open a door

**Client**

```lua
Orchestrator.ServerCommandEntity("Door_01", "Open")
```

**Server**

```lua
Orchestrator.RegisterEntityCommandCallback("Door_01", "Open", function(player)
    local door = Orchestrator.GetEntity("Door_01")
    if not door then
        return
    end

    door.IsOpen = true
    door.LastActor = player.Name
    door:UpdateEntity()
end)
```

Because `IsOpen` and `LastActor` are marked `Replicate = true`, the resulting delta is broadcast automatically.

### Example 2: A replicated entity definition

```lua
local DoorEntity = BaseEntity:Extend({
    Definition = {
        Name = "DoorEntity",
        Mutable = true,
        Replication = {
            Enabled = true,
            RateLimit = 0,
        },
        Schema = {
            IsOpen = { Type = "boolean", Default = false, Replicate = true },
            LastActor = { Type = "string", Default = "", Replicate = true },
            ServerOnlyTag = { Type = "string", Default = "", Replicate = false },
        },
    },
})
```

### Example 3: Client-side `ApplyChanges`

```lua
function DoorEntity:ApplyChanges(changes)
    if changes.IsOpen ~= nil then
        self.Context.Instance.PrimaryPart.CFrame = changes.IsOpen
            and self.Context.OpenCFrame
            or self.Context.ClosedCFrame
    end
end
```

---

## 🔗 See Also

- [Versioning](Versioning) — `_v`, `Version`, `_versionHistory`, stale-packet rejection
- [Pooling Strategy](Pooling-Strategy) — lifecycle broadcasts for pooled entities
- [API: EntityPersistence](API-EntityPersistence) — persistence auto-save after `StateUpdated`
- [API: BaseEntity](API-BaseEntity) — `UpdateEntity`, `ApplyChanges`, schema flags
