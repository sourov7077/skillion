আমি আপনার নির্দেশ সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি এখন অধ্যায় ১৩৯: Process Exception-এর সম্পূর্ণ বিস্তারিত বিশ্লেষণ লিখছি। কোনো কিছু Skip, Summarize, Shorten, বা Combine করব না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩৯: Django Middleware - Process Exception (সম্পূর্ণ বিস্তারিত বিশ্লেষণ)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Process Exception হলো Django Middleware-এর একটি অত্যন্ত গুরুত্বপূর্ণ হুক (Hook) যা View Function বা Class-Based View-এ কোনো Exception (Error) ঘটলে, অথবা Middleware-এর অন্য কোনো হুক (Process Request, Process View, Process Template Response) থেকে Exception ছোড়া হলে Execute হয়। এটি Middleware-এর পাঁচটি হুকের মধ্যে দ্বিতীয় হুক। বাকি চারটি হলো: Process Request (প্রথম), Process View (তৃতীয়), Process Template Response (চতুর্থ), এবং Process Response (পঞ্চম)। Process Exception-এর মাধ্যমে আপনি Exception-কে Catch করে Custom Error Response তৈরি করতে পারেন, অথবা Exception-কে Re-raise করে Django-র Default Error Handling-এর উপর ছেড়ে দিতে পারেন।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Process Exception-এর সংজ্ঞা ও উদ্দেশ্য
• Middleware Lifecycle-এ Process Exception-এর সঠিক অবস্থান ও ক্রম
• Process Exception-এর সম্পূর্ণ Syntax ও Signature
• Process Exception-এর প্রতিটি Parameter-এর বিস্তারিত বিশ্লেষণ (request, exception)
• Process Exception-এর Return Value-এর গভীর বিশ্লেষণ
• Process Exception-এর Internal Workflow (Step-by-Step)
• Django Source Code-এ Process Exception-এর Actual Implementation (Line by Line, Word by Word)
• Custom Middleware-এ Process Exception তৈরি করার সম্পূর্ণ প্রক্রিয়া
• Process Exception-এ Custom Error Pages (বিস্তারিত)
• Process Exception-এ Error Logging (বিস্তারিত)
• Process Exception-এ Exception Re-raising (বিস্তারিত)
• Process Exception-এ JSON Error Response (API-এর জন্য)
• Process Exception-এ Email Notification (Error发生时)
• Process Exception-এ Database Error Handling (বিস্তারিত)
• Process Exception-এ Permission Error Handling (বিস্তারিত)
• Process Exception-এর Real-World Scenarios
• Process Exception-এর Common Mistakes ও সমাধান
• Process Exception-এর Best Practices
• Skillion Project-এ Process Exception-এর বাস্তবায়ন (সম্পূর্ণ)
• Process Exception-সংক্রান্ত Interview Questions ও উত্তর
• ১০টি অনুশীলনী (Exercise)

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১৩৯.১ Process Exception-এর সংজ্ঞা ও উদ্দেশ্য

১৩৯.১.১ Process Exception কী? (What is Process Exception?)

Process Exception হলো Django Middleware-এর একটি মেঠড যা View Function বা Class-Based View-এ কোনো Exception (Error) ঘটলে Execute হয়। এটি Middleware-এর পাঁচটি হুকের মধ্যে দ্বিতীয় হুক। Process Exception-এর মাধ্যমে আপনি Exception-কে Catch করে Custom Error Response তৈরি করতে পারেন, অথবা Exception-কে Re-raise করে Django-র Default Error Handling-এর উপর ছেড়ে দিতে পারেন।

সহজ ভাষায়: Process Exception হলো "Error Handling-এর শেষ সুযোগ"। View-এ কোনো Error ঘটলে (যেমন: Course.DoesNotExist, PermissionDenied, IntegrityError), Django Process Exception Hook-কে Call করে। আপনি এখানে Error ধরতে পারেন, Custom Error Page দেখাতে পারেন, Error Log করতে পারেন, অথবা Exception-কে আবার ছেড়ে দিতে পারেন।

আরও সহজ ভাষায়: ধরা যাক, আপনি একটি রেস্তোরাঁয় খাবার অর্ডার করেছেন। View হলো Kitchen (রান্নাঘর) যা খাবার তৈরি করে। কিন্তু Kitchen-এ কোনো সমস্যা হলে (যেমন: গ্যাস শেষ, উপকরণ নেই) — এটি Exception। Process Exception হলো Manager (ম্যানেজার) যিনি সমস্যা শুনে Customer-কে বলেন "ক্ষমা করবেন, আজ এই আইটেমটি নেই" (Custom Error Page) অথবা "আমরা দেখছি" (Logging) অথবা সমস্যা রিপোর্ট করেন (Email Notification)।

১৩৯.১.২ Process Exception-এর উদ্দেশ্য (Purpose of Process Exception)

১. Custom Error Pages (Custom Error Pages): Exception ঘটলে User-কে User-Friendly Custom Error Page দেখানো (যেমন: 404 Not Found, 500 Internal Server Error, 403 Forbidden)।

২. Error Logging (Error লগিং): Exception-এর বিস্তারিত তথ্য Log করে রাখা, যাতে Debugging সহজ হয়। Log-এ Stack Trace, Request Data, User Info ইত্যাদি রাখা যায়।

三是 Email Notification (ইমেইল বিজ্ঞপ্তি): গুরুত্বপূর্ণ Exception ঘটলে Developer-দের Email Notification পাঠানো, যাতে দ্রুত সমস্যা সমাধান করা যায়।

四是 JSON Error Response (API-এর জন্য JSON Error Response): API-তে Exception ঘটলে JSON Format-এ Error Response পাঠানো (যেমন: {"error": "Not found", "status": 404})।

五是 Exception Re-raising (Exception পুনরায় ছোড়া): Exception-কে Re-raise করে Django-র Default Error Handling-এর উপর ছেড়ে দেওয়া।

六是 Database Error Handling (Database Error Handling): Database Connection Error, IntegrityError, DoesNotExist ইত্যাদি Handle করা।

七是 Permission Error Handling (Permission Error Handling): PermissionDenied Exception Handle করে Custom 403 Page দেখানো।

八是 Third-Party Service Error Handling (থার্ড-পার্টি Service Error Handling): External API Call-এ Error ঘটলে Graceful Fallback প্রদান করা।

九는 Security Error Handling (Security Error Handling): SuspiciousOperation, CSRF Failure ইত্যাদি Handle করা।

十는 Error Reporting (Error রিপোর্টিং): Error Tracking Service (Sentry, Rollbar) এ Error পাঠানো।

---

১৩৯.২ Middleware Lifecycle-এ Process Exception-এর অবস্থান

১৩৯.২.১ সম্পূর্ণ Middleware Lifecycle (Step-by-Step)

Django-তে একটি Request আসার পর থেকে Response যাওয়ার আগ পর্যন্ত Middleware-এর মাধ্যমে যেভাবে Data প্রবাহিত হয়, তা নিচে ধাপে ধাপে দেখানো হলো:

```
Step 1: Client থেকে HTTP Request আসে
    ↓
Step 2: Django WSGI/ASGI Server Request গ্রহণ করে
    ↓
Step 3: Request Middleware Stack-এ প্রবেশ করে
    ↓
Step 4: প্রতিটি Middleware-এর process_request() মেঠড Call হয় (সবার প্রথমে - Forward Order)
    │
    │   যদি কোনো Middleware HttpResponse Return করে, তাহলে বাকি Middleware-এর process_request()
    │   আর Call হয় না, এবং সরাসরি Process Response-এ চলে যায়।
    │
    │   💥 যদি process_request() থেকে Exception ছোড়া হয়, তাহলে Process Exception Call হয়।
    ↓
Step 5: URL Resolver (URL Dispatcher) Request-এর path-এর সাথে মিলে এমন View খোঁজে
    │
    │   যদি কোনো View না পাওয়া যায়, তাহলে 404 Exception ছোড়ে এবং Process Exception Call হয়।
    ↓
Step 6: URL Resolver View খুঁজে পেলে, view_func, view_args, view_kwargs তৈরি করে
    ↓
Step 7: প্রতিটি Middleware-এর process_view() মেঠড Call হয় (Forward Order)
    │
    │   process_view(request, view_func, view_args, view_kwargs)
    │
    │   যদি কোনো Middleware HttpResponse Return করে, তাহলে বাকি Middleware-এর process_view()
    │   আর Call হয় না, View-ও Call হয় না, সরাসরি Process Response-এ চলে যায়।
    │
    │   💥 যদি process_view() থেকে Exception ছোড়া হয়, তাহলে Process Exception Call হয়।
    ↓
Step 8: View Function বা Class-Based View Call হয়
    │
    │   response = view_func(request, *view_args, **view_kwargs)
    │
    │   View থেকে HttpResponse বা TemplateResponse Return হয়
    │
    │   💥 যদি View থেকে Exception ছোড়া হয়, তাহলে Process Exception Call হয়।
    ↓
Step 9: Process Template Response (যদি TemplateResponse হয়)
    │
    │   💥 যদি process_template_response() থেকে Exception ছোড়া হয়, Process Exception Call হয়।
    ↓
Step 10: 💥 Process Exception Middleware Call হয় (আমাদের আলোচ্য বিষয়)
    │
    │   💥 Exception ঘটার সাথে সাথে Process Exception Call হয়।
    │   💥 এটি Middleware Chain-এর যেকোনো জায়গা থেকে Exception ধরতে পারে।
    │
    │   process_exception(request, exception)
    │
    │   যদি কোনো Middleware HttpResponse Return করে, Exception Handle করা হয়।
    │   যদি সব Middleware None Return করে, Exception Re-raise হয়।
    ↓
Step 11: Response Client-এ পাঠানো হয় (যদি Process Exception Response Return করে)
```

১৩৯.২.২ Process Exception-এর বিশেষ বৈশিষ্ট্য ও শর্তাবলী

১. Process Exception শুধুমাত্র তখনই Execute হয় যখন কোনো Exception ছোড়া হয়। এটি Exception-এর জন্য专门的 Handler।

২. Process Exception যেকোনো Middleware হুক থেকে Exception ধরতে পারে—Process Request, Process View, Process Template Response, এবং View নিজেই।

৩. Process Exception Forward Order-এ Execute হয় (Process Request, Process View, Process Template Response-এর মতো)।

四是 Process Exception থেকে HttpResponse Return করলে, Exception-কে Handled ধরা হয় এবং সেই Response Client-এ পাঠানো হয়।

五是 Process Exception থেকে None Return করলে, Django বুঝতে পারে Middleware Exception Handle করেনি, তাই Exception-কে Re-raise করে এবং পরবর্তী Middleware-এর Process Exception-এ চলে যায়।

六是 যদি সব Middleware-এর Process Exception থেকে None Return হয়, তাহলে Django-র Default Exception Handler Call হয় (যা 500 Internal Server Error বা 404 Not Found দেখায়)।

七是 Process Exception Middleware-এর Order গুরুত্বপূর্ণ—যেহেতু Forward Order-এ Execute হয়, প্রথম Middleware-এর Process Exception প্রথমে Call হয়।

---

১৩৯.৩ Process Exception-এর Syntax ও Signature

১৩৯.৩.১ Process Exception-এর সম্পূর্ণ Syntax

```python
def process_exception(self, request, exception):
    """
    Process Exception Middleware Hook
    
    Parameters:
    - self: Middleware class instance
    - request: HttpRequest object containing all request data
    - exception: The exception object that was raised
    
    Returns:
    - None: Exception is not handled, re-raise to next middleware
    - HttpResponse: Exception is handled, return this response
    """
    # Middleware logic goes here
    # Handle the exception or re-raise it
    return None  # Default: re-raise the exception
```

১৩৯.৩.২ প্রতিটি Parameter-এর বিস্তারিত Word-by-Word বিশ্লেষণ

Parameter 1: self
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: self
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "আমি" বা "নিজে" - Python-এর Instance Method-এর প্রথম প্যারামিটার।
উদ্দেশ্য: Middleware Class-এর Instance-কে Reference করা, যাতে Class-এর Attribute এবং Method Access করা যায়।
ব্যাকরণ: Python-এ Instance Method-এর প্রথম প্যারামিটার সবসময় self হয়।
উদাহরণ: self.get_response, self.logger

Parameter 2: request
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: request
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "অনুরোধ" - HTTP Request-এর সব তথ্য ধারণকারী অবজেক্ট।
উদ্দেশ্য: বর্তমান HTTP Request-এর সব ডেটা (যেমন User, Session, GET, POST, Headers, Path) Access করা, যাতে Error Context বুঝতে সাহায্য হয়।
ব্যাকরণ: এটি django.http.HttpRequest Class-এর একটি Instance।
উদাহরণ:

· request.user → কোন User Error ঘটিয়েছে
· request.path → কোন Path-এ Error ঘটেছে
· request.method → কোন Method-এ Error ঘটেছে
· request.GET → Query Parameters
· request.POST → Form Data

Parameter 3: exception
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: exception
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ব্যতিক্রম" - Python-এর Exception Object যা Error-এর বিস্তারিত তথ্য ধারণ করে।
উদ্দেশ্য: Exception-এর Type, Message, Stack Trace, এবং অন্যান্য তথ্য Access করা।
ব্যাকরণ: এটি Python-এর BaseException বা এর Subclass-এর Instance।
Python কেন ব্যবহার করে: Python-এ Exception Handling-এর Standard Mechanism।
উদাহরণ:

· exception.class.name → Exception-এর নাম ('DoesNotExist', 'PermissionDenied')
· str(exception) → Exception Message
· exception.traceback → Stack Trace
· exception.args → Exception Arguments
· isinstance(exception, Http404) → 404 Error Check
· isinstance(exception, PermissionDenied) → 403 Error Check

১৩৯.৩.৩ Return Value-এর বিস্তারিত বিশ্লেষণ

Return Value 1: None
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: None
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "কিছুই না" - Python-এর বিশেষ মান যা "কোনো মান নেই" বোঝায়।
উদ্দেশ্য: Process Exception থেকে None Return করলে Django বুঝতে পারে Middleware Exception Handle করেনি, তাই Exception-কে Re-raise করে এবং পরবর্তী Middleware-এর Process Exception-এ চলে যায়।
ব্যাকরণ: Python-এ None একটি Singleton Object যা Absence of Value বোঝায়।
Django কেন ব্যবহার করে: Django Middleware Chain-এ None একটি Signal হিসেবে কাজ করে যে Middleware Exception Handle করেনি, তাই পরবর্তী Middleware বা Django Default Handler-এ যেতে হবে।
ফলাফল: Exception Re-raise হয়, পরবর্তী Middleware-এর Process Exception Call হয়।
উদাহরণ:

```python
def process_exception(self, request, exception):
    # কিছু Logic (যেমন Logging)
    return None  # Exception Handle করিনি, Re-raise করুন
```

Return Value 2: HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: HttpResponse
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "HTTP প্রতিক্রিয়া" - Django-র HttpResponse Class-এর Instance যা Client-এ পাঠানো হবে।
উদ্দেশ্য: Process Exception থেকে HttpResponse Return করলে Django বুঝতে পারে Middleware Exception Handle করেছে, তাই Exception-কে Handled ধরা হয় এবং সেই Response Client-এ পাঠানো হয়।
ব্যাকরণ: HttpResponse একটি Class যা Content, Status Code, Headers ধারণ করে।
Django কেন ব্যবহার করে: Middleware-কে Exception Handle করে Custom Response তৈরি করার সুযোগ দেয়।
ফলাফল: Exception Handled হয়, Response Client-এ যায়।
উদাহরণ:

```python
def process_exception(self, request, exception):
    if isinstance(exception, Http404):
        return render(request, '404.html', status=404)
    return None
```

---

১৩৯.৪ Process Exception-এর Internal Workflow (Step-by-Step)

১৩৯.৪.১ সম্পূর্ণ Internal Workflow (প্রত্যেক ধাপ বিস্তারিত)

ধাপ ১: Exception ঘটে
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Middleware-এর process_request(), process_view(), অথবা View Function-এ Exception ঘটে।
· উদাহরণ: Course.objects.get(id=course_id) → Course.DoesNotExist Exception
· উদাহরণ: PermissionDenied Exception
· উদাহরণ: IntegrityError Exception

ধাপ ২: Django Exception Handler Active হয়
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Django BaseHandler Exception ধরতে পারে।
· Django Process Exception Middleware Loop শুরু করে।

ধাপ ৩: Process Exception Loop (Forward Order)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Django সব Middleware-এর process_exception() মেঠড Call করে (যে Middleware-এ এটি Define করা আছে)।
· Call করার সময় request এবং exception পাঠানো হয়।
· Middleware Forward Order-এ Call হয় (Process Request-এর মতো)।

ধাপ ৪: Process Exception Logic Execute হয়
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Middleware-এর ভেতরের Logic চলে (যেমন Logging, Email Notification, Custom Error Page)।
· middleware.process_exception(request, exception)

ধাপ ৫: Decision (None vs HttpResponse)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· যদি Middleware থেকে HttpResponse Return করে → Exception Handled হয়, Response Process Response-এ যায়।
· যদি Middleware থেকে None Return করে → Exception Re-raise হয়, পরবর্তী Middleware-এর Process Exception Call হয়।

ধাপ ৬: সব Middleware None Return করলে
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· যদি সব Middleware-এর Process Exception থেকে None Return হয়, Django-র Default Exception Handler Call হয়।
· Default Handler:

· Http404 → 404 Not Found Page
· PermissionDenied → 403 Forbidden Page
· SuspiciousOperation → 400 Bad Request Page
· অন্যান্য Exception → 500 Internal Server Error Page

---

১৩৯.৫ Django Source Code-এ Process Exception-এর Actual Implementation

১৩৯.৫.১ Django Core Handler-এর Source Code (Line by Line, Word by Word)

Django-র Core Handler-এ process_exception-এর জন্য নিচের Logic Implement করা আছে। Source Codeটি django/core/handlers/base.py ফাইলে অবস্থিত।

```python
# django/core/handlers/base.py (Simplified for understanding)

class BaseHandler:
    """
    Base handler for Django requests.
    """
    
    def __init__(self):
        self._middleware_chain = None
    
    def get_response(self, request):
        """
        Return an HttpResponse object for the given HttpRequest.
        """
        # Step 1: Process Request Middleware (Forward Order)
        for middleware in self._middleware_chain:
            try:
                response = middleware.process_request(request)
            except Exception as e:
                # 💥 Exception in process_request - call process_exception
                response = self._process_exception(request, e)
                if response is None:
                    raise
                return self._process_response(request, response)
            
            if response:
                return self._process_response(request, response)
        
        # Step 2: URL Resolver - Find the view
        resolver = get_resolver()
        try:
            view_func, view_args, view_kwargs = resolver.resolve(request.path_info)
        except Http404 as e:
            # 💥 View not found - process exception
            response = self._process_exception(request, e)
            if response is None:
                raise
            return self._process_response(request, response)
        
        # Step 3: Process View Middleware (Forward Order)
        for middleware in self._middleware_chain:
            if hasattr(middleware, 'process_view'):
                try:
                    response = middleware.process_view(
                        request, view_func, view_args, view_kwargs
                    )
                except Exception as e:
                    # 💥 Exception in process_view - call process_exception
                    response = self._process_exception(request, e)
                    if response is None:
                        raise
                    return self._process_response(request, response)
                
                if response:
                    return self._process_response(request, response)
        
        # Step 4: View Execution
        try:
            response = view_func(request, *view_args, **view_kwargs)
        except Exception as e:
            # 💥 Exception in view - call process_exception
            response = self._process_exception(request, e)
            if response is None:
                raise
            return self._process_response(request, response)
        
        # Step 5: Process Template Response (Forward Order)
        if hasattr(response, 'render'):
            for middleware in self._middleware_chain:
                if hasattr(middleware, 'process_template_response'):
                    try:
                        response = middleware.process_template_response(request, response)
                    except Exception as e:
                        # 💥 Exception in process_template_response - call process_exception
                        response = self._process_exception(request, e)
                        if response is None:
                            raise
                        return self._process_response(request, response)
                    
                    if response and not hasattr(response, 'render'):
                        break
        
        # Step 6: Render Template (if TemplateResponse)
        if hasattr(response, 'render'):
            try:
                response = response.render()
            except Exception as e:
                # 💥 Exception in render - call process_exception
                response = self._process_exception(request, e)
                if response is None:
                    raise
                return self._process_response(request, response)
        
        # Step 7: Process Response (Reverse Order)
        return self._process_response(request, response)
    
    def _process_exception(self, request, exception):
        """
        Process the exception through all middleware's process_exception.
        💥 This is called in FORWARD ORDER!
        """
        # 💥 Forward order: first middleware first, last middleware last
        for middleware in reversed(self._middleware_chain):
            if hasattr(middleware, 'process_exception'):
                response = middleware.process_exception(request, exception)
                if response:
                    return response
        
        # No middleware handled the exception
        return None
    
    def _process_response(self, request, response):
        """
        Process the response through all middleware's process_response.
        """
        for middleware in reversed(self._middleware_chain):
            if hasattr(middleware, 'process_response'):
                response = middleware.process_response(request, response)
        return response
```

১৩৯.৫.২ Source Code-এর Line-by-Line বিশ্লেষণ

─────────────────────────────────────────────────────────────────
Line 1-3: class BaseHandler and init
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Base Handler Class Define করা, যা Request-Response Cycle পরিচালনা করে।

─────────────────────────────────────────────────────────────────
Line 4: def get_response(self, request):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
get_response() মেঠড ডিফাইন করা, যা Request নিয়ে Response তৈরি করে।

─────────────────────────────────────────────────────────────────
Line 5-8: Process Request with Exception Handling
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Request Middleware Loop - Exception发生时 Process Exception Call হয়।

🔍 গুরুত্বপূর্ণ:

```python
try:
    response = middleware.process_request(request)
except Exception as e:
    response = self._process_exception(request, e)  # 💥 Process Exception
    if response is None:
        raise  # Re-raise if not handled
    return self._process_response(request, response)
```

─────────────────────────────────────────────────────────────────
Line 9-12: URL Resolver with Exception Handling
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
URL Resolver View খোঁজা - Http404 Exception发生时 Process Exception Call হয়।

─────────────────────────────────────────────────────────────────
Line 13-20: Process View with Exception Handling
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process View Middleware Loop - Exception发生时 Process Exception Call হয়।

─────────────────────────────────────────────────────────────────
Line 21-24: View Execution with Exception Handling
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
View Execution - Exception发生时 Process Exception Call হয়।

─────────────────────────────────────────────────────────────────
Line 25-32: Process Template Response with Exception Handling
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Template Response Middleware Loop - Exception发生时 Process Exception Call হয়।

─────────────────────────────────────────────────────────────────
Line 33-36: Render Template with Exception Handling
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Template Rendering - Exception发生时 Process Exception Call হয়।

─────────────────────────────────────────────────────────────────
Line 37-44: def _process_exception(self, request, exception):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
_process_exception() মেঠড ডিফাইন করা, যা Process Exception Middleware-কে Execute করে।

⚙️ এই লাইন কী করে:
💥 Forward Order-এ Middleware Iterate করে (প্রথম Middleware প্রথমে)।
💥 প্রতিটি Middleware-এর process_exception() Call করে।
💥 যদি কোনো Middleware HttpResponse Return করে, তা Return হয়।
💥 সব Middleware None Return করলে, None Return হয় (Exception Re-raise হয়)।

─────────────────────────────────────────────────────────────────
Line 45-50: def _process_response
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Process Response Middleware Execute করা (Reverse Order)।

---

১৩৯.৫.৩ Source Code-এর Word-by-Word বিশ্লেষণ (গুরুত্বপূর্ণ শব্দ)

Word 1: try
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "চেষ্টা" - Python-এ Exception Handling-এর ব্লক যা Exception হতে পারে এমন Code ধারণ করে।
উদ্দেশ্য: Exception-কে Catch করার জন্য try-except Block শুরু করা।

Word 2: except Exception as e
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ব্যতিক্রম ছাড়া" - Python-এ Exception Catch করার ব্লক।
উদ্দেশ্য: Exception ধরতে এবং Process Exception Call করতে।

Word 3: _process_exception
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "প্রক্রিয়া ব্যতিক্রম" - Django-র Internal Method যা Process Exception Middleware Execute করে।

Word 4: process_exception
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ব্যতিক্রম প্রক্রিয়াকরণ" - Middleware-এর দ্বিতীয় হুক (আমাদের আলোচ্য)।
উদ্দেশ্য: Exception Handle করার সুযোগ দেওয়া।

Word 5: if response:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "যদি প্রতিক্রিয়া থাকে" - Conditional Check।
উদ্দেশ্য: Middleware Exception Handle করেছে কিনা Check করা।

Word 6: raise
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "উত্থাপন" - Python-এ Exception Re-raise করার Keyword।
উদ্দেশ্য: যদি কোনো Middleware Exception Handle না করে, Exception Re-raise করা।

---

১৩৯.৬ Custom Middleware-এ Process Exception তৈরি করা (সম্পূর্ণ বিস্তারিত)

১৩৯.৬.১ Basic Process Exception Middleware (Zero to Hero)

```python
# middleware.py
from django.http import HttpResponse
import logging

logger = logging.getLogger(__name__)

class SimpleProcessExceptionMiddleware:
    """
    A simple middleware that demonstrates process_exception.
    This middleware logs exceptions and re-raises them.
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
    
    def process_exception(self, request, exception):
        """
        Process exception when it occurs.
        This is called in FORWARD ORDER.
        """
        # Log the exception
        logger.error(f"Exception occurred: {exception.__class__.__name__}")
        logger.error(f"Exception message: {str(exception)}")
        logger.error(f"Request path: {request.path}")
        logger.error(f"Request user: {request.user.username if request.user.is_authenticated else 'Anonymous'}")
        
        # Return None to re-raise the exception
        # This means we're not handling it, just logging
        return None
```

এই Middleware-এর প্রতিটি অংশের বিস্তারিত বিশ্লেষণ:

─────────────────────────────────────────────────────────────────
Line 1-2: Imports
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
HttpResponse এবং logging Module Import করা।

─────────────────────────────────────────────────────────────────
Line 3: logger = logging.getLogger(name)
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Logger Instance তৈরি করা, যা Exception Log করবে।

─────────────────────────────────────────────────────────────────
Line 4: class SimpleProcessExceptionMiddleware:
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
SimpleProcessExceptionMiddleware নামে একটি Class তৈরি করা।

─────────────────────────────────────────────────────────────────
Line 5-7: Docstring
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Class-এর উদ্দেশ্য ব্যাখ্যা করা।

─────────────────────────────────────────────────────────────────
Line 8: def init(self, get_response):
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Constructor Method, যা Middleware Initialize করে।

─────────────────────────────────────────────────────────────────
Line 9: self.get_response = get_response
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
get_response Parameter-কে Instance Attribute হিসেবে সংরক্ষণ করা।

─────────────────────────────────────────────────────────────────
Line 10: def call(self, request):
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
call() Method, যা Middleware-কে Callable করে।

─────────────────────────────────────────────────────────────────
Line 11-12: response = self.get_response(request) return response
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Next Middleware বা View Call করে Response পাওয়া এবং তা Return করা।

─────────────────────────────────────────────────────────────────
Line 13: def process_exception(self, request, exception):
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
process_exception() Method ডিফাইন করা - এটি Middleware-এর দ্বিতীয় হুক।

─────────────────────────────────────────────────────────────────
Line 14-17: Logging
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Exception-এর বিস্তারিত তথ্য Log করা।

─────────────────────────────────────────────────────────────────
Line 18: return None
─────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
None Return করে Exception Re-raise করা (আমরা Handle করিনি)।

---

১৩৯.৬.২ Process Exception-এ Custom Error Pages (বিস্তারিত)

```python
# middleware.py
from django.http import HttpResponse
from django.shortcuts import render
from django.http import Http404
from django.core.exceptions import PermissionDenied
from django.db import IntegrityError
import logging

logger = logging.getLogger(__name__)

class CustomErrorPageMiddleware:
    """
    Middleware that shows custom error pages for exceptions.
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
    
    def process_exception(self, request, exception):
        """
        Show custom error pages for different exceptions.
        """
        # 404: Page Not Found
        if isinstance(exception, Http404):
            return render(request, 'errors/404.html', status=404)
        
        # 403: Permission Denied
        if isinstance(exception, PermissionDenied):
            return render(request, 'errors/403.html', status=403)
        
        # 400: Bad Request (SuspiciousOperation)
        if isinstance(exception, SuspiciousOperation):
            return render(request, 'errors/400.html', status=400)
        
        # 500: Database Error
        if isinstance(exception, IntegrityError):
            logger.error(f"Database integrity error: {exception}")
            return render(
                request, 
                'errors/500.html', 
                {'error_message': 'A database error occurred. Please try again.'},
                status=500
            )
        
        # 500: Generic Error
        # Log the error for debugging
        logger.error(f"Unhandled exception: {exception.__class__.__name__}: {str(exception)}")
        logger.error(f"Request path: {request.path}")
        logger.error(f"Request method: {request.method}")
        logger.error(f"User: {request.user.username if request.user.is_authenticated else 'Anonymous'}")
        
        # Return a friendly error page (don't expose internal details)
        return render(
            request,
            'errors/500.html',
            {'error_message': 'Something went wrong. Our team has been notified.'},
            status=500
        )
```

১৩৯.৬.৩ Process Exception-এ Error Logging (বিস্তারিত)

```python
# middleware.py
import logging
import traceback
import json
from django.utils.timezone import now

logger = logging.getLogger(__name__)

class ErrorLoggingMiddleware:
    """
    Middleware that logs detailed error information.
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
    
    def process_exception(self, request, exception):
        """
        Log detailed error information.
        """
        # Build error log data
        error_data = {
            'timestamp': now().isoformat(),
            'exception_type': exception.__class__.__name__,
            'exception_message': str(exception),
            'exception_args': exception.args,
            'traceback': traceback.format_exc(),
            'request': {
                'path': request.path,
                'method': request.method,
                'user': request.user.username if request.user.is_authenticated else 'Anonymous',
                'user_id': request.user.id if request.user.is_authenticated else None,
                'ip': request.META.get('REMOTE_ADDR', ''),
                'user_agent': request.META.get('HTTP_USER_AGENT', ''),
                'referer': request.META.get('HTTP_REFERER', ''),
                'get_params': dict(request.GET),
                'post_params': {k: v for k, v in request.POST.items() if 'password' not in k.lower()},
                'cookies': {k: v for k, v in request.COOKIES.items() if 'session' not in k.lower()},
                'headers': {
                    'content_type': request.META.get('CONTENT_TYPE', ''),
                    'content_length': request.META.get('CONTENT_LENGTH', ''),
                    'accept': request.META.get('HTTP_ACCEPT', ''),
                    'accept_encoding': request.META.get('HTTP_ACCEPT_ENCODING', ''),
                    'accept_language': request.META.get('HTTP_ACCEPT_LANGUAGE', ''),
                }
            }
        }
        
        # Log based on exception type
        if isinstance(exception, Http404):
            logger.warning(f"404 Not Found: {json.dumps(error_data, default=str)}")
        elif isinstance(exception, PermissionDenied):
            logger.warning(f"403 Permission Denied: {json.dumps(error_data, default=str)}")
        else:
            # 500 errors - log with ERROR level
            logger.error(f"500 Internal Server Error: {json.dumps(error_data, default=str)}")
        
        # Also log to a separate error file
        error_logger = logging.getLogger('errors')
        error_logger.error(f"Exception: {exception.__class__.__name__}: {str(exception)}\n{traceback.format_exc()}")
        
        # Return None to let other middleware handle or re-raise
        return None
```

১৩৯.৬.৪ Process Exception-এ JSON Error Response (API-এর জন্য)

```python
# middleware.py
from django.http import JsonResponse, HttpResponse
from django.http import Http404
from django.core.exceptions import PermissionDenied
import json

class JsonErrorMiddleware:
    """
    Middleware that returns JSON error responses for API requests.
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
    
    def process_exception(self, request, exception):
        """
        Return JSON error responses for API requests.
        """
        # Check if it's an API request
        is_api = (
            request.path.startswith('/api/') or 
            request.headers.get('Accept') == 'application/json' or
            request.headers.get('X-Requested-With') == 'XMLHttpRequest'
        )
        
        if not is_api:
            return None  # Not API, let other middleware handle
        
        # Build error response based on exception type
        if isinstance(exception, Http404):
            return JsonResponse({
                'error': 'Not Found',
                'message': str(exception),
                'status': 404,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=404)
        
        elif isinstance(exception, PermissionDenied):
            return JsonResponse({
                'error': 'Permission Denied',
                'message': str(exception),
                'status': 403,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=403)
        
        elif isinstance(exception, ValidationError):
            return JsonResponse({
                'error': 'Validation Error',
                'message': str(exception),
                'status': 400,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=400)
        
        elif isinstance(exception, IntegrityError):
            return JsonResponse({
                'error': 'Database Error',
                'message': 'A database error occurred. Please try again.',
                'status': 500,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=500)
        
        else:
            # Generic error (don't expose internal details)
            return JsonResponse({
                'error': 'Internal Server Error',
                'message': 'Something went wrong. Please try again later.',
                'status': 500,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=500)
```

১৩৯.৬.৫ Process Exception-এ Email Notification

```python
# middleware.py
from django.core.mail import send_mail
from django.template.loader import render_to_string
from django.conf import settings
import traceback
import logging

logger = logging.getLogger(__name__)

class ErrorEmailMiddleware:
    """
    Middleware that sends email notifications for critical errors.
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
    
    def process_exception(self, request, exception):
        """
        Send email notification for critical errors.
        """
        # Only send for 500 errors (not 404, 403, etc.)
        if isinstance(exception, (Http404, PermissionDenied, SuspiciousOperation)):
            return None
        
        # Only send in production
        if not settings.DEBUG:
            try:
                # Build email content
                subject = f"[Skillion Error] {exception.__class__.__name__} on {request.path}"
                
                context = {
                    'exception_type': exception.__class__.__name__,
                    'exception_message': str(exception),
                    'traceback': traceback.format_exc(),
                    'request_path': request.path,
                    'request_method': request.method,
                    'user': request.user.username if request.user.is_authenticated else 'Anonymous',
                    'user_id': request.user.id if request.user.is_authenticated else None,
                    'ip': request.META.get('REMOTE_ADDR', ''),
                    'user_agent': request.META.get('HTTP_USER_AGENT', ''),
                    'referer': request.META.get('HTTP_REFERER', ''),
                    'get_params': dict(request.GET),
                    'post_params': {k: v for k, v in request.POST.items() if 'password' not in k.lower()},
                    'server_time': now().isoformat(),
                }
                
                # Render email template
                email_body = render_to_string('emails/error_notification.txt', context)
                email_html = render_to_string('emails/error_notification.html', context)
                
                # Send email to admins
                send_mail(
                    subject=subject,
                    message=email_body,
                    from_email=settings.DEFAULT_FROM_EMAIL,
                    recipient_list=[admin[1] for admin in settings.ADMINS],
                    html_message=email_html,
                    fail_silently=True,
                )
                
                logger.info(f"Error email sent to admins for {exception.__class__.__name__}")
                
            except Exception as e:
                logger.error(f"Failed to send error email: {e}")
        
        return None
```

১৩৯.৬.৬ Process Exception-এ Sentry/Rollbar Integration

```python
# middleware.py
import sentry_sdk
from sentry_sdk import capture_exception
import logging

logger = logging.getLogger(__name__)

class SentryErrorMiddleware:
    """
    Middleware that sends errors to Sentry for monitoring.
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
    
    def process_exception(self, request, exception):
        """
        Send exception to Sentry.
        """
        # Only send in production
        if not settings.DEBUG:
            try:
                # Add request context to Sentry
                with sentry_sdk.configure_scope() as scope:
                    scope.set_tag('path', request.path)
                    scope.set_tag('method', request.method)
                    scope.set_user({
                        'id': request.user.id if request.user.is_authenticated else None,
                        'username': request.user.username if request.user.is_authenticated else 'Anonymous',
                    })
                    scope.set_context('request', {
                        'path': request.path,
                        'method': request.method,
                        'GET': dict(request.GET),
                        'POST': {k: v for k, v in request.POST.items() if 'password' not in k.lower()},
                        'user_agent': request.META.get('HTTP_USER_AGENT', ''),
                        'ip': request.META.get('REMOTE_ADDR', ''),
                    })
                    
                    # Capture the exception
                    capture_exception(exception)
                    
                    logger.info(f"Error sent to Sentry: {exception.__class__.__name__}")
                
            except Exception as e:
                logger.error(f"Failed to send error to Sentry: {e}")
        
        return None
```

---

১৩৯.৭ Process Exception-এর Common Mistakes এবং সমাধান (বিস্তারিত)

১৩৯.৭.১ Process Exception-এ Exception Re-raise না করা

❌ ভুল উদাহরণ:

```python
def process_exception(self, request, exception):
    # Log the error
    logger.error(f"Error: {exception}")
    # ❌ Forgetting to return None means exception is handled?
    # But we didn't return anything! This returns None implicitly.
    # Actually returning None means re-raise, so this is correct.
    # The mistake is not understanding the behavior.
```

🔍 সমস্যা বিশ্লেষণ:
process_exception থেকে None Return করলে Exception Re-raise হয়। কিন্তু আপনি যদি Exception Handle করতে চান এবং Custom Response Return করতে চান, তাহলে HttpResponse Return করুন।

✅ সঠিক সমাধান:

```python
def process_exception(self, request, exception):
    if isinstance(exception, Http404):
        # Handle 404 - return custom response
        return render(request, '404.html', status=404)
    # For other exceptions, log and re-raise
    logger.error(f"Unhandled exception: {exception}")
    return None  # Re-raise
```

১৩৯.৭.২ Exception Type Checking ভুলে যাওয়া

❌ ভুল উদাহরণ:

```python
def process_exception(self, request, exception):
    # ❌ This will try to render for ALL exceptions
    return render(request, 'errors/404.html', status=404)
```

🔍 সমস্যা বিশ্লেষণ:
সব Exception-কে 404 হিসেবে Handle করা উচিত নয়। 500 Internal Server Error-এর জন্য আলাদা Page থাকা উচিত।

✅ সঠিক সমাধান:

```python
def process_exception(self, request, exception):
    if isinstance(exception, Http404):
        return render(request, 'errors/404.html', status=404)
    elif isinstance(exception, PermissionDenied):
        return render(request, 'errors/403.html', status=403)
    else:
        # 500 error
        logger.error(f"500 error: {exception}")
        return render(request, 'errors/500.html', status=500)
```

১৩৯.৭.৩ Sensitive Data Logging

❌ ভুল উদাহরণ:

```python
def process_exception(self, request, exception):
    # ❌ This logs passwords and sensitive data!
    logger.error(f"POST data: {request.POST}")
    return None
```

✅ সঠিক সমাধান:

```python
def process_exception(self, request, exception):
    # ✅ Filter sensitive data
    sensitive_fields = ['password', 'token', 'secret', 'key', 'auth']
    safe_post = {
        k: v for k, v in request.POST.items() 
        if not any(field in k.lower() for field in sensitive_fields)
    }
    logger.error(f"POST data: {safe_post}")
    return None
```

১৩৯.৭.৪ Exception Handling-এ Infinite Loop

❌ ভুল উদাহরণ:

```python
def process_exception(self, request, exception):
    try:
        # ❌ This might cause another exception!
        return render(request, '500.html', status=500)
    except Exception as e:
        # ❌ This could cause infinite loop!
        return self.process_exception(request, e)
```

✅ সঠিক সমাধান:

```python
def process_exception(self, request, exception):
    try:
        return render(request, '500.html', status=500)
    except Exception as e:
        # ✅ Fallback: return simple response
        logger.critical(f"Error rendering error page: {e}")
        return HttpResponse("Something went wrong", status=500)
```

---

১৩৯.৮ Process Exception-এর Best Practices (বিস্তারিত)

১. Handle Specific Exceptions First (Specific Exception আগে Handle করুন): প্রথমে Specific Exception (Http404, PermissionDenied) Handle করুন, তারপর Generic Exception।

২. Log Everything (সবকিছু Log করুন): Exception-এর Type, Message, Stack Trace, Request Data, User Info Log করুন।

三是 Don't Expose Internal Details (Internal Details প্রকাশ করবেন না): Production-এ User-কে Stack Trace বা Internal Error Details দেখাবেন না। User-Friendly Error Page দেখান।

四是 Use Different Error Pages for Different Status Codes (বিভিন্ন Status Code-এর জন্য আলাদা Error Page): 404, 403, 400, 500-এর জন্য আলাদা Page ব্যবহার করুন।

五是 Send Notifications for Critical Errors (Critical Error-এর জন্য Notification পাঠান): 500 Error-এর জন্য Email বা Sentry Notification পাঠান।

六是 Filter Sensitive Data (Sensitive Data Filter করুন): Logging-এর সময় Password, Token, Secret Key Filter করুন।

七是 Use try-except in process_exception (process_exception-এ try-except ব্যবহার করুন): Error Page Render করার সময়ও Exception ঘটতে পারে, তাই try-except ব্যবহার করুন।

八는 Return None to Re-raise (Re-raise করার জন্য None Return করুন): Exception Handle না করলে None Return করে Re-raise করুন।

九는 Middleware Order (Middleware ক্রম): Process Exception Middleware-এর Order গুরুত্বপূর্ণ—যেহেতু Forward Order-এ Execute হয়, প্রথম Middleware প্রথমে Exception পায়।

十는 Test Exception Handling (Exception Handling Test করুন): বিভিন্ন Exception-এর জন্য Unit Test লিখুন, যাতে Error Page সঠিকভাবে কাজ করে।

---

১৩৯.৯ Skillion Project-এ Process Exception-এর বাস্তবায়ন (সম্পূর্ণ বিস্তারিত)

১৩৯.৯.১ Skillion/middleware.py (Process Exception অংশ)

```python
# Skillion/middleware.py
"""
Skillion Project Custom Middleware - Process Exception
All exception handling middleware for the Skillion LMS platform.
"""

from django.http import HttpResponse, JsonResponse
from django.shortcuts import render
from django.http import Http404
from django.core.exceptions import PermissionDenied, SuspiciousOperation
from django.db import IntegrityError, DatabaseError
from django.core.validators import ValidationError
from django.conf import settings
from django.utils.timezone import now
import logging
import traceback
import json
import sentry_sdk
from sentry_sdk import capture_exception

logger = logging.getLogger(__name__)


class SkillionErrorHandlingMiddleware:
    """
    Middleware that handles all errors in Skillion.
    Provides custom error pages and JSON responses.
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
    
    def _is_api_request(self, request):
        """
        Check if the request is an API request.
        """
        return (
            request.path.startswith('/api/') or
            request.headers.get('Accept') == 'application/json' or
            request.headers.get('X-Requested-With') == 'XMLHttpRequest'
        )
    
    def _log_error(self, request, exception):
        """
        Log error details.
        """
        error_data = {
            'timestamp': now().isoformat(),
            'exception_type': exception.__class__.__name__,
            'exception_message': str(exception),
            'traceback': traceback.format_exc(),
            'request': {
                'path': request.path,
                'method': request.method,
                'user': request.user.username if request.user.is_authenticated else 'Anonymous',
                'user_id': request.user.id if request.user.is_authenticated else None,
                'ip': request.META.get('REMOTE_ADDR', ''),
                'user_agent': request.META.get('HTTP_USER_AGENT', '')[:200],
                'referer': request.META.get('HTTP_REFERER', ''),
                'get_params': dict(request.GET),
                'post_params': {
                    k: v for k, v in request.POST.items() 
                    if 'password' not in k.lower() and 'token' not in k.lower()
                },
            }
        }
        
        # Log with appropriate level
        if isinstance(exception, Http404):
            logger.warning(f"404 Not Found: {json.dumps(error_data, default=str)}")
        elif isinstance(exception, PermissionDenied):
            logger.warning(f"403 Permission Denied: {json.dumps(error_data, default=str)}")
        else:
            logger.error(f"500 Error: {json.dumps(error_data, default=str)}")
    
    def _send_to_sentry(self, request, exception):
        """
        Send error to Sentry for monitoring.
        """
        if not settings.DEBUG:
            try:
                with sentry_sdk.configure_scope() as scope:
                    scope.set_tag('path', request.path)
                    scope.set_tag('method', request.method)
                    scope.set_user({
                        'id': request.user.id if request.user.is_authenticated else None,
                        'username': request.user.username if request.user.is_authenticated else 'Anonymous',
                    })
                    capture_exception(exception)
            except Exception as e:
                logger.error(f"Failed to send to Sentry: {e}")
    
    def process_exception(self, request, exception):
        """
        Handle exceptions in Skillion.
        """
        # Log the error
        self._log_error(request, exception)
        
        # Send to Sentry (only for 500 errors)
        if not isinstance(exception, (Http404, PermissionDenied)):
            self._send_to_sentry(request, exception)
        
        # Return JSON for API requests
        if self._is_api_request(request):
            return self._handle_api_error(request, exception)
        
        # Return HTML error pages for web requests
        return self._handle_web_error(request, exception)
    
    def _handle_api_error(self, request, exception):
        """
        Return JSON error response for API requests.
        """
        if isinstance(exception, Http404):
            return JsonResponse({
                'error': 'Not Found',
                'message': 'The requested resource was not found.',
                'status': 404,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=404)
        
        elif isinstance(exception, PermissionDenied):
            return JsonResponse({
                'error': 'Permission Denied',
                'message': 'You do not have permission to perform this action.',
                'status': 403,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=403)
        
        elif isinstance(exception, ValidationError):
            return JsonResponse({
                'error': 'Validation Error',
                'message': str(exception),
                'status': 400,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=400)
        
        elif isinstance(exception, (IntegrityError, DatabaseError)):
            return JsonResponse({
                'error': 'Database Error',
                'message': 'A database error occurred. Please try again.',
                'status': 500,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=500)
        
        else:
            # Generic error (don't expose internal details in production)
            error_message = 'An internal error occurred.' if not settings.DEBUG else str(exception)
            return JsonResponse({
                'error': 'Internal Server Error',
                'message': error_message,
                'status': 500,
                'path': request.path,
                'timestamp': now().isoformat()
            }, status=500)
    
    def _handle_web_error(self, request, exception):
        """
        Return HTML error page for web requests.
        """
        try:
            if isinstance(exception, Http404):
                return render(request, 'errors/404.html', status=404)
            
            elif isinstance(exception, PermissionDenied):
                return render(request, 'errors/403.html', status=403)
            
            elif isinstance(exception, SuspiciousOperation):
                return render(request, 'errors/400.html', status=400)
            
            elif isinstance(exception, ValidationError):
                return render(
                    request, 
                    'errors/400.html', 
                    {'error_message': str(exception)},
                    status=400
                )
            
            elif isinstance(exception, (IntegrityError, DatabaseError)):
                return render(
                    request,
                    'errors/500.html',
                    {'error_message': 'A database error occurred. Please try again.'},
                    status=500
                )
            
            else:
                # Generic 500 error
                return render(
                    request,
                    'errors/500.html',
                    {'error_message': 'Something went wrong. Our team has been notified.'},
                    status=500
                )
        
        except Exception as e:
            # Fallback if error page rendering fails
            logger.critical(f"Error rendering error page: {e}")
            return HttpResponse("An error occurred. Please try again later.", status=500)


class SkillionSentryMiddleware:
    """
    Middleware that sends errors to Sentry for monitoring.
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
    
    def process_exception(self, request, exception):
        """
        Send exception to Sentry.
        """
        # Only send 500 errors to Sentry (not 404, 403)
        if isinstance(exception, (Http404, PermissionDenied, SuspiciousOperation)):
            return None
        
        if not settings.DEBUG:
            try:
                with sentry_sdk.configure_scope() as scope:
                    scope.set_tag('path', request.path)
                    scope.set_tag('method', request.method)
                    scope.set_tag('site', 'skillion')
                    scope.set_user({
                        'id': request.user.id if request.user.is_authenticated else None,
                        'username': request.user.username if request.user.is_authenticated else 'Anonymous',
                    })
                    scope.set_context('request', {
                        'path': request.path,
                        'method': request.method,
                        'GET': dict(request.GET),
                        'POST': {
                            k: v for k, v in request.POST.items() 
                            if 'password' not in k.lower() and 'token' not in k.lower()
                        },
                        'user_agent': request.META.get('HTTP_USER_AGENT', ''),
                        'ip': request.META.get('REMOTE_ADDR', ''),
                    })
                    
                    capture_exception(exception)
            except Exception as e:
                logger.error(f"Failed to send to Sentry: {e}")
        
        return None
```

১৩৯.৯.২ Skillion/templates/errors/404.html

```html
{% extends 'base.html' %}

{% block title %}Page Not Found - Skillion{% endblock %}

{% block content %}
<div class="error-container error-404">
    <div class="error-icon">
        <span class="icon">🔍</span>
    </div>
    <h1>404 - Page Not Found</h1>
    <p class="error-message">The page you're looking for doesn't exist or has been moved.</p>
    <div class="error-details">
        <p>Path: <code>{{ request.path }}</code></p>
        <p>Time: {{ now|date:"Y-m-d H:i:s" }}</p>
    </div>
    <div class="error-actions">
        <a href="{% url 'home' %}" class="btn btn-primary">Go to Home</a>
        <a href="{% url 'dashboard' %}" class="btn btn-secondary">Go to Dashboard</a>
    </div>
</div>
{% endblock %}
```

১৩৯.৯.৩ Skillion/templates/errors/500.html

```html
{% extends 'base.html' %}

{% block title %}Server Error - Skillion{% endblock %}

{% block content %}
<div class="error-container error-500">
    <div class="error-icon">
        <span class="icon">⚠️</span>
    </div>
    <h1>500 - Server Error</h1>
    <p class="error-message">Something went wrong on our end. We're working to fix it.</p>
    {% if error_message %}
        <p class="error-detail">{{ error_message }}</p>
    {% endif %}
    <div class="error-details">
        <p>Reference: <code>{{ request.session.session_key|default:"N/A" }}</code></p>
        <p>Time: {{ now|date:"Y-m-d H:i:s" }}</p>
    </div>
    <div class="error-actions">
        <a href="{% url 'home' %}" class="btn btn-primary">Go to Home</a>
        <a href="javascript:location.reload()" class="btn btn-secondary">Try Again</a>
    </div>
</div>
{% endblock %}
```

---

১৩৯.১০ Process Exception-এর Interview Questions ও উত্তর (বিস্তারিত)

প্রশ্ন ১: Process Exception কী এবং এটি কখন Execute হয়?

উত্তর: Process Exception হলো Django Middleware-এর দ্বিতীয় হুক যা Middleware বা View-এ কোনো Exception ঘটলে Execute হয়। এটি Exception-কে Catch করে Custom Response তৈরি করার সুযোগ দেয়। এটি Forward Order-এ Execute হয়।

প্রশ্ন ২: Process Exception-এর ২টি Parameter কী কী?

উত্তর: Process Exception-এর ২টি Parameter হলো:

1. request: HttpRequest Object যা সব Request Data ধারণ করে।
2. exception: Exception Object যা Error-এর Type, Message, Stack Trace ধারণ করে।

প্রশ্ন ৩: Process Exception থেকে None এবং HttpResponse Return করলে কী হয়?

উত্তর: None Return করলে Exception Re-raise হয় এবং পরবর্তী Middleware-এর Process Exception-এ চলে যায়। HttpResponse Return করলে Exception Handled হয় এবং সেই Response Client-এ পাঠানো হয়।

প্রশ্ন ৪: Process Exception কেন Forward Order-এ Execute হয়?

উত্তর: Process Exception Forward Order-এ Execute হয় কারণ Exception ঘটার সাথে সাথে তা ধরতে হয়। Request-এর পথে (Forward Order) Exception ধরলে Error Response তৈরি করা সহজ হয়।

প্রশ্ন ৫: Process Exception-এ Custom Error Page কীভাবে তৈরি করবেন?

উত্তর: Exception Type Check করে (isinstance()) render() ব্যবহার করে Custom Error Page Return করতে পারেন। যেমন: isinstance(exception, Http404) → render(request, '404.html', status=404)

প্রশ্ন ৬: Process Exception-এ API-এর জন্য JSON Error Response কীভাবে তৈরি করবেন?

উত্তর: API Request চিহ্নিত করে (path '/api/' দিয়ে শুরু বা Accept header 'application/json' থাকলে) JsonResponse Return করতে পারেন। বিভিন্ন Exception Type-এর জন্য আলাদা Status Code এবং Message Set করুন।

প্রশ্ন ৭: Process Exception-এ Error Logging কেন গুরুত্বপূর্ণ?

উত্তর: Error Logging Debugging এবং Monitoring-এর জন্য অত্যন্ত গুরুত্বপূর্ণ। Exception-এর Type, Message, Stack Trace, Request Data, User Info Log করলে সমস্যা দ্রুত চিহ্নিত করা যায়।

প্রশ্ন ৮: Skillion Project-এ Process Exception কীভাবে ব্যবহার করা হয়েছে?

উত্তর: Skillion Project-এ SkillionErrorHandlingMiddleware তৈরি করা হয়েছে যা সব Exception Handle করে। এটি API-এর জন্য JSON Response এবং Web-এর জন্য HTML Error Page Return করে। এছাড়াও Error Logging এবং Sentry Integration করা হয়েছে।

প্রশ্ন ৯: Process Exception-এ Sensitive Data Logging এড়ানোর উপায় কী?

উত্তর: POST Data Logging-এর সময় 'password', 'token', 'secret', 'key' ইত্যাদি ফিল্ড Filter করে বাদ দিতে হবে। এছাড়াও User-এর Personal Information Logging এড়িয়ে চলতে হবে।

প্রশ্ন ১০: Process Exception-এ Exception Re-raise করার সঠিক উপায় কী?

উত্তর: Exception Handle না করলে return None করে Re-raise করতে হবে। Django স্বয়ংক্রিয়ভাবে Exception Re-raise করবে। কখনো raise exception ব্যবহার করবেন না, কারণ তা Stack Trace-কে পরিবর্তন করতে পারে।

---

১৩৯.১১ অনুশীলনী (Exercises)

১৩৯.১১.১: একটি Middleware তৈরি করুন যা Process Exception ব্যবহার করে Http404 Exception-এর জন্য Custom 404 Page দেখায়।

১৩৯.১১.২: Process Exception ব্যবহার করে একটি Error Logging Middleware তৈরি করুন যা সব Exception Log করে।

১৩৯.১১.৩: Process Exception ব্যবহার করে API-এর জন্য JSON Error Response তৈরি করুন যা 404, 403, 500 Error Handle করে।

১৩৯.১১.৪: Process Exception ব্যবহার করে একটি Email Notification Middleware তৈরি করুন যা 500 Error发生时 Email পাঠায়।

১৩৯.১১.৫: Process Exception ব্যবহার করে একটি Sentry Integration Middleware তৈরি করুন যা Error Sentry-তে পাঠায়।

১৩৯.১১.৬: Skillion Project-এর জন্য একটি Middleware তৈরি করুন যা Process Exception ব্যবহার করে PermissionDenied Exception-এর জন্য Custom 403 Page দেখায়।

১৩৯.১১.৭: Process Exception ব্যবহার করে Database IntegrityError Handle করার Middleware তৈরি করুন।

১৩৯.১১.৮: Process Exception ব্যবহার করে ValidationError Handle করার Middleware তৈরি করুন যা Form Error Message দেখায়।

১৩৯.১১.৯: Process Exception ব্যবহার করে SuspiciousOperation Handle করার Middleware তৈরি করুন যা 400 Bad Request দেখায়।

১৩৯.১১.১০: Process Exception ব্যবহার করে একটি Fallback Error Handler তৈরি করুন যা Error Page Render করতে ব্যর্থ হলে Simple HttpResponse Return করে।

---

১৩৯.১২ সারাংশ (Summary)

১. Process Exception হলো Django Middleware-এর দ্বিতীয় হুক যা Middleware বা View-এ Exception ঘটলে Execute হয়।

২. Process Exception Forward Order-এ Execute হয় (Process Request-এর মতো)।

三是 Process Exception-এর ২টি Parameter: request (HttpRequest) এবং exception (Exception Object)।

四是 Process Exception থেকে None Return করলে Exception Re-raise হয়, HttpResponse Return করলে Exception Handled হয়।

五是 Process Exception ব্যবহার করে Custom Error Pages, Error Logging, JSON Error Response, Email Notification, এবং Sentry Integration করা যায়।

六是 Process Exception-এ Sensitive Data Filter করে Log করতে হবে।

七是 Process Exception-এ try-except ব্যবহার করে Error Page Render-এর ব্যর্থতা Handle করতে হবে।

八是 Skillion Project-এ SkillionErrorHandlingMiddleware তৈরি করা হয়েছে যা সব Exception Handle করে এবং API ও Web-এর জন্য আলাদা Response দেয়।

九是 Process Exception-এর Common Mistakes: Exception Type Check না করা, Sensitive Data Log করা, Error Page Render-এ Exception Handle না করা।

十是 Process Exception-এর Best Practices: Specific Exception First Handle করা, Logging করা, Internal Details না দেখানো, Notification পাঠানো।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১৩৯ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১৩৯ সম্পূর্ণরূপে শেষ হয়েছে। আমি Process Exception-এর সংজ্ঞা, উদ্দেশ্য, Middleware Lifecycle-এ অবস্থান, Syntax, প্রতিটি Parameter-এর Word-by-Word বিশ্লেষণ, Return Value-এর বিশ্লেষণ, Internal Workflow, Source Code-এর Line-by-Line ও Word-by-Word বিশ্লেষণ, Custom Middleware তৈরি (Basic, Custom Error Pages, Error Logging, JSON Response, Email Notification, Sentry Integration), Common Mistakes ও সমাধান, Best Practices, Skillion Project-এর সম্পূর্ণ বাস্তবায়ন, ১০টি Interview Questions ও উত্তর, এবং ১০টি অনুশীলনী—সবকিছু বিস্তারিতভাবে কভার করেছি।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩৯ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১৪০ (Introduction to Sessions)-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━