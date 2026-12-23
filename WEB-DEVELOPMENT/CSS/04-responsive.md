# CSS 04 — Responsive Design (हर स्क्रीन के लिए डिजाइन)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| Responsive Design | स्क्रीन के अनुसार बदलने वाला डिजाइन | मोबाइल से Desktop तक सही दिखना |
| Viewport | Browser का दिखने वाला क्षेत्र | स्क्रीन में उपलब्ध पेज जगह |
| Media Query | स्क्रीन/डिवाइस की शर्त | खास Width पर CSS |
| Breakpoint | बदलाव की सीमा | जहाँ Layout बदलता है |
| Mobile-first | पहले मोबाइल डिजाइन | छोटी स्क्रीन से शुरुआत |
| Fluid | लचीला | उपलब्ध जगह के अनुसार फैलना |
| Overflow | सीमा से बाहर निकलना | Content स्क्रीन से बाहर जाना |
| Container | सामग्री का सीमित क्षेत्र | Content की अधिकतम चौड़ाई |

## 1. Viewport Meta Tag

HTML के `head` में रखें:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

## 2. Mobile-first CSS

```css
.container {
  width: min(100% - 2rem, 1100px);
  margin-inline: auto;
}

.layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 700px) {
  .layout {
    grid-template-columns: 2fr 1fr;
  }
}
```

पहले छोटी स्क्रीन का एक Column Layout है। 700px से बड़ी स्क्रीन पर दो Columns हो जाते हैं।

## 3. Responsive Images और Text

```css
img {
  max-width: 100%;
  height: auto;
}

h1 {
  font-size: clamp(1.8rem, 4vw, 3rem);
}
```

## 4. Testing

Browser DevTools के Device Toolbar से अलग स्क्रीन आकार जाँचें। केवल एक मोबाइल आकार पर निर्भर न रहें। Horizontal Scroll, छोटे Buttons, कटे हुए Text और खराब Navigation देखें।

## अभ्यास

1. Desktop Layout को Mobile-first बनाएँ।
2. 320px से 1440px तक जाँचें।
3. Image Overflow रोकें।
4. Navigation को छोटी स्क्रीन पर Wrap या Menu में बदलें।

## Mini Project — Responsive Landing Page

Hero, Features, Pricing और Footer वाला Page बनाएँ। मोबाइल, Tablet और Desktop पर ठीक दिखना चाहिए।

## Self-test

1. Viewport Meta Tag क्यों जरूरी है?
2. Breakpoint क्या है?
3. Mobile-first क्या होता है?
4. Horizontal Overflow कैसे ढूँढेंगे?
