অধ্যায় ৪৬: CreateView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে DetailView সম্পর্কে বিস্তারিত জানলাম। এখন আমরা CreateView সম্পর্কে বিস্তারিত জানবো। CreateView হলো Django-র একটি Class-Based View যা নতুন অবজেক্ট (New Object) তৈরি করে। এটি ফর্ম রেন্ডার করে, ডেটা ভ্যালিডেট করে, এবং ডেটাবেসে সেভ করে। এই অধ্যায়ে আমরা CreateView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• CreateView কী এবং কেন এটি দরকার
• CreateView-এর মৌলিক কাঠামো
• model Attribute
• form_class Attribute
• fields Attribute
• template_name Attribute
• success_url Attribute
• get_form() Method
• form_valid() Method
• form_invalid() Method
• get_context_data() Method
• get_success_url() Method
• CreateView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪৬.১ CreateView কী?

৪৬.১.১ CreateView-এর সংজ্ঞা

CreateView হলো Django-র একটি Class-Based View যা নতুন অবজেক্ট তৈরি করে। এটি django.views.generic.CreateView ক্লাস থেকে Inheritance নেয়। এটি ফর্ম রেন্ডার করে, POST ডেটা প্রসেস করে, এবং ডেটাবেসে নতুন রেকর্ড সংরক্ষণ করে।

সহজ ভাষায়: CreateView হলো একটি ফর্ম প্রসেসর যা ব্যবহারকারীর কাছ থেকে ডেটা নিয়ে নতুন রেকর্ড তৈরি করে।

৪৬.১.2 CreateView-এর সাদৃশ্য (Analogy)

CreateView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরি চালান। নতুন বই আসলে আপনি একটি ফর্ম পূরণ করেন—বইয়ের নাম, লেখক, আইএসবিএন, ক্যাটাগরি ইত্যাদি। ফর্ম জমা দিলে বইটি ডেটাবেসে যোগ হয়।

CreateView ঠিক তেমনই—এটি একটি ফর্ম দেখায়, ডেটা নেয়, এবং ডেটাবেসে নতুন রেকর্ড তৈরি করে।

৪৬.১.3 CreateView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Form Rendering ফর্ম রেন্ডার করে
Data Validation ডেটা ভ্যালিডেট করে
Data Saving ডেটাবেসে সেভ করে
Redirect সফল হলে Redirect করে
Error Handling ভুল হলে ফর্ম ফিরিয়ে দেয়
কাস্টমাইজযোগ্য অনেক Method Override করা যায়

৪৬.১.4 CreateView-এর ব্যবহার

ব্যবহার উদাহরণ
Blog Post Create নতুন পোস্ট তৈরি
Product Create নতুন প্রোডাক্ট তৈরি
User Registration নতুন ইউজার রেজিস্টার
Course Create নতুন কোর্স তৈরি
Order Create নতুন অর্ডার তৈরি

---

৪৬.2 CreateView-এর মৌলিক কাঠামো

৪৬.২.১ একটি সাধারণ CreateView

```python
# views.py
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

# urls.py
from django.urls import path
from .views import PostCreateView

urlpatterns = [
    path('blog/create/', PostCreateView.as_view(), name='post_create'),
]
```

৪৬.২.2 CreateView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import CreateView
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
CreateView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে CreateView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
CreateView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
CreateView ক্লাস django.views.generic.edit.CreateView-এ সংজ্ঞায়িত। এটি django.views.generic.edit.ModelFormMixin এবং django.views.generic.edit.FormView থেকে Inheritance নেয়।

Class Hierarchy:

```
CreateView
├── ModelFormMixin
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
Word 3: import CreateView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: CreateView ক্লাস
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
একটি View তৈরি করার জন্য যা নতুন Post তৈরি করবে।

⚙️ এই লাইন কী করে (What this line does):
PostCreateView নামে একটি Class তৈরি করে যা CreateView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: PostCreateView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে CreateView

───────────
Word 3: (CreateView)
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: CreateView থেকে Inheritance নেওয়ার জন্য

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
CreateView জানত না কোন Model-এ ডেটা সেভ করতে হবে।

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

⚙️ এই লাইন কী করে (What this line does):
template_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
CreateView Default Template ব্যবহার করত: app_name/model_form.html

───────────
Word 1: template_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template-এর নাম
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Default: <app_name>/<model_name>_form.html

───────────
Line 10: success_url = reverse_lazy('post_list')
────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
success_url Class Attribute সেট করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
get_absolute_url() Method ব্যবহার করত, না থাকলে Error।

───────────
Word 1: success_url
━━━━━━━━━━━━━━━━━━━
অর্থ: Success Redirect URL
উদ্দেশ্য: সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Example: '/blog/', reverse_lazy('post_list')

───────────
Lines 15-16: path('blog/create/', PostCreateView.as_view(), name='post_create')
──────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: path
━━━━━━━━━━━━━━━
অর্থ: URL Path
উদ্দেশ্য: URL pattern তৈরি করার জন্য

───────────
Word 2: 'blog/create/'
━━━━━━━━━━━━━━━━━━━
অর্থ: URL Route
উদ্দেশ্য: Create URL নির্দেশ করে

───────────
Word 3: PostCreateView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 4: name='post_create'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL-এর নাম
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

---

৪৬.3 CreateView-এর গুরুত্বপূর্ণ Attributes

৪৬.৩.১ model Attribute

```python
class ProductCreateView(CreateView):
    model = Product  # Product Model ব্যবহার করে
    form_class = ProductForm
    template_name = 'products/form.html'
    success_url = reverse_lazy('product_list')
```

৪৬.৩.২ form_class Attribute

```python
class PostCreateView(CreateView):
    model = Post
    form_class = PostForm  # Custom Form ব্যবহার করে
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
```

৪৬.৩.৩ fields Attribute (form_class না থাকলে)

```python
class CourseCreateView(CreateView):
    model = Course
    fields = ['title', 'description', 'price', 'category']  # ModelForm Auto-generate
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
```

৪৬.৩.৪ template_name Attribute

```python
class UserCreateView(CreateView):
    model = User
    form_class = UserCreationForm
    template_name = 'registration/register.html'  # Custom Template
    success_url = reverse_lazy('login')
```

৪৬.৩.৫ success_url Attribute

```python
class OrderCreateView(CreateView):
    model = Order
    form_class = OrderForm
    template_name = 'orders/form.html'
    success_url = reverse_lazy('order_list')  # Redirect to list
```

---

৪৬.4 get_form() Method

৪৬.৪.১ Form কাস্টমাইজ করা

```python
class CustomPostCreateView(CreateView):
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
        
        # Dynamic Form Fields
        if self.request.user.is_authenticated:
            form.fields['author'].initial = self.request.user
            form.fields['author'].disabled = True
        
        # Add Extra Fields
        form.fields['tags'].help_text = "Separate tags with commas"
        
        return form
```

৪৬.৪.2 get_form()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def get_form(self, form_class=None):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form কাস্টমাইজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Form Instance তৈরি করে এবং কাস্টমাইজ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Default Form ব্যবহার করত।

───────────
Line: form = form_class(self.get_form_kwargs())**
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form Instance তৈরি করার জন্য।

───────────
Line: form.fields['author'].initial = self.request.user
───────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Author Field-এ Current User সেট করার জন্য।

───────────
Line: form.fields['author'].disabled = True
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Author Field Disabled করার জন্য (User পরিবর্তন করতে পারবে না)।

───────────
Line: return form
────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form রিটার্ন করার জন্য।

---

৪৬.5 form_valid() Method

৪৬.৫.১ Form Valid হলে কাজ করা

```python
class PostCreateView(CreateView):
    """
    Post Create View with custom form_valid.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def form_valid(self, form):
        """
        Form Valid হলে অতিরিক্ত কাজ করে।
        """
        # Save without committing
        self.object = form.save(commit=False)
        
        # Set author
        self.object.author = self.request.user
        
        # Set slug
        if not self.object.slug:
            self.object.slug = slugify(self.object.title)
        
        # Save
        self.object.save()
        
        # Save ManyToMany fields
        form.save_m2m()
        
        # Messages
        messages.success(self.request, f'Post "{self.object.title}" created successfully!')
        
        # Redirect
        return super().form_valid(form)
```

৪৬.৫.2 form_valid()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def form_valid(self, form):
────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form Valid হলে অতিরিক্ত কাজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Form Data Save করে এবং অতিরিক্ত লজিক প্রয়োগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Default form_valid() চলত (শুধু Save করত)।

🧠 Internal Django Behaviour:

1. form_valid() Method ModelFormMixin থেকে আসে
2. এটি form.save() কল করে
3. success_url-এ Redirect করে

───────────
Word 1: form_valid
━━━━━━━━━━━━━━━━━━━
অর্থ: Form Valid
উদ্দেশ্য: Form Valid হলে কাজ করার জন্য

───────────
Word 2: self.object = form.save(commit=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Save without committing
উদ্দেশ্য: Database-এ Save না করে Object তৈরি করার জন্য

───────────
Line: self.object.author = self.request.user
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Author Field-এ Current User সেট করার জন্য।

───────────
Line: self.object.slug = slugify(self.object.title)
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title থেকে Slug তৈরি করার জন্য।

───────────
Line: self.object.save()
───────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Database-এ Object Save করার জন্য।

───────────
Line: form.save_m2m()
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
ManyToMany Fields Save করার জন্য (commit=False-এর পরে)।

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

৪৬.6 form_invalid() Method

৪৬.৬.১ Form Invalid হলে কাজ করা

```python
class PostCreateView(CreateView):
    """
    Post Create View with custom form_invalid.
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
        logger.error(f"Form invalid: {form.errors}")
        
        # Call parent
        return super().form_invalid(form)
```

---

৪৬.7 get_context_data() Method

৪৬.৭.১ Context-এ অতিরিক্ত ডেটা যোগ করা

```python
class PostCreateView(CreateView):
    """
    CreateView with extra context.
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
        context['title'] = 'Create New Post'
        
        # Button Text
        context['button_text'] = 'Publish'
        
        # Categories
        context['categories'] = Category.objects.all()
        
        # Tags
        context['tags'] = Tag.objects.all()
        
        return context
```

---

৪৬.8 get_success_url() Method

৪৬.৮.১ Dynamic Success URL

```python
class PostCreateView(CreateView):
    """
    CreateView with dynamic success URL.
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
        # return reverse('post_list') + '?created=true'
```

---

৪৬.9 CreateView-এর ব্যবহারিক উদাহরণ

৪৬.৯.১ Blog Post Create

```python
# views.py
from django.views.generic import CreateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from django.utils.text import slugify
from .models import Post
from .forms import PostForm

class PostCreateView(LoginRequiredMixin, CreateView):
    """
    Blog Post Create View.
    """
    model = Post
    form_class = PostForm
    template_name = 'blog/post_form.html'
    success_url = reverse_lazy('post_list')
    
    def get_form(self, form_class=None):
        """
        Form কাস্টমাইজ করে।
        """
        form = super().get_form(form_class)
        form.fields['author'].initial = self.request.user
        form.fields['author'].disabled = True
        return form
    
    def form_valid(self, form):
        """
        Form Valid হলে কাজ করে।
        """
        # Save without committing
        self.object = form.save(commit=False)
        
        # Set author
        self.object.author = self.request.user
        
        # Generate slug
        if not self.object.slug:
            self.object.slug = slugify(self.object.title)
        
        # Save
        self.object.save()
        
        # Save ManyToMany
        form.save_m2m()
        
        # Messages
        messages.success(self.request, f'Post "{self.object.title}" published!')
        
        return super().form_valid(form)
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = 'Create New Post'
        context['button_text'] = 'Publish Post'
        return context
```

৪৬.৯.2 User Registration

```python
from django.views.generic import CreateView
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User
from django.urls import reverse_lazy

class UserRegisterView(CreateView):
    """
    User Registration View.
    """
    model = User
    form_class = UserCreationForm
    template_name = 'registration/register.html'
    success_url = reverse_lazy('login')
    
    def form_valid(self, form):
        """
        Registration成功后 কাজ করে।
        """
        # Save user
        response = super().form_valid(form)
        
        # Send welcome email
        send_welcome_email(self.object.email, self.object.username)
        
        return response
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = 'Register'
        return context
```

---

───────────

📝 সারাংশ (Summary)

· CreateView নতুন Object তৈরি করে
· model কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
· form_class কোন Form ব্যবহার করতে হবে তা নির্ধারণ করে
· fields ModelForm Auto-generate-এর জন্য
· template_name কোন Template ব্যবহার করতে হবে তা নির্ধারণ করে
· success_url সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করে
· get_form() Form কাস্টমাইজ করে
· form_valid() Form Valid হলে কাজ করে
· form_invalid() Form Invalid হলে কাজ করে
· get_context_data() Context-এ অতিরিক্ত ডেটা যোগ করে
· get_success_url() Dynamic Success URL তৈরি করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
success_url ভুলে যাওয়া দিতে হবে
form_valid()-এ super() ভুলে যাওয়া কল করতে হবে
commit=False-এর পরে save_m2m() ভুলে যাওয়া ManyToMany-এর জন্য দরকার
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
LoginRequiredMixin ভুলে যাওয়া Authenticated User দরকার হলে ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. form_valid() ব্যবহার করুন: Author, Slug, Created At সেট করার জন্য।

```python
def form_valid(self, form):
    self.object = form.save(commit=False)
    self.object.author = self.request.user
    self.object.save()
    return super().form_valid(form)
```

২. LoginRequiredMixin ব্যবহার করুন: CreateView সুরক্ষিত করতে।

```python
class PostCreateView(LoginRequiredMixin, CreateView):
    # ...
```

৩. messages ব্যবহার করুন: User-কে Feedback দিন।

```python
messages.success(self.request, "Post created successfully!")
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি PostCreateView তৈরি করুন যা নতুন Post তৈরি করে।

২. form_valid() Override করে Author সেট করুন।

৩. Slug Auto-generate করুন।

৪. Success Message যোগ করুন।

৫. LoginRequiredMixin যোগ করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Post Creator

```python
# views.py
from django.views.generic import CreateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from django.utils.text import slugify
from .models import Post
from .forms import PostForm

class PostCreateView(LoginRequiredMixin, CreateView):
    model = Post
    form_class = PostForm
    template_name = 'blog/form.html'
    success_url = reverse_lazy('post_list')
    
    def get_form(self, form_class=None):
        form = super().get_form(form_class)
        form.fields['author'].initial = self.request.user
        form.fields['author'].disabled = True
        return form
    
    def form_valid(self, form):
        self.object = form.save(commit=False)
        self.object.author = self.request.user
        self.object.slug = slugify(self.object.title)
        self.object.save()
        form.save_m2m()
        messages.success(self.request, 'Post published!')
        return super().form_valid(form)
    
    def form_invalid(self, form):
        for field, errors in form.errors.items():
            for error in errors:
                messages.error(self.request, f"{field}: {error}")
        return super().form_invalid(form)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Create Post'
        context['button_text'] = 'Publish'
        return context
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ CreateView:

```python
# courses/views.py
from django.views.generic import CreateView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from django.utils.text import slugify
from .models import Course
from .forms import CourseForm

class CourseCreateView(LoginRequiredMixin, CreateView):
    model = Course
    form_class = CourseForm
    template_name = 'courses/form.html'
    success_url = reverse_lazy('course_list')
    
    def get_form(self, form_class=None):
        form = super().get_form(form_class)
        form.fields['teacher'].initial = self.request.user
        form.fields['teacher'].disabled = True
        return form
    
    def form_valid(self, form):
        self.object = form.save(commit=False)
        self.object.teacher = self.request.user
        self.object.slug = slugify(self.object.title)
        self.object.save()
        form.save_m2m()
        messages.success(self.request, f'Course "{self.object.title}" created!')
        return super().form_valid(form)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Create New Course'
        context['button_text'] = 'Create Course'
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: CreateView কী?

উত্তর: CreateView হলো Django-র একটি Class-Based View যা নতুন Object তৈরি করে। এটি ফর্ম রেন্ডার করে, ডেটা ভ্যালিডেট করে, এবং ডেটাবেসে সেভ করে।

---

প্রশ্ন ২: form_valid() কী করে?

উত্তর: form_valid() Form Valid হলে কাজ করে। এটি Override করে Author, Slug, Created At সেট করা যায়।

---

প্রশ্ন ৩: commit=False কেন ব্যবহার করবেন?

উত্তর: commit=False Database-এ Save না করে Object তৈরি করে। এতে Author, Slug ইত্যাদি সেট করার সুযোগ পাওয়া যায়।

---

প্রশ্ন ৪: form_class এবং fields-এর মধ্যে পার্থক্য কী?

উত্তর: form_class Custom Form ব্যবহার করে, fields ModelForm Auto-generate করে। form_class বেশি কাস্টমাইজযোগ্য, fields দ্রুত।

---

প্রশ্ন ৫: success_url কী?

উত্তর: success_url সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করে। reverse_lazy() ব্যবহার করা উচিত।

---

প্রশ্ন ৬: get_success_url() কী করে?

উত্তর: get_success_url() Dynamic Success URL তৈরি করে। এটি Override করে Object Detail-এ Redirect করা যায়।

---

প্রশ্ন ৭: CreateView-তে LoginRequiredMixin কেন ব্যবহার করবেন?

উত্তর: CreateView সাধারণত Authenticated User-দের জন্য। LoginRequiredMixin ব্যবহার করলে Unauthenticated User Login Page-এ Redirect হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪৬ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 46 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৪৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই