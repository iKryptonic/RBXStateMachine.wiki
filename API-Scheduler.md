# API: Scheduler

The **Scheduler** is a high-performance, frame-budgeted task manager. It ensures your game logic runs efficiently without overwhelming the CPU.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: The Orchestrator calls `Scheduler:Start()` automatically inside `RegisterComponents()`. You do **not** need to call `:Start()` manually unless you create a standalone Scheduler instance via `Scheduler.new()`.

---

## 🔧 Core Methods

### `Schedule(params)`
*   **Summary**: Adds a task to the priority queue.
*   **Parameters**:
    *   `TaskName` (string): Unique identifier.
    *   `TaskAction` (function): The code to run.
    *   `TaskExecutionDelay` (number?): Wait time before first run.
    *   `IsRecurringTask` (boolean?): If true, repeats after `Delay`.
    *   `Priority` (number?): Execution importance (Higher = Higher Priority). Priority also shifts `NextRun` via a weighted calculation.
    *   `Event` (string?): RunService event to bind to. Default: `"Heartbeat"`.
        *   **Server & Client**: `Heartbeat`, `Stepped`, `PreSimulation`, `PostSimulation`, `PreAnimation`
        *   **Client-only**: `RenderStepped`, `PreRender`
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
*   **Summary**: Returns a serialized snapshot of all active tasks, history, settings, last-frame stats, and per-task stats for the [ServiceManager](API-Orchestrator).
*   **Returns**: `{ Tasks, Logs, Settings, History, LastFrameStats, TaskStats }`

### `GenerateKey()`
*   **Summary**: Generates a GUID string via `HttpService:GenerateGUID(false)`.
*   **Returns**: `string`

### `PrunePool()`
*   **Summary**: Shrinks the internal `TaskPool` to reclaim memory. Only prunes if the pool exceeds 100 objects (shrinks to 20).
*   **Returns**: `void`

### `CheckAdmin(player)`
*   **Summary**: Returns `true` if the player is authorized to use admin-only remote commands. In Studio, always returns `true`. In production, checks `player.UserId == game.CreatorId`.
*   **Parameters**:
    *   `player` (Player): The player to check.
*   **Returns**: `boolean`

### `AddToHistory(taskObj, status, duration, err?)`
*   **Summary**: Appends an entry to the ring-buffer `History` (max 100 entries). Used internally for task completion/failure tracking and by the ServiceManager sync.
*   **Parameters**:
    *   `taskObj` (Task): The task object.
    *   `status` (string): `"Completed"`, `"Failed"`, or `"Cancelled"`.
    *   `duration` (number): Elapsed execution time.
    *   `err` (string?): Error message if failed.

> [!NOTE]
> `CheckAdmin` provides admin-gating only for Scheduler remote actions. It does not automatically secure other Orchestrator remotes.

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
| `Initialize(Util)` | Configures logger and settings from kernel. |
| `new(settings?)` | Creates a new Scheduler instance with optional settings. |
| `Start()` | Connects the scheduler to RunService signals (Heartbeat, Stepped, PreSimulation, PostSimulation, PreAnimation, + client: RenderStepped, PreRender). |
| `Schedule(params)` | Adds a task to the priority min-heap. |
| `Deschedule(name)` | Cancels a task by name. |
| `ExecuteTask(taskOrName)` | Runs a task immediately, bypassing frame budget. |
| `GetTask(name)` | Retrieves a task by name. |
| `GetTaskCount()` | Returns `_taskCount` (O(1) tracking). |
| `ResetTask(name)` | Zeroes a task's performance counters. |
| `Clear()` | Resets the scheduler entirely. |
| `GetSyncData()` | Returns serializable snapshot for ServiceManager. |
| `GenerateKey()` | Returns a GUID string. |
| `PrunePool()` | Shrinks TaskPool to reclaim memory. |
| `CheckAdmin(player)` | Authorization logic for remote API. |
| `AddToHistory(task, status, duration, err?)` | Ring-buffer entry for task tracking. |
| `Step(eventName?)` | Internal entry point for frame-budgeted execution loop. |

---

## ✅ Minimal startup

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

-- Scheduler:Start() is called automatically by RegisterComponents.
-- You can immediately schedule tasks:
shared.FSM.Scheduler:Schedule({
    TaskName = "MyTask",
    TaskAction = function() print("Running!") end,
    TaskExecutionDelay = 1,
    IsRecurringTask = true,
    Priority = 5,
    Event = "Heartbeat", -- default
})
```

> [!NOTE]
> **Aging Logic**: The Scheduler uses a **weighted priority** calculation when computing `NextRun`: `os.clock() + delay - (priority * PriorityWeight)`. Higher priority results in a smaller (earlier) timestamp in the min-heap, causing the task to be scheduled sooner. The `PriorityWeight` setting (default `0.001`) controls how aggressively priority shifts timing.

---

## 🏗️ Internal Mechanics

### Min-Heap Per Event
The Scheduler maintains a separate min-heap **per RunService event** (`_heaps[eventName]`). Each `Step(eventName)` call only processes tasks bound to that specific event.

### Frame Budget
Each `Step` call budgets execution to `Settings.FrameBudget` (default `0.005` seconds / 5ms). When budget is exhausted mid-batch, remaining due tasks are re-pushed into the heap for the next frame.

### Lazy Removal
When a task is descheduled, it is removed from `self.Tasks` but **not** from the heap. During `Step`, the scheduler checks `self.Tasks[t.Name] ~= t` and silently discards stale heap entries.

### Task Pool
Tasks are object-pooled via `TaskPool`. `PrunePool()` can reclaim memory if the pool grows beyond 100 objects.

### Free Thread Pool
Task execution uses a coroutine thread pool (`freeThreads`) to avoid per-task coroutine allocation.
