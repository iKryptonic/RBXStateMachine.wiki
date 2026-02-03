# Testing & Validation

The stability of RBXStateMachine is maintained through a rigorous suite of unit and integration tests. We use a **Spec-style** testing pattern.

---

## 🏗️ Testing Environment

To run tests, you must have the following tools installed:
1.  **Rojo**: For syncing the codebase into Roblox.
2.  **TestEZ**: The standard Roblox testing framework.

---

## 🧪 Running the Tests

Tests are located in the `tests/` directory. To run them in a live session:
```lua
local TestEZ = require(ReplicatedStorage.Packages.TestEZ)
TestEZ.TestBootstrap:run({ workspace.FSM.tests })
```

### What we test:
*   **Logical Consistency**: Ensuring `ChangeState` doesn't skip `OnLeave` methods.
*   **Replication Accuracy**: Validating that only `Replicate = true` fields arrive on clients.
*   **Persistence Integrity**: Checking that serializing and deserializing returns identical data.
*   **Performance Stability**: Stress-testing the Scheduler with 1,000+ simultaneous tasks.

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

> [!TIP]
> Use the [API Completeness Checklist](API-Completeness-Checklist) to see which modules are currently under-documented or need more test coverage.
