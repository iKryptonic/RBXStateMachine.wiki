# Getting Started

Setup the directory structure for your project.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Examples here reflect current `Orchestrator:RegisterComponents()` behavior.

---

## 📂 1. Structure
```text
ReplicatedStorage
├── Entity/
│   └── MyEntity.luau
└── StateMachine/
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
1.  Define your **Entity / StateMachine module** (schema + behavior in a single ModuleScript).
2.  Place it in the appropriate folder (`ReplicatedStorage/Entity/` or `ReplicatedStorage/StateMachine/`).
3.  The **Orchestrator** auto-discovers and compiles them at runtime.

> [!NOTE]
> The built-in `Factory` auto-discovers all ModuleScripts in:
> - `ReplicatedStorage/Entity/`
> - `ReplicatedStorage/StateMachine/`
> No separate registry file is required.

---

## 🔜 Next Steps

- **[5-Minute Quick Start](Quick-Start)**: Build your first "Spinning Part" agent with step-by-step code.
- **[Registration Guide](Registration-Guide)**: Learn the full entity/FSM definition patterns in depth.
- **[Examples & Cookbook](Examples)**: Complete real-world patterns (doors, NPCs, persistence).
- **[Glossary](Glossary)**: Look up any unfamiliar framework terms.
