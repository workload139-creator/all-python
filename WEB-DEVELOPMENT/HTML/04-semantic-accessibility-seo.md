# HTML 04 — Semantic HTML, Accessibility and SEO (अर्थपूर्ण HTML, पहुँच और खोज अनुकूलता)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| Semantic | अर्थपूर्ण | Tag अपने काम का अर्थ बताता है |
| Accessibility | सुगम्यता | हर व्यक्ति के लिए इस्तेमाल योग्य |
| Screen reader | स्क्रीन पढ़ने वाला सहायक Software | पेज को आवाज में पढ़ सकता है |
| Landmark | मुख्य क्षेत्र की पहचान | Header, Nav, Main आदि |
| SEO | खोज इंजन अनुकूलन | Search में पेज समझने योग्य बनाना |
| Metadata | पेज की जानकारी | Title, Description |
| Heading hierarchy | शीर्षकों का क्रम | h1, h2, h3 का सही क्रम |
| Keyboard navigation | कीबोर्ड से चलाना | Mouse के बिना उपयोग |
| Focus | सक्रिय तत्व | अभी Keyboard किस Element पर है |
| Contrast | रंगों का अंतर | टेक्स्ट साफ पढ़ने योग्य होना |

## 1. Semantic Layout

```html
<header>
  <h1>मेरी वेबसाइट</h1>
</header>
<nav aria-label="मुख्य नेविगेशन">
  <a href="#about">परिचय</a>
  <a href="#projects">प्रोजेक्ट</a>
</nav>
<main>
  <section id="about">
    <h2>मेरे बारे में</h2>
    <p>मैं Web Development सीख रहा हूँ।</p>
  </section>
  <section id="projects">
    <h2>मेरे प्रोजेक्ट</h2>
    <article>
      <h3>पहला प्रोजेक्ट</h3>
      <p>एक छोटा पेज।</p>
    </article>
  </section>
</main>
<footer>संपर्क जानकारी</footer>
```

`header` परिचय/ऊपरी भाग, `nav` नेविगेशन, `main` मुख्य सामग्री, `section` विषय का भाग, `article` स्वतंत्र सामग्री और `footer` अंतिम जानकारी के लिए है।

## 2. Metadata और SEO

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>HTML सीखें — Beginner Guide</title>
  <meta name="description" content="हिंदी में HTML की बुनियादी जानकारी और अभ्यास।">
</head>
```

हर पेज का स्पष्ट Title और उपयोगी Description रखें। सही Heading क्रम और अर्थपूर्ण Link Text लिखें। SEO में सामग्री की गुणवत्ता भी महत्वपूर्ण है; केवल Meta Tags से Ranking सुनिश्चित नहीं होती।

## 3. Accessibility Checklist

- हर अर्थपूर्ण Image का उपयोगी `alt` हो।
- Form Inputs के Labels हों।
- सभी Buttons और Links Keyboard से चलें।
- Focus दिखाई दे।
- रंग अकेले सूचना देने का तरीका न हो।
- Heading क्रम तार्किक हो।
- Link Text जैसे “यहाँ क्लिक करें” की जगह उद्देश्य बताए।

## अभ्यास

1. Div-only Layout को Semantic Elements में बदलें।
2. Keyboard से पूरा पेज चलाएँ।
3. बिना चित्र के alt Text की उपयोगिता समझें।
4. हर Page के लिए अलग Title और Description लिखें।

## Mini Project — Accessible News Article

Header, Navigation, Main, Article, Author Details और Footer वाला Article Page बनाएँ। Keyboard और Screen Reader के साथ जाँच करें।

## Self-test

1. Semantic HTML क्या है?
2. `main` और `section` का उपयोग?
3. Accessibility केवल दिव्यांग लोगों के लिए ही क्यों नहीं है?
4. SEO की Ranking की गारंटी Meta Tags क्यों नहीं देते?
