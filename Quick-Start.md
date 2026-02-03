# 5-Minute Quick Start: The Spinning Part

In this tutorial, we will create a part that spins. We will use an **Entity** to handle the rotation logic and a **StateMachine** to handle the toggle (Spin vs. Idle).

---

## 🏗️ Step 1: Create the Entity Registry
Create `ReplicatedStorage/Entity/EntityRegistry.luau`. This defines the "Brain's Body".

```lua
return {
    SpinningPartEntity = {
        Name = "SpinningPartEntity",
        Schema = {
            IsSpinning = { Type = "boolean", Replicate = true },
            Speed = { Type = "number", Replicate = true },
        },
    },
}
```
> [!NOTE]
> `Replicate = true` means that when the server changes `Speed`, all players will immediately see the rotation speed change on their screens.

---

## 🛠️ Step 2: Implement the Entity Logic
Create `ReplicatedStorage/Entity/SpinningPartEntity.luau`.

```lua
local RunService = game:GetService("RunService")
local SpinningPartEntity = shared.Entity.SpinningPartEntity

-- ApplyChanges runs whenever entity:UpdateEntity() is called.
-- On the client, it handles the visual rotation.
function SpinningPartEntity:ApplyChanges(changes)
    if not RunService:IsClient() then return end
    
    -- Cleanup existing rotation if it's stopping
    if changes.IsSpinning == false then
        if self._conn then self._conn:Disconnect() end
        return
    end

    -- Start rotation loop
    if self.IsSpinning == true then
        self._conn = RunService.RenderStepped:Connect(function(dt)
            local part = self.Instance -- self.Instance is automatically mapped
            part.CFrame = part.CFrame * CFrame.Angles(0, dt * self.Speed, 0)
        end)
        self:Manage(self._conn) -- Managed items are auto-cleaned on Destroy
    end
end

return SpinningPartEntity
```

---

## 🧠 Step 3: Create the StateMachine Registry
Create `ReplicatedStorage/StateMachine/StateMachineRegistry.luau`. This defines the "Brain".

```lua
return {
    SpinAI = {
        className = "SpinAI",
        validStates = { "Idle", "Spinning" },
        Priority = 5, -- Runs every 5 frames (Medium priority)
    },
}
```

---

## 🕹️ Step 4: Implement the AI Logic
Create `ReplicatedStorage/StateMachine/SpinAI.luau`.

```lua
local SpinAI = shared.StateMachine.SpinAI

function SpinAI:RegisterStates()
    self:AddState("Idle", function(fsm)
        fsm.Entity.IsSpinning = false
        fsm.Entity:UpdateEntity()
        
        fsm.WaitSpan = 2 -- Wait 2 seconds
        fsm.State = "Spinning" -- Transition
    end)

    self:AddState("Spinning", function(fsm)
        fsm.Entity.IsSpinning = true
        fsm.Entity.Speed = 5
        fsm.Entity:UpdateEntity()
        
        fsm.WaitSpan = 5 -- Spin for 5 seconds
        fsm.State = "Idle"
    end)
end

return SpinAI
```

---

## 🚀 Step 5: Spawn the Agent
In a Server Script, after initialization:

```lua
local Orchestrator = shared.FSM.Orchestrator

-- 1. Create the physical part
local part = Instance.new("Part")
part.Parent = workspace

-- 2. Create the Body (Entity)
local entity = Orchestrator.CreateEntity({
    EntityClass = "SpinningPartEntity",
    Context = { Instance = part }
})

-- 3. Create the Brain (StateMachine)
local brain = Orchestrator.CreateStateMachine({
    StateMachineClass = "SpinAI",
    Context = { Entity = entity } -- Link them via Context
})

-- 4. Start the logic
brain:Start({ State = "Idle" })
```

---

## 🎯 Result
You now have a part that spins for 5 seconds, stops for 2 seconds, and repeats.
- The **Server** handles the state transitions.
- The **Network** handles the property sync.
- The **Client** handles the smooth 60FPS rotation.

> [!TIP]
> Try changing `fsm.Entity.Speed = 10` in the AI code. You don't need to write any networking code; the framework handles it!
