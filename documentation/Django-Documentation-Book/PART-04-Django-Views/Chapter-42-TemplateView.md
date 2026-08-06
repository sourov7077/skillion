অধ্যায় ৪২: TemplateView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Class-Based Views (CBVs) সম্পর্কে বিস্তারিত জানলাম। এখন আমরা TemplateView সম্পর্কে বিস্তারিত জানবো। TemplateView হলো Django-র সবচেয়ে সহজ এবং মৌলিক Class-Based View যা শুধু একটি Template রেন্ডার করে। এটি সাধারণ পেজ (Home, About, Contact, ইত্যাদি) দেখানোর জন্য ব্যবহার করা হয়। এই অধ্যায়ে আমরা TemplateView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• TemplateView কী এবং কেন এটি দরকার
• TemplateView-এর মৌলিক কাঠামো
• TemplateView-এ template_name
• TemplateView-এ get_context_data()
• TemplateView-এ get()
• TemplateView-এ dispatch()
• TemplateView-এ as_view()
• TemplateView-এ Context Data
• TemplateView-এ Query Parameters
• TemplateView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪২.১ TemplateView কী?

৪২.১.১ TemplateView-এর সংজ্ঞা

TemplateView হলো Django-র একটি Class-Based View যা একটি Template রেন্ডার করে এবং HTTP Response রিটার্ন করে। এটি django.views.generic.TemplateView ক্লাস থেকে Inheritance নেয়।

সহজ ভাষায়: TemplateView হলো একটি সহজ View যা শুধু একটি HTML পেজ দেখায়। এতে কোনো Model বা Form থাকে না, শুধু Template + Context।

৪২.১.2 TemplateView-এর সাদৃশ্য (Analogy)

TemplateView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বিজ্ঞাপনের প্যানেল (Billboard) তৈরি করতে চান। প্যানেলে শুধু কিছু টেক্সট এবং ছবি থাকে—কোনো ইন্টারঅ্যাকশন নেই। আপনি প্যানেলের ডিজাইন তৈরি করেন এবং সেটি প্রদর্শন করেন।

TemplateView ঠিক তেমনই—এটি একটি স্ট্যাটিক বা সেমি-স্ট্যাটিক পেজ দেখায় যা শুধু ডেটা প্রদর্শন করে।

৪২.১.3 TemplateView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
সহজ শিখতে এবং ব্যবহার করতে সহজ
দ্রুত Minimal overhead
সরাসরি সরাসরি Template রেন্ডার করে
কাস্টমাইজযোগ্য Context এবং Template কাস্টমাইজ করা যায়
URL Parameters URL থেকে Parameters নেওয়া যায়

৪২.১.4 TemplateView-এর ব্যবহার

ব্যবহার উদাহরণ
হোমপেজ HomeView
About Page AboutView
Contact Page ContactView
Privacy Policy PrivacyView
Terms of Service TermsView

---

৪২.2 TemplateView-এর মৌলিক কাঠামো

৪২.২.১ একটি সাধারণ TemplateView

```python
# views.py
from django.views.generic import TemplateView

class HomeView(TemplateView):
    """
    Home Page View.
    """
    template_name = 'home.html'

# urls.py
from django.urls import path
from .views import HomeView

urlpatterns = [
    path('', HomeView.as_view(), name='home'),
]
```

৪২.২.2 TemplateView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import TemplateView
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
TemplateView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে TemplateView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
TemplateView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
TemplateView ক্লাস django.views.generic.base.TemplateView-এ সংজ্ঞায়িত। এটি django.views.generic.base.TemplateResponseMixin এবং django.views.generic.base.ContextMixin থেকে Inheritance নেয়।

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
Structure: django/views/generic/__init__.py

───────────
Word 3: import TemplateView
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: TemplateView ক্লাস
উদ্দেশ্য: Template রেন্ডার করার জন্য
Class Hierarchy: TemplateView → TemplateResponseMixin → ContextMixin → View

───────────
Lines 3-6: class HomeView(TemplateView):
─────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View তৈরি করার জন্য যা Home Page দেখাবে।

⚙️ এই লাইন কী করে (What this line does):
HomeView নামে একটি Class তৈরি করে যা TemplateView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: HomeView
━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে View

───────────
Word 3: (TemplateView)
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: TemplateView থেকে Inheritance নেওয়ার জন্য

───────────
Lines 4-5: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Class-এর ডকুমেন্টেশন।

───────────
Line 6: template_name = 'home.html'
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
template_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
TemplateView জানত না কোন Template রেন্ডার করতে হবে (Error)।

🧠 Internal Django Behaviour:
template_name Attribute TemplateResponseMixin-এ সংজ্ঞায়িত। render_to_response() মেথড এই Attribute ব্যবহার করে Template লোড করে।

───────────
Word 1: template_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template-এর নাম
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Search Path: TEMPLATES settings-এ DIRS এবং APP_DIRS অনুযায়ী খোঁজে

───────────
Word 2: = 'home.html'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template ফাইলের নাম
উদ্দেশ্য: home.html Template ব্যবহার করার জন্য

───────────
Lines 11-12: path('', HomeView.as_view(), name='home')
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
as_view() মেথড কল করে Class-কে View ফাংশনে রূপান্তর করে।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: ''
━━━━━━━━━━━━━━
অর্থ: খালি Route
উদ্দেশ্য: Root URL (/) নির্দেশ করে

───────────
Word 3: HomeView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 4: name='home'
━━━━━━━━━━━━━━━━━━━
অর্থ: URL-এর নাম
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

---

৪২.3 TemplateView-এ template_name

৪২.৩.১ template_name Attribute

```python
class AboutView(TemplateView):
    """
    About Page View.
    """
    template_name = 'about.html'

class ContactView(TemplateView):
    """
    Contact Page View.
    """
    template_name = 'contact.html'

class PrivacyView(TemplateView):
    """
    Privacy Policy Page View.
    """
    template_name = 'privacy.html'
```

৪২.৩.2 Dynamic template_name

```python
class DynamicTemplateView(TemplateView):
    """
    URL থেকে Template নাম নির্ধারণ করে।
    """
    def get_template_names(self):
        """
        URL parameter থেকে Template নাম তৈরি করে।
        """
        page = self.kwargs.get('page', 'home')
        return [f'{page}.html']

# urls.py
urlpatterns = [
    path('<str:page>/', DynamicTemplateView.as_view(), name='dynamic_page'),
]
```

৪২.৩.3 template_name-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: template_name = 'about.html'
──────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
template_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
get_template_names() মেথড কল করে, কিন্তু তা না থাকলে Error।

🧠 Internal Django Behaviour:

1. get_template_names() মেথড template_name Attribute রিটার্ন করে
2. render_to_response() মেথড Template লোড করে
3. Template Engine (Django Templates) Template রেন্ডার করে

───────────
Lines: def get_template_names(self):
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Dynamic Template নাম নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
URL parameter থেকে Template নাম তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
template_name Attribute ব্যবহার করত।

───────────
Word 1: get_template_names
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template নাম পাওয়া
উদ্দেশ্য: Template নাম নির্ধারণ করার জন্য
Returns: List of template names (str)

───────────
Line: page = self.kwargs.get('page', 'home')
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL থেকে page প্যারামিটার নেওয়ার জন্য।

⚙️ এই লাইন কী করে (What this line does):
self.kwargs থেকে page প্যারামিটার নেয়, না থাকলে 'home'।

───────────
Word 1: self.kwargs
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Parameters
উদ্দেশ্য: URL থেকে প্যারামিটার অ্যাক্সেস করার জন্য
Type: Dictionary (dict)

───────────
Line: return [f'{page}.html']
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template নামের লিস্ট রিটার্ন করার জন্য।

───────────
Word 1: [f'{page}.html']
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template নামের লিস্ট
উদ্দেশ্য: Multiple Template নাম দেওয়ার জন্য (Fallback)

---

৪২.4 TemplateView-এ get_context_data()

৪২.৪.১ get_context_data() Method

```python
from django.views.generic import TemplateView

class HomeView(TemplateView):
    """
    Home Page with Context Data.
    """
    template_name = 'home.html'
    
    def get_context_data(self, **kwargs):
        """
        Template-এ পাঠানোর জন্য Context তৈরি করে।
        """
        context = super().get_context_data(**kwargs)
        
        # Basic Data
        context['title'] = 'Home Page'
        context['welcome'] = 'Welcome to our site!'
        context['year'] = 2024
        
        # List Data
        context['features'] = [
            {'name': 'Feature 1', 'description': 'Description 1'},
            {'name': 'Feature 2', 'description': 'Description 2'},
            {'name': 'Feature 3', 'description': 'Description 3'},
        ]
        
        # URL Parameters
        context['user_id'] = self.kwargs.get('user_id')
        context['category'] = self.request.GET.get('category', 'all')
        
        return context

# Template
"""
<h1>{{ title }}</h1>
<p>{{ welcome }}</p>
<p>Year: {{ year }}</p>
<ul>
    {% for feature in features %}
        <li>{{ feature.name }}: {{ feature.description }}</li>
    {% endfor %}
</ul>
<p>User ID: {{ user_id }}</p>
<p>Category: {{ category }}</p>
"""
```

৪২.৪.2 get_context_data()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def get_context_data(self, kwargs):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ পাঠানোর জন্য Context তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Context Dictionary তৈরি করে যা Template-এ Variable হিসেবে পাওয়া যায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template-এ কোনো ডেটা পাঠানো যেত না (শুধু URL parameters)।

🧠 Internal Django Behaviour:

1. get_context_data() ContextMixin থেকে আসে
2. এটি একটি Dictionary রিটার্ন করে
3. Template-এ এই Dictionary-এর Key-গুলো Variable হিসেবে পাওয়া যায়
4. super() কল করে Parent Class-এর Context পায়

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন
উদ্দেশ্য: Method তৈরি করার জন্য

───────────
Word 2: get_context_data
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Data তৈরি করা
উদ্দেশ্য: Template-এ পাঠানোর জন্য Context তৈরি করার জন্য

───────────
Word 3: self
━━━━━━━━━━━━━━━
অর্থ: নিজেকে নির্দেশ করে
উদ্দেশ্য: বর্তমান Object-কে রেফারেন্স করার জন্য

───────────
**Word 4: kwargs
━━━━━━━━━━━━━━━━
অর্থ: Keyword Arguments
উদ্দেশ্য: অতিরিক্ত প্যারামিটার গ্রহণ করার জন্য

───────────
Line: context = super().get_context_data(kwargs)**
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Context পেতে।

⚙️ এই লাইন কী করে (What this line does):
super() দিয়ে Parent Class-এর get_context_data() কল করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Parent Class-এর Context হারিয়ে যেত (যেমন: URL parameters)।

───────────
Word 1: super()
━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: Parent Class-এর Methods কল করার জন্য

───────────
Word 2: .get_context_data()
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Context
উদ্দেশ্য: Parent Class-এর Context পেতে

───────────
Line: context['title'] = 'Home Page'
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context-এ Title যোগ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
title কী-তে 'Home Page' মান সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template-এ {{ title }} ব্যবহার করা যেত না।

───────────
Word 1: context['title']
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Variable
উদ্দেশ্য: Template-এ Variable হিসেবে ব্যবহারের জন্য

───────────
Line: context['features'] = [...]
─────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ List Data পাঠানোর জন্য।

───────────
Line: context['user_id'] = self.kwargs.get('user_id')
─────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL থেকে Parameter নিয়ে Context-এ যোগ করার জন্য।

───────────
Line: context['category'] = self.request.GET.get('category', 'all')
───────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Query Parameter থেকে Data নিয়ে Context-এ যোগ করার জন্য।

───────────
Line: return context
──────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context রিটার্ন করার জন্য।

---

৪২.5 TemplateView-এ get()

৪২.৫.১ get() Method Override

```python
class CustomHomeView(TemplateView):
    """
    Custom Home View with get() override.
    """
    template_name = 'home.html'
    
    def get(self, request, *args, **kwargs):
        """
        GET Request প্রসেস করে।
        """
        # Pre-processing
        print(f"User: {request.user}")
        print(f"Path: {request.path}")
        
        # Call parent
        response = super().get(request, *args, **kwargs)
        
        # Post-processing
        response['X-Custom-Header'] = 'Custom Value'
        
        return response
```

৪২.৫.2 get()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def get(self, request, *args, kwargs):
──────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
GET Request কাস্টমাইজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
GET Request প্রসেস করে এবং Response রিটার্ন করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Parent Class-এর get() Method চলত।

───────────
Word 1: get
━━━━━━━━━━━━━━
অর্থ: GET Method
উদ্দেশ্য: GET Request হ্যান্ডেল করার জন্য

───────────
Word 2: request
━━━━━━━━━━━━━━━━
অর্থ: HTTP Request
উদ্দেশ্য: Request অবজেক্ট গ্রহণ করার জন্য

───────────
**Line: response = super().get(request, *args, kwargs)
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর get() Method কল করার জন্য।

───────────
Line: response['X-Custom-Header'] = 'Custom Value'
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Response-এ Custom Header যোগ করার জন্য।

---

৪২.6 TemplateView-এ dispatch()

৪২.৬.১ dispatch() Method Override

```python
class ProtectedView(TemplateView):
    """
    Protected View with custom dispatch.
    """
    template_name = 'protected.html'
    
    def dispatch(self, request, *args, **kwargs):
        """
        Request dispatch করার আগে চেক করে।
        """
        # Authentication Check
        if not request.user.is_authenticated:
            return redirect('login')
        
        # Permission Check
        if request.user.role != 'admin':
            return HttpResponse("Access Denied", status=403)
        
        # Call parent
        return super().dispatch(request, *args, **kwargs)
```

৪২.৬.2 dispatch()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def dispatch(self, request, *args, kwargs):
───────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Request dispatch করার আগে বা পরে কাজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Request Method অনুযায়ী appropriate Method (get, post) কল করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Parent Class-এর dispatch() Method চলত।

───────────
Word 1: dispatch
━━━━━━━━━━━━━━━━━
অর্থ: Request Dispatch
উদ্দেশ্য: Request Method অনুযায়ী Method কল করার জন্য

───────────
Line: if not request.user.is_authenticated:
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
User Authenticated কিনা চেক করার জন্য。

───────────
Line: return redirect('login')
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Login Page-এ Redirect করার জন্য。

───────────
**Line: return super().dispatch(request, *args, kwargs)
───────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর dispatch() Method কল করার জন্য।

---

৪২.7 TemplateView-এ as_view()

৪২.৭.১ as_view() Method

```python
# as_view() with parameters
urlpatterns = [
    # Simple
    path('', HomeView.as_view(), name='home'),
    
    # With extra context
    path('about/', AboutView.as_view(extra_context={'title': 'About Us'}), name='about'),
    
    # With template_name override
    path('contact/', ContactView.as_view(template_name='contact_new.html'), name='contact'),
]

# views.py
class AboutView(TemplateView):
    template_name = 'about.html'
```

৪২.৭.2 as_view()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('about/', AboutView.as_view(extra_context={'title': 'About Us'}), name='about')
─────────────────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
as_view()-এ Extra Context পাঠানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
extra_context Parameter দিয়ে View-এ অতিরিক্ত Context যোগ করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Context Class-এর get_context_data() থেকে আসত।

───────────
Word 1: extra_context
━━━━━━━━━━━━━━━━━━━━━
অর্থ: অতিরিক্ত Context
উদ্দেশ্য: View-এ অতিরিক্ত Context যোগ করার জন্য
Type: Dictionary (dict)

───────────
Line: path('contact/', ContactView.as_view(template_name='contact_new.html'), name='contact')
───────────────────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
as_view()-এ Template Name ওভাররাইড করার জন্য。

───────────
Word 1: template_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template Name
উদ্দেশ্য: View-এ Template Name ওভাররাইড করার জন্য

---

৪২.8 TemplateView-এর ব্যবহারিক উদাহরণ

৪২.৮.১ Complete Website Views

```python
# views.py
from django.views.generic import TemplateView
from django.contrib.auth.mixins import LoginRequiredMixin

class HomeView(TemplateView):
    """Home Page"""
    template_name = 'pages/home.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Home'
        context['featured_posts'] = Post.objects.filter(is_featured=True)[:3]
        return context

class AboutView(TemplateView):
    """About Page"""
    template_name = 'pages/about.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'About Us'
        context['team'] = TeamMember.objects.filter(is_active=True)
        return context

class ContactView(TemplateView):
    """Contact Page"""
    template_name = 'pages/contact.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Contact Us'
        context['address'] = '123 Main Street, Dhaka'
        context['phone'] = '+880 1234 567890'
        context['email'] = 'info@example.com'
        return context

class DashboardView(LoginRequiredMixin, TemplateView):
    """User Dashboard - Login Required"""
    template_name = 'pages/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Dashboard'
        context['user'] = self.request.user
        context['recent_activity'] = Activity.objects.filter(user=self.request.user)[:10]
        return context

class PrivacyView(TemplateView):
    """Privacy Policy"""
    template_name = 'pages/privacy.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Privacy Policy'
        context['last_updated'] = 'January 1, 2024'
        return context

class TermsView(TemplateView):
    """Terms of Service"""
    template_name = 'pages/terms.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Terms of Service'
        context['last_updated'] = 'January 1, 2024'
        return context
```

৪২.৮.2 URLs

```python
# urls.py
from django.urls import path
from .views import (
    HomeView, AboutView, ContactView, 
    DashboardView, PrivacyView, TermsView
)

urlpatterns = [
    path('', HomeView.as_view(), name='home'),
    path('about/', AboutView.as_view(), name='about'),
    path('contact/', ContactView.as_view(), name='contact'),
    path('dashboard/', DashboardView.as_view(), name='dashboard'),
    path('privacy/', PrivacyView.as_view(), name='privacy'),
    path('terms/', TermsView.as_view(), name='terms'),
]
```

৪২.৮.3 Template

```html
<!-- pages/home.html -->
{% extends 'base.html' %}

{% block title %}{{ title }}{% endblock %}

{% block content %}
<div class="container">
    <h1>Welcome to Our Site</h1>
    
    <div class="featured-posts">
        <h2>Featured Posts</h2>
        {% for post in featured_posts %}
            <div class="post-card">
                <h3>{{ post.title }}</h3>
                <p>{{ post.excerpt }}</p>
                <a href="{% url 'post_detail' post.slug %}">Read More</a>
            </div>
        {% empty %}
            <p>No featured posts yet.</p>
        {% endfor %}
    </div>
</div>
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· TemplateView হলো সহজ CBV যা Template রেন্ডার করে
· template_name Attribute Template নির্ধারণ করে
· get_context_data() Template-এ Context পাঠায়
· get() GET Request কাস্টমাইজ করে
· dispatch() Request dispatch কাস্টমাইজ করে
· as_view() Class-কে View ফাংশনে রূপান্তর করে
· extra_context as_view()-এ অতিরিক্ত Context যোগ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
template_name ভুলে যাওয়া দিতে হবে
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
return ভুলে যাওয়া Context রিটার্ন করতে হবে
URL Parameter ভুলে যাওয়া self.kwargs ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. DRY Principle: Common Context Logic একটি Base View-এ রাখুন।

```python
class BasePageView(TemplateView):
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['site_name'] = 'MySite'
        context['year'] = datetime.now().year
        return context

class HomeView(BasePageView):
    template_name = 'home.html'
```

২. LoginRequiredMixin ব্যবহার করুন: Protected Pages-এর জন্য।

```python
class DashboardView(LoginRequiredMixin, TemplateView):
    template_name = 'dashboard.html'
```

৩. extra_context ব্যবহার করুন: Small context-এর জন্য।

```python
path('about/', AboutView.as_view(extra_context={'title': 'About'}), name='about')
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি HomeView তৈরি করুন যা home.html রেন্ডার করে।

২. AboutView তৈরি করুন যা about.html রেন্ডার করে এবং Context-এ Title পাঠায়।

৩. ContactView তৈরি করুন যা Contact Form দেখায় (শুধু Template)।

৪. DashboardView তৈরি করুন যা LoginRequiredMixin ব্যবহার করে।

৫. Dynamic Page View তৈরি করুন যা URL থেকে Template নাম নেয়।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: পেজ ম্যানেজার

```python
# views.py
from django.views.generic import TemplateView
from django.contrib.auth.mixins import LoginRequiredMixin

class BasePageView(TemplateView):
    """Base Page View with common context"""
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['site_name'] = 'My Site'
        context['year'] = 2024
        context['navigation'] = [
            {'name': 'Home', 'url': 'home'},
            {'name': 'About', 'url': 'about'},
            {'name': 'Contact', 'url': 'contact'},
        ]
        return context

class HomeView(BasePageView):
    template_name = 'pages/home.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Home'
        context['welcome'] = 'Welcome to our site!'
        return context

class AboutView(BasePageView):
    template_name = 'pages/about.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'About Us'
        context['mission'] = 'To provide the best service'
        return context

class ContactView(BasePageView):
    template_name = 'pages/contact.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Contact Us'
        context['email'] = 'info@example.com'
        context['phone'] = '+880 1234 567890'
        context['address'] = '123 Main Street, Dhaka'
        return context

class DashboardView(LoginRequiredMixin, BasePageView):
    template_name = 'pages/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Dashboard'
        context['user'] = self.request.user
        return context
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ TemplateView:

```python
# pages/views.py
from django.views.generic import TemplateView
from django.contrib.auth.mixins import LoginRequiredMixin
from courses.models import Course
from accounts.models import Student

class HomeView(TemplateView):
    """Skillion Home Page"""
    template_name = 'pages/home.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Skillion - Learn Anything'
        context['featured_courses'] = Course.objects.filter(is_featured=True)[:6]
        context['popular_courses'] = Course.objects.filter(is_active=True).order_by('-enrollment_count')[:6]
        context['total_courses'] = Course.objects.filter(is_active=True).count()
        context['total_students'] = Student.objects.count()
        return context

class AboutView(TemplateView):
    """Skillion About Page"""
    template_name = 'pages/about.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'About Skillion'
        context['mission'] = 'Empowering learners worldwide'
        context['team'] = [
            {'name': 'John Doe', 'role': 'CEO', 'image': 'ceo.jpg'},
            {'name': 'Jane Smith', 'role': 'CTO', 'image': 'cto.jpg'},
        ]
        return context

class ContactView(TemplateView):
    """Skillion Contact Page"""
    template_name = 'pages/contact.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Contact Skillion'
        context['address'] = '123 Learning Street, Dhaka'
        context['phone'] = '+880 1234 567890'
        context['email'] = 'info@skillion.com'
        return context

class DashboardView(LoginRequiredMixin, TemplateView):
    """Skillion User Dashboard"""
    template_name = 'pages/dashboard.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Dashboard'
        context['enrolled_courses'] = Course.objects.filter(
            enrollment__student=self.request.user.student
        )
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: TemplateView কী?

উত্তর: TemplateView হলো Django-র একটি Class-Based View যা একটি Template রেন্ডার করে এবং HTTP Response রিটার্ন করে। এটি সহজ পেজ (Home, About, Contact) দেখানোর জন্য ব্যবহার করা হয়।

---

প্রশ্ন ২: template_name কী কাজ করে?

উত্তর: template_name Attribute বলে কোন Template রেন্ডার করতে হবে। এটি Class-এ সেট করতে হয়।

---

প্রশ্ন ৩: get_context_data() কী করে?

উত্তর: get_context_data() Template-এ পাঠানোর জন্য Context Dictionary তৈরি করে। এটি Override করে অতিরিক্ত ডেটা যোগ করা যায়।

---

প্রশ্ন ৪: as_view() কী করে?

উত্তর: as_view() Class Method CBV-কে View ফাংশনে রূপান্তর করে। এটি URL Dispatcher-এ ব্যবহারের জন্য দরকার।

---

প্রশ্ন ৫: extra_context কী?

উত্তর: extra_context হলো as_view()-এ পাঠানোর একটি Dictionary যা View-এ অতিরিক্ত Context যোগ করে।

---

প্রশ্ন ৬: dispatch() Method কী করে?

উত্তর: dispatch() Method Request Method অনুযায়ী appropriate Method (get, post) কল করে। এটি Override করে Request-এর আগে বা পরে কাজ করা যায়।

---

প্রশ্ন ৭: TemplateView-তে কীভাবে URL Parameter নেবেন?

উত্তর: self.kwargs থেকে URL Parameter নেওয়া যায়। যেমন: self.kwargs.get('user_id')।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 42 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৪৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই