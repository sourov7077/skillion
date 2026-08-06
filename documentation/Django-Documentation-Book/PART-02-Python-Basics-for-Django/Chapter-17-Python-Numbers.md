অধ্যায় ১৭: Python Numbers

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Python String সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Numbers (সংখ্যা) সম্পর্কে জানবো। Number হলো Python-এর সবচেয়ে মৌলিক এবং গুরুত্বপূর্ণ ডেটা টাইপগুলোর একটি। Django-তে Number ব্যাপকভাবে ব্যবহৃত হয়—মডেল ফিল্ড, ক্যালকুলেশন, কাউন্ট, প্রাইস—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Numbers সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Number কী এবং কেন এটি দরকার
• Integer (int) - পূর্ণসংখ্যা
• Float (float) - দশমিক সংখ্যা
• Complex (complex) - জটিল সংখ্যা
• Number অপারেশনসমূহ
• Number মেথডসমূহ
• Math মডিউল
• Random মডিউল
• Decimal - নির্ভুল দশমিক
• Fraction - ভগ্নাংশ
• Number কনভার্সন
• Number-এর ব্যবহারিক উদাহরণ
• Number-এর সুবিধা ও অসুবিধা

───────────

১৭.১ Number কী?

১৭.১.১ Number-এর সংজ্ঞা

Number (সংখ্যা) হলো Python-এর একটি ডেটা টাইপ যা গাণিতিক মান (Mathematical Value) সংরক্ষণ করে। Python-এ তিন ধরনের Number আছে:

· int (Integer) - পূর্ণসংখ্যা
· float (Floating-Point) - দশমিক সংখ্যা
· complex (Complex Number) - জটিল সংখ্যা

সহজ ভাষায়: Number হলো গণিতের সংখ্যা যা আপনি যোগ, বিয়োগ, গুণ, ভাগ করতে পারেন।

১৭.১.২ Number-এর সাদৃশ্য (Analogy)

Number বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি ক্যালকুলেটর আছে। আপনি এতে বিভিন্ন সংখ্যা টাইপ করে যোগ, বিয়োগ, গুণ, ভাগ করতে পারেন। Number ঠিক তেমনই—এটি গাণিতিক হিসাব করার জন্য ব্যবহৃত হয়।

১৭.১.৩ Number-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Immutable অপরিবর্তনীয় — একবার তৈরি করলে পরিবর্তন করা যায় না
Mathematical গাণিতিক অপারেশন করা যায়
Comparable তুলনা করা যায় (>, <, ==, !=)
Hashable Dictionary-এর কী হিসেবে ব্যবহার করা যায়

---

১৭.২ Integer (int)

১৭.২.১ Integer কী?

Integer বা int হলো পূর্ণসংখ্যা (Whole Number) — ধনাত্মক, ঋণাত্মক, বা শূন্য, কিন্তু দশমিক ছাড়া।

```python
# Integer উদাহরণ
positive = 25
negative = -10
zero = 0
large = 1000000
very_large = 10**100  # Python-এ সীমাহীন আকার

print(type(positive))  # <class 'int'>
print(type(negative))  # <class 'int'>
print(type(zero))      # <class 'int'>
```

১৭.২.২ Integer-এর সীমা

Python-এ Integer-এর কোনো সীমা নেই। এটি যত বড় প্রয়োজন তত বড় হতে পারে (মেমোরি থাকা পর্যন্ত)।

```python
# Python-এ Integer-এর সীমা নেই
huge = 10 ** 1000  # ১ এর পর ১০০০টি শূন্য
print(huge)  # প্রিন্ট হবে (যদিও খুব বড়)

# অন্যান্য ভাষায় সীমা থাকে
# C: -2,147,483,648 থেকে 2,147,483,647
# Java: -9,223,372,036,854,775,808 থেকে 9,223,372,036,854,775,807
```

১৭.২.৩ বিভিন্ন সংখ্যা পদ্ধতিতে Integer

```python
# ডেসিমেল (Decimal) - ১০ ভিত্তি
decimal = 25
print(decimal)  # 25

# বাইনারি (Binary) - ২ ভিত্তি (0b দিয়ে শুরু)
binary = 0b11001  # ২৫
print(binary)  # 25

# অক্টাল (Octal) - ৮ ভিত্তি (0o দিয়ে শুরু)
octal = 0o31  # ২৫
print(octal)  # 25

# হেক্সাডেসিমেল (Hexadecimal) - ১৬ ভিত্তি (0x দিয়ে শুরু)
hexadecimal = 0x19  # ২৫
print(hexadecimal)  # 25

# বাইনারি, অক্টাল, হেক্সাডেসিমেলে কনভার্ট
num = 25
print(bin(num))   # 0b11001
print(oct(num))   # 0o31
print(hex(num))   # 0x19
```

১৭.২.৪ Integer অপারেশন

```python
a = 10
b = 3

# যোগ (Addition)
print(a + b)  # 13

# বিয়োগ (Subtraction)
print(a - b)  # 7

# গুণ (Multiplication)
print(a * b)  # 30

# ভাগ (Division) - float রিটার্ন করে
print(a / b)  # 3.3333333333333335

# পূর্ণ ভাগ (Floor Division) - int রিটার্ন করে
print(a // b)  # 3

# ভাগশেষ (Modulus)
print(a % b)  # 1

# পাওয়ার (Exponentiation)
print(a ** b)  # 1000

# ABS (Absolute Value)
print(abs(-25))  # 25

# POW (Power)
print(pow(2, 3))  # 8

# DIVMOD (Quotient and Remainder)
quotient, remainder = divmod(10, 3)
print(quotient)   # 3
print(remainder)  # 1
```

---

১৭.৩ Float (float)

১৭.৩.১ Float কী?

Float বা Floating-Point Number হলো দশমিক সংখ্যা (Decimal Number)।

```python
# Float উদাহরণ
positive = 3.14
negative = -2.5
zero = 0.0
scientific = 1.5e3  # ১.৫ × ১০³ = ১৫০০
large = 1.5e-3  # ১.৫ × ১০⁻³ = ০.০০১৫

print(type(positive))  # <class 'float'>
print(type(negative))  # <class 'float'>
print(type(zero))      # <class 'float'>
print(scientific)      # 1500.0
print(large)           # 0.0015
```

১৭.৩.২ Float-এর সীমা

Float-এর সীমা রয়েছে। এটি IEEE 754 স্ট্যান্ডার্ড অনুসরণ করে।

```python
import sys

# Float-এর সর্বোচ্চ মান
print(sys.float_info.max)  # 1.7976931348623157e+308

# Float-এর সর্বনিম্ন মান
print(sys.float_info.min)  # 2.2250738585072014e-308

# Float-এর নির্ভুলতা
print(sys.float_info.epsilon)  # 2.220446049250313e-16
```

১৭.৩.৩ Float-এর নির্ভুলতা সমস্যা

Float-এর নির্ভুলতা সীমিত। কিছু সংখ্যা সঠিকভাবে উপস্থাপন করা যায় না।

```python
# Float নির্ভুলতা সমস্যা
print(0.1 + 0.2)  # 0.30000000000000004 (০.৩ নয়!)

# কেন?
# ০.১ বাইনারিতে অসীম পুনরাবৃত্তি হয়

# সমাধান: Decimal ব্যবহার
from decimal import Decimal
print(Decimal('0.1') + Decimal('0.2'))  # 0.3
```

১৭.৩.৪ Float অপারেশন

```python
a = 5.5
b = 2.0

# যোগ
print(a + b)  # 7.5

# বিয়োগ
print(a - b)  # 3.5

# গুণ
print(a * b)  # 11.0

# ভাগ
print(a / b)  # 2.75

# পূর্ণ ভাগ (Floor Division)
print(a // b)  # 2.0

# ভাগশেষ
print(a % b)  # 1.5

# পাওয়ার
print(a ** b)  # 30.25

# রাউন্ড (Round)
print(round(3.14159, 2))  # 3.14
print(round(3.14159))     # 3

# ISFINITE, ISINF, ISNAN
import math
print(math.isfinite(5.0))   # True
print(math.isinf(float('inf')))  # True
print(math.isnan(float('nan')))  # True
```

---

১৭.4 Complex (complex)

১৭.৪.১ Complex কী?

Complex বা জটিল সংখ্যা হলো বাস্তব অংশ (Real) এবং কাল্পনিক অংশ (Imaginary) নিয়ে গঠিত সংখ্যা।

```python
# Complex উদাহরণ
z1 = 3 + 4j
z2 = complex(2, 3)  # 2 + 3j

print(type(z1))  # <class 'complex'>
print(type(z2))  # <class 'complex'>

# বাস্তব ও কাল্পনিক অংশ
print(z1.real)  # 3.0
print(z1.imag)  # 4.0

# Conjugate (কাল্পনিক অংশের চিহ্ন পরিবর্তন)
print(z1.conjugate())  # (3-4j)
```

১৭.৪.২ Complex অপারেশন

```python
z1 = 3 + 4j
z2 = 2 - 1j

# যোগ
print(z1 + z2)  # (5+3j)

# বিয়োগ
print(z1 - z2)  # (1+5j)

# গুণ
print(z1 * z2)  # (10+5j)

# ভাগ
print(z1 / z2)  # (0.4+2.2j)

# ABS (মডুলাস)
print(abs(z1))  # 5.0 (√(3² + 4²))

# Phase (কোণ)
import cmath
print(cmath.phase(z1))  # 0.9272952180016122

# Polar coordinates
print(cmath.polar(z1))  # (5.0, 0.9272952180016122)
```

---

১৭.5 Number অপারেশনসমূহ

১৭.৫.১ গাণিতিক অপারেটর

অপারেটর নাম উদাহরণ ফলাফল
+ যোগ 5 + 3 8
- বিয়োগ 5 - 3 2
* গুণ 5 * 3 15
/ ভাগ 5 / 2 2.5
// পূর্ণ ভাগ 5 // 2 2
% ভাগশেষ 5 % 2 1
** পাওয়ার 5 ** 2 25
- নেগেটিভ -5 -5
+ পজিটিভ +5 5

১৭.৫.২ তুলনামূলক অপারেটর

অপারেটর নাম উদাহরণ ফলাফল
== সমান 5 == 3 False
!= অসমান 5 != 3 True
> বড় 5 > 3 True
< ছোট 5 < 3 False
>= বড় বা সমান 5 >= 3 True
<= ছোট বা সমান 5 <= 3 False

১৭.৫.৩ অ্যাসাইনমেন্ট অপারেটর

অপারেটর উদাহরণ সমতুল্য
= x = 5 x = 5
+= x += 3 x = x + 3
-= x -= 3 x = x - 3
*= x *= 3 x = x * 3
/= x /= 3 x = x / 3
//= x //= 3 x = x // 3
%= x %= 3 x = x % 3
**= x **= 3 x = x ** 3

```python
x = 10
x += 5  # x = 15
x -= 3  # x = 12
x *= 2  # x = 24
x /= 4  # x = 6.0
x //= 2 # x = 3.0
x %= 2  # x = 1.0
x **= 3 # x = 1.0
```

---

১৭.6 Math মডিউল

১৭.৬.১ Math মডিউল কী?

math মডিউল Python-এর একটি স্ট্যান্ডার্ড মডিউল যা গাণিতিক ফাংশন এবং কনস্ট্যান্ট সরবরাহ করে।

১৭.৬.২ Math কনস্ট্যান্ট

```python
import math

# π (Pi)
print(math.pi)  # 3.141592653589793

# e (Euler's Number)
print(math.e)   # 2.718281828459045

# τ (Tau) - 2π
print(math.tau)  # 6.283185307179586

# ∞ (Infinity)
print(math.inf)  # inf

# NaN (Not a Number)
print(math.nan)  # nan
```

১৭.৬.৩ Math ফাংশন

```python
import math

# বেসিক ফাংশন
print(math.sqrt(25))      # 5.0 (বর্গমূল)
print(math.pow(2, 3))     # 8.0 (পাওয়ার)
print(math.factorial(5))  # 120 (ফ্যাক্টরিয়াল)

# ত্রিকোণমিতি (Trigonometry)
print(math.sin(math.pi/2))  # 1.0
print(math.cos(math.pi))    # -1.0
print(math.tan(math.pi/4))  # 0.9999999999999999

# লগারিদম (Logarithm)
print(math.log(100))        # 4.605170185988091 (প্রাকৃতিক লগ)
print(math.log(100, 10))    # 2.0 (বেস ১০)
print(math.log10(100))      # 2.0

# রাউন্ডিং
print(math.ceil(3.14))      # 4 (উপরের দিকে)
print(math.floor(3.14))     # 3 (নিচের দিকে)
print(math.trunc(3.14))     # 3 (পূর্ণ অংশ)
print(math.modf(3.14))      # (0.14000000000000012, 3.0)

# সর্বোচ্চ/সর্বনিম্ন
print(math.max(5, 10, 3))   # 10
print(math.min(5, 10, 3))   # 3

# ABS
print(math.fabs(-25))       # 25.0

# GCD (Greatest Common Divisor)
print(math.gcd(12, 18))     # 6

# LCM (Least Common Multiple) - Python 3.9+
print(math.lcm(12, 18))     # 36

# সম্মুখ/পিছন দিকে
print(math.degrees(math.pi))  # 180.0 (রেডিয়ান থেকে ডিগ্রি)
print(math.radians(180))      # 3.141592653589793 (ডিগ্রি থেকে রেডিয়ান)
```

১৭.৬.৪ Math ফাংশনের তালিকা

ফাংশন বিবরণ উদাহরণ
math.sqrt(x) বর্গমূল math.sqrt(25) → 5.0
math.pow(x, y) x-এর y ঘাত math.pow(2, 3) → 8.0
math.factorial(x) ফ্যাক্টরিয়াল math.factorial(5) → 120
math.sin(x) সাইন math.sin(math.pi/2) → 1.0
math.cos(x) কোসাইন math.cos(math.pi) → -1.0
math.tan(x) ট্যানজেন্ট math.tan(math.pi/4) → 1.0
math.log(x) প্রাকৃতিক লগ math.log(100) → 4.605
math.log10(x) বেস ১০ লগ math.log10(100) → 2.0
math.ceil(x) উপর দিকে রাউন্ড math.ceil(3.14) → 4
math.floor(x) নিচ দিকে রাউন্ড math.floor(3.14) → 3
math.trunc(x) পূর্ণ অংশ math.trunc(3.14) → 3
math.modf(x) ভগ্নাংশ ও পূর্ণাংশ math.modf(3.14) → (0.14, 3.0)
math.gcd(a, b) গসাগু math.gcd(12, 18) → 6
math.lcm(a, b) লসাগু math.lcm(12, 18) → 36
math.degrees(x) রেডিয়ান→ডিগ্রি math.degrees(math.pi) → 180.0
math.radians(x) ডিগ্রি→রেডিয়ান math.radians(180) → π
math.isclose(a, b) কাছাকাছি কিনা math.isclose(0.1+0.2, 0.3) → True

---

১৭.7 Random মডিউল

১৭.৭.১ Random মডিউল কী?

random মডিউল র্যান্ডম (Random) সংখ্যা এবং আইটেম তৈরি করতে ব্যবহৃত হয়।

১৭.৭.২ Random ফাংশন

```python
import random

# র্যান্ডম ফ্লোট (0.0 থেকে 1.0)
print(random.random())  # 0.123456789

# র্যান্ডম ফ্লোট (নির্দিষ্ট রেঞ্জে)
print(random.uniform(1, 10))  # 5.678

# র্যান্ডম ইন্টিজার (নির্দিষ্ট রেঞ্জে)
print(random.randint(1, 10))  # 7

# র্যান্ডম ইন্টিজার (স্টেপ সহ)
print(random.randrange(0, 10, 2))  # 4 (জোড় সংখ্যা)

# লিস্ট থেকে র্যান্ডম আইটেম
fruits = ['apple', 'banana', 'cherry', 'date']
print(random.choice(fruits))  # cherry

# একাধিক র্যান্ডম আইটেম (সেট)
print(random.sample(fruits, 2))  # ['banana', 'date']

# একাধিক র্যান্ডম আইটেম (পুনরাবৃত্তি সহ)
print(random.choices(fruits, k=3))  # ['apple', 'cherry', 'apple']

# লিস্ট শাফল (Shuffle)
random.shuffle(fruits)
print(fruits)  # ['date', 'apple', 'cherry', 'banana']

# সীড (Seed) - নির্দিষ্ট র্যান্ডম সিকোয়েন্স
random.seed(42)
print(random.random())  # 0.6394267984578837
print(random.random())  # 0.025010755222666936

# সীড পুনরায় ব্যবহার করলে একই ফলাফল
random.seed(42)
print(random.random())  # 0.6394267984578837
print(random.random())  # 0.025010755222666936
```

১৭.৭.৩ Random ফাংশনের তালিকা

ফাংশন বিবরণ উদাহরণ
random.random() ০.০ থেকে ১.০ পর্যন্ত ফ্লোট random.random() → 0.456
random.uniform(a, b) a থেকে b পর্যন্ত ফ্লোট random.uniform(1, 10) → 5.678
random.randint(a, b) a থেকে b পর্যন্ত ইন্টিজার random.randint(1, 10) → 7
random.randrange(start, stop, step) রেঞ্জ থেকে ইন্টিজার random.randrange(0, 10, 2) → 4
random.choice(seq) সিকোয়েন্স থেকে একটি আইটেম random.choice(fruits) → 'cherry'
random.sample(seq, k) kটি অনন্য আইটেম random.sample(fruits, 2) → ['banana', 'date']
random.choices(seq, k) kটি আইটেম (পুনরাবৃত্তি সহ) random.choices(fruits, k=3) → ['apple', 'cherry', 'apple']
random.shuffle(seq) লিস্ট শাফল random.shuffle(fruits)
random.seed(a) সীড সেট random.seed(42)

---

১৭.8 Decimal - নির্ভুল দশমিক

১৭.৮.১ Decimal কী?

Decimal মডিউল দশমিক সংখ্যার নির্ভুল (Precise) হিসাবের জন্য ব্যবহৃত হয়। Float-এর নির্ভুলতা সমস্যা সমাধান করে।

```python
from decimal import Decimal

# Decimal তৈরি
d1 = Decimal('0.1')
d2 = Decimal('0.2')

# Decimal অপারেশন
print(d1 + d2)  # 0.3 (সঠিক!)
print(d1 * d2)  # 0.02

# Float-এর সমস্যা
print(0.1 + 0.2)  # 0.30000000000000004
```

১৭.৮.২ Decimal কনফিগারেশন

```python
from decimal import Decimal, getcontext

# নির্ভুলতা সেট
getcontext().prec = 10  # ১০ দশমিক পর্যন্ত

# Decimal ব্যবহার
d1 = Decimal('1') / Decimal('7')
print(d1)  # 0.1428571429

# নির্ভুলতা পরিবর্তন
getcontext().prec = 20
d2 = Decimal('1') / Decimal('7')
print(d2)  # 0.14285714285714285714

# রাউন্ডিং মোড
from decimal import ROUND_HALF_UP, ROUND_FLOOR
print(Decimal('2.675').quantize(Decimal('0.00'), rounding=ROUND_HALF_UP))  # 2.68
```

১৭.৮.৩ Decimal-এর ব্যবহার

```python
from decimal import Decimal

# মুদ্রা (Currency) হিসাব
price = Decimal('99.99')
tax = Decimal('0.10')
total = price * (1 + tax)
print(total)  # 109.9890

# শতকরা (Percentage)
discount = Decimal('0.15')
final_price = price * (1 - discount)
print(final_price)  # 84.9915

# রাউন্ডিং
tax_amount = price * tax
print(tax_amount)  # 9.9990
print(tax_amount.quantize(Decimal('0.01')))  # 10.00
```

---

১৭.9 Fraction - ভগ্নাংশ

১৭.৯.১ Fraction কী?

Fraction মডিউল ভগ্নাংশ (Fraction) হিসাবের জন্য ব্যবহৃত হয়। এটি হর (Denominator) এবং লব (Numerator) দিয়ে কাজ করে।

```python
from fractions import Fraction

# Fraction তৈরি
f1 = Fraction(1, 2)  # ১/২
f2 = Fraction(3, 4)  # ৩/৪

print(f1)  # 1/2
print(f2)  # 3/4

# Fraction অপারেশন
print(f1 + f2)  # 5/4
print(f1 * f2)  # 3/8
print(f1 / f2)  # 2/3

# Decimal থেকে Fraction
print(Fraction('0.5'))  # 1/2
print(Fraction('0.333'))  # 333/1000
print(Fraction('0.333').limit_denominator())  # 1/3

# Float থেকে Fraction
print(Fraction.from_float(0.5))  # 1/2
print(Fraction.from_float(0.333))  # 5998794703657501/18014398509481984
```

---

১৭.10 Number কনভার্সন

১৭.১০.১ টাইপ কনভার্সন

```python
# int থেকে float
x = 5
y = float(x)
print(y)  # 5.0
print(type(y))  # <class 'float'>

# float থেকে int
x = 5.7
y = int(x)
print(y)  # 5 (ভগ্নাংশ কেটে যায়)

# str থেকে int
x = "123"
y = int(x)
print(y)  # 123

# str থেকে float
x = "3.14"
y = float(x)
print(y)  # 3.14

# int থেকে str
x = 123
y = str(x)
print(y)  # "123"
```

১৭.১০.২ বেস কনভার্সন

```python
num = 25

# দশমিক থেকে বাইনারি
print(bin(num))  # 0b11001

# দশমিক থেকে অক্টাল
print(oct(num))  # 0o31

# দশমিক থেকে হেক্সাডেসিমেল
print(hex(num))  # 0x19

# বাইনারি থেকে দশমিক
print(int('11001', 2))  # 25

# অক্টাল থেকে দশমিক
print(int('31', 8))  # 25

# হেক্সাডেসিমেল থেকে দশমিক
print(int('19', 16))  # 25
```

---

১৭.11 Number-এর ব্যবহারিক উদাহরণ

১৭.১১.১ বৃত্তের ক্ষেত্রফল

```python
import math

def circle_area(radius):
    return math.pi * radius ** 2

def circle_circumference(radius):
    return 2 * math.pi * radius

# টেস্ট
radius = 5
print(f"Radius: {radius}")
print(f"Area: {circle_area(radius):.2f}")
print(f"Circumference: {circle_circumference(radius):.2f}")
```

১৭.১১.২ গড় ও পরিসংখ্যান

```python
def calculate_stats(numbers):
    if not numbers:
        return None
    
    n = len(numbers)
    total = sum(numbers)
    mean = total / n
    
    # মিডিয়ান
    sorted_nums = sorted(numbers)
    if n % 2 == 0:
        median = (sorted_nums[n//2 - 1] + sorted_nums[n//2]) / 2
    else:
        median = sorted_nums[n//2]
    
    # ভ্যারিয়েন্স
    variance = sum((x - mean) ** 2 for x in numbers) / n
    
    # স্ট্যান্ডার্ড ডেভিয়েশন
    std_dev = math.sqrt(variance)
    
    return {
        'count': n,
        'total': total,
        'mean': mean,
        'median': median,
        'variance': variance,
        'std_dev': std_dev,
        'min': min(numbers),
        'max': max(numbers)
    }

# টেস্ট
numbers = [5, 10, 15, 20, 25, 30]
stats = calculate_stats(numbers)
for key, value in stats.items():
    print(f"{key}: {value:.2f}")
```

১৭.১১.৩ বিনিয়োগ ক্যালকুলেটর

```python
def compound_interest(principal, rate, time, n=12):
    """
    চক্রবৃদ্ধি সুদ গণনা
    
    principal: মূলধন
    rate: বার্ষিক সুদের হার (দশমিকে)
    time: বছর
    n: বার্ষিক চক্রবৃদ্ধি সংখ্যা (ডিফল্ট ১২ = মাসিক)
    """
    amount = principal * (1 + rate/n) ** (n * time)
    interest = amount - principal
    return amount, interest

# টেস্ট
principal = 10000  # ১০,০০০ টাকা
rate = 0.10  # ১০%
time = 5  # ৫ বছর

amount, interest = compound_interest(principal, rate, time)
print(f"Principal: ${principal:,.2f}")
print(f"Rate: {rate*100}%")
print(f"Time: {time} years")
print(f"Amount: ${amount:,.2f}")
print(f"Interest: ${interest:,.2f}")
```

---

১৭.12 Number-এর সুবিধা ও অসুবিধা

১৭.১২.১ সুবিধা (Advantages)

সুবিধা ব্যাখ্যা
সহজ গাণিতিক অপারেশন সহজ
দ্রুত C ভাষায় ইমপ্লিমেন্টেড
সীমাহীন int যত বড় প্রয়োজন তত বড়
বিভিন্ন টাইপ int, float, complex
Math মডিউল অনেক গাণিতিক ফাংশন

১৭.১২.২ অসুবিধা (Disadvantages)

অসুবিধা ব্যাখ্যা
Float নির্ভুলতা কিছু সংখ্যা সঠিক নয়
Memory বড় সংখ্যা বেশি মেমোরি নেয়
Speed Decimal ধীর

---

───────────

📝 সারাংশ (Summary)

· Number হলো Python-এর ডেটা টাইপ যা গাণিতিক মান সংরক্ষণ করে
· int (Integer) - পূর্ণসংখ্যা (সীমাহীন)
· float (Float) - দশমিক সংখ্যা (IEEE 754)
· complex (Complex) - জটিল সংখ্যা (real + imag j)
· Operators: +, -, *, /, //, %, **
· Math Module: sqrt(), pow(), sin(), cos(), log(), ceil(), floor()
· Random Module: random(), randint(), choice(), shuffle()
· Decimal: নির্ভুল দশমিক হিসাব
· Fraction: ভগ্নাংশ হিসাব
· Conversion: int(), float(), str(), bin(), oct(), hex()

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Float নির্ভুলতা ভুলে যাওয়া Decimal ব্যবহার করুন
// এবং / গুলিয়ে ফেলা // পূর্ণ ভাগ, / দশমিক ভাগ
% ভুল ব্যবহার % ভাগশেষ
** এর পরিবর্তে ^ ব্যবহার ** ব্যবহার করুন
int-এ ভগ্নাংশ কেটে যাওয়া float ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Decimal ব্যবহার করুন: মুদ্রা বা নির্ভুল হিসাবের জন্য Decimal ব্যবহার করুন।

```python
from decimal import Decimal
price = Decimal('99.99')
```

২. Math মডিউল ব্যবহার করুন: জটিল গাণিতিক ফাংশনের জন্য math মডিউল ব্যবহার করুন।

৩. Random সীড ব্যবহার করুন: টেস্টিংয়ের জন্য random.seed() ব্যবহার করুন।

৪. isclose() ব্যবহার করুন: Float তুলনার জন্য math.isclose() ব্যবহার করুন।

```python
import math
print(math.isclose(0.1 + 0.2, 0.3))  # True
```

---

🏋️ ব্যায়াম (Exercises)

১. আপনার বয়স, উচ্চতা, ওজন সংরক্ষণ করার জন্য Number তৈরি করুন।

২. একটি বৃত্তের ব্যাসার্ধ নিয়ে তার ক্ষেত্রফল ও পরিধি গণনা করুন।

৩. দুটি সংখ্যা ইনপুট নিয়ে তাদের যোগ, বিয়োগ, গুণ, ভাগ করুন।

৪. ১ থেকে ১০০ পর্যন্ত র্যান্ডম একটি সংখ্যা জেনারেট করুন।

৫. একটি লিস্ট থেকে র্যান্ডম একটি আইটেম নির্বাচন করুন।

৬. চক্রবৃদ্ধি সুদ গণনা করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ক্যালকুলেটর

```python
# Simple Calculator
import math

print("=" * 50)
print("SIMPLE CALCULATOR")
print("=" * 50)

while True:
    print("\nOperations:")
    print("1. Add (+)")
    print("2. Subtract (-)")
    print("3. Multiply (*)")
    print("4. Divide (/)")
    print("5. Power (**)")
    print("6. Square Root (√)")
    print("7. Factorial (!)")
    print("8. Exit")
    
    choice = input("\nEnter your choice (1-8): ")
    
    if choice == "8":
        print("Goodbye!")
        break
    
    if choice in ["1", "2", "3", "4", "5"]:
        num1 = float(input("Enter first number: "))
        num2 = float(input("Enter second number: "))
        
        if choice == "1":
            result = num1 + num2
            print(f"{num1} + {num2} = {result}")
        elif choice == "2":
            result = num1 - num2
            print(f"{num1} - {num2} = {result}")
        elif choice == "3":
            result = num1 * num2
            print(f"{num1} * {num2} = {result}")
        elif choice == "4":
            if num2 == 0:
                print("Error: Division by zero!")
            else:
                result = num1 / num2
                print(f"{num1} / {num2} = {result}")
        elif choice == "5":
            result = num1 ** num2
            print(f"{num1} ** {num2} = {result}")
    
    elif choice == "6":
        num = float(input("Enter number: "))
        if num < 0:
            print("Error: Cannot take square root of negative number!")
        else:
            result = math.sqrt(num)
            print(f"√{num} = {result}")
    
    elif choice == "7":
        num = int(input("Enter non-negative integer: "))
        if num < 0:
            print("Error: Cannot take factorial of negative number!")
        else:
            result = math.factorial(num)
            print(f"{num}! = {result}")
    
    else:
        print("Invalid choice! Please try again.")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Number:

Skillion একটি Django প্রকল্প। Django-তে Number ব্যবহার করা হয়:

১. Model-এ Number Fields:

```python
# models.py
class Course(models.Model):
    price = models.DecimalField(max_digits=10, decimal_places=2)  # Decimal
    discount = models.IntegerField(default=0)  # int
    rating = models.FloatField(default=0.0)  # float
    total_students = models.IntegerField(default=0)  # int

class Enrollment(models.Model):
    progress = models.IntegerField(default=0)  # int
    completed_at = models.DateTimeField(null=True, blank=True)
```

২. View-এ Number:

```python
# views.py
def course_stats(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    
    # Number calculations
    total_students = course.enrollment_set.count()
    avg_rating = course.reviews.aggregate(Avg('rating'))['rating__avg'] or 0
    revenue = course.price * total_students
    
    # Math functions
    rating_rounded = round(avg_rating, 1)
    students_percent = (total_students / course.total_students) * 100 if course.total_students else 0
    
    return render(request, 'courses/stats.html', {
        'total_students': total_students,
        'avg_rating': rating_rounded,
        'revenue': revenue,
        'students_percent': students_percent
    })
```

৩. Calculator/Utils:

```python
# utils.py
def calculate_discount(price, discount_percent):
    return price * (1 - discount_percent / 100)

def calculate_payment_installments(total, months):
    return total / months

def generate_otp():
    import random
    return random.randint(100000, 999999)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Python-এ Number-এর প্রকার কী কী?

উত্তর: Python-এ তিন ধরনের Number আছে:

· int (Integer) - পূর্ণসংখ্যা
· float (Float) - দশমিক সংখ্যা
· complex (Complex) - জটিল সংখ্যা

---

প্রশ্ন ২: int এবং float-এর মধ্যে পার্থক্য কী?

উত্তর: int পূর্ণসংখ্যা (দশমিক ছাড়া), float দশমিক সংখ্যা। int সীমাহীন, float সীমিত। int দ্রুত, float ধীর।

---

প্রশ্ন ৩: Python-এ Integer-এর সীমা কী?

উত্তর: Python-এ Integer-এর কোনো সীমা নেই। এটি যত বড় প্রয়োজন তত বড় হতে পারে (মেমোরি থাকা পর্যন্ত)। অন্যান্য ভাষায় সীমা থাকে।

---

প্রশ্ন ৪: Float-এর নির্ভুলতা সমস্যা কী?

উত্তর: Float IEEE 754 স্ট্যান্ডার্ড অনুসরণ করে। কিছু সংখ্যা (যেমন ০.১) বাইনারিতে অসীম পুনরাবৃত্তি হয়, তাই সঠিকভাবে উপস্থাপন করা যায় না। যেমন: 0.1 + 0.2 → 0.30000000000000004।

---

প্রশ্ন ৫: Float নির্ভুলতা সমস্যা কীভাবে সমাধান করবেন?

উত্তর: Decimal মডিউল ব্যবহার করুন। অথবা math.isclose() ব্যবহার করে তুলনা করুন।

---

প্রশ্ন ৬: // এবং /-এর মধ্যে পার্থক্য কী?

উত্তর: / দশমিক ভাগ (float রিটার্ন করে), // পূর্ণ ভাগ (int রিটার্ন করে)।

---

প্রশ্ন ৭: Random মডিউল কী কাজ করে?

উত্তর: Random মডিউল র্যান্ডম সংখ্যা এবং আইটেম তৈরি করে। যেমন: random.randint(), random.choice(), random.shuffle()।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 17 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই