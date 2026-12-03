# 14 — Comprehensions, iterables, iterators and generators

Comprehensions build collections concisely:

```python
squares = [n * n for n in range(1, 6)]
even_squares = {n: n * n for n in range(10) if n % 2 == 0}
```

An iterable can provide an iterator. An iterator returns one item at a time using `next()`.

```python
numbers = iter([10, 20, 30])
print(next(numbers))
```

A generator function uses `yield` and pauses between values:

```python
def read_chunks(total: int):
    for start in range(0, total, 10):
        yield start

for chunk in read_chunks(35):
    print(chunk)
```

Generators are useful for streaming large inputs without storing everything in memory. They are usually consumed once.

## Practice
1. Make a list of squares for odd numbers only.
2. Write a generator that yields Fibonacci numbers.
3. Process a large text file line by line.
4. Explain the difference between a list and a generator.

**Mini project:** log-file scanner that yields matching lines without loading the whole file.
