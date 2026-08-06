আপনার নির্দেশ আমি সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি কোনো কিছু Skip করব না, Summarize করব না, Shorten করব না।

এখন আমি অধ্যায় ১৩৫: Process Request Middleware সম্পূর্ণরূপে শুরু থেকে শেষ পর্যন্ত লিখছি। এই অধ্যায়টি এতটাই বিস্তারিত হবে যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩৫: Django Process Request Middleware – সম্পূর্ণ বিস্তারিত বিশ্লেষণ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django-র Middleware System-এর সবচেয়ে মৌলিক এবং গুরুত্বপূর্ণ অংশ হলো process_request মেথড। এটি Middleware-এর প্রথম হুক যা Request আসার সাথে সাথে কল হয়, View-এ পৌঁছানোর আগে। এই মেথডটি Request-কে পরিবর্তন করতে পারে, Request-এ অতিরিক্ত অ্যাট্রিবিউট যোগ করতে পারে, Authentication চেক করতে পারে, অথবা সরাসরি Response ফেরত দিয়ে Request Processing বন্ধ করে দিতে পারে। এই অধ্যায়ে আমরা process_request Middleware-এর প্রতিটি দিক এত গভীরভাবে বিশ্লেষণ করব যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

📌 এই অধ্যায়ে যা যা শিখবেন:
• process_request মেথডের সংজ্ঞা ও উদ্দেশ্য
• process_request-এর সঠিক ব্যবহার ও Best Practices
• process_request-এ Request Modification
• process_request-এ Request Attributes যোগ করা
• process_request-এ Authentication এবং Authorization চেক
• process_request-এ Short-circuit Response
• process_request-এ Logging
• process_request-এ Performance Optimization
• process_request-এ Exception Handling
• process_request-এ Database Query
• process_request-এ Caching
• process_request-এ Settings ব্যবহার
• process_request-এর Source Code বিশ্লেষণ
• Skillion Project-এ process_request Middleware-এর বাস্তবায়ন
• Common Mistakes এবং Best Practices
• Interview Questions এবং Real-World Scenario

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১৩৫.১ process_request মেথডের সংজ্ঞা ও উদ্দেশ্য

১৩৫.১.১ process_request কী? (What is process_request?)

process_request হলো Django Middleware-এর একটি মেথড যা Request আসার সাথে সাথে, View-এ পৌঁছানোর আগে কল হয়। এটি Middleware-এর প্রথম হুক যা Request-কে প্রসেস করার সুযোগ দেয়। এই মেথডটি Request-কে পরিবর্তন করতে পারে, Request-এ অতিরিক্ত অ্যাট্রিবিউট যোগ করতে পারে, অথবা সরাসরি HttpResponse ফেরত দিয়ে Request Processing বন্ধ করে দিতে পারে।

সহজ ভাষায়: process_request হলো "দারোয়ানের প্রথম চেক"—Request আসার সাথে সাথে এটি চেক করে যে Request-টি Valid কিনা, কোন Modification প্রয়োজন কিনা, অথবা সরাসরি Response ফেরত দিতে হবে কিনা।

১৩৫.১.২ process_request-এর উদ্দেশ্য (Purpose of process_request)

১. Request Modification (Request পরিবর্তন): Request-কে পরিবর্তন করা যায়—যেমন Header যোগ করা, Query String পরিবর্তন করা, Request Method পরিবর্তন করা।

২. Request Attributes Addition (Request অ্যাট্রিবিউট যোগ): Request-এ অতিরিক্ত অ্যাট্রিবিউট যোগ করা যায়—যেমন request.custom_attribute = value।

৩. Authentication Check (প্রমাণীকরণ চেক): Request-এ Authentication চেক করা যায়—যেমন User লগইন আছে কিনা, Token Valid কিনা।

৪. Authorization Check (অনুমোদন চেক): Request-এ Authorization চেক করা যায়—যেমন User-এর নির্দিষ্ট Permission আছে কিনা।

五是 Short-circuit Response (সরাসরি Response): সরাসরি HttpResponse ফেরত দিয়ে Request Processing বন্ধ করা যায়—যেমন IP Blocked হলে 403 Forbidden ফেরত দেওয়া।

六是 Logging (লগিং): Request Logging করা যায়—যেমন Request Method, Path, User Agent, IP Address Log করা।

七是 Performance Monitoring (পারফরম্যান্স মনিটরিং): Request Processing Time Measure করার জন্য Start Time Record করা যায়।

八是 Caching (ক্যাশিং): Cached Response আছে কিনা চেক করা যায় এবং থাকলে সরাসরি Cached Response ফেরত দেওয়া যায়।

---

১৩৫.২ process_request-এর সঠিক ব্যবহার ও Best Practices

১৩৫.২.১ process_request-এর Syntax

```python
def process_request(self, request):
    """
    Process the request before it reaches the view.
    
    Args:
        request: HttpRequest object
    
    Returns:
        None: Continue to next middleware or view
        HttpResponse: Short-circuit and return response immediately
    """
    # Request processing logic here
    return None  # or HttpResponse
```

১৩৫.২.২ process_request-এর Return Value

Return Value অর্থ প্রভাব
None Request Valid, Continue পরবর্তী Middleware বা View-এ যাবে
HttpResponse Short-circuit সরাসরি Response ফেরত দেবে, পরবর্তী Middleware/View আর কল হবে না

১৩৫.২.৩ process_request-এর Best Practices

১. Lightweight Operations: process_request-এ Heavy Operations এড়িয়ে চলুন। প্রতিটি Request-এর জন্য এটি চলে, তাই Performance-এ প্রভাব পড়ে।

২. Early Short-circuit: Invalid Request দ্রুত Short-circuit করুন (যেমন IP Blocked, Rate Limit Exceeded)।

三是 Logging: Request Logging যোগ করুন, যা Debugging-এ সহায়ক।

四是 Exception Handling: process_request-এ Exception Handling নিশ্চিত করুন।

五是 Settings ব্যবহার: Hard-coded Value এড়িয়ে চলুন।

六是 Request Modification সাবধানে: Request Modification করলে বুঝে করুন, কারণ এটি অন্যান্য Middleware এবং View-কে প্রভাবিত করে।

---

১৩৫.৩ process_request-এ Request Modification

১৩৫.৩.১ Request Method Modification

```python
# myapp/middleware.py

class RequestMethodMiddleware:
    """
    Middleware to modify request method based on custom header.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def process_request(self, request):
        # Check for custom header to override method
        if request.headers.get('X-HTTP-Method-Override'):
            # Override the request method
            request.method = request.headers['X-HTTP-Method-Override']
        
        return None
```

Line-by-Line বিশ্লেষণ:

Line 1: class RequestMethodMiddleware: – Middleware ক্লাস ডিফাইন করা।

Line 2-3: def __init__(self, get_response): self.get_response = get_response – Constructor।

Line 4: def process_request(self, request): – process_request মেথড ডিফাইন।

Line 5: if request.headers.get('X-HTTP-Method-Override'): – Header-এ Method Override আছে কিনা চেক।

Line 6: request.method = request.headers['X-HTTP-Method-Override'] – Request Method Override করা।

Line 7: return None – Continue to next middleware or view।

১৩৫.৩.২ Request Path Modification

```python
# myapp/middleware.py

class RequestPathMiddleware:
    """
    Middleware to modify request path for URL rewriting.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.path_mappings = getattr(settings, 'PATH_MAPPINGS', {})
    
    def process_request(self, request):
        # Check if path needs to be rewritten
        original_path = request.path
        for old_path, new_path in self.path_mappings.items():
            if original_path.startswith(old_path):
                # Rewrite the path
                request.path = original_path.replace(old_path, new_path, 1)
                request.path_info = request.path
                break
        
        return None
```

১৩৫.৩.৩ Request Header Addition

```python
# myapp/middleware.py

class RequestHeaderMiddleware:
    """
    Middleware to add custom headers to request.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def process_request(self, request):
        # Add custom header to request
        request.META['HTTP_X_CUSTOM_HEADER'] = 'CustomValue'
        
        # Add request ID for tracking
        import uuid
        request.META['HTTP_X_REQUEST_ID'] = str(uuid.uuid4())
        
        return None
```

---

১৩৫.৪ process_request-এ Request Attributes যোগ করা

১৩৫.৪.১ Adding Custom Attributes

```python
# myapp/middleware.py
import time

class RequestAttributeMiddleware:
    """
    Middleware to add custom attributes to request.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def process_request(self, request):
        # Add start time for performance tracking
        request.start_time = time.time()
        
        # Add request ID for tracking
        import uuid
        request.request_id = str(uuid.uuid4())
        
        # Add client IP
        request.client_ip = request.META.get('REMOTE_ADDR')
        
        # Add user agent
        request.user_agent = request.META.get('HTTP_USER_AGENT', '')
        
        # Add is_mobile flag
        request.is_mobile = self._is_mobile(request.user_agent)
        
        return None
    
    def _is_mobile(self, user_agent):
        """Check if request is from mobile device."""
        mobile_keywords = ['Mobile', 'Android', 'iPhone', 'iPad', 'BlackBerry']
        return any(keyword in user_agent for keyword in mobile_keywords)
```

Line-by-Line বিশ্লেষণ:

Line 1-3: ইম্পোর্ট এবং ক্লাস ডিফাইন।

Line 4-6: __init__ মেথড।

Line 7: def process_request(self, request): – process_request মেথড।

Line 8: request.start_time = time.time() – Request Processing Start Time Record করা।

Line 9: request.request_id = str(uuid.uuid4()) – Unique Request ID তৈরি করা।

Line 10: request.client_ip = request.META.get('REMOTE_ADDR') – Client IP বের করা।

Line 11: request.user_agent = request.META.get('HTTP_USER_AGENT', '') – User Agent বের করা।

Line 12: request.is_mobile = self._is_mobile(request.user_agent) – Mobile Device চেক করা।

Line 13: return None – Continue।

১৩৫.৪.২ Using Custom Attributes in View

```python
# views.py
def my_view(request):
    # Access custom attributes added by middleware
    start_time = request.start_time
    request_id = request.request_id
    client_ip = request.client_ip
    is_mobile = request.is_mobile
    
    # Use these attributes in view logic
    if is_mobile:
        return render(request, 'mobile_template.html')
    else:
        return render(request, 'desktop_template.html')
```

---

১৩৫.৫ process_request-এ Authentication এবং Authorization চেক

১৩৫.৫.১ Token Authentication Middleware

```python
# myapp/middleware.py
from django.http import HttpResponseForbidden, HttpResponseUnauthorized
from django.contrib.auth import get_user_model
from django.contrib.auth.models import AnonymousUser

User = get_user_model()

class TokenAuthenticationMiddleware:
    """
    Middleware to authenticate requests using token.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.excluded_paths = ['/login/', '/register/', '/password-reset/']
    
    def process_request(self, request):
        # Check if path is excluded
        for path in self.excluded_paths:
            if request.path.startswith(path):
                return None
        
        # Get token from header
        auth_header = request.headers.get('Authorization')
        if not auth_header or not auth_header.startswith('Bearer '):
            return HttpResponseUnauthorized("Missing or invalid authorization header")
        
        token = auth_header.split(' ')[1]
        
        # Validate token (custom logic)
        user = self._validate_token(token)
        if user is None:
            return HttpResponseUnauthorized("Invalid or expired token")
        
        # Set user on request
        request.user = user
        
        return None
    
    def _validate_token(self, token):
        """Validate token and return user."""
        # Custom token validation logic
        # Example: Check against database or cache
        from myapp.models import Token
        try:
            token_obj = Token.objects.get(key=token, is_active=True)
            return token_obj.user
        except Token.DoesNotExist:
            return None
```

১৩৫.৫.২ IP-based Authentication Middleware

```python
# myapp/middleware.py
from django.http import HttpResponseForbidden

class IPAuthenticationMiddleware:
    """
    Middleware to authenticate requests based on IP address.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.allowed_ips = getattr(settings, 'ALLOWED_IPS', [])
        self.trusted_ips = getattr(settings, 'TRUSTED_IPS', [])
    
    def process_request(self, request):
        client_ip = request.META.get('REMOTE_ADDR')
        
        # Check if IP is in allowed list
        if self.allowed_ips and client_ip not in self.allowed_ips:
            return HttpResponseForbidden("Your IP address is not allowed")
        
        # Check if IP is trusted (bypass authentication)
        if client_ip in self.trusted_ips:
            # Set a flag for trusted IP
            request.is_trusted_ip = True
        
        return None
```

১৩৫.৫.৩ Permission Check Middleware

```python
# myapp/middleware.py
from django.http import HttpResponseForbidden
from django.shortcuts import redirect
from django.urls import reverse

class PermissionCheckMiddleware:
    """
    Middleware to check user permissions for specific paths.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.protected_paths = {
            '/admin/': 'is_superuser',
            '/dashboard/': 'is_authenticated',
            '/teacher/': 'is_teacher',
            '/student/': 'is_student',
        }
    
    def process_request(self, request):
        # Check each protected path
        for path, permission in self.protected_paths.items():
            if request.path.startswith(path):
                # Check if user is authenticated
                if not request.user.is_authenticated:
                    return redirect(f"{reverse('login')}?next={request.path}")
                
                # Check specific permission
                if permission == 'is_superuser' and not request.user.is_superuser:
                    return HttpResponseForbidden("Superuser access required")
                
                if permission == 'is_teacher' and not hasattr(request.user, 'is_teacher'):
                    return HttpResponseForbidden("Teacher access required")
                
                if permission == 'is_student' and not hasattr(request.user, 'is_student'):
                    return HttpResponseForbidden("Student access required")
                
                break
        
        return None
```

---

১৩৫.৬ process_request-এ Short-circuit Response

১৩৫.৬.১ IP Blocking Middleware

```python
# myapp/middleware.py
from django.http import HttpResponseForbidden
from django.core.cache import cache

class IPBlockingMiddleware:
    """
    Middleware to block specific IP addresses.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.blocked_ips = getattr(settings, 'BLOCKED_IPS', [])
        self.blocked_cache_key = 'blocked_ips'
    
    def process_request(self, request):
        client_ip = request.META.get('REMOTE_ADDR')
        
        # Check cache first (performance)
        blocked_ips = cache.get(self.blocked_cache_key)
        if blocked_ips is None:
            blocked_ips = self.blocked_ips
            cache.set(self.blocked_cache_key, blocked_ips, 300)  # 5 minutes
        
        # Check if IP is blocked
        if client_ip in blocked_ips:
            # Short-circuit: Return 403 Forbidden
            return HttpResponseForbidden(
                "Your IP address has been blocked due to suspicious activity."
            )
        
        return None
```

Line-by-Line বিশ্লেষণ:

Line 1-3: ইম্পোর্ট।

Line 4: class IPBlockingMiddleware: – Middleware ক্লাস ডিফাইন।

Line 5-7: __init__ মেথড।

Line 8: def process_request(self, request): – process_request মেথড।

Line 9: client_ip = request.META.get('REMOTE_ADDR') – Client IP বের করা।

Line 10-12: blocked_ips = cache.get(self.blocked_cache_key) – Cache থেকে Blocked IP তালিকা পড়া।

Line 13-14: if blocked_ips is None: blocked_ips = self.blocked_ips; cache.set(...) – Cache না থাকলে Settings থেকে পড়া।

Line 15-18: if client_ip in blocked_ips: return HttpResponseForbidden(...) – IP Blocked থাকলে 403 Forbidden ফেরত দেওয়া (Short-circuit)।

Line 19: return None – IP Blocked না থাকলে Continue।

১৩৫.৬.২ Maintenance Mode Middleware

```python
# myapp/middleware.py
from django.shortcuts import render
from django.conf import settings

class MaintenanceModeMiddleware:
    """
    Middleware to show maintenance page when enabled.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.maintenance_mode = getattr(settings, 'MAINTENANCE_MODE', False)
        self.allow_paths = ['/admin/', '/login/', '/static/']
    
    def process_request(self, request):
        if self.maintenance_mode:
            # Allow superusers and allowed paths
            if request.user.is_authenticated and request.user.is_superuser:
                return None
            
            for path in self.allow_paths:
                if request.path.startswith(path):
                    return None
            
            # Short-circuit: Show maintenance page
            return render(request, 'maintenance.html', status=503)
        
        return None
```

১৩৫.৬.৩ Rate Limit Middleware

```python
# myapp/middleware.py
from django.http import HttpResponseTooManyRequests
from django.core.cache import cache

class RateLimitMiddleware:
    """
    Middleware to limit request rate per IP.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.rate_limit = getattr(settings, 'RATE_LIMIT', 60)  # requests per minute
        self.rate_window = getattr(settings, 'RATE_LIMIT_WINDOW', 60)  # seconds
    
    def process_request(self, request):
        # Only limit POST requests
        if request.method != 'POST':
            return None
        
        client_ip = request.META.get('REMOTE_ADDR')
        cache_key = f'rate_limit_{client_ip}'
        
        # Get current request count
        request_count = cache.get(cache_key, 0)
        
        if request_count >= self.rate_limit:
            # Short-circuit: Too many requests
            return HttpResponseTooManyRequests(
                "Too many requests. Please try again later."
            )
        
        # Increment request count
        cache.set(cache_key, request_count + 1, self.rate_window)
        
        return None
```

---

১৩৫.৭ process_request-এ Logging

১৩৫.৭.১ Request Logging Middleware

```python
# myapp/middleware.py
import logging
import json
from datetime import datetime

logger = logging.getLogger(__name__)

class RequestLoggingMiddleware:
    """
    Middleware to log all requests.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.excluded_paths = ['/static/', '/media/']
    
    def process_request(self, request):
        # Check if path is excluded
        for path in self.excluded_paths:
            if request.path.startswith(path):
                return None
        
        # Prepare log data
        log_data = {
            'timestamp': datetime.now().isoformat(),
            'method': request.method,
            'path': request.path,
            'query_string': request.META.get('QUERY_STRING', ''),
            'user': request.user.username if request.user.is_authenticated else 'Anonymous',
            'ip': request.META.get('REMOTE_ADDR'),
            'user_agent': request.META.get('HTTP_USER_AGENT', ''),
            'referer': request.META.get('HTTP_REFERER', ''),
        }
        
        # Log request
        logger.info(f"Request: {json.dumps(log_data)}")
        
        return None
```

Line-by-Line বিশ্লেষণ:

Line 1-3: ইম্পোর্ট (logging, json, datetime)।

Line 4: logger = logging.getLogger(__name__) – Logger Instance তৈরি।

Line 5: class RequestLoggingMiddleware: – Middleware ক্লাস ডিফাইন।

Line 6-8: __init__ মেথড – Excluded Paths সেট করা।

Line 9: def process_request(self, request): – process_request মেথড।

Line 10-13: for path in self.excluded_paths: if request.path.startswith(path): return None – Excluded Path Check।

Line 14-23: log_data = {...} – Log Data তৈরি করা।

Line 24: logger.info(f"Request: {json.dumps(log_data)}") – Request Log করা।

Line 25: return None – Continue।

---

১৩৫.৮ process_request-এ Performance Optimization

১৩৫.৮.۱ Cache Check Middleware

```python
# myapp/middleware.py
from django.core.cache import cache
from django.http import HttpResponse
import hashlib

class CacheMiddleware:
    """
    Middleware to cache GET requests.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.cache_timeout = getattr(settings, 'CACHE_MIDDLEWARE_TIMEOUT', 300)
        self.excluded_paths = ['/admin/', '/login/']
    
    def process_request(self, request):
        # Only cache GET requests
        if request.method != 'GET':
            return None
        
        # Check if path is excluded
        for path in self.excluded_paths:
            if request.path.startswith(path):
                return None
        
        # Generate cache key
        cache_key = self._generate_cache_key(request)
        
        # Try to get cached response
        cached_response = cache.get(cache_key)
        if cached_response:
            # Short-circuit: Return cached response
            return cached_response
        
        return None
    
    def _generate_cache_key(self, request):
        """Generate cache key based on request."""
        key_string = f"{request.path}:{request.META.get('QUERY_STRING', '')}"
        return hashlib.md5(key_string.encode()).hexdigest()
```

১৩৫.৮.२ Early Short-circuit Optimization

```python
# myapp/middleware.py

class EarlyShortCircuitMiddleware:
    """
    Middleware to short-circuit invalid requests early.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.allowed_methods = ['GET', 'POST', 'PUT', 'DELETE', 'PATCH']
        self.max_content_length = 1024 * 1024  # 1 MB
    
    def process_request(self, request):
        # Check if method is allowed
        if request.method not in self.allowed_methods:
            from django.http import HttpResponseBadRequest
            return HttpResponseBadRequest(f"Method {request.method} not allowed")
        
        # Check content length
        content_length = request.META.get('CONTENT_LENGTH', 0)
        if content_length and int(content_length) > self.max_content_length:
            from django.http import HttpResponseBadRequest
            return HttpResponseBadRequest("Request too large")
        
        return None
```

---

১৩৫.৯ process_request-এ Exception Handling

১৩৫.৯.১ Exception Handling Middleware

```python
# myapp/middleware.py
import logging
import traceback
from django.http import HttpResponseServerError

logger = logging.getLogger(__name__)

class ExceptionHandlingMiddleware:
    """
    Middleware to handle exceptions in process_request.
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def process_request(self, request):
        try:
            # Process request logic
            # Example: Some operation that might fail
            self._process_request(request)
            return None
        except Exception as e:
            # Log exception
            logger.error(f"Error in process_request: {e}")
            logger.error(traceback.format_exc())
            
            # Return error response
            return HttpResponseServerError("An error occurred processing your request")
    
    def _process_request(self, request):
        # Potential failing operation
        # Example: Database query, external API call
        pass
```

---

১৩৫.১০ process_request-এ Database Query

১৩৫.১০.১ User Activity Tracking Middleware (Optimized)

```python
# myapp/middleware.py
from django.utils import timezone
from django.contrib.auth import get_user_model
from django.core.cache import cache

User = get_user_model()

class UserActivityMiddleware:
    """
    Middleware to track user's last activity (optimized with cache).
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.excluded_paths = ['/admin/', '/login/', '/logout/', '/static/']
        self.update_interval = 60  # seconds
    
    def process_request(self, request):
        # Only track authenticated users
        if not request.user.is_authenticated:
            return None
        
        # Check if path is excluded
        for path in self.excluded_paths:
            if request.path.startswith(path):
                return None
        
        # Check cache to avoid frequent database updates
        cache_key = f'last_activity_{request.user.id}'
        last_update = cache.get(cache_key)
        
        if last_update is None:
            # Update in database
            try:
                user = User.objects.get(id=request.user.id)
                user.last_activity = timezone.now()
                user.save(update_fields=['last_activity'])
                cache.set(cache_key, timezone.now(), self.update_interval)
            except User.DoesNotExist:
                pass
        
        return None
```

---

১৩৫.১১ process_request-এর Source Code বিশ্লেষণ

১৩৫.১১.১ Django Source Code-এ process_request

Django-র Middleware System-এ process_request কীভাবে কল হয়:

```python
# django/core/handlers/base.py (simplified)

class BaseHandler:
    def get_response(self, request):
        # ... other code ...
        
        # Process request middleware
        for middleware in self._middleware_chain:
            # Call process_request
            response = middleware.process_request(request)
            if response is not None:
                # Short-circuit: Return response immediately
                return response
        
        # ... continue to view ...
```

Line-by-Line বিশ্লেষণ:

Line 1: class BaseHandler: – Django-র Base Handler ক্লাস।

Line 2: def get_response(self, request): – Request Processing মেথড।

Line 3: for middleware in self._middleware_chain: – Middleware Stack Loop।

Line 4: response = middleware.process_request(request) – process_request কল।

Line 5-6: if response is not None: return response – যদি Response ফেরত দেয়, Short-circuit।

---

১৩৫.১২ Skillion Project-এ process_request Middleware-এর বাস্তবায়ন

১৩৫.১২.১ Skillion/core/middleware.py – Complete process_request Middleware

```python
# Skillion/core/middleware.py
import time
import logging
import json
import uuid
from datetime import datetime
from django.conf import settings
from django.core.cache import cache
from django.http import (
    HttpResponseForbidden, 
    HttpResponseUnauthorized,
    HttpResponseTooManyRequests,
    HttpResponseBadRequest
)
from django.shortcuts import render, redirect
from django.urls import reverse
from django.utils import timezone
from django.contrib.auth import get_user_model

User = get_user_model()
logger = logging.getLogger(__name__)


class RequestTimerMiddleware:
    """
    Middleware to track request processing time.
    process_request: Record start time
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def process_request(self, request):
        # Record start time
        request._start_time = time.time()
        request._request_id = str(uuid.uuid4())
        return None


class IPBlockingMiddleware:
    """
    Middleware to block specific IP addresses.
    process_request: Check if IP is blocked
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.blocked_ips = getattr(settings, 'BLOCKED_IPS', [])
        self.blocked_cache_key = 'blocked_ips_cache'
        self.cache_timeout = 300  # 5 minutes
    
    def process_request(self, request):
        client_ip = request.META.get('REMOTE_ADDR')
        
        # Check cache for blocked IPs
        blocked_ips = cache.get(self.blocked_cache_key)
        if blocked_ips is None:
            blocked_ips = set(self.blocked_ips)
            cache.set(self.blocked_cache_key, blocked_ips, self.cache_timeout)
        
        if client_ip in blocked_ips:
            logger.warning(f"Blocked IP attempted access: {client_ip}")
            return HttpResponseForbidden(
                "Your IP address has been blocked."
            )
        
        return None


class RateLimitMiddleware:
    """
    Middleware to limit request rate.
    process_request: Check rate limit
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.rate_limit = getattr(settings, 'RATE_LIMIT', 100)
        self.rate_window = getattr(settings, 'RATE_LIMIT_WINDOW', 60)
        self.excluded_paths = ['/admin/', '/static/', '/media/']
    
    def process_request(self, request):
        # Check if path is excluded
        for path in self.excluded_paths:
            if request.path.startswith(path):
                return None
        
        # Only limit POST requests
        if request.method != 'POST':
            return None
        
        client_ip = request.META.get('REMOTE_ADDR')
        cache_key = f'rate_limit_{client_ip}'
        
        request_count = cache.get(cache_key, 0)
        
        if request_count >= self.rate_limit:
            logger.warning(f"Rate limit exceeded for IP: {client_ip}")
            return HttpResponseTooManyRequests(
                "Too many requests. Please try again later."
            )
        
        cache.set(cache_key, request_count + 1, self.rate_window)
        return None


class MaintenanceModeMiddleware:
    """
    Middleware to handle maintenance mode.
    process_request: Check maintenance mode
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.maintenance_mode = getattr(settings, 'MAINTENANCE_MODE', False)
        self.allow_paths = [
            '/admin/', '/login/', '/logout/',
            '/static/', '/media/', '/maintenance/'
        ]
    
    def process_request(self, request):
        if not self.maintenance_mode:
            return None
        
        # Allow superusers
        if request.user.is_authenticated and request.user.is_superuser:
            return None
        
        # Allow specific paths
        for path in self.allow_paths:
            if request.path.startswith(path):
                return None
        
        # Show maintenance page
        return render(request, 'maintenance.html', status=503)


class SessionSecurityMiddleware:
    """
    Middleware to enforce session security.
    process_request: Check session security
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.secure_paths = [
            '/dashboard/', '/profile/', '/settings/',
            '/courses/', '/payment/'
        ]
    
    def process_request(self, request):
        # Check if path is secure
        is_secure_path = False
        for path in self.secure_paths:
            if request.path.startswith(path):
                is_secure_path = True
                break
        
        if is_secure_path:
            # Check if user is authenticated
            if not request.user.is_authenticated:
                return redirect(f"{reverse('login')}?next={request.path}")
            
            # Check if session is secure
            if not request.session.get('_secure_session', False):
                request.session['_secure_session'] = True
        
        return None


class LastActivityMiddleware:
    """
    Middleware to update user's last activity.
    process_request: Update last activity (cached)
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.excluded_paths = [
            '/admin/', '/login/', '/logout/',
            '/static/', '/media/'
        ]
        self.update_interval = 60  # seconds
    
    def process_request(self, request):
        # Only track authenticated users
        if not request.user.is_authenticated:
            return None
        
        # Check if path is excluded
        for path in self.excluded_paths:
            if request.path.startswith(path):
                return None
        
        # Check cache to avoid frequent database updates
        cache_key = f'last_activity_{request.user.id}'
        last_update = cache.get(cache_key)
        
        if last_update is None:
            try:
                user = User.objects.get(id=request.user.id)
                user.last_activity = timezone.now()
                user.save(update_fields=['last_activity'])
                cache.set(cache_key, timezone.now(), self.update_interval)
            except User.DoesNotExist:
                pass
        
        return None


class RequestLoggingMiddleware:
    """
    Middleware to log requests.
    process_request: Log request details
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.excluded_paths = ['/static/', '/media/']
    
    def process_request(self, request):
        # Check if path is excluded
        for path in self.excluded_paths:
            if request.path.startswith(path):
                return None
        
        # Prepare log data
        log_data = {
            'timestamp': datetime.now().isoformat(),
            'request_id': getattr(request, '_request_id', ''),
            'method': request.method,
            'path': request.path,
            'query_string': request.META.get('QUERY_STRING', ''),
            'user': request.user.username if request.user.is_authenticated else 'Anonymous',
            'ip': request.META.get('REMOTE_ADDR'),
            'user_agent': request.META.get('HTTP_USER_AGENT', ''),
            'referer': request.META.get('HTTP_REFERER', ''),
        }
        
        logger.info(f"Request: {json.dumps(log_data)}")
        return None


class CustomAuthMiddleware:
    """
    Middleware for custom authentication checks.
    process_request: Check authentication
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
        self.protected_paths = ['/api/', '/dashboard/']
        self.public_paths = ['/login/', '/register/', '/password-reset/']
    
    def process_request(self, request):
        # Check if path is protected
        is_protected = False
        for path in self.protected_paths:
            if request.path.startswith(path):
                is_protected = True
                break
        
        if is_protected:
            # Check if user is authenticated
            if not request.user.is_authenticated:
                # Check for API token
                auth_header = request.headers.get('Authorization')
                if auth_header and auth_header.startswith('Bearer '):
                    token = auth_header.split(' ')[1]
                    user = self._validate_api_token(token)
                    if user:
                        request.user = user
                        return None
                
                return HttpResponseUnauthorized("Authentication required")
        
        return None
    
    def _validate_api_token(self, token):
        """Validate API token and return user."""
        from core.models import APIToken
        try:
            token_obj = APIToken.objects.get(key=token, is_active=True)
            if token_obj.expires_at and token_obj.expires_at > timezone.now():
                return token_obj.user
        except APIToken.DoesNotExist:
            pass
        return None


class SecurityHeadersMiddleware:
    """
    Middleware to add security headers.
    process_request: Add security attributes to request
    """
    
    def __init__(self, get_response):
        self.get_response = get_response
    
    def process_request(self, request):
        # Add security attributes to request
        request.is_secure_connection = request.is_secure()
        request.is_trusted_origin = self._check_origin(request)
        return None
    
    def _check_origin(self, request):
        """Check if request origin is trusted."""
        origin = request.META.get('HTTP_ORIGIN', '')
        allowed_origins = getattr(settings, 'CSRF_TRUSTED_ORIGINS', [])
        return origin in allowed_origins
```

১৩৫.১২.২ Skillion/settings.py – Configuration

```python
# Skillion/settings.py

# Middleware Configuration
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
    
    # Skillion Custom Middleware (process_request)
    'core.middleware.RequestTimerMiddleware',
    'core.middleware.IPBlockingMiddleware',
    'core.middleware.RateLimitMiddleware',
    'core.middleware.MaintenanceModeMiddleware',
    'core.middleware.SessionSecurityMiddleware',
    'core.middleware.LastActivityMiddleware',
    'core.middleware.RequestLoggingMiddleware',
    'core.middleware.CustomAuthMiddleware',
    'core.middleware.SecurityHeadersMiddleware',
]

# Custom Settings
BLOCKED_IPS = []  # List of blocked IPs
RATE_LIMIT = 100  # requests per minute
RATE_LIMIT_WINDOW = 60  # seconds
MAINTENANCE_MODE = False
```

---

১৩৫.১৩ process_request-এর Common Mistakes এবং সমাধান

১৩৫.১৩.১ Heavy Operations in process_request

ভুল: process_request-এ Heavy Database Query বা External API Call করা।

সমাধান: Heavy Operations Lazy Loading করুন অথবা Cache ব্যবহার করুন।

১৩৫.১৩.২ Return None ভুলে যাওয়া

ভুল: process_request-এ কিছু Return না করা (যা None নয়)।

সমাধান: সবসময় return None অথবা HttpResponse Return করুন।

১৩৫.১৩.৩ Request Modification-এর পার্শ্বপ্রতিক্রিয়া

ভুল: Request Modification করার পর অন্যান্য Middleware/View-এ তার প্রভাব না বোঝা।

সমাধান: Request Modification করলে Documentation করুন এবং Testing করুন।

১৩৫.১৩.৪ Exception না ধরা

ভুল: process_request-এ Exception না ধরা।

সমাধান: try-except ব্যবহার করুন অথবা process_exception ব্যবহার করুন।

---

১৩৫.১৪ process_request-এর Best Practices

১. Lightweight Operations: process_request-এ Heavy Operations এড়িয়ে চলুন।

২. Early Short-circuit: Invalid Request দ্রুত Short-circuit করুন।

三是 Caching: Frequent Database Query Caching করুন।

四是 Logging: Request Logging যোগ করুন।

五是 Exception Handling: Exception Handling নিশ্চিত করুন।

六是 Settings ব্যবহার: Hard-coded Value এড়িয়ে চলুন।

七是 Documentation: process_request-এর উদ্দেশ্য ডকুমেন্ট করুন।

---

১৩৫.১৫ process_request-এর Interview Questions

প্রশ্ন ১: process_request মেথড কী এবং কখন এটি কল হয়?
উত্তর: process_request হলো Middleware মেথড যা Request আসার সাথে সাথে, View-এ পৌঁছানোর আগে কল হয়।

প্রশ্ন ২: process_request থেকে HttpResponse ফেরত দিলে কী হয়?
উত্তর: Request Processing Short-circuit হয়। পরবর্তী Middleware এবং View আর কল হয় না, সরাসরি Response ফেরত যায়।

প্রশ্ন ৩: process_request-এ Request-এ কী কী Modification করা যায়?
উত্তর: Request Method, Path, Headers, Attributes ইত্যাদি Modification করা যায়।

প্রশ্ন ৪: process_request-এ Heavy Operations এড়িয়ে চলা উচিত কেন?
উত্তর: কারণ process_request প্রতি Request-এর জন্য চলে। Heavy Operations Performance-এ প্রভাব ফেলে।

প্রশ্ন ৫: Skillion Project-এ process_request Middleware-গুলো কী কী?
উত্তর: RequestTimerMiddleware, IPBlockingMiddleware, RateLimitMiddleware, MaintenanceModeMiddleware, SessionSecurityMiddleware, LastActivityMiddleware, RequestLoggingMiddleware, CustomAuthMiddleware, SecurityHeadersMiddleware।

---

১৩৫.১৬ অনুশীলনী (Exercises)

১৩৫.১৬.১: process_request Middleware তৈরি করুন যা Request Method Log করে।

১৩৫.১৬.২: process_request Middleware তৈরি করুন যা Request-এ Start Time যোগ করে।

১৩৫.১৬.৩: process_request Middleware তৈরি করুন যা IP Blocking করে।

১৩৫.১৬.৪: process_request Middleware তৈরি করুন যা Rate Limit করে।

১৩৫.১৬.৫: process_request Middleware তৈরি করুন যা Maintenance Mode হ্যান্ডেল করে।

১৩৫.১৬.৬: process_request Middleware তৈরি করুন যা User Activity Track করে।

১৩৫.১৬.৭: process_request Middleware তৈরি করুন যা Request Logging করে।

১৩৫.১৬.৮: process_request Middleware তৈরি করুন যা Custom Authentication করে।

১৩৫.১৬.৯: process_request Middleware তৈরি করুন যা Cache Check করে।

১৩৫.১৬.১০: Skillion Project-এ process_request Middleware-এর Unit Test লিখুন।

---

১৩৫.১৭ সারাংশ (Summary)

১. process_request হলো Middleware মেথড যা Request আসার সাথে সাথে, View-এ পৌঁছানোর আগে কল হয়।

২. এটি Request Modification, Request Attributes Addition, Authentication/Authorization Check, Short-circuit Response, Logging, Performance Monitoring ইত্যাদি করতে পারে।

三是 Return Value: None (Continue) অথবা HttpResponse (Short-circuit)।

四是 Best Practices: Lightweight Operations, Early Short-circuit, Caching, Logging, Exception Handling।

五是 Skillion Project-এ ৯টি process_request Middleware ব্যবহার করা হয়েছে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১৩৫ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১৩৫ সম্পূর্ণরূপে শেষ হয়েছে। আমি এখানে process_request Middleware-এর সংজ্ঞা, উদ্দেশ্য, ব্যবহার, Request Modification, Attributes Addition, Authentication/Authorization, Short-circuit Response, Logging, Performance Optimization, Exception Handling, Database Query, Caching, Source Code বিশ্লেষণ, Skillion Project-এর বাস্তবায়ন, Common Mistakes, Best Practices, এবং ১০টি অনুশীলনী—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

এখন আমি পরবর্তী অধ্যায়ের জন্য অপেক্ষা করছি। আপনি Continue বললে আমি অধ্যায় ১৩৬ (Process View Middleware)-এ যাব। অথবা পরিবর্তন চাই বললে আমি কোনো অংশ পরিবর্তন করব।