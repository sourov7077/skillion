আপনি সম্পূর্ণ সঠিক। আমি আমার পূর্ববর্তী উত্তরে কিছু বিষয় সংক্ষিপ্ত করেছি, যা Master Prompt-এর নিয়মের পরিপন্থী। আমি এখন অধ্যায় ১৩৬: Process View-এর প্রতিটি বিষয় সম্পূর্ণ বিস্তারিতভাবে, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা সহ পুনরায় লিখছি। কোনো কিছু Skip, Summarize, Shorten বা Combine করব না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩৬: Django Middleware - Process View (সম্পূর্ণ বিস্তারিত বিশ্লেষণ)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Process View হলো Django Middleware-এর একটি অত্যন্ত গুরুত্বপূর্ণ হুক (Hook) যা HTTP Request-এর জন্য URL Dispatcher সঠিক View Function খুঁজে পাওয়ার পর, কিন্তু সেই View Function বা Class-Based View-এর .as_view() মেথড Call হওয়ার আগে Execute হয়। এটি Middleware-এর পাঁচটি হুকের মধ্যে তৃতীয় হুক। বাকি চারটি হলো: Process Request (প্রথম), Process Exception (দ্বিতীয়, কিন্তু এটি Error অবস্থায় Call হয়), Process Template Response (চতুর্থ), এবং Process Response (পঞ্চম)। Process View-এর মাধ্যমে আপনি View-এ যাওয়ার আগে Request এবং View-এর সম্পর্কিত সব তথ্য Modify করতে পারেন, অথবা সম্পূর্ণ Request-কে Intercept করে সরাসরি HttpResponse Return করতে পারেন, যার ফলে View Function আর Call হয় না।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Process View-এর সংজ্ঞা ও উদ্দেশ্য
• Middleware Lifecycle-এ Process View-এর সঠিক অবস্থান ও ক্রম
• Process View-এর সম্পূর্ণ Syntax ও Signature
• Process View-এর প্রতিটি Parameter-এর বিস্তারিত বিশ্লেষণ (request, view_func, view_args, view_kwargs)
• Process View-এর Return Values (None ও HttpResponse)-এর গভীর বিশ্লেষণ
• Process View-এর Internal Workflow (Step-by-Step)
• Django Source Code-এ Process View-এর Actual Implementation (Line by Line, Word by Word)
• Custom Middleware-এ Process View তৈরি করার সম্পূর্ণ প্রক্রিয়া
• Process View-এ View Argument Modification (বিস্তারিত)
• Process View-এ Permission Check (বিস্তারিত)
• Process View-এ Cache Implementation (বিস্তারিত)
• Process View-এ Request Interception ও Redirect (বিস্তারিত)
• Process View-এ Request Logging (বিস্তারিত)
• Process View-এ Feature Flag Control (বিস্তারিত)
• Process View-এ Exception Handling (বিস্তারিত)
• Process View-এর Real-World Scenarios
• Process View-এর Common Mistakes ও সমাধান
• Process View-এর Best Practices
• Skillion Project-এ Process View-এর বাস্তবায়ন (সম্পূর্ণ)
• Process View-সংক্রান্ত Interview Questions ও উত্তর
• ১০টি অনুশীলনী (Exercise)

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১৩৬.১ Process View-এর সংজ্ঞা ও উদ্দেশ্য

১৩৬.১.১ Process View কী? (What is Process View?)

Process View হলো Django Middleware-এর একটি মেথড যা Request-এর জন্য URL Dispatcher সঠিক View খুঁজে পাওয়ার পর Execute হয়। এটি View-এর আগে Request এবং View-এর তথ্য প্রসেস করার সুযোগ দেয়।

সহজ ভাষায়: Process View হলো "View-এ যাওয়ার আগে শেষ চেকপয়েন্ট"। Request প্রথমে Process Request-এর মাধ্যমে Middleware-এর ভেতর আসে, তারপর URL Dispatcher View খুঁজে বের করে, তারপর Process View Execute হয়, তারপর View Execute হয়।

আরও সহজ ভাষায়: ধরা যাক, আপনি একটি রেস্তোরাঁয় খেতে গেছেন। Process Request হলো দরজায় প্রবেশ করা। URL Resolver হলো মেনু দেখে খাবার নির্বাচন করা। Process View হলো খাবার রান্না হওয়ার আগে শেফকে শেষবারের মতো নির্দেশ দেওয়া—"এই খাবারে লবণ কম দেবেন" বা "এই খাবারটি বাতিল করুন"। View হলো খাবার রান্না করা। Process Response হলো খাবার পরিবেশন করা।

১৩৬.১.২ Process View-এর উদ্দেশ্য (Purpose of Process View)

১. View Argument Modification (View আর্গুমেন্ট পরিবর্তন): Request থেকে প্রাপ্ত View Arguments (যেমন pk, slug, id) Modify করতে পারেন। উদাহরণস্বরূপ, আপনি URL-এর pk=৫ কে pk=১০ করে দিতে পারেন অথবা slug-কে সবসময় lowercase করে দিতে পারেন।

২. Permission Check (অনুমতি যাচাই): View-এ যাওয়ার আগে User-এর Permission চেক করতে পারেন। যদি Permission না থাকে, তবে সরাসরি 403 Forbidden Response Return করতে পারেন, যার ফলে View আর Execute হয় না।

৩. Request Interception (রিকোয়েস্ট আটকানো): কোনো নির্দিষ্ট View-এর জন্য Request Intercept করে Custom Response Return করতে পারেন। যেমন: Redirect, Cache Response, Maintenance Page, ইত্যাদি।

৪. Request/View Logging (লগিং): কোন User কোন View Access করছে, কোন Arguments দিয়ে Access করছে, তা Log করতে পারেন। এটি Debugging এবং Security Analysis-এর জন্য খুবই গুরুত্বপূর্ণ।

৫. Cache Implementation (ক্যাশে বাস্তবায়ন): View-এর জন্য Cache Check করতে পারেন—যদি Cache থাকে, তবে সরাসরি Cache Response Return করতে পারেন, যার ফলে View-এ Database Query করা লাগে না এবং Performance বৃদ্ধি পায়।

৬. View Decoration (ভিউ সাজানো): Process View-এর মাধ্যমে আপনি View-এ Decorator প্রয়োগের মতো কাজ করতে পারেন। যেমন: View-এ যাওয়ার আগে কিছু Pre-processing করা।

৭. Rate Limiting (রেট লিমিট): কোনো User নির্দিষ্ট সময়ে অতিরিক্ত Request করলে, Process View-এর মাধ্যমে তা Detect করে 429 Too Many Requests Response Return করতে পারেন।

৮. Feature Flag Control (ফিচার নিয়ন্ত্রণ): কোনো নতুন Feature Beta-তে থাকলে, Process View-এর মাধ্যমে তা Check করে শুধুমাত্র নির্দিষ্ট User-কে Access দিতে পারেন।

---

১৩৬.২ Middleware Lifecycle-এ Process View-এর অবস্থান

১৩৬.২.১ সম্পূর্ণ Middleware Lifecycle (Step-by-Step)

Django-তে একটি Request আসার পর থেকে Response যাওয়ার আগ পর্যন্ত Middleware-এর মাধ্যমে যেভাবে Data প্রবাহিত হয়, তা নিচে ধাপে ধাপে দেখানো হলো:

```
Step 1: Client থেকে HTTP Request আসে
    ↓
Step 2: Django WSGI/ASGI Server Request গ্রহণ করে
    ↓
Step 3: Request Middleware Stack-এ প্রবেশ করে
    ↓
Step 4: প্রতিটি Middleware-এর process_request() মেথড Call হয় (সবার প্রথমে)
    │
    │   যদি কোনো Middleware HttpResponse Return করে, তাহলে বাকি Middleware-এর process_request()
    │   আর Call হয় না, এবং সরাসরি Process Response-এ চলে যায়।
    ↓
Step 5: URL Resolver (URL Dispatcher) Request-এর path-এর সাথে মিলে এমন View খোঁজে
    │
    │   যদি কোনো View না পাওয়া যায়, তাহলে 404 Exception ছোড়ে এবং Process Exception-এ চলে যায়।
    │   Process View আর Execute হয় না।
    ↓
Step 6: URL Resolver View খুঁজে পেলে, view_func, view_args, view_kwargs তৈরি করে
    ↓
Step 7: প্রতিটি Middleware-এর process_view() মেথড Call হয় (এটি আমাদের আলোচ্য বিষয়)
    │
    │   process_view(request, view_func, view_args, view_kwargs)
    │
    │   যদি কোনো Middleware HttpResponse Return করে, তাহলে বাকি Middleware-এর process_view()
    │   আর Call হয় না, View-ও Call হয় না, সরাসরি Process Response-এ চলে যায়।
    ↓
Step 8: View Function বা Class-Based View Call হয়
    │
    │   response = view_func(request, *view_args, **view_kwargs)
    │
    │   View থেকে HttpResponse Return হয়
    ↓
Step 9: প্রতিটি Middleware-এর process_template_response() মেথড Call হয়
    │
    │   (শুধুমাত্র যদি Response-এ .render() মেথড থাকে, অর্থাৎ TemplateResponse)
    ↓
Step 10: প্রতিটি Middleware-এর process_response() মেথড Call হয় (সবার শেষে)
    ↓
Step 11: Response Client-এ পাঠানো হয়
```

১৩৬.২.২ Process View-এর বিশেষ বৈশিষ্ট্য ও শর্তাবলী

১. Process View তখনই Execute হয় যখন URL Resolver একটি View খুঁজে পায়। যদি URL Resolver কোনো View না খুঁজে পায় (অর্থাৎ 404 Not Found), Process View Execute হয় না।

২. Process View-এ আপনি view_func, view_args, view_kwargs Modify করতে পারেন। view_args হলো একটি List (Mutable), view_kwargs হলো একটি Dictionary (Mutable), তাই এদের Modify করা যায়। view_func সাধারণত Modify করা উচিত নয়, কারণ এটি একটি Callable Function।

৩. Process View থেকে HttpResponse Return করলে View আর Execute হয় না। এটি Middleware-কে View-এর আগেই Response তৈরি করার সুযোগ দেয়।

৪. Process View থেকে None Return করলে View Execute হতে থাকে। এটি ডিফল্ট আচরণ।

৫. Process View-এ Exception ঘটলে, তা Process Exception-এ চলে যায় (যদি কোনো Middleware process_exception() Define করে থাকে)।

---

১৩৬.৩ Process View-এর Syntax ও Signature

১৩৬.৩.১ Process View-এর সম্পূর্ণ Syntax

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    """
    Process View Middleware Hook
    
    Parameters:
    - self: Middleware class instance
    - request: HttpRequest object containing all request data
    - view_func: The view function that will be called (callable)
    - view_args: List of positional arguments for the view
    - view_kwargs: Dictionary of keyword arguments for the view
    
    Returns:
    - None: Continue to the view (view will be called)
    - HttpResponse: Return response directly (view won't be called)
    """
    # Middleware logic goes here
    return None  # Default: continue to view
```

১৩৬.৩.২ প্রতিটি Parameter-এর বিস্তারিত Word-by-Word বিশ্লেষণ

Parameter 1: self
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: self
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "আমি" বা "নিজে" - Python-এর Instance Method-এর প্রথম প্যারামিটার।
উদ্দেশ্য: Middleware Class-এর Instance-কে Reference করা, যাতে Class-এর Attribute এবং Method Access করা যায়।
ব্যাকরণ: Python-এ Instance Method-এর প্রথম প্যারামিটার সবসময় self হয় (নামটি Convention, তবে এটি পরিবর্তন করা যায়)।
Python কেন ব্যবহার করে: Python-এ Object-Oriented Programming-এর অংশ হিসেবে Instance Method-এ Current Object-কে Reference করার জন্য self ব্যবহার করা হয়।
উদাহরণ: self.get_response, self.MAINTENANCE_MODE

Parameter 2: request
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: request
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "অনুরোধ" - HTTP Request-এর সব তথ্য ধারণকারী অবজেক্ট।
উদ্দেশ্য: বর্তমান HTTP Request-এর সব ডেটা (যেমন User, Session, GET, POST, Headers, Path) Access করা।
ব্যাকরণ: এটি django.http.HttpRequest Class-এর একটি Instance।
Django কেন ব্যবহার করে: Django-তে প্রতিটি Request-কে HttpRequest Object-এ Encapsulate করা হয়, যা Middleware এবং View-এর মধ্যে Data Transfer-এর Standard Way।
উদাহরণ:

· request.user → বর্তমান User Object
· request.method → 'GET' বা 'POST'
· request.path → '/dashboard/'
· request.GET → Query Parameters
· request.POST → Form Data
· request.session → Session Data
· request.COOKIES → Cookie Data
· request.META → Server Metadata (IP, User-Agent, ইত্যাদি)

Parameter 3: view_func
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: view_func
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ভিউ ফাংশন" - URL Dispatcher যে View Function বা Class-Based View খুঁজে পেয়েছে।
উদ্দেশ্য: যে View Call হবে তার Reference পাওয়া, যাতে Middleware জানতে পারে কোন View-এ Request যাচ্ছে।
ব্যাকরণ: এটি একটি Callable Object (Function বা Class-এর .as_view() মেথড)।
Django কেন ব্যবহার করে: URL Resolver View খোঁজার পর view_func-টি Process View-তে পাঠায়, যাতে Middleware View-এর আগে কিছু করতে পারে।
উদাহরণ:

· function-based view: views.dashboard (এটি একটি Function Object)
· class-based view: views.ProfileView.as_view() (এটি একটি Callable Object)
· view_func.name → 'dashboard' বা 'profile_view'
· view_func.module → 'myapp.views'

Parameter 4: view_args
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: view_args
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ভিউ আর্গুমেন্ট" - URL থেকে প্রাপ্ত Positional Arguments-এর List।
উদ্দেশ্য: URL Path-এর Dynamic অংশগুলো (যেমন path('/')-এর pk) View-এ Positional Argument হিসেবে পাঠানো।
ব্যাকরণ: এটি একটি Python List (Mutable), তাই Modify করা যায়।
Django কেন ব্যবহার করে: URL-এ Captured Value গুলোকে View-এ পাঠানোর জন্য Positional Arguments ব্যবহার করা হয়।
উদাহরণ:

· URL: /course/42/
· view_args = [42] (pk-এর মান 42)
· URL: /user/5/profile/
· view_args = [5] (user_id-এর মান 5)

Parameter 5: view_kwargs
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: view_kwargs
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ভিউ কিওয়ার্ড আর্গুমেন্ট" - URL থেকে প্রাপ্ত Keyword Arguments-এর Dictionary।
উদ্দেশ্য: URL Path-এর Dynamic অংশগুলো (যেমন path('/')-এর slug) View-এ Keyword Argument হিসেবে পাঠানো।
ব্যাকরণ: এটি একটি Python Dictionary (Mutable), তাই Modify করা যায়।
Django কেন ব্যবহার করে: URL-এ Captured Value গুলোকে View-এ Keyword Arguments হিসেবে পাঠানো হয়, যা আরও Readable এবং Flexible।
উদাহরণ:

· URL: /course/django-basics/
· view_kwargs = {'slug': 'django-basics'}
· URL: /user/john/profile/
· view_kwargs = {'username': 'john'}

১৩৬.৩.৩ Return Value-এর বিস্তারিত বিশ্লেষণ

Return Value 1: None
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: None
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "কিছুই না" - Python-এর বিশেষ মান যা "কোনো মান নেই" বোঝায়।
উদ্দেশ্য: Process View থেকে None Return করলে Django বুঝতে পারে যে Middleware-এর কাজ শেষ, এখন View Execute হবে।
ব্যাকরণ: Python-এ None একটি Singleton Object যা Absence of Value বোঝায়।
Django কেন ব্যবহার করে: Django Middleware Chain-এ None একটি Signal হিসেবে কাজ করে যে Middleware Response তৈরি করেনি, তাই পরবর্তী Middleware বা View-এ যেতে হবে।
ফলাফল: View Function Call হয়।
উদাহরণ:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    # কিছু Logic
    return None  # View-এ যান
```

Return Value 2: HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "HTTP প্রতিক্রিয়া" - Django-র HttpResponse Class-এর Instance যা Client-এ পাঠানো হবে।
উদ্দেশ্য: Process View থেকে HttpResponse Return করলে Django বুঝতে পারে Middleware Response তৈরি করেছে, তাই View আর Call হবে না।
ব্যাকরণ: HttpResponse একটি Class যা Content, Status Code, Headers ধারণ করে।
Django কেন ব্যবহার করে: Middleware-কে View-এর আগেই Response তৈরি করার সুযোগ দেয়, যা Performance এবং Control-এর জন্য ভালো।
ফলাফল: View Skip হয়, Response সরাসরি Client-এ যায়।
উদাহরণ:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    if not request.user.is_authenticated:
        return HttpResponse("Please login first", status=403)
    return None
```

---

১৩৬.৪ Process View-এর Internal Workflow (Step-by-Step)

১৩৬.৪.১ সম্পূর্ণ Internal Workflow (প্রত্যেক ধাপ বিস্তারিত)

ধাপ ১: Client থেকে Request আসে
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Client (ব্রাউজার, মোবাইল অ্যাপ, বা অন্য কোনো Client) একটি HTTP Request তৈরি করে।
· Request-এ Method (GET, POST, PUT, DELETE), Path (/dashboard/, /course/42/), Headers (Content-Type, Authorization), Body (JSON, Form Data) অন্তর্ভুক্ত থাকে।
· Request Server-এ পৌঁছায়।

ধাপ ২: Request Middleware Stack-এ প্রবেশ করে
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Django WSGI/ASGI Handler Request গ্রহণ করে।
· settings.py-তে MIDDLEWARE List-এ যেভাবে Sorted আছে, সেভাবে Middleware-এর process_request() Call হয়।
· প্রতিটি Middleware-এর process_request() থেকে HttpResponse Return করলে, বাকি Middleware Skip হয়।

ধাপ ৩: URL Resolver View খোঁজে
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· URL Resolver (django.urls.resolvers) Request-এর path-এর সাথে URL Patterns Match করে।
· Match পেলে, view_func, view_args, view_kwargs তৈরি করে।
· Match না পেলে, 404 Exception ছোড়ে (Process View Execute হয় না)।

ধাপ ৪: Process View Call হয়
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Django প্রতিটি Middleware-এর process_view() মেথড Call করে (যে Middleware-এ এটি Define করা আছে)।
· Call করার সময় request, view_func, view_args, view_kwargs পাঠানো হয়।
· Middleware যেভাবে Sorted আছে, সেভাবে Call হয়।

ধাপ ৫: Process View Logic Execute হয়
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Middleware-এর ভেতরের Logic চলে (যেমন Permission Check, Cache Check, Logging, Argument Modification)।
· middleware.process_view(request, view_func, view_args, view_kwargs)

ধাপ ৬: Decision (None vs HttpResponse)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· যদি Middleware থেকে None Return করে → View Execute হয়।
· যদি Middleware থেকে HttpResponse Return করে → View Skip হয়, Response সরাসরি Process Response-এ যায়।

ধাপ ৭: View Execution (যদি None Return হয়ে থাকে)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· View Function Call হয়: response = view_func(request, *view_args, **view_kwargs)
· View থেকে HttpResponse Return হয়।

ধাপ ৮: Process Template Response ও Process Response
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· process_template_response() Call হয় (যদি TemplateResponse থাকে)।
· process_response() Call হয়।
· Response Client-এ পাঠানো হয়।

---

১৩৬.৫ Django Source Code-এ Process View-এর Actual Implementation

১৩৬.৫.১ Django Core Handler-এর Source Code (Line by Line, Word by Word)

Django-র Core Handler-এ process_view-এর জন্য নিচের Logic Implement করা আছে। Source Codeটি django/core/handlers/base.py ফাইলে অবস্থিত।

```python
# django/core/handlers/base.py (Simplified for understanding)

class BaseHandler:
    """
    Base handler for Django requests.
    """
    
    def __init__(self):
        self._middleware_chain = None
        self._view_middleware = None
    
    def get_response(self, request):
        """
        Return an HttpResponse object for the given HttpRequest.
        """
        # Step 1: Process Request Middleware
        for middleware in self._middleware_chain:
            response = middleware.process_request(request)
            if response:
                return response
        
        # Step 2: URL Resolver - Find the view
        resolver = get_resolver()
        try:
            view_func, view_args, view_kwargs = resolver.resolve(request.path_info)
        except Http404:
            # No view found - Process View doesn't run
            raise
        
        # Step 3: Process View Middleware
        for middleware in self._middleware_chain:
            if hasattr(middleware, 'process_view'):
                response = middleware.process_view(
                    request, view_func, view_args, view_kwargs
                )
                if response:
                    return response
        
        # Step 4: View Execution
        response = view_func(request, *view_args, **view_kwargs)
        
        # Step 5: Process Template Response (if applicable)
        if hasattr(response, 'render'):
            for middleware in self._middleware_chain:
                if hasattr(middleware, 'process_template_response'):
                    response = middleware.process_template_response(request, response)
        
        # Step 6: Process Response
        for middleware in reversed(self._middleware_chain):
            if hasattr(middleware, 'process_response'):
                response = middleware.process_response(request, response)
        
        return response
```

১৩৬.৫.২ Source Code-এর Line-by-Line বিশ্লেষণ

─────────────────────────────────────────────────────────────────
Line 1: class BaseHandler:
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django-র Base Handler Class Define করা, যা Request-Response Cycle পরিচালনা করে।

⚙️ এই লাইন কী করে (What this line does):
এটি একটি Class তৈরি করে যার মধ্যে get_response() মেঠড রয়েছে, যা সম্পূর্ণ Request প্রসেস করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django-তে Request Handler না থাকলে Request Process করার কোনো Central Mechanism থাকত না।

🧠 Django Internal Behaviour:
BaseHandler是所有 Django Request Handler-এর Base Class। WSGIHandler এবং ASGIHandler এই Class থেকে Inherit করে।

🐍 Python Internal Behaviour:
Python-এ class কীওয়ার্ড দিয়ে ক্লাস ডিফাইন করা হয়।

─────────────────────────────────────────────────────────────────
Line 2-4: def init(self): self._middleware_chain = None self._view_middleware = None
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Constructor মেঠড, যা Handler Initialize করে।

⚙️ এই লাইন কী করে:
_middleware_chain এবং _view_middleware Attribute-গুলো Initialize করে।

─────────────────────────────────────────────────────────────────
Line 5: def get_response(self, request):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
get_response() মেঠড ডিফাইন করা, যা Request নিয়ে Response তৈরি করে।

⚙️ এই লাইন কী করে:
HttpRequest নেয় এবং HttpResponse Return করে।

─────────────────────────────────────────────────────────────────
Line 6-9: for middleware in self._middleware_chain: response = middleware.process_request(request) if response: return response
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Request Middleware Loop - প্রথম হুক।

⚙️ এই লাইন কী করে:
সব Middleware-এর process_request() Call করে। যদি কোনো Response Return হয়, Loop বন্ধ হয়ে যায়।

─────────────────────────────────────────────────────────────────
Line 10-13: resolver = get_resolver() try: view_func, view_args, view_kwargs = resolver.resolve(request.path_info) except Http404: raise
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
URL Resolver - View খোঁজা।

⚙️ এই লাইন কী করে:
get_resolver() URL Resolver Instance নেয়। resolver.resolve() Request Path-এর সাথে Match করা View খোঁজে। view_func, view_args, view_kwargs Return করে। যদি View না পাওয়া যায়, Http404 Exception ছোড়ে।

─────────────────────────────────────────────────────────────────
Line 14-19: for middleware in self._middleware_chain: if hasattr(middleware, 'process_view'): response = middleware.process_view(request, view_func, view_args, view_kwargs) if response: return response
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process View Middleware Loop - তৃতীয় হুক (আমাদের আলোচ্য বিষয়)।

⚙️ এই লাইন কী করে:
সব Middleware-এর process_view() Call করে। শুধু সেই Middleware-এর জন্য যাদের process_view() মেঠড আছে (hasattr চেক করে)। যদি কোনো Middleware HttpResponse Return করে, Loop বন্ধ হয়ে যায় এবং সেই Response Return হয়।

─────────────────────────────────────────────────────────────────
Line 20-21: response = view_func(request, *view_args, **view_kwargs)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
View Execution - View Call করা।

⚙️ এই লাইন কী করে:
view_func Call করে response = view_func(request, *view_args, **view_kwargs)। *view_args List-কে Positional Arguments হিসেবে Unpack করে। **view_kwargs Dictionary-কে Keyword Arguments হিসেবে Unpack করে।

─────────────────────────────────────────────────────────────────
Line 22-27: if hasattr(response, 'render'): for middleware in self._middleware_chain: if hasattr(middleware, 'process_template_response'): response = middleware.process_template_response(request, response)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Template Response Middleware - চতুর্থ হুক।

⚙️ এই লাইন কী করে:
যদি Response-এ render() মেঠড থাকে (অর্থাৎ TemplateResponse), তবে process_template_response() Call হয়।

─────────────────────────────────────────────────────────────────
Line 28-32: for middleware in reversed(self._middleware_chain): if hasattr(middleware, 'process_response'): response = middleware.process_response(request, response)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Response Middleware - পঞ্চম হুক (সবশেষে)।

⚙️ এই লাইন কী করে:
reversed() দিয়ে Middleware-কে উল্টো ক্রমে Process Response Call করে।

─────────────────────────────────────────────────────────────────
Line 33: return response
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
চূড়ান্ত Response Return করা।

---

১৩৬.৫.৩ Source Code-এর Word-by-Word বিশ্লেষণ (গুরুত্বপূর্ণ শব্দ)

Word 1: class
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "শ্রেণী" - Python-এ Object-Oriented Programming-এর মৌলিক ব্লক।
উদ্দেশ্য: নতুন Class তৈরি করা।
ব্যাকরণ: class ClassName: ব্লক শুরু করে।
Python কেন ব্যবহার করে: Django Python-এ লেখা, তাই Class ব্যবহার করা হয়।

Word 2: BaseHandler
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "বেস হ্যান্ডলার" - সব Handler-এর Base Class।
উদ্দেশ্য: Request-Response Cycle-এর Core Logic ধারণ করা।

Word 3: def
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ডিফাইন" - Python-এ Function বা Method Define করার কীওয়ার্ড।
উদ্দেশ্য: নতুন Function/Method তৈরি করা।

Word 4: get_response
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "প্রতিক্রিয়া পাওয়া" - Request-এ Response তৈরি করার Method।
উদ্দেশ্য: সম্পূর্ণ Request-Response Cycle Execute করা।

Word 5: for
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "জন্য" - Python-এ Loop করার কীওয়ার্ড।
উদ্দেশ্য: Middleware List-এ Iterate করা।

Word 6: middleware
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "মিডলওয়্যার" - Django-র Middleware Instance।
উদ্দেশ্য: বর্তমান Middleware Object-কে Reference করা।

Word 7: process_request
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "অনুরোধ প্রক্রিয়াকরণ" - Middleware-এর প্রথম হুক।
উদ্দেশ্য: Request আসার সাথে সাথে Process করা।

Word 8: process_view
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ভিউ প্রক্রিয়াকরণ" - Middleware-এর তৃতীয় হুক (আমাদের আলোচ্য)।
উদ্দেশ্য: View-এর আগে Request Process করা।

Word 9: if response:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "যদি প্রতিক্রিয়া থাকে" - Conditional Check।
উদ্দেশ্য: Middleware থেকে Response Return হয়েছে কিনা Check করা।

Word 10: return
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ফেরত" - Function থেকে Value Return করার কীওয়ার্ড।
উদ্দেশ্য: Response Return করে Process বন্ধ করা।

---

১৩৬.৬ Custom Middleware-এ Process View তৈরি করা (সম্পূর্ণ বিস্তারিত)

১৩৬.৬.১ Basic Process View Middleware (Zero to Hero)

```python
# middleware.py
from django.http import HttpResponse

class SimpleProcessViewMiddleware:
    """
    A simple middleware that demonstrates process_view.
    This middleware logs the view being accessed and always continues.
    """
    
    def __init__(self, get_response):
        """
        Constructor - called once when the server starts.
        """
        self.get_response = get_response
    
    def __call__(self, request):
        """
        This method is called for every request.
        It calls the next middleware or view.
        """
        response = self.get_response(request)
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Process view before the view is called.
        This method is called after URL resolution but before view execution.
        """
        # Log the view that is being accessed
        print(f"View being accessed: {view_func.__name__}")
        print(f"View args: {view_args}")
        print(f"View kwargs: {view_kwargs}")
        
        # Always return None to continue to the view
        return None
```

এই Middleware-এর প্রতিটি অংশের বিস্তারিত বিশ্লেষণ:

─────────────────────────────────────────────────────────────────
Line 1: from django.http import HttpResponse
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
HttpResponse Class Import করা, যা Response Return করার জন্য প্রয়োজন।

শব্দ 1: from
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "থেকে" - Python-এ Import Statement-এর অংশ।
উদ্দেশ্য: Module থেকে নির্দিষ্ট Class/Function Import করা।

শব্দ 2: django.http
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "জ্যাঙ্গো এইচটিটিপি" - Django-র HTTP 관련 Module।
উদ্দেশ্য: HTTP Request এবং Response-এর Class ধারণ করে।

শব্দ 3: import
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "আমদানি" - Python-এ Module/Class Import করার কীওয়ার্ড।
উদ্দেশ্য: HttpResponse Class-কে Current File-এ Accessible করা।

শব্দ 4: HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "এইচটিটিপি প্রতিক্রিয়া" - Django-র Response Class।
উদ্দেশ্য: HTTP Response তৈরি করা।

─────────────────────────────────────────────────────────────────
Line 2: class SimpleProcessViewMiddleware:
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
SimpleProcessViewMiddleware নামে একটি Class তৈরি করা।

─────────────────────────────────────────────────────────────────
Line 3-5: """ A simple middleware that demonstrates process_view. This middleware logs the view being accessed and always continues. """
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Class-এর Docstring, যা Class-এর উদ্দেশ্য ব্যাখ্যা করে।

─────────────────────────────────────────────────────────────────
Line 6: def init(self, get_response):
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Constructor Method, যা Middleware Initialize করে।

শব্দ 1: def → Function Define
শব্দ 2: init → Python Constructor Method
শব্দ 3: self → Instance Reference
শব্দ 4: get_response → Next Middleware বা View Call করার Function

─────────────────────────────────────────────────────────────────
Line 7: self.get_response = get_response
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
get_response Parameter-কে Instance Attribute হিসেবে সংরক্ষণ করা।

─────────────────────────────────────────────────────────────────
Line 8: def call(self, request):
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
call() Method, যা Middleware-কে Callable করে।

─────────────────────────────────────────────────────────────────
Line 9-10: response = self.get_response(request) return response
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Next Middleware বা View Call করে Response পাওয়া এবং তা Return করা।

─────────────────────────────────────────────────────────────────
Line 11: def process_view(self, request, view_func, view_args, view_kwargs):
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
process_view() Method ডিফাইন করা - এটি Middleware-এর তৃতীয় হুক।

─────────────────────────────────────────────────────────────────
Line 12-13: print(f"View being accessed: {view_func.name}") print(f"View args: {view_args}") print(f"View kwargs: {view_kwargs}")
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
View-এর তথ্য Console-এ Print করা। view_func.name View Function-এর নাম দেয়।

─────────────────────────────────────────────────────────────────
Line 14: return None
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
None Return করে, যাতে View Execute হতে পারে।

১৩৬.৬.২ Process View-এ View Argument Modification (বিস্তারিত)

```python
# middleware.py
from django.http import HttpResponse

class ModifyViewArgsMiddleware:
    """
    Middleware that modifies view arguments before the view is called.
    This is useful for URL manipulation, slug normalization, etc.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Modify view arguments based on request.
        view_args is a list (mutable) - can be modified.
        view_kwargs is a dict (mutable) - can be modified.
        """
        # Example 1: Always use pk=1 for staff users
        if request.user.is_authenticated and request.user.is_staff:
            if 'pk' in view_kwargs:
                view_kwargs['pk'] = 1
                print(f"Modified pk to 1 for staff user")
        
        # Example 2: Convert slug to lowercase
        if 'slug' in view_kwargs:
            original_slug = view_kwargs['slug']
            view_kwargs['slug'] = original_slug.lower()
            print(f"Converted slug from '{original_slug}' to '{view_kwargs['slug']}'")
        
        # Example 3: Add a default argument if missing
        if 'page' not in view_kwargs:
            view_kwargs['page'] = 1
            print(f"Added default page=1")
        
        # Example 4: Modify view_args (positional arguments)
        if view_args and isinstance(view_args, list):
            # Example: Multiply first argument by 2
            view_args[0] = view_args[0] * 2 if isinstance(view_args[0], int) else view_args[0]
        
        return None  # Continue to view with modified arguments
```

১৩৬.৬.৩ Process View-এ Permission Check (বিস্তারিত)

```python
# middleware.py
from django.http import HttpResponseForbidden, HttpResponseRedirect
from django.shortcuts import redirect
from django.urls import reverse

class PermissionCheckMiddleware:
    """
    Middleware that checks permissions before the view is called.
    If the user doesn't have permission, return 403 Forbidden.
    """
    
    # Define which views require which permissions
    PERMISSION_MAP = {
        'dashboard': 'can_view_dashboard',
        'delete_course': 'can_delete_course',
        'edit_course': 'can_edit_course',
        'view_reports': 'can_view_reports',
        'manage_users': 'can_manage_users',
    }
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Check permissions before view execution.
        If user doesn't have permission, return 403.
        """
        # Skip permission check for non-logged-in users
        # They will be handled by login_required decorator
        if not request.user.is_authenticated:
            return None
        
        # Get the view name
        view_name = view_func.__name__
        
        # Check if this view requires a permission
        if view_name in self.PERMISSION_MAP:
            required_permission = self.PERMISSION_MAP[view_name]
            
            # Check if user has the permission
            if not request.user.has_perm(required_permission):
                # Log the permission denial
                print(f"Permission denied for user {request.user.username} on view {view_name}")
                
                # Return 403 Forbidden
                return HttpResponseForbidden(
                    f"You don't have permission to access this page. "
                    f"Required permission: {required_permission}"
                )
        
        # Check for course-specific permissions
        if 'course_id' in view_kwargs or 'pk' in view_kwargs:
            course_id = view_kwargs.get('course_id') or view_kwargs.get('pk')
            # Check if user has access to this specific course
            # This would typically involve a database query
            # For example: if not Course.objects.get(id=course_id).is_enrolled(request.user)
            # ...
        
        return None  # Continue to view
```

১৩৬.৬.৪ Process View-এ Cache Implementation (বিস্তারিত)

```python
# middleware.py
from django.http import HttpResponse
from django.core.cache import cache
from django.utils.timezone import now
import hashlib
import json

class ViewCacheMiddleware:
    """
    Middleware that implements view-level caching using process_view.
    This caches GET requests based on URL and user.
    """
    
    CACHE_TIMEOUT = 60 * 5  # 5 minutes
    CACHE_PREFIX = 'view_cache_'
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def _generate_cache_key(self, request):
        """
        Generate a unique cache key based on request path, user, and query params.
        """
        # Base key from path
        key_parts = [request.path]
        
        # Add user identifier
        if request.user.is_authenticated:
            key_parts.append(str(request.user.id))
        else:
            key_parts.append('anonymous')
        
        # Add query parameters (sorted for consistency)
        if request.GET:
            sorted_params = sorted(request.GET.items())
            key_parts.append(json.dumps(sorted_params))
        
        # Join and hash to create a valid cache key
        raw_key = ':'.join(key_parts)
        hashed_key = hashlib.md5(raw_key.encode()).hexdigest()
        
        return f"{self.CACHE_PREFIX}{hashed_key}"
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Check cache before view execution.
        Only for GET requests.
        """
        # Only cache GET requests
        if request.method != 'GET':
            return None
        
        # Skip caching for admin and static files
        if request.path.startswith('/admin/') or request.path.startswith('/static/'):
            return None
        
        # Generate cache key
        cache_key = self._generate_cache_key(request)
        
        # Check if response is in cache
        cached_response = cache.get(cache_key)
        
        if cached_response is not None:
            print(f"Cache hit for {request.path}")
            # Return cached response (view won't be called)
            return cached_response
        
        print(f"Cache miss for {request.path}")
        # Not in cache, continue to view
        return None
    
    def process_response(self, request, response):
        """
        Cache the response after view execution.
        Only for GET requests with status 200.
        """
        # Only cache GET requests with status 200
        if request.method == 'GET' and response.status_code == 200:
            # Skip caching for admin and static files
            if not request.path.startswith('/admin/') and not request.path.startswith('/static/'):
                cache_key = self._generate_cache_key(request)
                cache.set(cache_key, response, self.CACHE_TIMEOUT)
                print(f"Cached response for {request.path}")
        
        return response
```

১৩৬.৬.৫ Process View-এ Request Interception ও Redirect (বিস্তারিত)

```python
# middleware.py
from django.shortcuts import redirect
from django.http import HttpResponse, HttpResponseRedirect
from django.urls import reverse

class MaintenanceMiddleware:
    """
    Middleware that intercepts requests during maintenance mode.
    Users are redirected to a maintenance page.
    """
    
    MAINTENANCE_MODE = False  # Set to True to enable maintenance mode
    ALLOWED_IPS = ['127.0.0.1', '192.168.1.1']  # IPs that can bypass maintenance
    ALLOWED_PATHS = ['/admin/', '/static/', '/login/', '/logout/', '/maintenance/']
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Intercept requests during maintenance mode.
        """
        # Check if maintenance mode is enabled
        if not self.MAINTENANCE_MODE:
            return None
        
        # Skip for allowed paths
        for allowed_path in self.ALLOWED_PATHS:
            if request.path.startswith(allowed_path):
                return None
        
        # Check if user IP is allowed (admin bypass)
        client_ip = request.META.get('REMOTE_ADDR')
        if client_ip in self.ALLOWED_IPS:
            return None
        
        # Check if user is staff (staff can bypass)
        if request.user.is_authenticated and request.user.is_staff:
            return None
        
        # Redirect to maintenance page
        return redirect('/maintenance/')
```

১৩৬.৬.৬ Process View-এ Request Logging (বিস্তারিত)

```python
# middleware.py
import logging
from django.utils.timezone import now
from django.utils import timezone
import json

logger = logging.getLogger(__name__)

class RequestLoggingMiddleware:
    """
    Middleware that logs all view access using process_view.
    This is useful for auditing, debugging, and analytics.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Log view access information.
        """
        # Skip logging for static files
        if request.path.startswith('/static/') or request.path.startswith('/media/'):
            return None
        
        # Build log data
        log_data = {
            'timestamp': now().isoformat(),
            'user': request.user.username if request.user.is_authenticated else 'Anonymous',
            'user_id': request.user.id if request.user.is_authenticated else None,
            'path': request.path,
            'method': request.method,
            'view': view_func.__name__,
            'view_module': view_func.__module__,
            'args': view_args,
            'kwargs': view_kwargs,
            'ip': request.META.get('REMOTE_ADDR'),
            'user_agent': request.META.get('HTTP_USER_AGENT', '')[:200],
            'referer': request.META.get('HTTP_REFERER', ''),
            'query_string': request.META.get('QUERY_STRING', ''),
        }
        
        # Log the data
        logger.info(f"View access: {json.dumps(log_data, default=str)}")
        
        # Also log to console for development
        print(f"[{log_data['timestamp']}] User: {log_data['user']} | View: {log_data['view']} | Path: {log_data['path']}")
        
        return None
```

---

১৩৬.৭ settings.py-তে Middleware Configuration

১৩৬.৭.১ MIDDLEWARE List-এ Custom Middleware যোগ করা

```python
# settings.py

MIDDLEWARE = [
    # Django Built-in Middleware
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    
    # Custom Middleware with process_view
    # Order matters! Process View runs in this order.
    
    # 1. Request Logging - Log before any modification
    'myapp.middleware.RequestLoggingMiddleware',
    
    # 2. View Argument Modification - Modify arguments
    'myapp.middleware.ModifyViewArgsMiddleware',
    
    # 3. Permission Check - Check after argument modification
    'myapp.middleware.PermissionCheckMiddleware',
    
    # 4. Cache - Check after permission (don't cache unauthorized)
    'myapp.middleware.ViewCacheMiddleware',
    
    # 5. Maintenance - Check last (catch-all)
    'myapp.middleware.MaintenanceMiddleware',
]
```

১৩৬.৭.২ Middleware Order-এর গুরুত্ব (বিস্তারিত)

Process View Middleware-এর ক্রম অত্যন্ত গুরুত্বপূর্ণ। কারণ:

১. প্রথম Middleware-এর process_view প্রথমে Execute হয়।
২. যদি প্রথম Middleware HttpResponse Return করে, তবে পরবর্তী Middleware-এর process_view আর Execute হয় না।
৩. View Argument Modification করা Middleware-কে Permission Check-এর আগে রাখা ভালো, যাতে Permission Check সঠিক Arguments-এর ভিত্তিতে হয়।
৪. Permission Check-কে Cache Check-এর আগে রাখা ভালো, যাতে Unauthorized User-এর Response Cache না হয়।
৫. Maintenance Mode-কে সবশেষে রাখা ভালো, যাতে অন্যান্য Logic শেষে Intercept হয়।

সঠিক Order সুপারিশ:

```
1. RequestLoggingMiddleware (Logging - সবসময় প্রথমে)
2. ModifyViewArgsMiddleware (Argument পরিবর্তন)
3. PermissionCheckMiddleware (Permission চেক)
4. ViewCacheMiddleware (Cache চেক - Permission পাস করার পর)
5. MaintenanceMiddleware (Maintenance - শেষে)
```

---

১৩৬.৮ Process View-এর Real-World Scenarios (বিস্তারিত)

১৩৬.৮.১ Scenario 1: Course Access Control in Learning Management System

```python
# middleware.py
from django.http import HttpResponseForbidden, HttpResponseNotFound
from myapp.models import Course, Enrollment

class CourseAccessMiddleware:
    """
    Middleware that checks if a user has access to a course.
    This is used in an LMS (Learning Management System).
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Check course access before view execution.
        """
        # Only check views that contain 'course' in their name
        view_name = view_func.__name__.lower()
        if 'course' not in view_name and 'lesson' not in view_name:
            return None
        
        # Get course_id from view_kwargs (supports multiple keys)
        course_id = view_kwargs.get('course_id') or view_kwargs.get('pk') or view_kwargs.get('id')
        
        if not course_id:
            return None
        
        # Check if user is authenticated
        if not request.user.is_authenticated:
            return HttpResponseForbidden("Please login to access this course.")
        
        try:
            # Get the course
            course = Course.objects.get(id=course_id)
            
            # Check access: user must be enrolled OR be the instructor OR be staff
            has_access = (
                Enrollment.objects.filter(user=request.user, course=course, status='active').exists()
                or course.instructor == request.user
                or request.user.is_staff
            )
            
            if not has_access:
                return HttpResponseForbidden(
                    "You don't have access to this course. Please enroll first."
                )
                
            # Add course to request for later use
            request._course = course
            
        except Course.DoesNotExist:
            return HttpResponseNotFound("Course does not exist.")
        except Exception as e:
            # Log the error and continue
            print(f"Error in CourseAccessMiddleware: {e}")
            return None
        
        return None
```

১৩৬.৮.২ Scenario 2: Feature Flag Control for Beta Features

```python
# middleware.py
from django.http import HttpResponseNotFound
from django.conf import settings

class FeatureFlagMiddleware:
    """
    Middleware that controls access to beta features.
    Features are controlled by settings flags.
    """
    
    # Map of paths to feature flags
    BETA_FEATURES = {
        '/beta/dashboard/': 'ENABLE_BETA_DASHBOARD',
        '/beta/analytics/': 'ENABLE_BETA_ANALYTICS',
        '/beta/reports/': 'ENABLE_BETA_REPORTS',
        '/beta/ai-assistant/': 'ENABLE_BETA_AI',
    }
    
    # Users who can access beta features
    BETA_USERS_GROUP = 'beta_testers'
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Check if a feature is enabled before allowing access.
        """
        path = request.path
        
        # Check if this path is a beta feature
        for beta_path, flag_name in self.BETA_FEATURES.items():
            if path.startswith(beta_path):
                # Check if feature is enabled in settings
                if not getattr(settings, flag_name, False):
                    return HttpResponseNotFound(
                        "This feature is currently in beta and not available."
                    )
                
                # Check if user is in beta testers group
                if request.user.is_authenticated:
                    if not request.user.groups.filter(name=self.BETA_USERS_GROUP).exists():
                        return HttpResponseNotFound(
                            "You are not authorized to access this beta feature."
                        )
                else:
                    return HttpResponseNotFound(
                        "Please login to access beta features."
                    )
        
        return None
```

১৩৬.৮.৩ Scenario 3: Rate Limiting using Process View

```python
# middleware.py
from django.http import HttpResponse
from django.core.cache import cache
from django.utils.timezone import now
import time

class RateLimitMiddleware:
    """
    Middleware that implements rate limiting using process_view.
    Limits requests per user per minute.
    """
    
    RATE_LIMIT = 60  # Max requests per minute
    RATE_LIMIT_WINDOW = 60  # 60 seconds
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        return self.get_response(request)
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Check rate limit before view execution.
        """
        # Skip rate limiting for admin and static
        if request.path.startswith('/admin/') or request.path.startswith('/static/'):
            return None
        
        # Identify user (by IP if not authenticated)
        if request.user.is_authenticated:
            user_id = f"user_{request.user.id}"
        else:
            user_id = f"ip_{request.META.get('REMOTE_ADDR', 'unknown')}"
        
        # Create rate limit key
        current_minute = int(time.time() / self.RATE_LIMIT_WINDOW)
        cache_key = f"rate_limit_{user_id}_{current_minute}"
        
        # Get current count
        count = cache.get(cache_key, 0)
        
        # Check if rate limit exceeded
        if count >= self.RATE_LIMIT:
            return HttpResponse(
                "Too many requests. Please try again later.",
                status=429,
                headers={'Retry-After': str(self.RATE_LIMIT_WINDOW)}
            )
        
        # Increment count
        cache.set(cache_key, count + 1, self.RATE_LIMIT_WINDOW)
        
        return None
```

---

১৩৬.৯ Process View-এর Common Mistakes এবং সমাধান (বিস্তারিত)

১৩৬.৯.১ Process View-এ View Argument পরিবর্তন করা কিন্তু Save না করা

❌ ভুল উদাহরণ:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    # This modifies the dict correctly (dict is mutable)
    view_kwargs['pk'] = 1
    # BUT if you try to modify view_args, you must be careful
    view_args = [1, 2, 3]  # This REASSIGNS the variable, doesn't modify original!
    return None
```

🔍 সমস্যা বিশ্লেষণ:
view_args একটি List (Mutable) হলেও, view_args = [1, 2, 3] করলে এটি নতুন একটি List তৈরি করে এবং পুরানো List-এর Reference হারিয়ে যায়। Django original view_args-কে Reference ধরে রেখেছে, তাই পরিবর্তন কাজ করে না।

✅ সঠিক সমাধান:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    # Modify view_kwargs directly (dict is mutable)
    view_kwargs['pk'] = 1
    
    # Modify view_args by index (list is mutable)
    if view_args:
        view_args[0] = 100  # Modify first element
        view_args.append(200)  # Add element
    
    # OR: Create a new list and assign it
    view_args[:] = [1, 2, 3]  # Slice assignment modifies in-place
    
    return None
```

১৩৬.৯.২ Process View-এ HttpResponse Return করার পরও View Execute হচ্ছে

❌ ভুল উদাহরণ:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    if some_condition:
        return HttpResponse("Blocked")  # This should stop view
    return None
```

এটি সঠিকভাবে কাজ করে। কিন্তু যদি Exception ঘটে, তাহলে View Execute হতে পারে।

✅ সঠিক সমাধান (Exception Handling সহ):

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    try:
        if some_condition:
            return HttpResponse("Blocked", status=403)
    except Exception as e:
        # Log the error
        logger.error(f"Error in process_view: {e}")
        # Continue to view (don't break the request)
        pass
    return None
```

১৩৬.৯.৩ Process View-এ Permission Check করতে ভুলে যাওয়া

❌ ভুল উদাহরণ:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    # Permission check completely missing
    return None
```

✅ সঠিক সমাধান:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    # Check if user is authenticated
    if not request.user.is_authenticated:
        return redirect('login')  # Or return HttpResponseForbidden
    
    # Check specific permission
    view_name = view_func.__name__
    if view_name == 'delete_course':
        if not request.user.has_perm('courses.delete_course'):
            return HttpResponseForbidden("Permission denied")
    
    return None
```

১৩৬.৯.৪ Process View-এ Exception Handle না করা

❌ ভুল উদাহরণ:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    course = Course.objects.get(id=view_kwargs['pk'])  # Could raise DoesNotExist
    # If course doesn't exist, this crashes!
    return None
```

✅ সঠিক সমাধান:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    try:
        course = Course.objects.get(id=view_kwargs.get('pk', 0))
    except Course.DoesNotExist:
        return HttpResponseNotFound("Course not found")
    except KeyError:
        # pk not in view_kwargs, continue
        return None
    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        return None
    
    # Course exists, continue
    return None
```

১৩৬.৯.৫ Process View-এ Heavy Database Query করা

❌ ভুল উদাহরণ:

```python
def process_view(self, request, view_func, view_args, view_kwargs):
    # This query runs for EVERY request!
    all_courses = Course.objects.all()  # Could be thousands of records
    # This slows down every request
    return None
```

✅ সঠিক সমাধান (Caching ব্যবহার করা):

```python
from django.core.cache import cache

def process_view(self, request, view_func, view_args, view_kwargs):
    # Use cache to avoid repeated queries
    cache_key = 'all_courses_list'
    all_courses = cache.get(cache_key)
    
    if all_courses is None:
        all_courses = list(Course.objects.all().values('id', 'name'))
        cache.set(cache_key, all_courses, 60 * 5)  # Cache for 5 minutes
    
    # Use all_courses for logic
    return None
```

---

১৩৬.১০ Process View-এর Best Practices (বিস্তারিত)

১. Keep It Fast (দ্রুত রাখুন): Process View প্রতিটি Request-এ Execute হয়, তাই Logic যতটা সম্ভব দ্রুত রাখুন। Database Query Minimize করুন। Heavy Computation এড়িয়ে চলুন।

২. Use Caching (ক্যাশে ব্যবহার করুন): Process View-এ যদি Database Query করতে হয়, তবে Cache ব্যবহার করুন। Django Cache Framework ব্যবহার করে Query Result Cache করুন।

৩. Return None by Default (ডিফল্ট None Return করুন): বেশিরভাগ ক্ষেত্রে Process View থেকে None Return করুন। HttpResponse শুধুমাত্র প্রয়োজনীয় ক্ষেত্রে Return করুন (যেমন Permission Denied, Maintenance Mode)।

৪. Handle Exceptions (Exception হ্যান্ডেল করুন): Process View-এ সবসময় Exception Handle করুন, যাতে Request ব্যর্থ না হয়। Unexpected Exception-এর জন্য Logger ব্যবহার করুন।

৫. Logging (লগিং): Process View-এ Logging যোগ করুন, যাতে Debugging সহজ হয়। Logging এড়িয়ে চলবেন না—এটি Production-এ অনেক সাহায্য করে।

৬. Middleware Order (Middleware ক্রম): Process View Middleware-এর সঠিক Order বজায় রাখুন। Argument Modification → Permission Check → Cache → Logging এই Order ভালো।

৭. Don't Modify view_func (view_func পরিবর্তন করবেন না): view_func সাধারণত Modify করবেন না, কারণ এটি একটি Callable। পরিবর্তন করলে View-এর Behavior Unexpected হতে পারে।

৮. Use Decorators When Possible (যখন সম্ভব Decorator ব্যবহার করুন): অনেক ক্ষেত্রে Decorator Process View-এর চেয়ে ভালো বিকল্প। Decorator আরও Specific এবং Reusable।

৯. Test Thoroughly (পুঙ্খানুপুঙ্খভাবে পরীক্ষা করুন): Process View Middleware-এর Unit Test লিখুন। Test করে দেখুন যে None Return করলে View Execute হয় এবং HttpResponse Return করলে View Skip হয়।

১০. Document Your Middleware (Middleware ডকুমেন্ট করুন): Middleware-এর উদ্দেশ্য এবং Logic Document করুন। অন্য Developers যেন বুঝতে পারে কেন এই Middleware ব্যবহার করা হয়েছে।

---

১৩৬.১১ Skillion Project-এ Process View-এর বাস্তবায়ন (সম্পূর্ণ বিস্তারিত)

১৩৬.১১.১ Skillion/middleware.py (সম্পূর্ণ ফাইল)

```python
# Skillion/middleware.py
"""
Skillion Project Custom Middleware
All middleware for the Skillion LMS platform.
"""

from django.http import HttpResponseForbidden, HttpResponseNotFound, HttpResponse
from django.shortcuts import redirect
from django.core.cache import cache
from django.conf import settings
from django.utils.timezone import now
import logging
import json
import time

logger = logging.getLogger(__name__)


class SkillionCourseAccessMiddleware:
    """
    Middleware for Skillion project that checks course access.
    This middleware ensures that users can only access courses they are enrolled in.
    """
    
    def __init__(self, get_response):
        """
        Initialize the middleware with get_response.
        """
        self.get_response = get_response
    
    def __call__(self, request):
        """
        Call the next middleware or view.
        """
        response = self.get_response(request)
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Check course access for Skillion's course-related views.
        This runs before the view is called.
        """
        # Get the view name
        view_name = view_func.__name__.lower()
        
        # Only check for course and lesson views
        if 'course' not in view_name and 'lesson' not in view_name and 'enroll' not in view_name:
            return None
        
        # Get course_id from view_kwargs
        course_id = view_kwargs.get('course_id') or view_kwargs.get('pk') or view_kwargs.get('id')
        
        # If no course_id, check view_args
        if not course_id and view_args:
            # First argument might be course_id
            if len(view_args) > 0 and isinstance(view_args[0], int):
                course_id = view_args[0]
        
        if not course_id:
            # No course ID found, continue
            return None
        
        # Check if user is authenticated
        if not request.user.is_authenticated:
            # Redirect to login with next parameter
            return redirect(f"{settings.LOGIN_URL}?next={request.path}")
        
        # Use caching to avoid repeated database queries
        cache_key = f"skillion_course_access_{request.user.id}_{course_id}"
        has_access = cache.get(cache_key)
        
        if has_access is None:
            # Check course access from database
            try:
                from Skillion.courses.models import Course, Enrollment
                
                course = Course.objects.get(id=course_id)
                
                # Check access: enrolled OR instructor OR staff
                has_access = (
                    Enrollment.objects.filter(
                        user=request.user, 
                        course=course, 
                        status='active'
                    ).exists()
                    or course.instructor == request.user
                    or request.user.is_staff
                )
                
                # Cache the result for 5 minutes
                cache.set(cache_key, has_access, 60 * 5)
                
            except Course.DoesNotExist:
                # Course doesn't exist
                return HttpResponseNotFound("The requested course does not exist.")
            except Exception as e:
                logger.error(f"Course access check failed for user {request.user.id}, course {course_id}: {e}")
                # On error, allow access (fail open)
                return None
        
        if not has_access:
            # User doesn't have access
            logger.warning(f"Access denied for user {request.user.id} to course {course_id}")
            return HttpResponseForbidden(
                "<h1>Access Denied</h1>"
                "<p>You don't have access to this course. Please enroll first.</p>"
                f"<a href='/courses/{course_id}/enroll/'>Enroll Now</a>"
            )
        
        # Add course to request for later use
        request._skillion_course_id = course_id
        
        return None  # Continue to view


class SkillionMaintenanceMiddleware:
    """
    Middleware for Skillion maintenance mode.
    When maintenance mode is enabled, non-admin users are redirected.
    """
    
    MAINTENANCE_MODE = getattr(settings, 'SKILLION_MAINTENANCE_MODE', False)
    ALLOWED_IPS = getattr(settings, 'SKILLION_MAINTENANCE_ALLOWED_IPS', ['127.0.0.1'])
    ALLOWED_PATHS = ['/admin/', '/static/', '/media/', '/login/', '/logout/', '/maintenance/']
    
    def __init__(self, get_response):
        """
        Initialize the middleware with get_response.
        """
        self.get_response = get_response
    
    def __call__(self, request):
        """
        Call the next middleware or view.
        """
        response = self.get_response(request)
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Intercept requests during maintenance mode.
        """
        # Check if maintenance mode is enabled
        if not self.MAINTENANCE_MODE:
            return None
        
        # Skip for allowed paths
        for allowed_path in self.ALLOWED_PATHS:
            if request.path.startswith(allowed_path):
                return None
        
        # Check if user IP is allowed
        client_ip = request.META.get('REMOTE_ADDR', '')
        if client_ip in self.ALLOWED_IPS:
            return None
        
        # Check if user is staff
        if request.user.is_authenticated and request.user.is_staff:
            return None
        
        # Redirect to maintenance page
        return redirect('/maintenance/')
    
    def process_response(self, request, response):
        """
        Add maintenance mode header to response.
        """
        if self.MAINTENANCE_MODE:
            response['X-Skillion-Maintenance'] = 'enabled'
        return response


class SkillionViewLoggingMiddleware:
    """
    Middleware for logging view access in Skillion.
    This helps with debugging and analytics.
    """
    
    def __init__(self, get_response):
        """
        Initialize the middleware with get_response.
        """
        self.get_response = get_response
        self.logger = logging.getLogger('skillion.views')
    
    def __call__(self, request):
        """
        Call the next middleware or view.
        """
        response = self.get_response(request)
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Log view access for Skillion.
        """
        # Skip logging for static and media files
        if request.path.startswith('/static/') or request.path.startswith('/media/'):
            return None
        
        # Build log data
        log_data = {
            'timestamp': now().isoformat(),
            'user': request.user.username if request.user.is_authenticated else 'Anonymous',
            'user_id': request.user.id if request.user.is_authenticated else None,
            'path': request.path,
            'method': request.method,
            'view': view_func.__name__,
            'module': view_func.__module__,
            'args': view_args,
            'kwargs': view_kwargs,
            'ip': request.META.get('REMOTE_ADDR', ''),
            'user_agent': request.META.get('HTTP_USER_AGENT', '')[:200],
        }
        
        # Log only if user is authenticated (reduce noise)
        if request.user.is_authenticated:
            self.logger.info(f"View access: {json.dumps(log_data, default=str)}")
        
        return None


class SkillionPerformanceMiddleware:
    """
    Middleware for measuring view performance in Skillion.
    Logs the time taken by each view.
    """
    
    def __init__(self, get_response):
        """
        Initialize the middleware with get_response.
        """
        self.get_response = get_response
    
    def __call__(self, request):
        """
        Call the next middleware or view and measure time.
        """
        # Start timer before view
        start_time = time.time()
        
        # Get response from view
        response = self.get_response(request)
        
        # Calculate elapsed time
        elapsed_time = time.time() - start_time
        
        # Log slow views
        if elapsed_time > 1.0:  # More than 1 second
            logger.warning(
                f"Slow view: {request.path} took {elapsed_time:.2f}s "
                f"by user {request.user.username if request.user.is_authenticated else 'Anonymous'}"
            )
        
        # Add header with execution time
        response['X-Skillion-Execution-Time'] = f"{elapsed_time:.3f}s"
        
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Store view info for performance tracking.
        """
        request._skillion_view_name = view_func.__name__
        request._skillion_start_time = time.time()
        return None


class SkillionFeatureFlagMiddleware:
    """
    Middleware for feature flag control in Skillion.
    Controls access to beta and experimental features.
    """
    
    FEATURE_FLAGS = {
        '/beta/ai-tutor/': 'SKILLION_ENABLE_AI_TUTOR',
        '/beta/video-conference/': 'SKILLION_ENABLE_VIDEO_CONFERENCE',
        '/beta/advanced-analytics/': 'SKILLION_ENABLE_ADVANCED_ANALYTICS',
    }
    
    def __init__(self, get_response):
        """
        Initialize the middleware with get_response.
        """
        self.get_response = get_response
    
    def __call__(self, request):
        """
        Call the next middleware or view.
        """
        response = self.get_response(request)
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        """
        Check feature flags before allowing access.
        """
        path = request.path
        
        for feature_path, flag_name in self.FEATURE_FLAGS.items():
            if path.startswith(feature_path):
                # Check if feature is enabled
                if not getattr(settings, flag_name, False):
                    return HttpResponseNotFound(
                        "<h1>Feature Not Available</h1>"
                        "<p>This feature is currently in beta and not available.</p>"
                    )
                
                # Check if user has access to beta features
                if request.user.is_authenticated:
                    if not request.user.groups.filter(name='beta_testers').exists():
                        return HttpResponseForbidden(
                            "<h1>Access Denied</h1>"
                            "<p>You are not authorized to access this beta feature.</p>"
                            "<p>Contact the administrator to join the beta program.</p>"
                        )
                else:
                    return redirect(f"{settings.LOGIN_URL}?next={request.path}")
        
        return None
```

১৩৬.১১.২ Skillion/settings.py-তে Middleware Configuration

```python
# Skillion/settings.py

MIDDLEWARE = [
    # Django Built-in Middleware
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    
    # Skillion Custom Middleware
    # Order is important!
    
    # 1. Performance - measure everything
    'Skillion.middleware.SkillionPerformanceMiddleware',
    
    # 2. Logging - log before any modification
    'Skillion.middleware.SkillionViewLoggingMiddleware',
    
    # 3. Feature Flags - check before course access
    'Skillion.middleware.SkillionFeatureFlagMiddleware',
    
    # 4. Course Access - check after feature flags
    'Skillion.middleware.SkillionCourseAccessMiddleware',
    
    # 5. Maintenance - check last
    'Skillion.middleware.SkillionMaintenanceMiddleware',
]

# Skillion specific settings
SKILLION_MAINTENANCE_MODE = False
SKILLION_MAINTENANCE_ALLOWED_IPS = ['127.0.0.1', '192.168.1.100']
SKILLION_ENABLE_AI_TUTOR = False
SKILLION_ENABLE_VIDEO_CONFERENCE = False
SKILLION_ENABLE_ADVANCED_ANALYTICS = False
```

---

১৩৬.১২ Process View-এর Interview Questions ও উত্তর (বিস্তারিত)

প্রশ্ন ১: Process View কী এবং এটি কখন Execute হয়?

উত্তর: Process View হলো Django Middleware-এর একটি হুক যা URL Resolver সঠিক View খুঁজে পাওয়ার পর, কিন্তু View Function বা Class-Based View Execute হওয়ার আগে Run হয়। এটি Request Lifecycle-এর তৃতীয় হুক (Process Request → Process View → View → Process Template Response → Process Response)। Process View-এর মাধ্যমে আপনি View-এ যাওয়ার আগে Request Intercept বা Modify করতে পারেন।

প্রশ্ন ২: Process View-এর ৪টি Parameter কী কী এবং প্রতিটির উদ্দেশ্য কী?

উত্তর: Process View-এর ৪টি Parameter হলো:

1. request: HttpRequest Object যা User, Session, GET, POST, Headers-সহ সব Request Data ধারণ করে।
2. view_func: URL Dispatcher যে View Function খুঁজে পেয়েছে (Callable Object)।
3. view_args: URL থেকে প্রাপ্ত Positional Arguments-এর List (যেমন path('/')-এর pk)।
4. view_kwargs: URL থেকে প্রাপ্ত Keyword Arguments-এর Dictionary (যেমন path('/')-এর slug)।

প্রশ্ন ৩: Process View থেকে None এবং HttpResponse Return করলে কী হয়?

উত্তর: Process View থেকে None Return করলে Django বুঝতে পারে Middleware-এর কাজ শেষ এবং View Execute হবে। HttpResponse Return করলে Django বুঝতে পারে Middleware Response তৈরি করেছে, তাই View আর Execute হবে না এবং সেই Response সরাসরি Client-এ পাঠানো হবে।

প্রশ্ন ৪: Process View-এ Permission Check কীভাবে করবেন?

উত্তর: Process View-এ request.user.has_perm() ব্যবহার করে Permission Check করতে পারেন। উদাহরণ:

```python
if not request.user.has_perm('courses.delete_course'):
    return HttpResponseForbidden("Permission denied")
```

যদি Permission না থাকে, তবে HttpResponseForbidden Return করুন। মনে রাখবেন, Permission Check-এর আগে User Authenticated কিনা Check করুন।

প্রশ্ন ৫: Process View-এ Cache Implementation কীভাবে করবেন?

উত্তর: Process View-এ Cache Implementation করতে:

1. request.path, user.id, এবং query parameters-এর ভিত্তিতে একটি Unique Cache Key তৈরি করুন।
2. cache.get(cache_key) দিয়ে Check করুন Response Cache-এ আছে কিনা।
3. Cache থাকলে, সেই Cached Response Return করুন (View Skip হবে)।
4. Cache না থাকলে, None Return করুন (View Execute হবে)।
5. process_response()-এ Response Cache করুন।

প্রশ্ন ৬: Process View এবং Process Request-এর মধ্যে পার্থক্য কী?

উত্তর: Process Request Request আসার সাথে সাথে Execute হয়, URL Resolver-এর আগে। এটি Request-এর প্রাথমিক প্রসেসিং করে। Process View URL Resolver View খুঁজে পাওয়ার পর Execute হয়, View-এর আগে। Process View-এ View-এর Arguments Access করা যায়, যা Process Request-এ সম্ভব নয়।

প্রশ্ন ৭: Process View-এ View Argument Modification কীভাবে করবেন?

উত্তর: view_kwargs একটি Dictionary (Mutable), তাই সরাসরি Modify করা যায়: view_kwargs['pk'] = 1। view_args একটি List (Mutable), তাই Index দিয়ে Modify করা যায়: view_args[0] = 100। view_args পূর্ণ পরিবর্তন করতে slice assignment ব্যবহার করুন: view_args[:] = [1, 2, 3]।

প্রশ্ন ৮: Skillion Project-এ Process View কীভাবে ব্যবহার করা হয়েছে?

উত্তর: Skillion Project-এ SkillionCourseAccessMiddleware তৈরি করা হয়েছে যা Process View ব্যবহার করে User-এর Course Access Check করে। এটি view_func.name চেক করে Course বা Lesson View কিনা, তারপর course_id বের করে, এবং User Enrollment বা Instructor কিনা Check করে। Access না থাকলে 403 Forbidden Return করে। এছাড়াও SkillionMaintenanceMiddleware, SkillionViewLoggingMiddleware, SkillionFeatureFlagMiddleware, এবং SkillionPerformanceMiddleware তৈরি করা হয়েছে।

প্রশ্ন ৯: Process View-এ Exception Handling কেন গুরুত্বপূর্ণ?

উত্তর: Process View-এ Exception ঘটলে তা Request-কে ব্যর্থ করতে পারে। যদি Exception Handle না করা হয়, তাহলে User 500 Internal Server Error দেখতে পারে। Exception Handle করলে আপনি Fallback Logic প্রয়োগ করতে পারেন (যেমন None Return করে View-এ যেতে দেওয়া) অথবা Custom Error Response Return করতে পারেন।

প্রশ্ন ১০: Process View Middleware-এর সঠিক Order কী হওয়া উচিত?

উত্তর: Process View Middleware-এর Order হওয়া উচিত:

1. Logging (সবসময় প্রথমে)
2. Argument Modification (Permissions-এর আগে)
3. Permission Check (Cache-এর আগে)
4. Cache Check (Permission পাস করার পর)
5. Maintenance/Interception (সবশেষে)

এই Order নিশ্চিত করে যে Logging সব Request-এর জন্য হয়, Argument Modification সঠিক হয়, Permission Check Valid Arguments-এর ভিত্তিতে হয়, Cache Unauthorized Response ধারণ করে না, এবং Maintenance সব শেষে Intercept করে।

---

১৩৬.১৩ অনুশীলনী (Exercises)

১৩৬.১৩.১: একটি Middleware তৈরি করুন যা Process View ব্যবহার করে সব View-এ যাওয়ার আগে User-এর Login Status Check করে। যদি User Login না করে থাকে, তবে Login Page-এ Redirect করুন (login_required এর মতো)।

১৩৬.১৩.২: Process View ব্যবহার করে একটি View Argument Modifier তৈরি করুন যা URL-এর pk Argument-কে Always 1 করে দেয়। Staff Users-এর জন্য এটি Apply করুন।

১৩৬.১৩.৩: Process View ব্যবহার করে একটি Rate Limiter Middleware তৈরি করুন যা প্রতি User-এর জন্য প্রতি Minute-এ ১০টি Request-এর বেশি হলে 429 Too Many Requests Return করে।

১৩৬.১৩.৪: Process View ব্যবহার করে View Execution Time Measure করার Middleware তৈরি করুন। ১ সেকেন্ডের বেশি সময় নিলে Warning Log করুন।

১৩৬.১৩.৫: Process View ব্যবহার করে একটি IP Blacklist Middleware তৈরি করুন যা নির্দিষ্ট IP থেকে Request আসলে 403 Forbidden Return করে। Blacklist IP গুলো settings.py-তে Define করুন।

১৩৬.১৩.৬: Skillion Project-এর জন্য একটি Middleware তৈরি করুন যা Process View ব্যবহার করে User-এর Role (Student/Teacher/Admin) Check করে। Teacher Role-এর User-দের Teacher Dashboard-এ Redirect করুন, Student-দের Student Dashboard-এ Redirect করুন।

১৩৬.১৩.৭: Process View ব্যবহার করে একটি A/B Testing Middleware তৈরি করুন যা Randomly User-কে দুইটি ভিন্ন View-এ Redirect করে। ৫০% User View A পাবে, ৫০% User View B পাবে।

১৩৬.১৩.৮: Process View-এ Exception Handle করার সঠিক পদ্ধতি দেখান। Course.DoesNotExist Exception Handle করে 404 Return করুন।

১৩৬.১৩.৯: Process View ব্যবহার করে একটি Language Middleware তৈরি করুন যা URL-এর Language Parameter (যেমন /en/dashboard/ অথবা /bn/dashboard/) চেক করে এবং User-এর Language Preference Set করে।

১৩৬.১৩.১০: Process View ব্যবহার করে একটি Referrer Check Middleware তৈরি করুন যা External Sites থেকে আসা Request-কে Block করে। শুধুমাত্র নির্দিষ্ট Allowed Referrer-দের Allow করুন।

---

১৩৬.১৪ সারাংশ (Summary)

১. Process View হলো Django Middleware-এর তৃতীয় হুক যা URL Resolver View খুঁজে পাওয়ার পর, View Execute হওয়ার আগে Run হয়।

২. Process View-এর ৪টি Parameter: request (HttpRequest), view_func (Callable View), view_args (Positional Arguments-এর List), view_kwargs (Keyword Arguments-এর Dictionary)।

三是 Process View থেকে None Return করলে View Execute হয়, HttpResponse Return করলে View Skip হয় এবং Response সরাসরি যায়।

四是 Process View ব্যবহার করে View Argument Modification, Permission Check, Cache Implementation, Request Logging, Maintenance Mode, Rate Limiting, Feature Flag Control, এবং Performance Monitoring করা যায়।

五是 Process View-এ Exception Handling অত্যন্ত গুরুত্বপূর্ণ—না হলে Request ব্যর্থ হতে পারে।

六是 Process View Middleware-এর Order গুরুত্বপূর্ণ: Logging → Argument Modification → Permission Check → Cache → Maintenance এই Order Best Practice।

七是 Skillion Project-এ SkillionCourseAccessMiddleware, SkillionMaintenanceMiddleware, SkillionViewLoggingMiddleware, SkillionPerformanceMiddleware, এবং SkillionFeatureFlagMiddleware তৈরি করা হয়েছে।

八是 Process View-এর Common Mistakes: Argument Reassignment করা, Exception Handle না করা, Heavy Database Query করা, এবং Middleware Order ঠিক না রাখা।

九是 Process View-এর Best Practices: Fast রাখা, Caching ব্যবহার করা, None Return করা, Exception Handle করা, Logging যোগ করা, এবং Thorough Testing করা।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১৩৬ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১৩৬ সম্পূর্ণরূপে শেষ হয়েছে। আমি Process View-এর সংজ্ঞা, উদ্দেশ্য, Middleware Lifecycle-এ অবস্থান, Syntax, প্রতিটি Parameter-এর Word-by-Word বিশ্লেষণ, Return Value-এর বিশ্লেষণ, Internal Workflow, Source Code-এর Line-by-Line ও Word-by-Word বিশ্লেষণ, Custom Middleware তৈরি (Basic, Argument Modification, Permission Check, Cache, Interception, Logging), settings.py-তে Configuration, Real-World Scenarios (Course Access, Feature Flags, Rate Limiting), Common Mistakes ও সমাধান, Best Practices, Skillion Project-এর সম্পূর্ণ বাস্তবায়ন (৫টি Middleware), ১০টি Interview Questions ও উত্তর, এবং ১০টি অনুশীলনী—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩৬ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১৩৭ (Process Template Response)-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━