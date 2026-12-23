# 09 — Functions (फ़ंक्शन / काम करने वाला कोड)

Function ऐसा नाम दिया हुआ Code Block है जिसे जरूरत पड़ने पर बार-बार चलाया जा सकता है।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Function | फ़ंक्शन / कार्य | किसी खास काम का Code |
| Define | परिभाषित करना | Function बनाना |
| Call | चलाना / बुलाना | Function को Execute करना |
| Parameter | पैरामीटर | Function बनाते समय दिया गया इनपुट नाम |
| Argument | आर्ग्युमेंट | Function चलाते समय दी गई असली Value |
| Return | वापस लौटाना | Function से परिणाम देना |
| Scope | कार्य-क्षेत्र | Variable कहाँ उपलब्ध है |
| Local variable | स्थानीय चर | Function के अंदर बना Variable |
| Default argument | पहले से तय इनपुट | Value न देने पर इस्तेमाल होने वाला मान |
| Mutable | बदलने योग्य | जिसे बदला जा सकता है |

## 1. Function बनाना और चलाना

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

print(greet("Asha"))
```

- `def`: Function बनाने का Keyword।
- `greet`: Function का नाम।
- `name`: Parameter।
- `"Asha"`: Function Call में दिया गया Argument।
- `return`: परिणाम वापस देता है।
- `-> str`: Type Hint बताता है कि Function से String लौटने की अपेक्षा है।

## 2. Default Parameter और Named Argument

```python
def total(price: float, quantity: int = 1) -> float:
    return price * quantity

print(total(25.5, quantity=3))
```

यदि `quantity` न दें तो उसका Default मान 1 होगा। `quantity=3` Named Argument है।

## 3. print और return में अंतर

`print()` स्क्रीन पर दिखाता है। `return` Function से Value वापस देता है ताकि आगे गणना में उपयोग हो सके।

## 4. Scope (Variable का कार्य-क्षेत्र)

Function के अंदर बनाया गया Variable सामान्यतः Local होता है और बाहर सीधे उपलब्ध नहीं होता।

## 5. Mutable Default से सावधान

`items=[]` जैसा Mutable Default Argument न रखें, क्योंकि वही List कई Calls में साझा हो सकती है। जरूरत हो तो `None` रखें और Function के अंदर नई List बनाएँ।

## अभ्यास

1. संख्या Even है या नहीं, जाँचने वाला Function बनाएँ।
2. खाली List मिलने पर सुरक्षित Average निकालें।
3. Username को साफ करने वाला Function बनाएँ।
4. लंबे Program को छोटे Functions में बाँटें।

## Mini Project — Calculator (गणना करने वाला प्रोग्राम)

जोड़, घटाव, गुणा और भाग के अलग-अलग Functions बनाएँ। हर Function का Test भी लिखें। शून्य से भाग देने की स्थिति सँभालें।

## Self-test

1. Parameter और Argument में क्या अंतर है?
2. `return` और `print` में क्या अंतर है?
3. Local Variable क्या है?
4. Mutable Default Argument से समस्या क्यों हो सकती है?