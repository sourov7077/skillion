অধ্যায় ৪৮: DeleteView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে UpdateView সম্পর্কে বিস্তারিত জানলাম। এখন আমরা DeleteView সম্পর্কে বিস্তারিত জানবো। DeleteView হলো Django-র একটি Class-Based View যা বিদ্যমান অবজেক্ট ডিলিট (Delete) করে। এটি একটি কনফার্মেশন পেজ দেখায় এবং POST রিকোয়েস্টের মাধ্যমে Object ডিলিট করে। এই অধ্যায়ে আমরা DeleteView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• DeleteView কী এবং কেন এটি দরকার
• DeleteView-এর মৌলিক কাঠামো
• model Attribute
• template_name Attribute
• context_object_name Attribute
• success_url Attribute
• pk_url_kwarg Attribute
• slug_field Attribute
• slug_url_kwarg Attribute
• get_object() Method
• delete() Method
• get_context_data() Method
• get_success_url() Method
• DeleteView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪৮.১ DeleteView কী?

৪৮.১.১ DeleteView-এর সংজ্ঞা

DeleteView হলো Django-র একটি Class-Based View যা বিদ্যমান অবজেক্ট ডিলিট (Delete) করে। এটি django.views.generic.DeleteView ক্লাস থেকে Inheritance নেয়। এটি একটি কনফার্মেশন পেজ রেন্ডার করে এবং POST রিকোয়েস্টের মাধ্যমে Object ডিলিট করে।

সহজ ভাষায়: DeleteView হলো একটি ডিলিট কনফার্মেশন পেজ যা ব্যবহারকারীকে নিশ্চিত করতে বলে—"আপনি কি এই আইটেমটি ডিলিট করতে চান?" এবং হ্যাঁ বললে আইটেমটি ডিলিট করে।

৪৮.১.2 DeleteView-এর সাদৃশ্য (Analogy)

DeleteView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরি চালান। একটি বই ডিলিট করতে হলে আপনি একটি কনফার্মেশন ডায়ালগ দেখেন—"আপনি কি এই বইটি ডিলিট করতে চান?" আপনি "হ্যাঁ" ক্লিক করলে বইটি ডিলিট হয়।

DeleteView ঠিক তেমনই—এটি একটি কনফার্মেশন পেজ দেখায় এবং নিশ্চিত হলে Object ডিলিট করে।

৪৮.১.3 DeleteView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Confirmation Page ডিলিট করার আগে কনফার্মেশন পেজ দেখায়
POST Only শুধু POST রিকোয়েস্টে ডিলিট করে
404 Handling Object না পেলে 404 Error দেয়
Redirect ডিলিট成功后 Redirect করে
Permission Check শুধু Authorized User ডিলিট করতে পারে

৪৮.১.4 DeleteView-এর ব্যবহার

ব্যবহার উদাহরণ
Blog Post Delete পোস্ট ডিলিট
Product Delete প্রোডাক্ট ডিলিট
User Delete ইউজার ডিলিট
Course Delete কোর্স ডিলিট
Comment Delete কমেন্ট ডিলিট

---

৪৮.2 DeleteView-এর মৌলিক কাঠামো

৪৮.২.১ একটি সাধারণ DeleteView

```python
# views.py
from django.views.generic import DeleteView
from django.urls import reverse_lazy
from .models import Post

class PostDeleteView(DeleteView):
    """
    Blog Post Delete View.
    """
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    context_object_name = 'post'
    success_url = reverse_lazy('post_list')

# urls.py
from django.urls import path
from .views import PostDeleteView

urlpatterns = [
    path('blog/<int:pk>/delete/', PostDeleteView.as_view(), name='post_delete'),
]
```

৪৮.২.2 DeleteView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import DeleteView
────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
DeleteView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে DeleteView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
DeleteView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
DeleteView ক্লাস django.views.generic.edit.DeleteView-এ সংজ্ঞায়িত। এটি django.views.generic.edit.DeletionMixin এবং django.views.generic.detail.SingleObjectTemplateResponseMixin থেকে Inheritance নেয়।

Class Hierarchy:

```
DeleteView
├── DeletionMixin
│   ├── delete()
│   └── get_success_url()
├── SingleObjectTemplateResponseMixin
│   └── get_template_names()
├── SingleObjectMixin
│   ├── get_object()
│   └── get_context_object_name()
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
Word 3: import DeleteView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: DeleteView ক্লাস
উদ্দেশ্য: বিদ্যমান Object ডিলিট করার জন্য

───────────
Line 2: from django.urls import reverse_lazy
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Lazy URL Reverse-এর জন্য।

───────────
Lines 4-8: class PostDeleteView(DeleteView):
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View তৈরি করার জন্য যা বিদ্যমান Post ডিলিট করবে।

⚙️ এই লাইন কী করে (What this line does):
PostDeleteView নামে একটি Class তৈরি করে যা DeleteView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: PostDeleteView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে DeleteView

───────────
Word 3: (DeleteView)
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: DeleteView থেকে Inheritance নেওয়ার জন্য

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
DeleteView জানত না কোন Model থেকে Object ডিলিট করতে হবে।

───────────
Word 1: model
━━━━━━━━━━━━━━━
অর্থ: Model
উদ্দেশ্য: কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
Type: Model Class

───────────
Line 8: template_name = 'blog/post_confirm_delete.html'
────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
template_name Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
DeleteView Default Template ব্যবহার করত: app_name/model_confirm_delete.html

───────────
Word 1: template_name
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Template-এর নাম
উদ্দেশ্য: কোন Template রেন্ডার করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Default: <app_name>/<model_name>_confirm_delete.html

───────────
Line 9: context_object_name = 'post'
────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ Object-এর নাম নির্ধারণ করার জন্য।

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
Line 10: success_url = reverse_lazy('post_list')
────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ডিলিট成功后 কোথায় Redirect করতে হবে তা নির্ধারণ করার জন্য।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
get_success_url() Method ব্যবহার করত, না থাকলে Error।

───────────
Word 1: success_url
━━━━━━━━━━━━━━━━━━━
অর্থ: Success Redirect URL
উদ্দেশ্য: ডিলিট成功后 কোথায় Redirect করতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)
Example: '/blog/', reverse_lazy('post_list')

───────────
Lines 15-16: path('blog//delete/', PostDeleteView.as_view(), name='post_delete')
────────────────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
URL-এ View ম্যাপ করার জন্য।

───────────
Word 1: 'blog//delete/'
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL Route with PK
উদ্দেশ্য: কোন Object ডিলিট করতে হবে তা নির্ধারণ করে
Example: blog/123/delete/

───────────
Word 2: PostDeleteView.as_view()
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Class থেকে View তৈরি
উদ্দেশ্য: CBV-কে ফাংশনে রূপান্তর করার জন্য

───────────
Word 3: name='post_delete'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: URL-এর নাম
উদ্দেশ্য: Template-এ এবং View-এ URL ব্যবহারের জন্য

---

৪৮.3 DeleteView-এর গুরুত্বপূর্ণ Attributes

৪৮.৩.১ model Attribute

```python
class ProductDeleteView(DeleteView):
    model = Product  # Product Model ব্যবহার করে
    template_name = 'products/confirm_delete.html'
    context_object_name = 'product'
    success_url = reverse_lazy('product_list')
```

৪৮.৩.২ template_name Attribute

```python
class PostDeleteView(DeleteView):
    model = Post
    template_name = 'blog/post_confirm_delete.html'  # Custom Template
    context_object_name = 'post'
    success_url = reverse_lazy('post_list')
```

৪৮.৩.৩ context_object_name Attribute

```python
class CourseDeleteView(DeleteView):
    model = Course
    context_object_name = 'course'  # Template-এ {{ course }}
    template_name = 'courses/confirm_delete.html'
    success_url = reverse_lazy('course_list')
```

৪৮.৩.৪ pk_url_kwarg Attribute

```python
class OrderDeleteView(DeleteView):
    model = Order
    pk_url_kwarg = 'order_id'  # URL-এ 'order_id' নামে PK
    template_name = 'orders/confirm_delete.html'
    success_url = reverse_lazy('order_list')

# urls.py
urlpatterns = [
    path('order/<int:order_id>/delete/', OrderDeleteView.as_view(), name='order_delete'),
]
```

৪৮.৩.৫ slug_field এবং slug_url_kwarg Attributes

```python
class PostDeleteView(DeleteView):
    model = Post
    slug_field = 'slug'  # Model-এর Slug Field
    slug_url_kwarg = 'slug'  # URL-এ Slug Parameter
    template_name = 'blog/confirm_delete.html'
    success_url = reverse_lazy('post_list')

# urls.py
urlpatterns = [
    path('blog/<slug:slug>/delete/', PostDeleteView.as_view(), name='post_delete'),
]
```

---

৪৮.4 get_object() Method

৪৮.৪.১ Object Fetching কাস্টমাইজ করা

```python
class CustomPostDeleteView(DeleteView):
    """
    Custom Object Fetching with Permission Check.
    """
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    context_object_name = 'post'
    success_url = reverse_lazy('post_list')
    
    def get_object(self, queryset=None):
        """
        Object Fetching with Permission Check.
        """
        # Get object
        obj = super().get_object(queryset)
        
        # Permission Check (শুধু Author ডিলিট করতে পারে)
        if obj.author != self.request.user:
            messages.error(self.request, "You don't have permission to delete this post.")
            raise Http404("You don't have permission to delete this post.")
        
        return obj
```

৪৮.৪.2 get_object()-এর লাইন-বাই-লাইন ব্যাখ্যা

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

৪৮.5 delete() Method

৪৮.৫.১ Delete কাস্টমাইজ করা

```python
class CustomPostDeleteView(DeleteView):
    """
    Custom Delete with extra logic.
    """
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    context_object_name = 'post'
    success_url = reverse_lazy('post_list')
    
    def delete(self, request, *args, **kwargs):
        """
        Delete কাস্টমাইজ করে।
        """
        # Object পেতে
        self.object = self.get_object()
        
        # Object Title সংরক্ষণ (Message-এর জন্য)
        title = self.object.title
        
        # Delete
        response = super().delete(request, *args, **kwargs)
        
        # Success Message
        messages.success(self.request, f'Post "{title}" deleted successfully!')
        
        return response
```

৪৮.৫.2 delete()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def delete(self, request, *args, kwargs):
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Delete Process কাস্টমাইজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Object ডিলিট করে এবং অতিরিক্ত লজিক প্রয়োগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Default delete() Method চলত।

───────────
Word 1: delete
━━━━━━━━━━━━━━━━
অর্থ: ডিলিট
উদ্দেশ্য: Object ডিলিট করার জন্য

───────────
Line: self.object = self.get_object()
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object পেতে।

───────────
Line: title = self.object.title
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Message-এর জন্য Object Title সংরক্ষণ করার জন্য।

───────────
**Line: response = super().delete(request, *args, kwargs)
─────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Class-এর delete() কল করে Object ডিলিট করার জন্য।

───────────
Line: messages.success(...)
───────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Success Message যোগ করার জন্য।

───────────
Line: return response
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Response রিটার্ন করার জন্য।

---

৪৮.6 get_context_data() Method

৪৮.৬.১ Context-এ অতিরিক্ত ডেটা যোগ করা

```python
class PostDeleteView(DeleteView):
    """
    DeleteView with extra context.
    """
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    context_object_name = 'post'
    success_url = reverse_lazy('post_list')
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        
        # Title
        context['title'] = f'Delete: {self.object.title}'
        
        # Cancel URL
        context['cancel_url'] = reverse('post_detail', kwargs={'slug': self.object.slug})
        
        # Object Type
        context['object_type'] = 'Post'
        
        # Warning Message
        context['warning'] = 'This action cannot be undone!'
        
        return context
```

---

৪৮.7 get_success_url() Method

৪৮.৭.১ Dynamic Success URL

```python
class PostDeleteView(DeleteView):
    """
    DeleteView with dynamic success URL.
    """
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    context_object_name = 'post'
    
    def get_success_url(self):
        """
        Dynamic Success URL তৈরি করে।
        """
        # List-এ Redirect
        return reverse('post_list')
        
        # অথবা Query Parameter সহ
        # return reverse('post_list') + '?deleted=true'
```

---

৪৮.8 DeleteView-এর ব্যবহারিক উদাহরণ

৪৮.৮.১ Blog Post Delete

```python
# views.py
from django.views.generic import DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from .models import Post

class PostDeleteView(LoginRequiredMixin, DeleteView):
    """
    Blog Post Delete View.
    """
    model = Post
    template_name = 'blog/post_confirm_delete.html'
    context_object_name = 'post'
    success_url = reverse_lazy('post_list')
    
    def get_object(self, queryset=None):
        """
        Object Fetching with Permission Check.
        """
        obj = super().get_object(queryset)
        
        # Only author can delete
        if obj.author != self.request.user:
            messages.error(self.request, "You don't have permission to delete this post.")
            raise Http404("You don't have permission to delete this post.")
        
        return obj
    
    def delete(self, request, *args, **kwargs):
        """
        Delete with success message.
        """
        self.object = self.get_object()
        title = self.object.title
        
        response = super().delete(request, *args, **kwargs)
        
        messages.success(self.request, f'Post "{title}" deleted successfully!')
        
        return response
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = f'Delete: {self.object.title}'
        context['cancel_url'] = reverse('post_detail', kwargs={'slug': self.object.slug})
        context['warning'] = 'This action cannot be undone!'
        return context
```

৪৮.৮.2 Comment Delete

```python
from django.views.generic import DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from .models import Comment

class CommentDeleteView(LoginRequiredMixin, DeleteView):
    """
    Comment Delete View.
    """
    model = Comment
    template_name = 'comments/confirm_delete.html'
    context_object_name = 'comment'
    
    def get_object(self, queryset=None):
        """
        Object Fetching with Permission Check.
        """
        obj = super().get_object(queryset)
        
        # Only author or post author can delete
        if obj.author != self.request.user and obj.post.author != self.request.user:
            messages.error(self.request, "You don't have permission to delete this comment.")
            raise Http404("You don't have permission to delete this comment.")
        
        return obj
    
    def get_success_url(self):
        """
        Dynamic Success URL.
        """
        return reverse('post_detail', kwargs={'slug': self.object.post.slug})
```

---

৪৮.9 DeleteView Template

৪৮.৯.১ Confirm Delete Template

```html
<!-- blog/post_confirm_delete.html -->
{% extends 'base.html' %}

{% block title %}{{ title }}{% endblock %}

{% block content %}
<div class="container">
    <div class="delete-confirmation">
        <h1>Delete Post</h1>
        
        <div class="alert alert-danger">
            <p><strong>Warning:</strong> {{ warning }}</p>
        </div>
        
        <p>Are you sure you want to delete the post <strong>"{{ post.title }}"</strong>?</p>
        
        <div class="post-details">
            <p><strong>Author:</strong> {{ post.author }}</p>
            <p><strong>Created:</strong> {{ post.created_at|date:"F d, Y" }}</p>
            <p><strong>Comments:</strong> {{ post.comments.count }}</p>
        </div>
        
        <form method="post">
            {% csrf_token %}
            <div class="form-actions">
                <button type="submit" class="btn btn-danger">
                    <i class="fas fa-trash"></i> Yes, Delete
                </button>
                <a href="{{ cancel_url }}" class="btn btn-secondary">
                    Cancel
                </a>
            </div>
        </form>
    </div>
</div>
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· DeleteView বিদ্যমান Object ডিলিট করে
· model কোন Model ব্যবহার করতে হবে তা নির্ধারণ করে
· template_name কোন Template ব্যবহার করতে হবে তা নির্ধারণ করে
· context_object_name Template-এ Variable-এর নাম নির্ধারণ করে
· success_url ডিলিট成功后 কোথায় Redirect করতে হবে তা নির্ধারণ করে
· get_object() Object Fetching কাস্টমাইজ করে
· delete() Delete Process কাস্টমাইজ করে
· get_context_data() Context-এ অতিরিক্ত ডেটা যোগ করে
· get_success_url() Dynamic Success URL তৈরি করে
· POST Only শুধু POST রিকোয়েস্টে ডিলিট করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
success_url ভুলে যাওয়া দিতে হবে
get_object()-এ Permission Check না করা Author Check করুন
delete()-এ super() ভুলে যাওয়া কল করতে হবে
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
GET রিকোয়েস্টে ডিলিট করার চেষ্টা POST ব্যবহার করুন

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

২. delete() ব্যবহার করুন: Success Message যোগ করতে।

```python
def delete(self, request, *args, **kwargs):
    self.object = self.get_object()
    title = self.object.title
    response = super().delete(request, *args, **kwargs)
    messages.success(request, f'"{title}" deleted!')
    return response
```

৩. Cancel URL যোগ করুন: User-কে ফিরে যাওয়ার অপশন দিন।

```python
context['cancel_url'] = reverse('post_detail', kwargs={'slug': self.object.slug})
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি PostDeleteView তৈরি করুন যা বিদ্যমান Post ডিলিট করে।

২. get_object() Override করে Author Permission Check করুন।

৩. delete() Override করে Success Message যোগ করুন।

৪. get_context_data() Override করে Cancel URL যোগ করুন।

৫. LoginRequiredMixin যোগ করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Post Deleter

```python
# views.py
from django.views.generic import DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from .models import Post

class PostDeleteView(LoginRequiredMixin, DeleteView):
    model = Post
    template_name = 'blog/confirm_delete.html'
    context_object_name = 'post'
    success_url = reverse_lazy('post_list')
    
    def get_object(self, queryset=None):
        obj = super().get_object(queryset)
        if obj.author != self.request.user:
            messages.error(self.request, "Permission denied!")
            raise Http404
        return obj
    
    def delete(self, request, *args, **kwargs):
        self.object = self.get_object()
        title = self.object.title
        response = super().delete(request, *args, **kwargs)
        messages.success(request, f'Post "{title}" deleted!')
        return response
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = f'Delete: {self.object.title}'
        context['cancel_url'] = reverse('post_detail', kwargs={'slug': self.object.slug})
        context['warning'] = 'This action cannot be undone!'
        return context
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ DeleteView:

```python
# courses/views.py
from django.views.generic import DeleteView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from .models import Course

class CourseDeleteView(LoginRequiredMixin, DeleteView):
    model = Course
    template_name = 'courses/confirm_delete.html'
    context_object_name = 'course'
    success_url = reverse_lazy('course_list')
    
    def get_object(self, queryset=None):
        obj = super().get_object(queryset)
        # Only teacher can delete
        if obj.teacher != self.request.user:
            messages.error(self.request, "You don't have permission to delete this course.")
            raise Http404
        return obj
    
    def delete(self, request, *args, **kwargs):
        self.object = self.get_object()
        title = self.object.title
        response = super().delete(request, *args, **kwargs)
        messages.success(request, f'Course "{title}" deleted!')
        return response
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = f'Delete: {self.object.title}'
        context['cancel_url'] = reverse('course_detail', kwargs={'pk': self.object.pk})
        context['warning'] = 'This action cannot be undone!'
        return context
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: DeleteView কী?

উত্তর: DeleteView হলো Django-র একটি Class-Based View যা বিদ্যমান Object ডিলিট করে। এটি একটি কনফার্মেশন পেজ দেখায় এবং POST রিকোয়েস্টের মাধ্যমে Object ডিলিট করে।

---

প্রশ্ন ২: DeleteView কেন POST ব্যবহার করে?

উত্তর: DeleteView POST ব্যবহার করে কারণ GET রিকোয়েস্টে ডিলিট করা নিরাপদ নয়। CSRF সুরক্ষার জন্য POST প্রয়োজন।

---

প্রশ্ন ৩: get_object() কেন Override করবেন?

উত্তর: get_object() Override করে Permission Check, Custom Query, বা অতিরিক্ত লজিক প্রয়োগ করা যায়।

---

প্রশ্ন ৪: DeleteView-এ কীভাবে Permission Check করবেন?

উত্তর: get_object() Method Override করে Author বা Role Check করতে পারেন।

```python
def get_object(self, queryset=None):
    obj = super().get_object(queryset)
    if obj.author != self.request.user:
        raise Http404
    return obj
```

---

প্রশ্ন ৫: delete() Method কী করে?

উত্তর: delete() Method Object ডিলিট করে। এটি Override করে Success Message যোগ করা যায়।

---

প্রশ্ন ৬: DeleteView-তে success_url কী?

উত্তর: success_url ডিলিট成功后 কোথায় Redirect করতে হবে তা নির্ধারণ করে। reverse_lazy() ব্যবহার করা উচিত।

---

প্রশ্ন ৭: DeleteView-তে কীভাবে Cancel URL যোগ করবেন?

উত্তর: get_context_data() Method Override করে Cancel URL যোগ করতে পারেন।

```python
def get_context_data(self, **kwargs):
    context = super().get_context_data(**kwargs)
    context['cancel_url'] = reverse('post_detail', kwargs={'slug': self.object.slug})
    return context
```

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪৮ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 48 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৪৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই