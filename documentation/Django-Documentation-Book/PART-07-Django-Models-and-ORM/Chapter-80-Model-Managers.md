অধ্যায় ৮০: Model Managers

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Model Methods সম্পর্কে বিস্তারিত জানলাম। এখন Model Managers (মডেল ম্যানেজার) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Model Managers হলো Django ORM-এর ইন্টারফেস (Interface)—এগুলি ডেটাবেস অপারেশন করে এবং Queryset তৈরি করে। এই অধ্যায়ে আমরা Model Managers-এর প্রতিটি দিক, প্রতিটি টাইপ, এবং প্রতিটি ব্যবহার অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Model Manager কী এবং কেন এটি দরকার
• Default Manager (objects)
• Custom Manager তৈরি করা
• Custom QuerySet
• Manager Methods
• Chainable Methods
• Manager with QuerySet
• Multiple Managers
• Default Manager Override
• Manager-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৮০.১ Model Manager কী?

৮০.১.১ Model Manager-এর সংজ্ঞা

Model Manager (মডেল ম্যানেজার) হলো Django Model-এর ডেটাবেস ইন্টারফেস (Database Interface)। এটি Model-এর সাথে ডেটাবেস অপারেশন করার জন্য দায়ী। প্রতিটি Model-এর একটি objects Attribute থাকে যা Default Manager-কে নির্দেশ করে।

সহজ ভাষায়: Model Manager হলো ডেটাবেসের দারোয়ান—এটি ডেটাবেস থেকে ডেটা আনে, তৈরি করে, আপডেট করে, এবং ডিলিট করে।

৮০.১.2 Model Manager-এর সাদৃশ্য (Analogy)

Model Manager বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরি চালান। আপনার একজন লাইব্রেরিয়ান (Manager) আছে যিনি বই খোঁজেন, নতুন বই যোগ করেন, বই আপডেট করেন, এবং বই মুছে ফেলেন।

Model Manager ঠিক তেমনই—এটি ডেটাবেসের সাথে সব অপারেশন করে।

৮০.১.3 Model Manager-এর কাজ

কাজ বিবরণ
Create নতুন Object তৈরি করে
Read Object খোঁজে এবং পড়ে
Update Object আপডেট করে
Delete Object ডিলিট করে
Query Queryset তৈরি করে
Filter ডেটা ফিল্টার করে

৮০.১.4 Default Manager

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    
    # Default manager
    objects = models.Manager()

# Usage
all_posts = Post.objects.all()  # All posts
published_posts = Post.objects.filter(is_published=True)
post = Post.objects.get(id=1)
```

---

৮০.2 Custom Manager তৈরি করা

৮০.২.১ Basic Custom Manager

```python
from django.db import models

class PublishedManager(models.Manager):
    """
    Custom manager for published posts.
    """
    def get_queryset(self):
        """
        Override get_queryset to filter published posts.
        """
        return super().get_queryset().filter(is_published=True)
    
    def recent(self, limit=5):
        """
        Get recent published posts.
        """
        return self.get_queryset().order_by('-created_at')[:limit]
    
    def by_category(self, category_slug):
        """
        Get published posts by category.
        """
        return self.get_queryset().filter(category__slug=category_slug)
    
    def search(self, query):
        """
        Search published posts.
        """
        return self.get_queryset().filter(
            models.Q(title__icontains=query) |
            models.Q(content__icontains=query)
        )

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    category = models.ForeignKey('Category', on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    # Default manager
    objects = models.Manager()
    
    # Custom manager
    published = PublishedManager()
```

৮০.২.2 Custom Manager-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: class PublishedManager(models.Manager):
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Manager তৈরি করার জন্য।

───────────
Word 1: class PublishedManager
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Custom Manager
উদ্দেশ্য: Manager Class

───────────
Word 2: models.Manager
━━━━━━━━━━━━━━━━━━━
অর্থ: Base Manager
উদ্দেশ্য: Manager থেকে Inheritance

───────────
Line: def get_queryset(self):
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Queryset Override করার জন্য।

───────────
Word 1: get_queryset
━━━━━━━━━━━━━━━━━━━
অর্থ: Get Queryset
উদ্দেশ্য: Queryset তৈরি করে

───────────
Line: return super().get_queryset().filter(is_published=True)
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Posts ফিল্টার করে।

───────────
Line: def recent(self, limit=5):
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Recent Posts Method তৈরি করার জন্য।

───────────
Line: return self.get_queryset().order_by('-created_at')[:limit]
────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Recent Posts রিটার্ন করে।

───────────
Line: def search(self, query):
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Search Method তৈরি করার জন্য।

───────────
Line: return self.get_queryset().filter(...)
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Search Query প্রয়োগ করে।

───────────
Usage:

```python
# Using custom manager
published_posts = Post.published.all()
recent_posts = Post.published.recent(limit=10)
category_posts = Post.published.by_category('python')
search_results = Post.published.search('django')

# Using default manager
all_posts = Post.objects.all()
```

---

৮০.3 Custom QuerySet

৮০.৩.১ Custom QuerySet তৈরি করা

```python
from django.db import models

class PostQuerySet(models.QuerySet):
    """
    Custom QuerySet for Post model.
    """
    def published(self):
        """Filter published posts."""
        return self.filter(is_published=True)
    
    def drafts(self):
        """Filter draft posts."""
        return self.filter(is_published=False)
    
    def recent(self, limit=5):
        """Get recent posts."""
        return self.order_by('-created_at')[:limit]
    
    def by_category(self, category_slug):
        """Filter by category."""
        return self.filter(category__slug=category_slug)
    
    def search(self, query):
        """Search posts."""
        return self.filter(
            models.Q(title__icontains=query) |
            models.Q(content__icontains=query)
        )
    
    def with_comments_count(self):
        """Annotate with comments count."""
        return self.annotate(
            comments_count=models.Count('comments')
        )
    
    def popular(self):
        """Order by views."""
        return self.order_by('-views')

class PostManager(models.Manager):
    """
    Custom manager with QuerySet methods.
    """
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db)
    
    def published(self):
        return self.get_queryset().published()
    
    def drafts(self):
        return self.get_queryset().drafts()
    
    def recent(self, limit=5):
        return self.get_queryset().recent(limit)
    
    def by_category(self, category_slug):
        return self.get_queryset().by_category(category_slug)
    
    def search(self, query):
        return self.get_queryset().search(query)

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    category = models.ForeignKey('Category', on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    objects = PostManager()

# Usage
posts = Post.objects.published().recent(10)
posts = Post.objects.search('django').published()
posts = Post.objects.by_category('python').popular()
```

৮০.৩.2 Custom QuerySet-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: class PostQuerySet(models.QuerySet):
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom QuerySet তৈরি করার জন্য।

───────────
Word 1: PostQuerySet
━━━━━━━━━━━━━━━━━━━
অর্থ: Custom QuerySet
উদ্দেশ্য: QuerySet Methods

───────────
Line: def published(self):
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Filter Method।

───────────
Line: return self.filter(is_published=True)
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Posts ফিল্টার করে।

───────────
Line: class PostManager(models.Manager):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Manager তৈরি করার জন্য।

───────────
Line: def get_queryset(self):
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom QuerySet ব্যবহার করার জন্য।

───────────
Line: return PostQuerySet(self.model, using=self._db)
─────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom QuerySet Instance তৈরি করে।

───────────
Usage:

```python
# Chainable methods
posts = Post.objects.published().recent(5)
posts = Post.objects.search('django').by_category('python')
posts = Post.objects.published().with_comments_count()
```

---

৮০.4 Manager Methods

৮০.৪.১ Create Methods

```python
from django.db import models
from django.utils.text import slugify

class PostManager(models.Manager):
    """
    Custom manager with create methods.
    """
    def create_post(self, title, content, author, category=None):
        """
        Create a post with auto-generated slug.
        """
        slug = slugify(title)
        # Ensure unique slug
        original_slug = slug
        counter = 1
        while self.filter(slug=slug).exists():
            slug = f"{original_slug}-{counter}"
            counter += 1
        
        return self.create(
            title=title,
            slug=slug,
            content=content,
            author=author,
            category=category
        )
    
    def get_or_create_post(self, title, defaults=None):
        """
        Get or create a post.
        """
        defaults = defaults or {}
        return self.get_or_create(
            title=title,
            defaults={
                'slug': slugify(title),
                'content': defaults.get('content', ''),
                'author': defaults.get('author'),
                'category': defaults.get('category'),
            }
        )
    
    def bulk_create_posts(self, posts_data):
        """
        Bulk create posts.
        """
        posts = []
        for data in posts_data:
            posts.append(
                self.model(
                    title=data['title'],
                    slug=slugify(data['title']),
                    content=data['content'],
                    author=data['author']
                )
            )
        return self.bulk_create(posts)

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    category = models.ForeignKey('Category', on_delete=models.SET_NULL, null=True)
    
    objects = PostManager()

# Usage
post = Post.objects.create_post(
    title='Hello World',
    content='Content',
    author=user
)

post, created = Post.objects.get_or_create_post(
    title='Hello World',
    defaults={'content': 'Content', 'author': user}
)

posts = Post.objects.bulk_create_posts([
    {'title': 'Post 1', 'content': 'Content 1', 'author': user},
    {'title': 'Post 2', 'content': 'Content 2', 'author': user},
])
```

---

৮০.5 Chainable Methods

৮০.৫.১ Chainable Methods তৈরি করা

```python
from django.db import models

class PostQuerySet(models.QuerySet):
    """
    Chainable QuerySet methods.
    """
    def published(self):
        return self.filter(is_published=True)
    
    def drafts(self):
        return self.filter(is_published=False)
    
    def recent(self, days=7):
        from django.utils import timezone
        from datetime import timedelta
        cutoff = timezone.now() - timedelta(days=days)
        return self.filter(created_at__gte=cutoff)
    
    def by_author(self, author):
        return self.filter(author=author)
    
    def by_category(self, category):
        return self.filter(category=category)
    
    def search(self, query):
        return self.filter(
            models.Q(title__icontains=query) |
            models.Q(content__icontains=query)
        )
    
    def with_comments_count(self):
        return self.annotate(
            comments_count=models.Count('comments')
        )
    
    def with_views(self):
        return self.annotate(
            total_views=models.Sum('views')
        )
    
    def popular(self):
        return self.order_by('-views')

class PostManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db)
    
    def published(self):
        return self.get_queryset().published()
    
    def drafts(self):
        return self.get_queryset().drafts()
    
    def recent(self, days=7):
        return self.get_queryset().recent(days)
    
    def by_author(self, author):
        return self.get_queryset().by_author(author)
    
    def by_category(self, category):
        return self.get_queryset().by_category(category)
    
    def search(self, query):
        return self.get_queryset().search(query)

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    views = models.IntegerField(default=0)
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    category = models.ForeignKey('Category', on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    objects = PostManager()

# Chainable usage
posts = (Post.objects
         .published()
         .recent(days=30)
         .by_author(user)
         .search('django')
         .with_comments_count()
         .popular())

# Another chain
posts = (Post.objects
         .by_category(category)
         .published()
         .recent()
         .with_views())
```

---

৮০.6 Manager with QuerySet

৮০.৬.১ Combined Approach

```python
from django.db import models

class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(is_published=True)
    
    def drafts(self):
        return self.filter(is_published=False)
    
    def recent(self, days=7):
        from django.utils import timezone
        from datetime import timedelta
        cutoff = timezone.now() - timedelta(days=days)
        return self.filter(created_at__gte=cutoff)
    
    def by_author(self, author):
        return self.filter(author=author)
    
    def search(self, query):
        return self.filter(
            models.Q(title__icontains=query) |
            models.Q(content__icontains=query)
        )

class PostManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db)
    
    def published(self):
        return self.get_queryset().published()
    
    def drafts(self):
        return self.get_queryset().drafts()
    
    def recent(self, days=7):
        return self.get_queryset().recent(days)
    
    def by_author(self, author):
        return self.get_queryset().by_author(author)
    
    def search(self, query):
        return self.get_queryset().search(query)
    
    def create_post(self, title, content, author):
        from django.utils.text import slugify
        slug = slugify(title)
        return self.create(
            title=title,
            slug=slug,
            content=content,
            author=author
        )

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    objects = PostManager()

# Usage
posts = Post.objects.published().recent().search('django')
post = Post.objects.create_post('Hello', 'World', user)
```

---

৮০.7 Multiple Managers

৮০.৭.१ Multiple Managers Example

```python
from django.db import models

class PublishedManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)

class DraftManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=False)

class FeaturedManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_featured=True)

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    is_featured = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    # Default manager
    objects = models.Manager()
    
    # Custom managers
    published = PublishedManager()
    drafts = DraftManager()
    featured = FeaturedManager()

# Usage
all_posts = Post.objects.all()
published_posts = Post.published.all()
draft_posts = Post.drafts.all()
featured_posts = Post.featured.all()
```

৮০.৭.2 Multiple Managers with Custom QuerySet

```python
class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(is_published=True)
    
    def drafts(self):
        return self.filter(is_published=False)
    
    def featured(self):
        return self.filter(is_featured=True)

class PublishedManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db).published()

class DraftManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db).drafts()

class FeaturedManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db).featured()

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    is_featured = models.BooleanField(default=False)
    
    objects = models.Manager()
    published = PublishedManager()
    drafts = DraftManager()
    featured = FeaturedManager()
```

---

৮০.8 Default Manager Override

৮০.৮.১ Default Manager Change

```python
from django.db import models

class PublishedManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_published = models.BooleanField(default=False)
    
    # Override default manager
    objects = PublishedManager()
    
    # Other managers
    all_objects = models.Manager()

# Usage
# Default manager (only published)
posts = Post.objects.all()  # Only published posts

# All objects (including drafts)
all_posts = Post.all_objects.all()
```

---

৮০.9 Model Managers-এর ব্যবহারিক উদাহরণ

৮০.৯.१ Complete Blog with Managers

```python
# managers.py
from django.db import models
from django.utils import timezone
from datetime import timedelta

class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status='published')
    
    def drafts(self):
        return self.filter(status='draft')
    
    def archived(self):
        return self.filter(status='archived')
    
    def recent(self, days=7):
        cutoff = timezone.now() - timedelta(days=days)
        return self.filter(created_at__gte=cutoff)
    
    def by_author(self, author):
        return self.filter(author=author)
    
    def by_category(self, category):
        return self.filter(category=category)
    
    def search(self, query):
        return self.filter(
            models.Q(title__icontains=query) |
            models.Q(content__icontains=query)
        )
    
    def popular(self):
        return self.order_by('-views')
    
    def with_comments_count(self):
        return self.annotate(
            comments_count=models.Count('comments')
        )

class PostManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db)
    
    def published(self):
        return self.get_queryset().published()
    
    def drafts(self):
        return self.get_queryset().drafts()
    
    def archived(self):
        return self.get_queryset().archived()
    
    def recent(self, days=7):
        return self.get_queryset().recent(days)
    
    def by_author(self, author):
        return self.get_queryset().by_author(author)
    
    def by_category(self, category):
        return self.get_queryset().by_category(category)
    
    def search(self, query):
        return self.get_queryset().search(query)
    
    def popular(self):
        return self.get_queryset().popular()
    
    def create_post(self, title, content, author, **kwargs):
        from django.utils.text import slugify
        slug = slugify(title)
        return self.create(
            title=title,
            slug=slug,
            content=content,
            author=author,
            **kwargs
        )

# models.py
from django.db import models
from .managers import PostManager

class Post(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default='draft')
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    category = models.ForeignKey('Category', on_delete=models.SET_NULL, null=True)
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    published_at = models.DateTimeField(null=True, blank=True)
    
    objects = PostManager()
    
    def __str__(self):
        return self.title
```

৮০.৯.2 View with Managers

```python
# views.py
from django.shortcuts import render
from .models import Post

def blog_home(request):
    # Using managers
    recent_posts = Post.objects.recent().published()
    popular_posts = Post.objects.popular().published()[:5]
    featured_posts = Post.objects.published().filter(is_featured=True)
    
    # Search
    query = request.GET.get('q')
    if query:
        posts = Post.objects.search(query).published()
    else:
        posts = Post.objects.published().order_by('-created_at')
    
    context = {
        'recent_posts': recent_posts,
        'popular_posts': popular_posts,
        'featured_posts': featured_posts,
        'posts': posts,
        'query': query,
    }
    return render(request, 'blog/home.html', context)

def author_posts(request, username):
    author = get_object_or_404(User, username=username)
    posts = Post.objects.by_author(author).published().order_by('-created_at')
    return render(request, 'blog/author.html', {'posts': posts, 'author': author})

def category_posts(request, slug):
    category = get_object_or_404(Category, slug=slug)
    posts = Post.objects.by_category(category).published().order_by('-created_at')
    return render(request, 'blog/category.html', {'posts': posts, 'category': category})
```

---

───────────

📝 সারাংশ (Summary)

· Model Manager ডেটাবেস ইন্টারফেস
· Custom Manager Custom Queryset এবং Methods
· Custom QuerySet Chainable Methods
· Manager Methods Create, Get_or_create, Bulk_create
· Multiple Managers বিভিন্ন ফিল্টারের জন্য
· Default Manager Override objects পরিবর্তন

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
get_queryset()-এ filter ভুল সঠিক Filter দিন
QuerySet Method-এ return ভুল Queryset রিটার্ন করুন
Manager Method-এ self ব্যবহার self.get_queryset() ব্যবহার করুন
Default Manager Override ভুল all_objects যোগ করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Custom Manager তৈরি করুন: Common Queries-এর জন্য।

```python
class PublishedManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)
```

২. Custom QuerySet ব্যবহার করুন: Chainable Methods-এর জন্য।

```python
class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(is_published=True)
```

৩. Multiple Managers ব্যবহার করুন: বিভিন্ন Filter-এর জন্য।

```python
objects = models.Manager()
published = PublishedManager()
drafts = DraftManager()
```

---

🏋️ ব্যায়াম (Exercises)

১. Custom Manager তৈরি করুন যা Published Posts ফিল্টার করে।

২. Custom QuerySet তৈরি করুন Chainable Methods সহ।

৩. Manager Method তৈরি করুন যা Post তৈরি করে।

৪. Multiple Managers তৈরি করুন।

৫. Default Manager Override করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog with Managers

```python
# managers.py
from django.db import models

class PostQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status='published')
    
    def drafts(self):
        return self.filter(status='draft')
    
    def recent(self, days=7):
        from django.utils import timezone
        from datetime import timedelta
        cutoff = timezone.now() - timedelta(days=days)
        return self.filter(created_at__gte=cutoff)

class PostManager(models.Manager):
    def get_queryset(self):
        return PostQuerySet(self.model, using=self._db)
    
    def published(self):
        return self.get_queryset().published()
    
    def drafts(self):
        return self.get_queryset().drafts()
    
    def recent(self, days=7):
        return self.get_queryset().recent(days)

# models.py
from django.db import models
from .managers import PostManager

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    status = models.CharField(max_length=10, default='draft')
    created_at = models.DateTimeField(auto_now_add=True)
    
    objects = PostManager()
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Model Managers:

```python
# courses/managers.py
from django.db import models

class CourseQuerySet(models.QuerySet):
    def active(self):
        return self.filter(is_active=True)
    
    def free(self):
        return self.filter(price=0)
    
    def paid(self):
        return self.filter(price__gt=0)
    
    def by_level(self, level):
        return self.filter(level=level)
    
    def by_category(self, category):
        return self.filter(category=category)
    
    def popular(self):
        return self.order_by('-enrollment_count')
    
    def recent(self):
        return self.order_by('-created_at')
    
    def search(self, query):
        return self.filter(
            models.Q(title__icontains=query) |
            models.Q(description__icontains=query)
        )

class CourseManager(models.Manager):
    def get_queryset(self):
        return CourseQuerySet(self.model, using=self._db)
    
    def active(self):
        return self.get_queryset().active()
    
    def free(self):
        return self.get_queryset().free()
    
    def paid(self):
        return self.get_queryset().paid()
    
    def by_level(self, level):
        return self.get_queryset().by_level(level)
    
    def by_category(self, category):
        return self.get_queryset().by_category(category)
    
    def popular(self):
        return self.get_queryset().popular()
    
    def recent(self):
        return self.get_queryset().recent()
    
    def search(self, query):
        return self.get_queryset().search(query)

# courses/models.py
from django.db import models
from .managers import CourseManager

class Course(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    level = models.CharField(max_length=20)
    category = models.ForeignKey('Category', on_delete=models.CASCADE)
    is_active = models.BooleanField(default=True)
    enrollment_count = models.IntegerField(default=0)
    rating = models.FloatField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    
    objects = CourseManager()
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Model Manager কী?

উত্তর: Model Manager হলো Django Model-এর ডেটাবেস ইন্টারফেস। এটি ডেটাবেস অপারেশন করে এবং Queryset তৈরি করে।

---

প্রশ্ন ২: Custom Manager কীভাবে তৈরি করবেন?

উত্তর: models.Manager থেকে Inheritance নিয়ে get_queryset() Override করে।

---

প্রশ্ন ৩: Custom QuerySet কী?

উত্তর: Custom QuerySet হলো models.QuerySet থেকে Inheritance নেওয়া Class যা Chainable Methods যোগ করে।

---

প্রশ্ন ৪: Multiple Managers কী?

উত্তর: Multiple Managers হলো এক Model-এ একাধিক Manager। বিভিন্ন ফিল্টারের জন্য ব্যবহার করা হয়।

---

প্রশ্ন ৫: Default Manager Override কেন করবেন?

উত্তর: Default Manager Override করে Default Queryset পরিবর্তন করা যায়। যেমন: সবসময় Published Posts দেখানো।

---

প্রশ্ন ৬: Manager Method-এ self.get_queryset() কেন ব্যবহার করবেন?

উত্তর: self.get_queryset() Custom QuerySet রিটার্ন করে, যা Chainable Methods-এর জন্য প্রয়োজন।

---

প্রশ্ন ৭: Manager এবং QuerySet-এর মধ্যে পার্থক্য কী?

উত্তর: Manager Database Interface, QuerySet Query Methods। Manager QuerySet তৈরি করে এবং পরিচালনা করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৮০ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 80 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮১-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই