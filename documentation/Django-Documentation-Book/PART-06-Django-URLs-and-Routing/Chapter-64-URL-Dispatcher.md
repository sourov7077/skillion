অধ্যায় ৬৪: URL Dispatcher

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে Templates সম্পর্কে বিস্তারিত জানলাম। এখন আমরা URL Dispatcher (ইউআরএল ডিসপ্যাচার) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। URL Dispatcher হলো Django-র হার্ট (Heart)—এটি HTTP Request-কে সঠিক View-এ পৌঁছে (Dispatch) দেয়। এই অধ্যায়ে আমরা URL Dispatcher-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• URL Dispatcher কী এবং কেন এটি দরকার
• URL Configuration (urls.py)
• path() ফাংশন
• re_path() ফাংশন
• include() ফাংশन
• URL Parameters
• Path Converters
• Custom Path Converters
• URL Namespaces
• URL Reverse
• URL Dispatcher-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬৪.১ URL Dispatcher কী?

৬৪.১.১ URL Dispatcher-এর সংজ্ঞা

URL Dispatcher (ইউআরএল ডিসপ্যাচার) হলো Django-র একটি কম্পোনেন্ট যা ইনকামিং HTTP Request-এর URL পার্স (Parse) করে এবং সেই URL-এর সাথে মিলে এমন View-এ Request পাঠায়। এটি urls.py ফাইলে কনফিগার করা হয়।

সহজ ভাষায়: URL Dispatcher হলো একটি ঠিকানা বই (Address Book)—কোন URL-এ গেলে কোন View কল হবে তা নির্ধারণ করে।

৬৪.১.2 URL Dispatcher-এর সাদৃশ্য (Analogy)

URL Dispatcher বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বড় অফিস-এ আছেন। বিভিন্ন কর্মচারী বিভিন্ন রুমে কাজ করেন। আপনি যখন অফিসে প্রবেশ করেন, রিসেপশনিস্ট (URL Dispatcher) আপনাকে জিজ্ঞেস করেন—"কাকে দেখতে চান?" এবং আপনাকে সঠিক রুমে (View) পাঠিয়ে দেন।

URL Dispatcher ঠিক তেমনই—এটি Request-কে সঠিক View-এ পৌঁছে দেয়।

৬৪.১.3 URL Dispatcher-এর কাজ

```
1. Request আসে (URL: /blog/123/)
2. URL Dispatcher URL Pattern খোঁজে
3. Pattern মেলে (blog/<int:id>/)
4. View খোঁজে (post_detail)
5. View-এ Request পাঠায় (post_detail(request, id=123))
6. View Response রিটার্ন করে
```

৬৪.১.4 URL Dispatcher-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Clean URLs সুন্দর ও অর্থপূর্ণ URL
Parameter Extraction URL থেকে Parameter নেয়
Modular Apps-এর আলাদা URL
Reusable URL Pattern পুনরায় ব্যবহার
Namespaced App-wise URL গ্রুপিং
Reverse Resolution নাম থেকে URL তৈরি

---

৬৪.2 URL Configuration (urls.py)

৬৪.২.১ Project-level urls.py

```python
# myproject/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    # Admin
    path('admin/', admin.site.urls),
    
    # Apps
    path('', include('blog.urls')),
    path('accounts/', include('accounts.urls')),
    path('api/', include('api.urls')),
    
    # Third-party
    path('ckeditor/', include('ckeditor_uploader.urls')),
]
```

৬৪.২.2 App-level urls.py

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'

urlpatterns = [
    # List
    path('', views.PostListView.as_view(), name='list'),
    
    # Detail
    path('<int:pk>/', views.PostDetailView.as_view(), name='detail'),
    
    # Create
    path('create/', views.PostCreateView.as_view(), name='create'),
    
    # Update
    path('<int:pk>/edit/', views.PostUpdateView.as_view(), name='update'),
    
    # Delete
    path('<int:pk>/delete/', views.PostDeleteView.as_view(), name='delete'),
    
    # Category
    path('category/<slug:slug>/', views.CategoryView.as_view(), name='category'),
    
    # Tag
    path('tag/<slug:slug>/', views.TagView.as_view(), name='tag'),
    
    # Archive
    path('archive/<int:year>/<int:month>/', views.ArchiveView.as_view(), name='archive'),
]
```

৬৪.২.3 urls.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.contrib import admin
──────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Admin Module ইম্পোর্ট করার জন্য।

───────────
Line: from django.urls import path, include
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
path() এবং include() ফাংশন ইম্পোর্ট করার জন্য।

───────────
Line: urlpatterns = [...]
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Patterns-এর তালিকা তৈরি করার জন্য।

───────────
Word 1: urlpatterns
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Patterns
উদ্দেশ্য: URL routing-এর জন্য patterns সংরক্ষণের জন্য
Grammar: লিস্ট ভেরিয়েবল (নাম অবশ্যই urlpatterns হতে হবে)

───────────
Line: path('admin/', admin.site.urls)
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Admin URL কনফিগার করার জন্য।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: 'admin/'
━━━━━━━━━━━━━━━━━
অর্থ: URL Route
উদ্দেশ্য: কোন URL-এ ম্যাপ হবে তা নির্ধারণ করে

───────────
Word 3: admin.site.urls
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Admin URLs
উদ্দেশ্য: Admin site-এর URL configuration

───────────
Line: path('', include('blog.urls'))
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
App URLs অন্তর্ভুক্ত করার জন্য।

───────────
Word 1: include
━━━━━━━━━━━━━━━━
অর্থ: অন্তর্ভুক্ত করা
উদ্দেশ্য: অন্য urls.py ফাইল অন্তর্ভুক্ত করার জন্য

───────────
Word 2: 'blog.urls'
━━━━━━━━━━━━━━━━━━━
অর্থ: URLs module
উদ্দেশ্য: blog/urls.py ফাইল নির্দেশ করে

───────────
Line: app_name = 'blog'
───────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
App Namespace সেট করার জন্য।

───────────
Word 1: app_name
━━━━━━━━━━━━━━━━━
অর্থ: App Name
উদ্দেশ্য: App Namespace নির্ধারণ করে

───────────
Line: path('', views.PostListView.as_view(), name='list')
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
View-এর সাথে URL ম্যাপ করার জন্য।

───────────
Word 1: views.PostListView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class-Based View
উদ্দেশ্য: View-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 2: name='list'
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

───────────
Line: path('/', views.PostDetailView.as_view(), name='detail')
──────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━
অর্থ: Integer Parameter
উদ্দেশ্য: URL থেকে Integer Parameter নেওয়ার জন্য

───────────
Line: path('category//', views.CategoryView.as_view(), name='category')
────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━
অর্থ: Slug Parameter
উদ্দেশ্য: URL থেকে Slug Parameter নেওয়ার জন্য

───────────
Line: path('archive///', views.ArchiveView.as_view(), name='archive')
─────────────────────────────────────────────────────────────────────────────────────────────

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

---

৬৪.3 path() ফাংশন

৬৪.৩.১ path() Syntax

```python
path(route, view, kwargs=None, name=None)
```

৬৪.৩.2 path() Parameters

Parameter Type কাজ
route str URL প্যাটার্ন
view callable View ফাংশন বা ক্লাস
kwargs dict অতিরিক্ত আর্গুমেন্ট
name str URL-এর নাম

৬৪.৩.3 path() উদাহরণ

```python
# Basic
path('', views.home, name='home')

# With Parameter
path('blog/<int:id>/', views.post_detail, name='post_detail')

# With Multiple Parameters
path('archive/<int:year>/<int:month>/', views.archive, name='archive')

# With String Parameter
path('user/<str:username>/', views.user_profile, name='user_profile')

# With Slug Parameter
path('category/<slug:slug>/', views.category, name='category')

# With UUID Parameter
path('order/<uuid:order_id>/', views.order_detail, name='order_detail')

# With Path Parameter
path('files/<path:file_path>/', views.file_view, name='file_view')

# With kwargs
path('dashboard/', views.dashboard, {'template': 'dashboard.html'}, name='dashboard')

# With Name
path('about/', views.about, name='about')
```

৬৪.৩.4 path() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('', views.home, name='home')
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Root URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: ''
━━━━━━━━━━━━━━
অর্থ: Empty Route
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
Line: path('blog//', views.post_detail, name='post_detail')
───────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 'blog//'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL Route with Parameter
উদ্দেশ্য: URL-এ Parameter নির্দেশ করে

───────────
Word 2: 
━━━━━━━━━━━━━━━━
অর্থ: Integer Parameter
উদ্দেশ্য: Integer Type Parameter

───────────
Line: path('dashboard/', views.dashboard, {'template': 'dashboard.html'}, name='dashboard')
──────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
kwargs সহ URL তৈরি করার জন্য।

───────────
Word 1: {'template': 'dashboard.html'}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Extra Arguments
উদ্দেশ্য: View-এ অতিরিক্ত Argument পাঠানোর জন্য

---

৬৪.4 re_path() ফাংশন

৬৪.৪.১ re_path() Syntax

```python
re_path(route, view, kwargs=None, name=None)
```

৬৪.৪.2 re_path() উদাহরণ

```python
from django.urls import re_path

urlpatterns = [
    # Regex pattern
    re_path(r'^blog/(?P<id>\d+)/$', views.post_detail, name='post_detail'),
    
    # Year pattern (4 digits)
    re_path(r'^archive/(?P<year>[0-9]{4})/$', views.archive, name='archive'),
    
    # Slug pattern
    re_path(r'^category/(?P<slug>[-\w]+)/$', views.category, name='category'),
    
    # Multiple parameters
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive, name='archive'),
    
    # Optional parameter
    re_path(r'^blog/(?P<id>\d+)/$', views.post_detail, name='post_detail'),
    re_path(r'^blog/$', views.post_list, name='post_list'),
]
```

৬৪.৪.3 re_path() vs path()

দিক path() re_path()
Pattern Simple path Regular Expression
Readability বেশি কম
Flexibility কম বেশি
Use Case সাধারণ URL জটিল URL

---

৬৪.5 include() ফাংশন

৬৪.৫.১ include() Syntax

```python
include(module, namespace=None)
```

৬৪.৫.২ include() উদাহরণ

```python
from django.urls import path, include

urlpatterns = [
    # Include app URLs
    path('blog/', include('blog.urls')),
    
    # Include with namespace
    path('accounts/', include('accounts.urls', namespace='accounts')),
    
    # Include multiple
    path('api/', include('api.urls')),
    path('admin/', admin.site.urls),
]
```

৬৪.৫.৩ include() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('blog/', include('blog.urls'))
─────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
App URLs অন্তর্ভুক্ত করার জন্য।

───────────
Word 1: include
━━━━━━━━━━━━━━━━
অর্থ: অন্তর্ভুক্ত করা
উদ্দেশ্য: অন্য urls.py ফাইল অন্তর্ভুক্ত করার জন্য

───────────
Word 2: 'blog.urls'
━━━━━━━━━━━━━━━━━━━
অর্থ: URLs module
উদ্দেশ্য: blog/urls.py ফাইল নির্দেশ করে

───────────
Line: path('accounts/', include('accounts.urls', namespace='accounts'))
─────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Namespace সহ App URLs অন্তর্ভুক্ত করার জন্য。

───────────
Word 1: namespace='accounts'
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Namespace
উদ্দেশ্য: URL Namespace নির্ধারণ করে

---

৬৪.6 URL Parameters

৬৪.৬.১ Path Converters

Converter বিবরণ উদাহরণ
str যেকোনো স্ট্রিং (ডিফল্ট) <str:name>
int পূর্ণসংখ্যা <int:age>
slug অক্ষর, সংখ্যা, হাইফেন, আন্ডারস্কোর <slug:slug>
uuid UUID ফরম্যাট <uuid:user_id>
path যেকোনো পাথ (স্ল্যাশ সহ) <path:file_path>

৬৪.৬.2 Parameter Examples

```python
# String Parameter
path('user/<str:username>/', views.user_profile)

# Integer Parameter
path('post/<int:post_id>/', views.post_detail)

# Slug Parameter
path('category/<slug:category_slug>/', views.category)

# UUID Parameter
path('order/<uuid:order_id>/', views.order_detail)

# Path Parameter
path('files/<path:file_path>/', views.file_view)

# Multiple Parameters
path('archive/<int:year>/<int:month>/', views.archive)
```

৬৪.৬.3 URL Parameters-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('post//', views.post_detail)
─────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Integer Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━
অর্থ: Integer Parameter
উদ্দেশ্য: URL থেকে Integer Parameter নেওয়ার জন্য
Type: int

───────────
Word 2: post_id
━━━━━━━━━━━━━━━━
অর্থ: Parameter Name
উদ্দেশ্য: View-এ Parameter Name

───────────
Line: path('category//', views.category)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Slug Parameter
উদ্দেশ্য: URL থেকে Slug Parameter নেওয়ার জন্য
Type: slug

───────────
Line: path('archive///', views.archive)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক Parameter সহ URL তৈরি করার জন্য।

---

৬৪.7 Custom Path Converters

৬৪.৭.১ Custom Converter তৈরি করা

```python
# converters.py
class FourDigitYearConverter:
    """
    Custom converter for 4-digit year.
    """
    regex = '[0-9]{4}'
    
    def to_python(self, value):
        """
        Convert string to Python value.
        """
        return int(value)
    
    def to_url(self, value):
        """
        Convert Python value to string for URL.
        """
        return f"{value:04d}"

class UsernameConverter:
    """
    Custom converter for username (3-20 chars, alphanumeric + underscore).
    """
    regex = '[a-zA-Z0-9_]{3,20}'
    
    def to_python(self, value):
        return value.lower()
    
    def to_url(self, value):
        return value.lower()

class SlugConverter:
    """
    Custom converter for slug (alphanumeric + hyphen + underscore).
    """
    regex = '[-\w]+'
    
    def to_python(self, value):
        return value
    
    def to_url(self, value):
        return value

# urls.py
from django.urls import path, register_converter
from . import converters

register_converter(converters.FourDigitYearConverter, 'yyyy')
register_converter(converters.UsernameConverter, 'username')
register_converter(converters.SlugConverter, 'custom_slug')

urlpatterns = [
    path('archive/<yyyy:year>/', views.archive, name='archive'),
    path('user/<username:username>/', views.user_profile, name='user_profile'),
    path('post/<custom_slug:slug>/', views.post_detail, name='post_detail'),
]
```

৬৪.৭.2 Custom Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: class FourDigitYearConverter:
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Converter তৈরি করার জন্য।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Custom Converter Class

───────────
Word 2: FourDigitYearConverter
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Converter Name
উদ্দেশ্য: Converter শনাক্ত করার জন্য

───────────
Line: regex = '[0-9]{4}'
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Pattern-এর Regex নির্ধারণ করার জন্য।

───────────
Word 1: regex
━━━━━━━━━━━━━━━
অর্থ: Regular Expression
উদ্দেশ্য: URL Pattern ম্যাচ করার জন্য

───────────
Line: def to_python(self, value):
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String থেকে Python Value-এ রূপান্তর করার জন্য।

───────────
Word 1: to_python
━━━━━━━━━━━━━━━━━
অর্থ: To Python
উদ্দেশ্য: String → Python Value

───────────
Line: return int(value)
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String থেকে Integer-এ রূপান্তর করার জন্য।

───────────
Line: def to_url(self, value):
──────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Python Value থেকে URL String-এ রূপান্তর করার জন্য।

───────────
Word 1: to_url
━━━━━━━━━━━━━━━
অর্থ: To URL
উদ্দেশ্য: Python Value → URL String

───────────
Line: register_converter(converters.FourDigitYearConverter, 'yyyy')
───────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Converter Register করার জন্য।

───────────
Word 1: register_converter
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Register Converter
উদ্দেশ্য: Custom Converter Register করার জন্য

───────────
Word 2: 'yyyy'
━━━━━━━━━━━━━━━
অর্থ: Converter Name
উদ্দেশ্য: Converter-এর নাম

---

৬৪.8 URL Namespaces

৬৪.৮.১ App Namespace

```python
# blog/urls.py
app_name = 'blog'

urlpatterns = [
    path('', views.post_list, name='list'),
    path('<int:id>/', views.post_detail, name='detail'),
]

# accounts/urls.py
app_name = 'accounts'

urlpatterns = [
    path('login/', views.login, name='login'),
    path('register/', views.register, name='register'),
]

# Template
<a href="{% url 'blog:list' %}">Blog</a>
<a href="{% url 'accounts:login' %}">Login</a>

# View
from django.urls import reverse
url = reverse('blog:detail', kwargs={'id': 123})
```

৬৪.৮.২ Instance Namespace

```python
# urls.py
urlpatterns = [
    path('blog/', include('blog.urls', namespace='blog')),
    path('news/', include('blog.urls', namespace='news')),
]

# Template
<a href="{% url 'blog:list' %}">Blog</a>
<a href="{% url 'news:list' %}">News</a>
```

---

৬৪.9 URL Reverse

৬৪.৯.১ reverse() ফাংশন

```python
from django.urls import reverse

# Basic
url = reverse('home')  # '/'

# With parameters
url = reverse('post_detail', kwargs={'id': 123})  # '/blog/123/'

# With namespace
url = reverse('blog:list')  # '/blog/'

# With args
url = reverse('post_detail', args=[123])  # '/blog/123/'

# With query parameters
from django.http import QueryDict
url = reverse('search') + '?q=python'
```

৬৪.৯.2 redirect() ফাংশন

```python
from django.shortcuts import redirect

# Redirect to URL name
return redirect('home')

# Redirect with parameters
return redirect('post_detail', id=123)

# Redirect to URL
return redirect('/blog/123/')

# Redirect with kwargs
return redirect('post_detail', id=123)

# Redirect with args
return redirect('post_detail', 123)
```

---

৬৪.10 URL Dispatcher-এর ব্যবহারিক উদাহরণ

৬৪.১০.১ Complete Blog URLs

```python
# myproject/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('blog.urls')),
    path('accounts/', include('accounts.urls')),
    path('api/', include('api.urls')),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
    urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'

urlpatterns = [
    # Home
    path('', views.home, name='home'),
    
    # Posts
    path('posts/', views.PostListView.as_view(), name='list'),
    path('posts/<int:pk>/', views.PostDetailView.as_view(), name='detail'),
    path('posts/create/', views.PostCreateView.as_view(), name='create'),
    path('posts/<int:pk>/edit/', views.PostUpdateView.as_view(), name='update'),
    path('posts/<int:pk>/delete/', views.PostDeleteView.as_view(), name='delete'),
    
    # Categories
    path('categories/', views.CategoryListView.as_view(), name='category_list'),
    path('categories/<slug:slug>/', views.CategoryDetailView.as_view(), name='category_detail'),
    
    # Tags
    path('tags/', views.TagListView.as_view(), name='tag_list'),
    path('tags/<slug:slug>/', views.TagDetailView.as_view(), name='tag_detail'),
    
    # Archive
    path('archive/<int:year>/', views.YearArchiveView.as_view(), name='year_archive'),
    path('archive/<int:year>/<int:month>/', views.MonthArchiveView.as_view(), name='month_archive'),
    path('archive/<int:year>/<int:month>/<int:day>/', views.DayArchiveView.as_view(), name='day_archive'),
    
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

· URL Dispatcher Request-কে View-এ পৌঁছে দেয়
· urlpatterns URL Patterns-এর লিস্ট
· path() URL Pattern তৈরি করে
· re_path() Regex URL Pattern তৈরি করে
· include() অন্য urls.py অন্তর্ভুক্ত করে
· Path Converters URL থেকে Parameter নেয়
· Custom Converters নিজের Converter তৈরি করা যায়
· URL Namespace App-wise URL গ্রুপিং
· reverse() নাম থেকে URL তৈরি করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
URL-এ ট্রেইলিং স্ল্যাশ ভুলে যাওয়া path('blog/', ...) স্ল্যাশ দিন
Path Converters ভুল ব্যবহার সঠিক converter ব্যবহার করুন
Namespace ভুলে যাওয়া app_name সেট করুন
URL নাম না দেওয়া name প্যারামিটার ব্যবহার করুন
include() ভুলে যাওয়া App URLs অন্তর্ভুক্ত করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. URL নাম দিন: সব URL-এর নাম দিন (Template-এ ব্যবহারের জন্য)।

```python
path('blog/<int:id>/', views.post_detail, name='post_detail')
```

২. App Namespace ব্যবহার করুন: নামের সংঘর্ষ এড়াতে।

```python
app_name = 'blog'
```

৩. Path Converters ব্যবহার করুন: URL থেকে ডেটা নিতে।

```python
path('user/<str:username>/', views.user_profile)
path('post/<int:post_id>/', views.post_detail)
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি প্রোজেক্টের urls.py তৈরি করুন।

২. একটি অ্যাপের urls.py তৈরি করুন।

৩. path() দিয়ে ৫টি URL তৈরি করুন।

৪. URL-এ Integer Parameter ব্যবহার করুন।

৫. URL-এ Slug Parameter ব্যবহার করুন।

৬. URL Namespace ব্যবহার করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: URL Explorer

```python
# explore_urls.py
import sys
from pathlib import Path

def explore_urls(filepath):
    """URL patterns explore"""
    print(f"\n📄 Exploring: {filepath}")
    print("=" * 50)
    
    with open(filepath, 'r') as file:
        content = file.read()
        lines = content.split('\n')
    
    urlpatterns = []
    inside_urlpatterns = False
    
    for line in lines:
        if 'urlpatterns = [' in line:
            inside_urlpatterns = True
            continue
        if inside_urlpatterns:
            if ']' in line:
                break
            if 'path(' in line or 're_path(' in line or 'include(' in line:
                urlpatterns.append(line.strip())
    
    print(f"Total URL patterns: {len(urlpatterns)}")
    print("\nURL Patterns:")
    for i, pattern in enumerate(urlpatterns, 1):
        print(f"{i}. {pattern}")

if __name__ == "__main__":
    if len(sys.argv) > 1:
        filepath = sys.argv[1]
    else:
        filepath = 'myproject/urls.py'
    
    explore_urls(filepath)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ URL Dispatcher:

```python
# skillion/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('home.urls')),
    path('courses/', include('courses.urls')),
    path('accounts/', include('accounts.urls')),
    path('payments/', include('payments.urls')),
    path('certificates/', include('certificates.urls')),
    path('api/', include('api.urls')),
    path('ckeditor/', include('ckeditor_uploader.urls')),
    path('__debug__/', include('debug_toolbar.urls')),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
    urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```

```python
# courses/urls.py
from django.urls import path
from . import views

app_name = 'courses'

urlpatterns = [
    path('', views.CourseListView.as_view(), name='list'),
    path('<int:pk>/', views.CourseDetailView.as_view(), name='detail'),
    path('create/', views.CourseCreateView.as_view(), name='create'),
    path('<int:pk>/edit/', views.CourseUpdateView.as_view(), name='update'),
    path('<int:pk>/delete/', views.CourseDeleteView.as_view(), name='delete'),
    path('<int:pk>/enroll/', views.enroll_course, name='enroll'),
    path('<int:pk>/progress/', views.course_progress, name='progress'),
    path('category/<slug:slug>/', views.CategoryView.as_view(), name='category'),
]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: URL Dispatcher কী?

উত্তর: URL Dispatcher হলো Django-র একটি কম্পোনেন্ট যা HTTP Request-এর URL পার্স করে এবং সঠিক View-এ পাঠায়।

---

প্রশ্ন ২: path() এবং re_path()-এর মধ্যে পার্থক্য কী?

উত্তর: path() Simple path ব্যবহার করে, re_path() Regex ব্যবহার করে। path() পড়তে সহজ, re_path() বেশি ফ্লেক্সিবল।

---

প্রশ্ন ৩: include() কেন ব্যবহার করবেন?

উত্তর: include() অ্যাপের URLs অন্তর্ভুক্ত করে। এটি Project-এর urls.py ছোট ও সংগঠিত রাখে।

---

প্রশ্ন ৪: URL নামকরণ কেন দরকার?

উত্তর: URL নামকরণ দরকার কারণ Template-এ এবং View-এ URL হার্ডকোড না করে নাম ব্যবহার করা যায়।

---

প্রশ্ন ৫: URL Namespace কী?

উত্তর: URL Namespace হলো App-wise URL গ্রুপিং। এটি নামের সংঘর্ষ এড়ায় এবং URL রিভার্স রেজলভিং-এ app_name:url_name ফরম্যাট ব্যবহার করে।

---

প্রশ্ন ৬: Path Converters কী?

উত্তর: Path Converters URL থেকে ডেটা নেয় এবং View-এ পাস করে। যেমন: int, str, slug, uuid, path।

---

প্রশ্ন ৭: reverse() কী করে?

উত্তর: reverse() URL নাম থেকে URL তৈরি করে। View-তে redirect-এর জন্য এবং URL তৈরি করার জন্য ব্যবহৃত হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 64 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই