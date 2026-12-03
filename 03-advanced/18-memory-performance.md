# 18 — Memory and performance

Names refer to objects; assignment binds another name rather than copying.

```python
a = [1, 2]
b = a
b.append(3)
print(a)  # [1, 2, 3]
```

Learn mutability, identity (`is`) vs equality (`==`), shallow/deep copies, references, garbage-collection concepts, Big-O, profiling and data-structure choice.

```python
from timeit import timeit
print(timeit("sum(range(1000))", number=1000))
```

Use generators to stream. Profile representative workloads before optimizing; keep tests to preserve correctness.

**Practice:** nested-list aliasing bug; list vs set membership; profile a function; replace unnecessary list with generator.

**Mini project:** benchmark CSV processing approaches and document time/memory trade-offs.
