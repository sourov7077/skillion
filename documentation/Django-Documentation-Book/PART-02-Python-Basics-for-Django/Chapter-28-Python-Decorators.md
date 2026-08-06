অধ্যায় ২৮: Python Decorators

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে File Handling সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Decorators (ডেকোরেটর) সম্পর্কে জানবো। Decorators হলো Python-এর একটি অত্যন্ত শক্তিশালী এবং উন্নত ফিচার যা Functions এবং Classes-এর আচরণ পরিবর্তন বা সম্প্রসারণ করতে ব্যবহৃত হয়। Django-তে Decorators ব্যাপকভাবে ব্যবহৃত হয়—@login_required, @permission_required, @csrf_exempt, @cache_page—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Decorators সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Decorator কী এবং কেন এটি দরকার
• Function-এর ভিতরে Function (Nested Functions)
• Function-কে Argument হিসেবে পাঠানো
• Closure
• Basic Decorator তৈরি করা
• Decorator with Arguments
• Multiple Decorators
• Class Decorators
• @functools.wraps - Decorator মেটাডেটা সংরক্ষণ
• Built-in Decorators (@staticmethod, @classmethod, @property)
• Decorator-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২৮.১ Decorator কী?

২৮.১.১ Decorator-এর সংজ্ঞা

Decorator (ডেকোরেটর) হলো একটি ফাংশন যা অন্য একটি ফাংশনকে আর্গুমেন্ট (Argument) হিসেবে নেয় এবং তার আচরণ পরিবর্তন বা সম্প্রসারণ (Extend) করে। Decorator-কে @ সিম্বল দিয়ে ডেকোরেট করা ফাংশনের উপরে লেখা হয়।

সহজ ভাষায়: Decorator হলো একটি র‍্যাপার (Wrapper) যা একটি ফাংশনের চারপাশে কাজ করে। এটি ফাংশনের আগে, পরে, বা উভয় সময় অতিরিক্ত কাজ করতে পারে।

২৮.১.২ Decorator-এর সাদৃশ্য (Analogy)

Decorator বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি গিফট র‍্যাপিং পেপার আছে। আপনি একটি উপহার (Function) নেন, এটি র‍্যাপিং পেপারে মুড়ে দেন (Decorator), এবং একটি সুন্দর প্যাকেজ পান যা দেখতে আলাদা কিন্তু ভিতরে একই উপহার।

Decorator ঠিক তেমনই—এটি একটি ফাংশনকে "মোড়ানো" (Wrap) করে নতুন বৈশিষ্ট্য যোগ করে।

২৮.১.৩ কেন Decorator দরকার?

Decorator দরকার কারণ:

১. কোড পুনরায় ব্যবহারযোগ্যতা (Reusability): একই Decorator একাধিক ফাংশনে ব্যবহার করা যায়।

২. ক্রস-কাটিং কনসার্ন (Cross-Cutting Concerns): লগিং, অথেন্টিকেশন, টাইমিং—এগুলো আলাদা করে রাখা যায়।

৩. ক্লিন কোড (Clean Code): ফাংশনের মূল কাজ Decorator-এর ভিতরে না রেখে আলাদা রাখা যায়।

৪. AOP (Aspect-Oriented Programming): প্রোগ্রামের বিভিন্ন অংশে একই আচরণ যোগ করা যায়।

---

২৮.2 Function-এর ভিতরে Function (Nested Functions)

২৮.২.১ Nested Function কী?

Nested Function হলো একটি ফাংশনের ভিতরে আরেকটি ফাংশন। Decorator বোঝার জন্য Nested Functions বোঝা গুরুত্বপূর্ণ।

```python
def outer_function():
    print("Outer function")
    
    def inner_function():
        print("Inner function")
    
    inner_function()

outer_function()
# Outer function
# Inner function

# Inner function বাইরে অ্যাক্সেস করা যায় না
# inner_function()  # ❌ NameError: name 'inner_function' is not defined
```

২৮.২.2 Function-কে Argument হিসেবে পাঠানো

```python
def greet(name):
    return f"Hello, {name}!"

def process(func, name):
    print("Processing...")
    result = func(name)
    print("Done!")
    return result

# function-কে argument হিসেবে পাঠানো
print(process(greet, "John"))
# Processing...
# Done!
# Hello, John!
```

২৮.২.3 Closure

Closure হলো যখন একটি Inner Function Outer Function-এর ভেরিয়েবল "মনে রাখে" (Remember)।

```python
def multiplier(factor):
    def multiply(number):
        return number * factor
    return multiply

# Closure তৈরি
double = multiplier(2)
triple = multiplier(3)

print(double(5))  # 10
print(triple(5))  # 15

# double এবং triple factor "মনে রাখে"
```

---

২৮.3 Basic Decorator তৈরি করা

২৮.৩.১ Simple Decorator

```python
# Decorator তৈরি
def my_decorator(func):
    def wrapper():
        print("Before function call")
        func()
        print("After function call")
    return wrapper

# Decorator ব্যবহার
@my_decorator
def say_hello():
    print("Hello, World!")

# Call
say_hello()
# Before function call
# Hello, World!
# After function call
```

২৮.৩.২ Decorator-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-5: def my_decorator(func):
─────────────────────────────────────

🔍 উদ্দেশ্য: Decorator তৈরি করার জন্য
⚙️ কী করে: একটি ফাংশন নেয় এবং Wrapper ফাংশন রিটার্ন করে
⚠️ না থাকলে: Decorator থাকত না

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন
উদ্দেশ্য: Decorator ফাংশন তৈরি করার জন্য

───────────
Word 2: my_decorator
━━━━━━━━━━━━━━━━━━━
অর্থ: Decorator-এর নাম
উদ্দেশ্য: Decorator শনাক্ত করার জন্য

───────────
Word 3: (func)
━━━━━━━━━━━━━━━
অর্থ: প্যারামিটার
উদ্দেশ্য: যে ফাংশনটি Decorator পাবে তা নির্ধারণ করে

───────────
Lines 2-4: def wrapper():
────────────────────────────

🔍 উদ্দেশ্য: Wrapper ফাংশন তৈরি করার জন্য
⚙️ কী করে: মূল ফাংশনের চারপাশে কাজ করে
⚠️ না থাকলে: Decorator কাজ করত না

───────────
Line 3: print("Before function call")
─────────────────────────────────────────

🔍 উদ্দেশ্য: ফাংশনের আগে কাজ করার জন্য
⚠️ না থাকলে: আগের কাজ হতো না

───────────
Line 4: func()
─────────────────

🔍 উদ্দেশ্য: মূল ফাংশন কল করার জন্য
⚙️ কী করে: Decorated ফাংশন চালায়
⚠️ না থাকলে: ফাংশন চালাত না

───────────
Line 5: print("After function call")
────────────────────────────────────────

🔍 উদ্দেশ্য: ফাংশনের পরে কাজ করার জন্য

───────────
Line 7: @my_decorator
─────────────────────────

🔍 উদ্দেশ্য: Decorator প্রয়োগ করার জন্য
⚙️ কী করে: say_hello = my_decorator(say_hello)-এর সমতুল্য
⚠️ না থাকলে: Decorator প্রয়োগ হতো না

───────────
Word 1: @
━━━━━━━━━━━━━━━
অর্থ: Decorator সিম্বল
উদ্দেশ্য: Decorator প্রয়োগ করার জন্য
Grammar: @decorator_name

২৮.৩.3 Decorator with Arguments

```python
# Decorator with arguments
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Before function call")
        result = func(*args, **kwargs)
        print("After function call")
        return result
    return wrapper

@my_decorator
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

print(greet("John"))
# Before function call
# After function call
# Hello, John!

print(greet("Alice", "Hi"))
# Before function call
# After function call
# Hi, Alice!
```

২৮.৩.4 Decorator with Return Value

```python
def timer_decorator(func):
    def wrapper(*args, **kwargs):
        import time
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"Function {func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timer_decorator
def slow_function():
    import time
    time.sleep(1)
    return "Done"

print(slow_function())
# Function slow_function took 1.0001 seconds
# Done
```

---

২৮.4 Decorator with Arguments

২৮.৪.১ Decorator-এ Argument পাঠানো

```python
def repeat(times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                func(*args, **kwargs)
        return wrapper
    return decorator

@repeat(3)
def say_hello():
    print("Hello, World!")

say_hello()
# Hello, World!
# Hello, World!
# Hello, World!
```

২৮.৪.২ Decorator-এ Argument-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-7: def repeat(times):
─────────────────────────────────

🔍 উদ্দেশ্য: Argument সহ Decorator তৈরি করার জন্য
⚙️ কী করে: times Argument নেয় এবং Decorator রিটার্ন করে

───────────
Line 1: def repeat(times):
─────────────────────────────

🔍 উদ্দেশ্য: Factory ফাংশন তৈরি করার জন্য
⚙️ কী করে: Decorator ফ্যাক্টরি

───────────
Line 2: def decorator(func):
───────────────────────────────

🔍 উদ্দেশ্য: Decorator ফাংশন
⚙️ কী করে: মূল ফাংশন নেয়

───────────
**Lines 3-5: def wrapper(*args, kwargs):
─────────────────────────────────────────────

🔍 উদ্দেশ্য: Wrapper ফাংশন
⚙️ কী করে: ফাংশনকে times বার কল করে

───────────
Line 4: for _ in range(times):
───────────────────────────────────

🔍 উদ্দেশ্য: নির্দিষ্ট সংখ্যক বার পুনরাবৃত্তি করার জন্য
⚠️ না থাকলে: একবারই চলত

২৮.৪.3 Argument সহ Decorator-এর আরও উদাহরণ

```python
# Logging Decorator with level
def log(level="INFO"):
    def decorator(func):
        def wrapper(*args, **kwargs):
            print(f"[{level}] Calling {func.__name__}")
            result = func(*args, **kwargs)
            print(f"[{level}] {func.__name__} returned {result}")
            return result
        return wrapper
    return decorator

@log(level="DEBUG")
def add(a, b):
    return a + b

@log(level="ERROR")
def divide(a, b):
    return a / b

print(add(5, 3))
# [DEBUG] Calling add
# [DEBUG] add returned 8
# 8

print(divide(10, 2))
# [ERROR] Calling divide
# [ERROR] divide returned 5.0
# 5.0

# Default Argument
@log()
def multiply(a, b):
    return a * b

print(multiply(5, 3))
# [INFO] Calling multiply
# [INFO] multiply returned 15
# 15
```

---

২৮.5 Multiple Decorators

২৮.৫.১ একাধিক Decorator

```python
def decorator1(func):
    def wrapper(*args, **kwargs):
        print("Decorator 1 - Before")
        result = func(*args, **kwargs)
        print("Decorator 1 - After")
        return result
    return wrapper

def decorator2(func):
    def wrapper(*args, **kwargs):
        print("Decorator 2 - Before")
        result = func(*args, **kwargs)
        print("Decorator 2 - After")
        return result
    return wrapper

@decorator1
@decorator2
def say_hello():
    print("Hello, World!")

say_hello()
# Decorator 1 - Before
# Decorator 2 - Before
# Hello, World!
# Decorator 2 - After
# Decorator 1 - After
```

২৮.৫.2 Multiple Decorators-এর অর্ডার

```python
# Decorators প্রয়োগের অর্ডার: নিচ থেকে উপরে
# @decorator1   ← প্রথমে প্রয়োগ (সবচেয়ে বাইরের)
# @decorator2   ← দ্বিতীয়ে প্রয়োগ (মাঝের)
# @decorator3   ← শেষে প্রয়োগ (সবচেয়ে ভিতরের)
# def func():

def timer(func):
    def wrapper(*args, **kwargs):
        import time
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"Time: {end - start:.4f}s")
        return result
    return wrapper

def log(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Result: {result}")
        return result
    return wrapper

@timer
@log
def add(a, b):
    return a + b

add(5, 3)
# Calling add
# Result: 8
# Time: 0.0000s
```

---

২৮.6 @functools.wraps

২৮.৬.১ @wraps কেন দরকার?

Decorator ব্যবহার করলে ফাংশনের মেটাডেটা (Metadata)—যেমন __name__, __doc__—আসল ফাংশনের পরিবর্তে Wrapper ফাংশনের হয়ে যায়।

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        """Wrapper function"""
        return func(*args, **kwargs)
    return wrapper

@my_decorator
def greet(name):
    """Greet function"""
    return f"Hello, {name}!"

print(greet.__name__)  # wrapper (greet নয়!)
print(greet.__doc__)   # Wrapper function (Greet function নয়!)
```

২৮.৬.২ @wraps ব্যবহার

```python
from functools import wraps

def my_decorator(func):
    @wraps(func)  # মেটাডেটা সংরক্ষণ
    def wrapper(*args, **kwargs):
        """Wrapper function"""
        return func(*args, **kwargs)
    return wrapper

@my_decorator
def greet(name):
    """Greet function"""
    return f"Hello, {name}!"

print(greet.__name__)  # greet
print(greet.__doc__)   # Greet function
```

২৮.৬.৩ @wraps-এর গুরুত্ব

```python
from functools import wraps

def log(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log
def add(a, b):
    """Add two numbers"""
    return a + b

# মেটাডেটা সংরক্ষিত
print(add.__name__)  # add
print(add.__doc__)   # Add two numbers
print(add.__module__)  # __main__
```

---

২৮.7 Built-in Decorators

২৮.৭.১ @staticmethod

@staticmethod ফাংশনকে Static Method বানায়। এটি Class বা Instance ছাড়াই কল করা যায়।

```python
class Math:
    @staticmethod
    def add(a, b):
        return a + b
    
    @staticmethod
    def multiply(a, b):
        return a * b

# Class ছাড়া কল
print(Math.add(5, 3))    # 8
print(Math.multiply(5, 3))  # 15

# Instance দিয়েও কল
math = Math()
print(math.add(5, 3))    # 8
```

২৮.৭.২ @classmethod

@classmethod ফাংশনকে Class Method বানায়। এটি cls প্যারামিটার পায় যা Class-কে রেফারেন্স করে।

```python
class Student:
    school = "Dhaka University"
    
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    @classmethod
    def change_school(cls, new_school):
        cls.school = new_school
    
    @classmethod
    def from_string(cls, data):
        name, age = data.split(",")
        return cls(name.strip(), int(age.strip()))

# Class Method ব্যবহার
print(Student.school)  # Dhaka University
Student.change_school("BUET")
print(Student.school)  # BUET

# Alternative Constructor
student = Student.from_string("John, 25")
print(student.name)  # John
print(student.age)   # 25
```

২৮.৭.৩ @property

@property ফাংশনকে Attribute-এর মতো ব্যবহার করা যায়।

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
    
    @property
    def info(self):
        return f"{self.name} is {self.age} years old"

# ব্যবহার
student = Student("John", 25)
print(student.name)  # John (property-এর মতো)
print(student.age)   # 25
print(student.info)  # John is 25 years old

# Setter ব্যবহার
student.age = 26
print(student.age)  # 26
# student.age = -5  # ValueError: Age cannot be negative
```

---

২৮.8 Class Decorators

২৮.৮.১ Class Decorator

```python
# Class Decorator
class LogDecorator:
    def __init__(self, func):
        self.func = func
        self.calls = 0
    
    def __call__(self, *args, **kwargs):
        self.calls += 1
        print(f"Call {self.calls} of {self.func.__name__}")
        return self.func(*args, **kwargs)

@LogDecorator
def greet(name):
    return f"Hello, {name}!"

print(greet("John"))  # Call 1 of greet / Hello, John!
print(greet("Alice")) # Call 2 of greet / Hello, Alice!
print(f"Calls: {greet.calls}")  # Calls: 2
```

২৮.৮.২ Class-এর জন্য Decorator

```python
def add_method(cls):
    def new_method(self):
        return "New method added by decorator"
    cls.new_method = new_method
    return cls

@add_method
class MyClass:
    def original_method(self):
        return "Original method"

obj = MyClass()
print(obj.original_method())  # Original method
print(obj.new_method())       # New method added by decorator
```

---

২৮.9 Decorator-এর ব্যবহারিক উদাহরণ

২৮.৯.১ Timer Decorator

```python
import time
from functools import wraps

def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    return "Done"

@timer
def fast_function():
    return "Fast"

print(slow_function())  # slow_function took 1.0001 seconds / Done
print(fast_function())  # fast_function took 0.0000 seconds / Fast
```

২৮.৯.২ Authenticator Decorator

```python
from functools import wraps

def login_required(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        # Simulate user authentication
        user = kwargs.get('user')
        if not user:
            print("Error: User not authenticated!")
            return None
        return func(*args, **kwargs)
    return wrapper

def admin_required(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        user = kwargs.get('user')
        if not user or user.get('role') != 'admin':
            print("Error: Admin access required!")
            return None
        return func(*args, **kwargs)
    return wrapper

@login_required
def profile(user=None):
    return f"Profile: {user['name']}"

@login_required
@admin_required
def admin_dashboard(user=None):
    return f"Admin Dashboard: {user['name']}"

# টেস্ট
user1 = {"name": "John", "role": "user"}
user2 = {"name": "Admin", "role": "admin"}

print(profile(user=user1))  # Profile: John
print(profile())            # Error: User not authenticated!

print(admin_dashboard(user=user2))  # Admin Dashboard: Admin
print(admin_dashboard(user=user1))  # Error: Admin access required!
```

২৮.৯.৩ Retry Decorator

```python
import time
from functools import wraps

def retry(max_attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            attempts = 0
            while attempts < max_attempts:
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    attempts += 1
                    if attempts >= max_attempts:
                        print(f"Failed after {max_attempts} attempts")
                        raise e
                    print(f"Attempt {attempts} failed: {e}. Retrying in {delay}s...")
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(max_attempts=3, delay=1)
def unstable_function():
    import random
    if random.random() < 0.7:  # ৭০% chance of failure
        raise ValueError("Random error occurred!")
    return "Success!"

# টেস্ট
for i in range(5):
    try:
        print(unstable_function())
    except Exception:
        print("Function failed")
    print("-" * 20)
```

---

───────────

📝 সারাংশ (Summary)

· Decorator হলো একটি ফাংশন যা অন্য ফাংশনকে Argument হিসেবে নেয় এবং তার আচরণ পরিবর্তন করে
· @ সিম্বল দিয়ে Decorator প্রয়োগ করা হয়
· Nested Functions Decorator তৈরির জন্য প্রয়োজন
· Closure Outer Function-এর ভেরিয়েবল মনে রাখে
· @wraps Decorator-এ মেটাডেটা সংরক্ষণ করে
· @staticmethod Class-এর সাথে সম্পর্কিত নয়
· @classmethod Class-এর সাথে সম্পর্কিত, cls প্যারামিটার পায়
· @property Function-কে Attribute-এর মতো ব্যবহার করা যায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
@wraps ভুলে যাওয়া @wraps(func) ব্যবহার করুন
Argument সহ Decorator-এ ভুল ডাবল Wrapper দরকার
Multiple Decorators-এর অর্ডার অর্ডার গুরুত্বপূর্ণ
Return Value ভুলে যাওয়া Wrapper-এ Return করুন
*args, **kwargs না ব্যবহার সব Argument ধরতে হবে

---

💡 পেশাদার টিপস (Professional Tips)

১. @wraps ব্যবহার করুন: Decorator-এ @wraps(func) ব্যবহার করুন।

```python
from functools import wraps

def my_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper
```

২. ***args, kwargs ব্যবহার করুন: সব ধরনের Argument ধরতে।

```python
def decorator(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)
    return wrapper
```

৩. Return Value সংরক্ষণ করুন: Wrapper-এ Result Return করুন।

```python
def decorator(func):
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        return result
    return wrapper
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি Simple Decorator তৈরি করুন যা ফাংশন কলের আগে "Starting..." এবং পরে "Finished..." প্রিন্ট করে।

২. একটি Timer Decorator তৈরি করুন যা ফাংশনের সময় পরিমাপ করে।

৩. একটি Retry Decorator তৈরি করুন যা ৩ বার চেষ্টা করে।

৪. @staticmethod এবং @classmethod-এর ব্যবহার দেখান।

৫. @property ব্যবহার করে একটি Class তৈরি করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ডেকোরেটর লাইব্রেরি

```python
import time
from functools import wraps

# 1. Timer Decorator
def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

# 2. Log Decorator
def log(level="INFO"):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            print(f"[{level}] Calling {func.__name__} with args={args}, kwargs={kwargs}")
            result = func(*args, **kwargs)
            print(f"[{level}] {func.__name__} returned {result}")
            return result
        return wrapper
    return decorator

# 3. Retry Decorator
def retry(max_attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            attempts = 0
            while attempts < max_attempts:
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    attempts += 1
                    if attempts >= max_attempts:
                        print(f"Failed after {max_attempts} attempts")
                        raise e
                    print(f"Attempt {attempts} failed: {e}. Retrying in {delay}s...")
                    time.sleep(delay)
        return wrapper
    return decorator

# 4. Authenticator Decorator
def login_required(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        user = kwargs.get('user')
        if not user:
            print("Error: User not authenticated!")
            return None
        return func(*args, **kwargs)
    return wrapper

def admin_required(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        user = kwargs.get('user')
        if not user or user.get('role') != 'admin':
            print("Error: Admin access required!")
            return None
        return func(*args, **kwargs)
    return wrapper

# 5. Cache Decorator
def cache(func):
    cache_dict = {}
    @wraps(func)
    def wrapper(*args, **kwargs):
        key = (args, tuple(kwargs.items()))
        if key in cache_dict:
            print(f"Cache hit for {func.__name__}")
            return cache_dict[key]
        print(f"Cache miss for {func.__name__}")
        result = func(*args, **kwargs)
        cache_dict[key] = result
        return result
    return wrapper

# Usage Examples
@timer
def slow_function():
    time.sleep(1)
    return "Done"

@log(level="DEBUG")
def add(a, b):
    return a + b

@retry(max_attempts=3, delay=0.5)
def unstable_function():
    import random
    if random.random() < 0.5:
        raise ValueError("Random error!")
    return "Success!"

@login_required
@admin_required
def admin_panel(user=None):
    return f"Welcome to Admin Panel, {user['name']}!"

@cache
def expensive_function(n):
    return n ** 2

# টেস্ট
print("1. Timer Decorator:")
print(slow_function())

print("\n2. Log Decorator:")
print(add(5, 3))

print("\n3. Retry Decorator:")
for i in range(3):
    try:
        print(unstable_function())
    except Exception:
        print("Failed")

print("\n4. Authenticator Decorator:")
user = {"name": "John", "role": "admin"}
print(admin_panel(user=user))

print("\n5. Cache Decorator:")
print(expensive_function(10))  # Cache miss
print(expensive_function(10))  # Cache hit
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Decorators:

Skillion একটি Django প্রকল্প। Django-তে Decorators ব্যবহার করা হয়:

১. View Decorators:

```python
# views.py
from django.contrib.auth.decorators import login_required
from django.contrib.admin.views.decorators import staff_member_required
from django.views.decorators.cache import cache_page
from django.views.decorators.csrf import csrf_exempt

@login_required
def dashboard(request):
    return render(request, 'dashboard.html')

@staff_member_required
def admin_stats(request):
    return render(request, 'admin/stats.html')

@cache_page(60 * 15)  # ১৫ মিনিট ক্যাশ
def course_list(request):
    courses = Course.objects.all()
    return render(request, 'courses/list.html', {'courses': courses})

@csrf_exempt
def webhook(request):
    # CSRF সুরক্ষা ছাড়া
    return JsonResponse({'status': 'ok'})
```

২. Custom Decorator:

```python
# decorators.py
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages

def role_required(role):
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            if not request.user.is_authenticated:
                return redirect('login')
            if request.user.role != role:
                messages.error(request, "You don't have permission to access this page")
                return redirect('dashboard')
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator

def track_user_activity(view_func):
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        if request.user.is_authenticated:
            # ইউজার অ্যাক্টিভিটি লগ
            UserActivity.objects.create(
                user=request.user,
                url=request.path,
                timestamp=timezone.now()
            )
        return view_func(request, *args, **kwargs)
    return wrapper
```

৩. View-এ Custom Decorator ব্যবহার:

```python
# views.py
from .decorators import role_required, track_user_activity

@role_required('teacher')
def create_course(request):
    return render(request, 'courses/create.html')

@track_user_activity
def course_detail(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    return render(request, 'courses/detail.html', {'course': course})
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Decorator কী?

উত্তর: Decorator হলো একটি ফাংশন যা অন্য ফাংশনকে Argument হিসেবে নেয় এবং তার আচরণ পরিবর্তন করে। @ সিম্বল দিয়ে প্রয়োগ করা হয়।

---

প্রশ্ন ২: Decorator-এর প্রয়োজনীয়তা কী?

উত্তর: Decorator কোড পুনরায় ব্যবহারযোগ্য করে, Cross-Cutting Concerns (লগিং, অথেন্টিকেশন) আলাদা রাখে, এবং ক্লিন কোড লিখতে সাহায্য করে।

---

প্রশ্ন ৩: @wraps কেন দরকার?

উত্তর: @wraps Decorator-এ ফাংশনের মেটাডেটা (__name__, __doc__) সংরক্ষণ করে। না হলে Wrapper ফাংশনের মেটাডেটা দেখায়।

---

প্রশ্ন ৪: @staticmethod এবং @classmethod-এর মধ্যে পার্থক্য কী?

উত্তর: @staticmethod Class বা Instance ছাড়া কল করা যায়, @classmethod cls প্যারামিটার পায় যা Class-কে রেফারেন্স করে। @classmethod Class-এর সাথে কাজ করে, @staticmethod Class-এর সাথে সম্পর্কিত নয়।

---

প্রশ্ন ৫: @property কী করে?

উত্তর: @property ফাংশনকে Attribute-এর মতো ব্যবহার করা যায়। Getter, Setter, এবং Deleter তৈরি করা যায়।

---

প্রশ্ন ৬: Multiple Decorators কীভাবে কাজ করে?

উত্তর: Multiple Decorators নিচ থেকে উপরে প্রয়োগ হয়। সবচেয়ে নিচের Decorator সবচেয়ে ভিতরে কাজ করে।

---

প্রশ্ন ৭: Argument সহ Decorator কীভাবে তৈরি করবেন?

উত্তর: Argument সহ Decorator তৈরি করতে ডাবল Wrapper দরকার। প্রথম ফাংশন Argument নেয়, দ্বিতীয় ফাংশন Decorator, তৃতীয় ফাংশন Wrapper।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 28 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই