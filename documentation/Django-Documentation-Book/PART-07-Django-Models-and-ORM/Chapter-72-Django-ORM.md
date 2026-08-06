অধ্যায় ৭২: Django ORM

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Introduction to Django Models সম্পর্কে বিস্তারিত জানলাম। এখন Django ORM (অবজেক্ট-রিলেশনাল ম্যাপিং) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। ORM হলো Django-র হৃদয়—এটি Python কোডকে SQL কোডে রূপান্তরিত (Translate) করে এবং ডেটাবেসের সাথে যোগাযোগ স্থাপন করে। এই অধ্যায়ে আমরা Django ORM-এর প্রতিটি দিক, প্রতিটি অপারেশন, এবং প্রতিটি পদ্ধতি অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• ORM কী এবং কেন এটি দরকার
• Model Manager (objects)
• Creating Objects
• Reading Objects (Queryset)
• Updating Objects
• Deleting Objects
• QuerySet Methods
• Filtering Data
• Ordering Data
• Aggregation and Annotation
• Raw SQL
• ORM-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭২.১ ORM কী?

৭২.১.১ ORM-এর সংজ্ঞা

ORM (Object-Relational Mapping) হলো একটি প্রযুক্তি যা অবজেক্ট-ওরিয়েন্টেড (Object-Oriented) প্রোগ্রামিং ভাষা (Python) এবং রিলেশনাল ডেটাবেস (Relational Database) এর মধ্যে সেতুবন্ধন (Bridge) তৈরি করে। Django ORM Python ক্লাস (Models) কে ডেটাবেস টেবিলে রূপান্তরিত করে এবং Python কোডকে SQL কোডে রূপান্তরিত করে।

সহজ ভাষায়: ORM হলো একটি অনুবাদক (Translator)—আপনি Python লিখেন, এটি SQL-এ অনুবাদ করে এবং ডেটাবেসে পাঠায়।

৭২.১.2 ORM-এর সাদৃশ্য (Analogy)

ORM বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একজন পর্যটক (Tourist) এবং আপনি একটি বাংলা (Python) গাইডের সাথে কথা বলছেন। গাইডটি আপনার কথা ইংরেজি (SQL) তে অনুবাদ করে স্থানীয়দের (Database) সাথে কথা বলে।

ORM ঠিক তেমনই—আপনি Python কোড লেখেন, এটি SQL-এ অনুবাদ করে ডেটাবেসের সাথে কথা বলে।

৭২.১.3 ORM-এর কাজ

```
Python → ORM → SQL → Database → SQL → ORM → Python

Example:
Post.objects.get(id=1) → SELECT * FROM posts WHERE id=1;
```

৭২.১.4 ORM-এর সুবিধা

সুবিধা বিবরণ
Abstraction SQL না জানলেও ডেটাবেস নিয়ে কাজ করা যায়
Security SQL Injection থেকে সুরক্ষিত
Portability ডেটাবেস পরিবর্তন করলে কোড পরিবর্তন করতে হয় না
Productivity দ্রুত ডেভেলপমেন্ট
Readability কোড পড়তে ও বুঝতে সহজ

---

৭২.2 Model Manager (objects)

৭২.২.১ Model Manager কী?

Model Manager হলো Django Model-এর ডিফল্ট ইন্টারফেস যা ডেটাবেস অপারেশন করে। প্রতিটি Model-এর একটি objects Attribute থাকে যা Manager-কে নির্দেশ করে।

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    
    # Default manager
    objects = models.Manager()
    
    # Custom manager
    published = PublishedManager()

# Using manager
all_posts = Post.objects.all()
published_posts = Post.published.all()
```

৭২.২.2 Model Manager-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: all_posts = Post.objects.all()
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সব Post ডেটা পেতে।

⚙️ **এই লাইন কী করে (What this line does):)
SELECT * FROM posts কোয়েরি চালায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
ডেটা পেতে SQL লিখতে হতো।

───────────
Word 1: Post
━━━━━━━━━━━━━━
অর্থ: Model Class
উদ্দেশ্য: কোন Model-এর ডেটা নিতে হবে তা নির্ধারণ করে

───────────
Word 2: objects
━━━━━━━━━━━━━━━
অর্থ: Model Manager
উদ্দেশ্য: ডেটাবেস অপারেশন করার জন্য

───────────
Word 3: all()
━━━━━━━━━━━━━
অর্থ: সব রেকর্ড
উদ্দেশ্য: সব ডেটা পেতে

───────────
SQL Generated:

```sql
SELECT * FROM posts;
```

───────────
Line: published_posts = Post.published.all()
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Manager ব্যবহার করে ডেটা পেতে。

───────────
Word 1: published
━━━━━━━━━━━━━━━━━
অর্থ: Custom Manager
উদ্দেশ্য: Custom Queryset

---

৭২.3 Creating Objects

৭২.৩.১ Create Methods

```python
# Method 1: create()
post = Post.objects.create(
    title='Hello World',
    content='This is my first post',
    author=user
)

# Method 2: save()
post = Post(
    title='Hello World',
    content='This is my first post',
    author=user
)
post.save()

# Method 3: get_or_create()
post, created = Post.objects.get_or_create(
    title='Hello World',
    defaults={'content': 'This is my first post'}
)
if created:
    print('Post created')
else:
    print('Post already exists')

# Method 4: update_or_create()
post, created = Post.objects.update_or_create(
    title='Hello World',
    defaults={'content': 'Updated content'}
)

# Method 5: bulk_create()
posts = [
    Post(title='Post 1', content='Content 1'),
    Post(title='Post 2', content='Content 2'),
    Post(title='Post 3', content='Content 3'),
]
Post.objects.bulk_create(posts)
```

৭২.৩.2 Create Methods-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: post = Post.objects.create(title='Hello World', content='...')
───────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
নতুন Post তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
INSERT INTO posts (title, content) VALUES ('Hello World', '...');

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
নতুন ডেটা যোগ করা যেত না।

───────────
Word 1: create
━━━━━━━━━━━━━━━
অর্থ: Create Method
উদ্দেশ্য: নতুন Object তৈরি ও Save করার জন্য

───────────
Word 2: title='Hello World'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Field Value
উদ্দেশ্য: Field-এ মান সেট করার জন্য

───────────
SQL Generated:

```sql
INSERT INTO posts (title, content, author_id) 
VALUES ('Hello World', 'This is my first post', 1);
```

───────────
Line: post = Post(title='Hello World', content='...')
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object Instance তৈরি করার জন্য।

───────────
Word 1: Post
━━━━━━━━━━━━━━
অর্থ: Model Class
উদ্দেশ্য: নতুন Instance তৈরি করার জন্য

───────────
Line: post.save()
────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Database-এ Save করার জন্য।

───────────
Word 1: save()
━━━━━━━━━━━━━━━
অর্থ: Save Method
উদ্দেশ্য: Database-এ ডেটা সংরক্ষণ করার জন্য

───────────
SQL Generated:

```sql
INSERT INTO posts (title, content, author_id) 
VALUES ('Hello World', 'This is my first post', 1);
```

───────────
Line: post, created = Post.objects.get_or_create(...)
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object খুঁজে বা তৈরি করার জন্য।

───────────
Word 1: get_or_create
━━━━━━━━━━━━━━━━━━━
অর্থ: Get or Create
উদ্দেশ্য: Object খুঁজে, না পেলে তৈরি করে

───────────
Word 2: created
━━━━━━━━━━━━━━━
অর্থ: Created Flag
উদ্দেশ্য: নতুন তৈরি হয়েছে কিনা

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE title = 'Hello World';
-- যদি না পায়:
INSERT INTO posts (title, content) VALUES ('Hello World', '...');
```

---

৭২.4 Reading Objects (Queryset)

৭২.৪.১ Queryset Methods

```python
# all() - সব রেকর্ড
posts = Post.objects.all()

# get() - একটি রেকর্ড
post = Post.objects.get(id=1)

# filter() - শর্ত অনুযায়ী
posts = Post.objects.filter(is_published=True)

# exclude() - বাদ দিয়ে
posts = Post.objects.exclude(is_published=False)

# first() - প্রথম রেকর্ড
post = Post.objects.first()

# last() - শেষ রেকর্ড
post = Post.objects.last()

# count() - সংখ্যা
count = Post.objects.count()

# exists() - আছে কিনা
exists = Post.objects.filter(title='Hello').exists()

# values() - নির্দিষ্ট ফিল্ড
posts = Post.objects.values('title', 'content')

# values_list() - টাপল লিস্ট
posts = Post.objects.values_list('title', flat=True)

# distinct() - অনন্য
posts = Post.objects.values('category').distinct()

# order_by() - সর্ট
posts = Post.objects.order_by('-created_at')

# reverse() - উল্টো
posts = Post.objects.all().reverse()

# latest() - সর্বশেষ
post = Post.objects.latest('created_at')

# earliest() - প্রাচীনতম
post = Post.objects.earliest('created_at')
```

৭২.৪.2 Queryset Methods-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.all()
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সব রেকর্ড পেতে।

───────────
SQL Generated:

```sql
SELECT * FROM posts;
```

───────────
Line: post = Post.objects.get(id=1)
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একটি রেকর্ড পেতে।

───────────
Word 1: get
━━━━━━━━━━━━━
অর্থ: Get Method
উদ্দেশ্য: একটি রেকর্ড পেতে

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE id = 1;
```

───────────
Line: posts = Post.objects.filter(is_published=True)
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শর্ত অনুযায়ী রেকর্ড পেতে।

───────────
Word 1: filter
━━━━━━━━━━━━━━━
অর্থ: Filter Method
উদ্দেশ্য: শর্ত অনুযায়ী ফিল্টার করতে

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE is_published = 1;
```

───────────
Line: posts = Post.objects.exclude(is_published=False)
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শর্ত বাদ দিয়ে রেকর্ড পেতে।

───────────
Word 1: exclude
━━━━━━━━━━━━━━━
অর্থ: Exclude Method
উদ্দেশ্য: শর্ত বাদ দিতে

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE NOT (is_published = 0);
```

───────────
Line: count = Post.objects.count()
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
রেকর্ড সংখ্যা পেতে。

───────────
Word 1: count
━━━━━━━━━━━━━━━
অর্থ: Count Method
উদ্দেশ্য: রেকর্ড সংখ্যা

───────────
SQL Generated:

```sql
SELECT COUNT(*) FROM posts;
```

───────────
Line: posts = Post.objects.values('title', 'content')
─────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
নির্দিষ্ট ফিল্ড পেতে।

───────────
Word 1: values
━━━━━━━━━━━━━━━
অর্থ: Values Method
উদ্দেশ্য: নির্দিষ্ট ফিল্ড

───────────
SQL Generated:

```sql
SELECT title, content FROM posts;
```

───────────
Line: posts = Post.objects.order_by('-created_at')
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সর্ট করে পেতে。

───────────
Word 1: order_by
━━━━━━━━━━━━━━━━━
অর্থ: Order By
উদ্দেশ্য: সর্ট করতে

───────────
Word 2: -created_at
━━━━━━━━━━━━━━━━━
অর্থ: Descending
উদ্দেশ্য: নতুন থেকে পুরোনো

───────────
SQL Generated:

```sql
SELECT * FROM posts ORDER BY created_at DESC;
```

---

৭২.5 Updating Objects

৭২.৫.১ Update Methods

```python
# Method 1: save()
post = Post.objects.get(id=1)
post.title = 'Updated Title'
post.save()

# Method 2: update()
Post.objects.filter(id=1).update(title='Updated Title')

# Method 3: bulk_update()
posts = Post.objects.filter(is_published=False)
for post in posts:
    post.is_published = True
Post.objects.bulk_update(posts, ['is_published'])

# Method 4: F() expression
from django.db.models import F
Post.objects.filter(id=1).update(views=F('views') + 1)

# Method 5: update_or_create()
post, created = Post.objects.update_or_create(
    id=1,
    defaults={'title': 'Updated Title'}
)
```

৭২.৫.2 Update Methods-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: post = Post.objects.get(id=1)
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object পেতে।

───────────
Line: post.title = 'Updated Title'
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Field Value পরিবর্তন করতে।

───────────
Line: post.save()
────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Database-এ Save করতে।

───────────
SQL Generated:

```sql
UPDATE posts SET title = 'Updated Title' WHERE id = 1;
```

───────────
Line: Post.objects.filter(id=1).update(title='Updated Title')
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Direct Update করতে।

───────────
Word 1: update
━━━━━━━━━━━━━━━
অর্থ: Update Method
উদ্দেশ্য: Direct Update

───────────
SQL Generated:

```sql
UPDATE posts SET title = 'Updated Title' WHERE id = 1;
```

───────────
Line: from django.db.models import F
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
F Expression ইম্পোর্ট করতে।

───────────
Word 1: F
━━━━━━━━━━━
অর্থ: F Expression
উদ্দেশ্য: Field Reference

───────────
Line: Post.objects.filter(id=1).update(views=F('views') + 1)
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Views Count বাড়াতে।

───────────
SQL Generated:

```sql
UPDATE posts SET views = views + 1 WHERE id = 1;
```

---

৭২.6 Deleting Objects

৭২.৬.১ Delete Methods

```python
# Method 1: delete() on instance
post = Post.objects.get(id=1)
post.delete()

# Method 2: delete() on queryset
Post.objects.filter(is_published=False).delete()

# Method 3: delete() with cascade
category = Category.objects.get(id=1)
category.delete()  # All related posts deleted (CASCADE)

# Method 4: soft delete (custom)
class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    def soft_delete(self):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
```

৭২.৬.2 Delete Methods-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: post = Post.objects.get(id=1)
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object পেতে।

───────────
Line: post.delete()
─────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object ডিলিট করতে।

───────────
SQL Generated:

```sql
DELETE FROM posts WHERE id = 1;
```

───────────
Line: Post.objects.filter(is_published=False).delete()
─────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক Object ডিলিট করতে।

───────────
SQL Generated:

```sql
DELETE FROM posts WHERE is_published = 0;
```

---

৭২.7 Filtering Data

৭২.৭.১ Field Lookups

```python
# Exact match
Post.objects.filter(title__exact='Hello')
Post.objects.filter(title='Hello')

# Case-insensitive exact
Post.objects.filter(title__iexact='hello')

# Contains
Post.objects.filter(title__contains='ello')
Post.objects.filter(title__icontains='ello')

# Starts with
Post.objects.filter(title__startswith='H')
Post.objects.filter(title__istartswith='h')

# Ends with
Post.objects.filter(title__endswith='o')
Post.objects.filter(title__iendswith='o')

# Greater than
Post.objects.filter(id__gt=10)
Post.objects.filter(views__gte=100)

# Less than
Post.objects.filter(id__lt=10)
Post.objects.filter(views__lte=100)

# In
Post.objects.filter(id__in=[1, 2, 3])

# Range
Post.objects.filter(id__range=[1, 10])

# Date filters
Post.objects.filter(created_at__year=2024)
Post.objects.filter(created_at__month=1)
Post.objects.filter(created_at__day=15)
Post.objects.filter(created_at__date='2024-01-15')
Post.objects.filter(created_at__range=['2024-01-01', '2024-12-31'])

# Is null
Post.objects.filter(author__isnull=True)
Post.objects.filter(author__isnull=False)

# Regex
Post.objects.filter(title__regex=r'^Hello')

# Related fields
Post.objects.filter(author__username='john')
Post.objects.filter(category__name='Python')
```

৭২.৭.2 Field Lookups-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: Post.objects.filter(title__exact='Hello')
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Exact Match ফিল্টার করতে।

───────────
Word 1: __exact
━━━━━━━━━━━━━━━
অর্থ: Exact Lookup
উদ্দেশ্য: Exact Match

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE title = 'Hello';
```

───────────
Line: Post.objects.filter(title__icontains='ello')
─────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Case-insensitive Contains।

───────────
Word 1: __icontains
━━━━━━━━━━━━━━━━━
অর্থ: Insensitive Contains
উদ্দেশ্য: Case-insensitive Contains

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE title LIKE '%ello%';
```

───────────
Line: Post.objects.filter(views__gte=100)
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Greater Than or Equal।

───────────
Word 1: __gte
━━━━━━━━━━━━━━
অর্থ: Greater Than or Equal

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE views >= 100;
```

───────────
Line: Post.objects.filter(created_at__year=2024)
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Year Filter।

───────────
Word 1: __year
━━━━━━━━━━━━━━━
অর্থ: Year Lookup

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE YEAR(created_at) = 2024;
```

───────────
Line: Post.objects.filter(author__username='john')
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Related Field Filter।

───────────
Word 1: author__username
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Related Field
উদ্দেশ্য: ForeignKey-এর মাধ্যমে ফিল্টার

───────────
SQL Generated:

```sql
SELECT posts.* FROM posts 
INNER JOIN auth_user ON posts.author_id = auth_user.id 
WHERE auth_user.username = 'john';
```

---

৭২.8 Ordering Data

৭২.৮.১ Ordering Methods

```python
# Ascending
posts = Post.objects.order_by('title')

# Descending
posts = Post.objects.order_by('-title')

# Multiple fields
posts = Post.objects.order_by('-created_at', 'title')

# Random order
posts = Post.objects.order_by('?')

# Model Meta ordering
class Post(models.Model):
    class Meta:
        ordering = ['-created_at']

# latest() and earliest()
post = Post.objects.latest('created_at')
post = Post.objects.earliest('created_at')
```

---

৭২.9 Aggregation and Annotation

৭২.৯.১ Aggregation Functions

```python
from django.db.models import Count, Sum, Avg, Max, Min, Q

# Count
total_posts = Post.objects.count()
published_count = Post.objects.filter(is_published=True).count()

# Sum
total_views = Post.objects.aggregate(Sum('views'))

# Average
avg_views = Post.objects.aggregate(Avg('views'))

# Max
max_views = Post.objects.aggregate(Max('views'))

# Min
min_views = Post.objects.aggregate(Min('views'))

# Multiple aggregations
stats = Post.objects.aggregate(
    total=Count('id'),
    total_views=Sum('views'),
    avg_views=Avg('views'),
    max_views=Max('views'),
    min_views=Min('views')
)
```

৭২.৯.২ Annotation

```python
from django.db.models import Count, Sum, Avg, Q

# Count comments per post
posts = Post.objects.annotate(
    comment_count=Count('comments')
)

# Sum views per category
categories = Category.objects.annotate(
    total_views=Sum('posts__views')
)

# Average rating per course
courses = Course.objects.annotate(
    avg_rating=Avg('reviews__rating')
)

# Conditional annotation
posts = Post.objects.annotate(
    published_comments=Count('comments', filter=Q(comments__is_approved=True))
)

# Multiple annotations
posts = Post.objects.annotate(
    comment_count=Count('comments'),
    total_views=Sum('views'),
    avg_rating=Avg('ratings__value')
)
```

---

৭২.10 Raw SQL

৭২.১০.১ Raw SQL Queries

```python
# Raw query
posts = Post.objects.raw('SELECT * FROM posts WHERE is_published = %s', [True])

# Raw query with joins
posts = Post.objects.raw('''
    SELECT posts.*, auth_user.username 
    FROM posts 
    INNER JOIN auth_user ON posts.author_id = auth_user.id 
    WHERE posts.is_published = %s
''', [True])

# Raw query with parameters
posts = Post.objects.raw(
    'SELECT * FROM posts WHERE title LIKE %s',
    ['%Hello%']
)

# Raw query with model fields
posts = Post.objects.raw(
    'SELECT id, title, content FROM posts WHERE id = %s',
    [1]
)

# Raw query with annotations
posts = Post.objects.raw('''
    SELECT posts.*, COUNT(comments.id) as comment_count
    FROM posts
    LEFT JOIN comments ON posts.id = comments.post_id
    GROUP BY posts.id
''')
```

---

৭২.11 ORM-এর ব্যবহারিক উদাহরণ

৭২.১১.১ Complete Blog ORM

```python
# views.py
from django.shortcuts import render
from django.db.models import Count, Sum, Avg, Q
from .models import Post, Category, Comment

def blog_home(request):
    # Basic queries
    featured_posts = Post.objects.filter(is_featured=True, is_published=True)[:3]
    recent_posts = Post.objects.filter(is_published=True).order_by('-created_at')[:5]
    
    # Aggregation
    total_posts = Post.objects.filter(is_published=True).count()
    total_views = Post.objects.aggregate(Sum('views'))['views__sum']
    
    # Annotations
    categories = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    )
    
    # Complex filter
    popular_posts = Post.objects.filter(
        is_published=True,
        views__gte=100
    ).order_by('-views')[:5]
    
    # Search
    search = request.GET.get('search')
    if search:
        posts = Post.objects.filter(
            Q(title__icontains=search) |
            Q(content__icontains=search) |
            Q(category__name__icontains=search) |
            Q(tags__name__icontains=search)
        ).distinct()
    else:
        posts = Post.objects.filter(is_published=True)
    
    context = {
        'featured_posts': featured_posts,
        'recent_posts': recent_posts,
        'total_posts': total_posts,
        'total_views': total_views,
        'categories': categories,
        'popular_posts': popular_posts,
        'posts': posts,
        'search': search,
    }
    return render(request, 'blog/home.html', context)
```

---

───────────

📝 সারাংশ (Summary)

· ORM Python এবং Database-এর মধ্যে সেতুবন্ধন
· Model Manager (objects) ডেটাবেস অপারেশন করে
· Creating Objects: create(), save(), get_or_create()
· Reading Objects: all(), get(), filter(), exclude()
· Updating Objects: save(), update(), bulk_update()
· Deleting Objects: delete()
· Field Lookups: __exact, __icontains, __gte, __year
· Aggregation: Count, Sum, Avg, Max, Min
· Annotation: annotate()
· Raw SQL: raw()

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
get()-এ একাধিক রেকর্ড filter() ব্যবহার করুন
filter()-এ get() ভুলে যাওয়া সঠিক Method ব্যবহার করুন
N+1 Query select_related(), prefetch_related() ব্যবহার করুন
F() না ব্যবহার F() ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. select_related() ব্যবহার করুন: ForeignKey-এর জন্য।

```python
posts = Post.objects.select_related('author', 'category').all()
```

২. prefetch_related() ব্যবহার করুন: ManyToMany-এর জন্য।

```python
posts = Post.objects.prefetch_related('tags', 'comments').all()
```

৩. only() এবং defer() ব্যবহার করুন: Performance-এর জন্য।

```python
posts = Post.objects.only('title', 'content')
posts = Post.objects.defer('content')
```

---

🏋️ ব্যায়াম (Exercises)

১. create() ব্যবহার করে একটি Post তৈরি করুন।

২. filter() ব্যবহার করে Published Post খুঁজুন।

৩. update() ব্যবহার করে Post আপডেট করুন।

৪. delete() ব্যবহার করে Post ডিলিট করুন।

৫. Count() ব্যবহার করে Post সংখ্যা গণনা করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: ORM Demo

```python
# orm_demo.py
from django.db.models import Count, Sum, Avg, Q
from blog.models import Post, Category, Comment

# Create
post = Post.objects.create(
    title='ORM Demo',
    content='This is a demo of Django ORM',
    is_published=True
)

# Read
posts = Post.objects.filter(is_published=True)
post = Post.objects.get(id=1)

# Update
post.title = 'Updated ORM Demo'
post.save()

# Delete
# post.delete()

# Aggregation
stats = Post.objects.aggregate(
    total=Count('id'),
    total_views=Sum('views')
)

# Annotation
categories = Category.objects.annotate(
    post_count=Count('posts')
)

# Complex query
posts = Post.objects.filter(
    Q(title__icontains='ORM') |
    Q(content__icontains='ORM')
)

print(f"Total posts: {stats['total']}")
print(f"Total views: {stats['total_views']}")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ ORM:

```python
# courses/views.py
from django.db.models import Count, Sum, Avg, Q
from .models import Course, Category, Enrollment

def course_dashboard(request):
    # Basic queries
    courses = Course.objects.filter(is_active=True)
    
    # Aggregation
    total_courses = courses.count()
    total_students = Enrollment.objects.values('student').distinct().count()
    
    # Annotations
    categories = Category.objects.annotate(
        course_count=Count('courses', filter=Q(courses__is_active=True))
    )
    
    # Complex filter
    popular_courses = Course.objects.filter(
        is_active=True,
        enrollment_count__gte=100
    ).order_by('-enrollment_count')[:5]
    
    # Search
    search = request.GET.get('search')
    if search:
        courses = courses.filter(
            Q(title__icontains=search) |
            Q(description__icontains=search) |
            Q(category__name__icontains=search)
        ).distinct()
    
    # User enrollments
    user_courses = Enrollment.objects.filter(
        student=request.user.student
    ).select_related('course')
    
    context = {
        'courses': courses,
        'total_courses': total_courses,
        'total_students': total_students,
        'categories': categories,
        'popular_courses': popular_courses,
        'user_courses': user_courses,
    }
    return render(request, 'dashboard.html', context)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: ORM কী?

উত্তর: ORM (Object-Relational Mapping) হলো Python এবং Database-এর মধ্যে সেতুবন্ধন। এটি Python কোডকে SQL-এ রূপান্তরিত করে।

---

প্রশ্ন ২: get() এবং filter()-এর মধ্যে পার্থক্য কী?

উত্তর: get() একটি রেকর্ড রিটার্ন করে (না পেলে DoesNotExist), filter() Queryset রিটার্ন করে (খালি হতে পারে)।

---

প্রশ্ন ৩: select_related() এবং prefetch_related()-এর মধ্যে পার্থক্য কী?

উত্তর: select_related() ForeignKey-এর জন্য (JOIN), prefetch_related() ManyToMany-এর জন্য (Separate Query)।

---

প্রশ্ন ৪: F() Expression কী?

উত্তর: F() Expression Field Reference করে। যেমন: views = F('views') + 1।

---

প্রশ্ন ৫: annotate() কী?

উত্তর: annotate() Queryset-এ অতিরিক্ত Field যোগ করে। যেমন: annotate(comment_count=Count('comments'))।

---

প্রশ্ন ৬: aggregate() কী?

উত্তর: aggregate() পুরো Queryset-এর উপর Aggregation করে। যেমন: aggregate(Sum('views'))।

---

প্রশ্ন ৭: N+1 Query Problem কী?

উত্তর: N+1 Query Problem হলো যখন একটি Query-এর পরে Nটি অতিরিক্ত Query চালানো হয়। select_related() বা prefetch_related() দিয়ে সমাধান করা যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 72 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই