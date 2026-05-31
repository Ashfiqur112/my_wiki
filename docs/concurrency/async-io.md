# Async I/O and Event Loops

Async I/O lets a program handle slow external work, such as network calls, file reads, database queries, and timers, without blocking the whole process while waiting.

## Mental Model

```text
Application code
    -> starts I/O work
    -> returns control to the event loop
    -> event loop waits for readiness
    -> callback, promise, coroutine, or task resumes
```

The key benefit is concurrency during waiting time. Async I/O does not automatically make CPU-heavy work faster; CPU-bound work still needs worker threads, processes, batching, or algorithmic improvements.

## Event Loop Responsibilities

- Track timers and scheduled callbacks.
- Wait for socket, file, or OS-level readiness events.
- Resume pending tasks when data is available.
- Coordinate promise, coroutine, or callback execution.
- Prevent one blocked operation from freezing unrelated work.

## Where It Helps

| Use case | Why async helps |
|---|---|
| Web servers | One process can hold many idle connections while waiting on I/O. |
| API clients | Multiple outbound requests can be in flight together. |
| Realtime apps | Connections stay responsive while messages arrive at irregular intervals. |
| Workers | Jobs can wait on external systems without wasting a thread per wait. |

## Risk Areas

- Blocking CPU work inside an async handler still blocks the event loop.
- Unbounded task creation can overload memory or downstream services.
- Missing timeouts can leave tasks hanging forever.
- Poor error handling can hide failures in background tasks.
- Backpressure is needed when producers are faster than consumers.

## Backpressure Example

```text
Fast producer -> queue -> slow consumer
```

If the queue has no limit, memory grows. A better design adds a queue size limit, retry policy, timeout, or flow-control mechanism so the producer cannot overwhelm the rest of the system.

## Practical Rule

Use async I/O for high-latency waiting. Use parallelism or separate workers for heavy computation. Most production systems need both ideas, but for different bottlenecks.
