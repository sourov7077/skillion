অধ্যায় ৭৫: Model Relationships (ForeignKey)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Model Field Options সম্পর্কে বিস্তারিত জানলাম। এখন Model Relationships (মডেল রিলেশনশিপ) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। বিশেষ করে ForeignKey (ফরেনকী) সম্পর্কে। ForeignKey হলো Django-র সবচেয়ে গুরুত্বপূর্ণ Relationship Field যা One-to-Many সম্পর্ক তৈরি করে। এই অধ্যায়ে আমরা ForeignKey-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• ForeignKey কী এবং কেন এটি দরকার
• ForeignKey Syntax
• on_delete Options
• related_name
• related_query_name
• limit_choices_to
• db_constraint
• ForeignKey Methods
• Reverse Relations
• ForeignKey-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭৫.১ ForeignKey কী?

৭৫.১.১ ForeignKey-এর সংজ্ঞা

ForeignKey (ফরেনকী) হলো Django-র একটি Relationship Field যা One-to-Many (এক-থেকে-অনেক) সম্পর্ক তৈরি করে। এটি একটি Model-কে অন্য Model-এর সাথে সংযুক্ত করে, যেখানে একটি Parent Model-এর একাধিক Child Model থাকতে পারে।

সহজ ভাষায়: ForeignKey হলো সংযোগ স্থাপনকারী—একটি Model কে অন্য Model-এর সাথে সম্পর্কিত করে। যেমন: একটি Post (Parent) এর একাধিক Comment (Child) থাকতে পারে।

৭৫.১.2 ForeignKey-এর সাদৃশ্য (Analogy)

ForeignKey বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরি চালান। প্রতিটি বই (Book) একটি ক্যাটাগরি (Category) এর অধীনে থাকে। একটি ক্যাটাগরিতে অনেক বই থাকতে পারে, কিন্তু একটি বই শুধু একটি ক্যাটাগরির অধীনে থাকে।

ForeignKey ঠিক তেমনই—এটি এক-থেকে-অনেক সম্পর্ক তৈরি করে।

৭৫.১.3 ForeignKey-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
One-to-Many এক Parent → অনেক Child
Database Column Parent ID সংরক্ষণ করে
Index স্বয়ংক্রিয় Index তৈরি করে
Reverse Relation related_name দিয়ে Reverse Access
Cascade on_delete দিয়ে Delete Behavior

---

৭৫.2 ForeignKey Syntax

৭৫.২.১ Basic Syntax

```python
# models.py
from django.db import models

class Category(models.Model):
    name = models.CharField(max_length=100)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    # ForeignKey
    category = models.ForeignKey(
        Category,          # Related Model
        on_delete=models.CASCADE,  # Delete Behavior
    )
```

৭৫.২.2 ForeignKey-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.db import models
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model Module ইম্পোর্ট করার জন্য।

───────────
Lines 3-6: class Category(models.Model):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Model তৈরি করার জন্য।

───────────
Lines 8-10: class Post(models.Model):
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Child Model তৈরি করার জন্য।

───────────
Line 11: category = models.ForeignKey(Category, on_delete=models.CASCADE)
─────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
ForeignKey Relationship তৈরি করার জন্য।

───────────
Word 1: category
━━━━━━━━━━━━━━━━━
অর্থ: Field Name
উদ্দেশ্য: ForeignKey Field-এর নাম

───────────
Word 2: models.ForeignKey
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Foreign Key Field
উদ্দেশ্য: One-to-Many Relationship

───────────
Word 3: Category
━━━━━━━━━━━━━━━━━
অর্থ: Related Model
উদ্দেশ্য: কোন Model-এর সাথে সম্পর্ক

───────────
Word 4: on_delete=models.CASCADE
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Delete Behavior
উদ্দেশ্য: Parent ডিলিট হলে Child ডিলিট হবে

───────────
SQL Generated:

```sql
CREATE TABLE posts (
    id INTEGER PRIMARY KEY,
    title VARCHAR(200),
    content TEXT,
    category_id INTEGER REFERENCES categories(id)
);
```

---

৭৫.3 on_delete Options

৭৫.৩.১ CASCADE

CASCADE Parent ডিলিট হলে Child-ও ডিলিট হয়।

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE
    )
    # Category deleted → All posts in that category deleted
```

৭৫.৩.২ PROTECT

PROTECT Parent ডিলিট হতে দেয় না যদি Child থাকে।

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.PROTECT
    )
    # Category with posts cannot be deleted
    # Raises ProtectedError
```

৭৫.৩.৩ SET_NULL

SET_NULL Parent ডিলিট হলে Child-এর ForeignKey NULL হয়।

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True
    )
    # Category deleted → posts.category becomes NULL
```

৭৫.৩.৪ SET_DEFAULT

SET_DEFAULT Parent ডিলিট হলে Child-এর ForeignKey Default Value হয়।

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_DEFAULT,
        default=1  # Default category ID
    )
    # Category deleted → posts.category becomes default
```

৭৫.৩.৫ SET()

SET() Parent ডিলিট হলে Child-এর ForeignKey নির্দিষ্ট মান হয়।

```python
def get_default_category():
    return Category.objects.get_or_create(name='Uncategorized')[0]

class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.SET(get_default_category)
    )
    # Category deleted → posts.category becomes result of function
```

৭৫.৩.৬ DO_NOTHING

DO_NOTHING Parent ডিলিট হলে কিছুই করে না (Database Integrity Error হতে পারে)।

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.DO_NOTHING
    )
    # Category deleted → Database error (foreign key violation)
```

৭৫.৩.৭ RESTRICT

RESTRICT PROTECT-এর মতো, কিন্তু Different Error।

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.RESTRICT
    )
    # Category with posts cannot be deleted
```

৭৫.৩.৮ on_delete Options Comparison

Option Behavior Use Case
CASCADE Parent deleted → Child deleted Dependent data
PROTECT Parent cannot be deleted Important data
SET_NULL Parent deleted → Child NULL Optional relation
SET_DEFAULT Parent deleted → Child Default Default relation
SET() Parent deleted → Child Custom Custom relation
DO_NOTHING Nothing Rarely used
RESTRICT Parent cannot be deleted PROTECT alternative

---

৭৫.4 related_name

৭৫.৪.১ related_name কী?

related_name Reverse Relation-এর নাম (Name) নির্ধারণ করে। এটি Child থেকে Parent-এ যাওয়ার নাম।

```python
class Category(models.Model):
    name = models.CharField(max_length=100)

class Post(models.Model):
    title = models.CharField(max_length=200)
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        related_name='posts'  # Reverse relation name
    )

# Usage
category = Category.objects.get(id=1)
posts = category.posts.all()  # All posts in this category
```

৭৫.৪.২ related_name-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name='posts')
───────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Reverse Relation Name সেট করার জন্য।

───────────
Word 1: related_name='posts'
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Reverse Relation Name
উদ্দেশ্য: Category থেকে Post-এ যাওয়ার নাম
Default: post_set (modelname_set)

───────────
Usage:

```python
# With related_name
category = Category.objects.get(id=1)
posts = category.posts.all()  # ✅ Clean

# Without related_name (default)
category = Category.objects.get(id=1)
posts = category.post_set.all()  # ✅ Also works
```

৭৫.৪.3 related_name with Multiple ForeignKeys

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    
    # Multiple ForeignKeys to same model
    author = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='authored_posts'
    )
    reviewer = models.ForeignKey(
        User,
        on_delete=models.SET_NULL,
        null=True,
        related_name='reviewed_posts'
    )

# Usage
user = User.objects.get(id=1)
authored = user.authored_posts.all()  # Posts written by user
reviewed = user.reviewed_posts.all()  # Posts reviewed by user
```

৭৫.৪.4 related_query_name

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        related_name='posts',
        related_query_name='post'  # For filtering
    )

# Usage
posts = Post.objects.filter(post__name='Python')  # Using related_query_name
posts = Category.objects.filter(post__title__icontains='Django')  # Filter by post
```

---

৭৫.5 limit_choices_to

৭৫.৫.১ limit_choices_to কী?

limit_choices_to ForeignKey-এ উপলব্ধ চয়েস (Available Choices) সীমাবদ্ধ করে।

```python
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=100)
    is_active = models.BooleanField(default=True)

class Order(models.Model):
    product = models.ForeignKey(
        Product,
        on_delete=models.CASCADE,
        limit_choices_to={'is_active': True}  # Only active products
    )

# Usage
# In form/admin, only active products will be shown
```

৭৫.৫.২ Complex limit_choices_to

```python
from django.db import models

class Category(models.Model):
    name = models.CharField(max_length=100)
    is_active = models.BooleanField(default=True)

class SubCategory(models.Model):
    name = models.CharField(max_length=100)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    is_active = models.BooleanField(default=True)

class Product(models.Model):
    name = models.CharField(max_length=100)
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        limit_choices_to={'is_active': True}
    )
    subcategory = models.ForeignKey(
        SubCategory,
        on_delete=models.CASCADE,
        limit_choices_to={
            'is_active': True,
            'category__is_active': True
        }
    )
```

---

৭৫.6 db_constraint

৭৫.৬.১ db_constraint কী?

db_constraint Database-এ Foreign Key Constraint তৈরি হবে কিনা তা নির্ধারণ করে।

```python
class Post(models.Model):
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True,
        db_constraint=False  # No database foreign key constraint
    )
```

---

৭৫.7 ForeignKey Methods

৭৫.৭.১ Forward Methods

```python
# Get related object
post = Post.objects.get(id=1)
category = post.category  # Get category

# Set related object
post.category = category  # Set category
post.save()

# Remove relation (set to NULL)
post.category = None
post.save()
```

৭৫.৭.২ Reverse Methods

```python
# Get all related objects
category = Category.objects.get(id=1)
posts = category.posts.all()  # All posts

# Create related object
category.posts.create(
    title='New Post',
    content='Content'
)

# Add existing object
post = Post.objects.get(id=2)
category.posts.add(post)  # Not for ForeignKey (works for ManyToMany)

# Remove related object
category.posts.remove(post)  # Not for ForeignKey

# Clear all related objects
category.posts.clear()  # Not for ForeignKey
```

---

৭৫.8 Reverse Relations

৭৫.৮.১ Reverse Relation Example

```python
# models.py
class Category(models.Model):
    name = models.CharField(max_length=100)

class Post(models.Model):
    title = models.CharField(max_length=200)
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        related_name='posts'
    )

# views.py
def category_detail(request, category_id):
    category = get_object_or_404(Category, id=category_id)
    
    # Reverse relation
    posts = category.posts.all()  # All posts in this category
    post_count = category.posts.count()
    published_posts = category.posts.filter(is_published=True)
    recent_posts = category.posts.order_by('-created_at')[:5]
    
    return render(request, 'category_detail.html', {
        'category': category,
        'posts': posts,
        'post_count': post_count,
        'published_posts': published_posts,
        'recent_posts': recent_posts,
    })
```

৭৫.৮.2 Prefetch Related Data

```python
# Without prefetch (N+1 queries)
categories = Category.objects.all()
for category in categories:
    posts = category.posts.all()  # Query each time

# With prefetch (2 queries)
categories = Category.objects.prefetch_related('posts').all()
for category in categories:
    posts = category.posts.all()  # Already prefetched
```

---

৭৫.9 ForeignKey-এর ব্যবহারিক উদাহরণ

৭৫.৯.১ Complete Blog with ForeignKey

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.utils.text import slugify

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.name
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Author(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    website = models.URLField(blank=True)
    avatar = models.ImageField(upload_to='authors/', blank=True)
    
    def __str__(self):
        return self.user.username

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    
    # ForeignKey relationships
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True,
        related_name='posts'
    )
    
    author = models.ForeignKey(
        Author,
        on_delete=models.CASCADE,
        related_name='posts'
    )
    
    # Status
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return self.title
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)

class Comment(models.Model):
    post = models.ForeignKey(
        Post,
        on_delete=models.CASCADE,
        related_name='comments'
    )
    author = models.ForeignKey(
        Author,
        on_delete=models.CASCADE,
        related_name='comments'
    )
    content = models.TextField()
    is_approved = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"Comment by {self.author} on {self.post}"
```

৭৫.৯.२ View with ForeignKey

```python
# views.py
from django.shortcuts import render, get_object_or_404
from django.db.models import Count, Q
from .models import Category, Post, Comment

def blog_home(request):
    # Get all categories with post count
    categories = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    )
    
    # Get recent posts with author and category
    recent_posts = Post.objects.filter(
        is_published=True
    ).select_related('author', 'category').order_by('-created_at')[:5]
    
    return render(request, 'blog/home.html', {
        'categories': categories,
        'recent_posts': recent_posts,
    })

def category_detail(request, slug):
    category = get_object_or_404(Category, slug=slug)
    
    # Get posts in this category
    posts = category.posts.filter(is_published=True).order_by('-created_at')
    
    # Get category with post count
    category_detail = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    ).get(id=category.id)
    
    return render(request, 'blog/category_detail.html', {
        'category': category_detail,
        'posts': posts,
    })

def post_detail(request, slug):
    post = get_object_or_404(
        Post,
        slug=slug,
        is_published=True
    )
    
    # Get comments for this post
    comments = post.comments.filter(is_approved=True).order_by('created_at')
    
    # Get related posts (same category, different post)
    related_posts = Post.objects.filter(
        category=post.category,
        is_published=True
    ).exclude(id=post.id)[:5]
    
    # Get author's other posts
    author_posts = post.author.posts.filter(
        is_published=True
    ).exclude(id=post.id)[:3]
    
    return render(request, 'blog/post_detail.html', {
        'post': post,
        'comments': comments,
        'related_posts': related_posts,
        'author_posts': author_posts,
    })
```

---

───────────

📝 সারাংশ (Summary)

· ForeignKey One-to-Many Relationship তৈরি করে
· on_delete Parent ডিলিট হলে কী হবে তা নির্ধারণ করে
· CASCADE Parent ডিলিট হলে Child ডিলিট হয়
· PROTECT Parent ডিলিট হতে দেয় না
· SET_NULL Parent ডিলিট হলে Child NULL হয়
· related_name Reverse Relation-এর নাম
· related_query_name Filtering-এর জন্য নাম
· limit_choices_to Available Choices সীমাবদ্ধ করে
· db_constraint Database Constraint তৈরি করবে কিনা

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
on_delete ভুলে যাওয়া সব ForeignKey-এ on_delete দিন
related_name ভুলে যাওয়া নামের সংঘর্ষ এড়াতে দিন
N+1 Query select_related()/prefetch_related() ব্যবহার করুন
SET_NULL-এ null=True ভুলে যাওয়া null=True দিতে হবে

---

💡 পেশাদার টিপস (Professional Tips)

১. সব ForeignKey-এ on_delete দিন: প্রয়োজন অনুযায়ী CASCADE, SET_NULL, PROTECT ব্যবহার করুন।

```python
category = models.ForeignKey(Category, on_delete=models.CASCADE)
```

২. related_name ব্যবহার করুন: Reverse Relation-এর জন্য।

```python
category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name='posts')
```

৩. select_related() ব্যবহার করুন: ForeignKey Query Optimization-এর জন্য।

```python
posts = Post.objects.select_related('author', 'category').all()
```

---

🏋️ ব্যায়াম (Exercises)

১. Category এবং Post Model তৈরি করুন (ForeignKey)।

২. on_delete=CASCADE ব্যবহার করুন।

৩. related_name ব্যবহার করুন।

৪. Reverse Relation ব্যবহার করে Category থেকে Post দেখান।

৫. select_related() ব্যবহার করে Query Optimize করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog with ForeignKey

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        related_name='posts'
    )
    author = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='posts'
    )
    created_at = models.DateTimeField(auto_now_add=True)

# views.py
def category_detail(request, category_id):
    category = get_object_or_404(Category, id=category_id)
    posts = category.posts.all().order_by('-created_at')
    return render(request, 'category.html', {'category': category, 'posts': posts})

def author_detail(request, author_id):
    author = get_object_or_404(User, id=author_id)
    posts = author.posts.all().order_by('-created_at')
    return render(request, 'author.html', {'author': author, 'posts': posts})
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ ForeignKey:

```python
# courses/models.py
from django.db import models
from django.contrib.auth.models import User

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Course(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    
    # ForeignKey relationships
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True,
        related_name='courses'
    )
    
    teacher = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='taught_courses'
    )
    
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)

class Enrollment(models.Model):
    student = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='enrollments'
    )
    course = models.ForeignKey(
        Course,
        on_delete=models.CASCADE,
        related_name='enrollments'
    )
    enrolled_at = models.DateTimeField(auto_now_add=True)
    is_completed = models.BooleanField(default=False)
    
    class Meta:
        unique_together = [['student', 'course']]

class Lesson(models.Model):
    course = models.ForeignKey(
        Course,
        on_delete=models.CASCADE,
        related_name='lessons'
    )
    title = models.CharField(max_length=200)
    content = models.TextField()
    order = models.IntegerField(default=0)
    
    class Meta:
        ordering = ['order']
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: ForeignKey কী?

উত্তর: ForeignKey হলো Django-র একটি Relationship Field যা One-to-Many সম্পর্ক তৈরি করে। একটি Parent Model-এর একাধিক Child Model থাকতে পারে।

---

প্রশ্ন ২: on_delete Options কী কী?

উত্তর: CASCADE, PROTECT, SET_NULL, SET_DEFAULT, SET(), DO_NOTHING, RESTRICT।

---

প্রশ্ন ৩: CASCADE এবং SET_NULL-এর মধ্যে পার্থক্য কী?

উত্তর: CASCADE Parent ডিলিট হলে Child ডিলিট করে, SET_NULL Parent ডিলিট হলে Child-এর ForeignKey NULL করে।

---

প্রশ্ন ৪: related_name কী?

উত্তর: related_name Reverse Relation-এর নাম নির্ধারণ করে। Child থেকে Parent-এ যাওয়ার নাম।

---

প্রশ্ন ৫: select_related() কী করে?

উত্তর: select_related() ForeignKey Query Optimization-এর জন্য JOIN ব্যবহার করে, N+1 Query Problem সমাধান করে।

---

প্রশ্ন ৬: limit_choices_to কী?

উত্তর: limit_choices_to ForeignKey-এ উপলব্ধ চয়েস সীমাবদ্ধ করে। Form/Admin-এ শুধু নির্দিষ্ট চয়েস দেখায়।

---

প্রশ্ন ৭: db_constraint কী?

উত্তর: db_constraint Database-এ Foreign Key Constraint তৈরি হবে কিনা তা নির্ধারণ করে। db_constraint=False দিলে Constraint তৈরি হয় না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 75 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই