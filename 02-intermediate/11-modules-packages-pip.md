# 11 — Modules, Packages and pip (मॉड्यूल, पैकेज और pip)

इस Lesson (पाठ) में हम सीखेंगे कि Python Code को अलग-अलग Files में कैसे बाँटते हैं, दूसरे Files का Code कैसे इस्तेमाल करते हैं और बाहरी Libraries कैसे Install करते हैं।

## 1. Important Words (महत्वपूर्ण शब्दों के अर्थ)

| English word | हिंदी अर्थ | आसान भाषा में |
|---|---|---|
| Module | मॉड्यूल | एक Python `.py` File जिसमें Code होता है |
| Package | पैकेज | संबंधित Modules को व्यवस्थित रखने वाला Folder/Code समूह |
| Library | लाइब्रेरी | दोबारा इस्तेमाल करने के लिए तैयार Code का संग्रह |
| Import | इम्पोर्ट करना | दूसरे Module का Code अपने Program में लाना |
| Standard Library | मानक लाइब्रेरी | Python के साथ मिलने वाले Modules |
| Third-party | बाहरी डेवलपर द्वारा बनाया गया | Python के साथ न आने वाला, अलग से Install किया जाने वाला Code |
| Function | फ़ंक्शन | किसी खास काम के लिए लिखा गया Code |
| Entry point | शुरुआत का स्थान | वह जगह जहाँ से Program चलना शुरू करता है |
| Virtual Environment | अलग Python वातावरण | किसी Project के Packages अलग रखने की जगह |
| Install | इंस्टॉल करना | Software या Package को उपलब्ध कराना |
| Dependency | निर्भरता | Program चलाने के लिए जरूरी Package |
| Shadow | नाम छिपा देना | अपनी File का नाम Library जैसा रखने से असली Library की जगह अपनी File Import हो जाना |

## 2. Module क्या होता है?

**Module (मॉड्यूल)** एक Python File होती है। उदाहरण के लिए `helper.py` में Function लिखकर उसे दूसरी File में Import कर सकते हैं।

पहले एक Folder बनाएँ:

```text
module-practice/
    main.py
    helper.py
```

`helper.py` में लिखें:

```python
def greet(name):
    return f"Namaste, {name}!"
```

`main.py` में लिखें:

```python
import helper

message = helper.greet("Ajay")
print(message)
```

चलाएँ:

```bash
python main.py
```

Output (परिणाम):

```text
Namaste, Ajay!
```

**Code समझें:**
- `import helper` — `helper.py` Module को Program में लाता है।
- `helper.greet("Ajay")` — उस Module के `greet` Function को चलाता है।
- `return` — Function से परिणाम वापस भेजता है।

## 3. Standard Library से Import करना

Python में कई Modules पहले से मिलते हैं। जैसे `math` गणित के कामों के लिए और `pathlib` Files/Folders के रास्तों के लिए है।

```python
import math
from pathlib import Path

print(math.sqrt(81))
print(Path("notes.txt").suffix)
```

Output:

```text
9.0
.txt
```

**हर लाइन का अर्थ:**
- `import math` — Python की Standard Library का `math` Module लाता है।
- `from pathlib import Path` — `pathlib` Module से `Path` नाम को Import करता है।
- `math.sqrt(81)` — 81 का Square Root (वर्गमूल) निकालता है।
- `Path("notes.txt")` — `notes.txt` File के पते/रास्ते का Object बनाता है।
- `.suffix` — File का Extension (जैसे `.txt`) देता है।

## 4. Entry Point (Program शुरू होने की जगह)

Python File को सीधे चलाने पर `__name__` की Value `"__main__"` होती है। अगर File को किसी दूसरे Module में Import किया जाए, तो उसका `__name__` Module के नाम जैसा होता है।

```python
def main():
    print("Start")

if __name__ == "__main__":
    main()
```

**शब्दों का अर्थ:**
- `main()` — यहाँ Program का मुख्य काम रखा गया है।
- `if` — शर्त जाँचने वाला Keyword (आरक्षित शब्द)।
- `__name__` — Python द्वारा दिया गया Special Variable (विशेष चर)।
- `"__main__"` — सीधे चलाए जा रहे Program की पहचान।
- Entry point — Program शुरू करने का मुख्य स्थान।

इस तरीके से File Import करने पर `main()` अपने आप नहीं चलेगा; वह तभी चलेगा जब File सीधे Execute (चलायी) जाएगी।

## 5. Package क्या होता है?

**Package (पैकेज)** संबंधित Modules को एक Folder में व्यवस्थित करने का तरीका है। शुरुआती अभ्यास के लिए यह ढाँचा बनाएँ:

```text
mytools/
    __init__.py
    greetings.py
main.py
```

`mytools/greetings.py`:

```python
def hello():
    return "Hello from package"
```

`main.py`:

```python
from mytools.greetings import hello

print(hello())
```

`__init__.py` पारंपरिक रूप से Python Package को चिन्हित करने के लिए इस्तेमाल होती है। आधुनिक Python में कुछ Packages इसके बिना भी काम कर सकते हैं, लेकिन शुरुआती अभ्यास में इसे रखना उपयोगी है।

## 6. pip से Package Install करना

**pip** Python Packages को Install और Manage (प्रबंधित) करने का Tool (उपकरण) है। पहले Virtual Environment बनाएँ और Activate करें।

Linux / macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

अब pytest Install करें:

```bash
python -m pip install pytest
```

- `python -m` — Python से किसी Module को चलाने का तरीका।
- `pip` — Package Installer (पैकेज इंस्टॉल करने वाला साधन)।
- `install` — इंस्टॉल करने की क्रिया।
- `pytest` — Python Code के Tests (जाँच) लिखने और चलाने का Tool।

Install हुए Packages देखने के लिए:

```bash
python -m pip list
```

## 7. File का नाम सोच-समझकर रखें

अपनी Python File का नाम Standard Library या Installed Package जैसा न रखें।

गलत उदाहरण:
- `json.py`
- `math.py`
- `random.py`
- `requests.py`

ऐसा करने पर आपकी File असली Library के नाम को **Shadow (छिपा/ढक)** कर सकती है। फिर `import json` जैसी Command गलत File Import कर सकती है।

बेहतर नाम: `json_reader.py`, `math_practice.py`, `random_game.py`।

## 8. Practice (अभ्यास)

1. `helper.py` बनाएँ और उसमें `greet(name)` Function लिखें।
2. `main.py` से उस Function को Import करके चलाएँ।
3. `math` Module से किसी संख्या का Square Root निकालें।
4. `pathlib.Path` से किसी File का Extension दिखाएँ।
5. Virtual Environment बनाएँ और उसमें `pytest` Install करें।
6. अपने शब्दों में Module और Package का अंतर समझाएँ।
7. `__name__ == "__main__"` की जरूरत लिखकर समझाएँ।

## 9. Mini Project (छोटा प्रोजेक्ट)

**Reusable CLI Package (बार-बार इस्तेमाल होने वाला कमांड-लाइन प्रोग्राम)** बनाएँ।

CLI = Command Line Interface (कमांड लिखकर प्रोग्राम इस्तेमाल करने का तरीका)।

Project में:
- एक Package Folder और कम-से-कम दो Modules बनाएँ।
- एक `main.py` Entry Point रखें।
- एक Function Input लेकर परिणाम लौटाए।
- गलत Input के लिए Error Handling (गलती सँभालने की व्यवस्था) रखें।
- README में Setup (तैयारी), Run (चलाने) और Example (उदाहरण) लिखें।

## 10. Quick Test (अपनी समझ जाँचें)

1. Module क्या होता है?
2. Package और Library में क्या अंतर है?
3. `import math` क्या करता है?
4. pip का क्या काम है?
5. Virtual Environment क्यों उपयोग करते हैं?
6. `__name__ == "__main__"` का क्या अर्थ है?
7. `json.py` नाम की File बनाना समस्या क्यों पैदा कर सकता है?

**याद रखें:** Code को खुद Type करें, Run करें और हर Line का काम समझाएँ। केवल Copy-Paste न करें।
