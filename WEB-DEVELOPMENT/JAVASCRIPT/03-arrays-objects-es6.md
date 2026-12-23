# JavaScript 03 — Arrays, Objects and Modern JavaScript (सूचियाँ, वस्तुएँ और आधुनिक JS)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Array | क्रम वाली सूची | कई मान एक साथ |
| Object | वस्तु | Property और Value का समूह |
| Property | गुण / Key | Object की जानकारी |
| Method | विधि | Object में रखा Function |
| Destructuring | हिस्से निकालना | Array/Object से मान अलग करना |
| Spread | फैलाना | `...` से मान खोलना/कॉपी करना |
| Rest | बाकी मान | कई मानों को एकत्र करना |
| Template literal | टेम्पलेट टेक्स्ट | Backticks वाला String |
| Optional chaining | सुरक्षित श्रृंखलाबद्ध पहुँच | `?.` से nullish स्थिति सँभालना |
| Nullish coalescing | खाली मान पर Default | `??` |
| Immutable update | नया डेटा बनाकर बदलाव | मूल Object/Array न बदलना |

## 1. Arrays

```javascript
const skills = ["HTML", "CSS", "JavaScript"];
skills.push("Python");
console.log(skills[0]);
console.log(skills.length);
```

Array Index 0 से शुरू होता है। `push` अंत में Item जोड़ता है।

## 2. Objects

```javascript
const student = {
  name: "Asha",
  marks: 88,
  greet() {
    return `Hello, ${this.name}`;
  }
};

console.log(student.name);
console.log(student.greet());
```

Object में Key-Value Properties होती हैं। `this` इस Method Call के संदर्भ में Object को दर्शाता है।

## 3. Destructuring और Spread

```javascript
const user = { name: "Asha", city: "Datia" };
const { name, city } = user;

const original = [1, 2];
const copy = [...original, 3];
console.log(name, city, copy);
```

Spread से Array/Object की Shallow Copy बन सकती है; Nested Objects की Deep Copy अपने आप नहीं होती।

## 4. Optional Chaining और Default

```javascript
const profile = { contact: null };
console.log(profile.contact?.email ?? "ईमेल उपलब्ध नहीं");
```

`?.` null या undefined पर सुरक्षित रूप से रुकता है। `??` केवल nullish मान पर Default देता है।

## अभ्यास

1. Students की Array बनाकर Marks Filter करें।
2. Object में Method जोड़ें।
3. Destructuring से नाम निकालें।
4. Spread से नया Object बनाएँ।
5. Optional Chaining से Missing Property सँभालें।

## Mini Project — Student Records

Student Objects की Array से Search, Add, Update और Summary दिखाने वाला Console App बनाएँ।

## Self-test

1. Array और Object में अंतर?
2. Destructuring क्या करता है?
3. Spread Copy Deep Copy क्यों नहीं?
4. `||` और `??` में क्या अंतर है?
