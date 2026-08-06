অধ্যায় ১৩: Python Tuples

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Python-এর List সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Tuple (টাপল) সম্পর্কে জানবো। Tuple হলো List-এর মতোই, কিন্তু একটি গুরুত্বপূর্ণ পার্থক্য সহ—Tuple অপরিবর্তনীয় (Immutable)। অর্থাৎ, Tuple তৈরি করার পর এর আইটেম পরিবর্তন করা যায় না।

এই অধ্যায়ে আমরা Python-এর Tuple সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Tuple কী এবং কেন এটি দরকার
• Tuple তৈরি করার বিভিন্ন পদ্ধতি
• Tuple-এর আইটেম অ্যাক্সেস করা (Indexing)
• Tuple-এর স্লাইসিং (Slicing)
• Tuple-এর অপরিবর্তনীয়তা (Immutability)
• Tuple-এর উপর লুপ করা (Iteration)
• Tuple-এর মেথডসমূহ (Methods)
• Tuple-এর অপারেশনসমূহ
• Tuple Unpacking
• Nested Tuple (ভিতরে Tuple)
• Tuple-এর ব্যবহারিক উদাহরণ
• List vs Tuple তুলনা
• Tuple-এর সুবিধা ও অসুবিধা

───────────

১৩.১ Tuple কী?

১৩.১.১ Tuple-এর সংজ্ঞা

Tuple (টাপল) হলো Python-এর একটি ইমিউটেবল (Immutable) এবং অর্ডারযুক্ত (Ordered) ডেটা টাইপ যা একাধিক আইটেম সংরক্ষণ করতে পারে। Tuple-এর আইটেমগুলো যেকোনো ডেটা টাইপের হতে পারে এবং ডুপ্লিকেট (Duplicate) থাকতে পারে।

সহজ ভাষায়: Tuple হলো একটি তালিকা যা তৈরি করার পর পরিবর্তন করা যায় না। আপনি এতে নতুন জিনিস যোগ করতে পারেন না, কোনো জিনিস মুছে ফেলতে পারেন না, বা পরিবর্তন করতে পারেন না।

১৩.১.২ Tuple-এর সাদৃশ্য (Analogy)

Tuple বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি স্ট্যাম্প সংগ্রহ আছে। আপনি স্ট্যাম্পগুলো একটি অ্যালবামে সাজিয়ে রেখেছেন। একবার অ্যালবাম বন্ধ করে দিলে আপনি স্ট্যাম্পের ক্রম পরিবর্তন করতে পারেন না, নতুন স্ট্যাম্প যোগ করতে পারেন না, বা কোনো স্ট্যাম্প মুছে ফেলতে পারেন না। আপনি শুধু স্ট্যাম্পগুলো দেখতে পারেন।

Tuple ঠিক তেমনই—এটি ডেটার একটি স্থির তালিকা যা আপনি শুধু পড়তে পারেন, পরিবর্তন করতে পারেন না।

১৩.১.৩ Tuple-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Immutable অপরিবর্তনীয় — আইটেম যোগ/মুছে/পরিবর্তন করা যায় না
Ordered অর্ডারযুক্ত — আইটেমের ক্রম থাকে
Heterogeneous বিভিন্ন টাইপের ডেটা থাকতে পারে
Duplicate Allowed ডুপ্লিকেট আইটেম থাকতে পারে
Indexable ইনডেক্স দিয়ে অ্যাক্সেস করা যায়
Slicable স্লাইসিং করা যায়
Nestable ভিতরে অন্য Tuple থাকতে পারে
Faster than List List-এর চেয়ে দ্রুত
Less Memory List-এর চেয়ে কম মেমোরি নেয়

---

১৩.২ Tuple তৈরি করা

১৩.২.১ খালি Tuple তৈরি করা

```python
# খালি টাপল
empty_tuple = ()
print(empty_tuple)  # ()
print(type(empty_tuple))  # <class 'tuple'>
```

১৩.২.২ আইটেম সহ Tuple তৈরি করা

```python
# বিভিন্ন ধরনের টাপল
fruits = ("apple", "banana", "cherry")
numbers = (1, 2, 3, 4, 5)
mixed = (1, "hello", 3.14, True, None)
nested = ((1, 2), (3, 4), (5, 6))

print(fruits)    # ('apple', 'banana', 'cherry')
print(numbers)   # (1, 2, 3, 4, 5)
print(mixed)     # (1, 'hello', 3.14, True, None)
```

১৩.২.৩ একটি আইটেমের Tuple

গুরুত্বপূর্ণ: একটি আইটেমের Tuple তৈরি করতে কমা (,) দিতে হবে।

```python
# ❌ ভুল: এটি Tuple না, এটি একটি স্ট্রিং
single = ("hello")
print(type(single))  # <class 'str'>

# ✅ সঠিক: একটি আইটেমের Tuple
single = ("hello",)
print(type(single))  # <class 'tuple'>
print(single)        # ('hello',)

# ✅ সঠিক: বন্ধনী ছাড়াও কাজ করে
single = "hello",
print(type(single))  # <class 'tuple'>
```

১৩.২.৪ tuple() Constructor ব্যবহার করে

```python
# tuple() constructor
numbers = tuple([1, 2, 3, 4])   # list থেকে
letters = tuple("hello")         # string থেকে
ranges = tuple(range(5))         # range থেকে

print(numbers)  # (1, 2, 3, 4)
print(letters)  # ('h', 'e', 'l', 'l', 'o')
print(ranges)   # (0, 1, 2, 3, 4)
```

১৩.২.৫ বন্ধনী ছাড়া Tuple (Tuple Packing)

```python
# বন্ধনী ছাড়া টাপল
name, age, city = "John", 25, "Dhaka"
person = name, age, city
print(person)  # ('John', 25, 'Dhaka')
print(type(person))  # <class 'tuple'>
```

---

১৩.৩ Tuple-এর আইটেম অ্যাক্সেস করা (Indexing)

১৩.৩.১ পজিটিভ ইনডেক্স (Positive Index)

পজিটিভ ইনডেক্স ০ থেকে শুরু হয় এবং বাম থেকে ডানে যায়।

```python
fruits = ("apple", "banana", "cherry", "date", "elderberry")

# পজিটিভ ইনডেক্স
print(fruits[0])   # apple   (প্রথম)
print(fruits[1])   # banana  (দ্বিতীয়)
print(fruits[2])   # cherry  (তৃতীয়)
print(fruits[3])   # date    (চতুর্থ)
print(fruits[4])   # elderberry  (পঞ্চম)

# ইনডেক্সের ভিজ্যুয়াল
# index:  0       1       2       3       4
#        (apple, banana, cherry, date, elderberry)
```

১৩.৩.২ নেগেটিভ ইনডেক্স (Negative Index)

নেগেটিভ ইনডেক্স -১ থেকে শুরু হয় এবং ডান থেকে বামে যায়।

```python
fruits = ("apple", "banana", "cherry", "date", "elderberry")

# নেগেটিভ ইনডেক্স
print(fruits[-1])   # elderberry  (শেষ)
print(fruits[-2])   # date        (শেষের আগে)
print(fruits[-3])   # cherry      (শেষের ২ আগে)
print(fruits[-4])   # banana      (শেষের ৩ আগে)
print(fruits[-5])   # apple       (প্রথম)

# নেগেটিভ ইনডেক্সের ভিজ্যুয়াল
# index: -5      -4      -3      -2      -1
#        (apple, banana, cherry, date, elderberry)
```

১৩.৩.৩ ইনডেক্স এরর (IndexError)

```python
fruits = ("apple", "banana", "cherry")

# সঠিক ইনডেক্স
print(fruits[0])  # apple
print(fruits[2])  # cherry

# ভুল ইনডেক্স
# print(fruits[3])  # ❌ IndexError: tuple index out of range
# print(fruits[-4]) # ❌ IndexError: tuple index out of range
```

---

১৩.4 Tuple-এর স্লাইসিং (Slicing)

১৩.4.১ বেসিক স্লাইসিং

স্লাইসিং সিনট্যাক্স: tuple[start:end:step]

