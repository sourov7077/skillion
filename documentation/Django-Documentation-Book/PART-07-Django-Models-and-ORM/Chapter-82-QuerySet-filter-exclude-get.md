অধ্যায় ৮২: QuerySet Methods (filter, exclude, get)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে QuerySet API সম্পর্কে বিস্তারিত জানলাম। এখন আমরা QuerySet Methods - filter, exclude, get সম্পর্কে অত্যন্ত বিস্তারিত জানবো। এই তিনটি মেথড হলো Django ORM-এর সবচেয়ে গুরুত্বপূর্ণ এবং বহুল ব্যবহৃত মেথড। এই অধ্যায়ে আমরা প্রতিটি মেথডের প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• filter() মেথড
• exclude() মেথড
• get() মেথড
• Field Lookups
• Complex Filters (Q objects)
• Chaining Filters
• Filter with Related Fields
• Filter with Dates
• Common Mistakes

───────────

৮২.১ filter() মেথড

৮২.১.১ filter() কী?

filter() হলো Django ORM-এর সবচেয়ে গুরুত্বপূর্ণ মেথড। এটি শর্ত (Condition) অনুযায়ী ডেটা ফিল্টার করে এবং একটি QuerySet রিটার্ন করে।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)

# Basic filter
posts = Post.objects.filter(is_published=True)
# SQL: SELECT * FROM posts WHERE is_published = 1;

# Multiple conditions (AND)
posts = Post.objects.filter(is_published=True, views__gte=100)
# SQL: SELECT * FROM posts WHERE is_published = 1 AND views >= 100;

# Chaining filters
posts = Post.objects.filter(is_published=True).filter(views__gte=100)
# SQL: SELECT * FROM posts WHERE is_published = 1 AND views >= 100;
```

৮২.১.2 filter() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.filter(is_published=True)
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শুধু Published Post ফিল্টার করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
is_published = 1 এমন সব Post খুঁজে বের করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
সব Post দেখাত (Published এবং Draft উভয়)।

───────────
Word 1: filter
━━━━━━━━━━━━━━━
অর্থ: ফিল্টার
উদ্দেশ্য: শর্ত অনুযায়ী ডেটা ফিল্টার করা
Returns: QuerySet

───────────
Word 2: is_published=True
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: শর্ত
উদ্দেশ্য: কোন শর্তে ফিল্টার করতে হবে তা নির্ধারণ করে

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE is_published = 1;
```

───────────
Line: posts = Post.objects.filter(is_published=True, views__gte=100)
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক শর্ত সহ ফিল্টার করার জন্য।

───────────
Word 1: views__gte=100
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Field Lookup
উদ্দেশ্য: views >= 100 এমন Post ফিল্টার করে
Lookup: __gte = Greater Than or Equal

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE is_published = 1 AND views >= 100;
```

───────────
Line: posts = Post.objects.filter(is_published=True).filter(views__gte=100)
──────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
চেইনিং করে ফিল্টার করার জন্য।

───────────
Internal Behaviour:

```python
# Both are equivalent
Post.objects.filter(is_published=True, views__gte=100)
Post.objects.filter(is_published=True).filter(views__gte=100)
```

৮২.১.3 Multiple Conditions

```python
# AND conditions (default)
posts = Post.objects.filter(
    is_published=True,
    views__gte=100,
    author__username='john'
)
# SQL: WHERE is_published = 1 AND views >= 100 AND author_id = 1;

# OR conditions (using Q objects)
from django.db.models import Q

posts = Post.objects.filter(
    Q(is_published=True) | Q(views__gte=100)
)
# SQL: WHERE is_published = 1 OR views >= 100;

# Complex OR with AND
posts = Post.objects.filter(
    Q(is_published=True) & Q(views__gte=100) |
    Q(author__username='john')
)
# SQL: WHERE (is_published = 1 AND views >= 100) OR author_id = 1;

# Negation
posts = Post.objects.filter(
    ~Q(is_published=True)
)
# SQL: WHERE NOT (is_published = 1);
```

৮২.১.4 filter() with Q Objects

```python
from django.db.models import Q

# Basic Q
posts = Post.objects.filter(Q(is_published=True))
# SQL: WHERE is_published = 1;

# OR with Q
posts = Post.objects.filter(
    Q(is_published=True) | Q(views__gte=100)
)
# SQL: WHERE is_published = 1 OR views >= 100;

# AND with Q
posts = Post.objects.filter(
    Q(is_published=True) & Q(views__gte=100)
)
# SQL: WHERE is_published = 1 AND views >= 100;

# Complex Q
posts = Post.objects.filter(
    (Q(is_published=True) & Q(views__gte=100)) |
    Q(author__username='john')
)
# SQL: WHERE (is_published = 1 AND views >= 100) OR author_id = 1;

# Negated Q
posts = Post.objects.filter(
    ~Q(is_published=True)
)
# SQL: WHERE NOT (is_published = 1);

# Q with in
posts = Post.objects.filter(
    Q(id__in=[1, 2, 3])
)
# SQL: WHERE id IN (1, 2, 3);

# Q with contains
posts = Post.objects.filter(
    Q(title__icontains='django')
)
# SQL: WHERE title ILIKE '%django%';
```

৮২.১.5 filter() with Related Fields

```python
# ForeignKey
posts = Post.objects.filter(author__username='john')
# SQL: JOIN auth_user ON ... WHERE auth_user.username = 'john';

# ForeignKey with multiple conditions
posts = Post.objects.filter(
    author__username='john',
    author__is_active=True
)
# SQL: JOIN auth_user ON ... WHERE auth_user.username = 'john' AND auth_user.is_active = 1;

# Nested ForeignKey
posts = Post.objects.filter(author__profile__bio__icontains='python')
# SQL: JOIN auth_user ... JOIN profiles ... WHERE profiles.bio LIKE '%python%';

# ManyToMany
posts = Post.objects.filter(tags__name='django')
# SQL: JOIN posts_tags ON ... JOIN tags ON ... WHERE tags.name = 'django';

# ManyToMany with multiple tags
posts = Post.objects.filter(tags__name__in=['django', 'python'])
# SQL: WHERE tags.name IN ('django', 'python');

# Reverse relation
posts = Post.objects.filter(comments__is_approved=True)
# SQL: JOIN comments ON ... WHERE comments.is_approved = 1;

# Count in related field
posts = Post.objects.filter(comments__isnull=False)
# SQL: WHERE EXISTS (SELECT 1 FROM comments WHERE comments.post_id = posts.id);

# Not exists
posts = Post.objects.filter(comments__isnull=True)
# SQL: WHERE NOT EXISTS (SELECT 1 FROM comments WHERE comments.post_id = posts.id);
```

৮২.১.6 filter() with Dates

```python
from django.utils import timezone
from datetime import timedelta

# Year
posts = Post.objects.filter(created_at__year=2024)
# SQL: WHERE YEAR(created_at) = 2024;

# Month
posts = Post.objects.filter(created_at__month=1)
# SQL: WHERE MONTH(created_at) = 1;

# Day
posts = Post.objects.filter(created_at__day=15)
# SQL: WHERE DAY(created_at) = 15;

# Date range
posts = Post.objects.filter(
    created_at__range=['2024-01-01', '2024-12-31']
)
# SQL: WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31';

# Last 7 days
last_week = timezone.now() - timedelta(days=7)
posts = Post.objects.filter(created_at__gte=last_week)
# SQL: WHERE created_at >= '2024-01-08 10:30:00';

# Date field
posts = Post.objects.filter(created_at__date='2024-01-15')
# SQL: WHERE DATE(created_at) = '2024-01-15';

# Hour
posts = Post.objects.filter(created_at__hour=10)
# SQL: WHERE HOUR(created_at) = 10;

# Week day
posts = Post.objects.filter(created_at__week_day=1)
# SQL: WHERE DAYOFWEEK(created_at) = 1;
```

---

৮২.২ exclude() মেথড

৮২.২.১ exclude() কী?

exclude() হলো filter() এর উল্টো (Opposite)। এটি নির্দিষ্ট শর্ত বাদ দিয়ে (Exclude) ডেটা ফিল্টার করে।

```python
# Basic exclude
posts = Post.objects.exclude(is_published=True)
# SQL: SELECT * FROM posts WHERE NOT (is_published = 1);

# Multiple conditions (AND)
posts = Post.objects.exclude(is_published=True, views__gte=100)
# SQL: SELECT * FROM posts WHERE NOT (is_published = 1 AND views >= 100);

# Chaining exclude
posts = Post.objects.exclude(is_published=True).exclude(views__gte=100)
# SQL: SELECT * FROM posts WHERE NOT (is_published = 1) AND NOT (views >= 100);

# exclude with Q
from django.db.models import Q

posts = Post.objects.exclude(Q(is_published=True) | Q(views__gte=100))
# SQL: WHERE NOT (is_published = 1 OR views >= 100);

# exclude with related fields
posts = Post.objects.exclude(author__username='john')
# SQL: JOIN auth_user ... WHERE NOT (auth_user.username = 'john');

# exclude with date
posts = Post.objects.exclude(created_at__year=2024)
# SQL: WHERE NOT (YEAR(created_at) = 2024);
```

৮২.২.2 exclude() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.exclude(is_published=True)
─────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Post বাদ দেওয়ার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
is_published = 1 নয় এমন সব Post খুঁজে বের করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
সব Post দেখাত।

───────────
Word 1: exclude
━━━━━━━━━━━━━━━
অর্থ: বাদ দেওয়া
উদ্দেশ্য: নির্দিষ্ট শর্ত বাদ দিয়ে ফিল্টার করা
Returns: QuerySet

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE NOT (is_published = 1);
```

───────────
Line: posts = Post.objects.exclude(is_published=True, views__gte=100)
─────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক শর্ত বাদ দেওয়ার জন্য।

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE NOT (is_published = 1 AND views >= 100);
```

───────────
Line: posts = Post.objects.exclude(is_published=True).exclude(views__gte=100)
─────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
চেইনিং করে exclude করার জন্য।

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE NOT (is_published = 1) AND NOT (views >= 100);
```

───────────
Important:

```python
# These are NOT equivalent!
Post.objects.exclude(is_published=True, views__gte=100)
# WHERE NOT (is_published = 1 AND views >= 100)

Post.objects.exclude(is_published=True).exclude(views__gte=100)
# WHERE NOT (is_published = 1) AND NOT (views >= 100)
```

---

৮২.৩ get() মেথড

৮২.৩.১ get() কী?

get() একটি একক অবজেক্ট (Single Object) রিটার্ন করে। এটি DoesNotExist এবং MultipleObjectsReturned Exception Raise করতে পারে।

```python
# Basic get
post = Post.objects.get(id=1)
# SQL: SELECT * FROM posts WHERE id = 1;

# get with condition
post = Post.objects.get(title='Hello World')
# SQL: SELECT * FROM posts WHERE title = 'Hello World';

# get with multiple conditions
post = Post.objects.get(title='Hello World', is_published=True)
# SQL: SELECT * FROM posts WHERE title = 'Hello World' AND is_published = 1;

# get with related field
post = Post.objects.get(author__username='john', title='Hello')
# SQL: JOIN auth_user ... WHERE auth_user.username = 'john' AND title = 'Hello';
```

৮২.৩.2 get() Exception Handling

```python
from django.core.exceptions import ObjectDoesNotExist, MultipleObjectsReturned

# DoesNotExist
try:
    post = Post.objects.get(id=999)
except Post.DoesNotExist:
    print("Post not found")

# MultipleObjectsReturned
try:
    post = Post.objects.get(is_published=True)
except Post.MultipleObjectsReturned:
    print("Multiple posts found")

# Using get_object_or_404 (shortcut)
from django.shortcuts import get_object_or_404

post = get_object_or_404(Post, id=1)
# If not found, raises Http404

# Using get with default (Django 3.1+)
post = Post.objects.filter(id=1).first()
# Returns None if not found
```

৮২.৩.3 get() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: post = Post.objects.get(id=1)
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একটি নির্দিষ্ট Post পাওয়ার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
id = 1 এমন একটি Post খুঁজে বের করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Post পাওয়া যেত না।

───────────
Word 1: get
━━━━━━━━━━━━━
অর্থ: পাওয়া
উদ্দেশ্য: একটি একক অবজেক্ট পাওয়া
Returns: Model Instance
Raises: DoesNotExist, MultipleObjectsReturned

───────────
SQL Generated:

```sql
SELECT * FROM posts WHERE id = 1;
```

───────────
Line: try: post = Post.objects.get(id=999)
─────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Exception Handling-এর জন্য।

───────────
Word 1: DoesNotExist
━━━━━━━━━━━━━━━━━━━
অর্থ: Exception
উদ্দেশ্য: Object না পেলে Raise হয়

───────────
Word 2: MultipleObjectsReturned
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Exception
উদ্দেশ্য: একাধিক Object পাওয়া গেলে Raise হয়

───────────
Line: post = get_object_or_404(Post, id=1)
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Shortcut for get() with 404 handling.

───────────
Word 1: get_object_or_404
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Get or 404
উদ্দেশ্য: Object না পেলে 404 Error দেয়

───────────
Line: post = Post.objects.filter(id=1).first()
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
None রিটার্ন করার জন্য (Exception না)।

───────────
Word 1: first()
━━━━━━━━━━━━━━━
অর্থ: প্রথম
উদ্দেশ্য: প্রথম Object রিটার্ন করে (None হতে পারে)

---

৮২.4 Field Lookups Reference

৮২.৪.১ Comparison Lookups

Lookup বিবরণ উদাহরণ SQL
exact সঠিক মিল title__exact='Hello' = 'Hello'
iexact Case-insensitive title__iexact='hello' ILIKE 'hello'
contains Contains title__contains='ell' LIKE '%ell%'
icontains Case-insensitive title__icontains='ell' ILIKE '%ell%'
startswith শুরু হয় title__startswith='H' LIKE 'H%'
istartswith Case-insensitive title__istartswith='h' ILIKE 'h%'
endswith শেষ হয় title__endswith='o' LIKE '%o'
iendswith Case-insensitive title__iendswith='o' ILIKE '%o'
gt Greater than views__gt=100 > 100
gte Greater than or equal views__gte=100 >= 100
lt Less than views__lt=100 < 100
lte Less than or equal views__lte=100 <= 100
in In list id__in=[1,2,3] IN (1,2,3)
range Range id__range=[1,10] BETWEEN 1 AND 10
isnull Is null author__isnull=True IS NULL
regex Regex title__regex='^Hello' ~ '^Hello'
iregex Case-insensitive title__iregex='^hello' ~* '^hello'

৮২.৪.২ Date Lookups

Lookup বিবরণ উদাহরণ SQL
year বছর created_at__year=2024 YEAR(created_at) = 2024
month মাস created_at__month=1 MONTH(created_at) = 1
day দিন created_at__day=15 DAY(created_at) = 15
week_day সপ্তাহের দিন created_at__week_day=1 DAYOFWEEK(created_at) = 1
hour ঘন্টা created_at__hour=10 HOUR(created_at) = 10
minute মিনিট created_at__minute=30 MINUTE(created_at) = 30
second সেকেন্ড created_at__second=0 SECOND(created_at) = 0
date তারিখ created_at__date='2024-01-15' DATE(created_at) = '2024-01-15'
range রেঞ্জ created_at__range=['2024-01-01','2024-12-31'] BETWEEN ... AND ...

৮২.৪.৩ Related Field Lookups

Lookup বিবরণ উদাহরণ SQL
field__field Related field author__username='john' JOIN ... WHERE ...
field__isnull Is null author__isnull=True IS NULL
field__in In list author__id__in=[1,2] IN (1,2)
field__contains Contains author__username__contains='jo' LIKE '%jo%'
field__iexact Case-insensitive author__username__iexact='john' ILIKE 'john'

---

৮২.5 filter(), exclude(), get()-এর ব্যবহারিক উদাহরণ

৮২.৫.১ Complete Blog Views

```python
# views.py
from django.shortcuts import render, get_object_or_404
from django.db.models import Q
from .models import Post, Category, Tag

def blog_list(request):
    # Base queryset
    posts = Post.objects.filter(is_published=True)
    
    # Category filter
    category = request.GET.get('category')
    if category:
        posts = posts.filter(category__slug=category)
    
    # Tag filter
    tag = request.GET.get('tag')
    if tag:
        posts = posts.filter(tags__slug=tag)
    
    # Search
    search = request.GET.get('search')
    if search:
        posts = posts.filter(
            Q(title__icontains=search) |
            Q(content__icontains=search) |
            Q(author__username__icontains=search)
        )
    
    # Exclude archived
    posts = posts.exclude(status='archived')
    
    # Date filter
    year = request.GET.get('year')
    if year:
        posts = posts.filter(created_at__year=year)
    
    # Ordering
    sort = request.GET.get('sort')
    if sort == 'views':
        posts = posts.order_by('-views')
    else:
        posts = posts.order_by('-created_at')
    
    return render(request, 'blog/list.html', {'posts': posts})

def blog_detail(request, slug):
    # get with 404
    post = get_object_or_404(Post, slug=slug, is_published=True)
    
    # Get related posts (exclude current)
    related_posts = Post.objects.filter(
        category=post.category,
        is_published=True
    ).exclude(id=post.id)[:5]
    
    # Get previous post
    previous_post = Post.objects.filter(
        created_at__lt=post.created_at,
        is_published=True
    ).order_by('-created_at').first()
    
    # Get next post
    next_post = Post.objects.filter(
        created_at__gt=post.created_at,
        is_published=True
    ).order_by('created_at').first()
    
    return render(request, 'blog/detail.html', {
        'post': post,
        'related_posts': related_posts,
        'previous_post': previous_post,
        'next_post': next_post,
    })

def blog_author(request, username):
    from django.contrib.auth.models import User
    author = get_object_or_404(User, username=username)
    
    # Filter by author
    posts = Post.objects.filter(author=author, is_published=True)
    
    # Exclude featured posts (for separate section)
    featured_posts = posts.filter(is_featured=True)
    regular_posts = posts.exclude(is_featured=True)
    
    return render(request, 'blog/author.html', {
        'author': author,
        'featured_posts': featured_posts,
        'regular_posts': regular_posts,
    })
```

---

───────────

📝 সারাংশ (Summary)

· filter() শর্ত অনুযায়ী ডেটা ফিল্টার করে (AND)
· exclude() নির্দিষ্ট শর্ত বাদ দিয়ে ফিল্টার করে
· get() একটি একক অবজেক্ট রিটার্ন করে
· Q objects OR এবং complex conditions-এর জন্য
· Field Lookups __exact, __icontains, __gte, __year
· Chainable একাধিক filter/exclude চেইন করা যায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
filter()-এ OR ব্যবহার Q objects ব্যবহার করুন
get()-এ একাধিক রেকর্ড filter() ব্যবহার করুন
exclude-এ একাধিক শর্ত বুঝে ব্যবহার করুন
Field Lookup ভুল সঠিক Lookup ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Q objects ব্যবহার করুন: Complex OR conditions-এর জন্য।

```python
posts = Post.objects.filter(Q(is_published=True) | Q(views__gte=100))
```

২. get_object_or_404 ব্যবহার করুন: 404 Handling-এর জন্য।

```python
post = get_object_or_404(Post, id=1)
```

৩. first() ব্যবহার করুন: get()-এর পরিবর্তে None চাইলে।

```python
post = Post.objects.filter(title='Hello').first()
```

---

🏋️ ব্যায়াম (Exercises)

১. filter() ব্যবহার করে Published Post দেখান।

২. exclude() ব্যবহার করে Draft Post বাদ দিন।

৩. get() ব্যবহার করে একটি Post দেখান।

৪. Q objects ব্যবহার করে OR ফিল্টার করুন।

৫. field lookups ব্যবহার করে Date ফিল্টার করুন。

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Filter

```python
# views.py
from django.db.models import Q
from django.shortcuts import render
from .models import Post

def blog_filter(request):
    posts = Post.objects.filter(is_published=True)
    
    # Search
    search = request.GET.get('search')
    if search:
        posts = posts.filter(
            Q(title__icontains=search) |
            Q(content__icontains=search)
        )
    
    # Category
    category = request.GET.get('category')
    if category:
        posts = posts.filter(category__slug=category)
    
    # Date
    year = request.GET.get('year')
    if year:
        posts = posts.filter(created_at__year=year)
    
    # Exclude archived
    posts = posts.exclude(status='archived')
    
    # Sorting
    sort = request.GET.get('sort')
    if sort == 'views':
        posts = posts.order_by('-views')
    else:
        posts = posts.order_by('-created_at')
    
    return render(request, 'blog/filter.html', {
        'posts': posts,
        'search': search,
        'category': category,
        'year': year,
        'sort': sort,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ filter, exclude, get:

```python
# courses/views.py
from django.db.models import Q
from django.shortcuts import get_object_or_404
from .models import Course

def course_list(request):
    # Base queryset
    courses = Course.objects.filter(is_active=True)
    
    # Search
    search = request.GET.get('search')
    if search:
        courses = courses.filter(
            Q(title__icontains=search) |
            Q(description__icontains=search) |
            Q(category__name__icontains=search) |
            Q(tags__name__icontains=search)
        ).distinct()
    
    # Category filter
    category = request.GET.get('category')
    if category:
        courses = courses.filter(category__slug=category)
    
    # Level filter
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
    
    # Exclude free (if paid only)
    paid_only = request.GET.get('paid_only')
    if paid_only:
        courses = courses.exclude(price=0)
    
    # Get featured course
    featured_course = get_object_or_404(Course, is_featured=True, is_active=True)
    
    return render(request, 'courses/list.html', {
        'courses': courses,
        'featured_course': featured_course,
        'search': search,
        'category': category,
        'level': level,
        'min_price': min_price,
        'max_price': max_price,
        'paid_only': paid_only,
    })
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: filter() এবং exclude()-এর মধ্যে পার্থক্য কী?

উত্তর: filter() শর্ত অনুযায়ী ডেটা ফিল্টার করে, exclude() নির্দিষ্ট শর্ত বাদ দিয়ে ফিল্টার করে।

---

প্রশ্ন ২: get() এবং filter() এর মধ্যে পার্থক্য কী?

উত্তর: get() একটি একক অবজেক্ট রিটার্ন করে (Exception দিতে পারে), filter() QuerySet রিটার্ন করে (খালি হতে পারে)।

---

প্রশ্ন ৩: Q objects কী?

উত্তর: Q objects complex conditions (OR, AND, NOT) তৈরি করতে ব্যবহৃত হয়।

---

প্রশ্ন ৪: field lookups কী?

উত্তর: field lookups হলো Filter-এর জন্য বিশেষ Operator। যেমন: __exact, __icontains, __gte, __year।

---

প্রশ্ন ৫: get_object_or_404 কী?

উত্তর: get_object_or_404 get() এর shortcut যা Object না পেলে Http404 Error দেয়।

---

প্রশ্ন ৬: filter() চেইনিং কী?

উত্তর: filter() চেইনিং হলো একাধিক filter() একসাথে ব্যবহার করা। যেমন: .filter(a=1).filter(b=2)।

---

প্রশ্ন ৭: exclude() এর AND এবং OR Logic কী?

উত্তর: exclude() একাধিক শর্তে AND Logic ব্যবহার করে। চেইনিং করলে AND Logic হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 82 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই