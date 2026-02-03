# API: Signal

The **Signal** class is a custom, lightweight event system used throughout the framework. It is an ergonomic alternative to Roblox's `BindableEvent`.

---

## ⚡ Why Use Custom Signals?

Standard Roblox `BindableEvents` are full `Instances`. In a system with 1,000 entities each having 5 events, you would have 5,000 extra instances in your DataModel. 
*   **Signals** are pure Lua tables.
*   They are significantly faster to create and destroy.
*   They do not require the overhead of the DataModel tree.

---

## 🔧 Core Methods

### `Connect(handler)`
Adds a function to be called whenever the signal is fired.
*   **Returns**: A `Connection` object.
*   **Connection:Disconnect()**: Stops the handler from being called.

#### ✅ Best Use Cases
*   **Event Listeners**: Responding to entity state changes, user input, or game events.
*   **Decoupled Communication**: Allowing systems to react to events without direct dependencies.
*   **Multi-Subscriber**: Multiple systems listening to the same event source.
*   **Lifecycle Management**: Using with Manage() for automatic cleanup.

#### 💡 Suggested Use Cases
*   **UI Updates**: Listening to data changes to update displays.
*   **Achievement Systems**: Watching for game events that trigger achievements.
*   **Analytics**: Subscribing to events for logging and metrics.

#### ❌ Poor Use Cases
*   **Without Disconnect**: Never disconnecting (causes memory leaks).
*   **Heavy Handlers**: Running expensive operations in handlers (blocks other handlers).
*   **Circular Dependencies**: Handler A fires signal B which fires signal A.
*   **Immediate Response**: When direct function calls would be simpler and faster.

### `Once(handler)`
Same as `Connect`, but the connection is **automatically destroyed** after the first time it fires.

#### ✅ Best Use Cases
*   **One-Time Events**: Initialization complete, player joined, level loaded.
*   **Promises**: Waiting for a single asynchronous operation to complete.
*   **Temporary Listeners**: Events that should only be handled the first time they occur.
*   **Memory Efficiency**: Automatic cleanup for single-use handlers.

#### 💡 Suggested Use Cases
*   **Tutorial Steps**: Listening for first-time player actions.
*   **Unlock Conditions**: Triggering once when a condition is first met.
*   **Loading Screens**: Removing loading UI on first data ready event.

#### ❌ Poor Use Cases
*   **Recurring Events**: Events that fire multiple times (use Connect instead).
*   **Conditional Repeats**: When you might want to listen again later (Once can't be re-enabled).
*   **Complex Lifecycle**: When you need manual control over disconnection timing.

### `Fire(...args)`
Invokes all connected handlers with the provided arguments.
*   **Asynchrony**: Handlers are executed using `task.spawn()`. This means that if one handler errors or yields, it **does not stop** the other handlers from running.
*   **Order**: Handlers are called in the order they were connected.

#### ✅ Best Use Cases
*   **State Broadcasting**: Notifying all listeners of state changes.
*   **Event Publishing**: Triggering multiple systems from a single event source.
*   **Decoupled Updates**: Updating UI, sounds, and effects without tight coupling.
*   **Multi-System Coordination**: Coordinating responses across different game systems.

#### 💡 Suggested Use Cases
*   **Damage Events**: Notifying UI, sound, VFX systems of damage dealt.
*   **Quest Triggers**: Broadcasting quest events to multiple quest listeners.
*   **Achievement Unlocks**: Notifying achievement, UI, and analytics systems.

#### ❌ Poor Use Cases
*   **High Frequency**: Firing every frame (consider direct calls or frame throttling).
*   **With No Listeners**: Firing signals nobody listens to (wasted processing).
*   **Expecting Order**: Relying on handler execution order for critical logic.
*   **Synchronous Flow**: When you need guaranteed execution before proceeding (handlers are async).

### `Wait()`
Yields the current thread until the signal is fired.
*   **Returns**: The arguments passed to `Fire()`.

#### ✅ Best Use Cases
*   **Synchronization**: Waiting for asynchronous operations to complete.
*   **Sequential Flow**: Pausing execution until an event occurs.
*   **Loading Systems**: Waiting for resources or data to be ready.
*   **Cutscenes**: Pausing script until animation or timing events fire.

#### 💡 Suggested Use Cases
*   **State Transitions**: Waiting for state machine events.
*   **Data Loading**: Pausing until persistence data is loaded.
*   **Multiplayer Sync**: Waiting for all players to be ready.

#### ❌ Poor Use Cases
*   **In Loops**: Yielding in tight loops without timeout (can deadlock).
*   **UI Thread**: Yielding the main UI thread (freezes interface).
*   **Without Timeout**: Waiting indefinitely without fallback (player stuck).
*   **Hot Paths**: Using in performance-critical code (yielding adds latency).

### `Destroy()`
Disconnects all handlers and nullifies the internal list.
> [!IMPORTANT]
> Once a signal is destroyed, it cannot be recovered. Attempting to `Fire()` it will do nothing.

---

## 🧹 Memory Management: The Leak Pitfall

Signals are the #1 source of memory leaks in Roblox if not handled correctly.

### The Problem:
If you `Connect()` to a signal but never `Disconnect()`, the Lua Garbage Collector (GC) cannot remove the handler function. If that function references a table, that table also stays in memory forever.

### The Solution:
The framework provides two ways to stay safe:
1.  **Manual**: Store the connection and call `:Disconnect()` in `OnCleanup()`.
2.  **Automatic**: Pass the connection to `self:Manage(conn)`. This is the **strongly recommended** approach as it ties the lifecycle of the event listener to the lifecycle of the object (Entity/FSM).

```lua
function MyFSM:OnEnter(fsm)
    local conn = SomeGlobalSignal:Connect(function() ... end)
    self:Manage(conn) -- Safe! No leak if fsm is destroyed.
end
```

---

## 📡 Cross-Module Usage

Signals are used as the backbone for:
*   **Entity.StateUpdated**: Fired when `UpdateEntity` commits.
*   **FSM.StateChanged**: Fired during transitions.
*   **Orchestrator.EventBus**: Used for global message passing.

---

## 🧩 Technical Note: Execution Context
Because `task.spawn` is used, signals are fired in a **new thread**. 
*   This is safer than `task.defer` (which waits for the next frame).
*   It is safer than a direct function call (which would crash the original thread if a handler errored).

---

## 📚 Comprehensive Usage Examples

### Example 1: Basic Pub/Sub Pattern

This example demonstrates the fundamental publish-subscribe pattern using signals.

```lua
--[[
    File: ReplicatedStorage/Examples/SignalBasics.luau
    Demonstrates basic signal usage patterns
]]

local Signal = shared.FSM.Signal

-- Example 1: Create and fire a signal
local function BasicSignalExample()
    -- Create a new signal
    local onPlayerScored = Signal.new()
    
    print("=== Basic Signal Example ===")
    
    -- Subscribe to the signal (connect a listener)
    local connection = onPlayerScored:Connect(function(playerName, points)
        print(string.format("Player %s scored %d points!", playerName, points))
    end)
    
    -- Fire the signal (publish an event)
    onPlayerScored:Fire("Alice", 10)
    onPlayerScored:Fire("Bob", 25)
    
    -- Disconnect when done
    connection:Disconnect()
    
    -- This won't print anything (disconnected)
    onPlayerScored:Fire("Charlie", 5)
    
    -- Clean up
    onPlayerScored:Destroy()
end

BasicSignalExample()

-- Example 2: Multiple listeners
local function MultipleListenersExample()
    local onDoorOpened = Signal.new()
    
    print("\n=== Multiple Listeners Example ===")
    
    -- Listener 1: Play sound
    local soundConn = onDoorOpened:Connect(function(doorName)
        print("[Sound System] Playing door sound for:", doorName)
        -- Play sound effect
    end)
    
    -- Listener 2: Update quest
    local questConn = onDoorOpened:Connect(function(doorName)
        print("[Quest System] Checking if", doorName, "is quest objective")
        -- Update quest progress
    end)
    
    -- Listener 3: Analytics
    local analyticsConn = onDoorOpened:Connect(function(doorName)
        print("[Analytics] Recording door opening:", doorName)
        -- Log to analytics
    end)
    
    -- Fire once, all listeners notified
    onDoorOpened:Fire("MainGate")
    
    -- Clean up all connections
    soundConn:Disconnect()
    questConn:Disconnect()
    analyticsConn:Disconnect()
    
    onDoorOpened:Destroy()
end

MultipleListenersExample()

-- Example 3: One-time listener with Once()
local function OnceExample()
    local onGameStart = Signal.new()
    
    print("\n=== Once() Example ===")
    
    -- This listener will auto-disconnect after first fire
    onGameStart:Once(function(mapName)
        print("[Game] Starting game on map:", mapName)
        print("[Game] This will only print once!")
    end)
    
    -- Also add a regular listener for comparison
    local regularConn = onGameStart:Connect(function(mapName)
        print("[Regular Listener] Game starting:", mapName)
    end)
    
    -- First fire: Both listeners execute
    onGameStart:Fire("Forest")
    
    -- Second fire: Only regular listener executes (Once listener auto-disconnected)
    onGameStart:Fire("Desert")
    
    regularConn:Disconnect()
    onGameStart:Destroy()
end

OnceExample()

-- Example 4: Signal arguments (multiple parameters)
local function MultipleArgumentsExample()
    local onCombatEvent = Signal.new()
    
    print("\n=== Multiple Arguments Example ===")
    
    onCombatEvent:Connect(function(attacker, defender, damage, isCritical)
        local critText = isCritical and " (CRITICAL!)" or ""
        print(string.format("%s dealt %d damage to %s%s", 
            attacker, damage, defender, critText))
    end)
    
    -- Fire with multiple arguments
    onCombatEvent:Fire("Knight", "Dragon", 50, false)
    onCombatEvent:Fire("Archer", "Goblin", 35, true)
    onCombatEvent:Fire("Mage", "Skeleton", 80, true)
    
    onCombatEvent:Destroy()
end

MultipleArgumentsExample()

-- Example 5: Error handling in listeners
local function ErrorHandlingExample()
    local onUpdate = Signal.new()
    
    print("\n=== Error Handling Example ===")
    
    -- Listener 1: Will error
    onUpdate:Connect(function()
        print("[Listener 1] Running...")
        error("Something went wrong!") -- This will error
    end)
    
    -- Listener 2: Will still run despite Listener 1 error
    onUpdate:Connect(function()
        print("[Listener 2] Running... (still executed despite previous error)")
    end)
    
    -- Fire the signal
    -- task.spawn ensures Listener 1's error doesn't stop Listener 2
    onUpdate:Fire()
    
    task.wait(0.1) -- Give time for async execution
    print("[Error Handling] Both listeners attempted to run")
    
    onUpdate:Destroy()
end

ErrorHandlingExample()

print("\n✓ Basic signal examples complete")
```

---

### Example 2: Yielding with :Wait()

This example demonstrates how to use Wait() for synchronization and event-driven programming.

```lua
--[[
    File: ReplicatedStorage/Examples/SignalWait.luau
    Demonstrates signal Wait() method for yielding
]]

local Signal = shared.FSM.Signal

-- Example 1: Basic Wait() usage
local function BasicWaitExample()
    print("\n=== Basic Wait() Example ===")
    
    local onDataLoaded = Signal.new()
    
    -- Spawn a thread that will wait for the signal
    task.spawn(function()
        print("[Waiter] Waiting for data to load...")
        
        -- This yields until the signal is fired
        local dataName, dataValue = onDataLoaded:Wait()
        
        print("[Waiter] Data loaded!", dataName, "=", dataValue)
    end)
    
    -- Simulate async data loading
    task.wait(1)
    print("[Loader] Data loaded, firing signal...")
    onDataLoaded:Fire("PlayerStats", { Level = 10, Gold = 500 })
    
    task.wait(0.1) -- Give time for waiter to process
    onDataLoaded:Destroy()
end

BasicWaitExample()

-- Example 2: Wait() with timeout using task.delay
local function WaitWithTimeoutExample()
    print("\n=== Wait() with Timeout Example ===")
    
    local onResponse = Signal.new()
    
    task.spawn(function()
        print("[Client] Waiting for server response...")
        
        local timedOut = false
        local response = nil
        
        -- Start a timeout timer
        local timeoutThread = task.delay(2, function()
            timedOut = true
            print("[Client] Request timed out!")
        end)
        
        -- Wait for response
        response = onResponse:Wait()
        
        -- Cancel timeout if we got a response
        if not timedOut then
            task.cancel(timeoutThread)
            print("[Client] Received response:", response)
        end
    end)
    
    -- Simulate slow server response (will timeout)
    task.wait(3)
    onResponse:Fire("Too late!")
    
    task.wait(0.1)
    onResponse:Destroy()
end

WaitWithTimeoutExample()

-- Example 3: Sequential event waiting
local function SequentialWaitExample()
    print("\n=== Sequential Wait() Example ===")
    
    local onStep1 = Signal.new()
    local onStep2 = Signal.new()
    local onStep3 = Signal.new()
    
    -- Process that waits for multiple events in sequence
    task.spawn(function()
        print("[Process] Starting multi-step process...")
        
        -- Wait for step 1
        print("[Process] Waiting for step 1...")
        local result1 = onStep1:Wait()
        print("[Process] Step 1 complete:", result1)
        
        -- Wait for step 2
        print("[Process] Waiting for step 2...")
        local result2 = onStep2:Wait()
        print("[Process] Step 2 complete:", result2)
        
        -- Wait for step 3
        print("[Process] Waiting for step 3...")
        local result3 = onStep3:Wait()
        print("[Process] Step 3 complete:", result3)
        
        print("[Process] ✓ All steps complete!")
    end)
    
    -- Fire steps in sequence with delays
    task.wait(0.5)
    print("[Controller] Completing step 1...")
    onStep1:Fire("Downloaded assets")
    
    task.wait(0.5)
    print("[Controller] Completing step 2...")
    onStep2:Fire("Initialized systems")
    
    task.wait(0.5)
    print("[Controller] Completing step 3...")
    onStep3:Fire("Ready to play")
    
    task.wait(0.1)
    onStep1:Destroy()
    onStep2:Destroy()
    onStep3:Destroy()
end

SequentialWaitExample()

-- Example 4: Race condition with Wait()
local function RaceConditionExample()
    print("\n=== Race Condition Example ===")
    
    local onEventA = Signal.new()
    local onEventB = Signal.new()
    
    -- Wait for whichever event fires first
    task.spawn(function()
        print("[Racer] Waiting for Event A...")
        local result = onEventA:Wait()
        print("[Racer] Event A won the race:", result)
    end)
    
    task.spawn(function()
        print("[Racer] Waiting for Event B...")
        local result = onEventB:Wait()
        print("[Racer] Event B won the race:", result)
    end)
    
    -- Fire B first
    task.wait(0.5)
    onEventB:Fire("I'm faster!")
    
    task.wait(0.5)
    onEventA:Fire("I'm slower...")
    
    task.wait(0.1)
    onEventA:Destroy()
    onEventB:Destroy()
end

RaceConditionExample()

-- Example 5: Producer-Consumer pattern
local function ProducerConsumerExample()
    print("\n=== Producer-Consumer Example ===")
    
    local onWorkAvailable = Signal.new()
    local workQueue = {}
    
    -- Consumer: Processes work items as they arrive
    task.spawn(function()
        print("[Consumer] Ready to process work")
        
        while true do
            -- Wait for work to be available
            print("[Consumer] Waiting for work...")
            onWorkAvailable:Wait()
            
            -- Process all available work
            while #workQueue > 0 do
                local work = table.remove(workQueue, 1)
                print("[Consumer] Processing:", work)
                task.wait(0.2) -- Simulate work
            end
        end
    end)
    
    -- Producer: Adds work items
    task.spawn(function()
        for i = 1, 5 do
            task.wait(0.3)
            print("[Producer] Adding work item", i)
            table.insert(workQueue, "Task " .. i)
            onWorkAvailable:Fire() -- Notify consumer
        end
    end)
    
    task.wait(3) -- Let it run for a bit
    print("[System] Producer-Consumer example complete")
    onWorkAvailable:Destroy()
end

ProducerConsumerExample()

print("\n✓ Wait() examples complete")
```

---

### Example 3: Lifecycle Management with :Manage()

This example shows how to properly manage signal connections to prevent memory leaks.

```lua
--[[
    File: ReplicatedStorage/Examples/SignalLifecycle.luau
    Demonstrates proper signal lifecycle management
]]

-- Example 1: Manual connection management (BAD - prone to leaks)
local function ManualManagementExample()
    print("\n=== Manual Management (Bad Practice) ===")
    
    local MyEntity = {}
    MyEntity.__index = MyEntity
    
    function MyEntity.new()
        local self = setmetatable({}, MyEntity)
        self.Signal = shared.FSM.Signal.new()
        self.Connections = {} -- Manually track connections
        return self
    end
    
    function MyEntity:DoSomething()
        -- Connect to a global signal
        local conn = workspace.SomeGlobalSignal:Connect(function()
            print("Entity responding to global signal")
        end)
        
        -- MUST manually track this!
        table.insert(self.Connections, conn)
    end
    
    function MyEntity:Destroy()
        print("[Bad Practice] Manually disconnecting", #self.Connections, "connections")
        
        -- MUST remember to disconnect everything!
        for _, conn in self.Connections do
            conn:Disconnect()
        end
        
        self.Signal:Destroy()
    end
    
    local entity = MyEntity.new()
    entity:DoSomething()
    entity:Destroy() -- Must remember to call this!
    
    print("[Bad Practice] Easy to forget cleanup, causing memory leaks")
end

ManualManagementExample()

-- Example 2: Automatic management with FSM/Entity (GOOD)
local function AutomaticManagementExample()
    print("\n=== Automatic Management (Best Practice) ===")
    
    -- Simulate an FSM or Entity with Manage() method
    local MockFSM = {}
    MockFSM.__index = MockFSM
    
    function MockFSM.new()
        local self = setmetatable({}, MockFSM)
        self.ManagedObjects = {}
        return self
    end
    
    function MockFSM:Manage(object)
        table.insert(self.ManagedObjects, object)
        return object
    end
    
    function MockFSM:Destroy()
        print("[Best Practice] Auto-cleaning", #self.ManagedObjects, "managed objects")
        
        for _, object in self.ManagedObjects do
            if typeof(object) == "RBXScriptConnection" then
                object:Disconnect()
            elseif object.Destroy then
                object:Destroy()
            end
        end
    end
    
    -- Usage in a state
    local fsm = MockFSM.new()
    local globalSignal = shared.FSM.Signal.new()
    
    -- Connect and manage in one line
    fsm:Manage(globalSignal:Connect(function()
        print("FSM responding to signal")
    end))
    
    -- When FSM is destroyed, connections are auto-cleaned
    fsm:Destroy()
    globalSignal:Destroy()
    
    print("[Best Practice] No manual tracking needed!")
end

AutomaticManagementExample()

-- Example 3: Entity with managed signals
local function EntityManagedSignalsExample()
    print("\n=== Entity Managed Signals Example ===")
    
    -- Simulate a BaseEntity
    local MockEntity = {}
    MockEntity.__index = MockEntity
    
    function MockEntity.new()
        local self = setmetatable({}, MockEntity)
        self.StateUpdated = shared.FSM.Signal.new()
        self.Destroyed = shared.FSM.Signal.new()
        self.ManagedObjects = {}
        return self
    end
    
    function MockEntity:Manage(object)
        table.insert(self.ManagedObjects, object)
        return object
    end
    
    function MockEntity:UpdateEntity()
        print("[Entity] Properties updated")
        self.StateUpdated:Fire({ Health = 100 })
    end
    
    function MockEntity:Destroy()
        print("[Entity] Destroying entity...")
        
        -- Fire destroyed signal
        self.Destroyed:Fire()
        
        -- Clean up managed objects
        for _, object in self.ManagedObjects do
            if typeof(object) == "RBXScriptConnection" then
                object:Disconnect()
            elseif object.Destroy then
                object:Destroy()
            end
        end
        
        -- Destroy own signals
        self.StateUpdated:Destroy()
        self.Destroyed:Destroy()
    end
    
    -- Create entity and FSM
    local entity = MockEntity.new()
    local fsm = { ManagedObjects = {} }
    
    function fsm:Manage(object)
        table.insert(self.ManagedObjects, object)
    end
    
    -- FSM listens to entity (GOOD: Uses Manage)
    local conn = entity.StateUpdated:Connect(function(changes)
        print("[FSM] Entity updated:", changes.Health)
    end)
    fsm:Manage(conn) -- CRITICAL: Manage the connection
    
    -- Trigger an update
    entity:UpdateEntity()
    
    -- When entity is destroyed, FSM's connection should be cleaned
    entity:Destroy()
    
    print("[Entity] Connections properly managed")
end

EntityManagedSignalsExample()

-- Example 4: Detecting memory leaks
local function DetectLeaksExample()
    print("\n=== Memory Leak Detection Example ===")
    
    local signal = shared.FSM.Signal.new()
    local connectionsCreated = 0
    
    -- Create many connections WITHOUT disconnecting (LEAK!)
    for i = 1, 100 do
        signal:Connect(function()
            -- This function is stuck in memory forever!
        end)
        connectionsCreated = connectionsCreated + 1
    end
    
    print("[Leak Detection] Created", connectionsCreated, "connections")
    print("[Leak Detection] These will stay in memory until signal is destroyed")
    
    -- Fire the signal (all 100 handlers execute!)
    signal:Fire()
    
    -- Destroy signal (finally frees memory)
    signal:Destroy()
    
    print("[Leak Detection] Signal destroyed, memory freed")
    print("[Leak Detection] Always disconnect or manage connections!")
end

DetectLeaksExample()

-- Example 5: Complete lifecycle example
local function CompleteLifecycleExample()
    print("\n=== Complete Lifecycle Example ===")
    
    local DoorController = {}
    DoorController.__index = DoorController
    
    function DoorController.new(doorEntity)
        local self = setmetatable({}, DoorController)
        self.Entity = doorEntity
        self.ManagedObjects = {}
        return self
    end
    
    function DoorController:Manage(object)
        table.insert(self.ManagedObjects, object)
        return object
    end
    
    function DoorController:Start()
        print("[Door Controller] Starting...")
        
        -- Listen to entity state changes
        self:Manage(self.Entity.StateUpdated:Connect(function(changes)
            if changes.IsOpen ~= nil then
                self:OnDoorStateChanged(changes.IsOpen)
            end
        end))
        
        -- Listen for entity destruction
        self:Manage(self.Entity.Destroyed:Connect(function()
            print("[Door Controller] Entity destroyed, cleaning up...")
            self:Destroy()
        end))
        
        print("[Door Controller] Listening to entity signals")
    end
    
    function DoorController:OnDoorStateChanged(isOpen)
        print("[Door Controller] Door is now:", isOpen and "OPEN" or "CLOSED")
    end
    
    function DoorController:Destroy()
        print("[Door Controller] Destroying controller...")
        
        -- Disconnect all managed connections
        for _, object in self.ManagedObjects do
            if typeof(object) == "RBXScriptConnection" then
                object:Disconnect()
            end
        end
        
        print("[Door Controller] ✓ Cleanup complete")
    end
    
    -- Create entity (from previous example)
    local MockEntity = {}
    MockEntity.__index = MockEntity
    function MockEntity.new()
        local self = setmetatable({}, MockEntity)
        self.StateUpdated = shared.FSM.Signal.new()
        self.Destroyed = shared.FSM.Signal.new()
        self.IsOpen = false
        return self
    end
    function MockEntity:UpdateEntity()
        self.StateUpdated:Fire({ IsOpen = self.IsOpen })
    end
    function MockEntity:Destroy()
        self.Destroyed:Fire()
        self.StateUpdated:Destroy()
        self.Destroyed:Destroy()
    end
    
    -- Full lifecycle
    local doorEntity = MockEntity.new()
    local doorController = DoorController.new(doorEntity)
    doorController:Start()
    
    -- Trigger some updates
    task.wait(0.1)
    doorEntity.IsOpen = true
    doorEntity:UpdateEntity()
    
    task.wait(0.1)
    doorEntity.IsOpen = false
    doorEntity:UpdateEntity()
    
    -- Destroy entity (controller auto-cleans)
    task.wait(0.1)
    doorEntity:Destroy()
    
    print("[Complete Lifecycle] ✓ No memory leaks!")
end

CompleteLifecycleExample()

print("\n✓ Lifecycle management examples complete")
```

---

## 🎯 Best Practices

1. **Always Manage Connections**: Use `fsm:Manage(conn)` or `entity:Manage(conn)` for all signal connections to prevent memory leaks.

2. **Destroy Signals**: Call `:Destroy()` on signals when they're no longer needed to free up memory.

3. **Use Once() for Single Events**: If a listener should only fire once, use `:Once()` instead of manually disconnecting.

4. **Handle Errors Gracefully**: Remember that errors in one listener won't stop other listeners from executing.

5. **Avoid Yielding in Handlers**: Signal handlers run in `task.spawn()`. Avoid long-running or yielding code in handlers.

6. **Use Wait() Carefully**: `:Wait()` yields the thread. Use timeouts to prevent infinite waits.

7. **Clean Up in OnLeave/Destroy**: Always disconnect signals when states change or objects are destroyed.

8. **Fire with Relevant Data**: Pass meaningful arguments when firing signals to provide context to listeners.
