অধ্যায় ৮৮: QuerySet Methods (update, delete)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে count এবং exists সম্পর্কে বিস্তারিত জানলাম। এখন QuerySet Methods - update, delete সম্পর্কে অত্যন্ত বিস্তারিত জানবো। এই দুটি মেথড বাল্ক অপারেশন (Bulk Operations) এর জন্য ব্যবহৃত হয়—এগুলি একসাথে একাধিক রেকর্ড আপডেট (Update) এবং ডিলিট (Delete) করে। এই অধ্যায়ে আমরা প্রতিটি মেথডের প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• update() মেথড
• delete() মেথড
• update() with F expressions
• update() with filters
• bulk_update()
• delete() with cascade
• Soft Delete
• Performance Considerations
• Common Mistakes

───────────

৮৮.১ update() মেথড

৮৮.১.১ update() কী?

update() হলো Django ORM-এর একটি মেথড যা একাধিক রেকর্ড (Multiple Records) একসাথে আপডেট (Update) করে। এটি UPDATE SQL Query চালায় এবং আপডেট করা রেকর্ডের সংখ্যা রিটার্ন করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    status = models.CharField(max_length=10, default='draft')
    created_at = models.DateTimeField(auto_now_add=True)

# Basic update
updated_count = Post.objects.update(is_published=True)
# Output: 10 (number of updated records)
# SQL: UPDATE posts SET is_published = 1;

# Update with filter
updated_count = Post.objects.filter(status='draft').update(is_published=False)
# SQL: UPDATE posts SET is_published = 0 WHERE status = 'draft';

# Update with multiple fields
updated_count = Post.objects.filter(views__lt=10).update(
    is_published=False,
    status='archived'
)
# SQL: UPDATE posts SET is_published = 0, status = 'archived' WHERE views < 10;

# Update with F expressions
from django.db.models import F
updated_count = Post.objects.all().update(views=F('views') + 1)
# SQL: UPDATE posts SET views = views + 1;

# Update with F expressions multiple fields
updated_count = Post.objects.all().update(
    views=F('views') + 1,
    popularity=F('views') * 2
)
```

৮৮.১.2 update() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: updated_count = Post.objects.update(is_published=True)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সব Post-কে Published করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
UPDATE posts SET is_published = 1 Query চালায় এবং আপডেট করা রেকর্ড সংখ্যা রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
প্রতিটি Post আলাদাভাবে Save করতে হতো (ধীর)।

───────────
Word 1: update
━━━━━━━━━━━━━━━
অর্থ: আপডেট
উদ্দেশ্য: একাধিক রেকর্ড আপডেট করা
Returns: Integer (আপডেট করা রেকর্ড সংখ্যা)
SQL: UPDATE

───────────
SQL Generated:

```sql
UPDATE posts SET is_published = 1;
```

───────────
Line: updated_count = Post.objects.filter(status='draft').update(is_published=False)
──────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Draft Post-গুলো Unpublish করার জন্য।

───────────
SQL Generated:

```sql
UPDATE posts SET is_published = 0 WHERE status = 'draft';
```

───────────
Line: updated_count = Post.objects.all().update(views=F('views') + 1)
─────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সব Post-এর Views ১ করে বাড়ানোর জন্য।

───────────
Word 1: F('views') + 1
━━━━━━━━━━━━━━━━━━━━━
অর্থ: F Expression
উদ্দেশ্য: বর্তমান মানের সাথে যোগ করা
SQL: views = views + 1

───────────
SQL Generated:

```sql
UPDATE posts SET views = views + 1;
```

৮৮.১.3 update() with Multiple Fields

```python
# Update multiple fields
updated_count = Post.objects.filter(
    is_published=False
).update(
    is_published=True,
    status='published',
    published_at=timezone.now()
)
# SQL: UPDATE posts SET is_published = 1, status = 'published', published_at = '2024-01-01 10:00:00'
#      WHERE is_published = 0;

# Update with conditional values
from django.db.models import Case, When, Value, CharField

updated_count = Post.objects.all().update(
    status=Case(
        When(views__gte=1000, then=Value('popular')),
        When(views__gte=100, then=Value('trending')),
        default=Value('normal'),
        output_field=CharField()
    )
)
# SQL: UPDATE posts SET status = CASE
#      WHEN views >= 1000 THEN 'popular'
#      WHEN views >= 100 THEN 'trending'
#      ELSE 'normal' END;

# Update with related field values
updated_count = Post.objects.filter(
    author__username='john'
).update(
    title=F('title') + ' (by John)'
)
# SQL: UPDATE posts SET title = CONCAT(title, ' (by John)')
#      WHERE author_id = (SELECT id FROM auth_user WHERE username = 'john');
```

৮৮.১.4 update() with F Expressions

```python
from django.db.models import F, Value
from django.db.models.functions import Concat

# Increment by 1
updated_count = Post.objects.all().update(views=F('views') + 1)
# SQL: UPDATE posts SET views = views + 1;

# Increment by 10
updated_count = Post.objects.all().update(views=F('views') + 10)
# SQL: UPDATE posts SET views = views + 10;

# Double the value
updated_count = Post.objects.all().update(views=F('views') * 2)
# SQL: UPDATE posts SET views = views * 2;

# Update multiple fields with F
updated_count = Post.objects.all().update(
    views=F('views') + 1,
    popularity=F('views') * 2
)
# SQL: UPDATE posts SET views = views + 1, popularity = views * 2;

# Concatenate string
updated_count = Post.objects.all().update(
    title=Concat(F('title'), Value(' - Updated'))
)
# SQL: UPDATE posts SET title = CONCAT(title, ' - Updated');

# Conditional F expression
updated_count = Post.objects.filter(
    views__gte=100
).update(
    status='popular',
    popularity=F('views') * 2
)
```

---

৮৮.2 delete() মেথড

৮৮.২.১ delete() কী?

delete() হলো Django ORM-এর একটি মেথড যা একাধিক রেকর্ড (Multiple Records) একসাথে ডিলিট (Delete) করে। এটি DELETE SQL Query চালায় এবং ডিলিট করা রেকর্ডের সংখ্যা রিটার্ন করে।

```python
# Basic delete
deleted_count = Post.objects.all().delete()
# Output: (10, {'blog.Post': 10})  # (total_deleted, {app.Model: count})
# SQL: DELETE FROM posts;

# Delete with filter
deleted_count = Post.objects.filter(status='archived').delete()
# SQL: DELETE FROM posts WHERE status = 'archived';

# Delete with cascade (ForeignKey)
category = Category.objects.get(id=1)
deleted_count = category.delete()
# Output: (5, {'blog.Post': 3, 'blog.Category': 1, 'blog.Comment': 2})
# Deletes category and all related posts and comments

# Delete with related objects
deleted_count = Post.objects.filter(
    author__is_active=False
).delete()
# Deletes posts of inactive authors
```

৮৮.২.2 delete() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: deleted_count = Post.objects.all().delete()
─────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সব Post ডিলিট করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
DELETE FROM posts Query চালায় এবং ডিলিট করা রেকর্ড সংখ্যা রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
প্রতিটি Post আলাদাভাবে Delete করতে হতো (ধীর)।

───────────
Word 1: delete
━━━━━━━━━━━━━━━
অর্থ: ডিলিট
উদ্দেশ্য: একাধিক রেকর্ড ডিলিট করা
Returns: Tuple (total_deleted, {app.Model: count})
SQL: DELETE

───────────
SQL Generated:

```sql
DELETE FROM posts;
```

───────────
Line: deleted_count = Post.objects.filter(status='archived').delete()
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Archived Post গুলো ডিলিট করার জন্য।

───────────
SQL Generated:

```sql
DELETE FROM posts WHERE status = 'archived';
```

───────────
Line: deleted_count = category.delete()
───────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Category এবং সম্পর্কিত সব ডেটা ডিলিট করার জন্য।

───────────
Output:

```python
(5, {'blog.Post': 3, 'blog.Category': 1, 'blog.Comment': 2})
# Total 5 objects deleted: 3 posts, 1 category, 2 comments
```

৮৮.২.3 delete() with Cascade

```python
# models.py
class Category(models.Model):
    name = models.CharField(max_length=100)

class Post(models.Model):
    title = models.CharField(max_length=200)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    content = models.TextField()

# Deleting category cascades to posts and comments
category = Category.objects.get(id=1)
deleted_count = category.delete()
# Output: (4, {'blog.Post': 2, 'blog.Category': 1, 'blog.Comment': 1})

# Deleting post cascades to comments
post = Post.objects.get(id=1)
deleted_count = post.delete()
# Output: (2, {'blog.Post': 1, 'blog.Comment': 1})

# Deleting with SET_NULL
class Post(models.Model):
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)

category = Category.objects.get(id=1)
deleted_count = category.delete()
# Category deleted, posts.category becomes NULL
```

---

৮৮.3 bulk_update()

৮৮.৩.१ bulk_update() কী?

bulk_update() হলো Django ORM-এর একটি মেথড যা একাধিক Object (Multiple Objects) একসাথে আপডেট করে। এটি update()-এর মতো কিন্তু Object List ব্যবহার করে।

```python
# bulk_update example
posts = Post.objects.filter(status='draft')
for post in posts:
    post.is_published = True
    post.status = 'published'

# Bulk update
updated_count = Post.objects.bulk_update(posts, ['is_published', 'status'])
# SQL: UPDATE posts SET is_published = 1, status = 'published' WHERE id IN (1,2,3,...);

# bulk_update with batch size
updated_count = Post.objects.bulk_update(posts, ['is_published', 'status'], batch_size=100)

# bulk_update with F expressions (not directly supported)
# Use update() for F expressions
```

---

৮৮.4 Soft Delete

৮৮.৪.१ Soft Delete Implementation

```python
from django.db import models
from django.utils import timezone

class SoftDeleteManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_deleted=False)

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    # Default manager (excludes deleted)
    objects = SoftDeleteManager()
    
    # Manager to get all objects (including deleted)
    all_objects = models.Manager()
    
    def soft_delete(self):
        """Soft delete the post."""
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def restore(self):
        """Restore soft-deleted post."""
        self.is_deleted = False
        self.deleted_at = None
        self.save()
    
    def hard_delete(self):
        """Permanently delete the post."""
        super().delete()
    
    @classmethod
    def get_deleted(cls):
        """Get all soft-deleted posts."""
        return cls.all_objects.filter(is_deleted=True)

# Usage
post = Post.objects.get(id=1)

# Soft delete
post.soft_delete()
# Post is now in deleted state

# Restore
post.restore()
# Post is now active

# Hard delete
post.hard_delete()
# Post is permanently deleted

# Get deleted posts
deleted_posts = Post.get_deleted()

# Get all posts (including deleted)
all_posts = Post.all_objects.all()
```

৮৮.৪.2 Soft Delete with Manager

```python
from django.db import models

class SoftDeleteManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_deleted=False)
    
    def deleted(self):
        """Get all soft-deleted objects."""
        return super().get_queryset().filter(is_deleted=True)
    
    def restore(self, ids):
        """Restore soft-deleted objects."""
        self.filter(id__in=ids).update(is_deleted=False, deleted_at=None)

class Post(models.Model):
    title = models.CharField(max_length=200)
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    objects = SoftDeleteManager()
    all_objects = models.Manager()
    
    def soft_delete(self):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def restore(self):
        self.is_deleted = False
        self.deleted_at = None
        self.save()

# Usage
# Soft delete multiple posts
posts = Post.objects.filter(status='archived')
for post in posts:
    post.soft_delete()

# Get deleted posts
deleted_posts = Post.objects.deleted()

# Restore multiple posts
Post.objects.restore([1, 2, 3])
```

---

৮৮.5 update() এবং delete()-এর ব্যবহারিক উদাহরণ

৮৮.৫.१ Complete Blog with update() and delete()

```python
# views.py
from django.db.models import F, Q
from django.shortcuts import render, redirect
from django.contrib import messages
from .models import Post, Category

def bulk_operations(request):
    # Update all draft posts to published
    draft_count = Post.objects.filter(status='draft').count()
    updated_count = Post.objects.filter(status='draft').update(
        status='published',
        published_at=timezone.now()
    )
    messages.success(request, f'{updated_count} posts published!')
    
    # Increment views for popular posts
    popular_count = Post.objects.filter(views__gte=100).count()
    updated_count = Post.objects.filter(views__gte=100).update(
        views=F('views') + 10
    )
    
    # Archive old posts
    old_date = timezone.now() - timedelta(days=365)
    archived_count = Post.objects.filter(
        created_at__lt=old_date,
        is_published=True
    ).update(
        status='archived',
        is_published=False
    )
    
    # Delete spam comments
    deleted_count = Comment.objects.filter(
        is_spam=True
    ).delete()
    
    # Soft delete inactive posts
    inactive_posts = Post.objects.filter(
        status='inactive'
    )
    for post in inactive_posts:
        post.soft_delete()
    
    return redirect('dashboard')

def cleanup(request):
    # Delete all archived posts older than 2 years
    old_date = timezone.now() - timedelta(days=730)
    deleted_count = Post.objects.filter(
        status='archived',
        created_at__lt=old_date
    ).delete()
    
    messages.success(request, f'{deleted_count[0]} posts permanently deleted!')
    return redirect('dashboard')

def category_cleanup(request, category_id):
    category = get_object_or_404(Category, id=category_id)
    
    # Check if category has posts
    if category.posts.exists():
        messages.error(request, 'Cannot delete category with posts!')
        return redirect('category_list')
    
    # Delete empty category
    category.delete()
    messages.success(request, 'Category deleted!')
    return redirect('category_list')
```

---

───────────

📝 সারাংশ (Summary)

· update() একাধিক রেকর্ড আপডেট করে
· delete() একাধিক রেকর্ড ডিলিট করে
· F expressions update()-এ ব্যবহার করা যায়
· bulk_update() Object List দিয়ে আপডেট করে
· Soft Delete is_deleted flag ব্যবহার করে
· Cascade সম্পর্কিত ডেটা ডিলিট করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
update() এর পরে save() update() save() প্রয়োজন নেই
delete() এর পরে restore() Soft Delete ব্যবহার করুন
bulk_update() ভুলে যাওয়া bulk_update() ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. update() ব্যবহার করুন: Bulk Update-এর জন্য।

```python
Post.objects.filter(status='draft').update(is_published=True)
```

২. F expressions ব্যবহার করুন: Atomic Update-এর জন্য।

```python
Post.objects.all().update(views=F('views') + 1)
```

৩. Soft Delete ব্যবহার করুন: Data Retention-এর জন্য।

```python
post.soft_delete()
```

---

🏋️ ব্যায়াম (Exercises)

১. update() ব্যবহার করে Published Post আপডেট করুন।

২. delete() ব্যবহার করে Archived Post ডিলিট করুন।

৩. F expressions ব্যবহার করে Views বাড়ান।

৪. Soft Delete Implement করুন।

৫. bulk_update() ব্যবহার করে Multiple Object আপডেট করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Bulk Operations

```python
# views.py
from django.db.models import F
from django.shortcuts import render
from .models import Post

def bulk_operations(request):
    # Bulk update
    updated = Post.objects.filter(status='draft').update(
        status='published',
        is_published=True
    )
    
    # Bulk increment
    incremented = Post.objects.filter(views__gte=100).update(
        views=F('views') + 10
    )
    
    # Bulk delete
    deleted = Post.objects.filter(status='archived').delete()
    
    return render(request, 'bulk.html', {
        'updated': updated,
        'incremented': incremented,
        'deleted': deleted,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ update and delete:

```python
# courses/views.py
from django.db.models import F, Q
from django.shortcuts import render, redirect
from django.contrib import messages
from .models import Course, Enrollment

def course_bulk(request):
    # Activate all draft courses
    activated = Course.objects.filter(is_active=False).update(
        is_active=True
    )
    
    # Increase price for popular courses
    updated = Course.objects.filter(
        enrollment_count__gte=100
    ).update(
        price=F('price') * 1.1  # 10% increase
    )
    
    # Archive inactive courses
    archived = Course.objects.filter(
        is_active=False,
        created_at__lt=timezone.now() - timedelta(days=365)
    ).update(
        status='archived'
    )
    
    # Delete old enrollments
    deleted = Enrollment.objects.filter(
        course__is_active=False,
        enrolled_at__lt=timezone.now() - timedelta(days=730)
    ).delete()
    
    messages.success(request, f'{activated} courses activated!')
    messages.success(request, f'{updated} courses price updated!')
    messages.success(request, f'{archived} courses archived!')
    
    return redirect('dashboard')
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: update() মেথড কী করে?

উত্তর: update() একাধিক রেকর্ড আপডেট করে। এটি UPDATE SQL Query চালায় এবং আপডেট করা রেকর্ড সংখ্যা রিটার্ন করে।

---

প্রশ্ন ২: delete() মেথড কী করে?

উত্তর: delete() একাধিক রেকর্ড ডিলিট করে। এটি DELETE SQL Query চালায় এবং ডিলিট করা রেকর্ড সংখ্যা রিটার্ন করে।

---

প্রশ্ন ৩: F expressions কী?

উত্তর: F expressions বর্তমান Field Value রেফারেন্স করে। যেমন: F('views') + 1।

---

প্রশ্ন ৪: bulk_update() কী?

উত্তর: bulk_update() Object List দিয়ে একাধিক রেকর্ড আপডেট করে। update()-এর মতো কিন্তু Object List ব্যবহার করে।

---

প্রশ্ন ৫: Soft Delete কী?

উত্তর: Soft Delete is_deleted flag ব্যবহার করে ডেটা লুকিয়ে রাখে। ডেটা মুছে দেয় না, শুধু inactive করে।

---

প্রশ্ন ৬: update() এবং save()-এর মধ্যে পারফরম্যান্স পার্থক্য কী?

উত্তর: update() অনেক দ্রুত (একটি Query), save() ধীর (প্রতিটি Object-এর জন্য একটি Query)।

---

প্রশ্ন ৭: delete() cascade কী?

উত্তর: delete() cascade ForeignKey-এর on_delete=CASCADE দিয়ে সম্পর্কিত ডেটাও ডিলিট করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 88 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই