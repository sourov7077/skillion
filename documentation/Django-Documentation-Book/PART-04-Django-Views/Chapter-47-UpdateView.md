অধ্যায় ৪৭: UpdateView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে CreateView সম্পর্কে বিস্তারিত জানলাম। এখন আমরা UpdateView সম্পর্কে বিস্তারিত জানবো। UpdateView হলো Django-র একটি Class-Based View যা বিদ্যমান অবজেক্ট (Existing Object) আপডেট করে। এটি CreateView-এর মতোই, কিন্তু এটি নতুন Object তৈরি না করে পুরোনো Object-এর ডেটা পরিবর্তন করে। এই অধ্যায়ে আমরা UpdateView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• UpdateView কী এবং কেন এটি দরকার
• UpdateView-এর মৌলিক কাঠামো
• model Attribute
• form_class Attribute
• fields Attribute
• template_name Attribute
• success_url Attribute
• pk_url_kwarg Attribute
• slug_field Attribute
• slug_url_kwarg Attribute
• get_object() Method
• get_form() Method
• form_valid() Method
• form_invalid() Method
• get_context_data() Method
• get_success_url() Method
• UpdateView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪৭.১ UpdateView কী?

৪৭.১.১ UpdateView-এর সংজ্ঞা

UpdateView হলো Django-র একটি Class-Based View যা বিদ্যমান অবজেক্ট আপডেট করে। এটি django.views.generic.UpdateView ক্লাস থেকে Inheritance নেয়। এটি ফর্ম রেন্ডার করে (পূর্বের ডেটা প্রি-পপুলেটেড), POST ডেটা প্রসেস করে, এবং ডেটাবেসে রেকর্ড আপডেট করে।

সহজ ভাষায়: UpdateView হলো একটি এডিট ফর্ম যা একটি বিদ্যমান রেকর্ডের ডেটা দেখায়, ব্যবহারকারী তা পরিবর্তন করে, এবং আপডেট করা ডেটা সেভ করে।

৪৭.১.2 UpdateView-এর সাদৃশ্য (Analogy)

UpdateView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরি চালান। একটি বইয়ের তথ্য পরিবর্তন করতে হলে আপনি বইটির এডিট ফর্ম খোলেন—সেখানে বইয়ের বর্তমান তথ্য দেখা যায়, আপনি পরিবর্তন করেন, এবং সেভ করলে তথ্য আপডেট হয়।

UpdateView ঠিক তেমনই—এটি একটি বিদ্যমান রেকর্ডের ডেটা দেখায়, ব্যবহারকারী তা পরিবর্তন করে, এবং আপডেট করা ডেটা সেভ করে।

৪৭.১.3 UpdateView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Pre-populated Form বিদ্যমান ডেটা দিয়ে ফর্ম পূরণ করে
Data Validation ডেটা ভ্যালিডেট করে
Data Update ডেটাবেসে আপডেট করে
Redirect সফল হলে Redirect করে
Error Handling ভুল হলে ফর্ম ফিরিয়ে দেয়
Permission Check শুধু Authorized User আপডেট করতে পারে

৪৭.১.4 UpdateView-এর ব্যবহার

ব্যবহার উদাহরণ
Blog Post Edit পোস্ট এডিট
Product Update প্রোডাক্ট আপডেট
Profile Edit ইউজার প্রোফাইল এডিট
Course Edit কোর্স এডিট
Settings Update সেটিংস আপডেট

---

৪৭.2 UpdateView-এর মৌলিক কাঠামো

৪৭.২.১ একটি সাধারণ UpdateView

```python
# views.py
from django.views.generic import UpdateView
from django.urls import reverse_lazy
from .models import Post
from .forms import PostForm

class PostUpdateView(UpdateView):
    """
    Blog Post Update View.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')

# urls.py
from django.urls import path
from .views import PostUpdateView

urlpatterns = [
    path('blog/<int:pk>/edit/', PostUpdateView.as_view(), name='post_update'),
]
```

৪৭.২.2 UpdateView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import UpdateView
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
UpdateView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে UpdateView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
UpdateView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
UpdateView ক্লাস django.views.generic.edit.UpdateView-এ সংজ্ঞায়িত। এটি django.views.generic.edit.ModelFormMixin এবং django.views.generic.edit.FormView থেকে Inheritance নেয়।

Class Hierarchy:

```
UpdateView
├── ModelFormMixin
│   ├── get_object()
│   ├── get_form()
│   ├── form_valid()
│   └── get_success_url()
├── FormView
│   ├── get()
│   ├── post()
│   └── get_context_data()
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
Word 3: import UpdateView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: UpdateView ক্লাস
উদ্দেশ্য: বিদ্যমান Object আপডেট করার জন্য

───────────
Line 2: from django.urls import reverse_lazy
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Lazy URL Reverse-এর জন্য।

───────────
Lines 4-8: class PostUpdateView(UpdateView):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View তৈরি করার জন্য যা বিদ্যমান Post আপডেট করবে।

⚙️ এই লাইন কী করে (What this line does):
PostUpdateView নামে একটি Class তৈরি করে যা UpdateView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: PostUpdateView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে UpdateView

───────────
Word 3: (UpdateView)
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: UpdateView থেকে Inheritance নেওয়ার জন্য

───────────
Lines 5-6: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Class-এর ডকুমেন্টেশন।

───────────
Line 7: model = Post
───────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Model ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
model Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
UpdateView জানত না কোন Model-এ ডেটা আপডেট করতে হবে।

───────────
Word 1: model
━━━━━━━━━━━━━━━
অর্থ: Model
উদ্দেশ্য: কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
Type: Model Class

───────────
Line 8: form_class = PostForm
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Form ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
form_class Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
model এবং fields থেকে Auto-generated Form ব্যবহার করত।

───────────
Word 1: form_class
━━━━━━━━━━━━━━━━━━
অর্থ: Form Class
উদ্দেশ্য: কোন Form ব্যবহার করতে হবে তা নির্ধারণ করে
Type: Form Class

───────────
Line 9: template_name = 'blog/post_form.html'
───────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
UpdateView Default Template ব্যবহার করত: app_name/model_form.html

───────────
Line 10: success_url = reverse_lazy('post_list')
────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করার জন্য।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
get_absolute_url() Method ব্যবহার করত, না থাকলে Error।

───────────
Lines 15-16: path('blog//edit/', PostUpdateView.as_view(), name='post_update')
──────────────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: 'blog//edit/'
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL Route with PK
উদ্দেশ্য: কোন Object Update করতে হবে তা নির্ধারণ করে
Example: blog/123/edit/

───────────
Word 2: PostUpdateView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 3: name='post_update'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL-এর নাম
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

---

৪৭.3 UpdateView-এর গুরুত্বপূর্ণ Attributes

৪৭.৩.১ model Attribute

```python
class ProductUpdateView(UpdateView):
    model = Product  # Product Model ব্যবহার করে
    form_class = ProductForm
    template_name = 'products/form.html'
    success_url = reverse_lazy('product_list')
```

৪৭.৩.২ form_class Attribute

```python
class PostUpdateView(UpdateView):
    model = Post
    form_class = PostForm  # Custom Form ব্যবহার করে
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
```

৪৭.৩.৩ fields Attribute (form_class না থাকলে)

```python
class CourseUpdateView(UpdateView):
    model = Course
    fields = ['title', 'description', 'price', 'category']  # ModelForm Auto-generate
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
```

৪৭.৩.৪ pk_url_kwarg Attribute

```python
class OrderUpdateView(UpdateView):
    model = Order
    pk_url_kwarg = 'order_id'  # URL-এ 'order_id' নামে PK
    form_class = OrderForm
    template_name = 'orders/form.html'
    success_url = reverse_lazy('order_list')

# urls.py
urlpatterns = [
    path('order/<int:order_id>/edit/', OrderUpdateView.as_view(), name='order_update'),
]
```

৪৭.৩.৫ slug_field এবং slug_url_kwarg Attributes

```python
class PostUpdateView(UpdateView):
    model = Post
    slug_field = 'slug'  # Model-এর Slug Field
    slug_url_kwarg = 'slug'  # URL-এ Slug Parameter
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')

# urls.py
urlpatterns = [
    path('blog/<slug:slug>/edit/', PostUpdateView.as_view(), name='post_update'),
]
```

---

৪৭.4 get_object() Method

৪৭.৪.১ Object Fetching কাস্টমাইজ করা

```python
class CustomPostUpdateView(UpdateView):
    """
    Custom Object Fetching with Permission Check.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def get_object(self, queryset=None):
        """
        Object Fetching with Permission Check.
        """
        # Get object
        obj = super().get_object(queryset)
        
        # Permission Check (শুধু Author আপডেট করতে পারে)
        if obj.author != self.request.user:
            messages.error(self.request, "You don't have permission to edit this post.")
            raise Http404("You don't have permission to edit this post.")
        
        return obj
```

৪৭.৪.2 get_object()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def get_object(self, queryset=None):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Object Fetching কাস্টমাইজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Object খোঁজে এবং Permission Check করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Default get_object() Method চলত (Permission Check ছাড়া)।

───────────
Line: obj = super().get_object(queryset)
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Parent Class-এর get_object() কল করে Object পেতে।

───────────
Line: if obj.author != self.request.user:
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Author Permission Check করার জন্য।

───────────
Line: raise Http404(...)
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Permission না থাকলে 404 Error দেওয়ার জন্য।

---

৪৭.5 get_form() Method

৪৭.৫.১ Form কাস্টমাইজ করা

```python
class CustomPostUpdateView(UpdateView):
    """
    Custom Form with extra initialization.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def get_form(self, form_class=None):
        """
        Form কাস্টমাইজ করে।
        """
        if form_class is None:
            form_class = self.get_form_class()
        
        # Form Instance
        form = form_class(**self.get_form_kwargs())
        
        # Disable fields (read-only)
        form.fields['author'].disabled = True
        form.fields['created_at'].disabled = True
        
        # Add help text
        form.fields['title'].help_text = "Maximum 200 characters"
        
        # Change label
        form.fields['content'].label = "Post Content"
        
        return form
```

৪৭.৫.2 get_form()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def get_form(self, form_class=None):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form কাস্টমাইজ করার জন্য।

───────────
Line: form = form_class(self.get_form_kwargs())**
─────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Form Instance তৈরি করার জন্য (প্রি-পপুলেটেড)।

───────────
Line: form.fields['author'].disabled = True
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Author Field Disabled করার জন্য (User পরিবর্তন করতে পারবে না)।

───────────
Line: form.fields['title'].help_text = "Maximum 200 characters"
──────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Help Text যোগ করার জন্য।

───────────
Line: return form
────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form রিটার্ন করার জন্য。

---

৪৭.6 form_valid() Method

৪৭.৬.১ Form Valid হলে কাজ করা

```python
class PostUpdateView(UpdateView):
    """
    Post Update View with custom form_valid.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def form_valid(self, form):
        """
        Form Valid হলে অতিরিক্ত কাজ করে।
        """
        # Save (update)
        self.object = form.save()
        
        # Messages
        messages.success(self.request, f'Post "{self.object.title}" updated successfully!')
        
        # Redirect
        return super().form_valid(form)
```

৪৭.৬.2 form_valid()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def form_valid(self, form):
────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form Valid হলে অতিরিক্ত কাজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Form Data Save করে এবং অতিরিক্ত লজিক প্রয়োগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Default form_valid() চলত (শুধু Save করত)।

───────────
Line: self.object = form.save()
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Database-এ Object Update করার জন্য।

───────────
Line: messages.success(...)
───────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Success Message যোগ করার জন্য।

───────────
Line: return super().form_valid(form)
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Class-এর form_valid() কল করে Redirect করার জন্য।

---

৪৭.7 form_invalid() Method

৪৭.৭.১ Form Invalid হলে কাজ করা

```python
class PostUpdateView(UpdateView):
    """
    Post Update View with custom form_invalid.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def form_invalid(self, form):
        """
        Form Invalid হলে কাজ করে।
        """
        # Error Messages
        for field, errors in form.errors.items():
            for error in errors:
                messages.error(self.request, f"{field}: {error}")
        
        # Log error
        logger.error(f"Form invalid for Post {self.object.id}: {form.errors}")
        
        # Call parent
        return super().form_invalid(form)
```

---

৪৭.8 get_context_data() Method

৪৭.৮.১ Context-এ অতিরিক্ত ডেটা যোগ করা

```python
class PostUpdateView(UpdateView):
    """
    UpdateView with extra context.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        
        # Title
        context['title'] = f'Edit: {self.object.title}'
        
        # Button Text
        context['button_text'] = 'Update'
        
        # Object Type
        context['object_type'] = 'Post'
        
        return context
```

---

৪৭.9 get_success_url() Method

৪৭.৯.১ Dynamic Success URL

```python
class PostUpdateView(UpdateView):
    """
    UpdateView with dynamic success URL.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    
    def get_success_url(self):
        """
        Dynamic Success URL তৈরি করে।
        """
        # Object Detail-এ Redirect
        return reverse('post_detail', kwargs={'slug': self.object.slug})
        
        # অথবা Query Parameter সহ
        # return reverse('post_list') + '?updated=true'
```

---

৪৭.10 UpdateView-এর ব্যবহারিক উদাহরণ

৪৭.১০.১ Blog Post Update

```python
# views.py
from django.views.generic import UpdateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from django.shortcuts import get_object_or_404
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
    
    def get_object(self, queryset=None):
        """
        Object Fetching with Permission Check.
        """
        obj = super().get_object(queryset)
        
        # Only author can edit
        if obj.author != self.request.user:
            messages.error(self.request, "You don't have permission to edit this post.")
            raise Http404("You don't have permission to edit this post.")
        
        return obj
    
    def get_form(self, form_class=None):
        """
        Form কাস্টমাইজ করে।
        """
        form = super().get_form(form_class)
        
        # Disable fields (read-only)
        form.fields['author'].disabled = True
        form.fields['created_at'].disabled = True
        
        return form
    
    def form_valid(self, form):
        """
        Form Valid হলে কাজ করে।
        """
        self.object = form.save()
        messages.success(self.request, f'Post "{self.object.title}" updated!')
        return super().form_valid(form)
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = f'Edit: {self.object.title}'
        context['button_text'] = 'Update Post'
        context['is_edit'] = True
        return context
```

৪৭.১০.2 User Profile Update

```python
from django.views.generic import UpdateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib.auth.models import User
from django.contrib import messages
from django.urls import reverse_lazy
from .forms import UserProfileForm

class ProfileUpdateView(LoginRequiredMixin, UpdateView):
    """
    User Profile Update View.
    """
    model = User
    form_class = UserProfileForm
    template_name = 'accounts/profile_form.html'
    success_url = reverse_lazy('profile')
    
    def get_object(self, queryset=None):
        """
        Current User-এর Profile নেয়।
        """
        return self.request.user
    
    def form_valid(self, form):
        """
        Profile Update成功后 কাজ করে।
        """
        self.object = form.save()
        messages.success(self.request, 'Profile updated successfully!')
        return super().form_valid(form)
```

---

───────────

📝 সারাংশ (Summary)

· UpdateView বিদ্যমান Object আপডেট করে
· model কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
· form_class কোন Form ব্যবহার করতে হবে তা নির্ধারণ করে
· fields ModelForm Auto-generate-এর জন্য
· template_name কোন Template ব্যবহার করতে হবে তা নির্ধারণ করে
· success_url সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করে
· get_object() Object Fetching কাস্টমাইজ করে
· get_form() Form কাস্টমাইজ করে
· form_valid() Form Valid হলে কাজ করে
· form_invalid() Form Invalid হলে কাজ করে
· get_context_data() Context-এ অতিরিক্ত ডেটা যোগ করে
· get_success_url() Dynamic Success URL তৈরি করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
success_url ভুলে যাওয়া দিতে হবে
get_object()-এ Permission Check না করা Author Check করুন
form_valid()-এ super() ভুলে যাওয়া কল করতে হবে
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
LoginRequiredMixin ভুলে যাওয়া Authenticated User দরকার হলে ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. get_object() ব্যবহার করুন: Permission Check-এর জন্য।

```python
def get_object(self, queryset=None):
    obj = super().get_object(queryset)
    if obj.author != self.request.user:
        raise Http404("Permission denied")
    return obj
```

২. LoginRequiredMixin ব্যবহার করুন: UpdateView সুরক্ষিত করতে।

```python
class PostUpdateView(LoginRequiredMixin, UpdateView):
    # ...
```

৩. messages ব্যবহার করুন: User-কে Feedback দিন।

```python
messages.success(self.request, "Post updated successfully!")
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি PostUpdateView তৈরি করুন যা বিদ্যমান Post আপডেট করে।

২. get_object() Override করে Author Permission Check করুন।

৩. form_valid() Override করে Success Message যোগ করুন।

৪. get_context_data() Override করে Title পরিবর্তন করুন।

৫. LoginRequiredMixin যোগ করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Post Editor

```python
# views.py
from django.views.generic import UpdateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from .models import Post
from .forms import PostForm

class PostUpdateView(LoginRequiredMixin, UpdateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')
    
    def get_object(self, queryset=None):
        obj = super().get_object(queryset)
        if obj.author != self.request.user:
            messages.error(self.request, "Permission denied!")
            raise Http404
        return obj
    
    def get_form(self, form_class=None):
        form = super().get_form(form_class)
        form.fields['author'].disabled = True
        form.fields['created_at'].disabled = True
        return form
    
    def form_valid(self, form):
        self.object = form.save()
        messages.success(self.request, 'Post updated!')
        return super().form_valid(form)
    
    def form_invalid(self, form):
        for field, errors in form.errors.items():
            for error in errors:
                messages.error(self.request, f"{field}: {error}")
        return super().form_invalid(form)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = f'Edit: {self.object.title}'
        context['button_text'] = 'Update Post'
        return context
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ UpdateView:

```python
# courses/views.py
from django.views.generic import UpdateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from .models import Course
from .forms import CourseForm

class CourseUpdateView(LoginRequiredMixin, UpdateView):
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
    
    def get_object(self, queryset=None):
        obj = super().get_object(queryset)
        # Only teacher can edit
        if obj.teacher != self.request.user:
            messages.error(self.request, "You don't have permission to edit this course.")
            raise Http404
        return obj
    
    def get_form(self, form_class=None):
        form = super().get_form(form_class)
        form.fields['teacher'].disabled = True
        form.fields['created_at'].disabled = True
        return form
    
    def form_valid(self, form):
        self.object = form.save()
        messages.success(self.request, f'Course "{self.object.title}" updated!')
        return super().form_valid(form)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = f'Edit: {self.object.title}'
        context['button_text'] = 'Update Course'
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: UpdateView কী?

উত্তর: UpdateView হলো Django-র একটি Class-Based View যা বিদ্যমান Object আপডেট করে। এটি ফর্ম রেন্ডার করে (প্রি-পপুলেটেড), ডেটা ভ্যালিডেট করে, এবং ডেটাবেসে আপডেট করে।

---

প্রশ্ন ২: CreateView এবং UpdateView-এর মধ্যে পার্থক্য কী?

উত্তর: CreateView নতুন Object তৈরি করে, UpdateView বিদ্যমান Object আপডেট করে। UpdateView ফর্ম প্রি-পপুলেটেড হয়, CreateView ফর্ম খালি থাকে।

---

প্রশ্ন ৩: get_object() কেন Override করবেন?

উত্তর: get_object() Override করে Permission Check, Custom Query, বা অতিরিক্ত লজিক প্রয়োগ করা যায়।

---

প্রশ্ন ৪: UpdateView-এ কীভাবে Permission Check করবেন?

উত্তর: get_object() Method Override করে Author বা Role Check করতে পারেন।

```python
def get_object(self, queryset=None):
    obj = super().get_object(queryset)
    if obj.author != self.request.user:
        raise Http404
    return obj
```

---

প্রশ্ন ৫: form_valid()-এ commit=False কেন ব্যবহার করবেন?

উত্তর: UpdateView-এ সাধারণত commit=False দরকার হয় না কারণ Object ইতিমধ্যে বিদ্যমান। CreateView-এর মতো অতিরিক্ত Field সেট করার দরকার নেই।

---

প্রশ্ন ৬: UpdateView-তে fields এবং form_class-এর মধ্যে পার্থক্য কী?

উত্তর: form_class Custom Form ব্যবহার করে, fields ModelForm Auto-generate করে। form_class বেশি কাস্টমাইজযোগ্য, fields দ্রুত।

---

প্রশ্ন ৭: UpdateView-এ slug দিয়ে Object কীভাবে খোঁজেন?

উত্তর: slug_field (Model-এর Slug Field) এবং slug_url_kwarg (URL-এর Slug Parameter) সেট করতে হয়। তারপর URL-এ <slug:slug>/edit/ ব্যবহার করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 47 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৪৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই