# 04 — Input and output

`input()` always returns a string. Convert and validate it.

```python
name = input("Name: ").strip()
try:
    age = int(input("Age: "))
except ValueError:
    print("Enter a whole number.")
else:
    print(f"Hello {name}; next year you will be {age + 1}.")
```

F-strings format values: `f"Price: ₹{price:.2f}"`. `.strip()` removes outer whitespace.

**Practice:** add two input numbers; ask item and quantity; format price to 2 decimals; handle letters entered as a number.

**Mini project:** shopping receipt generator with validated inputs.
