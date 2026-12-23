# Level 0 — Setup (शुरुआती तैयारी)

इस Level में हम Python सीखने से पहले कंप्यूटर और जरूरी Tools (उपकरण) तैयार करेंगे।

## 1. Install Python (Python इंस्टॉल करें)

1. Python 3 को https://www.python.org/downloads/ से डाउनलोड करें।
2. VS Code जैसे Editor (कोड लिखने का सॉफ्टवेयर) को इंस्टॉल करें।
3. Editor में हम Python का Code (निर्देशों का समूह) लिखेंगे।

**शब्दों के अर्थ**

| English word | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Install | इंस्टॉल करना | सॉफ्टवेयर को कंप्यूटर में डालना |
| Programming language | प्रोग्रामिंग भाषा | कंप्यूटर को निर्देश देने की भाषा |
| Editor | संपादक / कोड लिखने का सॉफ्टवेयर | जहाँ हम कोड लिखते हैं |
| Code | कोड | कंप्यूटर को दिए गए निर्देश |
| Download | डाउनलोड करना | इंटरनेट से फाइल अपने कंप्यूटर में लेना |

## 2. Python Version जाँचें

Terminal (कमांड लिखने की जगह) खोलें और चलाएँ:

```bash
python --version
```

कुछ कंप्यूटरों में यह Command (आदेश) काम करती है:

```bash
python3 --version
```

| शब्द | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Terminal | टर्मिनल | जहाँ हम कमांड लिखकर कंप्यूटर को आदेश देते हैं |
| Command | कमांड / आदेश | कंप्यूटर से करवाया जाने वाला काम |
| Version | संस्करण | सॉफ्टवेयर का कौन-सा जारी किया गया रूप है |

## 3. पहली Python File बनाएँ

`main.py` नाम की File (फाइल) बनाएँ और यह Code लिखें:

```python
print("Hello, Python!")
```

अब Terminal में उसी Folder (फोल्डर) में यह चलाएँ:

```bash
python main.py
```

Output (परिणाम):

```text
Hello, Python!
```

**Code का अर्थ**

- `print()` एक Built-in Function (Python में पहले से उपलब्ध काम करने वाला कोड) है।
- इसका काम स्क्रीन पर Text (लिखा हुआ संदेश) दिखाना है।
- `main.py` हमारी Python Script (चलाने योग्य Python फाइल) है।

## 4. Virtual Environment (अलग Python वातावरण)

हर Project (प्रोजेक्ट / बनाया जा रहा सॉफ्टवेयर) के Packages (तैयार कोड के समूह) अलग रखने के लिए Virtual Environment बनाएँ:

```bash
python -m venv .venv
```

Linux / macOS में Activate (चालू) करें:

```bash
source .venv/bin/activate
```

Windows PowerShell में Activate करें:

```powershell
.venv\Scripts\Activate.ps1
```

**शब्दों के अर्थ**

| शब्द | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Virtual | आभासी | सॉफ्टवेयर द्वारा बनाया गया |
| Environment | वातावरण | किसी प्रोग्राम के चलने की व्यवस्था |
| Package | पैकेज | पहले से बना कोड, जिसे अपने प्रोग्राम में इस्तेमाल कर सकते हैं |
| Dependency | निर्भरता | प्रोग्राम चलाने के लिए जरूरी पैकेज या चीज |
| Activate | सक्रिय / चालू करना | बनाए गए वातावरण का उपयोग शुरू करना |

Package इंस्टॉल करने का उदाहरण:

```bash
python -m pip install pytest
```

यहाँ `pip` पैकेज इंस्टॉल करने का Tool (उपकरण) है और `pytest` Python Code के Tests (जाँच) लिखने और चलाने की Library (तैयार कोड का संग्रह) है।

## 5. अपने Tools समझें

| शब्द | हिंदी अर्थ | काम |
|---|---|---|
| File | फाइल | डेटा या कोड रखने की इकाई |
| Folder | फ़ोल्डर | फाइलों को व्यवस्थित रखने की जगह |
| Extension | एक्सटेंशन | फाइल के नाम का आखिरी हिस्सा, जैसे `.py` |
| Path | पाथ / रास्ता | कंप्यूटर में फाइल या फोल्डर का पता |
| Python interpreter | Python दुभाषिया | Python Code को पढ़कर चलाने वाला प्रोग्राम |
| Git | वर्जन कंट्रोल टूल | कोड में हुए बदलावों का इतिहास रखने वाला टूल |
| Repository (Repo) | भंडार | प्रोजेक्ट की फाइलों और उनके इतिहास की जगह |
| Status | स्थिति | बदलावों की मौजूदा जानकारी |
| Add | जोड़ना | बदलाव को Commit के लिए तैयार करना |
| Commit | बदलाव का रिकॉर्ड | बदलावों का एक सुरक्षित रिकॉर्ड बनाना |
| Push | भेजना | अपने Commit को GitHub पर भेजना |

Git की शुरुआती Commands:

```bash
git status
git add .
git commit -m "My first commit"
git push
```

## 6. Exercises (अभ्यास)

1. स्क्रीन पर अपना नाम और सीखने का लक्ष्य दिखाएँ।
2. Terminal से Python Script चलाएँ।
3. Virtual Environment बनाएँ और Activate करें।
4. अपने शब्दों में Python, Editor और Terminal का अंतर बताएँ।
5. `python --version` चलाकर अपना Python Version लिखें।

## 7. Quick Test (छोटी परीक्षा)

1. Python क्या है?
2. Editor किस काम आता है?
3. Terminal किस काम आता है?
4. Virtual Environment क्यों बनाते हैं?
5. Package और Dependency में क्या अंतर है?
6. Git का `commit` और `push` क्या करते हैं?

**सीखने का नियम:** पहले खुद कोशिश करें, फिर अपने उत्तर और Code को जाँचें। केवल Copy-Paste (बिना समझे नकल करना) न करें।
