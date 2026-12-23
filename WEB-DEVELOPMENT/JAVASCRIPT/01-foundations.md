# JavaScript 01 — Foundations (बुनियाद)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| JavaScript | प्रोग्रामिंग भाषा | पेज में व्यवहार जोड़ती है |
| Variable | चर | डेटा रखने का नाम |
| Declaration | घोषणा | Variable बनाना |
| Assignment | मान देना | Variable में Value रखना |
| Constant | स्थिर नाम | दोबारा Assign न होने वाला Binding |
| String | टेक्स्ट | अक्षरों का डेटा |
| Number | संख्या | Integer और Decimal दोनों |
| Boolean | सत्य/असत्य | true या false |
| Undefined | मान तय नहीं | घोषित पर मान न दिया गया |
| Null | जानबूझकर खाली | खाली Value |
| Operator | क्रिया-चिह्न | मानों पर काम |
| Strict equality | सख्त समानता | Value और Type दोनों की तुलना |
| Type coercion | प्रकार का स्वतः बदलना | JavaScript द्वारा Type बदलना |

## 1. JavaScript चलाएँ

`index.html`:

```html
<!doctype html>
<html lang="hi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>JS अभ्यास</title>
  <script src="script.js" defer></script>
</head>
<body>
  <h1>JavaScript सीखें</h1>
</body>
</html>
```

`script.js`:

```javascript
"use strict";

const learner = "Ajay";
let lessonsCompleted = 0;

console.log("Namaste", learner);
lessonsCompleted += 1;
console.log(lessonsCompleted);
```

- `const`: दोबारा Assign न होने वाला Variable Binding।
- `let`: बदला जा सकने वाला Variable।
- `var`: पुराना तरीका; नए Code में सामान्यतः `let`/`const` बेहतर।
- `console.log()`: Console में परिणाम दिखाता है।
- `+=`: मौजूदा मान में जोड़कर वापस रखता है।
- `"use strict"`: Strict Mode चालू करता है।

## 2. Data Types

मुख्य Primitive Types: String, Number, Boolean, Undefined, Null, BigInt और Symbol। Object Type में Object, Array और Function शामिल हैं।

```javascript
const name = "Asha";
const age = 20;
const active = true;
const missing = null;

console.log(typeof name);
console.log(typeof age);
console.log(typeof active);
console.log(typeof missing); // "object" — ऐतिहासिक JavaScript व्यवहार
```

## 3. Conversion और Comparison

```javascript
const entered = "42";
const number = Number(entered);
console.log(number + 8); // 50
console.log(42 === "42"); // false
```

जहाँ संभव हो `===` और `!==` का प्रयोग करें। `==` Type Coercion कर सकता है।

## अभ्यास

1. नाम, उम्र और शहर के Variables बनाएँ।
2. दो Numbers लेकर जोड़ें।
3. `typeof` से Types देखें।
4. `==` और `===` के परिणाम तुलना करें।

## Mini Project — Age Information

उम्र को Number में बदलें, गलत Input जाँचें और साफ संदेश दिखाएँ।

## Self-test

1. `let` और `const` में अंतर?
2. `null` और `undefined` में अंतर?
3. `===` क्यों उपयोगी है?
4. `typeof null` का परिणाम क्या है?
