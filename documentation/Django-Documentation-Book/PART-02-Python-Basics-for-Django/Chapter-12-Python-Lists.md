অধ্যায় ১২: Python Lists

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Python-এর ডেটা টাইপ সম্পর্কে জানলাম। এখন আমরা List (লিস্ট) সম্পর্কে বিস্তারিত জানবো। List হলো Python-এর সবচেয়ে গুরুত্বপূর্ণ এবং বহুল ব্যবহৃত ডেটা টাইপগুলোর একটি। Django-তে List ব্যাপকভাবে ব্যবহৃত হয়—settings, views, models—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর List সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• List কী এবং কেন এটি দরকার
• List তৈরি করার বিভিন্ন পদ্ধতি
• List-এর আইটেম অ্যাক্সেস করা (Indexing)
• List-এর স্লাইসিং (Slicing)
• List-এ আইটেম যোগ করা (Append, Insert, Extend)
• List থেকে আইটেম মুছে ফেলা (Remove, Pop, Del)
• List-এর আইটেম পরিবর্তন করা
• List-এর উপর লুপ করা (Iteration)
• List কম্প্রিহেনশন (List Comprehension)
• List-এর মেথডসমূহ (Methods)
• List-এর অপারেশনসমূহ
• Nested List (ভিতরে লিস্ট)
• List-এর কপি করা (Copy)
• List-এর ব্যবহারিক উদাহরণ

───────────

১২.১ List কী?

১২.১.১ List-এর সংজ্ঞা

List (লিস্ট) হলো Python-এর একটি মিউটেবল (Mutable) এবং অর্ডারযুক্ত (Ordered) ডেটা টাইপ যা একাধিক আইটেম সংরক্ষণ করতে পারে। List-এর আইটেমগুলো যেকোনো ডেটা টাইপের হতে পারে এবং ডুপ্লিকেট (Duplicate) থাকতে পারে।

সহজ ভাষায়: List হলো একটি তালিকা বা ব্যাগ যাতে আপনি একাধিক জিনিস রাখতে পারেন। আপনি তালিকায় জিনিস যোগ করতে, মুছে ফেলতে, বা পরিবর্তন করতে পারেন।

১২.১.২ List-এর সাদৃশ্য (Analogy)

List বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার হাতে একটি শপিং লিস্ট আছে। এতে বিভিন্ন জিনিস লেখা আছে:

1. দুধ
2. ডিম
3. রুটি
4. মাখন

আপনি এই লিস্টে নতুন জিনিস যোগ করতে পারেন, কোনো জিনিস মুছে ফেলতে পারেন, অথবা জিনিসের ক্রম পরিবর্তন করতে পারেন। লিস্ট ঠিক তেমনই—এটি ডেটার একটি তালিকা যা আপনি পরিবর্তন করতে পারেন।

১২.১.৩ List-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Mutable পরিবর্তনযোগ্য — আইটেম যোগ/মুছে/পরিবর্তন করা যায়
Ordered অর্ডারযুক্ত — আইটেমের ক্রম থাকে
Heterogeneous বিভিন্ন টাইপের ডেটা থাকতে পারে
Duplicate Allowed ডুপ্লিকেট আইটেম থাকতে পারে
Indexable ইনডেক্স দিয়ে অ্যাক্সেস করা যায়
Slicable স্লাইসিং করা যায়
Nestable ভিতরে অন্য List থাকতে পারে

---

১২.২ List তৈরি করা

১২.২.১ খালি List তৈরি করা

```python
# খালি লিস্ট
empty_list = []
print(empty_list)  # []
print(type(empty_list))  # <class 'list'>
```

১২.২.২ আইটেম সহ List তৈরি করা

```python
# বিভিন্ন ধরনের লিস্ট
fruits = ["apple", "banana", "cherry"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", 3.14, True, None]
nested = [[1, 2], [3, 4], [5, 6]]

print(fruits)    # ['apple', 'banana', 'cherry']
print(numbers)   # [1, 2, 3, 4, 5]
print(mixed)     # [1, 'hello', 3.14, True, None]
```

১২.২.৩ list() Constructor ব্যবহার করে

```python
# list() constructor
numbers = list((1, 2, 3, 4))  # tuple থেকে
letters = list("hello")        # string থেকে
ranges = list(range(5))        # range থেকে

print(numbers)  # [1, 2, 3, 4]
print(letters)  # ['h', 'e', 'l', 'l', 'o']
print(ranges)   # [0, 1, 2, 3, 4]
```

---

১২.3 List-এর আইটেম অ্যাক্সেস করা (Indexing)

১২.3.১ পজিটিভ ইনডেক্স (Positive Index)

পজিটিভ ইনডেক্স ০ থেকে শুরু হয় এবং বাম থেকে ডানে যায়।

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

# পজিটিভ ইনডেক্স
print(fruits[0])   # apple   (প্রথম)
print(fruits[1])   # banana  (দ্বিতীয়)
print(fruits[2])   # cherry  (তৃতীয়)
print(fruits[3])   # date    (চতুর্থ)
print(fruits[4])   # elderberry  (পঞ্চম)

# ইনডেক্সের ভিজ্যুয়াল
# index:  0       1       2       3       4
#        [apple, banana, cherry, date, elderberry]
```

১২.3.২ নেগেটিভ ইনডেক্স (Negative Index)

নেগেটিভ ইনডেক্স -১ থেকে শুরু হয় এবং ডান থেকে বামে যায়।

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

# নেগেটিভ ইনডেক্স
print(fruits[-1])   # elderberry  (শেষ)
print(fruits[-2])   # date        (শেষের আগে)
print(fruits[-3])   # cherry      (শেষের ২ আগে)
print(fruits[-4])   # banana      (শেষের ৩ আগে)
print(fruits[-5])   # apple       (প্রথম)

# নেগেটিভ ইনডেক্সের ভিজ্যুয়াল
# index: -5      -4      -3      -2      -1
#        [apple, banana, cherry, date, elderberry]
```

১২.3.৩ ইনডেক্স এরর (IndexError)

```python
fruits = ["apple", "banana", "cherry"]

# সঠিক ইনডেক্স
print(fruits[0])  # apple
print(fruits[2])  # cherry

# ভুল ইনডেক্স
# print(fruits[3])  # ❌ IndexError: list index out of range
# print(fruits[-4]) # ❌ IndexError: list index out of range
```

---

১২.4 List-এর স্লাইসিং (Slicing)

১২.4.১ স্লাইসিং কী?

স্লাইসিং (Slicing) হলো List থেকে একটি সাব-লিস্ট (Sub-list) বের করা। সিনট্যাক্স: list[start:end:step]

১২.4.২ বেসিক স্লাইসিং

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

# start:end (start থেকে end-1 পর্যন্ত)
print(fruits[0:3])   # ['apple', 'banana', 'cherry']
print(fruits[1:4])   # ['banana', 'cherry', 'date']
print(fruits[2:5])   # ['cherry', 'date', 'elderberry']

# start: (start থেকে শেষ পর্যন্ত)
print(fruits[2:])    # ['cherry', 'date', 'elderberry']

# :end (শুরু থেকে end-1 পর্যন্ত)
print(fruits[:3])    # ['apple', 'banana', 'cherry']

# : (পুরো লিস্ট)
print(fruits[:])     # ['apple', 'banana', 'cherry', 'date', 'elderberry']
```

১২.4.৩ নেগেটিভ ইনডেক্স দিয়ে স্লাইসিং

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

# নেগেটিভ ইনডেক্স
print(fruits[-3:])    # ['cherry', 'date', 'elderberry']
print(fruits[:-2])    # ['apple', 'banana', 'cherry']
print(fruits[-3:-1])  # ['cherry', 'date']
```

১২.4.৪ স্টেপ (Step) সহ স্লাইসিং

```python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

# স্টেপ 2 (প্রত্যেক ২য় আইটেম)
print(numbers[0:10:2])   # [0, 2, 4, 6, 8]

# স্টেপ 3
print(numbers[0:10:3])   # [0, 3, 6, 9]

# সব আইটেম (স্টেপ 1)
print(numbers[::1])      # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

# উল্টো (Reverse) - স্টেপ -1
print(numbers[::-1])     # [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

১২.4.৫ স্লাইসিং অ্যাসাইনমেন্ট

```python
# স্লাইস দিয়ে পরিবর্তন
fruits = ["apple", "banana", "cherry", "date"]
print(fruits)  # ['apple', 'banana', 'cherry', 'date']

# একটি রেঞ্জ পরিবর্তন
fruits[1:3] = ["blueberry", "cranberry"]
print(fruits)  # ['apple', 'blueberry', 'cranberry', 'date']

# একটি রেঞ্জ মুছে ফেলা
fruits[1:3] = []
print(fruits)  # ['apple', 'date']

# একটি জায়গায় যোগ করা
fruits[1:1] = ["banana", "cherry"]
print(fruits)  # ['apple', 'banana', 'cherry', 'date']
```

---

১২.5 List-এ আইটেম যোগ করা

১২.5.১ append() - শেষে যোগ করা

append() একটি আইটেম লিস্টের শেষে যোগ করে।

```python
fruits = ["apple", "banana"]

# append
fruits.append("cherry")
print(fruits)  # ['apple', 'banana', 'cherry']

# append with different types
fruits.append(123)
fruits.append(True)
print(fruits)  # ['apple', 'banana', 'cherry', 123, True]
```

১২.5.২ insert() - নির্দিষ্ট পজিশনে যোগ করা

insert(index, item) একটি নির্দিষ্ট পজিশনে আইটেম যোগ করে।

```python
fruits = ["apple", "banana", "cherry"]

# ১ নম্বর পজিশনে (দ্বিতীয়) যোগ
fruits.insert(1, "blueberry")
print(fruits)  # ['apple', 'blueberry', 'banana', 'cherry']

# প্রথমে যোগ
fruits.insert(0, "avocado")
print(fruits)  # ['avocado', 'apple', 'blueberry', 'banana', 'cherry']

# শেষে যোগ (append-এর মতো)
fruits.insert(len(fruits), "date")
print(fruits)  # ['avocado', 'apple', 'blueberry', 'banana', 'cherry', 'date']
```

১২.5.৩ extend() - একাধিক আইটেম যোগ করা

extend() অন্য একটি লিস্টের সব আইটেম যোগ করে।

```python
fruits = ["apple", "banana"]
more_fruits = ["cherry", "date"]

# extend
fruits.extend(more_fruits)
print(fruits)  # ['apple', 'banana', 'cherry', 'date']

# স্ট্রিং এক্সটেন্ড (অক্ষর যোগ)
letters = ["a", "b"]
letters.extend("cd")
print(letters)  # ['a', 'b', 'c', 'd']
```

১২.5.৪ + অপারেটর - লিস্ট যোগ

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

# + দিয়ে যোগ (নতুন লিস্ট তৈরি)
list3 = list1 + list2
print(list3)  # [1, 2, 3, 4, 5, 6]

# list1 অপরিবর্তিত থাকে
print(list1)  # [1, 2, 3]
```

---

১২.6 List থেকে আইটেম মুছে ফেলা

১২.6.১ remove() - মান দিয়ে মুছে ফেলা

remove() একটি নির্দিষ্ট মান (Value) খুঁজে মুছে ফেলে।

```python
fruits = ["apple", "banana", "cherry", "banana", "date"]

# remove
fruits.remove("banana")  # প্রথম banana টি মুছে
print(fruits)  # ['apple', 'cherry', 'banana', 'date']

# remove আরেকবার
fruits.remove("banana")  # দ্বিতীয় banana টি মুছে
print(fruits)  # ['apple', 'cherry', 'date']

# ❌ না থাকলে ValueError
# fruits.remove("grape")  # ValueError: list.remove(x): x not in list
```

১২.6.২ pop() - ইনডেক্স দিয়ে মুছে ফেলা

pop(index) একটি নির্দিষ্ট ইনডেক্স থেকে আইটেম মুছে ফেলে এবং রিটার্ন করে। ডিফল্ট ইনডেক্স -১ (শেষ)।

```python
fruits = ["apple", "banana", "cherry", "date"]

# শেষ থেকে মুছে
last = fruits.pop()
print(last)    # date
print(fruits)  # ['apple', 'banana', 'cherry']

# নির্দিষ্ট ইনডেক্স থেকে মুছে
cherry = fruits.pop(1)
print(cherry)  # banana
print(fruits)  # ['apple', 'cherry']
```

১২.6.৩ del - ইনডেক্স বা স্লাইস দিয়ে মুছে ফেলা

del কীওয়ার্ড দিয়ে ইনডেক্স বা স্লাইস মুছে ফেলা যায়।

```python
fruits = ["apple", "banana", "cherry", "date", "elderberry"]

# একটি আইটেম মুছে
del fruits[0]
print(fruits)  # ['banana', 'cherry', 'date', 'elderberry']

# একাধিক আইটেম মুছে (স্লাইস)
del fruits[1:3]
print(fruits)  # ['banana', 'elderberry']

# পুরো লিস্ট মুছে
del fruits
# print(fruits)  # ❌ NameError: name 'fruits' is not defined
```

১২.6.৪ clear() - সব আইটেম মুছে ফেলা

clear() লিস্টের সব আইটেম মুছে ফেলে কিন্তু লিস্টটি রেখে দেয়।

```python
fruits = ["apple", "banana", "cherry"]
fruits.clear()
print(fruits)  # []
```

---

১২.7 List-এর আইটেম পরিবর্তন করা

১২.7.১ ইনডেক্স দিয়ে পরিবর্তন

```python
fruits = ["apple", "banana", "cherry"]

# পরিবর্তন
fruits[1] = "blueberry"
print(fruits)  # ['apple', 'blueberry', 'cherry']

# একাধিক পরিবর্তন (স্লাইস)
fruits[0:2] = ["avocado", "apricot"]
print(fruits)  # ['avocado', 'apricot', 'cherry']
```

১২.7.২ স্লাইস দিয়ে পরিবর্তন

```python
numbers = [1, 2, 3, 4, 5]

# স্লাইস পরিবর্তন (লিস্টের দৈর্ঘ্য পরিবর্তন হতে পারে)
numbers[1:4] = [20, 30]
print(numbers)  # [1, 20, 30, 5]

# স্লাইস মুছে নতুন যোগ
numbers[1:3] = [100, 200, 300, 400]
print(numbers)  # [1, 100, 200, 300, 400, 5]
```

---

১২.8 List-এর উপর লুপ করা (Iteration)

১২.8.১ for লুপ

```python
fruits = ["apple", "banana", "cherry"]

# বেসিক for লুপ
for fruit in fruits:
    print(fruit)
# apple
# banana
# cherry
```

১২.8.২ ইনডেক্স সহ লুপ (enumerate)

```python
fruits = ["apple", "banana", "cherry"]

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

১২.8.৩ while লুপ

```python
fruits = ["apple", "banana", "cherry"]

index = 0
while index < len(fruits):
    print(fruits[index])
    index += 1
# apple
# banana
# cherry
```

---

১২.9 List কম্প্রিহেনশন (List Comprehension)

১২.9.১ List কম্প্রিহেনশন কী?

List কম্প্রিহেনশন হলো একটি সংক্ষিপ্ত ও কার্যকরী উপায়ে লিস্ট তৈরি করার পদ্ধতি। এটি for লুপের একটি সংক্ষিপ্ত রূপ।

১২.9.২ বেসিক কম্প্রিহেনশন

```python
# সাধারণ পদ্ধতি
squares = []
for x in range(5):
    squares.append(x ** 2)
print(squares)  # [0, 1, 4, 9, 16]

# List কম্প্রিহেনশন
squares = [x ** 2 for x in range(5)]
print(squares)  # [0, 1, 4, 9, 16]
```

১২.9.৩ শর্ত সহ কম্প্রিহেনশন

```python
# জোড় সংখ্যা
evens = [x for x in range(10) if x % 2 == 0]
print(evens)  # [0, 2, 4, 6, 8]

# ৫ এর চেয়ে বড়
greater = [x for x in range(10) if x > 5]
print(greater)  # [6, 7, 8, 9]
```

১২.9.৪ Nested কম্প্রিহেনশন

```python
# ২D লিস্ট থেকে ১D লিস্ট
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened = [item for row in matrix for item in row]
print(flattened)  # [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

১২.9.৫ কম্প্রিহেনশনের বিভিন্ন উদাহরণ

```python
# প্রতিটি স্ট্রিং-এর দৈর্ঘ্য
words = ["hello", "world", "python"]
lengths = [len(word) for word in words]
print(lengths)  # [5, 5, 6]

# বড় হাতের অক্ষর
uppercase = [word.upper() for word in words]
print(uppercase)  # ['HELLO', 'WORLD', 'PYTHON']

# if-else সহ কম্প্রিহেনশন
numbers = [1, 2, 3, 4, 5]
result = ["even" if x % 2 == 0 else "odd" for x in numbers]
print(result)  # ['odd', 'even', 'odd', 'even', 'odd']
```

---

১২.10 List-এর মেথডসমূহ (Methods)

১২.10.১ মেথডের তালিকা

মেথড বিবরণ উদাহরণ
append() শেষে যোগ list.append(item)
insert() নির্দিষ্ট পজিশনে যোগ list.insert(index, item)
extend() অন্য লিস্ট যোগ list.extend(other_list)
remove() মান দিয়ে মুছে list.remove(item)
pop() ইনডেক্স দিয়ে মুছে list.pop(index)
clear() সব মুছে list.clear()
index() ইনডেক্স খোঁজে list.index(item)
count() গণনা করে list.count(item)
sort() সর্ট করে list.sort()
reverse() উল্টো করে list.reverse()
copy() কপি করে list.copy()

১২.10.২ index() - ইনডেক্স খোঁজা

```python
fruits = ["apple", "banana", "cherry", "banana"]

# প্রথম occurrence-এর ইনডেক্স
print(fruits.index("banana"))  # 1

# start এবং end দিয়ে খোঁজা
print(fruits.index("banana", 2))  # 3 (২ থেকে খোঁজ)

# ❌ না থাকলে ValueError
# fruits.index("grape")  # ValueError
```

১২.10.৩ count() - গণনা করা

```python
fruits = ["apple", "banana", "cherry", "banana", "apple"]

print(fruits.count("apple"))   # 2
print(fruits.count("banana"))  # 2
print(fruits.count("grape"))   # 0
```

১২.10.৪ sort() - সর্ট করা

```python
numbers = [5, 2, 8, 1, 9, 3]

# ascending (আরোহী)
numbers.sort()
print(numbers)  # [1, 2, 3, 5, 8, 9]

# descending (অবরোহী)
numbers.sort(reverse=True)
print(numbers)  # [9, 8, 5, 3, 2, 1]

# স্ট্রিং সর্ট (alphabetical)
words = ["banana", "apple", "cherry", "date"]
words.sort()
print(words)  # ['apple', 'banana', 'cherry', 'date']

# key ব্যবহার করে সর্ট
students = [("John", 25), ("Alice", 22), ("Bob", 20)]
students.sort(key=lambda x: x[1])  # বয়স অনুযায়ী
print(students)  # [('Bob', 20), ('Alice', 22), ('John', 25)]
```

১২.10.৫ reverse() - উল্টো করা

```python
numbers = [1, 2, 3, 4, 5]
numbers.reverse()
print(numbers)  # [5, 4, 3, 2, 1]

# স্লাইস দিয়ে উল্টো (নতুন লিস্ট)
numbers = [1, 2, 3, 4, 5]
reversed_list = numbers[::-1]
print(reversed_list)  # [5, 4, 3, 2, 1]
print(numbers)        # [1, 2, 3, 4, 5] (অপরিবর্তিত)
```

১২.10.৬ copy() - কপি করা

```python
# Shallow copy
original = [1, 2, 3]
copy = original.copy()
print(copy)  # [1, 2, 3]

# copy পরিবর্তন করলে original পরিবর্তন হয় না
copy[0] = 100
print(copy)      # [100, 2, 3]
print(original)  # [1, 2, 3]
```

---

১২.11 Nested List (ভিতরে লিস্ট)

১২.11.১ Nested List তৈরি

```python
# Nested List (ম্যাট্রিক্স)
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(matrix)        # [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
print(matrix[0])     # [1, 2, 3]
print(matrix[1][1])  # 5
```

১২.11.২ Nested List-এ লুপ

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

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

১২.12 List-এর কপি করা

১২.12.১ Shallow Copy vs Deep Copy

```python
# Shallow Copy (পৃষ্ঠস্থ কপি)
original = [1, 2, [3, 4]]
shallow = original.copy()
shallow[2][0] = 100
print(original)  # [1, 2, [100, 4]]  ← original পরিবর্তিত!

# Deep Copy (গভীর কপি)
import copy
original = [1, 2, [3, 4]]
deep = copy.deepcopy(original)
deep[2][0] = 100
print(original)  # [1, 2, [3, 4]]  ← original অপরিবর্তিত!
```

---

১২.13 List-এর ব্যবহারিক উদাহরণ

১২.13.১ Todo List

```python
# Todo List
todos = []

# যোগ করা
todos.append("Learn Python")
todos.append("Learn Django")
todos.append("Build a project")

# দেখানো
print("My Todos:")
for i, todo in enumerate(todos, 1):
    print(f"{i}. {todo}")

# সম্পন্ন করা
completed = todos.pop(0)
print(f"\nCompleted: {completed}")

# বাকি
print(f"\nRemaining: {len(todos)} todos")
for i, todo in enumerate(todos, 1):
    print(f"{i}. {todo}")
```

১২.13.২ স্টুডেন্ট গ্রেড

```python
# স্টুডেন্ট গ্রেড
grades = [85, 92, 78, 90, 88, 76, 95, 82]

# বেসিক স্ট্যাটিস্টিক্স
print(f"Number of students: {len(grades)}")
print(f"Highest grade: {max(grades)}")
print(f"Lowest grade: {min(grades)}")
print(f"Average grade: {sum(grades) / len(grades):.2f}")

# সর্ট করা
grades.sort()
print(f"Sorted grades: {grades}")

# গ্রেড অনুযায়ী ক্যাটাগরি
for grade in grades:
    if grade >= 90:
        category = "A"
    elif grade >= 80:
        category = "B"
    elif grade >= 70:
        category = "C"
    else:
        category = "F"
    print(f"Grade {grade}: {category}")
```

---

───────────

📝 সারাংশ (Summary)

· List হলো মিউটেবল (পরিবর্তনযোগ্য) এবং অর্ডারযুক্ত ডেটা টাইপ
· List তৈরি: [], list() constructor
· Indexing: ০ থেকে শুরু, নেগেটিভ -১ থেকে
· Slicing: list[start:end:step]
· যোগ: append(), insert(), extend(), +
· মুছে ফেলা: remove(), pop(), del, clear()
· পরিবর্তন: ইনডেক্স অ্যাসাইনমেন্ট, স্লাইস অ্যাসাইনমেন্ট
· Loop: for, while, enumerate()
· List Comprehension: সংক্ষিপ্ত লিস্ট তৈরি
· মেথড: index(), count(), sort(), reverse(), copy()
· Nested List: ভিতরে লিস্ট থাকতে পারে
· Copy: copy() (shallow), copy.deepcopy() (deep)

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
ভুল ইনডেক্স ব্যবহার ইনডেক্স ০ থেকে শুরু হয়
লিস্ট কপি করে পরিবর্তন copy() বা deepcopy() ব্যবহার করুন
লুপে লিস্ট পরিবর্তন কপি করে লুপ চালান
সর্ট করার সময় রিটার্ন না পাওয়া sort() None রিটার্ন করে

---

💡 পেশাদার টিপস (Professional Tips)

১. List Comprehension ব্যবহার করুন: সংক্ষিপ্ত ও দ্রুত কোডের জন্য।

২. Slicing ব্যবহার করুন: লিস্টের অংশ বের করার জন্য।

৩. Appropriate মেথড ব্যবহার করুন: append() vs extend() বুঝে ব্যবহার করুন।

৪. Nested List সতর্কতা: Nested List নিয়ে কাজ করার সময় Deep Copy ব্যবহার করুন।

---

🏋️ ব্যায়াম (Exercises)

১. ৫টি ফলের নামের একটি লিস্ট তৈরি করুন।

২. লিস্টের ২য় এবং ৪র্থ আইটেম প্রিন্ট করুন।

৩. লিস্টের শেষে একটি ফলের নাম যোগ করুন।

৪. লিস্টের প্রথম আইটেম মুছে ফেলুন।

৫. লিস্টের প্রতিটি আইটেমের দৈর্ঘ্য প্রিন্ট করুন।

৬. ১ থেকে ১০ পর্যন্ত সংখ্যার বর্গের লিস্ট তৈরি করুন (List Comprehension)।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: স্টুডেন্ট ম্যানেজমেন্ট

```python
# Student Management System
students = []

while True:
    print("\n" + "=" * 40)
    print("STUDENT MANAGEMENT SYSTEM")
    print("=" * 40)
    print("1. Add Student")
    print("2. View All Students")
    print("3. Search Student")
    print("4. Remove Student")
    print("5. Exit")
    
    choice = input("Enter your choice: ")
    
    if choice == "1":
        name = input("Enter student name: ")
        roll = input("Enter roll number: ")
        grade = input("Enter grade: ")
        students.append({"name": name, "roll": roll, "grade": grade})
        print(f"{name} added successfully!")
    
    elif choice == "2":
        if not students:
            print("No students found!")
        else:
            print("\nAll Students:")
            for i, student in enumerate(students, 1):
                print(f"{i}. {student['name']} (Roll: {student['roll']}, Grade: {student['grade']})")
    
    elif choice == "3":
        search = input("Enter name to search: ")
        found = [s for s in students if search.lower() in s['name'].lower()]
        if found:
            for student in found:
                print(f"{student['name']} (Roll: {student['roll']}, Grade: {student['grade']})")
        else:
            print("Student not found!")
    
    elif choice == "4":
        name = input("Enter name to remove: ")
        for student in students:
            if student['name'].lower() == name.lower():
                students.remove(student)
                print(f"{name} removed!")
                break
        else:
            print("Student not found!")
    
    elif choice == "5":
        print("Goodbye!")
        break
    
    else:
        print("Invalid choice!")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ List:

Skillion একটি Django প্রকল্প। Django-তে List ব্যবহার করা হয়:

১. Settings-এ List:

```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'courses',
    'accounts',
    'payments',
]

ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'skillion.com']

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
]
```

২. View-এ List:

```python
# views.py
def course_list(request):
    courses = Course.objects.all()  # QuerySet (list-like)
    categories = ['Programming', 'Web Development', 'Data Science']
    featured_courses = Course.objects.filter(is_featured=True)[:5]
    return render(request, 'courses/list.html', {
        'courses': courses,
        'categories': categories,
        'featured_courses': featured_courses
    })
```

৩. Template-এ List:

```html
<!-- list.html -->
<ul>
    {% for category in categories %}
        <li>{{ category }}</li>
    {% endfor %}
</ul>

<div class="featured">
    {% for course in featured_courses %}
        <div class="course-card">
            <h3>{{ course.title }}</h3>
            <p>{{ course.description }}</p>
        </div>
    {% endfor %}
</div>
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: List এবং Tuple-এর মধ্যে পার্থক্য কী?

উত্তর: List mutable (পরিবর্তনযোগ্য), Tuple immutable (অপরিবর্তনীয়)। List বেশি মেমোরি নেয়, Tuple কম নেয়। List ধীর, Tuple দ্রুত।

---

প্রশ্ন ২: List-এ কীভাবে আইটেম যোগ করবেন?

উত্তর: append() শেষে যোগ করে, insert(index, item) নির্দিষ্ট পজিশনে যোগ করে, extend() অন্য লিস্ট যোগ করে, + অপারেটর লিস্ট যোগ করে।

---

প্রশ্ন ৩: List-এ কীভাবে আইটেম মুছে ফেলবেন?

উত্তর: remove(value) মান দিয়ে, pop(index) ইনডেক্স দিয়ে (রিটার্ন করে), del ইনডেক্স/স্লাইস দিয়ে, clear() সব মুছে।

---

প্রশ্ন ৪: List Comprehension কী?

উত্তর: List Comprehension হলো সংক্ষিপ্ত উপায়ে লিস্ট তৈরি করার পদ্ধতি। যেমন: [x**2 for x in range(10)] → ০-৯ পর্যন্ত বর্গের লিস্ট।

---

প্রশ্ন ৫: Shallow Copy এবং Deep Copy-এর মধ্যে পার্থক্য কী?

উত্তর: Shallow Copy পৃষ্ঠস্থ কপি করে, Nested List-এর ভেতরের লিস্ট কপি হয় না (রেফারেন্স কপি হয়)। Deep Copy সম্পূর্ণ কপি করে, Nested List-ও কপি হয়।

---

প্রশ্ন ৬: List-এ স্লাইসিং কীভাবে কাজ করে?

উত্তর: list[start:end:step] — start থেকে শুরু করে end-1 পর্যন্ত, step ব্যবধানে। numbers[::-1] লিস্ট উল্টো করে।

---

প্রশ্ন ৭: List-এর কিছু গুরুত্বপূর্ণ মেথড কী কী?

উত্তর: append(), extend(), insert(), remove(), pop(), index(), count(), sort(), reverse(), copy(), clear()।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 12 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই