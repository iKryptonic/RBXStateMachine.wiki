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

### `Initialize(Util)`
*   **Summary**: Static module initializer. Configures the scheduler's logger and [Performance Management](API-Settings#scheduler-settings) from the kernel object. This is a static module method, not an instance method.

### `Stop()`
*   **Summary**: Disconnects every RunService connection held in `self._connections` (`Heartbeat`, `Stepped`, `PreSimulation`, `PostSimulation`, `PreAnimation`, and on the client `RenderStepped`/`PreRender`).
*   **Behavior**: Resets `self._connections = {}`. Pending tasks remain in their heaps and `self.Tasks`; they simply stop being executed until `Start()` is called again. Logs an `INFO` line `"Scheduler stopped."`.
*   **Use Cases**: Test teardown, shutting down a standalone Scheduler instance, or pausing all scheduling temporarily.

> [!NOTE]
> All logging methods throughout the Scheduler use a nil-safe pattern: `self.Logger or Scheduler.Logger`. This ensures logging works even if the instance logger hasn't been assigned yet (e.g., before `Initialize`).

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
*   **Summary**: Returns `self._taskCount`, an O(1) counter of currently scheduled tasks. The counter is incremented on `Schedule()`, decremented on `Deschedule()`, on completion of non-recurring tasks, and on `Schedule()` overwrite (re-scheduling under the same `TaskName`).

> [!NOTE]
> `TaskStats` and `LastFrameStats` are initialized immediately in `new()` — they are available right after construction without needing `Step()` to run first.

---

## 📋 Full Method Inventory

| Method | Role |
| :--- | :--- |
| `Initialize(Util)` | Configures logger and settings from kernel. |
| `new(settings?)` | Creates a new Scheduler instance with optional settings. |
| `Start()` | Connects the scheduler to RunService signals (Heartbeat, Stepped, PreSimulation, PostSimulation, PreAnimation, + client: RenderStepped, PreRender). Connections are stored in `self._connections`. |
| `Stop()` | Disconnects all RunService connections and clears `self._connections`. |
| `Schedule(params)` | Adds a task to the priority min-heap. |
| `Deschedule(name)` | Cancels a task by name. |
| `ExecuteTask(taskOrName)` | Runs a task immediately, bypassing frame budget. |
| `GetTask(name)` | Retrieves a task by name. |
| `GetTaskCount()` | Returns `_taskCount` (O(1) tracking). |
| `ResetTask(name)` | Zeroes a task's performance counters. |
| `Clear()` | Resets the scheduler entirely: clears `Tasks`, `_heaps`, `History`, resets `_taskCount` to 0, resets `_historyIndex`, and reinitializes `TaskStats` and `LastFrameStats`. |
| `GetSyncData()` | Returns serializable snapshot for ServiceManager. |
| `GenerateKey()` | Returns a GUID string. |
| `PrunePool()` | Shrinks TaskPool to reclaim memory. |
| `CheckAdmin(player)` | Authorization logic for remote API. |
| `AddToHistory(task, status, duration, err?)` | Ring-buffer entry for task tracking. |
| `Step(eventName?)` | Internal entry point for frame-budgeted execution loop. |

---

## 🎯 Multi-Event Scheduling Patterns

The Scheduler binds tasks to specific RunService events. Choosing the right event determines *when* in the frame your code runs and on which context (server vs client).

### Heartbeat — General-purpose server or client logic

```lua
-- Runs every server frame (or client frame, on client).
-- Use for: game logic, AI updates, physics-agnostic timers.
shared.fsm.Scheduler:Schedule({
    TaskName        = "EnemyPatrol",
    TaskAction      = function() patrolSystem:Tick() end,
    IsRecurringTask = true,
    Priority        = 3,
    Event           = "Heartbeat",  -- default; safe on server and client
})
```

*   **Fires after**: the physics simulation has stepped.
*   **Best for**: anything that reads or writes game state but does not need to run before physics (most tasks).
*   **Avoid**: frame-critical visual updates — use `RenderStepped` / `PreRender` instead.

### RenderStepped — Client-side visual updates (Client-only)

```lua
-- Runs before the renderer; ideal for camera/character visual smoothing.
-- CLIENT ONLY — will error if registered on the server.
shared.fsm.Scheduler:Schedule({
    TaskName        = "CameraSmooth",
    TaskAction      = function() cameraController:Update() end,
    IsRecurringTask = true,
    Priority        = 10,
    Event           = "RenderStepped",  -- client-only event
})
```

*   **Fires**: before each render frame (before `Heartbeat` in the same frame).
*   **Best for**: camera manipulation, visual interpolation, per-frame UI updates tied to character position.
*   **Avoid**: heavy computation — this runs on the render thread and a slow task causes visible stutter.

### PreSimulation — Pre-physics constraint work (Server & Client)

```lua
-- Runs just before the physics simulation step.
-- Use for: applying forces, setting velocities before Roblox physics resolves.
shared.fsm.Scheduler:Schedule({
    TaskName        = "ApplyThrust",
    TaskAction      = function() vehicleSystem:ApplyForces() end,
    IsRecurringTask = true,
    Priority        = 8,
    Event           = "PreSimulation",
})
```

*   **Fires**: before the physics simulation step (before `Heartbeat`).
*   **Best for**: applying `AssemblyLinearVelocity`, `ApplyImpulse`, or Constraint manipulation that must happen *before* physics resolves.
*   **Avoid**: reading post-physics positions here — they haven't been resolved yet.

> [!TIP]
> **Frame order within a single Roblox frame**: `PreSimulation` → physics step → `PostSimulation` → `PreAnimation` → `Heartbeat` → `PreRender` → `RenderStepped` (client). Schedule tasks to the earliest event they *need*, not the earliest available, to avoid unnecessarily blocking later stages.

---

## 🔬 PerformanceManager

The `PerformanceManager` is a lightweight diagnostic helper attached to each Scheduler instance. Access it as `scheduler.PerformanceManager` (created automatically in `new()`).

### `PerformanceManager:GetStatsSnapshot()`

Returns a dictionary of per-task statistics for all currently scheduled tasks:

```lua
-- Returns: { [TaskName] = { Runs: number, Avg: number, Max: number } }
local stats = shared.fsm.Scheduler.PerformanceManager:GetStatsSnapshot()

for name, s in pairs(stats) do
    print(string.format("[%s] runs=%d  avg=%.4fms  max=%.4fms",
        name, s.Runs, s.Avg * 1000, s.Max * 1000))
end
-- Example output:
-- [GlobalStateMachineHeartbeat] runs=3600  avg=0.0021ms  max=0.0180ms
-- [EnemyPatrol]                 runs=1200  avg=0.0043ms  max=0.0310ms
```

| Field | Type | Description |
| :--- | :--- | :--- |
| `Runs` | `number` | Total execution count since last `ResetTask()` or `Clear()`. |
| `Avg` | `number` | Average execution time in seconds (`TotalRunTime / RunCount`). |
| `Max` | `number` | Peak execution time in seconds across all runs. |

### `PerformanceManager:GetTaskAverage(name)`

Returns the average run time for a single task by name (seconds), or `0` if the task doesn't exist or has never run.

### `PerformanceManager:GetActiveTasks()`

Returns a shallow copy of `scheduler._running` — tasks currently mid-execution. Useful for detecting tasks that are stuck or taking multiple frames.

> [!NOTE]
> `GetStatsSnapshot` iterates `scheduler.Tasks`, which only contains *currently scheduled* tasks. Completed one-shot tasks are removed from `Tasks` on completion; their stats are preserved in `History` via `AddToHistory`.

---

## 🏊 TaskPool

`TaskPool` is a module-level object pool (`FSM/Orchestrator/Core/Scheduler/TaskPool.luau`) that recycles task descriptor tables to avoid per-task allocation overhead. It is used internally by the Scheduler — you do not interact with it directly in production, but understanding it explains `PrunePool`.

### `TaskPool.Get() -> Task`

Returns a task object from the pool if one is available; otherwise allocates a fresh table. All fields (`Name`, `Action`, `Delay`, etc.) are zero-initialized when a new table is created; returned pool objects retain their previous zero-out state from `Release`.

### `TaskPool.Release(task)`

Returns a task object to the pool after zeroing its `Action` (to prevent closure leaks) and `Name`. Called internally by the Scheduler after a non-recurring task completes or a task is descheduled.

### `TaskPool.Shrink(target?)`

Trims the pool to `target` objects (default: `10`). Only runs if the current pool size exceeds the target — no-op otherwise. Called by `Scheduler:PrunePool()` when the pool exceeds 100 objects.

```lua
-- Manually reclaim pool memory after a large batch of one-shot tasks:
shared.fsm.Scheduler:PrunePool()
-- Internally calls TaskPool.Shrink(20) when pool size > 100
```

> [!NOTE]
> The TaskPool is module-scoped (shared across all Scheduler instances). `Shrink` targets the combined pool. If you create multiple Scheduler instances in tests, pool state is shared between them.

---

## 📐 Scheduling Patterns: Best / Suggested / Poor

### Recurring Task (periodic work)

#### ✅ Best Use Cases
*   **AI ticks**, **auto-save**, **telemetry flush** — work that must happen at a steady cadence without blocking a frame.
*   Use `Priority > 1` on low-urgency recurring tasks (`Priority = 5` or `10`) to spread them across frames and avoid all tasks running on the same frame.

#### 💡 Suggested Use Cases
*   **Polling** a condition every N seconds (use `TaskExecutionDelay = N`).
*   **Batch processing** — process a slice of a large dataset each invocation.

#### ❌ Poor Use Cases
*   **Recurring tasks with zero delay and `Priority = 1`** — runs every frame; equivalent to a raw `Heartbeat` connection but with more overhead.
*   **Recurring tasks that mutate their own `IsRecurringTask` flag** — changing task fields after scheduling has no effect; deschedule and re-schedule instead.

---

### One-Shot Task (deferred execution)

#### ✅ Best Use Cases
*   **Deferred initialization** — run setup code one frame after a system is created to allow other systems to initialize first.
*   **Cleanup after a frame** — queue a teardown task to run next frame after the current work completes.

#### 💡 Suggested Use Cases
*   **Delayed spawning** — spawn an NPC 2 seconds after a trigger fires (`TaskExecutionDelay = 2`).

#### ❌ Poor Use Cases
*   **Replacing `task.delay`** — if you only need a single delayed call with no frame-budget constraints, `task.delay` is simpler. Use the Scheduler's one-shot for tasks that should respect the global frame budget.

---

### High-Priority Task (`Priority >= 8`)

#### ✅ Best Use Cases
*   **Player input processing**, **damage calculation**, **critical physics updates** — work that must run with minimal latency in the current frame's budget window.

#### ❌ Poor Use Cases
*   **Everything** — marking all tasks high-priority defeats the scheduler's ability to spread work. Reserve `Priority >= 8` for ≤10% of your tasks.

---

### Low-Priority Task (`Priority <= 2`)

#### ✅ Best Use Cases
*   **Background analytics**, **patrol AI for distant NPCs**, **garbage collection sweeps** — work that can tolerate multi-frame delay without affecting gameplay.

#### ❌ Poor Use Cases
*   **Player-visible logic** — low-priority tasks can be deferred multiple frames under load. If a player sees the result, use `Priority >= 5`.

---

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

-- Scheduler:Start() is called automatically by RegisterComponents.
-- You can immediately schedule tasks:
shared.fsm.Scheduler:Schedule({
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
Each `Step` call budgets execution to `Settings.FrameBudget` (default `0.005` seconds / 5ms when constructed via `Scheduler.new()` with no settings). When budget is exhausted mid-batch, remaining due tasks are re-pushed into the heap for the next frame. The aging coefficient `PriorityWeight` defaults to `0.001`.

### Connection vs Task Tracking
Two separate tables are maintained:

* `self._connections` — RunService connections keyed by event name (`Heartbeat`, `Stepped`, ...). Managed by `Start()` / `Stop()`.
* `self._running` — Tasks that are currently mid-execution, keyed by `TaskName`. Managed by `_internalExecute`.

These are kept distinct so that a user task named `"Heartbeat"` cannot collide with the framework's `Heartbeat` RunService connection.

### Lazy Removal
When a task is descheduled, it is removed from `self.Tasks` but **not** from the heap. During `Step`, the scheduler checks `self.Tasks[t.Name] ~= t` and silently discards stale heap entries.

### Task Pool
Tasks are object-pooled via `TaskPool`. `PrunePool()` can reclaim memory if the pool grows beyond 100 objects.

### Free Thread Pool
Task execution uses a coroutine thread pool (`freeThreads`) to avoid per-task coroutine allocation.

---

## ⚠️ Common Pitfalls

1. **Scheduling a recurring task with no `TaskExecutionDelay`** — the task runs on the very next `Step` after scheduling. If you schedule during `RegisterComponents` and want a grace period before first execution, set `TaskExecutionDelay = 1` (or any positive number of seconds).

2. **Using the same `TaskName` twice** — `Schedule` overwrites the existing task silently (decrements `_taskCount` to avoid double-counting). The old task's closure is released via `TaskPool.Release`, but any in-flight execution of the old task completes normally. If two systems schedule under the same name, the last call wins.

3. **Using `RenderStepped` on the server** — `RenderStepped` is a client-only RunService event. Scheduling with `Event = "RenderStepped"` on the server will silently fail to connect (the event doesn't exist server-side), and the task will never run.

4. **Calling `ExecuteTask` every frame as a workaround** — `ExecuteTask` bypasses the frame budget entirely. If your task takes 10ms and you call it every frame at 60fps, you are consuming 600ms/second of compute — use `Schedule` with appropriate priority instead.

5. **Not calling `Stop` in tests** — if you create a `Scheduler.new()` in a test and don't call `Stop()`, the `Heartbeat` connection leaks and continues driving an empty scheduler for the lifetime of the server. Always `Stop()` test schedulers in teardown.

6. **Relying on `PrunePool` to fire automatically** — `PrunePool` is only called if you call it. It does **not** run automatically. If you create thousands of one-shot tasks in a burst (e.g., a wave of enemies), call `Scheduler:PrunePool()` after the burst to reclaim pool memory.

7. **Reading `GetTaskCount` as a queue depth** — `_taskCount` counts *scheduled* tasks, not tasks waiting in the heap. A task scheduled but whose `NextRun` is 30 seconds in the future still increments the counter. For "tasks ready to run this frame", inspect the heap directly or use `PerformanceManager:GetActiveTasks()`.

8. **Assuming `Priority` is a strict ordering** — priority shifts `NextRun` by `priority * PriorityWeight` (default `0.001`). At the default weight, a priority-10 task is only 10ms earlier than a priority-0 task. For truly time-critical ordering, use `ExecuteTask` or separate the tasks across different RunService events.

9. **Forgetting `Initialize(Util)` for per-instance settings** — `Scheduler.new()` uses a default `FrameBudget` of `0.005s`. To use the value from `Settings.Scheduler.FrameBudget`, call `Scheduler:Initialize(shared.fsm.Settings.Scheduler)` after construction. `RegisterComponents()` does **not** do this automatically.

10. **Calling `Clear` to remove a single task** — `Clear` resets the *entire* scheduler (all tasks, heaps, history). Use `Deschedule(name)` to remove one task.

---

## 🔗 See Also

- [Performance Tuning](Performance-Tuning) — frame budget tuning, priority weight configuration, and profiling
- [API: ActorPool](API-ActorPool) — parallel task execution as a complement to frame-sliced scheduling
- [Architecture](Architecture) — how the Scheduler integrates with the FSM update loop
- [API: Orchestrator](API-Orchestrator) — `RegisterComponents` auto-start behavior and `shared.fsm.Scheduler` access
