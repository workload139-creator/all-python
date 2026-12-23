# Complete Python Roadmap (Python सीखने का पूरा रास्ता)

इसे Checklist (काम पूरा होने की सूची) की तरह इस्तेमाल करें। अगले Level पर तभी जाएँ जब आप अभ्यास बिना Lesson कॉपी किए हल कर सकें।

## Level 0 — Computer and Setup (कंप्यूटर और शुरुआती तैयारी)

- [ ] Files (फाइलें), Folders (फ़ोल्डर), Extensions (फाइल का प्रकार बताने वाला आखिरी हिस्सा), Terminal (कमांड लिखने की जगह) और Paths (फाइल के पते) समझें।
- [ ] Python 3 और VS Code या दूसरा Editor (कोड लिखने का सॉफ्टवेयर) इंस्टॉल करें।
- [ ] `python --version` चलाएँ, Virtual Environment (अलग Python वातावरण) बनाएँ और Script (चलाने योग्य कोड फाइल) चलाएँ।
- [ ] Git के Basics (बुनियादी बातें) सीखें: status, add, commit, push और branches (कोड की अलग विकास शाखाएँ)।

## Level 1 — Beginner (शुरुआती स्तर)

- [ ] print, comments (कोड में लिखी समझाने वाली टिप्पणियाँ), indentation (कोड की शुरुआत में खाली जगह) और syntax (कोड लिखने के नियम)
- [ ] Variables (चर / डेटा रखने के नाम), naming (नाम रखने के नियम) और core data types (मुख्य डेटा प्रकार)
- [ ] Arithmetic (गणित), comparison (तुलना), logical (तार्किक) और assignment operators (मान देने वाले चिन्ह)
- [ ] input(), output formatting (परिणाम को सजाकर दिखाना) और type conversion (डेटा का प्रकार बदलना)
- [ ] if / elif / else — शर्त के आधार पर निर्णय
- [ ] for, while, range, break और continue — बार-बार काम करने और Loop (दोहराव) को नियंत्रित करने के तरीके
- [ ] Strings (टेक्स्ट), indexing (स्थान से अक्षर पाना), slicing (टुकड़ा निकालना) और methods (तैयार क्रियाएँ)
- [ ] list (सूची), tuple (न बदली जाने वाली सूची), set (अद्वितीय मानों का समूह) और dict (कुंजी-मूल्य शब्दकोश)
- [ ] Functions (काम करने वाले कोड के हिस्से), parameters (इनपुट नाम), return (परिणाम लौटाना) और scope (चर कहाँ उपलब्ध है)
- [ ] Exceptions (चलते समय आने वाली त्रुटियाँ) और debugging (गलती खोजना और ठीक करना)

**Milestone (महत्वपूर्ण लक्ष्य):** Calculator (गणना करने वाला प्रोग्राम), Number Guessing Game (संख्या अनुमान खेल) और Marks Report (अंकों की रिपोर्ट) बनाएँ।

## Level 2 — Core / Intermediate (मुख्य और मध्यम स्तर)

- [ ] imports, modules (कोड की फाइल/इकाई), packages (तैयार कोड संग्रह) और pip (पैकेज इंस्टॉल करने का टूल)
- [ ] Text, CSV और JSON files पढ़ना और लिखना
- [ ] pathlib और file-system safety (फाइल सिस्टम को सुरक्षित तरीके से संभालना)
- [ ] Classes (वर्ग), Objects (वस्तुएँ), inheritance (विरासत) और composition (कई हिस्सों को जोड़कर बनाना)
- [ ] Comprehensions (छोटे तरीके से नई सूची बनाना), iterables (जिन पर क्रम से जा सकते हैं), iterators (एक-एक मान देने वाले साधन) और generators (जरूरत पर मान बनाने वाले साधन)
- [ ] Decorators (फंक्शन के व्यवहार को लपेटकर बढ़ाने का तरीका) और context managers (संसाधन खोलने-बंद करने का प्रबंधन)
- [ ] Type hints (डेटा प्रकार के संकेत), docstrings (कोड का दस्तावेजी विवरण) और pytest से testing (जाँच)
- [ ] Git workflow (Git में बदलाव करने का क्रम) और Virtual Environments

**Milestone:** Expense Tracker CLI (Terminal में खर्च का हिसाब रखने वाला प्रोग्राम) बनाएँ, जिसमें डेटा सुरक्षित रहे और Tests हों।

## Level 3 — Advanced (उन्नत स्तर)

- [ ] Dunder methods (विशेष दोहरे अंडरस्कोर वाले तरीके) और Python data model (Python में वस्तुओं के काम करने के नियम)
- [ ] Mutability (बदल सकने की क्षमता), references (संदर्भ), copying (नकल बनाना) और garbage collection (बेकार मेमोरी साफ करना)
- [ ] Profiling (प्रोग्राम के प्रदर्शन को मापना) के बाद Optimization (तेज/कुशल बनाना)
- [ ] Threads (एक प्रोग्राम में काम की धाराएँ), Processes (अलग चलने वाली प्रक्रियाएँ) और GIL (Python में थ्रेड निष्पादन से जुड़ा Global Interpreter Lock; Version के अनुसार बदलाव समझें)
- [ ] asyncio, await, tasks (काम), cancellation (काम रद्द करना) और timeouts (समय सीमा)
- [ ] Logging (प्रोग्राम की गतिविधियों का रिकॉर्ड) और configuration (सेटिंग)
- [ ] Secure input handling (इनपुट को सुरक्षित संभालना), secrets (गुप्त जानकारी) और dependency updates (जरूरी पैकेज अपडेट करना)
- [ ] Layered architecture (कोड को अलग जिम्मेदार परतों में व्यवस्थित करना) और design trade-offs (डिजाइन के फायदे-नुकसान)

**Milestone:** Tests वाला concurrent file-processing tool (एक साथ कई फाइलें संभालने वाला टूल) बनाएँ।

## Level 4 — Backend Developer (बैकएंड डेवलपर)

- [ ] HTTP, JSON, REST, status codes (जवाब के स्थिति कोड) और request lifecycle (अनुरोध के शुरू से जवाब तक का क्रम)
- [ ] FastAPI routes (URL रास्ते), validation (जाँच), schemas (डेटा का ढाँचा) और dependency injection (जरूरी सेवाएँ अपने आप उपलब्ध कराना)
- [ ] SQL, indexes (खोज तेज करने वाली संरचना), transactions (डेटाबेस के जुड़े कामों का समूह) और relational modeling (आपस में जुड़े टेबल का डिजाइन)
- [ ] ORM (Python Objects से Database चलाने का तरीका) और database migrations (डेटाबेस संरचना में बदलाव का रिकॉर्ड)
- [ ] Password hashing (पासवर्ड का सुरक्षित हैश), sessions/tokens (लॉगिन सत्र/पहचान टोकन) और authorization (किसे क्या करने की अनुमति है)
- [ ] Automated API tests (API की अपने आप होने वाली जाँच)
- [ ] Environment variables (बाहरी सेटिंग), deployment (ऐप को सर्वर पर चलाना), logs (रिकॉर्ड) और backups (सुरक्षित अतिरिक्त प्रतियाँ)

**Milestone:** Database वाला सुरक्षित Task Management API (कामों का प्रबंधन करने वाली सेवा) Deploy करें।

## Level 5 — Data and AI (डेटा और कृत्रिम बुद्धिमत्ता)

- [ ] NumPy arrays (बहु-मान वाली सारणियाँ), shapes (आकार), indexing (स्थान से डेटा पाना) और vectorization (एक साथ कई मानों पर गणना)
- [ ] pandas DataFrames (टेबल जैसा डेटा), cleaning (डेटा साफ करना), joins (टेबल जोड़ना) और aggregation (समूह का सार निकालना)
- [ ] Charts (चार्ट/आरेख) और descriptive statistics (डेटा का सार बताने वाले आँकड़े)
- [ ] Train/test split (डेटा को प्रशिक्षण और जाँच में बाँटना), leakage (जाँच का डेटा गलती से प्रशिक्षण में चला जाना), baselines (तुलना का शुरुआती स्तर) और metrics (मापदंड)
- [ ] scikit-learn pipelines (मशीन लर्निंग के चरणों की श्रृंखला) और cross-validation (अलग-अलग हिस्सों पर मॉडल की जाँच)
- [ ] Uncertainty (अनिश्चितता) समझाएँ; Random Events (यादृच्छिक घटनाओं) के परिणाम की गारंटी देने वाले Prediction (भविष्यवाणी) न करें।

**Milestone:** दोहराए जा सकने वाला Data Analysis (डेटा विश्लेषण) Project और सही तरीके से जाँचा गया ML Project बनाएँ।

## Portfolio Finish Line (काम दिखाने का संग्रह)

- [ ] 10 छोटे अभ्यास
- [ ] 5 Beginner/Intermediate Projects (शुरुआती/मध्यम प्रोजेक्ट)
- [ ] 2 Tests वाले Backend Projects
- [ ] 1 Data Analysis Project
- [ ] 1 Capstone (अंतिम बड़ा प्रोजेक्ट), जिसमें README, Tests, Screenshots (स्क्रीनशॉट) और Deployment Notes (चलाने/तैनात करने के निर्देश) हों।

सीखने में महारत के लिए दिनों की कोई तय संख्या नहीं है। कठिन विषय दोहराएँ और खुद प्रोजेक्ट बनाएँ।
