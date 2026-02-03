# System Architecture

RBXStateMachine follows a **Kernel-Subsystem** architecture. The **Orchestrator** acts as the kernel, managing the lifecycle of all entities and controllers.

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
The Orchestrator is a singleton that lives in `shared.FSM.Orchestrator`. It is responsible for:
*   **Compilation**: Turning your "Registries" (simple data tables) into "Classes" (functional Lua objects).
*   **Discovery**: Finding entities by ID (`GetEntity("NPCPotato")`).
*   **Networking**: Bridging the gap between Server and Client via a single `RemoteEvent`.
*   **Lifecycle**: Ensuring that when an NPC dies, its "Brain" (FSM) is also cleaned up.

### 2. BaseStateMachine (The Brain)
The StateMachine is a **Logical Controller**. It does not have a CFrames or a Mesh; it has **States**.
*   **Determinism**: Only one state is active at a time.
*   **Events**: Fires signals like `Completed` or `Failed`.
*   **Hierarchy**: Can run "Sub-FSMs" for deep AI trees.

### 3. BaseEntity (The Body)
The Entity is a **Data Wrapper** for a physical object.
*   **Schema Enforcement**: You cannot set a property that isn't defined in the registry. This prevents typos like `entity.Healht = 100`.
*   **Transactional**: Updates are "staged" and then "committed" via `UpdateEntity()`.
*   **Automatic Cleanups**: If the Roblox Part is destroyed, the Entity proxy automatically self-destructs.

### 4. Scheduler (The Pulse)
The Scheduler is a **Fair-Share Task Runner**.
*   **Frame Slicing**: If you have 100 tasks, but only a 2ms budget, it will run as many as possible and defer the rest to the next frame.
*   **Aging**: It prevents "starvation" by increasing the priority of tasks that have been waiting.

---

## 🔄 The Runtime Flow

This is what happens from start to stop:

### Stage 1: Bootstrapping
1.  Developer calls `Orchestrator:RegisterComponents()`.
2.  The **Factory** scans your project folders.
3.  It finds a registry entry (e.g., `DoorEntity`) and creates a class.
4.  It finds an implementation module and attaches behaviors (methods).

### Stage 2: Spawning
1.  Server calls `Orchestrator.CreateEntity({ EntityClass = "Door", ... })`.
2.  An ID (GUID) is generated if not provided.
3.  The **Body** is born and mapped in `shared.FSM.Entities`.
4.  Server calls `Orchestrator.CreateStateMachine({ StateMachineClass = "DoorAI", ... })`.
5.  The **Brain** is born, linked to the Body, and mapped in `shared.FSM.StateMachines`.

### Stage 3: Runtime Loop
1.  **RunService** fires a Heartbeat.
2.  The **Scheduler** checks its budget.
3.  The **StateMachine** updates its `StateDuration` and runs `OnHeartbeat`.
4.  The **StateMachine** decides to open the door: `entity.IsOpen = true; entity:UpdateEntity()`.
5.  The **Entity** commits the change and fires a remote to all clients.
6.  **Clients** receive the change and run `entity:ApplyChanges()`, starting a local Door tween.

### Stage 4: Teardown
1.  The machine reaches a `TerminalState` or is manually destroyed.
2.  `_Teardown()` runs, stopping all loops.
3.  `OnCleanup()` fires, allowing the developer to disconnect connections.
4.  The proxy is nullified to allow Garbage Collection (GC).

---

## 🏮 Summary Table

| Pillar | Focus | Location | Key Method |
| :--- | :--- | :--- | :--- |
| **Orchestrator** | Management | `shared.FSM.Orchestrator` | `RegisterComponents` |
| **StateMachine** | Decision | `shared.StateMachine.*` | `ChangeState` |
| **BaseEntity** | Body / Data | `shared.Entity.*` | `UpdateEntity` |
| **Scheduler** | Performance | `shared.FSM.Scheduler` | `Schedule` |

> [!IMPORTANT]
> Always think in terms of **Authority**. Only the Server should mutate Entity schema data. The Client should only observe and execute visuals.
