অধ্যায় ৮৪: QuerySet Methods (annotate, aggregate)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে order_by এবং distinct সম্পর্কে বিস্তারিত জানলাম। এখন QuerySet Methods - annotate, aggregate সম্পর্কে অত্যন্ত বিস্তারিত জানবো। এই দুটি মেথড ডেটা গণনা (Calculation) এবং এগ্রিগেশন (Aggregation) করার জন্য ব্যবহৃত হয়। এই অধ্যায়ে আমরা প্রতিটি মেথডের প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• annotate() মেথড
• aggregate() মেথড
• Aggregation Functions (Count, Sum, Avg, Max, Min)
• annotate() with Filter
• annotate() with F Expressions
• annotate() with Conditional Aggregation
• annotate() with Related Fields
• aggregate() with Multiple Functions
• Common Mistakes

───────────

৮৪.১ annotate() মেথড

৮৪.১.১ annotate() কী?

annotate() হলো Django ORM-এর একটি মেথড যা QuerySet-এর প্রতিটি অবজেক্টে (Each Object) অতিরিক্ত গণনা করা ফিল্ড (Calculated Field) যোগ করে। এটি SQL-এর GROUP BY এর সাথে COUNT, SUM, AVG ইত্যাদি ব্যবহার করে।

```python
from django.db.models import Count, Sum, Avg, Max, Min
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name='comments')
    content = models.TextField()
    is_approved = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

# annotate with Count
posts = Post.objects.annotate(
    comment_count=Count('comments')
)
# প্রতিটি Post-এ comment_count যোগ করে
# SQL: SELECT posts.*, COUNT(comments.id) AS comment_count
#       FROM posts LEFT JOIN comments ON posts.id = comments.post_id
#       GROUP BY posts.id;

# annotate with Sum
posts = Post.objects.annotate(
    total_views=Sum('views')
)

# annotate with Avg
posts = Post.objects.annotate(
    avg_rating=Avg('ratings__value')
)

# annotate with Max
posts = Post.objects.annotate(
    max_rating=Max('ratings__value')
)

# annotate with Min
posts = Post.objects.annotate(
    min_rating=Min('ratings__value')
)
```

৮৪.১.2 annotate() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.annotate(comment_count=Count('comments'))
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
প্রতিটি Post-এর কমেন্ট সংখ্যা গণনা করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
প্রতিটি Post-এ comment_count নামে একটি অতিরিক্ত ফিল্ড যোগ করে যা কমেন্ট সংখ্যা ধারণ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
কমেন্ট সংখ্যা আলাদা Query করে বের করতে হতো (N+1 সমস্যা)।

───────────
Word 1: annotate
━━━━━━━━━━━━━━━━
অর্থ: অ্যানোটেট
উদ্দেশ্য: প্রতিটি অবজেক্টে অতিরিক্ত ফিল্ড যোগ করা
Returns: QuerySet

───────────
Word 2: comment_count=Count('comments')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Annotation
উদ্দেশ্য: comment_count নামে একটি ফিল্ড যোগ করে যা কমেন্ট সংখ্যা ধারণ করে

───────────
SQL Generated:

```sql
SELECT posts.*, COUNT(comments.id) AS comment_count
FROM posts
LEFT JOIN comments ON posts.id = comments.post_id
GROUP BY posts.id;
```

───────────
Line: posts = Post.objects.annotate(total_views=Sum('views'))
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
প্রতিটি Post-এর মোট ভিউ গণনা করার জন্য।

───────────
SQL Generated:

```sql
SELECT posts.*, SUM(views) AS total_views
FROM posts
GROUP BY posts.id;
```

৮৪.১.3 Aggregation Functions

```python
from django.db.models import Count, Sum, Avg, Max, Min, StdDev, Variance

# Count
posts = Post.objects.annotate(
    comment_count=Count('comments'),
    tag_count=Count('tags'),
    author_post_count=Count('author__posts')
)

# Sum
posts = Post.objects.annotate(
    total_views=Sum('views'),
    total_comments=Sum('comments__id')
)

# Average
posts = Post.objects.annotate(
    avg_rating=Avg('ratings__value'),
    avg_views=Avg('views')
)

# Max
posts = Post.objects.annotate(
    max_rating=Max('ratings__value'),
    max_views=Max('views')
)

# Min
posts = Post.objects.annotate(
    min_rating=Min('ratings__value'),
    min_views=Min('views')
)

# Standard Deviation
posts = Post.objects.annotate(
    stddev_views=StdDev('views')
)

# Variance
posts = Post.objects.annotate(
    variance_views=Variance('views')
)
```

৮৪.১.4 annotate() with Filter

```python
from django.db.models import Count, Sum, Q

# Count with filter
posts = Post.objects.annotate(
    approved_comments=Count('comments', filter=Q(comments__is_approved=True)),
    pending_comments=Count('comments', filter=Q(comments__is_approved=False))
)
# SQL: SELECT posts.*, 
#       COUNT(comments.id) FILTER (WHERE comments.is_approved = 1) AS approved_comments,
#       COUNT(comments.id) FILTER (WHERE comments.is_approved = 0) AS pending_comments
#       FROM posts LEFT JOIN comments ON posts.id = comments.post_id
#       GROUP BY posts.id;

# Sum with filter
posts = Post.objects.annotate(
    total_views=Sum('views'),
    published_views=Sum('views', filter=Q(is_published=True))
)

# Count with multiple filters
posts = Post.objects.annotate(
    today_comments=Count('comments', filter=Q(comments__created_at__date=timezone.now().date())),
    week_comments=Count('comments', filter=Q(comments__created_at__gte=timezone.now() - timedelta(days=7)))
)

# Conditional aggregation
from django.db.models import Case, When, Value, IntegerField

posts = Post.objects.annotate(
    published_comments=Count(
        Case(
            When(comments__is_approved=True, then=Value(1)),
            default=Value(0),
            output_field=IntegerField()
        )
    )
)
```

৮৪.১.5 annotate() with F Expressions

```python
from django.db.models import F, Value, CharField
from django.db.models.functions import Concat, Length

# F expression annotation
posts = Post.objects.annotate(
    total_score=F('views') * 2,
    popularity=F('views') + F('comments__count')
)

# Concat annotation
posts = Post.objects.annotate(
    full_title=Concat('title', Value(' - '), 'author__username')
)

# Length annotation
posts = Post.objects.annotate(
    content_length=Length('content')
)

# Custom annotation
posts = Post.objects.annotate(
    is_popular=Case(
        When(views__gte=1000, then=Value('Popular')),
        When(views__gte=100, then=Value('Trending')),
        default=Value('Normal'),
        output_field=CharField()
    )
)
```

৮৪.১.6 annotate() with Related Fields

```python
# Count per category
categories = Category.objects.annotate(
    post_count=Count('posts'),
    published_posts=Count('posts', filter=Q(posts__is_published=True))
)

# Sum views per category
categories = Category.objects.annotate(
    total_views=Sum('posts__views')
)

# Average rating per category
categories = Category.objects.annotate(
    avg_rating=Avg('posts__ratings__value')
)

# Multiple annotations on related fields
categories = Category.objects.annotate(
    post_count=Count('posts'),
    total_views=Sum('posts__views'),
    avg_rating=Avg('posts__ratings__value'),
    max_rating=Max('posts__ratings__value'),
    min_rating=Min('posts__ratings__value')
)

# Count with distinct
categories = Category.objects.annotate(
    unique_authors=Count('posts__author', distinct=True)
)
```

---

৮৪.২ aggregate() মেথড

৮৪.২.১ aggregate() কী?

aggregate() হলো Django ORM-এর একটি মেথড যা পুরো QuerySet-এর উপর (Whole QuerySet) গণনা (Calculation) করে এবং একটি ডিকশনারি (Dictionary) রিটার্ন করে।

```python
from django.db.models import Count, Sum, Avg, Max, Min

# Basic aggregate
stats = Post.objects.aggregate(
    total_posts=Count('id')
)
# Output: {'total_posts': 10}
# SQL: SELECT COUNT(id) AS total_posts FROM posts;

# Multiple aggregations
stats = Post.objects.aggregate(
    total=Count('id'),
    total_views=Sum('views'),
    avg_views=Avg('views'),
    max_views=Max('views'),
    min_views=Min('views')
)
# Output: {
#     'total': 10,
#     'total_views': 5000,
#     'avg_views': 500.0,
#     'max_views': 1000,
#     'min_views': 10
# }
# SQL: SELECT COUNT(id), SUM(views), AVG(views), MAX(views), MIN(views) FROM posts;
```

৮৪.২.2 aggregate() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: stats = Post.objects.aggregate(total_posts=Count('id'))
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
মোট Post সংখ্যা গণনা করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
পুরো QuerySet-এর উপর total_posts নামে একটি গণনা করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
count() ব্যবহার করতে হতো, কিন্তু একাধিক গণনার জন্য আলাদা Query করতে হতো।

───────────
Word 1: aggregate
━━━━━━━━━━━━━━━━━
অর্থ: এগ্রিগেট
উদ্দেশ্য: পুরো QuerySet-এর উপর গণনা করা
Returns: Dictionary

───────────
Word 2: total_posts=Count('id')
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Aggregation
উদ্দেশ্য: total_posts নামে একটি গণনা তৈরি করে

───────────
SQL Generated:

```sql
SELECT COUNT(id) AS total_posts FROM posts;
```

───────────
Line: stats = Post.objects.aggregate(total=Count('id'), total_views=Sum('views'))
────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক গণনা করার জন্য।

───────────
SQL Generated:

```sql
SELECT COUNT(id) AS total, SUM(views) AS total_views FROM posts;
```

৮৪.২.3 aggregate() with Filter

```python
from django.db.models import Count, Sum, Q

# Aggregate with filter
stats = Post.objects.aggregate(
    total=Count('id'),
    published=Count('id', filter=Q(is_published=True)),
    draft=Count('id', filter=Q(is_published=False))
)
# Output: {'total': 10, 'published': 7, 'draft': 3}
# SQL: SELECT COUNT(id) AS total,
#       COUNT(id) FILTER (WHERE is_published = 1) AS published,
#       COUNT(id) FILTER (WHERE is_published = 0) AS draft
#       FROM posts;

# Sum with filter
stats = Post.objects.aggregate(
    total_views=Sum('views'),
    published_views=Sum('views', filter=Q(is_published=True))
)

# Multiple filters
stats = Post.objects.aggregate(
    today_posts=Count('id', filter=Q(created_at__date=timezone.now().date())),
    week_posts=Count('id', filter=Q(created_at__gte=timezone.now() - timedelta(days=7)))
)
```

৮৪.২.4 aggregate() with Related Fields

```python
# Count related objects
stats = Category.objects.aggregate(
    total_categories=Count('id'),
    total_posts=Count('posts')
)
# SQL: SELECT COUNT(id), COUNT(posts.id) FROM categories LEFT JOIN posts ON ...;

# Sum related fields
stats = Category.objects.aggregate(
    total_views=Sum('posts__views')
)

# Average related fields
stats = Category.objects.aggregate(
    avg_rating=Avg('posts__ratings__value')
)

# Multiple related aggregations
stats = Category.objects.aggregate(
    total_posts=Count('posts'),
    total_views=Sum('posts__views'),
    avg_views=Avg('posts__views')
)
```

---

৮৪.3 annotate() vs aggregate()

৮৪.৩.১ Comparison

দিক annotate() aggregate()
Scope প্রতিটি Object পুরো QuerySet
Returns QuerySet Dictionary
Use Case প্রতিটি Object-এর জন্য গণনা সামগ্রিক গণনা
SQL GROUP BY Aggregate Functions
Example প্রতিটি Post-এর কমেন্ট সংখ্যা মোট কমেন্ট সংখ্যা

৮৪.৩.২ When to Use

```python
# annotate() - প্রতিটি Object-এর জন্য
posts = Post.objects.annotate(
    comment_count=Count('comments')
)
for post in posts:
    print(f"{post.title}: {post.comment_count} comments")

# aggregate() - সামগ্রিক গণনা
stats = Post.objects.aggregate(
    total_comments=Count('comments')
)
print(f"Total comments: {stats['total_comments']}")
```

---

৮৪.4 Advanced annotate() Examples

৮৪.৪.१ Multiple Annotations

```python
from django.db.models import Count, Sum, Avg, Q

# Multiple annotations
posts = Post.objects.annotate(
    comment_count=Count('comments'),
    total_views=Sum('views'),
    avg_rating=Avg('ratings__value'),
    max_rating=Max('ratings__value'),
    min_rating=Min('ratings__value'),
    approved_comments=Count('comments', filter=Q(comments__is_approved=True)),
    pending_comments=Count('comments', filter=Q(comments__is_approved=False))
)

# Usage
for post in posts:
    print(f"{post.title}:")
    print(f"  Comments: {post.comment_count}")
    print(f"  Total Views: {post.total_views}")
    print(f"  Avg Rating: {post.avg_rating}")
    print(f"  Approved: {post.approved_comments}")
    print(f"  Pending: {post.pending_comments}")
```

৮৪.৪.2 Nested Annotations

```python
# Annotate with related field aggregation
authors = User.objects.annotate(
    post_count=Count('posts'),
    total_views=Sum('posts__views'),
    avg_views=Avg('posts__views'),
    comment_count=Count('posts__comments')
)

# Annotate with conditional aggregation
authors = User.objects.annotate(
    published_posts=Count('posts', filter=Q(posts__is_published=True)),
    draft_posts=Count('posts', filter=Q(posts__is_published=False))
)

# Annotate with distinct count
authors = User.objects.annotate(
    unique_categories=Count('posts__category', distinct=True)
)

# Annotate with F expression
authors = User.objects.annotate(
    engagement_score=F('post_count') * 2 + F('comment_count')
)
```

৮৪.৪.3 Conditional Annotation

```python
from django.db.models import Case, When, Value, CharField, IntegerField

# Conditional string annotation
posts = Post.objects.annotate(
    popularity=Case(
        When(views__gte=1000, then=Value('Very Popular')),
        When(views__gte=500, then=Value('Popular')),
        When(views__gte=100, then=Value('Trending')),
        default=Value('Normal'),
        output_field=CharField()
    )
)

# Conditional integer annotation
posts = Post.objects.annotate(
    score=Case(
        When(views__gte=1000, then=Value(10)),
        When(views__gte=500, then=Value(5)),
        When(views__gte=100, then=Value(2)),
        default=Value(0),
        output_field=IntegerField()
    )
)

# Conditional with multiple conditions
posts = Post.objects.annotate(
    status_label=Case(
        When(is_published=True, views__gte=1000, then=Value('Featured')),
        When(is_published=True, then=Value('Published')),
        default=Value('Draft'),
        output_field=CharField()
    )
)
```

---

৮৪.5 annotate() এবং aggregate()-এর ব্যবহারিক উদাহরণ

৮৪.৫.१ Complete Blog Dashboard

```python
# views.py
from django.db.models import Count, Sum, Avg, Max, Min, Q
from django.utils import timezone
from datetime import timedelta
from django.shortcuts import render
from .models import Post, Category, Comment

def blog_dashboard(request):
    # Aggregate statistics
    stats = Post.objects.aggregate(
        total_posts=Count('id'),
        published_posts=Count('id', filter=Q(is_published=True)),
        draft_posts=Count('id', filter=Q(is_published=False)),
        total_views=Sum('views'),
        avg_views=Avg('views'),
        max_views=Max('views'),
        min_views=Min('views'),
        total_comments=Count('comments'),
        approved_comments=Count('comments', filter=Q(comments__is_approved=True)),
        pending_comments=Count('comments', filter=Q(comments__is_approved=False))
    )
    
    # Annotate posts with counts
    recent_posts = Post.objects.filter(is_published=True).annotate(
        comment_count=Count('comments'),
        approved_comments=Count('comments', filter=Q(comments__is_approved=True)),
        total_views=Sum('views')
    ).order_by('-created_at')[:10]
    
    # Annotate categories with post counts
    categories = Category.objects.annotate(
        post_count=Count('posts'),
        published_posts=Count('posts', filter=Q(posts__is_published=True)),
        total_views=Sum('posts__views'),
        comment_count=Count('posts__comments')
    ).order_by('-post_count')
    
    # Annotate authors with post stats
    from django.contrib.auth.models import User
    authors = User.objects.annotate(
        post_count=Count('posts'),
        published_posts=Count('posts', filter=Q(posts__is_published=True)),
        total_views=Sum('posts__views'),
        comment_count=Count('posts__comments')
    ).order_by('-post_count')[:10]
    
    # Recent activity
    recent_comments = Comment.objects.select_related('post', 'author').order_by('-created_at')[:10]
    
    context = {
        'stats': stats,
        'recent_posts': recent_posts,
        'categories': categories,
        'authors': authors,
        'recent_comments': recent_comments,
    }
    return render(request, 'blog/dashboard.html', context)
```

---

───────────

📝 সারাংশ (Summary)

· annotate() প্রতিটি Object-এ অতিরিক্ত ফিল্ড যোগ করে
· aggregate() পুরো QuerySet-এর উপর গণনা করে
· Count() সংখ্যা গণনা করে
· Sum() যোগফল বের করে
· Avg() গড় বের করে
· Max() সর্বোচ্চ মান বের করে
· Min() সর্বনিম্ন মান বের করে
· Q objects Filter-এর জন্য
· Case/When Conditional Annotation-এর জন্য

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
annotate() ভুলে যাওয়া N+1 Query Avoid করতে ব্যবহার করুন
aggregate() ভুল Dictionary রিটার্ন করে
Filter ভুল Q objects ব্যবহার করুন
Related Field ভুল সঠিক সম্পর্ক ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. annotate() ব্যবহার করুন: N+1 Query Problem সমাধানে।

```python
posts = Post.objects.annotate(comment_count=Count('comments'))
```

২. Q objects ব্যবহার করুন: Conditional Aggregation-এর জন্য।

```python
Count('comments', filter=Q(comments__is_approved=True))
```

৩. Case/When ব্যবহার করুন: Conditional Annotation-এর জন্য।

```python
Case(When(views__gte=1000, then=Value('Popular')))
```

---

🏋️ ব্যায়াম (Exercises)

১. annotate() ব্যবহার করে Comment Count যোগ করুন।

২. aggregate() ব্যবহার করে Total Views বের করুন।

৩. filter সহ annotate() ব্যবহার করুন।

৪. F expressions ব্যবহার করে Annotation করুন।

৫. Case/When ব্যবহার করে Conditional Annotation করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Analytics

```python
# views.py
from django.db.models import Count, Sum, Avg, Q
from django.shortcuts import render
from .models import Post, Category, Comment

def blog_analytics(request):
    # Stats
    stats = Post.objects.aggregate(
        total_posts=Count('id'),
        total_views=Sum('views'),
        avg_views=Avg('views'),
        total_comments=Count('comments')
    )
    
    # Category stats
    categories = Category.objects.annotate(
        post_count=Count('posts'),
        total_views=Sum('posts__views'),
        comment_count=Count('posts__comments')
    ).order_by('-post_count')
    
    # Popular posts
    popular = Post.objects.filter(is_published=True).annotate(
        comment_count=Count('comments')
    ).order_by('-views')[:5]
    
    return render(request, 'blog/analytics.html', {
        'stats': stats,
        'categories': categories,
        'popular': popular,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ annotate and aggregate:

```python
# courses/views.py
from django.db.models import Count, Sum, Avg, Q
from django.shortcuts import render
from .models import Course, Category, Enrollment

def course_dashboard(request):
    # Aggregations
    stats = Course.objects.aggregate(
        total_courses=Count('id'),
        active_courses=Count('id', filter=Q(is_active=True)),
        free_courses=Count('id', filter=Q(price=0)),
        total_students=Sum('enrollment_count'),
        avg_price=Avg('price'),
        avg_rating=Avg('rating')
    )
    
    # Categories with stats
    categories = Category.objects.annotate(
        course_count=Count('courses', filter=Q(courses__is_active=True)),
        total_students=Sum('courses__enrollment_count'),
        avg_price=Avg('courses__price'),
        avg_rating=Avg('courses__rating')
    ).order_by('-course_count')
    
    # Popular courses
    popular = Course.objects.filter(is_active=True).annotate(
        student_count=Count('enrollments'),
        avg_rating=Avg('reviews__rating')
    ).order_by('-student_count')[:5]
    
    # Top teachers
    from django.contrib.auth.models import User
    teachers = User.objects.annotate(
        course_count=Count('taught_courses'),
        total_students=Sum('taught_courses__enrollment_count'),
        avg_rating=Avg('taught_courses__rating')
    ).filter(course_count__gt=0).order_by('-total_students')[:5]
    
    return render(request, 'courses/dashboard.html', {
        'stats': stats,
        'categories': categories,
        'popular': popular,
        'teachers': teachers,
    })
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: annotate() এবং aggregate()-এর মধ্যে পার্থক্য কী?

উত্তর: annotate() প্রতিটি Object-এ ফিল্ড যোগ করে, aggregate() পুরো QuerySet-এর উপর গণনা করে।

---

প্রশ্ন ২: Count() ফাংশন কী করে?

উত্তর: Count() সম্পর্কিত Object-এর সংখ্যা গণনা করে। যেমন: Count('comments')।

---

প্রশ্ন ৩: filter সহ annotate() কীভাবে করবেন?

উত্তর: Count('comments', filter=Q(comments__is_approved=True)) ব্যবহার করে।

---

প্রশ্ন ৪: Sum() ফাংশন কী করে?

উত্তর: Sum() নির্দিষ্ট ফিল্ডের যোগফল বের করে। যেমন: Sum('views')।

---

প্রশ্ন ৫: Avg() ফাংশন কী করে?

উত্তর: Avg() নির্দিষ্ট ফিল্ডের গড় বের করে। যেমন: Avg('rating')।

---

প্রশ্ন ৬: Case/When কী?

উত্তর: Case/When Conditional Annotation-এর জন্য। শর্ত অনুযায়ী ভিন্ন মান দেয়।

---

প্রশ্ন ৭: annotate() দিয়ে N+1 Query Problem কীভাবে সমাধান করবেন?

উত্তর: annotate() দিয়ে সম্পর্কিত Object-এর গণনা আগে থেকেই করে দেয়, ফলে আলাদা Query করতে হয় না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 84 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই