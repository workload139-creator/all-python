# 02 — Variables and types (चर और डेटा के प्रकार)

## 1. Important words — English to Hindi meanings (महत्वपूर्ण शब्दार्थ)

| English word | Hindi meaning |
|---|---|
| Variable | चर — ऐसा नाम जिसमें value रखी जाती है |
| Name | नाम |
| Refers to | की ओर संकेत करता है |
| Object | ऑब्जेक्ट — Python में रखी गई value या data |
| Prefer | प्राथमिकता दें |
| Clear | साफ़ / समझने में आसान |
| Dynamically typed | variable का type value देखकर पहचानना |
| Data type / Type | डेटा का प्रकार |
| String (str) | टेक्स्ट / अक्षरों का समूह |
| Integer (int) | पूर्ण संख्या |
| Float | दशमलव वाली संख्या |
| Boolean (bool) | True या False — सही या गलत |
| None | कोई value नहीं |
| Common | सामान्य / आम |
| Conversion | एक प्रकार के data को दूसरे प्रकार में बदलना |
| Convert | बदलना |
| Invalid | अमान्य / गलत |
| Raise an error | त्रुटि उत्पन्न करना |
| ValueError | गलत value को बदलने की कोशिश पर आने वाली त्रुटि |
| Practice | अभ्यास |
| Store | रखना / संग्रह करना |
| Book title | किताब का शीर्षक / नाम |
| Price | कीमत |
| Pages | पन्ने |
| Print | स्क्रीन पर दिखाना |
| Inspect | ध्यान से जांचना |
| Mini project | छोटा प्रोजेक्ट |
| Profile | परिचय / व्यक्तिगत जानकारी |
| Summary | संक्षिप्त विवरण |
| Formatted output | सही तरीके से सजाकर दिखाया गया परिणाम |

## 2. Variable क्या होता है?

A variable name refers to an object.  
**Hindi:** Variable का नाम किसी object/value की पहचान बताता है।

Prefer clear `snake_case` names.  
**Hindi:** साफ़ और समझने में आसान variable नाम चुनें। `snake_case` का मतलब है छोटे अक्षरों में शब्दों के बीच underscore (`_`) लगाना।

उदाहरण: `player_name`, `book_price`, `total_pages`

## 3. Python data types — डेटा के प्रकार

```python
player_name = "Ravi"  # str: टेक्स्ट / नाम
age = 19              # int: पूर्ण संख्या
height = 1.72         # float: दशमलव संख्या
is_learning = True    # bool: सही या गलत
unknown = None        # NoneType: अभी कोई value नहीं

print(type(height))
```

**Code का अर्थ:**
- `player_name`: खिलाड़ी का नाम।
- `age`: उम्र।
- `height`: लंबाई।
- `is_learning`: क्या सीख रहा है? उत्तर True या False होगा।
- `unknown`: ऐसी जगह जहां अभी कोई value नहीं रखी गई।
- `print()`: स्क्रीन पर परिणाम दिखाता है।
- `type()`: बताता है कि value किस data type की है।

Python is dynamically typed.  
**Hindi:** Python में variable का data type पहले से लिखना जरूरी नहीं। Python value देखकर उसका type पहचान लेता है।

## 4. Type conversion — डेटा का प्रकार बदलना

Common conversions: `int()`, `float()`, `str()`, `bool()`.  
**Hindi:** डेटा का प्रकार बदलने के लिए सामान्यतः इन functions (काम करने वाले निर्देशों) का उपयोग होता है।

| Function | Hindi meaning | Example |
|---|---|---|
| `int()` | पूर्ण संख्या में बदलना | `int("42")` → `42` |
| `float()` | दशमलव संख्या में बदलना | `float("4.5")` → `4.5` |
| `str()` | टेक्स्ट में बदलना | `str(42)` → `"42"` |
| `bool()` | True/False में बदलना | `bool(1)` → `True` |

```python
age_text = "19"
age_number = int(age_text)
print(age_number + 1)
```

**इस code का हिंदी में अर्थ:**
1. `age_text = "19"` — "19" को टेक्स्ट के रूप में रखा।
2. `int(age_text)` — टेक्स्ट "19" को पूर्ण संख्या 19 में बदला।
3. `age_number + 1` — 19 में 1 जोड़ा।
4. Output (परिणाम): `20`

हर टेक्स्ट को संख्या में नहीं बदला जा सकता। गलत conversion करने पर Python `ValueError` यानी value से जुड़ी त्रुटि दे सकता है।

## 5. Practice — अभ्यास

**Task 1: Store book details (किताब की जानकारी variables में रखें).**
- Book title (किताब का नाम): `book_title`
- Price (कीमत): `book_price`
- Pages (पन्नों की संख्या): `book_pages`
- Print all details (सभी जानकारी स्क्रीन पर दिखाएं)।

**Task 2: Print types (data के प्रकार दिखाएं).**
- हर variable पर `type()` लगाएं।
- पहचानें कि कौन-सा `str` (टेक्स्ट), `int` (पूर्ण संख्या) या `float` (दशमलव) है।

**Task 3: Convert and add (बदलें और जोड़ें).**
- Text `"42"` को `int()` से integer (पूर्ण संख्या) में बदलें।
- उसमें 8 जोड़ें।
- Result (परिणाम) print करें। सही परिणाम 50 होगा।

**Task 4: Inspect the error (त्रुटि को जांचें).**
- `"hello"` को `int()` में बदलने की कोशिश करें।
- Error (त्रुटि) को ध्यान से पढ़ें।
- समझें कि "hello" संख्या नहीं है, इसलिए इसे integer में नहीं बदला जा सकता।

## 6. Mini project — Profile summary (अपना संक्षिप्त परिचय)

**Goal (लक्ष्य):** variables की मदद से अपना परिचय बनाएं और formatted output (सजाकर/सही क्रम में दिखाया गया परिणाम) स्क्रीन पर दिखाएं।

इन जानकारियों के लिए variables बनाएं:
- Name (नाम)
- Age (उम्र)
- City (शहर)
- Course (कोर्स / पढ़ाई)
- Goal (लक्ष्य)

उदाहरण:

```python
name = "Ravi"
age = 19
city = "Datia"
course = "BSc Computer Science"
goal = "Python Backend Developer"

print(f"My name is {name}.")
print(f"I am {age} years old.")
print(f"I live in {city}.")
print(f"I study {course}.")
print(f"My goal is to become a {goal}.")
```

**Output का हिंदी अर्थ:**
- My name is Ravi. — मेरा नाम रवि है।
- I am 19 years old. — मेरी उम्र 19 साल है।
- I live in Datia. — मैं दतिया में रहता हूँ।
- I study BSc Computer Science. — मैं BSc Computer Science की पढ़ाई करता हूँ।
- My goal is to become a Python Backend Developer. — मेरा लक्ष्य Python Backend Developer बनना है।

**नया शब्द:** `f-string` का उपयोग text के अंदर variable की value दिखाने के लिए होता है। `{name}` की जगह variable की असली value आती है।

## 7. Self-check — खुद जांचें

- [ ] क्या मैं variable का मतलब समझा सकता हूँ?
- [ ] क्या मैं `str`, `int`, `float` और `bool` पहचान सकता हूँ?
- [ ] क्या मैं `"42"` को integer में बदलकर 8 जोड़ सकता हूँ?
- [ ] क्या मैं समझा सकता हूँ कि `int("hello")` पर error क्यों आता है?
- [ ] क्या मैं अपना profile summary खुद लिख सकता हूँ?

**Learning tip (सीखने की सलाह):** पहले code खुद लिखें, फिर चलाएं, output (परिणाम) देखें और गलती होने पर error message (त्रुटि संदेश) पढ़ें। केवल copy-paste न करें।
