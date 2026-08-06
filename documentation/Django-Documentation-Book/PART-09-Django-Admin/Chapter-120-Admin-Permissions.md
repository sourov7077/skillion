━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২০: অ্যাডমিন পারফরম্যান্স অপটিমাইজেশন (Admin Performance Optimization)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা কাস্টম ফর্ম এবং ফর্মসেট সম্পর্কে শিখেছি। এই অধ্যায়ে আমরা অ্যাডমিনের পারফরম্যান্স অপটিমাইজেশন নিয়ে বিস্তারিত আলোচনা করব। Django অ্যাডমিন যখন ডেটাবেসে হাজার হাজার রেকর্ড নিয়ে কাজ করে, তখন পারফরম্যান্স একটি গুরুত্বপূর্ণ বিষয় হয়ে দাঁড়ায়। সঠিক অপটিমাইজেশন ছাড়া অ্যাডমিন পেজ লোড হতে অনেক সময় নিতে পারে, যা ইউজার এক্সপেরিয়েন্সকে খারাপ করে। এই অধ্যায়ে আমরা অ্যাডমিনের পারফরম্যান্স বাড়ানোর সব কৌশল শিখব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• অ্যাডমিন পারফরম্যান্সের গুরুত্ব
• ডেটাবেস কোয়েরি অপটিমাইজেশন (select_related, prefetch_related)
• only() এবং defer() ব্যবহার
• list_per_page এবং show_full_result_count কনফিগারেশন
• ডেটাবেস ইনডেক্সিং
• ক্যাশিং স্ট্রাটেজি
• অ্যাডমিন ভিউ ক্যাশিং
• টেমপ্লেট ফ্র্যাগমেন্ট ক্যাশিং
• অ্যাডমিন সার্চ অপটিমাইজেশন
• ফিল্টার অপটিমাইজেশন (RelatedOnlyFieldListFilter)
• অ্যাডমিন অ্যাকশন অপটিমাইজেশন (bulk_update)
• অ্যাডমিন ফর্ম অপটিমাইজেশন
• ডিবাগ টুলবার ব্যবহার
• অ্যাডমিন লোড টেস্টিং
• অ্যাডমিন মনিটরিং
• অ্যাডমিন স্কেলিং স্ট্রাটেজি
• Skillion প্রজেক্টে পারফরম্যান্স ইমপ্লিমেন্টেশন

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১২০.১ অ্যাডমিন পারফরম্যান্সের গুরুত্ব

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.১.১ কেন পারফরম্যান্স গুরুত্বপূর্ণ?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অ্যাডমিন পারফরম্যান্স গুরুত্বপূর্ণ কারণ:

১. ইউজার এক্সপেরিয়েন্স: ধীর অ্যাডমিন ইউজারদের হতাশ করে
২. উৎপাদনশীলতা: দ্রুত অ্যাডমিন ডেটা ম্যানেজমেন্ট সহজ করে
৩. সার্ভার লোড: অপটিমাইজড কোয়েরি সার্ভারের উপর চাপ কমায়
৪. স্কেলেবিলিটি: ডেটা বাড়ার সাথে সাথে অ্যাডমিন কাজ করতে পারে
৫. কস্ট সেভিং: কম রিসোর্স ব্যবহার করে খরচ কমায়

পারফরম্যান্স সমস্যার সাধারণ লক্ষণ:

· অ্যাডমিন পেজ লোড হতে ৫+ সেকেন্ড সময় নেয়
· ডেটাবেসে হাজার হাজার কোয়েরি চলে
· মেমোরি ইউসেজ বেশি হয়
· সার্ভার CPU ৮০%+ ব্যবহার করে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.১.২ পারফরম্যান্স পরিমাপের টুল

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# ১. Django Debug Toolbar
# pip install django-debug-toolbar

# settings.py
INSTALLED_APPS = [
    # ...
    'debug_toolbar',
]

MIDDLEWARE = [
    # ...
    'debug_toolbar.middleware.DebugToolbarMiddleware',
]

INTERNAL_IPS = [
    '127.0.0.1',
]

# urls.py
from django.urls import path, include

urlpatterns = [
    path('__debug__/', include('debug_toolbar.urls')),
    # ...
]

# ২. django-silk
# pip install django-silk

# ৩. ডেটাবেস কোয়েরি লগিং
# settings.py
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'loggers': {
        'django.db.backends': {
            'level': 'DEBUG',
            'handlers': ['console'],
        },
    },
}

# ৪. কাস্টম কোয়েরি মনিটর
import time
from django.db import connection

def query_monitor(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"Query time: {end - start:.3f}s")
        print(f"Number of queries: {len(connection.queries)}")
        return result
    return wrapper
```

---

১২০.২ ডেটাবেস কোয়েরি অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.২.১ select_related ব্যবহার (ForeignKey)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

select_related JOIN ব্যবহার করে সম্পর্কিত ডেটা একক কোয়েরিতে আনে:

```python
# admin.py
from django.contrib import admin
from django.db.models import Q
from .models import Post, Comment, User

class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'category', 'created_at')
    
    # ১. list_select_related ব্যবহার
    list_select_related = ('author', 'category')
    # SQL: SELECT * FROM blog_post
    #      JOIN auth_user ON blog_post.author_id = auth_user.id
    #      JOIN blog_category ON blog_post.category_id = blog_category.id
    
    # ২. nested select_related
    list_select_related = ('author', 'author__profile', 'category')
    # SQL: JOIN auth_user, auth_user_profile, blog_category
    
    def get_queryset(self, request):
        """৩. get_queryset()-এ select_related"""
        qs = super().get_queryset(request)
        return qs.select_related(
            'author',
            'author__profile',
            'category',
            'category__parent'
        )
```

পারফরম্যান্স তুলনা:

```python
# select_related ছাড়া (N+1 সমস্যা)
# ১০০টি পোস্টের জন্য:
# SELECT * FROM blog_post; (1 query)
# SELECT * FROM auth_user WHERE id=1; (1 query)
# SELECT * FROM auth_user WHERE id=2; (1 query)
# ... ১০০টি আলাদা query
# মোট: 1 + N = 101 queries

# select_related সহ
# SELECT blog_post.*, auth_user.*, blog_category.*
# FROM blog_post
# LEFT JOIN auth_user ON blog_post.author_id = auth_user.id
# LEFT JOIN blog_category ON blog_post.category_id = blog_category.id;
# মোট: 1 query (JOIN সহ)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.২.২ prefetch_related ব্যবহার (ManyToMany, Reverse FK)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

prefetch_related পৃথক কোয়েরি চালিয়ে Python-এ ডেটা জয়েন করে:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'tag_list', 'comment_count')
    
    def get_queryset(self, request):
        """prefetch_related ব্যবহার"""
        qs = super().get_queryset(request)
        return qs.select_related('author').prefetch_related(
            'tags',  # ManyToManyField
            'comments',  # Reverse ForeignKey
            'comments__author',  # নেস্টেড prefetch
        )
    
    def tag_list(self, obj):
        """ট্যাগ লিস্ট দেখানো (prefetch করা ডেটা ব্যবহার)"""
        return ', '.join([tag.name for tag in obj.tags.all()])
    tag_list.short_description = 'Tags'
    
    def comment_count(self, obj):
        """কমেন্ট কাউন্ট (prefetch করা ডেটা ব্যবহার)"""
        return obj.comments.count()
    comment_count.short_description = 'Comments'
```

Prefetch_related-এর প্রকারভেদ:

```python
from django.db.models import Prefetch

class PostAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        
        # ১. বেসিক prefetch
        qs = qs.prefetch_related('tags')
        
        # ২. কাস্টম কোয়েরি সহ prefetch
        qs = qs.prefetch_related(
            Prefetch('comments', 
                    queryset=Comment.objects.filter(is_approved=True).select_related('author'))
        )
        
        # ৩. নেস্টেড prefetch
        qs = qs.prefetch_related(
            'comments__author',
            'comments__replies',
        )
        
        # ৪. To-attr ব্যবহার
        qs = qs.prefetch_related(
            Prefetch('comments', 
                    queryset=Comment.objects.filter(is_approved=True),
                    to_attr='approved_comments')
        )
        
        return qs
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.২.৩ only() এবং defer() ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

only() শুধু নির্দিষ্ট ফিল্ড লোড করে, defer() নির্দিষ্ট ফিল্ড বাদ দেয়:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'created_at')
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        
        # ১. only() — শুধু প্রয়োজনীয় ফিল্ড
        return qs.only(
            'id', 
            'title', 
            'author_id', 
            'created_at'
        )
        # SQL: SELECT id, title, author_id, created_at FROM blog_post
        
        # ২. defer() — বড় ফিল্ড বাদ
        return qs.defer('content', 'raw_html')
        # SQL: SELECT সব ফিল্ড EXCEPT content, raw_html
        
        # ৩. সম্পর্কিত ফিল্ডে only()
        return qs.select_related('author').only(
            'title',
            'author__username',
            'author__email',
        )
```

পারফরম্যান্স প্রভাব:

```python
# without only() — সব ফিল্ড লোড
# SELECT id, title, content, raw_html, author_id, created_at, updated_at, ...
# FROM blog_post; (10+ columns)

# with only() — শুধু প্রয়োজনীয় ফিল্ড
# SELECT id, title, created_at FROM blog_post; (3 columns)
# ডেটা ট্রান্সফার ৭০% কম, মেমোরি ৭০% কম
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.২.৪ annotate() এবং aggregate() ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.db.models import Count, Sum, Avg, Q

class PostAdmin(admin.ModelAdmin):
    list_display = (
        'title', 
        'author', 
        'comment_count', 
        'avg_rating',
        'total_views'
    )
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        
        # ১. Count — মোট কমেন্ট
        qs = qs.annotate(
            comment_count=Count('comments', distinct=True)
        )
        
        # ২. Sum — মোট ভিউ
        qs = qs.annotate(
            total_views=Sum('views')
        )
        
        # ৩. Avg — গড় রেটিং
        qs = qs.annotate(
            avg_rating=Avg('reviews__rating')
        )
        
        # ৪. কন্ডিশনাল Count
        qs = qs.annotate(
            approved_comments=Count(
                'comments',
                filter=Q(comments__is_approved=True),
                distinct=True
            )
        )
        
        return qs
    
    def comment_count(self, obj):
        return obj.comment_count
    comment_count.short_description = 'Comments'
    comment_count.admin_order_field = 'comment_count'
    
    def avg_rating(self, obj):
        if obj.avg_rating:
            return f"{obj.avg_rating:.1f}★"
        return '—'
    avg_rating.short_description = 'Rating'
    avg_rating.admin_order_field = 'avg_rating'
    
    def total_views(self, obj):
        return obj.total_views or 0
    total_views.short_description = 'Views'
    total_views.admin_order_field = 'total_views'
```

---

১২০.৩ অ্যাডমিন লিস্ট ভিউ অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৩.১ list_per_page কনফিগারেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PostAdmin(admin.ModelAdmin):
    # ১. প্রতি পৃষ্ঠায় আইটেম সংখ্যা
    list_per_page = 25  # ডিফল্ট ১০০
    
    # ২. show_full_result_count বন্ধ
    show_full_result_count = False  # মোট কাউন্ট দেখাবে না (দ্রুত)
    
    # ৩. list_max_show_all সীমিত
    list_max_show_all = 200  # ২০০+ হলে "Show all" লিংক দেখাবে না
```

পারফরম্যান্স প্রভাব:

```python
# list_per_page = 100
# SELECT * FROM blog_post LIMIT 100; (1 query)
# SELECT COUNT(*) FROM blog_post; (1 query)
# মোট: 2 queries (100 items)

# list_per_page = 25 + show_full_result_count = False
# SELECT * FROM blog_post LIMIT 25; (1 query)
# SELECT COUNT(*) FROM blog_post; (1 query — কিন্তু পেজিনেশনে ব্যবহৃত হয়)
# মোট: 2 queries (25 items) — ৭৫% কম ডেটা

# list_per_page = 25 + show_full_result_count = True
# SELECT * FROM blog_post LIMIT 25; (1 query)
# SELECT COUNT(*) FROM blog_post; (1 query)
# মোট: 2 queries (25 items) — ডেটা কম কিন্তু কাউন্ট কোয়েরি এক্সট্রা
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৩.২ ফিল্টার অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.contrib import admin

class PostAdmin(admin.ModelAdmin):
    list_filter = (
        # ১. RelatedOnlyFieldListFilter — শুধু ব্যবহৃত মান দেখায়
        ('category', admin.RelatedOnlyFieldListFilter),
        ('author', admin.RelatedOnlyFieldListFilter),
        
        # ২. DateFieldListFilter — ডেট-ভিত্তিক ফিল্টার
        ('created_at', admin.DateFieldListFilter),
        
        # ৩. AllValuesFieldListFilter — ইউনিক মান
        ('status', admin.AllValuesFieldListFilter),
    )
    
    # ৪. ডাইনামিক ফিল্টার
    def get_list_filter(self, request):
        """ইউজারভিত্তিক ফিল্টার"""
        filters = ['status']
        
        if request.user.is_superuser:
            filters.extend(['category', 'author'])
            filters.append(('created_at', admin.DateFieldListFilter))
        
        return tuple(filters)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৩.৩ সার্চ অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PostAdmin(admin.ModelAdmin):
    # ১. কম ফিল্ডে সার্চ
    search_fields = (
        'title',
        'author__username',
        # 'content',  # বড় টেক্সট ফিল্ডে সার্চ ধীর — বাদ দিন
    )
    
    # ২. Exact match ব্যবহার
    search_fields = (
        '=title',  # exact match — দ্রুত
        '^title',  # starts with — মাঝারি
        # 'title',  # contains (icontains) — ধীর
    )
    
    # ৩. কাস্টম সার্চ লজিক
    def get_search_results(self, request, queryset, search_term):
        queryset, use_distinct = super().get_search_results(
            request, queryset, search_term
        )
        
        # ৪. সার্চ টার্ম ফিল্টার
        if search_term.isdigit():
            queryset = queryset.filter(id=int(search_term))
        
        return queryset, use_distinct
```

---

১২০.৪ ডেটাবেস ইনডেক্সিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৪.১ মডেল ইনডেক্স তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200, db_index=True)
    author = models.ForeignKey(User, on_delete=models.CASCADE, db_index=True)
    category = models.ForeignKey(Category, on_delete=models.CASCADE, db_index=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    published_at = models.DateTimeField(null=True, blank=True, db_index=True)
    views = models.PositiveIntegerField(default=0, db_index=True)
    
    class Meta:
        indexes = [
            # ১. কম্পোজিট ইনডেক্স
            models.Index(fields=['status', 'created_at']),
            models.Index(fields=['author', 'status']),
            models.Index(fields=['category', 'created_at']),
            
            # ২. ডিসেন্ডিং ইনডেক্স
            models.Index(fields=['-created_at']),
            
            # ৩. কন্ডিশনাল ইনডেক্স (PostgreSQL)
            models.Index(
                fields=['status'],
                condition=models.Q(status='published'),
                name='published_posts_idx'
            ),
            
            # ৪. Partial ইনডেক্স
            models.Index(
                fields=['title'],
                condition=models.Q(is_deleted=False),
                name='active_posts_title_idx'
            ),
        ]
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৪.২ মাইগ্রেশন তৈরি এবং ইনডেক্স প্রয়োগ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```bash
# ১. মাইগ্রেশন তৈরি
python manage.py makemigrations

# ২. মাইগ্রেশন চেক (SQL দেখতে)
python manage.py sqlmigrate blog 0002

# ৩. মাইগ্রেশন প্রয়োগ
python manage.py migrate

# ৪. ইনডেক্স তৈরি হয়েছে কিনা চেক
# PostgreSQL:
# \d blog_post
# \di
```

---

১২০.৫ ক্যাশিং স্ট্রাটেজি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৫.১ অ্যাডমিন ভিউ ক্যাশিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# views.py
from django.views.decorators.cache import cache_page
from django.views.decorators.vary import vary_on_cookie, vary_on_headers

@cache_page(60 * 15)  # ১৫ মিনিট ক্যাশ
@vary_on_cookie  # ইউজারভিত্তিক ক্যাশ
def admin_dashboard(request):
    # ড্যাশবোর্ড ডেটা
    return render(request, 'admin/dashboard.html', context)

@cache_page(60 * 5)  # ৫ মিনিট
@vary_on_headers('User-Agent')  # ব্রাউজারভিত্তিক ক্যাশ
def admin_stats(request):
    # স্ট্যাটিস্টিক্স
    return JsonResponse(data)
```

```python
# urls.py
from django.views.decorators.cache import cache_page

urlpatterns = [
    path('admin/dashboard/', cache_page(60 * 15)(admin_dashboard)),
    path('admin/stats/', cache_page(60 * 5)(admin_stats)),
]
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৫.২ টেমপ্লেট ফ্র্যাগমেন্ট ক্যাশিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% load cache %}

<!-- ১. সিম্পল ফ্র্যাগমেন্ট ক্যাশ -->
{% cache 300 admin_stats request.user.id %}
    <div class="stats">
        <h3>Statistics</h3>
        <p>Total Posts: {{ total_posts }}</p>
        <p>Total Users: {{ total_users }}</p>
    </div>
{% endcache %}

<!-- ২. টাইমআউট এবং কী সহ -->
{% cache 600 recent_activity request.user.id %}
    <div class="recent-activity">
        {% for action in recent_actions %}
            <p>{{ action }}</p>
        {% endfor %}
    </div>
{% endcache %}

<!-- ৩. ভার্সনিং সহ -->
{% cache 300 sidebar request.user.id LANGUAGE_CODE %}
    <div class="sidebar">
        <!-- কন্টেন্ট -->
    </div>
{% endcache %}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৫.৩ Low-Level ক্যাশ ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.core.cache import cache
from django.contrib import admin

class PostAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        """ক্যাশড কোয়েরিসেট"""
        cache_key = f'admin_posts_{request.user.id}'
        qs = cache.get(cache_key)
        
        if qs is None:
            qs = super().get_queryset(request).select_related('author')
            cache.set(cache_key, qs, 60 * 5)  # ৫ মিনিট
        
        return qs
    
    def changelist_view(self, request, extra_context=None):
        """ক্যাশড চেঞ্জলিস্ট"""
        cache_key = f'changelist_{request.user.id}_{request.GET.urlencode()}'
        response = cache.get(cache_key)
        
        if response is None:
            response = super().changelist_view(request, extra_context)
            cache.set(cache_key, response, 60 * 2)
        
        return response

# ক্যাশ ইনভ্যালিডেশন
def invalidate_post_cache(sender, instance, **kwargs):
    cache.delete('admin_posts')
    cache.delete_pattern('changelist_*')
    cache.delete_pattern('admin_stats_*')
```

---

১২০.৬ অ্যাডমিন অ্যাকশন অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৬.১ bulk_update ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.db.models import F

class PostAdmin(admin.ModelAdmin):
    actions = [bulk_publish, bulk_update_views]
    
    def bulk_publish(modeladmin, request, queryset):
        """bulk_update ব্যবহার"""
        # ১. update() — সবচেয়ে দ্রুত
        count = queryset.update(status='published')
        modeladmin.message_user(request, f"{count} posts published.")
    bulk_publish.short_description = "Publish selected posts"
    
    def bulk_update_views(modeladmin, request, queryset):
        """F() এক্সপ্রেশন ব্যবহার"""
        count = queryset.update(views=F('views') + 1)
        modeladmin.message_user(request, f"{count} posts view count updated.")
    bulk_update_views.short_description = "Increment views"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৬.২ bulk_create ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def duplicate_posts(modeladmin, request, queryset):
    """bulk_create ব্যবহার"""
    new_posts = []
    for post in queryset:
        new_posts.append(Post(
            title=f"{post.title} (Copy)",
            content=post.content,
            author=post.author,
            status='draft',
        ))
    
    # bulk_create — একক কোয়েরি
    created = Post.objects.bulk_create(new_posts)
    modeladmin.message_user(request, f"{len(created)} posts duplicated.")
duplicate_posts.short_description = "Duplicate selected posts"
```

---

১২০.৭ অ্যাডমিন মিডিয়া অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৭.১ স্ট্যাটিক ফাইল অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# settings.py

# ১. স্ট্যাটিক ফাইল সংগ্রহ
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
STATICFILES_STORAGE = 'django.contrib.staticfiles.storage.ManifestStaticFilesStorage'

# ২. CDN ব্যবহার
STATIC_URL = 'https://cdn.skillion.com/static/'

# ৩. Minification
INSTALLED_APPS = [
    # ...
    'compressor',
]

STATICFILES_FINDERS = [
    'django.contrib.staticfiles.finders.FileSystemFinder',
    'django.contrib.staticfiles.finders.AppDirectoriesFinder',
    'compressor.finders.CompressorFinder',
]

COMPRESS_ENABLED = True
COMPRESS_OFFLINE = True
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৭.২ ইমেজ অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# models.py
from django.db import models
from django.core.files.images import ImageFile
from PIL import Image
import io

class Course(models.Model):
    thumbnail = models.ImageField(upload_to='courses/thumbnails/')
    
    def save(self, *args, **kwargs):
        """ইমেজ অপটিমাইজ"""
        if self.thumbnail:
            # ১. ইমেজ রিসাইজ
            img = Image.open(self.thumbnail)
            if img.width > 800 or img.height > 600:
                img.thumbnail((800, 600))
            
            # ২. কম্প্রেশন
            output = io.BytesIO()
            img.save(output, format='JPEG', quality=85, optimize=True)
            output.seek(0)
            
            # ৩. সেভ
            self.thumbnail = ImageFile(output, name=self.thumbnail.name)
        
        super().save(*args, **kwargs)
```

---

১২০.৮ অ্যাডমিন মনিটরিং এবং ডিবাগিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৮.১ Django Debug Toolbar কনফিগারেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# settings.py
INSTALLED_APPS = [
    # ...
    'debug_toolbar',
]

MIDDLEWARE = [
    'debug_toolbar.middleware.DebugToolbarMiddleware',
    # ...
]

INTERNAL_IPS = [
    '127.0.0.1',
    'localhost',
]

DEBUG_TOOLBAR_CONFIG = {
    'SHOW_TOOLBAR_CALLBACK': lambda request: request.user.is_superuser,
    'INTERCEPT_REDIRECTS': False,
    'SHOW_TEMPLATE_CONTEXT': True,
    'SHOW_TEMPLATE_INSPECTOR': True,
    'EXTRA_SIGNALS': [],
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৮.২ কাস্টম পারফরম্যান্স মনিটর

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# middleware.py
import time
import logging
from django.db import connection

logger = logging.getLogger(__name__)

class PerformanceMonitorMiddleware:
    """পারফরম্যান্স মনিটর মিডলওয়্যার"""
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.slow_query_threshold = 1.0  # ১ সেকেন্ড
    
    def __call__(self, request):
        # রিকোয়েস্ট শুরু
        start_time = time.time()
        
        # রিকোয়েস্ট প্রসেস
        response = self.get_response(request)
        
        # রিকোয়েস্ট শেষ
        duration = time.time() - start_time
        
        # শুধু অ্যাডমিন URL-এর জন্য
        if request.path.startswith('/admin/'):
            # ডেটাবেস কোয়েরি লগ
            query_count = len(connection.queries)
            
            # স্লো কোয়েরি চেক
            for query in connection.queries:
                if float(query['time']) > self.slow_query_threshold:
                    logger.warning(
                        f"Slow query: {query['time']}s | {query['sql'][:200]}"
                    )
            
            # মেট্রিক্স লগ
            logger.info(
                f"Admin performance: {duration:.3f}s, "
                f"{query_count} queries, "
                f"Path: {request.path}"
            )
        
        return response
```

```python
# admin.py
class PerformanceAdmin(admin.ModelAdmin):
    """পারফরম্যান্স ট্র্যাকিং সহ ModelAdmin"""
    
    def changelist_view(self, request, extra_context=None):
        import time
        start = time.time()
        
        response = super().changelist_view(request, extra_context)
        
        duration = time.time() - start
        if duration > 2.0:  # ২ সেকেন্ডের বেশি
            self.message_user(
                request,
                f"Warning: Page loaded in {duration:.2f}s",
                level='WARNING'
            )
        
        return response
```

---

১২০.৯ অ্যাডমিন স্কেলিং স্ট্রাটেজি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৯.১ ডেটাবেস রিড রেপ্লিকা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'skillion',
        'HOST': 'primary.db.skillion.com',
        'USER': 'skillion_user',
        'PASSWORD': 'password',
    },
    'replica': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'skillion',
        'HOST': 'replica.db.skillion.com',
        'USER': 'skillion_user',
        'PASSWORD': 'password',
        'TEST': {
            'MIRROR': 'default',
        },
    }
}

# DATABASE_ROUTERS = ['your_project.routers.ReplicaRouter']
```

```python
# routers.py
class ReplicaRouter:
    """ডেটাবেস রাউটার"""
    
    def db_for_read(self, model, **hints):
        """শুধু অ্যাডমিন রিকোয়েস্ট রেপ্লিকা ব্যবহার করে"""
        if hints.get('admin', False):
            return 'replica'
        return 'default'
    
    def db_for_write(self, model, **hints):
        return 'default'
    
    def allow_relation(self, obj1, obj2, **hints):
        return True
    
    def allow_migrate(self, db, app_label, model_name=None, **hints):
        return db == 'default'
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১২০.৯.২ ক্যাশ ব্যাকেন্ড কনফিগারেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# settings.py

# ১. Redis ক্যাশ
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://redis.skillion.com:6379/1',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
            'PASSWORD': 'redis_password',
            'SOCKET_CONNECT_TIMEOUT': 5,
            'SOCKET_TIMEOUT': 5,
            'CONNECTION_POOL_CLASS': 'redis.BlockingConnectionPool',
            'CONNECTION_POOL_CLASS_KWARGS': {
                'max_connections': 50,
                'timeout': 20,
            },
            'MAX_CONNECTIONS': 1000,
            'PICKLE_VERSION': -1,
        },
        'KEY_PREFIX': 'skillion_admin',
        'TIMEOUT': 300,  # ৫ মিনিট
    }
}

# ২. সেশন ক্যাশ
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
SESSION_CACHE_ALIAS = 'default'
```

---

১২০.১০ অনুশীলন (Exercises)

Exercise 1:
PostAdmin-এ select_related এবং prefetch_related ব্যবহার করে কোয়েরি কমান। list_display-এ author, category, tags, comments দেখান।

Exercise 2:
CourseAdmin-এ annotate ব্যবহার করে student_count, avg_rating, revenue দেখান। list_per_page ২০ করুন।

Exercise 3:
Product মডেলে db_index=True এবং Meta.indexes যোগ করুন। django-debug-toolbar ব্যবহার করে পারফরম্যান্স চেক করুন।

Exercise 4:
অ্যাডমিন ড্যাশবোর্ডে cache_page ব্যবহার করে ৫ মিনিটের জন্য ক্যাশ করুন।

Exercise 5:
Skillion প্রজেক্টের CourseAdmin-এ bulk_update ব্যবহার করে সব কোর্সের প্রাইস ১০% বাড়ানোর অ্যাকশন যোগ করুন।

---

১২০.১১ সারাংশ (Summary)

📝 অধ্যায় ১২০-এর সারাংশ:

1. select_related ForeignKey-এর জন্য JOIN ব্যবহার করে কোয়েরি কমায়
2. prefetch_related ManyToMany এবং Reverse FK-এর জন্য পৃথক কোয়েরি চালায়
3. only() এবং defer() শুধু প্রয়োজনীয় ফিল্ড লোড করে
4. annotate() এবং aggregate() ডেটাবেস-লেভেলে গণনা করে
5. list_per_page কমানো ডেটা ট্রান্সফার কমায়
6. show_full_result_count = False কাউন্ট কোয়েরি বাদ দেয়
7. RelatedOnlyFieldListFilter ফিল্টার ডেটা কমায়
8. ডেটাবেস ইনডেক্স সার্চ এবং ফিল্টার দ্রুত করে
9. ক্যাশিং বারবার একই ডেটা লোড হওয়া বন্ধ করে
10. bulk_update এবং bulk_create বাল্ক অপারেশন দ্রুত করে
11. Django Debug Toolbar পারফরম্যান্স মনিটর করতে সাহায্য করে
12. স্কেলিং রিড রেপ্লিকা এবং ক্যাশ ব্যাকেন্ড ব্যবহার করে

---

১২০.১২ সাধারণ ভুল (Common Mistakes)

⚠️ 1. select_related না ব্যবহার করা:

```python
# ভুল — N+1 সমস্যা
list_display = ('title', 'author__username', 'category__name')

# সঠিক
list_select_related = ('author', 'category')
```

⚠️ 2. prefetch_related না ব্যবহার করা:

```python
# ভুল — ManyToMany-এর জন্য আলাদা কোয়েরি
def tag_list(self, obj):
    return ', '.join([tag.name for tag in obj.tags.all()])

# সঠিক
def get_queryset(self, request):
    return super().get_queryset(request).prefetch_related('tags')
```

⚠️ 3. list_per_page খুব বেশি রাখা:

```python
# ভুল — ১০০০ আইটেম লোড
list_per_page = 1000

# সঠিক
list_per_page = 25  # অথবা ৫০
```

⚠️ 4. show_full_result_count True রাখা:

```python
# ভুল — বড় ডেটাবেসে ধীর
show_full_result_count = True

# সঠিক
show_full_result_count = False
```

⚠️ 5. ইনডেক্স না তৈরি করা:

```python
# ভুল — db_index=False
title = models.CharField(max_length=200)

# সঠিক
title = models.CharField(max_length=200, db_index=True)
```

---

১২০.১৩ পেশাদার টিপস (Professional Tips)

💡 1. Django Silk ব্যবহার:

```bash
pip install django-silk
# অ্যাডমিনে SQL প্রোফাইলিং
```

💡 2. PostgreSQL EXPLAIN ব্যবহার:

```sql
EXPLAIN ANALYZE SELECT * FROM blog_post WHERE status='published';
```

💡 3. ক্যাশ ইনভ্যালিডেশন সিগন্যাল:

```python
from django.db.models.signals import post_save, post_delete
from django.core.cache import cache

@receiver(post_save, sender=Post)
def clear_post_cache(sender, instance, **kwargs):
    cache.delete(f'post_{instance.id}')
    cache.delete('post_list')
```

💡 4. অ্যাডমিন অডিট লগ:

```python
class AuditLogAdmin(admin.ModelAdmin):
    def log_action(self, request, obj, action_flag, change_message):
        # অ্যাকশন লগ
        pass
```

💡 5. পারফরম্যান্স টেস্ট:

```python
# tests/test_performance.py
from django.test import TestCase
from django.urls import reverse

class AdminPerformanceTest(TestCase):
    def test_admin_changelist_performance(self):
        # ১০০০টি পোস্ট তৈরি
        # লোড টেস্ট
        pass
```

---

১২০.১৪ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ পারফরম্যান্স অপটিমাইজেশন:

```python
# Skillion/courses/admin.py
from django.contrib import admin
from django.db.models import Count, Sum, Avg, Q
from django.core.cache import cache
from .models import Course, Enrollment, Review

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    # ==================== লিস্ট ভিউ অপটিমাইজেশন ====================
    list_display = (
        'title',
        'teacher_name',
        'price_display',
        'student_count',
        'avg_rating',
        'revenue',
        'status',
        'created_at'
    )
    
    list_select_related = ('teacher', 'teacher__user')
    list_per_page = 20
    show_full_result_count = False
    list_max_show_all = 200
    
    # ==================== ফিল্টার অপটিমাইজেশন ====================
    list_filter = (
        'status',
        'is_featured',
        ('teacher', admin.RelatedOnlyFieldListFilter),
        ('created_at', admin.DateFieldListFilter),
    )
    
    # ==================== সার্চ অপটিমাইজেশন ====================
    search_fields = (
        '=title',  # exact match
        '^title',  # starts with
        'teacher__user__username',
        'teacher__user__email',
    )
    
    # ==================== কোয়েরি অপটিমাইজেশন ====================
    def get_queryset(self, request):
        """অপটিমাইজড কোয়েরিসেট"""
        cache_key = f'admin_courses_{request.user.id}'
        qs = cache.get(cache_key)
        
        if qs is None:
            qs = super().get_queryset(request)
            qs = qs.select_related('teacher', 'teacher__user')
            qs = qs.only(
                'id', 'title', 'price', 'discount_price', 'is_free',
                'status', 'is_featured', 'created_at', 'teacher_id'
            )
            qs = qs.annotate(
                student_count=Count('enrollments', distinct=True),
                active_students=Count(
                    'enrollments',
                    filter=Q(enrollments__is_active=True),
                    distinct=True
                ),
                completed_students=Count(
                    'enrollments',
                    filter=Q(enrollments__is_completed=True),
                    distinct=True
                ),
                avg_rating=Avg('reviews__rating'),
                total_reviews=Count('reviews', distinct=True),
                revenue=Sum('payments__amount', filter=Q(payments__status='completed')),
            )
            cache.set(cache_key, qs, 60 * 5)  # ৫ মিনিট
        
        return qs
    
    # ==================== কাস্টম কলাম ====================
    def teacher_name(self, obj):
        return obj.teacher.user.get_full_name() if obj.teacher else '—'
    teacher_name.short_description = 'Teacher'
    teacher_name.admin_order_field = 'teacher__user__username'
    
    def price_display(self, obj):
        if obj.is_free:
            return 'FREE'
        if obj.discount_price:
            return f"${obj.discount_price} (was ${obj.price})"
        return f"${obj.price}"
    price_display.short_description = 'Price'
    price_display.admin_order_field = 'price'
    
    def student_count(self, obj):
        return obj.student_count or 0
    student_count.short_description = 'Students'
    student_count.admin_order_field = 'student_count'
    
    def avg_rating(self, obj):
        if obj.avg_rating:
            return f"{obj.avg_rating:.1f}★"
        return '—'
    avg_rating.short_description = 'Rating'
    avg_rating.admin_order_field = 'avg_rating'
    
    def revenue(self, obj):
        if obj.revenue:
            return f"${obj.revenue:.2f}"
        return '$0.00'
    revenue.short_description = 'Revenue'
    revenue.admin_order_field = 'revenue'
    
    # ==================== অ্যাকশন অপটিমাইজেশন ====================
    actions = ['bulk_publish', 'bulk_unpublish', 'bulk_price_update']
    
    def bulk_publish(self, request, queryset):
        """bulk_update ব্যবহার"""
        count = queryset.update(status='published')
        self.message_user(request, f"{count} courses published.")
    bulk_publish.short_description = "Publish selected courses"
    
    def bulk_unpublish(self, request, queryset):
        count = queryset.update(status='draft')
        self.message_user(request, f"{count} courses unpublished.")
    bulk_unpublish.short_description = "Unpublish selected courses"
    
    def bulk_price_update(self, request, queryset):
        """F() এক্সপ্রেশন ব্যবহার"""
        from django.db.models import F
        count = queryset.update(price=F('price') * 1.10)
        self.message_user(request, f"{count} courses price increased by 10%.")
    bulk_price_update.short_description = "Increase price by 10%"
    
    # ==================== ক্যাশ ইনভ্যালিডেশন ====================
    def save_model(self, request, obj, form, change):
        super().save_model(request, obj, form, change)
        # ক্যাশ ক্লিয়ার
        cache.delete_pattern('admin_courses_*')
    
    def delete_model(self, request, obj):
        super().delete_model(request, obj)
        cache.delete_pattern('admin_courses_*')
    
    # ==================== পারফরম্যান্স চেক ====================
    def changelist_view(self, request, extra_context=None):
        import time
        start = time.time()
        
        response = super().changelist_view(request, extra_context)
        
        duration = time.time() - start
        if duration > 2.0:
            self.message_user(
                request,
                f"⏱️ Page loaded in {duration:.2f}s",
                level='WARNING'
            )
        
        return response

# ==================== ডেটাবেস ইনডেক্স ====================
# models.py
class Course(models.Model):
    # ...
    class Meta:
        indexes = [
            models.Index(fields=['status', 'created_at']),
            models.Index(fields=['teacher', 'status']),
            models.Index(fields=['price']),
            models.Index(fields=['-created_at']),
            # Partial index for published courses
            models.Index(
                fields=['title'],
                condition=models.Q(status='published'),
                name='published_courses_title_idx'
            ),
        ]
```

```python
# Skillion/project/settings.py
# ==================== ক্যাশ কনফিগারেশন ====================
CACHES = {
    'default': {
        'BACKEND': 'django_redis.cache.RedisCache',
        'LOCATION': 'redis://localhost:6379/1',
        'OPTIONS': {
            'CLIENT_CLASS': 'django_redis.client.DefaultClient',
            'MAX_CONNECTIONS': 100,
            'PICKLE_VERSION': -1,
        },
        'KEY_PREFIX': 'skillion_admin',
        'TIMEOUT': 300,
    }
}

# ==================== সেশন ক্যাশ ====================
SESSION_ENGINE = 'django.contrib.sessions.backends.cache'
SESSION_CACHE_ALIAS = 'default'

# ==================== স্ট্যাটিক ফাইল ====================
STATICFILES_STORAGE = 'django.contrib.staticfiles.storage.ManifestStaticFilesStorage'

# ==================== ডিবাগ টুলবার ====================
if DEBUG:
    INSTALLED_APPS += ['debug_toolbar']
    MIDDLEWARE += ['debug_toolbar.middleware.DebugToolbarMiddleware']
    INTERNAL_IPS = ['127.0.0.1']
```

```python
# Skillion/project/middleware.py
import time
import logging
from django.db import connection

logger = logging.getLogger(__name__)

class AdminPerformanceMiddleware:
    """অ্যাডমিন পারফরম্যান্স মনিটর"""
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.slow_threshold = 1.0
    
    def __call__(self, request):
        if not request.path.startswith('/admin/'):
            return self.get_response(request)
        
        start = time.time()
        response = self.get_response(request)
        duration = time.time() - start
        
        # মেট্রিক্স লগ
        logger.info(
            f"Admin: {request.path} | {duration:.3f}s | "
            f"{len(connection.queries)} queries"
        )
        
        # স্লো কোয়েরি চেক
        for query in connection.queries:
            if float(query['time']) > self.slow_threshold:
                logger.warning(f"Slow query: {query['time']}s | {query['sql'][:200]}")
        
        return response
```

---

১২০.১৫ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: select_related এবং prefetch_related-এর মধ্যে পার্থক্য কী?
উত্তর: select_related JOIN ব্যবহার করে ForeignKey এবং OneToOneField-এর জন্য একক SQL কোয়েরি তৈরি করে। prefetch_related পৃথক SQL কোয়েরি চালিয়ে Python-এ ডেটা জয়েন করে, যা ManyToManyField এবং Reverse ForeignKey-এর জন্য উপযুক্ত। select_related দ্রুত কিন্তু শুধু forward relationships-এর জন্য, prefetch_related ধীর কিন্তু সব ধরনের সম্পর্কের জন্য কাজ করে।

🎯 2. প্রশ্ন: only() এবং defer() কী কাজ করে?
উত্তর: only() নির্দিষ্ট ফিল্ডগুলো ছাড়া বাকি সব ফিল্ড লোড করে না (ডেটা ট্রান্সফার কমায়)। defer() নির্দিষ্ট ফিল্ডগুলো বাদ দেয় (বাকি সব লোড করে)। এগুলো বড় টেক্সট ফিল্ড বা BLOB ফিল্ডের জন্য উপযোগী যেখানে সম্পূর্ণ ডেটা দরকার নেই।

🎯 3. প্রশ্ন: list_per_page এবং show_full_result_count কীভাবে পারফরম্যান্স প্রভাবিত করে?
উত্তর: list_per_page প্রতি পৃষ্ঠায় কতটি আইটেম দেখাবে তা নির্ধারণ করে। কম মানে কম ডেটা ট্রান্সফার (দ্রুত)। show_full_result_count=False দিলে মোট কাউন্ট কোয়েরি বাদ দেয়, যা বড় ডেটাবেসে অনেক দ্রুত হয় (কিন্তু পেজিনেশন সঠিকভাবে দেখায় না)।

🎯 4. প্রশ্ন: ডেটাবেস ইনডেক্স কেন গুরুত্বপূর্ণ?
উত্তর: ইনডেক্স ডেটাবেসকে দ্রুত ডেটা খুঁজতে সাহায্য করে। filter, search, order_by, এবং join অপারেশন দ্রুত করে। কিন্তু ইনডেক্স INSERT/UPDATE অপারেশন ধীর করে এবং অতিরিক্ত স্টোরেজ নেয়। তাই শুধু প্রয়োজনীয় ফিল্ডে ইনডেক্স তৈরি করা উচিত।

🎯 5. প্রশ্ন: অ্যাডমিনে ক্যাশিং কীভাবে ব্যবহার করবেন?
উত্তর:

· cache_page ডেকোরেটর দিয়ে সম্পূর্ণ ভিউ ক্যাশ
· টেমপ্লেট ফ্র্যাগমেন্ট ক্যাশ ({% cache %})
· Low-level ক্যাশ API (cache.set(), cache.get())
· Django Debug Toolbar দিয়ে ক্যাশ হিট/মিস চেক
· post_save/delete সিগন্যাল দিয়ে ক্যাশ ইনভ্যালিডেট

🎯 6. প্রশ্ন: bulk_update এবং update()-এর মধ্যে পার্থক্য কী?
উত্তর: update() সরাসরি SQL UPDATE চালায় (দ্রুত) কিন্তু model.save() ট্রিগার হয় না (সিগন্যাল কাজ করে না)। bulk_update() Python লেভেলে আপডেট করে (ধীর) কিন্তু model.save() ট্রিগার হয় (সিগন্যাল কাজ করে)। সাধারণত update() বেশি দ্রুত এবং bulk অপারেশনের জন্য উপযুক্ত।

🎯 7. প্রশ্ন: Django Debug Toolbar কীভাবে পারফরম্যান্স উন্নত করতে সাহায্য করে?
উত্তর: Debug Toolbar দেখায়:

· মোট কোয়েরি সংখ্যা এবং সময়
· প্রতিটি SQL কোয়েরি
· duplicate queries
· slow queries
· ক্যাশ হিট/মিস
· টেমপ্লেট রেন্ডার সময়
· মেমোরি ব্যবহার
  এগুলো চিহ্নিত করে অপটিমাইজ করা যায়।

🎯 8. প্রশ্ন: অ্যাডমিন পারফরম্যান্সের জন্য ৫টি best practice বলুন।
উত্তর: 
১. select_related এবং prefetch_related ব্যবহার করুন
২. list_per_page ২৫-৫০ এর মধ্যে রাখুন
৩. show_full_result_count=False দিন
৪. ফিল্টার এবং সার্চ ফিল্ডে db_index=True দিন
৫. ক্যাশিং ব্যবহার করুন (ভিউ, ফ্র্যাগমেন্ট, low-level)

🎯 9. প্রশ্ন: Skillion প্রজেক্টে আপনি কীভাবে পারফরম্যান্স অপটিমাইজ করবেন?
উত্তর:

· CourseAdmin-এ select_related এবং annotate ব্যবহার
· list_per_page ২০ করুন
· RelatedOnlyFieldListFilter ব্যবহার
· Redis ক্যাশ ব্যবহার
· bulk_update অ্যাকশন ব্যবহার
· ডেটাবেস ইনডেক্স তৈরি (status, created_at, teacher)
· Django Debug Toolbar দিয়ে মনিটর
· স্লো কোয়েরি লগিং

🎯 10. প্রশ্ন: অ্যাডমিনে N+1 সমস্যা কী এবং কীভাবে সমাধান করবেন?
উত্তর: N+1 সমস্যা হলো যখন একটি কোয়েরি চালিয়ে Nটি রেকর্ড আনা হয়, তারপর প্রতিটি রেকর্ডের জন্য আলাদা কোয়েরি চালানো হয় (মোট N+1 কোয়েরি)। সমাধান: select_related (ForeignKey-এর জন্য) এবং prefetch_related (ManyToMany-এর জন্য) ব্যবহার করা। Django Debug Toolbar দিয়ে N+1 সমস্যা চিহ্নিত করা যায়।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২০ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১২০ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১২১-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই