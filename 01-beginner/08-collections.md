# 08 — Lists, Tuples, Sets and Dictionaries (डेटा के समूह)

Collections का अर्थ है कई Values को एक साथ रखना।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Collection | संग्रह / समूह | कई Values का समूह |
| List | सूची | क्रम वाली और बदली जा सकने वाली सूची |
| Tuple | टपल / निश्चित समूह | क्रम वाला, सामान्यतः न बदला जाने वाला समूह |
| Set | अद्वितीय मानों का समूह | Duplicate Values नहीं रखता |
| Dictionary | शब्दकोश | Key और Value का जोड़ा |
| Mutable | परिवर्तनशील | जिसे बदला जा सकता है |
| Immutable | अपरिवर्तनीय | जिसे बदला नहीं जा सकता |
| Unique | अद्वितीय | जो दोहराया न गया हो |
| Duplicate | दोहराया हुआ | एक जैसा मान फिर आना |
| Key | कुंजी | Dictionary में पहचान |
| Value | मान | Key से जुड़ा डेटा |
| Hashable | हैश योग्य | Dictionary Key बनने के योग्य स्थिर मान |

## 1. List (सूची)

```python
scores = [10, 20, 30]
scores.append(40)
print(scores)
```

List क्रम रखती है और बदली जा सकती है। `.append()` अंत में नया मान जोड़ता है।

## 2. Tuple (निश्चित समूह)

```python
point = (25.6, 78.5)
print(point[0])
```

Tuple क्रम रखता है, लेकिन उसके अंदर के मानों को बदलना संभव नहीं होता।

## 3. Set (अद्वितीय मानों का समूह)

```python
tags = {"python", "web", "python"}
print(tags)
```

Set Duplicate मान हटाकर केवल Unique मान रखता है। Set में क्रम पर निर्भर न रहें।

## 4. Dictionary (कुंजी और मान)

```python
student = {"name": "Asha", "marks": 88}
student["city"] = "Datia"
print(student.get("phone", "not supplied"))
```

- `name`, `marks` और `city` Keys हैं।
- `Asha`, `88` और `Datia` Values हैं।
- `.get()` Key न मिलने पर दिया गया Default (पहले से तय) मान लौटाता है।
- Dictionary Keys Hashable होनी चाहिए।

## किसका उपयोग कब करें?

- List: जब क्रम जरूरी हो और डेटा बदलना हो।
- Tuple: जब निश्चित रिकॉर्ड रखना हो।
- Set: जब Unique Values चाहिए।
- Dictionary: जब Key से Value खोजनी हो।

## अभ्यास

1. पाँच Marks का Average (औसत) निकालें।
2. नामों की List से Duplicate हटाएँ।
3. Product Dictionary में कीमत बदलें।
4. वाक्य के हर शब्द की गिनती करें।
5. Original List बदले बिना नई Sorted List बनाएँ।

## Mini Project — Contact Book (संपर्क सूची)

नाम और फोन नंबर जोड़ने, खोजने, अपडेट करने और हटाने की सुविधा बनाएँ। फोन नंबर को String के रूप में रखें ताकि शुरुआत का 0 न हटे।

## Self-test

1. List और Tuple में क्या अंतर है?
2. Set Duplicate क्यों हटाता है?
3. Dictionary में Key और Value क्या हैं?
4. `.get()` कब उपयोगी है?