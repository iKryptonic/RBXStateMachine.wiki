
# API: Signal

The **Signal** class is a custom, lightweight event system.

---

## 🔧 Core Methods

### `Connect(handler)`
*   **Parameters**: `handler` (function).
*   **Return**: `Connection` object with a `:Disconnect()` method.

#### ✅ Best Use Cases
*   **Event Listeners**: Responding to entity state changes, user input, or game events.
*   **Decoupled Communication**: Allowing systems to react to events without direct dependencies.
*   **Multi-Subscriber**: Multiple systems listening to the same event source.
*   **Lifecycle Management**: Using with Manage() for automatic cleanup.

#### 💡 Suggested Use Cases
*   **UI Updates**: Listening to data changes to update displays.
*   **Achievement Systems**: Watching for game events that trigger achievements.
*   **Analytics**: Subscribing to events for logging and metrics.

#### ❌ Poor Use Cases
*   **Without Disconnect**: Never disconnecting (causes memory leaks).
*   **Heavy Handlers**: Running expensive operations in handlers (blocks other handlers).
*   **Circular Dependencies**: Handler A fires signal B which fires signal A.
*   **Immediate Response**: When direct function calls would be simpler and faster.

### `Once(handler)`
*   **Summary**: Auto-disconnects after the first fire.

#### ✅ Best Use Cases
*   **One-Time Events**: Initialization complete, player joined, level loaded.
*   **Promises**: Waiting for a single asynchronous operation to complete.
*   **Temporary Listeners**: Events that should only be handled the first time they occur.
*   **Memory Efficiency**: Automatic cleanup for single-use handlers.

#### 💡 Suggested Use Cases
*   **Tutorial Steps**: Listening for first-time player actions.
*   **Unlock Conditions**: Triggering once when a condition is first met.
*   **Loading Screens**: Removing loading UI on first data ready event.

#### ❌ Poor Use Cases
*   **Recurring Events**: Events that fire multiple times (use Connect instead).
*   **Conditional Repeats**: When you might want to listen again later (Once can't be re-enabled).
*   **Complex Lifecycle**: When you need manual control over disconnection timing.

### `Fire(...args)`
*   **Summary**: Invokes all listeners using `task.spawn()`.
*   **Parameters**: `...` (any arguments).

#### ✅ Best Use Cases
*   **State Broadcasting**: Notifying all listeners of state changes.
*   **Event Publishing**: Triggering multiple systems from a single event source.
*   **Decoupled Updates**: Updating UI, sounds, and effects without tight coupling.
*   **Multi-System Coordination**: Coordinating responses across different game systems.

#### 💡 Suggested Use Cases
*   **Damage Events**: Notifying UI, sound, VFX systems of damage dealt.
*   **Quest Triggers**: Broadcasting quest events to multiple quest listeners.
*   **Achievement Unlocks**: Notifying achievement, UI, and analytics systems.

#### ❌ Poor Use Cases
*   **High Frequency**: Firing every frame (consider direct calls or frame throttling).
*   **With No Listeners**: Firing signals nobody listens to (wasted processing).
*   **Expecting Order**: Relying on handler execution order for critical logic.
*   **Synchronous Flow**: When you need guaranteed execution before proceeding (handlers are async).

### `Wait()`
*   **Summary**: Yields the current thread until the signal is fired.
*   **Return**: The arguments from the fire call.

#### ✅ Best Use Cases
*   **Synchronization**: Waiting for asynchronous operations to complete.
*   **Sequential Flow**: Pausing execution until an event occurs.
*   **Loading Systems**: Waiting for resources or data to be ready.
*   **Cutscenes**: Pausing script until animation or timing events fire.

#### 💡 Suggested Use Cases
*   **State Transitions**: Waiting for state machine events.
*   **Data Loading**: Pausing until persistence data is loaded.
*   **Multiplayer Sync**: Waiting for all players to be ready.

#### ❌ Poor Use Cases
*   **In Loops**: Yielding in tight loops without timeout (can deadlock).
*   **UI Thread**: Yielding the main UI thread (freezes interface).
*   **Without Timeout**: Waiting indefinitely without fallback (player stuck).
*   **Hot Paths**: Using in performance-critical code (yielding adds latency).

### `Destroy()`
*   **Summary**: Disconnects all listeners and invalidates the signal.

---

## 🧼 Cleanup Pattern
To avoid memory leaks, either discard connections manually or use the framework's managed system:
```lua
self:Manage(signal:Connect(function() ... end))
```
