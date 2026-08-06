অধ্যায় ১৫: Python Sets

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে Python-এর List, Tuple, এবং Dictionary সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Set (সেট) সম্পর্কে জানবো। Set হলো Python-এর একটি গুরুত্বপূর্ণ ডেটা টাইপ যা অনন্য (Unique) আইটেমের সংগ্রহ সংরক্ষণ করে। এটি গণিতের সেটের মতো কাজ করে।

এই অধ্যায়ে আমরা Python-এর Set সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Set কী এবং কেন এটি দরকার
• Set তৈরি করার বিভিন্ন পদ্ধতি
• Set-এ আইটেম যোগ করা
• Set থেকে আইটেম মুছে ফেলা
• Set-এর উপর লুপ করা (Iteration)
• Set-এর মেথডসমূহ (Methods)
• Set অপারেশনসমূহ (Union, Intersection, Difference, Symmetric Difference)
• Set Comprehension
• Frozenset (অপরিবর্তনীয় Set)
• Set-এর ব্যবহারিক উদাহরণ
• Set-এর সুবিধা ও অসুবিধা
• List vs Set vs Tuple তুলনা

───────────

১৫.১ Set কী?

১৫.১.১ Set-এর সংজ্ঞা

Set (সেট) হলো Python-এর একটি মিউটেবল (Mutable) এবং অর্ডারহীন (Unordered) ডেটা টাইপ যা অনন্য (Unique) আইটেমের সংগ্রহ সংরক্ষণ করে। Set-এ ডুপ্লিকেট (Duplicate) আইটেম থাকতে পারে না।

সহজ ভাষায়: Set হলো একটি ব্যাগ যাতে আপনি একাধিক জিনিস রাখতে পারেন, কিন্তু প্রতিটি জিনিস শুধু একবারই থাকতে পারে। আপনি যদি একই জিনিস দুবার রাখার চেষ্টা করেন, সেটি একটি বারই থাকবে।

১৫.১.২ Set-এর সাদৃশ্য (Analogy)

Set বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি স্ট্যাম্প কালেকশন আছে। প্রতিটি স্ট্যাম্প শুধু একবারই থাকতে পারে। আপনি যদি একই স্ট্যাম্প দুবার যোগ করার চেষ্টা করেন, সেটি যোগ হবে না কারণ এটি ইতিমধ্যে আছে।

Set ঠিক তেমনই—এটি অনন্য আইটেমের একটি সংগ্রহ যেখানে প্রতিটি আইটেম শুধু একবারই থাকতে পারে।

১৫.১.৩ Set-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Mutable পরিবর্তনযোগ্য — আইটেম যোগ/মুছে ফেলা যায়
Unordered অর্ডারহীন — ইনডেক্স দিয়ে অ্যাক্সেস করা যায় না
Unique অনন্য — ডুপ্লিকেট আইটেম থাকতে পারে না
Heterogeneous বিভিন্ন টাইপের ডেটা থাকতে পারে
Immutable Items আইটেম ইমিউটেবল হতে হবে (int, str, tuple)
Mathematical গণিতের সেটের মতো কাজ করে

---

১৫.২ Set তৈরি করা

১৫.২.১ খালি Set তৈরি করা

```python
# খালি সেট
empty_set = set()
print(empty_set)  # set()
print(type(empty_set))  # <class 'set'>

# ❌ {} দিয়ে খালি সেট তৈরি করা যায় না (এটি Dictionary)
empty_dict = {}
print(type(empty_dict))  # <class 'dict'>
```

১৫.২.২ আইটেম সহ Set তৈরি করা

```python
# বিভিন্ন ধরনের সেট
fruits = {"apple", "banana", "cherry"}
numbers = {1, 2, 3, 4, 5}
mixed = {1, "hello", 3.14, True}

print(fruits)  # {'apple', 'banana', 'cherry'} (অর্ডার ভিন্ন হতে পারে)
print(numbers)  # {1, 2, 3, 4, 5}
print(mixed)  # {1, 3.14, 'hello'}
```

১৫.২.৩ set() Constructor ব্যবহার করে

```python
# set() constructor
numbers = set([1, 2, 2, 3, 4, 4])  # list থেকে
print(numbers)  # {1, 2, 3, 4}  (ডুপ্লিকেট সরিয়ে)

letters = set("hello")  # string থেকে
print(letters)  # {'h', 'e', 'l', 'o'}  (ডুপ্লিকেট 'l' সরিয়ে)

ranges = set(range(5))  # range থেকে
print(ranges)  # {0, 1, 2, 3, 4}
```

১৫.২.৪ Set-এ ডুপ্লিকেট আইটেম

```python
# ডুপ্লিকেট আইটেম থাকতে পারে না
fruits = {"apple", "banana", "cherry", "apple", "banana"}
print(fruits)  # {'apple', 'banana', 'cherry'} (শুধু একবার)

# ডুপ্লিকেট যোগ করলে ইগনোর হয়
fruits.add("apple")
print(fruits)  # {'apple', 'banana', 'cherry'} (পরিবর্তন হয় না)
```

---

১৫.3 Set-এ আইটেম যোগ করা

১৫.৩.১ add() - একটি আইটেম যোগ করা

```python
fruits = {"apple", "banana"}

# add (একটি আইটেম)
fruits.add("cherry")
print(fruits)  # {'apple', 'banana', 'cherry'}

# ডুপ্লিকেট যোগ করলে কিছু হয় না
fruits.add("apple")
print(fruits)  # {'apple', 'banana', 'cherry'} (পরিবর্তন হয় না)
```

১৫.৩.২ update() - একাধিক আইটেম যোগ করা

```python
fruits = {"apple", "banana"}

# update (একাধিক আইটেম)
fruits.update(["cherry", "date", "elderberry"])
print(fruits)  # {'apple', 'banana', 'cherry', 'date', 'elderberry'}

# update with string
fruits.update("fig")
print(fruits)  # {'apple', 'banana', 'cherry', 'date', 'elderberry', 'f', 'i', 'g'}

# update with set
fruits.update({"grape", "mango"})
print(fruits)  # {'apple', 'banana', 'cherry', 'date', 'elderberry', 'f', 'i', 'g', 'grape', 'mango'}
```

---

১৫.4 Set থেকে আইটেম মুছে ফেলা

১৫.৪.১ remove() - একটি আইটেম মুছে ফেলা

```python
fruits = {"apple", "banana", "cherry", "date"}

# remove (একটি আইটেম)
fruits.remove("banana")
print(fruits)  # {'apple', 'cherry', 'date'}

# ❌ না থাকলে KeyError
# fruits.remove("grape")  # KeyError: 'grape'
```

১৫.৪.২ discard() - একটি আইটেম মুছে ফেলা (নিরাপদ)

```python
fruits = {"apple", "banana", "cherry"}

# discard (একটি আইটেম)
fruits.discard("banana")
print(fruits)  # {'apple', 'cherry'}

# না থাকলে কিছু হয় না (Error নেই)
fruits.discard("grape")
print(fruits)  # {'apple', 'cherry'} (পরিবর্তন হয় না)
```

১৫.৪.৩ pop() - একটি র্যান্ডম আইটেম মুছে ফেলা

```python
fruits = {"apple", "banana", "cherry", "date"}

# pop (র্যান্ডম আইটেম মুছে)
removed = fruits.pop()
print(removed)  # (কোনো একটি আইটেম)
print(fruits)   # (বাকি আইটেম)

# ❌ খালি সেটে pop
# empty_set = set()
# empty_set.pop()  # KeyError: 'pop from an empty set'
```

১৫.৪.৪ clear() - সব আইটেম মুছে ফেলা

```python
fruits = {"apple", "banana", "cherry"}

# clear (সব মুছে)
fruits.clear()
print(fruits)  # set()
```

---

১৫.5 Set-এর উপর লুপ করা (Iteration)

১৫.৫.১ for লুপ

```python
fruits = {"apple", "banana", "cherry"}

# for লুপ (অর্ডার নির্দিষ্ট নয়)
for fruit in fruits:
    print(fruit)
# apple
# banana
# cherry
# (অর্ডার ভিন্ন হতে পারে)
```

১৫.৫.২ Set-এ ইনডেক্স নেই

```python
fruits = {"apple", "banana", "cherry"}

# ❌ ইনডেক্স দিয়ে অ্যাক্সেস করা যায় না
# print(fruits[0])  # TypeError: 'set' object is not subscriptable

# ❌ স্লাইসিং করা যায় না
# print(fruits[0:2])  # TypeError: 'set' object is not subscriptable
```

---

১৫.6 Set অপারেশনসমূহ (Set Operations)

১৫.৬.১ ইউনিয়ন (Union) - | বা union()

দুটি সেটের সব আইটেম নিয়ে নতুন সেট তৈরি করে (ডুপ্লিকেট সরিয়ে)।

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

# | অপারেটর
union = set1 | set2
print(union)  # {1, 2, 3, 4, 5, 6}

# union() মেথড
union = set1.union(set2)
print(union)  # {1, 2, 3, 4, 5, 6}

# একাধিক সেট
set3 = {7, 8}
union = set1 | set2 | set3
print(union)  # {1, 2, 3, 4, 5, 6, 7, 8}
```

১৫.৬.২ ইন্টারসেকশন (Intersection) - & বা intersection()

দুটি সেটের সাধারণ আইটেমগুলো নিয়ে নতুন সেট তৈরি করে।

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

# & অপারেটর
intersection = set1 & set2
print(intersection)  # {3, 4}

# intersection() মেথড
intersection = set1.intersection(set2)
print(intersection)  # {3, 4}

# একাধিক সেট
set3 = {2, 3, 4, 7}
intersection = set1 & set2 & set3
print(intersection)  # {3, 4}
```

১৫.৬.৩ ডিফারেন্স (Difference) - - বা difference()

একটি সেট থেকে অন্য সেটের আইটেম বাদ দিয়ে নতুন সেট তৈরি করে।

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

# - অপারেটর
difference = set1 - set2
print(difference)  # {1, 2}  (set1 থেকে set2-এর আইটেম বাদ)

# difference() মেথড
difference = set1.difference(set2)
print(difference)  # {1, 2}

# উল্টোটা
difference = set2 - set1
print(difference)  # {5, 6}  (set2 থেকে set1-এর আইটেম বাদ)
```

১৫.৬.৪ সিমেট্রিক ডিফারেন্স (Symmetric Difference) - ^ বা symmetric_difference()

দুটি সেটের মধ্যে যে আইটেমগুলো সাধারণ নয় সেগুলো নিয়ে নতুন সেট তৈরি করে।

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

# ^ অপারেটর
sym_diff = set1 ^ set2
print(sym_diff)  # {1, 2, 5, 6}  (যেগুলো সাধারণ নয়)

# symmetric_difference() মেথড
sym_diff = set1.symmetric_difference(set2)
print(sym_diff)  # {1, 2, 5, 6}
```

১৫.৬.৫ সাবসেট (Subset) - <= বা issubset()

একটি সেট অন্য সেটের সম্পূর্ণ অংশ কিনা চেক করে।

```python
set1 = {1, 2, 3}
set2 = {1, 2, 3, 4, 5}

# <= অপারেটর
print(set1 <= set2)  # True (set1 set2-এর সাবসেট)

# issubset() মেথড
print(set1.issubset(set2))  # True

# সঠিক সাবসেট (Proper Subset) - <
print(set1 < set2)  # True (set1 set2-এর সঠিক সাবসেট)
print(set1 < set1)  # False (সমান হলে নয়)
```

১৫.৬.৬ সুপারসেট (Superset) - >= বা issuperset()

একটি সেট অন্য সেটের সম্পূর্ণ অংশ ধারণ করে কিনা চেক করে।

```python
set1 = {1, 2, 3, 4, 5}
set2 = {1, 2, 3}

# >= অপারেটর
print(set1 >= set2)  # True (set1 set2-এর সুপারসেট)

# issuperset() মেথড
print(set1.issuperset(set2))  # True

# সঠিক সুপারসেট (Proper Superset) - >
print(set1 > set2)  # True (set1 set2-এর সঠিক সুপারসেট)
print(set1 > set1)  # False (সমান হলে নয়)
```

১৫.৬.৭ ডিসজয়েন্ট (Disjoint) - isdisjoint()

দুটি সেটের মধ্যে কোনো সাধারণ আইটেম নেই কিনা চেক করে।

```python
set1 = {1, 2, 3}
set2 = {4, 5, 6}
set3 = {3, 4, 5}

# isdisjoint()
print(set1.isdisjoint(set2))  # True (কোন সাধারণ আইটেম নেই)
print(set1.isdisjoint(set3))  # False (3 সাধারণ)
```

---

১৫.7 Set-এর মেথডসমূহ (Methods)

১৫.৭.১ মেথডের তালিকা

মেথড বিবরণ উদাহরণ
add() একটি আইটেম যোগ set.add(item)
update() একাধিক আইটেম যোগ set.update(iterable)
remove() একটি আইটেম মুছে (Error) set.remove(item)
discard() একটি আইটেম মুছে (নিরাপদ) set.discard(item)
pop() র্যান্ডম আইটেম মুছে set.pop()
clear() সব আইটেম মুছে set.clear()
union() ইউনিয়ন set.union(other)
intersection() ইন্টারসেকশন set.intersection(other)
difference() ডিফারেন্স set.difference(other)
symmetric_difference() সিমেট্রিক ডিফারেন্স set.symmetric_difference(other)
issubset() সাবসেট চেক set.issubset(other)
issuperset() সুপারসেট চেক set.issuperset(other)
isdisjoint() ডিসজয়েন্ট চেক set.isdisjoint(other)
copy() কপি set.copy()
difference_update() ডিফারেন্স আপডেট set.difference_update(other)
intersection_update() ইন্টারসেকশন আপডেট set.intersection_update(other)
symmetric_difference_update() সিমেট্রিক ডিফারেন্স আপডেট set.symmetric_difference_update(other)

১৫.৭.২ In-place অপারেশন

```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

# difference_update (set1 পরিবর্তন)
set1.difference_update(set2)
print(set1)  # {1, 2}

# intersection_update
set1 = {1, 2, 3, 4}
set1.intersection_update(set2)
print(set1)  # {3, 4}

# symmetric_difference_update
set1 = {1, 2, 3, 4}
set1.symmetric_difference_update(set2)
print(set1)  # {1, 2, 5, 6}
```

১৫.৭.৩ copy() - কপি করা

```python
# Shallow Copy
original = {1, 2, 3}
copy = original.copy()
print(copy)  # {1, 2, 3}

# copy পরিবর্তন করলে original পরিবর্তন হয় না
copy.add(4)
print(copy)      # {1, 2, 3, 4}
print(original)  # {1, 2, 3}
```

---

১৫.8 Set Comprehension

১৫.৮.১ বেসিক Set Comprehension

```python
# ০-৫ পর্যন্ত সংখ্যার বর্গের সেট
squares = {x**2 for x in range(6)}
print(squares)  # {0, 1, 4, 9, 16, 25}
```

১৫.৮.২ শর্ত সহ Set Comprehension

```python
# জোড় সংখ্যার বর্গ
evens = {x**2 for x in range(10) if x % 2 == 0}
print(evens)  # {0, 4, 16, 36, 64}

# ৫ এর চেয়ে বড় সংখ্যার বর্গ
greater = {x**2 for x in range(10) if x > 5}
print(greater)  # {36, 49, 64, 81}
```

১৫.৮.৩ স্ট্রিং থেকে Set Comprehension

```python
# একটি স্ট্রিং থেকে অনন্য অক্ষর
text = "hello world"
unique_chars = {char for char in text if char != ' '}
print(unique_chars)  # {'h', 'e', 'l', 'o', 'w', 'r', 'd'}

# বড় হাতের অক্ষর
uppercase = {char.upper() for char in text if char != ' '}
print(uppercase)  # {'H', 'E', 'L', 'O', 'W', 'R', 'D'}
```

---

১৫.9 Frozenset (অপরিবর্তনীয় Set)

১৫.৯.১ Frozenset কী?

Frozenset হলো Set-এর মতোই, কিন্তু অপরিবর্তনীয় (Immutable)। এটি তৈরি করার পর পরিবর্তন করা যায় না।

```python
# Frozenset তৈরি
fs = frozenset({1, 2, 3, 4})
print(fs)  # frozenset({1, 2, 3, 4})
print(type(fs))  # <class 'frozenset'>
```

১৫.৯.২ Frozenset-এর বৈশিষ্ট্য

```python
fs = frozenset({1, 2, 3, 4})

# অ্যাক্সেস করা যায়
print(1 in fs)  # True

# ❌ পরিবর্তন করা যায় না
# fs.add(5)  # AttributeError: 'frozenset' object has no attribute 'add'
# fs.remove(1)  # AttributeError: 'frozenset' object has no attribute 'remove'
```

১৫.৯.৩ Frozenset-এর ব্যবহার

```python
# Dictionary-এর কী হিসেবে Frozenset
data = {
    frozenset({1, 2}): "One and Two",
    frozenset({3, 4}): "Three and Four"
}
print(data[frozenset({1, 2})])  # One and Two

# Set-এর আইটেম হিসেবে Frozenset
my_set = {frozenset({1, 2}), frozenset({3, 4})}
print(my_set)  # {frozenset({1, 2}), frozenset({3, 4})}
```

---

১৫.10 Set-এর ব্যবহারিক উদাহরণ

১৫.১০.১ ডুপ্লিকেট সরানো

```python
# লিস্ট থেকে ডুপ্লিকেট সরানো
numbers = [1, 2, 2, 3, 4, 4, 5, 1, 2]
unique = list(set(numbers))
print(unique)  # [1, 2, 3, 4, 5] (অর্ডার ভিন্ন হতে পারে)

# অর্ডার সংরক্ষণ করতে
unique_ordered = list(dict.fromkeys(numbers))
print(unique_ordered)  # [1, 2, 3, 4, 5] (অর্ডার সংরক্ষিত)
```

১৫.১০.২ সাধারণ আইটেম খোঁজা

```python
# দুটি লিস্টের সাধারণ আইটেম
list1 = [1, 2, 3, 4, 5]
list2 = [4, 5, 6, 7, 8]

set1 = set(list1)
set2 = set(list2)

common = set1 & set2
print(common)  # {4, 5}

unique_to_list1 = set1 - set2
print(unique_to_list1)  # {1, 2, 3}

unique_to_list2 = set2 - set1
print(unique_to_list2)  # {6, 7, 8}

all_unique = set1 ^ set2
print(all_unique)  # {1, 2, 3, 6, 7, 8}
```

১৫.১০.৩ ভিজিটর ট্র্যাকিং

```python
# ওয়েবসাইট ভিজিটর ট্র্যাকিং
unique_visitors = set()

# ভিজিটর যোগ
unique_visitors.add("192.168.1.1")
unique_visitors.add("192.168.1.2")
unique_visitors.add("192.168.1.1")  # ডুপ্লিকেট
unique_visitors.add("192.168.1.3")

print(f"Unique Visitors: {len(unique_visitors)}")  # 3
print(unique_visitors)  # {'192.168.1.1', '192.168.1.2', '192.168.1.3'}
```

১৫.১০.৪ ট্যাগ সিস্টেম

```python
# ব্লগ পোস্টের ট্যাগ
posts = [
    {"title": "Python Basics", "tags": ["python", "programming", "beginner"]},
    {"title": "Django Tutorial", "tags": ["django", "python", "web"]},
    {"title": "Data Science", "tags": ["python", "data", "science"]},
    {"title": "Web Development", "tags": ["html", "css", "javascript", "web"]},
]

# সব ট্যাগ সংগ্রহ
all_tags = set()
for post in posts:
    all_tags.update(post["tags"])

print("All Tags:", all_tags)
# {'python', 'programming', 'beginner', 'django', 'web', 'data', 'science', 'html', 'css', 'javascript'}

# "python" ট্যাগ আছে এমন পোস্ট
python_posts = [post for post in posts if "python" in post["tags"]]
print(f"Python Posts: {len(python_posts)}")  # 3
```

---

১৫.11 List vs Set vs Tuple তুলনা

১৫.১১.১ পার্থক্যের সারণী

বৈশিষ্ট্য List Tuple Set
Mutable ✅ ❌ ✅
Ordered ✅ ✅ ❌
Unique ❌ ❌ ✅
Indexable ✅ ✅ ❌
Slicable ✅ ✅ ❌
Memory বেশি কম বেশি
Speed ধীর দ্রুত মাঝারি
Use Case পরিবর্তনশীল ডেটা স্থির ডেটা অনন্য ডেটা

১৫.১১.২ কখন কী ব্যবহার করবেন

```python
# List: যখন ডেটা পরিবর্তন হতে পারে এবং অর্ডার গুরুত্বপূর্ণ
students = ["John", "Alice", "Bob"]
students.append("Charlie")

# Tuple: যখন ডেটা স্থির এবং অর্ডার গুরুত্বপূর্ণ
DAYS = ("Monday", "Tuesday", "Wednesday", "Thursday", "Friday")

# Set: যখন ডেটা অনন্য হতে হবে এবং অর্ডার গুরুত্বপূর্ণ নয়
unique_tags = {"python", "django", "web"}
```

---

১৫.12 Set-এর সুবিধা ও অসুবিধা

১৫.১২.১ সুবিধা (Advantages)

সুবিধা ব্যাখ্যা
দ্রুত সদস্যতা পরীক্ষা O(1) সময়ে কোনো আইটেম আছে কিনা চেক
অটোমেটিক ডুপ্লিকেট রিমুভ ডুপ্লিকেট আইটেম স্বয়ংক্রিয়ভাবে সরিয়ে
গাণিতিক অপারেশন Union, Intersection, Difference সহজ
ইউনিকনেস গ্যারান্টি প্রতিটি আইটেম একবারই থাকে

১৫.১২.২ অসুবিধা (Disadvantages)

অসুবিধা ব্যাখ্যা
অর্ডার নেই ইনডেক্স দিয়ে অ্যাক্সেস করা যায় না
মিউটেবল আইটেম নয় List, Dict, Set আইটেম হতে পারে না
মেমোরি List-এর চেয়ে বেশি মেমোরি নেয়

---

───────────

📝 সারাংশ (Summary)

· Set হলো মিউটেবল, অর্ডারহীন, এবং অনন্য আইটেমের সংগ্রহ
· Set তৈরি: {}, set() constructor
· Unique: ডুপ্লিকেট আইটেম থাকতে পারে না
· Add: add() (একটি), update() (একাধিক)
· Remove: remove() (Error), discard() (নিরাপদ), pop() (র্যান্ডম), clear()
· Set Operations: Union (|), Intersection (&), Difference (-), Symmetric Difference (^)
· Set Methods: issubset(), issuperset(), isdisjoint()
· Frozenset: অপরিবর্তনীয় Set
· Set Comprehension: সংক্ষিপ্ত Set তৈরি

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
খালি Set তৈরি করতে {} set() ব্যবহার করুন
Set-এ ইনডেক্স ব্যবহার Set-এ ইনডেক্স নেই
Mutable আইটেম যোগ Immutable আইটেম যোগ করুন
Set পরিবর্তনের সময় Loop কপি করে Loop চালান

---

💡 পেশাদার টিপস (Professional Tips)

১. ডুপ্লিকেট সরাতে Set ব্যবহার করুন: list(set(my_list))

২. দ্রুত সদস্যতা পরীক্ষার জন্য Set: if item in my_set:

৩. গাণিতিক অপারেশনের জন্য Set: Union, Intersection, Difference

৪. Dictionary-এর কী হিসেবে Frozenset: Mutable কী প্রয়োজন হলে

---

🏋️ ব্যায়াম (Exercises)

১. ৫টি ফলের নামের একটি Set তৈরি করুন।

২. Set-এ একটি নতুন ফল যোগ করুন।

৩. Set থেকে একটি ফল মুছে ফেলুন (discard ব্যবহার করে)।

৪. দুটি Set তৈরি করে তাদের Union, Intersection, এবং Difference দেখান।

৫. একটি লিস্ট থেকে ডুপ্লিকেট সরান (Set ব্যবহার করে)।

৬. একটি Set Comprehension তৈরি করুন যা ১-১০ পর্যন্ত জোড় সংখ্যার বর্গ রাখে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ইউনিক ট্যাগ ম্যানেজার

```python
# Unique Tag Manager
tags = set()

print("Unique Tag Manager")
print("=" * 40)

while True:
    print("\n1. Add Tag")
    print("2. View All Tags")
    print("3. Remove Tag")
    print("4. Search Tag")
    print("5. Exit")
    
    choice = input("Enter your choice: ")
    
    if choice == "1":
        tag = input("Enter tag to add: ").strip().lower()
        if tag:
            if tag in tags:
                print(f"Tag '{tag}' already exists!")
            else:
                tags.add(tag)
                print(f"Tag '{tag}' added successfully!")
        else:
            print("Invalid tag!")
    
    elif choice == "2":
        if not tags:
            print("No tags found!")
        else:
            print("\nAll Tags:")
            for i, tag in enumerate(sorted(tags), 1):
                print(f"{i}. {tag}")
            print(f"\nTotal: {len(tags)} tags")
    
    elif choice == "3":
        tag = input("Enter tag to remove: ").strip().lower()
        if tag in tags:
            tags.discard(tag)
            print(f"Tag '{tag}' removed successfully!")
        else:
            print(f"Tag '{tag}' not found!")
    
    elif choice == "4":
        tag = input("Enter tag to search: ").strip().lower()
        if tag in tags:
            print(f"Tag '{tag}' found!")
            # সম্পর্কিত ট্যাগ খোঁজা (অপশনাল)
            related = {t for t in tags if tag in t and t != tag}
            if related:
                print(f"Related tags: {', '.join(related)}")
        else:
            print(f"Tag '{tag}' not found!")
    
    elif choice == "5":
        print("Goodbye!")
        break
    
    else:
        print("Invalid choice!")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Set:

Skillion একটি Django প্রকল্প। Django-তে Set ব্যবহার করা হয়:

১. Tags/ManyToManyField:

```python
# models.py
class Course(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField('Tag')  # Django ORM set-like

class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
```

২. ক্যাটাগরি ফিল্টার:

```python
# views.py
def filter_courses(request):
    selected_tags = set(request.GET.getlist('tags'))  # Set of tags
    all_courses = Course.objects.all()
    courses = []
    for course in all_courses:
        course_tags = set(course.tags.values_list('id', flat=True))
        if selected_tags.issubset(course_tags):  # Set operation
            courses.append(course)
    return render(request, 'courses/filtered.html', {'courses': courses})
```

৩. ইউনিক ভিজিটর ট্র্যাকিং:

```python
# middleware.py
class VisitorTrackingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        # Session-এ Unique Visitors ট্র্যাক
        if not hasattr(request, 'session'):
            request.session['visitors'] = set()
        
        response = self.get_response(request)
        return response
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Set এবং List-এর মধ্যে পার্থক্য কী?

উত্তর: Set অর্ডারহীন এবং অনন্য (Unique) আইটেম ধারণ করে, List অর্ডারযুক্ত এবং ডুপ্লিকেট থাকতে পারে। Set-এ ইনডেক্স নেই, List-এ আছে। Set দ্রুত সদস্যতা পরীক্ষা করে।

---

প্রশ্ন ২: Set-এ ডুপ্লিকেট আইটেম থাকতে পারে?

উত্তর: না, Set-এ ডুপ্লিকেট আইটেম থাকতে পারে না। ডুপ্লিকেট যোগ করলে ইগনোর হয়।

---

প্রশ্ন ৩: Set-এ কীভাবে আইটেম যোগ করবেন?

উত্তর: add() দিয়ে একটি আইটেম যোগ করা যায়, update() দিয়ে একাধিক আইটেম যোগ করা যায়।

---

প্রশ্ন ৪: remove() এবং discard()-এর মধ্যে পার্থক্য কী?

উত্তর: remove() আইটেম না থাকলে KeyError দেয়, discard() কিছু দেয় না (নিরাপদ)।

---

প্রশ্ন ৫: Set-এর গাণিতিক অপারেশনগুলো কী কী?

উত্তর: Union (|), Intersection (&), Difference (-), Symmetric Difference (^), Subset (<=), Superset (>=), Disjoint (isdisjoint()).

---

প্রশ্ন ৬: Frozenset কী?

উত্তর: Frozenset হলো অপরিবর্তনীয় (Immutable) Set। এটি তৈরি করার পর পরিবর্তন করা যায় না। Dictionary-এর কী হিসেবে ব্যবহার করা যায়।

---

প্রশ্ন ৭: Set Comprehension কী?

উত্তর: Set Comprehension হলো সংক্ষিপ্ত উপায়ে Set তৈরি করার পদ্ধতি। যেমন: {x**2 for x in range(5)}

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 15 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই