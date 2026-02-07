# Production Readiness

This page documents the most important production-facing constraints and safety guidance for RBXStateMachine.

> [!IMPORTANT]
> **Docs audit note (2026-02)**: This guidance reflects the current implementation in `FSM/Orchestrator/init.luau`.

---

## 🔒 Remote Security (Critical)

RBXStateMachine ships with a ServiceManager RemoteFunction and several RemoteEvents. Some of these pathways are intentionally generic and therefore **not safe by default** if you accept arbitrary client input.

### What is and is not permission-checked

- **Scheduler remote actions** are admin-gated via `Scheduler:CheckAdmin(player)`.
- **Entity commands** (`Orchestrator.RegisterEntityCommandCallback` + client `ServerCommandEntity`) are **not** permission-checked by the framework.

### Required pattern: validate inside your handler

When you register a command handler, treat the payload as untrusted.

- Validate `Player` (ownership / proximity / team / whitelist)
- Validate arguments (types, ranges, rate limits)
- Validate entity state (server-authoritative invariants)

If you need a centralized permissions layer for all commands, that requires a framework fork (or a wrapper that enforces policy before invoking registered handlers).

---

## 🧩 Initialization Order

### The only required call

On both server and client:

- Call `Orchestrator:RegisterComponents()` exactly once.

What it does:

- Auto-discovers entity and state-machine modules from `ReplicatedStorage/Entity/` and `ReplicatedStorage/StateMachine/`
- Populates `shared.Entity` and `shared.StateMachine`
- Requires all ModuleScripts in those folders (implementation attachment)
- Server: starts ServiceManager API and persistence wiring
- Client: attaches replication listeners and pulls an entity snapshot

### Scheduler is not auto-started

If you schedule tasks and expect them to execute, you must start the scheduler:

- `shared.FSM.Scheduler:Start()`

State machines do not depend on Scheduler ticks; BaseStateMachine has its own centralized Heartbeat loop.

---

## 💾 Persistence Expectations

- Persistence is opt-in per entity via `CreateEntity({ Persistent = true, PersistenceKey? = ... })`.
- Only schema fields marked `Persist` are serialized.
- DataStore access is throttled by `DataStoreHandler` (write-like operations are rate limited).

---

## 📈 Operational Guidance

- Prefer `UpdateEntity()` batch commits (set multiple properties, then commit once).
- Treat client entities as a read-only mirror of replicated fields.
- Use `Manage(...)` consistently and assume it cleans up on `Destroy()`, not on state transitions.

---

## ✅ Quick production checklist

- [ ] All client→server commands validate permissions and inputs
- [ ] Scheduler is started if used (`shared.FSM.Scheduler:Start()`)
- [ ] Entity schema marks only necessary fields `Replicate`
- [ ] Persistence keys are stable and scoped appropriately
- [ ] No long-lived locks without timeouts/failsafes

---

## 🔗 See Also

- **[Best Practices](Best-Practices)**: Recommended architectural patterns.
- **[Debugging & Logging](Debugging)**: Diagnostic strategies and tools.
- **[FAQ](FAQ)**: Common questions and error reference.
- **[Settings](API-Settings)**: Full configuration reference.
- **[Examples](Examples)**: Secure command handling example.
