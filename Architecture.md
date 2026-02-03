# System Architecture

> **Prerequisites**: Before reading this page, complete the [Quick Start](Quick-Start) tutorial to understand the basic framework workflow.

RBXStateMachine follows a **Kernel-Subsystem** architecture. The **Orchestrator** acts as the kernel, managing the lifecycle of all entities and controllers.

<details>
<summary>🔰 <b>Beginner: What is Kernel-Subsystem Architecture?</b></summary>

Think of the Orchestrator as the **Operating System** of your game:
- **Windows/macOS** manages applications → **Orchestrator** manages Entities/StateMachines
- **Task Manager** tracks running programs → **Orchestrator** tracks active components
- **File System** organizes files → **Orchestrator** organizes game logic

**Why this matters**: When you destroy a door Part, the Orchestrator automatically cleans up the door's logic controller. You don't need to manually track connections or worry about memory leaks.
</details>

<details>
<summary>💡 <b>Intermediate: How is this different from OOP inheritance?</b></summary>

Traditional Roblox code often uses deep inheritance (`NPC → Character → BaseEntity → Model`). This creates tight coupling and fragile hierarchies.

**RBXStateMachine uses composition instead**:
- The **Entity** is just data (a wrapper around a Part/Model)
- The **StateMachine** is just logic (a decision controller)
- They're loosely coupled via the Orchestrator

**Benefits**:
- Swap AI behaviors without changing entity schemas
- Share entity data between multiple state machines
- Test components in isolation
</details>

<details>
<summary>🎓 <b>Expert: Performance implications</b></summary>

The kernel-subsystem approach enables several optimizations:

1. **Centralized Scheduling**: Instead of each NPC running `while true do wait()`, the Scheduler batches updates and enforces frame budgets
2. **Lazy Replication**: Entity changes are batched and sent once per frame, not per mutation
3. **Pooling**: The Orchestrator can pool inactive entities/FSMs for instant reuse
4. **GC Cooperation**: Centralized teardown ensures proper cleanup order, reducing garbage collection spikes

**Trade-off**: Slight indirection overhead (entity method calls route through a proxy). This is negligible compared to the benefits.
</details>

---

## 🖼️ The 4 Pillars

Understanding the framework requires understanding these four distinct roles.

```mermaid
graph TD
    subgraph "The Pulse (Timing)"
        S[Scheduler]
    end

    subgraph "The Nervous System (Management)"
        O[Orchestrator]
    end

    subgraph "The Brain (Logic)"
        FSM[BaseStateMachine]
    end

    subgraph "The Body (Data & Physics)"
        E[BaseEntity]
        I[Roblox Instance]
    end

    S -- "Budgeted Updates" --> FSM
    O -- "Creates / Destroys" --> FSM
    O -- "Creates / Syncs" --> E
    FSM -- "Direct Mutates" --> E
    E -- "Wraps" --> I
    E -- "Replicates to" --> Clients((Clients))
```

---

### 1. Orchestrator (The Nervous System)

**Purpose**: Centralized lifecycle manager for all framework components.

The Orchestrator is a singleton that lives in `shared.FSM.Orchestrator`. It is responsible for:

#### Core Responsibilities
*   **Compilation**: Turning your "Registries" (simple data tables) into "Classes" (functional Lua objects).
    - Takes `{ Name = "Door", Schema = {...} }` → Creates `shared.Entity.Door` with methods
    - Injects lifecycle hooks (`_Teardown`, `Manage`, `ApplyChanges`)
    
*   **Discovery**: Finding entities by ID (`GetEntity("NPCPotato")`).
    - Maintains lookup tables for O(1) access by ID or instance
    - Supports queries by type: `GetAllOfClass("DoorEntity")`
    
*   **Networking**: Bridging the gap between Server and Client via a single `RemoteEvent`.
    - Batches entity updates to reduce network overhead
    - Handles serialization/deserialization automatically
    
*   **Lifecycle**: Ensuring that when an NPC dies, its "Brain" (FSM) is also cleaned up.
    - Parent-child cleanup (destroying an entity destroys its FSM)
    - Connection tracking and disconnection

<details>
<summary>🔰 <b>Beginner: What does "compilation" actually do?</b></summary>

Before compilation:
```lua
-- This is just a table
local registry = {
    Door = { Schema = { IsOpen = { Type = "boolean" } } }
}
```

After `Orchestrator:RegisterComponents()`:
```lua
-- Now you have a full class
local door = shared.Entity.Door.new(...)
door.IsOpen = true  -- Validated against schema
door:UpdateEntity()  -- Has lifecycle methods
```

**The Orchestrator transforms passive data into active objects.**
</details>

<details>
<summary>💡 <b>Intermediate: How discovery works under the hood</b></summary>

The Orchestrator maintains several lookup tables:

```lua
-- Pseudo-internal structure
Orchestrator._entities = {
    ["guid-123"] = entityProxy,
    -- ...
}

Orchestrator._entitiesByInstance = {
    [workspace.Door1] = entityProxy,
    -- ...
}

Orchestrator._byClass = {
    DoorEntity = { entityProxy1, entityProxy2 }
}
```

**Querying is O(1)** for ID lookups, **O(n)** for class iteration. For spatial queries (e.g., "find all NPCs near a point"), use Roblox's Spatial Query API and then map instances to entities.
</details>

---

### 2. BaseStateMachine (The Brain)

**Purpose**: Logical controller that makes decisions and transitions between states.

The StateMachine is a **Logical Controller**. It does not have a CFrame or a Mesh; it has **States**.

#### Key Characteristics
*   **Determinism**: Only one state is active at a time.
    - No race conditions between states
    - Clear execution order: `Exit old state → Change state → Enter new state`
    
*   **Events**: Fires signals like `Completed` or `Failed`.
    - Other systems can listen without tight coupling
    - Example: Quest system listens for NPC FSM completion
    
*   **Hierarchy**: Can run "Sub-FSMs" for deep AI trees.
    - Main FSM: Patrol → Combat → Flee
    - Combat Sub-FSM: Approach → Attack → Dodge
    - Sub-FSMs inherit parent context but run independently

<details>
<summary>🔰 <b>Beginner: When do I need a StateMachine?</b></summary>

Use a StateMachine when behavior has **distinct phases**:

**Good candidates**:
- NPC AI (Idle → Patrol → Chase → Attack)
- Door logic (Closed → Opening → Open → Closing)
- Round management (Lobby → InProgress → Ending)

**Poor candidates**:
- Simple toggle (use a boolean)
- One-time events (use a callback)
- Purely visual transitions (use TweenService)

**Rule of thumb**: If you find yourself writing `if currentState == "X"` more than twice, you need a StateMachine.
</details>

<details>
<summary>💡 <b>Intermediate: State lifecycle hooks explained</b></summary>

Each state has four lifecycle moments:

```lua
self:AddState("Attack", function(fsm)
    -- [1] OnEnter (implicit) - Runs once when entering the state
    print("Entering Attack state")
    
    -- [2] OnHeartbeat - Runs every frame while in this state
    -- This is the main body of your state function
    local target = fsm:FindNearestPlayer()
    if target then
        fsm:DealDamage(target)
    end
    
    -- [3] OnExit (implicit) - Runs once when leaving the state
    -- Defined separately via OnExit callback
end, {
    OnExit = function(fsm)
        print("Exiting Attack state")
        fsm:StopAttackAnimation()
    end
})

-- [4] Transitions - State change conditions
-- Checked after OnHeartbeat
```

**Execution order**: `OnHeartbeat` → Check transitions → `OnExit` (if transitioning) → `OnEnter` (new state)
</details>

<details>
<summary>🎓 <b>Expert: Sub-FSM communication patterns</b></summary>

Parent-child FSM communication requires careful handling:

```lua
-- ❌ POOR: Tight coupling
function CombatFSM:Attack()
    self.SubFSM:ForceState("Melee")  -- Violates encapsulation
end

-- ✅ BEST: Signal-based communication
function CombatFSM:Attack()
    self.SubFSM:Send("AttackRequest", { type = "melee" })
end

-- In SubFSM
self:AddState("Idle", function(fsm)
    local msg = fsm:ReceiveMessage()
    if msg and msg.type == "melee" then
        fsm:ChangeState("Melee")
    end
end)
```

**Benefits**:
- Sub-FSM remains autonomous
- Parent doesn't know internal state names
- Easier to swap sub-FSM implementations
</details>

---

### 3. BaseEntity (The Body)

**Purpose**: Schema-validated data wrapper for physical Roblox instances.

The Entity is a **Data Wrapper** for a physical object.

#### Core Features
*   **Schema Enforcement**: You cannot set a property that isn't defined in the registry. This prevents typos like `entity.Healht = 100`.
    - Runtime validation catches errors early
    - IntelliSense support via Luau types
    
*   **Transactional**: Updates are "staged" and then "committed" via `UpdateEntity()`.
    - Batch multiple changes: `entity.X = 1; entity.Y = 2; entity:UpdateEntity()` → Single network event
    - Atomic commits prevent partial state updates
    
*   **Automatic Cleanups**: If the Roblox Part is destroyed, the Entity proxy automatically self-destructs.
    - Prevents dangling references
    - Fires `_Teardown` to clean up connections

<details>
<summary>🔰 <b>Beginner: Why can't I just set properties directly on the Part?</b></summary>

**Without Entities**:
```lua
-- Server
workspace.Door.IsOpen = true  -- Not replicated
workspace.Door.Health = 100   -- Lost on respawn
workspace.Door:SetAttribute("State", "Locked")  -- Manual serialization
```

**With Entities**:
```lua
-- Server
entity.IsOpen = true
entity.Health = 100
entity:UpdateEntity()  -- Automatically replicates + persists
```

**Benefits**:
- Automatic network replication
- Type checking (can't set `Health = "yes"`)
- Persistence integration
- Centralized change tracking
</details>

<details>
<summary>💡 <b>Intermediate: Transaction model deep dive</b></summary>

Entities use a **staging → commit** pattern:

```lua
-- Mutations stage in a buffer
entity.Health = 100  -- Buffered
entity.Mana = 50     -- Buffered
-- Nothing sent yet...

-- Commit broadcasts changes
entity:UpdateEntity()  -- Sends { Health = 100, Mana = 50 } in one event
```

**Why this matters**:
- Reduces network traffic (1 event vs 2)
- Prevents race conditions (clients see both changes simultaneously)
- Allows validation before commit

**Manual commits required**: The framework doesn't auto-commit to avoid spamming the network. Always call `UpdateEntity()` after mutations.
</details>

<details>
<summary>🎓 <b>Expert: Replication vs. Persistence flags</b></summary>

Schema fields support two independent flags:

```lua
Schema = {
    Health = { Type = "number", Replicate = true, Persist = true },
    _cachedTarget = { Type = "Instance", Replicate = false },
    KillCount = { Type = "number", Replicate = true, Persist = true }
}
```

**Flag combinations**:

| Replicate | Persist | Use Case | Example |
|-----------|---------|----------|---------|
| `true` | `true` | Public gameplay state | Health, Level, Inventory |
| `true` | `false` | Temporary runtime state | Current animation, visual effects |
| `false` | `false` | Server-only calculations | Pathfinding cache, internal timers |
| `false` | `true` | Hidden persistent data | Banned status, secret unlocks |

**Network optimization**: Set `Replicate = false` for server-only calculations to reduce bandwidth.
</details>

---

### 4. Scheduler (The Pulse)

**Purpose**: Fair-share task runner with frame budget enforcement.

The Scheduler is a **Fair-Share Task Runner**.

#### Key Mechanics
*   **Frame Slicing**: If you have 100 tasks, but only a 2ms budget, it will run as many as possible and defer the rest to the next frame.
    - Prevents server lag spikes
    - Guarantees smooth frame rate
    
*   **Aging**: It prevents "starvation" by increasing the priority of tasks that have been waiting.
    - Tasks waiting 10+ frames get priority boost
    - Ensures all tasks eventually execute

<details>
<summary>🔰 <b>Beginner: Why do I need a scheduler?</b></summary>

**Without Scheduler**:
```lua
-- BAD: All 100 NPCs update at once
for _, npc in npcs do
    npc:UpdateAI()  -- 50ms total = LAG SPIKE
end
```

**With Scheduler**:
```lua
-- GOOD: NPCs spread across multiple frames
for _, npc in npcs do
    Scheduler.Schedule(function()
        npc:UpdateAI()  -- Executes when budget available
    end, "ai-update")
end
-- Each frame: runs 10-20 NPCs, yields to next frame
```

**Result**: Smooth 60 FPS instead of stuttering
</details>

<details>
<summary>💡 <b>Intermediate: Budget configuration</b></summary>

The scheduler respects configurable time budgets:

```lua
-- Configure in Settings
Settings.SchedulerBudget = 4  -- milliseconds per frame

-- At 60 FPS: 16.6ms available per frame
-- Budget = 4ms leaves 12.6ms for physics, rendering, etc.
```

**Tuning guidelines**:
- **Low budget (1-2ms)**: Many concurrent systems, prioritize frame rate
- **Medium budget (4-6ms)**: Balanced workload
- **High budget (8-10ms)**: Computation-heavy AI, willing to sacrifice some FPS

**Monitoring**: Check `Scheduler:GetPendingTasks()` to detect overload.
</details>

<details>
<summary>🎓 <b>Expert: Task priority and aging algorithm</b></summary>

The scheduler uses a priority queue with aging:

```lua
-- Internal priority calculation (pseudo-code)
function CalculatePriority(task)
    local basePriority = task.explicitPriority or 0
    local age = os.clock() - task.queuedAt
    local agingBonus = math.min(age * 10, 100)  -- Cap at +100
    
    return basePriority + agingBonus
end
```

**Age multiplier**: Tasks waiting 1 second get +10 priority, capped at +100.

**Preventing starvation**:
1. Even low-priority tasks eventually reach high effective priority
2. Guarantees all tasks execute within ~10 seconds max

**Custom priorities**:
```lua
Scheduler.Schedule(task, "label", {
    Priority = 50  -- Higher = runs sooner
})
```
</details>

---

## 🔄 The Runtime Flow

This is what happens from start to stop:

<details>
<summary>🔰 <b>Beginner: Overview in plain English</b></summary>

1. **Bootstrap**: You tell the framework where your code is
2. **Spawn**: You create entities (bodies) and FSMs (brains)
3. **Run**: The framework automatically updates everything each frame
4. **Cleanup**: When something dies, the framework removes it completely

**Real-world analogy**: Starting a restaurant
1. **Bootstrap** = Set up the kitchen, hire chefs
2. **Spawn** = Customers arrive, orders placed
3. **Run** = Chefs cook, waiters serve
4. **Cleanup** = Customers leave, tables cleaned
</details>

---

### Stage 1: Bootstrapping

**What**: Loading and compiling your component definitions.

#### Steps
1.  Developer calls `Orchestrator:RegisterComponents()`.
2.  The **Factory** scans your project folders.
3.  It finds a registry entry (e.g., `DoorEntity`) and creates a class.
4.  It finds an implementation module and attaches behaviors (methods).

<details>
<summary>💡 <b>Intermediate: What actually happens during registration?</b></summary>

```lua
-- You write this
Orchestrator:RegisterComponents({
    EntityFolder = game.ReplicatedStorage.Entities
})

-- Internally, the framework:
-- 1. Scans for EntityRegistry.luau
local registry = require(EntityFolder.EntityRegistry)

-- 2. Creates base classes
for name, config in registry do
    shared.Entity[name] = BaseEntity.new(config)
end

-- 3. Scans for implementation modules
for _, module in EntityFolder:GetDescendants() do
    if module.Name == name then
        require(module)  -- Runs your implementation code
    end
end

-- 4. Validates schema + methods
for name, class in shared.Entity do
    assert(class.Schema, "Missing schema for " .. name)
    assert(class.UpdateEntity, "Missing UpdateEntity method")
end
```

**Key point**: Registration is a **one-time compilation step**. After `RegisterComponents()` completes, `shared.Entity.Door` is ready to instantiate.
</details>

<details>
<summary>🎓 <b>Expert: Custom factory patterns</b></summary>

You can extend the factory loading behavior:

```lua
-- Custom loader for encrypted modules
Orchestrator:RegisterComponents({
    EntityFolder = storage.Entities,
    CustomLoader = function(modulePath)
        local encrypted = modulePath:GetAttribute("Encrypted")
        if encrypted then
            return DecryptAndRequire(modulePath)
        else
            return require(modulePath)
        end
    end
})
```

**Advanced pattern**: Load different implementations based on environment:
```lua
local impl = if RunService:IsStudio() 
    then require(Debug_NPC_AI)
    else require(Optimized_NPC_AI)
```
</details>

---

### Stage 2: Spawning

**What**: Creating runtime instances of entities and state machines.

#### Steps
1.  Server calls `Orchestrator.CreateEntity({ EntityClass = "Door", ... })`.
2.  An ID (GUID) is generated if not provided.
3.  The **Body** is born and mapped in `shared.FSM.Entities`.
4.  Server calls `Orchestrator.CreateStateMachine({ StateMachineClass = "DoorAI", ... })`.
5.  The **Brain** is born, linked to the Body, and mapped in `shared.FSM.StateMachines`.

<details>
<summary>🔰 <b>Beginner: Spawn order matters!</b></summary>

**Correct order**:
```lua
-- 1. Create the body first
local door = Orchestrator.CreateEntity({
    EntityClass = "Door",
    Instance = workspace.Door1
})

-- 2. Create the brain second (references the body)
local doorAI = Orchestrator.CreateStateMachine({
    StateMachineClass = "DoorAI",
    Entity = door  -- Link brain to body
})
```

**Why**: The FSM needs to know which entity it controls. Creating FSM first would require passing a nil entity.

**Exception**: Entities without FSMs (pure data objects like collectibles) don't need a brain.
</details>

<details>
<summary>💡 <b>Intermediate: GUID generation and custom IDs</b></summary>

By default, the framework generates GUIDs:

```lua
local entity = Orchestrator.CreateEntity({
    EntityClass = "NPC"
})
print(entity.Id)  -- "8f4e3a2b-1c9d-4e7f-a5b3-c6d8e9f0a1b2"
```

**Custom IDs for predictable lookups**:
```lua
local bossEntity = Orchestrator.CreateEntity({
    EntityClass = "Boss",
    Id = "WorldBoss_Dragon"  -- Custom stable ID
})

-- Later, anywhere in code:
local boss = Orchestrator.GetEntity("WorldBoss_Dragon")
```

**When to use custom IDs**:
- Singleton entities (world boss, game state)
- Saveable entities (player data keyed by UserId)
- Network sync (client requests entity by known ID)

**When to use GUIDs**:
- Throwaway entities (projectiles, particles)
- Pooled entities (NPCs spawned from template)
</details>

<details>
<summary>🎓 <b>Expert: Entity pooling for performance</b></summary>

Creating/destroying entities has GC overhead. Pooling reuses dead entities:

```lua
-- Setup pool
local ProjectilePool = {}

function SpawnProjectile(position)
    local entity = table.remove(ProjectilePool)
    
    if not entity then
        -- Pool exhausted, create new
        entity = Orchestrator.CreateEntity({
            EntityClass = "Projectile"
        })
    end
    
    -- Reset state
    entity.Position = position
    entity.Active = true
    entity:UpdateEntity()
    
    return entity
end

function DespawnProjectile(entity)
    entity.Active = false
    entity:UpdateEntity()
    table.insert(ProjectilePool, entity)  -- Return to pool
end
```

**Memory trade-off**: Pool size = memory usage. Tune based on typical concurrent projectile count.

**Framework support**: See [Orchestrator Entity Pooling](API-Orchestrator#entity-pooling) for built-in pooling utilities.
</details>

---

### Stage 3: Runtime Loop

**What**: Frame-by-frame execution of game logic.

#### Steps
1.  **RunService** fires a Heartbeat (60 FPS = every ~16ms).
2.  The **Scheduler** checks its budget.
3.  The **StateMachine** updates its `StateDuration` and runs `OnHeartbeat`.
4.  The **StateMachine** decides to open the door: `entity.IsOpen = true; entity:UpdateEntity()`.
5.  The **Entity** commits the change and fires a remote to all clients.
6.  **Clients** receive the change and run `entity:ApplyChanges()`, starting a local Door tween.

<details>
<summary>🔰 <b>Beginner: What happens every frame?</b></summary>

**Think of it like a game loop**:

```
Frame 1:
├─ RunService.Heartbeat fires
├─ Scheduler: "I have 4ms budget this frame"
├─ Scheduler runs 3 FSM updates (1ms each)
├─ FSM 1: NPC walks forward
├─ FSM 2: Door stays closed (no state change)
├─ FSM 3: Trap detects player, changes state to "Triggered"
│   └─ Trap entity: IsTriggered = true, UpdateEntity()
│       └─ Server → Client: "Trap 123 is now triggered"
├─ Budget exhausted (3ms used)
└─ 50 other FSMs wait until next frame

Frame 2:
├─ RunService.Heartbeat fires
├─ Scheduler continues with remaining FSMs...
```

**Key insight**: Not everything updates every frame. The Scheduler spreads work across multiple frames to maintain 60 FPS.
</details>

<details>
<summary>💡 <b>Intermediate: Network replication flow</b></summary>

When an entity changes on the server:

```lua
-- Server (frame 1)
entity.Health = 50
entity:UpdateEntity()
    ├─ Validates schema
    ├─ Buffers change: { Health = 50 }
    ├─ Fires RemoteEvent:FireAllClients("EntityUpdate", {
    │     Id = "npc-123",
    │     Changes = { Health = 50 }
    │  })
    └─ Saves to DataStore (if Persist = true)

-- Client (frame 1 or 2, depending on network latency)
-- Receives RemoteEvent
local entity = Orchestrator.GetEntity("npc-123")
entity:ApplyChanges({ Health = 50 })
    ├─ Updates local proxy: entity.Health = 50
    ├─ Triggers visual update: healthbar:SetValue(50)
    └─ Fires Signal: entity.Changed:Fire("Health", 50)
```

**Latency handling**: Clients may receive updates 1-3 frames late. Use interpolation for smooth visuals.
</details>

<details>
<summary>🎓 <b>Expert: Change delta optimization</b></summary>

The framework only sends **changed** properties, not full state:

```lua
-- Initial state
entity.Health = 100
entity.Mana = 50
entity.Level = 5

-- Update 1
entity.Health = 90
entity:UpdateEntity()
-- Network: { Health = 90 }  (not Mana or Level)

-- Update 2
entity.Level = 6
entity:UpdateEntity()
-- Network: { Level = 6 }  (not Health or Mana)
```

**Bandwidth saved**: For a 20-property entity, changing 1 property sends ~50 bytes instead of ~500 bytes.

**Edge case**: If you need full state sync (e.g., late-joining players), use:
```lua
entity:FullSync()  -- Sends all properties, not just changes
```
</details>

---

### Stage 4: Teardown

**What**: Graceful cleanup when entities/FSMs are destroyed.

#### Steps
1.  The machine reaches a `TerminalState` or is manually destroyed.
2.  `_Teardown()` runs, stopping all loops.
3.  `OnCleanup()` fires, allowing the developer to disconnect connections.
4.  The proxy is nullified to allow Garbage Collection (GC).

<details>
<summary>🔰 <b>Beginner: Why proper cleanup matters</b></summary>

**Without cleanup** (memory leak):
```lua
-- BAD
local npc = CreateNPC()
npc.Connection = npc.Touched:Connect(function() ... end)
npc:Destroy()
-- Connection still active! Memory leak!
```

**With framework cleanup**:
```lua
-- GOOD
local npc = Orchestrator.CreateEntity({ EntityClass = "NPC" })
npc.Connection = npc.Instance.Touched:Connect(function() ... end)

function NPCEntity:OnCleanup()
    self.Connection:Disconnect()  -- Automatically called on destroy
end

npc:Destroy()  -- Connection cleaned up properly
```

**Result**: No memory leaks, no ghost listeners.
</details>

<details>
<summary>💡 <b>Intermediate: Cleanup execution order</b></summary>

Destruction follows a specific order:

```lua
entity:Destroy()
    ├─ [1] Set entity.Active = false (prevents new operations)
    ├─ [2] Fire OnCleanup() (your custom cleanup logic)
    ├─ [3] Destroy linked FSM (if exists)
    │   └─ FSM:_Teardown()
    │       ├─ Stop all state loops
    │       └─ Fire FSM.OnCleanup()
    ├─ [4] Remove from Orchestrator lookup tables
    ├─ [5] Disconnect all internal signals
    ├─ [6] Nullify proxy metatable (prevents further access)
    └─ [7] Set to nil for GC

-- At this point, any remaining references are just nil
print(entity.Health)  -- Error: attempt to index nil
```

**Why this order**: FSM cleanup first ensures AI logic stops before data disappears.
</details>

<details>
<summary>🎓 <b>Expert: Preventing use-after-free</b></summary>

Lua doesn't have destructors, so the framework uses proxies to detect invalid access:

```lua
-- Internal implementation (simplified)
function Entity:Destroy()
    self._destroyed = true
    setmetatable(self, {
        __index = function()
            error("Attempt to access destroyed entity")
        end
    })
end
```

**Edge case**: External references
```lua
local myNPC = Orchestrator.GetEntity("npc-1")
local healthRef = myNPC.Health  -- 100

myNPC:Destroy()

print(healthRef)  -- Still 100 (copy of value)
print(myNPC.Health)  -- Error: destroyed entity
```

**Best practice**: Don't cache entity references. Always fetch fresh via `GetEntity()` and check `entity.Active` before use.
</details>

---

## 🏮 Summary Table

| Pillar | Focus | Location | Key Method |
| :--- | :--- | :--- | :--- |
| **Orchestrator** | Management | `shared.FSM.Orchestrator` | `RegisterComponents` |
| **StateMachine** | Decision | `shared.StateMachine.*` | `ChangeState` |
| **BaseEntity** | Body / Data | `shared.Entity.*` | `UpdateEntity` |
| **Scheduler** | Performance | `shared.FSM.Scheduler` | `Schedule` |

---

## 🎯 Decision Flowchart

Use this to determine which component handles what:

```mermaid
graph TD
    Start([I need to...]) --> Q1{Is it about data?}
    
    Q1 -- Yes --> Q2{Server or Client?}
    Q2 -- Server --> Entity[Use BaseEntity<br/>entity.Health = 100<br/>entity:UpdateEntity]
    Q2 -- Client --> ApplyChanges[Use ApplyChanges<br/>Visual updates only]
    
    Q1 -- No --> Q3{Is it logic/behavior?}
    Q3 -- Yes --> Q4{Multiple states?}
    Q4 -- Yes --> FSM[Use StateMachine<br/>fsm:ChangeState]
    Q4 -- No --> Simple[Use simple function/callback]
    
    Q3 -- No --> Q5{Is it expensive?}
    Q5 -- Yes --> Scheduler[Use Scheduler<br/>Spread across frames]
    Q5 -- No --> Direct[Run directly]
    
    style Entity fill:#4CAF50
    style FSM fill:#2196F3
    style Scheduler fill:#FF9800
    style ApplyChanges fill:#9C27B0
```

---

## 🚨 Common Pitfalls & Solutions

<details>
<summary>❌ <b>Pitfall 1: Mutating entities on the client</b></summary>

**Problem**:
```lua
-- Client script
local door = Orchestrator.GetEntity("door-1")
door.IsOpen = true  -- ❌ NO EFFECT! Server doesn't see this
door:UpdateEntity()
```

**Why it fails**: Only the server has authority over entity data. Client mutations are ignored.

**Solution**:
```lua
-- Client requests server to change
RemoteEvent:FireServer("OpenDoor", "door-1")

-- Server script
RemoteEvent.OnServerEvent:Connect(function(player, doorId)
    local door = Orchestrator.GetEntity(doorId)
    if CanPlayerOpenDoor(player, door) then
        door.IsOpen = true
        door:UpdateEntity()  -- ✅ Replicates to all clients
    end
end)
```
</details>

<details>
<summary>❌ <b>Pitfall 2: Forgetting to call UpdateEntity()</b></summary>

**Problem**:
```lua
entity.Health = 50
-- Forgot entity:UpdateEntity()
-- Change never replicates or saves!
```

**Why it fails**: Changes are buffered until explicitly committed.

**Solution**:
```lua
entity.Health = 50
entity:UpdateEntity()  -- ✅ Commits changes
```

**Auto-commit option** (advanced):
```lua
-- In entity implementation
function MyEntity:SetHealth(value)
    self.Health = value
    self:UpdateEntity()  -- Wrapped for convenience
end

-- Usage
entity:SetHealth(50)  -- Auto-commits
```
</details>

<details>
<summary>❌ <b>Pitfall 3: Creating circular FSM references</b></summary>

**Problem**:
```lua
-- PatrolFSM
self:AddSubMachine(CombatFSM)

-- CombatFSM
self:AddSubMachine(PatrolFSM)  -- ❌ CIRCULAR DEPENDENCY!
```

**Why it fails**: Stack overflow during initialization.

**Solution**: Use signals for communication instead
```lua
-- PatrolFSM
self:AddState("Patrol", function(fsm)
    if fsm:ReceiveMessage("EnterCombat") then
        fsm:ChangeState("Combat")  -- Same FSM, different state
    end
end)

-- External trigger
patrolFSM:Send("EnterCombat")
```
</details>

<details>
<summary>❌ <b>Pitfall 4: Blocking the scheduler</b></summary>

**Problem**:
```lua
Scheduler.Schedule(function()
    for i = 1, 1000000 do
        -- Heavy calculation
    end
end)
-- ❌ Blocks scheduler for 50ms, lags entire server!
```

**Why it fails**: Scheduler can't interrupt running tasks.

**Solution**: Yield periodically
```lua
Scheduler.Schedule(function()
    for i = 1, 1000000 do
        -- Heavy calculation
        
        if i % 1000 == 0 then
            coroutine.yield()  -- ✅ Let scheduler run other tasks
        end
    end
end)
```

**Better solution**: Break into smaller tasks
```lua
local BATCH_SIZE = 1000
for batch = 1, 1000 do
    Scheduler.Schedule(function()
        for i = 1, BATCH_SIZE do
            local index = (batch - 1) * BATCH_SIZE + i
            -- Heavy calculation
        end
    end)
end
```
</details>

---

## 📚 Next Steps

<details>
<summary>🔰 <b>Beginners: Recommended learning path</b></summary>

1. ✅ Complete [Quick Start](Quick-Start) tutorial
2. ✅ Read this Architecture page
3. 📖 Read [Registration Guide](Registration-Guide) to understand component setup
4. 🔨 Build a simple door with open/close states
5. 📖 Read [BaseEntity API](API-BaseEntity) and [BaseStateMachine API](API-BaseStateMachine)
6. 🔨 Build an NPC with patrol/chase states
7. 📖 Read [DataStoreHandler](API-DataStoreHandler) and [EntityPersistence](API-EntityPersistence)
8. 🔨 Add save/load to your NPC

**Time estimate**: 4-6 hours total
</details>

<details>
<summary>💡 <b>Intermediate: Expand your skills</b></summary>

You understand the basics. Now deepen your knowledge:

1. 📖 Study [BehaviorTree API](API-BehaviorTree) for complex AI
2. 🔨 Build a boss with multiple attack patterns
3. 📖 Study [Scheduler API](API-Scheduler) for performance optimization
4. 🔨 Optimize a game with 100+ concurrent NPCs
5. 📖 Study [Signal API](API-Signal) for event-driven architecture
6. 🔨 Build a quest system using signals

**Time estimate**: 8-12 hours total
</details>

<details>
<summary>🎓 <b>Expert: Master the framework</b></summary>

You're ready for advanced patterns:

1. 📖 Read all API documentation thoroughly
2. 📖 Review the [test suite](Tests) for edge case handling
3. 🔨 Contribute custom Factory loaders
4. 🔨 Build a framework extension (e.g., entity pooling, A* pathfinding)
5. 🔨 Optimize network traffic with custom serialization
6. 📖 Read the [source code](FSM) to understand internals

**Goal**: Become a framework contributor
</details>

---

> [!IMPORTANT]
> Always think in terms of **Authority**. Only the Server should mutate Entity schema data. The Client should only observe and execute visuals.

**Visual Reminder**:
```
Server: entity.Health = 100 → UpdateEntity() → Network → Client
                                                             ↓
Client:                                          ApplyChanges() → Animate health bar
```

---

## 🆘 Troubleshooting

### "Entity not found" error
**Cause**: Trying to access an entity before it's created or after it's destroyed.

**Solution**:
```lua
local entity = Orchestrator.GetEntity("npc-1")
if entity and entity.Active then
    -- Safe to use
else
    warn("Entity does not exist or is destroyed")
end
```

---

### "Attempt to modify read-only entity" on client
**Cause**: Trying to mutate entity data on the client.

**Solution**: Use RemoteEvents to request server changes. Only server should call `UpdateEntity()`.

---

### "Scheduler budget exceeded" warnings
**Cause**: Too many tasks scheduled with insufficient budget.

**Solution**:
1. Increase budget: `Settings.SchedulerBudget = 6`
2. Reduce task frequency (update AI every 2 frames instead of every frame)
3. Optimize task logic (cache expensive calculations)

---

### StateMachine stuck in one state
**Cause**: No transition logic or condition never met.

**Debug**:
```lua
-- Add logging
self:AddState("Patrol", function(fsm)
    print("Patrol state running, duration:", fsm.StateDuration)
    
    if someCondition then
        print("Transitioning to Chase")
        fsm:ChangeState("Chase")
    else
        print("Condition not met:", someCondition)
    end
end)
```

**Common fix**: Ensure transition conditions can actually become true.
