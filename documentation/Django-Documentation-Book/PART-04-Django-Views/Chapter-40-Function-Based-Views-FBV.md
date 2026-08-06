অধ্যায় ৪০: Function-Based Views (FBVs)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Introduction to Django Views সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Function-Based Views (FBVs) সম্পর্কে বিস্তারিত জানবো। FBVs হলো Django-র সবচেয়ে মৌলিক এবং সহজ View তৈরি করার পদ্ধতি। এটি একটি সাধারণ Python ফাংশন যা HTTP Request গ্রহণ করে এবং HTTP Response রিটার্ন করে। এই অধ্যায়ে আমরা FBVs-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Function-Based View কী এবং কেন এটি দরকার
• FBV-এর মৌলিক কাঠামো
• FBV-তে Request Handling (GET, POST, PUT, DELETE)
• FBV-তে Parameters
• FBV-তে Response Types
• FBV-তে Decorators
• FBV-তে Error Handling
• FBV-তে Context Processors
• FBV-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪০.১ Function-Based View কী?

৪০.১.১ FBV-এর সংজ্ঞা

Function-Based View (FBV) হলো একটি সাধারণ Python ফাংশন যা একটি HttpRequest অবজেক্ট গ্রহণ করে এবং একটি HttpResponse অবজেক্ট রিটার্ন করে। এটি Django-র View তৈরি করার সবচেয়ে মৌলিক এবং সহজ পদ্ধতি।

সহজ ভাষায়: FBV হলো একটি সাধারণ ফাংশন যা ব্যবহারকারীর অনুরোধ (Request) নিয়ে কাজ করে এবং উত্তর (Response) তৈরি করে।

৪০.১.2 FBV-এর সাদৃশ্য (Analogy)

FBV বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি ছোট দোকান চালান। একজন গ্রাহক আসে (Request), আপনি তার প্রয়োজন মতো জিনিস দেন (Process), এবং তাকে বিদায় জানান (Response)। প্রতিটি গ্রাহকের জন্য একই প্রক্রিয়া।

FBV ঠিক তেমনই—প্রতিটি Request-এর জন্য একটি ফাংশন কল হয়, কাজ করে, এবং Response রিটার্ন করে।

৪০.১.3 FBV-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
সহজ শেখা এবং বোঝা সহজ
সরাসরি কোড সরাসরি লেখা যায়
ফ্লেক্সিবল যেকোনো লজিক প্রয়োগ করা যায়
ডিবাগ করা সহজ সাধারণ ফাংশন ডিবাগ করা সহজ
ছোট Project-এর জন্য ভালো ছোট এবং মাঝারি Project-এর জন্য উপযুক্ত

---

৪০.2 FBV-এর মৌলিক কাঠামো

৪০.২.১ একটি সাধারণ FBV

```python
# views.py
from django.http import HttpResponse
from django.shortcuts import render

def hello_world(request):
    """
    একটি সহজ View যা "Hello, World!" রিটার্ন করে।
    
    Parameters:
    request (HttpRequest): HTTP Request অবজেক্ট
    
    Returns:
    HttpResponse: "Hello, World!" টেক্সট সহ Response
    """
    return HttpResponse("Hello, World!")

def home(request):
    """
    হোমপেজ View যা Template রেন্ডার করে।
    
    Parameters:
    request (HttpRequest): HTTP Request অবজেক্ট
    
    Returns:
    HttpResponse: রেন্ডার করা Template
    """
    context = {
        'title': 'Home Page',
        'welcome': 'Welcome to our site!'
    }
    return render(request, 'home.html', context)
```

৪০.২.2 FBV-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.http import HttpResponse
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
HTTP Response তৈরি করার জন্য HttpResponse ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.http মডিউল থেকে HttpResponse ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
HttpResponse ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
HttpResponse হলো Django-র সবচেয়ে মৌলিক Response ক্লাস। এটি HTTP Status Code, Headers, এবং Content ধারণ করে।

───────────
Word 1: from
━━━━━━━━━━━━━━━
অর্থ: থেকে
উদ্দেশ্য: মডিউল থেকে ইম্পোর্ট করার জন্য
Grammar: from module import something

───────────
Word 2: django.http
━━━━━━━━━━━━━━━━━━━
অর্থ: Django HTTP Module
উদ্দেশ্য: HTTP-সম্পর্কিত ক্লাস ও ফাংশন ধারণ করে
Internal Structure: django/http/__init__.py-তে সব HTTP ক্লাস সংজ্ঞায়িত

───────────
Word 3: import HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: HTTP Response ক্লাস
উদ্দেশ্য: HTTP Response তৈরি করার জন্য
Class Hierarchy: HttpResponse → HttpResponseBase → object

───────────
Line 2: from django.shortcuts import render
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template রেন্ডার করার জন্য render ফাংশন ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.shortcuts মডিউল থেকে render ফাংশন ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template রেন্ডার করা কঠিন হতো (আলাদাভাবে Template loader ব্যবহার করতে হতো)।

🧠 Internal Django Behaviour:
render() ফাংশন:

1. Template loader দিয়ে Template খোঁজে
2. Context প্রয়োগ করে
3. HttpResponse তৈরি করে
4. Status Code 200 সেট করে

───────────
Word 1: django.shortcuts
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Shortcuts Module
উদ্দেশ্য: সাধারণ কাজের জন্য শর্টকাট ফাংশন ধারণ করে
Contains: render(), redirect(), get_object_or_404(), get_list_or_404()

───────────
Word 2: render
━━━━━━━━━━━━━━━━
অর্থ: Template রেন্ডার করা
উদ্দেশ্য: Template-এ Context প্রয়োগ করে HttpResponse তৈরি করে
Syntax: render(request, template_name, context=None, content_type=None, status=None, using=None)

───────────
Lines 4-12: def hello_world(request):
─────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View ফাংশন তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
hello_world নামে একটি View ফাংশন ডিফাইন করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না, URL-এ গেলে Error দেখাত।

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন
উদ্দেশ্য: ফাংশন তৈরি করার জন্য
Grammar: def function_name(parameters):

───────────
Word 2: hello_world
━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: সাধারণত snake_case ব্যবহার করা হয়

───────────
Word 3: request
━━━━━━━━━━━━━━━━
অর্থ: HTTP Request অবজেক্ট
উদ্দেশ্য: ব্যবহারকারীর অনুরোধ গ্রহণ করার জন্য
Grammar: View-এর প্রথম প্যারামিটার সবসময় request
Type: django.http.HttpRequest

───────────
Lines 5-8: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Function-এর ডকুমেন্টেশন (Docstring) লেখার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Function-এর উদ্দেশ্য, প্যারামিটার, এবং রিটার্ন সম্পর্কে বর্ণনা দেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Function-এর ডকুমেন্টেশন থাকত না।

🧠 Internal Python Behaviour:
Docstring Function-এর __doc__ অ্যাট্রিবিউটে সংরক্ষিত হয়। help() ফাংশন দিয়ে দেখা যায়।

───────────
Line 9: return HttpResponse("Hello, World!")
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
HTTP Response তৈরি করে রিটার্ন করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
"Hello, World!" টেক্সট সহ HttpResponse তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
কোনো Response হতো না (View থেকে HttpResponse রিটার্ন করতে হয়)।

🧠 Internal Django Behaviour:

1. HttpResponse ক্লাসের Constructor কল হয়
2. Content সেট হয় ("Hello, World!")
3. Status Code ডিফল্ট ২০০ (OK) হয়
4. Content-Type ডিফল্ট text/html হয়

───────────
Word 1: return
━━━━━━━━━━━━━━━━
অর্থ: রিটার্ন
উদ্দেশ্য: ফাংশন থেকে মান ফেরত দেওয়ার জন্য
Grammar: return value

───────────
Word 2: HttpResponse
━━━━━━━━━━━━━━━━━━━
অর্থ: HTTP Response
উদ্দেশ্য: HTTP Response তৈরি করার জন্য
Class: django.http.HttpResponse
Constructor: HttpResponse(content='', content_type=None, status=200, reason=None, charset=None)

───────────
Word 3: ("Hello, World!")
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Response Content
উদ্দেশ্য: Response-এর কন্টেন্ট নির্ধারণ করে
Type: স্ট্রিং (String)

───────────
Lines 11-21: def home(request):
───────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
হোমপেজ View তৈরি করার জন্য।

───────────
Lines 12-15: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Function-এর ডকুমেন্টেশন।

───────────
Line 16: context = { ... }
──────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ পাঠানোর জন্য Context Dictionary তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
context ডিকশনারি তৈরি করে যা Template-এ Variable হিসেবে পাওয়া যায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template-এ কোনো ডেটা পাঠানো যেত না।

───────────
Word 1: context
━━━━━━━━━━━━━━━━
অর্থ: Context (প্রসঙ্গ)
উদ্দেশ্য: Template-এ ডেটা পাঠানোর জন্য
Type: Dictionary (dict)

───────────
Word 2: { 'title': 'Home Page', 'welcome': 'Welcome to our site!' }
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Data
উদ্দেশ্য: Template-এ Variable হিসেবে ব্যবহারের জন্য
Access in Template: {{ title }}, {{ welcome }}

───────────
Line 20: return render(request, 'home.html', context)
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template রেন্ডার করে Response রিটার্ন করার জন্য।

⚙️ এই লাইন কী করে (What this line does):

1. home.html Template লোড করে
2. Context প্রয়োগ করে
3. HttpResponse তৈরি করে রিটার্ন করে

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template রেন্ডার হতো না।

🧠 Internal Django Behaviour:

1. render() ফাংশন django.template.loader দিয়ে Template খোঁজে
2. django.template.Engine দিয়ে Template রেন্ডার করে
3. HttpResponse তৈরি করে Status Code ২০০ সহ

───────────
Word 1: render
━━━━━━━━━━━━━━━━
অর্থ: Template রেন্ডার করা
উদ্দেশ্য: Template-এ Context প্রয়োগ করে HttpResponse তৈরি করে
Syntax: render(request, template_name, context=None, content_type=None, status=None, using=None)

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
Search Path: TEMPLATES settings-এ DIRS এবং APP_DIRS অনুযায়ী খোঁজে

───────────
Word 4: context
━━━━━━━━━━━━━━━━
অর্থ: Context Dictionary
উদ্দেশ্য: Template-এ ডেটা পাঠানোর জন্য

---

৪০.৩ FBV-তে Request Handling

৪০.৩.১ GET Request Handling

```python
def get_request_view(request):
    """
    GET Request প্রসেস করে।
    """
    # GET প্যারামিটার নেওয়া
    name = request.GET.get('name', 'Guest')
    age = request.GET.get('age', 0)
    
    # Query String দেখা
    query_string = request.META.get('QUERY_STRING', '')
    
    # URL থেকে প্যারামিটার
    # urls.py: path('user/<int:user_id>/', views.user_detail)
    # user_id = request.resolver_match.kwargs.get('user_id')
    
    context = {
        'name': name,
        'age': age,
        'query_string': query_string
    }
    return render(request, 'get_example.html', context)
```

৪০.৩.2 POST Request Handling

```python
from django.contrib import messages

def post_request_view(request):
    """
    POST Request প্রসেস করে।
    """
    if request.method == 'POST':
        # POST ডেটা নেওয়া
        username = request.POST.get('username', '')
        email = request.POST.get('email', '')
        password = request.POST.get('password', '')
        
        # ডেটা ভ্যালিডেশন
        errors = {}
        if not username:
            errors['username'] = 'Username is required'
        if not email:
            errors['email'] = 'Email is required'
        if '@' not in email:
            errors['email'] = 'Invalid email format'
        if len(password) < 8:
            errors['password'] = 'Password must be at least 8 characters'
        
        if errors:
            # Error থাকলে ফর্ম ফিরিয়ে দেয়
            return render(request, 'post_example.html', {
                'errors': errors,
                'username': username,
                'email': email
            })
        
        # সফল হলে
        messages.success(request, 'User created successfully!')
        return redirect('success_page')
    
    # GET Request
    return render(request, 'post_example.html')
```

৪০.৩.3 GET এবং POST একসাথে

```python
def form_view(request):
    """
    GET এবং POST উভয় Request প্রসেস করে।
    """
    if request.method == 'POST':
        # POST Request প্রসেস
        name = request.POST.get('name')
        email = request.POST.get('email')
        
        # ডেটা সেভ
        # ...
        
        messages.success(request, 'Form submitted successfully!')
        return redirect('success')
    
    # GET Request
    context = {
        'title': 'Contact Form',
        'action': '/contact/'
    }
    return render(request, 'form.html', context)
```

৪০.৩.4 PUT এবং DELETE Request Handling

```python
import json
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt
def api_view(request):
    """
    REST API View (PUT, DELETE সহ)।
    """
    if request.method == 'GET':
        data = {'message': 'GET request'}
        return JsonResponse(data)
    
    elif request.method == 'POST':
        try:
            data = json.loads(request.body)
            return JsonResponse({'message': 'POST request', 'data': data}, status=201)
        except json.JSONDecodeError:
            return JsonResponse({'error': 'Invalid JSON'}, status=400)
    
    elif request.method == 'PUT':
        try:
            data = json.loads(request.body)
            return JsonResponse({'message': 'PUT request', 'data': data})
        except json.JSONDecodeError:
            return JsonResponse({'error': 'Invalid JSON'}, status=400)
    
    elif request.method == 'DELETE':
        # DELETE লজিক
        return JsonResponse({'message': 'DELETE request'}, status=204)
    
    else:
        return JsonResponse({'error': 'Method not allowed'}, status=405)
```

---

৪০.4 FBV-তে Parameters

৪০.৪.১ URL Parameters

```python
# urls.py
urlpatterns = [
    path('blog/<int:post_id>/', views.post_detail, name='post_detail'),
    path('user/<str:username>/', views.user_profile, name='user_profile'),
    path('archive/<int:year>/<int:month>/', views.archive, name='archive'),
]

# views.py
def post_detail(request, post_id):
    """
    URL থেকে Integer Parameter নেয়।
    """
    # post_id হল Integer
    post = get_object_or_404(Post, id=post_id)
    return render(request, 'post_detail.html', {'post': post})

def user_profile(request, username):
    """
    URL থেকে String Parameter নেয়।
    """
    # username হল String
    user = get_object_or_404(User, username=username)
    return render(request, 'profile.html', {'user': user})

def archive(request, year, month):
    """
    URL থেকে একাধিক Parameter নেয়।
    """
    # year এবং month হল Integer
    posts = Post.objects.filter(created_at__year=year, created_at__month=month)
    return render(request, 'archive.html', {
        'posts': posts,
        'year': year,
        'month': month
    })
```

৪০.৪.2 GET Parameters

```python
def search_view(request):
    """
    Query Parameters থেকে ডেটা নেয়।
    """
    # GET প্যারামিটার
    query = request.GET.get('q', '')
    page = request.GET.get('page', 1)
    category = request.GET.get('category', '')
    sort = request.GET.get('sort', 'newest')
    
    # ভ্যালিডেশন
    try:
        page = int(page)
    except ValueError:
        page = 1
    
    # ফিল্টারিং
    posts = Post.objects.all()
    if query:
        posts = posts.filter(title__icontains=query)
    if category:
        posts = posts.filter(category__slug=category)
    
    # সর্টিং
    if sort == 'newest':
        posts = posts.order_by('-created_at')
    elif sort == 'oldest':
        posts = posts.order_by('created_at')
    
    # URL তৈরি (Template-এ ব্যবহারের জন্য)
    current_url = request.path
    query_params = request.GET.copy()
    
    return render(request, 'search.html', {
        'posts': posts,
        'query': query,
        'page': page,
        'category': category,
        'sort': sort,
        'current_url': current_url,
        'query_params': query_params
    })
```

---

৪০.5 FBV-তে Response Types

৪০.৫.১ HttpResponse

```python
from django.http import HttpResponse

def simple_response(request):
    # Plain text
    return HttpResponse("Hello, World!")
    
    # HTML
    html = "<h1>Hello</h1><p>World</p>"
    return HttpResponse(html)
    
    # Custom status code
    return HttpResponse("Not Found", status=404)
    
    # Custom headers
    response = HttpResponse("OK")
    response['X-Custom-Header'] = 'Custom Value'
    response['Cache-Control'] = 'no-cache'
    return response
```

৪০.৫.2 JsonResponse

```python
from django.http import JsonResponse

def json_response(request):
    """
    JSON Response তৈরি করে।
    """
    data = {
        'status': 'success',
        'data': {
            'id': 1,
            'name': 'John Doe',
            'email': 'john@example.com',
            'created_at': '2024-01-01T00:00:00Z'
        },
        'message': 'Data retrieved successfully'
    }
    
    # JSON Response
    return JsonResponse(data)
    
    # JSON Response with status code
    return JsonResponse(data, status=201)
    
    # JSON Response with extra headers
    response = JsonResponse(data)
    response['X-API-Version'] = '1.0'
    return response
```

৪০.৫.3 HttpResponseRedirect

```python
from django.http import HttpResponseRedirect
from django.shortcuts import redirect

def redirect_example(request):
    """
    Redirect করার বিভিন্ন উপায়।
    """
    # 1. URL String
    return HttpResponseRedirect('/home/')
    
    # 2. URL Name
    return HttpResponseRedirect(reverse('home'))
    
    # 3. redirect() shortcut
    return redirect('home')
    
    # 4. redirect with parameters
    return redirect('post_detail', post_id=123)
    
    # 5. Permanent redirect
    return HttpResponseRedirect('/new-url/', status=301)
```

৪০.৫.4 FileResponse

```python
from django.http import FileResponse
import os

def file_download(request, file_id):
    """
    File Download Response তৈরি করে।
    """
    # File পাথ
    file_path = f'/path/to/files/{file_id}.pdf'
    
    if not os.path.exists(file_path):
        return HttpResponse("File not found", status=404)
    
    # FileResponse
    response = FileResponse(open(file_path, 'rb'))
    response['Content-Type'] = 'application/pdf'
    response['Content-Disposition'] = f'attachment; filename="file_{file_id}.pdf"'
    return response
```

---

৪০.6 FBV-তে Decorators

৪০.৬.১ Built-in Decorators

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

# CSRF exempt
@csrf_exempt
def webhook(request):
    return JsonResponse({'status': 'ok'})

# Gzip compression
@gzip_page
def large_response(request):
    return render(request, 'large.html')

# Require GET
@require_GET
def get_data(request):
    return JsonResponse({'data': 'GET response'})

# Require POST
@require_POST
def post_data(request):
    return JsonResponse({'data': 'POST response'})

# Require specific methods
@require_http_methods(["GET", "POST"])
def api_view(request):
    if request.method == 'GET':
        return JsonResponse({'method': 'GET'})
    else:
        return JsonResponse({'method': 'POST'})
```

৪০.৬.2 Multiple Decorators

```python
from django.contrib.auth.decorators import login_required
from django.views.decorators.cache import cache_page
from django.views.decorators.http import require_http_methods

# Multiple decorators (অর্ডার গুরুত্বপূর্ণ)
@login_required
@cache_page(60 * 15)
@require_http_methods(["GET"])
def user_dashboard(request):
    """
    User Dashboard - Login Required, Cached, GET only.
    """
    return render(request, 'dashboard.html')

# Decorator order: নিচ থেকে উপরে প্রয়োগ হয়
# 1. @require_http_methods(["GET"])
# 2. @cache_page(60 * 15)
# 3. @login_required
# মানে: প্রথমে GET চেক, তারপর Cache, তারপর Login
```

৪০.৬.3 Custom Decorator

```python
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages

def role_required(role):
    """
    Custom Decorator - User Role চেক করে।
    
    Parameters:
    role (str): প্রয়োজনীয় Role ('admin', 'teacher', 'student')
    
    Returns:
    function: Decorated View
    """
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            # User Authenticated কিনা চেক
            if not request.user.is_authenticated:
                messages.error(request, "Please login first")
                return redirect('login')
            
            # User Role চেক
            if request.user.role != role:
                messages.error(request, f"You need {role} role to access this page")
                return redirect('home')
            
            # Permission থাকলে View কল
            return view_func(request, *args, **kwargs)
        return wrapper
    return decorator

# Usage
@role_required('teacher')
def create_course(request):
    return render(request, 'create_course.html')

@role_required('admin')
def admin_panel(request):
    return render(request, 'admin_panel.html')
```

---

৪০.7 FBV-তে Error Handling

৪০.৭.১ try-except

```python
def safe_operation(request):
    """
    Exception Handling সহ View।
    """
    try:
        # Risk অপারেশন
        data = process_data()
        return render(request, 'success.html', {'data': data})
    except ValueError as e:
        # ValueError হ্যান্ডেল
        return render(request, 'error.html', {'error': str(e)}, status=400)
    except PermissionError as e:
        # PermissionError হ্যান্ডেল
        return render(request, 'error.html', {'error': 'Permission denied'}, status=403)
    except Exception as e:
        # সাধারণ Exception
        return render(request, 'error.html', {'error': 'Something went wrong'}, status=500)
```

৪০.৭.2 get_object_or_404

```python
from django.shortcuts import get_object_or_404

def post_detail(request, post_id):
    """
    get_object_or_404 ব্যবহার করে Error Handling।
    """
    # Object না পেলে 404 Error
    post = get_object_or_404(Post, id=post_id, is_published=True)
    
    # Object পেলে normal flow
    return render(request, 'post_detail.html', {'post': post})
```

৪০.৭.3 raise Http404

```python
from django.http import Http404

def post_detail(request, post_id):
    """
    raise Http404 ব্যবহার করে Error Handling।
    """
    try:
        post = Post.objects.get(id=post_id, is_published=True)
    except Post.DoesNotExist:
        raise Http404("Post not found")
    
    return render(request, 'post_detail.html', {'post': post})
```

---

৪০.8 FBV-এর ব্যবহারিক উদাহরণ

৪০.৮.১ Blog Post CRUD

```python
# views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.core.paginator import Paginator
from .models import Post, Category
from .forms import PostForm

def post_list(request):
    """
    Blog Post List View.
    """
    posts = Post.objects.filter(is_published=True).order_by('-created_at')
    
    # Pagination
    paginator = Paginator(posts, 10)
    page = request.GET.get('page')
    posts = paginator.get_page(page)
    
    # Categories
    categories = Category.objects.all()
    
    return render(request, 'blog/post_list.html', {
        'posts': posts,
        'categories': categories,
        'title': 'Blog'
    })

def post_detail(request, slug):
    """
    Blog Post Detail View.
    """
    post = get_object_or_404(Post, slug=slug, is_published=True)
    
    # Related posts
    related_posts = Post.objects.filter(
        category=post.category,
        is_published=True
    ).exclude(id=post.id)[:5]
    
    return render(request, 'blog/post_detail.html', {
        'post': post,
        'related_posts': related_posts
    })

@login_required
def post_create(request):
    """
    Blog Post Create View.
    """
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES)
        if form.is_valid():
            post = form.save(commit=False)
            post.author = request.user
            post.save()
            messages.success(request, 'Post published successfully!')
            return redirect('post_detail', slug=post.slug)
    else:
        form = PostForm()
    
    return render(request, 'blog/post_form.html', {
        'form': form,
        'title': 'Create Post'
    })

@login_required
def post_edit(request, slug):
    """
    Blog Post Edit View.
    """
    post = get_object_or_404(Post, slug=slug, author=request.user)
    
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES, instance=post)
        if form.is_valid():
            form.save()
            messages.success(request, 'Post updated successfully!')
            return redirect('post_detail', slug=post.slug)
    else:
        form = PostForm(instance=post)
    
    return render(request, 'blog/post_form.html', {
        'form': form,
        'post': post,
        'title': 'Edit Post'
    })

@login_required
def post_delete(request, slug):
    """
    Blog Post Delete View.
    """
    post = get_object_or_404(Post, slug=slug, author=request.user)
    
    if request.method == 'POST':
        post.delete()
        messages.success(request, 'Post deleted successfully!')
        return redirect('post_list')
    
    return render(request, 'blog/post_confirm_delete.html', {'post': post})
```

---

───────────

📝 সারাংশ (Summary)

· Function-Based View (FBV) হলো সাধারণ Python ফাংশন যা Request নেয় এবং Response রিটার্ন করে
· request.method দিয়ে HTTP Method চেক করা যায়
· request.GET দিয়ে Query Parameters নেওয়া যায়
· request.POST দিয়ে Form Data নেওয়া যায়
· render() Template রেন্ডার করে
· redirect() URL-এ Redirect করে
· Decorators View-তে অতিরিক্ত ফিচার যোগ করে
· get_object_or_404() Object না পেলে 404 Error দেয়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
return ভুলে যাওয়া সব View-এ return দিতে হবে
GET এবং POST মিক্স করা আলাদা করুন
request.user চেক না করা @login_required ব্যবহার করুন
CSRF Token ভুলে যাওয়া Form-এ {% csrf_token %} দিন
Exception না হ্যান্ডেল try-except ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. View-কে হালকা রাখুন: Business Logic Model বা Service-এ রাখুন।

2. Decorators ব্যবহার করুন: @login_required, @cache_page ইত্যাদি।
3. Error Handling করুন: get_object_or_404, try-except ব্যবহার করুন।
4. Docstring লিখুন: প্রতিটি View-এর ডকুমেন্টেশন লিখুন।

---

🏋️ ব্যায়াম (Exercises)

১. একটি FBV তৈরি করুন যা "Hello, World!" রিটার্ন করে।

২. একটি FBV তৈরি করুন যা home.html Template রেন্ডার করে।

৩. একটি FBV তৈরি করুন যা URL থেকে ID নিয়ে Model থেকে ডেটা দেখায়।

৪. একটি FBV তৈরি করুন যা Form POST ডেটা প্রসেস করে।

৫. @login_required ব্যবহার করে একটি FBV সুরক্ষিত করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: FBV ব্লগ

```python
# views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.core.paginator import Paginator
from .models import Post, Category
from .forms import PostForm

def home(request):
    """Home Page with latest posts"""
    posts = Post.objects.filter(is_published=True).order_by('-created_at')[:6]
    categories = Category.objects.all()
    return render(request, 'blog/home.html', {
        'posts': posts,
        'categories': categories
    })

def post_list(request):
    """All posts with pagination"""
    posts = Post.objects.filter(is_published=True).order_by('-created_at')
    paginator = Paginator(posts, 10)
    page = request.GET.get('page')
    posts = paginator.get_page(page)
    return render(request, 'blog/post_list.html', {'posts': posts})

def post_detail(request, slug):
    """Single post detail"""
    post = get_object_or_404(Post, slug=slug, is_published=True)
    return render(request, 'blog/post_detail.html', {'post': post})

def category_view(request, slug):
    """Posts by category"""
    category = get_object_or_404(Category, slug=slug)
    posts = Post.objects.filter(category=category, is_published=True)
    return render(request, 'blog/category.html', {
        'category': category,
        'posts': posts
    })

@login_required
def post_create(request):
    """Create new post"""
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

@login_required
def post_edit(request, slug):
    """Edit existing post"""
    post = get_object_or_404(Post, slug=slug, author=request.user)
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES, instance=post)
        if form.is_valid():
            form.save()
            messages.success(request, 'Post updated!')
            return redirect('post_detail', slug=post.slug)
    else:
        form = PostForm(instance=post)
    return render(request, 'blog/post_form.html', {'form': form, 'post': post})

@login_required
def post_delete(request, slug):
    """Delete post"""
    post = get_object_or_404(Post, slug=slug, author=request.user)
    if request.method == 'POST':
        post.delete()
        messages.success(request, 'Post deleted!')
        return redirect('post_list')
    return render(request, 'blog/post_confirm_delete.html', {'post': post})
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ FBVs:

```python
# courses/views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.core.paginator import Paginator
from .models import Course, Enrollment
from .forms import CourseForm

def course_list(request):
    """List all active courses with pagination"""
    courses = Course.objects.filter(is_active=True).order_by('-created_at')
    paginator = Paginator(courses, 12)
    page = request.GET.get('page')
    courses = paginator.get_page(page)
    return render(request, 'courses/list.html', {'courses': courses})

def course_detail(request, course_id):
    """Course detail view"""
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
    """Enroll user in a course"""
    if request.method == 'POST':
        course = get_object_or_404(Course, id=course_id)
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

@login_required
def course_create(request):
    """Create new course (teacher only)"""
    if request.user.role != 'teacher':
        messages.error(request, 'Only teachers can create courses')
        return redirect('home')
    
    if request.method == 'POST':
        form = CourseForm(request.POST, request.FILES)
        if form.is_valid():
            course = form.save(commit=False)
            course.teacher = request.user
            course.save()
            messages.success(request, 'Course created!')
            return redirect('course_detail', course_id=course.id)
    else:
        form = CourseForm()
    return render(request, 'courses/form.html', {'form': form})
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Function-Based View কী?

উত্তর: FBV হলো একটি সাধারণ Python ফাংশন যা HttpRequest গ্রহণ করে এবং HttpResponse রিটার্ন করে। এটি Django-র সবচেয়ে সহজ View তৈরি করার পদ্ধতি।

---

প্রশ্ন ২: FBV এবং CBV-এর মধ্যে পার্থক্য কী?

উত্তর: FBV সাধারণ Python ফাংশন, CBV Python ক্লাস। CBV বেশি ফিচার-rich, পুনরায় ব্যবহারযোগ্য, এবং জটিল View-এর জন্য ভালো। FBV সহজ এবং ছোট Project-এর জন্য ভালো।

---

প্রশ্ন ৩: request.method কী করে?

উত্তর: request.method HTTP Method জানায় (GET, POST, PUT, DELETE, ইত্যাদি)। এটি দিয়ে কোন ধরনের Request তা চেক করা যায়।

---

প্রশ্ন ৪: @login_required Decorator কী করে?

উত্তর: @login_required View-কে সুরক্ষিত করে। User লগইন না থাকলে Login Page-এ Redirect করে।

---

প্রশ্ন ৫: get_object_or_404() কী করে?

উত্তর: get_object_or_404() Model থেকে Object খোঁজে। না পেলে 404 Error দেয়। এটি Manual Error Handling-এর শর্টকাট।

---

প্রশ্ন ৬: GET এবং POST Request-এর মধ্যে পার্থক্য কী?

উত্তর: GET URL-এ ডেটা পাঠায় (Query Parameters), POST Request Body-তে ডেটা পাঠায়। GET Data সুরক্ষিত নয়, POST Data সুরক্ষিত। GET Data URL-এ দেখা যায়, POST Data দেখা যায় না।

---

প্রশ্ন ৭: render() এবং HttpResponse-এর মধ্যে পার্থক্য কী?

উত্তর: render() Template রেন্ডার করে HttpResponse তৈরি করে। HttpResponse সরাসরি Response তৈরি করে (Template ছাড়া)। render() Template + Context ব্যবহার করে, HttpResponse() সরাসরি Content ব্যবহার করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪০ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 40 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৪১-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই