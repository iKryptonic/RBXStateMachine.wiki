# API: Orchestrator

The **Orchestrator** is the central nervous system of the framework. It manages the registry, handles networking, and acts as the factory for all dynamic objects.

---

## 🛠️ The Discovery & Registration Process

The most complex "block of code" in the Orchestrator is `RegisterComponents()`. Understanding this is key to using the framework's automatic discovery features.

### The Registration Lifecycle:
1.  **Scanning**: The Orchestrator looks for `EntityRegistry` and `StateMachineRegistry` modules in your project.
2.  **Compilation**: It reads the data tables and uses the `Factory` to create "Class Proxies".
3.  **Inheritance Linking**: It ensures every Entity inherits from `BaseEntity` and every StateMachine from `BaseStateMachine`.
4.  **Shadow Loading**: It looks for implementation modules (the ones where you write your logic) and "injects" them into the compiled classes.
5.  **Global Injection**: Finally, it populates `shared.Entity` and `shared.StateMachine` so you can access your classes from anywhere.

---

## 🔧 Instance Management

### `CreateEntity(params)`
Creates a new `BaseEntity` instance.
*   **Edge Case: ID Collisions**: If you provide a `EntityId` that already exists, the Orchestrator will return the **existing** entity instead of creating a new one. This acts as a "GetOrCreate" pattern.
*   **Registration Enforcement**: You cannot create an entity for a class that hasn't been registered.

### `CreateStateMachine(params)`
Creates a new `BaseStateMachine` instance.
*   **Context Linking**: It is best practice to pass the `Entity` into the `Context` of the StateMachine during creation.

---

## 📡 Networking & Replication

The Orchestrator implements a custom, high-performance networking protocol over a single `RemoteEvent`.

### 1. The Command Layer (Client → Server)
Use `SendCommand` for fire-and-forget actions and `Request` for request-response patterns.
*   **Security**: Only the Server can register a `CommandHandler`. If a client tries to fire a command that hasn't been registered on the server, the Orchestrator logs a warning and drops the packet.

### 2. The Replication Layer (Server → Client)
The Orchestrator automatically listens to `StateUpdated` signals from every active entity.
*   **Packet Batching**: The Orchestrator collects entity changes and sends them in batches to reduce overhead.
*   **Delta Sync**: It only sends properties that have actually changed.

---

## 🏊 Entity Pooling

For systems like projectiles or visual effects, `DeleteEntity` can be expensive because it triggers Garbage Collection. Instead, use the **Pooling API**.

1.  **`PoolEntity(id)`**:
    *   Makes the entity `IsValid = false`.
    *   Removes it from the active list.
    *   Puts it into a `ClassName`-specific stack (pool).
    *   Fires a signal to all clients to "hide" their local visuals.
2.  **`GetPooledEntity(params)`**:
    *   Checks the stack for an existing, inactive entity.
    *   If found: **Clears its data**, updates its `Context`, and reactivates it.
    *   If not found: Calls `CreateEntity` to spawn a fresh one.

> [!TIP]
> Use Pooling for any object that is created and destroyed more than once per minute. It significantly reduces memory fragmentation.

---

## 📢 Event Bus (Decoupling)

The Orchestrator provides a "Service Bus" pattern to allow decoupled modules to talk to each other without `require` chains.

*   **`RegisterEventBus(name)`**: Creates a global Signal that any script can listen to.
*   **`FireEventBus(name, ...)`**: Broadcasts data to all listeners.
*   **`AwaitEventBus(name, timeout)`**: A yielding helper that waits for a bus to be created. This solves the "Race Condition" where a script tries to listen to a bus that hasn't been registered by the main bootstrap yet.

---

## 📋 Full Method Reference

| Method | Role | Layer | Edge Case Note |
| :--- | :--- | :--- | :--- |
| `RegisterComponents`| Initialization | Both | Must be called before any `Create*` calls. |
| `GetEntity` | Discovery | Both | Returns `nil` if the entity is in the pool. |
| `DeleteAllEntities` | Cleanup | Server | Does NOT trigger persistence saves by default. |
| `RetryStateMachine` | Recovery | Server | Destroys the old machine but **clones the Context** to the new one. |
| `SendCommand` | Input | Client | Will fail silently if the entity was destroyed mid-transit. |

---

## 🔒 Internal Security

The Orchestrator's `ServiceManager` API is protected.
*   Commands fired from clients are checked against the `CommandHandlers` table.
*   If you attempt to `DeleteEntity(id)` from a client script, it will fail because the method is not exposed to the networking layer.
*   Authoritative snapshots are only accepted from the Server ID.
