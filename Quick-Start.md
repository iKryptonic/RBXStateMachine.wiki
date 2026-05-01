# 5-Minute Quick Start: The Spinning Part

Build a tiny entity + FSM and use the new timing API.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This walkthrough uses `ScheduleTransition()` and declarative state `Timeout`/`OnTimeout` from the rewritten framework.

---

## ✅ Step 1: Bootstrap

### Server

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
```

### Client (optional dev dashboard)

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
FSM.Orchestrator:StartServiceManager()
```

---

## 🛡️ Step 2: Define the Entity

```lua
-- ReplicatedStorage/Entity/SpinPart.luau
return {
    Name = "SpinPart",
    Schema = {
        IsSpinning = { Type = "boolean", Replicate = true },
    },
}
```

---

## 🧠 Step 3: Define the StateMachine

```lua
-- ReplicatedStorage/StateMachine/SpinAI.luau
local SpinAI = {
    Name = "SpinAI",
    ValidStates = { "Idle", "Spinning" },
    InitialState = "Idle",
}

function SpinAI:RegisterStates()
    self:AddState("Idle", function(fsm)
        fsm.Entity.IsSpinning = false
        fsm.Entity:UpdateEntity()
        fsm:ScheduleTransition(1, "Spinning")
    end, { "Spinning" })

    self:AddState("Spinning", {
        OnEnter = function(fsm)
            fsm.Entity.IsSpinning = true
            fsm.Entity:UpdateEntity()
        end,
        OnHeartbeat = function(fsm, dt)
            fsm.Entity.Instance.CFrame *= CFrame.Angles(0, math.rad(90) * dt, 0)
        end,
        Timeout = 3,
        OnTimeout = "Idle",
    }, { "Idle" })
end

return SpinAI
```

This demonstrates both new timing styles:
- `ScheduleTransition()` for a fixed delayed exit from `Idle`
- `Timeout` + `OnTimeout` for a state-owned deadline in `Spinning`

---

## 🎮 Step 4: Spawn it

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

local part = Instance.new("Part")
part.Anchored = true
part.Size = Vector3.new(4, 4, 4)
part.Position = Vector3.new(0, 10, 0)
part.Name = "SpinningPart"
part.Parent = workspace

local entity = FSM.Orchestrator.CreateEntity({
    EntityClass = "SpinPart",
    Context = { Instance = part },
})

local ai = FSM.Orchestrator.CreateStateMachine({
    StateMachineClass = "SpinAI",
    Context = { Entity = entity },
})

ai:Start({ State = "Idle" })
```

---

## ✅ What happens

1. `Idle` enters and schedules `Spinning` after 1 second.
2. `Spinning` rotates the part every update.
3. After 3 seconds in `Spinning`, `OnTimeout = "Idle"` returns the machine to `Idle`.
4. The loop continues.

---

## 🔍 What to watch in ServiceManager

If you opened the dashboard:
- `FSM` shows the current state and transition history
- `TASKS` shows the global heartbeat task
- `LOGS` shows transition/debug output

---

## 🔗 Next steps

- [Getting Started](Getting-Started)
- [API: BaseStateMachine](API-BaseStateMachine)
- [Best Practices](Best-Practices)
- [Examples](Examples)
