অধ্যায় ৭৮: Model Meta Options

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে OneToOneField সম্পর্কে বিস্তারিত জানলাম। এখন Model Meta Options (মডেল মেটা অপশন) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Meta Options হলো Django Model-এর মেটাডেটা (Metadata)—এগুলি Model-এর আচরণ, ডেটাবেস টেবিলের নাম, Ordering, Indexes, এবং অন্যান্য কনফিগারেশন নির্ধারণ করে। এই অধ্যায়ে আমরা প্রতিটি Meta Option-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি ব্যবহার অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Meta Class কী এবং কেন এটি দরকার
• ordering
• verbose_name / verbose_name_plural
• db_table
• indexes
• unique_together
• constraints
• default_related_name
• get_latest_by
• managed
• abstract
• app_label
• db_tablespace
• Meta Options-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭৮.১ Meta Class কী?

৭৮.১.১ Meta Class-এর সংজ্ঞা

Meta Class (মেটা ক্লাস) হলো Django Model-এর একটি ইনার ক্লাস (Inner Class) যা Model-এর মেটাডেটা (Metadata) ধারণ করে। এটি Model-এর আচরণ, ডেটাবেস কনফিগারেশন, এবং অন্যান্য বৈশিষ্ট্য নির্ধারণ করে।

সহজ ভাষায়: Meta Class হলো Model-এর কনফিগারেশন ফাইল—এটি Model-এর নাম, Ordering, Indexes, Constraints ইত্যাদি নির্ধারণ করে।

৭৮.১.2 Meta Class-এর সাদৃশ্য (Analogy)

Meta Class বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বাড়ি (Model) বানাতে চান। বাড়ির ডিজাইন (Meta Class) নির্ধারণ করে—বাড়ির রঙ, কত তলা, কত ঘর, কোথায় দরজা-জানালা ইত্যাদি।

Meta Class ঠিক তেমনই—এটি Model-এর ডিজাইন এবং কনফিগারেশন নির্ধারণ করে।

৭৮.১.3 Meta Class-এর কাজ

কাজ বিবরণ
Table Name ডেটাবেস টেবিলের নাম
Ordering Default Ordering
Indexes Database Indexes
Constraints Database Constraints
Names Verbose Names
Inheritance Abstract, Proxy

৭৮.১.4 Meta Class Syntax

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        # Meta options here
        ordering = ['-created_at']
        verbose_name = 'Blog Post'
        verbose_name_plural = 'Blog Posts'
        db_table = 'blog_posts'
```

---

৭৮.2 ordering

৭৮.২.১ ordering Option

ordering Model-এর ডিফল্ট অর্ডার (Default Order) নির্ধারণ করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)
    views = models.IntegerField(default=0)
    
    class Meta:
        # Ascending
        ordering = ['title']
        
        # Descending
        ordering = ['-created_at']
        
        # Multiple fields
        ordering = ['-created_at', 'title']
        
        # Random
        ordering = ['?']
        
        # With related field
        ordering = ['author__username']

class Category(models.Model):
    name = models.CharField(max_length=100)
    
    class Meta:
        ordering = ['name']  # Alphabetical

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['created_at']  # Oldest first
```

৭৮.২.2 ordering-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: ordering = ['-created_at']
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Default Ordering নির্ধারণ করার জন্য।

───────────
Word 1: ordering
━━━━━━━━━━━━━━━━━
অর্থ: Ordering
উদ্দেশ্য: Object-এর ক্রম নির্ধারণ
Type: List of strings

───────────
Word 2: ['-created_at']
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Order Fields
উদ্দেশ্য: Field এবং Direction
Format: ['field'] (ascending), ['-field'] (descending)

───────────
Usage:

```python
# Queryset automatically ordered
posts = Post.objects.all()  # Ordered by -created_at

# Override ordering
posts = Post.objects.all().order_by('title')
```

---

৭৮.3 verbose_name / verbose_name_plural

৭৮.৩.১ verbose_name Options

verbose_name এবং verbose_name_plural Model-এর পড়ার মতো নাম (Human-readable Names) নির্ধারণ করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    
    class Meta:
        # Singular
        verbose_name = 'Blog Post'
        # Plural
        verbose_name_plural = 'Blog Posts'

class Category(models.Model):
    name = models.CharField(max_length=100)
    
    class Meta:
        verbose_name = 'Category'
        verbose_name_plural = 'Categories'  # Custom plural

class Person(models.Model):
    name = models.CharField(max_length=100)
    
    class Meta:
        verbose_name = 'Person'
        verbose_name_plural = 'People'  # Irregular plural
```

৭৮.৩.২ verbose_name-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: verbose_name = 'Blog Post'
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Singular Name নির্ধারণ করার জন্য।

───────────
Word 1: verbose_name
━━━━━━━━━━━━━━━━━━━
অর্থ: Verbose Name
উদ্দেশ্য: Singular Human-readable Name
Display: Admin, Form-এ দেখায়

───────────
Line: verbose_name_plural = 'Blog Posts'
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Plural Name নির্ধারণ করার জন্য।

───────────
Word 1: verbose_name_plural
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Verbose Name Plural
উদ্দেশ্য: Plural Human-readable Name

───────────
Default Behavior:

· verbose_name: Post → post
· verbose_name_plural: Post → posts (auto-adds 's')

---

৭৮.4 db_table

৭৮.৪.১ db_table Option

db_table ডেটাবেসে টেবিলের নাম (Table Name) কাস্টমাইজ করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    
    class Meta:
        # Custom table name
        db_table = 'blog_posts'

class UserProfile(models.Model):
    user = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    
    class Meta:
        # With schema (PostgreSQL)
        db_table = 'profiles.user_profile'

class Analytics(models.Model):
    data = models.JSONField()
    
    class Meta:
        # Prefix for organization
        db_table = 'analytics_metrics'
```

৭৮.৪.২ db_table-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: db_table = 'blog_posts'
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Table Name সেট করার জন্য।

───────────
Word 1: db_table
━━━━━━━━━━━━━━━━
অর্থ: Database Table
উদ্দেশ্য: ডেটাবেস টেবিলের নাম
Default: appname_modelname (lowercase)

───────────
Default Table Name:

· App: blog
· Model: Post
· Table: blog_post

With db_table:

· Table: blog_posts

───────────
SQL Generated:

```sql
-- Default
CREATE TABLE blog_post (...);

-- With db_table
CREATE TABLE blog_posts (...);
```

---

৭৮.5 indexes

৭৮.৫.১ indexes Option

indexes ডেটাবেস ইনডেক্স (Indexes) তৈরি করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField()
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    
    class Meta:
        indexes = [
            # Single field index
            models.Index(fields=['-created_at']),
            
            # Multiple fields index
            models.Index(fields=['author', '-created_at']),
            
            # With custom name
            models.Index(
                fields=['is_published', '-created_at'],
                name='published_created_idx'
            ),
            
            # Conditional index (PostgreSQL)
            models.Index(
                fields=['views'],
                condition=models.Q(views__gt=100),
                name='high_views_idx'
            ),
        ]

class Product(models.Model):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    category = models.ForeignKey('Category', on_delete=models.CASCADE)
    
    class Meta:
        indexes = [
            # Partial index (PostgreSQL)
            models.Index(
                fields=['price'],
                condition=models.Q(price__gt=0),
                name='positive_price_idx'
            ),
        ]
```

৭৮.৫.2 indexes-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: models.Index(fields=['-created_at'])
───────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Index তৈরি করার জন্য।

───────────
Word 1: models.Index
━━━━━━━━━━━━━━━━━━━
অর্থ: Index Class
উদ্দেশ্য: Database Index তৈরি

───────────
Word 2: fields=['-created_at']
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Index Fields
উদ্দেশ্য: কোন Field-এ Index

───────────
Word 3: name='published_created_idx'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Index Name
উদ্দেশ্য: Index-এর কাস্টম নাম

───────────
SQL Generated:

```sql
CREATE INDEX published_created_idx 
ON posts (is_published, created_at DESC);
```

---

৭৮.6 unique_together

৭৮.৬.১ unique_together Option

unique_together একাধিক ফিল্ডের Unique Constraint তৈরি করে।

```python
from django.db import models

class Enrollment(models.Model):
    student = models.ForeignKey('Student', on_delete=models.CASCADE)
    course = models.ForeignKey('Course', on_delete=models.CASCADE)
    semester = models.CharField(max_length=10)
    
    class Meta:
        # One student can enroll in one course once per semester
        unique_together = [
            ['student', 'course'],
            ['student', 'course', 'semester'],
        ]

class UserProfile(models.Model):
    user = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    organization = models.ForeignKey('Organization', on_delete=models.CASCADE)
    
    class Meta:
        # One user can have one profile per organization
        unique_together = [['user', 'organization']]

# For legacy support
class Product(models.Model):
    sku = models.CharField(max_length=50)
    store = models.ForeignKey('Store', on_delete=models.CASCADE)
    
    class Meta:
        # Unique constraint with custom name (Django 2.2+)
        constraints = [
            models.UniqueConstraint(
                fields=['sku', 'store'],
                name='unique_product_per_store'
            )
        ]
```

৭৮.৬.২ unique_together-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: unique_together = [['student', 'course']]
────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Unique Constraint তৈরি করার জন্য।

───────────
Word 1: unique_together
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Unique Together
উদ্দেশ্য: Multiple Field Unique Constraint

───────────
SQL Generated:

```sql
ALTER TABLE enrollments 
ADD CONSTRAINT unique_student_course 
UNIQUE (student_id, course_id);
```

---

৭৮.7 constraints

৭৮.৭.১ constraints Option

constraints ডেটাবেস কনস্ট্রেইন্ট (Constraints) তৈরি করে।

```python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField(default=0)
    is_active = models.BooleanField(default=True)
    status = models.CharField(max_length=20)
    
    class Meta:
        constraints = [
            # Check constraint
            models.CheckConstraint(
                check=models.Q(price__gte=0),
                name='price_positive'
            ),
            
            # Multiple conditions
            models.CheckConstraint(
                check=models.Q(price__gte=0) & models.Q(stock__gte=0),
                name='price_stock_positive'
            ),
            
            # With OR condition
            models.CheckConstraint(
                check=models.Q(is_active=True) | models.Q(status='draft'),
                name='active_or_draft'
            ),
            
            # Unique constraint (alternative to unique_together)
            models.UniqueConstraint(
                fields=['name', 'category'],
                name='unique_product_name_per_category'
            ),
            
            # Unique constraint with condition (PostgreSQL)
            models.UniqueConstraint(
                fields=['email'],
                condition=models.Q(is_active=True),
                name='unique_active_email'
            ),
        ]
```

৭৮.৭.২ constraints-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: models.CheckConstraint(check=models.Q(price__gte=0), name='price_positive')
───────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Check Constraint তৈরি করার জন্য।

───────────
Word 1: models.CheckConstraint
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Check Constraint
উদ্দেশ্য: Value Validation

───────────
Word 2: check=models.Q(price__gte=0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Check Condition
উদ্দেশ্য: শর্ত নির্ধারণ

───────────
Word 3: name='price_positive'
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Constraint Name
উদ্দেশ্য: কনস্ট্রেইন্টের নাম

───────────
SQL Generated:

```sql
ALTER TABLE products 
ADD CONSTRAINT price_positive 
CHECK (price >= 0);
```

---

৭৮.8 default_related_name

৭৮.৮.১ default_related_name

default_related_name Reverse Relation-এর ডিফল্ট নাম (Default Name) নির্ধারণ করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    
    class Meta:
        default_related_name = 'posts'

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    content = models.TextField()

# Usage
post = Post.objects.get(id=1)
comments = post.posts.all()  # Default related name
```

---

৭৮.9 get_latest_by

৭৮.৯.১ get_latest_by

get_latest_by latest() এবং earliest() Method-এর জন্য ডিফল্ট ফিল্ড নির্ধারণ করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        get_latest_by = 'created_at'

# Usage
latest_post = Post.objects.latest()  # Latest by created_at
earliest_post = Post.objects.earliest()  # Earliest by created_at
```

---

৭৮.10 managed

৭৮.১০.১ managed

managed Django Migration তৈরি করবে কিনা তা নির্ধারণ করে।

```python
from django.db import models

class View(models.Model):
    name = models.CharField(max_length=100)
    
    class Meta:
        managed = False  # Django won't create/alter table
        db_table = 'custom_view'  # Existing database view

class UnmanagedTable(models.Model):
    data = models.TextField()
    
    class Meta:
        managed = False  # For existing tables
        db_table = 'legacy_table'
```

---

৭৮.11 abstract

৭৮.১১.১ abstract

abstract Abstract Base Model তৈরি করে।

```python
from django.db import models

class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True  # No database table

class Post(TimeStampedModel):
    title = models.CharField(max_length=200)
    content = models.TextField()
    # inherits created_at, updated_at

class Comment(TimeStampedModel):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    content = models.TextField()
    # inherits created_at, updated_at
```

---

৭৮.12 app_label

৭৮.১২.১ app_label

app_label Model-এর অ্যাপ (App) নির্ধারণ করে।

```python
from django.db import models

class SharedModel(models.Model):
    name = models.CharField(max_length=100)
    
    class Meta:
        app_label = 'shared'  # Model belongs to 'shared' app
        db_table = 'shared_model'
```

---

৭৮.13 Meta Options-এর ব্যবহারিক উদাহরণ

৭৮.১৩.১ Complete Model with Meta Options

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class Post(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    
    title = models.CharField(max_length=200, db_index=True)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default='draft')
    author = models.ForeignKey(User, on_delete=models.CASCADE, related_name='posts')
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    published_at = models.DateTimeField(null=True, blank=True)
    
    class Meta:
        # Ordering
        ordering = ['-created_at']
        
        # Names
        verbose_name = 'Blog Post'
        verbose_name_plural = 'Blog Posts'
        
        # Table name
        db_table = 'blog_posts'
        
        # Indexes
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['slug']),
            models.Index(fields=['status', '-created_at']),
            models.Index(
                fields=['author', '-created_at'],
                name='author_posts_idx'
            ),
        ]
        
        # Unique constraints
        unique_together = [
            ['title', 'author'],  # One author can't have duplicate titles
        ]
        
        # Check constraints
        constraints = [
            models.CheckConstraint(
                check=models.Q(views__gte=0),
                name='views_non_negative'
            ),
            models.CheckConstraint(
                check=models.Q(status__in=['draft', 'published', 'archived']),
                name='valid_status'
            ),
        ]
        
        # Latest by
        get_latest_by = 'created_at'
        
        # Default related name
        default_related_name = 'posts'

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    content = models.TextField()
    is_approved = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['created_at']
        verbose_name = 'Comment'
        verbose_name_plural = 'Comments'
        indexes = [
            models.Index(fields=['post', '-created_at']),
            models.Index(fields=['is_approved']),
        ]
        constraints = [
            models.CheckConstraint(
                check=models.Q(content__length__gt=0),
                name='comment_non_empty'
            ),
        ]
```

---

───────────

📝 সারাংশ (Summary)

· Meta Class Model-এর Metadata ধারণ করে
· ordering Default Ordering
· verbose_name / verbose_name_plural Human-readable Names
· db_table Custom Table Name
· indexes Database Indexes
· unique_together Multiple Field Unique Constraint
· constraints Database Constraints (Check, Unique)
· abstract Abstract Base Model
· managed Migration তৈরি করবে কিনা

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
ordering ভুলে যাওয়া Default Order দিতে হবে
verbose_name ভুলে যাওয়া Admin-এ দেখানোর জন্য দরকার
unique_together ভুল constraints ব্যবহার করুন (Django 2.2+)
abstract ভুলে যাওয়া Abstract Base-এ দিতে হবে

---

💡 পেশাদার টিপস (Professional Tips)

১. indexes ব্যবহার করুন: Performance-এর জন্য।

```python
indexes = [models.Index(fields=['-created_at'])]
```

২. constraints ব্যবহার করুন: Data Integrity-এর জন্য।

```python
constraints = [models.CheckConstraint(check=models.Q(price__gte=0))]
```

৩. verbose_name ব্যবহার করুন: Admin-এ ভালো দেখানোর জন্য।

```python
verbose_name = 'Blog Post'
verbose_name_plural = 'Blog Posts'
```

---

🏋️ ব্যায়াম (Exercises)

১. ordering ব্যবহার করে Model-এ Default Order সেট করুন।

২. verbose_name এবং verbose_name_plural সেট করুন।

৩. db_table ব্যবহার করে Custom Table Name সেট করুন।

৪. indexes ব্যবহার করে Index তৈরি করুন।

৫. constraints ব্যবহার করে Check Constraint তৈরি করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Complete Model with Meta

```python
# models.py
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=200)
    sku = models.CharField(max_length=50, unique=True)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField(default=0)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['name']
        verbose_name = 'Product'
        verbose_name_plural = 'Products'
        db_table = 'shop_products'
        indexes = [
            models.Index(fields=['name']),
            models.Index(fields=['-created_at']),
        ]
        constraints = [
            models.CheckConstraint(
                check=models.Q(price__gte=0),
                name='price_positive'
            ),
            models.CheckConstraint(
                check=models.Q(stock__gte=0),
                name='stock_non_negative'
            ),
        ]
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Meta Options:

```python
# courses/models.py
from django.db import models
from django.contrib.auth.models import User

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['name']
        verbose_name = 'Category'
        verbose_name_plural = 'Categories'
        indexes = [
            models.Index(fields=['slug']),
        ]

class Course(models.Model):
    LEVEL_CHOICES = [
        ('beginner', 'Beginner'),
        ('intermediate', 'Intermediate'),
        ('advanced', 'Advanced'),
    ]
    
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    level = models.CharField(max_length=20, choices=LEVEL_CHOICES)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    teacher = models.ForeignKey(User, on_delete=models.CASCADE)
    is_active = models.BooleanField(default=True)
    enrollment_count = models.IntegerField(default=0)
    rating = models.FloatField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Course'
        verbose_name_plural = 'Courses'
        db_table = 'skillion_courses'
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['slug']),
            models.Index(fields=['category', '-created_at']),
            models.Index(fields=['is_active']),
        ]
        constraints = [
            models.CheckConstraint(
                check=models.Q(price__gte=0),
                name='course_price_positive'
            ),
            models.CheckConstraint(
                check=models.Q(enrollment_count__gte=0),
                name='enrollment_count_non_negative'
            ),
        ]

class Enrollment(models.Model):
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
    is_completed = models.BooleanField(default=False)
    progress = models.IntegerField(default=0)
    
    class Meta:
        ordering = ['-enrolled_at']
        unique_together = [['student', 'course']]
        indexes = [
            models.Index(fields=['student', 'course']),
            models.Index(fields=['-enrolled_at']),
        ]
        constraints = [
            models.CheckConstraint(
                check=models.Q(progress__range=(0, 100)),
                name='progress_valid_range'
            ),
        ]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Meta Class কী?

উত্তর: Meta Class হলো Django Model-এর Inner Class যা Model-এর Metadata ধারণ করে। এটি Ordering, Table Name, Indexes, Constraints ইত্যাদি নির্ধারণ করে।

---

প্রশ্ন ২: ordering Option কী করে?

উত্তর: ordering Model-এর Default Order নির্ধারণ করে। Queryset স্বয়ংক্রিয় এই Order-এ আসে।

---

প্রশ্ন ৩: verbose_name এবং verbose_name_plural কী?

উত্তর: verbose_name Singular Human-readable Name, verbose_name_plural Plural Human-readable Name। Admin-এ দেখানোর জন্য।

---

প্রশ্ন ৪: db_table কী?

উত্তর: db_table ডেটাবেসে টেবিলের নাম কাস্টমাইজ করে। Default: appname_modelname।

---

প্রশ্ন ৫: indexes Option কী?

উত্তর: indexes Database Indexes তৈরি করে। Query Performance বাড়ানোর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৬: unique_together এবং constraints-এর মধ্যে পার্থক্য কী?

উত্তর: unique_together Unique Constraint তৈরি করে (legacy), constraints আরও শক্তিশালী (Check, Unique with condition)।

---

প্রশ্ন ৭: abstract Option কী?

উত্তর: abstract Abstract Base Model তৈরি করে। এর Table তৈরি হয় না, Child Models Inheritance নেয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 78 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই