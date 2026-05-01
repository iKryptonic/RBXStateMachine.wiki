# API: ServiceManager
Client-only developer dashboard for inspecting running tasks, FSMs, entities, logs, and performance at runtime.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/ServiceManager/init.luau`. ServiceManager is a **developer tool** — it is not part of the production runtime API. Disable it in production via `Settings.ServiceManager.Enabled = false`.

---

## 🎯 Overview

`ServiceManager` is a client-side developer dashboard that attaches to the Orchestrator and surfaces live runtime data through a tabbed GUI. It is the primary debugging surface during development: you can inspect every scheduled task, every active FSM, every entity, view logs, trace replication, and even create one-off tasks — all without writing a single print statement.

It runs **only on the client** (`LocalPlayer` is required). Attempting to require it on the server errors immediately. Its GUI is built from `GuiProvider` templates and lives inside the player's `PlayerGui`.

The module exposes 8 public convenience methods that wrap its internal `Sidecar` module. These are additive helpers for use in dev scripts and debug tooling — they are not part of the game's runtime logic. All heavy lifting (entity creation, FSM creation, network sync) goes through `Sidecar`, which in turn delegates to `Orchestrator` and `Factory`.

ServiceManager is enabled by default. Set `Settings.ServiceManager.Enabled = false` (in your `Settings.luau`) to disable the entire dashboard in production builds. When disabled, `AttachServiceManager()` on the Orchestrator returns nil and no GUI is created.

---

## 🔧 API Reference

### `ServiceManager:GetOrchestrator()`

- **Summary**: Returns the Orchestrator module reference.
- **Layer**: Client
- **Parameters**: none
- **Returns**: `any?` — The Orchestrator module, or `nil` if unavailable.
- **Behavior / Edge Cases**:
  - Delegates to `Sidecar:GetOrchestrator()`.
  - Returns nil if `Orchestrator` has not been initialized or is not found in `ReplicatedStorage`.

```lua
local orchestrator = ServiceManager:GetOrchestrator()
if orchestrator then
    print(orchestrator.GetStateMachines())
end
```

---

### `ServiceManager:GetFactory()`

- **Summary**: Returns the Factory module reference.
- **Layer**: Client
- **Parameters**: none
- **Returns**: `any?` — The Factory module, or `nil` if unavailable.
- **Behavior / Edge Cases**:
  - Delegates to `Sidecar:GetFactory()`.
  - Falls back through `shared.fsm.Factory` → `Orchestrator.Factory` → `nil`.

```lua
local factory = ServiceManager:GetFactory()
if factory then
    local allFSMs = factory.GetAll("StateMachine")
end
```

---

### `ServiceManager:Request(name, ...)`

- **Summary**: Forwards a named request to the Sidecar's request handler.
- **Layer**: Client
- **Parameters**:
  - `name` (`string`): The request name to invoke.
  - `...` (`any`): Variadic arguments passed through to the handler.
- **Returns**: `any` — result from the Sidecar request.
- **Behavior / Edge Cases**:
  - Delegates to `Sidecar:Request(name, ...)`.
  - Use for typed developer requests; does not perform access control.

```lua
local result = ServiceManager:Request("GetTaskHistory")
```

---

### `ServiceManager:GetServerSyncData()`

- **Summary**: Returns the latest server-sync payload received from the Orchestrator server.
- **Layer**: Client
- **Parameters**: none
- **Returns**: `table?` — the sync data table, or `nil` if not yet connected.
- **Behavior / Edge Cases**:
  - Delegates to `Sidecar:GetServerSyncData()`.
  - The payload mirrors `Scheduler:GetSyncData()`: `{ Tasks, Logs, Settings, History, LastFrameStats, TaskStats }`.
  - Returns `nil` before the first server sync has completed (`HasInitialSync == false`).

```lua
local data = ServiceManager:GetServerSyncData()
if data then
    print("Server tasks:", #data.Tasks)
end
```

---

### `ServiceManager:CreateEntityFromFactory(classOrName, params)`

- **Summary**: Creates a new entity via the Factory.
- **Layer**: Client
- **Parameters**:
  - `classOrName` (`any`): The entity class table or its registered string name.
  - `params` (`{ EntityId: string?, Context: { [any]: any } }`): Creation params.
- **Returns**: `any` — the created entity instance.
- **Behavior / Edge Cases**:
  - Delegates to `Sidecar:CreateEntity(classOrName, params)`.
  - Primarily used for dev-time spawning of test entities. In production, use `Orchestrator.CreateEntity` directly.

```lua
local testEntity = ServiceManager:CreateEntityFromFactory("NpcEntity", {
    EntityId = "DevNpc_001",
    Context  = { Health = 100 },
})
```

---

### `ServiceManager:CreateStateMachineFromFactory(classOrName, params)`

- **Summary**: Creates a new FSM via the Factory.
- **Layer**: Client
- **Parameters**:
  - `classOrName` (`any`): The FSM class table or its registered string name.
  - `params` (`{ StateMachineId: string?, Context: { [any]: any }? }`): Creation params.
- **Returns**: `any` — the created FSM instance.
- **Behavior / Edge Cases**:
  - Delegates to `Sidecar:CreateStateMachine(classOrName, params)`.
  - Use for dev-time FSM spawning (e.g., from the `CreateTask` page).

```lua
local fsm = ServiceManager:CreateStateMachineFromFactory("PatrolFSM", {
    StateMachineId = "PatrolTest_001",
})
```

---

### `ServiceManager:ClearConnections(connections)`

- **Summary**: Disconnects and nils every `RBXScriptConnection` in the given array.
- **Layer**: Client
- **Parameters**:
  - `connections` (`{ RBXScriptConnection }?`): Array of connections to disconnect.
- **Returns**: `()` — no return value.
- **Behavior / Edge Cases**:
  - Iterates the array, checks `typeof(conn) == "RBXScriptConnection"` before calling `Disconnect()`.
  - Nils each slot in-place after disconnecting, making the table safe to reuse.
  - No-op if `connections` is nil.

```lua
local conns = {}
table.insert(conns, workspace.Part.Changed:Connect(function() end))

-- Later, clean up:
ServiceManager:ClearConnections(conns)
```

---

### `ServiceManager:Toast(message, type?)`

- **Summary**: Displays a temporary toast notification in the ServiceManager UI.
- **Layer**: Client
- **Parameters**:
  - `message` (`string`): Text to display.
  - `type` (`string?`): Visual style — `"Success"`, `"Warning"`, `"Error"`, or `nil` (accent/default).
- **Returns**: `()` — no return value.
- **Behavior / Edge Cases**:
  - Creates an animated `Frame` in the toast container (bottom-right of the ServiceManager window).
  - Slides in over 0.3 s, holds for 3 s, then fades out and self-destructs.
  - Toast color is drawn from the internal `COLORS` palette: Success = green, Warning = amber, Error = red, nil = accent cyan.
  - Toasts stack vertically if multiple are shown in quick succession.
  - Does nothing if the ServiceManager GUI has not been initialized.

```lua
ServiceManager:Toast("Entity spawned successfully", "Success")
ServiceManager:Toast("DataStore unavailable", "Warning")
ServiceManager:Toast("Critical error in CombatFSM", "Error")
ServiceManager:Toast("Step complete")  -- accent color
```

---

## 📋 Method Inventory

| Method | Signature | Returns | Layer |
| :--- | :--- | :--- | :--- |
| `GetOrchestrator` | `() -> any?` | Orchestrator module or nil | Client |
| `GetFactory` | `() -> any?` | Factory module or nil | Client |
| `Request` | `(name: string, ...) -> any` | Sidecar request result | Client |
| `GetServerSyncData` | `() -> table?` | Server sync payload or nil | Client |
| `CreateEntityFromFactory` | `(classOrName, params) -> any` | Entity instance | Client |
| `CreateStateMachineFromFactory` | `(classOrName, params) -> any` | FSM instance | Client |
| `ClearConnections` | `(connections: { RBXScriptConnection }?) -> ()` | — | Client |
| `Toast` | `(message: string, type: string?) -> ()` | — | Client |

---

## 🖥️ Page Reference

The ServiceManager GUI has 9 tabs (pages). Each is implemented as both a legacy Luau controller (`Pages/`) and a modern FSM/Entity pair (`FSM/*PageFSM.luau`, `Entity/*PageEntity.luau`).

| Page | Tab name | What it shows | Primary use |
| :--- | :--- | :--- | :--- |
| **TaskList** | Tasks | All scheduled tasks: name, priority, run count, avg/max time, next run | Identify slow or stale tasks |
| **FSMs** | FSMs | All registered FSMs: name, ID, current state, transition count, duration | Debug FSM lifecycle |
| **Visualize** | Visualize | Graph view of a selected FSM's valid states and transitions | Understand FSM structure |
| **Entities** | Entities | All registered entities: name, ID, schema values | Inspect live entity data |
| **CreateTask** | Create Task | Form to schedule a one-off or recurring task on the server | Dev testing without code changes |
| **Performance** | Performance | FrameTime, TaskCount, per-task stats from `GetStatsSnapshot()` | Identify frame-budget hot spots |
| **Console** | Console | REPL-style input: run Luau expressions against `shared.fsm` | Ad-hoc dev commands |
| **Settings** | Settings | Toggle ServiceManager options, adjust refresh rate | Dev preferences |
| **Logs** | Logs | Logger history (last 500 entries, filtered by level) | Trace errors, trace state changes |

### TaskList page

Displays the live task table from the Scheduler. Each row shows `Name`, `Priority`, `IsRecurring`, `RunCount`, `Avg`, `Max`, and `NextRun`. Use this to find tasks running more frequently than expected or tasks with unexpectedly high `Max` times.

### FSMs page

Lists all active `StateMachine` instances from `Registry.GetAllStateMachines()`. Clicking a row highlights it; use the search bar to filter by name or ID. The `State` column updates in real-time (polling interval set by `RefreshRate`, default 0.1 s).

### Visualize page

Renders the selected FSM's `validStates` and `_transitions` as a directed graph. Nodes highlight green when the FSM is in that state. Use this to verify your transition map matches your mental model before debugging logic.

### Entities page

Lists all active entities from `Registry.GetAllEntities()`. Expands each row to show schema `Data` values. Useful for confirming that `ApplyChanges` is propagating correctly.

### CreateTask page

Provides a form to create a named task on the Scheduler directly from the UI — no code edit required. Useful for triggering test scenarios or manually forcing FSMs through states during QA.

### Performance page

Renders `LastFrameStats` (`FrameTime`, `TaskCount`, `Budget`) and the full `GetStatsSnapshot()` table. Use this to confirm your tuning changes (see [Performance Tuning](Performance-Tuning)) are having the expected effect.

### Console page

A REPL input field connected to `shared.fsm`. Run arbitrary Luau against the live runtime. Example: `return Orchestrator.GetStateMachines()`. Output is printed to the console area.

### Settings page

Toggle `DebuggingEnabled`, adjust `MinimumLoggingLevel`, and flip other settings that affect the dashboard's behavior. Changes take effect immediately without requiring a re-publish.

### Logs page

Streams the Logger's circular history buffer (capacity 500). Filter by level (`DEBUG`, `INFO`, `WARN`, `ERROR`). Useful for tracing the exact sequence of state transitions and errors.

---

## 🚀 Examples

### Example 1: Sending a Toast for dev feedback

```lua
-- In a dev LocalScript, after a test operation:
local sm = ServiceManager

local result = sm:CreateStateMachineFromFactory("CombatFSM", {
    StateMachineId = "Test_Combat_001",
    Context        = { Target = workspace.DummyNPC },
})

if result then
    sm:Toast("CombatFSM created: " .. result.Id, "Success")
else
    sm:Toast("Failed to create CombatFSM", "Error")
end
```

### Example 2: Inspecting an FSM via the Visualize page

Open the ServiceManager (the dashboard opens automatically in Studio if `Settings.ServiceManager.Enabled = true`), navigate to the **Visualize** tab, then select `CombatFSM` from the FSM list. The graph renders all valid states as nodes with directed edges for each allowed transition. States colored green are currently active.

If the graph does not appear, the FSM's `validStates` list was likely not provided at construction time — `AddSubMachine` states are registered dynamically and do appear.

### Example 3: Running a one-off task via CreateTask

Navigate to the **Create Task** tab. Fill in:
- **Name**: `"ResetAllNPCs"`
- **Action** (Luau expression): `Orchestrator.CancelAll()`
- **Recurring**: off
- **Delay**: 0

Click **Schedule**. The task fires once on the server Scheduler and appears in **TaskList** with status `Completed`.

---

## ✅ Best Use Cases

- Debugging FSM logic in Studio during development.
- Tracing entity state changes without adding `print` statements.
- Identifying slow tasks or over-allocated priorities before profiling externally.
- Ad-hoc scenario testing via CreateTask without republishing.

## 💡 Suggested Use Cases

- Verifying transition graphs match design docs using the Visualize page.
- Monitoring live server stats during a playtesting session.
- Streaming logger output to catch race conditions in state machines.

## ❌ Poor Use Cases / Anti-Patterns

- **Using ServiceManager as a production runtime API.** It is a dev tool. Its public methods (`GetOrchestrator`, `CreateEntityFromFactory`, etc.) are convenience wrappers for developer scripts — they bypass access control and are not safe to expose to untrusted code paths.
- **Leaving `ServiceManager.Enabled = true` in production.** The GUI consumes `PlayerGui` real estate and replicates sync data every `RefreshRate` seconds. Always set `Settings.ServiceManager.Enabled = false` in production.
- **Relying on Toast for user-facing notifications.** Toast renders inside the ServiceManager window, not in game UI. Players without the dev panel will never see it.

---

## ⚠️ Common Pitfalls

1. **Calling ServiceManager methods before `AttachServiceManager` completes** — On the client, ServiceManager initializes asynchronously. Accessing `GetOrchestrator()` immediately after `require` may return nil if the Orchestrator hasn't replicated yet. Add a brief `task.wait()` or gate on `HasInitialSync`.

2. **`ServiceManager.Enabled = false` does not unload the module** — Setting the flag prevents the GUI from appearing and `AttachServiceManager` from returning a reference, but the module is already required. The `LocalScript` that requires it still runs. If you want true removal, move the require behind an `if Settings.ServiceManager.Enabled then` guard.

3. **`ClearConnections` mutates the input array** — After calling `ClearConnections(conns)`, every slot in `conns` is nil. Do not iterate `conns` after the call; rebuild it if needed.

4. **Toast is silently a no-op if the GUI was never built** — If `Settings.ServiceManager.Enabled = false`, `CreateToastContainer()` returns an invalid reference and `Toast` does nothing. This is expected; do not use Toast as an error-reporting fallback in production code.

---

## 🔗 See Also

- [Debugging](Debugging)
- [API: Settings](API-Settings)
- [Production Readiness](Production-Readiness)
- [Performance Tuning](Performance-Tuning)
- [Glossary](Glossary)
