অধ্যায় ৬৮: URL Namespaces

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে URL Regex সম্পর্কে বিস্তারিত জানলাম। এখন URL Namespaces (ইউআরএল নেমস্পেস) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। URL Namespaces হলো Django-র একটি গুরুত্বপূর্ণ ফিচার যা URL নামের সংঘর্ষ (Name Collision) এড়াতে এবং অ্যাপ-ভিত্তিক (App-based) URL সংগঠিত করতে সাহায্য করে। এই অধ্যায়ে আমরা URL Namespaces-এর প্রতিটি দিক, প্রতিটি সিনট্যাক্স, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• URL Namespace কী এবং কেন এটি দরকার
• App Namespace
• Instance Namespace
• Nested Namespace
• URL Reverse with Namespace
• Template-এ Namespace ব্যবহার
• View-এ Namespace ব্যবহার
• Namespace-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬৮.১ URL Namespace কী?

৬৮.১.১ URL Namespace-এর সংজ্ঞা

URL Namespace (ইউআরএল নেমস্পেস) হলো Django-র একটি বৈশিষ্ট্য যা URL নামগুলিকে গ্রুপ (Group) করে এবং নামের সংঘর্ষ (Name Collision) এড়ায়। এটি app_name এবং namespace প্যারামিটার ব্যবহার করে।

সহজ ভাষায়: URL Namespace হলো URL-এর উপাধি (Surname)—যেমন "blog:list" এবং "shop:list" আলাদা করে দেয়।

৬৮.১.2 URL Namespace-এর সাদৃশ্য (Analogy)

URL Namespace বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার ক্লাসে দুজন "জন" আছে—জন স্মিথ এবং জন ডো। আপনি যখন "জন" ডাকেন, কে আসবে? আপনি পুরো নাম ব্যবহার করেন—"জন স্মিথ" বা "জন ডো"।

URL Namespace ঠিক তেমনই—blog:list এবং shop:list আলাদা করে দেয়।

৬৮.১.3 URL Namespace-এর প্রকারভেদ

```
URL Namespaces
│
├── App Namespace
│   └── (app_name = 'blog')
│
├── Instance Namespace
│   └── (namespace='blog')
│
└── Nested Namespace
    └── (app_name + namespace)
```

৬৮.১.4 URL Namespace-এর প্রয়োজনীয়তা

সমস্যা সমাধান
একই নামের URL Namespace আলাদা করে
নামের সংঘর্ষ app_name:url_name
অ্যাপ পুনরায় ব্যবহার Instance Namespace
URL সংগঠন অ্যাপ-ভিত্তিক গ্রুপিং

---

৬৮.2 App Namespace

৬৮.২.১ App Namespace কী?

App Namespace হলো অ্যাপ-লেভেল Namespace যা app_name ভেরিয়েবল দিয়ে নির্ধারণ করা হয়।

```python
# blog/urls.py
from django.urls import path
from . import views

app_name = 'blog'  # App Namespace

urlpatterns = [
    path('', views.post_list, name='list'),
    path('<int:pk>/', views.post_detail, name='detail'),
    path('create/', views.post_create, name='create'),
]
```

```python
# shop/urls.py
from django.urls import path
from . import views

app_name = 'shop'  # App Namespace

urlpatterns = [
    path('', views.product_list, name='list'),
    path('<int:pk>/', views.product_detail, name='detail'),
    path('create/', views.product_create, name='create'),
]
```

৬৮.২.2 App Namespace-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: app_name = 'blog'
───────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
App Namespace সেট করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
blog Namespace তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
URL নামের সংঘর্ষ হতো।

───────────
Word 1: app_name
━━━━━━━━━━━━━━━━━
অর্থ: App Name
উদ্দেশ্য: App Namespace নির্ধারণ করে
Grammar: app_name = 'app_name'

───────────
Line: path('', views.post_list, name='list')
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Pattern তৈরি করার জন্য।

───────────
Word 1: name='list'
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: URL-এর নাম
Full Name: blog:list

───────────
Usage:

```html
<!-- Template -->
<a href="{% url 'blog:list' %}">Blog</a>
<a href="{% url 'shop:list' %}">Shop</a>
```

```python
# View
from django.urls import reverse
blog_url = reverse('blog:list')  # '/blog/'
shop_url = reverse('shop:list')  # '/shop/'
```

---

৬৮.3 Instance Namespace

৬৮.৩.১ Instance Namespace কী?

Instance Namespace হলো include()-এ namespace প্যারামিটার দিয়ে নির্ধারণ করা হয়। এটি একই অ্যাপের একাধিক ইনস্ট্যান্স আলাদা করতে সাহায্য করে।

```python
# urls.py
from django.urls import path, include

urlpatterns = [
    # Same app, different instances
    path('blog/', include('blog.urls', namespace='blog')),
    path('news/', include('blog.urls', namespace='news')),
]
```

৬৮.৩.২ Instance Namespace-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('blog/', include('blog.urls', namespace='blog'))
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Instance Namespace সেট করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
blog Instance Namespace তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
একই অ্যাপের একাধিক ইনস্ট্যান্স আলাদা করা যেত না।

───────────
Word 1: namespace='blog'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Instance Namespace
উদ্দেশ্য: Instance Namespace নির্ধারণ করে

───────────
Line: path('news/', include('blog.urls', namespace='news'))
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
আরেকটি Instance Namespace তৈরি করার জন্য।

───────────
Usage:

```html
<!-- Template -->
<a href="{% url 'blog:list' %}">Blog</a>
<a href="{% url 'news:list' %}">News</a>
```

```python
# View
from django.urls import reverse
blog_url = reverse('blog:list')  # '/blog/'
news_url = reverse('news:list')  # '/news/'
```

৬৮.৩.3 App Namespace vs Instance Namespace

দিক App Namespace Instance Namespace
Location অ্যাপের urls.py-তে Project-এর urls.py-তে
Variable app_name namespace
Purpose অ্যাপ শনাক্তকরণ Instance শনাক্তকরণ
Example app_name = 'blog' namespace='blog'

---

৬৮.4 Nested Namespace

৬৮.৪.১ Nested Namespace কী?

Nested Namespace হলো একাধিক স্তরের Namespace। এটি app_name এবং namespace একসাথে ব্যবহার করে।

```python
# blog/urls.py
app_name = 'blog'

urlpatterns = [
    path('', views.post_list, name='list'),
    path('<int:pk>/', views.post_detail, name='detail'),
    path('comments/', include('comments.urls', namespace='comments')),
]
```

```python
# comments/urls.py
app_name = 'comments'

urlpatterns = [
    path('', views.comment_list, name='list'),
    path('<int:pk>/', views.comment_detail, name='detail'),
]
```

```python
# urls.py
urlpatterns = [
    path('blog/', include('blog.urls', namespace='blog')),
]
```

৬৮.৪.২ Nested Namespace-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('comments/', include('comments.urls', namespace='comments'))
────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Nested Namespace তৈরি করার জন্য।

───────────
Usage:

```html
<!-- Template -->
<a href="{% url 'blog:list' %}">Blog</a>
<a href="{% url 'blog:comments:list' %}">Blog Comments</a>
```

```python
# View
blog_url = reverse('blog:list')  # '/blog/'
comments_url = reverse('blog:comments:list')  # '/blog/comments/'
```

---

৬৮.5 URL Reverse with Namespace

৬৮.৫.১ reverse() with Namespace

```python
from django.urls import reverse

# Basic reverse
url = reverse('blog:list')  # '/blog/'

# With parameters
url = reverse('blog:detail', kwargs={'pk': 123})  # '/blog/123/'

# With nested namespace
url = reverse('blog:comments:detail', kwargs={'pk': 456})  # '/blog/comments/456/'

# With args
url = reverse('blog:detail', args=[123])  # '/blog/123/'

# With current app
url = reverse('list')  # Uses current app namespace
```

৬৮.৫.2 redirect() with Namespace

```python
from django.shortcuts import redirect

# Redirect to namespace URL
return redirect('blog:list')

# Redirect with parameters
return redirect('blog:detail', pk=123)

# Redirect with args
return redirect('blog:detail', 123)

# Redirect with nested namespace
return redirect('blog:comments:list')
```

---

৬৮.6 Template-এ Namespace ব্যবহার

৬৮.৬.১ {% url %} with Namespace

```html
<!-- Basic namespace URL -->
<a href="{% url 'blog:list' %}">Blog</a>
<a href="{% url 'shop:list' %}">Shop</a>

<!-- With parameters -->
<a href="{% url 'blog:detail' pk=123 %}">Post 123</a>
<a href="{% url 'blog:detail' post.id %}">Post Detail</a>

<!-- With nested namespace -->
<a href="{% url 'blog:comments:list' %}">Comments</a>
<a href="{% url 'blog:comments:detail' comment.id %}">Comment Detail</a>

<!-- With current namespace -->
<a href="{% url 'list' %}">List</a>

<!-- With variable namespace -->
<a href="{% url namespace|add:':list' %}">List</a>
```

৬৮.৬.২ Template-এ Namespace-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: <a href="{% url 'blog:list' %}">Blog</a>
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Namespace সহ URL তৈরি করার জন্য।

───────────
Word 1: blog:list
━━━━━━━━━━━━━━━━━
অর্থ: Namespaced URL
উদ্দেশ্য: blog Namespace-এর list URL
Grammar: namespace:url_name

───────────
Line: <a href="{% url 'blog:detail' pk=123 %}">Post 123</a>
───────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Namespace এবং Parameter সহ URL।

───────────
Word 1: pk=123
━━━━━━━━━━━━━━━
অর্থ: URL Parameter
উদ্দেশ্য: View-এ Parameter পাঠানোর জন্য

───────────
Line: <a href="{% url 'blog:comments:detail' comment.id %}">Comment</a>
───────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Nested Namespace সহ URL।

───────────
Word 1: blog:comments:detail
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Nested Namespace
উদ্দেশ্য: Nested Namespace URL

---

৬৮.7 View-এ Namespace ব্যবহার

৬৮.৭.১ reverse() in Views

```python
from django.urls import reverse
from django.shortcuts import redirect, render

def blog_list(request):
    # Get URL with namespace
    home_url = reverse('blog:home')
    detail_url = reverse('blog:detail', kwargs={'pk': 123})
    
    # Redirect with namespace
    return redirect('blog:list')

def post_detail(request, pk):
    # Redirect with parameters
    return redirect('blog:detail', pk=pk)

def comment_list(request):
    # Nested namespace
    return redirect('blog:comments:list')
```

৬৮.৭.2 resolve() with Namespace

```python
from django.urls import resolve

def current_url_info(request):
    # Get current URL info
    match = resolve(request.path)
    
    # Get namespace
    namespace = match.namespace
    app_name = match.app_name
    url_name = match.url_name
    
    return render(request, 'url_info.html', {
        'namespace': namespace,
        'app_name': app_name,
        'url_name': url_name,
    })
```

---

৬৮.8 Namespace-এর ব্যবহারিক উদাহরণ

৬৮.৮.১ Complete Blog with Namespace

```python
# blog/urls.py
from django.urls import path, include
from . import views

app_name = 'blog'

urlpatterns = [
    # Posts
    path('', views.PostListView.as_view(), name='list'),
    path('create/', views.PostCreateView.as_view(), name='create'),
    path('<int:pk>/', views.PostDetailView.as_view(), name='detail'),
    path('<int:pk>/edit/', views.PostUpdateView.as_view(), name='update'),
    path('<int:pk>/delete/', views.PostDeleteView.as_view(), name='delete'),
    
    # Comments (nested namespace)
    path('comments/', include('comments.urls', namespace='comments')),
    
    # Categories
    path('categories/', include('categories.urls', namespace='categories')),
]
```

```python
# comments/urls.py
from django.urls import path
from . import views

app_name = 'comments'

urlpatterns = [
    path('', views.CommentListView.as_view(), name='list'),
    path('create/', views.CommentCreateView.as_view(), name='create'),
    path('<int:pk>/', views.CommentDetailView.as_view(), name='detail'),
]
```

```python
# categories/urls.py
from django.urls import path
from . import views

app_name = 'categories'

urlpatterns = [
    path('', views.CategoryListView.as_view(), name='list'),
    path('<slug:slug>/', views.CategoryDetailView.as_view(), name='detail'),
]
```

```python
# urls.py
from django.urls import path, include

urlpatterns = [
    path('blog/', include('blog.urls', namespace='blog')),
    path('shop/', include('shop.urls', namespace='shop')),
    path('admin/', admin.site.urls),
]
```

৬৮.৮.2 Template Usage

```html
<!-- blog/list.html -->
{% extends 'base.html' %}

{% block content %}
    <h1>Blog Posts</h1>
    
    <a href="{% url 'blog:create' %}">Create Post</a>
    
    <ul>
        {% for post in posts %}
            <li>
                <a href="{% url 'blog:detail' pk=post.pk %}">{{ post.title }}</a>
                <a href="{% url 'blog:update' pk=post.pk %}">Edit</a>
                <a href="{% url 'blog:delete' pk=post.pk %}">Delete</a>
                <a href="{% url 'blog:comments:list' %}">Comments</a>
            </li>
        {% endfor %}
    </ul>
    
    <a href="{% url 'blog:categories:list' %}">Categories</a>
{% endblock %}
```

৬৮.৮.3 View Usage

```python
# views.py
from django.urls import reverse
from django.shortcuts import redirect

def blog_home(request):
    # Using namespace
    list_url = reverse('blog:list')
    create_url = reverse('blog:create')
    detail_url = reverse('blog:detail', kwargs={'pk': 123})
    
    # Redirect with namespace
    return redirect('blog:list')

def create_success(request, pk):
    # Redirect to detail
    return redirect('blog:detail', pk=pk)

def comment_redirect(request):
    # Nested namespace
    return redirect('blog:comments:list')
```

---

───────────

📝 সারাংশ (Summary)

· URL Namespace URL নামের সংঘর্ষ এড়ায়
· App Namespace app_name দিয়ে নির্ধারণ করা হয়
· Instance Namespace namespace দিয়ে নির্ধারণ করা হয়
· Nested Namespace একাধিক স্তরের Namespace
· reverse() Namespace সহ URL তৈরি করে
· {% url %} Template-এ Namespace ব্যবহার করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
app_name ভুলে যাওয়া urls.py-তে app_name সেট করুন
namespace ভুলে যাওয়া include()-এ namespace দিন
Nested Namespace ভুল সঠিক সিনট্যাক্স ব্যবহার করুন
reverse() ভুল namespace:url_name ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. app_name সেট করুন: সব অ্যাপের urls.py-তে app_name সেট করুন।

```python
app_name = 'blog'
```

২. namespace ব্যবহার করুন: include()-এ namespace ব্যবহার করুন।

```python
path('blog/', include('blog.urls', namespace='blog'))
```

৩. Nested Namespace ব্যবহার করুন: সম্পর্কিত URLs গ্রুপ করতে।

```python
path('comments/', include('comments.urls', namespace='comments'))
```

---

🏋️ ব্যায়াম (Exercises)

১. app_name ব্যবহার করে App Namespace তৈরি করুন।

২. namespace ব্যবহার করে Instance Namespace তৈরি করুন।

৩. Nested Namespace তৈরি করুন।

৪. reverse() ব্যবহার করে Namespace URL তৈরি করুন।

৫. Template-এ {% url %} ব্যবহার করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Namespace Demo

```python
# blog/urls.py
app_name = 'blog'

urlpatterns = [
    path('', views.list, name='list'),
    path('create/', views.create, name='create'),
    path('<int:pk>/', views.detail, name='detail'),
]

# shop/urls.py
app_name = 'shop'

urlpatterns = [
    path('', views.list, name='list'),
    path('create/', views.create, name='create'),
    path('<int:pk>/', views.detail, name='detail'),
]

# comments/urls.py
app_name = 'comments'

urlpatterns = [
    path('', views.list, name='list'),
    path('create/', views.create, name='create'),
    path('<int:pk>/', views.detail, name='detail'),
]

# urls.py
urlpatterns = [
    path('blog/', include('blog.urls', namespace='blog')),
    path('shop/', include('shop.urls', namespace='shop')),
    path('blog/comments/', include('comments.urls', namespace='comments')),
]

# Template
<a href="{% url 'blog:list' %}">Blog List</a>
<a href="{% url 'shop:list' %}">Shop List</a>
<a href="{% url 'blog:comments:list' %}">Blog Comments</a>
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ URL Namespaces:

```python
# skillion/urls.py
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('courses/', include('courses.urls', namespace='courses')),
    path('accounts/', include('accounts.urls', namespace='accounts')),
    path('payments/', include('payments.urls', namespace='payments')),
    path('api/', include('api.urls', namespace='api')),
]
```

```python
# courses/urls.py
app_name = 'courses'

urlpatterns = [
    path('', views.CourseListView.as_view(), name='list'),
    path('create/', views.CourseCreateView.as_view(), name='create'),
    path('<int:pk>/', views.CourseDetailView.as_view(), name='detail'),
    path('<int:pk>/edit/', views.CourseUpdateView.as_view(), name='update'),
    path('<int:pk>/delete/', views.CourseDeleteView.as_view(), name='delete'),
    path('<int:pk>/enroll/', views.enroll_course, name='enroll'),
    path('lessons/', include('lessons.urls', namespace='lessons')),
]
```

```python
# lessons/urls.py
app_name = 'lessons'

urlpatterns = [
    path('', views.LessonListView.as_view(), name='list'),
    path('create/', views.LessonCreateView.as_view(), name='create'),
    path('<int:pk>/', views.LessonDetailView.as_view(), name='detail'),
]
```

```html
<!-- Template -->
<a href="{% url 'courses:list' %}">Courses</a>
<a href="{% url 'courses:detail' pk=course.id %}">{{ course.title }}</a>
<a href="{% url 'courses:lessons:list' %}">Lessons</a>
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: URL Namespace কী?

উত্তর: URL Namespace হলো URL নামের সংঘর্ষ এড়ানোর একটি উপায়। এটি app_name এবং namespace ব্যবহার করে।

---

প্রশ্ন ২: App Namespace কী?

উত্তর: App Namespace হলো app_name ভেরিয়েবল দিয়ে নির্ধারণ করা হয়। এটি অ্যাপ-লেভেল Namespace।

---

প্রশ্ন ৩: Instance Namespace কী?

উত্তর: Instance Namespace হলো include()-এ namespace প্যারামিটার দিয়ে নির্ধারণ করা হয়। এটি একই অ্যাপের একাধিক ইনস্ট্যান্স আলাদা করে।

---

প্রশ্ন ৪: Nested Namespace কী?

উত্তর: Nested Namespace হলো একাধিক স্তরের Namespace। যেমন: blog:comments:list।

---

প্রশ্ন ৫: reverse() এ Namespace কীভাবে ব্যবহার করবেন?

উত্তর: reverse('namespace:url_name') ব্যবহার করে। যেমন: reverse('blog:list')।

---

প্রশ্ন ৬: Template-এ Namespace কীভাবে ব্যবহার করবেন?

উত্তর: {% url 'namespace:url_name' %} ব্যবহার করে। যেমন: {% url 'blog:list' %}।

---

প্রশ্ন ৭: Namespace-এর প্রয়োজনীয়তা কী?

উত্তর: URL নামের সংঘর্ষ এড়ানো, অ্যাপ-ভিত্তিক URL সংগঠিত করা, এবং URL পুনরায় ব্যবহারযোগ্য করা।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 68 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই