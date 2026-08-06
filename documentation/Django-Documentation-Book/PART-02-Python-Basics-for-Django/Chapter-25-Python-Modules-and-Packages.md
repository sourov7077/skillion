অধ্যায় ২৫: Python Modules and Packages

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Inheritance সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Modules and Packages (মডিউল ও প্যাকেজ) সম্পর্কে জানবো। Modules এবং Packages হলো Python-এর কোডকে সংগঠিত (Organize) এবং পুনরায় ব্যবহারযোগ্য (Reusable) করার উপায়। Django-তে Modules এবং Packages ব্যাপকভাবে ব্যবহৃত হয়—প্রতিটি Django App একটি Package, এবং প্রতিটি ফাইল একটি Module।

এই অধ্যায়ে আমরা Python-এর Modules and Packages সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Module কী এবং কেন এটি দরকার
• Module তৈরি করা
• Module ইম্পোর্ট করা (import)
• from...import স্টেটমেন্ট
• import as (Alias)
• __name__ এবং __main__
• Package কী এবং কেন এটি দরকার
• Package তৈরি করা
• __init__.py ফাইল
• Relative এবং Absolute Import
• Python-এর Built-in Modules
• Third-party Modules ইনস্টল করা (pip)
• Modules and Packages-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২৫.১ Module কী?

২৫.১.১ Module-এর সংজ্ঞা

Module (মডিউল) হলো একটি Python ফাইল (.py) যা ফাংশন, ক্লাস, এবং ভেরিয়েবল ধারণ করে। এটি কোডকে সংগঠিত এবং পুনরায় ব্যবহারযোগ্য করে।

সহজ ভাষায়: Module হলো একটি কোড ফাইল যা আপনি অন্য ফাইল থেকে ব্যবহার করতে পারেন। যেমন: math.py, random.py, os.py—এগুলো সব Module।

২৫.১.২ Module-এর সাদৃশ্য (Analogy)

Module বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি রান্নার বই আছে যাতে বিভিন্ন রেসিপি (Recipes) আছে। প্রতিটি রেসিপি একটি Module-এর মতো। আপনি যখন কোনো রেসিপি ব্যবহার করতে চান, আপনি বই থেকে সেই পৃষ্ঠা খুলেন এবং রেসিপি অনুসরণ করেন।

Module ঠিক তেমনই—এটি কোডের একটি সংগ্রহ যা আপনি অন্য জায়গায় ব্যবহার করতে পারেন।

২৫.১.৩ কেন Modules দরকার?

Modules দরকার কারণ:

১. কোড সংগঠন (Code Organization): কোডকে ছোট ছোট ফাইলে ভাগ করা যায়।

২. পুনরায় ব্যবহারযোগ্যতা (Reusability): একবার লিখে বারবার ব্যবহার করা যায়।

৩. নামস্থান (Namespace): নামের সংঘর্ষ (Name Collision) এড়ানো যায়।

৪. রক্ষণাবেক্ষণ (Maintainability): কোড পরিবর্তন ও রক্ষণাবেক্ষণ সহজ হয়।

৫. প্যাকেজিং (Packaging): বড় প্রকল্পকে সুসংগঠিত করা যায়।

---

২৫.2 Module তৈরি করা

২৫.২.১ একটি Module তৈরি করা

একটি Module তৈরি করতে শুধু একটি .py ফাইল তৈরি করতে হয়।

my_module.py:

```python
# my_module.py - এটি একটি Module

# ভেরিয়েবল
PI = 3.14159
AUTHOR = "John Doe"

# ফাংশন
def greet(name):
    return f"Hello, {name}!"

def add(a, b):
    return a + b

# ক্লাস
class Calculator:
    def multiply(self, a, b):
        return a * b
    
    def divide(self, a, b):
        if b == 0:
            raise ValueError("Division by zero")
        return a / b

# Module-এর ডকুমেন্টেশন
"""
This module provides basic mathematical functions and a Calculator class.
"""

# Module-এর ভিতরে কোড চালানো (যখন সরাসরি চালানো হয়)
if __name__ == "__main__":
    print("This module is being run directly")
    print(f"PI = {PI}")
    print(f"2 + 3 = {add(2, 3)}")
```

২৫.২.2 Module-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-2: PI = 3.14159
─────────────────────────────
🔍 উদ্দেশ্য: একটি কনস্ট্যান্ট সংরক্ষণ করার জন্য
⚙️ কী করে: PI নামে একটি ভেরিয়েবল তৈরি করে

───────────
Lines 4-7: def greet(name):
─────────────────────────────
🔍 উদ্দেশ্য: একটি ফাংশন তৈরি করার জন্য
⚙️ কী করে: greet ফাংশন ডিফাইন করে

───────────
Lines 9-15: class Calculator:
─────────────────────────────────
🔍 উদ্দেশ্য: একটি ক্লাস তৈরি করার জন্য
⚙️ কী করে: Calculator ক্লাস ডিফাইন করে

───────────
Lines 17-20: """ ... """
─────────────────────────────
🔍 উদ্দেশ্য: Module-এর ডকুমেন্টেশন
⚙️ কী করে: Module-এর বিবরণ দেয়

───────────
Lines 22-25: if name == "main":
───────────────────────────────────────────
🔍 উদ্দেশ্য: Module সরাসরি চালালে কোড চালানোর জন্য
⚙️ কী করে: Module ইম্পোর্ট হলে এই কোড চালায় না

---

২৫.3 Module ইম্পোর্ট করা

২৫.৩.১ import স্টেটমেন্ট

import দিয়ে একটি Module-এর সবকিছু ইম্পোর্ট করা যায়।

```python
# main.py
import my_module

# Module-এর ভেরিয়েবল ব্যবহার
print(my_module.PI)  # 3.14159

# Module-এর ফাংশন ব্যবহার
print(my_module.greet("John"))  # Hello, John!
print(my_module.add(5, 3))  # 8

# Module-এর ক্লাস ব্যবহার
calc = my_module.Calculator()
print(calc.multiply(5, 3))  # 15
print(calc.divide(10, 2))  # 5.0
```

২৫.৩.2 from...import স্টেটমেন্ট

from...import দিয়ে Module থেকে নির্দিষ্ট জিনিস ইম্পোর্ট করা যায়।

```python
# main.py
from my_module import PI, greet, Calculator

# সরাসরি ব্যবহার (Module নাম ছাড়া)
print(PI)  # 3.14159
print(greet("John"))  # Hello, John!

calc = Calculator()
print(calc.multiply(5, 3))  # 15
```

২৫.৩.3 import as (Alias)

as দিয়ে Module বা ফাংশনের নাম পরিবর্তন (Alias) করা যায়।

```python
# import as
import my_module as mm

print(mm.PI)  # 3.14159
print(mm.greet("John"))  # Hello, John!

# from...import as
from my_module import add as sum_numbers

print(sum_numbers(5, 3))  # 8
```

২৫.৩.4 from...import *

from...import * দিয়ে Module-এর সবকিছু ইম্পোর্ট করা যায় (সুপারিশ করা হয় না)।

```python
# main.py
from my_module import *

print(PI)  # 3.14159
print(greet("John"))  # Hello, John!

# ⚠️ Warning: Name Collision হতে পারে
# ভালো অভ্যাস: নির্দিষ্ট জিনিস ইম্পোর্ট করা
```

---

২৫.4 __name__ এবং __main__

২৫.৪.1 __name__ কী?

__name__ একটি বিশেষ ভেরিয়েবল যা Module-এর নাম ধারণ করে। Module সরাসরি চালালে __name__-এর মান "__main__" হয়, এবং ইম্পোর্ট করলে Module-এর নাম হয়।

```python
# my_module.py
print(f"__name__ = {__name__}")

if __name__ == "__main__":
    print("This module is being run directly")
else:
    print("This module is being imported")

# main.py
import my_module

# my_module-এ: __name__ = my_module
# This module is being imported
```

২৫.৪.2 if __name__ == "__main__"-এর ব্যবহার

```python
# calculator.py
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        raise ValueError("Division by zero")
    return a / b

# Module সরাসরি চালালে টেস্ট চালায়
if __name__ == "__main__":
    # টেস্ট কোড
    print("Testing calculator module...")
    print(f"2 + 3 = {add(2, 3)}")
    print(f"5 - 3 = {subtract(5, 3)}")
    print(f"4 * 3 = {multiply(4, 3)}")
    print(f"10 / 2 = {divide(10, 2)}")
    print("All tests passed!")
```

২৫.৪.3 __name__-এর ব্যবহারিক উদাহরণ

```python
# utils.py
def process_data(data):
    # ডেটা প্রসেসিং লজিক
    return data

def validate_data(data):
    # ডেটা ভ্যালিডেশন লজিক
    return True

if __name__ == "__main__":
    # ডেভেলপমেন্টে টেস্টিং
    test_data = [1, 2, 3, 4, 5]
    print(f"Processing: {test_data}")
    print(f"Result: {process_data(test_data)}")
    print(f"Valid: {validate_data(test_data)}")
```

---

২৫.5 Package কী?

২৫.৫.১ Package-এর সংজ্ঞা

Package (প্যাকেজ) হলো Modules-এর একটি সংগ্রহ যা একটি ডিরেক্টরিতে (Folder) সংগঠিত থাকে। Package-এ একটি __init__.py ফাইল থাকে যা Python-কে বলে যে এই ডিরেক্টরিটি একটি Package।

সহজ ভাষায়: Package হলো Modules-এর একটি ফোল্ডার যা সুসংগঠিতভাবে কোড সংরক্ষণ করে।

২৫.৫.২ Package-এর স্ট্রাকচার

```
my_package/               # Package (Folder)
├── __init__.py           # Package Initialization
├── module1.py            # Module 1
├── module2.py            # Module 2
└── sub_package/          # Sub-package (Folder)
    ├── __init__.py
    └── module3.py
```

২৫.৫.৩ Package তৈরি করা

ধাপ ১: একটি ফোল্ডার তৈরি করুন (যেমন: my_package)

ধাপ ২: ফোল্ডারের ভিতরে __init__.py ফাইল তৈরি করুন (খালি থাকতে পারে)

ধাপ ৩: Modules তৈরি করুন (.py ফাইল)

my_package/init.py:

```python
# __init__.py - Package Initialization
# এই ফাইল Package-কে চিহ্নিত করে

__all__ = ['module1', 'module2']  # from package import *-এর জন্য
```

my_package/module1.py:

```python
# module1.py
def function1():
    return "Function 1 from module1"

def function2():
    return "Function 2 from module1"
```

my_package/module2.py:

```python
# module2.py
def function1():
    return "Function 1 from module2"

def function2():
    return "Function 2 from module2"
```

my_package/sub_package/init.py:

```python
# sub_package/__init__.py
__all__ = ['module3']
```

my_package/sub_package/module3.py:

```python
# sub_package/module3.py
def function1():
    return "Function 1 from module3"
```

২৫.৫.4 Package ব্যবহার করা

```python
# main.py
import my_package.module1
import my_package.module2
from my_package.sub_package import module3

# Module-এর ফাংশন ব্যবহার
print(my_package.module1.function1())  # Function 1 from module1
print(my_package.module2.function1())  # Function 1 from module2
print(module3.function1())  # Function 1 from module3

# Alias ব্যবহার
import my_package.module1 as m1
print(m1.function2())  # Function 2 from module1

# from...import
from my_package.module2 import function2
print(function2())  # Function 2 from module2
```

---

২৫.6 __init__.py ফাইল

২৫.৬.১ __init__.py-এর কাজ

__init__.py ফাইল Package-কে চিহ্নিত করে এবং Package ইনিশিয়ালাইজেশন (Initialization) করে।

```python
# my_package/__init__.py

# Package-এর জন্য ডকুমেন্টেশন
"""
My Package - A collection of utility modules.
"""

# Package Level Variables
__version__ = "1.0.0"
__author__ = "John Doe"

# Package Level Functions
def package_info():
    return f"Version: {__version__}, Author: {__author__}"

# Package থেকে সরাসরি যা ইম্পোর্ট করা যাবে
from .module1 import function1 as m1_func1
from .module2 import function2 as m2_func2

# __all__ - from package import *-এর জন্য
__all__ = ['m1_func1', 'm2_func2', 'package_info']
```

২৫.৬.2 __init__.py-এর ব্যবহার

```python
# main.py
import my_package

# Package Level ফাংশন
print(my_package.package_info())  # Version: 1.0.0, Author: John Doe

# __init__.py থেকে ইম্পোর্ট করা ফাংশন
print(my_package.m1_func1())  # Function 1 from module1
print(my_package.m2_func2())  # Function 2 from module2

# from...import
from my_package import m1_func1, package_info
print(m1_func1())  # Function 1 from module1
print(package_info())  # Version: 1.0.0, Author: John Doe
```

---

২৫.7 Relative এবং Absolute Import

২৫.৭.১ Absolute Import

Absolute Import সম্পূর্ণ পাথ (Path) ব্যবহার করে ইম্পোর্ট করে।

```python
# main.py
import my_package.module1
from my_package.sub_package import module3

# ✅ Absolute Import
from my_package.module1 import function1
```

২৫.৭.২ Relative Import

Relative Import বর্তমান Package-এর সাপেক্ষে ইম্পোর্ট করে (. এবং .. ব্যবহার করে)।

```python
# my_package/sub_package/module3.py

# ✅ Relative Import (সমান স্তরের Module)
from . import module4

# ✅ Relative Import (Parent Package)
from .. import module1

# ✅ Relative Import (Parent Package-এর Sub-package)
from ..sub_package2 import module5
```

২৫.৭.৩ Relative Import-এর উদাহরণ

```
my_package/
├── __init__.py
├── module1.py
├── module2.py
└── sub_package/
    ├── __init__.py
    ├── module3.py
    └── module4.py
```

my_package/sub_package/module3.py:

```python
# Relative Import
from .module4 import function4  # Same directory
from ..module1 import function1  # Parent directory
from ..module2 import function2  # Parent directory

def function3():
    return "Function 3 from module3"

def combined_function():
    return f"{function1()} + {function2()} + {function3()} + {function4()}"
```

my_package/sub_package/module4.py:

```python
def function4():
    return "Function 4 from module4"
```

main.py:

```python
from my_package.sub_package.module3 import combined_function

print(combined_function())
# Function 1 from module1 + Function 2 from module2 + Function 3 from module3 + Function 4 from module4
```

---

২৫.8 Python-এর Built-in Modules

২৫.৮.১ গুরুত্বপূর্ণ Built-in Modules

Python-এ অনেক Built-in Modules আছে যা সরাসরি ব্যবহার করা যায়।

Module কাজ উদাহরণ
math গাণিতিক ফাংশন math.sqrt(25)
random র্যান্ডম সংখ্যা random.randint(1, 10)
os অপারেটিং সিস্টেম os.getcwd()
sys সিস্টেম sys.argv
datetime তারিখ ও সময় datetime.now()
json JSON ডেটা json.dumps(data)
re Regular Expression re.search(pattern, text)
collections বিশেষ ডেটা টাইপ defaultdict, Counter
itertools ইটারেটর টুল itertools.cycle()
functools ফাংশনাল টুল functools.reduce()

২৫.৮.২ Built-in Modules-এর উদাহরণ

```python
# math module
import math
print(math.pi)           # 3.14159
print(math.sqrt(25))     # 5.0
print(math.factorial(5)) # 120

# random module
import random
print(random.randint(1, 10))    # 1-10
print(random.choice(['a', 'b', 'c']))  # 'a' or 'b' or 'c'

# os module
import os
print(os.getcwd())        # Current Directory
print(os.listdir('.'))    # Directory Contents

# datetime module
from datetime import datetime
print(datetime.now())     # Current Date & Time

# json module
import json
data = {'name': 'John', 'age': 25}
json_data = json.dumps(data)  # {"name": "John", "age": 25}
print(json.loads(json_data))  # {'name': 'John', 'age': 25}
```

---

২৫.9 Third-party Modules ইনস্টল করা (pip)

২৫.৯.১ pip কী?

pip হলো Python-এর প্যাকেজ ম্যানেজার (Package Manager)। এটি Third-party Modules ইনস্টল, আপডেট, এবং আনইনস্টল করতে ব্যবহৃত হয়।

২৫.৯.২ pip ব্যবহার

```bash
# Module ইনস্টল করা
pip install django
pip install requests
pip install numpy

# Module আপডেট করা
pip install --upgrade django

# Module আনইনস্টল করা
pip uninstall django

# ইনস্টল করা Modules দেখতে
pip list

# নির্দিষ্ট Module-এর তথ্য
pip show django
```

২৫.৯.৩ Third-party Modules-এর উদাহরণ

```python
# requests module (HTTP Requests)
import requests
response = requests.get('https://api.github.com')
print(response.status_code)  # 200

# numpy module (Numerical Computing)
import numpy as np
arr = np.array([1, 2, 3, 4, 5])
print(arr.mean())  # 3.0

# pandas module (Data Analysis)
import pandas as pd
data = {'Name': ['John', 'Alice', 'Bob'], 'Age': [25, 22, 20]}
df = pd.DataFrame(data)
print(df)
```

---

২৫.10 Module Search Path

২৫.১০.১ Python কীভাবে Modules খোঁজে?

Python Module খোঁজার জন্য একটি নির্দিষ্ট অর্ডার (Order) অনুসরণ করে:

```
1. Current Directory (বর্তমান ফোল্ডার)
2. PYTHONPATH environment variable
3. Python Installation Directory (site-packages)
4. Default system paths
```

২৫.১০.২ Module Search Path দেখা

```python
import sys
print(sys.path)

# আউটপুট: ['', '/usr/lib/python3', '/usr/local/lib/python3', ...]
```

২৫.১০.৩ Module Search Path যোগ করা

```python
import sys

# Path যোগ
sys.path.append('/path/to/my/modules')

# এখন এই Path থেকে Module ইম্পোর্ট করা যায়
import my_custom_module
```

---

২৫.11 Modules and Packages-এর ব্যবহারিক উদাহরণ

২৫.১১.১ Utility Package

```
utils/
├── __init__.py
├── string_utils.py
├── number_utils.py
├── date_utils.py
└── file_utils.py
```

utils/string_utils.py:

```python
def reverse_string(text):
    return text[::-1]

def capitalize_words(text):
    return ' '.join(word.capitalize() for word in text.split())

def count_vowels(text):
    return sum(1 for char in text.lower() if char in 'aeiou')

def is_palindrome(text):
    clean = ''.join(char.lower() for char in text if char.isalnum())
    return clean == clean[::-1]
```

utils/number_utils.py:

```python
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

def is_even(n):
    return n % 2 == 0
```

utils/init.py:

```python
from .string_utils import *
from .number_utils import *
from .date_utils import *
from .file_utils import *

__version__ = "1.0.0"
```

main.py:

```python
import utils

# String Utilities
print(utils.reverse_string("hello"))  # olleh
print(utils.capitalize_words("hello world"))  # Hello World
print(utils.count_vowels("hello"))  # 2
print(utils.is_palindrome("racecar"))  # True

# Number Utilities
print(utils.is_prime(7))  # True
print(utils.fibonacci(10))  # 55
print(utils.factorial(5))  # 120
print(utils.is_even(10))  # True
```

---

───────────

📝 সারাংশ (Summary)

· Module হলো একটি Python ফাইল (.py) যা ফাংশন, ক্লাস, এবং ভেরিয়েবল ধারণ করে
· import দিয়ে Module ইম্পোর্ট করা যায়
· from...import দিয়ে নির্দিষ্ট জিনিস ইম্পোর্ট করা যায়
· import as দিয়ে নাম পরিবর্তন (Alias) করা যায়
· __name__ Module-এর নাম ধারণ করে, সরাসরি চালালে "__main__" হয়
· Package হলো Modules-এর একটি সংগ্রহ (Folder)
· __init__.py Package-কে চিহ্নিত করে এবং Initialize করে
· Relative Import (., ..) বর্তমান Package-এর সাপেক্ষে ইম্পোর্ট করে
· Absolute Import সম্পূর্ণ পাথ ব্যবহার করে ইম্পোর্ট করে
· pip Python-এর Package Manager

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Circular Import Import Cycle তৈরি করবেন না
__init__.py না থাকা Package-এ __init__.py দিতে হবে
Relative Import ভুল . এবং .. সঠিকভাবে ব্যবহার করুন
Module Search Path ভুল sys.path চেক করুন
from...import * ব্যবহার নির্দিষ্ট জিনিস ইম্পোর্ট করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Module-এর নাম অর্থপূর্ণ দিন: কাজ বুঝিয়ে এমন নাম দিন।

```python
# ❌ খারাপ
import m1

# ✅ ভালো
import string_utils
```

২. __init__.py ব্যবহার করুন: Package-কে সংগঠিত করতে __init__.py ব্যবহার করুন।

৩. Relative Import ব্যবহার করুন: Package-এর ভিতরে Relative Import ব্যবহার করুন।

4. Virtual Environment ব্যবহার করুন: প্রতিটি Project-এর জন্য আলাদা Environment তৈরি করুন।

```bash
python -m venv myenv
source myenv/bin/activate  # Mac/Linux
myenv\Scripts\activate     # Windows
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি Module তৈরি করুন যাতে দুটি ফাংশন আছে (add, subtract)।

২. Moduleটি ইম্পোর্ট করে ফাংশন ব্যবহার করুন।

৩. একটি Package তৈরি করুন যাতে ৩টি Module আছে।

৪. Package-এ __init__.py যোগ করুন এবং কিছু ফাংশন ইম্পোর্ট করুন।

৫. Relative Import ব্যবহার করে Package-এর ভিতরে Module ইম্পোর্ট করুন।

৬. একটি Third-party Module ইনস্টল করুন (যেমন: requests) এবং ব্যবহার করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ইউটিলিটি প্যাকেজ

```python
# utils/__init__.py
from .string_utils import *
from .number_utils import *
from .date_utils import *
from .file_utils import *

__version__ = "1.0.0"

# utils/string_utils.py
def reverse_string(text):
    return text[::-1]

def capitalize_words(text):
    return ' '.join(word.capitalize() for word in text.split())

def count_vowels(text):
    return sum(1 for char in text.lower() if char in 'aeiou')

def is_palindrome(text):
    clean = ''.join(char.lower() for char in text if char.isalnum())
    return clean == clean[::-1]

# utils/number_utils.py
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

def is_even(n):
    return n % 2 == 0

# utils/date_utils.py
from datetime import datetime

def get_current_date():
    return datetime.now().date()

def get_current_time():
    return datetime.now().time()

def format_date(date, format_str="%Y-%m-%d"):
    return date.strftime(format_str)

# utils/file_utils.py
import os

def read_file(filepath):
    with open(filepath, 'r') as file:
        return file.read()

def write_file(filepath, content):
    with open(filepath, 'w') as file:
        file.write(content)

def file_exists(filepath):
    return os.path.exists(filepath)

# main.py
import utils

print("=" * 50)
print("UTILITY PACKAGE DEMO")
print("=" * 50)

# String Utilities
print("\nString Utilities:")
text = "hello world"
print(f"Reverse: {utils.reverse_string(text)}")
print(f"Capitalize: {utils.capitalize_words(text)}")
print(f"Vowels: {utils.count_vowels(text)}")
print(f"Palindrome: {utils.is_palindrome('racecar')}")

# Number Utilities
print("\nNumber Utilities:")
print(f"Is 7 prime? {utils.is_prime(7)}")
print(f"Fibonacci(10): {utils.fibonacci(10)}")
print(f"Factorial(5): {utils.factorial(5)}")
print(f"Is 10 even? {utils.is_even(10)}")

# Date Utilities
print("\nDate Utilities:")
print(f"Current Date: {utils.get_current_date()}")
print(f"Current Time: {utils.get_current_time()}")
print(f"Formatted Date: {utils.format_date(utils.get_current_date())}")

print("\n" + "=" * 50)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Modules and Packages:

Skillion একটি Django প্রকল্প। Django-তে Modules and Packages ব্যবহার করা হয়:

১. Django Project Structure:

```
skillion/
├── manage.py
├── skillion/                # Project Package
│   ├── __init__.py
│   ├── settings.py          # Module
│   ├── urls.py              # Module
│   ├── wsgi.py              # Module
│   └── asgi.py              # Module
├── courses/                 # App Package
│   ├── __init__.py
│   ├── models.py            # Module
│   ├── views.py             # Module
│   ├── urls.py              # Module
│   ├── admin.py             # Module
│   ├── forms.py             # Module
│   └── tests.py             # Module
├── accounts/                # App Package
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   └── ...
└── utils/                   # Utility Package
    ├── __init__.py
    ├── helpers.py
    └── validators.py
```

২. utils/helpers.py:

```python
# utils/helpers.py
from django.utils.text import slugify
import uuid

def generate_unique_slug(title, model):
    slug = slugify(title)
    if not slug:
        slug = str(uuid.uuid4())[:8]
    
    while model.objects.filter(slug=slug).exists():
        slug = f"{slug}-{uuid.uuid4().hex[:4]}"
    
    return slug

def calculate_progress(completed, total):
    if total == 0:
        return 0
    return (completed / total) * 100
```

৩. utils/validators.py:

```python
# utils/validators.py
from django.core.exceptions import ValidationError

def validate_phone(phone):
    if not phone.isdigit():
        raise ValidationError("Phone must contain only digits")
    if len(phone) != 11:
        raise ValidationError("Phone must be 11 digits")
    if not phone.startswith("01"):
        raise ValidationError("Phone must start with 01")
    return phone

def validate_password_strength(password):
    if len(password) < 8:
        raise ValidationError("Password must be at least 8 characters")
    if not any(c.isupper() for c in password):
        raise ValidationError("Password must contain uppercase letters")
    if not any(c.islower() for c in password):
        raise ValidationError("Password must contain lowercase letters")
    if not any(c.isdigit() for c in password):
        raise ValidationError("Password must contain numbers")
    return password
```

৪. courses/views.py (Module Import):

```python
# courses/views.py
from django.shortcuts import render, get_object_or_404
from django.views.generic import ListView, DetailView

from .models import Course
from ..utils.helpers import calculate_progress  # Relative Import
from ..utils.validators import validate_phone   # Relative Import

class CourseListView(ListView):
    model = Course
    template_name = 'courses/list.html'
    context_object_name = 'courses'

class CourseDetailView(DetailView):
    model = Course
    template_name = 'courses/detail.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        if self.request.user.is_authenticated:
            progress = calculate_progress(
                self.object.completed_lessons.count(),
                self.object.lessons.count()
            )
            context['progress'] = progress
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Module এবং Package-এর মধ্যে পার্থক্য কী?

উত্তর: Module হলো একটি Python ফাইল (.py) যা ফাংশন, ক্লাস, এবং ভেরিয়েবল ধারণ করে। Package হলো Modules-এর একটি সংগ্রহ যা একটি ডিরেক্টরিতে সংগঠিত থাকে এবং __init__.py ফাইল ধারণ করে।

---

প্রশ্ন ২: __name__ কী কাজ করে?

উত্তর: __name__ একটি বিশেষ ভেরিয়েবল যা Module-এর নাম ধারণ করে। Module সরাসরি চালালে __name__-এর মান "__main__" হয়, এবং ইম্পোর্ট করলে Module-এর নাম হয়।

---

প্রশ্ন ৩: __init__.py ফাইলের কাজ কী?

উত্তর: __init__.py ফাইল Package-কে চিহ্নিত করে এবং Package Initialization করে। এটি Package Level Variables, Functions, এবং Imports সংগঠিত করতে সাহায্য করে।

---

প্রশ্ন ৪: Relative Import এবং Absolute Import-এর মধ্যে পার্থক্য কী?

উত্তর: Absolute Import সম্পূর্ণ পাথ ব্যবহার করে ইম্পোর্ট করে (যেমন: from my_package.module import function)। Relative Import বর্তমান Package-এর সাপেক্ষে ইম্পোর্ট করে (যেমন: from .module import function বা from ..parent import function)।

---

প্রশ্ন ৫: pip কী?

উত্তর: pip হলো Python-এর Package Manager। এটি Third-party Modules ইনস্টল, আপডেট, এবং আনইনস্টল করতে ব্যবহৃত হয়।

---

প্রশ্ন ৬: if __name__ == "__main__" কী কাজ করে?

উত্তর: এটি চেক করে যে Module সরাসরি চালানো হচ্ছে নাকি ইম্পোর্ট করা হচ্ছে। সরাসরি চালালে এই ব্লকের কোড চালায়, ইম্পোর্ট করলে চালায় না। এটি টেস্টিং এবং ডিবাগিংয়ের জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৭: Python কীভাবে Modules খোঁজে?

উত্তর: Python Module খোঁজার জন্য একটি নির্দিষ্ট অর্ডার অনুসরণ করে: Current Directory → PYTHONPATH → Python Installation Directory → Default system paths।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 25 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই