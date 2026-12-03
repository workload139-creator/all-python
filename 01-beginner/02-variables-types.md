# 02 — Variables and types

A variable name refers to an object. Prefer clear `snake_case` names.

```python
player_name = "Ravi"  # str
age = 19              # int
height = 1.72         # float
is_learning = True    # bool
unknown = None        # NoneType
print(type(height))
```

Python is dynamically typed. Common conversions: `int()`, `float()`, `str()`, `bool()`; invalid conversions can raise `ValueError`.

```python
age_text = "19"
age_number = int(age_text)
print(age_number + 1)
```

**Practice:** store book title/price/pages; print types; convert "42" and add 8; try converting "hello" to int and inspect the error.

**Mini project:** profile summary using variables and formatted output.
