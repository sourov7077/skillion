অধ্যায় ১৮: Python Type Conversion

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Python-এর Numbers সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Type Conversion (টাইপ কনভার্সন) সম্পর্কে জানবো। Type Conversion হলো একটি ডেটা টাইপ থেকে অন্য ডেটা টাইপে পরিবর্তন করার প্রক্রিয়া। Django-তে Type Conversion ব্যাপকভাবে ব্যবহৃত হয়—ইনপুট প্রসেসিং, ডেটাবেস কোয়েরি, টেমপ্লেট রেন্ডারিং—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Type Conversion সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Type Conversion কী এবং কেন এটি দরকার
• Implicit Type Conversion (স্বয়ংক্রিয়)
• Explicit Type Conversion (স্পষ্ট)
• int() - Integer-এ কনভার্ট
• float() - Float-এ কনভার্ট
• str() - String-এ কনভার্ট
• list() - List-এ কনভার্ট
• tuple() - Tuple-এ কনভার্ট
• set() - Set-এ কনভার্ট
• dict() - Dictionary-এ কনভার্ট
• bool() - Boolean-এ কনভার্ট
• bytes() - Bytes-এ কনভার্ট
• Type Checking (isinstance, type)
• Type Conversion এর ব্যবহারিক উদাহরণ
• Type Conversion এর সুবিধা ও অসুবিধা

───────────

১৮.১ Type Conversion কী?

১৮.১.১ Type Conversion-এর সংজ্ঞা

Type Conversion (টাইপ কনভার্সন) হলো একটি ডেটা টাইপ থেকে অন্য ডেটা টাইপে পরিবর্তন করার প্রক্রিয়া। Python-এ দুই ধরনের Type Conversion আছে:

· Implicit Type Conversion (স্বয়ংক্রিয়) - Python নিজে থেকেই করে
· Explicit Type Conversion (স্পষ্ট) - ডেভেলপার নিজে করে

সহজ ভাষায়: Type Conversion হলো একটি ডেটাকে অন্য ডেটা টাইপে রূপান্তরিত করা। যেমন: "123" (String) কে 123 (Integer)-এ পরিবর্তন করা।

১৮.১.২ Type Conversion-এর সাদৃশ্য (Analogy)

Type Conversion বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি ইংরেজি বই আছে। আপনি এটি বাংলায় অনুবাদ করতে চান। অনুবাদ হলো Type Conversion-এর মতো—একটি ভাষা থেকে অন্য ভাষায় রূপান্তর।

Type Conversion ঠিক তেমনই—একটি ডেটা টাইপ থেকে অন্য ডেটা টাইপে রূপান্তর।

১৮.১.৩ কেন Type Conversion দরকার?

Type Conversion দরকার কারণ:

১. ইনপুট প্রসেসিং: ব্যবহারকারীর ইনপুট সবসময় String-এ আসে, কিন্তু আমাদের Integer বা Float দরকার হয়।

২. ডেটা প্রসেসিং: বিভিন্ন টাইপের ডেটা একসাথে কাজ করলে Conversion দরকার হয়।

৩. ডেটাবেস: ডেটাবেস থেকে আসা ডেটা Python টাইপে কনভার্ট করতে হয়।

৪. আউটপুট: Python ডেটাকে String-এ কনভার্ট করে আউটপুট দিতে হয়।

---

১৮.২ Implicit Type Conversion (স্বয়ংক্রিয়)

১৮.২.১ Implicit Type Conversion কী?

Implicit Type Conversion হলো Python-এর স্বয়ংক্রিয় (Automatic) টাইপ পরিবর্তন। যখন Python দেখে যে দুটি ভিন্ন টাইপের ডেটা একসাথে ব্যবহার করা হচ্ছে, তখন এটি স্বয়ংক্রিয়ভাবে একটি টাইপকে অন্য টাইপে কনভার্ট করে।

১৮.২.২ Implicit Type Conversion-এর উদাহরণ

```python
# int + float = float (স্বয়ংক্রিয়)
x = 5        # int
y = 3.14     # float
z = x + y    # float (8.14)
print(z)          # 8.14
print(type(z))    # <class 'float'>

# int + bool = int (স্বয়ংক্রিয়)
x = 5        # int
y = True     # bool (True = 1)
z = x + y    # int (6)
print(z)          # 6
print(type(z))    # <class 'int'>

# float + bool = float (স্বয়ংক্রিয়)
x = 5.5      # float
y = True     # bool (True = 1)
z = x + y    # float (6.5)
print(z)          # 6.5
print(type(z))    # <class 'float'>

# int + complex = complex (স্বয়ংক্রিয়)
x = 5        # int
y = 3 + 4j   # complex
z = x + y    # complex (8+4j)
print(z)          # (8+4j)
print(type(z))    # <class 'complex'>
```

১৮.২.৩ Implicit Type Conversion-এর নিয়ম

Python-এ Implicit Type Conversion-এর কিছু নিয়ম আছে:

```python
# Hierarchy: int → float → complex
# Smaller → Larger (নিচের দিকে যায়)

# int → float (স্বয়ংক্রিয়)
print(5 / 2)      # 2.5 (int / int = float)

# int → float (স্বয়ংক্রিয়)
print(5 + 3.14)   # 8.14 (int + float = float)

# int → complex (স্বয়ংক্রিয়)
print(5 + 3j)     # (5+3j) (int + complex = complex)

# float → complex (স্বয়ংক্রিয়)
print(5.5 + 3j)   # (5.5+3j) (float + complex = complex)

# ❌ String + int (Implicit Conversion হয় না)
# print("5" + 3)  # TypeError: can only concatenate str (not "int") to str
```

১৮.২.৪ Implicit Type Conversion-এর সীমাবদ্ধতা

```python
# ❌ String + int (কাজ করে না)
# result = "Hello" + 5  # TypeError

# ❌ String + float (কাজ করে না)
# result = "Hello" + 5.5  # TypeError

# ❌ String + bool (কাজ করে না)
# result = "Hello" + True  # TypeError

# ❌ List + int (কাজ করে না)
# result = [1, 2] + 3  # TypeError

# সঠিক পদ্ধতি: Explicit Conversion
result = "Hello" + str(5)  # Hello5
result = [1, 2] + [3]      # [1, 2, 3]
```

---

১৮.৩ Explicit Type Conversion (স্পষ্ট)

১৮.৩.১ Explicit Type Conversion কী?

Explicit Type Conversion হলো ডেভেলপার নিজে স্পষ্টভাবে (Explicitly) টাইপ পরিবর্তন করা। Python-এর বিল্ট-ইন ফাংশন ব্যবহার করে করা হয়।

১৮.৩.২ Explicit Type Conversion-এর ফাংশনসমূহ

ফাংশন বিবরণ উদাহরণ
int() Integer-এ কনভার্ট int("123") → 123
float() Float-এ কনভার্ট float("3.14") → 3.14
str() String-এ কনভার্ট str(123) → "123"
list() List-এ কনভার্ট list("hello") → ['h','e','l','l','o']
tuple() Tuple-এ কনভার্ট tuple([1,2,3]) → (1,2,3)
set() Set-এ কনভার্ট set([1,2,2,3]) → {1,2,3}
dict() Dictionary-এ কনভার্ট dict([('a',1)]) → {'a':1}
bool() Boolean-এ কনভার্ট bool(1) → True
bytes() Bytes-এ কনভার্ট bytes("hi", 'utf-8') → b'hi'

---

১৮.4 int() - Integer-এ কনভার্ট

১৮.৪.১ int() ফাংশন

int() ফাংশন একটি ডেটাকে Integer-এ কনভার্ট করে।

```python
# String থেকে int
print(int("123"))        # 123
print(int("-456"))       # -456
print(int("  789  "))    # 789 (স্পেস সরিয়ে)

# float থেকে int
print(int(3.14))         # 3 (ভগ্নাংশ কেটে যায়)
print(int(-3.14))        # -3
print(int(3.99))         # 3 (রাউন্ড আপ হয় না)

# bool থেকে int
print(int(True))         # 1
print(int(False))        # 0

# বেস (Base) সহ int
print(int("1010", 2))    # 10 (বাইনারি থেকে)
print(int("31", 8))      # 25 (অক্টাল থেকে)
print(int("19", 16))     # 25 (হেক্সাডেসিমেল থেকে)

# ❌ ভুল ইনপুট
# print(int("3.14"))     # ValueError
# print(int("hello"))    # ValueError
# print(int("123a"))     # ValueError
```

১৮.৪.২ int() - লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: num = int("123")
─────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
"123" স্ট্রিংটিকে Integer-এ কনভার্ট করার জন্য, যাতে গাণিতিক অপারেশন করা যায়।

⚙️ এই লাইন কী করে (What this line does):

1. int() ফাংশন কল করে
2. "123" স্ট্রিংটি পাস করে
3. স্ট্রিংটি পার্স (Parse) করে
4. Integer মান 123 তৈরি করে
5. num ভেরিয়েবলে সংরক্ষণ করে

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
"123" স্ট্রিং হিসেবে থাকত, গাণিতিক অপারেশন করা যেত না (যেমন: "123" + 5 → Error)।

🧠 Python Internal Behaviour:

1. int() ফাংশন "123" স্ট্রিংটি পড়ে
2. প্রতিটি অক্ষর চেক করে (০-৯ কিনা)
3. ASCII মান থেকে সংখ্যায় কনভার্ট করে
4. ১০ এর ঘাত দিয়ে গুণ করে যোগ করে
5. Integer অবজেক্ট তৈরি করে

───────────
Word 1: int
━━━━━━━━━━━━━━━
অর্থ: Integer (পূর্ণসংখ্যা)
উদ্দেশ্য: ডেটাকে Integer-এ কনভার্ট করা
Grammar: int(value, base=10)
Python কেন ব্যবহার করে: টাইপ কনভার্সনের জন্য
উদাহরণ: int("123"), int(3.14), int(True)

───────────
Word 2: (
━━━━━━━━━━━━━━━
অর্থ: বন্ধনী খোলা
উদ্দেশ্য: ফাংশনের আর্গুমেন্ট শুরু করা
Grammar: ফাংশনের নামের পর বন্ধনী দিতে হয়

───────────
Word 3: "123"
━━━━━━━━━━━━━━━━
অর্থ: একটি স্ট্রিং (টেক্সট)
উদ্দেশ্য: Integer-এ কনভার্ট করার ইনপুট
Grammar: ডাবল কোটেশন বা সিঙ্গেল কোটেশনের মধ্যে লিখতে হয়

───────────
Word 4: )
━━━━━━━━━━━━━━━
অর্থ: বন্ধনী বন্ধ
উদ্দেশ্য: ফাংশনের আর্গুমেন্ট শেষ করা

---

১৮.5 float() - Float-এ কনভার্ট

১৮.৫.১ float() ফাংশন

float() ফাংশন একটি ডেটাকে Float-এ কনভার্ট করে।

```python
# String থেকে float
print(float("3.14"))        # 3.14
print(float("-2.5"))        # -2.5
print(float("  99.99  "))   # 99.99 (স্পেস সরিয়ে)

# int থেকে float
print(float(5))             # 5.0
print(float(-3))            # -3.0

# bool থেকে float
print(float(True))          # 1.0
print(float(False))         # 0.0

# Scientific notation
print(float("1.5e3"))       # 1500.0
print(float("1.5e-3"))      # 0.0015

# ❌ ভুল ইনপুট
# print(float("hello"))     # ValueError
# print(float("123a"))      # ValueError
```

---

১৮.6 str() - String-এ কনভার্ট

১৮.৬.১ str() ফাংশন

str() ফাংশন একটি ডেটাকে String-এ কনভার্ট করে।

```python
# int থেকে str
print(str(123))             # "123"
print(str(-456))            # "-456"

# float থেকে str
print(str(3.14))            # "3.14"
print(str(-2.5))            # "-2.5"

# bool থেকে str
print(str(True))            # "True"
print(str(False))           # "False"

# list থেকে str
print(str([1, 2, 3]))       # "[1, 2, 3]"

# dict থেকে str
print(str({"a": 1}))        # "{'a': 1}"

# None থেকে str
print(str(None))            # "None"

# বিভিন্ন টাইপের সাথে str
age = 25
print("I am " + str(age) + " years old")  # I am 25 years old
```

---

১৮.7 list() - List-এ কনভার্ট

১৮.৭.১ list() ফাংশন

list() ফাংশন একটি ডেটাকে List-এ কনভার্ট করে।

```python
# String থেকে list
print(list("hello"))        # ['h', 'e', 'l', 'l', 'o']
print(list("123"))          # ['1', '2', '3']

# tuple থেকে list
print(list((1, 2, 3)))      # [1, 2, 3]
print(list(("a", "b")))     # ['a', 'b']

# set থেকে list
print(list({1, 2, 3}))      # [1, 2, 3] (অর্ডার ভিন্ন হতে পারে)

# range থেকে list
print(list(range(5)))       # [0, 1, 2, 3, 4]
print(list(range(2, 8)))    # [2, 3, 4, 5, 6, 7]

# dict থেকে list (শুধু কী)
print(list({"a": 1, "b": 2}))  # ['a', 'b']

# ❌ int থেকে list
# print(list(5))            # TypeError: 'int' object is not iterable
```

---

১৮.8 tuple() - Tuple-এ কনভার্ট

১৮.৮.১ tuple() ফাংশন

tuple() ফাংশন একটি ডেটাকে Tuple-এ কনভার্ট করে।

```python
# String থেকে tuple
print(tuple("hello"))       # ('h', 'e', 'l', 'l', 'o')

# list থেকে tuple
print(tuple([1, 2, 3]))     # (1, 2, 3)
print(tuple(["a", "b"]))    # ('a', 'b')

# set থেকে tuple
print(tuple({1, 2, 3}))     # (1, 2, 3) (অর্ডার ভিন্ন হতে পারে)

# range থেকে tuple
print(tuple(range(5)))      # (0, 1, 2, 3, 4)

# dict থেকে tuple (শুধু কী)
print(tuple({"a": 1, "b": 2}))  # ('a', 'b')
```

---

১৮.9 set() - Set-এ কনভার্ট

১৮.৯.১ set() ফাংশন

set() ফাংশন একটি ডেটাকে Set-এ কনভার্ট করে (ডুপ্লিকেট সরিয়ে)।

```python
# String থেকে set
print(set("hello"))         # {'h', 'e', 'l', 'o'} (ডুপ্লিকেট সরিয়ে)

# list থেকে set
print(set([1, 2, 2, 3, 3])) # {1, 2, 3} (ডুপ্লিকেট সরিয়ে)

# tuple থেকে set
print(set((1, 2, 2, 3)))    # {1, 2, 3}

# range থেকে set
print(set(range(5)))        # {0, 1, 2, 3, 4}

# dict থেকে set (শুধু কী)
print(set({"a": 1, "b": 2}))  # {'a', 'b'}
```

---

১৮.10 dict() - Dictionary-এ কনভার্ট

১৮.১০.১ dict() ফাংশন

dict() ফাংশন একটি ডেটাকে Dictionary-এ কনভার্ট করে।

```python
# Tuple এর লিস্ট থেকে dict
pairs = [("a", 1), ("b", 2), ("c", 3)]
print(dict(pairs))          # {'a': 1, 'b': 2, 'c': 3}

# Tuple এর টাপল থেকে dict
pairs = (("a", 1), ("b", 2))
print(dict(pairs))          # {'a': 1, 'b': 2}

# Keyword arguments থেকে dict
print(dict(a=1, b=2, c=3))  # {'a': 1, 'b': 2, 'c': 3}

# Empty dict
print(dict())               # {}
```

---

১৮.11 bool() - Boolean-এ কনভার্ট

১৮.১১.১ bool() ফাংশন

bool() ফাংশন একটি ডেটাকে Boolean-এ কনভার্ট করে।

```python
# Truthy values (True)
print(bool(1))              # True
print(bool(5))              # True
print(bool(-1))             # True
print(bool(3.14))           # True
print(bool("Hello"))        # True
print(bool(" "))            # True
print(bool([1, 2]))         # True
print(bool({"a": 1}))       # True
print(bool({1, 2}))         # True

# Falsy values (False)
print(bool(0))              # False
print(bool(0.0))            # False
print(bool(""))             # False
print(bool([]))             # False
print(bool(()))             # False
print(bool({}))             # False
print(bool(set()))          # False
print(bool(None))           # False
```

১৮.১১.২ Truthy এবং Falsy Values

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

১৮.12 bytes() - Bytes-এ কনভার্ট

১৮.১২.১ bytes() ফাংশন

bytes() ফাংশন একটি ডেটাকে Bytes-এ কনভার্ট করে।

```python
# String থেকে bytes
print(bytes("hello", 'utf-8'))  # b'hello'
print(bytes("hello", 'ascii'))  # b'hello'

# list থেকে bytes
print(bytes([72, 101, 108, 108, 111]))  # b'Hello'

# int থেকে bytes
print(bytes(5))              # b'\x00\x00\x00\x00\x00'
```

---

১৮.13 Type Checking

১৮.১৩.১ type() ফাংশন

type() ফাংশন একটি ডেটার টাইপ চেক করে।

```python
# টাইপ চেক
print(type(5))              # <class 'int'>
print(type(3.14))           # <class 'float'>
print(type("Hello"))        # <class 'str'>
print(type([1, 2]))         # <class 'list'>
print(type((1, 2)))         # <class 'tuple'>
print(type({"a": 1}))       # <class 'dict'>
print(type({1, 2}))         # <class 'set'>
print(type(True))           # <class 'bool'>
print(type(None))           # <class 'NoneType'>
```

১৮.১৩.২ isinstance() ফাংশন

isinstance() ফাংশন একটি ডেটা নির্দিষ্ট টাইপের কিনা চেক করে।

```python
# isinstance() ব্যবহার
x = 5
print(isinstance(x, int))       # True
print(isinstance(x, float))     # False
print(isinstance(x, (int, float)))  # True (অথবা)

# বিভিন্ন টাইপ চেক
print(isinstance("Hello", str))     # True
print(isinstance([1, 2], list))     # True
print(isinstance({"a": 1}, dict))   # True
print(isinstance(True, bool))       # True

# Inheritance চেক
class Animal:
    pass

class Dog(Animal):
    pass

dog = Dog()
print(isinstance(dog, Dog))         # True
print(isinstance(dog, Animal))      # True (Dog is Animal)
```

---

১৮.14 Type Conversion-এর ব্যবহারিক উদাহরণ

১৮.১৪.১ ইউজার ইনপুট প্রসেসিং

```python
# ইউজার ইনপুট সবসময় String হয়
age_str = input("Enter your age: ")
print(type(age_str))  # <class 'str'>

# String থেকে Integer-এ কনভার্ট
age = int(age_str)
print(type(age))  # <class 'int'>

# এখন গাণিতিক অপারেশন করা যায়
next_age = age + 1
print(f"Next year you will be {next_age} years old")

# Float ইনপুট
price_str = input("Enter price: ")
price = float(price_str)
print(f"Price with tax: {price * 1.15:.2f}")
```

১৮.১৪.২ ডেটা প্রসেসিং

```python
# CSV ডেটা প্রসেসিং
data = [
    ["John", "25", "3.75"],
    ["Alice", "22", "3.90"],
    ["Bob", "20", "3.50"]
]

# Type Conversion
processed = []
for row in data:
    name = row[0]                    # str (কনভার্ট দরকার নেই)
    age = int(row[1])                # str → int
    gpa = float(row[2])              # str → float
    processed.append((name, age, gpa))

print(processed)
# [('John', 25, 3.75), ('Alice', 22, 3.9), ('Bob', 20, 3.5)]
```

১৮.১৪.৩ ফাইল থেকে ডেটা পড়া

```python
# ফাইল থেকে ডেটা পড়া
with open('data.txt', 'r') as file:
    lines = file.readlines()

# Type Conversion
numbers = []
for line in lines:
    line = line.strip()
    if line:  # খালি লাইন এড়িয়ে
        num = int(line)  # str → int
        numbers.append(num)

print(f"Sum: {sum(numbers)}")
print(f"Average: {sum(numbers) / len(numbers):.2f}")
```

---

১৮.15 Type Conversion-এর সুবিধা ও অসুবিধা

১৮.১৫.১ সুবিধা (Advantages)

সুবিধা ব্যাখ্যা
নমনীয়তা বিভিন্ন টাইপের ডেটা একসাথে কাজ করে
ইনপুট প্রসেসিং ইউজার ইনপুট প্রসেস করা সহজ
ডেটা প্রসেসিং ডেটা প্রসেসিং সহজ
এরর হ্যান্ডলিং টাইপ এরর হ্যান্ডেল করা সহজ

১৮.১৫.২ অসুবিধা (Disadvantages)

অসুবিধা ব্যাখ্যা
পারফরম্যান্স কিছু কনভার্সন ধীর
ডেটা লস Float থেকে int-এ কনভার্ট করলে ডেটা লস হয়
এরর ভুল কনভার্সন এরর দেয়

---

───────────

📝 সারাংশ (Summary)

· Type Conversion হলো একটি ডেটা টাইপ থেকে অন্য ডেটা টাইপে পরিবর্তন
· Implicit Type Conversion - Python স্বয়ংক্রিয়ভাবে করে
· Explicit Type Conversion - ডেভেলপার নিজে করে
· int() - Integer-এ কনভার্ট
· float() - Float-এ কনভার্ট
· str() - String-এ কনভার্ট
· list() - List-এ কনভার্ট
· tuple() - Tuple-এ কনভার্ট
· set() - Set-এ কনভার্ট
· dict() - Dictionary-এ কনভার্ট
· bool() - Boolean-এ কনভার্ট
· type() - টাইপ চেক
· isinstance() - নির্দিষ্ট টাইপ চেক

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
String + int str() ব্যবহার করুন
int-এ ভুল ফরম্যাট সঠিক ফরম্যাট দিন
Float থেকে int-এ ডেটা লস রাউন্ডিং ব্যবহার করুন
Type Conversion ভুলে যাওয়া প্রয়োজন মতো কনভার্ট করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. ইনপুট সবসময় String: ইউজার ইনপুট সবসময় String হয়, প্রয়োজন মতো কনভার্ট করুন।

২. isinstance() ব্যবহার করুন: টাইপ চেকের জন্য type() এর পরিবর্তে isinstance() ব্যবহার করুন।

৩. try-except ব্যবহার করুন: কনভার্সন এরর হ্যান্ডেলের জন্য।

```python
try:
    age = int(input("Enter age: "))
except ValueError:
    print("Invalid input! Please enter a number.")
```

---

🏋️ ব্যায়াম (Exercises)

১. "123" স্ট্রিংটি Integer-এ কনভার্ট করুন।

২. 3.14 Float-টি String-এ কনভার্ট করুন।

৩. একটি List থেকে Tuple তৈরি করুন।

৪. একটি String থেকে List তৈরি করুন।

৫. একটি List থেকে Set তৈরি করুন (ডুপ্লিকেট সরিয়ে)।

৬. একটি Tuple-এর লিস্ট থেকে Dictionary তৈরি করুন।

৭. ইউজারের কাছ থেকে বয়স ইনপুট নিয়ে Integer-এ কনভার্ট করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: টাইপ কনভার্টার টুল

```python
# Type Converter Tool
print("=" * 50)
print("TYPE CONVERTER TOOL")
print("=" * 50)

def convert_type(value, target_type):
    try:
        if target_type == 'int':
            return int(value)
        elif target_type == 'float':
            return float(value)
        elif target_type == 'str':
            return str(value)
        elif target_type == 'list':
            return list(value)
        elif target_type == 'tuple':
            return tuple(value)
        elif target_type == 'set':
            return set(value)
        elif target_type == 'bool':
            return bool(value)
        else:
            return "Invalid target type"
    except ValueError as e:
        return f"Conversion error: {e}"

while True:
    print("\n" + "=" * 40)
    print("1. Convert to int")
    print("2. Convert to float")
    print("3. Convert to str")
    print("4. Convert to list")
    print("5. Convert to tuple")
    print("6. Convert to set")
    print("7. Convert to bool")
    print("8. Exit")
    
    choice = input("\nEnter your choice (1-8): ")
    
    if choice == "8":
        print("Goodbye!")
        break
    
    type_map = {
        '1': 'int',
        '2': 'float',
        '3': 'str',
        '4': 'list',
        '5': 'tuple',
        '6': 'set',
        '7': 'bool'
    }
    
    if choice in type_map:
        value = input("Enter value to convert: ")
        result = convert_type(value, type_map[choice])
        print(f"\nOriginal: {value} (Type: {type(value).__name__})")
        print(f"Converted: {result} (Type: {type(result).__name__})")
    else:
        print("Invalid choice!")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Type Conversion:

Skillion একটি Django প্রকল্প। Django-তে Type Conversion ব্যবহার করা হয়:

১. View-এ Type Conversion:

```python
# views.py
def student_detail(request, student_id):
    # student_id String আসে, int দরকার
    student_id = int(student_id)  # Type Conversion
    student = get_object_or_404(Student, id=student_id)
    return render(request, 'students/detail.html', {'student': student})
```

২. Form-এ Type Conversion:

```python
# forms.py
class EnrollmentForm(forms.Form):
    student_id = forms.IntegerField()
    course_id = forms.IntegerField()
    
    def clean(self):
        cleaned_data = super().clean()
        # String থেকে int-এ কনভার্ট
        student_id = int(cleaned_data.get('student_id'))
        course_id = int(cleaned_data.get('course_id'))
        return cleaned_data
```

৩. Template-এ Type Conversion:

```html
<!-- detail.html -->
<p>Price: ${{ course.price|floatformat:2 }}</p>
<p>Students: {{ course.students.count }}</p>
<p>Discount: {{ course.discount }}%</p>
```

৪. Model-এ Type Conversion:

```python
# models.py
class Course(models.Model):
    price = models.DecimalField(max_digits=10, decimal_places=2)
    
    def get_discounted_price(self, discount):
        # Decimal থেকে float-এ কনভার্ট
        discount_decimal = Decimal(str(discount))
        return self.price * (1 - discount_decimal / 100)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Type Conversion কী?

উত্তর: Type Conversion হলো একটি ডেটা টাইপ থেকে অন্য ডেটা টাইপে পরিবর্তন করার প্রক্রিয়া। Python-এ দুই ধরনের Type Conversion আছে: Implicit (স্বয়ংক্রিয়) এবং Explicit (স্পষ্ট)।

---

প্রশ্ন ২: Implicit এবং Explicit Type Conversion-এর মধ্যে পার্থক্য কী?

উত্তর: Implicit Conversion Python নিজে করে (স্বয়ংক্রিয়), Explicit Conversion ডেভেলপার নিজে করে (স্পষ্টভাবে)। Implicit Conversion নিরাপদ, Explicit Conversion এ ডেটা লস হতে পারে।

---

প্রশ্ন ৩: int("123") কী করে?

উত্তর: int("123") স্ট্রিং "123" কে Integer 123-এ কনভার্ট করে। এটি গাণিতিক অপারেশনের জন্য উপযোগী করে তোলে।

---

প্রশ্ন ৪: str(123) কী করে?

উত্তর: str(123) Integer 123 কে String "123"-এ কনভার্ট করে। এটি টেক্সট অপারেশনের জন্য উপযোগী করে তোলে।

---

প্রশ্ন ৫: Type Conversion-এর সময় কোন এরর আসতে পারে?

উত্তর: ValueError যখন ভুল ফরম্যাটের ডেটা কনভার্ট করার চেষ্টা করা হয়। যেমন: int("hello") → ValueError।

---

প্রশ্ন ৬: type() এবং isinstance()-এর মধ্যে পার্থক্য কী?

উত্তর: type() ডেটার টাইপ রিটার্ন করে, isinstance() ডেটা নির্দিষ্ট টাইপের কিনা চেক করে। isinstance() Inheritance-এর ক্ষেত্রে ভালো কাজ করে।

---

প্রশ্ন ৭: Truthy এবং Falsy Values কী?

উত্তর: Truthy Values True হিসেবে বিবেচিত হয় (যেমন: 1, "Hello", [1, 2])। Falsy Values False হিসেবে বিবেচিত হয় (যেমন: 0, "", [], {} , None)।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 18 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই