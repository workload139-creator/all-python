# 14 — Comprehensions, Iterators and Generators (सूची निर्माण, इटरेटर और जनरेटर)

इस पाठ में बड़े डेटा को एक-एक करके संभालना और छोटे Code से नई Collections बनाना सीखेंगे।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Comprehension | संक्षिप्त संग्रह निर्माण | एक Expression से नई List/Set/Dict बनाना |
| Iterable | क्रम से पढ़े जा सकने वाला | जिस पर Loop चल सकता है |
| Iterator | एक-एक मान देने वाला साधन | अगला मान उपलब्ध कराता है |
| Generator | जरूरत पर मान बनाने वाला | सभी मान एक साथ रखने के बजाय क्रम से देता है |
| Yield | मान देकर रोकना | Generator से अगला मान उपलब्ध कराना |
| Next | अगला | Iterator से अगला मान लेना |
| Streaming | प्रवाह में डेटा लेना | डेटा को छोटे हिस्सों में संभालना |
| Consume | उपयोग करके आगे बढ़ना | Generator के मान पढ़ना |
| Memory | स्मृति | डेटा रखने के लिए कंप्यूटर की जगह |

## 1. List और Set Comprehension

```python
squares = [n * n for n in range(1, 6)]
evens = {n for n in range(10) if n % 2 == 0}
print(squares)
print(evens)
```

पहली Line 1 से 5 तक संख्याओं के Squares (वर्ग) की List बनाती है। दूसरी Line Even (सम) संख्याओं का Set बनाती है।

## 2. Generator Function

```python
def chunks(total):
    for start in range(0, total, 10):
        yield start

for value in chunks(35):
    print(value)
```

- `yield` Generator से एक मान देता है और Function की स्थिति याद रखता है।
- अगली बार Generator वहीं से आगे बढ़ता है।
- Generator बड़े डेटा को एक साथ Memory में रखने से बचा सकता है।
- Generator सामान्यतः एक बार Consume होता है; समाप्त होने पर फिर से नया Generator बनाएँ।

## 3. Iterable और Iterator

Iterable से Iterator प्राप्त किया जा सकता है। Iterator पर `next()` चलाने से एक-एक मान मिलता है।

```python
items = ["a", "b"]
iterator = iter(items)
print(next(iterator))
print(next(iterator))
```

## अभ्यास

1. 1 से 20 तक Odd Numbers के Squares बनाएँ।
2. Fibonacci Generator बनाएँ।
3. बड़ी फाइल को Line-by-line पढ़ें।
4. List और Generator के Memory उपयोग की तुलना करें।

## Mini Project — Log Scanner (लॉग जाँचने वाला प्रोग्राम)

बड़ी Log File को एक-एक Line पढ़ें और केवल Error वाली Lines को Yield करें।

## Self-test

1. Iterable और Iterator में क्या अंतर है?
2. `yield` क्या करता है?
3. Generator बड़े डेटा के लिए उपयोगी क्यों है?
4. Generator को दोबारा इस्तेमाल करने पर क्या ध्यान रखना चाहिए?