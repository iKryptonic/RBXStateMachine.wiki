# API: Factory

Derived from the in-repo cheatsheet (`FSM/README.md`).

## 🧩 Factory

The registry compiler used by `Orchestrator:RegisterComponents()`.

You typically don’t call Factory methods directly unless you’re building tooling, debugging registry compilation, or doing advanced dynamic class loading.

The Orchestrator uses Factory to compile registry definitions into runtime-friendly class tables and then exposes them on `shared.Entity.*` and `shared.StateMachine.*`.

| Method | Signature | Description |
| :--- | :--- | :--- |
| `Get` | `(typeName: string, name: string): any` | Returns a compiled class table or throws. |
| `GetAll` | `(typeName: string): any` | Returns the compiled class table map (do not mutate). |
| `LoadSubclasses` | `(): ()` | Requires any ModuleScripts found alongside registries (implementation modules). |
---

## Use Cases

### ✅ Best Use Cases
*   **Development Tools**: Building admin panels or debug UIs that list all registered classes.
*   **Dynamic Loading**: Runtime class discovery for plugin systems.
*   **Testing Infrastructure**: Validating that all expected classes were registered.
*   **Code Generation**: Building meta-programming tools that inspect the registry.

### 💡 Suggested Use Cases
*   **Documentation Generation**: Automatically generating API docs from registries.
*   **Migration Tools**: Building scripts to upgrade registry definitions.
*   **Validation**: Checking registry completeness and consistency.

### ❌ Poor Use Cases
*   **Runtime Entity Creation**: Use `Orchestrator.CreateEntity()` instead of Factory.Get().
*   **Modifying Classes**: Mutating returned class tables (breaks shared definitions).
*   **Before Registration**: Calling Factory methods before RegisterComponents() completes.
*   **Production Logic**: Using Factory in normal gameplay code (abstraction leak).
*   **Client Authority**: Relying on client-side factory calls for game logic.