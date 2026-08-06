অধ্যায় ২৩: Python Classes and Objects

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Functions সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Classes and Objects (ক্লাস ও অবজেক্ট) সম্পর্কে জানবো। Class এবং Object হলো Object-Oriented Programming (OOP)-এর মৌলিক ধারণা। Django-তে Class ব্যাপকভাবে ব্যবহৃত হয়—Models, Forms, Views, Admin—সবকিছুই Class-ভিত্তিক।

এই অধ্যায়ে আমরা Python-এর Classes and Objects সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Class এবং Object কী
• Class তৈরি করা (class)
• Object তৈরি করা (Instantiation)
• __init__() - Constructor
• Attributes (Instance এবং Class)
• Methods (Instance, Class, Static)
• self কীওয়ার্ড
• Inheritance (ইনহেরিটেন্স)
• Method Overriding
• super() ফাংশন
• Multiple Inheritance
• Magic Methods (__str__, __repr__, __len__, ইত্যাদি)
• Class-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২৩.১ Class এবং Object কী?

২৩.১.১ Class-এর সংজ্ঞা

Class (ক্লাস) হলো একটি ব্লুপ্রিন্ট (Blueprint) বা টেমপ্লেট (Template) যা থেকে Object তৈরি করা হয়। এটি ডেটা (Attributes) এবং আচরণ (Methods) কে একত্রিত করে।

সহজ ভাষায়: Class হলো একটি ছাঁচ (Mold) যার থেকে একই ধরনের একাধিক Object তৈরি করা যায়।

২৩.১.২ Object-এর সংজ্ঞা

Object (অবজেক্ট) হলো Class-এর একটি ইনস্ট্যান্স (Instance)। এটি Class-এর ব্লুপ্রিন্ট অনুযায়ী তৈরি করা একটি বাস্তব সত্তা।

সহজ ভাষায়: Object হলো ছাঁচ থেকে তৈরি জিনিস। যেমন: একটি কুকির ছাঁচ (Class) থেকে একাধিক কুকি (Objects) তৈরি করা যায়।

২৩.১.৩ Class-এর সাদৃশ্য (Analogy)

Class এবং Object বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি কুকির ছাঁচ (Cookie Cutter) আছে। ছাঁচটি হলো Class। আপনি ছাঁচ দিয়ে একাধিক কুকি তৈরি করেন—প্রত্যেকটি হলো Object। প্রতিটি কুকির আকৃতি একই (ছাঁচ অনুযায়ী), কিন্তু আলাদা আলাদা (ভিন্ন ভিন্ন Object)।

Class ঠিক তেমনই—এটি একটি টেমপ্লেট, এবং Object হলো সেই টেমপ্লেট থেকে তৈরি বাস্তব জিনিস।

২৩.১.৪ Class এবং Object-এর বৈশিষ্ট্য

দিক Class Object
সংজ্ঞা ব্লুপ্রিন্ট (Template) ইনস্ট্যান্স (Instance)
তৈরি করা class কীওয়ার্ড দিয়ে ClassName() দিয়ে
মেমোরি মেমোরি নেয় না মেমোরি নেয়
Attribute Class Attributes Instance Attributes
Method Class Methods Instance Methods

---

২৩.2 Class তৈরি করা

২৩.২.১ বেসিক Class

```python
# Class তৈরি
class Student:
    pass  # খালি Class

# Object তৈরি
student1 = Student()
student2 = Student()

print(type(student1))  # <class '__main__.Student'>
print(student1)  # <__main__.Student object at 0x...>
print(student2)  # <__main__.Student object at 0x...>
```

২৩.২.২ Class-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: class Student:
───────────────────────────
🔍 উদ্দেশ্য: একটি Class তৈরি করার জন্য
⚙️ কী করে: Student নামে একটি Class ডিফাইন করে
⚠️ না থাকলে: Class থাকত না

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: "ক্লাস"
উদ্দেশ্য: Class তৈরি করার জন্য
Grammar: class ClassName:

───────────
Word 2: Student
━━━━━━━━━━━━━━━━━
অর্থ: Class-এর নাম
উদ্দেশ্য: Class শনাক্ত করার জন্য
Grammar: PascalCase ব্যবহার করা হয়

───────────
Word 3: :
━━━━━━━━━━━━━━━
অর্থ: কোলন
উদ্দেশ্য: Class Body শুরু করার জন্য

───────────
Line 2: pass
────────────────
🔍 উদ্দেশ্য: খালি Class-এর জন্য Placeholder
⚙️ কী করে: কিছুই করে না

───────────
Lines 4-5: student1 = Student()
───────────────────────────────────
🔍 উদ্দেশ্য: Class থেকে Object তৈরি করার জন্য
⚙️ কী করে: Student() Constructor কল করে নতুন Object তৈরি করে

───────────
Word 1: student1
━━━━━━━━━━━━━━━━━
অর্থ: ভেরিয়েবলের নাম
উদ্দেশ্য: Object সংরক্ষণের জন্য

───────────
Word 2: =
━━━━━━━━━━━━━━━
অর্থ: অ্যাসাইনমেন্ট অপারেটর

───────────
Word 3: Student()
━━━━━━━━━━━━━━━━━━━
অর্থ: Constructor কল
উদ্দেশ্য: নতুন Object তৈরি করার জন্য

---

২৩.3 __init__() - Constructor

২৩.৩.১ Constructor কী?

__init__() হলো Class-এর Constructor (নির্মাতা)। এটি Object তৈরি করার সময় স্বয়ংক্রিয়ভাবে কল হয় এবং Object-কে ইনিশিয়ালাইজ (Initialize) করে।

```python
class Student:
    def __init__(self, name, age, grade):
        self.name = name
        self.age = age
        self.grade = grade
        print(f"Student {name} created!")

# Object তৈরি
student1 = Student("John", 25, "A")
student2 = Student("Alice", 22, "B")

print(student1.name)  # John
print(student1.age)   # 25
print(student1.grade) # A
```

২৩.৩.2 __init__()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: def init(self, name, age, grade):
─────────────────────────────────────────────────
🔍 উদ্দেশ্য: Constructor তৈরি করার জন্য
⚙️ কী করে: Object তৈরি করার সময় এই Method কল হয়
⚠️ না থাকলে: Object-এর Attributes সেট করা যেত না

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন
উদ্দেশ্য: Method তৈরি করার জন্য

───────────
Word 2: init
━━━━━━━━━━━━━━━━━
অর্থ: Constructor
উদ্দেশ্য: Object Initialize করার জন্য
Grammar: ডাবল আন্ডারস্কোর দিয়ে শুরু ও শেষ

───────────
Word 3: self
━━━━━━━━━━━━━━━
অর্থ: নিজেকে নির্দেশ করে
উদ্দেশ্য: বর্তমান Object-কে রেফারেন্স করার জন্য
Grammar: প্রথম প্যারামিটার সবসময় self

───────────
Word 4: name, age, grade
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: প্যারামিটার
উদ্দেশ্য: Object তৈরি করার সময় মান নেওয়ার জন্য

───────────
Lines 2-4: self.name = name
──────────────────────────────
🔍 উদ্দেশ্য: Attribute সেট করার জন্য
⚙️ কী করে: Object-এর name Attribute-এ মান সংরক্ষণ করে

২৩.৩.3 Constructor-এর আরও উদাহরণ

```python
class Car:
    def __init__(self, brand, model, year, price):
        self.brand = brand
        self.model = model
        self.year = year
        self.price = price
        self.is_running = False  # ডিফল্ট মান
    
    def start(self):
        self.is_running = True
        print(f"{self.brand} {self.model} started!")
    
    def stop(self):
        self.is_running = False
        print(f"{self.brand} {self.model} stopped!")

# Object তৈরি
car1 = Car("Toyota", "Camry", 2023, 35000)
car2 = Car("Honda", "Civic", 2022, 28000)

car1.start()  # Toyota Camry started!
car2.start()  # Honda Civic started!
print(car1.is_running)  # True
car1.stop()  # Toyota Camry stopped!
```

---

২৩.4 Attributes (Instance এবং Class)

২৩.৪.১ Instance Attributes

Instance Attributes হলো প্রতিটি Object-এর নিজস্ব Attribute। এগুলি self দিয়ে তৈরি করা হয়।

```python
class Student:
    def __init__(self, name, age):
        self.name = name  # Instance Attribute
        self.age = age    # Instance Attribute

student1 = Student("John", 25)
student2 = Student("Alice", 22)

print(student1.name)  # John
print(student2.name)  # Alice
student1.name = "John Doe"  # পরিবর্তন করা যায়
print(student1.name)  # John Doe
```

২৩.৪.২ Class Attributes

Class Attributes হলো Class-এর সব Object-এর জন্য সাধারণ Attribute। এগুলি Class-এর সাথে সংযুক্ত থাকে।

```python
class Student:
    # Class Attribute (সব Object-এর জন্য সাধারণ)
    school = "Dhaka University"
    
    def __init__(self, name, age):
        self.name = name
        self.age = age

student1 = Student("John", 25)
student2 = Student("Alice", 22)

print(student1.school)  # Dhaka University
print(student2.school)  # Dhaka University

# Class Attribute পরিবর্তন
Student.school = "BUET"
print(student1.school)  # BUET
print(student2.school)  # BUET
```

২৩.৪.3 Instance Attribute vs Class Attribute

```python
class Student:
    school = "Dhaka University"  # Class Attribute
    
    def __init__(self, name, age):
        self.name = name  # Instance Attribute
        self.age = age    # Instance Attribute

student1 = Student("John", 25)
student2 = Student("Alice", 22)

# Instance Attribute পরিবর্তন (শুধু সেই Object-এ)
student1.name = "John Doe"
print(student1.name)  # John Doe
print(student2.name)  # Alice

# Class Attribute পরিবর্তন (সব Object-এ)
Student.school = "BUET"
print(student1.school)  # BUET
print(student2.school)  # BUET

# Instance Attribute দিয়ে Class Attribute ওভাররাইড
student1.school = "Private School"
print(student1.school)  # Private School
print(student2.school)  # BUET
```

---

২৩.5 Methods (Instance, Class, Static)

২৩.৫.১ Instance Methods

Instance Methods হলো Class-এর Methods যা Object (Instance) এর সাথে কাজ করে। এদের প্রথম প্যারামিটার self।

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    # Instance Method
    def get_info(self):
        return f"Name: {self.name}, Age: {self.age}"
    
    # Instance Method (বদলাতে পারে)
    def update_age(self, new_age):
        self.age = new_age

student = Student("John", 25)
print(student.get_info())  # Name: John, Age: 25
student.update_age(26)
print(student.get_info())  # Name: John, Age: 26
```

২৩.৫.২ Class Methods

Class Methods Class-এর সাথে কাজ করে। এদের প্রথম প্যারামিটার cls (Class) এবং @classmethod ডেকোরেটর ব্যবহার করা হয়।

```python
class Student:
    school = "Dhaka University"
    
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    # Class Method
    @classmethod
    def change_school(cls, new_school):
        cls.school = new_school
    
    # Class Method (Alternative Constructor)
    @classmethod
    def from_string(cls, data):
        name, age = data.split(",")
        return cls(name.strip(), int(age.strip()))

# Class Method কল
Student.change_school("BUET")
print(Student.school)  # BUET

# Alternative Constructor
student = Student.from_string("John, 25")
print(student.get_info())  # Name: John, Age: 25
```

২৩.৫.৩ Static Methods

Static Methods Class অথবা Object-এর সাথে সরাসরি সম্পর্কিত নয়। এদের @staticmethod ডেকোরেটর ব্যবহার করা হয়। self বা cls দরকার হয় না।

```python
class Math:
    # Static Method
    @staticmethod
    def add(a, b):
        return a + b
    
    @staticmethod
    def multiply(a, b):
        return a * b

# Static Method কল (Class দিয়ে)
print(Math.add(5, 3))  # 8
print(Math.multiply(5, 3))  # 15

# Static Method কল (Object দিয়েও)
math = Math()
print(math.add(5, 3))  # 8
```

২৩.৫.4 Methods-এর তুলনা

Method Type ডেকোরেটর প্রথম প্যারামিটার অ্যাক্সেস
Instance Method নেই self Object
Class Method @classmethod cls Class
Static Method @staticmethod নেই Class/Object

---

২৩.6 Inheritance (ইনহেরিটেন্স)

২৩.৬.১ Inheritance কী?

Inheritance (ইনহেরিটেন্স) হলো একটি Class অন্য Class-এর বৈশিষ্ট্য (Attributes) এবং আচরণ (Methods) উত্তরাধিকারসূত্রে পাওয়া। এটি কোড পুনরায় ব্যবহারযোগ্য (Reusable) করে।

সহজ ভাষায়: Inheritance হলো পিতা-মাতা থেকে সন্তানের মতো—সন্তান পিতা-মাতার বৈশিষ্ট্য পায় এবং নিজেরও নতুন বৈশিষ্ট্য যোগ করতে পারে।

```python
# Parent Class (Base Class)
class Animal:
    def __init__(self, name, species):
        self.name = name
        self.species = species
    
    def eat(self):
        print(f"{self.name} is eating")
    
    def sleep(self):
        print(f"{self.name} is sleeping")

# Child Class (Derived Class)
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name, "Dog")  # Parent Constructor কল
        self.breed = breed
    
    def bark(self):
        print(f"{self.name} is barking!")
    
    def eat(self):  # Method Overriding
        print(f"{self.name} is eating dog food")

# Child Class ব্যবহার
dog = Dog("Buddy", "Golden Retriever")
print(dog.name)     # Buddy
print(dog.species)  # Dog
print(dog.breed)    # Golden Retriever
dog.eat()           # Buddy is eating dog food (Overridden)
dog.sleep()         # Buddy is sleeping (Inherited)
dog.bark()          # Buddy is barking! (New)
```

২৩.৬.২ Inheritance-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-10: class Animal:
───────────────────────────
🔍 উদ্দেশ্য: Parent Class তৈরি করার জন্য
⚙️ কী করে: Animal Class ডিফাইন করে

───────────
Lines 12-19: class Dog(Animal):
─────────────────────────────────
🔍 উদ্দেশ্য: Child Class তৈরি করার জন্য
⚙️ কী করে: Animal Class থেকে Inheritance নেয়

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: Class তৈরি করার জন্য

───────────
Word 2: Dog
━━━━━━━━━━━━━━
অর্থ: Child Class-এর নাম

───────────
Word 3: (Animal)
━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: কোন Class থেকে Inheritance নেবে তা নির্ধারণ করে

───────────
Line 15: super().init(name, "Dog")
─────────────────────────────────────────
🔍 উদ্দেশ্য: Parent Class-এর Constructor কল করার জন্য
⚙️ কী করে: Animal-এর __init__ কল করে
⚠️ না থাকলে: Parent Attributes সেট হতো না

───────────
Word 1: super()
━━━━━━━━━━━━━━━━━
অর্থ: Parent Class-কে রেফারেন্স করে
উদ্দেশ্য: Parent Class-এর Methods কল করার জন্য

২৩.৬.3 Inheritance-এর আরও উদাহরণ

```python
# Multi-level Inheritance
class Vehicle:
    def __init__(self, brand, year):
        self.brand = brand
        self.year = year
    
    def start(self):
        print(f"{self.brand} vehicle started")

class Car(Vehicle):
    def __init__(self, brand, year, model):
        super().__init__(brand, year)
        self.model = model
    
    def start(self):
        print(f"{self.brand} {self.model} car started")

class ElectricCar(Car):
    def __init__(self, brand, year, model, battery):
        super().__init__(brand, year, model)
        self.battery = battery
    
    def start(self):
        print(f"{self.brand} {self.model} electric car started silently")

# ব্যবহার
tesla = ElectricCar("Tesla", 2023, "Model 3", "75kWh")
tesla.start()  # Tesla Model 3 electric car started silently
```

---

২৩.7 Multiple Inheritance

২৩.৭.১ Multiple Inheritance কী?

Multiple Inheritance হলো যখন একটি Class একাধিক Class থেকে Inheritance নেয়।

```python
class Flyable:
    def fly(self):
        print("Flying...")

class Swimmable:
    def swim(self):
        print("Swimming...")

class Duck(Flyable, Swimmable):
    def __init__(self, name):
        self.name = name
    
    def quack(self):
        print(f"{self.name} is quacking!")

# ব্যবহার
duck = Duck("Donald")
duck.fly()   # Flying... (Flyable থেকে)
duck.swim()  # Swimming... (Swimmable থেকে)
duck.quack() # Donald is quacking! (Duck-এর নিজের)
```

২৩.৭.২ Method Resolution Order (MRO)

Multiple Inheritance-এ Methods-এর অগ্রাধিকার নির্ধারণ করে MRO (Method Resolution Order)।

```python
class A:
    def greet(self):
        print("Hello from A")

class B(A):
    def greet(self):
        print("Hello from B")

class C(A):
    def greet(self):
        print("Hello from C")

class D(B, C):
    pass

# MRO দেখতে
print(D.__mro__)
# (<class '__main__.D'>, <class '__main__.B'>, <class '__main__.C'>, <class '__main__.A'>, <class 'object'>)

d = D()
d.greet()  # Hello from B (B-এর আগে, কারণ B প্রথম)
```

---

২৩.8 Magic Methods (Dunder Methods)

২৩.৮.১ Magic Methods কী?

Magic Methods (Dunder Methods) হলো বিশেষ Methods যা ডাবল আন্ডারস্কোর (__) দিয়ে শুরু ও শেষ হয়। এগুলি Python দ্বারা স্বয়ংক্রিয়ভাবে কল হয়।

২৩.৮.২ Common Magic Methods

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    # __str__ - String Representation (জন্য)
    def __str__(self):
        return f"Student(name={self.name}, age={self.age})"
    
    # __repr__ - Developer Representation
    def __repr__(self):
        return f"Student('{self.name}', {self.age})"
    
    # __len__ - দৈর্ঘ্য
    def __len__(self):
        return len(self.name)
    
    # __add__ - যোগ
    def __add__(self, other):
        return Student(
            f"{self.name} & {other.name}",
            self.age + other.age
        )
    
    # __eq__ - সমান
    def __eq__(self, other):
        if not isinstance(other, Student):
            return False
        return self.name == other.name and self.age == other.age
    
    # __lt__ - ছোট (সর্টিংয়ের জন্য)
    def __lt__(self, other):
        return self.age < other.age

# ব্যবহার
s1 = Student("John", 25)
s2 = Student("Alice", 22)

print(str(s1))   # Student(name=John, age=25)
print(repr(s1))  # Student('John', 25)
print(len(s1))   # 4

s3 = s1 + s2
print(s3)  # Student(name=John & Alice, age=47)

print(s1 == s2)  # False
print(s1 < s2)   # False (25 < 22)
print(s2 < s1)   # True (22 < 25)

# সর্টিং
students = [s1, s2]
students.sort()
print(students)  # Alice first (22), then John (25)
```

২৩.৮.৩ গুরুত্বপূর্ণ Magic Methods

Method কাজ কখন কল হয়
__init__ Constructor Object তৈরি হলে
__str__ String Representation str() বা print() দিয়ে
__repr__ Developer Representation repr() দিয়ে
__len__ দৈর্ঘ্য len() দিয়ে
__add__ যোগ + অপারেটর দিয়ে
__sub__ বিয়োগ - অপারেটর দিয়ে
__mul__ গুণ * অপারেটর দিয়ে
__eq__ সমান == অপারেটর দিয়ে
__lt__ ছোট < অপারেটর দিয়ে
__gt__ বড় > অপারেটর দিয়ে
__contains__ সদস্যতা in অপারেটর দিয়ে
__call__ Callable Object-কে Function-এর মতো কল করলে

---

২৩.9 Class-এর ব্যবহারিক উদাহরণ

২৩.৯.১ ব্যাংক অ্যাকাউন্ট

```python
class BankAccount:
    def __init__(self, account_number, owner, balance=0):
        self.account_number = account_number
        self.owner = owner
        self.balance = balance
        self.transactions = []
    
    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        self.balance += amount
        self.transactions.append(f"Deposited: ${amount}")
        print(f"${amount} deposited. New balance: ${self.balance}")
    
    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError("Amount must be positive")
        if amount > self.balance:
            raise ValueError("Insufficient balance")
        self.balance -= amount
        self.transactions.append(f"Withdrew: ${amount}")
        print(f"${amount} withdrawn. New balance: ${self.balance}")
    
    def get_balance(self):
        return self.balance
    
    def get_transaction_history(self):
        return self.transactions
    
    def __str__(self):
        return f"Account: {self.account_number}, Owner: {self.owner}, Balance: ${self.balance}"

# ব্যবহার
acc = BankAccount("123456", "John Doe", 1000)
acc.deposit(500)   # $500 deposited. New balance: $1500
acc.withdraw(200)  # $200 withdrawn. New balance: $1300
print(acc)         # Account: 123456, Owner: John Doe, Balance: $1300
print(acc.get_transaction_history())
# ['Deposited: $500', 'Withdrew: $200']
```

২৩.৯.২ ই-কমার্স প্রোডাক্ট

```python
class Product:
    def __init__(self, id, name, price, quantity=0):
        self.id = id
        self.name = name
        self.price = price
        self.quantity = quantity
    
    def update_quantity(self, new_quantity):
        self.quantity = new_quantity
    
    def is_available(self):
        return self.quantity > 0
    
    def get_total_value(self):
        return self.price * self.quantity
    
    def __str__(self):
        status = "Available" if self.is_available() else "Out of stock"
        return f"{self.name} - ${self.price} ({status})"

class ShoppingCart:
    def __init__(self):
        self.items = {}
    
    def add_item(self, product, quantity=1):
        if product.id in self.items:
            self.items[product.id]['quantity'] += quantity
        else:
            self.items[product.id] = {'product': product, 'quantity': quantity}
    
    def remove_item(self, product_id):
        if product_id in self.items:
            del self.items[product_id]
    
    def get_total(self):
        total = 0
        for item in self.items.values():
            total += item['product'].price * item['quantity']
        return total
    
    def get_items(self):
        return self.items
    
    def __len__(self):
        return len(self.items)

# ব্যবহার
product1 = Product(1, "Laptop", 999.99, 5)
product2 = Product(2, "Mouse", 29.99, 10)
product3 = Product(3, "Keyboard", 59.99, 0)

cart = ShoppingCart()
cart.add_item(product1, 1)
cart.add_item(product2, 2)
cart.add_item(product3, 1)  # Out of stock পণ্য

print(f"Cart items: {len(cart)}")
print(f"Total: ${cart.get_total():.2f}")
for item in cart.get_items().values():
    print(item['product'])
```

---

───────────

📝 সারাংশ (Summary)

· Class হলো Object তৈরির ব্লুপ্রিন্ট (Template)
· Object হলো Class-এর একটি Instance
· __init__() হলো Constructor (Object তৈরি হলে কল হয়)
· self বর্তমান Object-কে রেফারেন্স করে
· Instance Attributes প্রতিটি Object-এর নিজস্ব
· Class Attributes সব Object-এর জন্য সাধারণ
· Instance Methods self দিয়ে Object-এর সাথে কাজ করে
· Class Methods @classmethod দিয়ে Class-এর সাথে কাজ করে
· Static Methods @staticmethod দিয়ে Class/Object-এর সাথে সম্পর্কিত নয়
· Inheritance একটি Class অন্য Class-এর বৈশিষ্ট্য পায়
· super() Parent Class-এর Methods কল করে
· Magic Methods (__str__, __repr__, __len__, ইত্যাদি) বিশেষ Methods

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
self ভুলে যাওয়া Methods-এ প্রথম প্যারামিটার self দিতে হবে
Constructor-এ self ভুলে যাওয়া __init__-এ self দিতে হবে
Class Attribute পরিবর্তনে ভুল ClassName.attribute ব্যবহার করুন
Inheritance-এ super() ভুলে যাওয়া Parent Constructor কল করতে হবে
Magic Methods-এর নাম ভুল সঠিক নাম ব্যবহার করুন (__str__, __repr__)

---

💡 পেশাদার টিপস (Professional Tips)

১. PascalCase ব্যবহার করুন: Class-এর নাম PascalCase-এ লিখুন (যেমন: Student, BankAccount)

2. __str__ এবং __repr__ লিখুন: Debugging-এর জন্য __repr__ লিখুন, User-এর জন্য __str__ লিখুন।

৩. @property ব্যবহার করুন: Getter/Setter-এর জন্য @property ব্যবহার করুন।

```python
class Student:
    def __init__(self, name, age):
        self._name = name
        self._age = age
    
    @property
    def name(self):
        return self._name
    
    @property
    def age(self):
        return self._age
    
    @age.setter
    def age(self, value):
        if value < 0:
            raise ValueError("Age cannot be negative")
        self._age = value
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি Book Class তৈরি করুন (title, author, price)।

২. Book Class-এর __str__ Method লিখুন।

৩. Library Class তৈরি করুন যা Book-এর লিস্ট রাখে এবং যোগ/মুছে ফেলার Method আছে।

৪. Student Class থেকে GraduateStudent Class তৈরি করুন (Inheritance)।

৫. Rectangle Class তৈরি করুন (length, width) এবং Area ও Perimeter গণনা করুন।

৬. BankAccount Class-এ __add__ Magic Method যোগ করুন (দুই অ্যাকাউন্ট যোগ)।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: লাইব্রেরি ম্যানেজমেন্ট সিস্টেম

```python
# Library Management System
class Book:
    def __init__(self, isbn, title, author, copies=1):
        self.isbn = isbn
        self.title = title
        self.author = author
        self.copies = copies
        self.available = copies
    
    def borrow(self):
        if self.available > 0:
            self.available -= 1
            return True
        return False
    
    def return_book(self):
        if self.available < self.copies:
            self.available += 1
            return True
        return False
    
    def is_available(self):
        return self.available > 0
    
    def __str__(self):
        status = f"{self.available}/{self.copies} available"
        return f"{self.title} by {self.author} ({status})"

class Member:
    def __init__(self, member_id, name):
        self.member_id = member_id
        self.name = name
        self.borrowed_books = []
    
    def borrow_book(self, book):
        if len(self.borrowed_books) >= 3:
            print(f"{self.name} has already borrowed 3 books!")
            return False
        if book.borrow():
            self.borrowed_books.append(book)
            print(f"{self.name} borrowed {book.title}")
            return True
        print(f"{book.title} is not available")
        return False
    
    def return_book(self, book):
        if book in self.borrowed_books:
            book.return_book()
            self.borrowed_books.remove(book)
            print(f"{self.name} returned {book.title}")
            return True
        print(f"{self.name} did not borrow {book.title}")
        return False
    
    def __str__(self):
        return f"{self.name} (ID: {self.member_id})"

class Library:
    def __init__(self, name):
        self.name = name
        self.books = []
        self.members = []
    
    def add_book(self, book):
        self.books.append(book)
    
    def register_member(self, member):
        self.members.append(member)
    
    def search_by_title(self, title):
        return [b for b in self.books if title.lower() in b.title.lower()]
    
    def search_by_author(self, author):
        return [b for b in self.books if author.lower() in b.author.lower()]
    
    def get_available_books(self):
        return [b for b in self.books if b.is_available()]
    
    def __str__(self):
        return f"{self.name} Library: {len(self.books)} books, {len(self.members)} members"

# ব্যবহার
library = Library("City Library")

# বই যোগ
library.add_book(Book("978-3-16-148410-0", "Python Programming", "John Doe", 3))
library.add_book(Book("978-0-596-52068-7", "Learning Django", "Jane Smith", 2))
library.add_book(Book("978-1-449-36468-9", "Data Science", "Bob Johnson", 1))

# সদস্য যোগ
member1 = Member(1, "Alice")
member2 = Member(2, "Bob")
library.register_member(member1)
library.register_member(member2)

print(library)
print("\nAvailable Books:")
for book in library.get_available_books():
    print(f"  {book}")

# বই ধার
book = library.search_by_title("Python")[0]
member1.borrow_book(book)
member2.borrow_book(book)
member2.borrow_book(book)  # ২য় কপি
member2.borrow_book(book)  # ৩য় কপি
member2.borrow_book(book)  # ৪র্থ কপি নেই

print("\nAfter borrowing:")
for book in library.get_available_books():
    print(f"  {book}")

# বই ফেরত
member1.return_book(book)

print("\nAfter returning:")
for book in library.get_available_books():
    print(f"  {book}")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Classes:

Skillion একটি Django প্রকল্প। Django-তে Classes ব্যবহার করা হয়:

১. Models (Class):

```python
# models.py
class Course(models.Model):
    title = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    teacher = models.ForeignKey(User, on_delete=models.CASCADE)
    
    def get_discounted_price(self):
        return self.price * 0.9  # ১০% ডিসকাউন্ট
    
    def __str__(self):
        return self.title

class Enrollment(models.Model):
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"{self.student.username} → {self.course.title}"
```

২. Forms (Class):

```python
# forms.py
class CourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ['title', 'description', 'price']
    
    def clean_price(self):
        price = self.cleaned_data.get('price')
        if price < 0:
            raise forms.ValidationError("Price cannot be negative")
        return price
```

৩. Views (Class-Based Views):

```python
# views.py
from django.views.generic import ListView, DetailView, CreateView

class CourseListView(ListView):
    model = Course
    template_name = 'courses/list.html'
    context_object_name = 'courses'
    
    def get_queryset(self):
        return Course.objects.filter(is_active=True)

class CourseDetailView(DetailView):
    model = Course
    template_name = 'courses/detail.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['is_enrolled'] = Enrollment.objects.filter(
            student=self.request.user,
            course=self.object
        ).exists()
        return context
```

৪. Admin (Class):

```python
# admin.py
from django.contrib import admin

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    list_display = ['title', 'price', 'teacher', 'is_active']
    list_filter = ['is_active', 'created_at']
    search_fields = ['title', 'description']
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Class এবং Object-এর মধ্যে পার্থক্য কী?

উত্তর: Class হলো Object তৈরির ব্লুপ্রিন্ট (Template), Object হলো Class-এর Instance। Class মেমোরি নেয় না, Object মেমোরি নেয়।

---

প্রশ্ন ২: self কী?

উত্তর: self বর্তমান Object-কে রেফারেন্স করে। এটি Instance Methods-এর প্রথম প্যারামিটার হিসেবে ব্যবহার করা হয়।

---

প্রশ্ন ৩: Instance Method, Class Method, এবং Static Method-এর মধ্যে পার্থক্য কী?

উত্তর: Instance Method Object-এর সাথে কাজ করে (self), Class Method Class-এর সাথে কাজ করে (cls), Static Method Class/Object-এর সাথে সম্পর্কিত নয় (কোনো special প্যারামিটার নেই)।

---

প্রশ্ন ৪: Inheritance কী এবং কেন ব্যবহার করা হয়?

উত্তর: Inheritance একটি Class অন্য Class-এর বৈশিষ্ট্য পাওয়া। এটি কোড পুনরায় ব্যবহারযোগ্য করে এবং Hierarchical সম্পর্ক তৈরি করে।

---

প্রশ্ন ৫: super() কী কাজ করে?

উত্তর: super() Parent Class-এর Methods কল করে। Child Class-এর Constructor-এ Parent Constructor কল করার জন্য ব্যবহার করা হয়।

---

প্রশ্ন ৬: Magic Methods কী?

উত্তর: Magic Methods (Dunder Methods) হলো বিশেষ Methods যা ডাবল আন্ডারস্কোর দিয়ে শুরু ও শেষ হয়। Python দ্বারা স্বয়ংক্রিয়ভাবে কল হয়। যেমন: __init__, __str__, __repr__, __len__, ইত্যাদি।

---

প্রশ্ন ৭: Multiple Inheritance কী?

উত্তর: Multiple Inheritance হলো যখন একটি Class একাধিক Class থেকে Inheritance নেয়। Python Multiple Inheritance সাপোর্ট করে। MRO (Method Resolution Order) অনুযায়ী Methods-এর অগ্রাধিকার নির্ধারণ হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 23 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই