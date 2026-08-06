━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৫: Abstract Models
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Model Inheritance-এর সামগ্রিক ধারণা ও এর তিনটি প্রধান প্রকার সম্পর্কে জেনেছি। এখন আমরা Model Inheritance-এর সবচেয়ে গুরুত্বপূর্ণ ও বহুল ব্যবহৃত প্রকার—Abstract Models—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। Abstract Models হলো Django-র সবচেয়ে শক্তিশালী ফিচারগুলোর একটি, যা ডেভেলপারদের কোড পুনঃব্যবহার, সংগঠন ও রক্ষণাবেক্ষণ সহজ করে। এই অধ্যায়ে আমরা Abstract Models-এর প্রতিটি দিক, প্রতিটি কনসেপ্ট, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Abstract Model কী এবং কেন এটি অপরিহার্য
• 🏗️ Abstract Model তৈরি করার সম্পূর্ণ পদ্ধতি
• 🔧 Meta Class-এ abstract = True-এর গভীর বিশ্লেষণ
• 📋 Abstract Model-এ ফিল্ড ডিফাইন করার নিয়ম
• 🔗 Abstract Model-এ সম্পর্ক (ForeignKey, ManyToManyField, OneToOneField) ব্যবহার
• ⚙️ Abstract Model-এ মেথড ডিফাইন ও ওভাররাইড
• 📦 Abstract Model-এ Meta Class Inheritance
• 🧩 Abstract Model-এ মাল্টিপল ইনহেরিটেন্স
• 🔍 Abstract Model-এর ডেটাবেস আচরণ
• ⚠️ Abstract Model-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Abstract Model-এর ব্যবহারিক প্রয়োগ

───────────

৯৫.১ Abstract Model-এর পরিচয়

৯৫.১.১ 🔍 Abstract Model কী?

Abstract Model হলো Django-র একটি বিশেষ ধরনের মডেল যা ডেটাবেসে কোনো টেবিল তৈরি করে না। এটি শুধুমাত্র একটি বেস ক্লাস (Base Class) হিসেবে কাজ করে, যা থেকে অন্য মডেলগুলো ইনহেরিট করতে পারে। Abstract Model-এর মধ্যে আপনি ফিল্ড, মেথড, এবং Meta অপশন সংজ্ঞায়িত করতে পারেন, যা সব চাইল্ড মডেল পাবে।

সহজ ভাষায়: Abstract Model হলো একটি "টেমপ্লেট" বা "ব্লুপ্রিন্ট" —আপনি এখানে সাধারণ ফিল্ড ও মেথড সংজ্ঞায়িত করেন, এবং অন্যান্য মডেলগুলো এই টেমপ্লেট ব্যবহার করে নিজেদের তৈরি করে।

---

৯৫.১.২ 🎯 Abstract Model কেন ব্যবহার করবেন?

Abstract Model-এর ব্যবহার অপরিসীম, কারণ:

১. ♻️ কোড পুনঃব্যবহার (Code Reusability) – সাধারণ ফিল্ড ও মেথড এক জায়গায় সংজ্ঞায়িত করে সব জায়গায় ব্যবহার করা যায়।
२. 🧹 DRY Principle – Don't Repeat Yourself – একই কোড বারবার লেখার ঝামেলা এড়ানো যায়।
३. 📂 সংগঠন (Organization) – সম্পর্কিত ফিল্ড ও মেথডগুলোকে একত্রিত করে গ্রুপ করা যায়।
४. 🔧 রক্ষণাবেক্ষণ (Maintenance) – পরিবর্তন এক জায়গায় করলেই সব জায়গায় প্রতিফলিত হয়।
५. 📦 মডুলারিটি (Modularity) – পৃথক ফিচারগুলোকে আলাদা মডিউলে ভাগ করা যায়।
६. ⏱️ সময় সাশ্রয় – একই ফিল্ড বারবার ডিফাইন করতে হয় না।

---

৯৫.১.৩ 📊 Abstract Model বনাম সাধারণ Model

বৈশিষ্ট্য সাধারণ Model Abstract Model
🗄️ ডেটাবেস টেবিল তৈরি হয় তৈরি হয় না
📋 ফিল্ড সংজ্ঞায়িত হ্যাঁ হ্যাঁ
⚙️ মেথড সংজ্ঞায়িত হ্যাঁ হ্যাঁ
🔗 ইনহেরিট করা যায় হ্যাঁ হ্যাঁ
🆕 নিজে ইনস্ট্যান্স তৈরি হ্যাঁ না (অ্যাবস্ট্রাক্ট)
🗂️ Meta Class থাকে থাকে (abstract=True)
🔍 কোয়েরি করা যায় হ্যাঁ না

---

৯৫.২ Abstract Model তৈরি করা

৯৫.২.১ 🏗️ বেসিক Abstract Model

```python
# models.py
from django.db import models

class TimeStampedModel(models.Model):
    """
    📌 Abstract Base Model that provides created_at and updated_at fields.
    ⏱️ Automatically tracks when an object is created and last updated.
    """
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True  # 🔑 এটি অ্যাবস্ট্রাক্ট বানায়
    
    def get_created_date(self):
        """📅 Returns the creation date in a formatted string."""
        return self.created_at.strftime("%B %d, %Y")
    
    def get_updated_date(self):
        """📅 Returns the last update date in a formatted string."""
        return self.updated_at.strftime("%B %d, %Y")

class Post(TimeStampedModel):
    """📝 Blog post model inheriting from TimeStampedModel."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    def __str__(self):
        return self.title

class Comment(TimeStampedModel):
    """💬 Comment model inheriting from TimeStampedModel."""
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    text = models.TextField()
    
    def __str__(self):
        return f"Comment on {self.post.title}"
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: from django.db import models
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django-র models মডিউল ইম্পোর্ট করার জন্য। এটি ছাড়া আমরা Model, Field, Meta ক্লাস ব্যবহার করতে পারতাম না।

⚙️ এই লাইন কী করে (What this line does):

· django.db প্যাকেজ থেকে models সাব-মডিউল ইম্পোর্ট করে
· models.Model, models.CharField, models.DateTimeField ইত্যাদি ব্যবহারের সুযোগ দেয়

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
NameError দেখা যেত, কারণ models নামটি সংজ্ঞায়িত থাকত না।

───────────────────────────────────────────────────────────────────────

📌 Line 4: class TimeStampedModel(models.Model):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
TimeStampedModel নামের একটি Abstract Model ডিফাইন করার জন্য। এই মডেলটি models.Model থেকে ইনহেরিট করে।

⚙️ এই লাইন কী করে (What this line does):

· TimeStampedModel ক্লাস তৈরি করে
· এটি models.Model-এর সাবক্লাস
· পরবর্তীতে abstract = True সেট করার কারণে এটি অ্যাবস্ট্রাক্ট হয়

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Abstract Model তৈরি করা সম্ভব হতো না; আমরা সাধারণ মডেল তৈরি করতে পারতাম।

🧠 Django Internal Behaviour:
Django যখন মডেল লোড করে, তখন এটি abstract অ্যাট্রিবিউট চেক করে। যদি True হয়, তাহলে এটি ওই মডেলের জন্য ডেটাবেস টেবিল তৈরি করে না।

───────────
📝 Line 4-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
───────────────────────────────────────────

Word 1: class – 🔤 ক্লাস ডিফাইন করার কীওয়ার্ড
Word 2: TimeStampedModel – 📛 ক্লাসের নাম (অর্থপূর্ণ)
Word 3: (models.Model) – 🧬 ইনহেরিটেন্স — models.Model থেকে বৈশিষ্ট্য গ্রহণ

───────────────────────────────────────────────────────────────────────

📌 Line 5-6: ডকস্ট্রিং
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ক্লাসের উদ্দেশ্য ও ব্যবহার সম্পর্কে ডকুমেন্টেশন প্রদান করা।

⚙️ এই লাইন কী করে (What this line does):

· ক্লাসের ডকুমেন্টেশন স্ট্রিং সংরক্ষণ করে
· ডেভেলপারদের ক্লাসটি বুঝতে সাহায্য করে

───────────────────────────────────────────────────────────────────────

📌 Line 7: created_at = models.DateTimeField(auto_now_add=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
created_at ফিল্ড ডিফাইন করার জন্য, যা অবজেক্ট তৈরি হওয়ার সময় স্বয়ংক্রিয়ভাবে বর্তমান সময় সেট করে।

⚙️ এই লাইন কী করে (What this line does):

· DateTimeField টাইপের একটি ফিল্ড তৈরি করে
· auto_now_add=True – অবজেক্ট তৈরি হলে স্বয়ংক্রিয়ভাবে সময় সেট হয়
· এই ফিল্ডটি আর আপডেট হয় না

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
created_at ফিল্ড থাকত না; ডেটাবেসে তৈরি হওয়ার সময় সংরক্ষণ করা সম্ভব হতো না।

───────────
📝 Line 7-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
───────────────────────────────────────────

Word 1: created_at – 📛 ফিল্ডের নাম (যেমন created_at)
Word 2: = – 🔗 অ্যাসাইনমেন্ট অপারেটর
Word 3: models.DateTimeField – 📅 ডেটটাইম ফিল্ড টাইপ
Word 4: (auto_now_add=True) – ⚙️ প্যারামিটার – তৈরি হলে স্বয়ংক্রিয়ভাবে সময় সেট করো

───────────────────────────────────────────────────────────────────────

📌 Line 8: updated_at = models.DateTimeField(auto_now=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
updated_at ফিল্ড ডিফাইন করার জন্য, যা অবজেক্ট আপডেট হওয়ার সময় স্বয়ংক্রিয়ভাবে বর্তমান সময় সেট করে।

⚙️ এই লাইন কী করে (What this line does):

· DateTimeField টাইপের একটি ফিল্ড তৈরি করে
· auto_now=True – অবজেক্ট সেভ করার সময় স্বয়ংক্রিয়ভাবে সময় সেট হয়
· প্রতিবার আপডেটের সময় এই ফিল্ড আপডেট হয়

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
updated_at ফিল্ড থাকত না; শেষ আপডেটের সময় ট্র্যাক করা সম্ভব হতো না।

───────────
📝 Line 8-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
───────────────────────────────────────────

Word 1: updated_at – 📛 ফিল্ডের নাম
Word 2: models.DateTimeField – 📅 ডেটটাইম ফিল্ড টাইপ
Word 3: (auto_now=True) – ⚙️ প্যারামিটার – আপডেট হলে স্বয়ংক্রিয়ভাবে সময় সেট করো

───────────────────────────────────────────────────────────────────────

📌 Line 10-11: class Meta: abstract = True
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
এই মডেলটিকে Abstract Model হিসেবে চিহ্নিত করার জন্য। abstract = True সেট করলে Django এই মডেলের জন্য ডেটাবেসে টেবিল তৈরি করে না।

⚙️ এই লাইন কী করে (What this line does):

· Meta ক্লাস ডিফাইন করে
· abstract = True সেট করে
· Django-কে বলে যে এই মডেলটি অ্যাবস্ট্রাক্ট

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django এই মডেলের জন্য ডেটাবেসে একটি টেবিল তৈরি করত, যা আমরা চাই না।

🧠 Django Internal Behaviour:
Django যখন মডেল মেটাডেটা প্রসেস করে, তখন abstract অ্যাট্রিবিউট চেক করে। যদি True হয়, তাহলে এটি ModelBase মেটাক্লাসকে বলে যে এই মডেলের জন্য টেবিল তৈরি করতে হবে না।

───────────
📝 Line 10-11-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: Meta – 📦 মেটা ক্লাস (মডেলের মেটাডেটা)
Word 3: abstract – 🔑 অ্যাবস্ট্রাক্ট অ্যাট্রিবিউট
Word 4: = – 🔗 অ্যাসাইনমেন্ট
Word 5: True – ✅ বুলিয়ান মান (সত্য)

───────────────────────────────────────────────────────────────────────

📌 Line 13-14: def get_created_date(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
created_at ফিল্ড থেকে ফরম্যাটেড তারিখ রিটার্ন করার জন্য একটি হেল্পার মেথড তৈরি করা।

⚙️ এই লাইন কী করে (What this line does):

· get_created_date মেথড ডিফাইন করে
· created_at থেকে তারিখ বের করে
· strftime("%B %d, %Y") দিয়ে ফরম্যাট করে (যেমন "March 07, 2026")
· ফরম্যাটেড স্ট্রিং রিটার্ন করে

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
টেমপ্লেটে তারিখ দেখানোর জন্য আলাদাভাবে ফরম্যাট করতে হতো।

───────────
📝 Line 13-14-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন করার কীওয়ার্ড
Word 2: get_created_date – 📛 মেথডের নাম
Word 3: (self) – 🧬 ইনস্ট্যান্স রেফারেন্স
Word 4: return – 🔄 রিটার্ন কীওয়ার্ড
Word 5: self.created_at.strftime("%B %d, %Y") – 📅 ফরম্যাটেড তারিখ

───────────────────────────────────────────────────────────────────────

📌 Line 16-17: def get_updated_date(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

(একইভাবে ব্যাখ্যা করা যেতে পারে)

───────────────────────────────────────────────────────────────────────

📌 Line 19: class Post(TimeStampedModel):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Post মডেল তৈরি করা, যা TimeStampedModel থেকে ইনহেরিট করে। এর ফলে Post-এর created_at ও updated_at ফিল্ড এবং get_created_date() ও get_updated_date() মেথড থাকবে।

⚙️ এই লাইন কী করে (What this line does):

· Post ক্লাস ডিফাইন করে
· TimeStampedModel থেকে ইনহেরিট করে
· created_at, updated_at, এবং হেল্পার মেথড পায়

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Post মডেল তৈরি হতো না; ব্লগ পোস্ট সংরক্ষণ করা সম্ভব হতো না।

───────────
📝 Line 19-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: Post – 📛 মডেলের নাম
Word 3: (TimeStampedModel) – 🧬 ইনহেরিটেন্স — TimeStampedModel থেকে বৈশিষ্ট্য গ্রহণ

───────────────────────────────────────────────────────────────────────

📌 Line 20-21: title = models.CharField(max_length=200)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Post মডেলের নিজস্ব ফিল্ড title ডিফাইন করার জন্য।

───────────
📝 Line 20-21-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: title – 📛 ফিল্ডের নাম
Word 2: models.CharField – 📝 ক্যারেক্টার ফিল্ড টাইপ
Word 3: (max_length=200) – ⚙️ প্যারামিটার – সর্বোচ্চ ২০০ অক্ষর

───────────────────────────────────────────────────────────────────────

📌 Line 22: content = models.TextField()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
content ফিল্ড ডিফাইন করার জন্য, যা দীর্ঘ টেক্সট সংরক্ষণ করে।

───────────
📝 Line 22-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: content – 📛 ফিল্ডের নাম
Word 2: models.TextField – 📄 টেক্সট ফিল্ড টাইপ (কোনো max_length নেই)

───────────────────────────────────────────────────────────────────────

📌 Line 24-25: def __str__(self): return self.title
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
অবজেক্টের স্ট্রিং রিপ্রেজেন্টেশন ডিফাইন করার জন্য। অ্যাডমিন প্যানেল ও শেল-এ এটি দেখায়।

───────────
📝 Line 24-25-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন কীওয়ার্ড
Word 2: str – 🔤 স্পেশাল মেথড (স্ট্রিং রিপ্রেজেন্টেশন)
Word 3: (self) – 🧬 ইনস্ট্যান্স রেফারেন্স
Word 4: return – 🔄 রিটার্ন
Word 5: self.title – 📛 title ফিল্ডের মান

───────────────────────────────────────────────────────────────────────

📌 Line 27: class Comment(TimeStampedModel):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Comment মডেল তৈরি করা, যা TimeStampedModel থেকে ইনহেরিট করে।

───────────

📌 Line 28-29: post = models.ForeignKey(Post, on_delete=models.CASCADE)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Comment-কে Post-এর সাথে সম্পর্কিত করার জন্য ForeignKey তৈরি করা।

───────────
📝 Line 28-29-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: post – 📛 ফিল্ডের নাম
Word 2: models.ForeignKey – 🔗 ফরেন কী টাইপ
Word 3: (Post, on_delete=models.CASCADE) – ⚙️ প্যারামিটার – Post মডেলের সাথে সম্পর্ক, CASCADE ডিলিট

---

৯৫.৩ Abstract Model-এর ডেটাবেস আচরণ

৯৫.৩.১ 🗄️ ডেটাবেস টেবিল তৈরি

যখন আমরা python manage.py makemigrations এবং python manage.py migrate চালাই:

```sql
-- ✅ Post টেবিল (TimeStampedModel-এর ফিল্ড + Post-এর ফিল্ড)
CREATE TABLE blog_post (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    created_at datetime NOT NULL,  -- ⏱️ TimeStampedModel থেকে
    updated_at datetime NOT NULL,  -- ⏱️ TimeStampedModel থেকে
    title varchar(200) NOT NULL,   -- 📝 Post-এর নিজস্ব ফিল্ড
    content text NOT NULL          -- 📄 Post-এর নিজস্ব ফিল্ড
);

-- ✅ Comment টেবিল (TimeStampedModel-এর ফিল্ড + Comment-এর ফিল্ড)
CREATE TABLE blog_comment (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    created_at datetime NOT NULL,  -- ⏱️ TimeStampedModel থেকে
    updated_at datetime NOT NULL,  -- ⏱️ TimeStampedModel থেকে
    post_id integer NOT NULL REFERENCES blog_post(id),  -- 🔗 ForeignKey
    text text NOT NULL             -- 💬 Comment-এর নিজস্ব ফিল্ড
);

-- ❌ TimeStampedModel-এর জন্য কোনো টেবিল তৈরি হয় না!
-- ⚠️ কারণ এটি Abstract Model
```

---

৯৫.৩.২ 📊 ডেটাবেস আচরণের চিত্র

```
┌─────────────────────────────────────────────────────────────┐
│                     TimeStampedModel                        │
│                    (Abstract Base Class)                    │
│                                                             │
│  📋 created_at = DateTimeField(auto_now_add=True)          │
│  📋 updated_at = DateTimeField(auto_now=True)              │
│  ⚙️ get_created_date() → formatted date                   │
│  ⚙️ get_updated_date() → formatted date                   │
│                                                             │
│  🚫 কোনো ডেটাবেস টেবিল তৈরি হয় না!                         │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ (Inheritance)
                            ▼
┌───────────────────────────┴─────────────────────────────────┐
│                                                             │
│  ┌─────────────────────┐    ┌─────────────────────────┐    │
│  │       Post          │    │       Comment            │    │
│  │  (Concrete Model)   │    │   (Concrete Model)       │    │
│  ├─────────────────────┤    ├─────────────────────────┤    │
│  │ 📋 created_at       │    │ 📋 created_at           │    │
│  │ 📋 updated_at       │    │ 📋 updated_at           │    │
│  │ 📋 title            │    │ 📋 post (ForeignKey)    │    │
│  │ 📋 content          │    │ 📋 text                 │    │
│  ├─────────────────────┤    ├─────────────────────────┤    │
│  │ 🗄️ blog_post টেবিল  │    │ 🗄️ blog_comment টেবিল   │    │
│  └─────────────────────┘    └─────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

৯৫.৪ Abstract Model-এ Meta Class Inheritance

৯৫.৪.১ 📦 Meta Class Inheritance-এর নিয়ম

Abstract Model-এর Meta Class চাইল্ড মডেলে ইনহেরিট হয়। যদি চাইল্ড মডেলের নিজস্ব Meta Class থাকে, তাহলে তা প্যারেন্টের সাথে মার্জ (Merge) হয়।

```python
class BaseModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        abstract = True
        ordering = ['-created_at']  # 📊 ডিফল্ট অর্ডারিং
        verbose_name = 'Base Model'  # 📛 ডিফল্ট ভার্বোজ নাম

class Post(BaseModel):
    title = models.CharField(max_length=200)
    
    class Meta:
        ordering = ['title']  # ⚠️ প্যারেন্টের ordering ওভাররাইড করে
        # ✅ verbose_name = 'Base Model' ইনহেরিট হয়

class Comment(BaseModel):
    text = models.TextField()
    # ✅ প্যারেন্টের সব Meta অপশন ইনহেরিট হয়
    # 📊 ordering = ['-created_at']
    # 📛 verbose_name = 'Base Model'
```

───────────
📖 Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

📌 Line 1-4: class BaseModel(models.Model):

· Abstract Model ডিফাইন

📌 Line 5-9: class Meta: abstract = True; ordering = ['-created_at']; verbose_name = 'Base Model'

· abstract = True – এটি অ্যাবস্ট্রাক্ট
· ordering = ['-created_at'] – ডিফল্ট অর্ডারিং (নতুন তৈরি প্রথমে)
· verbose_name = 'Base Model' – ডিফল্ট নাম

📌 Line 11-15: class Post(BaseModel):

· Post মডেলটি BaseModel থেকে ইনহেরিট করে
· class Meta: ordering = ['title'] – প্যারেন্টের ordering ওভাররাইড করে
· ✅ verbose_name ইনহেরিট হয় (কারণ চাইল্ডে ওভাররাইড করা হয়নি)

📌 Line 17-19: class Comment(BaseModel):

· Comment মডেলটি BaseModel থেকে ইনহেরিট করে
· ✅ সব Meta অপশন ইনহেরিট হয় (কারণ চাইল্ডে কোনো Meta নেই)

⚠️ গুরুত্বপূর্ণ: যদি কোনো Meta অ্যাট্রিবিউট কনফ্লিক্ট করে, তাহলে চাইল্ডের Meta প্রাধান্য পায়।

---

৯৫.৪.২ 🔄 Meta Class মার্জিং-এর উদাহরণ

```python
class BaseModel(models.Model):
    class Meta:
        abstract = True
        ordering = ['created_at']
        verbose_name = 'Base'
        verbose_name_plural = 'Bases'

class ChildModel(BaseModel):
    class Meta:
        ordering = ['-created_at']  # ⚠️ ওভাররাইড করে
        verbose_name = 'Child'      # ⚠️ ওভাররাইড করে
        # ✅ verbose_name_plural = 'Bases' ইনহেরিট হয়

# ChildModel-এর Meta:
# ✅ ordering = ['-created_at'] (ওভাররাইড)
# ✅ verbose_name = 'Child' (ওভাররাইড)
# ✅ verbose_name_plural = 'Bases' (ইনহেরিট)
```

---

৯৫.৫ Abstract Model-এ সম্পর্ক (Relationships)

৯৫.৫.১ 🔗 ForeignKey ব্যবহার

Abstract Model-এ ForeignKey ব্যবহার করা যেতে পারে, যা চাইল্ড মডেলে ইনহেরিট হয়।

```python
class BaseModel(models.Model):
    created_by = models.ForeignKey(
        'auth.User',
        on_delete=models.SET_NULL,
        null=True,
        related_name='%(app_label)s_%(class)s_created'
    )
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        abstract = True

class Post(BaseModel):
    title = models.CharField(max_length=200)
    # ✅ created_by এবং created_at ইনহেরিট করে
    # 🔗 created_by → auth.User-এর সাথে সম্পর্ক
```

───────────
📝 বিশেষ নোট: related_name='%(app_label)s_%(class)s_created'

· %(app_label)s – অ্যাপের নাম (যেমন 'blog')
· %(class)s – মডেলের নাম (যেমন 'post')
· ফলাফল: blog_post_created – ইউনিক related_name তৈরি করে

---

৯৫.৫.২ 🔗 ManyToManyField ব্যবহার

```python
class BaseModel(models.Model):
    tags = models.ManyToManyField('Tag', blank=True)
    
    class Meta:
        abstract = True

class Post(BaseModel):
    title = models.CharField(max_length=200)
    # ✅ tags ManyToManyField ইনহেরিট করে

class Video(BaseModel):
    title = models.CharField(max_length=200)
    # ✅ tags ManyToManyField ইনহেরিট করে
```

---

৯৫.৫.৩ 🔗 OneToOneField ব্যবহার

```python
class BaseProfile(models.Model):
    user = models.OneToOneField('auth.User', on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    
    class Meta:
        abstract = True

class StudentProfile(BaseProfile):
    student_id = models.CharField(max_length=20)
    # ✅ user এবং bio ইনহেরিট করে

class TeacherProfile(BaseProfile):
    employee_id = models.CharField(max_length=20)
    # ✅ user এবং bio ইনহেরিট করে
```

---

৯৫.৬ Abstract Model-এ মেথড ডিফাইন ও ওভাররাইড

৯৫.৬.১ ⚙️ মেথড ডিফাইন করা

```python
class BaseModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        abstract = True
    
    def get_age(self):
        """📊 Returns the age of the object in days."""
        from django.utils import timezone
        delta = timezone.now() - self.created_at
        return delta.days
    
    def is_recent(self, days=7):
        """🆕 Checks if the object was created within the last N days."""
        return self.get_age() <= days

class Post(BaseModel):
    title = models.CharField(max_length=200)
    # ✅ get_age() এবং is_recent() মেথড ইনহেরিট করে

# ব্যবহার:
post = Post.objects.get(id=1)
print(post.get_age())      # 📊 5 (৫ দিন আগে তৈরি)
print(post.is_recent())    # ✅ True (৭ দিনের মধ্যে)
print(post.is_recent(3))   # ❌ False (৩ দিনের মধ্যে নয়)
```

───────────
📖 Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

📌 Line 6-9: def get_age(self):

· get_age মেথড ডিফাইন
· timezone.now() - self.created_at – বর্তমান সময় থেকে created_at বিয়োগ
· delta.days – দিনের সংখ্যা রিটার্ন

📌 Line 11-13: def is_recent(self, days=7):

· is_recent মেথড ডিফাইন
· days প্যারামিটার (ডিফল্ট 7)
· self.get_age() <= days – created_at days-এর চেয়ে কম কিনা চেক করে

---

৯৫.৬.২ 🔄 মেথড ওভাররাইড করা

```python
class BaseModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        abstract = True
    
    def get_display_name(self):
        return f"Created at {self.created_at}"

class Post(BaseModel):
    title = models.CharField(max_length=200)
    
    def get_display_name(self):
        # ⚠️ প্যারেন্টের মেথড ওভাররাইড করে
        return f"Post: {self.title} (created at {self.created_at})"

class Comment(BaseModel):
    text = models.TextField()
    # ✅ প্যারেন্টের get_display_name() ইনহেরিট করে
```

---

৯৫.৭ Abstract Model-এ মাল্টিপল ইনহেরিটেন্স

৯৫.৭.১ 🧩 একাধিক Abstract Model থেকে ইনহেরিট

Django একাধিক Abstract Model থেকে ইনহেরিট সমর্থন করে। এটি অত্যন্ত শক্তিশালী ফিচার, যা আপনাকে বিভিন্ন ফিচার একত্রিত করতে সাহায্য করে।

```python
# models.py
from django.db import models

class TimeStampedModel(models.Model):
    """⏱️ Provides created_at and updated_at fields."""
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True

class SoftDeleteModel(models.Model):
    """🗑️ Provides soft delete functionality."""
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    def delete(self, using=None, keep_parents=False):
        """🔄 Soft delete: mark as deleted instead of actually deleting."""
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def hard_delete(self):
        """💥 Permanently delete from database."""
        super().delete()
    
    class Meta:
        abstract = True

class AuditableModel(models.Model):
    """📋 Provides audit trail fields."""
    created_by = models.ForeignKey(
        'auth.User', 
        on_delete=models.SET_NULL, 
        null=True, 
        related_name='%(app_label)s_%(class)s_created'
    )
    updated_by = models.ForeignKey(
        'auth.User', 
        on_delete=models.SET_NULL, 
        null=True, 
        related_name='%(app_label)s_%(class)s_updated'
    )
    
    class Meta:
        abstract = True

# ✅ একাধিক Abstract Model থেকে ইনহেরিট
class Post(TimeStampedModel, SoftDeleteModel, AuditableModel):
    """📝 Blog post with all features."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    def __str__(self):
        return self.title

class Comment(TimeStampedModel, SoftDeleteModel):
    """💬 Comment with time stamps and soft delete."""
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    text = models.TextField()
    
    def __str__(self):
        return f"Comment on {self.post.title}"
```

───────────
📖 Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

📌 Line 4-11: TimeStampedModel

· created_at এবং updated_at ফিল্ড সরবরাহ করে

📌 Line 13-27: SoftDeleteModel

· is_deleted এবং deleted_at ফিল্ড
· delete() মেথড ওভাররাইড – সফট ডিলিট করে
· hard_delete() মেথড – পার্মানেন্ট ডিলিট করে

📌 Line 29-39: AuditableModel

· created_by এবং updated_by ForeignKey
· related_name-এ %(app_label)s_%(class)s ব্যবহার করে ইউনিক নাম তৈরি

📌 Line 41-47: class Post(TimeStampedModel, SoftDeleteModel, AuditableModel):

· তিনটি Abstract Model থেকে ইনহেরিট করে
· সব ফিচার (টাইমস্ট্যাম্প, সফট ডিলিট, অডিট) পায়

📌 Line 49-55: class Comment(TimeStampedModel, SoftDeleteModel):

· দুটি Abstract Model থেকে ইনহেরিট করে
· AuditableModel ইনহেরিট করে না

---

৯৫.৭.২ 🧩 মাল্টিপল ইনহেরিটেন্সের ডেটাবেস আচরণ

```sql
-- Post টেবিল (তিনটি Abstract Model-এর সব ফিল্ড)
CREATE TABLE blog_post (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    created_at datetime NOT NULL,          -- ⏱️ TimeStampedModel
    updated_at datetime NOT NULL,          -- ⏱️ TimeStampedModel
    is_deleted bool NOT NULL,              -- 🗑️ SoftDeleteModel
    deleted_at datetime NULL,              -- 🗑️ SoftDeleteModel
    created_by_id integer NULL REFERENCES auth_user(id),  -- 📋 AuditableModel
    updated_by_id integer NULL REFERENCES auth_user(id),  -- 📋 AuditableModel
    title varchar(200) NOT NULL,           -- 📝 Post-এর নিজস্ব
    content text NOT NULL                  -- 📝 Post-এর নিজস্ব
);

-- Comment টেবিল (দুটি Abstract Model-এর ফিল্ড)
CREATE TABLE blog_comment (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    created_at datetime NOT NULL,          -- ⏱️ TimeStampedModel
    updated_at datetime NOT NULL,          -- ⏱️ TimeStampedModel
    is_deleted bool NOT NULL,              -- 🗑️ SoftDeleteModel
    deleted_at datetime NULL,              -- 🗑️ SoftDeleteModel
    post_id integer NOT NULL REFERENCES blog_post(id),
    text text NOT NULL
);
```

---

৯৫.৮ Abstract Model-এর ব্যবহার ক্ষেত্র

৯৫.৮.১ 📊 টাইমস্ট্যাম্প শেয়ার করা

```python
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True

# সব মডেলে ব্যবহার
class Post(TimeStampedModel): ...
class Comment(TimeStampedModel): ...
class UserProfile(TimeStampedModel): ...
```

---

৯৫.৮.২ 🗑️ সফট ডিলিট (Soft Delete)

```python
class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    def delete(self):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def hard_delete(self):
        super().delete()
    
    class Meta:
        abstract = True

# ব্যবহার
class Post(SoftDeleteModel): ...
post.delete()  # 🗑️ সফট ডিলিট (is_deleted = True)
post.hard_delete()  # 💥 পার্মানেন্ট ডিলিট
```

---

৯৫.৮.৩ 📋 অডিট ট্রেইল (Audit Trail)

```python
class AuditModel(models.Model):
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    
    class Meta:
        abstract = True

class Post(AuditModel): ...
# Post-এ created_by এবং updated_by থাকবে
```

---

৯৫.৮.৪ 🔄 ভার্সনিং (Versioning)

```python
class VersionedModel(models.Model):
    version = models.IntegerField(default=1)
    version_created_at = models.DateTimeField(auto_now_add=True)
    
    def increment_version(self):
        self.version += 1
        self.save()
    
    class Meta:
        abstract = True

class Document(VersionedModel):
    title = models.CharField(max_length=200)
    content = models.TextField()
    # ✅ version এবং increment_version() ইনহেরিট করে
```

---

৯৫.৯ Abstract Model-এর সাধারণ ভুল ও সমাধান

❌ ভুল 🧐 কারণ ✅ সমাধান
abstract = True ভুলে যাওয়া অ্যাবস্ট্রাক্টের পরিবর্তে সাধারণ মডেল তৈরি Meta ক্লাসে abstract = True যোগ করুন
Abstract Model-এ db_table সেট করা অ্যাবস্ট্রাক্ট মডেলের টেবিল থাকে না db_table ব্যবহার করবেন না
Abstract Model-এ __str__ না দেওয়া ডিবাগিং কঠিন হয় __str__ মেথড যোগ করুন
Related_name কনফ্লিক্ট একাধিক চাইল্ডে একই related_name %(app_label)s_%(class)s ব্যবহার করুন
Meta Class কনফ্লিক্ট প্যারেন্ট ও চাইল্ডের Meta কনফ্লিক্ট স্পষ্টভাবে ওভাররাইড করুন
মাল্টিপল ইনহেরিটেন্সে অর্ডার মেথড রেজলিউশন অর্ডার (MRO) সমস্যা সঠিক ক্রমে ইনহেরিট করুন

---

৯৫.১০ Skillion প্রজেক্টে Abstract Model-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Abstract Model-এর ব্যবহার:

```python
# common/models.py
from django.db import models
from django.utils import timezone

class TimeStampedModel(models.Model):
    """⏱️ Base model with created_at and updated_at."""
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True

class SoftDeleteModel(models.Model):
    """🗑️ Base model with soft delete functionality."""
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    def delete(self, using=None, keep_parents=False):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def hard_delete(self):
        super().delete()
    
    def restore(self):
        self.is_deleted = False
        self.deleted_at = None
        self.save()
    
    class Meta:
        abstract = True

class AuditableModel(models.Model):
    """📋 Base model with audit trail."""
    created_by = models.ForeignKey(
        'auth.User',
        on_delete=models.SET_NULL,
        null=True,
        related_name='%(app_label)s_%(class)s_created'
    )
    updated_by = models.ForeignKey(
        'auth.User',
        on_delete=models.SET_NULL,
        null=True,
        related_name='%(app_label)s_%(class)s_updated'
    )
    
    class Meta:
        abstract = True

class OrderableModel(models.Model):
    """🔢 Base model with order field."""
    order = models.IntegerField(default=0)
    
    class Meta:
        abstract = True
        ordering = ['order']

# courses/models.py
from common.models import TimeStampedModel, SoftDeleteModel, AuditableModel, OrderableModel

class Course(TimeStampedModel, SoftDeleteModel, AuditableModel):
    """📚 Course model with all features."""
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    
    def __str__(self):
        return self.title

class Lesson(TimeStampedModel, OrderableModel):
    """📖 Lesson model with ordering."""
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    class Meta(OrderableModel.Meta):
        # ✅ OrderableModel-এর Meta ইনহেরিট করে
        # ➕ অতিরিক্ত unique_together যোগ
        unique_together = ['course', 'order']
    
    def __str__(self):
        return f"{self.course.title} - {self.title}"

# accounts/models.py
from common.models import TimeStampedModel, AuditableModel

class UserProfile(TimeStampedModel, AuditableModel):
    """👤 User profile with time stamps and audit."""
    user = models.OneToOneField('auth.User', on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    profile_picture = models.ImageField(upload_to='profiles/', blank=True)
    
    def __str__(self):
        return self.user.username
```

---

───────────

📝 সারাংশ (Summary)

• 🎯 Abstract Model হলো Django-র একটি বিশেষ মডেল যা ডেটাবেসে টেবিল তৈরি করে না
• 🔑 abstract = True সেট করে Abstract Model তৈরি করা হয়
• ♻️ Abstract Model কোড পুনঃব্যবহার ও DRY Principle বজায় রাখতে সাহায্য করে
• 📦 Abstract Model-এ ফিল্ড, মেথড ও Meta অপশন সংজ্ঞায়িত করা যায়
• 🔗 Abstract Model-এ ForeignKey, ManyToManyField, OneToOneField ব্যবহার করা যায়
• 📊 Meta Class Inheritance চাইল্ড মডেলে মার্জ হয়
• 🧩 মাল্টিপল Abstract Model থেকে ইনহেরিট করা যায়
• 📋 সাধারণ ব্যবহার: TimeStampedModel, SoftDeleteModel, AuditableModel
• ⚙️ Abstract Model-এর জন্য ডেটাবেসে আলাদা টেবিল তৈরি হয় না

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ abstract = True ভুলে যাওয়া – ডেটাবেসে অপ্রয়োজনীয় টেবিল তৈরি হয়। ✅ সমাধান: abstract = True যোগ করুন।

২. ❌ Abstract Model-এ db_table সেট করা – অ্যাবস্ট্রাক্ট মডেলের টেবিল থাকে না। ✅ সমাধান: db_table ব্যবহার করবেন না।

৩. ❌ Related_name কনফ্লিক্ট – একাধিক চাইল্ডে একই related_name। ✅ সমাধান: %(app_label)s_%(class)s ব্যবহার করুন।

৪. ❌ Meta Class কনফ্লিক্ট – প্যারেন্ট ও চাইল্ডের Meta কনফ্লিক্ট। ✅ সমাধান: স্পষ্টভাবে ওভাররাইড করুন।

৫. ❌ মাল্টিপল ইনহেরিটেন্সে অর্ডার – MRO সমস্যা। ✅ সমাধান: সঠিক ক্রমে ইনহেরিট করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 🎯 TimeStampedModel ব্যবহার করুন:

```python
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    class Meta:
        abstract = True
```

২. 🗑️ SoftDeleteModel ব্যবহার করুন:

```python
class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    def delete(self):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    class Meta:
        abstract = True
```

৩. 📋 AuditableModel ব্যবহার করুন:

```python
class AuditableModel(models.Model):
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    class Meta:
        abstract = True
```

৪. 🔗 Related_name-এ %(app_label)s_%(class)s ব্যবহার করুন:

```python
related_name='%(app_label)s_%(class)s_created'
```

৫. 🧩 মাল্টিপল ইনহেরিটেন্সে OrderableModel যোগ করুন:

```python
class OrderableModel(models.Model):
    order = models.IntegerField(default=0)
    class Meta:
        abstract = True
        ordering = ['order']
```

───────────

🏋️ ব্যায়াম (Exercises)

১. 📝 একটি TimeStampedModel তৈরি করুন এবং তা থেকে Post ও Comment মডেল তৈরি করুন।

```python
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    class Meta:
        abstract = True

class Post(TimeStampedModel):
    title = models.CharField(max_length=200)
    content = models.TextField()
```

২. 🗑️ একটি SoftDeleteModel তৈরি করুন এবং তা থেকে Product মডেল তৈরি করুন।

```python
class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    def delete(self):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    class Meta:
        abstract = True

class Product(SoftDeleteModel):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
```

৩. 📋 একটি AuditableModel তৈরি করুন এবং তা থেকে Order মডেল তৈরি করুন।

```python
class AuditableModel(models.Model):
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    class Meta:
        abstract = True

class Order(AuditableModel):
    total = models.DecimalField(max_digits=10, decimal_places=2)
```

৪. 🧩 মাল্টিপল ইনহেরিটেন্স ব্যবহার করে TimeStampedModel, SoftDeleteModel, AuditableModel থেকে ইনহেরিট করে একটি UserProfile মডেল তৈরি করুন।

```python
class UserProfile(TimeStampedModel, SoftDeleteModel, AuditableModel):
    user = models.OneToOneField('auth.User', on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
```

৫. 📊 Meta Class Inheritance ব্যবহার করে প্যারেন্টের ordering ওভাররাইড করুন।

```python
class BaseModel(models.Model):
    class Meta:
        abstract = True
        ordering = ['created_at']

class ChildModel(BaseModel):
    class Meta:
        ordering = ['-created_at']  # ওভাররাইড
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📚 ব্লগ ম্যানেজমেন্ট সিস্টেম

```python
# models.py
from django.db import models
from django.utils import timezone

# 1️⃣ TimeStampedModel
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    class Meta:
        abstract = True

# 2️⃣ SoftDeleteModel
class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    def delete(self):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    def hard_delete(self):
        super().delete()
    def restore(self):
        self.is_deleted = False
        self.deleted_at = None
        self.save()
    class Meta:
        abstract = True

# 3️⃣ AuditableModel
class AuditableModel(models.Model):
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    class Meta:
        abstract = True

# 4️⃣ StatusModel
class StatusModel(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='draft')
    published_at = models.DateTimeField(null=True, blank=True)
    
    def publish(self):
        self.status = 'published'
        self.published_at = timezone.now()
        self.save()
    
    class Meta:
        abstract = True

# 5️⃣ Post Model (মাল্টিপল ইনহেরিটেন্স)
class Post(TimeStampedModel, SoftDeleteModel, AuditableModel, StatusModel):
    title = models.CharField(max_length=200)
    content = models.TextField()
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.title
    
    class Meta:
        ordering = ['-created_at']

# 6️⃣ Comment Model
class Comment(TimeStampedModel, SoftDeleteModel):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    content = models.TextField()
    
    def __str__(self):
        return f"Comment by {self.author.username}"
    
    class Meta:
        ordering = ['created_at']
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔍 Abstract Model এবং সাধারণ Model-এর মধ্যে প্রধান পার্থক্য কী?

উত্তর: Abstract Model ডেটাবেসে টেবিল তৈরি করে না, শুধু বেস ক্লাস হিসেবে কাজ করে। সাধারণ Model ডেটাবেসে টেবিল তৈরি করে এবং নিজে ইনস্ট্যান্স তৈরি করা যায়।

---

প্রশ্ন ২: 🔑 Abstract Model তৈরি করতে কী করতে হবে?

উত্তর: class Meta-তে abstract = True সেট করতে হবে। উদাহরণ:

```python
class MyAbstractModel(models.Model):
    class Meta:
        abstract = True
```

---

প্রশ্ন ৩: 📊 Abstract Model-এ Meta Class Inheritance কীভাবে কাজ করে?

উত্তর: চাইল্ড মডেল প্যারেন্টের Meta অপশন ইনহেরিট করে। যদি কনফ্লিক্ট হয়, চাইল্ডের Meta প্রাধান্য পায়। মার্জিং হয়।

---

প্রশ্ন ৪: 🔗 Abstract Model-এ related_name কনফ্লিক্ট কীভাবে সমাধান করবেন?

উত্তর: related_name='%(app_label)s_%(class)s_created' ব্যবহার করুন। এটি অ্যাপ ও মডেলের নাম অনুযায়ী ইউনিক related_name তৈরি করে।

---

প্রশ্ন ৫: 🧩 একাধিক Abstract Model থেকে ইনহেরিট করা যায়?

উত্তর: হ্যাঁ, যায়। উদাহরণ: class Post(TimeStampedModel, SoftDeleteModel, AuditableModel):

---

প্রশ্ন ৬: ⚙️ Abstract Model-এ মেথড ওভাররাইড করা যায়?

উত্তর: হ্যাঁ, চাইল্ড মডেলে প্যারেন্টের মেথড ওভাররাইড করা যায়। উদাহরণ: def get_display_name(self): ওভাররাইড করে নিজের মতো করে লেখা যায়।

---

প্রশ্ন ৭: 🗂️ Abstract Model-এর জন্য db_table সেট করা যায়?

উত্তর: না, যায় না। কারণ Abstract Model-এর ডেটাবেসে টেবিল থাকে না। db_table সেট করলে ত্রুটি হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯৬-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই