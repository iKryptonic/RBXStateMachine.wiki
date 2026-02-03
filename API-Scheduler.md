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
Runs a task **immediately**, bypassing the budget and the queue.
> [!CAUTION]
> Overusing `ExecuteTask` defeats the purpose of the Scheduler. Use it only for critical, time-sensitive logic like User Input handling.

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

---

## 📚 Comprehensive Usage Examples

### Example 1: Recurring vs One-Time Tasks

This example demonstrates the difference between recurring and one-time scheduled tasks.

```lua
--[[
    File: ServerScriptService/SchedulerExamples.server.luau
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Scheduler
local Scheduler = shared.FSM.Scheduler

-- Example 1: ONE-TIME task (runs once then removes itself)
Scheduler:Schedule({
    TaskName = "InitializeWorld",
    TaskAction = function()
        print("[Scheduler] World initialization running...")
        
        -- Perform expensive setup
        for i = 1, 1000 do
            -- Some initialization work
        end
        
        print("[Scheduler] World initialization complete")
        -- This task will NOT run again
    end,
    Priority = 1, -- High priority
    TaskExecutionDelay = 0, -- Run as soon as possible
    IsRecurringTask = false -- DEFAULT: One-time task
})

-- Example 2: RECURRING task (runs repeatedly)
Scheduler:Schedule({
    TaskName = "AutoSaveLoop",
    TaskAction = function()
        print("[Scheduler] Auto-save triggered at:", tick())
        
        -- Save all player data
        local Players = game:GetService("Players")
        for _, player in Players:GetPlayers() do
            -- Save player data logic
            print("  Saving data for:", player.Name)
        end
        
        -- This task will run again after the delay
    end,
    Priority = 20, -- Low priority (background task)
    TaskExecutionDelay = 60, -- Run every 60 seconds
    IsRecurringTask = true -- RECURRING: Task re-schedules itself
})

-- Example 3: Recurring task with dynamic delay
local cleanupInterval = 30
Scheduler:Schedule({
    TaskName = "CleanupInactiveEntities",
    TaskAction = function()
        print("[Scheduler] Cleanup running...")
        
        local Orchestrator = shared.FSM.Orchestrator
        local cleaned = 0
        
        -- Clean up inactive entities
        for _, entity in Orchestrator.GetAllEntities() do
            if entity.LastActiveTime and tick() - entity.LastActiveTime > 300 then
                Orchestrator.DeleteEntity(entity.Id)
                cleaned = cleaned + 1
            end
        end
        
        print("[Scheduler] Cleaned up", cleaned, "inactive entities")
        
        -- Adjust interval based on load (dynamic behavior)
        if cleaned > 10 then
            cleanupInterval = 15 -- Clean more frequently if many inactive
        else
            cleanupInterval = 60 -- Clean less frequently if few inactive
        end
    end,
    Priority = 25,
    TaskExecutionDelay = cleanupInterval,
    IsRecurringTask = true
})

-- Example 4: Conditional recurring task (can stop itself)
local monitoringEnabled = true

Scheduler:Schedule({
    TaskName = "PerformanceMonitor",
    TaskAction = function()
        if not monitoringEnabled then
            -- Stop this task by descheduing it
            Scheduler:Deschedule("PerformanceMonitor")
            print("[Scheduler] Performance monitoring stopped")
            return
        end
        
        -- Monitor performance metrics
        local stats = Scheduler:GetSyncData()
        print("[Scheduler] Active tasks:", stats.TaskCount)
        print("[Scheduler] Last frame budget used:", stats.LastFrameStats.TimeSpent, "ms")
        
        -- Warn if budget is consistently exceeded
        if stats.LastFrameStats.TimeSpent > Scheduler.Settings.FrameBudget * 1000 then
            warn("[Scheduler] Budget exceeded! Optimize heavy tasks.")
        end
    end,
    Priority = 15,
    TaskExecutionDelay = 5,
    IsRecurringTask = true
})

-- Later: Disable monitoring
task.delay(30, function()
    monitoringEnabled = false
    print("Monitoring will stop on next run")
end)

-- Example 5: One-time delayed task (like task.delay but budgeted)
Scheduler:Schedule({
    TaskName = "DelayedAnnouncement",
    TaskAction = function()
        print("[Scheduler] ANNOUNCEMENT: Server restart in 5 minutes!")
        
        -- Send message to all players
        local Players = game:GetService("Players")
        for _, player in Players:GetPlayers() do
            -- Send announcement
        end
    end,
    Priority = 5,
    TaskExecutionDelay = 300, -- Wait 5 minutes (300 seconds)
    IsRecurringTask = false -- One-time announcement
})

print("[Scheduler] All example tasks scheduled")
```

---

### Example 2: Priority-Based Scheduling

This example demonstrates how task priorities affect execution order and how to optimize performance.

```lua
--[[
    File: ServerScriptService/PriorityExamples.server.luau
    Demonstrates priority levels and their impact
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Scheduler
local Scheduler = shared.FSM.Scheduler

-- PRIORITY SCALE: Lower number = Higher priority
-- Priority 1: Critical, runs every frame (e.g., camera control)
-- Priority 5: Important, runs every ~5 frames (e.g., AI decisions)
-- Priority 10: Normal, runs every ~10 frames (e.g., updates)
-- Priority 20: Low, runs every ~20 frames (e.g., background tasks)
-- Priority 30: Very low, runs every ~30 frames (e.g., analytics)

-- Example 1: CRITICAL priority (1-2) - Runs almost every frame
Scheduler:Schedule({
    TaskName = "InputProcessing",
    TaskAction = function()
        -- Process player input (critical for responsiveness)
        -- Keep this VERY fast (< 1ms)
        
        -- Example: Update camera based on input
        print("[Priority 1] Processing input...")
    end,
    Priority = 1, -- HIGHEST priority
    IsRecurringTask = true
})

-- Example 2: HIGH priority (3-5) - Important game logic
Scheduler:Schedule({
    TaskName = "CombatUpdate",
    TaskAction = function()
        -- Update active combat systems
        -- Should complete in < 2ms
        
        print("[Priority 5] Updating combat systems...")
        
        -- Update all active combat NPCs
        local combatCount = 0
        -- Combat update logic here
        combatCount = combatCount + 1
        
        -- If too many active combats, might need to adjust priority
        if combatCount > 50 then
            print("[Priority 5] Warning: Many active combats, consider optimization")
        end
    end,
    Priority = 5, -- HIGH priority
    IsRecurringTask = true
})

-- Example 3: MEDIUM priority (10-15) - Normal updates
Scheduler:Schedule({
    TaskName = "EntityUpdate",
    TaskAction = function()
        -- Update entities that aren't time-critical
        -- Can take 3-5ms
        
        print("[Priority 10] Updating entities...")
        
        local Orchestrator = shared.FSM.Orchestrator
        local entities = Orchestrator.GetAllEntities()
        
        -- Process a batch of entities
        local processed = 0
        for _, entity in entities do
            if entity.NeedsUpdate then
                -- Update entity
                processed = processed + 1
            end
            
            -- Stop if we've done enough work this frame
            if processed > 20 then break end
        end
    end,
    Priority = 10, -- MEDIUM priority
    IsRecurringTask = true
})

-- Example 4: LOW priority (20-25) - Background tasks
Scheduler:Schedule({
    TaskName = "DataStoreSync",
    TaskAction = function()
        -- Sync data to DataStore (not time-critical)
        -- Can take 5-10ms
        
        print("[Priority 20] Syncing data...")
        
        -- Save dirty entities
        local Orchestrator = shared.FSM.Orchestrator
        for _, entity in Orchestrator.GetAllEntities() do
            if entity.IsDirty and entity.PersistenceKey then
                -- Save to DataStore
                -- This is expensive but low priority
            end
        end
    end,
    Priority = 20, -- LOW priority
    TaskExecutionDelay = 10, -- Only run every 10 seconds
    IsRecurringTask = true
})

-- Example 5: VERY LOW priority (30+) - Analytics and logging
Scheduler:Schedule({
    TaskName = "AnalyticsReporting",
    TaskAction = function()
        -- Send analytics to external service
        -- Can be slow, doesn't matter for gameplay
        
        print("[Priority 30] Sending analytics...")
        
        -- Collect and send metrics
        local metrics = {
            ActivePlayers = #game:GetService("Players"):GetPlayers(),
            ServerUptime = tick(),
            -- etc.
        }
        
        -- Send to analytics service (HTTP request, etc.)
    end,
    Priority = 30, -- VERY LOW priority
    TaskExecutionDelay = 60, -- Only run every minute
    IsRecurringTask = true
})

-- Example 6: Dynamic priority adjustment
local aiTaskPriority = 5

Scheduler:Schedule({
    TaskName = "AdaptiveAI",
    TaskAction = function()
        print("[Adaptive Priority", aiTaskPriority, "] AI update...")
        
        -- Perform AI calculations
        local Orchestrator = shared.FSM.Orchestrator
        local activeFSMs = 0
        
        -- Count active FSMs
        -- (In real code, you'd get this from Orchestrator)
        activeFSMs = 25
        
        -- Adjust priority based on load
        if activeFSMs > 50 then
            -- Many FSMs active, lower AI priority
            aiTaskPriority = 15
            print("[Adaptive] High load, reducing AI priority")
        elseif activeFSMs < 10 then
            -- Few FSMs active, can afford higher priority
            aiTaskPriority = 5
            print("[Adaptive] Low load, increasing AI priority")
        end
        
        -- Reschedule with new priority
        Scheduler:Schedule({
            TaskName = "AdaptiveAI",
            TaskAction = nil, -- Will reuse this function
            Priority = aiTaskPriority,
            IsRecurringTask = true
        })
    end,
    Priority = aiTaskPriority,
    IsRecurringTask = true
})

print("[Scheduler] Priority examples scheduled")
```

---

### Example 3: Budgeting and Performance Monitoring

This example shows how to monitor scheduler performance and adjust budgets dynamically.

```lua
--[[
    File: ServerScriptService/PerformanceManagement.server.luau
    Advanced scheduler performance monitoring and optimization
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Scheduler
local Scheduler = shared.FSM.Scheduler

-- Configure scheduler settings
print("[Performance] Initial frame budget:", Scheduler.Settings.FrameBudget * 1000, "ms")

-- Example 1: Monitor budget usage
local function SetupBudgetMonitoring()
    Scheduler:Schedule({
        TaskName = "BudgetMonitor",
        TaskAction = function()
            local stats = Scheduler:GetSyncData()
            
            -- Get metrics
            local taskCount = stats.TaskCount
            local lastFrameTime = stats.LastFrameStats.TimeSpent or 0
            local budget = Scheduler.Settings.FrameBudget * 1000 -- Convert to ms
            local utilization = (lastFrameTime / budget) * 100
            
            print("=== Scheduler Stats ===")
            print("  Pending tasks:", taskCount)
            print("  Last frame time:", string.format("%.2f", lastFrameTime), "ms")
            print("  Frame budget:", string.format("%.2f", budget), "ms")
            print("  Budget utilization:", string.format("%.1f", utilization), "%")
            
            -- Warn if consistently over budget
            if utilization > 90 then
                warn("[Performance] Scheduler is near capacity!")
                warn("[Performance] Consider: Reducing task frequency, increasing budget, or optimizing tasks")
            end
            
            -- Log history of slow tasks
            if stats.History then
                print("  Recent slow tasks:")
                for i, entry in ipairs(stats.History) do
                    if entry.ExecutionTime > budget * 0.5 then
                        print("    -", entry.TaskName, "took", 
                            string.format("%.2f", entry.ExecutionTime), "ms")
                    end
                    
                    if i >= 5 then break end -- Only show top 5
                end
            end
        end,
        Priority = 30, -- Low priority monitoring
        TaskExecutionDelay = 5, -- Check every 5 seconds
        IsRecurringTask = true
    })
end

SetupBudgetMonitoring()

-- Example 2: Dynamic budget adjustment based on server load
local function SetupDynamicBudget()
    Scheduler:Schedule({
        TaskName = "BudgetAdjuster",
        TaskAction = function()
            local stats = Scheduler:GetSyncData()
            local currentBudget = Scheduler.Settings.FrameBudget
            
            -- Get server performance metrics
            local heartbeatTime = game:GetService("RunService").Heartbeat:Wait()
            local fps = 1 / heartbeatTime
            
            print("[Budget Adjuster] Current FPS:", string.format("%.1f", fps))
            
            if fps < 50 then
                -- Server struggling, reduce budget
                Scheduler.Settings.FrameBudget = math.max(0.001, currentBudget * 0.9)
                print("[Budget Adjuster] Reduced budget to:", 
                    Scheduler.Settings.FrameBudget * 1000, "ms")
            elseif fps > 58 and stats.TaskCount > 10 then
                -- Server healthy with work to do, can increase budget
                Scheduler.Settings.FrameBudget = math.min(0.008, currentBudget * 1.1)
                print("[Budget Adjuster] Increased budget to:", 
                    Scheduler.Settings.FrameBudget * 1000, "ms")
            end
        end,
        Priority = 25,
        TaskExecutionDelay = 10,
        IsRecurringTask = true
    })
end

SetupDynamicBudget()

-- Example 3: Task execution time profiling
local taskMetrics = {}

local function CreateProfiledTask(name, action, priority)
    return function()
        local startTime = tick()
        
        -- Execute the actual task
        action()
        
        local endTime = tick()
        local executionTime = (endTime - startTime) * 1000 -- Convert to ms
        
        -- Track metrics
        if not taskMetrics[name] then
            taskMetrics[name] = {
                TotalTime = 0,
                ExecutionCount = 0,
                MaxTime = 0,
                MinTime = math.huge
            }
        end
        
        local metrics = taskMetrics[name]
        metrics.TotalTime = metrics.TotalTime + executionTime
        metrics.ExecutionCount = metrics.ExecutionCount + 1
        metrics.MaxTime = math.max(metrics.MaxTime, executionTime)
        metrics.MinTime = math.min(metrics.MinTime, executionTime)
        
        -- Warn if task is unexpectedly slow
        local budget = Scheduler.Settings.FrameBudget * 1000
        if executionTime > budget then
            warn(string.format("[Performance] Task '%s' exceeded budget: %.2fms (budget: %.2fms)", 
                name, executionTime, budget))
        end
    end
end

-- Example: Schedule a profiled task
Scheduler:Schedule({
    TaskName = "HeavyComputation",
    TaskAction = CreateProfiledTask("HeavyComputation", function()
        -- Simulate heavy work
        local sum = 0
        for i = 1, 10000 do
            sum = sum + math.sqrt(i)
        end
    end),
    Priority = 10,
    IsRecurringTask = true
})

-- Report metrics periodically
Scheduler:Schedule({
    TaskName = "MetricsReporter",
    TaskAction = function()
        print("\n=== Task Performance Metrics ===")
        for taskName, metrics in pairs(taskMetrics) do
            local avgTime = metrics.TotalTime / metrics.ExecutionCount
            print(string.format("%s:", taskName))
            print(string.format("  Executions: %d", metrics.ExecutionCount))
            print(string.format("  Avg time: %.2f ms", avgTime))
            print(string.format("  Min time: %.2f ms", metrics.MinTime))
            print(string.format("  Max time: %.2f ms", metrics.MaxTime))
        end
    end,
    Priority = 30,
    TaskExecutionDelay = 30,
    IsRecurringTask = true
})

-- Example 4: Emergency task execution (bypasses budget)
local function EmergencyShutdown()
    print("[Emergency] Critical task - executing immediately!")
    
    -- Create the emergency task
    local emergencyTask = {
        Name = "EmergencyShutdown",
        Action = function()
            print("[Emergency] Performing emergency shutdown sequence...")
            
            -- Save all player data
            -- Shut down systems gracefully
            -- etc.
            
            print("[Emergency] Shutdown complete")
        end,
        Priority = 1
    }
    
    -- Execute IMMEDIATELY, bypassing the normal queue and budget
    Scheduler:ExecuteTask(emergencyTask)
    
    -- WARNING: This blocks the current thread until complete
    -- Only use for critical operations!
end

-- Example trigger (admin command, etc.)
-- EmergencyShutdown() -- Uncomment to test

-- Example 5: Handling scheduler overruns
Scheduler:Schedule({
    TaskName = "OverrunDetector",
    TaskAction = function()
        local stats = Scheduler:GetSyncData()
        
        if stats.LastFrameStats.Overruns and stats.LastFrameStats.Overruns > 0 then
            warn(string.format("[Performance] %d tasks overran budget in last frame!", 
                stats.LastFrameStats.Overruns))
            
            -- Possible solutions:
            -- 1. Increase budget
            -- 2. Lower priority of heavy tasks
            -- 3. Break heavy tasks into smaller chunks
            -- 4. Reduce task frequency
            
            print("[Performance] Suggestion: Review task profiling metrics above")
        end
    end,
    Priority = 30,
    TaskExecutionDelay = 5,
    IsRecurringTask = true
})

print("[Performance] Performance monitoring initialized")
print("[Performance] Use taskMetrics table to inspect detailed metrics")
```

---

### Example 4: Advanced Patterns - Batch Processing

This example shows how to use the scheduler for efficient batch processing of large datasets.

```lua
--[[
    File: ServerScriptService/BatchProcessing.server.luau
    Demonstrates batch processing patterns with the scheduler
]]

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

repeat task.wait() until shared.FSM.Scheduler
local Scheduler = shared.FSM.Scheduler

-- Example: Processing a large dataset without lag
local function ProcessLargeDataset()
    -- Simulate a large dataset (e.g., 10,000 items to process)
    local dataset = {}
    for i = 1, 10000 do
        dataset[i] = { Id = i, Value = math.random(1, 100) }
    end
    
    local currentIndex = 1
    local batchSize = 50 -- Process 50 items per frame
    
    print("[Batch] Starting batch processing of", #dataset, "items")
    
    Scheduler:Schedule({
        TaskName = "BatchProcessor",
        TaskAction = function()
            local processed = 0
            
            -- Process a batch
            while currentIndex <= #dataset and processed < batchSize do
                local item = dataset[currentIndex]
                
                -- Perform processing on item
                item.Processed = true
                item.Result = item.Value * 2
                
                currentIndex = currentIndex + 1
                processed = processed + 1
            end
            
            print(string.format("[Batch] Processed %d items (%d / %d total)", 
                processed, currentIndex - 1, #dataset))
            
            -- Check if done
            if currentIndex > #dataset then
                print("[Batch] Processing complete!")
                Scheduler:Deschedule("BatchProcessor")
            end
        end,
        Priority = 15, -- Medium priority
        IsRecurringTask = true -- Keep running until we deschedule it
    })
end

-- Start batch processing
task.delay(2, ProcessLargeDataset)

-- Example: Throttled data synchronization
local dirtyEntities = {}

local function MarkEntityDirty(entityId)
    dirtyEntities[entityId] = true
end

-- Batch sync dirty entities
Scheduler:Schedule({
    TaskName = "EntitySync",
    TaskAction = function()
        local syncCount = 0
        local maxSyncPerFrame = 10
        
        for entityId, _ in pairs(dirtyEntities) do
            -- Sync this entity
            local Orchestrator = shared.FSM.Orchestrator
            local entity = Orchestrator.GetEntity(entityId)
            
            if entity then
                -- Perform sync
                print("[Sync] Syncing entity:", entityId)
                -- entity:SyncToDatabase() -- Your sync logic
                
                dirtyEntities[entityId] = nil
                syncCount = syncCount + 1
                
                if syncCount >= maxSyncPerFrame then
                    break -- Don't sync more than max per frame
                end
            else
                -- Entity was deleted
                dirtyEntities[entityId] = nil
            end
        end
        
        if syncCount > 0 then
            print("[Sync] Synced", syncCount, "entities")
        end
    end,
    Priority = 20, -- Low priority background task
    TaskExecutionDelay = 1, -- Check for dirty entities every second
    IsRecurringTask = true
})

-- Example: Mark some entities as dirty (simulated)
task.delay(1, function()
    for i = 1, 5 do
        MarkEntityDirty("Entity_" .. i)
    end
end)

print("[Batch] Batch processing examples initialized")
```

---

## 🎯 Best Practices

1. **Choose Appropriate Priorities**: Use priority 1-2 only for critical tasks. Most game logic should be priority 5-15.

2. **Keep Tasks Short**: Each task should complete in < 5ms. For longer operations, break them into batches.

3. **Use IsRecurringTask Wisely**: Only use recurring tasks for ongoing operations. One-time tasks are lighter weight.

4. **Monitor Performance**: Regularly check `GetSyncData()` to ensure the scheduler is operating within budget.

5. **Avoid ExecuteTask**: Only use `ExecuteTask()` for critical operations that must run immediately. It bypasses the budget system.

6. **Profile Heavy Tasks**: Wrap expensive tasks in timing code to identify performance bottlenecks.

7. **Dynamic Adjustment**: Adjust task frequency and priority based on server load for optimal performance.

8. **Batch Large Operations**: Process large datasets in chunks across multiple frames to maintain stable FPS.
