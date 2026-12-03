# 04 — Input and output

`input()` always returns text (`str`). Convert and validate before arithmetic.

```python
name = input("Your name: ").strip()
age_text = input("Your age: ")

try:
    age = int(age_text)
except ValueError:
    print("Please enter a whole number.")
else:
    print(f"Hello {name}. Next year you will be {age + 1}.")
```

An f-string inserts expressions into text:

```python
price = 125.5
print(f"Price: ₹{price:.2f}")
```

`.strip()` removes surrounding whitespace. Never trust external input without validation.

## Practice
1. Ask for two numbers and print their sum.
2. Ask for a product name and quantity.
3. Format a price to two decimal places.
4. Handle a user entering letters when a number is expected.

**Mini project:** a simple shopping receipt generator.
