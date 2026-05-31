# Memory Management and Leaks

Memory management is the practice of controlling how a program allocates, retains, and releases memory over time. In long-running services, the important question is not only whether memory is allocated correctly, but whether memory usage remains stable under real workload patterns.

## Core Ideas

| Concept | Meaning |
|---|---|
| Allocation | Reserving memory for objects, buffers, caches, requests, or runtime structures. |
| Lifetime | How long allocated data remains reachable and useful. |
| Ownership | Which part of the program is responsible for releasing or forgetting data. |
| Leak | Memory that remains reachable or unreleased after it is no longer needed. |
| Pressure | The effect of memory growth on garbage collection, swapping, latency, and process stability. |

## Common Leak Sources

- Global arrays, maps, or caches that grow without limits.
- Event listeners or callbacks that are never removed.
- Timers, intervals, or background tasks that keep references alive.
- Unbounded queues during slow downstream processing.
- Request-scoped data accidentally stored in process-level state.
- File handles, sockets, streams, or database cursors that are not closed.

## Debugging Workflow

1. Reproduce the growth with a small, repeatable workload.
2. Separate normal warmup from unbounded growth.
3. Compare memory before and after repeated operations.
4. Inspect heap snapshots or runtime memory profiles.
5. Look for retained objects that should have expired.
6. Add limits, cleanup hooks, or ownership boundaries.

## Operational Signals

Memory issues often appear as secondary symptoms:

- Increasing latency after the service has been running for a while.
- More frequent garbage collection pauses.
- Workers restarting under load.
- Container out-of-memory kills.
- Slow requests when queues or buffers grow.

## Prevention Patterns

- Put explicit size limits on caches and queues.
- Prefer scoped objects over shared mutable globals.
- Close streams, database cursors, sockets, and file handles in cleanup paths.
- Use backpressure when a producer can outrun a consumer.
- Monitor memory over time, not only at startup.

## Portfolio Relevance

Understanding memory behavior is useful for backend services, realtime systems, browser applications, and mobile web apps. It shows the ability to reason beyond feature implementation and into production stability.
