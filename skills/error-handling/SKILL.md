---
name: error-handling
description: Use when designing or reviewing failures, recovery, retries, background tasks, state guarantees after failure, and user-visible error reports.
---

# Error Handling

This skill is guidance, not a script. Define failures, their owners, and what remains safe after failure.

## When not to use

- Diagnosing a wrong behavior or a failure with an unclear cause. Use [debug](../debug/SKILL.md).
- Test isolation for asynchronous cleanup and teardown. Use [test-reliability](../test-reliability/SKILL.md).
- The wording of a report. Use [prose-standard](../prose-standard/SKILL.md).

## Inputs and authorization

- **Required:** the failure path or operation in scope. If it is missing, report it and stop.
- **Authorization:** a review is read-only. Change behavior only when the task asks for a fix. A behavior or compatibility change needs renewed alignment.

## Method

### Classify the failure

Separate an expected failure from an unexpected defect. Locate the broken promise: producer, consumer, or unchecked external input at a boundary. Expected failures need declared types, stable discriminants, and handling-relevant details; reuse the project's error conventions and preserve causes. Never route handling by parsing messages. Unexpected defects may stay plain errors; containment must never turn them into success.

Prefer one error class per owning domain; a new class earns its place when callers catch by type or structured fields matter. Stable machine codes name consumer actions. Preserve structured identity (`name`, machine code) and cause across process or worker boundaries and reconstruct the failure there; do not pass only display messages. Convert foreign dependency or native failures into the owning domain's error with the original cause; keep vendor numeric codes in the message, not the machine code. Persisted or externally observed codes are compatibility promises; renaming or reclassifying needs compatibility handling.

### Define the owner, containment, and guarantees

For each failure, name the handling owner and the reporting owner. State the guarantees after failure: valid, absent, partial, committed, or unknown effects, and who cleans up. Background work carries the same obligations.

### Catch, recover, or stop

Catching limits exception propagation, not mutation. Only the affected state's owner can establish safe continuation. Otherwise stop dependent work, discard invalid state or instances, or escalate. Logging alone is not recovery.

Ignoring a caught failure is valid only when every possible failure leaves the owner state valid and no caller can act on it. Keep the try scoped to one operation; name the expected failure; record why safety holds. When accepting only part of a failure class, test by type or code and rethrow the rest. Cancellation is a distinct failure; cleanup failures keep their own identity instead of being folded into cancellation.

Retries require safe repetition, cancellation, and an explicit owner. Finite operations need budgets; continuing supervision needs lifecycle ownership and observable degradation. Never claim success, rollback, or safe retry without the guarantee.

### Report visibly

Every final report needs a readable summary, the affected operation, and a safe next action. Localize through the receiving application's mechanism; keep sensitive internals out of user-facing text. An untrusted state or unknown outcome must be visible through the UI or default-enabled accessible logs, naming impact, uncertainty, disposition, and the safe next step. Persistent invalid state needs persistent visibility. A reporting failure needs an independent fallback.

## Validate and report

- Verify the resulting state and the visible outcome, not merely that an exception was caught.
- Add or run the focused regression for the changed failure path.
- Report the owner, the guarantees, and any outcome you could not verify.

## References

- [Anti-patterns and worked cases](references/examples.md)
