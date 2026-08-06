অধ্যায় ৩৩: Installing Django

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে Python-এর মৌলিক বিষয়গুলো এবং pip সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Django ইনস্টল করা শিখবো। Django ইনস্টল করা খুবই সহজ—শুধু একটি কমান্ড। কিন্তু এর পেছনের প্রতিটি ধাপ, প্রতিটি শব্দ, এবং প্রতিটি কাজ কীভাবে হয়—তা বিস্তারিত জানবো।

এই অধ্যায়ে আমরা Django ইনস্টল করার সম্পূর্ণ প্রক্রিয়া জানবো—একেবারে শূন্য থেকে, লাইন বাই লাইন, শব্দ বাই শব্দ।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Django ইনস্টল করার পূর্বে কী কী দরকার
• Virtual Environment তৈরি করা (পুনরালোচনা)
• pip দিয়ে Django ইনস্টল করা
• Django ইনস্টলেশন যাচাই করা
• Django-এর ভার্সন চেক করা
• Django ইনস্টলেশনের সমস্যা ও সমাধান
• Django ইনস্টলেশনের বিকল্প পদ্ধতি
• Django ইনস্টলেশনের ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩৩.১ Django ইনস্টল করার পূর্বে

৩৩.১.১ কী কী দরকার?

Django ইনস্টল করার আগে নিচের জিনিসগুলো থাকতে হবে:

প্রয়োজনীয়তা বিবরণ
Python Python ৩.৮ বা তার বেশি (Django ৪.২+ এর জন্য)
pip Python প্যাকেজ ম্যানেজার
Virtual Environment (অপশনাল কিন্তু প্রস্তাবিত)
ইন্টারনেট সংযোগ PyPI থেকে ডাউনলোডের জন্য

৩৩.১.২ Python ভার্সন চেক করা

```bash
# Python ভার্সন চেক
python --version

# অথবা
python3 --version

# আউটপুট (সঠিক হলে):
# Python 3.10.12

# Python 3.8+ হলে Django ৪.২+ কাজ করবে
```

৩৩.১.৩ pip ভার্সন চেক করা

```bash
# pip ভার্সন চেক
pip --version

# অথবা
pip3 --version

# আউটপুট (সঠিক হলে):
# pip 23.2.1 from /path/to/site-packages/pip (python 3.10)
```

---

৩৩.2 Virtual Environment তৈরি করা

৩৩.২.১ কেন Virtual Environment?

Virtual Environment ব্যবহার করলে:

· Django গ্লোবাল Python-এ ইনস্টল হয় না
· অন্য প্রোজেক্টের সাথে কনফ্লিক্ট হয় না
· বিভিন্ন প্রোজেক্টে Django-র বিভিন্ন ভার্সন ব্যবহার করা যায়
· সহজে ডিপ্লয় করা যায়

৩৩.২.২ Virtual Environment তৈরি করা

```bash
# Virtual Environment তৈরি
python -m venv djangovenv

# অথবা
python3 -m venv djangovenv
```

৩৩.২.৩ Virtual Environment-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python -m venv djangovenv
───────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Django ইনস্টল করার জন্য একটি আলাদা, আইসোলেটেড পরিবেশ তৈরি করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. djangovenv নামে একটি ফোল্ডার তৈরি করে
2. ফোল্ডারের ভিতরে Python-এর একটি কপি রাখে
3. pip এবং অন্যান্য টুলস কপি করে
4. site-packages ফোল্ডার তৈরি করে (যেখানে প্যাকেজ ইনস্টল হবে)

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Django গ্লোবাল Python-এ ইনস্টল হতো, যা অন্যান্য প্রোজেক্টের সাথে কনফ্লিক্ট করতে পারত।

───────────
Word 1: python
━━━━━━━━━━━━━━━━
অর্থ: Python ইন্টারপ্রেটার
উদ্দেশ্য: Python কমান্ড চালানোর জন্য
Grammar: কমান্ড লাইনে টাইপ করতে হয়

───────────
Word 2: -m
━━━━━━━━━━━━━━━
অর্থ: Module (মডিউল)
উদ্দেশ্য: Python-এর একটি মডিউল রান করার জন্য
Grammar: python -m module_name

───────────
Word 3: venv
━━━━━━━━━━━━━━━
অর্থ: Virtual Environment (ভার্চুয়াল এনভায়রনমেন্ট)
উদ্দেশ্য: Virtual Environment তৈরি করার মডিউল
Grammar: Python-এর বিল্ট-ইন মডিউল

───────────
Word 4: djangovenv
━━━━━━━━━━━━━━━━━━━
অর্থ: Environment-এর নাম
উদ্দেশ্য: Virtual Environment শনাক্ত করার জন্য
Grammar: যেকোনো বৈধ নাম হতে পারে

৩৩.২.4 Virtual Environment সক্রিয় করা

```bash
# Windows
djangovenv\Scripts\activate

# Mac/Linux
source djangovenv/bin/activate
```

৩৩.২.5 Virtual Environment সক্রিয় করার লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: source djangovenv/bin/activate (Mac/Linux)
────────────────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Virtual Environment সক্রিয় করার জন্য, যাতে Django এবং অন্যান্য প্যাকেজ এই Environment-এ ইনস্টল হয়।

⚙️ এই কমান্ড কী করে (What this command does):

1. PATH ভেরিয়েবল পরিবর্তন করে (Virtual Environment-এর Python ব্যবহারের জন্য)
2. VIRTUAL_ENV ভেরিয়েবল সেট করে
3. প্রম্পট পরিবর্তন করে (যেমন: (djangovenv) user@host:~$)

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Django গ্লোবাল Python-এ ইনস্টল হতো।

───────────
Word 1: source
━━━━━━━━━━━━━━━━
অর্থ: সোর্স (উৎস)
উদ্দেশ্য: একটি স্ক্রিপ্ট চালানোর জন্য (Mac/Linux)
Grammar: source script_name

───────────
Word 2: djangovenv/bin/activate
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Activation স্ক্রিপ্টের পাথ
উদ্দেশ্য: Virtual Environment সক্রিয় করার স্ক্রিপ্ট
Grammar: Virtual Environment-এর ফোল্ডারের ভিতরে থাকে

───────────
Command: djangovenv\Scripts\activate (Windows)
───────────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Windows-এ Virtual Environment সক্রিয় করার জন্য।

───────────
Word 1: djangovenv\Scripts\activate
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Activation স্ক্রিপ্টের পাথ (Windows)
উদ্দেশ্য: Virtual Environment সক্রিয় করার স্ক্রিপ্ট

---

৩৩.3 pip দিয়ে Django ইনস্টল করা

৩৩.৩.১ Django ইনস্টল

```bash
# Django ইনস্টল (সর্বশেষ স্থিতিশীল ভার্সন)
pip install django

# অথবা নির্দিষ্ট ভার্সন
pip install django==4.2.0

# অথবা লেটেস্ট প্রি-রিলিজ
pip install --pre django
```

৩৩.৩.২ Django ইনস্টল করার লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: pip install django
─────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Django ফ্রেমওয়ার্ক ইনস্টল করার জন্য, যাতে Django প্রকল্প তৈরি ও চালানো যায়।

⚙️ এই কমান্ড কী করে (What this command does):

1. PyPI (Python Package Index) থেকে Django-র সর্বশেষ ভার্সন খোঁজে
2. Django-র ডিপেন্ডেন্সি (asgiref, sqlparse, ইত্যাদি) চেক করে
3. Django এবং তার ডিপেন্ডেন্সি ডাউনলোড করে
4. site-packages ফোল্ডারে ইনস্টল করে
5. ইনস্টলেশন সফল হলে মেসেজ দেখায়

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Django ইনস্টল হতো না, এবং Django প্রকল্প তৈরি করা যেত না।

🧠 Internal Django Behaviour:

1. pip PyPI-তে django প্যাকেজ খোঁজে
2. https://pypi.org/project/django/ থেকে মেটাডেটা ডাউনলোড করে
3. লেটেস্ট ভার্সন চেক করে (সর্বশেষ stable release)
4. ডিপেন্ডেন্সি রেজলভ করে (asgiref, sqlparse, tzdata)
5. wheel ফরম্যাটে ডাউনলোড করে (যদি পাওয়া যায়)
6. Python-এর site-packages ডিরেক্টরিতে ইনস্টল করে
7. .dist-info ফোল্ডার তৈরি করে (মেটাডেটা সংরক্ষণের জন্য)

🐍 Internal Python Behaviour:

1. pip Python-এর importlib ব্যবহার করে প্যাকেজ লোড করে
2. sys.path-এ নতুন প্যাকেজ যোগ করে
3. Python-এর site মডিউল প্যাকেজ লোড করে
4. __pycache__ ফোল্ডার তৈরি করে (bytecode সংরক্ষণের জন্য)

💼 Real Project Usage:
Skillion Project-এ Django ইনস্টল করার পর:

1. django-admin startproject skillion দিয়ে প্রকল্প তৈরি করা হয়
2. python manage.py runserver দিয়ে সার্ভার চালানো হয়
3. Models, Views, Templates তৈরি করা হয়
4. Database migrations চালানো হয়

───────────
Word 1: pip
━━━━━━━━━━━━━━━
অর্থ: Python Package Manager
উদ্দেশ্য: Python প্যাকেজ ইনস্টল করার জন্য
Grammar: pip [command] [options]

───────────
Word 2: install
━━━━━━━━━━━━━━━━━
অর্থ: ইনস্টল করা
উদ্দেশ্য: প্যাকেজ ইনস্টল করার জন্য
Grammar: pip install package_name

───────────
Word 3: django
━━━━━━━━━━━━━━━━
অর্থ: Django ফ্রেমওয়ার্ক
উদ্দেশ্য: কোন প্যাকেজ ইনস্টল করতে হবে তা নির্ধারণ করে
Grammar: প্যাকেজের নাম (PyPI-তে django নামে আছে)

৩৩.৩.3 Django ইনস্টল করার সময় কী হয়?

```
Step 1: pip PyPI-তে সংযোগ করে
        ↓
Step 2: Django-র মেটাডেটা ডাউনলোড করে
        ↓
Step 3: Django-র ডিপেন্ডেন্সি চেক করে
        (asgiref, sqlparse, tzdata)
        ↓
Step 4: Django এবং ডিপেন্ডেন্সি ডাউনলোড করে
        ↓
Step 5: site-packages ফোল্ডারে ইনস্টল করে
        ↓
Step 6: Entry points তৈরি করে (django-admin)
        ↓
Step 7: ইনস্টলেশন সফল হলে মেসেজ দেখায়
```

৩৩.৩.4 Django ইনস্টলেশন আউটপুট

```
Collecting django
  Downloading Django-4.2.0-py3-none-any.whl (8.0 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 8.0/8.0 MB 5.2 MB/s eta 0:00:00
Collecting asgiref>=3.6.0
  Downloading asgiref-3.6.0-py3-none-any.whl (23 kB)
Collecting sqlparse>=0.3.1
  Downloading sqlparse-0.4.4-py3-none-any.whl (41 kB)
Collecting tzdata
  Downloading tzdata-2023.3-py2.py3-none-any.whl (341 kB)
Installing collected packages: tzdata, sqlparse, asgiref, django
Successfully installed asgiref-3.6.0 django-4.2.0 sqlparse-0.4.4 tzdata-2023.3
```

৩৩.৩.5 ইনস্টলেশন আউটপুট-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: Collecting django
─────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django প্যাকেজ ডাউনলোড করা শুরু হচ্ছে জানানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
pip PyPI থেকে Django প্যাকেজ ডাউনলোড করা শুরু করে।

🧠 Internal Behaviour:
pip https://pypi.org/pypi/django/json থেকে Django-র তথ্য নিয়ে আসে।

───────────
Line 2: Downloading Django-4.2.0-py3-none-any.whl
───────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django-র Wheel ফাইল ডাউনলোড হচ্ছে জানানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
Django-র প্রি-বিল্ট Wheel ফাইল ডাউনলোড করে।

🧠 Internal Behaviour:

· -py3 মানে Python 3 এর জন্য
· -none-any মানে প্ল্যাটফর্ম-স্বাধীন
· .whl মানে Wheel ফরম্যাট

───────────
Line 3: Collecting asgiref>=3.6.0
──────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django-র ডিপেন্ডেন্সি asgiref ডাউনলোড করা হচ্ছে জানানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
asgiref প্যাকেজ (ASGI ইন্টারফেসের জন্য) ডাউনলোড করা শুরু করে।

🧠 Internal Behaviour:
pip Django-র setup.py বা pyproject.toml থেকে ডিপেন্ডেন্সি পড়ে।

───────────
Line 4: Successfully installed ...
─────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ইনস্টলেশন সফল হয়েছে জানানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
ইনস্টল করা প্যাকেজের নাম ও ভার্সন দেখায়।

---

৩৩.4 Django ইনস্টলেশন যাচাই করা

৩৩.৪.১ Django ভার্সন চেক করা

```bash
# Django ভার্সন চেক
python -m django --version

# অথবা
django-admin --version

# অথবা Python শেলে
python -c "import django; print(django.get_version())"
```

৩৩.৪.২ Django ভার্সন চেক করার লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python -m django --version
────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Django সঠিকভাবে ইনস্টল হয়েছে এবং কোন ভার্সন ইনস্টল হয়েছে তা চেক করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. django মডিউল ইম্পোর্ট করে
2. __version__ অ্যাট্রিবিউট পড়ে
3. ভার্সন নাম্বার প্রিন্ট করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Django ইনস্টল হয়েছে কিনা জানা যেত না।

🧠 Internal Django Behaviour:

1. django/__init__.py ফাইলে __version__ সংজ্ঞায়িত থাকে
2. get_version() ফাংশন ভার্সন স্ট্রিং তৈরি করে
3. django-admin স্ক্রিপ্ট django.core.management থেকে ইম্পোর্ট করে

───────────
Word 1: python -m django
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django মডিউল চালানো
উদ্দেশ্য: Django-র মডিউল রান করার জন্য

───────────
Word 2: --version
━━━━━━━━━━━━━━━━━━
অর্থ: ভার্সন দেখানোর অপশন
উদ্দেশ্য: Django-র ভার্সন দেখানোর জন্য

৩৩.৪.3 Python শেলে Django চেক করা

```python
# Python শেলে
>>> import django
>>> django.get_version()
'4.2.0'
>>> print(django.__version__)
4.2.0
```

৩৩.৪.4 Django ইনস্টলেশন যাচাই করার অন্যান্য পদ্ধতি

```bash
# pip list এ Django দেখতে
pip list | grep django

# pip freeze এ Django দেখতে
pip freeze | grep django

# pip show দিয়ে Django তথ্য দেখতে
pip show django
```

---

৩৩.5 Django ইনস্টলেশনের সমস্যা ও সমাধান

৩৩.৫.১ সাধারণ সমস্যা

সমস্যা কারণ সমাধান
pip: command not found pip ইনস্টল নেই python -m ensurepip
Django not found Django ইনস্টল নেই pip install django
Permission denied পারমিশন সমস্যা Virtual Environment ব্যবহার করুন
Version conflict ভার্সন কনফ্লিক্ট নির্দিষ্ট ভার্সন ইনস্টল করুন
SSL Certificate Error SSL সমস্যা --trusted-host ব্যবহার করুন

৩৩.৫.2 সমস্যা সমাধানের উদাহরণ

```bash
# SSL Certificate Error সমাধান
pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org django

# Permission Error সমাধান
pip install --user django

# Proxy সমস্যা সমাধান
pip install --proxy http://user:pass@proxy:port django

# পুরনো pip আপগ্রেড
pip install --upgrade pip
```

৩৩.৫.3 Django ইনস্টলেশন সমস্যার লাইন-বাই-লাইন ব্যাখ্যা

───────────
Error: pip: command not found
─────────────────────────────────

🔍 এরর কেন হয় (Why this error occurs):
pip ইনস্টল নেই অথবা PATH-এ নেই।

⚙️ কী করে (What to do):
python -m ensurepip দিয়ে pip ইনস্টল করুন।

⚠️ সমাধান না করলে কী হতো:
Django ইনস্টল করা যেত না।

───────────
Error: Permission denied
────────────────────────────

🔍 এরর কেন হয় (Why this error occurs):
গ্লোবাল Python-এ ইনস্টল করার পারমিশন নেই।

⚙️ কী করে (What to do):
Virtual Environment ব্যবহার করুন অথবা --user ফ্ল্যাগ ব্যবহার করুন।

⚠️ সমাধান না করলে কী হতো:
Django ইনস্টল হতো না।

---

৩৩.6 Django ইনস্টলেশনের বিকল্প পদ্ধতি

৩৩.৬.১ Git থেকে ইনস্টল

```bash
# Git থেকে ডেভেলপমেন্ট ভার্সন ইনস্টল
pip install git+https://github.com/django/django.git

# নির্দিষ্ট ব্রাঞ্চ
pip install git+https://github.com/django/django.git@main
```

৩৩.৬.2 Wheel ফাইল থেকে ইনস্টল

```bash
# ডাউনলোড
pip download django

# Wheel থেকে ইনস্টল
pip install Django-4.2.0-py3-none-any.whl
```

৩৩.৬.3 Source থেকে ইনস্টল

```bash
# Clone
git clone https://github.com/django/django.git
cd django

# ইনস্টল
python setup.py install
```

---

৩৩.7 Django ইনস্টলেশনের ব্যবহারিক উদাহরণ

৩৩.৭.১ সম্পূর্ণ Django সেটআপ

```bash
# ১. Python ভার্সন চেক
python --version

# ২. Virtual Environment তৈরি
python -m venv djangovenv

# ৩. Virtual Environment সক্রিয়
# Windows
djangovenv\Scripts\activate
# Mac/Linux
source djangovenv/bin/activate

# ৪. pip আপগ্রেড
pip install --upgrade pip

# ৫. Django ইনস্টল
pip install django==4.2.0

# ৬. Django ভার্সন চেক
python -m django --version

# ৭. Django প্রকল্প তৈরি
django-admin startproject myproject

# ৮. প্রকল্পে যাওয়া
cd myproject

# ৯. Migration
python manage.py migrate

# ১০. সার্ভার চালানো
python manage.py runserver
```

৩৩.৭.2 Django ইনস্টলেশন স্ক্রিপ্ট

```bash
#!/bin/bash
# install_django.sh

echo "========================================="
echo "Django Installation Script"
echo "========================================="

# Python চেক
if ! command -v python3 &> /dev/null; then
    echo "Python3 is not installed!"
    exit 1
fi

echo "Python version: $(python3 --version)"

# Virtual Environment তৈরি
if [ ! -d "djangovenv" ]; then
    echo "Creating virtual environment..."
    python3 -m venv djangovenv
else
    echo "Virtual environment already exists."
fi

# Activate
echo "Activating virtual environment..."
source djangovenv/bin/activate

# pip আপগ্রেড
echo "Upgrading pip..."
pip install --upgrade pip

# Django ইনস্টল
echo "Installing Django..."
pip install django==4.2.0

# Django ভার্সন চেক
echo "Django version: $(python -m django --version)"

echo "========================================="
echo "Django installation complete!"
echo "To activate: source djangovenv/bin/activate"
echo "To create project: django-admin startproject myproject"
echo "========================================="
```

---

───────────

📝 সারাংশ (Summary)

· Django ইনস্টল করতে pip ব্যবহার করা হয়
· Virtual Environment ব্যবহার করা উচিত (প্রস্তাবিত)
· python -m venv djangovenv Virtual Environment তৈরি করে
· source djangovenv/bin/activate (Mac/Linux) বা djangovenv\Scripts\activate (Windows)
· pip install django Django ইনস্টল করে
· pip install django==4.2.0 নির্দিষ্ট ভার্সন ইনস্টল করে
· python -m django --version Django ভার্সন চেক করে
· django-admin startproject নতুন প্রকল্প তৈরি করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Virtual Environment না ব্যবহার Virtual Environment ব্যবহার করুন
pip আপগ্রেড না করা pip install --upgrade pip চালান
গ্লোবাল Python-এ ইনস্টল Virtual Environment-এ ইনস্টল করুন
ভার্সন না চেক করা python -m django --version চালান
Git থেকে ইনস্টল করা (সাধারণত) PyPI থেকে ইনস্টল করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. সর্বশেষ LTS ভার্সন ব্যবহার করুন: Django-র LTS (Long Term Support) ভার্সন ব্যবহার করুন।

```
বর্তমান LTS ভার্সন: Django 4.2.x
```

২. requirements.txt তৈরি করুন: Django ইনস্টল করার পর:

```bash
pip freeze > requirements.txt
```

৩. .gitignore-এ venv যোগ করুন: Virtual Environment ফোল্ডার Git-এ যাবে না।

```
# .gitignore
djangovenv/
venv/
```

---

🏋️ ব্যায়াম (Exercises)

১. Virtual Environment তৈরি করুন djangovenv নামে।

২. Virtual Environment সক্রিয় করুন।

৩. Django ইনস্টল করুন (সর্বশেষ LTS ভার্সন)।

৪. Django ভার্সন চেক করুন।

৫. একটি Django প্রকল্প তৈরি করুন myproject নামে।

৬. Django সার্ভার চালান।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Django ইনস্টলেশন ভেরিফায়ার

```python
# verify_django.py
import subprocess
import sys
import importlib

def check_python():
    """Python ভার্সন চেক"""
    version = sys.version_info
    print(f"Python Version: {version.major}.{version.minor}.{version.micro}")
    if version.major >= 3 and version.minor >= 8:
        print("✅ Python version is compatible with Django 4.2+")
        return True
    else:
        print("❌ Python version is not compatible. Need Python 3.8+")
        return False

def check_virtual_env():
    """Virtual Environment চেক"""
    if hasattr(sys, 'real_prefix') or (hasattr(sys, 'base_prefix') and sys.base_prefix != sys.prefix):
        print("✅ Running in virtual environment")
        return True
    else:
        print("⚠️ Not running in virtual environment (recommended)")
        return False

def check_pip():
    """pip চেক"""
    try:
        result = subprocess.run(['pip', '--version'], capture_output=True, text=True)
        print(f"✅ pip: {result.stdout.strip()}")
        return True
    except:
        print("❌ pip not found")
        return False

def check_django():
    """Django চেক"""
    try:
        import django
        version = django.get_version()
        print(f"✅ Django installed: version {version}")
        return True
    except ImportError:
        print("❌ Django not installed")
        return False

def main():
    print("=" * 50)
    print("DJANGO INSTALLATION VERIFIER")
    print("=" * 50)
    
    results = []
    results.append(check_python())
    results.append(check_virtual_env())
    results.append(check_pip())
    results.append(check_django())
    
    print("\n" + "=" * 50)
    if all(results):
        print("✅ All checks passed! Django is ready to use.")
        print("\nNext steps:")
        print("1. django-admin startproject myproject")
        print("2. cd myproject")
        print("3. python manage.py migrate")
        print("4. python manage.py runserver")
    else:
        print("❌ Some checks failed. Please fix the issues above.")
    print("=" * 50)

if __name__ == "__main__":
    main()
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Django ইনস্টলেশন:

Skillion একটি Django প্রকল্প। Django ইনস্টল করার ধাপ:

১. Environment তৈরি:

```bash
python -m venv skillion_env
source skillion_env/bin/activate
```

২. Django ইনস্টল:

```bash
pip install django==4.2.0
```

৩. প্রকল্প তৈরি:

```bash
django-admin startproject skillion
cd skillion
```

৪. Apps তৈরি:

```bash
python manage.py startapp courses
python manage.py startapp accounts
python manage.py startapp payments
```

৫. Settings কনফিগার:

```python
# skillion/settings.py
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
```

৬. Database Setup:

```bash
python manage.py migrate
python manage.py createsuperuser
```

৭. Run Server:

```bash
python manage.py runserver
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Django কীভাবে ইনস্টল করবেন?

উত্তর: pip install django কমান্ড দিয়ে। আগে Virtual Environment তৈরি করে নেওয়া উচিত।

---

প্রশ্ন ২: Django ইনস্টল করার আগে কী কী দরকার?

উত্তর: Python ৩.৮+, pip, এবং Virtual Environment (প্রস্তাবিত)।

---

প্রশ্ন ৩: Virtual Environment কেন ব্যবহার করবেন?

উত্তর: Django গ্লোবাল Python-এ ইনস্টল হয় না, অন্য প্রোজেক্টের সাথে কনফ্লিক্ট হয় না, এবং বিভিন্ন ভার্সন ব্যবহার করা যায়।

---

প্রশ্ন ৪: Django ভার্সন কীভাবে চেক করবেন?

উত্তর: python -m django --version অথবা django-admin --version।

---

প্রশ্ন ৫: Django ইনস্টলেশন সমস্যা কীভাবে সমাধান করবেন?

উত্তর: Virtual Environment ব্যবহার করুন, pip আপগ্রেড করুন, অথবা --user ফ্ল্যাগ ব্যবহার করুন।

---

প্রশ্ন ৬: Django-র LTS ভার্সন কী?

উত্তর: LTS (Long Term Support) ভার্সন ৩ বছর সাপোর্ট পায়। যেমন: Django 4.2 LTS।

---

প্রশ্ন ৭: Django ইনস্টল করার পর কী করবেন?

উত্তর: django-admin startproject দিয়ে প্রকল্প তৈরি করুন, python manage.py migrate চালান, এবং python manage.py runserver দিয়ে সার্ভার চালান।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 33 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই