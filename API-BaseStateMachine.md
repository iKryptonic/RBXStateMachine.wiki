# API: BaseStateMachine

The **BaseStateMachine** is the abstract foundation for all logic controllers. It manages time, priority-based updates, and transition safety.

---

## 🏗️ The Property Hierarchy (Shadowing)
BaseStateMachine uses a custom `__index` to allow for ergonomic coding. When you access `fsm.SomeKey`, the framework checks in this order:

1.  **Reserved Fields**: Check if the key is a built-in property like `State` or `Id`.
2.  **Class Methods**: Check if the key is a function you defined in your implementation module (e.g., `fsm:MyHelper()`).
3.  **Context Shortcut**: Check if the key exists in `fsm.Context`. This allows you to write `fsm.Player` instead of `fsm.Context.Player`.
4.  **Raw Table**: Check the instance table itself.

---

## 🔧 Core Methods

### `Start(params)`
Initiates the state machine and registers it with the [Global Heartbeat Loop](Architecture#stage-3-runtime-loop).
*   **params.State**: The string name of the initial state.
*   **params.Args**: (Optional) An array of arguments to pass to the initial state's `OnEnter` function.
> [!IMPORTANT]
> Calling `Start` on an already active machine is a no-op.

#### ✅ Best Use Cases
*   **AI Initialization**: Starting NPC behavior controllers when they spawn.
*   **Player Controllers**: Activating player-specific state machines on character spawn.
*   **Level Mechanics**: Initializing door controllers, elevator systems, or interactive objects.
*   **Minigame Logic**: Starting game-specific state machines when players join.

#### 💡 Suggested Use Cases
*   **Delayed Activation**: Starting machines after a setup delay or prerequisite condition.
*   **Dynamic Spawning**: Activating machines for projectiles, vehicles, or temporary objects.
*   **State Restoration**: Restarting machines with saved state data from persistence.

#### ❌ Poor Use Cases
*   **Every Frame**: Calling `Start()` repeatedly in loops (it's idempotent but wasteful).
*   **Without States Registered**: Starting before `RegisterStates()` has been called (will error).
*   **On Destroyed Objects**: Attempting to start a machine whose context entity has been destroyed.
*   **Client Authority**: Starting logic-critical machines on clients (should be server-authoritative).

### `AddState(name, state, validOutcomes)`
Registers a state.
*   **name**: Unique identifier.
*   **state**: Either a `function` or a `StateObject` (see below).
*   **validOutcomes**: (Optional) A list of state names this state is allowed to transition to. If provided, any transition to an unlisted state will trigger an `ERROR` log and fail.

#### ✅ Best Use Cases
*   **Complex State Logic**: Using StateObjects with full lifecycle hooks for AI behaviors.
*   **Transition Validation**: Using `validOutcomes` to enforce state machine diagrams and prevent logic errors.
*   **Modular Behaviors**: Creating reusable state definitions across multiple FSMs.
*   **Automatic Transitions**: Defining condition-based transitions within StateObjects.

#### 💡 Suggested Use Cases
*   **Simple States**: Using function states for one-shot logic like "Initialize" or "Cleanup".
*   **Debugging**: Adding temporary diagnostic states during development.
*   **Dynamic State Registration**: Adding states conditionally based on entity configuration.

#### ❌ Poor Use Cases
*   **Runtime State Modification**: Trying to change state logic after the machine has started.
*   **Circular Dependencies**: Creating states that depend on each other without proper exit conditions.
*   **Duplicate Names**: Registering multiple states with the same name (overwrites silently).
*   **Empty States**: Adding states with no logic or transitions (dead ends in the FSM).

### `ChangeState(params)`
Triggers a transition.
*   **params.Name**: Target state.
*   **params.Args**: (Optional) Arguments for `OnEnter`.
> [!NOTE]
> You can also use the shorthand `fsm.State = "NewState"`.

#### ✅ Best Use Cases
*   **Conditional Transitions**: Changing states based on game logic (e.g., health reaching zero).
*   **Event-Driven Changes**: Responding to player input, collisions, or triggers.
*   **Timed Transitions**: Using with `WaitSpan` for delayed state changes.
*   **External Control**: Other systems triggering state changes (e.g., quest system changing NPC behavior).

#### 💡 Suggested Use Cases
*   **Animation Sync**: Transitioning states to match animation events.
*   **Interrupt Handling**: Forcing state changes on important events (e.g., player death).
*   **Behavior Trees**: Integrating with BehaviorTree SetState nodes.

#### ❌ Poor Use Cases
*   **Every Frame**: Constantly changing states without settling (causes thrashing).
*   **Within OnEnter**: Immediately changing state inside a state's OnEnter (skips state logic).
*   **Invalid States**: Transitioning to non-existent states (will error if validOutcomes is set).
*   **Ignoring WaitSpan**: Calling ChangeState while a WaitSpan is active (cancels the wait without warning).

---

## 🧠 State Definitions

### 1. Simple Function States
Best for one-off logic.
```lua
fsm:AddState("Idle", function(fsm, player)
    print("Player entered:", player.Name)
    fsm.State = "Running"
end)
```

### 2. StateObjects (Full Lifecycle)
Best for persistent behaviors.
```lua
fsm:AddState("Patrol", {
    OnEnter = function(self, fsm, waitTime) 
        fsm.WaitSpan = waitTime 
    end,
    OnHeartbeat = function(self, fsm, dt) 
        -- Runs every (Priority) frames
    end,
    OnLeave = function(self, fsm) 
        -- Runs right before transitioning out
    end,
    Transitions = {
        { 
            TargetState = "Alert", 
            Condition = function(fsm, dt) return fsm.CanSeeEnemy end 
        }
    }
})
```

---

## 🔗 Hierarchical FSMs (Sub-Machines)

`AddSubMachine` allows you to treat an entire StateMachine class as a single state in a parent machine.

```lua
fsm:AddSubMachine("Combat", CombatAIClass, {
    InitialState = "Approach",
    Transitions = {
        OnCompleted = "Victory",
        OnFailed = "Retreat",
    },
    StoreReference = "ActiveCombat" -- self.ActiveCombat will point to the child
})
```

*   **Context Passing**: The child FSM **inherits the parent's Context table**. Any data you put in `fsm.Context` on the parent is instantly available to the child.
*   **Lifecycle Sync**: If the parent transitions out of the "SubMachine" state, the child is automatically `Cancelled`.

### ✅ Best Use Cases
*   **Complex AI**: Breaking down intricate NPC behavior into manageable sub-systems (e.g., Combat, Patrol, Flee as separate machines).
*   **Modular Logic**: Reusing behavior controllers across different parent FSMs.
*   **Deep State Hierarchies**: Creating multi-level decision trees (e.g., Game → Combat → Melee → ComboAttack).
*   **Context Isolation**: Keeping child machine state separate while sharing data through context.

### 💡 Suggested Use Cases
*   **Vehicle Systems**: Separate machines for driving, shooting, and special abilities.
*   **Boss Phases**: Each phase as a sub-machine with distinct behavior patterns.
*   **Quest Steps**: Multi-step quests where each step is a sub-machine.

### ❌ Poor Use Cases
*   **Simple Linear Logic**: Using sub-machines for straightforward state sequences (adds unnecessary complexity).
*   **Circular Sub-Machines**: Creating parent-child loops (A contains B, B contains A).
*   **Over-Nesting**: Going more than 3-4 levels deep (becomes hard to debug and maintain).
*   **No Shared Context**: Using sub-machines when parent and child need completely separate data (should be independent FSMs).

---

## ⏳ Critical Logic: The `WaitSpan`

The `WaitSpan` is a built-in "wait" mechanic that prevents state-transition race conditions.

### How it works internally:
1.  When you set `fsm.WaitSpan = 5`, the machine sets a timer.
2.  It increments an internal `_transitionId`.
3.  Even if you call `fsm.State = "Foo"` multiple times, only the **latest** call is executed when the timer expires.

### ⚠️ Edge Case: The Race Condition
If you set `fsm.WaitSpan = 5` and then immediately (within the same Lua thread) call `fsm.ChangeState`, the second call will **invalidiate** the WaitSpan. 
> [!CAUTION]
> Setting `fsm.State` always resets `fsm.WaitSpan` to `0` immediately to ensure clean transitions.

### ✅ Best Use Cases
*   **Timed Delays**: Waiting in a state before transitioning (e.g., "Idle" for 3 seconds then "Patrol").
*   **Animation Timing**: Synchronizing state transitions with animation lengths.
*   **Cooldown Management**: Enforcing minimum time between state changes.
*   **Deliberate Pacing**: Creating natural-feeling AI behavior with pauses.

### 💡 Suggested Use Cases
*   **Tutorial Systems**: Waiting for player comprehension before advancing.
*   **Cutscenes**: Timing state machine events with scripted sequences.
*   **Resource Regeneration**: Waiting periods for health/mana recovery states.

### ❌ Poor Use Cases
*   **Long Waits**: Using WaitSpan for waits >30 seconds (should use Scheduler instead).
*   **Precision Timing**: Expecting frame-perfect timing (WaitSpan uses heartbeat, not perfect precision).
*   **Cancellable Waits**: Needing to cancel waits mid-flight (use Scheduler with Deschedule instead).
*   **Complex Delays**: Multiple conditional waits in same state (leads to race conditions).

---

## ⚖️ Update Priorities

The `Priority` setting determines how often `OnHeartbeat` and `Transitions` are checked.

| Priority | Interval (60fps) | Best Use Case |
| :--- | :--- | :--- |
| **1 (Render)** | ~16ms | Camera control, smooth VFX |
| **5 (Medium)** | ~83ms | Standard AI, Pathfinding checks |
| **30 (Background)**| ~500ms | Telemetry, hunger/thirst loops |

> [!TIP]
> Each FSM is assigned a random **Frame Offset**. This ensures that if you have 100 FSMs with Priority 10, only 10 will run on any single frame, perfectly distributing the CPU load.

---

## 🧹 Managed Cleanup

Always use `self:Manage(object)` for any scratch instances, connections, or child objects.
*   When the FSM is `Destroyed`, it will automatically call `:Disconnect()` on connections and `:Destroy()` on Instances.
*   This prevents memory leaks in long-running servers.

---

## 📚 Comprehensive Usage Examples

### Example 1: State Definitions (OnEnter, OnExit, OnHeartbeat)

This example demonstrates all three lifecycle methods for a patrol AI state.

```lua
--[[
    File: ReplicatedStorage/StateMachine/GuardAI.luau
]]

assert(shared.StateMachine and shared.StateMachine.GuardAI,
    "Orchestrator:RegisterComponents must run before this module")

local GuardAI = shared.StateMachine.GuardAI

function GuardAI:RegisterStates()
    
    -- Example 1: Simple function state (one-shot logic)
    self:AddState("Idle", function(fsm, duration)
        print("[GuardAI] Entered Idle state")
        
        -- Set a timer and transition
        fsm.WaitSpan = duration or 3
        fsm.State = "Patrolling"
    end)
    
    -- Example 2: Full StateObject with lifecycle hooks
    self:AddState("Patrolling", {
        -- OnEnter: Initialization logic
        OnEnter = function(self, fsm, waypointIndex)
            print("[GuardAI] Entering Patrol state")
            
            -- Initialize patrol data
            fsm.Context.CurrentWaypoint = waypointIndex or 1
            fsm.Context.PatrolWaypoints = {
                Vector3.new(10, 0, 10),
                Vector3.new(30, 0, 10),
                Vector3.new(30, 0, 30),
                Vector3.new(10, 0, 30)
            }
            
            -- Start moving to first waypoint
            fsm.Context.MovingToWaypoint = true
            fsm:StartPathfinding(fsm.Context.PatrolWaypoints[fsm.Context.CurrentWaypoint])
            
            -- Create a visual indicator (example)
            local indicator = Instance.new("Part")
            indicator.Name = "PatrolIndicator"
            indicator.Size = Vector3.new(1, 1, 1)
            indicator.Anchored = true
            indicator.Parent = workspace
            
            -- CRITICAL: Manage for automatic cleanup
            self:Manage(indicator)
            fsm.Context.PatrolIndicator = indicator
        end,
        
        -- OnHeartbeat: Runs every (Priority) frames
        OnHeartbeat = function(self, fsm, dt)
            -- Update patrol indicator position
            if fsm.Context.PatrolIndicator and fsm.Context.Entity then
                fsm.Context.PatrolIndicator.Position = 
                    fsm.Context.Entity.Position + Vector3.new(0, 3, 0)
            end
            
            -- Check if reached waypoint
            if fsm.Context.MovingToWaypoint then
                local currentWaypoint = fsm.Context.PatrolWaypoints[fsm.Context.CurrentWaypoint]
                local distance = (fsm.Context.Entity.Position - currentWaypoint).Magnitude
                
                if distance < 3 then
                    -- Reached waypoint
                    print("[GuardAI] Reached waypoint", fsm.Context.CurrentWaypoint)
                    
                    -- Move to next waypoint
                    fsm.Context.CurrentWaypoint = fsm.Context.CurrentWaypoint + 1
                    if fsm.Context.CurrentWaypoint > #fsm.Context.PatrolWaypoints then
                        fsm.Context.CurrentWaypoint = 1 -- Loop
                    end
                    
                    -- Start moving to next
                    fsm:StartPathfinding(fsm.Context.PatrolWaypoints[fsm.Context.CurrentWaypoint])
                end
            end
            
            -- Check for enemies (every heartbeat)
            local enemy = fsm:ScanForEnemies()
            if enemy then
                -- Transition to alert state
                fsm.State = "Alert"
            end
        end,
        
        -- OnLeave: Cleanup logic
        OnLeave = function(self, fsm)
            print("[GuardAI] Leaving Patrol state")
            
            -- Stop pathfinding
            fsm:StopPathfinding()
            
            -- Clear patrol data
            fsm.Context.MovingToWaypoint = false
            
            -- Managed objects are automatically destroyed, but we can do manual cleanup too
            if fsm.Context.PatrolIndicator then
                fsm.Context.PatrolIndicator.BrickColor = BrickColor.new("Really red")
            end
        end,
        
        -- Transitions: Automatic state changes based on conditions
        Transitions = {
            {
                TargetState = "Alert",
                -- Condition checked every heartbeat
                Condition = function(fsm, dt)
                    -- Auto-transition if health is low
                    return fsm.Context.Entity.Health < 30
                end
            }
        }
    })
    
    -- Example 3: State with managed connections
    self:AddState("Alert", {
        OnEnter = function(self, fsm, enemy)
            print("[GuardAI] Alert! Enemy detected:", enemy)
            
            fsm.Context.AlertTarget = enemy
            
            -- Listen for enemy death
            if enemy then
                local conn = enemy.Destroyed:Connect(function()
                    print("[GuardAI] Enemy destroyed, returning to patrol")
                    fsm.State = "Patrolling"
                end)
                
                -- CRITICAL: Manage connection to prevent memory leak
                self:Manage(conn)
            end
            
            -- Play alert animation
            fsm:PlayAnimation("Alert")
            
            -- Wait before engaging
            fsm.WaitSpan = 1
            fsm.State = "Combat"
        end
    })
    
end

-- Helper methods
function GuardAI:StartPathfinding(target)
    print("[GuardAI] Starting pathfinding to:", target)
    -- Pathfinding implementation
end

function GuardAI:StopPathfinding()
    print("[GuardAI] Stopping pathfinding")
    -- Stop pathfinding implementation
end

function GuardAI:ScanForEnemies()
    -- Scan for enemies in range
    -- Returns enemy entity or nil
    return nil
end

function GuardAI:PlayAnimation(animName)
    print("[GuardAI] Playing animation:", animName)
    -- Animation implementation
end

return GuardAI
```

---

### Example 2: Complex Transitions (Input vs Logic)

This example shows different types of state transitions: manual, automatic, and input-driven.

```lua
--[[
    File: ReplicatedStorage/StateMachine/PlayerController.luau
    Demonstrates various transition patterns
]]

assert(shared.StateMachine and shared.StateMachine.PlayerController,
    "RegisterComponents required")

local UserInputService = game:GetService("UserInputService")
local PlayerController = shared.StateMachine.PlayerController

function PlayerController:RegisterStates()
    
    -- PATTERN 1: Manual transitions (direct state changes)
    self:AddState("Idle", {
        OnEnter = function(self, fsm)
            print("[PlayerController] Now idle")
            
            -- Manual transition after delay
            fsm.WaitSpan = 2
            fsm.State = "Walking" -- Manual transition
        end
    })
    
    -- PATTERN 2: Logic-driven transitions (automatic via conditions)
    self:AddState("Walking", {
        OnEnter = function(self, fsm)
            print("[PlayerController] Started walking")
            fsm.Context.WalkSpeed = 16
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Move the character
            if fsm.Context.Entity and fsm.Context.MoveDirection then
                local newPos = fsm.Context.Entity.Position + 
                    (fsm.Context.MoveDirection * fsm.Context.WalkSpeed * dt)
                fsm.Context.Entity.Position = newPos
                fsm.Context.Entity:UpdateEntity()
            end
        end,
        
        -- Automatic transitions based on game state
        Transitions = {
            {
                TargetState = "Jumping",
                Condition = function(fsm, dt)
                    -- Auto-jump if space is pressed
                    return fsm.Context.JumpKeyPressed
                end
            },
            {
                TargetState = "Falling",
                Condition = function(fsm, dt)
                    -- Auto-fall if no ground beneath
                    return not fsm:IsGrounded()
                end
            },
            {
                TargetState = "Idle",
                Condition = function(fsm, dt)
                    -- Auto-idle if not moving
                    return fsm.Context.MoveDirection.Magnitude < 0.1
                end
            }
        }
    })
    
    -- PATTERN 3: Input-driven transitions
    self:AddState("Running", {
        OnEnter = function(self, fsm)
            print("[PlayerController] Started running")
            fsm.Context.WalkSpeed = 28
            
            -- Listen for shift key release (input-driven)
            local conn = UserInputService.InputEnded:Connect(function(input, gameProcessed)
                if gameProcessed then return end
                
                if input.KeyCode == Enum.KeyCode.LeftShift then
                    -- Transition back to walking when shift is released
                    fsm.State = "Walking"
                end
            end)
            
            self:Manage(conn)
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Same movement as walking, just faster
            if fsm.Context.Entity and fsm.Context.MoveDirection then
                local newPos = fsm.Context.Entity.Position + 
                    (fsm.Context.MoveDirection * fsm.Context.WalkSpeed * dt)
                fsm.Context.Entity.Position = newPos
                fsm.Context.Entity:UpdateEntity()
            end
        end
    })
    
    -- PATTERN 4: Transition with validation (validOutcomes)
    self:AddState("Combat", {
        OnEnter = function(self, fsm, target)
            print("[PlayerController] Entering combat with:", target)
            fsm.Context.CombatTarget = target
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Combat logic
            if not fsm.Context.CombatTarget or fsm.Context.CombatTarget.Health <= 0 then
                fsm.State = "Idle" -- Return to idle when combat ends
            end
        end
    }, 
    -- Valid outcomes: Combat can ONLY transition to these states
    {"Idle", "Death"})
    
    -- Attempting to do: fsm.State = "Running" from Combat will ERROR
    
    -- PATTERN 5: Time-delayed transition with WaitSpan
    self:AddState("Jumping", {
        OnEnter = function(self, fsm)
            print("[PlayerController] Jumping")
            
            -- Apply upward velocity
            fsm.Context.VerticalVelocity = 50
            
            -- Automatically transition to Falling after 0.5 seconds
            fsm.WaitSpan = 0.5
            fsm.State = "Falling"
        end
    })
    
    self:AddState("Falling", {
        OnEnter = function(self, fsm)
            print("[PlayerController] Falling")
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Apply gravity
            fsm.Context.VerticalVelocity = fsm.Context.VerticalVelocity - (196 * dt)
            
            -- Update position
            if fsm.Context.Entity then
                local newPos = fsm.Context.Entity.Position + 
                    Vector3.new(0, fsm.Context.VerticalVelocity * dt, 0)
                fsm.Context.Entity.Position = newPos
                fsm.Context.Entity:UpdateEntity()
            end
        end,
        
        Transitions = {
            {
                TargetState = "Idle",
                Condition = function(fsm, dt)
                    -- Land when grounded
                    return fsm:IsGrounded()
                end
            }
        }
    })
    
end

-- Helper method
function PlayerController:IsGrounded()
    -- Raycast downward to check for ground
    return self.Context.Entity and self.Context.Entity.Position.Y <= 0.5
end

return PlayerController
```

---

### Example 3: Sub-FSM Management (Hierarchical States)

This example demonstrates hierarchical state machines for complex AI behaviors.

```lua
--[[
    File: ReplicatedStorage/StateMachine/NPCBrain.luau
    Master AI that delegates to sub-machines
]]

assert(shared.StateMachine and shared.StateMachine.NPCBrain, "RegisterComponents required")

local NPCBrain = shared.StateMachine.NPCBrain

function NPCBrain:RegisterStates()
    
    -- High-level decision state
    self:AddState("Deciding", {
        OnEnter = function(self, fsm)
            -- Evaluate what the NPC should do
            if fsm.Context.HasQuest then
                fsm.State = "QuestMode"
            elseif fsm.Context.IsInCombat then
                fsm.State = "CombatMode"
            else
                fsm.State = "IdleMode"
            end
        end
    })
    
    -- Add a sub-machine for combat behavior
    -- CombatAI is another StateMachine class with its own states
    self:AddSubMachine("CombatMode", shared.StateMachine.CombatAI, {
        -- Initial state of the sub-machine
        InitialState = "Engaging",
        
        -- What to do when sub-machine completes
        Transitions = {
            OnCompleted = "Deciding",  -- Return to decision state on victory
            OnFailed = "Fleeing",      -- Go to flee state on defeat
            OnCancelled = "Deciding"   -- Return to decision if interrupted
        },
        
        -- Pass arguments to the sub-machine's initial state
        InitialArgs = function(fsm)
            return { fsm.Context.CombatTarget }
        end,
        
        -- Store reference to the child FSM for later access
        StoreReference = "CombatController",
        
        -- Inherit parent's context
        InheritContext = true
    })
    
    -- Add a sub-machine for quest behavior
    self:AddSubMachine("QuestMode", shared.StateMachine.QuestAI, {
        InitialState = "NavigatingToObjective",
        Transitions = {
            OnCompleted = "Deciding",
            OnFailed = "Deciding"
        },
        StoreReference = "QuestController",
        InheritContext = true
    })
    
    -- Add a sub-machine for idle behavior
    self:AddSubMachine("IdleMode", shared.StateMachine.IdleAI, {
        InitialState = "Wandering",
        Transitions = {
            OnCompleted = "Deciding"
        },
        StoreReference = "IdleController",
        InheritContext = true
    })
    
    -- Regular state for fleeing
    self:AddState("Fleeing", {
        OnEnter = function(self, fsm)
            print("[NPCBrain] Fleeing from combat")
            fsm.WaitSpan = 5
            fsm.State = "Deciding" -- Re-evaluate after fleeing
        end
    })
    
end

return NPCBrain
```

```lua
--[[
    File: ReplicatedStorage/StateMachine/CombatAI.luau
    Sub-machine for combat behavior
]]

assert(shared.StateMachine and shared.StateMachine.CombatAI, "RegisterComponents required")

local CombatAI = shared.StateMachine.CombatAI

function CombatAI:RegisterStates()
    
    self:AddState("Engaging", {
        OnEnter = function(self, fsm, target)
            print("[CombatAI] Engaging target:", target)
            
            -- Store target in context (accessible to parent FSM too!)
            fsm.Context.CombatTarget = target
            
            -- Start approach
            fsm.State = "Approaching"
        end
    })
    
    self:AddState("Approaching", {
        OnHeartbeat = function(self, fsm, dt)
            local target = fsm.Context.CombatTarget
            if not target then
                -- Lost target, signal failure to parent
                fsm:SignalComplete("Failed")
                return
            end
            
            -- Move toward target
            local distance = (fsm.Context.Entity.Position - target.Position).Magnitude
            
            if distance < 5 then
                -- In range, switch to attacking
                fsm.State = "Attacking"
            end
        end
    })
    
    self:AddState("Attacking", {
        OnEnter = function(self, fsm)
            print("[CombatAI] Attacking target")
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            local target = fsm.Context.CombatTarget
            
            if not target or target.Health <= 0 then
                -- Target defeated, signal completion to parent
                print("[CombatAI] Target defeated!")
                fsm:SignalComplete("Completed")
                return
            end
            
            -- Check own health
            if fsm.Context.Entity.Health < 20 then
                -- Low health, signal failure to trigger parent's Fleeing state
                print("[CombatAI] Low health, signaling failure")
                fsm:SignalComplete("Failed")
                return
            end
            
            -- Perform attack
            fsm.AttackCooldown = (fsm.AttackCooldown or 0) - dt
            if fsm.AttackCooldown <= 0 then
                fsm:PerformAttack(target)
                fsm.AttackCooldown = 1.5
            end
        end
    })
    
end

function CombatAI:PerformAttack(target)
    print("[CombatAI] Performing attack on:", target)
    -- Attack implementation
    if target.TakeDamage then
        target:TakeDamage(10, self.Context.Entity)
    end
end

return CombatAI
```

---

### Example 4: Complete Production FSM

This example shows a complete, production-ready state machine with all best practices.

```lua
--[[
    File: ReplicatedStorage/StateMachine/VendorNPC.luau
    A vendor NPC that idles, greets customers, and handles transactions
]]

assert(shared.StateMachine and shared.StateMachine.VendorNPC, "RegisterComponents required")

local VendorNPC = shared.StateMachine.VendorNPC
local RunService = game:GetService("RunService")

function VendorNPC:RegisterStates()
    
    -- Idle state: Waiting for customers
    self:AddState("Idle", {
        OnEnter = function(self, fsm)
            print("[VendorNPC] Waiting for customers...")
            
            -- Set idle animation
            fsm:PlayAnimation("Idle")
            
            -- Scan for nearby players periodically
            self._scanTimer = 0
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            -- Only server should detect players
            if not RunService:IsServer() then return end
            
            self._scanTimer = self._scanTimer + dt
            
            if self._scanTimer >= 1 then
                self._scanTimer = 0
                
                -- Check for nearby players
                local nearbyPlayer = fsm:FindNearbyPlayer(10)
                if nearbyPlayer then
                    -- Transition to greeting
                    fsm.State = "Greeting"
                end
            end
        end,
        
        OnLeave = function(self, fsm)
            self._scanTimer = nil
        end
    })
    
    -- Greeting state: Welcoming a customer
    self:AddState("Greeting", {
        OnEnter = function(self, fsm, player)
            print("[VendorNPC] Greeting customer:", player and player.Name or "Unknown")
            
            -- Store current customer
            fsm.Context.CurrentCustomer = player or fsm:FindNearbyPlayer(10)
            
            if not fsm.Context.CurrentCustomer then
                -- No customer found, return to idle
                fsm.State = "Idle"
                return
            end
            
            -- Play greeting animation
            fsm:PlayAnimation("Wave")
            
            -- Show greeting dialog (client-side via replication)
            fsm.Context.DialogText = "Welcome! How can I help you?"
            
            -- Transition to ready after greeting
            fsm.WaitSpan = 2
            fsm.State = "Ready"
        end
    })
    
    -- Ready state: Waiting for customer interaction
    self:AddState("Ready", {
        OnEnter = function(self, fsm)
            print("[VendorNPC] Ready to serve")
            
            -- Listen for customer leaving range
            self._checkCustomerTimer = 0
        end,
        
        OnHeartbeat = function(self, fsm, dt)
            if not RunService:IsServer() then return end
            
            self._checkCustomerTimer = self._checkCustomerTimer + dt
            
            if self._checkCustomerTimer >= 0.5 then
                self._checkCustomerTimer = 0
                
                -- Check if customer is still nearby
                local customer = fsm.Context.CurrentCustomer
                if customer then
                    local distance = fsm:GetDistanceToPlayer(customer)
                    if distance > 15 then
                        -- Customer left
                        print("[VendorNPC] Customer left range")
                        fsm.State = "Idle"
                    end
                end
            end
        end,
        
        OnLeave = function(self, fsm)
            self._checkCustomerTimer = nil
            fsm.Context.CurrentCustomer = nil
        end
    })
    
    -- Transaction state: Processing a purchase
    self:AddState("Transaction", {
        OnEnter = function(self, fsm, itemId, customer)
            print("[VendorNPC] Processing transaction:", itemId)
            
            fsm.Context.TransactionItem = itemId
            fsm.Context.TransactionCustomer = customer
            
            -- Play transaction animation
            fsm:PlayAnimation("GiveItem")
            
            -- Process on server
            if RunService:IsServer() then
                fsm:ProcessPurchase(customer, itemId)
            end
            
            -- Return to ready after transaction
            fsm.WaitSpan = 3
            fsm.State = "Ready"
        end
    })
    
end

-- Helper methods
function VendorNPC:FindNearbyPlayer(radius)
    if not RunService:IsServer() then return nil end
    
    local entity = self.Context.Entity
    if not entity then return nil end
    
    local Players = game:GetService("Players")
    
    for _, player in Players:GetPlayers() do
        if player.Character then
            local humanoid = player.Character:FindFirstChild("HumanoidRootPart")
            if humanoid then
                local distance = (entity.Position - humanoid.Position).Magnitude
                if distance <= radius then
                    return player
                end
            end
        end
    end
    
    return nil
end

function VendorNPC:GetDistanceToPlayer(player)
    local entity = self.Context.Entity
    if not entity or not player or not player.Character then
        return math.huge
    end
    
    local humanoid = player.Character:FindFirstChild("HumanoidRootPart")
    if not humanoid then return math.huge end
    
    return (entity.Position - humanoid.Position).Magnitude
end

function VendorNPC:PlayAnimation(animName)
    print("[VendorNPC] Playing animation:", animName)
    -- Animation implementation
end

function VendorNPC:ProcessPurchase(customer, itemId)
    print("[VendorNPC] Processing purchase of", itemId, "for", customer.Name)
    -- Purchase implementation
    -- Deduct gold, give item, etc.
end

return VendorNPC
```

---

## 🎯 Best Practices

1. **Always Use Manage**: Call `self:Manage(connection)` for any connections, instances, or threads created in states to prevent memory leaks.

2. **Separate Server/Client Logic**: Use `RunService:IsServer()` checks in OnHeartbeat to ensure server-only logic doesn't run on clients.

3. **Initialize in OnEnter, Cleanup in OnLeave**: Set up state-specific data in OnEnter and clean it up in OnLeave for clean transitions.

4. **Use WaitSpan for Timed Transitions**: Instead of `task.wait()`, use `fsm.WaitSpan` for time-delayed transitions that can be safely cancelled.

5. **Leverage Context**: Store shared data in `fsm.Context` so it's accessible to both the FSM and any sub-machines.

6. **Use Sub-Machines for Complexity**: Break complex behavior into smaller, focused sub-machines rather than one giant FSM.

7. **Validate Transitions**: Use the `validOutcomes` parameter when you want to enforce strict state transition rules.

8. **Handle Missing Data**: Always check if context data exists before using it, especially in OnHeartbeat which runs frequently.
