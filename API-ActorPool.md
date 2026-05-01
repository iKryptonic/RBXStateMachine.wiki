# API: ActorPool
Round-robin Actor worker pool for offloading CPU-bound, pure-compute jobs to parallel Lua threads.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/ActorPool/init.luau` (111 lines) and `FSM/Orchestrator/Core/ActorPool/Actor/ActorWorker.server.luau`.

---

## 🎯 Overview

`ActorPool` distributes named jobs across a fixed set of Roblox `Actor` instances using round-robin scheduling. Each `Actor` runs its own Lua VM in a desynchronized (parallel) context, allowing true multi-threading for CPU-bound work.

`Submit` is a **blocking** call: the calling thread yields until the worker replies with a result or the 30-second timeout fires. This makes the API feel synchronous while the actual computation happens in parallel.

`ActorPool` is appropriate for embarrassingly-parallel, stateless functions: sort, aggregate, AABB checks, pathfinding heuristics, large array transformations. It is the wrong tool for anything that reads or writes Roblox `Instance` properties, accesses DataStores, or depends on shared server state — those operations require synchronization and cannot safely run in a desynchronized context.

The worker script (`ActorWorker.server.luau`) maintains a `Jobs` table of registered pure functions. Each job receives a single `input` table and returns a single value. Custom jobs can be added to the worker by extending the `Jobs` table in the worker script before deploying.

---

## 🔧 API Reference

### `ActorPool.new(workers)`

- **Summary**: Creates a new pool from an array of pre-existing `Actor` instances.
- **Layer**: Server / Client (wherever Actors are parented)
- **Parameters**:
  - `workers` (`{ Actor }`): Non-empty array of Roblox `Actor` instances. Each actor must have `ActorWorker.server.luau` running inside it.
- **Returns**: `ActorPool` — the pool instance.
- **Behavior / Edge Cases**:
  - Asserts `#workers > 0`; errors immediately if the array is empty or nil.
  - Binds a `"JobResult"` message handler on **every** worker at construction time. The handler resolves the corresponding pending promise by `jobId`.
  - Round-robin counter `_rr` starts at 0 and wraps via `(rr % count) + 1` — the first call goes to worker 1.
  - `_submitTimeout` defaults to 30 seconds; it is not currently configurable via `new()`.
- **Errors / Failure Modes**:
  - `"ActorPool requires at least one worker Actor"` — asserted if `workers` is nil or empty.

```lua
local pool = ActorPool.new({
    script.Parent.Worker1,
    script.Parent.Worker2,
    script.Parent.Worker3,
})
```

---

### `ActorPool:Submit(job)`

- **Summary**: Dispatches a named job to the next worker and blocks until a result is received.
- **Layer**: Server / Client
- **Parameters**:
  - `job` (`Job`): A table `{ name: string, input: any }`.
    - `name` — must match a key in the worker's `Jobs` table.
    - `input` — any value serializable by Roblox's Actor message system (no `Instance` references, no functions).
- **Returns**: `Result` — `{ ok: boolean, output: any?, error: string? }`.
  - On success: `{ ok = true, output = <return value from Jobs[name](input)> }`.
  - On worker error: `{ ok = false, error = "<error message from pcall>" }`.
  - On timeout: `{ ok = false, error = "Job '<name>' timed out after 30s" }`.
- **Behavior / Edge Cases**:
  - Increments an internal `_nextId` counter (no overflow protection; wraps at ~2^53).
  - Sends `"RunJob"` message to the selected worker: `(jobId, job.name, job.input)`.
  - Yields with `task.wait()` in a loop until `done == true` or timeout expires.
  - If the worker replies with an unknown `jobId`, the reply is silently ignored (no-op).
  - Timeout cleans up `_pending[jobId]` to prevent memory leak.
- **Errors / Failure Modes**:
  - Returns `{ ok = false, error = "..." }` — never throws. Always check `result.ok` before using `result.output`.

```lua
local result = pool:Submit({ name = "SortByKey", input = { list = myList, key = "score", descending = true } })
if result.ok then
    print(result.output)  -- sorted list
else
    warn("Job failed:", result.error)
end
```

---

## 📋 Method Inventory

| Method | Signature | Returns | Layer |
| :--- | :--- | :--- | :--- |
| `new` | `(workers: { Actor }) -> ActorPool` | `ActorPool` | Server / Client |
| `Submit` | `(job: Job) -> Result` | `{ ok, output?, error? }` | Server / Client |

**Export types:**

| Type | Shape |
| :--- | :--- |
| `Job` | `{ name: string, input: any }` |
| `Result` | `{ ok: boolean, output: any?, error: string? }` |

---

## 🔧 Job Protocol

The wire protocol between pool and worker is two `Actor:SendMessage` calls:

```
Pool → Worker:   "RunJob"    (jobId: number, jobName: string, jobInput: any)
Worker → Pool:   "JobResult" (jobId: number, ok: boolean, payload: any)
```

The worker enters `task.desynchronize()` before running the job, then calls `task.synchronize()` before sending the result back. Only the computation is parallel; the reply message is sent from the serial context.

**Built-in jobs in `ActorWorker.server.luau`:**

| Job name | Input shape | Output shape |
| :--- | :--- | :--- |
| `SortByKey` | `{ list: { table }, key: string, descending: boolean }` | Sorted `{ table }` |
| `AggregatePerf` | `{ samples: { number } }` | `{ count: number, avg: number }` |

To add a custom job, add an entry to the `Jobs` table in `ActorWorker.server.luau`:

```lua
Jobs.MyCustomJob = function(input)
    -- pure computation only — no Instance access, no DataStore
    return input.value * 2
end
```

---

## 🚀 Examples

### Example 1: Parallel pathfinding for 50 NPCs (batch heuristic)

```lua
-- Each NPC submits a heuristic-only path estimate in parallel.
-- True A* still runs on-thread, but the expensive scoring is offloaded.

local pathPool = ActorPool.new(script.Parent:GetChildren())  -- 4 worker Actors

local function EstimatePaths(npcList: { { StartPos: Vector3, GoalPos: Vector3 } })
    local threads = {}
    for _, npc in ipairs(npcList) do
        table.insert(threads, task.spawn(function()
            local result = pathPool:Submit({
                name  = "ScorePaths",  -- custom job registered in ActorWorker
                input = { start = npc.StartPos, goal = npc.GoalPos },
            })
            if result.ok then
                npc.Score = result.output
            end
        end))
    end
end
```

### Example 2: Batch AABB overlap checks (offline computation)

```lua
-- Check which of 1000 bounding boxes overlap a query box — no Instance access needed.

local result = pool:Submit({
    name  = "AABBOverlap",  -- pure math; add to ActorWorker Jobs
    input = {
        boxes = serializedBBoxList,   -- { { min, max }, ... }
        query = { min = qMin, max = qMax },
    },
})

if result.ok then
    local overlapping = result.output  -- indices of overlapping boxes
end
```

### Example 3: Parallel filtering of large arrays

```lua
-- Filter 10 000 leaderboard entries to top-100 by score, in parallel.

local result = pool:Submit({
    name  = "SortByKey",
    input = {
        list       = leaderboardSnapshot,  -- array of { UserId, Score }
        key        = "Score",
        descending = true,
    },
})

if result.ok then
    local top100 = {}
    for i = 1, math.min(100, #result.output) do
        top100[i] = result.output[i]
    end
end
```

---

## ✅ Best Use Cases

- CPU-bound pure math: sorting, aggregation, AABB checks, distance calculations over large datasets.
- Embarrassingly parallel workloads where each job is independent and stateless.
- Batch operations that would otherwise block the main thread for > 1 ms.

## 💡 Suggested Use Cases

- Parallel pathfinding heuristic scoring for 50+ NPCs.
- Offline stat aggregation (leaderboards, performance reports).
- Array transformation passes (filter, map, reduce) over datasets too large to process inline.

## ❌ Poor Use Cases / Anti-Patterns

- **State-dependent jobs** — Jobs that read or write server-side Lua tables shared with the main thread are unsafe in a desynchronized context. Use main-thread logic instead.
- **Jobs that need `Instance` access** — Reading `workspace.Part.Position` inside a desynchronized Actor requires `task.synchronize()` first, eliminating the parallelism benefit.
- **Sub-millisecond jobs** — `Submit` has overhead from message-passing, round-trip yield, and jobId bookkeeping. If a job completes in < 1 ms, the overhead likely exceeds the computation cost. Run it inline.
- **Long-running jobs without timeout awareness** — The 30-second timeout prevents permanent thread leaks, but a job that takes 25 seconds will block the calling thread for 25 seconds. Split long jobs into smaller chunks.

---

## ⚠️ Common Pitfalls

1. **Passing `Instance` references in `input`** — Actor message serialization cannot transmit `Instance` references. Pass IDs or serialized data instead, then resolve instances on the main thread after the job returns.

2. **Using a single-worker pool for concurrent submissions** — If you call `Submit` from multiple threads simultaneously and have only one worker, jobs queue behind each other. Use at least as many workers as your maximum expected concurrency.

3. **Forgetting to check `result.ok`** — `Submit` never throws. A failed or timed-out job returns `{ ok = false, error = "..." }`. Accessing `result.output` without checking `ok` returns nil for failures.

4. **Adding stateful logic to `ActorWorker`** — The worker script is designed for pure functions. Adding module-level mutable state to `ActorWorker.server.luau` creates shared state across all jobs processed by that worker, which can cause data corruption under concurrent load.

---

## 🔗 See Also

- [Performance Tuning](Performance-Tuning)
- [Architecture](Architecture)
- [Glossary](Glossary)
