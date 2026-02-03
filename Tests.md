



# Testing & Validation

We use **TestEZ** for behavior-driven development.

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

## 🧪 Running Tests
Sync the repo with **Rojo** and run:
```lua
TestEZ.TestBootstrap:run({ workspace.FSM.tests })
```

## 📝 Writing Specs
```lua
describe("BaseEntity", function()
    it("should reject non-schema properties", function()
        local e = BaseEntity.new({ Name = "T", Schema = { H = {Type="number"} } })
        expect(function() e.X = 1 end).to.throw()
    end)
end)
```
