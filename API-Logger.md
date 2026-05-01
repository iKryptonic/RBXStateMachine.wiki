# API: Logger

Structured logging utility with a 500-entry in-memory circular history buffer and configurable level filtering.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This page reflects `FSM/Orchestrator/Core/Logger.luau` (149 lines). Settings are owned by `FSM/Orchestrator/Core/Settings.luau` under the `Logger` key.

---

## 🎯 Overview

`Logger` provides per-instance structured logging for every component in RBXStateMachine. Each instance maintains its own circular history of up to 500 `LogEntry` records, making it easy to query what happened inside a specific entity, FSM, or subsystem after the fact — in tests, the ServiceManager console, or live debugging sessions.

Logging output is controlled by two settings in `Settings.Logger`: `DebuggingEnabled` (master on/off switch for console output) and `MinimumLoggingLevel` (numeric filter — `1`=ERROR only, `2`=WARN+ERROR, `3`=INFO+WARN+ERROR, `4`=all including DEBUG). **Entries are always written to the in-memory history regardless of these settings**, so you can inspect history even when console output is suppressed.

Every internal framework component (Registry, Factory, PersistenceManager, etc.) creates its own `Logger` instance. You should do the same in custom entities and state machines rather than sharing a single global logger, so that `GetHistory()` returns a scoped view of that component's activity.

Use `OperationId` to correlate a sequence of related log calls — for example, tag every log entry for a player's save/load cycle with their `UserId` so you can grep history for that string.

---

## 🔧 API Reference

### `Logger.new(params)`

- **Summary**: Creates a new `Logger` instance scoped to a named source.
- **Parameters**:
  - `params` (`{ Name: string? }`): Table with optional `Name`. If `Name` is omitted or `nil`, the logger auto-detects the calling script's name by parsing `debug.info(2, "s")`.
- **Returns**: `Logger` instance.
- **Behavior / Edge Cases**:
  - Auto-detection extracts the final segment of the dotted module path (e.g. `"game.ServerScriptService.Manager"` → `"Manager"`).
  - If `debug.info` returns `nil`, `Source` is set to `nil`; log lines will show `[nil]` as the source tag. Provide an explicit `Name` if you need reliable source attribution.
  - Each instance has its own independent `History` table; instances do not share state.

```lua
-- Named logger
local log = Logger.new({ Name = "PlayerController" })

-- Auto-detected name (uses calling script's module name)
local log = Logger.new({})
```

---

### `Logger:Log(params)`

- **Summary**: Records a structured log entry and optionally prints it to the Roblox console.
- **Parameters**:
  - `params` (`{ Level: string, Message: string, OperationId: string?, Data: any? }`):
    - `Level` (`"INFO" | "WARN" | "ERROR" | "DEBUG"`): Severity level. Any other string is accepted but tagged `[UNKNOWN (…)]`.
    - `Message` (`string`): Human-readable description of the event.
    - `OperationId` (`string?`): Optional correlation token. Appended to the log line as `(operationId)`.
    - `Data` (`any?`): Arbitrary structured payload stored in the history entry. Not printed to console.
- **Returns**: `()` (none).
- **Behavior / Edge Cases**:
  - Entry is **always** appended to `self.History` before any output filtering occurs.
  - When `#History > 500`, the oldest entry is removed (`table.remove(History, 1)`). This is O(n) — avoid calling `Log` at frame rate.
  - Console output is suppressed when `Settings.Logger.DebuggingEnabled == false`.
  - Level filtering: `DEBUG` requires `MinimumLoggingLevel >= 4`; `INFO` requires `>= 3`; `WARN` requires `>= 2`; `ERROR` requires `>= 1`.
  - `WARN` and `ERROR` levels use Roblox `warn()` (shown in orange/red in the output). `ERROR` does **not** call Lua `error()` — it will not halt execution.
  - `INFO` and `DEBUG` use `print()`.
- **Errors / Failure Modes**:
  - Asserts `Initialized`, `Settings` is a table, `Settings.DebuggingEnabled` is boolean, and `Settings.MinimumLoggingLevel` is a number. If `Logger.Initialize(Util)` was not called, this will error.

```lua
log:Log({ Level = "INFO", Message = "Entity spawned", OperationId = tostring(player.UserId) })
log:Log({ Level = "ERROR", Message = "Save failed", Data = { key = "Player_123", reason = "DatastoreFail" } })
```

---

### `Logger:GetHistory()`

- **Summary**: Returns the full in-memory log history for this instance.
- **Returns**: `{LogEntry}` — array of up to 500 entries, oldest first.
- **Behavior / Edge Cases**:
  - Returns a direct reference to the internal `History` table, not a copy. Do not mutate it.
  - Each `LogEntry` has the shape: `{ Timestamp: number, OperationId: string?, Level: string, Message: string, Data: any? }`.
  - If no entries have been logged, returns an empty table `{}`.
  - History is per-instance; `GetHistory()` on logger A never includes entries from logger B.

```lua
local history = log:GetHistory()
for _, entry in ipairs(history) do
    print(entry.Level, entry.Message, entry.Timestamp)
end
```

---

### `Logger:SetMinimumLoggingLevel(level)`

- **Summary**: Overrides the global `Settings.Logger.MinimumLoggingLevel` at runtime.
- **Parameters**:
  - `level` (`number`): `1`=ERROR only, `2`=WARN+, `3`=INFO+, `4`=DEBUG+.
- **Returns**: `()`.
- **Behavior / Edge Cases**:
  - This mutates the shared `Settings.Logger` table — the change affects **all** Logger instances, not just the calling one.
  - Prefer changing `Settings.luau` directly for persistent configuration; use this only for temporary runtime overrides (e.g. verbose logging during a test run).

```lua
log:SetMinimumLoggingLevel(4) -- enable DEBUG output for all loggers
```

---

## 📋 Method Inventory

| Method | Signature | Returns | Notes |
| :--- | :--- | :--- | :--- |
| `new` | `(params: { Name: string? }) -> Logger` | `Logger` | Auto-detects source name if `Name` omitted |
| `Log` | `(params: { Level, Message, OperationId?, Data? }) -> ()` | `()` | Always writes to history; console filtered by settings |
| `GetHistory` | `() -> {LogEntry}` | `{LogEntry}` | Direct reference; max 500 entries |
| `SetMinimumLoggingLevel` | `(level: number) -> ()` | `()` | Mutates shared `Settings.Logger` |

---

## ⚙️ Settings Reference

These settings live in `FSM/Orchestrator/Core/Settings.luau` under the `Logger` key.

| Setting | Type | Default | Effect |
| :--- | :--- | :--- | :--- |
| `DebuggingEnabled` | `boolean` | `true` | Master switch. When `false`, no output is printed to console (history still written). |
| `MinimumLoggingLevel` | `number` | `3` | `1`=ERROR, `2`=WARN+, `3`=INFO+, `4`=DEBUG+. Entries below this level are not printed. |

---

## 🚀 Examples

### Example 1: Basic Logging in an FSM

```lua
-- Inside a custom state machine module
local MyFSM = BaseStateMachine:Extend({ ... })
local log = Logger.new({ Name = "MyFSM" })

function MyFSM:OnEnter_Start()
    log:Log({ Level = "INFO", Message = "FSM started" })
end

function MyFSM:OnEnter_Fail()
    log:Log({ Level = "ERROR", Message = "FSM entered failure state" })
end
```

### Example 2: OperationId Tracing Across Multiple Calls

Attach an `OperationId` to every log call in a logical operation so you can filter `GetHistory()` to see only that operation's entries.

```lua
local function SavePlayerData(player, entity)
    local opId = tostring(player.UserId)

    log:Log({ Level = "INFO", Message = "Starting save", OperationId = opId })

    local ok, err = persistence:Save(entity, opId)
    if not ok then
        log:Log({ Level = "ERROR", Message = "Save failed: " .. tostring(err), OperationId = opId, Data = { err = err } })
        return false
    end

    log:Log({ Level = "INFO", Message = "Save complete", OperationId = opId })
    return true
end
```

### Example 3: Querying History in a Spec Test

```lua
-- In a test module
local log = Logger.new({ Name = "TestTarget" })

-- Exercise code under test
log:Log({ Level = "ERROR", Message = "something went wrong", Data = { code = 42 } })

-- Assert on history
local history = log:GetHistory()
local lastEntry = history[#history]

assert(lastEntry.Level == "ERROR", "Expected ERROR")
assert(lastEntry.Data.code == 42, "Expected code 42")
assert(lastEntry.Message == "something went wrong")
```

### Example 4: Production Filtering Setup

In production you typically want to suppress DEBUG and INFO noise while keeping WARN and ERROR visible. Set `Settings.luau` before deployment:

```lua
-- FSM/Orchestrator/Core/Settings.luau
return {
    Logger = {
        DebuggingEnabled = true,   -- keep console output on
        MinimumLoggingLevel = 2,   -- WARN + ERROR only; suppresses INFO and DEBUG
    },
    -- ...
}
```

For a hot-patch during a live investigation without redeploying:

```lua
-- From a server Script during active debugging session
local log = Logger.new({ Name = "Diagnostics" })
log:SetMinimumLoggingLevel(4) -- temporarily enable all output including DEBUG
```

---

## ✅ Best Use Cases

- **Per-component loggers**: Create one `Logger` instance per entity class, FSM, or service module so `GetHistory()` gives an isolated view of that component's activity.
- **Error and warning capture**: Log every `false, err` return from persistence and DataStore calls with `Level = "ERROR"` so failures are surfaced in the ServiceManager console.
- **OperationId-keyed traces**: Tag all log entries for a multi-step player operation (join → load → play → leave → save) with the player's `UserId` as `OperationId` for easy correlation.
- **Test diagnostics**: Call `GetHistory()` in test assertions to verify that expected log events fired and no unexpected errors appeared.

## 💡 Suggested Use Cases

- **Timing annotations**: Log start/end of expensive operations with `os.time()` in the message to create a coarse timing trace.
- **State transition auditing**: Log every `ChangeState` call in a BSM with the target state name so you can reconstruct the execution path post-mortem.
- **Startup diagnostics**: Log initialization milestones at `INFO` level to confirm subsystem boot order in integration tests.

## ❌ Poor Use Cases / Anti-Patterns

- **Per-frame logging**: Calling `Log` every `RunService.Heartbeat` on a busy entity — each call does a `table.insert` + potential `table.remove` on a 500-element array; at 60 Hz this adds ~60 O(n) shifts per second per instance.
- **Logging sensitive data**: Passing player passwords, auth tokens, or PII into `Data` or `Message` — entries live in memory and appear in the ServiceManager console which may be visible to studio users or exported logs.
- **Using history as a data store**: `GetHistory()` returns a mutable reference. Treating logger history as an event queue or state storage is fragile — the buffer is capped at 500 and entries are dropped silently.
- **Shared singleton loggers**: Using a single `Logger` instance across all entities means `GetHistory()` becomes a mixed stream of unrelated entries, making per-entity debugging impractical.

---

## ⚠️ Common Pitfalls

1. **Forgetting `DebuggingEnabled`** — You call `Log(...)` and see nothing in the console. Check `Settings.Logger.DebuggingEnabled` is `true` and `MinimumLoggingLevel` is high enough for your level. History is still written; inspect `GetHistory()` to confirm the entry exists.

2. **`ERROR` level does not throw** — `Logger:Log({ Level = "ERROR", ... })` calls `warn()`, not `error()`. Execution continues. If you need to halt, you must call `error()` separately after logging.

3. **`SetMinimumLoggingLevel` is global** — It mutates `Settings.Logger.MinimumLoggingLevel` which is shared. Calling it in one logger instance changes the filter threshold for every other logger in the process.

4. **History is a live reference** — `GetHistory()` returns the internal table. Writing to it (e.g. `history[1] = nil`) corrupts the logger's state. Copy it if you need to process it: `table.clone(log:GetHistory())`.

5. **Auto-detected source may be `nil`** — If `Logger.new({})` is called from a context where `debug.info` cannot resolve a path (e.g. inside an Actor), `self.Source` is `nil`. Always pass `Name` explicitly in Actor scripts.

---

## 🔗 See Also

- [Settings](API-Settings) — `Logger.DebuggingEnabled` and `Logger.MinimumLoggingLevel` defaults
- [BaseEntity](API-BaseEntity) — `entity:Log(params)` convenience wrapper that uses the entity's internal Logger instance
- [Best Practices](Best-Practices) — guidelines on logging verbosity in production
- [Glossary](Glossary) — definitions for `OperationId`, `LogEntry`, `circular buffer`
