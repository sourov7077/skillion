অধ্যায় ৩৯: Introduction to Django Views

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়গুলোতে Django Project Structure, settings.py, urls.py, এবং wsgi.py/asgi.py সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Django-র সবচেয়ে গুরুত্বপূর্ণ অংশগুলোর একটি—Views (ভিউ) সম্পর্কে জানবো। Views হলো Django-র হৃদয় (Heart)—এটি ব্যবহারকারীর রিকোয়েস্ট প্রসেস করে এবং রেসপন্স তৈরি করে। এই অধ্যায়ে আমরা Views-এর মৌলিক ধারণা, প্রকারভেদ, এবং প্রতিটি দিক বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• View কী এবং কেন এটি দরকার
• View-এর কাজ ও দায়িত্ব
• Function-Based Views (FBVs)
• Class-Based Views (CBVs)
• View-এ Request Object
• View-এ Response Object
• View-এ Parameters
• View Decorators
• View-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩৯.১ View কী?

৩৯.১.১ View-এর সংজ্ঞা

View (ভিউ) হলো Django অ্যাপ্লিকেশনের একটি ফাংশন বা ক্লাস যা একটি HTTP Request গ্রহণ করে এবং একটি HTTP Response রিটার্ন করে। View হলো Django-র বিজনেস লজিক (Business Logic) লেয়ার।

সহজ ভাষায়: View হলো সেই অংশ যা ব্যবহারকারীর অনুরোধ (Request) প্রসেস করে এবং উপযুক্ত উত্তর (Response) তৈরি করে। এটি Model থেকে ডেটা নিয়ে আসে, প্রসেস করে, এবং Template-এ পাঠায় অথবা JSON Response রিটার্ন করে।

৩৯.১.2 View-এর সাদৃশ্য (Analogy)

View বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি রেস্তোরাঁয় গেছেন। আপনি ওয়েটার (Waiter) কে অর্ডার দেন (Request)। ওয়েটার অর্ডারটি রান্নাঘরে (Model) নিয়ে যায়, খাবার তৈরি হয়, এবং ওয়েটার আপনার টেবিলে খাবার নিয়ে আসে (Response)।

View হলো সেই ওয়েটার—এটি অর্ডার নেয় (Request), রান্নাঘর থেকে খাবার আনে (Model), এবং আপনার টেবিলে পরিবেশন করে (Response)।

৩৯.১.3 View-এর কাজ ও দায়িত্ব

কাজ বিবরণ
Request গ্রহণ HTTP Request অবজেক্ট গ্রহণ করে
Data প্রসেসিং Model থেকে ডেটা আনে এবং প্রসেস করে
Business Logic অ্যাপ্লিকেশনের মূল লজিক প্রয়োগ করে
Response তৈরি HTTP Response অবজেক্ট তৈরি করে রিটার্ন করে
Template Rendering ডেটা দিয়ে Template রেন্ডার করে
Redirect অন্য URL-এ Redirect করে
Error Handling Error পেজ বা মেসেজ দেখায়

৩৯.১.4 View-এর প্রকারভেদ

```
Django Views
│
├── Function-Based Views (FBVs)
│   ├── Simple Views
│   ├── Views with Parameters
│   └── Views with Decorators
│
└── Class-Based Views (CBVs)
    ├── TemplateView
    ├── RedirectView
    ├── ListView
    ├── DetailView
    ├── CreateView
    ├── UpdateView
    ├── DeleteView
    └── FormView
```

---

৩৯.2 View-এর মৌলিক কাঠামো

৩৯.২.১ একটি সাধারণ View

```python
# views.py
from django.http import HttpResponse
from django.shortcuts import render

def hello_world(request):
    return HttpResponse("Hello, World!")

def home(request):
    return render(request, 'home.html', {'title': 'Home Page'})

def about(request):
    context = {
        'company_name': 'Skillion',
        'year': 2024
    }
    return render(request, 'about.html', context)
```

৩৯.২.2 View-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.http import HttpResponse
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
HTTP Response তৈরি করার জন্য HttpResponse ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.http মডিউল থেকে HttpResponse ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
HttpResponse ব্যবহার করা যেত না।

───────────
Word 1: from
━━━━━━━━━━━━━━━
অর্থ: থেকে
উদ্দেশ্য: মডিউল থেকে ইম্পোর্ট করার জন্য

───────────
Word 2: django.http
━━━━━━━━━━━━━━━━━━━
অর্থ: Django HTTP Module
উদ্দেশ্য: HTTP-সম্পর্কিত ক্লাস ও ফাংশন ধারণ করে

───────────
Word 3: import HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: HTTP Response ক্লাস
উদ্দেশ্য: HTTP Response তৈরি করার জন্য

───────────
Line 2: from django.shortcuts import render
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template রেন্ডার করার জন্য render ফাংশন ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.shortcuts মডিউল থেকে render ফাংশন ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template রেন্ডার করা কঠিন হতো।

───────────
Word 1: django.shortcuts
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Shortcuts Module
উদ্দেশ্য: সাধারণ কাজের জন্য শর্টকাট ফাংশন ধারণ করে

───────────
Word 2: render
━━━━━━━━━━━━━━━━
অর্থ: Template রেন্ডার করা
উদ্দেশ্য: Template-এ Context প্রয়োগ করে HttpResponse তৈরি করে

───────────
Lines 4-5: def hello_world(request):
───────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View ফাংশন তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
hello_world নামে একটি View ফাংশন ডিফাইন করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন
উদ্দেশ্য: ফাংশন তৈরি করার জন্য

───────────
Word 2: hello_world
━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য

───────────
Word 3: request
━━━━━━━━━━━━━━━━
অর্থ: HTTP Request অবজেক্ট
উদ্দেশ্য: ব্যবহারকারীর অনুরোধ গ্রহণ করার জন্য
Grammar: View-এর প্রথম প্যারামিটার সবসময় request

───────────
Line 6: return HttpResponse("Hello, World!")
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
HTTP Response তৈরি করে রিটার্ন করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
"Hello, World!" টেক্সট সহ HttpResponse তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
কোনো Response হতো না (Error)।

───────────
Word 1: return
━━━━━━━━━━━━━━━━
অর্থ: রিটার্ন
উদ্দেশ্য: ফাংশন থেকে মান ফেরত দেওয়ার জন্য

───────────
Word 2: HttpResponse
━━━━━━━━━━━━━━━━━━━
অর্থ: HTTP Response
উদ্দেশ্য: HTTP Response তৈরি করার জন্য

───────────
Word 3: ("Hello, World!")
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Response Content
উদ্দেশ্য: Response-এর কন্টেন্ট নির্ধারণ করে

───────────
Lines 8-9: def home(request):
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
হোমপেজ View তৈরি করার জন্য।

───────────
Line 10: return render(request, 'home.html', {'title': 'Home Page'})
────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template রেন্ডার করে Response রিটার্ন করার জন্য।

⚙️ এই লাইন কী করে (What this line does):

1. home.html Template লোড করে
2. Context (title) প্রয়োগ করে
3. HttpResponse তৈরি করে রিটার্ন করে

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template রেন্ডার হতো না।

───────────
Word 1: render
━━━━━━━━━━━━━━━━
অর্থ: Template রেন্ডার করা
উদ্দেশ্য: Template-এ Context প্রয়োগ করে HttpResponse তৈরি করে

───────────
Word 2: request
━━━━━━━━━━━━━━━━
অর্থ: HTTP Request
উদ্দেশ্য: বর্তমান Request

───────────
Word 3: 'home.html'
━━━━━━━━━━━━━━━━━━━
অর্থ: Template-এর নাম
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে

───────────
Word 4: {'title': 'Home Page'}
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Dictionary
উদ্দেশ্য: Template-এ ডেটা পাঠানোর জন্য

───────────
Lines 12-15: def about(request):
────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
About পেজ View তৈরি করার জন্য।

───────────
Line 13: context = { ... }
──────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ পাঠানোর জন্য Context তৈরি করার জন্য।

───────────
Line 16: return render(request, 'about.html', context)
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template রেন্ডার করে Response রিটার্ন করার জন্য।

---

৩৯.3 Request Object

৩৯.৩.১ Request Object-এর বৈশিষ্ট্য

```python
def my_view(request):
    # HTTP Method
    method = request.method  # 'GET', 'POST', 'PUT', 'DELETE', etc.
    
    # GET parameters
    search = request.GET.get('search', '')
    
    # POST parameters
    username = request.POST.get('username', '')
    
    # URL parameters
    user_id = request.resolver_match.kwargs.get('user_id')
    
    # User
    user = request.user  # Current user (authenticated or anonymous)
    
    # Session
    session_data = request.session.get('key', 'default')
    
    # Headers
    user_agent = request.META.get('HTTP_USER_AGENT', '')
    
    # Path
    path = request.path  # '/blog/123/'
    
    # Full path
    full_path = request.get_full_path()  # '/blog/123/?page=2'
    
    # Host
    host = request.get_host()  # 'example.com'
    
    # Is AJAX
    is_ajax = request.headers.get('x-requested-with') == 'XMLHttpRequest'
    
    return HttpResponse("OK")
```

৩৯.৩.2 Request Object-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: method = request.method
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
HTTP Method জানার জন্য (GET, POST, PUT, DELETE, ইত্যাদি)।

⚙️ এই লাইন কী করে (What this line does):
Request-এর HTTP Method পায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
কোন Method ব্যবহার করা হয়েছে তা জানা যেত না।

───────────
Word 1: method
━━━━━━━━━━━━━━━━
অর্থ: HTTP Method
উদ্দেশ্য: Request-এর Method সংরক্ষণের জন্য

───────────
Word 2: request.method
━━━━━━━━━━━━━━━━━━━
অর্থ: Request-এর HTTP Method
উদ্দেশ্য: GET, POST, PUT, DELETE ইত্যাদি জানার জন্য

───────────
Line: search = request.GET.get('search', '')
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এর Query Parameter (GET) থেকে মান নেওয়ার জন্য।

⚙️ এই লাইন কী করে (What this line does):
search প্যারামিটার GET করে, না থাকলে খালি স্ট্রিং রিটার্ন করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
GET প্যারামিটার অ্যাক্সেস করা কঠিন হতো।

───────────
Word 1: search
━━━━━━━━━━━━━━━━
অর্থ: সার্চ টার্ম
উদ্দেশ্য: সার্চ প্যারামিটার সংরক্ষণের জন্য

───────────
Word 2: request.GET
━━━━━━━━━━━━━━━━━━━
অর্থ: GET Parameters
উদ্দেশ্য: URL-এর Query Parameters অ্যাক্সেস করার জন্য

───────────
Word 3: .get('search', '')
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: কী দিয়ে মান নেওয়া
উদ্দেশ্য: search কী-এর মান নেওয়া, না থাকলে খালি স্ট্রিং

───────────
Line: username = request.POST.get('username', '')
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form থেকে POST ডেটা নেওয়ার জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
POST ডেটা অ্যাক্সেস করা কঠিন হতো।

───────────
Word 1: request.POST
━━━━━━━━━━━━━━━━━━━
অর্থ: POST Parameters
উদ্দেশ্য: Form থেকে POST ডেটা অ্যাক্সেস করার জন্য

───────────
Line: user = request.user
─────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
বর্তমান ব্যবহারকারী জানার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Authenticated বা Anonymous User অবজেক্ট পায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
কে লগইন করেছে তা জানা যেত না।

───────────
Word 1: request.user
━━━━━━━━━━━━━━━━━━━
অর্থ: বর্তমান ব্যবহারকারী
উদ্দেশ্য: User অবজেক্ট অ্যাক্সেস করার জন্য

───────────
Line: session_data = request.session.get('key', 'default')
──────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Session থেকে ডেটা নেওয়ার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Session-এ key-এর মান পায়, না থাকলে ডিফল্ট।

───────────
Word 1: request.session
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Session Data
উদ্দেশ্য: Session থেকে ডেটা অ্যাক্সেস করার জন্য

---

৩৯.4 Response Object

৩৯.৪.১ Response Object-এর প্রকারভেদ

```python
from django.http import HttpResponse, JsonResponse, HttpResponseRedirect
from django.shortcuts import render, redirect

# 1. HttpResponse
def simple_response(request):
    return HttpResponse("Hello, World!")

# 2. HttpResponse with status code
def status_response(request):
    return HttpResponse("Not Found", status=404)

# 3. HttpResponse with headers
def header_response(request):
    response = HttpResponse("OK")
    response['X-Custom-Header'] = 'Custom Value'
    return response

# 4. JsonResponse
def json_response(request):
    data = {'name': 'John', 'age': 25}
    return JsonResponse(data)

# 5. HttpResponseRedirect
def redirect_response(request):
    return HttpResponseRedirect('/home/')

# 6. redirect() shortcut
def redirect_shortcut(request):
    return redirect('home')

# 7. render() - Template
def render_response(request):
    return render(request, 'template.html', {'key': 'value'})
```

৩৯.৪.2 Response Object-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: return HttpResponse("Hello, World!")
─────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
সাধারণ HTTP Response তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
টেক্সট কন্টেন্ট সহ HttpResponse তৈরি করে।

───────────
Line: return HttpResponse("Not Found", status=404)
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Status Code সহ HTTP Response তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
404 Status Code সহ HttpResponse তৈরি করে।

───────────
Line: response['X-Custom-Header'] = 'Custom Value'
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Custom HTTP Header যোগ করার জন্য।

───────────
Line: return JsonResponse(data)
───────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
JSON Response তৈরি করার জন্য (API-র জন্য)।

⚙️ এই লাইন কী করে (What this line does):
Python Dictionary কে JSON-এ রূপান্তর করে Response তৈরি করে।

───────────
Line: return HttpResponseRedirect('/home/')
───────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ Redirect করার জন্য।

───────────
Line: return redirect('home')
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL নাম দিয়ে Redirect করার জন্য।

───────────
Line: return render(request, 'template.html', {'key': 'value'})
───────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template রেন্ডার করে Response তৈরি করার জন্য।

---

৩৯.5 View-এ Parameters

৩৯.৫.১ URL থেকে Parameters

```python
# urls.py
urlpatterns = [
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),
    path('user/<str:username>/', views.user_profile, name='user_profile'),
]

# views.py
def post_detail(request, post_id):
    # post_id হল Integer
    post = get_object_or_404(Post, id=post_id)
    return render(request, 'post_detail.html', {'post': post})

def user_profile(request, username):
    # username হল String
    user = get_object_or_404(User, username=username)
    return render(request, 'profile.html', {'user': user})
```

৩৯.৫.2 GET Parameters

```python
def search(request):
    query = request.GET.get('q', '')
    page = request.GET.get('page', 1)
    
    if query:
        results = Post.objects.filter(title__icontains=query)
    else:
        results = []
    
    return render(request, 'search.html', {
        'query': query,
        'results': results,
        'page': page
    })
```

৩৯.৫.3 POST Parameters

```python
def login(request):
    if request.method == 'POST':
        username = request.POST.get('username')
        password = request.POST.get('password')
        
        user = authenticate(request, username=username, password=password)
        if user is not None:
            login(request, user)
            return redirect('home')
        else:
            error = "Invalid credentials"
    else:
        error = None
    
    return render(request, 'login.html', {'error': error})
```

---

৩৯.6 View Decorators

৩৯.৬.১ Built-in Decorators

```python
from django.contrib.auth.decorators import login_required
from django.views.decorators.cache import cache_page
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.gzip import gzip_page
from django.views.decorators.http import require_http_methods, require_GET, require_POST

# Login required
@login_required
def dashboard(request):
    return render(request, 'dashboard.html')

# Cache page (15 minutes)
@cache_page(60 * 15)
def home(request):
    return render(request, 'home.html')

# CSRF exempt (for webhooks)
@csrf_exempt
def webhook(request):
    return JsonResponse({'status': 'ok'})

# Gzip compression
@gzip_page
def large_response(request):
    return render(request, 'large.html')

# Require specific methods
@require_GET
def get_data(request):
    return JsonResponse({'data': 'GET response'})

@require_POST
def post_data(request):
    return JsonResponse({'data': 'POST response'})

@require_http_methods(["GET", "POST"])
def api_view(request):
    if request.method == 'GET':
        return JsonResponse({'method': 'GET'})
    else:
        return JsonResponse({'method': 'POST'})
```

৩৯.৬.2 Custom Decorator

```python
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages

def role_required(role):
    """Decorator to check user role"""
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            if not request.user.is_authenticated:
                messages.error(request, "Please login first")
                return redirect('login')
            
            if request.user.role != role:
                messages.error(request, "You don't have permission")
                return redirect('home')
            
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator

# Usage
@role_required('teacher')
def create_course(request):
    return render(request, 'create_course.html')
```

---

৩৯.7 View-এর ব্যবহারিক উদাহরণ

৩৯.৭.১ CRUD Operations

```python
# views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from .models import Post
from .forms import PostForm

@login_required
def post_list(request):
    posts = Post.objects.filter(is_published=True).order_by('-created_at')
    return render(request, 'blog/post_list.html', {'posts': posts})

def post_detail(request, post_id):
    post = get_object_or_404(Post, id=post_id, is_published=True)
    return render(request, 'blog/post_detail.html', {'post': post})

@login_required
def post_create(request):
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES)
        if form.is_valid():
            post = form.save(commit=False)
            post.author = request.user
            post.save()
            messages.success(request, 'Post created successfully!')
            return redirect('post_detail', post_id=post.id)
    else:
        form = PostForm()
    
    return render(request, 'blog/post_form.html', {'form': form})

@login_required
def post_edit(request, post_id):
    post = get_object_or_404(Post, id=post_id, author=request.user)
    
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES, instance=post)
        if form.is_valid():
            form.save()
            messages.success(request, 'Post updated successfully!')
            return redirect('post_detail', post_id=post.id)
    else:
        form = PostForm(instance=post)
    
    return render(request, 'blog/post_form.html', {'form': form, 'post': post})

@login_required
def post_delete(request, post_id):
    post = get_object_or_404(Post, id=post_id, author=request.user)
    
    if request.method == 'POST':
        post.delete()
        messages.success(request, 'Post deleted successfully!')
        return redirect('post_list')
    
    return render(request, 'blog/post_confirm_delete.html', {'post': post})
```

---

───────────

📝 সারাংশ (Summary)

· View HTTP Request গ্রহণ করে এবং HTTP Response রিটার্ন করে
· Function-Based Views (FBVs) সাধারণ Python ফাংশন
· Request Object-এ method, GET, POST, user, session থাকে
· Response Object-এর প্রকার: HttpResponse, JsonResponse, HttpResponseRedirect
· View Parameters URL, GET, POST থেকে নেওয়া যায়
· Decorators View-তে অতিরিক্ত ফিচার যোগ করে
· render() Template রেন্ডার করে
· redirect() URL-এ Redirect করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
View-এ Business Logic বেশি রাখা Model বা Service-এ রাখুন
GET এবং POST মিক্স করা আলাদা করুন
request.user চেক না করা @login_required ব্যবহার করুন
render()-এ Context ভুলে যাওয়া Context দিতে হবে
return ভুলে যাওয়া সব View-এ return দিতে হবে

---

💡 পেশাদার টিপস (Professional Tips)

১. View-কে হালকা রাখুন: Business Logic Model বা Service-এ রাখুন।

2. Decorators ব্যবহার করুন: @login_required, @cache_page ইত্যাদি ব্যবহার করুন।
3. Class-Based Views ব্যবহার করুন: জটিল View-এর জন্য CBVs ব্যবহার করুন।

---

🏋️ ব্যায়াম (Exercises)

১. একটি View তৈরি করুন যা "Hello, World!" HttpResponse রিটার্ন করে।

২. একটি View তৈরি করুন যা home.html Template রেন্ডার করে।

৩. একটি View তৈরি করুন যা URL থেকে ID নিয়ে Model থেকে ডেটা দেখায়।

৪. @login_required ব্যবহার করে একটি View সুরক্ষিত করুন।

৫. একটি View তৈরি করুন যা Form POST ডেটা প্রসেস করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: সিম্পল ব্লগ

```python
# views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.core.paginator import Paginator
from .models import Post, Category
from .forms import PostForm

def home(request):
    posts = Post.objects.filter(is_published=True).order_by('-created_at')
    paginator = Paginator(posts, 10)
    page = request.GET.get('page')
    posts = paginator.get_page(page)
    categories = Category.objects.all()
    return render(request, 'blog/home.html', {
        'posts': posts,
        'categories': categories
    })

def post_detail(request, slug):
    post = get_object_or_404(Post, slug=slug, is_published=True)
    return render(request, 'blog/post_detail.html', {'post': post})

@login_required
def post_create(request):
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES)
        if form.is_valid():
            post = form.save(commit=False)
            post.author = request.user
            post.save()
            messages.success(request, 'Post published!')
            return redirect('post_detail', slug=post.slug)
    else:
        form = PostForm()
    return render(request, 'blog/post_form.html', {'form': form})

def category_view(request, slug):
    category = get_object_or_404(Category, slug=slug)
    posts = Post.objects.filter(category=category, is_published=True)
    return render(request, 'blog/category.html', {
        'category': category,
        'posts': posts
    })
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Views:

```python
# courses/views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.core.paginator import Paginator
from .models import Course, Enrollment
from .forms import CourseForm

def course_list(request):
    courses = Course.objects.filter(is_active=True).order_by('-created_at')
    paginator = Paginator(courses, 12)
    page = request.GET.get('page')
    courses = paginator.get_page(page)
    return render(request, 'courses/list.html', {'courses': courses})

def course_detail(request, course_id):
    course = get_object_or_404(Course, id=course_id, is_active=True)
    is_enrolled = False
    if request.user.is_authenticated:
        is_enrolled = Enrollment.objects.filter(
            student=request.user.student,
            course=course
        ).exists()
    return render(request, 'courses/detail.html', {
        'course': course,
        'is_enrolled': is_enrolled
    })

@login_required
def enroll_course(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    if request.method == 'POST':
        enrollment, created = Enrollment.objects.get_or_create(
            student=request.user.student,
            course=course
        )
        if created:
            messages.success(request, f'Enrolled in {course.title}!')
        else:
            messages.info(request, 'Already enrolled!')
        return redirect('course_detail', course_id=course.id)
    return redirect('course_detail', course_id=course_id)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Django View কী?

উত্তর: View হলো Django অ্যাপ্লিকেশনের একটি ফাংশন বা ক্লাস যা HTTP Request গ্রহণ করে এবং HTTP Response রিটার্ন করে। এটি Business Logic প্রয়োগ করে।

---

প্রশ্ন ২: FBV এবং CBV-এর মধ্যে পার্থক্য কী?

উত্তর: FBV (Function-Based View) Python ফাংশন, CBV (Class-Based View) Python ক্লাস। CBV বেশি ফিচার-rich, পুনরায় ব্যবহারযোগ্য, এবং জটিল View-এর জন্য ভালো।

---

প্রশ্ন ৩: render() এবং HttpResponse-এর মধ্যে পার্থক্য কী?

উত্তর: render() Template রেন্ডার করে HttpResponse তৈরি করে। HttpResponse সরাসরি Response তৈরি করে (Template ছাড়া)।

---

প্রশ্ন ৪: @login_required কী করে?

উত্তর: @login_required Decorator View-কে সুরক্ষিত করে। User লগইন না থাকলে Login Page-এ Redirect করে।

---

প্রশ্ন ৫: Request Object-এ কী কী থাকে?

উত্তর: Request Object-এ method (GET, POST), GET (Query Parameters), POST (Form Data), user (Current User), session (Session Data), META (Headers) থাকে।

---

প্রশ্ন ৬: GET এবং POST-এর মধ্যে পার্থক্য কী?

উত্তর: GET URL-এ ডেটা পাঠায় (Query Parameters), POST Request Body-তে ডেটা পাঠায়। GET Data সুরক্ষিত নয়, POST Data সুরক্ষিত। GET Data URL-এ দেখা যায়, POST Data দেখা যায় না।

---

প্রশ্ন ৭: redirect() কী করে?

উত্তর: redirect() URL-এ Redirect করে। এটি HttpResponseRedirect-এর শর্টকাট।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 39 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৪০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই