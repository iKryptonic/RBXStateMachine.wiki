# API: Scheduler

The **Scheduler** is the frame-budgeted task runner used by the Orchestrator and by ServiceManager's live task views.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/Core/Scheduler/init.luau`, `TaskPool.luau`, and the TASKS dashboard subsystem.

---

## 🎯 Overview

The Scheduler maintains a min-heap per RunService event and executes due tasks until the frame budget is exhausted.

Key points in the current implementation:
- `RegisterComponents()` creates a Scheduler instance and starts it automatically.
- higher numeric `Priority` values shift `NextRun` earlier via `delay - (priority * PriorityWeight)`.
- each task records `RunCount`, timing metrics, memory metrics, and `LastRunTime`.
- ServiceManager uses `LastRunTime` plus an adaptive active window to decide whether a task is `active` or `idle`.

---

## 🔧 Core Methods

### `Schedule(params)`
Schedules a task.

| Field | Type | Notes |
| :--- | :--- | :--- |
| `TaskName` | `string` | Unique key |
| `TaskAction` | `function` | Required |
| `TaskExecutionDelay` | `number?` | Defaults to `0` |
| `IsRecurringTask` | `boolean?` | Defaults to `false` |
| `Priority` | `number?` | Defaults to `1` |
| `Event` | `string?` | Defaults to `Heartbeat` |

When reusing a task name, the new task replaces the old registry entry and lazy heap cleanup discards stale entries later.

### `Deschedule(name)`
Cancels a scheduled task by name.

### `ExecuteTask(taskOrName)`
Runs a task immediately, bypassing the frame budget.

### `Start()` / `Stop()`
Connects or disconnects the scheduler from RunService events.

### `Step(eventName?)`
Internal execution loop for a single event heap.

---

## 📊 Runtime data exposed by tasks

Task objects now include:
- `RunCount`
- `TotalRunTime`
- `MaxRunTime`
- `TotalMemory`
- `MaxMemory`
- `CreationTime`
- `LastRunTime`

`LastRunTime` is updated every time a task begins executing and is the field the dashboard uses for "last ran" displays.

---

## 🖥️ ServiceManager TASKS status model

The TASKS dashboard does **not** rely only on `_running`, because fast tasks are rarely caught mid-execution.

Instead, it derives status from run-count deltas and an adaptive active window:

```lua
activeWindow = math.max(3.0, TaskExecutionDelay * 2)
```

Examples:
- `Delay = 0` heartbeat task → active window is `3s`
- `Delay = 5` recurring poll → active window is `10s`

This keeps regularly scheduled tasks from flickering between `active` and `idle` between runs.

---

## ⚙️ Sync & inspection methods

### `GetSyncData()`
Returns the scheduler snapshot consumed by ServiceManager.

Shape:
- `Tasks`
- `Logs`
- `Settings`
- `History`
- `LastFrameStats`
- `TaskStats`

### `GetTask(name)`
Returns one task by name.

### `GetTaskCount()`
Returns the O(1) scheduled-task count.

### `ResetTask(name)`
Resets timing counters for a task.

### `Clear()`
Clears tasks, heaps, history, and stats.

### `PrunePool()`
Shrinks the shared task pool if it has grown large.

### `CheckAdmin(player)`
Admin gate used by scheduler-side remote tools.

---

## 📐 Scheduling notes

### Priority weighting
Current weighted time formula:

```lua
NextRun = os.clock() + delay - (priority * PriorityWeight)
```

So **larger numeric priority values run sooner**, not later.

### Event heaps
The scheduler keeps separate heaps for events such as:
- `Heartbeat`
- `Stepped`
- `PreSimulation`
- `PostSimulation`
- `PreAnimation`
- client-only `RenderStepped` / `PreRender`

### Task pooling
Task descriptor tables are recycled through `TaskPool`.

---

## 📋 Method Inventory

| Method | Summary |
| :--- | :--- |
| `Initialize(Util)` | Static init |
| `new(settings?)` | Create isolated Scheduler instance |
| `Schedule(params)` | Add task |
| `Deschedule(name)` | Remove task |
| `ExecuteTask(taskOrName)` | Immediate execution |
| `Start()` | Connect RunService listeners |
| `Stop()` | Disconnect RunService listeners |
| `Step(eventName?)` | Process one heap |
| `GetTask(name)` | Read task |
| `GetTaskCount()` | Count tasks |
| `ResetTask(name)` | Reset task stats |
| `GetSyncData()` | Build dashboard snapshot |
| `AddToHistory(task, status, duration, err?)` | Append history entry |
| `GenerateKey()` | GUID helper |
| `PrunePool()` | Shrink TaskPool |
| `CheckAdmin(player)` | Scheduler admin check |
| `Clear()` | Full scheduler reset |

---

## ⚠️ Common Pitfalls

1. **Assuming `_running` is enough to detect activity** — use `LastRunTime` / dashboard status instead.
2. **Forgetting priority semantics** — the current scheduler treats bigger numeric priorities as earlier weighted runs.
3. **Using `ExecuteTask()` as the default path** — this skips frame-budget protection.
4. **Reading `active`/`idle` as exact runtime truth** — those badges are intentionally smoothed for usability.

---

## 🔗 See Also

- [API: Orchestrator](API-Orchestrator)
- [API: ServiceManager](API-ServiceManager)
- [Performance Tuning](Performance-Tuning)
- [Architecture](Architecture)
