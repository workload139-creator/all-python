# Capstone — Ship Your Own Application (अपना ऐप बनाकर तैयार करें)

एक उपयोगी समस्या चुनें: student records (विद्यार्थी रिकॉर्ड), inventory (माल-सामान), finance tracker (आर्थिक हिसाब), tournament manager (टूर्नामेंट प्रबंधन), booking (बुकिंग) या learning tracker (सीखने की प्रगति का हिसाब)।

## Deliverables (जमा करने योग्य चीजें)

1. Problem statement (समस्या का विवरण) और user stories (उपयोगकर्ता क्या करना चाहता है, इसकी छोटी कहानियाँ)।
2. Architecture diagram (सॉफ्टवेयर की बनावट का चित्र) और folder structure (फोल्डरों की व्यवस्था)।
3. Database schema (डेटाबेस का ढाँचा) और migrations (डेटाबेस में बदलावों का रिकॉर्ड)।
4. API contract (API से भेजे और पाए जाने वाले डेटा के नियम) और input validation (इनपुट की जाँच)।
5. Authentication (पहचान की पुष्टि) और जहाँ जरूरी हो server-side authorization (सर्वर पर अनुमति की जाँच)।
6. Unit and integration tests (छोटे हिस्सों और जुड़े हुए हिस्सों की जाँच)।
7. Logging (गतिविधियों का रिकॉर्ड), configuration (सेटिंग) और secret management (गुप्त जानकारी को सुरक्षित रखना)।
8. Deployment guide (सर्वर पर चलाने का निर्देश) और health endpoint (ऐप सही चल रहा है या नहीं, जाँचने वाला URL)।
9. Backup/restore notes (सुरक्षित प्रति बनाने और वापस लाने के निर्देश)।
10. README में screenshots (स्क्रीनशॉट), setup (तैयारी) और limitations (सीमाएँ)।

## Suggested Layout (फोल्डर का सुझाया ढाँचा)

```text
app/
  api/          # routes and schemas (URL रास्ते और डेटा के ढाँचे)
  services/     # business rules (काम के नियम)
  repositories/ # database access (डेटाबेस तक पहुँच)
  models/       # persistence models (डेटा सहेजने के मॉडल)
  core/         # settings/security (सेटिंग और सुरक्षा)
tests/
migrations/
README.md
```

Requirements (जरूरतें) जितनी अनुमति दें, Design (बनावट) उतना ही सरल रखें। Capstone तब पूरा माना जाएगा जब दूसरा Developer इसे Install करके चला सके और इसके व्यवहार की जाँच कर सके — केवल Home Page सुंदर दिखने से Project पूरा नहीं होता।

## Review (जाँच)

- क्या दूसरा व्यक्ति ऐप चला सकता है?
- क्या Git में Secrets (पासवर्ड, API Keys या Tokens) नहीं हैं?
- क्या अलग-अलग परिस्थितियों की जाँच की गई है?
- क्या कोई User दूसरे User का डेटा देख सकता है?
- क्या Database में बदलाव दोबारा लागू किए जा सकते हैं?
- क्या डेटा का Backup और Restore किया जा सकता है?
- क्या Project की सीमाएँ लिखी गई हैं?
