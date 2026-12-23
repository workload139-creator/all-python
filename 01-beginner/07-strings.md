# 07 — Strings (टेक्स्ट / अक्षरों की श्रृंखला)

String अक्षरों, अंकों और चिन्हों से बना Text (पाठ) होता है। Python में Strings Immutable (न बदली जा सकने वाली) होती हैं: किसी String के अक्षर को उसी जगह बदल नहीं सकते; नया String बनाना पड़ता है।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| String | टेक्स्ट / अक्षर-श्रृंखला | जैसे "Python" |
| Immutable | अपरिवर्तनीय | बनने के बाद उसी Object को बदला नहीं जा सकता |
| Sequence | क्रमबद्ध श्रृंखला | निश्चित क्रम में रखे मान |
| Index | स्थान संख्या | किसी अक्षर की स्थिति |
| Slice / Slicing | टुकड़ा निकालना | String का हिस्सा लेना |
| Method | तैयार क्रिया | Object पर उपलब्ध Function |
| Replace | बदलना | पुराने Text की जगह नया Text |
| Normalize | एक समान रूप देना | Text को एक जैसे Format में लाना |
| Reverse | उल्टा करना | पीछे से आगे क्रम |
| Palindrome | आगे-पीछे एक जैसा शब्द | जैसे "level" |
| Vowel | स्वर | a, e, i, o, u |

## 1. String Methods (टेक्स्ट पर तैयार क्रियाएँ)

```python
text = "  Learn Python  "
print(text.strip())
print(text.lower())
print(text.upper())
print(text.replace("Python", "coding"))
```

- `.strip()`: शुरुआत और अंत की खाली जगह हटाता है।
- `.lower()`: अक्षरों को छोटे रूप में करता है।
- `.upper()`: अक्षरों को बड़े रूप में करता है।
- `.replace(old, new)`: पुराने Text की जगह नया Text देता है।

## 2. Indexing (स्थान से अक्षर पाना)

Index 0 से शुरू होता है। Negative Index अंत से गिनता है।

```python
word = "Python"
print(word[0])   # P
print(word[-1])  # n
```

## 3. Slicing (टुकड़ा निकालना)

रूप: `sequence[start:stop:step]`। Stop Index शामिल नहीं होता।

```python
word = "Python"
print(word[1:4])  # yth
print(word[::-1]) # nohtyP
print(len(word))  # 6
```

## 4. Split और Join

```python
words = "learn,python,daily".split(",")
print(words)
print(" ".join(words))
```

`.split()` Text को हिस्सों की List में बाँटता है। `join()` कई Strings को जोड़ता है।

## अभ्यास

1. एक शब्द को उल्टा दिखाएँ।
2. वाक्य में Words (शब्द) गिनें।
3. Text को Normalize करके Palindrome जाँचें।
4. Comma-separated Text को साफ शब्दों में बाँटें।
5. `find`, `startswith`, `endswith` आजमाएँ।

## Mini Project — Text Analyzer (टेक्स्ट विश्लेषक)

Characters (अक्षर), Words (शब्द), Vowels और बार-बार आने वाले शब्द गिनने वाला Program बनाएँ।

## Self-test

1. String Immutable होने का क्या अर्थ है?
2. Index किस संख्या से शुरू होता है?
3. `text[2:7]` में Stop Index शामिल होता है?
4. `split()` और `join()` में क्या अंतर है?