অধ্যায় ৩৭: Django urls.py

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে settings.py সম্পর্কে বিস্তারিত জানলাম। এখন আমরা urls.py সম্পর্কে বিস্তারিত জানবো। urls.py হলো Django Project-এর URL Router (ইউআরএল রাউটার)—এটি নির্ধারণ করে কোন URL-এ কোন View কল হবে। এই অধ্যায়ে আমরা urls.py-এর প্রতিটি অংশ, প্রতিটি ফাংশন, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• urls.py কী এবং কেন এটি দরকার
• urlpatterns
• path() ফাংশন
• re_path() ফাংশন
• include() ফাংশন
• URL Parameters (String, Integer, Slug, UUID, Path)
• URL নামকরণ (Naming)
• URL Namespace
• URL Reverse
• Custom Path Converters
• urls.py-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩৭.১ urls.py কী?

৩৭.১.১ urls.py-এর সংজ্ঞা

urls.py হলো Django Project-এর URL Configuration (ইউআরএল কনফিগারেশন) ফাইল। এটি URL Dispatcher-এর অংশ যা নির্ধারণ করে কোন URL-এ কোন View ফাংশন বা ক্লাস কল হবে।

সহজ ভাষায়: urls.py হলো একটি ঠিকানা বই (Address Book) যা বলে—কোন URL-এ গেলে কোন পেজ দেখাবে।

৩৭.১.2 urls.py-এর সাদৃশ্য (Analogy)

urls.py বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি হোটেল-এ আছেন। প্রতিটি রুমের একটি নম্বর আছে (URL)। হোটেলের রিসেপশনে একটি লিস্ট আছে যা বলে—কোন রুম নম্বরে কোন অতিথি আছেন (View)।

urls.py ঠিক তেমনই—এটি URL এবং View-এর মধ্যে সম্পর্ক স্থাপন করে।

৩৭.১.3 urls.py-এর গুরুত্ব

দিক গুরুত্ব
Routing URL-এ View ম্যাপিং
Clean URLs সুন্দর ও অর্থপূর্ণ URL
Modularity Apps-এর আলাদা URL
Reusability URL প্যাটার্ন পুনরায় ব্যবহার

---

৩৭.2 urls.py-এর কাঠামো

৩৭.২.১ প্রোজেক্টের urls.py

```python
# myproject/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('blog.urls')),
    path('accounts/', include('accounts.urls')),
]
```

৩৭.২.2 অ্যাপের urls.py

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'

urlpatterns = [
    path('', views.post_list, name='post_list'),
    path('<int:post_id>/', views.post_detail, name='post_detail'),
    path('create/', views.post_create, name='post_create'),
    path('<int:post_id>/edit/', views.post_edit, name='post_edit'),
    path('<int:post_id>/delete/', views.post_delete, name='post_delete'),
]
```

---

৩৭.3 urlpatterns

৩৭.৩.১ urlpatterns-এর সংজ্ঞা

urlpatterns হলো একটি লিস্ট (List) যা সব URL Patterns ধারণ করে।

```python
urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
]
```

৩৭.৩.2 urlpatterns-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: urlpatterns = [...]
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL patterns-এর তালিকা তৈরি করার জন্য, যাতে Django জানে কোন URL-এ কোন View কল করতে হবে।

⚙️ এই লাইন কী করে (What this line does):
URL patterns-এর লিস্ট তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django জানত না কোন URL-এ কোন View কল করতে হবে।

───────────
Word 1: urlpatterns
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Patterns
উদ্দেশ্য: URL routing-এর জন্য patterns সংরক্ষণের জন্য
Grammar: লিস্ট ভেরিয়েবল (নাম অবশ্যই urlpatterns হতে হবে)

───────────
Word 2: =
━━━━━━━━━━━━━━━
অর্থ: অ্যাসাইনমেন্ট অপারেটর

───────────
Word 3: [...]
━━━━━━━━━━━━━━━
অর্থ: লিস্ট
উদ্দেশ্য: URL patterns সংরক্ষণের জন্য

---

৩৭.4 path() ফাংশন

৩৭.৪.১ path() ফাংশন-এর সিনট্যাক্স

```python
path(route, view, kwargs=None, name=None)
```

৩৭.৪.2 path() ফাংশন-এর প্যারামিটার

প্যারামিটার টাইপ কাজ
route str URL প্যাটার্ন
view callable View ফাংশন বা ক্লাস
kwargs dict অতিরিক্ত আর্গুমেন্ট
name str URL-এর নাম

৩৭.৪.3 path() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('admin/', admin.site.urls)
──────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Admin URL কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
admin/ URL-এ admin site-এর URLs ম্যাপ করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Admin Panel কাজ করত না।

🧠 Internal Django Behaviour:

1. path() ফাংশন একটি URLPattern অবজেক্ট তৈরি করে
2. Django URL resolver এই pattern ম্যাচ করে
3. ম্যাচ পেলে সংশ্লিষ্ট view কল হয়

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য
Grammar: path(route, view, kwargs=None, name=None)

───────────
Word 2: 'admin/'
━━━━━━━━━━━━━━━━━
অর্থ: URL Route
উদ্দেশ্য: কোন URL-এ ম্যাপ হবে তা নির্ধারণ করে
Grammar: স্ট্রিং, স্ল্যাশ দিয়ে শেষ

───────────
Word 3: admin.site.urls
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Admin URLs
উদ্দেশ্য: Admin site-এর URL configuration
Grammar: admin.site.urls সব admin URLs ধারণ করে

৩৭.৪.4 path() ফাংশন-এর উদাহরণ

```python
from django.urls import path
from . import views

urlpatterns = [
    # Basic
    path('', views.home, name='home'),
    
    # With parameter
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),
    
    # With multiple parameters
    path('blog/<int:year>/<int:month>/', views.archive, name='archive'),
    
    # With string parameter
    path('user/<str:username>/', views.user_profile, name='user_profile'),
    
    # With slug
    path('category/<slug:category_slug>/', views.category, name='category'),
    
    # With UUID
    path('order/<uuid:order_id>/', views.order_detail, name='order_detail'),
    
    # With path (includes slashes)
    path('files/<path:file_path>/', views.file_view, name='file_view'),
]
```

---

৩৭.5 re_path() ফাংশন

৩৭.৫.১ re_path() ফাংশন-এর সিনট্যাক্স

```python
re_path(route, view, kwargs=None, name=None)
```

৩৭.৫.2 re_path() ফাংশন-এর উদাহরণ

```python
from django.urls import re_path
from . import views

urlpatterns = [
    # Regex pattern
    re_path(r'^blog/(?P<post_id>\d+)/$', views.post_detail, name='post_detail'),
    
    # Year pattern (4 digits)
    re_path(r'^archive/(?P<year>[0-9]{4})/$', views.archive, name='archive'),
    
    # Slug pattern
    re_path(r'^category/(?P<slug>[-\w]+)/$', views.category, name='category'),
]
```

৩৭.৫.3 re_path() vs path()

দিক path() re_path()
Pattern Simple path Regular Expression
Readability বেশি কম
Flexibility কম বেশি
Use Case সাধারণ URL জটিল URL

---

৩৭.6 include() ফাংশন

৩৭.৬.১ include() ফাংশন-এর সিনট্যাক্স

```python
include(module, namespace=None)
```

৩৭.৬.2 include() ফাংশন-এর উদাহরণ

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

৩৭.৬.3 include() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('blog/', include('blog.urls'))
─────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
অ্যাপের URLs অন্তর্ভুক্ত করার জন্য, যাতে Project-এর urls.py ছোট এবং সংগঠিত থাকে।

⚙️ এই লাইন কী করে (What this line does):
blog/ দিয়ে শুরু হওয়া সব URL blog.urls-এ পাঠায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
অ্যাপের URLs Project-এর urls.py-তে লিখতে হতো (বড় ও জটিল হতো)।

───────────
Word 1: include
━━━━━━━━━━━━━━━━
অর্থ: অন্তর্ভুক্ত করা
উদ্দেশ্য: অন্য urls.py ফাইল অন্তর্ভুক্ত করার জন্য
Grammar: include('app_name.urls')

───────────
Word 2: 'blog.urls'
━━━━━━━━━━━━━━━━━━━
অর্থ: URLs module
উদ্দেশ্য: blog/urls.py ফাইল নির্দেশ করে

---

৩৭.7 URL Parameters (Path Converters)

৩৭.৭.১ String Converter

```python
path('user/<str:username>/', views.user_profile)
# /user/john_doe/ → username='john_doe'
```

৩৭.৭.২ Integer Converter

```python
path('post/<int:post_id>/', views.post_detail)
# /post/123/ → post_id=123
```

৩৭.৭.৩ Slug Converter

```python
path('category/<slug:category_slug>/', views.category)
# /category/django-tutorial/ → category_slug='django-tutorial'
```

৩৭.৭.৪ UUID Converter

```python
path('order/<uuid:order_id>/', views.order_detail)
# /order/123e4567-e89b-12d3-a456-426614174000/ → order_id=UUID
```

৩৭.৭.৫ Path Converter

```python
path('files/<path:file_path>/', views.file_view)
# /files/folder/subfolder/file.txt/ → file_path='folder/subfolder/file.txt'
```

৩৭.৭.৬ Path Converters-এর তালিকা

Converter বিবরণ উদাহরণ
str যেকোনো স্ট্রিং (ডিফল্ট) <str:name>
int পূর্ণসংখ্যা <int:age>
slug অক্ষর, সংখ্যা, হাইফেন, আন্ডারস্কোর <slug:slug>
uuid UUID ফরম্যাট <uuid:user_id>
path যেকোনো পাথ (স্ল্যাশ সহ) <path:file_path>

---

৩৭.8 URL নামকরণ (Naming)

৩৭.৮.১ URL নামকরণ কেন দরকার?

URL নামকরণ (Naming) দরকার কারণ:

১. হার্ডকোড এড়ানো: URL পরিবর্তন করলে টেমপ্লেটে পরিবর্তন করতে হয় না।

২. রিভার্স রেজলভিং: নাম দিয়ে URL তৈরি করা যায়।

৩. রিডেবিলিটি: নাম পড়ে URL বোঝা যায়।

৩৭.৮.2 URL নামকরণ-এর উদাহরণ

```python
# urls.py
urlpatterns = [
    path('', views.home, name='home'),
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),
    path('blog/create/', views.post_create, name='post_create'),
]

# Template
<a href="{% url 'home' %}">Home</a>
<a href="{% url 'post_detail' post_id=123 %}">Post 123</a>

# View
from django.urls import reverse
url = reverse('home')
url = reverse('post_detail', kwargs={'post_id': 123})
```

---

৩৭.9 URL Namespace

৩৭.৯.১ Namespace কেন দরকার?

Namespace দরকার কারণ:

১. নামের সংঘর্ষ এড়ানো: একই নামের URL বিভিন্ন App-এ থাকতে পারে।

২. অর্গানাইজেশন: App অনুযায়ী URL গ্রুপ করা।

৩. রিভার্স রেজলভিং: app_name:url_name ফরম্যাট ব্যবহার।

৩৭.৯.2 App Namespace

```python
# blog/urls.py
app_name = 'blog'

urlpatterns = [
    path('', views.post_list, name='post_list'),
    path('<int:post_id>/', views.post_detail, name='post_detail'),
]

# Template
<a href="{% url 'blog:post_list' %}">Blog Home</a>
<a href="{% url 'blog:post_detail' post_id=123 %}">Post 123</a>

# View
from django.urls import reverse
url = reverse('blog:post_list')
url = reverse('blog:post_detail', kwargs={'post_id': 123})
```

৩৭.৯.3 Instance Namespace

```python
# urls.py
urlpatterns = [
    path('blog/', include('blog.urls', namespace='blog')),
    path('news/', include('blog.urls', namespace='news')),
]

# Template
<a href="{% url 'blog:post_list' %}">Blog</a>
<a href="{% url 'news:post_list' %}">News</a>
```

---

৩৭.10 URL Reverse

৩৭.১০.১ reverse() ফাংশন

```python
from django.urls import reverse

# Basic
url = reverse('home')  # '/'

# With parameters
url = reverse('post_detail', kwargs={'post_id': 123})  # '/blog/123/'

# With namespace
url = reverse('blog:post_list')  # '/blog/'

# With args
url = reverse('post_detail', args=[123])  # '/blog/123/'
```

৩৭.১০.2 redirect() ফাংশন

```python
from django.shortcuts import redirect

# Redirect to URL name
return redirect('home')

# Redirect with parameters
return redirect('post_detail', post_id=123)

# Redirect to URL
return redirect('/blog/123/')
```

---

৩৭.11 Custom Path Converters

৩৭.১১.১ Custom Converter তৈরি

```python
# converters.py
class FourDigitYearConverter:
    regex = '[0-9]{4}'
    
    def to_python(self, value):
        return int(value)
    
    def to_url(self, value):
        return f"{value:04d}"

# urls.py
from django.urls import path, register_converter
from . import converters

register_converter(converters.FourDigitYearConverter, 'yyyy')

urlpatterns = [
    path('archive/<yyyy:year>/', views.archive, name='archive'),
]
```

৩৭.১১.2 Custom Converter-এর উদাহরণ

```python
# converters.py
class UsernameConverter:
    regex = '[a-zA-Z0-9_]{3,20}'
    
    def to_python(self, value):
        return value.lower()
    
    def to_url(self, value):
        return value.lower()

class SlugConverter:
    regex = '[-\w]+'
    
    def to_python(self, value):
        return value
    
    def to_url(self, value):
        return value

# urls.py
register_converter(UsernameConverter, 'username')
register_converter(SlugConverter, 'slug')

urlpatterns = [
    path('user/<username:username>/', views.user_profile, name='user_profile'),
    path('post/<slug:slug>/', views.post_detail, name='post_detail'),
]
```

---

৩৭.12 urls.py-এর ব্যবহারিক উদাহরণ

৩৭.১২.১ ব্লগ অ্যাপের URL

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'

urlpatterns = [
    # Post list
    path('', views.PostListView.as_view(), name='list'),
    
    # Post detail
    path('<int:pk>/', views.PostDetailView.as_view(), name='detail'),
    
    # Post create
    path('create/', views.PostCreateView.as_view(), name='create'),
    
    # Post update
    path('<int:pk>/edit/', views.PostUpdateView.as_view(), name='update'),
    
    # Post delete
    path('<int:pk>/delete/', views.PostDeleteView.as_view(), name='delete'),
    
    # Category
    path('category/<slug:slug>/', views.CategoryView.as_view(), name='category'),
    
    # Tag
    path('tag/<slug:slug>/', views.TagView.as_view(), name='tag'),
    
    # Archive by year/month
    path('archive/<int:year>/<int:month>/', views.ArchiveView.as_view(), name='archive'),
]
```

৩৭.১২.2 API অ্যাপের URL

```python
# api/urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from . import views

router = DefaultRouter()
router.register('posts', views.PostViewSet)
router.register('comments', views.CommentViewSet)

urlpatterns = [
    path('', include(router.urls)),
    path('auth/', include('rest_framework.urls')),
]
```

৩৭.১২.3 প্রোজেক্টের URL

```python
# myproject/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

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

# Media files (development)
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
    urlpatterns += static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)
```

---

───────────

📝 সারাংশ (Summary)

· urls.py URL routing কনফিগারেশন ফাইল
· urlpatterns URL patterns-এর লিস্ট
· path() URL pattern তৈরি করে
· re_path() Regex URL pattern তৈরি করে
· include() অন্য urls.py অন্তর্ভুক্ত করে
· Path Converters: str, int, slug, uuid, path
· URL নামকরণ: URL-এর নাম দেওয়া যায়
· URL Namespace: App-wise URL গ্রুপ করা
· reverse() নাম থেকে URL তৈরি করে
· Custom Path Converters নিজের converter তৈরি করা যায়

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
path('blog/<int:post_id>/', views.post_detail, name='post_detail')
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

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: URL এক্সপ্লোরার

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

Skillion Project-এ urls.py:

```python
# skillion/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # Admin
    path('admin/', admin.site.urls),
    
    # Home
    path('', include('home.urls')),
    
    # Courses
    path('courses/', include('courses.urls')),
    
    # Accounts
    path('accounts/', include('accounts.urls')),
    
    # Payments
    path('payments/', include('payments.urls')),
    
    # Certificates
    path('certificates/', include('certificates.urls')),
    
    # API
    path('api/', include('api.urls')),
    
    # Third-party
    path('ckeditor/', include('ckeditor_uploader.urls')),
    path('__debug__/', include('debug_toolbar.urls')),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

```python
# courses/urls.py
from django.urls import path
from . import views

app_name = 'courses'

urlpatterns = [
    # Course list
    path('', views.CourseListView.as_view(), name='list'),
    
    # Course detail
    path('<int:pk>/', views.CourseDetailView.as_view(), name='detail'),
    
    # Course create
    path('create/', views.CourseCreateView.as_view(), name='create'),
    
    # Course update
    path('<int:pk>/edit/', views.CourseUpdateView.as_view(), name='update'),
    
    # Course delete
    path('<int:pk>/delete/', views.CourseDeleteView.as_view(), name='delete'),
    
    # Enroll
    path('<int:pk>/enroll/', views.enroll_course, name='enroll'),
    
    # Progress
    path('<int:pk>/progress/', views.course_progress, name='progress'),
    
    # Category
    path('category/<slug:slug>/', views.CategoryView.as_view(), name='category'),
]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: urls.py কী কাজ করে?

উত্তর: urls.py URL routing করে। এটি নির্ধারণ করে কোন URL-এ কোন View কল হবে।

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
অধ্যায় ৩৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 37 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই