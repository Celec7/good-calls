# Measurement patterns

Calibration for the measurement decisions in [SKILL.md](../SKILL.md). The shapes matter; adapt commands, tooling, and thresholds to the project's Binding.

## Benchmark design

- **Warm up** before sampling so caches, JIT compilation, connection pools, and lazy initialization reach steady state.
- **Repeat samples** and report the distribution: median and relevant quantiles, or mean with standard deviation. A single run is an anecdote.
- **Report variance** across samples. High variance may mean a noisy environment, an uncontrolled input, or an unstable improvement.
- **Pin the environment and inputs:** runtime version, hardware, CPU frequency policy if relevant, data set, input size, concurrency, and configuration. Change one of them only when the test is about that factor.
- **Avoid dead-code elimination:** make the result observable (consume, checksum, or store it) so an optimizing compiler or runtime cannot remove the measured work.
- **Compare like with like:** benchmark the changed operation with the same workload, environment, and data before and after.

## End-to-end versus component measurement

Measure the actual user-visible operation for the final claim. Component or microbenchmark results explain the mechanism and locate the hot path; they supplement end-to-end evidence, not replace it. A local win that disappears in the assembled endpoint is not a user-visible improvement. If only a component can be measured, report it as partial evidence and state the missing endpoint.

## Memory measurement

Measure the metric the complaint names: peak resident memory, retained heap after the operation, allocation rate, or object count. Distinguish live memory from allocation churn and from capacity reserved by a pool or cache. Measure after warmup and after a garbage-collection point if the runtime offers one, and state which. Compare both memory and latency when a cache or buffer trades one for the other.

## Negative control and revert checks

To attribute a gain to a specific change, confirm the work is actually exercised (profiling, counters, or an observable side effect) and use a negative control or revert check: revert the change or disable the branch under the same conditions and confirm the baseline returns. If the gain does not disappear on revert, another change or environment factor is responsible.

## Report shape

A complete performance report includes:

- **Operation and metric:** the user-visible operation, metric type, and success criterion.
- **Workload:** input size, data set, concurrency, and any realistic limits.
- **Environment:** hardware, runtime and version, configuration, and relevant platform settings.
- **Samples:** warmup, sample count, median or quantiles, and variance for baseline and change.
- **Attribution:** the single causal change, the hot-path evidence, and the negative control or revert check.
- **Limitations:** unmeasured cases, missing endpoints, blocked environments, and correctness checks run.

Without a baseline, report the missing measurement and mark the improvement unverified. Never fill the gap with an estimate from a different repository or workload.
