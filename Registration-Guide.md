# Registration Guide

This guide details how to register and implement Entities and StateMachines. Because the framework uses a **Registry-Implementation Split**, following the naming and loading patterns is mandatory.

---

## 🚦 Phase 1: Registration (The Data Definition)

Registration tells the [Orchestrator](API-Orchestrator) **what** your component looks like. This usually lives in `EntityRegistry.luau` or `StateMachineRegistry.luau`.

### Entity Registry Structure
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
*   **Schema**: Every key you want to use on the entity must exist here.
*   **Replicate**: Broadcasts changes from Server → Client.
*   **Persist**: Saves changes to the DataStore via [EntityPersistence](API-EntityPersistence).

---

## 🛠️ Phase 2: Implementation (The Behavior)

Implementation defines **how** your component acts. It is a separate module that attaches methods to the class created in Phase 1.

### ⚠️ The Inheritance Assert
The most common error is requiring your implementation module before the Orchestrator has compiled it. Your implementation script **must** assert that its shared class exists.

```lua
-- DoorEntity.luau
assert(shared.Entity and shared.Entity.DoorEntity, "Orchestrator:RegisterComponents must run before this module is required!")
local DoorEntity = shared.Entity.DoorEntity

-- Attach your methods here
function DoorEntity:ApplyChanges(changes) ... end
```

---

## 🔄 Supported Registration Modes

You can mix and match these three modes depending on your needs:

### 1. Unified Registration (Recommended)
Put all your definitions in a single `EntityRegistry.luau` in the root of your `Entity` folder. 
*   **Pro**: Single source of truth.
*   **Con**: Registry file can get large in massive projects.

### 2. Implementation-Side Extension
You can call `BaseEntity.Extend` or `BaseStateMachine.Extend` directly and pass that result to the creator.
*   **Pro**: No registry files needed.
*   **Con**: You lose automatic class mapping in `shared.Entity`.

### 3. Folder Scanning (Manual)
You can manually point the Orchestrator to custom folders for registration.

---

## 🏢 Practical Example: A Combat NPC

This shows a complete workflow for a complex agent.

### 1. The Body (Entity)
Defines the NPC's stats.
```lua
-- NPCRegistry.luau
return {
    CombatNPC = {
        Name = "CombatNPC",
        Schema = {
            Health = { Type = "number", Replicate = true },
            Stance = { Type = "string", Replicate = true }
        }
    }
}
```

### 2. The Brain (StateMachine)
Defines the NPC's logic loop.
```lua
-- NPCJob.luau
local NPCJob = shared.StateMachine.NPCJob

function NPCJob:RegisterStates()
    self:AddState("Patrol", function(fsm)
        fsm.Entity.Stance = "Relaxed"
        fsm.Entity:UpdateEntity()
        -- Move logic here
    end)
    
    self:AddState("Attack", function(fsm)
        fsm.Entity.Stance = "Aggressive"
        fsm.Entity:UpdateEntity()
        -- Attack logic here
    end)
end
```

---

## ⚠️ Important Pitfalls

### 1. The "Invisible" Property
If you write `entity.MySecret = 10` but `MySecret` isn't in the schema, it will work in pure Lua, but it will **never replicate** and it will **never save**. Worse, if you try to use it in `ApplyChanges`, it might be `nil` on the client because it wasn't valid.

### 2. Requiring outside the Factory
Do not `require()` your implementation modules from your main bootstrap script. Let the **Orchestrator** handle it via `RegisterComponents()`. If you require them manually, the `assert` at the top will likely fail.

### 3. Method Naming
Do not name your methods the same as your schema fields. 
*   **Bad**: Schema field `Health` and method `:Health()`.
*   **Good**: Schema field `Health` and method `:UpdateVisualHealth()`.
