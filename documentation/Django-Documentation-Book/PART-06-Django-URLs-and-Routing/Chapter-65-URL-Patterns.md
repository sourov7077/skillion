অধ্যায় ৬৫: URL Patterns

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে URL Dispatcher সম্পর্কে বিস্তারিত জানলাম। এখন URL Patterns (ইউআরএল প্যাটার্ন) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। URL Patterns হলো URL Dispatcher-এর মূল উপাদান—এগুলি নির্ধারণ করে কোন URL-এ কোন View কল হবে। এই অধ্যায়ে আমরা URL Patterns-এর প্রতিটি দিক, প্রতিটি সিনট্যাক্স, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• URL Pattern কী এবং কেন এটি দরকার
• Simple URL Patterns
• URL Patterns with Parameters
• URL Patterns with Converters
• URL Patterns with Regex
• URL Patterns with Optional Parameters
• URL Patterns with Default Values
• URL Patterns with Names
• URL Patterns Order
• URL Patterns-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬৫.১ URL Pattern কী?

৬৫.১.১ URL Pattern-এর সংজ্ঞা

URL Pattern (ইউআরএল প্যাটার্ন) হলো একটি স্ট্রিং (String) যা একটি নির্দিষ্ট URL-এর প্যাটার্ন (Pattern) নির্ধারণ করে। এটি URL Dispatcher-কে বলে—"যদি URL এই প্যাটার্নের সাথে মেলে, তাহলে এই View-এ পাঠাও"।

সহজ ভাষায়: URL Pattern হলো একটি টেমপ্লেট (Template) যা URL-এর সাথে তুলনা করা হয়। যদি মেলে, তাহলে সংশ্লিষ্ট View কল হয়।

৬৫.১.2 URL Pattern-এর সাদৃশ্য (Analogy)

URL Pattern বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি হোটেল-এ আছেন। প্রতিটি রুমের নম্বর (URL) আছে। হোটেলের রিসেপশনে একটি তালিকা (URL Patterns) আছে যা বলে—"রুম ১০১ → জন, রুম ১০২ → জেন, ১০৩ → বব"।

URL Pattern ঠিক তেমনই—এটি URL এবং View-এর মধ্যে সম্পর্ক স্থাপন করে।

৬৫.১.3 URL Pattern-এর উপাদান

```
URL Pattern: blog/<int:post_id>/
│
├── Static Part: blog/
├── Parameter: <int:post_id>
│   ├── Converter: int
│   └── Variable: post_id
└── Trailing Slash: /
```

৬৫.১.4 URL Pattern-এর প্রকারভেদ

```
URL Patterns
│
├── Static Patterns
│   └── (blog/, about/, contact/)
│
├── Dynamic Patterns
│   ├── With Converters: <int:id>
│   └── With Regex: (?P<id>\d+)
│
├── Optional Patterns
│   └── (blog/<int:page>/)
│
└── Nested Patterns
    └── (blog/<int:year>/<int:month>/)
```

---

৬৫.2 Simple URL Patterns

৬৫.২.১ Static URL Patterns

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    # Home
    path('', views.home, name='home'),
    
    # About
    path('about/', views.about, name='about'),
    
    # Contact
    path('contact/', views.contact, name='contact'),
    
    # Blog
    path('blog/', views.blog, name='blog'),
    
    # Services
    path('services/', views.services, name='services'),
    
    # Privacy
    path('privacy/', views.privacy, name='privacy'),
    
    # Terms
    path('terms/', views.terms, name='terms'),
]
```

৬৫.২.2 Static URL Patterns-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('', views.home, name='home')
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Root URL-এ View ম্যাপ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
/ URL-এ home View কল করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Root URL কাজ করত না।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: ''
━━━━━━━━━━━━━━
অর্থ: Empty String
উদ্দেশ্য: Root URL (/) নির্দেশ করে

───────────
Word 3: views.home
━━━━━━━━━━━━━━━━━
অর্থ: View Function
উদ্দেশ্য: কোন View কল হবে তা নির্ধারণ করে

───────────
Word 4: name='home'
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: URL-এর নাম

───────────
Line: path('about/', views.about, name='about')
────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
About URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: 'about/'
━━━━━━━━━━━━━━━━━
অর্থ: URL Route
উদ্দেশ্য: /about/ URL নির্দেশ করে

───────────
Line: path('contact/', views.contact, name='contact')
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Contact URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: 'contact/'
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Route
উদ্দেশ্য: /contact/ URL নির্দেশ করে

---

৬৫.3 URL Patterns with Parameters

৬৫.৩.১ Basic Parameter Patterns

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    # Integer Parameter
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),
    
    # String Parameter
    path('user/<str:username>/', views.user_profile, name='user_profile'),
    
    # Slug Parameter
    path('category/<slug:category_slug>/', views.category, name='category'),
    
    # UUID Parameter
    path('order/<uuid:order_id>/', views.order_detail, name='order_detail'),
    
    # Path Parameter
    path('files/<path:file_path>/', views.file_view, name='file_view'),
]
```

৬৫.৩.2 Multiple Parameters

```python
# urls.py
urlpatterns = [
    # Year and Month
    path('archive/<int:year>/<int:month>/', views.archive, name='archive'),
    
    # Year, Month, Day
    path('archive/<int:year>/<int:month>/<int:day>/', views.archive_detail, name='archive_detail'),
    
    # Category and Post
    path('category/<slug:category_slug>/<slug:post_slug>/', views.post_detail, name='post_detail'),
    
    # User and Post
    path('user/<str:username>/post/<int:post_id>/', views.user_post, name='user_post'),
]
```

৬৫.৩.3 Parameter Patterns-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('blog//', views.post_detail, name='post_detail')
────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Integer Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━
অর্থ: Integer Parameter
উদ্দেশ্য: URL থেকে Integer Parameter নেওয়ার জন্য
Grammar: <converter:variable_name>

───────────
Word 2: int
━━━━━━━━━━━━━
অর্থ: Converter
উদ্দেশ্য: Parameter-এর টাইপ নির্ধারণ করে

───────────
Word 3: post_id
━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: View-এ Parameter Name

───────────
Line: path('archive///', views.archive, name='archive')
─────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━
অর্থ: Year Parameter

───────────
Word 2: 
━━━━━━━━━━━━━━━━━
অর্থ: Month Parameter

───────────
Line: path('user//post//', views.user_post, name='user_post')
───────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক不同类型的 Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━
অর্থ: String Parameter

───────────
Word 2: 
━━━━━━━━━━━━━━━━━━━
অর্থ: Integer Parameter

---

৬৫.4 URL Patterns with Converters

৬৫.৪.১ Built-in Converters

Converter বিবরণ Regex উদাহরণ
str যেকোনো স্ট্রিং [^/]+ hello
int পূর্ণসংখ্যা [0-9]+ 123
slug Slug [-a-zA-Z0-9_]+ hello-world
uuid UUID [0-9a-f]{8}-... 123e4567-e89b-12d3-a456-426614174000
path যেকোনো পাথ .+ folder/subfolder/file.txt

৬৫.৪.2 Converter Examples

```python
# urls.py
urlpatterns = [
    # String (default)
    path('hello/<str:name>/', views.hello, name='hello'),
    
    # Integer
    path('post/<int:post_id>/', views.post_detail, name='post_detail'),
    
    # Slug
    path('category/<slug:slug>/', views.category, name='category'),
    
    # UUID
    path('order/<uuid:order_id>/', views.order_detail, name='order_detail'),
    
    # Path
    path('files/<path:file_path>/', views.file_view, name='file_view'),
]
```

৬৫.৪.3 Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('post//', views.post_detail, name='post_detail')
────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Integer Converter ব্যবহার করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━
অর্থ: Converter Pattern
উদ্দেশ্য: Integer Parameter নির্ধারণ করে

───────────
Word 2: int
━━━━━━━━━━━━━
অর্থ: Converter Type
উদ্দেশ্য: Parameter Integer হবে

───────────
Line: path('category//', views.category, name='category')
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug Converter ব্যবহার করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━
অর্থ: Slug Converter
উদ্দেশ্য: Slug Parameter নির্ধারণ করে

───────────
Line: path('order//', views.order_detail, name='order_detail')
────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
UUID Converter ব্যবহার করার জন্য。

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━━━
অর্থ: UUID Converter
উদ্দেশ্য: UUID Parameter নির্ধারণ করে

---

৬৫.5 URL Patterns with Regex

৬৫.৫.১ re_path() with Regex

```python
from django.urls import re_path
from . import views

urlpatterns = [
    # 4-digit year
    re_path(r'^archive/(?P<year>[0-9]{4})/$', views.archive, name='archive'),
    
    # Slug
    re_path(r'^category/(?P<slug>[-\w]+)/$', views.category, name='category'),
    
    # Multiple digits
    re_path(r'^post/(?P<id>\d+)/$', views.post_detail, name='post_detail'),
    
    # Optional parameter
    re_path(r'^blog/(?P<page>\d+)/$', views.blog, name='blog'),
    re_path(r'^blog/$', views.blog, name='blog'),
    
    # Complex regex
    re_path(r'^user/(?P<username>[a-zA-Z0-9_]{3,20})/$', views.user_profile, name='user_profile'),
    
    # Multiple parameters
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive_detail, name='archive_detail'),
]
```

৬৫.৫.2 Regex Patterns-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: re_path(r'^archive/(?P<year>[0-9]{4})/$', views.archive, name='archive')
─────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Regex Pattern সহ URL তৈরি করার জন্য।

───────────
Word 1: re_path
━━━━━━━━━━━━━━━━
অর্থ: Regex Path
উদ্দেশ্য: Regex Pattern তৈরি করার জন্য

───────────
Word 2: r'^archive/(?P<year>[0-9]{4})/$'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Regex Pattern
উদ্দেশ্য: URL Pattern নির্ধারণ করে

───────────
Word 3: ^
━━━━━━━━━━━━━
অর্থ: Start of String
উদ্দেশ্য: URL-এর শুরু নির্ধারণ করে

───────────
Word 4: archive/
━━━━━━━━━━━━━━━━━
অর্থ: Static Part
উদ্দেশ্য: URL-এর Static অংশ

───────────
Word 5: (?P<year>[0-9]{4})
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Named Group
উদ্দেশ্য: Parameter Capture
Grammar: (?P<name>pattern)

───────────
Word 6: [0-9]{4}
━━━━━━━━━━━━━━━
অর্থ: 4 Digits
উদ্দেশ্য: Year Pattern

───────────
Word 7: $
━━━━━━━━━━━━━
অর্থ: End of String
উদ্দেশ্য: URL-এর শেষ নির্ধারণ করে

───────────
Line: re_path(r'^category/(?P<slug>[-\w]+)/$', views.category, name='category')
───────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug Regex Pattern।

───────────
Word 1: [-\w]+
━━━━━━━━━━━━━━━
অর্থ: Slug Pattern
উদ্দেশ্য: অক্ষর, সংখ্যা, হাইফেন, আন্ডারস্কোর

---

৬৫.6 URL Patterns with Optional Parameters

৬৫.৬.১ Optional Parameters

```python
# urls.py
from django.urls import path, re_path
from . import views

urlpatterns = [
    # Using path() with optional parameter (two patterns)
    path('blog/', views.blog, name='blog'),
    path('blog/<int:page>/', views.blog, name='blog'),
    
    # Using re_path() with optional parameter
    re_path(r'^blog/(?:(?P<page>\d+)/)?$', views.blog, name='blog'),
    
    # Optional year
    re_path(r'^archive/(?:(?P<year>[0-9]{4})/)?$', views.archive, name='archive'),
    
    # Optional year and month
    re_path(r'^archive/(?:(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/)?$', views.archive, name='archive'),
]
```

৬৫.৬.2 Optional Parameters with Default Values

```python
# urls.py
urlpatterns = [
    # With default value in view
    path('blog/<int:page>/', views.blog, name='blog'),
    path('blog/', views.blog, {'page': 1}, name='blog'),
]

# views.py
def blog(request, page=1):
    # page has default value 1
    posts = Post.objects.all()[(page-1)*10:page*10]
    return render(request, 'blog.html', {'posts': posts, 'page': page})
```

৬৫.৬.3 Optional Parameters-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('blog/', views.blog, name='blog')
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Page Parameter ছাড়া Blog URL।

───────────
Line: path('blog//', views.blog, name='blog')
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Page Parameter সহ Blog URL।

───────────
Line: re_path(r'^blog/(?:(?P<page>\d+)/)?$', views.blog, name='blog')
─────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Optional Parameter সহ Single URL Pattern।

───────────
Word 1: (?:...)
━━━━━━━━━━━━━━━
অর্থ: Non-capturing Group
উদ্দেশ্য: Group but don't capture

───────────
Word 2: (?P<page>\d+)
━━━━━━━━━━━━━━━━━━━
অর্থ: Named Group
উদ্দেশ্য: Capture Parameter

───────────
Word 3: ?
━━━━━━━━━━━━
অর্থ: Optional
উদ্দেশ্য: Parameter Optional

───────────
Line: path('blog/', views.blog, {'page': 1}, name='blog')
─────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Default Value সহ URL Pattern।

───────────
Word 1: {'page': 1}
━━━━━━━━━━━━━━━━━━━
অর্থ: Default Arguments
উদ্দেশ্য: View-এ Default Argument পাঠানোর জন্য

---

৬৫.7 URL Patterns with Names

৬৫.৭.১ Naming URL Patterns

```python
# urls.py
urlpatterns = [
    # Named URLs
    path('', views.home, name='home'),
    path('about/', views.about, name='about'),
    path('contact/', views.contact, name='contact'),
    
    # Named with parameters
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),
    path('category/<slug:slug>/', views.category, name='category'),
    path('user/<str:username>/', views.user_profile, name='user_profile'),
    
    # Namespaced URLs
    path('blog/', include('blog.urls', namespace='blog')),
    path('shop/', include('shop.urls', namespace='shop')),
]
```

৬৫.৭.2 Using Named URLs

```html
<!-- Template -->
<a href="{% url 'home' %}">Home</a>
<a href="{% url 'about' %}">About</a>
<a href="{% url 'post_detail' post_id=123 %}">Post 123</a>
<a href="{% url 'blog:list' %}">Blog</a>
<a href="{% url 'shop:product' product_id=456 %}">Product</a>
```

```python
# View
from django.urls import reverse

url = reverse('home')  # '/'
url = reverse('post_detail', kwargs={'post_id': 123})  # '/blog/123/'
url = reverse('blog:list')  # '/blog/'
```

---

৬৫.8 URL Patterns Order

৬৫.৮.১ Order Importance

URL Patterns অর্ডার (Order) গুরুত্বপূর্ণ—Django প্রথম Pattern থেকে ম্যাচ করা শুরু করে।

```python
# ❌ ভুল Order
urlpatterns = [
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),
    path('blog/create/', views.post_create, name='post_create'),  # ❌ কখনো ম্যাচ হবে না
]

# ✅ সঠিক Order
urlpatterns = [
    path('blog/create/', views.post_create, name='post_create'),  # প্রথমে
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),  # পরে
]
```

৬৫.৮.2 Order Example

```python
# ✅ সঠিক Order
urlpatterns = [
    # Static first
    path('blog/create/', views.create, name='create'),
    path('blog/edit/', views.edit, name='edit'),
    path('blog/delete/', views.delete, name='delete'),
    
    # Dynamic later
    path('blog/<int:post_id>/', views.detail, name='detail'),
    path('blog/<slug:slug>/', views.slug_detail, name='slug_detail'),
    
    # Catch-all last
    path('blog/', views.list, name='list'),
]
```

৬৫.৮.3 Order-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('blog/create/', views.post_create, name='post_create')
─────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Static URL প্রথমে রাখা উচিত।

───────────
Line: path('blog//', views.post_detail, name='post_detail')
────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Dynamic URL পরে রাখা উচিত।

───────────
Why Order Matters:
/blog/create/ → প্রথম Pattern blog/<int:post_id>/ ম্যাচ করবে (create → int conversion fails)
/blog/123/ → blog/<int:post_id>/ ম্যাচ করবে

---

৬৫.9 URL Patterns-এর ব্যবহারিক উদাহরণ

৬৫.৯.১ Complete Blog URL Patterns

```python
# blog/urls.py
from django.urls import path, re_path
from . import views

app_name = 'blog'

urlpatterns = [
    # Home
    path('', views.home, name='home'),
    
    # About
    path('about/', views.about, name='about'),
    
    # Posts
    path('posts/', views.PostListView.as_view(), name='list'),
    path('posts/create/', views.PostCreateView.as_view(), name='create'),
    path('posts/<int:pk>/', views.PostDetailView.as_view(), name='detail'),
    path('posts/<int:pk>/edit/', views.PostUpdateView.as_view(), name='update'),
    path('posts/<int:pk>/delete/', views.PostDeleteView.as_view(), name='delete'),
    
    # Categories
    path('categories/', views.CategoryListView.as_view(), name='category_list'),
    path('categories/<slug:slug>/', views.CategoryDetailView.as_view(), name='category_detail'),
    
    # Tags
    path('tags/', views.TagListView.as_view(), name='tag_list'),
    path('tags/<slug:slug>/', views.TagDetailView.as_view(), name='tag_detail'),
    
    # Archive with optional parameters
    re_path(r'^archive/(?:(?P<year>[0-9]{4})/)?$', views.archive, name='archive'),
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive_detail, name='archive_detail'),
    
    # Search
    path('search/', views.search, name='search'),
    
    # Feed
    path('feed/', views.FeedView.as_view(), name='feed'),
    
    # Sitemap
    path('sitemap.xml/', views.sitemap, name='sitemap'),
    
    # Robots
    path('robots.txt/', views.robots, name='robots'),
]
```

---

───────────

📝 সারাংশ (Summary)

· URL Pattern URL এবং View-এর মধ্যে সম্পর্ক স্থাপন করে
· Static Patterns নির্দিষ্ট URL ম্যাচ করে
· Dynamic Patterns Parameter সহ URL ম্যাচ করে
· Converters Parameter-এর টাইপ নির্ধারণ করে
· Regex Patterns জটিল URL ম্যাচ করে
· Optional Parameters Optional Parameter সহ Pattern
· Named URLs URL-এর নাম দেওয়া যায়
· Order গুরুত্বপূর্ণ—Static প্রথমে, Dynamic পরে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Order ভুল Static প্রথমে, Dynamic পরে
Trailing Slash ভুল স্ল্যাশ দিন
Converter ভুল সঠিক Converter ব্যবহার করুন
Regex ভুল Test করুন
Name ভুল সঠিক নাম ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Static প্রথমে রাখুন: Static URL প্রথমে, Dynamic পরে।

```python
path('blog/create/', views.create),  # Static first
path('blog/<int:id>/', views.detail),  # Dynamic later
```

২. Name দিন: সব URL-এর Name দিন।

```python
path('blog/<int:id>/', views.detail, name='post_detail')
```

৩. Converters ব্যবহার করুন: URL থেকে ডেটা নিতে।

```python
path('user/<str:username>/', views.profile)
```

---

🏋️ ব্যায়াম (Exercises)

১. Static URL Pattern তৈরি করুন।

২. Integer Parameter সহ URL Pattern তৈরি করুন।

৩. Slug Parameter সহ URL Pattern তৈরি করুন।

৪. Optional Parameter সহ URL Pattern তৈরি করুন।

৫. Regex Pattern সহ URL Pattern তৈরি করুন।

---

🛠️ मिनि प्रজেক্ট (Mini Project)

প্রজেক্ট: URL Pattern Generator

```python
# url_generator.py
def generate_url_patterns(app_name, models):
    """Generate URL patterns for models."""
    patterns = []
    
    patterns.append(f"path('{app_name}/', views.{app_name.title()}ListView.as_view(), name='list')")
    patterns.append(f"path('{app_name}/create/', views.{app_name.title()}CreateView.as_view(), name='create')")
    patterns.append(f"path('{app_name}/<int:pk>/', views.{app_name.title()}DetailView.as_view(), name='detail')")
    patterns.append(f"path('{app_name}/<int:pk>/edit/', views.{app_name.title()}UpdateView.as_view(), name='update')")
    patterns.append(f"path('{app_name}/<int:pk>/delete/', views.{app_name.title()}DeleteView.as_view(), name='delete')")
    
    return patterns

# Example
patterns = generate_url_patterns('blog', ['Post'])
for pattern in patterns:
    print(pattern)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ URL Patterns:

```python
# courses/urls.py
from django.urls import path, re_path
from . import views

app_name = 'courses'

urlpatterns = [
    # Course CRUD
    path('', views.CourseListView.as_view(), name='list'),
    path('create/', views.CourseCreateView.as_view(), name='create'),
    path('<int:pk>/', views.CourseDetailView.as_view(), name='detail'),
    path('<int:pk>/edit/', views.CourseUpdateView.as_view(), name='update'),
    path('<int:pk>/delete/', views.CourseDeleteView.as_view(), name='delete'),
    
    # Enrollment
    path('<int:pk>/enroll/', views.enroll_course, name='enroll'),
    path('<int:pk>/progress/', views.course_progress, name='progress'),
    
    # Lessons
    path('<int:course_pk>/lessons/', views.LessonListView.as_view(), name='lesson_list'),
    path('<int:course_pk>/lessons/create/', views.LessonCreateView.as_view(), name='lesson_create'),
    path('<int:course_pk>/lessons/<int:lesson_pk>/', views.LessonDetailView.as_view(), name='lesson_detail'),
    path('<int:course_pk>/lessons/<int:lesson_pk>/edit/', views.LessonUpdateView.as_view(), name='lesson_update'),
    path('<int:course_pk>/lessons/<int:lesson_pk>/delete/', views.LessonDeleteView.as_view(), name='lesson_delete'),
    
    # Categories
    path('categories/', views.CategoryListView.as_view(), name='category_list'),
    path('categories/<slug:slug>/', views.CategoryDetailView.as_view(), name='category_detail'),
    
    # Archive
    re_path(r'^archive/(?:(?P<year>[0-9]{4})/)?$', views.archive, name='archive'),
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive_detail, name='archive_detail'),
]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: URL Pattern কী?

উত্তর: URL Pattern হলো একটি স্ট্রিং যা URL-এর সাথে তুলনা করা হয়। যদি মেলে, তাহলে সংশ্লিষ্ট View কল হয়।

---

প্রশ্ন ২: path() এবং re_path()-এর মধ্যে পার্থক্য কী?

উত্তর: path() Simple path ব্যবহার করে, re_path() Regex ব্যবহার করে। path() পড়তে সহজ, re_path() বেশি ফ্লেক্সিবল।

---

প্রশ্ন ৩: URL Pattern-এ Order কেন গুরুত্বপূর্ণ?

উত্তর: Order গুরুত্বপূর্ণ কারণ Django প্রথম Pattern থেকে ম্যাচ করা শুরু করে। Static URL প্রথমে, Dynamic পরে রাখা উচিত।

---

প্রশ্ন ৪: Converters কী?

উত্তর: Converters URL থেকে Parameter নেয় এবং টাইপ নির্ধারণ করে। যেমন: int, str, slug, uuid, path।

---

প্রশ্ন ৫: Optional Parameter কীভাবে তৈরি করবেন?

উত্তর: re_path() ব্যবহার করে অথবা একাধিক path() ব্যবহার করে। Default Value সহ kwargs ব্যবহার করা যায়।

---

প্রশ্ন ৬: Named URL কী?

উত্তর: Named URL হলো URL-এর নাম। Template-এ এবং View-এ URL হার্ডকোড না করে নাম ব্যবহার করা যায়।

---

প্রশ্ন ৭: Regex Pattern-এ Named Group কী?

উত্তর: Named Group (?P<name>pattern) ফরম্যাটে লেখা হয়। এটি Parameter Capture করে এবং View-এ পাঠায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 65 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই