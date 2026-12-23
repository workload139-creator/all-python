# JavaScript 04 — DOM, Events and Forms (वेब पेज, घटनाएँ और फॉर्म)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| DOM | दस्तावेज़ वस्तु मॉडल | HTML का Tree रूप |
| Document | HTML दस्तावेज़ | पूरा पेज |
| Element | HTML तत्व | जैसे Button |
| Selector | चयनकर्ता | पेज से Element ढूँढना |
| Event | घटना | Click, Submit, Input |
| Event listener | घटना सुनने वाला | घटना होने पर Function चलाना |
| Handler | घटना सँभालने वाला Function | Event का जवाब |
| Target | घटना का लक्ष्य | जिस Element पर घटना हुई |
| Form data | फॉर्म का डेटा | User द्वारा भरी जानकारी |
| Prevent default | सामान्य क्रिया रोकना | जैसे Form का Reload रोकना |
| Text content | टेक्स्ट सामग्री | Element के अंदर का Text |

## 1. HTML और JavaScript

`index.html`:

```html
<h1 id="heading">नमस्ते</h1>
<button id="changeButton" type="button">बदलें</button>
<script src="script.js" defer></script>
```

`script.js`:

```javascript
const heading = document.querySelector("#heading");
const button = document.querySelector("#changeButton");

button.addEventListener("click", () => {
  heading.textContent = "आपने Button दबाया!";
});
```

- `querySelector`: CSS Selector से पहला Element खोजता है।
- `addEventListener`: Event सुनता है।
- `click`: Mouse/Keyboard से Button Activate होने की घटना।
- `textContent`: सुरक्षित तरीके से Text बदलता है।

## 2. Form Submit

```html
<form id="loginForm">
  <label for="email">ईमेल</label>
  <input id="email" name="email" type="email" required>
  <button>जमा करें</button>
  <p id="message" aria-live="polite"></p>
</form>
```

```javascript
const form = document.querySelector("#loginForm");
const message = document.querySelector("#message");

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const formData = new FormData(form);
  const email = formData.get("email");
  message.textContent = `आपका ईमेल: ${email}`;
});
```

यह केवल Local Demo है; वास्तविक Login के लिए सुरक्षित Backend, Password Handling और Server Validation चाहिए।

## 3. innerHTML से सावधान

User Input को सीधे `innerHTML` में न डालें; इससे XSS जोखिम हो सकता है। Text दिखाने के लिए `textContent` चुनें। HTML बनाना जरूरी हो तो भरोसेमंद Sanitization और सुरक्षित Design अपनाएँ।

## अभ्यास

1. Button Click पर Heading बदलें।
2. Counter बनाएं जिसमें Increase/Decrease हों।
3. Form Submit पर Input पढ़ें।
4. Todo Item जोड़ें और हटाएँ।
5. Keyboard से सभी Controls चलाएँ।

## Mini Project — Todo App

Task जोड़ना, पूरा करना और हटाना। पहले Memory में रखें; बाद में Local Storage सीखकर Persistence जोड़ें।

## Self-test

1. DOM क्या है?
2. Event Listener किसलिए?
3. `preventDefault()` क्या करता है?
4. User Input को `innerHTML` में सीधे डालना खतरनाक क्यों?
