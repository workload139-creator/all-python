# 10 — Errors and debugging

Syntax errors prevent parsing. Runtime exceptions occur during execution. Logic errors produce incorrect results.

```python
try:
    quantity = int(input("Quantity: "))
except ValueError:
    print("Enter a whole number.")
else:
    if quantity < 0:
        print("Quantity cannot be negative.")
    else:
        print("Accepted", quantity)
```

Catch specific exceptions; do not hide errors with bare `except:`. Debug by reading the traceback, locating the failing line, inspecting values/types, reproducing with a small input and adding a regression test.

**Practice:** handle division by zero; invalid integer; fix off-by-one loop; raise ValueError for invalid age.

**Mini project:** quiz app that validates input and handles expected errors.
