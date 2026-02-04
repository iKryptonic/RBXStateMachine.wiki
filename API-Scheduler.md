# API: Scheduler

The **Scheduler** is a high-performance, frame-budgeted task manager. It ensures your game logic runs efficiently without overwhelming the CPU.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: The Orchestrator creates `shared.FSM.Scheduler = Scheduler.new()`, but it does **not** call `:Start()` for you.

---

## 🔧 Core Methods

### `Schedule(params)`
*   **Summary**: Adds a task to the priority queue.
*   **Parameters**:
    *   `TaskName` (string): Unique identifier.
    *   `TaskAction` (function): The code to run.
    *   `TaskExecutionDelay` (number?): Wait time before first run.
    *   `IsRecurringTask` (boolean?): If true, repeats after `Delay`.
    *   `Priority` (number?): Execution importance (Higher = Higher Priority).
    *   `Event` (string?): RunService event (Heartbeat, Stepped, RenderStepped).
*   **Return**: `Task?`

### `Deschedule(name)`
*   **Summary**: Removes a pending task from the queue by its name.

#### ✅ Best Use Cases
*   **Background Processing**: Long-running computations that shouldn't block frame rate.
*   **Periodic Updates**: Recurring tasks like auto-save, cleanup, or telemetry.
*   **Batch Operations**: Processing large datasets in frame-budgeted chunks.
*   **Deferred Logic**: Running non-critical logic when the game has spare cycles.

#### 💡 Suggested Use Cases
*   **AI Calculations**: Heavy pathfinding or decision-making for NPCs.
*   **Resource Management**: Garbage collection, pooling, or memory optimization.
*   **Analytics**: Collecting and sending gameplay statistics.
*   **World Updates**: Updating environmental systems (weather, time of day).

#### ❌ Poor Use Cases
*   **Time-Critical Logic**: Operations that must complete immediately (use ExecuteTask or run directly).
*   **User Input**: Player input handling (needs immediate response, not deferred).
*   **Animation Updates**: Visual updates requiring 60fps consistency.
*   **Network Responses**: Handling remote events (should be immediate).

### `ExecuteTask(taskOrName)`
*   **Summary**: Runs a task immediately (bypasses the frame budget).
*   **Warning**: Use only for high-priority user input or critical frame-start logic.

> [!NOTE]
> `ExecuteTask` calls the scheduler’s internal execute path for that task. It does not require the scheduler to be started.

---

## ⚙️ Administration & Sync

### `Initialize(settings?)`
*   **Summary**: Configures the scheduler's [Performance Management](API-Settings#scheduler-settings).

#### ✅ Best Use Cases
*   **Emergency Operations**: Critical fixes or corrections that can't wait.
*   **Player Input**: Immediate response to player actions.
*   **Network Events**: Processing important server commands immediately.
*   **Debug Tools**: Admin commands or diagnostic operations.

#### 💡 Suggested Use Cases
*   **Priority Overrides**: Forcing a specific task to run now instead of waiting in queue.
*   **Synchronization**: Ensuring task completes before dependent operation.
*   **Testing**: Running scheduled tasks on-demand during development.

#### ❌ Poor Use Cases
*   **Default Pattern**: Using ExecuteTask for all operations (defeats frame budgeting).
*   **Heavy Operations**: Running expensive tasks immediately (causes lag spikes).
*   **Recurring Tasks**: Executing recurring tasks directly (breaks scheduling loop).
*   **Production Code**: Overuse in production (indicates poor task prioritization).

### `GetSyncData()`
*   **Layer**: Server-Only
*   **Summary**: Returns a serialized snapshot of all active tasks, history, and performance histograms for the [ServiceManager](API-Orchestrator).

### `ExposeAPI()`
*   **Layer**: Server-Only
*   **Summary**: Creates the `SchedulerClientFunction` RemoteFunction and begins listening for authorized remote commands (e.g., from the Debug Console).

> [!NOTE]
> Only Scheduler remote actions are admin-gated via `CheckAdmin`. This does not automatically secure other Orchestrator remotes.

---

## 📊 Performance Tracking

### `ResetTask(name)`
*   **Summary**: Zeroes out the execution time and run count data for a specific task.

### `GetTaskCount()`
*   **Summary**: Returns the number of currently tracked tasks in the heap.

---

## 📋 Full Method Inventory

| Method | Role |
| :--- | :--- |
| `Start()` | Connects the scheduler to RunService signals. |
| `Step(eventName)`| Internal entry point for the frame-budgeting loop. |
| `Clear()` | Resets the scheduler entirely. |
| `CheckAdmin(player)`| Authorization logic for the remote API. |

---

## ✅ Minimal startup

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

-- Only required if you schedule tasks:
shared.FSM.Scheduler:Start()
```

> [!NOTE]
> **Aging Logic**: The Scheduler uses an internal `ConsecutiveDelays` counter. If a task is skipped due to budget, its "Effective Priority" increases, ensuring it eventually runs regardless of its base Priority.
