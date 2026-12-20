# Worked examples

Calibration for the decisions in [SKILL.md](../SKILL.md). Each case names the principle, not text to copy.

## Optimizing without a baseline

**Weak:** "This index should make the query faster, so the change is an improvement."

**Better:** define the user-visible query and metric, record a baseline on the same data and environment, apply the index, and measure the same endpoint with repeated samples and variance. If the endpoint cannot be measured, report the limit and keep the improvement unverified.

**Why:** a plausible optimization is not an observed result. Without a baseline, neither improvement nor regression can be claimed.

## Microbenchmark win with no end-to-end gain

**Weak:** "The serialization helper is 3x faster in a microbenchmark, so page load improved."

**Better:** measure the actual page or request endpoint before and after. A component win that is lost in rendering, I/O, or framework overhead does not justify new complexity. Reject the change when the endpoint shows no meaningful gain.

**Why:** component measurements explain the mechanism; the final claim needs end-to-end evidence.

## Caching that adds invalidation complexity

**Weak:** add a cache because it benchmarks faster, without tracing invalidation, staleness, memory growth, and cross-request ownership.

**Better:** measure the endpoint with realistic cache hit rates, then compare the cache's total cost: invalidation rules, stale-read risk, memory ceiling, lifecycle cleanup, and test surface. Keep the cache only when the end-to-end gain pays for that complexity.

**Why:** a cache trades latency for memory and invalidation complexity. The tradeoff must be measured and owned, not assumed.

## Memory versus latency tradeoff

**Weak:** "Latency improved by 40%," while peak memory rose sharply, or the reverse is left unmeasured.

**Better:** report both metrics for the claim. State the workload and whether the memory is retained, pooled, or allocated. Judge whether the tradeoff fits the target environment and limits.

**Why:** lowering latency by increasing memory may breach a capacity limit. The metric that improves does not excuse an unmeasured cost in another resource.

## Environment-mismatched speed claims

**Weak:** "25% faster" from a laptop run while production runs a different runtime, hardware, or data size.

**Better:** measure in the target environment or state the difference explicitly and mark the production claim unverified. Record runtime, hardware, configuration, and input scale with every number.

**Why:** performance numbers are only meaningful with their environment. A different machine or data scale can reverse the result.

## Counterfactual savings that cannot be claimed

**Weak:** "This change saves 40% CPU in every repository that adopts the skill."

**Better:** report only what was measured on the stated workload and environment. A benchmark average is not a current-repository fact, and a per-repository counterfactual saving is unverified without that repository's baseline.

**Why:** measured values carry conditions. Claiming savings for unmeasured repositories or workloads turns a local result into a fabricated baseline.
