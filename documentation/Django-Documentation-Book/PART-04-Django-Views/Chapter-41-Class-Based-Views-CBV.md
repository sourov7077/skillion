অধ্যায় ৪১: Class-Based Views (CBVs)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Function-Based Views (FBVs) সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Class-Based Views (CBVs) সম্পর্কে বিস্তারিত জানবো। CBVs হলো Django-র একটি শক্তিশালী এবং উন্নত View তৈরি করার পদ্ধতি। এটি Python ক্লাস ব্যবহার করে Views তৈরি করে, যা কোডকে আরও পুনরায় ব্যবহারযোগ্য, সংগঠিত, এবং এক্সটেনসিবল করে। এই অধ্যায়ে আমরা CBVs-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Class-Based View কী এবং কেন এটি দরকার
• CBV-এর মৌলিক কাঠামো
• View ক্লাস
• TemplateView
• RedirectView
• ListView
• DetailView
• CreateView
• UpdateView
• DeleteView
• FormView
• CBV-তে Mixins
• CBV-তে Decorators
• CBV-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪১.১ Class-Based View কী?

৪১.১.১ CBV-এর সংজ্ঞা

Class-Based View (CBV) হলো একটি Python ক্লাস যা django.views.View থেকে Inheritance নেয় এবং HTTP Request প্রসেস করে HTTP Response রিটার্ন করে। CBV ফাংশন-ভিত্তিক View-এর চেয়ে বেশি সংগঠিত, পুনরায় ব্যবহারযোগ্য, এবং এক্সটেনসিবল।

সহজ ভাষায়: CBV হলো একটি ক্লাস যা View-এর কাজ করে। এটি ফাংশনের চেয়ে বেশি ফিচার-rich এবং জটিল View-এর জন্য ভালো।

৪১.১.2 CBV-এর সাদৃশ্য (Analogy)

CBV বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বড় রেস্তোরাঁ চালান। প্রতিটি কাজের জন্য আলাদা আলাদা কর্মী আছে—কেউ অর্ডার নেয়, কেউ রান্না করে, কেউ পরিবেশন করে। প্রতিটি কর্মী একটি নির্দিষ্ট কাজের জন্য বিশেষজ্ঞ।

CBV ঠিক তেমনই—প্রতিটি View একটি নির্দিষ্ট কাজের জন্য ডিজাইন করা হয়েছে (ListView, DetailView, CreateView, ইত্যাদি)।

৪১.১.3 CBV-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
পুনরায় ব্যবহারযোগ্য Inheritance এবং Mixins দিয়ে কোড পুনরায় ব্যবহার করা যায়
সংগঠিত সম্পর্কিত কোড একসাথে থাকে
এক্সটেনসিবল সহজে নতুন ফিচার যোগ করা যায়
DRY কম কোডে বেশি কাজ
Built-in Methods get(), post(), dispatch() ইত্যাদি

৪১.১.4 FBV vs CBV

দিক FBV CBV
Structure Function Class
Complexity সহজ জটিল
Reusability কম বেশি
DRY কম বেশি
Built-in Features কম বেশি
Learning Curve সহজ মাঝারি
Use Case ছোট View জটিল View

---

৪১.2 CBV-এর মৌলিক কাঠামো

৪১.২.১ View ক্লাস

```python
# views.py
from django.http import HttpResponse
from django.views import View

class HelloWorldView(View):
    """
    একটি সহজ CBV যা "Hello, World!" রিটার্ন করে।
    """
    def get(self, request):
        """
        GET Request প্রসেস করে।
        """
        return HttpResponse("Hello, World!")

# urls.py
from django.urls import path
from .views import HelloWorldView

urlpatterns = [
    path('hello/', HelloWorldView.as_view(), name='hello'),
]
```

৪১.২.2 CBV-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.http import HttpResponse
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
HTTP Response তৈরি করার জন্য HttpResponse ক্লাস ইম্পোর্ট করার জন্য।

───────────
Line 2: from django.views import View
──────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Base View ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views মডিউল থেকে View ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
CBV তৈরি করা যেত না।

🧠 Internal Django Behaviour:
View ক্লাস হলো সব CBV-এর Base Class। এটি dispatch() মেথড ইমপ্লিমেন্ট করে যা HTTP Method অনুযায়ী appropriate মেথড কল করে।

───────────
Word 1: django.views
━━━━━━━━━━━━━━━━━━━
অর্থ: Django Views Module
উদ্দেশ্য: View-সম্পর্কিত ক্লাস ধারণ করে

───────────
Word 2: import View
━━━━━━━━━━━━━━━━━━━
অর্থ: View ক্লাস
উদ্দেশ্য: CBV তৈরি করার জন্য Base Class

───────────
Lines 4-11: class HelloWorldView(View):
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি CBV তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
HelloWorldView নামে একটি Class তৈরি করে যা View থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
CBV থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য
Grammar: class ClassName(ParentClass):

───────────
Word 2: HelloWorldView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে View

───────────
Word 3: (View)
━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: View থেকে Inheritance নেওয়ার জন্য

───────────
Lines 5-8: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Class-এর ডকুমেন্টেশন।

───────────
Line 9: def get(self, request):
──────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
GET Request প্রসেস করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
get() মেথড ডিফাইন করে যা GET Request handle করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
GET Request হ্যান্ডেল করা যেত না।

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন
উদ্দেশ্য: Method তৈরি করার জন্য

───────────
Word 2: get
━━━━━━━━━━━━━━
অর্থ: GET Method
উদ্দেশ্য: GET Request হ্যান্ডেল করার জন্য
Grammar: Method Name HTTP Method-এর নাম (get, post, put, delete)

───────────
Word 3: self
━━━━━━━━━━━━━━━
অর্থ: নিজেকে নির্দেশ করে
উদ্দেশ্য: বর্তমান Object-কে রেফারেন্স করার জন্য

───────────
Word 4: request
━━━━━━━━━━━━━━━━
অর্থ: HTTP Request
উদ্দেশ্য: Request অবজেক্ট গ্রহণ করার জন্য

───────────
Line 10: return HttpResponse("Hello, World!")
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Response রিটার্ন করার জন্য।

───────────
Line 16: path('hello/', HelloWorldView.as_view(), name='hello')
───────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
CBV URL-এ ম্যাপ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
as_view() মেথড কল করে Class-কে View ফাংশনে রূপান্তর করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
URL-এ View ম্যাপ করা যেত না।

───────────
Word 1: HelloWorldView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য
Grammar: ClassName.as_view()

---

৪১.3 TemplateView

৪১.৩.১ TemplateView-এর সংজ্ঞা

TemplateView হলো একটি CBV যা সরাসরি Template রেন্ডার করে। এটি django.views.generic.TemplateView থেকে Inheritance নেয়।

```python
from django.views.generic import TemplateView

class HomeView(TemplateView):
    """
    হোমপেজ View।
    """
    template_name = 'home.html'
    
    def get_context_data(self, **kwargs):
        """
        Template-এ পাঠানোর জন্য Context তৈরি করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = 'Home Page'
        context['welcome'] = 'Welcome to our site!'
        return context

# urls.py
urlpatterns = [
    path('', HomeView.as_view(), name='home'),
]
```

৪১.৩.2 TemplateView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import TemplateView
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
TemplateView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে TemplateView ক্লাস ইম্পোর্ট করে।

───────────
Word 1: django.views.generic
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Generic Views
উদ্দেশ্য: Generic CBVs ধারণ করে

───────────
Word 2: TemplateView
━━━━━━━━━━━━━━━━━━━
অর্থ: Template View
উদ্দেশ্য: Template রেন্ডার করার জন্য

───────────
Lines 3-6: class HomeView(TemplateView):
─────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
TemplateView থেকে Inheritance নিয়ে HomeView তৈরি করার জন্য।

───────────
Line 4: template_name = 'home.html'
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
template_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
TemplateView জানত না কোন Template রেন্ডার করতে হবে।

───────────
Word 1: template_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template-এর নাম
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)

───────────
**Lines 7-12: def get_context_data(self, kwargs):
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ পাঠানোর জন্য Context তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Context Dictionary তৈরি করে যা Template-এ Variable হিসেবে পাওয়া যায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template-এ কোনো ডেটা পাঠানো যেত না।

───────────
Word 1: get_context_data
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Data তৈরি করা
উদ্দেশ্য: Template-এ পাঠানোর জন্য Context তৈরি করার জন্য

───────────
**Word 2: kwargs
━━━━━━━━━━━━━━━━
অর্থ: Keyword Arguments
উদ্দেশ্য: অতিরিক্ত প্যারামিটার গ্রহণ করার জন্য

───────────
Line 9: context = super().get_context_data(kwargs)**
─────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Context পেতে।

⚙️ এই লাইন কী করে (What this line does):
super() দিয়ে Parent Class-এর get_context_data() কল করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Parent Class-এর Context হারিয়ে যেত।

───────────
Word 1: super()
━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: Parent Class-এর Methods কল করার জন্য

───────────
Lines 10-11: context['title'] = ...
──────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context-এ নতুন ডেটা যোগ করার জন্য।

───────────
Line 12: return context
──────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context রিটার্ন করার জন্য।

───────────
Line 17: path('', HomeView.as_view(), name='home')
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

---

৪১.4 RedirectView

৪১.৪.১ RedirectView-এর সংজ্ঞা

RedirectView হলো একটি CBV যা অন্য URL-এ Redirect করে।

```python
from django.views.generic import RedirectView

class OldBlogRedirectView(RedirectView):
    """
    পুরোনো Blog URL থেকে নতুন URL-এ Redirect করে।
    """
    permanent = True  # 301 Redirect
    url = '/blog/'
    
    # অথবা pattern_name ব্যবহার
    # pattern_name = 'blog_list'

class DynamicRedirectView(RedirectView):
    """
    Dynamic Redirect.
    """
    permanent = False  # 302 Redirect
    
    def get_redirect_url(self, *args, **kwargs):
        """
        Redirect URL তৈরি করে।
        """
        post_id = kwargs.get('post_id')
        return f'/blog/{post_id}/'

# urls.py
urlpatterns = [
    path('old-blog/', OldBlogRedirectView.as_view(), name='old_blog'),
    path('redirect/<int:post_id>/', DynamicRedirectView.as_view(), name='dynamic_redirect'),
]
```

---

৪১.5 ListView

৪১.৫.১ ListView-এর সংজ্ঞা

ListView হলো একটি CBV যা Model থেকে অবজেক্টের লিস্ট (List) দেখায়।

```python
from django.views.generic import ListView
from .models import Post

class PostListView(ListView):
    """
    Blog Post List View.
    """
    model = Post
    template_name = 'blog/post_list.html'
    context_object_name = 'posts'
    paginate_by = 10
    ordering = ['-created_at']
    
    def get_queryset(self):
        """
        Queryset কাস্টমাইজ করে।
        """
        queryset = super().get_queryset()
        queryset = queryset.filter(is_published=True)
        return queryset
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = 'Blog Posts'
        context['total_posts'] = self.get_queryset().count()
        return context

# urls.py
urlpatterns = [
    path('blog/', PostListView.as_view(), name='post_list'),
]
```

৪১.৫.2 ListView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import ListView
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ListView ক্লাস ইম্পোর্ট করার জন্য।

───────────
Word 1: ListView
━━━━━━━━━━━━━━━━━
অর্থ: List View
উদ্দেশ্য: Model থেকে লিস্ট দেখানোর জন্য

───────────
Lines 3-7: class PostListView(ListView):
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ListView থেকে Inheritance নিয়ে PostListView তৈরি করার জন্য।

───────────
Line 4: model = Post
───────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Model ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
model Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ListView জানত না কোন Model থেকে ডেটা আনতে হবে।

───────────
Word 1: model
━━━━━━━━━━━━━━━
অর্থ: Model
উদ্দেশ্য: কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
Type: Model Class

───────────
Line 5: template_name = 'blog/post_list.html'
───────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

───────────
Line 6: context_object_name = 'posts'
─────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ Object List-এর নাম নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
context_object_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template-এ object_list নামে ডেটা পাওয়া যেত।

───────────
Word 1: context_object_name
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Variable Name
উদ্দেশ্য: Template-এ Variable-এর নাম নির্ধারণ করে

───────────
Line 7: paginate_by = 10
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Pagination সেট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
প্রতি পেজে ১০টি আইটেম দেখায়।

───────────
Line 8: ordering = ['-created_at']
─────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Object-এর Ordering নির্ধারণ করার জন্য।

───────────
Lines 10-15: def get_queryset(self):
───────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Queryset কাস্টমাইজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Filter এবং Ordering প্রয়োগ করে।

───────────
Line 12: queryset = super().get_queryset()
─────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Queryset পেতে।

───────────
Line 13: queryset = queryset.filter(is_published=True)
─────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
শুধু প্রকাশিত Post দেখানোর জন্য।

───────────
**Lines 17-22: def get_context_data(self, kwargs):
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context-এ অতিরিক্ত ডেটা যোগ করার জন্য।

───────────
Line 19: context = super().get_context_data(kwargs)**
─────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Context পেতে।

───────────
Line 20: context['title'] = 'Blog Posts'
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Title যোগ করার জন্য।

───────────
Line 21: context['total_posts'] = self.get_queryset().count()
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
মোট Post সংখ্যা যোগ করার জন্য।

---

৪১.6 DetailView

৪১.৬.১ DetailView-এর সংজ্ঞা

DetailView হলো একটি CBV যা Model থেকে একটি নির্দিষ্ট অবজেক্ট (Detail) দেখায়।

```python
from django.views.generic import DetailView
from .models import Post

class PostDetailView(DetailView):
    """
    Blog Post Detail View.
    """
    model = Post
    template_name = 'blog/post_detail.html'
    context_object_name = 'post'
    slug_field = 'slug'
    slug_url_kwarg = 'slug'
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['related_posts'] = Post.objects.filter(
            category=self.object.category
        ).exclude(id=self.object.id)[:5]
        return context

# urls.py
urlpatterns = [
    path('blog/<slug:slug>/', PostDetailView.as_view(), name='post_detail'),
]
```

---

৪১.7 CreateView

৪১.৭.১ CreateView-এর সংজ্ঞা

CreateView হলো একটি CBV যা Model-এ নতুন অবজেক্ট তৈরি করে।

```python
from django.views.generic import CreateView
from django.urls import reverse_lazy
from .models import Post
from .forms import PostForm

class PostCreateView(CreateView):
    """
    Blog Post Create View.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def form_valid(self, form):
        """
        Form Valid হলে অতিরিক্ত কাজ করে।
        """
        form.instance.author = self.request.user
        return super().form_valid(form)
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = 'Create Post'
        return context

# urls.py
urlpatterns = [
    path('blog/create/', PostCreateView.as_view(), name='post_create'),
]
```

৪১.৭.2 CreateView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import CreateView
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
CreateView ক্লাস ইম্পোর্ট করার জন্য।

───────────
Word 1: CreateView
━━━━━━━━━━━━━━━━━━━
অর্থ: Create View
উদ্দেশ্য: নতুন Object তৈরি করার জন্য

───────────
Line 2: from django.urls import reverse_lazy
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Lazy URL Reverse-এর জন্য।

⚙️ এই লাইন কী করে (What this line does):
reverse_lazy ফাংশন ইম্পোর্ট করে যা URL Reverse করে কিন্তু Class Load-এর সময় না, ব্যবহারের সময়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
reverse() ব্যবহার করলে Class Load-এর সময় Error হতো।

───────────
Word 1: reverse_lazy
━━━━━━━━━━━━━━━━━━━
অর্থ: Lazy URL Reverse
উদ্দেশ্য: URL Reverse কিন্তু Lazy Evaluation
Use Case: Class Attributes-এ ব্যবহারের জন্য

───────────
Lines 4-8: class PostCreateView(CreateView):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
CreateView থেকে Inheritance নিয়ে PostCreateView তৈরি করার জন্য।

───────────
Line 5: model = Post
───────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Model ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

───────────
Line 6: form_class = PostForm
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Form ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
model থেকে Auto-generated Form ব্যবহার করত।

───────────
Line 7: template_name = 'blog/post_form.html'
───────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

───────────
Line 8: success_url = reverse_lazy('post_list')
────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করার জন্য।

───────────
Lines 10-15: def form_valid(self, form):
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form Valid হলে অতিরিক্ত কাজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
form.instance.author সেট করে (Current User) এবং Parent Method কল করে।

───────────
Word 1: form_valid
━━━━━━━━━━━━━━━━━━━
অর্থ: Form Valid
উদ্দেশ্য: Form Valid হলে কাজ করার জন্য

───────────
Word 2: form.instance
━━━━━━━━━━━━━━━━━━━
অর্থ: Form-এর Model Instance
উদ্দেশ্য: Model-এ ডেটা সেট করার জন্য

───────────
Line 12: form.instance.author = self.request.user
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Author সেট করার জন্য (Current User)।

───────────
Line 13: return super().form_valid(form)
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর form_valid() কল করে Save এবং Redirect করে।

───────────
**Lines 17-22: def get_context_data(self, kwargs):
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context-এ অতিরিক্ত ডেটা যোগ করার জন্য।

───────────
Line 21: context['title'] = 'Create Post'
─────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Title যোগ করার জন্য।

---

৪১.8 UpdateView

৪১.৮.১ UpdateView-এর সংজ্ঞা

UpdateView হলো একটি CBV যা Model-এ বিদ্যমান অবজেক্ট আপডেট করে।

```python
from django.views.generic import UpdateView
from django.urls import reverse_lazy
from django.contrib.auth.mixins import LoginRequiredMixin
from .models import Post
from .forms import PostForm

class PostUpdateView(LoginRequiredMixin, UpdateView):
    """
    Blog Post Update View.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def get_queryset(self):
        """
        শুধু Author-এর Post আপডেট করার অনুমতি দেয়।
        """
        queryset = super().get_queryset()
        return queryset.filter(author=self.request.user)

# urls.py
urlpatterns = [
    path('blog/<slug:slug>/edit/', PostUpdateView.as_view(), name='post_update'),
]
```

---

৪১.9 DeleteView

৪১.৯.১ DeleteView-এর সংজ্ঞা

DeleteView হলো একটি CBV যা Model থেকে অবজেক্ট ডিলিট করে।

```python
from django.views.generic import DeleteView
from django.urls import reverse_lazy
from django.contrib.auth.mixins import LoginRequiredMixin
from .models import Post

class PostDeleteView(LoginRequiredMixin, DeleteView):
    """
    Blog Post Delete View.
    """
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    success_url = reverse_lazy('post_list')
    context_object_name = 'post'
    
    def get_queryset(self):
        """
        শুধু Author-এর Post ডিলিট করার অনুমতি দেয়।
        """
        queryset = super().get_queryset()
        return queryset.filter(author=self.request.user)

# urls.py
urlpatterns = [
    path('blog/<slug:slug>/delete/', PostDeleteView.as_view(), name='post_delete'),
]
```

---

৪১.10 FormView

৪১.১০.১ FormView-এর সংজ্ঞা

FormView হলো একটি CBV যা Form রেন্ডার করে এবং প্রসেস করে।

```python
from django.views.generic import FormView
from django.urls import reverse_lazy
from django.contrib import messages
from .forms import ContactForm

class ContactView(FormView):
    """
    Contact Form View.
    """
    template_name = 'contact.html'
    form_class = ContactForm
    success_url = reverse_lazy('home')
    
    def form_valid(self, form):
        """
        Form Valid হলে কাজ করে।
        """
        # Form ডেটা প্রসেস
        name = form.cleaned_data['name']
        email = form.cleaned_data['email']
        message = form.cleaned_data['message']
        
        # Email পাঠানো
        send_contact_email(name, email, message)
        
        messages.success(self.request, 'Message sent successfully!')
        return super().form_valid(form)
    
    def form_invalid(self, form):
        """
        Form Invalid হলে কাজ করে।
        """
        messages.error(self.request, 'Please correct the errors below.')
        return super().form_invalid(form)
```

---

৪১.11 CBV-তে Mixins

৪১.১১.১ Mixin কী?

Mixin হলো একটি Class যা পুনরায় ব্যবহারযোগ্য Methods সরবরাহ করে। এটি অন্যান্য Classes-এর সাথে Mix হয়।

```python
from django.contrib.auth.mixins import LoginRequiredMixin, UserPassesTestMixin

class TeacherRequiredMixin(UserPassesTestMixin):
    """
    Teacher Role চেক করে।
    """
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.role == 'teacher'

class CourseCreateView(LoginRequiredMixin, TeacherRequiredMixin, CreateView):
    """
    Course Create View - শুধু Teacher-রা পারবে।
    """
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
```

---

৪১.12 CBV-তে Decorators

৪১.১২.১ Decorators প্রয়োগ

```python
from django.contrib.auth.decorators import login_required
from django.views.decorators.cache import cache_page
from django.utils.decorators import method_decorator

class ProtectedView(TemplateView):
    """
    Decorator সহ CBV।
    """
    template_name = 'protected.html'
    
    @method_decorator(login_required)
    def dispatch(self, request, *args, **kwargs):
        return super().dispatch(request, *args, **kwargs)

# অথবা Class Level
@method_decorator(login_required, name='dispatch')
@method_decorator(cache_page(60 * 15), name='dispatch')
class CachedProtectedView(TemplateView):
    template_name = 'protected.html'
```

---

───────────

📝 সারাংশ (Summary)

· CBV হলো Python ক্লাস যা View-এর কাজ করে
· View Base Class সব CBV-এর জন্য
· TemplateView Template রেন্ডার করে
· RedirectView Redirect করে
· ListView Object List দেখায়
· DetailView Single Object Detail দেখায়
· CreateView নতুন Object তৈরি করে
· UpdateView Object আপডেট করে
· DeleteView Object ডিলিট করে
· FormView Form রেন্ডার ও প্রসেস করে
· Mixins পুনরায় ব্যবহারযোগ্য Methods সরবরাহ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
template_name ভুলে যাওয়া দিতে হবে
model ভুলে যাওয়া দিতে হবে
success_url ভুলে যাওয়া দিতে হবে
reverse ব্যবহার (CBV-তে) reverse_lazy ব্যবহার করুন
form_valid()-এ super() ভুলে যাওয়া কল করতে হবে

---

💡 পেশাদার টিপস (Professional Tips)

১. Generic Views ব্যবহার করুন: ListView, DetailView, CreateView ইত্যাদি ব্যবহার করুন।

2. Mixins ব্যবহার করুন: LoginRequiredMixin, UserPassesTestMixin ব্যবহার করুন।
3. Method Override করুন: get_queryset(), get_context_data(), form_valid() Override করুন।
4. reverse_lazy ব্যবহার করুন: Class Attributes-এ reverse_lazy ব্যবহার করুন।

---

🏋️ ব্যায়াম (Exercises)

১. একটি TemplateView তৈরি করুন যা home.html রেন্ডার করে।

২. একটি ListView তৈরি করুন যা Post Model-এর লিস্ট দেখায়।

৩. একটি DetailView তৈরি করুন যা Post Detail দেখায়।

৪. একটি CreateView তৈরি করুন যা নতুন Post তৈরি করে।

৫. LoginRequiredMixin ব্যবহার করে একটি View সুরক্ষিত করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: CBV ব্লগ

```python
# views.py
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy
from .models import Post, Category
from .forms import PostForm

class HomeView(TemplateView):
    template_name = 'blog/home.html'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['featured_posts'] = Post.objects.filter(is_featured=True)[:3]
        context['latest_posts'] = Post.objects.filter(is_published=True)[:6]
        return context

class PostListView(ListView):
    model = Post
    template_name = 'blog/post_list.html'
    context_object_name = 'posts'
    paginate_by = 10
    
    def get_queryset(self):
        return Post.objects.filter(is_published=True).order_by('-created_at')

class PostDetailView(DetailView):
    model = Post
    template_name = 'blog/post_detail.html'
    context_object_name = 'post'
    slug_field = 'slug'
    slug_url_kwarg = 'slug'

class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def form_valid(self, form):
        form.instance.author = self.request.user
        return super().form_valid(form)

class PostUpdateView(LoginRequiredMixin, UpdateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    slug_field = 'slug'
    slug_url_kwarg = 'slug'
    
    def get_queryset(self):
        return Post.objects.filter(author=self.request.user)

class PostDeleteView(LoginRequiredMixin, DeleteView):
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    success_url = reverse_lazy('post_list')
    slug_field = 'slug'
    slug_url_kwarg = 'slug'
    
    def get_queryset(self):
        return Post.objects.filter(author=self.request.user)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ CBVs:

```python
# courses/views.py
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.urls import reverse_lazy
from .models import Course, Category
from .forms import CourseForm

class CourseListView(ListView):
    model = Course
    template_name = 'courses/list.html'
    context_object_name = 'courses'
    paginate_by = 12
    
    def get_queryset(self):
        return Course.objects.filter(is_active=True).order_by('-created_at')

class CourseDetailView(DetailView):
    model = Course
    template_name = 'courses/detail.html'
    context_object_name = 'course'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        if self.request.user.is_authenticated:
            context['is_enrolled'] = Enrollment.objects.filter(
                student=self.request.user.student,
                course=self.object
            ).exists()
        return context

class CourseCreateView(LoginRequiredMixin, CreateView):
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
    
    def form_valid(self, form):
        form.instance.teacher = self.request.user
        return super().form_valid(form)

class CourseUpdateView(LoginRequiredMixin, UpdateView):
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
    
    def get_queryset(self):
        return Course.objects.filter(teacher=self.request.user)

class CourseDeleteView(LoginRequiredMixin, DeleteView):
    model = Course
    template_name = 'courses/confirm_delete.html'
    success_url = reverse_lazy('course_list')
    
    def get_queryset(self):
        return Course.objects.filter(teacher=self.request.user)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Class-Based View কী?

উত্তর: CBV হলো একটি Python ক্লাস যা django.views.View থেকে Inheritance নেয় এবং HTTP Request প্রসেস করে HTTP Response রিটার্ন করে। এটি ফাংশন-ভিত্তিক View-এর চেয়ে বেশি সংগঠিত ও পুনরায় ব্যবহারযোগ্য।

---

প্রশ্ন ২: FBV এবং CBV-এর মধ্যে পার্থক্য কী?

উত্তর: FBV সাধারণ Python ফাংশন, CBV Python ক্লাস। CBV বেশি ফিচার-rich, পুনরায় ব্যবহারযোগ্য, এবং জটিল View-এর জন্য ভালো। FBV সহজ এবং ছোট Project-এর জন্য ভালো।

---

প্রশ্ন ৩: as_view() কী করে?

উত্তর: as_view() Class Method CBV-কে View ফাংশনে রূপান্তর করে। এটি URL Dispatcher-এ ব্যবহারের জন্য দরকার।

---

প্রশ্ন ৪: reverse_lazy() কেন ব্যবহার করবেন?

উত্তর: reverse_lazy() Class Attributes-এ ব্যবহারের জন্য (যেমন: success_url)। Class Load-এর সময় URL Reverse না করে ব্যবহারের সময় Reverse করে, যা Class Load-এর Error এড়ায়।

---

প্রশ্ন ৫: Mixin কী?

উত্তর: Mixin হলো একটি Class যা পুনরায় ব্যবহারযোগ্য Methods সরবরাহ করে। এটি অন্যান্য Classes-এর সাথে Mix হয়। যেমন: LoginRequiredMixin, UserPassesTestMixin।

---

প্রশ্ন ৬: ListView-তে context_object_name কী?

উত্তর: context_object_name Template-এ Object List-এর নাম নির্ধারণ করে। না থাকলে object_list নামে পাওয়া যায়।

---

প্রশ্ন ৭: CreateView-তে form_valid() কেন Override করবেন?

উত্তর: form_valid() Override করে Form Valid হলে অতিরিক্ত কাজ করা যায়। যেমন: author সেট করা, Email পাঠানো, ইত্যাদি।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 41 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৪২-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই