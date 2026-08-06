অধ্যায় ৩১: Python Virtual Environment

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Context Managers সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Virtual Environment (ভার্চুয়াল এনভায়রনমেন্ট) সম্পর্কে জানবো। Virtual Environment হলো Python-এর একটি অত্যন্ত গুরুত্বপূর্ণ টুল যা প্রকল্প-নির্ভর (Project-specific) ডিপেন্ডেন্সি ম্যানেজমেন্ট করতে সাহায্য করে। Django প্রকল্পে Virtual Environment ব্যবহার করা অত্যাবশ্যক।

এই অধ্যায়ে আমরা Python-এর Virtual Environment সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Virtual Environment কী এবং কেন এটি দরকার
• Virtual Environment তৈরি করা (venv)
• Virtual Environment সক্রিয় করা (Activate)
• Virtual Environment নিষ্ক্রিয় করা (Deactivate)
• pip ব্যবহার করে প্যাকেজ ইনস্টল করা
• requirements.txt ফাইল
• Virtual Environment ডিলিট করা
• Virtual Environment-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩১.১ Virtual Environment কী?

৩১.১.১ Virtual Environment-এর সংজ্ঞা

Virtual Environment (ভার্চুয়াল এনভায়রনমেন্ট) হলো Python-এর একটি আলাদা (Isolated) পরিবেশ যেখানে আপনি একটি নির্দিষ্ট প্রকল্পের জন্য প্যাকেজ ইনস্টল করতে পারেন। এটি গ্লোবাল (Global) Python ইনস্টলেশন থেকে আলাদা।

সহজ ভাষায়: Virtual Environment হলো একটি আলাদা ঘর যেখানে আপনি আপনার প্রকল্পের জন্য আলাদা জিনিসপত্র (প্যাকেজ) রাখতে পারেন। অন্য প্রকল্পের সাথে কোনো সম্পর্ক নেই।

৩১.১.২ Virtual Environment-এর সাদৃশ্য (Analogy)

Virtual Environment বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার বাড়িতে একাধিক ঘর আছে। প্রতিটি ঘরে আলাদা আসবাবপত্র আছে। একটি ঘরে বসার ঘরের আসবাব, আরেকটি ঘরে শোয়ার ঘরের আসবাব। আপনি যখন কোনো ঘরে যান, আপনি সেই ঘরের আসবাবপত্র ব্যবহার করেন।

Virtual Environment ঠিক তেমনই—প্রতিটি প্রকল্পের জন্য আলাদা পরিবেশ, আলাদা প্যাকেজ।

৩১.১.৩ কেন Virtual Environment দরকার?

Virtual Environment দরকার কারণ:

১. প্রকল্প-নির্ভর ডিপেন্ডেন্সি: বিভিন্ন প্রকল্পের বিভিন্ন ভার্সনের প্যাকেজ দরকার হতে পারে।

২. কনফ্লিক্ট এড়ানো: এক প্রকল্পে Django ৪.০, অন্য প্রকল্পে Django ৩.২ ব্যবহার করতে পারেন।

৩. ক্লিন ইনস্টলেশন: গ্লোবাল Python ইনস্টলেশন নোংরা হয় না।

৪. সহজ শেয়ারিং: requirements.txt দিয়ে ডিপেন্ডেন্সি শেয়ার করা যায়।

৫. ডিপ্লয়মেন্ট: প্রোডাকশনে সহজে ডিপ্লয় করা যায়।

---

৩১.2 Virtual Environment তৈরি করা (venv)

৩১.২.১ venv মডিউল

Python ৩.৩+ এ venv মডিউল বিল্ট-ইন থাকে। এটি Virtual Environment তৈরি করে।

```bash
# Virtual Environment তৈরি
python -m venv myenv

# অথবা
python3 -m venv myenv

# Windows
py -m venv myenv
```

৩১.২.২ Virtual Environment-এর স্ট্রাকচার

```
myenv/                     # Virtual Environment Folder
├── bin/                   # Scripts (Mac/Linux)
│   ├── activate           # Activation Script
│   ├── python             # Python Interpreter
│   └── pip                # pip
├── Scripts/               # Scripts (Windows)
│   ├── activate           # Activation Script
│   ├── python.exe         # Python Interpreter
│   └── pip.exe            # pip
├── lib/                   # Libraries (Mac/Linux)
│   └── python3.x/
│       └── site-packages/ # Installed Packages
├── Lib/                   # Libraries (Windows)
│   └── site-packages/     # Installed Packages
└── pyvenv.cfg             # Configuration
```

৩১.২.3 Virtual Environment তৈরি করার লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python -m venv myenv
─────────────────────────────────

🔍 উদ্দেশ্য: Virtual Environment তৈরি করার জন্য
⚙️ কী করে: myenv ফোল্ডারে Virtual Environment তৈরি করে
⚠️ না থাকলে: Virtual Environment থাকত না

───────────
Word 1: python
━━━━━━━━━━━━━━━━
অর্থ: Python Interpreter
উদ্দেশ্য: Python কমান্ড চালানোর জন্য

───────────
Word 2: -m
━━━━━━━━━━━━━━━
অর্থ: Module Run
উদ্দেশ্য: একটি Module চালানোর জন্য
Grammar: python -m module_name

───────────
Word 3: venv
━━━━━━━━━━━━━━━
অর্থ: Virtual Environment Module
উদ্দেশ্য: Virtual Environment তৈরি করার জন্য

───────────
Word 4: myenv
━━━━━━━━━━━━━━━
অর্থ: Environment-এর নাম
উদ্দেশ্য: Virtual Environment শনাক্ত করার জন্য

---

৩১.3 Virtual Environment সক্রিয় করা (Activate)

৩১.৩.১ Windows-এ Activate

```bash
# Command Prompt
myenv\Scripts\activate

# PowerShell
myenv\Scripts\Activate.ps1

# Git Bash
source myenv/Scripts/activate
```

৩১.৩.২ Mac/Linux-এ Activate

```bash
source myenv/bin/activate
```

৩১.৩.3 Activate করার পর

```bash
# Activate করার পর প্রম্পট পরিবর্তন হয়
(myenv) C:\Users\username>

# Python ভার্সন চেক
python --version

# pip ভার্সন চেক
pip --version

# ইনস্টল করা প্যাকেজ দেখতে
pip list
```

৩১.৩.4 Activate-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: myenv\Scripts\activate (Windows)
─────────────────────────────────────────────

🔍 উদ্দেশ্য: Virtual Environment সক্রিয় করার জন্য
⚙️ কী করে: Virtual Environment-এর Python এবং pip ব্যবহারের জন্য সেট করে
⚠️ না থাকলে: গ্লোবাল Python ব্যবহার হতো

───────────
Command: source myenv/bin/activate (Mac/Linux)
───────────────────────────────────────────────────

🔍 উদ্দেশ্য: Virtual Environment সক্রিয় করার জন্য
⚙️ কী করে: Virtual Environment-এর Python এবং pip ব্যবহারের জন্য সেট করে

───────────
Word 1: source
━━━━━━━━━━━━━━━━
অর্থ: সোর্স
উদ্দেশ্য: স্ক্রিপ্ট চালানোর জন্য (Mac/Linux)

───────────
Word 2: myenv/bin/activate
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Activation Script-এর পাথ
উদ্দেশ্য: Virtual Environment সক্রিয় করার স্ক্রিপ্ট

---

৩১.4 Virtual Environment নিষ্ক্রিয় করা (Deactivate)

৩১.৪.১ Deactivate

```bash
# Virtual Environment থেকে বের হওয়া
deactivate
```

৩১.৪.2 Deactivate করার পর

```bash
# Deactivate করার পর প্রম্পট স্বাভাবিক হয়
C:\Users\username>

# গ্লোবাল Python ব্যবহার হয়
python --version
```

---

৩১.5 pip ব্যবহার করে প্যাকেজ ইনস্টল করা

৩১.৫.১ pip install

```bash
# Virtual Environment সক্রিয় থাকা অবস্থায়
pip install django
pip install djangorestframework
pip install psycopg2-binary

# নির্দিষ্ট ভার্সন
pip install django==4.2.0

# আপগ্রেড
pip install --upgrade django

# ফ্রিজ (বর্তমান প্যাকেজ দেখতে)
pip freeze
```

৩১.৫.২ requirements.txt

```bash
# requirements.txt তৈরি
pip freeze > requirements.txt

# requirements.txt থেকে ইনস্টল
pip install -r requirements.txt
```

৩১.৫.3 requirements.txt-এর উদাহরণ

```
Django==4.2.0
djangorestframework==3.14.0
psycopg2-binary==2.9.6
python-dotenv==1.0.0
celery==5.3.1
redis==4.5.4
```

৩১.৫.4 pip-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: pip install django
─────────────────────────────────

🔍 উদ্দেশ্য: Django প্যাকেজ ইনস্টল করার জন্য
⚙️ কী করে: Django-এর লেটেস্ট ভার্সন ডাউনলোড ও ইনস্টল করে
⚠️ না থাকলে: Django ইনস্টল হতো না

───────────
Word 1: pip
━━━━━━━━━━━━━━━
অর্থ: Python Package Manager
উদ্দেশ্য: প্যাকেজ ইনস্টল/আনইনস্টল করার জন্য

───────────
Word 2: install
━━━━━━━━━━━━━━━━━
অর্থ: ইনস্টল করা
উদ্দেশ্য: প্যাকেজ ইনস্টল করার জন্য

───────────
Word 3: django
━━━━━━━━━━━━━━━━
অর্থ: প্যাকেজের নাম
উদ্দেশ্য: কোন প্যাকেজ ইনস্টল করতে হবে তা নির্ধারণ করে

───────────
Command: pip freeze > requirements.txt
────────────────────────────────────────────

🔍 উদ্দেশ্য: সমস্ত প্যাকেজের তালিকা তৈরি করার জন্য
⚙️ কী করে: ইনস্টল করা প্যাকেজের নাম ও ভার্সন ফাইলে সংরক্ষণ করে
⚠️ না থাকলে: ডিপেন্ডেন্সি তালিকা থাকত না

───────────
Word 1: pip freeze
━━━━━━━━━━━━━━━━━━
অর্থ: প্যাকেজের তালিকা দেখায়
উদ্দেশ্য: ইনস্টল করা প্যাকেজ দেখানোর জন্য

───────────
Word 2: > requirements.txt
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: আউটপুট ফাইলে লেখে
উদ্দেশ্য: ফাইলে সংরক্ষণ করার জন্য

---

৩১.6 Virtual Environment ডিলিট করা

৩১.৬.১ ডিলিট করার পদ্ধতি

```bash
# প্রথমে Deactivate
deactivate

# ফোল্ডার ডিলিট
# Windows
rmdir /s myenv

# Mac/Linux
rm -rf myenv
```

৩১.৬.2 কেন ডিলিট করবেন?

· প্রোজেক্ট শেষ হলে
· Environment নষ্ট হলে
· নতুন Environment তৈরি করতে চাইলে

---

৩১.7 Virtual Environment-এর ব্যবহারিক উদাহরণ

৩১.৭.১ নতুন Django প্রোজেক্ট শুরু করা

```bash
# ১. Virtual Environment তৈরি
python -m venv myenv

# ২. Activate
# Windows
myenv\Scripts\activate
# Mac/Linux
source myenv/bin/activate

# ৩. Django ইনস্টল
pip install django

# ৪. Django প্রোজেক্ট তৈরি
django-admin startproject myproject

# ৫. requirements.txt তৈরি
pip freeze > requirements.txt

# ৬. কাজ শেষে Deactivate
deactivate
```

৩১.৭.২ বিদ্যমান প্রোজেক্ট চালানো

```bash
# ১. Virtual Environment তৈরি
python -m venv myenv

# ২. Activate
# Windows
myenv\Scripts\activate
# Mac/Linux
source myenv/bin/activate

# ৩. প্রয়োজনীয় প্যাকেজ ইনস্টল
pip install -r requirements.txt

# ৪. প্রোজেক্ট চালানো
python manage.py runserver
```

৩১.৭.3 Virtual Environment Script

```bash
# setup.sh (Mac/Linux)
#!/bin/bash
echo "Setting up Python Virtual Environment..."

# Virtual Environment তৈরি
python3 -m venv venv

# Activate
source venv/bin/activate

# প্যাকেজ ইনস্টল
pip install -r requirements.txt

echo "Virtual Environment setup complete!"
echo "To activate: source venv/bin/activate"

# setup.bat (Windows)
@echo off
echo Setting up Python Virtual Environment...

REM Virtual Environment তৈরি
python -m venv venv

REM Activate
call venv\Scripts\activate

REM প্যাকেজ ইনস্টল
pip install -r requirements.txt

echo Virtual Environment setup complete!
echo To activate: venv\Scripts\activate
```

---

৩১.8 Common Mistakes

৩১.৮.১ সাধারণ ভুল

ভুল সঠিক পদ্ধতি
Virtual Environment না ব্যবহার করা সবসময় Virtual Environment ব্যবহার করুন
Git-এ venv ফোল্ডার যোগ করা .gitignore-এ যোগ করুন
Activate করতে ভুলে যাওয়া কাজ শুরু করার আগে Activate করুন
Deactivate করতে ভুলে যাওয়া কাজ শেষে Deactivate করুন
Global Python ব্যবহার করা Virtual Environment-এর Python ব্যবহার করুন

৩১.৮.2 .gitignore-এ যোগ করুন

```
# .gitignore
venv/
myenv/
env/
.env/
*.pyc
__pycache__/
*.log
*.db
*.sqlite3
```

---

───────────

📝 সারাংশ (Summary)

· Virtual Environment হলো Python-এর আলাদা পরিবেশ
· python -m venv myenv Virtual Environment তৈরি করে
· Activate: source myenv/bin/activate (Mac/Linux), myenv\Scripts\activate (Windows)
· Deactivate: deactivate
· pip install প্যাকেজ ইনস্টল করে
· pip freeze > requirements.txt ডিপেন্ডেন্সি তালিকা তৈরি করে
· pip install -r requirements.txt ডিপেন্ডেন্সি ইনস্টল করে
· Delete: rm -rf myenv (Mac/Linux), rmdir /s myenv (Windows)

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Virtual Environment না ব্যবহার সবসময় ব্যবহার করুন
Git-এ venv যোগ .gitignore-এ যোগ করুন
Activate ভুলে যাওয়া কাজ শুরু করার আগে Activate
Deactivate ভুলে যাওয়া কাজ শেষে Deactivate
Global Python ব্যবহার Virtual Environment-এর Python

---

💡 পেশাদার টিপস (Professional Tips)

১. প্রতিটি প্রোজেক্টের জন্য আলাদা Virtual Environment: এক প্রোজেক্টের Environment অন্য প্রোজেক্টে ব্যবহার করবেন না।

২. requirements.txt আপডেট রাখুন: নতুন প্যাকেজ ইনস্টল করলে pip freeze > requirements.txt চালান।

৩. .gitignore-এ venv যোগ করুন: Virtual Environment ফোল্ডার Git-এ যাবে না।

৪. Python ভার্সন উল্লেখ করুন: requirements.txt-এ Python ভার্সন উল্লেখ করুন।

```
# requirements.txt
Django==4.2.0
djangorestframework==3.14.0
# Python 3.10+
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি Virtual Environment তৈরি করুন।

২. Virtual Environment সক্রিয় করুন।

৩. Django ইনস্টল করুন।

৪. requirements.txt তৈরি করুন।

৫. Virtual Environment নিষ্ক্রিয় করুন।

৬. Virtual Environment ডিলিট করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: এনভায়রনমেন্ট সেটআপ স্ক্রিপ্ট

```bash
# setup.sh (Mac/Linux)
#!/bin/bash

echo "========================================="
echo "Django Project Environment Setup"
echo "========================================="

# Check Python
if ! command -v python3 &> /dev/null; then
    echo "Python3 is not installed!"
    exit 1
fi

echo "Python version: $(python3 --version)"

# Create Virtual Environment
if [ ! -d "venv" ]; then
    echo "Creating virtual environment..."
    python3 -m venv venv
else
    echo "Virtual environment already exists."
fi

# Activate
echo "Activating virtual environment..."
source venv/bin/activate

# Install packages
if [ -f "requirements.txt" ]; then
    echo "Installing packages from requirements.txt..."
    pip install -r requirements.txt
else
    echo "No requirements.txt found."
    echo "Creating requirements.txt..."
    echo "Django==4.2.0" > requirements.txt
    echo "djangorestframework==3.14.0" >> requirements.txt
    pip install -r requirements.txt
fi

# Create Django project
if [ ! -d "myproject" ]; then
    echo "Creating Django project..."
    django-admin startproject myproject
else
    echo "Django project already exists."
fi

echo "========================================="
echo "Setup Complete!"
echo "========================================="
echo "To activate: source venv/bin/activate"
echo "To run: cd myproject && python manage.py runserver"
```

```batch
REM setup.bat (Windows)
@echo off

echo =========================================
echo Django Project Environment Setup
echo =========================================

REM Check Python
python --version >nul 2>&1
if errorlevel 1 (
    echo Python is not installed!
    exit /b 1
)

echo Python version: 
python --version

REM Create Virtual Environment
if not exist "venv" (
    echo Creating virtual environment...
    python -m venv venv
) else (
    echo Virtual environment already exists.
)

REM Activate
echo Activating virtual environment...
call venv\Scripts\activate

REM Install packages
if exist "requirements.txt" (
    echo Installing packages from requirements.txt...
    pip install -r requirements.txt
) else (
    echo No requirements.txt found.
    echo Creating requirements.txt...
    echo Django==4.2.0 > requirements.txt
    echo djangorestframework==3.14.0 >> requirements.txt
    pip install -r requirements.txt
)

REM Create Django project
if not exist "myproject" (
    echo Creating Django project...
    django-admin startproject myproject
) else (
    echo Django project already exists.
)

echo =========================================
echo Setup Complete!
echo =========================================
echo To activate: venv\Scripts\activate
echo To run: cd myproject && python manage.py runserver
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Virtual Environment:

Skillion একটি Django প্রকল্প। Virtual Environment ব্যবহারের ধাপ:

১. Environment তৈরি:

```bash
python -m venv skillion_env
```

২. Activate:

```bash
# Windows
skillion_env\Scripts\activate
# Mac/Linux
source skillion_env/bin/activate
```

৩. প্রয়োজনীয় প্যাকেজ ইনস্টল:

```bash
pip install django==4.2.0
pip install djangorestframework==3.14.0
pip install psycopg2-binary==2.9.6
pip install python-dotenv==1.0.0
pip install celery==5.3.1
pip install redis==4.5.4
```

৪. requirements.txt:

```
Django==4.2.0
djangorestframework==3.14.0
psycopg2-binary==2.9.6
python-dotenv==1.0.0
celery==5.3.1
redis==4.5.4
django-cors-headers==4.0.0
django-debug-toolbar==4.0.0
```

৫. .gitignore:

```
# Virtual Environment
skillion_env/
venv/
env/

# Python
__pycache__/
*.pyc
*.pyo
*.pyd

# Database
*.db
*.sqlite3

# Logs
*.log

# Environment Variables
.env
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Virtual Environment কী?

উত্তর: Virtual Environment হলো Python-এর একটি আলাদা পরিবেশ যেখানে আপনি একটি নির্দিষ্ট প্রকল্পের জন্য প্যাকেজ ইনস্টল করতে পারেন। এটি গ্লোবাল Python ইনস্টলেশন থেকে আলাদা।

---

প্রশ্ন ২: Virtual Environment কেন ব্যবহার করবেন?

উত্তর: বিভিন্ন প্রকল্পের বিভিন্ন ভার্সনের প্যাকেজ দরকার হতে পারে, কনফ্লিক্ট এড়ানো যায়, ক্লিন ইনস্টলেশন থাকে, এবং সহজে ডিপ্লয় করা যায়।

---

প্রশ্ন ৩: Virtual Environment কীভাবে তৈরি করবেন?

উত্তর: python -m venv myenv কমান্ড দিয়ে। এটি myenv ফোল্ডারে Virtual Environment তৈরি করে।

---

প্রশ্ন ৪: Virtual Environment কীভাবে সক্রিয় করবেন?

উত্তর: Windows-এ myenv\Scripts\activate, Mac/Linux-এ source myenv/bin/activate।

---

প্রশ্ন ৫: requirements.txt কী?

উত্তর: requirements.txt হলো একটি ফাইল যাতে সমস্ত প্যাকেজের নাম ও ভার্সন লেখা থাকে। pip freeze > requirements.txt দিয়ে তৈরি করা যায়।

---

প্রশ্ন ৬: Virtual Environment কীভাবে ডিলিট করবেন?

উত্তর: প্রথমে deactivate করুন, তারপর ফোল্ডার ডিলিট করুন: rm -rf myenv (Mac/Linux) বা rmdir /s myenv (Windows)।

---

প্রশ্ন ৭: .gitignore-এ কেন Virtual Environment যোগ করবেন?

উত্তর: Virtual Environment বড় ফোল্ডার এবং এটি Git-এ যোগ করার দরকার নেই। অন্য ডেভেলপাররা নিজেরা তৈরি করবে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 31 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই