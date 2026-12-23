# 16 — Type Hints and Tests (डेटा प्रकार के संकेत और जाँच)

Type Hints Code को पढ़ने और Editor/Static Checker को समझने में मदद करते हैं। Python सामान्यतः इन्हें अपने आप Runtime पर लागू नहीं करता।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Type Hint | डेटा प्रकार का संकेत | बताना कि किस प्रकार का डेटा अपेक्षित है |
| Annotation | टिप्पणी / प्रकार संकेत | Code के साथ जुड़ी जानकारी |
| Runtime | चलने का समय | जब Program चल रहा हो |
| Static Checker | पहले से जाँचने वाला टूल | Code चलाए बिना संभावित Type समस्याएँ ढूँढता है |
| Test | परीक्षण | Code सही काम करता है या नहीं जाँचना |
| pytest | Python जाँच टूल | Tests लिखने और चलाने की Library |
| Assert | सत्य होने का दावा | Test में अपेक्षित परिणाम जाँचना |
| Boundary case | सीमा वाली स्थिति | न्यूनतम/अधिकतम या खाली डेटा |
| Deterministic | निश्चित परिणाम वाला | समान Input पर समान परिणाम |
| Refactor | अंदरूनी Code सुधारना | व्यवहार बदले बिना Code बेहतर बनाना |

## 1. Type Hints

```python
def average(values: list[float]) -> float:
    if not values:
        raise ValueError("values cannot be empty")
    return sum(values) / len(values)
```

- `values: list[float]`: Float Values की List अपेक्षित है।
- `-> float`: Float लौटाने का संकेत है।
- `if not values`: खाली List जाँचता है।
- `raise ValueError`: खाली List मिलने पर स्पष्ट त्रुटि देता है।
- Type Hints दस्तावेज़ और Tools के लिए उपयोगी हैं; वे अपने आप हर गलत Input को रोकते नहीं।

## 2. pytest से Tests लिखें

`math_utils.py` में Function रखें। फिर `test_math_utils.py` बनाएँ:

```python
import pytest
from math_utils import average

def test_average():
    assert average([2.0, 4.0]) == 3.0

def test_empty():
    with pytest.raises(ValueError):
        average([])
```

चलाएँ:

```bash
python -m pytest
```

- `assert`: अपेक्षित और वास्तविक परिणाम की तुलना करता है।
- `pytest.raises(ValueError)`: जाँचता है कि अपेक्षित Exception आया।
- Test Function का नाम सामान्यतः `test_` से शुरू होता है।

## 3. किस तरह के Tests करें?

- Normal Case: सामान्य Input।
- Boundary Case: खाली List, एक मान, शून्य आदि।
- Invalid Case: गलत Input।
- Deterministic Test: हर बार समान परिस्थितियों में समान परिणाम।

## अभ्यास

1. Calculator के Functions में Type Hints लगाएँ।
2. शून्य से भाग देने पर Test लिखें।
3. खाली और एक-मान वाली List जाँचें।
4. Code को छोटे, जाँचने योग्य Functions में Refactor करें।

## Mini Project — Expense Calculation Library (खर्च गणना लाइब्रेरी)

खर्च जोड़ने और कुल/औसत निकालने वाले Functions बनाएँ। Type Hints, README और pytest Tests शामिल करें।

## Self-test

1. Type Hint क्या है?
2. क्या Python अपने आप हर Type Hint लागू करता है?
3. `assert` का क्या काम है?
4. Boundary Test क्यों जरूरी है?