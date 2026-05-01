# Production Readiness

A practical checklist for taking RBXStateMachine from Studio demo to a safer shipped runtime.

> [!IMPORTANT]
> This page focuses on the current runtime's real behavior: scheduler-backed FSM execution, entity replication/versioning, dashboard tooling, persistence hooks, duplicate-ID handling, and server/client callback surfaces.

---

## 1. Production mindset

The framework is capable of shipping, but production safety comes from how you use it:

- choose IDs intentionally
- minimize replicated state
- validate server request boundaries
- keep hot paths lean
- keep debug tooling behind development gates
- observe failures through logs and lifecycle signals

A project becomes “production ready” when it is predictable under:

- load
- invalid inputs
- reconnects / delayed sync
- shutdown
- partial failures

---

## 2. Gate development-only tooling

ServiceManager is a powerful development surface, but it should not be treated as default player-facing UI.

### Recommended pattern

```lua
local RunService = game:GetService("RunService")

Orchestrator:RegisterComponents()

if RunService:IsStudio() then
    Orchestrator:StartServiceManager()
end
```

### Why gate it

- it exposes deep runtime inspection
- it performs polling and telemetry work
- it is best suited to Studio, QA, and staging workflows

### Settings note

`Core/Settings.luau` currently has:

```lua
ServiceManager = {
    Enabled = true,
}
```

For a shipped experience, consider disabling or wrapping this behind your own environment gate.

---

## 3. Treat server callbacks as trust boundaries

The Orchestrator and ServiceManager runtime expose server-side request/callback surfaces.

That means your gameplay layer should validate:

- caller authorization
- payload shape and types
- object ownership
- state preconditions
- rate limits / spam protection where appropriate

### Production rule

Never assume a client request is valid just because the framework delivered it cleanly.

---

## 4. Minimize what you replicate

Entity replication is one of the biggest production design levers.

### Good production habit

Mark `Replicate = true` only for fields clients genuinely need.

### Why it matters

- lower network cost
- smaller debugging surface
- fewer stale-client edge cases
- less accidental leakage of server-only state

### Add rate limits where state changes frequently

```lua
Replication = {
    Enabled = true,
    RateLimit = 20,
}
```

In the current runtime, that behaves like “about 20 sends per second max for this entity”.

---

## 5. Use stable IDs deliberately

Both `CreateEntity()` and `CreateStateMachine()` return the existing live instance when the requested ID already exists.

That is safer than silently creating duplicates, but it means you must choose IDs intentionally.

### Good patterns

- stable world object IDs: `Door_WestGate`
- stable player-owned IDs: `Player_12345_Inventory`
- ephemeral job IDs with scope: `Quest_12345_CloseDoor_001`

### Avoid

- reusing the same ID for logically different live objects
- assuming “new params will replace the old object” on duplicate ID

The factory explicitly warns that new `Context` / `InitialData` are **not** applied when it returns an existing instance.

---

## 6. Keep entity contracts explicit

### Mutating entities

If an entity commits staged changes, declare:

```lua
Mutable = true
```

### Schema discipline

Use schema for:

- authoritative gameplay state
- replicated data
- persistent data

Use context for:

- `Instance`
- runtime references
- helper objects
- non-serializable state

### Why this matters in production

Clean contracts make it much easier to reason about:

- what is replicated
- what is saved
- what can drift between server and client
- what can safely be reconstructed on reconnect

---

## 7. Design FSMs for observability and recovery

A production FSM should make failure understandable.

### Recommended practices

- use explicit terminal states where the workflow benefits from them
- call `Fail(reason)` with meaningful reasons
- connect `Completed` / `Failed` / `Cancelled` where the caller cares
- prefer framework-native timing (`ScheduleTransition`, `Timeout`) over ad-hoc timer closures

### Example

```lua
local job = Orchestrator.CreateStateMachine({
    StateMachineClass = "DoorStateMachine",
    StateMachineId = "DoorJob_001",
    Context = { DoorEntity = door, DesiredState = "Open" },
})

job.Failed:Connect(function(reason)
    warn("Door job failed:", reason)
end)
```

Production systems should not rely on “it probably worked.” They should have explicit outcome handling.

---

## 8. Profile before raising budgets

The current repo defaults to `FrameBudget = 0.015`. Do not treat that as a guarantee that every workload is safe.

Inspect:

- `TASKS`
- `PROFILER`
- `INSIGHTS`
- `PerformanceManager:GetStatsSnapshot()`

before increasing scheduler budget or promoting more machines to `Render`.

### Safer first moves

- lower FSM priority for non-critical logic
- cache expensive references
- reduce replicated fields
- split burst work across phases
- pool transient entities

---

## 9. Plan for sync gaps and reconnect-style timing

The client runtime already includes a `_pendingUpdates` buffer for entity updates that arrive before entity creation/snapshot sync completes.

That helps, but production code should still assume:

- client visuals may briefly lag behind server authority
- a reconnecting client may observe initial snapshot then deltas
- entity visuals should be reconstructible from current state, not only from the exact change history

### Good rule

`ApplyChanges()` should be able to make the visual/runtime layer consistent from the committed state it receives.

---

## 10. Persistence and shutdown discipline

If you use persistent entities, test the full lifecycle:

- creation
- mutation
- save
- reload
- teardown

### Shutdown checklist

- cancel active FSMs that should not survive world shutdown
- flush or save persistent entities where appropriate
- destroy entities so cleanup hooks run
- avoid teardown handlers that yield for a long time

---

## 11. Logging and alerting

The current logger supports `ERROR`, `WARN`, `INFO`, and `DEBUG`, filtered by `Settings.Logger.MinimumLoggingLevel`.

### Recommended production posture

- keep `ERROR` and `WARN` visible
- reduce `DEBUG` noise outside investigation sessions
- log failure boundaries, not every heartbeat
- treat repeated FSM failures as an operational signal, not just a console annoyance

### High-value places to log

- failed validation at server boundaries
- failed persistence operations
- impossible state transitions
- missing required runtime references
- repeated retry loops

---

## 12. Production checklist

### Bootstrap and tooling

- [ ] `RegisterComponents()` called on server and client
- [ ] ServiceManager gated to Studio/dev/staging only
- [ ] correct `ReplicatedStorage.Orchestrator` path in your project layout

### Entities and replication

- [ ] mutable entities explicitly declare `Mutable = true`
- [ ] only necessary schema fields replicate
- [ ] replication rate limits added where churn is high
- [ ] `ApplyChanges()` can safely rebuild current visual state

### FSMs and runtime

- [ ] IDs are stable and collision-safe
- [ ] lifecycle signals are connected where important
- [ ] priorities chosen intentionally
- [ ] timer logic uses native FSM timing primitives

### Operations

- [ ] profiling done under representative load
- [ ] persistence tested end to end
- [ ] shutdown/cleanup path exercised
- [ ] major failure paths logged and understandable

---

## Related guides

- [Best Practices](Best-Practices)
- [Debugging](Debugging)
- [Performance Tuning](Performance-Tuning)
- [Tests](Tests)
- [FAQ](FAQ)
