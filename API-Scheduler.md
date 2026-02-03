# API: Scheduler

The **Scheduler** is the "Pulse" of the framework. It is an advanced, frame-budgeted task manager designed to prevent "Lag Spikes" caused by heavy logic.

---

## ⚡ The Budgeted Execution Model

In a standard Roblox game, if you run a loop that takes 20ms, the game will drop below 60FPS (as 60FPS requires <16ms total per frame). The Scheduler prevents this by "slicing" your tasks.

### The `Step()` Logic:
1.  **Start Timer**: Records the start time of the frame.
2.  **Pull Tasks**: Grabs tasks from a **Binary Heap** (sorted by Priority).
3.  **Check Budget**: After every task, it calculates: `CurrentTime - StartTime`.
4.  **Defer**: If the time spent exceeds the `FrameBudget` (default 2ms), it stops executing and puts remaining tasks back in the queue for the **next frame**.

---

## ⚖️ Task Fairness & Aging

A common problem with priority queues is **Starvation**: a high-priority task (Priority 1) runs so often that a low-priority task (Priority 30) never gets a chance.

### The Aging Mechanism:
The Scheduler solves this using a "Waiting Score":
*   Every time a task is **deferred** (skipped due to budget), its internal "Age" counter increases.
*   The actual execution order is determined by: `(Priority - Age)`.
*   Eventually, a low-priority task will have aged so much that it effectively becomes "High Priority" for one frame, forcing it to run.

---

## 🔧 Core Methods

### `Schedule(params)`
Adds a task to the queue.
*   **TaskName**: Unique ID. If you schedule a task with an existing name, it will **overwrite** the old one.
*   **TaskAction**: The function to run.
*   **Priority**: Higher numbers = Lower priority (Standard FSM priorities apply).
*   **IsRecurringTask**: If `true`, the task will re-add itself to the heap after finishing.
*   **Event**: Which RunService event to bind to (e.g., `Heartbeat`, `Stepped`).

### `ExecuteTask(taskOrName)`
Runs a task **immediately**, bypassing the budget and the queue.
> [!CAUTION]
> Overusing `ExecuteTask` defeats the purpose of the Scheduler. Use it only for critical, time-sensitive logic like User Input handling.

### `GetSyncData()`
Returns a complete snapshot of the scheduler's health, including:
*   **TaskCount**: How many tasks are pending.
*   **LastFrameStats**: How much budget was consumed in the previous frame.
*   **History**: A list of recently completed tasks and their execution times.

---

## 🎚️ Strategy: Performance Tuning

You can adjust the Scheduler's behavior at runtime to fit your game's needs.

```lua
local Scheduler = shared.FSM.Scheduler

-- Increase budget on the Server (where we care less about FPS and more about throughput)
Scheduler.Settings.FrameBudget = 0.005 -- 5ms

-- Enable/Disable aging
Scheduler.Settings.EnableAging = true
```

### 📊 Understanding "Overruns"
If a single task takes 10ms to run, the Scheduler **cannot split that task**. It will run the task, exceed the budget (2ms), and then stop. This is called an "Overrun".
> [!TIP]
> If you have a very heavy logic block, break it into smaller sub-tasks or use `task.wait()` internally to yield back to the Scheduler.

---

## 🏗️ Internal Data Structures

The Scheduler uses a **Min-Heap (Priority Queue)** for O(log n) insertion and extraction. 
*   Tasks are sorted by their `NextRun` timestamp.
*   If two tasks have the same `NextRun`, they are sorted by `Priority`.
*   This ensures that the framework handles even thousands of scheduled tasks with minimal overhead.

---

## 📋 Standard Usage Examples

### 1. A Periodic Cleanup Loop
```lua
Scheduler:Schedule({
    TaskName = "GlobalCleanup",
    TaskAction = function()
        print("Cleaning up inactive entities...")
        -- Logic here
    end,
    TaskExecutionDelay = 60, -- Every minute
    IsRecurringTask = true,
    Priority = 30 -- Background priority
})
```

### 2. A High-Frequency Logic Check
```lua
Scheduler:Schedule({
    TaskName = "CombatCheck",
    TaskAction = function()
        -- Heavy AI calculations
    end,
    Priority = 2 -- High priority
})
```
