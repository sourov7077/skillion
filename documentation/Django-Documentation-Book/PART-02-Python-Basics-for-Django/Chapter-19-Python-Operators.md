অধ্যায় ১৯: Python Operators

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Type Conversion সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Operators (অপারেটর) সম্পর্কে জানবো। Operators হলো Python-এর সবচেয়ে মৌলিক এবং গুরুত্বপূর্ণ উপাদান। এগুলি দিয়ে আমরা ভেরিয়েবল এবং মানের উপর বিভিন্ন অপারেশন করতে পারি। Django-তে Operators ব্যাপকভাবে ব্যবহৃত হয়—কোয়েরি ফিল্টারিং, কন্ডিশন চেক, ক্যালকুলেশন—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর সব Operators সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Operators কী এবং কেন এটি দরকার
• Arithmetic Operators (গাণিতিক)
• Assignment Operators (অ্যাসাইনমেন্ট)
• Comparison Operators (তুলনামূলক)
• Logical Operators (লজিকাল)
• Identity Operators (আইডেন্টিটি)
• Membership Operators (সদস্যতা)
• Bitwise Operators (বিটওয়াইজ)
• Operator Precedence (অগ্রাধিকার)
• Operators-এর ব্যবহারিক উদাহরণ
• Operators-এর সুবিধা ও অসুবিধা

───────────

১৯.১ Operators কী?

১৯.১.১ Operators-এর সংজ্ঞা

Operator (অপারেটর) হলো একটি বিশেষ চিহ্ন বা কীওয়ার্ড যা এক বা একাধিক মানের উপর অপারেশন (Operation) করে এবং একটি ফলাফল (Result) তৈরি করে। যে মানগুলোর উপর অপারেশন করা হয় তাদের Operand (অপারেন্ড) বলে।

সহজ ভাষায়: Operator হলো গাণিতিক বা লজিকাল চিহ্ন যা দিয়ে আমরা হিসাব বা তুলনা করি। যেমন: +, -, *, /, ==, >, and, or ইত্যাদি।

১৯.১.২ Operators-এর সাদৃশ্য (Analogy)

Operators বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি ক্যালকুলেটর আছে। ক্যালকুলেটরে বিভিন্ন বাটন আছে—যোগ (+), বিয়োগ (-), গুণ (×), ভাগ (÷)। এই বাটনগুলো হলো Operators। আপনি দুটি সংখ্যা দিয়ে একটি বাটন চাপলে ফলাফল পাবেন।

Operators ঠিক তেমনই—এগুলি মানের উপর অপারেশন করে এবং ফলাফল তৈরি করে।

১৯.১.৩ Operators-এর প্রকারভেদ

Python-এ Operators কয়েকটি শ্রেণিতে ভাগ করা যায়:

```
Python Operators
│
├── Arithmetic Operators (গাণিতিক)
│   ├── + (যোগ)
│   ├── - (বিয়োগ)
│   ├── * (গুণ)
│   ├── / (ভাগ)
│   ├── // (পূর্ণ ভাগ)
│   ├── % (ভাগশেষ)
│   └── ** (পাওয়ার)
│
├── Assignment Operators (অ্যাসাইনমেন্ট)
│   ├── = (সমান)
│   ├── += (যোগ ও অ্যাসাইন)
│   ├── -= (বিয়োগ ও অ্যাসাইন)
│   ├── *= (গুণ ও অ্যাসাইন)
│   ├── /= (ভাগ ও অ্যাসাইন)
│   ├── //= (পূর্ণ ভাগ ও অ্যাসাইন)
│   ├── %= (ভাগশেষ ও অ্যাসাইন)
│   └── **= (পাওয়ার ও অ্যাসাইন)
│
├── Comparison Operators (তুলনামূলক)
│   ├── == (সমান)
│   ├── != (অসমান)
│   ├── > (বড়)
│   ├── < (ছোট)
│   ├── >= (বড় বা সমান)
│   └── <= (ছোট বা সমান)
│
├── Logical Operators (লজিকাল)
│   ├── and (এবং)
│   ├── or (অথবা)
│   └── not (না)
│
├── Identity Operators (আইডেন্টিটি)
│   ├── is (একই)
│   └── is not (একই নয়)
│
├── Membership Operators (সদস্যতা)
│   ├── in (মধ্যে)
│   └── not in (মধ্যে নয়)
│
└── Bitwise Operators (বিটওয়াইজ)
    ├── & (AND)
    ├── | (OR)
    ├── ^ (XOR)
    ├── ~ (NOT)
    ├── << (Left Shift)
    └── >> (Right Shift)
```

---

১৯.২ Arithmetic Operators (গাণিতিক অপারেটর)

১৯.২.১ Arithmetic Operators-এর তালিকা

অপারেটর নাম উদাহরণ ফলাফল
+ যোগ 5 + 3 8
- বিয়োগ 5 - 3 2
* গুণ 5 * 3 15
/ ভাগ 5 / 2 2.5
// পূর্ণ ভাগ (Floor Division) 5 // 2 2
% ভাগশেষ (Modulus) 5 % 2 1
** পাওয়ার (Exponentiation) 5 ** 2 25

১৯.২.২ Arithmetic Operators-এর উদাহরণ

```python
a = 10
b = 3

# যোগ (Addition)
print(f"{a} + {b} = {a + b}")  # 10 + 3 = 13

# বিয়োগ (Subtraction)
print(f"{a} - {b} = {a - b}")  # 10 - 3 = 7

# গুণ (Multiplication)
print(f"{a} * {b} = {a * b}")  # 10 * 3 = 30

# ভাগ (Division) - float রিটার্ন করে
print(f"{a} / {b} = {a / b}")  # 10 / 3 = 3.3333333333333335

# পূর্ণ ভাগ (Floor Division) - int রিটার্ন করে
print(f"{a} // {b} = {a // b}")  # 10 // 3 = 3

# ভাগশেষ (Modulus)
print(f"{a} % {b} = {a % b}")  # 10 % 3 = 1

# পাওয়ার (Exponentiation)
print(f"{a} ** {b} = {a ** b}")  # 10 ** 3 = 1000
```

১৯.২.৩ বিভিন্ন ডেটা টাইপে Arithmetic Operators

```python
# int + int = int
print(5 + 3)        # 8

# int + float = float
print(5 + 3.14)     # 8.14

# float + float = float
print(5.5 + 3.2)    # 8.7

# int / int = float
print(5 / 2)        # 2.5

# int // int = int
print(5 // 2)       # 2

# int % int = int
print(5 % 2)        # 1

# int ** int = int
print(5 ** 2)       # 25

# float ** int = float
print(5.0 ** 2)     # 25.0

# str + str = str (concatenation)
print("Hello" + " " + "World")  # Hello World

# str * int = str (repetition)
print("Hello" * 3)  # HelloHelloHello

# ❌ str + int (Error)
# print("Hello" + 5)  # TypeError
```

---

১৯.৩ Assignment Operators (অ্যাসাইনমেন্ট অপারেটর)

১৯.৩.১ Assignment Operators-এর তালিকা

অপারেটর উদাহরণ সমতুল্য
= x = 5 x = 5
+= x += 3 x = x + 3
-= x -= 3 x = x - 3
*= x *= 3 x = x * 3
/= x /= 3 x = x / 3
//= x //= 3 x = x // 3
%= x %= 3 x = x % 3
**= x **= 3 x = x ** 3
&= x &= 3 x = x & 3
\|= x \|= 3 x = x \| 3
^= x ^= 3 x = x ^ 3
>>= x >>= 3 x = x >> 3
<<= x <<= 3 x = x << 3

১৯.৩.২ Assignment Operators-এর উদাহরণ

```python
# বেসিক অ্যাসাইনমেন্ট
x = 5
print(f"x = {x}")  # x = 5

# যোগ ও অ্যাসাইনমেন্ট
x += 3  # x = x + 3 = 5 + 3
print(f"x += 3 -> {x}")  # x = 8

# বিয়োগ ও অ্যাসাইনমেন্ট
x -= 2  # x = x - 2 = 8 - 2
print(f"x -= 2 -> {x}")  # x = 6

# গুণ ও অ্যাসাইনমেন্ট
x *= 2  # x = x * 2 = 6 * 2
print(f"x *= 2 -> {x}")  # x = 12

# ভাগ ও অ্যাসাইনমেন্ট
x /= 4  # x = x / 4 = 12 / 4
print(f"x /= 4 -> {x}")  # x = 3.0

# পূর্ণ ভাগ ও অ্যাসাইনমেন্ট
x //= 2  # x = x // 2 = 3.0 // 2
print(f"x //= 2 -> {x}")  # x = 1.0

# ভাগশেষ ও অ্যাসাইনমেন্ট
x %= 2  # x = x % 2 = 1.0 % 2
print(f"x %= 2 -> {x}")  # x = 1.0

# পাওয়ার ও অ্যাসাইনমেন্ট
x = 2
x **= 3  # x = x ** 3 = 2 ** 3
print(f"x **= 3 -> {x}")  # x = 8
```

১৯.৩.৩ Chain Assignment (শৃঙ্খল অ্যাসাইনমেন্ট)

```python
# একাধিক ভেরিয়েবলে একই মান
x = y = z = 10
print(f"x = {x}, y = {y}, z = {z}")  # x = 10, y = 10, z = 10

# একাধিক ভেরিয়েবলে বিভিন্ন মান
a, b, c = 5, 10, 15
print(f"a = {a}, b = {b}, c = {c}")  # a = 5, b = 10, c = 15

# Swap (বিনিময়)
a, b = b, a
print(f"a = {a}, b = {b}")  # a = 10, b = 5
```

---

১৯.4 Comparison Operators (তুলনামূলক অপারেটর)

১৯.৪.১ Comparison Operators-এর তালিকা

অপারেটর নাম উদাহরণ ফলাফল
== সমান (Equal) 5 == 3 False
!= অসমান (Not Equal) 5 != 3 True
> বড় (Greater Than) 5 > 3 True
< ছোট (Less Than) 5 < 3 False
>= বড় বা সমান (Greater Than or Equal) 5 >= 3 True
<= ছোট বা সমান (Less Than or Equal) 5 <= 3 False

১৯.৪.২ Comparison Operators-এর উদাহরণ

```python
a = 10
b = 3
c = 10

# সমান (Equal)
print(f"{a} == {b} -> {a == b}")  # 10 == 3 -> False
print(f"{a} == {c} -> {a == c}")  # 10 == 10 -> True

# অসমান (Not Equal)
print(f"{a} != {b} -> {a != b}")  # 10 != 3 -> True
print(f"{a} != {c} -> {a != c}")  # 10 != 10 -> False

# বড় (Greater Than)
print(f"{a} > {b} -> {a > b}")    # 10 > 3 -> True
print(f"{b} > {a} -> {b > a}")    # 3 > 10 -> False

# ছোট (Less Than)
print(f"{a} < {b} -> {a < b}")    # 10 < 3 -> False
print(f"{b} < {a} -> {b < a}")    # 3 < 10 -> True

# বড় বা সমান (Greater Than or Equal)
print(f"{a} >= {b} -> {a >= b}")  # 10 >= 3 -> True
print(f"{a} >= {c} -> {a >= c}")  # 10 >= 10 -> True

# ছোট বা সমান (Less Than or Equal)
print(f"{a} <= {b} -> {a <= b}")  # 10 <= 3 -> False
print(f"{a} <= {c} -> {a <= c}")  # 10 <= 10 -> True
```

১৯.৪.৩ বিভিন্ন ডেটা টাইপে Comparison Operators

```python
# int তুলনা
print(5 > 3)    # True
print(5 < 3)    # False
print(5 == 5)   # True

# float তুলনা
print(3.14 > 2.5)   # True
print(3.14 == 3.14) # True

# str তুলনা (lexicographic - dictionary order)
print("apple" > "banana")   # False (a < b)
print("apple" < "banana")   # True
print("apple" == "apple")   # True
print("apple" != "orange")  # True

# list তুলনা (lexicographic)
print([1, 2] < [1, 3])      # True (2 < 3)
print([1, 2] < [2, 1])      # True (1 < 2)
print([1, 2] == [1, 2])     # True

# bool তুলনা (True = 1, False = 0)
print(True == 1)    # True
print(False == 0)   # True
print(True > False) # True

# ❌ বিভিন্ন টাইপ তুলনা (Error)
# print(5 > "3")    # TypeError: '>' not supported between instances of 'int' and 'str'
```

---

১৯.5 Logical Operators (লজিকাল অপারেটর)

১৯.৫.১ Logical Operators-এর তালিকা

অপারেটর নাম উদাহরণ ফলাফল
and এবং (AND) True and False False
or অথবা (OR) True or False True
not না (NOT) not True False

১৯.৫.২ Logical Operators-এর সত্যক সারণী (Truth Table)

a b a and b a or b not a
True True True True False
True False False True False
False True False True True
False False False False True

১৯.৫.৩ Logical Operators-এর উদাহরণ

```python
# and (দুটি শর্তই সত্য হতে হবে)
x = 5
y = 10
z = 15

print(f"(x < y) and (y < z) -> {(x < y) and (y < z)}")  # True and True -> True
print(f"(x > y) and (y < z) -> {(x > y) and (y < z)}")  # False and True -> False
print(f"(x > y) and (y > z) -> {(x > y) and (y > z)}")  # False and False -> False

# or (অন্তত একটি শর্ত সত্য)
print(f"(x > y) or (y < z) -> {(x > y) or (y < z)}")    # False or True -> True
print(f"(x > y) or (y > z) -> {(x > y) or (y > z)}")    # False or False -> False

# not (শর্তের উল্টো)
print(f"not (x < y) -> {not (x < y)}")  # not True -> False
print(f"not (x > y) -> {not (x > y)}")  # not False -> True
```

১৯.৫.৪ Short-Circuit Evaluation

```python
# and - প্রথম শর্ত False হলে দ্বিতীয়টি চেক করে না
def false_func():
    print("False function called")
    return False

def true_func():
    print("True function called")
    return True

# এবং: প্রথম শর্ত False, তাই দ্বিতীয়টি চেক করে না
print(false_func() and true_func())  # False function called, False

# অথবা: প্রথম শর্ত True, তাই দ্বিতীয়টি চেক করে না
print(true_func() or false_func())   # True function called, True

# অথবা: প্রথম শর্ত False, তাই দ্বিতীয়টি চেক করে
print(false_func() or true_func())   # False function called, True function called, True
```

১৯.৫.৫ Non-Boolean Logical Operators

```python
# এবং: প্রথম False হলে প্রথমটি রিটার্ন করে, নাহলে দ্বিতীয়টি
print(0 and 5)      # 0 (Falsy)
print(5 and 0)      # 0 (Falsy)
print(5 and 3)      # 3 (Truthy)

# অথবা: প্রথম True হলে প্রথমটি রিটার্ন করে, নাহলে দ্বিতীয়টি
print(0 or 5)       # 5 (Truthy)
print(5 or 0)       # 5 (Truthy)
print(0 or 0)       # 0 (Falsy)

# না: Truthy → False, Falsy → True
print(not 5)        # False
print(not 0)        # True
print(not "Hello")  # False
print(not "")       # True
```

---

১৯.6 Identity Operators (আইডেন্টিটি অপারেটর)

১৯.৬.১ Identity Operators-এর তালিকা

অপারেটর নাম উদাহরণ ফলাফল
is একই (Same Object) x is y True/False
is not একই নয় (Not Same Object) x is not y True/False

১৯.৬.২ Identity Operators-এর উদাহরণ

```python
# is - একই অবজেক্ট কিনা চেক করে
x = [1, 2, 3]
y = [1, 2, 3]
z = x

print(f"x is y -> {x is y}")      # False (ভিন্ন অবজেক্ট)
print(f"x is z -> {x is z}")      # True (একই অবজেক্ট)
print(f"y is z -> {y is z}")      # False (ভিন্ন অবজেক্ট)

# is not
print(f"x is not y -> {x is not y}")  # True
print(f"x is not z -> {x is not z}")  # False

# Immutable objects (int, str)
a = 5
b = 5
print(f"a is b -> {a is b}")      # True (Python caches small integers)
print(f"id(a) == id(b) -> {id(a) == id(b)}")  # True

# Strings
s1 = "hello"
s2 = "hello"
print(f"s1 is s2 -> {s1 is s2}")  # True (Python caches strings)

# Large integers (not cached)
a = 1000
b = 1000
print(f"a is b -> {a is b}")      # False (ভিন্ন অবজেক্ট)

# == vs is
x = [1, 2, 3]
y = [1, 2, 3]
print(f"x == y -> {x == y}")      # True (মান সমান)
print(f"x is y -> {x is y}")      # False (ভিন্ন অবজেক্ট)
```

১৯.৬.৩ id() ফাংশন

```python
x = [1, 2, 3]
y = [1, 2, 3]
z = x

print(f"id(x): {id(x)}")  # 140123456789
print(f"id(y): {id(y)}")  # 140123456790 (ভিন্ন)
print(f"id(z): {id(z)}")  # 140123456789 (একই)

# is অপারেটর id তুলনা করে
print(f"id(x) == id(z) -> {id(x) == id(z)}")  # True
print(f"id(x) == id(y) -> {id(x) == id(y)}")  # False
```

---

১৯.7 Membership Operators (সদস্যতা অপারেটর)

১৯.৭.১ Membership Operators-এর তালিকা

অপারেটর নাম উদাহরণ ফলাফল
in মধ্যে (Contains) x in list True/False
not in মধ্যে নয় (Not Contains) x not in list True/False

১৯.৭.২ Membership Operators-এর উদাহরণ

```python
# list-এ সদস্যতা
fruits = ["apple", "banana", "cherry"]
print(f"apple in fruits -> {'apple' in fruits}")    # True
print(f"grape in fruits -> {'grape' in fruits}")    # False
print(f"grape not in fruits -> {'grape' not in fruits}")  # True

# string-এ সদস্যতা
text = "Hello World"
print(f"'Hello' in text -> {'Hello' in text}")      # True
print(f"'Python' in text -> {'Python' in text}")    # False

# tuple-এ সদস্যতা
numbers = (1, 2, 3, 4, 5)
print(f"3 in numbers -> {3 in numbers}")            # True
print(f"6 in numbers -> {6 in numbers}")            # False

# set-এ সদস্যতা
colors = {"red", "green", "blue"}
print(f"red in colors -> {'red' in colors}")        # True
print(f"yellow in colors -> {'yellow' in colors}")  # False

# dict-এ সদস্যতা (শুধু কী চেক করে)
student = {"name": "John", "age": 25}
print(f"'name' in student -> {'name' in student}")      # True
print(f"'John' in student -> {'John' in student}")      # False (ভ্যালু চেক করে না)
print(f"'name' not in student -> {'name' not in student}")  # False
```

১৯.৭.৩ Membership Operators-এর ব্যবহারিক উদাহরণ

```python
# ইউজার ইনপুট ভ্যালিডেশন
valid_colors = ["red", "green", "blue", "yellow"]
user_input = input("Enter a color: ")

if user_input.lower() in valid_colors:
    print(f"{user_input} is a valid color!")
else:
    print(f"{user_input} is not a valid color!")

# ডুপ্লিকেট চেক
numbers = [1, 2, 3, 4, 5, 1, 2]
unique_numbers = []
for num in numbers:
    if num not in unique_numbers:
        unique_numbers.append(num)
print(unique_numbers)  # [1, 2, 3, 4, 5]
```

---

১৯.8 Bitwise Operators (বিটওয়াইজ অপারেটর)

১৯.৮.১ Bitwise Operators-এর তালিকা

অপারেটর নাম উদাহরণ ফলাফল
& AND 5 & 3 1
\| OR 5 \| 3 7
^ XOR 5 ^ 3 6
~ NOT ~5 -6
<< Left Shift 5 << 1 10
>> Right Shift 5 >> 1 2

১৯.৮.২ Bitwise Operators-এর উদাহরণ

```python
# বিটওয়াইজ AND (&)
# 5 = 0101, 3 = 0011
# 0101 & 0011 = 0001 = 1
print(f"5 & 3 = {5 & 3}")  # 1

# বিটওয়াইজ OR (|)
# 5 = 0101, 3 = 0011
# 0101 | 0011 = 0111 = 7
print(f"5 | 3 = {5 | 3}")  # 7

# বিটওয়াইজ XOR (^)
# 5 = 0101, 3 = 0011
# 0101 ^ 0011 = 0110 = 6
print(f"5 ^ 3 = {5 ^ 3}")  # 6

# বিটওয়াইজ NOT (~)
# ~5 = -6 (Two's complement)
print(f"~5 = {~5}")  # -6

# Left Shift (<<)
# 5 = 0101, 5 << 1 = 1010 = 10
print(f"5 << 1 = {5 << 1}")  # 10
print(f"5 << 2 = {5 << 2}")  # 20

# Right Shift (>>)
# 5 = 0101, 5 >> 1 = 0010 = 2
print(f"5 >> 1 = {5 >> 1}")  # 2
print(f"5 >> 2 = {5 >> 2}")  # 1
```

১৯.৮.৩ Bitwise Operators-এর ব্যবহার

```python
# প্যারিটি চেক (বিটওয়াইজ AND)
def is_odd(n):
    return n & 1 == 1

print(f"5 is odd: {is_odd(5)}")  # True
print(f"4 is odd: {is_odd(4)}")  # False

# পাওয়ার অফ ২ চেক
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0

print(f"8 is power of 2: {is_power_of_two(8)}")    # True
print(f"10 is power of 2: {is_power_of_two(10)}")  # False

# ফ্ল্যাগ চেক
READ = 1      # 001
WRITE = 2     # 010
EXECUTE = 4   # 100

permissions = READ | WRITE  # 011
print(f"Has READ: {permissions & READ}")      # 1 (True)
print(f"Has EXECUTE: {permissions & EXECUTE}")  # 0 (False)
```

---

১৯.9 Operator Precedence (অপারেটর অগ্রাধিকার)

১৯.৯.১ Operator Precedence কী?

Operator Precedence (অপারেটর অগ্রাধিকার) হলো একটি নিয়ম যা বলে—একটি এক্সপ্রেশনে কোন অপারেটর আগে কাজ করবে। কিছু অপারেটর অন্যদের চেয়ে বেশি অগ্রাধিকার পায়।

১৯.৯.২ Operator Precedence টেবিল (উচ্চ থেকে নিচ)

অগ্রাধিকার অপারেটর বিবরণ
১ () Parentheses (বন্ধনী)
২ ** Exponentiation (পাওয়ার)
৩ +x, -x, ~x Unary (একক)
৪ *, /, //, % Multiplication, Division
৫ +, - Addition, Subtraction
৬ <<, >> Bitwise Shift
৭ & Bitwise AND
৮ ^ Bitwise XOR
৯ \| Bitwise OR
১০ ==, !=, >, <, >=, <= Comparisons
১১ is, is not Identity
১২ in, not in Membership
১৩ not Logical NOT
১৪ and Logical AND
১৫ or Logical OR

১৯.৯.৩ Operator Precedence-এর উদাহরণ

```python
# Parentheses প্রথমে কাজ করে
print(5 + 3 * 2)        # 11 (3*2 = 6, 5+6 = 11)
print((5 + 3) * 2)      # 16 (5+3 = 8, 8*2 = 16)

# ** এর অগ্রাধিকার
print(2 ** 3 ** 2)      # 512 (3**2 = 9, 2**9 = 512) Right to Left
print((2 ** 3) ** 2)    # 64 (2**3 = 8, 8**2 = 64)

# * এবং / সমান অগ্রাধিকার (Left to Right)
print(10 / 2 * 3)       # 15.0 (10/2 = 5, 5*3 = 15)

# + এবং - সমান অগ্রাধিকার (Left to Right)
print(10 - 5 + 3)       # 8 (10-5 = 5, 5+3 = 8)

# Comparison অপারেটর (Low precedence)
print(5 > 3 and 3 < 4)  # True (5>3 = True, 3<4 = True, True and True = True)
print(5 > 3 and 3 > 4)  # False (5>3 = True, 3>4 = False, True and False = False)

# Logical Operators (Low precedence)
print(True or False and False)  # True (and first: False and False = False, True or False = True)
print((True or False) and False)  # False (or first: True or False = True, True and False = False)
```

---

১৯.10 Operators-এর ব্যবহারিক উদাহরণ

১৯.১০.১ গ্রেড ক্যালকুলেটর

```python
def calculate_grade(score):
    if score >= 90:
        return "A"
    elif score >= 80:
        return "B"
    elif score >= 70:
        return "C"
    elif score >= 60:
        return "D"
    else:
        return "F"

# টেস্ট
scores = [95, 85, 75, 65, 55]
for score in scores:
    grade = calculate_grade(score)
    print(f"Score: {score}, Grade: {grade}")
```

১৯.১০.২ লগইন চেকার

```python
def check_login(username, password):
    # ডেটাবেস থেকে ইউজার চেক (সিমুলেশন)
    users = {
        "admin": "admin123",
        "user": "user123",
        "guest": "guest"
    }
    
    # ইউজার আছে কিনা এবং পাসওয়ার্ড মিলছে কিনা চেক
    if username in users and users[username] == password:
        return True
    else:
        return False

# টেস্ট
print(check_login("admin", "admin123"))  # True
print(check_login("admin", "wrong"))     # False
print(check_login("unknown", "pass"))    # False
```

১৯.১০.৩ বয়স যাচাই

```python
def validate_age(age):
    return 0 <= age <= 150

def get_age_category(age):
    if age < 0 or age > 150:
        return "Invalid"
    elif age < 13:
        return "Child"
    elif age < 18:
        return "Teenager"
    elif age < 60:
        return "Adult"
    else:
        return "Senior"

# টেস্ট
ages = [-5, 10, 16, 25, 65, 200]
for age in ages:
    if validate_age(age):
        category = get_age_category(age)
        print(f"Age: {age}, Category: {category}")
    else:
        print(f"Age: {age}, Category: Invalid")
```

---

───────────

📝 সারাংশ (Summary)

· Operators হলো চিহ্ন বা কীওয়ার্ড যা মানের উপর অপারেশন করে
· Arithmetic Operators: +, -, *, /, //, %, **
· Assignment Operators: =, +=, -=, *=, /=, //=, %=, **=
· Comparison Operators: ==, !=, >, <, >=, <=
· Logical Operators: and, or, not
· Identity Operators: is, is not
· Membership Operators: in, not in
· Bitwise Operators: &, |, ^, ~, <<, >>
· Operator Precedence: কোন অপারেটর আগে কাজ করে তা নির্ধারণ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
= এবং == গুলিয়ে ফেলা = অ্যাসাইনমেন্ট, == তুলনা
and এবং or এর অগ্রাধিকার and এর অগ্রাধিকার বেশি
is এবং == গুলিয়ে ফেলা is অবজেক্ট তুলনা, == মান তুলনা
ভুল অগ্রাধিকার Parentheses ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Parentheses ব্যবহার করুন: স্পষ্টতার জন্য parentheses ব্যবহার করুন।

```python
# ❌ অস্পষ্ট
result = a + b * c - d / e

# ✅ স্পষ্ট
result = a + (b * c) - (d / e)
```

২. in ব্যবহার করুন: লুপের পরিবর্তে in ব্যবহার করুন।

```python
# ❌ ধীর
found = False
for item in list:
    if item == target:
        found = True

# ✅ দ্রুত
found = target in list
```

৩. is ব্যবহার করুন: None তুলনার জন্য is ব্যবহার করুন।

```python
# ❌ ভুল
if x == None:

# ✅ সঠিক
if x is None:
```

---

🏋️ ব্যায়াম (Exercises)

১. দুটি সংখ্যার যোগ, বিয়োগ, গুণ, ভাগ করুন।

২. একটি সংখ্যা জোড় নাকি বিজোড় তা চেক করুন।

৩. একটি সংখ্যা ০-এর চেয়ে বড় এবং ১০০-এর চেয়ে ছোট কিনা চেক করুন।

৪. একটি লিস্টে একটি আইটেম আছে কিনা চেক করুন।

৫. দুটি ভেরিয়েবল একই অবজেক্ট কিনা চেক করুন।

৬. Logical Operators ব্যবহার করে তিনটি শর্ত চেক করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: অপারেটর ডেমো

```python
# Operator Demo
print("=" * 60)
print("PYTHON OPERATORS DEMO")
print("=" * 60)

print("\n1. Arithmetic Operators:")
a = 10
b = 3
print(f"a = {a}, b = {b}")
print(f"a + b = {a + b}")
print(f"a - b = {a - b}")
print(f"a * b = {a * b}")
print(f"a / b = {a / b}")
print(f"a // b = {a // b}")
print(f"a % b = {a % b}")
print(f"a ** b = {a ** b}")

print("\n2. Comparison Operators:")
print(f"a == b: {a == b}")
print(f"a != b: {a != b}")
print(f"a > b: {a > b}")
print(f"a < b: {a < b}")
print(f"a >= b: {a >= b}")
print(f"a <= b: {a <= b}")

print("\n3. Logical Operators:")
x = True
y = False
print(f"x = {x}, y = {y}")
print(f"x and y: {x and y}")
print(f"x or y: {x or y}")
print(f"not x: {not x}")

print("\n4. Identity Operators:")
list1 = [1, 2, 3]
list2 = [1, 2, 3]
list3 = list1
print(f"list1 is list2: {list1 is list2}")
print(f"list1 is list3: {list1 is list3}")
print(f"list1 == list2: {list1 == list2}")

print("\n5. Membership Operators:")
fruits = ["apple", "banana", "cherry"]
print(f"'apple' in fruits: {'apple' in fruits}")
print(f"'grape' in fruits: {'grape' in fruits}")

print("\n" + "=" * 60)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Operators:

Skillion একটি Django প্রকল্প। Django-তে Operators ব্যবহার করা হয়:

১. Query Filtering:

```python
# views.py
def filter_courses(request):
    # Comparison operators
    cheap_courses = Course.objects.filter(price__lt=50)
    expensive_courses = Course.objects.filter(price__gte=100)
    
    # Logical operators (Django Q objects)
    from django.db.models import Q
    filtered = Course.objects.filter(Q(price__lt=50) | Q(is_featured=True))
    
    # Membership operators
    categories = ['programming', 'web', 'data']
    category_courses = Course.objects.filter(category__in=categories)
    
    return render(request, 'courses/filtered.html', {'courses': filtered})
```

২. Template-এ Operators:

```html
<!-- template.html -->
{% if user.is_authenticated and user.is_staff %}
    <a href="{% url 'admin:index' %}">Admin</a>
{% endif %}

{% if course.price < 50 %}
    <span class="badge">Cheap</span>
{% elif course.price < 100 %}
    <span class="badge">Medium</span>
{% else %}
    <span class="badge">Premium</span>
{% endif %}
```

৩. Model-এ Operators:

```python
# models.py
class Course(models.Model):
    price = models.DecimalField(max_digits=10, decimal_places=2)
    discount = models.IntegerField(default=0)
    
    def get_discounted_price(self):
        if self.discount > 0 and self.discount <= 100:
            return self.price * (1 - self.discount / 100)
        return self.price
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Arithmetic Operators কী?

উত্তর: Arithmetic Operators গাণিতিক অপারেশন করে। যেমন: + (যোগ), - (বিয়োগ), * (গুণ), / (ভাগ), // (পূর্ণ ভাগ), % (ভাগশেষ), ** (পাওয়ার)।

---

প্রশ্ন ২: == এবং is-এর মধ্যে পার্থক্য কী?

উত্তর: == মান (Value) তুলনা করে, is অবজেক্ট (Identity) তুলনা করে। == সমান কিনা চেক করে, is একই অবজেক্ট কিনা চেক করে।

---

প্রশ্ন ৩: and এবং or-এর মধ্যে পার্থক্য কী?

উত্তর: and দুটি শর্তই সত্য হলে True রিটার্ন করে, or অন্তত একটি শর্ত সত্য হলে True রিটার্ন করে।

---

প্রশ্ন ৪: in অপারেটর কী করে?

উত্তর: in অপারেটর একটি আইটেম একটি সিকোয়েন্সে (list, tuple, string, dict) আছে কিনা চেক করে। not in উল্টো চেক করে।

---

প্রশ্ন ৫: Operator Precedence কী?

উত্তর: Operator Precedence একটি নিয়ম যা বলে—একটি এক্সপ্রেশনে কোন অপারেটর আগে কাজ করবে। যেমন: * আগে, তারপর +। Parentheses সবচেয়ে বেশি অগ্রাধিকার পায়।

---

প্রশ্ন ৬: Bitwise Operators কী?

উত্তর: Bitwise Operators বিট লেভেলে অপারেশন করে। যেমন: & (AND), | (OR), ^ (XOR), ~ (NOT), << (Left Shift), >> (Right Shift)।

---

প্রশ্ন ৭: Short-Circuit Evaluation কী?

উত্তর: Short-Circuit Evaluation হলো যখন অপারেটর ফলাফল নিশ্চিত হলে বাকি অংশ চেক না করা। যেমন: False and something → something চেক করে না। True or something → something চেক করে না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 19 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই