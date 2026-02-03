# 5-Minute Quick Start: The Spinning Part

This hands-on tutorial creates a part that alternates between spinning and idle states. You'll learn the core Entity-StateMachine pattern that powers the entire framework.

**What You'll Build**: A part that spins for 5 seconds, pauses for 2 seconds, then repeats.

**What You'll Learn**:
- How Entities manage data and visuals
- How StateMachines control logic and state transitions
- How server-client replication works automatically

**Prerequisites**: Complete the [Getting Started](Getting-Started) setup first.

---

## 🎯 The Big Picture

Before diving into code, understand the architecture:

```mermaid
graph LR
    A[Server: State Machine] -->|Changes Entity Data| B[Entity]
    B -->|UpdateEntity| C[Network Replication]
    C -->|Sends Changes| D[Client: Entity Proxy]
    D -->|ApplyChanges| E[Visual Rotation]
```

1. **Server**: StateMachine changes entity properties (`IsSpinning = true`)
2. **Entity**: Commits changes via `UpdateEntity()`
3. **Network**: Framework automatically sends to all clients
4. **Client**: Receives update and runs visual code (rotation animation)

---

## 🏗️ Step 1: Define Entity Schema

**File**: `ReplicatedStorage/FSM_Components/Entity/EntityRegistry.luau`

Create this file if it doesn't exist:

```lua
return {
    -- Define a spinning part entity
    SpinningPartEntity = {
        Name = "SpinningPartEntity",  -- Identifies this entity type
        Schema = {
            -- Controls whether the part is currently spinning
            IsSpinning = { 
                Type = "boolean",     -- Must be a boolean value
                Replicate = true,     -- Sync to all clients automatically
                Persist = false       -- Don't save to DataStore
            },
            
            -- Rotation speed in radians per second
            Speed = { 
                Type = "number", 
                Replicate = true,     -- Clients need this to rotate correctly
                Persist = false 
            },
        },
    },
}
```

**What This Does**:
- **Defines two properties** that can be set on our entity
- **Replicate = true**: When server changes these, all clients see the change instantly
- **Type enforcement**: Setting `IsSpinning = "yes"` would throw an error (must be boolean)

**Beginner Tip**: Think of the Schema like a class definition in other languages. It defines what "variables" your entity can have.

---

## 🛠️ Step 2: Implement Entity Behavior

**File**: `ReplicatedStorage/FSM_Components/Entity/SpinningPartEntity.luau`

```lua
-- IMPORTANT: Wait for registry to compile
assert(shared.Entity and shared.Entity.SpinningPartEntity, 
    "Framework not initialized! Did you call RegisterComponents()?")

local RunService = game:GetService("RunService")
local SpinningPartEntity = shared.Entity.SpinningPartEntity

-- ApplyChanges is called AUTOMATICALLY when properties change
-- This runs on BOTH server and client, so we use RunService checks
function SpinningPartEntity:ApplyChanges(changes)
    -- Only run visual code on client
    if not RunService:IsClient() then 
        return 
    end
    
    -- Check if IsSpinning changed (changes only contains modified properties)
    if changes.IsSpinning ~= nil then
        if self.IsSpinning == false then
            -- STOP SPINNING: Disconnect rotation loop
            if self._rotationConnection then
                self._rotationConnection:Disconnect()
                self._rotationConnection = nil
            end
        else
            -- START SPINNING: Create rotation loop
            if self._rotationConnection then
                self._rotationConnection:Disconnect()  -- Clean up old loop first
            end
            
            self._rotationConnection = RunService.RenderStepped:Connect(function(deltaTime)
                local part = self.Instance  -- self.Instance references the physical part
                if part and part.Parent then
                    -- Rotate around Y-axis
                    part.CFrame = part.CFrame * CFrame.Angles(0, deltaTime * self.Speed, 0)
                end
            end)
            
            -- CRITICAL: Auto-cleanup when entity is destroyed
            self:Manage(self._rotationConnection)
        end
    end
end

return SpinningPartEntity
```

**What This Does**:
- **ApplyChanges**: Framework calls this whenever `UpdateEntity()` commits changes
- **RunService:IsClient()**: Only run rotation on clients (visuals don't need to run on server)
- **Manage()**: Automatically disconnects the connection when entity is destroyed (prevents memory leaks)

**Intermediate Tip**: The `changes` parameter only contains properties that actually changed. This is efficient - you don't re-process all properties every time.

---

## 🧠 Step 3: Define StateMachine Registry

**File**: `ReplicatedStorage/FSM_Components/StateMachine/StateMachineRegistry.luau`

```lua
return {
    -- Define AI that controls spinning behavior
    SpinAI = {
        className = "SpinAI",
        
        -- List all states this machine can be in
        validStates = { "Idle", "Spinning" },
        
        -- Priority 5 = Update every 5 frames (~12 times per second at 60fps)
        -- Lower numbers = more frequent updates (more CPU usage)
        Priority = 5,
    },
}
```

**What This Does**:
- **validStates**: Defines all possible states (trying to transition to "Running" would error)
- **Priority**: Controls update frequency (higher = less frequent = better performance)

**Expert Tip**: Priority is frame-based. Priority 1 runs every frame, Priority 60 runs once per second at 60fps. Use higher priorities for background logic.

---

## 🕹️ Step 4: Implement State Machine Logic

**File**: `ReplicatedStorage/FSM_Components/StateMachine/SpinAI.luau`

```lua
-- Wait for registry compilation
assert(shared.StateMachine and shared.StateMachine.SpinAI,
    "Framework not initialized! Call RegisterComponents() first")

local SpinAI = shared.StateMachine.SpinAI

-- RegisterStates is called automatically during machine creation
function SpinAI:RegisterStates()
    
    -- STATE 1: Idle (not spinning)
    self:AddState("Idle", function(fsm)
        print("[SpinAI] Entering Idle state")
        
        -- Access linked entity through Context
        fsm.Entity.IsSpinning = false
        fsm.Entity:UpdateEntity()  -- Commits change and replicates to clients
        
        -- Wait 2 seconds, then transition to Spinning
        fsm.WaitSpan = 2           -- Set timer
        fsm.State = "Spinning"     -- Queue next state (executes after WaitSpan)
    end)

    -- STATE 2: Spinning
    self:AddState("Spinning", function(fsm)
        print("[SpinAI] Entering Spinning state")
        
        -- Update entity properties
        fsm.Entity.IsSpinning = true
        fsm.Entity.Speed = 5       -- Radians per second
        fsm.Entity:UpdateEntity()  -- Commit and replicate
        
        -- Spin for 5 seconds, then go back to Idle
        fsm.WaitSpan = 5
        fsm.State = "Idle"
    end)
end

return SpinAI
```

**What This Does**:
- **RegisterStates**: Defines behavior for each state
- **fsm.Entity**: Context link to the entity (set during creation)
- **UpdateEntity()**: Commits staged changes and triggers replication
- **WaitSpan**: Built-in timer that delays state transitions

**Key Concept**: Setting `fsm.State = "Idle"` doesn't execute immediately. It waits for `WaitSpan` to complete first.

---

## 🚀 Step 5: Create and Start the System

Add this to your **server bootstrap script** (after `RegisterComponents()`):

**File**: `ServerScriptService/InitFSM.server.luau`

```lua
-- ... (existing RegisterComponents code) ...

-- CREATE THE SPINNING PART SYSTEM
local Orchestrator = shared.FSM.Orchestrator

-- 1. Create physical part in workspace
local part = Instance.new("Part")
part.Size = Vector3.new(4, 4, 4)
part.Position = Vector3.new(0, 10, 0)
part.Anchored = true
part.BrickColor = BrickColor.new("Bright blue")
part.Material = Enum.Material.Neon
part.Parent = workspace

print("[Demo] Created physical part")

-- 2. Create Entity (The Body)
local spinEntity = Orchestrator.CreateEntity({
    EntityClass = "SpinningPartEntity",  -- Must match registry name
    EntityId = "DemoSpinner",            -- Unique ID for lookup
    Context = {
        Instance = part  -- Link to physical part
    }
})

print("[Demo] Created entity:", spinEntity.Id)

-- 3. Create StateMachine (The Brain)
local spinBrain = Orchestrator.CreateStateMachine({
    StateMachineClass = "SpinAI",  -- Must match registry name
    Context = {
        Entity = spinEntity  -- Link brain to body
    }
})

print("[Demo] Created state machine")

-- 4. Start the state machine
spinBrain:Start({ 
    State = "Idle",  -- Initial state
    Args = {}        -- Optional arguments for OnEnter
})

print("[Demo] ✅ Spinning part system initialized!")
```

**What This Does**:
1. **Creates Part**: Standard Roblox instance creation
2. **Creates Entity**: Wraps the part with framework's data management
3. **Creates StateMachine**: Creates the AI controller
4. **Starts Machine**: Begins the Idle → Spinning → Idle loop

---

## 🎯 Testing Your Work

### On Server
You should see in the output:
```
[Demo] Created physical part
[Demo] Created entity: DemoSpinner
[Demo] Created state machine
[SpinAI] Entering Idle state
[Demo] ✅ Spinning part system initialized!
```

After 2 seconds:
```
[SpinAI] Entering Spinning state
```

### On Client
- The blue neon part should appear in workspace
- After 2 seconds, it starts spinning
- After 5 seconds, it stops
- The cycle repeats

---

## 🔧 Experiments to Try

### Change Spin Speed
```lua
-- In SpinAI "Spinning" state
fsm.Entity.Speed = 10  -- Spin twice as fast
```

### Add a Third State
```lua
-- In SpinAI:RegisterStates()
self:AddState("FastSpin", function(fsm)
    fsm.Entity.IsSpinning = true
    fsm.Entity.Speed = 15
    fsm.Entity:UpdateEntity()
    
    fsm.WaitSpan = 3
    fsm.State = "Idle"
end)

-- Update Spinning state to transition to FastSpin
self:AddState("Spinning", function(fsm)
    -- ... existing code ...
    fsm.State = "FastSpin"  -- Instead of "Idle"
end)
```

### Make it Interactive
```lua
-- Add ClickDetector to the part
local clickDetector = Instance.new("ClickDetector")
clickDetector.Parent = part

-- Register command handler
Orchestrator.RegisterCommandHandler("ToggleSpin", function(player, entityId)
    local entity = Orchestrator.GetEntity(entityId)
    if entity then
        entity.IsSpinning = not entity.IsSpinning
        entity:UpdateEntity()
    end
end)

-- On client, send command on click
clickDetector.MouseClick:Connect(function()
    Orchestrator.SendCommand("ToggleSpin", "DemoSpinner")
end)
```

---

## 🐛 Troubleshooting

### Part doesn't spin
**Check**: Is the client bootstrap script running `InitClientListeners()`?
**Check**: Do you see "Entering Spinning state" in output?
**Check**: Is `Speed` a number (not nil)?

### "Registry not compiled" error
**Fix**: Ensure server bootstrap calls `RegisterComponents()` before creating entities.

### Part spins on server but not clients
**Fix**: Check that `Replicate = true` is set for both `IsSpinning` and `Speed`.

---

## 🎓 What You Learned

✅ **Entities**: Store data and handle client visuals via `ApplyChanges`
✅ **StateMachines**: Control logic and state transitions on the server
✅ **Replication**: Framework automatically syncs replicated fields to clients  
✅ **Context**: Links entities and state machines together  
✅ **WaitSpan**: Built-in timer for delayed state transitions

---

## 🚀 Next Steps

- **[Understand Architecture](Architecture)**: Learn how all 4 pillars work together
- **[Master Entities](API-BaseEntity)**: Deep dive into schemas, locking, and persistence
- **[Master State Machines](API-BaseStateMachine)**: Learn StateObjects, sub-machines, and priorities
- **[Build Complex AI](API-BehaviorTree)**: Use Behavior Trees for advanced decision-making
