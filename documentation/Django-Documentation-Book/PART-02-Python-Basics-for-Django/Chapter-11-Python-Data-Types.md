অধ্যায় ১১: Python Data Types

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে ভেরিয়েবল সম্পর্কে জানলাম। এখন জানবো ডেটা টাইপ (Data Types) সম্পর্কে। ডেটা টাইপ হলো ডেটার ধরন বা শ্রেণী। প্রতিটি ভেরিয়েবলের একটি ডেটা টাইপ থাকে যা বলে দেয় সেই ভেরিয়েবলে কী ধরনের ডেটা সংরক্ষণ করা আছে।

এই অধ্যায়ে আমরা Python-এর সব গুরুত্বপূর্ণ ডেটা টাইপ সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• ডেটা টাইপ কী এবং কেন এটি গুরুত্বপূর্ণ
• Numeric Types: int, float, complex
• Sequence Types: str, list, tuple, range
• Mapping Type: dict
• Set Types: set, frozenset
• Boolean Type: bool
• Binary Types: bytes, bytearray, memoryview
• None Type: NoneType
• ডেটা টাইপ চেক করা (type())
• ডেটা টাইপ কনভার্সন (Type Conversion)
• Mutable vs Immutable Types
• প্রতিটি ডেটা টাইপের উদাহরণ ও ব্যবহার

───────────

১১.১ ডেটা টাইপ কী?

১১.১.১ ডেটা টাইপের সংজ্ঞা

ডেটা টাইপ (Data Type) হলো ডেটার শ্রেণী বা বিভাগ। এটি নির্ধারণ করে:

· ডেটাটি কী ধরনের (সংখ্যা, টেক্সট, সত্য/মিথ্যা, ইত্যাদি)
· ডেটা কতটুকু মেমোরি নেবে
· ডেটার সাথে কী কী অপারেশন করা যায়

সহজ ভাষায়: ডেটা টাইপ হলো একটি লেবেল যা বলে দেয়—"এই ডেটা হলো সংখ্যা" বা "এই ডেটা হলো টেক্সট" বা "এই ডেটা হলো সত্য/মিথ্যা"।

১১.১.২ ডেটা টাইপের সাদৃশ্য (Analogy)

ডেটা টাইপ বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার বাড়িতে বিভিন্ন ধরনের বাক্স আছে:

· ছোট বাক্স: ছোট জিনিস রাখার জন্য (যেমন: int)
· বড় বাক্স: বড় জিনিস রাখার জন্য (যেমন: str)
· ড্রয়ার: একাধিক জিনিস রাখার জন্য (যেমন: list)
· ফাইল: নাম দিয়ে ডেটা খোঁজার জন্য (যেমন: dict)

প্রতিটি বাক্সের নিজস্ব নিয়ম আছে—কী রাখা যায়, কীভাবে রাখা যায়, কীভাবে বের করা যায়। ডেটা টাইপ ঠিক তেমনই—প্রতিটি টাইপের নিজস্ব নিয়ম ও ব্যবহার আছে।

১১.১.৩ কেন ডেটা টাইপ গুরুত্বপূর্ণ?

ডেটা টাইপ গুরুত্বপূর্ণ কারণ:

১. মেমোরি ব্যবস্থাপনা:
বিভিন্ন ডেটা টাইপ বিভিন্ন পরিমাণ মেমোরি নেয়। যেমন: int কম মেমোরি নেয়, str বেশি মেমোরি নেয়।

২. অপারেশন:
বিভিন্ন ডেটা টাইপের সাথে বিভিন্ন অপারেশন করা যায়। যেমন: সংখ্যা যোগ করা যায়, টেক্সট জোড়া দেওয়া যায়।

৩. এরর প্রতিরোধ:
ভুল ডেটা টাইপে অপারেশন করলে এরর হয়। যেমন: "Hello" + 5 → TypeError

৪. পারফরম্যান্স:
সঠিক ডেটা টাইপ ব্যবহার করলে কোড দ্রুত চলে।

---

১১.২ Python-এর ডেটা টাইপসমূহ

১১.২.১ ডেটা টাইপের শ্রেণিবিভাগ

Python-এর ডেটা টাইপগুলোকে কয়েকটি শ্রেণিতে ভাগ করা যায়:

```
Python Data Types
│
├── Numeric Types (সংখ্যাসূচক)
│   ├── int (পূর্ণসংখ্যা)
│   ├── float (দশমিক সংখ্যা)
│   └── complex (জটিল সংখ্যা)
│
├── Sequence Types (ক্রমিক)
│   ├── str (টেক্সট/স্ট্রিং)
│   ├── list (তালিকা)
│   ├── tuple (টাপল)
│   └── range (রেঞ্জ)
│
├── Mapping Type (ম্যাপিং)
│   └── dict (ডিকশনারি)
│
├── Set Types (সেট)
│   ├── set (সেট)
│   └── frozenset (ফ্রোজেনসেট)
│
├── Boolean Type (বুলিয়ান)
│   └── bool (সত্য/মিথ্যা)
│
├── Binary Types (বাইনারি)
│   ├── bytes (বাইট)
│   ├── bytearray (বাইটঅ্যারে)
│   └── memoryview (মেমোরিভিউ)
│
└── None Type
    └── NoneType (শূন্য/ফাঁকা)
```

---

১১.৩ Numeric Types (সংখ্যাসূচক ডেটা টাইপ)

১১.৩.১ int (Integer - পূর্ণসংখ্যা)

int হলো পূর্ণসংখ্যা (যেমন: -২, -১, ০, ১, ২, ৩...)।

```python
# int উদাহরণ
age = 25
count = -10
zero = 0
large_number = 1000000

print(type(age))      # <class 'int'>
print(type(count))    # <class 'int'>
```

int-এর বৈশিষ্ট্য:

· কোন দশমিক নেই
· সীমাহীন আকার (memory ততক্ষণ যতক্ষণ পর্যন্ত)
· ধনাত্মক, ঋণাত্মক, এবং শূন্য হতে পারে

int অপারেশন:

```python
a = 10
b = 3

print(a + b)   # 13 (যোগ)
print(a - b)   # 7  (বিয়োগ)
print(a * b)   # 30 (গুণ)
print(a / b)   # 3.333... (ভাগ → float)
print(a // b)  # 3  (পূর্ণ ভাগ → int)
print(a % b)   # 1  (ভাগশেষ)
print(a ** b)  # 1000 (পাওয়ার)
```

১১.৩.২ float (Floating-Point - দশমিক সংখ্যা)

float হলো দশমিক সংখ্যা (যেমন: ৩.১৪, -২.৫, ০.০)।

```python
# float উদাহরণ
price = 99.99
temperature = -5.5
pi = 3.14159
zero_float = 0.0

print(type(price))        # <class 'float'>
print(type(temperature))  # <class 'float'>
```

float-এর বৈশিষ্ট্য:

· দশমিক বিন্দু আছে
· সীমিত নির্ভুলতা (floating-point precision)
· বৈজ্ঞানিক নোটেশনেও লেখা যায়: 1.5e3 = ১৫০০

float অপারেশন:

```python
x = 5.5
y = 2.0

print(x + y)   # 7.5
print(x - y)   # 3.5
print(x * y)   # 11.0
print(x / y)   # 2.75
print(x // y)  # 2.0 (পূর্ণ ভাগ)
print(x % y)   # 1.5 (ভাগশেষ)
print(x ** y)  # 30.25 (পাওয়ার)
```

১১.৩.৩ complex (Complex Number - জটিল সংখ্যা)

complex হলো জটিল সংখ্যা যা বাস্তব অংশ (real) এবং কাল্পনিক অংশ (imaginary) নিয়ে গঠিত।

```python
# complex উদাহরণ
z = 3 + 4j
w = complex(2, 3)  # 2 + 3j

print(type(z))  # <class 'complex'>
print(z.real)   # 3.0 (বাস্তব অংশ)
print(z.imag)   # 4.0 (কাল্পনিক অংশ)

# complex অপারেশন
print(z + w)  # (5+7j)
print(z * w)  # (-6+17j)
```

---

১১.4 Sequence Types (ক্রমিক ডেটা টাইপ)

১১.4.১ str (String - টেক্সট/স্ট্রিং)

str বা স্ট্রিং হলো টেক্সট ডেটা। এটি অক্ষরের একটি ক্রম (Sequence of characters)।

```python
# str উদাহরণ
name = "John"
message = 'Hello, World!'
multiline = """এটি একটি 
মাল্টি-লাইন স্ট্রিং"""
empty = ""

print(type(name))     # <class 'str'>
print(name[0])        # J (প্রথম অক্ষর)
print(name[1])        # o (দ্বিতীয় অক্ষর)
print(name[-1])       # n (শেষ অক্ষর)
```

str-এর বৈশিষ্ট্য:

· অপরিবর্তনীয় (Immutable) — একবার তৈরি করলে পরিবর্তন করা যায় না
· ইনডেক্স দিয়ে অ্যাক্সেস করা যায় (০ থেকে শুরু)
· স্লাইসিং (Slicing) করা যায়
· যোগ (+) দিয়ে জোড়া দেওয়া যায়
· গুণ (*) দিয়ে পুনরাবৃত্তি করা যায়

str অপারেশন:

```python
text = "Hello"

# স্ট্রিং যোগ
print(text + " World")  # Hello World

# স্ট্রিং গুণ
print(text * 3)  # HelloHelloHello

# লেন্থ (দৈর্ঘ্য)
print(len(text))  # 5

# স্লাইসিং
print(text[0:3])   # Hel (০ থেকে ৩-১ পর্যন্ত)
print(text[:3])    # Hel (শুরু থেকে ৩-১ পর্যন্ত)
print(text[2:])    # llo (২ থেকে শেষ পর্যন্ত)
print(text[::-1])  # olleH (উল্টো)

# মেথড (Method)
print(text.upper())    # HELLO (বড় হাতের)
print(text.lower())    # hello (ছোট হাতের)
print(text.title())    # Hello (প্রথম অক্ষর বড়)
print(text.replace('l', 'x'))  # Hexxo
```

১১.4.২ list (List - তালিকা)

list বা লিস্ট হলো ডেটার একটি সংগ্রহ যা পরিবর্তনযোগ্য (Mutable) এবং অর্ডারযুক্ত (Ordered)।

```python
# list উদাহরণ
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True]
empty = []

print(type(fruits))   # <class 'list'>
print(fruits[0])      # apple
print(fruits[1])      # banana
print(fruits[-1])     # cherry
```

list-এর বৈশিষ্ট্য:

· পরিবর্তনযোগ্য (Mutable) — পরিবর্তন করা যায়
· অর্ডারযুক্ত (Ordered) — ক্রম থাকে
· যেকোনো ডেটা টাইপের ডেটা থাকতে পারে
· ডুপ্লিকেট (Duplicate) থাকতে পারে

list অপারেশন:

```python
fruits = ["apple", "banana"]

# যোগ করা
fruits.append("cherry")       # ["apple", "banana", "cherry"]
fruits.insert(1, "orange")    # ["apple", "orange", "banana", "cherry"]

# মুছে ফেলা
fruits.remove("banana")       # ["apple", "orange", "cherry"]
last = fruits.pop()           # "cherry" (শেষ থেকে নিয়ে মুছে)
print(fruits)                 # ["apple", "orange"]

# লিস্টের দৈর্ঘ্য
print(len(fruits))  # 2

# কোনো আইটেম আছে কিনা
print("apple" in fruits)   # True
print("grape" in fruits)   # False

# লিস্ট সর্ট
numbers = [3, 1, 4, 1, 5]
numbers.sort()
print(numbers)  # [1, 1, 3, 4, 5]

# লিস্ট রিভার্স
numbers.reverse()
print(numbers)  # [5, 4, 3, 1, 1]

# লিস্ট কম্প্রিহেনশন
squares = [x**2 for x in range(5)]  # [0, 1, 4, 9, 16]
```

১১.4.৩ tuple (Tuple - টাপল)

tuple বা টাপল হলো ডেটার একটি সংগ্রহ যা অপরিবর্তনীয় (Immutable) এবং অর্ডারযুক্ত (Ordered)।

```python
# tuple উদাহরণ
colors = ("red", "green", "blue")
numbers = (1, 2, 3, 4, 5)
single = (5,)  # একটি আইটেমের টাপল (কমা দিতে হবে)
empty = ()

print(type(colors))   # <class 'tuple'>
print(colors[0])      # red
print(colors[1])      # green
print(colors[-1])     # blue
```

tuple-এর বৈশিষ্ট্য:

· অপরিবর্তনীয় (Immutable) — পরিবর্তন করা যায় না
· অর্ডারযুক্ত (Ordered) — ক্রম থাকে
· যেকোনো ডেটা টাইপের ডেটা থাকতে পারে
· ডুপ্লিকেট থাকতে পারে
· লিস্টের চেয়ে দ্রুত

tuple অপারেশন:

```python
colors = ("red", "green", "blue")

# টাপল যোগ
new_colors = colors + ("yellow",)
print(new_colors)  # ("red", "green", "blue", "yellow")

# টাপল গুণ
print(colors * 2)  # ("red", "green", "blue", "red", "green", "blue")

# লেন্থ (দৈর্ঘ্য)
print(len(colors))  # 3

# আনপ্যাকিং (Unpacking)
a, b, c = colors
print(a)  # red
print(b)  # green
print(c)  # blue
```

list vs tuple:

বৈশিষ্ট্য list tuple
পরিবর্তনযোগ্য ✅ (Mutable) ❌ (Immutable)
অর্ডারযুক্ত ✅ ✅
দ্রুততা ধীর দ্রুত
মেমোরি বেশি কম
ব্যবহার পরিবর্তনশীল ডেটা স্থির ডেটা

১১.4.৪ range (Range - রেঞ্জ)

range হলো সংখ্যার একটি ক্রম (Sequence of numbers) যা সাধারণত লুপে ব্যবহৃত হয়।

```python
# range উদাহরণ
r1 = range(5)      # 0, 1, 2, 3, 4
r2 = range(2, 8)   # 2, 3, 4, 5, 6, 7
r3 = range(0, 10, 2)  # 0, 2, 4, 6, 8

print(type(r1))    # <class 'range'>

# range লুপে ব্যবহার
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# range থেকে লিস্ট তৈরি
numbers = list(range(5))  # [0, 1, 2, 3, 4]
```

---

১১.5 Mapping Type (ম্যাপিং ডেটা টাইপ)

১১.5.১ dict (Dictionary - ডিকশনারি)

dict বা ডিকশনারি হলো কী-ভ্যালু (Key-Value) পেয়ারের একটি সংগ্রহ।

```python
# dict উদাহরণ
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

print(type(student))          # <class 'dict'>
print(student["name"])        # John
print(student.get("age"))     # 25
print(student.keys())         # dict_keys(['name', 'age', 'city'])
print(student.values())       # dict_values(['John', 25, 'Dhaka'])
```

dict-এর বৈশিষ্ট্য:

· পরিবর্তনযোগ্য (Mutable)
· অর্ডারযুক্ত (Python 3.7+) — সংযোজনের ক্রম মনে রাখে
· কী (Key) অনন্য (Unique) হতে হবে
· কী ইমিউটেবল (Immutable) হতে হবে (str, int, tuple)
· ভ্যালু যেকোনো ডেটা টাইপের হতে পারে

dict অপারেশন:

```python
student = {"name": "John", "age": 25}

# মান পরিবর্তন
student["age"] = 26

# নতুন কী-ভ্যালু যোগ
student["email"] = "john@email.com"

# মান মুছে ফেলা
del student["age"]

# লুপ
for key, value in student.items():
    print(f"{key}: {value}")

# কী আছে কিনা চেক
if "name" in student:
    print("Name exists")

# ডিকশনারি কম্প্রিহেনশন
squares = {x: x**2 for x in range(5)}  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}
```

---

১১.6 Set Types (সেট ডেটা টাইপ)

১১.6.১ set (Set - সেট)

set বা সেট হলো অনন্য (Unique) আইটেমের একটি সংগ্রহ যা অর্ডারহীন (Unordered)।

```python
# set উদাহরণ
fruits = {"apple", "banana", "cherry", "apple"}  # "apple" একবার থাকবে
numbers = {1, 2, 3, 4, 5}

print(type(fruits))   # <class 'set'>
print(fruits)         # {"apple", "banana", "cherry"} (অর্ডার ভিন্ন হতে পারে)
```

set-এর বৈশিষ্ট্য:

· অর্ডারহীন (Unordered) — ইনডেক্স দিয়ে অ্যাক্সেস করা যায় না
· অনন্য (Unique) — ডুপ্লিকেট থাকতে পারে না
· পরিবর্তনযোগ্য (Mutable) — আইটেম যোগ/মুছে ফেলা যায়
· ইমিউটেবল আইটেম থাকতে পারে (int, str, tuple)

set অপারেশন:

```python
s1 = {1, 2, 3, 4}
s2 = {3, 4, 5, 6}

# যোগ করা
s1.add(5)

# মুছে ফেলা
s1.remove(2)

# ইউনিয়ন (Union)
print(s1 | s2)  # {1, 2, 3, 4, 5, 6}

# ইন্টারসেকশন (Intersection)
print(s1 & s2)  # {3, 4, 5}

# ডিফারেন্স (Difference)
print(s1 - s2)  # {1, 2}

# সিমেট্রিক ডিফারেন্স
print(s1 ^ s2)  # {1, 2, 6}
```

১১.6.২ frozenset (Frozenset - ফ্রোজেনসেট)

frozenset হলো সেটের মতোই, কিন্তু অপরিবর্তনীয় (Immutable)।

```python
# frozenset উদাহরণ
fs = frozenset({1, 2, 3, 4})

print(type(fs))  # <class 'frozenset'>

# fs.add(5)  # ❌ এরর (frozenset পরিবর্তন করা যায় না)
```

---

১১.7 Boolean Type (বুলিয়ান ডেটা টাইপ)

১১.7.১ bool (Boolean - বুলিয়ান)

bool বা বুলিয়ান হলো সত্য (True) বা মিথ্যা (False) — এই দুইটি মানের একটি।

```python
# bool উদাহরণ
is_active = True
is_deleted = False

print(type(is_active))   # <class 'bool'>
print(is_active)         # True
print(is_deleted)        # False

# তুলনা থেকে bool
print(5 > 3)   # True
print(5 == 3)  # False

# bool অপারেশন
print(True and True)   # True
print(True and False)  # False
print(True or False)   # True
print(not True)        # False
```

Truthy and Falsy Values:
Python-এ কিছু মান True এবং কিছু False হিসেবে বিবেচিত হয়:

Falsy (False) Truthy (True)
None সবকিছু যা Falsy নয়
False True
0 (zero) 1, -1, 5
0.0 3.14, -2.5
"" (empty string) "Hello", " "
[] (empty list) [1, 2]
() (empty tuple) (1, 2)
{} (empty dict) {"key": "value"}
set() (empty set) {1, 2}

---

১১.8 None Type

১১.8.১ NoneType (None)

None হলো Python-এ "কিছুই নয়" বা "শূন্য" বোঝাতে ব্যবহৃত একটি বিশেষ মান।

```python
# None উদাহরণ
nothing = None

print(type(nothing))  # <class 'NoneType'>
print(nothing)        # None

# ফাংশন থেকে রিটার্ন না করলে None
def greet():
    print("Hello")

result = greet()
print(result)  # None
```

None-এর ব্যবহার:

· ভেরিয়েবল খালি রাখতে
· ফাংশন থেকে কিছু রিটার্ন না করতে
· অপশনাল প্যারামিটারের ডিফল্ট মান হিসেবে

---

১১.9 Binary Types (বাইনারি ডেটা টাইপ)

১১.9.১ bytes (Bytes - বাইট)

bytes হলো ইমিউটেবল বাইটের ক্রম (Sequence of bytes)।

```python
# bytes উদাহরণ
b = b"Hello"
print(type(b))  # <class 'bytes'>
print(b)        # b'Hello'
print(b[0])     # 72 (ASCII value of 'H')

# bytes থেকে str
s = b.decode('utf-8')
print(s)  # Hello
```

১১.9.২ bytearray (Bytearray - বাইটঅ্যারে)

bytearray হলো মিউটেবল বাইটের ক্রম।

```python
# bytearray উদাহরণ
ba = bytearray(b"Hello")
print(type(ba))  # <class 'bytearray'>
print(ba)        # bytearray(b'Hello')

# পরিবর্তন করা যায়
ba[0] = 74  # 'J'
print(ba)   # bytearray(b'Jello')
```

---

১১.10 ডেটা টাইপ চেক করা

১১.10.১ type() ফাংশন

type() ফাংশন দিয়ে যেকোনো ডেটার টাইপ চেক করা যায়।

```python
x = 5
y = 3.14
z = "Hello"
w = True

print(type(x))  # <class 'int'>
print(type(y))  # <class 'float'>
print(type(z))  # <class 'str'>
print(type(w))  # <class 'bool'>
```

১১.10.২ isinstance() ফাংশন

isinstance() ফাংশন দিয়ে কোনো ডেটা একটি নির্দিষ্ট টাইপের কিনা চেক করা যায়।

```python
x = 5

print(isinstance(x, int))     # True
print(isinstance(x, float))   # False
print(isinstance(x, (int, float)))  # True
print(isinstance(x, str))     # False
```

---

১১.11 ডেটা টাইপ কনভার্সন (Type Conversion)

১১.11.১ ইমপ্লিসিট কনভার্সন (Implicit Conversion)

Python স্বয়ংক্রিয়ভাবে কিছু ডেটা টাইপ কনভার্ট করে।

```python
# int + float = float
x = 5      # int
y = 3.14   # float
z = x + y  # float (8.14)
print(type(z))  # <class 'float'>

# int + bool = int
x = 5
y = True   # 1
z = x + y  # 6
print(type(z))  # <class 'int'>
```

১১.11.২ এক্সপ্লিসিট কনভার্সন (Explicit Conversion)

আপনি নিজেও ডেটা টাইপ কনভার্ট করতে পারেন।

```python
# str থেকে int
num_str = "123"
num = int(num_str)
print(num)          # 123
print(type(num))    # <class 'int'>

# str থেকে float
price_str = "99.99"
price = float(price_str)
print(price)        # 99.99

# int থেকে str
age = 25
age_str = str(age)
print(age_str)      # "25"

# list থেকে tuple
fruits = ["apple", "banana"]
fruits_tuple = tuple(fruits)
print(fruits_tuple)  # ("apple", "banana")

# tuple থেকে list
colors = ("red", "green")
colors_list = list(colors)
print(colors_list)   # ["red", "green"]

# list থেকে set
numbers = [1, 2, 2, 3, 4]
unique = set(numbers)
print(unique)  # {1, 2, 3, 4}
```

---

১১.12 Mutable vs Immutable Types

১১.12.১ Mutable Types (পরিবর্তনযোগ্য)

Mutable মানে পরিবর্তনযোগ্য—যে ডেটা পরিবর্তন করা যায়।

Mutable Types উদাহরণ
list [1, 2, 3]
dict {"key": "value"}
set {1, 2, 3}
bytearray bytearray(b"Hello")

```python
# list পরিবর্তন
fruits = ["apple", "banana"]
fruits[0] = "orange"  # পরিবর্তন
print(fruits)  # ["orange", "banana"]
```

১১.12.২ Immutable Types (অপরিবর্তনীয়)

Immutable মানে অপরিবর্তনীয়—যে ডেটা পরিবর্তন করা যায় না। পরিবর্তন করতে হলে নতুন ডেটা তৈরি করতে হয়।

Immutable Types উদাহরণ
int 5
float 3.14
str "Hello"
tuple (1, 2, 3)
bool True
frozenset frozenset({1, 2})
bytes b"Hello"

```python
# str পরিবর্তন (অসম্ভব)
text = "Hello"
# text[0] = "J"  # ❌ এরর
text = "Jello"  # নতুন স্ট্রিং তৈরি
```

---

───────────

📝 সারাংশ (Summary)

· ডেটা টাইপ হলো ডেটার শ্রেণী বা বিভাগ
· Numeric Types: int (পূর্ণসংখ্যা), float (দশমিক), complex (জটিল)
· Sequence Types: str (টেক্সট), list (তালিকা), tuple (টাপল), range (রেঞ্জ)
· Mapping Type: dict (ডিকশনারি) — কী-ভ্যালু পেয়ার
· Set Types: set (সেট), frozenset (ফ্রোজেনসেট) — অনন্য আইটেম
· Boolean Type: bool — True বা False
· None Type: None — "কিছুই নয়"
· type() দিয়ে ডেটা টাইপ চেক করা যায়
· isinstance() দিয়ে টাইপ চেক করা যায়
· Mutable Types: list, dict, set — পরিবর্তনযোগ্য
· Immutable Types: int, float, str, tuple, bool — অপরিবর্তনীয়
· Type Conversion: int(), float(), str(), list(), tuple(), set()

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
ভুল টাইপে অপারেশন করা অপারেশনের আগে টাইপ চেক করুন
str + int str() দিয়ে কনভার্ট করুন
ডিকশনারির ভুল কী কী সঠিক কিনা চেক করুন
সেটে ইনডেক্স ব্যবহার সেটে ইনডেক্স নেই
টাপল পরিবর্তনের চেষ্টা টাপল পরিবর্তন করা যায় না

---

💡 পেশাদার টিপস (Professional Tips)

১. সঠিক টাইপ ব্যবহার করুন: ডেটার জন্য সঠিক টাইপ ব্যবহার করুন।

২. Mutable ধরুন: ডেটা পরিবর্তন হলে list/dict, না হলে tuple ব্যবহার করুন।

৩. টাইপ চেক করুন: কোডের আগে type() বা isinstance() ব্যবহার করুন।

৪. Type Hints ব্যবহার করুন: Python 3.5+ এ Type Hints যোগ করুন।

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

---

🏋️ ব্যায়াম (Exercises)

১. আপনার নাম, বয়স, জিপিএ, এবং সক্রিয় কিনা—এই ডেটাগুলো বিভিন্ন টাইপে সংরক্ষণ করুন।

২. একটি লিস্ট তৈরি করুন এবং তাতে ৫টি সংখ্যা যোগ করুন।

৩. একটি ডিকশনারি তৈরি করুন যাতে ৩ জন শিক্ষার্থীর তথ্য থাকে।

৪. একটি টাপল তৈরি করুন এবং তার একটি আইটেম পরিবর্তনের চেষ্টা করুন (ভুল দেখুন)।

৫. একটি সেট তৈরি করুন এবং ডুপ্লিকেট আইটেম যোগ করুন (কী হয় দেখুন)।

৬. int(), str(), list(), tuple() ব্যবহার করে ডেটা কনভার্ট করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ডেটা টাইপ ডেমো

একটি Python স্ক্রিপ্ট তৈরি করুন যা সব ডেটা টাইপ ডেমনস্ট্রেট করে।

```python
# Data Types Demo
print("=" * 50)
print("Python Data Types Demo")
print("=" * 50)

# Numeric Types
print("\n1. Numeric Types:")
num_int = 25
num_float = 3.14
num_complex = 3 + 4j
print(f"int: {num_int}, Type: {type(num_int)}")
print(f"float: {num_float}, Type: {type(num_float)}")
print(f"complex: {num_complex}, Type: {type(num_complex)}")

# Sequence Types
print("\n2. Sequence Types:")
text = "Hello"
my_list = [1, 2, 3, 4, 5]
my_tuple = (10, 20, 30)
my_range = range(5)
print(f"str: {text}, Type: {type(text)}")
print(f"list: {my_list}, Type: {type(my_list)}")
print(f"tuple: {my_tuple}, Type: {type(my_tuple)}")
print(f"range: {list(my_range)}, Type: {type(my_range)}")

# Mapping Type
print("\n3. Mapping Type:")
my_dict = {"name": "John", "age": 25}
print(f"dict: {my_dict}, Type: {type(my_dict)}")

# Set Types
print("\n4. Set Types:")
my_set = {1, 2, 3, 4, 5}
print(f"set: {my_set}, Type: {type(my_set)}")

# Boolean Type
print("\n5. Boolean Type:")
is_true = True
is_false = False
print(f"bool: {is_true}, Type: {type(is_true)}")
print(f"bool: {is_false}, Type: {type(is_false)}")

# None Type
print("\n6. None Type:")
nothing = None
print(f"None: {nothing}, Type: {type(nothing)}")

print("\n" + "=" * 50)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ ডেটা টাইপ:

Skillion একটি Django প্রকল্প। Django-তে বিভিন্ন ডেটা টাইপ ব্যবহার করা হয়:

১. Model-এ ডেটা টাইপ:

```python
# models.py
class Student(models.Model):
    name = models.CharField(max_length=100)  # str
    age = models.IntegerField()              # int
    gpa = models.FloatField()                # float
    is_active = models.BooleanField(default=True)  # bool
    enrolled_date = models.DateField()       # date
```

২. View-এ ডেটা টাইপ:

```python
# views.py
def student_list(request):
    students = Student.objects.all()  # QuerySet (list-like)
    context = {
        'students': students,         # list
        'title': "All Students",      # str
        'count': students.count(),    # int
        'is_authenticated': request.user.is_authenticated  # bool
    }
    return render(request, 'students/list.html', context)
```

৩. API-তে ডেটা টাইপ:

```python
# serializers.py
class StudentSerializer(serializers.Serializer):
    name = serializers.CharField()   # str
    age = serializers.IntegerField() # int
    gpa = serializers.FloatField()   # float
    is_active = serializers.BooleanField()  # bool
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Python-এর ডেটা টাইপ কী কী?

উত্তর: Python-এর প্রধান ডেটা টাইপ: int, float, complex (Numeric); str, list, tuple, range (Sequence); dict (Mapping); set, frozenset (Set); bool (Boolean); NoneType (None)।

---

প্রশ্ন ২: Mutable এবং Immutable ডেটা টাইপের মধ্যে পার্থক্য কী?

উত্তর: Mutable টাইপ পরিবর্তনযোগ্য (list, dict, set), Immutable টাইপ অপরিবর্তনীয় (int, float, str, tuple, bool)। Mutable টাইপে ডেটা পরিবর্তন করা যায়, Immutable টাইপে নতুন ডেটা তৈরি করতে হয়।

---

প্রশ্ন ৩: list এবং tuple-এর মধ্যে পার্থক্য কী?

উত্তর: list mutable (পরিবর্তনযোগ্য), tuple immutable (অপরিবর্তনীয়)। list বেশি মেমোরি নেয়, tuple কম নেয়। list ধীর, tuple দ্রুত। list পরিবর্তনশীল ডেটার জন্য, tuple স্থির ডেটার জন্য।

---

প্রশ্ন ৪: ডেটা টাইপ কীভাবে চেক করবেন?

উত্তর: type() ফাংশন ব্যবহার করে। যেমন: type(x)। অথবা isinstance(x, int) ব্যবহার করে নির্দিষ্ট টাইপ চেক করা যায়।

---

প্রশ্ন ৫: ডেটা টাইপ কনভার্সন কী?

উত্তর: ডেটা টাইপ কনভার্সন হলো একটি ডেটা টাইপ থেকে অন্য ডেটা টাইপে পরিবর্তন করা। যেমন: int("123") → 123, str(25) → "25"।

---

প্রশ্ন ৬: ডিকশনারির বৈশিষ্ট্য কী?

উত্তর: ডিকশনারি হলো কী-ভ্যালু পেয়ারের সংগ্রহ। কী অনন্য (Unique) এবং ইমিউটেবল (Immutable) হতে হবে। ভ্যালু যেকোনো ডেটা টাইপের হতে পারে। Python 3.7+ এ অর্ডারযুক্ত (Ordered)।

---

প্রশ্ন ৭: সেটের বৈশিষ্ট্য কী?

উত্তর: সেট হলো অনন্য (Unique) আইটেমের সংগ্রহ। অর্ডারহীন (Unordered) এবং পরিবর্তনযোগ্য (Mutable)। ডুপ্লিকেট আইটেম থাকতে পারে না। ইনডেক্স দিয়ে অ্যাক্সেস করা যায় না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 11 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই