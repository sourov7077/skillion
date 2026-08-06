অধ্যায় ৪৩: RedirectView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে TemplateView সম্পর্কে বিস্তারিত জানলাম। এখন আমরা RedirectView সম্পর্কে বিস্তারিত জানবো। RedirectView হলো Django-র একটি Class-Based View যা একটি URL থেকে অন্য URL-এ Redirect (পুনর্নির্দেশ) করে। এটি পুরোনো URL গুলোকে নতুন URL-এ Redirect করার জন্য, অথবা ডায়নামিক Redirect তৈরি করার জন্য ব্যবহার করা হয়। এই অধ্যায়ে আমরা RedirectView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• RedirectView কী এবং কেন এটি দরকার
• RedirectView-এর মৌলিক কাঠামো
• permanent Attribute (301 vs 302 Redirect)
• url Attribute
• pattern_name Attribute
• get_redirect_url() Method
• query_string Attribute
• RedirectView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪৩.১ RedirectView কী?

৪৩.১.১ RedirectView-এর সংজ্ঞা

RedirectView হলো Django-র একটি Class-Based View যা একটি URL থেকে অন্য URL-এ HTTP Redirect (পুনর্নির্দেশ) করে। এটি django.views.generic.RedirectView ক্লাস থেকে Inheritance নেয়।

সহজ ভাষায়: RedirectView হলো একটি পুনর্নির্দেশক (Redirector) যা ব্যবহারকারীকে এক পেজ থেকে অন্য পেজে পাঠিয়ে দেয়।

৪৩.১.2 RedirectView-এর সাদৃশ্য (Analogy)

RedirectView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বড় শপিং মলে আছেন। আপনি একটি দোকানের খোঁজ করছেন, কিন্তু দোকানটি অন্য জায়গায় সরিয়ে নেওয়া হয়েছে। মলের একটি সাইনবোর্ড (Signboard) আছে যা বলে—"এই দোকানটি এখন ২য় তলায় সরানো হয়েছে। অনুগ্রহ করে সেখানে যান।"

RedirectView ঠিক তেমনই—এটি ব্যবহারকারীকে পুরোনো URL থেকে নতুন URL-এ নির্দেশনা দেয়।

৪৩.১.3 RedirectView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
301 Redirect Permanent Redirect (SEO-র জন্য)
302 Redirect Temporary Redirect
URL Redirect সরাসরি URL-এ Redirect
Pattern Name Redirect URL Name দিয়ে Redirect
Dynamic Redirect get_redirect_url() দিয়ে Dynamic Redirect
Query String Query String সংরক্ষণ করা যায়

৪৩.১.4 RedirectView-এর ব্যবহার

ব্যবহার উদাহরণ
URL পরিবর্তন পুরোনো Blog URL থেকে নতুন URL-এ
Short URL ছোট URL থেকে বড় URL-এ
Login Redirect Login পরে Redirect
Dynamic Redirect User Type অনুযায়ী Redirect

---

৪৩.2 RedirectView-এর মৌলিক কাঠামো

৪৩.২.১ একটি সাধারণ RedirectView

```python
# views.py
from django.views.generic import RedirectView

class OldBlogRedirectView(RedirectView):
    """
    পুরোনো Blog URL থেকে নতুন Blog URL-এ Redirect করে।
    """
    permanent = True  # 301 Permanent Redirect
    url = '/blog/'    # নতুন URL

# urls.py
from django.urls import path
from .views import OldBlogRedirectView

urlpatterns = [
    path('old-blog/', OldBlogRedirectView.as_view(), name='old_blog'),
]
```

৪৩.২.2 RedirectView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import RedirectView
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
RedirectView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে RedirectView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
RedirectView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
RedirectView ক্লাস django.views.generic.base.RedirectView-এ সংজ্ঞায়িত। এটি django.views.generic.base.View থেকে Inheritance নেয়।

───────────
Word 1: from
━━━━━━━━━━━━━━━
অর্থ: থেকে
উদ্দেশ্য: মডিউল থেকে ইম্পোর্ট করার জন্য

───────────
Word 2: django.views.generic
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Generic Views
উদ্দেশ্য: Generic CBVs ধারণ করে

───────────
Word 3: import RedirectView
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: RedirectView ক্লাস
উদ্দেশ্য: Redirect তৈরি করার জন্য
Class Hierarchy: RedirectView → View

───────────
Lines 3-6: class OldBlogRedirectView(RedirectView):
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View তৈরি করার জন্য যা Redirect করে।

⚙️ এই লাইন কী করে (What this line does):
OldBlogRedirectView নামে একটি Class তৈরি করে যা RedirectView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: OldBlogRedirectView
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে RedirectView

───────────
Word 3: (RedirectView)
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: RedirectView থেকে Inheritance নেওয়ার জন্য

───────────
Lines 4-5: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Class-এর ডকুমেন্টেশন।

───────────
Line 6: permanent = True
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Redirect-এর ধরন নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
permanent Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ডিফল্ট permanent = False (302 Temporary Redirect)।

🧠 Internal Django Behaviour:

· permanent = True → HTTP Status Code 301 (Moved Permanently)
· permanent = False → HTTP Status Code 302 (Found/Temporary Redirect)

───────────
Word 1: permanent
━━━━━━━━━━━━━━━━━━
অর্থ: স্থায়ী Redirect
উদ্দেশ্য: Redirect-এর ধরন নির্ধারণ করে
Type: Boolean (True/False)
Values: True = 301, False = 302

───────────
Line 7: url = '/blog/'
──────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Redirect Destination URL নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
url Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
get_redirect_url() Method ব্যবহার করতে হতো।

───────────
Word 1: url
━━━━━━━━━━━━━━━
অর্থ: Redirect URL
উদ্দেশ্য: কোথায় Redirect করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Example: '/blog/', 'https://example.com/'

───────────
Lines 12-13: path('old-blog/', OldBlogRedirectView.as_view(), name='old_blog')
──────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: 'old-blog/'
━━━━━━━━━━━━━━━━━━━
অর্থ: পুরোনো URL
উদ্দেশ্য: কোন URL-এ RedirectView কল হবে তা নির্ধারণ করে

───────────
Word 3: OldBlogRedirectView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 4: name='old_blog'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL-এর নাম
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

---

৪৩.3 permanent Attribute (301 vs 302 Redirect)

৪৩.৩.১ 301 Permanent Redirect

```python
class PermanentRedirectView(RedirectView):
    """
    301 Permanent Redirect.
    """
    permanent = True
    url = '/new-url/'

# HTTP Response:
# Status: 301 Moved Permanently
# Location: /new-url/
```

৪৩.৩.২ 302 Temporary Redirect

```python
class TemporaryRedirectView(RedirectView):
    """
    302 Temporary Redirect (ডিফল্ট).
    """
    permanent = False  # অথবা এই লাইন না দিলেও হয়
    url = '/temporary-url/'

# HTTP Response:
# Status: 302 Found
# Location: /temporary-url/
```

৪৩.৩.3 301 vs 302 Redirect-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: permanent = True
──────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Permanent Redirect সেট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
HTTP Status Code 301 সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
302 Temporary Redirect হতো।

───────────
Word 1: 301 Moved Permanently
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: স্থায়ীভাবে সরানো হয়েছে
উদ্দেশ্য: SEO-র জন্য, Search Engine পুরোনো URL Index করে না
Use Case: URL স্থায়ীভাবে পরিবর্তন হলে

───────────
Word 2: 302 Found
━━━━━━━━━━━━━━━━━
অর্থ: সাময়িকভাবে সরানো হয়েছে
উদ্দেশ্য: Temporary Redirect, Search Engine পুরোনো URL রাখে
Use Case: URL সাময়িকভাবে পরিবর্তন হলে

৪৩.৩.4 Permanent vs Temporary Redirect-এর তুলনা

দিক 301 Permanent 302 Temporary
Status Code 301 302
SEO Effect PageRank Transfer PageRank Transfer করে না
Search Engine Index নতুন URL Index পুরোনো URL
Browser Cache Cache করে Cache করে না
Use Case স্থায়ী পরিবর্তন সাময়িক পরিবর্তন

---

৪৩.4 url Attribute

৪৩.৪.১ Direct URL Redirect

```python
class DirectRedirectView(RedirectView):
    """
    সরাসরি URL-এ Redirect করে।
    """
    permanent = True
    url = 'https://www.example.com/new-page/'

class AdminRedirectView(RedirectView):
    """
    Admin Panel-এ Redirect করে।
    """
    url = '/admin/'

class ProfileRedirectView(RedirectView):
    """
    User Profile-এ Redirect করে।
    """
    url = '/profile/'

# urls.py
urlpatterns = [
    path('redirect-to-example/', DirectRedirectView.as_view(), name='to_example'),
    path('admin-panel/', AdminRedirectView.as_view(), name='admin_redirect'),
    path('my-profile/', ProfileRedirectView.as_view(), name='profile_redirect'),
]
```

৪৩.৪.2 url Attribute-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: url = 'https://www.example.com/new-page/'
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
External URL-এ Redirect করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Redirect destination URL সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
get_redirect_url() Method ব্যবহার করতে হতো।

───────────
Word 1: url
━━━━━━━━━━━━━━━
অর্থ: Redirect URL
উদ্দেশ্য: কোথায় Redirect করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Example: '/blog/' (Relative), 'https://example.com/' (Absolute)

───────────
Word 2: 'https://www.example.com/new-page/'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: External URL
উদ্দেশ্য: অন্য ওয়েবসাইটে Redirect করার জন্য
Type: Absolute URL (প্রোটোকল সহ)

---

৪৩.5 pattern_name Attribute

৪৩.৫.১ URL Name দিয়ে Redirect

```python
class NameBasedRedirectView(RedirectView):
    """
    URL Name দিয়ে Redirect করে।
    """
    permanent = True
    pattern_name = 'blog:post_list'  # app_name:url_name

class CategoryRedirectView(RedirectView):
    """
    Category URL-এ Redirect করে।
    """
    pattern_name = 'blog:category'
    
    def get_redirect_url(self, *args, **kwargs):
        """
        Category Slug দিয়ে Redirect URL তৈরি করে।
        """
        kwargs['slug'] = 'django-tutorial'
        return super().get_redirect_url(*args, **kwargs)

# urls.py
urlpatterns = [
    path('blog/redirect/', NameBasedRedirectView.as_view(), name='blog_redirect'),
    path('category/redirect/', CategoryRedirectView.as_view(), name='category_redirect'),
]
```

৪৩.৫.2 pattern_name Attribute-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: pattern_name = 'blog:post_list'
──────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL Name দিয়ে Redirect করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
blog:post_list নামের URL-এ Redirect করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
url Attribute ব্যবহার করতে হতো।

───────────
Word 1: pattern_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: URL Name দিয়ে Redirect করার জন্য
Type: স্ট্রিং (String)
Format: 'app_name:url_name'

───────────
Word 2: 'blog:post_list'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: App Name এবং URL Name
উদ্দেশ্য: blog App-এর post_list URL-এ Redirect করে

───────────
**Line: def get_redirect_url(self, *args, kwargs):
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Dynamic Redirect URL তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
kwargs-এ slug যোগ করে এবং Parent Method কল করে।

───────────
Word 1: get_redirect_url
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Redirect URL তৈরি করা
উদ্দেশ্য: Dynamic Redirect URL তৈরি করার জন্য

---

৪৩.6 get_redirect_url() Method

৪৩.৬.১ Dynamic Redirect URL

```python
from django.shortcuts import get_object_or_404
from django.views.generic import RedirectView
from .models import Post

class PostRedirectView(RedirectView):
    """
    Post Slug দিয়ে Dynamic Redirect করে।
    """
    permanent = True
    pattern_name = 'blog:post_detail'
    
    def get_redirect_url(self, *args, **kwargs):
        """
        URL থেকে Post ID নিয়ে Slug তৈরি করে।
        """
        # URL থেকে post_id নেয়
        post_id = kwargs.get('post_id')
        
        # Model থেকে Post খোঁজে
        post = get_object_or_404(Post, id=post_id)
        
        # kwargs-এ slug যোগ করে
        kwargs['slug'] = post.slug
        
        # Parent Method কল
        return super().get_redirect_url(*args, **kwargs)

# urls.py
urlpatterns = [
    path('post/<int:post_id>/redirect/', PostRedirectView.as_view(), name='post_redirect'),
]
```

৪৩.৬.2 get_redirect_url()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def get_redirect_url(self, *args, kwargs):
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Dynamic Redirect URL তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
URL থেকে Parameter নিয়ে Redirect URL তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
url অথবা pattern_name Attribute ব্যবহার করত।

───────────
Word 1: get_redirect_url
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Redirect URL তৈরি করা
উদ্দেশ্য: Dynamic Redirect URL তৈরি করার জন্য
Returns: স্ট্রিং (URL)

───────────
Line: post_id = kwargs.get('post_id')
─────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL থেকে post_id প্যারামিটার নেওয়ার জন্য।

⚙️ এই লাইন কী করে (What this line does):
kwargs থেকে post_id পায়, না থাকলে None।

───────────
Word 1: kwargs
━━━━━━━━━━━━━━━━
অর্থ: URL Parameters
উদ্দেশ্য: URL থেকে প্যারামিটার অ্যাক্সেস করার জন্য
Type: Dictionary (dict)

───────────
Line: post = get_object_or_404(Post, id=post_id)
────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Post Object খোঁজার জন্য।

⚙️ এই লাইন কী করে (What this line does):
id দিয়ে Post খোঁজে, না পেলে 404 Error দেয়।

───────────
Line: kwargs['slug'] = post.slug
────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ Slug যোগ করার জন্য।

───────────
**Line: return super().get_redirect_url(*args, kwargs)
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর get_redirect_url() কল করে Redirect URL পেতে।

───────────
Word 1: super()
━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: Parent Class-এর Methods কল করার জন্য

---

৪৩.7 query_string Attribute

৪৩.৭.১ Query String সংরক্ষণ

```python
class RedirectWithQueryView(RedirectView):
    """
    Query String সহ Redirect করে।
    """
    permanent = True
    url = '/new-url/'
    query_string = True  # Query String সংরক্ষণ করে

class RedirectWithoutQueryView(RedirectView):
    """
    Query String ছাড়া Redirect করে।
    """
    permanent = True
    url = '/new-url/'
    query_string = False  # ডিফল্ট

# উদাহরণ:
# Request: /old-url/?page=2&sort=newest
# query_string = True → /new-url/?page=2&sort=newest
# query_string = False → /new-url/
```

৪৩.৭.2 query_string Attribute-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: query_string = True
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Query String সংরক্ষণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Original Query String নতুন URL-এ যোগ করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Query String বাদ পড়ে যেত।

───────────
Word 1: query_string
━━━━━━━━━━━━━━━━━━━
অর্থ: Query String
উদ্দেশ্য: Query String সংরক্ষণ করার জন্য
Type: Boolean (True/False)
Default: False

───────────
Example:

```python
# Request: /old-url/?page=2&sort=newest

# query_string = True → /new-url/?page=2&sort=newest
# query_string = False → /new-url/
```

---

৪৩.8 RedirectView-এর ব্যবহারিক উদাহরণ

৪৩.৮.১ URL Restructuring

```python
# পুরোনো URL: /posts/123/
# নতুন URL: /blog/123/post-title/

class PostRedirectView(RedirectView):
    """
    পুরোনো Post URL থেকে নতুন URL-এ Redirect করে।
    """
    permanent = True
    pattern_name = 'blog:post_detail'
    
    def get_redirect_url(self, *args, **kwargs):
        post_id = kwargs.get('post_id')
        post = get_object_or_404(Post, id=post_id)
        kwargs['slug'] = post.slug
        return super().get_redirect_url(*args, **kwargs)

# urls.py
urlpatterns = [
    # পুরোনো URL
    path('posts/<int:post_id>/', PostRedirectView.as_view(), name='old_post'),
    
    # নতুন URL
    path('blog/<slug:slug>/', PostDetailView.as_view(), name='post_detail'),
]
```

৪৩.৮.২ Subdomain Redirect

```python
class SubdomainRedirectView(RedirectView):
    """
    Subdomain থেকে Main Domain-এ Redirect করে।
    """
    permanent = True
    
    def get_redirect_url(self, *args, **kwargs):
        # www থেকে non-www Redirect
        host = self.request.get_host()
        if host.startswith('www.'):
            return f'https://{host[4:]}{self.request.path}'
        return None

# urls.py
urlpatterns = [
    path('', SubdomainRedirectView.as_view(), name='subdomain_redirect'),
]
```

৪৩.৮.৩ Login Redirect

```python
class LoginRedirectView(RedirectView):
    """
    Login পরে User Type অনুযায়ী Redirect করে।
    """
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        user = self.request.user
        if user.is_authenticated:
            if user.role == 'admin':
                return '/admin/dashboard/'
            elif user.role == 'teacher':
                return '/teacher/dashboard/'
            else:
                return '/student/dashboard/'
        return '/login/'

# urls.py
urlpatterns = [
    path('login-redirect/', LoginRedirectView.as_view(), name='login_redirect'),
]
```

৪৩.৮.৪ Language Redirect

```python
class LanguageRedirectView(RedirectView):
    """
    Language অনুযায়ী Redirect করে।
    """
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        # URL থেকে Language Parameter নেয়
        lang = kwargs.get('lang', 'en')
        
        # Browser Language check
        accept_language = self.request.META.get('HTTP_ACCEPT_LANGUAGE', '')
        if 'bn' in accept_language:
            return f'/bn/{self.request.path}'
        
        return f'/{lang}/{self.request.path}'

# urls.py
urlpatterns = [
    path('<str:lang>/', LanguageRedirectView.as_view(), name='lang_redirect'),
]
```

---

৪৩.9 RedirectView-এর Advanced ব্যবহার

৪৩.৯.১ Conditional Redirect

```python
class ConditionalRedirectView(RedirectView):
    """
    শর্ত অনুযায়ী Redirect করে।
    """
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        # User Agent check
        user_agent = self.request.META.get('HTTP_USER_AGENT', '')
        
        # Mobile Redirect
        if 'Mobile' in user_agent:
            return '/mobile/'
        
        # Desktop Redirect
        return '/desktop/'
```

৪৩.৯.২ Multiple Redirect

```python
class MultiRedirectView(RedirectView):
    """
    একাধিক Redirect Logic।
    """
    permanent = True
    
    def get_redirect_url(self, *args, **kwargs):
        # Redirect Mapping
        redirect_map = {
            'old-page': '/new-page/',
            'products': '/shop/',
            'blog-old': '/blog/',
        }
        
        # URL থেকে Slug নেয়
        slug = kwargs.get('slug', '')
        
        # Redirect URL খোঁজে
        new_url = redirect_map.get(slug)
        
        if new_url:
            return new_url
        
        # না পেলে 404
        raise Http404("Page not found")
```

---

───────────

📝 সারাংশ (Summary)

· RedirectView URL থেকে অন্য URL-এ Redirect করে
· permanent=True → 301 Permanent Redirect
· permanent=False → 302 Temporary Redirect
· url Direct URL Redirect
· pattern_name URL Name দিয়ে Redirect
· get_redirect_url() Dynamic Redirect URL তৈরি করে
· query_string=True Query String সংরক্ষণ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
permanent ভুলে যাওয়া ডিফল্ট 302, দরকার হলে 301 দিন
url এবং pattern_name একসাথে একটিই ব্যবহার করুন
get_redirect_url()-এ return ভুলে যাওয়া URL রিটার্ন করতে হবে
Infinite Redirect Redirect Loop তৈরি করবেন না
External URL-এ Protocol ভুলে যাওয়া https:// ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. 301 Redirect ব্যবহার করুন: URL স্থায়ীভাবে পরিবর্তন হলে।

```python
class OldPageRedirectView(RedirectView):
    permanent = True
    url = '/new-page/'
```

২. 302 Redirect ব্যবহার করুন: সাময়িক পরিবর্তনের জন্য।

```python
class TemporaryRedirectView(RedirectView):
    permanent = False
    url = '/maintenance/'
```

৩. get_redirect_url() ব্যবহার করুন: Dynamic Redirect-এর জন্য।

```python
def get_redirect_url(self, *args, **kwargs):
    # Dynamic logic
    return dynamic_url
```

---

🏋️ ব্যায়াম (Exercises)

১. পুরোনো Blog URL থেকে নতুন Blog URL-এ Redirect করুন।

২. HTTP থেকে HTTPS Redirect করুন।

৩. User Type অনুযায়ী Redirect করুন।

৪. Query String সংরক্ষণ করে Redirect করুন।

৫. Dynamic Redirect তৈরি করুন যা URL থেকে ID নিয়ে Slug তৈরি করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: URL রিডাইরেক্টর

```python
# views.py
from django.views.generic import RedirectView
from django.shortcuts import get_object_or_404
from .models import RedirectRule

class DynamicRedirectView(RedirectView):
    """
    Database থেকে Redirect Rule নিয়ে Redirect করে।
    """
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        # URL থেকে Slug নেয়
        slug = kwargs.get('slug')
        
        # Database থেকে Redirect Rule খোঁজে
        rule = get_object_or_404(RedirectRule, old_slug=slug)
        
        # Redirect Type সেট করে
        self.permanent = rule.is_permanent
        
        # Redirect URL রিটার্ন করে
        return rule.new_url

class SmartRedirectView(RedirectView):
    """
    Smart Redirect - 404 না পেলে Redirect করে।
    """
    permanent = True
    
    def get_redirect_url(self, *args, **kwargs):
        # URL থেকে Path নেয়
        path = self.request.path
        
        # Redirect Mapping
        redirects = {
            '/old-home/': '/',
            '/blog-archive/': '/blog/',
            '/shop-old/': '/shop/',
        }
        
        # Mapping থেকে খোঁজে
        new_url = redirects.get(path)
        
        if new_url:
            return new_url
        
        # না পেলে 404
        raise Http404("Page not found")

# models.py
from django.db import models

class RedirectRule(models.Model):
    old_slug = models.SlugField(unique=True)
    new_url = models.URLField()
    is_permanent = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ RedirectView:

```python
# redirects/views.py
from django.views.generic import RedirectView
from django.shortcuts import get_object_or_404
from courses.models import Course

class CourseRedirectView(RedirectView):
    """
    পুরোনো Course URL থেকে নতুন URL-এ Redirect করে।
    """
    permanent = True
    pattern_name = 'courses:detail'
    
    def get_redirect_url(self, *args, **kwargs):
        # পুরোনো ID থেকে Course খোঁজে
        old_id = kwargs.get('old_id')
        course = get_object_or_404(Course, id=old_id)
        
        # নতুন Slug দিয়ে Redirect
        kwargs['slug'] = course.slug
        return super().get_redirect_url(*args, **kwargs)

class LoginRedirectView(RedirectView):
    """
    Login পরে User Role অনুযায়ী Redirect করে।
    """
    permanent = False
    
    def get_redirect_url(self, *args, **kwargs):
        user = self.request.user
        if user.is_authenticated:
            if user.role == 'admin':
                return '/admin/dashboard/'
            elif user.role == 'teacher':
                return '/teacher/dashboard/'
            else:
                return '/student/dashboard/'
        return '/login/'

# urls.py
urlpatterns = [
    # Course Redirect
    path('course/<int:old_id>/', CourseRedirectView.as_view(), name='old_course'),
    
    # Login Redirect
    path('login-redirect/', LoginRedirectView.as_view(), name='login_redirect'),
]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: RedirectView কী?

উত্তর: RedirectView হলো Django-র একটি Class-Based View যা একটি URL থেকে অন্য URL-এ HTTP Redirect করে। এটি পুরোনো URL গুলোকে নতুন URL-এ Redirect করার জন্য ব্যবহার করা হয়।

---

প্রশ্ন ২: 301 এবং 302 Redirect-এর মধ্যে পার্থক্য কী?

উত্তর: 301 Permanent Redirect (স্থায়ী), 302 Temporary Redirect (সাময়িক)। 301 SEO-র জন্য ভালো, Search Engine পুরোনো URL Index করে না। 302 সাময়িক পরিবর্তনের জন্য।

---

প্রশ্ন ৩: permanent=True কী করে?

উত্তর: permanent=True HTTP Status Code 301 (Moved Permanently) সেট করে। এটি Search Engine-কে বলে যে URL স্থায়ীভাবে পরিবর্তন হয়েছে।

---

প্রশ্ন ৪: url এবং pattern_name-এর মধ্যে পার্থক্য কী?

উত্তর: url সরাসরি URL-এ Redirect করে (যেমন: /blog/), pattern_name URL Name দিয়ে Redirect করে (যেমন: 'blog:post_list')।

---

প্রশ্ন ৫: get_redirect_url() কী করে?

উত্তর: get_redirect_url() Dynamic Redirect URL তৈরি করে। এটি Override করে URL থেকে Parameter নিয়ে Redirect URL তৈরি করা যায়।

---

প্রশ্ন ৬: query_string=True কী করে?

উত্তর: query_string=True Original Query String নতুন URL-এ সংরক্ষণ করে। যেমন: /old/?page=2 → /new/?page=2।

---

প্রশ্ন ৭: RedirectView কখন ব্যবহার করবেন?

উত্তর: URL পরিবর্তন হলে, Short URL তৈরি করতে, Login পরে Redirect করতে, Subdomain Redirect করতে, এবং Dynamic Redirect তৈরি করতে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 43 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৪৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই