# 10 — Errors, exceptions and debugging

Three broad error categories:
- Syntax errors: code cannot be parsed.
- Runtime exceptions: an operation fails while running.
- Logic errors: code runs but gives the wrong result.

```python
try:
    quantity = int(input("Quantity: "))
except ValueError:
    print("Quantity must be a whole number.")
else:
    if quantity < 0:
        print("Quantity cannot be negative.")
    else:
        print("Accepted:", quantity)
finally:
    print("Input step finished.")
```

Catch specific exceptions, not every error. Do not hide failures with an empty `except:`.

Debugging habits:
1. Read the traceback from bottom upward.
2. Identify the exact file and line.
3. Print or inspect variable values and types.
4. Reproduce with a small input.
5. Fix the cause and add a regression test.

## Practice
1. Handle division by zero.
2. Handle invalid integer input.
3. Fix an off-by-one loop bug.
4. Write a function that raises `ValueError` for invalid age.

**Mini project:** robust quiz app that validates answers and never crashes on expected bad input.
