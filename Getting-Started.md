# Getting Started

This guide walks you through setting up RBXStateMachine from scratch. By the end, you'll have a working framework ready to build entity-based gameplay systems.

---

## 📦 Prerequisites

Before starting, ensure you have:
- **Roblox Studio** installed
- **Basic Lua knowledge** (variables, functions, tables)
- **A Roblox project** (new or existing)

**Estimated Setup Time**: 10-15 minutes

---

## 📂 Step 1: Install the Framework

1. Download or clone the RBXStateMachine repository
2. Copy the framework files into your project's `ReplicatedStorage`
3. Ensure the framework is accessible via `ReplicatedStorage.Packages.RBXStateMachine` or your preferred location

**Recommended Structure**:
```text
ReplicatedStorage/
├── Packages/
│   └── RBXStateMachine/         <-- Framework files go here
└── (your other folders)
```

---

## 📂 Step 2: Create Folder Structure

The framework uses a **Factory Pattern** that automatically discovers your code. Create this exact folder structure in `ReplicatedStorage`:

```text
ReplicatedStorage/
├── Packages/
│   └── RBXStateMachine/         <-- Framework files
└── FSM_Components/               <-- Your game code
    ├── Entity/
    │   ├── EntityRegistry.luau           <-- REGISTRY: Define entity schemas
    │   └── [YourEntity].luau            <-- IMPLEMENTATION: Entity behaviors
    └── StateMachine/
        ├── StateMachineRegistry.luau     <-- REGISTRY: Define state machines
        └── [YourStateMachine].luau       <-- IMPLEMENTATION: State logic
```

> [!NOTE]
> **Folder names must be exact**: `Entity` and `StateMachine` are required names. The framework scans for these specific folders.

---

## 🚀 Step 3: Bootstrap on Server

Create a server script to initialize the framework.

**Location**: `ServerScriptService/InitFSM.server.luau`

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

print("[FSM] Starting server initialization...")

-- STEP 1: Configure Framework (Optional but recommended)
FSM.Settings.Scheduler.FrameBudget = 0.004  -- 4ms per frame for AI logic
FSM.Settings.FSMSettings.Debug = true        -- Enable debug logs during development
FSM.Settings.DataStore.KeyPrefix = "Dev_"   -- Separate dev from production data

-- STEP 2: Register All Components
-- This scans Entity/ and StateMachine/ folders and compiles your registries
FSM.Orchestrator:RegisterComponents()
print("[FSM] Components registered")

-- STEP 3: Start Networking Layer
-- This creates RemoteEvents and enables client-server communication
FSM.Orchestrator:StartServiceManagerAPI()
print("[FSM] Service Manager API started")

-- STEP 4: Verify Setup (Optional - useful for debugging)
print("[FSM] Available Entities:", table.concat(Object.keys(shared.Entity or {}), ", "))
print("[FSM] Available StateMachines:", table.concat(Object.keys(shared.StateMachine or {}), ", "))

print("✅ [FSM] Server initialization complete")
```

**What each step does**:
- **Step 1**: Customizes framework behavior (frame budget, logging, data isolation)
- **Step 2**: Discovers and compiles your Entity and StateMachine definitions
- **Step 3**: Sets up networking so clients can receive entity updates
- **Step 4**: Confirms everything loaded correctly

---

## 💻 Step 4: Bootstrap on Client

Create a client script to receive entity updates from the server.

**Location**: `StarterPlayer/StarterPlayerScripts/InitFSM.client.luau`

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

print("[FSM Client] Starting initialization...")

-- STEP 1: Register Components (clients need entity schemas too)
FSM.Orchestrator:RegisterComponents()
print("[FSM Client] Components registered")

-- STEP 2: Connect to Server Updates
-- This listens for entity changes from the server
FSM.Orchestrator:InitClientListeners()
print("[FSM Client] Listening for entity updates")

print("✅ [FSM Client] Initialization complete")
```

**Why clients need this**:
- Clients receive entity data from the server
- They need the same schemas to know how to handle the data
- `InitClientListeners()` sets up the replication pipeline

---

## 🏗️ Step 5: Understanding Registries vs Implementations

The framework uses a two-file pattern for each component. This separation keeps data definitions clean and logic modular.

### 📋 The Registry File (The Contract)

**Purpose**: Defines WHAT exists and its structure.

**Example**: `Entity/EntityRegistry.luau`
```lua
return {
    -- Define a Door entity
    DoorEntity = {
        Schema = {
            IsOpen = { 
                Type = "boolean", 
                Replicate = true,   -- Server → Client sync
                Persist = false     -- Don't save to DataStore
            },
            IsLocked = { 
                Type = "boolean", 
                Replicate = true, 
                Persist = true      -- Save to DataStore
            },
            Position = {
                Type = "Vector3",
                Replicate = true,
                Persist = false
            }
        }
    }
}
```

**Key Points**:
- **Type**: Lua type (string, number, boolean, table, Vector3, etc.)
- **Replicate**: If `true`, changes sync to all clients automatically
- **Persist**: If `true`, field is saved to DataStore

### 🎮 The Implementation File (The Behavior)

**Purpose**: Defines HOW the entity behaves.

**Example**: `Entity/DoorEntity.luau`
```lua
-- Wait for registry compilation
assert(shared.Entity and shared.Entity.DoorEntity, 
    "Registry must be compiled first! Did you call RegisterComponents()?")

local DoorEntity = shared.Entity.DoorEntity
local RunService = game:GetService("RunService")

-- Called when entity properties change
function DoorEntity:ApplyChanges(changes)
    if RunService:IsClient() then
        -- CLIENT ONLY: Update visuals
        if changes.IsOpen then
            if self.IsOpen then
                -- Play open animation
                self.Instance:SetAttribute("State", "Open")
            else
                -- Play close animation
                self.Instance:SetAttribute("State", "Closed")
            end
        end
    else
        -- SERVER ONLY: Update game logic
        if changes.IsLocked then
            print("Door locked status changed:", self.IsLocked)
        end
    end
end

return DoorEntity
```

**Key Points**:
- **assert()**: Ensures registry was compiled before this module loads
- **ApplyChanges()**: Automatically called when properties change
- **RunService checks**: Separate client visuals from server logic

---

## 🧪 Step 6: Test Your Setup

Create a simple test entity to verify everything works.

### 1. Define a Test Entity

**File**: `Entity/EntityRegistry.luau`
```lua
return {
    TestEntity = {
        Schema = {
            Message = { Type = "string", Replicate = true, Persist = false }
        }
    }
}
```

### 2. Implement Test Behavior

**File**: `Entity/TestEntity.luau`
```lua
assert(shared.Entity and shared.Entity.TestEntity, "Registry not compiled!")

local TestEntity = shared.Entity.TestEntity

function TestEntity:ApplyChanges(changes)
    if changes.Message then
        print("[TestEntity] Message changed to:", self.Message)
    end
end

return TestEntity
```

### 3. Create and Test

Add to your server bootstrap script:
```lua
-- After RegisterComponents()
local testEntity = FSM.Orchestrator.CreateEntity({
    EntityClass = "TestEntity",
    EntityId = "Test_1"
})

testEntity.Message = "Hello, World!"
testEntity:UpdateEntity()  -- Commits the change

print("Test entity created successfully!")
```

If you see `[TestEntity] Message changed to: Hello, World!` in the output, everything works! 🎉

---

## ⚠️ Common Setup Issues

### Issue: "Registry not compiled!" error
**Cause**: Trying to load implementation before `RegisterComponents()` runs.
**Fix**: Ensure your bootstrap script calls `RegisterComponents()` before any other code runs.

### Issue: Entities not replicating to clients
**Cause**: Forgot to call `StartServiceManagerAPI()` on server or `InitClientListeners()` on client.
**Fix**: Check both bootstrap scripts include these calls.

### Issue: "Folder not found" error during registration
**Cause**: Folder structure doesn't match required names.
**Fix**: Ensure folders are named exactly `Entity` and `StateMachine` (case-sensitive).

---

## 🛠️ Next Steps

Now that your framework is set up:

1. **[Build Your First Agent](Quick-Start)** - Create a spinning part in 5 minutes
2. **[Understand the Architecture](Architecture)** - Learn how the 4 Pillars work together
3. **[Master Entities](API-BaseEntity)** - Deep dive into entity schemas and replication
4. **[Master State Machines](API-BaseStateMachine)** - Build complex AI behaviors

> [!TIP]
> **Development vs Production**: Keep `Debug = true` during development for helpful logs. Set `Debug = false` in production for better performance.
