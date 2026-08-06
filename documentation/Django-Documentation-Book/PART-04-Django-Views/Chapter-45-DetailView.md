অধ্যায় ৪৫: DetailView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে ListView সম্পর্কে বিস্তারিত জানলাম। এখন আমরা DetailView সম্পর্কে বিস্তারিত জানবো। DetailView হলো Django-র একটি Class-Based View যা একটি Model থেকে একটি নির্দিষ্ট অবজেক্ট (Detail) দেখায়। এটি ListView-এর পরিপূরক—ListView লিস্ট দেখায়, DetailView একটি আইটেমের বিস্তারিত দেখায়। এই অধ্যায়ে আমরা DetailView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• DetailView কী এবং কেন এটি দরকার
• DetailView-এর মৌলিক কাঠামো
• model Attribute
• template_name Attribute
• context_object_name Attribute
• pk_url_kwarg Attribute
• slug_field Attribute
• slug_url_kwarg Attribute
• get_object() Method
• get_context_data() Method
• DetailView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪৫.১ DetailView কী?

৪৫.১.১ DetailView-এর সংজ্ঞা

DetailView হলো Django-র একটি Class-Based View যা একটি Model থেকে একটি নির্দিষ্ট অবজেক্ট (Single Object) রেন্ডার করে। এটি django.views.generic.DetailView ক্লাস থেকে Inheritance নেয়।

সহজ ভাষায়: DetailView হলো একটি বিস্তারিত প্রদর্শক (Detail Display) যা একটি নির্দিষ্ট আইটেমের সব তথ্য দেখায়।

৪৫.১.2 DetailView-এর সাদৃশ্য (Analogy)

DetailView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বইয়ের দোকান চালান। গ্রাহকরা বইয়ের তালিকা দেখে (ListView), তারপর একটি নির্দিষ্ট বইয়ের উপর ক্লিক করে তার বিস্তারিত (DetailView) দেখে—বইয়ের নাম, লেখক, প্রকাশক, পৃষ্ঠা সংখ্যা, দাম, রিভিউ ইত্যাদি।

DetailView ঠিক তেমনই—এটি একটি নির্দিষ্ট আইটেমের সব তথ্য দেখায়।

৪৫.১.3 DetailView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Single Object একটি নির্দিষ্ট অবজেক্ট দেখায়
PK-based Primary Key দিয়ে অবজেক্ট খোঁজে
Slug-based Slug দিয়েও অবজেক্ট খোঁজা যায়
404 Handling অবজেক্ট না পেলে 404 Error দেয়
Context Template-এ অবজেক্ট পাঠায়
কাস্টমাইজযোগ্য অনেক Method Override করা যায়

৪৫.১.4 DetailView-এর ব্যবহার

ব্যবহার উদাহরণ
Blog Post Detail একটি পোস্টের বিস্তারিত
Product Detail একটি প্রোডাক্টের বিস্তারিত
User Profile একটি ব্যবহারকারীর প্রোফাইল
Course Detail একটি কোর্সের বিস্তারিত
Order Detail একটি অর্ডারের বিস্তারিত

---

৪৫.2 DetailView-এর মৌলিক কাঠামো

৪৫.২.১ একটি সাধারণ DetailView

```python
# views.py
from django.views.generic import DetailView
from .models import Post

class PostDetailView(DetailView):
    """
    Blog Post Detail View.
    """
    model = Post
    template_name = 'blog/post_detail.html'
    context_object_name = 'post'

# urls.py
from django.urls import path
from .views import PostDetailView

urlpatterns = [
    path('blog/<int:pk>/', PostDetailView.as_view(), name='post_detail'),
]
```

৪৫.২.2 DetailView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import DetailView
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
DetailView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে DetailView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
DetailView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
DetailView ক্লাস django.views.generic.detail.DetailView-এ সংজ্ঞায়িত। এটি django.views.generic.detail.SingleObjectMixin এবং django.views.generic.base.TemplateResponseMixin থেকে Inheritance নেয়।

Class Hierarchy:

```
DetailView
├── SingleObjectMixin
│   ├── get_object()
│   ├── get_context_object_name()
│   └── get_slug_field()
├── TemplateResponseMixin
│   └── render_to_response()
└── View
    └── dispatch()
```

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
Word 3: import DetailView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: DetailView ক্লাস
উদ্দেশ্য: Single Object Detail রেন্ডার করার জন্য

───────────
Lines 3-6: class PostDetailView(DetailView):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View তৈরি করার জন্য যা Post Detail দেখাবে।

⚙️ এই লাইন কী করে (What this line does):
PostDetailView নামে একটি Class তৈরি করে যা DetailView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: PostDetailView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে DetailView

───────────
Word 3: (DetailView)
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: DetailView থেকে Inheritance নেওয়ার জন্য

───────────
Lines 4-5: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Class-এর ডকুমেন্টেশন।

───────────
Line 6: model = Post
───────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Model ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
model Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
DetailView জানত না কোন Model থেকে ডেটা আনতে হবে।

🧠 Internal Django Behaviour:
model Attribute SingleObjectMixin-এ সংজ্ঞায়িত। get_object() Method এই Attribute ব্যবহার করে Object খোঁজে।

───────────
Word 1: model
━━━━━━━━━━━━━━━
অর্থ: Model
উদ্দেশ্য: কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
Type: Model Class (যেমন: Post, Product)

───────────
Line 7: template_name = 'blog/post_detail.html'
────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
template_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
DetailView Default Template ব্যবহার করত: app_name/model_detail.html

───────────
Word 1: template_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template-এর নাম
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Default: <app_name>/<model_name>_detail.html

───────────
Line 8: context_object_name = 'post'
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ Object-এর নাম নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
context_object_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Template-এ object নামে ডেটা পাওয়া যেত।

───────────
Word 1: context_object_name
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Variable Name
উদ্দেশ্য: Template-এ Variable-এর নাম নির্ধারণ করে
Type: স্ট্রিং (String)
Default: object

───────────
Lines 13-14: path('blog//', PostDetailView.as_view(), name='post_detail')
────────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: 'blog//'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL Route with PK
উদ্দেশ্য: Primary Key দিয়ে URL তৈরি করার জন্য
Example: blog/123/

───────────
Word 3: 
━━━━━━━━━━━━━━━━
অর্থ: Integer Primary Key
উদ্দেশ্য: URL থেকে Primary Key নেওয়ার জন্য
Type: Integer (int)

───────────
Word 4: PostDetailView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 5: name='post_detail'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL-এর নাম
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

---

৪৫.3 DetailView-এর গুরুত্বপূর্ণ Attributes

৪৫.৩.১ model Attribute

```python
class ProductDetailView(DetailView):
    model = Product  # Product Model ব্যবহার করে
    template_name = 'products/detail.html'
    context_object_name = 'product'
```

৪৫.৩.২ template_name Attribute

```python
class PostDetailView(DetailView):
    model = Post
    template_name = 'blog/post_detail.html'  # Custom Template
    context_object_name = 'post'
```

৪৫.৩.৩ context_object_name Attribute

```python
class CourseDetailView(DetailView):
    model = Course
    context_object_name = 'course'  # Template-এ {{ course }}
    template_name = 'courses/detail.html'
```

৪৫.৩.৪ pk_url_kwarg Attribute

```python
class OrderDetailView(DetailView):
    model = Order
    pk_url_kwarg = 'order_id'  # URL-এ 'order_id' নামে PK
    template_name = 'orders/detail.html'
    context_object_name = 'order'

# urls.py
urlpatterns = [
    path('order/<int:order_id>/', OrderDetailView.as_view(), name='order_detail'),
]
```

৪৫.৩.৫ slug_field Attribute

```python
class PostDetailView(DetailView):
    model = Post
    slug_field = 'slug'  # Model-এর Slug Field
    slug_url_kwarg = 'slug'  # URL-এ Slug Parameter
    template_name = 'blog/post_detail.html'
    context_object_name = 'post'

# urls.py
urlpatterns = [
    path('blog/<slug:slug>/', PostDetailView.as_view(), name='post_detail'),
]
```

---

৪৫.4 get_object() Method

৪৫.৪.১ Object Fetching কাস্টমাইজ করা

```python
class CustomPostDetailView(DetailView):
    """
    Custom Object Fetching.
    """
    model = Post
    template_name = 'blog/post_detail.html'
    context_object_name = 'post'
    
    def get_object(self, queryset=None):
        """
        Object Fetching কাস্টমাইজ করে।
        """
        # URL থেকে Slug নেয়
        slug = self.kwargs.get('slug')
        
        # Custom Queryset
        if queryset is None:
            queryset = self.get_queryset()
        
        # Filter এবং Get
        try:
            obj = queryset.get(slug=slug, is_published=True)
        except Post.DoesNotExist:
            raise Http404("Post not found")
        
        # Object-এ অতিরিক্ত Attribute যোগ
        obj.view_count = obj.views + 1
        
        return obj
```

৪৫.৪.2 get_object()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def get_object(self, queryset=None):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Object Fetching কাস্টমাইজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Custom Logic দিয়ে Object খোঁজে এবং রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Default get_object() Method চলত।

🧠 Internal Django Behaviour:

1. get_object() Method SingleObjectMixin থেকে আসে
2. এটি self.kwargs থেকে PK বা Slug নেয়
3. Queryset থেকে Object খোঁজে
4. না পেলে Http404 Raise করে

───────────
Word 1: get_object
━━━━━━━━━━━━━━━━━━━
অর্থ: Object পাওয়া
উদ্দেশ্য: Object Fetching কাস্টমাইজ করার জন্য
Returns: Model Instance

───────────
Line: slug = self.kwargs.get('slug')
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL থেকে Slug প্যারামিটার নেওয়ার জন্য।

───────────
Line: queryset = self.get_queryset()
───────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Queryset পেতে।

───────────
Line: obj = queryset.get(slug=slug, is_published=True)
─────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Slug এবং Published Condition দিয়ে Object খোঁজার জন্য।

───────────
Line: obj.view_count = obj.views + 1
───────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Object-এ অতিরিক্ত Attribute যোগ করার জন্য (যা Template-এ ব্যবহার করা যাবে)।

───────────
Line: return obj
───────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Object রিটার্ন করার জন্য।

---

৪৫.5 get_context_data() Method

৪৫.৫.১ Context-এ অতিরিক্ত ডেটা যোগ করা

```python
class EnhancedPostDetailView(DetailView):
    """
    Enhanced DetailView with extra context.
    """
    model = Post
    template_name = 'blog/post_detail.html'
    context_object_name = 'post'
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        # Parent Context
        context = super().get_context_data(**kwargs)
        
        # Current Post
        post = self.object
        
        # Title
        context['title'] = post.title
        
        # Related Posts
        context['related_posts'] = Post.objects.filter(
            category=post.category,
            is_published=True
        ).exclude(id=post.id)[:5]
        
        # Previous Post
        context['previous_post'] = Post.objects.filter(
            created_at__lt=post.created_at,
            is_published=True
        ).order_by('-created_at').first()
        
        # Next Post
        context['next_post'] = Post.objects.filter(
            created_at__gt=post.created_at,
            is_published=True
        ).order_by('created_at').first()
        
        # Comments
        context['comments'] = post.comments.filter(is_approved=True)
        
        # Categories
        context['categories'] = Category.objects.all()
        
        return context
```

৪৫.৫.2 get_context_data()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def get_context_data(self, kwargs):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ পাঠানোর জন্য Context তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Context Dictionary তৈরি করে যা Template-এ Variable হিসেবে পাওয়া যায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
শুধু Parent Class-এর Context (object) পাওয়া যেত।

───────────
Line: context = super().get_context_data(kwargs)**
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Context পেতে।

───────────
Line: post = self.object
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
বর্তমান Object-কে Variable-এ রাখার জন্য।

───────────
Line: context['related_posts'] = Post.objects.filter(...)
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Related Posts যোগ করার জন্য (একই Category-এর)।

───────────
Line: context['previous_post'] = Post.objects.filter(...).first()
───────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
আগের Post খোঁজার জন্য (Created At অনুযায়ী)।

───────────
Line: context['next_post'] = Post.objects.filter(...).first()
─────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
পরের Post খোঁজার জন্য (Created At অনুযায়ী)।

───────────
Line: return context
──────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context রিটার্ন করার জন্য।

---

৪৫.6 DetailView-এর ব্যবহারিক উদাহরণ

৪৫.৬.১ Blog Post Detail

```python
# views.py
from django.views.generic import DetailView
from django.db.models import Q
from .models import Post, Category, Comment

class PostDetailView(DetailView):
    """
    Blog Post Detail View.
    """
    model = Post
    template_name = 'blog/post_detail.html'
    context_object_name = 'post'
    slug_field = 'slug'
    slug_url_kwarg = 'slug'
    
    def get_object(self, queryset=None):
        """
        Object Fetching with View Count.
        """
        obj = super().get_object(queryset)
        
        # View Count Increment
        obj.views += 1
        obj.save(update_fields=['views'])
        
        return obj
    
    def get_context_data(self, **kwargs):
        """
        Context with extra data.
        """
        context = super().get_context_data(**kwargs)
        
        post = self.object
        
        # Title
        context['title'] = post.title
        
        # Related Posts
        context['related_posts'] = Post.objects.filter(
            Q(category=post.category) | Q(tags__in=post.tags.all())
        ).exclude(id=post.id).distinct()[:5]
        
        # Previous and Next
        context['previous_post'] = Post.objects.filter(
            created_at__lt=post.created_at,
            is_published=True
        ).order_by('-created_at').first()
        
        context['next_post'] = Post.objects.filter(
            created_at__gt=post.created_at,
            is_published=True
        ).order_by('created_at').first()
        
        # Comments
        context['comments'] = post.comments.filter(is_approved=True)
        context['comment_count'] = context['comments'].count()
        
        # Categories
        context['categories'] = Category.objects.all()
        
        return context

# urls.py
urlpatterns = [
    path('blog/<slug:slug>/', PostDetailView.as_view(), name='post_detail'),
]
```

৪৫.৬.2 Product Detail

```python
class ProductDetailView(DetailView):
    """
    Product Detail View.
    """
    model = Product
    template_name = 'products/detail.html'
    context_object_name = 'product'
    
    def get_context_data(self, **kwargs):
        """
        Context with extra data.
        """
        context = super().get_context_data(**kwargs)
        
        product = self.object
        
        # Title
        context['title'] = product.name
        
        # Related Products
        context['related_products'] = Product.objects.filter(
            category=product.category,
            is_active=True
        ).exclude(id=product.id)[:4]
        
        # Reviews
        context['reviews'] = product.reviews.filter(is_approved=True)
        context['review_count'] = context['reviews'].count()
        
        # Average Rating
        avg_rating = context['reviews'].aggregate(Avg('rating'))['rating__avg']
        context['avg_rating'] = avg_rating if avg_rating else 0
        
        # Stock Status
        if product.stock > 0:
            context['stock_status'] = f"In Stock ({product.stock} available)"
        else:
            context['stock_status'] = "Out of Stock"
        
        # Related Categories
        context['categories'] = Category.objects.all()
        
        return context
```

---

───────────

📝 সারাংশ (Summary)

· DetailView Model থেকে Single Object রেন্ডার করে
· model কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
· template_name কোন Template ব্যবহার করতে হবে তা নির্ধারণ করে
· context_object_name Template-এ Variable-এর নাম নির্ধারণ করে
· get_object() Object Fetching কাস্টমাইজ করে
· get_context_data() Context-এ অতিরিক্ত ডেটা যোগ করে
· pk_url_kwarg PK Parameter-এর নাম নির্ধারণ করে
· slug_field Slug Field-এর নাম নির্ধারণ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
model ভুলে যাওয়া দিতে হবে
get_object()-এ return ভুলে যাওয়া Object রিটার্ন করতে হবে
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
Slug URL-এ slug_url_kwarg ভুলে যাওয়া সঠিক নাম দিন
self.object ব্যবহার না করা Object অ্যাক্সেস করতে self.object ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. get_object() ব্যবহার করুন: View Count, Permission Check-এর জন্য।

```python
def get_object(self, queryset=None):
    obj = super().get_object(queryset)
    obj.views += 1
    obj.save()
    return obj
```

২. get_context_data() ব্যবহার করুন: Related Data যোগ করার জন্য।

```python
def get_context_data(self, **kwargs):
    context = super().get_context_data(**kwargs)
    context['related'] = self.object.related_items.all()
    return context
```

৩. 404 Handling: DetailView স্বয়ংক্রিয়ভাবে 404 দেয়, অতিরিক্ত চেক দরকার হলে get_object() Override করুন।

---

🏋️ ব্যায়াম (Exercises)

১. একটি PostDetailView তৈরি করুন যা Post Detail দেখায়।

২. get_object() Override করে View Count বাড়ান।

৩. get_context_data() Override করে Related Posts যোগ করুন।

৪. Slug দিয়ে Post খোঁজার ব্যবস্থা করুন।

৫. Previous এবং Next Post যোগ করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Detail with Comments

```python
# views.py
from django.views.generic import DetailView
from django.contrib import messages
from .models import Post, Comment
from .forms import CommentForm

class PostDetailView(DetailView):
    model = Post
    template_name = 'blog/detail.html'
    context_object_name = 'post'
    slug_field = 'slug'
    slug_url_kwarg = 'slug'
    
    def get_object(self, queryset=None):
        obj = super().get_object(queryset)
        obj.views += 1
        obj.save()
        return obj
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        post = self.object
        
        context['title'] = post.title
        context['comments'] = post.comments.filter(is_approved=True)
        context['comment_count'] = context['comments'].count()
        context['comment_form'] = CommentForm()
        context['related_posts'] = Post.objects.filter(
            category=post.category
        ).exclude(id=post.id)[:5]
        
        return context
    
    def post(self, request, *args, **kwargs):
        self.object = self.get_object()
        form = CommentForm(request.POST)
        
        if form.is_valid():
            comment = form.save(commit=False)
            comment.post = self.object
            comment.author = request.user if request.user.is_authenticated else None
            comment.save()
            messages.success(request, 'Comment added successfully!')
            return redirect('post_detail', slug=self.object.slug)
        
        context = self.get_context_data()
        context['comment_form'] = form
        return render(request, self.template_name, context)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ DetailView:

```python
# courses/views.py
from django.views.generic import DetailView
from django.contrib import messages
from .models import Course, Enrollment, Lesson

class CourseDetailView(DetailView):
    model = Course
    template_name = 'courses/detail.html'
    context_object_name = 'course'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        course = self.object
        user = self.request.user
        
        context['title'] = course.title
        
        # Enrollment Status
        if user.is_authenticated:
            context['is_enrolled'] = Enrollment.objects.filter(
                student=user.student,
                course=course
            ).exists()
        else:
            context['is_enrolled'] = False
        
        # Lessons
        context['lessons'] = course.lessons.order_by('order')
        
        # Related Courses
        context['related_courses'] = Course.objects.filter(
            category=course.category,
            is_active=True
        ).exclude(id=course.id)[:4]
        
        # Reviews
        context['reviews'] = course.reviews.filter(is_approved=True)
        context['review_count'] = context['reviews'].count()
        
        # Average Rating
        from django.db.models import Avg
        avg_rating = context['reviews'].aggregate(Avg('rating'))['rating__avg']
        context['avg_rating'] = avg_rating if avg_rating else 0
        
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: DetailView কী?

উত্তর: DetailView হলো Django-র একটি Class-Based View যা Model থেকে Single Object রেন্ডার করে। এটি PK বা Slug দিয়ে Object খোঁজে।

---

প্রশ্ন ২: ListView এবং DetailView-এর মধ্যে পার্থক্য কী?

উত্তর: ListView Model থেকে Object List রেন্ডার করে, DetailView Single Object Detail রেন্ডার করে। ListView Pagination সাপোর্ট করে, DetailView Pagination সাপোর্ট করে না।

---

প্রশ্ন ৩: get_object() কী করে?

উত্তর: get_object() Object Fetching কাস্টমাইজ করে। এটি URL থেকে PK বা Slug নিয়ে Object খোঁজে এবং রিটার্ন করে।

---

প্রশ্ন ৪: pk_url_kwarg এবং slug_url_kwarg কী?

উত্তর: pk_url_kwarg URL-এ PK Parameter-এর নাম নির্ধারণ করে (ডিফল্ট: pk)। slug_url_kwarg URL-এ Slug Parameter-এর নাম নির্ধারণ করে (ডিফল্ট: slug)।

---

প্রশ্ন ৫: DetailView-এ 404 Error কীভাবে হ্যান্ডেল হয়?

উত্তর: DetailView স্বয়ংক্রিয়ভাবে 404 Error হ্যান্ডেল করে। Object না পেলে Http404 Exception Raise করে।

---

প্রশ্ন ৬: get_context_data() কী করে?

উত্তর: get_context_data() Template-এ পাঠানোর জন্য Context তৈরি করে। এটি Override করে অতিরিক্ত ডেটা যোগ করা যায়।

---

প্রশ্ন ৭: DetailView-তে Slug দিয়ে Object কীভাবে খোঁজেন?

উত্তর: slug_field (Model-এর Slug Field) এবং slug_url_kwarg (URL-এর Slug Parameter) সেট করতে হয়। তারপর URL-এ <slug:slug> ব্যবহার করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 45 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৪৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই