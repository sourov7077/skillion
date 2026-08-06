━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৬: অ্যাডমিন ইনলাইন মডেল (Admin Inline Models)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা অ্যাডমিন অ্যাকশন সম্পর্কে শিখেছি। এই অধ্যায়ে আমরা অ্যাডমিনের আরেকটি অত্যন্ত গুরুত্বপূর্ণ ফিচার — ইনলাইন মডেল (Inline Models) — এর বিস্তারিত আলোচনা করব। ইনলাইন মডেল ব্যবহার করে আপনি একটি প্যারেন্ট মডেলের অ্যাড/এডিট পৃষ্ঠায় সম্পর্কিত চাইল্ড মডেলের ডেটা দেখাতে এবং এডিট করতে পারেন। এটি সম্পর্কিত ডেটা ম্যানেজমেন্টকে অত্যন্ত সহজ এবং ব্যবহারকারী-বান্ধব করে তোলে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• ইনলাইন মডেল কী এবং কেন গুরুত্বপূর্ণ
• TabularInline এবং StackedInline-এর পার্থক্য
• ইনলাইন ক্লাস তৈরি এবং কনফিগারেশন
• extra, max_num, min_num অপশন
• ইনলাইনে fields এবং exclude ব্যবহার
• ইনলাইনে readonly_fields ব্যবহার
• ইনলাইনে classes এবং CSS কাস্টমাইজেশন
• ইনলাইনে ordering এবং sortable
• ইনলাইনে form এবং formset ব্যবহার
• ইনলাইনে can_delete এবং can_add
• ইনলাইনে get_queryset() ওভাররাইড
• ইনলাইনে save_model() এবং save_formset()
• ইনলাইনে get_extra(), get_max_num(), get_min_num()
• ইনলাইনে get_fields(), get_readonly_fields()
• নেস্টেড ইনলাইন (ইনলাইনের ভিতরে ইনলাইন)
• ইনলাইন পারফরম্যান্স অপটিমাইজেশন
• ইনলাইনের সীমাবদ্ধতা এবং সমাধান

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১৬.১ ইনলাইন মডেল কী?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.১.১ ইনলাইনের সংজ্ঞা এবং গুরুত্ব

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ইনলাইন মডেল হলো Django অ্যাডমিনের একটি ফিচার যা একটি প্যারেন্ট মডেলের অ্যাড/এডিট পৃষ্ঠায় সম্পর্কিত চাইল্ড মডেলের ডেটা প্রদর্শন এবং সম্পাদনা করতে দেয়। উদাহরণস্বরূপ, একটি Post মডেলের এডিট পৃষ্ঠায় আপনি Comment মডেলের সব কমেন্ট দেখতে এবং এডিট করতে পারেন।

ইনলাইনের গুরুত্ব:
১. সম্পর্কিত ডেটা একসাথে: প্যারেন্ট এবং চাইল্ড ডেটা একই পৃষ্ঠায় ম্যানেজ করা যায়
২. ব্যবহারকারী-বান্ধব: আলাদাভাবে চাইল্ড মডেল এডিট করতে হয় না
৩. ডেটা ইন্টিগ্রিটি: প্যারেন্টের সাথে চাইল্ডের সম্পর্ক বজায় থাকে
৪. দ্রুত ডেটা এন্ট্রি: একসাথে একাধিক চাইল্ড রেকর্ড যোগ করা যায়
৫. ওয়ার্কফ্লো উন্নত: জটিল ডেটা স্ট্রাকচার সহজে ম্যানেজ করা যায়

Django Source Code থেকে:

```python
# django/contrib/admin/options.py

class InlineModelAdmin(BaseModelAdmin):
    """
    Defines options for inline editing of related models.
    """
    model = None
    fk_name = None
    formset = BaseInlineFormSet
    extra = 3
    max_num = None
    min_num = None
    can_delete = True
    can_add = True
    # ... আরও অপশন
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.১.২ TabularInline এবং StackedInline-এর পার্থক্য

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django দুই ধরনের ইনলাইন প্রদান করে:

বৈশিষ্ট্য TabularInline StackedInline
ডিসপ্লে টেবিল ফরম্যাট (সারি আকারে) স্ট্যাকড ফরম্যাট (ব্লক আকারে)
জায়গা কম জায়গা নেয় বেশি জায়গা নেয়
উপযুক্ত বেশি ডেটা দেখানোর জন্য বিস্তারিত ডেটা দেখানোর জন্য
স্পিড দ্রুত স্ক্রোল ধীর স্ক্রোল
কাস্টমাইজেশন সীমিত বেশি (প্রতিটি ব্লক আলাদা)

TabularInline উদাহরণ:

```
┌─────────────────────────────────────────────────────────────┐
│ Comments                                                   │
│ Author    │ Content              │ Approved │ Created At   │
│───────────┼──────────────────────┼──────────┼──────────────│
│ John      │ Great post!         │ ☑       │ 2024-12-25   │
│ Jane      │ Very informative    │ ☐       │ 2024-12-26   │
│ [New]     │ [_______________]   │ ☐       │              │
└─────────────────────────────────────────────────────────────┘
```

StackedInline উদাহরণ:

```
┌─────────────────────────────────────────────────────────────┐
│ Comments                                                   │
│ ┌───────────────────────────────────────────────────────┐ │
│ │ Author: [John]                                       │ │
│ │ Content: [Great post!]                               │ │
│ │ Approved: [☑]                                       │ │
│ │ Created At: 2024-12-25                              │ │
│ │ [Delete]                                             │ │
│ └───────────────────────────────────────────────────────┘ │
│ ┌───────────────────────────────────────────────────────┐ │
│ │ Author: [Jane]                                       │ │
│ │ Content: [Very informative]                          │ │
│ │ Approved: [☐]                                       │ │
│ │ Created At: 2024-12-26                              │ │
│ │ [Delete]                                             │ │
│ └───────────────────────────────────────────────────────┘ │
│ [+] Add another Comment                                   │
└─────────────────────────────────────────────────────────────┘
```

---

১১৬.২ বেসিক ইনলাইন তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.২.১ একটি সাধারণ ইনলাইন তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name='comments')
    author = models.CharField(max_length=100)
    content = models.TextField()
    is_approved = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"Comment by {self.author}"

# admin.py
from django.contrib import admin
from .models import Post, Comment

class CommentInline(admin.TabularInline):
    """Comment মডেলের জন্য TabularInline"""
    model = Comment
    extra = 1  # কয়টি খালি ফর্ম দেখাবে
    fields = ('author', 'content', 'is_approved')
    readonly_fields = ('created_at',)

class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'created_at')
    inlines = [CommentInline]  # ইনলাইন রেজিস্টার

admin.site.register(Post, PostAdmin)
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-6: CommentInline ক্লাস
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
```

· উদ্দেশ্য: Comment মডেলের জন্য ইনলাইন কনফিগারেশন তৈরি করা
· TabularInline: টেবিল ফরম্যাটে দেখাবে
· StackedInline: স্ট্যাকড ফরম্যাটে দেখাবে (বিকল্প)

Line 2: model
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
model = Comment
```

· উদ্দেশ্য: কোন মডেল ইনলাইন হিসেবে দেখাবে
· বাধ্যতামূলক: ইনলাইন ক্লাসে model সেট করা আবশ্যক

Line 3: extra
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
extra = 1
```

· উদ্দেশ্য: কয়টি খালি ফর্ম ইউজারকে দেখাবে
· ডিফল্ট: ৩
· কীভাবে কাজ করে: ইউজার নতুন কমেন্ট যোগ করতে ১টি খালি ফর্ম দেখবে

Line 4: fields
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
fields = ('author', 'content', 'is_approved')
```

· উদ্দেশ্য: ইনলাইন ফর্মে কোন ফিল্ডগুলো দেখাবে
· অর্ডার: এই ক্রমেই ফর্মে দেখাবে
· ডিফল্ট: মডেলের সব ফিল্ড

Line 5: readonly_fields
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
readonly_fields = ('created_at',)
```

· উদ্দেশ্য: কোন ফিল্ডগুলো রিড-অনলি হবে
· কার্যকারিতা: created_at ইউজার এডিট করতে পারবে না (অটো-জেনারেটেড)

Line 6: PostAdmin-এ inlines
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
inlines = [CommentInline]
```

· উদ্দেশ্য: Post মডেলের অ্যাড/এডিট পৃষ্ঠায় CommentInline দেখাবে
· একাধিক: একাধিক ইনলাইন যোগ করা যায়

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.২.২ StackedInline ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.StackedInline):
    """Comment মডেলের জন্য StackedInline"""
    model = Comment
    extra = 2
    fields = ('author', 'content', 'is_approved', 'created_at')
    readonly_fields = ('created_at',)
    
    # অতিরিক্ত কাস্টমাইজেশন
    classes = ('collapse',)  # Collapsible সেকশন
    template = 'admin/edit_inline/stacked.html'  # কাস্টম টেমপ্লেট
```

StackedInline-এর সুবিধা:

· বেশি জায়গা নেয় কিন্তু বিস্তারিত দেখায়
· প্রতিটি ইনলাইন ব্লক আলাদা (পড়তে সহজ)
· অনেক ফিল্ড থাকলে ভালো
· কাস্টমাইজেশন বেশি সম্ভব

---

১১৬.৩ ইনলাইন কনফিগারেশন অপশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৩.১ extra, max_num, min_num

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 2        # ২টি খালি ফর্ম দেখাবে
    max_num = 10     # সর্বোচ্চ ১০টি কমেন্ট
    min_num = 1      # কমপক্ষে ১টি কমেন্ট থাকতে হবে
```

extra:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: কয়টি খালি ফর্ম দেখাবে
· ডিফল্ট: ৩
· কীভাবে কাজ করে: ইউজার নতুন রেকর্ড যোগ করতে পারে
· উদাহরণ: extra=0 দিলে কোনো খালি ফর্ম দেখাবে না

max_num:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: সর্বোচ্চ কয়টি ইনলাইন ফর্ম থাকতে পারে
· ডিফল্ট: None (সীমাহীন)
· কীভাবে কাজ করে: max_num-এর বেশি ইনলাইন যোগ করা যাবে না
· উদাহরণ: max_num=5 দিলে সর্বোচ্চ ৫টি কমেন্ট

min_num:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: সর্বনিম্ন কয়টি ইনলাইন ফর্ম থাকতে হবে
· ডিফল্ট: None (শূন্য হতে পারে)
· কীভাবে কাজ করে: min_num-এর কম ইনলাইন থাকলে ভ্যালিডেশন এরর দেবে
· উদাহরণ: min_num=1 দিলে কমপক্ষে ১টি কমেন্ট থাকতে হবে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৩.২ can_delete এবং can_add

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    can_delete = True   # ইউজার ইনলাইন ডিলিট করতে পারবে
    can_add = True      # ইউজার নতুন ইনলাইন যোগ করতে পারবে
```

can_delete:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: ইউজার ইনলাইন রেকর্ড ডিলিট করতে পারবে কিনা
· ডিফল্ট: True
· False দিলে: ডিলিট চেকবক্স দেখাবে না

can_add:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: ইউজার নতুন ইনলাইন রেকর্ড যোগ করতে পারবে কিনা
· ডিফল্ট: True
· False দিলে: "Add another" বাটন দেখাবে না

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৩.৩ fields এবং exclude

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    # fields — শুধু এই ফিল্ডগুলো দেখাবে
    fields = ('author', 'content', 'is_approved', 'created_at')
    
    # অথবা exclude — এই ফিল্ডগুলো বাদ দেবে
    exclude = ('updated_at', 'ip_address')
    
    # অথবা fieldsets ব্যবহার
    fieldsets = (
        ('Comment Details', {
            'fields': ('author', 'content')
        }),
        ('Status', {
            'fields': ('is_approved', 'created_at')
        }),
    )
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৩.৪ readonly_fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    readonly_fields = ('created_at', 'updated_at', 'author_ip')
```

readonly_fields-এর ব্যবহার:

· অটো-জেনারেটেড ফিল্ড (created_at, updated_at)
· নিরাপত্তার কারণে এডিট না করা উচিত এমন ফিল্ড
· কম্পিউটেড ফিল্ড (ক্যালকুলেটেড ভ্যালু)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৩.৫ ordering এবং sortable

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    ordering = ('-created_at',)  # ডিসেন্ডিং অর্ডার (নতুন প্রথমে)
    # অথবা
    ordering = ('author', 'created_at')  # author অনুযায়ী, তারপর created_at
```

sortable_by:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    sortable_by = ('author', 'created_at')  # কোন ফিল্ড দিয়ে সর্ট করা যাবে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৩.৬ classes এবং CSS কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    classes = ('collapse',)  # Collapsible সেকশন
    # অথবা
    classes = ('wide', 'collapse')  # একাধিক ক্লাস
```

Django CSS ক্লাসসমূহ:

· collapse — Collapsible সেকশন (ক্লিক করে খোলা/বন্ধ করা যায়)
· wide — প্রশস্ত ফর্ম
· extrapretty — অতিরিক্ত স্টাইলিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৩.৭ form এবং formset

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django import forms
from .models import Comment

class CommentForm(forms.ModelForm):
    class Meta:
        model = Comment
        fields = ('author', 'content', 'is_approved')
    
    def clean_content(self):
        content = self.cleaned_data['content']
        if len(content) < 10:
            raise forms.ValidationError("Content must be at least 10 characters.")
        return content

class CommentInline(admin.TabularInline):
    model = Comment
    form = CommentForm  # কাস্টম ফর্ম ব্যবহার
```

formset ব্যবহার:

```python
from django.forms.models import BaseInlineFormSet

class CommentFormSet(BaseInlineFormSet):
    def clean(self):
        """সব ফর্মের ডেটা ভ্যালিডেশন"""
        super().clean()
        authors = []
        for form in self.forms:
            if form.cleaned_data and not form.cleaned_data.get('DELETE', False):
                author = form.cleaned_data.get('author')
                if author in authors:
                    raise forms.ValidationError("Duplicate author names are not allowed.")
                authors.append(author)

class CommentInline(admin.TabularInline):
    model = Comment
    formset = CommentFormSet  # কাস্টম ফর্মসেট ব্যবহার
```

---

১১৬.৪ ডাইনামিক ইনলাইন মেথড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৪.১ get_extra(), get_max_num(), get_min_num()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 3  # ডিফল্ট
    
    def get_extra(self, request, obj=None, **kwargs):
        """ইউজার-ভিত্তিক ডাইনামিক extra"""
        if obj:  # বিদ্যমান পোস্ট
            # যদি পোস্টে কমেন্ট সংখ্যা ৫-এর বেশি হয়, extra কমিয়ে ০ দিন
            if obj.comments.count() > 5:
                return 0
            return 1
        return 3  # নতুন পোস্ট তৈরিতে ৩টি খালি ফর্ম
    
    def get_max_num(self, request, obj=None, **kwargs):
        """ইউজার-ভিত্তিক ডাইনামিক max_num"""
        if request.user.is_superuser:
            return None  # সুপার ইউজার সীমাহীন
        return 5  # সাধারণ ইউজার সর্বোচ্চ ৫টি কমেন্ট
    
    def get_min_num(self, request, obj=None, **kwargs):
        """ইউজার-ভিত্তিক ডাইনামিক min_num"""
        if obj and obj.is_featured:  # ফিচার্ড পোস্টে কমপক্ষে ১টি কমেন্ট
            return 1
        return 0
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৪.২ get_fields() এবং get_readonly_fields()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def get_fields(self, request, obj=None):
        """ইউজার-ভিত্তিক ডাইনামিক fields"""
        if request.user.is_superuser:
            return ('author', 'content', 'is_approved', 'created_at', 'ip_address')
        return ('author', 'content', 'is_approved')
    
    def get_readonly_fields(self, request, obj=None):
        """ইউজার-ভিত্তিক ডাইনামিক readonly_fields"""
        if obj:  # বিদ্যমান কমেন্ট এডিট
            return ('created_at',)
        return ()  # নতুন কমেন্ট তৈরি
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৪.৩ get_queryset()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def get_queryset(self, request):
        """ইনলাইনে দেখানো ডেটা ফিল্টার"""
        qs = super().get_queryset(request)
        if request.user.is_superuser:
            return qs  # সুপার ইউজার সব কমেন্ট দেখে
        # সাধারণ ইউজার শুধু অ্যাপ্রুভড কমেন্ট দেখে
        return qs.filter(is_approved=True)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৪.৪ get_formset()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def get_formset(self, request, obj=None, **kwargs):
        """ডাইনামিক formset কনফিগারেশন"""
        formset = super().get_formset(request, obj, **kwargs)
        if obj:  # বিদ্যমান পোস্ট
            # কিছু ফিল্ড ডিসেবল করা
            formset.form.base_fields['author'].disabled = True
        return formset
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৪.৫ has_add_permission() এবং has_delete_permission()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def has_add_permission(self, request, obj=None):
        """নতুন কমেন্ট যোগ করার পারমিশন"""
        if obj and obj.is_archived:
            return False  # আর্কাইভ পোস্টে কমেন্ট যোগ করা যাবে না
        return super().has_add_permission(request, obj)
    
    def has_delete_permission(self, request, obj=None):
        """কমেন্ট ডিলিট করার পারমিশন"""
        if request.user.is_superuser:
            return True
        # সাধারণ ইউজার শুধু নিজের কমেন্ট ডিলিট করতে পারবে
        if obj and obj.author == request.user.username:
            return True
        return False
```

---

১১৬.৫ নেস্টেড ইনলাইন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৫.১ ইনলাইনের ভিতরে ইনলাইন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django ডিফল্টভাবে নেস্টেড ইনলাইন সাপোর্ট করে না, কিন্তু আপনি থার্ড-পার্টি প্যাকেজ ব্যবহার করতে পারেন অথবা কাস্টম টেমপ্লেট তৈরি করতে পারেন:

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200)

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE, related_name='comments')
    author = models.CharField(max_length=100)
    content = models.TextField()

class Reply(models.Model):
    comment = models.ForeignKey(Comment, on_delete=models.CASCADE, related_name='replies')
    author = models.CharField(max_length=100)
    content = models.TextField()
```

সরাসরি নেস্টেড ইনলাইন সম্ভব নয়, তাই সমাধান:

১. ইনলাইন ফর্মে কাস্টম ফিল্ড যোগ করা:

```python
class ReplyInline(admin.TabularInline):
    model = Reply
    extra = 1
    fields = ('author', 'content')

class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1
    fields = ('author', 'content')
    # ❌ ReplyInline সরাসরি যোগ করা যায় না
```

২. থার্ড-পার্টি প্যাকেজ ব্যবহার (django-nested-admin):

```python
# pip install django-nested-admin

from django.contrib import admin
from nested_admin import NestedTabularInline, NestedStackedInline, NestedModelAdmin

class ReplyInline(NestedTabularInline):
    model = Reply
    extra = 1

class CommentInline(NestedTabularInline):
    model = Comment
    extra = 1
    inlines = [ReplyInline]  # ✅ নেস্টেড ইনলাইন

class PostAdmin(NestedModelAdmin):
    inlines = [CommentInline]
```

৩. কাস্টম টেমপ্লেট ব্যবহার:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    template = 'admin/edit_inline/custom_stacked.html'  # কাস্টম টেমপ্লেট
```

---

১১৬.৬ ইনলাইন পারফরম্যান্স অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৬.১ select_related এবং prefetch_related

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def get_queryset(self, request):
        """অপটিমাইজড কোয়েরিসেট"""
        qs = super().get_queryset(request)
        return qs.select_related('post', 'author').prefetch_related('replies')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৬.২ only() ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def get_queryset(self, request):
        """শুধু প্রয়োজনীয় ফিল্ড লোড"""
        qs = super().get_queryset(request)
        return qs.only('id', 'author', 'content', 'is_approved', 'created_at')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৬.৩ bulk_create এবং bulk_update

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def save_formset(self, request, form, formset, change):
        """ইনলাইন ফর্মসেট সেভ করার সময় bulk অপারেশন"""
        instances = formset.save(commit=False)
        
        # বাল্ক তৈরি
        new_instances = [instance for instance in instances if not instance.pk]
        if new_instances:
            Comment.objects.bulk_create(new_instances)
        
        # বাল্ক আপডেট
        existing_instances = [instance for instance in instances if instance.pk]
        if existing_instances:
            Comment.objects.bulk_update(existing_instances, ['content', 'is_approved'])
        
        formset.save_m2m()  # ManyToMany-এর জন্য
```

---

১১৬.৭ ইনলাইন ফর্ম কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৭.১ ইনলাইনে কাস্টম ফর্ম ভ্যালিডেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django import forms
from django.core.exceptions import ValidationError

class CommentForm(forms.ModelForm):
    class Meta:
        model = Comment
        fields = ('author', 'content', 'is_approved')
    
    def clean_content(self):
        """কন্টেন্ট ভ্যালিডেশন"""
        content = self.cleaned_data.get('content')
        if len(content) < 10:
            raise ValidationError("Content must be at least 10 characters long.")
        if len(content) > 1000:
            raise ValidationError("Content must be at most 1000 characters.")
        # স্প্যাম চেক
        spam_words = ['viagra', 'casino', 'porn']
        for word in spam_words:
            if word in content.lower():
                raise ValidationError(f"Content contains spam word: {word}")
        return content
    
    def clean(self):
        """একাধিক ফিল্ডের ভ্যালিডেশন"""
        cleaned_data = super().clean()
        author = cleaned_data.get('author')
        content = cleaned_data.get('content')
        
        if author and content:
            if author.lower() in content.lower():
                raise ValidationError("Content cannot contain author name.")
        
        return cleaned_data

class CommentInline(admin.TabularInline):
    model = Comment
    form = CommentForm
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৭.২ ইনলাইনে কাস্টম উইজেট

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django import forms

class CommentForm(forms.ModelForm):
    class Meta:
        model = Comment
        fields = ('author', 'content', 'is_approved')
        widgets = {
            'content': forms.Textarea(attrs={'rows': 4, 'cols': 60, 'class': 'vLargeTextField'}),
            'author': forms.TextInput(attrs={'class': 'vTextField'}),
        }

class CommentInline(admin.TabularInline):
    model = Comment
    form = CommentForm
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৭.৩ ইনলাইনে JavaScript এবং CSS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    class Media:
        css = {
            'all': ('css/inline_custom.css',)
        }
        js = ('js/inline_custom.js',)
```

inline_custom.js:

```javascript
(function($) {
    $(document).ready(function() {
        // ইনলাইন ফর্ম কাস্টমাইজেশন
        $('.inline-group .add-row a').on('click', function() {
            // নতুন ইনলাইন যোগ করার সময়
            alert('Adding new comment...');
        });
        
        // কন্টেন্ট ফিল্ডের ক্যারেক্টার কাউন্ট
        $('.field-content textarea').on('keyup', function() {
            var count = $(this).val().length;
            var remaining = 1000 - count;
            if (remaining < 0) {
                $(this).css('border-color', 'red');
            } else {
                $(this).css('border-color', '');
            }
        });
    });
})(django.jQuery);
```

---

১১৬.৮ ইনলাইন ফর্মসেট কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৮.১ save_formset() ওভাররাইড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def save_formset(self, request, form, formset, change):
        """
        ইনলাইন ফর্মসেট সেভ করার সময় কাস্টম লজিক
        """
        # ১. ফর্মসেট সেভ করুন (commit=False)
        instances = formset.save(commit=False)
        
        # ২. প্রতিটি ইনস্ট্যান্স প্রসেস করুন
        for instance in instances:
            # অটো-ফিল্ড পপুলেট
            if not instance.author_ip:
                instance.author_ip = request.META.get('REMOTE_ADDR')
            
            # স্প্যাম চেক
            if self.is_spam(instance.content):
                instance.is_approved = False
            
            # প্যারেন্ট অবজেক্ট সেট
            instance.post = form.instance
            
            # সেভ
            instance.save()
        
        # ৩. ডিলিট করা অবজেক্ট ডিলিট করুন
        for obj in formset.deleted_objects:
            obj.delete()
        
        # ৪. ManyToMany সেভ
        formset.save_m2m()
    
    def is_spam(self, content):
        """স্প্যাম ডিটেক্ট"""
        spam_keywords = ['viagra', 'casino', 'porn', 'lottery', 'click here']
        for keyword in spam_keywords:
            if keyword in content.lower():
                return True
        return False
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৬.৮.২ get_formset() ওভাররাইড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    
    def get_formset(self, request, obj=None, **kwargs):
        """ডাইনামিক ফর্মসেট কনফিগারেশন"""
        formset = super().get_formset(request, obj, **kwargs)
        
        if obj:  # বিদ্যমান পোস্ট
            # কিছু ফিল্ড ডিসেবল
            formset.form.base_fields['author'].disabled = True
            
            # max_num সেট
            formset.max_num = 10
        
        return formset
```

---

১১৬.৯ অনুশীলন (Exercises)

Exercise 1:
Author এবং Book মডেল তৈরি করুন। Author-এর অ্যাডমিনে Book-এর জন্য TabularInline তৈরি করুন যাতে extra=2 এবং fields='title', 'isbn', 'published_date' দেখায়।

Exercise 2:
Category এবং Product মডেলের জন্য StackedInline তৈরি করুন। Product-এ price, stock, is_active ফিল্ড দেখান। readonly_fields হিসেবে created_at যোগ করুন।

Exercise 3:
Order এবং OrderItem মডেলের জন্য ইনলাইন তৈরি করুন যাতে max_num=10 এবং can_delete=False সেট করা আছে।

Exercise 4:
BlogPost এবং Comment মডেলের জন্য একটি কাস্টম ফর্ম ব্যবহার করুন যা কমেন্টের কন্টেন্ট ভ্যালিডেট করে (কমপক্ষে ১০ অক্ষর)।

Exercise 5:
Skillion প্রজেক্টের জন্য Course এবং Module মডেলের ইনলাইন তৈরি করুন যাতে Module-এর title, description, order দেখায় এবং order ফিল্ড দিয়ে সর্ট করা যায়।

---

১১৬.১০ সারাংশ (Summary)

📝 অধ্যায় ১১৬-এর সারাংশ:

1. ইনলাইন মডেল প্যারেন্ট মডেলের অ্যাড/এডিট পৃষ্ঠায় চাইল্ড মডেলের ডেটা দেখায়
2. TabularInline — টেবিল ফরম্যাটে (সারি আকারে)
3. StackedInline — স্ট্যাকড ফরম্যাটে (ব্লক আকারে)
4. extra — কয়টি খালি ফর্ম দেখাবে
5. max_num — সর্বোচ্চ কয়টি ইনলাইন ফর্ম থাকতে পারে
6. min_num — সর্বনিম্ন কয়টি ইনলাইন ফর্ম থাকতে হবে
7. can_delete — ইউজার ইনলাইন ডিলিট করতে পারবে কিনা
8. can_add — ইউজার নতুন ইনলাইন যোগ করতে পারবে কিনা
9. fields এবং exclude — কোন ফিল্ড দেখাবে/বাদ দেবে
10. readonly_fields — রিড-অনলি ফিল্ড
11. ordering — ইনলাইনের সর্টিং অর্ডার
12. classes — CSS ক্লাস (collapse, wide)
13. form এবং formset — কাস্টম ফর্ম/ফর্মসেট
14. get_extra(), get_max_num(), get_min_num() — ডাইনামিক কনফিগারেশন
15. get_queryset() — ডেটা ফিল্টার
16. save_formset() — ফর্মসেট সেভ করার সময় কাস্টম লজিক
17. নেস্টেড ইনলাইন — django-nested-admin ব্যবহার করে

---

১১৬.১১ সাধারণ ভুল (Common Mistakes)

⚠️ 1. model সেট করতে ভুলে যাওয়া:

```python
# ভুল — model সেট করা হয়নি
class CommentInline(admin.TabularInline):
    extra = 1

# সঠিক
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1
```

⚠️ 2. extra=0 দিয়ে min_num ভুলে যাওয়া:

```python
# ভুল — extra=0 দিলেও min_num না থাকলে ০টি ফর্ম
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 0
    # ❌ min_num না থাকলে ০টি ফর্ম

# সঠিক
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 0
    min_num = 1  # ✅ কমপক্ষে ১টি ফর্ম
```

⚠️ 3. inlines রেজিস্টার করতে ভুলে যাওয়া:

```python
# ভুল — inlines রেজিস্টার করা হয়নি
class PostAdmin(admin.ModelAdmin):
    list_display = ('title',)
    # ❌ inlines নেই

# সঠিক
class PostAdmin(admin.ModelAdmin):
    list_display = ('title',)
    inlines = [CommentInline]  # ✅
```

⚠️ 4. fields এবং fieldsets একসাথে ব্যবহার:

```python
# ভুল — fields এবং fieldsets একসাথে ব্যবহার করা যায় না
class CommentInline(admin.TabularInline):
    model = Comment
    fields = ('author', 'content')
    fieldsets = (('Main', {'fields': ('author', 'content')}),)  # ❌

# সঠিক — শুধু একটি ব্যবহার করুন
class CommentInline(admin.TabularInline):
    model = Comment
    fields = ('author', 'content')  # ✅
```

⚠️ 5. save_formset()-এ super() কল করতে ভুলে যাওয়া:

```python
# ভুল — super() কল করা হয়নি
def save_formset(self, request, form, formset, change):
    instances = formset.save(commit=False)
    for instance in instances:
        instance.save()  # ❌ ফর্মসেটের ManyToMany সেভ হয়নি

# সঠিক
def save_formset(self, request, form, formset, change):
    instances = formset.save(commit=False)
    for instance in instances:
        instance.save()
    formset.save_m2m()  # ✅
    # অথবা
    super().save_formset(request, form, formset, change)  # ✅
```

---

১১৬.১২ পেশাদার টিপস (Professional Tips)

💡 1. ইনলাইনের জন্য কাস্টম টেমপ্লেট ব্যবহার:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    template = 'admin/edit_inline/custom_tabular.html'
```

💡 2. ইনলাইনে verbose_name কাস্টমাইজ:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    verbose_name = "User Comment"
    verbose_name_plural = "User Comments"
```

💡 3. ইনলাইনে CSS ক্লাস যোগ:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    classes = ('collapse', 'wide')
```

💡 4. ইনলাইনে ডিফল্ট ভ্যালু সেট:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    form = CommentForm
    
    def get_formset(self, request, obj=None, **kwargs):
        formset = super().get_formset(request, obj, **kwargs)
        formset.form.base_fields['author'].initial = request.user.username
        return formset
```

💡 5. ইনলাইনে সার্চ যোগ:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    # ইনলাইনে সরাসরি সার্চ নেই, কিন্তু আপনি JavaScript যোগ করতে পারেন
```

💡 6. ইনলাইনে sortable ফিল্ড:

```python
class ModuleInline(admin.TabularInline):
    model = Module
    fields = ('title', 'order', 'is_published')
    ordering = ('order',)  # order ফিল্ড অনুযায়ী সর্ট
```

💡 7. ইনলাইনে Bulk Delete:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    can_delete = True
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        # শুধু ডিলিট করা যায় না এমন কমেন্ট বাদ
        return qs.filter(is_protected=False)
```

---

১১৬.১৩ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ ইনলাইন ব্যবহার:

```python
# Skillion/courses/admin.py
from django.contrib import admin
from .models import Course, Module, Lesson, Enrollment, Review

class LessonInline(admin.TabularInline):
    """Lesson মডেলের জন্য TabularInline"""
    model = Lesson
    extra = 1
    max_num = 20
    fields = ('title', 'video_url', 'duration', 'is_free_preview', 'order')
    readonly_fields = ('created_at',)
    ordering = ('order', 'title')
    
    classes = ('collapse',)

class ModuleInline(admin.TabularInline):
    """Module মডেলের জন্য TabularInline (নেস্টেড ইনলাইন)"""
    model = Module
    extra = 1
    max_num = 10
    fields = ('title', 'description', 'order')
    readonly_fields = ('created_at',)
    ordering = ('order',)
    
    # নেস্টেড ইনলাইন — django-nested-admin ব্যবহার করতে হবে
    # inlines = [LessonInline]  # ❌ ডিফল্ট Django-তে কাজ করবে না
    
    classes = ('collapse',)

class EnrollmentInline(admin.TabularInline):
    """Enrollment মডেলের জন্য TabularInline"""
    model = Enrollment
    extra = 0
    max_num = 100
    fields = ('student', 'progress', 'is_completed', 'enrollment_date')
    readonly_fields = ('enrollment_date',)
    ordering = ('-enrollment_date',)
    
    can_delete = False  # এনরোলমেন্ট ডিলিট করা যাবে না
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        return qs.select_related('student__user')

class ReviewInline(admin.StackedInline):
    """Review মডেলের জন্য StackedInline"""
    model = Review
    extra = 0
    max_num = 10
    fields = ('student', 'rating', 'comment', 'created_at')
    readonly_fields = ('created_at',)
    
    can_delete = False  # রিভিউ ডিলিট করা যাবে না (শুধু মডারেট করা)

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    list_display = ('title', 'teacher', 'price', 'status')
    list_filter = ('status', 'is_featured', 'teacher')
    search_fields = ('title', 'description', 'teacher__user__username')
    
    # ইনলাইন রেজিস্টার
    inlines = [
        ModuleInline,      # Module (প্যারেন্ট)
        # LessonInline,    # Lesson সরাসরি (যদি Module-এর মাধ্যমে না হয়)
        EnrollmentInline,
        ReviewInline,
    ]
    
    # কাস্টম ইনলাইন কনফিগারেশন
    def get_inlines(self, request, obj=None):
        """ইউজার-ভিত্তিক ডাইনামিক ইনলাইন"""
        inlines = [ModuleInline, ReviewInline]
        
        # সুপার ইউজারদের জন্য এনরোলমেন্ট
        if request.user.is_superuser:
            inlines.append(EnrollmentInline)
        
        return inlines

# Skillion/courses/admin.py — নেস্টেড ইনলাইন (django-nested-admin ব্যবহার)
from nested_admin import NestedTabularInline, NestedStackedInline, NestedModelAdmin

class LessonInline(NestedTabularInline):
    """Lesson ইনলাইন (নেস্টেড)"""
    model = Lesson
    extra = 1
    max_num = 20
    fields = ('title', 'video_url', 'duration', 'is_free_preview', 'order')
    ordering = ('order',)

class ModuleInline(NestedTabularInline):
    """Module ইনলাইন (নেস্টেড)"""
    model = Module
    extra = 1
    max_num = 10
    fields = ('title', 'description', 'order')
    ordering = ('order',)
    inlines = [LessonInline]  # ✅ নেস্টেড ইনলাইন

class CourseAdmin(NestedModelAdmin):
    inlines = [ModuleInline]  # ✅ NestedModelAdmin ব্যবহার

# Skillion/payments/admin.py
class PaymentInline(admin.TabularInline):
    """Payment মডেলের জন্য TabularInline"""
    model = Payment
    extra = 0
    max_num = 50
    fields = ('amount', 'payment_method', 'status', 'payment_date')
    readonly_fields = ('payment_date', 'transaction_id')
    ordering = ('-payment_date',)
    
    can_add = False  # অ্যাডমিন থেকে পেমেন্ট যোগ করা যাবে না (API থেকে যোগ হবে)
    can_delete = False

@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ('user', 'student_id', 'phone')
    search_fields = ('user__username', 'user__email', 'student_id')
    
    inlines = [PaymentInline]

# Skillion/quiz/admin.py
class QuestionInline(admin.TabularInline):
    """Question মডেলের জন্য TabularInline"""
    model = Question
    extra = 1
    max_num = 20
    fields = ('text', 'question_type', 'marks', 'order')
    ordering = ('order',)
    
    classes = ('collapse',)

class OptionInline(admin.TabularInline):
    """Option মডেলের জন্য TabularInline (নেস্টেড)"""
    model = Option
    extra = 1
    max_num = 6
    fields = ('text', 'is_correct')
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        return qs.select_related('question')

class QuestionInlineWithOptions(NestedTabularInline):
    """Option ইনলাইন সহ Question ইনলাইন"""
    model = Question
    extra = 1
    max_num = 20
    fields = ('text', 'question_type', 'marks', 'order')
    ordering = ('order',)
    inlines = [OptionInline]  # নেস্টেড ইনলাইন

@admin.register(Quiz)
class QuizAdmin(NestedModelAdmin):
    list_display = ('title', 'course', 'total_marks', 'time_limit')
    list_filter = ('course',)
    search_fields = ('title', 'course__title')
    
    inlines = [QuestionInlineWithOptions]  # নেস্টেড ইনলাইন সহ

# Skillion/forum/admin.py
class ReplyInline(admin.TabularInline):
    """Reply মডেলের জন্য TabularInline"""
    model = Reply
    extra = 0
    max_num = 50
    fields = ('author', 'content', 'created_at')
    readonly_fields = ('created_at',)
    ordering = ('created_at',)
    
    classes = ('collapse',)

class ThreadInline(admin.TabularInline):
    """Thread মডেলের জন্য TabularInline"""
    model = Thread
    extra = 0
    max_num = 20
    fields = ('title', 'author', 'created_at')
    readonly_fields = ('created_at',)
    ordering = ('-created_at',)

@admin.register(Forum)
class ForumAdmin(admin.ModelAdmin):
    list_display = ('name', 'description', 'created_at')
    search_fields = ('name', 'description')
    
    inlines = [ThreadInline]

@admin.register(Thread)
class ThreadAdmin(admin.ModelAdmin):
    list_display = ('title', 'forum', 'author', 'created_at')
    list_filter = ('forum',)
    search_fields = ('title', 'content')
    
    inlines = [ReplyInline]
```

Skillion-এ ইনলাইনের উন্নত ব্যবহার:

```python
# Skillion/courses/admin.py — ডাইনামিক ইনলাইন কনফিগারেশন

class DynamicModuleInline(admin.TabularInline):
    """ডাইনামিক Module ইনলাইন"""
    model = Module
    extra = 1
    max_num = 10
    
    def get_extra(self, request, obj=None, **kwargs):
        """ইউজার-ভিত্তিক extra"""
        if obj:
            # যদি কোর্সে ৫টির বেশি মডিউল থাকে, extra কমিয়ে ০ করুন
            if obj.modules.count() > 5:
                return 0
        return 1
    
    def get_max_num(self, request, obj=None, **kwargs):
        """ইউজার-ভিত্তিক max_num"""
        if request.user.is_superuser:
            return 20  # সুপার ইউজার ২০টি মডিউল যোগ করতে পারে
        return 10  # সাধারণ ইউজার ১০টি
    
    def get_fields(self, request, obj=None):
        """ইউজার-ভিত্তিক fields"""
        if request.user.is_superuser:
            return ('title', 'description', 'order', 'is_published')
        return ('title', 'description', 'order')
    
    def get_readonly_fields(self, request, obj=None):
        """ইউজার-ভিত্তিক readonly_fields"""
        if not request.user.is_superuser:
            return ('created_at',)
        return ()
    
    def has_add_permission(self, request, obj=None):
        """ইউজার-ভিত্তিক add পারমিশন"""
        if obj and obj.status == 'archived':
            return False  # আর্কাইভ কোর্সে মডিউল যোগ করা যাবে না
        return super().has_add_permission(request, obj)

class DynamicLessonInline(admin.TabularInline):
    """ডাইনামিক Lesson ইনলাইন"""
    model = Lesson
    extra = 0
    max_num = 30
    
    def get_queryset(self, request):
        """শুধু active lessons দেখান"""
        qs = super().get_queryset(request)
        if not request.user.is_superuser:
            return qs.filter(is_published=True)
        return qs
    
    def save_formset(self, request, form, formset, change):
        """লেসন সেভ করার সময় অটো-ফিল্ড"""
        instances = formset.save(commit=False)
        for instance in instances:
            if not instance.created_by:
                instance.created_by = request.user
            if not instance.duration:
                # ভিডিও থেকে ডিউরেশন ক্যালকুলেট
                instance.duration = self.calculate_duration(instance.video_url)
            instance.save()
        formset.save_m2m()
    
    def calculate_duration(self, video_url):
        """ভিডিও ডিউরেশন ক্যালকুলেট"""
        # ভিডিও API কল
        return 0  # ডিফল্ট

class CourseAdmin(admin.ModelAdmin):
    inlines = [DynamicModuleInline, DynamicLessonInline]
    
    def get_inlines(self, request, obj=None):
        """ইউজার-ভিত্তিক ডাইনামিক ইনলাইন"""
        inlines = []
        
        # নতুন কোর্সে মডিউল যোগ
        if not obj:
            inlines.append(DynamicModuleInline)
        else:
            # প্রকাশিত কোর্সে শুধু লেসন
            if obj.status == 'published':
                inlines.append(DynamicLessonInline)
            else:
                inlines.extend([DynamicModuleInline, DynamicLessonInline])
        
        # সুপার ইউজাররা সব ইনলাইন দেখে
        if request.user.is_superuser:
            inlines.extend([EnrollmentInline, ReviewInline])
        
        return inlines
```

---

১১৬.১৪ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: TabularInline এবং StackedInline-এর মধ্যে পার্থক্য কী?
উত্তর: TabularInline টেবিল ফরম্যাটে ইনলাইন দেখায় (সারি আকারে), যা কম জায়গা নেয় এবং বেশি ডেটা দেখানোর জন্য উপযুক্ত। StackedInline স্ট্যাকড ফরম্যাটে দেখায় (ব্লক আকারে), যা বেশি জায়গা নেয় কিন্তু বিস্তারিত দেখানোর জন্য ভালো এবং কাস্টমাইজেশন বেশি সম্ভব।

🎯 2. প্রশ্ন: extra, max_num, এবং min_num কী কাজ করে?
উত্তর: extra কয়টি খালি ফর্ম ইউজারকে দেখাবে (ডিফল্ট ৩)। max_num সর্বোচ্চ কয়টি ইনলাইন ফর্ম থাকতে পারে (ডিফল্ট None — সীমাহীন)। min_num সর্বনিম্ন কয়টি ইনলাইন ফর্ম থাকতে হবে (ডিফল্ট None — শূন্য হতে পারে)।

🎯 3. প্রশ্ন: ইনলাইনে can_delete এবং can_add কী কাজ করে?
উত্তর: can_delete ইউজার ইনলাইন রেকর্ড ডিলিট করতে পারবে কিনা তা নির্ধারণ করে (ডিফল্ট True)। can_add ইউজার নতুন ইনলাইন রেকর্ড যোগ করতে পারবে কিনা তা নির্ধারণ করে (ডিফল্ট True)। False দিলে সংশ্লিষ্ট অপশন লুকিয়ে যায়।

🎯 4. প্রশ্ন: ইনলাইনে কীভাবে ডেটা ফিল্টার করবেন?
উত্তর: get_queryset() মেথড ওভাররাইড করে। যেমন:

```python
def get_queryset(self, request):
    qs = super().get_queryset(request)
    return qs.filter(is_approved=True)
```

🎯 5. প্রশ্ন: save_formset() কেন ব্যবহার করবেন?
উত্তর: save_formset() ইনলাইন ফর্মসেট সেভ করার সময় কাস্টম লজিক যোগ করতে। যেমন: অটো-ফিল্ড পপুলেট, ভ্যালিডেশন, স্প্যাম চেক, ডেটা ট্রান্সফর্মেশন, লগিং ইত্যাদি।

🎯 6. প্রশ্ন: নেস্টেড ইনলাইন কী এবং কীভাবে ব্যবহার করবেন?
উত্তর: নেস্টেড ইনলাইন হলো ইনলাইনের ভিতরে আরেকটি ইনলাইন। Django ডিফল্টভাবে নেস্টেড ইনলাইন সাপোর্ট করে না। django-nested-admin প্যাকেজ ব্যবহার করে নেস্টেড ইনলাইন তৈরি করা যায়। যেমন: Module (প্যারেন্ট) → Lesson (চাইল্ড) → Resource (গ্র্যান্ডচাইল্ড)।

🎯 7. প্রশ্ন: ইনলাইনে কীভাবে কাস্টম ফর্ম ব্যবহার করবেন?
উত্তর: ইনলাইন ক্লাসে form অ্যাট্রিবিউট সেট করে। যেমন: form = CommentForm। তারপর CommentForm ক্লাসে কাস্টম ভ্যালিডেশন, উইজেট, ক্লিন মেথড যোগ করতে পারেন।

🎯 8. প্রশ্ন: ইনলাইনে পারফরম্যান্স কীভাবে উন্নত করবেন?
উত্তর:

· get_queryset()-এ select_related এবং prefetch_related ব্যবহার
· only() ব্যবহার করে শুধু প্রয়োজনীয় ফিল্ড লোড
· extra কমান (ডিফল্ট ৩ থেকে ০ বা ১)
· max_num সীমিত করুন
· bulk_create এবং bulk_update ব্যবহার

🎯 9. প্রশ্ন: Skillion প্রজেক্টে আপনি কী কী ইনলাইন ব্যবহার করবেন?
উত্তর:

· Course → Module → Lesson (নেস্টেড ইনলাইন)
· Course → Enrollment (TabularInline)
· Course → Review (StackedInline)
· Quiz → Question → Option (নেস্টেড ইনলাইন)
· Thread → Reply (TabularInline)
· Student → Payment (TabularInline)

🎯 10. প্রশ্ন: ইনলাইনে classes=('collapse',) কী কাজ করে?
উত্তর: classes=('collapse',) ইনলাইন সেকশনকে Collapsible (ভাঁজযোগ্য) করে তোলে। ইউজার ক্লিক করে ইনলাইন সেকশন খোলা/বন্ধ করতে পারে। এটি জটিল ফর্মে জায়গা বাঁচাতে সাহায্য করে।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৬ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১৬ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১৭-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই