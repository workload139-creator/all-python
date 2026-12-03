# 05 — Conditions

```python
marks = 72
if marks >= 90:
    grade = "A"
elif marks >= 75:
    grade = "B"
elif marks >= 60:
    grade = "C"
else:
    grade = "Needs improvement"
print(grade)
```

Branches are checked top to bottom; the first true branch runs. Empty strings/collections, zero and None are falsey.

**Practice:** positive/negative/zero; odd/even; largest of 3; grade boundaries; validate required username.

**Mini project:** eligibility checker with multiple conditions.
