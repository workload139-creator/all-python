# 13 — Object-Oriented Programming (वस्तु-आधारित प्रोग्रामिंग)

OOP एक तरीका है जिसमें डेटा और उससे जुड़े कामों को Classes और Objects के रूप में व्यवस्थित करते हैं।

## शब्दार्थ

| English | हिंदी अर्थ | आसान समझ |
|---|---|---|
| Object-oriented | वस्तु-आधारित | Objects के आधार पर कोड व्यवस्थित करना |
| Class | वर्ग / खाका | Object बनाने की रूपरेखा |
| Object | वस्तु | Class से बना वास्तविक Instance |
| Instance | उदाहरण / निर्मित वस्तु | किसी Class से बनाया गया Object |
| Attribute | गुण / जानकारी | Object के अंदर रखा डेटा |
| Method | विधि | Class के अंदर Function |
| Constructor | शुरुआती व्यवस्था | Object बनाते समय चलने वाला तरीका |
| Encapsulation | डेटा और काम को साथ रखना | अंदरूनी स्थिति को नियंत्रित करना |
| Inheritance | विरासत | एक Class का दूसरी Class से गुण लेना |
| Composition | संयोजन | कई Objects को मिलाकर बनाना |
| Polymorphism | बहुरूपता | एक Interface का अलग Objects में अलग व्यवहार |
| Dataclass | डेटा रखने वाली विशेष Class | कम Code में डेटा-केंद्रित Class बनाना |
| Invariant | हमेशा सही रहने वाला नियम | Object की स्थिति पर लागू शर्त |

## 1. Class और Object

```python
class BankAccount:
    def __init__(self, owner: str, balance: float = 0):
        if balance < 0:
            raise ValueError("Invalid starting balance")
        self.owner = owner
        self.balance = balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit must be positive")
        self.balance += amount

account = BankAccount("Asha", 100)
account.deposit(50)
print(account.balance)
```

- `class BankAccount`: Class का खाका बनाता है।
- `__init__`: नया Object बनाते समय शुरुआती Values सेट करता है।
- `self`: वर्तमान Object को दर्शाता है।
- `owner`, `balance`: Attributes हैं।
- `deposit()`: Method है।
- `raise ValueError`: गलत Input मिलने पर Exception उठाता है।
- `account`: BankAccount का Instance है।

## 2. OOP के मुख्य विचार

- Encapsulation: डेटा और उससे जुड़े Methods को साथ रखें और नियमों से बदलाव करवाएँ।
- Inheritance: जहाँ वास्तविक “is-a” संबंध हो, वहाँ उपयोग करें।
- Composition: एक Object के अंदर दूसरे Objects रखें; जटिल Inheritance से अक्सर यह सरल होता है।
- Polymorphism: अलग Classes समान Method Interface दे सकती हैं।
- Dataclasses: सरल Data Containers बनाने में उपयोगी हैं।

## अभ्यास

1. Book Class बनाएँ।
2. ShoppingCart में Items जोड़ें और Total निकालें।
3. User को दूसरे छोटे Objects के Composition से बनाएँ।
4. Balance कभी Negative न हो, ऐसा Invariant लागू करें।

## Mini Project — Library System (पुस्तकालय प्रबंधन)

Book, Member और Library Classes बनाएँ। किताब जारी करने और वापस लेने के नियम लागू करें। गलत स्थिति पर साफ Error दें।

## Self-test

1. Class और Object में क्या अंतर है?
2. `self` किसे दर्शाता है?
3. Inheritance और Composition में क्या अंतर है?
4. Invariant क्यों उपयोगी है?