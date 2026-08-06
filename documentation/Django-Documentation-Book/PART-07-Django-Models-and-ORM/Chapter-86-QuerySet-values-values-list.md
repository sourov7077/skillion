অধ্যায় ৮৬: QuerySet Methods (values, values_list)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে select_related এবং prefetch_related সম্পর্কে বিস্তারিত জানলাম। এখন QuerySet Methods - values, values_list সম্পর্কে অত্যন্ত বিস্তারিত জানবো। এই দুটি মেথড নির্দিষ্ট ফিল্ড (Specific Fields) বের করতে এবং পারফরম্যান্স (Performance) উন্নত করতে ব্যবহৃত হয়। এই অধ্যায়ে আমরা প্রতিটি মেথডের প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• values() মেথড
• values_list() মেথড
• flat=True
• named=True
• values() with annotate()
• values_list() with annotate()
• values() vs values_list()
• Performance Benefits
• Common Mistakes

───────────

৮৬.১ values() মেথড

৮৬.১.১ values() কী?

values() হলো Django ORM-এর একটি মেথড যা নির্দিষ্ট ফিল্ড (Specific Fields) এর ডিকশনারি লিস্ট (List of Dictionaries) রিটার্ন করে। এটি পুরো Model Object না এনে শুধু প্রয়োজনীয় ডেটা আনে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    views = models.IntegerField(default=0)
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)

# Basic values()
posts = Post.objects.values('title', 'views')
# Output: [{'title': 'Post 1', 'views': 10}, {'title': 'Post 2', 'views': 20}, ...]
# SQL: SELECT title, views FROM posts;

# All fields
posts = Post.objects.values()
# Output: [{'id': 1, 'title': 'Post 1', 'content': '...', ...}, ...]
# SQL: SELECT * FROM posts;

# Related field
posts = Post.objects.values('title', 'author__username')
# Output: [{'title': 'Post 1', 'author__username': 'john'}, ...]
# SQL: SELECT title, author_id FROM posts JOIN auth_user ON ...;
```

৮৬.১.2 values() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.values('title', 'views')
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শুধু Title এবং Views ফিল্ড আনার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
শুধু title এবং views কলাম SELECT করে এবং ডিকশনারি লিস্ট রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
পুরো Model Object আসত (সব ফিল্ড)।

───────────
Word 1: values
━━━━━━━━━━━━━━
অর্থ: ভ্যালু
উদ্দেশ্য: নির্দিষ্ট ফিল্ডের ডিকশনারি লিস্ট আনা
Returns: QuerySet (Dictionary list)

───────────
Word 2: 'title', 'views'
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Field Names
উদ্দেশ্য: কোন ফিল্ডগুলো আনতে হবে তা নির্ধারণ করে

───────────
SQL Generated:

```sql
SELECT title, views FROM posts;
```

───────────
Output:

```python
[
    {'title': 'Post 1', 'views': 10},
    {'title': 'Post 2', 'views': 20},
    {'title': 'Post 3', 'views': 30}
]
```

───────────
Line: posts = Post.objects.values('title', 'author__username')
──────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Related Field-এর ডেটা আনার জন্য।

───────────
SQL Generated:

```sql
SELECT posts.title, auth_user.username
FROM posts
JOIN auth_user ON posts.author_id = auth_user.id;
```

───────────
Output:

```python
[
    {'title': 'Post 1', 'author__username': 'john'},
    {'title': 'Post 2', 'author__username': 'alice'}
]
```

৮৬.১.3 values() with annotate()

```python
from django.db.models import Count, Sum, Avg

# values() with annotate()
posts = Post.objects.values('category').annotate(
    total=Count('id'),
    total_views=Sum('views')
)
# Output: [
#     {'category': 'Python', 'total': 5, 'total_views': 500},
#     {'category': 'Django', 'total': 3, 'total_views': 300}
# ]
# SQL: SELECT category, COUNT(id), SUM(views)
#      FROM posts GROUP BY category;

# values() with multiple annotate
posts = Post.objects.values('category', 'author').annotate(
    total=Count('id'),
    avg_views=Avg('views')
)
# Output: [
#     {'category': 'Python', 'author': 1, 'total': 3, 'avg_views': 150.0},
#     {'category': 'Python', 'author': 2, 'total': 2, 'avg_views': 100.0}
# ]

# values() with filter
posts = Post.objects.filter(is_published=True).values('category').annotate(
    total=Count('id')
)
```

৮৬.১.4 values() with order_by()

```python
# values() with order_by()
posts = Post.objects.values('category').annotate(
    total=Count('id')
).order_by('-total')
# Output: [
#     {'category': 'Python', 'total': 10},
#     {'category': 'Django', 'total': 5}
# ]

# values() with distinct()
posts = Post.objects.values('category').distinct()
# Output: [{'category': 'Python'}, {'category': 'Django'}]
```

---

৮৬.2 values_list() মেথড

৮৬.২.১ values_list() কী?

values_list() হলো Django ORM-এর একটি মেথড যা নির্দিষ্ট ফিল্ড (Specific Fields) এর টাপল লিস্ট (List of Tuples) রিটার্ন করে। এটি values()-এর মতো কিন্তু ডিকশনারির পরিবর্তে টাপল রিটার্ন করে।

```python
# Basic values_list()
posts = Post.objects.values_list('title', 'views')
# Output: [('Post 1', 10), ('Post 2', 20), ('Post 3', 30)]
# SQL: SELECT title, views FROM posts;

# Single field (with flat=True)
titles = Post.objects.values_list('title', flat=True)
# Output: ['Post 1', 'Post 2', 'Post 3']
# SQL: SELECT title FROM posts;

# Related field
posts = Post.objects.values_list('title', 'author__username')
# Output: [('Post 1', 'john'), ('Post 2', 'alice')]

# All fields
posts = Post.objects.values_list()
# Output: [(1, 'Post 1', '...', 10, False, ...), ...]
```

৮৬.২.2 values_list() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.values_list('title', 'views')
─────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শুধু Title এবং Views ফিল্ডের টাপল লিস্ট আনার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
শুধু title এবং views কলাম SELECT করে এবং টাপল লিস্ট রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
values() ব্যবহার করতে হতো (ডিকশনারি)।

───────────
Word 1: values_list
━━━━━━━━━━━━━━━━━━
অর্থ: ভ্যালু লিস্ট
উদ্দেশ্য: নির্দিষ্ট ফিল্ডের টাপল লিস্ট আনা
Returns: QuerySet (Tuple list)

───────────
SQL Generated:

```sql
SELECT title, views FROM posts;
```

───────────
Output:

```python
[
    ('Post 1', 10),
    ('Post 2', 20),
    ('Post 3', 30)
]
```

───────────
Line: titles = Post.objects.values_list('title', flat=True)
───────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শুধু Title ফিল্ডের ফ্ল্যাট লিস্ট আনার জন্য।

───────────
Word 1: flat=True
━━━━━━━━━━━━━━━━━
অর্থ: ফ্ল্যাট
উদ্দেশ্য: Single Field-এর জন্য Tuple না হয়ে সরাসরি Value রিটার্ন করে

───────────
Output:

```python
['Post 1', 'Post 2', 'Post 3']
```

───────────
Line: posts = Post.objects.values_list('title', 'views', named=True)
───────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Named Tuple রিটার্ন করার জন্য।

───────────
Word 1: named=True
━━━━━━━━━━━━━━━━━━━
অর্থ: নেমড
উদ্দেশ্য: Named Tuple রিটার্ন করে (Django 3.1+)

───────────
Output:

```python
[
    Row(title='Post 1', views=10),
    Row(title='Post 2', views=20)
]
```

৮৬.২.3 values_list() with annotate()

```python
from django.db.models import Count, Sum

# values_list() with annotate()
posts = Post.objects.values_list('category').annotate(
    total=Count('id')
)
# Output: [('Python', 5), ('Django', 3)]

# values_list() with multiple annotate
posts = Post.objects.values_list('category', 'author').annotate(
    total=Count('id')
)
# Output: [('Python', 1, 3), ('Python', 2, 2)]

# values_list() with flat and annotate
categories = Post.objects.values_list('category', flat=True).annotate(
    total=Count('id')
)
# Output: ['Python', 'Django'] (flat=True works for single field)
```

---

৮৬.3 values() vs values_list()

৮৬.৩.১ Comparison

দিক values() values_list()
Return Type List of Dictionaries List of Tuples
Field Access item['field'] item[0], item[1]
Performance Slower (Dict overhead) Faster (Tuple overhead)
Readability More readable Less readable
Use Case When field names matter When order matters
flat=True N/A Single field flatten

৮৬.৩.2 When to Use

```python
# Use values() when you need field names
posts = Post.objects.values('title', 'views')
for post in posts:
    print(f"{post['title']}: {post['views']} views")

# Use values_list() when you need performance
posts = Post.objects.values_list('title', 'views')
for title, views in posts:
    print(f"{title}: {views} views")

# Use values_list(flat=True) for single field
titles = Post.objects.values_list('title', flat=True)
for title in titles:
    print(title)

# Use values_list(named=True) for readable access (Django 3.1+)
posts = Post.objects.values_list('title', 'views', named=True)
for post in posts:
    print(f"{post.title}: {post.views} views")
```

---

৮৬.4 Performance Benefits

৮৬.৪.১ Memory Usage

```python
# Without values() - Full Model Objects
posts = Post.objects.all()
for post in posts:
    print(post.title)  # Full object in memory

# With values() - Only specified fields
posts = Post.objects.values('title', 'views')
for post in posts:
    print(post['title'])  # Only title and views in memory

# With values_list() - Only specified fields (tuple)
posts = Post.objects.values_list('title', 'views')
for title, views in posts:
    print(title)  # Only title and views in memory (tuple)
```

৮৬.৪.2 Query Performance

```python
# Without values() - SELECT *
posts = Post.objects.all()
# SQL: SELECT * FROM posts;

# With values() - SELECT specific fields
posts = Post.objects.values('title', 'views')
# SQL: SELECT title, views FROM posts;

# With values_list() - SELECT specific fields
posts = Post.objects.values_list('title', 'views')
# SQL: SELECT title, views FROM posts;
```

৮৬.৪.3 Bulk Operations

```python
# Get all titles for bulk update
titles = Post.objects.values_list('title', flat=True)
# Output: ['Post 1', 'Post 2', ...]

# Get all IDs for bulk delete
ids = Post.objects.filter(is_published=False).values_list('id', flat=True)
Post.objects.filter(id__in=ids).delete()

# Get all categories with counts
categories = Post.objects.values('category').annotate(
    total=Count('id')
).order_by('-total')
# Output: [{'category': 'Python', 'total': 10}, ...]
```

---

৮৬.5 Advanced values() and values_list()

৮৬.৫.१ Nested values()

```python
# Nested values with related fields
posts = Post.objects.values(
    'id',
    'title',
    'author__username',
    'author__email',
    'category__name'
)
# Output: [
#     {
#         'id': 1,
#         'title': 'Post 1',
#         'author__username': 'john',
#         'author__email': 'john@example.com',
#         'category__name': 'Python'
#     },
#     ...
# ]

# Nested values_list
posts = Post.objects.values_list(
    'id',
    'title',
    'author__username',
    'category__name'
)
# Output: [(1, 'Post 1', 'john', 'Python'), ...]
```

৮৬.৫.२ values() with F Expressions

```python
from django.db.models import F, Value
from django.db.models.functions import Concat

# F expression in values
posts = Post.objects.values(
    'title',
    total_views=F('views') * 2
)
# Output: [{'title': 'Post 1', 'total_views': 20}, ...]

# Concat in values
posts = Post.objects.values(
    full_title=Concat('title', Value(' - '), 'author__username')
)
# Output: [{'full_title': 'Post 1 - john'}, ...]
```

৮৬.৫.३ values_list() with F Expressions

```python
from django.db.models import F

# F expression in values_list
posts = Post.objects.values_list(
    'title',
    F('views') * 2
)
# Output: [('Post 1', 20), ('Post 2', 40)]

# With flat=True
titles = Post.objects.values_list(
    Concat('title', Value(' - '), 'author__username'),
    flat=True
)
# Output: ['Post 1 - john', 'Post 2 - alice']
```

---

৮৬.6 values() এবং values_list()-এর ব্যবহারিক উদাহরণ

৮৬.৬.१ Complete Blog with values()

```python
# views.py
from django.db.models import Count, Sum, Avg
from django.shortcuts import render
from .models import Post, Category

def blog_stats(request):
    # Category stats with values()
    category_stats = Post.objects.values('category__name').annotate(
        total_posts=Count('id'),
        total_views=Sum('views'),
        avg_views=Avg('views')
    ).order_by('-total_posts')
    # Output: [
    #     {'category__name': 'Python', 'total_posts': 10, 'total_views': 500, 'avg_views': 50.0},
    #     ...
    # ]
    
    # Author stats with values()
    author_stats = Post.objects.values('author__username').annotate(
        total_posts=Count('id'),
        total_views=Sum('views')
    ).order_by('-total_posts')
    
    # Daily stats with values_list()
    daily_stats = Post.objects.values_list(
        'created_at__date'
    ).annotate(
        total=Count('id')
    ).order_by('created_at__date')
    # Output: [('2024-01-01', 5), ('2024-01-02', 3)]
    
    # Top categories with values_list(flat=True)
    top_categories = Post.objects.values_list(
        'category__name', flat=True
    ).annotate(
        total=Count('id')
    ).order_by('-total')[:5]
    # Output: ['Python', 'Django', 'JavaScript']
    
    return render(request, 'blog/stats.html', {
        'category_stats': category_stats,
        'author_stats': author_stats,
        'daily_stats': daily_stats,
        'top_categories': top_categories,
    })
```

৮৬.৬.2 Data Export with values_list()

```python
# views.py
import csv
from django.http import HttpResponse
from .models import Post

def export_posts_csv(request):
    # Create CSV response
    response = HttpResponse(content_type='text/csv')
    response['Content-Disposition'] = 'attachment; filename="posts.csv"'
    
    writer = csv.writer(response)
    
    # Write header
    writer.writerow(['ID', 'Title', 'Author', 'Views', 'Created'])
    
    # Write data using values_list()
    posts = Post.objects.values_list(
        'id',
        'title',
        'author__username',
        'views',
        'created_at'
    )
    
    for post in posts:
        writer.writerow(post)
    
    return response

def export_category_stats(request):
    # Export category statistics
    response = HttpResponse(content_type='text/csv')
    response['Content-Disposition'] = 'attachment; filename="category_stats.csv"'
    
    writer = csv.writer(response)
    writer.writerow(['Category', 'Total Posts', 'Total Views'])
    
    # Using values() for dictionary access
    stats = Post.objects.values('category__name').annotate(
        total_posts=Count('id'),
        total_views=Sum('views')
    ).order_by('-total_posts')
    
    for stat in stats:
        writer.writerow([
            stat['category__name'],
            stat['total_posts'],
            stat['total_views']
        ])
    
    return response
```

---

───────────

📝 সারাংশ (Summary)

· values() নির্দিষ্ট ফিল্ডের ডিকশনারি লিস্ট রিটার্ন করে
· values_list() নির্দিষ্ট ফিল্ডের টাপল লিস্ট রিটার্ন করে
· flat=True Single Field-এর জন্য সরাসরি Value রিটার্ন করে
· named=True Named Tuple রিটার্ন করে (Django 3.1+)
· annotate() এর সাথে values() ব্যবহার করা যায়
· Performance values_list() দ্রুত (Tuple overhead কম)

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
values() এর পরে filter() আগে filter() তারপর values()
values_list() এর সাথে flat=True ভুলে যাওয়া Single Field-এ flat=True দিন
values() এর সাথে prefetch_related values() prefetch_related কাজ করে না

---

💡 পেশাদার টিপস (Professional Tips)

১. values_list() ব্যবহার করুন: Performance-এর জন্য।

```python
posts = Post.objects.values_list('title', 'views')
```

২. flat=True ব্যবহার করুন: Single Field-এর জন্য।

```python
titles = Post.objects.values_list('title', flat=True)
```

৩. named=True ব্যবহার করুন: Readability-এর জন্য (Django 3.1+)।

```python
posts = Post.objects.values_list('title', 'views', named=True)
```

---

🏋️ ব্যায়াম (Exercises)

১. values() ব্যবহার করে Title এবং Views দেখান।

২. values_list() ব্যবহার করে Title এবং Views দেখান।

৩. flat=True ব্যবহার করে Title লিস্ট দেখান।

৪. values() এর সাথে annotate() ব্যবহার করে Category Stats দেখান।

৫. values_list() এর সাথে named=True ব্যবহার করে দেখান।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Data Exporter

```python
# views.py
from django.db.models import Count, Sum
from django.http import HttpResponse
import csv
from .models import Post

def export_data(request):
    # Using values_list for performance
    posts = Post.objects.values_list(
        'id',
        'title',
        'author__username',
        'views',
        'created_at'
    )
    
    # Using values for dictionary access
    stats = Post.objects.values('category__name').annotate(
        total=Count('id'),
        total_views=Sum('views')
    )
    
    return render(request, 'blog/export.html', {
        'posts': posts,
        'stats': stats,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ values and values_list:

```python
# courses/views.py
from django.db.models import Count, Sum, Avg
from django.shortcuts import render
from .models import Course, Enrollment

def course_stats(request):
    # Category stats with values()
    category_stats = Course.objects.filter(is_active=True).values('category__name').annotate(
        total_courses=Count('id'),
        total_students=Sum('enrollment_count'),
        avg_price=Avg('price'),
        avg_rating=Avg('rating')
    ).order_by('-total_courses')
    
    # Enrollment stats with values_list()
    enrollment_stats = Enrollment.objects.values_list(
        'course__title'
    ).annotate(
        total=Count('id')
    ).order_by('-total')[:10]
    
    # Popular courses with values_list(flat=True)
    popular_courses = Course.objects.filter(is_active=True).values_list(
        'title', flat=True
    ).annotate(
        total_students=Sum('enrollment_count')
    ).order_by('-total_students')[:5]
    
    # Student progress with values()
    progress_stats = Enrollment.objects.values('student__username').annotate(
        total_courses=Count('id'),
        completed_courses=Count('id', filter=Q(is_completed=True)),
        avg_progress=Avg('progress')
    ).order_by('-total_courses')
    
    return render(request, 'courses/stats.html', {
        'category_stats': category_stats,
        'enrollment_stats': enrollment_stats,
        'popular_courses': popular_courses,
        'progress_stats': progress_stats,
    })
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: values() এবং values_list()-এর মধ্যে পার্থক্য কী?

উত্তর: values() ডিকশনারি লিস্ট রিটার্ন করে, values_list() টাপল লিস্ট রিটার্ন করে। values() বেশি রিডেবল, values_list() দ্রুত।

---

প্রশ্ন ২: flat=True কী করে?

উত্তর: flat=True Single Field-এর জন্য Tuple না হয়ে সরাসরি Value রিটার্ন করে। যেমন: ['Post 1', 'Post 2']।

---

প্রশ্ন ৩: named=True কী করে?

উত্তর: named=True Named Tuple রিটার্ন করে (Django 3.1+)। post.title এর মতো অ্যাক্সেস করা যায়।

---

প্রশ্ন ৪: values() এর সাথে annotate() কীভাবে ব্যবহার করবেন?

উত্তর: values('field').annotate(Count('id')) ব্যবহার করে। GROUP BY তৈরি করে।

---

প্রশ্ন ৫: values() এবং values_list() এর পারফরম্যান্স পার্থক্য কী?

উত্তর: values_list() দ্রুত (Tuple overhead কম), values() ধীর (Dictionary overhead বেশি)।

---

প্রশ্ন ৬: values() এর সাথে prefetch_related() কাজ করে?

উত্তর: না, values() prefetch_related() কাজ করে না। prefetch_related() Model Objects-এর জন্য।

---

প্রশ্ন ৭: values_list() এর সাথে flat=True এবং named=True একসাথে ব্যবহার করা যায়?

উত্তর: না, flat=True single field-এর জন্য, named=True multiple fields-এর জন্য। একসাথে ব্যবহার করা যায় না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 86 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই