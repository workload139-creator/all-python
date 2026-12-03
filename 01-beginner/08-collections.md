# 08 — Lists, tuples, sets and dictionaries

## List — ordered and mutable

```python
scores = [10, 20, 30]
scores.append(40)
scores[0] = 15
print(scores)
```

## Tuple — ordered and immutable

```python
location = (25.6, 78.5)
```

## Set — unique elements

```python
tags = {"python", "web", "python"}
print(tags)  # duplicates are removed
```

## Dictionary — key/value mapping

```python
student = {"name": "Asha", "marks": 88}
student["city"] = "Datia"
print(student["name"])
print(student.get("phone", "not supplied"))
```

Choose a collection based on the operation you need. Dictionary keys must be hashable. Sets do not promise a meaningful display order for program logic.

## Practice
1. Store 5 marks in a list and calculate the average.
2. Remove duplicate names using a set.
3. Make a dictionary for a product and update its price.
4. Count each word in a sentence with a dictionary.
5. Sort a list without losing the original.

**Mini project:** contact book using a dictionary; add, search, update and delete contacts.
