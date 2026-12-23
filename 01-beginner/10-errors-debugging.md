# 10 — Errors and Debugging (त्रुटियाँ और गलती खोजना)

Program में गलती आने पर Error Message (त्रुटि संदेश) पढ़कर उसका कारण समझना सीखें।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Error | त्रुटि / गलती | Code में समस्या |
| Syntax | लिखने के नियम | भाषा का Grammar |
| Syntax Error | लिखने के नियम की त्रुटि | Code का ढाँचा गलत |
| Runtime | चलने का समय | जब Program Execute हो रहा हो |
| Exception | अपवाद / चलने के समय की त्रुटि | ऐसी समस्या जिसे Code सँभाल सकता है |
| Logic Error | तर्क की गलती | Program चलता है पर गलत परिणाम देता है |
| Debugging | गलती खोजना और ठीक करना | समस्या का कारण ढूँढना |
| Traceback | त्रुटि का विवरण | Python द्वारा दिखाई गई Error की जगह और जानकारी |
| Reproduce | दोबारा उत्पन्न करना | उसी परिस्थिति में गलती फिर दिखाना |
| Regression Test | दोबारा गलती न आने की जाँच | ठीक की गई समस्या के लिए Test |
| Specific | विशेष / निश्चित | किसी एक खास प्रकार का |

## 1. Error के मुख्य प्रकार

1. Syntax Error: Code Python के लिखने के नियमों के अनुसार नहीं है।
2. Runtime Exception: Program चलते समय समस्या आती है, जैसे गलत Text को Integer बनाना।
3. Logic Error: Program चलता है लेकिन परिणाम गलत होता है।

## 2. try/except से अपेक्षित त्रुटि सँभालना

```python
try:
    quantity = int(input("Quantity: "))
except ValueError:
    print("Enter a whole number.")
else:
    if quantity < 0:
        print("Quantity cannot be negative.")
    else:
        print("Accepted", quantity)
```

- `try`: जोखिम वाला Code।
- `except ValueError`: केवल ValueError आने पर यह भाग चलेगा।
- `else`: कोई Exception न आने पर चलेगा।
- Negative = ऋणात्मक; Quantity = मात्रा।

## 3. Debugging कैसे करें?

1. Traceback की आखिरी पंक्ति पढ़ें; वहाँ Error का प्रकार अक्सर लिखा होता है।
2. Traceback में अपनी File और Line Number खोजें।
3. उस Line पर इस्तेमाल हो रहे Variables की Values और Types देखें।
4. छोटी Input से समस्या दोबारा पैदा करें।
5. कारण ठीक करें और Regression Test लिखें।

Bare `except:` से सभी त्रुटियाँ छिपाने से बचें। जहाँ संभव हो, Specific Exception पकड़ें।

## अभ्यास

1. शून्य से भाग देने की स्थिति सँभालें।
2. गलत Integer Input पर संदेश दिखाएँ।
3. Off-by-one Loop (एक कम/ज्यादा दोहराव की गलती) ठीक करें।
4. गलत उम्र पर `ValueError` उठाएँ।

## Mini Project — Safe Quiz App (सुरक्षित सवाल-जवाब ऐप)

प्रश्न पूछें, उत्तर जाँचें, खाली Input और गलत Input सँभालें, और अंत में Score (अंक) दिखाएँ।

## Self-test

1. Syntax Error और Runtime Exception में क्या अंतर है?
2. Logic Error में Program चलने पर भी परिणाम गलत क्यों होता है?
3. Traceback में क्या जानकारी मिलती है?
4. Specific Exception पकड़ना बेहतर क्यों है?