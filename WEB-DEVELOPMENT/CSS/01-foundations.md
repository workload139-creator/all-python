# CSS 01 — Foundations, Selectors and Cascade (CSS की बुनियाद)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| CSS | सजावट की शैली पत्रक | HTML को सुंदर बनाना |
| Rule | नियम | Selector और Declaration का समूह |
| Selector | चयनकर्ता | HTML Element चुनना |
| Declaration | Style घोषणा | Property और Value |
| Property | गुण | जैसे color |
| Value | मान | जैसे blue |
| Cascade | नियमों का क्रम | तय करता है कौन-सा Style लागू होगा |
| Specificity | चयन प्राथमिकता | Rule की ताकत |
| Inheritance | विरासत | Parent से कुछ Style मिलना |
| External stylesheet | बाहरी CSS फाइल | अलग .css फाइल |

## 1. CSS जोड़ने के तीन तरीके

बेहतर तरीका External Stylesheet है:

```html
<link rel="stylesheet" href="style.css">
```

`style.css`:

```css
body {
  font-family: Arial, sans-serif;
  color: #222;
  background: #f5f5f5;
}

h1 {
  color: #1457a6;
}
```

Inline Style भी संभव है, लेकिन बड़े Project में उसे कम रखें। Internal Style के लिए `<style>` होता है।

## 2. Selectors

```css
/* Element selector */
p { line-height: 1.6; }

/* Class selector */
.card { padding: 16px; }

/* ID selector */
#main-title { color: navy; }

/* Attribute selector */
input[type="email"] { border: 1px solid gray; }

/* Descendant selector */
nav a { text-decoration: none; }
```

Class को कई Elements पर लगा सकते हैं। ID एक पेज में एक Unique Element के लिए रखें।

## 3. Cascade और Specificity

एक ही Property पर कई Rules हों तो Origin, Importance, Cascade Layers और Specificity सहित Cascade नियम तय करते हैं। सरल शुरुआत में: ID Selector की Specificity Class से अधिक और Class की Element से अधिक होती है। `!important` का अधिक उपयोग न करें।

## 4. CSS Comment

```css
/* यह CSS टिप्पणी है */
```

## अभ्यास

1. HTML पेज में External CSS जोड़ें।
2. Class, ID और Element Selector आजमाएँ।
3. एक ही Element पर दो रंग लगाकर Cascade देखें।
4. Browser DevTools में Computed Style पढ़ें।

## Mini Project — Profile Card

नाम, फोटो, परिचय और बटन वाला Card बनाएँ। रंग, Font और दूरी CSS से सेट करें।

## Self-test

1. Selector और Property में अंतर?
2. Class और ID में अंतर?
3. External CSS का लाभ?
4. Specificity क्या बताती है?
