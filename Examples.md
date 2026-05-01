# Examples & Cookbook

Real-world patterns for the rewritten RBXStateMachine framework.

---

## 🚦 TrafficLightFSM (native timed transitions)

This example mirrors `example/TrafficLightFSMExample.luau` in the repo.

```lua
local TrafficLightFSM = {
    Name = "TrafficLightFSM",
    ValidStates = { "Red", "Green", "Yellow", "Blink", "Maintenance" },
    TerminalStates = {},
    InitialState = "Red",
}

function TrafficLightFSM:RegisterStates()
    self:AddState("Red", function(fsm)
        fsm.Context.Cycles = (fsm.Context.Cycles or 0) + 1
        fsm:ScheduleTransition(4, "Green")
    end, { "Green", "Maintenance" })

    self:AddState("Green", function(fsm)
        fsm:ScheduleTransition(5, "Yellow")
    end, { "Yellow", "Maintenance" })

    self:AddState("Yellow", function(fsm)
        local cycles = fsm.Context.Cycles or 0
        if cycles % 3 == 0 and not fsm.Context._blinkedThisCycle then
            fsm.Context._blinkedThisCycle = true
            fsm:ScheduleTransition(2, "Blink")
        else
            fsm.Context._blinkedThisCycle = false
            fsm:ScheduleTransition(3, "Red")
        end
    end, { "Red", "Blink", "Maintenance" })

    self:AddState("Blink", function(fsm)
        fsm:ScheduleTransition(2, "Yellow")
    end, { "Yellow", "Blink", "Maintenance" })

    self:AddState("Maintenance", function(fsm)
        -- Stays here until an external system changes state.
    end, { "Red" })
end

return TrafficLightFSM
```

Why this version is preferred:
- no manual `task.delay`
- no stale closure guards
- timers cancel automatically when the machine leaves a state

---

## 🌀 Spin loop with declarative timeout

```lua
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
})
```

Use this when the timeout belongs to the state itself.

---

## 🖥️ Development bootstrap with lazy dashboard launch

```lua
local FSM = require(game:GetService("ReplicatedStorage").RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

if game:GetService("RunService"):IsStudio() then
    local sm = FSM.Orchestrator:StartServiceManager()
    sm.SwitchSubsystem("FSM")
end
```

---

## 🔒 Secure command handler

```lua
Orchestrator.RegisterEntityCommandCallback(entityId, "Purchase", function(player, itemId)
    local playerEntity = Orchestrator.GetEntity("Player_" .. player.UserId)
    if not playerEntity then return end

    if type(itemId) ~= "string" then return end
    local itemDef = ItemDatabase[itemId]
    if not itemDef then return end
    if playerEntity.Coins < itemDef.Price then return end

    playerEntity.Coins -= itemDef.Price
    playerEntity:UpdateEntity()
end)
```

---

## 🔗 See Also

- [Quick Start](Quick-Start)
- [Best Practices](Best-Practices)
- [API: BaseStateMachine](API-BaseStateMachine)
- [Debugging](Debugging)
