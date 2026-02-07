# API: Orchestrator

The **Orchestrator** is the microkernel of the framework. It manages the lifecycle of all entities and state machines, facilitates networking between client and server, and provides a global event bus for decoupling modules.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page was updated to reflect the current behavior of `FSM/Orchestrator/init.luau` and `FSM/Orchestrator/Core/Factory/init.luau`.

---

## 🏗️ Creation & Lifecycle

### `RegisterComponents()`
*   **Layer**: Shared (Server & Client)
*   **Summary**: Bootstraps the framework (idempotent). Internally calls `Initialize()` which:
    1. Creates `shared.FSM` and assigns `shared.FSM.Settings` from `FSM/Orchestrator/Core/Settings.luau`.
    2. Auto-discovers entity and state-machine modules via the built-in `Factory` by scanning **ReplicatedStorage/Entity/** and **ReplicatedStorage/StateMachine/**.
    3. Populates `shared.Entity` and `shared.StateMachine` from `Factory.GetAll(...)`.
    4. Requires **all ModuleScripts** in those folders (excluding the registry module) via `Factory.LoadSubclasses()` so your implementation modules can attach methods.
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

---

## 📡 Networking Methods (Client-Server)

### `RegisterEntityCommand(entityId, command, handler)`
*   **Layer**: Server-Only
*   **Summary**: Registers a callback for a specific command sent to an entity.
*   **Parameters**:
    *   `entityId` (string): The ID of the target entity.
    *   `command` (string): The name of the command to listen for.
    *   `handler` (function): Logic to run. Signature: `(Player, ...any) -> ()`.

### `RegisterRequestHandler(requestName, handler)`
*   **Layer**: Server-Only
*   **Summary**: Registers a callback for a request/response (RemoteFunction) call.
*   **Parameters**:
    *   `requestName` (string): Unique identifier for this request type.
    *   `handler` (function): Logic to run. Must return a value. Signature: `(Player, ...any) -> any`.

### `ServerCommandEntity(entityId, command, ...)`
*   **Layer**: Client-Only
*   **Summary**: Sends a fire-and-forget command to an entity on the server.
*   **Parameters**:
    *   `entityId` (string): target entity.
    *   `command` (string): command name.
    *   `...` (any): Arguments to pass to the handler.

### `Request(requestName, ...)`
*   **Layer**: Client-Only
*   **Summary**: Sends a yielding request to the server and returns the result.
*   **Parameters**:
    *   `requestName` (string): request id.
    *   `...` (any): Arguments for the handler.
*   **Return**: `any?` (The response from the server).

> [!CAUTION]
> **Security model (important)**:
> - `ServerCommandEntity(...)` dispatches to your registered handler **without built-in permission checks**. Your handler must validate the `Player` and all inputs.
> - Scheduler remote actions are admin-gated (`Scheduler:CheckAdmin`), but this does **not** apply to entity command handlers.

---

## 🏊 Advanced Management

### `PoolEntity(entityId)`
*   **Layer**: Shared
*   **Summary**: Deactivates an entity and puts it into a class-specific object pool for reuse.
*   **Effect**: Clears registered command handlers for that ID.

### `GetPooledEntity(params)`
*   **Layer**: Shared
*   **Summary**: Retrieves an inactive entity from the pool or creates a new one if the pool is empty.
*   **Parameters**: (Same as `CreateEntity`)
*   **Return**: `Entity?`

### `SyncEntitiesFromServer()`
*   **Layer**: Client-Only (Internal)
*   **Summary**: Manually triggers a full snapshot request from the server to ensure local data parity.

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
| `RegisterEntityCommand(id, cmd, handler)` | Networking | `(string, string, (Player, ...any)->())` |
| `RegisterRequestHandler(name, handler)` | Networking | `(string, (Player, ...any)->any)` |
| `ServerCommandEntity(id, cmd, ...)` | Networking | `(string, string, ...any)` |
| `Request(name, ...)` | Networking | `(string, ...any)` |
| `RegisterEventBus(name)` | Events | `(string)` |
| `FireEventBus(name, ...)` | Events | `(string, ...any)` |
| `AwaitEventBus(name, timeout?)` | Events | `(string, number?)` |
| `PoolEntity(id)` | Pooling | `(string)` |
| `GetPooledEntity(params)` | Pooling | `CreateEntity params` |
