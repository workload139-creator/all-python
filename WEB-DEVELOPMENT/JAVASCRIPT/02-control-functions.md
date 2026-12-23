# JavaScript 02 — Conditions, Loops and Functions (शर्तें, दोहराव और फ़ंक्शन)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Condition | शर्त | सही/गलत जाँच |
| Branch | विकल्प/शाखा | शर्त के आधार पर Code |
| Loop | दोहराव | Code बार-बार चलाना |
| Iteration | एक चक्कर | Loop का एक चरण |
| Function | काम करने वाला Code | नाम देकर बार-बार चलाना |
| Parameter | इनपुट नाम | Function Definition में नाम |
| Argument | दिया गया मान | Function Call का Input |
| Return | परिणाम लौटाना | Function का जवाब |
| Scope | कार्य-क्षेत्र | Variable कहाँ उपलब्ध है |
| Arrow function | तीर फ़ंक्शन | छोटा Function Syntax |
| Callback | बाद में चलने वाला Function | दूसरे Function को दिया Function |

## 1. Conditions

```javascript
const marks = 78;

if (marks >= 90) {
  console.log("A");
} else if (marks >= 60) {
  console.log("B");
} else {
  console.log("Practice more");
}
```

## 2. Loops

```javascript
for (let i = 1; i <= 5; i += 1) {
  console.log(i);
}

let count = 0;
while (count < 3) {
  console.log(count);
  count += 1;
}
```

ध्यान रखें कि `while` की Condition कभी False होनी चाहिए, वरना अनंत Loop बन सकता है।

## 3. Functions

```javascript
function greet(name) {
  return `Namaste, ${name}`;
}

const add = (a, b) => a + b;

console.log(greet("Asha"));
console.log(add(4, 6));
```

- `function`: Function घोषित करता है।
- `name`: Parameter।
- `"Asha"`: Argument।
- `return`: परिणाम देता है।
- `=>`: Arrow Function का संकेत।
- Backtick वाला Template Literal `${...}` से Value जोड़ता है।

## 4. Array Methods में Callback

```javascript
const numbers = [1, 2, 3, 4];
const doubled = numbers.map((n) => n * 2);
const even = numbers.filter((n) => n % 2 === 0);
console.log(doubled, even);
```

`map` हर Item बदलकर नई Array देता है; `filter` शर्त पूरी करने वाले Items की नई Array देता है।

## अभ्यास

1. संख्या Even/Odd जाँचें।
2. 1 से 100 तक Sum निकालें।
3. दो Numbers का Function बनाएँ।
4. Array से केवल बड़े मान Filter करें।

## Mini Project — Quiz Logic

प्रश्नों की Array रखें, उत्तर जाँचें और Score निकालें।

## Self-test

1. Parameter और Argument में अंतर?
2. `for` और `while` कब चुनेंगे?
3. Arrow Function कैसे लिखते हैं?
4. `map` और `filter` में अंतर?
