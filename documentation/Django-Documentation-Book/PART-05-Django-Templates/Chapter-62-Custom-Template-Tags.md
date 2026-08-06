অধ্যায় ৬২: Custom Template Tags

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Template Loaders সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Custom Template Tags (কাস্টম টেমপ্লেট ট্যাগ) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Custom Template Tags হলো Django-র সবচেয়ে শক্তিশালী ফিচারগুলোর একটি—এটি আপনাকে নিজের টেমপ্লেট ট্যাগ (Template Tag) তৈরি করার সুযোগ দেয়। এই অধ্যায়ে আমরা Custom Template Tags-এর প্রতিটি দিক, প্রতিটি টাইপ, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Custom Template Tag কী এবং কেন এটি দরকার
• Simple Tag
• Inclusion Tag
• Assignment Tag
• Custom Filter
• Template Tag Structure
• register Object
• @register.simple_tag
• @register.inclusion_tag
• @register.filter
• takes_context Parameter
• Custom Tag-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬২.১ Custom Template Tag কী?

৬২.১.১ Custom Template Tag-এর সংজ্ঞা

Custom Template Tag (কাস্টম টেমপ্লেট ট্যাগ) হলো Django-র একটি বৈশিষ্ট্য যা আপনাকে নিজের টেমপ্লেট ট্যাগ (Template Tag) তৈরি করতে দেয়। এটি Built-in Tags-এর মতো কাজ করে কিন্তু আপনার প্রয়োজনে কাস্টমাইজ করা যায়।

সহজ ভাষায়: Custom Template Tag হলো নিজের তৈরি ট্যাগ যা Template-এ ব্যবহার করা যায়—ঠিক Django-র Built-in Tags-এর মতো।

৬২.১.2 Custom Template Tag-এর সাদৃশ্য (Analogy)

Custom Template Tag বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি রান্নার বই লিখছেন। বইতে কিছু স্ট্যান্ডার্ড রেসিপি (Built-in Tags) আছে—যেমন: "ডিম ভাজি", "চা" ইত্যাদি। কিন্তু আপনি চান আপনার নিজের স্পেশাল রেসিপি (Custom Tag) যোগ করতে—যেমন: "আমার স্পেশাল মুরগি"।

Custom Template Tag ঠিক তেমনই—আপনি নিজের তৈরি ট্যাগ যোগ করতে পারেন।

৬২.১.3 Custom Template Tag-এর প্রকারভেদ

```
Custom Template Tags
│
├── Simple Tag
│   └── (সরাসরি HTML রিটার্ন করে)
│
├── Inclusion Tag
│   └── (Template রেন্ডার করে)
│
├── Assignment Tag
│   └── (Variable-এ মান অ্যাসাইন করে)
│
└── Custom Filter
    └── (Variable-এ Filter প্রয়োগ করে)
```

৬২.১.4 Custom Template Tag-এর ব্যবহার

ব্যবহার উদাহরণ
Current Time {% current_time "%Y-%m-%d" %}
User Greeting {% greeting %}
Sidebar {% show_sidebar %}
Total Posts {% total_posts as count %}

---

৬২.2 Template Tag Structure

৬২.২.১ Directory Structure

```
myapp/
├── templatetags/
│   ├── __init__.py
│   ├── custom_tags.py
│   └── blog_tags.py
├── models.py
└── views.py
```

৬২.২.2 Basic Structure

```python
# templatetags/custom_tags.py
from django import template

# Register object
register = template.Library()

# Simple Tag
@register.simple_tag
def current_time(format_string):
    import datetime
    return datetime.datetime.now().strftime(format_string)

# Inclusion Tag
@register.inclusion_tag('tags/sidebar.html')
def show_sidebar(categories):
    return {'categories': categories}

# Custom Filter
@register.filter
def multiply(value, arg):
    return value * arg
```

৬২.২.3 Register Object-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django import template
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template Module ইম্পোর্ট করার জন্য।

───────────
Word 1: template
━━━━━━━━━━━━━━━━━
অর্থ: Django Template Module
উদ্দেশ্য: Template-সম্পর্কিত Classes এবং Functions

───────────
Line: register = template.Library()
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Register Object তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
Template Tag Register তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Custom Tag কাজ করত না।

───────────
Word 1: register
━━━━━━━━━━━━━━━━
অর্থ: Register Object
উদ্দেশ্য: Custom Tags Register করার জন্য
Grammar: register = template.Library()

───────────
Line: @register.simple_tag
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Simple Tag Register করার জন্য।

───────────
Word 1: @register.simple_tag
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Simple Tag Decorator
উদ্দেশ্য: Function-কে Simple Tag হিসেবে Register করার জন্য

───────────
Line: def current_time(format_string):
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag Function তৈরি করার জন্য।

───────────
Line: return datetime.datetime.now().strftime(format_string)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag-এর Logic Implement করার জন্য।

───────────
Line: @register.inclusion_tag('tags/sidebar.html')
───────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Inclusion Tag Register করার জন্য।

───────────
Word 1: inclusion_tag
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Inclusion Tag Decorator
উদ্দেশ্য: Function-কে Inclusion Tag হিসেবে Register করার জন্য

───────────
Line: @register.filter
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Filter Register করার জন্য।

───────────
Word 1: filter
━━━━━━━━━━━━━━━
অর্থ: Filter Decorator
উদ্দেশ্য: Function-কে Filter হিসেবে Register করার জন্য

---

৬২.3 Simple Tag

৬২.৩.১ Simple Tag তৈরি করা

```python
# templatetags/custom_tags.py
from django import template
import datetime
from django.utils import timezone

register = template.Library()

@register.simple_tag
def current_time(format_string):
    """Current Time Tag"""
    return datetime.datetime.now().strftime(format_string)

@register.simple_tag
def greeting(user):
    """User Greeting Tag"""
    if user.is_authenticated:
        return f"Welcome back, {user.get_full_name()}!"
    return "Welcome, Guest!"

@register.simple_tag
def total_posts():
    """Total Posts Count Tag"""
    from myapp.models import Post
    return Post.objects.count()

@register.simple_tag
def multiply(a, b):
    """Multiply Two Numbers"""
    return a * b

@register.simple_tag
def get_user_name(user):
    """Get User Display Name"""
    if user.is_authenticated:
        return user.get_full_name() or user.username
    return 'Guest'
```

৬২.৩.2 Simple Tag ব্যবহার

```html
<!-- Template -->
{% load custom_tags %}

<p>Current Time: {% current_time "%Y-%m-%d %H:%M:%S" %}</p>
<p>{% greeting user %}</p>
<p>Total Posts: {% total_posts %}</p>
<p>5 × 3 = {% multiply 5 3 %}</p>
<p>Welcome, {% get_user_name user %}</p>
```

৬২.৩.3 Simple Tag with takes_context

```python
# templatetags/custom_tags.py
@register.simple_tag(takes_context=True)
def get_user_info(context):
    """Get User Info from Context"""
    request = context.get('request')
    if request and request.user.is_authenticated:
        user = request.user
        return {
            'name': user.get_full_name() or user.username,
            'email': user.email,
            'role': user.role,
        }
    return {'name': 'Guest', 'email': '', 'role': ''}

# Template
{% load custom_tags %}
{% get_user_info as user_info %}
<p>Name: {{ user_info.name }}</p>
<p>Email: {{ user_info.email }}</p>
<p>Role: {{ user_info.role }}</p>
```

৬২.৩.4 Simple Tag-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: @register.simple_tag
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Function-কে Simple Tag হিসেবে Register করার জন্য।

───────────
Word 1: simple_tag
━━━━━━━━━━━━━━━━━━
অর্থ: Simple Tag Decorator
উদ্দেশ্য: Simple Tag তৈরি করার জন্য

───────────
Line: def current_time(format_string):
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag Function তৈরি করার জন্য।

───────────
Word 1: format_string
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Argument
উদ্দেশ্য: Tag-এ Argument পাঠানোর জন্য

───────────
Line: return datetime.datetime.now().strftime(format_string)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag-এর Logic Implement করার জন্য।

───────────
Line: @register.simple_tag(takes_context=True)
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context সহ Simple Tag তৈরি করার জন্য।

───────────
Word 1: takes_context=True
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Access
উদ্দেশ্য: Tag-এ Context অ্যাক্সেস করার জন্য

───────────
Line: def get_user_info(context):
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context সহ Tag Function তৈরি করার জন্য।

───────────
Word 1: context
━━━━━━━━━━━━━━━━
অর্থ: Template Context
উদ্দেশ্য: বর্তমান Template Context অ্যাক্সেস করার জন্য

---

৬২.4 Inclusion Tag

৬২.৪.১ Inclusion Tag তৈরি করা

```python
# templatetags/custom_tags.py
from django import template
from myapp.models import Category, Post

register = template.Library()

@register.inclusion_tag('tags/sidebar.html')
def show_sidebar():
    """Sidebar Inclusion Tag"""
    categories = Category.objects.all()
    recent_posts = Post.objects.filter(is_published=True)[:5]
    return {
        'categories': categories,
        'recent_posts': recent_posts,
    }

@register.inclusion_tag('tags/category_list.html')
def show_categories(active_category=None):
    """Category List Inclusion Tag"""
    categories = Category.objects.all()
    return {
        'categories': categories,
        'active_category': active_category,
    }

@register.inclusion_tag('tags/pagination.html', takes_context=True)
def show_pagination(context):
    """Pagination Inclusion Tag with Context"""
    return {
        'page_obj': context.get('page_obj'),
        'paginator': context.get('paginator'),
        'request': context.get('request'),
    }
```

৬২.৪.2 Inclusion Tag Templates

```html
<!-- tags/sidebar.html -->
<aside class="sidebar">
    <div class="widget">
        <h3>Categories</h3>
        <ul>
            {% for category in categories %}
                <li><a href="{% url 'blog:category' category.slug %}">{{ category.name }}</a></li>
            {% endfor %}
        </ul>
    </div>
    <div class="widget">
        <h3>Recent Posts</h3>
        <ul>
            {% for post in recent_posts %}
                <li><a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a></li>
            {% endfor %}
        </ul>
    </div>
</aside>
```

```html
<!-- tags/category_list.html -->
<div class="category-list">
    <h3>Categories</h3>
    <ul>
        {% for category in categories %}
            <li>
                <a href="{% url 'blog:category' category.slug %}" 
                   class="{% if category.slug == active_category.slug %}active{% endif %}">
                    {{ category.name }}
                </a>
            </li>
        {% endfor %}
    </ul>
</div>
```

```html
<!-- tags/pagination.html -->
{% if is_paginated %}
<nav class="pagination">
    <ul>
        {% if page_obj.has_previous %}
            <li><a href="?page=1">&laquo; First</a></li>
            <li><a href="?page={{ page_obj.previous_page_number }}">Previous</a></li>
        {% endif %}
        
        <li class="current">
            Page {{ page_obj.number }} of {{ paginator.num_pages }}
        </li>
        
        {% if page_obj.has_next %}
            <li><a href="?page={{ page_obj.next_page_number }}">Next</a></li>
            <li><a href="?page={{ paginator.num_pages }}">Last &raquo;</a></li>
        {% endif %}
    </ul>
</nav>
{% endif %}
```

৬২.৪.3 Inclusion Tag ব্যবহার

```html
<!-- Template -->
{% load custom_tags %}

<!-- Basic Inclusion Tag -->
{% show_sidebar %}

<!-- Category List -->
{% show_categories %}

<!-- Category List with Active Category -->
{% show_categories active_category=category %}

<!-- Pagination -->
{% show_pagination %}
```

৬২.৪.4 Inclusion Tag-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: @register.inclusion_tag('tags/sidebar.html')
───────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Inclusion Tag Register করার জন্য।

───────────
Word 1: inclusion_tag
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Inclusion Tag Decorator
উদ্দেশ্য: Inclusion Tag তৈরি করার জন্য

───────────
Word 2: 'tags/sidebar.html'
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template Name
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে

───────────
Line: def show_sidebar():
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag Function তৈরি করার জন্য।

───────────
Line: return {'categories': categories, 'recent_posts': recent_posts}
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context রিটার্ন করার জন্য যা Template-এ পাঠানো হবে।

───────────
Line: @register.inclusion_tag('tags/pagination.html', takes_context=True)
─────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context সহ Inclusion Tag তৈরি করার জন্য।

───────────
Line: def show_pagination(context):
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context সহ Tag Function তৈরি করার জন্য।

───────────
Line: return {'page_obj': context.get('page_obj')}
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context থেকে Data নিয়ে Template-এ পাঠানোর জন্য।

---

৬২.5 Assignment Tag

৬২.৫.১ Assignment Tag তৈরি করা

```python
# templatetags/custom_tags.py
from django import template
from myapp.models import Post, Category

register = template.Library()

@register.simple_tag
def get_total_posts():
    return Post.objects.count()

@register.simple_tag
def get_posts_by_category(category_slug):
    return Post.objects.filter(category__slug=category_slug).count()

@register.simple_tag
def get_user_posts(user):
    if user.is_authenticated:
        return Post.objects.filter(author=user).count()
    return 0

@register.simple_tag
def get_latest_posts(limit=5):
    return Post.objects.filter(is_published=True).order_by('-created_at')[:limit]
```

৬২.৫.2 Assignment Tag ব্যবহার

```html
<!-- Template -->
{% load custom_tags %}

<!-- Assign to variable -->
{% get_total_posts as total_posts %}
<p>Total Posts: {{ total_posts }}</p>

{% get_posts_by_category "python" as python_posts %}
<p>Python Posts: {{ python_posts }}</p>

{% get_user_posts user as user_posts %}
<p>Your Posts: {{ user_posts }}</p>

{% get_latest_posts 3 as latest_posts %}
<ul>
    {% for post in latest_posts %}
        <li>{{ post.title }}</li>
    {% endfor %}
</ul>

<!-- Without variable -->
<p>Total Posts: {% get_total_posts %}</p>
```

৬২.৫.3 Assignment Tag-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: @register.simple_tag
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Assignment Tag তৈরি করার জন্য (Simple Tag ব্যবহার করে)।

───────────
Line: def get_total_posts():
───────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag Function তৈরি করার জন্য।

───────────
Line: return Post.objects.count()
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag-এর Logic Implement করার জন্য।

───────────
Line: {% get_total_posts as total_posts %}
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag-এর মান Variable-এ অ্যাসাইন করার জন্য।

───────────
Word 1: as
━━━━━━━━━━━━━━━
অর্থ: Assignment Keyword
উদ্দেশ্য: Tag-এর মান Variable-এ অ্যাসাইন করার জন্য

───────────
Word 2: total_posts
━━━━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: Tag-এর মান সংরক্ষণের জন্য

---

৬২.6 Custom Filter

৬২.৬.১ Custom Filter তৈরি করা

```python
# templatetags/custom_filters.py
from django import template
import re

register = template.Library()

@register.filter
def multiply(value, arg):
    """Multiply value by arg."""
    try:
        return float(value) * float(arg)
    except (ValueError, TypeError):
        return value

@register.filter
def is_even(value):
    """Check if value is even."""
    try:
        return value % 2 == 0
    except (ValueError, TypeError):
        return False

@register.filter
def format_currency(value):
    """Format currency."""
    try:
        return f"${float(value):,.2f}"
    except (ValueError, TypeError):
        return value

@register.filter
def excerpt(value, length=100):
    """Create excerpt from text."""
    if not value:
        return ""
    if len(value) <= length:
        return value
    return value[:length].rsplit(' ', 1)[0] + '...'

@register.filter
def stars(value):
    """Convert rating to stars."""
    try:
        rating = float(value)
        full = int(rating)
        half = rating - full >= 0.5
        empty = 5 - full - (1 if half else 0)
        return '★' * full + ('½' if half else '') + '☆' * empty
    except (ValueError, TypeError):
        return '☆☆☆☆☆'

@register.filter(name='custom_upper')
def custom_upper(value):
    """Custom upper filter."""
    return value.upper()

@register.filter
def split(value, arg):
    """Split string by argument."""
    return value.split(arg)

@register.filter
def join_with(value, arg):
    """Join list with argument."""
    return arg.join(value)
```

৬২.৬.2 Custom Filter ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<p>Price: {{ price|format_currency }}</p>
<p>Excerpt: {{ text|excerpt:50 }}</p>
<p>Rating: {{ rating|stars }}</p>
<p>5 × 3 = {{ 5|multiply:3 }}</p>
<p>4 is even: {{ 4|is_even }}</p>
<p>{{ text|custom_upper }}</p>
<p>{{ "hello world"|split:" " }}</p>
<p>{{ list|join_with:", " }}</p>
```

৬২.৬.3 Custom Filter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: @register.filter
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Function-কে Filter হিসেবে Register করার জন্য।

───────────
Word 1: filter
━━━━━━━━━━━━━━━
অর্থ: Filter Decorator
উদ্দেশ্য: Custom Filter তৈরি করার জন্য

───────────
Line: def multiply(value, arg):
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Function তৈরি করার জন্য।

───────────
Word 1: value
━━━━━━━━━━━━━━━
অর্থ: Filter Input
উদ্দেশ্য: Variable-এর মান

───────────
Word 2: arg
━━━━━━━━━━━━━
অর্থ: Filter Argument
উদ্দেশ্য: Filter-এ Argument

───────────
Line: return float(value) * float(arg)
──────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Logic Implement করার জন্য।

───────────
Line: @register.filter(name='custom_upper')
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom নাম সহ Filter Register করার জন্য।

───────────
Word 1: name='custom_upper'
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Custom Name
উদ্দেশ্য: Filter-এর নাম কাস্টমাইজ করার জন্য

---

৬২.7 Custom Tag-এর ব্যবহারিক উদাহরণ

৬২.৭.১ Complete Blog Tags

```python
# templatetags/blog_tags.py
from django import template
from django.db.models import Count
from myapp.models import Post, Category, Tag, Comment

register = template.Library()

# Simple Tags
@register.simple_tag
def get_total_posts():
    return Post.objects.filter(is_published=True).count()

@register.simple_tag
def get_total_comments():
    return Comment.objects.filter(is_approved=True).count()

@register.simple_tag
def get_recent_posts(limit=5):
    return Post.objects.filter(is_published=True).order_by('-created_at')[:limit]

# Inclusion Tags
@register.inclusion_tag('blog/tags/sidebar.html')
def show_blog_sidebar():
    categories = Category.objects.annotate(post_count=Count('posts'))
    tags = Tag.objects.annotate(post_count=Count('posts'))
    recent_posts = Post.objects.filter(is_published=True).order_by('-created_at')[:5]
    return {
        'categories': categories,
        'tags': tags,
        'recent_posts': recent_posts,
    }

@register.inclusion_tag('blog/tags/related_posts.html')
def show_related_posts(post, limit=5):
    related = Post.objects.filter(
        category=post.category,
        is_published=True
    ).exclude(id=post.id)[:limit]
    return {'related_posts': related}

@register.inclusion_tag('blog/tags/comments.html')
def show_comments(post):
    comments = post.comments.filter(is_approved=True)
    return {'comments': comments, 'comment_count': comments.count()}

# Custom Filters
@register.filter
def get_comment_count(post):
    return post.comments.filter(is_approved=True).count()

@register.filter
def get_reading_time(text):
    words = len(text.split())
    minutes = words // 200
    return max(1, minutes)

@register.filter
def get_post_count(category):
    return category.posts.filter(is_published=True).count()
```

৬২.৭.2 Blog Tags Templates

```html
<!-- blog/tags/sidebar.html -->
<div class="blog-sidebar">
    <div class="widget">
        <h3>Categories</h3>
        <ul>
            {% for category in categories %}
                <li>
                    <a href="{% url 'blog:category' category.slug %}">
                        {{ category.name }}
                        <span class="count">({{ category.post_count }})</span>
                    </a>
                </li>
            {% endfor %}
        </ul>
    </div>
    
    <div class="widget">
        <h3>Tags</h3>
        <div class="tag-cloud">
            {% for tag in tags %}
                <a href="{% url 'blog:tag' tag.slug %}" class="tag">
                    {{ tag.name }}
                    <span class="count">({{ tag.post_count }})</span>
                </a>
            {% endfor %}
        </div>
    </div>
    
    <div class="widget">
        <h3>Recent Posts</h3>
        <ul>
            {% for post in recent_posts %}
                <li>
                    <a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a>
                    <span class="date">{{ post.created_at|date:"M d" }}</span>
                </li>
            {% endfor %}
        </ul>
    </div>
</div>
```

```html
<!-- blog/tags/related_posts.html -->
{% if related_posts %}
<div class="related-posts">
    <h3>Related Posts</h3>
    <ul>
        {% for post in related_posts %}
            <li>
                <a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a>
                <span class="date">{{ post.created_at|date:"M d, Y" }}</span>
            </li>
        {% endfor %}
    </ul>
</div>
{% endif %}
```

```html
<!-- blog/tags/comments.html -->
<div class="comments-section">
    <h3>Comments ({{ comment_count }})</h3>
    {% for comment in comments %}
        <div class="comment">
            <div class="comment-meta">
                <span class="author">{{ comment.author.get_full_name|default:comment.author.username }}</span>
                <span class="date">{{ comment.created_at|date:"F d, Y" }}</span>
            </div>
            <div class="comment-content">
                {{ comment.content|linebreaks|urlize|safe }}
            </div>
        </div>
    {% empty %}
        <p>No comments yet.</p>
    {% endfor %}
</div>
```

৬২.৭.3 Blog Tags ব্যবহার

```html
<!-- blog/detail.html -->
{% extends 'base.html' %}
{% load blog_tags %}

{% block content %}
    <article class="post-detail">
        <h1>{{ post.title }}</h1>
        
        <div class="post-meta">
            <span class="author">By {{ post.author.get_full_name }}</span>
            <span class="date">{{ post.created_at|date:"F d, Y" }}</span>
            <span class="reading-time">{{ post.content|get_reading_time }} min read</span>
            <span class="comments">{{ post|get_comment_count }} comments</span>
        </div>
        
        <div class="post-content">
            {{ post.content|safe }}
        </div>
        
        <div class="post-footer">
            <div class="tags">
                {% for tag in post.tags.all %}
                    <a href="{% url 'blog:tag' tag.slug %}" class="tag">#{{ tag.name }}</a>
                {% endfor %}
            </div>
        </div>
        
        {% show_related_posts post %}
        
        {% show_comments post %}
    </article>
    
    {% show_blog_sidebar %}
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· Custom Template Tag নিজের তৈরি Template Tag
· Simple Tag সরাসরি HTML রিটার্ন করে
· Inclusion Tag Template রেন্ডার করে
· Assignment Tag Variable-এ মান অ্যাসাইন করে
· Custom Filter Variable-এ Filter প্রয়োগ করে
· register Object Tag Register করার জন্য
· takes_context Context অ্যাক্সেস করার জন্য

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
__init__.py ভুলে যাওয়া templatetags/ ফোল্ডারে প্রয়োজন
register ভুলে যাওয়া register = template.Library()
{% load %} ভুলে যাওয়া Template-এ Load করতে হবে
takes_context ভুলে যাওয়া Context দরকার হলে True দিন

---

💡 পেশাদার টিপস (Professional Tips)

১. takes_context=True ব্যবহার করুন: Context Access দরকার হলে।

```python
@register.simple_tag(takes_context=True)
def get_user_info(context):
    return context['request'].user
```

২. Assignment Tag ব্যবহার করুন: Variable-এ মান রাখতে।

```html
{% get_total_posts as total_posts %}
```

৩. Inclusion Tag ব্যবহার করুন: Complex HTML-এর জন্য।

```python
@register.inclusion_tag('tags/sidebar.html')
def show_sidebar():
    return {'categories': categories}
```

---

🏋️ ব্যায়াম (Exercises)

১. Simple Tag তৈরি করুন যা Current Time দেখায়।

২. Inclusion Tag তৈরি করুন যা Sidebar দেখায়।

৩. Assignment Tag তৈরি করুন যা Total Posts Count করে।

৪. Custom Filter তৈরি করুন যা Text-কে Upper করে।

৫. takes_context=True ব্যবহার করে User Info দেখান।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Complete Blog Tags

```python
# templatetags/blog_tags.py
from django import template
from django.db.models import Count
from myapp.models import Post, Category, Tag, Comment

register = template.Library()

# Simple Tags
@register.simple_tag
def get_total_posts():
    return Post.objects.filter(is_published=True).count()

@register.simple_tag
def get_recent_posts(limit=5):
    return Post.objects.filter(is_published=True).order_by('-created_at')[:limit]

# Inclusion Tags
@register.inclusion_tag('tags/sidebar.html')
def show_sidebar():
    categories = Category.objects.annotate(post_count=Count('posts'))
    tags = Tag.objects.annotate(post_count=Count('posts'))
    recent_posts = Post.objects.filter(is_published=True).order_by('-created_at')[:5]
    return {
        'categories': categories,
        'tags': tags,
        'recent_posts': recent_posts,
    }

@register.inclusion_tag('tags/related_posts.html')
def show_related_posts(post, limit=5):
    related = Post.objects.filter(
        category=post.category,
        is_published=True
    ).exclude(id=post.id)[:limit]
    return {'related_posts': related}

# Custom Filters
@register.filter
def get_comment_count(post):
    return post.comments.filter(is_approved=True).count()

@register.filter
def get_reading_time(text):
    words = len(text.split())
    minutes = words // 200
    return max(1, minutes)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Custom Template Tags:

```python
# templatetags/skillion_tags.py
from django import template
from django.db.models import Count
from courses.models import Course, Category, Enrollment

register = template.Library()

@register.simple_tag
def get_total_courses():
    return Course.objects.filter(is_active=True).count()

@register.simple_tag
def get_total_students():
    return Enrollment.objects.values('student').distinct().count()

@register.inclusion_tag('tags/course_card.html')
def show_course_card(course):
    return {'course': course}

@register.inclusion_tag('tags/course_list.html')
def show_course_list(courses):
    return {'courses': courses}

@register.simple_tag(takes_context=True)
def get_user_enrollments(context):
    user = context['request'].user
    if user.is_authenticated:
        return Enrollment.objects.filter(student=user.student)
    return []

@register.filter
def get_progress(enrollment):
    total = enrollment.course.lessons.count()
    completed = enrollment.completed_lessons.count()
    if total == 0:
        return 0
    return int((completed / total) * 100)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Custom Template Tag কী?

উত্তর: Custom Template Tag হলো নিজের তৈরি Template Tag যা Django-র Built-in Tags-এর মতো কাজ করে।

---

প্রশ্ন ২: Simple Tag এবং Inclusion Tag-এর মধ্যে পার্থক্য কী?

উত্তর: Simple Tag সরাসরি HTML রিটার্ন করে, Inclusion Tag Template রেন্ডার করে।

---

প্রশ্ন ৩: Assignment Tag কী?

উত্তর: Assignment Tag Tag-এর মান Variable-এ অ্যাসাইন করে। as Keyword ব্যবহার করে।

---

প্রশ্ন ৪: Custom Filter কী?

উত্তর: Custom Filter Variable-এ Filter প্রয়োগ করে। @register.filter ব্যবহার করে।

---

প্রশ্ন ৫: takes_context কী?

উত্তর: takes_context=True Tag-এ Context অ্যাক্সেস করার সুযোগ দেয়।

---

প্রশ্ন ৬: Register Object কী?

উত্তর: Register Object Custom Tags Register করার জন্য। register = template.Library() দিয়ে তৈরি করা হয়।

---

প্রশ্ন ৭: Custom Tag কোথায় রাখতে হয়?

উত্তর: App-এর templatetags/ ফোল্ডারে। __init__.py ফাইল থাকতে হবে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬২ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 62 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই