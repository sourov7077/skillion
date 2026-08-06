অধ্যায় ২৪: Python Inheritance

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Classes and Objects সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Inheritance (ইনহেরিটেন্স) সম্পর্কে বিস্তারিত জানবো। Inheritance হলো Object-Oriented Programming (OOP)-এর একটি মৌলিক ধারণা যা কোড পুনরায় ব্যবহারযোগ্য (Reusable) এবং সুসংগঠিত (Organized) করে। Django-তে Inheritance ব্যাপকভাবে ব্যবহৃত হয়—Model Inheritance, View Inheritance, Form Inheritance—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Inheritance সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Inheritance কী এবং কেন এটি দরকার
• Single Inheritance (একক উত্তরাধিকার)
• Multiple Inheritance (একাধিক উত্তরাধিকার)
• Multi-level Inheritance (স্তরবদ্ধ উত্তরাধিকার)
• Hierarchical Inheritance (শ্রেণীবদ্ধ উত্তরাধিকার)
• Method Overriding (মেথড ওভাররাইডিং)
• super() ফাংশন
• Method Resolution Order (MRO)
• Abstract Base Classes (ABC)
• Mixins
• Inheritance-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২৪.১ Inheritance কী?

২৪.১.১ Inheritance-এর সংজ্ঞা

Inheritance (ইনহেরিটেন্স) হলো একটি প্রক্রিয়া যার মাধ্যমে একটি Class (Child Class) অন্য একটি Class (Parent Class)-এর বৈশিষ্ট্য (Attributes) এবং আচরণ (Methods) উত্তরাধিকারসূত্রে পায়।

সহজ ভাষায়: Inheritance হলো পিতা-মাতা থেকে সন্তানের মতো—সন্তান পিতা-মাতার সব বৈশিষ্ট্য পায় এবং নিজের নতুন বৈশিষ্ট্যও যোগ করতে পারে।

২৪.১.২ Inheritance-এর সাদৃশ্য (Analogy)

Inheritance বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার বাবা-মা是一些 বৈশিষ্ট্য (চোখের রঙ, উচ্চতা) এবং দক্ষতা (গান গাওয়া, রান্না) নিয়ে জন্মেছেন। আপনি তাদের কাছ থেকে কিছু বৈশিষ্ট্য এবং দক্ষতা পেয়েছেন (Inheritance), এবং আপনার নিজেরও নতুন বৈশিষ্ট্য এবং দক্ষতা আছে।

Inheritance ঠিক তেমনই—একটি Class (Parent) থেকে অন্য Class (Child) বৈশিষ্ট্য এবং আচরণ পায়।

২৪.১.৩ কেন Inheritance দরকার?

Inheritance দরকার কারণ:

১. কোড পুনরায় ব্যবহারযোগ্যতা (Code Reusability): একবার লিখে বারবার ব্যবহার করা যায়।

২. কোড সংগঠন (Code Organization): সম্পর্কিত Classes গুলোকে সুসংগঠিত করা যায়।

৩. এক্সটেনসিবিলিটি (Extensibility): নতুন ফিচার সহজে যোগ করা যায়।

৪. পলিমরফিজম (Polymorphism): একই Interface দিয়ে বিভিন্ন Class-এর কাজ করা যায়।

৫. মেইনটেনেবিলিটি (Maintainability): কোড পরিবর্তন ও রক্ষণাবেক্ষণ সহজ হয়।

---

২৪.2 Types of Inheritance

২৪.২.১ Single Inheritance (একক উত্তরাধিকার)

Single Inheritance হলো যখন একটি Child Class শুধু একটি Parent Class থেকে Inheritance নেয়।

```
      Parent
         │
         ▼
      Child
```

```python
# Single Inheritance
class Animal:
    def __init__(self, name):
        self.name = name
    
    def eat(self):
        print(f"{self.name} is eating")
    
    def sleep(self):
        print(f"{self.name} is sleeping")

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)
        self.breed = breed
    
    def bark(self):
        print(f"{self.name} is barking!")
    
    def eat(self):  # Method Overriding
        print(f"{self.name} is eating dog food")

# ব্যবহার
dog = Dog("Buddy", "Golden Retriever")
print(dog.name)     # Buddy
print(dog.breed)    # Golden Retriever
dog.eat()           # Buddy is eating dog food (Overridden)
dog.sleep()         # Buddy is sleeping (Inherited)
dog.bark()          # Buddy is barking! (New)
```

২৪.২.2 Multiple Inheritance (একাধিক উত্তরাধিকার)

Multiple Inheritance হলো যখন একটি Child Class একাধিক Parent Class থেকে Inheritance নেয়।

```
    Parent1    Parent2
         \      /
          \    /
           Child
```

```python
# Multiple Inheritance
class Flyable:
    def fly(self):
        print("Flying...")
    
    def move(self):
        print("Flying in the air")

class Swimmable:
    def swim(self):
        print("Swimming...")
    
    def move(self):
        print("Swimming in water")

class Duck(Flyable, Swimmable):
    def __init__(self, name):
        self.name = name
    
    def quack(self):
        print(f"{self.name} is quacking!")
    
    def move(self):
        print(f"{self.name} is moving on land")

# ব্যবহার
duck = Duck("Donald")
duck.fly()   # Flying... (Flyable থেকে)
duck.swim()  # Swimming... (Swimmable থেকে)
duck.quack() # Donald is quacking! (Duck-এর নিজের)
duck.move()  # Donald is moving on land (Overridden)
```

২৪.২.3 Multi-level Inheritance (স্তরবদ্ধ উত্তরাধিকার)

Multi-level Inheritance হলো যখন একটি Child Class অন্য Child Class থেকে Inheritance নেয়, যা আবার অন্য Class থেকে Inheritance নিয়েছে।

```
    GrandParent
         │
         ▼
      Parent
         │
         ▼
      Child
```

```python
# Multi-level Inheritance
class Animal:
    def __init__(self, name):
        self.name = name
    
    def eat(self):
        print(f"{self.name} is eating")

class Mammal(Animal):
    def __init__(self, name, fur_color):
        super().__init__(name)
        self.fur_color = fur_color
    
    def feed_milk(self):
        print(f"{self.name} is feeding milk")

class Dog(Mammal):
    def __init__(self, name, fur_color, breed):
        super().__init__(name, fur_color)
        self.breed = breed
    
    def bark(self):
        print(f"{self.name} is barking!")

# ব্যবহার
dog = Dog("Buddy", "Golden", "Golden Retriever")
print(dog.name)       # Buddy (Animal থেকে)
print(dog.fur_color)  # Golden (Mammal থেকে)
print(dog.breed)      # Golden Retriever (Dog-এর নিজের)
dog.eat()             # Buddy is eating (Animal থেকে)
dog.feed_milk()       # Buddy is feeding milk (Mammal থেকে)
dog.bark()            # Buddy is barking! (Dog-এর নিজের)
```

২৪.২.4 Hierarchical Inheritance (শ্রেণীবদ্ধ উত্তরাধিকার)

Hierarchical Inheritance হলো যখন একাধিক Child Class একটি Parent Class থেকে Inheritance নেয়।

```
          Parent
       /    │    \
      ▼     ▼     ▼
   Child1  Child2  Child3
```

```python
# Hierarchical Inheritance
class Animal:
    def __init__(self, name):
        self.name = name
    
    def eat(self):
        print(f"{self.name} is eating")

class Dog(Animal):
    def bark(self):
        print(f"{self.name} is barking!")

class Cat(Animal):
    def meow(self):
        print(f"{self.name} is meowing!")

class Bird(Animal):
    def fly(self):
        print(f"{self.name} is flying!")

# ব্যবহার
dog = Dog("Buddy")
cat = Cat("Kitty")
bird = Bird("Tweety")

dog.eat()   # Buddy is eating (Animal থেকে)
cat.eat()   # Kitty is eating (Animal থেকে)
bird.eat()  # Tweety is eating (Animal থেকে)

dog.bark()  # Buddy is barking! (Dog-এর নিজের)
cat.meow()  # Kitty is meowing! (Cat-এর নিজের)
bird.fly()  # Tweety is flying! (Bird-এর নিজের)
```

---

২৪.3 Method Overriding

২৪.৩.১ Method Overriding কী?

Method Overriding হলো যখন Child Class Parent Class-এর একটি Method-কে পুনরায় সংজ্ঞায়িত (Redefine) করে। Child Class-এর Method Parent Class-এর Method-কে ওভাররাইড (Override) করে।

```python
class Animal:
    def make_sound(self):
        print("Animal makes a sound")
    
    def move(self):
        print("Animal moves")

class Dog(Animal):
    def make_sound(self):  # Override
        print("Dog barks: Woof! Woof!")
    
    def move(self):  # Override
        print("Dog runs on four legs")

class Cat(Animal):
    def make_sound(self):  # Override
        print("Cat meows: Meow! Meow!")
    
    def move(self):  # Override
        print("Cat walks quietly")

# ব্যবহার
animals = [Dog(), Cat(), Animal()]

for animal in animals:
    animal.make_sound()
    animal.move()
    print("-" * 30)

# Animal makes a sound
# Animal moves
# ------------------------------
# Dog barks: Woof! Woof!
# Dog runs on four legs
# ------------------------------
# Cat meows: Meow! Meow!
# Cat walks quietly
# ------------------------------
```

২৪.৩.২ Method Overriding-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-5: class Animal:
───────────────────────────
🔍 উদ্দেশ্য: Parent Class তৈরি করার জন্য
⚙️ কী করে: Animal Class ডিফাইন করে

───────────
Lines 7-10: class Dog(Animal):
─────────────────────────────────
🔍 উদ্দেশ্য: Child Class তৈরি করার জন্য
⚙️ কী করে: Animal Class থেকে Inheritance নেয়

───────────
Line 8: def make_sound(self):
─────────────────────────────────
🔍 উদ্দেশ্য: Parent Method-কে Override করার জন্য
⚙️ কী করে: make_sound Method-কে নতুনভাবে ডিফাইন করে
⚠️ না থাকলে: Parent-এর Method চলত

───────────
Line 9: print("Dog barks: Woof! Woof!")
─────────────────────────────────────────
🔍 উদ্দেশ্য: নতুন আচরণ দেখানোর জন্য
⚙️ কী করে: কুকুরের ডাক প্রিন্ট করে

২৪.৩.3 Overriding-এর সময় Parent Method কল করা

```python
class Animal:
    def make_sound(self):
        print("Animal makes a sound")

class Dog(Animal):
    def make_sound(self):
        super().make_sound()  # Parent Method কল
        print("Dog barks: Woof! Woof!")

# ব্যবহার
dog = Dog()
dog.make_sound()
# Animal makes a sound
# Dog barks: Woof! Woof!
```

---

২৪.4 super() ফাংশন

২৪.৪.১ super() কী?

super() ফাংশন Parent Class-এর Methods কল করার জন্য ব্যবহৃত হয়। এটি Child Class থেকে Parent Class-এর Methods অ্যাক্সেস করতে সাহায্য করে।

```python
class Animal:
    def __init__(self, name):
        self.name = name
        print(f"Animal constructor called: {self.name}")
    
    def eat(self):
        print(f"{self.name} is eating")

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # Parent Constructor কল
        self.breed = breed
        print(f"Dog constructor called: {self.breed}")
    
    def eat(self):
        super().eat()  # Parent Method কল
        print(f"{self.name} is eating dog food")

# ব্যবহার
dog = Dog("Buddy", "Golden Retriever")
# Animal constructor called: Buddy
# Dog constructor called: Golden Retriever

dog.eat()
# Buddy is eating
# Buddy is eating dog food
```

২৪.৪.2 super()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 7: class Dog(Animal):
─────────────────────────────
🔍 উদ্দেশ্য: Child Class তৈরি করার জন্য
⚙️ কী করে: Animal Class থেকে Inheritance নেয়

───────────
Line 9: def init(self, name, breed):
────────────────────────────────────────────
🔍 উদ্দেশ্য: Child Constructor তৈরি করার জন্য
⚙️ কী করে: Parent Constructor কল করে এবং নতুন Attribute যোগ করে

───────────
Line 10: super().init(name)
───────────────────────────────────
🔍 উদ্দেশ্য: Parent Constructor কল করার জন্য
⚙️ কী করে: Animal-এর __init__ কল করে
⚠️ না থাকলে: Parent Attributes সেট হতো না

───────────
Word 1: super()
━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class-কে রেফারেন্স করে
উদ্দেশ্য: Parent Class-এর Methods কল করার জন্য

───────────
Word 2: .init
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Constructor
উদ্দেশ্য: Parent Class-এর Constructor কল করার জন্য

---

২৪.5 Method Resolution Order (MRO)

২৪.৫.১ MRO কী?

Method Resolution Order (MRO) হলো যে ক্রমে Python Methods খোঁজে যখন Multiple Inheritance ব্যবহার করা হয়। Python C3 Linearization অ্যালগরিদম ব্যবহার করে MRO নির্ধারণ করে।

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

২৪.৫.২ MRO-এর নিয়ম

MRO নির্ধারণের কিছু নিয়ম আছে:

১. Depth-first: প্রথমে গভীরে যায় (Parent-এ)।

২. Left-to-right: একাধিক Parent থাকলে বাম থেকে ডানে।

৩. C3 Linearization: Python-এর MRO অ্যালগরিদম।

```python
class A:
    def greet(self):
        print("A")

class B(A):
    def greet(self):
        print("B")

class C(A):
    def greet(self):
        print("C")

class D(B, C):
    def greet(self):
        print("D")

class E(C, B):
    def greet(self):
        print("E")

# MRO
print(D.__mro__)
# D → B → C → A → object

print(E.__mro__)
# E → C → B → A → object
```

২৪.৫.৩ MRO-এর ব্যবহার

```python
class Base:
    def __init__(self):
        print("Base __init__")

class A(Base):
    def __init__(self):
        super().__init__()
        print("A __init__")

class B(Base):
    def __init__(self):
        super().__init__()
        print("B __init__")

class C(A, B):
    def __init__(self):
        super().__init__()
        print("C __init__")

# MRO: C → A → B → Base
c = C()
# Base __init__
# B __init__
# A __init__
# C __init__
```

---

২৪.6 Abstract Base Classes (ABC)

২৪.৬.১ ABC কী?

Abstract Base Class (ABC) হলো এমন একটি Class যা সরাসরি Object তৈরি করার জন্য নয়, বরং অন্যান্য Classes-এর জন্য বেস (Base) হিসেবে কাজ করে। এতে Abstract Methods থাকে যা Child Classes-এ ইমপ্লিমেন্ট (Implement) করতে হয়।

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
    
    @abstractmethod
    def perimeter(self):
        pass
    
    def description(self):  # Concrete Method
        return "This is a shape"

class Rectangle(Shape):
    def __init__(self, length, width):
        self.length = length
        self.width = width
    
    def area(self):  # Abstract Method Implement
        return self.length * self.width
    
    def perimeter(self):  # Abstract Method Implement
        return 2 * (self.length + self.width)

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    
    def area(self):  # Abstract Method Implement
        import math
        return math.pi * self.radius ** 2
    
    def perimeter(self):  # Abstract Method Implement
        import math
        return 2 * math.pi * self.radius

# Abstract Class থেকে Object তৈরি করা যায় না
# shape = Shape()  # ❌ TypeError: Can't instantiate abstract class Shape

# Child Classes ব্যবহার
rect = Rectangle(5, 3)
circle = Circle(4)

print(f"Rectangle Area: {rect.area()}")        # 15
print(f"Rectangle Perimeter: {rect.perimeter()}")  # 16
print(f"Circle Area: {circle.area():.2f}")     # 50.27
print(f"Circle Perimeter: {circle.perimeter():.2f}")  # 25.13
```

২৪.৬.২ ABC-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from abc import ABC, abstractmethod
─────────────────────────────────────────────
🔍 উদ্দেশ্য: ABC এবং abstractmethod ইম্পোর্ট করার জন্য
⚙️ কী করে: ABC (Abstract Base Class) এবং abstractmethod ডেকোরেটর ইম্পোর্ট করে

───────────
Word 1: from
━━━━━━━━━━━━━━━
অর্থ: "থেকে"
উদ্দেশ্য: মডিউল থেকে ইম্পোর্ট করার জন্য

───────────
Word 2: abc
━━━━━━━━━━━━━━━
অর্থ: Abstract Base Classes মডিউল
উদ্দেশ্য: ABC-এর জন্য বিল্ট-ইন মডিউল

───────────
Word 3: import
━━━━━━━━━━━━━━━━
অর্থ: "ইম্পোর্ট"
উদ্দেশ্য: মডিউল থেকে Classes/ফাংশন আনার জন্য

───────────
Lines 3-11: class Shape(ABC):
─────────────────────────────────
🔍 উদ্দেশ্য: Abstract Class তৈরি করার জন্য
⚙️ কী করে: Shape Class ডিফাইন করে যা ABC থেকে Inheritance নেয়

───────────
Lines 4-5: @abstractmethod / def area(self):
─────────────────────────────────────────────────
🔍 উদ্দেশ্য: Abstract Method তৈরি করার জন্য
⚙️ কী করে: Child Classes-এ Implement করতে হবে
⚠️ না থাকলে: ABC সম্পূর্ণ হতো না

───────────
Lines 13-24: class Rectangle(Shape):
────────────────────────────────────────
🔍 উদ্দেশ্য: Concrete Class তৈরি করার জন্য
⚙️ কী করে: Shape Class থেকে Inheritance নেয় এবং Abstract Methods Implement করে

---

২৪.7 Mixins

২৪.৭.১ Mixin কী?

Mixin হলো একটি Class যা পুনরায় ব্যবহারযোগ্য Methods সরবরাহ করে কিন্তু নিজে থেকে Object তৈরি করার জন্য নয়। এটি অন্যান্য Classes-এর সাথে Mix (মিশে) যায়।

```python
class JsonMixin:
    def to_json(self):
        import json
        return json.dumps(self.__dict__)

class CsvMixin:
    def to_csv(self):
        return ",".join(str(v) for v in self.__dict__.values())

class XmlMixin:
    def to_xml(self):
        xml = "<data>\n"
        for key, value in self.__dict__.items():
            xml += f"  <{key}>{value}</{key}>\n"
        xml += "</data>"
        return xml

class User(JsonMixin, CsvMixin, XmlMixin):
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Product(JsonMixin, CsvMixin):
    def __init__(self, name, price):
        self.name = name
        self.price = price

# ব্যবহার
user = User("John", 25)
product = Product("Laptop", 999.99)

print(user.to_json())  # {"name": "John", "age": 25}
print(user.to_csv())   # John,25
print(user.to_xml())   # <data><name>John</name><age>25</age></data>

print(product.to_json())  # {"name": "Laptop", "price": 999.99}
print(product.to_csv())   # Laptop,999.99
```

২৪.৭.২ Mixin-এর সুবিধা

সুবিধা ব্যাখ্যা
পুনরায় ব্যবহারযোগ্যতা একাধিক Class-এ একই Methods ব্যবহার করা যায়
কমপোজিশন প্রয়োজন অনুযায়ী Mixins যোগ করা যায়
ডিকপলিং Classes আলাদা থাকে, Mixins যোগ করে কাজ করে

---

২৪.8 Inheritance-এর ব্যবহারিক উদাহরণ

২৪.৮.১ ই-কমার্স সিস্টেম

```python
# E-commerce System with Inheritance
class Product:
    def __init__(self, id, name, price):
        self.id = id
        self.name = name
        self.price = price
    
    def get_discounted_price(self, discount_percent=0):
        return self.price * (1 - discount_percent / 100)
    
    def __str__(self):
        return f"{self.name} - ${self.price:.2f}"

class PhysicalProduct(Product):
    def __init__(self, id, name, price, weight, shipping_cost):
        super().__init__(id, name, price)
        self.weight = weight
        self.shipping_cost = shipping_cost
    
    def get_total_cost(self, quantity=1):
        return (self.price + self.shipping_cost) * quantity
    
    def get_discounted_price(self, discount_percent=0):
        # Physical Product-এ Shipping Cost-ও Discount পায়
        total = self.price + self.shipping_cost
        return total * (1 - discount_percent / 100)
    
    def __str__(self):
        return f"{super().__str__()} (Weight: {self.weight}kg, Shipping: ${self.shipping_cost:.2f})"

class DigitalProduct(Product):
    def __init__(self, id, name, price, file_size):
        super().__init__(id, name, price)
        self.file_size = file_size
    
    def get_discounted_price(self, discount_percent=0):
        # Digital Product-এ ২০% Extra Discount
        extra_discount = 20 if discount_percent > 0 else 0
        total_discount = discount_percent + extra_discount
        if total_discount > 100:
            total_discount = 100
        return self.price * (1 - total_discount / 100)
    
    def __str__(self):
        return f"{super().__str__()} (Size: {self.file_size}MB)"

class SubscriptionProduct(Product):
    def __init__(self, id, name, price, duration_months):
        super().__init__(id, name, price)
        self.duration_months = duration_months
    
    def get_annual_price(self):
        return self.price * 12 * 0.85  # ১৫% Annual Discount
    
    def __str__(self):
        return f"{super().__str__()} (Duration: {self.duration_months} months)"

# ব্যবহার
products = [
    PhysicalProduct(1, "Laptop", 999.99, 2.5, 20.00),
    DigitalProduct(2, "E-book", 19.99, 5),
    SubscriptionProduct(3, "Premium Plan", 9.99, 12)
]

for product in products:
    print(f"\n{product}")
    print(f"Discounted Price (10% off): ${product.get_discounted_price(10):.2f}")
    if isinstance(product, PhysicalProduct):
        print(f"Total Cost (with shipping): ${product.get_total_cost(1):.2f}")
    elif isinstance(product, SubscriptionProduct):
        print(f"Annual Price: ${product.get_annual_price():.2f}")
```

২৪.৮.২ অ্যানিম্যাল সাউন্ড সিস্টেম

```python
# Animal Sound System with Polymorphism
class Animal:
    def __init__(self, name):
        self.name = name
    
    def make_sound(self):
        raise NotImplementedError("Subclass must implement this method")
    
    def move(self):
        raise NotImplementedError("Subclass must implement this method")
    
    def __str__(self):
        return f"{self.__class__.__name__}: {self.name}"

class Dog(Animal):
    def make_sound(self):
        return "Woof! Woof!"
    
    def move(self):
        return "Runs on four legs"

class Cat(Animal):
    def make_sound(self):
        return "Meow! Meow!"
    
    def move(self):
        return "Walks quietly"

class Bird(Animal):
    def __init__(self, name, can_fly=True):
        super().__init__(name)
        self.can_fly = can_fly
    
    def make_sound(self):
        return "Chirp! Chirp!"
    
    def move(self):
        if self.can_fly:
            return "Flies in the sky"
        return "Walks on the ground"

class Fish(Animal):
    def make_sound(self):
        return "..."  # Fish makes no sound
    
    def move(self):
        return "Swims in water"

# Animal Sounds
animals = [
    Dog("Buddy"),
    Cat("Kitty"),
    Bird("Tweety"),
    Bird("Penguin", False),
    Fish("Nemo")
]

for animal in animals:
    print(f"{animal}: Sound = {animal.make_sound()}, Move = {animal.move()}")
```

---

───────────

📝 সারাংশ (Summary)

· Inheritance হলো একটি Class অন্য Class-এর বৈশিষ্ট্য পাওয়া
· Single Inheritance: একটি Child Class → একটি Parent Class
· Multiple Inheritance: একটি Child Class → একাধিক Parent Class
· Multi-level Inheritance: Child → Parent → GrandParent
· Hierarchical Inheritance: একাধিক Child → একটি Parent
· Method Overriding: Child Class Parent Method-কে পুনরায় সংজ্ঞায়িত করে
· super() Parent Class-এর Methods কল করে
· MRO (Method Resolution Order) Multiple Inheritance-এ Methods-এর অগ্রাধিকার নির্ধারণ করে
· Abstract Base Classes (ABC): Abstract Methods সহ Class যা সরাসরি Object তৈরি করা যায় না
· Mixins: পুনরায় ব্যবহারযোগ্য Methods সরবরাহ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
super() ভুলে যাওয়া Parent Constructor কল করতে হবে
Multiple Inheritance-এ MRO ভুল বোঝা MRO বুঝে Classes ডিজাইন করুন
Abstract Methods Implement না করা সব Abstract Methods Implement করুন
Mixin-এ __init__ ব্যবহার Mixin-এ __init__ এড়িয়ে চলুন
Inheritance-এর পরিবর্তে Composition প্রয়োজন অনুযায়ী Composition ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Inheritance Overuse এড়িয়ে চলুন: সবসময় Inheritance ব্যবহার করবেন না। Composition-ও ব্যবহার করুন।

২. Mixin ব্যবহার করুন: পুনরায় ব্যবহারযোগ্য Methods-এর জন্য Mixin ব্যবহার করুন।

৩. Liskov Substitution Principle: Child Class Parent Class-এর বিকল্প হতে পারে এমনভাবে ডিজাইন করুন।

```python
# ❌ ভুল (LSP Violation)
class Rectangle:
    def set_width(self, width): ...
    def set_height(self, height): ...

class Square(Rectangle):
    def set_width(self, width):
        self.width = width
        self.height = width  # অপ্রত্যাশিত আচরণ
```

৪. Abstract Base Classes ব্যবহার করুন: Interfaces ডিফাইন করার জন্য ABC ব্যবহার করুন।

---

🏋️ ব্যায়াম (Exercises)

১. Vehicle Class তৈরি করুন (brand, year, start()) এবং Car Class তৈরি করুন (Inheritance)।

২. Shape Abstract Class তৈরি করুন (area(), perimeter()) এবং Rectangle, Circle Class তৈরি করুন।

৩. Multiple Inheritance ব্যবহার করে Flyable এবং Swimmable Mixin তৈরি করুন।

৪. Employee Class তৈরি করুন এবং Manager, Developer Class তৈরি করুন (Inheritance)।

৫. Method Overriding-এর উদাহরণ দিন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ভেহিকল ম্যানেজমেন্ট সিস্টেম

```python
# Vehicle Management System with Inheritance
from abc import ABC, abstractmethod

class Vehicle(ABC):
    def __init__(self, brand, model, year, price):
        self.brand = brand
        self.model = model
        self.year = year
        self.price = price
        self.is_running = False
    
    @abstractmethod
    def start(self):
        pass
    
    @abstractmethod
    def stop(self):
        pass
    
    def get_info(self):
        return f"{self.brand} {self.model} ({self.year}) - ${self.price}"
    
    def __str__(self):
        status = "Running" if self.is_running else "Stopped"
        return f"{self.get_info()} - {status}"

class Car(Vehicle):
    def __init__(self, brand, model, year, price, doors, fuel_type):
        super().__init__(brand, model, year, price)
        self.doors = doors
        self.fuel_type = fuel_type
    
    def start(self):
        self.is_running = True
        print(f"{self.brand} {self.model} car engine started")
    
    def stop(self):
        self.is_running = False
        print(f"{self.brand} {self.model} car engine stopped")
    
    def __str__(self):
        return f"{super().__str__()} - {self.doors} doors, {self.fuel_type}"

class Motorcycle(Vehicle):
    def __init__(self, brand, model, year, price, engine_cc):
        super().__init__(brand, model, year, price)
        self.engine_cc = engine_cc
    
    def start(self):
        self.is_running = True
        print(f"{self.brand} {self.model} motorcycle engine started")
    
    def stop(self):
        self.is_running = False
        print(f"{self.brand} {self.model} motorcycle engine stopped")
    
    def __str__(self):
        return f"{super().__str__()} - {self.engine_cc}cc"

class ElectricCar(Car):
    def __init__(self, brand, model, year, price, doors, battery_capacity):
        super().__init__(brand, model, year, price, doors, "Electric")
        self.battery_capacity = battery_capacity
    
    def start(self):
        self.is_running = True
        print(f"{self.brand} {self.model} electric car started silently")
    
    def charge(self):
        print(f"{self.brand} {self.model} is charging...")
    
    def __str__(self):
        return f"{super().__str__()} - {self.battery_capacity}kWh"

# ব্যবহার
vehicles = [
    Car("Toyota", "Camry", 2023, 35000, 4, "Petrol"),
    Motorcycle("Honda", "CBR500R", 2022, 8000, 500),
    ElectricCar("Tesla", "Model 3", 2023, 45000, 4, 75)
]

for vehicle in vehicles:
    print(f"\n{vehicle}")
    vehicle.start()
    if isinstance(vehicle, ElectricCar):
        vehicle.charge()
    vehicle.stop()
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Inheritance:

Skillion একটি Django প্রকল্প। Django-তে Inheritance ব্যবহার করা হয়:

১. Model Inheritance (Abstract Models):

```python
# models.py
from django.db import models

class BaseModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_active = models.BooleanField(default=True)
    
    class Meta:
        abstract = True  # Abstract Model (DB Table হবে না)

class Course(BaseModel):
    title = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)

class Student(BaseModel):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    student_id = models.CharField(max_length=20, unique=True)

# সব Model-এ created_at, updated_at, is_active থাকে
```

২. View Inheritance (Class-Based Views):

```python
# views.py
from django.views.generic import ListView, DetailView
from django.contrib.auth.mixins import LoginRequiredMixin

class BaseCourseView(LoginRequiredMixin):
    model = Course
    context_object_name = 'course'

class CourseListView(BaseCourseView, ListView):
    template_name = 'courses/list.html'
    
    def get_queryset(self):
        return Course.objects.filter(is_active=True)

class CourseDetailView(BaseCourseView, DetailView):
    template_name = 'courses/detail.html'
```

৩. Form Inheritance:

```python
# forms.py
class BaseCourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ['title', 'description', 'price']
    
    def clean_price(self):
        price = self.cleaned_data.get('price')
        if price < 0:
            raise forms.ValidationError("Price cannot be negative")
        return price

class CreateCourseForm(BaseCourseForm):
    pass  # Base থেকে সব Inherit

class UpdateCourseForm(BaseCourseForm):
    class Meta(BaseCourseForm.Meta):
        fields = ['title', 'description', 'price', 'is_active']
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Inheritance কী?

উত্তর: Inheritance হলো একটি Class অন্য Class-এর বৈশিষ্ট্য এবং আচরণ উত্তরাধিকারসূত্রে পাওয়া। এটি কোড পুনরায় ব্যবহারযোগ্য এবং সুসংগঠিত করে।

---

প্রশ্ন ২: Single এবং Multiple Inheritance-এর মধ্যে পার্থক্য কী?

উত্তর: Single Inheritance-এ একটি Child Class একটি Parent Class থেকে Inheritance নেয়। Multiple Inheritance-এ একটি Child Class একাধিক Parent Class থেকে Inheritance নেয়।

---

প্রশ্ন ৩: Method Overriding কী?

উত্তর: Method Overriding হলো Child Class Parent Class-এর একটি Method-কে পুনরায় সংজ্ঞায়িত করা। Child Class-এর Method Parent Class-এর Method-কে Override করে।

---

প্রশ্ন ৪: super() কী কাজ করে?

উত্তর: super() Parent Class-এর Methods কল করার জন্য ব্যবহৃত হয়। এটি Child Class থেকে Parent Class-এর Methods অ্যাক্সেস করতে সাহায্য করে।

---

প্রশ্ন ৫: MRO কী?

উত্তর: MRO (Method Resolution Order) হলো যে ক্রমে Python Methods খোঁজে যখন Multiple Inheritance ব্যবহার করা হয়। Python C3 Linearization অ্যালগরিদম ব্যবহার করে MRO নির্ধারণ করে।

---

প্রশ্ন ৬: Abstract Base Class কী?

উত্তর: Abstract Base Class (ABC) হলো এমন একটি Class যা সরাসরি Object তৈরি করার জন্য নয়, বরং অন্যান্য Classes-এর জন্য Base হিসেবে কাজ করে। এতে Abstract Methods থাকে যা Child Classes-এ Implement করতে হয়।

---

প্রশ্ন ৭: Mixin কী?

উত্তর: Mixin হলো একটি Class যা পুনরায় ব্যবহারযোগ্য Methods সরবরাহ করে কিন্তু নিজে থেকে Object তৈরি করার জন্য নয়। এটি অন্যান্য Classes-এর সাথে Mix হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 24 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই