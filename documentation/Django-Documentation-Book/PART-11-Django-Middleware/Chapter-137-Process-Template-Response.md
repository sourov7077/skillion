আমি আপনার নির্দেশ সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি এখন অধ্যায় ১৩৭: Process Template Response-এর সম্পূর্ণ বিস্তারিত বিশ্লেষণ লিখছি। কোনো কিছু Skip, Summarize, Shorten, বা Combine করব না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩৭: Django Middleware - Process Template Response (সম্পূর্ণ বিস্তারিত বিশ্লেষণ)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Process Template Response হলো Django Middleware-এর একটি অত্যন্ত গুরুত্বপূর্ণ হুক (Hook) যা View Function বা Class-Based View থেকে TemplateResponse Return করার পর, কিন্তু সেই TemplateResponse-এর render() মেথড Call হওয়ার আগে Execute হয়। এটি Middleware-এর পাঁচটি হুকের মধ্যে চতুর্থ হুক। বাকি চারটি হলো: Process Request (প্রথম), Process View (তৃতীয়), Process Exception (দ্বিতীয়, কিন্তু এটি Error অবস্থায় Call হয়), এবং Process Response (পঞ্চম)। Process Template Response-এর মাধ্যমে আপনি TemplateResponse-কে Modify করতে পারেন, Context-এ ডেটা যোগ করতে পারেন, অথবা সম্পূর্ণ Response-কে অন্য Response দিয়ে Replace করতে পারেন।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Process Template Response-এর সংজ্ঞা ও উদ্দেশ্য
• Middleware Lifecycle-এ Process Template Response-এর সঠিক অবস্থান ও ক্রম
• Process Template Response-এর সম্পূর্ণ Syntax ও Signature
• Process Template Response-এর প্রতিটি Parameter-এর বিস্তারিত বিশ্লেষণ (request, response)
• Process Template Response-এর Return Value-এর গভীর বিশ্লেষণ
• TemplateResponse এবং HttpResponse-এর মধ্যে পার্থক্য
• Process Template Response-এর Internal Workflow (Step-by-Step)
• Django Source Code-এ Process Template Response-এর Actual Implementation (Line by Line, Word by Word)
• Custom Middleware-এ Process Template Response তৈরি করার সম্পূর্ণ প্রক্রিয়া
• Process Template Response-এ Context Modification (বিস্তারিত)
• Process Template Response-এ Template Modification (বিস্তারিত)
• Process Template Response-এ Response Replacement (বিস্তারিত)
• Process Template Response-এ Response Caching (বিস্তারিত)
• Process Template Response-এ Response Logging (বিস্তারিত)
• Process Template Response-এ Response Compression (বিস্তারিত)
• Process Template Response-এ Header Modification (বিস্তারিত)
• Process Template Response-এ Cookie Setting (বিস্তারিত)
• Process Template Response-এর Real-World Scenarios
• Process Template Response-এর Common Mistakes ও সমাধান
• Process Template Response-এর Best Practices
• Skillion Project-এ Process Template Response-এর বাস্তবায়ন (সম্পূর্ণ)
• Process Template Response-সংক্রান্ত Interview Questions ও উত্তর
• ১০টি অনুশীলনী (Exercise)

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১৩৭.১ Process Template Response-এর সংজ্ঞা ও উদ্দেশ্য

১৩৭.১.১ Process Template Response কী? (What is Process Template Response?)

Process Template Response হলো Django Middleware-এর একটি মেথড যা View Function বা Class-Based View থেকে TemplateResponse Object Return করার পর, কিন্তু সেই TemplateResponse-এর render() মেথড (যা Template-কে Process করে HTML তৈরি করে) Call হওয়ার আগে Execute হয়। এটি Middleware-এর পাঁচটি হুকের মধ্যে চতুর্থ হুক।

সহজ ভাষায়: Process Template Response হলো "Template Render হওয়ার আগে শেষ সুযোগ"। View থেকে TemplateResponse Return হলে, Django প্রথমে Process Template Response-কে Call করে, তারপর Template-কে Render করে HTML তৈরি করে, তারপর Process Response-কে Call করে।

আরও সহজ ভাষায়: ধরা যাক, আপনি একটি রেস্তোরাঁয় খাবার অর্ডার করেছেন। View হলো Kitchen (রান্নাঘর) যা খাবার তৈরি করে (TemplateResponse)। Process Template Response হলো খাবার পরিবেশনের আগে প্লেট সাজানোর সুযোগ—আপনি প্লেটে কিছু যোগ করতে পারেন, কিছু বাদ দিতে পারেন, অথবা পুরো প্লেট পরিবর্তন করতে পারেন। Process Response হলো খাবার টেবিলে পরিবেশন করা।

১৩৭.১.২ Process Template Response-এর উদ্দেশ্য (Purpose of Process Template Response)

১. Context Modification (Context পরিবর্তন): TemplateResponse-এর Context Dictionary-তে অতিরিক্ত ডেটা যোগ করতে পারেন। যেমন: সব Template-এ User-এর Notification Count যোগ করা।

২. Template Modification (Template পরিবর্তন): TemplateResponse যে Template ব্যবহার করছে, তা পরিবর্তন করতে পারেন। যেমন: Mobile User-দের জন্য আলাদা Template ব্যবহার করা।

৩. Response Replacement (Response প্রতিস্থাপন): সম্পূর্ণ Response-কে অন্য Response দিয়ে Replace করতে পারেন। যেমন: Error ঘটলে Custom Error Page দেখানো।

四是 Response Caching (Response ক্যাশে করা): Template Render হওয়ার আগে Response Cache করে রাখতে পারেন, যাতে পরবর্তী Request-এ দ্রুত Response দেওয়া যায়।

五是 Header Modification (Header পরিবর্তন): Response-এ HTTP Header যোগ, পরিবর্তন বা মুছে ফেলতে পারেন। যেমন: Cache-Control Header যোগ করা।

六是 Cookie Setting (Cookie সেট করা): Response-এ Cookie যোগ বা পরিবর্তন করতে পারেন।

七是 Response Compression (Response সংকোচন): Response-কে Compress করে Bandwidth বাঁচাতে পারেন (যেমন GZip Compression)।

八是 Response Logging (Response লগিং): Response সম্পর্কিত তথ্য Log করতে পারেন।

九是 Content Modification (কন্টেন্ট পরিবর্তন): Template Render হওয়ার আগে Context Modify করে Content পরিবর্তন করতে পারেন।

---

১৩৭.২ Middleware Lifecycle-এ Process Template Response-এর অবস্থান

১৩৭.২.১ সম্পূর্ণ Middleware Lifecycle (Step-by-Step)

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
    ↓
Step 6: URL Resolver View খুঁজে পেলে, view_func, view_args, view_kwargs তৈরি করে
    ↓
Step 7: প্রতিটি Middleware-এর process_view() মেথড Call হয়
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
    │   View থেকে HttpResponse বা TemplateResponse Return হয়
    ↓
Step 9: 💥 প্রতিটি Middleware-এর process_template_response() মেথড Call হয় (আমাদের আলোচ্য বিষয়)
    │
    │   process_template_response(request, response)
    │
    │   শুধুমাত্র তখনই Call হয় যদি Response-এ render() মেথড থাকে (অর্থাৎ TemplateResponse)
    │
    │   যদি কোনো Middleware HttpResponse Return করে, তাহলে বাকি Middleware-এর process_template_response()
    │   আর Call হয় না।
    ↓
Step 10: TemplateResponse-এর render() মেথড Call হয় (Template Process করে HTML তৈরি করে)
    │
    │   যদি Process Template Response থেকে HttpResponse Return করা হয়, তাহলে এই Step Skip হয়।
    ↓
Step 11: প্রতিটি Middleware-এর process_response() মেথড Call হয় (সবার শেষে)
    │
    │   process_response(request, response)
    │
    │   সব Middleware-এর process_response() উল্টো ক্রমে Call হয়
    ↓
Step 12: Response Client-এ পাঠানো হয়
```

১৩৭.২.২ Process Template Response-এর বিশেষ বৈশিষ্ট্য ও শর্তাবলী

১. Process Template Response শুধুমাত্র তখনই Execute হয় যখন View থেকে TemplateResponse Object Return হয়। যদি View থেকে HttpResponse (যেমন: JsonResponse, HttpResponseRedirect, HttpResponseForbidden) Return হয়, তাহলে Process Template Response Execute হয় না।

২. TemplateResponse-এর render() মেথড আছে কিনা চেক করে Django এটি নির্ধারণ করে। TemplateResponse Class-এ render() মেথড থাকে, HttpResponse Class-এ থাকে না।

৩. Process Template Response থেকে HttpResponse Return করলে, TemplateResponse-এর render() মেথড আর Call হয় না। ফলে Template Process হয় না এবং সরাসরি সেই HttpResponse Client-এ যায়।

四是 Process Template Response থেকে None Return করলে, TemplateResponse-এর render() মেথড Call হতে থাকে।

五是 Process Template Response-এ আপনি response.context_data Modify করতে পারেন, যা Template-এ পাঠানো Context পরিবর্তন করে।

六是 Process Template Response-এ আপনি response.template_name Modify করতে পারেন, যা কোন Template Render হবে তা পরিবর্তন করে।

七是 Process Template Response Middleware-এর Order গুরুত্বপূর্ণ—এগুলি যেভাবে Sorted আছে সেভাবে Forward Order-এ Call হয়।

---

১৩৭.৩ Process Template Response-এর Syntax ও Signature

১৩৭.৩.১ Process Template Response-এর সম্পূর্ণ Syntax

```python
def process_template_response(self, request, response):
    """
    Process Template Response Middleware Hook
    
    Parameters:
    - self: Middleware class instance
    - request: HttpRequest object containing all request data
    - response: TemplateResponse object returned from the view
    
    Returns:
    - None: Continue to template rendering (render() will be called)
    - HttpResponse: Return response directly (render() won't be called)
    """
    # Middleware logic goes here
    return None  # Default: continue to template rendering
```

১৩৭.৩.২ প্রতিটি Parameter-এর বিস্তারিত Word-by-Word বিশ্লেষণ

Parameter 1: self
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: self
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "আমি" বা "নিজে" - Python-এর Instance Method-এর প্রথম প্যারামিটার।
উদ্দেশ্য: Middleware Class-এর Instance-কে Reference করা, যাতে Class-এর Attribute এবং Method Access করা যায়।
ব্যাকরণ: Python-এ Instance Method-এর প্রথম প্যারামিটার সবসময় self হয় (নামটি Convention, তবে এটি পরিবর্তন করা যায়)।
Python কেন ব্যবহার করে: Python-এ Object-Oriented Programming-এর অংশ হিসেবে Instance Method-এ Current Object-কে Reference করার জন্য self ব্যবহার করা হয়।
উদাহরণ: self.get_response, self.CACHE_TIMEOUT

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
· request.session → Session Data

Parameter 3: response
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: response
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "প্রতিক্রিয়া" - View থেকে Return হওয়া TemplateResponse Object।
উদ্দেশ্য: TemplateResponse-এর সব ডেটা (Template Name, Context, Headers, Status Code) Access এবং Modify করা।
ব্যাকরণ: এটি django.template.response.TemplateResponse Class-এর একটি Instance।
Django কেন ব্যবহার করে: Django-তে TemplateResponse একটি বিশেষ Response Type যা Template Render করার আগে Process করার সুযোগ দেয়।
উদাহরণ:

· response.template_name → কোন Template Render হবে ('dashboard.html')
· response.context_data → Template-এ পাঠানো Context Dictionary ({'user': user, 'courses': courses})
· response.status_code → HTTP Status Code (200, 404, 500)
· response.headers → HTTP Headers Dictionary
· response.cookies → Cookies Dictionary
· response.render() → Template Process করে HttpResponse তৈরি করে

১৩৭.৩.৩ Return Value-এর বিস্তারিত বিশ্লেষণ

Return Value 1: None
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: None
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "কিছুই না" - Python-এর বিশেষ মান যা "কোনো মান নেই" বোঝায়।
উদ্দেশ্য: Process Template Response থেকে None Return করলে Django বুঝতে পারে যে Middleware-এর কাজ শেষ, এখন TemplateResponse-এর render() মেথড Call হবে।
ব্যাকরণ: Python-এ None একটি Singleton Object যা Absence of Value বোঝায়।
Django কেন ব্যবহার করে: Django Middleware Chain-এ None একটি Signal হিসেবে কাজ করে যে Middleware Response তৈরি করেনি, তাই পরবর্তী Middleware বা Template Rendering-এ যেতে হবে।
ফলাফল: TemplateResponse-এর render() মেথড Call হয়, Template Process হয়, HTML তৈরি হয়।
উদাহরণ:

```python
def process_template_response(self, request, response):
    # কিছু Logic
    return None  # Template Render করুন
```

Return Value 2: HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "HTTP প্রতিক্রিয়া" - Django-র HttpResponse Class-এর Instance যা Client-এ পাঠানো হবে।
উদ্দেশ্য: Process Template Response থেকে HttpResponse Return করলে Django বুঝতে পারে Middleware Response তৈরি করেছে, তাই TemplateResponse-এর render() মেথড আর Call হবে না।
ব্যাকরণ: HttpResponse একটি Class যা Content, Status Code, Headers ধারণ করে।
Django কেন ব্যবহার করে: Middleware-কে Template Render করার আগেই Response তৈরি করার সুযোগ দেয়, যা Performance এবং Control-এর জন্য ভালো।
ফলাফল: Template Skip হয়, Response সরাসরি Client-এ যায়।
উদাহরণ:

```python
def process_template_response(self, request, response):
    if some_condition:
        return HttpResponse("Custom response", status=200)
    return None
```

---

১৩৭.৪ TemplateResponse এবং HttpResponse-এর মধ্যে পার্থক্য

১৩৭.৪.১ TemplateResponse কী?

TemplateResponse হলো Django-র একটি বিশেষ Response Type যা Template-এর Name এবং Context Data ধারণ করে, কিন্তু তাৎক্ষণিকভাবে Template Process করে না। এটি তখনই Template Process করে যখন render() মেথড Call হয়। এটি HttpResponse-এর Subclass।

১৩৭.৪.২ HttpResponse কী?

HttpResponse হলো Django-র বেস Response Class যা সরাসরি Content (HTML, JSON, ইত্যাদি) ধারণ করে। এটি Template Process করে না—Content ইতিমধ্যে তৈরি করা থাকে।

১৩৭.৪.৩ TemplateResponse বনাম HttpResponse-এর তুলনা

বৈশিষ্ট্য TemplateResponse HttpResponse
Template Name ✅ থাকে ❌ থাকে না
Context Data ✅ থাকে ❌ থাকে না
render() মেথড ✅ আছে ❌ নেই
Process Template Response Hook ✅ Call হয় ❌ Call হয় না
Template Process render() Call হলে ইতিমধ্যে Process করা
Performance Lazy (যখন প্রয়োজন) Immediate
Middleware Modification Context, Template পরিবর্তন করা যায় Content সরাসরি পরিবর্তন করা যায়

১৩৭.৪.৪ TemplateResponse-এর Source Code

```python
# django/template/response.py

class TemplateResponse(HttpResponse):
    """
    A HttpResponse that renders a template.
    """
    def __init__(self, request, template, context=None, content_type=None, 
                 status=None, charset=None, using=None, headers=None):
        # Initialize with template and context
        self.template_name = template
        self.context_data = context or {}
        # ... other initialization
    
    def render(self):
        """
        Render the template and set the content.
        """
        if self._is_rendered:
            return self
        
        # Process the template
        content = loader.render_to_string(
            self.template_name, 
            self.context_data,
            self._request,
            using=self.using
        )
        self.content = content
        self._is_rendered = True
        return self
```

---

১৩৭.৫ Process Template Response-এর Internal Workflow (Step-by-Step)

১৩৭.৫.১ সম্পূর্ণ Internal Workflow (প্রত্যেক ধাপ বিস্তারিত)

ধাপ ১: View থেকে Response Return হয়
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· View Function বা Class-Based View Execute হয়।
· View থেকে TemplateResponse Object Return হয়:

```python
return TemplateResponse(request, 'dashboard.html', {'user': user})
```

· অথবা shortcut ব্যবহার করে:

```python
return render(request, 'dashboard.html', {'user': user})
```

· render() shortcut আসলে TemplateResponse তৈরি করে এবং render() Call করে। কিন্তু Process Template Response Hook render() Call হওয়ার আগে Execute হয়।

ধাপ ২: Django Process Template Response Hook Call করে
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Django প্রথমে Check করে যে Response-এ render() মেঠড আছে কিনা (hasattr(response, 'render')).
· যদি render() মেঠড থাকে, তাহলে Django বুঝতে পারে এটি একটি TemplateResponse।
· Django সব Middleware-এর process_template_response() মেঠড Call করে (যে Middleware-এ এটি Define করা আছে)।
· Call করার সময় request এবং response পাঠানো হয়।

ধাপ ৩: Process Template Response Logic Execute হয়
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Middleware-এর ভেতরের Logic চলে (যেমন Context Modification, Template Change, Header Modification)।
· middleware.process_template_response(request, response)

ধাপ ৪: Decision (None vs HttpResponse)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· যদি Middleware থেকে None Return করে → TemplateResponse-এর render() Call হয়।
· যদি Middleware থেকে HttpResponse Return করে → render() Skip হয়, Response সরাসরি Process Response-এ যায়।

ধাপ ৫: Template Rendering (যদি None Return হয়ে থাকে)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· TemplateResponse-এর render() মেঠড Call হয়।
· Template Loader Template খোঁজে এবং Context-এর সাথে Render করে।
· HTML Content তৈরি হয় এবং Response-এ Set হয়।

ধাপ ৬: Process Response
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· process_response() Call হয়।
· Response Client-এ পাঠানো হয়।

---

১৩৭.৬ Django Source Code-এ Process Template Response-এর Actual Implementation

১৩৭.৬.১ Django Core Handler-এর Source Code (Line by Line, Word by Word)

Django-র Core Handler-এ process_template_response-এর জন্য নিচের Logic Implement করা আছে। Source Codeটি django/core/handlers/base.py ফাইলে অবস্থিত।

```python
# django/core/handlers/base.py (Simplified for understanding)

class BaseHandler:
    """
    Base handler for Django requests.
    """
    
    def __init__(self):
        self._middleware_chain = None
        self._template_response_middleware = None
    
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
            # No view found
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
        
        # Step 5: Process Template Response Middleware
        if hasattr(response, 'render'):
            for middleware in self._middleware_chain:
                if hasattr(middleware, 'process_template_response'):
                    # 💥 This is our Process Template Response hook
                    response = middleware.process_template_response(request, response)
                    if response:
                        # If middleware returns HttpResponse, break the loop
                        # But we need to check if it's a TemplateResponse or HttpResponse
                        if not hasattr(response, 'render'):
                            break
        
        # Step 6: Render Template (if TemplateResponse)
        if hasattr(response, 'render'):
            response = response.render()
        
        # Step 7: Process Response
        for middleware in reversed(self._middleware_chain):
            if hasattr(middleware, 'process_response'):
                response = middleware.process_response(request, response)
        
        return response
```

১৩৭.৬.২ Source Code-এর Line-by-Line বিশ্লেষণ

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

─────────────────────────────────────────────────────────────────
Line 2-4: def init(self): self._middleware_chain = None self._template_response_middleware = None
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Constructor মেঠড, যা Handler Initialize করে।

⚙️ এই লাইন কী করে:
_middleware_chain এবং _template_response_middleware Attribute-গুলো Initialize করে।

─────────────────────────────────────────────────────────────────
Line 5: def get_response(self, request):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
get_response() মেঠড ডিফাইন করা, যা Request নিয়ে Response তৈরি করে।

⚙️ এই লাইন কী করে:
HttpRequest নেয় এবং HttpResponse Return করে।

─────────────────────────────────────────────────────────────────
Line 6-9: Process Request Loop
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Request Middleware Loop - প্রথম হুক।

⚙️ এই লাইন কী করে:
সব Middleware-এর process_request() Call করে। যদি কোনো Response Return হয়, Loop বন্ধ হয়ে যায়।

─────────────────────────────────────────────────────────────────
Line 10-14: URL Resolver - Find the view
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
URL Resolver - View খোঁজা।

⚙️ এই লাইন কী করে:
get_resolver() URL Resolver Instance নেয়। resolver.resolve() Request Path-এর সাথে Match করা View খোঁজে। view_func, view_args, view_kwargs Return করে।

─────────────────────────────────────────────────────────────────
Line 15-20: Process View Middleware Loop
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process View Middleware Loop - তৃতীয় হুক।

⚙️ এই লাইন কী করে:
সব Middleware-এর process_view() Call করে। যদি কোনো Middleware HttpResponse Return করে, Loop বন্ধ হয়ে যায়।

─────────────────────────────────────────────────────────────────
Line 21-22: View Execution
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
View Execution - View Call করা।

⚙️ এই লাইন কী করে:
view_func Call করে response = view_func(request, *view_args, **view_kwargs)।

─────────────────────────────────────────────────────────────────
Line 23-34: 💥 Process Template Response Middleware Loop (আমাদের আলোচ্য বিষয়)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Template Response Middleware Loop - চতুর্থ হুক।

⚙️ এই লাইন কী করে:
প্রথমে Check করে যে response-এ render() মেঠড আছে কিনা (hasattr(response, 'render'))। যদি থাকে, তাহলে এটি TemplateResponse।

তারপর সব Middleware-এর process_template_response() Call করে (যে Middleware-এ এটি Define করা আছে)।

যদি কোনো Middleware থেকে HttpResponse Return হয় (যার render() মেঠড নেই), তাহলে Loop বন্ধ হয়ে যায় এবং render() Call হয় না।

─────────────────────────────────────────────────────────────────
Line 35-37: Render Template
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Template Rendering - TemplateResponse-এর render() মেঠড Call করা।

⚙️ এই লাইন কী করে:
যদি response-এ render() মেঠড থাকে (TemplateResponse), তাহলে response = response.render() Call করে Template Process করে HTML তৈরি করে।

─────────────────────────────────────────────────────────────────
Line 38-42: Process Response Middleware Loop
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Response Middleware Loop - পঞ্চম হুক (সবশেষে)।

⚙️ এই লাইন কী করে:
reversed() দিয়ে Middleware-কে উল্টো ক্রমে Process Response Call করে।

─────────────────────────────────────────────────────────────────
Line 43: return response
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
চূড়ান্ত Response Return করা।

---

১৩৭.৬.৩ Source Code-এর Word-by-Word বিশ্লেষণ (গুরুত্বপূর্ণ শব্দ)

Word 1: hasattr
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "হ্যাজ অ্যাট্রিবিউট" - Python-এর Built-in Function যা Object-এর কোনো Attribute বা Method আছে কিনা Check করে।
উদ্দেশ্য: Response-এ render() মেঠড আছে কিনা Check করা, যা নির্ধারণ করে এটি TemplateResponse কিনা।
ব্যাকরণ: hasattr(object, 'attribute_name') → True বা False Return করে।
উদাহরণ: hasattr(response, 'render') → True যদি TemplateResponse হয়, False যদি HttpResponse হয়।

Word 2: render
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "রেন্ডার" - TemplateResponse-এর মেঠড যা Template Process করে HTML তৈরি করে।
উদ্দেশ্য: Template এবং Context-কে Combine করে HTML Content তৈরি করা।

Word 3: process_template_response
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "টেমপ্লেট প্রতিক্রিয়া প্রক্রিয়াকরণ" - Middleware-এর চতুর্থ হুক।
উদ্দেশ্য: Template Render হওয়ার আগে Response Modify করার সুযোগ দেওয়া।

Word 4: response.render()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "প্রতিক্রিয়া রেন্ডার" - TemplateResponse-এর render() মেঠড Call করা।
উদ্দেশ্য: Template Process করে Content তৈরি করা।

---

১৩৭.৭ Custom Middleware-এ Process Template Response তৈরি করা (সম্পূর্ণ বিস্তারিত)

১৩৭.৭.১ Basic Process Template Response Middleware (Zero to Hero)

```python
# middleware.py
from django.http import HttpResponse

class SimpleProcessTemplateResponseMiddleware:
    """
    A simple middleware that demonstrates process_template_response.
    This middleware logs the template being rendered and always continues.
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
    
    def process_template_response(self, request, response):
        """
        Process template response before the template is rendered.
        This method is called only for TemplateResponse objects.
        """
        # Log the template that is being rendered
        print(f"Template being rendered: {response.template_name}")
        print(f"Context data: {response.context_data}")
        
        # Always return None to continue to template rendering
        return None
```

এই Middleware-এর প্রতিটি অংশের বিস্তারিত বিশ্লেষণ:

─────────────────────────────────────────────────────────────────
Line 1: from django.http import HttpResponse
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
HttpResponse Class Import করা, যা Response Return করার জন্য প্রয়োজন।

শব্দ 1: from → "থেকে" - Python-এ Import Statement-এর অংশ।
শব্দ 2: django.http → Django-র HTTP Module।
শব্দ 3: import → "আমদানি" - Python-এ Import Keyword।
শব্দ 4: HttpResponse → Django-র Response Class।

─────────────────────────────────────────────────────────────────
Line 2: class SimpleProcessTemplateResponseMiddleware:
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
SimpleProcessTemplateResponseMiddleware নামে একটি Class তৈরি করা।

─────────────────────────────────────────────────────────────────
Line 3-5: """ A simple middleware that demonstrates process_template_response. This middleware logs the template being rendered and always continues. """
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
Line 11: def process_template_response(self, request, response):
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
process_template_response() Method ডিফাইন করা - এটি Middleware-এর চতুর্থ হুক।

─────────────────────────────────────────────────────────────────
Line 12-13: print(f"Template being rendered: {response.template_name}") print(f"Context data: {response.context_data}")
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Template এবং Context-এর তথ্য Console-এ Print করা।

· response.template_name → কোন Template Render হবে
· response.context_data → Template-এ পাঠানো Context Dictionary

─────────────────────────────────────────────────────────────────
Line 14: return None
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
None Return করে, যাতে Template Rendering হতে পারে।

১৩৭.৭.২ Process Template Response-এ Context Modification (বিস্তারিত)

```python
# middleware.py
from django.utils.timezone import now

class ContextModificationMiddleware:
    """
    Middleware that adds extra context data to all templates.
    This is useful for adding global data like notifications, user info, etc.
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
    
    def process_template_response(self, request, response):
        """
        Add extra context data to the template response.
        """
        # Get the context data (it's a dictionary)
        context = response.context_data
        
        # Add current year to all templates
        context['current_year'] = now().year
        
        # Add user info if authenticated
        if request.user.is_authenticated:
            context['user'] = request.user
            context['user_full_name'] = request.user.get_full_name()
            context['user_email'] = request.user.email
        
        # Add site name
        context['site_name'] = 'Skillion LMS'
        
        # Add notification count if user is authenticated
        if request.user.is_authenticated:
            # This could be a database query
            from myapp.models import Notification
            context['notification_count'] = Notification.objects.filter(
                user=request.user, is_read=False
            ).count()
        
        # Add current path for navigation highlighting
        context['current_path'] = request.path
        
        # Add CSRF token for forms (if not already present)
        if 'csrf_token' not in context:
            context['csrf_token'] = request.COOKIES.get('csrftoken', '')
        
        # Add meta tags
        context['meta_title'] = 'Skillion - Learning Management System'
        context['meta_description'] = 'Learn with Skillion - The best LMS platform'
        
        return None  # Continue to template rendering with updated context
```

১৩৭.৭.৩ Process Template Response-এ Template Modification (বিস্তারিত)

```python
# middleware.py
import re
from django.utils.http import is_safe_url

class TemplateModificationMiddleware:
    """
    Middleware that changes the template based on conditions.
    This is useful for mobile templates, A/B testing, etc.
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
    
    def process_template_response(self, request, response):
        """
        Change the template based on request conditions.
        """
        template_name = response.template_name
        
        # Condition 1: Mobile vs Desktop
        user_agent = request.META.get('HTTP_USER_AGENT', '').lower()
        is_mobile = any([
            'mobile' in user_agent,
            'android' in user_agent,
            'iphone' in user_agent,
            'ipad' in user_agent,
            'tablet' in user_agent,
        ])
        
        if is_mobile:
            # Add 'mobile/' prefix for mobile templates
            if not template_name.startswith('mobile/'):
                response.template_name = f"mobile/{template_name}"
        
        # Condition 2: User prefers dark mode
        dark_mode = request.COOKIES.get('dark_mode', 'false') == 'true'
        if dark_mode:
            # Add dark theme suffix
            if not template_name.endswith('_dark.html'):
                # Replace .html with _dark.html
                response.template_name = template_name.replace('.html', '_dark.html')
        
        # Condition 3: A/B Testing for specific pages
        if template_name == 'dashboard.html':
            # Split users into A and B groups
            user_id = request.user.id if request.user.is_authenticated else 0
            if user_id % 2 == 0:
                response.template_name = 'dashboard_variant_a.html'
            else:
                response.template_name = 'dashboard_variant_b.html'
        
        # Condition 4: Language-based template
        language = request.COOKIES.get('language', 'en')
        if language != 'en' and not template_name.startswith(f'{language}/'):
            if template_name.endswith('.html'):
                base_name = template_name.replace('.html', '')
                response.template_name = f"{language}/{base_name}.html"
        
        # Add a note to context about template change
        response.context_data['original_template'] = template_name
        response.context_data['final_template'] = response.template_name
        
        return None
```

১৩৭.৭.৪ Process Template Response-এ Response Replacement (বিস্তারিত)

```python
# middleware.py
from django.http import HttpResponse, HttpResponseRedirect
from django.shortcuts import render
from django.core.cache import cache

class ResponseReplacementMiddleware:
    """
    Middleware that can replace the response with a different response.
    This is useful for error handling, maintenance mode, etc.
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
    
    def process_template_response(self, request, response):
        """
        Replace the template response with a different response.
        """
        # Check 1: Maintenance Mode
        maintenance_mode = getattr(request, 'maintenance_mode', False)
        if maintenance_mode:
            return render(request, 'maintenance.html', status=503)
        
        # Check 2: Feature Flag Disabled
        feature_flag = getattr(request, 'feature_flag_disabled', False)
        if feature_flag:
            return render(request, 'feature_unavailable.html', status=404)
        
        # Check 3: User Agreement
        if request.user.is_authenticated:
            needs_agreement = getattr(request.user, 'needs_agreement', False)
            if needs_agreement and request.path != '/agreement/':
                return HttpResponseRedirect('/agreement/')
        
        # Check 4: Subscription Expired
        if request.user.is_authenticated:
            subscription_expired = getattr(request.user, 'subscription_expired', False)
            if subscription_expired and not request.path.startswith('/subscription/'):
                return render(
                    request, 
                    'subscription_expired.html', 
                    {'days_overdue': 5},
                    status=403
                )
        
        # Check 5: Custom Error Handling
        if response.status_code == 404:
            # Custom 404 page
            return render(request, '404.html', status=404)
        
        if response.status_code == 500:
            # Custom 500 page
            return render(request, '500.html', status=500)
        
        # Check 6: Rate Limit Exceeded
        rate_limit_exceeded = getattr(request, 'rate_limit_exceeded', False)
        if rate_limit_exceeded:
            return render(
                request,
                'rate_limit_exceeded.html',
                {'retry_after': 60},
                status=429
            )
        
        # Continue with original response
        return None
```

১৩৭.৭.৫ Process Template Response-এ Response Caching (বিস্তারিত)

```python
# middleware.py
from django.core.cache import cache
from django.utils.timezone import now
import hashlib
import json

class TemplateResponseCacheMiddleware:
    """
    Middleware that caches template responses.
    This caches the rendered HTML for faster subsequent requests.
    """
    
    CACHE_TIMEOUT = 60 * 15  # 15 minutes
    CACHE_PREFIX = 'template_cache_'
    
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
    
    def _generate_cache_key(self, request, response):
        """
        Generate a unique cache key based on request and template.
        """
        key_parts = [
            request.path,
            str(request.user.id if request.user.is_authenticated else 'anonymous'),
            response.template_name if hasattr(response, 'template_name') else '',
            request.META.get('HTTP_ACCEPT_LANGUAGE', 'en'),
        ]
        
        # Add query parameters
        if request.GET:
            sorted_params = sorted(request.GET.items())
            key_parts.append(json.dumps(sorted_params))
        
        raw_key = ':'.join(key_parts)
        return f"{self.CACHE_PREFIX}{hashlib.md5(raw_key.encode()).hexdigest()}"
    
    def process_template_response(self, request, response):
        """
        Check cache and return cached response if available.
        """
        # Only cache GET requests
        if request.method != 'GET':
            return None
        
        # Skip caching for admin and static
        if request.path.startswith('/admin/') or request.path.startswith('/static/'):
            return None
        
        # Generate cache key
        cache_key = self._generate_cache_key(request, response)
        
        # Check if cached response exists
        cached_response = cache.get(cache_key)
        
        if cached_response is not None:
            # Return cached response directly (skip template rendering)
            print(f"Template cache hit for {request.path}")
            return cached_response
        
        # Store original render method
        original_render = response.render
        
        def cached_render():
            """
            Custom render method that caches the rendered content.
            """
            # Call original render
            rendered = original_render()
            
            # Cache the response after rendering
            cache.set(cache_key, response, self.CACHE_TIMEOUT)
            print(f"Template cache set for {request.path}")
            
            return rendered
        
        # Replace render method with cached version
        response.render = cached_render
        
        return None  # Continue to template rendering (will use cached_render)
```

১৩৭.৭.৬ Process Template Response-এ Response Logging (বিস্তারিত)

```python
# middleware.py
import logging
from django.utils.timezone import now
import json

logger = logging.getLogger(__name__)

class TemplateResponseLoggingMiddleware:
    """
    Middleware that logs template response information.
    Useful for debugging and analytics.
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
    
    def process_template_response(self, request, response):
        """
        Log template response information.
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
            'template': response.template_name if hasattr(response, 'template_name') else 'N/A',
            'status_code': response.status_code,
            'context_keys': list(response.context_data.keys()) if hasattr(response, 'context_data') else [],
            'content_type': response.get('Content-Type', 'N/A'),
            'ip': request.META.get('REMOTE_ADDR', ''),
            'user_agent': request.META.get('HTTP_USER_AGENT', '')[:200],
        }
        
        # Log the data
        logger.info(f"Template response: {json.dumps(log_data, default=str)}")
        
        # Add custom header with logging info (for debugging)
        response['X-Template-Name'] = response.template_name if hasattr(response, 'template_name') else 'N/A'
        
        return None
```

১৩৭.৭.৭ Process Template Response-এ Response Compression (বিস্তারিত)

```python
# middleware.py
import gzip
from io import BytesIO
from django.http import HttpResponse

class CompressionMiddleware:
    """
    Middleware that compresses template responses using gzip.
    Saves bandwidth and improves performance.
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
    
    def process_template_response(self, request, response):
        """
        Compress the response after rendering.
        """
        # Check if client accepts gzip encoding
        accept_encoding = request.META.get('HTTP_ACCEPT_ENCODING', '')
        if 'gzip' not in accept_encoding:
            return None
        
        # Check if response is already compressed
        if response.get('Content-Encoding') == 'gzip':
            return None
        
        # Check if response is compressible (text-based)
        content_type = response.get('Content-Type', '')
        if not content_type.startswith('text/') and 'json' not in content_type and 'javascript' not in content_type:
            return None
        
        # Store original render method
        original_render = response.render
        
        def compressed_render():
            """
            Custom render method that compresses the content.
            """
            # Call original render
            rendered = original_render()
            
            # Get content
            content = response.content
            
            # Compress using gzip
            out = BytesIO()
            with gzip.GzipFile(fileobj=out, mode='wb') as f:
                f.write(content)
            
            compressed_content = out.getvalue()
            
            # Update response
            response.content = compressed_content
            response['Content-Encoding'] = 'gzip'
            response['Content-Length'] = len(compressed_content)
            response['Vary'] = 'Accept-Encoding'
            
            return rendered
        
        # Replace render method with compressed version
        response.render = compressed_render
        
        return None
```

১৩৭.৭.৮ Process Template Response-এ Header Modification (বিস্তারিত)

```python
# middleware.py
from django.utils.timezone import now
from datetime import timedelta

class HeaderModificationMiddleware:
    """
    Middleware that modifies HTTP headers in the response.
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
    
    def process_template_response(self, request, response):
        """
        Add or modify headers in the response.
        """
        # Security Headers
        response['X-Content-Type-Options'] = 'nosniff'
        response['X-Frame-Options'] = 'DENY'
        response['X-XSS-Protection'] = '1; mode=block'
        response['Referrer-Policy'] = 'strict-origin-when-cross-origin'
        
        # CSP (Content Security Policy)
        response['Content-Security-Policy'] = (
            "default-src 'self'; "
            "script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; "
            "style-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net; "
            "img-src 'self' data: https:; "
            "font-src 'self' https://cdn.jsdelivr.net; "
            "connect-src 'self' https://api.skillion.com;"
        )
        
        # Cache Control
        if request.user.is_authenticated:
            # Don't cache authenticated pages
            response['Cache-Control'] = 'no-cache, no-store, must-revalidate'
            response['Pragma'] = 'no-cache'
            response['Expires'] = '0'
        else:
            # Cache public pages
            response['Cache-Control'] = 'public, max-age=3600'
        
        # CORS Headers (for API responses)
        if request.path.startswith('/api/'):
            response['Access-Control-Allow-Origin'] = '*'
            response['Access-Control-Allow-Methods'] = 'GET, POST, PUT, DELETE, OPTIONS'
            response['Access-Control-Allow-Headers'] = 'Content-Type, Authorization, X-CSRFToken'
        
        # Security Headers for HSTS (HTTPS)
        if request.is_secure():
            response['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains; preload'
        
        # Custom header with server info
        response['X-Powered-By'] = 'Skillion LMS'
        
        # Add execution time header
        if hasattr(request, '_start_time'):
            import time
            elapsed = time.time() - request._start_time
            response['X-Execution-Time'] = f"{elapsed:.3f}s"
        
        return None
```

১৩৭.৭.৯ Process Template Response-এ Cookie Setting (বিস্তারিত)

```python
# middleware.py
from django.utils.timezone import now
from datetime import timedelta
import random

class CookieSettingMiddleware:
    """
    Middleware that sets cookies in the response.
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
    
    def process_template_response(self, request, response):
        """
        Set cookies in the response.
        """
        # Set a session cookie (if not already set)
        if not request.COOKIES.get('session_id'):
            import uuid
            session_id = str(uuid.uuid4())
            response.set_cookie(
                'session_id',
                session_id,
                max_age=60 * 60 * 24 * 30,  # 30 days
                httponly=True,
                secure=request.is_secure(),
                samesite='Lax'
            )
        
        # Set a theme preference cookie
        if not request.COOKIES.get('theme'):
            response.set_cookie(
                'theme',
                'light',
                max_age=60 * 60 * 24 * 365,  # 1 year
                httponly=False,
                samesite='Lax'
            )
        
        # Set a language preference cookie
        if not request.COOKIES.get('language'):
            # Detect language from Accept-Language header
            accept_language = request.META.get('HTTP_ACCEPT_LANGUAGE', 'en')
            primary_language = accept_language.split(',')[0].split('-')[0]
            response.set_cookie(
                'language',
                primary_language if primary_language in ['en', 'bn', 'hi'] else 'en',
                max_age=60 * 60 * 24 * 365,
                httponly=False,
                samesite='Lax'
            )
        
        # Set a "last_visit" cookie
        response.set_cookie(
            'last_visit',
            now().isoformat(),
            max_age=60 * 60 * 24 * 30,
            httponly=True,
            samesite='Lax'
        )
        
        # Set an A/B testing cookie
        if not request.COOKIES.get('ab_variant'):
            variant = 'A' if random.random() < 0.5 else 'B'
            response.set_cookie(
                'ab_variant',
                variant,
                max_age=60 * 60 * 24 * 30,
                httponly=False,
                samesite='Lax'
            )
        
        # Set a tracking cookie (GDPR compliant)
        if request.GET.get('utm_source'):
            response.set_cookie(
                'utm_source',
                request.GET.get('utm_source'),
                max_age=60 * 60 * 24 * 30,
                httponly=False,
                samesite='Lax'
            )
        
        return None
```

---

১৩৭.৮ settings.py-তে Middleware Configuration

১৩৭.৮.১ MIDDLEWARE List-এ Custom Middleware যোগ করা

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
    
    # Custom Middleware with process_template_response
    # Order matters! Process Template Response runs in this order.
    
    # 1. Logging - Log before any modification
    'myapp.middleware.TemplateResponseLoggingMiddleware',
    
    # 2. Context Modification - Add global context
    'myapp.middleware.ContextModificationMiddleware',
    
    # 3. Template Modification - Change template based on conditions
    'myapp.middleware.TemplateModificationMiddleware',
    
    # 4. Cookie Setting - Set cookies
    'myapp.middleware.CookieSettingMiddleware',
    
    # 5. Header Modification - Add/Modify headers
    'myapp.middleware.HeaderModificationMiddleware',
    
    # 6. Compression - Compress response
    'myapp.middleware.CompressionMiddleware',
    
    # 7. Caching - Cache template responses
    'myapp.middleware.TemplateResponseCacheMiddleware',
    
    # 8. Response Replacement - Check last
    'myapp.middleware.ResponseReplacementMiddleware',
]
```

১৩৭.৮.২ Middleware Order-এর গুরুত্ব

Process Template Response Middleware-এর ক্রম অত্যন্ত গুরুত্বপূর্ণ। কারণ:

১. Logging Middleware-কে প্রথমে রাখা ভালো, যাতে সব Response-এর Log হয়।
২. Context Modification-কে Template Modification-এর আগে রাখা ভালো, যাতে Context পরিবর্তন করে Template-এর Decision নেওয়া যায়।
৩. Cache Middleware-কে Response Replacement-এর আগে রাখা ভালো, যাতে Cache Response প্রতিস্থাপিত না হয়।
四是 Compression Middleware-কে Header Modification-এর পরে রাখা ভালো, যাতে Compression Header সঠিকভাবে Set হয়।

---

১৩৭.৯ Process Template Response-এর Real-World Scenarios (বিস্তারিত)

১৩৭.৯.১ Scenario 1: Multi-Language Support

```python
# middleware.py
from django.utils.translation import get_language

class LanguageMiddleware:
    """
    Middleware that adds language-specific context and templates.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        response = self.get_response(request)
        return response
    
    def process_template_response(self, request, response):
        """
        Add language context and modify template if needed.
        """
        # Get current language
        language = get_language()
        
        # Add language to context
        response.context_data['LANGUAGE_CODE'] = language
        response.context_data['LANGUAGE_NAME'] = dict(settings.LANGUAGES).get(language, 'English')
        
        # Check if we need a language-specific template
        if language != 'en':
            template_name = response.template_name
            if isinstance(template_name, str) and not template_name.startswith(f'{language}/'):
                # Try to load language-specific template
                response.template_name = f"{language}/{template_name}"
        
        return None
```

১৩৭.৯.২ Scenario 2: User-Specific Content

```python
# middleware.py
from myapp.models import Notification, Cart

class UserSpecificContentMiddleware:
    """
    Middleware that adds user-specific content to all templates.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        response = self.get_response(request)
        return response
    
    def process_template_response(self, request, response):
        """
        Add user-specific content to template context.
        """
        if request.user.is_authenticated:
            # Add notifications
            response.context_data['unread_notifications'] = Notification.objects.filter(
                user=request.user, is_read=False
            )[:10]
            response.context_data['notification_count'] = Notification.objects.filter(
                user=request.user, is_read=False
            ).count()
            
            # Add cart items
            cart_items = Cart.objects.filter(user=request.user, is_active=True)
            response.context_data['cart_items'] = cart_items
            response.context_data['cart_count'] = cart_items.count()
            
            # Add user profile
            if hasattr(request.user, 'profile'):
                response.context_data['user_profile'] = request.user.profile
        
        return None
```

---

১৩৭.১০ Process Template Response-এর Common Mistakes এবং সমাধান (বিস্তারিত)

১৩৭.১০.১ TemplateResponse-এর পরিবর্তে HttpResponse Return করা

❌ ভুল উদাহরণ:

```python
def process_template_response(self, request, response):
    # This middleware will never run if view returns HttpResponse
    return None
```

🔍 সমস্যা বিশ্লেষণ:
Process Template Response শুধুমাত্র তখনই Execute হয় যখন View থেকে TemplateResponse Return হয়। যদি View থেকে HttpResponse Return হয় (যেমন: JsonResponse, HttpResponseRedirect), তাহলে এই Middleware Execute হয় না।

✅ সঠিক সমাধান:

```python
def process_template_response(self, request, response):
    # Check if response is TemplateResponse
    if hasattr(response, 'render'):
        # This is a TemplateResponse, we can process it
        response.context_data['extra'] = 'value'
    else:
        # This is a HttpResponse, we can't modify context
        pass
    return None
```

১৩৭.১০.২ Context Data পরিবর্তন করা কিন্তু Save না করা

❌ ভুল উদাহরণ:

```python
def process_template_response(self, request, response):
    # This works - context_data is a dictionary
    response.context_data['new_key'] = 'new_value'
    return None
```

এটি সঠিকভাবে কাজ করে, কারণ context_data একটি Mutable Dictionary।

✅ সঠিক উদাহরণ (কোনো সমস্যা নেই):

```python
def process_template_response(self, request, response):
    response.context_data['new_key'] = 'new_value'
    return None
```

১৩৭.১০.৩ template_name ভুলভাবে পরিবর্তন করা

❌ ভুল উদাহরণ:

```python
def process_template_response(self, request, response):
    # This replaces the template name correctly
    response.template_name = 'new_template.html'
    return None
```

✅ সঠিক উদাহরণ (টাইপ চেক সহ):

```python
def process_template_response(self, request, response):
    if isinstance(response.template_name, str):
        response.template_name = 'new_template.html'
    else:
        # template_name might be a list or tuple
        response.template_name = ['new_template.html'] + list(response.template_name)
    return None
```

১৩৭.১০.৪ HttpResponse Return করার পর Render Skip করা

❌ ভুল উদাহরণ:

```python
def process_template_response(self, request, response):
    if some_condition:
        return HttpResponse("Custom response")
    return None
```

এটি সঠিকভাবে কাজ করে—যদি HttpResponse Return হয়, তাহলে render() Skip হয়।

✅ সঠিক উদাহরণ (স্ট্যাটাস কোড সহ):

```python
def process_template_response(self, request, response):
    if some_condition:
        return HttpResponse("Custom response", status=403)
    return None
```

---

১৩৭.১১ Process Template Response-এর Best Practices (বিস্তারিত)

১. Keep It Fast (দ্রুত রাখুন): Process Template Response প্রতিটি TemplateResponse-এ Execute হয়, তাই Logic যতটা সম্ভব দ্রুত রাখুন। Database Query Minimize করুন।

২. Use Caching (ক্যাশে ব্যবহার করুন): Context Data বা Template Lookup-এ যদি Database Query করতে হয়, তবে Cache ব্যবহার করুন।

৩. Return None by Default (ডিফল্ট None Return করুন): বেশিরভাগ ক্ষেত্রে Process Template Response থেকে None Return করুন। HttpResponse শুধুমাত্র প্রয়োজনীয় ক্ষেত্রে Return করুন।

四是 Handle Exceptions (Exception হ্যান্ডেল করুন): Process Template Response-এ সবসময় Exception Handle করুন, যাতে Response ব্যর্থ না হয়।

五是 Use hasattr Check (hasattr চেক ব্যবহার করুন): response-এ render() মেঠড আছে কিনা Check করতে hasattr(response, 'render') ব্যবহার করুন।

六是 Context Modification (Context পরিবর্তন): Context-এ Data যোগ করার সময় Key Conflict Avoid করুন। সঠিক নামকরণ করুন (যেমন: 'global_user' ব্যবহার করবেন না, 'user' ব্যবহার করুন)।

七是 Template Modification (Template পরিবর্তন): Template পরিবর্তন করার সময় Fallback Template রাখুন, যাতে Template না পাওয়া গেলে Error না হয়।

八是 Middleware Order (Middleware ক্রম): Logging → Context → Template → Headers → Compression → Cache → Replacement এই Order Best Practice।

九是 Testing (পরীক্ষা): Process Template Response Middleware-এর Unit Test লিখুন। Test করে দেখুন Context সঠিকভাবে যোগ হচ্ছে এবং Template সঠিকভাবে পরিবর্তন হচ্ছে।

十是 Documentation (ডকুমেন্টেশন): Middleware-এর উদ্দেশ্য এবং Logic Document করুন।

---

১৩৭.১২ Skillion Project-এ Process Template Response-এর বাস্তবায়ন (সম্পূর্ণ বিস্তারিত)

১৩৭.১২.১ Skillion/middleware.py (Process Template Response অংশ)

```python
# Skillion/middleware.py
"""
Skillion Project Custom Middleware - Process Template Response
All template response middleware for the Skillion LMS platform.
"""

from django.http import HttpResponse, HttpResponseRedirect
from django.shortcuts import render
from django.core.cache import cache
from django.utils.timezone import now
from django.conf import settings
import logging
import gzip
from io import BytesIO

logger = logging.getLogger(__name__)


class SkillionContextMiddleware:
    """
    Middleware that adds global context data to all templates in Skillion.
    This includes site name, year, user info, notifications, etc.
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
    
    def process_template_response(self, request, response):
        """
        Add global context data to all template responses.
        """
        # Check if this is a TemplateResponse
        if not hasattr(response, 'render'):
            return None
        
        # Get context data
        context = response.context_data
        
        # Add site-wide data
        context['site_name'] = 'Skillion LMS'
        context['site_year'] = now().year
        context['current_path'] = request.path
        context['current_url'] = request.build_absolute_uri()
        
        # Add user data
        if request.user.is_authenticated:
            context['user'] = request.user
            context['user_full_name'] = request.user.get_full_name() or request.user.username
            context['user_email'] = request.user.email
            context['user_is_staff'] = request.user.is_staff
            context['user_is_teacher'] = request.user.groups.filter(name='Teachers').exists()
            context['user_is_student'] = request.user.groups.filter(name='Students').exists()
            
            # Add notification data (cached)
            cache_key = f"skillion_notifications_{request.user.id}"
            notification_data = cache.get(cache_key)
            
            if notification_data is None:
                from Skillion.notifications.models import Notification
                unread = Notification.objects.filter(
                    user=request.user, is_read=False
                )
                notification_data = {
                    'count': unread.count(),
                    'recent': unread[:5]
                }
                cache.set(cache_key, notification_data, 60 * 5)  # 5 minutes
            
            context['notification_count'] = notification_data['count']
            context['recent_notifications'] = notification_data['recent']
            
            # Add cart data
            from Skillion.cart.models import Cart
            cart = Cart.objects.filter(user=request.user, is_active=True).first()
            context['cart_count'] = cart.items.count() if cart else 0
        
        # Add settings
        context['DEBUG'] = settings.DEBUG
        context['GOOGLE_ANALYTICS_ID'] = getattr(settings, 'GOOGLE_ANALYTICS_ID', '')
        
        # Add meta tags
        context['meta_title'] = getattr(response, 'meta_title', 'Skillion - Learning Management System')
        context['meta_description'] = getattr(response, 'meta_description', 
            'Learn with Skillion - The best LMS platform for online education.')
        
        return None


class SkillionTemplateModificationMiddleware:
    """
    Middleware that modifies templates based on conditions in Skillion.
    Handles mobile templates, dark mode, A/B testing, etc.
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
    
    def process_template_response(self, request, response):
        """
        Modify template based on request conditions.
        """
        if not hasattr(response, 'render'):
            return None
        
        template_name = response.template_name
        if not isinstance(template_name, str):
            return None
        
        # Condition 1: Mobile device detection
        user_agent = request.META.get('HTTP_USER_AGENT', '').lower()
        is_mobile = any([
            'mobile' in user_agent,
            'android' in user_agent,
            'iphone' in user_agent,
            'ipad' in user_agent,
        ])
        
        if is_mobile and not template_name.startswith('mobile/'):
            response.template_name = f"mobile/{template_name}"
            response.context_data['is_mobile'] = True
        
        # Condition 2: Dark mode preference
        dark_mode = request.COOKIES.get('skillion_theme', 'light') == 'dark'
        if dark_mode and not template_name.endswith('_dark.html'):
            response.template_name = template_name.replace('.html', '_dark.html')
            response.context_data['dark_mode'] = True
        
        # Condition 3: Course-specific template
        if 'course' in template_name and hasattr(request, '_skillion_course_id'):
            course_id = request._skillion_course_id
            # Check if course-specific template exists
            course_template = template_name.replace('.html', f'_course{course_id}.html')
            # Template loader will try to find it
            # If it exists, it will be used
        
        # Condition 4: A/B testing for landing page
        if template_name == 'landing.html':
            ab_variant = request.COOKIES.get('skillion_ab_variant', 'A')
            if ab_variant == 'B':
                response.template_name = 'landing_variant_b.html'
                response.context_data['ab_variant'] = 'B'
            else:
                response.context_data['ab_variant'] = 'A'
        
        return None


class SkillionSecurityHeadersMiddleware:
    """
    Middleware that adds security headers to all responses in Skillion.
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
    
    def process_template_response(self, request, response):
        """
        Add security headers to the response.
        """
        # Security headers
        response['X-Content-Type-Options'] = 'nosniff'
        response['X-Frame-Options'] = 'DENY'
        response['X-XSS-Protection'] = '1; mode=block'
        response['Referrer-Policy'] = 'strict-origin-when-cross-origin'
        response['Permissions-Policy'] = (
            'geolocation=(), microphone=(), camera=(), '
            'payment=(), usb=(), battery=(), '
            'accelerometer=(), gyroscope=()'
        )
        
        # Content Security Policy
        csp = (
            "default-src 'self'; "
            "script-src 'self' 'unsafe-inline' 'unsafe-eval' "
            "https://cdn.jsdelivr.net https://code.jquery.com https://cdnjs.cloudflare.com; "
            "style-src 'self' 'unsafe-inline' "
            "https://cdn.jsdelivr.net https://cdnjs.cloudflare.com; "
            "img-src 'self' data: https: http:; "
            "font-src 'self' https://cdn.jsdelivr.net https://cdnjs.cloudflare.com; "
            "connect-src 'self' https://api.skillion.com wss://api.skillion.com; "
            "frame-src 'self' https://www.youtube.com; "
            "media-src 'self' https:; "
            "object-src 'none'; "
            "base-uri 'self'; "
            "form-action 'self'; "
            "upgrade-insecure-requests;"
        )
        response['Content-Security-Policy'] = csp
        
        # HSTS (HTTPS only)
        if request.is_secure():
            response['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains; preload'
        
        # Cache Control
        if request.user.is_authenticated:
            response['Cache-Control'] = 'no-cache, no-store, must-revalidate, private'
            response['Pragma'] = 'no-cache'
            response['Expires'] = '0'
        else:
            response['Cache-Control'] = 'public, max-age=3600, stale-while-revalidate=86400'
        
        return None


class SkillionTemplateCacheMiddleware:
    """
    Middleware that caches template responses in Skillion.
    Improves performance by caching rendered templates.
    """
    
    CACHE_TIMEOUT = 60 * 15  # 15 minutes
    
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
    
    def _generate_cache_key(self, request, response):
        """
        Generate a unique cache key for the template response.
        """
        import hashlib
        import json
        
        key_parts = [
            request.path,
            str(request.user.id if request.user.is_authenticated else 'anonymous'),
            response.template_name if hasattr(response, 'template_name') else '',
            request.COOKIES.get('skillion_theme', 'light'),
            request.META.get('HTTP_ACCEPT_LANGUAGE', 'en'),
        ]
        
        if request.GET:
            sorted_params = sorted(request.GET.items())
            key_parts.append(json.dumps(sorted_params))
        
        raw_key = ':'.join(key_parts)
        return f"skillion_template_cache_{hashlib.md5(raw_key.encode()).hexdigest()}"
    
    def process_template_response(self, request, response):
        """
        Check cache and return cached response if available.
        """
        # Only cache GET requests
        if request.method != 'GET':
            return None
        
        # Skip caching for admin, static, and authenticated pages
        if (request.path.startswith('/admin/') or 
            request.path.startswith('/static/') or 
            request.path.startswith('/media/')):
            return None
        
        # Skip caching for authenticated users (they have session data)
        if request.user.is_authenticated:
            return None
        
        # Generate cache key
        cache_key = self._generate_cache_key(request, response)
        
        # Check if cached response exists
        cached_response = cache.get(cache_key)
        
        if cached_response is not None:
            # Return cached response
            logger.info(f"Template cache hit for {request.path}")
            return cached_response
        
        # Store original render method
        original_render = response.render
        
        def cached_render():
            """
            Custom render method that caches the rendered content.
            """
            # Call original render
            rendered = original_render()
            
            # Cache the response after rendering
            cache.set(cache_key, response, self.CACHE_TIMEOUT)
            logger.info(f"Template cache set for {request.path}")
            
            return rendered
        
        # Replace render method with cached version
        response.render = cached_render
        
        return None


class SkillionCompressionMiddleware:
    """
    Middleware that compresses template responses in Skillion.
    Saves bandwidth and improves performance.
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
    
    def process_template_response(self, request, response):
        """
        Compress the response if client supports gzip.
        """
        # Check if client accepts gzip
        accept_encoding = request.META.get('HTTP_ACCEPT_ENCODING', '')
        if 'gzip' not in accept_encoding:
            return None
        
        # Check if response is already compressed
        if response.get('Content-Encoding') == 'gzip':
            return None
        
        # Check if response is compressible
        content_type = response.get('Content-Type', '')
        compressible = any([
            content_type.startswith('text/'),
            'json' in content_type,
            'javascript' in content_type,
            'xml' in content_type,
            'css' in content_type,
        ])
        
        if not compressible:
            return None
        
        # Store original render method
        original_render = response.render
        
        def compressed_render():
            """
            Custom render method that compresses the content.
            """
            # Call original render
            rendered = original_render()
            
            # Get content
            content = response.content
            
            # Compress using gzip
            out = BytesIO()
            with gzip.GzipFile(fileobj=out, mode='wb') as f:
                f.write(content)
            
            compressed_content = out.getvalue()
            
            # Update response
            response.content = compressed_content
            response['Content-Encoding'] = 'gzip'
            response['Content-Length'] = len(compressed_content)
            response['Vary'] = 'Accept-Encoding'
            
            return rendered
        
        # Replace render method with compressed version
        response.render = compressed_render
        
        return None
```

১৩৭.১২.২ Skillion/settings.py-তে Middleware Configuration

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
    
    # 1. Context - Add global context first
    'Skillion.middleware.SkillionContextMiddleware',
    
    # 2. Template Modification - Change template based on conditions
    'Skillion.middleware.SkillionTemplateModificationMiddleware',
    
    # 3. Security Headers - Add headers
    'Skillion.middleware.SkillionSecurityHeadersMiddleware',
    
    # 4. Compression - Compress response (before caching)
    'Skillion.middleware.SkillionCompressionMiddleware',
    
    # 5. Cache - Cache template responses
    'Skillion.middleware.SkillionTemplateCacheMiddleware',
]
```

---

১৩৭.১৩ Process Template Response-এর Interview Questions ও উত্তর (বিস্তারিত)

প্রশ্ন ১: Process Template Response কী এবং এটি কখন Execute হয়?

উত্তর: Process Template Response হলো Django Middleware-এর চতুর্থ হুক যা View থেকে TemplateResponse Return করার পর, কিন্তু TemplateResponse-এর render() মেঠড Call হওয়ার আগে Execute হয়। এটি শুধুমাত্র তখনই Execute হয় যখন View থেকে TemplateResponse (যার render() মেঠড আছে) Return হয়। HttpResponse Return করলে এটি Execute হয় না।

প্রশ্ন ২: Process Template Response-এর ২টি Parameter কী কী?

উত্তর: Process Template Response-এর ২টি Parameter হলো:

1. request: HttpRequest Object যা User, Session, GET, POST, Headers-সহ সব Request Data ধারণ করে।
2. response: TemplateResponse Object যা View থেকে Return হয়েছে। এতে template_name, context_data, status_code, headers ইত্যাদি থাকে।

প্রশ্ন ৩: Process Template Response থেকে None এবং HttpResponse Return করলে কী হয়?

উত্তর: Process Template Response থেকে None Return করলে TemplateResponse-এর render() মেঠড Call হয় এবং Template Process হয়। HttpResponse Return করলে render() Skip হয় এবং সেই HttpResponse সরাসরি Process Response-এ চলে যায়।

প্রশ্ন ৪: Process Template Response-এ Context Modification কীভাবে করবেন?

উত্তর: response.context_data একটি Dictionary (Mutable), তাই সরাসরি Key-Value যোগ করতে পারেন: response.context_data['new_key'] = 'new_value'। এটি Template-এ সেই Context Variable Access করতে দেয়।

প্রশ্ন ৫: Process Template Response-এ Template Modification কীভাবে করবেন?

উত্তর: response.template_name পরিবর্তন করে: response.template_name = 'new_template.html'। এটি কোন Template Render হবে তা পরিবর্তন করে। Mobile Device-এর জন্য Mobile Template ব্যবহার করা যায়।

প্রশ্ন ৬: Process Template Response এবং Process Response-এর মধ্যে পার্থক্য কী?

উত্তর: Process Template Response TemplateResponse-এর render() হওয়ার আগে Execute হয় (শুধুমাত্র TemplateResponse-এর জন্য)। Process Response সব Response-এর জন্য Execute হয় (HttpResponse এবং TemplateResponse উভয়ের জন্য) এবং Response-এর সবশেষে Execute হয়।

প্রশ্ন ৭: TemplateResponse-এর render() মেঠড কী করে?

উত্তর: render() মেঠড Template Loader ব্যবহার করে Template খোঁজে, Context-এর সাথে Render করে HTML তৈরি করে, এবং Response-এর Content Set করে। এটি TemplateResponse-কে HttpResponse-এ রূপান্তর করে।

প্রশ্ন ৮: Skillion Project-এ Process Template Response কীভাবে ব্যবহার করা হয়েছে?

উত্তর: Skillion Project-এ SkillionContextMiddleware তৈরি করা হয়েছে যা সব Template-এ Global Context (site_name, year, user info, notifications, cart count) যোগ করে। SkillionTemplateModificationMiddleware Mobile Template এবং Dark Mode Template পরিবর্তন করে। SkillionSecurityHeadersMiddleware Security Headers যোগ করে। SkillionCompressionMiddleware GZip Compression করে। SkillionTemplateCacheMiddleware Template Response Cache করে।

প্রশ্ন ৯: Process Template Response-এ Exception Handling কেন গুরুত্বপূর্ণ?

উত্তর: Process Template Response-এ Exception ঘটলে Template Rendering ব্যর্থ হতে পারে এবং User 500 Error দেখতে পারে। Exception Handle করলে আপনি Fallback Response Return করতে পারেন বা Error Log করতে পারেন।

প্রশ্ন ১০: Process Template Response Middleware-এর সঠিক Order কী হওয়া উচিত?

উত্তর: Process Template Response Middleware-এর Order হওয়া উচিত:

1. Logging (সবসময় প্রথমে)
2. Context Modification (Global Context যোগ)
3. Template Modification (Template পরিবর্তন)
4. Header Modification (Headers যোগ)
5. Compression (Response Compress)
6. Caching (Response Cache)
7. Response Replacement (সবশেষে)

---

১৩৭.১৪ অনুশীলনী (Exercises)

১৩৭.১৪.১: একটি Middleware তৈরি করুন যা Process Template Response ব্যবহার করে সব Template-এ current_year Context Variable যোগ করে।

১৩৭.১৪.২: Process Template Response ব্যবহার করে একটি Mobile Detection Middleware তৈরি করুন যা Mobile Device-এ Mobile Template ব্যবহার করে।

১৩৭.১৪.৩: Process Template Response ব্যবহার করে একটি Dark Mode Middleware তৈরি করুন যা Cookie-এর ভিত্তিতে Dark Template ব্যবহার করে।

১৩৭.১৪.৪: Process Template Response ব্যবহার করে একটি Template Cache Middleware তৈরি করুন যা ১০ মিনিটের জন্য Template Response Cache করে।

১৩৭.১৪.৫: Process Template Response ব্যবহার করে একটি Security Headers Middleware তৈরি করুন যা X-Content-Type-Options, X-Frame-Options, X-XSS-Protection Headers যোগ করে।

১৩৭.১৪.৬: Skillion Project-এর জন্য একটি Middleware তৈরি করুন যা Process Template Response ব্যবহার করে সব Template-এ User-এর Notification Count যোগ করে।

১৩৭.১৪.৭: Process Template Response ব্যবহার করে একটি Language Middleware তৈরি করুন যা Cookie-এর ভিত্তিতে Language-Specific Template ব্যবহার করে।

১৩৭.১৪.৮: Process Template Response ব্যবহার করে একটি GZip Compression Middleware তৈরি করুন যা Response Compress করে।

১৩৭.১৪.৯: Process Template Response ব্যবহার করে একটি A/B Testing Middleware তৈরি করুন যা ৫০% User-কে Variant A এবং ৫০% User-কে Variant B দেখায়।

১৩৭.১৪.১০: Process Template Response ব্যবহার করে একটি Maintenance Mode Middleware তৈরি করুন যা Maintenance Mode Enabled থাকলে Maintenance Page দেখায়।

---

১৩৭.১৫ সারাংশ (Summary)

১. Process Template Response হলো Django Middleware-এর চতুর্থ হুক যা View থেকে TemplateResponse Return করার পর, কিন্তু render() Call হওয়ার আগে Execute হয়।

২. Process Template Response শুধুমাত্র TemplateResponse-এর জন্য Execute হয় (HttpResponse-এর জন্য নয়)।

三是 Process Template Response-এর ২টি Parameter: request (HttpRequest) এবং response (TemplateResponse)।

四是 Process Template Response থেকে None Return করলে render() Call হয়, HttpResponse Return করলে render() Skip হয়।

五是 Process Template Response ব্যবহার করে Context Modification, Template Modification, Response Replacement, Caching, Compression, Header Modification, Cookie Setting, এবং Logging করা যায়।

六是 Process Template Response Middleware-এর Order গুরুত্বপূর্ণ: Logging → Context → Template → Headers → Compression → Cache → Replacement।

七是 Skillion Project-এ SkillionContextMiddleware, SkillionTemplateModificationMiddleware, SkillionSecurityHeadersMiddleware, SkillionCompressionMiddleware, এবং SkillionTemplateCacheMiddleware তৈরি করা হয়েছে।

八是 Process Template Response-এর Common Mistakes: HttpResponse Return করলে render() Skip হয়, Context Modification-এর সময় Key Conflict এড়ানো, এবং Template পরিবর্তনের সময় Fallback Template রাখা।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১৩৭ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১৩৭ সম্পূর্ণরূপে শেষ হয়েছে। আমি Process Template Response-এর সংজ্ঞা, উদ্দেশ্য, Middleware Lifecycle-এ অবস্থান, Syntax, প্রতিটি Parameter-এর Word-by-Word বিশ্লেষণ, Return Value-এর বিশ্লেষণ, TemplateResponse এবং HttpResponse-এর মধ্যে পার্থক্য, Internal Workflow, Source Code-এর Line-by-Line ও Word-by-Word বিশ্লেষণ, Custom Middleware তৈরি (Context Modification, Template Modification, Response Replacement, Caching, Compression, Header Modification, Cookie Setting, Logging), settings.py-তে Configuration, Real-World Scenarios, Common Mistakes ও সমাধান, Best Practices, Skillion Project-এর সম্পূর্ণ বাস্তবায়ন, ১০টি Interview Questions ও উত্তর, এবং ১০টি অনুশীলনী—সবকিছু বিস্তারিতভাবে কভার করেছি।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩৭ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১৩৮ (Process Response)-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━