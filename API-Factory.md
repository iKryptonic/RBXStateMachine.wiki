# API: Factory

Class registry compiler and entity/state-machine creation pipeline for RBXStateMachine.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Factory/init.luau` (602 lines) and `FSM/Orchestrator/Core/Factory/Registry.luau` (147 lines).

---

## 🎯 Overview

Factory is the central class registry for RBXStateMachine. It compiles raw Luau module definitions into subclasses of `BaseEntity` or `BaseStateMachine`, stores them by name, and exposes creation pipelines that handle pooling, context injection, persistence, and replication wiring in one call.

The Orchestrator calls `Factory.Initialize(Util)` once during `RegisterComponents()`. During initialization, Factory scans all descendants of `game` for folders whose names match Entity or StateMachine aliases and compiles every `ModuleScript` inside them automatically. After initialization, compiled classes are accessible via `shared.fsm.Entities.*` and `shared.fsm.StateMachines.*`.

Direct Factory calls are rarely needed in application code — `Orchestrator.CreateEntity()` and `Orchestrator.CreateStateMachine()` are the preferred entry points. Use Factory directly when building tooling (admin panels, test harnesses, runtime plugin loading) or when you need to compile a folder that was added after initialization.

The internal **Registry** module (exposed as `Factory.Registry`) tracks all live entities and state machines by ID, maintains per-class entity pools (max 64 per class), and fires `EntityRegistered` / `StateMachineRegistered` signals on each registration.

---

## 🔧 API Reference

### `Factory.Initialize(Util)`
- **Summary**: Initializes the Factory and all sub-modules, then scans the entire game hierarchy to compile all Entity and StateMachine folders.
- **Parameters**:
  - `Util` (`table`): Shared utility table providing `Logger`, `Signal`, `Settings`, and optionally `NetworkManager`.
- **Returns**: Nothing.
- **Behavior / Edge Cases**:
  - Idempotent — subsequent calls are no-ops.
  - Initializes `BaseEntity`, `BaseStateMachine`, `Registry`, `PersistenceManager`, and optionally `BehaviorTree` (if the submodule exists).
  - Performs a `game:GetDescendants()` scan and calls `CompileFolder` on every `Folder` whose name matches an alias.
  - If a sub-module fails to initialize, the error is logged at `ERROR` level and initialization continues.

```luau
-- Called automatically by Orchestrator — do not call manually in normal usage.
Factory.Initialize(Util)
```

---

### `Factory.Get(typeName, name)`
- **Summary**: Returns the compiled class table for a registered Entity or StateMachine by name. Throws (logs ERROR) if not found.
- **Parameters**:
  - `typeName` (`"Entity" | "StateMachine"`): Category alias. `"Entity"` and `"Entities"` are equivalent; `"StateMachine"`, `"StateMachines"`, `"SM"`, `"FSM"` are equivalent.
  - `name` (`string`): The class name as set in the module's `Name` field (or the `ModuleScript` name as fallback).
- **Returns**: The compiled subclass table (a `BaseEntity` or `BaseStateMachine` subclass).
- **Errors / Failure Modes**:
  - Logs `ERROR` and returns `nil` if the category or class name is not found.

```luau
local PlayerEntity = Factory.Get("Entity", "PlayerEntity")
local newPlayer = PlayerEntity.new({ Name = "PlayerEntity", Context = { PlayerId = "abc" } })
```

---

### `Factory.GetAll(typeName)`
- **Summary**: Returns the entire compiled class map for a category.
- **Parameters**:
  - `typeName` (`string`): Category alias (same aliases as `Get`).
- **Returns**: `{ [string]: CompiledClass }` — the internal map (do not mutate; it is shared).
- **Errors / Failure Modes**:
  - Logs `ERROR` if the category is not found.

```luau
local allEntities = Factory.GetAll("Entity")
for name, class in allEntities do
    print("Registered entity:", name)
end
```

---

### `Factory.CompileFolder(configurationFolder)`
- **Summary**: Compiles all `ModuleScript` children of a folder into registered subclasses and stores them in `CompiledClasses`.
- **Parameters**:
  - `configurationFolder` (`Folder`): Must be named with one of the recognized aliases.
- **Returns**: Nothing.
- **Behavior / Edge Cases**:
  - The folder's name is checked against `EntityAlias = {"Entity", "Entities"}` and `StateMachineAlias = {"StateMachine", "StateMachines", "SM", "FSM"}`. Any other name throws an assertion error.
  - For each `ModuleScript` child: (1) `require()` is called; (2) if the result has `StaticInit(Util)`, that is called first, else `Initialize(Util)` is tried; (3) the definition table is cloned to protect the user's original; (4) `Base.Extend(definition)` creates the subclass; (5) remaining methods/fields from the module are mixed in; (6) stored as `CompiledClasses[category][className]`.
  - The class name is taken from `result.Name`, then `ModuleScript.Name` as fallback.
  - Non-`ModuleScript` children (sub-folders, `Script`, etc.) are silently skipped.
  - Failures per-module are logged at `ERROR` and skipped — other modules in the same folder still compile.

> [!IMPORTANT]
> `Factory.Initialize()` calls `CompileFolder` automatically for all matching folders in `game:GetDescendants()`. Only call `CompileFolder` manually to register folders added dynamically after initialization.

#### Folder Discovery Rules

| Folder name aliases | Compiled as |
| :--- | :--- |
| `Entity`, `Entities` | `BaseEntity` subclasses |
| `StateMachine`, `StateMachines`, `SM`, `FSM` | `BaseStateMachine` subclasses |

Each `ModuleScript` must return a table with at least a `Name` string field (or the script name is used). The table may include a `Schema` (for entities) or `validStates`/`terminalStates`/`initialState` (for state machines).

```luau
-- Dynamic registration of a late-loaded folder
local lateFolder = ServerStorage:FindFirstChild("BonusEntities")
if lateFolder then
    Factory.CompileFolder(lateFolder)
end
```

---

### `Factory.CreateEntity(params)`
- **Summary**: Creates (or retrieves) a unique Entity instance by ID. Handles pooling, context injection, persistence loading, replication wiring, and registry in a single call.
- **Parameters**: See table below.
- **Returns**: The entity instance, or `nil` on failure.
- **Behavior / Edge Cases**:
  - If an entity with `EntityId` already exists in the Registry, returns the existing instance (idempotent).
  - Pool check happens before instantiation — pooled entities are reset and reused rather than allocated fresh.
  - The `Context` table is cloned before use — the caller's original is not mutated.
  - Persistence loading is server-only. On client, `Persistent` is ignored.

| Key | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `EntityClass` | `string \| class` | ✅ | — | Name or compiled class table. |
| `EntityId` | `string?` | — | GUID | Unique ID. Auto-generated if omitted. |
| `Context` | `{ [any]: any }?` | — | `{}` | Injected via `SetContext()`. Cloned. |
| `InitialData` | `{ [string]: any }?` | — | `nil` | Pre-populates `Data`. `_v` key syncs to `Version`. |
| `Persistent` | `boolean?` | — | `false` | Load/save via `PersistenceManager` (server only). |
| `PersistenceKey` | `string?` | — | `EntityId` | Custom DataStore key for persistence. |

#### Lifecycle (9 steps)

1. **Resolve Class** — string input → compiled class via `Factory.Get("Entity", name)`.
2. **Check Registry** — if `EntityId` already registered, return existing.
3. **Check Pool** — if a pooled instance of the same class exists, reset and reuse it.
4. **Instantiate** — `EntityClass.new({ Name, Instance, OwnerId, Context })`.
5. **Inject Context** — iterates `context` table, calls `entity:SetContext(k, v)` for each key.
6. **Register** — `Registry.RegisterEntity(entityId, entity)`.
7. **Load Persistence** — (server, `Persistent=true`) `PersistenceManager.LoadState(entity, key)`.
8. **Wire Replication** — (server) subscribes to `StateUpdated`, rate-limits per `Definition.Replication`, broadcasts via `NetworkManager.BroadcastEntityUpdate()`.
9. **Broadcast Creation** — (server) fires `BroadcastEntityCommand(entityId, "OnEntityCreated", sanitizedInitialData)`.

> [!NOTE]
> On `Destroyed`, the Factory automatically saves final state (if persistent), broadcasts `OnEntityDestroyed`, unregisters entity commands, and removes the entity from the registry.

#### Replication Configuration

```luau
Definition = {
    Name = "MyEntity",
    Replication = {
        Enabled = true,   -- Master toggle
        RateLimit = 10,   -- Max updates per second (0 = unlimited)
    }
}
```

Only schema fields with `Replicate = true` are sent to clients. `OnEntityCreated` initial data is also filtered to replicated fields only.

> [!IMPORTANT]
> **Security**: `OnEntityCreated` broadcasts are sanitized — only schema fields marked `Replicate = true` are included in the `InitialData` sent to clients. Internal or non-replicated fields are never exposed.

---

### `Factory.CreateStateMachine(params)`
- **Summary**: Creates (or retrieves) a unique StateMachine instance by ID. Handles context injection, registry, auto-cleanup on terminal signals, and state-change replication.
- **Parameters**: See table below.
- **Returns**: The state machine instance, or `nil` on failure.

| Key | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `StateMachineClass` | `string \| class` | ✅ | — | Name or compiled class table. |
| `StateMachineId` | `string?` | — | GUID | Unique ID. Auto-generated if omitted. |
| `Context` | `{ [any]: any }?` | — | `{}` | Cloned before use. |
| `AutoStart` | `boolean?` | — | `true` | Auto-calls `Start()` after creation. |
| `InitialState` | `string?` | — | — | Forwarded to `Start({ State = InitialState })`. |

#### Lifecycle

1. **Resolve Class** — string → `Factory.Get("StateMachine", name)`.
2. **Check Registry** — if ID already exists, return existing.
3. **Instantiate** — `StateMachineClass.new(context)`.
4. **Inject `Context.FSM`** — `newSM.Context.FSM = newSM` (BehaviorTree leaves access the FSM via context).
5. **Register** — `Registry.RegisterStateMachine(smId, sm)`.
6. **Auto-Cleanup** — connects `Completed`, `Failed`, `Cancelled` → unregister + `Destroy()`.
7. **State Replication** — (server) `StateChanged` → `NetworkManager.BroadcastEntityCommand("SyncClient", ...)`.
8. **Auto-Start** — calls `Start()` unless `AutoStart = false`.

---

## 🗄️ Registry Reference

The Registry is accessible as `Factory.Registry`. It is also the internal backbone used by all Factory create/delete operations.

| Method | Signature | Description |
| :--- | :--- | :--- |
| `Initialize(Util)` | `(Util) -> ()` | Sets up logger and `EntityRegistered`/`StateMachineRegistered` signals. |
| `RegisterEntity(id, entity)` | `(string, any) -> ()` | Adds entity to map; fires `EntityRegistered`. |
| `UnregisterEntity(id)` | `(string) -> ()` | Removes entity from map. |
| `GetEntity(id)` | `(string) -> any?` | Returns entity by ID or nil. |
| `RegisterStateMachine(id, sm)` | `(string, any) -> ()` | Adds SM to map; fires `StateMachineRegistered`. |
| `UnregisterStateMachine(id)` | `(string) -> ()` | Removes SM from map. |
| `GetStateMachine(id)` | `(string) -> any?` | Returns SM by ID or nil. |
| `PoolEntity(className, entity)` | `(string, any) -> ()` | Adds entity to per-class pool (max 64; silently drops if full). |
| `GetPooledEntity(className)` | `(string) -> any?` | Removes and returns a pooled entity, or nil if pool is empty. |
| `GetAllEntities()` | `() -> { [string]: any }` | Returns live entity map (shared; do not mutate). |
| `GetAllStateMachines()` | `() -> { [string]: any }` | Returns live SM map (shared; do not mutate). |

> [!NOTE]
> `Factory.Registry.EntityRegistered` and `Factory.Registry.StateMachineRegistered` are `Signal` instances. Connect to them for global registration hooks (e.g., analytics, test assertions).

---

## 🔄 Pool Reuse Reset

When `CreateEntity` reuses a pooled entity, the following fields are fully reset before re-use:

- `IsValid` → `true`
- `Data`, `Pending`, `_cache`, `Context`, `_pendingKeys` → cleared
- `EntityLocked` → `false`
- `Version` → `0`
- `StateUpdated` and `Destroyed` signals → destroyed and recreated (old listeners are severed)
- `Context` → re-populated from `params.Context`
- If `InitialData` provided → applied (excluding `_v`, which syncs to `Version`)

---

## 📋 Method Inventory

| Method | Signature | Returns |
| :--- | :--- | :--- |
| `Factory.Initialize(Util)` | `(Util: table) -> ()` | — |
| `Factory.Get(typeName, name)` | `(string, string) -> any` | Compiled class |
| `Factory.GetAll(typeName)` | `(string) -> { [string]: any }` | Class map |
| `Factory.CompileFolder(folder)` | `(Folder) -> ()` | — |
| `Factory.CreateEntity(params)` | `(params) -> any?` | Entity instance |
| `Factory.CreateStateMachine(params)` | `(params) -> any?` | SM instance |

---

## 🚀 Examples

### Example 1: Custom Folder Layout and Auto-Compilation

Organize entity definitions in a named folder — Factory picks them up automatically on startup.

```luau
-- In Workspace (or any game descendant):
-- Entities/
--   PlayerEntity.lua    (returns { Name = "PlayerEntity", Schema = {...} })
--   EnemyEntity.lua     (returns { Name = "EnemyEntity",  Schema = {...} })

-- After Orchestrator:RegisterComponents(), both are available:
local PlayerEntity = Factory.Get("Entity", "PlayerEntity")
local EnemyEntity  = Factory.Get("Entity", "EnemyEntity")

-- Or iterate all at once:
for name, class in Factory.GetAll("Entity") do
    print("Entity class registered:", name, class)
end
```

---

### Example 2: Manual `Factory.Get` + `new()`

Instantiate a class manually for unit testing without going through the full `CreateEntity` pipeline.

```luau
-- Retrieve the compiled class directly
local NpcFSM = Factory.Get("StateMachine", "NpcFSM")

-- Instantiate without registry, persistence, or replication wiring
local instance = NpcFSM.new({
    Context = { NpcModel = workspace.NPC, Health = 100 },
})
instance:Start({ State = "Patrol" })

-- Clean up when done
instance:Destroy()
```

> [!CAUTION]
> Instances created via `Class.new()` directly are **not** registered in the Registry. `Orchestrator.GetStateMachine(id)` will not find them. Use `Factory.CreateStateMachine` (or `Orchestrator.CreateStateMachine`) for production entities.

---

### Example 3: Compiling Multiple Folders at Runtime

Dynamically load a plugin's entity folder after the main initialization has already run.

```luau
-- Main game startup (handled by Orchestrator automatically)
Orchestrator:RegisterComponents()

-- Later: a plugin adds its own folder
local pluginFolder = script.Parent.PluginEntities
-- The folder name must be "Entities" or another recognized alias
Factory.CompileFolder(pluginFolder)

-- Now available
local PluginThing = Factory.Get("Entity", "PluginThing")
print("PluginThing registered:", PluginThing ~= nil)
```

---

### Example 4: Extending a Built-In Class

Use `BaseEntity.Extend` or `BaseStateMachine.Extend` to create subclasses that Factory compiles automatically when placed in the right folder.

```luau
-- In Entities/PlayerSession.lua (auto-compiled by Factory)
local BaseEntity = require(path.to.BaseEntity)

return BaseEntity.Extend({
    Name = "PlayerSession",
    Schema = {
        Score     = { Type = "number",  Persist = true,  Replicate = true,  Description = "Player score" },
        IsOnline  = { Type = "boolean", Persist = false, Replicate = true,  Description = "Online status" },
        SecretKey = { Type = "string",  Persist = true,  Replicate = false, Description = "Server-only token" },
    },
    ApplyChanges = function(self, changes)
        if changes.IsOnline ~= nil and self.Instance then
            self.Instance.Enabled = changes.IsOnline
        end
    end,
})
```

```luau
-- In StateMachines/QuestFSM.lua (auto-compiled by Factory)
local BaseStateMachine = require(path.to.BaseStateMachine)

local QuestFSM = BaseStateMachine.Extend({
    Name = "QuestFSM",
    className = "QuestFSM",
    validStates = { "Idle", "InProgress", "Complete", "Failed" },
    terminalStates = { "Complete", "Failed" },
    initialState = "Idle",
})

function QuestFSM:RegisterStates()
    self:AddState("Idle",       { OnEnter = function(fsm) print("Waiting for quest start") end })
    self:AddState("InProgress", { OnEnter = function(fsm) print("Quest started:", fsm.Context.QuestId) end })
    self:AddState("Complete",   { OnEnter = function(fsm) fsm:Finish() end })
    self:AddState("Failed",     { OnEnter = function(fsm) fsm:Fail("Quest failed") end })
end

return QuestFSM
```

---

## ✅ Best Use Cases
- **Development tools**: Building admin panels or debug UIs that enumerate all registered classes via `GetAll`.
- **Dynamic plugin loading**: Adding entity/FSM folders after initialization via `CompileFolder`.
- **Test harnesses**: Validating that all expected classes compiled successfully via `GetAll` + assertions.
- **Direct class instantiation**: Using `Factory.Get` + `Class.new()` in unit tests without the full creation pipeline.

## 💡 Suggested Use Cases
- **Registry observers**: Connecting to `Factory.Registry.EntityRegistered` for global analytics or audit logging.
- **Schema inspection tools**: Iterating `GetAll` to auto-generate documentation or migration scripts.
- **Pooling introspection**: Checking `Factory.Registry.EntityPools` in debug tooling to monitor pool utilization.

## ❌ Poor Use Cases / Anti-Patterns
- **Calling `Factory.Get` in gameplay hot paths**: `Get` does a table lookup; the class is meant for construction, not per-frame use. Cache the result in a variable.
- **Mutating the table returned by `GetAll`**: The returned map is the internal `CompiledClasses` table. Mutating it corrupts the registry for all subsequent calls.
- **Calling Factory before `RegisterComponents`**: All methods assert `Initialized`. Calling them before `Orchestrator:RegisterComponents()` throws an error.
- **Using `Class.new()` directly for production entities**: Bypasses registry, pooling, persistence, and replication. Use `Orchestrator.CreateEntity` or `Orchestrator.CreateStateMachine` for production code.
- **Relying on client-side Factory calls for game state authority**: The Factory can create entities on the client, but server-authoritative state flows through `Orchestrator` and `NetworkManager`. Entities created client-side are not replicated back to the server.

---

## ⚠️ Common Pitfalls

1. **Folder name typo breaks compilation.** If your entity folder is named `"entity"` (lowercase) instead of `"Entity"` or `"Entities"`, Factory's `CreateConfiguration` assertion will throw. Use exact casing matching one of the recognized aliases.

2. **Module returns a non-table.** If a `ModuleScript` returns a function, string, or nil, `CompileModule` logs an `ERROR` and skips it. The class will not appear in `GetAll` — the error is silent from the caller's perspective.

3. **`Name` field missing from definition.** Without a `Name` field, Factory falls back to `ModuleScript.Name`. If those differ from what you pass to `Factory.Get(type, name)`, the lookup returns nil. Set `Name` explicitly in every definition table.

4. **Calling `GetAll` and mutating during iteration.** The returned table is live. If another thread compiles a new folder concurrently, the table may change during iteration. Take a snapshot (`table.clone`) if iteration safety matters.

5. **Pool exhaustion (>64 entities of one class).** `Registry.PoolEntity` silently drops entities past the 64-entity cap. If you're pooling more than 64 instances of one class, the excess will be GC'd rather than reused. Monitor pool sizes in production.

---

## 🔗 See Also
- [Registration-Guide](Registration-Guide) — folder layout and module structure for auto-compilation
- [API-BaseEntity](API-BaseEntity) — `Extend`, `new`, schema definition, `ApplyChanges`
- [API-BaseStateMachine](API-BaseStateMachine) — `Extend`, `RegisterStates`, `AddState`, lifecycle
- [Best-Practices](Best-Practices) — entity pooling strategy, managed cleanup
