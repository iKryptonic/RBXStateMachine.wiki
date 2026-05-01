# Testing & Validation

> **Current Status**: The test suite is under development. This page documents the testing strategy and patterns.

<details>
<summary>🔰 <b>Beginner: Why testing matters for game frameworks</b></summary>

**Without tests**:
```lua
-- You make a change to BaseEntity
function BaseEntity:UpdateEntity()
    -- Oops, you broke replication
end

-- 3 weeks later in production:
-- "Why aren't doors syncing to clients anymore?!"
```

**With tests**:
```lua
-- Make the same change
function BaseEntity:UpdateEntity()
    -- ...
end

-- Run tests immediately:
-- ❌ FAILED: EntityReplication test
--    Expected: Client received update
--    Got: nil

-- You catch the bug before shipping!
```

**Benefits**:
- Catch regressions early
- Safe refactoring (if tests pass, behavior is preserved)
- Documentation (tests show how the API should be used)
</details>

<details>
<summary>💡 <b>Intermediate: Testing strategy for game code</b></summary>

RBXStateMachine should use a layered testing approach:

**Unit tests** (fast, isolated):
- Test individual components in isolation
- Mock dependencies (fake DataStore, fake RemoteEvents)
- Example: Does `BaseEntity:UpdateEntity()` stage changes correctly?

**Integration tests** (realistic, slower):
- Test multiple components working together
- Use real framework services (Scheduler, Orchestrator)
- Example: Does creating an entity + FSM + running scheduler execute state logic?

**E2E tests** (full workflow):
- Test complete user scenarios
- Server + Client interaction
- Example: Does changing entity.Health on server update client UI?

**Trade-off**: Unit tests are fast but less realistic. E2E tests are realistic but slow.
</details>

---

## 🧪 Test Suite Status

The framework comes with test fixtures and utilities in the `FSM/Tests/` folder for manual validation:

- **Unit Tests**: Individual component behavior validation
- **Integration Tests**: Multi-component interaction verification  
- **E2E Tests**: Full server-client workflows
- **Fixtures**: Mock entities (DummyEntity, DummyFSM) and test registries
- **Mocks**: Mock helpers for DataStore and other services

### Running Manual Tests

To validate the framework in your project:

1. **Create a test script** (ServerScript in workspace)
2. **Initialize the framework** with test registries
3. **Execute test scenarios** and verify outputs
4. **Check logs** for any errors or unexpected behavior

Example:
```lua
-- ManualTest.server.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.RBXStateMachine)

-- Install fixtures into ReplicatedStorage/Entity and /StateMachine
local FixturesSetup = require(FSM.Tests.Fixtures.Setup)
local result = FixturesSetup.Install()
assert(result.Ok, result.Reason)

-- Initialize (will compile registries from ReplicatedStorage/Entity and /StateMachine)
FSM.Orchestrator:RegisterComponents()

-- Create test entities
local testEntity = FSM.Orchestrator.CreateEntity({
	EntityClass = "DummyEntity",
	Context = { Instance = Instance.new("Folder") },
})

-- Verify behavior
assert(testEntity.Active == true, "Entity should be active")
print("✓ Manual test passed")
```

---

## 💡 Contributing Tests

When adding new features to the framework, include validation:

1. **Create a test scenario** in a separate script
2. **Document expected behavior** with comments
3. **Verify on both Server and Client** (for replication)
4. **Check DataStore integration** (for persistence)
5. **Validate performance** (especially for Scheduler)

### Test Organization

```
FSM/
├─ Tests/
│  ├─ Unit/              ← Individual component tests
│  ├─ Integration/       ← Multi-component tests
│  ├─ E2E/               ← Full workflow tests
│  ├─ Fixtures/          ← Mock entities & registries
│  ├─ Mocks/             ← Mock services
│  ├─ TestBase.luau      ← Shared testing utilities
│  └─ TestRunner.luau    ← Test orchestration
```

---

## 📝 Writing Validation Code

Create tests by verifying component behavior:

```lua
-- ValidateBaseEntity.server.luau
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local FSM = require(ReplicatedStorage.RBXStateMachine)

FSM.Orchestrator:RegisterComponents()

-- Test 1: Schema validation
print("Test: Schema validation...")
-- The framework auto-discovers entity modules from ReplicatedStorage/Entity/.
-- For ad-hoc validation, prefer writing a small fixture registry + implementation module,
-- then install it into ReplicatedStorage and call RegisterComponents().

-- Example (using existing compiled entity):
local entity = FSM.Orchestrator.CreateEntity({
	EntityClass = "DummyEntity",
	Context = { Instance = Instance.new("Folder") },
})

-- Should work
entity.Health = 100
assert(entity.Health == 100, "Should accept valid type")

-- Should fail
local success, error = pcall(function()
    entity.BadProperty = "invalid"  -- Not in schema
end)
assert(not success, "Should reject unregistered properties")

print("✓ Schema validation passed")

-- Test 2: Replication
print("Test: Replication...")
entity.Health = 50
entity:UpdateEntity()
-- Verify on client via RemoteEvent listeners
print("✓ Replication test passed")
```

---

## 🔍 Validation Checklist

Before shipping changes:

- [ ] **Unit behavior**: Each component works in isolation
- [ ] **Integration**: Components work together correctly
- [ ] **Replication**: Server changes replicate to clients
- [ ] **Persistence**: DataStore save/load works
- [ ] **Performance**: Scheduler respects frame budget
- [ ] **Cleanup**: OnCleanup() releases all connections
- [ ] **Edge cases**: Destroyed entities, nil values, etc.

---

## 📚 Test Resources

The test infrastructure within `FSM/Tests/` includes:

- **Fixtures**: `DummyEntity` and `DummyFSM` — minimal entity/FSM definitions for testing.
- **Mocks**: Mock helpers for `DataStoreService`, `RemoteEvent`, and other Roblox services.
- **TestBase**: Shared utilities for setup, teardown, and assertion helpers.
- **TestRunner**: Manual test orchestration script for running validation suites.

See the [API Types](API-Types) page for the type definitions used in test assertions, and the [API Reference](API-Reference) for method signatures you'll verify against.

---

> [!TIP]
> Tests don't have to be automated. Manual validation scripts in Studio work great for catching regressions.

---

## 🔗 See Also

- [API: Types](API-Types) — type definitions used in test assertions
- [API Reference](API-Reference) — method signatures validated by the test suite
- [Debugging](Debugging) — diagnostic strategies complementary to writing tests
- [Best Practices](Best-Practices) — patterns that make components easy to test
- [Examples & Cookbook](Examples) — working patterns whose behavior tests verify
