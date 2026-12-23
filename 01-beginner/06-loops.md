# 06 — Loops (दोहराव)

Loop का उपयोग एक ही काम को कई बार करने के लिए होता है।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Loop | दोहराव चक्र | Code को बार-बार चलाना |
| Iterate | एक-एक करके आगे बढ़ना | समूह के हर मान पर काम करना |
| Iterable | जिस पर क्रम से जा सकें | जैसे List, String, Range |
| Iteration | दोहराव का एक चक्कर | Loop का एक Round |
| Attempt | कोशिश | एक बार प्रयास |
| Break | रोकना | Loop से बाहर निकलना |
| Continue | आगे बढ़ना | वर्तमान चक्कर छोड़कर अगले पर जाना |
| Infinite loop | अनंत दोहराव | ऐसा Loop जो रुकता नहीं |

## 1. for Loop

`for` किसी Iterable (जैसे List या Range) के मानों पर एक-एक करके चलता है।

```python
for n in range(1, 6):
    print(n)
```

`range(1, 6)` से 1, 2, 3, 4, 5 मिलते हैं। आखिरी सीमा 6 शामिल नहीं होती।

## 2. while Loop

`while` तब तक चलता है जब तक उसकी Condition True रहती है।

```python
attempts = 0
while attempts < 3:
    print("Attempt", attempts + 1)
    attempts += 1
```

ध्यान दें: Condition को कभी False होना चाहिए, वरना Infinite Loop बन सकता है।

## 3. break और continue

```python
for number in range(1, 6):
    if number == 3:
        continue
    if number == 5:
        break
    print(number)
```

यह 3 को छोड़ता है और 5 पर Loop रोक देता है।

## अभ्यास

1. 1 से 100 तक संख्या दिखाएँ।
2. किसी संख्या की Multiplication Table (पहाड़ा) बनाएँ।
3. 1 से n तक संख्याओं का Sum (योग) निकालें।
4. वाक्य में Vowels (स्वर: a, e, i, o, u) गिनें।
5. Input तब तक लें जब तक उपयोगकर्ता `quit` न लिखे।

## Mini Project — Number Guessing Game (संख्या अनुमान खेल)

Program एक गुप्त संख्या चुने। उपयोगकर्ता अनुमान लगाए। बताएं अनुमान छोटा है या बड़ा और Attempts (कोशिशों) की सीमा रखें।

## Self-test

1. `for` और `while` में क्या अंतर है?
2. `range(1, 6)` में 6 क्यों नहीं आता?
3. `break` और `continue` क्या करते हैं?