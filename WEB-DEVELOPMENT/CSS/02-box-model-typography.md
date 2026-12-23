# CSS 02 — Box Model, Units and Typography (बॉक्स मॉडल, माप और अक्षर शैली)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Box Model | बॉक्स मॉडल | हर Element की जगह का हिसाब |
| Content | सामग्री | Text या Image |
| Padding | अंदरूनी दूरी | Content और Border के बीच |
| Border | किनारा | बॉक्स की सीमा |
| Margin | बाहरी दूरी | दूसरे Elements से फासला |
| Width | चौड़ाई | क्षैतिज माप |
| Height | ऊँचाई | लंबवत माप |
| Unit | माप की इकाई | px, rem, % |
| Typography | अक्षर सज्जा | Font, Size, Line Height |
| Line height | पंक्ति ऊँचाई | लाइनों के बीच जगह |
| Responsive unit | अनुकूल माप | स्क्रीन के अनुसार बदलने वाली इकाई |

## 1. Box Model

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

.card {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  margin: 16px;
}
```

- Content: अंदर का वास्तविक डेटा।
- Padding: Content के चारों ओर अंदर की जगह।
- Border: बॉक्स का किनारा।
- Margin: बॉक्स के बाहर की जगह।
- `border-box`: Width में Padding और Border भी शामिल करता है।

## 2. Units (इकाइयाँ)

- `px`: CSS Pixel।
- `rem`: Root Font Size के आधार पर।
- `em`: वर्तमान/Parent Font Size के संदर्भ में।
- `%`: Parent के अनुपात में।
- `vw` / `vh`: Viewport की चौड़ाई/ऊँचाई का प्रतिशत।
- `fr`: CSS Grid में उपलब्ध स्थान का हिस्सा।

अधिकतर Text के लिए `rem`, Layout में Flex/Grid और जरूरत के अनुसार प्रतिशत/Viewport Units उपयोगी हैं।

## 3. Typography

```css
body {
  font-family: system-ui, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
}

h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 700;
  letter-spacing: -0.02em;
}
```

`clamp(min, preferred, max)` से आकार सीमा में Responsive होता है।

## अभ्यास

1. तीन Cards के Box Model की तुलना करें।
2. `content-box` और `border-box` देखें।
3. px और rem में Font Size सेट करें।
4. लंबा Paragraph पढ़ने योग्य बनाएँ।

## Mini Project — Article Layout

शीर्षक, लेखक, तारीख और लेख वाला पेज बनाएँ। सही Line Height, अधिकतम Content Width और Responsive Font रखें।

## Self-test

1. Padding और Margin में अंतर?
2. `box-sizing: border-box` का लाभ?
3. rem किस पर आधारित है?
4. `clamp()` क्यों उपयोगी है?
