# API: Logger

Derived from the in-repo cheatsheet (`FSM/README.md`).

## 🪵 Logger

Structured logging with in-memory history.

Use `Logger` when you want consistent logs that can be queried later (in tests, dev tooling, or live debugging). Most components in this package use logging to explain why an operation failed (invalid state transition, schema mismatch, lock errors, etc.).

Tip: use `OperationId` to correlate logs across multiple calls (e.g. an entity ID or job ID).

| Method | Signature | Description |
| :--- | :--- | :--- |
| `new` | `(params: { Name: string? }): Logger` | Creates a new logger instance. |
| `Log` | `(params: { Level: "INFO"|"WARN"|"ERROR"|"DEBUG", Message: string, OperationId: string?, Data: any? }): ()` | Records a log entry. |
| `GetHistory` | `(): table` | Returns the recent log history. |

---

## Use Cases

### ✅ Best Use Cases
*   **Error Tracking**: Recording detailed error information with context for debugging.
*   **Operation Tracing**: Tracking complex multi-step operations using OperationId.
*   **Test Diagnostics**: Querying log history in unit tests to verify behavior.
*   **Production Monitoring**: Structured logging for runtime issue diagnosis.
*   **Audit Trails**: Maintaining records of important state changes and operations.

### 💡 Suggested Use Cases
*   **Performance Profiling**: Logging timing data for optimization analysis.
*   **Development Debugging**: Verbose logging during feature development.
*   **User Support**: Capturing detailed context for bug reports.
*   **Analytics**: Aggregating operational metrics and patterns.

### ❌ Poor Use Cases
*   **High-Frequency Logging**: Logging every frame or very frequent events (memory overhead).
*   **Sensitive Data**: Logging passwords, API keys, or personal information.
*   **Production Spam**: Excessive DEBUG/INFO logs in production (noise and performance impact).
*   **As State Storage**: Using logs as a data persistence mechanism.
*   **Client-Side Secrets**: Logging server-only information on clients.
