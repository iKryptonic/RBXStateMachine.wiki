# Getting Started

A complete onboarding guide: project structure, bootstrap with error handling, folder decisions, verification, and next steps.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: Examples here reflect current `Orchestrator:RegisterComponents()` behavior, including internal Scheduler wiring, ServiceManager opt-out, and client pending-update buffering.

---

## 🎯 Overview

RBXStateMachine requires three things to run:

1. **The framework module** placed in `ReplicatedStorage` (or wherever your Rojo output lands).
2. **Entity modules** in `ReplicatedStorage/Entity/` — one `ModuleScript` per entity class.
3. **StateMachine modules** in `ReplicatedStorage/StateMachine/` — one `ModuleScript` per FSM class.

`Orchestrator:RegisterComponents()` auto-discovers both folders, requires every `ModuleScript` in them, and wires up networking. You call it once on the server and once on each client.

---

## 📂 1. Project Structure (Rojo)

A minimal `default.project.json` that maps the framework and your game scripts:

```json
{
  "name": "MyGame",
  "tree": {
    "$className": "DataModel",
    "ReplicatedStorage": {
      "$className": "ReplicatedStorage",
      "RBXStateMachine": {
        "$path": "FSM"
      },
      "Entity": {
        "$path": "src/shared/Entity"
      },
      "StateMachine": {
        "$path": "src/shared/StateMachine"
      },
      "Shared": {
        "$path": "src/shared"
      }
    },
    "ServerScriptService": {
      "$className": "ServerScriptService",
      "Server": {
        "$path": "src/server"
      }
    },
    "StarterPlayerScripts": {
      "$className": "StarterPlayerScripts",
      "Client": {
        "$path": "src/client"
      }
    }
  }
}
```

**On-disk layout:**

```
src/
├── shared/
│   ├── Entity/
│   │   ├── GuardEntity.luau
│   │   ├── DoorEntity.luau
│   │   └── ProjectileEntity.luau
│   └── StateMachine/
│       ├── GuardAI.luau
│       ├── DoorController.luau
│       └── ProjectileController.luau
├── server/
│   └── Bootstrap.server.luau
└── client/
    └── Bootstrap.client.luau
FSM/          ← RBXStateMachine source (this repo)
```

---

## 🚀 2. Bootstrapping with Error Handling

### Server Bootstrap (`Bootstrap.server.luau`)

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

-- Wait for the framework module to replicate (required in Rojo/live game workflows)
local RBXStateMachine = ReplicatedStorage:WaitForChild("RBXStateMachine", 10)
if not RBXStateMachine then
    error("[Bootstrap] RBXStateMachine not found in ReplicatedStorage after 10s. " ..
          "Check your Rojo project.json path for 'FSM'.")
end

local FSM = require(RBXStateMachine)

-- Confirm the framework loaded correctly
assert(FSM and FSM.Orchestrator, "[Bootstrap] FSM module is malformed — Orchestrator missing.")
assert(FSM.Factory,              "[Bootstrap] FSM module is malformed — Factory missing.")
assert(FSM.Scheduler,            "[Bootstrap] FSM module is malformed — Scheduler missing.")

-- Bootstrap: auto-discovers Entity/ and StateMachine/ folders
local ok, err = pcall(function()
    FSM.Orchestrator:RegisterComponents()
end)
if not ok then
    error("[Bootstrap] RegisterComponents failed: " .. tostring(err))
end

-- Confirmation: these lines should appear in the Output console
print("[Bootstrap] ✅ Orchestrator registered. shared.FSM =", shared.FSM)
print("[Bootstrap] ✅ Entities discovered:", #(function()
    local t = {}
    for k in pairs(FSM.Factory:GetAll("Entity")) do t[#t+1] = k end
    return t
end)())
print("[Bootstrap] ✅ StateMachines discovered:", #(function()
    local t = {}
    for k in pairs(FSM.Factory:GetAll("StateMachine")) do t[#t+1] = k end
    return t
end)())

-- Optional: start the Scheduler if you use scheduled background tasks
-- FSM.Scheduler:Start()
-- print("[Bootstrap] ✅ Scheduler started.")
```

### Client Bootstrap (`Bootstrap.client.luau`)

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

-- Wait for framework and entity folder to exist before requiring
local RBXStateMachine = ReplicatedStorage:WaitForChild("RBXStateMachine", 15)
if not RBXStateMachine then
    error("[Client Bootstrap] RBXStateMachine not found after 15s.")
end

-- Wait for Entity folder so Factory.CompileFolder has something to scan
ReplicatedStorage:WaitForChild("Entity", 10)
ReplicatedStorage:WaitForChild("StateMachine", 10)

local FSM = require(RBXStateMachine)

local ok, err = pcall(function()
    FSM.Orchestrator:RegisterComponents()
end)
if not ok then
    error("[Client Bootstrap] RegisterComponents failed: " .. tostring(err))
end

print("[Client Bootstrap] ✅ Client registered. Listening for entity replication.")

-- Optional: attach ServiceManager dev panel (disabled in Settings by default for production)
-- FSM.Orchestrator:AttachServiceManager()
```

> [!NOTE]
> On the server, `RegisterComponents()` starts the ServiceManager remote API internally (if `Settings.ServiceManager.Enabled = true`). On the client, it sets up `EntityUpdateEvent` and `EntityCommandEvent` listeners and pulls an initial entity snapshot from the server.

---

## 🗂️ 3. What Goes in What Folder

Use this decision tree when deciding where to put a new file:

```
Is this a data schema with Roblox Instance lifecycle?
├─ YES → Entity module in ReplicatedStorage/Entity/
│         (e.g., GuardEntity, DoorEntity, ProjectileEntity)
│         Must call BaseEntity.Extend({ Name, Schema, ... })
│
└─ NO → Is this a state-driven logic controller?
         ├─ YES → StateMachine module in ReplicatedStorage/StateMachine/
         │         (e.g., GuardAI, DoorController)
         │         Must call BaseStateMachine.Extend({ ... })
         │
         └─ NO → Is this a long-running background job (DataStore cleanup, round timer)?
                  ├─ YES → Service module in ServerScriptService/Services/
                  │         Schedule it with Scheduler:Schedule(...)
                  │
                  └─ NO → Plain game logic module in Shared/ or Server/ / Client/
                            (pathfinding helpers, round managers, UI controllers, etc.)
```

**Rule of thumb:**
- If it has a `Schema` with `Replicate` fields → Entity
- If it has `RegisterStates` / `ChangeState` → StateMachine
- If it runs on a timer but doesn't drive state → Scheduler task
- Everything else → game logic

---

## ✅ 4. Verification: Confirming Bootstrap Succeeded

After calling `RegisterComponents()`, check the Output console for these log lines:

| Log line | Source | Meaning |
| :--- | :--- | :--- |
| `Initializing Orchestrator` | Orchestrator | `Initialize()` started |
| `SetSharedVariables completed` | Orchestrator | `shared.FSM`, `shared.Entity`, `shared.StateMachine` populated |
| `Scheduler started` | Orchestrator | Heartbeat heaps connected (only if Scheduler present) |
| `NetworkManager initialized` | NetworkManager | 4 remotes created/found |
| `Registered orchestrator RemoteFunction listeners` | NetworkManager | Server request pipeline ready |
| `EntityUpdateEvent connected` | Orchestrator (client) | Client replication pipeline active |
| `[Bootstrap] ✅ Orchestrator registered` | Your bootstrap | `RegisterComponents()` returned without error |

**Checking `shared.FSM` shape in the console:**

```lua
-- Run this in the server console after bootstrap
print(shared.FSM)
-- Expected output: table with Orchestrator, Factory, Scheduler, Logger, ...

print(shared.Entity)
-- Expected: table of entity class definitions keyed by name e.g. { GuardEntity = {...}, DoorEntity = {...} }

print(shared.StateMachine)
-- Expected: table of FSM class definitions e.g. { GuardAI = {...} }
```

If `shared.FSM` is nil, `RegisterComponents()` either wasn't called or returned an error — check the Output for the error message from your `pcall` wrapper.

---

## ❓ 5. Common Bootstrap Failures

### Missing Entity or StateMachine Folder

**Symptom**: `Factory.CompileFolder` logs nothing; `Factory:GetAll("Entity")` returns `{}`.

**Cause**: The folder doesn't exist in `ReplicatedStorage` at bootstrap time.

**Fix**: Add `ReplicatedStorage:WaitForChild("Entity", 10)` before requiring the framework on the client. On the server in a live game, folders from `ReplicatedStorage` are available immediately if they were created in Studio.

---

### Scripts Not Yielding for `ReplicatedStorage:WaitForChild`

**Symptom**: Client bootstrap errors with `attempt to index nil with 'RBXStateMachine'`.

**Cause**: The client `LocalScript` ran before `ReplicatedStorage` finished replicating the framework module.

**Fix**: Always use `WaitForChild` with a timeout before `require()`. Never `require(ReplicatedStorage.RBXStateMachine)` directly on the client.

---

### Wrong `require` Path

**Symptom**: `module not found` or `attempt to call nil`.

**Cause**: The `$path` in `default.project.json` points to the wrong directory, or the framework module was manually placed at a different path.

**Fix**: Confirm `ReplicatedStorage:FindFirstChild("RBXStateMachine")` returns non-nil in the Explorer before running. Update your `default.project.json` to match.

---

### `RegisterComponents()` Called Twice

**Symptom**: Warning log `Orchestrator already initialized` on the second call.

**Cause**: Two scripts both bootstrap independently (common when moving from a single bootstrap script to a module pattern).

**Fix**: Gate behind a `shared.FSM` check or move bootstrap to a single `Script` / `LocalScript` that runs before everything else.

---

### `ServiceManager` Panel Not Appearing

**Symptom**: Client attaches but no dev panel shows.

**Cause**: `Settings.ServiceManager.Enabled = false` in `Settings.luau` (recommended for production).

**Fix**: Set `Enabled = true` in `FSM/Orchestrator/Core/Settings.luau` during development, and revert before shipping. Or call `FSM.Orchestrator:AttachServiceManager()` manually after bootstrap.

---

## 🤔 6. Decision: What Do I Actually Need?

| Feature | Needed if... | How to enable |
| :--- | :--- | :--- |
| **Scheduler** | You schedule background tasks (DataStore resets, round timers, async jobs) | Call `shared.FSM.Scheduler:Start()` after `RegisterComponents()` |
| **Persistence** | Entities must survive server restarts | Set `Settings.DataStore.PersistenceEnabled = true`; create entity with `Persistent = true` |
| **ServiceManager** | You want the dev panel (Entities, FSMs, Logs, Performance pages) during development | Set `Settings.ServiceManager.Enabled = true` (disable in production) |
| **ActorPool** | You have CPU-heavy parallel work to offload to Actors | Construct `ActorPool.new(workers)` manually; not wired automatically |
| **EventBus** | You need decoupled publish/subscribe between services | `Orchestrator.RegisterEventBus(name)` + `Orchestrator.FireEventBus(name, ...)` |

If you only need Entities and StateMachines for a basic game, you don't need the Scheduler, Persistence, or ServiceManager. They are all opt-in.

---

## 🔜 7. Next Steps

```
You are here: Getting Started
│
├─ Build your first agent → [Quick-Start](Quick-Start)
│   Simple "Spinning Part" entity + FSM in ~30 lines
│
├─ Learn entity/FSM definition patterns → [Registration Guide](Registration-Guide)
│   DefineSchema, Extend, AddState, TerminalStates
│
├─ See real-world examples → [Examples & Cookbook](Examples)
│   Doors, NPCs, projectile pooling, persistence
│
├─ Harden for production → [Production Readiness](Production-Readiness)
│   Security, capacity planning, graceful shutdown
│
└─ Understand internals → [Architecture](Architecture)
    Subsystem diagrams, lifecycle flows, memory model
```

---

## 🔗 See Also

- [Architecture](Architecture) — initialization order, subsystem diagrams, lifecycle flows
- [Quick-Start](Quick-Start) — 5-minute end-to-end walkthrough
- [Registration Guide](Registration-Guide) — `DefineSchema`, `Extend`, `AddState` in depth
- [Production Readiness](Production-Readiness) — pre-launch checklist, security
- [Best Practices](Best-Practices) — patterns and anti-patterns
- [Glossary](Glossary) — definitions for Entity, FSM, Orchestrator, Context, Schema
