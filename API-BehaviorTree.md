# API: BehaviorTree

The **BehaviorTree (BT)** module provides a functional, lightweight implementation of AI decision logic. Unlike object-oriented BT libraries, this one is **Functional**: nodes are functions that you compose together.

---

## 🌳 How Behavior Trees Work

A Behavior Tree is a tree of nodes that returns one of three statuses:
1.  **Success**: The task was completed.
2.  **Failure**: The task could not be completed.
3.  **Running**: The task is still in progress (e.g., walking to a target).

### The Heartbeat of BT
You typically run your tree inside an FSM state's `OnHeartbeat` or a Scheduler task.

---

## 🔧 Node Types & Usage Examples

### 1. Composite Nodes (The Decision Makers)

#### `Selector(children)`
Runs children in order until one returns **Success** or **Running**. Acts like an **OR** gate.

```lua
local BT = shared.FSM.BehaviorTree

-- Generic fallback logic
local behavior = BT.Selector({
    CheckHighPriorityAction(), -- If this returns Success/Running, Selector stops here
    CheckNormalPriorityAction(), -- Only runs if the above Fails
    DefaultIdleAction() -- Final fallback
})
```

##### ✅ Best Use Cases
*   **Priority Behaviors**: Implementing "try this, else try that" logic for AI decisions.
*   **Fallback Systems**: Ensuring there's always a valid action (last child should always succeed).
*   **Decision Trees**: Evaluating multiple conditions until one is satisfied.
*   **Error Recovery**: Trying multiple strategies until one works.

##### 💡 Suggested Use Cases
*   **Target Selection**: Checking for multiple target types in priority order.
*   **Resource Gathering**: Looking for different resource types based on availability.
*   **Attack Patterns**: Trying different attack types based on range/conditions.

##### ❌ Poor Use Cases
*   **Sequential Logic**: When all children must execute (use Sequence instead).
*   **No Fallback**: Having all children potentially fail with no guaranteed success path.
*   **Order-Independent**: When child order doesn't matter (indicates poor tree design).

#### `Sequence(children)`
Runs children in order until one returns **Failure** or **Running**. Acts like an **AND** gate.

```lua
local BT = shared.FSM.BehaviorTree

-- Generic step-by-step logic
local behavior = BT.Sequence({
    CheckPreconditions(), -- Must succeed to continue
    PerformAction(),      -- Runs only if Preconditions succeeded
    Cleanup()             -- Runs only if Action succeeded
})
```

##### ✅ Best Use Cases
*   **Multi-Step Actions**: Ensuring all prerequisites are met before proceeding.
*   **Validation Chains**: Checking multiple conditions that all must be true.
*   **Goal-Oriented Behavior**: Breaking complex goals into sequential sub-goals.
*   **Transaction-Like Logic**: Ensuring all steps complete or none do.

##### 💡 Suggested Use Cases
*   **Pathfinding**: Check can reach, start moving, wait for arrival.
*   **Item Usage**: Check has item, check can use, consume item, apply effect.
*   **Combat Combos**: Sequential attack steps that must complete in order.

##### ❌ Poor Use Cases
*   **Alternative Paths**: When failure should try a different approach (use Selector instead).
*   **Independent Steps**: When steps don't depend on each other (should be separate trees).
*   **Partial Completion**: When some steps should execute even if others fail.

---

### 2. Decorator Nodes (The Logic Modifiers)

#### `Inverter(child)`
Flips Success to Failure and vice versa. **Running** remains unchanged.

```lua
-- Negates a condition: "If NOT in combat"
local isNotInCombat = BT.Inverter(
    BT.Condition(function(context) return context.InCombat end)
)
```

##### ✅ Best Use Cases
*   **Negative Conditions**: Expressing "not X" logic cleanly.
*   **Failure Recovery**: Converting expected failures into successes for specific branches.
*   **Guard Clauses**: Ensuring conditions are NOT met before proceeding.

##### ❌ Poor Use Cases
*   **Double Negation**: Inverting an already inverted condition (confusing, rewrite the condition).
*   **Running States**: Expecting it to affect Running status (it doesn't).

---

#### `Succeeder(child)`
Always returns **Success** (unless the child is Running). Useful for optional tasks.

```lua
-- Perform an optional check that shouldn't break the sequence
local behavior = BT.Sequence({
    MainTask(),
    BT.Succeeder(OptionalSideTask()), -- Even if this fails, the sequence continues
    NextMainTask()
})
```

##### ✅ Best Use Cases
*   **Optional Actions**: Tasks that are nice to have but shouldn't stop progression.
*   **Best Effort**: Attempting an action but continuing regardless of outcome.
*   **Cleanup Operations**: Ensuring cleanup doesn't fail the parent sequence.

##### ❌ Poor Use Cases
*   **Critical Logic**: Wrapping important checks that should actually fail (hides errors).
*   **Debugging**: Using to suppress failures instead of fixing root issues.

---

### 3. Leaf Nodes (The Action Takers)

#### `Condition(predicate)`
Returns Success if the predicate returns true; otherwise Failure.

```lua
local isLowHealth = BT.Condition(function(context) 
    return context.Health < context.MaxHealth * 0.25 
end)
```

#### `SetState(stateName)`
Specialized node for FSM integration. Changes the FSM state and returns **Success**.

```lua
local goToHeal = BT.SetState("Healing")
```

---

## 🚀 Advanced Example: Generic AI Logic

This example encapsulates a full decision-making flow using all node types.

```lua
local BT = shared.FSM.BehaviorTree

local genericAI = BT.Selector({
    -- 1. Escape Logic (High Priority)
    BT.Sequence({
        BT.Condition(function(fsm) return fsm.Health < 20 end),
        BT.SetState("Escape")
    }),

    -- 2. Objective Logic (Medium Priority)
    BT.Sequence({
        -- Check if we have a target AND we aren't already busy
        BT.Condition(function(fsm) return fsm.Target ~= nil end),
        BT.Inverter(BT.Condition(function(fsm) return fsm.IsBusy end)),
        
        BT.Selector({
            -- Try to attack, else try to move to target
            PerformAttackNode, 
            BT.SetState("MovingToTarget")
        })
    }),

    -- 3. Idle Logic (Low Priority)
    BT.SetState("Idle")
})

-- INTEGRATION: Running the tree
-- In your Implementation Module:
function MyFSM:OnHeartbeat(fsm, dt)
    -- The 'fsm' is passed as the context to every node in the tree
    local status = genericAI(fsm)
    
    if status == BT.BehaviorTreeStatus.Running then
        -- Handle long-running logic if necessary
    end
end
```

---

## 🛠️ Creating Custom Leaf Nodes

You can create your own leaf nodes by returning a function that returns a `BehaviorTreeStatus`.

```lua
local BT = shared.FSM.BehaviorTree

local function MyCustomAction(someParam)
    return function(context)
        -- 'context' is typically your FSM or Entity
        if context.CanDoThing(someParam) then
            print("Doing the thing!")
            return BT.BehaviorTreeStatus.Success
        else
            return BT.BehaviorTreeStatus.Failure
        end
    end
end
```

---

## ⚠️ Internal Mechanics: The Context Passing

Every node in the tree is a function: `(context: any) -> BehaviorTreeStatus`. 

1.  **Tiny Footprint**: 1,000 NPCs can share the **exact same tree function**. Only the `context` (usually the FSM instance) is unique.
2.  **No Allocation**: Running the tree doesn't create new tables, keeping it GC-friendly.
3.  **Stateless**: The tree itself doesn't store data; use the `context` to store stateful information.

---

## 📋 Status Constants

*   `BT.BehaviorTreeStatus.Success`
*   `BT.BehaviorTreeStatus.Failure`
*   `BT.BehaviorTreeStatus.Running`

---

## 📚 Comprehensive Usage Examples

### Example 1: Basic Selector/Sequence Logic

This example demonstrates a simple decision tree for a generic guard AI.

```lua
-- Import the BehaviorTree module
local BT = shared.FSM.BehaviorTree

-- Define reusable condition nodes
local function IsPlayerNearby()
    return BT.Condition(function(fsm)
        -- Check if there's a player within detection range
        return fsm.Context.NearbyPlayer ~= nil
    end)
end

local function HasLowHealth()
    return BT.Condition(function(fsm)
        -- Check if health is below 30%
        return fsm.Context.Entity.Health < fsm.Context.Entity.MaxHealth * 0.3
    end)
end

-- Define action nodes
local function FleeAction()
    return function(fsm)
        -- Initiate flee behavior
        fsm.State = "Fleeing"
        return BT.BehaviorTreeStatus.Success
    end
end

local function ChaseAction()
    return function(fsm)
        -- Start chasing the player
        fsm.State = "Chasing"
        return BT.BehaviorTreeStatus.Success
    end
end

local function PatrolAction()
    return function(fsm)
        -- Resume patrol
        fsm.State = "Patrolling"
        return BT.BehaviorTreeStatus.Success
    end
end

-- Build the behavior tree
-- Priority order: Flee if hurt → Chase if player nearby → Patrol
local GuardAI = BT.Selector({
    -- First priority: Survival
    BT.Sequence({
        HasLowHealth(),
        FleeAction()
    }),
    
    -- Second priority: Engage
    BT.Sequence({
        IsPlayerNearby(),
        ChaseAction()
    }),
    
    -- Default: Patrol
    PatrolAction()
})

-- USAGE: In your StateMachine implementation
function MyGuardFSM:RegisterStates()
    self:AddState("DecisionLoop", {
        OnHeartbeat = function(self, fsm, dt)
            -- Execute the behavior tree every heartbeat
            -- 'fsm' is passed as the context to all nodes
            local result = GuardAI(fsm)
            
            -- Optionally handle the result
            if result == BT.BehaviorTreeStatus.Running then
                -- Tree is waiting for something to complete
            end
        end
    })
end
```

---

### Example 2: Complex Nested Trees

This example shows how to build deep decision hierarchies for sophisticated AI.

```lua
local BT = shared.FSM.BehaviorTree

-- Helper: Creates a condition node from a predicate
local function When(predicate)
    return BT.Condition(predicate)
end

-- Combat decision subtree
local function BuildCombatTree()
    return BT.Selector({
        -- Try special attack if available
        BT.Sequence({
            When(function(fsm) return fsm.SpecialAttackCooldown <= 0 end),
            When(function(fsm) return fsm.TargetDistance < 10 end),
            function(fsm)
                fsm:PerformSpecialAttack()
                return BT.BehaviorTreeStatus.Success
            end
        }),
        
        -- Try ranged attack if out of melee range
        BT.Sequence({
            When(function(fsm) return fsm.TargetDistance > 5 end),
            When(function(fsm) return fsm.HasAmmo end),
            function(fsm)
                fsm:FireRangedWeapon()
                return BT.BehaviorTreeStatus.Success
            end
        }),
        
        -- Default: Melee attack
        BT.Sequence({
            When(function(fsm) return fsm.TargetDistance < 5 end),
            function(fsm)
                fsm:PerformMeleeAttack()
                return BT.BehaviorTreeStatus.Success
            end
        }),
        
        -- If nothing works, move closer
        function(fsm)
            fsm.State = "Approaching"
            return BT.BehaviorTreeStatus.Running
        end
    })
end

-- Survival decision subtree
local function BuildSurvivalTree()
    return BT.Selector({
        -- Critical health: Find health pack
        BT.Sequence({
            When(function(fsm) return fsm.Health < 20 end),
            function(fsm)
                fsm.State = "SeekingHealth"
                return BT.BehaviorTreeStatus.Success
            end
        }),
        
        -- Low health: Take cover
        BT.Sequence({
            When(function(fsm) return fsm.Health < 50 end),
            function(fsm)
                fsm.State = "SeekingCover"
                return BT.BehaviorTreeStatus.Success
            end
        }),
        
        -- Otherwise, survival is not a concern
        function(fsm)
            return BT.BehaviorTreeStatus.Failure
        end
    })
end

-- Master AI tree
local MasterAI = BT.Selector({
    -- Priority 1: Survival (returns Success if survival action taken)
    BuildSurvivalTree(),
    
    -- Priority 2: Combat (only runs if survival returned Failure)
    BT.Sequence({
        When(function(fsm) return fsm.HasTarget end),
        BuildCombatTree()
    }),
    
    -- Priority 3: Default idle/patrol behavior
    function(fsm)
        fsm.State = "Idle"
        return BT.BehaviorTreeStatus.Success
    end
})

-- USAGE: In a complex StateMachine
function MyComplexFSM:RegisterStates()
    self:AddState("AILoop", {
        OnEnter = function(self, fsm)
            -- Initialize combat variables
            fsm.SpecialAttackCooldown = 0
            fsm.HasTarget = false
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Update cooldowns
            if fsm.SpecialAttackCooldown > 0 then
                fsm.SpecialAttackCooldown = fsm.SpecialAttackCooldown - dt
            end
            
            -- Run the master behavior tree
            MasterAI(fsm)
        end
    })
end
```

---

### Example 3: Custom Leaf Nodes with Specific Statuses

This example demonstrates how to create reusable action nodes that return different statuses based on execution state.

```lua
local BT = shared.FSM.BehaviorTree

-- A custom leaf node that performs pathfinding
-- Returns Running while moving, Success when arrived, Failure if blocked
local function MoveToPosition(targetPosition)
    return function(fsm)
        -- If we haven't started moving yet, initiate pathfinding
        if not fsm._pathingActive then
            fsm._pathingActive = true
            fsm._pathingTarget = targetPosition
            
            -- Start the pathfinding system
            local success = fsm:StartPathfinding(targetPosition)
            if not success then
                -- Can't path to this position
                fsm._pathingActive = false
                return BT.BehaviorTreeStatus.Failure
            end
            
            return BT.BehaviorTreeStatus.Running
        end
        
        -- Check if we've reached the destination
        local distance = (fsm.Position - fsm._pathingTarget).Magnitude
        if distance < 3 then
            -- Arrived!
            fsm._pathingActive = false
            return BT.BehaviorTreeStatus.Success
        end
        
        -- Still moving
        return BT.BehaviorTreeStatus.Running
    end
end

-- A custom leaf node that performs an animation
-- Returns Running while animating, Success when complete
local function PlayAnimation(animationName, waitForCompletion)
    return function(fsm)
        -- Track animation state in fsm context
        local animKey = "_anim_" .. animationName
        
        if not fsm[animKey] then
            -- Start the animation
            fsm[animKey] = {
                Track = fsm:PlayAnimation(animationName),
                StartTime = tick()
            }
            
            if not waitForCompletion then
                -- Fire-and-forget animation
                return BT.BehaviorTreeStatus.Success
            end
            
            return BT.BehaviorTreeStatus.Running
        end
        
        -- Check if animation is complete
        local animData = fsm[animKey]
        if not animData.Track.IsPlaying then
            -- Animation finished
            fsm[animKey] = nil
            return BT.BehaviorTreeStatus.Success
        end
        
        -- Still playing
        return BT.BehaviorTreeStatus.Running
    end
end

-- A custom leaf node that waits for a duration
local function Wait(duration)
    return function(fsm)
        -- Initialize timer on first run
        if not fsm._waitStartTime then
            fsm._waitStartTime = tick()
            return BT.BehaviorTreeStatus.Running
        end
        
        -- Check if enough time has passed
        local elapsed = tick() - fsm._waitStartTime
        if elapsed >= duration then
            -- Wait complete
            fsm._waitStartTime = nil
            return BT.BehaviorTreeStatus.Success
        end
        
        -- Still waiting
        return BT.BehaviorTreeStatus.Running
    end
end

-- Example: Using custom nodes in a complex sequence
local PatrolSequence = BT.Sequence({
    -- Move to waypoint 1
    MoveToPosition(Vector3.new(10, 0, 10)),
    
    -- Play an inspection animation
    PlayAnimation("Inspect", true),
    
    -- Wait for 3 seconds
    Wait(3),
    
    -- Move to waypoint 2
    MoveToPosition(Vector3.new(30, 0, 30)),
    
    -- Quick idle animation (don't wait)
    PlayAnimation("IdleFidget", false),
    
    -- Complete the patrol
    function(fsm)
        print("Patrol complete!")
        return BT.BehaviorTreeStatus.Success
    end
})

-- USAGE: In a patrol state
function MyPatrolFSM:RegisterStates()
    self:AddState("Patrolling", {
        OnEnter = function(self, fsm)
            -- Reset any state from previous patrol
            fsm._pathingActive = false
            fsm._waitStartTime = nil
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            local status = PatrolSequence(fsm)
            
            if status == BT.BehaviorTreeStatus.Success then
                -- Patrol finished, restart or transition
                fsm.State = "Idle"
            elseif status == BT.BehaviorTreeStatus.Failure then
                -- Something went wrong (couldn't path, etc.)
                fsm.State = "ErrorRecovery"
            end
            -- If Running, just continue on next heartbeat
        end,
        
        OnLeave = function(self, fsm)
            -- Clean up any running operations
            fsm._pathingActive = false
            fsm._waitStartTime = nil
        end
    })
end
```

---

### Example 4: Integration with shared.FSM

This example shows a complete, production-ready integration of BehaviorTree with the framework's StateMachine system.

```lua
--[[
    File: MyAI.luau
    This is a complete implementation module for an AI agent using BehaviorTrees
]]

-- Ensure the Orchestrator has registered components
assert(shared.StateMachine and shared.StateMachine.MyAI, 
    "Orchestrator:RegisterComponents must run before requiring this module")

local MyAI = shared.StateMachine.MyAI
local BT = shared.FSM.BehaviorTree

-- Build the AI's behavior tree outside of RegisterStates
-- This way, all instances share the same tree function (memory efficient)
local function BuildMyAITree()
    -- Define reusable conditions
    local function IsAlerted()
        return BT.Condition(function(fsm) 
            return fsm.Context.Entity.AlertLevel > 0.5 
        end)
    end
    
    local function CanSeeTarget()
        return BT.Condition(function(fsm)
            return fsm.Context.VisibleTarget ~= nil
        end)
    end
    
    -- Define reusable actions
    local function InvestigateNoise()
        return function(fsm)
            -- Transition to investigate state
            fsm.State = "Investigating"
            return BT.BehaviorTreeStatus.Success
        end
    end
    
    local function EngageTarget()
        return function(fsm)
            -- Transition to combat state
            fsm.State = "Combat"
            return BT.BehaviorTreeStatus.Success
        end
    end
    
    -- Build the tree
    return BT.Selector({
        -- High Priority: Combat if we see a target
        BT.Sequence({
            CanSeeTarget(),
            EngageTarget()
        }),
        
        -- Medium Priority: Investigate if alerted
        BT.Sequence({
            IsAlerted(),
            InvestigateNoise()
        }),
        
        -- Low Priority: Default patrol
        function(fsm)
            if fsm.State ~= "Patrolling" then
                fsm.State = "Patrolling"
            end
            return BT.BehaviorTreeStatus.Success
        end
    })
end

-- Store the tree as a module-level constant
local AI_TREE = BuildMyAITree()

-- Implement the StateMachine logic
function MyAI:RegisterStates()
    -- The decision-making state that runs the behavior tree
    self:AddState("Thinking", {
        OnHeartbeat = function(self, fsm, dt)
            -- Run the shared behavior tree
            -- The tree will change fsm.State as needed
            AI_TREE(fsm)
        end
    })
    
    -- Individual action states
    self:AddState("Patrolling", {
        OnEnter = function(self, fsm)
            -- Start patrol logic
            fsm.Context.PatrolWaypointIndex = 1
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Patrol implementation
            -- Return to thinking state periodically to re-evaluate
            fsm.Context.ThinkTimer = (fsm.Context.ThinkTimer or 0) + dt
            if fsm.Context.ThinkTimer > 2 then
                fsm.Context.ThinkTimer = 0
                fsm.State = "Thinking"
            end
        end
    })
    
    self:AddState("Investigating", {
        OnEnter = function(self, fsm, lastKnownPosition)
            fsm.Context.InvestigationTarget = lastKnownPosition
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Investigation logic
            -- Return to thinking when done
            if fsm:ReachedInvestigationPoint() then
                fsm.State = "Thinking"
            end
        end
    })
    
    self:AddState("Combat", {
        OnEnter = function(self, fsm)
            -- Prepare for combat
            fsm.Context.Entity:AcquireLock(fsm.Id)
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Combat logic
            -- Return to thinking if target lost
            if not fsm.Context.VisibleTarget then
                fsm.State = "Thinking"
            end
        end,
        
        OnLeave = function(self, fsm)
            -- Release entity lock
            fsm.Context.Entity:ReleaseLock(fsm.Id)
        end
    })
end

-- Helper methods can be added to the FSM class
function MyAI:ReachedInvestigationPoint()
    local target = self.Context.InvestigationTarget
    if not target then return true end
    
    local distance = (self.Context.Entity.Position - target).Magnitude
    return distance < 5
end

return MyAI
```

---

## 🎯 Best Practices

1.  **Build Trees Outside Functions**: Create your behavior trees once at module load time. This allows all AI instances to share the same tree logic, reducing memory usage.

2.  **Use Context for State**: Store temporary data in the `fsm` (context) object rather than in the tree nodes themselves. Nodes should be stateless functions.

3.  **Combine with FSM States**: Use BehaviorTrees for high-level decision making (which state to enter), and use FSM States for the actual execution logic.

4.  **Handle Running Status**: Always check if a node returns `Running` and handle it appropriately. Running nodes may need multiple frames to complete.

5.  **Clean Up State**: If your custom nodes store temporary data on the fsm, make sure to clean it up in `OnLeave` to prevent memory leaks.

6.  **Avoid Deep Nesting**: If your tree gets too complex, break it into subtrees using helper functions like `BuildCombatTree()` in Example 2.

7.  **Test Isolated**: Test individual nodes in isolation before composing them into complex trees.
