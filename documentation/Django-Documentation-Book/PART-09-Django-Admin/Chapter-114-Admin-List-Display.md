━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৪: অ্যাডমিন ফিল্টার এবং সার্চ কাস্টমাইজেশন (Admin Filter and Search Customization)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা list_display-এর বিস্তারিত আলোচনা করেছি। এই অধ্যায়ে আমরা অ্যাডমিনের আরও দুটি গুরুত্বপূর্ণ ফিচার — list_filter এবং search_fields — এর গভীরে প্রবেশ করব। এই দুটি ফিচার ব্যবহারকারীদের ডেটা দ্রুত খুঁজতে এবং ফিল্টার করতে সাহায্য করে, যা বড় ডেটাবেসে অত্যন্ত কার্যকর।

📌 এই অধ্যায়ে যা যা শিখবেন:
• list_filter-এর বিস্তারিত এবং সব অপশন
• বিভিন্ন ধরনের ফিল্ড ফিল্টার করা (Boolean, Date, ForeignKey, ChoiceField)
• Custom List Filter তৈরি করা (SimpleListFilter)
• Related Field-এ ফিল্টার করা
• DateFieldListFilter ব্যবহার
• AllValuesFieldListFilter ব্যবহার
• RelatedOnlyFieldListFilter ব্যবহার
• search_fields-এর বিস্তারিত
• বিভিন্ন lookup type ব্যবহার (icontains, exact, startswith, endswith)
• রিলেটেড ফিল্ডে সার্চ
• Custom search method তৈরি করা
• get_search_results() ওভাররাইড করা
• ফিল্টার এবং সার্চের পারফরম্যান্স অপটিমাইজেশন
• ফিল্টার এবং সার্চের কম্বিনেশন

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১৪.১ list_filter-এর বিস্তারিত

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.১.১ list_filter কী এবং কেন গুরুত্বপূর্ণ?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

list_filter হলো ModelAdmin-এর একটি অ্যাট্রিবিউট যা অ্যাডমিন চেঞ্জলিস্ট পৃষ্ঠার ডান পাশে ফিল্টার সাইডবার তৈরি করে। ব্যবহারকারী এই ফিল্টার ব্যবহার করে নির্দিষ্ট শর্তে ডেটা ফিল্টার করতে পারেন।

list_filter-এর গুরুত্ব:
১. দ্রুত ডেটা ফিল্টারিং: ব্যবহারকারী ক্লিক করে দ্রুত ডেটা ফিল্টার করতে পারেন
২. ডেটা এক্সপ্লোরেশন: ব্যবহারকারী বিভিন্ন শর্তে ডেটা অন্বেষণ করতে পারেন
৩. রিপোর্টিং: নির্দিষ্ট শর্তের ডেটা দ্রুত দেখতে পারেন
৪. বড় ডেটাবেসে কার্যকর: হাজার হাজার রেকর্ড থেকে দ্রুত প্রয়োজনীয় ডেটা খুঁজে বের করা

Django Source Code থেকে:

```python
# django/contrib/admin/options.py

class ModelAdmin(BaseModelAdmin):
    list_filter = ()
    
    def get_list_filter(self, request):
        """
        Return a sequence containing the fields to be displayed as filters
        on the changelist.
        """
        return self.list_filter
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.১.২ list_filter-এ কী কী ব্যবহার করা যায়?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

list_filter টাপল বা লিস্টে নিচের যেকোনো কিছু ব্যবহার করা যায়:

ধরন উদাহরণ বর্ণনা
মডেল ফিল্ড 'status', 'is_active' সরাসরি মডেল ফিল্ড
ForeignKey 'author' সম্পর্কিত মডেলের ডেটা দিয়ে ফিল্টার
ManyToManyField 'categories' ManyToMany সম্পর্ক দিয়ে ফিল্টার
DateField/DateTimeField 'created_at' তারিখ অনুযায়ী ফিল্টার
ChoiceField 'status' চয়েস অনুযায়ী ফিল্টার
BooleanField 'is_active' সত্য/মিথ্যা অনুযায়ী ফিল্টার
Custom Filter Class ('author', AuthorFilter) কাস্টম ফিল্টার লজিক
DateFieldListFilter ('created_at', admin.DateFieldListFilter) প্রি-বিল্ট ডেট ফিল্টার

একটি পূর্ণাঙ্গ উদাহরণ দেখি:

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.utils import timezone

class Category(models.Model):
    name = models.CharField(max_length=100)
    parent = models.ForeignKey('self', on_delete=models.SET_NULL, null=True, blank=True)
    is_active = models.BooleanField(default=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    STATUS_CHOICES = (
        ('draft', 'Draft'),
        ('review', 'In Review'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    )
    
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE, related_name='posts')
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True, blank=True)
    tags = models.ManyToManyField('Tag', blank=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='draft')
    is_featured = models.BooleanField(default=False)
    views = models.PositiveIntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    published_at = models.DateTimeField(null=True, blank=True)
    
    def __str__(self):
        return self.title

class Tag(models.Model):
    name = models.CharField(max_length=50)
    is_active = models.BooleanField(default=True)
    
    def __str__(self):
        return self.name

# admin.py
from django.contrib import admin
from .models import Post, Category, Tag

class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'status', 'category', 'created_at')
    
    # list_filter কনফিগারেশন
    list_filter = (
        # ১. সরাসরি ফিল্ড ফিল্টার
        'status',                # ChoiceField
        'is_featured',           # BooleanField
        'category',              # ForeignKey
        'tags',                  # ManyToManyField
        
        # ২. ডেট ফিল্টার (কাস্টম)
        ('created_at', admin.DateFieldListFilter),
        ('published_at', admin.DateFieldListFilter),
        
        # ৩. রিলেটেড ফিল্ড ফিল্টার (শুধু ব্যবহৃত মান দেখাবে)
        ('author', admin.RelatedOnlyFieldListFilter),
    )
    
    search_fields = ('title', 'content', 'author__username', 'category__name')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.১.৩ বিভিন্ন ধরনের ফিল্ড ফিল্টার করার পদ্ধতি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১. BooleanField ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

BooleanField ডিফল্টভাবে "All", "Yes", "No" — এই তিনটি অপশন দেখায়:

```python
class ProductAdmin(admin.ModelAdmin):
    list_filter = ('is_active', 'is_featured', 'in_stock')
```

ফলাফল:

```
☐ All
☐ Yes
☐ No
```

২. ChoiceField ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ChoiceField ডিফল্টভাবে সব চয়েস দেখায়:

```python
class OrderAdmin(admin.ModelAdmin):
    list_filter = ('status', 'payment_method', 'shipping_method')
```

ফলাফল:

```
Status:
☐ All
☐ Pending
☐ Processing
☐ Shipped
☐ Delivered
☐ Cancelled
```

৩. ForeignKey ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ForeignKey ডিফল্টভাবে সম্পর্কিত মডেলের সব অবজেক্ট দেখায়:

```python
class PostAdmin(admin.ModelAdmin):
    list_filter = ('author', 'category')
```

ফলাফল:

```
Author:
☐ All
☐ John Doe
☐ Jane Smith
☐ Bob Brown

Category:
☐ All
☐ Technology
☐ Health
☐ Education
```

⚠️ পারফরম্যান্স নোট: যদি সম্পর্কিত মডেলে অনেক রেকর্ড থাকে (১০০০+), তাহলে ফিল্টার লোড হতে সময় লাগতে পারে। সমাধানের জন্য RelatedOnlyFieldListFilter ব্যবহার করুন (নিচে দেখুন)।

৪. ManyToManyField ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ManyToManyField ডিফল্টভাবে সম্পর্কিত মডেলের সব অবজেক্ট দেখায়:

```python
class PostAdmin(admin.ModelAdmin):
    list_filter = ('tags',)
```

ফলাফল:

```
Tags:
☐ All
☐ Python
☐ Django
☐ JavaScript
☐ React
```

৫. DateField/DateTimeField ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DateField ডিফল্টভাবে "Any date", "Today", "Past 7 days", "This month", "This year" — এই অপশনগুলো দেখায়:

```python
class PostAdmin(admin.ModelAdmin):
    list_filter = ('created_at', 'published_at')
```

ফলাফল:

```
Created At:
☐ Any date
☐ Today
☐ Past 7 days
☐ This month
☐ This year
```

আরও বিস্তারিত ফিল্টারের জন্য DateFieldListFilter ব্যবহার করুন (নিচে দেখুন)।

---

১১৪.২ কাস্টম ফিল্টার (Custom Filters)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.২.১ SimpleListFilter তৈরি করা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SimpleListFilter ক্লাস ইনহেরিট করে আপনি সম্পূর্ণ কাস্টম ফিল্টার তৈরি করতে পারেন:

```python
from django.contrib.admin import SimpleListFilter
from django.db.models import Q

class AuthorTypeFilter(SimpleListFilter):
    """
    লেখকের ধরন অনুযায়ী ফিল্টার
    """
    title = 'Author Type'  # ফিল্টারের শিরোনাম
    parameter_name = 'author_type'  # URL প্যারামিটার নাম
    
    def lookups(self, request, model_admin):
        """
        ফিল্টার অপশনগুলোর লিস্ট রিটার্ন করে
        প্রতিটি টাপল: (parameter_value, display_value)
        """
        return (
            ('staff', 'Staff Authors'),
            ('non_staff', 'Non-Staff Authors'),
            ('superuser', 'Superusers'),
        )
    
    def queryset(self, request, queryset):
        """
        ফিল্টার প্রয়োগ করে কোয়েরিসেট রিটার্ন করে
        """
        if self.value() == 'staff':
            return queryset.filter(author__is_staff=True, author__is_superuser=False)
        if self.value() == 'non_staff':
            return queryset.filter(author__is_staff=False, author__is_superuser=False)
        if self.value() == 'superuser':
            return queryset.filter(author__is_superuser=True)
        return queryset

class PostAdmin(admin.ModelAdmin):
    list_filter = (
        'status',
        'is_featured',
        ('author', AuthorTypeFilter),  # কাস্টম ফিল্টার
        'category',
    )
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-2: ক্লাস ডেফিনেশন
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class AuthorTypeFilter(SimpleListFilter):
```

· AuthorTypeFilter — ফিল্টার ক্লাসের নাম
· SimpleListFilter — Django-এর বিল্ট-ইন বেস ক্লাস
· উদ্দেশ্য: একটি কাস্টম ফিল্টার তৈরি করা

Line 4: title
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
title = 'Author Type'
```

· উদ্দেশ্য: ফিল্টারের শিরোনাম নির্ধারণ করে
· ডিফল্ট: ক্লাসের নাম (underscore → space)
· উদাহরণ: অ্যাডমিন প্যানেলে "Author Type" শিরোনাম দেখাবে

Line 5: parameter_name
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
parameter_name = 'author_type'
```

· উদ্দেশ্য: URL-এ প্যারামিটার হিসেবে কী ব্যবহার হবে
· উদাহরণ: ?author_type=staff — এই URL ফিল্টার প্রয়োগ করবে
· গুরুত্বপূর্ণ: প্রতিটি ফিল্টারের parameter_name ইউনিক হতে হবে

Line 7-13: lookups() মেথড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def lookups(self, request, model_admin):
    return (
        ('staff', 'Staff Authors'),
        ('non_staff', 'Non-Staff Authors'),
        ('superuser', 'Superusers'),
    )
```

· উদ্দেশ্য: ফিল্টার অপশনগুলো ডিফাইন করা
· প্যারামিটার:
  · request — HTTPRequest অবজেক্ট
  · model_admin — বর্তমান ModelAdmin ইনস্ট্যান্স
· রিটার্ন: টাপলগুলোর লিস্ট (value, display_name)
· কীভাবে কাজ করে: Django এই লিস্ট থেকে ড্রপডাউন/লিস্ট তৈরি করে

Line 15-23: queryset() মেথড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def queryset(self, request, queryset):
    if self.value() == 'staff':
        return queryset.filter(author__is_staff=True, author__is_superuser=False)
    if self.value() == 'non_staff':
        return queryset.filter(author__is_staff=False, author__is_superuser=False)
    if self.value() == 'superuser':
        return queryset.filter(author__is_superuser=True)
    return queryset
```

· উদ্দেশ্য: ফিল্টার লজিক প্রয়োগ করা
· প্যারামিটার:
  · request — HTTPRequest অবজেক্ট
  · queryset — বর্তমান কোয়েরিসেট
· self.value(): ইউজারের সিলেক্ট করা ভ্যালু রিটার্ন করে (যেমন: 'staff')
· রিটার্ন: ফিল্টার করা কোয়েরিসেট

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.২.২ আরও জটিল কাস্টম ফিল্টার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১. ডেট-ভিত্তিক কাস্টম ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.utils import timezone
from datetime import timedelta

class DateRangeFilter(SimpleListFilter):
    title = 'Date Range'
    parameter_name = 'date_range'
    
    def lookups(self, request, model_admin):
        return (
            ('today', 'Today'),
            ('yesterday', 'Yesterday'),
            ('this_week', 'This Week'),
            ('this_month', 'This Month'),
            ('last_30_days', 'Last 30 Days'),
            ('this_year', 'This Year'),
        )
    
    def queryset(self, request, queryset):
        today = timezone.now().date()
        
        if self.value() == 'today':
            start = timezone.make_aware(timezone.datetime.combine(today, timezone.datetime.min.time()))
            end = timezone.make_aware(timezone.datetime.combine(today, timezone.datetime.max.time()))
            return queryset.filter(created_at__range=(start, end))
        
        if self.value() == 'yesterday':
            yesterday = today - timedelta(days=1)
            start = timezone.make_aware(timezone.datetime.combine(yesterday, timezone.datetime.min.time()))
            end = timezone.make_aware(timezone.datetime.combine(yesterday, timezone.datetime.max.time()))
            return queryset.filter(created_at__range=(start, end))
        
        if self.value() == 'this_week':
            start = today - timedelta(days=today.weekday())
            start = timezone.make_aware(timezone.datetime.combine(start, timezone.datetime.min.time()))
            return queryset.filter(created_at__gte=start)
        
        if self.value() == 'this_month':
            start = today.replace(day=1)
            start = timezone.make_aware(timezone.datetime.combine(start, timezone.datetime.min.time()))
            return queryset.filter(created_at__gte=start)
        
        if self.value() == 'last_30_days':
            start = today - timedelta(days=30)
            start = timezone.make_aware(timezone.datetime.combine(start, timezone.datetime.min.time()))
            return queryset.filter(created_at__gte=start)
        
        if self.value() == 'this_year':
            start = today.replace(month=1, day=1)
            start = timezone.make_aware(timezone.datetime.combine(start, timezone.datetime.min.time()))
            return queryset.filter(created_at__gte=start)
        
        return queryset
```

২. সংখ্যা-ভিত্তিক কাস্টম ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PriceRangeFilter(SimpleListFilter):
    title = 'Price Range'
    parameter_name = 'price_range'
    
    def lookups(self, request, model_admin):
        return (
            ('under_50', 'Under $50'),
            ('50_100', '$50 - $100'),
            ('100_500', '$100 - $500'),
            ('500_1000', '$500 - $1000'),
            ('over_1000', 'Over $1000'),
        )
    
    def queryset(self, request, queryset):
        if self.value() == 'under_50':
            return queryset.filter(price__lt=50)
        if self.value() == '50_100':
            return queryset.filter(price__gte=50, price__lte=100)
        if self.value() == '100_500':
            return queryset.filter(price__gte=100, price__lte=500)
        if self.value() == '500_1000':
            return queryset.filter(price__gte=500, price__lte=1000)
        if self.value() == 'over_1000':
            return queryset.filter(price__gt=1000)
        return queryset
```

৩. টেক্সট-ভিত্তিক কাস্টম ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class ContentTypeFilter(SimpleListFilter):
    title = 'Content Type'
    parameter_name = 'content_type'
    
    def lookups(self, request, model_admin):
        return (
            ('has_video', 'Has Video'),
            ('has_images', 'Has Images'),
            ('has_code', 'Has Code'),
            ('long_form', 'Long Form (>1000 words)'),
            ('short_form', 'Short Form (<500 words)'),
        )
    
    def queryset(self, request, queryset):
        if self.value() == 'has_video':
            return queryset.filter(content__contains='<video')
        if self.value() == 'has_images':
            return queryset.filter(content__contains='<img')
        if self.value() == 'has_code':
            return queryset.filter(content__contains='<code')
        if self.value() == 'long_form':
            return queryset.filter(content__regex=r'\b\w+\b.*\b\w+\b.*\b\w+\b')  # আনুমানিক
            # অথবা ডেটাবেস ফাংশন ব্যবহার করতে পারেন
        if self.value() == 'short_form':
            return queryset.filter(content__lte=500)  # যদি content_length ফিল্ড থাকে
        return queryset
```

৪. ইউজার-ভিত্তিক কাস্টম ফিল্টার:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class MyContentFilter(SimpleListFilter):
    title = 'My Content'
    parameter_name = 'my_content'
    
    def lookups(self, request, model_admin):
        return (
            ('mine', 'My Posts'),
            ('others', "Other's Posts"),
        )
    
    def queryset(self, request, queryset):
        if self.value() == 'mine':
            return queryset.filter(author=request.user)
        if self.value() == 'others':
            return queryset.exclude(author=request.user)
        return queryset
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.২.৩ ডাইনামিক কাস্টম ফিল্টার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

lookups() মেথডে ডাইনামিক ডেটা ব্যবহার করা:

```python
class DynamicCategoryFilter(SimpleListFilter):
    title = 'Category'
    parameter_name = 'category'
    
    def lookups(self, request, model_admin):
        # শুধু অ্যাকটিভ ক্যাটেগরি দেখাবে
        from .models import Category
        categories = Category.objects.filter(is_active=True).order_by('name')
        return [(c.id, c.name) for c in categories]
    
    def queryset(self, request, queryset):
        if self.value():
            return queryset.filter(category_id=self.value())
        return queryset

class YearFilter(SimpleListFilter):
    title = 'Year'
    parameter_name = 'year'
    
    def lookups(self, request, model_admin):
        # ডেটাবেস থেকে ইউনিক বছর বের করে
        years = model_admin.get_queryset(request).dates('created_at', 'year', order='DESC')
        return [(year.year, str(year.year)) for year in years]
    
    def queryset(self, request, queryset):
        if self.value():
            return queryset.filter(created_at__year=self.value())
        return queryset
```

---

১১৪.৩ বিল্ট-ইন ফিল্টার ক্লাসসমূহ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৩.১ DateFieldListFilter

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DateField-এর জন্য ডেট-ভিত্তিক ফিল্টারিং:

```python
from django.contrib import admin

class PostAdmin(admin.ModelAdmin):
    list_filter = (
        # সাধারণ ডেট ফিল্টার
        'created_at',
        
        # DateFieldListFilter — আরও অপশন সহ
        ('published_at', admin.DateFieldListFilter),
    )
```

DateFieldListFilter-এর অপশনসমূহ:

· Any date
· Today
· Past 7 days
· This month
· This year
· Custom date range

কাস্টম টাইটেল:

```python
from django.contrib.admin import DateFieldListFilter

class PostAdmin(admin.ModelAdmin):
    list_filter = (
        ('published_at', DateFieldListFilter),
    )
    
    def get_list_filter(self, request):
        # ডাইনামিক টাইটেল
        return (
            ('published_at', DateFieldListFilter),
        )
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৩.২ AllValuesFieldListFilter

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AllValuesFieldListFilter একটি ফিল্ডের সব ইউনিক মান দেখায়:

```python
from django.contrib import admin

class ProductAdmin(admin.ModelAdmin):
    list_filter = (
        # ডিফল্ট — সব মান
        'category',
        
        # AllValuesFieldListFilter — শুধু ইউনিক মান
        ('brand', admin.AllValuesFieldListFilter),
    )
```

কার্যকারিতা:

· ডিফল্ট ফিল্টার: সম্পর্কিত মডেলের সব রেকর্ড দেখায়
· AllValuesFieldListFilter: শুধু সেই ফিল্ডের ইউনিক মান দেখায় (ডুপ্লিকেট বাদ)

```python
# উদাহরণ: Product-এর brand ফিল্ডে ১০০০টি রেকর্ড
# ডিফল্ট: ১০০০টি ব্র্যান্ড দেখাবে
# AllValuesFieldListFilter: শুধু ইউনিক ব্র্যান্ড দেখাবে (যেমন: ৫০টি)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৩.৩ RelatedOnlyFieldListFilter

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RelatedOnlyFieldListFilter শুধু সেই রিলেটেড অবজেক্টগুলো দেখায় যেগুলো বর্তমানে ব্যবহৃত হচ্ছে:

```python
from django.contrib import admin

class PostAdmin(admin.ModelAdmin):
    list_filter = (
        # ডিফল্ট — সব ক্যাটেগরি দেখায়
        'category',
        
        # RelatedOnlyFieldListFilter — শুধু যে ক্যাটেগরিতে পোস্ট আছে সেগুলো
        ('category', admin.RelatedOnlyFieldListFilter),
        
        # ForeignKey-এর জন্য
        ('author', admin.RelatedOnlyFieldListFilter),
    )
```

পার্থক্য:

· ডিফল্ট: সম্পর্কিত মডেলের সব রেকর্ড দেখায় (যেমন: সব ক্যাটেগরি)
· RelatedOnlyFieldListFilter: শুধু যেসব রেকর্ড বর্তমান মডেলে ব্যবহৃত হচ্ছে সেগুলো দেখায় (যেমন: যে ক্যাটেগরিতে কমপক্ষে ১টি পোস্ট আছে)

পারফরম্যান্স সুবিধা: বড় ডেটাবেসে কার্যকর কারণ কম ডেটা লোড হয়।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৩.৪ SimpleListFilter এর অন্যান্য ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

মাল্টিপল ভ্যালু ফিল্টার:

```python
class MultipleStatusFilter(SimpleListFilter):
    title = 'Status'
    parameter_name = 'status'
    
    def lookups(self, request, model_admin):
        return (
            ('draft_review', 'Draft or Review'),
            ('published_archived', 'Published or Archived'),
            ('not_draft', 'Not Draft'),
            ('not_published', 'Not Published'),
        )
    
    def queryset(self, request, queryset):
        if self.value() == 'draft_review':
            return queryset.filter(status__in=['draft', 'review'])
        if self.value() == 'published_archived':
            return queryset.filter(status__in=['published', 'archived'])
        if self.value() == 'not_draft':
            return queryset.exclude(status='draft')
        if self.value() == 'not_published':
            return queryset.exclude(status='published')
        return queryset
```

এক্সক্লুশন ফিল্টার:

```python
class ExclusionFilter(SimpleListFilter):
    title = 'Exclude'
    parameter_name = 'exclude'
    
    def lookups(self, request, model_admin):
        return (
            ('exclude_draft', 'Exclude Draft'),
            ('exclude_archived', 'Exclude Archived'),
            ('exclude_featured', 'Exclude Featured'),
        )
    
    def queryset(self, request, queryset):
        if self.value() == 'exclude_draft':
            return queryset.exclude(status='draft')
        if self.value() == 'exclude_archived':
            return queryset.exclude(status='archived')
        if self.value() == 'exclude_featured':
            return queryset.exclude(is_featured=True)
        return queryset
```

---

১১৪.৪ search_fields-এর বিস্তারিত

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৪.১ search_fields কী এবং কেন গুরুত্বপূর্ণ?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

search_fields হলো ModelAdmin-এর একটি অ্যাট্রিবিউট যা চেঞ্জলিস্ট পৃষ্ঠায় সার্চ বক্স তৈরি করে। ব্যবহারকারী এই সার্চ বক্সে টাইপ করে নির্দিষ্ট ফিল্ডে ডেটা খুঁজতে পারেন।

search_fields-এর গুরুত্ব:
১. দ্রুত ডেটা খোঁজা: ব্যবহারকারী দ্রুত নির্দিষ্ট ডেটা খুঁজে পেতে পারেন
২. টেক্সট-ভিত্তিক সার্চ: টাইটেল, কন্টেন্ট, নাম — যেকোনো টেক্সট ফিল্ডে সার্চ
৩. রিলেটেড ডেটা সার্চ: সম্পর্কিত মডেলের ডেটাও সার্চ করা যায়
৪. বড় ডেটাবেসে কার্যকর: হাজার হাজার রেকর্ড থেকে দ্রুত ডেটা খুঁজে বের করা

Django Source Code থেকে:

```python
# django/contrib/admin/options.py

class ModelAdmin(BaseModelAdmin):
    search_fields = ()
    
    def get_search_fields(self, request):
        """
        Return a sequence containing the fields to be searched.
        """
        return self.search_fields
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৪.২ search_fields-এর সিনট্যাক্স

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

search_fields টাপল বা লিস্টে ফিল্ডের নাম দিতে হয়। বিভিন্ন lookup type ব্যবহার করা যায়:

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = (
        # ১. ডিফল্ট (icontains — case-insensitive contains)
        'title',
        'content',
        
        # ২. Exact match (=)
        '=status',
        
        # ৩. Starts with (^)
        '^title',
        
        # ৪. Ends with ($)
        '$content',
        
        # ৫. Full-text search (@) — PostgreSQL-এ
        '@content',
        
        # ৬. Related fields (__)
        'author__username',
        'author__email',
        'category__name',
        
        # ৭. Related field with lookup
        'author__=username',  # Exact match on related field
        'author__^email',     # Starts with on related field
    )
```

Lookup Type গুলোর বিস্তারিত:

Lookup অর্থ SQL উদাহরণ ব্যবহার
Default icontains LIKE '%search%' কোথাও আছে
= exact = 'search' সম্পূর্ণ মিল
^ startswith LIKE 'search%' যা দিয়ে শুরু
$ endswith LIKE '%search' যা দিয়ে শেষ
@ Full-text PostgreSQL full-text PostgreSQL-এ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৪.৩ search_fields-এর বিস্তারিত উদাহরণ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১. বেসিক সার্চ:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = ('title', 'content')
    # সার্চ টার্ম "django" দিলে:
    # title__icontains='django' OR content__icontains='django'
```

২. একাধিক ফিল্ডে সার্চ:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class UserAdmin(admin.ModelAdmin):
    search_fields = ('username', 'email', 'first_name', 'last_name')
    # সার্চ টার্ম "john" দিলে:
    # username__icontains='john' OR email__icontains='john' OR 
    # first_name__icontains='john' OR last_name__icontains='john'
```

৩. রিলেটেড ফিল্ডে সার্চ:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = (
        'title',
        'content',
        'author__username',      # User-এর username
        'author__email',         # User-এর email
        'author__first_name',    # User-এর first_name
        'author__last_name',     # User-এর last_name
        'category__name',        # Category-এর name
        'tags__name',            # Tag-এর name (ManyToMany)
    )
    # সার্চ টার্ম "john" দিলে:
    # title__icontains='john' OR content__icontains='john' OR
    # author__username__icontains='john' OR author__email__icontains='john' OR ...
```

৪. ডিফারেন্ট Lookup Type:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class ProductAdmin(admin.ModelAdmin):
    search_fields = (
        '=sku',              # Exact match on SKU
        '^name',             # Starts with on name
        '$description',      # Ends with on description
        'category__=name',   # Exact match on category name
        'brand__^name',      # Starts with on brand name
    )
```

৫. মিক্সড সার্চ:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class OrderAdmin(admin.ModelAdmin):
    search_fields = (
        '=order_id',         # Exact match (যেমন: #ORD-12345)
        'customer__username',
        'customer__email',
        '=tracking_number',  # Exact match on tracking
        '=promo_code',       # Exact match on promo code
        '^shipping_address', # Starts with on address
    )
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৪.৪ get_search_results() ওভাররাইড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

get_search_results() মেথড ওভাররাইড করে সার্চ লজিক সম্পূর্ণ কাস্টমাইজ করা যায়:

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = ('title', 'content')
    
    def get_search_results(self, request, queryset, search_term):
        """
        কাস্টম সার্চ লজিক
        """
        # ১. বেস সার্চ (ডিফল্ট)
        queryset, use_distinct = super().get_search_results(request, queryset, search_term)
        
        # ২. বিশেষ কীওয়ার্ড হ্যান্ডেল
        if search_term.lower() == 'published':
            queryset = queryset.filter(status='published')
        elif search_term.lower() == 'draft':
            queryset = queryset.filter(status='draft')
        elif search_term.lower() == 'featured':
            queryset = queryset.filter(is_featured=True)
        
        # ৩. সংখ্যা-ভিত্তিক সার্চ
        if search_term.isdigit():
            # ID দ্বারা সার্চ
            queryset = queryset | self.get_queryset(request).filter(id=int(search_term))
        
        # ৪. ডেট-ভিত্তিক সার্চ
        from dateutil import parser
        try:
            date = parser.parse(search_term)
            queryset = queryset | self.get_queryset(request).filter(created_at__date=date)
        except:
            pass
        
        # ৫. রিলেটেড ডেটা সার্চ
        # শুধু কাস্টম সার্চ লজিক
        if 'author:' in search_term:
            author_name = search_term.replace('author:', '').strip()
            queryset = queryset.filter(author__username__icontains=author_name)
        
        return queryset, use_distinct
```

আরও জটিল উদাহরণ:

```python
class ProductAdmin(admin.ModelAdmin):
    search_fields = ('name', 'description', 'sku')
    
    def get_search_results(self, request, queryset, search_term):
        queryset, use_distinct = super().get_search_results(request, queryset, search_term)
        
        # মূল্য রেঞ্জ সার্চ (যেমন: "price:100-200")
        import re
        price_match = re.search(r'price:(\d+)-(\d+)', search_term)
        if price_match:
            min_price = float(price_match.group(1))
            max_price = float(price_match.group(2))
            queryset = queryset.filter(price__gte=min_price, price__lte=max_price)
        
        # স্টক স্ট্যাটাস সার্চ (যেমন: "stock:low")
        if 'stock:low' in search_term.lower():
            queryset = queryset.filter(stock__lt=10)
        elif 'stock:out' in search_term.lower():
            queryset = queryset.filter(stock=0)
        
        # একাধিক টার্ম সার্চ
        terms = search_term.split()
        if len(terms) > 1:
            for term in terms:
                queryset = queryset.filter(
                    Q(name__icontains=term) | 
                    Q(description__icontains=term) |
                    Q(sku__icontains=term)
                )
        
        return queryset, use_distinct
```

---

১১৪.৫ ফিল্টার এবং সার্চের সমন্বয়

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৫.১ ফিল্টার + সার্চ কম্বিনেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PostAdmin(admin.ModelAdmin):
    # ফিল্টার
    list_filter = (
        'status',
        'is_featured',
        'category',
        ('author', admin.RelatedOnlyFieldListFilter),
        ('created_at', admin.DateFieldListFilter),
    )
    
    # সার্চ
    search_fields = (
        'title',
        'content',
        'author__username',
        'author__email',
        'category__name',
    )
    
    # ইউজাররা ফিল্টার + সার্চ একসাথে ব্যবহার করতে পারে
    # যেমন: status=published AND search="django"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৫.২ ডাইনামিক ফিল্টার এবং সার্চ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class DynamicAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'status', 'created_at')
    
    def get_list_filter(self, request):
        """ইউজার-ভিত্তিক ডাইনামিক ফিল্টার"""
        filters = ['status', 'is_featured']
        
        if request.user.is_superuser:
            filters.extend(['category', 'author'])
            filters.append(('created_at', admin.DateFieldListFilter))
        elif request.user.groups.filter(name='Editor').exists():
            filters.extend(['category'])
        
        return tuple(filters)
    
    def get_search_fields(self, request):
        """ইউজার-ভিত্তিক ডাইনামিক সার্চ"""
        search = ['title', 'content']
        
        if request.user.is_superuser:
            search.extend(['author__username', 'author__email', 'category__name'])
        elif request.user.groups.filter(name='Editor').exists():
            search.extend(['category__name'])
        
        return tuple(search)
```

---

১১৪.৬ পারফরম্যান্স অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৬.১ ফিল্টার পারফরম্যান্স

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১. RelatedOnlyFieldListFilter ব্যবহার:

```python
# ভুল — সব ক্যাটেগরি লোড করে (১০০০+ ক্যাটেগরি)
list_filter = ('category',)

# সঠিক — শুধু ব্যবহৃত ক্যাটেগরি লোড করে
list_filter = (('category', admin.RelatedOnlyFieldListFilter),)
```

২. ডেটাবেস ইনডেক্স তৈরি:

```python
# models.py
class Post(models.Model):
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, db_index=True)
    category = models.ForeignKey(Category, on_delete=models.CASCADE, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['status', 'created_at']),
            models.Index(fields=['category', 'status']),
        ]
```

৩. list_per_page কমানো:

```python
class PostAdmin(admin.ModelAdmin):
    list_per_page = 25  # ডিফল্ট ১০০
```

৪. show_full_result_count False করা:

```python
class PostAdmin(admin.ModelAdmin):
    show_full_result_count = False  # মোট কাউন্ট দেখাবে না (পারফরম্যান্স উন্নত)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৪.৬.২ সার্চ পারফরম্যান্স

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১. কমানো ফিল্ডে সার্চ:

```python
# ভুল — অনেক ফিল্ডে সার্চ (ধীর)
search_fields = ('title', 'content', 'author__username', 'author__email', 
                 'author__first_name', 'author__last_name', 'category__name')

# সঠিক — প্রয়োজনীয় ফিল্ডে সার্চ (দ্রুত)
search_fields = ('title', 'author__username', 'category__name')
```

২. Exact match ব্যবহার (দ্রুত):

```python
# ভুল — icontains (ধীর — LIKE '%text%')
search_fields = ('title',)

# সঠিক — exact (দ্রুত — '=')
search_fields = ('=sku', '=order_id')
```

৩. Starts with ব্যবহার (মাঝারি):

```python
# starts with (দ্রুত — LIKE 'text%')
search_fields = ('^title', '^author__username')
```

৪. ডেটাবেস ইনডেক্স তৈরি:

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200, db_index=True)
    author = models.ForeignKey(User, on_delete=models.CASCADE, db_index=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['title']),
            models.Index(fields=['author', 'title']),
        ]
```

৫. PostgreSQL full-text search:

```python
# PostgreSQL-এ full-text search
class PostAdmin(admin.ModelAdmin):
    search_fields = ('@title', '@content')  # PostgreSQL full-text
```

---

১১৪.৭ অনুশীলন (Exercises)

Exercise 1:
একটি Product মডেলের জন্য list_filter তৈরি করুন যাতে:

· ক্যাটেগরি অনুযায়ী ফিল্টার (RelatedOnlyFieldListFilter ব্যবহার)
· প্রাইস রেঞ্জ অনুযায়ী কাস্টম ফিল্টার (Under $50, $50-100, $100-500, Over $500)
· স্টক স্ট্যাটাস অনুযায়ী ফিল্টার (In Stock, Low Stock, Out of Stock)

Exercise 2:
Order মডেলের জন্য search_fields কনফিগার করুন যাতে:

· Order ID (exact match)
· Customer username এবং email
· Shipping address (starts with)
· Payment method

Exercise 3:
Student মডেলের জন্য একটি কাস্টম ফিল্টার তৈরি করুন যা বয়স গ্রুপ অনুযায়ী ফিল্টার করে (Child: 0-12, Teen: 13-19, Adult: 20+).

Exercise 4:
BlogPost মডেলের জন্য get_search_results() ওভাররাইড করুন যাতে "published" সার্চ টার্ম দিলে শুধু প্রকাশিত পোস্ট দেখায়।

Exercise 5:
Skillion প্রজেক্টের Course মডেলের জন্য:

· list_filter: status, is_featured, teacher (RelatedOnlyFieldListFilter), created_at (DateFieldListFilter)
· search_fields: title, description, teacher__user__username, teacher__user__email

---

১১৪.৮ সারাংশ (Summary)

📝 অধ্যায় ১১৪-এর সারাংশ:

1. list_filter চেঞ্জলিস্ট পৃষ্ঠায় ফিল্টার সাইডবার তৈরি করে
2. সরাসরি ফিল্ড ফিল্টার: BooleanField, ChoiceField, ForeignKey, ManyToManyField
3. DateFieldListFilter — ডেট-ভিত্তিক ফিল্টারিং (Today, This week, This month, etc.)
4. RelatedOnlyFieldListFilter — শুধু ব্যবহৃত রিলেটেড অবজেক্ট দেখায়
5. AllValuesFieldListFilter — ফিল্ডের ইউনিক মান দেখায়
6. SimpleListFilter — সম্পূর্ণ কাস্টম ফিল্টার তৈরি করা যায়
7. search_fields চেঞ্জলিস্ট পৃষ্ঠায় সার্চ বক্স তৈরি করে
8. Lookup types: icontains (ডিফল্ট), = (exact), ^ (starts with), $ (ends with), @ (full-text)
9. রিলেটেড ফিল্ডে সার্চ: author__username, category__name
10. get_search_results() — সম্পূর্ণ কাস্টম সার্চ লজিক
11. পারফরম্যান্স টিপস: ইনডেক্স, RelatedOnlyFieldListFilter, কম ফিল্ডে সার্চ

---

১১৪.৯ সাধারণ ভুল (Common Mistakes)

⚠️ 1. list_filter-এ ManyToManyField ব্যবহার:

```python
# ভুল — ManyToManyField-এর জন্য আলাদা সিনট্যাক্স
list_filter = ('tags',)  # ❌ কাজ করবে কিন্তু ধীর

# সঠিক — ManyToManyField-এর জন্য
list_filter = ('tags',)  # ✅ কাজ করে (Django 3.2+)
```

⚠️ 2. RelatedOnlyFieldListFilter ভুলে যাওয়া:

```python
# ভুল — ১০০০+ ক্যাটেগরি লোড (ধীর)
list_filter = ('category',)

# সঠিক — শুধু ব্যবহৃত ক্যাটেগরি লোড (দ্রুত)
list_filter = (('category', admin.RelatedOnlyFieldListFilter),)
```

⚠️ 3. search_fields-এ ভুল lookup:

```python
# ভুল — সঠিক সিনট্যাক্স নয়
search_fields = ('=title', '~content')  # ❌

# সঠিক
search_fields = ('=title', '^content')  # ✅
```

⚠️ 4. রিলেটেড ফিল্ডে ভুল সিনট্যাক্স:

```python
# ভুল — একক আন্ডারস্কোর
search_fields = ('author.username',)  # ❌

# সঠিক — ডাবল আন্ডারস্কোর
search_fields = ('author__username',)  # ✅
```

⚠️ 5. কাস্টম ফিল্টারে lookups() ভুলে যাওয়া:

```python
# ভুল — lookups() না থাকলে ফিল্টার কাজ করবে না
class MyFilter(SimpleListFilter):
    parameter_name = 'my_filter'
    # ❌ lookups() নেই

# সঠিক
class MyFilter(SimpleListFilter):
    parameter_name = 'my_filter'
    def lookups(self, request, model_admin):
        return (('value', 'Display'),)  # ✅
```

---

১১৪.১০ পেশাদার টিপস (Professional Tips)

💡 1. ফিল্টার সাইডবার অর্ডার গুরুত্বপূর্ণ:

```python
# সবচেয়ে বেশি ব্যবহৃত ফিল্টার উপরে রাখুন
list_filter = (
    'status',           # সবচেয়ে বেশি ব্যবহৃত
    'is_featured',      # দ্বিতীয়
    'category',         # তৃতীয়
    'author',           # চতুর্থ
    ('created_at', admin.DateFieldListFilter),  # শেষে
)
```

💡 2. কাস্টম ফিল্টারের জন্য ডাইনামিক lookups:

```python
class DynamicFilter(SimpleListFilter):
    def lookups(self, request, model_admin):
        # শুধু ইউজারের ডেটা দেখান
        if request.user.is_superuser:
            return (('all', 'All'),)
        return (('mine', 'My Posts'), ('others', "Others' Posts"))
```

💡 3. সার্চ টার্ম হাইলাইট:

```python
def get_search_results(self, request, queryset, search_term):
    queryset, use_distinct = super().get_search_results(request, queryset, search_term)
    # সার্চ টার্ম সংরক্ষণ করুন
    self.search_term = search_term
    return queryset, use_distinct

def title_with_highlight(self, obj):
    if hasattr(self, 'search_term') and self.search_term:
        return obj.title.replace(
            self.search_term,
            f'<mark>{self.search_term}</mark>'
        )
    return obj.title
title_with_highlight.allow_tags = True
```

💡 4. ফিল্টার প্রিসেট তৈরি:

```python
# URL-এ ফিল্টার প্রিসেট
# /admin/blog/post/?status__exact=published&is_featured__exact=1
# এই URL বুকমার্ক করে রাখতে পারেন
```

💡 5. সার্চ ফিল্ডের জন্য হেল্প টেক্সট:

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = ('title', 'content', 'author__username')
    
    def get_search_results(self, request, queryset, search_term):
        # খালি সার্চে হেল্প টেক্সট
        if not search_term:
            self.message_user(request, "Try searching by title, content, or author name.")
        return super().get_search_results(request, queryset, search_term)
```

---

১১৪.১১ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ ফিল্টার এবং সার্চ:

```python
# Skillion/courses/admin.py
from django.contrib import admin
from django.contrib.admin import SimpleListFilter
from django.db.models import Q
from .models import Course, Enrollment, Review

class EnrollmentStatusFilter(SimpleListFilter):
    """এনরোলমেন্ট স্ট্যাটাস অনুযায়ী ফিল্টার"""
    title = 'Enrollment Status'
    parameter_name = 'enrollment_status'
    
    def lookups(self, request, model_admin):
        return (
            ('enrolled', 'Enrolled'),
            ('in_progress', 'In Progress'),
            ('completed', 'Completed'),
            ('dropped', 'Dropped'),
        )
    
    def queryset(self, request, queryset):
        if self.value() == 'enrolled':
            return queryset.filter(enrollments__is_active=True)
        if self.value() == 'in_progress':
            return queryset.filter(
                enrollments__is_active=True,
                enrollments__progress__lt=100,
                enrollments__is_completed=False
            )
        if self.value() == 'completed':
            return queryset.filter(enrollments__is_completed=True)
        if self.value() == 'dropped':
            return queryset.filter(enrollments__is_active=False)
        return queryset

class CourseAdmin(admin.ModelAdmin):
    # ফিল্টার কনফিগারেশন
    list_filter = (
        'status',
        'is_active',
        'is_featured',
        ('teacher', admin.RelatedOnlyFieldListFilter),
        ('category', admin.RelatedOnlyFieldListFilter),
        ('created_at', admin.DateFieldListFilter),
        ('enrollment_status', EnrollmentStatusFilter),  # কাস্টম ফিল্টার
    )
    
    # সার্চ কনফিগারেশন
    search_fields = (
        'title',
        'description',
        'teacher__user__username',
        'teacher__user__email',
        'teacher__user__first_name',
        'teacher__user__last_name',
        'category__name',
    )
    
    def get_search_results(self, request, queryset, search_term):
        """কাস্টম সার্চ লজিক"""
        queryset, use_distinct = super().get_search_results(request, queryset, search_term)
        
        # প্রাইস রেঞ্জ সার্চ (যেমন: "price:100-200")
        import re
        price_match = re.search(r'price:(\d+)-(\d+)', search_term)
        if price_match:
            min_price = float(price_match.group(1))
            max_price = float(price_match.group(2))
            queryset = queryset.filter(
                Q(price__gte=min_price, price__lte=max_price) |
                Q(discount_price__gte=min_price, discount_price__lte=max_price)
            )
        
        # ফ্রি কোর্স সার্চ
        if 'free' in search_term.lower():
            queryset = queryset.filter(is_free=True)
        
        # ফিচার্ড কোর্স সার্চ
        if 'featured' in search_term.lower():
            queryset = queryset.filter(is_featured=True)
        
        return queryset, use_distinct

# Skillion/accounts/admin.py
class StudentAdmin(admin.ModelAdmin):
    list_filter = (
        'is_active',
        'enrolled_courses',
        ('user__date_joined', admin.DateFieldListFilter),
    )
    
    search_fields = (
        'user__username',
        'user__email',
        'user__first_name',
        'user__last_name',
        'student_id',
        'phone',
    )

# Skillion/payments/admin.py
class PaymentAdmin(admin.ModelAdmin):
    list_filter = (
        'status',
        'payment_method',
        ('payment_date', admin.DateFieldListFilter),
    )
    
    search_fields = (
        'student__user__username',
        'student__user__email',
        'course__title',
        'transaction_id',
        '=order_id',
    )
```

---

১১৪.১২ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: list_filter এবং search_fields-এর মধ্যে পার্থক্য কী?
উত্তর: list_filter প্রি-ডিফাইনড ফিল্টার অপশন দেখায় (যেমন: স্ট্যাটাস, ক্যাটেগরি) যা ব্যবহারকারী ক্লিক করে ফিল্টার করতে পারেন। search_fields একটি টেক্সট বক্স তৈরি করে যেখানে ব্যবহারকারী টাইপ করে ডেটা খুঁজতে পারেন। ফিল্টার সাধারণত ডেটার শ্রেণীবিভাগের জন্য, আর সার্চ নির্দিষ্ট ডেটা খোঁজার জন্য।

🎯 2. প্রশ্ন: SimpleListFilter-এর lookups() এবং queryset() মেথড কী কাজ করে?
উত্তর: lookups() মেথড ফিল্টার অপশনগুলোর লিস্ট রিটার্ন করে — প্রতিটি টাপল (value, display_name) আকারে। Django এই লিস্ট থেকে UI তৈরি করে। queryset() মেথড ইউজারের সিলেক্ট করা ভ্যালু অনুযায়ী কোয়েরিসেট ফিল্টার করে। self.value() দিয়ে ইউজারের সিলেক্ট করা ভ্যালু অ্যাক্সেস করা যায়।

🎯 3. প্রশ্ন: search_fields-এ = (exact) এবং ডিফল্ট (icontains) ব্যবহারের পার্থক্য কী?
উত্তর: ডিফল্ট (icontains) case-insensitive partial match করে — LIKE '%search%', যা ধীর কিন্তু বেশি ফলাফল দেয়। = (exact) exact match করে — = 'search', যা দ্রুত কিন্তু সম্পূর্ণ মিল খুঁজে। Exact match সাধারণত কোড, আইডি, বা ইউনিক ফিল্ডের জন্য ব্যবহার করা হয়।

🎯 4. প্রশ্ন: RelatedOnlyFieldListFilter কেন ব্যবহার করবেন?
উত্তর: ডিফল্ট ForeignKey ফিল্টার সম্পর্কিত মডেলের সব রেকর্ড দেখায়। RelatedOnlyFieldListFilter শুধু সেই রেকর্ডগুলো দেখায় যেগুলো বর্তমান মডেলে ব্যবহৃত হচ্ছে। এটি বড় ডেটাবেসে পারফরম্যান্স উন্নত করে এবং ফিল্টার সাইডবারকে পরিষ্কার রাখে।

🎯 5. প্রশ্ন: get_search_results() ওভাররাইড করে কী কী করা যায়?
উত্তর:

· কাস্টম সার্চ লজিক যোগ করা (যেমন: "published" টার্মে ফিল্টার)
· নম্বর, ডেট, বা রেঞ্জ সার্চ
· একাধিক টার্ম পার্স করা
· রিলেটেড ডেটা সার্চ কাস্টমাইজ করা
· বিশেষ কীওয়ার্ড হ্যান্ডেল করা (যেমন: "price:100-200")
· পারফরম্যান্স অপটিমাইজ করা

🎯 6. প্রশ্ন: search_fields-এ রিলেটেড ফিল্ড ব্যবহারের নিয়ম কী?
উত্তর: ডাবল আন্ডারস্কোর (__) ব্যবহার করতে হয়। যেমন: author__username, category__name। নেস্টেড সম্পর্কও কাজ করে: author__profile__bio। পারফরম্যান্সের জন্য list_select_related বা get_queryset()-এ select_related ব্যবহার করা উচিত।

🎯 7. প্রশ্ন: কাস্টম ফিল্টারে কীভাবে ডাইনামিক lookups তৈরি করবেন?
উত্তর: lookups() মেথডে ডেটাবেস কোয়েরি চালিয়ে ডাইনামিক ডেটা ব্যবহার করতে পারেন। যেমন: শুধু অ্যাকটিভ ক্যাটেগরি দেখানো, ইউজারের পারমিশন অনুযায়ী অপশন পরিবর্তন, অথবা ডেটাবেস থেকে ইউনিক মান বের করে দেখানো।

🎯 8. প্রশ্ন: ফিল্টার এবং সার্চের পারফরম্যান্স কীভাবে উন্নত করবেন?
উত্তর:

1. ডেটাবেস ইনডেক্স তৈরি করুন (db_index=True)
2. RelatedOnlyFieldListFilter ব্যবহার করুন
3. কম ফিল্ডে সার্চ করুন
4. Exact match ব্যবহার করুন যেখানে সম্ভব
5. list_per_page কমান
6. show_full_result_count = False দিন
7. PostgreSQL full-text search ব্যবহার করুন

🎯 9. প্রশ্ন: Skillion প্রজেক্টে আপনি কী কী কাস্টম ফিল্টার ব্যবহার করবেন?
উত্তর:

· EnrollmentStatusFilter — এনরোলমেন্ট স্ট্যাটাস (Enrolled, In Progress, Completed, Dropped)
· PriceRangeFilter — প্রাইস রেঞ্জ (Under $50, $50-100, etc.)
· DateRangeFilter — ডেট রেঞ্জ (Today, This Week, This Month, etc.)
· StudentCountFilter — শিক্ষার্থী সংখ্যা (0-10, 10-50, 50-100, 100+)
· RatingFilter — রেটিং (1★, 2★, 3★, 4★, 5★)

🎯 10. প্রশ্ন: get_search_results()-এ use_distinct প্যারামিটার কী কাজ করে?
উত্তর: use_distinct বুলিয়ান ভ্যালু যা Django-কে বলে যে DISTINCT ব্যবহার করতে হবে কিনা। যখন আপনি JOIN করা টেবিলে সার্চ করেন, তখন ডুপ্লিকেট রেকর্ড আসতে পারে। use_distinct=True দিলে Django SELECT DISTINCT ব্যবহার করে ডুপ্লিকেট বাদ দেয়। সাধারণত ManyToManyField বা রিলেটেড ফিল্ডে সার্চ করলে True দিতে হয়।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৪ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১৪ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১৫-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই