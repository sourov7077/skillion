━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১১: Django অ্যাডমিনে মডেল রেজিস্ট্রেশন (Admin Registration)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django অ্যাডমিন প্যানেল হলো একটি শক্তিশালী, স্বয়ংক্রিয়ভাবে উৎপন্ন ইন্টারফেস যা আপনার প্রকল্পের মডেলগুলোর ডেটা পরিচালনা করতে ব্যবহৃত হয়। অ্যাডমিন প্যানেলে কোনো মডেল দেখানোর জন্য প্রথমে সেই মডেলকে রেজিস্টার (register) করতে হয়। এই অধ্যায়ে আমরা Django অ্যাডমিনে মডেল রেজিস্ট্রেশন প্রক্রিয়া বিস্তারিতভাবে শিখব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• অ্যাডমিন রেজিস্ট্রেশন কী এবং কেন প্রয়োজন
• admin.py ফাইলের ভূমিকা
• admin.site.register() মেথডের বিস্তারিত
• মডেল রেজিস্ট্রেশনের বিভিন্ন পদ্ধতি
• ডেকোরেটর ব্যবহার করে রেজিস্ট্রেশন
• কাস্টম অ্যাডমিন ক্লাস তৈরি
• একাধিক মডেল রেজিস্ট্রেশন
• রেজিস্ট্রেশন না করলে কী হয়
• অ্যাডমিন সাইট কনফিগারেশন

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১১.১ অ্যাডমিন রেজিস্ট্রেশন কী?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.১.১ অ্যাডমিন রেজিস্ট্রেশনের সংজ্ঞা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অ্যাডমিন রেজিস্ট্রেশন (Admin Registration) হলো Django অ্যাডমিন ইন্টারফেসে একটি মডেলকে পরিচিত করানোর প্রক্রিয়া। যখন আপনি একটি মডেল তৈরি করেন, ডিফল্টভাবে সেটি অ্যাডমিন প্যানেলে প্রদর্শিত হয় না। আপনাকে স্পষ্টভাবে বলে দিতে হবে যে "এই মডেলটি অ্যাডমিন প্যানেলে দেখাও" — এই কাজটিকেই অ্যাডমিন রেজিস্ট্রেশন বলে।

সহজ ভাষায়: ধরুন আপনার একটি স্কুলের ডেটাবেস আছে। আপনি Student নামে একটি মডেল তৈরি করেছেন। কিন্তু অ্যাডমিন প্যানেলে গেলে আপনি Student-এর ডেটা দেখতে পাবেন না যতক্ষণ না আপনি সেটিকে রেজিস্টার করবেন। রেজিস্ট্রেশন করলে অ্যাডমিন প্যানেলে একটি নতুন সেকশন যোগ হয় যেখানে আপনি Student-এর সব রেকর্ড দেখতে, যোগ করতে, সম্পাদনা করতে এবং মুছতে পারবেন।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.১.২ কেন অ্যাডমিন রেজিস্ট্রেশন প্রয়োজন?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১. নিরাপত্তা: সব মডেল ডিফল্টভাবে অ্যাডমিনে দেখানো হয় না — এটি একটি নিরাপত্তা ফিচার। আপনি শুধুমাত্র那些 মডেলগুলোই দেখাতে চান যা অ্যাডমিন ব্যবহারকারীদের জন্য প্রাসঙ্গিক।

২. কন্ট্রোল: প্রতিটি মডেলের জন্য আপনি আলাদাভাবে কাস্টমাইজেশন করতে পারেন — কোন ফিল্ড দেখাবে, কোনটি লুকাবে, কীভাবে ডেটা প্রদর্শিত হবে ইত্যাদি।

৩. পৃথকীকরণ: বিভিন্ন মডেলের জন্য আলাদা অ্যাডমিন ক্লাস তৈরি করতে পারেন, যা ডেটা ম্যানেজমেন্টকে আরও সংগঠিত করে।

৪. অপশনাল এক্সপোজার: কিছু মডেল শুধুমাত্র ব্যাকএন্ডের জন্য হতে পারে যা অ্যাডমিন ব্যবহারকারীদের দেখানোর প্রয়োজন নেই।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.১.৩ অ্যাডমিন রেজিস্ট্রেশনের প্রাথমিক ধারণা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা একটি সাধারণ ব্লগ অ্যাপ্লিকেশন উদাহরণ হিসেবে ব্যবহার করব। ধরা যাক আমাদের blog অ্যাপে Post নামে একটি মডেল আছে:

```python
# blog/models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    published_date = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title
```

এই মডেলটি অ্যাডমিন প্যানেলে দেখানোর জন্য আমাদের admin.py ফাইলে এটি রেজিস্টার করতে হবে।

---

১১১.২ admin.py ফাইলের ভূমিকা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.২.১ admin.py কী?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

প্রতিটি Django অ্যাপে একটি admin.py ফাইল থাকে (যদিও এটি ডিফল্টভাবে তৈরি নাও হতে পারে, আপনাকে নিজে তৈরি করতে হবে)। এই ফাইলটি专门 অ্যাডমিন কনফিগারেশনের জন্য। এখানে আপনি:

· কোন মডেল অ্যাডমিনে দেখাবে
· কীভাবে দেখাবে (কোন ফিল্ড, কোন ফিল্টার, কোন সার্চ)
· কী কী অ্যাকশন নেওয়া যাবে
· কাস্টম ফর্ম ব্যবহার করবেন কিনা
· ইনলাইন মডেল দেখাবেন কিনা
· ইত্যাদি কনফিগার করেন

Django Source Code থেকে admin.py-এর ধারণা:

```python
# django/contrib/admin/__init__.py (সংশ্লিষ্ট অংশ)

def register(self, model_or_iterable, admin_class=None, **options):
    """
    Registers the given model(s) with the given admin class.
    """
    # মডেল রেজিস্ট্রেশনের ইন্টারনাল লজিক
    pass
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.২.২ admin.py ফাইলের স্ট্যান্ডার্ড স্ট্রাকচার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# blog/admin.py

from django.contrib import admin
from .models import Post

# এখানে রেজিস্ট্রেশন কোড আসবে
```

এই ফাইলটি সাধারণত এই রকম দেখায়:

1. django.contrib.admin থেকে admin ইমপোর্ট
2. মডেল ইমপোর্ট (.models থেকে)
3. রেজিস্ট্রেশন কোড

---

১১১.৩ admin.site.register() মেথড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৩.১ মেথডের পরিচয়

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 admin.site.register() Function
─────────────────────────────────────

🎯 Purpose:
একটি মডেল (বা একাধিক মডেল) কে Django অ্যাডমিন সাইটে রেজিস্টার করার জন্য এই মেথড ব্যবহার করা হয়। রেজিস্টার করার পর মডেলটি অ্যাডমিন ইন্টারফেসে প্রদর্শিত হয় এবং ব্যবহারকারীরা CRUD (Create, Read, Update, Delete) অপারেশন করতে পারে।

📝 Syntax:

```python
admin.site.register(model, admin_class=None, **options)
```

📋 Parameters:

Parameter 1: model
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: মডেল ক্লাস (Model Class) অথবা মডেল ক্লাসের ইটারেবল (Iterable)
· Required/Optional: Required (আবশ্যক)
· Default Value: None
· Description: যে মডেলটি রেজিস্টার করতে চান। একটি মডেল দিতে পারেন অথবা একটি লিস্ট/টাপল আকারে একাধিক মডেল দিতে পারেন।
· Example: Post, [Post, Comment], (Post, Comment)

Parameter 2: admin_class
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: ModelAdmin এর সাবক্লাস (Subclass of ModelAdmin)
· Required/Optional: Optional (ঐচ্ছিক)
· Default Value: None
· Description: এই মডেলের জন্য কাস্টম অ্যাডমিন ক্লাস। যদি না দেন, ডিফল্ট ModelAdmin ব্যবহার হবে।
· Example: PostAdmin

**Parameter 3: options
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: কীওয়ার্ড আর্গুমেন্টস (Keyword Arguments)
· Required/Optional: Optional (ঐচ্ছিক)
· Default Value: None
· Description: ModelAdmin-এর অ্যাট্রিবিউটগুলো সরাসরি কীওয়ার্ড আর্গুমেন্ট হিসেবে দিতে পারেন।
· Example: list_display=['title', 'published_date']

🔄 Return Type:
কিছু রিটার্ন করে না (Returns None)

⚠️ Exceptions:

· AlreadyRegistered: যদি একই মডেল আগেই রেজিস্টার করা হয়ে থাকে
· ImproperlyConfigured: যদি ভুল কনফিগারেশন থাকে

⚙️ Internal Workflow:

1. চেক করে মডেলটি ইতিমধ্যে রেজিস্টার করা আছে কিনা
2. যদি admin_class না দেওয়া থাকে, ডিফল্ট ModelAdmin ব্যবহার করে
3. options থেকে ModelAdmin অ্যাট্রিবিউট সেট করে
4. মডেলটিকে অভ্যন্তরীণ রেজিস্ট্রি (registry) তে যোগ করে
5. অ্যাডমিন URL কনফিগার করে

📝 Examples:

Example 1: সবচেয়ে সরল রেজিস্ট্রেশন

```python
from django.contrib import admin
from .models import Post

admin.site.register(Post)
```

Example 2: একাধিক মডেল রেজিস্ট্রেশন

```python
from django.contrib import admin
from .models import Post, Comment, Category

admin.site.register([Post, Comment, Category])
```

Example 3: কাস্টম অ্যাডমিন ক্লাস সহ

```python
from django.contrib import admin
from .models import Post

class PostAdmin(admin.ModelAdmin):
    list_display = ['title', 'published_date']
    search_fields = ['title', 'content']

admin.site.register(Post, PostAdmin)
```

Example 4: কীওয়ার্ড আর্গুমেন্ট সহ

```python
from django.contrib import admin
from .models import Post

admin.site.register(Post, list_display=['title', 'published_date'])
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৩.২ admin.site.register() - লাইন বাই লাইন ব্যাখ্যা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা এই কোডটি বিস্তারিত বিশ্লেষণ করব:

```python
admin.site.register(Post, PostAdmin)
```

───────────
Line 1: admin.site.register(Post, PostAdmin)
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
এই লাইনটি Post মডেলটিকে Django অ্যাডমিন ইন্টারফেসে রেজিস্টার করার জন্য বিদ্যমান। PostAdmin ক্লাসটি ব্যবহার করে কাস্টমাইজেশন সহ Post মডেলটি অ্যাডমিনে দেখানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):

1. admin হচ্ছে django.contrib.admin মডিউল
2. site হচ্ছে অ্যাডমিন সাইটের ইনস্ট্যান্স (DefaultAdminSite)
3. register() মেথড কল করে Post মডেল এবং PostAdmin ক্লাস পাঠায়
4. Django অভ্যন্তরীণভাবে Post মডেলটিকে রেজিস্ট্রিতে সংরক্ষণ করে
5. অ্যাডমিন URL প্যাটার্ন তৈরি করে

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Post মডেলটি অ্যাডমিন প্যানেলে প্রদর্শিত হতো না। এমনকি সুপার ইউজারও Post মডেলের কোনো ডেটা অ্যাডমিন প্যানেল থেকে ম্যানেজ করতে পারতেন না। ডেটা শুধু ডেটাবেসে থাকত কিন্তু অ্যাডমিন UI তে দেখা যেত না।

🧠 Django Internal Behaviour:
Django যখন সার্ভার স্টার্ট করে, তখন প্রতিটি অ্যাপের admin.py ফাইল লোড করে। admin.site.register() কল করলে Django সেই মডেলটিকে _registry নামক অভ্যন্তরীণ ডিকশনারিতে সংরক্ষণ করে। এই ডিকশনারির কী হচ্ছে মডেল ক্লাস এবং ভ্যালু হচ্ছে ModelAdmin ক্লাস (বা তার ইনস্ট্যান্স)।

```python
# Django Internal Registry Structure (আনুমানিক)
_registry = {
    Post: PostAdmin,  # রেজিস্টার করার পর এই রকম হয়
    Comment: CommentAdmin,
}
```

🐍 Python Internal Behaviour:
Python এখানে admin.site একটি অবজেক্ট যার register একটি মেথড। Python প্রথমে admin মডিউল থেকে site অ্যাট্রিবিউট খুঁজে বের করে, তারপর সেই অবজেক্টের register মেথডকে কল করে। মেথড কলের সময় Post এবং PostAdmin আর্গুমেন্ট হিসেবে পাস হয়।

💼 Real Project Usage:
Skillion প্রজেক্টে আমরা Course, Student, Teacher, Enrollment ইত্যাদি মডেল রেজিস্টার করব। প্রতিটি মডেলের জন্য আলাদা ModelAdmin ক্লাস তৈরি করে কাস্টমাইজেশন করব।

───────────
Word 1: admin
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: অ্যাডমিন (Administrator) — প্রশাসক

উদ্দেশ্য: Django অ্যাডমিন ইন্টারফেস অ্যাক্সেস করার জন্য

Grammar: এটি একটি Python মডিউল অথবা প্যাকেজের নাম

Python/Django কেন ব্যবহার করে: Django-এর অ্যাডমিন ফিচারগুলো অ্যাক্সেস করার জন্য। django.contrib.admin প্যাকেজের একটি সংক্ষিপ্ত নাম।

উদাহরণ:

```python
from django.contrib import admin  # এভাবে ইমপোর্ট করে
```

Django Internal Architecture:
django.contrib.admin একটি বিল্ট-ইন অ্যাপ যা Django প্রকল্পের INSTALLED_APPS-এ অন্তর্ভুক্ত থাকে। এটি অ্যাডমিন ইন্টারফেসের সব ফিচার প্রদান করে। যখন সার্ভার রান করে, এটি অটো-ডিসকভারি প্রক্রিয়ায় প্রতিটি অ্যাপের admin.py ফাইল খোঁজে।

কোথায় ইন্সটল হয়:
Django ইনস্টল করার সময় এটি স্বয়ংক্রিয়ভাবে ইন্সটল হয় কারণ এটি Django-এর কোর অংশ।

Package Structure:

```
django/
└── contrib/
    └── admin/
        ├── __init__.py
        ├── sites.py  # admin.site এখানে ডিফাইন করা আছে
        ├── options.py  # ModelAdmin এখানে ডিফাইন করা আছে
        └── ...
```

───────────
Word 2: . (ডট)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: ডট অপারেটর (Dot Operator) — পয়েন্ট

উদ্দেশ্য: একটি অবজেক্টের অ্যাট্রিবিউট বা মেথড অ্যাক্সেস করার জন্য

Grammar: Python-এ অ্যাট্রিবিউট অ্যাক্সেসের জন্য ব্যবহৃত হয়

Python/Django কেন ব্যবহার করে: Python-এ সবকিছুই অবজেক্ট, এবং ডট অপারেটর ব্যবহার করে অবজেক্টের ভেতরের জিনিসপত্র অ্যাক্সেস করা হয়। Django-তেও একই নিয়ম প্রযোজ্য।

উদাহরণ:

· admin.site — admin মডিউলের site অ্যাট্রিবিউট
· site.register — site অবজেক্টের register মেথড
· Post.objects.all() — Post মডেলের objects ম্যানেজারের all() মেথড

Python Internal Behaviour:
Python যখন admin.site দেখে, তখন এটি admin নামের অবজেক্টের site নামের অ্যাট্রিবিউট খোঁজে। এটি একটি অ্যাট্রিবিউট লুকআপ (attribute lookup) প্রক্রিয়া।

───────────
Word 3: site
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: সাইট (Site) — ওয়েবসাইট বা অ্যাডমিন সাইট

উদ্দেশ্য: Django অ্যাডমিন সাইটের ইনস্ট্যান্স বোঝায়

Grammar: এটি একটি অবজেক্ট, যার মাধ্যমে অ্যাডমিন কনফিগার করা যায়

Python/Django কেন ব্যবহার করে: Django-তে একটি ডিফল্ট অ্যাডমিন সাইট অবজেক্ট থাকে যাকে site বলা হয়। এটি DefaultAdminSite ক্লাসের একটি ইনস্ট্যান্স।

Django Internal Architecture:

```python
# django/contrib/admin/sites.py (সরলীকৃত)

class AdminSite:
    def __init__(self, name='admin'):
        self._registry = {}  # রেজিস্টার করা মডেল এখানে সংরক্ষিত হয়
        
    def register(self, model, admin_class=None, **options):
        # রেজিস্ট্রেশন লজিক
        pass

# ডিফল্ট সাইট ইনস্ট্যান্স
site = AdminSite()
```

site হলো AdminSite ক্লাসের একটি গ্লোবাল ইনস্ট্যান্স যা সমগ্র প্রকল্পের জন্য অ্যাডমিন ফিচার পরিচালনা করে।

উদাহরণ:

```python
# আপনি চাইলে কাস্টম অ্যাডমিন সাইটও তৈরি করতে পারেন
from django.contrib.admin import AdminSite

class MyAdminSite(AdminSite):
    site_header = "My Custom Admin"

my_site = MyAdminSite()
my_site.register(Post)  # কাস্টম সাইটে রেজিস্টার
```

───────────
Word 4: register
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: নিবন্ধন করা (Register)

উদ্দেশ্য: একটি মডেলকে অ্যাডমিন সাইটে নিবন্ধন করার জন্য

Grammar: এটি একটি মেথড (ক্রিয়া) যা কল করা হয়

Python/Django কেন ব্যবহার করে: Django-এর অ্যাডমিন সাইটে মডেল যোগ করার জন্য এই মেথডটি ডিজাইন করা হয়েছে। এটি AdminSite ক্লাসের একটি মেথড।

বিভিন্ন ব্যবহারের ধরন:

1. register(model) — শুধু মডেল
2. register(model, admin_class) — কাস্টম অ্যাডমিন ক্লাস সহ
3. register(model, **options) — সরাসরি অপশন সহ
4. register([model1, model2]) — একাধিক মডেল

Django Source Code থেকে register মেথডের ডেফিনেশন:

```python
# django/contrib/admin/sites.py (সরলীকৃত)

def register(self, model_or_iterable, admin_class=None, **options):
    if not admin_class:
        admin_class = ModelAdmin
    
    # একাধিক মডেলের জন্য লুপ
    if isinstance(model_or_iterable, (list, tuple)):
        for model in model_or_iterable:
            self.register(model, admin_class, **options)
        return
    
    # ডুপ্লিকেট চেক
    if model_or_iterable in self._registry:
        raise AlreadyRegistered(f'The model {model_or_iterable} is already registered')
    
    # অ্যাডমিন ক্লাস ইনস্ট্যান্সিয়েট
    admin_obj = admin_class(model_or_iterable, self)
    
    # রেজিস্ট্রিতে যোগ
    self._registry[model_or_iterable] = admin_obj
```

Internal Workflow (Step-by-step):

1. মডেল চেক: দেখে মডেলটি ইতিমধ্যে রেজিস্টার করা আছে কিনা
2. অ্যাডমিন ক্লাস নির্ধারণ: admin_class না দিলে ModelAdmin ব্যবহার
3. অপশন প্রসেস: options থেকে ModelAdmin অ্যাট্রিবিউট সেট
4. ইনস্ট্যান্স তৈরি: ModelAdmin-এর একটি ইনস্ট্যান্স তৈরি
5. রেজিস্ট্রিতে যোগ: মডেল এবং অ্যাডমিন ইনস্ট্যান্স _registry ডিকশনারিতে সংরক্ষণ
6. URL কনফিগারেশন: অ্যাডমিন URL প্যাটার্ন আপডেট

───────────
Word 5: ( (ওপেন প্যারেন্থেসিস)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: প্যারেন্থেসিস খোলা (Open Parenthesis)

উদ্দেশ্য: ফাংশন বা মেথড কল করার সময় আর্গুমেন্ট শুরু করার জন্য

Grammar: Python-এ ফাংশন কলের অংশ

Python/Django কেন ব্যবহার করে: register একটি মেথড, তাই এটি কল করার জন্য প্যারেন্থেসিস প্রয়োজন।

উদাহরণ: register() — ফাংশন কল

───────────
Word 6: Post
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: পোস্ট (Post) — ব্লগের লেখা বা কোনো পোস্ট

উদ্দেশ্য: যে মডেলটি রেজিস্টার করতে চান

Grammar: এটি একটি ক্লাস নাম (Class Name)

Python/Django কেন ব্যবহার করে: এটি একটি Django মডেল ক্লাস যা models.py-এ ডিফাইন করা হয়েছে। Django মডেল হলো ডেটাবেস টেবিলের Python উপস্থাপনা।

উদাহরণ:

```python
# blog/models.py
from django.db import models

class Post(models.Model):  # এটাই হচ্ছে Post মডেল
    title = models.CharField(max_length=200)
    content = models.TextField()
```

Django Internal Architecture:
Post ক্লাসটি django.db.models.Model থেকে ইনহেরিট করে। Model হলো Django-এর ORM (Object-Relational Mapping) এর বেস ক্লাস। এটি ডেটাবেস অপারেশনগুলোর জন্য প্রয়োজনীয় সব মেথড প্রদান করে (save, delete, objects管理等)।

Post ক্লাসে উপলব্ধ গুরুত্বপূর্ণ মেথডসমূহ:

· save() — ডেটাবেসে রেকর্ড সেভ করে
· delete() — ডেটাবেস থেকে রেকর্ড ডিলিট করে
· __str__() — অবজেক্টের স্ট্রিং রিপ্রেজেন্টেশন
· objects.all() — সব রেকর্ড আনে
· objects.filter() — নির্দিষ্ট শর্তে রেকর্ড আনে
· objects.get() — একটি নির্দিষ্ট রেকর্ড আনে

Important Attributes:

· id — প্রাইমারি কী (অটো-ক্রিয়েটেড)
· title — CharField
· content — TextField
· published_date — DateTimeField

Inheritance:

```
object (Python Base)
    └── Model (Django Base)
        └── Post (আমাদের মডেল)
```

Lifecycle:

1. মডেল ক্লাস ডিফাইন করা হয়
2. Django মাইগ্রেশন তৈরি করে
3. মাইগ্রেশন রান করলে ডেটাবেসে টেবিল তৈরি হয়
4. অবজেক্ট তৈরি, সেভ, আপডেট, ডিলিট করা যায়

───────────
Word 7: , (কমা)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: কমা (Comma)

উদ্দেশ্য: আর্গুমেন্ট আলাদা করার জন্য

Grammar: Python-এ ফাংশন আর্গুমেন্ট Separator

Python/Django কেন ব্যবহার করে: একাধিক আর্গুমেন্ট পাস করার সময় কমা ব্যবহার করা হয়।

───────────
Word 8: PostAdmin
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অর্থ: পোস্ট অ্যাডমিন (Post Admin)

উদ্দেশ্য: Post মডেলের জন্য কাস্টম অ্যাডমিন কনফিগারেশন

Grammar: এটি একটি ক্লাস নাম

Python/Django কেন ব্যবহার করে: ModelAdmin ক্লাসের সাবক্লাস তৈরি করে Post মডেলের অ্যাডমিন ইন্টারফেস কাস্টমাইজ করার জন্য।

উদাহরণ:

```python
from django.contrib import admin

class PostAdmin(admin.ModelAdmin):
    list_display = ['title', 'published_date']
    search_fields = ['title']
    list_filter = ['published_date']
```

PostAdmin-এর গুরুত্বপূর্ণ অ্যাট্রিবিউটসমূহ:

· list_display — কোন ফিল্ডগুলো লিস্টে দেখাবে
· list_filter — কোন ফিল্ড দিয়ে ফিল্টার করবে
· search_fields — কোন ফিল্ডে সার্চ করবে
· ordering — ডিফল্ট সর্টিং অর্ডার
· fields — অ্যাড/এডিট ফর্মে কোন ফিল্ড দেখাবে
· exclude — অ্যাড/এডিট ফর্ম থেকে কোন ফিল্ড বাদ দেবে
· readonly_fields — কোন ফিল্ড রিড-অনলি হবে

Inheritance:

```
object
    └── ModelAdmin (Django)
        └── PostAdmin (আমাদের কাস্টম ক্লাস)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৩.৩ Source Code বিশ্লেষণ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# django/contrib/admin/sites.py (Django 4.2 Source Code)

class AdminSite:
    def __init__(self, name='admin', app_name='admin'):
        self._registry = {}  # model_class -> admin_instance
        self.name = name
        self.app_name = app_name
        # ... আরও কোড

    def register(self, model_or_iterable, admin_class=None, **options):
        """
        Register the given model(s) with the given admin class.

        The model(s) should be Model classes, not instances.
        If an admin class isn't given, use ModelAdmin (the default
        admin options). If keyword arguments are given -- e.g.,
        list_display -- they'll be applied as options to the admin
        class.

        If a model is already registered, raise AlreadyRegistered.

        If a model is abstract, raise ImproperlyConfigured.
        """
        admin_class = admin_class or ModelAdmin
        
        if isinstance(model_or_iterable, (list, tuple)):
            for model in model_or_iterable:
                self.register(model, admin_class, **options)
            return

        if not model_or_iterable._meta.abstract:
            if model_or_iterable in self._registry:
                raise AlreadyRegistered(
                    'The model %s is already registered' % model_or_iterable.__name__
                )
        else:
            raise ImproperlyConfigured(
                'The model %s is abstract, so it cannot be registered with admin.' %
                model_or_iterable.__name__
            )

        # Instantiate the admin class to save in the registry
        self._registry[model_or_iterable] = admin_class(model_or_iterable, self)
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-2: AdminSite ক্লাসের ইনিশিয়ালাইজেশন — _registry ডিকশনারি তৈরি করে যেখানে সব রেজিস্টার করা মডেল সংরক্ষিত হবে।

Line 4: register মেথড ডিফাইন করা হয়েছে। এটি তিনটি প্যারামিটার নেয়: মডেল, অ্যাডমিন ক্লাস (ঐচ্ছিক), এবং অপশনস (ঐচ্ছিক)।

Line 12: admin_class = admin_class or ModelAdmin — যদি admin_class না দেওয়া থাকে, ডিফল্ট ModelAdmin ব্যবহার করবে।

Line 14-18: যদি মডেলের পরিবর্তে একটি লিস্ট বা টাপল দেওয়া হয়, তাহলে প্রতিটি মডেলের জন্য রিকার্সিভলি register কল করে।

Line 20: চেক করে মডেলটি অ্যাবস্ট্রাক্ট কিনা (abstract = True) — অ্যাবস্ট্রাক্ট মডেল রেজিস্টার করা যায় না।

Line 21-24: মডেলটি ইতিমধ্যে রেজিস্টার করা আছে কিনা চেক করে। থাকলে AlreadyRegistered এক্সেপশন রেইজ করে।

Line 28: অ্যাডমিন ক্লাসের ইনস্ট্যান্স তৈরি করে এবং _registry-তে সংরক্ষণ করে।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৩.৪ AlreadyRegistered Exception

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

যদি আপনি একই মডেল একাধিকবার রেজিস্টার করার চেষ্টা করেন, Django AlreadyRegistered এক্সেপশন রেইজ করে।

উদাহরণ (ভুল):

```python
# blog/admin.py
from django.contrib import admin
from .models import Post

admin.site.register(Post)  # প্রথমবার রেজিস্টার
admin.site.register(Post)  # দ্বিতীয়বার — AlreadyRegistered এক্সেপশন
```

সমাধান:

```python
# সঠিক পদ্ধতি — শুধু একবার রেজিস্টার করুন
from django.contrib import admin
from .models import Post

admin.site.register(Post)  # শুধু একবার
```

Skillion প্রজেক্টে ব্যবহার:
আমরা Skillion প্রজেক্টে প্রতিটি মডেলকে শুধুমাত্র একবার রেজিস্টার করব। যদি কোনো অ্যাপে একাধিক মডেল থাকে, সেগুলো আলাদাভাবে রেজিস্টার করব।

---

১১১.৪ মডেল রেজিস্ট্রেশনের বিভিন্ন পদ্ধতি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৪.১ পদ্ধতি ১: সরাসরি register() ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

সবচেয়ে সহজ এবং সাধারণ পদ্ধতি:

```python
# blog/admin.py
from django.contrib import admin
from .models import Post, Comment, Category

# একক মডেল
admin.site.register(Post)

# একাধিক মডেল
admin.site.register([Comment, Category])
```

লাইন বাই লাইন ব্যাখ্যা:

admin.site.register(Post)

· admin — অ্যাডমিন মডিউল
· site — ডিফল্ট অ্যাডমিন সাইট
· register() — রেজিস্ট্রেশন মেথড
· Post — যে মডেলটি রেজিস্টার করতে চান

admin.site.register([Comment, Category])

· লিস্ট আকারে একাধিক মডেল পাঠানো হচ্ছে
· Django প্রতিটি মডেলের জন্য আলাদাভাবে register কল করবে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৪.২ পদ্ধতি ২: কাস্টম ModelAdmin ক্লাস তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা ModelAdmin-এর সাবক্লাস তৈরি করে অ্যাডমিন ইন্টারফেস কাস্টমাইজ করতে পারি:

```python
# blog/admin.py
from django.contrib import admin
from .models import Post

class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'published_date', 'author')
    list_filter = ('published_date', 'author')
    search_fields = ('title', 'content')
    ordering = ('-published_date',)
    readonly_fields = ('published_date',)
    fieldsets = (
        ('Main Content', {
            'fields': ('title', 'content')
        }),
        ('Metadata', {
            'fields': ('author', 'published_date')
        }),
    )

admin.site.register(Post, PostAdmin)
```

PostAdmin ক্লাসের অ্যাট্রিবিউট ব্যাখ্যা:

list_display:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: অ্যাডমিন লিস্ট পেজে কোন ফিল্ডগুলো কলাম হিসেবে দেখাবে
· Type: টাপল বা লিস্ট
· Example: ('title', 'published_date', 'author')
· ফলাফল: অ্যাডমিন প্যানেলে title, published_date, author — এই তিনটি কলাম দেখাবে

list_filter:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: সাইডবারে ফিল্টার অপশন তৈরি করে
· Type: টাপল বা লিস্ট
· Example: ('published_date', 'author')
· ফলাফল: published_date এবং author দিয়ে ফিল্টার করার অপশন আসবে

search_fields:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: সার্চ বক্সে কোন ফিল্ডে খোঁজ করবে
· Type: টাপল বা লিস্ট
· Example: ('title', 'content')
· ফলাফল: title এবং content ফিল্ডে টেক্সট সার্চ করবে

ordering:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: ডিফল্ট সর্টিং অর্ডার
· Type: লিস্ট
· Example: ('-published_date',) — নেগেটিভ মানে ডিসেন্ডিং (নতুন প্রথমে)
· ফলাফল: সর্বশেষ পোস্ট প্রথমে দেখাবে

readonly_fields:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: কোন ফিল্ড এডিট করা যাবে না
· Type: টাপল বা লিস্ট
· Example: ('published_date',)
· ফলাফল: published_date ফিল্ড রিড-অনলি থাকবে

fieldsets:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: ফর্মটিকে সেকশনে ভাগ করে
· Type: টাপল অফ টাপল
· Structure: (('সেকশন নাম', {'fields': ('ফিল্ড1', 'ফিল্ড2')}),)
· ফলাফল: অ্যাড/এডিট পেজে ফর্মটি সেকশন অনুযায়ী সাজানো থাকবে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৪.৩ পদ্ধতি ৩: ডেকোরেটর ব্যবহার (@admin.register)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django 1.7 থেকে @admin.register() ডেকোরেটর ব্যবহার করা যায় — এটি আরও পরিষ্কার এবং সংক্ষিপ্ত:

```python
# blog/admin.py
from django.contrib import admin
from .models import Post

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'published_date')
    search_fields = ('title',)
```

একাধিক মডেলের জন্য:

```python
@admin.register(Post, Comment, Category)
class BlogAdmin(admin.ModelAdmin):
    list_display = ('title', 'published_date')
```

লাইন বাই লাইন ব্যাখ্যা:

@admin.register(Post)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· @ — ডেকোরেটর সিনট্যাক্স (Python Decorator)
· admin — অ্যাডমিন মডিউল
· register() — রেজিস্ট্রেশন মেথড
· Post — যে মডেলটি রেজিস্টার করতে চান

ডেকোরেটর কীভাবে কাজ করে:

1. Python ক্লাস ডেফিনেশন পড়ে
2. @admin.register(Post) ডেকোরেটরটি PostAdmin ক্লাসকে রিসিভ করে
3. ডেকোরেটর অভ্যন্তরীণভাবে admin.site.register(Post, PostAdmin) কল করে
4. ফলে আলাদাভাবে register কল করার প্রয়োজন নেই

সুবিধা:

· কোড কম এবং পরিষ্কার
· মডেল এবং অ্যাডমিন ক্লাস একসাথে থাকে
· পড়তে সহজ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৪.৪ পদ্ধতি ৪: কীওয়ার্ড আর্গুমেন্ট সহ register()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি ModelAdmin ক্লাস তৈরি না করেও সরাসরি কীওয়ার্ড আর্গুমেন্ট দিতে পারেন:

```python
# blog/admin.py
from django.contrib import admin
from .models import Post

admin.site.register(Post, list_display=['title', 'published_date'])
```

ব্যাখ্যা:

· প্রথম আর্গুমেন্ট: মডেল (Post)
· দ্বিতীয় আর্গুমেন্ট: কীওয়ার্ড আর্গুমেন্টস
· Django স্বয়ংক্রিয়ভাবে ModelAdmin ক্লাস তৈরি করে এবং সেই অ্যাট্রিবিউট সেট করে

⚠️ সীমাবদ্ধতা: এই পদ্ধতিতে জটিল কাস্টমাইজেশন (যেমন fieldsets, inlines) করা যায় না। তাই সাধারণ কাস্টমাইজেশনের জন্য ভালো, কিন্তু জটিল ক্ষেত্রে ModelAdmin ক্লাস তৈরি করাই ভালো।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৪.৫ পদ্ধতি ৫: একাধিক ModelAdmin ক্লাস (Proxy Model)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

একই মডেলের জন্য একাধিক অ্যাডমিন ইন্টারফেস তৈরি করতে Proxy Model ব্যবহার করা যায়:

```python
# blog/models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)

class PublishedPost(Post):
    class Meta:
        proxy = True  # Proxy Model
        verbose_name = "Published Post"
        verbose_name_plural = "Published Posts"
```

```python
# blog/admin.py
from django.contrib import admin
from .models import Post, PublishedPost

@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'is_published')

@admin.register(PublishedPost)
class PublishedPostAdmin(admin.ModelAdmin):
    list_display = ('title',)
    list_filter = ('is_published',)
    
    def get_queryset(self, request):
        return super().get_queryset(request).filter(is_published=True)
```

ব্যাখ্যা:

· PublishedPost হলো Post-এর Proxy Model
· এটি ডেটাবেসে নতুন টেবিল তৈরি করে না, শুধু একটি ভিন্ন অ্যাডমিন ইন্টারফেস প্রদান করে
· get_queryset() মেথড ওভাররাইড করে শুধু প্রকাশিত পোস্ট দেখায়

---

১১১.৫ অ্যাডমিন সাইট কনফিগারেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৫.১ অ্যাডমিন সাইটের কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি admin.site অবজেক্টের মাধ্যমে অ্যাডমিন সাইটের বিভিন্ন অংশ কাস্টমাইজ করতে পারেন:

```python
# project/urls.py
from django.contrib import admin
from django.urls import path

admin.site.site_header = "Skillion Admin Panel"
admin.site.site_title = "Skillion Admin"
admin.site.index_title = "Welcome to Skillion Administration"
```

অ্যাট্রিবিউট ব্যাখ্যা:

site_header:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: অ্যাডমিন পেজের শীর্ষে হেডার টেক্সট
· Default: "Django administration"
· Example: "Skillion Admin Panel"

site_title:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: ব্রাউজারের টাইটেল বার
· Default: "Django site admin"
· Example: "Skillion Admin"

index_title:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: অ্যাডমিন ইনডেক্স পেজের টাইটেল
· Default: "Site administration"
· Example: "Welcome to Skillion Administration"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১১.৫.২ কাস্টম অ্যাডমিন সাইট তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

যদি ডিফল্ট অ্যাডমিন সাইটের পরিবর্তে কাস্টম সাইট ব্যবহার করতে চান:

```python
# project/admin.py
from django.contrib.admin import AdminSite

class SkillionAdminSite(AdminSite):
    site_header = "Skillion Administration"
    site_title = "Skillion Admin Portal"
    index_title = "Welcome to Skillion"
    
    def get_app_list(self, request):
        # কাস্টম অ্যাপ লিস্ট লজিক
        app_list = super().get_app_list(request)
        # এখানে অ্যাপ লিস্ট মডিফাই করতে পারেন
        return app_list

# কাস্টম সাইটের ইনস্ট্যান্স
skillion_admin_site = SkillionAdminSite(name='skillion_admin')
```

```python
# project/urls.py
from django.urls import path
from .admin import skillion_admin_site

urlpatterns = [
    path('admin/', skillion_admin_site.urls),  # কাস্টম অ্যাডমিন ইউআরএল
]
```

```python
# app/admin.py
from project.admin import skillion_admin_site
from .models import Post

@skillion_admin_site.register(Post)
class PostAdmin(admin.ModelAdmin):
    list_display = ('title',)
```

সুবিধা:

· সম্পূর্ণ আলাদা অ্যাডমিন ইন্টারফেস
· ডিফল্ট অ্যাডমিন অক্ষত থাকে
· একাধিক অ্যাডমিন সাইট ব্যবহার করতে পারেন

---

১১১.৬ রেজিস্ট্রেশন না করলে কী হয়?

যদি আপনি একটি মডেল তৈরি করেন কিন্তু অ্যাডমিনে রেজিস্টার না করেন:

1. অ্যাডমিন প্যানেলে মডেল দেখাবে না — কোনো লিংক বা সেকশন থাকবে না
2. ডেটা ম্যানেজ করা যাবে না — অ্যাডমিন প্যানেল থেকে CRUD অপারেশন করা যাবে না
3. শুধু ডেটাবেসে থাকে — ডেটা ডেটাবেসে থাকবে কিন্তু UI তে দেখাবে না
4. শেল ব্যবহার করতে হবে — ডেটা ম্যানেজ করতে Django shell ব্যবহার করতে হবে

Django Shell দিয়ে ডেটা ম্যানেজ করা:

```bash
python manage.py shell
```

```python
>>> from blog.models import Post
>>> Post.objects.create(title="Hello", content="World")
>>> Post.objects.all()
<QuerySet [<Post: Hello>]>
```

কিন্তু এই পদ্ধতি সাধারণ ব্যবহারকারীদের জন্য উপযুক্ত নয়। তাই যেসব মডেল অ্যাডমিন ব্যবহারকারীদের জন্য প্রাসঙ্গিক, সেগুলো রেজিস্টার করাই ভালো।

---

১১১.৭ অনুশীলন (Exercises)

Exercise 1:
একটি Book মডেল তৈরি করুন যার fields: title, author, price, published_date। এটিকে অ্যাডমিনে রেজিস্টার করুন যেন লিস্টে title, author, price দেখায় এবং price দিয়ে ফিল্টার করা যায়।

Exercise 2:
Student মডেলের জন্য একটি কাস্টম ModelAdmin ক্লাস তৈরি করুন। list_display-এ name, email, enrollment_date দেখান। search_fields-এ name এবং email যোগ করুন।

Exercise 3:
@admin.register() ডেকোরেটর ব্যবহার করে Teacher মডেল রেজিস্টার করুন। list_display-এ name, subject, hire_date দেখান। list_filter-এ subject যোগ করুন।

Exercise 4:
একটি Proxy Model তৈরি করুন যার নাম ActiveStudent যা শুধুমাত্র active=True এমন Student দেখাবে। এটি অ্যাডমিনে আলাদাভাবে রেজিস্টার করুন।

Exercise 5:
Skillion প্রজেক্টের জন্য Course মডেল রেজিস্টার করুন। fieldsets ব্যবহার করে ফর্মটিকে "Course Details" এবং "Pricing" — এই দুই সেকশনে ভাগ করুন।

---

১১১.৮ সারাংশ (Summary)

📝 অধ্যায় ১১১-এর সারাংশ:

1. অ্যাডমিন রেজিস্ট্রেশন হলো Django অ্যাডমিন প্যানেলে মডেল যোগ করার প্রক্রিয়া
2. admin.py ফাইলে সব অ্যাডমিন কনফিগারেশন করা হয়
3. admin.site.register() মেথড দিয়ে মডেল রেজিস্টার করা হয়
4. ModelAdmin ক্লাস দিয়ে অ্যাডমিন ইন্টারফেস কাস্টমাইজ করা যায়
5. @admin.register() ডেকোরেটর ব্যবহার করা যায় (Django 1.7+)
6. list_display — লিস্টে কোন ফিল্ড দেখাবে
7. list_filter — ফিল্টার অপশন যোগ করে
8. search_fields — সার্চ ফিল্ড কনফিগার করে
9. fieldsets — ফর্মকে সেকশনে ভাগ করে
10. readonly_fields — রিড-অনলি ফিল্ড সেট করে
11. Proxy Model দিয়ে একই মডেলের একাধিক অ্যাডমিন ইন্টারফেস তৈরি করা যায়
12. AlreadyRegistered এক্সেপশন — একই মডেল দ্বিতীয়বার রেজিস্টার করলে হয়
13. অ্যাডমিন সাইট হেডার কাস্টমাইজ করা যায় (site_header, site_title, index_title)

---

১১১.৯ সাধারণ ভুল (Common Mistakes)

⚠️ 1. মডেল রেজিস্টার করতে ভুলে যাওয়া:

```python
# ভুল — Post মডেল অ্যাডমিনে দেখা যাবে না
# models.py তে মডেল আছে কিন্তু admin.py তে রেজিস্টার নেই

# সঠিক:
from django.contrib import admin
from .models import Post
admin.site.register(Post)
```

⚠️ 2. একই মডেল একাধিকবার রেজিস্টার করা:

```python
# ভুল — AlreadyRegistered এক্সেপশন
admin.site.register(Post)
admin.site.register(Post)  # ❌ AlreadyRegistered

# সঠিক — শুধু একবার
admin.site.register(Post)
```

⚠️ 3. ModelAdmin এ ভুল ফিল্ড নাম ব্যবহার:

```python
# ভুল — 'titel' ফিল্ড নেই (spealling mistake)
class PostAdmin(admin.ModelAdmin):
    list_display = ['titel', 'date']  # ❌ FieldError

# সঠিক:
class PostAdmin(admin.ModelAdmin):
    list_display = ['title', 'date']  # ✅
```

⚠️ 4. list_display-এ সম্পর্কিত ফিল্ড ভুলভাবে ব্যবহার:

```python
# ভুল — 'author__name' সরাসরি list_display-এ ব্যবহার করা যায় না
list_display = ['title', 'author__name']  # ❌

# সঠিক — মডেলে মেথড তৈরি করতে হবে
class Post(models.Model):
    # ...
    def author_name(self):
        return self.author.name
    author_name.short_description = 'Author Name'

# তারপর list_display-এ ব্যবহার
list_display = ['title', 'author_name']  # ✅
```

⚠️ 5. অ্যাবস্ট্রাক্ট মডেল রেজিস্টার করার চেষ্টা:

```python
# ভুল — অ্যাবস্ট্রাক্ট মডেল রেজিস্টার করা যায় না
class BaseModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    class Meta:
        abstract = True

admin.site.register(BaseModel)  # ❌ ImproperlyConfigured
```

⚠️ 6. permissions ভুলে যাওয়া:

```python
# ভুল — ব্যবহারকারীর অ্যাডমিন অ্যাক্সেস না থাকলে 404/403 দেখাবে
# মনে রাখবেন: শুধু রেজিস্টার করলেই হয় না, ব্যবহারকারীরও পারমিশন লাগে

# সঠিক — সুপার ইউজার তৈরি করুন
python manage.py createsuperuser
```

---

১১১.১০ পেশাদার টিপস (Professional Tips)

💡 1. ModelAdmin ক্লাস আলাদা ফাইলে রাখুন:
বড় প্রজেক্টে admin.py বড় হয়ে যেতে পারে। আপনি admin.py-তে ModelAdmin ক্লাস রাখতে পারেন অথবা admin.py-তে ইমপোর্ট করে আনতে পারেন।

```python
# blog/admin_classes.py
class PostAdmin(admin.ModelAdmin):
    # ...

# blog/admin.py
from .admin_classes import PostAdmin
admin.site.register(Post, PostAdmin)
```

💡 2. list_display-এ কাস্টম মেথড ব্যবহার করুন:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ['title', 'short_content', 'published_date']
    
    def short_content(self, obj):
        return obj.content[:50] + '...'
    short_content.short_description = 'Content Preview'
```

💡 3. list_editable ব্যবহার করুন:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ['title', 'is_published', 'published_date']
    list_editable = ['is_published']  # লিস্ট পেজ থেকে সরাসরি এডিট
```

💡 4. inlines ব্যবহার করে সম্পর্কিত মডেল দেখান:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1

class PostAdmin(admin.ModelAdmin):
    inlines = [CommentInline]  # Post এডিট পেজে Comment যোগ করুন
```

💡 5. actions যোগ করুন:

```python
from django.contrib import admin

def make_published(modeladmin, request, queryset):
    queryset.update(is_published=True)
make_published.short_description = "Mark selected posts as published"

class PostAdmin(admin.ModelAdmin):
    actions = [make_published]
```

💡 6. get_queryset ওভাররাইড করুন:

```python
class PostAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        if request.user.is_superuser:
            return qs
        return qs.filter(author=request.user)
```

💡 7. get_form ব্যবহার করুন:

```python
class PostAdmin(admin.ModelAdmin):
    def get_form(self, request, obj=None, **kwargs):
        form = super().get_form(request, obj, **kwargs)
        if not request.user.is_superuser:
            form.base_fields['is_published'].disabled = True
        return form
```

💡 8. save_model ওভাররাইড করুন:

```python
class PostAdmin(admin.ModelAdmin):
    def save_model(self, request, obj, form, change):
        if not change:  # নতুন অবজেক্ট
            obj.author = request.user
        super().save_model(request, obj, form, change)
```

---

১১১.১১ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ অ্যাডমিন রেজিস্ট্রেশন:

Skillion একটি Learning Management System (LMS) যেখানে我们有多个模型需要注册到 admin 面板。

Skillion-এর মডেলসমূহ:

· Course — কোর্স
· Student — শিক্ষার্থী
· Teacher — শিক্ষক
· Enrollment — কোর্সে ভর্তি
· Payment — পেমেন্ট
· Certificate — সার্টিফিকেট
· Quiz — কুইজ
· Assignment — অ্যাসাইনমেন্ট
· Forum — ফোরাম
· LiveClass — লাইভ ক্লাস

Skillion/accounts/admin.py (Student এবং Teacher):

```python
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin
from .models import Student, Teacher

@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ['user', 'student_id', 'phone', 'enrollment_date']
    list_filter = ['enrollment_date']
    search_fields = ['user__username', 'user__email', 'student_id']
    ordering = ['-enrollment_date']
    
    fieldsets = (
        ('Personal Information', {
            'fields': ('user', 'phone', 'address')
        }),
        ('Academic Information', {
            'fields': ('student_id', 'enrollment_date', 'courses')
        }),
    )
    filter_horizontal = ('courses',)  # ManyToMany ফিল্ডের জন্য ভালো UI

@admin.register(Teacher)
class TeacherAdmin(admin.ModelAdmin):
    list_display = ['user', 'teacher_id', 'department', 'hire_date']
    list_filter = ['department', 'hire_date']
    search_fields = ['user__username', 'user__email', 'teacher_id']
    ordering = ['-hire_date']
```

Skillion/courses/admin.py (Course, Enrollment, Certificate):

```python
from django.contrib import admin
from .models import Course, Enrollment, Certificate

class EnrollmentInline(admin.TabularInline):
    model = Enrollment
    extra = 1
    readonly_fields = ('enrollment_date',)

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    list_display = ['title', 'teacher', 'price', 'is_active', 'created_at']
    list_filter = ['is_active', 'created_at', 'teacher']
    search_fields = ['title', 'description']
    ordering = ['-created_at']
    readonly_fields = ['created_at', 'updated_at']
    inlines = [EnrollmentInline]
    
    fieldsets = (
        ('Course Details', {
            'fields': ('title', 'description', 'teacher', 'thumbnail')
        }),
        ('Pricing', {
            'fields': ('price', 'discount_price')
        }),
        ('Status', {
            'fields': ('is_active', 'is_featured')
        }),
        ('Timestamps', {
            'fields': ('created_at', 'updated_at'),
            'classes': ('collapse',)  # Collapsible section
        }),
    )

@admin.register(Enrollment)
class EnrollmentAdmin(admin.ModelAdmin):
    list_display = ['student', 'course', 'enrollment_date', 'is_completed']
    list_filter = ['is_completed', 'enrollment_date']
    search_fields = ['student__user__username', 'course__title']
    readonly_fields = ['enrollment_date']
    ordering = ['-enrollment_date']

@admin.register(Certificate)
class CertificateAdmin(admin.ModelAdmin):
    list_display = ['student', 'course', 'issue_date', 'certificate_id']
    list_filter = ['issue_date']
    search_fields = ['student__user__username', 'course__title', 'certificate_id']
    readonly_fields = ['certificate_id', 'issue_date']
```

Skillion/payments/admin.py (Payment):

```python
from django.contrib import admin
from .models import Payment

@admin.register(Payment)
class PaymentAdmin(admin.ModelAdmin):
    list_display = ['student', 'course', 'amount', 'payment_date', 'status']
    list_filter = ['status', 'payment_method', 'payment_date']
    search_fields = ['student__user__username', 'course__title', 'transaction_id']
    readonly_fields = ['payment_date', 'transaction_id']
    ordering = ['-payment_date']
    
    actions = ['mark_as_completed']
    
    def mark_as_completed(self, request, queryset):
        queryset.update(status='completed')
    mark_as_completed.short_description = "Mark selected payments as completed"
```

Skillion/quiz/admin.py (Quiz, Assignment):

```python
from django.contrib import admin
from .models import Quiz, Question, Assignment

class QuestionInline(admin.TabularInline):
    model = Question
    extra = 3

@admin.register(Quiz)
class QuizAdmin(admin.ModelAdmin):
    list_display = ['title', 'course', 'total_marks', 'time_limit', 'is_active']
    list_filter = ['is_active', 'course']
    search_fields = ['title', 'course__title']
    inlines = [QuestionInline]

@admin.register(Assignment)
class AssignmentAdmin(admin.ModelAdmin):
    list_display = ['title', 'course', 'due_date', 'total_marks']
    list_filter = ['due_date', 'course']
    search_fields = ['title', 'course__title']
    ordering = ['-due_date']
```

Skillion/forum/admin.py (Forum):

```python
from django.contrib import admin
from .models import Forum, Thread, Reply

class ReplyInline(admin.TabularInline):
    model = Reply
    extra = 0

class ThreadInline(admin.TabularInline):
    model = Thread
    extra = 0

@admin.register(Forum)
class ForumAdmin(admin.ModelAdmin):
    list_display = ['name', 'created_at']
    search_fields = ['name', 'description']
    inlines = [ThreadInline]

@admin.register(Thread)
class ThreadAdmin(admin.ModelAdmin):
    list_display = ['title', 'forum', 'author', 'created_at']
    list_filter = ['created_at']
    search_fields = ['title', 'content']
    inlines = [ReplyInline]
```

প্রজেক্ট-লেভেল অ্যাডমিন কনফিগারেশন (project/admin.py):

```python
from django.contrib import admin
from django.contrib.admin import AdminSite

class SkillionAdminSite(AdminSite):
    site_header = "Skillion Learning Management System"
    site_title = "Skillion LMS Admin"
    index_title = "Dashboard"
    
    # ড্যাশবোর্ড কাস্টমাইজেশন
    def get_app_list(self, request):
        app_list = super().get_app_list(request)
        # এখানে অ্যাপের অর্ডার বা গ্রুপিং কাস্টমাইজ করতে পারেন
        return app_list

# কাস্টম অ্যাডমিন সাইট ব্যবহার
skillion_admin = SkillionAdminSite(name='skillion')

# project/urls.py তে এই সাইট ব্যবহার করতে হবে
```

---

১১১.১২ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: Django অ্যাডমিনে মডেল রেজিস্টার করার প্রক্রিয়া বর্ণনা করুন।
উত্তর: Django অ্যাডমিনে মডেল রেজিস্টার করতে admin.py ফাইলে admin.site.register() মেথড ব্যবহার করা হয়। যেমন: admin.site.register(Post)। অথবা @admin.register(Post) ডেকোরেটর ব্যবহার করা যায়। রেজিস্টার করার পর মডেলটি অ্যাডমিন প্যানেলে প্রদর্শিত হয় এবং CRUD অপারেশন করা যায়।

🎯 2. প্রশ্ন: admin.site.register() এবং @admin.register()-এর মধ্যে পার্থক্য কী?
উত্তর: admin.site.register() একটি ফাংশন কল যা আলাদাভাবে মডেল এবং ModelAdmin ক্লাস পাস করে। @admin.register() একটি ডেকোরেটর যা সরাসরি ModelAdmin ক্লাসের উপর ব্যবহার করা হয় এবং এটি স্বয়ংক্রিয়ভাবে রেজিস্ট্রেশন করে। ডেকোরেটর পদ্ধতি বেশি পরিষ্কার এবং সংক্ষিপ্ত।

🎯 3. প্রশ্ন: ModelAdmin-এর list_display, list_filter, এবং search_fields কী কাজ করে?
উত্তর: list_display — অ্যাডমিন লিস্ট পেজে কোন ফিল্ডগুলো কলাম হিসেবে দেখাবে। list_filter — সাইডবারে ফিল্টার অপশন তৈরি করে। search_fields — সার্চ বক্সে কোন ফিল্ডে টেক্সট সার্চ করবে।

🎯 4. প্রশ্ন: fieldsets কী এবং কেন ব্যবহার করেন?
উত্তর: fieldsets হলো ModelAdmin-এর একটি অ্যাট্রিবিউট যা অ্যাড/এডিট ফর্মটিকে সেকশনে ভাগ করে। এটি ফর্মটিকে আরও সংগঠিত এবং ব্যবহারকারী-বান্ধব করে তোলে। যেমন: Personal Information, Academic Information ইত্যাদি সেকশন তৈরি করা।

🎯 5. প্রশ্ন: AlreadyRegistered এক্সেপশন কী এবং কখন হয়?
উত্তর: AlreadyRegistered এক্সেপশন তখন হয় যখন আপনি একটি মডেলকে দ্বিতীয়বার অ্যাডমিনে রেজিস্টার করার চেষ্টা করেন। Django প্রতিটি মডেলকে শুধু একবার রেজিস্টার করার অনুমতি দেয়।

🎯 6. প্রশ্ন: Proxy Model কী এবং অ্যাডমিনে এর ব্যবহার কী?
উত্তর: Proxy Model হলো একটি মডেল যা অন্য মডেলের উপর ভিত্তি করে তৈরি কিন্তু নতুন ডেটাবেস টেবিল তৈরি করে না। অ্যাডমিনে Proxy Model ব্যবহার করে একই মডেলের জন্য একাধিক অ্যাডমিন ইন্টারফেস তৈরি করা যায়। যেমন: PublishedPost যা শুধু প্রকাশিত পোস্ট দেখায়।

🎯 7. প্রশ্ন: Django অ্যাডমিন সাইটের হেডার কীভাবে কাস্টমাইজ করবেন?
উত্তর: admin.site.site_header, admin.site.site_title, এবং admin.site.index_title অ্যাট্রিবিউট সেট করে অ্যাডমিন সাইটের হেডার কাস্টমাইজ করা যায়। এগুলো সাধারণত প্রকল্পের urls.py বা admin.py ফাইলে সেট করা হয়।

🎯 8. প্রশ্ন: readonly_fields এবং exclude-এর মধ্যে পার্থক্য কী?
উত্তর: readonly_fields — যে ফিল্ডগুলো রিড-অনলি হবে (দেখা যাবে কিন্তু এডিট করা যাবে না)। exclude — যে ফিল্ডগুলো ফর্ম থেকে সম্পূর্ণ বাদ দেওয়া হবে (দেখাও যাবে না)।

🎯 9. প্রশ্ন: অ্যাডমিনে কাস্টম অ্যাকশন কীভাবে যোগ করবেন?
উত্তর: ModelAdmin ক্লাসে actions লিস্টে একটি ফাংশন যোগ করে কাস্টম অ্যাকশন তৈরি করা যায়। ফাংশনটি তিনটি প্যারামিটার নেয়: modeladmin, request, queryset। তারপর short_description অ্যাট্রিবিউট সেট করতে হয়।

🎯 10. প্রশ্ন: Skillion প্রজেক্টে আপনি কোন মডেলগুলো অ্যাডমিনে রেজিস্টার করবেন এবং কেন?
উত্তর: Skillion প্রজেক্টে আমরা Course, Student, Teacher, Enrollment, Payment, Certificate, Quiz, Assignment, Forum — এই মডেলগুলো রেজিস্টার করব। কারণ এগুলো অ্যাডমিন ব্যবহারকারীদের জন্য প্রাসঙ্গিক এবং এদের ডেটা ম্যানেজ করার প্রয়োজন হয়। প্রতিটি মডেলের জন্য কাস্টম ModelAdmin ক্লাস তৈরি করে প্রাসঙ্গিক ফিল্ড, ফিল্টার, সার্চ, এবং ইনলাইন কনফিগার করব।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১১ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১১ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১২-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই