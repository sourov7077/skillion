━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৮: Signals (pre_delete, post_delete)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা pre_save এবং post_save Signals সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django-র আরও দুটি অত্যন্ত গুরুত্বপূর্ণ Signal—pre_delete এবং post_delete—সম্পর্কে জানবো। এই Signals গুলো মডেল ডিলিট হওয়ার আগে ও পরে কাজ করে, যা ডেটা ক্লিনআপ, ক্যাসকেডিং ডিলিট, অডিট ট্রেইল, এবং ব্যাকআপের মতো কাজে অপরিহার্য। এই অধ্যায়ে আমরা pre_delete এবং post_delete Signals-এর প্রতিটি দিক, প্রতিটি কনসেপ্ট, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 pre_delete Signal কী এবং কেন এটি অপরিহার্য
• 🎯 post_delete Signal কী এবং কেন এটি অপরিহার্য
• 🔔 pre_delete Signal-এর সম্পূর্ণ বিশ্লেষণ
• 🔔 post_delete Signal-এর সম্পূর্ণ বিশ্লেষণ
• 📋 Signal Receiver ফাংশন তৈরি ও রেজিস্টার
• ⚙️ Signal-এর প্যারামিটার (sender, instance, **kwargs)
• 🏗️ Signal সংযোগ করার পদ্ধতি (decorator ও manual)
• 🔄 Signal-এর Execution Order (pre_delete → ডিলিট → post_delete)
• 🗑️ Cascading Delete এবং Signals
• ⚠️ Signal-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Delete Signals-এর ব্যবহারিক প্রয়োগ

───────────

৯৮.১ Delete Signals-এর পরিচয়

৯৮.১.১ 🔍 pre_delete এবং post_delete Signals কী?

pre_delete Signal টি একটি মডেল ডিলিট হওয়ার আগে ট্রিগার হয়। এটি model.delete() মেথড কলের ঠিক আগে চালানো হয়। post_delete Signal টি ডিলিট হওয়ার পরে ট্রিগার হয়। এই Signals ব্যবহার করে আপনি ডিলিট হওয়ার আগে ডেটা ব্যাকআপ নিতে, সম্পর্কিত ফাইল ডিলিট করতে, অথবা ডিলিট হওয়ার পরে অডিট লগ তৈরি করতে পারেন।

সহজ ভাষায়:

· pre_delete → "মুছে ফেলার আগে কিছু করো" (যেমন ব্যাকআপ নাও)
· post_delete → "মুছে ফেলার পরে কিছু করো" (যেমন লগ করো)

---

৯৮.১.২ 🎯 Delete Signals কেন ব্যবহার করবেন?

Delete Signals-এর ব্যবহার অপরিসীম, কারণ:

১. 💾 ব্যাকআপ – ডিলিট হওয়ার আগে ডেটা ব্যাকআপ নিতে।
२. 🗑️ সম্পর্কিত ফাইল ডিলিট – মডেলের সাথে সংযুক্ত ফাইল (ImageField, FileField) ডিলিট করতে।
३. 📊 অডিট ট্রেইল – কে, কখন, কী ডিলিট করেছে তা লগ করতে।
४. 🔄 কাস্টম ক্লিনআপ – ডিলিটের আগে বা পরে কাস্টম ক্লিনআপ কাজ করতে।
५. 📧 নোটিফিকেশন – ডিলিট হলে প্রশাসককে জানাতে।
६. 🔗 সম্পর্কিত ডেটা পরিষ্কার – ক্যাসকেডিং ডিলিটের আগে সম্পর্কিত ডেটা পরিষ্কার করতে।

---

৯৮.১.৩ 📊 Delete Signals-এর টাইমলাইন

যখন model.delete() কল করা হয়, তখন নিচের ক্রমে ঘটনা ঘটে:

```
1. pre_delete Signal ট্রিগার হয়
   ↓
2. ডেটাবেস থেকে রেকর্ড ডিলিট হয়
   ↓
3. post_delete Signal ট্রিগার হয়
```

গুরুত্বপূর্ণ:

· pre_delete-এ আপনি instance-এর ডেটা অ্যাক্সেস করতে পারেন (এখনো ডিলিট হয়নি)
· post_delete-এ instance-এর ডেটা আর ডেটাবেসে থাকে না (শুধু মেমোরিতে)
· post_delete-এ instance.pk এখনো পাওয়া যায় (আইডি টি এখনো জানা যায়)

---

৯৮.২ pre_delete Signal

৯৮.২.১ 🔔 pre_delete Signal-এর সিনট্যাক্স

```python
from django.db.models.signals import pre_delete
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(pre_delete, sender=MyModel)
def my_pre_delete_handler(sender, instance, **kwargs):
    """
    📌 pre_delete signal handler for MyModel.
    🔔 This runs before the model is deleted.
    """
    # আপনার কোড এখানে
    pass
```

---

৯৮.২.২ 📋 pre_delete Signal-এর প্যারামিটার

প্যারামিটার টাইপ বর্ণনা
sender Model ক্লাস কোন মডেলের জন্য Signal ট্রিগার হয়েছে
instance Model instance যে মডেল ইনস্ট্যান্সটি ডিলিট হতে চলেছে
kwargs dict অতিরিক্ত আর্গুমেন্ট (যেমন using)
using str ডেটাবেসের নাম

---

৯৮.২.৩ 📝 pre_delete Signal-এর উদাহরণ

```python
# models.py
from django.db import models
import os

class Document(models.Model):
    """📄 Document model with file upload."""
    title = models.CharField(max_length=200)
    file = models.FileField(upload_to='documents/')
    uploaded_at = models.DateTimeField(auto_now_add=True)
    description = models.TextField(blank=True)
    
    def __str__(self):
        return self.title

class DeletedDocumentLog(models.Model):
    """📜 Log of deleted documents."""
    document_title = models.CharField(max_length=200)
    file_path = models.CharField(max_length=500)
    deleted_at = models.DateTimeField(auto_now_add=True)
    deleted_by = models.CharField(max_length=150, blank=True)
    
    def __str__(self):
        return f"{self.document_title} - {self.deleted_at}"

# signals.py
from django.db.models.signals import pre_delete, post_delete
from django.dispatch import receiver
import os
from .models import Document, DeletedDocumentLog

@receiver(pre_delete, sender=Document)
def document_pre_delete_handler(sender, instance, **kwargs):
    """
    📌 pre_delete signal handler for Document model.
    💾 Backup document info and delete physical file.
    """
    # 1️⃣ ডকুমেন্টের তথ্য ব্যাকআপ করি
    print(f"🗑️ Pre-delete: {instance.title}")
    
    # 2️⃣ ফিজিক্যাল ফাইল ডিলিট করি (যদি থাকে)
    if instance.file:
        file_path = instance.file.path
        if os.path.isfile(file_path):
            try:
                os.remove(file_path)  # 🗑️ ফাইল ডিলিট
                print(f"✅ File deleted: {file_path}")
            except Exception as e:
                print(f"❌ Error deleting file: {e}")
    
    # 3️⃣ ডিলিট লগ তৈরি করি (পরে post_delete-এ সেভ করব)
    instance._deletion_log = {
        'title': instance.title,
        'file_path': instance.file.path if instance.file else '',
        'deleted_by': 'system',  # বাস্তবে request.user থেকে নিতে হবে
    }

@receiver(post_delete, sender=Document)
def document_post_delete_handler(sender, instance, **kwargs):
    """
    📌 post_delete signal handler for Document model.
    📜 Log the deletion to DeletedDocumentLog.
    """
    # 1️⃣ ডিলিট লগ তৈরি করি
    if hasattr(instance, '_deletion_log'):
        DeletedDocumentLog.objects.create(
            document_title=instance._deletion_log['title'],
            file_path=instance._deletion_log['file_path'],
            deleted_by=instance._deletion_log['deleted_by']
        )
        print(f"📜 Deletion logged: {instance._deletion_log['title']}")
    
    # 2️⃣ ক্লিনআপ (ঐচ্ছিক)
    print(f"✅ Post-delete cleanup complete for {instance.pk}")

# apps.py
from django.apps import AppConfig

class DocumentsConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'documents'
    
    def ready(self):
        # ✅ Signal রেজিস্টার
        import documents.signals
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-3: from django.db.models.signals import pre_delete
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_delete Signal ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে:

· django.db.models.signals থেকে pre_delete ইম্পোর্ট করে
· pre_delete Signal ব্যবহারের সুযোগ দেয়

───────────
📝 Line 1-3-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: from – 🔤 মডিউল থেকে ইম্পোর্ট করার কীওয়ার্ড
Word 2: django.db.models.signals – 📦 Django-র signals মডিউল
Word 3: import – 🔤 ইম্পোর্ট কীওয়ার্ড
Word 4: pre_delete – 🔔 pre_delete Signal

───────────────────────────────────────────────────────────────────────

📌 Line 4: from django.dispatch import receiver
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: receiver ডেকোরেটর ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 5: import os
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ফাইল অপারেশনের জন্য os মডিউল ইম্পোর্ট করা।

───────────────────────────────────────────────────────────────────────

📌 Line 6-7: from .models import Document, DeletedDocumentLog
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: মডেলগুলো ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 9-10: @receiver(pre_delete, sender=Document)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Document মডেলের জন্য pre_delete Signal রিসিভার রেজিস্টার করা।

───────────

📌 Line 11: def document_pre_delete_handler(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal হ্যান্ডলার ফাংশন ডিফাইন করা।

⚙️ এই লাইন কী করে:

· sender – কোন মডেল থেকে Signal এসেছে
· instance – যে মডেল ইনস্ট্যান্সটি ডিলিট হতে চলেছে
· **kwargs – অতিরিক্ত প্যারামিটার

───────────
📝 Line 11-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: document_pre_delete_handler – 📛 ফাংশনের নাম
Word 3: (sender – 📤 সেন্ডার প্যারামিটার
Word 4: , instance – 📋 ইনস্ট্যান্স প্যারামিটার
**Word 5: , kwargs) – ⚙️ অতিরিক্ত প্যারামিটার

───────────────────────────────────────────────────────────────────────

📌 Line 14-15: ডকস্ট্রিং
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal হ্যান্ডলারের উদ্দেশ্য ডকুমেন্ট করা।

───────────────────────────────────────────────────────────────────────

📌 Line 17: print(f"🗑️ Pre-delete: {instance.title}")
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডিবাগিং-এর জন্য লগে লেখা।

───────────────────────────────────────────────────────────────────────

📌 Line 20-28: if instance.file: file_path = instance.file.path ... os.remove(file_path)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডিলিট হওয়ার আগে ফিজিক্যাল ফাইল ডিলিট করা।

⚙️ এই লাইন কী করে:

· চেক করে instance.file আছে কিনা
· instance.file.path থেকে ফাইলের পাথ পায়
· os.path.isfile(file_path) – ফাইল আছে কিনা চেক
· os.remove(file_path) – ফাইল ডিলিট

⚠️ এই লাইন না থাকলে: ফাইল ডেটাবেস থেকে ডিলিট হতো কিন্তু ফিজিক্যাল ফাইল থেকে যেত (orphan files)।

───────────
📝 Line 20-28-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: if instance.file: – 🔍 চেক: ফাইল আছে কিনা
Word 2: file_path = instance.file.path – 📂 ফাইলের পাথ
Word 3: os.path.isfile(file_path) – 🔍 চেক: ফাইল সত্যিই আছে কিনা
Word 4: os.remove(file_path) – 🗑️ ফাইল ডিলিট

───────────────────────────────────────────────────────────────────────

📌 Line 31-35: instance._deletion_log = { ... }
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডিলিট লগ ডেটা instance-এ সংরক্ষণ করা (post_delete-এর জন্য)।

⚙️ এই লাইন কী করে:

· instance._deletion_log – instance-এ একটি অ্যাট্রিবিউট তৈরি করে
· ডিলিট তথ্য ডিকশনারি আকারে সংরক্ষণ করে
· post_delete Signal-এ ব্যবহারের জন্য

⚠️ এই লাইন না থাকলে: post_delete-এ ডিলিট তথ্য পাওয়া যেত না।

───────────
📝 Line 31-35-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: instance._deletion_log – 📋 instance-এ লগ স্টোর
Word 2: = { – 🔗 ডিকশনারি শুরু
Word 3: 'title': instance.title – 📛 শিরোনাম
Word 4: 'file_path': instance.file.path – 📂 ফাইলের পাথ
Word 5: 'deleted_by': 'system' – 👤 কে ডিলিট করেছে

───────────────────────────────────────────────────────────────────────

📌 Line 38-39: @receiver(post_delete, sender=Document)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Document মডেলের জন্য post_delete Signal রিসিভার রেজিস্টার করা।

───────────

📌 Line 40: def document_post_delete_handler(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: post_delete Signal হ্যান্ডলার ফাংশন ডিফাইন করা।

───────────────────────────────────────────────────────────────────────

📌 Line 43-44: if hasattr(instance, '_deletion_log'):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_delete-এ লগ তৈরি করা হয়েছে কিনা চেক করা।

⚙️ এই লাইন কী করে:

· hasattr() – instance-এ _deletion_log অ্যাট্রিবিউট আছে কিনা চেক
· থাকলে লগ তৈরি করে

───────────

📌 Line 45-48: DeletedDocumentLog.objects.create(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: DeletedDocumentLog মডেলে ডিলিট লগ সংরক্ষণ করা।

⚙️ এই লাইন কী করে:

· DeletedDocumentLog.objects.create() – নতুন লগ রেকর্ড তৈরি
· ডিলিট হওয়া ডকুমেন্টের তথ্য সংরক্ষণ

───────────
📝 Line 45-48-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: DeletedDocumentLog.objects.create – 📜 লগ তৈরি
Word 2: document_title=instance._deletion_log['title'] – 📛 শিরোনাম
Word 3: file_path=instance._deletion_log['file_path'] – 📂 ফাইলের পাথ
Word 4: deleted_by=instance._deletion_log['deleted_by'] – 👤 কে ডিলিট করেছে

───────────────────────────────────────────────────────────────────────

📌 Line 52: print(f"✅ Post-delete cleanup complete for {instance.pk}")
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডিবাগিং-এর জন্য লগে লেখা।

───────────────────────────────────────────────────────────────────────

📌 Line 55-63: class DocumentsConfig(AppConfig): def ready(self): import documents.signals
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: অ্যাপ রেডি হলে Signal রেজিস্টার করা।

───────────

৯৮.৩ post_delete Signal

৯৮.৩.১ 🔔 post_delete Signal-এর সিনট্যাক্স

```python
from django.db.models.signals import post_delete
from django.dispatch import receiver
from myapp.models import MyModel

@receiver(post_delete, sender=MyModel)
def my_post_delete_handler(sender, instance, **kwargs):
    """
    📌 post_delete signal handler for MyModel.
    🔔 This runs after the model is deleted.
    """
    # আপনার কোড এখানে
    pass
```

---

৯৮.৩.২ 📋 post_delete Signal-এর প্যারামিটার

প্যারামিটার টাইপ বর্ণনা
sender Model ক্লাস কোন মডেলের জন্য Signal ট্রিগার হয়েছে
instance Model instance যে মডেল ইনস্ট্যান্সটি ডিলিট হয়েছে (শুধু মেমোরিতে)
kwargs dict অতিরিক্ত আর্গুমেন্ট
using str ডেটাবেসের নাম

গুরুত্বপূর্ণ: post_delete-এ instance ডেটাবেসে আর নেই, শুধু মেমোরিতে আছে। কিন্তু instance.pk এখনো পাওয়া যায়।

---

৯৮.৩.৩ 📝 post_delete Signal-এর উদাহরণ

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class UserActivityLog(models.Model):
    """📜 Log of user activities."""
    user = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    action = models.CharField(max_length=100)
    details = models.JSONField(default=dict)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"{self.user} - {self.action}"

class UserProfile(models.Model):
    """👤 User profile model."""
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    location = models.CharField(max_length=100, blank=True)
    profile_picture = models.ImageField(upload_to='profiles/', blank=True)
    
    def __str__(self):
        return f"{self.user.username}'s Profile"

# signals.py
from django.db.models.signals import pre_delete, post_delete
from django.dispatch import receiver
from django.contrib.auth.models import User
from .models import UserActivityLog, UserProfile
import os

@receiver(pre_delete, sender=UserProfile)
def user_profile_pre_delete_handler(sender, instance, **kwargs):
    """
    📌 pre_delete signal handler for UserProfile.
    🗑️ Delete profile picture file before deleting the profile.
    """
    # 🖼️ প্রোফাইল পিকচার ফাইল ডিলিট
    if instance.profile_picture:
        file_path = instance.profile_picture.path
        if os.path.isfile(file_path):
            os.remove(file_path)
            print(f"🗑️ Profile picture deleted: {file_path}")

@receiver(post_delete, sender=User)
def user_post_delete_handler(sender, instance, **kwargs):
    """
    📌 post_delete signal handler for User.
    📜 Log user deletion and clean up related data.
    """
    # 1️⃣ ইউজার ডিলিট লগ তৈরি
    UserActivityLog.objects.create(
        user=None,  # ইউজার ডিলিট হয়েছে, তাই None
        action='USER_DELETED',
        details={
            'username': instance.username,
            'email': instance.email,
            'user_id': instance.id,
        }
    )
    print(f"📜 User deletion logged: {instance.username}")
    
    # 2️⃣ সম্পর্কিত ডেটা ক্লিনআপ (ঐচ্ছিক)
    # instance-এ সংরক্ষিত ডেটা ব্যবহার করে
    print(f"🧹 Cleanup complete for user {instance.username}")

@receiver(pre_delete, sender=User)
def user_pre_delete_handler(sender, instance, **kwargs):
    """
    📌 pre_delete signal handler for User.
    💾 Backup user data before deletion.
    """
    # 1️⃣ ইউজার ডেটা ব্যাকআপ
    print(f"💾 Backing up user data for: {instance.username}")
    
    # 2️⃣ instance-এ ব্যাকআপ ডেটা সংরক্ষণ (post_delete-এর জন্য)
    instance._backup_data = {
        'username': instance.username,
        'email': instance.email,
        'date_joined': str(instance.date_joined),
        'last_login': str(instance.last_login) if instance.last_login else None,
    }

# apps.py
from django.apps import AppConfig

class UsersConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'users'
    
    def ready(self):
        # ✅ Signal রেজিস্টার
        import users.signals
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 10-11: class UserActivityLog(models.Model):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ইউজার অ্যাক্টিভিটি লগ মডেল তৈরি করা।

⚙️ এই লাইন কী করে:

· UserActivityLog মডেল ডিফাইন করে
· user – ForeignKey (SET_NULL – ইউজার ডিলিট হলে NULL হয়)
· action – কী অ্যাকশন হয়েছে
· details – JSON ফিল্ডে বিস্তারিত
· created_at – কখন তৈরি হয়েছে

⚠️ এই লাইন না থাকলে: অ্যাক্টিভিটি লগ সংরক্ষণ করা যেত না।

───────────────────────────────────────────────────────────────────────

📌 Line 21-27: class UserProfile(models.Model):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ইউজার প্রোফাইল মডেল তৈরি করা।

⚙️ এই লাইন কী করে:

· user – OneToOneField (CASCADE – ইউজার ডিলিট হলে প্রোফাইল ডিলিট)
· bio – বায়ো
· location – অবস্থান
· profile_picture – প্রোফাইল পিকচার ফাইল

───────────────────────────────────────────────────────────────────────

📌 Line 31-32: @receiver(pre_delete, sender=UserProfile)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: UserProfile মডেলের জন্য pre_delete Signal রিসিভার।

───────────────────────────────────────────────────────────────────────

📌 Line 33: def user_profile_pre_delete_handler(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_delete Signal হ্যান্ডলার ফাংশন।

───────────

📌 Line 37-41: if instance.profile_picture: ... os.remove(file_path)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: প্রোফাইল ডিলিট হওয়ার আগে পিকচার ফাইল ডিলিট করা।

⚙️ এই লাইন কী করে:

· চেক করে profile_picture আছে কিনা
· ফাইল পাথ পায়
· ফাইল থাকলে ডিলিট করে

⚠️ এই লাইন না থাকলে: ফাইল orphan থেকে যেত।

───────────

📌 Line 44-45: @receiver(post_delete, sender=User)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: User মডেলের জন্য post_delete Signal রিসিভার।

───────────

📌 Line 46: def user_post_delete_handler(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: post_delete Signal হ্যান্ডলার ফাংশন।

───────────

📌 Line 50-56: UserActivityLog.objects.create(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ইউজার ডিলিট হলে অ্যাক্টিভিটি লগ তৈরি করা।

⚙️ এই লাইন কী করে:

· UserActivityLog.objects.create() – নতুন লগ তৈরি
· user=None – ইউজার ডিলিট হয়েছে, তাই None
· action='USER_DELETED' – অ্যাকশনের নাম
· details – বিস্তারিত তথ্য (username, email, user_id)

⚠️ এই লাইন না থাকলে: ডিলিটের কোনো লগ থাকত না।

───────────
📝 Line 50-56-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: UserActivityLog.objects.create – 📜 লগ তৈরি
Word 2: user=None – 👤 ইউজার ডিলিট হয়েছে
Word 3: action='USER_DELETED' – 📋 অ্যাকশন
Word 4: details={...} – 📊 বিস্তারিত
Word 5: 'username': instance.username – 📛 ইউজারনেম
Word 6: 'email': instance.email – 📧 ইমেইল
Word 7: 'user_id': instance.id – 🆔 ইউজার আইডি

───────────────────────────────────────────────────────────────────────

📌 Line 60-61: @receiver(pre_delete, sender=User)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: User মডেলের জন্য pre_delete Signal রিসিভার (ব্যাকআপের জন্য)।

───────────

📌 Line 65: def user_pre_delete_handler(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: pre_delete Signal হ্যান্ডলার ফাংশন (ব্যাকআপ)।

───────────

📌 Line 68: print(f"💾 Backing up user data for: {instance.username}")
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডিবাগিং-এর জন্য লগে লেখা।

───────────

📌 Line 71-76: instance._backup_data = { ... }
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ইউজার ডেটা ব্যাকআপ instance-এ সংরক্ষণ করা।

⚙️ এই লাইন কী করে:

· instance._backup_data – instance-এ অ্যাট্রিবিউট তৈরি
· ইউজারের গুরুত্বপূর্ণ ডেটা সংরক্ষণ
· post_delete-এ ব্যবহারের জন্য

───────────

৯৮.৪ Cascading Delete এবং Signals

৯৮.৪.১ 🔗 Cascading Delete কী?

Cascading Delete হলো যখন একটি মডেল ডিলিট হয়, তখন তার সাথে সম্পর্কিত অন্য মডেলগুলিও ডিলিট হয়। উদাহরণস্বরূপ, on_delete=models.CASCADE ব্যবহার করলে প্যারেন্ট ডিলিট হলে চাইল্ডও ডিলিট হয়।

গুরুত্বপূর্ণ: Cascading Delete-এর সময় Signal গুলো কীভাবে কাজ করে?

---

৯৮.৪.২ 📊 Cascading Delete-এ Signal-এর আচরণ

যখন একটি প্যারেন্ট মডেল ডিলিট হয় এবং তার চাইল্ড মডেলগুলো CASCADE-এর মাধ্যমে ডিলিট হয়:

```
1. প্যারেন্টের pre_delete Signal চলে
   ↓
2. প্যারেন্ট ডিলিট হয়
   ↓
3. প্রতিটি চাইল্ডের pre_delete Signal চলে (CASCADE)
   ↓
4. প্রতিটি চাইল্ড ডিলিট হয়
   ↓
5. প্রতিটি চাইল্ডের post_delete Signal চলে
   ↓
6. প্যারেন্টের post_delete Signal চলে
```

অর্ডার:

· চাইল্ডের pre_delete → চাইল্ড ডিলিট → চাইল্ডের post_delete
· তারপর প্যারেন্টের post_delete

---

৯৮.৪.৩ 📝 Cascading Delete-এর উদাহরণ

```python
# models.py
class Category(models.Model):
    """📂 Category model."""
    name = models.CharField(max_length=100)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    """📝 Post model."""
    title = models.CharField(max_length=200)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)  # 🔗 CASCADE
    content = models.TextField()
    
    def __str__(self):
        return self.title

# signals.py
@receiver(pre_delete, sender=Category)
def category_pre_delete_handler(sender, instance, **kwargs):
    """📌 pre_delete for Category."""
    print(f"1️⃣ Category pre_delete: {instance.name}")
    # এখানে চাইল্ড পোস্টগুলো এখনো ডেটাবেসে আছে

@receiver(post_delete, sender=Category)
def category_post_delete_handler(sender, instance, **kwargs):
    """📌 post_delete for Category."""
    print(f"6️⃣ Category post_delete: {instance.name}")
    # এখানে চাইল্ড পোস্টগুলো ডেটাবেসে নেই

@receiver(pre_delete, sender=Post)
def post_pre_delete_handler(sender, instance, **kwargs):
    """📌 pre_delete for Post."""
    print(f"2️⃣ Post pre_delete: {instance.title}")

@receiver(post_delete, sender=Post)
def post_post_delete_handler(sender, instance, **kwargs):
    """📌 post_delete for Post."""
    print(f"5️⃣ Post post_delete: {instance.title}")

# যখন Category ডিলিট হয়:
# Output:
# 1️⃣ Category pre_delete: Technology
# 2️⃣ Post pre_delete: Django Basics
# 5️⃣ Post post_delete: Django Basics
# 2️⃣ Post pre_delete: Python Tips
# 5️⃣ Post post_delete: Python Tips
# 6️⃣ Category post_delete: Technology
```

---

৯৮.৪.৪ ⚠️ Cascading Delete-এ সতর্কতা

1. 🔄 Infinite Loop – Cascading Delete-এ Signal-এর ভিতরে আবার ডিলিট করলে সমস্যা হতে পারে।
2. 🐢 পারফরম্যান্স – অনেক চাইল্ড থাকলে Signal অনেকবার চলে, পারফরম্যান্স ইমপ্যাক্ট হতে পারে।
3. 📊 অর্ডার – Signal-এর অর্ডার সম্পর্কে সচেতন থাকুন।
4. 💾 ব্যাকআপ – Cascading Delete-এর আগে ব্যাকআপ নেওয়া ভালো।

---

৯৮.৫ Delete Signals-এর Execution Order

৯৮.৫.১ 🔄 Complete Execution Flow

```
1. model.delete() কল করা হয়
   ↓
2. pre_delete Signal ট্রিগার হয়
   ↓
3. (Cascading Delete শুরু)
   ↓
4. প্রতিটি চাইল্ডের pre_delete Signal ট্রিগার হয়
   ↓
5. প্রতিটি চাইল্ড ডেটাবেস থেকে ডিলিট হয়
   ↓
6. প্রতিটি চাইল্ডের post_delete Signal ট্রিগার হয়
   ↓
7. (Cascading Delete শেষ)
   ↓
8. প্যারেন্ট ডেটাবেস থেকে ডিলিট হয়
   ↓
9. post_delete Signal ট্রিগার হয়
```

---

৯৮.৫.২ 📝 Execution Order-এর উদাহরণ

```python
@receiver(pre_delete, sender=Post)
def pre_delete_log(sender, instance, **kwargs):
    print(f"🔄 pre_delete: {instance}")

@receiver(post_delete, sender=Post)
def post_delete_log(sender, instance, **kwargs):
    print(f"✅ post_delete: {instance}")

# যখন Post.delete() কল করা হয়:
post = Post.objects.get(id=1)
post.delete()

# Output:
# 🔄 pre_delete: Post object (1)
# ✅ post_delete: Post object (1)
```

---

৯৮.৬ Delete Signals-এর সাধারণ ভুল ও সমাধান

❌ ভুল 🧐 কারণ ✅ সমাধান
pre_delete-এ instance ডেটা পরিবর্তন ডেটা ডিলিট হয়েছে, পরিবর্তন কাজ করে না post_delete ব্যবহার করুন
post_delete-এ instance ডেটাবেস অ্যাক্সেস instance আর ডেটাবেসে নেই pre_delete-এ ডেটা ব্যাকআপ করুন
Signal রেজিস্টার না করা ready()-এ Signal ইম্পোর্ট না করা apps.py-তে import signals করুন
Cascading Delete-এ পারফরম্যান্স অনেক চাইল্ড থাকলে ধীর হয় Bulk delete বা Celery ব্যবহার করুন
ফাইল ডিলিট না করা ফিজিক্যাল ফাইল orphan থেকে যায় pre_delete-এ ফাইল ডিলিট করুন
Transaction-এ Signal রোলব্যাক হলে Signal চলে on_commit ব্যবহার করুন

---

৯৮.৬.১ 📂 ফাইল ডিলিট না করার সমাধান

```python
@receiver(pre_delete, sender=Document)
def delete_file_on_delete(sender, instance, **kwargs):
    """🗑️ Delete physical file when document is deleted."""
    if instance.file:
        # ✅ ফাইল ডিলিট
        storage = instance.file.storage
        if storage.exists(instance.file.name):
            storage.delete(instance.file.name)
```

---

৯৮.৬.২ 🐢 Cascading Delete-এ পারফরম্যান্স সমাধান

```python
@receiver(pre_delete, sender=Category)
def handle_category_delete(sender, instance, **kwargs):
    """🔄 Handle category deletion with performance in mind."""
    # ❌ খারাপ: প্রতিটি পোস্টের জন্য Signal চালানো
    # ✅ ভালো: Bulk অপারেশন
    from django.db import connection
    with connection.cursor() as cursor:
        cursor.execute(
            "UPDATE blog_post SET category_id = NULL WHERE category_id = %s",
            [instance.id]
        )
```

---

৯৮.৬.৩ 🔄 Transaction-এ Signal ব্যবহার

```python
from django.db import transaction

@receiver(post_delete, sender=Post)
def log_deletion(sender, instance, **kwargs):
    """📜 Log deletion after transaction is committed."""
    # ✅ Transaction commit হওয়ার পরে কাজ করে
    transaction.on_commit(
        lambda: UserActivityLog.objects.create(
            action='POST_DELETED',
            details={'post_id': instance.id, 'title': instance.title}
        )
    )
```

---

৯৮.৭ Skillion প্রজেক্টে Delete Signals-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Delete Signals-এর ব্যবহার:

```python
# courses/models.py
from django.db import models
from common.models import TimeStampedModel

class Course(TimeStampedModel):
    """📚 Course model."""
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_published = models.BooleanField(default=False)
    thumbnail = models.ImageField(upload_to='courses/thumbnails/', blank=True)
    
    def __str__(self):
        return self.title

class Lesson(TimeStampedModel):
    """📖 Lesson model."""
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    content = models.TextField()
    video = models.FileField(upload_to='courses/videos/', blank=True)
    order = models.IntegerField()
    
    def __str__(self):
        return f"{self.course.title} - {self.title}"

class Enrollment(TimeStampedModel):
    """📋 Enrollment model."""
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    student = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    status = models.CharField(max_length=20, default='pending')
    
    def __str__(self):
        return f"{self.student.username} - {self.course.title}"

class CourseDeletionLog(models.Model):
    """📜 Log of course deletions."""
    course_title = models.CharField(max_length=200)
    course_id = models.IntegerField()
    deleted_at = models.DateTimeField(auto_now_add=True)
    deleted_by = models.CharField(max_length=150)
    lesson_count = models.IntegerField()
    enrollment_count = models.IntegerField()
    
    def __str__(self):
        return f"{self.course_title} - {self.deleted_at}"

# signals.py
from django.db.models.signals import pre_delete, post_delete
from django.dispatch import receiver
from django.contrib.auth.models import User
from .models import Course, Lesson, Enrollment, CourseDeletionLog
import os

# 🔔 1. Course: pre_delete - সম্পর্কিত ডেটা ব্যাকআপ ও ফাইল ডিলিট
@receiver(pre_delete, sender=Course)
def course_pre_delete_handler(sender, instance, **kwargs):
    """
    📌 pre_delete signal handler for Course.
    💾 Backup course data and delete thumbnail file.
    """
    # 1️⃣ থাম্বনেইল ফাইল ডিলিট
    if instance.thumbnail:
        if os.path.isfile(instance.thumbnail.path):
            os.remove(instance.thumbnail.path)
            print(f"🗑️ Thumbnail deleted: {instance.thumbnail.name}")
    
    # 2️⃣ কোর্সের ডেটা ব্যাকআপ (post_delete-এর জন্য)
    instance._backup_data = {
        'title': instance.title,
        'id': instance.id,
        'lesson_count': Lesson.objects.filter(course=instance).count(),
        'enrollment_count': Enrollment.objects.filter(course=instance).count(),
    }
    
    print(f"💾 Course data backed up: {instance.title}")

# 🔔 2. Course: post_delete - লগ তৈরি
@receiver(post_delete, sender=Course)
def course_post_delete_handler(sender, instance, **kwargs):
    """
    📌 post_delete signal handler for Course.
    📜 Log course deletion to CourseDeletionLog.
    """
    if hasattr(instance, '_backup_data'):
        # ✅ ডিলিট লগ তৈরি
        CourseDeletionLog.objects.create(
            course_title=instance._backup_data['title'],
            course_id=instance._backup_data['id'],
            deleted_by='system',  # বাস্তবে request.user থেকে নিতে হবে
            lesson_count=instance._backup_data['lesson_count'],
            enrollment_count=instance._backup_data['enrollment_count'],
        )
        print(f"📜 Course deletion logged: {instance._backup_data['title']}")

# 🔔 3. Lesson: pre_delete - ভিডিও ফাইল ডিলিট
@receiver(pre_delete, sender=Lesson)
def lesson_pre_delete_handler(sender, instance, **kwargs):
    """
    📌 pre_delete signal handler for Lesson.
    🗑️ Delete video file when lesson is deleted.
    """
    if instance.video:
        if os.path.isfile(instance.video.path):
            os.remove(instance.video.path)
            print(f"🗑️ Video deleted: {instance.video.name}")

# 🔔 4. Enrollment: post_delete - কোর্সের students_count আপডেট
@receiver(post_delete, sender=Enrollment)
def enrollment_post_delete_handler(sender, instance, **kwargs):
    """
    📌 post_delete signal handler for Enrollment.
    📊 Update course students_count when enrollment is deleted.
    """
    # ✅ কোর্সের active এনরোলমেন্ট সংখ্যা আপডেট
    active_enrollments = Enrollment.objects.filter(
        course=instance.course,
        status='active'
    ).count()
    instance.course.students_count = active_enrollments
    instance.course.save(update_fields=['students_count'])
    print(f"📊 Course students_count updated: {instance.course.title} - {active_enrollments}")

# 🔔 5. User: pre_delete - ইউজার ডেটা ব্যাকআপ
@receiver(pre_delete, sender=User)
def user_pre_delete_handler(sender, instance, **kwargs):
    """
    📌 pre_delete signal handler for User.
    💾 Backup user data before deletion.
    """
    instance._backup_data = {
        'username': instance.username,
        'email': instance.email,
        'first_name': instance.first_name,
        'last_name': instance.last_name,
    }
    print(f"💾 User data backed up: {instance.username}")

# 🔔 6. User: post_delete - লগ তৈরি
@receiver(post_delete, sender=User)
def user_post_delete_handler(sender, instance, **kwargs):
    """
    📌 post_delete signal handler for User.
    📜 Log user deletion.
    """
    if hasattr(instance, '_backup_data'):
        # ✅ ইউজার ডিলিট লগ
        from .models import UserActivityLog
        UserActivityLog.objects.create(
            user=None,
            action='USER_DELETED',
            details={
                'username': instance._backup_data['username'],
                'email': instance._backup_data['email'],
                'full_name': f"{instance._backup_data['first_name']} {instance._backup_data['last_name']}",
            }
        )
        print(f"📜 User deletion logged: {instance._backup_data['username']}")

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

• 🎯 pre_delete – মডেল ডিলিট হওয়ার আগে চলে (ফাইল ডিলিট, ব্যাকআপ)
• 🎯 post_delete – মডেল ডিলিট হওয়ার পরে চলে (লগিং, ক্লিনআপ)
• 📨 @receiver ডেকোরেটর ব্যবহার করে Signal রিসিভার রেজিস্টার করা হয়
• 🔄 Execution Order: pre_delete → ডিলিট → post_delete
• 🔗 Cascading Delete-এ চাইল্ডের Signals আগে চলে, তারপর প্যারেন্টের
• 📂 pre_delete-এ ফিজিক্যাল ফাইল ডিলিট করা উচিত
• 📜 post_delete-এ অডিট লগ তৈরি করা উচিত
• ⚡ Cascading Delete-এ অনেক চাইল্ড থাকলে পারফরম্যান্স ইমপ্যাক্ট হতে পারে
• 📊 Skillion-এ Signals ব্যবহার: কোর্স ডিলিট লগ, ফাইল ডিলিট, কাউন্ট আপডেট

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ pre_delete-এ instance ডেটা পরিবর্তন – কাজ করে না। ✅ সমাধান: post_delete ব্যবহার করুন।

২. ❌ post_delete-এ instance ডেটাবেস অ্যাক্সেস – instance আর নেই। ✅ সমাধান: pre_delete-এ ব্যাকআপ করুন।

৩. ❌ ফাইল ডিলিট না করা – orphan files থেকে যায়। ✅ সমাধান: pre_delete-এ ডিলিট করুন।

४. ❌ Signal রেজিস্টার না করা – কাজ করে না। ✅ সমাধান: apps.py-তে import signals করুন।

५. ❌ Cascading Delete-এ পারফরম্যান্স – অনেক চাইল্ডে ধীর হয়। ✅ সমাধান: Bulk অপারেশন বা Celery ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📂 pre_delete-এ ফাইল ডিলিট করুন:

```python
if instance.file and os.path.isfile(instance.file.path):
    os.remove(instance.file.path)
```

२. 📜 post_delete-এ লগ তৈরি করুন:

```python
DeletionLog.objects.create(
    object_id=instance.id,
    object_repr=str(instance)
)
```

३. 💾 pre_delete-এ ব্যাকআপ নিন:

```python
instance._backup_data = {'field': instance.field}
```

४. ⚡ Cascading Delete-এ Bulk অপারেশন ব্যবহার করুন:

```python
from django.db import connection
with connection.cursor() as cursor:
    cursor.execute("UPDATE table SET field = NULL WHERE id = %s", [instance.id])
```

───────────

🏋️ ব্যায়াম (Exercises)

১. 🔔 pre_delete Signal তৈরি করুন যা ডিলিট হওয়ার আগে ফাইল ডিলিট করে।

```python
@receiver(pre_delete, sender=Document)
def delete_file(sender, instance, **kwargs):
    if instance.file:
        os.remove(instance.file.path)
```

২. 🔔 post_delete Signal তৈরি করুন যা ডিলিট হওয়ার পরে লগ তৈরি করে।

```python
@receiver(post_delete, sender=Document)
def log_deletion(sender, instance, **kwargs):
    DeletionLog.objects.create(title=instance.title)
```

৩. 🔔 Cascading Delete-এ Signals ব্যবহার করে প্যারেন্ট ও চাইল্ড ডিলিট ট্র্যাক করুন।

```python
@receiver(pre_delete, sender=Category)
def category_pre_delete(sender, instance, **kwargs):
    print(f"Category pre_delete: {instance.name}")
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📚 ফাইল ম্যানেজমেন্ট সিস্টেম

```python
# models.py
class Document(models.Model):
    title = models.CharField(max_length=200)
    file = models.FileField(upload_to='documents/')
    uploaded_at = models.DateTimeField(auto_now_add=True)

class DeletionLog(models.Model):
    document_title = models.CharField(max_length=200)
    deleted_at = models.DateTimeField(auto_now_add=True)

# signals.py
@receiver(pre_delete, sender=Document)
def delete_file(sender, instance, **kwargs):
    if instance.file:
        os.remove(instance.file.path)

@receiver(post_delete, sender=Document)
def log_deletion(sender, instance, **kwargs):
    DeletionLog.objects.create(document_title=instance.title)
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔔 pre_delete এবং post_delete-এর মধ্যে পার্থক্য কী?

উত্তর: pre_delete ডিলিট হওয়ার আগে চলে, post_delete ডিলিট হওয়ার পরে চলে। pre_delete-এ instance ডেটাবেসে থাকে, post_delete-এ থাকে না।

---

প্রশ্ন ২: 📂 pre_delete-এ ফাইল ডিলিট কেন করবেন?

উত্তর: যাতে ডেটাবেস থেকে রেকর্ড ডিলিট হওয়ার সাথে সাথে ফিজিক্যাল ফাইলও ডিলিট হয়। নইলে orphan files থেকে যায়।

---

প্রশ্ন ৩: 🔄 Cascading Delete-এ Signal-এর অর্ডার কী?

উত্তর: চাইল্ডের pre_delete → চাইল্ড ডিলিট → চাইল্ডের post_delete → প্যারেন্টের post_delete।

---

প্রশ্ন ৪: ⚡ Cascading Delete-এ পারফরম্যান্স কীভাবে উন্নত করবেন?

উত্তর: Bulk অপারেশন ব্যবহার করে বা Celery-তে ব্যাকগ্রাউন্ডে কাজ করিয়ে।

---

প্রশ্ন ৫: 📜 post_delete-এ ডেটাবেস অ্যাক্সেস করা যায় না কেন?

উত্তর: কারণ instance আর ডেটাবেসে নেই। pre_delete-এ ডেটা ব্যাকআপ করে post_delete-এ ব্যবহার করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯৯-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই