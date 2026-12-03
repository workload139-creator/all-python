# 07 — Strings

Strings are immutable sequences of Unicode characters.

```python
message = "  Learn Python  "
print(message.strip())
print(message.lower())
print(message.upper())
print(message.replace("Python", "coding"))
print(message[2:7])
print(len(message))
```

Indexing starts at 0. Negative indexes count from the end. Slicing uses `sequence[start:stop:step]`; stop is excluded.

Useful methods: `split()`, `join()`, `find()`, `startswith()`, `endswith()`, `isnumeric()`.

```python
words = ["learn", "python", "daily"]
sentence = " ".join(words)
print(sentence)
```

Do not build SQL queries by joining user-provided strings; use parameterized queries.

## Practice
1. Reverse a word using slicing.
2. Count words in a sentence.
3. Check whether text is a palindrome after normalizing case and spaces.
4. Convert a comma-separated string into cleaned words.

**Mini project:** text analyzer showing characters, words, vowels and most common words.
