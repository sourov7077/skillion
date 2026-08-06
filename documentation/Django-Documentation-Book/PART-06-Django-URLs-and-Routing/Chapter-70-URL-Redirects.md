অধ্যায় ৭০: URL Redirects

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে URL Reverse সম্পর্কে বিস্তারিত জানলাম। এখন URL Redirects (ইউআরএল রিডাইরেক্ট) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Redirects হলো Django-র একটি গুরুত্বপূর্ণ ফিচার যা ব্যবহারকারীকে এক URL থেকে অন্য URL-এ পুনর্নির্দেশ (Redirect) করে। এই অধ্যায়ে আমরা URL Redirects-এর প্রতিটি দিক, প্রতিটি ফাংশন, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Redirect কী এবং কেন এটি দরকার
• redirect() ফাংশন
• HttpResponseRedirect
• HttpResponsePermanentRedirect
• RedirectView (Class-Based)
• Permanent vs Temporary Redirect
• Redirect with Parameters
• Redirect with Messages
• Redirect with next Parameter
• Redirect-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭০.১ Redirect কী?

৭০.১.১ Redirect-এর সংজ্ঞা

Redirect (রিডাইরেক্ট) হলো HTTP Response-এর একটি বিশেষ ধরন যা ব্রাউজারকে একটি URL থেকে অন্য URL-এ পুনর্নির্দেশ (Redirect) করে। এটি redirect() ফাংশন বা HttpResponseRedirect ক্লাস ব্যবহার করে।

সহজ ভাষায়: Redirect হলো একটি পুনর্নির্দেশক (Forwarder) যা ব্যবহারকারীকে এক পেজ থেকে অন্য পেজে পাঠিয়ে দেয়।

৭০.১.2 Redirect-এর সাদৃশ্য (Analogy)

Redirect বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি অফিস-এ গেছেন। রিসেপশনে জানতে পারলেন—"আপনি যে ব্যক্তিকে দেখতে চান, তিনি এখন ২য় তলায় আছেন।" আপনাকে ২য় তলায় যেতে বলা হলো।

Redirect ঠিক তেমনই—এটি ব্যবহারকারীকে নতুন URL-এ নির্দেশনা দেয়।

৭০.১.3 Redirect Status Codes

Status Code নাম বিবরণ
301 Moved Permanently স্থায়ী Redirect
302 Found Temporary Redirect (ডিফল্ট)
303 See Other POST-এর পরে GET
307 Temporary Redirect Temporary (Method preserve)
308 Permanent Redirect Permanent (Method preserve)

৭০.১.4 Redirect-এর প্রয়োজনীয়তা

ব্যবহার উদাহরণ
Form Submit Form জমা দেওয়ার পর
Login/Logout লগইন/লগআউটের পর
URL Change পুরোনো URL থেকে নতুন URL-এ
Error Handling 404 Error-এর পরে

---

৭০.2 redirect() ফাংশন

৭০.২.১ redirect() Syntax

```python
redirect(to, *args, permanent=False, **kwargs)
```

৭০.২.২ redirect() Parameters

Parameter Type কাজ
to str/Model Redirect Destination
args list Positional Arguments
permanent bool Permanent Redirect?
kwargs dict Keyword Arguments

৭০.২.৩ redirect() উদাহরণ

```python
from django.shortcuts import redirect

# Redirect to URL name
def home(request):
    return redirect('home')

# Redirect with parameters
def post_detail(request, pk):
    return redirect('post_detail', pk=pk)

# Redirect with namespace
def blog_list(request):
    return redirect('blog:list')

# Redirect to URL
def old_url(request):
    return redirect('/new-url/')

# Redirect to model
def create_post(request):
    post = Post.objects.create(title='Hello')
    return redirect(post)  # Uses get_absolute_url()

# Permanent redirect
def old_page(request):
    return redirect('new-page', permanent=True)

# Redirect with query string
def search(request):
    return redirect('search') + '?q=python'
```

৭০.২.4 redirect() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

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

⚙️ **এই লাইন কী করে (What this line does):)
'home' URL Name থেকে URL তৈরি করে Redirect করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
User একই পেজে থাকত।

───────────
Word 1: redirect
━━━━━━━━━━━━━━━━
অর্থ: Redirect Function
উদ্দেশ্য: Redirect করার জন্য

───────────
Word 2: 'home'
━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: কোন URL-এ Redirect করতে হবে তা নির্ধারণ করে

───────────
Line: return redirect('post_detail', pk=123)
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameters সহ Redirect করার জন্য।

───────────
Word 1: pk=123
━━━━━━━━━━━━━━━
অর্থ: URL Parameter
উদ্দেশ্য: View-এ Parameter পাঠানোর জন্য

───────────
Line: return redirect('blog:list')
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Namespace সহ Redirect করার জন্য।

───────────
Word 1: blog:list
━━━━━━━━━━━━━━━━━
অর্থ: Namespaced URL
উদ্দেশ্য: blog Namespace-এর list URL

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
Line: return redirect('old-page', permanent=True)
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Permanent Redirect (301) করার জন্য।

───────────
Word 1: permanent=True
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Permanent Redirect
উদ্দেশ্য: 301 Status Code

───────────
Line: return redirect('search') + '?q=python'
──────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Query String সহ Redirect করার জন্য।

───────────
Word 1: + '?q=python'
━━━━━━━━━━━━━━━━━━━
অর্থ: Query String
উদ্দেশ্য: Query Parameters যোগ করার জন্য

---

৭০.3 HttpResponseRedirect

৭০.৩.১ HttpResponseRedirect কী?

HttpResponseRedirect হলো Django-র একটি ক্লাস যা 302 Temporary Redirect রিটার্ন করে।

```python
from django.http import HttpResponseRedirect
from django.urls import reverse

def home(request):
    return HttpResponseRedirect('/')

def blog_list(request):
    return HttpResponseRedirect(reverse('blog:list'))

def post_detail(request, pk):
    url = reverse('post_detail', kwargs={'pk': pk})
    return HttpResponseRedirect(url)

def old_url(request):
    return HttpResponseRedirect('/new-url/')
```

৭০.৩.২ HttpResponseRedirect-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.http import HttpResponseRedirect
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
HttpResponseRedirect ক্লাস ইম্পোর্ট করার জন্য।

───────────
Word 1: HttpResponseRedirect
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: HTTP Redirect Response
উদ্দেশ্য: 302 Redirect Response তৈরি করার জন্য

───────────
Line: return HttpResponseRedirect('/')
──────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL String দিয়ে Redirect করার জন্য।

───────────
Word 1: HttpResponseRedirect
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Redirect Response
উদ্দেশ্য: 302 Redirect

───────────
Word 2: '/'
━━━━━━━━━━━━━
অর্থ: Redirect URL
উদ্দেশ্য: কোন URL-এ Redirect করতে হবে তা নির্ধারণ করে

───────────
Line: return HttpResponseRedirect(reverse('blog:list'))
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
reverse() এর সাথে HttpResponseRedirect ব্যবহার করার জন্য।

───────────
Word 1: reverse('blog:list')
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL Reverse
উদ্দেশ্য: URL Name থেকে URL তৈরি করার জন্য

---

৭০.4 HttpResponsePermanentRedirect

৭০.৪.১ HttpResponsePermanentRedirect কী?

HttpResponsePermanentRedirect হলো Django-র একটি ক্লাস যা 301 Permanent Redirect রিটার্ন করে।

```python
from django.http import HttpResponsePermanentRedirect
from django.urls import reverse

def old_page(request):
    return HttpResponsePermanentRedirect('/new-page/')

def old_blog(request):
    return HttpResponsePermanentRedirect(reverse('blog:list'))

def old_category(request, slug):
    url = reverse('new_category', kwargs={'slug': slug})
    return HttpResponsePermanentRedirect(url)
```

৭০.৪.২ HttpResponsePermanentRedirect-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.http import HttpResponsePermanentRedirect
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
HttpResponsePermanentRedirect ক্লাস ইম্পোর্ট করার জন্য।

───────────
Word 1: HttpResponsePermanentRedirect
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: HTTP Permanent Redirect
উদ্দেশ্য: 301 Permanent Redirect তৈরি করার জন্য

───────────
Line: return HttpResponsePermanentRedirect('/new-page/')
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Permanent Redirect করার জন্য।

───────────
Word 1: HttpResponsePermanentRedirect
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Permanent Redirect
উদ্দেশ্য: 301 Status Code

---

৭০.5 RedirectView (Class-Based)

৭০.৫.১ RedirectView কী?

RedirectView হলো Django-র একটি Class-Based View যা Redirect করে।

```python
from django.views.generic import RedirectView
from django.urls import reverse_lazy

class HomeRedirectView(RedirectView):
    """
    Redirect to home page.
    """
    permanent = True
    url = '/'
    # or
    # pattern_name = 'home'

class OldBlogRedirectView(RedirectView):
    """
    Redirect old blog to new blog.
    """
    permanent = True
    pattern_name = 'blog:list'

class DynamicRedirectView(RedirectView):
    """
    Dynamic redirect based on parameters.
    """
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        """
        Return redirect URL.
        """
        post_id = kwargs.get('post_id')
        post = get_object_or_404(Post, id=post_id)
        return post.get_absolute_url()

class LoginRedirectView(RedirectView):
    """
    Redirect based on user authentication.
    """
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        if self.request.user.is_authenticated:
            return '/dashboard/'
        return '/login/'
```

৭০.৫.2 RedirectView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.views.generic import RedirectView
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
RedirectView ক্লাস ইম্পোর্ট করার জন্য।

───────────
Word 1: RedirectView
━━━━━━━━━━━━━━━━━━━
অর্থ: Redirect View
উদ্দেশ্য: Class-Based Redirect

───────────
Line: class HomeRedirectView(RedirectView):
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
RedirectView তৈরি করার জন্য।

───────────
Line: permanent = True
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Permanent Redirect সেট করার জন্য।

───────────
Word 1: permanent
━━━━━━━━━━━━━━━━━━
অর্থ: Permanent
উদ্দেশ্য: 301 Status Code

───────────
Line: url = '/'
───────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Redirect URL সেট করার জন্য।

───────────
Word 1: url
━━━━━━━━━━━━━━━
অর্থ: Redirect URL
উদ্দেশ্য: কোথায় Redirect করতে হবে তা নির্ধারণ করে

───────────
Line: pattern_name = 'blog:list'
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Name দিয়ে Redirect করার জন্য।

───────────
Word 1: pattern_name
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: URL Name থেকে Redirect

───────────
**Line: def get_redirect_url(self, *args, kwargs):
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Dynamic Redirect URL তৈরি করার জন্য।

───────────
Word 1: get_redirect_url
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Get Redirect URL
উদ্দেশ্য: Dynamic Redirect URL তৈরি করার জন্য

───────────
Line: return post.get_absolute_url()
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model-এর Absolute URL রিটার্ন করার জন্য।

---

৭০.6 Permanent vs Temporary Redirect

৭০.৬.১ Permanent Redirect (301)

```python
# Using redirect()
return redirect('new-page', permanent=True)

# Using HttpResponsePermanentRedirect
return HttpResponsePermanentRedirect('/new-page/')

# Using RedirectView
class OldPageRedirectView(RedirectView):
    permanent = True
    url = '/new-page/'
```

৭০.৬.২ Temporary Redirect (302)

```python
# Using redirect() (default)
return redirect('new-page')

# Using HttpResponseRedirect
return HttpResponseRedirect('/new-page/')

# Using RedirectView
class TempRedirectView(RedirectView):
    permanent = False
    url = '/new-page/'
```

৭০.৬.৩ 301 vs 302

দিক 301 (Permanent) 302 (Temporary)
SEO Effect PageRank Transfer No PageRank Transfer
Search Engine Index নতুন URL Index পুরোনো URL
Browser Cache Cache করে Cache করে না
Use Case স্থায়ী পরিবর্তন সাময়িক পরিবর্তন

---

৭০.7 Redirect with Parameters

৭০.৭.১ With URL Parameters

```python
# With kwargs
def post_detail(request, pk):
    return redirect('post_detail', pk=pk)

# With args
def post_detail(request, pk):
    return redirect('post_detail', pk)

# With multiple parameters
def archive(request, year, month):
    return redirect('archive', year=year, month=month)

# With namespace
def blog_list(request):
    return redirect('blog:list')

# With model
def create_post(request):
    post = Post.objects.create(title='Hello')
    return redirect(post)  # get_absolute_url()
```

৭০.৭.२ With Query Parameters

```python
# With query string
def search(request):
    query = request.GET.get('q')
    return redirect('search') + f'?q={query}'

# With multiple query parameters
def filter_posts(request):
    category = request.GET.get('category')
    tag = request.GET.get('tag')
    return redirect('posts') + f'?category={category}&tag={tag}'

# Using reverse with query
from django.urls import reverse
def search(request):
    query = request.GET.get('q')
    url = reverse('search')
    return redirect(f'{url}?q={query}')
```

৭০.৭.३ With Session/Message

```python
def form_submit(request):
    if request.method == 'POST':
        # Process form
        messages.success(request, 'Form submitted successfully!')
        return redirect('success')
    return render(request, 'form.html')

def login_view(request):
    if request.method == 'POST':
        # Login logic
        messages.success(request, f'Welcome back, {user.username}!')
        return redirect('dashboard')
    return render(request, 'login.html')
```

---

৭০.8 Redirect with next Parameter

৭০.৮.১ next Parameter

```python
def login_view(request):
    if request.method == 'POST':
        # Login logic
        next_url = request.POST.get('next', '/')
        return redirect(next_url)
    return render(request, 'login.html')

def login_required_view(request):
    if not request.user.is_authenticated:
        return redirect(f"{reverse('login')}?next={request.path}")
    return render(request, 'dashboard.html')
```

৭০.৮.২ Login Required Decorator

```python
from django.contrib.auth.decorators import login_required

@login_required
def dashboard(request):
    return render(request, 'dashboard.html')

# If not logged in, redirects to:
# /login/?next=/dashboard/
```

৭০.৮.৩ Custom Login Redirect

```python
def login_view(request):
    if request.method == 'POST':
        # Login logic
        next_url = request.GET.get('next', '/')
        return redirect(next_url)
    return render(request, 'login.html')

def logout_view(request):
    logout(request)
    return redirect('home')

def profile_view(request):
    if not request.user.is_authenticated:
        return redirect(f"{reverse('login')}?next={request.path}")
    return render(request, 'profile.html')
```

---

৭০.9 Redirect-এর ব্যবহারিক উদাহরণ

৭০.৯.१ Complete CRUD with Redirect

```python
# views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib import messages
from django.contrib.auth.decorators import login_required
from .models import Post
from .forms import PostForm

@login_required
def post_create(request):
    if request.method == 'POST':
        form = PostForm(request.POST)
        if form.is_valid():
            post = form.save(commit=False)
            post.author = request.user
            post.save()
            messages.success(request, 'Post created successfully!')
            return redirect('post_detail', pk=post.pk)
    else:
        form = PostForm()
    return render(request, 'blog/form.html', {'form': form})

@login_required
def post_update(request, pk):
    post = get_object_or_404(Post, pk=pk, author=request.user)
    if request.method == 'POST':
        form = PostForm(request.POST, instance=post)
        if form.is_valid():
            form.save()
            messages.success(request, 'Post updated successfully!')
            return redirect('post_detail', pk=post.pk)
    else:
        form = PostForm(instance=post)
    return render(request, 'blog/form.html', {'form': form, 'post': post})

@login_required
def post_delete(request, pk):
    post = get_object_or_404(Post, pk=pk, author=request.user)
    if request.method == 'POST':
        post.delete()
        messages.success(request, 'Post deleted successfully!')
        return redirect('post_list')
    return render(request, 'blog/confirm_delete.html', {'post': post})

def post_detail(request, pk):
    post = get_object_or_404(Post, pk=pk)
    return render(request, 'blog/detail.html', {'post': post})

def post_list(request):
    posts = Post.objects.filter(is_published=True)
    return render(request, 'blog/list.html', {'posts': posts})
```

৭০.৯.২ URL Structure

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.post_list, name='post_list'),
    path('create/', views.post_create, name='post_create'),
    path('<int:pk>/', views.post_detail, name='post_detail'),
    path('<int:pk>/edit/', views.post_update, name='post_update'),
    path('<int:pk>/delete/', views.post_delete, name='post_delete'),
]
```

---

───────────

📝 সারাংশ (Summary)

· Redirect এক URL থেকে অন্য URL-এ পুনর্নির্দেশ করে
· redirect() Redirect করার প্রধান ফাংশন
· HttpResponseRedirect 302 Temporary Redirect
· HttpResponsePermanentRedirect 301 Permanent Redirect
· RedirectView Class-Based Redirect
· 301 Permanent Redirect (SEO)
· 302 Temporary Redirect (ডিফল্ট)
· next Parameter Redirect Destination

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Permanent vs Temporary ভুল সঠিক Status Code ব্যবহার করুন
redirect() ভুলে যাওয়া View-এ redirect() ব্যবহার করুন
next Parameter ভুল সঠিকভাবে Handle করুন
Infinite Redirect Redirect Loop তৈরি করবেন না

---

💡 পেশাদার টিপস (Professional Tips)

১. Permanent Redirect ব্যবহার করুন: URL স্থায়ীভাবে পরিবর্তন হলে।

```python
return redirect('new-page', permanent=True)
```

২. messages ব্যবহার করুন: Redirect-এর আগে Message যোগ করুন।

```python
messages.success(request, 'Success!')
return redirect('home')
```

৩. next Parameter ব্যবহার করুন: Login-এর পরে পূর্ববর্তী পেজে Redirect করুন।

```python
return redirect(request.GET.get('next', '/'))
```

---

🏋️ ব্যায়াম (Exercises)

১. redirect() ব্যবহার করে Form Submit-এর পরে Redirect করুন।

২. HttpResponseRedirect ব্যবহার করে 302 Redirect করুন।

৩. HttpResponsePermanentRedirect ব্যবহার করে 301 Redirect করুন।

৪. RedirectView ব্যবহার করে Class-Based Redirect তৈরি করুন।

৫. next Parameter ব্যবহার করে Login Redirect করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Redirect Manager

```python
# views.py
from django.shortcuts import render, redirect
from django.http import HttpResponseRedirect, HttpResponsePermanentRedirect
from django.views.generic import RedirectView
from django.contrib import messages
from django.urls import reverse

class HomeRedirectView(RedirectView):
    permanent = True
    pattern_name = 'home'

class DynamicRedirectView(RedirectView):
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        user_type = kwargs.get('user_type', 'student')
        if user_type == 'admin':
            return '/admin/dashboard/'
        elif user_type == 'teacher':
            return '/teacher/dashboard/'
        return '/student/dashboard/'

def form_submit(request):
    if request.method == 'POST':
        messages.success(request, 'Form submitted!')
        return redirect('success')
    return render(request, 'form.html')

def login_view(request):
    if request.method == 'POST':
        # Login logic
        next_url = request.POST.get('next', '/')
        return redirect(next_url)
    return render(request, 'login.html')

def old_page(request):
    return HttpResponsePermanentRedirect('/new-page/')

def temp_redirect(request):
    return HttpResponseRedirect('/temp/')
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Redirects:

```python
# views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib import messages
from django.contrib.auth.decorators import login_required

@login_required
def enroll_course(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    
    if request.method == 'POST':
        # Check if already enrolled
        if Enrollment.objects.filter(student=request.user.student, course=course).exists():
            messages.info(request, 'Already enrolled!')
            return redirect('course_detail', course_id=course.id)
        
        # Create enrollment
        Enrollment.objects.create(
            student=request.user.student,
            course=course
        )
        messages.success(request, f'Enrolled in {course.title}!')
        return redirect('course_detail', course_id=course.id)
    
    return redirect('course_detail', course_id=course_id)

@login_required
def checkout(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    
    if request.method == 'POST':
        # Payment logic
        payment = Payment.objects.create(
            student=request.user.student,
            course=course,
            amount=course.price,
            status='completed'
        )
        messages.success(request, 'Payment successful!')
        return redirect('course_detail', course_id=course.id)
    
    return render(request, 'payments/checkout.html', {'course': course})

def payment_success(request):
    messages.success(request, 'Payment completed!')
    return redirect('dashboard')

def payment_cancel(request):
    messages.error(request, 'Payment cancelled!')
    return redirect('courses:list')
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Redirect কী?

উত্তর: Redirect হলো HTTP Response-এর একটি বিশেষ ধরন যা ব্রাউজারকে এক URL থেকে অন্য URL-এ পুনর্নির্দেশ করে।

---

প্রশ্ন ২: 301 এবং 302 Redirect-এর মধ্যে পার্থক্য কী?

উত্তর: 301 Permanent Redirect (SEO PageRank Transfer), 302 Temporary Redirect (No PageRank Transfer)। 301 স্থায়ী, 302 সাময়িক।

---

প্রশ্ন ৩: redirect() ফাংশন কী করে?

উত্তর: redirect() URL-এ Redirect করে। URL Name, Model Object, বা URL Path দিয়ে Redirect করা যায়।

---

প্রশ্ন ৪: HttpResponseRedirect এবং HttpResponsePermanentRedirect-এর মধ্যে পার্থক্য কী?

উত্তর: HttpResponseRedirect 302 Temporary Redirect, HttpResponsePermanentRedirect 301 Permanent Redirect।

---

প্রশ্ন ৫: RedirectView কী?

উত্তর: RedirectView হলো Class-Based View যা Redirect করে। permanent, url, pattern_name Attributes আছে।

---

প্রশ্ন ৬: next Parameter কী?

উত্তর: next Parameter Login-এর পরে পূর্ববর্তী পেজে Redirect করার জন্য ব্যবহৃত হয়। ?next=/dashboard/ ফরম্যাটে কাজ করে।

---

প্রশ্ন ৭: Redirect-এর আগে Message কীভাবে যোগ করবেন?

উত্তর: messages.success() ব্যবহার করে Message যোগ করে তারপর redirect() করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭০ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 70 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭১-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই