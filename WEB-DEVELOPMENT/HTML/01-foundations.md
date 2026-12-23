# HTML 01 — Foundations (HTML की बुनियाद)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| HTML | वेब सामग्री की Markup भाषा | पेज का ढाँचा |
| HyperText | जुड़े हुए टेक्स्ट | एक पेज से दूसरे पेज तक Link |
| Markup Language | संरचना बताने वाली भाषा | सामग्री का प्रकार बताती है |
| Tag | टैग | `<h1>` जैसा संकेत |
| Element | तत्व | Tag और उसके अंदर की सामग्री |
| Attribute | विशेषता | Tag में अतिरिक्त जानकारी |
| Browser | ब्राउज़र | वेबसाइट खोलने वाला Software |
| Document | दस्तावेज़ | पूरा HTML पेज |
| Doctype | दस्तावेज़ प्रकार घोषणा | Browser को HTML Version बताना |
| Nesting | अंदर रखना | एक Element के भीतर दूसरा Element |
| Comment | टिप्पणी | Code में नोट, जो पेज पर नहीं दिखता |

## 1. पहला HTML पेज

`index.html` बनाएँ:

```html
<!doctype html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>मेरी पहली वेबसाइट</title>
</head>
<body>
  <h1>नमस्ते दुनिया!</h1>
  <p>मैं HTML सीख रहा हूँ।</p>
</body>
</html>
```

## 2. हर लाइन का अर्थ

- `<!doctype html>`: Browser को बताता है कि यह आधुनिक HTML दस्तावेज़ है।
- `<html lang="hi">`: पूरे पेज का Root Element; भाषा हिंदी बताई।
- `<head>`: पेज की Metadata (पेज के बारे में जानकारी) रखता है।
- `<meta charset="UTF-8">`: हिंदी सहित कई भाषाओं के अक्षरों की Encoding बताता है।
- `viewport`: मोबाइल स्क्रीन के अनुसार पेज की चौड़ाई सेट करने में मदद करता है।
- `<title>`: Browser Tab में दिखने वाला नाम।
- `<body>`: पेज पर दिखने वाली सामग्री।
- `<h1>`: मुख्य Heading (शीर्षक)।
- `<p>`: Paragraph (अनुच्छेद)।

## 3. Heading और Paragraph

`<h1>` से `<h6>` तक Headings होती हैं। Heading का चुनाव अर्थ और क्रम के अनुसार करें, केवल आकार के लिए नहीं।

```html
<h1>मुख्य शीर्षक</h1>
<h2>दूसरा भाग</h2>
<p>यह एक अनुच्छेद है।</p>
<strong>महत्वपूर्ण टेक्स्ट</strong>
<em>जोर देकर कहा गया टेक्स्ट</em>
```

## 4. Attributes और Nesting

```html
<p title="अतिरिक्त जानकारी">इस वाक्य पर माउस रखें।</p>
<a href="https://example.com">वेबसाइट खोलें</a>
```

`href` Link का पता है। Attribute सामान्यतः Opening Tag में लिखा जाता है।

## 5. Comments

```html
<!-- यह टिप्पणी Browser में पेज पर नहीं दिखाई देगी -->
```

ध्यान दें: Comment में Password या Secret Key कभी न रखें; HTML Source उपयोगकर्ता देख सकते हैं।

## अभ्यास

1. अपना नाम दिखाने वाला पेज बनाएँ।
2. h1, h2, p, strong और em का प्रयोग करें।
3. एक Link बनाएँ।
4. पेज की भाषा `hi` और फिर `en` करके अंतर देखें।

## Mini Project — Personal Profile Page

अपना परिचय, पढ़ाई, सीखने के लक्ष्य और संपर्क Link वाला पेज बनाएँ। अभी CSS की जरूरत नहीं।

## Self-test

1. HTML का पूरा नाम क्या है?
2. Tag और Element में क्या अंतर है?
3. `head` और `body` का काम क्या है?
4. `lang="hi"` क्यों लिखा?
5. HTML Comment में Secret रखना सुरक्षित क्यों नहीं?