```python
fruits = ("apple", "banana", "cherry", "date", "elderberry")

# start:end (start থেকে end-1 পর্যন্ত)
print(fruits[0:3])   # ('apple', 'banana', 'cherry')
print(fruits[1:4])   # ('banana', 'cherry', 'date')
print(fruits[2:5])   # ('cherry', 'date', 'elderberry')

# start: (start থেকে শেষ পর্যন্ত)
print(fruits[2:])    # ('cherry', 'date', 'elderberry')

# :end (শুরু থেকে end-1 পর্যন্ত)
print(fruits[:3])    # ('apple', 'banana', 'cherry')

# : (পুরো টাপল)
print(fruits[:])     # ('apple', 'banana', 'cherry', 'date', 'elderberry')
```

১৩.4.২ নেগেটিভ ইনডেক্স দিয়ে স্লাইসিং

```python
fruits = ("apple", "banana", "cherry", "date", "elderberry")

# নেগেটিভ ইনডেক্স
print(fruits[-3:])    # ('cherry', 'date', 'elderberry')
print(fruits[:-2])    # ('apple', 'banana', 'cherry')
print(fruits[-3:-1])  # ('cherry', 'date')
```

১৩.4.৩ স্টেপ (Step) সহ স্লাইসিং

```python
numbers = (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)

# স্টেপ 2 (প্রত্যেক ২য় আইটেম)
print(numbers[0:10:2])   # (0, 2, 4, 6, 8)

# স্টেপ 3
print(numbers[0:10:3])   # (0, 3, 6, 9)

# সব আইটেম (স্টেপ 1)
print(numbers[::1])      # (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)

# উল্টো (Reverse) - স্টেপ -1
print(numbers[::-1])     # (9, 8, 7, 6, 5, 4, 3, 2, 1, 0)
```

---

১৩.5 Tuple-এর অপরিবর্তনীয়তা (Immutability)

১৩.5.১ Tuple পরিবর্তন করা যায় না

```python
fruits = ("apple", "banana", "cherry")

# ❌ পরিবর্তন করা যায় না
# fruits[1] = "blueberry"  # TypeError: 'tuple' object does not support item assignment

# ❌ যোগ করা যায় না
# fruits.append("date")  # AttributeError: 'tuple' object has no attribute 'append'

# ❌ মুছে ফেলা যায় না
# fruits.remove("banana")  # AttributeError: 'tuple' object has no attribute 'remove'
```

১৩.5.২ কেন Tuple Immutable?

Tuple Immutable হওয়ার কারণ:

১. নিরাপত্তা (Security):
ডেটা দুর্ঘটনাক্রমে পরিবর্তিত হবে না।

২. পারফরম্যান্স (Performance):
Immutable ডেটা দ্রুত প্রসেস হয়।

৩. ডিকশনারির কী হিসেবে ব্যবহার:
Tuple ডিকশনারির কী (Key) হিসেবে ব্যবহার করা যায় (List পারে না)।

৪. থ্রেড-সেফটি (Thread-Safety):
একাধিক থ্রেডে নিরাপদ।

১৩.5.৩ Tuple-এর উপাদান পরিবর্তন (যদি Mutable হয়)

```python
# Tuple-এর ভিতরে List থাকলে List পরিবর্তন করা যায়
mixed = (1, 2, [3, 4], 5)
mixed[2][0] = 100
print(mixed)  # (1, 2, [100, 4], 5)  ← Tuple অপরিবর্তিত, কিন্তু List পরিবর্তিত!

# কারণ: Tuple-এর আইটেম পরিবর্তিত হয়নি, List-এর কন্টেন্ট পরিবর্তিত হয়েছে
```

---

১৩.6 Tuple-এর উপর লুপ করা (Iteration)

১৩.6.১ for লুপ

```python
fruits = ("apple", "banana", "cherry")

# বেসিক for লুপ
for fruit in fruits:
    print(fruit)
# apple
# banana
# cherry
```

১৩.6.২ ইনডেক্স সহ লুপ (enumerate)

```python
fruits = ("apple", "banana", "cherry")

# enumerate দিয়ে ইনডেক্স ও মান
for index, fruit in enumerate(fruits):
    print(f"Index {index}: {fruit}")
# Index 0: apple
# Index 1: banana
# Index 2: cherry

# enumerate শুরু ইনডেক্স পরিবর্তন
for index, fruit in enumerate(fruits, start=1):
    print(f"Position {index}: {fruit}")
# Position 1: apple
# Position 2: banana
# Position 3: cherry
```

১৩.6.৩ while লুপ

```python
fruits = ("apple", "banana", "cherry")

index = 0
while index < len(fruits):
    print(fruits[index])
    index += 1
# apple
# banana
# cherry
```

---

১৩.7 Tuple-এর মেথডসমূহ (Methods)

১৩.7.১ মেথডের তালিকা

Tuple-এর মাত্র ২টি মেথড আছে (List-এর অনেকগুলো আছে):

মেথড বিবরণ উদাহরণ
count() গণনা করে tuple.count(item)
index() ইনডেক্স খোঁজে tuple.index(item)

১৩.7.২ count() - গণনা করা

```python
fruits = ("apple", "banana", "cherry", "banana", "apple")

print(fruits.count("apple"))   # 2
print(fruits.count("banana"))  # 2
print(fruits.count("grape"))   # 0
```

১৩.7.৩ index() - ইনডেক্স খোঁজা

```python
fruits = ("apple", "banana", "cherry", "banana")

# প্রথম occurrence-এর ইনডেক্স
print(fruits.index("banana"))  # 1

# start এবং end দিয়ে খোঁজা
print(fruits.index("banana", 2))  # 3 (২ থেকে খোঁজ)

# ❌ না থাকলে ValueError
# fruits.index("grape")  # ValueError: tuple.index(x): x not in tuple
```

---

১৩.8 Tuple-এর অপারেশনসমূহ

১৩.8.১ + অপারেটর - Tuple যোগ

```python
tuple1 = (1, 2, 3)
tuple2 = (4, 5, 6)

# + দিয়ে যোগ (নতুন টাপল তৈরি)
tuple3 = tuple1 + tuple2
print(tuple3)  # (1, 2, 3, 4, 5, 6)

# tuple1 অপরিবর্তিত থাকে
print(tuple1)  # (1, 2, 3)
```

১৩.8.২ * অপারেটর - Tuple পুনরাবৃত্তি

```python
tuple1 = (1, 2, 3)

# * দিয়ে পুনরাবৃত্তি
tuple2 = tuple1 * 3
print(tuple2)  # (1, 2, 3, 1, 2, 3, 1, 2, 3)

# tuple1 অপরিবর্তিত থাকে
print(tuple1)  # (1, 2, 3)
```

১৩.8.৩ in অপারেটর - সদস্যতা পরীক্ষা

```python
fruits = ("apple", "banana", "cherry")

print("apple" in fruits)   # True
print("grape" in fruits)   # False
print("banana" not in fruits)  # False
```

১৩.8.৪ len() - দৈর্ঘ্য

```python
fruits = ("apple", "banana", "cherry")
print(len(fruits))  # 3
```

১৩.8.৫ max() এবং min()

```python
numbers = (5, 2, 8, 1, 9, 3)
print(max(numbers))  # 9
print(min(numbers))  # 1

letters = ("a", "c", "b", "e", "d")
print(max(letters))  # e
print(min(letters))  # a
```

---

১৩.9 Tuple Unpacking

১৩.9.১ বেসিক Unpacking

```python
# Tuple থেকে মান বের করা
person = ("John", 25, "Dhaka")

name, age, city = person
print(name)  # John
print(age)   # 25
print(city)  # Dhaka
```

১৩.9.২ আংশিক Unpacking (*)

```python
numbers = (1, 2, 3, 4, 5)

# * দিয়ে বাকি সব
first, *middle, last = numbers
print(first)   # 1
print(middle)  # [2, 3, 4]
print(last)    # 5

# * দিয়ে মাঝের অংশ
first, *rest = numbers
print(first)  # 1
print(rest)   # [2, 3, 4, 5]

*beginning, last = numbers
print(beginning)  # [1, 2, 3, 4]
print(last)       # 5
```

১৩.9.৩ ফাংশন থেকে Tuple রিটার্ন

```python
def get_student():
    name = "John"
    age = 25
    gpa = 3.75
    return name, age, gpa  # Tuple রিটার্ন

# Unpacking
name, age, gpa = get_student()
print(f"Name: {name}, Age: {age}, GPA: {gpa}")
# Name: John, Age: 25, GPA: 3.75
```

১৩.9.৪ Swap (বিনিময়)

```python
# সাধারণ Swap
a = 5
b = 10
a, b = b, a  # Swap
print(a)  # 10
print(b)  # 5
```

---

১৩.10 Nested Tuple (ভিতরে Tuple)

১৩.10.১ Nested Tuple তৈরি

```python
# Nested Tuple
matrix = (
    (1, 2, 3),
    (4, 5, 6),
    (7, 8, 9)
)

print(matrix)        # ((1, 2, 3), (4, 5, 6), (7, 8, 9))
print(matrix[0])     # (1, 2, 3)
print(matrix[1][1])  # 5
```

১৩.10.২ Nested Tuple-এ লুপ

```python
matrix = (
    (1, 2, 3),
    (4, 5, 6),
    (7, 8, 9)
)

# প্রতিটি আইটেম প্রিন্ট
for row in matrix:
    for item in row:
        print(item, end=" ")
    print()
# 1 2 3
# 4 5 6
# 7 8 9

# ইনডেক্স সহ
for i in range(len(matrix)):
    for j in range(len(matrix[i])):
        print(f"matrix[{i}][{j}] = {matrix[i][j]}")
```

---

১৩.11 List vs Tuple তুলনা

১৩.11.১ পার্থক্যের সারণী

বৈশিষ্ট্য List Tuple
Mutable ✅ (পরিবর্তনযোগ্য) ❌ (অপরিবর্তনীয়)
Ordered ✅ ✅
Memory বেশি নেয় কম নেয়
Speed ধীর দ্রুত
Methods অনেক (append, pop, etc.) মাত্র ২টি (count, index)
Syntax [1, 2, 3] (1, 2, 3)
Use Case পরিবর্তনশীল ডেটা স্থির ডেটা
Dictionary Key হতে পারে না হতে পারে
Unpacking সম্ভব সম্ভব

১৩.11.২ কখন List ব্যবহার করবেন

```python
# যখন ডেটা পরিবর্তন হতে পারে
students = ["John", "Alice", "Bob"]  # নতুন শিক্ষার্থী যোগ হতে পারে
students.append("Charlie")

# যখন ডেটা সংগ্রহ করছেন
results = []  # খালি লিস্ট
for i in range(10):
    results.append(i ** 2)
```

১৩.11.৩ কখন Tuple ব্যবহার করবেন

```python
# যখন ডেটা স্থির
DAYS = ("Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday")

# যখন ডেটা অপরিবর্তনীয় হতে হবে
coordinates = (10.5, 20.3)  # অবস্থান স্থির

# যখন ডেটা ডিকশনারির কী হিসেবে ব্যবহার হবে
location = {(10, 20): "Home", (30, 40): "Office"}

# যখন ফাংশন থেকে একাধিক মান রিটার্ন করতে হবে
def get_user():
    return "John", 25, "Dhaka"
```

---

১৩.12 Tuple-এর ব্যবহারিক উদাহরণ

১৩.12.১ স্টুডেন্ট গ্রেড (Tuple ব্যবহার)

```python
# স্টুডেন্ট ডেটা (Tuple)
students = (
    ("John", 25, 3.75),
    ("Alice", 22, 3.90),
    ("Bob", 20, 3.50),
    ("Charlie", 23, 3.80)
)

# সব স্টুডেন্ট দেখানো
print("All Students:")
for name, age, gpa in students:
    print(f"Name: {name}, Age: {age}, GPA: {gpa}")

# GPA অনুযায়ী সর্ট (Tuple immutable, তাই নতুন Tuple তৈরি)
sorted_students = sorted(students, key=lambda x: x[2], reverse=True)
print("\nSorted by GPA (Highest first):")
for name, age, gpa in sorted_students:
    print(f"Name: {name}, GPA: {gpa}")
```

১৩.12.২ কোঅর্ডিনেট সিস্টেম

```python
# পয়েন্টের তালিকা (Tuple)
points = (
    (0, 0),      # Origin
    (5, 3),      # Point 1
    (10, -2),    # Point 2
    (-3, 7)      # Point 3
)

# দূরত্ব গণনা
import math
def distance(p1, p2):
    return math.sqrt((p1[0] - p2[0])**2 + (p1[1] - p2[1])**2)

# Origin থেকে দূরত্ব
origin = (0, 0)
for point in points:
    dist = distance(origin, point)
    print(f"Distance from {point} to origin: {dist:.2f}")
```

---

১৩.13 Tuple-এর সুবিধা ও অসুবিধা

১৩.13.১ সুবিধা (Advantages)

সুবিধা ব্যাখ্যা
দ্রুত List-এর চেয়ে দ্রুত
কম মেমোরি List-এর চেয়ে কম মেমোরি নেয়
নিরাপদ ডেটা দুর্ঘটনাক্রমে পরিবর্তিত হবে না
থ্রেড-সেফ একাধিক থ্রেডে নিরাপদ
ডিকশনারি কী Tuple কী হিসেবে ব্যবহার করা যায়
আনপ্যাকিং সহজে আনপ্যাক করা যায়

১৩.13.২ অসুবিধা (Disadvantages)

অসুবিধা ব্যাখ্যা
পরিবর্তন করা যায় না আইটেম যোগ/মুছে/পরিবর্তন করা যায় না
কম মেথড List-এর মতো মেথড নেই
জটিল অপারেশন কিছু অপারেশন জটিল (সর্ট করতে নতুন Tuple তৈরি করতে হয়)

---

───────────

📝 সারাংশ (Summary)

· Tuple হলো ইমিউটেবল (অপরিবর্তনীয়) এবং অর্ডারযুক্ত ডেটা টাইপ
· Tuple তৈরি: (), tuple() constructor
· Immutability: Tuple পরিবর্তন করা যায় না
· Indexing: ০ থেকে শুরু, নেগেটিভ -১ থেকে
· Slicing: tuple[start:end:step]
· Methods: count(), index()
· Operators: + (যোগ), * (পুনরাবৃত্তি), in (সদস্যতা)
· Unpacking: Tuple থেকে মান বের করা
· Nested Tuple: ভিতরে Tuple থাকতে পারে
· List vs Tuple: List mutable, Tuple immutable

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
একটি আইটেমের Tuple ভুল করা কমা দিতে হবে: ("hello",)
Tuple পরিবর্তনের চেষ্টা Tuple immutable, নতুন তৈরি করুন
Tuple-এ List ব্যবহার (ডিকশনারি কী হিসেবে) Tuple ব্যবহার করুন
ভুল ইনডেক্স ব্যবহার ইনডেক্স ০ থেকে শুরু হয়

---

💡 পেশাদার টিপস (Professional Tips)

১. স্থির ডেটার জন্য Tuple ব্যবহার করুন: ডেটা পরিবর্তন না হলে Tuple ব্যবহার করুন।

২. Tuple Unpacking ব্যবহার করুন: ফাংশন থেকে একাধিক মান রিটার্নের জন্য।

৩. ডিকশনারি কী হিসেবে Tuple: একাধিক মানের কী দরকার হলে Tuple ব্যবহার করুন।

৪. Performance: বড় ডেটা সেটের জন্য Tuple List-এর চেয়ে ভালো।

---

🏋️ ব্যায়াম (Exercises)

১. ৫টি ফলের নামের একটি Tuple তৈরি করুন।

২. Tuple-এর ২য় এবং ৪র্থ আইটেম প্রিন্ট করুন।

৩. Tuple-এর শেষ আইটেম প্রিন্ট করুন (নেগেটিভ ইনডেক্স ব্যবহার করে)।

৪. Tuple-এ "banana" কতবার আছে তা গণনা করুন।

৫. Tuple-এ "cherry"-এর ইনডেক্স খুঁজুন।

৬. Tuple Unpacking ব্যবহার করে ৩টি মান আলাদা ভেরিয়েবলে নিন।

৭. একটি Tuple থেকে সব আইটেম প্রিন্ট করুন (লুপ ব্যবহার করে)।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: স্টুডেন্ট ডেটা টাপল

```python
# Student Data Management with Tuples
students = []

print("Student Data Management System")
print("-" * 40)

while True:
    print("\n1. Add Student")
    print("2. View All Students")
    print("3. Search Student")
    print("4. Exit")
    
    choice = input("Enter your choice: ")
    
    if choice == "1":
        name = input("Enter name: ")
        age = int(input("Enter age: "))
        grade = input("Enter grade: ")
        student = (name, age, grade)  # Tuple
        students.append(student)
        print(f"{name} added successfully!")
    
    elif choice == "2":
        if not students:
            print("No students found!")
        else:
            print("\nAll Students:")
            for i, (name, age, grade) in enumerate(students, 1):
                print(f"{i}. Name: {name}, Age: {age}, Grade: {grade}")
    
    elif choice == "3":
        search = input("Enter name to search: ")
        found = [s for s in students if search.lower() in s[0].lower()]
        if found:
            for name, age, grade in found:
                print(f"Name: {name}, Age: {age}, Grade: {grade}")
        else:
            print("Student not found!")
    
    elif choice == "4":
        print("Goodbye!")
        break
    
    else:
        print("Invalid choice!")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Tuple:

Skillion একটি Django প্রকল্প। Django-তে Tuple ব্যবহার করা হয়:

১. Settings-এ Tuple:

```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    # ... 
]

# Choices (ড্রপডাউনের জন্য)
GENDER_CHOICES = (
    ('M', 'Male'),
    ('F', 'Female'),
    ('O', 'Other'),
)

# Static files
STATICFILES_DIRS = (
    os.path.join(BASE_DIR, 'static'),
)

# Template directories
TEMPLATE_DIRS = (
    os.path.join(BASE_DIR, 'templates'),
)
```

২. Model-এ Choices (Tuple):

```python
# models.py
class Course(models.Model):
    COURSE_TYPE = (
        ('P', 'Programming'),
        ('W', 'Web Development'),
        ('D', 'Data Science'),
        ('M', 'Mobile Development'),
    )
    
    title = models.CharField(max_length=200)
    course_type = models.CharField(max_length=1, choices=COURSE_TYPE)
    price = models.DecimalField(max_digits=10, decimal_places=2)
```

৩. View-এ Tuple:

```python
# views.py
def get_statistics(request):
    # Tuple রিটার্ন
    total_students = Student.objects.count()
    total_courses = Course.objects.count()
    total_enrollments = Enrollment.objects.count()
    return total_students, total_courses, total_enrollments
```

৪. URL-এ Tuple:

```python
# urls.py
urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('courses.urls')),
    path('accounts/', include('accounts.urls')),
]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Tuple এবং List-এর মধ্যে পার্থক্য কী?

উত্তর: List mutable (পরিবর্তনযোগ্য), Tuple immutable (অপরিবর্তনীয়)। List বেশি মেমোরি নেয়, Tuple কম নেয়। List ধীর, Tuple দ্রুত। List-এ অনেক মেথড আছে, Tuple-এ মাত্র ২টি।

---

প্রশ্ন ২: Tuple কেন Immutable?

উত্তর: Tuple Immutable হওয়ার কারণ: নিরাপত্তা (ডেটা দুর্ঘটনাক্রমে পরিবর্তিত হবে না), পারফরম্যান্স (দ্রুত), ডিকশনারির কী হিসেবে ব্যবহার, এবং থ্রেড-সেফটি।

---

প্রশ্ন ৩: একটি আইটেমের Tuple কীভাবে তৈরি করবেন?

উত্তর: ("hello",) — কমা দিতে হবে। কমা না দিলে এটি Tuple হবে না, স্ট্রিং হবে।

---

প্রশ্ন ৪: Tuple Unpacking কী?

উত্তর: Tuple Unpacking হলো Tuple থেকে মান বের করে আলাদা ভেরিয়েবলে রাখার পদ্ধতি। যেমন: name, age, city = ("John", 25, "Dhaka")

---

প্রশ্ন ৫: Tuple-এর মেথড কী কী?

উত্তর: Tuple-এর মাত্র ২টি মেথড: count() (গণনা) এবং index() (ইনডেক্স খোঁজা)।

---

প্রশ্ন ৬: কখন List এবং কখন Tuple ব্যবহার করবেন?

উত্তর: ডেটা পরিবর্তন হতে পারে → List ব্যবহার করুন। ডেটা স্থির (অপরিবর্তনীয়) → Tuple ব্যবহার করুন। ফাংশন থেকে একাধিক মান রিটার্নের জন্য → Tuple ব্যবহার করুন।

---

প্রশ্ন ৭: Tuple-এ কী কী টাইপের ডেটা থাকতে পারে?

উত্তর: Tuple-এ যেকোনো ডেটা টাইপের ডেটা থাকতে পারে: int, float, str, bool, list, tuple, dict, set, ইত্যাদি।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 13 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই