অধ্যায় ৩২: Python pip (Package Manager)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Virtual Environment সম্পর্কে বিস্তারিত জানলাম। এখন আমরা pip (পিপ) সম্পর্কে জানবো। pip হলো Python-এর প্যাকেজ ম্যানেজার (Package Manager) যা Python প্যাকেজ ইনস্টল, আপডেট, এবং আনইনস্টল করতে ব্যবহৃত হয়। Django প্রকল্পে pip অত্যন্ত গুরুত্বপূর্ণ—সব প্যাকেজ pip দিয়ে ইনস্টল করা হয়।

এই অধ্যায়ে আমরা Python-এর pip সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• pip কী এবং কেন এটি দরকার
• pip ইনস্টল করা
• pip ভার্সন চেক করা
• pip দিয়ে প্যাকেজ ইনস্টল করা
• pip দিয়ে প্যাকেজ আপডেট করা
• pip দিয়ে প্যাকেজ আনইনস্টল করা
• pip freeze (প্যাকেজ লিস্ট)
• requirements.txt
• pip search
• pip show
• pip list
• pip download
• pip wheel
• pip cache
• pip config
• pip-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩২.১ pip কী?

৩২.১.১ pip-এর সংজ্ঞা

pip (পিপ) হলো Python-এর অফিসিয়াল প্যাকেজ ম্যানেজার (Package Manager)। এটি PyPI (Python Package Index) থেকে প্যাকেজ ডাউনলোড ও ইনস্টল করে।

সহজ ভাষায়: pip হলো একটি টুল যা Python প্যাকেজ ইনস্টল, আপডেট, এবং আনইনস্টল করতে সাহায্য করে। এটি একটি অ্যাপ স্টোরের মতো—যেখানে থেকে আপনি Python প্যাকেজ ডাউনলোড করতে পারেন।

৩২.১.২ pip-এর সাদৃশ্য (Analogy)

pip বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার স্মার্টফোনে একটি অ্যাপ স্টোর (Google Play Store / App Store) আছে। আপনি সেখান থেকে অ্যাপ ডাউনলোড ও ইনস্টল করতে পারেন, আপডেট করতে পারেন, বা আনইনস্টল করতে পারেন।

pip ঠিক তেমনই—এটি Python প্যাকেজের জন্য একটি অ্যাপ স্টোর।

৩২.১.৩ কেন pip দরকার?

pip দরকার কারণ:

১. প্যাকেজ ইনস্টলেশন: Python প্যাকেজ সহজে ইনস্টল করা যায়।

২. ডিপেন্ডেন্সি ম্যানেজমেন্ট: প্যাকেজের ডিপেন্ডেন্সি অটোমেটিক ইনস্টল হয়।

৩. ভার্সন কন্ট্রোল: নির্দিষ্ট ভার্সন ইনস্টল করা যায়।

৪. আপডেট: প্যাকেজ আপডেট করা যায়।

৫. আনইনস্টল: প্যাকেজ মুছে ফেলা যায়।

৬. রিকোয়ারমেন্টস: requirements.txt দিয়ে ডিপেন্ডেন্সি শেয়ার করা যায়।

---

৩২.2 pip ইনস্টল করা

৩২.২.১ pip চেক করা

```bash
# pip ভার্সন চেক
pip --version

# অথবা
pip3 --version

# Windows-এ
py -m pip --version
```

৩২.২.২ pip ইনস্টল করা (যদি না থাকে)

```bash
# Python 3.4+ এ pip বিল্ট-ইন থাকে
python -m ensurepip --upgrade

# অথবা get-pip.py ব্যবহার
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py
```

৩২.২.৩ pip আপগ্রেড করা

```bash
# pip আপগ্রেড
pip install --upgrade pip

# Windows-এ
py -m pip install --upgrade pip
```

---

৩২.3 pip দিয়ে প্যাকেজ ইনস্টল করা

৩২.৩.১ বেসিক ইনস্টল

```bash
# প্যাকেজ ইনস্টল
pip install django

# নির্দিষ্ট ভার্সন
pip install django==4.2.0

# নির্দিষ্ট ভার্সনের চেয়ে বেশি
pip install django>=4.0.0

# নির্দিষ্ট রেঞ্জ
pip install django>=4.0.0,<5.0.0

# সর্বশেষ প্রি-রিলিজ
pip install --pre django
```

৩২.৩.২ ইনস্টল অপশন

```bash
# User ইনস্টল (সিস্টেম-ওয়াইড না)
pip install --user django

# Development Mode (editable)
pip install -e .

# Requirements ফাইল থেকে
pip install -r requirements.txt

# ডাউনলোড না করে (শুধু ক্যাশ থেকে)
pip install --no-deps django

# ডাউনলোড মাত্র (ইনস্টল না)
pip download django
```

৩২.৩.3 ইনস্টল করার লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: pip install django==4.2.0
───────────────────────────────────────

🔍 উদ্দেশ্য: Django-এর ৪.২.০ ভার্সন ইনস্টল করার জন্য
⚙️ কী করে: PyPI থেকে Django ৪.২.০ ডাউনলোড ও ইনস্টল করে
⚠️ না থাকলে: Django ইনস্টল হতো না

───────────
Word 1: pip
━━━━━━━━━━━━━━━
অর্থ: Python Package Manager
উদ্দেশ্য: প্যাকেজ ম্যানেজ করার জন্য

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
Word 4: ==
━━━━━━━━━━━━━━━
অর্থ: ইকুয়াল টু
উদ্দেশ্য: নির্দিষ্ট ভার্সন নির্ধারণ করার জন্য

───────────
Word 5: 4.2.0
━━━━━━━━━━━━━━━━
অর্থ: ভার্সন নাম্বার
উদ্দেশ্য: কোন ভার্সন ইনস্টল করতে হবে তা নির্ধারণ করে

---

৩২.4 pip দিয়ে প্যাকেজ আপডেট করা

৩২.৪.১ প্যাকেজ আপডেট

```bash
# একটি প্যাকেজ আপডেট
pip install --upgrade django

# সব প্যাকেজ আপডেট (outdated দেখে)
pip list --outdated
pip install --upgrade --upgrade-strategy eager $(pip list --outdated --format=json | jq -r '.[] | .name')

# অথবা
pip freeze --local | grep -v '^\-e' | cut -d = -f 1 | xargs -n1 pip install -U
```

৩২.৪.2 pip আপগ্রেড

```bash
# pip নিজে আপগ্রেড
pip install --upgrade pip
```

---

৩২.5 pip দিয়ে প্যাকেজ আনইনস্টল করা

৩২.৫.১ প্যাকেজ আনইনস্টল

```bash
# একটি প্যাকেজ আনইনস্টল
pip uninstall django

# একাধিক প্যাকেজ
pip uninstall django djangorestframework

# কনফার্মেশন ছাড়া
pip uninstall -y django
```

---

৩২.6 pip freeze (প্যাকেজ লিস্ট)

৩২.৬.১ pip freeze

```bash
# ইনস্টল করা সব প্যাকেজের লিস্ট
pip freeze

# আউটপুট:
# Django==4.2.0
# djangorestframework==3.14.0
# psycopg2-binary==2.9.6
# python-dotenv==1.0.0

# ফাইলে সেভ
pip freeze > requirements.txt
```

৩২.৬.2 pip freeze-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: pip freeze
───────────────────────

🔍 উদ্দেশ্য: ইনস্টল করা প্যাকেজের তালিকা দেখানোর জন্য
⚙️ কী করে: সব প্যাকেজের নাম ও ভার্সন দেখায়
⚠️ না থাকলে: প্যাকেজ লিস্ট জানা যেত না

───────────
Command: pip freeze > requirements.txt
────────────────────────────────────────────

🔍 উদ্দেশ্য: প্যাকেজ লিস্ট ফাইলে সংরক্ষণ করার জন্য
⚙️ কী করে: requirements.txt ফাইল তৈরি করে
⚠️ না থাকলে: ডিপেন্ডেন্সি শেয়ার করা যেত না

───────────
Word 1: >
━━━━━━━━━━━━━━━
অর্থ: রিডাইরেক্ট
উদ্দেশ্য: আউটপুট ফাইলে পাঠানোর জন্য

───────────
Word 2: requirements.txt
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ফাইলের নাম
উদ্দেশ্য: ডিপেন্ডেন্সি ফাইল

---

৩২.7 requirements.txt

৩২.৭.১ requirements.txt-এর ফরম্যাট

```
# requirements.txt-এর উদাহরণ

# Django এবং এর ডিপেন্ডেন্সি
Django==4.2.0
djangorestframework==3.14.0

# Database
psycopg2-binary==2.9.6

# Environment Variables
python-dotenv==1.0.0

# Celery
celery==5.3.1
redis==4.5.4

# Development
django-debug-toolbar==4.0.0
django-cors-headers==4.0.0
```

৩২.৭.2 requirements.txt থেকে ইনস্টল

```bash
# requirements.txt থেকে ইনস্টল
pip install -r requirements.txt

# Development requirements
pip install -r requirements-dev.txt

# Production requirements
pip install -r requirements-prod.txt
```

৩২.৭.3 requirements.txt-এর বিভাজন

```
# requirements-base.txt
Django==4.2.0
djangorestframework==3.14.0
psycopg2-binary==2.9.6
python-dotenv==1.0.0

# requirements-dev.txt
-r requirements-base.txt
django-debug-toolbar==4.0.0
django-cors-headers==4.0.0
pytest==7.4.0
pytest-django==4.5.0

# requirements-prod.txt
-r requirements-base.txt
gunicorn==21.2.0
```

---

৩২.8 pip search

৩২.৮.১ pip search

```bash
# প্যাকেজ খোঁজা
pip search django

# নির্দিষ্ট টার্ম
pip search rest framework

# আউটপুট:
# django-rest-framework (3.14.0) - Web APIs for Django
# djangorestframework (3.14.0) - Web APIs for Django
# django-rest-framework-jwt (1.11.0) - JSON Web Token Authentication
```

---

৩২.9 pip show

৩২.৯.১ pip show

```bash
# প্যাকেজের তথ্য
pip show django

# আউটপুট:
# Name: Django
# Version: 4.2.0
# Summary: A high-level Python web framework
# Home-page: https://www.djangoproject.com/
# Author: Django Software Foundation
# Author-email: foundation@djangoproject.com
# License: BSD-3-Clause
# Location: /path/to/site-packages
# Requires: asgiref, sqlparse
# Required-by: djangorestframework
```

---

৩২.10 pip list

৩২.১০.১ pip list

```bash
# ইনস্টল করা প্যাকেজের লিস্ট
pip list

# outdated প্যাকেজ দেখতে
pip list --outdated

# uptodate প্যাকেজ দেখতে
pip list --uptodate

# JSON ফরম্যাটে
pip list --format=json

# freeze ফরম্যাটে
pip list --format=freeze
```

---

৩২.11 pip download

৩২.১১.১ pip download

```bash
# প্যাকেজ ডাউনলোড (ইনস্টল না)
pip download django

# নির্দিষ্ট ডিরেক্টরিতে
pip download -d ./downloads django

# requirements.txt থেকে
pip download -r requirements.txt -d ./downloads
```

---

৩২.12 pip wheel

৩২.১২.১ pip wheel

```bash
# Wheel তৈরি
pip wheel django

# Wheel তৈরি ও ইনস্টল
pip wheel -w ./wheels django

# requirements.txt থেকে wheel তৈরি
pip wheel -r requirements.txt -w ./wheels

# Wheel থেকে ইনস্টল
pip install --no-index --find-links=./wheels -r requirements.txt
```

---

৩২.13 pip cache

৩২.১৩.১ pip cache

```bash
# ক্যাশ তথ্য
pip cache info

# ক্যাশ ডিলিট
pip cache purge

# নির্দিষ্ট প্যাকেজ ক্যাশ ডিলিট
pip cache remove django
```

---

৩২.14 pip config

৩২.১৪.১ pip config

```bash
# কনফিগ দেখতে
pip config list

# কনফিগ সেট
pip config set global.index-url https://pypi.org/simple

# কনফিগ আনসেট
pip config unset global.index-url
```

---

৩২.15 pip-এর ব্যবহারিক উদাহরণ

৩২.১৫.১ Django Project Setup

```bash
# ১. Virtual Environment তৈরি
python -m venv myenv
source myenv/bin/activate

# ২. pip আপগ্রেড
pip install --upgrade pip

# ৩. Django ইনস্টল
pip install django==4.2.0

# ৪. প্রয়োজনীয় প্যাকেজ ইনস্টল
pip install djangorestframework
pip install psycopg2-binary
pip install python-dotenv
pip install django-cors-headers

# ৫. requirements.txt তৈরি
pip freeze > requirements.txt

# ৬. প্যাকেজ চেক
pip list
```

৩২.১৫.2 Project Clone Setup

```bash
# ১. Repository ক্লোন
git clone https://github.com/user/myproject.git
cd myproject

# ২. Virtual Environment তৈরি
python -m venv venv
source venv/bin/activate

# ৩. pip আপগ্রেড
pip install --upgrade pip

# ৪. requirements.txt থেকে ইনস্টল
pip install -r requirements.txt

# ৫. প্রোজেক্ট চালানো
python manage.py migrate
python manage.py runserver
```

৩২.১৫.3 আপডেট স্ক্রিপ্ট

```bash
#!/bin/bash
# update_packages.sh

echo "Updating pip packages..."

# pip আপগ্রেড
pip install --upgrade pip

# outdated প্যাকেজ দেখতে
echo "Outdated packages:"
pip list --outdated

# সব প্যাকেজ আপডেট
pip freeze --local | grep -v '^\-e' | cut -d = -f 1 | xargs -n1 pip install -U

# requirements.txt আপডেট
pip freeze > requirements.txt

echo "Update complete!"
```

---

───────────

📝 সারাংশ (Summary)

· pip হলো Python-এর অফিসিয়াল প্যাকেজ ম্যানেজার
· pip install প্যাকেজ ইনস্টল করে
· pip install --upgrade প্যাকেজ আপডেট করে
· pip uninstall প্যাকেজ আনইনস্টল করে
· pip freeze ইনস্টল করা প্যাকেজের লিস্ট দেখায়
· requirements.txt ডিপেন্ডেন্সি ফাইল
· pip list প্যাকেজের লিস্ট দেখায়
· pip show প্যাকেজের তথ্য দেখায়
· pip search প্যাকেজ খোঁজে
· pip download প্যাকেজ ডাউনলোড করে
· pip cache ক্যাশ ম্যানেজ করে
· pip config কনফিগ ম্যানেজ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Virtual Environment-এ না ইনস্টল করা সবসময় Virtual Environment-এ ইনস্টল করুন
requirements.txt আপডেট না করা নতুন প্যাকেজ ইনস্টল করলে আপডেট করুন
pip আপগ্রেড না করা pip install --upgrade pip চালান
ভার্সন না উল্লেখ করা নির্দিষ্ট ভার্সন উল্লেখ করুন
패키지 কনফ্লিক্ট ইগনোর কনফ্লিক্ট সমাধান করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. requirements.txt-এ ভার্সন উল্লেখ করুন: Django==4.2.0 ফরম্যাট ব্যবহার করুন।

```bash
# ভালো
Django==4.2.0
djangorestframework==3.14.0

# খারাপ (ভার্সন ছাড়া)
Django
djangorestframework
```

২. requirements-dev.txt এবং requirements-prod.txt আলাদা রাখুন: ডেভেলপমেন্ট এবং প্রোডাকশন ডিপেন্ডেন্সি আলাদা রাখুন।

৩. pip freeze -l ব্যবহার করুন: লোকাল প্যাকেজ দেখতে -l ফ্ল্যাগ ব্যবহার করুন।

```bash
pip freeze -l > requirements.txt
```

---

🏋️ ব্যায়াম (Exercises)

১. pip ভার্সন চেক করুন।

২. django প্যাকেজ ইনস্টল করুন।

৩. django প্যাকেজ আপডেট করুন।

৪. django প্যাকেজ আনইনস্টল করুন।

৫. requirements.txt তৈরি করুন।

৬. pip list চালান।

৭. pip show django চালান।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: প্যাকেজ ম্যানেজার স্ক্রিপ্ট

```bash
#!/bin/bash
# package_manager.sh

echo "========================================="
echo "Python Package Manager"
echo "========================================="

while true; do
    echo ""
    echo "1. Install Package"
    echo "2. Uninstall Package"
    echo "3. Update Package"
    echo "4. List Packages"
    echo "5. Search Package"
    echo "6. Show Package Info"
    echo "7. Generate requirements.txt"
    echo "8. Install from requirements.txt"
    echo "9. Exit"
    
    read -p "Enter your choice (1-9): " choice
    
    case $choice in
        1)
            read -p "Enter package name: " package
            read -p "Enter version (optional): " version
            if [ -z "$version" ]; then
                pip install $package
            else
                pip install $package==$version
            fi
            ;;
        2)
            read -p "Enter package name: " package
            pip uninstall $package
            ;;
        3)
            read -p "Enter package name: " package
            pip install --upgrade $package
            ;;
        4)
            pip list
            ;;
        5)
            read -p "Enter search term: " term
            pip search $term
            ;;
        6)
            read -p "Enter package name: " package
            pip show $package
            ;;
        7)
            pip freeze > requirements.txt
            echo "requirements.txt created!"
            ;;
        8)
            if [ -f "requirements.txt" ]; then
                pip install -r requirements.txt
            else
                echo "requirements.txt not found!"
            fi
            ;;
        9)
            echo "Goodbye!"
            exit 0
            ;;
        *)
            echo "Invalid choice!"
            ;;
    esac
done
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ pip:

Skillion একটি Django প্রকল্প। pip ব্যবহার করে সমস্ত প্যাকেজ ইনস্টল করা হয়।

১. requirements.txt:

```
# requirements.txt
Django==4.2.0
djangorestframework==3.14.0
djangorestframework-simplejwt==5.2.0
psycopg2-binary==2.9.6
python-dotenv==1.0.0
celery==5.3.1
redis==4.5.4
django-cors-headers==4.0.0
django-debug-toolbar==4.0.0
gunicorn==21.2.0
```

২. requirements-dev.txt:

```
# requirements-dev.txt
-r requirements.txt
pytest==7.4.0
pytest-django==4.5.0
factory-boy==3.2.0
coverage==7.2.0
```

৩. requirements-prod.txt:

```
# requirements-prod.txt
-r requirements.txt
gunicorn==21.2.0
django-storages==1.14.0
boto3==1.28.0
```

৪. setup.sh:

```bash
#!/bin/bash
# Skillion Project Setup

echo "Setting up Skillion Project..."

# Virtual Environment তৈরি
python -m venv skillion_env
source skillion_env/bin/activate

# pip আপগ্রেড
pip install --upgrade pip

# Development dependencies ইনস্টল
pip install -r requirements-dev.txt

# Migration
python manage.py migrate

# Static files
python manage.py collectstatic --noinput

echo "Skillion Project setup complete!"
echo "To activate: source skillion_env/bin/activate"
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: pip কী?

উত্তর: pip হলো Python-এর অফিসিয়াল প্যাকেজ ম্যানেজার। এটি PyPI থেকে প্যাকেজ ডাউনলোড ও ইনস্টল করে।

---

প্রশ্ন ২: pip install এবং pip freeze-এর মধ্যে পার্থক্য কী?

উত্তর: pip install প্যাকেজ ইনস্টল করে, pip freeze ইনস্টল করা প্যাকেজের লিস্ট দেখায়।

---

প্রশ্ন ৩: requirements.txt কী?

উত্তর: requirements.txt হলো একটি ফাইল যাতে সমস্ত প্যাকেজের নাম ও ভার্সন লেখা থাকে। pip install -r requirements.txt দিয়ে ইনস্টল করা যায়।

---

প্রশ্ন ৪: pip list এবং pip freeze-এর মধ্যে পার্থক্য কী?

উত্তর: pip list প্যাকেজের লিস্ট দেখায় (ভার্সন সহ), pip freeze requirements.txt ফরম্যাটে দেখায়।

---

প্রশ্ন ৫: pip show কী করে?

উত্তর: pip show একটি প্যাকেজের বিস্তারিত তথ্য দেখায় (নাম, ভার্সন, ডিপেন্ডেন্সি, ইত্যাদি)।

---

প্রশ্ন ৬: pip-এ ভার্সন কিভাবে নির্ধারণ করবেন?

উত্তর: pip install package==version ব্যবহার করুন। যেমন: pip install django==4.2.0

---

প্রশ্ন ৭: pip এবং pip3-এর মধ্যে পার্থক্য কী?

উত্তর: pip Python 2 এবং Python 3-এর জন্য কাজ করতে পারে, pip3 শুধু Python 3-এর জন্য। Python 3-তে সাধারণত pip3 ব্যবহার করা উচিত।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 32 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই