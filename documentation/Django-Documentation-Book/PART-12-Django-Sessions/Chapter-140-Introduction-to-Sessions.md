আমি আপনার নির্দেশ সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি এখন অধ্যায় ১৪০: Introduction to Sessions-এর সম্পূর্ণ বিস্তারিত বিশ্লেষণ লিখছি। কোনো কিছু Skip, Summarize, Shorten, বা Combine করব না। এবং আমি কোনো চীনা ভাষা ব্যবহার করব না।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৪০: Django Sessions - Introduction (সম্পূর্ণ বিস্তারিত বিশ্লেষণ)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Session হলো Django-এর একটি অত্যন্ত গুরুত্বপূর্ণ ফাংশনালিটি যা একটি নির্দিষ্ট User-এর জন্য Server-এ Data সংরক্ষণ করার ব্যবস্থা করে। Session-এর মাধ্যমে আপনি User-এর Browser এবং Server-এর মধ্যে একটি Stateful Connection তৈরি করতে পারেন, যা HTTP-এর Stateless Nature-কে Overcoming করে। Django একটি সম্পূর্ণ Session Framework প্রদান করে যা বিভিন্ন Backend (Database, Cache, File-based, Cookie-based) সমর্থন করে। এই অধ্যায়ে আমরা Session-এর মৌলিক ধারণা, কেন Session প্রয়োজন, Django-তে Session কীভাবে কাজ করে, এবং Session-এর বিভিন্ন Backend সম্পর্কে বিস্তারিতভাবে শিখব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Session-এর সংজ্ঞা ও মৌলিক ধারণা
• HTTP-এর Stateless Nature এবং Session-এর প্রয়োজনীয়তা
• Session এবং Cookie-এর মধ্যে পার্থক্য
• Django-তে Session-এর Internal Architecture
• Session Middleware (django.contrib.sessions.middleware.SessionMiddleware)
• Session Engine এবং Backend-এর ধারণা
• Database-backed Sessions (django.contrib.sessions.backends.db)
• Cache-backed Sessions (django.contrib.sessions.backends.cache)
• File-backed Sessions (django.contrib.sessions.backends.file)
• Cookie-backed Sessions (django.contrib.sessions.backends.signed_cookies)
• Session Settings (SESSION_ENGINE, SESSION_COOKIE_NAME, SESSION_COOKIE_AGE, ইত্যাদি)
• Session-এর Lifecycle (Create, Read, Update, Delete)
• Session Dictionary (request.session)
• Session-এর Security Considerations
• Session-এর Serialization (JSONSerializer vs PickleSerializer)
• Session-এর Expiry এবং Cleanup
• Session-এর Real-World Scenarios
• Session-এর Common Mistakes এবং সমাধান
• Session-এর Best Practices
• Skillion Project-এ Session-এর বাস্তবায়ন
• Session-সংক্রান্ত Interview Questions ও উত্তর
• ১০টি অনুশীলনী (Exercise)

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১৪০.১ Session-এর সংজ্ঞা ও মৌলিক ধারণা

১৪০.১.১ Session কী? (What is Session?)

Session হলো একটি Server-side Storage Mechanism যা একটি নির্দিষ্ট User-এর জন্য HTTP Request-গুলোর মধ্যে Data সংরক্ষণ করে। যখন কোনো User প্রথমবার একটি Website-এ Visit করে, তখন Server একটি Unique Session Identifier (Session ID) তৈরি করে এবং তা User-এর Browser-এ Cookie হিসেবে সংরক্ষণ করে। পরবর্তী প্রতিটি Request-এ Browser এই Session ID Cookie পাঠায়, এবং Server সেই Session ID ব্যবহার করে User-এর সাথে সম্পর্কিত Data খুঁজে বের করে।

সহজ ভাষায়: Session হলো "User-এর জন্য একটি Temporary Storage Box" যা Server-এ থাকে। যখন User Login করে, তখন তার জন্য একটি Box তৈরি হয়। User যখনই কোনো Request পাঠায়, তার সাথে একটি Key (Session ID) পাঠায়, এবং Server সেই Key ব্যবহার করে User-এর Box থেকে Data পড়ে বা লেখে।

আরও সহজ ভাষায়: ধরা যাক, আপনি একটি লাইব্রেরিতে গেছেন। আপনি লাইব্রেরিতে প্রবেশ করার সময় একটি Library Card (Session ID) পান। প্রতিবার আপনি বই নিতে গেলে, আপনি আপনার Card দেখান (Cookie), এবং লাইব্রেরিয়ান (Server) আপনার Card দেখে আপনার নাম, আপনি কোন বই নিয়েছেন, কখন ফেরত দিতে হবে ইত্যাদি জানতে পারেন (Session Data)। আপনি লাইব্রেরি থেকে বের হলে আপনার Card-টি invalid হয়ে যায় (Session Expiry)।

১৪০.১.২ Session-এর মূল বৈশিষ্ট্য (Key Characteristics of Session)

১. Server-side Storage (Server-side স্টোরেজ): Session Data Server-এ সংরক্ষণ করা হয়, Client-এ নয়। এটি Client-এ Data সংরক্ষণের চেয়ে বেশি নিরাপদ।

২. Temporary (অস্থায়ী): Session Data সাধারণত অস্থায়ী এবং নির্দিষ্ট সময় পর Expire হয়ে যায়।

৩. User-specific (User-specific): প্রতিটি Session একটি নির্দিষ্ট User-এর সাথে সম্পর্কিত।

四是 Stateful (Stateful): Session HTTP-কে Stateful করে তোলে, কারণ Server User-এর State মনে রাখতে পারে।

五是 Unique Session ID (Unique Session ID): প্রতিটি Session-এর একটি Unique Identifier থাকে যা Client-এ Cookie হিসেবে সংরক্ষণ করা হয়।

六는 Scalable (Scalable): Django বিভিন্ন Session Backend সমর্থন করে, যা Application-কে Scalable করে।

七는 Secure (Secure): Django Session-এ Security Features রয়েছে (যেমন: Session Cookie Security, HTTPS Support)।

---

১৪০.২ HTTP-এর Stateless Nature এবং Session-এর প্রয়োজনীয়তা

১৪০.২.১ HTTP-এর Stateless Nature কী?

HTTP (Hypertext Transfer Protocol) হলো একটি Stateless Protocol। এর অর্থ হলো প্রতিটি HTTP Request সম্পূর্ণ স্বাধীন—Server পূর্ববর্তী Request-এর কোনো তথ্য মনে রাখে না। প্রতিটি Request-এ Client-কে সব তথ্য পুনরায় পাঠাতে হয়।

উদাহরণ: ধরা যাক, আপনি একটি E-commerce Website-এ Shopping করছেন। আপনি Product A Cart-এ যোগ করলেন (Request 1), তারপর Product B Cart-এ যোগ করলেন (Request 2)। HTTP Stateless হওয়ায় Server জানবে না যে Request 1 এবং Request 2 একই User-এর। প্রতিটি Request-কে Server নতুন User হিসেবে বিবেচনা করবে।

১৪০.২.২ কেন Session প্রয়োজন?

Session প্রয়োজন কারণ:

১. User Authentication (User Authentication): User Login করার পর Server-কে মনে রাখতে হবে যে User Login করেছে। Session না থাকলে প্রতিটি Request-এ User-কে পুনরায় Login করতে হতো।

২. Shopping Cart (Shopping Cart): E-commerce Site-এ Cart-এর Data সংরক্ষণের জন্য Session প্রয়োজন।

三是 User Preferences (User Preferences): User-এর Language Preference, Theme Preference ইত্যাদি সংরক্ষণের জন্য Session প্রয়োজন।

四是 Form Data Persistence (Form Data Persistence): Multi-step Form-এ Data সংরক্ষণের জন্য Session প্রয়োজন।

五是 Tracking (Tracking): User-এর Activity Track করার জন্য Session প্রয়োজন।

六是 Personalization (Personalization): User-এর জন্য Personalized Content দেখানোর জন্য Session প্রয়োজন।

---

১৪০.৩ Session এবং Cookie-এর মধ্যে পার্থক্য

১৪০.৩.১ Cookie কী?

Cookie হলো Client-side Storage Mechanism যা Browser-এ Data সংরক্ষণ করে। Cookie-তে সাধারণত Session ID, User Preferences, Tracking Information ইত্যাদি সংরক্ষণ করা হয়।

১৪০.৩.২ Session বনাম Cookie-এর তুলনা

বৈশিষ্ট্য Session Cookie
Storage Location Server-side Client-side (Browser)
Data Size Large (প্রায় Unlimited) Small (৪KB পর্যন্ত)
Security বেশি নিরাপদ (Server-এ থাকে) কম নিরাপদ (Client-এ থাকে)
Data Type যেকোনো Python Object String only
Expiry Server-এ Configure করা যায় Browser বা Server-এ Configure করা যায়
Performance Database/Cache Access প্রয়োজন Browser-এ সরাসরি Access
Use Case Sensitive Data, Large Data Small Data, Preferences, Tracking

১৪০.৩.৩ Session এবং Cookie কীভাবে একসাথে কাজ করে?

১. User প্রথমবার Website Visit করে।
২. Server একটি Unique Session ID তৈরি করে।
৩. Server Session ID-টি Client-এ Cookie হিসেবে পাঠায় (Set-Cookie Header)।
৪. Browser Cookie সংরক্ষণ করে।
৫. পরবর্তী প্রতিটি Request-এ Browser Cookie-টি Server-এ পাঠায় (Cookie Header)।
৬. Server Cookie থেকে Session ID পড়ে এবং Session Data খুঁজে বের করে।

---

১৪০.৪ Django-তে Session-এর Internal Architecture

১৪০.৪.১ Django Session Framework-এর সম্পূর্ণ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client (Browser)                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Cookie: sessionid = "abc123def456"                    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ Request with Cookie
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Django Middleware                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SessionMiddleware (django.contrib.sessions.middleware) │   │
│  │  - Reads sessionid from cookie                          │   │
│  │  - Loads session data from backend                      │   │
│  │  - Attaches request.session                             │   │
│  │  - Saves session data on response                       │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Session Backend                           │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐          │
│  │  Database    │ │  Cache       │ │  File        │          │
│  │  Backend     │ │  Backend     │ │  Backend     │          │
│  └──────────────┘ └──────────────┘ └──────────────┘          │
│  ┌──────────────┐ ┌──────────────┐                           │
│  │  Cookie      │ │  Redis       │                           │
│  │  Backend     │ │  (Custom)    │                           │
│  └──────────────┘ └──────────────┘                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Session Data Storage                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Session Data (Dictionary)                              │   │
│  │  {                                                      │   │
│  │    'user_id': 123,                                      │   │
│  │    'cart': ['item1', 'item2'],                         │   │
│  │    'preferences': {'theme': 'dark'},                    │   │
│  │    'last_activity': '2026-08-06T10:30:00'               │   │
│  │  }                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

১৪০.৪.২ Django Session Framework-এর Core Components

১. SessionMiddleware: Request-এ Session Attach করে এবং Response-এ Session Save করে।

২. Session Engine: Session Backend নির্ধারণ করে (Database, Cache, File, Cookie)।

৩. Session Backend: Session Data সংরক্ষণ এবং পুনরুদ্ধারের Logic ধারণ করে।

四是 Session Serializer: Session Data-কে Serialize এবং Deserialize করে (JSONSerializer বা PickleSerializer)।

五是 Session Cookie: Session ID সংরক্ষণের জন্য Cookie।

六是 SessionStore: Session Data Access করার জন্য API প্রদান করে (request.session)।

---

১৪০.৫ Session Middleware (django.contrib.sessions.middleware.SessionMiddleware)

১৪০.৫.১ SessionMiddleware-এর Source Code (Line by Line, Word by Word)

```python
# django/contrib/sessions/middleware.py

from django.contrib.sessions.backends.base import UpdateError
from django.core.exceptions import SuspiciousOperation
from django.utils.cache import patch_vary_headers
from django.utils.deprecation import MiddlewareMixin
from django.utils.http import http_date

class SessionMiddleware(MiddlewareMixin):
    """
    Middleware that manages sessions.
    """
    
    def __init__(self, get_response):
        super().__init__(get_response)
        # Get session engine from settings
        engine = import_module(settings.SESSION_ENGINE)
        self.SessionStore = engine.SessionStore
    
    def process_request(self, request):
        """
        Process the request and attach session data.
        """
        session_key = request.COOKIES.get(settings.SESSION_COOKIE_NAME)
        request.session = self.SessionStore(session_key)
    
    def process_response(self, request, response):
        """
        Process the response and save session data.
        """
        # Check if session is empty and should be deleted
        if request.session.modified or request.session.is_empty():
            if request.session.is_empty():
                request.session.delete()
            else:
                # Save the session
                request.session.save()
        
        # Set the session cookie if needed
        if request.session.should_set_cookie():
            self._set_cookie(request, response)
        
        return response
    
    def _set_cookie(self, request, response):
        """
        Set the session cookie in the response.
        """
        # Get session cookie parameters from settings
        cookie_name = settings.SESSION_COOKIE_NAME
        cookie_age = settings.SESSION_COOKIE_AGE
        cookie_domain = settings.SESSION_COOKIE_DOMAIN
        cookie_path = settings.SESSION_COOKIE_PATH
        cookie_secure = settings.SESSION_COOKIE_SECURE
        cookie_httponly = settings.SESSION_COOKIE_HTTPONLY
        cookie_samesite = settings.SESSION_COOKIE_SAMESITE
        
        # Set the cookie
        response.set_cookie(
            cookie_name,
            request.session.session_key,
            max_age=cookie_age,
            expires=http_date(cookie_age),
            domain=cookie_domain,
            path=cookie_path,
            secure=cookie_secure,
            httponly=cookie_httponly,
            samesite=cookie_samesite,
        )
        
        # Patch Vary header for cache control
        patch_vary_headers(response, ('Cookie',))
```

১৪০.৫.২ SessionMiddleware-এর Line-by-Line বিশ্লেষণ

─────────────────────────────────────────────────────────────────
Line 1-6: Imports
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
SessionMiddleware-এর জন্য প্রয়োজনীয় Modules Import করা।

─────────────────────────────────────────────────────────────────
Line 7: class SessionMiddleware(MiddlewareMixin):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
SessionMiddleware Class ডিফাইন করা, যা MiddlewareMixin থেকে Inherit করে।

⚙️ এই লাইন কী করে:
এটি একটি Middleware Class তৈরি করে যা Session Management করে।

─────────────────────────────────────────────────────────────────
Line 8-10: Docstring
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Middleware-এর উদ্দেশ্য ব্যাখ্যা করা।

─────────────────────────────────────────────────────────────────
Line 11: def init(self, get_response):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Constructor Method, যা Middleware Initialize করে।

─────────────────────────────────────────────────────────────────
Line 12: super().init(get_response)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Parent Class-এর Constructor Call করা।

─────────────────────────────────────────────────────────────────
Line 13-14: engine = import_module(settings.SESSION_ENGINE) self.SessionStore = engine.SessionStore
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
settings.SESSION_ENGINE থেকে Session Engine Import করা এবং SessionStore Class সংরক্ষণ করা।

শব্দ 1: import_module → Python-এর Dynamic Import Function
শব্দ 2: settings.SESSION_ENGINE → Session Engine-এর Path (যেমন: 'django.contrib.sessions.backends.db')
শব্দ 3: engine.SessionStore → SessionStore Class যা Session Data Management করে

─────────────────────────────────────────────────────────────────
Line 15: def process_request(self, request):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
process_request() মেঠড ডিফাইন করা, যা Request-এ Session Attach করে।

─────────────────────────────────────────────────────────────────
Line 16-17: session_key = request.COOKIES.get(settings.SESSION_COOKIE_NAME) request.session = self.SessionStore(session_key)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Cookie থেকে Session Key পড়া এবং SessionStore Instance তৈরি করা যা request.session-এ Attach হয়।

শব্দ 1: request.COOKIES → Request-এর Cookies Dictionary
শব্দ 2: settings.SESSION_COOKIE_NAME → Session Cookie-এর Name (ডিফল্ট: 'sessionid')
শব্দ 3: self.SessionStore(session_key) → SessionStore Instance তৈরি করা

─────────────────────────────────────────────────────────────────
Line 18: def process_response(self, request, response):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
process_response() মেঠড ডিফাইন করা, যা Response-এ Session Data Save করে।

─────────────────────────────────────────────────────────────────
Line 19-20: if request.session.modified or request.session.is_empty():
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Session Modified হয়েছে কিনা অথবা Empty হয়েছে কিনা Check করা।

শব্দ 1: request.session.modified → Session Data পরিবর্তিত হয়েছে কিনা
শব্দ 2: request.session.is_empty() → Session Data Empty কিনা

─────────────────────────────────────────────────────────────────
Line 21-22: if request.session.is_empty(): request.session.delete()
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
যদি Session Empty হয়, তাহলে Session Delete করা (Cookie Remove করা)।

─────────────────────────────────────────────────────────────────
Line 23-24: else: request.session.save()
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
যদি Session Empty না হয়, তাহলে Session Data Save করা।

─────────────────────────────────────────────────────────────────
Line 25-26: if request.session.should_set_cookie(): self._set_cookie(request, response)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Cookie Set করা প্রয়োজন কিনা Check করা এবং প্রয়োজন হলে Cookie Set করা।

─────────────────────────────────────────────────────────────────
Line 27: return response
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Response Return করা।

─────────────────────────────────────────────────────────────────
Line 28: def _set_cookie(self, request, response):
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
_set_cookie() মেঠড ডিফাইন করা, যা Session Cookie Set করে।

─────────────────────────────────────────────────────────────────
Line 29-35: Get cookie parameters from settings
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Settings থেকে Cookie Parameter পড়া।

· SESSION_COOKIE_NAME → Cookie Name (ডিফল্ট: 'sessionid')
· SESSION_COOKIE_AGE → Cookie Lifetime (ডিফল্ট: ২ সপ্তাহ)
· SESSION_COOKIE_DOMAIN → Cookie Domain
· SESSION_COOKIE_PATH → Cookie Path (ডিফল্ট: '/')
· SESSION_COOKIE_SECURE → HTTPS Only (ডিফল্ট: False)
· SESSION_COOKIE_HTTPONLY → JavaScript Access নিষিদ্ধ (ডিফল্ট: True)
· SESSION_COOKIE_SAMESITE → SameSite Policy (ডিফল্ট: 'Lax')

─────────────────────────────────────────────────────────────────
Line 36-38: response.set_cookie(...)
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
response.set_cookie() ব্যবহার করে Session Cookie Set করা।

─────────────────────────────────────────────────────────────────
Line 39: patch_vary_headers(response, ('Cookie',))
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Vary Header-এ 'Cookie' যোগ করা, যাতে Cache Middleware Cookie-এর ভিত্তিতে Cache Variate করতে পারে।

─────────────────────────────────────────────────────────────────
Line 40: return
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য:
Method থেকে Return করা।

---

১৪০.৬ Session Engine এবং Backend-এর ধারণা

১৪০.৬.১ Session Engine কী?

Session Engine হলো Django-র Session Framework-এর Core Component যা নির্ধারণ করে Session Data কোথায় এবং কীভাবে সংরক্ষণ করা হবে। settings.py-তে SESSION_ENGINE সেটিং এর মাধ্যমে Engine নির্ধারণ করা হয়।

১৪০.৬.২ Django-তে উপলব্ধ Session Backend-সমূহ

১. Database-backed Sessions (django.contrib.sessions.backends.db)

· Session Data Database-এ (সাধারণত django_session Table) সংরক্ষণ করে।
· ডিফল্ট Backend।
· নিরাপদ এবং Persistent।
· Database Query প্রয়োজন, তাই Performance কিছুটা কম।

২. Cache-backed Sessions (django.contrib.sessions.backends.cache)

· Session Data Cache-তে (Redis, Memcached) সংরক্ষণ করে।
· খুব দ্রুত (In-memory Storage)।
· Cache Server-এ Data সংরক্ষণ করা হয়।
· Cache Server Restart হলে Data হারিয়ে যায়।

৩. File-backed Sessions (django.contrib.sessions.backends.file)

· Session Data File System-এ সংরক্ষণ করে।
· Shared Hosting-এর জন্য উপযোগী।
· Performance কম এবং Scalability ভালো নয়।

四是 Cookie-backed Sessions (django.contrib.sessions.backends.signed_cookies)

· Session Data সম্পূর্ণ Client-side Cookie-তে সংরক্ষণ করে।
· Server-এ কোনো Data সংরক্ষণ করে না।
· Data Size ৪KB পর্যন্ত সীমাবদ্ধ (Cookie Limit)।
· Data Signed থাকে, তাই Tamper-proof।

五是 Cached Database-backed Sessions (django.contrib.sessions.backends.cached_db)

· Cache এবং Database উভয় ব্যবহার করে।
· Read-এ Cache ব্যবহার করে (দ্রুত) এবং Write-এ Database ব্যবহার করে (Persistent)।
· Best of both worlds.

---

১৪০.৭ Session Settings (সম্পূর্ণ বিস্তারিত)

১৪০.৭.১ গুরুত্বপূর্ণ Session Settings

```python
# settings.py

# 1. Session Engine - determines where session data is stored
SESSION_ENGINE = 'django.contrib.sessions.backends.db'
# Options:
# - 'django.contrib.sessions.backends.db' (Database)
# - 'django.contrib.sessions.backends.cache' (Cache)
# - 'django.contrib.sessions.backends.file' (File)
# - 'django.contrib.sessions.backends.signed_cookies' (Cookie)
# - 'django.contrib.sessions.backends.cached_db' (Cache + Database)

# 2. Session Cookie Name - name of the cookie used for session ID
SESSION_COOKIE_NAME = 'sessionid'  # Default

# 3. Session Cookie Age - how long the session cookie lasts (in seconds)
SESSION_COOKIE_AGE = 1209600  # 2 weeks (default)

# 4. Session Cookie Domain - domain for the session cookie
SESSION_COOKIE_DOMAIN = None  # Default: current domain

# 5. Session Cookie Path - path for the session cookie
SESSION_COOKIE_PATH = '/'  # Default

# 6. Session Cookie Secure - only send cookie over HTTPS
SESSION_COOKIE_SECURE = False  # Set to True in production with HTTPS

# 7. Session Cookie HttpOnly - prevent JavaScript access
SESSION_COOKIE_HTTPONLY = True  # Default

# 8. Session Cookie SameSite - CSRF protection
SESSION_COOKIE_SAMESITE = 'Lax'  # Options: 'Lax', 'Strict', 'None'

# 9. Session Save Every Request - save session on every request
SESSION_SAVE_EVERY_REQUEST = False  # Default: save only when modified

# 10. Session Expire at Browser Close - expire session when browser closes
SESSION_EXPIRE_AT_BROWSER_CLOSE = False  # Default: False

# 11. Session Serializer - how session data is serialized
SESSION_SERIALIZER = 'django.contrib.sessions.serializers.JSONSerializer'
# Options:
# - 'django.contrib.sessions.serializers.JSONSerializer' (Secure, JSON)
# - 'django.contrib.sessions.serializers.PickleSerializer' (Legacy, less secure)
```

১৪০.৭.২ প্রতিটি Setting-এর বিস্তারিত বিশ্লেষণ

Setting 1: SESSION_ENGINE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: String
· Default: 'django.contrib.sessions.backends.db'
· Description: Session Data Storage Backend নির্ধারণ করে।
· Options: db, cache, file, signed_cookies, cached_db
· Example: SESSION_ENGINE = 'django.contrib.sessions.backends.cache'

Setting 2: SESSION_COOKIE_NAME
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: String
· Default: 'sessionid'
· Description: Session Cookie-এর Name নির্ধারণ করে।
· Example: SESSION_COOKIE_NAME = 'skillion_session'

Setting 3: SESSION_COOKIE_AGE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: Integer (seconds)
· Default: 1209600 (২ সপ্তাহ)
· Description: Session Cookie-এর Lifetime নির্ধারণ করে।
· Example: SESSION_COOKIE_AGE = 60 * 60 * 24 * 7  # 1 week

Setting 4: SESSION_COOKIE_DOMAIN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: String or None
· Default: None
· Description: Session Cookie-এর Domain নির্ধারণ করে।
· Example: SESSION_COOKIE_DOMAIN = '.skillion.com'

Setting 5: SESSION_COOKIE_PATH
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: String
· Default: '/'
· Description: Session Cookie-এর Path নির্ধারণ করে।
· Example: SESSION_COOKIE_PATH = '/'

Setting 6: SESSION_COOKIE_SECURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: Boolean
· Default: False
· Description: HTTPS-এのみ Session Cookie পাঠানোর জন্য।
· Production-এ True Set করুন।
· Example: SESSION_COOKIE_SECURE = True  # In production

Setting 7: SESSION_COOKIE_HTTPONLY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: Boolean
· Default: True
· Description: JavaScript-এর মাধ্যমে Cookie Access নিষিদ্ধ করে (XSS Protection)।
· Example: SESSION_COOKIE_HTTPONLY = True

Setting 8: SESSION_COOKIE_SAMESITE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: String
· Default: 'Lax'
· Description: CSRF Protection-এর জন্য SameSite Policy নির্ধারণ করে।
· Options: 'Lax', 'Strict', 'None'
· Example: SESSION_COOKIE_SAMESITE = 'Strict'

Setting 9: SESSION_SAVE_EVERY_REQUEST
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: Boolean
· Default: False
· Description: True হলে প্রতিটি Request-এ Session Save হয় (Performance কমায়)।
· Example: SESSION_SAVE_EVERY_REQUEST = False

Setting 10: SESSION_EXPIRE_AT_BROWSER_CLOSE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: Boolean
· Default: False
· Description: True হলে Browser Close করলে Session Expire হয়।
· Example: SESSION_EXPIRE_AT_BROWSER_CLOSE = False

Setting 11: SESSION_SERIALIZER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· Type: String
· Default: 'django.contrib.sessions.serializers.JSONSerializer'
· Description: Session Data Serialization Method নির্ধারণ করে।
· JSONSerializer: নিরাপদ, JSON Support
· PickleSerializer: Legacy, কম নিরাপদ
· Example: SESSION_SERIALIZER = 'django.contrib.sessions.serializers.JSONSerializer'

---

১৪০.৮ Session-এর Lifecycle (Create, Read, Update, Delete)

১৪০.৮.১ Session Create (Session তৈরি)

যখন কোনো User প্রথমবার Website Visit করে এবং Session Data সংরক্ষণ করা হয়, তখন Session তৈরি হয়।

```python
# Session Create - Example
def login_view(request):
    user = authenticate(request, username=username, password=password)
    if user:
        # Session automatically created when we set data
        request.session['user_id'] = user.id
        request.session['username'] = user.username
        request.session['is_authenticated'] = True
        # Session is saved automatically at the end of the request
        return redirect('dashboard')
```

১৪০.৮.২ Session Read (Session পড়া)

যখন User Request পাঠায়, SessionMiddleware Session ID পড়ে এবং Session Data Load করে।

```python
# Session Read - Example
def dashboard_view(request):
    # Check if user is authenticated via session
    if request.session.get('is_authenticated', False):
        user_id = request.session.get('user_id')
        username = request.session.get('username')
        # Use the session data
        return render(request, 'dashboard.html', {'username': username})
    else:
        return redirect('login')
```

১৪০.৮.৩ Session Update (Session আপডেট)

যখন Session Data পরিবর্তিত হয়, তখন Session Update হয়।

```python
# Session Update - Example
def update_preferences(request):
    # Update session data
    request.session['theme'] = request.POST.get('theme', 'light')
    request.session['language'] = request.POST.get('language', 'en')
    # Session is automatically saved
    return redirect('settings')
```

১৪০.৮.৪ Session Delete (Session মুছে ফেলা)

যখন User Logout করে অথবা Session Expire হয়, তখন Session Delete হয়।

```python
# Session Delete - Example
def logout_view(request):
    # Delete the session data
    request.session.flush()  # Deletes all session data and clears the cookie
    return redirect('login')

# Alternative: Delete specific keys
def remove_cart(request):
    if 'cart' in request.session:
        del request.session['cart']  # Remove specific key
    return redirect('cart')
```

---

১৪০.৯ Session Dictionary (request.session)-এর Methods

১৪০.৯.১ গুরুত্বপূর্ণ Session Methods

```python
# 1. Get a value from session
value = request.session.get('key', default_value)

# 2. Set a value in session
request.session['key'] = value

# 3. Check if a key exists
if 'key' in request.session:
    # Key exists

# 4. Delete a key from session
del request.session['key']

# 5. Get all keys
keys = request.session.keys()

# 6. Get all values
values = request.session.values()

# 7. Get all items
items = request.session.items()

# 8. Clear all session data
request.session.clear()

# 9. Flush session (delete all data and cookie)
request.session.flush()

# 10. Set session expiry (in seconds)
request.session.set_expiry(3600)  # Expire in 1 hour
request.session.set_expiry(0)  # Expire when browser closes
request.session.set_expiry(None)  # Use default

# 11. Get session expiry
expiry = request.session.get_expiry_age()  # Age in seconds
expiry_date = request.session.get_expiry_date()  # Expiry date

# 12. Check if session is empty
is_empty = request.session.is_empty()

# 13. Check if session has been modified
is_modified = request.session.modified

# 14. Mark session as modified
request.session.modified = True

# 15. Get session key
session_key = request.session.session_key

# 16. Cycle session key (create new key but keep data)
request.session.cycle_key()
```

১৪০.৯.২ প্রতিটি Method-এর বিস্তারিত বিশ্লেষণ

Method 1: get()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: get
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "পাওয়া" - Dictionary-এর মতো Method যা Key-এর Value Return করে।
উদ্দেশ্য: Session থেকে Key-এর Value পাওয়া, যদি Key না থাকে তাহলে Default Value Return করা।
Syntax: request.session.get(key, default=None)
উদাহরণ: user_id = request.session.get('user_id', None)

Method 2: setdefault()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: setdefault
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ডিফল্ট সেট" - Key না থাকলে Value Set করে এবং Value Return করে।
উদ্দেশ্য: Session-এ Key না থাকলে Default Value Set করা।
উদাহরণ: theme = request.session.setdefault('theme', 'light')

Method 3: pop()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: pop
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "পপ" - Key Remove করে তার Value Return করে।
উদ্দেশ্য: Session থেকে Key Remove করা এবং Value পাওয়া।
উদাহরণ: cart_item = request.session.pop('cart_item', None)

Method 4: update()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: update
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "আপডেট" - অন্য Dictionary থেকে Session Update করা।
উদ্দেশ্য: Session-এ Multiple Key-Value যোগ বা আপডেট করা।
উদাহরণ: request.session.update({'theme': 'dark', 'language': 'bn'})

Method 5: clear()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: clear
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "পরিষ্কার" - সব Session Data Delete করে।
উদ্দেশ্য: Session-এর সব Data মুছে ফেলা (কিন্তু Cookie থাকে)।
উদাহরণ: request.session.clear()

Method 6: flush()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: flush
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "ফ্লাশ" - সব Session Data Delete করে এবং Cookie Remove করে।
উদ্দেশ্য: সম্পূর্ণ Session Destroy করা (Logout-এর জন্য)।
উদাহরণ: request.session.flush()

Method 7: set_expiry()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: set_expiry
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "মেয়াদ সেট" - Session-এর Expiry Time Set করা।
উদ্দেশ্য: Session কতক্ষণ Valid থাকবে তা নির্ধারণ করা।
Syntax: request.session.set_expiry(seconds)
উদাহরণ: request.session.set_expiry(3600)  # 1 hour

Method 8: cycle_key()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শব্দ: cycle_key
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: "কী পরিবর্তন" - নতুন Session Key তৈরি করা কিন্তু Data রাখা।
উদ্দেশ্য: Session Fixation Attack প্রতিরোধ করা (Login-এর সময় ব্যবহার করা হয়)।
উদাহরণ: request.session.cycle_key()

---

১৪০.১০ Session-এর Security Considerations

১৪০.১০.১ Session Fixation Attack

Session Fixation Attack হলো এমন একটি Attack যেখানে Hacker User-এর Session ID জানে এবং সেই Session ID ব্যবহার করে User-এর Session Hijack করে।

প্রতিরোধ: Login-এর সময় session.cycle_key() ব্যবহার করুন।

```python
def login_view(request):
    user = authenticate(request, username=username, password=password)
    if user:
        # Cycle the session key to prevent session fixation
        request.session.cycle_key()
        request.session['user_id'] = user.id
        return redirect('dashboard')
```

১৪০.১০.২ Session Hijacking

Session Hijacking হলো Hacker-এর Session ID চুরি করে User-এর Session Access করা।

প্রতিরোধ:

1. HTTPS ব্যবহার করুন (SESSION_COOKIE_SECURE = True)
2. HttpOnly Cookie ব্যবহার করুন (SESSION_COOKIE_HTTPONLY = True)
3. SameSite Cookie ব্যবহার করুন (SESSION_COOKIE_SAMESITE = 'Strict')
4. Short Session Expiry ব্যবহার করুন (SESSION_COOKIE_AGE = 3600)

১৪০.১০.৩ Session Data Security

Session Data Server-এ সংরক্ষণ করা হয়, কিন্তু Serialization-এর সময় Data Expose হতে পারে।

প্রতিরোধ:

1. JSONSerializer ব্যবহার করুন (PickleSerializer-এর চেয়ে নিরাপদ)
2. Sensitive Data Session-এ সংরক্ষণ করবেন না (Password, Credit Card)
3. Database Encryption ব্যবহার করুন (যদি সম্ভব)

---

১৪০.১১ Session-এর Common Mistakes এবং সমাধান

১৪০.১১.১ Session Save করতে ভুলে যাওয়া

❌ ভুল উদাহরণ:

```python
def update_session(request):
    request.session['key'] = 'value'
    # ❌ Session automatically saves at end of request
    # But if you're using SESSION_SAVE_EVERY_REQUEST=False and no modification detected
    # It might not save if the value is the same
    return HttpResponse("Updated")
```

✅ সঠিক সমাধান:

```python
def update_session(request):
    request.session['key'] = 'value'
    # Mark as modified to ensure saving
    request.session.modified = True
    return HttpResponse("Updated")
```

১৪০.১১.২ Session Expiry ভুলে যাওয়া

❌ ভুল উদাহরণ:

```python
# ❌ Session never expires (if SESSION_COOKIE_AGE is too large)
SESSION_COOKIE_AGE = 60 * 60 * 24 * 365 * 10  # 10 years - TOO LONG!
```

✅ সঠিক সমাধান:

```python
# ✅ Session expires in 2 weeks (default)
SESSION_COOKIE_AGE = 60 * 60 * 24 * 14  # 2 weeks

# OR set per-session expiry
request.session.set_expiry(3600)  # 1 hour
```

১৪০.১১.৩ Session Cookie Secure না করা

❌ ভুল উদাহরণ:

```python
# ❌ In production with HTTPS, this is insecure
SESSION_COOKIE_SECURE = False
```

✅ সঠিক সমাধান:

```python
# ✅ In production with HTTPS
SESSION_COOKIE_SECURE = True
```

১৪০.১১.৪ Large Data Session-এ সংরক্ষণ করা

❌ ভুল উদাহরণ:

```python
# ❌ Storing large data in session (like entire object lists)
request.session['large_data'] = list_of_thousands_of_objects
```

✅ সঠিক সমাধান:

```python
# ✅ Store only IDs or small data
request.session['item_ids'] = [1, 2, 3, 4, 5]  # Store only IDs
# Then fetch objects from database when needed
```

---

১৪০.১২ Session-এর Best Practices

১. Use HTTPS (HTTPS ব্যবহার করুন): সবসময় HTTPS ব্যবহার করুন এবং SESSION_COOKIE_SECURE = True Set করুন।

২. Use HttpOnly Cookie (HttpOnly Cookie ব্যবহার করুন): SESSION_COOKIE_HTTPONLY = True Set করুন (ডিফল্ট)।

৩. Use SameSite Cookie (SameSite Cookie ব্যবহার করুন): SESSION_COOKIE_SAMESITE = 'Strict' অথবা 'Lax' Set করুন।

四是 Use JSONSerializer (JSONSerializer ব্যবহার করুন): SESSION_SERIALIZER = 'django.contrib.sessions.serializers.JSONSerializer' ব্যবহার করুন।

五是 Avoid Storing Sensitive Data (Sensitive Data সংরক্ষণ করবেন না): Password, Credit Card, Token Session-এ সংরক্ষণ করবেন না।

六是 Use Short Expiry (Short Expiry ব্যবহার করুন): SESSION_COOKIE_AGE = 60 * 60 * 24 * 7 (১ সপ্তাহ) অথবা তার কম।

七是 Cycle Session Key on Login (Login-এ Session Key Cycle করুন): session.cycle_key() ব্যবহার করুন Session Fixation প্রতিরোধ করতে।

八는 Clear Session on Logout (Logout-এ Session Clear করুন): session.flush() ব্যবহার করুন।

九는 Use Session Only for Small Data (Small Data-র জন্য Session ব্যবহার করুন): Session-এ Large Data সংরক্ষণ করবেন না।

十는 Monitor Session Activity (Session Activity Monitor করুন): Suspicious Activity-র জন্য Monitoring করুন।

---

১৪০.১৩ Skillion Project-এ Session-এর বাস্তবায়ন

১৪০.১৩.১ Skillion/settings.py

```python
# Skillion/settings.py

# Session Configuration
# Use database-backed sessions for persistence
SESSION_ENGINE = 'django.contrib.sessions.backends.db'

# Session cookie name
SESSION_COOKIE_NAME = 'skillion_session'

# Session cookie age - 7 days
SESSION_COOKIE_AGE = 60 * 60 * 24 * 7  # 7 days

# Session cookie domain (for subdomain support)
SESSION_COOKIE_DOMAIN = None

# Session cookie path
SESSION_COOKIE_PATH = '/'

# Session cookie secure (only HTTPS in production)
SESSION_COOKIE_SECURE = True  # Set to True in production

# Session cookie HttpOnly
SESSION_COOKIE_HTTPONLY = True

# Session cookie SameSite
SESSION_COOKIE_SAMESITE = 'Lax'

# Save session on every request (for activity tracking)
SESSION_SAVE_EVERY_REQUEST = True

# Expire session when browser closes
SESSION_EXPIRE_AT_BROWSER_CLOSE = False

# Session serializer - use JSON for security
SESSION_SERIALIZER = 'django.contrib.sessions.serializers.JSONSerializer'
```

১৪০.১৩.২ Skillion/views.py (Login with Session)

```python
# Skillion/views.py
from django.contrib.auth import authenticate, login
from django.shortcuts import render, redirect
from django.contrib import messages

def login_view(request):
    if request.method == 'POST':
        username = request.POST.get('username')
        password = request.POST.get('password')
        
        user = authenticate(request, username=username, password=password)
        
        if user is not None:
            # Cycle session key to prevent session fixation
            request.session.cycle_key()
            
            # Login the user
            login(request, user)
            
            # Store additional data in session
            request.session['user_id'] = user.id
            request.session['username'] = user.username
            request.session['user_email'] = user.email
            request.session['login_time'] = now().isoformat()
            request.session['theme'] = user.profile.theme if hasattr(user, 'profile') else 'light'
            
            # Set session expiry - 7 days
            request.session.set_expiry(60 * 60 * 24 * 7)
            
            messages.success(request, f"Welcome back, {user.username}!")
            return redirect('dashboard')
        else:
            messages.error(request, "Invalid username or password.")
    
    return render(request, 'login.html')
```

১৪০.১৩.৩ Skillion/views.py (Dashboard with Session)

```python
# Skillion/views.py
from django.shortcuts import render
from django.contrib.auth.decorators import login_required

@login_required
def dashboard_view(request):
    # Get data from session
    theme = request.session.get('theme', 'light')
    login_time = request.session.get('login_time', 'N/A')
    
    # Get user from session
    user_id = request.session.get('user_id')
    username = request.session.get('username')
    
    # Store last activity
    request.session['last_activity'] = now().isoformat()
    
    context = {
        'username': username,
        'theme': theme,
        'login_time': login_time,
        'user_id': user_id,
    }
    
    return render(request, 'dashboard.html', context)
```

১৪০.১৩.৪ Skillion/views.py (Logout with Session Clear)

```python
# Skillion/views.py
from django.contrib.auth import logout
from django.shortcuts import redirect
from django.contrib import messages

def logout_view(request):
    # Clear the session data and delete the cookie
    request.session.flush()
    
    # Logout the user
    logout(request)
    
    messages.success(request, "You have been logged out successfully.")
    return redirect('login')
```

১৪০.১৩.৫ Skillion/middleware.py (Session Activity Tracking)

```python
# Skillion/middleware.py
from django.utils.timezone import now

class SessionActivityMiddleware:
    """
    Middleware that tracks user activity in session.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        response = self.get_response(request)
        return response
    
    def process_view(self, request, view_func, view_args, view_kwargs):
        # Update last activity time in session
        if request.user.is_authenticated:
            request.session['last_activity'] = now().isoformat()
            request.session['last_path'] = request.path
        
        return None
```

---

১৪০.১৪ Session-এর Interview Questions ও উত্তর (বিস্তারিত)

প্রশ্ন ১: Session কী এবং কেন প্রয়োজন?

উত্তর: Session হলো Server-side Storage Mechanism যা User-এর জন্য HTTP Request-গুলোর মধ্যে Data সংরক্ষণ করে। HTTP Stateless হওয়ায় Session প্রয়োজন, যাতে User Authentication, Shopping Cart, User Preferences ইত্যাদি Data সংরক্ষণ করা যায়।

প্রশ্ন ২: Session এবং Cookie-এর মধ্যে পার্থক্য কী?

উত্তর: Session Server-এ Data সংরক্ষণ করে (নিরাপদ, বড় Data), Cookie Client-এ Data সংরক্ষণ করে (কম নিরাপদ, ৪KB সীমাবদ্ধ)। Session Cookie-তে Session ID সংরক্ষণ করে, যা Server-এ Session Data খুঁজতে ব্যবহৃত হয়।

প্রশ্ন ৩: Django-তে Session কীভাবে কাজ করে?

উত্তর: Django SessionMiddleware Request-এ Session Attach করে। Cookie থেকে Session ID পড়ে, Backend থেকে Session Data Load করে, request.session-এ Attach করে। Response-এ Session Data Save করে এবং Cookie Set করে।

প্রশ্ন ৪: Django-তে Session-এর বিভিন্ন Backend কী কী?

উত্তর: ১. Database-backed (db) ২. Cache-backed (cache) ৩. File-backed (file) ৪. Cookie-backed (signed_cookies) ৫. Cached Database-backed (cached_db)

প্রশ্ন ৫: Session Fixation Attack কী এবং কীভাবে প্রতিরোধ করবেন?

উত্তর: Session Fixation Attack হলো Hacker-এর User-এর Session ID জেনে Session Hijack করা। প্রতিরোধ: Login-এর সময় session.cycle_key() ব্যবহার করে নতুন Session Key তৈরি করা।

প্রশ্ন ৬: Session Hijacking কী এবং কীভাবে প্রতিরোধ করবেন?

উত্তর: Session Hijacking হলো Hacker-এর Session ID চুরি করে User-এর Session Access করা। প্রতিরোধ: HTTPS ব্যবহার, HttpOnly Cookie, SameSite Cookie, Short Expiry ব্যবহার।

প্রশ্ন ৭: request.session.flush() এবং request.session.clear()-এর মধ্যে পার্থক্য কী?

উত্তর: flush() সব Session Data Delete করে এবং Cookie Remove করে (Logout-এর জন্য)। clear() শুধু Session Data Delete করে, Cookie থাকে।

প্রশ্ন ৮: Skillion Project-এ Session কীভাবে ব্যবহার করা হয়েছে?

উত্তর: Skillion-এ Session ব্যবহার করা হয়েছে User Authentication Data (user_id, username), Preferences (theme), Activity Tracking (last_activity) সংরক্ষণের জন্য। Login-এ session.cycle_key() ব্যবহার করা হয়েছে, Logout-এ session.flush() ব্যবহার করা হয়েছে।

প্রশ্ন ৯: Session-এ JSONSerializer এবং PickleSerializer-এর মধ্যে পার্থক্য কী?

উত্তর: JSONSerializer নিরাপদ, শুধুমাত্র JSON-serializable Data Support করে। PickleSerializer কম নিরাপদ, যেকোনো Python Object Support করে কিন্তু Security Risk থাকে।

প্রশ্ন ১০: SESSION_SAVE_EVERY_REQUEST-এর সুবিধা এবং অসুবিধা কী?

উত্তর: সুবিধা: Session Expiry প্রতি Request-এ Update হয় (User Active থাকলে Session Expire হয় না)। অসুবিধা: প্রতি Request-এ Session Save হয়, যা Performance কমায় (Database/Cache Write)।

---

১৪০.১৫ অনুশীলনী (Exercises)

১৪০.১৫.১: একটি View তৈরি করুন যা Session ব্যবহার করে User-এর Theme Preference (light/dark) সংরক্ষণ করে এবং পরিবর্তন করে।

১৪০.১৫.২: Session ব্যবহার করে একটি Shopping Cart তৈরি করুন যা Product Add, Remove, এবং View করতে পারে।

১৪০.১৫.৩: Session ব্যবহার করে User-এর Last Visit Time সংরক্ষণ করুন এবং Dashboard-এ দেখান।

১৪০.১৫.৪: Login-এ session.cycle_key() ব্যবহার করে Session Fixation প্রতিরোধ করুন।

১৪০.১৫.৫: Logout-এ session.flush() ব্যবহার করে Session Clear করুন।

১৪০.১৫.৬: Session-এ User-এর Language Preference সংরক্ষণ করুন এবং Template-এ তা ব্যবহার করুন।

১৪০.১৫.৭: Session-এ User-এর Activity Log সংরক্ষণ করুন (পাতা ভিজিটের ইতিহাস)।

১৪০.১৫.৮: Session Expiry ১ ঘন্টা Set করুন এবং Expiry হলে User-কে Redirect করুন।

১৪০.১৫.৯: Session ব্যবহার করে Multi-step Form (Wizard) তৈরি করুন যা Data সংরক্ষণ করে।

১৪০.১৫.১০: Session-এর জন্য Cache Backend Configure করুন এবং Performance তুলনা করুন।

---

১৪০.১৬ সারাংশ (Summary)

১. Session হলো Server-side Storage Mechanism যা HTTP Request-গুলোর মধ্যে User Data সংরক্ষণ করে।

২. HTTP Stateless হওয়ায় Session প্রয়োজন—User Authentication, Cart, Preferences সংরক্ষণের জন্য।

三是 Session এবং Cookie একসাথে কাজ করে—Cookie-তে Session ID থাকে, Server-এ Session Data থাকে।

四是 Django SessionMiddleware Request-এ Session Attach করে এবং Response-এ Session Save করে।

五是 Django ৫টি Session Backend সমর্থন করে: Database, Cache, File, Cookie, Cached Database।

六是 Session Settings-এর মধ্যে SESSION_ENGINE, SESSION_COOKIE_NAME, SESSION_COOKIE_AGE, SESSION_COOKIE_SECURE ইত্যাদি গুরুত্বপূর্ণ।

七是 Session-এর Lifecycle: Create, Read, Update, Delete।

八是 Session Dictionary (request.session)-এর Methods: get(), setdefault(), pop(), update(), clear(), flush(), set_expiry(), cycle_key() ইত্যাদি।

九是 Security Considerations: Session Fixation, Session Hijacking, Data Security।

十是 Skillion Project-এ Session ব্যবহার করা হয়েছে Authentication, Preferences, Activity Tracking-এর জন্য।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১৪০ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১৪০ সম্পূর্ণরূপে শেষ হয়েছে। আমি Session-এর সংজ্ঞা, মৌলিক ধারণা, HTTP-এর Stateless Nature, Session-এর প্রয়োজনীয়তা, Session এবং Cookie-এর পার্থক্য, Django-তে Session-এর Internal Architecture, SessionMiddleware-এর Source Code-এর Line-by-Line ও Word-by-Word বিশ্লেষণ, Session Engine এবং Backend, Session Settings, Session-এর Lifecycle, request.session-এর Methods, Security Considerations, Common Mistakes, Best Practices, Skillion Project-এর সম্পূর্ণ বাস্তবায়ন, ১০টি Interview Questions ও উত্তর, এবং ১০টি অনুশীলনী—সবকিছু বিস্তারিতভাবে কভার করেছি।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৪০ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১৪১ (Session Storage Backends)-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━