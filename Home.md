# Welcome to RBXStateMachine

**RBXStateMachine** is not just an FSM library; it is a full-stack architectural framework for Roblox. It is designed to solve the complexity of large-scale gameplay logic by enforcing a strict separation between **Decision Making** (The Brain), **Data Representation** (The Body), and **Execution Timing** (The Pulse).

---

## 🏛️ The Philosophy of Separation

Most Roblox projects suffer from "Mega-Scripts" where input, logic, visuals, and networking are all entangled. RBXStateMachine solves this through three core paradigms:

### 1. The Brain (BaseStateMachine)
The Brain handles **decisions**. It doesn't care how a door moves; it only care *that* it is opening. It transitions through states like `Idle`, `Opening`, `Open`, and `Closing`.
*   [Learn more about StateMachines →](API-BaseStateMachine)

### 2. The Body (BaseEntity)
The Body handles **mechanics**. It wraps a physical Roblox `Instance`. When the Brain says "Open", the Body executes the tween, plays the sound, and updates the schema.
*   [Learn more about Entities →](API-BaseEntity)

### 3. The Pulse (Scheduler)
The Pulse handles **performance**. In a game with 500 NPCs, running logic for every NPC every frame will cause lag. The Scheduler "slices" time, ensuring that only a small portion of logic runs per frame, keeping your FPS stable.
*   [Learn more about the Scheduler →](API-Scheduler)

---

## 🌟 Key Features

*   **⚡ Frame-Budgeted Execution**: Never drop a frame again. The Scheduler ensures your logic stays within a millisecond budget.
*   **🔗 Hierarchical FSM (HFSM)**: Nest complex states within states (e.g., a `Combat` state that contains `Melee` and `Ranged` sub-states).
*   **📡 Built-in Replication**: Mark a schema field as `Replicate = true`, and the framework handles the networking for you.
*   **💾 Infinite Persistence**: Save entity states to DataStores with one line of configuration.
*   **🌳 Functional Behavior Trees**: A lightweight, composable alternative for complex AI decision nodes.

---

## 🚦 How to Navigate the Docs

### 🔰 Beginner Path (New to framework or game architecture)

**Estimated time**: 4-6 hours

1.  **[Installation Guide](Getting-Started)**: Set up the folder structure and bootstrap code
2.  **[5-Minute Quick Start](Quick-Start)**: Build your first "Spinning Part" agent
3.  **[Registration Guide](Registration-Guide)**: Learn how to define entities and state machines
4.  **[Examples & Cookbook](Examples)**: Study the Door example and build your own
5.  **[BaseEntity API](API-BaseEntity)**: Understand entity data management
6.  **[BaseStateMachine API](API-BaseStateMachine)**: Understand state transitions
7.  **[Glossary](Glossary)**: Look up any unfamiliar terms

**Goal**: By the end, you should be able to create simple entities with basic state machines.

---

### 💡 Intermediate Path (Familiar with basics, ready for production)

**Estimated time**: 8-12 hours

1.  **[System Architecture](Architecture)**: Deep dive into the "4 Pillars" and runtime flow
2.  **[Replication Pipeline](Replication-Pipeline)**: Understand how state changes propagate to clients
3.  **[Hierarchical FSM](Hierarchical-FSM)**: Nest sub-machines for complex AI states
4.  **[EntityPersistence API](API-EntityPersistence)**: Add save/load to your entities
5.  **[Scheduler API](API-Scheduler)**: Optimize performance with frame budgeting
6.  **[Performance Tuning](Performance-Tuning)**: Frame budget tuning, profiling, and capacity planning
7.  **[Pooling Strategy](Pooling-Strategy)**: Recycle entities for high-frequency spawning
8.  **[BehaviorTree API](API-BehaviorTree)**: Build complex AI decision trees
9.  **Practice**: Build an NPC with patrol/chase/attack states and persistence
10. **[Signal API](API-Signal)**: Implement event-driven communication
11. **[Tests](Tests)**: Write tests for your custom components

**Goal**: Build production-ready NPCs and game systems with persistence and performance optimization.

---

### 🎓 Expert Path (Mastering the framework)

**Estimated time**: 15-20 hours

1.  **[API Reference](API-Reference)**: Complete API cheatsheet for daily use
2.  **[Settings & Configuration](API-Settings)**: Fine-tune framework behavior
3.  **[Types](API-Types)**: Full TypeScript-style type definitions for strict mode
4.  **[NetworkManager API](API-NetworkManager)**: Low-level RPC and EventBus wiring
5.  **[ActorPool API](API-ActorPool)**: Parallel task execution via Roblox Actors
6.  **[ServiceManager API](API-ServiceManager)**: Dev console, server sync data, and cross-service proxy
7.  **[Performance Tuning](Performance-Tuning)**: Advanced profiling, pool sizing, and scheduler tuning
8.  **Read the source code**: Study FSM folder structure for internals
9.  **[Testing](Tests)**: Study the test suite to understand edge cases
10. **[FAQ & Troubleshooting](FAQ)**: Deep dive into tricky edge cases
11. **Build extensions**: Custom factory loaders, pooling systems, A* integration
12. **Contribute**: Submit improvements to the framework

**Goal**: Become a framework expert and contributor.

---

### 📋 Quick Reference (For experienced users)

Jump directly to what you need:

| Need | Go To |
|------|-------|
| Method signatures | [API Reference](API-Reference) |
| Use case examples | [Examples & Cookbook](Examples) |
| Configuration options | [Settings](API-Settings) |
| Troubleshooting | [FAQ & Troubleshooting](FAQ) or [Debugging](Debugging) |
| Framework terminology | [Glossary](Glossary) |
| Migration guides | [Data Versioning & Migrations](Versioning) |
| Performance tuning | [Performance Tuning](Performance-Tuning) |
| Replication details | [Replication Pipeline](Replication-Pipeline) |
| Parallel work | [ActorPool API](API-ActorPool) |
| FSM nesting | [Hierarchical FSM](Hierarchical-FSM) |
| Entity pooling | [Pooling Strategy](Pooling-Strategy) |
| Network details | [NetworkManager API](API-NetworkManager) |
| Dev console | [ServiceManager API](API-ServiceManager) |
| Production checklist | [Production Readiness](Production-Readiness) |

---

> [!TIP]
> This framework is "Opinionated". It assumes you want a professional, server-authoritative structure. If you are building a simple hobby project, some of these concepts may feel like "over-engineering"—but for production-ready games, they are your best friend.

<details>
<summary>❓ <b>Should I use this framework for my project?</b></summary>

**✅ Use RBXStateMachine if**:
- Building a multiplayer game with server authority
- Need persistent player/entity data (save systems)
- Have complex AI or game state logic
- Working with a team (enforced patterns prevent spaghetti code)
- Performance is critical (100+ NPCs, large server populations)

**❌ Consider alternatives if**:
- Building a single-player showcase or art project
- Prototyping a quick game jam entry (< 1 week dev time)
- Only need simple if/else logic (no complex states)
- Team is unfamiliar with architectural patterns and unwilling to learn

**Middle ground**: Start with the framework for learning, then decide if it fits your project after completing the Quick Start.
</details>

---

## 🤝 Community & Support

RBXStateMachine is built for developers who care about **maintainability** and **performance**. If you find a bug or have a suggestion, please check the [Testing](Tests) page to see how we validate our code.
