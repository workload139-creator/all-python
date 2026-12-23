# 12 — Files, JSON, CSV and Paths (फाइलें, JSON, CSV और पते)

इस पाठ में फाइल में डेटा सुरक्षित करना, वापस पढ़ना और फाइल का रास्ता संभालना सीखेंगे।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| File | फाइल | डेटा रखने की इकाई |
| Path | रास्ता / पता | कंप्यूटर में फाइल का स्थान |
| pathlib | फाइल पते संभालने की लाइब्रेरी | Paths के साथ काम करने का आधुनिक तरीका |
| Context manager | संसाधन प्रबंधक | काम शुरू और खत्म होने पर सफाई संभालता है |
| JSON | डेटा रखने का टेक्स्ट प्रारूप | Key-Value जैसे डेटा को लिखने का तरीका |
| CSV | कॉमा से अलग किए गए मान | टेबल जैसा डेटा रखने का टेक्स्ट प्रारूप |
| Encoding | अक्षरों को बाइट में बदलने का तरीका | फाइल में टेक्स्ट कैसे लिखा/पढ़ा जाता है |
| Missing | गायब | जो मौजूद न हो |
| Invalid | अमान्य | नियम के अनुसार सही न हो |
| Untrusted | अविश्वसनीय | जिस Input पर भरोसा नहीं किया जा सकता |

## 1. JSON File लिखना और पढ़ना

```python
from pathlib import Path
import json

path = Path("student.json")
data = {"name": "Asha", "scores": [80, 91]}

path.write_text(json.dumps(data, indent=2), encoding="utf-8")
loaded = json.loads(path.read_text(encoding="utf-8"))
print(loaded["scores"])
```

- `Path`: फाइल का रास्ता दर्शाता है।
- `write_text()`: फाइल में Text लिखता है।
- `json.dumps()`: Python Data को JSON Text में बदलता है।
- `indent=2`: JSON को पढ़ने योग्य रूप में सजाता है।
- `read_text()`: फाइल का Text पढ़ता है।
- `json.loads()`: JSON Text को Python Data में बदलता है।
- `encoding="utf-8"`: Text पढ़ने/लिखने की Encoding बताता है।

## 2. CSV File

CSV का उपयोग Rows (पंक्तियों) और Columns (कॉलम) वाला डेटा रखने में होता है। Python की Standard Library का `csv` Module इस्तेमाल करें।

```python
import csv

with open("marks.csv", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["name"], row["marks"])
```

`with` Context Manager है; यह काम पूरा होने पर फाइल बंद करने में मदद करता है। `DictReader` हर पंक्ति को Dictionary की तरह देता है।

## 3. Error और Security (सुरक्षा)

Missing File, गलत JSON और Encoding Error को सँभालें। उपयोगकर्ता से मिले File Path पर भरोसा न करें। यह सुनिश्चित करें कि Program तय Folder के बाहर फाइल न लिख सके।

## अभ्यास

1. फाइल में कितनी Lines हैं, गिनें।
2. Tasks को JSON में Save और Load करें।
3. CSV के किसी Column का Total निकालें।
4. Missing और खराब JSON फाइल सँभालें।

## Mini Project — Persistent Notes App (नोट्स सुरक्षित रखने वाला ऐप)

नोट्स जोड़ें, सूची दिखाएँ, खोजें और JSON फाइल में सुरक्षित रखें। Program बंद करके दोबारा खोलने पर नोट्स बने रहने चाहिए।

## Self-test

1. JSON और CSV में क्या अंतर है?
2. `pathlib.Path` किस काम आता है?
3. `with open(...)` उपयोगी क्यों है?
4. User-supplied Path को जाँचना क्यों जरूरी है?