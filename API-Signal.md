# API: Signal

A lightweight, high-performance custom event system that replaces `BindableEvent`.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Signal.luau` (82 lines).

---

## 🎯 Overview

`Signal` is RBXStateMachine's internal event primitive. It provides `Connect`, `Once`, `Fire`, `Wait`, and `Destroy` semantics identical to Roblox's `RBXScriptSignal`, but without `BindableEvent` overhead or the cross-script restrictions of native Roblox signals.

Internally, each signal maintains a `_handlers` array. `Fire` iterates that array **backward** (`#handlers` down to `1`). This means a handler that disconnects itself — or any handler registered before it — during a `Fire` call will not cause any subsequent handler to be skipped. Every handler is launched with `task.spawn`, so each runs in its own coroutine and cannot block the others.

`Wait` is built on `Once`: it registers a one-shot connection that resumes the calling coroutine when the signal fires. Because `Wait` yields indefinitely, always pair it with a timeout guard when the signal might not fire.

Signal instances appear throughout the framework: `StateUpdated` and `Destroyed` on entities; `Completed`, `Failed`, `Cancelled`, and `StateChanged` on state machines; `EntityRegistered` and `StateMachineRegistered` on the Registry. Pass any `Connection` to `entity:Manage()` or `fsm:Manage()` for automatic disconnection when the owner is destroyed.

---

## 🔧 API Reference

### `Signal.new()`
- **Summary**: Creates a new Signal instance.
- **Parameters**: None.
- **Returns**: A new `Signal` with an empty `_handlers` array.
- **Behavior / Edge Cases**:
  - The returned signal is immediately usable — no extra initialization required.

```luau
local Signal = require(path.to.Signal)
local mySignal = Signal.new()
```

---

### `Signal:Connect(handler)`
- **Summary**: Registers a function to be called each time the signal fires.
- **Parameters**:
  - `handler` (`(...any) -> ()`): Called with the fire arguments on every subsequent `Fire`.
- **Returns**: A `Connection` object with a `:Disconnect()` method.
- **Behavior / Edge Cases**:
  - Multiple handlers can be registered on the same signal; each gets its own `Connection`.
  - The same function can be connected multiple times — each connection is independent.
  - Handlers are stored in insertion order but iterated backward during `Fire` — later connections fire first.
  - The `Connection` object holds a `_signal` back-reference. Call `:Disconnect()` to remove it from the list and nil that reference.

```luau
local conn = mySignal:Connect(function(value)
    print("Received:", value)
end)

-- Later, when you no longer need it:
conn:Disconnect()
```

---

### `Connection:Disconnect()`
- **Summary**: Removes this connection from the signal's handler list.
- **Parameters**: None.
- **Returns**: Nothing.
- **Behavior / Edge Cases**:
  - Safe to call multiple times — the second call is a no-op (the handler is already absent from the list).
  - Safe to call from **inside the handler itself** during a `Fire` call. Because `Fire` iterates backward, removing the current entry does not cause any remaining entry to be skipped.
  - Sets `_signal = nil` on the `Connection` object to break the reference cycle.

```luau
local conn = mySignal:Connect(function()
    print("fired")
end)
conn:Disconnect() -- safe; calling again is also safe (no-op)
```

---

### `Signal:Once(handler)`
- **Summary**: Registers a handler that automatically disconnects after the first `Fire`.
- **Parameters**:
  - `handler` (`(...any) -> ()`): Called exactly once, then disconnected.
- **Returns**: A `Connection` (already auto-disconnects on first fire; you can call `:Disconnect()` early to cancel it).
- **Behavior / Edge Cases**:
  - Internally wraps `handler` in a `Connect` that calls `connection:Disconnect()` before invoking the original handler — the disconnect happens before the handler body executes.
  - If the signal fires multiple times, only the first fire invokes the handler; subsequent fires are ignored.
  - `Once` cannot be "re-armed" — if you need to listen for the next fire again, call `Once` again after the first fires.

```luau
mySignal:Once(function(result)
    print("First fire only:", result)
end)
```

---

### `Signal:Fire(...)`
- **Summary**: Invokes all currently registered handlers with the supplied arguments.
- **Parameters**: `...` (any): Passed verbatim to every handler.
- **Returns**: Nothing.
- **Behavior / Edge Cases**:
  - Each handler is launched via `task.spawn` — handlers run concurrently and cannot block each other or the caller.
  - Iteration is **backward** (from `#handlers` down to `1`). A handler that calls `:Disconnect()` on itself removes an entry from the array without causing any preceding entry to be skipped.
  - No guaranteed delivery order between handlers beyond the backward traversal. Do not write logic that assumes handler A runs before handler B.
  - Firing with no listeners is a silent no-op.
  - `Once` connections disconnect before their wrapped handler is spawned, so re-entrant `Fire` calls from within a `Once` handler will not double-fire that handler.

```luau
mySignal:Fire(42, "hello")
-- All connected handlers receive (42, "hello") via task.spawn
```

---

### `Signal:Wait()`
- **Summary**: Yields the calling coroutine until the signal fires, then returns the fire arguments.
- **Parameters**: None.
- **Returns**: `...any` — the arguments passed to the next `Fire` call.
- **Behavior / Edge Cases**:
  - Implemented with `Once` + `coroutine.yield`. The calling thread is resumed via `task.spawn`, so execution continues on the next task step after the fire.
  - **Blocks indefinitely** if the signal never fires. Always wrap with a timeout if the signal might not fire (see example below).
  - Only captures the **next** fire — any fires before `Wait` is called are not queued.

```luau
-- ✅ With timeout guard (recommended pattern)
local function waitWithTimeout(signal, seconds)
    local done = false
    local captured = nil
    signal:Once(function(...)
        done = true
        captured = { ... }
    end)
    local deadline = os.clock() + seconds
    while not done and os.clock() < deadline do
        task.wait()
    end
    if not done then
        warn("waitWithTimeout: signal did not fire within", seconds, "seconds")
    end
    return done, captured
end

local ok, result = waitWithTimeout(mySignal, 5)
```

---

### `Signal:Destroy()`
- **Summary**: Clears all handlers and severs all connection back-references.
- **Parameters**: None.
- **Returns**: Nothing.
- **Behavior / Edge Cases**:
  - Sets `_signal = nil` on every existing `Connection` object, breaking reference cycles.
  - Clears the internal `_handlers` array via `table.clear`.
  - Any `Connection` objects held by callers become inert: `:Disconnect()` becomes a no-op and the handler will never fire again.
  - Does not nil the signal table itself — the object persists, but subsequent `Fire` calls silently do nothing (empty handler list). Subsequent `Connect` calls will add to the now-empty list.
  - Called automatically by entities and state machines during their `Destroy` sequence.

```luau
mySignal:Destroy()
-- All connections are now inert; further Fire() calls are no-ops
```

---

## 📋 Method Inventory

| Method | Signature | Returns | Notes |
| :--- | :--- | :--- | :--- |
| `Signal.new()` | `() -> Signal` | `Signal` | Constructor |
| `Signal:Connect(handler)` | `((...any)->()) -> Connection` | `Connection` | Persistent; backward-iterated |
| `Connection:Disconnect()` | `() -> ()` | — | Safe mid-fire; safe to call multiple times |
| `Signal:Once(handler)` | `((...any)->()) -> Connection` | `Connection` | Auto-disconnects on first fire |
| `Signal:Fire(...)` | `(...any) -> ()` | — | `task.spawn` per handler; backward iteration |
| `Signal:Wait()` | `() -> ...any` | `...any` | Yields; no built-in timeout |
| `Signal:Destroy()` | `() -> ()` | — | Clears all connections |

---

## 🚀 Examples

### Example 1: Entity-Changed Pub-Sub

A health system fires a signal on change; UI and sound subscribe independently without coupling to each other.

```luau
local Signal = require(path.to.Signal)
local healthSignal = Signal.new()

-- UI system subscribes
local uiConn = healthSignal:Connect(function(newHealth, maxHealth)
    HealthBar.Size = UDim2.new(newHealth / maxHealth, 0, 1, 0)
end)

-- Sound system subscribes independently
local soundConn = healthSignal:Connect(function(newHealth, _maxHealth)
    if newHealth <= 20 then
        LowHealthSound:Play()
    end
end)

-- Publisher fires when health changes
healthSignal:Fire(35, 100)

-- Cleanup (or pass to entity:Manage() for automatic cleanup)
uiConn:Disconnect()
soundConn:Disconnect()
healthSignal:Destroy()
```

---

### Example 2: Request/Response with `Wait`

A data loader fires a signal once assets are ready; callers yield until they arrive.

```luau
local dataReadySignal = Signal.new()
local loadedData = nil

-- Loader fires the signal when done
task.spawn(function()
    task.wait(2) -- simulate async load
    loadedData = { Level = 5, XP = 1200 }
    dataReadySignal:Fire(loadedData)
end)

-- Consumer yields with a 10-second timeout guard
local function awaitData(timeoutSeconds: number)
    local received = false
    local data = nil
    dataReadySignal:Once(function(d)
        received = true
        data = d
    end)
    local deadline = os.clock() + timeoutSeconds
    while not received and os.clock() < deadline do
        task.wait()
    end
    if not received then
        warn("awaitData: timed out after", timeoutSeconds, "seconds")
    end
    return data
end

local result = awaitData(10)
if result then
    print("Player level:", result.Level)
end
```

---

### Example 3: `Once` for One-Shot Initialization

Run setup logic exactly once when an entity first becomes ready, then let the connection self-clean.

```luau
-- Inside a BaseEntity subclass:
function MyEntity:OnInitialized()
    -- Only react the first time IsReady flips to true
    self:Manage(self.StateUpdated:Once(function(changes)
        if changes.IsReady then
            print(self.Name, "is ready — running one-shot setup")
            self:SetContext("SetupCompleted", true)
            self:Log({ Level = "INFO", Message = "One-shot setup done" })
        end
    end))
end
```

> [!TIP]
> Wrapping the `Once` return value with `self:Manage()` is safe — if the entity is destroyed before the signal fires, `Destroy` will disconnect the `Once` connection cleanly.

---

## ✅ Best Use Cases
- **Decoupled event broadcasting**: Multiple independent systems react to a single event without direct imports.
- **Entity lifecycle hooks**: Responding to `StateUpdated` and `Destroyed` for replication, UI, and audio.
- **One-shot initialization gates**: `Once` to run setup exactly once when a condition first occurs.
- **Managed connections**: Passing connections to `entity:Manage()` or `fsm:Manage()` for automatic cleanup.

## 💡 Suggested Use Cases
- **UI data binding**: Refreshing display components when entity data changes.
- **Achievement tracking**: Subscribing to game events without coupling the achievement module into every system.
- **Cross-system coordination**: Loosely coupling audio, VFX, and UI to the same event source.
- **Completion callbacks**: Waiting for a state machine to finish via `fsm.Completed:Wait()`.

## ❌ Poor Use Cases / Anti-Patterns
- **Heavy synchronous work inside handlers**: Handlers run via `task.spawn` concurrently — long-running operations pile up and can exhaust memory or cause throttling. Offload heavy work to a queue instead.
- **Firing every frame without throttling**: Calling `Fire` in `RunService.Heartbeat` per-entity is expensive. Use direct property reads or the rate-limited `StateUpdated` mechanism instead.
- **`Wait()` without a timeout guard**: A signal that never fires leaves the coroutine suspended indefinitely, producing invisible thread and memory leaks.
- **Never disconnecting a `Connect`**: If the object that owns the handler is destroyed without disconnecting, the handler stays in the signal's list, keeps upvalues alive, and will continue to fire — a memory leak with potential use-after-destroy bugs.

---

## ⚠️ Common Pitfalls

1. **Forgotten Disconnect = memory leak.** Every `Connect` keeps the handler function and all its captured upvalues alive as long as the signal lives. If the signal outlives the object that was connected, wrap connections in `entity:Manage()` or disconnect explicitly in `OnCleanup`.

2. **`Wait()` blocking indefinitely.** `Signal:Wait()` has no built-in timeout. If the code path that fires the signal errors or never runs, the caller thread hangs silently. Always guard with a deadline loop or `task.delay` fallback (see Example 2 above).

3. **`Fire` from inside a `Connect` handler = recursion.** Calling `mySignal:Fire(...)` inside a handler for `mySignal` spawns a new round of handler invocations before the current round completes. The backward iteration guard only prevents index corruption from disconnects — it does not prevent recursive firing. Keep handlers free of code that re-fires the same signal.

4. **Relying on handler execution order.** `Fire` iterates backward and each handler runs in a separate `task.spawn` thread. There is no synchronous ordering guarantee between handlers. Logic that depends on handler A completing before handler B is fragile and will break under concurrency.

5. **Using `Once` as a repeating latch.** `Once` cannot be "re-armed" after it fires. If you need to listen for the next occurrence again, you must call `Once` (or `Connect`) again after the first fires.

---

## 🔗 See Also
- [API-BaseEntity](API-BaseEntity) — `StateUpdated` and `Destroyed` signals; `Manage` for auto-cleanup of connections
- [API-BaseStateMachine](API-BaseStateMachine) — `Completed`, `Failed`, `Cancelled`, `StateChanged` signals
- [Best-Practices](Best-Practices) — managed connections, avoiding Heartbeat leaks
