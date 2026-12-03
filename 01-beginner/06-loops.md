# 06 — Loops

`for` iterates over an iterable; `range(1, 6)` yields 1 through 5.

```python
for n in range(1, 6):
    print(n)

attempts = 0
while attempts < 3:
    print("Attempt", attempts + 1)
    attempts += 1
```

`break` exits a loop; `continue` skips to its next iteration. Ensure a while condition can become false.

**Practice:** print 1–100; multiplication table; sum 1 to n; count vowels; repeat input until "quit".

**Mini project:** number guessing game with attempt limit and replay.
