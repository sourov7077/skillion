অধ্যায় ৬০: Template Context

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Template Include সম্পর্কে বিস্তারিত জানলাম। এখন Template Context (টেমপ্লেট কনটেক্সট) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Template Context হলো View থেকে Template-এ ডেটা পাঠানোর মাধ্যম। এটি Django Template System-এর হৃদয়—Context ছাড়া Template ডাইনামিক হতে পারে না। এই অধ্যায়ে আমরা Template Context-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Context কী এবং কেন এটি দরকার
• Context Dictionary
• Context Processors
• RequestContext
• ContextMixin
• get_context_data()
• Extra Context
• Context Variable Lookup
• Context Scope
• Context-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬০.১ Context কী?

৬০.১.১ Context-এর সংজ্ঞা

Context (কনটেক্সট) হলো Django Template-এ ডেটা পাঠানোর (Data Passing) মাধ্যম। এটি একটি Dictionary (ডিকশনারি) যা View থেকে Template-এ Variable হিসেবে পাঠানো হয়।

সহজ ভাষায়: Context হলো ডেটার ব্যাগ (Bag of Data)—View যা কিছু ডেটা Template-এ পাঠাতে চায়, সব Context-এর মাধ্যমে পাঠায়।

৬০.১.2 Context-এর সাদৃশ্য (Analogy)

Context বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি ডাকবাক্স (Mailbox) এর মাধ্যমে চিঠি পাঠান। আপনি চিঠিতে যা লেখেন, তা প্রাপক পড়ে। Context হলো সেই ডাকবাক্স—View ডেটা Context-এ রাখে, Template তা পড়ে।

Context ঠিক তেমনই—এটি View এবং Template-এর মধ্যে ডেটা আদান-প্রদানের মাধ্যম।

৬০.১.3 Context-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Dictionary-based Python Dictionary ব্যবহার করে
Dynamic যেকোনো ডেটা পাঠানো যায়
Flexible String, Integer, List, Object সব পাঠানো যায়
Extensible Context Processors দিয়ে বাড়ানো যায়

৬০.১.4 Context Flow

```
View → Context Dictionary → Template → HTML
```

1. View Context Dictionary তৈরি করে
2. Template Context-এর Key-গুলো Variable হিসেবে পায়
3. Template Engine Variable-এর মান বসায়
4. HTML তৈরি হয়

---

৬০.2 Context Dictionary

৬০.২.১ Basic Context

```python
# views.py
def home(request):
    context = {
        'title': 'Home Page',
        'user': request.user,
        'posts': Post.objects.all(),
        'is_authenticated': request.user.is_authenticated,
        'year': 2024,
        'site_name': 'MySite',
        'categories': Category.objects.all()
    }
    return render(request, 'home.html', context)
```

```html
<!-- home.html -->
<h1>{{ title }}</h1>
<p>Welcome, {{ user.username }}</p>
<p>Authenticated: {{ is_authenticated }}</p>
<p>Year: {{ year }}</p>
<p>Site: {{ site_name }}</p>

<ul>
    {% for category in categories %}
        <li>{{ category.name }}</li>
    {% endfor %}
</ul>

<ul>
    {% for post in posts %}
        <li>{{ post.title }}</li>
    {% endfor %}
</ul>
```

৬০.২.2 Context Dictionary-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: context = {'title': 'Home Page'}
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template-এ পাঠানোর জন্য Context Dictionary তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
title Key-তে 'Home Page' Value সংরক্ষণ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Template-এ কোনো ডেটা পাঠানো যেত না।

───────────
Word 1: context
━━━━━━━━━━━━━━━━
অর্থ: Context Variable
উদ্দেশ্য: Context Dictionary সংরক্ষণের জন্য
Type: Dictionary (dict)

───────────
Word 2: =
━━━━━━━━━━━━━━━
অর্থ: অ্যাসাইনমেন্ট অপারেটর

───────────
Word 3: {'title': 'Home Page'}
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Data
উদ্দেশ্য: Template-এ Variable হিসেবে পাঠানোর জন্য
Syntax: 'key': value

───────────
Line: return render(request, 'home.html', context)
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context সহ Template রেন্ডার করার জন্য।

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
অর্থ: Template Name
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে

───────────
Word 4: context
━━━━━━━━━━━━━━━━
অর্থ: Context Dictionary
উদ্দেশ্য: Template-এ ডেটা পাঠানোর জন্য

৬০.২.3 Complex Context

```python
# views.py
def blog_detail(request, slug):
    post = get_object_or_404(Post, slug=slug)
    
    context = {
        'post': post,
        'title': post.title,
        'author': post.author,
        'content': post.content,
        'created_at': post.created_at,
        'updated_at': post.updated_at,
        'category': post.category,
        'tags': post.tags.all(),
        'comments': post.comments.filter(is_approved=True),
        'comment_count': post.comments.count(),
        'related_posts': Post.objects.filter(
            category=post.category
        ).exclude(id=post.id)[:5],
        'previous_post': Post.objects.filter(
            created_at__lt=post.created_at
        ).first(),
        'next_post': Post.objects.filter(
            created_at__gt=post.created_at
        ).first(),
        'is_authenticated': request.user.is_authenticated,
        'user': request.user,
        'categories': Category.objects.all(),
        'site_name': 'My Blog',
        'year': datetime.now().year,
    }
    
    return render(request, 'blog/detail.html', context)
```

---

৬০.3 Context Processors

৬০.৩.১ Context Processor কী?

Context Processor হলো একটি ফাংশন যা প্রতিটি Request-এর জন্য Context-এ অটোমেটিক ডেটা যোগ করে।

```python
# context_processors.py
def site_info(request):
    return {
        'site_name': 'MySite',
        'site_description': 'Welcome to MySite',
        'year': datetime.now().year,
    }

def categories(request):
    from myapp.models import Category
    return {
        'categories': Category.objects.all(),
    }

def user_info(request):
    if request.user.is_authenticated:
        return {
            'user_name': request.user.get_full_name(),
            'user_email': request.user.email,
            'user_role': request.user.role,
        }
    return {}
```

৬০.৩.2 Context Processor Configuration

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'OPTIONS': {
            'context_processors': [
                # Built-in
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
                # Custom
                'myapp.context_processors.site_info',
                'myapp.context_processors.categories',
                'myapp.context_processors.user_info',
            ],
        },
    },
]
```

৬০.৩.3 Built-in Context Processors

Context Processor Variables
debug debug, sql_queries
request request
auth user, perms
messages messages

৬০.৩.4 Context Processor-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def site_info(request):
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context Processor তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
প্রতিটি Request-এর জন্য Context-এ Site Information যোগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Site Information প্রতিটি View-এ আলাদা করে যোগ করতে হতো।

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন
উদ্দেশ্য: Context Processor Function তৈরি করার জন্য

───────────
Word 2: site_info
━━━━━━━━━━━━━━━━━
অর্থ: Processor Name
উদ্দেশ্য: Context Processor শনাক্ত করার জন্য

───────────
Word 3: request
━━━━━━━━━━━━━━━━
অর্থ: HTTP Request
উদ্দেশ্য: বর্তমান Request অ্যাক্সেস করার জন্য

───────────
Line: return {'site_name': 'MySite'}
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context-এ Data যোগ করার জন্য।

───────────
Line: 'myapp.context_processors.site_info'
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Settings-এ Context Processor যোগ করার জন্য।

───────────
Line: 'django.template.context_processors.debug'
────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Debug তথ্য Context-এ যোগ করে।

───────────
Line: 'django.template.context_processors.request'
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Request Object Context-এ যোগ করে।

───────────
Line: 'django.contrib.auth.context_processors.auth'
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User এবং Permission Context-এ যোগ করে。

───────────
Line: 'django.contrib.messages.context_processors.messages'
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Messages Context-এ যোগ করে।

---

৬০.4 RequestContext

৬০.৪.১ RequestContext কী?

RequestContext হলো Context-এর একটি বিশেষ সংস্করণ যা Context Processors স্বয়ংক্রিয়ভাবে যোগ করে।

```python
# Using RequestContext (automatic with render())
def my_view(request):
    context = {
        'title': 'My Page',
    }
    return render(request, 'my_page.html', context)
    # render() automatically uses RequestContext

# Manual RequestContext (not needed usually)
from django.template import RequestContext

def my_view(request):
    context = RequestContext(request, {
        'title': 'My Page',
    })
    return render(request, 'my_page.html', context)
```

৬০.৪.2 RequestContext-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: return render(request, 'my_page.html', context)
──────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template রেন্ডার করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
render() স্বয়ংক্রিয়ভাবে RequestContext ব্যবহার করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Context Processors কাজ করত না।

───────────
Word 1: render
━━━━━━━━━━━━━━━━
অর্থ: Template রেন্ডার করা
উদ্দেশ্য: Template-এ Context প্রয়োগ করে HttpResponse তৈরি করে

───────────
Line: from django.template import RequestContext
────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
RequestContext ইম্পোর্ট করার জন্য।

───────────
Word 1: RequestContext
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Request Context
উদ্দেশ্য: Context Processors সহ Context তৈরি করার জন্য

---

৬০.5 ContextMixin

৬০.৫.১ ContextMixin কী?

ContextMixin Class-Based View-এ get_context_data() Method সরবরাহ করে।

```python
from django.views.generic.base import ContextMixin

class SiteInfoMixin(ContextMixin):
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['site_name'] = 'MySite'
        context['year'] = datetime.now().year
        return context

class CategoriesMixin(ContextMixin):
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['categories'] = Category.objects.all()
        return context

class HomeView(SiteInfoMixin, CategoriesMixin, TemplateView):
    template_name = 'home.html'
```

৬০.৫.2 ContextMixin-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.views.generic.base import ContextMixin
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
ContextMixin ইম্পোর্ট করার জন্য।

───────────
Word 1: ContextMixin
━━━━━━━━━━━━━━━━━━━
অর্থ: Context Mixin
উদ্দেশ্য: Context-এ Data যোগ করার জন্য

───────────
Line: class SiteInfoMixin(ContextMixin):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Context Mixin তৈরি করার জন্য。

───────────
**Line: def get_context_data(self, kwargs):
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context Data তৈরি করার জন্য।

───────────
Line: context = super().get_context_data(kwargs)**
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Class-এর Context পেতে।

───────────
Line: context['site_name'] = 'MySite'
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context-এ Data যোগ করার জন্য。

───────────
Line: return context
──────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context রিটার্ন করার জন্য।

---

৬০.6 get_context_data()

৬০.৬.১ get_context_data() Method

```python
from django.views.generic import TemplateView, ListView, DetailView

class HomeView(TemplateView):
    template_name = 'home.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Simple data
        context['title'] = 'Home Page'
        context['welcome'] = 'Welcome to our site!'
        context['year'] = datetime.now().year
        
        # List data
        context['featured_posts'] = Post.objects.filter(is_featured=True)[:3]
        context['latest_posts'] = Post.objects.filter(is_published=True)[:5]
        
        # Object data
        context['user'] = self.request.user
        context['is_authenticated'] = self.request.user.is_authenticated
        
        # Query parameters
        context['search'] = self.request.GET.get('search', '')
        context['category'] = self.request.GET.get('category')
        
        return context

class PostListView(ListView):
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
    paginate_by = 10
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        
        # Extra data
        context['title'] = 'Blog Posts'
        context['categories'] = Category.objects.all()
        context['tags'] = Tag.objects.all()
        context['total_posts'] = self.get_queryset().count()
        
        # Current filters
        context['current_category'] = self.request.GET.get('category')
        context['current_tag'] = self.request.GET.get('tag')
        context['search'] = self.request.GET.get('search', '')
        
        return context
```

৬০.৬.2 get_context_data()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def get_context_data(self, kwargs):
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context Data তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
Context Dictionary তৈরি করে যা Template-এ Variable হিসেবে পাওয়া যায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
শুধু Default Context পাওয়া যেত।

───────────
Word 1: get_context_data
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Data তৈরি করা
উদ্দেশ্য: Template-এ পাঠানোর জন্য Context তৈরি করার জন্য

───────────
Line: context = super().get_context_data(kwargs)**
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Class-এর Context পেতে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Parent Class-এর Context হারিয়ে যেত।

───────────
Line: context['title'] = 'Home Page'
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context-এ Data যোগ করার জন্য।

───────────
Line: context['featured_posts'] = Post.objects.filter(is_featured=True)[:3]
───────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Queryset থেকে Data যোগ করার জন্য।

───────────
Line: context['search'] = self.request.GET.get('search', '')
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Query Parameter থেকে Data যোগ করার জন্য。

───────────
Line: return context
──────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context রিটার্ন করার জন্য।

---

৬০.7 Extra Context

৬০.৭.१ Extra Context in as_view()

```python
# urls.py
urlpatterns = [
    path('about/', AboutView.as_view(extra_context={'title': 'About Us', 'year': 2024}), name='about'),
    path('contact/', ContactView.as_view(extra_context={'title': 'Contact Us', 'email': 'info@example.com'}), name='contact'),
]

# views.py
class AboutView(TemplateView):
    template_name = 'about.html'
    # extra_context will be added automatically

class ContactView(TemplateView):
    template_name = 'contact.html'
    # extra_context will be added automatically
```

৬০.৭.२ Extra Context in Class

```python
class HomeView(TemplateView):
    template_name = 'home.html'
    extra_context = {
        'title': 'Home Page',
        'welcome': 'Welcome to our site!',
        'year': 2024,
    }
```

৬০.৭.৩ Extra Context-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('about/', AboutView.as_view(extra_context={'title': 'About Us'}), name='about')
─────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
as_view() এর মাধ্যমে Extra Context যোগ করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
View-এ অতিরিক্ত Context যোগ করে।

───────────
Word 1: extra_context
━━━━━━━━━━━━━━━━━━━━━
অর্থ: অতিরিক্ত Context
উদ্দেশ্য: View-এ অতিরিক্ত Context যোগ করার জন্য
Type: Dictionary (dict)

───────────
Line: extra_context = {'title': 'Home Page', 'welcome': 'Welcome'}
──────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Class Level-এ Extra Context যোগ করার জন্য।

───────────
Word 1: extra_context
━━━━━━━━━━━━━━━━━━━━━
অর্থ: অতিরিক্ত Context
উদ্দেশ্য: Class Level-এ Context যোগ করার জন্য

---

৬০.8 Context Variable Lookup

৬০.৮.১ Lookup Order

```
1. Dictionary lookup (dict['key'])
2. Attribute lookup (obj.attribute)
3. List-index lookup (list[index])
4. Method call (obj.method())
5. Fallback to empty string
```

৬০.৮.২ Lookup Examples

```html
<!-- Dictionary lookup -->
{{ user.name }}          <!-- user['name'] -->

<!-- Attribute lookup -->
{{ user.email }}         <!-- user.email -->

<!-- List-index lookup -->
{{ items.0 }}            <!-- items[0] -->

<!-- Method call -->
{{ user.get_full_name }} <!-- user.get_full_name() -->

<!-- Chained lookup -->
{{ user.profile.bio }}   <!-- user.profile.bio -->
{{ post.author.email }}  <!-- post.author.email -->
{{ items.0.title }}      <!-- items[0].title -->
```

৬০.৮.৩ Context Variable-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {{ user.name }}
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Context থেকে user.name দেখানোর জন্য।

⚙️ **এই লাইন কী করে (What this line does):)

1. user খোঁজে (Context Dictionary)
2. user-এর name Attribute খোঁজে
3. মান বসায়

───────────
Word 1: user.name
━━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: Context Variable নির্দেশ করে

───────────
Line: {{ items.0 }}
───────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
List-এর প্রথম আইটেম দেখানোর জন্য。

───────────
Word 1: items.0
━━━━━━━━━━━━━━━━
অর্থ: List Index
উদ্দেশ্য: List থেকে Index দিয়ে Value নেওয়ার জন্য

───────────
Line: {{ user.get_full_name }}
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Method Call দেখানোর জন্য。

───────────
Word 1: user.get_full_name
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Method Call
উদ্দেশ্য: Object-এর Method কল করার জন্য

---

৬০.9 Context Scope

৬০.৯.১ Global Context

```html
<!-- Available in all templates (from context processors) -->
{{ request }}
{{ user }}
{{ perms }}
{{ messages }}
{{ debug }}
{{ sql_queries }}
```

৬০.৯.২ Local Context

```html
<!-- for loop variables -->
{% for item in items %}
    {{ forloop.counter }}
    {{ forloop.first }}
    {{ forloop.last }}
{% endfor %}

<!-- with tag -->
{% with total=items|length %}
    {{ total }}
{% endwith %}

<!-- cycle -->
{% for item in items %}
    {% cycle 'odd' 'even' as row_class %}
    {{ row_class }}
{% endfor %}
```

৬০.৯.३ Block Context

```html
<!-- Base Template -->
{% block title %}My Site{% endblock %}

<!-- Child Template -->
{% block title %}
    {{ page_title }} - {{ block.super }}
{% endblock %}
```

---

৬০.10 Context-এর ব্যবহারিক উদাহরণ

৬০.১০.१ Complete Blog View with Context

```python
# views.py
def blog_home(request):
    context = {
        'title': 'Blog Home',
        'featured_posts': Post.objects.filter(is_featured=True)[:3],
        'latest_posts': Post.objects.filter(is_published=True).order_by('-created_at')[:5],
        'categories': Category.objects.all(),
        'tags': Tag.objects.all(),
        'recent_comments': Comment.objects.filter(is_approved=True)[:5],
        'archive': Post.objects.filter(is_published=True).dates('created_at', 'month', order='DESC')[:12],
    }
    return render(request, 'blog/home.html', context)

def blog_list(request):
    posts = Post.objects.filter(is_published=True).order_by('-created_at')
    
    # Filtering
    category = request.GET.get('category')
    if category:
        posts = posts.filter(category__slug=category)
    
    tag = request.GET.get('tag')
    if tag:
        posts = posts.filter(tags__slug=tag)
    
    search = request.GET.get('search')
    if search:
        posts = posts.filter(
            Q(title__icontains=search) |
            Q(content__icontains=search)
        )
    
    # Pagination
    paginator = Paginator(posts, 10)
    page = request.GET.get('page')
    posts = paginator.get_page(page)
    
    context = {
        'title': 'Blog Posts',
        'posts': posts,
        'categories': Category.objects.all(),
        'tags': Tag.objects.all(),
        'current_category': category,
        'current_tag': tag,
        'search': search,
        'total_posts': posts.count(),
    }
    return render(request, 'blog/list.html', context)

def blog_detail(request, slug):
    post = get_object_or_404(Post, slug=slug, is_published=True)
    
    # View count
    post.views += 1
    post.save()
    
    context = {
        'post': post,
        'title': post.title,
        'author': post.author,
        'content': post.content,
        'category': post.category,
        'tags': post.tags.all(),
        'comments': post.comments.filter(is_approved=True),
        'comment_count': post.comments.count(),
        'related_posts': Post.objects.filter(
            category=post.category,
            is_published=True
        ).exclude(id=post.id)[:5],
        'previous_post': Post.objects.filter(
            created_at__lt=post.created_at,
            is_published=True
        ).order_by('-created_at').first(),
        'next_post': Post.objects.filter(
            created_at__gt=post.created_at,
            is_published=True
        ).order_by('created_at').first(),
        'categories': Category.objects.all(),
        'tags': Tag.objects.all(),
        'is_authenticated': request.user.is_authenticated,
        'user': request.user,
        'comment_form': CommentForm(),
    }
    return render(request, 'blog/detail.html', context)
```

---

───────────

📝 সারাংশ (Summary)

· Context View থেকে Template-এ ডেটা পাঠানোর মাধ্যম
· Context Dictionary Python Dictionary যা Variable হিসেবে পাঠায়
· Context Processors প্রতিটি Request-এ স্বয়ংক্রিয় Context যোগ করে
· RequestContext Context Processors সহ Context
· ContextMixin get_context_data() Method সরবরাহ করে
· get_context_data() Context Data তৈরি করে
· extra_context as_view() বা Class-এ Extra Context যোগ করে
· Variable Lookup Dictionary → Attribute → List Index → Method → Fallback

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Context Dictionary ভুল Key সঠিক Key ব্যবহার করুন
Context Processor Settings ভুল TEMPLATES-এ যোগ করুন
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
Variable Lookup ভুল সঠিক পদ্ধতি মেনে চলুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Context Processors ব্যবহার করুন: Common Data-এর জন্য।

```python
def site_info(request):
    return {'site_name': 'MySite', 'year': datetime.now().year}
```

২. get_context_data() ব্যবহার করুন: CBV-তে Context যোগ করতে।

```python
def get_context_data(self, **kwargs):
    context = super().get_context_data(**kwargs)
    context['extra'] = 'Extra Data'
    return context
```

৩. extra_context ব্যবহার করুন: Small Context-এর জন্য।

```python
path('about/', AboutView.as_view(extra_context={'title': 'About'}), name='about')
```

---

🏋️ ব্যায়াম (Exercises)

১. Context Dictionary তৈরি করে Template-এ পাঠান।

২. Context Processor তৈরি করুন যা Site Name যোগ করে।

৩. get_context_data() ব্যবহার করে Context যোগ করুন।

৪. extra_context ব্যবহার করে Context যোগ করুন।

৫. Variable Lookup ব্যবহার করে Context Variable অ্যাক্সেস করুন।

---

🛠️ মिनি প্রজেক্ট (Mini Project)

প্রজেক্ট: Context Demo

```python
# context_processors.py
from datetime import datetime
from myapp.models import Category

def site_info(request):
    return {
        'site_name': 'MySite',
        'site_description': 'Welcome to MySite',
        'year': datetime.now().year,
    }

def categories(request):
    return {
        'categories': Category.objects.all(),
    }

# views.py
from django.shortcuts import render
from .models import Post

def home(request):
    context = {
        'title': 'Home Page',
        'featured_posts': Post.objects.filter(is_featured=True)[:3],
        'latest_posts': Post.objects.filter(is_published=True)[:5],
        'user': request.user,
        'is_authenticated': request.user.is_authenticated,
        'search': request.GET.get('search', ''),
    }
    return render(request, 'home.html', context)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Context:

```python
# context_processors.py
from courses.models import Category

def site_info(request):
    return {
        'site_name': 'Skillion',
        'site_description': 'Empowering learners worldwide',
        'year': datetime.now().year,
    }

def categories(request):
    return {
        'categories': Category.objects.all(),
    }

# views.py
class CourseListView(ListView):
    model = Course
    template_name = 'courses/list.html'
    context_object_name = 'courses'
    paginate_by = 12
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'All Courses'
        context['search'] = self.request.GET.get('search', '')
        context['current_category'] = self.request.GET.get('category')
        context['current_sort'] = self.request.GET.get('sort')
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Context কী?

উত্তর: Context হলো View থেকে Template-এ ডেটা পাঠানোর মাধ্যম। এটি একটি Python Dictionary যা Template-এ Variable হিসেবে পাওয়া যায়।

---

প্রশ্ন ২: Context Processor কী?

উত্তর: Context Processor হলো একটি ফাংশন যা প্রতিটি Request-এর জন্য Context-এ স্বয়ংক্রিয় ডেটা যোগ করে। Settings-এ কনফিগার করতে হয়।

---

প্রশ্ন ৩: get_context_data() কী?

উত্তর: get_context_data() হলো CBV-তে Context তৈরি করার Method। এটি Override করে অতিরিক্ত ডেটা যোগ করা যায়।

---

প্রশ্ন ৪: extra_context কী?

উত্তর: extra_context হলো as_view() বা Class-এ Extra Context যোগ করার উপায়। এটি Dictionary আকারে দেওয়া হয়।

---

প্রশ্ন ৫: Variable Lookup Order কী?

উত্তর: Dictionary → Attribute → List Index → Method → Fallback।

---

প্রশ্ন ৬: RequestContext কী?

উত্তর: RequestContext হলো Context Processors সহ Context। render() স্বয়ংক্রিয়ভাবে RequestContext ব্যবহার করে।

---

প্রশ্ন ৭: ContextMixin কী?

উত্তর: ContextMixin হলো Class-Based View-এ get_context_data() Method সরবরাহকারী Mixin।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬০ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 60 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬১-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই