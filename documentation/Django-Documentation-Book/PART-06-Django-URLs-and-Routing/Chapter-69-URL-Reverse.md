অধ্যায় ৬৯: URL Reverse

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে URL Namespaces সম্পর্কে বিস্তারিত জানলাম। এখন URL Reverse (ইউআরএল রিভার্স) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। URL Reverse হলো Django-র একটি গুরুত্বপূর্ণ ফিচার যা URL নাম (URL Name) থেকে URL পাথ (URL Path) তৈরি করে। এই অধ্যায়ে আমরা URL Reverse-এর প্রতিটি দিক, প্রতিটি ফাংশন, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• URL Reverse কী এবং কেন এটি দরকার
• reverse() ফাংশন
• reverse_lazy() ফাংশন
• redirect() ফাংশন
• URL Reverse with Parameters
• URL Reverse with Namespace
• URL Reverse in Templates
• URL Reverse in Models
• URL Reverse-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬৯.১ URL Reverse কী?

৬৯.১.১ URL Reverse-এর সংজ্ঞা

URL Reverse (ইউআরএল রিভার্স) হলো Django-র একটি বৈশিষ্ট্য যা URL নাম (URL Name) থেকে URL পাথ (URL Path) তৈরি করে। এটি reverse() ফাংশন ব্যবহার করে।

সহজ ভাষায়: URL Reverse হলো নাম থেকে ঠিকানা বের করার প্রক্রিয়া—যেমন "home" নাম থেকে "/" পাথ তৈরি করা।

৬৯.১.2 URL Reverse-এর সাদৃশ্য (Analogy)

URL Reverse বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি ফোনবুক আছে। আপনি নাম (URL Name) দিয়ে ফোন নম্বর (URL Path) খুঁজে পান। যেমন: "জন" → "০১৭১২৩৪৫৬৭৮"।

URL Reverse ঠিক তেমনই—URL Name থেকে URL Path তৈরি করে।

৬৯.১.3 URL Reverse-এর প্রয়োজনীয়তা

সুবিধা বিবরণ
DRY URL এক জায়গায় সংজ্ঞায়িত
Flexibility URL পরিবর্তন করলে স্বয়ংক্রিয় আপডেট
Readability নাম ব্যবহার করে URL বোঝা যায়
Maintainability URL রক্ষণাবেক্ষণ সহজ

৬৯.১.4 URL Reverse Flow

```
URL Name → reverse() → URL Path
   ↓           ↓           ↓
'home'    →   '/' 
'detail'  →   '/blog/123/'
'list'    →   '/blog/'
```

---

৬৯.2 reverse() ফাংশন

৬৯.২.১ reverse() Syntax

```python
reverse(viewname, urlconf=None, args=None, kwargs=None, current_app=None)
```

৬৯.২.2 reverse() Parameters

Parameter Type কাজ
viewname str URL নাম বা View পাথ
args list Positional Arguments
kwargs dict Keyword Arguments
current_app str বর্তমান অ্যাপ

৬৯.২.3 reverse() উদাহরণ

```python
from django.urls import reverse

# Basic
url = reverse('home')
# Output: '/'

# With args
url = reverse('post_detail', args=[123])
# Output: '/blog/123/'

# With kwargs
url = reverse('post_detail', kwargs={'pk': 123})
# Output: '/blog/123/'

# With namespace
url = reverse('blog:list')
# Output: '/blog/'

# With nested namespace
url = reverse('blog:comments:list')
# Output: '/blog/comments/'

# With query parameters
url = reverse('search') + '?q=python'
# Output: '/search/?q=python'
```

৬৯.২.4 reverse() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.urls import reverse
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
reverse() ফাংশন ইম্পোর্ট করার জন্য।

───────────
Word 1: reverse
━━━━━━━━━━━━━━━━
অর্থ: URL Reverse
উদ্দেশ্য: URL Name থেকে URL Path তৈরি করার জন্য

───────────
Line: url = reverse('home')
──────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
'home' নাম থেকে URL তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
'home' URL Name থেকে '/' Path তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
URL হার্ডকোড করতে হতো।

───────────
Word 1: reverse
━━━━━━━━━━━━━━━━
অর্থ: Reverse Function
উদ্দেশ্য: URL Reverse করার জন্য

───────────
Word 2: 'home'
━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: কোন URL তৈরি করতে হবে তা নির্ধারণ করে

───────────
Line: url = reverse('post_detail', args=[123])
──────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameters সহ URL তৈরি করার জন্য।

───────────
Word 1: args=[123]
━━━━━━━━━━━━━━━━━
অর্থ: Positional Arguments
উদ্দেশ্য: URL-এ Parameters পাঠানোর জন্য

───────────
Line: url = reverse('post_detail', kwargs={'pk': 123})
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Keyword Arguments সহ URL তৈরি করার জন্য।

───────────
Word 1: kwargs={'pk': 123}
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Keyword Arguments
উদ্দেশ্য: Named Parameters পাঠানোর জন্য

───────────
Line: url = reverse('blog:list')
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Namespace সহ URL তৈরি করার জন্য。

───────────
Word 1: blog:list
━━━━━━━━━━━━━━━━━
অর্থ: Namespaced URL
উদ্দেশ্য: blog Namespace-এর list URL

───────────
Line: url = reverse('search') + '?q=python'
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Query Parameters সহ URL তৈরি করার জন্য。

───────────
Word 1: + '?q=python'
━━━━━━━━━━━━━━━━━━━
অর্থ: Query String
উদ্দেশ্য: Query Parameters যোগ করার জন্য

---

৬৯.3 reverse_lazy() ফাংশন

৬৯.৩.১ reverse_lazy() কী?

reverse_lazy() হলো reverse()-এর একটি লেজি (Lazy) সংস্করণ। এটি Class Attributes-এ ব্যবহারের জন্য, যখন URL Reverse করার সময় Settings লোড না থাকে।

```python
from django.urls import reverse_lazy

class PostCreateView(CreateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('blog:list')  # Lazy evaluation

class PostDeleteView(DeleteView):
    model = Post
    template_name = 'blog/confirm_delete.html'
    success_url = reverse_lazy('blog:list')  # Lazy evaluation
```

৬৯.৩.2 reverse_lazy() vs reverse()

দিক reverse_lazy() reverse()
Evaluation Lazy (ব্যবহারের সময়) Eager (কলের সময়)
Use Case Class Attributes Function/View-এ
Import django.urls.reverse_lazy django.urls.reverse

৬৯.৩.3 reverse_lazy() উদাহরণ

```python
from django.urls import reverse_lazy
from django.views.generic import CreateView, UpdateView, DeleteView

class PostCreateView(CreateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('blog:list')  # ✅ Lazy

class PostUpdateView(UpdateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('blog:detail', kwargs={'pk': 1})  # ✅ Lazy

class PostDeleteView(DeleteView):
    model = Post
    template_name = 'blog/confirm_delete.html'
    success_url = reverse_lazy('blog:list')  # ✅ Lazy

# ❌ ভুল - reverse() Class Attribute-এ
class PostCreateView(CreateView):
    success_url = reverse('blog:list')  # ❌ Error

# ✅ সঠিক - reverse() Function-এ
def my_view(request):
    url = reverse('blog:list')  # ✅ OK
    return redirect(url)
```

৬৯.৩.4 reverse_lazy()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.urls import reverse_lazy
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
reverse_lazy() ফাংশন ইম্পোর্ট করার জন্য।

───────────
Word 1: reverse_lazy
━━━━━━━━━━━━━━━━━━━
অর্থ: Lazy Reverse
উদ্দেশ্য: Lazy URL Reverse করার জন্য

───────────
Line: success_url = reverse_lazy('blog:list')
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Class Attribute-এ Lazy URL Reverse করার জন্য।

───────────
Word 1: reverse_lazy
━━━━━━━━━━━━━━━━━━━
অর্থ: Lazy Reverse
উদ্দেশ্য: Class Load-এর সময় না, ব্যবহারের সময় Reverse করে

───────────
Word 2: 'blog:list'
━━━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: কোন URL তৈরি করতে হবে তা নির্ধারণ করে

---

৬৯.4 redirect() ফাংশন

৬৯.৪.১ redirect() Syntax

```python
redirect(to, *args, permanent=False, **kwargs)
```

৬৯.৪.২ redirect() উদাহরণ

```python
from django.shortcuts import redirect

# Redirect to URL name
return redirect('home')

# Redirect with parameters
return redirect('post_detail', pk=123)

# Redirect with args
return redirect('post_detail', 123)

# Redirect with namespace
return redirect('blog:list')

# Redirect to URL
return redirect('/blog/123/')

# Redirect to model
post = get_object_or_404(Post, pk=123)
return redirect(post)  # Uses get_absolute_url()

# Permanent redirect
return redirect('home', permanent=True)

# Redirect with query parameters
return redirect('search') + '?q=python'
```

৬৯.৪.3 redirect() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.shortcuts import redirect
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
redirect() ফাংশন ইম্পোর্ট করার জন্য।

───────────
Word 1: redirect
━━━━━━━━━━━━━━━━
অর্থ: Redirect
উদ্দেশ্য: URL-এ Redirect করার জন্য

───────────
Line: return redirect('home')
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Name দিয়ে Redirect করার জন্য।

───────────
Word 1: 'home'
━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: কোন URL-এ Redirect করতে হবে তা নির্ধারণ করে

───────────
Line: return redirect('post_detail', pk=123)
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameters সহ Redirect করার জন্য।

───────────
Line: return redirect(post)
──────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model Object দিয়ে Redirect করার জন্য।

───────────
Word 1: post
━━━━━━━━━━━━━━
অর্থ: Model Object
উদ্দেশ্য: Object-এর get_absolute_url() ব্যবহার করে Redirect

───────────
Line: return redirect('home', permanent=True)
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Permanent Redirect (301) করার জন্য।

───────────
Word 1: permanent=True
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Permanent Redirect
উদ্দেশ্য: 301 Status Code

---

৬৯.5 URL Reverse with Parameters

৬৯.৫.১ Positional Arguments

```python
# urls.py
path('blog/<int:pk>/', views.detail, name='detail')

# View
url = reverse('detail', args=[123])
# Output: '/blog/123/'

url = reverse('detail', args=[456])
# Output: '/blog/456/'
```

৬৯.৫.2 Keyword Arguments

```python
# urls.py
path('blog/<int:pk>/', views.detail, name='detail')
path('category/<slug:slug>/', views.category, name='category')

# View
url = reverse('detail', kwargs={'pk': 123})
# Output: '/blog/123/'

url = reverse('category', kwargs={'slug': 'python'})
# Output: '/category/python/'

# Multiple parameters
path('archive/<int:year>/<int:month>/', views.archive, name='archive')

url = reverse('archive', kwargs={'year': 2024, 'month': 1})
# Output: '/archive/2024/1/'
```

৬৯.৫.3 Mix of Args and Kwargs

```python
# urls.py
path('user/<str:username>/post/<int:post_id>/', views.user_post, name='user_post')

# View
url = reverse('user_post', args=['john'], kwargs={'post_id': 123})
# Output: '/user/john/post/123/'
```

---

৬৯.6 URL Reverse with Namespace

৬৯.৬.१ reverse() with Namespace

```python
# urls.py
path('blog/', include('blog.urls', namespace='blog'))

# blog/urls.py
app_name = 'blog'
urlpatterns = [
    path('', views.list, name='list'),
    path('<int:pk>/', views.detail, name='detail'),
]

# View
blog_url = reverse('blog:list')  # '/blog/'
detail_url = reverse('blog:detail', kwargs={'pk': 123})  # '/blog/123/'
```

৬৯.৬.२ reverse() with Nested Namespace

```python
# urls.py
path('blog/', include('blog.urls', namespace='blog'))

# blog/urls.py
app_name = 'blog'
urlpatterns = [
    path('comments/', include('comments.urls', namespace='comments')),
]

# comments/urls.py
app_name = 'comments'
urlpatterns = [
    path('', views.list, name='list'),
]

# View
url = reverse('blog:comments:list')  # '/blog/comments/'
```

---

৬৯.7 URL Reverse in Templates

৬৯.৭.१ {% url %} Tag

```html
<!-- Basic -->
<a href="{% url 'home' %}">Home</a>

<!-- With parameters -->
<a href="{% url 'post_detail' pk=123 %}">Post 123</a>
<a href="{% url 'post_detail' 123 %}">Post 123</a>

<!-- With namespace -->
<a href="{% url 'blog:list' %}">Blog</a>

<!-- With nested namespace -->
<a href="{% url 'blog:comments:list' %}">Comments</a>

<!-- With variable namespace -->
<a href="{% url namespace|add:':list' %}">List</a>

<!-- With variable parameters -->
<a href="{% url 'post_detail' pk=post.id %}">{{ post.title }}</a>

<!-- In variable -->
{% url 'post_detail' pk=post.id as post_url %}
<a href="{{ post_url }}">{{ post.title }}</a>
```

৬৯.৭.2 {% url %} Tag-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: <a href="{% url 'home' %}">Home</a>
─────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template-এ URL তৈরি করার জন্য।

───────────
Word 1: {% url 'home' %}
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL Tag
উদ্দেশ্য: URL Name থেকে URL তৈরি করার জন্য

───────────
Line: <a href="{% url 'post_detail' pk=123 %}">Post 123</a>
───────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: pk=123
━━━━━━━━━━━━━━━
অর্থ: URL Parameter
উদ্দেশ্য: View-এ Parameter পাঠানোর জন্য

───────────
Line: <a href="{% url 'blog:list' %}">Blog</a>
──────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Namespace সহ URL তৈরি করার জন্য。

───────────
Word 1: blog:list
━━━━━━━━━━━━━━━━━
অর্থ: Namespaced URL
উদ্দেশ্য: blog Namespace-এর list URL

───────────
Line: {% url 'post_detail' pk=post.id as post_url %}
─────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Variable-এ সংরক্ষণ করার জন্য。

───────────
Word 1: as post_url
━━━━━━━━━━━━━━━━━━━
অর্থ: Variable Assignment
উদ্দেশ্য: URL Variable-এ সংরক্ষণ করার জন্য

---

৬৯.8 URL Reverse in Models

৬৯.৮.१ get_absolute_url() Method

```python
from django.db import models
from django.urls import reverse

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    
    def get_absolute_url(self):
        """
        Return absolute URL for this post.
        """
        return reverse('blog:detail', kwargs={'slug': self.slug})
        # Output: '/blog/hello-world/'

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def get_absolute_url(self):
        return reverse('blog:category', kwargs={'slug': self.slug})

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    content = models.TextField()
    
    def get_absolute_url(self):
        return reverse('blog:comment', kwargs={'pk': self.pk})
```

৬৯.৮.2 get_absolute_url() ব্যবহার

```python
# View
def post_detail(request, slug):
    post = get_object_or_404(Post, slug=slug)
    return render(request, 'post_detail.html', {'post': post})

def post_create(request):
    if request.method == 'POST':
        form = PostForm(request.POST)
        if form.is_valid():
            post = form.save()
            return redirect(post)  # Uses get_absolute_url()
    # ...
```

```html
<!-- Template -->
<a href="{{ post.get_absolute_url }}">{{ post.title }}</a>
<a href="{{ category.get_absolute_url }}">{{ category.name }}</a>
```

---

৬৯.9 URL Reverse-এর ব্যবহারিক উদাহরণ

৬৯.৯.१ Complete Blog with URL Reverse

```python
# models.py
from django.db import models
from django.urls import reverse

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    def get_absolute_url(self):
        return reverse('blog:detail', kwargs={'slug': self.slug})

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def get_absolute_url(self):
        return reverse('blog:category', kwargs={'slug': self.slug})

class Tag(models.Model):
    name = models.CharField(max_length=50)
    slug = models.SlugField(unique=True)
    
    def get_absolute_url(self):
        return reverse('blog:tag', kwargs={'slug': self.slug})
```

```python
# views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.urls import reverse
from django.views.generic import CreateView, UpdateView, DeleteView
from .models import Post
from .forms import PostForm

class PostCreateView(CreateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('blog:list')

def post_detail(request, slug):
    post = get_object_or_404(Post, slug=slug)
    return render(request, 'blog/detail.html', {'post': post})

def post_create(request):
    if request.method == 'POST':
        form = PostForm(request.POST)
        if form.is_valid():
            post = form.save()
            return redirect(post)  # get_absolute_url()
    else:
        form = PostForm()
    return render(request, 'blog/form.html', {'form': form})

def post_delete(request, pk):
    post = get_object_or_404(Post, pk=pk)
    if request.method == 'POST':
        post.delete()
        return redirect('blog:list')
    return render(request, 'blog/confirm_delete.html', {'post': post})
```

```html
<!-- blog/list.html -->
{% for post in posts %}
    <div class="post">
        <h2><a href="{{ post.get_absolute_url }}">{{ post.title }}</a></h2>
        <p>{{ post.content|truncatewords:30 }}</p>
        <a href="{% url 'blog:update' pk=post.pk %}">Edit</a>
        <a href="{% url 'blog:delete' pk=post.pk %}">Delete</a>
    </div>
{% endfor %}
```

---

───────────

📝 সারাংশ (Summary)

· URL Reverse URL Name থেকে URL Path তৈরি করে
· reverse() URL Reverse করার প্রধান ফাংশন
· reverse_lazy() Lazy URL Reverse (Class Attributes-এর জন্য)
· redirect() URL-এ Redirect করে
· get_absolute_url() Model-এ URL Reverse
· {% url %} Template-এ URL Reverse

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
reverse() Class Attribute-এ reverse_lazy() ব্যবহার করুন
Parameters ভুল সঠিক Parameter দিন
Namespace ভুলে যাওয়া namespace:url_name ব্যবহার করুন
get_absolute_url() ভুলে যাওয়া Model-এ Implement করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. get_absolute_url() Implement করুন: সব Model-এ Implement করুন।

```python
def get_absolute_url(self):
    return reverse('blog:detail', kwargs={'slug': self.slug})
```

২. reverse_lazy() ব্যবহার করুন: Class Attributes-এ Lazy Reverse ব্যবহার করুন।

```python
success_url = reverse_lazy('blog:list')
```

৩. {% url %} ব্যবহার করুন: Template-এ URL হার্ডকোড এড়াতে।

```html
<a href="{% url 'blog:detail' slug=post.slug %}">{{ post.title }}</a>
```

---

🏋️ ব্যায়াম (Exercises)

১. reverse() ব্যবহার করে URL তৈরি করুন।

২. reverse_lazy() ব্যবহার করে Class Attribute সেট করুন।

৩. redirect() ব্যবহার করে URL-এ Redirect করুন。

৪. get_absolute_url() Implement করুন।

৫. {% url %} Tag ব্যবহার করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: URL Reverse Demo

```python
# models.py
from django.db import models
from django.urls import reverse

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    
    def get_absolute_url(self):
        return reverse('blog:detail', kwargs={'slug': self.slug})

# views.py
from django.shortcuts import render, redirect
from django.urls import reverse
from django.views.generic import CreateView
from .models import Post

class PostCreateView(CreateView):
    model = Post
    fields = ['title', 'slug']
    template_name = 'blog/form.html'
    success_url = reverse_lazy('blog:list')

def redirect_demo(request):
    # Various redirect methods
    return redirect('blog:list')
    # return redirect(Post.objects.first())
    # return reverse('blog:detail', kwargs={'slug': 'hello'})

# Template
<a href="{% url 'blog:list' %}">List</a>
<a href="{% url 'blog:detail' slug=post.slug %}">{{ post.title }}</a>
<a href="{{ post.get_absolute_url }}">{{ post.title }}</a>
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ URL Reverse:

```python
# courses/models.py
from django.db import models
from django.urls import reverse

class Course(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    
    def get_absolute_url(self):
        return reverse('courses:detail', kwargs={'slug': self.slug})

class Lesson(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    
    def get_absolute_url(self):
        return reverse('courses:lesson_detail', kwargs={
            'course_slug': self.course.slug,
            'pk': self.pk
        })

# views.py
from django.shortcuts import redirect, get_object_or_404

def enroll_course(request, slug):
    course = get_object_or_404(Course, slug=slug)
    # Enroll logic
    return redirect(course)  # get_absolute_url()

def lesson_complete(request, course_slug, pk):
    lesson = get_object_or_404(Lesson, pk=pk)
    lesson.completed = True
    lesson.save()
    return redirect(lesson.course)  # course.get_absolute_url()
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: URL Reverse কী?

উত্তর: URL Reverse হলো URL Name থেকে URL Path তৈরি করার প্রক্রিয়া। reverse() ফাংশন ব্যবহার করে।

---

প্রশ্ন ২: reverse() এবং reverse_lazy()-এর মধ্যে পার্থক্য কী?

উত্তর: reverse() Eager Evaluation (কলের সময়), reverse_lazy() Lazy Evaluation (ব্যবহারের সময়)। Class Attributes-এ reverse_lazy() ব্যবহার করতে হয়।

---

প্রশ্ন ৩: redirect() কী করে?

উত্তর: redirect() URL-এ Redirect করে। URL Name, Model Object, বা URL Path দিয়ে Redirect করা যায়।

---

প্রশ্ন ৪: get_absolute_url() কী?

উত্তর: get_absolute_url() Model-এর Absolute URL রিটার্ন করে। Template-এ এবং View-এ Redirect-এর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৫: {% url %} Tag কী করে?

উত্তর: {% url %} Tag Template-এ URL Name থেকে URL তৈরি করে। URL হার্ডকোড এড়াতে সাহায্য করে।

---

প্রশ্ন ৬: URL Reverse-এর সুবিধা কী?

উত্তর: DRY, Flexibility, Readability, Maintainability—URL এক জায়গায় সংজ্ঞায়িত, পরিবর্তন করলে স্বয়ংক্রিয় আপডেট।

---

প্রশ্ন ৭: reverse_lazy() কেন দরকার?

উত্তর: Class Attributes-এ URL Reverse করার সময় Settings লোড না থাকলে Error হয়। reverse_lazy() Lazy Evaluation করে Error এড়ায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 69 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই