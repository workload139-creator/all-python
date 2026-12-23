# CSS 05 — Advanced CSS (उन्नत CSS)

## शब्दार्थ

| English | हिंदी अर्थ | आसान मतलब |
|---|---|---|
| Pseudo-class | अवस्था चयनकर्ता | जैसे Hover या Focus |
| Pseudo-element | काल्पनिक उप-तत्व | जैसे `::before` |
| Custom Property | कस्टम CSS Variable | `--primary` जैसा नाम |
| Variable | परिवर्तनशील मान | बार-बार उपयोग होने वाला मान |
| Transition | बदलाव का सहज प्रभाव | Style परिवर्तन को Smooth करना |
| Transform | रूप/स्थिति बदलना | Move, Scale, Rotate |
| Animation | गति प्रभाव | Keyframes के जरिए बदलाव |
| Keyframes | Animation के मुख्य चरण | शुरू/बीच/अंत की स्थिति |
| Stacking context | परतों का संदर्भ | कौन-सा Element ऊपर दिखे |
| Reduced motion | कम गति पसंद | Animation कम करने की Accessibility Setting |

## 1. CSS Variables

```css
:root {
  --color-primary: #175cd3;
  --space: 1rem;
}

.button {
  background: var(--color-primary);
  padding: var(--space);
}
```

## 2. Pseudo-classes और Pseudo-elements

```css
button:hover { filter: brightness(0.9); }
button:focus-visible { outline: 3px solid orange; }
p::first-letter { font-size: 2rem; }
.card::before { content: "★"; }
```

`:hover` माउस Hover, `:focus-visible` Keyboard Focus और `::before` अतिरिक्त सजावटी सामग्री के लिए है।

## 3. Transition और Transform

```css
.card {
  transition: transform 180ms ease, box-shadow 180ms ease;
}
.card:hover {
  transform: translateY(-4px);
}
```

## 4. Keyframe Animation

```css
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

.notice {
  animation: fade-in 300ms ease both;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

गति कम पसंद करने वाले उपयोगकर्ता की System Setting का सम्मान करें।

## 5. Advanced Topics to Master

- Cascade Layers: `@layer reset, base, components, utilities;`
- Container Queries: Component के Container की Width पर Style बदलना।
- CSS Functions: `calc()`, `min()`, `max()`, `clamp()`।
- Stacking Context और `z-index`।
- CSS Architecture: नामकरण और Components को व्यवस्थित रखना।
- Print Styles: `@media print` से प्रिंट के लिए Page बनाना।

## अभ्यास

1. CSS Variables से Light/Dark Theme बनाएँ।
2. Focus-visible Style जोड़ें।
3. Hover Card Animation बनाएँ।
4. Reduced Motion Preference जाँचें।
5. Container Query वाला Card बनाएँ।

## Mini Project — Design System

Buttons, Cards, Forms, Typography, Colors और Spacing Tokens वाला छोटा CSS Design System बनाएँ।

## Self-test

1. Pseudo-class और Pseudo-element में अंतर?
2. CSS Variable कैसे बनाते हैं?
3. `transform` और `transition` में अंतर?
4. Reduced Motion का सम्मान क्यों जरूरी है?
