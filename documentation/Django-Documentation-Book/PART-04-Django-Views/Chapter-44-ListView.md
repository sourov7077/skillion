অধ্যায় ৪৪: ListView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে RedirectView সম্পর্কে বিস্তারিত জানলাম। এখন আমরা ListView সম্পর্কে বিস্তারিত জানবো। ListView হলো Django-র সবচেয়ে গুরুত্বপূর্ণ এবং বহুল ব্যবহৃত Class-Based View। এটি একটি Model থেকে অবজেক্টের লিস্ট (List) দেখায়, Pagination সাপোর্ট করে, এবং অত্যন্ত কাস্টমাইজযোগ্য। এই অধ্যায়ে আমরা ListView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• ListView কী এবং কেন এটি দরকার
• ListView-এর মৌলিক কাঠামো
• model Attribute
• template_name Attribute
• context_object_name Attribute
• queryset Attribute
• ordering Attribute
• paginate_by Attribute
• get_queryset() Method
• get_context_data() Method
• get_paginator() Method
• ListView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪৪.১ ListView কী?

৪৪.১.১ ListView-এর সংজ্ঞা

ListView হলো Django-র একটি Class-Based View যা একটি Model থেকে অবজেক্টের লিস্ট (List) রেন্ডার করে। এটি django.views.generic.ListView ক্লাস থেকে Inheritance নেয় এবং Pagination, Filtering, Ordering সহ অনেক ফিচার সাপোর্ট করে।

সহজ ভাষায়: ListView হলো একটি তালিকা প্রদর্শক (List Display) যা ডেটাবেস থেকে ডেটা এনে একটি তালিকা আকারে দেখায়।

৪৪.১.2 ListView-এর সাদৃশ্য (Analogy)

ListView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বইয়ের দোকান চালান। দোকানে শত শত বই আছে। আপনি চান গ্রাহকরা সব বই দেখতে পান। আপনি একটি তালিকা (List) তৈরি করেন যাতে সব বইয়ের নাম, লেখক, এবং দাম থাকে।

ListView ঠিক তেমনই—এটি ডেটাবেস থেকে ডেটা নিয়ে একটি তালিকা তৈরি করে এবং ব্যবহারকারীকে দেখায়।

৪৪.১.3 ListView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Model-based Model থেকে ডেটা আনে
Pagination বড় লিস্ট পেজে ভাগ করে
Filtering get_queryset() দিয়ে ফিল্টার করা যায়
Ordering সর্ট করা যায়
Context Template-এ ডেটা পাঠায়
কাস্টমাইজযোগ্য অনেক Method Override করা যায়

৪৪.১.4 ListView-এর ব্যবহার

ব্যবহার উদাহরণ
Blog Posts সব পোস্টের তালিকা
Products সব প্রোডাক্টের তালিকা
Users সব ব্যবহারকারীর তালিকা
Courses সব কোর্সের তালিকা
Orders সব অর্ডারের তালিকা

---

৪৪.2 ListView-এর মৌলিক কাঠামো

৪৪.২.১ একটি সাধারণ ListView

```python
# views.py
from django.views.generic import ListView
from .models import Post

class PostListView(ListView):
    """
    Blog Post List View.
    """
    model = Post
    template_name = 'blog/post_list.html'
    context_object_name = 'posts'
    ordering = ['-created_at']
    paginate_by = 10

# urls.py
from django.urls import path
from .views import PostListView

urlpatterns = [
    path('blog/', PostListView.as_view(), name='post_list'),
]
```

৪৪.২.2 ListView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import ListView
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ListView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে ListView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ListView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
ListView ক্লাস django.views.generic.list.ListView-এ সংজ্ঞায়িত। এটি django.views.generic.list.MultipleObjectMixin এবং django.views.generic.base.TemplateResponseMixin থেকে Inheritance নেয়।

Class Hierarchy:

```
ListView
├── MultipleObjectMixin
│   ├── get_queryset()
│   ├── get_context_object_name()
│   ├── get_paginator()
│   └── paginate_queryset()
├── TemplateResponseMixin
│   └── render_to_response()
└── View
    └── dispatch()
```

───────────
Word 1: from
━━━━━━━━━━━━━━━
অর্থ: থেকে
উদ্দেশ্য: মডিউল থেকে ইম্পোর্ট করার জন্য

───────────
Word 2: django.views.generic
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Generic Views
উদ্দেশ্য: Generic CBVs ধারণ করে

───────────
Word 3: import ListView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: ListView ক্লাস
উদ্দেশ্য: Object List রেন্ডার করার জন্য

───────────
Lines 3-6: class PostListView(ListView):
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View তৈরি করার জন্য যা Post-এর লিস্ট দেখাবে।

⚙️ এই লাইন কী করে (What this line does):
PostListView নামে একটি Class তৈরি করে যা ListView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: PostListView
━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে ListView

───────────
Word 3: (ListView)
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: ListView থেকে Inheritance নেওয়ার জন্য

───────────
Lines 4-5: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Class-এর ডকুমেন্টেশন।

───────────
Line 6: model = Post
───────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Model ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
model Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ListView জানত না কোন Model থেকে ডেটা আনতে হবে।

🧠 Internal Django Behaviour:
model Attribute MultipleObjectMixin-এ সংজ্ঞায়িত। get_queryset() Method এই Attribute ব্যবহার করে Default Queryset তৈরি করে।

───────────
Word 1: model
━━━━━━━━━━━━━━━
অর্থ: Model
উদ্দেশ্য: কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
Type: Model Class (যেমন: Post, Product)

───────────
Line 7: template_name = 'blog/post_list.html'
───────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
template_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ListView Default Template ব্যবহার করত: app_name/model_list.html

───────────
Word 1: template_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template-এর নাম
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Default: <app_name>/<model_name>_list.html

───────────
Line 8: context_object_name = 'posts'
─────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ Object List-এর নাম নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
context_object_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template-এ object_list নামে ডেটা পাওয়া যেত।

🧠 Internal Django Behaviour:
context_object_name Attribute MultipleObjectMixin-এ সংজ্ঞায়িত। get_context_object_name() Method এই Attribute ব্যবহার করে Context Variable Name তৈরি করে।

───────────
Word 1: context_object_name
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Variable Name
উদ্দেশ্য: Template-এ Variable-এর নাম নির্ধারণ করে
Type: স্ট্রিং (String)
Default: object_list

───────────
Line 9: ordering = ['-created_at']
─────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Object-এর Ordering নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
ordering Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Model-এর Default Ordering ব্যবহার করত।

───────────
Word 1: ordering
━━━━━━━━━━━━━━━━━
অর্থ: Ordering
উদ্দেশ্য: Object-এর ক্রম নির্ধারণ করে
Type: লিস্ট (List)
Example: ['-created_at'] (নতুন থেকে পুরোনো), ['title'] (Title অনুযায়ী)

───────────
Line 10: paginate_by = 10
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Pagination সেট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
paginate_by Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Pagination হতো না (সব ডেটা এক পেজে দেখাত)।

🧠 Internal Django Behaviour:
paginate_by Attribute MultipleObjectMixin-এ সংজ্ঞায়িত। paginate_queryset() Method এই Attribute ব্যবহার করে Pagination তৈরি করে।

───────────
Word 1: paginate_by
━━━━━━━━━━━━━━━━━━━
অর্থ: প্রতি পেজে আইটেম সংখ্যা
উদ্দেশ্য: Pagination তৈরি করার জন্য
Type: Integer (int)
Example: 10, 20, 50

───────────
Lines 15-16: path('blog/', PostListView.as_view(), name='post_list')
────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: 'blog/'
━━━━━━━━━━━━━━━━
অর্থ: URL Route
উদ্দেশ্য: কোন URL-এ View কল হবে তা নির্ধারণ করে

───────────
Word 3: PostListView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 4: name='post_list'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL-এর নাম
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

---

৪৪.3 ListView-এর গুরুত্বপূর্ণ Attributes

৪৪.৩.১ model Attribute

```python
class ProductListView(ListView):
    model = Product  # Product Model ব্যবহার করে
    template_name = 'products/list.html'
    context_object_name = 'products'
```

৪৪.৩.২ queryset Attribute

```python
class ActiveProductListView(ListView):
    """
    শুধু Active Product দেখায়।
    """
    queryset = Product.objects.filter(is_active=True)
    template_name = 'products/list.html'
    context_object_name = 'products'
```

৪৪.৩.৩ template_name Attribute

```python
class PostListView(ListView):
    model = Post
    template_name = 'blog/post_list.html'  # Custom Template
    context_object_name = 'posts'
```

৪৪.৩.৪ context_object_name Attribute

```python
class CourseListView(ListView):
    model = Course
    context_object_name = 'courses'  # Template-এ {{ courses }}
    template_name = 'courses/list.html'
```

৪৪.৩.৫ paginate_by Attribute

```python
class OrderListView(ListView):
    model = Order
    paginate_by = 20  # প্রতি পেজে ২০টি অর্ডার
    template_name = 'orders/list.html'
    context_object_name = 'orders'
```

৪৪.৩.6 ordering Attribute

```python
class ProductListView(ListView):
    model = Product
    ordering = ['-price']  # দাম অনুযায়ী উল্টো
    template_name = 'products/list.html'
    context_object_name = 'products'
```

---

৪৪.4 get_queryset() Method

৪৪.৪.১ Queryset কাস্টমাইজ করা

```python
class CustomPostListView(ListView):
    """
    Custom Queryset with Filtering.
    """
    model = Post
    template_name = 'blog/post_list.html'
    context_object_name = 'posts'
    paginate_by = 10
    
    def get_queryset(self):
        """
        Queryset কাস্টমাইজ করে।
        """
        # Parent Queryset
        queryset = super().get_queryset()
        
        # শুধু প্রকাশিত পোস্ট
        queryset = queryset.filter(is_published=True)
        
        # Query Parameter থেকে ফিল্টার
        category = self.request.GET.get('category')
        if category:
            queryset = queryset.filter(category__slug=category)
        
        # Search Query
        search = self.request.GET.get('search')
        if search:
            queryset = queryset.filter(title__icontains=search)
        
        # Ordering
        sort = self.request.GET.get('sort', '-created_at')
        if sort:
            queryset = queryset.order_by(sort)
        
        return queryset
```

৪৪.৪.2 get_queryset()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def get_queryset(self):
────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Queryset কাস্টমাইজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Filter, Ordering, Search প্রয়োগ করে Queryset তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Model-এর সব Object দেখাত (filter ছাড়া)।

🧠 Internal Django Behaviour:

1. get_queryset() Method MultipleObjectMixin থেকে আসে
2. এটি self.queryset অথবা self.model.objects.all() ব্যবহার করে
3. Override করে Filter, Ordering, Search প্রয়োগ করা যায়

───────────
Word 1: get_queryset
━━━━━━━━━━━━━━━━━━━
অর্থ: Queryset পাওয়া
উদ্দেশ্য: Queryset তৈরি ও কাস্টমাইজ করার জন্য
Returns: QuerySet

───────────
Line: queryset = super().get_queryset()
───────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Queryset পেতে।

⚙️ এই লাইন কী করে (What this line does):
Model-এর Default Queryset পায়।

───────────
Line: queryset = queryset.filter(is_published=True)
───────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
শুধু প্রকাশিত পোস্ট দেখানোর জন্য।

───────────
Line: category = self.request.GET.get('category')
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL থেকে Category প্যারামিটার নেওয়ার জন্য।

───────────
Line: if category: queryset = queryset.filter(category__slug=category)
────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Category অনুযায়ী ফিল্টার করার জন্য。

───────────
Line: return queryset
──────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Queryset রিটার্ন করার জন্য।

---

৪৪.5 get_context_data() Method

৪৪.৫.১ Context-এ অতিরিক্ত ডেটা যোগ করা

```python
class EnhancedPostListView(ListView):
    """
    Enhanced ListView with extra context.
    """
    model = Post
    template_name = 'blog/post_list.html'
    context_object_name = 'posts'
    paginate_by = 10
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        # Parent Context
        context = super().get_context_data(**kwargs)
        
        # Title
        context['title'] = 'Blog Posts'
        
        # Categories
        context['categories'] = Category.objects.all()
        
        # Tags
        context['tags'] = Tag.objects.all()
        
        # Featured Posts
        context['featured_posts'] = Post.objects.filter(is_featured=True)[:5]
        
        # Total Count
        context['total_posts'] = self.get_queryset().count()
        
        # Current Category
        category_slug = self.request.GET.get('category')
        if category_slug:
            context['current_category'] = get_object_or_404(Category, slug=category_slug)
        
        # Query Parameters (for template)
        context['query_params'] = self.request.GET.dict()
        
        return context
```

৪৪.৫.2 get_context_data()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def get_context_data(self, kwargs):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ পাঠানোর জন্য Context তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Context Dictionary তৈরি করে যা Template-এ Variable হিসেবে পাওয়া যায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
শুধু Parent Class-এর Context (object_list, paginator) পাওয়া যেত।

───────────
Word 1: get_context_data
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Data তৈরি করা
উদ্দেশ্য: Template-এ পাঠানোর জন্য Context তৈরি করার জন্য

───────────
Line: context = super().get_context_data(kwargs)**
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Context পেতে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Pagination context (page_obj, paginator) হারিয়ে যেত।

───────────
Line: context['title'] = 'Blog Posts'
─────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Title যোগ করার জন্য।

───────────
Line: context['categories'] = Category.objects.all()
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Category List যোগ করার জন্য (Filter-এর জন্য)।

───────────
Line: context['total_posts'] = self.get_queryset().count()
─────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
মোট Post সংখ্যা যোগ করার জন্য।

───────────
Line: return context
──────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context রিটার্ন করার জন্য।

---

৪৪.6 Pagination

৪৪.৬.১ Pagination Template

```html
<!-- blog/post_list.html -->
{% extends 'base.html' %}

{% block content %}
<h1>{{ title }}</h1>

<!-- Categories Filter -->
<div class="categories">
    {% for category in categories %}
        <a href="?category={{ category.slug }}">{{ category.name }}</a>
    {% endfor %}
</div>

<!-- Posts List -->
{% for post in posts %}
    <div class="post">
        <h2><a href="{% url 'post_detail' post.slug %}">{{ post.title }}</a></h2>
        <p>{{ post.created_at|date }}</p>
        <p>{{ post.excerpt }}</p>
    </div>
{% empty %}
    <p>No posts found.</p>
{% endfor %}

<!-- Pagination -->
{% if is_paginated %}
<div class="pagination">
    <span class="step-links">
        {% if page_obj.has_previous %}
            <a href="?page=1">&laquo; first</a>
            <a href="?page={{ page_obj.previous_page_number }}">previous</a>
        {% endif %}

        <span class="current">
            Page {{ page_obj.number }} of {{ page_obj.paginator.num_pages }}.
        </span>

        {% if page_obj.has_next %}
            <a href="?page={{ page_obj.next_page_number }}">next</a>
            <a href="?page={{ page_obj.paginator.num_pages }}">last &raquo;</a>
        {% endif %}
    </span>
</div>
{% endif %}
{% endblock %}
```

৪৪.৬.2 Pagination Object

Variable বিবরণ
page_obj বর্তমান পেজের Object
page_obj.number বর্তমান পেজ নম্বর
page_obj.has_previous আগের পেজ আছে কিনা
page_obj.has_next পরের পেজ আছে কিনা
page_obj.previous_page_number আগের পেজ নম্বর
page_obj.next_page_number পরের পেজ নম্বর
paginator Paginator Object
paginator.num_pages মোট পেজ সংখ্যা
paginator.count মোট আইটেম সংখ্যা

---

৪৪.7 ListView-এর ব্যবহারিক উদাহরণ

৪৪.৭.১ Blog Post List with Filtering

```python
# views.py
from django.views.generic import ListView
from django.db.models import Q
from .models import Post, Category, Tag

class BlogListView(ListView):
    """
    Blog Post List with Search and Filter.
    """
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
    paginate_by = 10
    
    def get_queryset(self):
        queryset = Post.objects.filter(is_published=True)
        
        # Search
        search = self.request.GET.get('search')
        if search:
            queryset = queryset.filter(
                Q(title__icontains=search) |
                Q(content__icontains=search) |
                Q(tags__name__icontains=search)
            ).distinct()
        
        # Category Filter
        category = self.request.GET.get('category')
        if category:
            queryset = queryset.filter(category__slug=category)
        
        # Tag Filter
        tag = self.request.GET.get('tag')
        if tag:
            queryset = queryset.filter(tags__slug=tag)
        
        # Date Filter
        year = self.request.GET.get('year')
        month = self.request.GET.get('month')
        if year:
            queryset = queryset.filter(created_at__year=year)
        if month:
            queryset = queryset.filter(created_at__month=month)
        
        # Ordering
        sort = self.request.GET.get('sort', '-created_at')
        queryset = queryset.order_by(sort)
        
        return queryset
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Search Query
        context['search'] = self.request.GET.get('search', '')
        
        # Categories
        context['categories'] = Category.objects.all()
        context['current_category'] = self.request.GET.get('category')
        
        # Tags
        context['tags'] = Tag.objects.all()
        context['current_tag'] = self.request.GET.get('tag')
        
        # Archive
        context['archive'] = Post.objects.filter(is_published=True).dates('created_at', 'month', order='DESC')
        
        # Title
        context['title'] = 'Blog'
        
        return context
```

৪৪.৭.২ Product List with Sorting

```python
class ProductListView(ListView):
    """
    Product List with Sorting and Filtering.
    """
    model = Product
    template_name = 'products/list.html'
    context_object_name = 'products'
    paginate_by = 12
    
    def get_queryset(self):
        queryset = Product.objects.filter(is_active=True)
        
        # Category Filter
        category = self.request.GET.get('category')
        if category:
            queryset = queryset.filter(category__slug=category)
        
        # Price Range
        min_price = self.request.GET.get('min_price')
        max_price = self.request.GET.get('max_price')
        if min_price:
            queryset = queryset.filter(price__gte=min_price)
        if max_price:
            queryset = queryset.filter(price__lte=max_price)
        
        # Sorting
        sort = self.request.GET.get('sort')
        sort_map = {
            'price_asc': 'price',
            'price_desc': '-price',
            'name': 'name',
            'newest': '-created_at',
            'popular': '-sales_count',
        }
        queryset = queryset.order_by(sort_map.get(sort, '-created_at'))
        
        return queryset
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Categories
        context['categories'] = Category.objects.all()
        context['current_category'] = self.request.GET.get('category')
        
        # Price Range
        context['min_price'] = self.request.GET.get('min_price')
        context['max_price'] = self.request.GET.get('max_price')
        
        # Sort
        context['current_sort'] = self.request.GET.get('sort')
        
        # Title
        context['title'] = 'Products'
        
        return context
```

---

───────────

📝 সারাংশ (Summary)

· ListView Model থেকে Object List রেন্ডার করে
· model কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
· template_name কোন Template ব্যবহার করতে হবে তা নির্ধারণ করে
· context_object_name Template-এ Variable-এর নাম নির্ধারণ করে
· get_queryset() Queryset কাস্টমাইজ করে
· get_context_data() Context-এ অতিরিক্ত ডেটা যোগ করে
· paginate_by Pagination সেট করে
· ordering Ordering নির্ধারণ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
model ভুলে যাওয়া দিতে হবে
get_queryset()-এ return ভুলে যাওয়া Queryset রিটার্ন করতে হবে
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
Pagination Template ভুলে যাওয়া is_paginated চেক করুন
Query Parameter সংরক্ষণ না করা URL-এ Query Parameter রাখুন

---

💡 পেশাদার টিপস (Professional Tips)

১. get_queryset() ব্যবহার করুন: Filtering এবং Searching-এর জন্য।

```python
def get_queryset(self):
    queryset = super().get_queryset()
    # Filter logic
    return queryset
```

২. Pagination ব্যবহার করুন: বড় লিস্টের জন্য।

```python
paginate_by = 10
```

৩. Query Parameters সংরক্ষণ করুন: Filter-এর জন্য URL-এ Query Parameter রাখুন।

```html
<a href="?category={{ category.slug }}">{{ category.name }}</a>
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি PostListView তৈরি করুন যা সব Post দেখায়।

২. get_queryset() Override করে শুধু Published Post দেখান।

৩. Pagination যোগ করুন (প্রতি পেজে ১০টি)।

৪. Category Filter যোগ করুন।

৫. Search 기능 যোগ করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog with Filtering

```python
# views.py
from django.views.generic import ListView
from django.db.models import Q
from .models import Post, Category, Tag

class BlogListView(ListView):
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
    paginate_by = 10
    
    def get_queryset(self):
        queryset = Post.objects.filter(is_published=True)
        
        # Search
        search = self.request.GET.get('search')
        if search:
            queryset = queryset.filter(
                Q(title__icontains=search) |
                Q(content__icontains=search)
            )
        
        # Category
        category = self.request.GET.get('category')
        if category:
            queryset = queryset.filter(category__slug=category)
        
        # Tag
        tag = self.request.GET.get('tag')
        if tag:
            queryset = queryset.filter(tags__slug=tag)
        
        return queryset.order_by('-created_at')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Blog'
        context['categories'] = Category.objects.all()
        context['tags'] = Tag.objects.all()
        context['search'] = self.request.GET.get('search', '')
        context['current_category'] = self.request.GET.get('category')
        context['current_tag'] = self.request.GET.get('tag')
        return context
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ ListView:

```python
# courses/views.py
from django.views.generic import ListView
from django.db.models import Q
from .models import Course, Category

class CourseListView(ListView):
    model = Course
    template_name = 'courses/list.html'
    context_object_name = 'courses'
    paginate_by = 12
    
    def get_queryset(self):
        queryset = Course.objects.filter(is_active=True)
        
        # Search
        search = self.request.GET.get('search')
        if search:
            queryset = queryset.filter(
                Q(title__icontains=search) |
                Q(description__icontains=search)
            )
        
        # Category
        category = self.request.GET.get('category')
        if category:
            queryset = queryset.filter(category__slug=category)
        
        # Price Range
        min_price = self.request.GET.get('min_price')
        max_price = self.request.GET.get('max_price')
        if min_price:
            queryset = queryset.filter(price__gte=min_price)
        if max_price:
            queryset = queryset.filter(price__lte=max_price)
        
        # Level
        level = self.request.GET.get('level')
        if level:
            queryset = queryset.filter(level=level)
        
        # Sorting
        sort = self.request.GET.get('sort')
        sort_map = {
            'newest': '-created_at',
            'popular': '-enrollment_count',
            'price_low': 'price',
            'price_high': '-price',
            'rating': '-rating',
        }
        queryset = queryset.order_by(sort_map.get(sort, '-created_at'))
        
        return queryset
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'All Courses'
        context['categories'] = Category.objects.all()
        context['search'] = self.request.GET.get('search', '')
        context['current_category'] = self.request.GET.get('category')
        context['current_sort'] = self.request.GET.get('sort')
        context['levels'] = ['Beginner', 'Intermediate', 'Advanced']
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: ListView কী?

উত্তর: ListView হলো Django-র একটি Class-Based View যা Model থেকে Object List রেন্ডার করে। এটি Pagination, Filtering, Ordering সাপোর্ট করে।

---

প্রশ্ন ২: model এবং queryset-এর মধ্যে পার্থক্য কী?

উত্তর: model Model Class নির্ধারণ করে, queryset সরাসরি Queryset নির্ধারণ করে। model ব্যবহার করলে Default Queryset (model.objects.all()) হয়, queryset ব্যবহার করলে Custom Queryset হয়।

---

প্রশ্ন ৩: get_queryset() কেন Override করবেন?

উত্তর: get_queryset() Override করে Filtering, Searching, Ordering প্রয়োগ করা যায়। এটি Dynamic Queryset তৈরি করতে সাহায্য করে।

---

প্রশ্ন ৪: paginate_by কী করে?

উত্তর: paginate_by প্রতি পেজে কতটি আইটেম দেখাবে তা নির্ধারণ করে। এটি Pagination সক্রিয় করে।

---

প্রশ্ন ৫: context_object_name কী?

উত্তর: context_object_name Template-এ Object List-এর নাম নির্ধারণ করে। না থাকলে object_list নামে পাওয়া যায়।

---

প্রশ্ন ৬: get_context_data() কী করে?

উত্তর: get_context_data() Template-এ পাঠানোর জন্য Context তৈরি করে। এটি Override করে অতিরিক্ত ডেটা যোগ করা যায়।

---

প্রশ্ন ৭: Pagination Template-এ কী কী Variable পাওয়া যায়?

উত্তর: page_obj (বর্তমান পেজ), paginator (Paginator Object), is_paginated (Pagination চালু আছে কিনা), page_obj.has_previous, page_obj.has_next, ইত্যাদি।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪৪ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 44 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৪৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই