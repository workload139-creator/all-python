# 03 — Operators and expressions

```python
a, b = 17, 5
print(a + b)   # addition
print(a - b)   # subtraction
print(a * b)   # multiplication
print(a / b)   # true division
print(a // b)  # floor division
print(a % b)   # remainder
print(a ** b)  # power
```

Comparison operators: `== != < <= > >=`. They produce booleans.

Logical operators: `and`, `or`, `not`.

```python
age = 20
has_id = True
can_enter = age >= 18 and has_id
print(can_enter)
```

Assignment shortcuts include `+=`, `-=`, `*=`. Use parentheses when an expression might be hard to read. Learn precedence, but prioritize clarity.

## Practice
1. Calculate total price for 3 items.
2. Find quotient and remainder when 29 is divided by 4.
3. Check whether a number is between 10 and 50 inclusive.
4. Check whether a username is non-empty and an age is at least 13.

**Mini project:** a bill calculator with subtotal, tax rate and final total.
