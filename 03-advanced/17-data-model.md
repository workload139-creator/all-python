# 17 — Python data model

Special methods connect your objects to Python syntax.

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __repr__(self):
        return f"Point({self.x}, {self.y})"
    def __eq__(self, other):
        if not isinstance(other, Point):
            return NotImplemented
        return (self.x, self.y) == (other.x, other.y)
```

Study `__len__`, `__iter__`, `__next__`, `__getitem__`, `__contains__`, `__enter__`. Equality and hashing must agree. Mutable objects should not be hashable based on fields that can change.

**Practice:** implement len; iterable class; useful repr/equality; explain NotImplemented.

**Mini project:** tested Money or Vector value object.
