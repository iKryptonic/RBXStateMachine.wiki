
# 5-Minute Quick Start: The Spinning Part

Build a simple "Spinning Part" agent to learn the core Entity + StateMachine workflow.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Entities are immutable until `ApplyChanges` is overridden, and changes are not committed/replicated until `:UpdateEntity()` is called.

---

## ✅ Prerequisites

1. Place the `RBXStateMachine` module in `ReplicatedStorage`.
2. Create the required folder structure:
```
ReplicatedStorage/
├── RBXStateMachine/    ← Framework module
├── Entity/             ← Your entity modules go here
└── StateMachine/       ← Your state machine modules go here
```

---

## 🚀 Step 1: Bootstrap the Framework

Run once on both server and client to initialize the framework:

**Server** (`ServerScriptService/Bootstrap.server.luau`):
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
```

**Client** (`StarterPlayerScripts/Bootstrap.client.luau`):
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
```

> [!NOTE]
> `RegisterComponents()` auto-discovers all modules in `Entity/` and `StateMachine/` folders. No manual registration needed.

---

## 🛡️ Step 2: Define the Entity

Create a ModuleScript at `ReplicatedStorage/Entity/SpinPart.luau`:

```lua
-- SpinPart.luau — Defines both the schema (data contract) and behavior

-- 1. Schema: What data does this entity hold?
local registry = {
    SpinPart = {
        Name = "SpinPart",
        Schema = {
            IsSpinning = { Type = "boolean", Replicate = true },
        }
    }
}

-- 2. Implementation: How does this entity react to changes?
-- The Factory compiles the registry first, then requires this module.
-- By the time this code runs, shared.Entity.SpinPart exists.
local SpinPart = assert(
    shared.Entity and shared.Entity.SpinPart,
    "Orchestrator:RegisterComponents() must run before requiring this module!"
)

function SpinPart:ApplyChanges(changes)
    -- This fires on both server (after commit) and client (after replication).
    -- Use it for visual/physical side effects.
    if changes.IsSpinning ~= nil then
        print(self.Instance.Name .. " spinning: " .. tostring(changes.IsSpinning))
    end
end

function SpinPart:OnCleanup()
    -- Custom cleanup (connections, tweens, etc.)
    -- Framework handles internal cleanup automatically
end

return registry
```

> [!NOTE]
> The module returns the **registry table** (schema). The implementation methods are attached to `shared.Entity.SpinPart` via the `assert` + function definitions. Both happen in the same file.

---

## 🧠 Step 3: Define the State Machine

Create a ModuleScript at `ReplicatedStorage/StateMachine/SpinAI.luau`:

```lua
-- SpinAI.luau — The "Brain" that controls the SpinPart entity

local registry = {
    SpinAI = {
        Name = "SpinAI",
    }
}

local SpinAI = assert(
    shared.StateMachine and shared.StateMachine.SpinAI,
    "Orchestrator:RegisterComponents() must run before requiring this module!"
)

function SpinAI:RegisterStates()

    -- STATE 1: Idle → Start spinning after 1 second
    self:AddState("Idle", function(fsm)
        fsm.Entity.IsSpinning = false
        fsm.Entity:UpdateEntity()

        fsm.WaitSpan = 1          -- Wait 1 second...
        fsm.State = "Spinning"    -- ...then transition to Spinning
    end)

    -- STATE 2: Spinning → Rotate the part, then go back to Idle
    self:AddState("Spinning", {
        OnEnter = function(fsm)
            fsm.Entity.IsSpinning = true
            fsm.Entity:UpdateEntity()
            fsm._spinTime = 0
        end,
        OnHeartbeat = function(fsm, dt)
            -- Rotate the part every frame while in this state
            fsm.Entity.Instance.CFrame = fsm.Entity.Instance.CFrame
                * CFrame.Angles(0, math.rad(90) * dt, 0)
            fsm._spinTime = fsm._spinTime + dt
        end,
        Transitions = {
            -- After 3 seconds of spinning, go back to Idle
            {
                TargetState = "Idle",
                Condition = function(fsm) return fsm._spinTime >= 3 end,
            },
        },
    })
end

return registry
```

---

## 🎮 Step 4: Spawn the Agent

Add to your server bootstrap script (`ServerScriptService/Bootstrap.server.luau`):

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

-- Create a Part in the workspace
local part = Instance.new("Part")
part.Size = Vector3.new(4, 4, 4)
part.Position = Vector3.new(0, 10, 0)
part.Anchored = true
part.Name = "SpinningPart"
part.Parent = workspace

-- Create the Entity (Body) — wraps the Part with schema-validated data
local entity = FSM.Orchestrator.CreateEntity({
    EntityClass = "SpinPart",
    Context = { Instance = part },
})

-- Create the StateMachine (Brain) — controls the Entity's behavior
local ai = FSM.Orchestrator.CreateStateMachine({
    StateMachineClass = "SpinAI",
    Context = { Entity = entity },
})

-- Start the AI in the "Idle" state
ai:Start({ State = "Idle" })

print("SpinPart agent is running!")
```

---

## ✅ What Happens

1. **Frame 0**: FSM enters `Idle` → sets `IsSpinning = false`, commits, waits 1 second.
2. **After 1s**: FSM transitions to `Spinning` → sets `IsSpinning = true`, commits, starts rotating.
3. **For 3s**: `OnHeartbeat` rotates the part every frame.
4. **After 3s**: Transition condition fires → FSM returns to `Idle`.
5. **Repeat**: The cycle continues indefinitely (Idle → Spinning → Idle → ...).

---

## 🧩 Key Concepts Demonstrated

| Concept | Where |
| :--- | :--- |
| **Entity schema** | `SpinPart` registry with `IsSpinning` field |
| **ApplyChanges** | Visual side-effect hook (print statement) |
| **Function state** | `Idle` — runs once, sets WaitSpan, transitions |
| **StateObject** | `Spinning` — has `OnEnter`, `OnHeartbeat`, `Transitions` |
| **WaitSpan** | 1-second delay before transitioning from Idle |
| **Automatic transitions** | Condition-based exit from Spinning after 3s |
| **UpdateEntity()** | Commits staged property changes and triggers replication |
| **Context pattern** | FSM accesses `fsm.Entity` via Context shadowing |

---

## 🔜 Next Steps

- **[Registration Guide](Registration-Guide)**: Learn the full entity/FSM definition patterns.
- **[BaseEntity API](API-BaseEntity)**: Understand schema validation, locking, and persistence.
- **[BaseStateMachine API](API-BaseStateMachine)**: Deep dive into states, sub-machines, and WaitSpan.
- **[Examples & Cookbook](Examples)**: Real-world patterns (doors, NPCs, persistence, pooling).

---

## 🔗 See Also

- [Registration Guide](Registration-Guide) — full entity and FSM definition syntax
- [Examples & Cookbook](Examples) — real-world patterns that extend the Quick Start concepts
- [API: BaseEntity](API-BaseEntity) — schema validation, locking, and persistence reference
- [API: BaseStateMachine](API-BaseStateMachine) — states, sub-machines, WaitSpan, and transitions
- [Architecture](Architecture) — how the Scheduler, Orchestrator, and entities fit together
- [Getting Started](Getting-Started) — installation and project bootstrap
