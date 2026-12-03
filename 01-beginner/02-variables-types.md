# 02 — Variables and data types

A variable is a name referring to an object. Use meaningful names in `snake_case`.

```python
player_name = "Ravi"   # str
age = 19               # int
height = 1.72          # float
is_learning = True     # bool
nothing = None         # NoneType

print(player_name, age)
print(type(height))
```

Common types: `int`, `float`, `str`, `bool`, `NoneType`.

Python is dynamically typed: a name can later refer to an object of another type. Prefer clear, stable meaning instead of changing types unnecessarily.

```python
count = 5
count = count + 1
print(count)  # 6
```

Strings and numbers do not automatically combine:

```python
age_text = "19"
age_number = int(age_text)
print(age_number + 1)
```

Conversions include `int()`, `float()`, `str()` and `bool()`. Conversion can fail, so validate external input.

## Practice
1. Store a book title, price, page count and availability.
2. Print each variable's type.
3. Convert `"42"` to an integer and add 8.
4. Try converting `"hello"` to an integer and observe the exception.

**Mini project:** a profile summary with name, age, city and favorite language.
