# SOLID
## S - Single Responsibility Principle
- A class should have `one`, and only `one`, reason to change.

**BAD:** The `User` class handles user data and saves it to a database.
```
class User:
    def __init__(self, name: str):
        self.name = name

    def save_to_database(self):
        print(f"Saving {self.name} to the database...")
```

**GOOD:** Separate data representation from storage logic.
```
class User:
    def __init__(self, name: str):
        self.name = name

class UserRepository:
    def save(self, user: User):
        print(f"Saving {user.name} to the database...")
```

## O - Open / Close Principle
- Software entities should be open for extension, but closed for modification.

**BAD:** Adding a new notification method requires editing the `NotificationService` class.
```
class NotificationService:
    def send(self, message: str, type: str):
        if type == "email":
            print(f"Emailing: {message}")
        elif type == "sms":
            print(f"SMSing: {message}")
```

**GOOD:** Use `abstraction` so you can add new notification types without altering existing code.
```
from abc import ABC, abstractmethod

class Notification(ABC):
    @abstractmethod
    def send(self, message: str):
        pass

class EmailNotification(Notification):
    def send(self, message: str):
        print(f"Emailing: {message}")

class SMSNotification(Notification):
    def send(self, message: str):
        print(f"SMSing: {message}")

class NotificationService:
    def send(self, notification: Notification, message: str):
        notification.send(message)
```

## L - Liskov Subtitution Principle
- Derived classes must be substitutable for their base classes without breaking application behavior.

**GOOD:** Use `abstraction` so you can add new notification types without altering existing code.
```
class Bird:
    def fly(self):
        print("Flying...")

class Ostrich(Bird):
    def fly(self):
        raise NotImplementedError("Ostriches can't fly!")
```

**BAD:** Model capabilities cleanly so subclasses don't break expected behavior.
```
class Bird:
    pass

class FlyingBird(Bird):
    def fly(self):
        print("Flying...")

class Ostrich(Bird):
    def run(self):
        print("Running fast...")
```

## I - Interface Segregation Principle
- Clients should not be forced to depend upon interfaces they do not use.

**BAD:** Forcing a SimplePrinter to implement scanning and faxing methods it doesn't support.
```
class SmartDevice(ABC):
    @abstractmethod
    def print(self): pass
    @abstractmethod
    def scan(self): pass

class BasicPrinter(SmartDevice):
    def print(self):
        print("Printing document...")
    def scan(self):
        raise NotImplementedError("Cannot scan!")
```

**GOOD:** Split broad interfaces into smaller, specific ones.
```
class Printable(ABC):
    @abstractmethod
    def print(self): pass

class Scannable(ABC):
    @abstractmethod
    def scan(self): pass

class BasicPrinter(Printable):
    def print(self):
        print("Printing document...")

class MultiFunctionPrinter(Printable, Scannable):
    def print(self):
        print("Printing document...")
    def scan(self):
        print("Scanning document...")
```

## D - Dependency Inversion Principle
- High-level modules should not depend on low-level modules. Both should depend on abstractions.

**BAD:** Car directly instantiates and depends on a specific GasEngine.
```
class GasEngine:
    def start(self):
        print("Vroom vroom! Gas engine started.")

class Car:
    def __init__(self):
        # Hard dependency on a concrete low-level module
        self.engine = GasEngine()

    def start(self):
        self.engine.start()
```

**GOOD:** Depend on an abstract Engine interface so any engine type can be injected.
```
from abc import ABC, abstractmethod

class Engine(ABC):
    @abstractmethod
    def start(self): pass

class GasEngine(Engine):
    def start(self):
        print("Vroom vroom! Gas engine started.")

class ElectricEngine(Engine):
    def start(self):
        print("Silent buzz... Electric engine started.")

class Car:
    def __init__(self, engine: Engine):
        # Dependency is injected via abstraction
        self.engine = engine

    def start(self):
        self.engine.start()
```

# DRY - Don't repeat yourself
- Every piece of knowledge or logic must have a single, unambiguous, authoritative representation within a system.

**BAD:** Repeating validation logic across multiple functions.
```
def process_user_age(age: int):
    if age < 0 or age > 120:
        raise ValueError("Invalid age range.")
    print(f"User age is {age}")

def update_user_profile(name: str, age: int):
    if age < 0 or age > 120:
        raise ValueError("Invalid age range.")
    print(f"Profile updated for {name}")
```
**GOOD:** Extract reusable logic into a single helper function or validator.
```
def validate_age(age: int):
    if age < 0 or age > 120:
        raise ValueError("Invalid age range.")

def process_user_age(age: int):
    validate_age(age)
    print(f"User age is {age}")

def update_user_profile(name: str, age: int):
    validate_age(age)
    print(f"Profile updated for {name}")
```

# YAGNI - You aren't gonna need it
- Do not add functionality until it is necessary.

**BAD:** Over-engineering features for hypothetical future requirements.
```
class SimpleCalculator:
    def add(self, a: float, b: float) -> float:
        return a + b

    # Adding complexity for unused features "just in case"
    def convert_to_roman_numerals(self, number: int):
        pass

    def export_to_pdf(self, result: float):
        pass
```

**GOOD:** Implement only what is required right now.
```
class SimpleCalculator:
    def add(self, a: float, b: float) -> float:
        return a + b
```

# KISS - Keep it simple, stupid
- Most systems work best if they are kept simple rather than made complicated.

**BAD:** Over-complicating a simple task with unnecessary loops, conditions, or abstractions.
```
def is_even(number: int) -> bool:
    if number % 2 == 0:
        return True
    else:
        return False
```

**GOOD:** Write direct, readable, and concise logic.
```
def is_even(number: int) -> bool:
    return number % 2 == 0
```