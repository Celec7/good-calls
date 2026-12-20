---
name: performance
description: Use when behavior is correct but latency, throughput, memory, CPU, or resource use is unacceptable, or when evaluating or verifying a performance optimization.
---

# Performance

This skill is guidance, not a script. Prove a user-visible performance result with a representative baseline and measurement. Local benchmarks and line-count reductions are not proof.

## When not to use

- Wrong behavior or an unclear failure cause. Use [debug](../debug/SKILL.md).
- Flaky tests and resource isolation. Use [test-reliability](../test-reliability/SKILL.md).
- Removing complexity for maintainability. Use [simplify](../simplify/SKILL.md).

## Inputs and authorization

- **Required:** the user-visible operation and metric, a representative workload and scale, the environment and runtime target, and an existing baseline or an explicit statement that it is absent. If missing, report the gap.
- **Authorization:** diagnosis-only reports findings; optimize only when authorized. Do not add benchmark or profiling dependencies, or persistent instrumentation, without permission.

## Method

- Define the endpoint and workload: distinguish latency, throughput, memory, CPU, and network; state input size, concurrency, environment, success criterion, and the user-visible operation. Include realistic limits, not only a toy case.
- Measure before changing: capture a baseline under the same environment, workload, and inputs; take repeated samples and record conditions and variance. If no measurement is possible, report the limit and do not claim improvement.
- Isolate and profile the suspected work; confirm the hot path is exercised; change one causal factor at a time. Component measurements supplement end-to-end evidence; use a negative control or revert check to attribute the gain.
- Prefer lower-risk data-structure or algorithm changes before micro-optimization. Compare total cost including code complexity, deployment, maintenance, and residual glue. Reject a change with no end-to-end gain or complexity that does not pay for itself. Preserve correctness, limits, error handling, cancellation, security, and contracts.
- Report measured before/after values with workload, environment, hardware or runtime, and sample conditions. Never claim per-repository counterfactual savings without a baseline; benchmark averages are not current-repository facts. State unmeasured cases and regressions.
- Link [debug](../debug/SKILL.md) for wrong behavior, [simplify](../simplify/SKILL.md) for removing complexity, and [test-reliability](../test-reliability/SKILL.md) for noisy benchmark or test environments.

## Binding

- Benchmark or profiling entry point
- Representative workload and data source
- Target hardware and runtime matrix
- Production metric source

## Validate and report

- Rerun the endpoint and affected correctness checks under the same conditions; report before and after measurements, variance, complexity tradeoff, and unverified or blocked cases.

## References

- [Measurement patterns](references/measurement-patterns.md)
- [Worked examples](references/examples.md)
