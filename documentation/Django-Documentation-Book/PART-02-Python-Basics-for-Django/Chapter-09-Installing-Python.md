অধ্যায় ৯: Installing Python

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Python সম্পর্কে জানলাম—এটি কী, কেন এটি ব্যবহার করবেন, এবং এর মৌলিক সিনট্যাক্স। এখন আমরা Python ইনস্টল করা শিখবো। Django ব্যবহার করতে হলে প্রথমেই Python ইনস্টল করতে হবে। এই অধ্যায়ে আমরা ধাপে ধাপে Python ইনস্টল করা শিখবো—Windows, Mac, এবং Linux—তিনটি অপারেটিং সিস্টেমের জন্য।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Python ইনস্টল করার পূর্বে কী কী জানা দরকার
• Windows-এ Python ইনস্টল করা (ধাপে ধাপে)
• Mac-এ Python ইনস্টল করা (ধাপে ধাপে)
• Linux-এ Python ইনস্টল করা (ধাপে ধাপে)
• Python ইনস্টল সফল হয়েছে কিনা তা পরীক্ষা করা
• Python-এর ভার্সন চেক করা
• Python-এর PATH সেট করা
• Python-এর ইন্টারেক্টিভ শেল ব্যবহার করা
• Python-এ প্রথম প্রোগ্রাম চালানো
• Python ইনস্টলেশনের সাধারণ সমস্যা ও সমাধান

───────────

৯.১ Python ইনস্টল করার পূর্বে

৯.১.১ Python-এর ভার্সন

Python-এর দুটি প্রধান ভার্সন রয়েছে:

ভার্সন স্ট্যাটাস ব্যবহার
Python 2 সাপোর্ট বন্ধ (২০২০) ব্যবহার করবেন না
Python 3 সক্রিয় ব্যবহার করুন

গুরুত্বপূর্ণ: আমরা Python 3 ব্যবহার করব। Python 2 আর ব্যবহার করা হয় না।

৯.১.২ কোন ভার্সন ইনস্টল করবেন?

সর্বশেষ স্থিতিশীল ভার্সন ইনস্টল করুন। এই বই লেখার সময় সর্বশেষ ভার্সন হলো Python 3.12.x।

কেন লেটেস্ট ভার্সন?

· নতুন ফিচার পাবেন
· বাগ ফিক্স পাবেন
· সিকিউরিটি আপডেট পাবেন
· Django-র সর্বশেষ ভার্সনের সাথে কাজ করবে

৯.১.৩ Python ইনস্টলেশনের পূর্বে যা জানা দরকার

১. আপনার অপারেটিং সিস্টেম চিহ্নিত করুন:

· Windows
· Mac (macOS)
· Linux (Ubuntu, Fedora, ইত্যাদি)

২. আপনার সিস্টেম ৩২-বিট নাকি ৬৪-বিট:

· আধুনিক কম্পিউটারগুলো ৬৪-বিট
· Windows-এ: Settings → System → About → System type
· Mac: Apple মেনু → About This Mac → Processor

৩. ইন্টারনেট সংযোগ:

· Python ডাউনলোড করতে ইন্টারনেট দরকার

৪. অ্যাডমিন/সুপার ইউজার অ্যাক্সেস:

· Python ইনস্টল করতে অ্যাডমিন পারমিশন দরকার

---

৯.২ Windows-এ Python ইনস্টল করা

৯.২.১ Python ডাউনলোড করা

ধাপ ১: https://www.python.org/downloads/ ওয়েবসাইটে যান

ধাপ ২: "Download Python 3.x.x" বাটনে ক্লিক করুন (সর্বশেষ ভার্সন)

ধাপ ৩: একটি .exe ফাইল ডাউনলোড হবে (যেমন: python-3.12.0-amd64.exe)

৯.২.২ Python ইনস্টল করা

ধাপ ১: ডাউনলোড করা .exe ফাইল ডাবল-ক্লিক করে চালান

ধাপ ২: একটি উইন্ডো আসবে। নিচের "Add Python to PATH" অপশনটি চেক করুন।

```
┌─────────────────────────────────────────────────────────────┐
│  Install Python 3.12.0 (64-bit)                            │
│                                                             │
│  ☐ Install launcher for all users (recommended)           │
│  ☑ Add Python to PATH        ◄─── গুরুত্বপূর্ণ!           │
│                                                             │
│  [Install Now]  [Customize installation]                   │
└─────────────────────────────────────────────────────────────┘
```

ধাপ ৩: "Install Now" ক্লিক করুন

ধাপ ৪: ইনস্টলেশন সম্পন্ন হওয়া পর্যন্ত অপেক্ষা করুন

ধাপ ৫: "Setup was successful" মেসেজ দেখলে "Close" ক্লিক করুন

৯.২.৩ PATH কী এবং কেন এটি গুরুত্বপূর্ণ?

PATH হলো Windows-এর একটি সেটিং যা বলে—"কমান্ড টাইপ করলে কোন ফোল্ডারে খোঁজ করতে হবে"।

যখন আপনি কমান্ড প্রম্পটে python টাইপ করেন, Windows সব জায়গায় python.exe খোঁজে। PATH-এ Python-এর ফোল্ডার যোগ করলে Windows সেখানে খোঁজে।

PATH না থাকলে কী হতো?

· python কমান্ড কাজ করত না
· প্রতিবার পূর্ণ পাথ দিতে হতো: C:\Python312\python.exe

৯.২.৪ ইনস্টলেশন পরীক্ষা করা

ধাপ ১: Command Prompt খুলুন

· Windows কী + R → cmd → Enter

ধাপ ২: টাইপ করুন:

```cmd
python --version
```

আউটপুট (সঠিক হলে):

```
Python 3.12.0
```

ধাপ ৩: Python শেল খুলুন:

```cmd
python
```

আউটপুট:

```
Python 3.12.0 (tags/v3.12.0:0fb18b0, Oct  2 2023, 13:03:39) [MSC v.1935 64 bit (AMD64)] on win32
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

>>> চিহ্ন মানে Python শেল প্রস্তুত। এখানে Python কোড টাইপ করতে পারেন।

ধাপ ৪: শেল থেকে বের হতে:

```python
exit()
```

৯.২.৫ ইনস্টলেশন ব্যর্থ হলে

সমস্যা ১: "python" চেনা যাচ্ছে না

```
'python' is not recognized as an internal or external command
```

সমাধান: PATH সঠিকভাবে সেট হয়নি। Python পুনরায় ইনস্টল করুন এবং "Add Python to PATH" চেক করুন।

সমস্যা ২: ইনস্টলেশন হ্যাং হয়ে গেছে
সমাধান: ইনস্টলার বন্ধ করে পুনরায় চেষ্টা করুন। অ্যান্টিভাইরাস সাময়িকভাবে বন্ধ করুন।

---

৯.৩ Mac-এ Python ইনস্টল করা

৯.৩.১ Mac-এ Python চেক করা

Mac-এ Python সাধারণত আগে থেকেই ইনস্টল থাকে। কিন্তু এটি Python 2 হতে পারে।

চেক করা:

```bash
python --version
```

যদি Python 2.x.x দেখায়, তাহলে Python 3 ইনস্টল করতে হবে।

```bash
python3 --version
```

যদি Python 3.x.x দেখায়, তাহলে Python 3 ইতিমধ্যে ইনস্টল আছে।

৯.৩.২ Python ডাউনলোড করা (Python.org থেকে)

ধাপ ১: https://www.python.org/downloads/ এ যান

ধাপ ২: "Download Python 3.x.x" বাটনে ক্লিক করুন

ধাপ ৩: একটি .pkg ফাইল ডাউনলোড হবে

৯.৩.৩ Python ইনস্টল করা (Python.org থেকে)

ধাপ ১: ডাউনলোড করা .pkg ফাইল ডাবল-ক্লিক করুন

ধাপ ২: ইনস্টলার উইন্ডো আসবে, "Continue" ক্লিক করুন

ধাপ ৩: লাইসেন্স পড়ুন, "Continue" → "Agree" ক্লিক করুন

ধাপ ৪: ইনস্টলেশন লোকেশন (ডিফল্ট রাখুন), "Install" ক্লিক করুন

ধাপ ৫: আপনার পাসওয়ার্ড দিন (যদি চায়)

ধাপ ৬: ইনস্টলেশন সম্পন্ন হলে "Close" ক্লিক করুন

৯.৩.৪ Homebrew ব্যবহার করে Python ইনস্টল করা (সহজ পদ্ধতি)

Homebrew হলো Mac-এর জন্য একটি প্যাকেজ ম্যানেজার।

Homebrew ইনস্টল করা (যদি না থাকে):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Python ইনস্টল করা:

```bash
brew install python
```

৯.৩.৫ ইনস্টলেশন পরীক্ষা করা

টার্মিনাল খুলুন:

```bash
python3 --version
```

আউটপুট (সঠিক হলে):

```
Python 3.12.0
```

Python শেল খুলুন:

```bash
python3
```

আউটপুট:

```
Python 3.12.0 (v3.12.0:0fb18b0, Oct  2 2023, 13:03:39) [Clang 14.0.0 (clang-1400.0.29.202)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

শেল থেকে বের হতে:

```python
exit()
```

৯.৩.৬ Mac-এ Python 2 এবং Python 3 একসাথে

Mac-এ Python 2 এবং Python 3 একসাথে থাকতে পারে।

কমান্ড যা চালায়
python Python 2 (যদি থাকে)
python3 Python 3
pip Python 2-এর pip
pip3 Python 3-এর pip

Django-র জন্য সবসময় python3 এবং pip3 ব্যবহার করুন।

---

৯.৪ Linux-এ Python ইনস্টল করা

৯.৪.১ Linux-এ Python চেক করা

বেশিরভাগ Linux ডিস্ট্রিবিউশনে Python আগে থেকেই থাকে।

চেক করা:

```bash
python3 --version
```

৯.৪.২ Ubuntu/Debian-এ Python ইনস্টল করা

ধাপ ১: প্যাকেজ লিস্ট আপডেট করুন

```bash
sudo apt update
```

ধাপ ২: Python 3 ইনস্টল করুন

```bash
sudo apt install python3
```

ধাপ ৩: pip (Python প্যাকেজ ম্যানেজার) ইনস্টল করুন

```bash
sudo apt install python3-pip
```

ধাপ ৪: venv (ভার্চুয়াল এনভায়রনমেন্ট) ইনস্টল করুন

```bash
sudo apt install python3-venv
```

৯.৪.৩ Fedora/RHEL-এ Python ইনস্টল করা

ধাপ ১: প্যাকেজ লিস্ট আপডেট করুন

```bash
sudo dnf update
```

ধাপ ২: Python 3 ইনস্টল করুন

```bash
sudo dnf install python3
```

ধাপ ৩: pip ইনস্টল করুন

```bash
sudo dnf install python3-pip
```

৯.৪.৪ ইনস্টলেশন পরীক্ষা করা

```bash
python3 --version
```

আউটপুট (সঠিক হলে):

```
Python 3.12.0
```

Python শেল খুলুন:

```bash
python3
```

শেল থেকে বের হতে:

```python
exit()
```

৯.৪.৫ Linux-এ Python 2 এবং Python 3

Linux-এও Python 2 এবং Python 3 একসাথে থাকতে পারে।

কমান্ড যা চালায়
python Python 2 (হতে পারে)
python3 Python 3
pip Python 2-এর pip
pip3 Python 3-এর pip

সবসময় python3 এবং pip3 ব্যবহার করুন।

---

৯.5 Python ইনস্টলেশন পরীক্ষা

৯.5.1 ভার্সন চেক করা

Windows (Command Prompt):

```cmd
python --version
```

Mac/Linux (Terminal):

```bash
python3 --version
```

৯.5.2 pip চেক করা

Windows:

```cmd
pip --version
```

Mac/Linux:

```bash
pip3 --version
```

আউটপুট (সঠিক হলে):

```
pip 23.2.1 from C:\Python312\Lib\site-packages\pip (python 3.12)
```

৯.5.3 প্রথম Python প্রোগ্রাম চালানো

ধাপ ১: একটি টেক্সট ফাইল তৈরি করুন hello.py নামে

ধাপ ২: নিচের কোড লিখুন:

```python
print("Hello, World!")
print("Python is installed successfully!")
```

ধাপ ৩: ফাইলটি সেভ করুন

ধাপ ৪: টার্মিনালে ফাইলটি চালান:

Windows:

```cmd
python hello.py
```

Mac/Linux:

```bash
python3 hello.py
```

আউটপুট:

```
Hello, World!
Python is installed successfully!
```

---

৯.6 Python ইন্টারেক্টিভ শেল

৯.6.1 ইন্টারেক্টিভ শেল কী?

Python-এর ইন্টারেক্টিভ শেল হলো একটি পরিবেশ যেখানে আপনি লাইন বাই লাইন Python কোড টাইপ করতে পারেন এবং সাথে সাথে ফলাফল দেখতে পারেন।

৯.6.2 শেল খোলা

Windows:

```cmd
python
```

Mac/Linux:

```bash
python3
```

৯.6.3 শেলে কিছু করা

```python
>>> print("Hello")
Hello
>>> 5 + 3
8
>>> name = "John"
>>> print(f"Hello, {name}")
Hello, John
>>> exit()
```

৯.6.4 শেল থেকে বের হওয়া

```python
>>> exit()
# অথবা
>>> quit()
# অথবা
Ctrl + Z (Windows) / Ctrl + D (Mac/Linux)
```

৯.6.5 শেলের ব্যবহার

কাজ কমান্ড
সহজ হিসাব 5 + 3
ভেরিয়েবল চেক name
হেল্প দেখা help()
ফাংশন ডকুমেন্টেশন help(print)
পূর্ববর্তী কমান্ড Up Arrow
শেল থেকে বের exit()

---

৯.7 সাধারণ সমস্যা ও সমাধান

৯.7.1 Windows সমস্যা

সমস্যা সমাধান
python চেনা যাচ্ছে না PATH-এ Python যোগ করুন, অথবা py কমান্ড ব্যবহার করুন
ইনস্টলেশন ব্যর্থ অ্যান্টিভাইরাস বন্ধ করে পুনরায় চেষ্টা করুন
pip কাজ করছে না python -m pip install --upgrade pip

৯.7.2 Mac সমস্যা

সমস্যা সমাধান
python3 চেনা যাচ্ছে না Python 3 ইনস্টল করুন
পারমিশন সমস্যা sudo ব্যবহার করুন: sudo python3 -m pip install
Python 2 চলছে python3 ব্যবহার করুন

৯.7.3 Linux সমস্যা

সমস্যা সমাধান
python3 চেনা যাচ্ছে না sudo apt install python3 (Ubuntu)
pip কাজ করছে না sudo apt install python3-pip
পারমিশন সমস্যা sudo ব্যবহার করুন

৯.7.4 সব প্ল্যাটফর্মের সাধারণ সমস্যা

সমস্যা সমাধান
ইন্টারনেট সংযোগ নেই অফলাইন ইনস্টলার ব্যবহার করুন
ডিস্ক স্পেস কম যথেষ্ট স্পেস আছে কিনা চেক করুন
অ্যান্টিভাইরাস ব্লক করছে অ্যান্টিভাইরাস সাময়িক বন্ধ করুন

---

৯.8 Python-এর ভার্সন ম্যানেজমেন্ট

৯.8.1 কেন ভার্সন ম্যানেজমেন্ট?

কখনও কখনও আপনার একাধিক Python ভার্সনের প্রয়োজন হতে পারে:

· একটি প্রজেক্টে Python 3.10 দরকার
· আরেকটি প্রজেক্টে Python 3.12 দরকার
· Django-র একটি নির্দিষ্ট ভার্সন Python-র একটি নির্দিষ্ট ভার্সন দরকার

৯.8.2 pyenv (Mac/Linux)

pyenv দিয়ে একাধিক Python ভার্সন ম্যানেজ করা যায়।

ইনস্টল করা:

```bash
curl https://pyenv.run | bash
```

ব্যবহার:

```bash
# উপলব্ধ ভার্সন দেখতে
pyenv install --list

# একটি ভার্সন ইনস্টল করা
pyenv install 3.10.0

# ভার্সন পরিবর্তন করা
pyenv global 3.10.0

# বর্তমান ভার্সন দেখা
pyenv version
```

৯.8.3 py (Windows)

Windows-এ py কমান্ড দিয়ে একাধিক Python ভার্সন ব্যবহার করা যায়।

```cmd
# উপলব্ধ ভার্সন দেখতে
py -0

# নির্দিষ্ট ভার্সন চালাতে
py -3.10

# ডিফল্ট ভার্সন সেট করতে
py -3.12
```

---

───────────

📝 সারাংশ (Summary)

· Python ইনস্টল করতে python.org থেকে ডাউনলোড করুন
· Windows-এ ইনস্টল করার সময় "Add Python to PATH" চেক করুন
· Mac-এ Homebrew দিয়ে সহজে Python ইনস্টল করা যায়
· Linux-এ apt (Ubuntu) বা dnf (Fedora) দিয়ে Python ইনস্টল করা যায়
· ইনস্টলেশন পরীক্ষা করতে python --version বা python3 --version ব্যবহার করুন
· pip হলো Python-এর প্যাকেজ ম্যানেজার
· Python শেল দিয়ে লাইন বাই লাইন কোড চালানো যায়
· pyenv (Mac/Linux) বা py (Windows) দিয়ে একাধিক ভার্সন ম্যানেজ করা যায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
PATH না যোগ করা ইনস্টলের সময় PATH যোগ করুন
Python 2 ব্যবহার করা Python 3 ব্যবহার করুন
python ব্যবহার করে python3 থাকলে python3 ব্যবহার করুন
pip না থাকলে python -m ensurepip চালান
অ্যাডমিন পারমিশন না থাকা অ্যাডমিন হিসেবে চালান

---

💡 পেশাদার টিপস (Professional Tips)

১. সবসময় Python 3 ব্যবহার করুন: Python 2 আর সাপোর্ট করা হয় না।

২. pyenv ব্যবহার করুন (Mac/Linux): একাধিক Python ভার্সন ম্যানেজ করা সহজ হয়।

৩. Windows-এ PATH চেক করুন: echo %PATH% দিয়ে PATH দেখুন।

৪. ভার্চুয়াল এনভায়রনমেন্ট ব্যবহার করুন: প্রতিটি প্রজেক্টের জন্য আলাদা পরিবেশ তৈরি করুন।

৫. নিয়মিত আপডেট করুন: pip install --upgrade pip দিয়ে pip আপডেট রাখুন।

---

🏋️ ব্যায়াম (Exercises)

১. আপনার কম্পিউটারে Python ইনস্টল করুন।

২. Python ভার্সন চেক করুন এবং লিখে রাখুন।

৩. pip ভার্সন চেক করুন।

৪. Python শেলে ৫টি গাণিতিক হিসাব করুন।

৫. "Hello, Django!" প্রিন্ট করে এমন একটি Python ফাইল তৈরি করুন এবং চালান।

৬. Python শেলে একটি ভেরিয়েবল তৈরি করুন এবং তার টাইপ চেক করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Python ইনস্টলেশন চেকার

একটি Python স্ক্রিপ্ট তৈরি করুন যা Python ইনস্টলেশন সঠিক কিনা তা চেক করে।

কী করতে হবে:

১. Python ভার্সন দেখান
২. pip ভার্সন দেখান
৩. Python-এর পাথ দেখান
৪. sys প্ল্যাটফর্ম দেখান
৫. সব তথ্য সুন্দরভাবে প্রিন্ট করুন

```python
import sys
import platform
import subprocess

print("=" * 50)
print("Python Installation Checker")
print("=" * 50)
print(f"Python Version: {sys.version}")
print(f"Python Executable: {sys.executable}")
print(f"Platform: {platform.platform()}")
print(f"Processor: {platform.processor()}")
print("=" * 50)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Python ইনস্টলেশন:

Skillion একটি Django প্রকল্প, তাই Python ইনস্টল করা প্রথম কাজ।

১. Python ভার্সন নির্বাচন:
Skillion-এর জন্য Python 3.10+ প্রয়োজন (Django 5.0+ ব্যবহার করলে)

২. ভার্চুয়াল এনভায়রনমেন্ট:

```bash
python3 -m venv skillion_env
source skillion_env/bin/activate  # Mac/Linux
skillion_env\Scripts\activate     # Windows
```

৩. প্রয়োজনীয় প্যাকেজ ইনস্টল:

```bash
pip install django
pip install djangorestframework
pip install psycopg2-binary  # PostgreSQL
pip install redis
```

৪. Python সঠিকভাবে কাজ করছে কিনা চেক:

```bash
python manage.py runserver
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Python কীভাবে ইনস্টল করবেন?

উত্তর: python.org থেকে লেটেস্ট ভার্সন ডাউনলোড করে ইনস্টলার চালান। Windows-এ "Add Python to PATH" চেক করুন। Mac-এ Homebrew দিয়ে brew install python চালান। Linux-এ sudo apt install python3 (Ubuntu) বা sudo dnf install python3 (Fedora) চালান।

---

প্রশ্ন ২: PATH কী এবং কেন গুরুত্বপূর্ণ?

উত্তর: PATH হলো একটি সিস্টেম ভেরিয়েবল যা বলে কোন ফোল্ডারে কমান্ড খোঁজতে হবে। PATH-এ Python যোগ করলে যেকোনো জায়গা থেকে python কমান্ড চালানো যায়।

---

প্রশ্ন ৩: Python 2 এবং Python 3-এর মধ্যে পার্থক্য কী?

উত্তর: Python 3 Python 2-এর থেকে উন্নত। সিনট্যাক্সে পরিবর্তন আছে (যেমন print ফাংশন), স্ট্রিং এনকোডিং পরিবর্তন, এবং Python 2 আর সাপোর্ট করা হয় না।

---

প্রশ্ন ৪: pip কী?

উত্তর: pip হলো Python-এর প্যাকেজ ম্যানেজার। এটি দিয়ে Python প্যাকেজ ইনস্টল, আপডেট, এবং আনইনস্টল করা যায়। যেমন: pip install django

---

প্রশ্ন ৫: Python শেলে কীভাবে কাজ করবেন?

উত্তর: টার্মিনালে python (Windows) বা python3 (Mac/Linux) টাইপ করলে Python শেল খোলে। সেখানে Python কোড টাইপ করলে সাথে সাথে ফলাফল দেখা যায়। exit() বা Ctrl+Z/Ctrl+D দিয়ে বের হতে পারেন।

---

প্রশ্ন ৬: একাধিক Python ভার্সন কীভাবে ম্যানেজ করবেন?

উত্তর: Mac/Linux-এ pyenv ব্যবহার করুন। Windows-এ py কমান্ড ব্যবহার করুন (যেমন: py -3.10)। অথবা প্রতিটি প্রজেক্টের জন্য ভার্চুয়াল এনভায়রনমেন্ট তৈরি করুন।

---

প্রশ্ন ৭: Python ইনস্টলেশন সফল হয়েছে কিনা কীভাবে চেক করবেন?

উত্তর: টার্মিনালে python --version (Windows) বা python3 --version (Mac/Linux) চালান। যদি Python ভার্সন দেখায়, তাহলে ইনস্টলেশন সফল।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 9 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ১০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই