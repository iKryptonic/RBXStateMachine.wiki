# System Architecture

RBXStateMachine follows a **Kernel-Subsystem** architecture. The **Orchestrator** acts as the kernel, managing all entities and state machines.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: BaseStateMachine ticking is driven by a centralized `RunService.Heartbeat` loop inside `BaseStateMachine` (not the Scheduler). The Scheduler is an additional, optional task runner.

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

1. **Centralized FSM ticking**: Instead of each NPC running `while true do wait()`, BaseStateMachine instances register into a shared `RunService.Heartbeat` connection
2. **Optional background scheduling**: The Scheduler can batch non-FSM background work under a frame budget (when started)
2. **Lazy Replication**: Entity changes are batched and sent once per frame, not per mutation
3. **Pooling**: The Orchestrator can pool inactive entities/FSMs for instant reuse
4. **GC Cooperation**: Centralized teardown ensures proper cleanup order, reducing garbage collection spikes

**Trade-off**: Slight indirection overhead (entity method calls route through a proxy). This is negligible compared to the benefits.
</details>

---

## 🖼️ The 4 Pillars

```mermaid
graph TD
    S[Scheduler] -- "Budgeted Background Tasks" --> BG[Background Work]
    O[Orchestrator] -- "Lifecycle" --> FSM
    O -- "Management" --> E[BaseEntity]
    FSM -- "Mutates" --> E
    E -- "Replicates" --> Clients((Clients))
```

### 1. Orchestrator (Kernel)
The single source of truth for component discovery and networking.

### 2. BaseStateMachine (Brain)
Pure logical控制器 (Controller). Deterministic and transition-safe.

### 3. BaseEntity (Body)
Authoritative schema-driven data proxy.

### 4. Scheduler (Pulse)
Fair-share task runner with frame-budgeting.

---

## 🔄 Runtime Flow
1.  **Bootstrapping**: Components are registered.
2.  **Spawning**: Orchestrator creates linked Brain + Body.
3.  **Update Loop**: BaseStateMachine runs a centralized Heartbeat loop for FSMs.
4.  **Networking**: Entity commits trigger automatic delta-replication.
5.  **Teardown**: ID-based cleanup ensures no memory leaks.
