# API: Settings & Configuration

Dynamic configuration for the framework's internal systems.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: `shared.FSM.Settings` is assigned from `FSM/Orchestrator/Core/Settings.luau` during `Orchestrator:RegisterComponents()`.

---

## ⚡ Scheduler Settings
| Key | Default | Description |
| :--- | :--- | :--- |
| `FrameBudget` | `0.015` | Max task time per frame (seconds). |
| `WarnOnLongThreadExecutions`| `true` | Log overhead warnings. |

> [!NOTE]
> The Scheduler instance also has its own `Scheduler.Settings` defaults in `FSM/Orchestrator/Core/Scheduler/init.luau`.
> The Orchestrator does **not** automatically apply `shared.FSM.Settings.Scheduler` to the scheduler instance.
> If you want to use `Settings.luau` values, call `shared.FSM.Scheduler:Initialize(shared.FSM.Settings.Scheduler)` (before `:Start()`).

## 💾 DataStore Settings
| Key | Default | Description |
| :--- | :--- | :--- |
| `DataStoreName` | `"EntityPersistence"` | Root store name. |
| `KeyPrefix` | `"Entity"` | Pre-pended to all keys. |

## 📡 Remote Names
These are defined in `shared.FSM.Settings.StaticStrings`:

*   `OrchestratorEventName`: `"OrchestratorEvent"`
*   `OrchestratorFunctionName`: `"OrchestratorFunction"`
*   `EntityUpdateEventName`: `"EntityUpdateEvent"`
*   `EntityCommandEventName`: `"EntityCommandEvent"`
*   `ResetDataStoreAccessCountTaskName`: `"ResetDataStoreAccessCount"`

---

## 🛠️ Application
Change `shared.FSM.Settings` **before** calling `Orchestrator:RegisterComponents()`.

> [!NOTE]
> `shared.FSM.Settings.FSMSettings` currently includes basic debug/log toggles used by the orchestrator.
> Scheduler settings must be applied to the scheduler instance explicitly (see note above).
