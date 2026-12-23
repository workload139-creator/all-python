# HTML 05 — Advanced HTML (उन्नत HTML)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| Responsive image | स्क्रीन के अनुसार चित्र | अलग आकार पर उपयुक्त चित्र |
| Lazy loading | देर से लोड करना | जरूरत के पास आने पर संसाधन लोड |
| Media | ध्वनि/वीडियो सामग्री | Audio और Video |
| Embed | पेज में शामिल करना | बाहरी सामग्री दिखाना |
| Dialog | संवाद बॉक्स | Modal या संवाद |
| Data attribute | कस्टम डेटा विशेषता | `data-*` से अतिरिक्त जानकारी |
| Template | साँचा | बाद में उपयोग होने वाली HTML संरचना |
| Canvas | चित्र बनाने का क्षेत्र | JavaScript से Drawing |
| SVG | वेक्टर ग्राफिक्स | आकार बदलने पर साफ चित्र |
| Validation API | Form जाँच सुविधा | Browser की Constraint Validation |

## 1. Audio और Video

```html
<audio controls>
  <source src="audio/sample.mp3" type="audio/mpeg">
  आपका Browser Audio नहीं चला सकता।
</audio>

<video controls width="640" poster="images/preview.jpg">
  <source src="video/demo.mp4" type="video/mp4">
  आपका Browser Video नहीं चला सकता।
</video>
```

`controls` Browser के Play/Pause Controls दिखाता है। Video में Captions उपलब्ध कराना Accessibility के लिए अच्छा है।

## 2. Responsive Images

```html
<img
  src="images/photo-800.jpg"
  srcset="images/photo-400.jpg 400w, images/photo-800.jpg 800w"
  sizes="(max-width: 600px) 100vw, 800px"
  alt="पहाड़ों का दृश्य"
  loading="lazy"
  width="800"
  height="500">
```

Browser स्क्रीन और उपलब्ध स्थान के अनुसार उपयुक्त Image चुन सकता है। ऊपर की स्क्रीन पर दिखने वाले मुख्य Hero Image को बिना सोचे Lazy Load न करें।

## 3. Data Attributes

```html
<button data-product-id="42">विवरण देखें</button>
```

JavaScript में `element.dataset.productId` से पढ़ा जा सकता है। Data Attribute में Secret या संवेदनशील जानकारी न रखें।

## 4. Dialog और Template

```html
<dialog id="infoDialog">
  <p>जानकारी</p>
  <form method="dialog"><button>बंद करें</button></form>
</dialog>
<button id="openDialog">खोलें</button>

<template id="cardTemplate">
  <article class="card"><h2></h2><p></p></article>
</template>
```

Dialog को खोलने और Template को Clone करने के लिए JavaScript चाहिए; वह अगले Track में सीखेंगे।

## अभ्यास

1. Audio और Video Embed करें।
2. Responsive Image बनाएँ।
3. `data-*` Attribute पढ़ें।
4. Dialog को JavaScript से Open/Close करें।

## Mini Project — Media Portfolio

चित्र, Audio/Video, Article और Dialog वाला Portfolio बनाएँ। Media के लिए उपयोग अधिकार वाले संसाधन ही लें।

## Self-test

1. `srcset` का क्या लाभ है?
2. `loading="lazy"` क्या करता है?
3. `data-*` में कौन-सी जानकारी नहीं रखनी चाहिए?
4. Dialog को Interactive बनाने के लिए क्या चाहिए?
