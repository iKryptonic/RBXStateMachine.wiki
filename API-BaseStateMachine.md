
# API: BaseStateMachine

The **BaseStateMachine** is the abstract foundation for all logic controllers. It manages time, priority-based updates, and transition safety.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Factory/BaseStateMachine.luau`.

---

## 🏗️ Creation & Registration

### `Extend(extensionParams)`
*   **Summary**: Factory method to create a new FSM class.
*   **Parameters**:
    *   `extensionParams.className` (string): Display name for FSM instances.
    *   `extensionParams.validStates` ({string}?): Optional list of allowed state names. If provided, `AddState` and `ChangeState` validate against this list.
    *   `extensionParams.terminalStates` ({string}?): Optional list of auto-finishing states. When the FSM enters one of these states, it auto-terminates (see [Terminal States](#terminal-states) below).
    *   `extensionParams.InitialState` (string?): Default starting state if none is provided to `Start()`. Falls back to the first entry in `validStates`.
    *   `extensionParams.context` ({[any]: any}?): Default context values.
    *   `extensionParams.Priority` (number?): Update frequency. Defaults to `Priorities.Render` (1).

### Priority Levels

The `Priority` field controls how often the FSM's `_Update` is called relative to frames:

| Constant | Value | Frequency |
| :--- | :--- | :--- |
| `Priorities.Render` | `1` | Every frame |
| `Priorities.High` | `2` | Every 2 frames |
| `Priorities.Medium` | `5` | Every 5 frames |
| `Priorities.Low` | `10` | Every 10 frames |
| `Priorities.Background` | `30` | Every ~30 frames (~0.5s at 60fps) |

Access via `BaseStateMachine.Priorities` or `shared.fsm.Factory.BaseModules.BaseStateMachine.Priorities`.

When a machine's `Priority > 1`, delta time is **accumulated** across skipped frames: the `dt` passed to `_Update` / `OnHeartbeat` reflects the total elapsed time since the last execution, not just the current frame's delta. Each machine also gets a random `_offset` so that machines with the same priority don't all execute on the same frame.

> [!NOTE]
> Instances are created via `StateMachineClass.new({ Id, Name, ValidStates?, TerminalStates?, InitialState?, Context?, Priority? })`.

### `RegisterStates()`
*   **Summary**: **Mandatory override**. Subclasses use this to call `AddState` for every behavior in their machine.

> [!NOTE]
> When `RegisterComponents()` is called, the internal heartbeat loop is **disabled** and replaced by a Scheduler task (`"GlobalStateMachineHeartbeat"`). This means all FSM updates go through the Scheduler's frame budget system.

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

### `Start(startParams?)`
*   **Parameters**: `startParams: { State: string?, Args: array? }?`
*   If `State` is omitted, uses `InitialState` from the class definition. If neither is provided, logs an error and does not start.
*   If the machine is already active, `Start()` is a no-op.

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

> [!NOTE]
> **Reentrance-safe**: If `ChangeState` is called during a transition (e.g., from an `OnEnter` callback or `StateChanged` listener), the request is queued in `_pendingTransitions` and replayed after the current transition completes. This prevents `_transitionId` / `WaitSpan` corruption and racing `OnEnter` bodies.

#### Transition Behavior Details

*   **`OnLeave` error protection**: `OnLeave` is wrapped in `xpcall` during both `ChangeState` and `_Teardown`. A throwing `OnLeave` logs a warning but does **not** abort the transition.
*   **`OnLeave` skip on self-transition**: When transitioning to the **same** state (re-entry), `OnLeave` is **not** called. Only `OnEnter` fires.
*   **Post-`OnLeave` IsActive check**: If `OnLeave` triggers `Destroy()` or `Cancel()`, the transition aborts cleanly instead of continuing on a dead FSM.
*   **`StateChanged` signal timing**: Fires **after** `self.State` and `self._activeStateName` are committed (`rawset(self, "_state", name)` runs before `Fire`), so listeners see the new state name.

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
*   **Within OnEnter**: Calling `ChangeState` inside `OnEnter` is now safe (queued via reentrance guard), but may indicate a design issue — consider whether a direct transition would be cleaner.
*   **Invalid States**: Transitioning to non-existent states (will error if validOutcomes is set).
*   **Ignoring WaitSpan semantics**: Calling `ChangeState` repeatedly while using `WaitSpan` can cancel previously delayed transitions.

---

## 🏁 Completion & Teardown

### `Finish() / Fail(reason?) / Cancel()`
*   **Summary**: Terminates the machine and fires the corresponding [Signal](API-Signal).
*   **`Fail(reason?)`**: Auto-collects all `ERROR`-level entries from `self.Logger.History` and joins them with the user-supplied `reason` using `" | "` (via `table.concat`). The combined string is fired through the `Failed` signal. Safe when `Logger.History` is `nil` (it falls back to just the supplied reason).
*   **`Cancel()`**: Can be called even if the machine is not active (fires the signal regardless). Idempotent — double-calling is safe due to the `_cancelledFired` guard.
*   All three call `_Teardown()` internally, which:
    1. Calls `OnLeave` on the current state (if it's a StateObject). `OnLeave` is wrapped in `xpcall` — a throwing `OnLeave` logs a warning but does not break teardown.
    2. Executes any pending legacy cleanup for the current state.
    3. Removes the machine from the centralized update loop.
    4. Calls `OnCleanup()`.

### `OnCleanup()`
*   **Summary**: Virtual/abstract method called during `_Teardown()`. Override in subclasses to perform custom cleanup logic.
*   **Note**: This is called on every terminal event (Finish, Fail, Cancel, Destroy), not just Destroy.

### `Manage(object) / Destroy()`
*   **`Manage(object)`**: Registers a disposable for cleanup when `Destroy()` is called.
*   **`Destroy()`**: Idempotent (double-calling is safe due to `_destroyed` guard). Calls `_Teardown()`, then cleans up all managed objects (each individually `pcall`-wrapped — one failure doesn't skip remaining tasks) and destroys all signals. This is a permanent operation.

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

---

## 🛑 Terminal States

If `terminalStates` (or `TerminalStates`) is provided in the `Extend` definition, any state listed in it will automatically trigger a terminal method when entered:

| State Name | Action |
| :--- | :--- |
| `"Failed"` | Calls `self:Fail()` |
| `"Cancelled"` | Calls `self:Cancel()` |
| Any other name | Calls `self:Finish()` |

**Terminal state `OnEnter` runs synchronously** — `OnEnter` (or the function-state body) is executed inline before the auto-finish call, ensuring the callback completes before teardown begins.

**Non-terminal states use `task.defer`** — `OnEnter` and function-state dispatch for non-terminal states use `task.defer` to prevent stack overflow on deep transition chains. The deferred callback checks `self.IsActive` before executing.

This allows you to define "end-states" declaratively instead of calling `Finish()`/`Fail()`/`Cancel()` manually:

```lua
local MyFSM = BaseStateMachine.Extend({
    className = "MyFSM",
    validStates = { "Running", "Done", "Failed" },
    terminalStates = { "Done", "Failed" },
})

-- When the FSM enters "Done", it automatically calls Finish().
-- When the FSM enters "Failed", it automatically calls Fail().
```

> [!NOTE]
> Terminal states must also be in `validStates` if `validStates` is provided. If a terminal state is not in `validStates`, a warning is logged and it is skipped.

---

## 🔧 Static Methods

### `BaseStateMachine.DisableInternalLoop()`
*   **Summary**: Disconnects the internal `RunService.Heartbeat` connection, allowing an external driver (like the Scheduler) to call `Step()` manually. Called automatically by `RegisterComponents()`.

### `BaseStateMachine.EnableInternalLoop()`
*   **Summary**: Re-enables the internal `RunService.Heartbeat` connection after a previous `DisableInternalLoop()`. Useful when running tests or standalone setups that don't use the centralized Scheduler.
*   **Behavior**: Clears the `_ExternalLoop` flag. If any machines are currently active, immediately reconnects the global heartbeat; otherwise the connection is created lazily on the next `Start()`.

### `BaseStateMachine.Step(dt)`
*   **Summary**: Drives all active state machines for one tick. Iterates over all registered machines, respects priority/offset, and calls `_Update(dt)` on each.
*   **Parameters**: `dt` (number): Delta time since last step.

---

## 📋 Full Method Inventory

| Method | Role |
| :--- | :--- |
| `Extend(extensionParams)` | Factory: creates new FSM class |
| `RegisterStates()` | **Must override** — register states here |
| `Start(params?)` | Begins the FSM |
| `ChangeState(params)` | Transitions to a new state |
| `AddState(name, state, validOutcomes?)` | Register a state |
| `AddSubMachine(name, class, config)` | Hierarchical FSM |
| `Finish()` | Terminal: fires `Completed` |
| `Fail(reason?)` | Terminal: fires `Failed` |
| `Cancel()` | Terminal: fires `Cancelled` |
| `OnCleanup()` | Teardown hook (override) |
| `Manage(object)` | Register disposable for cleanup |
| `Destroy()` | Full permanent teardown |
| `Log(params)` | Structured logging |
| `_Update(dt)` | Internal Heartbeat step (centralized loop) |
| `__index` | Context shadowing logic |
| `DisableInternalLoop()` | Static: disable internal Heartbeat |
| `EnableInternalLoop()` | Static: re-enable internal Heartbeat |
| `Step(dt)` | Static: manual tick driver |

---

## 🧼 Legacy state function "cleanup" return

If you use a function state (legacy style) and the function returns another function, BaseStateMachine treats that returned function as a **leave-handler**:

* If the FSM is **still in the same state** when the state function returns, the cleanup function is stored in `self._legacyCleanup[stateName]` and invoked when the state is later **left** (during the next `ChangeState` or `_Teardown`).
* If the state already changed during execution (e.g., the function called `ChangeState` itself), the cleanup runs **immediately** since the state is already being exited.

Errors raised by the cleanup function are caught via `pcall` and logged at `ERROR` level — they do not break the transition.

> [!IMPORTANT]
> **Behavioral fix**: Earlier versions ran cleanup functions immediately on entry, defeating their purpose. Cleanup now runs on leave as documented above.

> [!NOTE]
> During `_Teardown`, any pending legacy cleanup for the current state is also executed, ensuring cleanup always runs even if the FSM is destroyed or cancelled while in a function state.

> [!TIP]
> **Context Shadowing**: You can access variables in `fsm.Context` directly via `fsm.Variable`. The framework checks Context automatically if the key isn't a method or built-in field.
