# 07 — Strings

Strings are immutable sequences.

```python
text = "  Learn Python  "
print(text.strip(), text.lower(), text.upper())
print(text.replace("Python", "coding"))
print(text[2:7], len(text))
print(" ".join(["learn", "python", "daily"]))
```

Indexing starts at 0; negative indexes count from the end. Slice syntax is `sequence[start:stop:step]`, with stop excluded. Learn `split`, `join`, `find`, `startswith`, `endswith`.

**Practice:** reverse a word; count words; normalize and test palindrome; split comma-separated text into clean words.

**Mini project:** text analyzer for characters, words, vowels and frequent words.
