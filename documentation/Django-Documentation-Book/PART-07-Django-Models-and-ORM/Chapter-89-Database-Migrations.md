অধ্যায় ৮৯: Database Migrations

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে update এবং delete সম্পর্কে বিস্তারিত জানলাম। এখন Database Migrations (ডেটাবেস মাইগ্রেশন) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Migrations হলো Django-র ডেটাবেস স্কিমা ম্যানেজমেন্ট (Database Schema Management) সিস্টেম—এটি Model-এর পরিবর্তনগুলিকে ডেটাবেসে প্রয়োগ (Apply) করে। এই অধ্যায়ে আমরা Migrations-এর প্রতিটি দিক, প্রতিটি কমান্ড, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Migration কী এবং কেন এটি দরকার
• makemigrations কমান্ড
• migrate কমান্ড
• showmigrations কমান্ড
• sqlmigrate কমান্ড
• Migration Files
• Dependency Management
• Data Migrations
• Squash Migrations
• Migration Reversal
• Common Mistakes

───────────

৮৯.১ Migration কী?

৮৯.১.১ Migration-এর সংজ্ঞা

Migration (মাইগ্রেশন) হলো Django-র একটি সিস্টেম যা Model-এর পরিবর্তনগুলিকে ডেটাবেস স্কিমা (Database Schema) এ প্রয়োগ (Apply) করে। প্রতিটি Migration একটি Python ফাইল যা ডেটাবেসে কী পরিবর্তন করতে হবে তা বর্ণনা করে।

সহজ ভাষায়: Migration হলো ডেটাবেস আপডেট করার একটি পদ্ধতি—আপনি Model পরিবর্তন করেন, Django Migration ফাইল তৈরি করে, এবং আপনি তা ডেটাবেসে প্রয়োগ করেন।

৮৯.১.2 Migration-এর সাদৃশ্য (Analogy)

Migration বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বাড়ি (Database) বানাচ্ছেন। বাড়ির নকশা (Model) পরিবর্তন হলে আপনি কন্ট্রাক্টর (Migration) কে বলেন—"এই ঘরটি যোগ করো", "এই দেয়ালটি সরাও" ইত্যাদি।

Migration ঠিক তেমনই—এটি ডেটাবেসের কাঠামো পরিবর্তন করে।

৮৯.১.3 Migration-এর কাজ

কাজ বিবরণ
Schema Changes টেবিল যোগ/পরিবর্তন/মুছে ফেলা
Field Changes ফিল্ড যোগ/পরিবর্তন/মুছে ফেলা
Data Migration ডেটা স্থানান্তর
Rollback পূর্ববর্তী অবস্থায় ফিরে যাওয়া
History Migration ইতিহাস সংরক্ষণ

৮৯.১.4 Migration Flow

```
1. Model পরিবর্তন (models.py)
2. makemigrations → Migration File তৈরি
3. migrate → Migration Apply
4. Database Updated
```

---

৮৯.2 makemigrations কমান্ড

৮৯.২.১ makemigrations কী?

makemigrations হলো Django-র একটি কমান্ড যা Model-এর পরিবর্তন অনুযায়ী Migration ফাইল (Migration File) তৈরি করে।

```bash
# Basic makemigrations
python manage.py makemigrations
# Creates migration files for all apps

# makemigrations for specific app
python manage.py makemigrations blog
# Creates migration files only for blog app

# makemigrations with name
python manage.py makemigrations blog --name add_title_field
# Creates migration with custom name

# makemigrations with empty
python manage.py makemigrations blog --empty
# Creates empty migration file

# makemigrations with check
python manage.py makemigrations --check
# Checks if migrations are needed, exits with status code
```

৮৯.২.2 makemigrations কমান্ড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py makemigrations
────────────────────────────────────────────

🔍 **এই কমান্ডের উদ্দেশ্য (Why this command exists):)
Model পরিবর্তন থেকে Migration File তৈরি করার জন্য।

⚙️ **এই কমান্ড কী করে (What this command does):)

1. Model-এ পরিবর্তন চেক করে
2. Migration File তৈরি করে
3. migrations/ ফোল্ডারে .py ফাইল তৈরি করে

⚠️ **এই কমান্ড না থাকলে কী হতো (What would happen without it):)
ডেটাবেস আপডেট করা যেত না।

───────────
Word 1: makemigrations
━━━━━━━━━━━━━━━━━━━━━
অর্থ: মাইগ্রেশন তৈরি করা
উদ্দেশ্য: Migration File তৈরি করা

───────────
Internal Django Behaviour:

1. Model State সংগ্রহ করে
2. Previous Migration-এর সাথে তুলনা করে
3. পরিবর্তন শনাক্ত করে
4. Migration File তৈরি করে
5. migrations/ ফোল্ডারে সংরক্ষণ করে

───────────
Command: python manage.py makemigrations blog --name add_title_field
─────────────────────────────────────────────────────────────────────────

🔍 **এই কমান্ডের উদ্দেশ্য (Why this command exists):)
Custom Name সহ Migration File তৈরি করার জন্য।

───────────
Word 1: --name add_title_field
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Migration Name
উদ্দেশ্য: Migration File-এর নাম নির্ধারণ করে

───────────
Command: python manage.py makemigrations blog --empty
──────────────────────────────────────────────────────────

🔍 **এই কমান্ডের উদ্দেশ্য (Why this command exists):)
Empty Migration File তৈরি করার জন্য (Data Migration-এর জন্য)।

───────────
Word 1: --empty
━━━━━━━━━━━━━━━━
অর্থ: খালি
উদ্দেশ্য: কোনো Schema Change ছাড়া Migration File তৈরি করে

---

৮৯.3 migrate কমান্ড

৮৯.৩.১ migrate কী?

migrate হলো Django-র একটি কমান্ড যা Migration File-গুলোকে ডেটাবেসে প্রয়োগ (Apply) করে।

```bash
# Basic migrate
python manage.py migrate
# Applies all pending migrations

# migrate for specific app
python manage.py migrate blog
# Applies migrations only for blog app

# migrate to specific migration
python manage.py migrate blog 0002
# Applies migrations up to 0002

# migrate with fake
python manage.py migrate blog --fake
# Marks migrations as applied without actually running them

# migrate with fake-initial
python manage.py migrate blog --fake-initial
# Fakes initial migration

# migrate with database
python manage.py migrate --database=default
# Applies migrations to specific database
```

৮৯.৩.2 migrate কমান্ড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py migrate
─────────────────────────────────────

🔍 **এই কমান্ডের উদ্দেশ্য (Why this command exists):)
Migration Files ডেটাবেসে প্রয়োগ করার জন্য।

⚙️ **এই কমান্ড কী করে (What this command does):)

1. পেন্ডিং Migration চেক করে
2. SQL Queries তৈরি করে
3. Database-এ Queries চালায়
4. Migration Record আপডেট করে

⚠️ **এই কমান্ড না থাকলে কী হতো (What would happen without it):)
ডেটাবেস আপডেট হতো না।

───────────
Word 1: migrate
━━━━━━━━━━━━━━━━
অর্থ: মাইগ্রেট
উদ্দেশ্য: Migration প্রয়োগ করা

───────────
Internal Django Behaviour:

1. django.db.migrations.executor.MigrationExecutor ব্যবহার করে
2. Database Schema আপডেট করে
3. django_migrations টেবিল আপডেট করে
4. Transaction ব্যবহার করে (সব বা কিছুই না)

───────────
Command: python manage.py migrate blog --fake
───────────────────────────────────────────────────

🔍 **এই কমান্ডের উদ্দেশ্য (Why this command exists):)
Fake Migration প্রয়োগ করার জন্য (SQL না চালিয়ে)।

───────────
Word 1: --fake
━━━━━━━━━━━━━━━
অর্থ: ফেক
উদ্দেশ্য: SQL না চালিয়ে Migration Mark করে

───────────
Command: python manage.py migrate blog 0002
────────────────────────────────────────────────

🔍 **এই কমান্ডের উদ্দেশ্য (Why this command exists):)
নির্দিষ্ট Migration পর্যন্ত Apply করার জন্য।

───────────
Word 1: 0002
━━━━━━━━━━━━━━
অর্থ: Migration Number
উদ্দেশ্য: কোন Migration পর্যন্ত Apply করতে হবে তা নির্ধারণ করে

---

৮৯.4 showmigrations কমান্ড

৮৯.৪.১ showmigrations কী?

showmigrations হলো Django-র একটি কমান্ড যা Migration Status দেখায়।

```bash
# Show all migrations
python manage.py showmigrations
# Shows all migrations with status

# Show migrations for specific app
python manage.py showmigrations blog
# Shows migrations for blog app only

# Show planned migrations
python manage.py showmigrations --plan
# Shows migration plan

# Show with list
python manage.py showmigrations --list
# Lists all migrations
```

৮৯.৪.2 showmigrations আউটプট

```
$ python manage.py showmigrations

blog
 [X] 0001_initial
 [X] 0002_add_title_field
 [ ] 0003_add_published_at
 [ ] 0004_add_category_relation

auth
 [X] 0001_initial
 [X] 0002_alter_permission_name_max_length
 [X] 0003_alter_user_email_max_length

[X] = Applied
[ ] = Pending
```

---

৮৯.5 sqlmigrate কমান্ড

৮৯.৫.১ sqlmigrate কী?

sqlmigrate হলো Django-র একটি কমান্ড যা একটি Migration-এর SQL দেখায়।

```bash
# Show SQL for a migration
python manage.py sqlmigrate blog 0002
# Shows SQL for migration 0002

# Show SQL with color
python manage.py sqlmigrate blog 0002 --color
# Shows colored SQL

# Show SQL for app
python manage.py sqlmigrate blog 0002 --database=default
# Shows SQL for specific database
```

৮৯.৫.2 sqlmigrate আউটপুট

```sql
BEGIN;
--
-- Add field published_at to post
--
ALTER TABLE "blog_post" ADD COLUMN "published_at" datetime NULL;
--
-- Add field category to post
--
ALTER TABLE "blog_post" ADD COLUMN "category_id" integer NULL;
ALTER TABLE "blog_post" ADD CONSTRAINT "blog_post_category_id_fk" 
    FOREIGN KEY ("category_id") REFERENCES "blog_category" ("id");
COMMIT;
```

---

৮৯.6 Migration Files

৮৯.৬.১ Migration File Structure

```python
# blog/migrations/0002_add_title_field.py
from django.db import migrations, models

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0001_initial'),
    ]

    operations = [
        migrations.AddField(
            model_name='post',
            name='title',
            field=models.CharField(max_length=200, default=''),
            preserve_default=False,
        ),
        migrations.AlterField(
            model_name='post',
            name='content',
            field=models.TextField(blank=True),
        ),
    ]
```

৮৯.৬.২ Migration Operations

Operation বিবরণ উদাহরণ
CreateModel Model তৈরি migrations.CreateModel(...)
DeleteModel Model মুছে migrations.DeleteModel(...)
RenameModel Model নাম পরিবর্তন migrations.RenameModel(...)
AlterModelTable Table নাম পরিবর্তন migrations.AlterModelTable(...)
AddField Field যোগ migrations.AddField(...)
RemoveField Field মুছে migrations.RemoveField(...)
RenameField Field নাম পরিবর্তন migrations.RenameField(...)
AlterField Field পরিবর্তন migrations.AlterField(...)
AddConstraint Constraint যোগ migrations.AddConstraint(...)
RemoveConstraint Constraint মুছে migrations.RemoveConstraint(...)
RunSQL Raw SQL চালায় migrations.RunSQL(...)
RunPython Python কোড চালায় migrations.RunPython(...)

৮৯.৬.3 Migration File-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: class Migration(migrations.Migration):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Migration Class তৈরি করার জন্য।

───────────
Word 1: Migration
━━━━━━━━━━━━━━━━
অর্থ: Migration Class
উদ্দেশ্য: Migration Logic ধারণ করে

───────────
Line: dependencies = [('blog', '0001_initial')]
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Dependency নির্ধারণ করার জন্য।

───────────
Word 1: dependencies
━━━━━━━━━━━━━━━━━━━
অর্থ: ডিপেন্ডেন্সি
উদ্দেশ্য: কোন Migration-এর উপর নির্ভর করে তা নির্ধারণ করে

───────────
Line: operations = [...]
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Migration Operations নির্ধারণ করার জন্য।

───────────
Word 1: operations
━━━━━━━━━━━━━━━━━
অর্থ: অপারেশন
উদ্দেশ্য: কী কী পরিবর্তন করতে হবে তা নির্ধারণ করে

───────────
Line: migrations.AddField(...)
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
New Field যোগ করার জন্য।

───────────
Word 1: AddField
━━━━━━━━━━━━━━━━
অর্থ: ফিল্ড যোগ
উদ্দেশ্য: Model-এ নতুন Field যোগ করা

───────────
Line: migrations.AlterField(...)
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Existing Field পরিবর্তন করার জন্য।

───────────
Word 1: AlterField
━━━━━━━━━━━━━━━━━
অর্থ: ফিল্ড পরিবর্তন
উদ্দেশ্য: বিদ্যমান Field পরিবর্তন করা

---

৮৯.7 Data Migrations

৮৯.৭.১ Data Migration তৈরি করা

```python
# blog/migrations/0003_populate_slug.py
from django.db import migrations
from django.utils.text import slugify

def gen_slug(apps, schema_editor):
    """Generate slug for existing posts."""
    Post = apps.get_model('blog', 'Post')
    for post in Post.objects.all():
        if not post.slug:
            post.slug = slugify(post.title)
            post.save()

def reverse_gen_slug(apps, schema_editor):
    """Reverse migration."""
    Post = apps.get_model('blog', 'Post')
    for post in Post.objects.all():
        post.slug = ''
        post.save()

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0002_add_slug_field'),
    ]

    operations = [
        migrations.RunPython(
            gen_slug,
            reverse_code=reverse_gen_slug
        ),
    ]
```

৮৯.৭.2 Data Migration-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def gen_slug(apps, schema_editor):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Data Migration Function তৈরি করার জন্য।

───────────
Word 1: gen_slug
━━━━━━━━━━━━━━━━
অর্থ: Generate Slug
উদ্দেশ্য: Slug তৈরি করার Logic

───────────
Word 2: apps
━━━━━━━━━━━━━
অর্থ: Apps Registry
উদ্দেশ্য: Model অ্যাক্সেস করার জন্য

───────────
Word 3: schema_editor
━━━━━━━━━━━━━━━━━━━
অর্থ: Schema Editor
উদ্দেশ্য: Schema পরিবর্তনের জন্য

───────────
Line: Post = apps.get_model('blog', 'Post')
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model Reference পেতে।

───────────
Word 1: get_model
━━━━━━━━━━━━━━━━━
অর্থ: মডেল পাওয়া
উদ্দেশ্য: Model Class পেতে
Grammar: apps.get_model('app_name', 'ModelName')

───────────
Line: migrations.RunPython(gen_slug, reverse_code=reverse_gen_slug)
──────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Python Code Run করার জন্য।

───────────
Word 1: RunPython
━━━━━━━━━━━━━━━━━
অর্থ: Python চালানো
উদ্দেশ্য: Custom Python Logic Run করা

───────────
Word 2: reverse_code
━━━━━━━━━━━━━━━━━━━
অর্থ: Reverse Code
উদ্দেশ্য: Rollback Logic

---

৮৯.8 Squash Migrations

৮৯.৮.১ Squash Migrations কী?

Squash Migrations হলো একাধিক Migration File-কে একটি (Single) Migration File-এ সংকুচিত (Squash) করার প্রক্রিয়া।

```bash
# Squash migrations
python manage.py squashmigrations blog 0004
# Squashes migrations up to 0004

# Squash with name
python manage.py squashmigrations blog 0004 --squashed-name my_squash
# Squashes with custom name

# Squash with no-optimize
python manage.py squashmigrations blog 0004 --no-optimize
# Squashes without optimization
```

৮৯.৮.২ Squash Migrations-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py squashmigrations blog 0004
────────────────────────────────────────────────────────

🔍 **এই কমান্ডের উদ্দেশ্য (Why this command exists):)
একাধিক Migration সংকুচিত করার জন্য।

───────────
Word 1: squashmigrations
━━━━━━━━━━━━━━━━━━━━━
অর্থ: স্কোয়াশ মাইগ্রেশন
উদ্দেশ্য: Migration সংকুচিত করা

───────────
Word 2: 0004
━━━━━━━━━━━━━━
অর্থ: Target Migration
উদ্দেশ্য: কোন Migration পর্যন্ত Squash করতে হবে তা নির্ধারণ করে

───────────
Squash Process:

```
Migrations: 0001 → 0002 → 0003 → 0004
                    ↓
Squashed: 0001_my_squash (contains all changes)
```

---

৮৯.9 Migration Reversal

৮৯.৯.১ Reversing Migrations

```bash
# Reverse to specific migration
python manage.py migrate blog 0002
# Reverts to migration 0002

# Reverse to initial
python manage.py migrate blog zero
# Reverts to initial state (no migrations)

# Reverse with fake
python manage.py migrate blog 0002 --fake
# Fake reverse

# Reverse all migrations
python manage.py migrate blog zero
# Removes all migrations for blog app
```

---

৮৯.10 Migrations-এর ব্যবহারিক উদাহরণ

৮৯.১০.१ Complete Migration Workflow

```bash
# 1. Create model
python manage.py makemigrations
python manage.py migrate

# 2. Add field
python manage.py makemigrations blog --name add_title_field
python manage.py migrate

# 3. Add data migration
python manage.py makemigrations blog --empty
# Edit migration file to add RunPython
python manage.py migrate

# 4. Squash migrations
python manage.py squashmigrations blog 0004
python manage.py migrate

# 5. Revert
python manage.py migrate blog zero
python manage.py migrate blog 0002 --fake
```

৮৯.১০.2 Custom Migration

```python
# blog/migrations/0004_populate_categories.py
from django.db import migrations

def create_categories(apps, schema_editor):
    Category = apps.get_model('blog', 'Category')
    categories = ['Python', 'Django', 'JavaScript', 'React']
    for name in categories:
        Category.objects.get_or_create(name=name)

def reverse_categories(apps, schema_editor):
    Category = apps.get_model('blog', 'Category')
    Category.objects.filter(name__in=['Python', 'Django', 'JavaScript', 'React']).delete()

class Migration(migrations.Migration):
    dependencies = [
        ('blog', '0003_add_category_model'),
    ]

    operations = [
        migrations.RunPython(
            create_categories,
            reverse_code=reverse_categories
        ),
    ]
```

---

───────────

📝 সারাংশ (Summary)

· Migration Database Schema Management
· makemigrations Migration File তৈরি করে
· migrate Migration Apply করে
· showmigrations Migration Status দেখায়
· sqlmigrate Migration SQL দেখায়
· Data Migration RunPython ব্যবহার করে
· Squash Migrations Migration সংকুচিত করে
· Migration Reversal Rollback করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
migrate ভুলে যাওয়া migrate চালাতে হবে
fake migration ভুল বুঝে ব্যবহার করুন
data migration ভুলে যাওয়া RunPython ব্যবহার করুন
squash migration ভুল সাবধানতা অবলম্বন করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. মাইগ্রেশন চেক করুন: deploy-এর আগে check করুন।

```bash
python manage.py makemigrations --check
```

২. SQL চেক করুন: migrate-এর আগে SQL দেখুন।

```bash
python manage.py sqlmigrate blog 0002
```

৩. Data Migration ব্যবহার করুন: Data Transform-এর জন্য।

```python
migrations.RunPython(update_data, reverse_code=reverse_update)
```

---

🏋️ ব্যায়াম (Exercises)

১. makemigrations চালিয়ে Migration File তৈরি করুন।

২. migrate চালিয়ে Migration Apply করুন।

৩. showmigrations দিয়ে Status দেখুন।

৪. sqlmigrate দিয়ে SQL দেখুন।

৫. Data Migration তৈরি করুন (RunPython)।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Migration Workflow

```bash
# 1. Create model
python manage.py makemigrations
python manage.py migrate

# 2. Add field
python manage.py makemigrations --name add_slug_field
python manage.py migrate

# 3. Add data migration
python manage.py makemigrations --empty
# Edit migration file
python manage.py migrate

# 4. Check migrations
python manage.py showmigrations

# 5. SQL check
python manage.py sqlmigrate blog 0002

# 6. Revert
python manage.py migrate blog zero
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Migrations:

```bash
# Initial migrations
python manage.py makemigrations
python manage.py migrate

# Add new field
python manage.py makemigrations courses --name add_duration_field
python manage.py migrate

# Add data migration for price update
python manage.py makemigrations courses --empty
# Edit migration file
python manage.py migrate

# Check status
python manage.py showmigrations

# SQL check
python manage.py sqlmigrate courses 0003
```

```python
# courses/migrations/0003_update_prices.py
from django.db import migrations

def update_prices(apps, schema_editor):
    Course = apps.get_model('courses', 'Course')
    for course in Course.objects.all():
        if course.price == 0:
            course.price = 9.99
            course.save()

def reverse_update_prices(apps, schema_editor):
    Course = apps.get_model('courses', 'Course')
    for course in Course.objects.all():
        if course.price == 9.99:
            course.price = 0
            course.save()

class Migration(migrations.Migration):
    dependencies = [
        ('courses', '0002_add_price_field'),
    ]

    operations = [
        migrations.RunPython(
            update_prices,
            reverse_code=reverse_update_prices
        ),
    ]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Migration কী?

উত্তর: Migration হলো Django-র Database Schema Management System। এটি Model পরিবর্তনকে ডেটাবেসে প্রয়োগ করে।

---

প্রশ্ন ২: makemigrations এবং migrate-এর মধ্যে পার্থক্য কী?

উত্তর: makemigrations Migration File তৈরি করে, migrate ডেটাবেসে প্রয়োগ করে।

---

প্রশ্ন ৩: showmigrations কী?

উত্তর: showmigrations Migration Status দেখায়—কোনটি Applied, কোনটি Pending।

---

প্রশ্ন ৪: sqlmigrate কী?

উত্তর: sqlmigrate একটি Migration-এর SQL দেখায়। migrate-এর আগে চেক করার জন্য।

---

প্রশ্ন ৫: Data Migration কী?

উত্তর: Data Migration RunPython ব্যবহার করে ডেটা ট্রান্সফর্ম করে। Schema Change ছাড়া Data পরিবর্তন করে।

---

প্রশ্ন ৬: Squash Migrations কী?

উত্তর: Squash Migrations একাধিক Migration File-কে একটি Single File-এ সংকুচিত করে।

---

প্রশ্ন ৭: fake migration কী?

উত্তর: fake migration SQL না চালিয়ে Migration Mark করে। ডেটাবেস ইতিমধ্যে আপডেট থাকলে ব্যবহার করা হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮৯ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 89 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৯০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই