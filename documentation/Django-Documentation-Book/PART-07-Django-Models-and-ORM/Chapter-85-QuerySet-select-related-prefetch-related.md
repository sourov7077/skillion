অধ্যায় ৮৫: QuerySet Methods (select_related, prefetch_related)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে annotate এবং aggregate সম্পর্কে বিস্তারিত জানলাম। এখন QuerySet Methods - select_related, prefetch_related সম্পর্কে অত্যন্ত বিস্তারিত জানবো। এই দুটি মেথড হলো Django ORM-এর পারফরম্যান্স অপটিমাইজেশন (Performance Optimization) টুল—এগুলি N+1 Query Problem সমাধান করে। এই অধ্যায়ে আমরা প্রতিটি মেথডের প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• N+1 Query Problem
• select_related() মেথড
• prefetch_related() মেথড
• select_related() vs prefetch_related()
• Nested select_related()
• Prefetch with filtering
• Prefetch with custom queryset
• Common Mistakes

───────────

৮৫.১ N+1 Query Problem

৮৫.১.১ N+1 Query Problem কী?

N+1 Query Problem হলো Django ORM-এর একটি সাধারণ পারফরম্যান্স সমস্যা (Performance Problem)। এটি ঘটে যখন আপনি সম্পর্কিত (Related) Object-এর ডেটা অ্যাক্সেস করেন এবং প্রতিটি Object-এর জন্য আলাদা Query চালানো হয়।

```python
# models.py
from django.db import models

class Author(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(Author, on_delete=models.CASCADE)

# ❌ N+1 Query Problem
posts = Post.objects.all()  # 1 Query
for post in posts:
    print(post.author.name)  # N Queries (প্রতিটি Post-এর জন্য ১টি Query)

# মোট Query: 1 + N (যেখানে N = Post সংখ্যা)
```

৮৫.১.2 N+1 Query Problem-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Step 1: posts = Post.objects.all()
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
সব Post ডেটা আনার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
SELECT * FROM posts Query চালায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
ডেটা থাকত না।

───────────
SQL Generated:

```sql
SELECT * FROM posts;
-- Returns 10 posts
```

───────────
Step 2: for post in posts: print(post.author.name)
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
প্রতিটি Post-এর Author Name দেখানোর জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
প্রতিটি Post-এর জন্য Author খোঁজে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Author Name দেখানো যেত না।

───────────
SQL Generated (N Queries):

```sql
SELECT * FROM authors WHERE id = 1;  -- Post 1-এর Author
SELECT * FROM authors WHERE id = 2;  -- Post 2-এর Author
SELECT * FROM authors WHERE id = 3;  -- Post 3-এর Author
-- ... N Queries
```

───────────
Total Queries:

```
1 (posts) + N (authors) = N+1 Queries
```

---

৮৫.2 select_related() মেথড

৮৫.২.১ select_related() কী?

select_related() হলো Django ORM-এর একটি মেথড যা Foreign Key এবং One-to-One সম্পর্কের জন্য JOIN ব্যবহার করে ডেটা একসাথে আনে। এটি N+1 Query Problem সমাধান করে।

```python
# ✅ Using select_related()
posts = Post.objects.select_related('author').all()
# SQL: SELECT posts.*, authors.* FROM posts
#      JOIN authors ON posts.author_id = authors.id;

for post in posts:
    print(post.author.name)  # No extra query! (Already fetched)

# Total Queries: 1 (সব ডেটা এক Query-তে)
```

৮৫.২.2 select_related() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.select_related('author').all()
─────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Author ডেটা একসাথে আনার জন্য (JOIN ব্যবহার করে)।

⚙️ **এই লাইন কী করে (What this line does):)
JOIN ব্যবহার করে Post এবং Author একসাথে আনে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
প্রতিটি Post-এর জন্য আলাদা Author Query চালাত (N+1 Problem)।

───────────
Word 1: select_related
━━━━━━━━━━━━━━━━━━━━━
অর্থ: সিলেক্ট রিলেটেড
উদ্দেশ্য: JOIN ব্যবহার করে Related Data আনা
Returns: QuerySet

───────────
Word 2: 'author'
━━━━━━━━━━━━━━━━━
অর্থ: Field Name
উদ্দেশ্য: কোন সম্পর্কিত ফিল্ড JOIN করতে হবে তা নির্ধারণ করে

───────────
SQL Generated:

```sql
SELECT posts.*, authors.*
FROM posts
JOIN authors ON posts.author_id = authors.id;
```

───────────
Line: for post in posts: print(post.author.name)
─────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Author Name দেখানোর জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
ইতিমধ্যে JOIN হয়ে আসা Author ডেটা ব্যবহার করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Extra Query চালাত (N+1 Problem)।

───────────
Performance Comparison:

```
Without select_related: 1 + N Queries
With select_related:   1 Query
```

৮৫.২.3 Multiple select_related()

```python
# Single ForeignKey
posts = Post.objects.select_related('author').all()
# JOIN authors ON posts.author_id = authors.id

# Multiple ForeignKeys
posts = Post.objects.select_related('author', 'category').all()
# JOIN authors ON posts.author_id = authors.id
# JOIN categories ON posts.category_id = categories.id

# Nested ForeignKey (author → profile)
posts = Post.objects.select_related('author__profile').all()
# JOIN authors ON posts.author_id = authors.id
# JOIN profiles ON authors.id = profiles.user_id

# Deep nesting
posts = Post.objects.select_related(
    'author',
    'author__profile',
    'category',
    'category__parent'
).all()
# Multiple JOINS
```

৮৫.২.4 select_related() with only()

```python
# select_related() with only() - Load specific fields
posts = Post.objects.select_related('author').only(
    'title', 
    'author__name', 
    'author__email'
).all()
# SQL: SELECT posts.title, authors.name, authors.email
#      FROM posts JOIN authors ON posts.author_id = authors.id;

# select_related() with defer()
posts = Post.objects.select_related('author').defer(
    'content',
    'author__bio'
).all()
# SQL: SELECT posts.* EXCEPT content, authors.* EXCEPT bio
#      FROM posts JOIN authors ON posts.author_id = authors.id;
```

---

৮৫.3 prefetch_related() মেথড

৮৫.৩.১ prefetch_related() কী?

prefetch_related() হলো Django ORM-এর একটি মেথড যা Many-to-Many এবং Reverse Foreign Key সম্পর্কের জন্য Separate Query ব্যবহার করে ডেটা আনে এবং তারপর Python-এ JOIN করে। এটি N+1 Query Problem সমাধান করে।

```python
# models.py
class Tag(models.Model):
    name = models.CharField(max_length=50)

class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(Tag, related_name='posts')

# ❌ Without prefetch_related (N+1 Problem)
posts = Post.objects.all()  # 1 Query
for post in posts:
    tags = post.tags.all()  # N Queries

# ✅ With prefetch_related
posts = Post.objects.prefetch_related('tags').all()
# SQL1: SELECT * FROM posts;
# SQL2: SELECT * FROM tags
#       JOIN posts_tags ON tags.id = posts_tags.tag_id
#       WHERE posts_tags.post_id IN (1,2,3,...);

for post in posts:
    tags = post.tags.all()  # No extra query! (Already fetched)

# Total Queries: 2 (সব ডেটা ২টি Query-তে)
```

৮৫.৩.2 prefetch_related() মেথড-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: posts = Post.objects.prefetch_related('tags').all()
─────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tags ডেটা একসাথে আনার জন্য (Separate Query)।

⚙️ **এই লাইন কী করে (What this line does):)
প্রথমে Posts আনে, তারপর Tags আনে এবং Python-এ JOIN করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
প্রতিটি Post-এর জন্য আলাদা Tag Query চালাত (N+1 Problem)।

───────────
Word 1: prefetch_related
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: প্রিফেচ রিলেটেড
উদ্দেশ্য: Separate Query ব্যবহার করে Related Data আনা
Returns: QuerySet

