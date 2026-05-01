# API: NetworkManager

The internal subsystem that owns all four `RemoteEvent`/`RemoteFunction` instances, routes client↔server RPCs, drives entity-command delivery, and hosts the in-process EventBus.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/NetworkManager.luau` (311 lines) and the wrapper surface in `FSM/Orchestrator/init.luau`. You never instantiate or require `NetworkManager` directly — access it through the Orchestrator API described below.

---

## 🎯 Overview

`NetworkManager` is a singleton module initialized once by the Orchestrator during `RegisterComponents()`. On the **server** it creates four `RemoteEvent`/`RemoteFunction` instances under `ReplicatedStorage`; on the **client** it blocks with `WaitForChild` until those instances exist. All subsequent RPC routing goes through these four channels.

The module is split into two responsibility areas:

1. **Network transport** — request/response RPCs (`OrchestratorFunction`), fire-and-forget RPCs (`OrchestratorEvent`), entity state broadcasts (`EntityUpdateEvent`), and entity lifecycle/command broadcasts (`EntityCommandEvent`).
2. **In-process EventBus** — a named-`Signal` registry that lets decoupled systems communicate on the same machine without any remote overhead.

You interact with `NetworkManager` exclusively through Orchestrator wrapper methods. All of these wrappers validate that you are on the correct runtime context (server/client) before forwarding the call.

> [!NOTE]
> The `MaxSanitizationDepth` setting (`Settings.Orchestrator.MaxSanitizationDepth`, default **8**) limits how deeply nested a table payload may be before it is truncated during outbound sanitization. Keep payloads shallow to avoid silent data loss.

---

## 🔌 The Four Remotes

| Remote | Class | Direction | Purpose |
| :--- | :--- | :--- | :--- |
| `OrchestratorEvent` | `RemoteEvent` | Client → Server | Fire-and-forget async RPCs (`AppRequestAsync`) |
| `OrchestratorFunction` | `RemoteFunction` | Client → Server (blocking) | Synchronous request/response RPCs (`AppRequestSync`) |
| `EntityUpdateEvent` | `RemoteEvent` | Server → All Clients | Broadcasts replicated field deltas on every `UpdateEntity()` commit |
| `EntityCommandEvent` | `RemoteEvent` | Bidirectional | Server → Clients: lifecycle events (`OnEntityCreated`, `OnEntityPooled`, `OnEntityDestroyed`) and custom commands. Client → Server: entity commands sent with `ServerCommandEntity` |

All four names are configurable in `Settings.StaticStrings.Instance` (e.g., `OrchestratorEventName = "OrchestratorEvent"`). Change these only at project bootstrap — they must match across server and client.

---

## 🔧 API Reference

> [!NOTE]
> Methods are exposed on the `Orchestrator` object (i.e., `shared.fsm`). The internal `NetworkManager` method names are shown in parentheses for cross-reference with the source.

---

### `RegisterServerRequestCallback(name, handler, isAsync)`

- **Summary**: Registers a named handler for client → server RPC requests. Call this on the server before clients start sending requests with that name.
- **Layer**: Server only.
- **Parameters**:
  - `name` (`string`): Unique request identifier. Must match the `requestName` clients pass to `ServerRequest`/`ServerRequestAsync`.
  - `handler` (`(Player, ...any) -> any`): Invoked when a matching request arrives. Receives the originating `Player` as the first argument, then any extra arguments the client sent.
  - `isAsync` (`boolean?`): If `true`, registers in the async table (fired via `OrchestratorEvent`). If `false` or omitted, registers in the sync table (invoked via `OrchestratorFunction`).
- **Returns**: `true` (Orchestrator wrapper always returns `true`).
- **Behavior / Edge Cases**:
  - Sync (`isAsync = false`) handlers **must return a value**; the return value is sent back to the calling client's `ServerRequest` call.
  - Async handlers' return values are discarded — the client call is fire-and-forget.
  - Registering the same `name` again overwrites the previous handler silently.
  - Handlers run inside a `pcall`; errors are logged at `ERROR` level and `nil` is returned to the caller. They do **not** propagate to the player.
- **Errors / Failure Modes**:
  - Calling from the client throws: `"NetworkManager: Invalid context. Cannot make server request on client"`.

```lua
-- Server: register a sync handler that returns player data
shared.fsm.RegisterServerRequestCallback("GetPlayerStats", function(player, statKey)
    local entity = shared.fsm.GetEntity(tostring(player.UserId))
    if not entity then return nil end
    return entity[statKey]
end, false) -- false = sync
```

---

### `RegisterEntityCommandCallback(entityId, command, handler)`

- **Summary**: Registers a handler for a named command targeting a specific entity. Works on both server (incoming from clients via `EntityCommandEvent`) and client (incoming from server broadcasts via `BroadcastEntityCommand`).
- **Layer**: Shared (Server & Client).
- **Parameters**:
  - `entityId` (`string`): The entity this command targets.
  - `command` (`string`): Command name (e.g., `"Interact"`, `"TakeDamage"`).
  - `handler` (`(Player?, ...any) -> ()`): On the server, receives the requesting `Player`; on the client `player` is always `nil`.
- **Returns**: `true`.
- **Behavior / Edge Cases**:
  - Multiple commands for the same entity are stored in a nested table: `EntityCommandCallbacks[entityId][command]`.
  - Registering the same `entityId`/`command` pair overwrites the previous handler.
  - Call `UnregisterEntityCommands` (accessible via the source directly, not yet wrapped) when an entity is destroyed to prevent stale handlers.
- **Errors / Failure Modes**:
  - If no handler is registered for an incoming `(entityId, command)` pair, the event is silently dropped.

```lua
-- Server: validate and apply damage from a client request
shared.fsm.RegisterEntityCommandCallback("EnemyBoss", "TakeDamage", function(player, amount)
    -- Always validate on the server — never trust the client value directly
    local safeAmount = math.clamp(tonumber(amount) or 0, 0, 100)
    local entity = shared.fsm.GetEntity("EnemyBoss")
    if entity then
        entity.HP -= safeAmount
        entity:UpdateEntity()
    end
end)
```

---

### `ServerRequest(requestName, ...) -> any`

- **Summary**: Synchronous client → server RPC. Blocks the calling coroutine until the server handler returns.
- **Layer**: Client only.
- **Parameters**:
  - `requestName` (`string`): Must match a handler registered with `isAsync = false`.
  - `...`: Arbitrary arguments forwarded to the handler (subject to `MaxSanitizationDepth`).
- **Returns**: Whatever the server handler returns, or `nil` on error / if `OrchestratorFunction` is not available.
- **Behavior / Edge Cases**:
  - Uses `RemoteFunction:InvokeServer` under the hood — Roblox will yield the thread indefinitely if the server never returns. Guard with a timeout wrapper if the handler can error silently.
  - The request type tag `"AppRequestSync"` is prepended automatically; do **not** include it in `requestName`.
- **Errors / Failure Modes**:
  - Calling from the server throws immediately.
  - If the server handler pcall fails, `nil` is returned (the client sees no error message).

```lua
-- Client: fetch a player stat synchronously
local stats = shared.fsm.ServerRequest("GetPlayerStats", "Score")
print("Score:", stats)
```

---

### `ServerRequestAsync(requestName, ...)`

- **Summary**: Fire-and-forget client → server RPC. Returns immediately; the server response (if any) is discarded.
- **Layer**: Client only.
- **Parameters**:
  - `requestName` (`string`): Must match a handler registered with `isAsync = true`.
  - `...`: Arbitrary arguments forwarded to the handler.
- **Returns**: `nil` (always).
- **Behavior / Edge Cases**:
  - Uses `RemoteEvent:FireServer` — no yield, no return value.
  - Appropriate for side-effect-only calls (logging, analytics, requesting an action the server will process on its own schedule).
- **Errors / Failure Modes**:
  - If the server handler errors, the error is logged server-side only. The client has no visibility.

```lua
-- Client: notify server of an analytics event (fire and forget)
shared.fsm.ServerRequestAsync("LogAnalyticsEvent", "DoorOpened", doorId)
```

---

### `ServerCommandEntity(entityId, command, ...)`

- **Summary**: Sends a command from the client to the server targeting a specific entity. The server must have a handler registered via `RegisterEntityCommandCallback`.
- **Layer**: Client only.
- **Parameters**:
  - `entityId` (`string`): Target entity identifier.
  - `command` (`string`): Command name.
  - `...`: Arbitrary arguments (e.g., payload data).
- **Returns**: `nil`.
- **Behavior / Edge Cases**:
  - Fires `EntityCommandEvent:FireServer(entityId, command, ...)`.
  - The server receives the calling `Player` object as the first argument in the handler — always use this to validate permissions.
- **Errors / Failure Modes**:
  - Calling from the server throws immediately.
  - If no handler exists server-side, the event is silently dropped.

```lua
-- Client: request to open a door
shared.fsm.ServerCommandEntity("Door_Lobby_01", "RequestOpen")
```

---

### `BroadcastEntityCommand(requestType, entityId, ...)`

- **Summary**: Fires `EntityCommandEvent:FireAllClients(entityId, requestType, ...)`. Sends a named command to every connected client for a given entity.
- **Layer**: Server only.
- **Parameters**:
  - `requestType` (`string`): The command/action name clients will receive.
  - `entityId` (`string`): Target entity identifier.
  - `...`: Additional arguments forwarded to each client's handler.
- **Returns**: `true`.
- **Behavior / Edge Cases**:
  - Used internally by `Factory` when an entity is created (`"OnEntityCreated"`), pooled (`"OnEntityPooled"`), or destroyed (`"OnEntityDestroyed"`).
  - You can use this to push custom server-initiated events to all clients for a given entity (e.g., triggering a visual effect).
  - Note the argument order in the Orchestrator wrapper: `BroadcastEntityCommand(requestType, entityId, ...)` swaps to `NetworkManager.BroadcastEntityCommand(entityId, requestType, ...)` internally.
- **Errors / Failure Modes**:
  - Calling from the client throws immediately.

```lua
-- Server: trigger an explosion visual on all clients for a specific entity
shared.fsm.BroadcastEntityCommand("PlayExplosionEffect", "BarrelEntity_42", explosionRadius)
```

---

### `RegisterEventBus(name)`

- **Summary**: Creates a named `Signal` in the EventBus registry (or returns the existing one). Safe to call multiple times with the same name — idempotent.
- **Layer**: Shared.
- **Parameters**:
  - `name` (`string`): Unique bus identifier.
- **Returns**: The `Signal` object (same type as `Signal.new()`).
- **Behavior / Edge Cases**:
  - Fires `EventBusRegistered` (an internal `Signal`) with `name` when a new bus is created. This allows `AwaitEventBus` to unblock.
  - The returned signal is a full `Signal` object — you can call `:Connect`, `:Once`, `:Fire`, `:Wait`, `:Destroy` directly on it if needed.

```lua
local bus = shared.fsm.RegisterEventBus("PlayerJoined")
bus:Connect(function(player) print(player.Name, "joined") end)
```

---

### `GetEventBus(name)`

- **Summary**: Returns the `Signal` for `name`, or `nil` if it hasn't been registered yet.
- **Layer**: Shared.
- **Parameters**:
  - `name` (`string`): Bus identifier.
- **Returns**: `Signal?`
- **Behavior / Edge Cases**:
  - Does **not** block. If the bus doesn't exist yet, returns `nil` immediately. Use `AwaitEventBus` if you need to block until registration.

```lua
local bus = shared.fsm.GetEventBus("PlayerJoined")
if bus then
    bus:Connect(function(...) end)
end
```

---

### `FireEventBus(name, ...)`

- **Summary**: Fires all listeners connected to the named bus. No-op if the bus doesn't exist.
- **Layer**: Shared.
- **Parameters**:
  - `name` (`string`): Bus identifier.
  - `...`: Arguments forwarded to all connected listeners.
- **Returns**: `nil`.
- **Behavior / Edge Cases**:
  - If no bus is registered under `name`, the call is silently dropped.
  - Fire order matches `Signal.Fire` semantics (immediate synchronous dispatch).

```lua
shared.fsm.FireEventBus("GamePhaseChanged", "RoundStart", os.time())
```

---

### `AwaitEventBus(name, timeout?)`

- **Summary**: Blocks until a bus with `name` is registered, then returns the `Signal`. Optionally times out.
- **Layer**: Shared.
- **Parameters**:
  - `name` (`string`): Bus identifier.
  - `timeout` (`number?`): Maximum seconds to wait. If omitted, waits indefinitely.
- **Returns**: `Signal?` — the bus signal, or `nil` if `timeout` elapsed before registration.
- **Behavior / Edge Cases**:
  - Polls every `0.1` seconds via `task.wait(0.1)` — not event-driven. For buses registered quickly, this is negligible; for buses that may never register, always supply a timeout.
  - If the bus already exists when called, returns it immediately without yielding.

> [!CAUTION]
> Omitting `timeout` in production code risks an infinite yield if the producer never calls `RegisterEventBus`. Always pass a finite timeout unless you can guarantee the producer runs first.

```lua
-- Client: wait up to 5 seconds for the inventory bus to be ready
local bus = shared.fsm.AwaitEventBus("InventoryUpdated", 5)
if bus then
    bus:Connect(function(items) updateUI(items) end)
end
```

---

### `UnregisterEventBus(name)`

- **Summary**: Removes the named bus from the registry. Existing connections are **not** automatically cleaned up — connected listeners retain a reference to the (now-orphaned) `Signal`.
- **Layer**: Shared.
- **Parameters**:
  - `name` (`string`): Bus identifier.
- **Returns**: `nil`.
- **Behavior / Edge Cases**:
  - After unregistering, `GetEventBus(name)` returns `nil` and `FireEventBus(name, ...)` becomes a no-op.
  - If you have live connections, disconnect them manually before calling `UnregisterEventBus` to prevent memory leaks.

```lua
shared.fsm.UnregisterEventBus("TemporaryRoundBus")
```

---

## 📋 Method Inventory

| Method | Signature | Returns | Layer |
| :--- | :--- | :--- | :--- |
| `RegisterServerRequestCallback` | `(name, handler, isAsync?) -> boolean` | `true` | Server |
| `RegisterEntityCommandCallback` | `(entityId, command, handler) -> boolean` | `true` | Shared |
| `ServerRequest` | `(requestName, ...) -> any` | handler return value or `nil` | Client |
| `ServerRequestAsync` | `(requestName, ...) -> nil` | `nil` | Client |
| `ServerCommandEntity` | `(entityId, command, ...) -> nil` | `nil` | Client |
| `BroadcastEntityCommand` | `(requestType, entityId, ...) -> boolean` | `true` | Server |
| `RegisterEventBus` | `(name) -> Signal` | `Signal` | Shared |
| `GetEventBus` | `(name) -> Signal?` | `Signal?` | Shared |
| `FireEventBus` | `(name, ...) -> nil` | `nil` | Shared |
| `AwaitEventBus` | `(name, timeout?) -> Signal?` | `Signal?` | Shared |
| `UnregisterEventBus` | `(name) -> nil` | `nil` | Shared |

---

## 🚀 Examples

### Example 1: Secure Entity Command with Permission Validation

```lua
-- === SERVER (e.g., inside DoorEntity:Initialize()) ===
shared.fsm.RegisterEntityCommandCallback(self.EntityId, "RequestOpen", function(player, ...)
    -- Validate: only players with the "Admin" badge may open this door
    if not BadgeService:UserHasBadgeAsync(player.UserId, ADMIN_BADGE_ID) then
        warn(player.Name .. " attempted to open restricted door — denied")
        return
    end
    self.IsOpen = true
    self:UpdateEntity()
end)
```

### Example 2: Sync Request/Response RPC

```lua
-- === SERVER ===
shared.fsm.RegisterServerRequestCallback("GetLeaderboard", function(player)
    return DataService:GetTopScores(10) -- returns a table
end, false) -- sync

-- === CLIENT ===
local leaderboard = shared.fsm.ServerRequest("GetLeaderboard")
for rank, entry in ipairs(leaderboard or {}) do
    print(rank, entry.Name, entry.Score)
end
```

### Example 3: Async Fire-and-Forget RPC

```lua
-- === SERVER ===
shared.fsm.RegisterServerRequestCallback("TrackMilestone", function(player, milestone)
    AnalyticsService:Track(player.UserId, milestone, os.time())
    -- No return value needed
end, true) -- async

-- === CLIENT ===
-- Non-blocking: control returns immediately
shared.fsm.ServerRequestAsync("TrackMilestone", "CompletedTutorial")
print("Milestone sent — continuing without waiting")
```

### Example 4: Cross-System Event Bus Pub-Sub

```lua
-- === SERVER: PRODUCER (runs when a round starts) ===
shared.fsm.RegisterEventBus("RoundStarted")
-- ... later, when round begins:
shared.fsm.FireEventBus("RoundStarted", { Duration = 120, Map = "DesertArena" })

-- === SERVER: CONSUMER (SpawnManager, runs in parallel) ===
task.spawn(function()
    local bus = shared.fsm.AwaitEventBus("RoundStarted", 10)
    if not bus then
        warn("RoundStarted bus never appeared — skipping spawn logic")
        return
    end
    bus:Connect(function(roundData)
        SpawnManager:SpawnNPCs(roundData.Map, roundData.Duration)
    end)
end)
```

---

## 🔁 Initialization Order

Understanding the startup sequence prevents race conditions:

1. `RegisterComponents()` is called (server or client).
2. `NetworkManager.Initialize(Core)` runs:
   - **Server**: creates the four remotes in `ReplicatedStorage`.
   - **Client**: calls `WaitForChild` for each remote name — **no timeout**. The client thread yields here until the server has created them.
3. The server registers its `OrchestratorFunction.OnServerInvoke` and `OrchestratorEvent.OnServerEvent` listeners.
4. The client connects `EntityUpdateEvent.OnClientEvent` and `EntityCommandEvent.OnClientEvent`.
5. The client calls `ServerRequest("RequestEntitySnapshot")` to pull the initial entity state.

> [!IMPORTANT]
> The `WaitForChild` call on the client has **no timeout**. If the server `RegisterComponents()` never runs (e.g., a script error prevents it), the client will yield indefinitely. Ensure the server-side Orchestrator initialization completes before any client scripts run.

---

## ✅ Best Use Cases

- **Secure entity actions**: registering `EntityCommandCallback` handlers and validating `Player` permissions inside them before mutating state.
- **Typed request/response RPCs**: using `RegisterServerRequestCallback` with `isAsync = false` when the client needs the server's return value before proceeding (e.g., fetching inventory, querying leaderboards).
- **Decoupled system coordination**: using the EventBus to let modules publish/subscribe to lifecycle events without direct dependencies.
- **Late-join sync**: the built-in `RequestEntitySnapshot` handler is already registered — clients call it automatically on startup.

## 💡 Suggested Use Cases

- **Fire-and-forget telemetry**: use `ServerRequestAsync` for analytics and logging events so the client doesn't block.
- **Server-push commands**: use `BroadcastEntityCommand` to notify all clients of visual-only events (particle effects, audio triggers) that don't need client→server validation.
- **Module startup sequencing**: use `AwaitEventBus` with a timeout to order initialization of systems that depend on each other (e.g., UI waits for the game state bus).

## ❌ Poor Use Cases / Anti-Patterns

- **Sending large blob payloads** over any remote because Roblox serialization has a hard limit (~900 KB per invocation) and deep tables are truncated at `MaxSanitizationDepth = 8`; flatten your data structures.
- **Calling `ServerRequest` every frame** because `RemoteFunction:InvokeServer` yields the client thread and creates a new round-trip for each call; cache the result or use `EntityUpdateEvent` replication instead.
- **Broadcasting per-property updates** with `BroadcastEntityCommand` instead of batching them into a single `UpdateEntity()` commit, because each broadcast is a separate Roblox network packet.
- **Trusting client-provided IDs or values** in `EntityCommandCallback` handlers — the player argument is the only authoritative source of identity; validate everything else server-side.
- **Using `OrchestratorFunction` for long-running operations** without a timeout wrapper because `InvokeServer` will yield the client forever if the server coroutine errors silently after the pcall.
- **Registering EventBus listeners before `RegisterEventBus` is called** without using `AwaitEventBus` because `GetEventBus` returns `nil` and `FireEventBus` becomes a silent no-op.

---

## ⚠️ Common Pitfalls

1. **Missing `isAsync` flag on `RegisterServerRequestCallback`** — omitting the third argument defaults to `false` (sync), so an async `ServerRequestAsync` client call will fire to `OrchestratorEvent`, but the handler is registered in the sync table. The handler will never be invoked. Always be explicit.

2. **`WaitForChild` indefinite yield** — if the server Orchestrator hasn't initialized by the time the client script runs, the client will hang forever. Use a `LocalScript` dependency or guard with `if game:IsLoaded()` / placement in `PlayerGui` after `Players.PlayerAdded`.

3. **Stale `EntityCommandCallback` handlers** — if you register a command handler inside `Entity:Initialize()`, destroy the entity, then recreate it with the same ID, the old handler is still in `EntityCommandCallbacks`. Always call `UnregisterEntityCommands(entityId)` in your entity's `OnCleanup`.

4. **`AwaitEventBus` with no timeout in production** — waiting without a timeout is acceptable during development but will hang a coroutine indefinitely if the producer fails to start. Add a finite timeout and handle the `nil` return.

5. **Overwriting shared request names** — registering two handlers under the same `requestName` with `RegisterServerRequestCallback` silently replaces the first. Namespace your request names (e.g., `"Inventory.GetItems"`) to avoid collisions across modules.

6. **`MaxSanitizationDepth` truncation** — payloads nested deeper than 8 levels are silently truncated before transmission. If a handler returns deeply nested data, flatten it before sending.

---

## 🔗 See Also

- [Replication-Pipeline](Replication-Pipeline) — how `EntityUpdateEvent` carries field deltas to clients end-to-end
- [API-Orchestrator](API-Orchestrator) — the Orchestrator wrapper that exposes these methods
- [API-BaseEntity](API-BaseEntity) — `UpdateEntity`, `ApplyChanges`, schema `Replicate` flag
- [Production-Readiness](Production-Readiness) — server authority, rate limiting, and client trust model
- [Best-Practices](Best-Practices) — batching commits, avoiding per-frame RPCs
