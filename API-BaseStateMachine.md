
# API: BaseStateMachine

The **BaseStateMachine** is the abstract foundation for all logic controllers. It manages time, priority-based updates, and transition safety.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Factory/BaseStateMachine.luau`.

---

## 🏗️ Creation & Registration

### `Extend(extensionParams)`
*   **Summary**: Factory method to create a new FSM class.
*   **Parameters**:
    *   `definition` (table): A table containing methods and optional defaults (e.g. `RegisterStates`, `TerminalStates`, etc.).

> [!NOTE]
> Instances are created via `StateMachineClass.new({ Id, Name, ValidStates?, TerminalStates?, Context?, Priority? })`.

### `RegisterStates()`
*   **Summary**: **Mandatory override**. Subclasses use this to call `AddState` for every behavior in their machine.

> [!NOTE]
> The runtime tick loop for state machines is **not** the Scheduler.
> BaseStateMachine uses a centralized `RunService.Heartbeat` connection shared by all active FSM instances.

---

## 🔧 Logic & Transitions

### `AddState(name, state, validOutcomes?)`
*   **Parameters**:
    *   `name` (string): Unique ID for the state.
    *   `state` (function | StateObject): The behavior.
    *   `validOutcomes` (table?): Optional list of allowed "Next" states.

### `AddSubMachine(name, subMachineClass, config)`
*   **Summary**: Adds a hierarchical child machine.
*   **Parameters**:
    *   `name` (string)
    *   `subMachineClass` (class)
    *   `config`: `{ InitialState, Transitions: { OnCompleted, OnFailed, OnCancelled }, StoreReference? }`

### `Start(startParams)`
*   **Parameters**: `startParams: { State: string, Args: array? }`

#### ✅ Best Use Cases
*   **Complex State Logic**: Using StateObjects with full lifecycle hooks for AI behaviors.
*   **Transition Validation**: Using `validOutcomes` to enforce state machine diagrams and prevent logic errors.
*   **Modular Behaviors**: Creating reusable state definitions across multiple FSMs.
*   **Automatic Transitions**: Defining condition-based transitions within StateObjects.

#### 💡 Suggested Use Cases
*   **Simple States**: Using function states for one-shot logic like "Initialize" or "Cleanup".
*   **Debugging**: Adding temporary diagnostic states during development.
*   **Dynamic State Registration**: Adding states conditionally based on entity configuration.

#### ❌ Poor Use Cases
*   **Runtime State Modification**: Trying to change state logic after the machine has started.
*   **Circular Dependencies**: Creating states that depend on each other without proper exit conditions.
*   **Duplicate Names**: Registering multiple states with the same name (overwrites silently).
*   **Empty States**: Adding states with no logic or transitions (dead ends in the FSM).

### `ChangeState(params)`
*   **Shortcut**: `fsm.State = "NewName"`.
*   **Parameters**: `params: { Name: string, Args: array? }`.

#### ✅ Best Use Cases
*   **Conditional Transitions**: Changing states based on game logic (e.g., health reaching zero).
*   **Event-Driven Changes**: Responding to player input, collisions, or triggers.
*   **Timed Transitions**: Using with `WaitSpan` for delayed state changes.
*   **External Control**: Other systems triggering state changes (e.g., quest system changing NPC behavior).

#### 💡 Suggested Use Cases
*   **Animation Sync**: Transitioning states to match animation events.
*   **Interrupt Handling**: Forcing state changes on important events (e.g., player death).
*   **Behavior Trees**: Integrating with BehaviorTree SetState nodes.

#### ❌ Poor Use Cases
*   **Every Frame**: Constantly changing states without settling (causes thrashing).
*   **Within OnEnter**: Immediately changing state inside a state's OnEnter (skips state logic).
*   **Invalid States**: Transitioning to non-existent states (will error if validOutcomes is set).
*   **Ignoring WaitSpan semantics**: Calling `ChangeState` repeatedly while using `WaitSpan` can cancel previously delayed transitions.

---

## 🏁 Completion & Teardown

### `Finish() / Fail(reason) / Cancel()`
*   **Summary**: Terminates the machine and fires the corresponding [Signal](API-Signal).

### `Manage(object) / Destroy()`
*   **Summary**: Standard [Cleanup API](API-BaseEntity#cleanup--management).

---

## ⏳ Internal Mechanics: `WaitSpan`

### `fsm.WaitSpan = seconds`
*   When set, the next `ChangeState` call will be **deferred** for the specified time.
*   **Parameter**: `seconds` (number).

#### Actual behavior details
*   `WaitSpan` is consumed and reset to `0` as soon as the delayed transition is scheduled.
*   A later `ChangeState` call increments an internal transition token; this invalidates previously delayed transitions.

### ✅ Best Use Cases
*   **Complex AI**: Breaking down intricate NPC behavior into manageable sub-systems (e.g., Combat, Patrol, Flee as separate machines).
*   **Modular Logic**: Reusing behavior controllers across different parent FSMs.
*   **Deep State Hierarchies**: Creating multi-level decision trees (e.g., Game → Combat → Melee → ComboAttack).
*   **Context Isolation**: Keeping child machine state separate while sharing data through context.

### 💡 Suggested Use Cases
*   **Vehicle Systems**: Separate machines for driving, shooting, and special abilities.
*   **Boss Phases**: Each phase as a sub-machine with distinct behavior patterns.
*   **Quest Steps**: Multi-step quests where each step is a sub-machine.

### ❌ Poor Use Cases
*   **Simple Linear Logic**: Using sub-machines for straightforward state sequences (adds unnecessary complexity).
*   **Circular Sub-Machines**: Creating parent-child loops (A contains B, B contains A).
*   **Over-Nesting**: Going more than 3-4 levels deep (becomes hard to debug and maintain).
*   **No Shared Context**: Using sub-machines when parent and child need completely separate data (should be independent FSMs).

---

## 📋 Full Method Inventory

| Method | Role |
| :--- | :--- |
| `Log(params)` | Logging. |
| `_Update(dt)` | Internal Heartbeat step (centralized loop). |
| `__index` | Context shadowing logic. |

---

## 🧼 Legacy state function “cleanup” return

If you use a function state (legacy style) and it returns a function, BaseStateMachine executes that returned function **immediately** (best-effort) only if the state did not transition during the state function’s execution. It is not stored and executed later on exit.

> [!TIP]
> **Context Shadowing**: You can access variables in `fsm.Context` directly via `fsm.Variable`. The framework checks Context automatically if the key isn't a method or built-in field.
