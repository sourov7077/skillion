━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৭: Signals (pre_save, post_save)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Proxy Models সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django-র সবচেয়ে শক্তিশালী এবং গুরুত্বপূর্ণ ফিচারগুলোর একটি—Signals—সম্পর্কে জানবো। Signals হলো Django-র ইভেন্ট-ড্রiven সিস্টেম যা আপনাকে মডেলের বিভিন্ন ইভেন্টে (যেমন সেভ হওয়ার আগে, সেভ হওয়ার পরে, ডিলিট হওয়ার আগে, ডিলিট হওয়ার পরে) কাস্টম কোড চালানোর সুযোগ দেয়। এই অধ্যায়ে আমরা pre_save এবং post_save সিগন্যাল সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Signals কী এবং কেন এটি অপরিহার্য
• 🔔 pre_save Signal-এর সম্পূর্ণ বিশ্লেষণ
• 🔔 post_save Signal-এর সম্পূর্ণ বিশ্লেষণ
• 📋 Signal Receiver ফাংশন তৈরি ও রেজিস্টার
• 🔗 Signal Dispatcher এবং Sender-এর ধারণা
• ⚙️ Signal-এর প্যারামিটার (sender, instance, created, **kwargs)
• 🏗️ Signal সংযোগ করার পদ্ধতি (decorator ও manual)
• 🔄 Signal-এর Execution Order
• ⚠️ Signal-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Signals-এর ব্যবহারিক প্রয়োগ

───────────

৯৭.১ Signals-এর পরিচয়

৯৭.১.১ 🔍 Signals কী?

Signals হলো Django-র একটি ইভেন্ট-ড্রiven সিস্টেম যা নির্দিষ্ট কিছু অ্যাকশন (যেমন মডেল সেভ, ডিলিট, m2m পরিবর্তন) ঘটলে ডেভেলপারকে কাস্টম কোড চালানোর সুযোগ দেয়। এটি একটি ডিজাইন প্যাটার্ন যা অ্যাপ্লিকেশনের বিভিন্ন অংশকে আলগাভাবে সংযুক্ত (loosely coupled) রাখতে সাহায্য করে।

সহজ ভাষায়: Signals হলো Django-র "নোটিফিকেশন সিস্টেম" —যখন কোনো নির্দিষ্ট ঘটনা ঘটে (যেমন একটি পোস্ট সেভ হয়), তখন এটি আপনাকে জানায় এবং আপনি সেই সুযোগে কিছু কাজ করতে পারেন।

---

৯৭.১.২ 🎯 Signals কেন ব্যবহার করবেন?

Signals-এর ব্যবহার অপরিসীম, কারণ:

১. 🔔 ইভেন্ট-চালিত আর্কিটেকচার – নির্দিষ্ট ইভেন্টে স্বয়ংক্রিয়ভাবে কাজ করতে পারে।
२. 🧹 কোপ্লিং কমায় – অ্যাপ্লিকেশনের বিভিন্ন অংশ আলগাভাবে সংযুক্ত থাকে।
३. 🔄 অটোমেশন – ম্যানুয়ালি কাজ করার দরকার নেই (যেমন ইমেইল পাঠানো, ক্যাশে আপডেট)।
४. 📊 অডিট ট্রেইল – ডেটার পরিবর্তন ট্র্যাক করতে সাহায্য করে।
५. 🧩 প্লাগিন-সদৃশ আর্কিটেকচার – নতুন ফিচার যোগ করা সহজ।
६. ⏱️ রিয়েল-টাইম আপডেট – ডেটা পরিবর্তনের সঙ্গে সঙ্গে কাজ করে।

---

৯৭.১.৩ 📊 Django-র বিল্ট-ইন Signals

Django নিচের বিল্ট-ইন Signals সরবরাহ করে:

Signal নাম বর্ণনা কখন ট্রিগার হয়
pre_save সেভ হওয়ার আগে model.save() কলের আগে
post_save সেভ হওয়ার পরে model.save() কলের পরে
pre_delete ডিলিট হওয়ার আগে model.delete() কলের আগে
post_delete ডিলিট হওয়ার পরে model.delete() কলের পরে
m2m_changed ManyToMany পরিবর্তন ManyToManyField পরিবর্তিত হলে
pre_migrate মাইগ্রেশনের আগে migrate কমান্ডের আগে
post_migrate মাইগ্রেশনের পরে migrate কমান্ডের পরে
request_started রিকোয়েস্ট শুরু HTTP রিকোয়েস্ট শুরু হলে
request_finished রিকোয়েস্ট শেষ HTTP রিকোয়েস্ট শেষ হলে

---

৯৭.২ pre_save Signal

৯৭.২.১ 🔔 pre_save Signal কী?

pre_save Signal টি একটি মডেল সেভ হওয়ার আগে ট্রিগার হয়। এটি model.save() মেথড কলের ঠিক আগে চালানো হয়। এই Signal ব্যবহার করে আপনি সেভ হওয়ার আগে ডেটা ভ্যালিডেট, মডিফাই বা অন্য কোনো কাজ করতে পারেন।

গুরুত্বপূর্ণ: pre_save Signal-এ আপনি instance-এর ডেটা পরিবর্তন করতে পারেন, যা সেভের সময় প্রতিফলিত হবে।

---

৯৭.২.२ 🏗️ pre_save Signal-এর সিনট্যাক্স

```python
from django.db.models.signals import pre_save
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(pre_save, sender=MyModel)
def my_pre_save_handler(sender, instance, **kwargs):
    """
    📌 pre_save signal handler for MyModel.
    🔔 This runs before the model is saved.
    """
    # আপনার কোড এখানে
    pass
```

---

৯৭.২.৩ 📋 pre_save Signal-এর প্যারামিটার

প্যারামিটার টাইপ বর্ণনা
sender Model ক্লাস কোন মডেলের জন্য Signal ট্রিগার হয়েছে
instance Model instance যে মডেল ইনস্ট্যান্সটি সেভ হতে চলেছে
kwargs dict অতিরিক্ত আর্গুমেন্ট (যেমন using, update_fields)
raw bool True যদি fixtures থেকে লোড হয়
using str ডেটাবেসের নাম
update_fields list কোন ফিল্ডগুলো আপডেট হচ্ছে (যদি নির্দিষ্ট করা হয়)

---

৯৭.২.৪ 📝 pre_save Signal-এর উদাহরণ

```python
# models.py
from django.db import models
from django.utils.text import slugify

class Post(models.Model):
    """📝 Blog post model."""
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True, blank=True)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return self.title

# signals.py
from django.db.models.signals import pre_save
from django.dispatch import receiver
from django.utils.text import slugify
from .models import Post

@receiver(pre_save, sender=Post)
def post_pre_save_handler(sender, instance, **kwargs):
    """
    🔔 pre_save signal handler for Post model.
    📌 Automatically generate slug from title if not provided.
    """
    # 📝 যদি slug খালি থাকে, তাহলে title থেকে slug তৈরি করি
    if not instance.slug:
        instance.slug = slugify(instance.title)
        
        # ⚠️ যদি একই slug থাকে, তাহলে ইউনিক করি
        if Post.objects.filter(slug=instance.slug).exists():
            import random
            import string
            random_suffix = ''.join(random.choices(string.digits, k=4))
            instance.slug = f"{instance.slug}-{random_suffix}"
    
    # 📊 লগে লেখা (ঐচ্ছিক)
    print(f"📌 Pre-save: {instance.title} - Slug: {instance.slug}")

# apps.py
from django.apps import AppConfig

class BlogConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'blog'
    
    def ready(self):
        # ✅ Signal রেজিস্টার
        import blog.signals
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-3: from django.db.models.signals import pre_save
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_save Signal ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে:

· django.db.models.signals থেকে pre_save ইম্পোর্ট করে
· pre_save Signal ব্যবহারের সুযোগ দেয়

───────────
📝 Line 1-3-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: from – 🔤 মডিউল থেকে ইম্পোর্ট করার কীওয়ার্ড
Word 2: django.db.models.signals – 📦 Django-র signals মডিউল
Word 3: import – 🔤 ইম্পোর্ট কীওয়ার্ড
Word 4: pre_save – 🔔 pre_save Signal

───────────────────────────────────────────────────────────────────────

📌 Line 4: from django.dispatch import receiver
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: receiver ডেকোরেটর ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে:

· django.dispatch থেকে receiver ডেকোরেটর ইম্পোর্ট করে
· Signal হ্যান্ডলার ফাংশন ডেকোরেট করতে ব্যবহার হয়

───────────
📝 Line 4-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: from – 🔤 মডিউল থেকে ইম্পোর্ট
Word 2: django.dispatch – 📦 Django-র dispatch মডিউল
Word 3: import – 🔤 ইম্পোর্ট কীওয়ার্ড
Word 4: receiver – 📨 রিসিভার ডেকোরেটর

───────────────────────────────────────────────────────────────────────

📌 Line 5: from .models import Post
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Post মডেল ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 7-8: @receiver(pre_save, sender=Post)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal রিসিভার ফাংশন ডেকোরেট করা।

⚙️ এই লাইন কী করে:

· @receiver ডেকোরেটর ব্যবহার করে
· pre_save Signal-এর জন্য রিসিভার রেজিস্টার করে
· sender=Post – শুধু Post মডেলের জন্য এই Signal কাজ করবে

⚠️ এই লাইন না থাকলে: Signal রিসিভার রেজিস্টার হতো না; Signal কাজ করত না।

───────────
📝 Line 7-8-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: @receiver – 📨 ডেকোরেটর (Signal রিসিভার)
Word 2: (pre_save – 🔔 কোন Signal
Word 3: , sender=Post) – 📤 কোন সেন্ডার (Post মডেল)

───────────────────────────────────────────────────────────────────────

📌 Line 9: def post_pre_save_handler(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal হ্যান্ডলার ফাংশন ডিফাইন করা।

⚙️ এই লাইন কী করে:

· post_pre_save_handler ফাংশন ডিফাইন করে
· sender – কোন মডেল থেকে Signal এসেছে
· instance – যে মডেল ইনস্ট্যান্সটি সেভ হতে চলেছে
· **kwargs – অতিরিক্ত প্যারামিটার

⚠️ এই লাইন না থাকলে: Signal এর জন্য কোনো হ্যান্ডলার থাকত না।

───────────
📝 Line 9-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: post_pre_save_handler – 📛 ফাংশনের নাম
Word 3: (sender – 📤 সেন্ডার প্যারামিটার
Word 4: , instance – 📋 ইনস্ট্যান্স প্যারামিটার
**Word 5: , kwargs) – ⚙️ অতিরিক্ত প্যারামিটার

───────────────────────────────────────────────────────────────────────

📌 Line 12-13: if not instance.slug: instance.slug = slugify(instance.title)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: slug খালি থাকলে title থেকে slug তৈরি করা।

⚙️ এই লাইন কী করে:

· চেক করে instance.slug খালি কিনা
· খালি হলে slugify() ব্যবহার করে slug তৈরি করে
· instance.slug-এ অ্যাসাইন করে

⚠️ এই লাইন না থাকলে: slug খালি থাকত; ইউনিক slug থাকত না।

───────────
📝 Line 12-13-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: if not instance.slug – 🔍 চেক: slug খালি কিনা
Word 2: instance.slug = slugify(instance.title) – 📝 slug তৈরি

───────────────────────────────────────────────────────────────────────

📌 Line 15-18: if Post.objects.filter(slug=instance.slug).exists():
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: slug ইউনিক কিনা চেক করা; ডুপ্লিকেট থাকলে র্যান্ডম সাফিক্স যোগ করা।

⚙️ এই লাইন কী করে:

· চেক করে একই slug আছে কিনা
· থাকলে র্যান্ডম ৪ ডিজিট যোগ করে
· ইউনিক slug তৈরি করে

⚠️ এই লাইন না থাকলে: ডুপ্লিকেট slug হলে ত্রুটি (IntegrityError) হতো।

───────────
📝 Line 15-18-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: if Post.objects.filter(slug=instance.slug).exists(): – 🔍 ডুপ্লিকেট চেক
Word 2: import random – 🎲 র্যান্ডম মডিউল
Word 3: import string – 🔤 স্ট্রিং মডিউল
Word 4: random.choices(string.digits, k=4) – 🎲 ৪ ডিজিট র্যান্ডম
Word 5: f"{instance.slug}-{random_suffix}" – 📝 ইউনিক slug

───────────────────────────────────────────────────────────────────────

📌 Line 21: print(f"📌 Pre-save: {instance.title} - Slug: {instance.slug}")
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডিবাগিং-এর জন্য লগে লেখা।

───────────────────────────────────────────────────────────────────────

📌 Line 24-31: class BlogConfig(AppConfig): def ready(self): import blog.signals
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: অ্যাপ রেডি হলে Signal রেজিস্টার করা।

⚙️ এই লাইন কী করে:

· AppConfig ক্লাস ডিফাইন করে
· ready() মেথডে Signal ইম্পোর্ট করে
· Django অ্যাপ লোড হলে Signal রেজিস্টার হয়

⚠️ এই লাইন না থাকলে: Signal রেজিস্টার হতো না; কাজ করত না।

───────────

৯৭.৩ post_save Signal

৯৭.৩.১ 🔔 post_save Signal কী?

post_save Signal টি একটি মডেল সেভ হওয়ার পরে ট্রিগার হয়। এটি model.save() মেথড কলের ঠিক পরে চালানো হয়। এই Signal ব্যবহার করে আপনি সেভ হওয়ার পর অতিরিক্ত কাজ করতে পারেন, যেমন ইমেইল পাঠানো, ক্যাশে আপডেট করা, বা অন্য মডেল তৈরি করা।

গুরুত্বপূর্ণ: post_save Signal-এ আপনি created প্যারামিটার পাবেন, যা বলে মডেলটি নতুন তৈরি হয়েছে (True) নাকি আপডেট হয়েছে (False)।

---

৯৭.৩.२ 🏗️ post_save Signal-এর সিনট্যাক্স

```python
from django.db.models.signals import post_save
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(post_save, sender=MyModel)
def my_post_save_handler(sender, instance, created, **kwargs):
    """
    📌 post_save signal handler for MyModel.
    🔔 This runs after the model is saved.
    """
    if created:
        # নতুন তৈরি হলে
        pass
    else:
        # আপডেট হলে
        pass
```

---

৯৭.৩.৩ 📋 post_save Signal-এর প্যারামিটার

প্যারামিটার টাইপ বর্ণনা
sender Model ক্লাস কোন মডেলের জন্য Signal ট্রিগার হয়েছে
instance Model instance যে মডেল ইনস্ট্যান্সটি সেভ হয়েছে
created bool True যদি নতুন তৈরি হয়, False যদি আপডেট হয়
kwargs dict অতিরিক্ত আর্গুমেন্ট
raw bool True যদি fixtures থেকে লোড হয়
using str ডেটাবেসের নাম
update_fields list কোন ফিল্ডগুলো আপডেট হয়েছে

---

৯৭.৩.৪ 📝 post_save Signal-এর উদাহরণ

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class UserProfile(models.Model):
    """👤 User profile model."""
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    location = models.CharField(max_length=100, blank=True)
    birth_date = models.DateField(null=True, blank=True)
    
    def __str__(self):
        return f"{self.user.username}'s Profile"

class Post(models.Model):
    """📝 Blog post model."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return self.title

class PostHistory(models.Model):
    """📜 Post history model for audit trail."""
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    action = models.CharField(max_length=20)  # 'created', 'updated'
    changes = models.JSONField(default=dict)
    timestamp = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"{self.action} - {self.post.title}"

# signals.py
from django.db.models.signals import post_save, pre_save
from django.dispatch import receiver
from django.core.mail import send_mail
from django.contrib.auth.models import User
from .models import UserProfile, Post, PostHistory
import json

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    """
    👤 Create UserProfile automatically when a new User is created.
    🔔 post_save signal handler for User model.
    """
    if created:
        # ✅ নতুন ইউজার তৈরি হলে UserProfile তৈরি করি
        UserProfile.objects.create(user=instance)
        print(f"✅ Profile created for {instance.username}")
        
        # 📧 ওয়েলকাম ইমেইল পাঠাই
        send_mail(
            subject='Welcome to our site!',
            message=f'Hi {instance.username}, welcome to our platform!',
            from_email='noreply@example.com',
            recipient_list=[instance.email],
            fail_silently=True,
        )

@receiver(post_save, sender=User)
def save_user_profile(sender, instance, **kwargs):
    """
    👤 Save UserProfile whenever User is updated.
    🔔 post_save signal handler for User model.
    """
    # ✅ ইউজার আপডেট হলে UserProfile সেভ করি
    if hasattr(instance, 'userprofile'):
        instance.userprofile.save()

@receiver(post_save, sender=Post)
def log_post_changes(sender, instance, created, **kwargs):
    """
    📜 Log post changes to PostHistory.
    🔔 post_save signal handler for Post model.
    """
    if created:
        # ✅ নতুন পোস্ট তৈরি হলে
        PostHistory.objects.create(
            post=instance,
            action='created',
            changes={'title': instance.title, 'content': instance.content[:100]}
        )
        print(f"📝 Post created: {instance.title}")
        
        # 📧 নোটিফিকেশন ইমেইল (ঐচ্ছিক)
        # send_notification_email(instance)
    else:
        # 🔄 পোস্ট আপডেট হলে
        # পূর্ববর্তী অবস্থা পেতে pre_save ব্যবহার করতে হবে
        # এখানে আমরা শুধু লগ করি
        PostHistory.objects.create(
            post=instance,
            action='updated',
            changes={'updated_at': str(instance.updated_at)}
        )
        print(f"🔄 Post updated: {instance.title}")

@receiver(pre_save, sender=Post)
def track_post_changes(sender, instance, **kwargs):
    """
    📊 Track changes before saving to log in post_save.
    🔔 pre_save signal handler for Post model.
    """
    # পোস্টের পূর্ববর্তী অবস্থা ট্র্যাক করার জন্য
    if instance.pk:
        try:
            old_instance = Post.objects.get(pk=instance.pk)
            # পরিবর্তন ট্র্যাক করে instance-এ সংরক্ষণ করি
            instance._old_data = {
                'title': old_instance.title,
                'content': old_instance.content,
            }
        except Post.DoesNotExist:
            pass

# apps.py
from django.apps import AppConfig

class BlogConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'blog'
    
    def ready(self):
        # ✅ Signal রেজিস্টার
        import blog.signals
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-3: from django.db.models.signals import post_save, pre_save
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: post_save এবং pre_save Signal ইম্পোর্ট করার জন্য।

───────────
📝 Line 1-3-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: from – 🔤 মডিউল থেকে ইম্পোর্ট
Word 2: django.db.models.signals – 📦 signals মডিউল
Word 3: import – 🔤 ইম্পোর্ট কীওয়ার্ড
Word 4: post_save, pre_save – 🔔 দুইটি Signal

───────────────────────────────────────────────────────────────────────

📌 Line 4-5: from django.dispatch import receiver এবং from django.core.mail import send_mail
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: receiver ডেকোরেটর এবং send_mail ফাংশন ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 8-9: @receiver(post_save, sender=User)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: User মডেলের জন্য post_save Signal রিসিভার রেজিস্টার করা।

───────────

📌 Line 10: def create_user_profile(sender, instance, created, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal হ্যান্ডলার ফাংশন ডিফাইন করা।

⚙️ এই লাইন কী করে:

· created প্যারামিটার পায় – নতুন তৈরি নাকি আপডেট

───────────
📝 Line 10-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: create_user_profile – 📛 ফাংশনের নাম
Word 3: (sender – 📤 সেন্ডার
Word 4: , instance – 📋 ইনস্ট্যান্স
Word 5: , created – 🆕 তৈরি হয়েছে কিনা
**Word 6: , kwargs) – ⚙️ অতিরিক্ত প্যারামিটার

───────────────────────────────────────────────────────────────────────

📌 Line 13-14: if created: UserProfile.objects.create(user=instance)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: নতুন ইউজার তৈরি হলে UserProfile তৈরি করা।

⚙️ এই লাইন কী করে:

· created চেক করে – True হলে নতুন তৈরি
· UserProfile.objects.create(user=instance) – প্রোফাইল তৈরি

⚠️ এই লাইন না থাকলে: UserProfile ম্যানুয়ালি তৈরি করতে হতো।

───────────────────────────────────────────────────────────────────────

📌 Line 17-23: send_mail(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: নতুন ইউজারকে ওয়েলকাম ইমেইল পাঠানো।

⚙️ এই লাইন কী করে:

· send_mail ফাংশন কল করে
· subject, message, from_email, recipient_list পাস করে
· fail_silently=True – ইমেইল ব্যর্থ হলে ত্রুটি দেখায় না

───────────
📝 Line 17-23-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: send_mail – 📧 ইমেইল পাঠানোর ফাংশন
Word 2: subject='Welcome to our site!' – 📧 ইমেইলের বিষয়
Word 3: message=f'Hi {instance.username}...' – 📧 বার্তা
Word 4: from_email='noreply@example.com' – 📧 প্রেরক
Word 5: recipient_list=[instance.email] – 📧 প্রাপক
Word 6: fail_silently=True – ⚠️ ব্যর্থ হলে চুপ থাকো

───────────────────────────────────────────────────────────────────────

📌 Line 26-27: @receiver(post_save, sender=User)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: আরেকটি post_save Signal রিসিভার (User মডেলের জন্য)।

───────────────────────────────────────────────────────────────────────

📌 Line 28: def save_user_profile(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ইউজার আপডেট হলে UserProfile সেভ করা।

⚙️ এই লাইন কী করে:

· hasattr(instance, 'userprofile') – প্রোফাইল আছে কিনা চেক
· instance.userprofile.save() – প্রোফাইল সেভ

⚠️ এই লাইন না থাকলে: UserProfile আপডেট হতো না।

───────────

📌 Line 34-35: @receiver(post_save, sender=Post)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Post মডেলের জন্য post_save Signal রিসিভার।

───────────────────────────────────────────────────────────────────────

📌 Line 36: def log_post_changes(sender, instance, created, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: পোস্টের পরিবর্তন লগ করা।

───────────

📌 Line 39-45: if created: PostHistory.objects.create(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: নতুন পোস্ট তৈরি হলে PostHistory-তে লগ করা।

⚙️ এই লাইন কী করে:

· created চেক করে
· PostHistory.objects.create() – নতুন লগ তৈরি

───────────

📌 Line 47-54: else: PostHistory.objects.create(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: পোস্ট আপডেট হলে PostHistory-তে লগ করা।

───────────

📌 Line 57-67: @receiver(pre_save, sender=Post) def track_post_changes(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_save Signal ব্যবহার করে পোস্টের পুরোনো ডেটা ট্র্যাক করা।

⚙️ এই লাইন কী করে:

· instance.pk চেক করে (পোস্ট ইতিমধ্যে আছে কিনা)
· পুরোনো পোস্ট ডেটা instance._old_data-তে সংরক্ষণ করে
· post_save-তে ব্যবহারের জন্য

⚠️ এই লাইন না থাকলে: পরিবর্তন ট্র্যাক করা যেত না।

───────────

📌 Line 70-79: class BlogConfig(AppConfig): def ready(self): import blog.signals
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: অ্যাপ রেডি হলে Signal রেজিস্টার করা।

───────────

৯৭.৪ Signal সংযোগ করার পদ্ধতি

৯৭.৪.১ 📨 Decorator পদ্ধতি (সুপারিশকৃত)

```python
# signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver
from .models import MyModel

@receiver(post_save, sender=MyModel)
def my_handler(sender, instance, created, **kwargs):
    """🔔 Signal handler using decorator."""
    if created:
        print(f"✅ New {instance} created!")

# apps.py
class MyAppConfig(AppConfig):
    def ready(self):
        import myapp.signals  # ✅ Signal রেজিস্টার
```

---

৯৭.৪.২ 🔗 Manual পদ্ধতি

```python
# signals.py
from django.db.models.signals import post_save
from .models import MyModel

def my_handler(sender, instance, created, **kwargs):
    """🔔 Signal handler without decorator."""
    if created:
        print(f"✅ New {instance} created!")

# ✅ Signal সংযোগ (ম্যানুয়ালি)
post_save.connect(my_handler, sender=MyModel)

# apps.py
class MyAppConfig(AppConfig):
    def ready(self):
        import myapp.signals  # Signal রেজিস্টার
```

---

৯৭.৪.৩ 📊 একাধিক Signal একত্রে

```python
# signals.py
from django.db.models.signals import pre_save, post_save, pre_delete, post_delete
from django.dispatch import receiver
from .models import MyModel

@receiver([pre_save, post_save, pre_delete, post_delete], sender=MyModel)
def my_all_handler(sender, instance, **kwargs):
    """🔔 Handler for multiple signals."""
    signal_name = kwargs.get('signal', 'unknown')
    print(f"📌 {signal_name} triggered for {instance}")
```

---

৯৭.৫ Signal-এর Execution Order

৯৭.৫.১ 🔄 Order of Execution

যখন একটি মডেল সেভ হয়, নিচের ক্রমে Signal গুলো চলে:

```
1. pre_save Signal
   ↓
2. model.save() (ডেটাবেসে সেভ)
   ↓
3. post_save Signal
```

গুরুত্বপূর্ণ:

· pre_save-এ আপনি instance-এর ডেটা পরিবর্তন করতে পারেন
· post_save-এ আপনি created প্যারামিটার পাবেন
· pre_save-এর পরিবর্তন post_save-এ প্রতিফলিত হয়

---

৯৭.৫.২ 📝 Execution Order-এর উদাহরণ

```python
@receiver(pre_save, sender=Post)
def pre_save_logger(sender, instance, **kwargs):
    print(f"1️⃣ pre_save: {instance.title}")

@receiver(post_save, sender=Post)
def post_save_logger(sender, instance, created, **kwargs):
    print(f"3️⃣ post_save: {instance.title}, created={created}")

# যখন Post.save() কল করা হয়:
# Output:
# 1️⃣ pre_save: My Post
# (ডেটাবেসে সেভ হয়)
# 3️⃣ post_save: My Post, created=True
```

---

৯৭.৬ Signal-এর সাধারণ ভুল ও সমাধান

❌ ভুল 🧐 কারণ ✅ সমাধান
Signal রেজিস্টার না করা ready()-এ Signal ইম্পোর্ট না করা apps.py-তে import signals করুন
Infinite Loop Signal-এর ভিতরে আবার save করা update_fields ব্যবহার করুন বা শর্ত যোগ করুন
pre_save-এ created ব্যবহার pre_save-এ created পাওয়া যায় না post_save ব্যবহার করুন
Signal-এ ভারী কাজ পারফরম্যান্স ইমপ্যাক্ট Celery বা background task ব্যবহার করুন
Multiple Signals একই কাজ ডুপ্লিকেট কোড একত্রিত করুন বা শর্ত যোগ করুন
Transaction-এ Signal রোলব্যাক হলে Signal চলে on_commit ব্যবহার করুন

---

৯৭.৬.১ 🔄 Infinite Loop সমাধান

```python
@receiver(post_save, sender=Post)
def update_slug(sender, instance, created, **kwargs):
    """🔄 Update slug without infinite loop."""
    if created:
        # শুধু নতুন তৈরি হলে কাজ করি
        instance.slug = slugify(instance.title)
        # ✅ update_fields ব্যবহার করে পুনরায় save করি (Signal আবার ট্রিগার হবে না)
        instance.save(update_fields=['slug'])
```

অথবা:

```python
@receiver(pre_save, sender=Post)
def update_slug(sender, instance, **kwargs):
    """🔄 Update slug in pre_save (no recursion)."""
    if not instance.slug:
        instance.slug = slugify(instance.title)
        # ✅ pre_save-এ save করি না, শুধু instance মডিফাই করি
```

---

৯৭.৬.২ ⚡ ভারী কাজের সমাধান (Celery ব্যবহার)

```python
# tasks.py
from celery import shared_task

@shared_task
def send_welcome_email(user_id):
    """📧 Send welcome email asynchronously."""
    user = User.objects.get(id=user_id)
    send_mail(
        subject='Welcome!',
        message=f'Welcome {user.username}!',
        from_email='noreply@example.com',
        recipient_list=[user.email],
    )

# signals.py
@receiver(post_save, sender=User)
def send_welcome_email_async(sender, instance, created, **kwargs):
    """📧 Send welcome email asynchronously using Celery."""
    if created:
        send_welcome_email.delay(instance.id)  # ✅ Asynchronous
```

---

৯৭.৭ Skillion প্রজেক্টে Signals-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Signals-এর ব্যবহার:

```python
# common/models.py
from django.db import models

class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True

# courses/models.py
from django.db import models
from common.models import TimeStampedModel

class Course(TimeStampedModel):
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    students_count = models.IntegerField(default=0)
    is_published = models.BooleanField(default=False)
    
    def __str__(self):
        return self.title

class Enrollment(TimeStampedModel):
    STATUS_CHOICES = [
        ('pending', 'Pending'),
        ('active', 'Active'),
        ('completed', 'Completed'),
        ('cancelled', 'Cancelled'),
    ]
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    student = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='pending')
    progress = models.IntegerField(default=0)  # 0-100
    
    def __str__(self):
        return f"{self.student.username} - {self.course.title}"

class Certificate(TimeStampedModel):
    enrollment = models.OneToOneField(Enrollment, on_delete=models.CASCADE)
    certificate_id = models.CharField(max_length=50, unique=True)
    issued_at = models.DateTimeField(auto_now_add=True)
    pdf_file = models.FileField(upload_to='certificates/', blank=True)
    
    def __str__(self):
        return f"Certificate for {self.enrollment.student.username}"

# signals.py
from django.db.models.signals import post_save, pre_save
from django.dispatch import receiver
from django.core.mail import send_mail
from django.utils.text import slugify
from .models import Course, Enrollment, Certificate
import uuid

# 🔔 1. Course: স্বয়ংক্রিয়ভাবে slug তৈরি
@receiver(pre_save, sender=Course)
def course_pre_save_handler(sender, instance, **kwargs):
    """
    📌 Automatically generate slug from title for Course.
    """
    if not instance.slug:
        instance.slug = slugify(instance.title)

# 🔔 2. Enrollment: স্ট্যাটাস পরিবর্তনে ইমেইল
@receiver(post_save, sender=Enrollment)
def enrollment_post_save_handler(sender, instance, created, **kwargs):
    """
    📧 Send email when enrollment status changes or new enrollment is created.
    """
    if created:
        # ✅ নতুন এনরোলমেন্ট হলে স্টুডেন্টকে ইমেইল
        send_mail(
            subject='Enrollment Confirmation',
            message=f'You have enrolled in {instance.course.title}',
            from_email='noreply@skillion.com',
            recipient_list=[instance.student.email],
            fail_silently=True,
        )
    else:
        # ✅ স্ট্যাটাস পরিবর্তনে ইমেইল
        if instance.status == 'active':
            send_mail(
                subject='Enrollment Activated',
                message=f'Your enrollment for {instance.course.title} is now active!',
                from_email='noreply@skillion.com',
                recipient_list=[instance.student.email],
                fail_silently=True,
            )
        elif instance.status == 'completed':
            # 🔔 কোর্স শেষ হলে সার্টিফিকেট তৈরি
            Certificate.objects.get_or_create(
                enrollment=instance,
                defaults={'certificate_id': f'CERT-{uuid.uuid4().hex[:8].upper()}'}
            )
            send_mail(
                subject='Course Completed!',
                message=f'Congratulations! You have completed {instance.course.title}',
                from_email='noreply@skillion.com',
                recipient_list=[instance.student.email],
                fail_silently=True,
            )

# 🔔 3. Enrollment: প্রোগ্রেস আপডেটে প্যারেন্ট কোর্সের students_count আপডেট
@receiver(post_save, sender=Enrollment)
def update_course_students_count(sender, instance, **kwargs):
    """
    📊 Update course students_count when enrollment is active.
    """
    if instance.status == 'active':
        # ✅ অ্যাক্টিভ এনরোলমেন্টের সংখ্যা গণনা
        active_enrollments = Enrollment.objects.filter(
            course=instance.course,
            status='active'
        ).count()
        instance.course.students_count = active_enrollments
        instance.course.save(update_fields=['students_count'])

# 🔔 4. User: প্রোফাইল তৈরি
@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    """
    👤 Create UserProfile automatically when a new User is created.
    """
    if created:
        UserProfile.objects.create(user=instance)

# 🔔 5. UserProfile: update
@receiver(post_save, sender=User)
def save_user_profile(sender, instance, **kwargs):
    """
    👤 Save UserProfile whenever User is updated.
    """
    if hasattr(instance, 'userprofile'):
        instance.userprofile.save()

# 🔔 6. Certificate: PDF তৈরি (Celery ব্যবহার)
@receiver(post_save, sender=Certificate)
def generate_certificate_pdf(sender, instance, created, **kwargs):
    """
    📄 Generate PDF certificate asynchronously.
    """
    if created:
        # ✅ Asynchronously PDF তৈরি
        from .tasks import generate_certificate_pdf_task
        generate_certificate_pdf_task.delay(instance.id)

# apps.py
from django.apps import AppConfig

class CoursesConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'courses'
    
    def ready(self):
        # ✅ Signal রেজিস্টার
        import courses.signals
```

───────────

📝 সারাংশ (Summary)

• 🎯 Signals হলো Django-র ইভেন্ট-ড্রiven সিস্টেম যা নির্দিষ্ট ইভেন্টে কোড চালায়
• 🔔 pre_save – মডেল সেভ হওয়ার আগে চলে (ডেটা মডিফাই করতে)
• 🔔 post_save – মডেল সেভ হওয়ার পরে চলে (ইমেইল, ক্যাশে, লগিং)
• 📨 @receiver ডেকোরেটর ব্যবহার করে Signal রিসিভার রেজিস্টার করা হয়
• 📋 post_save-এ created প্যারামিটার পাবেন (নতুন তৈরি নাকি আপডেট)
• 🔗 Signal সংযোগ করতে apps.py-তে ready() মেথডে ইম্পোর্ট করতে হয়
• 🔄 Infinite Loop এড়াতে update_fields ব্যবহার করুন বা pre_save ব্যবহার করুন
• ⚡ ভারী কাজের জন্য Celery ব্যবহার করুন
• 📊 Skillion-এ Signals ব্যবহার: slug তৈরি, ইমেইল, সার্টিফিকেট, কাউন্ট আপডেট

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ Signal রেজিস্টার না করা – apps.py-তে ইম্পোর্ট না করা। ✅ সমাধান: ready()-তে import signals করুন।

২. ❌ Infinite Loop – Signal-এর ভিতরে আবার save করা। ✅ সমাধান: update_fields ব্যবহার করুন।

৩. ❌ pre_save-এ created ব্যবহার – pre_save-এ created পাওয়া যায় না। ✅ সমাধান: post_save ব্যবহার করুন।

৪. ❌ Signal-এ ভারী কাজ – পারফরম্যান্স ইমপ্যাক্ট। ✅ সমাধান: Celery ব্যবহার করুন।

৫. ❌ Transaction-এ Signal – রোলব্যাক হলে Signal চলে। ✅ সমাধান: on_commit ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📨 Signal রেজিস্টার করতে ভুলবেন না:

```python
# apps.py
def ready(self):
    import myapp.signals
```

২. 🔄 Infinite Loop এড়াতে update_fields ব্যবহার করুন:

```python
instance.save(update_fields=['field_name'])
```

৩. ⚡ ভারী কাজ Celery-তে করুন:

```python
send_email_task.delay(user_id)
```

৪. 📋 post_save-এ created ব্যবহার করুন:

```python
if created:
    # নতুন তৈরি
else:
    # আপডেট
```

───────────

🏋️ ব্যায়াম (Exercises)

১. 🔔 pre_save Signal তৈরি করুন যা মডেল সেভ হওয়ার আগে slug তৈরি করে।

```python
@receiver(pre_save, sender=Post)
def create_slug(sender, instance, **kwargs):
    if not instance.slug:
        instance.slug = slugify(instance.title)
```

২. 🔔 post_save Signal তৈরি করুন যা নতুন ইউজার তৈরি হলে প্রোফাইল তৈরি করে।

```python
@receiver(post_save, sender=User)
def create_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)
```

৩. 🔔 post_save Signal তৈরি করুন যা পোস্ট তৈরি হলে ইমেইল পাঠায়।

```python
@receiver(post_save, sender=Post)
def send_notification(sender, instance, created, **kwargs):
    if created:
        send_mail(...)
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📚 ব্লগ ম্যানেজমেন্ট সিস্টেম

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    slug = models.SlugField(unique=True, blank=True)
    views = models.IntegerField(default=0)
    is_published = models.BooleanField(default=False)

class PostView(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    ip_address = models.GenericIPAddressField()
    viewed_at = models.DateTimeField(auto_now_add=True)

# signals.py
@receiver(pre_save, sender=Post)
def create_slug(sender, instance, **kwargs):
    if not instance.slug:
        instance.slug = slugify(instance.title)

@receiver(post_save, sender=Post)
def log_post_creation(sender, instance, created, **kwargs):
    if created:
        print(f"📝 New post: {instance.title}")
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔔 pre_save এবং post_save-এর মধ্যে পার্থক্য কী?

উত্তর: pre_save সেভ হওয়ার আগে চলে, post_save সেভ হওয়ার পরে চলে। pre_save-এ ডেটা মডিফাই করা যায়, post_save-এ created প্যারামিটার পাওয়া যায়।

---

প্রশ্ন ২: 📨 Signal রেজিস্টার করতে কী করতে হবে?

উত্তর: apps.py-তে ready() মেথডে Signal ইম্পোর্ট করতে হবে:

```python
def ready(self):
    import myapp.signals
```

---

প্রশ্ন ৩: 🔄 Infinite Loop কীভাবে এড়াবেন?

উত্তর: update_fields ব্যবহার করে বা pre_save ব্যবহার করে:

```python
instance.save(update_fields=['field_name'])
```

---

প্রশ্ন ৪: ⚡ Signal-এ ভারী কাজ করলে কী হবে?

উত্তর: পারফরম্যান্স ইমপ্যাক্ট হবে। সমাধান: Celery ব্যবহার করে অ্যাসিঙ্ক্রোনাসভাবে কাজ করুন।

---

প্রশ্ন ৫: 📋 post_save-এ created প্যারামিটার কী?

উত্তর: created True হলে মডেলটি নতুন তৈরি হয়েছে, False হলে আপডেট হয়েছে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯৮-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই