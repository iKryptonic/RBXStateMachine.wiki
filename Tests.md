# Tests

How the current automated test suite actually works, where it lives, and how to add useful regression coverage.

> [!IMPORTANT]
> The real automated tests in this repository live under `FSM/Orchestrator/ServiceManager/Tests`, not `FSM/Tests`.

---

## 1. Current test layout

Source-of-truth paths:

```text
FSM/Orchestrator/ServiceManager/Tests/
├── Mocks/
├── Specs/
├── Helpers/
├── TestRunner.luau
└── RunAllTests.luau
```

The repository currently contains **17** `*.spec.luau` files under `Specs/`.

> [!NOTE]
> `17` is the number of spec files. The suite still contains many more individual test cases inside those files.

### What lives where

- **`TestRunner.luau`** → the lightweight in-game spec framework
- **`RunAllTests.luau`** → loads each spec module once, then executes the registered suite tree
- **`Specs/*.spec.luau`** → actual tests
- **`Mocks/`** → fake orchestrator/Nexus-style helpers for subsystem tests
- **`Helpers/`** → shared utilities for dashboard and component tests

---

## 2. How the test runner works

The current runner is a tiny spec framework with:

- `describe(name, fn)`
- `it(name, fn)`
- `test(name, fn)` alias
- `expect(actual)` matchers
- `register(fn)`
- `run()`
- `loadAndRun()`

### Core matcher surface

`expect(...)` currently supports matchers including:

- `toEqual`
- `toBe`
- `toBeNil`
- `toBeTruthy`
- `toBeFalsy`
- `toBeGreaterThan`
- `toBeGreaterThanOrEqual`
- `toBeLessThan`
- `toBeCloseTo`
- `toContain`
- `toHaveProperty`
- `toHaveLength`
- `toThrow`
- `never.<matcher>` negative assertions

### Example runner usage

```lua
local TestRunner = require(path.To.TestRunner)

TestRunner.describe("Math", function()
    TestRunner.it("adds numbers", function()
        TestRunner.expect(1 + 1).toEqual(2)
    end)
end)

local summary = TestRunner.run()
print(summary.Passed, summary.Failed)
```

---

## 3. How specs are discovered

`RunAllTests.luau` does exactly two important things:

1. finds `script.Parent.Specs`
2. requires every `ModuleScript` whose name matches `%.spec$`

Requiring a spec does **not** immediately run it. Instead, each spec registers its suite/cases with `TestRunner`, and then `TestRunner.loadAndRun()` executes the suite tree.

That means spec files should follow this pattern:

```lua
local TestRunner = require(script.Parent.Parent.TestRunner)

return TestRunner.register(function()
    TestRunner.describe("MyFeature", function()
        TestRunner.it("does something important", function()
            TestRunner.expect(true).toBeTruthy()
        end)
    end)
end)
```

---

## 4. How to run the suite in Studio

The test runner is designed for in-game execution.

A minimal server-side trigger looks like this:

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Orchestrator = require(ReplicatedStorage:WaitForChild("Orchestrator"))

Orchestrator:RegisterComponents()

local testsRoot = ReplicatedStorage.Orchestrator.ServiceManager.Tests
local RunAllTests = require(testsRoot.RunAllTests)
local summary = RunAllTests.run()

print("Passed:", summary.Passed)
print("Failed:", summary.Failed)
```

### Practical ways to run it

- from a temporary Studio test script
- from a command-bar helper in a development place
- from a dedicated test bootstrap experience synced with Rojo

---

## 5. What the current suite is good at

The current specs are especially valuable for regression-prone framework behavior such as:

- scheduler and dashboard interactions
- ServiceManager context switching
- console parsing and UI drill-downs
- stale data handling
- entity update/version edge cases
- state-machine lifecycle rules

The strongest tests in this codebase lock in exact behaviors that are easy to accidentally break during refactors.

---

## 6. Writing a new spec

Add a new file in:

```text
FSM/Orchestrator/ServiceManager/Tests/Specs/
```

using a name like:

```text
MyFeature.spec.luau
```

### Example

```lua
local TestRunner = require(script.Parent.Parent.TestRunner)
local expect = TestRunner.expect
local describe = TestRunner.describe
local it = TestRunner.it

return TestRunner.register(function()
    describe("DoorEntity replication", function()
        it("tracks changed keys including nil clears", function()
            local changes = { Color = nil }
            local changedKeys = { "Color" }

            expect(changedKeys).toContain("Color")
            expect(changes.Color).toBeNil()
        end)
    end)
end)
```

### Good spec habits

- keep one behavioral contract per case
- prefer explicit assertions to “did not error” checks
- test the exact bug that once happened
- keep setup light unless you are intentionally writing an integration-style spec

---

## 7. Use mocks instead of full-world boot when possible

The test tree already includes mocks for subsystem-level tests.

This is the preferred approach when you want to test:

- dashboard rendering logic
- reactive store behavior
- command handling
- analytics or navigator decisions

without requiring a full gameplay world.

Mocks make tests:

- faster
- easier to isolate
- less dependent on unrelated runtime state

---

## 8. Suggested coverage areas for future specs

If you expand the framework, prioritize tests around:

### Entity behavior

- `Mutable = true` requirement for `UpdateEntity()`
- schema `Default` fallback behavior
- `InitialData` merge semantics
- pooled entity reset semantics
- version-gap warnings / nil-cleared key tracking

### FSM behavior

- `CreateStateMachine` auto-start behavior
- `ScheduleTransition` cancellation on state exit
- `Timeout` single-fire behavior
- `WaitSpan` same-state re-entry
- HFSM outcome propagation and cleanup

### Runtime / debugging behavior

- `RequestEntitySnapshot` bootstrap flow
- client `_pendingUpdates` buffering
- ServiceManager server polling cadence
- console command completion
- analytics rule triggers

---

## 9. Manual smoke tests still matter

The automated specs are strong, but you should still do a short Studio smoke pass for:

- end-to-end replication
- ServiceManager interaction
- visual entity updates
- real-world scheduler load

The easiest smoke setup is still the repository's shipped bootstraps:

- `test/main.server.luau`
- `test/Client.client.luau`

Those are not the formal automated suite, but they are excellent for verifying the framework is alive in a real Studio session.

---

## 10. Common outdated assumptions to avoid

### Outdated assumption: tests live under `FSM/Tests`

Current source-of-truth automated tests do not.

### Outdated assumption: the test runner is only a future plan

It already exists and is actively used by the spec files.

### Outdated assumption: manual validation is the whole test story

It is not. The repository already contains a real spec framework with suite discovery.

---

## Related guides

- [Debugging](Debugging)
- [Examples](Examples)
- [Best Practices](Best-Practices)
- [Production Readiness](Production-Readiness)
