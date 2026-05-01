# Getting Started

A practical bootstrap guide for the rewritten RBXStateMachine runtime.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects current `Orchestrator:RegisterComponents()` behavior and the lazy `Orchestrator:StartServiceManager()` workflow.

---

## 🎯 Overview

RBXStateMachine needs three things:
1. the framework module
2. entity modules
3. state machine modules

`Orchestrator:RegisterComponents()` still boots the runtime on both server and client. The big change is the dashboard workflow: **open it explicitly with `Orchestrator:StartServiceManager()` when you want it**.

---

## 🚀 Server bootstrap

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RBXStateMachine = ReplicatedStorage:WaitForChild("RBXStateMachine", 10)
assert(RBXStateMachine, "RBXStateMachine missing from ReplicatedStorage")

local FSM = require(RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

print("[Bootstrap] Server runtime ready")
```

What this does:
- initializes Logger / NetworkManager / Factory / Scheduler
- creates `shared.fsm`
- starts the global FSM heartbeat through Scheduler
- registers entity snapshot callbacks
- registers ServiceManager server snapshot handlers

---

## 🖥️ Client bootstrap

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local RBXStateMachine = ReplicatedStorage:WaitForChild("RBXStateMachine", 15)
assert(RBXStateMachine, "RBXStateMachine missing from ReplicatedStorage")

local FSM = require(RBXStateMachine)
FSM.Orchestrator:RegisterComponents()

if RunService:IsStudio() then
    FSM.Orchestrator:StartServiceManager()
end
```

What this does:
- initializes the client runtime
- pulls the initial entity snapshot from the server
- buffers early replication frames safely if they arrive before entity creation
- optionally opens the ServiceManager dashboard in Studio/dev workflows

---

## 📂 Folder layout

```text
ReplicatedStorage/
├── RBXStateMachine/
├── Entity/
└── StateMachine/
```

Factory scans matching folders during bootstrap and compiles registered definitions automatically.

---

## ✅ Verify the bootstrap

Useful signals that startup succeeded:
- `Initializing Orchestrator`
- `SetSharedVariables completed`
- `Scheduler started`
- `NetworkManager initialized`
- `Callbacks registered`
- `SyncEntitiesFromServer completed` (client)

If the dashboard is enabled and you call `StartServiceManager()`, the window should open and default to the `TASKS` view.

---

## 🧪 Development-only dashboard launch

The dashboard is now intentionally lazy:

```lua
local sm = FSM.Orchestrator:StartServiceManager()
sm.SwitchSubsystem("FSM")
sm.SetContextMode("server")
```

Use this in Studio, debug clients, or internal admin tools. Do not treat ServiceManager as production gameplay UI.

---

## 🔗 Next steps

- [Quick Start](Quick-Start)
- [API: Orchestrator](API-Orchestrator)
- [API: BaseStateMachine](API-BaseStateMachine)
- [Debugging](Debugging)
