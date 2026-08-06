━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০০: Custom Signals
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Django-র বিল্ট-ইন Signals (pre_save, post_save, pre_delete, post_delete, m2m_changed) সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django-র সবচেয়ে শক্তিশালী এবং নমনীয় ফিচারগুলোর একটি—Custom Signals—সম্পর্কে জানবো। Custom Signals আপনাকে আপনার নিজস্ব ইভেন্ট তৈরি করতে দেয়, যা আপনার অ্যাপ্লিকেশনের বিভিন্ন অংশকে আলগাভাবে সংযুক্ত (loosely coupled) রাখতে সাহায্য করে। এই অধ্যায়ে আমরা Custom Signals-এর প্রতিটি দিক, প্রতিটি কনসেপ্ট, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Custom Signals কী এবং কেন এটি অপরিহার্য
• 🏗️ Signal ক্লাস তৈরি করার সম্পূর্ণ পদ্ধতি
• 📨 Signal ডিক্লেয়ার ও ডিসপ্যাচ করা
• 📋 Signal Receiver তৈরি ও রেজিস্টার
• 🔗 Signal সংযোগ করার পদ্ধতি (decorator ও manual)
• 📊 Signal-এ ডেটা পাস করা (arguments)
• 🔄 Signal-এর Execution Order নিয়ন্ত্রণ
• 🧩 Signal-এর ব্যবহার ক্ষেত্র (ইভেন্ট-ড্রiven আর্কিটেকচার)
• ⚠️ Custom Signals-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Custom Signals-এর ব্যবহারিক প্রয়োগ

───────────

১০০.১ Custom Signals-এর পরিচয়

১০০.১.১ 🔍 Custom Signals কী?

Custom Signals হলো Django-র Signal ফ্রেমওয়ার্ক ব্যবহার করে ডেভেলপারের তৈরি করা নিজস্ব Signal। Django বিল্ট-ইন Signals (যেমন pre_save, post_save) ছাড়াও আপনি আপনার অ্যাপ্লিকেশনের প্রয়োজন অনুযায়ী নতুন Signal তৈরি করতে পারেন। এটি একটি ইভেন্ট-ড্রiven কমিউনিকেশন সিস্টেম যা অ্যাপ্লিকেশনের বিভিন্ন অংশকে আলগাভাবে সংযুক্ত রাখে।

সহজ ভাষায়: Custom Signals হলো আপনার নিজস্ব "কাস্টম নোটিফিকেশন সিস্টেম" —আপনি যখন চান, তখন একটি Signal পাঠান (send) করেন, এবং যারা সেই Signal-এ আগ্রহী (receiver) তারা তা পেয়ে কাজ করে।

---

১০০.১.২ 🎯 Custom Signals কেন ব্যবহার করবেন?

Custom Signals-এর ব্যবহার অপরিসীম, কারণ:

১. 🧩 আলগা সংযোগ (Loosely Coupled) – অ্যাপ্লিকেশনের বিভিন্ন অংশ পরস্পরের থেকে স্বাধীন থাকে।
२. 🔌 প্লাগিন-সদৃশ আর্কিটেকচার – নতুন ফিচার যোগ করা সহজ হয়।
३. 📊 ইভেন্ট-ড্রiven আর্কিটেকচার – নির্দিষ্ট ইভেন্টে স্বয়ংক্রিয়ভাবে কাজ করতে পারে।
४. 🔄 অটোমেশন – ম্যানুয়ালি কাজ করার দরকার নেই।
५. 🧪 টেস্টিং – আলাদা করে টেস্ট করা সহজ হয়।
६. 📦 মডুলারিটি – পৃথক ফিচারগুলো আলাদা মডিউলে ভাগ করা যায়।

---

১০০.১.৩ 📊 বিল্ট-ইন Signals বনাম Custom Signals

বৈশিষ্ট্য বিল্ট-ইন Signals Custom Signals
কে তৈরি করে Django ডেভেলপার
কখন ট্রিগার হয় নির্দিষ্ট ইভেন্টে (সেভ, ডিলিট) ডেভেলপার যখন চায়
উদাহরণ pre_save, post_save order_created, payment_received
Sender নির্দিষ্ট মডেল যেকোনো কিছু (মডেল, ফাংশন, ইত্যাদি)
নমনীয়তা সীমিত সম্পূর্ণ নমনীয়

---

১০০.২ Custom Signal তৈরি করা

১০০.২.১ 🏗️ Signal ডিক্লেয়ার করা

Custom Signal তৈরি করতে প্রথমে একটি Signal অবজেক্ট ডিক্লেয়ার করতে হয়। এটি সাধারণত signals.py ফাইলে করা হয়।

```python
# signals.py
from django.dispatch import Signal

# 📨 1. সাধারণ Signal (কোনো আর্গুমেন্ট ছাড়া)
order_created = Signal()

# 📨 2. আর্গুমেন্টসহ Signal
order_paid = Signal(providing_args=['order_id', 'amount', 'payment_method'])

# 📨 3. একাধিক আর্গুমেন্টসহ Signal
user_registered = Signal(providing_args=['user_id', 'email', 'source'])

# 📨 4. জটিল ডেটাসহ Signal
course_enrolled = Signal(providing_args=['student_id', 'course_id', 'enrollment_date'])
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1: from django.dispatch import Signal
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal ক্লাস ইম্পোর্ট করার জন্য, যা Custom Signal তৈরি করতে ব্যবহার হয়।

⚙️ এই লাইন কী করে:

· django.dispatch থেকে Signal ক্লাস ইম্পোর্ট করে
· Custom Signal তৈরি করার সুযোগ দেয়

───────────
📝 Line 1-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: from – 🔤 মডিউল থেকে ইম্পোর্ট করার কীওয়ার্ড
Word 2: django.dispatch – 📦 Django-র dispatch মডিউল
Word 3: import – 🔤 ইম্পোর্ট কীওয়ার্ড
Word 4: Signal – 🔔 Signal ক্লাস

───────────────────────────────────────────────────────────────────────

📌 Line 4: order_created = Signal()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: order_created নামের একটি Custom Signal ডিক্লেয়ার করা।

⚙️ এই লাইন কী করে:

· Signal ক্লাসের একটি ইনস্ট্যান্স তৈরি করে
· order_created নামে সংরক্ষণ করে
· কোনো আর্গুমেন্ট নেই (শুধু নোটিফিকেশন)

⚠️ এই লাইন না থাকলে: Custom Signal তৈরি হতো না; ইভেন্ট পাঠানো যেত না।

───────────
📝 Line 4-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: order_created – 📛 Signal-এর নাম
Word 2: = – 🔗 অ্যাসাইনমেন্ট অপারেটর
Word 3: Signal() – 🔔 Signal ইনস্ট্যান্স

───────────────────────────────────────────────────────────────────────

📌 Line 7: order_paid = Signal(providing_args=['order_id', 'amount', 'payment_method'])
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: আর্গুমেন্টসহ Custom Signal ডিক্লেয়ার করা।

⚙️ এই লাইন কী করে:

· providing_args প্যারামিটার ব্যবহার করে
· Signal-এর সাথে ডেটা পাস করার জন্য আর্গুমেন্ট ডিফাইন করে
· রিসিভার ফাংশনে এই আর্গুমেন্টগুলো পাওয়া যায়

⚠️ এই লাইন না থাকলে: Signal-এর সাথে ডেটা পাস করা যেত না।

───────────
📝 Line 7-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: order_paid – 📛 Signal-এর নাম
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: Signal – 🔔 Signal ক্লাস
Word 4: (providing_args=['order_id', 'amount', 'payment_method']) – 📋 আর্গুমেন্টের তালিকা

───────────────────────────────────────────────────────────────────────

১০০.৩ Signal পাঠানো (Sending Signals)

১০০.৩.১ 📨 Signal ডিসপ্যাচ করা

Signal তৈরি করার পর, আপনি যেখানে চান সেখানে Signal টি send করতে পারেন। এটি সাধারণত মডেলের মেথড, ভিউ, অথবা যেকোনো ফাংশন থেকে করা হয়।

```python
# models.py
from django.db import models
from .signals import order_created, order_paid, user_registered, course_enrolled

class Order(models.Model):
    """📦 Order model."""
    user = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    total_amount = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20, default='pending')
    created_at = models.DateTimeField(auto_now_add=True)
    paid_at = models.DateTimeField(null=True, blank=True)
    
    def create_order(self):
        """📝 Create a new order and send signal."""
        self.save()
        # 📨 Signal পাঠানো
        order_created.send(
            sender=self.__class__,
            instance=self
        )
        print(f"📨 Order created signal sent for order {self.id}")
    
    def mark_as_paid(self, payment_method):
        """💳 Mark order as paid and send signal."""
        self.status = 'paid'
        self.paid_at = timezone.now()
        self.save()
        # 📨 Signal পাঠানো (আর্গুমেন্টসহ)
        order_paid.send(
            sender=self.__class__,
            order_id=self.id,
            amount=self.total_amount,
            payment_method=payment_method
        )
        print(f"📨 Order paid signal sent for order {self.id}")
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: from .signals import order_created, order_paid
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Custom Signals ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 18: order_created.send(sender=self.__class__, instance=self)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: order_created Signal পাঠানো।

⚙️ এই লাইন কী করে:

· order_created.send() – Signal ডিসপ্যাচ করে
· sender=self.__class__ – সেন্ডার হিসেবে Order ক্লাস পাঠায়
· instance=self – বর্তমান Order ইনস্ট্যান্স পাঠায়

⚠️ এই লাইন না থাকলে: Signal টি কখনো ট্রিগার হতো না।

───────────
📝 Line 18-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: order_created.send – 📨 Signal পাঠানো
Word 2: (sender=self.class – 📤 সেন্ডার (Order ক্লাস)
Word 3: , instance=self) – 📋 ইনস্ট্যান্স (বর্তমান Order)

───────────────────────────────────────────────────────────────────────

📌 Line 24-29: order_paid.send(sender=self.__class__, order_id=self.id, amount=self.total_amount, payment_method=payment_method)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: আর্গুমেন্টসহ order_paid Signal পাঠানো।

⚙️ এই লাইন কী করে:

· order_paid.send() – Signal ডিসপ্যাচ করে
· sender=self.__class__ – সেন্ডার হিসেবে Order ক্লাস
· order_id=self.id – অর্ডার আইডি
· amount=self.total_amount – অর্ডারের পরিমাণ
· payment_method=payment_method – পেমেন্ট মেথড

───────────
📝 Line 24-29-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: order_paid.send – 📨 Signal পাঠানো
Word 2: (sender=self.class – 📤 সেন্ডার
Word 3: , order_id=self.id – 🆔 অর্ডার আইডি
Word 4: , amount=self.total_amount – 💰 পরিমাণ
Word 5: , payment_method=payment_method) – 💳 পেমেন্ট মেথড

───────────────────────────────────────────────────────────────────────

১০০.৪ Signal Receiver তৈরি করা

১০০.৪.১ 📨 Decorator পদ্ধতি (সুপারিশকৃত)

```python
# signals.py (রিসিভার)
from django.dispatch import receiver
from .signals import order_created, order_paid, user_registered
from django.core.mail import send_mail

@receiver(order_created)
def handle_order_created(sender, instance, **kwargs):
    """
    📌 Receiver for order_created signal.
    📧 Send confirmation email when order is created.
    """
    # 1️⃣ অর্ডার তৈরি হওয়ার পর ইমেইল পাঠাই
    subject = f'Order Confirmation - #{instance.id}'
    message = f'Thank you for your order! Your order ID is {instance.id}.'
    recipient = instance.user.email
    
    send_mail(
        subject=subject,
        message=message,
        from_email='noreply@example.com',
        recipient_list=[recipient],
        fail_silently=True,
    )
    print(f"📧 Order confirmation email sent for order {instance.id}")

@receiver(order_paid)
def handle_order_paid(sender, order_id, amount, payment_method, **kwargs):
    """
    📌 Receiver for order_paid signal.
    📧 Send payment confirmation email and update inventory.
    """
    # 1️⃣ পেমেন্ট কনফার্মেশন ইমেইল
    print(f"💳 Order {order_id} paid via {payment_method} for ${amount}")
    
    # 2️⃣ ইনভেন্টরি আপডেট (ঐচ্ছিক)
    # update_inventory(order_id)
    
    # 3️⃣ অ্যাডমিন নোটিফিকেশন (ঐচ্ছিক)
    # notify_admin(order_id, amount)

@receiver(user_registered)
def handle_user_registered(sender, user_id, email, source, **kwargs):
    """
    📌 Receiver for user_registered signal.
    📧 Send welcome email and create default settings.
    """
    print(f"👤 New user registered: {email} from {source}")
    
    # 1️⃣ ওয়েলকাম ইমেইল
    # send_welcome_email(email)
    
    # 2️⃣ ডিফল্ট সেটিংস তৈরি
    # create_default_settings(user_id)
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: from django.dispatch import receiver
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: receiver ডেকোরেটর ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 3-4: from .signals import order_created, order_paid
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Custom Signals ইম্পোর্ট করার জন্য।

───────────────────────────────────────────────────────────────────────

📌 Line 6: @receiver(order_created)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: order_created Signal-এর জন্য রিসিভার রেজিস্টার করা।

⚙️ এই লাইন কী করে:

· @receiver ডেকোরেটর ব্যবহার করে
· order_created Signal-এর জন্য রিসিভার রেজিস্টার করে

⚠️ এই লাইন না থাকলে: Signal রিসিভার রেজিস্টার হতো না; Signal কাজ করত না।

───────────
📝 Line 6-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: @receiver – 📨 ডেকোরেটর (Signal রিসিভার)
Word 2: (order_created) – 🔔 কোন Signal

───────────────────────────────────────────────────────────────────────

📌 Line 7: def handle_order_created(sender, instance, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal হ্যান্ডলার ফাংশন ডিফাইন করা।

⚙️ এই লাইন কী করে:

· sender – কোন সেন্ডার থেকে Signal এসেছে
· instance – যে ইনস্ট্যান্সটি পাঠানো হয়েছে (Order)
· **kwargs – অতিরিক্ত প্যারামিটার

───────────
📝 Line 7-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: handle_order_created – 📛 ফাংশনের নাম
Word 3: (sender – 📤 সেন্ডার
Word 4: , instance – 📋 ইনস্ট্যান্স
**Word 5: , kwargs) – ⚙️ অতিরিক্ত প্যারামিটার

───────────────────────────────────────────────────────────────────────

📌 Line 10-11: ডকস্ট্রিং
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: রিসিভারের উদ্দেশ্য ডকুমেন্ট করা।

───────────────────────────────────────────────────────────────────────

📌 Line 14-19: send_mail(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: অর্ডার কনফার্মেশন ইমেইল পাঠানো।

───────────

📌 Line 23: @receiver(order_paid)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: order_paid Signal-এর জন্য রিসিভার রেজিস্টার করা।

───────────

📌 Line 24: def handle_order_paid(sender, order_id, amount, payment_method, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: order_paid Signal-এর হ্যান্ডলার ফাংশন।

⚙️ এই লাইন কী করে:

· Signal-এর providing_args-এ ডিফাইন করা আর্গুমেন্টগুলো পায়
· order_id, amount, payment_method প্যারামিটার হিসেবে পায়

───────────
📝 Line 24-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: handle_order_paid – 📛 ফাংশনের নাম
Word 3: (sender – 📤 সেন্ডার
Word 4: , order_id – 🆔 অর্ডার আইডি
Word 5: , amount – 💰 পরিমাণ
Word 6: , payment_method – 💳 পেমেন্ট মেথড
**Word 7: , kwargs) – ⚙️ অতিরিক্ত প্যারামিটার

───────────────────────────────────────────────────────────────────────

১০০.৫ Signal সংযোগ করার পদ্ধতি

১০০.৫.১ 📨 Decorator পদ্ধতি (সুপারিশকৃত)

```python
# signals.py
from django.dispatch import receiver
from .signals import order_created, order_paid

@receiver(order_created)
def handle_order_created(sender, instance, **kwargs):
    # আপনার কোড
    pass

@receiver(order_paid)
def handle_order_paid(sender, order_id, amount, payment_method, **kwargs):
    # আপনার কোড
    pass
```

---

১০০.৫.২ 🔗 Manual পদ্ধতি

```python
# signals.py
from .signals import order_created, order_paid

def handle_order_created(sender, instance, **kwargs):
    # আপনার কোড
    pass

def handle_order_paid(sender, order_id, amount, payment_method, **kwargs):
    # আপনার কোড
    pass

# ✅ Manual সংযোগ
order_created.connect(handle_order_created)
order_paid.connect(handle_order_paid)
```

---

১০০.৫.৩ 📋 একাধিক Signal-এ একই Receiver

```python
@receiver([order_created, order_paid])
def handle_order_events(sender, **kwargs):
    """📌 Handle both order_created and order_paid signals."""
    if sender.__name__ == 'Order':
        if 'instance' in kwargs:
            print(f"📦 Order event: {kwargs['instance'].id}")
        elif 'order_id' in kwargs:
            print(f"📦 Order event: {kwargs['order_id']}")
```

---

১০০.৬ Signal-এ ডেটা পাস করা

১০০.৬.১ 📊 বিভিন্ন ধরণের ডেটা পাস

```python
# signals.py
from django.dispatch import Signal

# 1️⃣ সাধারণ ডেটা
order_created = Signal(providing_args=['order_id', 'user_id', 'total'])

# 2️⃣ জটিল ডেটা (JSON, Dict)
order_updated = Signal(providing_args=['order_id', 'changes', 'updated_by'])

# 3️⃣ মডেল ইনস্ট্যান্স
user_registered = Signal(providing_args=['user'])

# 4️⃣ মিশ্র ডেটা
payment_received = Signal(providing_args=['payment_id', 'order', 'amount', 'status'])

# models.py
def create_order(user, items):
    order = Order.objects.create(user=user, total=calculate_total(items))
    
    # 📨 Signal পাঠানো (ডেটাসহ)
    order_created.send(
        sender=Order,
        order_id=order.id,
        user_id=user.id,
        total=order.total
    )
    return order

# signals.py (Receiver)
@receiver(order_created)
def handle_order_created(sender, order_id, user_id, total, **kwargs):
    print(f"📦 Order {order_id} created by user {user_id} for ${total}")
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 4: order_created = Signal(providing_args=['order_id', 'user_id', 'total'])
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: তিনটি আর্গুমেন্টসহ Signal ডিক্লেয়ার করা।

───────────

📌 Line 19-24: order_created.send(sender=Order, order_id=order.id, user_id=user.id, total=order.total)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal-এর সাথে ডেটা পাস করে পাঠানো।

───────────

📌 Line 27: def handle_order_created(sender, order_id, user_id, total, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Signal-এর আর্গুমেন্টগুলো রিসিভ করা।

───────────

১০০.৭ Signal-এর Execution Order নিয়ন্ত্রণ

১০০.৭.১ 🔄 একাধিক Receiver-এর Order

একই Signal-এর একাধিক Receiver থাকলে, তাদের Execution Order Django নিশ্চিত করে না। তবে আপনি dispatch_uid ব্যবহার করে Receiver গুলোকে ইউনিক আইডেন্টিফাই করতে পারেন।

```python
@receiver(order_created, dispatch_uid='order_created_email_handler')
def handle_order_created_email(sender, instance, **kwargs):
    """📧 Email handler for order_created."""
    print("1️⃣ Email handler")
    # ইমেইল পাঠানো

@receiver(order_created, dispatch_uid='order_created_inventory_handler')
def handle_order_created_inventory(sender, instance, **kwargs):
    """📦 Inventory handler for order_created."""
    print("2️⃣ Inventory handler")
    # ইনভেন্টরি আপডেট

# Order of execution is not guaranteed, but dispatch_uid ensures uniqueness
```

---

১০০.৭.২ ⏱️ Signal-এর Timing

```python
# 1️⃣ pre_save-এর মতো "আগে" ইভেন্ট
order_pre_create = Signal(providing_args=['order_data'])

# 2️⃣ post_save-এর মতো "পরে" ইভেন্ট
order_post_create = Signal(providing_args=['order'])

# 3️⃣ অ্যাসিঙ্ক্রোনাস ইভেন্ট (Celery-এর সাথে)
order_async_created = Signal(providing_args=['order_id'])
```

---

১০০.৮ Custom Signals-এর ব্যবহার ক্ষেত্র

১০০.৮.১ 📦 অর্ডার ম্যানেজমেন্ট সিস্টেম

```python
# signals.py
order_created = Signal(providing_args=['order', 'user'])
order_paid = Signal(providing_args=['order', 'payment_method'])
order_shipped = Signal(providing_args=['order', 'tracking_number'])
order_delivered = Signal(providing_args=['order', 'delivered_at'])
order_cancelled = Signal(providing_args=['order', 'reason'])

# models.py
class Order(models.Model):
    def mark_as_paid(self, payment_method):
        self.status = 'paid'
        self.save()
        order_paid.send(sender=self.__class__, order=self, payment_method=payment_method)

# receivers.py
@receiver(order_paid)
def send_payment_confirmation(sender, order, payment_method, **kwargs):
    # 📧 পেমেন্ট কনফার্মেশন ইমেইল
    send_email(order.user.email, f"Payment confirmed for order {order.id}")

@receiver(order_paid)
def update_inventory(sender, order, payment_method, **kwargs):
    # 📦 ইনভেন্টরি আপডেট
    for item in order.items.all():
        item.product.stock -= item.quantity
        item.product.save()

@receiver(order_paid)
def notify_admin(sender, order, payment_method, **kwargs):
    # 👤 অ্যাডমিন নোটিফিকেশন
    print(f"🛎️ Order {order.id} paid by {order.user.email}")
```

---

১০০.৮.২ 👤 ইউজার ম্যানেজমেন্ট সিস্টেম

```python
# signals.py
user_registered = Signal(providing_args=['user', 'source'])
user_verified = Signal(providing_args=['user'])
user_password_reset = Signal(providing_args=['user', 'reset_token'])
user_profile_updated = Signal(providing_args=['user', 'changes'])

# models.py
class User(AbstractUser):
    def register(self, source='web'):
        self.save()
        user_registered.send(sender=self.__class__, user=self, source=source)
    
    def verify_email(self):
        self.is_verified = True
        self.save()
        user_verified.send(sender=self.__class__, user=self)

# receivers.py
@receiver(user_registered)
def send_welcome_email(sender, user, source, **kwargs):
    # 📧 ওয়েলকাম ইমেইল
    send_email(user.email, f"Welcome {user.username}!")

@receiver(user_registered)
def create_default_settings(sender, user, source, **kwargs):
    # ⚙️ ডিফল্ট সেটিংস তৈরি
    UserSettings.objects.get_or_create(user=user)

@receiver(user_registered)
def track_registration_analytics(sender, user, source, **kwargs):
    # 📊 অ্যানালিটিক্স ট্র্যাকিং
    print(f"📊 User {user.id} registered from {source}")
```

---

১০০.৮.৩ 📚 কোর্স ম্যানেজমেন্ট সিস্টেম

```python
# signals.py
course_published = Signal(providing_args=['course', 'published_by'])
course_enrolled = Signal(providing_args=['course', 'student'])
course_completed = Signal(providing_args=['course', 'student', 'completion_date'])
lesson_watched = Signal(providing_args=['lesson', 'student', 'progress'])

# models.py
class Course(models.Model):
    def publish(self, published_by):
        self.is_published = True
        self.save()
        course_published.send(sender=self.__class__, course=self, published_by=published_by)

class Enrollment(models.Model):
    def complete_course(self):
        self.status = 'completed'
        self.completed_at = timezone.now()
        self.save()
        course_completed.send(
            sender=self.__class__,
            course=self.course,
            student=self.student,
            completion_date=self.completed_at
        )

# receivers.py
@receiver(course_enrolled)
def send_enrollment_confirmation(sender, course, student, **kwargs):
    # 📧 এনরোলমেন্ট কনফার্মেশন
    send_email(student.user.email, f"Enrolled in {course.title}")

@receiver(course_completed)
def generate_certificate(sender, course, student, completion_date, **kwargs):
    # 🎓 সার্টিফিকেট তৈরি
    Certificate.objects.create(
        student=student,
        course=course,
        issued_at=completion_date
    )
    print(f"🎓 Certificate generated for {student.user.username} - {course.title}")

@receiver(course_completed)
def update_analytics(sender, course, student, completion_date, **kwargs):
    # 📊 অ্যানালিটিক্স আপডেট
    course.completion_count += 1
    course.save()
```

---

১০০.৯ Custom Signals-এর সাধারণ ভুল ও সমাধান

❌ ভুল 🧐 কারণ ✅ সমাধান
Signal রেজিস্টার না করা apps.py-তে Signal ইম্পোর্ট না করা ready()-তে import signals করুন
providing_args ভুলে যাওয়া Signal-এর আর্গুমেন্ট ডিফাইন না করা providing_args ব্যবহার করুন
Receiver-এ ভুল আর্গুমেন্ট Signal-এর সাথে মেলে না আর্গুমেন্ট মিলিয়ে নিন
Signal-এ ভারী কাজ পারফরম্যান্স ইমপ্যাক্ট Celery ব্যবহার করুন
Infinite Loop Signal-এর ভিতরে আবার Signal পাঠানো ফ্ল্যাগ ব্যবহার করুন
Transaction-এ Signal রোলব্যাক হলে Signal চলে on_commit ব্যবহার করুন

---

১০০.৯.১ 🔄 Infinite Loop সমাধান

```python
class Order(models.Model):
    def process_order(self):
        # ✅ ফ্ল্যাগ ব্যবহার করে Infinite Loop এড়ানো
        if getattr(self, '_processing', False):
            return
        
        self._processing = True
        try:
            # 📨 Signal পাঠানো
            order_created.send(sender=self.__class__, order=self)
            # অন্যান্য কাজ
        finally:
            self._processing = False
```

---

১০০.৯.२ ⚡ ভারী কাজের সমাধান (Celery ব্যবহার)

```python
# tasks.py
from celery import shared_task

@shared_task
def process_order_async(order_id):
    """📦 Process order asynchronously."""
    order = Order.objects.get(id=order_id)
    # ভারী কাজ (ইমেইল, ইনভেন্টরি, অ্যানালিটিক্স)
    send_confirmation_email(order)
    update_inventory(order)
    track_analytics(order)

# signals.py
@receiver(order_created)
def handle_order_created(sender, order, **kwargs):
    """📌 Handle order_created signal asynchronously."""
    process_order_async.delay(order.id)
```

---

১০০.৯.৩ 🔄 Transaction-এ Signal ব্যবহার

```python
from django.db import transaction

@receiver(order_created)
def handle_order_created(sender, order, **kwargs):
    """📌 Handle order_created signal after transaction commit."""
    # ✅ Transaction commit হওয়ার পরে কাজ করে
    transaction.on_commit(
        lambda: send_confirmation_email(order)
    )
```

---

১০০.১০ Skillion প্রজেক্টে Custom Signals-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Custom Signals-এর ব্যবহার:

```python
# signals.py (Custom Signals)
from django.dispatch import Signal

# 📨 1. কোর্স সংক্রান্ত Signals
course_created = Signal(providing_args=['course', 'created_by'])
course_published = Signal(providing_args=['course', 'published_by'])
course_updated = Signal(providing_args=['course', 'changes', 'updated_by'])
course_deleted = Signal(providing_args=['course', 'deleted_by'])

# 📨 2. এনরোলমেন্ট সংক্রান্ত Signals
enrollment_created = Signal(providing_args=['enrollment'])
enrollment_activated = Signal(providing_args=['enrollment'])
enrollment_completed = Signal(providing_args=['enrollment', 'completion_date'])
enrollment_cancelled = Signal(providing_args=['enrollment', 'reason'])

# 📨 3. পেমেন্ট সংক্রান্ত Signals
payment_received = Signal(providing_args=['payment', 'enrollment'])
payment_refunded = Signal(providing_args=['payment', 'reason'])
payment_failed = Signal(providing_args=['payment', 'error'])

# 📨 4. ইউজার সংক্রান্ত Signals
user_registered = Signal(providing_args=['user', 'source'])
user_profile_updated = Signal(providing_args=['user', 'changes'])
user_achievement_earned = Signal(providing_args=['user', 'achievement'])

# models.py
from django.db import models
from .signals import *

class Course(models.Model):
    """📚 Course model."""
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_published = models.BooleanField(default=False)
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def save(self, *args, **kwargs):
        is_new = self.pk is None
        super().save(*args, **kwargs)
        
        if is_new:
            # 📨 নতুন কোর্স তৈরি
            course_created.send(sender=self.__class__, course=self, created_by=self.created_by)
        else:
            # 📨 কোর্স আপডেট
            # changes ট্র্যাক করে পাঠাতে হবে
            pass
    
    def publish(self, published_by):
        self.is_published = True
        self.save()
        # 📨 কোর্স প্রকাশিত
        course_published.send(sender=self.__class__, course=self, published_by=published_by)
    
    def delete(self, using=None, keep_parents=False):
        # 📨 কোর্স ডিলিট (Signal আগে)
        course_deleted.send(sender=self.__class__, course=self, deleted_by=None)
        super().delete(using=using, keep_parents=keep_parents)

class Enrollment(models.Model):
    """📋 Enrollment model."""
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    student = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    status = models.CharField(max_length=20, default='pending')
    enrolled_at = models.DateTimeField(auto_now_add=True)
    completed_at = models.DateTimeField(null=True, blank=True)
    progress = models.IntegerField(default=0)
    
    def activate(self):
        self.status = 'active'
        self.save()
        # 📨 এনরোলমেন্ট অ্যাক্টিভেট
        enrollment_activated.send(sender=self.__class__, enrollment=self)
    
    def complete(self):
        self.status = 'completed'
        self.completed_at = timezone.now()
        self.save()
        # 📨 এনরোলমেন্ট সম্পূর্ণ
        enrollment_completed.send(
            sender=self.__class__,
            enrollment=self,
            completion_date=self.completed_at
        )
    
    def cancel(self, reason=None):
        self.status = 'cancelled'
        self.save()
        # 📨 এনরোলমেন্ট বাতিল
        enrollment_cancelled.send(sender=self.__class__, enrollment=self, reason=reason)

class Payment(models.Model):
    """💳 Payment model."""
    enrollment = models.ForeignKey(Enrollment, on_delete=models.CASCADE)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    payment_method = models.CharField(max_length=50)
    status = models.CharField(max_length=20, default='pending')
    transaction_id = models.CharField(max_length=100, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def process_payment(self):
        # পেমেন্ট প্রসেসিং লজিক
        self.status = 'completed'
        self.save()
        # 📨 পেমেন্ট রিসিভ
        payment_received.send(sender=self.__class__, payment=self, enrollment=self.enrollment)

# receivers.py (Signal Receivers)
from django.dispatch import receiver
from django.core.mail import send_mail
from .signals import *

# 🔔 1. কোর্স তৈরি হলে
@receiver(course_created)
def handle_course_created(sender, course, created_by, **kwargs):
    """📌 Handle course_created signal."""
    print(f"📚 Course created: {course.title} by {created_by.username}")
    # 📧 অ্যাডমিন নোটিফিকেশন
    # send_admin_notification(f"New course created: {course.title}")

# 🔔 2. কোর্স প্রকাশিত হলে
@receiver(course_published)
def handle_course_published(sender, course, published_by, **kwargs):
    """📌 Handle course_published signal."""
    print(f"📚 Course published: {course.title} by {published_by.username}")
    # 📧 স্টুডেন্টদের নোটিফিকেশন
    # notify_students(course)

# 🔔 3. এনরোলমেন্ট অ্যাক্টিভেট হলে
@receiver(enrollment_activated)
def handle_enrollment_activated(sender, enrollment, **kwargs):
    """📌 Handle enrollment_activated signal."""
    print(f"📋 Enrollment activated: {enrollment.student.username} - {enrollment.course.title}")
    # 📧 এনরোলমেন্ট কনফার্মেশন
    send_mail(
        subject='Enrollment Activated',
        message=f'Your enrollment for {enrollment.course.title} is now active!',
        from_email='noreply@skillion.com',
        recipient_list=[enrollment.student.email],
        fail_silently=True,
    )

# 🔔 4. এনরোলমেন্ট সম্পূর্ণ হলে
@receiver(enrollment_completed)
def handle_enrollment_completed(sender, enrollment, completion_date, **kwargs):
    """📌 Handle enrollment_completed signal."""
    print(f"🎓 Course completed: {enrollment.student.username} - {enrollment.course.title}")
    
    # 🎓 সার্টিফিকেট তৈরি
    from .models import Certificate
    Certificate.objects.create(
        student=enrollment.student,
        course=enrollment.course,
        issued_at=completion_date
    )
    
    # 📧 কমপ্লিটেশন ইমেইল
    send_mail(
        subject='Course Completed!',
        message=f'Congratulations on completing {enrollment.course.title}!',
        from_email='noreply@skillion.com',
        recipient_list=[enrollment.student.email],
        fail_silently=True,
    )
    
    # 📊 অ্যানালিটিক্স আপডেট
    enrollment.course.completion_count += 1
    enrollment.course.save()

# 🔔 5. পেমেন্ট রিসিভ হলে
@receiver(payment_received)
def handle_payment_received(sender, payment, enrollment, **kwargs):
    """📌 Handle payment_received signal."""
    print(f"💳 Payment received: {payment.amount} for {enrollment.course.title}")
    
    # 📧 পেমেন্ট কনফার্মেশন
    send_mail(
        subject='Payment Confirmation',
        message=f'Payment of ${payment.amount} received for {enrollment.course.title}',
        from_email='noreply@skillion.com',
        recipient_list=[enrollment.student.email],
        fail_silently=True,
    )
    
    # 🔄 এনরোলমেন্ট অ্যাক্টিভেট
    enrollment.activate()

# 🔔 6. ইউজার রেজিস্টার হলে
@receiver(user_registered)
def handle_user_registered(sender, user, source, **kwargs):
    """📌 Handle user_registered signal."""
    print(f"👤 User registered: {user.email} from {source}")
    
    # 📧 ওয়েলকাম ইমেইল
    send_mail(
        subject='Welcome to Skillion!',
        message=f'Welcome {user.username}! Start learning today.',
        from_email='noreply@skillion.com',
        recipient_list=[user.email],
        fail_silently=True,
    )
    
    # ⚙️ ডিফল্ট সেটিংস তৈরি
    # create_default_settings(user)

# apps.py
from django.apps import AppConfig

class CoursesConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'courses'
    
    def ready(self):
        # ✅ Signal রেজিস্টার
        import courses.signals
        import courses.receivers
```

───────────

📝 সারাংশ (Summary)

• 🎯 Custom Signals হলো ডেভেলপারের তৈরি করা নিজস্ব Signal
• 📨 Signal ক্লাস ব্যবহার করে Custom Signal ডিক্লেয়ার করা হয়
• 📋 providing_args ব্যবহার করে Signal-এর আর্গুমেন্ট ডিফাইন করা হয়
• 📨 send() মেথড ব্যবহার করে Signal ডিসপ্যাচ করা হয়
• 📨 @receiver ডেকোরেটর ব্যবহার করে Signal Receiver রেজিস্টার করা হয়
• 🔗 Manual পদ্ধতিতেও Signal সংযোগ করা যায়
• 📊 Signal-এর সাথে যেকোনো ধরণের ডেটা পাস করা যায়
• ⚡ ভারী কাজের জন্য Celery ব্যবহার করতে হবে
• 📊 Skillion-এ Signals ব্যবহার: কোর্স ক্রিয়েট, পাবলিশ, এনরোলমেন্ট, পেমেন্ট, ইউজার রেজিস্টার

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ Signal রেজিস্টার না করা – apps.py-তে ইম্পোর্ট না করা। ✅ সমাধান: ready()-তে import signals করুন।

२. ❌ providing_args ভুলে যাওয়া – Signal-এর আর্গুমেন্ট ডিফাইন না করা। ✅ সমাধান: providing_args ব্যবহার করুন।

३. ❌ Receiver-এ ভুল আর্গুমেন্ট – Signal-এর সাথে মেলে না। ✅ সমাধান: আর্গুমেন্ট মিলিয়ে নিন।

४. ❌ Signal-এ ভারী কাজ – পারফরম্যান্স ইমপ্যাক্ট। ✅ সমাধান: Celery ব্যবহার করুন।

५. ❌ Infinite Loop – Signal-এর ভিতরে আবার Signal পাঠানো। ✅ সমাধান: ফ্ল্যাগ ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📨 Signal ডিক্লেয়ার করার সময় providing_args ব্যবহার করুন:

```python
order_created = Signal(providing_args=['order', 'user'])
```

２. 📨 Signal পাঠানোর সময় সব আর্গুমেন্ট পাঠান:

```python
order_created.send(sender=self.__class__, order=self, user=self.user)
```

৩. 📨 Receiver-এ সঠিক আর্গুমেন্ট ব্যবহার করুন:

```python
def handle_order_created(sender, order, user, **kwargs):
```

४. ⚡ ভারী কাজ Celery-তে করুন:

```python
process_order_async.delay(order.id)
```

───────────

🏋️ ব্যায়াম (Exercises)

১. 🔔 Custom Signal তৈরি করুন যা অর্ডার তৈরি হলে ট্রিগার হয়।

```python
order_created = Signal(providing_args=['order_id', 'user_id'])
```

২. 📨 Signal পাঠান যখন একটি অর্ডার তৈরি হয়।

```python
order_created.send(sender=self.__class__, order_id=self.id, user_id=self.user.id)
```

৩. 📨 Receiver তৈরি করুন যা অর্ডার তৈরি হলে ইমেইল পাঠায়।

```python
@receiver(order_created)
def send_order_email(sender, order_id, user_id, **kwargs):
    print(f"Order {order_id} created for user {user_id}")
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📦 অর্ডার ম্যানেজমেন্ট সিস্টেম

```python
# signals.py
from django.dispatch import Signal

order_created = Signal(providing_args=['order', 'user'])
order_paid = Signal(providing_args=['order', 'amount'])

# models.py
class Order(models.Model):
    def create_order(self, user):
        self.save()
        order_created.send(sender=self.__class__, order=self, user=user)
    
    def mark_paid(self, amount):
        self.status = 'paid'
        self.save()
        order_paid.send(sender=self.__class__, order=self, amount=amount)

# receivers.py
@receiver(order_created)
def send_confirmation(sender, order, user, **kwargs):
    print(f"Order {order.id} created for {user.username}")

@receiver(order_paid)
def update_inventory(sender, order, amount, **kwargs):
    print(f"Order {order.id} paid with ${amount}")
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔔 Custom Signal কীভাবে তৈরি করবেন?

উত্তর: from django.dispatch import Signal দিয়ে Signal ইম্পোর্ট করে my_signal = Signal(providing_args=['arg1', 'arg2']) দিয়ে ডিক্লেয়ার করতে হয়।

---

প্রশ্ন ২: 📨 Signal কীভাবে পাঠাবেন?

উত্তর: my_signal.send(sender=self.__class__, arg1=value1, arg2=value2) ব্যবহার করে Signal পাঠানো যায়।

---

প্রশ্ন ৩: 📨 Signal Receiver কীভাবে তৈরি করবেন?

উত্তর: @receiver(my_signal) ডেকোরেটর ব্যবহার করে Receiver ফাংশন তৈরি করতে হয়।

---

প্রশ্ন ৪: ⚡ Signal-এ ভারী কাজ করলে কী হবে?

উত্তর: পারফরম্যান্স ইমপ্যাক্ট হবে। সমাধান: Celery ব্যবহার করে অ্যাসিঙ্ক্রোনাসভাবে কাজ করুন।

---

প্রশ্ন ৫: 🔄 Infinite Loop কীভাবে এড়াবেন?

উত্তর: ফ্ল্যাগ ব্যবহার করে (self._processing = True) অথবা শর্ত যোগ করে Signal-এর পুনরাবৃত্তি এড়ানো যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০০ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০১-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই