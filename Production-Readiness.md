# Production Readiness

Guidance for shipping the rewritten RBXStateMachine framework safely.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects the current runtime plus the recent OSS-hardening changes in Factory, BaseStateMachine, NetworkManager, Scheduler, and ServiceManager.

---

## 🎯 Overview

The rewrite hardened the framework in several places:
- invalid constructor inputs are validated defensively
- duplicate IDs produce warnings instead of silent confusion
- deferred `OnEnter` work is guarded against stale states
- network debug payloads are sanitized and bounded
- snapshot/history buffers are capped for observability without unbounded growth

---

## 🔒 Security checklist

- [ ] Validate every `RegisterEntityCommandCallback` handler.
- [ ] Validate every `RegisterServerRequestCallback` handler.
- [ ] Only mark fields `Replicate = true` if clients truly need them.
- [ ] Keep `Settings.ServiceManager.Enabled = false` in production.
- [ ] Do not expose developer dashboard APIs to untrusted gameplay code.

---

## 🧱 Hardening changes worth knowing

### Factory duplicate-ID warnings
`CreateEntity()` and `CreateStateMachine()` now warn and return the existing instance when IDs collide. New params are not applied.

### Constructor validation
Bad `Context` values are normalized to `{}` and invalid `Priority` values are clamped to a safe positive integer.

### Deferred stale-state guard
Deferred state entry work now checks:
- machine still active
- active state still matches
- transition ID still matches

This prevents old `OnEnter` work from mutating a newer state after rapid transitions.

### Sanitized debug payloads
Remote/event telemetry stores bounded `ArgsStruct` payloads rather than dumping arbitrary nested tables into the dashboard.

### Bounded snapshot buffers
ServiceManager's server-side FSM shadow registry and recent-call buffers are capped to avoid unbounded memory growth in long-running servers.

---

## ⏱️ Timing guidance

- prefer `ScheduleTransition()` over hand-written `task.delay` inside states
- use `Timeout` + `OnTimeout` for state-owned deadlines
- keep `WaitSpan` for compatibility or self-reentry patterns

This reduces stale closure bugs and makes timing easier to inspect in the dashboard.

---

## 🖥️ ServiceManager in production

Treat ServiceManager as a development tool only.

Recommended pattern:
- server still boots normally with `RegisterComponents()`
- production clients do **not** call `StartServiceManager()`
- keep the feature disabled in shipped settings

---

## 📡 Observability checklist

- [ ] log important failures at `ERROR` so they are easy to filter
- [ ] connect critical FSM `Failed` signals
- [ ] use the dashboard in staging/load tests, not only local Studio tests
- [ ] verify remote payloads in the `NETWORK` dashboard before release

---

## 🚦 Shutdown checklist

- [ ] save persistent entities during shutdown
- [ ] cancel active FSMs cleanly
- [ ] delete entities so cleanup hooks run
- [ ] avoid long-yield teardown handlers

---

## 🔗 See Also

- [Best Practices](Best-Practices)
- [Debugging](Debugging)
- [API: ServiceManager](API-ServiceManager)
- [API: NetworkManager](API-NetworkManager)
