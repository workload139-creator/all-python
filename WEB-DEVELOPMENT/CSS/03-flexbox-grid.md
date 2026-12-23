# CSS 03 — Flexbox and Grid (लचीला और ग्रिड Layout)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| Layout | व्यवस्था | Elements की जगह |
| Flexbox | एक दिशा का लचीला Layout | Row या Column में Items |
| Grid | पंक्ति-कॉलम Layout | दो दिशाओं में व्यवस्था |
| Container | मुख्य डिब्बा | Parent Element |
| Item | हिस्सा | Container का Child |
| Main axis | मुख्य दिशा | Flex की दिशा |
| Cross axis | दूसरी दिशा | Main Axis के लंबवत |
| Gap | बीच की दूरी | Items के बीच जगह |
| Alignment | संरेखण | Items की स्थिति |
| Track | Grid की पंक्ति/कॉलम | Grid का एक हिस्सा |

## 1. Flexbox

```css
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}
```

- `display: flex`: Flex Container बनाता है।
- `justify-content`: Main Axis पर जगह बाँटता है।
- `align-items`: Cross Axis पर Align करता है।
- `gap`: Items के बीच दूरी।
- `flex-wrap`: जगह कम होने पर अगली Line की अनुमति देता है।

## 2. CSS Grid

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}
```

तीन बराबर Columns बनते हैं। `minmax(0, 1fr)` छोटे Viewport पर Overflow कम करने में मदद करता है।

## 3. Responsive Grid

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));
  gap: 1rem;
}
```

Available Width के अनुसार Cards की Columns संख्या बदलती है।

## Flexbox या Grid?

- एक दिशा में Items व्यवस्थित करने के लिए Flexbox।
- Rows और Columns दोनों नियंत्रित करने के लिए Grid।
- दोनों को एक पेज में साथ इस्तेमाल कर सकते हैं।

## अभ्यास

1. Navbar को Flexbox से बनाएँ।
2. तीन कॉलम वाला Product Grid बनाएँ।
3. `justify-content` के अलग मान देखें।
4. `auto-fit` और `minmax` आजमाएँ।

## Mini Project — Product Gallery

Responsive Product Cards बनाएँ; हर Card में चित्र, नाम, कीमत और Button हो।

## Self-test

1. Flexbox किस प्रकार का Layout है?
2. Grid में `fr` का अर्थ?
3. Main Axis और Cross Axis?
4. `gap` क्या करता है?
