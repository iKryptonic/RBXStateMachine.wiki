# API: Orchestrator

The **Orchestrator** is the microkernel of the framework. It manages the lifecycle of all entities and state machines, facilitates networking between client and server, and provides a global event bus for decoupling modules.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page was updated to reflect the current behavior of `FSM/Orchestrator/init.luau` and `FSM/Orchestrator/Core/Factory/init.luau`.

---

## 🗂️ Method Category Index

| Category | Methods |
| :--- | :--- |
| **Lifecycle** | `RegisterComponents` |
| **Entity** | `CreateEntity`, `GetEntity`, `DeleteEntity`, `DeleteAllEntities`, `PoolEntity`, `GetEntities` |
| **FSM** | `CreateStateMachine`, `GetStateMachine`, `CancelStateMachine`, `RetryStateMachine`, `CancelAll`, `GetStateMachines` |
| **Network** | `RegisterEntityCommandCallback`, `ServerCommandEntity`, `RegisterServerRequestCallback`, `ServerRequest`, `ServerRequestAsync`, `BroadcastEntityCommand` |
| **EventBus** | `RegisterEventBus`, `GetEventBus`, `FireEventBus`, `AwaitEventBus`, `UnregisterEventBus` |
| **Client** | `AttachServiceManager` |

---

---

## 🏗️ Creation & Lifecycle

### `RegisterComponents()`
*   **Layer**: Shared (Server & Client)
*   **Summary**: Bootstraps the framework (idempotent). Safe to call concurrently — uses an `_initializing` flag to prevent re-entrant initialization. Internally calls `Initialize()` which:
    1. Creates `shared.fsm` and assigns `shared.fsm.Settings` from `FSM/Orchestrator/Core/Settings.luau`.
    2. Auto-discovers entity and state-machine modules via the built-in `Factory` by scanning all game descendants for folders named **Entity/Entities** or **StateMachine/StateMachines**.
    3. Populates `Orchestrator.Entities` and `Orchestrator.StateMachines` (accessible via `shared.fsm.Entities`) from `Factory.GetAll(...)`.
    4. Requires **all ModuleScripts** in those folders (excluding the registry module) via `Factory.CompileFolder()` so your implementation modules can attach methods.
    5. Server: initializes persistence and starts the ServiceManager remote API.
    6. Client: wires client listeners and pulls an initial entity snapshot.
*   **Return**: `void`

> [!NOTE]
> `RegisterComponents()` currently takes **no parameters**. If you need custom folders or custom require logic, that requires a framework fork.

### `CreateEntity(params)`
*   **Layer**: Shared
*   **Summary**: Spawns a new `BaseEntity` or retrieves an existing one.
*   **Parameters**:
    *   `EntityClass` (any): The name (string) or the class table of the entity to spawn.
    *   `EntityId` (string): Unique identifier. If nil/empty, a GUID is generated. If it matches an existing ID, the existing entity is returned.
    *   `Context` (table?): Context data. **Must include `Instance`**.
    *   `Persistent` (boolean?): If true, the entity will automatically load/save state to a DataStore.
    *   `PersistenceKey` (string?): Custom key for the database. Defaults to `EntityId`.
*   **Return**: `Entity?`

> [!NOTE]
> **Replication behavior (server)**: when an entity commits changes, the orchestrator filters to schema keys marked `Replicate` and sends only those deltas to clients.

#### ✅ Best Use Cases
*   **Player Characters**: Creating entities for players with their UserId as the ID.
*   **World Objects**: Spawning interactive objects, NPCs, or vehicles.
*   **Dynamic Content**: Creating entities based on gameplay events.
*   **ID-Based Lookup**: Using explicit IDs for entities that need to be found later.

#### 💡 Suggested Use Cases
*   **GetOrCreate Pattern**: Leveraging ID collision behavior to ensure singleton entities.
*   **Prefab Instantiation**: Creating entities from templates or configuration.
*   **Network Spawning**: Creating entities that need cross-server identification.

#### ❌ Poor Use Cases
*   **Before Registration**: Calling before `RegisterComponents()` completes.
*   **Unregistered Classes**: Trying to create entities not in any registry.
*   **Excessive Spawning**: Creating thousands of entities per second (use pooling instead).
*   **Client-Side**: Creating authoritative entities on client (breaks server authority model).

### `CreateStateMachine(params)`
*   **Layer**: Shared
*   **Summary**: Spawns a new `BaseStateMachine`.
*   **Parameters**:
    *   `StateMachineClass` (any): The name (string) or the class table of the FSM to spawn.
    *   `StateMachineId` (string): Unique identifier.
    *   `Context` (table?): Data passed into the FSM. Best practice is to include the target `Entity`.
*   **Return**: `StateMachine?`

> [!NOTE]
> **History behavior (server)**: state machines are removed from active tracking when they complete/fail/cancel, and a capped history (last ~100) is retained.

#### ✅ Best Use Cases
*   **AI Controllers**: Creating behavior controllers for NPCs and entities.
*   **Entity Brains**: Linking machines to entities for decision-making logic.
*   **Game Systems**: Creating state machines for complex game mechanics (doors, elevators).
*   **Player Controllers**: Managing player-specific logic and input handling.

#### 💡 Suggested Use Cases
*   **Hierarchical AI**: Creating parent machines that spawn child sub-machines.
*   **Shared Context**: Multiple machines sharing the same context data.
*   **Controller Separation**: Separate machines for different aspects (movement, combat, dialogue).

#### ❌ Poor Use Cases
*   **Without Entity**: Creating machines without linking to relevant entities (loses context).
*   **Duplicate Logic**: Creating multiple machines for same purpose on same entity (conflicts).
*   **Never Started**: Creating machines but never calling Start() (wastes memory).
*   **Client Heavy Logic**: Running complex state machines on client (should be server-authoritative).

### `GetEntity(id)`
*   **Layer**: Shared
*   **Summary**: Returns the active entity for the given ID, or `nil` if not found.
*   **Parameters**: `id` (string): The entity's unique identifier.
*   **Return**: `Entity?`

### `GetStateMachine(id)`
*   **Layer**: Shared
*   **Summary**: Returns the active state machine for the given ID, or `nil` if not found.
*   **Parameters**: `id` (string): The state machine's unique identifier.
*   **Return**: `StateMachine?`

### `GetEntities()`
*   **Layer**: Shared
*   **Summary**: Returns a shallow copy of the active entity registry as `{ [id]: Entity }`.
*   **Return**: `{ [string]: Entity }`

> [!NOTE]
> The returned table is a snapshot. Mutating it does not affect the registry. Entities created or deleted after this call are not reflected in the returned table.

### `GetStateMachines()`
*   **Layer**: Shared
*   **Summary**: Returns a shallow copy of all currently active state machines as `{ [id]: StateMachine }`.
*   **Return**: `{ [string]: StateMachine }`

### `DeleteEntity(id)`
*   **Layer**: Shared
*   **Summary**: Destroys an active entity by ID. Fires persistence save (if persistent), broadcasts `"OnEntityDestroyed"` to clients, and removes it from the registry.
*   **Parameters**: `id` (string): The entity's unique identifier.
*   **Return**: `boolean` — `true` if found and destroyed, `false` if not found.

### `DeleteAllEntities()`
*   **Layer**: Shared
*   **Summary**: Iterates a snapshot of all active entities and calls `DeleteEntity` on each. Uses snapshot iteration to avoid modifying the registry while iterating.
*   **Return**: `boolean`

### `CancelStateMachine(id)`
*   **Layer**: Shared
*   **Summary**: Calls `Cancel()` on the active state machine with the given ID, then unregisters it.
*   **Parameters**: `id` (string): The state machine's unique identifier.
*   **Return**: `boolean` — `true` if found and cancelled.

### `CancelAll()`
*   **Layer**: Shared
*   **Summary**: Iterates a snapshot of all active state machines and calls `Cancel()` on each. Safe to call during shutdown.
*   **Return**: `boolean`

## 📡 Networking Methods (Client-Server)

### `RegisterEntityCommandCallback(entityId, command, handler)`
*   **Layer**: Shared (registers on both server and client)
*   **Summary**: Registers a callback for a specific command sent to an entity.
*   **Parameters**:
    *   `entityId` (string): The ID of the target entity.
    *   `command` (string): The name of the command to listen for.
    *   `handler` (function): Logic to run. Signature: `(Player, ...any) -> ()`.
*   **Return**: `true`

> [!NOTE]
> The wiki previously referenced this as `RegisterEntityCommand`. The actual exported method on the Orchestrator is `RegisterEntityCommandCallback`.

### `RegisterServerRequestCallback(requestName, handler, aSync?)`
*   **Layer**: Server-Only
*   **Summary**: Registers a callback for a request/response call from clients.
*   **Parameters**:
    *   `requestName` (string): Unique identifier for this request type.
    *   `handler` (function): Logic to run. Must return a value. Signature: `(Player, ...any) -> any`.
    *   `aSync` (boolean?): If `true`, the callback is registered as asynchronous (fires via RemoteEvent, no return value). If `false` or omitted, registered as synchronous (invoked via RemoteFunction, returns result to client).
*   **Return**: `true`

> [!NOTE]
> The wiki previously referenced this as `RegisterRequestHandler`. The actual exported method on the Orchestrator is `RegisterServerRequestCallback`.

### `ServerCommandEntity(entityId, command, ...)`
*   **Layer**: Client-Only
*   **Summary**: Sends a fire-and-forget command to an entity on the server.
*   **Parameters**:
    *   `entityId` (string): target entity.
    *   `command` (string): command name.
    *   `...` (any): Arguments to pass to the handler.

### `ServerRequest(requestName, ...)`
*   **Layer**: Client-Only
*   **Summary**: Sends a **synchronous** (yielding) request to the server and returns the result. Uses the `RemoteFunction` internally.
*   **Parameters**:
    *   `requestName` (string): request id.
    *   `...` (any): Arguments for the handler.
*   **Return**: `any?` (The response from the server).

### `ServerRequestAsync(requestName, ...)`
*   **Layer**: Client-Only
*   **Summary**: Sends an **asynchronous** (fire-and-forget) request to the server. Uses the `RemoteEvent` internally.
*   **Parameters**:
    *   `requestName` (string): request id.
    *   `...` (any): Arguments for the handler.
*   **Return**: `void`

### `BroadcastEntityCommand(requestType, entityId, ...)`
*   **Layer**: Server-Only
*   **Summary**: Broadcasts a command to all connected clients for a given entity via `EntityCommandEvent:FireAllClients()`.
*   **Parameters**:
    *   `requestType` (string): The command/action type to broadcast.
    *   `entityId` (string): The entity this command targets.
    *   `...` (any): Additional arguments.
*   **Return**: `true`

> [!CAUTION]
> **Security model (important)**:
> - `ServerCommandEntity(...)` dispatches to your registered handler **without built-in permission checks**. Your handler must validate the `Player` and all inputs.
> - Scheduler remote actions are admin-gated (`Scheduler:CheckAdmin`), but this does **not** apply to entity command handlers.
> - `ServerRequestAsync` does **not** return a value — use `ServerRequest` for request/response patterns.

---

## 🏗️ Entity Lifecycle Details

### How `CreateEntity` Works Internally

When `CreateEntity` is called, the following sequence occurs:

1. **Resolve class** — if `EntityClass` is a string, it resolves via `Factory.Get("Entity", name)`.
2. **Check existing** — if an entity with the same `EntityId` already exists, it is returned immediately.
3. **Check pool** — if the entity class has pooled instances, one is recycled: its data is cleared, context is re-applied, and it is re-registered.
4. **Construct** — a new entity is instantiated via `EntityClass.new(...)`. `GetContext()` is called if implemented.
5. **Inject context** — context table entries are applied via `SetContext()`.
6. **Load persistence** — if `Persistent = true`, the `PersistenceManager` loads saved state.
7. **Wire replication** — on the server, `StateUpdated` is connected to `BroadcastEntityUpdate()`. Rate-limited replication uses a deferred loop respecting the entity's `Definition.Replication.RateLimit`.
8. **Broadcast creation** — server broadcasts `"OnEntityCreated"` to all clients.
9. **Wire destruction** — `Destroyed` signal triggers save (if persistent), broadcast, and registry cleanup.

### Entity Replication Configuration

Entities can define replication settings in their definition:

```lua
return {
    Name = "MyEntity",
    Schema = { ... },
    Replication = {
        Enabled = true,    -- Whether replication is active (default: true)
        RateLimit = 0,     -- Max updates per second (0 = immediate, no throttle)
    }
}
```

When `RateLimit > 0`, changes are batched and sent at the specified interval instead of immediately.

---

## 🔄 Recovery

### `RetryStateMachine(stateMachineId)`
*   **Layer**: Shared
*   **Summary**: Retries a failed or cancelled state machine by destroying the old instance and creating a new one of the same class.
*   **Behavior**: Deep-clones the old SM's context before destroying it, preventing stale references in the new SM. The old SM is unregistered and destroyed before the new one is created.

---

## 🏊 Advanced Management

### `PoolEntity(entityId)`
*   **Layer**: Shared
*   **Summary**: Deactivates an entity and puts it into a class-specific object pool for reuse.
*   **Effect**: Sets `IsValid` to `false`, unregisters the entity from the active registry, broadcasts `"OnEntityPooled"` to clients, and moves it to the pool keyed by class name.
*   **Return**: `true` on success, `false` if entity not found.

> [!NOTE]
> `GetPooledEntity` is **not** a separate public method. When you call `CreateEntity` with a class that has pooled entities available, the pool is automatically checked and a recycled entity is returned if one is available. You do not need to call a separate method to retrieve pooled entities.

### `SyncEntitiesFromServer()`
*   **Layer**: Client-Only (Internal)
*   **Summary**: Manually triggers a full snapshot request from the server to ensure local data parity. The server snapshot is sanitized — only `Replicate = true` fields are included. Client-side entities receive initial data from the server snapshot via `InitialData`, and any buffered `_pendingUpdates` are drained in version order after entity creation.

---

## 📢 Global Event Bus (Decoupling)

### `RegisterEventBus(name)`
*   **Summary**: Creates a global Signal that acts as a message bus.
*   **Return**: `Signal`

### `FireEventBus(name, ...)`
*   **Summary**: Broadcasts data to all listeners on the named bus.

### `AwaitEventBus(name, timeout?)`
*   **Summary**: Yields until the specified bus is registered. Prevents initialization race conditions.
*   **Return**: `Signal?`

### `GetEventBus(name)`
*   **Summary**: Returns an existing event bus by name, or `nil` if not registered.
*   **Parameters**:
    *   `name` (string): The name of the event bus to retrieve.
*   **Return**: `Signal?`

### `UnregisterEventBus(name)`
*   **Summary**: Removes an event bus by name. Does not fire listeners or clean up connections — the Signal is simply dereferenced.
*   **Parameters**:
    *   `name` (string): The name of the event bus to remove.
*   **Return**: `void`

---

## 🔧 Internal / Advanced Methods

### `InitClientListeners()`
*   **Layer**: Client-Only (Internal)
*   **Summary**: Wires up the client replication pipeline and pulls an initial entity snapshot from the server. Called automatically by `RegisterComponents()` on the client.

> [!NOTE]
> These are internal operations executed inline during `Initialize()`. They are NOT exposed as public methods on the Orchestrator table.

### `StartServiceManagerAPI()`
*   **Layer**: Server-Only (Internal)
*   **Summary**: Creates the ServiceManager RemoteFunction and begins listening for authorized remote commands. Called automatically by `RegisterComponents()` on the server.

> [!NOTE]
> This is an internal operation executed inline during `Initialize()`. It is NOT exposed as a public method on the Orchestrator table.

### `HandleReplication(entityId, changes, schema)`
*   **Layer**: Client-Only (Internal)
*   **Summary**: Processes incoming replication data from the server. Creates client-side entity proxies if they don't exist, applies delta changes, and invokes `ApplyChanges` on the entity.
*   **Parameters**:
    *   `entityId` (string): The ID of the entity being updated.
    *   `changes` ({[string]: any}): The delta property changes.
    *   `schema` ({[string]: any}): The entity's schema definition.

#### Client-Side Validation

Incoming entity updates are validated against the schema:
*   **Unknown fields** (not in schema) are dropped with a `WARN` log.
*   **Type mismatches** are dropped with a `WARN` log (except `Type = "any"` which accepts all types).
*   **Version ordering**: Out-of-order packets (where `_v ≤ current Version`) are silently discarded.
*   **Version gap warning**: If the entity version jumps by more than 1 (e.g., v3 → v5), a `WARN` is logged indicating lossy replication.

> [!NOTE]
> This is an internal operation executed inline during `Initialize()`. It is NOT exposed as a public method on the Orchestrator table.

### `_pendingUpdates` Buffer

Client-side entity updates that arrive **before** the entity has been created on the client are buffered in `Orchestrator._pendingUpdates[entityId]` (capped at 64 entries per entity). When the entity is eventually created — via `SyncEntitiesFromServer()` or `OnEntityCreated` — the buffer is drained in version order and applied.

### `AttachServiceManager()`
*   **Layer**: Client-Only
*   **Summary**: Legacy shim for attaching the ServiceManager. This is now handled automatically by `RegisterComponents()`. If called manually, it will attempt to bootstrap if needed and return the ServiceManager entity.
*   **Return**: `Entity?` (The ServiceManager entity, or `nil` if ServiceManager is disabled.)

### `SyncEntitiesFromServer()`
*   **Layer**: Client-Only (Internal)
*   **Summary**: Manually triggers a full snapshot request from the server. Snapshots are sanitized (only `Replicate = true` fields). Client entities receive server data via `InitialData`, and any buffered `_pendingUpdates` are drained after creation.

---

## 📈 Scheduler Auto-Start Behavior

The `RegisterComponents()` call **does** create and auto-start the scheduler:

1. `Orchestrator.Scheduler = Core.Scheduler.new()` — creates the scheduler instance.
2. `Orchestrator.Scheduler:Start()` — connects the scheduler to RunService events.
3. The BaseStateMachine's internal heartbeat loop is **disabled** and replaced with a scheduler task (`"GlobalStateMachineHeartbeat"`).

The scheduler is accessible at `shared.fsm.Scheduler` after bootstrap.

> [!NOTE]
> The internal scheduler `FrameBudget` default is `0.005` (5ms), not the `0.015` from `Settings.Scheduler.FrameBudget`. To use the settings value, call `shared.fsm.Scheduler:Initialize(shared.fsm.Settings.Scheduler)`.

---

## 📋 Full Method Inventory

| Method | Role | Params |
| :--- | :--- | :--- |
| `RegisterComponents()` | Bootstrap | `()` |
| `CreateEntity(params)` | Lifecycle | `{ EntityClass, EntityId, Context, Persistent?, PersistenceKey? }` |
| `CreateStateMachine(params)` | Lifecycle | `{ StateMachineClass, StateMachineId, Context? }` |
| `GetEntity(id)` | Discovery | `(id: string)` |
| `GetStateMachine(id)` | Discovery | `(id: string)` |
| `GetEntities()` | Discovery | `()` |
| `GetStateMachines()` | Discovery | `()` |
| `DeleteEntity(id)` | Cleanup | `(id: string)` |
| `DeleteAllEntities()` | Cleanup | `()` |
| `CancelStateMachine(id)` | Cleanup | `(id: string)` |
| `CancelAll()` | Cleanup | `()` |
| `RetryStateMachine(id)` | Recovery | `(id: string)` |
| `RegisterEntityCommandCallback(id, cmd, handler)` | Networking | `(string, string, (Player, ...any)->())` |
| `RegisterServerRequestCallback(name, handler, aSync?)` | Networking | `(string, (Player, ...any)->any, boolean?)` |
| `ServerCommandEntity(id, cmd, ...)` | Networking | `(string, string, ...any)` |
| `ServerRequest(name, ...)` | Networking | `(string, ...any)` |
| `ServerRequestAsync(name, ...)` | Networking | `(string, ...any)` |
| `BroadcastEntityCommand(type, id, ...)` | Networking | `(string, string, ...any)` |
| `RegisterEventBus(name)` | Events | `(string)` |
| `GetEventBus(name)` | Events | `(string)` |
| `FireEventBus(name, ...)` | Events | `(string, ...any)` |
| `AwaitEventBus(name, timeout?)` | Events | `(string, number?)` |
| `UnregisterEventBus(name)` | Events | `(string)` |
| `PoolEntity(id)` | Pooling | `(string)` |
| `AttachServiceManager()` | Client | `()` |
| `InitClientListeners()` | Internal (Client) | `()` |
| `StartServiceManagerAPI()` | Internal (Server) | `()` |
| `HandleReplication(id, changes, schema)` | Internal (Client) | `(string, table, table)` |
| `SyncEntitiesFromServer()` | Internal (Client) | `()` |

---

## 🔗 See Also

- [API: NetworkManager](API-NetworkManager) — low-level remote event and function wiring
- [API: ServiceManager](API-ServiceManager) — developer dashboard and client-side service proxy
- [Replication Pipeline](Replication-Pipeline) — how entity changes propagate from server to clients
- [Pooling Strategy](Pooling-Strategy) — entity pooling patterns and `PoolEntity` lifecycle
- [Architecture](Architecture) — full framework topology and initialization order
