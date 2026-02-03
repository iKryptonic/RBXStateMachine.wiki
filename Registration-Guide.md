# Registration Guide

> **Prerequisites**: Complete the [Quick Start](Quick-Start) tutorial before reading this guide. This page explains the **why** behind registration patterns.

This guide details how to register and implement Entities and StateMachines. Because the framework uses a **Registry-Implementation Split**, following the naming and loading patterns is mandatory.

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
-- EntityRegistry.luau (ONLY data definition)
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

## 🚦 Phase 1: Registration (The Data Definition)

**Purpose**: Tell the [Orchestrator](API-Orchestrator) **what** your component looks like.

Registration defines the **data contract** for your entities and state machines. This usually lives in `EntityRegistry.luau` or `StateMachineRegistry.luau`.

### Entity Registry Structure

**Location**: `YourProjectFolder/EntityRegistry.luau`

```lua
{
    TreeEntity = {
        Name = "TreeEntity",
        Schema = {
            Health = { Type = "number", Replicate = true, Persist = true },
            IsCutDown = { Type = "boolean", Replicate = true },
            _internalTimer = { Type = "number" } -- Private field
        }
    }
}
```

#### Schema Field Properties

*   **Type** (required): Luau type for validation
    - Supported: `"number"`, `"string"`, `"boolean"`, `"Instance"`, `"Vector3"`, `"CFrame"`, `"table"`
    
*   **Replicate** (optional, default = `false`): Broadcasts changes from Server → Client
    - `true`: All clients see this property change
    - `false`: Server-only data (AI calculations, internal state)
    
*   **Persist** (optional, default = `false`): Saves changes to the DataStore via [EntityPersistence](API-EntityPersistence)
    - `true`: Value survives server restarts
    - `false`: Temporary runtime data

*   **Default** (optional): Initial value when entity is created
    ```lua
    Health = { Type = "number", Default = 100 }
    ```

<details>
<summary>🔰 <b>Beginner: Schema naming conventions</b></summary>

**Public fields** (no prefix):
```lua
Health = { Type = "number", Replicate = true }
```
- Accessible from anywhere
- Intended for game logic

**Private fields** (start with `_`):
```lua
_internalTimer = { Type = "number" }
```
- Not replicated by default
- Internal implementation detail
- Other developers should avoid accessing

**Constants** (ALL_CAPS):
```lua
MAX_HEALTH = { Type = "number", Default = 100 }
```
- Values that never change during runtime
- Good for balance configuration
</details>

<details>
<summary>💡 <b>Intermediate: Type validation deep dive</b></summary>

The framework validates types at runtime:

```lua
-- Schema
Health = { Type = "number" }

-- Valid
entity.Health = 100        -- ✅
entity.Health = 50.5       -- ✅

-- Invalid
entity.Health = "lots"     -- ❌ Error: Type mismatch
entity.Health = nil        -- ❌ Error: Cannot set to nil
```

**Custom type validation**:
```lua
-- Registry
Rarity = { 
    Type = "string",
    Validate = function(value)
        return value == "Common" or value == "Rare" or value == "Legendary"
    end
}

-- Usage
entity.Rarity = "Epic"  -- ❌ Error: Failed validation
```
</details>

<details>
<summary>🎓 <b>Expert: Replication vs Persistence strategies</b></summary>

Choose flags based on data lifecycle:

| Data Type | Example | Replicate | Persist | Reasoning |
|-----------|---------|-----------|---------|-----------|
| Player stat | Health | ✅ | ✅ | Clients need to see it, should survive logout |
| Visual state | ParticleColor | ✅ | ❌ | Clients render it, but reset on spawn |
| AI calculation | PathfindingCache | ❌ | ❌ | Server-only, temporary |
| Secret unlock | HasSecretEnding | ❌ | ✅ | Server validates, saves forever |
| World position | CFrame | ✅ | ✅ | Clients need position, should survive restart |

**Network optimization**:
```lua
-- Expensive physics calculation
_velocityCache = { Type = "Vector3", Replicate = false }
-- Only send final position, not intermediate physics state
Position = { Type = "Vector3", Replicate = true }
```

**Security consideration**:
```lua
-- Player's credit card (NEVER replicate!)
_paymentInfo = { Type = "string", Replicate = false, Persist = true }
```
</details>

---

## 🛠️ Phase 2: Implementation (The Behavior)

**Purpose**: Define **how** your component acts.

Implementation is a separate module that attaches methods to the class created in Phase 1.

### ⚠️ The Inheritance Assert

**Most common beginner error**: Requiring your implementation module before the Orchestrator has compiled it.

Your implementation script **must** assert that its shared class exists:

```lua
-- DoorEntity.luau
assert(shared.Entity and shared.Entity.DoorEntity, 
    "Orchestrator:RegisterComponents must run before this module is required!")

local DoorEntity = shared.Entity.DoorEntity

-- Attach your methods here
function DoorEntity:ApplyChanges(changes)
    if changes.IsOpen ~= nil then
        self:AnimateDoor(changes.IsOpen)
    end
end

function DoorEntity:AnimateDoor(isOpen)
    -- Implementation logic
end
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
Orchestrator:RegisterComponents({ EntityFolder = ... })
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
Orchestrator:RegisterComponents({
    EntityFolder = game.ReplicatedStorage.Entities
})
-- Factory automatically finds and requires all implementation modules
```

**How it works**:
1. Factory scans `EntityFolder` for `EntityRegistry.luau`
2. Creates classes from registry: `shared.Entity.Door`, `shared.Entity.NPC`, etc.
3. Scans `EntityFolder` for modules matching registry names (`DoorEntity.luau`, `NPCEntity.luau`)
4. Requires each module (which run their implementation code)
5. Validates that each class has required methods
</details>

<details>
<summary>🎓 <b>Expert: Custom require logic</b></summary>

Override factory behavior for advanced use cases:

```lua
-- Load different implementations based on environment
Orchestrator:RegisterComponents({
    EntityFolder = storage.Entities,
    ImplementationLoader = function(className, classInstance)
        if RunService:IsStudio() then
            -- Load debug version with extra logging
            require(storage.Debug[className .. "Entity"])
        else
            -- Load optimized version
            require(storage.Optimized[className .. "Entity"])
        end
    end
})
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

## 🔄 Supported Registration Modes

You can mix and match these three modes depending on your needs:

### 1. Unified Registration (Recommended)

**Pattern**: Put all definitions in a single `EntityRegistry.luau` in the root of your `Entity` folder.

```lua
-- EntityRegistry.luau
return {
    Door = {
        Name = "Door",
        Schema = { IsOpen = { Type = "boolean", Replicate = true } }
    },
    NPC = {
        Name = "NPC",
        Schema = { Health = { Type = "number", Replicate = true } }
    },
    Treasure = {
        Name = "Treasure",
        Schema = { Gold = { Type = "number", Persist = true } }
    }
}
```

*   **✅ Pro**: Single source of truth - all entity definitions in one place
*   **❌ Con**: Registry file can get large in massive projects (100+ entities)

<details>
<summary>💡 <b>When to use unified registration?</b></summary>

**Best for**:
- Small to medium projects (< 50 entities)
- Teams that want centralized schema management
- Projects with strict code review processes

**Example structure**:
```
Entities/
├─ EntityRegistry.luau        ← All schemas here
├─ DoorEntity.luau            ← Implementation
├─ NPCEntity.luau             ← Implementation
└─ TreasureEntity.luau        ← Implementation
```
</details>

---

### 2. Distributed Registration

**Pattern**: Each entity has its own registry file.

```lua
-- DoorEntity/Registry.luau
return {
    Door = {
        Schema = { IsOpen = { Type = "boolean" } }
    }
}

-- NPCEntity/Registry.luau
return {
    NPC = {
        Schema = { Health = { Type = "number" } }
    }
}
```

```lua
-- Bootstrap: Merge all registries
local allRegistries = {}
for _, folder in EntityFolder:GetChildren() do
    local registry = require(folder.Registry)
    for name, config in registry do
        allRegistries[name] = config
    end
end

Orchestrator:RegisterComponents({
    EntityRegistry = allRegistries
})
```

*   **✅ Pro**: Modular - each entity is self-contained
*   **✅ Pro**: Easier to manage in large projects (team members work independently)
*   **❌ Con**: Requires custom merge logic

<details>
<summary>💡 <b>When to use distributed registration?</b></summary>

**Best for**:
- Large projects (100+ entities)
- Multi-team development (different teams own different entity types)
- Plugin/mod systems (entities can be added/removed dynamically)

**Example structure**:
```
Entities/
├─ DoorEntity/
│  ├─ Registry.luau    ← Door schema
│  └─ init.luau        ← Door implementation
├─ NPCEntity/
│  ├─ Registry.luau    ← NPC schema
│  └─ init.luau        ← NPC implementation
└─ TreasureEntity/
   ├─ Registry.luau    ← Treasure schema
   └─ init.luau        ← Treasure implementation
```
</details>

---

### 3. Implementation-Side Extension (Advanced)

**Pattern**: No registry files. Schemas defined directly in implementation modules.

```lua
-- DoorEntity.luau
local BaseEntity = require(game.FSM.Factory.BaseEntity)

local DoorEntity = BaseEntity.Extend({
    Name = "Door",
    Schema = {
        IsOpen = { Type = "boolean", Replicate = true }
    }
})

function DoorEntity:ApplyChanges(changes)
    -- Implementation
end

return DoorEntity
```

```lua
-- Usage
local Door = require(DoorEntity)
local door = Orchestrator.CreateEntity({
    EntityClass = Door  -- Pass class directly, not string
})
```

*   **✅ Pro**: No registry files needed - schema lives next to implementation
*   **✅ Pro**: Self-documenting - schema and behavior in same file
*   **❌ Con**: You lose automatic class mapping in `shared.Entity.*`
*   **❌ Con**: Can't query by class name: `GetAllOfClass("Door")` won't work

<details>
<summary>🎓 <b>When to use implementation-side extension?</b></summary>

**Best for**:
- Throwaway entities (temporary test entities)
- Plugin development (entities not part of core game)
- Experimentation (prototyping new entity types)

**Trade-off**: Flexibility vs framework integration

**Not recommended for**: Production game entities that need persistence, pooling, or discovery.
</details>

---

## 🏢 Practical Example: A Combat NPC

This shows a complete workflow for a complex agent.

### Step 1: The Body (Entity Schema)

Defines the NPC's stats and data.

```lua
-- NPCRegistry.luau (or part of unified EntityRegistry.luau)
return {
    CombatNPC = {
        Name = "CombatNPC",
        Schema = {
            -- Combat stats
            Health = { Type = "number", Replicate = true, Persist = true, Default = 100 },
            MaxHealth = { Type = "number", Replicate = false, Default = 100 },
            Damage = { Type = "number", Replicate = false, Default = 10 },
            
            -- Behavior state
            Stance = { Type = "string", Replicate = true, Default = "Idle" },
            Target = { Type = "Instance", Replicate = false },
            
            -- Metadata
            Level = { Type = "number", Replicate = true, Persist = true, Default = 1 },
            XP = { Type = "number", Replicate = false, Persist = true, Default = 0 },
            
            -- Internal state (not replicated or persisted)
            _lastAttackTime = { Type = "number", Default = 0 },
            _pathfindingWaypoints = { Type = "table" }
        }
    }
}
```

<details>
<summary>🔰 <b>Beginner: Understanding this schema</b></summary>

**Public gameplay data** (Replicated + Persisted):
- `Health`, `Level`: Players see these, should survive restarts

**Server calculations** (Not replicated, Persisted):
- `XP`: Server tracks experience, saves it, but clients don't need real-time updates

**Runtime state** (Replicated, not persisted):
- `Stance`: Clients see current state, but resets on server restart (NPC respawns)

**Internal calculations** (Not replicated, not persisted):
- `_lastAttackTime`, `_pathfindingWaypoints`: Server-only, temporary
</details>

---

### Step 2: The Brain (StateMachine Logic)

Defines the NPC's logic loop.

```lua
-- CombatNPCJob.luau (implementation file)
assert(shared.StateMachine and shared.StateMachine.CombatNPCJob,
    "Orchestrator must run RegisterComponents before requiring this module")

local CombatNPCJob = shared.StateMachine.CombatNPCJob

function CombatNPCJob:RegisterStates()
    -- Idle state: Do nothing, wait for target
    self:AddState("Idle", function(fsm)
        fsm.Entity.Stance = "Idle"
        fsm.Entity:UpdateEntity()
        
        -- Check for nearby players every second
        if fsm.StateDuration > 1 then
            local nearestPlayer = fsm:FindNearestPlayer(50)
            if nearestPlayer then
                fsm.Entity.Target = nearestPlayer
                fsm:ChangeState("Chase")
            end
        end
    end)
    
    -- Chase state: Move toward target
    self:AddState("Chase", function(fsm)
        fsm.Entity.Stance = "Alert"
        fsm.Entity:UpdateEntity()
        
        local target = fsm.Entity.Target
        if not target or not target.Parent then
            -- Target died or left
            fsm:ChangeState("Idle")
            return
        end
        
        local distance = (fsm.Entity.Instance.Position - target.Position).Magnitude
        
        if distance < 5 then
            -- Close enough to attack
            fsm:ChangeState("Attack")
        elseif distance > 100 then
            -- Too far, give up
            fsm.Entity.Target = nil
            fsm:ChangeState("Idle")
        else
            -- Move toward target
            fsm:MoveTo(target.Position)
        end
    end)
    
    -- Attack state: Deal damage
    self:AddState("Attack", function(fsm)
        fsm.Entity.Stance = "Aggressive"
        fsm.Entity:UpdateEntity()
        
        local now = os.clock()
        local canAttack = (now - fsm.Entity._lastAttackTime) > 1.5  -- Attack cooldown
        
        if canAttack then
            fsm.Entity._lastAttackTime = now
            fsm:DealDamage(fsm.Entity.Target, fsm.Entity.Damage)
        end
        
        -- Check if still in range
        local distance = (fsm.Entity.Instance.Position - fsm.Entity.Target.Position).Magnitude
        if distance > 8 then
            fsm:ChangeState("Chase")
        end
    end)
end

-- Helper methods
function CombatNPCJob:FindNearestPlayer(maxDistance)
    local nearestPlayer = nil
    local nearestDistance = maxDistance
    
    for _, player in game.Players:GetPlayers() do
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local distance = (self.Entity.Instance.Position - player.Character.HumanoidRootPart.Position).Magnitude
            if distance < nearestDistance then
                nearestDistance = distance
                nearestPlayer = player.Character.HumanoidRootPart
            end
        end
    end
    
    return nearestPlayer
end

function CombatNPCJob:MoveTo(position)
    -- Pathfinding logic here
    local humanoid = self.Entity.Instance:FindFirstChild("Humanoid")
    if humanoid then
        humanoid:MoveTo(position)
    end
end

function CombatNPCJob:DealDamage(target, amount)
    local humanoid = target.Parent:FindFirstChild("Humanoid")
    if humanoid then
        humanoid:TakeDamage(amount)
    end
end
```

<details>
<summary>💡 <b>Intermediate: State transition flow</b></summary>

```
Idle ──(player within 50 studs)──> Chase
       └─(target lost)─────────────> Idle

Chase ──(distance < 5 studs)────> Attack
      └─(distance > 100 studs)──> Idle

Attack ──(distance > 8 studs)───> Chase
```

**Key insight**: Each state is responsible for its own transitions. No centralized "if/else" block.
</details>

---

### Step 3: The Implementation (Entity Behavior)

Defines how the entity responds to changes.

```lua
-- CombatNPCEntity.luau (implementation file)
assert(shared.Entity and shared.Entity.CombatNPC,
    "Orchestrator must run RegisterComponents before requiring this module")

local CombatNPCEntity = shared.Entity.CombatNPC
local TweenService = game:GetService("TweenService")

-- Client-side visual updates
function CombatNPCEntity:ApplyChanges(changes)
    if changes.Health ~= nil then
        self:UpdateHealthBar(changes.Health / self.MaxHealth)
    end
    
    if changes.Stance ~= nil then
        self:UpdateStanceAnimation(changes.Stance)
    end
end

function CombatNPCEntity:UpdateHealthBar(percentage)
    local billboard = self.Instance:FindFirstChild("HealthBarBillboard")
    if billboard then
        local bar = billboard:FindFirstChild("HealthBar")
        if bar then
            TweenService:Create(bar, TweenInfo.new(0.2), {
                Size = UDim2.new(percentage, 0, 1, 0)
            }):Play()
        end
    end
end

function CombatNPCEntity:UpdateStanceAnimation(stance)
    local humanoid = self.Instance:FindFirstChild("Humanoid")
    if not humanoid then return end
    
    local animator = humanoid:FindFirstChild("Animator")
    if not animator then return end
    
    -- Stop current animation
    if self._currentAnimation then
        self._currentAnimation:Stop()
    end
    
    -- Play new animation based on stance
    local animationId = {
        Idle = "rbxassetid://123456",
        Alert = "rbxassetid://234567",
        Aggressive = "rbxassetid://345678"
    }[stance]
    
    if animationId then
        local animation = Instance.new("Animation")
        animation.AnimationId = animationId
        self._currentAnimation = animator:LoadAnimation(animation)
        self._currentAnimation:Play()
    end
end

-- Cleanup
function CombatNPCEntity:OnCleanup()
    if self._currentAnimation then
        self._currentAnimation:Stop()
    end
    
    if self._healthConnection then
        self._healthConnection:Disconnect()
    end
end
```

<details>
<summary>🎓 <b>Expert: Separation of concerns</b></summary>

Notice the clear responsibilities:

| Component | Responsibility | Example |
|-----------|---------------|---------|
| **Entity Schema** | Data definition | `Health`, `Stance`, `Target` fields |
| **StateMachine** | Decision logic | "If player nearby, chase them" |
| **Entity Implementation** | Visual feedback | Animate health bar, play stance animation |

**Why this matters**:
- You can change AI logic (StateMachine) without touching visuals (Entity)
- You can reskin the NPC (change animations) without touching logic
- You can reuse the same StateMachine on different entity types (humanoid NPC, spider NPC)

**Flexibility example**:
```lua
-- Same CombatNPCJob works for both
Orchestrator.CreateStateMachine({
    StateMachineClass = "CombatNPCJob",
    Entity = zombieEntity  -- Uses zombie animations
})

Orchestrator.CreateStateMachine({
    StateMachineClass = "CombatNPCJob",
    Entity = soldierEntity  -- Uses soldier animations
})
```
</details>

---

## ⚠️ Common Pitfalls & Solutions

### 1. The "Invisible" Property

**Problem**: Property exists in code but doesn't replicate or persist.

```lua
-- You write this
entity.MySecret = 10
entity:UpdateEntity()

-- Clients see
print(entity.MySecret)  -- nil
```

**Why it fails**: `MySecret` isn't in the schema. The framework silently ignores unregistered properties.

**Solution**: Add to schema first
```lua
-- Registry
Schema = {
    MySecret = { Type = "number", Replicate = true }
}

-- Now it works
entity.MySecret = 10
entity:UpdateEntity()  -- ✅ Replicates
```

<details>
<summary>💡 <b>Intermediate: Strict mode validation</b></summary>

Enable strict mode to catch this error early:

```lua
-- Settings
Settings.StrictSchemaValidation = true

-- Now this throws an error immediately
entity.MySecret = 10  
-- ❌ Error: Property 'MySecret' not in schema
```

**Trade-off**: Strict mode adds runtime overhead. Use in development, disable in production.
</details>

---

### 2. Requiring Outside the Factory

**Problem**: Implementation module required before registration.

```lua
-- Bootstrap.server.luau
require(DoorEntity)  -- ❌ ERROR: shared.Entity.Door is nil
Orchestrator:RegisterComponents()  -- Too late!
```

**Error message**:
```
Orchestrator:RegisterComponents must run before this module is required!
```

**Solution**: Register first, require second (or let Factory auto-require)

```lua
-- ✅ CORRECT: Manual requires
Orchestrator:RegisterComponents()
require(DoorEntity)

-- ✅ BETTER: Auto-require via Factory
Orchestrator:RegisterComponents({
    EntityFolder = storage.Entities  -- Auto-finds and requires
})
```

<details>
<summary>🔰 <b>Beginner: Why does order matter?</b></summary>

**What RegisterComponents does**:
1. Creates `shared.Entity.Door` (empty class)
2. Creates `shared.Entity.NPC` (empty class)
3. ... etc for all registry entries

**What requiring DoorEntity does**:
1. Tries to access `shared.Entity.Door`
2. Adds methods to the class

**If you require before registering**:
- `shared.Entity.Door` doesn't exist yet
- `assert` fails immediately

**Timeline**:
```
RegisterComponents() →  shared.Entity.Door exists
                       ↓
require(DoorEntity)  →  Adds methods to shared.Entity.Door
```
</details>

---

### 3. Method Naming Conflicts

**Problem**: Method name matches schema field name.

```lua
-- Schema
Health = { Type = "number" }

-- Implementation
function MyEntity:Health()  -- ❌ CONFLICT!
    return self.Health  -- Which Health? The field or the method?
end
```

**Why it fails**: Lua doesn't distinguish between properties and methods. `self.Health` is ambiguous.

**Solution**: Use descriptive method names

```lua
-- ✅ GOOD: Clear distinction
function MyEntity:GetHealth()
    return self.Health  -- Obviously the field
end

function MyEntity:UpdateVisualHealth()
    self.HealthBar.Value = self.Health
end
```

<details>
<summary>💡 <b>Intermediate: Naming conventions</b></summary>

**Recommended patterns**:

**Fields** (data):
```lua
Schema = {
    Health = { Type = "number" },
    Position = { Type = "Vector3" },
    IsActive = { Type = "boolean" }
}
```

**Methods** (actions):
```lua
function Entity:TakeDamage(amount)  -- Action verb
function Entity:GetMaxHealth()      -- Getter prefix
function Entity:SetPosition(pos)    -- Setter prefix
function Entity:UpdateHealthBar()   -- Update prefix
```

**Avoid**:
```lua
function Entity:Health()    -- ❌ Noun without verb
function Entity:Position()  -- ❌ Ambiguous
function Entity:Active()    -- ❌ Could be field or method
```
</details>

---

### 4. Mutating Persisted Data Too Frequently

**Problem**: Saving every frame causes DataStore throttling.

```lua
-- ❌ BAD: Saves 60 times per second
RunService.Heartbeat:Connect(function()
    entity.Position = entity.Instance.Position
    entity:UpdateEntity()  -- Triggers save if Persist = true
end)

-- DataStore error after ~60 saves:
-- "Request was throttled. Try sending fewer requests."
```

**Why it fails**: DataStores have rate limits (~60 requests per minute per key).

**Solution 1**: Don't persist high-frequency data

```lua
-- Schema
Position = { Type = "Vector3", Replicate = true, Persist = false }
-- Only replicates, doesn't save
```

**Solution 2**: Batch saves with debounce

```lua
local lastSaveTime = 0
local SAVE_INTERVAL = 5  -- Save every 5 seconds max

RunService.Heartbeat:Connect(function()
    entity.Position = entity.Instance.Position
    entity:UpdateEntity()  -- Replicates immediately
    
    -- Persist only occasionally
    local now = os.clock()
    if now - lastSaveTime > SAVE_INTERVAL then
        EntityPersistence:Save(entity)  -- Manual save
        lastSaveTime = now
    end
end)
```

<details>
<summary>🎓 <b>Expert: Persistence strategies</b></summary>

**Real-time data** (60 FPS):
```lua
Health = { Replicate = true, Persist = false }
-- Replicate immediately, save only on explicit events
```

**Save triggers**:
```lua
-- Save when important events happen
entity.OnDeath:Connect(function()
    EntityPersistence:Save(entity)
end)

-- Save periodically
task.spawn(function()
    while true do
        task.wait(60)  -- Every minute
        EntityPersistence:Save(entity)
    end
end)

-- Save on player leaving
Players.PlayerRemoving:Connect(function(player)
    local entity = GetPlayerEntity(player)
    EntityPersistence:Save(entity)
end)
```

**Framework auto-save**: Set `Settings.AutoSaveInterval = 60` to save all entities every minute.
</details>

---

### 5. Forgetting to Link FSM to Entity

**Problem**: Creating StateMachine without linking to Entity.

```lua
local entity = Orchestrator.CreateEntity({ EntityClass = "NPC" })

local fsm = Orchestrator.CreateStateMachine({
    StateMachineClass = "NPCJob"
    -- ❌ Missing: Entity = entity
})

-- Later in FSM
function NPCJob:Patrol()
    self.Entity.Position = ...  -- ❌ ERROR: Entity is nil
end
```

**Solution**: Always link FSM to Entity

```lua
local fsm = Orchestrator.CreateStateMachine({
    StateMachineClass = "NPCJob",
    Entity = entity  -- ✅ Link established
})
```

<details>
<summary>🔰 <b>Beginner: Why link them?</b></summary>

**The relationship**:
- **Entity** = The data (health, position, state)
- **StateMachine** = The logic that controls the entity

**Without linking**:
```lua
-- FSM has no idea which entity to control
function NPCJob:Patrol()
    -- Which NPC should move? No reference!
end
```

**With linking**:
```lua
-- FSM knows which entity it controls
function NPCJob:Patrol()
    self.Entity.Position = newPos  -- ✅ Clear reference
end
```
</details>

---

## 📚 Next Steps

<details>
<summary>🔰 <b>Beginner: Practice exercises</b></summary>

1. **Simple Door**:
   - Create schema with `IsLocked` boolean
   - Implement `ApplyChanges` to tween door open/closed
   - Test locking/unlocking

2. **Collectible Coin**:
   - Schema: `Value` (number), `IsCollected` (boolean)
   - Implement touch detection
   - Save collected state

3. **Traffic Light**:
   - StateMachine with Red → Yellow → Green states
   - Each state lasts 5 seconds
   - Entity changes color based on state

**Estimated time**: 2-3 hours
</details>

<details>
<summary>💡 <b>Intermediate: Advanced patterns</b></summary>

1. **Boss with Phases**:
   - Schema: `Health`, `Phase` (1, 2, 3)
   - StateMachine transitions phases at health thresholds
   - Different attack patterns per phase

2. **Player Inventory**:
   - Schema: `Items` (table), `Gold` (number)
   - Methods: `AddItem`, `RemoveItem`, `PurchaseItem`
   - Persist to DataStore

3. **NPC Squad**:
   - Multiple NPCs with shared target
   - Leader entity coordinates squad
   - Followers reference leader entity

**Estimated time**: 5-8 hours
</details>

<details>
<summary>🎓 <b>Expert: Framework extensions</b></summary>

1. **Custom Validation**:
   - Add custom type validators to schema
   - Implement server-authoritative validation hooks

2. **Entity Pooling**:
   - Create pool manager for high-frequency spawns
   - Benchmark memory/performance improvements

3. **Snapshot System**:
   - Implement time-travel debugging
   - Save/restore full entity state

**Goal**: Contribute back to the framework
</details>
