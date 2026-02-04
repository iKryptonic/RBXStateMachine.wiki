# Getting Started

Setup the directory structure for your project.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Examples here reflect current `Orchestrator:RegisterComponents()` behavior.

---

## 📂 1. Structure
```text
ReplicatedStorage
├── Entity/
│   ├── EntityRegistry.luau
│   └── MyEntity.luau
└── StateMachine/
    ├── StateMachineRegistry.luau
    └── MyAI.luau
```

## 🚀 2. Bootstrapping

### Server
```lua
local FSM = require(ReplicatedStorage.RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

-- If you use the Scheduler for background work, start it explicitly:
-- shared.FSM.Scheduler:Start()
```

### Client
```lua
local FSM = require(ReplicatedStorage.RBXStateMachine)
FSM.Orchestrator:RegisterComponents()
-- Note: InitClientListeners is handled within RegisterComponents' internal call stack
```

> [!NOTE]
> On the server, `RegisterComponents()` already starts the ServiceManager remote API internally.
> `Orchestrator.StartServiceManagerAPI()` exists as a public wrapper mainly for tests/manual startup.

**Why clients need this**:
- Clients receive entity data from the server
- They need the same schemas to know how to handle the data
- `InitClientListeners()` sets up the replication pipeline

---

## 🏗️ 3. Workflow
1.  Define the **Registry** (Data Interface).
2.  Write the **Implementation** (Methods/Logic).
3.  The **Orchestrator** compiles them at runtime.

> [!NOTE]
> The built-in `Factory` expects these exact folders:
> - `ReplicatedStorage/Entity` with `EntityRegistry`
> - `ReplicatedStorage/StateMachine` with `StateMachineRegistry`
