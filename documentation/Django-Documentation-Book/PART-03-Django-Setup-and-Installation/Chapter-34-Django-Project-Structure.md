অধ্যায় ৩৪: Django Project Structure

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Django ইনস্টল করা শিখলাম। এখন আমরা Django Project Structure (জ্যাঙ্গো প্রোজেক্ট স্ট্রাকচার) সম্পর্কে জানবো। Django প্রকল্প তৈরি করার পর যে ফোল্ডার এবং ফাইলগুলো তৈরি হয়—সেগুলো কী, কেন থাকে, এবং কীভাবে কাজ করে—তা বিস্তারিত জানবো।

এই অধ্যায়ে আমরা Django Project Structure-এর প্রতিটি অংশ লাইন বাই লাইন, শব্দ বাই শব্দ ব্যাখ্যা করবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Django Project কী এবং কেন এটি দরকার
• django-admin startproject কমান্ড
• Project Structure Overview
• manage.py ফাইল
• settings.py ফাইল
• urls.py ফাইল
• wsgi.py ফাইল
• asgi.py ফাইল
• __init__.py ফাইল
• db.sqlite3 ফাইল
• Project Structure-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩৪.১ Django Project কী?

৩৪.১.১ Project-এর সংজ্ঞা

Django Project (জ্যাঙ্গো প্রোজেক্ট) হলো Django-এর একটি ইনস্ট্যান্স (Instance) যা একটি ওয়েবসাইট বা ওয়েব অ্যাপ্লিকেশনের জন্য কনফিগারেশন এবং সেটিংস ধারণ করে। একটি Project এ এক বা একাধিক App (অ্যাপ) থাকতে পারে।

সহজ ভাষায়: Django Project হলো একটি ওয়েবসাইটের মূল কাঠামো। এটি সেটিংস, URL, এবং অন্যান্য কনফিগারেশন ধারণ করে।

৩৪.১.২ Project-এর সাদৃশ্য (Analogy)

Project বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বাড়ি (House) বানাতে চান। বাড়ির ডিজাইন, প্লাম্বিং, ইলেকট্রিক্যাল—এগুলো হলো Project-এর মতো। বাড়ির প্রতিটি ঘর (Kitchen, Bedroom, Bathroom) হলো App-এর মতো।

Project ঠিক তেমনই—এটি পুরো ওয়েবসাইটের কাঠামো, এবং Apps হলো তার বিভিন্ন অংশ।

৩৪.১.৩ Project vs App

দিক Project App
সংজ্ঞা পুরো ওয়েবসাইটের কাঠামো ওয়েবসাইটের একটি অংশ
উদাহরণ myproject/ blog/, shop/, forum/
ফাইল settings.py, urls.py models.py, views.py
কাজ কনফিগারেশন, রাউটিং ফিচার, ফাংশনালিটি

---

৩৪.2 django-admin startproject কমান্ড

৩৪.২.১ Project তৈরি করা

```bash
django-admin startproject myproject
```

৩৪.২.২ কমান্ড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: django-admin startproject myproject
──────────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
একটি নতুন Django Project তৈরি করার জন্য, যাতে ওয়েবসাইটের কাঠামো তৈরি হয়।

⚙️ এই কমান্ড কী করে (What this command does):

1. myproject নামে একটি ফোল্ডার তৈরি করে
2. ফোল্ডারের ভিতরে Project Structure তৈরি করে
3. প্রয়োজনীয় ফাইল তৈরি করে (manage.py, settings.py, ইত্যাদি)
4. ডিফল্ট কনফিগারেশন সেট করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Django Project তৈরি করা যেত না, এবং ওয়েবসাইটের কাঠামো থাকত না।

🧠 Internal Django Behaviour:

1. django-admin স্ক্রিপ্ট django.core.management থেকে startproject কমান্ড খোঁজে
2. django/conf/project_template/ থেকে টেমপ্লেট ফাইল কপি করে
3. ফাইলের নাম এবং কন্টেন্ট পরিবর্তন করে (project name অনুযায়ী)
4. manage.py ফাইল তৈরি করে (executable করে)

───────────
Word 1: django-admin
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django অ্যাডমিনিস্ট্রেটিভ টুল
উদ্দেশ্য: Django প্রকল্প ও অ্যাপ ম্যানেজ করার জন্য
Grammar: django-admin [command] [options]

───────────
Word 2: startproject
━━━━━━━━━━━━━━━━━━━━━
অর্থ: প্রকল্প শুরু করা
উদ্দেশ্য: নতুন Django Project তৈরি করার জন্য
Grammar: django-admin startproject project_name

───────────
Word 3: myproject
━━━━━━━━━━━━━━━━━━━
অর্থ: Project-এর নাম
উদ্দেশ্য: Project শনাক্ত করার জন্য
Grammar: যেকোনো বৈধ Python নাম হতে পারে

৩৪.২.3 Project Structure তৈরি হওয়া

```
myproject/                    # Project Root Folder
├── manage.py                 # Command-line utility
└── myproject/                # Project Package
    ├── __init__.py           # Package marker
    ├── settings.py           # Project settings
    ├── urls.py               # URL routing
    ├── asgi.py               # ASGI configuration
    └── wsgi.py               # WSGI configuration
```

---

৩৪.3 manage.py ফাইল

৩৪.৩.১ manage.py কী?

manage.py হলো Django Project-এর কমান্ড-লাইন ইউটিলিটি (Command-line Utility)। এটি দিয়ে বিভিন্ন Django কমান্ড চালানো যায়।

```python
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys

def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)

if __name__ == '__main__':
    main()
```

৩৪.৩.2 manage.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: #!/usr/bin/env python
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
স্ক্রিপ্টটি সরাসরি চালানোর জন্য শেব্যাং (Shebang) লাইন। এটি বলে কোন ইন্টারপ্রেটার ব্যবহার করতে হবে।

⚙️ এই লাইন কী করে (What this line does):
Unix/Linux সিস্টেমে স্ক্রিপ্টটি executable করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
./manage.py দিয়ে চালানো যেত না (শুধু python manage.py দিয়ে চালাতে হতো)।

───────────
Lines 2-3: """Django's command-line utility..."""
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ফাইলের ডকুমেন্টেশন (বিবরণ) দেওয়ার জন্য।

⚙️ এই লাইন কী করে (What this line does):
ফাইলের উদ্দেশ্য ব্যাখ্যা করে।

───────────
Lines 4-5: import os / import sys
───────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
অপারেটিং সিস্টেম এবং সিস্টেম-সম্পর্কিত ফাংশন ব্যবহারের জন্য।

⚙️ এই লাইন কী করে (What this line does):

· os: environment variable, file path ইত্যাদির জন্য
· sys: command-line arguments, exit codes ইত্যাদির জন্য

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
os এবং sys মডিউল ব্যবহার করা যেত না।

🧠 Internal Python Behaviour:

1. Python os এবং sys মডিউল লোড করে
2. এগুলি C ভাষায় লেখা এবং Python-এ বিল্ট-ইন

───────────
Lines 7-8: def main():
─────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
প্রধান ফাংশন তৈরি করার জন্য, যাতে কোড সুসংগঠিত থাকে।

⚙️ এই লাইন কী করে (What this line does):
main() ফাংশন ডিফাইন করে।

───────────
Line 9: os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
───────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django-কে বলে দেয় কোন settings ফাইল ব্যবহার করতে হবে।

⚙️ এই লাইন কী করে (What this line does):
DJANGO_SETTINGS_MODULE environment variable সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django জানত না কোন settings ফাইল ব্যবহার করতে হবে।

🧠 Internal Django Behaviour:

1. os.environ.setdefault() environment variable সেট করে
2. Django settings লোড করার সময় এই variable ব্যবহার করে
3. myproject.settings মানে myproject/settings.py ফাইল

───────────
Word 1: os.environ
━━━━━━━━━━━━━━━━━━━
অর্থ: Operating System Environment Variables
উদ্দেশ্য: সিস্টেম এনভায়রনমেন্ট ভেরিয়েবল অ্যাক্সেস করার জন্য

───────────
Word 2: setdefault
━━━━━━━━━━━━━━━━━━━
অর্থ: ডিফল্ট মান সেট করা
উদ্দেশ্য: variable না থাকলে সেট করে, থাকলে পরিবর্তন করে না

───────────
Word 3: 'DJANGO_SETTINGS_MODULE'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django settings নির্ধারণকারী variable
উদ্দেশ্য: কোন settings ফাইল ব্যবহার করতে হবে তা বলে

───────────
Word 4: 'myproject.settings'
━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Settings module-এর পাথ
উদ্দেশ্য: myproject/settings.py ফাইল নির্দেশ করে

───────────
Lines 10-17: try: from django.core.management...
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django-র management module ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.core.management থেকে execute_from_command_line ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django কমান্ড চালানো যেত না।

🧠 Internal Django Behaviour:

1. django.core.management Django-র core management module
2. execute_from_command_line command-line arguments প্রসেস করে
3. Appropriate command খুঁজে বের করে এবং execute করে

───────────
Lines 18-21: raise ImportError(...)
───────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django ইনস্টল না থাকলে Error message দেখানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
ImportError Exception Raise করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django না থাকলে cryptic error দেখাত।

───────────
Line 22: execute_from_command_line(sys.argv)
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Command-line argument প্রসেস করে appropriate command চালানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
sys.argv (command-line arguments) execute_from_command_line-এ পাঠায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
কোনো কমান্ড চালানো যেত না।

───────────
Lines 24-25: if name == 'main': / main()
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Script সরাসরি চালালে main() ফাংশন কল করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
__name__ চেক করে, "__main__" হলে main() কল করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Script ইম্পোর্ট করলেও main() চালাত।

৩৪.৩.3 manage.py-এর সাধারণ কমান্ড

```bash
# Run server
python manage.py runserver

# Create migration
python manage.py makemigrations

# Apply migration
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Create app
python manage.py startapp myapp

# Shell
python manage.py shell

# Collect static files
python manage.py collectstatic
```

---

৩৪.4 settings.py ফাইল

৩৪.৪.১ settings.py কী?

settings.py হলো Django Project-এর কনফিগারেশন ফাইল (Configuration File)। এতে Project-এর সব সেটিংস থাকে।

৩৪.৪.2 settings.py-এর গুরুত্বপূর্ণ অংশ

```python
# settings.py
import os
from pathlib import Path

# Build paths inside the project
BASE_DIR = Path(__file__).resolve().parent.parent

# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = 'django-insecure-...'

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = []

# Application definition
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

ROOT_URLCONF = 'myproject.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'myproject.wsgi.application'

# Database
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# Password validation
AUTH_PASSWORD_VALIDATORS = [
    {'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator'},
    {'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator'},
    {'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator'},
    {'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator'},
]

# Internationalization
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_TZ = True

# Static files
STATIC_URL = 'static/'

# Default primary key field type
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
```

৩৪.৪.3 settings.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: import os
─────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
অপারেটিং সিস্টেম-সম্পর্কিত ফাংশন ব্যবহারের জন্য।

⚙️ এই লাইন কী করে (What this line does):
os মডিউল ইম্পোর্ট করে।

───────────
Line 2: from pathlib import Path
───────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ফাইল পাথ নিয়ে কাজ করার জন্য (আধুনিক পদ্ধতি)।

⚙️ এই লাইন কী করে (What this line does):
Path ক্লাস ইম্পোর্ট করে।

───────────
Line 4: BASE_DIR = Path(file).resolve().parent.parent
─────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Project-এর Root Directory নির্ণয় করার জন্য।

⚙️ এই লাইন কী করে (What this line does):

· __file__ → বর্তমান ফাইলের পাথ (settings.py)
· .resolve() → Absolute Path
· .parent → Parent Directory (myproject/)
· .parent → Project Root Directory

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ফাইল পাথ নির্ণয় করা কঠিন হতো।

───────────
Word 1: Path
━━━━━━━━━━━━━━━
অর্থ: Path ক্লাস
উদ্দেশ্য: ফাইল পাথ নিয়ে কাজ করার জন্য
Grammar: from pathlib import Path

───────────
Word 2: file
━━━━━━━━━━━━━━━━
অর্থ: বর্তমান ফাইলের পাথ
উদ্দেশ্য: settings.py ফাইলের পাথ পাওয়ার জন্য

───────────
Word 3: .resolve()
━━━━━━━━━━━━━━━━━
অর্থ: Absolute Path বের করা
উদ্দেশ্য: সম্পূর্ণ পাথ পাওয়ার জন্য

───────────
Word 4: .parent
━━━━━━━━━━━━━━━━
অর্থ: Parent Directory
উদ্দেশ্য: উপরের ডিরেক্টরিতে যাওয়ার জন্য

───────────
Lines 7: SECRET_KEY = 'django-insecure-...'
───────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Cryptographic signing-এর জন্য Secret Key সংরক্ষণের জন্য।

⚙️ এই লাইন কী করে (What this line does):
Project-এর জন্য একটি Unique Secret Key সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django কাজ করত না (সিকিউরিটি এরর দিত)।

🧠 Internal Django Behaviour:

1. Secret Key session, CSRF, password reset-এর জন্য ব্যবহার হয়
2. Production-এ Secret Key পরিবর্তন করতে হয়
3. Environment variable থেকে লোড করা উচিত

───────────
Lines 10: DEBUG = True
──────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Debug Mode চালু/বন্ধ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):

· True: Error details দেখায়, static files serve করে
· False: Production mode, error pages দেখায়

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Debug Mode কাজ করত না।

🧠 Internal Django Behaviour:

1. Debug Mode-তে detailed error pages দেখায়
2. Static files development server থেকে serve হয়
3. Production-এ DEBUG = False দিতে হয়

───────────
Lines 13: ALLOWED_HOSTS = []
────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন হোস্ট থেকে রিকোয়েস্ট নেওয়া হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Allowed hosts-এর তালিকা তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
কোনো হোস্ট থেকে রিকোয়েস্ট আসতে পারত (সিকিউরিটি রিস্ক)।

───────────
Lines 16-23: INSTALLED_APPS = [...]
──────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Project-এ কোন Apps সক্রিয় থাকবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
সক্রিয় Apps-এর তালিকা তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Apps কাজ করত না।

🧠 Internal Django Behaviour:

1. Django Apps-এর models, templates, static files লোড করে
2. Order গুরুত্বপূর্ণ (template overriding-এর জন্য)
3. Django-র built-in apps: admin, auth, contenttypes, sessions, messages, staticfiles

───────────
Line 17: 'django.contrib.admin'
──────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django Admin Panel সক্রিয় করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Admin app-এর models, views, templates লোড করে।

───────────
Line 18: 'django.contrib.auth'
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Authentication System সক্রিয় করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
User, Group, Permission models লোড করে।

───────────
Lines 26-33: MIDDLEWARE = [...]
──────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Middleware (Request/Response প্রসেসিং) কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Middleware classes-এর তালিকা তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Security, Session, CSRF প্রোটেকশন কাজ করত না।

🧠 Internal Django Behaviour:

1. Middleware order গুরুত্বপূর্ণ (উপর থেকে নিচে)
2. Request → Middleware 1 → Middleware 2 → ... → View
3. Response → ... → Middleware 2 → Middleware 1

───────────
Line 27: 'django.middleware.security.SecurityMiddleware'
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Security headers এবং HTTPS রিডাইরেক্টের জন্য।

───────────
Line 28: 'django.contrib.sessions.middleware.SessionMiddleware'
────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Session management-এর জন্য।

───────────
Line 29: 'django.middleware.common.CommonMiddleware'
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL rewriting, user agent detection-এর জন্য।

───────────
Line 30: 'django.middleware.csrf.CsrfViewMiddleware'
─────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
CSRF (Cross-Site Request Forgery) সুরক্ষার জন্য।

───────────
Line 31: 'django.contrib.auth.middleware.AuthenticationMiddleware'
──────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
User authentication-এর জন্য।

───────────
Line 36: ROOT_URLCONF = 'myproject.urls'
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Root URL configuration নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
urls.py ফাইল খোঁজার জন্য Django-কে বলে।

───────────
Lines 39-50: TEMPLATES = [...]
──────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template engine কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Django Template System কনফিগার করে।

───────────
Line 54: WSGI_APPLICATION = 'myproject.wsgi.application'
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
WSGI (Web Server Gateway Interface) কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
WSGI application-এর পাথ নির্ধারণ করে।

───────────
Lines 57-63: DATABASES = {...}
──────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Database কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Database connection settings সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Database সংযোগ করা যেত না।

───────────
Line 58: 'ENGINE': 'django.db.backends.sqlite3'
───────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Database engine নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
SQLite3 database ব্যবহার করার জন্য বলে।

🧠 Internal Django Behaviour:

1. SQLite3: ডেভেলপমেন্টের জন্য (ফাইল-ভিত্তিক)
2. PostgreSQL: প্রোডাকশনের জন্য (প্রস্তাবিত)
3. MySQL: আরেকটি অপশন

───────────
Line 59: 'NAME': BASE_DIR / 'db.sqlite3'
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Database ফাইলের নাম ও অবস্থান নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
db.sqlite3 ফাইল Project Root-এ তৈরি করে।

───────────
Lines 66-71: AUTH_PASSWORD_VALIDATORS = [...]
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Password validation কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Password complexity rules সেট করে।

───────────
Lines 74-77: LANGUAGE_CODE, TIME_ZONE, etc.
───────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Internationalization এবং Time Zone কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
ভাষা, সময় অঞ্চল, এবং i18n সেটিংস কনফিগার করে。

───────────
Lines 80: STATIC_URL = 'static/'
────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Static files (CSS, JS, Images) URL নির্ধারণ করার জন্য。

⚙️ এই লাইন কী করে (What this line does):
Static files-এর URL prefix সেট করে।

───────────
Lines 83: DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
───────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
AutoField-এর ডিফল্ট টাইপ নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Primary key-এর জন্য BigAutoField ব্যবহার করে।

---

৩৪.5 urls.py ফাইল

৩৪.৫.১ urls.py কী?

urls.py হলো Django Project-এর URL Configuration ফাইল। এটি নির্ধারণ করে কোন URL-এ কোন View কল হবে।

```python
# urls.py
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),
]
```

৩৪.৫.2 urls.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.contrib import admin
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django Admin module ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
admin module ইম্পোর্ট করে।

───────────
Line 2: from django.urls import path
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL pattern তৈরি করার জন্য path ফাংশন ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
path ফাংশন ইম্পোর্ট করে।

───────────
Line 4: urlpatterns = [
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL patterns-এর তালিকা তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
urlpatterns লিস্ট তৈরি করে।

───────────
Line 5: path('admin/', admin.site.urls)
───────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Admin URL কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
admin/ URL-এ admin site-এর URLs ম্যাপ করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Admin Panel কাজ করত না।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য
Grammar: path(route, view, kwargs=None, name=None)

───────────
Word 2: 'admin/'
━━━━━━━━━━━━━━━━━
অর্থ: URL Route
উদ্দেশ্য: কোন URL-এ ম্যাপ হবে তা নির্ধারণ করে
Grammar: স্ট্রিং, স্ল্যাশ দিয়ে শেষ

───────────
Word 3: admin.site.urls
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Admin URLs
উদ্দেশ্য: Admin site-এর URL configuration
Grammar: admin.site.urls সব admin URLs ধারণ করে

---

৩৪.6 wsgi.py ফাইল

৩৪.৬.১ wsgi.py কী?

wsgi.py হলো WSGI (Web Server Gateway Interface) কনফিগারেশন ফাইল। এটি Production Server-এ Django অ্যাপ্লিকেশন চালানোর জন্য ব্যবহৃত হয়।

```python
# wsgi.py
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
application = get_wsgi_application()
```

৩৪.৬.2 wsgi.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: import os
─────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Environment variable সেট করার জন্য।

───────────
Line 2: from django.core.wsgi import get_wsgi_application
─────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
WSGI application ফাংশন ইম্পোর্ট করার জন্য。

───────────
Line 4: os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
───────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Settings module নির্ধারণ করার জন্য।

───────────
Line 5: application = get_wsgi_application()
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
WSGI application তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
WSGI application object তৈরি করে (যা web server ব্যবহার করে)।

---

৩৪.7 asgi.py ফাইল

৩৪.৭.১ asgi.py কী?

asgi.py হলো ASGI (Asynchronous Server Gateway Interface) কনফিগারেশন ফাইল। এটি Async Server-এ Django অ্যাপ্লিকেশন চালানোর জন্য ব্যবহৃত হয়।

```python
# asgi.py
import os
from django.core.asgi import get_asgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
application = get_asgi_application()
```

---

৩৪.8 __init__.py ফাইল

৩৪.৮.১ __init__.py কী?

__init__.py হলো একটি খালি ফাইল যা Python-কে বলে যে এই ফোল্ডারটি একটি Package।

```python
# __init__.py
# খালি ফাইল
```

৩৪.৮.2 __init__.py-এর কাজ

কাজ বিবরণ
Package Marker ফোল্ডারটি Python Package হিসেবে চিহ্নিত করে
Initialization Package লোড করার সময় কোড চালানো যায়
Import Package থেকে ইম্পোর্ট করার অনুমতি দেয়

---

৩৪.9 db.sqlite3 ফাইল

৩৪.৯.১ db.sqlite3 কী?

db.sqlite3 হলো SQLite Database ফাইল। এটি ডিফল্ট ডেটাবেস যা Django ব্যবহার করে।

৩৪.৯.2 db.sqlite3-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
File-based একটি ফাইলেই পুরো ডেটাবেস
No Server আলাদা সার্ভার দরকার নেই
Lightweight ছোট প্রকল্পের জন্য ভালো
Development ডেভেলপমেন্টের জন্য ডিফল্ট

---

───────────

📝 সারাংশ (Summary)

· Project Structure হলো Django Project-এর ফোল্ডার ও ফাইল কাঠামো
· manage.py Command-line utility
· settings.py Project configuration
· urls.py URL routing
· wsgi.py WSGI configuration (Production)
· asgi.py ASGI configuration (Async)
· __init__.py Package marker
· db.sqlite3 Default database file

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
settings.py পরিবর্তন না করা প্রোজেক্ট অনুযায়ী পরিবর্তন করুন
ALLOWED_HOSTS খালি রাখা Production-এ হোস্ট যোগ করুন
DEBUG = True Production-এ DEBUG = False দিন
Secret Key hardcode করা Environment variable ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Environment variables ব্যবহার করুন: Secret Key, DB password environment variable-এ রাখুন।

```python
import os
SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')
```

২. Settings ফাইল আলাদা করুন: Development, Production আলাদা settings।

```python
# settings/base.py, settings/dev.py, settings/prod.py
```

৩. .gitignore আপডেট রাখুন: db.sqlite3, __pycache__/, .env যোগ করুন।

---

🏋️ ব্যায়াম (Exercises)

১. django-admin startproject দিয়ে Project তৈরি করুন।

২. Project Structure দেখুন।

৩. manage.py ফাইল খুলে দেখুন।

৪. settings.py-এর প্রতিটি সেকশন পড়ুন।

৫. ALLOWED_HOSTS-এ আপনার IP যোগ করুন।

৬. DEBUG = False করে কী হয় দেখুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: প্রোজেক্ট স্ট্রাকচার এক্সপ্লোরার

```python
# explore_structure.py
import os

def explore_project(path, indent=0):
    """Project Structure Explore"""
    items = os.listdir(path)
    for item in sorted(items):
        full_path = os.path.join(path, item)
        if item.startswith('.'):
            continue
        if os.path.isdir(full_path):
            print("  " * indent + f"📁 {item}/")
            explore_project(full_path, indent + 1)
        else:
            print("  " * indent + f"📄 {item}")

def analyze_file(filepath):
    """File Analysis"""
    print(f"\n📄 Analyzing: {filepath}")
    print("-" * 40)
    try:
        with open(filepath, 'r') as file:
            lines = file.readlines()
            print(f"Total lines: {len(lines)}")
            print(f"First 5 lines:")
            for line in lines[:5]:
                print(f"  {line.strip()}")
    except Exception as e:
        print(f"Error: {e}")

# ব্যবহার
import sys
if len(sys.argv) > 1:
    project_path = sys.argv[1]
else:
    project_path = os.getcwd()

print(f"📂 Exploring: {project_path}")
print("=" * 50)
explore_project(project_path)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Project Structure:

```
skillion/
├── manage.py
├── skillion/
│   ├── __init__.py
│   ├── settings/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── dev.py
│   │   └── prod.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── courses/
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── admin.py
│   └── templates/
├── accounts/
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   └── ...
├── payments/
│   ├── __init__.py
│   ├── models.py
│   └── ...
├── static/
│   ├── css/
│   ├── js/
│   └── images/
├── media/
│   ├── courses/
│   └── profiles/
├── templates/
│   └── base.html
├── logs/
├── requirements.txt
├── .env
└── .gitignore
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Django Project কী?

উত্তর: Django Project হলো ওয়েবসাইটের মূল কাঠামো যা সেটিংস, URL, এবং কনফিগারেশন ধারণ করে। django-admin startproject দিয়ে তৈরি করা হয়।

---

প্রশ্ন ২: manage.py কী কাজ করে?

উত্তর: manage.py হলো Command-line utility যা দিয়ে Django কমান্ড চালানো যায়। যেমন: runserver, makemigrations, migrate।

---

প্রশ্ন ৩: settings.py-এ কী থাকে?

উত্তর: settings.py-এ Project-এর সব কনফিগারেশন থাকে: DEBUG, SECRET_KEY, INSTALLED_APPS, DATABASES, TEMPLATES, ইত্যাদি।

---

প্রশ্ন ৪: urls.py কী কাজ করে?

উত্তর: urls.py URL routing করে। এটি নির্ধারণ করে কোন URL-এ কোন View কল হবে।

---

প্রশ্ন ৫: wsgi.py এবং asgi.py-এর মধ্যে পার্থক্য কী?

উত্তর: wsgi.py Production Server-এর জন্য (synchronous), asgi.py Async Server-এর জন্য (asynchronous, WebSocket)।

---

প্রশ্ন ৬: __init__.py কেন দরকার?

উত্তর: __init__.py Python-কে বলে যে ফোল্ডারটি একটি Package। এটি import-এর অনুমতি দেয়।

---

প্রশ্ন ৭: db.sqlite3 কী?

উত্তর: db.sqlite3 হলো ডিফল্ট SQLite database ফাইল। এটি ডেভেলপমেন্টের জন্য ব্যবহার করা হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 34 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই