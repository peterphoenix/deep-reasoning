# Coding playbook

Adapts the seven phases to feature implementation, refactoring, API design, testing, and performance work.

## Feature implementation

- Phase 1 extras: find and read the code you'll touch AND its call sites before designing. Check for an existing utility/pattern in the codebase that already does 80% of this — duplicating an existing abstraction is a top reviewer complaint.
- Match the codebase's existing conventions (error handling style, logging, naming, test layout) even when you'd personally choose differently. Consistency beats local elegance.
- Write the test for the new behavior before or alongside the implementation; it doubles as the Phase 2 criteria.
- Definition of done: code + tests + updated docs/comments where behavior changed + all existing tests still pass. Run the FULL relevant test suite, not just the new tests.

## Refactoring

The cardinal rule: **never mix behavior-preserving and behavior-changing edits in one step.**

1. First establish a safety net: if the code lacks tests, write characterization tests that pin down CURRENT behavior (including current bugs — document them, don't silently fix them mid-refactor).
2. Refactor in small, individually verifiable steps. Run the tests after each step, not at the end. A 20-step refactor with green tests between steps is debuggable; a big-bang rewrite is not.
3. Keep a reversibility mindset: each step should be small enough to throw away without losing the rest.
4. Grep for ALL usages before changing any signature — including reflection, string-based lookups, serialization, and code in other services that consumes your API.

## API design (REST/gRPC/library surface)

Phase 2 criteria should always include:

- **Errors**: consistent error shape, correct status codes, machine-readable error codes, no internal details leaked.
- **Idempotency**: which operations are safe to retry? POST-with-idempotency-key where needed.
- **Pagination** for any collection endpoint — from day one; retrofitting breaks clients.
- **Versioning/compatibility**: adding fields must be safe; removing/renaming never is. Plan the deprecation story before v1 ships.
- **Timeouts, limits, validation** at the boundary: max payload size, string lengths, rate expectations.
- **Consistency with the rest of the API surface**: naming, casing, envelope shape.

Phase 3 for APIs: sketch the actual request/response examples for each candidate design and walk through the ugliest client use case with each. The design that makes the awkward case tolerable wins over the one that makes the easy case pretty.

## Testing strategy

- One assertion of intent per test; test name states the behavior ("returns_409_when_slug_exists").
- Cover: happy path, each Phase 2 criterion, each error path, boundaries (empty/zero/max), and one concurrency test if the code has shared state.
- Prefer real objects over mocks except at process boundaries (network, clock, filesystem). Over-mocked tests verify implementation, not behavior, and rot fast.
- Inject time/randomness/network (see main skill Phase 6) so tests are deterministic.

## Performance work

Iron law: **measure → change → measure.** Never optimize from intuition.

1. Reproduce the slowness with a realistic workload and record the baseline number.
2. Profile (CPU, allocs, queries) to find where time actually goes — it's usually not where it looks like from reading.
3. Check the boring wins first: N+1 queries, missing index, serialization in a loop, unbounded fetch, sync call that could batch.
4. One change at a time, re-measure after each, keep the numbers in the final writeup.
5. State the cost of the win: added complexity, memory traded for CPU, staleness traded for cache hits.
