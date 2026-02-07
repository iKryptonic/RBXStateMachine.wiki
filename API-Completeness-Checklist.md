# API Completeness Checklist

Maintenance tracker for documentation parity.

> [!IMPORTANT]
> **Re-audit update (2026-02)**: The checklist below was previously marked complete, but a code-driven audit found several documentation mismatches. A current-status section is appended (no information removed).

---

## 🏛️ The 4 Pillars
- [x] **Orchestrator**: [Audited - All network methods & params included]
- [x] **BaseStateMachine**: [Audited - WaitSpan & Sub-Machines included]
- [x] **BaseEntity**: [Audited - Locking & Transactions included]
- [x] **Scheduler**: [Audited - Aging & Heap included]

---

## 🔧 Sub-Systems
- [x] **Signal**
- [x] **BehaviorTree**
- [x] **DataStoreHandler**
- [x] **EntityPersistence**
- [x] **Settings**
- [x] **Types**

---

## 🚀 Guides
- [x] **Architecture**
- [x] **Getting Started**
- [x] **Quick Start**
- [x] **Registration**
- [x] **Best Practices**
- [x] **Debugging**
- [x] **Versioning**
- [x] **Testing**
- [x] **Sidebar**

---

## ✅ Current audit status (2026-02)

### Highest-risk mismatches that were corrected in the wiki

- Orchestrator bootstrap flow (Factory-based; fixed folders; no `RegisterComponents` params)
- Scheduler startup requirement (`:Start()` is required; orchestrator does not auto-start it)
- Remote security claims (entity command dispatch has no built-in permission checks)
- BaseEntity cleanup hook name (`Cleanup`, not `OnCleanup`) and `UpdateEntity` failure mode (logs + returns `false`)
- BaseStateMachine WaitSpan + legacy cleanup-return semantics

### Remaining work (tracked)

- Expand the Types reference page to match `FSM/Orchestrator/Core/Types.luau` exactly.
- Spot-check smaller reference pages for drift (e.g., DataStoreHandler / EntityPersistence wording).
