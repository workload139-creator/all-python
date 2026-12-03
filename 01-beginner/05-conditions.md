# 05 — Conditions

Use conditions when a program must choose between paths.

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

Python checks branches from top to bottom and runs the first true branch. Indentation is required.

Truthiness: empty strings/collections, zero and `None` are false; most other values are true. Prefer explicit comparisons when they make the rule clearer.

```python
username = input("Username: ").strip()
if not username:
    print("Username is required")
```

## Practice
1. Check positive, negative or zero.
2. Check odd/even using modulo.
3. Find the largest of three numbers.
4. Convert marks into grades with clear boundaries.
5. Validate a simple login name (do not store real passwords in this exercise).

**Mini project:** eligibility checker with age and document conditions.
