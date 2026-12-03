# 15 — Decorators and context managers

A decorator wraps a function to add behavior.

```python
from functools import wraps
from time import perf_counter

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__}: {perf_counter() - start:.4f}s")
    return wrapper

@timed
def calculate():
    return sum(range(100_000))

calculate()
```

A context manager manages setup and cleanup:

```python
with open("notes.txt", encoding="utf-8") as file:
    content = file.read()
```

The `with` statement calls the context manager protocol, ensuring cleanup. You can create one with a class implementing `__enter__` and `__exit__`, or with `contextlib.contextmanager`.

## Practice
1. Write a decorator that prints a function name.
2. Write a decorator that validates a positive integer argument.
3. Use `contextlib` to temporarily change a setting and restore it.
4. Explain why cleanup belongs in a context manager.

**Mini project:** reusable timing and logging utilities for a CLI app.
