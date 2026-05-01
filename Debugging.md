# Debugging
A field guide to diagnosing issues in RBXStateMachine's async, state-driven architecture.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `Logger.luau`, `Scheduler/init.luau`, `BaseStateMachine.luau`, `BaseEntity.luau`, `NetworkManager.luau`, and `ServiceManager/init.luau`. Settings defaults are sourced from `Settings.luau`.

---

## 🎯 Overview

Debugging async, state-driven systems requires a different mental model than debugging linear code. A symptom you observe right now — a stuck FSM, a missing entity, a silent network call — may have been caused by a state transition that completed ten frames ago. The framework's execution is distributed across a centralized Heartbeat loop, a priority-based Scheduler, and a client/server replication layer; none of these are synchronous or trivially inspectable with `print`.

RBXStateMachine provides three complementary lines of defense. First, the **Logger**: every FSM, entity, and subsystem carries a `Logger` instance that records the last 500 events in a circular history buffer. Logs are always written to history even when printing is suppressed — you can query them from a running game or from test code without relying on the Output window. Second, the **ServiceManager**: a client-side developer console with live pages for tasks, FSMs, entities, performance, and settings. It syncs server state every 0.1 s and lets you inspect or mutate the system without modifying code. Third, **tests**: the framework is structured so that state machines and entities can be driven in isolation under Luau test runners — the fastest way to reproduce deterministic bugs.

The most productive debugging workflow starts at the Logger (what did the system log before the symptom?), escalates to the ServiceManager (what is the system doing right now?), and, once a reproduction is clear, drops into tests for a reliable fix. Skipping straight to print-debugging inside state callbacks wastes time because those callbacks run inside protected coroutines that swallow errors — the Logger already captures them as `ERROR`-level entries.

Throughout this guide, code examples assume `FSM` is the top-level module reference (`require(... .RBXStateMachine)`) and `Orchestrator` is `FSM.Orchestrator`.

---

## 🪵 Using the Logger

### Log levels

| Level | Numeric filter value | When the framework uses it |
| :--- | :---: | :--- |
| `ERROR` | 1 | Critical failures: type mismatch in schema, illegal transition, lock mismatch |
| `WARN` | 2 | Suboptimal conditions: no `RegisterStates` override, throttled DataStore write |
| `INFO` | 3 | Expected lifecycle events: entity created, state transition, initialization |
| `DEBUG` | 4 | High-frequency noise: WaitSpan starts, individual packet arrivals, heap operations |

`DEBUG` is the noisiest level and is suppressed by default (default `MinimumLoggingLevel = 3`).

### Filtering via Settings

Two settings control log output. Both live in `Settings.luau`:

```luau
-- Settings.luau defaults:
-- Settings.Logger.DebuggingEnabled = true   (master print toggle)
-- Settings.Logger.MinimumLoggingLevel = 3   (INFO and above)
-- Settings.FSMSettings.LogLevel = 1         (FSM-specific filter, lower = less)

-- Suppress all framework output entirely:
FSM.Settings.Logger.DebuggingEnabled = false

-- Show only ERROR and WARN (silence INFO noise):
FSM.Settings.Logger.MinimumLoggingLevel = 2

-- Show DEBUG-level framework internals:
FSM.Settings.Logger.MinimumLoggingLevel = 4
```

> [!NOTE]
> `Settings.Logger.DebuggingEnabled` is the **master toggle**. Even if `MinimumLoggingLevel` would pass a message, it will not print if `DebuggingEnabled` is `false`. History is **always** recorded regardless of both settings.

> [!IMPORTANT]
> `Settings.FSMSettings.LogLevel` is a separate, lower-resolution filter used by the FSM subsystem (default `1`). It does not affect `Logger.MinimumLoggingLevel`. If FSM-level messages are missing, check both.

### Querying history at runtime

Every Logger instance maintains a circular buffer of the last 500 `LogEntry` records. Use `logger:GetHistory()` to read it without relying on console output:

```luau
-- In a ServerScript or test, after something went wrong:
local entries = myEntity._logger:GetHistory()
for _, entry in ipairs(entries) do
    if entry.Level == "ERROR" or entry.Level == "WARN" then
        print(entry.Timestamp, entry.Level, entry.Message)
    end
end
```

In test code, turn off printing (`DebuggingEnabled = false`) and only assert on history — this keeps test output clean:

```luau
FSM.Settings.Logger.DebuggingEnabled = false
-- ... run test scenario ...
local history = myFSM.Logger:GetHistory()
local errors = {}
for _, e in ipairs(history) do
    if e.Level == "ERROR" then table.insert(errors, e.Message) end
end
assert(#errors == 0, "Unexpected errors: " .. table.concat(errors, ", "))
```

### OperationId correlation

When tracing a multi-step flow (e.g. lock → mutate → commit), pass a shared `OperationId` string so all related log lines are grouped:

```luau
local opId = HttpService:GenerateGUID(false)
entity:AcquireLock(opId)
entity.Health = 50
entity:UpdateEntity(opId)   -- lock + update share same OperationId in history
```

All three resulting log entries carry the same `OperationId` in their history records, making it trivial to grep `GetHistory()` output for a single operation.

### Logging from your own FSM or Entity

Every FSM and entity exposes a `.Logger` property. Use it instead of bare `print` so messages appear in history and in the ServiceManager console:

```luau
function MyAI:OnEnter(fsm)
    fsm.Logger:Log({
        Level = "INFO",
        Message = "AI detected target",
        OperationId = fsm.Id,
        Data = fsm.Target,
    })
end
```

---

## 🖥️ The ServiceManager Console

The ServiceManager is a **client-only** developer console that polls the server for framework state and renders it as a GUI overlay. Enable or disable it via:

```luau
-- Settings.luau
Settings.ServiceManager.Enabled = true  -- default: true
```

> [!CAUTION]
> The ServiceManager is a **development tool**. Disable it in production by setting `Settings.ServiceManager.Enabled = false`. It runs a `task.wait(0.1)` polling loop that adds network overhead and renders a ScreenGui for every player.

### Pages

All pages live under `FSM/Orchestrator/Core/ServiceManager/Runtime/Pages/`.

#### TaskList
Displays all currently scheduled tasks in the Scheduler instance. For each task you see: name, event type, priority, next scheduled run time, total run count, and last run duration. Use this page first when diagnosing whether a specific background job is actually being scheduled at all.

#### FSMs
Lists all active state machines. Columns include: FSM name, current state, `TransitionCount`, `StateDuration`, `IsActive`, and `Priority`. If an FSM is listed but `IsActive` is false, it has not been started (call `:Start()`). If `StateDuration` is growing but the state never changes, the state has no valid outgoing transitions.

#### Visualize
Renders a directed graph of all states for the selected FSM. The graph is auto-rebuilt from the FSM's class definition (ValidStates + transition map) each time you select an entry — it reflects the compiled class, not the runtime state. Use this to sanity-check that your transition map is wired correctly before blaming runtime logic.

#### Entities
Shows all registered entities. For each entity: class name, entity ID, `IsValid`, and the current value of every schema field. If a field shows a stale or unexpected value, check whether `UpdateEntity()` was called after the last write.

#### CreateTask
Lets you manually inject a one-shot task into the Scheduler. Useful for triggering background jobs (save, prune, analytics flush) without restarting the server. Fill in task name, delay, and a Lua function body; the page wraps it in a `Schedule` call.

#### Performance
Shows live frame budget consumption from `Scheduler.LastFrameStats` and per-task timing averages from `PerformanceManager.GetStatsSnapshot`. Columns: task name, average run time (ms), max run time (ms), run count, delayed execution count. Any task with an average near or above `Settings.Scheduler.FrameBudget` (default `0.015` s) is a candidate for optimization.

#### Console
A live log stream — equivalent to the Output window but filtered to framework Logger output only. Messages appear in level-colored lines as they are printed. Use this alongside the Logs page when you need to watch real-time behavior rather than inspect history.

#### Settings
Reads and writes `Settings.luau` values at runtime. Changes take effect immediately without restarting the server. Useful for toggling `DebuggingEnabled`, adjusting `FrameBudget`, or enabling persistence during a live test.

#### Logs
The full Logger history buffer (paginated, up to 500 entries). Sorted newest-first. Filterable by level. Use this after a bug has already occurred to reconstruct the sequence of events that led to it.

---

## 🛠️ Common Bugs

### 1. The "Ghost Entity" bug

**Symptom**: A part is visible in the Workspace, but `Orchestrator.GetEntity(id)` returns `nil`.

**Cause**: The entity was destroyed (removed from the Registry) but the Instance parented under Workspace was not cleaned up — or vice-versa, the Instance was destroyed and triggered `AncestryChanged`, which called `BaseEntity.Destroy()`, invalidating the entity while your code still holds a reference.

**Fix**: Register temporary parts with `self:Manage(instance)` so they are destroyed automatically when the entity is. Do not hold raw `Instance` references outside of `ApplyChanges` — use `entity.Instance` (via the proxy) so you always get the live value.

```luau
function MyEntity:ApplyChanges(changes)
    if changes.ModelRef then
        -- Wrong: raw reference outlives the entity
        -- self._rawModel = changes.ModelRef

        -- Correct: register for auto-cleanup
        self:Manage(changes.ModelRef)
    end
end
```

### 2. The "Stuck FSM" bug (Scheduler budget overrun)

**Symptom**: A state machine is registered and `IsActive` is `true`, but `OnHeartbeat` callbacks stop firing. The FSM appears frozen in one state.

**Cause**: The Scheduler's frame budget (`Settings.Scheduler.FrameBudget`, default `0.015` s) is exhausted, and lower-priority tasks including the FSM tick are being deferred or skipped entirely.

**Fix**:
1. Open the ServiceManager **Performance** page and identify the task consuming the most frame time.
2. Increase `Settings.Scheduler.FrameBudget` temporarily to confirm the FSM resumes.
3. Raise the FSM's `Priority` to `BaseStateMachine.Priorities.High` so it runs more frequently relative to other tasks.
4. Look for unbounded loops inside state callbacks — any `while true do` without a `task.wait()` will block the coroutine and saturate the budget.

```luau
-- Check frame stats from code:
local stats = myScheduler.LastFrameStats
print(stats.FrameTime, stats.TaskCount, stats.Budget)
```

### 3. Transition loops (A → B → A)

**Symptom**: The console floods with `"Transition: A -> B"` followed immediately by `"Transition: B -> A"`, repeating every frame.

**Cause**: State A's `OnEnter` (or `Transitions` condition) immediately sets `fsm.State = "B"`, and state B's `OnEnter` immediately sets `fsm.State = "A"`. Neither state has any dwell time.

**Fix**: Add a `WaitSpan` before the looping transition, or gate the transition behind a condition that requires actual work to complete.

```luau
self:AddState("Idle", {
    Transitions = {
        { TargetState = "Active", Condition = function(fsm)
            return fsm.Entity.HasTarget   -- must be true to leave Idle
        end }
    }
})

-- Or use WaitSpan to enforce minimum dwell time:
fsm.WaitSpan = 0.5
fsm.State = "OtherState"
```

### 4. Replication missing on client

**Symptom**: Server commits `UpdateEntity()` successfully. Client's `ApplyChanges` is never called, or `entity.SomeField` reads the schema default instead of the server value.

**Cause** (most common): The schema field is not marked `Replicate = true`. Only fields with `Replicate = true` are included in the delta sent to clients. Less commonly: the client module that defines the entity class was never `require`d on the client, so the entity was never constructed there.

**Fix**: Ensure every field you need on the client is declared with `Replicate = true` in the schema. Ensure the client calls `Orchestrator:RegisterComponents()` which triggers entity module discovery and construction.

```luau
-- Schema definition — server only by default:
Schema = {
    Health = { Type = "number", Default = 100, Replicate = true,  Persist = false },
    InternalFlag = { Type = "boolean", Default = false, Replicate = false }, -- server-only
}
```

### 5. Lock contention (`AcquireLock` returns false)

**Symptom**: `entity:AcquireLock(callerId)` returns `false`. A subsequent `entity:UpdateEntity(callerId)` logs `"Lock mismatch"` and also fails.

**Cause**: Another caller already holds the lock (entity's `EntityLocked` is `true` under a different ID), or you are calling `UpdateEntity` with a different `callerId` than the one used to acquire the lock.

**Fix**: Release the lock after the commit, and always pair `AcquireLock` / `UpdateEntity` / `ReleaseLock` with matching IDs.

```luau
local callerId = "SystemA"
if entity:AcquireLock(callerId) then
    entity.Health = entity.Health - 10
    entity:UpdateEntity(callerId)
    entity:ReleaseLock(callerId)
else
    -- Another system holds the lock; retry next frame or skip
    warn("Could not acquire lock on entity " .. entity.OwnerId)
end
```

### 6. Persistence not saving

**Symptom**: Entity data is not persisted across server restarts. `PersistenceManager.SaveState` appears to be a no-op.

**Cause** (check in order):
1. `Persistent = true` was not passed when creating the entity.
2. `Settings.DataStore.PersistenceEnabled` is `false` (default: `true`).
3. The entity class does not override `Serialize()`, so `controller:Save` returns `(false, "EntityMissingSerialize")`.
4. The DataStore is throttled — writes within 7 seconds of the previous write are rejected.

**Fix**:

```luau
-- 1. Pass Persistent = true at creation:
Orchestrator.CreateEntity({
    EntityClass = "PlayerData",
    EntityId = tostring(player.UserId),
    Persistent = true,
    PersistenceKey = "Player_" .. player.UserId,
    Context = { Instance = playerModel },
})

-- 2. Mark fields with Persist = true in the schema:
Schema = {
    Coins = { Type = "number", Default = 0, Persist = true, Replicate = false },
}

-- 3. Override Serialize if you need custom payload shaping:
function MyEntity:Serialize()
    return { Coins = self.Coins }
end
```

### 7. Scheduler skipping tasks (frame budget overrun)

**Symptom**: A scheduled task runs sporadically or with unpredictable delay, even though its `TaskExecutionDelay` is small. The ServiceManager Performance page shows `FrameTime` consistently near or above `FrameBudget`.

**Cause**: A heavy task (long computation, synchronous DataStore read, deeply nested table iteration) exceeds the frame budget. The Scheduler is designed to stop processing tasks once the budget is exhausted; remaining tasks are deferred to the next frame.

**Fix**: Break heavy work into smaller increments across multiple frames. Raise `FrameBudget` only if you are certain the extra frame time is available. Use `task.spawn` for fire-and-forget work that does not need budget protection.

```luau
-- Check per-task average:
local avg = myScheduler.PerformanceManager:GetTaskAverage("HeavyTask")
print(string.format("HeavyTask avg: %.2f ms", avg * 1000))

-- Split work: schedule in batches
local BATCH_SIZE = 50
local index = 1
Scheduler:Schedule({
    TaskName = "ProcessBatch",
    IsRecurringTask = true,
    TaskAction = function()
        for i = index, math.min(index + BATCH_SIZE - 1, #allItems) do
            processItem(allItems[i])
        end
        index += BATCH_SIZE
        if index > #allItems then
            Scheduler:Deschedule("ProcessBatch")
        end
    end,
})
```

### 8. Signal listener leak (connections never disconnected)

**Symptom**: Memory usage climbs over time. Entity or FSM callbacks fire after the object should have been destroyed. State change listeners accumulate per instance.

**Cause**: `RBXScriptConnection`s or Signal connections created inside entity/FSM code are stored in local variables and never disconnected. Because Roblox connections hold a reference to their callback closure, they also prevent garbage collection of any upvalues (including the entity itself).

**Fix**: Pass every connection through `self:Manage(conn)`. For per-state connections created in `OnEnter`, disconnect in `OnLeave`, or use `Manage` on the FSM if the connection should last the FSM's lifetime.

```luau
-- Wrong: connection outlives the entity
RunService.Heartbeat:Connect(function(dt)
    entity.Timer += dt
end)

-- Correct: auto-disconnected on entity:Destroy()
self:Manage(RunService.Heartbeat:Connect(function(dt)
    self.Timer += dt
end))
```

See: [Best Practices — Mid-loop connections](Best-Practices).

### 9. Sub-machine never finishes (missing `TerminalStates`)

**Symptom**: A sub-machine created to perform a finite task (e.g. an animation sequence, a pathfinding job) never fires its `Completed` signal. The parent FSM waits on it indefinitely.

**Cause**: `TerminalStates` was not passed to the sub-machine constructor (or the terminal state name does not exactly match a name in `ValidStates`). Without terminal states the machine never transitions to a completed status; `IsActive` remains `true` forever.

**Fix**: Always declare `TerminalStates` for finite sub-machines. If the state name is misspelled or absent from `ValidStates`, the Logger will emit a `WARN` at construction time.

```luau
local subMachine = BaseStateMachine.new({
    Id = "anim-" .. entity.OwnerId,
    Name = "AnimSequence",
    ValidStates = { "Start", "Playing", "Done", "Failed" },
    TerminalStates = { "Done", "Failed" },   -- required for Completed to fire
    InitialState = "Start",
})

subMachine.Completed:Connect(function()
    parentFSM.State = "Idle"
end)
subMachine:Start()
```

### 10. Schema validation errors (type mismatch, unknown field)

**Symptom**: Assigning a value to an entity property is silently ignored (WARN logged), or a property always reads its schema Default.

**Cause**: The value's type does not match the schema's declared `Type`, or you are writing to a key that does not exist in the schema at all. Both cases are caught by `__newindex` and logged as `WARN` without throwing.

**Fix**: Match the exact Luau `typeof()` string expected by the schema, or use `"any"` as the schema type if the field is polymorphic.

```luau
-- Schema declares:  Health = { Type = "number", Default = 100 }

entity.Health = "full"  -- WARN: Type Mismatch — expected number, got string
entity.Health = 80      -- OK

-- Unknown key:
entity.Speed = 10       -- WARN: Cannot set property 'Speed' — not in Schema
```

### 11. NetworkManager: ServerRequest hangs

**Symptom**: A client call to `NetworkManager.ServerRequest("MyOp", ...)` yields forever. The client thread never resumes.

**Cause**: No handler was registered on the server for `"MyOp"` via `NetworkManager.RegisterServerRequest`. `HandleAppRequest` looks up the name in `ServerRequestCallbacksSync` and returns `nil` without firing the RemoteFunction's response, causing the client to wait indefinitely.

**Fix**: Register the handler on the server **before** any client can invoke it — typically in the same Script that initializes the Orchestrator.

```luau
-- Server (must run before clients connect):
NetworkManager.RegisterServerRequest("MyOp", function(player, arg1)
    return { Result = doWork(arg1) }
end)

-- Client:
local result = NetworkManager.ServerRequest("MyOp", "input")
-- result is now { Result = ... }
```

> [!CAUTION]
> `ServerRequest` uses `RemoteFunction:InvokeServer`, which yields the **calling thread** until the server responds. If the server handler errors and returns nothing, the client thread can hang indefinitely. Wrap the handler body in `pcall` or return a safe default on failure.

### 12. EventBus `AwaitEventBus` latency

**Symptom**: Code waiting for an EventBus to become available (e.g. on the client before the server registers it) responds with up to 100 ms delay.

**Cause**: `NetworkManager.AwaitEventBus` polls with `task.wait(0.1)` in a loop. This is a deliberate trade-off — the function is designed for one-time setup waits, not latency-sensitive paths.

**Fix**: For low-latency response to events on buses that already exist, use `NetworkManager.GetEventBus(name):Connect(callback)` directly. Reserve `AwaitEventBus` for initialization code that runs once at startup.

```luau
-- High latency (up to 100 ms per check): only acceptable for setup
local bus = NetworkManager.AwaitEventBus("GameReady", 10)

-- Zero latency for already-registered buses:
local bus = NetworkManager.GetEventBus("GameReady")
if bus then
    bus:Connect(function(data) handleGameReady(data) end)
end
```

### 13. `ApplyChanges` side effects causing re-entrance

**Symptom**: Calling `entity:UpdateEntity()` inside `ApplyChanges` (directly or indirectly through a fired Signal) causes the entity to emit duplicate state updates, triggers re-entrancy warnings, or produces infinite loops.

**Cause**: `ApplyChanges` is the **commit callback** — it is called by `UpdateEntity()` after changes are flushed. If `ApplyChanges` itself calls `UpdateEntity()`, you create a re-entrant commit cycle.

**Fix**: `ApplyChanges` should only **react** to committed data (update Instances, fire signals, replicate). It must never call `UpdateEntity()` or mutate schema properties. Schedule deferred work with `task.defer` if a reaction needs to trigger a future commit.

```luau
-- Wrong: UpdateEntity inside ApplyChanges
function MyEntity:ApplyChanges(changes)
    self.Part.Size = Vector3.new(changes.Scale, 1, 1)
    self:UpdateEntity()  -- ❌ re-entrant commit
end

-- Correct: react only, defer any follow-up commits
function MyEntity:ApplyChanges(changes)
    self.Part.Size = Vector3.new(changes.Scale or 1, 1, 1)
    if changes.TriggerEffect then
        task.defer(function()
            -- safe: runs after current commit completes
            self.EffectPlayed = true
            self:UpdateEntity()
        end)
    end
end
```

See: [Registration Guide — ApplyChanges](Registration-Guide).

---

## 📈 Profiling Strategies

### Frame budget visibility

`Scheduler.LastFrameStats` is updated every Heartbeat tick. Poll it from a ServerScript or the ServiceManager Performance page to see real-time budget consumption:

```luau
RunService.Heartbeat:Connect(function()
    local s = myScheduler.LastFrameStats
    if s.FrameTime > s.Budget * 0.8 then
        warn(string.format("Budget at %.0f%% — %d tasks ran in %.2f ms",
            (s.FrameTime / s.Budget) * 100, s.TaskCount, s.FrameTime * 1000))
    end
end)
```

### Per-task averages

`PerformanceManager.GetStatsSnapshot()` returns a table keyed by task name, each entry containing `Average`, `MaxRunTime`, and `RunCount`. Use this to identify which task is the hottest:

```luau
local snap = myScheduler.PerformanceManager:GetStatsSnapshot()
for name, stats in pairs(snap) do
    print(name, string.format("avg=%.2fms max=%.2fms runs=%d",
        stats.Average * 1000, stats.MaxRunTime * 1000, stats.RunCount))
end
```

### FSM hot-loop detection via `TransitionCount` and `StateDuration`

`fsm.TransitionCount` increments on every transition. `fsm.StateDuration` resets to 0 on each transition. A combination of high `TransitionCount` and low `StateDuration` is the signature of a tight transition loop:

```luau
-- Flag FSMs that have transitioned more than 100 times with < 0.05 s average dwell
if fsm.TransitionCount > 100 and (fsm.TotalDuration / fsm.TransitionCount) < 0.05 then
    warn(fsm.Name .. " may be in a tight loop")
end
```

### Bisecting with `task.cancel`-style patterns

To isolate which state or callback is causing a problem, temporarily disable subsystems by descheduling their tasks one at a time. The Scheduler's `Deschedule(name)` call is side-effect-free and does not affect other scheduled tasks:

```luau
-- Disable one background task to see if the bug disappears:
myScheduler:Deschedule("AutoSave")
-- Reproduce the bug scenario
-- Re-enable:
myScheduler:Schedule({ TaskName = "AutoSave", IsRecurringTask = true, TaskAction = autoSaveFn, TaskExecutionDelay = 60 })
```

For FSMs, use `BaseStateMachine.DisableInternalLoop()` to stop the global Heartbeat tick for all machines simultaneously, then call `BaseStateMachine.Step(dt)` manually from a test loop to advance at a controlled rate.

---

## 🚨 Common Mistakes

1. **Setting `fsm.State` from `OnHeartbeat` without a condition guard** — `OnHeartbeat` fires every tick at the FSM's priority rate. Setting `fsm.State` unconditionally causes a transition on every frame, flooding the log and burning `TransitionCount`.

2. **Calling `UpdateEntity()` without staging changes first** — `UpdateEntity()` is a no-op and returns `false` if `Pending` is empty. Always assign at least one schema field before committing.

3. **Forgetting `Replicate = true` on schema fields and wondering why the client is stale** — the client only receives fields marked for replication. Forgetting this is the single most common cause of "it works on the server but not the client" bugs.

4. **Not calling `entity:ReleaseLock(callerId)` after `UpdateEntity()`** — if you acquire a lock and then skip the release (e.g. because an error was thrown), the entity stays locked permanently until the session ends. Use `pcall` or the `Manage`-style cleanup pattern to guarantee release.

5. **Passing `TerminalStates` that are not in `ValidStates`** — the constructor logs a `WARN` and silently drops the offending name. The FSM will run but never complete, since no state in the machine matches the (discarded) terminal definition.

6. **Calling `Orchestrator:RegisterComponents()` after requiring entity/FSM modules** — entity and FSM subclass modules use `shared.Entity` and `shared.FSM` which are populated by `RegisterComponents`. Requiring them first produces `"attempt to index nil"` errors.

7. **Using `ServerRequest` for high-frequency per-frame queries** — `ServerRequest` invokes a `RemoteFunction` which yields the client thread and consumes replication budget. For data that changes every frame, replicate it as a schema field instead.

---

## 🔗 See Also

- [FAQ & Troubleshooting](FAQ) — quick answers for common error messages
- [Best Practices](Best-Practices) — patterns for clean entity and FSM code
- [API: Logger](API-Logger) — full Logger API reference
- [API: Scheduler](API-Scheduler) — Scheduler API, frame budget, and task priority
- [API: ServiceManager](API-ServiceManager) — ServiceManager public API and page reference
- [Production Readiness](Production-Readiness) — what to disable/harden before shipping
- [Glossary](Glossary) — definitions for OperationId, TerminalState, WaitSpan, and other terms
