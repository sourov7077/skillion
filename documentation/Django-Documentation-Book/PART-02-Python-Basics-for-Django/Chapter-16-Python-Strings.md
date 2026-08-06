অধ্যায় ১৬: Python Strings

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে Python-এর বিভিন্ন ডেটা টাইপ সম্পর্কে জানলাম। এখন আমরা String (স্ট্রিং) সম্পর্কে বিস্তারিত জানবো। String হলো Python-এর সবচেয়ে গুরুত্বপূর্ণ এবং বহুল ব্যবহৃত ডেটা টাইপগুলোর একটি। Django-তে String ব্যাপকভাবে ব্যবহৃত হয়—HTML টেমপ্লেট, URL প্যাটার্ন, ডেটাবেস ফিল্ড—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর String সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• String কী এবং কেন এটি দরকার
• String তৈরি করার বিভিন্ন পদ্ধতি
• String-এর অক্ষর অ্যাক্সেস করা (Indexing)
• String-এর স্লাইসিং (Slicing)
• String-এর অপরিবর্তনীয়তা (Immutability)
• String-এর মেথডসমূহ (Methods)
• String ফর্ম্যাটিং (Formatting)
• String-এর অপারেশনসমূহ
• Escape Characters
• Raw Strings
• f-strings (Python 3.6+)
• String-এর ব্যবহারিক উদাহরণ
• String-এর সুবিধা ও অসুবিধা

───────────

১৬.১ String কী?

১৬.১.১ String-এর সংজ্ঞা

String (স্ট্রিং) হলো Python-এর একটি ইমিউটেবল (Immutable) এবং অর্ডারযুক্ত (Ordered) ডেটা টাইপ যা অক্ষরের ক্রম (Sequence of Characters) সংরক্ষণ করে। String-এ অক্ষর, সংখ্যা, স্পেস, এবং বিশেষ চিহ্ন থাকতে পারে।

সহজ ভাষায়: String হলো টেক্সট বা শব্দ। এটি অক্ষরের একটি তালিকা যা একসাথে একটি বার্তা তৈরি করে।

১৬.১.২ String-এর সাদৃশ্য (Analogy)

String বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার হাতে একটি মালা আছে যাতে বিভিন্ন রঙের পুঁতি (Beads) গাঁথা আছে। প্রতিটি পুঁতি হলো একটি অক্ষর, এবং পুরো মালাটি হলো String।

String ঠিক তেমনই—এটি অক্ষরের একটি ক্রম যা একসাথে একটি টেক্সট তৈরি করে।

১৬.১.৩ String-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Immutable অপরিবর্তনীয় — একবার তৈরি করলে পরিবর্তন করা যায় না
Ordered অর্ডারযুক্ত — প্রতিটি অক্ষরের একটি নির্দিষ্ট অবস্থান থাকে
Indexable ইনডেক্স দিয়ে অক্ষর অ্যাক্সেস করা যায়
Slicable স্লাইসিং করা যায়
Iterable লুপ করা যায়
Heterogeneous অক্ষর, সংখ্যা, স্পেস, বিশেষ চিহ্ন থাকতে পারে

---

১৬.২ String তৈরি করা

১৬.২.১ সিঙ্গেল কোটেশন (Single Quotes)

```python
# সিঙ্গেল কোটেশন
name = 'John'
message = 'Hello, World!'
print(name)  # John
print(message)  # Hello, World!
```

১৬.২.২ ডাবল কোটেশন (Double Quotes)

```python
# ডাবল কোটেশন
name = "John"
message = "Hello, World!"
print(name)  # John
print(message)  # Hello, World!
```

১৬.২.৩ সিঙ্গেল ও ডাবল কোটেশনের মধ্যে পার্থক্য

```python
# সিঙ্গেল কোটেশনের ভিতরে ডাবল কোটেশন
text1 = 'He said "Hello" to me'
print(text1)  # He said "Hello" to me

# ডাবল কোটেশনের ভিতরে সিঙ্গেল কোটেশন
text2 = "She's a doctor"
print(text2)  # She's a doctor

# Escape Character ব্যবহার
text3 = 'She\'s a doctor'  # \' দিয়ে এস্কেপ
print(text3)  # She's a doctor
```

১৬.২.৪ মাল্টি-লাইন String (Triple Quotes)

```python
# ট্রিপল সিঙ্গেল কোটেশন
text1 = '''এইটি একটি
মাল্টি-লাইন
স্ট্রিং'''
print(text1)

# ট্রিপল ডাবল কোটেশন
text2 = """এইটি আরেকটি
মাল্টি-লাইন
স্ট্রিং"""
print(text2)
```

১৬.২.৫ খালি String

```python
empty1 = ''
empty2 = ""
empty3 = ''''''

print(empty1)  # (কিছুই না)
print(len(empty1))  # 0
```

---

১৬.3 String-এর অক্ষর অ্যাক্সেস করা (Indexing)

১৬.৩.১ পজিটিভ ইনডেক্স (Positive Index)

পজিটিভ ইনডেক্স ০ থেকে শুরু হয় এবং বাম থেকে ডানে যায়।

```python
text = "Python"

# পজিটিভ ইনডেক্স
print(text[0])  # P
print(text[1])  # y
print(text[2])  # t
print(text[3])  # h
print(text[4])  # o
print(text[5])  # n

# ইনডেক্সের ভিজ্যুয়াল
# index:  0   1   2   3   4   5
#        [P] [y] [t] [h] [o] [n]
```

১৬.৩.২ নেগেটিভ ইনডেক্স (Negative Index)

নেগেটিভ ইনডেক্স -১ থেকে শুরু হয় এবং ডান থেকে বামে যায়।

```python
text = "Python"

# নেগেটিভ ইনডেক্স
print(text[-1])  # n (শেষ)
print(text[-2])  # o (শেষের আগে)
print(text[-3])  # h (শেষের ২ আগে)
print(text[-4])  # t (শেষের ৩ আগে)
print(text[-5])  # y (শেষের ৪ আগে)
print(text[-6])  # P (প্রথম)

# নেগেটিভ ইনডেক্সের ভিজ্যুয়াল
# index: -6  -5  -4  -3  -2  -1
#        [P] [y] [t] [h] [o] [n]
```

১৬.৩.৩ ইনডেক্স এরর (IndexError)

```python
text = "Python"

# সঠিক ইনডেক্স
print(text[0])  # P
print(text[5])  # n

# ❌ ভুল ইনডেক্স
# print(text[6])  # IndexError: string index out of range
# print(text[-7])  # IndexError: string index out of range
```

---

১৬.4 String-এর স্লাইসিং (Slicing)

১৬.৪.১ বেসিক স্লাইসিং

স্লাইসিং সিনট্যাক্স: string[start:end:step]

```python
text = "Python Programming"

# start:end (start থেকে end-1 পর্যন্ত)
print(text[0:6])    # Python
print(text[7:18])   # Programming
print(text[7:10])   # Pro

# start: (start থেকে শেষ পর্যন্ত)
print(text[7:])     # Programming

# :end (শুরু থেকে end-1 পর্যন্ত)
print(text[:6])     # Python

# : (পুরো স্ট্রিং)
print(text[:])      # Python Programming
```

১৬.৪.২ নেগেটিভ ইনডেক্স দিয়ে স্লাইসিং

```python
text = "Python Programming"

# নেগেটিভ ইনডেক্স
print(text[-11:])   # Programming (শেষ ১১ অক্ষর)
print(text[:-11])   # Python (প্রথম ৬ অক্ষর)
print(text[-11:-4]) # Program (শেষ ১১ থেকে শেষ ৪ পর্যন্ত)
```

১৬.৪.৩ স্টেপ (Step) সহ স্লাইসিং

```python
text = "Python Programming"

# স্টেপ 2 (প্রত্যেক ২য় অক্ষর)
print(text[::2])   # Pto rgaig (প্রত্যেক ২য় অক্ষর)

# স্টেপ 3
print(text[::3])   # PhPrm

# উল্টো (Reverse) - স্টেপ -1
print(text[::-1])  # gnimmargorP nohtyP

# নির্দিষ্ট রেঞ্জে স্টেপ
print(text[0:6:2])  # Pto (Python-এর ০ থেকে ৬ পর্যন্ত, ২ ধাপে)
```

---

১৬.5 String-এর অপরিবর্তনীয়তা (Immutability)

১৬.৫.১ String পরিবর্তন করা যায় না

```python
text = "Hello"

# ❌ পরিবর্তন করা যায় না
# text[0] = "J"  # TypeError: 'str' object does not support item assignment

# ❌ যোগ করা যায় না
# text.append("!")  # AttributeError: 'str' object has no attribute 'append'

# ❌ মুছে ফেলা যায় না
# text.remove("e")  # AttributeError: 'str' object has no attribute 'remove'
```

১৬.৫.২ String পরিবর্তন করতে হলে নতুন String তৈরি করতে হয়

```python
text = "Hello"

# নতুন স্ট্রিং তৈরি
new_text = "J" + text[1:]  # Jello
print(new_text)  # Jello

# replace() দিয়ে নতুন স্ট্রিং
new_text = text.replace("e", "a")  # Hallo
print(new_text)  # Hallo

# text অপরিবর্তিত
print(text)  # Hello
```

১৬.৫.৩ কেন String Immutable?

String Immutable হওয়ার কারণ:

১. নিরাপত্তা (Security): ডেটা দুর্ঘটনাক্রমে পরিবর্তিত হবে না।

২. পারফরম্যান্স (Performance): Immutable ডেটা দ্রুত প্রসেস হয়।

৩. হ্যাশিং (Hashing): String Dictionary-এর কী হিসেবে ব্যবহার করা যায়।

৪. থ্রেড-সেফটি (Thread-Safety): একাধিক থ্রেডে নিরাপদ।

---

১৬.6 String-এর মেথডসমূহ (Methods)

১৬.৬.১ মেথডের তালিকা

String-এর অনেক মেথড আছে। নিচে গুরুত্বপূর্ণ মেথডগুলোর তালিকা দেওয়া হলো:

মেথড বিবরণ উদাহরণ
upper() বড় হাতের অক্ষরে "hello".upper() → "HELLO"
lower() ছোট হাতের অক্ষরে "HELLO".lower() → "hello"
capitalize() প্রথম অক্ষর বড় "hello".capitalize() → "Hello"
title() প্রতিটি শব্দের প্রথম অক্ষর বড় "hello world".title() → "Hello World"
swapcase() বড়↔ছোট পরিবর্তন "Hello".swapcase() → "hELLO"
strip() শুরু ও শেষের স্পেস সরায় " hello ".strip() → "hello"
lstrip() শুরুর স্পেস সরায় " hello".lstrip() → "hello"
rstrip() শেষের স্পেস সরায় "hello ".rstrip() → "hello"
split() স্পেস দিয়ে ভাগ করে লিস্ট তৈরি "a b c".split() → ["a","b","c"]
join() লিস্টের আইটেম জোড়া দেয় "-".join(["a","b"]) → "a-b"
replace() সাবস্ট্রিং প্রতিস্থাপন "hello".replace("e","a") → "hallo"
find() সাবস্ট্রিং খোঁজে "hello".find("e") → 1
index() সাবস্ট্রিং খোঁজে (Error) "hello".index("e") → 1
count() সাবস্ট্রিং গণনা "hello".count("l") → 2
startswith() দিয়ে শুরু হয় কিনা "hello".startswith("h") → True
endswith() দিয়ে শেষ হয় কিনা "hello".endswith("o") → True
isupper() সব অক্ষর বড় কিনা "HELLO".isupper() → True
islower() সব অক্ষর ছোট কিনা "hello".islower() → True
isalpha() শুধু অক্ষর কিনা "hello".isalpha() → True
isdigit() শুধু সংখ্যা কিনা "123".isdigit() → True
isalnum() অক্ষর বা সংখ্যা কিনা "hello123".isalnum() → True
isspace() শুধু স্পেস কিনা " ".isspace() → True
len() দৈর্ঘ্য (বিল্ট-ইন) len("hello") → 5

১৬.৬.২ কেস পরিবর্তনের মেথড

```python
text = "hello world"

# upper() - বড় হাতের
print(text.upper())  # HELLO WORLD

# lower() - ছোট হাতের
print(text.lower())  # hello world

# capitalize() - প্রথম অক্ষর বড়
print(text.capitalize())  # Hello world

# title() - প্রতিটি শব্দের প্রথম অক্ষর বড়
print(text.title())  # Hello World

# swapcase() - বড়↔ছোট পরিবর্তন
print(text.swapcase())  # HELLO WORLD
```

১৬.৬.৩ স্পেস সরানোর মেথড

```python
text = "  hello world  "

# strip() - শুরু ও শেষের স্পেস সরায়
print(text.strip())  # "hello world"

# lstrip() - শুরুর স্পেস সরায়
print(text.lstrip())  # "hello world  "

# rstrip() - শেষের স্পেস সরায়
print(text.rstrip())  # "  hello world"

# specific characters সরানো
text2 = "!!!hello!!!"
print(text2.strip("!"))  # hello
```

১৬.৬.৪ স্প্লিট ও জয়েন মেথড

```python
# split() - স্ট্রিংকে লিস্টে ভাগ করে
text = "apple,banana,cherry"
fruits = text.split(",")
print(fruits)  # ['apple', 'banana', 'cherry']

# split() ডিফল্ট স্পেস দিয়ে
text = "a b c d"
print(text.split())  # ['a', 'b', 'c', 'd']

# split() maxsplit সহ
text = "a b c d e"
print(text.split(maxsplit=2))  # ['a', 'b', 'c d e']

# join() - লিস্টের আইটেম জোড়া দেয়
fruits = ['apple', 'banana', 'cherry']
print(", ".join(fruits))  # apple, banana, cherry
print("-".join(fruits))  # apple-banana-cherry
print("".join(fruits))  # applebananacherry
```

১৬.৬.৫ খোঁজার মেথড

```python
text = "hello world hello python"

# find() - প্রথম occurrence-এর ইনডেক্স
print(text.find("world"))  # 6
print(text.find("python"))  # 18
print(text.find("java"))  # -1 (না থাকলে)

# find() - start এবং end দিয়ে
print(text.find("hello", 2))  # 12 (২ থেকে খোঁজ)

# index() - প্রথম occurrence-এর ইনডেক্স (Error)
print(text.index("world"))  # 6
# print(text.index("java"))  # ValueError: substring not found

# rfind() - শেষ occurrence-এর ইনডেক্স
print(text.rfind("hello"))  # 12

# rindex() - শেষ occurrence-এর ইনডেক্স
print(text.rindex("hello"))  # 12

# count() - গণনা
print(text.count("hello"))  # 2
print(text.count("l"))  # 4
```

১৬.৬.৬ শর্ত পরীক্ষার মেথড

```python
# isupper() - সব অক্ষর বড়?
print("HELLO".isupper())  # True
print("Hello".isupper())  # False

# islower() - সব অক্ষর ছোট?
print("hello".islower())  # True
print("Hello".islower())  # False

# isalpha() - শুধু অক্ষর?
print("Hello".isalpha())  # True
print("Hello123".isalpha())  # False

# isdigit() - শুধু সংখ্যা?
print("123".isdigit())  # True
print("123a".isdigit())  # False

# isalnum() - অক্ষর বা সংখ্যা?
print("Hello123".isalnum())  # True
print("Hello 123".isalnum())  # False

# isspace() - শুধু স্পেস?
print("   ".isspace())  # True
print(" a ".isspace())  # False

# startswith() / endswith()
text = "hello world"
print(text.startswith("hello"))  # True
print(text.startswith("world"))  # False
print(text.endswith("world"))  # True
print(text.endswith("hello"))  # False
```

১৬.৬.৭ রিপ্লেসমেন্ট মেথড

```python
text = "hello world"

# replace() - সাবস্ট্রিং প্রতিস্থাপন
print(text.replace("world", "Python"))  # hello Python
print(text.replace("l", "x"))  # hexxo worxd

# replace() - count সহ
print(text.replace("l", "x", 1))  # hexlo world (শুধু ১ বার)
```

---

১৬.7 String ফর্ম্যাটিং (Formatting)

১৬.৭.১ % ফর্ম্যাটিং (Old Style)

```python
name = "John"
age = 25

# % ফর্ম্যাটিং
text = "My name is %s and I am %d years old" % (name, age)
print(text)  # My name is John and I am 25 years old

# অন্যান্য ফরম্যাট
print("Float: %f" % 3.14)  # Float: 3.140000
print("Float: %.2f" % 3.14)  # Float: 3.14
print("Hex: %x" % 255)  # Hex: ff
```

১৬.৭.২ format() মেথড (New Style)

```python
name = "John"
age = 25
city = "Dhaka"

# format() - পজিশন অনুযায়ী
text = "My name is {} and I am {} years old".format(name, age)
print(text)  # My name is John and I am 25 years old

# format() - ইনডেক্স অনুযায়ী
text = "My name is {1} and I am {0} years old".format(age, name)
print(text)  # My name is John and I am 25 years old

# format() - কীওয়ার্ড অনুযায়ী
text = "My name is {name} and I live in {city}".format(name=name, city=city)
print(text)  # My name is John and I live in Dhaka

# format() - ফরম্যাটিং সহ
print("{:.2f}".format(3.14159))  # 3.14
print("{:10}".format("Hello"))  # "Hello     "
print("{:<10}".format("Hello"))  # "Hello     " (বাম দিকে)
print("{:>10}".format("Hello"))  # "     Hello" (ডান দিকে)
print("{:^10}".format("Hello"))  # "  Hello   " (মাঝে)
```

১৬.৭.৩ f-strings (Python 3.6+) - সেরা পদ্ধতি

```python
name = "John"
age = 25
city = "Dhaka"

# f-strings
text = f"My name is {name} and I am {age} years old"
print(text)  # My name is John and I am 25 years old

# f-strings - এক্সপ্রেশন
print(f"Next year I will be {age + 1} years old")  # Next year I will be 26 years old

# f-strings - ফরম্যাটিং
pi = 3.14159
print(f"Pi: {pi:.2f}")  # Pi: 3.14
print(f"Name: {name:>10}")  # Name:       John (ডান দিকে)
print(f"Name: {name:<10}")  # Name: John       (বাম দিকে)
print(f"Name: {name:^10}")  # Name:   John     (মাঝে)

# f-strings - মাল্টি-লাইন
text = f"""
Name: {name}
Age: {age}
City: {city}
"""
print(text)
```

---

১৬.8 Escape Characters

১৬.৮.১ সাধারণ Escape Characters

Escape বিবরণ উদাহরণ
\n নতুন লাইন (Newline) "Hello\nWorld"
\t ট্যাব (Tab) "Hello\tWorld"
\' সিঙ্গেল কোটেশন 'She\'s'
\" ডাবল কোটেশন "He said \"Hello\""
\\ ব্যাকস্ল্যাশ "C:\\Users"
\r ক্যারেজ রিটার্ন "Hello\rWorld"
\b ব্যাকস্পেস "Hello\bWorld"

```python
# নতুন লাইন
print("Hello\nWorld")
# Hello
# World

# ট্যাব
print("Hello\tWorld")
# Hello    World

# সিঙ্গেল কোটেশন
print('She\'s a doctor')  # She's a doctor

# ডাবল কোটেশন
print("He said \"Hello\"")  # He said "Hello"

# ব্যাকস্ল্যাশ
print("C:\\Users\\John")  # C:\Users\John
```

১৬.৮.২ Raw Strings (r)

Raw String-এ Escape Characters কাজ করে না। সবকিছু আক্ষরিকভাবে নেওয়া হয়।

```python
# সাধারণ স্ট্রিং
print("C:\\Users\\John")  # C:\Users\John

# Raw String
print(r"C:\Users\John")  # C:\Users\John

# Raw String ব্যবহার
path = r"C:\Users\John\Documents"
print(path)  # C:\Users\John\Documents

# Raw String - নিউ লাইন কাজ করে না
print(r"Hello\nWorld")  # Hello\nWorld (এস্কেপ কাজ করে না)
```

---

১৬.9 String-এর অপারেশনসমূহ

১৬.৯.১ + অপারেটর - যোগ

```python
str1 = "Hello"
str2 = "World"

# + দিয়ে যোগ
text = str1 + " " + str2
print(text)  # Hello World
```

১৬.৯.২ * অপারেটর - পুনরাবৃত্তি

```python
text = "Hello"

# * দিয়ে পুনরাবৃত্তি
print(text * 3)  # HelloHelloHello
print("-" * 10)  # ----------
```

১৬.৯.৩ in অপারেটর - সদস্যতা পরীক্ষা

```python
text = "Hello World"

print("Hello" in text)  # True
print("World" in text)  # True
print("Python" in text)  # False
print("x" not in text)  # True
```

১৬.৯.৪ len() - দৈর্ঘ্য

```python
text = "Hello World"
print(len(text))  # 11 (স্পেস সহ)
```

১৬.৯.৫ max() এবং min()

```python
text = "Hello"
print(max(text))  # o (সর্বোচ্চ ASCII মান)
print(min(text))  # H (সর্বনিম্ন ASCII মান)
```

---

১৬.10 String-এর ব্যবহারিক উদাহরণ

১৬.১০.১ ইউজার ইনপুট ভ্যালিডেশন

```python
# ইমেইল ভ্যালিডেশন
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
    if " " in email:
        return False
    return True

# টেস্ট
emails = ["john@email.com", "invalid", "john@", "@email.com", "john email.com"]
for email in emails:
    print(f"{email}: {validate_email(email)}")
# john@email.com: True
# invalid: False
# john@: False
# @email.com: False
# john email.com: False
```

১৬.১০.২ পাসওয়ার্ড শক্তি পরীক্ষা

```python
def password_strength(password):
    score = 0
    feedback = []
    
    # দৈর্ঘ্য
    if len(password) >= 8:
        score += 1
    else:
        feedback.append("Password must be at least 8 characters")
    
    # বড় হাতের অক্ষর
    if any(c.isupper() for c in password):
        score += 1
    else:
        feedback.append("Add uppercase letters")
    
    # ছোট হাতের অক্ষর
    if any(c.islower() for c in password):
        score += 1
    else:
        feedback.append("Add lowercase letters")
    
    # সংখ্যা
    if any(c.isdigit() for c in password):
        score += 1
    else:
        feedback.append("Add numbers")
    
    # বিশেষ চিহ্ন
    special = "!@#$%^&*()_+-="
    if any(c in special for c in password):
        score += 1
    else:
        feedback.append("Add special characters (!@#$%^&*())")
    
    # Strength Level
    if score == 5:
        strength = "Strong"
    elif score >= 3:
        strength = "Medium"
    else:
        strength = "Weak"
    
    return strength, feedback

# টেস্ট
password = "Pass123!"
strength, feedback = password_strength(password)
print(f"Password: {password}")
print(f"Strength: {strength}")
if feedback:
    print("Feedback:")
    for f in feedback:
        print(f"- {f}")
```

১৬.১০.৩ টেক্সট প্রসেসিং

```python
# টেক্সট থেকে শব্দ গণনা
text = "Hello world! Hello Python. Python is great."

# পাঙ্কচুয়েশন সরানো
import string
clean_text = text.translate(str.maketrans('', '', string.punctuation))
print(clean_text)  # Hello world Hello Python Python is great

# শব্দে ভাগ করা
words = clean_text.lower().split()
print(words)  # ['hello', 'world', 'hello', 'python', 'python', 'is', 'great']

# শব্দ গণনা
word_count = {}
for word in words:
    word_count[word] = word_count.get(word, 0) + 1

print("Word Count:")
for word, count in word_count.items():
    print(f"{word}: {count}")
# hello: 2
# world: 1
# python: 2
# is: 1
# great: 1
```

---

১৬.11 String-এর সুবিধা ও অসুবিধা

১৬.১১.১ সুবিধা (Advantages)

সুবিধা ব্যাখ্যা
সহজ টেক্সট নিয়ে কাজ করা সহজ
শক্তিশালী মেথড অনেক মেথড আছে
ইমিউটেবল নিরাপদ এবং থ্রেড-সেফ
হ্যাশেবল Dictionary-এর কী হিসেবে ব্যবহার করা যায়
ইউনিকোড সাপোর্ট সব ভাষার অক্ষর সাপোর্ট করে

১৬.১১.২ অসুবিধা (Disadvantages)

অসুবিধা ব্যাখ্যা
ইমিউটেবল পরিবর্তন করতে নতুন String তৈরি করতে হয়
পারফরম্যান্স অনেক String অপারেশন ধীর (বড় String-এর জন্য)
মেমোরি প্রতিটি পরিবর্তনে নতুন মেমোরি লাগে

---

───────────

📝 সারাংশ (Summary)

· String হলো ইমিউটেবল এবং অর্ডারযুক্ত অক্ষরের ক্রম
· String তৈরি: '', "", ''' ''', """ """
· Indexing: ০ থেকে শুরু, নেগেটিভ -১ থেকে
· Slicing: string[start:end:step]
· Immutability: String পরিবর্তন করা যায় না
· Methods: upper(), lower(), strip(), split(), join(), replace(), find(), count(), ইত্যাদি
· Formatting: %, format(), f-strings
· Escape Characters: \n, \t, \', \", \\
· Raw Strings: r"..." (এস্কেপ কাজ করে না)
· Operations: + (যোগ), * (পুনরাবৃত্তি), in (সদস্যতা)

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
String পরিবর্তনের চেষ্টা নতুন String তৈরি করুন
ভুল ইনডেক্স ব্যবহার ইনডেক্স ০ থেকে শুরু
স্লাইসিং-এ end ইনডেক্স ভুল end ইনডেক্স বাদ যায়
f-string-এ ভুল সিনট্যাক্স f"{variable}"
Escape ভুলে যাওয়া \ ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. f-strings ব্যবহার করুন: Python 3.6+ এ f-strings ব্যবহার করুন (সবচেয়ে দ্রুত ও সহজ)।

২. join() ব্যবহার করুন: String যোগের জন্য + এর পরিবর্তে join() ব্যবহার করুন (দ্রুত)।

```python
# ❌ ধীর
result = ""
for word in words:
    result += word

# ✅ দ্রুত
result = "".join(words)
```

৩. strip() ব্যবহার করুন: ইনপুট থেকে স্পেস সরাতে।

৪. সঠিক কেস ব্যবহার করুন: upper(), lower(), title() প্রয়োজন মতো।

---

🏋️ ব্যায়াম (Exercises)

১. আপনার নাম সংরক্ষণ করার জন্য একটি String তৈরি করুন।

২. String-এর প্রথম এবং শেষ অক্ষর প্রিন্ট করুন।

৩. String-টি উল্টো করে প্রিন্ট করুন।

৪. String-এ কতটি অক্ষর আছে তা গণনা করুন।

৫. String-এ একটি সাবস্ট্রিং খুঁজুন এবং তার ইনডেক্স দেখান।

৬. String-এর সব অক্ষর বড় হাতের করুন।

৭. String-এ স্পেসগুলো সরিয়ে ফেলুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: টেক্সট অ্যানালাইজার

```python
# Text Analyzer
def analyze_text(text):
    print("=" * 50)
    print("TEXT ANALYZER")
    print("=" * 50)
    
    # বেসিক স্ট্যাটিস্টিক্স
    print(f"\nTotal Characters: {len(text)}")
    print(f"Characters (without spaces): {len(text.replace(' ', ''))}")
    print(f"Total Words: {len(text.split())}")
    print(f"Total Lines: {len(text.splitlines())}")
    
    # অক্ষর গণনা
    letters = sum(c.isalpha() for c in text)
    digits = sum(c.isdigit() for c in text)
    spaces = sum(c.isspace() for c in text)
    special = len(text) - letters - digits - spaces
    
    print(f"\nLetters: {letters}")
    print(f"Digits: {digits}")
    print(f"Spaces: {spaces}")
    print(f"Special Characters: {special}")
    
    # শব্দ গণনা
    words = text.lower().split()
    word_count = {}
    for word in words:
        # পাঙ্কচুয়েশন সরানো
        word = word.strip('.,!?;:()"\'')
        if word:
            word_count[word] = word_count.get(word, 0) + 1
    
    print("\nTop 5 Most Common Words:")
    common = sorted(word_count.items(), key=lambda x: x[1], reverse=True)[:5]
    for word, count in common:
        print(f"  {word}: {count}")
    
    # প্যালিনড্রোম চেক
    clean_text = ''.join(c.lower() for c in text if c.isalnum())
    is_palindrome = clean_text == clean_text[::-1]
    print(f"\nIs Palindrome: {is_palindrome}")
    
    print("\n" + "=" * 50)

# টেস্ট
text = """Hello world! Hello Python. Python is great.
This is a test text for analysis."""
analyze_text(text)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ String:

Skillion একটি Django প্রকল্প। Django-তে String ব্যবহার করা হয়:

১. Model-এ String Fields:

```python
# models.py
class Course(models.Model):
    title = models.CharField(max_length=200)  # String
    description = models.TextField()  # Long String
    slug = models.SlugField(max_length=200, unique=True)  # URL-friendly String
```

২. View-এ String:

```python
# views.py
def course_detail(request, slug):
    course = get_object_or_404(Course, slug=slug)
    # String formatting
    title = f"{course.title} - Skillion"
    # String methods
    description = course.description[:200] + "..."
    return render(request, 'courses/detail.html', {
        'course': course,
        'title': title,
        'description': description
    })
```

৩. URL-এ String:

```python
# urls.py
urlpatterns = [
    path('courses/<slug:slug>/', views.course_detail, name='course_detail'),
]
```

৪. Template-এ String:

```html
<!-- detail.html -->
<h1>{{ course.title|upper }}</h1>
<p>{{ course.description|truncatewords:50 }}</p>
<p>{{ course.created_at|date:"D d M Y" }}</p>
```

৫. Form-এ String:

```python
# forms.py
class CourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ['title', 'description']
    
    def clean_title(self):
        title = self.cleaned_data.get('title')
        if len(title) < 5:
            raise forms.ValidationError("Title must be at least 5 characters")
        return title.title()  # Capitalize each word
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Python-এ String কী?

উত্তর: String হলো ইমিউটেবল (অপরিবর্তনীয়) এবং অর্ডারযুক্ত অক্ষরের ক্রম। এটি টেক্সট ডেটা সংরক্ষণের জন্য ব্যবহৃত হয়। সিঙ্গেল কোটেশন বা ডাবল কোটেশনের মধ্যে লেখা হয়।

---

প্রশ্ন ২: String-এর অপরিবর্তনীয়তার অর্থ কী?

উত্তর: String Immutable মানে একবার তৈরি করলে এর অক্ষর পরিবর্তন করা যায় না। পরিবর্তন করতে হলে নতুন String তৈরি করতে হয়। এটি নিরাপত্তা, পারফরম্যান্স, এবং থ্রেড-সেফটির জন্য ভালো।

---

প্রশ্ন ৩: String-এর কিছু গুরুত্বপূর্ণ মেথড কী কী?

উত্তর: upper(), lower(), strip(), split(), join(), replace(), find(), count(), startswith(), endswith(), isupper(), islower(), ইত্যাদি।

---

প্রশ্ন ৪: f-string কী এবং কেন এটি ব্যবহার করবেন?

উত্তর: f-string হলো Python 3.6+ এর একটি String ফর্ম্যাটিং পদ্ধতি। এটি f"Hello {name}" সিনট্যাক্স ব্যবহার করে। এটি দ্রুত, সহজ, এবং পঠনযোগ্য। অন্যান্য ফর্ম্যাটিং পদ্ধতির চেয়ে ভালো।

---

প্রশ্ন ৫: split() এবং join()-এর মধ্যে পার্থক্য কী?

উত্তর: split() একটি String কে ভাগ করে List তৈরি করে। join() একটি List-এর আইটেমগুলো জোড়া দিয়ে String তৈরি করে। এরা বিপরীত কাজ করে।

---

প্রশ্ন ৬: Escape Characters কী?

উত্তর: Escape Characters হলো বিশেষ অক্ষর যা String-এ বিশেষ অর্থ বহন করে। \n নতুন লাইন, \t ট্যাব, \' সিঙ্গেল কোটেশন, \" ডাবল কোটেশন, \\ ব্যাকস্ল্যাশ।

---

প্রশ্ন ৭: Raw String কী?

উত্তর: Raw String হলো এমন String যেখানে Escape Characters কাজ করে না। এটি r"..." সিনট্যাক্স ব্যবহার করে। পাথ (Path) এবং Regex-এর জন্য উপযোগী।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 16 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই