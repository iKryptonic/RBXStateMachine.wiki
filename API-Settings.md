# API: Settings & Configuration

Dynamic configuration for the framework's internal systems. All settings originate from `FSM/Orchestrator/Core/Settings.luau` and are accessible at `shared.FSM.Settings` after bootstrap.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: `shared.FSM.Settings` is assigned from `FSM/Orchestrator/Core/Settings.luau` during `Orchestrator:RegisterComponents()`.

---

## 🧠 FSM Settings

General framework-level toggles used by the Orchestrator and logging subsystem. Located under `Settings.FSMSettings`.

| Key | Default | Type | Description |
| :--- | :--- | :--- | :--- |
| `LogLevel` | `1` (INFO) | `number` | Controls log verbosity. `0` = DEBUG, `1` = INFO, `2` = WARN, `3` = ERROR. |
| `Debug` | `true` | `boolean` | Enables detailed internal framework debug output for FSM systems. |

### Log Levels

| Value | Level | What's Logged |
| :--- | :--- | :--- |
| `0` | DEBUG | Everything: internal timings, WaitSpan scheduling, packet details |
| `1` | INFO | Lifecycle events: entity created, state transitions, registrations |
| `2` | WARN | Suboptimal patterns: missing overrides, throttled writes, deprecations |
| `3` | ERROR | Critical failures: type mismatches, illegal transitions, lock errors |

```lua
-- Example: Suppress all but errors during production
shared.FSM.Settings.FSMSettings.LogLevel = 3
```

---

---

## 🪵 Logger Settings

Configuration for the internal logging subsystem. Located under `Settings.Logger`.

| Key | Default | Type | Description |
| :--- | :--- | :--- | :--- |
| `DebuggingEnabled` | `true` | `boolean` | Master toggle for debug-level log output. |
| `MinimumLoggingLevel` | `3` (ERROR) | `number` | Messages below this level are suppressed. `0` = DEBUG, `1` = INFO, `2` = WARN, `3` = ERROR. |

---

## ⚡ Scheduler Settings

Configuration for the frame-budgeted task scheduler. Located under `Settings.Scheduler`.

| Key | Default | Type | Description |
| :--- | :--- | :--- | :--- |
| `FrameBudget` | `0.015` | `number` | Max task execution time per frame (seconds). 15ms ≈ 1 frame at 60 FPS. |

> [!NOTE]
> The Scheduler instance creates its **own** internal settings (with a default `FrameBudget` of `0.005`) when constructed via `Scheduler.new()`.
> `RegisterComponents()` creates and auto-starts the scheduler, which is available at `shared.FSM.Scheduler`.
> If you want to override defaults, call `shared.FSM.Scheduler:Initialize(shared.FSM.Settings.Scheduler)` before your tasks run.

### Applying Scheduler Settings
```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)

-- Option 1: Configure before bootstrap
shared.FSM = shared.FSM or {}
shared.FSM.Settings = { Scheduler = { FrameBudget = 0.010 } }  -- 10ms budget

FSM.Orchestrator:RegisterComponents()
shared.FSM.Scheduler:Initialize(shared.FSM.Settings.Scheduler)
shared.FSM.Scheduler:Start()

-- Option 2: Configure after bootstrap
FSM.Orchestrator:RegisterComponents()
shared.FSM.Scheduler:Initialize({ FrameBudget = 0.020 })  -- 20ms budget
shared.FSM.Scheduler:Start()
```

---

## 💾 DataStore Settings

Configuration for the persistence layer. Located under `Settings.DataStore`.

| Key | Default | Type | Description |
| :--- | :--- | :--- | :--- |
| `DataStoreName` | `"EntityPersistence"` | `string` | The root DataStore name used by `EntityPersistence`. |
| `KeyPrefix` | `"Entity"` | `string` | Prepended to all DataStore keys (e.g., key `"player_1"` becomes `"Entity_player_1"`). |
| `PersistenceEnabled` | `true` | `boolean` | Master toggle for the persistence system. If `false`, no DataStore operations are performed and no persistence entities are created. |
| `ResetAccessCountIntervalInSeconds` | `60` | `number` | Interval in seconds for the scheduled task that resets the DataStore access counter (prevents throttling). |

### Customizing Persistence
```lua
-- Change before RegisterComponents() for global effect:
-- Modify FSM/Orchestrator/Core/Settings.luau directly, or:
shared.FSM.Settings.DataStore = {
    DataStoreName = "MyGameData",
    KeyPrefix = "Save",
}
```

---

## 📡 Remote / Static String Settings

Network identifiers used by the framework's remote communication layer. Located under `Settings.StaticStrings.Instance`.

> [!NOTE]
> `Settings.StaticStrings` has two sub-namespaces: `.Instance` (network names — user-configurable) and `.Error` (internal error message templates — do not modify these).

| Key | Default | Description |
| :--- | :--- | :--- |
| `OrchestratorEventName` | `"OrchestratorEvent"` | RemoteEvent name for general orchestrator events. |
| `OrchestratorFunctionName` | `"OrchestratorFunction"` | RemoteFunction name for request/response calls. |
| `EntityUpdateEventName` | `"EntityUpdateEvent"` | RemoteEvent name for entity replication. |
| `EntityCommandEventName` | `"EntityCommandEvent"` | RemoteEvent name for client-to-server entity commands. |
| `ResetDataStoreAccessCountTaskName` | `"ResetDataStoreAccessCount"` | Scheduler task name for the DataStore access counter reset. |

Access path: `shared.FSM.Settings.StaticStrings.Instance.OrchestratorEventName` (and so on).

> [!CAUTION]
> Changing remote names after `RegisterComponents()` has no effect — remotes are created during bootstrap. Change them in `Settings.luau` before initialization.

---

## 🏗️ Orchestrator Settings

Internal configuration for the Orchestrator kernel. Located under `Settings.Orchestrator`.

| Key | Default | Type | Description |
| :--- | :--- | :--- | :--- |
| `MaxSanitizationDepth` | `8` | `number` | Maximum recursion depth when sanitizing tables before sending to clients (prevents circular-reference hangs). |

---

## 🔧 ServiceManager Settings

Configuration for the built-in ServiceManager sidecar UI. Located under `Settings.ServiceManager`.

| Key | Default | Type | Description |
| :--- | :--- | :--- | :--- |
| `Enabled` | `true` | `boolean` | If `true`, the ServiceManager host/client entities are created during bootstrap. Disable in production to save resources. |

---

## 🛠️ Application Order

Settings must be modified **before** `Orchestrator:RegisterComponents()` for them to take effect during bootstrap.

### Recommended Pattern
```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)

-- 1. Override settings BEFORE bootstrap
-- (Modify Settings.luau directly, or patch shared.FSM.Settings after require)

-- 2. Bootstrap
FSM.Orchestrator:RegisterComponents()

-- 3. Apply scheduler settings explicitly (if needed)
shared.FSM.Scheduler:Initialize(shared.FSM.Settings.Scheduler)
shared.FSM.Scheduler:Start()
```

### Settings Access After Bootstrap
```lua
-- Read current settings:
print(shared.FSM.Settings.FSMSettings.LogLevel)        -- 1
print(shared.FSM.Settings.Scheduler.FrameBudget)        -- 0.015
print(shared.FSM.Settings.DataStore.DataStoreName)       -- "EntityPersistence"

-- Runtime log level change (takes effect immediately):
shared.FSM.Settings.FSMSettings.LogLevel = 3  -- Errors only
```

---

## 🎛️ Settings Tuning Recipes

Three common presets for different deployment contexts. Apply before `RegisterComponents()`.

### Production-Quiet

Suppress all non-error logging to minimize overhead in live games.

```lua
local settings = shared.FSM.Settings
settings.FSMSettings.LogLevel          = 3     -- Errors only
settings.FSMSettings.Debug             = false -- Disable FSM debug output
settings.Logger.DebuggingEnabled       = false -- Disable debug-level log output
settings.Logger.MinimumLoggingLevel    = 3     -- Errors only
settings.ServiceManager.Enabled        = false -- Disable dev UI (server has no use for it)
```

### Dev-Verbose

Full debug output during local development and QA testing.

```lua
local settings = shared.FSM.Settings
settings.FSMSettings.LogLevel          = 0     -- DEBUG: all internal timings and transitions
settings.FSMSettings.Debug             = true
settings.Logger.DebuggingEnabled       = true
settings.Logger.MinimumLoggingLevel    = 0     -- All log levels shown
```

### Performance-Critical Server

Tighter Scheduler budget and non-essential subsystems disabled.

```lua
-- Apply before RegisterComponents():
local settings = shared.FSM.Settings
settings.Scheduler.FrameBudget         = 0.008 -- 8 ms budget (stricter than default 15 ms)
settings.FSMSettings.LogLevel          = 2     -- WARN and above only
settings.ServiceManager.Enabled        = false -- No dev UI on server

FSM.Orchestrator:RegisterComponents()

-- Re-apply Scheduler budget after bootstrap:
shared.FSM.Scheduler:Initialize(settings.Scheduler)
shared.FSM.Scheduler:Start()
```

---

> [!NOTE]
> **ActorPool capacity** is determined by the `workers` array passed to `ActorPool.new(workers)` at construction time — it is not a runtime setting. To change pool capacity, create a new `ActorPool` with a different worker count. `TaskPool` capacity inside the Scheduler is likewise a compile-time constant, not a tunable. See [Performance-Tuning](Performance-Tuning) for guidance on these constraints.

---

## 📋 Full Settings Reference

| Category | Key | Default | When to Change |
| :--- | :--- | :--- | :--- |
| FSMSettings | `LogLevel` | `1` | Hot-applicable — takes effect immediately |
| FSMSettings | `Debug` | `true` | Hot-applicable — takes effect immediately |
| Logger | `DebuggingEnabled` | `true` | Hot-applicable — takes effect immediately |
| Logger | `MinimumLoggingLevel` | `3` | Hot-applicable — takes effect immediately |
| Scheduler | `FrameBudget` | `0.015` | Re-call `Scheduler:Initialize()` after bootstrap |
| DataStore | `DataStoreName` | `"EntityPersistence"` | Before `RegisterComponents()` only |
| DataStore | `KeyPrefix` | `"Entity"` | Before `RegisterComponents()` only |
| DataStore | `PersistenceEnabled` | `true` | Before `RegisterComponents()` only |
| DataStore | `ResetAccessCountIntervalInSeconds` | `60` | Before `RegisterComponents()` only |
| Orchestrator | `MaxSanitizationDepth` | `8` | Hot-applicable — takes effect immediately |
| ServiceManager | `Enabled` | `true` | Before `RegisterComponents()` only |
| StaticStrings.Instance | `OrchestratorEventName` | `"OrchestratorEvent"` | Before `RegisterComponents()` only; server restart required |
| StaticStrings.Instance | `OrchestratorFunctionName` | `"OrchestratorFunction"` | Before `RegisterComponents()` only; server restart required |
| StaticStrings.Instance | `EntityUpdateEventName` | `"EntityUpdateEvent"` | Before `RegisterComponents()` only; server restart required |
| StaticStrings.Instance | `EntityCommandEventName` | `"EntityCommandEvent"` | Before `RegisterComponents()` only; server restart required |
| StaticStrings.Instance | `ResetDataStoreAccessCountTaskName` | `"ResetDataStoreAccessCount"` | Before `RegisterComponents()` only |

> [!TIP]
> For most projects, the defaults work well. Only customize these if you have specific naming conventions, performance requirements, or multiple framework instances.

---

## 🔗 See Also

- [Performance-Tuning](Performance-Tuning) — FrameBudget, Priority, ActorPool sizing, profiling
- [API-Orchestrator](API-Orchestrator) — `RegisterComponents()` and bootstrap lifecycle
- [API-Scheduler](API-Scheduler) — `Initialize()`, `Start()`, task scheduling
- [Pooling-Strategy](Pooling-Strategy) — ActorPool patterns and capacity planning
- [Best-Practices](Best-Practices) — Production configuration recommendations
