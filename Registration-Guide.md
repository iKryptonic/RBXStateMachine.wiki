# Registration Guide

Detailed patterns for defining and loading components.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: The current framework version uses the built-in `Factory` in `FSM/Orchestrator/Core/Factory/init.luau`.
> - `Orchestrator:RegisterComponents()` takes **no parameters**.
> - Entity and state-machine modules are auto-discovered from **ReplicatedStorage/Entity/** and **ReplicatedStorage/StateMachine/**.
> - The Factory `require`s **every ModuleScript** in those folders. Those modules define both schema and behavior.

<details>
<summary>🔰 <b>Beginner: What is the Registry-Implementation Split?</b></summary>

**Traditional Roblox coding** (everything in one file):
```lua
-- NPCModule.luau (mixed data + behavior)
local NPC = {}
NPC.Health = 100  -- Data
NPC.Speed = 16    -- Data

function NPC:Attack()  -- Behavior
    -- ...
end

return NPC
```

**RBXStateMachine** (separated):
```lua
-- Entity module (e.g. NPCEntity.luau) — schema + behavior in one file
{
    NPC = {
        Schema = {
            Health = { Type = "number" },
            Speed = { Type = "number" }
        }
    }
}

-- NPCEntity.luau (ONLY behavior)
local NPC = shared.Entity.NPC

function NPC:Attack()
    -- ...
end
```

**Why separate them?**
1. **Hot-reloading**: Change entity schemas without reloading implementation code
2. **Validation**: Framework validates all data access against schema
3. **Multi-environment**: Load different implementations (Debug vs Production) for same schema
</details>

<details>
<summary>💡 <b>Intermediate: Benefits over traditional OOP</b></summary>

**Traditional inheritance** (fragile):
```lua
BaseEntity → Character → NPC → CombatNPC → BossNPC
-- Changing BaseEntity breaks everything down the chain
```

**Registry-Implementation** (flexible):
```lua
-- Registry defines data contract (never changes often)
BossNPC = {
    Schema = { Health, Damage, PhaseIndex }
}

-- Implementation can be swapped entirely
require(BossAI_Version1)  -- Launch version
require(BossAI_Version2)  -- After balance patch
-- Same schema, different behavior
```

**Key advantage**: You can A/B test AI implementations without touching data structures.
</details>

---

## 🚦 Registry-Implementation Split
The framework separates **What** a component is from **How** it acts.

### The Registry (Interface)
Defines the schema, network rules, and class mapping.
```lua
{ ComponentName = { Schema = { ... } } }
```

### The Implementation (Methods)
Defines the logic.
```lua
local Class = shared.Entity.ComponentName
function Class:ApplyChanges() ... end
```

<details>
<summary>🔰 <b>Beginner: Why does the assert exist?</b></summary>

**Without assert** (confusing error):
```lua
-- Bootstrap.server.luau
require(DoorEntity)  -- Runs before RegisterComponents()
-- Error: attempt to index nil (shared.Entity)
-- ❌ Cryptic error, hard to debug
```

**With assert** (clear error):
```lua
-- DoorEntity.luau
assert(shared.Entity and shared.Entity.DoorEntity, "...")
-- ❌ Error: Orchestrator:RegisterComponents must run before this module is required!
-- ✅ Clear error message, easy to fix
```

**The fix**: Always call `RegisterComponents()` before requiring implementation modules.
```lua
-- Bootstrap.server.luau
Orchestrator:RegisterComponents()
-- NOW require implementation modules
require(DoorEntity)
```
</details>

<details>
<summary>💡 <b>Intermediate: Require order and the Factory pattern</b></summary>

The framework uses automatic factory loading to avoid manual requires:

**Manual approach** (error-prone):
```lua
-- Bootstrap.server.luau
Orchestrator:RegisterComponents()  -- Creates classes
require(DoorEntity)                 -- Attaches methods
require(WindowEntity)               -- Attaches methods
require(NPCEntity)                  -- Attaches methods
-- Tedious and easy to forget a module
```

**Factory approach** (automatic):
```lua
-- Bootstrap.server.luau
Orchestrator:RegisterComponents()
-- Factory automatically requires all ModuleScripts in ReplicatedStorage/Entity
-- and ReplicatedStorage/StateMachine (excluding the registry module).
```

**How it works**:
1. Factory auto-discovers all ModuleScripts in `ReplicatedStorage/Entity/` and `ReplicatedStorage/StateMachine/`.
2. Compiles class proxies and assigns them into `shared.Entity` / `shared.StateMachine`.
3. Requires all ModuleScripts in those folders.
4. Those modules define both schema and behavior.
</details>

<details>
<summary>🎓 <b>Expert: Custom require logic</b></summary>

Override factory behavior for advanced use cases:

```lua
-- Load different implementations based on environment
> [!NOTE]
> The stock framework does **not** expose an `ImplementationLoader` hook or custom folder config.
> To do environment-based swapping (Debug vs Production, A/B testing), you currently need to implement that in your own ModuleScripts (e.g., a dispatcher module you require), or fork the Factory.
```

**A/B testing pattern**:
```lua
ImplementationLoader = function(className, classInstance)
    local playerBucket = ABTestService:GetBucket(player)
    
    if playerBucket == "A" then
        require(storage.VersionA[className])
    else
        require(storage.VersionB[className])
    end
end
```
</details>

### Required Methods

All entity implementations must define:

#### 1. `ApplyChanges(changes: table)`
**Purpose**: Client-side visual updates when server replicates changes.

```lua
function DoorEntity:ApplyChanges(changes)
    if changes.IsOpen ~= nil then
        local tween = TweenService:Create(
            self.Instance.PrimaryPart,
            TweenInfo.new(0.5),
            { CFrame = changes.IsOpen and openCFrame or closedCFrame }
        )
        tween:Play()
    end
    
    if changes.Health ~= nil then
        self:UpdateHealthBar(changes.Health)
    end
end
```

**Common mistakes**:
```lua
-- ❌ BAD: Mutating entity data in ApplyChanges (client-side)
function MyEntity:ApplyChanges(changes)
    self.Health = changes.Health  -- Redundant, already applied by framework
    self:UpdateEntity()            -- Client can't UpdateEntity!
end

-- ✅ GOOD: Only visual updates
function MyEntity:ApplyChanges(changes)
    if changes.Health then
        self.HealthBar.Size = UDim2.new(changes.Health / 100, 0, 1, 0)
    end
end
```

#### 2. `OnCleanup()`
**Purpose**: Disconnect connections and clean up resources.

```lua
function DoorEntity:OnCleanup()
    if self._touchConnection then
        self._touchConnection:Disconnect()
    end
    
    if self._animation then
        self._animation:Stop()
    end
    
    -- Framework auto-cleans:
    -- - Orchestrator lookups
    -- - Internal signals
    -- - Metatable references
    -- You only need to clean YOUR custom connections
end
```

<details>
<summary>🔰 <b>Beginner: What needs cleanup?</b></summary>

**Clean up**:
- ✅ Event connections (`Touched`, `Changed`, etc.)
- ✅ RunService connections (`Heartbeat`, `Stepped`)
- ✅ Tweens and animations
- ✅ Timers/loops created with `task.spawn`

**Don't clean up** (framework handles these):
- ❌ Entity schema properties
- ❌ References in `shared.Entity`
- ❌ The Instance (if it's destroyed, entity auto-cleans)
</details>

---

## 🔄 Modes
1.  **Unified**: All classes in a single `*Registry.luau` file.
2.  **Extension**: Calling `.Extend()` directly in an implementation bit.
3.  **Discovery**: Automatic scanning of folders.

> [!WARNING]
> Do not `require` implementation modules manually in your bootstrap. Let the `Orchestrator` discover and require them.

---

## 🔗 See Also

- **[Getting Started](Getting-Started)**: Initial folder structure and bootstrap.
- **[Quick Start](Quick-Start)**: Build a complete working example.
- **[BaseEntity API](API-BaseEntity)**: Entity method reference.
- **[BaseStateMachine API](API-BaseStateMachine)**: State machine method reference.
- **[Factory API](API-Factory)**: How the registry compiler works internally.
- **[Examples](Examples)**: Complete real-world patterns.
