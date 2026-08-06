━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৯: Signals (m2m_changed)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা pre_delete এবং post_delete Signals সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django-র আরেকটি অত্যন্ত গুরুত্বপূর্ণ এবং বিশেষায়িত Signal—m2m_changed—সম্পর্কে জানবো। এই Signal টি ManyToManyField-এর সাথে সম্পর্কিত যেকোনো পরিবর্তনের (যোগ, অপসারণ, ক্লিয়ার) সময় ট্রিগার হয়। এটি অত্যন্ত শক্তিশালী যখন আপনি Many-to-Many সম্পর্কের পরিবর্তন ট্র্যাক করতে, অথবা সম্পর্ক পরিবর্তনের সময় অতিরিক্ত কাজ করতে চান। এই অধ্যায়ে আমরা m2m_changed Signal-এর প্রতিটি দিক, প্রতিটি কনসেপ্ট, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 m2m_changed Signal কী এবং কেন এটি অপরিহার্য
• 🔔 m2m_changed Signal-এর সম্পূর্ণ বিশ্লেষণ
• 📋 Signal-এর প্যারামিটার (sender, instance, action, reverse, model, pk_set, kwargs)
• 🏷️ Action টাইপসমূহ (pre_add, post_add, pre_remove, post_remove, pre_clear, post_clear)
• 🔄 pre_ এবং post_ Action-এর মধ্যে পার্থক্য
• 🔗 ManyToManyField-এর সাথে Signal সংযোগ
• 🧩 Intermediate (Through) Model-এর সাথে m2m_changed
• 📊 Signal-এর Execution Order
• ⚠️ m2m_changed Signal-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে m2m_changed Signal-এর ব্যবহারিক প্রয়োগ

───────────

৯৯.১ m2m_changed Signal-এর পরিচয়

৯৯.১.১ 🔍 m2m_changed Signal কী?

m2m_changed Signal টি Django-র একটি বিশেষ Signal যা ManyToManyField-এর সাথে সম্পর্কিত যেকোনো পরিবর্তনের সময় ট্রিগার হয়। যখনই আপনি একটি Many-to-Many সম্পর্কে কোনো অবজেক্ট যোগ (add), অপসারণ (remove), অথবা ক্লিয়ার (clear) করেন, তখন এই Signal টি চালু হয়।

সহজ ভাষায়: m2m_changed হলো Many-to-Many সম্পর্কের "চেঞ্জ ডিটেক্টর" —যখনই সম্পর্ক পরিবর্তিত হয়, এটি আপনাকে জানায় এবং আপনি সেই সুযোগে কিছু কাজ করতে পারেন।

---

৯৯.১.২ 🎯 m2m_changed Signal কেন ব্যবহার করবেন?

m2m_changed Signal-এর ব্যবহার অপরিসীম, কারণ:

১. 📊 সম্পর্ক ট্র্যাকিং – Many-to-Many সম্পর্কের পরিবর্তন ট্র্যাক করতে।
২. 📧 নোটিফিকেশন – কোনো অবজেক্ট যোগ/অপসারণ করলে নোটিফিকেশন পাঠাতে।
৩. 📈 কাউন্ট আপডেট – সম্পর্কিত অবজেক্টের সংখ্যা আপডেট করতে।
৪. 🔄 ক্যাশে ইনভ্যালিডেশন – সম্পর্ক পরিবর্তিত হলে ক্যাশে ক্লিয়ার করতে।
৫. 🔗 সম্পর্কিত ডেটা আপডেট – সম্পর্কের মাধ্যমে সংযুক্ত ডেটা আপডেট করতে।
६. 📜 অডিট ট্রেইল – সম্পর্কের পরিবর্তন লগ করতে।

---

৯৯.১.৩ 🏷️ Action টাইপসমূহ

m2m_changed Signal-এর ছয়টি ভিন্ন Action টাইপ আছে:

Action বর্ণনা কখন ট্রিগার হয়
pre_add যোগ করার আগে add() কলের আগে
post_add যোগ করার পরে add() কলের পরে
pre_remove অপসারণের আগে remove() কলের আগে
post_remove অপসারণের পরে remove() কলের পরে
pre_clear ক্লিয়ার করার আগে clear() কলের আগে
post_clear ক্লিয়ার করার পরে clear() কলের পরে

গুরুত্বপূর্ণ:

· pre_* Action-এ আপনি পরিবর্তনটি বাতিল করতে পারবেন না (Django এটি সমর্থন করে না)।
· post_* Action-এ পরিবর্তনটি ইতিমধ্যে ঘটে গেছে।
· pk_set প্যারামিটারটি কোন PK গুলো যোগ/অপসারণ হচ্ছে তা জানায়।

---

৯৯.২ m2m_changed Signal-এর সিনট্যাক্স ও প্যারামিটার

৯৯.২.১ 🔔 m2m_changed Signal-এর সিনট্যাক্স

```python
from django.db.models.signals import m2m_changed
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(m2m_changed, sender=MyModel.my_m2m_field.through)
def my_m2m_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    📌 m2m_changed signal handler for MyModel's my_m2m_field.
    🔔 This runs when the ManyToMany relationship changes.
    """
    if action == 'pre_add':
        # যোগ করার আগে
        pass
    elif action == 'post_add':
        # যোগ করার পরে
        pass
    elif action == 'pre_remove':
        # অপসারণের আগে
        pass
    elif action == 'post_remove':
        # অপসারণের পরে
        pass
    elif action == 'pre_clear':
        # ক্লিয়ার করার আগে
        pass
    elif action == 'post_clear':
        # ক্লিয়ার করার পরে
        pass
```

---

৯৯.২.২ 📋 m2m_changed Signal-এর প্যারামিটার

প্যারামিটার টাইপ বর্ণনা
sender Model ক্লাস Intermediate (Through) Model
instance Model instance যে ইনস্ট্যান্সের ManyToManyField পরিবর্তিত হচ্ছে
action str কোন Action ঘটেছে (pre_add, post_add, ইত্যাদি)
reverse bool True যদি রিভার্স দিক থেকে পরিবর্তন হয়
model Model ক্লাস যে মডেলের সাথে সম্পর্ক (অন্য পাশের মডেল)
pk_set set যোগ/অপসারণ করা PK গুলোর সেট
kwargs dict অতিরিক্ত আর্গুমেন্ট
using str ডেটাবেসের নাম

---

৯৯.২.৩ 🏗️ Sender-এর সঠিক ব্যবহার

গুরুত্বপূর্ণ: m2m_changed Signal-এর sender প্যারামিটারে ManyToManyField-এর Through Model দিতে হবে।

```python
# ✅ সঠিক পদ্ধতি
@receiver(m2m_changed, sender=Post.tags.through)
def tags_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    pass

# ❌ ভুল পদ্ধতি (এটি কাজ করবে না)
@receiver(m2m_changed, sender=Post)
def tags_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    pass
```

---

৯৯.৩ m2m_changed Signal-এর উদাহরণ

৯৯.৩.১ 📝 বেসিক উদাহরণ

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class Tag(models.Model):
    """🏷️ Tag model."""
    name = models.CharField(max_length=50, unique=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    """📝 Post model with ManyToMany tags."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    tags = models.ManyToManyField(Tag, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title

class TagChangeLog(models.Model):
    """📜 Log of tag changes."""
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    action = models.CharField(max_length=20)
    tag_names = models.JSONField(default=list)
    timestamp = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"{self.post.title} - {self.action}"

# signals.py
from django.db.models.signals import m2m_changed
from django.dispatch import receiver
from .models import Post, Tag, TagChangeLog

@receiver(m2m_changed, sender=Post.tags.through)
def post_tags_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    📌 m2m_changed signal handler for Post's tags field.
    🔔 Logs all tag changes on a post.
    """
    # 1️⃣ শুধু ফরওয়ার্ড দিকের পরিবর্তন ট্র্যাক করি (reverse=False)
    if reverse:
        return
    
    # 2️⃣ pk_set খালি হলে কিছু করি না
    if not pk_set and action not in ['pre_clear', 'post_clear']:
        return
    
    # 3️⃣ Action অনুযায়ী কাজ করি
    if action == 'pre_add':
        # 🆕 যোগ করার আগে
        tag_names = list(Tag.objects.filter(pk__in=pk_set).values_list('name', flat=True))
        print(f"🔄 Pre-add: Adding tags {tag_names} to post '{instance.title}'")
        
        # 📊 ভ্যালিডেশন (ঐচ্ছিক)
        if len(tag_names) > 10:
            print(f"⚠️ Warning: Adding more than 10 tags to post '{instance.title}'")
    
    elif action == 'post_add':
        # ✅ যোগ করার পরে
        tag_names = list(Tag.objects.filter(pk__in=pk_set).values_list('name', flat=True))
        print(f"✅ Post-add: Tags {tag_names} added to post '{instance.title}'")
        
        # 📜 লগ তৈরি
        TagChangeLog.objects.create(
            post=instance,
            action='add',
            tag_names=tag_names
        )
        
        # 📧 নোটিফিকেশন (ঐচ্ছিক)
        # send_notification(f"Tags added to {instance.title}: {tag_names}")
    
    elif action == 'pre_remove':
        # 🔄 অপসারণের আগে
        tag_names = list(Tag.objects.filter(pk__in=pk_set).values_list('name', flat=True))
        print(f"🔄 Pre-remove: Removing tags {tag_names} from post '{instance.title}'")
    
    elif action == 'post_remove':
        # ✅ অপসারণের পরে
        tag_names = list(Tag.objects.filter(pk__in=pk_set).values_list('name', flat=True))
        print(f"✅ Post-remove: Tags {tag_names} removed from post '{instance.title}'")
        
        # 📜 লগ তৈরি
        TagChangeLog.objects.create(
            post=instance,
            action='remove',
            tag_names=tag_names
        )
    
    elif action == 'pre_clear':
        # 🗑️ ক্লিয়ার করার আগে
        current_tags = list(instance.tags.all().values_list('name', flat=True))
        print(f"🔄 Pre-clear: Clearing all tags from post '{instance.title}'. Current tags: {current_tags}")
    
    elif action == 'post_clear':
        # ✅ ক্লিয়ার করার পরে
        print(f"✅ Post-clear: All tags cleared from post '{instance.title}'")
        
        # 📜 লগ তৈরি
        TagChangeLog.objects.create(
            post=instance,
            action='clear',
            tag_names=[]
        )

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

📌 Line 1-3: from django.db.models.signals import m2m_changed
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: m2m_changed Signal ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে:

· django.db.models.signals থেকে m2m_changed ইম্পোর্ট করে
· m2m_changed Signal ব্যবহারের সুযোগ দেয়

───────────
📝 Line 1-3-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: from – 🔤 মডিউল থেকে ইম্পোর্ট করার কীওয়ার্ড
Word 2: django.db.models.signals – 📦 Django-র signals মডিউল
Word 3: import – 🔤 ইম্পোর্ট কীওয়ার্ড
Word 4: m2m_changed – 🔔 m2m_changed Signal

───────────────────────────────────────────────────────────────────────

📌 Line 4: from django.dispatch import receiver
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: receiver ডেকোরেটর ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 5: from .models import Post, Tag, TagChangeLog
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: মডেলগুলো ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 7-8: @receiver(m2m_changed, sender=Post.tags.through)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Post-এর tags ManyToManyField-এর জন্য m2m_changed Signal রিসিভার রেজিস্টার করা।

⚙️ এই লাইন কী করে:

· @receiver ডেকোরেটর ব্যবহার করে
· m2m_changed Signal-এর জন্য রিসিভার রেজিস্টার করে
· sender=Post.tags.through – Through Model ব্যবহার করে

⚠️ এই লাইন না থাকলে: Signal রিসিভার রেজিস্টার হতো না; Signal কাজ করত না।

───────────
📝 Line 7-8-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: @receiver – 📨 ডেকোরেটর (Signal রিসিভার)
Word 2: (m2m_changed – 🔔 কোন Signal
Word 3: , sender=Post.tags.through) – 📤 সেন্ডার (Through Model)

───────────────────────────────────────────────────────────────────────

📌 Line 9: def post_tags_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal হ্যান্ডলার ফাংশন ডিফাইন করা।

⚙️ এই লাইন কী করে:

· sender – Through Model
· instance – যে ইনস্ট্যান্সের ManyToManyField পরিবর্তিত হচ্ছে
· action – কোন Action (pre_add, post_add, ইত্যাদি)
· reverse – রিভার্স দিক থেকে পরিবর্তন কিনা
· model – অন্য পাশের মডেল (Tag)
· pk_set – যোগ/অপসারণ করা PK গুলো

───────────
📝 Line 9-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: post_tags_changed_handler – 📛 ফাংশনের নাম
Word 3: (sender – 📤 সেন্ডার
Word 4: , instance – 📋 ইনস্ট্যান্স
Word 5: , action – 🏷️ Action
Word 6: , reverse – 🔄 রিভার্স
Word 7: , model – 📦 মডেল
Word 8: , pk_set – 🔑 PK সেট
**Word 9: , kwargs) – ⚙️ অতিরিক্ত প্যারামিটার

───────────────────────────────────────────────────────────────────────

📌 Line 12-13: if reverse: return
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: শুধু ফরওয়ার্ড দিকের পরিবর্তন ট্র্যাক করা।

⚙️ এই লাইন কী করে:

· reverse=True হলে ফাংশন থেকে রিটার্ন করে
· শুধু ফরওয়ার্ড দিকের পরিবর্তন প্রসেস করে

⚠️ এই লাইন না থাকলে: রিভার্স দিকের পরিবর্তনও প্রসেস হতো, যা ডুপ্লিকেট কাজ করত।

───────────

📌 Line 16-17: if not pk_set and action not in ['pre_clear', 'post_clear']: return
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pk_set খালি থাকলে কিছু না করা (clear ব্যতীত)।

───────────

📌 Line 20-26: if action == 'pre_add':
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_add Action-এর জন্য কাজ করা।

⚙️ এই লাইন কী করে:

· pk_set থেকে Tag PK গুলো নেয়
· Tag.objects.filter(pk__in=pk_set) – Tag objects পায়
· .values_list('name', flat=True) – নামের লিস্ট পায়
· লগে লেখে

───────────
📝 Line 20-26-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: if action == 'pre_add': – 🔍 চেক: pre_add কিনা
Word 2: tag_names = list(Tag.objects.filter(pk__in=pk_set).values_list('name', flat=True)) – 📋 ট্যাগের নামের লিস্ট
Word 3: print(f"🔄 Pre-add: Adding tags {tag_names} to post '{instance.title}'") – 📝 লগ

───────────────────────────────────────────────────────────────────────

📌 Line 29-31: if len(tag_names) > 10: print(f"⚠️ Warning: Adding more than 10 tags...")
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ১০টির বেশি ট্যাগ যোগ করলে সতর্কতা দেখানো।

───────────

📌 Line 33-46: elif action == 'post_add':
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: post_add Action-এর জন্য কাজ করা।

⚙️ এই লাইন কী করে:

· যোগ করার পর লগ তৈরি করে
· TagChangeLog.objects.create() – লগ রেকর্ড তৈরি

───────────
📝 Line 33-46-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: elif action == 'post_add': – 🔍 চেক: post_add কিনা
Word 2: TagChangeLog.objects.create( – 📜 লগ তৈরি
Word 3: post=instance – 📋 কোন পোস্ট
Word 4: action='add' – 🏷️ Action
Word 5: tag_names=tag_names – 📋 ট্যাগের নাম

───────────────────────────────────────────────────────────────────────

📌 Line 48-55: elif action == 'pre_remove':
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_remove Action-এর জন্য কাজ করা।

───────────

📌 Line 57-67: elif action == 'post_remove':
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: post_remove Action-এর জন্য কাজ করা (লগ তৈরি)।

───────────

📌 Line 69-75: elif action == 'pre_clear':
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_clear Action-এর জন্য কাজ করা।

⚙️ এই লাইন কী করে:

· instance.tags.all() – বর্তমান সব ট্যাগ পায়
· ক্লিয়ার করার আগে লগে লেখে

───────────

📌 Line 77-86: elif action == 'post_clear':
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: post_clear Action-এর জন্য কাজ করা (লগ তৈরি)।

───────────

📌 Line 89-98: class BlogConfig(AppConfig): def ready(self): import blog.signals
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: অ্যাপ রেডি হলে Signal রেজিস্টার করা।

───────────

৯৯.৪ Reverse Direction এবং m2m_changed

৯৯.৪.১ 🔄 Reverse Direction কী?

Many-to-Many সম্পর্কের উভয় দিক থেকেই পরিবর্তন সম্ভব। উদাহরণস্বরূপ:

```python
# ফরওয়ার্ড দিক (Post থেকে Tag যোগ)
post.tags.add(tag1, tag2)

# রিভার্স দিক (Tag থেকে Post যোগ)
tag.post_set.add(post1, post2)
```

reverse প্যারামিটারটি বলে কোন দিক থেকে পরিবর্তন হয়েছে:

· reverse=False – ফরওয়ার্ড দিক (Post.tags)
· reverse=True – রিভার্স দিক (Tag.post_set)

---

৯৯.৪.২ 📝 Reverse Direction-এর উদাহরণ

```python
@receiver(m2m_changed, sender=Post.tags.through)
def tags_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    📌 m2m_changed signal handler for Post.tags.
    🔄 Handles both forward and reverse directions.
    """
    if reverse:
        # 🔄 রিভার্স দিক থেকে পরিবর্তন (Tag থেকে Post যোগ)
        print(f"🔄 Reverse change: Tag '{instance.name}' is being modified")
        # instance হলো Tag (কারণ রিভার্স দিক থেকে এসেছে)
        # pk_set হলো Post PK গুলো
        post_ids = pk_set
        post_titles = list(Post.objects.filter(pk__in=post_ids).values_list('title', flat=True))
        print(f"📋 Posts affected: {post_titles}")
    else:
        # ➡️ ফরওয়ার্ড দিক থেকে পরিবর্তন (Post থেকে Tag যোগ)
        print(f"➡️ Forward change: Post '{instance.title}' is being modified")
        # instance হলো Post
        # pk_set হলো Tag PK গুলো
        tag_names = list(Tag.objects.filter(pk__in=pk_set).values_list('name', flat=True))
        print(f"📋 Tags affected: {tag_names}")
```

---

৯৯.৫ Intermediate (Through) Model-এর সাথে m2m_changed

৯৯.৫.১ 🔗 Through Model-এর সাথে Signal

যখন আপনি একটি Intermediate (Through) Model ব্যবহার করেন, তখন m2m_changed Signal এখনও কাজ করে। কিন্তু Signal-এর sender প্যারামিটারে Through Model দিতে হবে।

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField('Tag', through='PostTag')

class Tag(models.Model):
    name = models.CharField(max_length=50)

class PostTag(models.Model):
    """📋 Intermediate model for Post-Tag relationship."""
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    tag = models.ForeignKey(Tag, on_delete=models.CASCADE)
    added_at = models.DateTimeField(auto_now_add=True)
    is_featured = models.BooleanField(default=False)
    
    class Meta:
        unique_together = [['post', 'tag']]

# signals.py
@receiver(m2m_changed, sender=PostTag)  # ✅ Through Model
def post_tag_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    📌 m2m_changed signal handler for PostTag through model.
    """
    if action == 'post_add':
        # 🆕 সম্পর্ক যোগ হলে Through Model-এ অতিরিক্ত ডেটা সেট করতে পারি
        # pk_set হলো Tag PK গুলো
        for tag_id in pk_set:
            PostTag.objects.filter(post=instance, tag_id=tag_id).update(
                is_featured=True  # উদাহরণ: ফিচার্ড ট্যাগ হিসেবে চিহ্নিত
            )
        print(f"✅ Through model updated for post '{instance.title}'")
```

গুরুত্বপূর্ণ: Through Model ব্যবহার করলে, instance হচ্ছে Post (যদি ফরওয়ার্ড দিক থেকে হয়) এবং pk_set হচ্ছে Tag PK গুলো।

---

৯৯.৬ m2m_changed Signal-এর Execution Order

৯৯.৬.১ 🔄 Complete Execution Flow

যখন post.tags.add(tag1, tag2) কল করা হয়, তখন নিচের ক্রমে ঘটনা ঘটে:

```
1. pre_add Signal ট্রিগার হয় (pk_set = {tag1.id, tag2.id})
   ↓
2. সম্পর্ক তৈরি হয় (Through Model-এ রেকর্ড যোগ হয়)
   ↓
3. post_add Signal ট্রিগার হয় (pk_set = {tag1.id, tag2.id})
```

---

৯৯.৬.২ 📝 Multiple Operations-এর Order

```python
post.tags.add(tag1, tag2)
post.tags.remove(tag1)
post.tags.clear()

# Signal Order:
# 1. pre_add (tag1, tag2)
# 2. post_add (tag1, tag2)
# 3. pre_remove (tag1)
# 4. post_remove (tag1)
# 5. pre_clear
# 6. post_clear
```

---

৯৯.৭ m2m_changed Signal-এর সাধারণ ভুল ও সমাধান

❌ ভুল 🧐 কারণ ✅ সমাধান
Sender-এ ভুল Model ব্যবহার sender=Post ব্যবহার করা sender=Post.tags.through ব্যবহার করুন
pk_set-এ None pk_set খালি থাকলে if pk_set is not None: চেক করুন
Reverse direction ভুলে যাওয়া রিভার্স দিকের পরিবর্তন ট্র্যাক না করা if reverse: চেক করুন
Signal-এ ভারী কাজ পারফরম্যান্স ইমপ্যাক্ট Celery ব্যবহার করুন
Infinite Loop Signal-এর ভিতরে আবার add/remove শর্ত যোগ করে এড়ান
Transaction-এ Signal রোলব্যাক হলে Signal চলে on_commit ব্যবহার করুন

---

৯৯.৭.১ 🔄 Infinite Loop সমাধান

```python
@receiver(m2m_changed, sender=Post.tags.through)
def tags_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    🔄 Handle tag changes without infinite loop.
    """
    if action == 'post_add':
        # ✅ একটি ফ্ল্যাগ ব্যবহার করে Infinite Loop এড়ানো
        if getattr(instance, '_updating_tags', False):
            return
        
        # ⚠️ Flag সেট করে আবার add করি (যদি প্রয়োজন হয়)
        instance._updating_tags = True
        try:
            # অতিরিক্ত কাজ (যেমন অন্য ট্যাগ যোগ)
            # instance.tags.add(extra_tag)  # 🔄 এটি আবার Signal ট্রিগার করবে
            pass
        finally:
            instance._updating_tags = False
```

---

৯৯.৭.२ ⚡ ভারী কাজের সমাধান (Celery ব্যবহার)

```python
# tasks.py
from celery import shared_task

@shared_task
def process_tag_change(post_id, tag_ids, action):
    """📧 Process tag change asynchronously."""
    post = Post.objects.get(id=post_id)
    tags = Tag.objects.filter(id__in=tag_ids)
    # ভারী কাজ (ইমেইল, নোটিফিকেশন, ইত্যাদি)
    send_notification(post, tags, action)

# signals.py
@receiver(m2m_changed, sender=Post.tags.through)
def tags_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """📌 Handle tag changes asynchronously."""
    if action == 'post_add' and pk_set:
        process_tag_change.delay(instance.id, list(pk_set), 'add')
    elif action == 'post_remove' and pk_set:
        process_tag_change.delay(instance.id, list(pk_set), 'remove')
```

---

৯৯.৮ Skillion প্রজেক্টে m2m_changed Signal-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে m2m_changed Signal-এর ব্যবহার:

```python
# courses/models.py
from django.db import models
from common.models import TimeStampedModel

class Category(models.Model):
    """📂 Category model."""
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Course(TimeStampedModel):
    """📚 Course model."""
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    categories = models.ManyToManyField(Category, blank=True)
    students_count = models.IntegerField(default=0)
    is_published = models.BooleanField(default=False)
    
    def __str__(self):
        return self.title

class Student(models.Model):
    """👤 Student model."""
    user = models.OneToOneField('auth.User', on_delete=models.CASCADE)
    enrolled_courses = models.ManyToManyField(Course, through='Enrollment')
    interests = models.ManyToManyField(Category, blank=True)
    
    def __str__(self):
        return self.user.username

class Enrollment(TimeStampedModel):
    """📋 Enrollment model (Through model)."""
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    status = models.CharField(max_length=20, default='pending')
    progress = models.IntegerField(default=0)
    enrolled_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        unique_together = [['course', 'student']]

class CategoryChangeLog(models.Model):
    """📜 Log of category changes on courses."""
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    action = models.CharField(max_length=20)
    category_names = models.JSONField(default=list)
    timestamp = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"{self.course.title} - {self.action}"

# signals.py
from django.db.models.signals import m2m_changed, post_save
from django.dispatch import receiver
from .models import Course, Category, Student, Enrollment, CategoryChangeLog

# 🔔 1. Course: categories পরিবর্তিত হলে লগ তৈরি
@receiver(m2m_changed, sender=Course.categories.through)
def course_categories_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    📌 m2m_changed signal handler for Course.categories.
    📜 Logs category changes on courses.
    """
    if reverse:
        return
    
    if action == 'post_add':
        # ✅ ক্যাটাগরি যোগ করার পরে
        category_names = list(Category.objects.filter(pk__in=pk_set).values_list('name', flat=True))
        CategoryChangeLog.objects.create(
            course=instance,
            action='add',
            category_names=category_names
        )
        print(f"📜 Categories added to course '{instance.title}': {category_names}")
        
        # 📧 স্টুডেন্টদের নোটিফিকেশন (ঐচ্ছিক)
        # notify_students(instance, category_names, 'add')
    
    elif action == 'post_remove':
        # ✅ ক্যাটাগরি অপসারণের পরে
        category_names = list(Category.objects.filter(pk__in=pk_set).values_list('name', flat=True))
        CategoryChangeLog.objects.create(
            course=instance,
            action='remove',
            category_names=category_names
        )
        print(f"📜 Categories removed from course '{instance.title}': {category_names}")

# 🔔 2. Student: interests পরিবর্তিত হলে কোর্স রেকমেন্ডেশন আপডেট
@receiver(m2m_changed, sender=Student.interests.through)
def student_interests_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    📌 m2m_changed signal handler for Student.interests.
    🎯 Updates course recommendations when interests change.
    """
    if reverse:
        return
    
    if action == 'post_add':
        # ✅ নতুন ইন্টারেস্ট যোগ হলে সম্পর্কিত কোর্স রেকমেন্ড
        category_ids = pk_set
        print(f"🎯 Student '{instance.user.username}' added interests: {category_ids}")
        
        # 🔄 রেকমেন্ডেশন সিস্টেম আপডেট (ঐচ্ছিক)
        # update_recommendations(instance, category_ids)
    
    elif action == 'post_remove':
        # ✅ ইন্টারেস্ট অপসারণ হলে রেকমেন্ডেশন আপডেট
        print(f"🎯 Student '{instance.user.username}' removed interests")

# 🔔 3. Student: enrolled_courses পরিবর্তিত হলে (Through Model-এর মাধ্যমে)
@receiver(m2m_changed, sender=Enrollment)
def student_enrollment_changed_handler(sender, instance, action, reverse, model, pk_set, **kwargs):
    """
    📌 m2m_changed signal handler for Enrollment through model.
    📊 Updates course students_count when enrollment changes.
    """
    if action == 'post_add':
        # ✅ নতুন এনরোলমেন্ট হলে কোর্সের students_count আপডেট
        # instance হলো Student (যদি ফরওয়ার্ড দিক থেকে হয়)
        # pk_set হলো Course PK গুলো
        for course_id in pk_set:
            course = Course.objects.get(id=course_id)
            active_count = Enrollment.objects.filter(
                course=course,
                status='active'
            ).count()
            course.students_count = active_count
            course.save(update_fields=['students_count'])
            print(f"📊 Course '{course.title}' students_count updated: {active_count}")
    
    elif action == 'post_remove':
        # ✅ এনরোলমেন্ট অপসারণ হলে কোর্সের students_count আপডেট
        for course_id in pk_set:
            course = Course.objects.get(id=course_id)
            active_count = Enrollment.objects.filter(
                course=course,
                status='active'
            ).count()
            course.students_count = active_count
            course.save(update_fields=['students_count'])
            print(f"📊 Course '{course.title}' students_count updated: {active_count}")

# 🔔 4. Enrollment: post_save - স্ট্যাটাস পরিবর্তনে নোটিফিকেশন
@receiver(post_save, sender=Enrollment)
def enrollment_post_save_handler(sender, instance, created, **kwargs):
    """
    📌 post_save signal handler for Enrollment.
    📧 Sends notification when enrollment status changes.
    """
    if created:
        print(f"📧 New enrollment: {instance.student.user.username} - {instance.course.title}")
    else:
        if instance.status == 'active':
            print(f"📧 Enrollment activated: {instance.student.user.username} - {instance.course.title}")
        elif instance.status == 'completed':
            print(f"📧 Course completed: {instance.student.user.username} - {instance.course.title}")
            # 🎓 সার্টিফিকেট তৈরি (ঐচ্ছিক)
            # create_certificate(instance)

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

• 🎯 m2m_changed Signal ManyToManyField-এর পরিবর্তনের সময় ট্রিগার হয়
• 🏷️ ছয়টি Action আছে: pre_add, post_add, pre_remove, post_remove, pre_clear, post_clear
• 📨 sender=Model.m2m_field.through ব্যবহার করে Signal রেজিস্টার করতে হয়
• 📋 প্যারামিটার: sender, instance, action, reverse, model, pk_set
• 🔄 reverse=True হলে রিভার্স দিক থেকে পরিবর্তন (যেমন Tag থেকে Post)
• 📊 pre_* Action-এ পরিবর্তন বাতিল করা যায় না (শুধু নোটিফিকেশন)
• 📜 post_* Action-এ লগ তৈরি, নোটিফিকেশন, কাউন্ট আপডেট করা যায়
• 🔗 Through Model ব্যবহার করলেও Signal কাজ করে (sender=ThroughModel)
• ⚡ ভারী কাজের জন্য Celery ব্যবহার করতে হবে
• 📊 Skillion-এ Signals ব্যবহার: ক্যাটাগরি লগ, ইন্টারেস্ট রেকমেন্ডেশন, এনরোলমেন্ট কাউন্ট

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ Sender-এ ভুল Model ব্যবহার – sender=Post ব্যবহার করা। ✅ সমাধান: sender=Post.tags.through ব্যবহার করুন।

२. ❌ reverse direction ভুলে যাওয়া – রিভার্স দিকের পরিবর্তন ট্র্যাক না করা। ✅ সমাধান: if reverse: চেক করুন।

३. ❌ pk_set-এ None চেক না করা – pk_set None হলে ত্রুটি। ✅ সমাধান: if pk_set is not None: চেক করুন।

४. ❌ Signal-এ ভারী কাজ – পারফরম্যান্স ইমপ্যাক্ট। ✅ সমাধান: Celery ব্যবহার করুন।

५. ❌ Infinite Loop – Signal-এর ভিতরে আবার add/remove। ✅ সমাধান: ফ্ল্যাগ ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 🔗 সঠিক Sender ব্যবহার করুন:

```python
@receiver(m2m_changed, sender=MyModel.my_m2m_field.through)
```

२. 🔄 reverse direction চেক করুন:

```python
if reverse:
    return  # শুধু ফরওয়ার্ড দিক প্রসেস করি
```

३. 🔑 pk_set-এ None চেক করুন:

```python
if pk_set is not None and action not in ['pre_clear', 'post_clear']:
    # প্রসেস
```

४. ⚡ ভারী কাজ Celery-তে করুন:

```python
process_m2m_change.delay(instance.id, list(pk_set), action)
```

───────────

🏋️ ব্যায়াম (Exercises)

১. 🔔 m2m_changed Signal তৈরি করুন যা Post-এ Tag যোগ/অপসারণ লগ করে।

```python
@receiver(m2m_changed, sender=Post.tags.through)
def log_tag_changes(sender, instance, action, reverse, model, pk_set, **kwargs):
    if action == 'post_add':
        TagLog.objects.create(post=instance, action='add')
```

২. 🔄 reverse direction চেক করে রিভার্স দিকের পরিবর্তন ট্র্যাক করুন।

```python
if reverse:
    print(f"Reverse change: Tag {instance.name}")
```

৩. 🔗 Through Model ব্যবহার করে m2m_changed Signal তৈরি করুন।

```python
@receiver(m2m_changed, sender=Enrollment)
def enrollment_changed(sender, instance, action, reverse, model, pk_set, **kwargs):
    pass
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📚 বুক অ্যান্ড অথর ম্যানেজমেন্ট

```python
# models.py
class Book(models.Model):
    title = models.CharField(max_length=200)
    authors = models.ManyToManyField('Author')

class Author(models.Model):
    name = models.CharField(max_length=100)

class AuthorBookLog(models.Model):
    book = models.ForeignKey(Book, on_delete=models.CASCADE)
    author = models.ForeignKey(Author, on_delete=models.CASCADE)
    action = models.CharField(max_length=20)
    timestamp = models.DateTimeField(auto_now_add=True)

# signals.py
@receiver(m2m_changed, sender=Book.authors.through)
def book_author_changed(sender, instance, action, reverse, model, pk_set, **kwargs):
    if action == 'post_add':
        for author_id in pk_set:
            AuthorBookLog.objects.create(
                book=instance,
                author_id=author_id,
                action='add'
            )
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔔 m2m_changed Signal-এ sender কীভাবে ব্যবহার করবেন?

উত্তর: sender=Model.m2m_field.through ব্যবহার করতে হবে। যেমন: sender=Post.tags.through

---

প্রশ্ন ২: 🏷️ m2m_changed Signal-এর Action গুলো কী কী?

উত্তর: pre_add, post_add, pre_remove, post_remove, pre_clear, post_clear – মোট ৬টি Action।

---

প্রশ্ন ৩: 🔄 reverse প্যারামিটার কী করে?

উত্তর: reverse=True হলে রিভার্স দিক থেকে পরিবর্তন হয়েছে (যেমন Tag থেকে Post যোগ)। reverse=False হলে ফরওয়ার্ড দিক থেকে (Post থেকে Tag যোগ)।

---

প্রশ্ন ৪: 🔗 Through Model-এর সাথে m2m_changed কীভাবে কাজ করে?

উত্তর: sender=ThroughModel ব্যবহার করতে হয়। যেমন: sender=Enrollment (যদি Enrollment Through Model হয়)।

---

প্রশ্ন ৫: ⚡ m2m_changed Signal-এ ভারী কাজ করলে কী হবে?

উত্তর: পারফরম্যান্স ইমপ্যাক্ট হবে। সমাধান: Celery ব্যবহার করে অ্যাসিঙ্ক্রোনাসভাবে কাজ করুন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০০-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই