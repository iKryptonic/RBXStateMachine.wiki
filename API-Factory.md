# API: Factory

Derived from the in-repo cheatsheet (`FSM/README.md`).

## 🧩 Factory

The registry compiler used by `Orchestrator:RegisterComponents()`.

You typically don’t call Factory methods directly unless you’re building tooling, debugging registry compilation, or doing advanced dynamic class loading.

The Orchestrator uses Factory to compile registry definitions into runtime-friendly class tables and then exposes them on `shared.Entity.*` and `shared.StateMachine.*`.

| Method | Signature | Description |
| :--- | :--- | :--- |
| `Get` | `(typeName: string, name: string): any` | Returns a compiled class table or throws. |
| `GetAll` | `(typeName: string): any` | Returns the compiled class table map (do not mutate). |
| `CompileFolder` | `(configurationFolder: Folder): ()` | Compiles all ModuleScripts in a folder into registered class tables. Called automatically during `Initialize()`, but can be called manually to register new folders at runtime. |
| `CreateEntity` | `(params: CreateEntityParams): Entity?` | Creates or retrieves a unique Entity instance by ID. Handles pooling, context injection, persistence, replication wiring, and registry. |
| `CreateStateMachine` | `(params: CreateSMParams): StateMachine?` | Creates a StateMachine instance. Handles context injection, registry, auto-cleanup on terminal signals, and state-change replication. |
---

## Use Cases

### ✅ Best Use Cases
*   **Development Tools**: Building admin panels or debug UIs that list all registered classes.
*   **Dynamic Loading**: Runtime class discovery for plugin systems.
*   **Testing Infrastructure**: Validating that all expected classes were registered.
*   **Code Generation**: Building meta-programming tools that inspect the registry.

### 💡 Suggested Use Cases
*   **Documentation Generation**: Automatically generating API docs from registries.
*   **Migration Tools**: Building scripts to upgrade registry definitions.
*   **Validation**: Checking registry completeness and consistency.

### ❌ Poor Use Cases
*   **Runtime Entity Creation**: Use `Orchestrator.CreateEntity()` instead of Factory.Get().
*   **Modifying Classes**: Mutating returned class tables (breaks shared definitions).
*   **Before Registration**: Calling Factory methods before RegisterComponents() completes.
*   **Production Logic**: Using Factory in normal gameplay code (abstraction leak).
*   **Client Authority**: Relying on client-side factory calls for game logic.

---

## 🏗️ CreateEntity

### Parameters

| Key | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `EntityClass` | `string \| class` | ✅ | — | Name or class table of the entity definition. |
| `EntityId` | `string?` | — | GUID | Unique identifier. Auto-generated if omitted. |
| `Context` | `{ [any]: any }?` | — | `{}` | Context table injected via `SetContext()`. |
| `Persistent` | `boolean?` | — | `false` | If `true`, loads/saves state via PersistenceManager. |
| `PersistenceKey` | `string?` | — | `EntityId` | Custom DataStore key for persistence. |

### Lifecycle (9 steps)

1. **Resolve Class** — `EntityClass` string → compiled class via `Factory.Get("Entity", name)`
2. **Check Registry** — If entity ID already exists, returns the existing instance.
3. **Check Pool** — If a pooled entity of the same class exists, resets and reuses it.
4. **Instantiate** — `EntityClass.new({ Name, Instance, OwnerId, Context })`
5. **Inject Context** — Loops `context` table, calls `entity:SetContext(k, v)` for each.
6. **Register** — `Registry.RegisterEntity(entityId, entity)`
7. **Load Persistence** — (Server, if `Persistent=true`) Calls `PersistenceManager.LoadState()`.
8. **Wire Replication** — (Server) Subscribes to `StateUpdated`, applies rate limiting per `Definition.Replication`, broadcasts via `NetworkManager.BroadcastEntityUpdate()`.
9. **Broadcast Creation** — (Server) Fires `BroadcastEntityCommand(entityId, "OnEntityCreated", ...)`.

> [!NOTE]
> On `Destroyed`, the Factory automatically saves final state (if persistent), broadcasts `OnEntityDestroyed`, unregisters entity commands, and removes the entity from the registry.

### Replication Configuration

Entities configure replication via their `Definition.Replication` table:

```lua
Definition = {
    Name = "MyEntity",
    Replication = {
        Enabled = true,   -- Master toggle
        RateLimit = 10,   -- Max updates per second (0 = unlimited)
    }
}
```

Only properties with `Replicate = true` in the schema are sent to clients.

---

## ⚙️ CreateStateMachine

### Parameters

| Key | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `StateMachineClass` | `string \| class` | ✅ | — | Name or class table of the FSM definition. |
| `StateMachineId` | `string?` | — | GUID | Unique identifier. Auto-generated if omitted. |
| `Context` | `{ [any]: any }?` | — | `{}` | Context table passed to `FSMClass.new()`. |

### Lifecycle

1. **Resolve Class** — String → compiled class via `Factory.Get("StateMachine", name)`.
2. **Check Registry** — If SM ID already exists, returns the existing instance.
3. **Instantiate** — `StateMachineClass.new(context)`.
4. **Register** — `Registry.RegisterStateMachine(smId, sm)`.
5. **Auto-Cleanup** — Connects `Completed`, `Failed`, `Cancelled` signals → unregister + `Destroy()`.
6. **State Replication** — (Server, if `ServiceManager.Enabled`) Subscribes to `StateChanged` → broadcasts via `NetworkManager.BroadcastEntityCommand("SyncClient", smId, "ApplyStateMachineStateChanged", newState)`.

---

## 🔧 CompileFolder

Compiles all `ModuleScript` children of a folder into registered class tables.

### Folder Naming

Folders are identified by name aliases:

| Aliases | Type |
| :--- | :--- |
| `Entity`, `Entities` | Entity definitions |
| `StateMachine`, `StateMachines`, `SM`, `FSM` | StateMachine definitions |

### Compilation Process

1. Each `ModuleScript` is `require()`'d.
2. If it has an `Initialize(Util)` method, that is called first.
3. The returned table is passed through `CompileClass()` which calls `Base.Extend(definition)`.
4. Additional methods/properties on the module table are mixed into the compiled subclass.
5. The result is stored in `CompiledClasses[configKey][className]`.

> [!IMPORTANT]
> During `Factory.Initialize()`, the factory automatically scans **all descendants** of `game` for folders matching Entity/StateMachine aliases and compiles them. You only need `CompileFolder()` for dynamic loading after initialization.