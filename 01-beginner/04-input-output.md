# 04 — Input and Output (इनपुट और परिणाम)

Input का अर्थ है Program को दिया गया डेटा। Output वह परिणाम है जो Program दिखाता है।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Input | इनपुट / दिया गया डेटा | उपयोगकर्ता से मिली जानकारी |
| Output | आउटपुट / परिणाम | Program से मिला जवाब |
| String | टेक्स्ट | अक्षरों/शब्दों का डेटा |
| Convert | बदलना | एक प्रकार को दूसरे में बदलना |
| Validate | जाँच करना | डेटा सही है या नहीं देखना |
| Whitespace | खाली जगह | Space, Tab आदि |
| Decimal | दशमलव | जैसे 12.50 |
| Exception | त्रुटि की स्थिति | चलते समय आने वाली समस्या |

## 1. input() का उपयोग

`input()` उपयोगकर्ता से जानकारी लेता है। यह हमेशा String (टेक्स्ट) लौटाता है।

```python
name = input("Name: ").strip()
print(f"Hello, {name}!")
```

- `input("Name: ")` नाम पूछता है।
- `.strip()` शुरू और अंत की अतिरिक्त खाली जगह हटाता है।
- `f"..." ` को F-string कहते हैं; इसमें `{name}` से Variable की Value आती है।

## 2. संख्या लेना और बदलना

```python
first = int(input("First number: "))
second = int(input("Second number: "))
print("Total:", first + second)
```

`int()` टेक्स्ट को पूर्ण संख्या में बदलता है। यदि उपयोगकर्ता अक्षर लिखे, तो `ValueError` आ सकता है।

## 3. Error Handling (गलती सँभालना)

```python
name = input("Name: ").strip()
try:
    age = int(input("Age: "))
except ValueError:
    print("Enter a whole number.")
else:
    print(f"Hello {name}; next year you will be {age + 1}.")
```

- `try`: जिस Code में त्रुटि आ सकती है।
- `except`: बताता है कि विशेष त्रुटि आने पर क्या करना है।
- `else`: त्रुटि न आने पर चलता है।
- `ValueError`: Value का प्रकार/रूप सही न होने की त्रुटि।

## 4. Price को सजाकर दिखाना

```python
price = 45.5
print(f"Price: ₹{price:.2f}")
```

`.2f` का अर्थ है दशमलव के बाद 2 अंक दिखाना।

## अभ्यास

1. दो संख्याएँ लेकर उनका जोड़ दिखाएँ।
2. वस्तु का नाम और Quantity (मात्रा) पूछें।
3. कीमत को दो दशमलव अंकों में दिखाएँ।
4. संख्या की जगह अक्षर लिखकर त्रुटि सँभालें।

## Mini Project — Shopping Receipt (खरीदारी की रसीद)

वस्तु का नाम, मात्रा और कीमत पूछें। कुल राशि निकालें और साफ रसीद दिखाएँ। गलत Quantity या Price को स्वीकार न करें।

## Self-test

1. `input()` किस प्रकार की Value लौटाता है?
2. `.strip()` क्या करता है?
3. `try/except` का उपयोग क्यों होता है?