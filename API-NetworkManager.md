# API: NetworkManager

`NetworkManager` owns the framework remotes, request routing, entity command transport, and remote/event-bus telemetry.

> [!IMPORTANT]
> **Docs audit note (2026-05)**: This page reflects `FSM/Orchestrator/Core/NetworkManager.luau` and the Orchestrator wrapper surface.

---

## 🎯 Overview

You normally use NetworkManager through `Orchestrator` methods, but its dashboard-facing telemetry changed in the rewrite.

The system now stores **two parallel argument views** for remote/event activity:
- `Args` — a compact inline string for list rows
- `ArgsStruct` — a sanitized structured payload for click-to-expand drill-downs

This is what powers the ServiceManager NETWORK view.

---

## 🔌 Remotes

| Remote | Type | Direction | Purpose |
| :--- | :--- | :--- | :--- |
| `OrchestratorEvent` | `RemoteEvent` | Client → Server | async server requests |
| `OrchestratorFunction` | `RemoteFunction` | Client → Server | sync request/response |
| `EntityUpdateEvent` | `RemoteEvent` | Server → Clients | replicated entity deltas |
| `EntityCommandEvent` | `RemoteEvent` | both | entity commands + lifecycle broadcasts |

---

## 🧾 Args formatting improvements

### `formatArgs(packed)` / inline preview
The legacy exported `formatArgs` function now returns the improved inline preview form.

Examples:
- strings are quoted
- numbers and booleans stay inline
- tables are summarized as `{k=v, k2=v2, +N}` instead of plain `{table}`
- extra args beyond the preview limit are shown as `...+N`

Only the first **4** arguments are rendered into the inline preview.

### `ArgsStruct`
For remote history and EventBus recent calls, NetworkManager also stores a structured copy:

- up to **8** arguments
- table depth capped at **4**
- table breadth capped at **16** keys per level
- extra args are reported with `truncated`

This is exposed as `ArgsStruct` in recent-call rows.

### RichText-safe type markers
Unknown types are rendered with square brackets such as:
- `[userdata:Part]`
- `[function]`
- `[table]`

Square brackets are used intentionally so dashboard text does not collide with RichText parsing.

---

## 📡 Telemetry storage

### Remote stats
`trackRemoteCall()` stores per-remote buckets like:
- `Count`
- `LastFired`
- `RecentCalls`

Each recent call stores:
- `Time`
- `Direction`
- `Args`
- `ArgsStruct`

Recent-call history is capped at **30** entries per bucket.

### EventBus stats
EventBus firing uses the same dual representation (`Args` + `ArgsStruct`) for recent calls.

---

## 🔧 Orchestrator-facing API

| Method | Layer | Summary |
| :--- | :--- | :--- |
| `RegisterServerRequestCallback(name, handler, isAsync?)` | Server | register named RPC |
| `RegisterEntityCommandCallback(entityId, command, handler)` | Shared | register entity command |
| `ServerRequest(name, ...)` | Client | sync request |
| `ServerRequestAsync(name, ...)` | Client | async request |
| `ServerCommandEntity(entityId, command, ...)` | Client | entity command to server |
| `BroadcastEntityCommand(requestType, entityId, ...)` | Server | command to all clients |
| `RegisterEventBus(name)` | Shared | create/get bus |
| `GetEventBus(name)` | Shared | read bus |
| `FireEventBus(name, ...)` | Shared | fire bus |
| `AwaitEventBus(name, timeout?)` | Shared | wait for bus |
| `UnregisterEventBus(name)` | Shared | drop bus |

---

## ⚠️ Notes

- request/command handlers still need app-level validation; the framework does not grant permissions automatically
- `ArgsStruct` is for observability, not authoritative transport
- heavily nested payloads are intentionally summarized/truncated in telemetry

---

## 🔗 See Also

- [API: Orchestrator](API-Orchestrator)
- [API: ServiceManager](API-ServiceManager)
- [Debugging](Debugging)
