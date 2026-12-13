# Repository Architecture And Implementation Review

Review date: October 4, 2026

This document records a repository-level review of GeoChannel's backend,
browser client, shared packages, tests, deployment configuration, and
documentation. The review focused on correctness, security, failure behavior,
maintainability, and production scaling.

## Executive Summary

GeoChannel has a clear core model, useful operational documentation, bounded
SSE queues, tenant-aware Redis keys, and good unit coverage for its pure
helpers. The repository builds cleanly and its local unit suites pass.

The most important issues to address are:

1. Production dependency advisories in MapLibre and the Fastify dependency
   tree.
2. Missing longitude and latitude range validation during ingest.
3. An idempotency gap between Redis Stream writes and completion-record
   persistence.
4. Incorrect handling of SSE CRLF delimiters split across network chunks.
5. A stale token-request race in the viewport subscription hook.
6. A mismatch between request-level schema validation and per-event rejection
   behavior.

## Findings

### 1. Production Dependency Advisories

**Severity: Critical / High**

`npm audit --omit=dev` reports:

- A critical MapLibre GL JS XSS sanitizer advisory.
- High-severity advisories affecting Fastify, `find-my-way`, and `fast-uri`.

Relevant declarations:

- `web/package.json:22`
- `backend/package.json:17`

Exploitability depends on the code paths used by this application, but the
dependency tree should be updated before a production deployment. Fastify can
be updated within its current major version. The audited MapLibre remediation
requires a major-version upgrade and should receive focused map rendering and
browser regression testing.

### 2. Out-Of-Range Coordinates Are Accepted

**Severity: High**

The ingest parser checks only that longitude and latitude are finite numbers:

- `backend/src/lib/h3.ts:47`
- `backend/src/routes/ingest.ts:30`

The values are then passed to H3 at `backend/src/routes/ingest.ts:295`. H3
normalizes values outside valid geographic ranges into valid cells, while
GeoChannel retains and streams the original impossible coordinates. For
example, latitude `2000` and longitude `1000` produce a valid H3 cell instead
of an error.

Validate both the transport schema and domain parser using these bounds:

- Longitude: `-180` through `180`
- Latitude: `-90` through `90`

Add route and parser tests for boundary values, values just outside each
boundary, `NaN`, and infinities.

### 3. Ingest Idempotency Is Not Failure-Atomic

**Severity: High**

The ingest route reserves an idempotency key, writes events through a Redis
pipeline, and persists the completed idempotency response afterward:

- Pipeline creation: `backend/src/routes/ingest.ts:289`
- Pipeline execution: `backend/src/routes/ingest.ts:332`
- Completion record: `backend/src/routes/ingest.ts:349`
- Failure cleanup: `backend/src/routes/ingest.ts:366`

If the completion write fails, or the process stops after stream writes but
before completion persistence, the pending record is deleted or eventually
expires. Retrying the request can then duplicate events already written to one
or more streams. Partial pipeline failures create the same ambiguity.

Possible remedies:

- Perform reservation, stream writes, and completion transition in an atomic
  Redis Lua operation where command volume permits it.
- Add event-level deduplication keyed by tenant and stable event ID.
- Retain an indeterminate idempotency state after ambiguous failures and
  require reconciliation rather than immediately allowing a retry.
- If stronger semantics are intentionally out of scope, describe the current
  behavior as best-effort request deduplication rather than durable
  idempotency.

Failure-injection tests should cover connection loss before, during, and after
pipeline execution and completion persistence.

### 4. SSE Parsing Can Stall On Split CRLF Delimiters

**Severity: Medium**

The reusable client normalizes CRLF within each received network chunk in
`packages/client/index.js:111`, then searches the accumulated buffer for
`\n\n` at line 112.

If a valid `\r\n\r\n` delimiter is split so that a chunk ends with `\r`, the
normalization does not see a complete CRLF pair. The reconstructed buffer
retains CR characters and the parser never finds its expected delimiter.

Replace the hand-written framing logic with a tested incremental SSE parser,
or normalize complete logical lines while preserving a possible trailing
carriage return between reads. Tests should split LF, CRLF, and CR delimiters
at every possible byte boundary.

### 5. Stale Token Requests Can Disrupt A New Subscription

**Severity: Medium**

`web/src/features/channels/useViewportChannelStream.ts` verifies its request
sequence before token minting at line 237 and after successful minting at line
285. Error paths between lines 260 and 280 call `scheduleReconnect` without
checking whether the request is still current.

The token `AbortController` is local and is not aborted when the viewport is
replaced or the component is cleaned up. A slow failure from an obsolete
viewport can therefore close a newer stream and schedule an unnecessary
reconnect.

Store the token controller alongside the channel controller, abort both during
replacement and cleanup, and guard every asynchronous success and failure path
with the request sequence before changing state or closing a subscription.

### 6. Batch Validation Conflicts With Per-Event Rejection

**Severity: Medium**

The Fastify schema at `backend/src/routes/ingest.ts:51` requires every item in
the input array to satisfy the complete event schema. A malformed item causes
a request-level `VALIDATION_ERROR` before the handler can populate the
per-event `rejected` collection beginning at line 145.

Choose and document one contract:

- Reject the whole request when any item is malformed and remove unreachable
  partial-validation behavior.
- Validate only the outer batch shape in Fastify and retain explicit per-event
  parsing so valid items can be accepted and invalid items reported.

Either choice should be covered by route-level tests and reflected in
`docs/API.md` and `@geochannel/contracts`.

## Architecture Recommendations

### Parse And Inject Configuration

`backend/src/config.ts` reads and parses environment variables at import time,
and downstream helpers import the global `env` object directly. Invalid numeric
values can become `NaN`, and many range or cross-field constraints are checked
only in pilot mode.

Introduce a typed configuration loader that:

- Parses all environment variables once.
- Rejects invalid numbers, ranges, URLs, secrets, and conflicting settings.
- Applies production safety rules independently from route registration.
- Is passed into `buildApp`, route modules, and application services.

This will make configuration failures immediate and make route tests
independent from process-wide environment mutation.

### Separate Transport From Application Services

The ingest and stream route modules currently combine HTTP validation,
authorization, domain decisions, Redis persistence, metrics, and lifecycle
management. Extract application services such as `IngestEvents`,
`CreateChannel`, `MintStreamToken`, and `SubscribeChannel`.

Fastify routes should translate HTTP inputs and outputs. Services should depend
on explicit interfaces for Redis repositories, clocks, ID generation, token
signing, metrics, and pressure state. This would make failure behavior easier
to test without weakening the existing Redis-backed integration suite.

### Use One Contract Source

Runtime guards, TypeScript declarations, Fastify JSON schemas, client types,
and API documentation are maintained separately. They have already drifted:
`packages/client/index.js:54` discards channel TTL and resolution metadata that
`packages/contracts/index.d.ts:40` defines in `ChannelCreateResponse`.

Define request and response contracts once using a schema-first library or
generated JSON Schema. Generate or infer:

- Backend validation schemas
- TypeScript types
- Runtime guards
- Public client return types
- API documentation examples where practical

### Add Route And Failure-Path Tests

Current unit coverage is strongest around pure helpers. Add application-level
tests for:

- Ingest validation and partial-batch semantics
- Coordinate boundaries
- Idempotency failure ambiguity
- Channel and token authorization combinations
- Malformed Redis channel records
- SSE framing across arbitrary chunk boundaries
- Backpressure, disconnect, cursor flush, and lease-release behavior
- Stale viewport and token-request races

Use Fastify injection for HTTP behavior and a disposable Redis instance or
Testcontainers for transaction and stream semantics.

### Implement Graceful Shutdown

`backend/src/index.ts` starts the server without awaiting `app.listen()` and
does not handle termination signals. Active SSE connections, subscriber leases,
and pending cursor updates therefore rely on abrupt socket closure.

Add a process lifecycle coordinator that:

1. Awaits startup and reports startup failures.
2. Marks readiness false on `SIGTERM` or `SIGINT`.
3. Stops accepting new subscriptions.
4. Allows existing streams to drain up to a configured deadline.
5. Flushes cursor state, releases leases, and calls `app.close()`.

Keep liveness and readiness endpoints distinct so an orchestrator can stop
routing traffic before shutdown.

### Plan For Stream Fan-Out Growth

Each viewer currently creates a duplicated Redis connection and independently
issues `XREAD` across every tile in its channel, potentially thousands of
streams. Overlapping viewers multiply Redis reads and connections.

Before supporting large deployments, evaluate:

- A practical operational tile cap below the absolute materialization limit.
- Shared per-process tile readers with subscriber fan-out.
- Redis key and tenant sharding.
- A replay path based on Redis Streams combined with a separate live fan-out
  transport.
- Load tests that model overlapping viewports and slow clients, not only raw
  event throughput.

The current bounded frame and byte queues are a good foundation and should be
preserved in any revised design.

## Suggested Remediation Order

1. Update vulnerable production dependencies and run browser regressions.
2. Add coordinate range validation and tests.
3. Fix incremental SSE parsing and add chunk-boundary tests.
4. Resolve the stale token-request race.
5. Decide and document batch rejection semantics.
6. Define the intended idempotency guarantee and implement the matching Redis
   strategy.
7. Introduce validated, injected configuration and application services.
8. Add graceful draining and test scaling alternatives.

## Verification Performed

The following commands passed during the review:

```bash
npm test
npm run build
npm run check:structure
```

Results:

- Backend: 52 tests passed.
- Web: 13 tests passed.
- Token broker example: 2 tests passed.
- Backend and web TypeScript builds passed.
- Vite production build and bundle checks passed.
- Backend and web structure checks passed.

The following audit commands reported the dependency advisories described
above:

```bash
npm audit --omit=dev --audit-level=moderate
npm --prefix backend audit --omit=dev --audit-level=moderate
npm --prefix web audit --omit=dev --audit-level=moderate
```

Docker smoke tests and Playwright browser tests were not run as part of this
review.

