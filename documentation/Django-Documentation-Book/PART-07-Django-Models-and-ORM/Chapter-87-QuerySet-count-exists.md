অধ্যায় ৮৭: QuerySet Methods (count, exists)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে values এবং values_list সম্পর্কে বিস্তারিত জানলাম। এখন QuerySet Methods - count, exists সম্পর্কে অত্যন্ত বিস্তারিত জানবো। এই দুটি মেথড ডেটা উপস্থিতি (Data Presence) এবং পরিমাণ (Quantity) সম্পর্কে তথ্য দেয়। এই অধ্যায়ে আমরা প্রতিটি মেথডের প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• count() মেথড
• exists() মেথড
• count() vs len()
• exists() vs count()
• count() with filter
• count() with distinct
• count() with annotate
• Performance Considerations
• Common Mistakes

───────────

৮৭.১ count() মেথড

৮৭.১.১ count() কী?

count() হলো Django ORM-এর একটি মেথড যা QuerySet-এ কতটি রেকর্ড (Number of Records) আছে তা রিটার্ন করে। এটি SQL-এর COUNT() ফাংশন ব্যবহার করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)

# Basic count
total_posts = Post.objects.count()
# Output: 10
# SQL: SELECT COUNT(*) FROM posts;

# Count with filter
published_posts = Post.objects.filter(is_published=True).count()
# Output: 7
# SQL: SELECT COUNT(*) FROM posts WHERE is_published = 1;

# Count with exclude
draft_posts = Post.objects.exclude(is_published=True).count()
# Output: 3
# SQL: SELECT COUNT(*) FROM posts WHERE NOT (is_published = 1);

# Count with related field
posts_with_comments = Post.objects.filter(comments__isnull=False).count()
# SQL: SELECT COUNT(*) FROM posts WHERE EXISTS (SELECT 1 FROM comments WHERE comments.post_id = posts.id);
```

৮৭.১.2 count() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: total_posts = Post.objects.count()
─────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
মোট Post সংখ্যা জানার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
SELECT COUNT(*) FROM posts Query চালায় এবং সংখ্যা রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
len() ব্যবহার করতে হতো, যা পুরো QuerySet লোড করত (Performance খারাপ)।

───────────
Word 1: count
━━━━━━━━━━━━━━
অর্থ: কাউন্ট
উদ্দেশ্য: রেকর্ড সংখ্যা গণনা করা
Returns: Integer
SQL: SELECT COUNT(*)

───────────
SQL Generated:

```sql
SELECT COUNT(*) FROM posts;
```

───────────
Line: published_posts = Post.objects.filter(is_published=True).count()
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Post সংখ্যা জানার জন্য।

───────────
SQL Generated:

```sql
SELECT COUNT(*) FROM posts WHERE is_published = 1;
```

───────────
Line: posts_with_comments = Post.objects.filter(comments__isnull=False).count()
─────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
কমেন্ট আছে এমন Post সংখ্যা জানার জন্য।

───────────
SQL Generated:

```sql
SELECT COUNT(*) FROM posts 
WHERE EXISTS (SELECT 1 FROM comments WHERE comments.post_id = posts.id);
```

৮৭.১.3 count() with distinct()

```python
from django.db.models import Count

# Count distinct categories
category_count = Post.objects.values('category').distinct().count()
# Output: 5
# SQL: SELECT COUNT(DISTINCT category) FROM posts;

# Count distinct authors
author_count = Post.objects.values('author').distinct().count()
# Output: 3
# SQL: SELECT COUNT(DISTINCT author_id) FROM posts;

# Count distinct author-category combinations
combination_count = Post.objects.values('author', 'category').distinct().count()
# SQL: SELECT COUNT(DISTINCT author_id, category) FROM posts;

# Count with annotate
category_counts = Post.objects.values('category').annotate(
    total=Count('id')
).count()
# Output: Number of categories with posts
```

৮৭.১.4 count() with annotate()

```python
from django.db.models import Count, Sum

# Count categories with post count > 5
categories = Category.objects.annotate(
    post_count=Count('posts')
).filter(post_count__gt=5).count()
# Output: Number of categories with more than 5 posts

# Count authors with total views > 1000
authors = User.objects.annotate(
    total_views=Sum('posts__views')
).filter(total_views__gt=1000).count()

# Count posts with more than 10 comments
posts = Post.objects.annotate(
    comment_count=Count('comments')
).filter(comment_count__gt=10).count()
```

---

৮৭.2 exists() মেথড

৮৭.২.১ exists() কী?

exists() হলো Django ORM-এর একটি মেথড যা QuerySet-এ কোনো রেকর্ড আছে কিনা (Whether any record exists) চেক করে। এটি SQL-এর EXISTS ব্যবহার করে এবং Boolean রিটার্ন করে।

```python
# Basic exists()
has_posts = Post.objects.exists()
# Output: True/False
# SQL: SELECT (1) AS "a" FROM posts LIMIT 1;

# exists() with filter
has_published = Post.objects.filter(is_published=True).exists()
# Output: True/False
# SQL: SELECT (1) AS "a" FROM posts WHERE is_published = 1 LIMIT 1;

# exists() with related field
has_comments = Post.objects.filter(comments__isnull=False).exists()
# SQL: SELECT (1) AS "a" FROM posts WHERE EXISTS (SELECT 1 FROM comments WHERE comments.post_id = posts.id) LIMIT 1;

# exists() in condition
if Post.objects.filter(author=user).exists():
    print("User has posts")
else:
    print("User has no posts")
```

৮৭.২.2 exists() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: has_posts = Post.objects.exists()
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
কোনো Post আছে কিনা জানার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
SELECT (1) ... LIMIT 1 Query চালায় এবং Boolean রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
count() > 0 ব্যবহার করতে হতো, যা বেশি সময় নিত।

───────────
Word 1: exists
━━━━━━━━━━━━━━━
অর্থ: এক্সিস্টস
উদ্দেশ্য: কোনো রেকর্ড আছে কিনা চেক করা
Returns: Boolean
SQL: SELECT (1) ... LIMIT 1

───────────
SQL Generated:

```sql
SELECT (1) AS "a" FROM posts LIMIT 1;
```

───────────
Line: has_published = Post.objects.filter(is_published=True).exists()
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Post আছে কিনা জানার জন্য।

───────────
SQL Generated:

```sql
SELECT (1) AS "a" FROM posts WHERE is_published = 1 LIMIT 1;
```

───────────
Line: if Post.objects.filter(author=user).exists():
───────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Conditional Logic-এ exists() ব্যবহার করার জন্য।

───────────
Performance Benefit:

```sql
-- exists() → LIMIT 1
SELECT (1) FROM posts WHERE author_id = 1 LIMIT 1;

-- count() > 0 → Full COUNT
SELECT COUNT(*) FROM posts WHERE author_id = 1;
```

৮৭.২.3 exists() with annotate()

```python
from django.db.models import Count, Exists, OuterRef, Q

# Exists with annotate
posts = Post.objects.annotate(
    has_comments=Exists(Comment.objects.filter(post=OuterRef('pk')))
)
# Output: Each post has 'has_comments' boolean field

# Exists with filter
posts = Post.objects.annotate(
    has_comments=Exists(Comment.objects.filter(post=OuterRef('pk')))
).filter(has_comments=True)

# Complex exists
posts = Post.objects.annotate(
    has_approved_comments=Exists(
        Comment.objects.filter(
            post=OuterRef('pk'),
            is_approved=True
        )
    )
).filter(has_approved_comments=True)

# Nested exists
authors = User.objects.annotate(
    has_published_posts=Exists(
        Post.objects.filter(
            author=OuterRef('pk'),
            is_published=True
        )
    )
).filter(has_published_posts=True)
```

---

৮৭.3 count() vs len()

৮৭.৩.১ Comparison

দিক count() len()
Query SELECT COUNT(*) SELECT * (পুরো QuerySet)
Performance দ্রুত (শুধু COUNT) ধীর (সব ডেটা লোড)
When to Use শুধু সংখ্যা দরকার ডেটাও দরকার
Caching Cache করে না QuerySet Cache করে

৮৭.৩.২ When to Use

```python
# ✅ Use count() when you only need the number
total = Post.objects.count()  # 1 Query (COUNT)

# ❌ Avoid len() when you only need the number
total = len(Post.objects.all())  # SELECT * (পুরো ডেটা লোড)

# ✅ Use len() when you need the data
posts = Post.objects.all()
total = len(posts)  # QuerySet already evaluated
for post in posts:
    print(post.title)  # Uses cached data

# ✅ Use len() on already evaluated QuerySet
posts = list(Post.objects.all())
total = len(posts)  # No extra query
```

---

৮৭.4 exists() vs count() > 0

৮৭.৪.१ Comparison

দিক exists() count() > 0
Query SELECT (1) ... LIMIT 1 SELECT COUNT(*)
Performance দ্রুত (LIMIT 1) ধীর (COUNT সব)
When to Use শুধু আছে কিনা সংখ্যাও দরকার

৮৭.৪.२ When to Use

```python
# ✅ Use exists() when you only need to check existence
if Post.objects.filter(author=user).exists():
    print("User has posts")

# ❌ Avoid count() > 0 for existence check
if Post.objects.filter(author=user).count() > 0:
    print("User has posts")  # Slower

# ✅ Use count() when you need the number
post_count = Post.objects.filter(author=user).count()
if post_count > 0:
    print(f"User has {post_count} posts")
```

---

৮৭.5 Advanced count() Examples

৮৭.৫.१ Count with Multiple Conditions

```python
from django.db.models import Count, Q

# Count with multiple filters
total = Post.objects.filter(
    Q(is_published=True) | Q(views__gte=100)
).count()

# Count with related field conditions
total = Post.objects.filter(
    Q(comments__is_approved=True) & Q(views__gte=50)
).distinct().count()

# Count with date range
total = Post.objects.filter(
    created_at__gte=start_date,
    created_at__lte=end_date
).count()

# Count with exclude
total = Post.objects.filter(
    is_published=True
).exclude(
    status='archived'
).count()
```

৮৭.৫.२ Count with Group By

```python
from django.db.models import Count

# Count per category
category_counts = Post.objects.values('category').annotate(
    total=Count('id')
).order_by('-total')

# Count per author
author_counts = Post.objects.values('author__username').annotate(
    total=Count('id')
).order_by('-total')

# Count per month
monthly_counts = Post.objects.values(
    'created_at__year',
    'created_at__month'
).annotate(
    total=Count('id')
).order_by('created_at__year', 'created_at__month')

# Count per status
status_counts = Post.objects.values('status').annotate(
    total=Count('id')
)
```

---

৮৭.6 exists() এবং count()-এর ব্যবহারিক উদাহরণ

৮৭.৬.१ Complete Blog with count() and exists()

```python
# views.py
from django.db.models import Count, Q
from django.shortcuts import render, get_object_or_404
from .models import Post, Category, Comment

def blog_home(request):
    # Stats using count()
    total_posts = Post.objects.count()
    published_posts = Post.objects.filter(is_published=True).count()
    draft_posts = Post.objects.filter(is_published=False).count()
    total_comments = Comment.objects.count()
    approved_comments = Comment.objects.filter(is_approved=True).count()
    
    # Check if any featured posts exist
    has_featured = Post.objects.filter(is_featured=True).exists()
    
    # Category with post counts
    categories = Category.objects.annotate(
        post_count=Count('posts'),
        published_count=Count('posts', filter=Q(posts__is_published=True))
    ).order_by('-post_count')
    
    # Posts with comment counts
    posts = Post.objects.filter(is_published=True).annotate(
        comment_count=Count('comments')
    ).order_by('-created_at')
    
    # Check if user has posts (for authenticated users)
    if request.user.is_authenticated:
        has_user_posts = Post.objects.filter(author=request.user).exists()
        user_post_count = Post.objects.filter(author=request.user).count()
    else:
        has_user_posts = False
        user_post_count = 0
    
    context = {
        'total_posts': total_posts,
        'published_posts': published_posts,
        'draft_posts': draft_posts,
        'total_comments': total_comments,
        'approved_comments': approved_comments,
        'has_featured': has_featured,
        'categories': categories,
        'posts': posts,
        'has_user_posts': has_user_posts,
        'user_post_count': user_post_count,
    }
    return render(request, 'blog/home.html', context)

def blog_category(request, slug):
    category = get_object_or_404(Category, slug=slug)
    
    # Check if category has any published posts
    has_published = category.posts.filter(is_published=True).exists()
    
    # Get posts with comment counts
    posts = category.posts.filter(is_published=True).annotate(
        comment_count=Count('comments')
    ).order_by('-created_at')
    
    # Category stats
    total_posts = category.posts.count()
    published_count = category.posts.filter(is_published=True).count()
    draft_count = category.posts.filter(is_published=False).count()
    
    return render(request, 'blog/category.html', {
        'category': category,
        'has_published': has_published,
        'posts': posts,
        'total_posts': total_posts,
        'published_count': published_count,
        'draft_count': draft_count,
    })
```

---

───────────

📝 সারাংশ (Summary)

· count() QuerySet-এ রেকর্ড সংখ্যা রিটার্ন করে
· exists() QuerySet-এ কোনো রেকর্ড আছে কিনা চেক করে
· count() SELECT COUNT(*) ব্যবহার করে
· exists() SELECT (1) ... LIMIT 1 ব্যবহার করে
· count() vs len() count() দ্রুত (শুধু COUNT), len() ধীর (সব ডেটা লোড)
· exists() vs count() > 0 exists() দ্রুত (LIMIT 1)

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
count() এর জন্য len() ব্যবহার count() ব্যবহার করুন
exists() এর জন্য count() > 0 exists() ব্যবহার করুন
count() এর পরে filter() আগে filter() তারপর count()
exists() ভুলে যাওয়া ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. count() ব্যবহার করুন: শুধু সংখ্যা দরকার হলে।

```python
total = Post.objects.count()  # ✅
```

২. exists() ব্যবহার করুন: আছে কিনা চেক করতে।

```python
if Post.objects.filter(author=user).exists():  # ✅
```

৩. avoid len() for count: Performance-এর জন্য।

```python
# ❌ খারাপ
total = len(Post.objects.all())

# ✅ ভালো
total = Post.objects.count()
```

---

🏋️ ব্যায়াম (Exercises)

১. count() ব্যবহার করে Total Post দেখান।

২. exists() ব্যবহার করে Published Post আছে কিনা চেক করুন।

৩. count() এর সাথে filter() ব্যবহার করুন।

৪. exists() এর সাথে filter() ব্যবহার করুন।

৫. count() vs len() পারফরম্যান্স তুলনা করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Stats

```python
# views.py
from django.db.models import Count, Q
from django.shortcuts import render
from .models import Post, Category, Comment

def blog_stats(request):
    # Using count()
    stats = {
        'total_posts': Post.objects.count(),
        'published_posts': Post.objects.filter(is_published=True).count(),
        'draft_posts': Post.objects.filter(is_published=False).count(),
        'total_comments': Comment.objects.count(),
        'approved_comments': Comment.objects.filter(is_approved=True).count(),
    }
    
    # Using exists()
    has_posts = Post.objects.exists()
    has_published = Post.objects.filter(is_published=True).exists()
    has_comments = Comment.objects.exists()
    has_approved = Comment.objects.filter(is_approved=True).exists()
    
    # Category counts
    categories = Category.objects.annotate(
        post_count=Count('posts'),
        published_count=Count('posts', filter=Q(posts__is_published=True))
    ).order_by('-post_count')
    
    return render(request, 'blog/stats.html', {
        'stats': stats,
        'has_posts': has_posts,
        'has_published': has_published,
        'has_comments': has_comments,
        'has_approved': has_approved,
        'categories': categories,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ count and exists:

```python
# courses/views.py
from django.db.models import Count, Q
from django.shortcuts import render
from .models import Course, Category, Enrollment

def course_dashboard(request):
    # Counts
    total_courses = Course.objects.count()
    active_courses = Course.objects.filter(is_active=True).count()
    free_courses = Course.objects.filter(price=0).count()
    paid_courses = Course.objects.filter(price__gt=0).count()
    
    # Enrollments
    total_enrollments = Enrollment.objects.count()
    completed_enrollments = Enrollment.objects.filter(is_completed=True).count()
    in_progress = Enrollment.objects.filter(is_completed=False).count()
    
    # Exists checks
    has_active_courses = Course.objects.filter(is_active=True).exists()
    has_free_courses = Course.objects.filter(price=0).exists()
    has_paid_courses = Course.objects.filter(price__gt=0).exists()
    
    # User specific
    if request.user.is_authenticated:
        user_enrollments = Enrollment.objects.filter(student=request.user).count()
        user_completed = Enrollment.objects.filter(
            student=request.user,
            is_completed=True
        ).count()
        user_in_progress = Enrollment.objects.filter(
            student=request.user,
            is_completed=False
        ).count()
        has_enrolled = Enrollment.objects.filter(student=request.user).exists()
    else:
        user_enrollments = 0
        user_completed = 0
        user_in_progress = 0
        has_enrolled = False
    
    # Category stats
    categories = Category.objects.annotate(
        course_count=Count('courses'),
        active_count=Count('courses', filter=Q(courses__is_active=True))
    ).order_by('-course_count')
    
    context = {
        'total_courses': total_courses,
        'active_courses': active_courses,
        'free_courses': free_courses,
        'paid_courses': paid_courses,
        'total_enrollments': total_enrollments,
        'completed_enrollments': completed_enrollments,
        'in_progress': in_progress,
        'has_active_courses': has_active_courses,
        'has_free_courses': has_free_courses,
        'has_paid_courses': has_paid_courses,
        'user_enrollments': user_enrollments,
        'user_completed': user_completed,
        'user_in_progress': user_in_progress,
        'has_enrolled': has_enrolled,
        'categories': categories,
    }
    return render(request, 'courses/dashboard.html', context)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: count() মেথড কী করে?

উত্তর: count() QuerySet-এ কতটি রেকর্ড আছে তা রিটার্ন করে। SELECT COUNT(*) ব্যবহার করে।

---

প্রশ্ন ২: exists() মেথড কী করে?

উত্তর: exists() QuerySet-এ কোনো রেকর্ড আছে কিনা চেক করে। SELECT (1) ... LIMIT 1 ব্যবহার করে।

---

প্রশ্ন ৩: count() এবং len()-এর মধ্যে পার্থক্য কী?

উত্তর: count() SELECT COUNT(*) চালায় (দ্রুত), len() পুরো QuerySet লোড করে (ধীর)।

---

প্রশ্ন ৪: exists() এবং count() > 0-এর মধ্যে পার্থক্য কী?

উত্তর: exists() SELECT (1) ... LIMIT 1 চালায় (দ্রুত), count() > 0 SELECT COUNT(*) চালায় (ধীর)।

---

প্রশ্ন ৫: count() এর সাথে filter() কীভাবে ব্যবহার করবেন?

উত্তর: Post.objects.filter(is_published=True).count() ব্যবহার করে।

---

প্রশ্ন ৬: exists() এর সাথে filter() কীভাবে ব্যবহার করবেন?

উত্তর: Post.objects.filter(author=user).exists() ব্যবহার করে।

---

প্রশ্ন ৭: count() এবং exists() কোনটি দ্রুত?

উত্তর: exists() দ্রুত (LIMIT 1), count() ধীর (COUNT সব)।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 87 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই