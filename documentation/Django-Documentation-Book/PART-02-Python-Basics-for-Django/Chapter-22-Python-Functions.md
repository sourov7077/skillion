অধ্যায় ২২: Python Functions

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Loops সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Functions (ফাংশন) সম্পর্কে জানবো। Functions হলো প্রোগ্রামিংয়ের সবচেয়ে গুরুত্বপূর্ণ ধারণাগুলোর একটি। এগুলি দিয়ে আমরা কোডকে পুনরায় ব্যবহারযোগ্য (Reusable) এবং সুসংগঠিত (Organized) করতে পারি। Django-তে Functions ব্যাপকভাবে ব্যবহৃত হয়—Views, Utils, Helpers, Management Commands—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Functions সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Functions কী এবং কেন এটি দরকার
• Function তৈরি করা (def)
• Function-এ প্যারামিটার ও আর্গুমেন্ট
• Return Statement
• ডিফল্ট প্যারামিটার (Default Parameters)
• কীওয়ার্ড আর্গুমেন্ট (Keyword Arguments)
• Arbitrary Arguments (*args, **kwargs)
• Lambda Functions
• Docstrings
• Scope (Local vs Global)
• Nested Functions
• Recursion
• Function-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২২.১ Functions কী?

২২.১.১ Functions-এর সংজ্ঞা

Function (ফাংশন) হলো কোডের একটি ব্লক যা একটি নির্দিষ্ট কাজ করে। এটি পুনরায় ব্যবহারযোগ্য (Reusable) এবং সুসংগঠিত (Organized) কোড লেখার একটি উপায়।

সহজ ভাষায়: Function হলো একটি রেসিপি (Recipe) যা একটি নির্দিষ্ট কাজ করে। আপনি যখনই সেই কাজ করতে চান, রেসিপিটি ব্যবহার করেন।

২২.১.২ Functions-এর সাদৃশ্য (Analogy)

Functions বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি কফি মেশিন আছে। আপনি বাটন চাপলে কফি তৈরি হয়। মেশিনের ভিতরে কী হয় তা না জেনেও আপনি কফি পান করেন।

Function ঠিক তেমনই—আপনি ফাংশন কল করেন (বাটন চাপেন), এটি কাজ করে (কফি তৈরি করে), এবং ফলাফল দেয় (কফি)।

২২.১.৩ কেন Functions দরকার?

Functions দরকার কারণ:

১. পুনরায় ব্যবহারযোগ্যতা (Reusability): একবার লিখে বারবার ব্যবহার করা যায়।

২. কোড সংগঠন (Organization): কোডকে ছোট ছোট অংশে ভাগ করা যায়।

৩. রিডেবিলিটি (Readability): কোড পড়তে ও বুঝতে সহজ হয়।

৪. টেস্টিং (Testing): প্রতিটি Function আলাদাভাবে টেস্ট করা যায়।

৫. ডিবাগিং (Debugging): সমস্যা খুঁজে পাওয়া সহজ হয়।

---

২২.2 Function তৈরি করা (def)

২২.২.১ def কীওয়ার্ড

def কীওয়ার্ড দিয়ে Function তৈরি করা হয়।

```python
# Function ডিফাইন
def greet():
    print("Hello, World!")

# Function কল
greet()  # Hello, World!
```

২২.২.২ Function-এর অংশসমূহ

```python
def function_name(parameters):
    """Docstring - Function-এর বিবরণ"""
    # Function Body
    statement(s)
    return value  # Optional
```

২২.২.৩ Function-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: def greet():
───────────────────────
🔍 উদ্দেশ্য: একটি Function তৈরি করার জন্য
⚙️ কী করে: greet নামে একটি Function ডিফাইন করে
⚠️ না থাকলে: Function থাকত না

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: "ডিফাইন" (Define)
উদ্দেশ্য: Function তৈরি করার জন্য
Grammar: def function_name():

───────────
Word 2: greet
━━━━━━━━━━━━━━━
অর্থ: Function-এর নাম
উদ্দেশ্য: Function শনাক্ত করার জন্য
Grammar: অর্থপূর্ণ নাম দিন

───────────
Word 3: ()
━━━━━━━━━━━━━━━
অর্থ: প্যারামিটার লিস্ট
উদ্দেশ্য: Function-এ কী প্যারামিটার পাঠানো হবে তা নির্ধারণ করে
Grammar: প্যারামিটার থাকলে ভিতরে লিখতে হয়

───────────
Word 4: :
━━━━━━━━━━━━━━━
অর্থ: কোলন
উদ্দেশ্য: Function Body শুরু করার জন্য

───────────
Line 2: print("Hello, World!")
─────────────────────────────────
🔍 উদ্দেশ্য: বার্তা দেখানোর জন্য
⚙️ কী করে: "Hello, World!" প্রিন্ট করে
⚠️ না থাকলে: Function কিছুই করত না

২২.২.4 Function-এর আরও উদাহরণ

```python
# প্যারামিটার ছাড়া Function
def say_hello():
    print("Hello!")

# প্যারামিটার সহ Function
def greet(name):
    print(f"Hello, {name}!")

# একাধিক প্যারামিটার
def add(a, b):
    return a + b

# ডিফল্ট প্যারামিটার
def greet_with_title(name, title="Mr."):
    print(f"Hello, {title} {name}")

# কল করা
say_hello()  # Hello!
greet("John")  # Hello, John!
result = add(5, 3)  # 8
greet_with_title("John")  # Hello, Mr. John
greet_with_title("John", "Dr.")  # Hello, Dr. John
```

---

২২.3 Function-এ প্যারামিটার ও আর্গুমেন্ট

২২.৩.১ প্যারামিটার (Parameter) কী?

প্যারামিটার (Parameter) হলো Function-এ ইনপুট নেওয়ার একটি উপায়। এটি Function-এর ভিতরে একটি ভেরিয়েবল হিসেবে কাজ করে।

```python
def greet(name):  # name হলো প্যারামিটার
    print(f"Hello, {name}!")
```

২২.৩.২ আর্গুমেন্ট (Argument) কী?

আর্গুমেন্ট (Argument) হলো Function-এ পাঠানো মান।

```python
greet("John")  # "John" হলো আর্গুমেন্ট
```

২২.৩.৩ বিভিন্ন ধরনের আর্গুমেন্ট

```python
# Positional Arguments (ক্রম অনুযায়ী)
def introduce(name, age, city):
    print(f"{name} is {age} years old and lives in {city}")

introduce("John", 25, "Dhaka")  # John is 25 years old and lives in Dhaka

# Keyword Arguments (নাম দিয়ে)
introduce(city="Dhaka", name="John", age=25)  # John is 25 years old and lives in Dhaka

# Mix (Positional তারপর Keyword)
introduce("John", age=25, city="Dhaka")  # John is 25 years old and lives in Dhaka

# ❌ ভুল (Keyword তারপর Positional)
# introduce(name="John", 25, "Dhaka")  # SyntaxError
```

২২.৩.৪ ডিফল্ট প্যারামিটার (Default Parameters)

```python
# ডিফল্ট প্যারামিটার
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("John")  # Hello, John!
greet("John", "Hi")  # Hi, John!

# ডিফল্ট প্যারামিটার সহ একাধিক
def create_user(name, age=18, city="Unknown"):
    print(f"Name: {name}, Age: {age}, City: {city}")

create_user("John")  # Name: John, Age: 18, City: Unknown
create_user("Alice", 25)  # Name: Alice, Age: 25, City: Unknown
create_user("Bob", 30, "Dhaka")  # Name: Bob, Age: 30, City: Dhaka
```

২২.৩.৫ Mutable Default Parameters (সতর্কতা!)

```python
# ❌ ভুল: Mutable Default Parameter
def add_item(item, items=[]):
    items.append(item)
    return items

print(add_item("apple"))  # ['apple']
print(add_item("banana"))  # ['apple', 'banana'] (অপ্রত্যাশিত!)
print(add_item("cherry"))  # ['apple', 'banana', 'cherry']

# ✅ সঠিক: None ব্যবহার
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

print(add_item("apple"))  # ['apple']
print(add_item("banana"))  # ['banana']
print(add_item("cherry"))  # ['cherry']
```

---

২২.4 Return Statement

২২.৪.১ return কী?

return স্টেটমেন্ট Function থেকে একটি মান (Value) ফেরত দেয় (Return) এবং Function শেষ করে।

```python
# return সহ Function
def add(a, b):
    return a + b

result = add(5, 3)
print(result)  # 8

# return ছাড়া Function (None রিটার্ন করে)
def greet(name):
    print(f"Hello, {name}!")

result = greet("John")  # Hello, John!
print(result)  # None
```

২২.৪.2 return-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: def add(a, b):
─────────────────────────
🔍 উদ্দেশ্য: একটি Function তৈরি করার জন্য
⚙️ কী করে: add Function ডিফাইন করে যা দুটি প্যারামিটার নেয়

───────────
Line 2: return a + b
───────────────────────
🔍 উদ্দেশ্য: যোগফল রিটার্ন করার জন্য
⚙️ কী করে: a + b গণনা করে এবং ফলাফল রিটার্ন করে
⚠️ না থাকলে: Function কিছু রিটার্ন করত না (None)

───────────
Line 3: result = add(5, 3)
─────────────────────────────
🔍 উদ্দেশ্য: Function কল করে ফলাফল সংরক্ষণ করার জন্য
⚙️ কী করে: add(5, 3) কল করে, ৮ রিটার্ন পায়, result-এ সংরক্ষণ করে

২২.৪.3 return-এর বিভিন্ন ব্যবহার

```python
# একাধিক মান রিটার্ন
def get_user():
    name = "John"
    age = 25
    city = "Dhaka"
    return name, age, city

name, age, city = get_user()
print(f"Name: {name}, Age: {age}, City: {city}")
# Name: John, Age: 25, City: Dhaka

# শর্ত অনুযায়ী return
def get_discount(price, is_member):
    if is_member:
        return price * 0.9  # ১০% ডিসকাউন্ট
    return price  # কোন ডিসকাউন্ট নেই

print(get_discount(100, True))   # 90.0
print(get_discount(100, False))  # 100

# আর্লি রিটার্ন (Early Return)
def validate_age(age):
    if age < 0:
        return "Invalid: Age cannot be negative"
    if age > 150:
        return "Invalid: Age cannot be greater than 150"
    return f"Valid: {age}"

print(validate_age(25))   # Valid: 25
print(validate_age(-5))   # Invalid: Age cannot be negative
print(validate_age(200))  # Invalid: Age cannot be greater than 150
```

---

২২.5 Arbitrary Arguments (*args, **kwargs)

২২.৫.১ *args (Arbitrary Arguments)

*args দিয়ে অনির্দিষ্ট সংখ্যক Positional Argument নেওয়া যায়।

```python
# *args ব্যবহার
def sum_all(*args):
    total = 0
    for num in args:
        total += num
    return total

print(sum_all(1, 2, 3))  # 6
print(sum_all(1, 2, 3, 4, 5))  # 15
print(sum_all(10, 20))  # 30

# *args-এর নাম যেকোনো হতে পারে (*numbers)
def multiply_all(*numbers):
    result = 1
    for num in numbers:
        result *= num
    return result

print(multiply_all(2, 3, 4))  # 24
```

২২.৫.২ **kwargs (Arbitrary Keyword Arguments)

**kwargs দিয়ে অনির্দিষ্ট সংখ্যক Keyword Argument নেওয়া যায়।

```python
# **kwargs ব্যবহার
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="John", age=25, city="Dhaka")
# name: John
# age: 25
# city: Dhaka

# **kwargs-এর নাম যেকোনো হতে পারে (**data)
def create_user(**data):
    user = {
        "name": data.get("name", "Unknown"),
        "age": data.get("age", 0),
        "city": data.get("city", "Unknown")
    }
    return user

print(create_user(name="John", age=25, city="Dhaka"))
# {'name': 'John', 'age': 25, 'city': 'Dhaka'}
```

২২.৫.৩ *args এবং **kwargs একসাথে

```python
def process_data(*args, **kwargs):
    print("Args:", args)
    print("Kwargs:", kwargs)

process_data(1, 2, 3, name="John", age=25)
# Args: (1, 2, 3)
# Kwargs: {'name': 'John', 'age': 25}

# অর্ডার: Positional, *args, Keyword, **kwargs
def mixed(a, b, *args, c=10, **kwargs):
    print(f"a={a}, b={b}, args={args}, c={c}, kwargs={kwargs}")

mixed(1, 2, 3, 4, 5, c=20, name="John", age=25)
# a=1, b=2, args=(3, 4, 5), c=20, kwargs={'name': 'John', 'age': 25}
```

---

২২.6 Lambda Functions

২২.৬.১ Lambda কী?

Lambda Function হলো একটি ছোট (Small) এবং অনামী (Anonymous) Function। এটি একটি লাইনে লেখা যায়।

```python
# Lambda সিনট্যাক্স
lambda arguments: expression

# উদাহরণ
square = lambda x: x ** 2
print(square(5))  # 25

add = lambda a, b: a + b
print(add(5, 3))  # 8

# Lambda ব্যবহারের স্থান
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# Filtering with Lambda
even = list(filter(lambda x: x % 2 == 0, numbers))
print(even)  # [2, 4]

# Sorting with Lambda
students = [
    {"name": "John", "age": 25},
    {"name": "Alice", "age": 22},
    {"name": "Bob", "age": 20}
]
sorted_students = sorted(students, key=lambda x: x["age"])
print(sorted_students)
# [{'name': 'Bob', 'age': 20}, {'name': 'Alice', 'age': 22}, {'name': 'John', 'age': 25}]
```

২২.৬.২ Lambda vs Normal Function

```python
# Normal Function
def square_normal(x):
    return x ** 2

# Lambda Function
square_lambda = lambda x: x ** 2

print(square_normal(5))  # 25
print(square_lambda(5))  # 25

# Multiple lines (Lambda পারে না)
def complex_function(x, y):
    result = x + y
    result = result * 2
    return result

# Lambda শুধু এক লাইনের জন্য
```

---

২২.7 Docstrings

২২.৭.১ Docstring কী?

Docstring হলো Function-এর ডকুমেন্টেশন (বিবরণ)। এটি Function-এর প্রথম লাইনে ট্রিপল কোটেশনের মধ্যে লেখা হয়।

```python
def greet(name):
    """
    এই ফাংশনটি একটি নাম নিয়ে গ্রিটিং মেসেজ তৈরি করে।
    
    Parameters:
    name (str): যে ব্যক্তিকে গ্রিট করা হবে
    
    Returns:
    str: গ্রিটিং মেসেজ
    """
    return f"Hello, {name}!"

# Docstring দেখা
print(greet.__doc__)
help(greet)
```

২২.৭.২ Docstring-এর ফরম্যাট

```python
def calculate_area(radius):
    """
    Calculate the area of a circle.
    
    Parameters
    ----------
    radius : float
        The radius of the circle
        
    Returns
    -------
    float
        The area of the circle
        
    Raises
    ------
    ValueError
        If radius is negative
        
    Examples
    --------
    >>> calculate_area(5)
    78.53981633974483
    >>> calculate_area(0)
    0.0
    """
    if radius < 0:
        raise ValueError("Radius cannot be negative")
    import math
    return math.pi * radius ** 2
```

---

২২.8 Scope (Local vs Global)

২২.৮.১ Local Scope

Local Scope হলো Function-এর ভিতরের ভেরিয়েবল। এগুলি শুধু Function-এর ভিতরে কাজ করে।

```python
def my_function():
    x = 10  # Local Variable
    print(x)

my_function()  # 10
# print(x)  # ❌ NameError: name 'x' is not defined
```

২২.৮.২ Global Scope

Global Scope হলো Function-এর বাইরের ভেরিয়েবল। এগুলি সব জায়গায় কাজ করে।

```python
x = 10  # Global Variable

def my_function():
    print(x)  # কাজ করে (Global x পড়ে)

my_function()  # 10
print(x)  # 10
```

২২.৮.৩ global কীওয়ার্ড

global কীওয়ার্ড দিয়ে Function-এর ভিতরে Global Variable পরিবর্তন করা যায়।

```python
x = 10  # Global

def change_x():
    global x  # বলতে হবে যে Global x পরিবর্তন করছি
    x = 20

print(x)  # 10
change_x()
print(x)  # 20
```

২২.৮.৪ Scope-এর উদাহরণ

```python
# Local vs Global
x = 100  # Global

def outer():
    x = 50  # Enclosing (Local for outer)
    
    def inner():
        x = 25  # Local for inner
        print(f"Inner x: {x}")
    
    inner()
    print(f"Outer x: {x}")

outer()
print(f"Global x: {x}")
# Inner x: 25
# Outer x: 50
# Global x: 100

# nonlocal (Enclosing Scope পরিবর্তন)
def outer():
    x = 50
    
    def inner():
        nonlocal x  # Enclosing x পরিবর্তন
        x = 25
    
    inner()
    print(f"Outer x after inner: {x}")

outer()  # Outer x after inner: 25
```

---

২২.9 Nested Functions

২২.৯.১ Nested Functions কী?

Nested Function হলো Function-এর ভিতরে আরেকটি Function।

```python
def outer_function():
    print("Outer function")
    
    def inner_function():
        print("Inner function")
    
    inner_function()

outer_function()
# Outer function
# Inner function

# Nested Function-এর ব্যবহার (Factory)
def multiplier(factor):
    def multiply(number):
        return number * factor
    return multiply

double = multiplier(2)
triple = multiplier(3)

print(double(5))  # 10
print(triple(5))  # 15
```

২২.৯.২ Closure

```python
# Closure - Inner Function Outer Function-এর ভেরিয়েবল "মনে রাখে"
def counter():
    count = 0
    
    def increment():
        nonlocal count
        count += 1
        return count
    
    return increment

c = counter()
print(c())  # 1
print(c())  # 2
print(c())  # 3
```

---

২২.10 Recursion

২২.১০.১ Recursion কী?

Recursion হলো যখন একটি Function নিজেকে কল (Call) করে।

```python
# ফ্যাক্টরিয়াল (Recursive)
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))  # 120

# Fibonacci (Recursive)
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(10))  # 55
```

২২.১০.২ Recursion-এর সুবিধা ও অসুবিধা

সুবিধা অসুবিধা
জটিল সমস্যা সহজে সমাধান ধীর (Performance)
কোড সংক্ষিপ্ত Stack Overflow (বড় ইনপুটের জন্য)
Tree/Graph ট্রাভার্সাল Recursion Depth Limited

---

২২.11 Function-এর ব্যবহারিক উদাহরণ

২২.১১.১ স্টুডেন্ট ম্যানেজমেন্ট

```python
# Student Management with Functions
students = []

def add_student(name, age, grade):
    student = {"name": name, "age": age, "grade": grade}
    students.append(student)
    return student

def get_student(name):
    for student in students:
        if student["name"] == name:
            return student
    return None

def update_student(name, **kwargs):
    student = get_student(name)
    if student:
        for key, value in kwargs.items():
            if key in student:
                student[key] = value
        return student
    return None

def delete_student(name):
    for i, student in enumerate(students):
        if student["name"] == name:
            return students.pop(i)
    return None

def get_all_students():
    return students

# টেস্ট
add_student("John", 25, "A")
add_student("Alice", 22, "B")
add_student("Bob", 20, "C")

print(get_all_students())
update_student("John", age=26, grade="A+")
print(get_student("John"))
delete_student("Bob")
print(get_all_students())
```

২২.১১.২ ক্যালকুলেটর

```python
# Calculator with Functions
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Division by zero")
    return a / b

def power(a, b):
    return a ** b

def calculator():
    operations = {
        "+": add,
        "-": subtract,
        "*": multiply,
        "/": divide,
        "**": power
    }
    
    while True:
        print("\nOperations: +, -, *, /, **")
        print("Type 'quit' to exit")
        
        op = input("Enter operation: ")
        if op == "quit":
            break
        
        if op not in operations:
            print("Invalid operation")
            continue
        
        try:
            a = float(input("Enter first number: "))
            b = float(input("Enter second number: "))
            result = operations[op](a, b)
            print(f"{a} {op} {b} = {result}")
        except ValueError as e:
            print(f"Error: {e}")

# calculator()
```

২২.১১.৩ ডেটা ভ্যালিডেটর

```python
# Data Validator
def validate_email(email):
    if not email:
        return False
    if "@" not in email:
        return False
    if "." not in email:
        return False
    if email.count("@") != 1:
        return False
    if email.startswith("@") or email.endswith("@"):
        return False
    return True

def validate_phone(phone):
    # 11 digits, starts with 01
    if not phone:
        return False
    if not phone.isdigit():
        return False
    if len(phone) != 11:
        return False
    if not phone.startswith("01"):
        return False
    return True

def validate_age(age):
    if age is None:
        return False
    if not isinstance(age, (int, float)):
        return False
    if age < 0 or age > 150:
        return False
    return True

def validate_user(data):
    errors = {}
    
    if not data.get("name"):
        errors["name"] = "Name is required"
    
    email = data.get("email")
    if not validate_email(email):
        errors["email"] = "Invalid email"
    
    phone = data.get("phone")
    if phone and not validate_phone(phone):
        errors["phone"] = "Invalid phone number"
    
    age = data.get("age")
    if age and not validate_age(age):
        errors["age"] = "Invalid age"
    
    return errors

# টেস্ট
user_data = {
    "name": "John",
    "email": "john@example.com",
    "phone": "01712345678",
    "age": 25
}
errors = validate_user(user_data)
if errors:
    print("Validation errors:", errors)
else:
    print("User data is valid!")
```

---

───────────

📝 সারাংশ (Summary)

· Function হলো কোডের একটি পুনরায় ব্যবহারযোগ্য ব্লক
· def দিয়ে Function তৈরি করা হয়
· Parameters Function-এ ইনপুট নেয়
· return Function থেকে মান ফেরত দেয়
· *args অনির্দিষ্ট সংখ্যক Positional Argument
· kwargs অনির্দিষ্ট সংখ্যক Keyword Argument
· Lambda Functions ছোট, অনামী Function
· Docstrings Function-এর ডকুমেন্টেশন
· Scope Local vs Global
· Nested Functions Function-এর ভিতরে Function
· Recursion Function নিজেকে কল করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Function-এ return ভুলে যাওয়া return দিতে হবে
Mutable Default Parameter None ব্যবহার করুন
Global Variable পরিবর্তন করতে ভুলে যাওয়া global ব্যবহার করুন
Recursion-এ Base Case ভুলে যাওয়া Base Case দিতে হবে
return-এর পর কোড লেখা return-এর পর কোড চালায় না

---

💡 পেশাদার টিপস (Professional Tips)

১. অর্থপূর্ণ নাম দিন: Function-এর নাম কাজ বুঝিয়ে দিন।

```python
# ❌ খারাপ
def f(x, y):
    return x + y

# ✅ ভালো
def add_numbers(a, b):
    return a + b
```

২. Type Hints ব্যবহার করুন: Function-এর প্যারামিটার ও রিটার্ন টাইপ উল্লেখ করুন।

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

৩. Docstring লিখুন: প্রতিটি Function-এর ডকুমেন্টেশন লিখুন।

---

🏋️ ব্যায়াম (Exercises)

১. একটি Function তৈরি করুন যা দুটি সংখ্যার যোগফল রিটার্ন করে।

২. একটি Function তৈরি করুন যা একটি নাম নিয়ে "Hello, {name}!" প্রিন্ট করে।

৩. একটি Function তৈরি করুন যা একটি লিস্টের গড় রিটার্ন করে।

৪. একটি Function তৈরি করুন যা একটি সংখ্যার ফ্যাক্টরিয়াল রিটার্ন করে (Recursive)।

৫. একটি Lambda Function তৈরি করুন যা একটি সংখ্যার বর্গ রিটার্ন করে।

৬. একটি Function তৈরি করুন যা *args ব্যবহার করে সব সংখ্যার যোগফল রিটার্ন করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: টাস্ক ম্যানেজার

```python
# Task Manager with Functions
tasks = []

def add_task(title, description="", priority="medium"):
    task = {
        "id": len(tasks) + 1,
        "title": title,
        "description": description,
        "priority": priority,
        "completed": False
    }
    tasks.append(task)
    return task

def get_task(task_id):
    for task in tasks:
        if task["id"] == task_id:
            return task
    return None

def update_task(task_id, **kwargs):
    task = get_task(task_id)
    if task:
        for key, value in kwargs.items():
            if key in task:
                task[key] = value
        return task
    return None

def delete_task(task_id):
    for i, task in enumerate(tasks):
        if task["id"] == task_id:
            return tasks.pop(i)
    return None

def complete_task(task_id):
    return update_task(task_id, completed=True)

def get_all_tasks():
    return tasks

def get_active_tasks():
    return [task for task in tasks if not task["completed"]]

def get_completed_tasks():
    return [task for task in tasks if task["completed"]]

def print_tasks(task_list=None):
    if task_list is None:
        task_list = tasks
    if not task_list:
        print("No tasks found!")
        return
    for task in task_list:
        status = "✅" if task["completed"] else "⏳"
        print(f"{task['id']}. {status} {task['title']} [{task['priority']}]")
        if task["description"]:
            print(f"   {task['description']}")

# টেস্ট
add_task("Learn Python", "Complete Python tutorial", "high")
add_task("Learn Django", "Complete Django tutorial", "high")
add_task("Build Project", "Build a Django project", "medium")
add_task("Write Documentation", "Write project documentation", "low")

print("All Tasks:")
print_tasks()

complete_task(1)

print("\nActive Tasks:")
print_tasks(get_active_tasks())

print("\nCompleted Tasks:")
print_tasks(get_completed_tasks())
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Functions:

Skillion একটি Django প্রকল্প। Django-তে Functions ব্যবহার করা হয়:

১. View Functions:

```python
# views.py
def course_list(request):
    courses = Course.objects.filter(is_active=True)
    return render(request, 'courses/list.html', {'courses': courses})

def course_detail(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    return render(request, 'courses/detail.html', {'course': course})
```

২. Utility Functions:

```python
# utils.py
from django.utils.text import slugify
import uuid

def generate_unique_slug(title, model):
    """Generate a unique slug for a model instance."""
    slug = slugify(title)
    if not slug:
        slug = str(uuid.uuid4())[:8]
    
    # Check for uniqueness
    while model.objects.filter(slug=slug).exists():
        slug = f"{slug}-{uuid.uuid4().hex[:4]}"
    
    return slug

def calculate_course_progress(student, course):
    """Calculate a student's progress in a course."""
    total_lessons = course.lessons.count()
    if total_lessons == 0:
        return 0
    
    completed_lessons = student.completed_lessons.filter(lesson__course=course).count()
    return (completed_lessons / total_lessons) * 100
```

৩. Helper Functions:

```python
# helpers.py
def get_user_dashboard_data(user):
    """Get all data needed for the user dashboard."""
    if user.is_teacher:
        courses = Course.objects.filter(teacher=user)
        students = Student.objects.filter(courses__in=courses).distinct()
        enrollments = Enrollment.objects.filter(course__in=courses)
        return {
            'courses': courses,
            'students': students,
            'enrollments': enrollments,
        }
    else:
        enrollments = Enrollment.objects.filter(student=user.student)
        courses = [e.course for e in enrollments]
        return {
            'enrollments': enrollments,
            'courses': courses,
        }
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Python-এ Function কী?

উত্তর: Function হলো কোডের একটি পুনরায় ব্যবহারযোগ্য ব্লক যা একটি নির্দিষ্ট কাজ করে। def কীওয়ার্ড দিয়ে তৈরি করা হয়।

---

প্রশ্ন ২: return এবং print-এর মধ্যে পার্থক্য কী?

উত্তর: return Function থেকে মান ফেরত দেয় (Return) এবং Function শেষ করে। print শুধু স্ক্রিনে দেখায় (Display) কিন্তু মান ফেরত দেয় না।

---

প্রশ্ন ৩: *args এবং **kwargs কী?

উত্তর: *args অনির্দিষ্ট সংখ্যক Positional Argument নেয় (Tuple)। **kwargs অনির্দিষ্ট সংখ্যক Keyword Argument নেয় (Dictionary)।

---

প্রশ্ন ৪: Lambda Function কী?

উত্তর: Lambda Function হলো একটি ছোট, অনামী Function যা একটি লাইনে লেখা যায়। সিনট্যাক্স: lambda arguments: expression

---

প্রশ্ন ৫: Local এবং Global Variable-এর মধ্যে পার্থক্য কী?

উত্তর: Local Variable Function-এর ভিতরে কাজ করে, Global Variable সব জায়গায় কাজ করে। Local Variable Function-এর বাইরে অ্যাক্সেস করা যায় না।

---

প্রশ্ন ৬: Recursion কী?

উত্তর: Recursion হলো যখন একটি Function নিজেকে কল করে। Base Case থাকতে হবে, নাহলে Infinite Recursion হয়।

---

প্রশ্ন ৭: Docstring কী?

উত্তর: Docstring হলো Function-এর ডকুমেন্টেশন। ট্রিপল কোটেশনের মধ্যে Function-এর প্রথম লাইনে লেখা হয়। help() দিয়ে দেখা যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 22 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই