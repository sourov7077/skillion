অধ্যায় ৮১: QuerySet API

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Model Managers সম্পর্কে বিস্তারিত জানলাম। এখন QuerySet API (কোয়েরিসেট এপিআই) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। QuerySet হলো Django ORM-এর হৃদয়—এটি ডেটাবেস থেকে ডেটা পুনরুদ্ধার, ফিল্টার, অর্ডার, এবং অন্যান্য অপারেশন করে। এই অধ্যায়ে আমরা QuerySet API-এর প্রতিটি দিক, প্রতিটি মেথড, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• QuerySet কী এবং কেন এটি দরকার
• QuerySet Methods (all, get, filter, exclude)
• Field Lookups
• Ordering Methods
• Limiting Methods
• Aggregation Methods
• Annotation Methods
• Advanced Methods
• QuerySet Chaining
• QuerySet-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৮১.১ QuerySet কী?

৮১.১.১ QuerySet-এর সংজ্ঞা

QuerySet (কোয়েরিসেট) হলো Django ORM-এর একটি শক্তিশালী (Powerful) এবং লেজি (Lazy) অবজেক্ট যা ডেটাবেস থেকে অবজেক্টের তালিকা (List of Objects) পুনরুদ্ধার করে। এটি Filter, Order, Aggregate, এবং অন্যান্য অপারেশন করতে দেয়।

সহজ ভাষায়: QuerySet হলো ডেটাবেস কোয়েরির Python সংস্করণ—আপনি Python কোড লেখেন, Django তা SQL-এ রূপান্তর করে এবং ডেটাবেস থেকে ডেটা আনে।

৮১.১.2 QuerySet-এর সাদৃশ্য (Analogy)

QuerySet বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরিতে আছেন। আপনি লাইব্রেরিয়ানকে (QuerySet) বলেন—"আমাকে সব বই দাও যারা 'Django' শব্দটি আছে, এবং সেগুলো প্রকাশনার তারিখ অনুযায়ী সাজাও।"

QuerySet ঠিক তেমনই—আপনি Python-এ শর্ত দেন, Django তা SQL-এ রূপান্তর করে এবং ডেটা আনে।

৮১.১.3 QuerySet-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Lazy প্রয়োজন না হলে Query চালায় না
Chainable একাধিক Method চেইন করা যায়
Iterable লুপ করা যায়
Slicable স্লাইস করা যায়
Pickleable Pickle করা যায়
Caching প্রথম Query-এর ফলাফল Cache করে

৮১.১.4 QuerySet Lifecycle

```
1. QuerySet তৈরি হয় (লেজি)
2. Method চেইন হয়
3. Evaluation হয় (Iterate, len, list)
4. SQL Query চালায়
5. ডেটা আনে
6. Cache করে
```

---

৮১.2 QuerySet Methods

৮১.২.১ Basic Methods

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)

# views.py
from .models import Post

# all() - সব রেকর্ড
posts = Post.objects.all()
# SQL: SELECT * FROM posts;

# get() - একটি রেকর্ড (না পেলে DoesNotExist)
post = Post.objects.get(id=1)
# SQL: SELECT * FROM posts WHERE id = 1;

# filter() - শর্ত অনুযায়ী ফিল্টার
posts = Post.objects.filter(is_published=True)
# SQL: SELECT * FROM posts WHERE is_published = 1;

# exclude() - শর্ত বাদ দিয়ে
posts = Post.objects.exclude(is_published=False)
# SQL: SELECT * FROM posts WHERE NOT (is_published = 0);

# first() - প্রথম রেকর্ড
post = Post.objects.first()
# SQL: SELECT * FROM posts LIMIT 1;

# last() - শেষ রেকর্ড
post = Post.objects.last()
# SQL: SELECT * FROM posts ORDER BY id DESC LIMIT 1;

# count() - সংখ্যা
count = Post.objects.count()
# SQL: SELECT COUNT(*) FROM posts;

# exists() - আছে কিনা
exists = Post.objects.filter(title='Hello').exists()
# SQL: SELECT (1) AS "a" FROM posts WHERE title = 'Hello' LIMIT 1;
```

৮১.২.2 Basic Methods-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.all()
────────────────────────────────────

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

───────────
Word 2: objects
━━━━━━━━━━━━━━━
অর্থ: Manager

───────────
Word 3: all()
━━━━━━━━━━━━━
অর্থ: সব রেকর্ড

───────────
Line: post = Post.objects.get(id=1)
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একটি রেকর্ড পেতে।

───────────
Word 1: get
━━━━━━━━━━━━━
অর্থ: Get Method

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE id = 1;
```

───────────
Line: posts = Post.objects.filter(is_published=True)
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শর্ত অনুযায়ী ফিল্টার করতে।

───────────
Word 1: filter
━━━━━━━━━━━━━━━
অর্থ: Filter Method

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE is_published = 1;
```

───────────
Line: posts = Post.objects.exclude(is_published=False)
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শর্ত বাদ দিয়ে পেতে।

───────────
Word 1: exclude
━━━━━━━━━━━━━━━
অর্থ: Exclude Method

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE NOT (is_published = 0);
```

───────────
Line: count = Post.objects.count()
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
রেকর্ড সংখ্যা পেতে।

───────────
Word 1: count
━━━━━━━━━━━━━━━
অর্থ: Count Method

───────────
SQL Generated:

```sql
SELECT COUNT(*) FROM posts;
```

---

৮১.৩ Field Lookups

৮১.৩.১ Comparison Lookups

```python
from django.db.models import Q

# Exact match
Post.objects.filter(title__exact='Hello')
Post.objects.filter(title='Hello')
# SQL: WHERE title = 'Hello';

# Case-insensitive exact
Post.objects.filter(title__iexact='hello')
# SQL: WHERE title ILIKE 'hello';

# Contains
Post.objects.filter(title__contains='ello')
# SQL: WHERE title LIKE '%ello%';

# Case-insensitive contains
Post.objects.filter(title__icontains='ello')
# SQL: WHERE title ILIKE '%ello%';

# Starts with
Post.objects.filter(title__startswith='H')
# SQL: WHERE title LIKE 'H%';

# Ends with
Post.objects.filter(title__endswith='o')
# SQL: WHERE title LIKE '%o';

# Greater than
Post.objects.filter(views__gt=100)
# SQL: WHERE views > 100;

# Greater than or equal
Post.objects.filter(views__gte=100)
# SQL: WHERE views >= 100;

# Less than
Post.objects.filter(views__lt=100)
# SQL: WHERE views < 100;

# Less than or equal
Post.objects.filter(views__lte=100)
# SQL: WHERE views <= 100;

# In
Post.objects.filter(id__in=[1, 2, 3])
# SQL: WHERE id IN (1, 2, 3);

# Range
Post.objects.filter(id__range=[1, 10])
# SQL: WHERE id BETWEEN 1 AND 10;

# Is null
Post.objects.filter(author__isnull=True)
# SQL: WHERE author_id IS NULL;

# Regex
Post.objects.filter(title__regex=r'^Hello')
# SQL: WHERE title ~ '^Hello';

# Iregex
Post.objects.filter(title__iregex=r'^hello')
# SQL: WHERE title ~* '^hello';
```

৮১.৩.২ Date Lookups

```python
from django.utils import timezone

# Year
Post.objects.filter(created_at__year=2024)
# SQL: WHERE YEAR(created_at) = 2024;

# Month
Post.objects.filter(created_at__month=1)
# SQL: WHERE MONTH(created_at) = 1;

# Day
Post.objects.filter(created_at__day=15)
# SQL: WHERE DAY(created_at) = 15;

# Week day
Post.objects.filter(created_at__week_day=1)
# SQL: WHERE DAYOFWEEK(created_at) = 1;

# Hour
Post.objects.filter(created_at__hour=10)
# SQL: WHERE HOUR(created_at) = 10;

# Minute
Post.objects.filter(created_at__minute=30)
# SQL: WHERE MINUTE(created_at) = 30;

# Second
Post.objects.filter(created_at__second=0)
# SQL: WHERE SECOND(created_at) = 0;

# Date
Post.objects.filter(created_at__date='2024-01-15')
# SQL: WHERE DATE(created_at) = '2024-01-15';

# Range
Post.objects.filter(created_at__range=['2024-01-01', '2024-12-31'])
# SQL: WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';
```

৮১.৩.৩ Related Field Lookups

```python
# ForeignKey
Post.objects.filter(author__username='john')
# SQL: JOIN auth_user ON posts.author_id = auth_user.id WHERE auth_user.username = 'john';

# Nested ForeignKey
Post.objects.filter(author__profile__bio__icontains='python')
# SQL: JOIN auth_user ON ... JOIN profiles ON ... WHERE profiles.bio LIKE '%python%';

# ManyToMany
Post.objects.filter(tags__name='django')
# SQL: JOIN posts_tags ON ... JOIN tags ON ... WHERE tags.name = 'django';

# Count in related field
Post.objects.filter(comments__is_approved=True)
# SQL: JOIN comments ON ... WHERE comments.is_approved = 1;

# Exists in related field
Post.objects.filter(comments__isnull=False)
# SQL: WHERE EXISTS (SELECT 1 FROM comments WHERE comments.post_id = posts.id);

# Not exists
Post.objects.filter(comments__isnull=True)
# SQL: WHERE NOT EXISTS (SELECT 1 FROM comments WHERE comments.post_id = posts.id);
```

---

৮১.4 Ordering Methods

৮১.৪.১ order_by()

```python
# Ascending
posts = Post.objects.order_by('title')
# SQL: SELECT * FROM posts ORDER BY title ASC;

# Descending
posts = Post.objects.order_by('-title')
# SQL: SELECT * FROM posts ORDER BY title DESC;

# Multiple fields
posts = Post.objects.order_by('-created_at', 'title')
# SQL: SELECT * FROM posts ORDER BY created_at DESC, title ASC;

# Random
posts = Post.objects.order_by('?')
# SQL: SELECT * FROM posts ORDER BY RANDOM();

# Related field
posts = Post.objects.order_by('author__username')
# SQL: JOIN auth_user ... ORDER BY auth_user.username ASC;

# Model Meta ordering
class Post(models.Model):
    class Meta:
        ordering = ['-created_at']
# Default ordering

# latest() and earliest()
post = Post.objects.latest('created_at')
# SQL: SELECT * FROM posts ORDER BY created_at DESC LIMIT 1;

post = Post.objects.earliest('created_at')
# SQL: SELECT * FROM posts ORDER BY created_at ASC LIMIT 1;

# reverse()
posts = Post.objects.order_by('created_at').reverse()
# SQL: SELECT * FROM posts ORDER BY created_at DESC;
```

---

৮১.5 Limiting Methods

৮১.৫.১ Slicing

```python
# First 5 posts
posts = Post.objects.all()[:5]
# SQL: SELECT * FROM posts LIMIT 5;

# Posts 5 to 10
posts = Post.objects.all()[5:10]
# SQL: SELECT * FROM posts LIMIT 5 OFFSET 5;

# Last 5 posts (not efficient)
posts = Post.objects.all().order_by('-id')[:5]
# SQL: SELECT * FROM posts ORDER BY id DESC LIMIT 5;

# First 10 posts with offset
posts = Post.objects.all()[10:20]
# SQL: SELECT * FROM posts LIMIT 10 OFFSET 10;
```

৮১.৫.२ distinct()

```python
# Distinct
posts = Post.objects.values('category').distinct()
# SQL: SELECT DISTINCT category FROM posts;

# Distinct with specific fields
posts = Post.objects.values('category', 'author').distinct()
# SQL: SELECT DISTINCT category, author FROM posts;

# Distinct with ordering
posts = Post.objects.order_by('category').values('category').distinct()
# SQL: SELECT DISTINCT category FROM posts ORDER BY category;

# Distinct with PostgreSQL (Django 3.2+)
posts = Post.objects.distinct('category')
# SQL: SELECT DISTINCT ON (category) * FROM posts;
```

---

৮১.6 Aggregation Methods

৮১.৬.১ Aggregation Functions

```python
from django.db.models import Count, Sum, Avg, Max, Min, StdDev, Variance

# Count
total_posts = Post.objects.count()
# SQL: SELECT COUNT(*) FROM posts;

# Count with filter
published_count = Post.objects.filter(is_published=True).count()
# SQL: SELECT COUNT(*) FROM posts WHERE is_published = 1;

# Sum
total_views = Post.objects.aggregate(Sum('views'))
# SQL: SELECT SUM(views) FROM posts;

# Average
avg_views = Post.objects.aggregate(Avg('views'))
# SQL: SELECT AVG(views) FROM posts;

# Max
max_views = Post.objects.aggregate(Max('views'))
# SQL: SELECT MAX(views) FROM posts;

# Min
min_views = Post.objects.aggregate(Min('views'))
# SQL: SELECT MIN(views) FROM posts;

# Multiple aggregations
stats = Post.objects.aggregate(
    total=Count('id'),
    total_views=Sum('views'),
    avg_views=Avg('views'),
    max_views=Max('views'),
    min_views=Min('views'),
    std_dev=StdDev('views'),
    variance=Variance('views'),
)
# SQL: SELECT COUNT(id), SUM(views), AVG(views), MAX(views), MIN(views),
#       STDDEV(views), VARIANCE(views) FROM posts;
```

৮১.৬.২ Aggregation with Filter

```python
from django.db.models import Count, Q

# Count with condition
posts = Post.objects.aggregate(
    total=Count('id'),
    published=Count('id', filter=Q(is_published=True)),
    draft=Count('id', filter=Q(is_published=False)),
)
# SQL: SELECT COUNT(id), COUNT(id) FILTER (WHERE is_published = 1),
#       COUNT(id) FILTER (WHERE is_published = 0) FROM posts;

# Sum with condition
stats = Post.objects.aggregate(
    total_views=Sum('views'),
    published_views=Sum('views', filter=Q(is_published=True)),
)
```

---

৮১.7 Annotation Methods

৮১.৭.১ Basic Annotation

```python
from django.db.models import Count, Sum, Avg, Q, F, Value, CharField
from django.db.models.functions import Concat, Length

# Count comments per post
posts = Post.objects.annotate(
    comment_count=Count('comments')
)
# SQL: SELECT posts.*, COUNT(comments.id) AS comment_count
#       FROM posts LEFT JOIN comments ON posts.id = comments.post_id
#       GROUP BY posts.id;

# Sum views per post
posts = Post.objects.annotate(
    total_views=Sum('views')
)

# Average rating per post
posts = Post.objects.annotate(
    avg_rating=Avg('ratings__value')
)

# Multiple annotations
posts = Post.objects.annotate(
    comment_count=Count('comments'),
    total_views=Sum('views'),
    avg_rating=Avg('ratings__value')
)

# Conditional annotation
posts = Post.objects.annotate(
    published_comments=Count('comments', filter=Q(comments__is_approved=True)),
    pending_comments=Count('comments', filter=Q(comments__is_approved=False))
)

# F expression annotation
posts = Post.objects.annotate(
    total_score=F('views') * 2
)

# Concat annotation
posts = Post.objects.annotate(
    full_title=Concat('title', Value(' - '), 'author__username')
)

# Length annotation
posts = Post.objects.annotate(
    content_length=Length('content')
)
```

৮১.৭.২ Annotation with Related Models

```python
from django.db.models import Count, Sum, Avg, Q

# Count per category
categories = Category.objects.annotate(
    post_count=Count('posts')
)
# SQL: SELECT categories.*, COUNT(posts.id) AS post_count
#       FROM categories LEFT JOIN posts ON categories.id = posts.category_id
#       GROUP BY categories.id;

# Count with filter
categories = Category.objects.annotate(
    published_posts=Count('posts', filter=Q(posts__is_published=True)),
    draft_posts=Count('posts', filter=Q(posts__is_published=False))
)

# Sum views per category
categories = Category.objects.annotate(
    total_views=Sum('posts__views')
)

# Average rating per category
categories = Category.objects.annotate(
    avg_rating=Avg('posts__ratings__value')
)

# Multiple annotations
categories = Category.objects.annotate(
    post_count=Count('posts'),
    published_posts=Count('posts', filter=Q(posts__is_published=True)),
    total_views=Sum('posts__views'),
    avg_rating=Avg('posts__ratings__value')
)
```

---

৮১.8 Advanced Methods

৮১.৮.१ select_related()

```python
# Without select_related (N+1 queries)
posts = Post.objects.all()
for post in posts:
    print(post.author.username)  # Query each time

# With select_related (1 query)
posts = Post.objects.select_related('author', 'category').all()
for post in posts:
    print(post.author.username)  # Already fetched

# With nested select_related
posts = Post.objects.select_related(
    'author',
    'author__profile',
    'category'
).all()

# SQL generated:
# SELECT posts.*, auth_user.*, profiles.*, category.*
# FROM posts
# LEFT JOIN auth_user ON posts.author_id = auth_user.id
# LEFT JOIN profiles ON auth_user.id = profiles.user_id
# LEFT JOIN category ON posts.category_id = category.id;
```

৮১.৮.२ prefetch_related()

```python
# Without prefetch_related (N+1 queries)
posts = Post.objects.all()
for post in posts:
    tags = post.tags.all()  # Query each time

# With prefetch_related (2 queries)
posts = Post.objects.prefetch_related('tags', 'comments').all()
for post in posts:
    tags = post.tags.all()  # Already fetched
    comments = post.comments.all()  # Already fetched

# With nested prefetch_related
from django.db.models import Prefetch

posts = Post.objects.prefetch_related(
    'tags',
    'comments',
    Prefetch('comments', queryset=Comment.objects.filter(is_approved=True)),
    Prefetch('tags', queryset=Tag.objects.filter(is_active=True))
).all()

# SQL generated:
# SELECT * FROM posts;
# SELECT * FROM tags INNER JOIN posts_tags ON ...
# SELECT * FROM comments WHERE post_id IN (...);
```

৮১.৮.৩ only() and defer()

```python
# only() - Load specific fields
posts = Post.objects.only('title', 'content')
# SQL: SELECT id, title, content FROM posts;

# defer() - Defer specific fields
posts = Post.objects.defer('content', 'views')
# SQL: SELECT id, title, is_published, created_at FROM posts;

# Chaining only() and defer()
posts = Post.objects.only('title').defer('content')
# SQL: SELECT id, title FROM posts;
```

৮১.৮.৪ values() and values_list()

```python
# values() - Dictionary list
posts = Post.objects.values('title', 'author__username')
# SQL: SELECT title, author_id FROM posts;
# Output: [{'title': 'Hello', 'author__username': 'john'}, ...]

# values_list() - Tuple list
posts = Post.objects.values_list('title', 'author__username')
# Output: [('Hello', 'john'), ...]

# values_list(flat=True) - Single field list
titles = Post.objects.values_list('title', flat=True)
# Output: ['Hello', 'World', ...]

# values_list() with named=True (Django 3.1+)
posts = Post.objects.values_list('title', 'author__username', named=True)
# Output: [Row(title='Hello', author__username='john'), ...]
```

৮১.৮.৫ union(), intersection(), difference()

```python
# union() - Combine querysets
q1 = Post.objects.filter(is_published=True)
q2 = Post.objects.filter(is_featured=True)
posts = q1.union(q2)
# SQL: SELECT * FROM posts WHERE is_published = 1
#       UNION
#       SELECT * FROM posts WHERE is_featured = 1;

# intersection() - Common querysets
posts = q1.intersection(q2)
# SQL: SELECT * FROM posts WHERE is_published = 1
#       INTERSECT
#       SELECT * FROM posts WHERE is_featured = 1;

# difference() - Difference querysets
posts = q1.difference(q2)
# SQL: SELECT * FROM posts WHERE is_published = 1
#       EXCEPT
#       SELECT * FROM posts WHERE is_featured = 1;
```

---

৮১.9 QuerySet Chaining

৮১.৯.१ Chaining Example

```python
# Chainable methods
posts = (Post.objects
         .filter(is_published=True)
         .select_related('author', 'category')
         .prefetch_related('tags')
         .annotate(comment_count=Count('comments'))
         .filter(comment_count__gte=5)
         .order_by('-created_at')
         [:10])

# SQL Generated (simplified):
# SELECT posts.*, auth_user.*, category.*,
#        COUNT(comments.id) AS comment_count
# FROM posts
# LEFT JOIN auth_user ON posts.author_id = auth_user.id
# LEFT JOIN category ON posts.category_id = category.id
# LEFT JOIN comments ON posts.id = comments.post_id
# WHERE posts.is_published = 1
# GROUP BY posts.id
# HAVING COUNT(comments.id) >= 5
# ORDER BY posts.created_at DESC
# LIMIT 10;
```

৮১.৯.2 Lazy Evaluation

```python
# Lazy - No query executed
qs = Post.objects.filter(is_published=True)
qs = qs.select_related('author')
qs = qs.order_by('-created_at')

# Evaluation - Query executed
posts = list(qs)  # Query executed
# OR
for post in qs:  # Query executed
    print(post.title)
# OR
len(qs)  # Query executed

# Caching
posts = Post.objects.filter(is_published=True)
print(posts[0])  # Query executed, cached
print(posts[1])  # From cache (no query)
```

---

৮১.10 QuerySet API-এর ব্যবহারিক উদাহরণ

৮১.১০.१ Complete Blog QuerySet

```python
# views.py
from django.db.models import Count, Sum, Avg, Q
from django.shortcuts import render
from .models import Post, Category, Tag, Comment

def blog_home(request):
    # Basic queries
    featured_posts = Post.objects.filter(
        is_featured=True,
        is_published=True
    ).select_related('author')[:3]
    
    # Annotated queries
    posts = Post.objects.filter(is_published=True).annotate(
        comment_count=Count('comments'),
        total_views=Sum('views')
    ).select_related('author', 'category').prefetch_related('tags').order_by('-created_at')
    
    # Category with annotations
    categories = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True)),
        total_views=Sum('posts__views')
    ).order_by('-post_count')
    
    # Tag with annotations
    tags = Tag.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    ).filter(post_count__gt=0).order_by('-post_count')[:10]
    
    # Search with complex filter
    search = request.GET.get('search')
    if search:
        posts = posts.filter(
            Q(title__icontains=search) |
            Q(content__icontains=search) |
            Q(author__username__icontains=search) |
            Q(category__name__icontains=search) |
            Q(tags__name__icontains=search)
        ).distinct()
    
    # Aggregation
    stats = Post.objects.aggregate(
        total_posts=Count('id'),
        published_posts=Count('id', filter=Q(is_published=True)),
        total_views=Sum('views'),
        avg_views=Avg('views'),
        max_views=Max('views')
    )
    
    context = {
        'featured_posts': featured_posts,
        'posts': posts,
        'categories': categories,
        'tags': tags,
        'search': search,
        'stats': stats,
    }
    return render(request, 'blog/home.html', context)
```

---

───────────

📝 সারাংশ (Summary)

· QuerySet ডেটাবেস কোয়েরির Python সংস্করণ
· all() সব রেকর্ড
· get() একটি রেকর্ড
· filter() ফিল্টার
· exclude() বাদ দিয়ে
· Field Lookups __exact, __icontains, __gte, __year
· order_by() সর্ট
· aggregate() Aggregation
· annotate() Annotation
· select_related() ForeignKey Optimization
· prefetch_related() ManyToMany Optimization

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
get()-এ একাধিক রেকর্ড filter() ব্যবহার করুন
N+1 Query select_related()/prefetch_related() ব্যবহার করুন
Lazy Evaluation ভুলে যাওয়া Query চালানোর সময় মনে রাখুন
QuerySet Cache ভুলে যাওয়া Cache বুঝে ব্যবহার করুন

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
```

---

🏋️ ব্যায়াম (Exercises)

১. all() ব্যবহার করে সব Post দেখান।

২. filter() ব্যবহার করে Published Post দেখান।

৩. order_by() ব্যবহার করে Post সর্ট করুন।

৪. annotate() ব্যবহার করে Comment Count যোগ করুন।

৫. select_related() ব্যবহার করে Query Optimize করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: QuerySet Demo

```python
# views.py
from django.db.models import Count, Q
from .models import Post, Category

def queryset_demo(request):
    # Basic queries
    all_posts = Post.objects.all()
    published_posts = Post.objects.filter(is_published=True)
    
    # Annotated queries
    posts_with_comments = Post.objects.annotate(
        comment_count=Count('comments')
    ).filter(comment_count__gt=5)
    
    # Category with counts
    categories = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    )
    
    # Complex query
    search_posts = Post.objects.filter(
        Q(title__icontains='django') |
        Q(content__icontains='django')
    ).distinct()
    
    return render(request, 'demo.html', {
        'all_posts': all_posts,
        'published_posts': published_posts,
        'posts_with_comments': posts_with_comments,
        'categories': categories,
        'search_posts': search_posts,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ QuerySet API:

```python
# courses/views.py
from django.db.models import Count, Sum, Avg, Q
from django.shortcuts import render
from .models import Course, Category, Enrollment

def course_list(request):
    # Basic queries
    courses = Course.objects.filter(is_active=True)
    
    # Annotated queries
    courses = courses.annotate(
        enrollment_count=Count('enrollments'),
        avg_rating=Avg('reviews__rating')
    ).select_related('category', 'teacher').prefetch_related('tags')
    
    # Filter by category
    category = request.GET.get('category')
    if category:
        courses = courses.filter(category__slug=category)
    
    # Filter by level
    level = request.GET.get('level')
    if level:
        courses = courses.filter(level=level)
    
    # Price range
    min_price = request.GET.get('min_price')
    max_price = request.GET.get('max_price')
    if min_price:
        courses = courses.filter(price__gte=min_price)
    if max_price:
        courses = courses.filter(price__lte=max_price)
    
    # Search
    search = request.GET.get('search')
    if search:
        courses = courses.filter(
            Q(title__icontains=search) |
            Q(description__icontains=search) |
            Q(category__name__icontains=search) |
            Q(tags__name__icontains=search)
        ).distinct()
    
    # Ordering
    sort = request.GET.get('sort')
    sort_options = {
        'newest': '-created_at',
        'popular': '-enrollment_count',
        'price_low': 'price',
        'price_high': '-price',
        'rating': '-avg_rating',
    }
    courses = courses.order_by(sort_options.get(sort, '-created_at'))
    
    # Categories with counts
    categories = Category.objects.annotate(
        course_count=Count('courses', filter=Q(courses__is_active=True))
    ).order_by('name')
    
    # Aggregation
    stats = Course.objects.aggregate(
        total_courses=Count('id'),
        active_courses=Count('id', filter=Q(is_active=True)),
        free_courses=Count('id', filter=Q(price=0)),
        total_students=Sum('enrollment_count'),
        avg_price=Avg('price'),
    )
    
    context = {
        'courses': courses,
        'categories': categories,
        'stats': stats,
        'search': search,
        'current_category': category,
        'current_level': level,
        'current_sort': sort,
        'min_price': min_price,
        'max_price': max_price,
    }
    return render(request, 'courses/list.html', context)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: QuerySet কী?

উত্তর: QuerySet হলো Django ORM-এর একটি অবজেক্ট যা ডেটাবেস থেকে অবজেক্টের তালিকা পুনরুদ্ধার করে। এটি Lazy এবং Chainable।

---

প্রশ্ন ২: Lazy Evaluation কী?

উত্তর: Lazy Evaluation মানে QuerySet ততক্ষণ Query চালায় না যতক্ষণ না এটি Evaluation করা হয় (Iterate, len, list)।

---

প্রশ্ন ৩: select_related() এবং prefetch_related()-এর মধ্যে পার্থক্য কী?

উত্তর: select_related() ForeignKey-এর জন্য JOIN ব্যবহার করে, prefetch_related() ManyToMany-এর জন্য Separate Query ব্যবহার করে।

---

প্রশ্ন ৪: annotate() এবং aggregate()-এর মধ্যে পার্থক্য কী?

উত্তর: annotate() প্রতিটি Object-এ Field যোগ করে, aggregate() পুরো QuerySet-এর উপর Aggregation করে।

---

প্রশ্ন ৫: field lookups কী?

উত্তর: field lookups হলো Filter-এর জন্য বিশেষ Operator। যেমন: __exact, __icontains, __gte, __year।

---

প্রশ্ন ৬: only() এবং defer() কী?

উত্তর: only() নির্দিষ্ট Field Load করে, defer() নির্দিষ্ট Field বাদ দেয়। Performance Optimization-এর জন্য।

---

প্রশ্ন ৭: QuerySet Cache কী?

উত্তর: QuerySet প্রথম Evaluation-এর সময় Query চালায় এবং ফলাফল Cache করে। পরবর্তী Evaluation-এ Cache থেকে দেয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 81 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই