# 08 — Lists, tuples, sets and dictionaries

```python
scores = [10, 20, 30]      # ordered, mutable
scores.append(40)
point = (25.6, 78.5)       # immutable tuple
tags = {"python", "web"}  # unique values
student = {"name": "Asha", "marks": 88}
student["city"] = "Datia"
print(student.get("phone", "not supplied"))
```

Use lists for ordered mutable sequences, tuples for fixed records, sets for uniqueness/membership and dictionaries for key/value lookup. Dict keys must be hashable.

**Practice:** average 5 marks; remove duplicate names; update product dictionary; count words; sort without mutating original.

**Mini project:** contact book with add/search/update/delete.
