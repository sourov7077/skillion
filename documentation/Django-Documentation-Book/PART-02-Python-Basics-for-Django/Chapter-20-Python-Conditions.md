অধ্যায় ২০: Python Conditions (if-elif-else)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Operators সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Conditions (শর্ত) সম্পর্কে জানবো। Conditions হলো প্রোগ্রামিংয়ের সবচেয়ে গুরুত্বপূর্ণ ধারণাগুলোর একটি। এগুলি দিয়ে আমরা প্রোগ্রামকে সিদ্ধান্ত (Decision) নিতে শেখাই—কোন শর্ত সত্য হলে কী করবে, মিথ্যা হলে কী করবে। Django-তে Conditions ব্যাপকভাবে ব্যবহৃত হয়—ভিউতে শর্ত চেক, টেমপ্লেটে শর্ত, ফর্ম ভ্যালিডেশন—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Conditions সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Conditions কী এবং কেন এটি দরকার
• if স্টেটমেন্ট
• if-else স্টেটমেন্ট
• if-elif-else স্টেটমেন্ট
• Nested Conditions (ভিতরে শর্ত)
• Multiple Conditions (একাধিক শর্ত)
• Truthy এবং Falsy Values
• Short-hand if (Ternary Operator)
• Conditions-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২০.১ Conditions কী?

২০.১.১ Conditions-এর সংজ্ঞা

Condition (শর্ত) হলো একটি এক্সপ্রেশন (Expression) যা True বা False রিটার্ন করে। এর উপর ভিত্তি করে প্রোগ্রাম সিদ্ধান্ত নেয়—কোন কোড চালাবে আর কোনটি চালাবে না।

সহজ ভাষায়: Condition হলো একটি প্রশ্ন যার উত্তর হয় হ্যাঁ (True) বা না (False)। এই উত্তরের উপর ভিত্তি করে প্রোগ্রাম সিদ্ধান্ত নেয়।

২০.১.২ Conditions-এর সাদৃশ্য (Analogy)

Conditions বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি রাস্তার মোড়ে দাঁড়িয়ে আছেন। সামনে একটি ট্রাফিক সিগন্যাল আছে। যদি সিগন্যাল সবুজ হয়, আপনি এগিয়ে যান। যদি লাল হয়, আপনি থামেন।

Conditions ঠিক তেমনই—শর্ত (সিগন্যাল) এর উপর ভিত্তি করে সিদ্ধান্ত (এগিয়ে যাওয়া বা থামা) নেওয়া হয়।

২০.১.৩ Conditions-এর প্রকারভেদ

```
Python Conditions
│
├── if
├── if-else
├── if-elif-else
├── Nested if
├── Ternary Operator (শর্ট-হ্যান্ড if)
└── Match Case (Python 3.10+)
```

---

২০.2 if স্টেটমেন্ট

২০.২.১ if স্টেটমেন্ট-এর সিনট্যাক্স

```python
if condition:
    # condition True হলে এই কোড চালাবে
    statement(s)
```

২০.২.২ if স্টেটমেন্ট-এর উদাহরণ

```python
age = 18

if age >= 18:
    print("You are an adult")
    print("You can vote")
    print("You can drive")
```

২০.২.৩ if স্টেটমেন্ট-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: age = 18
─────────────────────────
🔍 উদ্দেশ্য: বয়স সংরক্ষণ করার জন্য
⚙️ কী করে: age ভেরিয়েবলে ১৮ মান সংরক্ষণ করে
⚠️ না থাকলে: তুলনা করা যেত না

───────────
Line 2: if age >= 18:
─────────────────────────
🔍 উদ্দেশ্য: বয়স ১৮ বা তার বেশি কিনা চেক করার জন্য
⚙️ কী করে: age >= 18 এক্সপ্রেশন চেক করে (True/False)
⚠️ না থাকলে: কোনো শর্ত চেক হতো না
🧠 Internal: Python age >= 18 চেক করে। True হলে ব্লক চালায়, False হলে স্কিপ করে।

───────────
Word 1: if
━━━━━━━━━━━━━━━
অর্থ: "যদি"
উদ্দেশ্য: শর্ত শুরু করার জন্য
Grammar: if condition:
Python কেন ব্যবহার করে: শর্ত চেক করার জন্য