───────────
Word 2: 'tags'
━━━━━━━━━━━━━━━━
অর্থ: Field Name
উদ্দেশ্য: কোন সম্পর্কিত ফিল্ড প্রিফেচ করতে হবে তা নির্ধারণ করে

───────────
SQL Generated:

```sql
-- Query 1
SELECT * FROM posts;

-- Query 2
SELECT tags.*
FROM tags
JOIN posts_tags ON tags.id = posts_tags.tag_id
WHERE posts_tags.post_id IN (1, 2, 3, ...);
```

───────────
Performance Comparison:

```
Without prefetch_related: 1 + N Queries
With prefetch_related:   2 Queries
```

৮৫.৩.3 Multiple prefetch_related()

```python
# Single ManyToMany
posts = Post.objects.prefetch_related('tags').all()
# 2 Queries

# Multiple ManyToMany
posts = Post.objects.prefetch_related('tags', 'comments').all()
# 3 Queries (posts + tags + comments)

# Reverse ForeignKey
authors = Author.objects.prefetch_related('posts').all()
# 2 Queries (authors + posts)

# Nested prefetch
posts = Post.objects.prefetch_related(
    'tags',
    'comments',
    'comments__author'
).all()
# Multiple queries
```

৮৫.৩.4 Prefetch with Filtering

```python
from django.db.models import Prefetch

# Prefetch with filter
posts = Post.objects.prefetch_related(
    Prefetch('tags', queryset=Tag.objects.filter(is_active=True))
).all()

# Prefetch with ordering
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.order_by('-created_at'))
).all()

# Prefetch with limit
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.filter(is_approved=True)[:5])
).all()

# Prefetch with select_related
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.select_related('author'))
).all()
```

---

৮৫.4 select_related() vs prefetch_related()

৮৫.৪.১ Comparison

দিক select_related() prefetch_related()
Relationship ForeignKey, OneToOne ManyToMany, Reverse FK
SQL JOIN Separate Query
Number of Queries 1 2+ (Separate)
Performance Faster (1 Query) Slower (Multiple Queries)
Use Case " belongs to " 관계 " has many " সম্পর্ক

৮৫.৪.২ When to Use

```python
# Use select_related() for ForeignKey
posts = Post.objects.select_related('author', 'category').all()
# ✅ 1 Query with JOINs

# Use prefetch_related() for ManyToMany
posts = Post.objects.prefetch_related('tags', 'comments').all()
# ✅ 3 Queries (posts, tags, comments)

# Use both together
posts = Post.objects.select_related('author').prefetch_related('tags').all()
# ✅ ForeignKey → select_related, ManyToMany → prefetch_related
```

---

৮৫.5 Advanced prefetch_related()

৮৫.৫.१ Prefetch with Custom QuerySet

```python
from django.db.models import Prefetch, Q

# Filtered prefetch
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.filter(is_approved=True))
).all()

# Ordered prefetch
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.order_by('-created_at'))
).all()

# Limited prefetch
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.all()[:5])
).all()

# Nested prefetch with filter
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.filter(
        is_approved=True
    ).select_related('author'))
).all()

# Multiple prefetch with different filters
posts = Post.objects.prefetch_related(
    Prefetch('comments', queryset=Comment.objects.filter(is_approved=True), to_attr='approved_comments'),
    Prefetch('comments', queryset=Comment.objects.filter(is_approved=False), to_attr='pending_comments')
).all()

# Usage
for post in posts:
    approved = post.approved_comments  # Only approved comments
    pending = post.pending_comments    # Only pending comments
```

৮৫.৫.2 prefetch_related() with values()

```python
# prefetch with values
posts = Post.objects.prefetch_related('tags').values('title', 'tags__name')
# SQL: SELECT posts.title, tags.name
# FROM posts LEFT JOIN posts_tags ON ...
# LEFT JOIN tags ON ...;

# prefetch with values_list
posts = Post.objects.prefetch_related('tags').values_list('title', 'tags__name')
```

---

৮৫.6 N+1 Query Problem Detection

৮৫.৬.১ Debugging N+1 Queries

```python
# Using django-debug-toolbar
# Install: pip install django-debug-toolbar

# Using connection.queries
from django.db import connection

# Run queries
posts = Post.objects.all()
for post in posts:
    print(post.author.name)

# Check queries
print(len(connection.queries))  # N+1 queries

# After optimization
posts = Post.objects.select_related('author').all()
for post in posts:
    print(post.author.name)

print(len(connection.queries))  # 1 query

# Using Django Silk
# Install: pip install django-silk
```

৮৫.৬.2 Manual Detection

```python
# Check if QuerySet is prefetched
posts = Post.objects.all()
if posts._prefetch_related_lookups:
    print("Has prefetch related")
else:
    print("No prefetch related")

# Check if QuerySet has select_related
if posts.query.select_related:
    print("Has select related")
else:
    print("No select related")
```

---

৮৫.7 select_related এবং prefetch_related-এর ব্যবহারিক উদাহরণ

৮৫.৭.১ Complete Blog with Optimization

```python
# views.py
from django.db.models import Prefetch, Q
from django.shortcuts import render
from .models import Post, Comment, Tag

def blog_home(request):
    # Optimized query with select_related and prefetch_related
    posts = Post.objects.filter(is_published=True).select_related(
        'author',
        'category'
    ).prefetch_related(
        'tags',
        Prefetch('comments', queryset=Comment.objects.filter(
            is_approved=True
        ).select_related('author'), to_attr='approved_comments')
    ).order_by('-created_at')
    
    # Without optimization, this would be N+1 queries
    for post in posts:
        # Author and Category already fetched via select_related
        author_name = post.author.name
        
        # Tags already fetched via prefetch_related
        tag_names = [tag.name for tag in post.tags.all()]
        
        # Approved comments already fetched via Prefetch
        comment_count = len(post.approved_comments)
    
    return render(request, 'blog/home.html', {'posts': posts})

def blog_detail(request, slug):
    # Optimized detail view
    post = Post.objects.select_related(
        'author',
        'author__profile',
        'category'
    ).prefetch_related(
        'tags',
        Prefetch('comments', queryset=Comment.objects.filter(
            is_approved=True
        ).select_related('author'), to_attr='approved_comments')
    ).get(slug=slug)
    
    # Related posts with optimization
    related_posts = Post.objects.filter(
        category=post.category,
        is_published=True
    ).exclude(id=post.id).select_related(
        'author'
    ).prefetch_related(
        'tags'
    )[:5]
    
    return render(request, 'blog/detail.html', {
        'post': post,
        'related_posts': related_posts,
    })
```

---

───────────

📝 সারাংশ (Summary)

· N+1 Query Problem পারফরম্যান্স সমস্যা
· select_related() ForeignKey-এর জন্য JOIN ব্যবহার করে
· prefetch_related() ManyToMany-এর জন্য Separate Query ব্যবহার করে
· Prefetch Custom QuerySet-এর জন্য
· to_attr Custom Attribute নামের জন্য
· connection.queries Query Debugging-এর জন্য

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
select_related() ভুলে যাওয়া ForeignKey-এর জন্য ব্যবহার করুন
prefetch_related() ভুলে যাওয়া ManyToMany-এর জন্য ব্যবহার করুন
Prefetch to_attr ভুলে যাওয়া Custom Attribute দিতে ভুলবেন না
Over-fetching শুধু প্রয়োজনীয় ডেটা আনুন

---

💡 পেশাদার টিপস (Professional Tips)

১. select_related() ব্যবহার করুন: ForeignKey এবং OneToOne-এর জন্য।

```python
posts = Post.objects.select_related('author', 'category')
```

২. prefetch_related() ব্যবহার করুন: ManyToMany এবং Reverse FK-এর জন্য।

```python
posts = Post.objects.prefetch_related('tags', 'comments')
```

৩. Prefetch ব্যবহার করুন: Filtered Prefetch-এর জন্য।

```python
Prefetch('comments', queryset=Comment.objects.filter(is_approved=True))
```

---

🏋️ ব্যায়াম (Exercises)

১. select_related() ব্যবহার করে Author Data একসাথে আনুন।

২. prefetch_related() ব্যবহার করে Tags Data একসাথে আনুন।

৩. Prefetch ব্যবহার করে Filtered Comments আনুন।

৪. select_related() এবং prefetch_related() একসাথে ব্যবহার করুন।

৫. connection.queries ব্যবহার করে Query Count চেক করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Performance Optimizer

```python
# views.py
from django.db.models import Prefetch
from django.shortcuts import render
from .models import Post, Comment

def blog_optimized(request):
    # Optimized query
    posts = Post.objects.select_related(
        'author',
        'category'
    ).prefetch_related(
        'tags',
        Prefetch('comments', queryset=Comment.objects.filter(
            is_approved=True
        ).select_related('author'), to_attr='approved_comments')
    ).filter(is_published=True).order_by('-created_at')
    
    # Check query count
    from django.db import connection
    query_count = len(connection.queries)
    
    return render(request, 'blog/optimized.html', {
        'posts': posts,
        'query_count': query_count,
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ select_related and prefetch_related:

```python
# courses/views.py
from django.db.models import Prefetch, Q
from django.shortcuts import render
from .models import Course, Enrollment, Lesson, Review

def course_list(request):
    # Optimized course list
    courses = Course.objects.filter(is_active=True).select_related(
        'category',
        'teacher'
    ).prefetch_related(
        'tags',
        Prefetch('enrollments', queryset=Enrollment.objects.filter(
            student=request.user.student
        ) if request.user.is_authenticated else Enrollment.objects.none(), to_attr='user_enrollment'),
        Prefetch('reviews', queryset=Review.objects.filter(
            is_approved=True
        ).select_related('student'), to_attr='approved_reviews')
    ).order_by('-created_at')
    
    # Course detail with lessons
    course = Course.objects.select_related(
        'category',
        'teacher'
    ).prefetch_related(
        'tags',
        Prefetch('lessons', queryset=Lesson.objects.order_by('order'), to_attr='ordered_lessons'),
        Prefetch('enrollments', queryset=Enrollment.objects.filter(
            student=request.user.student
        ) if request.user.is_authenticated else Enrollment.objects.none(), to_attr='user_enrollment')
    ).get(id=course_id)
    
    return render(request, 'courses/list.html', {'courses': courses})
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: N+1 Query Problem কী?

উত্তর: N+1 Query Problem হলো যখন একটি Query-এর পর Nটি অতিরিক্ত Query চালানো হয়। select_related() বা prefetch_related() দিয়ে সমাধান করা যায়।

---

প্রশ্ন ২: select_related() এবং prefetch_related()-এর মধ্যে পার্থক্য কী?

উত্তর: select_related() ForeignKey-এর জন্য JOIN ব্যবহার করে (১ Query), prefetch_related() ManyToMany-এর জন্য Separate Query ব্যবহার করে (২+ Queries)।

---

প্রশ্ন ৩: prefetch_related() এর সাথে Prefetch কী?

উত্তর: Prefetch হলো prefetch_related()-এর সাথে Filter, Ordering, Limit যোগ করার উপায়। Custom QuerySet ব্যবহার করা যায়।

---

প্রশ্ন ৪: to_attr কী?

উত্তর: to_attr Prefetch-এ Custom Attribute Name নির্ধারণ করে। এটি prefetch করা ডেটা আলাদা নামে সংরক্ষণ করে।

---

প্রশ্ন ৫: connection.queries কী?

উত্তর: connection.queries হলো Django Debugging-এর জন্য একটি টুল যা চালানো Query গুলো দেখায়।

---

প্রশ্ন ৬: select_related() এবং prefetch_related() একসাথে ব্যবহার করা যায়?

উত্তর: হ্যাঁ, একসাথে ব্যবহার করা যায়। ForeignKey-এর জন্য select_related, ManyToMany-এর জন্য prefetch_related।

---

প্রশ্ন ৭: prefetch_related() কখন কাজ করে না?

উত্তর: prefetch_related() values() এবং values_list()-এর সাথে কাজ করে না। এগুলি ব্যবহার করলে prefetch করা ডেটা কাজ করে না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 85 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই