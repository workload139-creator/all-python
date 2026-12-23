# JavaScript 05 — Async, Promises and Fetch API (असमकालिक काम और API)

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Synchronous | क्रम से चलने वाला | अगला काम पिछले के बाद |
| Asynchronous | असमकालिक | इंतजार वाला काम अलग तरीके से पूरा |
| Promise | भविष्य के परिणाम का वादा | सफल/असफल होने वाला Async काम |
| Pending | लंबित | अभी पूरा नहीं |
| Fulfilled | सफलतापूर्वक पूरा | परिणाम मिल गया |
| Rejected | असफल | त्रुटि हुई |
| Async function | असमकालिक Function | Promise लौटाता है |
| Await | परिणाम का इंतजार | Async Function में Promise का परिणाम |
| Fetch API | नेटवर्क अनुरोध सुविधा | URL से डेटा लेना |
| HTTP status | HTTP स्थिति | Server का जवाब कोड |
| JSON | डेटा प्रारूप | संरचित Text |
| Network error | नेटवर्क त्रुटि | Request तक पहुँचने में समस्या |

## 1. Promise और Async/Await

```javascript
function waitBriefly() {
  return new Promise((resolve) => {
    setTimeout(() => resolve("काम पूरा"), 500);
  });
}

async function main() {
  const result = await waitBriefly();
  console.log(result);
}

main().catch(console.error);
```

- Promise भविष्य में मिलने वाले परिणाम का प्रतिनिधित्व करता है।
- `resolve` सफल परिणाम देता है।
- `setTimeout` दिए समय बाद Callback चलाता है।
- `async` Function Promise लौटाता है।
- `await` Promise के परिणाम की प्रतीक्षा करता है।
- `.catch()` त्रुटि सँभालता है।

## 2. Fetch API

```javascript
async function loadUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const users = await response.json();
    console.log(users);
  } catch (error) {
    console.error("डेटा लोड नहीं हुआ:", error);
  }
}

loadUsers();
```

महत्वपूर्ण: `fetch()` HTTP 404 या 500 पर सामान्यतः Promise Reject नहीं करता। इसलिए `response.ok` जाँचना जरूरी है। `response.json()` Body को JSON में पढ़ता है।

## 3. API Security

- API Keys और Secret Tokens को Frontend JavaScript में न रखें; Browser Source में दिख सकते हैं।
- HTTPS उपयोग करें।
- User Input Validate करें।
- CORS (Cross-Origin Resource Sharing) Browser की नीति है; यह Authentication का विकल्प नहीं।
- निजी API के लिए Server-side Authorization जरूरी है।

## अभ्यास

1. Promise बनाकर Resolve करें।
2. Async Function से Public Demo API पढ़ें।
3. Loading, Success और Error स्थिति दिखाएँ।
4. खराब URL और HTTP Error सँभालें।

## Mini Project — Live User Directory

Public Demo API से Users लाएँ, Loading/Error दिखाएँ और नाम से Search करें। वास्तविक निजी डेटा या Secret Key का उपयोग न करें।

## Self-test

1. Promise की तीन अवस्थाएँ?
2. `async/await` क्या आसान करता है?
3. Fetch में `response.ok` क्यों जाँचना?
4. Frontend में Secret API Key रखना सुरक्षित क्यों नहीं?
