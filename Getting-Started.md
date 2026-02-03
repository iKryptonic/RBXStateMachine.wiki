# Getting Started

Setting up RBXStateMachine correctly is the most important step. Because the framework uses a **Factory Pattern**, it relies on a specific folder hierarchy to "discover" your code.

---

## 📂 1. Directory Structure

You must create these folders in `ReplicatedStorage`. The names must be exact for the automatic registration to work.

```text
ReplicatedStorage
└── FSM_Components (or any folder)
    ├── Entity
    │   ├── EntityRegistry.luau      <-- Data Definitions
    │   └── DoorEntity.luau          <-- Behavior Implementation
    └── StateMachine
        ├── StateMachineRegistry.luau <-- Logic Definitions
        └── DoorAI.luau               <-- State Implementation
```

---

## 🚀 2. The Bootstrapping Script

You need a script on both the **Server** and **Client** to initialize the framework.

### Server Bootstrap (`ServerScriptService/InitializeFSM.server.luau`)
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- 1. Configuration (Optional)
FSM.Settings.FrameBudget = 0.005 -- 5ms budget for server logic

-- 2. Registration
-- This scans the folders defined in your Registry modules
FSM.Orchestrator:RegisterComponents()

-- 3. Public API
-- Starts the networking layer so clients can see entities
FSM.Orchestrator:StartServiceManagerAPI()

print("✅ FSM Framework Initialized on Server")
```

### Client Bootstrap (`StarterPlayerScripts/ClientFSM.client.luau`)
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.Packages.RBXStateMachine)

-- Clients MUST register components to know how to build entity proxies
FSM.Orchestrator:RegisterComponents()

-- Connects listeners for replication
FSM.Orchestrator:InitClientListeners()

print("✅ FSM Framework Initialized on Client")
```

---

## 🏗️ 3. Understanding the "Factory + Registry" Workflow

The framework separates your code into two files per component. This might seem like more work, but it ensures your data definitions are clean and your logic is modular.

### The Registry (The Contract)
This is a standard Lua table returned by a module. It defines **what** exists.
- **Entities**: Definies names, schemas (properties), replication rules, and persistence.
- **StateMachines**: Defines names, valid states, priority, and default context.

### The Implementation (The Action)
This is where you write your methods (`ApplyChanges`, `RegisterStates`, etc.).
- The Factory **compiles** the Registry first.
- It then **requires** your Implementation module.
- Your module attaches its functions to the compiled class table.

> [!WARNING]
> **Circular Dependencies**: Never `require` an implementation module from another implementation module at the top level. Use `shared.Entity.*` inside your functions instead.

---

## 🛠️ Next Steps

Ready to build something?
- Check out the **[Quick Start Guide](Quick-Start)** to build a spinning part in under 5 minutes.
- Learn about **[Mastering Entities](API-BaseEntity)** to understand how to sync data to players.
