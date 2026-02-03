# API: Signal

The **Signal** class is a custom, lightweight event system used throughout the framework. It is an ergonomic alternative to Roblox's `BindableEvent`.

---

## ⚡ Why Use Custom Signals?

Standard Roblox `BindableEvents` are full `Instances`. In a system with 1,000 entities each having 5 events, you would have 5,000 extra instances in your DataModel. 
*   **Signals** are pure Lua tables.
*   They are significantly faster to create and destroy.
*   They do not require the overhead of the DataModel tree.

---

## 🔧 Core Methods

### `Connect(handler)`
Adds a function to be called whenever the signal is fired.
*   **Returns**: A `Connection` object.
*   **Connection:Disconnect()**: Stops the handler from being called.

### `Once(handler)`
Same as `Connect`, but the connection is **automatically destroyed** after the first time it fires.

### `Fire(...args)`
Invokes all connected handlers with the provided arguments.
*   **Asynchrony**: Handlers are executed using `task.spawn()`. This means that if one handler errors or yields, it **does not stop** the other handlers from running.
*   **Order**: Handlers are called in the order they were connected.

### `Wait()`
Yields the current thread until the signal is fired.
*   **Returns**: The arguments passed to `Fire()`.

### `Destroy()`
Disconnects all handlers and nullifies the internal list.
> [!IMPORTANT]
> Once a signal is destroyed, it cannot be recovered. Attempting to `Fire()` it will do nothing.

---

## 🧹 Memory Management: The Leak Pitfall

Signals are the #1 source of memory leaks in Roblox if not handled correctly.

### The Problem:
If you `Connect()` to a signal but never `Disconnect()`, the Lua Garbage Collector (GC) cannot remove the handler function. If that function references a table, that table also stays in memory forever.

### The Solution:
The framework provides two ways to stay safe:
1.  **Manual**: Store the connection and call `:Disconnect()` in `OnCleanup()`.
2.  **Automatic**: Pass the connection to `self:Manage(conn)`. This is the **strongly recommended** approach as it ties the lifecycle of the event listener to the lifecycle of the object (Entity/FSM).

```lua
function MyFSM:OnEnter(fsm)
    local conn = SomeGlobalSignal:Connect(function() ... end)
    self:Manage(conn) -- Safe! No leak if fsm is destroyed.
end
```

---

## 📡 Cross-Module Usage

Signals are used as the backbone for:
*   **Entity.StateUpdated**: Fired when `UpdateEntity` commits.
*   **FSM.StateChanged**: Fired during transitions.
*   **Orchestrator.EventBus**: Used for global message passing.

---

## 🧩 Technical Note: Execution Context
Because `task.spawn` is used, signals are fired in a **new thread**. 
*   This is safer than `task.defer` (which waits for the next frame).
*   It is safer than a direct function call (which would crash the original thread if a handler errored).
