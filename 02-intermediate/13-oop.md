# 13 — Object-oriented programming

A class defines behavior and data; an instance is an object created from it.

```python
class BankAccount:
    def __init__(self, owner: str, balance: float = 0):
        if balance < 0:
            raise ValueError("Starting balance cannot be negative")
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

Concepts:
- Encapsulation: keep invariants and behavior together.
- Inheritance: specialize an existing class when the relationship is genuine.
- Composition: build objects from other objects; often simpler than deep inheritance.
- Polymorphism: different objects support a common interface.
- `self` refers to the current instance.

Use `@property` for controlled attribute access, and dataclasses for simple data containers.

## Practice
1. Create a Book class with title and author.
2. Create a ShoppingCart that adds items and calculates totals.
3. Model a user with composition rather than many inheritance levels.
4. Add validation so invalid state cannot be created.

**Mini project:** library management system with Book, Member and Library classes.
