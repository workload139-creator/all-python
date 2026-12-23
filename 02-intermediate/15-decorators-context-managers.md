# 15 — Decorators and Context Managers (डेकोरेटर और संसाधन प्रबंधक)

Decorator किसी Function के व्यवहार को बढ़ाता है। Context Manager किसी संसाधन को सही तरीके से शुरू और बंद करने में मदद करता है।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Decorator | व्यवहार बढ़ाने वाला आवरण | Function के आसपास अतिरिक्त काम जोड़ना |
| Wrap | लपेटना | मूल Function को दूसरे Function से घेरना |
| Context Manager | संसाधन प्रबंधक | Setup और Cleanup सँभालना |
| Setup | तैयारी | काम से पहले की व्यवस्था |
| Cleanup | सफाई / समापन | काम के बाद संसाधन मुक्त करना |
| Metadata | अतिरिक्त जानकारी | Function का नाम आदि |
| Wrapper | आवरण Function | मूल Function को कॉल करने वाला Function |
| Argument | इनपुट मान | Function को दिया गया डेटा |
| Keyword argument | नाम सहित दिया गया इनपुट | जैसे `name="Asha"` |
| Performance | प्रदर्शन | Program कितनी तेजी/कुशलता से चलता है |

## 1. Decorator का उदाहरण

```python
from functools import wraps
from time import perf_counter

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__}: {perf_counter()-start:.4f}s")
    return wrapper

@timed
def greet(name):
    return f"Hello, {name}!"

print(greet("Asha"))
```

- `timed`: Decorator Function है।
- `func`: मूल Function है।
- `wrapper`: अतिरिक्त व्यवहार वाला Function है।
- `*args`: किसी भी संख्या में Positional Arguments लेने का तरीका।
- `**kwargs`: नाम सहित Arguments लेने का तरीका।
- `perf_counter()`: समय मापने के लिए Clock देता है।
- `@timed`: Function पर Decorator लगाने का छोटा Syntax।
- `@wraps(func)`: मूल Function का Metadata सुरक्षित रखता है।
- `finally`: Return या Exception, दोनों स्थितियों में चलने वाला भाग।

## 2. Context Manager और with

`with open(...)` फाइल खोलता है और Block खत्म होने पर उसे बंद करने में मदद करता है।

```python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Namaste")
```

Custom Context Manager में `__enter__` तैयारी और `__exit__` समापन का काम करते हैं। `contextlib.contextmanager` से Generator आधारित Context Manager भी बनाया जा सकता है।

## अभ्यास

1. Function का नाम Log करने वाला Decorator बनाएँ।
2. Positive Argument जाँचने वाला Decorator बनाएँ।
3. Temporary Settings को सुरक्षित रूप से बदलकर वापस Restore करें।
4. फाइलों के लिए `with` का उपयोग करें।

## Mini Project — Reusable Timing Utilities (दोबारा उपयोग होने वाले समय मापक साधन)

ऐसे Decorators बनाएँ जो Function का समय और नाम Log करें। उन्हें छोटे Tests से जाँचें।

## Self-test

1. Decorator क्या करता है?
2. Wrapper Function क्या है?
3. Context Manager का Cleanup क्यों जरूरी है?
4. `finally` कब चलता है?