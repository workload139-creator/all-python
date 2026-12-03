# 09 — Functions

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

def total(price: float, quantity: int = 1) -> float:
    return price * quantity

print(greet("Asha"))
print(total(25.5, quantity=3))
```

Parameters are names in a definition; arguments are values at call time. `return` gives a value back; `print` only displays it. Variables created inside a function are local. Avoid mutable default arguments such as `items=[]`; use None and create a new list.

**Practice:** even checker; average with empty-list handling; normalize username; split a long script into focused functions.

**Mini project:** calculator with separate tested functions.
