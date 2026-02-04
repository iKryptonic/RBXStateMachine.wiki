
# 5-Minute Quick Start: The Spinning Part

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Entities are immutable until `ApplyChanges` is overridden, and changes are not committed/replicated until `:UpdateEntity()` is called.

---

## ✅ Prereq: Bootstrap

Run once on both server and client:

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
```

### 🏗️ Step 1: Entity Registry
```lua
return {
    SpinPart = {
        Name = "SpinPart",
        Schema = { IsSpinning = { Type = "boolean", Replicate = true } }
    }
}
```

> [!NOTE]
> The registry defines schema + replication. Behavior is attached in an implementation ModuleScript.

### 🧩 Step 1b: Entity Implementation (required for mutation)

Create a ModuleScript under `ReplicatedStorage/Entity` (next to `EntityRegistry`) that attaches methods:

```lua
local SpinPart = shared.Entity.SpinPart

function SpinPart:ApplyChanges(changes)
    -- Visual/server-side side effects go here.
    -- The framework has already committed `changes` into the entity's data.
end

return SpinPart
```

### 🧠 Step 2: AI Implementation
```lua
function SpinAI:RegisterStates()
    
    -- STATE 1: Idle (not spinning)
    self:AddState("Idle", function(fsm)
        fsm.Entity.IsSpinning = true
        fsm.Entity:UpdateEntity()
        fsm.WaitSpan = 1
        fsm.State = "Spinning"
    end)
end
```

### 🚀 Step 3: Spawn
```lua
local part = Instance.new("Part", workspace)
local e = Orchestrator.CreateEntity({ EntityClass = "SpinPart", Context = { Instance = part } })
local ai = Orchestrator.CreateStateMachine({ StateMachineClass = "SpinAI", Context = { Entity = e } })
ai:Start({ State = "Idle" })
```
