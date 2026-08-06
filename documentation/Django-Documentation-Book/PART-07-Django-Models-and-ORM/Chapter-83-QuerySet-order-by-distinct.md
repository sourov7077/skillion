অধ্যায় ৮৩: QuerySet Methods (order_by, distinct)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে filter, exclude, get সম্পর্কে বিস্তারিত জানলাম। এখন QuerySet Methods - order_by, distinct সম্পর্কে অত্যন্ত বিস্তারিত জানবো। এই দুটি মেথড ডেটা সর্ট (Sort) এবং ডুপ্লিকেট (Duplicate) সরাতে ব্যবহৃত হয়। এই অধ্যায়ে আমরা প্রতিটি মেথডের প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• order_by() মেথড
• Ascending and Descending Order
• Multiple Field Ordering
• Random Ordering
• Related Field Ordering
• distinct() মেথড
• distinct() with fields
• distinct() with ordering
• Common Mistakes

───────────

৮৩.১ order_by() মেথড

৮৩.১.১ order_by() কী?

order_by() হলো Django ORM-এর একটি মেথড যা QuerySet-কে সর্ট (Sort) করে। এটি একটি বা একাধিক ফিল্ডের উপর ভিত্তি করে ডেটা অর্ডার করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

# Ascending order (A to Z, 0 to 9)
posts = Post.objects.order_by('title')
# SQL: SELECT * FROM posts ORDER BY title ASC;

# Descending order (Z to A, 9 to 0)
posts = Post.objects.order_by('-title')
# SQL: SELECT * FROM posts ORDER BY title DESC;

# By number (ascending)
posts = Post.objects.order_by('views')
# SQL: SELECT * FROM posts ORDER BY views ASC;

# By number (descending)
posts = Post.objects.order_by('-views')
# SQL: SELECT * FROM posts ORDER BY views DESC;

# By date (newest first)
posts = Post.objects.order_by('-created_at')
# SQL: SELECT * FROM posts ORDER BY created_at DESC;

# By date (oldest first)
posts = Post.objects.order_by('created_at')
# SQL: SELECT * FROM posts ORDER BY created_at ASC;
```

৮৩.১.2 order_by() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.order_by('title')
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
টাইটেল অনুযায়ী সর্ট করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
টাইটেলের বর্ণানুক্রমিক ক্রমে Post সর্ট করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
ডেটা ডিফল্ট অর্ডারে আসত (সাধারণত id)।

───────────
Word 1: order_by
━━━━━━━━━━━━━━━━
অর্থ: অর্ডার বাই
উদ্দেশ্য: ডেটা সর্ট করা
Returns: QuerySet

───────────
Word 2: 'title'
━━━━━━━━━━━━━━━━
অর্থ: Field Name
উদ্দেশ্য: কোন ফিল্ড দ্বারা সর্ট করতে হবে তা নির্ধারণ করে
Default: Ascending (A-Z)

───────────
SQL Generated:

```sql
SELECT * FROM posts ORDER BY title ASC;
```

───────────
Line: posts = Post.objects.order_by('-title')
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
টাইটেল অনুযায়ী উল্টো সর্ট করার জন্য।

───────────
Word 1: '-title'
━━━━━━━━━━━━━━━━━
অর্থ: Descending
উদ্দেশ্য: Z থেকে A ক্রমে সর্ট করে
Syntax: '-field' = Descending

───────────
SQL Generated:

```sql
SELECT * FROM posts ORDER BY title DESC;
```

───────────
Line: posts = Post.objects.order_by('-created_at')
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সবচেয়ে নতুন Post প্রথমে দেখানোর জন্য।

───────────
SQL Generated:

```sql
SELECT * FROM posts ORDER BY created_at DESC;
```

৮৩.১.3 Multiple Field Ordering

```python
# Multiple fields (primary, secondary)
posts = Post.objects.order_by('-created_at', 'title')
# SQL: ORDER BY created_at DESC, title ASC;

# Multiple fields with different directions
posts = Post.objects.order_by('-views', 'title')
# SQL: ORDER BY views DESC, title ASC;

# Multiple fields (all descending)
posts = Post.objects.order_by('-created_at', '-views')
# SQL: ORDER BY created_at DESC, views DESC;

# Field and related field
posts = Post.objects.order_by('author__username', '-created_at')
# SQL: ORDER BY author__username ASC, created_at DESC;

# Nulls first/last (PostgreSQL)
from django.db.models import F
posts = Post.objects.order_by(F('author__username').asc(nulls_first=True))
# SQL: ORDER BY author__username ASC NULLS FIRST;
```

৮৩.১.4 Multiple Field Ordering-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.order_by('-created_at', 'title')
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক ফিল্ড দ্বারা সর্ট করার জন্য।

───────────
Word 1: '-created_at', 'title'
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Primary and Secondary Order
উদ্দেশ্য: প্রথমে created_at DESC, তারপর title ASC

───────────
SQL Generated:

```sql
SELECT * FROM posts ORDER BY created_at DESC, title ASC;
```

───────────
Line: posts = Post.objects.order_by('author__username', '-created_at')
──────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Related Field দ্বারা সর্ট করার জন্য।

───────────
Word 1: author__username
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Related Field
উদ্দেশ্য: Author এর Username দ্বারা সর্ট করে

───────────
SQL Generated:

```sql
SELECT posts.* FROM posts 
JOIN auth_user ON posts.author_id = auth_user.id 
ORDER BY auth_user.username ASC, posts.created_at DESC;
```

৮৩.১.5 Random Ordering

```python
# Random order (database specific)
posts = Post.objects.order_by('?')
# SQL (PostgreSQL): ORDER BY RANDOM();
# SQL (MySQL): ORDER BY RAND();
# SQL (SQLite): ORDER BY RANDOM();

# Random with limit
random_posts = Post.objects.order_by('?')[:5]
# SQL: ORDER BY RANDOM() LIMIT 5;

# Random with filter
random_published = Post.objects.filter(is_published=True).order_by('?')[:3]
# SQL: WHERE is_published = 1 ORDER BY RANDOM() LIMIT 3;
```

৮৩.১.6 order_by() with Model Meta

```python
# Model Meta ordering
class Post(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']  # Default ordering

# Usage
posts = Post.objects.all()  # Automatically ordered by -created_at

# Override default ordering
posts = Post.objects.all().order_by('title')  # Override

# Remove all ordering
posts = Post.objects.all().order_by()  # No ordering

# Check if ordered
if posts.ordered:
    print("QuerySet is ordered")
```

---

৮৩.2 distinct() মেথড

৮৩.২.১ distinct() কী?

distinct() হলো Django ORM-এর একটি মেথড যা ডুপ্লিকেট (Duplicate) রেকর্ড সরিয়ে দেয়। এটি SQL-এর SELECT DISTINCT এর সমতুল্য।

```python
# Basic distinct
posts = Post.objects.values('category').distinct()
# SQL: SELECT DISTINCT category FROM posts;

# Distinct with multiple fields
posts = Post.objects.values('category', 'author').distinct()
# SQL: SELECT DISTINCT category, author FROM posts;

# Distinct with ordering
posts = Post.objects.order_by('category').values('category').distinct()
# SQL: SELECT DISTINCT category FROM posts ORDER BY category;

# Distinct with PostgreSQL (Django 3.2+)
posts = Post.objects.distinct('category')
# SQL: SELECT DISTINCT ON (category) * FROM posts;

# Distinct with multiple fields (PostgreSQL)
posts = Post.objects.distinct('category', 'author')
# SQL: SELECT DISTINCT ON (category, author) * FROM posts;
```

৮৩.২.2 distinct() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.values('category').distinct()
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
ইউনিক ক্যাটাগরি লিস্ট পাওয়ার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
ডুপ্লিকেট ক্যাটাগরি সরিয়ে দেয়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
ডুপ্লিকেট ক্যাটাগরি দেখাত।

───────────
Word 1: distinct
━━━━━━━━━━━━━━━━
অর্থ: ডিস্টিংক্ট
উদ্দেশ্য: ডুপ্লিকেট সরানো
Returns: QuerySet

───────────
SQL Generated:

```sql
SELECT DISTINCT category FROM posts;
```

───────────
Line: posts = Post.objects.values('category', 'author').distinct()
─────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
ইউনিক ক্যাটাগরি এবং অথর পেতে।

───────────
SQL Generated:

```sql
SELECT DISTINCT category, author FROM posts;
```

───────────
Line: posts = Post.objects.distinct('category')
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
PostgreSQL-এ DISTINCT ON ব্যবহার করার জন্য।

───────────
SQL Generated (PostgreSQL):

```sql
SELECT DISTINCT ON (category) * FROM posts;
```

৮৩.২.3 distinct() with values()

```python
# Get unique categories
categories = Post.objects.values('category').distinct()
# Output: [{'category': 'Python'}, {'category': 'Django'}, ...]

# Get unique categories with count
from django.db.models import Count
categories = Post.objects.values('category').annotate(
    count=Count('id')
).distinct()
# SQL: SELECT category, COUNT(id) FROM posts GROUP BY category;

# Get unique author and category combinations
combinations = Post.objects.values('author', 'category').distinct()
# Output: [{'author': 1, 'category': 1}, ...]

# Get unique categories with ordering
categories = Post.objects.values('category').distinct().order_by('category')
# SQL: SELECT DISTINCT category FROM posts ORDER BY category ASC;
```

৮৩.২.4 distinct() with order_by()

```python
# Distinct with ordering (must match)
posts = Post.objects.order_by('category').values('category').distinct()
# SQL: SELECT DISTINCT category FROM posts ORDER BY category;

# Distinct with ordering (PostgreSQL DISTINCT ON)
posts = Post.objects.order_by('category').distinct('category')
# SQL: SELECT DISTINCT ON (category) * FROM posts ORDER BY category;

# Distinct with multiple fields and ordering
posts = Post.objects.order_by('category', 'author').distinct('category', 'author')
# SQL: SELECT DISTINCT ON (category, author) * FROM posts ORDER BY category, author;

# Warning: Ordering field must be in distinct
# ❌ Wrong
posts = Post.objects.order_by('created_at').distinct('category')
# This may not work as expected

# ✅ Correct
posts = Post.objects.order_by('category').distinct('category')
```

৮৩.২.5 distinct() with Count

```python
from django.db.models import Count

# Count distinct categories
category_count = Post.objects.values('category').distinct().count()
# SQL: SELECT COUNT(DISTINCT category) FROM posts;

# Count distinct author-category combinations
combination_count = Post.objects.values('author', 'category').distinct().count()
# SQL: SELECT COUNT(DISTINCT author, category) FROM posts;

# Count distinct with filter
category_count = Post.objects.filter(is_published=True).values('category').distinct().count()
# SQL: SELECT COUNT(DISTINCT category) FROM posts WHERE is_published = 1;
```

---

৮৩.3 order_by() and distinct() Combined

৮৩.৩.১ Combined Usage

```python
# Get unique categories sorted
categories = Post.objects.values('category').distinct().order_by('category')
# SQL: SELECT DISTINCT category FROM posts ORDER BY category ASC;

# Get unique authors sorted by username
authors = Post.objects.values('author__username').distinct().order_by('author__username')
# SQL: SELECT DISTINCT auth_user.username FROM posts JOIN auth_user ... ORDER BY auth_user.username ASC;

# Get unique categories with post count, sorted by count
from django.db.models import Count
categories = Post.objects.values('category').annotate(
    count=Count('id')
).distinct().order_by('-count')
# SQL: SELECT category, COUNT(id) FROM posts GROUP BY category ORDER BY COUNT(id) DESC;

# Get unique categories for published posts, sorted
categories = Post.objects.filter(is_published=True).values('category').distinct().order_by('category')
# SQL: SELECT DISTINCT category FROM posts WHERE is_published = 1 ORDER BY category ASC;

# PostgreSQL DISTINCT ON with ordering
posts = Post.objects.order_by('category', '-created_at').distinct('category')
# SQL: SELECT DISTINCT ON (category) * FROM posts ORDER BY category, created_at DESC;
# Returns the latest post for each category
```

---

৮৩.4 order_by() and distinct()-এর ব্যবহারিক উদাহরণ

৮৩.৪.১ Complete Blog Views

```python
# views.py
from django.db.models import Count
from django.shortcuts import render
from .models import Post, Category

def blog_home(request):
    # Recent posts (newest first)
    recent_posts = Post.objects.filter(is_published=True).order_by('-created_at')[:10]
    
    # Popular posts (most views)
    popular_posts = Post.objects.filter(is_published=True).order_by('-views')[:5]
    
    # Categories with post count, sorted by popularity
    categories = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    ).order_by('-post_count')
    
    # Unique categories with posts
    unique_categories = Post.objects.filter(is_published=True).values('category__name').distinct().order_by('category__name')
    
    # Posts by author with most posts
    top_authors = Post.objects.filter(is_published=True).values('author__username').annotate(
        post_count=Count('id')
    ).order_by('-post_count')[:5]
    
    # Archive by year (unique years)
    archive_years = Post.objects.filter(is_published=True).dates('created_at', 'year').order_by('-created_at')
    
    context = {
        'recent_posts': recent_posts,
        'popular_posts': popular_posts,
        'categories': categories,
        'unique_categories': unique_categories,
        'top_authors': top_authors,
        'archive_years': archive_years,
    }
    return render(request, 'blog/home.html', context)

def blog_archive(request, year):
    # Posts for specific year, newest first
    posts = Post.objects.filter(
        is_published=True,
        created_at__year=year
    ).order_by('-created_at')
    
    # Unique months with posts
    months = Post.objects.filter(
        is_published=True,
        created_at__year=year
    ).dates('created_at', 'month').order_by('-created_at')
    
    return render(request, 'blog/archive.html', {
        'year': year,
        'posts': posts,
        'months': months,
    })
```

৮৩.৪.2 Advanced Ordering

```python
# views.py
from django.db.models import F, Value, CharField
from django.db.models.functions import Concat, Length

def blog_advanced(request):
    # Order by calculated field
    posts = Post.objects.annotate(
        content_length=Length('content')
    ).order_by('-content_length')
    
    # Order by concatenated field
    posts = Post.objects.annotate(
        full_title=Concat('title', Value(' - '), 'author__username')
    ).order_by('full_title')
    
    # Order by related field count
    from django.db.models import Count
    posts = Post.objects.annotate(
        comment_count=Count('comments')
    ).order_by('-comment_count')
    
    # Nulls first/last (PostgreSQL)
    from django.db.models import F
    posts = Post.objects.order_by(
        F('published_at').asc(nulls_first=True)
    )
    
    return render(request, 'blog/advanced.html', {
        'posts': posts,
    })
```

---

───────────

📝 সারাংশ (Summary)

· order_by() ডেটা সর্ট করে
· Ascending 'field' (A-Z, 0-9)
· Descending '-field' (Z-A, 9-0)
· Multiple Fields '-field1', 'field2'
· Random '?'
· distinct() ডুপ্লিকেট সরায়
· distinct() with values() Unique combinations
· distinct() with fields PostgreSQL DISTINCT ON

---

⚠️ 일반적인 ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
order_by() ভুলে যাওয়া দরকার হলে ব্যবহার করুন
distinct() with values ভুল values() আগে ব্যবহার করুন
PostgreSQL DISTINCT ON ভুল order_by() সাথে ব্যবহার করুন
Random ordering performance বড় ডেটাসেটে সাবধান

---

💡 পেশাদার টিপস (Professional Tips)

১. order_by() with index: Performance-এর জন্য Indexed Field ব্যবহার করুন।

```python
posts = Post.objects.order_by('-created_at')  # created_at has index
```

২. distinct() with values(): Unique combinations-এর জন্য।

```python
unique_categories = Post.objects.values('category').distinct()
```

৩. PostgreSQL DISTINCT ON: Latest per group-এর জন্য।

```python
latest_per_category = Post.objects.order_by('category', '-created_at').distinct('category')
```

---

🏋️ ব্যায়াম (Exercises)

১. order_by() ব্যবহার করে Post সর্ট করুন।

২. Multiple fields দিয়ে সর্ট করুন।

৩. Random ordering ব্যবহার করুন।

৪. distinct() ব্যবহার করে Unique Category পেতে।

৫. distinct() with values() ব্যবহার করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Ordering and Distinct

```python
# views.py
from django.db.models import Count
from django.shortcuts import render
from .models import Post, Category

def blog_demo(request):
    # Ordering
    newest = Post.objects.filter(is_published=True).order_by('-created_at')[:10]
    oldest = Post.objects.filter(is_published=True).order_by('created_at')[:10]
    popular = Post.objects.filter(is_published=True).order_by('-views')[:5]
    
    # Distinct
    categories = Post.objects.filter(is_published=True).values('category__name').distinct().order_by('category__name')
    
    # Categories with count
    category_counts = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    ).order_by('-post_count')
    
    return render(request, 'blog/demo.html', {
        'newest': newest,
        'oldest': oldest,
        'popular': popular,
        'categories': categories,
        'category_counts': category_counts,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ order_by and distinct:

```python
# courses/views.py
from django.db.models import Count, Q
from django.shortcuts import render
from .models import Course, Category

def course_list(request):
    # Ordering options
    sort = request.GET.get('sort')
    sort_options = {
        'newest': '-created_at',
        'oldest': 'created_at',
        'popular': '-enrollment_count',
        'price_low': 'price',
        'price_high': '-price',
        'rating': '-rating',
        'title': 'title',
    }
    courses = Course.objects.filter(is_active=True).order_by(
        sort_options.get(sort, '-created_at')
    )
    
    # Unique levels
    levels = Course.objects.filter(is_active=True).values('level').distinct().order_by('level')
    
    # Categories with course count
    categories = Category.objects.annotate(
        course_count=Count('courses', filter=Q(courses__is_active=True))
    ).order_by('-course_count')
    
    # Most popular courses (distinct by category)
    popular_per_category = Course.objects.filter(is_active=True).order_by(
        'category', '-enrollment_count'
    ).distinct('category')
    
    return render(request, 'courses/list.html', {
        'courses': courses,
        'levels': levels,
        'categories': categories,
        'popular_per_category': popular_per_category,
        'current_sort': sort,
    })
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: order_by() কী?

উত্তর: order_by() ডেটা সর্ট করে। Ascending-এর জন্য 'field', Descending-এর জন্য '-field' ব্যবহার করা হয়।

---

প্রশ্ন ২: Multiple fields দিয়ে কীভাবে সর্ট করবেন?

উত্তর: order_by('-field1', 'field2') ব্যবহার করে। প্রথমে field1 DESC, তারপর field2 ASC।

---

প্রশ্ন ৩: Random ordering কীভাবে করবেন?

উত্তর: order_by('?') ব্যবহার করে। ডেটাবেস অনুযায়ী RANDOM() বা RAND() চালায়।

---

প্রশ্ন ৪: distinct() কী?

উত্তর: distinct() ডুপ্লিকেট রেকর্ড সরিয়ে দেয়। SQL-এর SELECT DISTINCT এর সমতুল্য।

---

প্রশ্ন ৫: PostgreSQL-এ distinct() with fields কী?

উত্তর: distinct('field1', 'field2') PostgreSQL-এ DISTINCT ON তৈরি করে। প্রতিটি গ্রুপ থেকে প্রথম রেকর্ড দেয়।

---

প্রশ্ন ৬: values() এর সাথে distinct() কীভাবে ব্যবহার করবেন?

উত্তর: values('field').distinct() ব্যবহার করে। Unique values পেতে।

---

প্রশ্ন ৭: order_by() এবং distinct() একসাথে কীভাবে ব্যবহার করবেন?

উত্তর: order_by('field').values('field').distinct() অথবা PostgreSQL-এ order_by('field').distinct('field') ব্যবহার করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 83 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই