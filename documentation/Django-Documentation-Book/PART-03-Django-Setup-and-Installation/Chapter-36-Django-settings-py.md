অধ্যায় ৩৬: Django settings.py

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে manage.py সম্পর্কে বিস্তারিত জানলাম। এখন আমরা settings.py সম্পর্কে বিস্তারিত জানবো। settings.py হলো Django Project-এর হৃদয় (Heart)—এটি Project-এর সব কনফিগারেশন ধারণ করে। এই অধ্যায়ে আমরা settings.py-এর প্রতিটি লাইন, প্রতিটি সেটিং, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• settings.py কী এবং কেন এটি দরকার
• BASE_DIR
• SECRET_KEY
• DEBUG
• ALLOWED_HOSTS
• INSTALLED_APPS
• MIDDLEWARE
• ROOT_URLCONF
• TEMPLATES
• WSGI_APPLICATION
• DATABASES
• AUTH_PASSWORD_VALIDATORS
• LANGUAGE_CODE, TIME_ZONE
• STATIC_URL, STATIC_ROOT, STATICFILES_DIRS
• MEDIA_URL, MEDIA_ROOT
• DEFAULT_AUTO_FIELD
• settings.py-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩৬.১ settings.py কী?

৩৬.১.১ settings.py-এর সংজ্ঞা

settings.py হলো Django Project-এর কনফিগারেশন ফাইল (Configuration File)। এতে Project-এর সব সেটিংস, কনফিগারেশন, এবং পরিবর্তনশীল মান (Variables) থাকে।

সহজ ভাষায়: settings.py হলো একটি কন্ট্রোল প্যানেল যেখানে আপনি আপনার Django Project-এর সব সেটিংস পরিবর্তন করতে পারেন।

৩৬.১.2 settings.py-এর সাদৃশ্য (Analogy)

settings.py বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি গাড়ি কিনেছেন। গাড়ির বিভিন্ন সেটিংস আছে—স্টিয়ারিং এর অবস্থান, সিটের উচ্চতা, এয়ার কন্ডিশনারের তাপমাত্রা, রেডিওর ফ্রিকোয়েন্সি—আপনি আপনার পছন্দমতো পরিবর্তন করতে পারেন।

settings.py ঠিক তেমনই—এটি আপনার Django Project-এর কন্ট্রোল প্যানেল।

৩৬.১.3 settings.py-এর গুরুত্ব

দিক গুরুত্ব
Security Secret Key, Debug Mode, Allowed Hosts
Database Database connection
Apps কোন Apps সক্রিয়
Templates Template engine কনফিগারেশন
Static/Media Static এবং Media files কনফিগারেশন
Internationalization ভাষা, সময় অঞ্চল

---

৩৬.2 settings.py-এর সম্পূর্ণ কাঠামো

৩৬.২.১ settings.py ফাইল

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
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]

# Internationalization
LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_TZ = True

# Static files (CSS, JavaScript, Images)
STATIC_URL = 'static/'

# Default primary key field type
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
```

---

৩৬.3 BASE_DIR

৩৬.৩.১ BASE_DIR-এর সংজ্ঞা

BASE_DIR হলো Project-এর Root Directory (মূল ফোল্ডার) এর পাথ।

```python
BASE_DIR = Path(__file__).resolve().parent.parent
```

৩৬.৩.2 BASE_DIR-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: BASE_DIR = Path(file).resolve().parent.parent
─────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Project-এর Root Directory নির্ণয় করার জন্য, যাতে ফাইল পাথ সহজে তৈরি করা যায়।

⚙️ এই লাইন কী করে (What this line does):

1. __file__ → বর্তমান ফাইলের পাথ (settings.py)
2. .resolve() → Absolute Path
3. .parent → Parent Directory (myproject/)
4. .parent → Project Root Directory

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ফাইল পাথ নির্ণয় করা কঠিন হতো।

🧠 Internal Python Behaviour:

1. Path(__file__) → settings.py-এর পাথ
2. .resolve() → /home/user/myproject/myproject/settings.py
3. .parent → /home/user/myproject/myproject/
4. .parent → /home/user/myproject/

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

৩৬.৩.3 BASE_DIR-এর ব্যবহার

```python
# Database path
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# Static files
STATIC_ROOT = BASE_DIR / 'staticfiles'

# Media files
MEDIA_ROOT = BASE_DIR / 'media'

# Templates
TEMPLATES = [
    {
        'DIRS': [BASE_DIR / 'templates'],
    }
]
```

---

৩৬.4 SECRET_KEY

৩৬.৪.১ SECRET_KEY-এর সংজ্ঞা

SECRET_KEY হলো Django Project-এর ক্রিপ্টোগ্রাফিক কী (Cryptographic Key)। এটি সেশন, CSRF, পাসওয়ার্ড রিসেট, এবং অন্যান্য নিরাপত্তা-সম্পর্কিত ফিচারের জন্য ব্যবহৃত হয়।

```python
SECRET_KEY = 'django-insecure-...'
```

৩৬.৪.2 SECRET_KEY-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: SECRET_KEY = 'django-insecure-...'
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Cryptographic signing-এর জন্য Secret Key সংরক্ষণের জন্য।

⚙️ এই লাইন কী করে (What this line does):
Project-এর জন্য একটি Unique Secret Key সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django কাজ করত না (সিকিউরিটি এরর দিত)।

🧠 Internal Django Behaviour:

1. Secret Key session-এর জন্য ব্যবহৃত হয়
2. CSRF tokens signing-এর জন্য ব্যবহৃত হয়
3. Password reset tokens-এর জন্য ব্যবহৃত হয়
4. Production-এ Secret Key পরিবর্তন করতে হয়

───────────
Word 1: SECRET_KEY
━━━━━━━━━━━━━━━━━━━
অর্থ: Secret Key Variable
উদ্দেশ্য: Cryptographic key সংরক্ষণের জন্য

───────────
Word 2: 'django-insecure-...'
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Secret Key মান
উদ্দেশ্য: 실제 Secret Key

৩৬.৪.3 SECRET_KEY-এর নিরাপত্তা

```python
# ❌ খারাপ (Hardcoded)
SECRET_KEY = 'my-secret-key-123'

# ✅ ভালো (Environment variable)
import os
SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')

# ✅ আরও ভালো (Dotenv)
from dotenv import load_dotenv
load_dotenv()
SECRET_KEY = os.getenv('DJANGO_SECRET_KEY')
```

---

৩৬.5 DEBUG

৩৬.৫.১ DEBUG-এর সংজ্ঞা

DEBUG হলো একটি বুলিয়ান সেটিং যা Debug Mode চালু বা বন্ধ করে।

```python
DEBUG = True
```

৩৬.৫.2 DEBUG-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: DEBUG = True
──────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Debug Mode চালু/বন্ধ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):

· True: Error details দেখায়, static files serve করে
· False: Production mode, error pages দেখায়

⚠️ Production-এ DEBUG = True দিলে কী হতো (What would happen in production with DEBUG=True):

1. Detailed error messages দেখাত (সিকিউরিটি রিস্ক)
2. Static files serve করত (পারফরম্যান্স সমস্যা)
3. SQL queries দেখাত (সিকিউরিটি রিস্ক)

───────────
Word 1: DEBUG
━━━━━━━━━━━━━━━
অর্থ: Debug Mode
উদ্দেশ্য: Development/Production নির্ধারণ করার জন্য

───────────
Word 2: True
━━━━━━━━━━━━━━
অর্থ: সত্য
উদ্দেশ্য: Debug Mode চালু করার জন্য

৩৬.৫.3 DEBUG-এর ব্যবহার

```python
# Development
DEBUG = True

# Production
DEBUG = False

# Environment-based
import os
DEBUG = os.environ.get('DJANGO_DEBUG', 'False') == 'True'
```

---

৩৬.6 ALLOWED_HOSTS

৩৬.৬.১ ALLOWED_HOSTS-এর সংজ্ঞা

ALLOWED_HOSTS হলো একটি লিস্ট যা বলে—কোন হোস্ট (Hostname) থেকে রিকোয়েস্ট নেওয়া যাবে।

```python
ALLOWED_HOSTS = []
```

৩৬.৬.2 ALLOWED_HOSTS-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: ALLOWED_HOSTS = []
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন হোস্ট থেকে রিকোয়েস্ট নেওয়া হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Allowed hosts-এর তালিকা তৈরি করে।

⚠️ ALLOWED_HOSTS খালি থাকলে কী হতো (What would happen if ALLOWED_HOSTS is empty):

· DEBUG=True: localhost, 127.0.0.1 কাজ করত
· DEBUG=False: কোনো রিকোয়েস্ট আসত না (HTTP 400)

───────────
Word 1: ALLOWED_HOSTS
━━━━━━━━━━━━━━━━━━━
অর্থ: অনুমোদিত হোস্ট
উদ্দেশ্য: কোন হোস্ট থেকে রিকোয়েস্ট নেওয়া হবে তা নির্ধারণ করার জন্য

৩৬.৬.3 ALLOWED_HOSTS-এর উদাহরণ

```python
# Development
ALLOWED_HOSTS = ['localhost', '127.0.0.1']

# Production
ALLOWED_HOSTS = ['myproject.com', 'www.myproject.com', '192.168.1.100']

# Wildcard (সাবধান!)
ALLOWED_HOSTS = ['*']  # সব হোস্ট (শুধু development)

# Environment-based
import os
ALLOWED_HOSTS = os.environ.get('ALLOWED_HOSTS', '').split(',')
```

---

৩৬.7 INSTALLED_APPS

৩৬.৭.১ INSTALLED_APPS-এর সংজ্ঞা

INSTALLED_APPS হলো একটি লিস্ট যা বলে—Project-এ কোন Apps সক্রিয় (Active) থাকবে।

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

৩৬.৭.2 INSTALLED_APPS-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: INSTALLED_APPS = [...]
────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Project-এ কোন Apps সক্রিয় থাকবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
সক্রিয় Apps-এর তালিকা তৈরি করে।

⚠️ যদি কোনো App যোগ না করা হয় (What would happen if an app is not added):
App-এর models, templates, static files কাজ করত না।

───────────
Word 1: INSTALLED_APPS
━━━━━━━━━━━━━━━━━━━━
অর্থ: ইনস্টল করা অ্যাপ
উদ্দেশ্য: সক্রিয় Apps-এর তালিকা

৩৬.৭.3 Django-র Built-in Apps

App কাজ
admin Admin Panel
auth Authentication System
contenttypes Content Types Framework
sessions Session Management
messages Message Framework
staticfiles Static Files Management

৩৬.৭.4 Custom Apps যোগ করা

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Custom Apps
    'blog',
    'accounts',
    'payments',
]
```

---

৩৬.8 MIDDLEWARE

৩৬.৮.১ MIDDLEWARE-এর সংজ্ঞা

MIDDLEWARE হলো একটি লিস্ট যা বলে—কোন Middleware Classes ব্যবহার করতে হবে।

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```

৩৬.৮.2 MIDDLEWARE-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: MIDDLEWARE = [...]
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Request/Response প্রসেসিং-এর জন্য Middleware কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Middleware classes-এর তালিকা তৈরি করে।

⚠️ Order গুরুত্বপূর্ণ (Why order matters):
Request → Middleware 1 → Middleware 2 → ... → View

───────────
Word 1: MIDDLEWARE
━━━━━━━━━━━━━━━━━
অর্থ: Middleware
উদ্দেশ্য: Request/Response প্রসেসিং কনফিগার করার জন্য

৩৬.৮.3 Middleware Classes

Middleware কাজ
SecurityMiddleware Security headers, HTTPS redirect
SessionMiddleware Session management
CommonMiddleware URL rewriting, user agent detection
CsrfViewMiddleware CSRF protection
AuthenticationMiddleware User authentication
MessageMiddleware Message framework
XFrameOptionsMiddleware Clickjacking protection

৩৬.৮.4 Custom Middleware যোগ করা

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    # Custom Middleware
    'blog.middleware.CustomMiddleware',
]
```

---

৩৬.9 ROOT_URLCONF

৩৬.৯.১ ROOT_URLCONF-এর সংজ্ঞা

ROOT_URLCONF হলো Root URL Configuration-এর পাথ (Path)।

```python
ROOT_URLCONF = 'myproject.urls'
```

৩৬.৯.2 ROOT_URLCONF-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: ROOT_URLCONF = 'myproject.urls'
──────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Root URL configuration নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
urls.py ফাইল খোঁজার জন্য Django-কে বলে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
URL routing কাজ করত না।

───────────
Word 1: ROOT_URLCONF
━━━━━━━━━━━━━━━━━━━
অর্থ: Root URL Configuration
উদ্দেশ্য: URL routing কনফিগার করার জন্য

───────────
Word 2: 'myproject.urls'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URLs module
উদ্দেশ্য: myproject/urls.py ফাইল নির্দেশ করে

---

৩৬.10 TEMPLATES

৩৬.১০.১ TEMPLATES-এর সংজ্ঞা

TEMPLATES হলো Template Engine-এর কনফিগারেশন (Configuration)।

```python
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
```

৩৬.১০.2 TEMPLATES-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: TEMPLATES = [...]
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template engine কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Django Template System কনফিগার করে।

───────────
Word 1: TEMPLATES
━━━━━━━━━━━━━━━━━
অর্থ: Templates
উদ্দেশ্য: Template engine কনফিগার করার জন্য

───────────
Word 2: BACKEND
━━━━━━━━━━━━━━━━━
অর্থ: Backend Engine
উদ্দেশ্য: কোন template engine ব্যবহার করতে হবে তা নির্ধারণ করে

───────────
Word 3: DIRS
━━━━━━━━━━━━━━━
অর্থ: Directories
উদ্দেশ্য: Template files খোঁজার জন্য অতিরিক্ত ডিরেক্টরি

───────────
Word 4: APP_DIRS
━━━━━━━━━━━━━━━━━
অর্থ: App Directories
উদ্দেশ্য: Apps-এর templates ফোল্ডার খোঁজার জন্য

───────────
Word 5: context_processors
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Processors
উদ্দেশ্য: Template-এ অতিরিক্ত context যোগ করার জন্য

---

৩৬.11 DATABASES

৩৬.১১.১ DATABASES-এর সংজ্ঞা

DATABASES হলো Database কনফিগারেশন (Configuration)।

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```

৩৬.১১.2 DATABASES-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: DATABASES = {...}
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Database কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Database connection settings সেট করে।

───────────
Word 1: DATABASES
━━━━━━━━━━━━━━━━━
অর্থ: Databases
উদ্দেশ্য: Database কনফিগার করার জন্য

───────────
Word 2: default
━━━━━━━━━━━━━━━━
অর্থ: ডিফল্ট ডেটাবেস
উদ্দেশ্য: Primary database

───────────
Word 3: ENGINE
━━━━━━━━━━━━━━━━
অর্থ: Database Engine
উদ্দেশ্য: কোন database engine ব্যবহার করতে হবে তা নির্ধারণ করে

───────────
Word 4: NAME
━━━━━━━━━━━━━━
অর্থ: Database Name
উদ্দেশ্য: Database-এর নাম বা পাথ

৩৬.১১.3 Database Engines

ENGINE বিবরণ
django.db.backends.sqlite3 SQLite (ডিফল্ট)
django.db.backends.postgresql PostgreSQL
django.db.backends.mysql MySQL
django.db.backends.oracle Oracle

৩৬.১১.4 PostgreSQL কনফিগারেশন

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'skillion_db',
        'USER': 'skillion_user',
        'PASSWORD': 'secure_password',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

৩৬.১১.5 MySQL কনফিগারেশন

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'skillion_db',
        'USER': 'skillion_user',
        'PASSWORD': 'secure_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

---

৩৬.12 AUTH_PASSWORD_VALIDATORS

৩৬.১২.১ AUTH_PASSWORD_VALIDATORS-এর সংজ্ঞা

AUTH_PASSWORD_VALIDATORS হলো Password Validation কনফিগারেশন।

```python
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
]
```

৩৬.১২.2 Password Validators

Validator কাজ
UserAttributeSimilarityValidator পাসওয়ার্ড ইউজারের সাথে সাদৃশ্যপূর্ণ কিনা
MinimumLengthValidator ন্যূনতম দৈর্ঘ্য (ডিফল্ট ৮)
CommonPasswordValidator সাধারণ পাসওয়ার্ড কিনা
NumericPasswordValidator শুধু সংখ্যা কিনা

৩৬.১২.3 Custom Password Validator

```python
# validators.py
from django.core.exceptions import ValidationError

def validate_password_strength(password):
    if len(password) < 8:
        raise ValidationError("Password must be at least 8 characters")
    if not any(c.isupper() for c in password):
        raise ValidationError("Password must contain uppercase letters")
    return password

# settings.py
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
        'OPTIONS': {
            'min_length': 8,
        }
    },
    {
        'NAME': 'blog.validators.validate_password_strength',
    },
]
```

---

৩৬.13 LANGUAGE_CODE, TIME_ZONE

৩৬.১৩.১ LANGUAGE_CODE

LANGUAGE_CODE হলো Project-এর ডিফল্ট ভাষা।

```python
LANGUAGE_CODE = 'en-us'
```

৩৬.১৩.2 TIME_ZONE

TIME_ZONE হলো Project-এর ডিফল্ট সময় অঞ্চল।

```python
TIME_ZONE = 'UTC'
```

৩৬.১৩.3 Internationalization Settings

Setting কাজ
LANGUAGE_CODE ডিফল্ট ভাষা
TIME_ZONE ডিফল্ট সময় অঞ্চল
USE_I18N Internationalization চালু
USE_TZ Timezone-aware চালু

৩৬.১৩.4 সময় অঞ্চল পরিবর্তন

```python
# Bangladesh Time
TIME_ZONE = 'Asia/Dhaka'

# USA Eastern Time
TIME_ZONE = 'America/New_York'

# UK Time
TIME_ZONE = 'Europe/London'
```

---

৩৬.14 STATIC_URL, STATIC_ROOT, STATICFILES_DIRS

৩৬.১৪.১ STATIC_URL

STATIC_URL হলো Static Files-এর URL (Prefix)।

```python
STATIC_URL = 'static/'
```

৩৬.১৪.2 STATIC_ROOT

STATIC_ROOT হলো Static Files-এর সংগ্রহস্থল (Collection Directory)।

```python
STATIC_ROOT = BASE_DIR / 'staticfiles'
```

৩৬.১৪.3 STATICFILES_DIRS

STATICFILES_DIRS হলো Static Files-এর অতিরিক্ত ডিরেক্টরি।

```python
STATICFILES_DIRS = [
    BASE_DIR / 'static',
    BASE_DIR / 'assets',
]
```

৩৬.১৪.4 Static Files কনফিগারেশন

```python
# Development
STATIC_URL = 'static/'

# Production
STATIC_ROOT = BASE_DIR / 'staticfiles'

# Extra directories
STATICFILES_DIRS = [
    BASE_DIR / 'static',
]

# Custom static files finders
STATICFILES_FINDERS = [
    'django.contrib.staticfiles.finders.FileSystemFinder',
    'django.contrib.staticfiles.finders.AppDirectoriesFinder',
]
```

---

৩৬.15 MEDIA_URL, MEDIA_ROOT

৩৬.১৫.১ MEDIA_URL

MEDIA_URL হলো Media Files-এর URL (Prefix)।

```python
MEDIA_URL = 'media/'
```

৩৬.১৫.2 MEDIA_ROOT

MEDIA_ROOT হলো Media Files-এর সংগ্রহস্থল (Storage Directory)।

```python
MEDIA_ROOT = BASE_DIR / 'media'
```

৩৬.১৫.3 Media Files কনফিগারেশন

```python
# settings.py
MEDIA_URL = 'media/'
MEDIA_ROOT = BASE_DIR / 'media'

# urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ... your URLs
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

---

৩৬.16 DEFAULT_AUTO_FIELD

৩৬.১৬.১ DEFAULT_AUTO_FIELD-এর সংজ্ঞা

DEFAULT_AUTO_FIELD হলো Primary Key-এর ডিফল্ট ফিল্ড টাইপ।

```python
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
```

৩৬.১৬.2 Auto Field Types

Type বিবরণ
AutoField 32-bit integer
BigAutoField 64-bit integer (ডিফল্ট)
SmallAutoField 16-bit integer

৩৬.১৬.3 Model-এ Primary Key

```python
# Default (settings থেকে)
class Post(models.Model):
    title = models.CharField(max_length=100)

# Explicit
class Post(models.Model):
    id = models.BigAutoField(primary_key=True)
    title = models.CharField(max_length=100)
```

---

৩৬.17 settings.py-এর ব্যবহারিক উদাহরণ

৩৬.১৭.১ Development vs Production Settings

```python
# settings/base.py (Common)
BASE_DIR = Path(__file__).resolve().parent.parent
INSTALLED_APPS = [...]
MIDDLEWARE = [...]

# settings/dev.py
from .base import *
DEBUG = True
ALLOWED_HOSTS = ['localhost', '127.0.0.1']
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# settings/prod.py
from .base import *
DEBUG = False
ALLOWED_HOSTS = ['myproject.com', 'www.myproject.com']
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'myproject_db',
        'USER': 'myproject_user',
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

৩৬.১৭.2 Environment Variables

```python
# .env
DJANGO_SECRET_KEY=your-secret-key
DJANGO_DEBUG=False
DB_NAME=myproject_db
DB_USER=myproject_user
DB_PASSWORD=secure_password

# settings.py
import os
from dotenv import load_dotenv

load_dotenv()

SECRET_KEY = os.getenv('DJANGO_SECRET_KEY')
DEBUG = os.getenv('DJANGO_DEBUG', 'False') == 'True'
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('DB_NAME'),
        'USER': os.getenv('DB_USER'),
        'PASSWORD': os.getenv('DB_PASSWORD'),
        'HOST': os.getenv('DB_HOST', 'localhost'),
        'PORT': os.getenv('DB_PORT', '5432'),
    }
}
```

---

───────────

📝 সারাংশ (Summary)

· BASE_DIR Project Root Directory
· SECRET_KEY Cryptographic key (গোপন রাখুন)
· DEBUG Development/Production mode
· ALLOWED_HOSTS অনুমোদিত হোস্ট
· INSTALLED_APPS সক্রিয় Apps
· MIDDLEWARE Request/Response প্রসেসিং
· ROOT_URLCONF URL routing
· TEMPLATES Template engine
· DATABASES Database configuration
· AUTH_PASSWORD_VALIDATORS Password validation
· LANGUAGE_CODE, TIME_ZONE আন্তর্জাতিকীকরণ
· STATIC_URL, STATIC_ROOT Static files
· MEDIA_URL, MEDIA_ROOT Media files
· DEFAULT_AUTO_FIELD Primary key type

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
SECRET_KEY hardcode Environment variable ব্যবহার করুন
DEBUG=True production-এ DEBUG=False দিন
ALLOWED_HOSTS খালি হোস্ট যোগ করুন
SECRET_KEY শেয়ার করা কখনো শেয়ার করবেন না
settings.py Git-এ commit Secret data environment variable-এ রাখুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Environment variables ব্যবহার করুন: Secret Key, DB password environment variable-এ রাখুন।

```python
import os
SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')
```

২. Settings ফাইল আলাদা করুন: Development, Production আলাদা settings।

```
settings/
├── base.py
├── dev.py
└── prod.py
```

৩. .env ফাইল ব্যবহার করুন: Local development-এর জন্য।

```python
from dotenv import load_dotenv
load_dotenv()
```

---

🏋️ ব্যায়াম (Exercises)

১. BASE_DIR-এর পাথ প্রিন্ট করুন।

২. SECRET_KEY পরিবর্তন করুন।

৩. DEBUG=False করে কী হয় দেখুন।

৪. ALLOWED_HOSTS-এ আপনার IP যোগ করুন।

৫. PostgreSQL ডেটাবেস কনফিগার করুন।

৬. TIME_ZONE 'Asia/Dhaka' সেট করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: settings.py এক্সপ্লোরার

```python
# explore_settings.py
import os
import sys
from pathlib import Path

# settings.py ফাইলের পাথ
settings_path = Path('myproject/settings.py')

print("=" * 50)
print("SETTINGS.PY EXPLORER")
print("=" * 50)

with open(settings_path, 'r') as file:
    content = file.read()
    lines = content.split('\n')

print(f"Total lines: {len(lines)}")
print("\nImportant settings:")

# গুরুত্বপূর্ণ সেটিংস খোঁজা
important_settings = [
    'BASE_DIR', 'SECRET_KEY', 'DEBUG', 'ALLOWED_HOSTS',
    'INSTALLED_APPS', 'MIDDLEWARE', 'DATABASES',
    'LANGUAGE_CODE', 'TIME_ZONE', 'STATIC_URL'
]

for setting in important_settings:
    for line in lines:
        if line.strip().startswith(setting):
            print(f"{setting}: {line.strip()[len(setting):]}")
            break
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ settings.py:

```python
# settings/base.py
import os
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent.parent

SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    # Third-party
    'rest_framework',
    'corsheaders',
    'debug_toolbar',
    # Local
    'courses',
    'accounts',
    'payments',
    'certificates',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    'debug_toolbar.middleware.DebugToolbarMiddleware',
]

ROOT_URLCONF = 'skillion.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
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

WSGI_APPLICATION = 'skillion.wsgi.application'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.environ.get('DB_NAME', 'skillion_db'),
        'USER': os.environ.get('DB_USER', 'skillion_user'),
        'PASSWORD': os.environ.get('DB_PASSWORD'),
        'HOST': os.environ.get('DB_HOST', 'localhost'),
        'PORT': os.environ.get('DB_PORT', '5432'),
    }
}

AUTH_PASSWORD_VALIDATORS = [...]

LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'Asia/Dhaka'
USE_I18N = True
USE_TZ = True

STATIC_URL = 'static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_DIRS = [BASE_DIR / 'static']

MEDIA_URL = 'media/'
MEDIA_ROOT = BASE_DIR / 'media'

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

# settings/dev.py
from .base import *

DEBUG = True
ALLOWED_HOSTS = ['localhost', '127.0.0.1']

# settings/prod.py
from .base import *

DEBUG = False
ALLOWED_HOSTS = ['skillion.com', 'www.skillion.com']
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: settings.py কী?

উত্তর: settings.py হলো Django Project-এর কনফিগারেশন ফাইল। এতে Project-এর সব সেটিংস থাকে।

---

প্রশ্ন ২: SECRET_KEY কী কাজ করে?

উত্তর: SECRET_KEY Cryptographic signing-এর জন্য ব্যবহৃত হয়। এটি session, CSRF, password reset-এর জন্য দরকার।

---

প্রশ্ন ৩: DEBUG=True এবং DEBUG=False-এর মধ্যে পার্থক্য কী?

উত্তর: DEBUG=True Error details দেখায়, static files serve করে। DEBUG=False Production mode, custom error pages দেখায়।

---

প্রশ্ন ৪: ALLOWED_HOSTS কেন দরকার?

উত্তর: ALLOWED_HOSTS বলে কোন হোস্ট থেকে রিকোয়েস্ট নেওয়া যাবে। এটি Security-এর জন্য গুরুত্বপূর্ণ।

---

প্রশ্ন ৫: INSTALLED_APPS কী?

উত্তর: INSTALLED_APPS হলো সক্রিয় Apps-এর তালিকা। Django এবং custom apps এখানে যোগ করতে হয়।

---

প্রশ্ন ৬: STATIC_URL এবং STATIC_ROOT-এর মধ্যে পার্থক্য কী?

উত্তর: STATIC_URL হলো static files-এর URL (যেমন: /static/), STATIC_ROOT হলো static files-এর সংগ্রহস্থল (যেখানে collectstatic করে)।

---

প্রশ্ন ৭: settings.py-এ Secret Key কীভাবে নিরাপদ রাখবেন?

উত্তর: Environment variable ব্যবহার করুন, .env ফাইলে রাখুন, Git-এ commit করবেন না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 36 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই