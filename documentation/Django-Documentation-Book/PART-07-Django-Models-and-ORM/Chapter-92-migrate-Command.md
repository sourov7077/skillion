━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯২: migrate কমান্ড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা makemigrations কমান্ড সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django-র সবচেয়ে গুরুত্বপূর্ণ এবং শক্তিশালী কমান্ডগুলোর একটি—migrate—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। migrate হলো সেই কমান্ড যা আপনার তৈরি করা Migration Files-কে ডেটাবেসে প্রয়োগ করে এবং আপনার Model-এর সাথে ডেটাবেস স্কিমাকে সিঙ্ক্রোনাইজ করে। এই অধ্যায়ে আমরা migrate কমান্ডের প্রতিটি দিক, প্রতিটি অপশন, প্রতিটি প্যারামিটার, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• migrate কমান্ড কী এবং কেন এটি অপরিহার্য
• migrate-এর সম্পূর্ণ সিনট্যাক্স
• migrate-এর সকল অপশন ও ফ্ল্যাগের বিস্তারিত ব্যাখ্যা
• migrate কীভাবে Migration Files-কে ডেটাবেসে প্রয়োগ করে
• migrate-এর ইন্টার্নাল ওয়ার্কফ্লো
• migrate-এর আউটপুট বিশ্লেষণ
• Fake Migrations এবং তার ব্যবহার
• Migration Rollback (পূর্ববর্তী অবস্থায় ফিরে যাওয়া)
• migrate-এর সাথে --database, --fake, --fake-initial, --plan, --noinput ইত্যাদি অপশনের ব্যবহার
• migrate-এর সাধারণ ভুল ও সমাধান
• Skillion প্রজেক্টে migrate-এর ব্যবহারিক প্রয়োগ

───────────

৯২.১ migrate কমান্ডের পরিচয়

৯২.১.১ migrate কী?

migrate হলো Django-র একটি ম্যানেজমেন্ট কমান্ড যা আপনার তৈরি করা Migration Files-কে ডেটাবেসে প্রয়োগ করে। এটি আসলে একটি "পরিকল্পনা বাস্তবায়ন" করার টুল—makemigrations যে পরিকল্পনা তৈরি করে, migrate তা বাস্তবায়ন করে। migrate কমান্ডটি ডেটাবেসে SQL চালায়, টেবিল তৈরি/পরিবর্তন/মুছে ফেলে, এবং django_migrations টেবিলে মাইগ্রেশন ইতিহাস আপডেট করে।

সহজ ভাষায়: migrate হলো ডেটাবেস আপডেট করার টুল—আপনি মাইগ্রেশন ফাইল তৈরি করেছেন, এখন তা ডেটাবেসে প্রয়োগ করতে migrate ব্যবহার করেন।

৯২.১.২ migrate কেন গুরুত্বপূর্ণ?

migrate-এর গুরুত্ব অপরিসীম, কারণ:

১. অটোমেশন – এটি স্বয়ংক্রিয়ভাবে SQL চালায়, যা ম্যানুয়ালি করার চেয়ে অনেক দ্রুত ও নির্ভুল।
২. সংগঠন – এটি django_migrations টেবিলে মাইগ্রেশন ইতিহাস সংরক্ষণ করে, যা ডেটাবেসের বর্তমান অবস্থা ট্র্যাক রাখে।
৩. রোলব্যাক – এটি পূর্ববর্তী মাইগ্রেশনে ফিরে যাওয়ার সুযোগ দেয়, যদি কোনো সমস্যা হয়।
৪. ডেটা সুরক্ষা – সঠিকভাবে মাইগ্রেশন করলে ডেটা হারানো যায় না।
৫. টিম সহযোগিতা – টিমের সবাই একই মাইগ্রেশন প্রয়োগ করে ডেটাবেস সিঙ্ক্রোনাইজ রাখতে পারে।

৯২.১.৩ makemigrations বনাম migrate (পুনরালোচনা)

makemigrations migrate
Model পরিবর্তন শনাক্ত করে Migration Files প্রয়োগ করে
Migration Files তৈরি করে ডেটাবেসে SQL চালায়
ডেটাবেসে কোনো পরিবর্তন করে না ডেটাবেস স্কিমা পরিবর্তন করে
নিরাপদ (যেকোনো সময় চালানো যায়) সতর্কতার সাথে করতে হবে
আউটপুট: Python ফাইল আউটপুট: ডেটাবেস পরিবর্তন

---

৯২.২ migrate-এর সম্পূর্ণ সিনট্যাক্স

৯২.২.১ বেসিক সিনট্যাক্স

```bash
python manage.py migrate [app_label] [migration_name] [options]
```

৯২.২.২ সিনট্যাক্সের প্রতিটি অংশের ব্যাখ্যা

───────────
Command: python manage.py migrate
─────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Migration Files-কে ডেটাবেসে প্রয়োগ করে Model-এর সাথে ডেটাবেস স্কিমাকে সিঙ্ক্রোনাইজ করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. django_migrations টেবিল চেক করে কোন মাইগ্রেশন প্রয়োগ করা হয়েছে
2. পেন্ডিং মাইগ্রেশনগুলো শনাক্ত করে
3. প্রতিটি মাইগ্রেশনের জন্য SQL Query জেনারেট করে
4. ডেটাবেসে Query চালায়
5. django_migrations টেবিল আপডেট করে
6. ফলাফল দেখায়

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
ডেটাবেস আপডেট করার জন্য ম্যানুয়ালি SQL লিখতে হতো, যা অত্যন্ত সময়সাপেক্ষ এবং ভুলপ্রবণ। ডেটাবেস স্কিমা পরিবর্তন করা অত্যন্ত কঠিন হয়ে যেত।

🧠 Django Internal Behaviour:
migrate কমান্ডটি django.core.management.commands.migrate মডিউলের Command ক্লাস দ্বারা পরিচালিত হয়। এটি MigrationExecutor ক্লাস ব্যবহার করে মাইগ্রেশন প্রয়োগ করে এবং MigrationRecorder ব্যবহার করে মাইগ্রেশন ইতিহাস ট্র্যাক করে।

🐍 Python Internal Behaviour:
Python manage.py স্ক্রিপ্টটি Django-র সেটিংস লোড করে এবং কমান্ডটি এক্সিকিউট করে। এটি sys.argv থেকে আর্গুমেন্ট পড়ে এবং appropriate কমান্ডে রুট করে।

───────────
Line-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
───────────────────────────────────────────

Word 1: python
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Python ইন্টারপ্রেটার
উদ্দেশ্য: Python স্ক্রিপ্ট চালানোর জন্য প্রয়োজনীয় executable।
কোথায় থাকে: সাধারণত /usr/bin/python অথবা ভার্চুয়াল এনভায়রনমেন্টের bin/python।
কেন ব্যবহার করে: Django Python-এ লেখা, তাই এটি চালানোর জন্য Python ইন্টারপ্রেটার প্রয়োজন।

---

Word 2: manage.py
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Management Script
উদ্দেশ্য: Django প্রজেক্টের সব ম্যানেজমেন্ট কমান্ডের এন্ট্রি পয়েন্ট।

