অধ্যায় ২১: Python Loops (for, while)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Conditions সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Loops (লুপ) সম্পর্কে জানবো। Loops হলো প্রোগ্রামিংয়ের সবচেয়ে গুরুত্বপূর্ণ ধারণাগুলোর একটি। এগুলি দিয়ে আমরা পুনরাবৃত্তিমূলক (Repetitive) কাজ সহজে করতে পারি। Django-তে Loops ব্যাপকভাবে ব্যবহৃত হয়—ডেটাবেস থেকে ডেটা আনা, টেমপ্লেটে লিস্ট রেন্ডার করা, ব্যাচ অপারেশন—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Loops সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Loops কী এবং কেন এটি দরকার
• for Loop
• while Loop
• Loop Control Statements (break, continue, pass)
• Nested Loops (ভিতরে লুপ)
• Loop-এর সাথে else
• for Loop-এর বিভিন্ন ব্যবহার
• while Loop-এর বিভিন্ন ব্যবহার
• Loop-এর ব্যবহারিক উদাহরণ
• Loop-এর সুবিধা ও অসুবিধা
• Common Mistakes

───────────

২১.১ Loops কী?

২১.১.১ Loops-এর সংজ্ঞা

Loop (লুপ) হলো একটি কন্ট্রোল স্ট্রাকচার (Control Structure) যা একটি ব্লক কোড বারবার চালায় যতক্ষণ না একটি নির্দিষ্ট শর্ত পূরণ হয়। Python-এ দুই ধরনের Loop আছে:

· for Loop - একটি সিকোয়েন্সের (Sequence) উপর Iterate করে
· while Loop - একটি শর্ত সত্য থাকা পর্যন্ত চলতে থাকে

সহজ ভাষায়: Loop হলো একটি পুনরাবৃত্তি ব্যবস্থা যা একটি কাজ বারবার করে। যেমন: একটি তালিকার প্রতিটি আইটেম প্রিন্ট করা।

২১.১.২ Loops-এর সাদৃশ্য (Analogy)

Loops বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার হাতে একটি বই আছে যার ১০টি পৃষ্ঠা আছে। আপনি প্রতিটি পৃষ্ঠা পড়তে চান। আপনি পৃষ্ঠা ১ থেকে শুরু করে ১০ পর্যন্ত পড়েন। এটি একটি Loop—আপনি প্রতিটি পৃষ্ঠার জন্য একই কাজ (পড়া) করেন।

Loops ঠিক তেমনই—একটি কাজ বারবার করা।

২১.১.৩ কেন Loops দরকার?

Loops দরকার কারণ:

১. পুনরাবৃত্তি: একই কাজ বারবার করতে হয়।

২. ডেটা প্রসেসিং: লিস্ট, টাপল, ডিকশনারির প্রতিটি আইটেম প্রসেস করতে হয়।

৩. অটোমেশন: স্বয়ংক্রিয়ভাবে কাজ করতে হয়।

৪. স্কেলেবিলিটি: যেকোনো আকারের ডেটা নিয়ে কাজ করতে হয়।

---

২১.2 for Loop

২১.২.১ for Loop-এর সিনট্যাক্স

```python
for variable in iterable:
    # প্রতিটি আইটেমের জন্য এই কোড চালাবে
    statement(s)
```

২১.২.২ for Loop-এর উদাহরণ

```python
# লিস্টের উপর Loop
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
# apple
# banana
# cherry

# স্ট্রিংয়ের উপর Loop
text = "Hello"
for char in text:
    print(char)
# H
# e
# l
# l
# o

# টাপলের উপর Loop
colors = ("red", "green", "blue")
for color in colors:
    print(color)
# red
# green
# blue

# ডিকশনারির উপর Loop
student = {"name": "John", "age": 25, "city": "Dhaka"}
for key in student:
    print(f"{key}: {student[key]}")
# name: John
# age: 25
# city: Dhaka

# range() ব্যবহার করে Loop
for i in range(5):
    print(i)
# 0
# 1
# 2
# 3
# 4

# range(start, end, step)
for i in range(2, 10, 2):
    print(i)
# 2
# 4
# 6
# 8
```

২১.২.৩ for Loop-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: fruits = ["apple", "banana", "cherry"]
─────────────────────────────────────────────────
🔍 উদ্দেশ্য: ফলের একটি লিস্ট তৈরি করার জন্য
⚙️ কী করে: তিনটি ফলের নাম সংরক্ষণ করে

───────────
Line 2: for fruit in fruits:
───────────────────────────────
🔍 উদ্দেশ্য: লিস্টের প্রতিটি আইটেমের উপর Loop চালানোর জন্য
⚙️ কী করে: fruits লিস্টের প্রথম আইটেম fruit-এ অ্যাসাইন করে এবং ব্লক চালায়। শেষ আইটেম পর্যন্ত চলতে থাকে।
⚠️ না থাকলে: লিস্টের আইটেমগুলো অ্যাক্সেস করা যেত না
🧠 Internal: Python fruits লিস্টের Iterator তৈরি করে। প্রতিটি Iteration-এ পরবর্তী আইটেম fruit-এ অ্যাসাইন করে।

───────────
Word 1: for
━━━━━━━━━━━━━━━
অর্থ: "জন্য"
উদ্দেশ্য: Loop শুরু করার জন্য
Grammar: for variable in iterable:

───────────
Word 2: fruit
━━━━━━━━━━━━━━━
অর্থ: একটি ভেরিয়েবল
উদ্দেশ্য: প্রতিটি আইটেম সংরক্ষণের জন্য
Grammar: যেকোনো বৈধ ভেরিয়েবল নাম

───────────
Word 3: in
━━━━━━━━━━━━━━━
অর্থ: "মধ্যে"
উদ্দেশ্য: কোন Iterable-এর উপর Loop চালাবে তা নির্ধারণের জন্য

───────────
Word 4: fruits
━━━━━━━━━━━━━━━
অর্থ: Iterable (লিস্ট)
উদ্দেশ্য: Loop-এর জন্য ডেটা সরবরাহ করার জন্য

───────────
Line 3: print(fruit)
───────────────────────
🔍 উদ্দেশ্য: প্রতিটি ফল প্রিন্ট করার জন্য
⚙️ কী করে: বর্তমান fruit-এর মান প্রিন্ট করে
⚠️ না থাকলে: কোনো আউটপুট হতো না

২১.২.4 for Loop-এর বিভিন্ন ব্যবহার

```python
# enumerate() - ইনডেক্স সহ Loop
fruits = ["apple", "banana", "cherry"]
for index, fruit in enumerate(fruits):
    print(f"Index {index}: {fruit}")
# Index 0: apple
# Index 1: banana
# Index 2: cherry

# enumerate(start=1) - ইনডেক্স ১ থেকে শুরু
for index, fruit in enumerate(fruits, start=1):
    print(f"Position {index}: {fruit}")
# Position 1: apple
# Position 2: banana
# Position 3: cherry

# zip() - একাধিক লিস্টের উপর Loop
names = ["John", "Alice", "Bob"]
ages = [25, 22, 20]
for name, age in zip(names, ages):
    print(f"{name} is {age} years old")
# John is 25 years old
# Alice is 22 years old
# Bob is 20 years old

# items() - ডিকশনারির উপর Loop
student = {"name": "John", "age": 25, "city": "Dhaka"}
for key, value in student.items():
    print(f"{key}: {value}")
# name: John
# age: 25
# city: Dhaka

# reversed() - উল্টো Loop
for i in reversed(range(5)):
    print(i)
# 4
# 3
# 2
# 1
# 0
```

---

২১.3 while Loop

২১.৩.১ while Loop-এর সিনট্যাক্স

```python
while condition:
    # condition True থাকা পর্যন্ত এই কোড চালাবে
    statement(s)
```

২১.৩.২ while Loop-এর উদাহরণ

```python
# বেসিক while Loop
count = 0
while count < 5:
    print(count)
    count += 1
# 0
# 1
# 2
# 3
# 4

# ইনফিনিট Loop (সাবধান!)
# while True:
#     print("This will run forever")

# ইউজার ইনপুট সহ while Loop
password = ""
while password != "secret":
    password = input("Enter password: ")
    if password == "secret":
        print("Access granted!")
    else:
        print("Wrong password, try again")
```

২১.৩.৩ while Loop-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: count = 0
─────────────────────────
🔍 উদ্দেশ্য: কাউন্টার শুরু করার জন্য
⚙️ কী করে: count ভেরিয়েবলে ০ মান সংরক্ষণ করে

───────────
Line 2: while count < 5:
───────────────────────────
🔍 উদ্দেশ্য: শর্ত চেক করার জন্য
⚙️ কী করে: count < 5 চেক করে। True হলে ব্লক চালায়, False হলে Loop শেষ করে।
⚠️ না থাকলে: Loop চলত না
🧠 Internal: Python প্রতিটি Iteration-এ শর্ত চেক করে। True থাকা পর্যন্ত চলতে থাকে।

───────────
Word 1: while
━━━━━━━━━━━━━━━
অর্থ: "যখন"
উদ্দেশ্য: Loop শুরু করার জন্য
Grammar: while condition:

───────────
Word 2: count < 5
━━━━━━━━━━━━━━━━━━━
অর্থ: শর্ত
উদ্দেশ্য: কখন Loop চলবে তা নির্ধারণ করার জন্য

───────────
Line 3: print(count)
───────────────────────
🔍 উদ্দেশ্য: বর্তমান সংখ্যা প্রিন্ট করার জন্য
⚙️ কী করে: count-এর মান প্রিন্ট করে

───────────
Line 4: count += 1
─────────────────────
🔍 উদ্দেশ্য: কাউন্টার ইনক্রিমেন্ট করার জন্য
⚙️ কী করে: count-এর মান ১ বাড়ায়
⚠️ না থাকলে: Infinity Loop হতো

২১.৩.4 while Loop-এর বিভিন্ন ব্যবহার

```python
# ইউজার ইনপুট ভ্যালিডেশন
while True:
    age = input("Enter your age: ")
    if age.isdigit():
        age = int(age)
        if 0 <= age <= 150:
            print(f"You are {age} years old")
            break
        else:
            print("Age must be between 0 and 150")
    else:
        print("Please enter a valid number")

# ফাইল পড়া
with open('data.txt', 'r') as file:
    line = file.readline()
    while line:
        print(line.strip())
        line = file.readline()

# গেম লুপ
import random
secret = random.randint(1, 100)
attempts = 0

while True:
    guess = int(input("Guess a number (1-100): "))
    attempts += 1
    
    if guess == secret:
        print(f"Correct! You took {attempts} attempts")
        break
    elif guess < secret:
        print("Too low")
    else:
        print("Too high")
```

---

২১.4 Loop Control Statements

২১.৪.১ break

break Loop থেকে সম্পূর্ণভাবে বেরিয়ে আসে (Exit)।

```python
# break উদাহরণ
for i in range(10):
    if i == 5:
        break
    print(i)
# 0
# 1
# 2
# 3
# 4

# while Loop-এ break
count = 0
while count < 10:
    if count == 5:
        break
    print(count)
    count += 1
# 0
# 1
# 2
# 3
# 4
```

২১.৪.২ continue

continue বর্তমান Iteration স্কিপ করে পরবর্তী Iteration-এ যায়।

```python
# continue উদাহরণ
for i in range(10):
    if i % 2 == 0:
        continue
    print(i)
# 1
# 3
# 5
# 7
# 9

# while Loop-এ continue
count = 0
while count < 10:
    count += 1
    if count % 2 == 0:
        continue
    print(count)
# 1
# 3
# 5
# 7
# 9
```

২১.৪.৩ pass

pass কিছুই করে না। এটি একটি Placeholder (জায়গা রাখার জন্য)।

```python
# pass উদাহরণ
for i in range(5):
    if i == 2:
        pass  # পরে কোড লেখার জন্য জায়গা
    else:
        print(i)
# 0
# 1
# 3
# 4

# ফাংশনে pass
def future_function():
    pass  # পরে ইমপ্লিমেন্ট করব

# ক্লাসে pass
class FutureClass:
    pass
```

২১.৪.৪ Loop Control Statements-এর তুলনা

স্টেটমেন্ট কাজ উদাহরণ
break Loop থেকে সম্পূর্ণ বেরিয়ে আসে if i == 5: break
continue বর্তমান Iteration স্কিপ করে if i % 2 == 0: continue
pass কিছুই করে না (Placeholder) pass

---

২১.5 Nested Loops (ভিতরে লুপ)

২১.৫.১ Nested Loops কী?

Nested Loop হলো একটি Loop-এর ভিতরে আরেকটি Loop। অর্থাৎ, একটি for বা while-এর ব্লকের ভিতরে আরেকটি for বা while ব্যবহার করা।

২১.৫.২ Nested Loops-এর উদাহরণ

```python
# Nested for Loop
for i in range(3):  # Outer Loop
    for j in range(3):  # Inner Loop
        print(f"i={i}, j={j}")
# i=0, j=0
# i=0, j=1
# i=0, j=2
# i=1, j=0
# i=1, j=1
# i=1, j=2
# i=2, j=0
# i=2, j=1
# i=2, j=2

# ম্যাট্রিক্স প্রিন্ট
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

for row in matrix:
    for num in row:
        print(num, end=" ")
    print()
# 1 2 3
# 4 5 6
# 7 8 9

# Multiplication Table
for i in range(1, 11):
    for j in range(1, 11):
        print(f"{i * j:4}", end="")
    print()
#    1   2   3   4   5   6   7   8   9  10
#    2   4   6   8  10  12  14  16  18  20
#    ... (up to 10x10)

# Nested while Loop
i = 0
while i < 3:
    j = 0
    while j < 3:
        print(f"i={i}, j={j}")
        j += 1
    i += 1
```

২১.৫.৩ Nested Loops-এর ব্যবহারিক উদাহরণ

```python
# প্যাটার্ন প্রিন্ট
# Triangle Pattern
n = 5
for i in range(1, n + 1):
    for j in range(i):
        print("*", end="")
    print()
# *
# **
# ***
# ****
# *****

# Diamond Pattern
n = 5
for i in range(1, n + 1):
    for j in range(n - i):
        print(" ", end="")
    for k in range(2 * i - 1):
        print("*", end="")
    print()
for i in range(n - 1, 0, -1):
    for j in range(n - i):
        print(" ", end="")
    for k in range(2 * i - 1):
        print("*", end="")
    print()
#     *
#    ***
#   *****
#  *******
# *********
#  *******
#   *****
#    ***
#     *
```

---

২১.6 Loop-এর সাথে else

২১.৬.১ Loop-এর সাথে else কী?

Python-এ Loop-এর সাথে else ব্যবহার করা যায়। else ব্লক তখন চালায় যখন Loop স্বাভাবিকভাবে শেষ হয় (break দিয়ে বের না হয়ে)।

২১.৬.২ Loop-এর সাথে else-এর উদাহরণ

```python
# for Loop-এর সাথে else
for i in range(5):
    print(i)
else:
    print("Loop completed normally")
# 0
# 1
# 2
# 3
# 4
# Loop completed normally

# break থাকলে else চালায় না
for i in range(5):
    if i == 3:
        break
    print(i)
else:
    print("Loop completed normally")
# 0
# 1
# 2
# (else চালায় না)

# while Loop-এর সাথে else
count = 0
while count < 5:
    print(count)
    count += 1
else:
    print("Loop completed normally")
# 0
# 1
# 2
# 3
# 4
# Loop completed normally
```

২১.৬.৩ Loop-এর সাথে else-এর ব্যবহারিক উদাহরণ

```python
# প্রাইম সংখ্যা চেক
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            break
    else:
        return True
    return False

# টেস্ট
for num in range(2, 20):
    if is_prime(num):
        print(f"{num} is prime")
# 2 is prime
# 3 is prime
# 5 is prime
# 7 is prime
# 11 is prime
# 13 is prime
# 17 is prime
# 19 is prime

# লিস্টে আইটেম খোঁজা
def find_item(items, target):
    for item in items:
        if item == target:
            print(f"Found: {target}")
            break
    else:
        print(f"{target} not found")

# টেস্ট
numbers = [1, 2, 3, 4, 5]
find_item(numbers, 3)   # Found: 3
find_item(numbers, 10)  # 10 not found
```

---

২১.7 Loop-এর ব্যবহারিক উদাহরণ

২১.৭.১ স্টুডেন্ট গ্রেড ক্যালকুলেটর

```python
# Student Grade Calculator
students = [
    {"name": "John", "scores": [85, 90, 78, 92]},
    {"name": "Alice", "scores": [95, 88, 92, 90]},
    {"name": "Bob", "scores": [70, 75, 80, 65]},
    {"name": "Charlie", "scores": [60, 55, 70, 62]},
]

# প্রতিটি শিক্ষার্থীর জন্য
for student in students:
    name = student["name"]
    scores = student["scores"]
    
    # গড় গণনা
    total = 0
    for score in scores:
        total += score
    avg = total / len(scores)
    
    # গ্রেড নির্ধারণ
    if avg >= 90:
        grade = "A"
    elif avg >= 80:
        grade = "B"
    elif avg >= 70:
        grade = "C"
    elif avg >= 60:
        grade = "D"
    else:
        grade = "F"
    
    print(f"{name}: Average = {avg:.2f}, Grade = {grade}")
```

২১.৭.২ ফাইল প্রসেসিং

```python
# File Processing
def process_file(filename):
    try:
        with open(filename, 'r') as file:
            lines = file.readlines()
        
        total_lines = len(lines)
        total_chars = 0
        total_words = 0
        
        for line in lines:
            line = line.strip()
            total_chars += len(line)
            words = line.split()
            total_words += len(words)
        
        print(f"File: {filename}")
        print(f"Total Lines: {total_lines}")
        print(f"Total Words: {total_words}")
        print(f"Total Characters: {total_chars}")
        print(f"Average Characters per Line: {total_chars / total_lines:.2f}")
    
    except FileNotFoundError:
        print(f"File {filename} not found")

# process_file('data.txt')
```

২১.৭.৩ সর্টিং অ্যালগরিদম (Bubble Sort)

```python
# Bubble Sort
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        # প্রতিটি পাসে
        swapped = False
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break
    return arr

# টেস্ট
numbers = [64, 34, 25, 12, 22, 11, 90]
print("Original:", numbers)
sorted_numbers = bubble_sort(numbers)
print("Sorted:", sorted_numbers)
```

---

২১.8 Loop-এর সুবিধা ও অসুবিধা

২১.৮.১ সুবিধা (Advantages)

সুবিধা ব্যাখ্যা
পুনরাবৃত্তি একটি কাজ বারবার করা যায়
ডেটা প্রসেসিং যেকোনো আকারের ডেটা প্রসেস করা যায়
অটোমেশন স্বয়ংক্রিয়ভাবে কাজ করা যায়
স্কেলেবিলিটি ডেটা বড় হলে Loop কাজ করে

২১.৮.২ অসুবিধা (Disadvantages)

অসুবিধা ব্যাখ্যা
পারফরম্যান্স বড় ডেটার জন্য ধীর হতে পারে
Infinity Loop ভুল করলে Infinity Loop হতে পারে
জটিলতা Nested Loop জটিল হতে পারে

---

───────────

📝 সারাংশ (Summary)

· Loops পুনরাবৃত্তিমূলক কাজের জন্য ব্যবহৃত হয়
· for Loop - Iterable-এর উপর Iterate করে
· while Loop - শর্ত সত্য থাকা পর্যন্ত চলে
· break - Loop থেকে বেরিয়ে আসে
· continue - বর্তমান Iteration স্কিপ করে
· pass - Placeholder (কিছুই করে না)
· Nested Loops - Loop-এর ভিতরে Loop
· Loop-এর সাথে else - স্বাভাবিক শেষ হলে চালায়
· for Loop ব্যবহার: for variable in iterable
· while Loop ব্যবহার: while condition

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Infinity Loop শর্ত আপডেট করতে ভুলবেন না
Loop-এ ইন্ডেন্টেশন ভুল ৪টি স্পেস ইন্ডেন্টেশন
Loop-এর ভিতরে পরিবর্তন Loop ভেরিয়েবল পরিবর্তন করা থেকে বিরত থাকুন
break ভুলে যাওয়া দরকার হলে break ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. for Loop ব্যবহার করুন: Iterable-এর উপর Loop-এর জন্য for ব্যবহার করুন।

```python
# ❌ খারাপ (while দিয়ে)
i = 0
while i < len(items):
    print(items[i])
    i += 1

# ✅ ভালো (for দিয়ে)
for item in items:
    print(item)
```

২. enumerate() ব্যবহার করুন: ইনডেক্স দরকার হলে।

```python
for i, item in enumerate(items):
    print(f"{i}: {item}")
```

৩. zip() ব্যবহার করুন: একাধিক লিস্টের উপর Loop-এর জন্য।

```python
for name, age in zip(names, ages):
    print(f"{name}: {age}")
```

---

🏋️ ব্যায়াম (Exercises)

১. ১ থেকে ১০ পর্যন্ত সংখ্যা প্রিন্ট করুন (for Loop)।

২. ১ থেকে ১০ পর্যন্ত সংখ্যা প্রিন্ট করুন (while Loop)।

৩. একটি লিস্টের প্রতিটি আইটেম প্রিন্ট করুন।

৪. ১ থেকে ১০০ পর্যন্ত জোড় সংখ্যা প্রিন্ট করুন।

৫. একটি সংখ্যার ফ্যাক্টরিয়াল গণনা করুন (Loop ব্যবহার করে)।

৬. একটি প্যাটার্ন প্রিন্ট করুন (Triangle, Diamond)।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: প্যাটার্ন জেনারেটর

```python
# Pattern Generator
print("=" * 50)
print("PATTERN GENERATOR")
print("=" * 50)

while True:
    print("\n1. Triangle Pattern")
    print("2. Inverted Triangle")
    print("3. Diamond Pattern")
    print("4. Number Pattern")
    print("5. Pyramid Pattern")
    print("6. Exit")
    
    choice = input("\nEnter your choice (1-6): ")
    
    if choice == "6":
        print("Goodbye!")
        break
    
    if choice in ["1", "2", "3", "4", "5"]:
        n = int(input("Enter number of rows: "))
        
        if choice == "1":  # Triangle
            for i in range(1, n + 1):
                print("*" * i)
        
        elif choice == "2":  # Inverted Triangle
            for i in range(n, 0, -1):
                print("*" * i)
        
        elif choice == "3":  # Diamond
            for i in range(1, n + 1):
                print(" " * (n - i) + "*" * (2 * i - 1))
            for i in range(n - 1, 0, -1):
                print(" " * (n - i) + "*" * (2 * i - 1))
        
        elif choice == "4":  # Number Pattern
            for i in range(1, n + 1):
                for j in range(1, i + 1):
                    print(j, end="")
                print()
        
        elif choice == "5":  # Pyramid
            for i in range(1, n + 1):
                print(" " * (n - i) + "*" * (2 * i - 1))
    
    else:
        print("Invalid choice!")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Loops:

Skillion একটি Django প্রকল্প। Django-তে Loops ব্যবহার করা হয়:

১. View-এ Loop:

```python
# views.py
def dashboard(request):
    # QuerySet থেকে ডেটা আনা
    courses = Course.objects.filter(is_active=True)
    enrollments = Enrollment.objects.filter(student=request.user.student)
    
    # Loop দিয়ে ডেটা প্রসেসিং
    course_progress = []
    for enrollment in enrollments:
        course = enrollment.course
        completed = enrollment.completed_lessons.count()
        total = course.lessons.count()
        progress = (completed / total) * 100 if total > 0 else 0
        course_progress.append({
            'course': course,
            'progress': progress,
            'completed': completed,
            'total': total
        })
    
    return render(request, 'dashboard.html', {
        'courses': courses,
        'course_progress': course_progress,
        'total_courses': courses.count(),
        'total_enrollments': enrollments.count()
    })
```

২. Template-এ Loop:

```html
<!-- dashboard.html -->
<h1>My Dashboard</h1>

<h2>Enrolled Courses</h2>
<ul>
    {% for item in course_progress %}
        <li>
            <h3>{{ item.course.title }}</h3>
            <div class="progress-bar">
                <div class="progress" style="width: {{ item.progress }}%">
                    {{ item.progress|floatformat:0 }}%
                </div>
            </div>
            <p>{{ item.completed }} / {{ item.total }} lessons completed</p>
        </li>
    {% empty %}
        <p>You are not enrolled in any course.</p>
    {% endfor %}
</ul>

<h2>All Courses</h2>
<div class="course-grid">
    {% for course in courses %}
        <div class="course-card">
            <h3>{{ course.title }}</h3>
            <p>{{ course.description|truncatewords:20 }}</p>
            <p>Price: ${{ course.price }}</p>
            <a href="{% url 'courses:detail' course.id %}">View Details</a>
        </div>
    {% endfor %}
</div>
```

৩. Management Command-এ Loop:

```python
# management/commands/send_reminders.py
from django.core.management.base import BaseCommand
from django.utils import timezone
from datetime import timedelta

class Command(BaseCommand):
    help = 'Send reminder emails to students'
    
    def handle(self, *args, **options):
        # ৭ দিন পর পর সব কোর্সের জন্য
        courses = Course.objects.filter(is_active=True)
        
        for course in courses:
            enrollments = course.enrollment_set.filter(
                enrolled_at__lte=timezone.now() - timedelta(days=7),
                reminder_sent=False
            )
            
            for enrollment in enrollments:
                # ইমেইল পাঠানো
                self.send_reminder(enrollment)
                
                # আপডেট
                enrollment.reminder_sent = True
                enrollment.save()
                
                self.stdout.write(
                    self.style.SUCCESS(f'Reminder sent to {enrollment.student.email}')
                )
    
    def send_reminder(self, enrollment):
        # ইমেইল পাঠানোর লজিক
        pass
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: for Loop এবং while Loop-এর মধ্যে পার্থক্য কী?

উত্তর: for Loop Iterable-এর উপর Iterate করে (লিস্ট, টাপল, স্ট্রিং), while Loop শর্ত সত্য থাকা পর্যন্ত চলে। for Loop Iteration সংখ্যা জানা থাকলে ব্যবহার করা হয়, while Loop Iteration সংখ্যা জানা না থাকলে ব্যবহার করা হয়।

---

প্রশ্ন ২: break এবং continue-এর মধ্যে পার্থক্য কী?

উত্তর: break Loop থেকে সম্পূর্ণ বেরিয়ে আসে। continue বর্তমান Iteration স্কিপ করে পরবর্তী Iteration-এ যায়।

---

প্রশ্ন ৩: Nested Loop কী?

উত্তর: Nested Loop হলো Loop-এর ভিতরে Loop। Outer Loop এবং Inner Loop থাকে। Inner Loop Outer Loop-এর প্রতিটি Iteration-এ সম্পূর্ণ চলে।

---

প্রশ্ন ৪: Loop-এর সাথে else কীভাবে কাজ করে?

উত্তর: else ব্লক তখন চালায় যখন Loop স্বাভাবিকভাবে শেষ হয় (break দিয়ে বের না হয়ে)। break দিয়ে বের হলে else চালায় না।

---

প্রশ্ন ৫: Infinity Loop কী?

উত্তর: Infinity Loop হলো এমন Loop যা কখনো শেষ হয় না। while True অথবা শর্ত ভুলে আপডেট না করলে Infinity Loop হয়। সাবধান!

---

প্রশ্ন ৬: range() ফাংশন কী?

উত্তর: range() একটি ফাংশন যা সংখ্যার ক্রম তৈরি করে। range(5) → 0, 1, 2, 3, 4। range(2, 10, 2) → 2, 4, 6, 8।

---

প্রশ্ন ৭: enumerate() কী কাজ করে?

উত্তর: enumerate() Loop-এ ইনডেক্স সহ Iterate করতে সাহায্য করে। for i, item in enumerate(items): → ইনডেক্স ও মান পাওয়া যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 21 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই