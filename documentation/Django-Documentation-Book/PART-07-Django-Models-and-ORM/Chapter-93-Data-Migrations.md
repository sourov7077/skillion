━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯৩: Data Migrations
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা makemigrations ও migrate কমান্ড সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Data Migrations-এর অত্যন্ত গুরুত্বপূর্ণ ও শক্তিশালী বিষয়টি সম্পর্কে জানবো। Data Migrations হলো সেই বিশেষ ধরণের মাইগ্রেশন যা শুধু ডেটাবেস স্কিমা পরিবর্তন করে না, বরং ডেটাবেসের ডেটা নিজেও পরিবর্তন, স্থানান্তর বা রূপান্তরিত করে। এটি Django-র সবচেয়ে শক্তিশালী ফিচারগুলোর একটি, যা আপনাকে ডেটা হারানো ছাড়াই জটিল ডেটা ট্রান্সফর্মেশন করতে সাহায্য করে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Data Migration কী এবং কেন এটি অপরিহার্য
• Data Migration-এর প্রয়োজনীয়তা ও ব্যবহার ক্ষেত্র
• Data Migration তৈরি করার সম্পূর্ণ পদ্ধতি
• RunPython অপারেশনের বিস্তারিত ব্যাখ্যা
• RunPython-এর প্রতিটি প্যারামিটার, প্রতিটি লাইনের ব্যাখ্যা
• apps.get_model()-এর সঠিক ব্যবহার
• Forward ও Reverse Migration ফাংশন
• Data Migration-এর ইন্টার্নাল ওয়ার্কফ্লো
• Data Migration-এর সাধারণ ভুল ও সমাধান
• Skillion প্রজেক্টে Data Migration-এর ব্যবহারিক প্রয়োগ
• Data Migration-এর পেশাদার টিপস ও Best Practices

───────────

৯৩.১ Data Migration-এর পরিচয়

৯৩.১.১ Data Migration কী?

Data Migration হলো Django-র একটি বিশেষ ধরণের মাইগ্রেশন যা শুধু ডেটাবেস স্কিমা পরিবর্তন করে না, বরং ডেটাবেসের বিদ্যমান ডেটাকে পরিবর্তন, স্থানান্তর বা রূপান্তরিত করে। Schema Migration (যেমন AddField, AlterField) ডেটাবেসের কাঠামো পরিবর্তন করে, কিন্তু Data Migration ডেটার মান পরিবর্তন করে।

সহজ ভাষায়: Schema Migration বলে "একটি নতুন কলাম যোগ করো", আর Data Migration বলে "এই কলামের প্রতিটি রো-তে এই মান বসাও"।

৯৩.১.২ Data Migration-এর প্রয়োজনীয়তা

Data Migration-এর প্রয়োজন হয় যখন:

১. নতুন ফিল্ড যোগ করার সময় – নতুন ফিল্ড যোগ করলে পুরোনো রেকর্ডগুলোর জন্য ডিফল্ট মান সেট করতে হয়।

```python
# উদাহরণ: slug ফিল্ড যোগ করা
# প্রতিটি পোস্টের জন্য slug তৈরি করতে হবে
```

২. ফিল্ডের মান পরিবর্তন করার সময় – কোনো ফিল্ডের মান আপডেট করতে হয় (যেমন শিরোনাম ক্যাপিটালাইজ করা)।

```python
# উদাহরণ: সব শিরোনামকে টাইটেল কেসে রূপান্তর
```

৩. ডেটা স্থানান্তর করার সময় – এক ফিল্ড থেকে অন্য ফিল্ডে ডেটা স্থানান্তর করতে হয়।

```python
# উদাহরণ: full_name ফিল্ড থেকে first_name ও last_name তৈরি
```

৪. ডেটা ক্লিনিং করার সময় – ডেটা পরিষ্কার বা ফরম্যাট করতে হয়।

```python
# উদাহরণ: ফোন নম্বর ফরম্যাট করা
```

৫. ডিফল্ট ডেটা পপুলেট করার সময় – প্রাথমিক ডেটা (যেমন ক্যাটাগরি, রোল) তৈরি করতে হয়।

```python
# উদাহরণ: ডিফল্ট ক্যাটাগরি তৈরি
```

---

৯৩.১.৩ Schema Migration বনাম Data Migration

Schema Migration Data Migration
ডেটাবেস কাঠামো পরিবর্তন করে ডেটাবেসের ডেটা পরিবর্তন করে
CREATE, ALTER, DROP TABLE UPDATE, INSERT, DELETE ডেটা
অপারেশন: CreateModel, AddField অপারেশন: RunPython, RunSQL
Django অটো-জেনারেট করে ডেভেলপার নিজে লেখে
সাধারণত নিরাপদ ডেটা লোকসানের ঝুঁকি আছে
makemigrations দিয়ে তৈরি --empty দিয়ে খালি মাইগ্রেশন তৈরি

---

৯৩.২ Data Migration তৈরি করার সম্পূর্ণ পদ্ধতি

৯৩.২.১ ধাপ ১: খালি মাইগ্রেশন তৈরি করা

```bash
python manage.py makemigrations blog --empty --name populate_categories
```

আউটপুট:

```
Migrations for 'blog':
  blog/migrations/0002_populate_categories.py
```

তৈরি ফাইল:

```python
# blog/migrations/0002_populate_categories.py
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0001_initial'),
    ]
    
    operations = [
        # এখানে আমরা RunPython যোগ করব
    ]
```

───────────
Command-এর লাইন-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────────────

Command: python manage.py makemigrations blog --empty --name populate_categories
──────────────────────────────────────────────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
একটি খালি মাইগ্রেশন ফাইল তৈরি করা, যাতে আমরা Data Migration-এর জন্য RunPython অপারেশন যোগ করতে পারি।

⚙️ এই কমান্ড কী করে (What this command does):

1. blog অ্যাপের জন্য একটি নতুন মাইগ্রেশন ফাইল তৈরি করে
2. ফাইলটি খালি (কোনো অপারেশন নেই)
3. নাম দেয় populate_categories
4. migrations/ ডিরেক্টরিতে ফাইলটি সংরক্ষণ করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Data Migration-এর জন্য আলাদা ফাইল তৈরি করা সম্ভব হতো না; সব মাইগ্রেশন স্কিমা পরিবর্তনের জন্য হতো।

───────────
Line-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
───────────────────────────────────────────

Word 1: python – (ইতিমধ্যে ব্যাখ্যা করা হয়েছে)

Word 2: manage.py – (ইতিমধ্যে ব্যাখ্যা করা হয়েছে)

Word 3: makemigrations – (ইতিমধ্যে ব্যাখ্যা করা হয়েছে)

Word 4: blog – অ্যাপের নাম

Word 5: --empty – খালি মাইগ্রেশন তৈরি করার অপশন

Word 6: --name – মাইগ্রেশন ফাইলের নাম নির্ধারণের অপশন

Word 7: populate_categories – মাইগ্রেশন ফাইলের নাম

---

৯৩.২.২ ধাপ ২: RunPython ফাংশন লেখা

এখন আমরা মাইগ্রেশন ফাইলে RunPython অপারেশন যোগ করব:

```python
# blog/migrations/0002_populate_categories.py
from django.db import migrations

def create_categories(apps, schema_editor):
    """Forward migration: create default categories."""
    # apps.get_model() ব্যবহার করে মডেল পেতে হবে
    Category = apps.get_model('blog', 'Category')
    
    # ডিফল্ট ক্যাটাগরি তৈরি
    categories = [
        {'name': 'Python', 'slug': 'python'},
        {'name': 'Django', 'slug': 'django'},
        {'name': 'JavaScript', 'slug': 'javascript'},
        {'name': 'Web Development', 'slug': 'web-development'},
    ]
    
    for cat_data in categories:
        Category.objects.create(**cat_data)

def reverse_create_categories(apps, schema_editor):
    """Reverse migration: delete default categories."""
    Category = apps.get_model('blog', 'Category')
    Category.objects.filter(
        slug__in=['python', 'django', 'javascript', 'web-development']
    ).delete()

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0001_initial'),
    ]
    
    operations = [
        migrations.RunPython(
            create_categories,           # Forward function
            reverse_create_categories,   # Reverse function
        ),
    ]
```

───────────
Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

Line 1: from django.db import migrations
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
migrations মডিউল ইম্পোর্ট করার জন্য, যাতে আমরা migrations.RunPython ব্যবহার করতে পারি।

⚙️ এই লাইন কী করে (What this line does):

· django.db.migrations থেকে migrations অবজেক্ট ইম্পোর্ট করে
· RunPython ক্লাস ব্যবহারের সুযোগ দেয়

───────────
Line 3: def create_categories(apps, schema_editor):
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ফরওয়ার্ড মাইগ্রেশন ফাংশন ডিফাইন করা। এই ফাংশনটি মাইগ্রেশন ফরওয়ার্ড দিকে (apply) চালানোর সময় এক্সিকিউট হয়।

⚙️ এই লাইন কী করে (What this line does):

· create_categories নামের একটি ফাংশন ডিফাইন করে
· দুটি প্যারামিটার নেয়: apps এবং schema_editor
· এই ফাংশনে আমরা ডেটা তৈরি বা পরিবর্তনের কোড লিখি

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
মাইগ্রেশন চালানোর সময় কোনো ডেটা তৈরি হতো না; মাইগ্রেশনটি খালি থাকত।

───────────
Line 3-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
───────────────────────────────────────────

Word 1: def
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Define (সংজ্ঞায়িত করা)
উদ্দেশ্য: Python-এ একটি ফাংশন ডিফাইন করার কীওয়ার্ড।
Grammar: def function_name(parameters):
উদাহরণ: def my_function():

---

Word 2: create_categories
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ক্যাটাগরি তৈরি করো
উদ্দেশ্য: ফাংশনের নাম। এটি অর্থপূর্ণ হওয়া উচিত যাতে বোঝা যায় ফাংশনটি কী করে।
নামকরণ কনভেনশন: সাধারণত action_model ফরম্যাটে নাম দেওয়া হয় (যেমন create_categories, update_titles, populate_data)।

---

Word 3: (apps, schema_editor)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ফাংশনের প্যারামিটার
উদ্দেশ্য: Django থেকে ফাংশনে ডেটা পাস করার জন্য।

Parameter 1: apps
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: django.apps.registry.Apps অবজেক্ট
· Required: Yes
· Description: সব ইনস্টল করা অ্যাপের রেজিস্ট্রি। এটি দিয়ে আমরা মডেল অ্যাক্সেস করতে পারি।
· কেন ব্যবহার করবেন: মাইগ্রেশন চলাকালীন সরাসরি মডেল ইম্পোর্ট করলে সমস্যা হতে পারে, তাই apps.get_model() ব্যবহার করা নিরাপদ।
· উদাহরণ: Post = apps.get_model('blog', 'Post')

Parameter 2: schema_editor
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: django.db.backends.base.schema.BaseDatabaseSchemaEditor
· Required: Yes
· Description: ডেটাবেস স্কিমা এডিটর। এটি দিয়ে ডেটাবেস-নির্দিষ্ট SQL চালানো যায়।
· কেন ব্যবহার করবেন: জটিল SQL অপারেশনের জন্য।
· উদাহরণ: schema_editor.execute("ALTER TABLE ...")

---

Line 5: Category = apps.get_model('blog', 'Category')
─────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Category মডেলটি অ্যাক্সেস করার জন্য। মাইগ্রেশন চলাকালীন সরাসরি from blog.models import Category ব্যবহার করা ঠিক নয়, কারণ মাইগ্রেশন স্টেট বর্তমান মডেল স্টেটের সাথে মিল নাও থাকতে পারে।

⚙️ এই লাইন কী করে (What this line does):

· apps.get_model() মেথড কল করে
· blog অ্যাপের Category মডেল রিটার্ন করে
· এই মডেল ব্যবহার করে আমরা ডেটাবেস অপারেশন করতে পারি

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
আমরা Category মডেল ব্যবহার করতে পারতাম না; ডেটা তৈরি করা সম্ভব হতো না।

🧠 Django Internal Behaviour:
apps.get_model() মাইগ্রেশন স্টেট থেকে মডেল লোড করে। এটি নিশ্চিত করে যে আমরা সেই মডেল ব্যবহার করছি যা মাইগ্রেশন চলাকালীন স্টেটের সাথে সামঞ্জস্যপূর্ণ।

───────────
Line 5-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
───────────────────────────────────────────

Word 1: Category
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ক্যাটাগরি (মডেলের নাম)
উদ্দেশ্য: একটি ভেরিয়েবল যা Category মডেলকে রেফারেন্স করবে।

---

Word 2: =
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: অ্যাসাইনমেন্ট অপারেটর
উদ্দেশ্য: ডান পাশের মান বাম পাশের ভেরিয়েবলে অ্যাসাইন করতে।

---

Word 3: apps.get_model
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: apps থেকে মডেল পাওয়া
উদ্দেশ্য: নির্দিষ্ট অ্যাপ থেকে মডেল ক্লাস রিটার্ন করে।
Syntax: apps.get_model(app_label, model_name)
Parameters:

· app_label: অ্যাপের নাম (str)
· model_name: মডেলের নাম (str)
  Return Type: Model ক্লাস
  উদাহরণ: apps.get_model('blog', 'Post')

---

Word 4: ('blog', 'Category')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: অ্যাপের নাম ও মডেলের নাম
উদ্দেশ্য: কোন অ্যাপের কোন মডেল পেতে চাই তা নির্দেশ করে।
Format: (app_label, model_name)
app_label: INSTALLED_APPS-এ যেভাবে আছে
model_name: মডেল ক্লাসের নাম (string)

---

Line 7-11: categories = [ ... ]
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ডিফল্ট ক্যাটাগরি ডেটার একটি লিস্ট তৈরি করা, যা আমরা ডেটাবেসে ইনসার্ট করব।

⚙️ এই লাইন কী করে (What this line does):

· একটি লিস্ট তৈরি করে যাতে ডিকশনারি আছে
· প্রতিটি ডিকশনারিতে একটি ক্যাটাগরির নাম ও slug আছে
· এই ডেটা পরে ডেটাবেসে ইনসার্ট হবে

───────────
Line 13-14: for cat_data in categories: Category.objects.create(**cat_data)
────────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
প্রতিটি ক্যাটাগরি ডেটা ডেটাবেসে ইনসার্ট করা।

⚙️ এই লাইন কী করে (What this line does):

· categories লিস্ট লুপ করে
· প্রতিটি ডিকশনারি থেকে **cat_data ব্যবহার করে create() মেথড কল করে
· ডেটাবেসে নতুন ক্যাটাগরি তৈরি করে

───────────
Line 13-14-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: for
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: জন্য (লুপ কীওয়ার্ড)
উদ্দেশ্য: একটি লিস্ট বা ইটারেবল লুপ করার জন্য।

---

Word 2: cat_data
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ক্যাটাগরি ডেটা
উদ্দেশ্য: লুপের প্রতিটি ইটারেশনে বর্তমান ডিকশনারি।

---

Word 3: in categories
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: categories লিস্টে
উদ্দেশ্য: লুপটি কোন লিস্টের উপর চলবে তা নির্দেশ করে।

---

Word 4: Category.objects.create
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Category মডেলের objects ম্যানেজারের create মেথড
উদ্দেশ্য: ডেটাবেসে একটি নতুন রেকর্ড তৈরি করে।
Syntax: Model.objects.create(**kwargs)
Return Type: Model instance
উদাহরণ: Category.objects.create(name='Python', slug='python')

---

**Word 5: cat_data
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ডিকশনারি আনপ্যাকিং
উদ্দেশ্য: ডিকশনারির কী-ভ্যালু পেয়ারগুলোকে কীওয়ার্ড আর্গুমেন্ট হিসেবে পাস করে।
উদাহরণ: যদি cat_data = {'name': 'Python', 'slug': 'python'} হয়, তাহলে **cat_data মানে name='Python', slug='python'

---

Line 16: def reverse_create_categories(apps, schema_editor):
────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
রিভার্স মাইগ্রেশন ফাংশন ডিফাইন করা। এই ফাংশনটি রোলব্যাকের সময় চালানো হয়, যাতে আমরা ফরওয়ার্ড মাইগ্রেশনের পরিবর্তনগুলি পূর্বাবস্থায় ফিরিয়ে আনতে পারি।

⚙️ এই লাইন কী করে (What this line does):

· reverse_create_categories নামের একটি ফাংশন ডিফাইন করে
· এটি ফরওয়ার্ড ফাংশনের মতোই দুটি প্যারামিটার নেয়
· এই ফাংশনে আমরা ডেটা ডিলিট বা রোলব্যাকের কোড লিখি

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
রোলব্যাক করলে ডেটা থেকে যেত; ডেটাবেস অসমঞ্জস (inconsistent) হয়ে যেত।

---

Line 18: Category = apps.get_model('blog', 'Category')
─────────────────────────────────────────────────────────────

(ইতিমধ্যে ব্যাখ্যা করা হয়েছে)

---

Line 19-20: Category.objects.filter(slug__in=[...]).delete()
─────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ফরওয়ার্ড মাইগ্রেশনে তৈরি করা ক্যাটাগরিগুলো ডিলিট করা, যাতে রোলব্যাকের সময় ডেটাবেস পূর্বাবস্থায় ফিরে যায়।

⚙️ এই লাইন কী করে (What this line does):

· filter() ব্যবহার করে নির্দিষ্ট slug-যুক্ত ক্যাটাগরি খুঁজে বের করে
· delete() মেথড ব্যবহার করে সেগুলো ডিলিট করে

───────────
Line 19-20-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: Category.objects.filter
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Category মডেলের objects ম্যানেজারের filter মেথড
উদ্দেশ্য: শর্ত অনুযায়ী রেকর্ড খুঁজে বের করে।
Syntax: Model.objects.filter(**kwargs)
Return Type: QuerySet

---

Word 2: slug__in
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: slug ফিল্ডের মান যাদের তালিকার মধ্যে আছে
উদ্দেশ্য: ফিল্ড লুকআপ (field lookup) যা চেক করে যে slug মানটি প্রদত্ত তালিকায় আছে কিনা।
Syntax: field__in=[value1, value2, ...]
উদাহরণ: slug__in=['python', 'django']

---

Word 3: .delete()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ডিলিট মেথড
উদ্দেশ্য: QuerySet-এর সব রেকর্ড ডিলিট করে।
Return Type: (int, dict) – ডিলিট করা রেকর্ডের সংখ্যা

---

Line 24: class Migration(migrations.Migration):
─────────────────────────────────────────────────────

(ইতিমধ্যে ব্যাখ্যা করা হয়েছে)

---

Line 26: dependencies = [('blog', '0001_initial')]
─────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
এই মাইগ্রেশনটি 0001_initial মাইগ্রেশনের উপর নির্ভরশীল, কারণ Category মডেলটি 0001-এ তৈরি হয়েছে।

---

Line 29-33: operations = [ migrations.RunPython(...) ]
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Data Migration-এর জন্য RunPython অপারেশন যোগ করা।

⚙️ এই লাইন কী করে (What this line does):

· migrations.RunPython ক্লাসের একটি ইনস্ট্যান্স তৈরি করে
· ফরওয়ার্ড ফাংশন হিসেবে create_categories পাস করে
· রিভার্স ফাংশন হিসেবে reverse_create_categories পাস করে
· মাইগ্রেশন চালানোর সময় এই ফাংশনগুলো এক্সিকিউট হবে

───────────
Line 29-33-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────

Word 1: migrations.RunPython
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: RunPython অপারেশন
উদ্দেশ্য: মাইগ্রেশনের সময় Python কোড চালানোর জন্য।
Syntax: migrations.RunPython(forward_func, reverse_func)
Parameters:

· forward_func: ফরওয়ার্ড মাইগ্রেশনের ফাংশন
· reverse_func: রিভার্স মাইগ্রেশনের ফাংশন (ঐচ্ছিক)

---

Word 2: create_categories
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ফরওয়ার্ড ফাংশনের নাম
উদ্দেশ্য: মাইগ্রেশন ফরওয়ার্ড দিকে চালানোর সময় এই ফাংশন কল হবে।

---

Word 3: reverse_create_categories
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: রিভার্স ফাংশনের নাম
উদ্দেশ্য: মাইগ্রেশন রোলব্যাকের সময় এই ফাংশন কল হবে।

---

৯৩.৩ Data Migration-এর ইন্টার্নাল ওয়ার্কফ্লো

৯৩.৩.১ সম্পূর্ণ ওয়ার্কফ্লো ডায়াগ্রাম

```
1. makemigrations --empty দিয়ে খালি মাইগ্রেশন তৈরি
   ↓
2. মাইগ্রেশন ফাইলে RunPython অপারেশন যোগ
   ↓
3. makemigrations আবার চালানো (ঐচ্ছিক)
   ↓
4. migrate চালানো
   ↓
5. Django forward_func কল করে
   ↓
6. forward_func-এ ডেটা তৈরি/পরিবর্তন হয়
   ↓
7. django_migrations টেবিল আপডেট হয়
   ↓
8. (যদি রোলব্যাক) Django reverse_func কল করে
   ↓
9. reverse_func-এ ডেটা রোলব্যাক হয়
```

---

৯৩.৩.২ Data Migration Execution-এর ধাপে-ধাপে ব্যাখ্যা

Step 1: মাইগ্রেশন ফাইল লোড

```python
# django.db.migrations.loader.MigrationLoader
loader = MigrationLoader(connection)
migration = loader.get_migration('blog', '0002_populate_categories')
```

Step 2: RunPython অপারেশন শনাক্ত

```python
for operation in migration.operations:
    if isinstance(operation, migrations.RunPython):
        # RunPython অপারেশন পাওয়া গেছে
        forward_func = operation.code
        reverse_func = operation.reverse_code
```

Step 3: ফরওয়ার্ড ফাংশন কল

```python
# django.db.migrations.executor.MigrationExecutor
with connection.schema_editor() as schema_editor:
    # forward_func কল
    forward_func(apps, schema_editor)
```

Step 4: ডেটা পরিবর্তন

```python
# forward_func-এর ভিতরে
Category = apps.get_model('blog', 'Category')
Category.objects.create(name='Python', slug='python')
# ডেটাবেসে INSERT চালায়
```

Step 5: django_migrations আপডেট

```python
# django.db.migrations.recorder.MigrationRecorder
recorder.record_applied('blog', '0002_populate_categories')
# INSERT INTO django_migrations (app, name, applied) VALUES ('blog', '0002_populate_categories', NOW())
```

---

৯৩.৪ Data Migration-এর সাধারণ উদাহরণসমূহ

৯৩.৪.১ উদাহরণ ১: নতুন ফিল্ডের জন্য ডেটা তৈরি

Scenario: slug ফিল্ড যোগ করা হয়েছে, এখন প্রতিটি পোস্টের জন্য slug তৈরি করতে হবে।

```python
# blog/migrations/0003_populate_slug.py
from django.db import migrations
from django.utils.text import slugify

def populate_slug(apps, schema_editor):
    Post = apps.get_model('blog', 'Post')
    for post in Post.objects.all():
        post.slug = slugify(post.title)
        post.save()

def reverse_populate_slug(apps, schema_editor):
    # রিভার্সে কিছু করার দরকার নেই
    pass

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0002_add_slug_field'),
    ]
    
    operations = [
        migrations.RunPython(populate_slug, reverse_populate_slug),
    ]
```

───────────
Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

Line 1-2: ইম্পোর্ট

· migrations – RunPython ব্যবহারের জন্য
· slugify – slug তৈরি করার জন্য Django-র ইউটিলিটি ফাংশন

Line 4: def populate_slug(apps, schema_editor):

· ফরওয়ার্ড ফাংশন ডিফাইন

Line 5: Post = apps.get_model('blog', 'Post')

· Post মডেল অ্যাক্সেস

Line 6-8: for post in Post.objects.all(): post.slug = slugify(post.title); post.save()

· প্রতিটি পোস্টের জন্য slug তৈরি করে সেভ করে

Line 10: def reverse_populate_slug(apps, schema_editor):

· রিভার্স ফাংশন (কিছু করে না, কারণ slug ফিল্ড ড্রপ করলে ডেটা চলে যায়)

Line 17-19: operations = [migrations.RunPython(populate_slug, reverse_populate_slug)]

· RunPython অপারেশন যোগ

---

৯.৩.৪.২ উদাহরণ ২: এক ফিল্ড থেকে অন্য ফিল্ডে ডেটা স্থানান্তর

Scenario: full_name ফিল্ড থেকে first_name ও last_name তৈরি করা।

```python
# accounts/migrations/0004_populate_names.py
from django.db import migrations

def split_full_name(apps, schema_editor):
    UserProfile = apps.get_model('accounts', 'UserProfile')
    for profile in UserProfile.objects.all():
        if profile.full_name:
            parts = profile.full_name.split(' ', 1)
            profile.first_name = parts[0]
            profile.last_name = parts[1] if len(parts) > 1 else ''
            profile.save()

def reverse_split_full_name(apps, schema_editor):
    UserProfile = apps.get_model('accounts', 'UserProfile')
    for profile in UserProfile.objects.all():
        profile.full_name = f"{profile.first_name} {profile.last_name}".strip()
        profile.save()

class Migration(migrations.Migration):
    dependencies = [
        ('accounts', '0003_add_first_last_name'),
    ]
    
    operations = [
        migrations.RunPython(split_full_name, reverse_split_full_name),
    ]
```

---

৯.৩.৪.৩ উদাহরণ ৩: ডেটা ক্লিনিং

Scenario: ফোন নম্বর ফরম্যাট করা (যেমন +8801712345678 ফরম্যাটে রূপান্তর)।

```python
# accounts/migrations/0005_format_phone.py
from django.db import migrations
import re

def format_phone_numbers(apps, schema_editor):
    UserProfile = apps.get_model('accounts', 'UserProfile')
    for profile in UserProfile.objects.all():
        if profile.phone:
            # শুধু ডিজিট রাখি
            digits = re.sub(r'\D', '', profile.phone)
            # +880 যোগ করি
            if len(digits) == 11 and digits.startswith('01'):
                profile.phone = f"+880{digits[1:]}"
            elif len(digits) == 10:
                profile.phone = f"+880{digits}"
            profile.save()

def reverse_format_phone_numbers(apps, schema_editor):
    # রিভার্সে কিছু করার দরকার নেই
    pass

class Migration(migrations.Migration):
    dependencies = [
        ('accounts', '0004_add_phone_field'),
    ]
    
    operations = [
        migrations.RunPython(format_phone_numbers, reverse_format_phone_numbers),
    ]
```

---

৯.৩.৪.৪ উদাহরণ ৪: জটিল ডেটা ট্রান্সফর্মেশন

Scenario: JSON ফিল্ড থেকে ডেটা বের করে আলাদা ফিল্ডে রাখা।

```python
# blog/migrations/0006_extract_metadata.py
from django.db import migrations
import json

def extract_metadata(apps, schema_editor):
    Post = apps.get_model('blog', 'Post')
    for post in Post.objects.all():
        if post.metadata:
            try:
                data = json.loads(post.metadata)
                post.view_count = data.get('views', 0)
                post.like_count = data.get('likes', 0)
                post.save()
            except json.JSONDecodeError:
                pass

def reverse_extract_metadata(apps, schema_editor):
    # রিভার্সে ডেটা আবার JSON-এ প্যাক করতে পারি
    Post = apps.get_model('blog', 'Post')
    for post in Post.objects.all():
        data = {}
        if post.view_count:
            data['views'] = post.view_count
        if post.like_count:
            data['likes'] = post.like_count
        post.metadata = json.dumps(data)
        post.save()

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0005_add_view_like_counts'),
    ]
    
    operations = [
        migrations.RunPython(extract_metadata, reverse_extract_metadata),
    ]
```

---

৯.৩.৫ Data Migration-এ ব্যবহৃত গুরুত্বপূর্ণ মেথড ও ফাংশন

apps.get_model()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Purpose: নির্দিষ্ট অ্যাপ থেকে মডেল ক্লাস পাওয়া
· Syntax: apps.get_model(app_label, model_name)
· Parameters:
  · app_label: অ্যাপের নাম (str)
  · model_name: মডেলের নাম (str)
· Return Type: Model ক্লাস
· Example: Post = apps.get_model('blog', 'Post')

schema_editor.execute()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Purpose: Raw SQL চালানো
· Syntax: schema_editor.execute(sql, params=None)
· Parameters:
  · sql: SQL স্টেটমেন্ট (str)
  · params: প্যারামিটার (list/tuple, ঐচ্ছিক)
· Example: schema_editor.execute("UPDATE blog_post SET title = UPPER(title)")

Model.objects.create()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Purpose: নতুন রেকর্ড তৈরি করা
· Syntax: Model.objects.create(**kwargs)
· Return Type: Model instance
· Example: Category.objects.create(name='Python')

Model.objects.update()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Purpose: একাধিক রেকর্ড আপডেট করা
· Syntax: Model.objects.filter(**kwargs).update(**kwargs)
· Return Type: আপডেট করা রেকর্ডের সংখ্যা
· Example: Post.objects.filter(status='draft').update(status='published')

QuerySet.delete()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Purpose: রেকর্ড ডিলিট করা
· Syntax: QuerySet.delete()
· Return Type: (int, dict)
· Example: Category.objects.filter(name='old').delete()

---

৯.৩.৬ Data Migration-এর সেরা অনুশীলন (Best Practices)

১. সব সময় reverse_code দিন – রোলব্যাক সম্ভব করতে সব সময় রিভার্স ফাংশন দিন।

```python
migrations.RunPython(forward_func, reverse_func)
```

২. apps.get_model() ব্যবহার করুন – সরাসরি মডেল ইম্পোর্ট করবেন না।

```python
# ভালো
Post = apps.get_model('blog', 'Post')

# খারাপ
from blog.models import Post
```

৩. ব্যাচ প্রসেসিং ব্যবহার করুন – অনেক ডেটা থাকলে ব্যাচে প্রসেস করুন।

```python
batch_size = 1000
for i in range(0, total, batch_size):
    posts = Post.objects.all()[i:i+batch_size]
    for post in posts:
        # প্রসেসিং
```

৪. ট্রানজেকশন ব্যবহার করুন – ডেটা ইন্টিগ্রিটি রক্ষা করতে।

```python
from django.db import transaction

def forward_func(apps, schema_editor):
    with transaction.atomic():
        # সব অপারেশন
```

৫. ডেটা ব্যাকআপ নিন – Data Migration চালানোর আগে ডেটাবেস ব্যাকআপ নিন।

```bash
python manage.py dumpdata > backup.json
python manage.py migrate
```

৬. ড্রাই রান করুন – প্রথমে ড্রাই রান করে দেখুন কী হবে।

```bash
python manage.py migrate blog --plan
```

৭. লগিং যোগ করুন – ডিবাগিং-এর জন্য লগিং যোগ করুন।

```python
import logging
logger = logging.getLogger(__name__)

def forward_func(apps, schema_editor):
    logger.info("Starting data migration...")
    # ...
    logger.info("Data migration completed.")
```

---

৯.৩.৭ Data Migration-এর সাধারণ ভুল ও সমাধান

ভুল কারণ সমাধান
AppRegistryNotReady সরাসরি মডেল ইম্পোর্ট করা apps.get_model() ব্যবহার করুন
Migration does not exist মাইগ্রেশন ফাইল নেই makemigrations চালান
KeyError ডিকশনারিতে কী নেই get() মেথড ব্যবহার করুন
IntegrityError ডুপ্লিকেট ডেটা ইউনিক চেক করুন
TimeOut অনেক ডেটা ব্যাচ প্রসেসিং ব্যবহার করুন
No reverse_code রিভার্স ফাংশন নেই migrations.RunPython.noop ব্যবহার করুন

---

৯.৩.৮ Skillion প্রজেক্টে Data Migration-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Data Migration-এর ব্যবহার:

Scenario 1: ডিফল্ট ক্যাটাগরি তৈরি

```python
# courses/migrations/0002_populate_categories.py
from django.db import migrations

def create_categories(apps, schema_editor):
    Category = apps.get_model('courses', 'Category')
    categories = [
        {'name': 'Programming', 'slug': 'programming'},
        {'name': 'Web Development', 'slug': 'web-development'},
        {'name': 'Data Science', 'slug': 'data-science'},
        {'name': 'Design', 'slug': 'design'},
        {'name': 'Business', 'slug': 'business'},
    ]
    for cat in categories:
        Category.objects.create(**cat)

class Migration(migrations.Migration):
    dependencies = [
        ('courses', '0001_initial'),
    ]
    operations = [
        migrations.RunPython(create_categories, reverse_code=migrations.RunPython.noop),
    ]
```

Scenario 2: কোর্সের রেটিং আপডেট

```python
# courses/migrations/0005_update_ratings.py
from django.db import migrations

def update_course_ratings(apps, schema_editor):
    Course = apps.get_model('courses', 'Course')
    Enrollment = apps.get_model('courses', 'Enrollment')
    
    for course in Course.objects.all():
        enrollments = Enrollment.objects.filter(course=course, completed=True)
        if enrollments.exists():
            total_rating = sum(e.rating for e in enrollments if e.rating)
            course.rating = total_rating / enrollments.count()
            course.save()

class Migration(migrations.Migration):
    dependencies = [
        ('courses', '0004_add_enrollment_model'),
    ]
    operations = [
        migrations.RunPython(update_course_ratings, reverse_code=migrations.RunPython.noop),
    ]
```

Scenario 3: ইউজার প্রোফাইল তৈরি

```python
# accounts/migrations/0003_create_user_profiles.py
from django.db import migrations

def create_profiles(apps, schema_editor):
    User = apps.get_model('auth', 'User')
    UserProfile = apps.get_model('accounts', 'UserProfile')
    
    for user in User.objects.all():
        UserProfile.objects.get_or_create(user=user)

def reverse_create_profiles(apps, schema_editor):
    UserProfile = apps.get_model('accounts', 'UserProfile')
    UserProfile.objects.all().delete()

class Migration(migrations.Migration):
    dependencies = [
        ('accounts', '0002_add_user_profile'),
        ('auth', '0012_alter_user_first_name_max_length'),
    ]
    operations = [
        migrations.RunPython(create_profiles, reverse_create_profiles),
    ]
```

---

───────────

📝 সারাংশ (Summary)

· Data Migration ডেটাবেসের ডেটা পরিবর্তন, স্থানান্তর বা রূপান্তরিত করে।
· --empty ফ্ল্যাগ দিয়ে খালি মাইগ্রেশন তৈরি করা হয়।
· RunPython অপারেশন ব্যবহার করে Python কোড চালানো হয়।
· apps.get_model() ব্যবহার করে মাইগ্রেশন স্টেট থেকে মডেল অ্যাক্সেস করতে হয়।
· Forward ফাংশন মাইগ্রেশন প্রয়োগের সময় চলে।
· Reverse ফাংশন রোলব্যাকের সময় চলে (ঐচ্ছিক)।
· Data Migration ডেটা পপুলেশন, ডেটা ক্লিনিং, ডেটা ট্রান্সফর্মেশন-এর জন্য ব্যবহৃত হয়।
· সব সময় reverse_code দেওয়া উচিত।
· ব্যাচ প্রসেসিং বড় ডেটাসেটের জন্য ব্যবহার করা উচিত।
· Data Migration চালানোর আগে ব্যাকআপ নেওয়া উচিত।

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. সরাসরি মডেল ইম্পোর্ট করা – from blog.models import Post ব্যবহার করা। সমাধান: apps.get_model() ব্যবহার করুন।

২. reverse_code না দেওয়া – রোলব্যাক অসম্ভব হয়ে যায়। সমাধান: সব সময় reverse_code দিন।

৩. অনেক ডেটা একসাথে প্রসেস করা – মেমোরি আউট হতে পারে। সমাধান: ব্যাচ প্রসেসিং ব্যবহার করুন।

৪. ব্যাকআপ না নেওয়া – ডেটা হারানোর ঝুঁকি। সমাধান: সব সময় ব্যাকআপ নিন।

৫. ড্রাই রান না করা – অপ্রত্যাশিত ফলাফল হতে পারে। সমাধান: --plan ব্যবহার করুন।

৬. ট্রানজেকশন না ব্যবহার করা – ডেটা ইন্টিগ্রিটি হারাতে পারে। সমাধান: transaction.atomic() ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. সব সময় reverse_code দিন:

```python
migrations.RunPython(forward_func, reverse_func)
```

২. ব্যাচ প্রসেসিং ব্যবহার করুন:

```python
batch_size = 1000
for i in range(0, total, batch_size):
    items = Model.objects.all()[i:i+batch_size]
    # প্রসেসিং
```

৩. apps.get_model() ব্যবহার করুন:

```python
Post = apps.get_model('blog', 'Post')
```

৪. ট্রানজেকশন ব্যবহার করুন:

```python
from django.db import transaction
with transaction.atomic():
    # অপারেশন
```

৫. লগিং যোগ করুন:

```python
import logging
logger = logging.getLogger(__name__)
logger.info("Data migration started")
```

৬. ব্যাকআপ নিন:

```bash
python manage.py dumpdata > backup.json
python manage.py migrate
```

───────────

🏋️ ব্যায়াম (Exercises)

১. একটি নতুন অ্যাপ তৈরি করুন এবং একটি মডেল তৈরি করুন। তারপর একটি Data Migration তৈরি করুন যা ডিফল্ট ডেটা পপুলেট করে।

```bash
python manage.py startapp testapp
# models.py-তে Category মডেল তৈরি
python manage.py makemigrations testapp
python manage.py makemigrations testapp --empty --name populate_categories
# RunPython যোগ করুন
python manage.py migrate testapp
```

২. একটি Data Migration তৈরি করুন যা সব রেকর্ডের একটি ফিল্ড আপডেট করে (যেমন শিরোনাম ক্যাপিটালাইজ করা)।

```python
def update_titles(apps, schema_editor):
    Post = apps.get_model('blog', 'Post')
    for post in Post.objects.all():
        post.title = post.title.title()
        post.save()
```

৩. একটি Data Migration তৈরি করুন যা এক ফিল্ড থেকে অন্য ফিল্ডে ডেটা স্থানান্তর করে।

```python
def transfer_data(apps, schema_editor):
    Post = apps.get_model('blog', 'Post')
    for post in Post.objects.all():
        post.slug = slugify(post.title)
        post.save()
```

৪. একটি Data Migration তৈরি করুন যা reverse_code ব্যবহার করে রোলব্যাক সমর্থন করে।

```python
def reverse_func(apps, schema_editor):
    # রোলব্যাক লজিক
    pass

migrations.RunPython(forward_func, reverse_func)
```

৫. --plan ব্যবহার করে Data Migration প্রয়োগের আগে প্ল্যান দেখুন।

```bash
python manage.py migrate --plan
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ব্লগ অ্যাপের Data Migration ম্যানেজমেন্ট

```bash
# Step 1: নতুন প্রজেক্ট ও অ্যাপ তৈরি
django-admin startproject datamigration_project
cd datamigration_project
python manage.py startapp blog

# Step 2: models.py-তে মডেল তৈরি
# class Post(models.Model):
#     title = models.CharField(max_length=200)
#     slug = models.SlugField(blank=True)
#     content = models.TextField()
#     status = models.CharField(max_length=20, default='draft')

# Step 3: মাইগ্রেশন তৈরি ও প্রয়োগ
python manage.py makemigrations blog
python manage.py migrate blog

# Step 4: Data Migration তৈরি (slug পপুলেট)
python manage.py makemigrations blog --empty --name populate_slug

# Step 5: RunPython যোগ করুন
# slugify ব্যবহার করে slug তৈরি করুন

# Step 6: Data Migration তৈরি (status আপডেট)
python manage.py makemigrations blog --empty --name update_status

# Step 7: সব মাইগ্রেশন প্রয়োগ
python manage.py migrate blog
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Data Migration কী এবং কেন এটি প্রয়োজন?

উত্তর: Data Migration হলো সেই বিশেষ মাইগ্রেশন যা ডেটাবেসের ডেটা পরিবর্তন, স্থানান্তর বা রূপান্তরিত করে। এটি প্রয়োজন যখন নতুন ফিল্ড যোগ করার পর পুরোনো ডেটা আপডেট করতে হয়, ডেটা ক্লিনিং করতে হয়, বা ডিফল্ট ডেটা পপুলেট করতে হয়।

---

প্রশ্ন ২: RunPython এবং RunSQL-এর মধ্যে পার্থক্য কী?

উত্তর: RunPython Python কোড চালায়, যা জটিল লজিক, লুপ, কন্ডিশন ইত্যাদি ব্যবহার করতে পারে। RunSQL সরাসরি raw SQL চালায়, যা ডেটাবেস-নির্দিষ্ট অপারেশনের জন্য উপযোগী।

---

প্রশ্ন ৩: Data Migration-এ apps.get_model() কেন ব্যবহার করবেন?

উত্তর: মাইগ্রেশন চলাকালীন সরাসরি মডেল ইম্পোর্ট করলে মডেল স্টেটের সাথে অসামঞ্জস্য হতে পারে। apps.get_model() মাইগ্রেশন স্টেট থেকে সঠিক মডেল লোড করে, যা নিশ্চিত করে যে মডেলটি মাইগ্রেশনের সাথে সামঞ্জস্যপূর্ণ।

---

প্রশ্ন ৪: Reverse function কেন প্রয়োজন?

উত্তর: Reverse function রোলব্যাকের সময় চালানো হয়, যাতে ফরওয়ার্ড মাইগ্রেশনের পরিবর্তনগুলি পূর্বাবস্থায় ফিরিয়ে আনা যায়। এটি ডেটা ইন্টিগ্রিটি রক্ষা করে এবং ভুল মাইগ্রেশন থেকে পুনরুদ্ধার করতে সাহায্য করে।

---

প্রশ্ন ৫: Data Migration চালানোর আগে কী কী সতর্কতা অবলম্বন করা উচিত?

উত্তর:

1. ডেটাবেস ব্যাকআপ নিন
2. --plan ব্যবহার করে দেখুন কী হবে
3. ডেভেলপমেন্টে পরীক্ষা করুন
4. reverse_code দিন
5. ট্রানজেকশন ব্যবহার করুন
6. ব্যাচ প্রসেসিং বিবেচনা করুন

---

প্রশ্ন ৬: migrations.RunPython.noop কী?

উত্তর: migrations.RunPython.noop হলো একটি খালি ফাংশন যা কিছু করে না। এটি reverse_code-এর ডিফল্ট মান, যখন রোলব্যাকের প্রয়োজন নেই।

---

প্রশ্ন ৭: Data Migration-এ ব্যাচ প্রসেসিং কেন প্রয়োজন?

উত্তর: অনেক ডেটা (যেমন কয়েক লাখ রেকর্ড) থাকলে একসাথে প্রসেস করলে মেমোরি আউট হতে পারে এবং ডেটাবেস টাইমআউট হতে পারে। ব্যাচ প্রসেসিং ছোট ছোট অংশে ডেটা প্রসেস করে, যা পারফরম্যান্স ও স্থিতিশীলতা উন্নত করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই