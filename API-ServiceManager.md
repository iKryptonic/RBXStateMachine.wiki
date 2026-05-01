# API: ServiceManager

`ServiceManager` is the framework's developer dashboard: a client-side glass UI backed by a server snapshot pipeline and nine subsystem modules.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/ServiceManager/init.luau` and its subsystem modules.

---

## 🎯 Overview

The rewritten ServiceManager is launched lazily through the Orchestrator:

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

local dashboard = FSM.Orchestrator:StartServiceManager()
```

Two different phases exist:
- **server registration**: `Orchestrator:RegisterComponents()` calls `ServiceManager.RegisterServerHandlers(self)` so clients can request snapshots.
- **client dashboard launch**: `Orchestrator:StartServiceManager()` calls `Initialize()` and `Show()`.

---

## 🧩 Subsystems

The dashboard registers these root subsystems:

| Key | Purpose |
| :--- | :--- |
| `TASKS` | Scheduler task list, status, history, perf strip |
| `FSM` | Active/completed FSMs, state graphs, transition history |
| `ENTITY` | Entity registry, schema data, drill-down inspection |
| `NETWORK` | Remote/event bus activity, recent calls, args drill-down |
| `DATASTORE` | Persistence and DataStore system visibility |
| `INSIGHTS` | Cross-subsystem summaries and recommendations |
| `CONSOLE` | Debug console output and execution helpers |
| `LOGS` | Structured framework log history |
| `PROFILER` | Profiler-facing metrics and detail views |

---

## 🔧 Public API

### `ServiceManager.Initialize(orchestrator)`
Initializes the dashboard once.

What it does:
1. initializes the behavior tree (`ServiceBrain`)
2. creates `ReactiveStore`, `AnimationController`, and `AnalyticsEngine`
3. creates the 9 subsystem controllers
4. builds the glass GUI on the client
5. creates the `ZAxisNavigator`
6. schedules the recurring `ServiceManagerBrainTick`
7. starts FPS tracking
8. starts server polling on the client

Idempotent.

### `ServiceManager.Show()`
Shows the window. If no subsystem is active yet, defaults to `TASKS`.

### `ServiceManager.Hide()`
Hides the window without destroying it.

### `ServiceManager.Toggle()`
Toggles visible/hidden state.

### `ServiceManager.SwitchSubsystem(name)`
Switches the active root subsystem.

```lua
local sm = FSM.Orchestrator:StartServiceManager()
sm.SwitchSubsystem("FSM")
```

Behavior:
- ignores unknown subsystem names
- stores the active subsystem in the reactive store
- pre-fetches subsystem data before first render
- resets the refresh timer so data is pulled immediately

### `ServiceManager.SetContextMode(mode)`
Switches between strict **client** and **server** views.

```lua
sm.SetContextMode("server")
```

Accepted values:
- `"client"`
- `"server"`

Behavior:
- same-mode clicks are ignored
- GUI status/breadcrumb state is refreshed
- drill-down stacks are dropped because old context data is stale
- console gets a context divider line
- when entering server mode, the dashboard performs an immediate `ServiceManager_ServerSnapshot` request

### `ServiceManager.GetStore()`
Returns the `ReactiveStore` instance for advanced subscriptions.

### `ServiceManager.Destroy()`
Fully tears the dashboard down: polling, navigator, analytics, store, GUI, and subsystem modules.

### `ServiceManager.RegisterServerHandlers(orchestrator)`
Server-only snapshot registration hook.

This is called automatically by `Orchestrator:RegisterComponents()` on the server. It:
- guards against double registration
- builds a bounded shadow registry of FSM snapshots (`SHADOW_CAP = 200`)
- captures transition history/state changes for completed FSMs
- registers the `ServiceManager_ServerSnapshot` request handler

---

## 🔄 Context-strict filtering

The dashboard is no longer a loose mixed-context view. It explicitly tracks a current mode:

- **client mode**: reads live client-side Orchestrator data directly
- **server mode**: renders the latest server snapshot

When the mode changes, ServiceManager intentionally invalidates old drill-down layers so stale client references are not shown in server mode (and vice versa).

---

## 📡 Server snapshot pipeline

### On the server
`RegisterServerHandlers()` exposes `ServiceManager_ServerSnapshot` and assembles snapshot data from:
- Scheduler
- Factory registry
- NetworkManager stats
- shadowed FSM history
- DataStore/system entities

### On the client
A polling loop requests `ServiceManager_ServerSnapshot`:
- every **2 seconds** in server mode
- every **5 seconds** in client mode

The last response is cached in `ServiceManager._serverData` and reused by subsystem views.

---

## 🖥️ Dashboard behavior notes

### `TASKS`
Uses execution deltas plus an adaptive active window (`max(3s, 2 * TaskExecutionDelay)`) to classify rows as `running`, `active`, `idle`, or `error`.

### `FSM`
Shows live FSMs plus completed/failed machines preserved by the server shadow snapshot, including `TransitionHistory` entries with args, wait spans, and context snapshots.

### `NETWORK`
Uses `Args` and `ArgsStruct` so calls can be read inline or expanded structurally.

### `CONSOLE`
Gets explicit context divider lines when toggling client/server mode.

---

## 📋 Method Inventory

| Method | Layer | Summary |
| :--- | :--- | :--- |
| `Initialize(orchestrator)` | Shared | One-time setup |
| `Show()` | Client | Show window |
| `Hide()` | Client | Hide window |
| `Toggle()` | Client | Toggle visibility |
| `SwitchSubsystem(name)` | Client | Change active subsystem |
| `SetContextMode(mode)` | Client | Switch client/server view |
| `GetStore()` | Shared | Return reactive store |
| `Destroy()` | Shared | Full teardown |
| `RegisterServerHandlers(orchestrator)` | Server | Register snapshot request handlers |

---

## ⚠️ Notes

- Use `Orchestrator:StartServiceManager()` for the actual dashboard launch.
- `RegisterComponents()` alone does **not** open the UI.
- Keep ServiceManager disabled in production builds.
- The module is primarily a developer tool, not gameplay runtime API.

---

## 🔗 See Also

- [API: Orchestrator](API-Orchestrator)
- [Debugging](Debugging)
- [Architecture](Architecture)
- [Production Readiness](Production-Readiness)
