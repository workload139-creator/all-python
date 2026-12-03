# 06 — Loops

A `for` loop iterates over an iterable. `range(stop)` generates integers from 0 up to (not including) stop.

```python
for number in range(1, 6):
    print(number)
```

A `while` loop repeats while its condition is true:

```python
attempts = 0
while attempts < 3:
    print("Attempt", attempts + 1)
    attempts += 1
```

- `break` exits the nearest loop.
- `continue` skips to the next iteration.
- Ensure a while-loop condition eventually changes, or it may run forever.

## Practice
1. Print 1 to 100.
2. Print a multiplication table.
3. Sum numbers from 1 to n.
4. Count vowels in a word.
5. Keep asking until the user enters `quit`.

**Mini project:** number guessing game with limited attempts and replay option.
