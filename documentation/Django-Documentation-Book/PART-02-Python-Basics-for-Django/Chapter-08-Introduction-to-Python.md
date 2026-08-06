অধ্যায় ৮: Introduction to Python

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে Django সম্পর্কে অনেক কিছু জেনেছি—এটি কী, কেন এটি ব্যবহার করবেন, এর ইতিহাস, আর্কিটেকচার, এবং দর্শন। এখন আমরা Django-এর মূল ভাষা Python সম্পর্কে জানবো।

কেন Python জানা দরকার? কারণ Django সম্পূর্ণভাবে Python-এ লেখা। Django শিখতে গেলে Python জানা আবশ্যক। এই অধ্যায় থেকে আমরা Python-এর মৌলিক বিষয়গুলো শিখবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Python কী এবং কেন এটি এত জনপ্রিয়
• Python-এর ইতিহাস ও উদ্ভাবক
• Python-এর বিশেষ বৈশিষ্ট্যসমূহ
• Python ইনস্টল করা ও সেটআপ করা
• Python-এ প্রথম প্রোগ্রাম লেখা
• Python-এর базовой সিনট্যাক্স
• Python-এ কমেন্ট ও ডকস্ট্রিং
• Python-এর ভেরিয়েবল ও ডেটা টাইপ
• Python-এ ইনপুট ও আউটপুট
• Python-এর কন্ট্রোল স্ট্রাকচার
• Python-এ ফাংশন
• Python-এ মডিউল ও প্যাকেজ

───────────

৮.১ Python কী?

৮.১.১ Python-এর সংজ্ঞা

Python হলো একটি হাই-লেভেল (High-Level), ইন্টারপ্রিটেড (Interpreted), জেনারেল-পারপাস (General-Purpose) প্রোগ্রামিং ভাষা।

এই কথাগুলো ভেঙে দেখা যাক:

হাই-লেভেল (High-Level): মানে এটি মানুষের পড়তে ও বুঝতে সহজ। এটি ইংরেজি ভাষার মতো। নিচু-স্তরের (Low-Level) ভাষার মতো মেমোরি বা হার্ডওয়্যার নিয়ে ভাবতে হয় না।

ইন্টারপ্রিটেড (Interpreted): মানে Python কোড সরাসরি চালানো যায়। কম্পাইল (Compile) করতে হয় না। আপনি কোড লিখে সাথে সাথে চালাতে পারেন।

জেনারেল-পারপাস (General-Purpose): মানে Python সব ধরনের কাজে ব্যবহার করা যায়—ওয়েব ডেভেলপমেন্ট, ডেটা সায়েন্স, এআই, অটোমেশন, গেম ডেভেলপমেন্ট—সবকিছু।

৮.১.২ Python-এর একটি সাদৃশ্য (Analogy)

Python বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি রেস্টুরেন্টে কাজ করেন। আপনার কাজ হলো অর্ডার নেওয়া এবং রান্নাঘরে পৌঁছে দেওয়া।

নিচু-স্তরের ভাষা (যেমন Assembly): আপনাকে প্রতিটি কাজের জন্য খুব ছোট ছোট নির্দেশনা দিতে হবে। যেমন: "ডান পা ২ ইঞ্চি সামনে নাও, বাম হাত ৩০ ডিগ্রি ঘুরাও, আঙুল দিয়ে প্লেটটি ধরো..."—এটি খুব কঠিন ও সময়সাপেক্ষ।

হাই-লেভেল ভাষা (যেমন Python): আপনাকে বলা হয়: "অর্ডার নাও এবং রান্নাঘরে দাও"—এটি সহজ ও দ্রুত।

Python হলো সেই হাই-লেভেল ভাষা যা আপনাকে কম কোডে বেশি কাজ করতে দেয়।

৮.১.৩ Python-এর বিশেষ বৈশিষ্ট্য

Python-এর কিছু অনন্য বৈশিষ্ট্য রয়েছে:

বৈশিষ্ট্য বিবরণ
সহজ সিনট্যাক্স ইংরেজির মতো, পড়তে ও বুঝতে সহজ
ইন্টারপ্রিটেড কোড লিখে সাথে সাথে চালানো যায়
ডায়নামিক টাইপিং ভেরিয়েবলের টাইপ আগে থেকে বলে দিতে হয় না
অটোমেটিক মেমোরি ম্যানেজমেন্ট মেমোরি নিজেই ম্যানেজ হয়
পোর্টেবল Windows, Mac, Linux—সব জায়গায় চলে
বিশাল স্ট্যান্ডার্ড লাইব্রেরি অনেক কাজের জন্য রেডিমেড কোড
ওপেন সোর্স বিনামূল্যে, সোর্স কোড দেখা যায়
বৃহৎ কমিউনিটি সাহায্য পাওয়া সহজ

---

৮.২ Python-এর ইতিহাস

৮.২.১ Guido van Rossum

Python তৈরি করেছিলেন Guido van Rossum (গুইডো ভ্যান রোসুম), একজন ডাচ প্রোগ্রামার।

Guido van Rossum সম্পর্কে:

· জন্ম: ১৯৫৬, নেদারল্যান্ডস
· পড়াশোনা: Amsterdam University
· কাজ: Google, Dropbox-এ কাজ করেছেন
· বর্তমানে: Microsoft-এ কাজ করেন

৮.২.২ Python-এর জন্ম

১৯৮৯ সালের ডিসেম্বরে, Guido van Rossum Python-এর কাজ শুরু করেন। তখন তিনি CWI (Centrum Wiskunde & Informatica)-তে কাজ করতেন।

কেন Python তৈরি করলেন?
Guido van Rossum ABC ভাষা নিয়ে কাজ করতেন। তিনি ABC-র মতো একটি ভাষা তৈরি করতে চেয়েছিলেন যা:

· পড়তে সহজ হবে
· লিখতে সহজ হবে
· ব্যবহারে মজার হবে

নামকরণ:
Python-এর নামকরণ করা হয়েছে ব্রিটিশ কমেডি গ্রুপ "Monty Python"-এর নামে। Guido van Rossum Monty Python-এর বড় ফ্যান ছিলেন।

৮.২.৩ Python-এর সময়রেখা

সাল ঘটনা
১৯৮৯ Python-এর কাজ শুরু
১৯৯১ Python 0.9.0 (প্রথম পাবলিক রিলিজ)
১৯৯৪ Python 1.0
২০০০ Python 2.0
২০০৮ Python 3.0 (বড় পরিবর্তন)
২০২০ Python 2.7 শেষ (সাপোর্ট বন্ধ)

Python 2 vs Python 3:
Python 2 এবং Python 3-এর মধ্যে অনেক পার্থক্য আছে। Python 3-এ কিছু সিনট্যাক্স পরিবর্তন করা হয়েছে যা Python 2-এর সাথে সামঞ্জস্যপূর্ণ নয়। ২০২০ সালের পর Python 2 আর সাপোর্ট করা হয় না। আমরা সবাই Python 3 ব্যবহার করি।

---

৮.৩ Python ইনস্টল করা

৮.৩.১ কেন Python ইনস্টল করবেন?

Django ব্যবহার করতে হলে Python ইনস্টল করতে হবে। কারণ Django Python-এ লেখা এবং Python পরিবেশে চলে।

৮.৩.২ Python ডাউনলোড করা

Python ডাউনলোড করতে:
১. https://www.python.org/downloads/ এ যান
২. আপনার অপারেটিং সিস্টেম অনুযায়ী লেটেস্ট ভার্সন ডাউনলোড করুন
৩. ইনস্টলার চালান

৮.৩.৩ Windows-এ Python ইনস্টল করা

ধাপ ১: Python ডাউনলোড করুন

· python.org থেকে Windows Installer ডাউনলোড করুন

ধাপ ২: ইনস্টলার চালান

· ডাউনলোড করা .exe ফাইল চালান
· "Add Python to PATH" চেক করুন (এটি খুবই গুরুত্বপূর্ণ!)
· "Install Now" ক্লিক করুন

ধাপ ৩: চেক করা

· Command Prompt (cmd) খুলুন
· টাইপ করুন: python --version
· যদি Python ভার্সন দেখায়, তাহলে ইনস্টল সফল হয়েছে

৮.৩.৪ Mac-এ Python ইনস্টল করা

Mac-এ Python সাধারণত আগে থেকেই ইনস্টল থাকে। কিন্তু লেটেস্ট ভার্সন দরকার হলে:

পদ্ধতি ১: python.org থেকে

· python.org থেকে Mac Installer ডাউনলোড করুন
· ইনস্টলার চালান

পদ্ধতি ২: Homebrew ব্যবহার করে

```bash
brew install python
```

চেক করা:

```bash
python3 --version
```

৮.৩.৫ Linux-এ Python ইনস্টল করা

Ubuntu/Debian:

```bash
sudo apt update
sudo apt install python3
sudo apt install python3-pip
```

Fedora:

```bash
sudo dnf install python3
sudo dnf install python3-pip
```

চেক করা:

```bash
python3 --version
```

---

৮.৪ Python-এ প্রথম প্রোগ্রাম

৮.৪.১ "Hello, World!"

প্রোগ্রামিংয়ের ঐতিহ্য হলো প্রথম প্রোগ্রামে "Hello, World!" লেখা। চলুন আমরা করি।

ধাপ ১: একটি টেক্সট এডিটর খুলুন (Notepad, VS Code, PyCharm, ইত্যাদি)

ধাপ ২: নিচের কোডটি লিখুন:

```python
print("Hello, World!")
```

ধাপ ৩: ফাইলটি hello.py নামে সেভ করুন

ধাপ ৪: Terminal/Command Prompt খুলুন এবং ফাইলটি চালান:

```bash
python hello.py
# অথবা Windows-এ:
python hello.py
# অথবা Mac/Linux-এ:
python3 hello.py
```

আউটপুট:

```
Hello, World!
```

৮.৪.২ "Hello, World!"-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: print("Hello, World!")
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
এই লাইনটি স্ক্রিনে কিছু দেখানোর জন্য। এটি আমাদের প্রথম প্রোগ্রামের আউটপুট তৈরি করে।

⚙️ এই লাইন কী করে (What this line does):
এটি print() ফাংশনকে কল করে, যা "Hello, World!" টেক্সটটি স্ক্রিনে প্রিন্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
প্রোগ্রামটি কিছুই দেখাত না। কোনো আউটপুট থাকত না।

🧠 Python Internal Behaviour:
Python এই লাইনটি পড়ে:

1. print ফাংশনটি খোঁজে
2. "Hello, World!" স্ট্রিংটি মেমোরিতে সংরক্ষণ করে
3. print() ফাংশনটি কল করে
4. print() ফাংশন স্ট্রিংটি stdout-এ পাঠায়
5. টার্মিনালে আউটপুট দেখায়

───────────
Word 1: print
━━━━━━━━━━━━━━━
অর্থ: "মুদ্রণ করা" বা "ছাপানো"
উদ্দেশ্য: স্ক্রিনে কিছু দেখানো
Grammar: print(expression)
Python কেন ব্যবহার করে: ডিবাগিং ও আউটপুট দেখানোর জন্য
উদাহরণ: print("Hello"), print(5+3), print(my_variable)

───────────
Word 2: (
━━━━━━━━━━━━━━━
অর্থ: বন্ধনী খোলা
উদ্দেশ্য: ফাংশনের আর্গুমেন্ট শুরু করা
Grammar: ফাংশনের নামের পর বন্ধনী দিতে হয়
Python কেন ব্যবহার করে: ফাংশন কল করার জন্য

───────────
Word 3: "Hello, World!"
━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: একটি স্ট্রিং (টেক্সট)
উদ্দেশ্য: প্রিন্ট করার জন্য টেক্সট
Grammar: ডাবল কোটেশন বা সিঙ্গেল কোটেশনের মধ্যে লিখতে হয়
Python কেন ব্যবহার করে: টেক্সট ডেটা সংরক্ষণের জন্য
উদাহরণ: "Hello", 'World', "123"

───────────
Word 4: )
━━━━━━━━━━━━━━━
অর্থ: বন্ধনী বন্ধ
উদ্দেশ্য: ফাংশনের আর্গুমেন্ট শেষ করা
Grammar: ফাংশনের আর্গুমেন্ট শেষে বন্ধনী দিতে হয়
Python কেন ব্যবহার করে: ফাংশন কল শেষ করার জন্য

---

৮.৫ Python-এর বেসিক সিনট্যাক্স

৮.৫.১ ইন্ডেন্টেশন (Indentation)

Python-এ ইন্ডেন্টেশন (স্পেস বা ট্যাব) খুবই গুরুত্বপূর্ণ। এটি কোডের ব্লক নির্ধারণ করে।

ভুল ইন্ডেন্টেশন:

```python
if 5 > 2:
print("Five is greater than two")  # ❌ ইন্ডেন্টেশন ভুল
```

সঠিক ইন্ডেন্টেশন:

```python
if 5 > 2:
    print("Five is greater than two")  # ✅ সঠিক ইন্ডেন্টেশন
```

নিয়ম:

· প্রতিটি ব্লকের জন্য ৪টি স্পেস ব্যবহার করুন (সাধারণত)
· ট্যাবের পরিবর্তে স্পেস ব্যবহার করা ভালো
· একই ফাইলে ট্যাব ও স্পেস মিশাবেন না

৮.৫.২ কমেন্ট (Comment)

কমেন্ট হলো কোডের সেই অংশ যা Python চালায় না। এটি শুধু মানুষের পড়ার জন্য।

সিঙ্গেল লাইন কমেন্ট:

```python
# এটি একটি কমেন্ট
print("Hello")  # এটি লাইনের শেষে কমেন্ট
```

মাল্টি-লাইন কমেন্ট:

```python
"""
এটি একটি মাল্টি-লাইন কমেন্ট।
এখানে অনেক লাইন লেখা যায়।
Python এটি ইগনোর করে।
"""
```

৮.৫.৩ ডকস্ট্রিং (Docstring)

ডকস্ট্রিং হলো বিশেষ ধরনের কমেন্ট যা ফাংশন, ক্লাস, বা মডিউলের ডকুমেন্টেশন হিসেবে ব্যবহৃত হয়।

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
```

---

৮.৬ Python-এ ভেরিয়েবল

৮.৬.১ ভেরিয়েবল কী?

ভেরিয়েবল (Variable) হলো ডেটা সংরক্ষণের একটি জায়গা। এটি একটি কন্টেইনার (Container) যাতে আপনি বিভিন্ন ধরনের ডেটা রাখতে পারেন।

সাদৃশ্য: ভেরিয়েবল হলো একটি বাক্স (Box) যার ওপরে একটি নাম লেখা আছে। আপনি বাক্সের ভিতরে যেকোনো জিনিস রাখতে পারেন এবং নাম ধরে বাক্সটি খুঁজে বের করতে পারেন।

৮.৬.২ ভেরিয়েবল তৈরি করা

Python-এ ভেরিয়েবল তৈরি করতে টাইপ করতে হয় না। আপনি সরাসরি নাম দিয়ে মান (Value) অ্যাসাইন (Assign) করেন।

```python
# ভেরিয়েবল তৈরি
name = "John"           # স্ট্রিং (টেক্সট)
age = 25                # ইন্টিজার (পূর্ণসংখ্যা)
price = 99.99           # ফ্লোট (দশমিক সংখ্যা)
is_active = True        # বুলিয়ান (সত্য/মিথ্যা)
```

৮.৬.৩ ভেরিয়েবলের নিয়ম

নিয়ম সঠিক ভুল
অক্ষর, সংখ্যা, আন্ডারস্কোর ব্যবহার my_name, age2 my-name, 2age
সংখ্যা দিয়ে শুরু করা যাবে না name2 2name
কীওয়ার্ড ব্যবহার করা যাবে না my_var if, for, while
কেস সংবেদনশীল (Case Sensitive) name ও Name আলাদা 

Python-এর কীওয়ার্ডসমূহ (সংরক্ষিত শব্দ):

```
False, True, None, and, as, assert, async, await, break, class, 
continue, def, del, elif, else, except, finally, for, from, 
global, if, import, in, is, lambda, nonlocal, not, or, pass, 
raise, return, try, while, with, yield
```

৮.৬.৪ ভেরিয়েবলের ডেটা টাইপ

Python-এ ভেরিয়েবলের টাইপ আগে থেকে বলে দিতে হয় না। Python নিজেই বুঝে নেয়।

```python
x = 5           # int (পূর্ণসংখ্যা)
y = 3.14        # float (দশমিক)
z = "Hello"     # str (টেক্সট)
w = True        # bool (সত্য/মিথ্যা)
```

টাইপ চেক করা:

```python
print(type(x))  # <class 'int'>
print(type(y))  # <class 'float'>
print(type(z))  # <class 'str'>
```

---

৮.7 Python-এ ডেটা টাইপ

৮.7.১ প্রাথমিক ডেটা টাইপ (Primitive Data Types)

১. int (পূর্ণসংখ্যা)

```python
age = 25
count = -10
zero = 0
```

২. float (দশমিক সংখ্যা)

```python
price = 99.99
pi = 3.14159
temperature = -5.5
```

৩. str (স্ট্রিং/টেক্সট)

```python
name = "John"
message = 'Hello, World!'
multiline = """এটি একটি 
মাল্টি-লাইন স্ট্রিং"""
```

৪. bool (বুলিয়ান/সত্য-মিথ্যা)

```python
is_active = True
is_deleted = False
```

৮.7.২ ডেটা টাইপ কনভার্সন

এক ডেটা টাইপ থেকে অন্য ডেটা টাইপে পরিবর্তন করা:

```python
# int থেকে str
age = 25
age_str = str(age)  # "25"

# str থেকে int
number_str = "100"
number = int(number_str)  # 100

# str থেকে float
price_str = "99.99"
price = float(price_str)  # 99.99

# int থেকে float
x = 5
y = float(x)  # 5.0
```

---

৮.8 Python-এ ইনপুট ও আউটপুট

৮.8.১ আউটপুট (print())

print() ফাংশন দিয়ে স্ক্রিনে কিছু দেখানো যায়।

```python
# বেসিক প্রিন্ট
print("Hello, World!")

# একাধিক জিনিস প্রিন্ট
print("Name:", "John", "Age:", 25)

# ফরম্যাটেড প্রিন্ট (f-string)
name = "John"
age = 25
print(f"My name is {name} and I am {age} years old.")

# ফরম্যাটেড প্রিন্ট (.format())
print("My name is {} and I am {} years old.".format(name, age))
```

৮.8.২ ইনপুট (input())

input() ফাংশন দিয়ে ব্যবহারকারীর কাছ থেকে ইনপুট নেওয়া যায়।

```python
# বেসিক ইনপুট
name = input("Enter your name: ")
print(f"Hello, {name}!")

# ইনপুট সবসময় স্ট্রিং হয়
age = input("Enter your age: ")  # "25" (স্ট্রিং)
age = int(age)  # 25 (ইন্টিজারে কনভার্ট)
print(f"You are {age} years old.")

# সংখ্যা ইনপুট
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))
sum = num1 + num2
print(f"Sum: {sum}")
```

---

৮.9 Python-এ অপারেটর

৮.9.১ গাণিতিক অপারেটর (Arithmetic Operators)

অপারেটর নাম উদাহরণ ফলাফল
+ যোগ 5 + 3 8
- বিয়োগ 5 - 3 2
* গুণ 5 * 3 15
/ ভাগ (দশমিক) 5 / 2 2.5
// ভাগ (পূর্ণ) 5 // 2 2
% ভাগশেষ 5 % 2 1
** পাওয়ার 5 ** 2 25

```python
x = 10
y = 3

print(x + y)   # 13
print(x - y)   # 7
print(x * y)   # 30
print(x / y)   # 3.333...
print(x // y)  # 3
print(x % y)   # 1
print(x ** y)  # 1000
```

৮.9.২ তুলনামূলক অপারেটর (Comparison Operators)

অপারেটর নাম উদাহরণ ফলাফল
== সমান 5 == 3 False
!= অসমান 5 != 3 True
> বড় 5 > 3 True
< ছোট 5 < 3 False
>= বড় বা সমান 5 >= 3 True
<= ছোট বা সমান 5 <= 3 False

```python
x = 10
y = 3

print(x == y)   # False
print(x != y)   # True
print(x > y)    # True
print(x < y)    # False
print(x >= y)   # True
print(x <= y)   # False
```

৮.9.৩ লজিকাল অপারেটর (Logical Operators)

অপারেটর নাম উদাহরণ ফলাফল
and এবং True and False False
or অথবা True or False True
not উল্টো not True False

```python
is_student = True
is_teacher = False

print(is_student and is_teacher)  # False
print(is_student or is_teacher)   # True
print(not is_student)             # False
```

---

৮.10 Python-এ কন্ডিশন (if-elif-else)

৮.10.1 if স্টেটমেন্ট

if স্টেটমেন্ট দিয়ে শর্ত অনুযায়ী কোড চালানো যায়।

```python
age = 18

if age >= 18:
    print("You are an adult")
    print("You can vote")
```

৮.10.2 if-else স্টেটমেন্ট

```python
age = 16

if age >= 18:
    print("You are an adult")
else:
    print("You are a minor")
```

৮.10.3 if-elif-else স্টেটমেন্ট

```python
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

print(f"Grade: {grade}")
```

৮.10.4 নেস্টেড if (ভিতরে if)

```python
age = 25
is_student = True

if age >= 18:
    print("You are an adult")
    if is_student:
        print("You are a student")
    else:
        print("You are not a student")
else:
    print("You are a minor")
```

---

৮.11 Python-এ লুপ

৮.11.1 for লুপ

for লুপ দিয়ে কোনো সিকোয়েন্সের প্রতিটি আইটেমের উপর Iterate (পুনরাবৃত্তি) করা যায়।

```python
# একটি লিস্টের উপর লুপ
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# একটি রেঞ্জের উপর লুপ
for i in range(5):  # 0 থেকে 4 পর্যন্ত
    print(i)

# নির্দিষ্ট রেঞ্জ
for i in range(2, 8):  # 2 থেকে 7 পর্যন্ত
    print(i)

# স্টেপ সহ রেঞ্জ
for i in range(0, 10, 2):  # 0, 2, 4, 6, 8
    print(i)
```

৮.11.2 while লুপ

while লুপ দিয়ে কোনো শর্ত সত্য থাকা পর্যন্ত পুনরাবৃত্তি করা যায়।

```python
# বেসিক while লুপ
count = 0
while count < 5:
    print(count)
    count = count + 1  # count += 1

# ব্রেক (লুপ থেকে বের হওয়া)
count = 0
while count < 10:
    if count == 5:
        break
    print(count)
    count += 1

# কন্টিনিউ (একটি ইটারেশন স্কিপ করা)
count = 0
while count < 5:
    count += 1
    if count == 3:
        continue
    print(count)
```

---

৮.12 Python-এ ফাংশন

৮.12.1 ফাংশন কী?

ফাংশন (Function) হলো কোডের একটি ব্লক যা নির্দিষ্ট একটি কাজ করে। এটি পুনরায় ব্যবহারযোগ্য।

সাদৃশ্য: ফাংশন হলো একটি রেসিপি (Recipe)। আপনি রেসিপি তৈরি করলে বারবার ব্যবহার করতে পারেন।

৮.12.2 ফাংশন তৈরি করা (def)

```python
# ফাংশন ডিফাইন
def greet():
    print("Hello, World!")

# ফাংশন কল
greet()  # Hello, World!
```

৮.12.3 প্যারামিটার ও আর্গুমেন্ট

```python
# প্যারামিটার সহ ফাংশন
def greet(name):
    print(f"Hello, {name}!")

# কল করার সময় আর্গুমেন্ট দিতে হয়
greet("John")  # Hello, John!
greet("Alice")  # Hello, Alice!

# একাধিক প্যারামিটার
def add(a, b):
    result = a + b
    print(f"{a} + {b} = {result}")

add(5, 3)  # 5 + 3 = 8
```

৮.12.4 রিটার্ন ভ্যালু

```python
# রিটার্ন সহ ফাংশন
def add(a, b):
    return a + b

result = add(5, 3)
print(result)  # 8

# একাধিক রিটার্ন
def get_user():
    name = "John"
    age = 25
    return name, age

name, age = get_user()
print(name)  # John
print(age)   # 25
```

৮.12.5 ডিফল্ট প্যারামিটার

```python
# ডিফল্ট প্যারামিটার
def greet(name="World"):
    print(f"Hello, {name}!")

greet()       # Hello, World!
greet("John") # Hello, John!
```

৮.12.6 কীওয়ার্ড আর্গুমেন্ট

```python
def introduce(name, age, city):
    print(f"{name} is {age} years old and lives in {city}.")

# পজিশন অনুযায়ী
introduce("John", 25, "Dhaka")

# কীওয়ার্ড অনুযায়ী (অর্ডার无所谓)
introduce(city="Dhaka", name="John", age=25)
```

---

৮.13 Python-এ লিস্ট

৮.13.1 লিস্ট কী?

লিস্ট (List) হলো ডেটার একটি সংগ্রহ যা পরিবর্তনযোগ্য (Mutable) এবং অর্ডারযুক্ত (Ordered)।

```python
# লিস্ট তৈরি
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]

# লিস্টের আইটেম অ্যাক্সেস
print(fruits[0])  # apple (প্রথম)
print(fruits[1])  # banana (দ্বিতীয়)
print(fruits[-1]) # cherry (শেষ)
```

৮.13.2 লিস্ট অপারেশন

```python
fruits = ["apple", "banana"]

# যোগ করা
fruits.append("cherry")      # ["apple", "banana", "cherry"]
fruits.insert(1, "orange")   # ["apple", "orange", "banana", "cherry"]

# মুছে ফেলা
fruits.remove("banana")      # ["apple", "orange", "cherry"]
last = fruits.pop()          # "cherry" (শেষ থেকে)
print(fruits)                # ["apple", "orange"]

# লিস্টের দৈর্ঘ্য
print(len(fruits))  # 2

# কোনো আইটেম আছে কিনা চেক
print("apple" in fruits)  # True
print("grape" in fruits)  # False

# লিস্ট সর্ট
numbers = [3, 1, 4, 1, 5]
numbers.sort()
print(numbers)  # [1, 1, 3, 4, 5]
```

৮.13.3 লিস্ট কম্প্রিহেনশন

```python
# লিস্ট কম্প্রিহেনশন - একটি লিস্ট থেকে নতুন লিস্ট তৈরি
squares = [x**2 for x in range(5)]  # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]
```

---

৮.14 Python-এ ডিকশনারি

৮.14.1 ডিকশনারি কী?

ডিকশনারি (Dictionary) হলো কী-ভ্যালু (Key-Value) পেয়ারের একটি সংগ্রহ।

```python
# ডিকশনারি তৈরি
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# ডিকশনারি অ্যাক্সেস
print(student["name"])    # John
print(student.get("age")) # 25

# ডিকশনারি আপডেট
student["age"] = 26
student["email"] = "john@email.com"

# ডিকশনারি লুপ
for key, value in student.items():
    print(f"{key}: {value}")

# কী আছে কিনা চেক
if "name" in student:
    print("Name exists")
```

---

৮.15 Python-এ মডিউল ও প্যাকেজ

৮.15.1 মডিউল কী?

মডিউল (Module) হলো একটি Python ফাইল যাতে কোড থাকে। এটি পুনরায় ব্যবহারযোগ্য।

```python
# মডিউল ইম্পোর্ট
import math
import random
from datetime import datetime

# মডিউল ব্যবহার
print(math.pi)           # 3.14159...
print(random.randint(1, 10))  # 1-10 এর মধ্যে র্যান্ডম সংখ্যা
print(datetime.now())    # বর্তমান তারিখ ও সময়
```

৮.15.2 নিজের মডিউল তৈরি

my_module.py:

```python
def greet(name):
    return f"Hello, {name}!"

PI = 3.14159
```

main.py:

```python
import my_module

print(my_module.greet("John"))  # Hello, John!
print(my_module.PI)             # 3.14159
```

---

───────────

📝 সারাংশ (Summary)

· Python হলো একটি হাই-লেভেল, ইন্টারপ্রিটেড, জেনারেল-পারপাস প্রোগ্রামিং ভাষা
· Python তৈরি করেছিলেন Guido van Rossum ১৯৮৯ সালে
· Python-এর নাম Monty Python কমেডি গ্রুপ থেকে এসেছে
· Python সহজ সিনট্যাক্স, ডায়নামিক টাইপিং, অটোমেটিক মেমোরি ম্যানেজমেন্ট-এর জন্য পরিচিত
· Python-এ ইন্ডেন্টেশন খুবই গুরুত্বপূর্ণ—এটি কোডের ব্লক নির্ধারণ করে
· ভেরিয়েবল ডেটা সংরক্ষণের জন্য ব্যবহার করা হয়
· Python-এর প্রাথমিক ডেটা টাইপ: int, float, str, bool
· print() দিয়ে আউটপুট দেখানো যায়, input() দিয়ে ইনপুট নেওয়া যায়
· if-elif-else দিয়ে কন্ডিশনাল লজিক, for ও while দিয়ে লুপ
· def দিয়ে ফাংশন তৈরি করা যায়
· লিস্ট ও ডিকশনারি ডেটা সংরক্ষণের জন্য গুরুত্বপূর্ণ
· মডিউল ও প্যাকেজ কোড পুনরায় ব্যবহারযোগ্য করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
ইন্ডেন্টেশন না দেওয়া প্রতিটি ব্লকে ৪ স্পেস ইন্ডেন্টেশন দিন
ভেরিয়েবলের নামে কীওয়ার্ড ব্যবহার কীওয়ার্ড ব্যবহার করবেন না
ইনপুট নেওয়ার পর টাইপ কনভার্ট না করা int(input()) বা float(input()) ব্যবহার করুন
লিস্টের ইনডেক্স ভুলে যাওয়া প্রথম ইনডেক্স ০, শেষ ইনডেক্স -১
ডিকশনারিতে কী না থাকলে Error .get() মেথড ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. অর্থপূর্ণ নাম দিন: ভেরিয়েবলের নাম অর্থপূর্ণ দিন। x না লিখে student_name লিখুন।

২. কমেন্ট লিখুন: জটিল কোডের জন্য কমেন্ট লিখুন।

৩. DRY অনুসরণ করুন: একই কোড বারবার লিখবেন না, ফাংশন তৈরি করুন।

৪. Python-এর স্টাইল গাইড (PEP 8) অনুসরণ করুন: কোড স্টাইল মানসম্মত রাখুন।

৫. প্র্যাকটিস করুন: নিয়মিত কোড লিখুন এবং প্র্যাকটিস করুন।

---

🏋️ ব্যায়াম (Exercises)

১. "Hello, World!" প্রোগ্রাম লিখুন।

২. আপনার নাম, বয়স, এবং শহর ইনপুট নিয়ে একটি পরিচিতি দেখান।

৩. দুটি সংখ্যা ইনপুট নিয়ে তাদের যোগফল, বিয়োগফল, গুণফল, এবং ভাগফল দেখান।

৪. একটি লিস্ট তৈরি করে তাতে ৫টি ফলের নাম যোগ করুন এবং প্রতিটি প্রিন্ট করুন।

৫. একটি ডিকশনারি তৈরি করে তাতে ৩ জন শিক্ষার্থীর তথ্য (নাম, রোল, জিপিএ) সংরক্ষণ করুন।

৬. একটি ফাংশন তৈরি করুন যা একটি সংখ্যা নেয় এবং তার বর্গফল রিটার্ন করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: স্টুডেন্ট ম্যানেজমেন্ট সিস্টেম (Python)

একটি Python প্রোগ্রাম তৈরি করুন যা শিক্ষার্থীদের তথ্য সংরক্ষণ ও দেখাতে পারে।

কী করতে হবে:

১. শিক্ষার্থীদের তথ্য সংরক্ষণের জন্য একটি ডিকশনারি তৈরি করুন
২. শিক্ষার্থী যোগ করার ফাংশন তৈরি করুন
৩. শিক্ষার্থীদের তালিকা দেখানোর ফাংশন তৈরি করুন
৪. শিক্ষার্থী খোঁজার ফাংশন তৈরি করুন
৫. একটি মেনু তৈরি করুন যাতে ব্যবহারকারী অপশন বেছে নিতে পারে

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Python:

Skillion একটি Django প্রকল্প, তাই Python জানা আবশ্যক। Skillion-এ Python কীভাবে ব্যবহার করা হয়:

১. Models (Python ক্লাস):

```python
class Course(models.Model):
    title = models.CharField(max_length=200)
    # Python ক্লাস সিনট্যাক্স
```

২. Views (Python ফাংশন):

```python
def course_list(request):
    courses = Course.objects.all()
    return render(request, 'courses/list.html', {'courses': courses})
```

৩. Forms (Python ক্লাস):

```python
class EnrollmentForm(forms.ModelForm):
    class Meta:
        model = Enrollment
        fields = ['student', 'course']
```

৪. Utils (Python ফাংশন):

```python
def calculate_course_progress(student, course):
    # Python লজিক
    completed = student.completed_lessons.filter(course=course).count()
    total = course.lessons.count()
    return (completed / total) * 100 if total > 0 else 0
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Python কী?

উত্তর: Python হলো একটি হাই-লেভেল, ইন্টারপ্রিটেড, জেনারেল-পারপাস প্রোগ্রামিং ভাষা। এটি সহজ সিনট্যাক্স, ডায়নামিক টাইপিং, এবং অটোমেটিক মেমোরি ম্যানেজমেন্ট-এর জন্য পরিচিত।

---

প্রশ্ন ২: Python-এর বিশেষ বৈশিষ্ট্য কী?

উত্তর: Python-এর বিশেষ বৈশিষ্ট্য: সহজ সিনট্যাক্স, ইন্টারপ্রিটেড, ডায়নামিক টাইপিং, অটোমেটিক মেমোরি ম্যানেজমেন্ট, পোর্টেবল, বিশাল স্ট্যান্ডার্ড লাইব্রেরি, ওপেন সোর্স, এবং বৃহৎ কমিউনিটি।

---

প্রশ্ন ৩: Python-এ ইন্ডেন্টেশন কেন গুরুত্বপূর্ণ?

উত্তর: Python-এ ইন্ডেন্টেশন কোডের ব্লক নির্ধারণ করে। অন্যান্য ভাষার মতো বন্ধনী বা কীওয়ার্ডের পরিবর্তে, Python স্পেস বা ট্যাব ব্যবহার করে কোন কোড কোন ব্লকের অন্তর্গত তা নির্ধারণ করে।

---

প্রশ্ন ৪: Python-এ ভেরিয়েবল কী?

উত্তর: ভেরিয়েবল হলো ডেটা সংরক্ষণের একটি জায়গা। Python-এ ভেরিয়েবল তৈরি করতে টাইপ বলে দিতে হয় না, সরাসরি নাম দিয়ে মান অ্যাসাইন করলেই হয়।

---

প্রশ্ন ৫: Python-এর ডেটা টাইপ কী কী?

উত্তর: Python-এর প্রাথমিক ডেটা টাইপ: int (পূর্ণসংখ্যা), float (দশমিক সংখ্যা), str (স্ট্রিং/টেক্সট), bool (বুলিয়ান/সত্য-মিথ্যা)। এছাড়াও list, tuple, dict, set ইত্যাদি আছে।

---

প্রশ্ন ৬: Python-এ ফাংশন কীভাবে তৈরি করবেন?

উত্তর: def কীওয়ার্ড ব্যবহার করে ফাংশন তৈরি করা হয়। যেমন:

```python
def greet(name):
    return f"Hello, {name}!"
```

---

প্রশ্ন ৭: Python-এ লিস্ট ও ডিকশনারির মধ্যে পার্থক্য কী?

উত্তর: লিস্ট হলো অর্ডারযুক্ত ডেটার সংগ্রহ (ইনডেক্স দ্বারা অ্যাক্সেস), ডিকশনারি হলো কী-ভ্যালু পেয়ারের সংগ্রহ (কী দ্বারা অ্যাক্সেস)। লিস্ট পরিবর্তনযোগ্য, ডিকশনারিও পরিবর্তনযোগ্য।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 8 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই