# Migration Guide

Recent behavioral and additive changes for users upgrading. Cross-references the relevant API pages for full details.

---

## ⚠️ Behavioral Changes

### BaseEntity ([API-BaseEntity](API-BaseEntity))
- **`__call` metamethod**: Now returns `self` instead of the context table (enables chaining). If you relied on the old return value, capture the context table you pass in instead.
- **`ReleaseLock`**: Now resets `EntityLocked` to `nil` (not `false`). Use `not EntityLocked` to check lock state.
- **`Destroy`**: `IsValid` is now set to `false` **after** firing the `Destroyed` signal, so handlers can safely read entity state. Cleanup tasks are individually `pcall`-wrapped. Signal teardown is deferred via `task.defer`.
- **Pool Reuse**: When an entity is reused from the pool, signals (`StateUpdated`, `Destroyed`) are recreated, `Version` resets to `0`, and `Data` / `Pending` / `Context` / `_cache` / `EntityLocked` are cleared. **Old listeners on the original entity will not fire on the reused instance** — re-attach after acquiring.

### BaseStateMachine ([API-BaseStateMachine](API-BaseStateMachine))
- **Function-state cleanup**: A function returned from a state function now runs on state **leave** (previously ran immediately on entry due to a bug). See [Legacy state function cleanup return](API-BaseStateMachine#-legacy-state-function-cleanup-return).
- **State `OnEnter` errors**: Now isolated via `xpcall` — a throwing `OnEnter` no longer leaves the FSM half-transitioned.
- **`EnableInternalLoop`**: New API to re-enable the internal heartbeat after `DisableInternalLoop`.
- **`Fail(reason)`**: Now safe when `Logger.History` is `nil`; uses `table.concat` instead of repeated string concatenation.

### Registry
- **`GetAllEntities` / `GetAllStateMachines`**: Now return shallow clones — safe to iterate while mutating the registry (e.g., destroying entities). Code that mutated the returned table in-place to update the registry must use `RegisterEntity` / `UnregisterEntity` instead.
- **`EntityUnregistered`**: New signal, fires with `(id, entity)` after unregistration.
- **`Destroy`**: New method that destroys all registry signals.

### Scheduler ([API-Scheduler](API-Scheduler))
- **`_running` table**: Now strictly tracks in-flight tasks. RunService connections moved to `_connections`. Test/diagnostic code that read `scheduler._running.Heartbeat` to access connections must use `scheduler._connections.Heartbeat`.
- **`Stop()`**: New method to cleanly disconnect all RunService connections.
- **`_taskCount`**: Now correctly decremented on `Schedule()` overwrite, not just on completion / deschedule.

### Orchestrator
- **`DeleteAllEntities` / `CancelAll`**: Now collect entities/SMs into a snapshot list before iterating, preventing skip-on-mutation when destroyers auto-unregister.
- **`RetryStateMachine`**: Now deep-clones context before destroying the old SM, preventing stale references.
- **`shared.fsm.__index`**: Yield uses exponential backoff with a 5s timeout — replaces the busy-wait that caused thundering herds.

### ContextObject
- **`Fire`**: Listener errors are now logged via `warn(...)` instead of being silently swallowed.

### Logger / Settings
- **Log-level weights** (documentation fix, not behavioral): The correct weights are `ERROR = 1`, `WARN = 2`, `INFO = 3`, `DEBUG = 4`. A message is printed only when its weight is **≤** `Settings.Logger.MinimumLoggingLevel`. See [Log Level Weights](API-Logger#-log-level-weights).

---

## ➕ Non-Breaking Additions

- **TestBase**: `t:AssertNotNil(value, msg)`, `t:AssertThrows(fn, msg)`
- **Scheduler**: `Scheduler:Stop()`
- **BaseStateMachine**: `BaseStateMachine.EnableInternalLoop()`
- **Registry**: `Registry.Destroy()`, `Registry.EntityUnregistered` signal

---

## 🔄 Parity Update (Backported Features & Behavioral Fixes)

### ⚠️ Breaking Changes

#### `StateUpdated` fires with 2 arguments
`StateUpdated` now fires with `(changes, changedKeys)` where `changedKeys` is an array of all changed key names (including nil-cleared ones). Code that connected with `function(changes)` still works, but if you need to detect nil-cleared fields, use the second argument.

```lua
entity.StateUpdated:Connect(function(changes, changedKeys)
    for _, key in ipairs(changedKeys) do
        print(key, "->", changes[key]) -- changes[key] may be nil for cleared fields
    end
end)
```

#### `IsValid` is `true` during `Destroyed` signal handlers
Previously, `IsValid` was set to `false` **before** the `Destroyed` signal fired. Now `IsValid` remains `true` until **after** the signal fires, so handlers can safely read entity state. Code that checked `entity.IsValid` in a `Destroyed` handler expecting `false` will now see `true`.

#### `OnLeave` not called on self-transition
When transitioning to the **same** state (re-entry), `OnLeave` is no longer called. Only `OnEnter` fires. If your state relies on `OnLeave` being called during re-entry, refactor to use an explicit exit-then-enter pattern.

#### Terminal state `OnEnter` runs synchronously
Terminal state `OnEnter` callbacks (and function-state bodies) now run **synchronously** (inline) before auto-finish, ensuring the callback completes before teardown. Previously these were deferred via `task.defer`. Non-terminal states still use `task.defer`.

#### `CreateStateMachine` auto-starts by default
`Factory.CreateStateMachine` now auto-starts the SM unless `AutoStart = false` is passed. Code that previously called `Start()` manually after `CreateStateMachine` will still work (double-start is a no-op), but code that expected the SM to remain idle after creation must pass `AutoStart = false`.

#### `ReleaseLock` sets `nil` not `false`
`ReleaseLock` now sets `EntityLocked = nil` instead of `false`. Code comparing `EntityLocked == false` to check for "unlocked" should use `not EntityLocked` instead.

### ➕ Non-Breaking Additions (Parity Update)

- **`_pendingKeys` tracking**: Nil writes (`entity.Prop = nil`) are now tracked and committed correctly.
- **Schema `"any"` type**: Schema fields with `Type = "any"` accept any value type.
- **Schema `Default` fallback**: Schema fields with a `Default` property return that default when value is nil.
- **`InitialData` parameter**: `Subclass.new` and `CreateEntity` accept `InitialData` to pre-populate data.
- **`StaticInit` hook**: `CompileModule` tries `StaticInit(Utility)` before falling back to `Initialize(Utility)`.
- **Reentrance guard**: `ChangeState` queues requests during in-flight transitions.
- **`_pendingUpdates` buffer**: Client-side entity updates arriving before entity creation are buffered and drained.
- **Schema validation on client**: Incoming replicated updates validated against schema.
- **Version gap warning**: Warns when entity version jumps by more than 1.
- **`Context.FSM` injection**: `CreateStateMachine` sets `newSM.Context.FSM = newSM`.
- **Context/definition cloning**: Factory clones context and definitions before modification.
- **Re-entrant init guard**: `Initialize()` is safe to call concurrently.

---

## 🔗 See Also

- [Versioning](Versioning) — envelope schema details, version fields, and `Deserialize` migration recipes
- [API: BaseEntity](API-BaseEntity) — `Serialize`, `Deserialize`, schema `Default`, and `Type = "any"` documentation
- [API: Factory](API-Factory) — `CompileFolder`, `StaticInit`, and `AutoStart` bootstrap behavior
- [API: BaseStateMachine](API-BaseStateMachine) — reentrance guard, sub-machines, and `Context.FSM` injection
- [Best Practices](Best-Practices) — patterns that avoid the breaking-change pitfalls described here
- [FAQ](FAQ) — common error messages encountered during migration
