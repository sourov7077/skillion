━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯১: makemigrations কমান্ড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা Migration Files-এর গঠন ও প্রতিটি অংশের বিস্তারিত ব্যাখ্যা জেনেছি। এখন আমরা Django-র সবচেয়ে গুরুত্বপূর্ণ কমান্ডগুলোর একটি—makemigrations—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। makemigrations হলো সেই কমান্ড যা আপনার Model-এর পরিবর্তন শনাক্ত করে এবং সেই পরিবর্তন অনুযায়ী Migration Files তৈরি করে। এই অধ্যায়ে আমরা makemigrations কমান্ডের প্রতিটি দিক, প্রতিটি অপশন, প্রতিটি প্যারামিটার, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• makemigrations কমান্ড কী এবং কেন এটি অপরিহার্য
• makemigrations-এর সম্পূর্ণ সিনট্যাক্স
• makemigrations-এর সকল অপশন ও ফ্ল্যাগের বিস্তারিত ব্যাখ্যা
• makemigrations কীভাবে Model-এর পরিবর্তন শনাক্ত করে
• makemigrations-এর ইন্টার্নাল ওয়ার্কফ্লো
• makemigrations-এর আউটপুট বিশ্লেষণ
• makemigrations-এর সাথে --name, --empty, --check, --dry-run, --verbosity ইত্যাদি অপশনের ব্যবহার
• makemigrations-এর সাধারণ ভুল ও সমাধান
• Skillion প্রজেক্টে makemigrations-এর ব্যবহারিক প্রয়োগ

───────────

৯১.১ makemigrations কমান্ডের পরিচয়

৯১.১.১ makemigrations কী?

makemigrations হলো Django-র একটি ম্যানেজমেন্ট কমান্ড যা আপনার Model-এর সংজ্ঞায় করা পরিবর্তনগুলো শনাক্ত করে এবং সেই পরিবর্তনগুলোর উপর ভিত্তি করে Migration Files তৈরি করে। এটি আসলে একটি "পরিকল্পনা তৈরি" করার টুল—এটি বলে দেয় ডেটাবেসে কী কী পরিবর্তন করতে হবে, কিন্তু তা ডেটাবেসে প্রয়োগ করে না। প্রকৃত প্রয়োগের জন্য migrate কমান্ড ব্যবহার করতে হয়।

সহজ ভাষায়: makemigrations হলো একটি "ডিফারেন্স ইঞ্জিন" যা আপনার বর্তমান Model (models.py) এবং পূর্ববর্তী মাইগ্রেশন ফাইলগুলোর মধ্যে পার্থক্য বের করে এবং একটি নতুন মাইগ্রেশন ফাইল তৈরি করে।

৯১.১.২ makemigrations কেন গুরুত্বপূর্ণ?

makemigrations-এর গুরুত্ব অপরিসীম, কারণ:

১. অটোমেশন – এটি ম্যানুয়ালি SQL লেখার ঝামেলা দূর করে। Django স্বয়ংক্রিয়ভাবে প্রয়োজনীয় SQL জেনারেট করে।
২. শুদ্ধতা – এটি নিশ্চিত করে যে Model-এর পরিবর্তন সঠিকভাবে ডেটাবেস স্কিমাতে রূপান্তরিত হচ্ছে।
৩. ভার্সন কন্ট্রোল – এটি পরিবর্তনগুলোর একটি ইতিহাস তৈরি করে, যা টিমের সবাই শেয়ার করতে পারে।
৪. রোলব্যাক – এটি পূর্ববর্তী অবস্থায় ফিরে যাওয়ার সুযোগ দেয়, কারণ প্রতিটি পরিবর্তন আলাদা ফাইলে সংরক্ষিত হয়।
৫. সুরক্ষা – এটি ডেটা লোকসানের ঝুঁকি কমায়, কারণ পরিবর্তনগুলো পরীক্ষা করার সুযোগ থাকে।

৯১.১.৩ makemigrations বনাম migrate

makemigrations migrate
Model পরিবর্তন শনাক্ত করে Migration Files প্রয়োগ করে
Migration Files তৈরি করে ডেটাবেসে SQL চালায়
ডেটাবেসে কোনো পরিবর্তন করে না ডেটাবেস স্কিমা পরিবর্তন করে
নিরাপদ (যেকোনো সময় চালানো যায়) সতর্কতার সাথে করতে হবে
আউটপুট: Python ফাইল আউটপুট: ডেটাবেস পরিবর্তন

---

৯১.২ makemigrations-এর সম্পূর্ণ সিনট্যাক্স

৯১.২.১ বেসিক সিনট্যাক্স

```bash
python manage.py makemigrations [app_label] [options]
```

৯১.২.২ সিনট্যাক্সের প্রতিটি অংশের ব্যাখ্যা

───────────
Command: python manage.py makemigrations
─────────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Model-এ করা পরিবর্তনগুলো শনাক্ত করে এবং সেই পরিবর্তন অনুযায়ী Migration Files তৈরি করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. সব অ্যাপের models.py ফাইল স্ক্যান করে
2. বর্তমান মডেল স্টেটের সাথে পূর্ববর্তী মাইগ্রেশন স্টেটের তুলনা করে
3. পরিবর্তনগুলো শনাক্ত করে
4. প্রয়োজনীয় Migration Files তৈরি করে
5. migrations/ ডিরেক্টরিতে ফাইলগুলো সংরক্ষণ করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
ডেভেলপারদের ম্যানুয়ালি SQL লিখতে হতো, যা অত্যন্ত সময়সাপেক্ষ এবং ভুলপ্রবণ। ডেটাবেস স্কিমা পরিবর্তন করা অত্যন্ত কঠিন হয়ে যেত।

🧠 Django Internal Behaviour:
makemigrations কমান্ডটি django.core.management.commands.makemigrations মডিউলের Command ক্লাস দ্বারা পরিচালিত হয়। এটি MigrationAutodetector ক্লাস ব্যবহার করে পরিবর্তনগুলো শনাক্ত করে এবং MigrationWriter ক্লাস ব্যবহার করে মাইগ্রেশন ফাইল লেখে।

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
বিভিন্ন ভার্সন: python3, python3.10, python3.11 ইত্যাদি।

---

Word 2: manage.py
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Management Script
উদ্দেশ্য: Django প্রজেক্টের সব ম্যানেজমেন্ট কমান্ডের এন্ট্রি পয়েন্ট। এটি প্রজেক্টের সেটিংস লোড করে এবং বিভিন্ন কমান্ড (runserver, makemigrations, migrate, shell ইত্যাদি) চালানোর সুযোগ দেয়।
কোথায় থাকে: প্রজেক্টের রুট ডিরেক্টরিতে।
কেন exist করে: Django কমান্ডগুলোকে একটি কেন্দ্রীয় পয়েন্ট থেকে চালানোর জন্য।
Internal architecture: manage.py ফাইলটি django.core.management.execute_from_command_line() ফাংশন কল করে, যা কমান্ডটি পার্স করে এবং appropriate কমান্ড ক্লাস এক্সিকিউট করে।

---

Word 3: makemigrations
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Make Migrations (মাইগ্রেশন তৈরি করো)
উদ্দেশ্য: Model পরিবর্তন শনাক্ত করে Migration Files তৈরি করার নির্দেশ।
কেন exist করে: Django-র মাইগ্রেশন সিস্টেমের অংশ হিসেবে, Model পরিবর্তনকে ডেটাবেস পরিবর্তনে রূপান্তরিত করার প্রক্রিয়ার প্রথম ধাপ।
Internal architecture: এই কমান্ডটি django.core.management.commands.makemigrations-এ সংজ্ঞায়িত। এটি Command ক্লাসের handle() মেথডে তার কাজ করে।

---

৯.২.৩ makemigrations-এর সাধারণ উদাহরণ

```bash
# 1. সব অ্যাপের জন্য মাইগ্রেশন তৈরি
python manage.py makemigrations

# 2. নির্দিষ্ট একটি অ্যাপের জন্য
python manage.py makemigrations blog

# 3. একাধিক অ্যাপের জন্য
python manage.py makemigrations blog accounts

# 4. নির্দিষ্ট নাম দিয়ে
python manage.py makemigrations blog --name add_slug_field

# 5. খালি মাইগ্রেশন তৈরি
python manage.py makemigrations blog --empty

# 6. শুধু চেক (কিছু তৈরি করবে না)
python manage.py makemigrations --check

# 7. ড্রাই রান (কী হবে তা দেখাবে)
python manage.py makemigrations --dry-run

# 8. ভারবোস আউটপুট
python manage.py makemigrations --verbosity 3

# 9. নির্দিষ্ট মাইগ্রেশন নাম দিয়ে
python manage.py makemigrations blog --name add_is_published

# 10. নো-ইনপুট (স্বয়ংক্রিয়ভাবে হ্যাঁ)
python manage.py makemigrations --noinput
```

---

৯.৩ makemigrations-এর সকল অপশন ও ফ্ল্যাগের বিস্তারিত ব্যাখ্যা

৯.৩.১ app_label অপশন

ব্যাখ্যা:
app_label হলো সেই অ্যাপের নাম যার জন্য আপনি মাইগ্রেশন তৈরি করতে চান। যদি আপনি কোনো অ্যাপের নাম না দেন, তাহলে Django সব ইনস্টল করা অ্যাপের জন্য মাইগ্রেশন তৈরি করে।

উদাহরণ:

```bash
# শুধু blog অ্যাপের জন্য
python manage.py makemigrations blog

# একাধিক অ্যাপের জন্য
python manage.py makemigrations blog accounts

# সব অ্যাপের জন্য
python manage.py makemigrations
```

কখন ব্যবহার করবেন:

· যখন আপনি জানেন কোনো নির্দিষ্ট অ্যাপে পরিবর্তন করেছেন
· যখন আপনি দ্রুত শুধু একটি অ্যাপের মাইগ্রেশন তৈরি করতে চান
· যখন আপনি সব অ্যাপের মাইগ্রেশন একসাথে তৈরি করতে চান (ডিফল্ট)

---

৯.৩.২ --name অপশন

সম্পূর্ণ নাম: --name MIGRATION_NAME

ব্যাখ্যা:
এই অপশনটি ব্যবহার করে আপনি মাইগ্রেশন ফাইলের নাম কাস্টমাইজ করতে পারেন। ডিফল্টভাবে Django 0002_auto_YYYYMMDD_HHMM ফরম্যাটে নাম তৈরি করে, কিন্তু --name ব্যবহার করে আপনি অর্থপূর্ণ নাম দিতে পারেন।

উদাহরণ:

```bash
python manage.py makemigrations blog --name add_slug_field
# Output: blog/migrations/0002_add_slug_field.py

python manage.py makemigrations blog --name alter_title_max_length
# Output: blog/migrations/0002_alter_title_max_length.py

python manage.py makemigrations blog --name populate_initial_data
# Output: blog/migrations/0002_populate_initial_data.py
```

কেন ব্যবহার করবেন:

· মাইগ্রেশন ফাইলগুলো সহজে চিহ্নিত করতে
· টিমের অন্য সদস্যরা বুঝতে পারে কোন মাইগ্রেশন কী কাজ করে
· মাইগ্রেশন হিস্ট্রি পরিষ্কার রাখতে

সতর্কতা:

· নামটি Python ফাইলের নামের জন্য বৈধ হতে হবে (শুধু অক্ষর, সংখ্যা, আন্ডারস্কোর)
· নামটি খুব ছোট বা খুব বড় না করার চেষ্টা করুন
· একই অ্যাপের মধ্যে ডুপ্লিকেট নাম ব্যবহার করবেন না

---

৯.৩.৩ --empty অপশন

সম্পূর্ণ নাম: --empty

ব্যাখ্যা:
এই অপশনটি একটি খালি মাইগ্রেশন ফাইল তৈরি করে। অর্থাৎ, ফাইলটি তৈরি হবে কিন্তু কোনো অপারেশন থাকবে না (বা আপনি পরে নিজে অপারেশন যোগ করবেন)। এটি সাধারণত Data Migration-এর জন্য ব্যবহার করা হয়, যখন আপনি RunPython বা RunSQL অপারেশন যোগ করতে চান।

উদাহরণ:

```bash
python manage.py makemigrations blog --empty
# Output: blog/migrations/0002_auto_20260307_1234.py

python manage.py makemigrations blog --empty --name populate_categories
# Output: blog/migrations/0002_populate_categories.py
```

ফলে তৈরি ফাইল:

```python
# blog/migrations/0002_populate_categories.py
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0001_initial'),
    ]
    
    operations = [
        # এখানে আপনি নিজে অপারেশন যোগ করবেন
    ]
```

কখন ব্যবহার করবেন:

· Data Migration করতে চাইলে
· Custom SQL চালাতে চাইলে
· জটিল ডেটা ট্রান্সফর্মেশন করতে চাইলে
· পূর্ববর্তী মাইগ্রেশন সংশোধন করতে চাইলে

---

৯.৩.৪ --check অপশন

সম্পূর্ণ নাম: --check

ব্যাখ্যা:
এই অপশনটি চেক করে যে Model-এ কোনো পরিবর্তন আছে কিনা যা মাইগ্রেশন তৈরি করা দরকার। যদি পরিবর্তন থাকে, তাহলে এটি একটি নন-জিরো এক্সিট কোড (exit code) রিটার্ন করে (সাধারণত 1)। যদি কোনো পরিবর্তন না থাকে, তাহলে এটি জিরো এক্সিট কোড রিটার্ন করে (0)। এটি CI/CD পাইপলাইনে খুবই উপযোগী, যেখানে আপনি স্বয়ংক্রিয়ভাবে চেক করতে চান যে ডেভেলপাররা মাইগ্রেশন তৈরি করতে ভুলে গেছেন কিনা।

উদাহরণ:

```bash
# যদি পরিবর্তন থাকে
python manage.py makemigrations --check
# Output: SystemCheckError: Your models have changes that are not yet reflected in a migration.
# Exit code: 1

# যদি কোনো পরিবর্তন না থাকে
python manage.py makemigrations --check
# Output: (কোনো আউটপুট নেই অথবা "No changes detected")
# Exit code: 0
```

CI/CD পাইপলাইনে ব্যবহার:

```bash
# Git hook বা CI স্ক্রিপ্টে
python manage.py makemigrations --check || echo "Please run makemigrations"
```

কেন ব্যবহার করবেন:

· অটোমেটেড টেস্টিং-এ
· CI/CD পাইপলাইনে
· ডেভেলপারদের ভুল ধরতে

---

৯.৩.৫ --dry-run অপশন

সম্পূর্ণ নাম: --dry-run

ব্যাখ্যা:
এই অপশনটি দেখায় যে makemigrations চালালে কী কী মাইগ্রেশন তৈরি হবে, কিন্তু প্রকৃতপক্ষে কোনো ফাইল তৈরি করে না। এটি একটি "ড্রাই রান" বা "প্রিভিউ" মোড, যা আপনি চালানোর আগে দেখতে পারেন কী পরিবর্তন হবে।

উদাহরণ:

```bash
python manage.py makemigrations --dry-run
# Output: 
# Migrations for 'blog':
#   blog/migrations/0002_add_slug_field.py
#     - Add field slug to post
#     - Add field is_published to post

python manage.py makemigrations blog --dry-run --verbosity 3
# আরও বিস্তারিত আউটপুট দেখায়
```

কেন ব্যবহার করবেন:

· মাইগ্রেশন তৈরি করার আগে কী হবে তা দেখতে
· বড় পরিবর্তনের আগে পরিকল্পনা করতে
· টিমের সাথে আলোচনা করতে

---

৯.৩.৬ --verbosity অপশন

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
python manage.py makemigrations --verbosity 0

# সাধারণ আউটপুট (ডিফল্ট)
python manage.py makemigrations

# বিস্তারিত আউটপুট
python manage.py makemigrations --verbosity 2

# ডিবাগ আউটপুট
python manage.py makemigrations --verbosity 3
```

কখন ব্যবহার করবেন:

· স্ক্রিপ্টে চালানোর সময় --verbosity 0 ব্যবহার করুন
· সমস্যা ডিবাগ করতে --verbosity 3 ব্যবহার করুন
· সাধারণ ব্যবহারে --verbosity 1 (ডিফল্ট) যথেষ্ট

---

৯.৩.৭ --noinput / --no-input অপশন

সম্পূর্ণ নাম: --noinput অথবা --no-input

ব্যাখ্যা:
এই অপশনটি makemigrations-কে স্বয়ংক্রিয়ভাবে "হ্যাঁ" উত্তর দিতে বাধ্য করে। সাধারণত makemigrations কোনো ইনপুট চায় না (এটি migrate-এর মতো ইন্টারঅ্যাকটিভ নয়), কিন্তু কিছু ক্ষেত্রে (যেমন কনফ্লিক্ট থাকলে) এটি ইনপুট চাইতে পারে। --noinput ব্যবহার করলে এটি ডিফল্ট উত্তর নির্বাচন করে।

উদাহরণ:

```bash
python manage.py makemigrations --noinput
```

কখন ব্যবহার করবেন:

· অটোমেটেড স্ক্রিপ্টে
· CI/CD পাইপলাইনে
· যখন আপনি নিশ্চিত যে কোনো ইনপুটের প্রয়োজন নেই

---

৯.৩.৮ --merge অপশন

সম্পূর্ণ নাম: --merge

ব্যাখ্যা:
যখন দুইজন ডেভেলপার একই অ্যাপে আলাদা মাইগ্রেশন তৈরি করে এবং তাদের মাইগ্রেশন ফাইলগুলোর মধ্যে কনফ্লিক্ট হয়, তখন --merge ব্যবহার করে সেই কনফ্লিক্ট সমাধান করা যায়। এটি একটি নতুন মাইগ্রেশন ফাইল তৈরি করে যা উভয় মাইগ্রেশনকে একত্রিত করে।

উদাহরণ:

```bash
# কনফ্লিক্ট থাকলে
python manage.py makemigrations --merge
```

কখন ব্যবহার করবেন:

· টিমে কাজ করার সময়
· যখন দুইজন ডেভেলপার একই অ্যাপে আলাদা মাইগ্রেশন তৈরি করে
· মাইগ্রেশন কনফ্লিক্ট সমাধান করতে

---

৯.৩.৯ --exit অপশন

সম্পূর্ণ নাম: --exit

ব্যাখ্যা:
এই অপশনটি ব্যবহার করলে, যদি কোনো মাইগ্রেশন তৈরি করতে হয়, তাহলে একটি নন-জিরো এক্সিট কোড রিটার্ন করে। এটি --check-এর মতো কিন্তু ভিন্ন: --check সব সময় চেক করে, কিন্তু --exit শুধু তখনই ত্রুটি দেয় যখন মাইগ্রেশন তৈরি হয়।

উদাহরণ:

```bash
python manage.py makemigrations --exit
```

কখন ব্যবহার করবেন:

· CI/CD পাইপলাইনে
· যখন আপনি নিশ্চিত করতে চান যে কোনো মাইগ্রেশন পেন্ডিং নেই

---

৯.৩.১০ --settings অপশন

সম্পূর্ণ নাম: --settings SETTINGS_MODULE

ব্যাখ্যা:
এই অপশনটি ব্যবহার করে আপনি ডিফল্ট সেটিংস মডিউল ওভাররাইড করতে পারেন। এটি তখন উপযোগী যখন আপনার একাধিক সেটিংস ফাইল থাকে (যেমন ডেভেলপমেন্ট, প্রোডাকশন)।

উদাহরণ:

```bash
python manage.py makemigrations --settings=myproject.settings.production
```

---

৯.৩.১১ --pythonpath অপশন

সম্পূর্ণ নাম: --pythonpath PYTHONPATH

ব্যাখ্যা:
এই অপশনটি ব্যবহার করে আপনি Python পাথ ওভাররাইড করতে পারেন। এটি তখন উপযোগী যখন আপনার প্রজেক্ট ডিরেক্টরি ডিফল্ট পাথে থাকে না।

উদাহরণ:

```bash
python manage.py makemigrations --pythonpath=/path/to/project
```

---

৯.৩.১২ --traceback অপশন

সম্পূর্ণ নাম: --traceback

ব্যাখ্যা:
এই অপশনটি ব্যবহার করলে, কোনো ত্রুটি ঘটলে সম্পূর্ণ স্ট্যাক ট্রেস দেখায়। ডিফল্টভাবে Django শুধু ত্রুটির বার্তা দেখায়।

উদাহরণ:

```bash
python manage.py makemigrations --traceback
```

কখন ব্যবহার করবেন:

· ডিবাগিং-এর সময়
· জটিল ত্রুটি সমাধানে

---

৯.৪ makemigrations কীভাবে Model-এর পরিবর্তন শনাক্ত করে

৯.৪.১ পরিবর্তন শনাক্তকরণ প্রক্রিয়া

makemigrations নিচের ধাপগুলো অনুসরণ করে পরিবর্তন শনাক্ত করে:

১. বর্তমান মডেল স্টেট লোড করে – এটি সব অ্যাপের models.py ফাইল পড়ে এবং একটি সম্পূর্ণ মডেল স্টেট তৈরি করে।

২. পূর্ববর্তী মাইগ্রেশন স্টেট লোড করে – এটি migrations/ ডিরেক্টরি থেকে সব মাইগ্রেশন ফাইল পড়ে এবং শেষ মাইগ্রেশনের স্টেট তৈরি করে।

৩. পার্থক্য বের করে – MigrationAutodetector ক্লাস দুটি স্টেটের তুলনা করে এবং পরিবর্তনগুলোর একটি তালিকা তৈরি করে।

৪. পরিবর্তনগুলোর ক্রম নির্ধারণ করে – পরিবর্তনগুলোর মধ্যে নির্ভরতা বিশ্লেষণ করে সঠিক ক্রম নির্ধারণ করে।

৫. Migration File তৈরি করে – MigrationWriter ক্লাস ব্যবহার করে Python ফাইল তৈরি করে।

---

৯.৪.২ পরিবর্তনের ধরণসমূহ

makemigrations নিচের ধরণের পরিবর্তনগুলো শনাক্ত করতে পারে:

পরিবর্তনের ধরণ বর্ণনা উদাহরণ
CreateModel নতুন মডেল যোগ করা class Post(models.Model):
DeleteModel মডেল মুছে ফেলা মডেল ডিলিট করা
AddField নতুন ফিল্ড যোগ করা slug = models.SlugField()
RemoveField ফিল্ড মুছে ফেলা ফিল্ড ডিলিট করা
AlterField ফিল্ড পরিবর্তন করা max_length পরিবর্তন
RenameField ফিল্ডের নাম পরিবর্তন content থেকে body
RenameModel মডেলের নাম পরিবর্তন Post থেকে Article
AlterUniqueTogether unique_together পরিবর্তন Meta-তে পরিবর্তন
AlterIndexTogether index_together পরিবর্তন Meta-তে পরিবর্তন
AlterOrderWithRespectTo order_with_respect_to পরিবর্তন Meta-তে পরিবর্তন
AlterModelOptions Meta অপশন পরিবর্তন ordering পরিবর্তন
AlterModelManagers ম্যানেজার পরিবর্তন objects পরিবর্তন
AddConstraint নতুন কনস্ট্রেইন্ট যোগ UniqueConstraint
RemoveConstraint কনস্ট্রেইন্ট মুছে ফেলা কনস্ট্রেইন্ট ডিলিট

---

৯.৪.৩ পরিবর্তন শনাক্তকরণের উদাহরণ

Scenario 1: নতুন ফিল্ড যোগ করা

```python
# models.py (আগে)
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()

# models.py (পরে)
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    slug = models.SlugField(unique=True)  # নতুন ফিল্ড
```

```bash
python manage.py makemigrations blog
```

শনাক্তকরণ প্রক্রিয়া:

1. বর্তমান স্টেটে slug ফিল্ড আছে
2. পূর্ববর্তী স্টেটে slug ফিল্ড নেই
3. পার্থক্য: AddField অপারেশন
4. Migration File তৈরি: 0002_add_slug_field.py

---

Scenario 2: ফিল্ড পরিবর্তন করা

```python
# models.py (আগে)
class Post(models.Model):
    title = models.CharField(max_length=200)

# models.py (পরে)
class Post(models.Model):
    title = models.CharField(max_length=300)  # max_length পরিবর্তন
```

```bash
python manage.py makemigrations blog
```

শনাক্তকরণ প্রক্রিয়া:

1. বর্তমান স্টেটে max_length=300
2. পূর্ববর্তী স্টেটে max_length=200
3. পার্থক্য: AlterField অপারেশন
4. Migration File তৈরি: 0002_alter_title_max_length.py

---

Scenario 3: মডেল মুছে ফেলা

```python
# models.py (আগে)
class Post(models.Model):
    title = models.CharField(max_length=200)

class Comment(models.Model):
    text = models.TextField()

# models.py (পরে)
class Post(models.Model):
    title = models.CharField(max_length=200)
    # Comment মডেল মুছে ফেলা হয়েছে
```

```bash
python manage.py makemigrations blog
```

শনাক্তকরণ প্রক্রিয়া:

1. বর্তমান স্টেটে Comment নেই
2. পূর্ববর্তী স্টেটে Comment আছে
3. পার্থক্য: DeleteModel অপারেশন
4. Migration File তৈরি: 0002_delete_comment.py

---

৯.৫ makemigrations-এর ইন্টার্নাল ওয়ার্কফ্লো

৯.৫.১ সম্পূর্ণ ওয়ার্কফ্লো ডায়াগ্রাম

```
1. কমান্ড ইনপুট
   ↓
2. সেটিংস লোড
   ↓
3. অ্যাপ লোড
   ↓
4. বর্তমান স্টেট তৈরি (models.py থেকে)
   ↓
5. পূর্ববর্তী স্টেট লোড (migrations/ থেকে)
   ↓
6. পরিবর্তন শনাক্ত (MigrationAutodetector)
   ↓
7. পরিবর্তনের ক্রম নির্ধারণ
   ↓
8. Migration File তৈরি (MigrationWriter)
   ↓
9. ফাইল সংরক্ষণ (migrations/ ডিরেক্টরি)
   ↓
10. আউটপুট দেখানো
```

৯.৫.২ ধাপে-ধাপে বিস্তারিত ব্যাখ্যা

Step 1: কমান্ড ইনপুট

```bash
python manage.py makemigrations blog --name add_slug
```

· sys.argv থেকে আর্গুমেন্টগুলো পড়া হয়
· argparse ব্যবহার করে প্যারামিটার পার্স করা হয়

Step 2: সেটিংস লোড

· django.setup() কল করা হয়
· settings.py ফাইল থেকে সব কনফিগারেশন লোড হয়
· INSTALLED_APPS থেকে অ্যাপগুলোর তালিকা পাওয়া যায়

Step 3: অ্যাপ লোড

· প্রতিটি অ্যাপের models.py লোড করা হয়
· AppConfig ক্লাস থেকে অ্যাপের মেটাডেটা সংগ্রহ করা হয়

Step 4: বর্তমান স্টেট তৈরি

```python
# django.db.migrations.state.ProjectState
current_state = ProjectState()
for app in apps:
    for model in app.get_models():
        current_state.add_model(model)
```

Step 5: পূর্ববর্তী স্টেট লোড

```python
# django.db.migrations.loader.MigrationLoader
loader = MigrationLoader(connection)
previous_state = loader.project_state()
```

Step 6: পরিবর্তন শনাক্ত

```python
# django.db.migrations.autodetector.MigrationAutodetector
autodetector = MigrationAutodetector(previous_state, current_state)
changes = autodetector.changes(graph=loader.graph)
```

Step 7: পরিবর্তনের ক্রম নির্ধারণ

· dependencies বিশ্লেষণ করে সঠিক ক্রম নির্ধারণ করা হয়
· কোনো সাইকেল থাকলে ত্রুটি দেওয়া হয়

Step 8: Migration File তৈরি

```python
# django.db.migrations.writer.MigrationWriter
for (app_label, migration_name), operations in changes.items():
    writer = MigrationWriter(migration)
    with open(filename, 'w') as f:
        f.write(writer.as_string())
```

Step 9: ফাইল সংরক্ষণ

· migrations/ ডিরেক্টরিতে .py ফাইল তৈরি করা হয়
· যদি --name দেওয়া থাকে, সেই নামে ফাইল তৈরি হয়
· অন্যথায় 0002_auto_YYYYMMDD_HHMM.py ফরম্যাটে

Step 10: আউটপুট দেখানো

```
Migrations for 'blog':
  blog/migrations/0002_add_slug.py
    - Add field slug to post
```

---

৯.৫.৩ MigrationAutodetector-এর গভীর বিশ্লেষণ

MigrationAutodetector হলো সেই ক্লাস যা আসলে পরিবর্তনগুলো শনাক্ত করে। এটি নিচের মেথডগুলো ব্যবহার করে:

changes() মেথড:

· পূর্ববর্তী ও বর্তমান স্টেটের তুলনা করে
· সব পরিবর্তনের তালিকা তৈরি করে
· নির্ভরতা বিশ্লেষণ করে

generate_added_models():

· নতুন মডেল শনাক্ত করে
· CreateModel অপারেশন তৈরি করে

generate_deleted_models():

· মুছে ফেলা মডেল শনাক্ত করে
· DeleteModel অপারেশন তৈরি করে

generate_added_fields():

· নতুন ফিল্ড শনাক্ত করে
· AddField অপারেশন তৈরি করে

generate_removed_fields():

· মুছে ফেলা ফিল্ড শনাক্ত করে
· RemoveField অপারেশন তৈরি করে

generate_altered_fields():

· পরিবর্তিত ফিল্ড শনাক্ত করে
· AlterField অপারেশন তৈরি করে

generate_renamed_fields():

· নাম পরিবর্তিত ফিল্ড শনাক্ত করে
· RenameField অপারেশন তৈরি করে

generate_renamed_models():

· নাম পরিবর্তিত মডেল শনাক্ত করে
· RenameModel অপারেশন তৈরি করে

---

৯.৫.৪ MigrationWriter-এর গভীর বিশ্লেষণ

MigrationWriter হলো সেই ক্লাস যা Migration File লেখে। এটি নিচের কাজগুলো করে:

as_string() মেথড:

· Migration ক্লাসের Python কোড জেনারেট করে
· import স্টেটমেন্ট যোগ করে
· dependencies, operations ইত্যাদি সিরিয়ালাইজ করে
· ফাইলের সম্পূর্ণ কন্টেন্ট রিটার্ন করে

সিরিয়ালাইজেশন প্রক্রিয়া:

```python
# django.db.migrations.serializer
def serialize(value):
    if isinstance(value, models.Field):
        return 'models.%s(%s)' % (value.__class__.__name__, ...)
    elif isinstance(value, str):
        return "'%s'" % value
    # অন্যান্য টাইপ...
```

---

৯.৬ makemigrations-এর সাধারণ আউটপুট বিশ্লেষণ

৯.৬.১ সফল আউটপুট

```bash
$ python manage.py makemigrations blog

Migrations for 'blog':
  blog/migrations/0002_add_slug_field.py:
    - Add field slug to post
    - Add field is_published to post
```

আউটপুটের ব্যাখ্যা:

· Migrations for 'blog' – কোন অ্যাপের জন্য মাইগ্রেশন তৈরি হয়েছে
· blog/migrations/0002_add_slug_field.py – ফাইলের পাথ ও নাম
· - Add field slug to post – কী পরিবর্তন করা হয়েছে

---

৯.৬.২ কোনো পরিবর্তন না থাকলে

```bash
$ python manage.py makemigrations blog

No changes detected in app 'blog'
```

আউটপুটের ব্যাখ্যা:

· No changes detected – কোনো পরিবর্তন পাওয়া যায়নি
· অর্থাৎ models.py-তে কোনো পরিবর্তন নেই যা মাইগ্রেশন তৈরি করা দরকার

---

৯.৬.৩ একাধিক অ্যাপে পরিবর্তন

```bash
$ python manage.py makemigrations

Migrations for 'blog':
  blog/migrations/0002_add_slug_field.py:
    - Add field slug to post

Migrations for 'accounts':
  accounts/migrations/0002_add_profile.py:
    - Create model Profile
    - Add field user to profile
```

আউটপুটের ব্যাখ্যা:

· একাধিক অ্যাপের জন্য মাইগ্রেশন তৈরি হয়েছে
· প্রতিটি অ্যাপের জন্য আলাদা সেকশন

---

৯.৬.৪ কনফ্লিক্ট থাকলে

```bash
$ python manage.py makemigrations blog

Conflicting migrations detected; to resolve them, run:
  python manage.py makemigrations --merge
```

আউটপুটের ব্যাখ্যা:

· মাইগ্রেশন কনফ্লিক্ট শনাক্ত হয়েছে
· সমাধানের জন্য --merge ব্যবহার করতে হবে

---

৯.৬.৫ --dry-run আউটপুট

```bash
$ python manage.py makemigrations blog --dry-run

Would create migrations for 'blog':
  blog/migrations/0002_add_slug_field.py:
    - Add field slug to post
```

আউটপুটের ব্যাখ্যা:

· Would create – কী তৈরি হবে তা দেখানো হয়েছে
· প্রকৃত ফাইল তৈরি হয়নি

---

৯.৭ makemigrations-এর সাথে বিভিন্ন অপশনের ব্যবহারিক উদাহরণ

৯.৭.১ অর্থপূর্ণ নাম দেওয়া

```bash
# খারাপ নাম (ডিফল্ট)
python manage.py makemigrations blog
# Output: 0002_auto_20260307_1234.py

# ভালো নাম
python manage.py makemigrations blog --name add_slug_field
# Output: 0002_add_slug_field.py

# আরও ভালো নাম
python manage.py makemigrations blog --name add_slug_and_is_published
# Output: 0002_add_slug_and_is_published.py
```

---

৯.৭.২ Data Migration তৈরি

```bash
# খালি মাইগ্রেশন তৈরি
python manage.py makemigrations blog --empty --name populate_categories

# ফাইল এডিট করে RunPython যোগ করুন
# তারপর মাইগ্রেশন চালান
python manage.py migrate blog
```

---

৯.৭.৩ CI/CD পাইপলাইনে ব্যবহার

```bash
# .gitlab-ci.yml অথবা .github/workflows
- name: Check migrations
  run: |
    python manage.py makemigrations --check
    if [ $? -ne 0 ]; then
      echo "Please run makemigrations and commit the migration files"
      exit 1
    fi
```

---

৯.৭.৪ ডিবাগিং-এর সময়

```bash
# বিস্তারিত আউটপুট
python manage.py makemigrations --verbosity 3

# স্ট্যাক ট্রেস সহ
python manage.py makemigrations --traceback
```

---

৯.৮ makemigrations-এর সাধারণ ভুল ও সমাধান

ভুল কারণ সমাধান
No changes detected models.py-তে কোনো পরিবর্তন নেই নিশ্চিত করুন যে আপনি models.py পরিবর্তন করেছেন
ModuleNotFoundError কোনো মডেল ইম্পোর্ট করা যায়নি ইম্পোর্ট পাথ চেক করুন
App 'blog' not found অ্যাপটি INSTALLED_APPS-এ নেই settings.py চেক করুন
Conflicting migrations একাধিক ডেভেলপারের মাইগ্রেশন --merge ব্যবহার করুন
Migration file already exists নাম ডুপ্লিকেট আলাদা নাম ব্যবহার করুন
Django version mismatch Django ভার্সন পুরনো Django আপডেট করুন

---

৯.৮.১ No changes detected সমাধান

```bash
# 1. নিশ্চিত করুন models.py পরিবর্তন করেছেন
# 2. অ্যাপের নাম সঠিক কিনা দেখুন
python manage.py makemigrations blog

# 3. সব অ্যাপের জন্য চেষ্টা করুন
python manage.py makemigrations

# 4. মাইগ্রেশন ফাইল ডিলিট করে আবার চেষ্টা করুন (শুধু ডেভেলপমেন্টে)
rm -rf blog/migrations/0*.py
python manage.py makemigrations blog
```

---

৯.৮.২ Conflicting migrations সমাধান

```bash
# 1. মাইগ্রেশন মর্জ করুন
python manage.py makemigrations --merge

# 2. অথবা একটি মাইগ্রেশন ডিলিট করুন (শুধু ডেভেলপমেন্টে)
rm blog/migrations/0002_*.py
python manage.py makemigrations blog
```

---

৯.৮.৩ ModuleNotFoundError সমাধান

```bash
# 1. ইম্পোর্ট পাথ চেক করুন
# 2. __init__.py ফাইল আছে কিনা দেখুন
# 3. PYTHONPATH সঠিক কিনা দেখুন
echo $PYTHONPATH
```

---

৯.৯ makemigrations-এর পেশাদার টিপস

১. নিয়মিত makemigrations চালান – প্রতিটি Model পরিবর্তনের পর makemigrations চালান, যাতে মাইগ্রেশন ফাইল সব সময় আপডেট থাকে।

২. অর্থপূর্ণ নাম ব্যবহার করুন – --name ব্যবহার করে মাইগ্রেশন ফাইলের নাম অর্থপূর্ণ রাখুন।

```bash
python manage.py makemigrations blog --name add_is_published
```

৩. --check ব্যবহার করুন – CI/CD পাইপলাইনে --check ব্যবহার করে নিশ্চিত করুন যে সব মাইগ্রেশন তৈরি হয়েছে।

```bash
python manage.py makemigrations --check
```

৪. --dry-run ব্যবহার করুন – বড় পরিবর্তনের আগে --dry-run ব্যবহার করে দেখুন কী হবে।

```bash
python manage.py makemigrations --dry-run
```

৫. মাইগ্রেশন ফাইল কমিট করুন – মাইগ্রেশন ফাইলগুলো Git-এ কমিট করুন, যাতে টিমের সবাই সেগুলো পায়।

```bash
git add blog/migrations/
git commit -m "Add slug field to Post model"
```

৬. ভার্বোসিটি কন্ট্রোল করুন – ডিবাগিং-এর সময় --verbosity 3 ব্যবহার করুন, অন্যথায় ডিফল্ট রাখুন।

```bash
python manage.py makemigrations --verbosity 3
```

৭. --empty ব্যবহার করে Data Migration তৈরি করুন – ডেটা মাইগ্রেশনের জন্য --empty ব্যবহার করে খালি মাইগ্রেশন তৈরি করুন এবং তাতে RunPython যোগ করুন।

```bash
python manage.py makemigrations blog --empty --name populate_data
```

---

৯.১০ Skillion প্রজেক্টে makemigrations-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS) যেখানে আমরা নিয়মিত Model পরিবর্তন করি। এখানে makemigrations-এর ব্যবহার:

```bash
# 1. নতুন মডেল যোগ করার পর
python manage.py makemigrations courses --name add_category_model

# 2. নতুন ফিল্ড যোগ করার পর
python manage.py makemigrations courses --name add_rating_field

# 3. Data Migration তৈরি
python manage.py makemigrations courses --empty --name populate_categories

# 4. সব মাইগ্রেশন তৈরি
python manage.py makemigrations

# 5. CI/CD পাইপলাইনে চেক
python manage.py makemigrations --check
```

Skillion-এর মাইগ্রেশন ফাইলসমূহ:

```bash
# courses/migrations/
0001_initial.py          # প্রথম মাইগ্রেশন
0002_add_category_model.py    # Category মডেল যোগ
0003_add_rating_field.py      # Rating ফিল্ড যোগ
0004_populate_categories.py   # Data Migration
0005_add_enrollment_model.py  # Enrollment মডেল যোগ
```

Data Migration উদাহরণ:

```bash
# খালি মাইগ্রেশন তৈরি
python manage.py makemigrations courses --empty --name populate_categories
```

```python
# courses/migrations/0004_populate_categories.py
from django.db import migrations

def create_categories(apps, schema_editor):
    Category = apps.get_model('courses', 'Category')
    categories = ['Programming', 'Web Development', 'Data Science']
    for name in categories:
        Category.objects.create(name=name)

class Migration(migrations.Migration):
    dependencies = [
        ('courses', '0003_add_category_model'),
    ]
    
    operations = [
        migrations.RunPython(create_categories, reverse_code=migrations.RunPython.noop),
    ]
```

---

───────────

📝 সারাংশ (Summary)

· makemigrations হলো Django-র একটি কমান্ড যা Model পরিবর্তন শনাক্ত করে Migration Files তৈরি করে।
· এটি python manage.py makemigrations [app_label] [options] সিনট্যাক্সে চালানো হয়।
· --name অপশন ব্যবহার করে মাইগ্রেশন ফাইলের নাম কাস্টমাইজ করা যায়।
· --empty অপশন ব্যবহার করে খালি মাইগ্রেশন তৈরি করা যায় (Data Migration-এর জন্য)।
· --check অপশন CI/CD পাইপলাইনে ব্যবহার করা হয় মাইগ্রেশন তৈরি হয়েছে কিনা চেক করতে।
· --dry-run অপশন দেখায় কী মাইগ্রেশন তৈরি হবে, কিন্তু প্রকৃত ফাইল তৈরি করে না।
· --verbosity আউটপুটের বিস্তারিত স্তর নির্ধারণ করে (0-3)।
· --merge কনফ্লিক্টিং মাইগ্রেশন সমাধানে ব্যবহার করা হয়।
· MigrationAutodetector পরিবর্তন শনাক্ত করে এবং MigrationWriter ফাইল লেখে।
· makemigrations CreateModel, AddField, AlterField, RemoveField, RenameField, RenameModel ইত্যাদি অপারেশন শনাক্ত করতে পারে।
· নিয়মিত makemigrations চালানো এবং মাইগ্রেশন ফাইল কমিট করা উচিত।

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. makemigrations ভুলে যাওয়া – Model পরিবর্তন করার পর makemigrations চালানো ভুলে যাওয়া। সমাধান: প্রতিটি পরিবর্তনের পর makemigrations চালান।

২. অর্থহীন নাম ব্যবহার – ডিফল্ট নাম 0002_auto_... ব্যবহার করা। সমাধান: --name ব্যবহার করে অর্থপূর্ণ নাম দিন।

৩. --check না ব্যবহার করা – CI/CD পাইপলাইনে --check ব্যবহার না করা। সমাধান: --check ব্যবহার করে অটোমেটেড চেক করুন।

৪. --dry-run না ব্যবহার করা – বড় পরিবর্তনের আগে --dry-run ব্যবহার না করা। সমাধান: আগে দেখুন কী হবে, তারপর তৈরি করুন।

৫. মাইগ্রেশন ফাইল না কমিট করা – মাইগ্রেশন ফাইল Git-এ না যোগ করা। সমাধান: সব সময় মাইগ্রেশন ফাইল কমিট করুন।

৬. একাধিক অ্যাপে একসাথে পরিবর্তন – একসাথে অনেক অ্যাপে পরিবর্তন করে সব মাইগ্রেশন একসাথে তৈরি করা। সমাধান: অ্যাপ ভাগ করে আলাদাভাবে তৈরি করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. নিয়মিত মাইগ্রেশন চেক করুন:

```bash
python manage.py makemigrations --check
```

২. অর্থপূর্ণ নাম দিন:

```bash
python manage.py makemigrations blog --name add_slug_field
```

৩. Data Migration-এর জন্য --empty ব্যবহার করুন:

```bash
python manage.py makemigrations blog --empty --name populate_data
```

৪. বড় পরিবর্তনের আগে --dry-run ব্যবহার করুন:

```bash
python manage.py makemigrations --dry-run --verbosity 3
```

৫. মাইগ্রেশন ফাইল কমিট করতে ভুলবেন না:

```bash
git add */migrations/
git commit -m "Add new migrations"
```

৬. CI/CD পাইপলাইনে --check ব্যবহার করুন:

```yaml
- name: Check migrations
  run: python manage.py makemigrations --check
```

───────────

🏋️ ব্যায়াম (Exercises)

১. একটি নতুন অ্যাপ তৈরি করুন এবং একটি মডেল তৈরি করুন। তারপর makemigrations চালান এবং আউটপুট পর্যবেক্ষণ করুন।

```bash
python manage.py startapp testapp
# models.py-তে মডেল তৈরি করুন
python manage.py makemigrations testapp
```

২. মডেলে একটি নতুন ফিল্ড যোগ করুন এবং --name ব্যবহার করে মাইগ্রেশন তৈরি করুন।

```bash
python manage.py makemigrations testapp --name add_new_field
```

৩. --empty ব্যবহার করে একটি খালি মাইগ্রেশন তৈরি করুন এবং তাতে RunPython যোগ করুন।

```bash
python manage.py makemigrations testapp --empty --name populate_data
```

৪. --dry-run ব্যবহার করে দেখুন কী মাইগ্রেশন তৈরি হবে।

```bash
python manage.py makemigrations testapp --dry-run
```

৫. --check ব্যবহার করে চেক করুন কোনো মাইগ্রেশন পেন্ডিং আছে কিনা।

```bash
python manage.py makemigrations testapp --check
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

# Step 3: মাইগ্রেশন তৈরি
python manage.py makemigrations blog

# Step 4: নতুন ফিল্ড যোগ
# slug = models.SlugField(unique=True)

# Step 5: অর্থপূর্ণ নাম দিয়ে মাইগ্রেশন তৈরি
python manage.py makemigrations blog --name add_slug_field

# Step 6: Data Migration তৈরি
python manage.py makemigrations blog --empty --name populate_categories

# Step 7: সব মাইগ্রেশন দেখুন
ls blog/migrations/

# Step 8: --check ব্যবহার করুন
python manage.py makemigrations --check

# Step 9: মাইগ্রেশন প্রয়োগ করুন
python manage.py migrate
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: makemigrations এবং migrate-এর মধ্যে পার্থক্য কী?

উত্তর: makemigrations Model পরিবর্তন শনাক্ত করে Migration Files তৈরি করে, কিন্তু ডেটাবেসে কোনো পরিবর্তন করে না। migrate সেই Migration Files-কে ডেটাবেসে প্রয়োগ করে এবং স্কিমা পরিবর্তন করে।

---

প্রশ্ন ২: --name অপশন ব্যবহার করার সুবিধা কী?

উত্তর: --name ব্যবহার করে মাইগ্রেশন ফাইলের নাম কাস্টমাইজ করা যায়, যা ফাইলগুলো সহজে চিহ্নিত করতে সাহায্য করে। ডিফল্ট নাম (0002_auto_YYYYMMDD_HHMM) থেকে অর্থপূর্ণ নাম (0002_add_slug_field) ভালো।

---

প্রশ্ন ৩: --empty কখন ব্যবহার করবেন?

উত্তর: --empty ব্যবহার করা হয় Data Migration তৈরি করতে, যখন আপনি RunPython বা RunSQL অপারেশন যোগ করতে চান। এটি খালি মাইগ্রেশন তৈরি করে, যাতে আপনি নিজে অপারেশন যোগ করতে পারেন।

---

প্রশ্ন ৪: CI/CD পাইপলাইনে --check কীভাবে ব্যবহার করবেন?

উত্তর: CI/CD পাইপলাইনে --check ব্যবহার করে চেক করা যায় যে ডেভেলপাররা মাইগ্রেশন তৈরি করতে ভুলে গেছেন কিনা। যদি পরিবর্তন থাকে, তাহলে নন-জিরো এক্সিট কোড রিটার্ন করে এবং পাইপলাইন ব্যর্থ হয়।

```bash
python manage.py makemigrations --check || exit 1
```

---

প্রশ্ন ৫: --dry-run এবং --check-এর মধ্যে পার্থক্য কী?

উত্তর: --dry-run দেখায় কী মাইগ্রেশন তৈরি হবে, কিন্তু প্রকৃত ফাইল তৈরি করে না। --check চেক করে যে কোনো মাইগ্রেশন পেন্ডিং আছে কিনা এবং থাকলে ত্রুটি দেয় (নন-জিরো এক্সিট কোড)।

---

প্রশ্ন ৬: makemigrations কীভাবে পরিবর্তন শনাক্ত করে?

উত্তর: makemigrations দুটি স্টেটের তুলনা করে: বর্তমান মডেল স্টেট (models.py থেকে) এবং পূর্ববর্তী মাইগ্রেশন স্টেট (migrations/ থেকে)। MigrationAutodetector ক্লাস এই তুলনা করে এবং পরিবর্তনগুলোর তালিকা তৈরি করে।

---

প্রশ্ন ৭: কনফ্লিক্টিং মাইগ্রেশন কী এবং কীভাবে সমাধান করবেন?

উত্তর: কনফ্লিক্টিং মাইগ্রেশন হয় যখন দুইজন ডেভেলপার একই অ্যাপে আলাদা মাইগ্রেশন তৈরি করে। সমাধান: python manage.py makemigrations --merge ব্যবহার করে মাইগ্রেশন মর্জ করুন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই