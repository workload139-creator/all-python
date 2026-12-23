# 05 — Conditions (शर्तें)

Condition का अर्थ है ऐसी जाँच जिसके आधार पर Program निर्णय लेता है।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Condition | शर्त | सही/गलत जाँची जाने वाली बात |
| Branch | शाखा / विकल्प | शर्त के अनुसार चलने वाला Code |
| Grade | श्रेणी / ग्रेड | अंकों के आधार पर स्तर |
| Eligibility | पात्रता | योग्य होने की स्थिति |
| Boundary | सीमा | न्यूनतम या अधिकतम मान |
| Truthy | True जैसा माना जाना | शर्त में सही माना जाने वाला मान |
| Falsey | False जैसा माना जाना | शर्त में गलत माना जाने वाला मान |
| Required | आवश्यक | जिसका होना जरूरी है |

## 1. if, elif, else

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

- `if`: पहली शर्त जाँचता है।
- `elif`: पिछली शर्त गलत होने पर अगली शर्त जाँचता है।
- `else`: जब कोई शर्त सही न हो, तब चलता है।
- Branches ऊपर से नीचे जाँची जाती हैं; पहली True Branch चलती है।

## 2. संख्या का निर्णय

```python
number = -4
if number > 0:
    print("Positive")
elif number < 0:
    print("Negative")
else:
    print("Zero")
```

Positive = धनात्मक, Negative = ऋणात्मक, Zero = शून्य।

## 3. Truthy और Falsey Values

Python में खाली String, खाली List, संख्या 0 और `None` शर्त में False जैसे माने जाते हैं। बाकी सामान्य non-empty Values True जैसी मानी जाती हैं।

```python
username = input("Username: ").strip()
if username:
    print("Username accepted")
else:
    print("Username is required")
```

## अभ्यास

1. संख्या Positive, Negative या Zero है या नहीं बताएँ।
2. Odd/Even (विषम/सम) जाँचें।
3. तीन संख्याओं में सबसे बड़ी खोजें।
4. Marks के लिए Grade Boundaries (अंक सीमाएँ) जाँचें।
5. Username खाली होने पर रोकें।

## Mini Project — Eligibility Checker (पात्रता जाँच)

उम्र और आवश्यक जानकारी लेकर तय करें कि व्यक्ति किसी काल्पनिक कार्यक्रम के लिए योग्य है या नहीं। नियम साफ लिखें।

## Self-test

1. `if`, `elif`, `else` का काम क्या है?
2. Python में खाली String शर्त में False क्यों मानी जाती है?
3. पहली सही Branch के बाद क्या होता है?