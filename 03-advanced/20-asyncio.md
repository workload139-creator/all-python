# 20 — asyncio

Asyncio supports cooperative concurrency, especially for I/O-bound tasks. `async def` defines a coroutine; `await` pauses it while waiting.

```python
import asyncio

async def task(name, delay):
    print("start", name)
    await asyncio.sleep(delay)
    print("done", name)

async def main():
    await asyncio.gather(task("A", 1), task("B", 1))

asyncio.run(main())
```

Do not run blocking work directly on the event loop. Learn async-compatible libraries, task cancellation, timeouts and exception handling.

**Practice:** run simulated I/O tasks concurrently; add timeout; cancel a task; compare elapsed time.

**Mini project:** async health checker with timeout and concurrency limit.
