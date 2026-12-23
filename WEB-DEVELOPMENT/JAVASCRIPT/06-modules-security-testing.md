# JavaScript 06 — Modules, Security and Testing (मॉड्यूल, सुरक्षा और जाँच)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Module | अलग JavaScript फाइल | Code बाँटने का तरीका |
| Export | बाहर उपलब्ध कराना | दूसरे Module को देना |
| Import | दूसरे Module से लेना | Code इस्तेमाल करना |
| Dependency | निर्भरता | जिस Code/Package की जरूरत हो |
| Error handling | त्रुटि सँभालना | समस्या पर उचित जवाब |
| XSS | Cross-Site Scripting | पेज में अनचाहा Script चलने का जोखिम |
| Sanitization | सुरक्षित सफाई | अविश्वसनीय HTML से खतरनाक हिस्सा हटाना |
| CSP | Content Security Policy | Browser में Content चलने के नियम |
| Unit test | छोटे हिस्से की जाँच | Function सही है या नहीं |
| Debugging | गलती खोजना | समस्या का कारण ढूँढना |
| Linting | Code नियम जाँच | संभावित गलतियाँ/शैली ढूँढना |
| Build tool | निर्माण उपकरण | Assets तैयार करने का Tool |

## 1. JavaScript Modules

`math.js`:

```javascript
export function add(a, b) {
  return a + b;
}
```

`main.js`:

```javascript
import { add } from "./math.js";
console.log(add(2, 3));
```

HTML:

```html
<script type="module" src="main.js"></script>
```

Modules को सामान्यतः Local Web Server से चलाएँ; केवल `file://` खोलने पर Browser Restrictions आ सकती हैं।

## 2. Error Handling

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("शून्य से भाग नहीं कर सकते");
  }
  return a / b;
}

try {
  console.log(divide(10, 0));
} catch (error) {
  console.error(error.message);
}
```

## 3. Frontend Security

- User Text को `textContent` से दिखाएँ।
- Untrusted Data को `innerHTML` में सीधे न डालें।
- Third-party Scripts सोच-समझकर जोड़ें।
- Secrets, Passwords या Private Tokens Frontend में न रखें।
- Authentication और Authorization Server पर जाँचें।
- Dependency Updates और HTTPS का ध्यान रखें।
- Content Security Policy (CSP) सुरक्षा की एक अतिरिक्त परत है, अकेला समाधान नहीं।

## 4. Testing और Debugging

- Browser Console: JavaScript Errors।
- Network Tab: API Requests और Responses।
- Elements Tab: DOM की जाँच।
- Breakpoints: Code को एक जगह रोककर Variables देखना।
- Unit Tests: छोटे Functions के अपेक्षित परिणाम जाँचना।
- Accessibility Tests: Keyboard और Screen Reader से जाँचना।

## अभ्यास

1. अलग Module में Calculator Functions रखें।
2. गलत Input पर Error Throw करें।
3. XSS से बचने के लिए Text Content उपयोग करें।
4. Function के लिए Normal, Boundary और Invalid Input Tests लिखें।

## Mini Project — Frontend Dashboard

HTML, CSS और JavaScript Modules से Dashboard बनाएँ। इसमें Navigation, Cards, Form, API Data, Loading/Error States और Responsive Layout हों।

## Self-test

1. Export और Import क्या करते हैं?
2. Module Script कैसे जोड़ते हैं?
3. XSS से बचने के लिए Text कहाँ डालें?
4. API की अनुमति Server पर क्यों जाँची जाती है?
5. Unit Test किसे कहते हैं?
