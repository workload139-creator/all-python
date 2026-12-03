# 14 — Comprehensions, iterators and generators

```python
squares = [n*n for n in range(1, 6)]
evens = {n for n in range(10) if n % 2 == 0}

def chunks(total):
    for start in range(0, total, 10):
        yield start
```

An iterable can provide an iterator; an iterator yields values one at a time with `next()`. A generator function uses `yield` and is useful for streaming large inputs without storing all results. Generators are usually consumed once.

**Practice:** odd squares; Fibonacci generator; process file line-by-line; compare list and generator.

**Mini project:** log scanner that yields matching lines.
