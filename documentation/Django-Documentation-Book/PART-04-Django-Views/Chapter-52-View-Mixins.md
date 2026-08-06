অধ্যায় ৫২: View Mixins

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে View Decorators সম্পর্কে বিস্তারিত জানলাম। এখন আমরা View Mixins (ভিউ মিক্সিন) সম্পর্কে বিস্তারিত জানবো। Mixins হলো Class-Based Views-এর পুনরায় ব্যবহারযোগ্য (Reusable) উপাদান যা Views-এ অতিরিক্ত ফিচার যোগ করে। Django-তে অনেক Built-in Mixins আছে যা Authentication, Permission, Context, Form Handling ইত্যাদি যোগ করে। এই অধ্যায়ে আমরা View Mixins-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Mixin কী এবং কেন এটি দরকার
• LoginRequiredMixin - Authentication
• PermissionRequiredMixin - Permission Check
• UserPassesTestMixin - Custom Test
• ContextMixin - Context Data
• FormMixin - Form Handling
• MultipleObjectMixin - List Handling
• SingleObjectMixin - Detail Handling
• TemplateResponseMixin - Template Rendering
• MessageMixin - Messages
• Custom Mixin তৈরি করা
• Mixin Order
• View Mixins-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫২.১ Mixin কী?

৫২.১.১ Mixin-এর সংজ্ঞা

Mixin (মিক্সিন) হলো একটি Class যা পুনরায় ব্যবহারযোগ্য Methods এবং Attributes সরবরাহ করে। এটি অন্যান্য Classes-এর সাথে Mix (মিশে) যায়। Django-তে Mixins View-তে অতিরিক্ত ফিচার যোগ করার জন্য ব্যবহৃত হয়।

সহজ ভাষায়: Mixin হলো একটি প্লাগইন (Plugin) যা View-তে অতিরিক্ত ফিচার যোগ করে। আপনি যেকোনো View-তে Mixin যোগ করতে পারেন।

৫২.১.2 Mixin-এর সাদৃশ্য (Analogy)

Mixin বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি স্মার্টফোন কিনেছেন। ফোনে বিভিন্ন অ্যাপ ইনস্টল করতে পারেন—ক্যামেরা অ্যাপ, মিউজিক অ্যাপ, গেমস ইত্যাদি। প্রতিটি অ্যাপ ফোনে নতুন ফিচার যোগ করে।

Mixin ঠিক তেমনই—এটি View-তে নতুন ফিচার যোগ করে।

৫২.১.3 Mixin-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
পুনরায় ব্যবহারযোগ্য একাধিক View-তে ব্যবহার করা যায়
কম্পোজেবল একাধিক Mixin একসাথে ব্যবহার করা যায়
ডিকপলড আলাদা এবং স্বাধীন
এক্সটেনসিবল সহজে নতুন Mixin তৈরি করা যায়

৫২.১.4 Mixin vs Decorator

দিক Mixin Decorator
Type Class Function
Use CBV-তে FBV এবং CBV
Inheritance Multiple Inheritance Wrapping
Flexibility বেশি কম

---

৫২.2 Authentication Mixins

৫২.২.১ LoginRequiredMixin

LoginRequiredMixin View-কে Authentication (লগইন) প্রয়োজন করে। User লগইন না থাকলে Login Page-এ Redirect করে।

```python
from django.contrib.auth.mixins import LoginRequiredMixin
from django.views.generic import TemplateView, ListView, CreateView

class DashboardView(LoginRequiredMixin, TemplateView):
    """
    Dashboard - Login Required.
    """
    template_name = 'dashboard.html'
    login_url = '/accounts/login/'
    redirect_field_name = 'next'

class PostListView(LoginRequiredMixin, ListView):
    """
    Post List - Login Required.
    """
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'

class PostCreateView(LoginRequiredMixin, CreateView):
    """
    Post Create - Login Required.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')
```

৫২.২.2 LoginRequiredMixin-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.contrib.auth.mixins import LoginRequiredMixin
────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
LoginRequiredMixin ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.contrib.auth.mixins মডিউল থেকে LoginRequiredMixin ক্লাস ইম্পোর্ট করে।

───────────
Word 1: from django.contrib.auth.mixins
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Authentication Mixins
উদ্দেশ্য: Authentication-সম্পর্কিত Mixins ধারণ করে

───────────
Word 2: import LoginRequiredMixin
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Login Required Mixin
উদ্দেশ্য: View-কে Login Required করার জন্য

───────────
Line: class DashboardView(LoginRequiredMixin, TemplateView):
──────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
View-তে LoginRequiredMixin যোগ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
LoginRequiredMixin থেকে Inheritance নেয়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
View Authentication ছাড়াই কাজ করত।

🧠 Internal Django Behaviour:

1. LoginRequiredMixin dispatch() Method Override করে
2. request.user.is_authenticated চেক করে
3. False হলে redirect করে (Login Page-এ)
4. True হলে Parent Class-এর dispatch() কল করে

───────────
Word 1: LoginRequiredMixin
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Login Required Mixin
উদ্দেশ্য: Authentication যোগ করার জন্য

───────────
Word 2: TemplateView
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent View
উদ্দেশ্য: মূল View কাজ

───────────
Line: login_url = '/accounts/login/'
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Custom Login URL সেট করার জন্য।

───────────
Word 1: login_url
━━━━━━━━━━━━━━━━━
অর্থ: Login URL
উদ্দেশ্য: Login Page-এর URL নির্ধারণ করে
Default: settings.LOGIN_URL

───────────
Line: redirect_field_name = 'next'
──────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Redirect Field Name সেট করার জন্য।

───────────
Word 1: redirect_field_name
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Redirect Field Name
উদ্দেশ্য: Redirect URL Parameter-এর নাম নির্ধারণ করে
Default: 'next'

---

৫২.3 Permission Mixins

৫২.৩.১ PermissionRequiredMixin

PermissionRequiredMixin View-তে Permission প্রয়োজন করে।

```python
from django.contrib.auth.mixins import PermissionRequiredMixin
from django.views.generic import CreateView, UpdateView, DeleteView

class PostCreateView(PermissionRequiredMixin, CreateView):
    """
    Create Post - Add Post Permission Required.
    """
    permission_required = 'blog.add_post'
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')

class PostUpdateView(PermissionRequiredMixin, UpdateView):
    """
    Update Post - Change Post Permission Required.
    """
    permission_required = 'blog.change_post'
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')

class PostDeleteView(PermissionRequiredMixin, DeleteView):
    """
    Delete Post - Delete Post Permission Required.
    """
    permission_required = 'blog.delete_post'
    model = Post
    template_name = 'blog/confirm_delete.html'
    success_url = reverse_lazy('post_list')

class PostManageView(PermissionRequiredMixin, ListView):
    """
    Manage Posts - Multiple Permissions Required.
    """
    permission_required = ['blog.add_post', 'blog.change_post', 'blog.delete_post']
    model = Post
    template_name = 'blog/manage.html'
    context_object_name = 'posts'
```

৫২.৩.2 PermissionRequiredMixin-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.contrib.auth.mixins import PermissionRequiredMixin
────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
PermissionRequiredMixin ইম্পোর্ট করার জন্য।

───────────
Word 1: PermissionRequiredMixin
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Permission Required Mixin
উদ্দেশ্য: View-তে Permission Required করার জন্য

───────────
Line: permission_required = 'blog.add_post'
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Permission প্রয়োজন তা নির্ধারণ করার জন্য।

───────────
Word 1: permission_required
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Permission Required
উদ্দেশ্য: প্রয়োজনীয় Permission নির্ধারণ করে
Type: স্ট্রিং বা লিস্ট

───────────
Line: permission_required = ['blog.add_post', 'blog.change_post']
─────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একাধিক Permission নির্ধারণ করার জন্য।

───────────
Line: raise_exception = True
────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Permission না থাকলে 403 Error দেওয়ার জন্য।

───────────
Word 1: raise_exception
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Exception Raise
উদ্দেশ্য: Permission না থাকলে Error দেওয়ার জন্য
Default: False (Redirect)

---

৫২.4 UserPassesTestMixin

৫২.৪.১ UserPassesTestMixin

UserPassesTestMixin Custom Test পাস করতে হয়।

```python
from django.contrib.auth.mixins import UserPassesTestMixin
from django.views.generic import TemplateView, ListView

class TeacherRequiredMixin(UserPassesTestMixin):
    """
    Custom Mixin - Teacher Required.
    """
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.role == 'teacher'

class CourseCreateView(TeacherRequiredMixin, CreateView):
    """
    Create Course - Teacher Only.
    """
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')

class AdminRequiredMixin(UserPassesTestMixin):
    """
    Custom Mixin - Admin Required.
    """
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.is_superuser

class AdminDashboardView(AdminRequiredMixin, TemplateView):
    """
    Admin Dashboard - Admin Only.
    """
    template_name = 'admin/dashboard.html'

class AgeRequiredMixin(UserPassesTestMixin):
    """
    Custom Mixin - Age 18+ Required.
    """
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.age >= 18

class AdultContentView(AgeRequiredMixin, TemplateView):
    """
    Adult Content - Age 18+.
    """
    template_name = 'adult/content.html'
```

৫২.৪.2 UserPassesTestMixin-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.contrib.auth.mixins import UserPassesTestMixin
────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
UserPassesTestMixin ইম্পোর্ট করার জন্য।

───────────
Word 1: UserPassesTestMixin
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: User Passes Test Mixin
উদ্দেশ্য: Custom Test প্রয়োগ করার জন্য

───────────
Lines: class TeacherRequiredMixin(UserPassesTestMixin):
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Custom Mixin তৈরি করার জন্য।

───────────
Line: def test_func(self):
────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Test Function সংজ্ঞায়িত করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Boolean রিটার্ন করে (True/False)।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Mixin কাজ করত না।

───────────
Word 1: test_func
━━━━━━━━━━━━━━━━━
অর্থ: Test Function
উদ্দেশ্য: Custom Test Logic প্রয়োগ করার জন্য

───────────
Line: return self.request.user.is_authenticated and self.request.user.role == 'teacher'
───────────────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Test Logic প্রয়োগ করার জন্য।

───────────
Line: raise_exception = True
────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Test Fail হলে 403 Error দেওয়ার জন্য।

---

৫২.5 Context Mixins

৫২.৫.১ ContextMixin

ContextMixin Context-এ অতিরিক্ত ডেটা যোগ করে।

```python
from django.views.generic import TemplateView, ListView
from django.views.generic.base import ContextMixin

class SiteInfoMixin(ContextMixin):
    """
    Custom Mixin - Site Information.
    """
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['site_name'] = 'MySite'
        context['site_description'] = 'Welcome to MySite'
        context['year'] = datetime.now().year
        return context

class CategoriesMixin(ContextMixin):
    """
    Custom Mixin - Categories.
    """
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['categories'] = Category.objects.all()
        return context

class HomeView(SiteInfoMixin, TemplateView):
    """
    Home View - Site Info + Categories.
    """
    template_name = 'home.html'

class PostListView(SiteInfoMixin, CategoriesMixin, ListView):
    """
    Post List - Site Info + Categories.
    """
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
```

৫২.৫.2 ContextMixin-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.views.generic.base import ContextMixin
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ContextMixin ইম্পোর্ট করার জন্য।

───────────
Word 1: ContextMixin
━━━━━━━━━━━━━━━━━━━
অর্থ: Context Mixin
উদ্দেশ্য: Context-এ ডেটা যোগ করার জন্য

───────────
**Line: def get_context_data(self, kwargs):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context Data তৈরি করার জন্য।

───────────
Line: context = super().get_context_data(kwargs)**
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর Context পেতে।

───────────
Line: context['site_name'] = 'MySite'
─────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context-এ ডেটা যোগ করার জন্য。

───────────
Line: return context
──────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context রিটার্ন করার জন্য।

---

৫২.6 Form Mixins

৫২.৬.১ FormMixin

FormMixin Form Handling যোগ করে।

```python
from django.views.generic import TemplateView
from django.views.generic.edit import FormMixin
from .forms import ContactForm

class ContactView(FormMixin, TemplateView):
    """
    Contact View - Form Handling.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['form'] = self.get_form()
        return context
    
    def post(self, request, *args, **kwargs):
        form = self.get_form()
        if form.is_valid():
            return self.form_valid(form)
        else:
            return self.form_invalid(form)
    
    def form_valid(self, form):
        # Process form
        messages.success(self.request, 'Message sent!')
        return super().form_valid(form)
```

৫২.৬.2 FormMixin-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.views.generic.edit import FormMixin
──────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
FormMixin ইম্পোর্ট করার জন্য।

───────────
Word 1: FormMixin
━━━━━━━━━━━━━━━━━
অর্থ: Form Mixin
উদ্দেশ্য: Form Handling যোগ করার জন্য

───────────
Line: form_class = ContactForm
──────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Form ব্যবহার করতে হবে তা নির্ধারণ করার জন্য。

───────────
**Line: def get_context_data(self, kwargs):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form-কে Context-এ যোগ করার জন্য。

───────────
Line: context['form'] = self.get_form()
───────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Form Instance Context-এ যোগ করার জন্য。

───────────
**Line: def post(self, request, *args, kwargs):
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
POST Request Handle করার জন্য।

───────────
Line: form = self.get_form()
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Form Instance পেতে।

───────────
Line: if form.is_valid():
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Form Valid কিনা চেক করার জন্য。

───────────
Line: return self.form_valid(form)
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Form Valid হলে কাজ করার জন্য。

───────────
Line: return self.form_invalid(form)
───────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Form Invalid হলে কাজ করার জন্য。

---

৫২.7 MultipleObjectMixin

৫২.৭.১ MultipleObjectMixin

MultipleObjectMixin List Handling যোগ করে।

```python
from django.views.generic.list import MultipleObjectMixin
from django.views.generic import TemplateView

class PostListView(MultipleObjectMixin, TemplateView):
    """
    Post List - Custom List Handling.
    """
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
    paginate_by = 10
    ordering = ['-created_at']
    
    def get_queryset(self):
        queryset = Post.objects.filter(is_published=True)
        return queryset
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['posts'] = self.get_queryset()
        return context
```

---

৫২.8 SingleObjectMixin

৫২.৮.১ SingleObjectMixin

SingleObjectMixin Detail Handling যোগ করে。

```python
from django.views.generic.detail import SingleObjectMixin
from django.views.generic import TemplateView

class PostDetailView(SingleObjectMixin, TemplateView):
    """
    Post Detail - Custom Detail Handling.
    """
    model = Post
    template_name = 'blog/detail.html'
    context_object_name = 'post'
    slug_field = 'slug'
    slug_url_kwarg = 'slug'
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['post'] = self.get_object()
        return context
```

---

৫২.9 TemplateResponseMixin

৫২.৯.১ TemplateResponseMixin

TemplateResponseMixin Template Rendering যোগ করে।

```python
from django.views.generic.base import TemplateResponseMixin
from django.views.generic import View

class CustomView(TemplateResponseMixin, View):
    """
    Custom View - Template Rendering.
    """
    template_name = 'custom.html'
    
    def get(self, request, *args, **kwargs):
        context = {'title': 'Custom View'}
        return self.render_to_response(context)
```

---

৫২.10 Custom Mixin তৈরি করা

৫২.১০.১ Simple Custom Mixin

```python
class MessageMixin:
    """
    Custom Mixin - Add messages to context.
    """
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['messages'] = self.get_messages()
        return context
    
    def get_messages(self):
        # Get messages logic
        return Message.objects.filter(is_active=True)[:5]

class StatsMixin:
    """
    Custom Mixin - Add statistics to context.
    """
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['total_users'] = User.objects.count()
        context['total_posts'] = Post.objects.count()
        context['total_comments'] = Comment.objects.count()
        return context

class FeaturedMixin:
    """
    Custom Mixin - Add featured items to context.
    """
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['featured_posts'] = Post.objects.filter(is_featured=True)[:5]
        return context

# Usage
class HomeView(MessageMixin, StatsMixin, FeaturedMixin, TemplateView):
    template_name = 'home.html'
```

---

৫২.11 Mixin Order

৫২.১১.১ Mixin Order-এর গুরুত্ব

Mixin Order গুরুত্বপূর্ণ কারণ Methods Override হয়।

```python
# ❌ ভুল Order
class MyView(TemplateView, LoginRequiredMixin, ContextMixin):
    pass

# ✅ সঠিক Order (Mixin প্রথমে)
class MyView(LoginRequiredMixin, ContextMixin, TemplateView):
    pass

# ✅ Multiple Mixins
class MyView(
    LoginRequiredMixin,
    PermissionRequiredMixin,
    ContextMixin,
    TemplateView
):
    permission_required = 'blog.view_post'
    template_name = 'blog/detail.html'
```

৫২.১১.2 Method Resolution Order (MRO)

```python
# MRO দেখতে
print(MyView.__mro__)
# (<class 'MyView'>, <class 'LoginRequiredMixin'>, <class 'TemplateView'>, ...)

# MRO নিয়ম: Left to Right, Depth-first
# Mixins → Parent Views → Django Views
```

---

৫২.12 View Mixins-এর ব্যবহারিক উদাহরণ

৫২.১২.১ Complete Blog Views with Mixins

```python
# mixins.py
class SiteInfoMixin:
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['site_name'] = 'MyBlog'
        context['year'] = datetime.now().year
        return context

class CategoriesMixin:
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['categories'] = Category.objects.all()
        return context

class AuthorRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user == self.get_object().author

# views.py
class PostListView(
    LoginRequiredMixin,
    SiteInfoMixin,
    CategoriesMixin,
    ListView
):
    model = Post
    template_name = 'blog/list.html'
    context_object_name = 'posts'
    paginate_by = 10

class PostDetailView(
    SiteInfoMixin,
    CategoriesMixin,
    DetailView
):
    model = Post
    template_name = 'blog/detail.html'
    context_object_name = 'post'
    slug_field = 'slug'

class PostCreateView(
    LoginRequiredMixin,
    PermissionRequiredMixin,
    SiteInfoMixin,
    CategoriesMixin,
    CreateView
):
    permission_required = 'blog.add_post'
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')

class PostUpdateView(
    LoginRequiredMixin,
    AuthorRequiredMixin,
    SiteInfoMixin,
    CategoriesMixin,
    UpdateView
):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')
    slug_field = 'slug'

class PostDeleteView(
    LoginRequiredMixin,
    AuthorRequiredMixin,
    SiteInfoMixin,
    DeleteView
):
    model = Post
    template_name = 'blog/confirm_delete.html'
    success_url = reverse_lazy('post_list')
    slug_field = 'slug'
```

---

───────────

📝 সারাংশ (Summary)

· Mixin পুনরায় ব্যবহারযোগ্য Class যা View-তে ফিচার যোগ করে
· LoginRequiredMixin Authentication প্রয়োজন করে
· PermissionRequiredMixin Permission প্রয়োজন করে
· UserPassesTestMixin Custom Test প্রয়োজন করে
· ContextMixin Context-এ ডেটা যোগ করে
· FormMixin Form Handling যোগ করে
· MultipleObjectMixin List Handling যোগ করে
· SingleObjectMixin Detail Handling যোগ করে
· TemplateResponseMixin Template Rendering যোগ করে
· Mixin Order গুরুত্বপূর্ণ (Mixin প্রথমে)

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Mixin Order ভুল Mixin প্রথমে দিন
super() ভুলে যাওয়া Parent Class-এর Method কল করুন
Mixin-এ __init__ ব্যবহার __init__ এড়িয়ে চলুন
Mixin-এ Model Attribute View-এ রাখুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Mixin Order: Mixin প্রথমে, View পরে।

```python
class MyView(LoginRequiredMixin, ContextMixin, TemplateView):
    pass
```

২. Custom Mixin তৈরি করুন: পুনরায় ব্যবহারযোগ্য Mixin তৈরি করুন।

```python
class CategoriesMixin:
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['categories'] = Category.objects.all()
        return context
```

৩. test_func() Override করুন: UserPassesTestMixin-এ।

```python
class AuthorRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        return self.request.user == self.get_object().author
```

---

🏋️ ব্যায়াম (Exercises)

১. LoginRequiredMixin ব্যবহার করে একটি View সুরক্ষিত করুন।

২. PermissionRequiredMixin ব্যবহার করে Permission Check করুন।

৩. UserPassesTestMixin ব্যবহার করে Custom Test তৈরি করুন।

৪. ContextMixin ব্যবহার করে Context-এ ডেটা যোগ করুন।

৫. Custom Mixin তৈরি করুন যা Featured Posts যোগ করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Mixin Collection

```python
# mixins.py
from django.contrib.auth.mixins import UserPassesTestMixin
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

class TeacherRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.role == 'teacher'

class AdminRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.is_superuser

class AuthorRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user == self.get_object().author

# views.py
class CourseCreateView(
    LoginRequiredMixin,
    TeacherRequiredMixin,
    SiteInfoMixin,
    CategoriesMixin,
    CreateView
):
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ View Mixins:

```python
# mixins.py
from django.contrib.auth.mixins import UserPassesTestMixin
from django.views.generic.base import ContextMixin
from django.shortcuts import get_object_or_404

class TeacherRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.role == 'teacher'

class AdminRequiredMixin(UserPassesTestMixin):
    def test_func(self):
        return self.request.user.is_authenticated and self.request.user.is_superuser

class CourseAuthorMixin(UserPassesTestMixin):
    def test_func(self):
        course = get_object_or_404(Course, pk=self.kwargs.get('pk'))
        return self.request.user.is_authenticated and self.request.user == course.teacher

class SiteContextMixin(ContextMixin):
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['site_name'] = 'Skillion'
        context['year'] = datetime.now().year
        context['categories'] = Category.objects.all()
        return context

# views.py
class CourseCreateView(
    LoginRequiredMixin,
    TeacherRequiredMixin,
    SiteContextMixin,
    CreateView
):
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')

class CourseUpdateView(
    LoginRequiredMixin,
    CourseAuthorMixin,
    SiteContextMixin,
    UpdateView
):
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')

class CourseDeleteView(
    LoginRequiredMixin,
    CourseAuthorMixin,
    SiteContextMixin,
    DeleteView
):
    model = Course
    template_name = 'courses/confirm_delete.html'
    success_url = reverse_lazy('course_list')
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Mixin কী?

উত্তর: Mixin হলো পুনরায় ব্যবহারযোগ্য Class যা View-তে অতিরিক্ত ফিচার যোগ করে। এটি Multiple Inheritance ব্যবহার করে।

---

প্রশ্ন ২: LoginRequiredMixin কী করে?

উত্তর: LoginRequiredMixin View-কে Authentication প্রয়োজন করে। User লগইন না থাকলে Login Page-এ Redirect করে।

---

প্রশ্ন ৩: PermissionRequiredMixin কী করে?

উত্তর: PermissionRequiredMixin View-তে Permission প্রয়োজন করে। User-এর নির্দিষ্ট Permission না থাকলে Error দেয়।

---

প্রশ্ন ৪: Mixin Order কেন গুরুত্বপূর্ণ?

উত্তর: Mixin Order গুরুত্বপূর্ণ কারণ Methods Override হয়। Mixin প্রথমে রাখতে হয়, তারপর Parent View।

---

প্রশ্ন ৫: UserPassesTestMixin কী করে?

উত্তর: UserPassesTestMixin Custom Test প্রয়োজন করে। test_func() Method Override করতে হয়।

---

প্রশ্ন ৬: ContextMixin কী করে?

উত্তর: ContextMixin Context-এ অতিরিক্ত ডেটা যোগ করে। get_context_data() Override করতে হয়।

---

প্রশ্ন ৭: Custom Mixin কীভাবে তৈরি করবেন?

উত্তর: Custom Mixin তৈরি করতে একটি Class তৈরি করে প্রয়োজনীয় Methods Implement করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 52 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫৩-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই