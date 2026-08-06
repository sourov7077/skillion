━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৬: Proxy Models
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Abstract Models সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Model Inheritance-এর তৃতীয় ও সবচেয়ে স্বতন্ত্র প্রকার—Proxy Models—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। Proxy Models হলো Django-র একটি অনন্য ফিচার যা আপনাকে ডেটাবেসে নতুন টেবিল তৈরি না করেই বিদ্যমান মডেলের আচরণ (behavior) পরিবর্তন করতে দেয়। এটি অত্যন্ত শক্তিশালী যখন আপনি একই ডেটাবেস টেবিলে ভিন্ন ভিন্ন ইন্টারফেস বা আচরণ প্রদান করতে চান। এই অধ্যায়ে আমরা Proxy Models-এর প্রতিটি দিক, প্রতিটি কনসেপ্ট, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Proxy Model কী এবং কেন এটি অপরিহার্য
• 🏗️ Proxy Model তৈরি করার সম্পূর্ণ পদ্ধতি
• 🔧 Meta Class-এ proxy = True-এর গভীর বিশ্লেষণ
• 📋 Proxy Model-এ ফিল্ড যোগ করা যায় না কেন
• ⚙️ Proxy Model-এ মেথড যোগ ও ওভাররাইড
• 🧩 Proxy Model-এ কাস্টম ম্যানেজার ব্যবহার
• 📊 Proxy Model-এ ডিফল্ট অর্ডারিং পরিবর্তন
• 🔍 Proxy Model-এর ডেটাবেস আচরণ
• 🆚 Proxy Model বনাম অন্যান্য Inheritance
• ⚠️ Proxy Model-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Proxy Model-এর ব্যবহারিক প্রয়োগ

───────────

৯৬.১ Proxy Model-এর পরিচয়

৯৬.১.১ 🔍 Proxy Model কী?

Proxy Model হলো Django-র একটি বিশেষ ধরনের মডেল যা বিদ্যমান একটি মডেলের জন্য ভিন্ন ইন্টারফেস (interface) প্রদান করে, কিন্তু ডেটাবেসে কোনো নতুন টেবিল তৈরি করে না। এটি মূল মডেলের একই ডেটাবেস টেবিল ব্যবহার করে, কিন্তু ভিন্ন আচরণ (behavior) —যেমন ভিন্ন মেথড, ভিন্ন ডিফল্ট অর্ডারিং, ভিন্ন ম্যানেজার—প্রদান করতে পারে।

সহজ ভাষায়: Proxy Model হলো মূল মডেলের একটি "ভিন্ন চশমা" বা "ভিন্ন দৃষ্টিভঙ্গি" —একই ডেটা দেখায়, কিন্তু ভিন্নভাবে ইন্টারঅ্যাক্ট করে।

---

৯৬.১.২ 🎯 Proxy Model কেন ব্যবহার করবেন?

Proxy Model-এর ব্যবহার অপরিসীম, কারণ:

১. 🔄 আচরণ পরিবর্তন – একই ডেটাবেস টেবিলে ভিন্ন আচরণ প্রদান করতে (যেমন ভিন্ন অর্ডারিং, ভিন্ন মেথড)।
२. 📂 সংগঠন – একই ডেটার জন্য ভিন্ন ভিউ বা কনটেক্সট তৈরি করতে।
३. 🔧 কাস্টম ম্যানেজার – ভিন্ন ফিল্টার বা কোয়েরি লজিক প্রদান করতে।
४. 🧹 কোড পুনঃব্যবহার – নতুন টেবিল তৈরি না করেই নতুন ফিচার যোগ করতে।
५. 📊 ডেটা সেগ্রিগেশন – একই টেবিলের ডেটাকে ভিন্ন ভাবে গ্রুপ বা ফিল্টার করতে।
६. ⚡ পারফরম্যান্স – নতুন টেবিল না তৈরি করায় ওভারহেড কম।

---

৯৬.১.৩ 📊 Proxy Model বনাম অন্যান্য Inheritance

বৈশিষ্ট্য Proxy Model Abstract Model Multi-table Inheritance
🗄️ নতুন টেবিল ❌ তৈরি হয় না ❌ তৈরি হয় না (শুধু চাইল্ডের) ✅ তৈরি হয় (প্যারেন্ট ও চাইল্ড)
📋 নতুন ফিল্ড ❌ যোগ করা যায় না ✅ যোগ করা যায় ✅ যোগ করা যায়
⚙️ নতুন মেথড ✅ যোগ করা যায় ✅ যোগ করা যায় ✅ যোগ করা যায়
🔄 অর্ডারিং পরিবর্তন ✅ করা যায় ✅ করা যায় ✅ করা যায়
🧩 কাস্টম ম্যানেজার ✅ ব্যবহার করা যায় ✅ ব্যবহার করা যায় ✅ ব্যবহার করা যায়
🔍 প্যারেন্ট কোয়েরি ✅ (একই টেবিল) ❌ (প্যারেন্টের টেবিল নেই) ✅ (JOIN-এর মাধ্যমে)
🚀 পারফরম্যান্স ⚡ সর্বোচ্চ ⚡ ভালো 🐢 JOIN-এর কারণে ধীর

---

৯৬.২ Proxy Model তৈরি করা

৯৬.২.১ 🏗️ বেসিক Proxy Model

```python
# models.py
from django.db import models

class Post(models.Model):
    """📝 Original Post model."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    is_published = models.BooleanField(default=False)
    
    def __str__(self):
        return self.title
    
    def publish(self):
        """📤 Publish the post."""
        self.is_published = True
        self.save()
    
    def get_summary(self):
        """📄 Get a short summary of the content."""
        return self.content[:100] + '...' if len(self.content) > 100 else self.content

class PublishedPost(Post):
    """
    📌 Proxy Model for published posts only.
    🔄 Provides additional methods and different ordering.
    """
    class Meta:
        proxy = True  # 🔑 এটি Proxy Model বানায়
        ordering = ['-created_at']  # 📊 ডিফল্ট অর্ডারিং: নতুন প্রথমে
    
    def publish(self):
        """📤 Override: already published, so do nothing."""
        # ইতিমধ্যে প্রকাশিত, তাই কিছু করি না
        pass
    
    def get_share_url(self):
        """🔗 Generate a shareable URL for the post."""
        return f"https://example.com/posts/{self.id}/"
    
    def __str__(self):
        return f"📌 {self.title} (Published)"

class DraftPost(Post):
    """
    📝 Proxy Model for draft posts only.
    🔄 Provides draft-specific methods and ordering.
    """
    class Meta:
        proxy = True  # 🔑 এটি Proxy Model বানায়
        ordering = ['created_at']  # 📊 ডিফল্ট অর্ডারিং: পুরাতন প্রথমে
    
    def publish(self):
        """📤 Publish the draft post."""
        self.is_published = True
        self.save()
    
    def save_draft(self):
        """💾 Save as draft (ensure is_published is False)."""
        self.is_published = False
        self.save()
    
    def __str__(self):
        return f"📝 {self.title} (Draft)"
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: from django.db import models
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Django-র models মডিউল ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে: models.Model, models.CharField, models.DateTimeField ইত্যাদি ব্যবহারের সুযোগ দেয়।

⚠️ এই লাইন না থাকলে: NameError দেখা যেত।

───────────────────────────────────────────────────────────────────────

📌 Line 4: class Post(models.Model):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Post নামের একটি সাধারণ মডেল ডিফাইন করার জন্য।

⚙️ এই লাইন কী করে:

· Post ক্লাস তৈরি করে
· এটি models.Model থেকে ইনহেরিট করে
· ডেটাবেসে blog_post টেবিল তৈরি করবে

───────────────────────────────────────────────────────────────────────

📌 Line 5-8: ডকস্ট্রিং ও ফিল্ড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: মডেলের ফিল্ড ডিফাইন করার জন্য।

Line 6: title = models.CharField(max_length=200) – 📛 শিরোনাম ফিল্ড
Line 7: content = models.TextField() – 📄 কন্টেন্ট ফিল্ড
Line 8: created_at = models.DateTimeField(auto_now_add=True) – ⏱️ তৈরি করার সময়
Line 9: is_published = models.BooleanField(default=False) – 📤 প্রকাশিত কিনা

───────────────────────────────────────────────────────────────────────

📌 Line 11-13: def __str__(self): return self.title
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: অবজেক্টের স্ট্রিং রিপ্রেজেন্টেশন ডিফাইন করা।

───────────
📝 Line 11-13-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন করার কীওয়ার্ড
Word 2: str – 🔤 স্পেশাল মেথড (স্ট্রিং রিপ্রেজেন্টেশন)
Word 3: (self) – 🧬 ইনস্ট্যান্স রেফারেন্স
Word 4: return – 🔄 রিটার্ন কীওয়ার্ড
Word 5: self.title – 📛 title ফিল্ডের মান

───────────────────────────────────────────────────────────────────────

📌 Line 15-18: def publish(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: পোস্ট প্রকাশ করার মেথড ডিফাইন করা।

⚙️ এই লাইন কী করে:

· is_published = True সেট করে
· self.save() কল করে ডেটাবেসে সংরক্ষণ করে

⚠️ এই লাইন না থাকলে: পোস্ট প্রকাশ করার জন্য আলাদাভাবে কোড লিখতে হতো।

───────────
📝 Line 15-18-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন কীওয়ার্ড
Word 2: publish – 📛 মেথডের নাম
Word 3: (self) – 🧬 ইনস্ট্যান্স রেফারেন্স
Word 4: self.is_published = True – 📤 প্রকাশিত সেট করে
Word 5: self.save() – 💾 ডেটাবেসে সংরক্ষণ

───────────────────────────────────────────────────────────────────────

📌 Line 20-23: def get_summary(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: কন্টেন্টের সারাংশ তৈরি করা।

⚙️ এই লাইন কী করে:

· কন্টেন্টের প্রথম ১০০ অক্ষর নেয়
· যদি ১০০-এর বেশি হয়, তাহলে '...' যোগ করে

───────────
📝 Line 20-23-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন কীওয়ার্ড
Word 2: get_summary – 📛 মেথডের নাম
Word 3: return – 🔄 রিটার্ন
Word 4: self.content[:100] + '...' – 📄 প্রথম ১০০ অক্ষর + '...'
Word 5: if len(self.content) > 100 else self.content – 🔀 শর্ত: যদি ১০০-এর বেশি হয়

───────────────────────────────────────────────────────────────────────

📌 Line 25-26: class PublishedPost(Post):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: PublishedPost নামের একটি Proxy Model ডিফাইন করার জন্য, যা Post মডেলের আচরণ পরিবর্তন করবে কিন্তু নতুন টেবিল তৈরি করবে না।

⚙️ এই লাইন কী করে:

· PublishedPost ক্লাস তৈরি করে
· এটি Post থেকে ইনহেরিট করে
· proxy = True সেট করার কারণে এটি Proxy Model হয়

⚠️ এই লাইন না থাকলে: PublishedPost মডেল থাকত না; প্রকাশিত পোস্টের জন্য আলাদা ইন্টারফেস পাওয়া যেত না।

───────────
📝 Line 25-26-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: PublishedPost – 📛 Proxy Model-এর নাম
Word 3: (Post) – 🧬 ইনহেরিটেন্স — Post থেকে বৈশিষ্ট্য গ্রহণ

───────────────────────────────────────────────────────────────────────

📌 Line 27-28: ডকস্ট্রিং
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Proxy Model-এর উদ্দেশ্য ডকুমেন্ট করা।

───────────────────────────────────────────────────────────────────────

📌 Line 29-32: class Meta: proxy = True; ordering = ['-created_at']
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: এই মডেলটিকে Proxy Model হিসেবে চিহ্নিত করা এবং ডিফল্ট অর্ডারিং পরিবর্তন করা।

⚙️ এই লাইন কী করে:

· proxy = True – Django-কে বলে এটি Proxy Model
· ordering = ['-created_at'] – নতুন পোস্ট প্রথমে দেখাবে

⚠️ এই লাইন না থাকলে: এটি Proxy Model হতো না; ডেটাবেসে নতুন টেবিল তৈরি হতো।

🧠 Django Internal Behaviour:
Django যখন proxy = True দেখে, তখন এটি ওই মডেলের জন্য ModelBase মেটাক্লাসকে বলে যে এটি Proxy Model। ফলে Django এই মডেলের জন্য কোনো নতুন টেবিল তৈরি করে না, বরং প্যারেন্টের টেবিলই ব্যবহার করে।

───────────
📝 Line 29-32-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: Meta – 📦 মেটা ক্লাস
Word 3: proxy – 🔑 Proxy অ্যাট্রিবিউট
Word 4: = True – ✅ সত্য (Proxy Model)
Word 5: ordering – 📊 অর্ডারিং অ্যাট্রিবিউট
Word 6: = ['-created_at'] – 📊 নতুন তৈরি প্রথমে

───────────────────────────────────────────────────────────────────────

📌 Line 34-37: def publish(self): pass
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: প্যারেন্টের publish() মেথড ওভাররাইড করা। যেহেতু এটি ইতিমধ্যে প্রকাশিত পোস্ট, তাই publish করলে কিছু হয় না।

⚙️ এই লাইন কী করে:

· প্যারেন্টের publish() মেথড ওভাররাইড করে
· pass – কিছু করে না (ইতিমধ্যে প্রকাশিত)

⚠️ এই লাইন না থাকলে: প্যারেন্টের publish() মেথড চালু থাকত, যা অপ্রয়োজনীয়।

───────────────────────────────────────────────────────────────────────

📌 Line 39-41: def get_share_url(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Proxy Model-এ নতুন মেথড যোগ করা, যা প্যারেন্টে নেই।

⚙️ এই লাইন কী করে:

· get_share_url মেথড ডিফাইন করে
· পোস্টের শেয়ারেবল URL তৈরি করে
· শুধু PublishedPost-এ পাওয়া যায়

⚠️ এই লাইন না থাকলে: শেয়ার URL তৈরি করার জন্য আলাদা হেল্পার ফাংশন লিখতে হতো।

───────────
📝 Line 39-41-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন কীওয়ার্ড
Word 2: get_share_url – 📛 মেথডের নাম
Word 3: return – 🔄 রিটার্ন
Word 4: f"https://example.com/posts/{self.id}/" – 🔗 শেয়ার URL

───────────────────────────────────────────────────────────────────────

📌 Line 43-44: def __str__(self): return f"📌 {self.title} (Published)"
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Proxy Model-এর স্ট্রিং রিপ্রেজেন্টেশন পরিবর্তন করা।

───────────

📌 Line 46-47: class DraftPost(Post):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: DraftPost নামের আরেকটি Proxy Model ডিফাইন করা।

───────────

📌 Line 48-51: class Meta: proxy = True; ordering = ['created_at']
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Proxy Model চিহ্নিত করা ও ভিন্ন অর্ডারিং (পুরাতন প্রথমে) সেট করা।

───────────

📌 Line 53-56: def publish(self): self.is_published = True; self.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Draft পোস্ট publish করার মেথড। প্যারেন্টের publish() মেথডই ব্যবহার করা যায়, কিন্তু এখানে স্পষ্টভাবে ডিফাইন করা হয়েছে।

───────────

📌 Line 58-61: def save_draft(self): self.is_published = False; self.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Draft হিসেবে সংরক্ষণ করার মেথড (নতুন মেথড)।

───────────

📌 Line 63-64: def __str__(self): return f"📝 {self.title} (Draft)"
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: DraftPost-এর স্ট্রিং রিপ্রেজেন্টেশন পরিবর্তন।

───────────

৯৬.৩ Proxy Model-এর ডেটাবেস আচরণ

৯৬.৩.১ 🗄️ ডেটাবেস টেবিল তৈরি

যখন আমরা python manage.py makemigrations এবং python manage.py migrate চালাই:

```sql
-- ✅ শুধু Post টেবিল তৈরি হয়
CREATE TABLE blog_post (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    title varchar(200) NOT NULL,
    content text NOT NULL,
    created_at datetime NOT NULL,
    is_published bool NOT NULL
);

-- ❌ PublishedPost-এর জন্য কোনো টেবিল তৈরি হয় না!
-- ❌ DraftPost-এর জন্য কোনো টেবিল তৈরি হয় না!
-- ⚠️ কারণ এগুলো Proxy Model
```

---

৯৬.৩.২ 📊 Proxy Model-এর ডেটাবেস আচরণের চিত্র

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                     🗄️ blog_post টেবিল                             │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ id │ title          │ content    │ created_at │ is_published │  │
│  ├────┼────────────────┼────────────┼────────────┼──────────────┤  │
│  │ 1  │ "First Post"   │ "Content"  │ 2026-03-07 │ True         │  │
│  │ 2  │ "Second Post"  │ "Content"  │ 2026-03-06 │ False        │  │
│  │ 3  │ "Third Post"   │ "Content"  │ 2026-03-05 │ True         │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐ ┌───────────────────┐ ┌───────────────────┐
│   Post        │ │   PublishedPost   │ │   DraftPost       │
│ (Original)    │ │   (Proxy Model)   │ │   (Proxy Model)   │
├───────────────┤ ├───────────────────┤ ├───────────────────┤
│ 📋 title      │ │ 📋 title          │ │ 📋 title          │
│ 📋 content    │ │ 📋 content        │ │ 📋 content        │
│ 📋 created_at │ │ 📋 created_at     │ │ 📋 created_at     │
│ 📋 is_published│ │ 📋 is_published   │ │ 📋 is_published   │
├───────────────┤ ├───────────────────┤ ├───────────────────┤
│ ⚙️ publish()  │ │ ⚙️ publish()      │ │ ⚙️ publish()      │
│ ⚙️ get_summary│ │ ⚙️ get_share_url  │ │ ⚙️ save_draft()   │
│ 🔄 ordering   │ │ 🔄 ordering:      │ │ 🔄 ordering:      │
│   (default)   │ │   ['-created_at'] │ │   ['created_at']  │
└───────────────┘ └───────────────────┘ └───────────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                    🗄️ একই টেবিল ব্যবহার করে
                    (blog_post)
```

---

৯৬.৪ Proxy Model-এ ফিল্ড যোগ করা যায় না

৯৬.৪.১ ❌ কেন ফিল্ড যোগ করা যায় না?

Proxy Model নতুন টেবিল তৈরি করে না, তাই নতুন ফিল্ড সংরক্ষণের জায়গা নেই। যদি আপনি Proxy Model-এ ফিল্ড যোগ করার চেষ্টা করেন, তাহলে Django ত্রুটি দেয়।

```python
class PublishedPost(Post):
    # ❌ এটি কাজ করবে না!
    share_count = models.IntegerField(default=0)
    
    class Meta:
        proxy = True

# 🚫 ত্রুটি: Proxy model 'PublishedPost' contains model fields
```

───────────────────────────────────────────────────────────────────────

📖 ত্রুটির ব্যাখ্যা:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 ত্রুটির কারণ: Proxy Model নতুন টেবিল তৈরি করে না, তাই নতুন ফিল্ডের জন্য ডেটাবেসে কোনো কলাম নেই।

⚙️ সমাধান: নতুন ফিল্ড যোগ করতে চাইলে Abstract Model বা Multi-table Inheritance ব্যবহার করুন।

✅ সঠিক পদ্ধতি (Abstract Model):

```python
class BasePost(models.Model):
    title = models.CharField(max_length=200)
    # ... অন্যান্য ফিল্ড
    class Meta:
        abstract = True

class PublishedPost(BasePost):
    # ✅ নতুন ফিল্ড যোগ করা যায়
    share_count = models.IntegerField(default=0)
```

✅ সঠিক পদ্ধতি (Multi-table Inheritance):

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    # ... অন্যান্য ফিল্ড

class PublishedPost(Post):
    # ✅ নতুন ফিল্ড যোগ করা যায়
    share_count = models.IntegerField(default=0)
    # ⚠️ কিন্তু নতুন টেবিল তৈরি হবে
```

---

৯৬.৫ Proxy Model-এ কাস্টম ম্যানেজার

৯৬.৫.১ 🧩 কাস্টম ম্যানেজার তৈরি

Proxy Model-এর সবচেয়ে শক্তিশালী ফিচার হলো কাস্টম ম্যানেজার ব্যবহার করা। এটি আপনাকে ডেটা ফিল্টার করে ভিন্ন কোয়েরি সেট প্রদান করতে সাহায্য করে।

```python
# models.py
from django.db import models

class PublishedPostManager(models.Manager):
    """📌 Custom manager for published posts only."""
    def get_queryset(self):
        """🔍 Return only published posts."""
        return super().get_queryset().filter(is_published=True)
    
    def recent(self, days=7):
        """🆕 Return published posts from the last N days."""
        from django.utils import timezone
        from datetime import timedelta
        cutoff = timezone.now() - timedelta(days=days)
        return self.get_queryset().filter(created_at__gte=cutoff)

class DraftPostManager(models.Manager):
    """📝 Custom manager for draft posts only."""
    def get_queryset(self):
        """🔍 Return only draft posts."""
        return super().get_queryset().filter(is_published=False)
    
    def older_than(self, days=30):
        """📅 Return draft posts older than N days."""
        from django.utils import timezone
        from datetime import timedelta
        cutoff = timezone.now() - timedelta(days=days)
        return self.get_queryset().filter(created_at__lte=cutoff)

class Post(models.Model):
    """📝 Original Post model."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    is_published = models.BooleanField(default=False)
    
    objects = models.Manager()  # 📌 ডিফল্ট ম্যানেজার
    
    def __str__(self):
        return self.title

class PublishedPost(Post):
    """
    📌 Proxy Model for published posts.
    🔄 Uses custom manager to filter only published posts.
    """
    objects = PublishedPostManager()  # 🧩 কাস্টম ম্যানেজার
    
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def __str__(self):
        return f"📌 {self.title} (Published)"

class DraftPost(Post):
    """
    📝 Proxy Model for draft posts.
    🔄 Uses custom manager to filter only draft posts.
    """
    objects = DraftPostManager()  # 🧩 কাস্টম ম্যানেজার
    
    class Meta:
        proxy = True
        ordering = ['created_at']
    
    def __str__(self):
        return f"📝 {self.title} (Draft)"
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 5-7: class PublishedPostManager(models.Manager):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: PublishedPostManager নামের একটি কাস্টম ম্যানেজার তৈরি করা।

⚙️ এই লাইন কী করে:

· models.Manager থেকে ইনহেরিট করে
· get_queryset() ওভাররাইড করে ফিল্টার যোগ করে
· recent() মেথড যোগ করে

───────────
📝 Line 5-7-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: PublishedPostManager – 📛 ম্যানেজারের নাম
Word 3: (models.Manager) – 🧬 ইনহেরিটেন্স

───────────────────────────────────────────────────────────────────────

📌 Line 8-10: def get_queryset(self): return super().get_queryset().filter(is_published=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: শুধু প্রকাশিত পোস্ট ফিল্টার করে রিটার্ন করা।

⚙️ এই লাইন কী করে:

· super().get_queryset() – প্যারেন্টের কোয়েরি সেট পায়
· .filter(is_published=True) – শুধু প্রকাশিত পোস্ট ফিল্টার করে
· ফিল্টার করা কোয়েরি সেট রিটার্ন করে

⚠️ এই লাইন না থাকলে: সব পোস্ট দেখাত (ফিল্টার হতো না)

───────────
📝 Line 8-10-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন কীওয়ার্ড
Word 2: get_queryset – 📛 মেথডের নাম
Word 3: super() – 🧬 প্যারেন্ট ক্লাস
Word 4: .filter(is_published=True) – 🔍 ফিল্টার: প্রকাশিত

───────────────────────────────────────────────────────────────────────

📌 Line 12-16: def recent(self, days=7):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: গত N দিনের প্রকাশিত পোস্ট ফিল্টার করা।

⚙️ এই লাইন কী করে:

· days প্যারামিটার (ডিফল্ট 7)
· কাটঅফ টাইম হিসাব করে
· created_at__gte=cutoff – কাটঅফের পরের পোস্ট ফিল্টার করে

───────────
📝 Line 12-16-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন কীওয়ার্ড
Word 2: recent – 📛 মেথডের নাম
Word 3: (self, days=7) – ⚙️ প্যারামিটার (ডিফল্ট 7)
Word 4: from django.utils import timezone – ⏱️ টাইমজোন ইম্পোর্ট
Word 5: cutoff = timezone.now() - timedelta(days=days) – 📅 কাটঅফ সময়
Word 6: return self.get_queryset().filter(created_at__gte=cutoff) – 🔍 ফিল্টার

───────────────────────────────────────────────────────────────────────

📌 Line 18-20: class DraftPostManager(models.Manager):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: DraftPostManager নামের আরেকটি কাস্টম ম্যানেজার তৈরি করা।

───────────

📌 Line 21-23: def get_queryset(self): return super().get_queryset().filter(is_published=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: শুধু খসড়া (draft) পোস্ট ফিল্টার করে রিটার্ন করা।

───────────

📌 Line 25-29: def older_than(self, days=30):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: N দিনের বেশি পুরানো draft পোস্ট ফিল্টার করা।

───────────

📌 Line 31-39: class Post(models.Model):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: মূল Post মডেল ডিফাইন করা।

Line 37: objects = models.Manager() – 📌 ডিফল্ট ম্যানেজার

───────────

📌 Line 41-50: class PublishedPost(Post):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: PublishedPost Proxy Model ডিফাইন করা।

Line 43: objects = PublishedPostManager() – 🧩 কাস্টম ম্যানেজার অ্যাসাইন

───────────────────────────────────────────────────────────────────────

৯৬.৫.২ 🧩 কাস্টম ম্যানেজার ব্যবহার

```python
# ✅ PublishedPost-এর সব পোস্ট স্বয়ংক্রিয়ভাবে ফিল্টার হয়
published_posts = PublishedPost.objects.all()
# 🔍 শুধু is_published=True পোস্ট

# ✅ recent() মেথড ব্যবহার
recent_posts = PublishedPost.objects.recent(days=7)
# 🔍 গত ৭ দিনের প্রকাশিত পোস্ট

# ✅ DraftPost-এর সব পোস্ট স্বয়ংক্রিয়ভাবে ফিল্টার হয়
draft_posts = DraftPost.objects.all()
# 🔍 শুধু is_published=False পোস্ট

# ✅ older_than() মেথড ব্যবহার
old_drafts = DraftPost.objects.older_than(days=30)
# 🔍 ৩০ দিনের বেশি পুরানো draft পোস্ট

# ⚠️ Post.objects.all() সব পোস্ট দেখায় (ফিল্টার ছাড়া)
all_posts = Post.objects.all()
# 🔍 সব পোস্ট (প্রকাশিত + খসড়া)
```

---

৯৬.৬ Proxy Model-এ ডিফল্ট অর্ডারিং পরিবর্তন

৯৬.৬.১ 📊 অর্ডারিং পরিবর্তনের উদাহরণ

```python
class Post(models.Model):
    """📝 Original Post model."""
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)
    priority = models.IntegerField(default=0)
    
    class Meta:
        ordering = ['-created_at']  # 📊 ডিফল্ট: নতুন প্রথমে

class HighPriorityPost(Post):
    """⭐ Proxy Model for high priority posts."""
    class Meta:
        proxy = True
        ordering = ['-priority', 'created_at']  # 📊 প্রায়োরিটি অনুযায়ী

class LowPriorityPost(Post):
    """📉 Proxy Model for low priority posts."""
    class Meta:
        proxy = True
        ordering = ['priority', 'created_at']  # 📊 কম প্রায়োরিটি প্রথমে

# ব্যবহার:
all_posts = Post.objects.all()                # 📊 নতুন প্রথমে
high_priority = HighPriorityPost.objects.all()  # 📊 প্রায়োরিটি অনুযায়ী (উচ্চ প্রথমে)
low_priority = LowPriorityPost.objects.all()    # 📊 প্রায়োরিটি অনুযায়ী (নিম্ন প্রথমে)
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-6: class Post(models.Model):

· ordering = ['-created_at'] – নতুন তৈরি প্রথমে

📌 Line 8-12: class HighPriorityPost(Post):

· proxy = True – Proxy Model
· ordering = ['-priority', 'created_at'] – উচ্চ প্রায়োরিটি প্রথমে, তারপর created_at

📌 Line 14-18: class LowPriorityPost(Post):

· proxy = True – Proxy Model
· ordering = ['priority', 'created_at'] – নিম্ন প্রায়োরিটি প্রথমে, তারপর created_at

───────────────────────────────────────────────────────────────────────

৯৬.৭ Proxy Model-এ মেথড যোগ ও ওভাররাইড

৯৬.৭.১ ⚙️ মেথড ওভাররাইড

```python
class Post(models.Model):
    """📝 Original Post model."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    
    def get_display_text(self):
        """📄 Get display text for the post."""
        return self.title
    
    def publish(self):
        """📤 Publish the post."""
        self.is_published = True
        self.save()

class PublishedPost(Post):
    """📌 Proxy Model for published posts."""
    class Meta:
        proxy = True
    
    def get_display_text(self):
        """📄 Override: add published badge."""
        return f"📌 {self.title} (Published)"
    
    def publish(self):
        """📤 Override: already published, do nothing."""
        pass  # ইতিমধ্যে প্রকাশিত

class DraftPost(Post):
    """📝 Proxy Model for draft posts."""
    class Meta:
        proxy = True
    
    def get_display_text(self):
        """📄 Override: add draft badge."""
        return f"📝 {self.title} (Draft)"
    
    def publish(self):
        """📤 Override: publish the draft."""
        self.is_published = True
        self.save()
        return "Post published successfully!"

# ব্যবহার:
post = Post.objects.get(id=1)
print(post.get_display_text())  # "My Post"

published = PublishedPost.objects.get(id=1)
print(published.get_display_text())  # "📌 My Post (Published)"

draft = DraftPost.objects.get(id=2)
print(draft.get_display_text())  # "📝 My Draft (Draft)"
```

───────────

৯৬.৭.২ 🆕 নতুন মেথড যোগ

```python
class Post(models.Model):
    """📝 Original Post model."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

class PublishedPost(Post):
    """📌 Proxy Model with additional methods."""
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def get_share_url(self):
        """🔗 Generate shareable URL."""
        return f"https://example.com/posts/{self.id}/"
    
    def get_word_count(self):
        """📊 Count words in content."""
        return len(self.content.split())
    
    def is_recent(self, days=7):
        """🆕 Check if post is recent."""
        from django.utils import timezone
        from datetime import timedelta
        return (timezone.now() - self.created_at) <= timedelta(days=days)
    
    def get_summary(self, length=100):
        """📄 Get summary of content."""
        if len(self.content) <= length:
            return self.content
        return self.content[:length] + '...'

# ব্যবহার:
post = PublishedPost.objects.get(id=1)
print(post.get_share_url())     # 🔗 "https://example.com/posts/1/"
print(post.get_word_count())    # 📊 250
print(post.is_recent())         # ✅ True
print(post.get_summary(50))     # 📄 "First 50 characters..."
```

───────────

৯৬.৮ Proxy Model-এর ব্যবহার ক্ষেত্র

৯৬.৮.১ 📊 ডেটা সেগ্রিগেশন (Data Segregation)

```python
class Task(models.Model):
    """📋 Task model."""
    title = models.CharField(max_length=200)
    completed = models.BooleanField(default=False)
    priority = models.IntegerField(default=0)
    due_date = models.DateField(null=True, blank=True)
    
    def __str__(self):
        return self.title

class CompletedTask(Task):
    """✅ Proxy Model for completed tasks."""
    class Meta:
        proxy = True
        ordering = ['-due_date']
    
    def mark_incomplete(self):
        """🔄 Mark as incomplete."""
        self.completed = False
        self.save()

class PendingTask(Task):
    """⏳ Proxy Model for pending tasks."""
    class Meta:
        proxy = True
        ordering = ['priority', 'due_date']
    
    def mark_complete(self):
        """✅ Mark as complete."""
        self.completed = True
        self.save()
    
    def is_overdue(self):
        """⏰ Check if task is overdue."""
        from django.utils import timezone
        return self.due_date and self.due_date < timezone.now().date()

class HighPriorityTask(Task):
    """⭐ Proxy Model for high priority tasks."""
    class Meta:
        proxy = True
        ordering = ['-priority', 'due_date']
    
    def escalate(self):
        """📈 Increase priority."""
        self.priority += 1
        self.save()
```

───────────

৯৬.৮.২ 🏢 মাল্টি-টেন্যান্ট অ্যাপ্লিকেশন

```python
class User(models.Model):
    """👤 User model."""
    username = models.CharField(max_length=150)
    email = models.EmailField()
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)

class ActiveUser(User):
    """🟢 Proxy Model for active users only."""
    class Meta:
        proxy = True
        ordering = ['username']
    
    def send_welcome_email(self):
        """📧 Send welcome email."""
        # ইমেইল পাঠানোর লজিক
        pass

class AdminUser(User):
    """🔧 Proxy Model for admin users."""
    class Meta:
        proxy = True
        ordering = ['username']
    
    def get_admin_url(self):
        """🔗 Get admin URL."""
        return f"/admin/users/{self.id}/"
    
    def has_permission(self, permission):
        """🔐 Check if user has specific permission."""
        # পারমিশন চেক করার লজিক
        return True

class StaffUser(User):
    """👔 Proxy Model for staff users."""
    class Meta:
        proxy = True
    
    def get_dashboard_url(self):
        """📊 Get staff dashboard URL."""
        return f"/staff/dashboard/{self.id}/"
```

───────────

৯৬.৮.৩ 🔄 ভিন্ন ভিন্ন ইন্টারফেস

```python
class Product(models.Model):
    """📦 Product model."""
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField()
    is_active = models.BooleanField(default=True)

class ActiveProduct(Product):
    """🟢 Proxy Model for active products."""
    class Meta:
        proxy = True
    
    def is_in_stock(self):
        """📦 Check if product is in stock."""
        return self.stock > 0
    
    def get_discounted_price(self, discount_percent):
        """🏷️ Calculate discounted price."""
        return self.price * (1 - discount_percent / 100)

class OutOfStockProduct(Product):
    """🚫 Proxy Model for out of stock products."""
    class Meta:
        proxy = True
    
    def restock(self, quantity):
        """📦 Restock product."""
        self.stock += quantity
        self.save()
    
    def get_restock_message(self):
        """📧 Get restock notification message."""
        return f"Product '{self.name}' is out of stock. Please restock."

class FeaturedProduct(Product):
    """⭐ Proxy Model for featured products."""
    class Meta:
        proxy = True
        ordering = ['-price']
    
    def get_featured_badge(self):
        """🏷️ Get featured badge HTML."""
        return "<span class='badge'>⭐ Featured</span>"
```

───────────

৯৬.৯ Proxy Model-এর সাধারণ ভুল ও সমাধান

❌ ভুল 🧐 কারণ ✅ সমাধান
Proxy Model-এ ফিল্ড যোগ নতুন টেবিল তৈরি হয় না Abstract বা Multi-table ব্যবহার করুন
proxy = True ভুলে যাওয়া Proxy না হয়ে সাধারণ মডেল হয় Meta-তে proxy = True যোগ করুন
একাধিক Proxy Model-এ কনফ্লিক্ট একই ম্যানেজার ওভাররাইড আলাদা ম্যানেজার ব্যবহার করুন
__str__ না ওভাররাইড ভিন্ন আচরণ দেখা যায় না __str__ ওভাররাইড করুন
ম্যানেজার চেইনিং ভুল ম্যানেজার রিটার্ন টাইপ সঠিকভাবে চেইন করুন
প্যারেন্ট মডেল পরিবর্তন Proxy Model-এ প্রভাব পড়ে প্যারেন্ট পরিবর্তনের সময় সতর্ক থাকুন

---

৯৬.১০ Skillion প্রজেক্টে Proxy Model-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Proxy Model-এর ব্যবহার:

```python
# courses/models.py
from django.db import models

class Course(models.Model):
    """📚 Course model."""
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_published = models.BooleanField(default=False)
    is_featured = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    students_count = models.IntegerField(default=0)
    
    def __str__(self):
        return self.title
    
    def publish(self):
        self.is_published = True
        self.save()
    
    def get_enrollment_count(self):
        return self.enrollment_set.count()

class PublishedCourseManager(models.Manager):
    """📌 Manager for published courses only."""
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)
    
    def recent(self, days=30):
        from django.utils import timezone
        from datetime import timedelta
        cutoff = timezone.now() - timedelta(days=days)
        return self.get_queryset().filter(created_at__gte=cutoff)

class FeaturedCourseManager(models.Manager):
    """⭐ Manager for featured courses only."""
    def get_queryset(self):
        return super().get_queryset().filter(is_featured=True, is_published=True)

class PublishedCourse(Course):
    """📌 Proxy Model for published courses."""
    objects = PublishedCourseManager()
    
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def get_enrollment_url(self):
        return f"/courses/{self.id}/enroll/"
    
    def __str__(self):
        return f"📌 {self.title} (Published)"

class FeaturedCourse(Course):
    """⭐ Proxy Model for featured courses."""
    objects = FeaturedCourseManager()
    
    class Meta:
        proxy = True
        ordering = ['-students_count']
    
    def get_featured_badge(self):
        return "⭐ Featured"
    
    def get_discounted_price(self, discount_percent):
        return self.price * (1 - discount_percent / 100)
    
    def __str__(self):
        return f"⭐ {self.title} (Featured)"

class DraftCourseManager(models.Manager):
    """📝 Manager for draft courses only."""
    def get_queryset(self):
        return super().get_queryset().filter(is_published=False)

class DraftCourse(Course):
    """📝 Proxy Model for draft courses."""
    objects = DraftCourseManager()
    
    class Meta:
        proxy = True
        ordering = ['created_at']
    
    def publish_now(self):
        self.is_published = True
        self.save()
        return f"Course '{self.title}' published successfully!"
    
    def __str__(self):
        return f"📝 {self.title} (Draft)"

# views.py
def course_list(request):
    """📋 View to list all courses."""
    published_courses = PublishedCourse.objects.all()
    featured_courses = FeaturedCourse.objects.all()
    recent_published = PublishedCourse.objects.recent(days=7)
    draft_courses = DraftCourse.objects.all()
    
    context = {
        'published': published_courses,
        'featured': featured_courses,
        'recent': recent_published,
        'drafts': draft_courses,
    }
    return render(request, 'courses/list.html', context)

# admin.py
from django.contrib import admin

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    list_display = ['title', 'is_published', 'is_featured', 'created_at']
    list_filter = ['is_published', 'is_featured']

@admin.register(PublishedCourse)
class PublishedCourseAdmin(admin.ModelAdmin):
    list_display = ['title', 'created_at', 'students_count']
    list_filter = ['created_at']
    
    def get_queryset(self, request):
        return PublishedCourse.objects.all()
```

───────────

📝 সারাংশ (Summary)

• 🎯 Proxy Model হলো বিদ্যমান মডেলের জন্য ভিন্ন ইন্টারফেস, কিন্তু নতুন টেবিল তৈরি করে না
• 🔑 proxy = True সেট করে Proxy Model তৈরি করা হয়
• 📋 Proxy Model-এ নতুন ফিল্ড যোগ করা যায় না
• ⚙️ Proxy Model-এ নতুন মেথড যোগ ও ওভাররাইড করা যায়
• 🧩 Proxy Model-এ কাস্টম ম্যানেজার ব্যবহার করা যায়
• 📊 Proxy Model-এ ডিফল্ট অর্ডারিং পরিবর্তন করা যায়
• 🔄 Proxy Model একই ডেটাবেস টেবিল ব্যবহার করে
• 🆚 Proxy Model পারফরম্যান্সে দ্রুত, কারণ JOIN বা নতুন টেবিলের ওভারহেড নেই
• 📋 সাধারণ ব্যবহার: ডেটা সেগ্রিগেশন, মাল্টি-টেন্যান্ট, ভিন্ন ইন্টারফেস

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ Proxy Model-এ ফিল্ড যোগ করা – নতুন টেবিল তৈরি হয় না। ✅ সমাধান: Abstract বা Multi-table ব্যবহার করুন।

২. ❌ proxy = True ভুলে যাওয়া – Proxy না হয়ে সাধারণ মডেল হয়। ✅ সমাধান: Meta-তে proxy = True যোগ করুন।

৩. ❌ একাধিক Proxy Model-এ ম্যানেজার কনফ্লিক্ট – একই ম্যানেজার ওভাররাইড। ✅ সমাধান: আলাদা ম্যানেজার ব্যবহার করুন।

৪. ❌ __str__ না ওভাররাইড – ভিন্ন আচরণ দেখা যায় না। ✅ সমাধান: __str__ ওভাররাইড করুন।

৫. ❌ প্যারেন্ট মডেল পরিবর্তন – Proxy Model-এ প্রভাব পড়ে। ✅ সমাধান: প্যারেন্ট পরিবর্তনের সময় সতর্ক থাকুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📌 কাস্টম ম্যানেজার ব্যবহার করুন:

```python
class PublishedPostManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)
```

২. 📊 ভিন্ন অর্ডারিং সেট করুন:

```python
class Meta:
    proxy = True
    ordering = ['-created_at']
```

৩. 🆕 নতুন মেথড যোগ করুন:

```python
def get_share_url(self):
    return f"https://example.com/posts/{self.id}/"
```

৪. 📛 __str__ ওভাররাইড করুন:

```python
def __str__(self):
    return f"📌 {self.title} (Published)"
```

৫. 🧩 ম্যানেজার চেইনিং ব্যবহার করুন:

```python
recent_published = PublishedPost.objects.recent(days=7).filter(title__icontains='django')
```

───────────

🏋️ ব্যায়াম (Exercises)

১. 📌 একটি PublishedPost Proxy Model তৈরি করুন যা শুধু প্রকাশিত পোস্ট দেখায়।

```python
class PublishedPost(Post):
    class Meta:
        proxy = True
```

২. 🧩 কাস্টম ম্যানেজার ব্যবহার করে DraftPost তৈরি করুন যা শুধু draft পোস্ট ফিল্টার করে।

```python
class DraftPostManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=False)
```

৩. 📊 ভিন্ন অর্ডারিং সহ RecentPost Proxy Model তৈরি করুন।

```python
class RecentPost(Post):
    class Meta:
        proxy = True
        ordering = ['-created_at']
```

৪. 🆕 নতুন মেথড যোগ করুন get_summary() যা কন্টেন্টের সারাংশ তৈরি করে।

```python
def get_summary(self, length=100):
    return self.content[:length] + '...'
```

৫. 📛 __str__ ওভাররাইড করুন Proxy Model-এ ভিন্ন স্ট্রিং রিপ্রেজেন্টেশন দিন।

```python
def __str__(self):
    return f"📌 {self.title} (Published)"
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📚 কন্টেন্ট ম্যানেজমেন্ট সিস্টেম

```python
# models.py
from django.db import models

# 1️⃣ মূল মডেল
class Content(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    category = models.CharField(max_length=100, blank=True)
    
    def __str__(self):
        return self.title
    
    def publish(self):
        self.is_published = True
        self.save()
    
    def view_count(self):
        self.views += 1
        self.save()

# 2️⃣ কাস্টম ম্যানেজার
class PublishedContentManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)
    
    def by_category(self, category):
        return self.get_queryset().filter(category=category)
    
    def popular(self, min_views=100):
        return self.get_queryset().filter(views__gte=min_views)

class DraftContentManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=False)

# 3️⃣ Proxy Models
class PublishedContent(Content):
    objects = PublishedContentManager()
    
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def get_share_url(self):
        return f"/content/{self.id}/"
    
    def get_summary(self, length=150):
        return self.content[:length] + '...'
    
    def __str__(self):
        return f"📌 {self.title} (Published)"

class DraftContent(Content):
    objects = DraftContentManager()
    
    class Meta:
        proxy = True
        ordering = ['created_at']
    
    def publish_now(self):
        self.publish()
        return f"'{self.title}' published!"
    
    def __str__(self):
        return f"📝 {self.title} (Draft)"

class PopularContent(Content):
    objects = PublishedContentManager().popular(min_views=50)
    
    class Meta:
        proxy = True
        ordering = ['-views']
    
    def get_popularity_badge(self):
        if self.views > 1000:
            return "🔥 Hot!"
        elif self.views > 500:
            return "⭐ Popular"
        return "📈 Trending"
    
    def __str__(self):
        return f"🔥 {self.title} ({self.views} views)"

# 4️⃣ ব্যবহার
# views.py
def content_list(request):
    published = PublishedContent.objects.all()
    drafts = DraftContent.objects.all()
    popular = PopularContent.objects.all()
    tech_posts = PublishedContent.objects.by_category('Technology')
    
    context = {
        'published': published,
        'drafts': drafts,
        'popular': popular,
        'tech_posts': tech_posts,
    }
    return render(request, 'content/list.html', context)
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔍 Proxy Model এবং Abstract Model-এর মধ্যে প্রধান পার্থক্য কী?

উত্তর:

· Proxy Model নতুন টেবিল তৈরি করে না, প্যারেন্টের টেবিলই ব্যবহার করে। এতে নতুন ফিল্ড যোগ করা যায় না, শুধু আচরণ পরিবর্তন করা যায়।
· Abstract Model-এর জন্যও নতুন টেবিল তৈরি হয় না, কিন্তু চাইল্ড মডেলের টেবিলে প্যারেন্টের ফিল্ড থাকে। এতে নতুন ফিল্ড যোগ করা যায়।

---

প্রশ্ন ২: 🔑 Proxy Model তৈরি করতে কী করতে হবে?

উত্তর: class Meta-তে proxy = True সেট করতে হবে।

```python
class MyProxyModel(MyModel):
    class Meta:
        proxy = True
```

---

প্রশ্ন ৩: 📋 Proxy Model-এ নতুন ফিল্ড যোগ করা যায় না কেন?

উত্তর: Proxy Model নতুন টেবিল তৈরি করে না, তাই নতুন ফিল্ড সংরক্ষণের জায়গা নেই। এটি প্যারেন্টের টেবিলই ব্যবহার করে।

---

প্রশ্ন ৪: 🧩 Proxy Model-এ কাস্টম ম্যানেজার কীভাবে ব্যবহার করবেন?

উত্তর: Proxy Model-এ objects = CustomManager() অ্যাসাইন করে কাস্টম ম্যানেজার ব্যবহার করা যায়।

```python
class PublishedPost(Post):
    objects = PublishedPostManager()
    class Meta:
        proxy = True
```

---

প্রশ্ন ৫: 📊 Proxy Model-এ ডিফল্ট অর্ডারিং কীভাবে পরিবর্তন করবেন?

উত্তর: Meta ক্লাসে ordering অ্যাট্রিবিউট সেট করে।

```python
class Meta:
    proxy = True
    ordering = ['-created_at']
```

---

প্রশ্ন ৬: ⚙️ Proxy Model-এ মেথড ওভাররাইড করা যায়?

উত্তর: হ্যাঁ, যায়। প্যারেন্টের মেথড ওভাররাইড করে ভিন্ন আচরণ প্রদান করা যায়।

---

প্রশ্ন ৭: 🆚 Proxy Model এবং Multi-table Inheritance-এর মধ্যে পার্থক্য কী?

উত্তর:

· Proxy Model নতুন টেবিল তৈরি করে না, শুধু আচরণ পরিবর্তন করে। JOIN প্রয়োজন হয় না।
· Multi-table Inheritance নতুন টেবিল তৈরি করে এবং JOIN-এর মাধ্যমে সম্পর্কিত হয়। ফিল্ড যোগ করা যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ৯৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯৭-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই