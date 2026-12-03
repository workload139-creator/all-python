# 19 — Threads and processes

Concurrency overlaps tasks; parallelism executes tasks at the same instant. Threads often help I/O-bound work; processes can use multiple CPU cores for CPU-bound work. CPython's GIL behavior depends on Python version/build and is not a universal rule for every implementation.

```python
from concurrent.futures import ThreadPoolExecutor

def transform(value):
    return value * 2

with ThreadPoolExecutor(max_workers=4) as pool:
    print(list(pool.map(transform, range(10))))
```

Study ProcessPoolExecutor, race conditions, locks, timeouts and bounded workers. Avoid shared mutable state where possible.

**Practice:** compare sequential/threaded waits; CPU task with processes; handle exceptions/timeouts.

**Mini project:** bounded concurrent file processor.