───────────
Word 2: age >= 18
━━━━━━━━━━━━━━━━━━━
অর্থ: বয়স ১৮ বা তার বেশি
উদ্দেশ্য: শর্ত নির্ধারণ করার জন্য
Grammar: Comparison Operator

───────────
Word 3: :
━━━━━━━━━━━━━━━
অর্থ: কোলন
উদ্দেশ্য: ব্লক শুরু করার জন্য
Grammar: শর্তের পর কোলন দিতে হয়

───────────
Lines 3-5: print(...)
─────────────────────────
🔍 উদ্দেশ্য: বার্তা দেখানোর জন্য
⚙️ কী করে: টেক্সট প্রিন্ট করে
⚠️ না থাকলে: কিছুই প্রিন্ট হতো না
Indentation: ৪টি স্পেস (গুরুত্বপূর্ণ!)

২০.২.4 if স্টেটমেন্ট-এর আরও উদাহরণ

```python
# সংখ্যা চেক
num = 5
if num > 0:
    print("Positive number")

# স্ট্রিং চেক
name = "John"
if name == "John":
    print("Hello John!")

# বুলিয়ান চেক
is_active = True
if is_active:
    print("User is active")

# লিস্ট খালি কিনা চেক
items = []
if items:  # খালি লিস্ট False
    print("Items found")
else:
    print("No items")
```

---

২০.3 if-else স্টেটমেন্ট

২০.৩.১ if-else স্টেটমেন্ট-এর সিনট্যাক্স

```python
if condition:
    # condition True হলে এই কোড চালাবে
    statement(s)
else:
    # condition False হলে এই কোড চালাবে
    statement(s)
```

২০.৩.২ if-else স্টেটমেন্ট-এর উদাহরণ

```python
age = 16

if age >= 18:
    print("You are an adult")
    print("You can vote")
else:
    print("You are a minor")
    print("You cannot vote")
```

২০.৩.৩ if-else স্টেটমেন্ট-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: age = 16
─────────────────────────
🔍 উদ্দেশ্য: বয়স সংরক্ষণ করার জন্য
⚙️ কী করে: age ভেরিয়েবলে ১৬ মান সংরক্ষণ করে

───────────
Line 2: if age >= 18:
─────────────────────────
🔍 উদ্দেশ্য: বয়স ১৮ বা তার বেশি কিনা চেক করার জন্য
⚙️ কী করে: age >= 18 চেক করে
⚠️ না থাকলে: শর্ত চেক হতো না
🧠 Internal: Python age >= 18 চেক করে। ১৬ >= ১৮ → False, তাই else ব্লকে যায়।

───────────
Lines 3-4: print(...)
─────────────────────────
🔍 উদ্দেশ্য: বার্তা দেখানোর জন্য
⚙️ কী করে: টেক্সট প্রিন্ট করে
⚠️ না থাকলে: এই অংশ স্কিপ হয় (যায় না)

───────────
Line 5: else:
─────────────────────────
🔍 উদ্দেশ্য: False শর্তের জন্য ব্লক শুরু করার জন্য
⚙️ কী করে: if-এর শর্ত False হলে এই ব্লক চালায়
⚠️ না থাকলে: False হলে কিছুই হতো না

───────────
Lines 6-7: print(...)
─────────────────────────
🔍 উদ্দেশ্য: বার্তা দেখানোর জন্য
⚙️ কী করে: টেক্সট প্রিন্ট করে
⚠️ না থাকলে: এই অংশ স্কিপ হয় (যায় না)

২০.৩.4 if-else স্টেটমেন্ট-এর আরও উদাহরণ

```python
# জোড়/বিজোড় চেক
num = 7
if num % 2 == 0:
    print(f"{num} is even")
else:
    print(f"{num} is odd")

# পাসওয়ার্ড চেক
password = "secret123"
if len(password) >= 8:
    print("Password is strong")
else:
    print("Password is weak")

# লগইন চেক
username = "admin"
password = "admin123"
if username == "admin" and password == "admin123":
    print("Login successful")
else:
    print("Login failed")
```

---

২০.4 if-elif-else স্টেটমেন্ট

২০.৪.১ if-elif-else স্টেটমেন্ট-এর সিনট্যাক্স

```python
if condition1:
    # condition1 True হলে এই কোড চালাবে
    statement(s)
elif condition2:
    # condition1 False এবং condition2 True হলে এই কোড চালাবে
    statement(s)
elif condition3:
    # condition1, condition2 False এবং condition3 True হলে এই কোড চালাবে
    statement(s)
else:
    # সব শর্ত False হলে এই কোড চালাবে
    statement(s)
```

২০.৪.২ if-elif-else স্টেটমেন্ট-এর উদাহরণ

```python
score = 85

if score >= 90:
    grade = "A"
    print(f"Grade: {grade} - Excellent!")
elif score >= 80:
    grade = "B"
    print(f"Grade: {grade} - Very Good!")
elif score >= 70:
    grade = "C"
    print(f"Grade: {grade} - Good!")
elif score >= 60:
    grade = "D"
    print(f"Grade: {grade} - Fair")
else:
    grade = "F"
    print(f"Grade: {grade} - Fail")
```

২০.৪.৩ if-elif-else স্টেটমেন্ট-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: score = 85
─────────────────────────
🔍 উদ্দেশ্য: স্কোর সংরক্ষণ করার জন্য
⚙️ কী করে: score ভেরিয়েবলে ৮৫ মান সংরক্ষণ করে

───────────
Line 2: if score >= 90:
─────────────────────────
🔍 উদ্দেশ্য: স্কোর ৯০ বা তার বেশি কিনা চেক করার জন্য
⚙️ কী করে: score >= 90 চেক করে
🧠 Internal: ৮৫ >= ৯০ → False, তাই পরবর্তী শর্তে যায়

───────────
Lines 3-4: grade = "A" ...
─────────────────────────
🔍 উদ্দেশ্য: গ্রেড নির্ধারণ ও দেখানোর জন্য
⚠️ না থাকলে: এই অংশ স্কিপ হয়

───────────
Line 5: elif score >= 80:
─────────────────────────
🔍 উদ্দেশ্য: স্কোর ৮০ বা তার বেশি কিনা চেক করার জন্য
⚙️ কী করে: score >= 80 চেক করে
🧠 Internal: ৮৫ >= ৮০ → True, তাই এই ব্লক চালায়

───────────
Lines 6-7: grade = "B" ...
─────────────────────────
🔍 উদ্দেশ্য: গ্রেড নির্ধারণ ও দেখানোর জন্য
⚙️ কী করে: প্রিন্ট করে

───────────
Lines 8-11: অন্যান্য elif
─────────────────────────
🔍 উদ্দেশ্য: অন্যান্য শর্ত চেক করার জন্য
⚠️ না থাকলে: True পাওয়ার পর আর চেক করে না

───────────
Lines 12-13: else:
─────────────────────────
🔍 উদ্দেশ্য: সব শর্ত False হলে চালানোর জন্য
⚠️ না থাকলে: কোনো শর্ত না মিললে কিছুই হতো না

২০.৪.4 if-elif-else স্টেটমেন্ট-এর আরও উদাহরণ

```python
# দিনের সময়
hour = 14

if hour < 12:
    print("Good morning")
elif hour < 17:
    print("Good afternoon")
elif hour < 21:
    print("Good evening")
else:
    print("Good night")

# বয়স ক্যাটেগরি
age = 25

if age < 0:
    print("Invalid age")
elif age < 13:
    print("Child")
elif age < 18:
    print("Teenager")
elif age < 60:
    print("Adult")
else:
    print("Senior")

# ক্যালকুলেটর
num1 = 10
num2 = 5
operator = "+"

if operator == "+":
    result = num1 + num2
elif operator == "-":
    result = num1 - num2
elif operator == "*":
    result = num1 * num2
elif operator == "/":
    if num2 != 0:
        result = num1 / num2
    else:
        result = "Error: Division by zero"
else:
    result = "Invalid operator"

print(f"{num1} {operator} {num2} = {result}")
```

---

২০.5 Nested Conditions (ভিতরে শর্ত)

২০.৫.১ Nested Conditions কী?

Nested Conditions হলো একটি Condition-এর ভিতরে আরেকটি Condition। অর্থাৎ, একটি if-এর ব্লকের ভিতরে আরেকটি if ব্যবহার করা।

২০.৫.২ Nested Conditions-এর উদাহরণ

```python
age = 25
is_student = True

if age >= 18:
    print("You are an adult")
    
    if is_student:
        print("You are a student")
        if age < 26:
            print("You qualify for student discount")
        else:
            print("You don't qualify for student discount")
    else:
        print("You are not a student")
else:
    print("You are a minor")
```

২০.৫.৩ Nested Conditions-এর আরও উদাহরণ

```python
# লগইন সিস্টেম
username = "admin"
password = "admin123"
is_active = True

if username == "admin":
    if password == "admin123":
        if is_active:
            print("Login successful")
        else:
            print("Account is deactivated")
    else:
        print("Invalid password")
else:
    print("User not found")

# গ্রেড ক্যালকুলেটর
score = 85
attendance = 90

if score >= 60:
    if attendance >= 75:
        print("Pass")
        if score >= 90:
            print("Grade: A")
        elif score >= 80:
            print("Grade: B")
        elif score >= 70:
            print("Grade: C")
        else:
            print("Grade: D")
    else:
        print("Fail - Attendance low")
else:
    print("Fail - Score low")
```

---

২০.6 Multiple Conditions (একাধিক শর্ত)

২০.৬.১ Logical Operators দিয়ে একাধিক শর্ত

```python
age = 25
income = 50000
credit_score = 750

# AND (সব শর্ত সত্য হতে হবে)
if age >= 18 and income >= 30000 and credit_score >= 700:
    print("Loan approved")
else:
    print("Loan denied")

# OR (অন্তত একটি শর্ত সত্য)
if age < 18 or income < 30000 or credit_score < 700:
    print("Loan denied")
else:
    print("Loan approved")
```

২০.৬.২ একাধিক শর্তের উদাহরণ

```python
# ইউজার ভ্যালিডেশন
username = "john_doe"
email = "john@example.com"
password = "SecurePass123"

if len(username) >= 3 and len(username) <= 20:
    print("Username valid")
else:
    print("Username must be 3-20 characters")

if "@" in email and "." in email:
    print("Email valid")
else:
    print("Email invalid")

if len(password) >= 8 and any(c.isupper() for c in password) and any(c.islower() for c in password):
    print("Password valid")
else:
    print("Password must be 8+ chars with uppercase and lowercase")

# ডিসকাউন্ট চেক
is_member = True
cart_total = 150
is_weekend = False

if is_member and cart_total >= 100:
    discount = 20
elif is_member:
    discount = 10
elif is_weekend:
    discount = 5
else:
    discount = 0

print(f"Discount: {discount}%")
print(f"Total after discount: ${cart_total * (1 - discount/100):.2f}")
```

---

২০.7 Truthy এবং Falsy Values

২০.৭.১ Truthy এবং Falsy Values

Python-এ কিছু মান True এবং কিছু False হিসেবে বিবেচিত হয়।

```python
# Falsy Values (False হিসেবে বিবেচিত)
print(bool(0))          # False
print(bool(0.0))        # False
print(bool(""))         # False
print(bool([]))         # False
print(bool(()))         # False
print(bool({}))         # False
print(bool(set()))      # False
print(bool(None))       # False

# Truthy Values (True হিসেবে বিবেচিত)
print(bool(1))          # True
print(bool(-5))         # True
print(bool(3.14))       # True
print(bool("Hello"))    # True
print(bool(" "))        # True
print(bool([1, 2]))     # True
print(bool({"a": 1}))   # True
print(bool({1, 2}))     # True
```

২০.৭.২ Truthy/Falsy ব্যবহার

```python
# ফাঁকা চেক
name = ""
if name:  # Empty string → False
    print(f"Hello, {name}")
else:
    print("Name is required")

# লিস্ট খালি কিনা চেক
items = []
if items:  # Empty list → False
    print(f"Found {len(items)} items")
else:
    print("No items found")

# ডিকশনারি খালি কিনা চেক
data = {}
if data:  # Empty dict → False
    print(f"Data: {data}")
else:
    print("No data available")

# None চেক
user = None
if user:  # None → False
    print(f"User: {user}")
else:
    print("User not found")
```

---

২০.8 Short-hand if (Ternary Operator)

২০.৮.১ Ternary Operator-এর সিনট্যাক্স

```python
value_if_true if condition else value_if_false
```

২০.৮.২ Ternary Operator-এর উদাহরণ

```python
# বেসিক
age = 18
status = "Adult" if age >= 18 else "Minor"
print(status)  # Adult

# সংখ্যা চেক
num = 5
result = "Positive" if num > 0 else "Negative or Zero"
print(result)  # Positive

# লিস্ট খালি কিনা
items = [1, 2, 3]
message = "Has items" if items else "No items"
print(message)  # Has items

# Nested Ternary (সাবধান!)
score = 85
grade = "A" if score >= 90 else ("B" if score >= 80 else ("C" if score >= 70 else ("D" if score >= 60 else "F")))
print(grade)  # B
```

২০.৮.৩ if-else vs Ternary Operator

```python
# if-else (লম্বা)
age = 18
if age >= 18:
    status = "Adult"
else:
    status = "Minor"

# Ternary (সংক্ষিপ্ত)
status = "Adult" if age >= 18 else "Minor"

# if-else (লম্বা)
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

# Ternary (সংক্ষিপ্ত)
grade = "A" if score >= 90 else "B" if score >= 80 else "C" if score >= 70 else "D" if score >= 60 else "F"
```

---

২০.9 Conditions-এর ব্যবহারিক উদাহরণ

২০.৯.১ লগইন সিস্টেম

```python
# Login System
users = {
    "admin": {"password": "admin123", "role": "admin"},
    "user": {"password": "user123", "role": "user"},
    "guest": {"password": "guest", "role": "guest"}
}

def login():
    username = input("Enter username: ")
    password = input("Enter password: ")
    
    if username in users:
        if users[username]["password"] == password:
            role = users[username]["role"]
            print(f"Login successful! Role: {role}")
            
            if role == "admin":
                print("Welcome Admin! You have full access.")
            elif role == "user":
                print("Welcome User! You have limited access.")
            else:
                print("Welcome Guest! You have read-only access.")
        else:
            print("Invalid password")
    else:
        print("User not found")

# login()
```

২০.৯.২ ক্যালকুলেটর

```python
# Calculator
def calculator():
    try:
        num1 = float(input("Enter first number: "))
        operator = input("Enter operator (+, -, *, /): ")
        num2 = float(input("Enter second number: "))
        
        if operator == "+":
            result = num1 + num2
        elif operator == "-":
            result = num1 - num2
        elif operator == "*":
            result = num1 * num2
        elif operator == "/":
            if num2 != 0:
                result = num1 / num2
            else:
                print("Error: Division by zero")
                return
        else:
            print("Invalid operator")
            return
        
        print(f"{num1} {operator} {num2} = {result}")
    except ValueError:
        print("Invalid input! Please enter numbers.")

# calculator()
```

২০.৯.৩ ডিসকাউন্ট ক্যালকুলেটর

```python
# Discount Calculator
def calculate_discount(price, customer_type, is_member):
    if is_member:
        if customer_type == "student":
            discount = 0.20
        elif customer_type == "senior":
            discount = 0.15
        else:
            discount = 0.10
    else:
        discount = 0.0
    
    # অতিরিক্ত ডিসকাউন্ট
    if price > 1000:
        discount += 0.05
    
    # ক্যাপ
    if discount > 0.30:
        discount = 0.30
    
    final_price = price * (1 - discount)
    return final_price, discount

# টেস্ট
price = 1200
customer_type = "student"
is_member = True

final_price, discount = calculate_discount(price, customer_type, is_member)
print(f"Original Price: ${price}")
print(f"Discount: {discount * 100:.0f}%")
print(f"Final Price: ${final_price:.2f}")
```

---

───────────

📝 সারাংশ (Summary)

· Conditions প্রোগ্রামকে সিদ্ধান্ত নিতে শেখায়
· if - শর্ত সত্য হলে চালায়
· if-else - শর্ত সত্য হলে এক ব্লক, মিথ্যা হলে অন্য ব্লক চালায়
· if-elif-else - একাধিক শর্ত চেক করে
· Nested Conditions - শর্তের ভিতরে শর্ত
· Logical Operators (and, or, not) দিয়ে একাধিক শর্ত
· Truthy/Falsy Values - শর্তে সরাসরি ব্যবহার করা যায়
· Ternary Operator - শর্ট-হ্যান্ড if-else

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
= এবং == গুলিয়ে ফেলা = অ্যাসাইনমেন্ট, == তুলনা
ইন্ডেন্টেশন ভুল ৪টি স্পেস ইন্ডেন্টেশন
কোলন ভুলে যাওয়া শর্তের পর : দিতে হবে
elif এর পরিবর্তে else if elif ব্যবহার করুন
Truthy/Falsy বুঝতে না পারা কোন মান True/False তা জানুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Truthy/Falsy ব্যবহার করুন: if len(items) > 0 এর পরিবর্তে if items ব্যবহার করুন।

```python
# ❌ খারাপ
if len(items) > 0:
    print("Has items")

# ✅ ভালো
if items:
    print("Has items")
```

২. আর্লি রিটার্ন: জটিল নেস্টেড শর্ত এড়াতে আর্লি রিটার্ন ব্যবহার করুন।

```python
# ❌ খারাপ
def process(data):
    if data:
        if data.is_valid():
            if data.is_active():
                return data.process()
    return None

# ✅ ভালো
def process(data):
    if not data:
        return None
    if not data.is_valid():
        return None
    if not data.is_active():
        return None
    return data.process()
```

৩. Ternary Operator ব্যবহার করুন: সহজ শর্তের জন্য।

---

🏋️ ব্যায়াম (Exercises)

১. একটি সংখ্যা জোড় নাকি বিজোড় তা চেক করুন।

২. একটি সংখ্যা ০-এর চেয়ে বড়, ছোট, নাকি সমান তা চেক করুন।

৩. বয়স ইনপুট নিয়ে ক্যাটেগরি নির্ধারণ করুন (Child, Teenager, Adult, Senior)।

৪. তিনটি সংখ্যার মধ্যে বড়টি খুঁজুন।

৫. ইউজারের নাম ও পাসওয়ার্ড চেক করে লগইন করুন।

৬. একটি সংখ্যা প্রাইম কিনা চেক করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ডিসিশন মেকার

```python
# Decision Maker
print("=" * 50)
print("DECISION MAKER")
print("=" * 50)

while True:
    print("\n1. Check Even/Odd")
    print("2. Grade Calculator")
    print("3. Loan Eligibility")
    print("4. Temperature Check")
    print("5. Exit")
    
    choice = input("\nEnter your choice (1-5): ")
    
    if choice == "1":
        num = int(input("Enter a number: "))
        if num % 2 == 0:
            print(f"{num} is even")
        else:
            print(f"{num} is odd")
    
    elif choice == "2":
        score = float(input("Enter score (0-100): "))
        if score >= 90:
            grade = "A"
        elif score >= 80:
            grade = "B"
        elif score >= 70:
            grade = "C"
        elif score >= 60:
            grade = "D"
        else:
            grade = "F"
        print(f"Grade: {grade}")
    
    elif choice == "3":
        age = int(input("Enter age: "))
        income = float(input("Enter monthly income: "))
        if age >= 18 and age <= 65 and income >= 30000:
            print("Loan approved!")
        else:
            print("Loan denied")
    
    elif choice == "4":
        temp = float(input("Enter temperature: "))
        if temp < 0:
            print("Freezing!")
        elif temp < 15:
            print("Cold")
        elif temp < 25:
            print("Warm")
        elif temp < 35:
            print("Hot")
        else:
            print("Very hot!")
    
    elif choice == "5":
        print("Goodbye!")
        break
    
    else:
        print("Invalid choice!")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Conditions:

Skillion একটি Django প্রকল্প। Django-তে Conditions ব্যবহার করা হয়:

১. View-এ Conditions:

```python
# views.py
from django.contrib.auth.decorators import login_required
from django.shortcuts import get_object_or_404, render, redirect

@login_required
def course_detail(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    
    # Check if user is enrolled
    is_enrolled = Enrollment.objects.filter(
        student=request.user.student,
        course=course
    ).exists()
    
    # Check if user is teacher
    is_teacher = request.user == course.teacher
    
    # Check if course is active
    is_active = course.is_active
    
    # Build context
    context = {
        'course': course,
        'is_enrolled': is_enrolled,
        'is_teacher': is_teacher,
        'is_active': is_active,
        'can_access': is_enrolled or is_teacher or not course.is_paid,
    }
    
    return render(request, 'courses/detail.html', context)
```

২. Template-এ Conditions:

```html
<!-- detail.html -->
{% if can_access %}
    <div class="course-content">
        <h1>{{ course.title }}</h1>
        <p>{{ course.description }}</p>
        
        {% if is_teacher %}
            <a href="{% url 'courses:edit' course.id %}" class="btn btn-primary">Edit Course</a>
        {% endif %}
        
        {% if is_enrolled %}
            <a href="{% url 'courses:progress' course.id %}" class="btn btn-success">View Progress</a>
        {% else %}
            {% if course.is_paid %}
                <a href="{% url 'payments:checkout' course.id %}" class="btn btn-warning">Enroll Now</a>
            {% else %}
                <a href="{% url 'courses:enroll' course.id %}" class="btn btn-success">Enroll Free</a>
            {% endif %}
        {% endif %}
    </div>
{% else %}
    <div class="alert alert-warning">
        <p>You need to enroll in this course to access the content.</p>
        <a href="{% url 'payments:checkout' course.id %}" class="btn btn-primary">Enroll Now</a>
    </div>
{% endif %}
```

৩. Model-এ Conditions:

```python
# models.py
class Course(models.Model):
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_active = models.BooleanField(default=True)
    
    def get_status(self):
        if not self.is_active:
            return "Inactive"
        if self.price == 0:
            return "Free"
        return "Paid"
    
    def get_price_display(self):
        if self.price == 0:
            return "Free"
        return f"${self.price}"
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: if-elif-else কীভাবে কাজ করে?

উত্তর: if দিয়ে প্রথম শর্ত চেক করে। সত্য হলে ব্লক চালায় এবং বাকি চেক করে না। মিথ্যা হলে elif-এর শর্ত চেক করে। সবশেষে else চালায় (যদি কোনো শর্ত সত্য না হয়)।

---

প্রশ্ন ২: = এবং ==-এর মধ্যে পার্থক্য কী?

উত্তর: = অ্যাসাইনমেন্ট অপারেটর (মান সংরক্ষণ), == তুলনামূলক অপারেটর (মান সমান কিনা চেক)।

---

প্রশ্ন ৩: Nested Conditions কী?

উত্তর: Nested Conditions হলো শর্তের ভিতরে শর্ত। একটি if-এর ব্লকের ভিতরে আরেকটি if ব্যবহার করা।

---

প্রশ্ন ৪: Truthy এবং Falsy Values কী?

উত্তর: Truthy Values True হিসেবে বিবেচিত হয় (যেমন: 1, "Hello", [1, 2])। Falsy Values False হিসেবে বিবেচিত হয় (যেমন: 0, "", [], {} , None)।

---

প্রশ্ন ৫: Ternary Operator কী?

উত্তর: Ternary Operator হলো শর্ট-হ্যান্ড if-else। সিনট্যাক্স: value_if_true if condition else value_if_false

---

প্রশ্ন ৬: elif এবং else if-এর মধ্যে পার্থক্য কী?

উত্তর: Python-এ elif ব্যবহার করতে হয়, else if কাজ করে না। elif Python-এর কীওয়ার্ড।

---

প্রশ্ন ৭: Conditions-এ ইন্ডেন্টেশন কেন গুরুত্বপূর্ণ?

উত্তর: Python-এ ইন্ডেন্টেশন ব্লক নির্ধারণ করে। সঠিক ইন্ডেন্টেশন না থাকলে কোড কাজ করবে না বা ভুল ফলাফল দেবে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২০ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 20 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২১-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই