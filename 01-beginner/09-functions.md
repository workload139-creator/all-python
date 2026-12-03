# 09 — Functions

Functions package reusable behavior.

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

message = greet("Asha")
print(message)
```

- Parameters are names in the function definition.
- Arguments are values passed at the call site.
- `return` sends a result back; `print` only displays it.
- Local variables exist inside the function's scope.

```python
def calculate_total(price: float, quantity: int = 1) -> float:
    return price * quantity

print(calculate_total(25.5, quantity=3))
```

Avoid mutable default arguments such as `items=[]`; use `None` and create a new list inside instead. Keep functions focused and name them with verbs.

## Practice
1. Write a function that returns whether a number is even.
2. Write a function to calculate an average; handle an empty list.
3. Write a function to normalize a username.
4. Split a large program into small functions.

**Mini project:** calculator with separate functions for add, subtract, multiply and divide.
