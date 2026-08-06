অধ্যায় ১৪: Python Dictionaries

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে Python-এর List এবং Tuple সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Dictionary (ডিকশনারি) সম্পর্কে জানবো। Dictionary হলো Python-এর সবচেয়ে গুরুত্বপূর্ণ এবং শক্তিশালী ডেটা টাইপগুলোর একটি। Django-তে Dictionary ব্যাপকভাবে ব্যবহৃত হয়—Context, Settings, API Responses—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Dictionary সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Dictionary কী এবং কেন এটি দরকার
• Dictionary তৈরি করার বিভিন্ন পদ্ধতি
• Dictionary-তে কী-ভ্যালু (Key-Value) পেয়ার
• Dictionary-তে মান অ্যাক্সেস করা
• Dictionary-তে মান যোগ করা ও পরিবর্তন করা
• Dictionary থেকে মান মুছে ফেলা
• Dictionary-এর উপর লুপ করা (Iteration)
• Dictionary-এর মেথডসমূহ (Methods)
• Dictionary Comprehension
• Nested Dictionary (ভিতরে Dictionary)
• Dictionary-এর কী হিসেবে কী ব্যবহার করা যায়
• Dictionary-এর ব্যবহারিক উদাহরণ
• Dictionary-এর সুবিধা ও অসুবিধা

───────────

১৪.১ Dictionary কী?

১৪.১.১ Dictionary-এর সংজ্ঞা

Dictionary (ডিকশনারি) হলো Python-এর একটি মিউটেবল (Mutable) এবং অর্ডারযুক্ত (Ordered) ডেটা টাইপ যা কী-ভ্যালু (Key-Value) পেয়ারের সংগ্রহ সংরক্ষণ করে। প্রতিটি কী (Key) অনন্য (Unique) এবং একটি ভ্যালু (Value) এর সাথে সংযুক্ত থাকে।

সহজ ভাষায়: Dictionary হলো একটি ফোনবুক বা অভিধান যেখানে আপনি একটি নাম (Key) দিয়ে একটি মান (Value) খুঁজে পান। যেমন: "জন" নাম দিয়ে তার ফোন নম্বর খোঁজা।

১৪.১.২ Dictionary-এর সাদৃশ্য (Analogy)

Dictionary বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার হাতে একটি ফোনবুক আছে। এতে প্রতিটি ব্যক্তির নামের পাশে তার ফোন নম্বর লেখা আছে:

· "John" → "01712345678"
· "Alice" → "01898765432"
· "Bob" → "01911223344"

আপনি নাম দিয়ে ফোন নম্বর খুঁজতে পারেন, নতুন এন্ট্রি যোগ করতে পারেন, বা পুরোনো এন্ট্রি পরিবর্তন করতে পারেন। Dictionary ঠিক তেমনই—এটি কী (Key) দিয়ে ভ্যালু (Value) খোঁজার একটি উপায়।

১৪.১.৩ Dictionary-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Mutable পরিবর্তনযোগ্য — কী-ভ্যালু যোগ/মুছে/পরিবর্তন করা যায়
Ordered অর্ডারযুক্ত (Python 3.7+) — কী-ভ্যালু সংযোজনের ক্রম মনে রাখে
Key-Value Pairs প্রতিটি আইটেম একটি কী ও একটি ভ্যালু নিয়ে গঠিত
Unique Keys কী অনন্য (Unique) হতে হবে
Immutable Keys কী ইমিউটেবল (Immutable) হতে হবে (str, int, tuple)
Any Values ভ্যালু যেকোনো ডেটা টাইপের হতে পারে
Nestable ভিতরে অন্য Dictionary থাকতে পারে
Fast Lookup কী দিয়ে দ্রুত ভ্যালু খোঁজা যায়

---

১৪.২ Dictionary তৈরি করা

১৪.২.১ খালি Dictionary তৈরি করা

```python
# খালি ডিকশনারি
empty_dict = {}
print(empty_dict)  # {}
print(type(empty_dict))  # <class 'dict'>

# অথবা dict() constructor
empty_dict2 = dict()
print(empty_dict2)  # {}
```

১৪.২.২ কী-ভ্যালু সহ Dictionary তৈরি করা

```python
# বিভিন্ন ধরনের ডিকশনারি
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka",
    "is_active": True
}

print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka', 'is_active': True}
print(type(student))  # <class 'dict'>
```

১৪.২.৩ dict() Constructor ব্যবহার করে

```python
# dict() constructor
student = dict(name="John", age=25, city="Dhaka")
print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka'}

# Tuple এর লিস্ট থেকে
student = dict([("name", "John"), ("age", 25), ("city", "Dhaka")])
print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka'}
```

১৪.২.৪ fromkeys() ব্যবহার করে

```python
# সব কী-তে একই ভ্যালু
keys = ["name", "age", "city"]
student = dict.fromkeys(keys, "Unknown")
print(student)  # {'name': 'Unknown', 'age': 'Unknown', 'city': 'Unknown'}

# ডিফল্ট ভ্যালু None
student = dict.fromkeys(keys)
print(student)  # {'name': None, 'age': None, 'city': None}
```

---

১৪.৩ Dictionary-তে মান অ্যাক্সেস করা

১৪.৩.১ [] অপারেটর ব্যবহার করে

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# কী দিয়ে অ্যাক্সেস
print(student["name"])  # John
print(student["age"])   # 25
print(student["city"])  # Dhaka

# ❌ না থাকলে KeyError
# print(student["email"])  # KeyError: 'email'
```

১৪.৩.২ get() মেথড ব্যবহার করে

get() মেথড কী না থাকলে None বা ডিফল্ট মান রিটার্ন করে।

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# get() দিয়ে অ্যাক্সেস
print(student.get("name"))   # John
print(student.get("age"))    # 25

# না থাকলে None
print(student.get("email"))  # None

# না থাকলে ডিফল্ট মান
print(student.get("email", "Not Found"))  # Not Found
```

১৪.৩.৩ setdefault() মেথড ব্যবহার করে

setdefault() কী থাকলে তার মান রিটার্ন করে, না থাকলে ডিফল্ট মান সেট করে।

```python
student = {
    "name": "John",
    "age": 25
}

# কী আছে
print(student.setdefault("name"))  # John

# কী নেই (ডিফল্ট মান সেট)
print(student.setdefault("city", "Dhaka"))  # Dhaka
print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka'}

# কী নেই (ডিফল্ট None)
print(student.setdefault("country"))  # None
print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka', 'country': None}
```

---

১৪.4 Dictionary-তে মান যোগ করা ও পরিবর্তন করা

১৪.4.১ নতুন কী-ভ্যালু যোগ করা

```python
student = {
    "name": "John",
    "age": 25
}

# নতুন কী-ভ্যালু যোগ
student["city"] = "Dhaka"
print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka'}

# আরও যোগ
student["email"] = "john@email.com"
student["is_active"] = True
print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka', 'email': 'john@email.com', 'is_active': True}
```

১৪.4.২ বিদ্যমান কী-র মান পরিবর্তন করা

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# মান পরিবর্তন
student["age"] = 26
print(student["age"])  # 26

student["city"] = "New York"
print(student["city"])  # New York
```

১৪.4.৩ update() মেথড ব্যবহার করে

update() একাধিক কী-ভ্যালু আপডেট বা যোগ করে।

```python
student = {
    "name": "John",
    "age": 25
}

# আপডেট (বিদ্যমান কী পরিবর্তন, নতুন কী যোগ)
student.update({
    "age": 26,
    "city": "Dhaka",
    "email": "john@email.com"
})
print(student)  # {'name': 'John', 'age': 26, 'city': 'Dhaka', 'email': 'john@email.com'}

# Tuple এর লিস্ট দিয়ে আপডেট
student.update([("age", 27), ("country", "Bangladesh")])
print(student)  # {'name': 'John', 'age': 27, 'city': 'Dhaka', 'email': 'john@email.com', 'country': 'Bangladesh'}
```

---

১৪.5 Dictionary থেকে মান মুছে ফেলা

১৪.5.১ pop() মেথড ব্যবহার করে

pop(key) একটি কী-ভ্যালু মুছে ফেলে এবং ভ্যালু রিটার্ন করে।

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka",
    "email": "john@email.com"
}

# pop (মুছে ফেলে ও রিটার্ন করে)
removed = student.pop("email")
print(removed)   # john@email.com
print(student)   # {'name': 'John', 'age': 25, 'city': 'Dhaka'}

# না থাকলে ডিফল্ট মান
removed = student.pop("country", "Not Found")
print(removed)   # Not Found
print(student)   # {'name': 'John', 'age': 25, 'city': 'Dhaka'}

# ❌ না থাকলে KeyError (ডিফল্ট না দিলে)
# student.pop("country")  # KeyError: 'country'
```

১৪.5.২ popitem() মেথড ব্যবহার করে

popitem() শেষ যোগ করা আইটেমটি মুছে ফেলে (LIFO - Last In First Out)।

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# popitem (শেষ আইটেম মুছে)
last = student.popitem()
print(last)   # ('city', 'Dhaka')
print(student)  # {'name': 'John', 'age': 25}

# আবার popitem
last = student.popitem()
print(last)   # ('age', 25)
print(student)  # {'name': 'John'}

# আরও popitem
last = student.popitem()
print(last)   # ('name', 'John')
print(student)  # {}

# ❌ খালি ডিকশনারিতে popitem
# student.popitem()  # KeyError: 'popitem(): dictionary is empty'
```

১৪.5.৩ del কীওয়ার্ড ব্যবহার করে

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka",
    "email": "john@email.com"
}

# একটি কী মুছে
del student["email"]
print(student)  # {'name': 'John', 'age': 25, 'city': 'Dhaka'}

# একাধিক কী মুছে (Loop দিয়ে)
for key in ["city", "age"]:
    del student[key]
print(student)  # {'name': 'John'}

# পুরো ডিকশনারি মুছে
del student
# print(student)  # ❌ NameError: name 'student' is not defined
```

১৪.5.৪ clear() মেথড ব্যবহার করে

clear() ডিকশনারির সব কী-ভ্যালু মুছে ফেলে কিন্তু ডিকশনারিটি রেখে দেয়।

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

student.clear()
print(student)  # {}
```

---

১৪.6 Dictionary-এর উপর লুপ করা (Iteration)

১৪.6.১ কী-র উপর লুপ (keys())

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# keys() দিয়ে কী-র উপর লুপ
for key in student.keys():
    print(f"Key: {key}")
# Key: name
# Key: age
# Key: city

# সরাসরি কী-র উপর লুপ
for key in student:
    print(f"Key: {key}")
# Key: name
# Key: age
# Key: city
```

১৪.6.২ ভ্যালুর উপর লুপ (values())

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# values() দিয়ে ভ্যালুর উপর লুপ
for value in student.values():
    print(f"Value: {value}")
# Value: John
# Value: 25
# Value: Dhaka
```

১৪.6.৩ কী-ভ্যালুর উপর লুপ (items())

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka"
}

# items() দিয়ে কী-ভ্যালুর উপর লুপ
for key, value in student.items():
    print(f"{key}: {value}")
# name: John
# age: 25
# city: Dhaka

# অথবা
for item in student.items():
    key, value = item
    print(f"{key}: {value}")
# name: John
# age: 25
# city: Dhaka
```

১৪.6.৪ শর্ত সহ লুপ

```python
student = {
    "name": "John",
    "age": 25,
    "city": "Dhaka",
    "country": "Bangladesh",
    "is_active": True
}

# শুধু স্ট্রিং ভ্যালু দেখান
for key, value in student.items():
    if isinstance(value, str):
        print(f"{key}: {value} (String)")
# name: John (String)
# city: Dhaka (String)
# country: Bangladesh (String)

# শুধু সংখ্যা ভ্যালু দেখান
for key, value in student.items():
    if isinstance(value, (int, float)):
        print(f"{key}: {value} (Number)")
# age: 25 (Number)
```

---

১৪.7 Dictionary-এর মেথডসমূহ (Methods)

১৪.7.১ মেথডের তালিকা

মেথড বিবরণ উদাহরণ
keys() সব কী-র ভিউ dict.keys()
values() সব ভ্যালুর ভিউ dict.values()
items() সব কী-ভ্যালুর ভিউ dict.items()
get() কী দিয়ে ভ্যালু dict.get(key, default)
setdefault() কী দিয়ে ভ্যালু (না থাকলে সেট) dict.setdefault(key, default)
pop() কী মুছে ভ্যালু রিটার্ন dict.pop(key, default)
popitem() শেষ আইটেম মুছে dict.popitem()
update() আপডেট বা যোগ dict.update(other_dict)
clear() সব মুছে dict.clear()
copy() Shallow Copy dict.copy()
fromkeys() নতুন ডিকশনারি dict.fromkeys(keys, value)

১৪.7.২ keys() - কী-র ভিউ

```python
student = {"name": "John", "age": 25, "city": "Dhaka"}

keys = student.keys()
print(keys)  # dict_keys(['name', 'age', 'city'])

# লিস্টে কনভার্ট
keys_list = list(keys)
print(keys_list)  # ['name', 'age', 'city']
```

১৪.7.৩ values() - ভ্যালুর ভিউ

```python
student = {"name": "John", "age": 25, "city": "Dhaka"}

values = student.values()
print(values)  # dict_values(['John', 25, 'Dhaka'])

# লিস্টে কনভার্ট
values_list = list(values)
print(values_list)  # ['John', 25, 'Dhaka']
```

১৪.7.৪ items() - কী-ভ্যালুর ভিউ

```python
student = {"name": "John", "age": 25, "city": "Dhaka"}

items = student.items()
print(items)  # dict_items([('name', 'John'), ('age', 25), ('city', 'Dhaka')])

# লিস্টে কনভার্ট
items_list = list(items)
print(items_list)  # [('name', 'John'), ('age', 25), ('city', 'Dhaka')]
```

১৪.7.৫ copy() - কপি করা

```python
# Shallow Copy
original = {"name": "John", "age": 25, "address": {"city": "Dhaka", "country": "Bangladesh"}}
copy = original.copy()

# কপি পরিবর্তন
copy["age"] = 30
copy["address"]["city"] = "New York"  # Original-ও পরিবর্তিত!

print(original)  # {'name': 'John', 'age': 25, 'address': {'city': 'New York', 'country': 'Bangladesh'}}
print(copy)      # {'name': 'John', 'age': 30, 'address': {'city': 'New York', 'country': 'Bangladesh'}}

# Deep Copy
import copy
deep = copy.deepcopy(original)
deep["address"]["city"] = "London"
print(original)  # {'name': 'John', 'age': 25, 'address': {'city': 'New York', 'country': 'Bangladesh'}}
print(deep)      # {'name': 'John', 'age': 25, 'address': {'city': 'London', 'country': 'Bangladesh'}}
```

---

১৪.8 Dictionary Comprehension

১৪.8.১ বেসিক Dictionary Comprehension

```python
# ০-৫ পর্যন্ত সংখ্যার বর্গের ডিকশনারি
squares = {x: x**2 for x in range(6)}
print(squares)  # {0: 0, 1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

১৪.8.২ শর্ত সহ Dictionary Comprehension

```python
# জোড় সংখ্যার বর্গ
evens = {x: x**2 for x in range(10) if x % 2 == 0}
print(evens)  # {0: 0, 2: 4, 4: 16, 6: 36, 8: 64}

# ৫ এর চেয়ে বড় সংখ্যার বর্গ
greater = {x: x**2 for x in range(10) if x > 5}
print(greater)  # {6: 36, 7: 49, 8: 64, 9: 81}
```

১৪.8.৩ অন্য Dictionary থেকে তৈরি

```python
# মূল ডিকশনারি
original = {"a": 1, "b": 2, "c": 3, "d": 4}

# ভ্যালু দ্বিগুণ
doubled = {k: v*2 for k, v in original.items()}
print(doubled)  # {'a': 2, 'b': 4, 'c': 6, 'd': 8}

# শুধু নির্দিষ্ট কী
selected = {k: v for k, v in original.items() if k in ["a", "c"]}
print(selected)  # {'a': 1, 'c': 3}

# কী ও ভ্যালু উল্টো
reversed = {v: k for k, v in original.items()}
print(reversed)  # {1: 'a', 2: 'b', 3: 'c', 4: 'd'}
```

---

১৪.9 Nested Dictionary (ভিতরে Dictionary)

১৪.9.১ Nested Dictionary তৈরি

```python
# Nested Dictionary
students = {
    "student1": {
        "name": "John",
        "age": 25,
        "grades": {"math": 90, "science": 85, "english": 88}
    },
    "student2": {
        "name": "Alice",
        "age": 22,
        "grades": {"math": 95, "science": 92, "english": 89}
    }
}

print(students)  # সম্পূর্ণ ডিকশনারি
print(students["student1"])  # {'name': 'John', 'age': 25, 'grades': {...}}
print(students["student1"]["grades"]["math"])  # 90
```

১৪.9.২ Nested Dictionary-এ অ্যাক্সেস

```python
students = {
    "student1": {
        "name": "John",
        "age": 25,
        "grades": {"math": 90, "science": 85, "english": 88}
    },
    "student2": {
        "name": "Alice",
        "age": 22,
        "grades": {"math": 95, "science": 92, "english": 89}
    }
}

# student1-এর নাম
print(students["student1"]["name"])  # John

# student2-এর science গ্রেড
print(students["student2"]["grades"]["science"])  # 92

# সব শিক্ষার্থীর নাম ও গড় গ্রেড
for student_id, info in students.items():
    name = info["name"]
    grades = info["grades"]
    avg = sum(grades.values()) / len(grades)
    print(f"{name}: Average Grade = {avg:.2f}")
# John: Average Grade = 87.67
# Alice: Average Grade = 92.00
```

১৪.9.৩ Nested Dictionary-এ যোগ ও পরিবর্তন

```python
students = {
    "student1": {
        "name": "John",
        "age": 25,
        "grades": {"math": 90, "science": 85}
    }
}

# নতুন শিক্ষার্থী যোগ
students["student2"] = {
    "name": "Alice",
    "age": 22,
    "grades": {"math": 95, "science": 92}
}
print(students)

# বিদ্যমান শিক্ষার্থীর গ্রেড যোগ
students["student1"]["grades"]["english"] = 88
print(students["student1"]["grades"])  # {'math': 90, 'science': 85, 'english': 88}

# বিদ্যমান শিক্ষার্থীর তথ্য পরিবর্তন
students["student1"]["age"] = 26
print(students["student1"]["age"])  # 26
```

---

১৪.10 Dictionary-এর কী হিসেবে কী ব্যবহার করা যায়

১৪.10.১ Immutable Keys

Dictionary-এর কী ইমিউটেবল (Immutable) হতে হবে।

Immutable (হতে পারে) Mutable (হতে পারে না)
str ("hello") list ([1, 2, 3])
int (25) dict ({"a": 1})
float (3.14) set ({1, 2, 3})
bool (True) 
tuple ((1, 2, 3)) 
frozenset (frozenset({1, 2})) 

১৪.10.২ বিভিন্ন টাইপের কী

```python
# বিভিন্ন টাইপের কী
data = {
    "name": "John",        # str
    25: "Age",             # int
    3.14: "Pi",            # float
    True: "Boolean",       # bool
    (1, 2): "Tuple",       # tuple
}

print(data["name"])   # John
print(data[25])       # Age
print(data[3.14])     # Pi
print(data[True])     # Boolean
print(data[(1, 2)])   # Tuple
```

১৪.10.৩ ❌ Mutable Key (এরর)

```python
# ❌ List কী হতে পারে না
# data = {[1, 2]: "List"}  # TypeError: unhashable type: 'list'

# ❌ Dict কী হতে পারে না
# data = {{"a": 1}: "Dict"}  # TypeError: unhashable type: 'dict'

# ❌ Set কী হতে পারে না
# data = {{1, 2}: "Set"}  # TypeError: unhashable type: 'set'
```

---

১৪.11 Dictionary-এর ব্যবহারিক উদাহরণ

১৪.11.১ স্টুডেন্ট ডেটাবেস

```python
# Student Database
students = {}

while True:
    print("\n" + "=" * 40)
    print("STUDENT DATABASE")
    print("=" * 40)
    print("1. Add Student")
    print("2. View All Students")
    print("3. Search Student")
    print("4. Update Student")
    print("5. Delete Student")
    print("6. Exit")
    
    choice = input("Enter your choice: ")
    
    if choice == "1":
        roll = input("Enter roll number: ")
        if roll in students:
            print("Student already exists!")
        else:
            name = input("Enter name: ")
            age = int(input("Enter age: "))
            grade = input("Enter grade: ")
            students[roll] = {"name": name, "age": age, "grade": grade}
            print(f"Student {name} added successfully!")
    
    elif choice == "2":
        if not students:
            print("No students found!")
        else:
            print("\nAll Students:")
            for roll, info in students.items():
                print(f"Roll: {roll}, Name: {info['name']}, Age: {info['age']}, Grade: {info['grade']}")
    
    elif choice == "3":
        roll = input("Enter roll number to search: ")
        if roll in students:
            info = students[roll]
            print(f"Name: {info['name']}, Age: {info['age']}, Grade: {info['grade']}")
        else:
            print("Student not found!")
    
    elif choice == "4":
        roll = input("Enter roll number to update: ")
        if roll in students:
            name = input("Enter new name (press Enter to keep): ")
            if name:
                students[roll]["name"] = name
            age = input("Enter new age (press Enter to keep): ")
            if age:
                students[roll]["age"] = int(age)
            grade = input("Enter new grade (press Enter to keep): ")
            if grade:
                students[roll]["grade"] = grade
            print("Student updated successfully!")
        else:
            print("Student not found!")
    
    elif choice == "5":
        roll = input("Enter roll number to delete: ")
        if roll in students:
            del students[roll]
            print("Student deleted successfully!")
        else:
            print("Student not found!")
    
    elif choice == "6":
        print("Goodbye!")
        break
    
    else:
        print("Invalid choice!")
```

১৪.11.২ ওয়ার্ড কাউন্টার

```python
# Word Counter
text = "hello world hello python hello django python programming"

# শব্দ গণনা
words = text.split()
word_count = {}

for word in words:
    if word in word_count:
        word_count[word] += 1
    else:
        word_count[word] = 1

print("Word Count:")
for word, count in word_count.items():
    print(f"{word}: {count}")
# hello: 3
# world: 1
# python: 2
# django: 1
# programming: 1
```

---

১৪.12 Dictionary-এর সুবিধা ও অসুবিধা

১৪.12.১ সুবিধা (Advantages)

সুবিধা ব্যাখ্যা
দ্রুত অনুসন্ধান কী দিয়ে O(1) সময়ে ভ্যালু পাওয়া যায়
নমনীয়তা যেকোনো টাইপের কী ও ভ্যালু থাকতে পারে
অর্থপূর্ণ কী ইনডেক্সের পরিবর্তে অর্থপূর্ণ নাম ব্যবহার
পঠনযোগ্য কোড পড়তে সহজ
আপডেট সহজ মান যোগ/পরিবর্তন/মুছে ফেলা সহজ

১৪.12.২ অসুবিধা (Disadvantages)

অসুবিধা ব্যাখ্যা
মেমোরি List-এর চেয়ে বেশি মেমোরি নেয়
অর্ডার Python 3.7 পর্যন্ত অর্ডার ছিল না
কী ইমিউটেবল কী পরিবর্তন করা যায় না
ডুপ্লিকেট কী নয় একই কী একাধিকবার থাকতে পারে না

---

───────────

📝 সারাংশ (Summary)

· Dictionary হলো মিউটেবল এবং অর্ডারযুক্ত কী-ভ্যালু পেয়ারের সংগ্রহ
· Dictionary তৈরি: {}, dict() constructor
· Key অনন্য (Unique) এবং ইমিউটেবল (Immutable) হতে হবে
· Value যেকোনো ডেটা টাইপের হতে পারে
· অ্যাক্সেস: dict[key], dict.get(key, default)
· যোগ/পরিবর্তন: dict[key] = value, dict.update()
· মুছে ফেলা: pop(), popitem(), del, clear()
· Loop: keys(), values(), items()
· Dictionary Comprehension: সংক্ষিপ্ত Dictionary তৈরি
· Nested Dictionary: ভিতরে Dictionary থাকতে পারে
· setdefault() কী না থাকলে ডিফল্ট মান সেট করে
· Shallow vs Deep Copy: copy(), copy.deepcopy()

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
কী না থাকলে [] ব্যবহার get() ব্যবহার করুন
Mutable কী ব্যবহার Immutable কী ব্যবহার করুন (str, int, tuple)
ডুপ্লিকেট কী ডুপ্লিকেট কী থাকতে পারে না
Loop-এ Dictionary পরিবর্তন কপি করে Loop চালান

---

💡 পেশাদার টিপস (Professional Tips)

১. get() ব্যবহার করুন: কী না থাকলে এরর এড়াতে get() ব্যবহার করুন।

২. defaultdict ব্যবহার করুন: Collections থেকে defaultdict ব্যবহার করুন।

```python
from collections import defaultdict
word_count = defaultdict(int)
word_count["hello"] += 1
```

৩. setdefault() ব্যবহার করুন: কী না থাকলে ডিফল্ট মান সেট করতে।

৪. Dictionary Comprehension: সংক্ষিপ্ত কোডের জন্য ব্যবহার করুন।

---

🏋️ ব্যায়াম (Exercises)

১. আপনার নাম, বয়স, শহর, এবং দেশ নিয়ে একটি Dictionary তৈরি করুন।

২. Dictionary-তে আপনার জিপিএ যোগ করুন।

৩. Dictionary থেকে বয়স পরিবর্তন করুন।

৪. Dictionary থেকে শহর মুছে ফেলুন।

৫. Dictionary-এর সব কী-ভ্যালু প্রিন্ট করুন।

৬. একটি Nested Dictionary তৈরি করুন যাতে ৩ জন শিক্ষার্থীর তথ্য থাকে।

৭. একটি শব্দ গণনা প্রোগ্রাম লিখুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: কন্টাক্ট বুক

```python
# Contact Book
contacts = {}

print("Contact Book")
print("=" * 40)

while True:
    print("\n1. Add Contact")
    print("2. View All Contacts")
    print("3. Search Contact")
    print("4. Update Contact")
    print("5. Delete Contact")
    print("6. Exit")
    
    choice = input("Enter your choice: ")
    
    if choice == "1":
        name = input("Enter name: ")
        if name in contacts:
            print("Contact already exists!")
        else:
            phone = input("Enter phone: ")
            email = input("Enter email: ")
            contacts[name] = {"phone": phone, "email": email}
            print(f"Contact {name} added successfully!")
    
    elif choice == "2":
        if not contacts:
            print("No contacts found!")
        else:
            print("\nAll Contacts:")
            for name, info in contacts.items():
                print(f"Name: {name}, Phone: {info['phone']}, Email: {info['email']}")
    
    elif choice == "3":
        name = input("Enter name to search: ")
        if name in contacts:
            info = contacts[name]
            print(f"Phone: {info['phone']}, Email: {info['email']}")
        else:
            print("Contact not found!")
    
    elif choice == "4":
        name = input("Enter name to update: ")
        if name in contacts:
            phone = input("Enter new phone (press Enter to keep): ")
            if phone:
                contacts[name]["phone"] = phone
            email = input("Enter new email (press Enter to keep): ")
            if email:
                contacts[name]["email"] = email
            print("Contact updated successfully!")
        else:
            print("Contact not found!")
    
    elif choice == "5":
        name = input("Enter name to delete: ")
        if name in contacts:
            del contacts[name]
            print("Contact deleted successfully!")
        else:
            print("Contact not found!")
    
    elif choice == "6":
        print("Goodbye!")
        break
    
    else:
        print("Invalid choice!")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Dictionary:

Skillion একটি Django প্রকল্প। Django-তে Dictionary ব্যবহার করা হয়:

১. Context (View থেকে Template):

```python
# views.py
def student_detail(request, student_id):
    student = get_object_or_404(Student, id=student_id)
    context = {
        'student': student,
        'title': f"{student.name}'s Profile",
        'courses': student.courses.all(),
        'is_enrolled': student.is_enrolled,
        'progress': student.get_progress(),
    }
    return render(request, 'students/detail.html', context)
```

২. Settings-এ Dictionary:

```python
# settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'skillion_db',
        'USER': 'admin',
        'PASSWORD': 'secure_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}

CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.redis.RedisCache',
        'LOCATION': 'redis://127.0.0.1:6379/1',
    }
}
```

৩. API Response:

```python
# serializers.py
def to_representation(self, instance):
    return {
        'id': instance.id,
        'name': instance.name,
        'email': instance.email,
        'courses': [course.title for course in instance.courses.all()],
        'enrolled_date': instance.enrolled_date.isoformat(),
    }
```

৪. Form Data:

```python
# forms.py
def clean(self):
    cleaned_data = super().clean()
    password = cleaned_data.get('password')
    confirm_password = cleaned_data.get('confirm_password')
    if password and confirm_password and password != confirm_password:
        raise forms.ValidationError("Passwords do not match")
    return cleaned_data
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Dictionary কী এবং কেন এটি দরকার?

উত্তর: Dictionary হলো কী-ভ্যালু পেয়ারের সংগ্রহ যা দ্রুত অনুসন্ধান, ডেটা সংগঠিত, এবং অর্থপূর্ণ কী ব্যবহারের সুবিধা দেয়। এটি ফোনবুক, কনফিগারেশন, ডেটা স্ট্রাকচারের জন্য ব্যবহৃত হয়।

---

প্রশ্ন ২: Dictionary-এর কী কী টাইপের হতে পারে?

উত্তর: Dictionary-এর কী ইমিউটেবল (Immutable) হতে হবে: str, int, float, bool, tuple, frozenset। List, dict, set কী হতে পারে না।

---

প্রশ্ন ৩: get() এবং []-এর মধ্যে পার্থক্য কী?

উত্তর: [] কী না থাকলে KeyError দেয়, get() কী না থাকলে None বা ডিফল্ট মান রিটার্ন করে। get() নিরাপদ।

---

প্রশ্ন ৪: Dictionary-তে কীভাবে লুপ করবেন?

উত্তর: keys() দিয়ে কী-র উপর, values() দিয়ে ভ্যালুর উপর, items() দিয়ে কী-ভ্যালুর উপর লুপ করা যায়।

---

প্রশ্ন ৫: pop() এবং popitem()-এর মধ্যে পার্থক্য কী?

উত্তর: pop(key) একটি নির্দিষ্ট কী মুছে ফেলে এবং ভ্যালু রিটার্ন করে। popitem() শেষ যোগ করা আইটেম মুছে ফেলে এবং (key, value) টাপল রিটার্ন করে।

---

প্রশ্ন ৬: Dictionary Comprehension কী?

উত্তর: Dictionary Comprehension হলো সংক্ষিপ্ত উপায়ে Dictionary তৈরি করার পদ্ধতি। যেমন: {x: x**2 for x in range(5)}

---

প্রশ্ন ৭: Shallow Copy এবং Deep Copy-এর মধ্যে পার্থক্য কী?

উত্তর: Shallow Copy পৃষ্ঠস্থ কপি করে, Nested Dictionary-এর ভেতরের Dictionary কপি হয় না (রেফারেন্স কপি হয়)। Deep Copy সম্পূর্ণ কপি করে, Nested Dictionary-ও কপি হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 14 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই