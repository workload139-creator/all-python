# HTML 02 — Content, Links, Images and Tables (सामग्री, लिंक, चित्र और तालिकाएँ)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| Hyperlink | क्लिक करने योग्य लिंक | दूसरे पेज/स्थान पर जाना |
| URL | वेब पता | संसाधन का Address |
| Relative path | सापेक्ष रास्ता | वर्तमान Folder के आधार पर पता |
| Absolute URL | पूरा वेब पता | Scheme और Domain सहित |
| Image | चित्र | पेज पर फोटो |
| Alternative text (alt) | वैकल्पिक विवरण | स्क्रीन रीडर और चित्र न दिखने पर विवरण |
| List | सूची | Items का समूह |
| Ordered list | क्रमांक वाली सूची | 1, 2, 3 |
| Unordered list | बिना क्रम की सूची | Bullets |
| Table | तालिका | Rows और Columns |
| Caption | शीर्षक/विवरण | Table का नाम |
| Responsive | स्क्रीन के अनुसार ढलने वाला | मोबाइल/Desktop पर अनुकूल |

## 1. Links

```html
<a href="about.html">हमारे बारे में</a>
<a href="https://developer.mozilla.org/" target="_blank" rel="noopener noreferrer">MDN सीखें</a>
```

नई Tab में Link खोलते समय `rel="noopener noreferrer"` लगाएँ। केवल जरूरत होने पर `target="_blank"` प्रयोग करें।

## 2. Images

```html
<img src="images/profile.jpg" alt="नीली शर्ट पहने व्यक्ति का प्रोफाइल चित्र" width="240" height="240">
```

- `src`: चित्र का पता।
- `alt`: चित्र का अर्थपूर्ण विवरण। सजावटी चित्र के लिए `alt=""`।
- `width` और `height`: चित्र का आकार; इससे Layout Shift (लोड होते समय पेज का खिसकना) कम हो सकता है।

## 3. Lists

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>
<ol>
  <li>सीखें</li>
  <li>अभ्यास करें</li>
</ol>
```

`ul` Unordered List, `ol` Ordered List और `li` List Item है।

## 4. Tables

```html
<table>
  <caption>परीक्षा के अंक</caption>
  <thead>
    <tr><th scope="col">विषय</th><th scope="col">अंक</th></tr>
  </thead>
  <tbody>
    <tr><td>Python</td><td>85</td></tr>
    <tr><td>HTML</td><td>90</td></tr>
  </tbody>
</table>
```

Table का उपयोग वास्तविक Tabular Data के लिए करें, पेज का Layout बनाने के लिए नहीं।

## अभ्यास

1. तीन पेजों के बीच Navigation Links बनाएँ।
2. चित्र जोड़ें और सही alt लिखें।
3. Ordered और Unordered Lists बनाएँ।
4. Marks की Table बनाएँ जिसमें Caption और Header हों।

## Mini Project — Student Portfolio

About, Skills, Projects और Marks के अलग Sections बनाएँ। Navigation Link से हर Section तक जाएँ।

## Self-test

1. Relative और Absolute URL में अंतर?
2. `alt` क्यों जरूरी है?
3. Table में `th` और `td` का काम?
4. Table को Layout के लिए इस्तेमाल करना क्यों ठीक नहीं?
