# Testing & Validation

> **Prerequisites**: Familiarity with [Getting Started](Getting-Started) and basic framework usage.

The stability of RBXStateMachine is maintained through a rigorous suite of unit and integration tests. We use a **Spec-style** testing pattern.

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
-- ❌ FAILED: EntityReplication.spec.luau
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

RBXStateMachine uses a layered testing approach:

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

## 🏗️ Testing Environment

**Required tools**:
1.  **Rojo**: For syncing the codebase into Roblox.
2.  **TestEZ**: The standard Roblox testing framework.

**Installation** (if not already set up):
```bash
# Install Rojo (from rojo.space)
# Add TestEZ to your project dependencies
```

---

## 🧪 Running the Tests

Tests are located in the `tests/` directory (inside the FSM folder structure).

### Quick Test Run

**In Roblox Studio**:
1. Open a baseplate or your game
2. Sync the framework using Rojo
3. Open the Command Bar (View → Output → Command Bar)
4. Run:

```lua
local TestEZ = require(ReplicatedStorage.Packages.TestEZ)
TestEZ.TestBootstrap:run({ workspace.FSM.tests })
```

**Expected output**:
```
✓ BaseEntity.spec
  ✓ Initialization
    ✓ should assign unique ID
    ✓ should validate schema
  ✓ UpdateEntity
    ✓ should commit staged changes
    ✓ should replicate to clients

48 passed, 0 failed
```

<details>
<summary>🔰 <b>Beginner: Running specific tests</b></summary>

**Run only entity tests**:
```lua
TestEZ.TestBootstrap:run({ workspace.FSM.tests.Unit.Test_BaseEntity })
```

**Run integration tests**:
```lua
TestEZ.TestBootstrap:run({ workspace.FSM.tests.Integration })
```

**Run E2E tests** (requires server + client):
```lua
-- Server script
TestEZ.TestBootstrap:run({ workspace.FSM.tests.E2E.Test_E2E_Server })

-- Client script (LocalScript)
TestEZ.TestBootstrap:run({ workspace.FSM.tests.E2E.Test_E2E_Client })
```
</details>

---

### What We Test

#### 1. Logical Consistency
Ensuring `ChangeState` doesn't skip `OnLeave` methods.

**Example test**:
```lua
it("should call OnLeave before OnEnter", function()
    local exitCalled = false
    
    fsm:AddState("A", function() end, {
        OnExit = function() exitCalled = true end
    })
    fsm:AddState("B", function() end)
    
    fsm.State = "A"
    fsm.State = "B"
    
    expect(exitCalled).to.equal(true)
end)
```

#### 2. Replication Accuracy
Validating that only `Replicate = true` fields arrive on clients.

**Example test**:
```lua
it("should only replicate marked fields", function()
    local entity = CreateEntity({
        Schema = {
            Public = { Type = "number", Replicate = true },
            Secret = { Type = "number", Replicate = false }
        }
    })
    
    entity.Public = 10
    entity.Secret = 99
    entity:UpdateEntity()
    
    -- Simulate client receiving update
    local replicatedData = CaptureNetworkPayload()
    expect(replicatedData.Public).to.equal(10)
    expect(replicatedData.Secret).to.equal(nil)  -- Not sent
end)
```

#### 3. Persistence Integrity
Checking that serializing and deserializing returns identical data.

**Example test**:
```lua
it("should roundtrip entity data", function()
    local original = { Health = 100, Name = "TestNPC" }
    local serialized = EntityPersistence:Serialize(original)
    local deserialized = EntityPersistence:Deserialize(serialized)
    
    expect(deserialized.Health).to.equal(100)
    expect(deserialized.Name).to.equal("TestNPC")
end)
```

#### 4. Performance Stability
Stress-testing the Scheduler with 1,000+ simultaneous tasks.

**Example test**:
```lua
it("should handle 1000 concurrent tasks", function()
    for i = 1, 1000 do
        Scheduler.Schedule(function()
            -- Lightweight work
        end, "task-" .. i)
    end
    
    -- Wait for all tasks to complete
    wait(2)
    
    expect(Scheduler:GetPendingTasks()).to.equal(0)
end)
```

---

## 📝 Writing a New Test (Spec Pattern)

A spec file (e.g., `BaseEntity.spec.luau`) describes the **Expected Behavior** of a component.

```lua
return function()
    local BaseEntity = require(script.Parent.BaseEntity)

    describe("Initialization", function()
        it("should assign a unique ID if none is provided", function()
            local entity = BaseEntity.new({ Name = "Test" })
            expect(entity.Id).to.be.ok()
            expect(#entity.Id).to.be.at.least(10)
        end)
    end)

    describe("Property Guards", function()
        it("should throw an error when setting a non-schema property", function()
            local entity = BaseEntity.new({ 
                Name = "Test", 
                Schema = { Health = { Type = "number" } } 
            })
            
            expect(function()
                entity.Mana = 100 -- Not in schema
            end).to.throw()
        end)
    end)
end
```

---

## 🛠️ Validation Best Practices

1.  **Isolation**: Use a fresh `Orchestrator` instance for every test file.
2.  **Mocking**: Use "Mock DataStores" when testing persistence to avoid hitting live Roblox throttles.
3.  **Edge Case Testing**: Always test what happens when:
    *   An Entity is destroyed mid-transition.
    *   A Scheduler task errors.
    *   A DataStore save fails (triggers the retry logic).

---

## 📈 Current Coverage Status
We aim for **100% logic coverage**. Currently, every core method in the Orchestrator, BaseEntity, and BaseStateMachine has a corresponding spec test.

<details>
<summary>💡 <b>Intermediate: Coverage by module</b></summary>

| Module | Unit Tests | Integration Tests | E2E Tests | Coverage |
|--------|-----------|------------------|-----------|----------|
| BaseEntity | ✅ Complete | ✅ Complete | ✅ Complete | 100% |
| BaseStateMachine | ✅ Complete | ✅ Complete | ✅ Complete | 100% |
| Orchestrator | ✅ Complete | ✅ Complete | ✅ Partial | 95% |
| Scheduler | ✅ Complete | ✅ Complete | ❌ None | 90% |
| EntityPersistence | ✅ Complete | ✅ Complete | ❌ None | 90% |
| BehaviorTree | ✅ Complete | ✅ Partial | ❌ None | 85% |
| Signal | ✅ Complete | ✅ Complete | ❌ None | 100% |

**Next focus**: E2E coverage for Scheduler and EntityPersistence
</details>

---

## 🆘 Troubleshooting Tests

### "TestEZ not found" error

**Problem**:
```lua
TestEZ.TestBootstrap:run(...)
-- Error: attempt to index nil with 'TestBootstrap'
```

**Solution**: Install TestEZ
```bash
# If using Rojo + npm packages
npm install @rbxts/testez

# Or add to your dependencies manually
```

---

### Tests fail with "Orchestrator not initialized"

**Problem**:
```
❌ FAILED: Test_BaseEntity
   Error: Orchestrator:RegisterComponents must be called first
```

**Solution**: Tests require bootstrap setup
```lua
-- At the top of your test file
beforeAll(function()
    local Orchestrator = require(game.FSM.Orchestrator)
    Orchestrator:RegisterComponents({
        EntityFolder = game.FSM.Tests.Fixtures
    })
end)
```

---

### "DataStore request was throttled" during tests

**Problem**: Tests hitting real DataStore API limits.

**Solution**: Use mock DataStores
```lua
-- In test setup
local MockDataStore = require(game.FSM.Tests.Mocks.MockDataStore)

beforeAll(function()
    -- Replace real DataStore with mock
    _G.GetDataStore = function(name)
        return MockDataStore.new(name)
    end
end)
```

---

### Tests pass in Studio but fail in-game

**Problem**: Studio has different permissions than live servers.

**Common causes**:
- DataStore access disabled in Studio settings
- API services restricted
- Client-server timing differences

**Solution**:
1. Enable API services: Game Settings → Security → Enable Studio Access to API Services
2. Use mock services for client-server tests
3. Add wait times for network latency simulation

---

## 🎓 Writing Your Own Tests

<details>
<summary>🔰 <b>Beginner: Your first test</b></summary>

Create a new file: `MyFirstTest.spec.luau`

```lua
return function()
    local MyModule = require(script.Parent.MyModule)
    
    describe("MyModule", function()
        it("should return true", function()
            local result = MyModule.doSomething()
            expect(result).to.equal(true)
        end)
    end)
end
```

**Run it**:
```lua
TestEZ.TestBootstrap:run({ workspace.MyFirstTest })
```

**Expected output**:
```
✓ MyModule
  ✓ should return true

1 passed, 0 failed
```
</details>

<details>
<summary>💡 <b>Intermediate: Testing entity behavior</b></summary>

```lua
return function()
    local Orchestrator = require(game.FSM.Orchestrator)
    
    beforeAll(function()
        Orchestrator:RegisterComponents({
            EntityFolder = game.FSM.Tests.Fixtures
        })
    end)
    
    describe("DoorEntity", function()
        it("should open when unlocked", function()
            local door = Orchestrator.CreateEntity({
                EntityClass = "Door"
            })
            
            door.IsLocked = false
            door.IsOpen = false
            door:UpdateEntity()
            
            -- Simulate interaction
            door:TryOpen()
            
            expect(door.IsOpen).to.equal(true)
        end)
        
        it("should stay closed when locked", function()
            local door = Orchestrator.CreateEntity({
                EntityClass = "Door"
            })
            
            door.IsLocked = true
            door.IsOpen = false
            door:UpdateEntity()
            
            door:TryOpen()
            
            expect(door.IsOpen).to.equal(false)
        end)
    end)
end
```
</details>

---

> [!TIP]
> Use the [API Completeness Checklist](API-Completeness-Checklist) to see which modules are currently under-documented or need more test coverage.

**Contributing**: If you add new features, please include corresponding tests. See existing test files for patterns and examples.
