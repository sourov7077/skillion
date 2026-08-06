অধ্যায় ৬১: Template Loaders

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Template Context সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Template Loaders (টেমপ্লেট লোডার) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Template Loaders হলো Django Template System-এর অভ্যন্তরীণ (Internal) অংশ যা Template খোঁজে এবং লোড করে। এই অধ্যায়ে আমরা Template Loaders-এর প্রতিটি দিক, প্রতিটি টাইপ, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Template Loader কী এবং কেন এটি দরকার
• FileSystem Loader
• AppDirectories Loader
• Cached Loader
• Loader Order
• Custom Template Loader
• Template Search Path
• Template Loading Process
• Template Loader-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬১.১ Template Loader কী?

৬১.১.১ Template Loader-এর সংজ্ঞা

Template Loader (টেমপ্লেট লোডার) হলো Django-র একটি কম্পোনেন্ট যা Template খোঁজে এবং লোড (Load) করে। এটি Template Engine-কে বলে—"এই Template-টি কোথায় আছে এবং কীভাবে এটি লোড করতে হয়"।

সহজ ভাষায়: Template Loader হলো ফাইল খোঁজার সিস্টেম—যে টেমপ্লেটের নাম দেওয়া হয়, তা কোথায় আছে তা খোঁজে এবং লোড করে।

৬১.১.2 Template Loader-এর সাদৃশ্য (Analogy)

Template Loader বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরিতে একটি বই খুঁজছেন। আপনি লাইব্রেরিয়ানকে (Template Loader) বইয়ের নাম বলেন। লাইব্রেরিয়ান বইটি খোঁজে—প্রথমে এই শেলফে, তারপর ওই শেলফে—এবং যখন পায়, তখন আপনার হাতে দেয়।

Template Loader ঠিক তেমনই—এটি Template খোঁজে এবং লোড করে।

৬১.১.3 Template Loader-এর প্রকারভেদ

```
Template Loaders
│
├── FileSystem Loader
│   └── (DIRS থেকে খোঁজে)
│
├── AppDirectories Loader
│   └── (APP_DIRS থেকে খোঁজে)
│
├── Cached Loader
│   └── (Cache করে)
│
└── Custom Loader
    └── (Database, CDN, ইত্যাদি)
```

৬১.১.4 Template Loader-এর কাজ

```
1. Template Name → Template Loader
2. Loader Search Paths → খোঁজে
3. Template Found → Load করে
4. Template Not Found → TemplateDoesNotExist Exception
```

---

৬১.2 FileSystem Loader

৬১.২.১ FileSystem Loader কী?

FileSystem Loader ফাইল সিস্টেম থেকে Template খোঁজে। এটি DIRS Settings-এ উল্লেখিত Directory গুলোতে খোঁজে।

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [
            BASE_DIR / 'templates',           # Project-level
            BASE_DIR / 'shared_templates',     # Shared
        ],
        'APP_DIRS': False,  # FileSystem Loader ব্যবহার করলে False
        'OPTIONS': {
            'loaders': [
                'django.template.loaders.filesystem.Loader',
            ],
        },
    },
]
```

৬১.২.2 FileSystem Loader-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: 'DIRS': [BASE_DIR / 'templates']
───────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template Search Paths নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
templates/ ফোল্ডারকে Search Path হিসেবে যোগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
FileSystem Loader খোঁজার জন্য কোনো Path পেত না।

───────────
Word 1: DIRS
━━━━━━━━━━━━━━━
অর্থ: Directories
উদ্দেশ্য: Template Search Paths
Type: লিস্ট (List)

───────────
Word 2: BASE_DIR / 'templates'
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template Directory
উদ্দেশ্য: Project Root-এর templates/ ফোল্ডার

───────────
Line: 'loaders': ['django.template.loaders.filesystem.Loader']
───────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
FileSystem Loader ব্যবহার করার জন্য।

───────────
Word 1: loaders
━━━━━━━━━━━━━━━━
অর্থ: Template Loaders
উদ্দেশ্য: কোন Loader ব্যবহার করতে হবে তা নির্ধারণ করে

───────────
Word 2: django.template.loaders.filesystem.Loader
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: FileSystem Loader Class
উদ্দেশ্য: ফাইল সিস্টেম থেকে Template খোঁজার জন্য

৬১.২.3 FileSystem Loader Search Order

```
1. DIRS-এর প্রথম Directory
2. DIRS-এর দ্বিতীয় Directory
3. ... (সব DIRS খোঁজে)
4. না পেলে TemplateDoesNotExist
```

---

৬১.3 AppDirectories Loader

৬১.৩.১ AppDirectories Loader কী?

AppDirectories Loader প্রতিটি App-এর templates/ ফোল্ডার থেকে Template খোঁজে।

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,  # AppDirectories Loader ব্যবহার করে
        'OPTIONS': {
            'loaders': [
                'django.template.loaders.app_directories.Loader',
            ],
        },
    },
]
```

৬১.৩.2 AppDirectories Loader-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: 'APP_DIRS': True
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
AppDirectories Loader সক্রিয় করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
প্রতিটি App-এর templates/ ফোল্ডার খোঁজে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
App-এর Template খোঁজা যেত না।

───────────
Word 1: APP_DIRS
━━━━━━━━━━━━━━━━━
অর্থ: App Directories
উদ্দেশ্য: App-level Templates খোঁজার জন্য
Type: Boolean (True/False)

───────────
Line: 'loaders': ['django.template.loaders.app_directories.Loader']
───────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
AppDirectories Loader ব্যবহার করার জন্য。

───────────
Word 1: django.template.loaders.app_directories.Loader
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: AppDirectories Loader Class
উদ্দেশ্য: App-এর templates/ ফোল্ডার থেকে Template খোঁজার জন্য

৬১.৩.3 AppDirectories Loader Search Order

```
1. INSTALLED_APPS-এর প্রথম App
2. INSTALLED_APPS-এর দ্বিতীয় App
3. ... (সব App খোঁজে)
4. না পেলে TemplateDoesNotExist
```

৬১.৩.4 App Structure

```
myproject/
├── manage.py
├── myproject/
│   └── settings.py
├── blog/                    # App 1
│   ├── templates/
│   │   └── blog/           # App namespace
│   │       ├── list.html
│   │       └── detail.html
│   └── models.py
└── shop/                    # App 2
    ├── templates/
    │   └── shop/           # App namespace
    │       ├── list.html
    │       └── detail.html
    └── models.py
```

---

৬১.4 Cached Loader

৬১.৪.১ Cached Loader কী?

Cached Loader Template ক্যাশ (Cache) করে, যা পারফরম্যান্স উন্নত করে। এটি ডেভেলপমেন্টের সময় ব্যবহার করা উচিত নয় (কারণ Template পরিবর্তন হলে Cache আপডেট হয় না)।

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'OPTIONS': {
            'loaders': [
                ('django.template.loaders.cached.Loader', [
                    'django.template.loaders.filesystem.Loader',
                    'django.template.loaders.app_directories.Loader',
                ]),
            ],
        },
    },
]
```

৬১.৪.2 Cached Loader-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: ('django.template.loaders.cached.Loader', [...])
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Cached Loader ব্যবহার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Template Load করে এবং Cache করে রাখে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
প্রতিবার Template Load হতো (ধীর)।

───────────
Word 1: cached.Loader
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Cached Loader
উদ্দেশ্য: Template Cache করার জন্য

───────────
Word 2: [...]
━━━━━━━━━━━━━━━
অর্থ: Loader List
উদ্দেশ্য: Cached Loader-এর ভিতরে অন্য Loaders

───────────
Example:

```python
# Development (No Cache)
'loaders': [
    'django.template.loaders.filesystem.Loader',
    'django.template.loaders.app_directories.Loader',
]

# Production (With Cache)
'loaders': [
    ('django.template.loaders.cached.Loader', [
        'django.template.loaders.filesystem.Loader',
        'django.template.loaders.app_directories.Loader',
    ]),
]
```

৬১.৪.3 Cached Loader-এর সুবিধা

সুবিধা বিবরণ
দ্রুত Template Cache থেকে Load হয়
পারফরম্যান্স ডিস্ক I/O কমায়
মেমোরি Template অবজেক্ট Cache করে

৬১.৪.4 Cached Loader-এর অসুবিধা

অসুবিধা বিবরণ
Cache Update Template পরিবর্তন হলে Cache আপডেট হয় না
ডেভেলপমেন্ট ডেভেলপমেন্টে ব্যবহার করা উচিত নয়
মেমোরি বেশি মেমোরি ব্যবহার করে

---

৬১.5 Loader Order

৬১.৫.১ Loader Order-এর গুরুত্ব

Loader Order গুরুত্বপূর্ণ কারণ এটি নির্ধারণ করে কোন Loader আগে Template খোঁজে।

```python
# settings.py
TEMPLATES = [
    {
        'OPTIONS': {
            'loaders': [
                # 1. FileSystem Loader (DIRS)
                'django.template.loaders.filesystem.Loader',
                # 2. AppDirectories Loader (APP_DIRS)
                'django.template.loaders.app_directories.Loader',
            ],
        },
    },
]
```

৬১.৫.2 Loader Order Example

```python
# Project Structure
templates/
    base.html          # Project-level
    header.html        # Project-level

blog/templates/
    blog/
        list.html      # App-level
        detail.html    # App-level

shop/templates/
    shop/
        list.html      # App-level
        detail.html    # App-level

# Loader Order
1. FileSystem Loader → templates/base.html
2. FileSystem Loader → templates/header.html
3. AppDirectories Loader → blog/templates/blog/list.html
4. AppDirectories Loader → shop/templates/shop/list.html
```

৬১.৫.3 Override Order

```python
# If same template name exists in multiple locations
# First loader wins

# Example: 'list.html'
# 1. FileSystem Loader → templates/list.html (if exists)
# 2. AppDirectories Loader → blog/templates/blog/list.html

# To override, place template in earlier loader
```

---

৬১.6 Custom Template Loader

৬১.৬.১ Custom Loader তৈরি করা

```python
# loaders.py
from django.template import TemplateDoesNotExist
from django.template.loaders.base import Loader

class DatabaseLoader(Loader):
    """
    Database থেকে Template Load করে।
    """
    def __init__(self, engine):
        super().__init__(engine)
        self.model = get_model('myapp', 'Template')
    
    def get_template(self, template_name, skip=None):
        """
        Database থেকে Template খোঁজে।
        """
        try:
            template_obj = self.model.objects.get(name=template_name)
            return template_obj.content, template_obj.name
        except self.model.DoesNotExist:
            raise TemplateDoesNotExist(template_name)
    
    def get_template_sources(self, template_name):
        """
        Template Source খোঁজে।
        """
        if self.model.objects.filter(name=template_name).exists():
            yield template_name

# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'OPTIONS': {
            'loaders': [
                'myapp.loaders.DatabaseLoader',
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],
        },
    },
]
```

৬১.৬.2 Custom Loader-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.template.loaders.base import Loader
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Base Loader ইম্পোর্ট করার জন্য।

───────────
Word 1: Loader
━━━━━━━━━━━━━━━
অর্থ: Base Loader Class
উদ্দেশ্য: Custom Loader তৈরি করার জন্য

───────────
Line: class DatabaseLoader(Loader):
───────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Loader তৈরি করার জন্য。

───────────
Line: def get_template(self, template_name, skip=None):
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template লোড করার জন্য।

───────────
Line: template_obj = self.model.objects.get(name=template_name)
──────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Database থেকে Template খোঁজার জন্য।

───────────
Line: return template_obj.content, template_obj.name
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template Content এবং Name রিটার্ন করার জন্য।

───────────
Line: raise TemplateDoesNotExist(template_name)
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template না পেলে Exception Raise করার জন্য।

---

৬১.7 Template Search Path

৬১.৭.১ Search Path Order

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [
            BASE_DIR / 'templates',
            BASE_DIR / 'shared_templates',
        ],
        'APP_DIRS': True,
        'OPTIONS': {
            'loaders': [
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],
        },
    },
]
```

৬১.৭.২ Search Path Explanation

```
1. FileSystem Loader:
   ├── BASE_DIR / 'templates'
   └── BASE_DIR / 'shared_templates'

2. AppDirectories Loader:
   ├── INSTALLED_APPS[0] / 'templates'
   ├── INSTALLED_APPS[1] / 'templates'
   └── ... (সব App)

3. Not Found → TemplateDoesNotExist
```

৬১.৭.3 Template Name Resolution

```html
<!-- Template: 'blog/list.html' -->
1. FileSystem Loader:
   ├── templates/blog/list.html
   └── shared_templates/blog/list.html

2. AppDirectories Loader:
   ├── blog/templates/blog/list.html
   ├── shop/templates/blog/list.html
   └── ... (সব App)

3. Not Found → TemplateDoesNotExist
```

---

৬১.8 Template Loading Process

৬১.৮.১ Complete Loading Process

```
1. render() → Template Name
        ↓
2. Template Engine → Loader List
        ↓
3. Loader 1 → Search
        ↓
4. Found? → Yes → Load Template
        ↓
5. No → Loader 2 → Search
        ↓
6. Found? → Yes → Load Template
        ↓
7. No → ... (সব Loader)
        ↓
8. Not Found → TemplateDoesNotExist
```

৬১.৮.২ Loading Process-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Step 1: render(request, 'blog/list.html', context)
────────────────────────────────────────────────────────

🔍 **এই স্টেপের উদ্দেশ্য (Why this step exists):)
Template রেন্ডার করার Request।

───────────
Step 2: Template Engine → Loader List
─────────────────────────────────────────

🔍 **এই স্টেপের উদ্দেশ্য (Why this step exists):)
Loader List থেকে প্রথম Loader নির্বাচন করে।

───────────
Step 3: FileSystem Loader → Search
───────────────────────────────────────

🔍 **এই স্টেপের উদ্দেশ্য (Why this step exists):)
DIRS-এ Template খোঁজে।

───────────
Step 4: Found? → Yes → Load Template
─────────────────────────────────────────

🔍 **এই স্টেপের উদ্দেশ্য (Why this step exists):)
Template Found হলে Load করে।

───────────
Step 5: No → AppDirectories Loader → Search
─────────────────────────────────────────────────

🔍 **এই স্টেপের উদ্দেশ্য (Why this step exists):)
App-এর templates/ ফোল্ডারে খোঁজে。

───────────
Step 6: Not Found → TemplateDoesNotExist
─────────────────────────────────────────────

🔍 **এই স্টেপের উদ্দেশ্য (Why this step exists):)
Template না পেলে Exception Raise করে।

---

৬১.9 Template Loaders-এর ব্যবহারিক উদাহরণ

৬১.৯.১ Complete Template Configuration

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [
            BASE_DIR / 'templates',
            BASE_DIR / 'shared_templates',
        ],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
            'loaders': [
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],
            'debug': True,
        },
    },
]

# Production
if not DEBUG:
    TEMPLATES[0]['OPTIONS']['loaders'] = [
        ('django.template.loaders.cached.Loader', [
            'django.template.loaders.filesystem.Loader',
            'django.template.loaders.app_directories.Loader',
        ]),
    ]
```

৬১.৯.2 Project Structure

```
myproject/
├── manage.py
├── myproject/
│   └── settings.py
├── templates/                    # Project-level (FileSystem)
│   ├── base.html
│   ├── header.html
│   └── footer.html
├── shared_templates/             # Shared (FileSystem)
│   └── components/
│       ├── card.html
│       └── button.html
├── blog/                         # App 1 (AppDirectories)
│   ├── templates/
│   │   └── blog/
│   │       ├── list.html
│   │       └── detail.html
│   └── models.py
├── shop/                         # App 2 (AppDirectories)
│   ├── templates/
│   │   └── shop/
│   │       ├── list.html
│   │       └── detail.html
│   └── models.py
└── accounts/                     # App 3 (AppDirectories)
    ├── templates/
    │   └── accounts/
    │       ├── login.html
    │       └── register.html
    └── models.py
```

৬১.৯.3 Template Usage

```html
<!-- Using templates -->
{% extends 'base.html' %}                    <!-- templates/base.html -->
{% include 'header.html' %}                 <!-- templates/header.html -->

{% include 'components/card.html' %}        <!-- shared_templates/components/card.html -->

<!-- Blog templates -->
{% include 'blog/list.html' %}              <!-- blog/templates/blog/list.html -->

<!-- Shop templates -->
{% include 'shop/list.html' %}              <!-- shop/templates/shop/list.html -->

<!-- Accounts templates -->
{% include 'accounts/login.html' %}         <!-- accounts/templates/accounts/login.html -->
```

---

───────────

📝 সারাংশ (Summary)

· Template Loader Template খোঁজে এবং লোড করে
· FileSystem Loader DIRS থেকে খোঁজে
· AppDirectories Loader App-এর templates/ থেকে খোঁজে
· Cached Loader Template Cache করে
· Loader Order প্রথম Loader-ই জেতে
· Custom Loader Database, CDN ইত্যাদি থেকে Load করতে পারে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
DIRS ভুলে যাওয়া Project-level Template দরকার হলে যোগ করুন
APP_DIRS False রাখা App Template দরকার হলে True দিন
Loader Order ভুল সঠিক Order মেনে চলুন
Cached Loader ডেভেলপমেন্টে ডেভেলপমেন্টে Cached Loader ব্যবহার করবেন না

---

💡 পেশাদার টিপস (Professional Tips)

১. FileSystem Loader ব্যবহার করুন: Project-level Template-এর জন্য।

```python
'DIRS': [BASE_DIR / 'templates']
```

২. AppDirectories Loader ব্যবহার করুন: App-level Template-এর জন্য।

```python
'APP_DIRS': True
```

৩. Cached Loader ব্যবহার করুন: Production-এর জন্য।

```python
'loaders': [('django.template.loaders.cached.Loader', [...] )]
```

---

🏋️ ব্যায়াম (Exercises)

১. FileSystem Loader কনফিগার করুন।

২. AppDirectories Loader কনফিগার করুন।

৩. Cached Loader কনফিগার করুন।

৪. Custom Loader তৈরি করুন।

৫. Loader Order পরিবর্তন করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Custom Template Loader

```python
# loaders.py
from django.template import TemplateDoesNotExist
from django.template.loaders.base import Loader
from django.core.cache import cache

class CacheLoader(Loader):
    """
    Cache থেকে Template Load করে।
    """
    def __init__(self, engine):
        super().__init__(engine)
        self.cache_key = 'template_'
    
    def get_template(self, template_name, skip=None):
        """
        Cache থেকে Template খোঁজে।
        """
        cache_key = f'{self.cache_key}{template_name}'
        template_content = cache.get(cache_key)
        
        if template_content:
            return template_content, template_name
        
        raise TemplateDoesNotExist(template_name)
    
    def get_template_sources(self, template_name):
        """
        Template Source খোঁজে।
        """
        cache_key = f'{self.cache_key}{template_name}'
        if cache.get(cache_key):
            yield template_name

# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'OPTIONS': {
            'loaders': [
                'myapp.loaders.CacheLoader',
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],
        },
    },
]
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Template Loaders:

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [
            BASE_DIR / 'templates',
            BASE_DIR / 'shared_templates',
        ],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
                'skillion.context_processors.site_info',
                'skillion.context_processors.categories',
            ],
            'loaders': [
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],
            'debug': DEBUG,
        },
    },
]

# Production Cached Loader
if not DEBUG:
    TEMPLATES[0]['OPTIONS']['loaders'] = [
        ('django.template.loaders.cached.Loader', [
            'django.template.loaders.filesystem.Loader',
            'django.template.loaders.app_directories.Loader',
        ]),
    ]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Template Loader কী?

উত্তর: Template Loader হলো Django-র একটি কম্পোনেন্ট যা Template খোঁজে এবং লোড করে।

---

প্রশ্ন ২: FileSystem Loader এবং AppDirectories Loader-এর মধ্যে পার্থক্য কী?

উত্তর: FileSystem Loader DIRS থেকে খোঁজে, AppDirectories Loader App-এর templates/ থেকে খোঁজে।

---

প্রশ্ন ৩: Cached Loader কী?

উত্তর: Cached Loader Template Cache করে, যা পারফরম্যান্স উন্নত করে। Production-এ ব্যবহার করা উচিত।

---

প্রশ্ন ৪: Loader Order কেন গুরুত্বপূর্ণ?

উত্তর: Loader Order নির্ধারণ করে কোন Loader আগে Template খোঁজে। প্রথম Loader-ই জেতে।

---

প্রশ্ন ৫: Custom Loader কীভাবে তৈরি করবেন?

উত্তর: Loader Class থেকে Inheritance নিয়ে get_template() Method Override করতে হয়।

---

প্রশ্ন ৬: Template Search Path কী?

উত্তর: Template Search Path হলো Directory গুলো যেখানে Template Loader খোঁজে। DIRS এবং APP_DIRS দ্বারা নির্ধারিত হয়।

---

প্রশ্ন ৭: Template Loading Process কী?

উত্তর: Template Loading Process হলো Loader List অনুযায়ী Template খোঁজার প্রক্রিয়া। Found হলে Load করে, না পেলে TemplateDoesNotExist Exception দেয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 61 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই