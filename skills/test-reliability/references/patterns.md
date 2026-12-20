# Test reliability patterns

Concrete patterns for the decisions in [SKILL.md](../SKILL.md). Adapt them to the project's test runner; the shapes matter more than the exact API.

## Allocate resources atomically

Claim the resource with its owner's allocator, never by checking availability and binding later.

```ts
// Bind to an ephemeral port and read the assigned address.
const server = createServer(handler)
await new Promise<void>((resolve) => server.listen(0, '127.0.0.1', resolve))
const { port } = server.address() as AddressInfo

// A private, per-test root; the OS guarantees uniqueness.
const root = await mkdtemp(join(tmpdir(), 'suite-'))
```

Do not scan for a free port. Do not use a predictable shared path. Give a shared service a per-test namespace, and use exclusive creation when a path must not already exist.

## Contain process-global state

Treat `process.env`, `cwd`, fake timers, locale, module mocks, and global interception as exclusive mutable resources.

```ts
const had = Object.prototype.hasOwnProperty.call(process.env, 'HTTP_PROXY')
const prior = process.env.HTTP_PROXY
try {
  process.env.HTTP_PROXY = 'http://127.0.0.1:1'
  // exercise the behavior
} finally {
  if (had) process.env.HTTP_PROXY = prior
  else delete process.env.HTTP_PROXY
}
```

Capture absence as well as presence, restore the exact state, and register restoration immediately. Keep an `afterEach` fallback when failure before the local `finally` is plausible.

## Synchronize on facts

Wait for a readiness event, handshake, state transition, or owned promise. A sleep only makes time pass.

```ts
const ready = deferred<void>()
server.on('listening', () => ready.resolve())
await Promise.race([ready.promise, timeout(5_000)])
```

Use a timeout to bound the wait, never to make the assertion true. To place a race at a deterministic point, use a barrier or deferred promise rather than repetition.

## Dispose to quiescence

Register cleanup immediately after acquisition so an assertion failure still releases the resource. Calling `close()` or `kill()` is not complete teardown; await the owned completion signal.

```ts
try {
  // use the resource
} finally {
  await server.close()
  await Promise.all(children.map((child) => once(child, 'exit')))
}
```

When late completion is possible, prove that disposal prevents it from mutating another test.

## Make dates independent of the real clock

When retention, relative age, date grouping, DST, or year boundaries are under test, freeze the clock at a fixture instant and set the timezone and locale explicitly. Restore all three in teardown.

```ts
const hadTz = Object.prototype.hasOwnProperty.call(process.env, 'TZ')
const priorTz = process.env.TZ
try {
  process.env.TZ = 'UTC'
  // Install a fake clock at the fixture instant before importing or calling code.
  await clock.set('2024-02-29T23:30:00Z')
  // Assert against explicit fixture timestamps, not values derived from the real date.
} finally {
  await clock.restore()
  if (hadTz) process.env.TZ = priorTz
  else delete process.env.TZ
}
```

Never pair fixture timestamps with the uncontrolled real clock, and never commit expected values generated from the real date. Cover cutoff and boundary instants with separate fixtures instead of waiting for real time to pass.

## Budget timeouts across the lane, hooks, and inner waits

A test timeout can override rather than inherit the runner's lane budget. Budget setup, the test, teardown, and any inner wait together under the lane limit.

```ts
// Lane budget: 30s. Do not override a per-test timeout above the lane budget.
const testTimeout = 20_000
const innerTimeout = 8_000
const outerWait = 12_000 // exceeds and bounds the inner timeout

// The inner operation fails first; the outer wait reports it before teardown must run.
await withTimeout(operation(), innerTimeout)
await waitForCompletion({ timeout: outerWait })
// teardown shares the same lane budget
```

If the runner's timeout is overridden, configure hooks under the same budget; otherwise the lane kills the job during teardown. When testing a timeout, the outer wait must exceed and bound the inner timeout so the inner failure is observed. Timeouts bound waits; they do not make assertions true.

## Respect platform-owned semantics

- A restored `mtime` may not equal the value written (filesystem timestamp precision). Take the expected value from a fresh read when the assertion depends on it.
- Environment variable names are case-insensitive on Windows, so two casings are one entry.
- File handles release asynchronously on Windows; a rename or remove may need a bounded retry.
- POSIX permissions and signals have no Windows equivalent; skip such a case explicitly with the reason rather than weakening it everywhere.

## Prove the mechanism

- Global mutation: show exact restoration.
- Lifecycle: show completed teardown and the absence of late side effects.
- A race: show controlled overlap with a barrier.
- A shared host resource: run independent processes concurrently when cross-process isolation is the fix.
- A new guard: introduce the rejected case and observe the intended failure.

Stress runs supplement these observations; they do not replace them.
