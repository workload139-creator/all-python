# HTML 03 — Forms and Validation (फॉर्म और इनपुट जाँच)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| Form | जानकारी लेने का फॉर्म | User से डेटा लेना |
| Label | फ़ील्ड का नाम | Input किसलिए है |
| Input | इनपुट बॉक्स | डेटा भरने की जगह |
| Placeholder | उदाहरण संकेत | खाली Input में दिखने वाला संकेत |
| Required | अनिवार्य | भरना जरूरी |
| Validation | जाँच | डेटा सही है या नहीं |
| Submit | जमा करना | Form भेजना |
| Select | विकल्प चुनना | Dropdown |
| Option | विकल्प | Dropdown का एक मान |
| Textarea | बड़ा टेक्स्ट बॉक्स | कई पंक्तियों का Text |
| Fieldset | फ़ील्ड समूह | संबंधित Inputs का समूह |
| Legend | समूह का शीर्षक | Fieldset का नाम |

## 1. Accessible Form

```html
<form action="/register" method="post">
  <label for="username">यूज़रनेम</label>
  <input id="username" name="username" type="text" required minlength="3">

  <label for="email">ईमेल</label>
  <input id="email" name="email" type="email" required>

  <label for="age">उम्र</label>
  <input id="age" name="age" type="number" min="13" max="100">

  <button type="submit">रजिस्टर करें</button>
</form>
```

- `action`: डेटा किस URL पर भेजना है।
- `method="post"`: HTTP POST Request भेजता है।
- `label for` और Input का `id` एक समान होने चाहिए।
- `name`: भेजे जाने वाले डेटा की Key।
- `type="email"`: Browser की बुनियादी Email जाँच।
- `required`: खाली छोड़ने से रोकता है।
- `minlength`, `min`, `max`: सीमाएँ बताते हैं।

## 2. अन्य Form Controls

```html
<label for="course">कोर्स</label>
<select id="course" name="course">
  <option value="python">Python</option>
  <option value="web">Web Development</option>
</select>

<label for="message">संदेश</label>
<textarea id="message" name="message" rows="4"></textarea>

<label><input type="checkbox" name="terms" required> नियम स्वीकार हैं</label>
```

## 3. Security (सुरक्षा)

Browser की Validation उपयोगकर्ता अनुभव के लिए है, सुरक्षा की गारंटी नहीं। Server पर भी हर Input Validate करें। Password या निजी डेटा URL Query String में न भेजें। HTTPS और सुरक्षित Server-side Handling जरूरी हैं।

## अभ्यास

1. Login Form बनाएँ।
2. Registration Form में Email, Password और Date of Birth लें।
3. Radio, Checkbox और Select का प्रयोग करें।
4. Labels को Inputs से सही तरह जोड़ें।

## Mini Project — Student Registration Form

नाम, Email, कोर्स, उम्र और सहमति का Form बनाएँ। Server न हो तो Submit पर केवल Demo संदेश दिखाने के लिए आगे JavaScript सीखने के बाद इसे जोड़ा जा सकता है।

## Self-test

1. Label को Input से कैसे जोड़ते हैं?
2. `name` और `id` का अलग काम क्या है?
3. Browser Validation अकेली पर्याप्त क्यों नहीं?
4. GET और POST का सामान्य अंतर क्या है?