---

Word 3: migrate
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Migrate (স্থানান্তর করা)
উদ্দেশ্য: Migration Files-কে ডেটাবেসে প্রয়োগ করার নির্দেশ।
কেন exist করে: Django-র মাইগ্রেশন সিস্টেমের অংশ হিসেবে, Migration Files-কে ডেটাবেসে রূপান্তরিত করার প্রক্রিয়ার দ্বিতীয় ধাপ।
Internal architecture: এই কমান্ডটি django.core.management.commands.migrate-এ সংজ্ঞায়িত। এটি Command ক্লাসের handle() মেথডে তার কাজ করে।

---

৯.২.৩ migrate-এর সাধারণ উদাহরণ

```bash
# 1. সব মাইগ্রেশন প্রয়োগ
python manage.py migrate

# 2. নির্দিষ্ট অ্যাপের মাইগ্রেশন প্রয়োগ
python manage.py migrate blog

# 3. নির্দিষ্ট মাইগ্রেশন পর্যন্ত প্রয়োগ
python manage.py migrate blog 0002

# 4. সব মাইগ্রেশন রোলব্যাক (zero)
python manage.py migrate blog zero

# 5. ফেক মাইগ্রেশন (শুধু মার্ক করে)
python manage.py migrate blog --fake

# 6. ফেক ইনিশিয়াল
python manage.py migrate blog --fake-initial

# 7. নির্দিষ্ট ডেটাবেসে
python manage.py migrate --database=default

# 8. প্ল্যান দেখতে (কী হবে)
python manage.py migrate --plan

# 9. নো-ইনপুট (স্বয়ংক্রিয়ভাবে হ্যাঁ)
python manage.py migrate --noinput

# 10. ভারবোস আউটপুট
python manage.py migrate --verbosity 3
```

---

৯.৩ migrate-এর সকল অপশন ও ফ্ল্যাগের বিস্তারিত ব্যাখ্যা

৯.৩.১ app_label অপশন

ব্যাখ্যা:
app_label হলো সেই অ্যাপের নাম যার মাইগ্রেশন আপনি প্রয়োগ করতে চান। যদি আপনি কোনো অ্যাপের নাম না দেন, তাহলে Django সব ইনস্টল করা অ্যাপের পেন্ডিং মাইগ্রেশন প্রয়োগ করে।

উদাহরণ:

```bash
# শুধু blog অ্যাপের মাইগ্রেশন প্রয়োগ
python manage.py migrate blog

# একাধিক অ্যাপের জন্য (ক্রম অনুযায়ী)
python manage.py migrate blog accounts

# সব অ্যাপের জন্য
python manage.py migrate
```

কখন ব্যবহার করবেন:

· যখন আপনি জানেন কোনো নির্দিষ্ট অ্যাপে মাইগ্রেশন আছে
· যখন আপনি দ্রুত শুধু একটি অ্যাপের মাইগ্রেশন প্রয়োগ করতে চান
· যখন আপনি সব অ্যাপের মাইগ্রেশন একসাথে প্রয়োগ করতে চান (ডিফল্ট)

---

৯.৩.২ migration_name অপশন

ব্যাখ্যা:
migration_name হলো সেই মাইগ্রেশন ফাইলের নাম (সংখ্যা) যেটি পর্যন্ত আপনি মাইগ্রেশন প্রয়োগ করতে চান। আপনি একটি নির্দিষ্ট মাইগ্রেশন নাম দিতে পারেন, এবং Django সেই মাইগ্রেশন পর্যন্ত সব মাইগ্রেশন প্রয়োগ করবে (অথবা রোলব্যাক করবে)।

উদাহরণ:

```bash
# 0002 মাইগ্রেশন পর্যন্ত প্রয়োগ
python manage.py migrate blog 0002

# 0003 মাইগ্রেশন পর্যন্ত প্রয়োগ
python manage.py migrate blog 0003

# সব মাইগ্রেশন রোলব্যাক (zero)
python manage.py migrate blog zero
```

কেন ব্যবহার করবেন:

· একটি নির্দিষ্ট মাইগ্রেশন পর্যন্ত প্রয়োগ করতে
· রোলব্যাক করতে (পূর্ববর্তী অবস্থায় ফিরে যেতে)
· ডিবাগিং-এর সময়

কাজের ধরণ:

· যদি মাইগ্রেশন নাম 0002 হয়, তাহলে 0001 এবং 0002 প্রয়োগ হয়
· যদি মাইগ্রেশন নাম zero হয়, তাহলে সব মাইগ্রেশন রোলব্যাক হয়
· যদি মাইগ্রেশন নাম 0001 হয় এবং 0001 ইতিমধ্যে প্রয়োগ করা থাকে, তাহলে কিছু হয় না

---

৯.৩.৩ --database অপশন

সম্পূর্ণ নাম: --database DATABASE

ব্যাখ্যা:
এই অপশনটি ব্যবহার করে আপনি নির্দিষ্ট ডেটাবেসে মাইগ্রেশন প্রয়োগ করতে পারেন। Django-র settings.py-তে একাধিক ডেটাবেস কনফিগার করা থাকলে এটি উপযোগী।

উদাহরণ:

```bash
# ডিফল্ট ডেটাবেসে
python manage.py migrate

# নির্দিষ্ট ডেটাবেসে
python manage.py migrate --database=default
python manage.py migrate --database=replica
python manage.py migrate blog --database=analytics
```

settings.py-তে ডেটাবেস কনফিগারেশন:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'main_db',
    },
    'analytics': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'analytics_db',
    }
}
```

কখন ব্যবহার করবেন:

· একাধিক ডেটাবেস ব্যবহার করলে
· ডেটাবেস শার্ডিং-এর সময়
· রিড-রেপ্লিকা ডেটাবেসে

---

৯.৩.৪ --fake অপশন

সম্পূর্ণ নাম: --fake

ব্যাখ্যা:
এই অপশনটি ব্যবহার করলে Django মাইগ্রেশনটি আসলে ডেটাবেসে প্রয়োগ না করে শুধু django_migrations টেবিলে মার্ক করে দেয় যে মাইগ্রেশনটি প্রয়োগ করা হয়েছে। এটি তখন ব্যবহার করা হয় যখন ডেটাবেসের স্কিমা ইতিমধ্যে মাইগ্রেশনের সাথে মেলে, কিন্তু django_migrations টেবিলে এন্ট্রি নেই।

উদাহরণ:

```bash
# সব মাইগ্রেশন ফেক
python manage.py migrate --fake

# নির্দিষ্ট অ্যাপের মাইগ্রেশন ফেক
python manage.py migrate blog --fake

# নির্দিষ্ট মাইগ্রেশন ফেক
python manage.py migrate blog 0002 --fake
```

কখন ব্যবহার করবেন:

· যখন ডেটাবেস ইতিমধ্যে মাইগ্রেশন প্রয়োগ করা হয়েছে (ম্যানুয়ালি)
· যখন মাইগ্রেশন ফাইল পরিবর্তন করা হয়েছে কিন্তু ডেটাবেস ইতিমধ্যে আপডেট
· যখন django_migrations টেবিল হারিয়ে গেছে বা ক্ষতিগ্রস্ত হয়েছে
· ডেভেলপমেন্ট পরিবেশে দ্রুত সেটআপ করতে

সতর্কতা:

· --fake ব্যবহার করলে নিশ্চিত হোন যে ডেটাবেস স্কিমা সত্যিই মাইগ্রেশনের সাথে মেলে
· অন্যথায় ডেটাবেস অসমঞ্জস (inconsistent) হয়ে যেতে পারে

---

৯.৩.৫ --fake-initial অপশন

সম্পূর্ণ নাম: --fake-initial

ব্যাখ্যা:
এই অপশনটি বিশেষভাবে প্রথম মাইগ্রেশন (initial migration) প্রয়োগের জন্য। যদি ডেটাবেসে ইতিমধ্যে টেবিলগুলো থাকে (যেমন একটি পুরোনো ডেটাবেস), তাহলে --fake-initial ব্যবহার করলে Django টেবিলগুলো চেক করে এবং যদি সব টেবিল থাকে, তাহলে মাইগ্রেশনটি ফেক করে (শুধু মার্ক করে)।

উদাহরণ:

```bash
# ইনিশিয়াল মাইগ্রেশন ফেক
python manage.py migrate blog --fake-initial

# সব অ্যাপের জন্য
python manage.py migrate --fake-initial
```

কীভাবে কাজ করে:

1. Django চেক করে যে মাইগ্রেশনটি initial=True কিনা
2. যদি initial=True হয়, তাহলে ডেটাবেসে টেবিলগুলো আছে কিনা চেক করে
3. যদি সব টেবিল থাকে, তাহলে মাইগ্রেশনটি ফেক করে
4. যদি কোনো টেবিল না থাকে, তাহলে মাইগ্রেশনটি প্রয়োগ করে

কখন ব্যবহার করবেন:

· যখন আপনি একটি পুরোনো ডেটাবেসে Django প্রজেক্ট সংযুক্ত করছেন
· যখন ডেটাবেস ইতিমধ্যে স্কিমা আছে কিন্তু django_migrations টেবিল নেই
· ডেভেলপমেন্টে দ্রুত সেটআপ করতে

---

৯.৩.৬ --plan অপশন

সম্পূর্ণ নাম: --plan

ব্যাখ্যা:
এই অপশনটি দেখায় যে migrate চালালে কী কী মাইগ্রেশন প্রয়োগ হবে (অথবা রোলব্যাক হবে), কিন্তু প্রকৃতপক্ষে কোনো পরিবর্তন করে না। এটি একটি "প্রিভিউ" মোড, যা আপনি চালানোর আগে দেখতে পারেন কী হবে।

উদাহরণ:

```bash
# প্ল্যান দেখুন
python manage.py migrate --plan

# নির্দিষ্ট অ্যাপের জন্য
python manage.py migrate blog --plan

# আউটপুট:
# Planned operations:
#   blog.0002_add_slug_field
#     Apply AddField slug to post
#   blog.0003_add_is_published
#     Apply AddField is_published to post
```

কেন ব্যবহার করবেন:

· মাইগ্রেশন চালানোর আগে কী হবে তা দেখতে
· বড় পরিবর্তনের আগে পরিকল্পনা করতে
· টিমের সাথে আলোচনা করতে

---

৯.৩.৭ --noinput / --no-input অপশন

সম্পূর্ণ নাম: --noinput অথবা --no-input

ব্যাখ্যা:
এই অপশনটি migrate-কে স্বয়ংক্রিয়ভাবে "হ্যাঁ" উত্তর দিতে বাধ্য করে। migrate কখনও কখনও ইনপুট চাইতে পারে (যেমন ডেটা লোকসানের সতর্কতা)। --noinput ব্যবহার করলে এটি ডিফল্ট উত্তর নির্বাচন করে (সাধারণত "হ্যাঁ")।

উদাহরণ:

```bash
python manage.py migrate --noinput
python manage.py migrate blog --noinput
```

কখন ব্যবহার করবেন:

· অটোমেটেড স্ক্রিপ্টে
· CI/CD পাইপলাইনে
· যখন আপনি নিশ্চিত যে কোনো ইনপুটের প্রয়োজন নেই

---

৯.৩.৮ --verbosity অপশন

সম্পূর্ণ নাম: --verbosity {0,1,2,3}

ব্যাখ্যা:
এই অপশনটি আউটপুটের বিস্তারিত স্তর নির্ধারণ করে। 0 হলো ন্যূনতম (শুধু গুরুত্বপূর্ণ বার্তা), 1 হলো সাধারণ (ডিফল্ট), 2 হলো আরও বিস্তারিত, এবং 3 হলো সবচেয়ে বিস্তারিত (ডিবাগ তথ্য সহ)।

স্তরসমূহ:

· 0 – শুধু ত্রুটি ও গুরুত্বপূর্ণ বার্তা
· 1 – সাধারণ বার্তা (ডিফল্ট)
· 2 – বিস্তারিত বার্তা
· 3 – সবচেয়ে বিস্তারিত (ডিবাগ তথ্য)

উদাহরণ:

```bash
# ন্যূনতম আউটপুট
python manage.py migrate --verbosity 0

# সাধারণ আউটপুট (ডিফল্ট)
python manage.py migrate

# বিস্তারিত আউটপুট
python manage.py migrate --verbosity 2

# ডিবাগ আউটপুট
python manage.py migrate --verbosity 3
```

কখন ব্যবহার করবেন:

· স্ক্রিপ্টে চালানোর সময় --verbosity 0 ব্যবহার করুন
· সমস্যা ডিবাগ করতে --verbosity 3 ব্যবহার করুন
· সাধারণ ব্যবহারে --verbosity 1 (ডিফল্ট) যথেষ্ট

---

৯.৩.৯ --settings অপশন

সম্পূর্ণ নাম: --settings SETTINGS_MODULE

ব্যাখ্যা:
এই অপশনটি ব্যবহার করে আপনি ডিফল্ট সেটিংস মডিউল ওভাররাইড করতে পারেন। এটি তখন উপযোগী যখন আপনার একাধিক সেটিংস ফাইল থাকে (যেমন ডেভেলপমেন্ট, প্রোডাকশন)।

উদাহরণ:

```bash
python manage.py migrate --settings=myproject.settings.production
python manage.py migrate blog --settings=myproject.settings.staging
```

---

৯.৩.১০ --pythonpath অপশন

সম্পূর্ণ নাম: --pythonpath PYTHONPATH

ব্যাখ্যা:
এই অপশনটি ব্যবহার করে আপনি Python পাথ ওভাররাইড করতে পারেন। এটি তখন উপযোগী যখন আপনার প্রজেক্ট ডিরেক্টরি ডিফল্ট পাথে থাকে না।

উদাহরণ:

```bash
python manage.py migrate --pythonpath=/path/to/project
```

---

৯.৩.১১ --traceback অপশন

সম্পূর্ণ নাম: --traceback

ব্যাখ্যা:
এই অপশনটি ব্যবহার করলে, কোনো ত্রুটি ঘটলে সম্পূর্ণ স্ট্যাক ট্রেস দেখায়। ডিফল্টভাবে Django শুধু ত্রুটির বার্তা দেখায়।

উদাহরণ:

```bash
python manage.py migrate --traceback
```

কখন ব্যবহার করবেন:

· ডিবাগিং-এর সময়
· জটিল ত্রুটি সমাধানে

---

৯.৩.১২ --skip-checks অপশন

সম্পূর্ণ নাম: --skip-checks

ব্যাখ্যা:
এই অপশনটি ব্যবহার করলে Django মাইগ্রেশন প্রয়োগের আগে সিস্টেম চেক (system checks) স্কিপ করে। সাধারণত Django মাইগ্রেশনের আগে কিছু চেক চালায় (যেমন মডেল ভ্যালিডেশন)।

উদাহরণ:

```bash
python manage.py migrate --skip-checks
```

কখন ব্যবহার করবেন:

· যখন আপনি জানেন চেকগুলো পাস করবে
· দ্রুত মাইগ্রেশন চালাতে

---

৯.৩.১৩ --run-syncdb অপশন

সম্পূর্ণ নাম: --run-syncdb

ব্যাখ্যা:
এই অপশনটি ব্যবহার করলে Django মাইগ্রেশন প্রয়োগের পাশাপাশি syncdb-ও চালায় (যদি কোনো মাইগ্রেশন না থাকে)।

উদাহরণ:

```bash
python manage.py migrate --run-syncdb
```

কখন ব্যবহার করবেন:

· যখন কোনো মাইগ্রেশন নেই কিন্তু টেবিল তৈরি করতে চান
· লিগ্যাসি প্রজেক্টে

---

৯.৪ migrate কীভাবে Migration Files-কে ডেটাবেসে প্রয়োগ করে

৯.৪.১ প্রয়োগ প্রক্রিয়া

migrate নিচের ধাপগুলো অনুসরণ করে মাইগ্রেশন প্রয়োগ করে:

১. ডেটাবেস কানেকশন তৈরি – settings.py থেকে ডেটাবেস কনফিগারেশন পড়ে এবং সংযোগ তৈরি করে।

২. django_migrations টেবিল চেক – এই টেবিলটি আছে কিনা চেক করে। না থাকলে তৈরি করে।

৩. প্রয়োগ করা মাইগ্রেশন লোড – django_migrations টেবিল থেকে ইতিমধ্যে প্রয়োগ করা মাইগ্রেশনগুলোর তালিকা পড়ে।

৪. পেন্ডিং মাইগ্রেশন শনাক্ত – migrations/ ডিরেক্টরি থেকে সব মাইগ্রেশন লোড করে এবং ইতিমধ্যে প্রয়োগ করা মাইগ্রেশনের সাথে তুলনা করে পেন্ডিং মাইগ্রেশন বের করে।

৫. নির্ভরতা বিশ্লেষণ – মাইগ্রেশনগুলোর dependencies বিশ্লেষণ করে সঠিক ক্রম নির্ধারণ করে।

৬. SQL জেনারেট – প্রতিটি মাইগ্রেশনের জন্য প্রয়োজনীয় SQL Query জেনারেট করে।

৭. SQL চালায় – ডেটাবেসে SQL Query চালায়।

৮. django_migrations আপডেট – সফলভাবে প্রয়োগ করা মাইগ্রেশনের এন্ট্রি django_migrations টেবিলে যোগ করে।

৯. আউটপুট দেখায় – কী কী মাইগ্রেশন প্রয়োগ করা হয়েছে তা দেখায়।

---

৯.৪.২ SQL জেনারেশন প্রক্রিয়া

মাইগ্রেশন প্রয়োগের সময় Django প্রতিটি অপারেশন থেকে SQL জেনারেট করে:

CreateModel থেকে SQL:

```sql
CREATE TABLE "blog_post" (
    "id" integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    "title" varchar(200) NOT NULL,
    "content" text NOT NULL,
    "created_at" datetime NOT NULL,
    "author_id" integer NOT NULL REFERENCES "auth_user" ("id") DEFERRABLE INITIALLY DEFERRED
);
```

AddField থেকে SQL:

```sql
ALTER TABLE "blog_post" ADD COLUMN "is_published" bool NOT NULL DEFAULT false;
```

AlterField থেকে SQL:

```sql
ALTER TABLE "blog_post" ALTER COLUMN "title" TYPE varchar(300);
```

RemoveField থেকে SQL:

```sql
ALTER TABLE "blog_post" DROP COLUMN "old_field";
```

---

৯.৪.৩ django_migrations টেবিলের গঠন

django_migrations টেবিলটি migrate-এর জন্য অত্যন্ত গুরুত্বপূর্ণ। এর গঠন:

```sql
CREATE TABLE django_migrations (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    app varchar(255) NOT NULL,
    name varchar(255) NOT NULL,
    applied datetime NOT NULL
);
```

প্রতিটি কলামের ব্যাখ্যা:

কলাম টাইপ বর্ণনা
id integer প্রাইমারি কী
app varchar(255) অ্যাপের নাম (যেমন 'blog')
name varchar(255) মাইগ্রেশন ফাইলের নাম (যেমন '0002_add_slug_field')
applied datetime মাইগ্রেশন প্রয়োগের তারিখ ও সময়

উদাহরণ ডেটা:

```sql
id | app  | name                    | applied
---|------|-------------------------|-------------------
1  | blog | 0001_initial            | 2026-03-07 10:30:00
2  | blog | 0002_add_slug_field     | 2026-03-07 10:35:00
3  | blog | 0003_add_is_published   | 2026-03-07 10:40:00
```

---

৯.৫ migrate-এর ইন্টার্নাল ওয়ার্কফ্লো

৯.৫.১ সম্পূর্ণ ওয়ার্কফ্লো ডায়াগ্রাম

```
1. কমান্ড ইনপুট
   ↓
2. সেটিংস লোড
   ↓
3. ডেটাবেস কানেকশন
   ↓
4. django_migrations টেবিল চেক/তৈরি
   ↓
5. প্রয়োগ করা মাইগ্রেশন লোড
   ↓
6. পেন্ডিং মাইগ্রেশন শনাক্ত
   ↓
7. নির্ভরতা বিশ্লেষণ (গ্রাফ)
   ↓
8. SQL জেনারেট
   ↓
9. SQL চালায় (ট্রানজেকশনে)
   ↓
10. django_migrations আপডেট
   ↓
11. আউটপুট দেখায়
```

---

৯.৫.২ ধাপে-ধাপে বিস্তারিত ব্যাখ্যা

Step 1: কমান্ড ইনপুট

```bash
python manage.py migrate blog
```

· sys.argv থেকে আর্গুমেন্টগুলো পড়া হয়
· argparse ব্যবহার করে প্যারামিটার পার্স করা হয়

Step 2: সেটিংস লোড

· django.setup() কল করা হয়
· settings.py ফাইল থেকে সব কনফিগারেশন লোড হয়
· INSTALLED_APPS থেকে অ্যাপগুলোর তালিকা পাওয়া যায়
· DATABASES থেকে ডেটাবেস কনফিগারেশন পাওয়া যায়

Step 3: ডেটাবেস কানেকশন

```python
# django.db.connections
connection = connections[using]  # using = 'default'
connection.prepare_database()
```

Step 4: django_migrations টেবিল চেক/তৈরি

```python
# django.db.migrations.recorder.MigrationRecorder
recorder = MigrationRecorder(connection)
if not recorder.has_table():
    recorder.create_table()
```

Step 5: প্রয়োগ করা মাইগ্রেশন লোড

```python
applied_migrations = recorder.applied_migrations()
# applied_migrations = {('blog', '0001_initial'), ('blog', '0002_add_slug_field')}
```

Step 6: পেন্ডিং মাইগ্রেশন শনাক্ত

```python
# django.db.migrations.loader.MigrationLoader
loader = MigrationLoader(connection)
pending_migrations = loader.detect_changes()
# pending_migrations = [('blog', '0003_add_is_published')]
```

Step 7: নির্ভরতা বিশ্লেষণ

```python
# django.db.migrations.executor.MigrationExecutor
executor = MigrationExecutor(connection)
plan = executor.migration_plan(pending_migrations)
# plan = [(migration, False), ...]  # False = forwards
```

Step 8: SQL জেনারেট

```python
# django.db.migrations.executor.MigrationExecutor
for migration, is_reverse in plan:
    if not is_reverse:
        statements = migration.operations[0].database_forwards(...)
        # statements = ['CREATE TABLE ...', 'ALTER TABLE ...']
```

Step 9: SQL চালায় (ট্রানজেকশনে)

```python
with connection.schema_editor() as schema_editor:
    for statement in statements:
        schema_editor.execute(statement)
```

Step 10: django_migrations আপডেট

```python
recorder.record_applied(app_label, migration_name)
# INSERT INTO django_migrations (app, name, applied) VALUES ('blog', '0003_add_is_published', NOW())
```

Step 11: আউটপুট দেখায়

```python
self.stdout.write("Applying blog.0003_add_is_published... OK")
```

---

৯.৫.৩ MigrationExecutor-এর গভীর বিশ্লেষণ

MigrationExecutor হলো সেই ক্লাস যা আসলে মাইগ্রেশন প্রয়োগ করে। এটি নিচের মেথডগুলো ব্যবহার করে:

migration_plan() মেথড:

· পেন্ডিং মাইগ্রেশনগুলোর জন্য একটি পরিকল্পনা তৈরি করে
· নির্ভরতা বিশ্লেষণ করে সঠিক ক্রম নির্ধারণ করে
· কোন মাইগ্রেশন ফরওয়ার্ড (apply) এবং কোনটি রিভার্স (rollback) হবে তা নির্ধারণ করে

apply_migration() মেথড:

· একটি মাইগ্রেশন প্রয়োগ করে
· state_forwards কল করে স্টেট আপডেট করে
· database_forwards কল করে SQL চালায়
· record_applied কল করে django_migrations আপডেট করে

unapply_migration() মেথড:

· একটি মাইগ্রেশন রোলব্যাক করে
· state_backwards কল করে স্টেট রোলব্যাক করে
· database_backwards কল করে SQL চালায়
· record_unapplied কল করে django_migrations থেকে ডিলিট করে

---

৯.৬ migrate-এর সাধারণ আউটপুট বিশ্লেষণ

৯.৬.১ সফল আউটপুট

```bash
$ python manage.py migrate blog

Operations to perform:
  Apply all migrations: blog
Running migrations:
  Applying blog.0002_add_slug_field... OK
  Applying blog.0003_add_is_published... OK
  Applying blog.0004_populate_categories... OK
```

আউটপুটের ব্যাখ্যা:

· Operations to perform: – কী কী করা হবে
· Apply all migrations: blog – blog অ্যাপের সব মাইগ্রেশন প্রয়োগ
· Running migrations: – মাইগ্রেশন প্রয়োগ শুরু
· Applying blog.0002_add_slug_field... OK – প্রতিটি মাইগ্রেশন সফলভাবে প্রয়োগ

---

৯.৬.২ কোনো মাইগ্রেশন না থাকলে

```bash
$ python manage.py migrate

Operations to perform:
  Apply all migrations: admin, auth, blog, contenttypes, sessions
Running migrations:
  No migrations to apply.
```

আউটপুটের ব্যাখ্যা:

· No migrations to apply. – কোনো পেন্ডিং মাইগ্রেশন নেই
· সব মাইগ্রেশন ইতিমধ্যে প্রয়োগ করা হয়েছে

---

৯.৬.৩ প্রথমবার migrate চালালে

```bash
$ python manage.py migrate

Operations to perform:
  Apply all migrations: admin, auth, blog, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying blog.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying sessions.0001_initial... OK
```

আউটপুটের ব্যাখ্যা:

· প্রথমবার migrate চালালে সব অ্যাপের ইনিশিয়াল মাইগ্রেশন প্রয়োগ হয়
· ক্রম: contenttypes → auth → blog → admin → sessions

---

৯.৬.৪ রোলব্যাক (Rollback) আউটপুট

```bash
$ python manage.py migrate blog 0001

Operations to perform:
  Target specific migration: 0001_initial, from blog
Running migrations:
  Rendering model states... DONE
  Unapplying blog.0003_add_is_published... OK
  Unapplying blog.0002_add_slug_field... OK
```

আউটপুটের ব্যাখ্যা:

· Target specific migration: 0001_initial – 0001 মাইগ্রেশন পর্যন্ত যেতে হবে
· Unapplying – মাইগ্রেশনগুলো রোলব্যাক করা হচ্ছে
· 0003 এবং 0002 রোলব্যাক হয়েছে, 0001 থাকবে

---

৯.৬.৫ --fake আউটপুট

```bash
$ python manage.py migrate blog --fake

Operations to perform:
  Apply all migrations: blog
Running migrations:
  Applying blog.0002_add_slug_field... FAKED
  Applying blog.0003_add_is_published... FAKED
```

আউটপুটের ব্যাখ্যা:

· FAKED – মাইগ্রেশন ফেক করা হয়েছে (শুধু মার্ক করা হয়েছে)
· ডেটাবেসে কোনো পরিবর্তন হয়নি

---

৯.৬.৬ --plan আউটপুট

```bash
$ python manage.py migrate --plan

Planned operations:
  blog.0002_add_slug_field
    Apply AddField slug to post
  blog.0003_add_is_published
    Apply AddField is_published to post
  blog.0004_populate_categories
    Apply RunPython populate_categories
```

আউটপুটের ব্যাখ্যা:

· Planned operations: – কী কী করা হবে তার পরিকল্পনা
· প্রতিটি মাইগ্রেশন ও তার অপারেশন দেখানো হয়েছে

---

৯.৭ Fake Migrations এবং তার ব্যবহার

৯.৭.১ Fake Migration কী?

Fake Migration হলো সেই প্রক্রিয়া যেখানে Django মাইগ্রেশনটি আসলে ডেটাবেসে প্রয়োগ না করে শুধু django_migrations টেবিলে মার্ক করে দেয় যে মাইগ্রেশনটি প্রয়োগ করা হয়েছে। এটি তখন ব্যবহার করা হয় যখন ডেটাবেসের স্কিমা ইতিমধ্যে মাইগ্রেশনের সাথে মেলে।

---

৯.৭.২ Fake Migration-এর প্রকারভেদ

১. সাধারণ Fake:

```bash
python manage.py migrate blog --fake
```

এটি সব পেন্ডিং মাইগ্রেশন ফেক করে।

২. নির্দিষ্ট মাইগ্রেশন Fake:

```bash
python manage.py migrate blog 0002 --fake
```

এটি 0002 মাইগ্রেশন পর্যন্ত ফেক করে।

৩. Fake Initial:

```bash
python manage.py migrate blog --fake-initial
```

এটি ইনিশিয়াল মাইগ্রেশন ফেক করে (যদি টেবিল থাকে)।

---

৯.৭.৩ Fake Migration কখন ব্যবহার করবেন

Scenario 1: ডেটাবেস ইতিমধ্যে আপডেট থাকলে

যদি আপনি ম্যানুয়ালি ডেটাবেস আপডেট করে থাকেন, তাহলে --fake ব্যবহার করে django_migrations আপডেট করতে পারেন।

```bash
# ম্যানুয়ালি টেবিল তৈরি করা হয়েছে
# এখন Django-কে জানাতে হবে
python manage.py migrate blog --fake
```

Scenario 2: মাইগ্রেশন ফাইল পরিবর্তন করলে

যদি আপনি একটি ইতিমধ্যে প্রয়োগ করা মাইগ্রেশন ফাইল পরিবর্তন করেন, তাহলে --fake ব্যবহার করতে পারেন।

```bash
# মাইগ্রেশন ফাইল এডিট করা হয়েছে
# কিন্তু ডেটাবেস ইতিমধ্যে আপডেট
python manage.py migrate blog 0002 --fake
```

Scenario 3: django_migrations টেবিল হারিয়ে গেলে

যদি django_migrations টেবিল হারিয়ে যায় বা ক্ষতিগ্রস্ত হয়, তাহলে --fake ব্যবহার করে পুনরায় তৈরি করতে পারেন।

```bash
# django_migrations টেবিল রিক্রিয়েট
python manage.py migrate --fake
```

Scenario 4: ডেটাবেস ইম্পোর্ট করলে

যদি আপনি একটি পুরোনো ডেটাবেস ইম্পোর্ট করেন, তাহলে --fake-initial ব্যবহার করতে পারেন।

```bash
# পুরোনো ডেটাবেস ইম্পোর্ট
python manage.py migrate --fake-initial
```

---

৯.৭.৪ Fake Migration-এর সতর্কতা

⚠️ অত্যন্ত সতর্কতার সাথে ব্যবহার করুন!

Fake Migration ব্যবহার করার সময় নিচের বিষয়গুলো মনে রাখবেন:

1. ডেটাবেস স্কিমা চেক করুন – নিশ্চিত হোন যে ডেটাবেস স্কিমা সত্যিই মাইগ্রেশনের সাথে মেলে।
2. ডেটা ব্যাকআপ নিন – ভুল হলে ডেটা হারাতে পারেন।
3. ডেভেলপমেন্টে ব্যবহার করুন – প্রোডাকশনে ব্যবহার করার আগে ডেভেলপমেন্টে পরীক্ষা করুন।
4. টিমকে জানান – টিমের অন্য সদস্যদের জানান যে আপনি fake migration ব্যবহার করছেন।
5. ডকুমেন্ট করুন – কেন fake migration ব্যবহার করছেন তা ডকুমেন্ট করুন।

---

৯.৮ Migration Rollback (পূর্ববর্তী অবস্থায় ফিরে যাওয়া)

৯.৮.১ Rollback কী?

Rollback হলো পূর্ববর্তী মাইগ্রেশন অবস্থায় ফিরে যাওয়ার প্রক্রিয়া। যদি কোনো মাইগ্রেশন সমস্যা সৃষ্টি করে, তাহলে আপনি রোলব্যাক করে পূর্ববর্তী অবস্থায় ফিরে যেতে পারেন।

---

৯.৮.২ Rollback করার পদ্ধতি

পদ্ধতি ১: নির্দিষ্ট মাইগ্রেশন পর্যন্ত রোলব্যাক

```bash
python manage.py migrate blog 0001
```

এটি 0001 মাইগ্রেশন পর্যন্ত ফিরে যায় (0002, 0003 রোলব্যাক হয়)।

পদ্ধতি ২: সব মাইগ্রেশন রোলব্যাক (zero)

```bash
python manage.py migrate blog zero
```

এটি সব মাইগ্রেশন রোলব্যাক করে (কোনো টেবিল থাকবে না)।

পদ্ধতি ৩: একটি মাইগ্রেশন রোলব্যাক

```bash
python manage.py migrate blog 0002
```

এটি 0002 পর্যন্ত ফিরে যায় (0003 রোলব্যাক হয়)।

---

৯.৮.৩ Rollback-এর উদাহরণ

Scenario: 0003 মাইগ্রেশন সমস্যা তৈরি করছে

```bash
# বর্তমান অবস্থা: 0003 প্রয়োগ করা হয়েছে
# django_migrations:
# 0001_initial
# 0002_add_slug_field
# 0003_add_is_published

# Rollback to 0002
python manage.py migrate blog 0002

# django_migrations এখন:
# 0001_initial
# 0002_add_slug_field

# 0003 রোলব্যাক হয়েছে
```

---

৯.৮.৪ Rollback-এর আউটপুট

```bash
$ python manage.py migrate blog 0002

Operations to perform:
  Target specific migration: 0002_add_slug_field, from blog
Running migrations:
  Rendering model states... DONE
  Unapplying blog.0003_add_is_published... OK
```

আউটপুটের ব্যাখ্যা:

· Target specific migration: 0002_add_slug_field – 0002 পর্যন্ত যেতে হবে
· Unapplying blog.0003_add_is_published... OK – 0003 রোলব্যাক হয়েছে

---

৯.৮.৫ Rollback-এর সতর্কতা

⚠️ Rollback করার সময় নিচের বিষয়গুলো মনে রাখবেন:

1. ডেটা লোকসান – কিছু রোলব্যাক ডেটা লোকসান ঘটাতে পারে (যেমন RemoveField)।
2. নির্ভরতা – অন্য অ্যাপের মাইগ্রেশন যদি এই মাইগ্রেশনের উপর নির্ভর করে, তাহলে সমস্যা হতে পারে।
3. ব্যাকআপ – রোলব্যাক করার আগে ডেটাবেস ব্যাকআপ নিন।
4. ডেভেলপমেন্টে পরীক্ষা – প্রোডাকশনে রোলব্যাক করার আগে ডেভেলপমেন্টে পরীক্ষা করুন।

---

৯.৯ migrate-এর সাথে বিভিন্ন অপশনের ব্যবহারিক উদাহরণ

৯.৯.১ সাধারণ মাইগ্রেশন প্রয়োগ

```bash
# সব মাইগ্রেশন প্রয়োগ
python manage.py migrate

# নির্দিষ্ট অ্যাপের মাইগ্রেশন প্রয়োগ
python manage.py migrate blog
```

---

৯.৯.২ ফেক মাইগ্রেশন

```bash
# সব মাইগ্রেশন ফেক
python manage.py migrate --fake

# নির্দিষ্ট অ্যাপের মাইগ্রেশন ফেক
python manage.py migrate blog --fake

# ইনিশিয়াল মাইগ্রেশন ফেক
python manage.py migrate blog --fake-initial
```

---

৯.৯.৩ রোলব্যাক

```bash
# 0002 পর্যন্ত রোলব্যাক
python manage.py migrate blog 0002

# সব রোলব্যাক
python manage.py migrate blog zero
```

---

৯.৯.৪ প্ল্যান দেখে মাইগ্রেশন

```bash
# প্ল্যান দেখুন
python manage.py migrate --plan

# বিস্তারিত প্ল্যান
python manage.py migrate --plan --verbosity 3
```

---

৯.৯.৫ নির্দিষ্ট ডেটাবেসে

```bash
# ডিফল্ট ডেটাবেসে
python manage.py migrate

# নির্দিষ্ট ডেটাবেসে
python manage.py migrate --database=analytics
```

---

৯.৯.৬ CI/CD পাইপলাইনে

```bash
# অটোমেটেড ডিপ্লয়মেন্টে
python manage.py migrate --noinput

# ত্রুটি ধরতে
python manage.py migrate --verbosity 0
```

---

৯.১০ migrate-এর সাধারণ ভুল ও সমাধান

ভুল কারণ সমাধান
No migrations to apply সব মাইগ্রেশন প্রয়োগ করা হয়েছে নতুন মাইগ্রেশন তৈরি করুন
django_migrations table doesn't exist প্রথমবার migrate চালাচ্ছেন migrate চালালেই তৈরি হবে
Relation already exists টেবিল ইতিমধ্যে আছে --fake-initial ব্যবহার করুন
Cannot add foreign key constraint রেফারেন্স টেবিল নেই নির্ভরতা চেক করুন
Migration 0002 not found মাইগ্রেশন ফাইল নেই makemigrations চালান
Conflicting migrations কনফ্লিক্টিং মাইগ্রেশন --merge ব্যবহার করুন

---

৯.১০.১ Relation already exists সমাধান

```bash
# যদি টেবিল ইতিমধ্যে থাকে
python manage.py migrate blog --fake-initial

# অথবা
python manage.py migrate blog --fake
```

---

৯.১০.২ Cannot add foreign key constraint সমাধান

```bash
# 1. নির্ভরতা চেক করুন
# 2. সঠিক ক্রমে মাইগ্রেশন চালান
python manage.py migrate auth
python manage.py migrate blog
```

---

৯.১০.৩ Migration not found সমাধান

```bash
# 1. makemigrations চালান
python manage.py makemigrations blog

# 2. তারপর migrate
python manage.py migrate blog
```

---

৯.১১ migrate-এর পেশাদার টিপস

১. নিয়মিত migrate চালান – প্রতিটি মাইগ্রেশন তৈরির পর migrate চালান।

```bash
python manage.py makemigrations
python manage.py migrate
```

২. --plan ব্যবহার করুন – বড় পরিবর্তনের আগে --plan ব্যবহার করে দেখুন কী হবে।

```bash
python manage.py migrate --plan
```

৩. ব্যাকআপ নিন – প্রোডাকশনে migrate চালানোর আগে ডেটাবেস ব্যাকআপ নিন।

```bash
pg_dump mydb > backup.sql
python manage.py migrate
```

৪. --noinput ব্যবহার করুন – অটোমেটেড স্ক্রিপ্টে --noinput ব্যবহার করুন।

```bash
python manage.py migrate --noinput
```

৫. --fake সাবধানতার সাথে ব্যবহার করুন – শুধু প্রয়োজন হলে এবং বুঝে ব্যবহার করুন।

```bash
# শুধু তখনই ব্যবহার করুন যখন নিশ্চিত
python manage.py migrate blog --fake
```

৬. ভার্বোসিটি কন্ট্রোল করুন – ডিবাগিং-এর সময় --verbosity 3 ব্যবহার করুন।

```bash
python manage.py migrate --verbosity 3
```

৭. মাইগ্রেশন রোলব্যাক করার আগে চিন্তা করুন – রোলব্যাক ডেটা লোকসান ঘটাতে পারে।

---

৯.১২ Skillion প্রজেক্টে migrate-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS) যেখানে আমরা নিয়মিত মাইগ্রেশন প্রয়োগ করি। এখানে migrate-এর ব্যবহার:

```bash
# 1. সব মাইগ্রেশন প্রয়োগ
python manage.py migrate

# 2. নির্দিষ্ট অ্যাপের মাইগ্রেশন
python manage.py migrate courses
python manage.py migrate accounts
python manage.py migrate payments

# 3. নির্দিষ্ট মাইগ্রেশন পর্যন্ত
python manage.py migrate courses 0003

# 4. রোলব্যাক
python manage.py migrate courses 0002

# 5. ফেক মাইগ্রেশন (যদি প্রয়োজন হয়)
python manage.py migrate courses --fake

# 6. CI/CD পাইপলাইনে
python manage.py migrate --noinput
```

Skillion-এর ডিপ্লয়মেন্ট স্ক্রিপ্ট:

```bash
#!/bin/bash
# deploy.sh

echo "Running migrations..."
python manage.py migrate --noinput

if [ $? -eq 0 ]; then
    echo "Migrations applied successfully"
else
    echo "Migration failed!"
    exit 1
fi
```

Skillion-এর মাইগ্রেশন হিস্ট্রি:

```bash
$ python manage.py showmigrations

admin
 [X] 0001_initial
 [X] 0002_logentry_remove_auto_add
auth
 [X] 0001_initial
 [X] 0012_alter_user_first_name_max_length
courses
 [X] 0001_initial
 [X] 0002_add_category_model
 [X] 0003_add_rating_field
 [X] 0004_populate_categories
 [X] 0005_add_enrollment_model
payments
 [X] 0001_initial
 [X] 0002_add_payment_status
```

---

───────────

📝 সারাংশ (Summary)

· migrate হলো Django-র একটি কমান্ড যা Migration Files-কে ডেটাবেসে প্রয়োগ করে।
· এটি python manage.py migrate [app_label] [migration_name] [options] সিনট্যাক্সে চালানো হয়।
· --fake অপশন ব্যবহার করে মাইগ্রেশন শুধু মার্ক করা যায় (প্রয়োগ না করে)।
· --fake-initial ইনিশিয়াল মাইগ্রেশন ফেক করতে ব্যবহার করা হয় (যদি টেবিল থাকে)।
· --plan অপশন দেখায় কী মাইগ্রেশন প্রয়োগ হবে (প্রিভিউ)।
· --database নির্দিষ্ট ডেটাবেসে মাইগ্রেশন প্রয়োগ করতে ব্যবহার করা হয়।
· --noinput অটোমেটেড স্ক্রিপ্টে ব্যবহার করা হয়।
· MigrationExecutor মাইগ্রেশন প্রয়োগ করে এবং MigrationRecorder ইতিহাস ট্র্যাক করে।
· django_migrations টেবিলে সব প্রয়োগ করা মাইগ্রেশন সংরক্ষিত হয়।
· Rollback করতে python manage.py migrate app_name migration_name ব্যবহার করা হয়।
· zero দিয়ে সব মাইগ্রেশন রোলব্যাক করা যায়।
· Fake Migration সাবধানতার সাথে ব্যবহার করতে হবে।

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ব্যাকআপ না নেওয়া – প্রোডাকশনে migrate চালানোর আগে ব্যাকআপ না নেওয়া। সমাধান: সব সময় ব্যাকআপ নিন।

২. --fake অপব্যবহার – বুঝে না ব্যবহার করলে ডেটাবেস অসমঞ্জস হতে পারে। সমাধান: শুধু প্রয়োজন হলে ব্যবহার করুন।

৩. --plan না দেখা – বড় পরিবর্তনের আগে --plan না দেখা। সমাধান: আগে দেখুন কী হবে।

৪. রোলব্যাক করার সময় ডেটা চেক না করা – রোলব্যাক ডেটা লোকসান ঘটাতে পারে। সমাধান: রোলব্যাকের আগে ডেটা চেক করুন।

৫. মাইগ্রেশন ক্রম না মেনে চলা – নির্ভরতা ভাঙা। সমাধান: সঠিক ক্রমে মাইগ্রেশন চালান।

৬. noinput ভুলে যাওয়া – CI/CD পাইপলাইনে --noinput ব্যবহার না করা। সমাধান: সব সময় --noinput ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. মাইগ্রেশনের আগে প্ল্যান দেখুন:

```bash
python manage.py migrate --plan
```

২. ব্যাকআপ নিন:

```bash
pg_dump mydb > backup_$(date +%Y%m%d).sql
python manage.py migrate
```

৩. CI/CD পাইপলাইনে --noinput ব্যবহার করুন:

```bash
python manage.py migrate --noinput
```

৪. রোলব্যাক করার আগে ডেটা চেক করুন:

```bash
python manage.py migrate --plan
python manage.py migrate blog 0002
```

৫. Fake migration শুধু ডেভেলপমেন্টে ব্যবহার করুন:

```bash
python manage.py migrate blog --fake
```

৬. মাইগ্রেশন স্ট্যাটাস দেখুন:

```bash
python manage.py showmigrations
```

───────────

🏋️ ব্যায়াম (Exercises)

১. একটি নতুন অ্যাপ তৈরি করুন, মডেল তৈরি করুন, মাইগ্রেশন তৈরি করুন এবং migrate চালান।

```bash
python manage.py startapp testapp
# models.py-তে মডেল তৈরি
python manage.py makemigrations testapp
python manage.py migrate testapp
```

২. নতুন ফিল্ড যোগ করুন, মাইগ্রেশন তৈরি করুন এবং migrate চালান।

```bash
python manage.py makemigrations testapp --name add_field
python manage.py migrate testapp
```

৩. --plan ব্যবহার করে দেখুন কী মাইগ্রেশন প্রয়োগ হবে।

```bash
python manage.py migrate --plan
```

৪. একটি মাইগ্রেশন রোলব্যাক করুন।

```bash
python manage.py migrate testapp 0001
```

৫. --fake ব্যবহার করে একটি মাইগ্রেশন ফেক করুন।

```bash
python manage.py migrate testapp --fake
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: মাইগ্রেশন ম্যানেজমেন্ট সিস্টেম

```bash
# Step 1: নতুন প্রজেক্ট তৈরি
django-admin startproject migration_project
cd migration_project
python manage.py startapp blog

# Step 2: models.py-তে মডেল তৈরি
# class Post(models.Model):
#     title = models.CharField(max_length=200)

# Step 3: মাইগ্রেশন তৈরি ও প্রয়োগ
python manage.py makemigrations blog
python manage.py migrate blog

# Step 4: নতুন ফিল্ড যোগ
# slug = models.SlugField(unique=True)

# Step 5: মাইগ্রেশন তৈরি
python manage.py makemigrations blog --name add_slug_field

# Step 6: প্ল্যান দেখুন
python manage.py migrate --plan

# Step 7: মাইগ্রেশন প্রয়োগ
python manage.py migrate blog

# Step 8: রোলব্যাক
python manage.py migrate blog 0001

# Step 9: আবার প্রয়োগ
python manage.py migrate blog
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: migrate এবং makemigrations-এর মধ্যে পার্থক্য কী?

উত্তর: makemigrations Model পরিবর্তন শনাক্ত করে Migration Files তৈরি করে। migrate সেই Migration Files-কে ডেটাবেসে প্রয়োগ করে এবং স্কিমা পরিবর্তন করে।

---

প্রশ্ন ২: --fake অপশন কী এবং কখন ব্যবহার করবেন?

উত্তর: --fake অপশন মাইগ্রেশন প্রয়োগ না করে শুধু django_migrations টেবিলে মার্ক করে। এটি ব্যবহার করবেন যখন ডেটাবেস স্কিমা ইতিমধ্যে মাইগ্রেশনের সাথে মেলে কিন্তু django_migrations টেবিলে এন্ট্রি নেই।

---

প্রশ্ন ৩: Rollback কীভাবে করবেন?

উত্তর: python manage.py migrate app_name migration_name ব্যবহার করে Rollback করা যায়। উদাহরণ: python manage.py migrate blog 0002 0002 মাইগ্রেশন পর্যন্ত ফিরে যায়। zero দিয়ে সব রোলব্যাক করা যায়।

---

প্রশ্ন ৪: django_migrations টেবিলের কাজ কী?

উত্তর: django_migrations টেবিলে সব প্রয়োগ করা মাইগ্রেশনের ইতিহাস সংরক্ষিত থাকে। Django এই টেবিল ব্যবহার করে জানে কোন মাইগ্রেশন প্রয়োগ করা হয়েছে এবং কোনটি পেন্ডিং।

---

প্রশ্ন ৫: --plan অপশন কী করে?

উত্তর: --plan দেখায় যে migrate চালালে কী কী মাইগ্রেশন প্রয়োগ হবে (অথবা রোলব্যাক হবে), কিন্তু প্রকৃতপক্ষে কোনো পরিবর্তন করে না। এটি একটি প্রিভিউ মোড।

---

প্রশ্ন ৬: Fake Migration-এর ঝুঁকি কী?

উত্তর: Fake Migration ব্যবহার করলে ডেটাবেস অসমঞ্জস (inconsistent) হয়ে যেতে পারে যদি ডেটাবেস স্কিমা সত্যিই মাইগ্রেশনের সাথে না মেলে। এটি ডেটা লোকসান বা অ্যাপ্লিকেশন ত্রুটির কারণ হতে পারে।

---

প্রশ্ন ৭: CI/CD পাইপলাইনে migrate কীভাবে ব্যবহার করবেন?

উত্তর: CI/CD পাইপলাইনে --noinput ব্যবহার করে migrate চালানো হয়, যাতে কোনো ইনপুটের প্রয়োজন না হয়। উদাহরণ: python manage.py migrate --noinput

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই