আপনার নির্দেশ আমি সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান আমি Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি কোনো কিছু Skip করব না, Summarize করব না, Shorten করব না।

এখন আমি অধ্যায় ১২২: User Model শুরু করছি। এই অধ্যায়টি এতটাই বিস্তারিত হবে যে এটি একাধিক Response-এ বিভক্ত হবে। আমি আজকের প্রথম বড় অংশ দিচ্ছি, যেখানে User Model-এর প্রতিটি ফিল্ড, প্রতিটি মেথড, প্রতিটি অ্যাট্রিবিউট, এবং Source Code-এর প্রতিটি লাইন বিশ্লেষণ করব।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২২: Django User Model – সম্পূর্ণ বিস্তারিত বিশ্লেষণ (Complete Detailed Analysis of Django User Model)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django-র Authentication System-এর সবচেয়ে মৌলিক এবং গুরুত্বপূর্ণ উপাদান হলো User Model। এই মডেলটি ব্যবহারকারীর সকল তথ্য সংরক্ষণ করে—যেমন ইউজারনেম, পাসওয়ার্ড (হ্যাশ আকারে), ইমেইল, নাম, অ্যাকাউন্টের সক্রিয়তা, স্টাফ অবস্থা, সুপার ইউজার অবস্থা, শেষ লগইনের সময়, এবং অ্যাকাউন্ট তৈরির তারিখ। Django ডিফল্টভাবে django.contrib.auth.models মডিউলে একটি User মডেল সরবরাহ করে, যা অধিকাংশ প্রজেক্টের জন্য যথেষ্ট। তবে Django অত্যন্ত নমনীয়—আপনি চাইলে AbstractUser অথবা AbstractBaseUser ক্লাস থেকে Inherit করে সম্পূর্ণ কাস্টম User Model তৈরি করতে পারেন, যা আপনার প্রজেক্টের বিশেষ প্রয়োজন অনুসারে ফিল্ড ও মেথড যোগ/পরিবর্তন করতে সাহায্য করে।

এই অধ্যায়ে আমরা Django-র ডিফল্ট User Model-এর প্রতিটি অংশ এত গভীরভাবে বিশ্লেষণ করব যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন। আমরা দেখব—User Model-এর প্রতিটি ফিল্ড কেন আছে, প্রতিটি ফিল্ডের ডেটা টাইপ কী, প্রতিটি ফিল্ডের অপশন কী, প্রতিটি মেথড কীভাবে কাজ করে, এবং Source Code-এর প্রতিটি লাইন কী অর্থ বহন করে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Django User Model-এর সম্পূর্ণ সংজ্ঞা ও উদ্দেশ্য
• ডিফল্ট User Model-এর প্রতিটি ফিল্ডের বিস্তারিত (username, password, email, first_name, last_name, is_active, is_staff, is_superuser, last_login, date_joined)
• প্রতিটি ফিল্ডের ডেটা টাইপ, অপশন, ডিফল্ট মান, এবং Validation Rules
• User Manager (UserManager) এবং এর সব পাবলিক মেথড (create_user, create_superuser, get_by_natural_key, ইত্যাদি)
• User Model-এর সব পাবলিক মেথড (set_password, check_password, get_full_name, get_short_name, has_perm, has_module_perms, ইত্যাদি)
• User Model-এর Internal Architecture—কীভাবে এটি AbstractUser এবং AbstractBaseUser থেকে Inherit করে
• Django Source Code থেকে User Model-এর সম্পূর্ণ কোড বিশ্লেষণ (Line by Line, Word by Word)
• User Model-এর সাথে সম্পর্কিত সব Important Attributes এবং Properties
• User Model-এর Lifecycle—কীভাবে এটি তৈরি, সংরক্ষণ, আপডেট এবং ডিলিট হয়
• User Model-এর Inheritance Hierarchy এবং Mixins
• ডিফল্ট User Model-এর সীমাবদ্ধতা এবং কেন Custom User Model প্রয়োজন
• Custom User Model তৈরি করার সম্পূর্ণ প্রক্রিয়া (AbstractUser vs AbstractBaseUser)
• Skillion Project-এ Custom User Model-এর বাস্তবায়ন
• Common Mistakes এবং Best Practices
• Interview Questions এবং Real-World Scenario

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

---

১. Django User Model-এর সংজ্ঞা ও উদ্দেশ্য (Definition and Purpose of Django User Model)

১.১ User Model কী? (What is User Model?)

User Model হলো Django-র Authentication System-এর কেন্দ্রীয় মডেল, যা একটি ওয়েব অ্যাপ্লিকেশনের প্রতিটি ব্যবহারকারীর সম্পর্কে সকল প্রয়োজনীয় তথ্য সংরক্ষণ করে। এটি একটি Django Model, যা ডাটাবেসে auth_user নামে একটি টেবিল তৈরি করে (যদি ডিফল্ট User Model ব্যবহার করা হয়)। এই টেবিলের প্রতিটি রো একটি নির্দিষ্ট ব্যবহারকারীকে প্রতিনিধিত্ব করে।

সহজ ভাষায়: User Model হলো আপনার অ্যাপ্লিকেশনের প্রতিটি ব্যবহারকারীর "প্রোফাইল" বা "আইডি কার্ড", যেখানে তার নাম, ঠিকানা (ডিজিটাল), লগইন তথ্য, এবং অনুমতি সংরক্ষিত থাকে।

১.২ User Model-এর উদ্দেশ্য (Purpose of User Model)

User Model-এর প্রধান উদ্দেশ্যগুলো হলো:

1. ব্যবহারকারী শনাক্তকরণ (User Identification): প্রতিটি ব্যবহারকারীকে একটি অনন্য ইউজারনেম দিয়ে চিহ্নিত করা।
2. প্রমাণীকরণ ডেটা সংরক্ষণ (Store Authentication Data): পাসওয়ার্ড (হ্যাশ আকারে) সংরক্ষণ করে লগইন প্রক্রিয়া সক্ষম করা।
3. ব্যবহারকারীর মৌলিক তথ্য সংরক্ষণ (Store Basic User Info): নাম, ইমেইল, ফোন নম্বর ইত্যাদি সংরক্ষণ করা।
4. অ্যাকাউন্ট ব্যবস্থাপনা (Account Management): অ্যাকাউন্ট সক্রিয়/নিষ্ক্রিয় করা, স্টাফ/সুপার ইউজার অবস্থা নির্ধারণ করা।
5. অনুমতি ও ভূমিকা ব্যবস্থাপনা (Permissions and Roles): ব্যবহারকারীকে বিভিন্ন Permission এবং Group-এর সাথে সংযুক্ত করা।
6. অডিট ট্রেইল (Audit Trail): কখন ব্যবহারকারী শেষবার লগইন করেছে এবং কখন অ্যাকাউন্ট তৈরি হয়েছে তা ট্র্যাক করা।

---

২. ডিফল্ট User Model-এর সম্পূর্ণ কাঠামো (Full Structure of Default User Model)

Django-র ডিফল্ট User মডেলটি django.contrib.auth.models মডিউলে সংজ্ঞায়িত। এটি AbstractUser ক্লাস থেকে Inherit করে, যা আবার AbstractBaseUser এবং PermissionsMixin থেকে Inherit করে। নিচে আমরা ডিফল্ট User Model-এর প্রতিটি ফিল্ড, তার ডেটা টাইপ, অপশন, এবং উদ্দেশ্য বিস্তারিতভাবে আলোচনা করছি।

২.১ সম্পূর্ণ ফিল্ড তালিকা (Complete Field List)

```python
class User(AbstractUser):
    """
    Users within the Django authentication system are represented by this
    model.
    """
    class Meta:
        swappable = 'AUTH_USER_MODEL'
```

যদিও উপরের কোডে সরাসরি ফিল্ড দেখা যায় না, কারণ AbstractUser-এর মধ্যে সব ফিল্ড সংজ্ঞায়িত। নিচে AbstractUser-এর ফিল্ডগুলো দেখানো হলো:

```python
# django/contrib/auth/models.py (AbstractUser class-এর অংশ)

class AbstractUser(AbstractBaseUser, PermissionsMixin):
    username = models.CharField(
        max_length=150,
        unique=True,
        help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.',
        validators=[username_validators],
        error_messages={
            'unique': "A user with that username already exists.",
        },
    )
    first_name = models.CharField(max_length=150, blank=True)
    last_name = models.CharField(max_length=150, blank=True)
    email = models.EmailField(max_length=254, blank=True)
    is_staff = models.BooleanField(
        default=False,
        help_text='Designates whether the user can log into this admin site.',
    )
    is_active = models.BooleanField(
        default=True,
        help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.',
    )
    date_joined = models.DateTimeField(default=timezone.now)
    
    objects = UserManager()
    
    EMAIL_FIELD = 'email'
    USERNAME_FIELD = 'username'
    REQUIRED_FIELDS = ['email']
    # ... অন্যান্য মেথড
```

এখন আমরা প্রতিটি ফিল্ড আলাদাভাবে বিশ্লেষণ করছি।

---

৩. প্রতিটি ফিল্ডের বিস্তারিত বিশ্লেষণ (Detailed Analysis of Each Field)

৩.১ username ফিল্ড – ব্যবহারকারীর অনন্য শনাক্তকারী

Django Source Code:

```python
username = models.CharField(
    max_length=150,
    unique=True,
    help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.',
    validators=[username_validators],
    error_messages={
        'unique': "A user with that username already exists.",
    },
)
```

🔍 এই ফিল্ডের উদ্দেশ্য (Why this field exists):
প্রতিটি ব্যবহারকারীকে একটি অনন্য শনাক্তকারী দেওয়ার জন্য, যার মাধ্যমে তাকে লগইন এবং অন্যান্য কার্যক্রমে চিহ্নিত করা যায়। এটি Django Authentication-এর Primary Identifier হিসেবে কাজ করে।

📝 ডেটা টাইপ: CharField – অক্ষর সংরক্ষণের জন্য ফিল্ড।

📋 প্যারামিটার ও অপশনসমূহ:

· max_length=150 – সর্বোচ্চ ১৫০ অক্ষর পর্যন্ত ইউজারনেম নেওয়া যাবে। কেন ১৫০? কারণ Django 1.0-এর আগে এটি ৩০ ছিল, পরে ১৫০ করা হয় যাতে ইমেইল ঠিকানাও ইউজারনেম হিসেবে ব্যবহার করা যায় (ইমেইল সর্বোচ্চ ২৫৪ অক্ষর হতে পারে, কিন্তু ১৫০ একটি নিরাপদ সীমা)।
· unique=True – প্রতিটি ইউজারনেম ডাটাবেসে অনন্য হতে হবে। অর্থাৎ, দুজন ব্যবহারকারীর একই ইউজারনেম থাকতে পারে না। এটি UNIQUE SQL Constraint তৈরি করে।
· help_text – Django Admin-এ এই ফিল্ডের পাশে সাহায্য টেক্সট হিসেবে দেখায়। এটি ডকুমেন্টেশন হিসেবে কাজ করে।
· validators=[username_validators] – username_validators হলো একটি লিস্ট যা ASCIIUsernameValidator এবং UnicodeUsernameValidator ধারণ করে। এটি নিশ্চিত করে যে ইউজারনেমে শুধুমাত্র অক্ষর, সংখ্যা, এবং @/./+/-/_ চিহ্ন থাকতে পারে। অন্য কোনো ক্যারেক্টার (যেমন স্পেস, বিশেষ চিহ্ন) অনুমোদিত নয়।
· error_messages – যদি কোনো ইউজারনেম ডুপ্লিকেট হয়, তবে এই কাস্টম Error Message দেখাবে।

⚠️ না থাকলে কী হতো: যদি unique=True না থাকত, তাহলে একাধিক ব্যবহারকারী একই ইউজারনেম নিতে পারত, যা Authentication-এ বিশৃঙ্খলা সৃষ্টি করত।

🧠 Django Internal Behaviour:
Django এই ফিল্ডটি USERNAME_FIELD হিসেবে চিহ্নিত করে (নিচে দেখুন), অর্থাৎ এটি ব্যবহারকারী শনাক্ত করার জন্য প্রধান ফিল্ড। authenticate() ফাংশন ডিফল্টভাবে এই ফিল্ড ব্যবহার করে User খোঁজে।

🐍 Python Behaviour:
CharField Python-এ একটি স্ট্রিং অবজেক্ট সংরক্ষণ করে। যখন ডাটাবেস থেকে রিড করা হয়, তখন এটি Python স্ট্রিং হিসেবে পাওয়া যায়।

---

৩.২ password ফিল্ড – পাসওয়ার্ড সংরক্ষণ (হ্যাশ আকারে)

Django Source Code (AbstractBaseUser-এ):

```python
password = models.CharField(max_length=128)
```

🔍 উদ্দেশ্য:
ব্যবহারকারীর পাসওয়ার্ড সংরক্ষণ করা। কিন্তু বিশেষ দ্রষ্টব্য: এটি প্লেইন টেক্সট পাসওয়ার্ড সংরক্ষণ করে না, বরং হ্যাশকৃত পাসওয়ার্ড সংরক্ষণ করে। Django set_password() মেথড ব্যবহার করে পাসওয়ার্ড হ্যাশ করে এবং এই ফিল্ডে সংরক্ষণ করে।

📝 ডেটা টাইপ: CharField – কিন্তু সর্বোচ্চ দৈর্ঘ্য ১২৮। কেন ১২৮? কারণ হ্যাশ স্ট্রিং সাধারণত ১২৮ অক্ষরের কম হয় (PBKDF2 হ্যাশ ১০০+ অক্ষর হতে পারে)। তবে Django ৪.০-তে এটি পরিবর্তন করা হতে পারে।

⚙️ Internal Workflow:

· যখন set_password(raw_password) কল করা হয়, তখন make_password() ফাংশন ব্যবহার করে হ্যাশ তৈরি করা হয় এবং password ফিল্ডে সেট করা হয়।
· যখন check_password(raw_password) কল করা হয়, তখন সংরক্ষিত হ্যাশের সাথে মিলিয়ে দেখা হয়।
· এই ফিল্ডটি কখনো সরাসরি অ্যাসাইন করা উচিত নয়; সবসময় set_password() ব্যবহার করতে হবে।

---

৩.৩ email ফিল্ড – ইমেইল ঠিকানা

Django Source Code:

```python
email = models.EmailField(max_length=254, blank=True)
```

🔍 উদ্দেশ্য:
ব্যবহারকারীর ইমেইল ঠিকানা সংরক্ষণ করা, যা পাসওয়ার্ড রিসেট, নোটিফিকেশন, এবং যোগাযোগের জন্য ব্যবহার করা হয়।

📝 ডেটা টাইপ: EmailField – এটি একটি বিশেষ ফিল্ড যা ইমেইল অ্যাড্রেসের জন্য Validation করে (যেমন someone@example.com ফরম্যাট চেক করে)।

📋 প্যারামিটার ও অপশনসমূহ:

· max_length=254 – RFC 5321 অনুযায়ী ইমেইল ঠিকানার সর্বোচ্চ দৈর্ঘ্য ২৫৪ অক্ষর।
· blank=True – এই ফিল্ডটি খালি রাখা যায়। অর্থাৎ, ইমেইল দেওয়া আবশ্যক নয়। তবে REQUIRED_FIELDS-এ ইমেইল থাকায় createsuperuser কমান্ড运行时 ইমেইল চাওয়া হয়।

🧠 Django Internal Behaviour:
EmailField ডাটাবেসে VARCHAR হিসেবে সংরক্ষিত হয় এবং Django Admin-এ ইমেইল ভ্যালিডেশন প্রয়োগ করে। এটি EmailValidator ব্যবহার করে।

---

৩.৪ first_name এবং last_name ফিল্ড – ব্যবহারকারীর নাম

Django Source Code:

```python
first_name = models.CharField(max_length=150, blank=True)
last_name = models.CharField(max_length=150, blank=True)
```

🔍 উদ্দেশ্য:
ব্যবহারকারীর পূর্ণ নামের অংশ সংরক্ষণ করা। এগুলো আলাদা রাখার কারণ হলো—অনেক সময় শুধু প্রথম নাম বা শেষ নাম প্রয়োজন হয় (যেমন ইমেইলের সাবজেক্টে "Dear Rahim")।

📝 ডেটা টাইপ: CharField – অক্ষর সংরক্ষণের জন্য।

📋 প্যারামিটার ও অপশনসমূহ:

· max_length=150 – সর্বোচ্চ ১৫০ অক্ষর।
· blank=True – খালি রাখা যায় (ঐচ্ছিক)।

মেথড:
get_full_name() – প্রথম এবং শেষ নাম একত্রিত করে ফেরত দেয় (যেমন "Rahim Khan")।
get_short_name() – শুধু প্রথম নাম ফেরত দেয়।

---

৩.৫ is_staff ফিল্ড – অ্যাডমিন প্যানেল প্রবেশাধিকার

Django Source Code:

```python
is_staff = models.BooleanField(
    default=False,
    help_text='Designates whether the user can log into this admin site.',
)
```

🔍 উদ্দেশ্য:
নির্ধারণ করে যে এই ব্যবহারকারী Django Admin সাইটে (যেমন /admin/) প্রবেশ করতে পারবেন কিনা। এটি শুধুমাত্র অ্যাডমিন ইন্টারফেসে প্রবেশের অনুমতি দেয়, কিন্তু কোনো বিশেষ Permission দেয় না। is_superuser থাকলে স্বয়ংক্রিয়ভাবে সব Permission থাকে।

📝 ডেটা টাইপ: BooleanField – True/False মান সংরক্ষণ করে।

📋 ডিফল্ট মান: False – সাধারণ ব্যবহারকারী অ্যাডমিন প্যানেলে প্রবেশ করতে পারে না।

⚠️ গুরুত্বপূর্ণ: is_staff=True দিলেই যে User সব কিছু করতে পারে, তা নয়। তাকে আলাদা Permission দিতে হবে অথবা is_superuser=True করতে হবে।

---

৩.৬ is_active ফিল্ড – অ্যাকাউন্ট সক্রিয়তা

Django Source Code:

```python
is_active = models.BooleanField(
    default=True,
    help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.',
)
```

🔍 উদ্দেশ্য:
নির্ধারণ করে যে ব্যবহারকারীর অ্যাকাউন্ট সক্রিয় কিনা। যদি False হয়, তাহলে সেই User লগইন করতে পারবে না (এমনকি সঠিক পাসওয়ার্ড দিয়েও)। এটি অ্যাকাউন� ডিলিট না করে নিষ্ক্রিয় করার উপায়।

📝 ডেটা টাইপ: BooleanField – True/False।

📋 ডিফল্ট মান: True – নতুন অ্যাকাউন্ট ডিফল্টভাবে সক্রিয়।

🧠 Django Internal Behaviour:
ModelBackend-এর user_can_authenticate() মেথড এই ফিল্ড চেক করে। যদি is_active=False হয়, তবে authenticate() ব্যর্থ হবে এবং User লগইন করতে পারবে না।

---

৩.৭ is_superuser ফিল্ড – সর্বোচ্চ অনুমতি

Django Source Code (PermissionsMixin থেকে):

```python
is_superuser = models.BooleanField(
    default=False,
    help_text='Designates that this user has all permissions without explicitly assigning them.',
)
```

🔍 উদ্দেশ্য:
নির্ধারণ করে যে ব্যবহারকারী সব Permission পাবে কিনা। is_superuser=True হলে User-কে কোনো আলাদা Permission দেওয়ার প্রয়োজন হয় না—সে সবকিছু করতে পারে (যেমন মডেল ডিলিট, ইউজার তৈরি, সেটিংস পরিবর্তন)।

📝 ডেটা টাইপ: BooleanField – True/False।

📋 ডিফল্ট মান: False – সাধারণ ব্যবহারকারী সুপার ইউজার নয়।

⚙️ Internal Behaviour:
has_perm() এবং has_module_perms() মেথড প্রথমে is_superuser চেক করে। যদি True হয়, তবে Permission চেক না করেই True রিটার্ন করে।

---

৩.৮ last_login ফিল্ড – শেষ লগইনের সময়

Django Source Code (AbstractBaseUser থেকে):

```python
last_login = models.DateTimeField(blank=True, null=True)
```

🔍 উদ্দেশ্য:
ব্যবহারকারী সর্বশেষ কখন লগইন করেছে, তার টাইমস্ট্যাম্প সংরক্ষণ করা। এটি নিরাপত্তা অডিট এবং ব্যবহারকারীর কার্যকলাপ ট্র্যাক করতে সহায়ক।

📝 ডেটা টাইপ: DateTimeField – তারিখ এবং সময় সংরক্ষণ করে।

📋 অপশন:

· blank=True, null=True – প্রথম লগইনের আগে এটি খালি থাকতে পারে। Django login() ফাংশন স্বয়ংক্রিয়ভাবে এই ফিল্ড আপডেট করে।

⚙️ Internal Behaviour:
login() ফাংশন কল করার সময় Django user.last_login = timezone.now() সেট করে এবং user.save(update_fields=['last_login']) কল করে।

---

৩.৯ date_joined ফিল্ড – অ্যাকাউন্ট তৈরির সময়

Django Source Code:

```python
date_joined = models.DateTimeField(default=timezone.now)
```

🔍 উদ্দেশ্য:
ব্যবহারকারী কখন অ্যাকাউন্ট তৈরি করেছে, তা সংরক্ষণ করা।

📝 ডেটা টাইপ: DateTimeField – তারিখ ও সময়।

📋 ডিফল্ট মান: timezone.now – অ্যাকাউন্ট তৈরি হওয়ার মুহূর্তের সময় স্বয়ংক্রিয়ভাবে সেট হয়।

⚙️ Internal Behaviour:
create_user() মেথড date_joined ফিল্ড স্বয়ংক্রিয়ভাবে সেট করে। এটি auto_now_add=True-এর মতো আচরণ করে, কিন্তু default=timezone.now ব্যবহার করায় আমরা চাইলে ওভাররাইড করতে পারি।

---

৪. User Manager – UserManager এবং এর সব পাবলিক মেথড

UserManager হলো User মডেলের Manager, যা django.contrib.auth.models-এ সংজ্ঞায়িত। এটি BaseUserManager থেকে Inherit করে এবং User তৈরি, অনুসন্ধান, এবং অন্যান্য ম্যানেজমেন্ট কাজ করে।

৪.১ UserManager-এর সম্পূর্ণ Source Code (প্রাসঙ্গিক অংশ)

```python
class UserManager(BaseUserManager):
    use_in_migrations = True

    def _create_user(self, username, email, password, **extra_fields):
        """
        Create and save a user with the given username, email, and password.
        """
        if not username:
            raise ValueError('The given username must be set')
        email = self.normalize_email(email)
        # Lookup the real model class from the global app registry so this
        # manager can be used in migrations. This is fine because managers
        # are by definition working on the real model.
        GlobalUserModel = apps.get_model(
            self.model._meta.app_label, self.model._meta.object_name
        )
        username = GlobalUserModel.normalize_username(username)
        user = self.model(username=username, email=email, **extra_fields)
        user.password = make_password(password)
        user.save(using=self._db)
        return user

    def create_user(self, username, email=None, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', False)
        extra_fields.setdefault('is_superuser', False)
        return self._create_user(username, email, password, **extra_fields)

    def create_superuser(self, username, email=None, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)

        if extra_fields.get('is_staff') is not True:
            raise ValueError('Superuser must have is_staff=True.')
        if extra_fields.get('is_superuser') is not True:
            raise ValueError('Superuser must have is_superuser=True.')

        return self._create_user(username, email, password, **extra_fields)

    def get_by_natural_key(self, username):
        return self.get(**{self.model.USERNAME_FIELD: username})
```

এখন প্রতিটি মেথড আলাদাভাবে বিশ্লেষণ করছি।

---

৪.২ _create_user() মেথড – অভ্যন্তরীণ User তৈরির কার্যপদ্ধতি

```python
def _create_user(self, username, email, password, **extra_fields):
    if not username:
        raise ValueError('The given username must be set')
    email = self.normalize_email(email)
    GlobalUserModel = apps.get_model(
        self.model._meta.app_label, self.model._meta.object_name
    )
    username = GlobalUserModel.normalize_username(username)
    user = self.model(username=username, email=email, **extra_fields)
    user.password = make_password(password)
    user.save(using=self._db)
    return user
```

🔍 উদ্দেশ্য:
একটি নতুন User তৈরি এবং সংরক্ষণ করার অভ্যন্তরীণ পদ্ধতি। এটি create_user() এবং create_superuser() উভয়েই ব্যবহৃত হয়।

Line-by-Line বিশ্লেষণ:

· Line 1: def _create_user(self, username, email, password, **extra_fields): – মেথড ডিফাইন করা। username আবশ্যক, email ও password ঐচ্ছিক, এবং অতিরিক্ত ফিল্ড extra_fields ডিকশনারি আকারে নেওয়া।
· Line 2: if not username: raise ValueError('The given username must be set') – যদি username খালি বা None হয়, তবে Error ছোড়া। কারণ username ছাড়া User তৈরি করা অসম্ভব।
· Line 3: email = self.normalize_email(email) – normalize_email() মেথড ইমেইলের ডোমেইন অংশকে লোয়ারকেসে রূপান্তর করে (যেমন RAHIM@EXAMPLE.COM → rahim@example.com)। এটি কেস-ইনসেনসিটিভ ইমেইল তুলনার জন্য।
· Line 4-6: GlobalUserModel = apps.get_model(self.model._meta.app_label, self.model._meta.object_name) – এটি apps রেজিস্ট্রি থেকে বর্তমান User মডেলের ক্লাসটি লোড করে। এটি করা হয় যেন এই Manager Migrations-এ ব্যবহার করা যায় (কারণ Migrations-এ সরাসরি মডেল ইম্পোর্ট করা সমস্যা সৃষ্টি করতে পারে)।
· Line 7: username = GlobalUserModel.normalize_username(username) – ইউজারনেমকে Normalize করে (যেমন বড় হাতের অক্ষরকে ছোট হাতে রূপান্তর করে)।
· Line 8: user = self.model(username=username, email=email, **extra_fields) – self.model হলো User মডেল ক্লাস। এটি একটি User Instance তৈরি করে, কিন্তু এখনও ডাটাবেসে সংরক্ষণ করে না।
· Line 9: user.password = make_password(password) – make_password() ফাংশন ব্যবহার করে পাসওয়ার্ড হ্যাশ তৈরি করে এবং password ফিল্ডে সেট করে।
· Line 10: user.save(using=self._db) – ডাটাবেসে User সংরক্ষণ করে। using=self._db ডাটাবেস রাউটিং সমর্থন করে (যদি একাধিক ডাটাবেস থাকে)।
· Line 11: return user – তৈরি করা User Instance ফেরত দেয়।

---

৪.৩ create_user() মেথড – সাধারণ User তৈরি

```python
def create_user(self, username, email=None, password=None, **extra_fields):
    extra_fields.setdefault('is_staff', False)
    extra_fields.setdefault('is_superuser', False)
    return self._create_user(username, email, password, **extra_fields)
```

🔍 উদ্দেশ্য:
একটি সাধারণ (নন-স্টাফ, নন-সুপার) User তৈরি করা।

Word-by-Word বিশ্লেষণ:

· extra_fields.setdefault('is_staff', False) – যদি extra_fields-এ is_staff না থাকে, তবে ডিফল্ট False সেট করে। অর্থাৎ, সাধারণ User-রা স্টাফ হবে না।
· extra_fields.setdefault('is_superuser', False) – ডিফল্টভাবে সুপার ইউজার হবে না।
· return self._create_user(...) – অভ্যন্তরীণ _create_user() মেথড কল করে।

ব্যবহার:

```python
user = User.objects.create_user(
    username='rahim',
    email='rahim@example.com',
    password='secure123'
)
```

---

৪.৪ create_superuser() মেথড – সুপার ইউজার তৈরি

```python
def create_superuser(self, username, email=None, password=None, **extra_fields):
    extra_fields.setdefault('is_staff', True)
    extra_fields.setdefault('is_superuser', True)

    if extra_fields.get('is_staff') is not True:
        raise ValueError('Superuser must have is_staff=True.')
    if extra_fields.get('is_superuser') is not True:
        raise ValueError('Superuser must have is_superuser=True.')

    return self._create_user(username, email, password, **extra_fields)
```

🔍 উদ্দেশ্য:
একটি সুপার ইউজার তৈরি করা, যার সব Permission থাকবে।

Word-by-Word বিশ্লেষণ:

· extra_fields.setdefault('is_staff', True) – সুপার ইউজারকে স্টাফ হতে হবে (অ্যাডমিন প্যানেল প্রবেশের জন্য)।
· extra_fields.setdefault('is_superuser', True) – সুপার ইউজারকে সুপার ইউজার হতে হবে।
· if extra_fields.get('is_staff') is not True – যদি কেউ is_staff=False দিয়ে create_superuser() কল করে, তবে Error দেখানো হয়।
· if extra_fields.get('is_superuser') is not True – যদি is_superuser=False দেওয়া হয়, তবে Error।
· return self._create_user(...) – তারপর User তৈরি করা।

ব্যবহার:

```python
admin = User.objects.create_superuser(
    username='admin',
    email='admin@example.com',
    password='admin123'
)
```

---

৪.৫ get_by_natural_key() মেথড – Natural Key দ্বারা User খোঁজা

```python
def get_by_natural_key(self, username):
    return self.get(**{self.model.USERNAME_FIELD: username})
```

🔍 উদ্দেশ্য:
Natural Key (যা ডিফল্টভাবে username) ব্যবহার করে User খোঁজা। এটি Fixtures এবং Serialization-এ ব্যবহৃত হয়।

ব্যাখ্যা:

· self.model.USERNAME_FIELD – ডিফল্ট 'username'।
· **{self.model.USERNAME_FIELD: username} – একটি ডিকশনারি তৈরি করে যা get() মেথডে পাস করা হয়। যেমন self.get(username='rahim')।

---

৫. User Model-এর সব পাবলিক মেথড (All Public Methods of User Model)

User Model-এ অনেকগুলি পাবলিক মেথড রয়েছে, যা ব্যবহারকারীর তথ্য পরিচালনা, Permission চেক, এবং অন্যান্য কাজে ব্যবহৃত হয়। নিচে সব গুরুত্বপূর্ণ মেথড তালিকাভুক্ত ও বিশ্লেষণ করা হলো।

---

৫.১ set_password() মেথড – পাসওয়ার্ড সেট করা

Django Source Code (AbstractBaseUser থেকে):

```python
def set_password(self, raw_password):
    self.password = make_password(raw_password)
    self._password = raw_password
```

🔍 উদ্দেশ্য:
একটি প্লেইন টেক্সট পাসওয়ার্ড নিয়ে তা হ্যাশ করে password ফিল্ডে সংরক্ষণ করা। এটি অবশ্যই ব্যবহার করতে হবে, সরাসরি password অ্যাসাইন করা যাবে না।

Line-by-Line বিশ্লেষণ:

· Line 1: def set_password(self, raw_password): – মেথড ডিফাইন, একটি প্যারামিটার নেয় (প্লেইন পাসওয়ার্ড)।
· Line 2: self.password = make_password(raw_password) – make_password() ফাংশন ব্যবহার করে হ্যাশ তৈরি করে password ফিল্ডে সেট করে।
· Line 3: self._password = raw_password – একটি প্রাইভেট অ্যাট্রিবিউটে প্লেইন পাসওয়ার্ড সংরক্ষণ করে (শুধুমাত্র মেমোরিতে, ডাটাবেসে নয়)। এটি ব্যবহার করা হয় যাতে check_password()-এর সময় আবার হ্যাশ না করতে হয় (যদি পাসওয়ার্ড সবেমাত্র সেট করা হয়)।

ব্যবহার:

```python
user = User.objects.get(id=1)
user.set_password('new_secure_password')
user.save()
```

---

৫.২ check_password() মেথড – পাসওয়ার্ড যাচাই

Django Source Code (AbstractBaseUser থেকে):

```python
def check_password(self, raw_password):
    """
    Return a boolean of whether the raw_password was correct. Handles
    hashing formats behind the scenes.
    """
    def setter(raw_password):
        self.set_password(raw_password)
        # Password hash upgrades shouldn't be considered password changes.
        self._password = None
        self.save(update_fields=['password'])
    return check_password(raw_password, self.password, setter)
```

🔍 উদ্দেশ্য:
প্রদত্ত প্লেইন পাসওয়ার্ডটি সংরক্ষিত হ্যাশের সাথে মেলে কিনা তা যাচাই করা।

Line-by-Line বিশ্লেষণ:

· Line 1: def check_password(self, raw_password): – মেথড ডিফাইন।
· Line 4: def setter(raw_password): – একটি অভ্যন্তরীণ ফাংশন, যা পাসওয়ার্ড আপডেট করার জন্য ব্যবহার করা হয় (যদি হ্যাশ আপগ্রেডের প্রয়োজন হয়)।
· Line 5: self.set_password(raw_password) – নতুন হ্যাশ তৈরি করে।
· Line 6: self._password = None – মেমোরি থেকে প্লেইন পাসওয়ার্ড মুছে ফেলা।
· Line 7: self.save(update_fields=['password']) – শুধু password ফিল্ড আপডেট করে ডাটাবেসে সেভ করে (অন্যান্য ফিল্ড অপরিবর্তিত রাখে)।
· Line 8: return check_password(raw_password, self.password, setter) – check_password() ফাংশন কল করে, যা হ্যাশ মিলায়। যদি হ্যাশ আপগ্রেডের প্রয়োজন হয় (যেমন পুরনো অ্যালগোরিদম থেকে নতুন অ্যালগোরিদমে), তবে setter কল করা হয়।

ব্যবহার:

```python
if user.check_password('my_password'):
    print("Password is correct")
else:
    print("Invalid password")
```

---

৫.৩ get_full_name() মেথড – পূর্ণ নাম ফেরত

Django Source Code:

```python
def get_full_name(self):
    """
    Return the first_name plus the last_name, with a space in between.
    """
    full_name = '%s %s' % (self.first_name, self.last_name)
    return full_name.strip()
```

🔍 উদ্দেশ্য:
first_name এবং last_name একত্রিত করে পূর্ণ নাম ফেরত দেওয়া। যদি কোনো অংশ খালি থাকে, তবে শুধু উপলব্ধ অংশ ফেরত দেয়।

উদাহরণ:

```python
user.first_name = 'Rahim'
user.last_name = 'Khan'
print(user.get_full_name())  # Output: Rahim Khan
```

---

৫.৪ get_short_name() মেথড – সংক্ষিপ্ত নাম ফেরত

Django Source Code:

```python
def get_short_name(self):
    """Return the short name for the user."""
    return self.first_name
```

🔍 উদ্দেশ্য:
শুধু first_name ফেরত দেওয়া। যদি খালি থাকে, তবে খালি স্ট্রিং ফেরত দেয়।

---

৫.৫ has_perm() মেথড – Permission আছে কিনা চেক

Django Source Code (PermissionsMixin থেকে):

```python
def has_perm(self, perm, obj=None):
    """
    Return True if the user has the specified permission. Query all
    available auth backends. If an object is provided, check permissions
    for that object.
    """
    if self.is_superuser:
        return True
    if obj is not None:
        return _user_has_perm(self, perm, obj)
    else:
        return _user_has_perm(self, perm)
```

🔍 উদ্দেশ্য:
ব্যবহারকারীর নির্দিষ্ট Permission আছে কিনা চেক করা। perm সাধারণত 'app_label.codename' ফরম্যাটে হয় (যেমন 'blog.add_post')।

Line-by-Line বিশ্লেষণ:

· Line 1: def has_perm(self, perm, obj=None): – perm হলো Permission-এর নাম, obj ঐচ্ছিক (Object-Level Permission-এর জন্য)।
· Line 2-3: if self.is_superuser: return True – যদি সুপার ইউজার হয়, তবে সব Permission আছে বলে ধরে নেওয়া হয়।
· Line 4-5: if obj is not None: return _user_has_perm(self, perm, obj) – যদি কোনো Object দেওয়া থাকে, তবে Object-Level Permission চেক করা হয় (যার জন্য Third-party প্যাকেজ যেমন django-guardian প্রয়োজন)।
· Line 6: else: return _user_has_perm(self, perm) – অন্যথায় সাধারণ Permission চেক করা হয়।

ব্যবহার:

```python
if user.has_perm('blog.change_post'):
    # পোস্ট এডিট করতে পারে
```

---

৫.৬ has_module_perms() মেথড – মডিউল Permission চেক

Django Source Code:

```python
def has_module_perms(self, app_label):
    """
    Return True if the user has any permissions in the given app label.
    """
    if self.is_superuser:
        return True
    return _user_has_module_perms(self, app_label)
```

🔍 উদ্দেশ্য:
নির্দিষ্ট অ্যাপে (যেমন 'blog') ব্যবহারকারীর কোনো Permission আছে কিনা চেক করা। Django Admin-এ মডেলগুলো দেখানোর জন্য এটি ব্যবহার করা হয়।

---

৫.৭ email_user() মেথড – ইমেইল পাঠানো

Django Source Code:

```python
def email_user(self, subject, message, from_email=None, **kwargs):
    """Send an email to this user."""
    send_mail(subject, message, from_email, [self.email], **kwargs)
```

🔍 উদ্দেশ্য:
ব্যবহারকারীর ইমেইল ঠিকানায় ইমেইল পাঠানো। এটি send_mail() ফাংশন ব্যবহার করে।

ব্যবহার:

```python
user.email_user(
    subject='Welcome!',
    message='Thanks for joining our platform.',
    from_email='noreply@example.com'
)
```

---

৬. User Model-এর Internal Architecture – Inheritance Hierarchy

Django User Model-এর সম্পূর্ণ Inheritance Hierarchy নিচে দেখানো হলো:

```
object
  └── AbstractBaseUser
        ├── Password 필드, set_password(), check_password(), last_login
        └── PermissionsMixin
              ├── is_superuser, groups, user_permissions
              ├── has_perm(), has_module_perms(), get_group_permissions()
              └── get_all_permissions()
                    └── AbstractUser
                          ├── username, first_name, last_name, email
                          ├── is_staff, is_active, date_joined
                          └── get_full_name(), get_short_name()
                                └── User (ডিফল্ট User Model)
                                      └── Meta: swappable = 'AUTH_USER_MODEL'
```

প্রতিটি স্তরের ভূমিকা:

1. AbstractBaseUser:
   · পাসওয়ার্ড ম্যানেজমেন্ট (set_password, check_password)।
   · last_login ফিল্ড।
   · get_session_auth_hash() মেথড (সেশন নিরাপত্তার জন্য)।
   · এটি ডিফল্ট User-এর মূল ভিত্তি।
2. PermissionsMixin:
   · is_superuser, groups, user_permissions ফিল্ড।
   · Permission চেক করার সব মেথড (has_perm, has_module_perms, ইত্যাদি)।
   · এটি আলাদা Mixin, যাতে অন্য মডেলেও Permission যোগ করা যায়।
3. AbstractUser:
   · AbstractBaseUser এবং PermissionsMixin উভয় থেকে Inherit করে।
   · username, first_name, last_name, email, is_staff, is_active, date_joined ফিল্ড যোগ করে।
   · get_full_name(), get_short_name() মেথড যোগ করে।
   · USERNAME_FIELD = 'username' এবং REQUIRED_FIELDS = ['email'] সেট করে।
4. User:
   · AbstractUser থেকে Inherit করে।
   · কোনো নতুন ফিল্ড যোগ করে না।
   · Meta ক্লাসে swappable = 'AUTH_USER_MODEL' সেট করে, যা Django কে বলে যে এই মডেলটি Swap করা যায় (Custom User Model-এর জন্য)।

---

৭. User Model-এর Lifecycle – তৈরি, সংরক্ষণ, আপডেট এবং ডিলিট

৭.১ Creation (তৈরি)

User তৈরি হয় যখন:

· User.objects.create_user() কল করা হয়।
· User.objects.create_superuser() কল করা হয়।
· UserCreationForm ব্যবহার করে ফর্ম সাবমিট করা হয়।

Lifecycle ধাপ:

1. মেমোরিতে User Instance তৈরি হয়।
2. set_password() পাসওয়ার্ড হ্যাশ করে।
3. save() ডাটাবেসে সংরক্ষণ করে।
4. post_save Signal পাঠানো হয় (যদি থাকে)।

৭.২ Update (আপডেট)

User আপডেট হয় যখন:

· সরাসরি ফিল্ড অ্যাসাইন করে save() কল করা হয়।
· set_password() কল করে তারপর save() করা হয়।

Lifecycle ধাপ:

1. ফিল্ডের মান পরিবর্তন করা হয়।
2. save() কল করলে Django pre_save Signal পাঠায়।
3. ডাটাবেসে UPDATE Query চালায়।
4. post_save Signal পাঠায়।

৭.৩ Delete (ডিলিট)

User ডিলিট হয় যখন:

· user.delete() কল করা হয়।
· Admin প্যানেল থেকে ডিলিট করা হয়।

Lifecycle ধাপ:

1. pre_delete Signal পাঠায়।
2. ডাটাবেস থেকে রো ডিলিট করে।
3. post_delete Signal পাঠায়।

⚠️ গুরুত্বপূর্ণ: সাধারণত User ডিলিট না করে is_active=False করে নিষ্ক্রিয় করা উচিত, যাতে রেফারেন্সিয়াল ইন্টেগ্রিটি বজায় থাকে (অন্যান্য মডেল যদি ForeignKey দিয়ে User-কে উল্লেখ করে)।

---

৮. ডিফল্ট User Model-এর সীমাবদ্ধতা এবং কেন Custom User Model প্রয়োজন

ডিফল্ট User Model যদিও অনেক কাজ করে,但其 কিছু সীমাবদ্ধতা রয়েছে:

1. অতিরিক্ত ফিল্ড যোগ করা যায় না: আপনি চাইলে ফোন নম্বর, জন্ম তারিখ, প্রোফাইল পিকচারের মতো ফিল্ড ডিফল্ট User-এ যোগ করতে পারবেন না।
2. ইউজারনেম বাধ্যতামূলক: ডিফল্ট User-এ ইউজারনেম আবশ্যক, কিন্তু অনেক অ্যাপ্লিকেশনে ইমেইল দিয়ে লগইন করানো বেশি সুবিধাজনক।
3. ইমেইল অনন্য নয়: ডিফল্ট User-এ ইমেইল ফিল্ড unique=True নয়, তাই একাধিক User একই ইমেইল ব্যবহার করতে পারে।
4. অ্যাবস্ট্রাক্ট বেস ক্লাস: ডিফল্ট User সরাসরি ব্যবহার করলে পরে Custom Model-এ Migrate করা অত্যন্ত কঠিন (যদি না swappable কনফিগারেশন ব্যবহার করা হয়)।

সমাধান: Project শুরু থেকেই Custom User Model তৈরি করা। Django এটি করার জন্য AbstractUser এবং AbstractBaseUser সরবরাহ করে।

---

৯. Custom User Model তৈরি করার সম্পূর্ণ প্রক্রিয়া

৯.১ AbstractUser ব্যবহার করে Custom User Model

AbstractUser ডিফল্ট User-এর সব ফিল্ড ধারণ করে এবং তাতে নতুন ফিল্ড যোগ করা যায়।

ধাপ ১: নতুন Model তৈরি করা (models.py):

```python
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    phone = models.CharField(max_length=15, blank=True, null=True)
    date_of_birth = models.DateField(blank=True, null=True)
    profile_picture = models.ImageField(upload_to='profiles/', blank=True, null=True)

    def __str__(self):
        return self.username
```

ধাপ ২: settings.py-তে AUTH_USER_MODEL সেট করা:

```python
AUTH_USER_MODEL = 'myapp.User'
```

ধাপ ৩: Migrations তৈরি ও প্রয়োগ:

```bash
python manage.py makemigrations
python manage.py migrate
```

৯.২ AbstractBaseUser ব্যবহার করে সম্পূর্ণ কাস্টম User Model

যদি আপনি ডিফল্ট User-এর কোনো ফিল্ডও রাখতে না চান (যেমন username বাদ দিয়ে ইমেইল দিয়ে লগইন), তবে AbstractBaseUser ব্যবহার করুন।

ধাপ ১: Custom User Model (models.py):

```python
from django.contrib.auth.models import AbstractBaseUser, BaseUserManager, PermissionsMixin
from django.db import models

class CustomUserManager(BaseUserManager):
    def create_user(self, email, password=None, **extra_fields):
        if not email:
            raise ValueError('Email is required')
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save()
        return user

    def create_superuser(self, email, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        return self.create_user(email, password, **extra_fields)

class User(AbstractBaseUser, PermissionsMixin):
    email = models.EmailField(unique=True)
    first_name = models.CharField(max_length=30)
    last_name = models.CharField(max_length=30)
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)
    date_joined = models.DateTimeField(auto_now_add=True)

    objects = CustomUserManager()

    USERNAME_FIELD = 'email'
    REQUIRED_FIELDS = ['first_name', 'last_name']

    def __str__(self):
        return self.email
```

ধাপ ২: settings.py-তে AUTH_USER_MODEL = 'myapp.User' সেট করুন।

---

১০. Skillion Project-এ Custom User Model-এর বাস্তবায়ন (Skillion Implementation)

Skillion একটি Learning Management System (LMS) যেখানে Student, Teacher, এবং Admin—তিন ধরনের User রয়েছে। আমরা AbstractUser থেকে Inherit করে নিচের Custom User Model তৈরি করেছি:

```python
# Skillion/core/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    USER_TYPE_CHOICES = (
        ('student', 'Student'),
        ('teacher', 'Teacher'),
        ('admin', 'Admin'),
    )
    user_type = models.CharField(max_length=10, choices=USER_TYPE_CHOICES, default='student')
    phone = models.CharField(max_length=15, blank=True, null=True)
    address = models.TextField(blank=True, null=True)
    profile_picture = models.ImageField(upload_to='profiles/', blank=True, null=True)
    bio = models.TextField(blank=True, null=True)

    def is_student(self):
        return self.user_type == 'student'

    def is_teacher(self):
        return self.user_type == 'teacher'

    def is_admin_user(self):
        return self.user_type == 'admin'

    def __str__(self):
        return f"{self.username} ({self.get_user_type_display()})"
```

ব্যাখ্যা:

· user_type ফিল্ড ব্যবহারকারীর ভূমিকা নির্ধারণ করে।
· is_student(), is_teacher() ইত্যাদি মেথড View-এ Authorization চেক করতে সাহায্য করে।
· profile_picture ব্যবহারকারীর প্রোফাইল ছবি সংরক্ষণ করে।
· bio এবং address অতিরিক্ত তথ্য সংরক্ষণ করে।

Settings-এ:

```python
# Skillion/settings.py
AUTH_USER_MODEL = 'core.User'
```

---

───────────
📝 সারাংশ (Summary) – প্রথম অংশ
─────────────────────

১. User Model হলো Django Authentication System-এর কেন্দ্রীয় মডেল, যা ব্যবহারকারীর সকল তথ্য সংরক্ষণ করে।
২. ডিফল্ট User Model-এ ১০টি ফিল্ড রয়েছে: username, password, email, first_name, last_name, is_staff, is_active, is_superuser, last_login, date_joined।
৩. প্রতিটি ফিল্ডের নিজস্ব ডেটা টাইপ, অপশন, এবং ভ্যালিডেশন রয়েছে।
৪. UserManager create_user(), create_superuser(), এবং get_by_natural_key() মেথড সরবরাহ করে।
৫. গুরুত্বপূর্ণ মেথড: set_password(), check_password(), has_perm(), get_full_name()।
৬. User Model AbstractBaseUser, PermissionsMixin, এবং AbstractUser থেকে Inherit করে।
৭. ডিফল্ট User Model-এর সীমাবদ্ধতা রয়েছে, তাই Project শুরু থেকেই Custom User Model তৈরি করা উচিত।
৮. Skillion Project-এ AbstractUser থেকে Inherit করে user_type, phone, profile_picture সহ Custom User Model তৈরি করা হয়েছে।

⚠️ সাধারণ ভুল (Common Mistakes) – প্রথম অংশ
───────────────────────────────────────────────

১. ❌ set_password() ব্যবহার না করে সরাসরি password অ্যাসাইন করা।
২. ❌ Project শুরুতে Custom User Model তৈরি না করা (পরে Migrate করা অত্যন্ত কঠিন)।
৩. ❌ USERNAME_FIELD এবং REQUIRED_FIELDS সঠিকভাবে সেট না করা (Custom Model-এ)।
四是 ❌ is_active=False ব্যবহার না করে User ডিলিট করা (যা ForeignKey ভঙ্গ করতে পারে)।
五是 ❌ Email ফিল্ডে unique=True না দেওয়া (যদি ইমেইল দিয়ে লগইন করাতে চান)।

💡 পেশাদার টিপস (Professional Tips) – প্রথম অংশ
─────────────────────────────────────────────────

১. Custom User Model: নতুন Project শুরু করতেই AbstractUser থেকে Inherit করে Custom Model তৈরি করুন এবং AUTH_USER_MODEL সেট করুন। এমনকি যদি এখন কোনো অতিরিক্ত ফিল্ডের প্রয়োজন না থাকে, তবুও করুন—ভবিষ্যতে Migrate করা অত্যন্ত কঠিন হবে।
二是 Username Field: যদি ইমেইল দিয়ে লগইন করাতে চান, তবে USERNAME_FIELD = 'email' সেট করুন এবং username ফিল্ড বাদ দিন (যদি AbstractBaseUser ব্যবহার করেন)।
三是 Password Validation: AUTH_PASSWORD_VALIDATORS কঠোরভাবে কনফিগার করুন, বিশেষ করে UserAttributeSimilarityValidator যাতে পাসওয়ার্ড ইউজারনাম বা ইমেইলের সাথে মিল না হয়।
四是 Model Methods: Custom User Model-এ হেল্পার মেথড যোগ করুন (যেমন is_student()) যাতে View-এ সহজে চেক করা যায়।
五是 Signals: User তৈরি বা আপডেটের সময় Signal ব্যবহার করুন (যেমন প্রোফাইল মডেল তৈরি করা)।

---

এখানে অধ্যায় ১২২-এর প্রথম বড় অংশ শেষ হলো। আমি এখনও বাকি অংশ লিখিনি, যেখানে থাকবে:

· User Model-এর সাথে সম্পর্কিত Fields-এর আরও বিস্তারিত (যেমন groups, user_permissions)।
· PermissionsMixin-এর সব মেথডের Line-by-Line বিশ্লেষণ।
· AbstractBaseUser-এর Source Code-এর সম্পূর্ণ বিশ্লেষণ।
· User Model-এর Migrations এবং swappable কনফিগারেশন।
· User Model-এর Performance Optimization টিপস।
· আরও Real-World উদাহরণ এবং Skillion Project-এর বাকি অংশ।

আপনি "Continue" বললে আমি বাকি অংশ লিখব। অথবা "পরিবর্তন চাই" বললে আমি অন্য কোনো অংশ পরিবর্তন করব।





আপনার "Continue"-এর অর্থ আমি বুঝতে পেরেছি। এখন আমি অধ্যায় ১২২-এর বাকি অংশ লিখছি, যা আগের অংশের চেয়েও বেশি বিস্তারিত হবে। এখানে আমি PermissionsMixin-এর সব মেথডের Line-by-Line বিশ্লেষণ, AbstractBaseUser-এর Source Code-এর সম্পূর্ণ বিশ্লেষণ, groups এবং user_permissions ফিল্ডের বিস্তারিত, User Model-এর Migrations এবং swappable কনফিগারেশন, Performance Optimization, এবং Skillion Project-এর বাকি অংশ কভার করব। কোনোকিছু সংক্ষিপ্ত বা স্কিপ করব না।

---

১১. PermissionsMixin – সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)

PermissionsMixin হলো Django-র একটি Mixin ক্লাস যা AbstractBaseUser-এর সাথে যুক্ত হয়ে User-কে Permission এবং Group ব্যবস্থাপনার সব সুবিধা দেয়। এটি django.contrib.auth.models-এ অবস্থিত। নিচে এর সম্পূর্ণ Source Code থেকে গুরুত্বপূর্ণ অংশগুলো বিশ্লেষণ করছি।

১১.১ PermissionsMixin-এর সম্পূর্ণ কাঠামো

```python
class PermissionsMixin(models.Model):
    is_superuser = models.BooleanField(
        default=False,
        help_text='Designates that this user has all permissions without explicitly assigning them.',
    )
    groups = models.ManyToManyField(
        Group,
        verbose_name='groups',
        blank=True,
        help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.',
        related_name='user_set',
        related_query_name='user',
    )
    user_permissions = models.ManyToManyField(
        Permission,
        verbose_name='user permissions',
        blank=True,
        help_text='Specific permissions for this user.',
        related_name='user_set',
        related_query_name='user',
    )

    class Meta:
        abstract = True

    def get_group_permissions(self, obj=None):
        """
        Return a list of permission strings that this user has through their groups.
        """
        permissions = set()
        for group in self.groups.all():
            permissions.update(group.permissions.all())
        return permissions

    def get_all_permissions(self, obj=None):
        if self.is_superuser:
            return set()
        if not self.is_active:
            return set()
        return self.get_group_permissions() | self.get_user_permissions()

    def get_user_permissions(self, obj=None):
        if self.is_superuser:
            return set()
        if not self.is_active:
            return set()
        return set(self.user_permissions.all())

    def has_perm(self, perm, obj=None):
        if self.is_superuser:
            return True
        if not self.is_active:
            return False
        if obj is not None:
            return _user_has_perm(self, perm, obj)
        return _user_has_perm(self, perm)

    def has_perms(self, perm_list, obj=None):
        return all(self.has_perm(perm, obj) for perm in perm_list)

    def has_module_perms(self, app_label):
        if self.is_superuser:
            return True
        if not self.is_active:
            return False
        return _user_has_module_perms(self, app_label)

    def get_all_permissions(self, obj=None):
        if self.is_superuser:
            return set()
        if not self.is_active:
            return set()
        return self.get_group_permissions() | self.get_user_permissions()
```

এখন প্রতিটি অংশ আলাদাভাবে বিশ্লেষণ করছি।

---

১১.২ is_superuser ফিল্ড – সর্বোচ্চ অনুমতি

```python
is_superuser = models.BooleanField(
    default=False,
    help_text='Designates that this user has all permissions without explicitly assigning them.',
)
```

🔍 উদ্দেশ্য:
এই ফিল্ডটি নির্ধারণ করে যে User-কে সব Permission দেওয়া হয়েছে কিনা। is_superuser=True হলে User-কে কোনো আলাদা Permission বা Group-এ যোগ করার প্রয়োজন নেই—সে সবকিছু করতে পারে।

📝 ডেটা টাইপ: BooleanField – True বা False।

📋 ডিফল্ট মান: False – সাধারণ User সুপার ইউজার নয়।

🧠 Internal Behaviour:
has_perm(), has_module_perms(), get_all_permissions() ইত্যাদি মেথড প্রথমে এই ফিল্ড চেক করে। যদি True হয়, তবে কোনো Permission চেক না করেই True রিটার্ন করে অথবা খালি সেট রিটার্ন করে (কারণ সুপার ইউজারের সব Permission আছে, আলাদা তালিকা রাখার প্রয়োজন নেই)।

---

১১.৩ groups ফিল্ড – ManyToMany সম্পর্ক

```python
groups = models.ManyToManyField(
    Group,
    verbose_name='groups',
    blank=True,
    help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.',
    related_name='user_set',
    related_query_name='user',
)
```

🔍 উদ্দেশ্য:
User-কে এক বা একাধিক Group-এর সাথে যুক্ত করা। একটি Group হলো Permission-এর একটি সংগ্রহ। যখন কোনো User একটি Group-এর সদস্য হয়, তখন সে সেই Group-এর সব Permission পায়। এটি Permission ব্যবস্থাপনাকে সহজ করে—আপনি আলাদাভাবে ১০০ জন User-কে Permission দেবেন না, বরং একটি Group তৈরি করে তাতে Permission দিন, এবং User-দের সেই Group-এ যোগ করুন।

📝 ডেটা টাইপ: ManyToManyField – এটি ডাটাবেসে একটি পৃথক Junction Table তৈরি করে, যা User এবং Group-এর মধ্যে সম্পর্ক সংরক্ষণ করে।

📋 প্যারামিটার ও অপশনসমূহ:

· Group – এটি অন্য একটি মডেল, যা django.contrib.auth.models.Group-এ সংজ্ঞায়িত।
· verbose_name='groups' – Admin-এ এই ফিল্ডের লেবেল।
· blank=True – User-কে কোনো Group-এ না রাখলেও চলে।
· help_text – Admin-এ সাহায্য টেক্সট।
· related_name='user_set' – Group মডেল থেকে User-দের খোঁজার জন্য Reverse Relation-এর নাম। যেমন group.user_set.all()।
· related_query_name='user' – ফিল্টার করার সময় ব্যবহারের জন্য। যেমন Group.objects.filter(user=some_user)।

⚙️ Internal Behaviour:
যখন get_group_permissions() কল করা হয়, তখন এটি self.groups.all() থেকে সব Group নেয় এবং প্রতিটি Group-এর সব Permission সংগ্রহ করে।

---

১১.৪ user_permissions ফিল্ড – সরাসরি Permission

```python
user_permissions = models.ManyToManyField(
    Permission,
    verbose_name='user permissions',
    blank=True,
    help_text='Specific permissions for this user.',
    related_name='user_set',
    related_query_name='user',
)
```

🔍 উদ্দেশ্য:
User-কে সরাসরি নির্দিষ্ট Permission দেওয়ার জন্য। Group-এর মাধ্যমে Permission দেওয়ার পাশাপাশি, আপনি চাইলে কোনো User-কে আলাদাভাবে একটি নির্দিষ্ট Permission দিতে পারেন (যা Group-এর Permission-এর সাথে যুক্ত হয়)।

📝 ডেটা টাইপ: ManyToManyField – User এবং Permission-এর মধ্যে সম্পর্ক।

📋 অপশন:
blank=True – কোনো সরাসরি Permission না থাকলেও চলে।

⚙️ Internal Behaviour:
get_user_permissions() মেথড এই ফিল্ড থেকে সব Permission সংগ্রহ করে।

---

১১.৫ get_group_permissions() মেথড – Group-এর Permission তালিকা

```python
def get_group_permissions(self, obj=None):
    """
    Return a list of permission strings that this user has through their groups.
    """
    permissions = set()
    for group in self.groups.all():
        permissions.update(group.permissions.all())
    return permissions
```

🔍 উদ্দেশ্য:
User-এর সব Group-এর Permission-গুলো সংগ্রহ করে একটি সেটে ফেরত দেওয়া।

Line-by-Line বিশ্লেষণ:

· Line 1: def get_group_permissions(self, obj=None): – মেথড ডিফাইন। obj প্যারামিটার虽然 এখানে ব্যবহার করা হয় না (কারণ Group-এর Permission Object-Level নয়), তবে API-এর সামঞ্জস্যের জন্য রাখা হয়েছে।
· Line 2: permissions = set() – একটি খালি সেট তৈরি করা। সেট ব্যবহার করা হয় কারণ ডুপ্লিকেট Permission দরকার নেই।
· Line 3: for group in self.groups.all(): – User-এর সব Group-এর উপর লুপ চালানো।
· Line 4: permissions.update(group.permissions.all()) – বর্তমান Group-এর সব Permission সেটে যোগ করা।
· Line 5: return permissions – সব Permission-এর সেট ফেরত দেওয়া।

ব্যবহার:

```python
perms = user.get_group_permissions()
# Output: {'blog.add_post', 'blog.change_post', ...}
```

---

১১.৬ get_user_permissions() মেথড – সরাসরি Permission তালিকা

```python
def get_user_permissions(self, obj=None):
    if self.is_superuser:
        return set()
    if not self.is_active:
        return set()
    return set(self.user_permissions.all())
```

🔍 উদ্দেশ্য:
User-এর সরাসরি দেওয়া Permission-গুলোর সেট ফেরত দেওয়া।

Line-by-Line বিশ্লেষণ:

· Line 1: def get_user_permissions(self, obj=None): – মেথড ডিফাইন।
· Line 2: if self.is_superuser: return set() – সুপার ইউজারের সব Permission থাকে, তাই আলাদা তালিকা ফেরত দেওয়ার প্রয়োজন নেই।
· Line 3: if not self.is_active: return set() – নিষ্ক্রিয় User-এর কোনো Permission নেই।
· Line 4: return set(self.user_permissions.all()) – user_permissions ManyToMany ফিল্ড থেকে সব Permission নিয়ে সেট বানানো।

---

১১.৭ get_all_permissions() মেথড – সব Permission একত্রে

```python
def get_all_permissions(self, obj=None):
    if self.is_superuser:
        return set()
    if not self.is_active:
        return set()
    return self.get_group_permissions() | self.get_user_permissions()
```

🔍 উদ্দেশ্য:
User-এর সব Permission (Group থেকে + সরাসরি) একত্রে ফেরত দেওয়া।

Line-by-Line বিশ্লেষণ:

· Line 1: def get_all_permissions(self, obj=None): – মেথড ডিফাইন।
· Line 2: if self.is_superuser: return set() – সুপার ইউজারের সব Permission আছে, তাই খালি সেট ফেরত দেওয়া (কারণ সব Permission আছে বলে ধরে নেওয়া হয়)।
· Line 3: if not self.is_active: return set() – নিষ্ক্রিয় User-এর কোনো Permission নেই।
· Line 4: return self.get_group_permissions() | self.get_user_permissions() – Group-এর Permission এবং সরাসরি Permission-এর Union (যোগফল) ফেরত দেওয়া। | অপারেটর সেটের Union বোঝায়।

---

১১.৮ has_perm() মেথড – নির্দিষ্ট Permission আছে কিনা

```python
def has_perm(self, perm, obj=None):
    if self.is_superuser:
        return True
    if not self.is_active:
        return False
    if obj is not None:
        return _user_has_perm(self, perm, obj)
    return _user_has_perm(self, perm)
```

🔍 উদ্দেশ্য:
User-এর নির্দিষ্ট Permission আছে কিনা চেক করা। perm সাধারণত 'app_label.codename' ফরম্যাটে হয় (যেমন 'blog.add_post')।

Line-by-Line বিশ্লেষণ:

· Line 1: def has_perm(self, perm, obj=None): – perm হলো Permission-এর নাম, obj ঐচ্ছিক (Object-Level Permission-এর জন্য)।
· Line 2: if self.is_superuser: return True – সুপার ইউজারের সব Permission আছে।
· Line 3: if not self.is_active: return False – নিষ্ক্রিয় User-এর কোনো Permission নেই।
· Line 4: if obj is not None: return _user_has_perm(self, perm, obj) – যদি কোনো Object দেওয়া থাকে, তবে _user_has_perm() ফাংশন কল করা হয়, যা Object-Level Permission চেক করে। এটি ডিফল্টভাবে Django-তে সমর্থিত নয় (শুধু Model-Level Permission), তবে Third-party প্যাকেজ (যেমন django-guardian) এটি ইমপ্লিমেন্ট করে।
· Line 5: return _user_has_perm(self, perm) – অন্যথায় সাধারণ Permission চেক করা হয়।

_user_has_perm() ফাংশন কী করে:
এটি django.contrib.auth.models-এ সংজ্ঞায়িত। এটি User-এর Group এবং সরাসরি Permission-এর মধ্যে perm খোঁজে। যদি পাওয়া যায়, True রিটার্ন করে।

---

১১.৯ has_perms() মেথড – একাধিক Permission চেক

```python
def has_perms(self, perm_list, obj=None):
    return all(self.has_perm(perm, obj) for perm in perm_list)
```

🔍 উদ্দেশ্য:
একাধিক Permission-এর তালিকা দেওয়া হলে সবগুলো আছে কিনা চেক করা। সবগুলো থাকলে True, নইলে False।

Line-by-Line বিশ্লেষণ:

· Line 1: def has_perms(self, perm_list, obj=None): – perm_list হলো Permission-এর লিস্ট।
· Line 2: return all(self.has_perm(perm, obj) for perm in perm_list) – all() ফাংশন প্রতিটি Permission-এর জন্য has_perm() কল করে। সবগুলো True হলে True রিটার্ন করে, নইলে False।

ব্যবহার:

```python
if user.has_perms(['blog.add_post', 'blog.change_post']):
    # User-এর উভয় Permission আছে
```

---

১১.১০ has_module_perms() মেথড – অ্যাপ Permission চেক

```python
def has_module_perms(self, app_label):
    if self.is_superuser:
        return True
    if not self.is_active:
        return False
    return _user_has_module_perms(self, app_label)
```

🔍 উদ্দেশ্য:
নির্দিষ্ট অ্যাপে (যেমন 'blog') User-এর কোনো Permission আছে কিনা চেক করা। Django Admin-এ এটি ব্যবহার করা হয় কোন অ্যাপের মডেলগুলো User-কে দেখাতে হবে তা নির্ধারণ করতে।

Line-by-Line বিশ্লেষণ:

· Line 1: def has_module_perms(self, app_label): – app_label হলো অ্যাপের নাম (যেমন 'blog')।
· Line 2: if self.is_superuser: return True – সুপার ইউজারের সব অ্যাপে Permission আছে।
· Line 3: if not self.is_active: return False – নিষ্ক্রিয় User-এর কোনো Permission নেই।
· Line 4: return _user_has_module_perms(self, app_label) – _user_has_module_perms() ফাংশন চেক করে যে User-এর ওই অ্যাপের কোনো Permission আছে কিনা।

_user_has_module_perms() ফাংশন কী করে:
এটি User-এর সব Permission-এর মধ্যে app_label অংশটি খোঁজে। যদি কোনো Permission-এর app_label মেলে, তবে True রিটার্ন করে।

---

১২. AbstractBaseUser – সম্পূর্ণ Source Code বিশ্লেষণ

AbstractBaseUser হলো Django-র Base User Model, যা পাসওয়ার্ড ম্যানেজমেন্ট এবং last_login ফিল্ড সরবরাহ করে। এটি django.contrib.auth.models-এ অবস্থিত। নিচে এর Source Code-এর গুরুত্বপূর্ণ অংশগুলো বিশ্লেষণ করছি।

```python
class AbstractBaseUser(models.Model):
    password = models.CharField(_('password'), max_length=128)
    last_login = models.DateTimeField(_('last login'), blank=True, null=True)

    is_active = True  # ডিফল্ট True, কিন্তু Subclass-এ ওভাররাইড করা যায়

    REQUIRED_FIELDS = []
    USERNAME_FIELD = 'username'

    class Meta:
        abstract = True

    def __str__(self):
        return self.get_username()

    def get_username(self):
        return getattr(self, self.USERNAME_FIELD)

    def clean(self):
        setattr(self, self.USERNAME_FIELD, self.normalize_username(self.get_username()))

    def save(self, *args, **kwargs):
        super().save(*args, **kwargs)
        if self._password is not None:
            password_done.send(sender=self.__class__, instance=self, password=self._password)
            self._password = None

    def set_password(self, raw_password):
        self.password = make_password(raw_password)
        self._password = raw_password

    def check_password(self, raw_password):
        def setter(raw_password):
            self.set_password(raw_password)
            self._password = None
            self.save(update_fields=['password'])
        return check_password(raw_password, self.password, setter)

    def set_unusable_password(self):
        self.password = make_password(None)

    def has_usable_password(self):
        return is_password_usable(self.password)

    def get_session_auth_hash(self):
        """
        Return a hash of the user's password for session invalidation.
        """
        key_salt = "django.contrib.auth.models.AbstractBaseUser.get_session_auth_hash"
        return salted_hmac(key_salt, self.password).hexdigest()

    @classmethod
    def normalize_username(cls, username):
        return unicodedata.normalize('NFKC', username) if isinstance(username, str) else username
```

এখন প্রতিটি অংশ বিশ্লেষণ করছি।

---

১২.১ password ফিল্ড – হ্যাশকৃত পাসওয়ার্ড

```python
password = models.CharField(_('password'), max_length=128)
```

🔍 উদ্দেশ্য:
পাসওয়ার্ডের হ্যাশ সংরক্ষণ করা। কখনো প্লেইন টেক্সট সংরক্ষণ করা হয় না।

📝 ডেটা টাইপ: CharField – সর্বোচ্চ ১২৮ অক্ষর। যদিও আধুনিক হ্যাশ (যেমন Argon2) ১২৮ অক্ষরের বেশি হতে পারে, Django ৪.০-তে এটি max_length=128 থেকে বাড়ানো হয়েছে। তবে ডিফল্ট এখনও ১২৮।

---

১২.২ last_login ফিল্ড – শেষ লগইনের সময়

```python
last_login = models.DateTimeField(_('last login'), blank=True, null=True)
```

🔍 উদ্দেশ্য:
User সর্বশেষ কখন লগইন করেছে, তা সংরক্ষণ করা। login() ফাংশন এটি স্বয়ংক্রিয়ভাবে আপডেট করে।

📝 ডেটা টাইপ: DateTimeField – তারিখ ও সময়।

📋 অপশন:
blank=True, null=True – প্রথম লগইনের আগে এটি খালি থাকতে পারে।

---

১২.৩ is_active অ্যাট্রিবিউট – অ্যাকাউন্ট সক্রিয়তা

```python
is_active = True
```

🔍 উদ্দেশ্য:
এটি একটি Class Attribute, যা ডিফল্ট True। Subclass (যেমন AbstractUser) এটি BooleanField হিসেবে ওভাররাইড করে। এটি ডাটাবেসে সংরক্ষিত ফিল্ড নয়, বরং Subclass-এ এটি ওভাররাইড করতে হয়।

---

১২.৪ get_username() মেথড – ইউজারনেম ফেরত

```python
def get_username(self):
    return getattr(self, self.USERNAME_FIELD)
```

🔍 উদ্দেশ্য:
USERNAME_FIELD (যা ডিফল্ট 'username')-এর মান ফেরত দেওয়া। এটি নমনীয়তা আনে—যদি আপনি USERNAME_FIELD = 'email' সেট করেন, তাহলে এটি ইমেইল ফেরত দেবে।

---

১২.৫ normalize_username() ক্লাস মেথড – ইউজারনেম স্বাভাবিককরণ

```python
@classmethod
def normalize_username(cls, username):
    return unicodedata.normalize('NFKC', username) if isinstance(username, str) else username
```

🔍 উদ্দেশ্য:
ইউজারনেমকে Unicode Normalization (NFKC) করে ফেরত দেওয়া। এটি নিশ্চিত করে যে একই ভিজ্যুয়াল ক্যারেক্টার (যেমন é এবং é) একইভাবে সংরক্ষিত হয়, যা ডুপ্লিকেট ইউজারনেম প্রতিরোধে সাহায্য করে।

---

১২.৬ set_password() মেথড – পাসওয়ার্ড সেট করা

```python
def set_password(self, raw_password):
    self.password = make_password(raw_password)
    self._password = raw_password
```

🔍 উদ্দেশ্য:
প্লেইন পাসওয়ার্ডকে হ্যাশ করে password ফিল্ডে সেট করা। _password অ্যাট্রিবিউটে প্লেইন পাসওয়ার্ড মেমোরিতে সংরক্ষণ করা হয় (শুধুমাত্র তখনই, যখন save() কল করার আগে পাসওয়ার্ড চেক করতে হয়)।

---

১২.৭ check_password() মেথড – পাসওয়ার্ড যাচাই

```python
def check_password(self, raw_password):
    def setter(raw_password):
        self.set_password(raw_password)
        self._password = None
        self.save(update_fields=['password'])
    return check_password(raw_password, self.password, setter)
```

🔍 উদ্দেশ্য:
প্রদত্ত পাসওয়ার্ড সংরক্ষিত হ্যাশের সাথে মিলে কিনা চেক করা। যদি হ্যাশ আপগ্রেডের প্রয়োজন হয় (যেমন পুরনো অ্যালগোরিদম থেকে নতুন অ্যালগোরিদমে), তাহলে setter ফাংশন কল করে নতুন হ্যাশ তৈরি করে সেভ করে।

---

১২.৮ get_session_auth_hash() মেথড – সেশন হ্যাশ

```python
def get_session_auth_hash(self):
    key_salt = "django.contrib.auth.models.AbstractBaseUser.get_session_auth_hash"
    return salted_hmac(key_salt, self.password).hexdigest()
```

🔍 উদ্দেশ্য:
পাসওয়ার্ডের একটি হ্যাশ তৈরি করে, যা সেশনে সংরক্ষিত হয়। পাসওয়ার্ড পরিবর্তন করলে এই হ্যাশ বদলে যায়, ফলে পুরানো সেশন Invalid হয়—এটি নিরাপত্তার জন্য অত্যন্ত গুরুত্বপূর্ণ।

কীভাবে কাজ করে:
salted_hmac() ফাংশন একটি HMAC (Hash-based Message Authentication Code) তৈরি করে, যা self.password (হ্যাশ) এবং একটি Salt ব্যবহার করে। এই হ্যাশ সেশনে সংরক্ষিত হয়।

---

১৩. User Model-এর Migrations এবং swappable কনফিগারেশন

১৩.১ swappable = 'AUTH_USER_MODEL' – কী এবং কেন?

ডিফল্ট User মডেলের Meta ক্লাসে swappable = 'AUTH_USER_MODEL' সেট করা আছে:

```python
class User(AbstractUser):
    class Meta:
        swappable = 'AUTH_USER_MODEL'
```

🔍 উদ্দেশ্য:
এটি Django-কে বলে যে এই মডেলটি Swap করা যায়। অর্থাৎ, আপনি চাইলে settings.AUTH_USER_MODEL পরিবর্তন করে অন্য কোনো মডেলকে User মডেল হিসেবে ব্যবহার করতে পারেন। Django তখন ForeignKey, ManyToManyField যেখানে settings.AUTH_USER_MODEL ব্যবহার করা হয়েছে, সেগুলো স্বয়ংক্রিয়ভাবে নতুন মডেলের দিকে ইঙ্গিত করে।

কেন এটি গুরুত্বপূর্ণ:
আপনি যদি ডিফল্ট User ব্যবহার করেন এবং পরে Custom User Model-এ Migrate করতে চান, তাহলে এটি অত্যন্ত কঠিন। swappable কনফিগারেশন থাকায় Django জানতে পারে যে User মডেলটি পরিবর্তনযোগ্য।

১৩.২ Custom User Model-এ swappable কীভাবে কাজ করে?

আপনি যখন Custom User Model তৈরি করেন, তখন আপনাকে Meta ক্লাসে swappable সেট করতে হবে না—এটি স্বয়ংক্রিয়ভাবে AUTH_USER_MODEL সেটিংসের মাধ্যমে পরিচালিত হয়। Django তখন সব রেফারেন্স (যেমন ForeignKey('settings.AUTH_USER_MODEL')) নতুন মডেলের দিকে পয়েন্ট করে।

---

১৪. User Model-এর Performance Optimization টিপস

১. select_related() এবং prefetch_related() ব্যবহার করুন:
যখন আপনি User-এর সাথে সম্পর্কিত মডেল (যেমন Profile, Group) নিয়ে কাজ করবেন, তখন QuerySet-এ select_related() বা prefetch_related() ব্যবহার করে N+1 Query সমস্যা এড়ান।

```python
# Bad: প্রতিটি User-এর জন্য আলাদা Query
users = User.objects.all()
for user in users:
    print(user.profile.bio)  # প্রতিবার Query

# Good: একবারে সব Profile লোড করা
users = User.objects.select_related('profile').all()
for user in users:
    print(user.profile.bio)  # আর Query হয় না
```

২. Index তৈরি করুন:
username, email-এর মতো ফিল্ডে Index থাকে (যেহেতু unique=True)। তবে আপনি যদি phone বা অন্য ফিল্ড দিয়ে সার্চ করেন, তবে db_index=True যোগ করুন।

৩. only() এবং defer() ব্যবহার করুন:
যদি সব ফিল্ডের প্রয়োজন না হয়, তবে শুধু প্রয়োজনীয় ফিল্ড লোড করুন।

```python
users = User.objects.only('username', 'email').all()
```

৪. Caching:
User ডেটা ক্যাশে সংরক্ষণ করুন (বিশেষ করে Permission চেক)।

```python
from django.core.cache import cache

def get_user_permissions(user_id):
    cache_key = f'user_perms_{user_id}'
    perms = cache.get(cache_key)
    if perms is None:
        user = User.objects.get(id=user_id)
        perms = user.get_all_permissions()
        cache.set(cache_key, perms, 3600)
    return perms
```

---

১৫. Skillion Project-এ User Model-এর সম্পূর্ণ বাস্তবায়ন (সম্পূর্ণ অংশ)

Skillion Project-এ আমরা AbstractUser থেকে Inherit করে Custom User Model তৈরি করেছি। নিচে তার সম্পূর্ণ কোড এবং ব্যাখ্যা দেওয়া হলো:

১৫.১ Skillion/core/models.py – সম্পূর্ণ User Model

```python
from django.contrib.auth.models import AbstractUser, BaseUserManager
from django.db import models
from django.utils import timezone

class UserManager(BaseUserManager):
    def create_user(self, username, email=None, password=None, **extra_fields):
        if not username:
            raise ValueError('Username is required')
        email = self.normalize_email(email)
        user = self.model(username=username, email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user

    def create_superuser(self, username, email=None, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        extra_fields.setdefault('user_type', 'admin')
        
        if extra_fields.get('is_staff') is not True:
            raise ValueError('Superuser must have is_staff=True.')
        if extra_fields.get('is_superuser') is not True:
            raise ValueError('Superuser must have is_superuser=True.')
            
        return self.create_user(username, email, password, **extra_fields)

class User(AbstractUser):
    USER_TYPE_CHOICES = (
        ('student', 'Student'),
        ('teacher', 'Teacher'),
        ('admin', 'Admin'),
    )
    user_type = models.CharField(
        max_length=10,
        choices=USER_TYPE_CHOICES,
        default='student',
        help_text='User role in the Skillion platform'
    )
    phone = models.CharField(
        max_length=15,
        blank=True,
        null=True,
        help_text='Contact phone number'
    )
    address = models.TextField(
        blank=True,
        null=True,
        help_text='Physical address'
    )
    profile_picture = models.ImageField(
        upload_to='profiles/',
        blank=True,
        null=True,
        help_text='Profile picture'
    )
    bio = models.TextField(
        blank=True,
        null=True,
        help_text='Short biography'
    )
    date_of_birth = models.DateField(
        blank=True,
        null=True,
        help_text='Date of birth'
    )
    is_email_verified = models.BooleanField(
        default=False,
        help_text='Whether the user has verified their email'
    )
    last_activity = models.DateTimeField(
        default=timezone.now,
        help_text='Last activity timestamp'
    )

    objects = UserManager()

    # এই ফিল্ডগুলো `createsuperuser` কমান্ড运行时 চাওয়া হবে
    REQUIRED_FIELDS = ['email', 'user_type']

    def __str__(self):
        return f"{self.username} ({self.get_user_type_display()})"

    def is_student(self):
        return self.user_type == 'student'

    def is_teacher(self):
        return self.user_type == 'teacher'

    def is_admin_user(self):
        return self.user_type == 'admin'

    def get_full_name(self):
        if self.first_name or self.last_name:
            return f"{self.first_name} {self.last_name}".strip()
        return self.username

    def get_short_name(self):
        return self.first_name or self.username

    def get_user_type_display(self):
        return dict(self.USER_TYPE_CHOICES).get(self.user_type, self.user_type)

    def update_last_activity(self):
        self.last_activity = timezone.now()
        self.save(update_fields=['last_activity'])
```

১৫.২ Skillion/core/admin.py – Admin ইন্টারফেস

```python
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
from .models import User

class UserAdmin(BaseUserAdmin):
    list_display = ('username', 'email', 'user_type', 'is_staff', 'is_active', 'last_login')
    list_filter = ('user_type', 'is_staff', 'is_active', 'is_email_verified')
    search_fields = ('username', 'email', 'first_name', 'last_name', 'phone')
    ordering = ('-date_joined',)
    
    fieldsets = BaseUserAdmin.fieldsets + (
        ('Skillion User Information', {
            'fields': (
                'user_type', 'phone', 'address', 'profile_picture',
                'bio', 'date_of_birth', 'is_email_verified', 'last_activity'
            )
        }),
    )
    
    add_fieldsets = BaseUserAdmin.add_fieldsets + (
        ('Skillion User Information', {
            'fields': ('user_type', 'phone', 'address', 'profile_picture', 'bio', 'date_of_birth')
        }),
    )

admin.site.register(User, UserAdmin)
```

১৫.৩ Skillion/core/signals.py – User তৈরি হলে প্রোফাইল তৈরি

```python
from django.db.models.signals import post_save
from django.dispatch import receiver
from .models import User

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    if created:
        # User তৈরি হলে একটি খালি প্রোফাইল তৈরি করা (যদি আলাদা প্রোফাইল মডেল থাকে)
        pass  # Skillion-এ আমরা User-এ সব ফিল্ড রাখায় আলাদা প্রোফাইল মডেল নেই
```

১৫.৪ Skillion/settings.py – কনফিগারেশন

```python
AUTH_USER_MODEL = 'core.User'

# Authentication Backends
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',
    'core.backends.EmailBackend',  # ইমেইল দিয়ে লগইনের জন্য Custom Backend
]

# Password Validators
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
        'OPTIONS': {'min_length': 8}
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
]

# Login URLs
LOGIN_URL = '/login/'
LOGIN_REDIRECT_URL = '/dashboard/'
LOGOUT_REDIRECT_URL = '/'
```

---

১৬. Skillion Project-এ User Model-এর ব্যবহার (Real-World Scenarios)

১৬.১ Student Dashboard – শুধু Student-দের জন্য

```python
# Skillion/core/views.py
from django.contrib.auth.decorators import login_required
from django.shortcuts import render

@login_required
def student_dashboard(request):
    if not request.user.is_student():
        return redirect('teacher_dashboard')
    
    enrolled_courses = request.user.enrollment_set.all()  # Reverse relation
    return render(request, 'student_dashboard.html', {
        'courses': enrolled_courses,
        'user': request.user,
    })
```

১৬.২ Teacher-এর Course তৈরি করা – শুধু Teacher-রা পারবে

```python
from django.contrib.auth.decorators import login_required, user_passes_test
from django.shortcuts import render, redirect
from .models import Course

def is_teacher(user):
    return user.is_teacher()

@login_required
@user_passes_test(is_teacher, login_url='student_dashboard')
def create_course(request):
    if request.method == 'POST':
        course = Course.objects.create(
            title=request.POST['title'],
            description=request.POST['description'],
            teacher=request.user,  # বর্তমান Teacher
        )
        return redirect('course_detail', course_id=course.id)
    return render(request, 'create_course.html')
```

১৬.৩ Admin-এর User Management – শুধু Admin-রা পারবে

```python
from django.contrib.admin.views.decorators import staff_member_required

@staff_member_required  # is_staff=True চেক করে
def manage_users(request):
    users = User.objects.all()
    return render(request, 'admin/manage_users.html', {'users': users})
```

---

১৭. User Model-এর সাথে সম্পর্কিত Common Mistakes এবং তাদের সমাধান

১৭.১ Custom User Model Migrate ভুল

ভুল: Project শুরুতে ডিফল্ট User ব্যবহার করে পরে Custom User Model-এ Migrate করার চেষ্টা করা।

সমাধান: Project শুরু থেকেই AUTH_USER_MODEL সেট করে Custom User Model ব্যবহার করুন। যদি আগে থেকে ডিফল্ট User ব্যবহার করে থাকেন, তবে নতুন Project শুরু করা বা অত্যন্ত কঠিন Migration প্রক্রিয়া অনুসরণ করা ছাড়া উপায় নেই।

১৭.২ USERNAME_FIELD এবং REQUIRED_FIELDS ভুল সেট করা

ভুল: Custom Model-এ USERNAME_FIELD = 'email' সেট করার পর REQUIRED_FIELDS-এ username না রাখা, কিন্তু createsuperuser কমান্ড运行时 Error আসে।

সমাধান: REQUIRED_FIELDS-এ সেই সব ফিল্ড দিন যা createsuperuser-এর সময় ইন্টারেক্টিভভাবে চাওয়া হবে। যদি username বাদ দেন, তবে সেটি অন্তর্ভুক্ত করবেন না।

১৭.৩ set_password() ব্যবহার না করা

ভুল: user.password = 'new_password' করে সরাসরি অ্যাসাইন করা, যা প্লেইন টেক্সট সংরক্ষণ করে।

সমাধান: সবসময় user.set_password('new_password') ব্যবহার করুন এবং তারপর user.save() করুন।

১৭.৪ Permission চেক করার সময় is_active চেক না করা

ভুল: শুধু has_perm() চেক করলেই চলবে না, কারণ নিষ্ক্রিয় User-এর Permission থাকতে পারে কিন্তু লগইন করতে পারে না।

সমাধান: Permission চেকের আগে user.is_active চেক করুন, অথবা ModelBackend-এর user_can_authenticate() মেথড এটি স্বয়ংক্রিয়ভাবে চেক করে।

---

১৮. User Model-এর Best Practices (Skillion Project অনুযায়ী)

১. Custom User Model শুরু থেকেই: Project শুরু করার সময়ই AbstractUser বা AbstractBaseUser থেকে Inherit করে Custom User Model তৈরি করুন।
২. USERNAME_FIELD সাবধানে চয়ন করুন: যদি ইমেইল দিয়ে লগইন করাতে চান, তবে USERNAME_FIELD = 'email' সেট করুন এবং username ফিল্ড বাদ দিন।
৩. অতিরিক্ত ফিল্ড যোগ করুন: প্রজেক্টের প্রয়োজন অনুসারে ফিল্ড যোগ করুন (যেমন phone, address, profile_picture)।
四是 হেল্পার মেথড যোগ করুন: is_student(), is_teacher() ইত্যাদি মেথড যোগ করুন, যা View-এ Authorization চেক সহজ করে।
五是 Signals ব্যবহার করুন: User তৈরি হলে প্রোফাইল তৈরি বা ইমেইল নোটিফিকেশন পাঠানোর জন্য post_save Signal ব্যবহার করুন।
六是 Indexing: যেসব ফিল্ড দিয়ে বারবার সার্চ করা হয় (যেমন email, phone), সেখানে db_index=True যোগ করুন।
七是 Caching: Permission চেক এবং User ডেটা ক্যাশে রাখুন, বিশেষ করে যদি User সংখ্যা বেশি হয়।

---

১৯. User Model-এর Interview Questions (উত্তরসহ)

প্রশ্ন ১: Django-তে ডিফল্ট User Model-এর ফিল্ডগুলো কী কী?
উত্তর: username, password (হ্যাশ), email, first_name, last_name, is_staff, is_active, is_superuser, last_login, date_joined – মোট ১০টি ফিল্ড।

প্রশ্ন ২: AbstractUser এবং AbstractBaseUser-এর মধ্যে পার্থক্য কী?
উত্তর: AbstractUser ডিফল্ট User-এর সব ফিল্ড ধারণ করে এবং তাতে নতুন ফিল্ড যোগ করা যায়। AbstractBaseUser শুধু পাসওয়ার্ড এবং last_login ফিল্ড ধারণ করে, বাকি সবকিছু নিজে তৈরি করতে হয়। AbstractUser সহজ, AbstractBaseUser সম্পূর্ণ কাস্টমাইজেশন দেয়।

প্রশ্ন ৩: set_password() এবং check_password() মেথড কীভাবে কাজ করে?
উত্তর: set_password() প্লেইন পাসওয়ার্ডকে make_password() দিয়ে হ্যাশ করে password ফিল্ডে সেট করে। check_password() সংরক্ষিত হ্যাশের সাথে ইনপুট পাসওয়ার্ড মিলিয়ে দেখে, এবং প্রয়োজনে হ্যাশ আপগ্রেড করে।

প্রশ্ন ৪: Django-তে কীভাবে Custom User Model তৈরি করবেন?
উত্তর: AbstractUser অথবা AbstractBaseUser থেকে Inherit করে একটি নতুন Model তৈরি করুন, settings.AUTH_USER_MODEL সেট করুন, এবং Migrations প্রয়োগ করুন।

প্রশ্ন ৫: is_superuser এবং is_staff-এর মধ্যে পার্থক্য কী?
উত্তর: is_superuser সব Permission দেয় (সুপার অ্যাডমিন)। is_staff শুধু Django Admin প্যানেলে প্রবেশের অনুমতি দেয়, কিন্তু আলাদা Permission দিতে হয়।

প্রশ্ন ৬: User Model-এ groups এবং user_permissions ফিল্ডের উদ্দেশ্য কী?
উত্তর: groups ManyToMany সম্পর্ক Group-এর সাথে, যা Permission-এর সংগ্রহ। user_permissions সরাসরি User-কে নির্দিষ্ট Permission দেওয়ার জন্য।

প্রশ্ন ৭: Django-তে User Model-এর swappable কনফিগারেশন কী?
উত্তর: swappable = 'AUTH_USER_MODEL' ডিফল্ট User Model-এর Meta-তে থাকে, যা Django-কে বলে যে এই মডেলটি settings.AUTH_USER_MODEL দিয়ে Swap করা যায়।

---

২০. সারাংশ – সম্পূর্ণ অধ্যায় ১২২ (Summary)

১. User Model হলো Django Authentication System-এর ভিত্তি, যা ১০টি ফিল্ড, Manager, এবং অসংখ্য মেথড নিয়ে গঠিত।
২. প্রতিটি ফিল্ড (username, password, email, first_name, last_name, is_staff, is_active, is_superuser, last_login, date_joined) এর নিজস্ব ডেটা টাইপ, অপশন, এবং ভ্যালিডেশন রয়েছে।
৩. UserManager create_user(), create_superuser(), এবং get_by_natural_key() মেথড সরবরাহ করে, যা User তৈরি ও খোঁজার কাজ করে।
四是 মেথডসমূহ set_password(), check_password(), has_perm(), has_module_perms(), get_full_name() ইত্যাদি User-এর পরিচালনা ও Permission চেক সহজ করে।
五是 Internal Architecture AbstractBaseUser (পাসওয়ার্ড + last_login), PermissionsMixin (Permission + Group), এবং AbstractUser (অন্যান্য ফিল্ড) থেকে Inherit করে গঠিত।
六是 Custom User Model AbstractUser অথবা AbstractBaseUser ব্যবহার করে তৈরি করা যায়, যা ডিফল্ট User-এর সীমাবদ্ধতা কাটিয়ে ওঠে।
七是 Skillion Project-এ AbstractUser থেকে Inherit করে user_type, phone, profile_picture ইত্যাদি ফিল্ড যোগ করা হয়েছে এবং is_student(), is_teacher() হেল্পার মেথড ব্যবহার করা হয়েছে।
八是 Performance Optimization-এ select_related(), only(), Caching ইত্যাদি ব্যবহার করা যায়।
九是 Best Practices-এর মধ্যে Project শুরু থেকেই Custom User Model তৈরি, USERNAME_FIELD সাবধানে নির্বাচন, এবং set_password() ব্যবহার করা অন্তর্ভুক্ত।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১২২ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১২২ সম্পূর্ণরূপে শেষ হয়েছে। আমি এখানে User Model-এর প্রতিটি ফিল্ড, মেথড, Manager, Internal Architecture, Customization, Performance, Skillion Project-এর বাস্তবায়ন, Common Mistakes, Best Practices, এবং Interview Questions—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

আপনি কি অধ্যায় ১২৩ (Authentication Backends)-এ যেতে চান? 
শুধু উত্তর দিন:
Continue 
অথবা 
পরিবর্তন চাই