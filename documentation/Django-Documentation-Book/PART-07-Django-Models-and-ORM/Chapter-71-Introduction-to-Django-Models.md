অধ্যায় ৭১: Introduction to Django Models

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে URL এবং Views সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Django Models (জ্যাঙ্গো মডেল) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Models হলো Django অ্যাপ্লিকেশনের ডেটা লেয়ার (Data Layer)—এটি ডেটাবেসের সাথে কথা বলে এবং ডেটা সংরক্ষণ, পুনরুদ্ধার, আপডেট, ও ডিলিট করে। এই অধ্যায়ে আমরা Django Models-এর মৌলিক ধারণা, কাঠামো, এবং কাজের পদ্ধতি অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Model কী এবং কেন এটি দরকার
• Model-এর মৌলিক কাঠামো
• Model Field Types
• Model Field Options
• Model Meta Class
• Model Methods
• Model Managers
• Model Inheritance
• Model Relationships
• Model-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭১.১ Model কী?

৭১.১.১ Model-এর সংজ্ঞা

Model (মডেল) হলো Django অ্যাপ্লিকেশনের ডেটা লেয়ার (Data Layer)। এটি একটি Python Class যা ডেটাবেসের একটি টেবিল (Table) কে প্রতিনিধিত্ব করে। প্রতিটি Model Attribute ডেটাবেসের একটি কলাম (Column) কে প্রতিনিধিত্ব করে।

সহজ ভাষায়: Model হলো ডেটাবেস টেবিলের Python সংস্করণ—আপনি Python ক্লাস লিখেন, Django তা ডেটাবেস টেবিলে রূপান্তর করে।

৭১.১.2 Model-এর সাদৃশ্য (Analogy)

Model বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরি চালান। প্রতিটি বই সম্পর্কে তথ্য সংরক্ষণ করতে একটি ফর্ম (Form) আছে—বইয়ের নাম, লেখক, আইএসবিএন, ক্যাটাগরি, প্রকাশনার তারিখ ইত্যাদি।

Model ঠিক তেমনই—এটি ডেটার কাঠামো (Structure) নির্ধারণ করে।

৭১.১.3 Model-এর কাজ

কাজ বিবরণ
Table Creation ডেটাবেসে টেবিল তৈরি করে
Data Storage ডেটা সংরক্ষণ করে
Data Retrieval ডেটা পুনরুদ্ধার করে
Data Update ডেটা আপডেট করে
Data Delete ডেটা ডিলিট করে
Relationships টেবিলের মধ্যে সম্পর্ক স্থাপন করে
Validation ডেটা ভ্যালিডেশন করে

৭১.১.4 Model-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
ORM Object-Relational Mapping
Python Class Python ক্লাস হিসেবে সংজ্ঞায়িত
Database Table ডেটাবেস টেবিলে রূপান্তরিত
Fields ডেটাবেস কলাম
Methods ডেটা প্রসেসিং
Relationships ForeignKey, ManyToMany, OneToOne

---

৭১.2 Model-এর মৌলিক কাঠামো

৭১.২.১ একটি সাধারণ Model

```python
# models.py
from django.db import models

class Post(models.Model):
    """
    Blog Post Model.
    """
    # Fields
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    excerpt = models.TextField(blank=True)
    image = models.ImageField(upload_to='posts/', blank=True, null=True)
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    category = models.ForeignKey('Category', on_delete=models.SET_NULL, null=True)
    tags = models.ManyToManyField('Tag', blank=True)
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    # Meta Class
    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Post'
        verbose_name_plural = 'Posts'
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['slug']),
        ]
    
    # Methods
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        from django.urls import reverse
        return reverse('blog:detail', kwargs={'slug': self.slug})
    
    def get_excerpt(self):
        if self.excerpt:
            return self.excerpt
        return self.content[:200] + '...'
    
    def increment_views(self):
        self.views += 1
        self.save()
```

৭১.২.2 Model-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.db import models
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model Module ইম্পোর্ট করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
django.db মডিউল থেকে models ইম্পোর্ট করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Model তৈরি করা যেত না।

───────────
Word 1: from django.db
━━━━━━━━━━━━━━━━━━━
অর্থ: Django Database Module
উদ্দেশ্য: Database-সম্পর্কিত Classes এবং Functions

───────────
Word 2: import models
━━━━━━━━━━━━━━━━━━━
অর্থ: Models Module
উদ্দেশ্য: Model তৈরি করার জন্য Classes

───────────
Line 3: class Post(models.Model):
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model Class তৈরি করার জন্য।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Model তৈরি করার জন্য

───────────
Word 2: Post
━━━━━━━━━━━━━
অর্থ: Model Name
উদ্দেশ্য: Model শনাক্ত করার জন্য
Grammar: PascalCase

───────────
Word 3: models.Model
━━━━━━━━━━━━━━━━━━━
অর্থ: Base Model Class
উদ্দেশ্য: Django Model থেকে Inheritance নেওয়ার জন্য

───────────
Line 5: title = models.CharField(max_length=200)
────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title Field তৈরি করার জন্য।

───────────
Word 1: title
━━━━━━━━━━━━━━━
অর্থ: Field Name
উদ্দেশ্য: ডেটাবেস কলামের নাম

───────────
Word 2: models.CharField
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Character Field
উদ্দেশ্য: String Type Field
SQL: VARCHAR(200)

───────────
Word 3: max_length=200
━━━━━━━━━━━━━━━━━━━
অর্থ: Maximum Length
উদ্দেশ্য: সর্বোচ্চ অক্ষর সংখ্যা

───────────
Line 6: slug = models.SlugField(unique=True)
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug Field তৈরি করার জন্য।

───────────
Word 1: models.SlugField
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Slug Field
উদ্দেশ্য: URL-বান্ধব স্ট্রিং

───────────
Word 2: unique=True
━━━━━━━━━━━━━━━━━━━
অর্থ: Unique Constraint
উদ্দেশ্য: মান অনন্য হতে হবে

───────────
Line 7: content = models.TextField()
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Content Field তৈরি করার জন্য।

───────────
Word 1: models.TextField
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Text Field
উদ্দেশ্য: Long Text
SQL: TEXT

───────────
Line 9: author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
─────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Foreign Key Relationship তৈরি করার জন্য।

───────────
Word 1: models.ForeignKey
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Foreign Key
উদ্দেশ্য: One-to-Many Relationship

───────────
Word 2: 'auth.User'
━━━━━━━━━━━━━━━━━━━
অর্থ: Related Model
উদ্দেশ্য: কোন Model-এর সাথে সম্পর্ক

───────────
Word 3: on_delete=models.CASCADE
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Delete Behavior
উদ্দেশ্য: Parent ডিলিট হলে Child ডিলিট হবে

───────────
Line 10: tags = models.ManyToManyField('Tag', blank=True)
─────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Many-to-Many Relationship তৈরি করার জন্য।

───────────
Word 1: models.ManyToManyField
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Many-to-Many Field
উদ্দেশ্য: Many-to-Many Relationship

───────────
Word 2: blank=True
━━━━━━━━━━━━━━━━━━━
অর্থ: Optional Field
উদ্দেশ্য: ফিল্ড খালি রাখা যায়

───────────
Line 14: class Meta:
───────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Meta Class তৈরি করার জন্য।

───────────
Word 1: class Meta
━━━━━━━━━━━━━━━━━━━
অর্থ: Meta Class
উদ্দেশ্য: Model-এর Metadata

───────────
Line 15: ordering = ['-created_at']
───────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Default Ordering নির্ধারণ করার জন্য।

───────────
Word 1: ordering
━━━━━━━━━━━━━━━━━
অর্থ: Ordering
উদ্দেশ্য: Object-এর ক্রম
Example: ['-created_at'] (নতুন থেকে পুরোনো)

───────────
Line 19: def str(self):
──────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String Representation নির্ধারণ করার জন্য।

───────────
Word 1: str
━━━━━━━━━━━━━━━━
অর্থ: String Method
উদ্দেশ্য: Object-এর String Representation

───────────
Line 20: return self.title
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title রিটার্ন করার জন্য।

