# API: Settings & Configuration

The framework is highly configurable via the `Settings.luau` module. You can modify these values during your [Bootstrap Phase](Getting-Started) to tune performance and behavior.

---

## ⚡ Scheduler Settings

These control the [Pulse](Architecture) of the framework.

| Key | Default | Impact |
| :--- | :--- | :--- |
| `FrameBudget` | `0.015` | **Critical**. The max seconds the Scheduler is allowed to spend executing tasks per frame. 0.015 is ~60FPS. Set lower (e.g., 0.005) to ensure stability alongside other game systems. |
| `WarnOnLongThreadExecutions`| `true` | If true, the framework will log a warning if a single logic task exceeds the threshold. Use this to identify "Heavy" code. |
| `MaximumThreadWarningThreshold`| `12.5` | The millisecond threshold for the warning above. |

---

## 💾 DataStore Settings

Configuration for the [EntityPersistence](API-EntityPersistence) layer.

| Key | Default | Impact |
| :--- | :--- | :--- |
| `DataStoreName` | `"EntityPersistence"` | The default Roblox DataStore name. |
| `KeyPrefix` | `"Entity"` | Prepended to all keys (e.g. `Entity_Player123`). Change this when resetting data or isolating dev/prod environments. |
| `ResetAccessCountIntervalInSeconds` | `60` | How often the internal "DataStore Budget" counter resets. |

---

## 🧠 FSM & Logic Settings

| Key | Default | Impact |
| :--- | :--- | :--- |
| `Debug` | `true` | Enables verbose console logging for every state transition and entity update. Recommended `false` for production. |
| `LogLevel` | `1` | Controls filtering for the internal `Logger`. |

---

## 📡 Remote Naming (Networking)

These strings define the names of the `RemoteEvents` and `RemoteFunctions` created in `ReplicatedStorage`. You typically don't need to change these unless they conflict with other packages in your project.

*   `ServiceManagerEventName`: `"ServiceManagerEvent"`
*   `ServiceManagerRemoteName`: `"ServiceManagerRemote"`
*   `EntityUpdateRemoteName`: `"EntityUpdateRemote"`
*   `EntityCommandRemoteName`: `"EntityCommandRemote"`

---

## 🛠️ How to apply custom settings

To override these values, modify the `shared.FSM.Settings` table before calling `RegisterComponents`.

```lua
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- Example: Strict performance mode for a complex server
FSM.Settings.Scheduler.FrameBudget = 0.002 -- Only allow 2ms of FSM logic per frame
FSM.Settings.FSMSettings.Debug = false   -- Disable transition logs for speed

FSM.Orchestrator:RegisterComponents()
```
