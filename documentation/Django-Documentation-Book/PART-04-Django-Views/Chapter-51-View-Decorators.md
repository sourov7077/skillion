অধ্যায় ৫১: View Decorators

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Generic Views vs Function Views সম্পর্কে বিস্তারিত জানলাম। এখন আমরা View Decorators (ভিউ ডেকোরেটর) সম্পর্কে বিস্তারিত জানবো। View Decorators হলো Django-র একটি শক্তিশালী ফিচার যা View-তে অতিরিক্ত ফিচার যোগ করে—যেমন: Authentication, Caching, CSRF Protection, Method Restriction ইত্যাদি। এই অধ্যায়ে আমরা View Decorators-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• View Decorator কী এবং কেন এটি দরকার
• @login_required - Authentication
• @permission_required - Permission Check
• @user_passes_test - Custom Test
• @cache_page - Caching
• @cache_control - Cache Control
• @csrf_exempt - CSRF Protection
• @csrf_protect - CSRF Force
• @require_http_methods - Method Restriction
• @require_GET, @require_POST
• @gzip_page - Compression
• @method_decorator - CBV-তে Decorator
• Custom Decorator তৈরি করা
• View Decorators-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫১.১ View Decorator কী?

৫১.১.১ View Decorator-এর সংজ্ঞা

View Decorator (ভিউ ডেকোরেটর) হলো একটি ফাংশন যা অন্য একটি View ফাংশনকে Argument হিসেবে নেয় এবং তার আচরণ পরিবর্তন বা সম্প্রসারণ (Extend) করে। Django-তে অনেক Built-in Decorators আছে যা View-তে Authentication, Caching, CSRF Protection, Method Restriction ইত্যাদি যোগ করে।

সহজ ভাষায়: View Decorator হলো একটি র‍্যাপার (Wrapper) যা View-এর চারপাশে কাজ করে এবং অতিরিক্ত ফিচার যোগ করে।

৫১.১.2 View Decorator-এর সাদৃশ্য (Analogy)

View Decorator বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি গাড়ি চালান। গাড়ির বিভিন্ন সেফটি ফিচার আছে—এয়ারব্যাগ, ABS, লেন ডিপার্চার ওয়ার্নিং। এগুলি গাড়ির মূল কাজের (চালানো) সাথে অতিরিক্ত সুরক্ষা যোগ করে।

View Decorator ঠিক তেমনই—এটি View-এর মূল কাজের সাথে Authentication, Caching, Security ইত্যাদি যোগ করে।

৫১.১.3 View Decorator-এর প্রকারভেদ

```
View Decorators
│
├── Authentication Decorators
│   ├── @login_required
│   ├── @permission_required
│   └── @user_passes_test
│
├── Cache Decorators
│   ├── @cache_page
│   └── @cache_control
│
├── CSRF Decorators
│   ├── @csrf_exempt
│   └── @csrf_protect
│
├── Method Decorators
│   ├── @require_http_methods
│   ├── @require_GET
│   └── @require_POST
│
├── Compression Decorators
│   └── @gzip_page
│
└── Custom Decorators
```

---

৫১.2 Authentication Decorators

৫১.২.১ @login_required

@login_required Decorator View-কে Authentication (লগইন) প্রয়োজন করে। User লগইন না থাকলে Login Page-এ Redirect করে।

```python
from django.contrib.auth.decorators import login_required
from django.shortcuts import render

@login_required
def dashboard(request):
    """
    User Dashboard - Login Required.
    """
    return render(request, 'dashboard.html')

@login_required(login_url='/accounts/login/')
def profile(request):
    """
    Profile View - Custom Login URL.
    """
    return render(request, 'profile.html')

@login_required(redirect_field_name='next')
def settings(request):
    """
    Settings View - Custom Redirect Field.
    """
    return render(request, 'settings.html')
```

৫১.২.2 @login_required-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.contrib.auth.decorators import login_required
────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
login_required Decorator ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.contrib.auth.decorators মডিউল থেকে login_required ফাংশন ইম্পোর্ট করে।

───────────
Word 1: from django.contrib.auth.decorators
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Authentication Decorators
উদ্দেশ্য: Authentication-সম্পর্কিত Decorators ধারণ করে

───────────
Word 2: import login_required
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Login Required Decorator
উদ্দেশ্য: View-কে Login Required করার জন্য

───────────
Line: @login_required
─────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
View-তে Login Required যোগ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
View ফাংশনকে Decorator দিয়ে Wrap করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
View Authentication ছাড়াই কাজ করত।

🧠 Internal Django Behaviour:

1. login_required Decorator request.user.is_authenticated চেক করে
2. False হলে redirect করে (Login Page-এ)
3. True হলে View কল করে

───────────
Word 1: @
━━━━━━━━━━━━━━━
অর্থ: Decorator Symbol
উদ্দেশ্য: Decorator প্রয়োগ করার জন্য

───────────
Word 2: login_required
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Login Required Decorator
উদ্দেশ্য: Authentication যোগ করার জন্য

───────────
Lines: @login_required(login_url='/accounts/login/')
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Custom Login URL সেট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Login URL ওভাররাইড করে।

───────────
Word 1: login_url
━━━━━━━━━━━━━━━━━
অর্থ: Login URL
উদ্দেশ্য: Login Page-এর URL নির্ধারণ করে
Default: settings.LOGIN_URL

৫১.২.3 @permission_required

@permission_required Decorator View-তে Permission প্রয়োজন করে।

```python
from django.contrib.auth.decorators import permission_required

@permission_required('blog.add_post')
def create_post(request):
    """
    Create Post - Add Post Permission Required.
    """
    return render(request, 'blog/create.html')

@permission_required('blog.change_post', login_url='/accounts/login/')
def edit_post(request, post_id):
    """
    Edit Post - Change Post Permission Required.
    """
    return render(request, 'blog/edit.html')

@permission_required(['blog.add_post', 'blog.change_post'], raise_exception=True)
def manage_posts(request):
    """
    Manage Posts - Multiple Permissions Required.
    """
    return render(request, 'blog/manage.html')
```

৫১.২.4 @user_passes_test

@user_passes_test Decorator Custom Test পাস করতে হয়।

```python
from django.contrib.auth.decorators import user_passes_test

def is_teacher(user):
    return user.is_authenticated and user.role == 'teacher'

def is_admin(user):
    return user.is_authenticated and user.is_superuser

@user_passes_test(is_teacher)
def create_course(request):
    """
    Create Course - Only Teacher.
    """
    return render(request, 'courses/create.html')

@user_passes_test(is_admin, login_url='/admin/login/')
def admin_dashboard(request):
    """
    Admin Dashboard - Only Admin.
    """
    return render(request, 'admin/dashboard.html')

@user_passes_test(lambda u: u.is_authenticated and u.age >= 18)
def adult_content(request):
    """
    Adult Content - Age 18+.
    """
    return render(request, 'adult.html')
```

---

৫১.3 Cache Decorators

৫১.৩.১ @cache_page

@cache_page Decorator View-কে Cache (ক্যাশ) করে।

```python
from django.views.decorators.cache import cache_page

@cache_page(60 * 15)  # 15 মিনিট ক্যাশ
def home(request):
    """
    Home Page - 15 minutes cache.
    """
    return render(request, 'home.html')

@cache_page(60 * 60 * 24)  # 24 ঘন্টা ক্যাশ
def about(request):
    """
    About Page - 24 hours cache.
    """
    return render(request, 'about.html')

@cache_page(60 * 5, key_prefix='blog_list')
def blog_list(request):
    """
    Blog List - 5 minutes cache with custom key.
    """
    posts = Post.objects.all()
    return render(request, 'blog/list.html', {'posts': posts})
```

৫১.৩.2 @cache_page-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.views.decorators.cache import cache_page
───────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
cache_page Decorator ইম্পোর্ট করার জন্য।

───────────
Word 1: cache_page
━━━━━━━━━━━━━━━━━━━
অর্থ: Cache Page Decorator
উদ্দেশ্য: View-কে Cache করার জন্য

───────────
Line: @cache_page(60 * 15)
─────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
View-তে Caching যোগ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
View-এর Response Cache করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
View প্রতিবার নতুন করে Render করত।

🧠 Internal Django Behaviour:

1. cache_page Decorator Response Cache করে
2. Cache timeout (সেকেন্ডে) নির্ধারণ করে
3. Cache key তৈরি করে (URL + Query Parameters)
4. পরবর্তী Request-এ Cache থেকে Response দেয়

───────────
Word 1: 60 * 15
━━━━━━━━━━━━━━━━━
অর্থ: Cache Timeout
উদ্দেশ্য: Cache-এর মেয়াদ নির্ধারণ করে
Type: Integer (সেকেন্ড)

───────────
Line: @cache_page(60 * 60 * 24)
───────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
24 ঘন্টা Cache করার জন্য।

───────────
Line: @cache_page(60 * 5, key_prefix='blog_list')
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Custom Cache Key Prefix যোগ করার জন্য。

───────────
Word 1: key_prefix
━━━━━━━━━━━━━━━━━━━
অর্থ: Cache Key Prefix
উদ্দেশ্য: Cache Key কাস্টমাইজ করার জন্য

৫১.৩.3 @cache_control

@cache_control Decorator Cache Headers কন্ট্রোল করে।

```python
from django.views.decorators.cache import cache_control

@cache_control(max_age=3600, public=True)
def public_view(request):
    """
    Public Cache - 1 hour.
    """
    return render(request, 'public.html')

@cache_control(max_age=0, no_cache=True, no_store=True, must_revalidate=True)
def private_view(request):
    """
    No Cache - Private data.
    """
    return render(request, 'private.html')

@cache_control(private=True, max_age=300)
def user_profile(request):
    """
    User Profile - Private cache.
    """
    return render(request, 'profile.html')
```

---

৫১.4 CSRF Decorators

৫১.৪.১ @csrf_exempt

@csrf_exempt Decorator View থেকে CSRF Protection সরিয়ে দেয়।

```python
from django.views.decorators.csrf import csrf_exempt
from django.http import JsonResponse

@csrf_exempt
def webhook(request):
    """
    Webhook - CSRF exempt (for external services).
    """
    if request.method == 'POST':
        # Process webhook data
        return JsonResponse({'status': 'ok'})
    return JsonResponse({'error': 'Method not allowed'}, status=405)

@csrf_exempt
def api_endpoint(request):
    """
    API Endpoint - CSRF exempt.
    """
    import json
    data = json.loads(request.body)
    return JsonResponse({'received': data})
```

৫১.৪.2 @csrf_protect

@csrf_protect Decorator View-তে CSRF Protection ফোর্স করে।

```python
from django.views.decorators.csrf import csrf_protect

@csrf_protect
def secure_form(request):
    """
    Secure Form - CSRF Protected.
    """
    if request.method == 'POST':
        # Process form
        pass
    return render(request, 'secure_form.html')
```

---

৫১.5 Method Decorators

৫১.৫.১ @require_http_methods

@require_http_methods Decorator নির্দিষ্ট HTTP Methods অনুমোদন করে।

```python
from django.views.decorators.http import require_http_methods
from django.http import JsonResponse

@require_http_methods(["GET"])
def get_data(request):
    """
    Only GET allowed.
    """
    return JsonResponse({'data': 'GET response'})

@require_http_methods(["POST"])
def post_data(request):
    """
    Only POST allowed.
    """
    return JsonResponse({'data': 'POST response'})

@require_http_methods(["GET", "POST"])
def hybrid_view(request):
    """
    GET and POST allowed.
    """
    if request.method == 'GET':
        return render(request, 'form.html')
    else:
        # Process POST
        return redirect('success')
```

৫১.৫.2 @require_GET

```python
from django.views.decorators.http import require_GET

@require_GET
def search_view(request):
    """
    Only GET allowed - Search.
    """
    query = request.GET.get('q')
    results = search(query)
    return render(request, 'search.html', {'results': results})
```

৫১.৫.3 @require_POST

```python
from django.views.decorators.http import require_POST

@require_POST
def delete_item(request):
    """
    Only POST allowed - Delete.
    """
    item_id = request.POST.get('item_id')
    delete_item(item_id)
    return redirect('list')
```

৫১.৫.4 @require_GET এবং @require_POST-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.views.decorators.http import require_GET
──────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
require_GET Decorator ইম্পোর্ট করার জন্য।

───────────
Line: @require_GET
─────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
View-কে শুধু GET Request-এ সীমাবদ্ধ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
GET ছাড়া অন্য Method-এ Error দেয়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
View সব Method-এ কাজ করত।

───────────
Word 1: require_GET
━━━━━━━━━━━━━━━━━━━
অর্থ: Require GET
উদ্দেশ্য: শুধু GET Request অনুমোদন করার জন্য

───────────
Line: @require_POST
──────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
View-কে শুধু POST Request-এ সীমাবদ্ধ করার জন্য।

───────────
Word 1: require_POST
━━━━━━━━━━━━━━━━━━━━
অর্থ: Require POST
উদ্দেশ্য: শুধু POST Request অনুমোদন করার জন্য

---

৫১.6 Compression Decorators

৫১.৬.১ @gzip_page

@gzip_page Decorator Response Compress (গজিপ) করে।

```python
from django.views.decorators.gzip import gzip_page

@gzip_page
def large_response(request):
    """
    Large Response - Gzip compressed.
    """
    # Large data
    data = generate_large_data()
    return render(request, 'large.html', {'data': data})
```

---

৫১.7 @method_decorator (CBV-তে Decorator)

৫১.৭.১ CBV-তে Decorator প্রয়োগ

```python
from django.utils.decorators import method_decorator
from django.contrib.auth.decorators import login_required
from django.views.decorators.cache import cache_page
from django.views.generic import TemplateView, ListView

# Method Level
class DashboardView(TemplateView):
    template_name = 'dashboard.html'
    
    @method_decorator(login_required)
    def dispatch(self, request, *args, **kwargs):
        return super().dispatch(request, *args, **kwargs)

# Class Level
@method_decorator(login_required, name='dispatch')
@method_decorator(cache_page(60 * 15), name='dispatch')
class HomeView(TemplateView):
    template_name = 'home.html'

# Multiple Decorators
@method_decorator([login_required, cache_page(60 * 15)], name='dispatch')
class BlogListView(ListView):
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
```

৫১.৭.2 @method_decorator-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.utils.decorators import method_decorator
───────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
method_decorator ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
CBV-তে Decorator প্রয়োগের জন্য ফাংশন ইম্পোর্ট করে。

───────────
Word 1: method_decorator
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Method Decorator
উদ্দেশ্য: CBV-তে Decorator প্রয়োগ করার জন্য

───────────
Line: @method_decorator(login_required, name='dispatch')
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
CBV-তে Decorator প্রয়োগ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
dispatch Method-এ Decorator প্রয়োগ করে।

───────────
Word 1: name='dispatch'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Method Name
উদ্দেশ্য: কোন Method-এ Decorator প্রয়োগ করতে হবে তা নির্ধারণ করে

───────────
Line: @method_decorator([login_required, cache_page(60 * 15)], name='dispatch')
───────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একাধিক Decorator প্রয়োগ করার জন্য।

───────────
Word 1: [...]
━━━━━━━━━━━━━━━
অর্থ: Decorator List
উদ্দেশ্য: একাধিক Decorator প্রয়োগ করার জন্য

---

৫১.8 Custom Decorator তৈরি করা

৫১.৮.১ Simple Custom Decorator

```python
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages

def role_required(role):
    """
    Custom Decorator - Check user role.
    
    Parameters:
    role (str): Required role (admin, teacher, student)
    """
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            # Check authentication
            if not request.user.is_authenticated:
                messages.error(request, "Please login first")
                return redirect('login')
            
            # Check role
            if request.user.role != role:
                messages.error(request, f"You need {role} role to access this page")
                return redirect('home')
            
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator

# Usage
@role_required('teacher')
def create_course(request):
    return render(request, 'courses/create.html')

@role_required('admin')
def admin_panel(request):
    return render(request, 'admin/panel.html')
```

৫১.৮.2 Timer Decorator

```python
import time
from functools import wraps

def timer(view_func):
    """
    Custom Decorator - Measure view execution time.
    """
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        start = time.time()
        response = view_func(request, *args, **kwargs)
        end = time.time()
        print(f"{view_func.__name__} took {end - start:.4f} seconds")
        return response
    return wrapper

# Usage
@timer
def slow_view(request):
    time.sleep(1)
    return render(request, 'slow.html')
```

৫১.৮.3 Logging Decorator

```python
import logging
from functools import wraps

logger = logging.getLogger(__name__)

def log_view(view_func):
    """
    Custom Decorator - Log view requests.
    """
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        logger.info(f"View: {view_func.__name__}")
        logger.info(f"User: {request.user}")
        logger.info(f"Path: {request.path}")
        logger.info(f"Method: {request.method}")
        
        response = view_func(request, *args, **kwargs)
        
        logger.info(f"Status: {response.status_code}")
        return response
    return wrapper

# Usage
@log_view
def important_view(request):
    return render(request, 'important.html')
```

---

৫১.9 View Decorators-এর ব্যবহারিক উদাহরণ

৫১.৯.১ Complete Protected Views

```python
# views.py
from django.contrib.auth.decorators import login_required, permission_required
from django.views.decorators.cache import cache_page
from django.views.decorators.http import require_http_methods
from django.views.decorators.csrf import csrf_exempt
from django.contrib import messages
from django.shortcuts import render, redirect

@login_required
@cache_page(60 * 5)
def dashboard(request):
    """User Dashboard - Login Required + Cache"""
    return render(request, 'dashboard.html')

@login_required
@permission_required('blog.add_post', raise_exception=True)
@require_http_methods(["GET", "POST"])
def create_post(request):
    """Create Post - Login + Permission + Methods"""
    if request.method == 'POST':
        # Process post
        messages.success(request, 'Post created!')
        return redirect('post_list')
    return render(request, 'blog/create.html')

@login_required
@user_passes_test(lambda u: u.role == 'teacher')
@cache_page(60 * 15)
def course_dashboard(request):
    """Course Dashboard - Teacher Only + Cache"""
    return render(request, 'courses/dashboard.html')

@csrf_exempt
@require_http_methods(["POST"])
def webhook(request):
    """Webhook - CSRF Exempt + POST Only"""
    import json
    data = json.loads(request.body)
    # Process webhook
    return JsonResponse({'status': 'ok'})
```

৫১.৯.2 CBV-তে Decorators

```python
# views.py
from django.views.generic import ListView, DetailView, CreateView
from django.utils.decorators import method_decorator
from django.contrib.auth.decorators import login_required
from django.views.decorators.cache import cache_page
from django.views.decorators.http import require_http_methods
from .models import Post

@method_decorator(login_required, name='dispatch')
@method_decorator(cache_page(60 * 15), name='dispatch')
class PostListView(ListView):
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
    paginate_by = 10

@method_decorator(login_required, name='dispatch')
class PostDetailView(DetailView):
    model = Post
    template_name = 'blog/detail.html'
    context_object_name = 'post'
    slug_field = 'slug'

@method_decorator([login_required, cache_page(60 * 5)], name='dispatch')
class PostCreateView(CreateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')
```

---

───────────

📝 সারাংশ (Summary)

· View Decorator View-তে অতিরিক্ত ফিচার যোগ করে
· @login_required Authentication প্রয়োজন করে
· @permission_required Permission প্রয়োজন করে
· @user_passes_test Custom Test প্রয়োজন করে
· @cache_page View Cache করে
· @cache_control Cache Headers কন্ট্রোল করে
· @csrf_exempt CSRF Protection সরিয়ে দেয়
· @csrf_protect CSRF Protection ফোর্স করে
· @require_http_methods নির্দিষ্ট Methods অনুমোদন করে
· @require_GET শুধু GET অনুমোদন করে
· @require_POST শুধু POST অনুমোদন করে
· @gzip_page Response Compress করে
· @method_decorator CBV-তে Decorator প্রয়োগ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Decorator অর্ডার ভুল সঠিক অর্ডার মেনে চলুন
@csrf_exempt প্রোডাকশনে সাবধানতা অবলম্বন করুন
@cache_page বড় Timeout যুক্তিসঙ্গত Timeout দিন
CBV-তে Decorator ভুলে যাওয়া @method_decorator ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Decorator অর্ডার: নিচ থেকে উপরে প্রয়োগ হয়।

```python
@login_required  # প্রথমে
@cache_page(60)  # তারপর
def my_view(request):
    pass
```

২. raise_exception=True ব্যবহার করুন: Permission না থাকলে 403 Error দেয়।

```python
@permission_required('blog.add_post', raise_exception=True)
```

৩. CBV-তে @method_decorator ব্যবহার করুন:

```python
@method_decorator(login_required, name='dispatch')
class MyView(TemplateView):
    pass
```

---

🏋️ ব্যায়াম (Exercises)

১. @login_required ব্যবহার করে একটি View সুরক্ষিত করুন।

২. @permission_required ব্যবহার করে Permission Check করুন।

৩. @cache_page ব্যবহার করে View Cache করুন।

৪. @require_POST ব্যবহার করে শুধু POST অনুমোদন করুন।

৫. Custom Decorator তৈরি করুন যা View Execution Time পরিমাপ করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Decorator Collection

```python
# decorators.py
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages
import time
import logging

logger = logging.getLogger(__name__)

def role_required(role):
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            if not request.user.is_authenticated:
                messages.error(request, "Please login")
                return redirect('login')
            if request.user.role != role:
                messages.error(request, f"Need {role} role")
                return redirect('home')
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator

def timer(view_func):
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        start = time.time()
        response = view_func(request, *args, **kwargs)
        end = time.time()
        print(f"{view_func.__name__}: {end - start:.4f}s")
        return response
    return wrapper

def log_view(view_func):
    @wraps(view_func)
    def wrapper(request, *args, **kwargs):
        logger.info(f"View: {view_func.__name__}, User: {request.user}")
        return view_func(request, *args, **kwargs)
    return wrapper

# views.py
from .decorators import role_required, timer, log_view

@log_view
@timer
@role_required('teacher')
def create_course(request):
    return render(request, 'courses/create.html')
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ View Decorators:

```python
# decorators.py
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages

def role_required(role):
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            if not request.user.is_authenticated:
                messages.error(request, "Please login")
                return redirect('login')
            if request.user.role != role:
                messages.error(request, f"Need {role} role")
                return redirect('home')
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator

def teacher_required(view_func):
    return role_required('teacher')(view_func)

def admin_required(view_func):
    return role_required('admin')(view_func)

# views.py
from django.contrib.auth.decorators import login_required
from django.views.decorators.cache import cache_page
from django.views.decorators.http import require_POST
from .decorators import teacher_required, admin_required

@login_required
@teacher_required
@cache_page(60 * 15)
def course_dashboard(request):
    return render(request, 'courses/dashboard.html')

@login_required
@admin_required
def admin_panel(request):
    return render(request, 'admin/panel.html')

@login_required
@require_POST
def enroll_student(request):
    # Process enrollment
    return redirect('course_detail')
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: View Decorator কী?

উত্তর: View Decorator হলো একটি ফাংশন যা View-তে অতিরিক্ত ফিচার যোগ করে। যেমন: Authentication, Caching, CSRF Protection।

---

প্রশ্ন ২: @login_required কী করে?

উত্তর: @login_required View-কে Authentication প্রয়োজন করে। User লগইন না থাকলে Login Page-এ Redirect করে।

---

প্রশ্ন ৩: @permission_required কী করে?

উত্তর: @permission_required View-তে Permission প্রয়োজন করে। User-এর নির্দিষ্ট Permission না থাকলে Error দেয়।

---

প্রশ্ন ৪: @cache_page কী করে?

উত্তর: @cache_page View-এর Response Cache করে। পরবর্তী Request-এ Cache থেকে Response দেয়।

---

প্রশ্ন ৫: @csrf_exempt কী করে?

উত্তর: @csrf_exempt View থেকে CSRF Protection সরিয়ে দেয়। Webhook এবং API-র জন্য ব্যবহার করা হয়।

---

প্রশ্ন ৬: CBV-তে Decorator কীভাবে প্রয়োগ করবেন?

উত্তর: @method_decorator ব্যবহার করে CBV-তে Decorator প্রয়োগ করতে হয়। name='dispatch' প্যারামিটার দিতে হয়।

---

প্রশ্ন ৭: Custom Decorator কীভাবে তৈরি করবেন?

উত্তর: def দিয়ে Decorator ফাংশন তৈরি করে @wraps ব্যবহার করে View ফাংশন Wrap করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 51 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই