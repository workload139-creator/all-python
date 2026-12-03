# 13 — Object-oriented programming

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
```

Learn classes/instances, self, encapsulation, inheritance, composition and polymorphism. Prefer composition over deep inheritance when it makes relationships simpler. Dataclasses are useful for simple data containers.

**Practice:** Book class; ShoppingCart; model user via composition; protect invariants.

**Mini project:** library system with Book, Member and Library.