───────────
Line 22: def get_absolute_url(self):
───────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Absolute URL Method তৈরি করার জন্য।

───────────
Word 1: get_absolute_url
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Get Absolute URL
উদ্দেশ্য: Object-এর URL

───────────
Line 23: from django.urls import reverse
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
reverse() ইম্পোর্ট করার জন্য।

───────────
Line 24: return reverse('blog:detail', kwargs={'slug': self.slug})
─────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Reverse করে রিটার্ন করার জন্য।

───────────
Line 27: def increment_views(self):
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
View Count Increment Method তৈরি করার জন্য。

───────────
Line 28: self.views += 1
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Views Count বাড়ানোর জন্য。

───────────
Line 29: self.save()
───────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Database-এ Save করার জন্য।

---

৭১.3 Model Field Types

৭১.৩.১ Common Field Types

Field Type Python Type SQL Type বিবরণ
CharField str VARCHAR ছোট টেক্সট
TextField str TEXT বড় টেক্সট
IntegerField int INTEGER পূর্ণসংখ্যা
FloatField float REAL দশমিক সংখ্যা
DecimalField Decimal DECIMAL নির্ভুল দশমিক
BooleanField bool BOOLEAN সত্য/মিথ্যা
DateField date DATE তারিখ
DateTimeField datetime DATETIME তারিখ ও সময়
TimeField time TIME সময়
EmailField str VARCHAR ইমেইল
URLField str VARCHAR URL
SlugField str VARCHAR Slug
FileField File VARCHAR ফাইল
ImageField Image VARCHAR ইমেজ
JSONField dict JSON JSON ডেটা
UUIDField UUID UUID UUID

৭১.৩.২ Field Types উদাহরণ

```python
# models.py
from django.db import models
import uuid

class Product(models.Model):
    # String Fields
    name = models.CharField(max_length=200)
    description = models.TextField()
    sku = models.CharField(max_length=50, unique=True)
    
    # Number Fields
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField(default=0)
    weight = models.FloatField(null=True, blank=True)
    
    # Boolean Field
    is_active = models.BooleanField(default=True)
    
    # Date/Time Fields
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    available_from = models.DateField(null=True, blank=True)
    
    # Email and URL
    contact_email = models.EmailField(blank=True)
    product_url = models.URLField(blank=True)
    
    # Slug
    slug = models.SlugField(unique=True)
    
    # File and Image
    brochure = models.FileField(upload_to='brochures/', blank=True)
    image = models.ImageField(upload_to='products/', blank=True, null=True)
    
    # JSON
    attributes = models.JSONField(default=dict, blank=True)
    
    # UUID
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
```

---

৭১.4 Model Field Options

৭১.৪.১ Common Field Options

Option বিবরণ উদাহরণ
null Database-এ NULL অনুমোদন null=True
blank Form-এ খালি অনুমোদন blank=True
default ডিফল্ট মান default=0
unique অনন্য হতে হবে unique=True
primary_key Primary Key primary_key=True
db_index Index তৈরি db_index=True
editable Editable editable=False
choices নির্দিষ্ট মান choices=STATUS_CHOICES
help_text সাহায্য টেক্সট help_text="Enter name"
verbose_name পড়ার মতো নাম verbose_name="Product Name"

৭১.৪.২ Field Options উদাহরণ

```python
# models.py
from django.db import models

class Student(models.Model):
    # Choices
    GENDER_CHOICES = [
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]
    
    STATUS_CHOICES = [
        ('active', 'Active'),
        ('inactive', 'Inactive'),
        ('suspended', 'Suspended'),
    ]
    
    # Fields with options
    name = models.CharField(
        max_length=100,
        help_text="Enter full name",
        verbose_name="Full Name"
    )
    
    email = models.EmailField(
        unique=True,
        blank=False,
        error_messages={
            'unique': "This email is already registered.",
        }
    )
    
    age = models.IntegerField(
        null=True,
        blank=True,
        db_index=True
    )
    
    gender = models.CharField(
        max_length=1,
        choices=GENDER_CHOICES,
        default='O'
    )
    
    status = models.CharField(
        max_length=10,
        choices=STATUS_CHOICES,
        default='active'
    )
    
    enrolled_date = models.DateField(
        auto_now_add=True,
        editable=False
    )
    
    gpa = models.DecimalField(
        max_digits=3,
        decimal_places=2,
        default=0.00
    )
    
    # Primary key
    student_id = models.CharField(
        max_length=10,
        primary_key=True
    )
```

---

৭১.5 Model Meta Class

৭১.৫.১ Meta Options

Option বিবরণ উদাহরণ
ordering Default Ordering ordering = ['-created_at']
verbose_name Singular নাম verbose_name = 'Post'
verbose_name_plural Plural নাম verbose_name_plural = 'Posts'
db_table Database Table নাম db_table = 'blog_posts'
indexes Database Indexes indexes = [models.Index(fields=['title'])]
unique_together Unique Constraint unique_together = [['title', 'category']]
constraints Database Constraints constraints = [models.CheckConstraint(...)]

৭১.৫.২ Meta Class উদাহরণ

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    category = models.ForeignKey('Category', on_delete=models.CASCADE)
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        # Ordering
        ordering = ['-created_at']
        
        # Names
        verbose_name = 'Blog Post'
        verbose_name_plural = 'Blog Posts'
        
        # Database table name
        db_table = 'blog_posts'
        
        # Indexes
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['slug']),
            models.Index(fields=['category', 'is_published']),
        ]
        
        # Unique constraint
        unique_together = [
            ['title', 'category'],
        ]
        
        # Constraints
        constraints = [
            models.CheckConstraint(
                check=models.Q(is_published__in=[True, False]),
                name='valid_publish_status'
            ),
        ]
```

---

৭১.6 Model Methods

৭১.৬.১ Common Model Methods

```python
# models.py
from django.db import models
from django.urls import reverse

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    views = models.IntegerField(default=0)
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        """String representation."""
        return self.title
    
    def get_absolute_url(self):
        """Absolute URL."""
        return reverse('blog:detail', kwargs={'slug': self.slug})
    
    def get_excerpt(self, length=150):
        """Get excerpt from content."""
        if len(self.content) <= length:
            return self.content
        return self.content[:length].rsplit(' ', 1)[0] + '...'
    
    def increment_views(self):
        """Increment view count."""
        self.views += 1
        self.save(update_fields=['views'])
    
    def publish(self):
        """Publish the post."""
        self.is_published = True
        self.save()
    
    def unpublish(self):
        """Unpublish the post."""
        self.is_published = False
        self.save()
    
    @classmethod
    def get_published(cls):
        """Get all published posts."""
        return cls.objects.filter(is_published=True)
    
    @classmethod
    def get_recent(cls, limit=5):
        """Get recent posts."""
        return cls.objects.filter(is_published=True).order_by('-created_at')[:limit]
```

---

৭১.7 Model Managers

৭১.৭.১ Custom Manager

```python
# models.py
from django.db import models

class PublishedManager(models.Manager):
    """Custom manager for published posts."""
    
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)
    
    def recent(self, limit=5):
        return self.get_queryset().order_by('-created_at')[:limit]
    
    def by_category(self, category_slug):
        return self.get_queryset().filter(category__slug=category_slug)

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    # Default manager
    objects = models.Manager()
    
    # Custom manager
    published = PublishedManager()
    
    # Another custom manager
    draft = models.Manager()
    
    class Meta:
        # Override default manager
        default_manager_name = 'objects'
```

৭১.৭.২ Manager ব্যবহার

```python
# views.py
from .models import Post

# All posts
all_posts = Post.objects.all()

# Published posts
published_posts = Post.published.all()

# Recent published posts
recent_posts = Post.published.recent(limit=5)

# Published posts by category
category_posts = Post.published.by_category('python')

# Draft posts
draft_posts = Post.draft.filter(is_published=False)
```

---

৭১.8 Model Inheritance

৭১.৮.১ Abstract Model

```python
# models.py
from django.db import models

class TimeStampedModel(models.Model):
    """
    Abstract model with created_at and updated_at.
    """
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True

class Post(TimeStampedModel):
    title = models.CharField(max_length=200)
    content = models.TextField()
    # created_at and updated_at inherited

class Comment(TimeStampedModel):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    content = models.TextField()
    # created_at and updated_at inherited
```

৭১.৮.২ Multi-table Inheritance

```python
# models.py
from django.db import models

class Person(models.Model):
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)
    email = models.EmailField()
    
    def get_full_name(self):
        return f"{self.first_name} {self.last_name}"

class Student(Person):
    student_id = models.CharField(max_length=20, unique=True)
    gpa = models.DecimalField(max_digits=3, decimal_places=2)

class Teacher(Person):
    employee_id = models.CharField(max_length=20, unique=True)
    department = models.CharField(max_length=100)
```

---

৭১.9 Model Relationships

৭১.৯.১ One-to-One Relationship

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True)
    phone = models.CharField(max_length=15, blank=True)
    address = models.TextField(blank=True)
    
    def __str__(self):
        return f"{self.user.username}'s Profile"
```

৭১.৯.২ One-to-Many Relationship

```python
# models.py
from django.db import models

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name='posts')
    # category.posts.all() - reverse relation

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name='comments')
    content = models.TextField()
    # post.comments.all() - reverse relation
```

৭১.৯.৩ Many-to-Many Relationship

```python
# models.py
from django.db import models

class Tag(models.Model):
    name = models.CharField(max_length=50)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    tags = models.ManyToManyField(Tag, related_name='posts', blank=True)
    # post.tags.all() - forward relation
    # tag.posts.all() - reverse relation
```

৭১.৯.৪ Self-Referential Relationship

```python
# models.py
from django.db import models

class Employee(models.Model):
    name = models.CharField(max_length=100)
    manager = models.ForeignKey(
        'self',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='subordinates'
    )
    
    def __str__(self):
        return self.name

class Comment(models.Model):
    content = models.TextField()
    parent = models.ForeignKey(
        'self',
        on_delete=models.CASCADE,
        null=True,
        blank=True,
        related_name='replies'
    )
    # comment.replies.all() - child comments
    # comment.parent - parent comment
```

---

৭১.10 Model-এর ব্যবহারিক উদাহরণ

৭১.১০.১ Complete Blog Models

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.urls import reverse
from django.utils.text import slugify

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['name']
        verbose_name_plural = 'Categories'
    
    def __str__(self):
        return self.name
    
    def get_absolute_url(self):
        return reverse('blog:category', kwargs={'slug': self.slug})
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Tag(models.Model):
    name = models.CharField(max_length=50)
    slug = models.SlugField(unique=True)
    
    class Meta:
        ordering = ['name']
    
    def __str__(self):
        return self.name
    
    def get_absolute_url(self):
        return reverse('blog:tag', kwargs={'slug': self.slug})
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    excerpt = models.TextField(blank=True)
    image = models.ImageField(upload_to='posts/', blank=True, null=True)
    author = models.ForeignKey(User, on_delete=models.CASCADE, related_name='posts')
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True, related_name='posts')
    tags = models.ManyToManyField(Tag, blank=True, related_name='posts')
    is_published = models.BooleanField(default=False)
    is_featured = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['slug']),
            models.Index(fields=['author', 'is_published']),
        ]
    
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('blog:detail', kwargs={'slug': self.slug})
    
    def get_excerpt(self, length=150):
        if self.excerpt:
            return self.excerpt
        if len(self.content) <= length:
            return self.content
        return self.content[:length].rsplit(' ', 1)[0] + '...'
    
    def increment_views(self):
        self.views += 1
        self.save(update_fields=['views'])
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name='comments')
    author = models.ForeignKey(User, on_delete=models.CASCADE, related_name='comments')
    content = models.TextField()
    is_approved = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['created_at']
    
    def __str__(self):
        return f"Comment by {self.author.username} on {self.post.title}"
    
    def approve(self):
        self.is_approved = True
        self.save()
```

---

───────────

📝 সারাংশ (Summary)

· Model ডেটাবেস টেবিলের Python সংস্করণ
· Field Types ডেটাবেস কলামের টাইপ নির্ধারণ করে
· Field Options ফিল্ডের বিশেষ বৈশিষ্ট্য নির্ধারণ করে
· Meta Class Model-এর Metadata
· Methods ডেটা প্রসেসিং
· Managers Custom Queryset
· Relationships OneToOne, ForeignKey, ManyToMany

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
null=True এবং blank=True গুলিয়ে ফেলা null ডেটাবেসের জন্য, blank ফর্মের জন্য
__str__() ভুলে যাওয়া Admin-এ দেখানোর জন্য প্রয়োজন
save() ভুলে যাওয়া Data Save করতে হয়
related_name ভুলে যাওয়া Reverse Relation-এর জন্য প্রয়োজন

---

💡 পেশাদার টিপস (Professional Tips)

১. __str__() Implement করুন: Admin-এ Object দেখানোর জন্য।

```python
def __str__(self):
    return self.title
```

২. get_absolute_url() Implement করুন: Model-এর URL-এর জন্য।

```python
def get_absolute_url(self):
    return reverse('blog:detail', kwargs={'slug': self.slug})
```

৩. Custom Managers ব্যবহার করুন: Common Queries-এর জন্য।

```python
published = PublishedManager()
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি Post Model তৈরি করুন।

২. __str__() Method Implement করুন।

৩. get_absolute_url() Method Implement করুন।

৪. Meta Class ব্যবহার করে Ordering সেট করুন।

৫. ForeignKey এবং ManyToManyField যোগ করুন。

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Models

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.urls import reverse
from django.utils.text import slugify

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name
    
    def get_absolute_url(self):
        return reverse('blog:category', kwargs={'slug': self.slug})

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']
    
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('blog:detail', kwargs={'slug': self.slug})
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Models:

```python
# courses/models.py
from django.db import models
from django.contrib.auth.models import User
from django.urls import reverse
from django.utils.text import slugify

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    
    def __str__(self):
        return self.name
    
    def get_absolute_url(self):
        return reverse('courses:category', kwargs={'slug': self.slug})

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
    level = models.CharField(max_length=20, choices=LEVEL_CHOICES, default='beginner')
    category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name='courses')
    teacher = models.ForeignKey(User, on_delete=models.CASCADE, related_name='courses')
    image = models.ImageField(upload_to='courses/', blank=True, null=True)
    is_active = models.BooleanField(default=True)
    enrollment_count = models.IntegerField(default=0)
    rating = models.FloatField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['-created_at']
    
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('courses:detail', kwargs={'slug': self.slug})
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)

class Lesson(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='lessons')
    title = models.CharField(max_length=200)
    content = models.TextField()
    video_url = models.URLField(blank=True)
    duration = models.IntegerField(default=0)  # minutes
    order = models.IntegerField(default=0)
    is_free = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['order']
    
    def __str__(self):
        return f"{self.course.title} - {self.title}"
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Model কী?

উত্তর: Model হলো Django অ্যাপ্লিকেশনের ডেটা লেয়ার। এটি একটি Python Class যা ডেটাবেস টেবিলকে প্রতিনিধিত্ব করে।

---

প্রশ্ন ২: null=True এবং blank=True-এর মধ্যে পার্থক্য কী?

উত্তর: null=True ডেটাবেসে NULL অনুমোদন করে, blank=True ফর্মে খালি অনুমোদন করে।

---

প্রশ্ন ৩: Meta Class কী?

উত্তর: Meta Class Model-এর Metadata ধারণ করে। যেমন: ordering, verbose_name, db_table।

---

প্রশ্ন ৪: __str__() Method কী?

উত্তর: __str__() Object-এর String Representation রিটার্ন করে। Admin-এ Object দেখানোর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৫: get_absolute_url() কী?

উত্তর: get_absolute_url() Object-এর Absolute URL রিটার্ন করে। Template-এ এবং Redirect-এর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৬: Custom Manager কী?

উত্তর: Custom Manager হলো Custom Queryset তৈরি করার উপায়। Common Queries-এর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৭: Model Relationships কী কী?

উত্তর: OneToOneField, ForeignKey (One-to-Many), ManyToManyField।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 71 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই