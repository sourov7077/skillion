━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৩: অ্যাডমিন লিস্ট ডিসপ্লে কাস্টমাইজেশন (Admin List Display Customization)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা ModelAdmin-এর বিভিন্ন অপশন সম্পর্কে জেনেছি। এই অধ্যায়ে আমরা বিশেষভাবে list_display-এর গভীরে প্রবেশ করব। list_display হলো অ্যাডমিনের সবচেয়ে গুরুত্বপূর্ণ এবং শক্তিশালী ফিচারগুলোর একটি। এটি শুধু কোন ফিল্ড দেখাবে তা নির্ধারণ করে না, বরং আপনি কীভাবে ডেটা প্রদর্শন করবেন, কীভাবে সর্ট করবেন, কীভাবে রঙ বা ফরম্যাটিং যোগ করবেন — সবকিছুই কাস্টমাইজ করতে পারেন।

📌 এই অধ্যায়ে যা যা শিখবেন:
• list_display-এর বিস্তারিত এবং এর সব অপশন
• মডেল ফিল্ড, মডেল মেথড, এবং ModelAdmin মেথড ব্যবহার
• কাস্টম callable ফাংশন ব্যবহার
• short_description, admin_order_field, boolean, empty_value_display
• allow_tags এবং format_html ব্যবহার
• ডাইনামিক list_display (get_list_display)
• list_display-এ সম্পর্কিত ফিল্ড প্রদর্শন
• list_display-এ কাস্টম HTML এবং CSS
• list_display-এ এগ্রিগেট ফাংশন (Count, Sum, Avg)
• list_display-এ কন্ডিশনাল ডিসপ্লে
• list_display-এ আইকন এবং ব্যাজ
• list_display পারফরম্যান্স অপটিমাইজেশন
• list_display-এর সীমাবদ্ধতা এবং সমাধান

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১৩.১ list_display-এর বিস্তারিত

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.১.১ list_display কী এবং কেন গুরুত্বপূর্ণ?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

list_display হলো ModelAdmin-এর একটি অ্যাট্রিবিউট যা অ্যাডমিন চেঞ্জলিস্ট (change list) পৃষ্ঠায় কোন ফিল্ড বা মেথড কলাম হিসেবে প্রদর্শিত হবে তা নির্ধারণ করে। এটি অ্যাডমিন ইন্টারফেসের সবচেয়ে গুরুত্বপূর্ণ কাস্টমাইজেশন টুল কারণ:

১. ডেটা ওভারভিউ: ব্যবহারকারীকে দ্রুত ডেটার সারমর্ম বুঝতে সাহায্য করে
২. অ্যাকশন গাইড: ব্যবহারকারী কোন ডেটা নিয়ে কাজ করবেন তা সিদ্ধান্ত নিতে সাহায্য করে
৩. সর্টিং: ব্যবহারকারী কলাম হেডারে ক্লিক করে ডেটা সর্ট করতে পারেন
৪. কাস্টমাইজেশন: আপনি চাইলে যেকোনো জটিল ডেটা প্রদর্শন করতে পারেন

Django Source Code থেকে:

```python
# django/contrib/admin/options.py

class ModelAdmin(BaseModelAdmin):
    # ডিফল্ট list_display — শুধু __str__() মেথড দেখায়
    list_display = ('__str__',)
    
    def get_list_display(self, request):
        """
        Return a sequence containing the fields to be displayed on the
        changelist.
        """
        return self.list_display
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.১.২ list_display-এ কী কী ব্যবহার করা যায়?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

list_display টাপল বা লিস্টে নিচের যেকোনো কিছু ব্যবহার করা যায়:

ধরন উদাহরণ বর্ণনা
মডেল ফিল্ড 'title', 'author', 'price' মডেলের সরাসরি ফিল্ড
মডেল মেথড 'get_full_name', 'is_published' মডেল ক্লাসে ডিফাইন করা মেথড
ModelAdmin মেথড 'custom_column' ModelAdmin ক্লাসে ডিফাইন করা মেথড
Callable ফাংশন full_name বাইরে ডিফাইন করা ফাংশন
str '__str__' মডেলের স্ট্রিং রিপ্রেজেন্টেশন
Related Field 'author__name' ForeignKey-এর মাধ্যমে সম্পর্কিত ফিল্ড

একটি পূর্ণাঙ্গ উদাহরণ দেখি:

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class Post(models.Model):
    STATUS_CHOICES = (
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    )
    
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, default='draft')
    views = models.PositiveIntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    published_at = models.DateTimeField(null=True, blank=True)
    is_featured = models.BooleanField(default=False)
    
    def __str__(self):
        return self.title
    
    # মডেল মেথড — list_display-এ ব্যবহার করা যাবে
    def short_content(self):
        return self.content[:50] + '...' if len(self.content) > 50 else self.content
    short_content.short_description = 'Content Preview'
    
    def status_color(self):
        colors = {
            'draft': '🔴',
            'published': '🟢',
            'archived': '⚫'
        }
        return colors.get(self.status, '⚪')
    status_color.short_description = 'Status'
    
    def is_new(self):
        from django.utils import timezone
        from datetime import timedelta
        return self.created_at > timezone.now() - timedelta(days=7)
    is_new.boolean = True  # চেকমার্ক/ক্রস দেখাবে
    is_new.short_description = 'New?'
    
    def get_absolute_url(self):
        return f"/blog/{self.id}/"

# admin.py
from django.contrib import admin
from django.utils.html import format_html
from .models import Post

# কাস্টম Callable ফাংশন
def author_email(obj):
    return obj.author.email
author_email.short_description = 'Author Email'
author_email.admin_order_field = 'author__email'  # সর্টিংয়ের জন্য

class PostAdmin(admin.ModelAdmin):
    list_display = (
        'title',                    # মডেল ফিল্ড
        'author',                   # মডেল ফিল্ড (ForeignKey)
        author_email,               # Callable ফাংশন
        'short_content',            # মডেল মেথড
        'status_color',             # মডেল মেথড (ইমোজি)
        'is_new',                   # মডেল মেথড (boolean)
        'views',                    # মডেল ফিল্ড
        'is_featured',              # মডেল ফিল্ড (boolean)
        'published_at',             # মডেল ফিল্ড
        'custom_action',            # ModelAdmin মেথড
    )
    
    # ModelAdmin মেথড
    def custom_action(self, obj):
        return format_html(
            '<a href="{}" class="button">View</a>',
            obj.get_absolute_url()
        )
    custom_action.short_description = 'Action'
    custom_action.allow_tags = True
```

---

১১৩.২ list_display-এ বিভিন্ন ধরনের ডেটা প্রদর্শন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.২.১ মডেল ফিল্ড সরাসরি ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

সবচেয়ে সহজ পদ্ধতি — মডেলের ফিল্ডের নাম直接用 করা:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'views', 'status', 'created_at')
```

লাইন বাই লাইন ব্যাখ্যা:

list_display = ('title', 'author', 'views', 'status', 'created_at')

Line 1: list_display
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· অর্থ: লিস্ট ডিসপ্লে — তালিকা প্রদর্শন
· উদ্দেশ্য: চেঞ্জলিস্ট পৃষ্ঠায় কোন কলাম দেখাবে তা নির্ধারণ করা
· Type: টাপল (tuple) বা লিস্ট (list)
· কেন টাপল ব্যবহার করবেন: টাপল ইমিউটেবল (পরিবর্তনযোগ্য নয়), যা ডেটা ইন্টিগ্রিটি রক্ষা করে

Line 2: 'title'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· অর্থ: শিরোনাম ফিল্ড
· উদ্দেশ্য: পোস্টের শিরোনাম দেখানো
· কীভাবে কাজ করে: Django মডেল থেকে title ফিল্ডের মান পড়ে এবং কলামে দেখায়
· সর্টিং: কলাম হেডারে ক্লিক করলে title অনুযায়ী সর্ট হবে
· ডেটাবেস: SELECT title FROM blog_post — এটাই হবে কোয়েরি

Line 3: 'author'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· অর্থ: লেখক ফিল্ড (ForeignKey)
· উদ্দেশ্য: পোস্টের লেখক দেখানো
· কীভাবে কাজ করে: Django ForeignKey-এর __str__() মেথড কল করে (যেমন: User-এর username)
· সর্টিং: author__username অনুযায়ী সর্ট হবে
· পারফরম্যান্স: ForeignKey থাকায় select_related ব্যবহার করা ভালো
· ডেটাবেস: SELECT author_id FROM blog_post — তারপর প্রতিটি author-এর জন্য আলাদা কোয়েরি (N+1 problem)

Line 4: 'views'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· অর্থ: ভিউ কাউন্ট ফিল্ড
· উদ্দেশ্য: পোস্ট কতবার দেখা হয়েছে তা দেখানো
· কীভাবে কাজ করে: সরাসরি ডেটাবেস থেকে views ফিল্ডের মান পড়ে
· সর্টিং: সংখ্যা অনুযায়ী সর্ট (Ascending/Descending)

Line 5: 'status'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· অর্থ: স্ট্যাটাস ফিল্ড (ChoiceField)
· উদ্দেশ্য: পোস্টের বর্তমান অবস্থা দেখানো
· কীভাবে কাজ করে: ChoiceField-এর get_status_display() মেথড কল করে (যেমন: 'draft' → 'Draft')
· সর্টিং: ডেটাবেসে সংরক্ষিত মান অনুযায়ী সর্ট (draft, published, archived)

Line 6: 'created_at'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· অর্থ: তৈরি করার তারিখ
· উদ্দেশ্য: কখন পোস্ট তৈরি হয়েছে তা দেখানো
· কীভাবে কাজ করে: DateTimeField-এর মান ফরম্যাট করে দেখায়
· সর্টিং: তারিখ অনুযায়ী সর্ট (নতুন → পুরাতন বা উল্টো)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.২.২ মডেল মেথড ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

মডেল ক্লাসে ডিফাইন করা মেথড list_display-এ ব্যবহার করা যায়। এটি খুবই শক্তিশালী কারণ আপনি জটিল লজিক প্রয়োগ করতে পারেন:

```python
# models.py
from django.db import models
from django.utils.html import format_html
from django.contrib.auth.models import User

class Product(models.Model):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    discount = models.DecimalField(max_digits=5, decimal_places=2, default=0)
    stock = models.PositiveIntegerField(default=0)
    category = models.ForeignKey('Category', on_delete=models.SET_NULL, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
    is_active = models.BooleanField(default=True)
    
    def __str__(self):
        return self.name
    
    # ১. কাস্টম ডেটা প্রসেসিং
    def final_price(self):
        """ডিসকাউন্ট প্রয়োগ করে চূড়ান্ত মূল্য"""
        if self.discount > 0:
            return self.price - (self.price * self.discount / 100)
        return self.price
    final_price.short_description = 'Final Price'
    final_price.admin_order_field = 'price'  # মূল্য অনুযায়ী সর্ট হবে
    
    # ২. শর্তসাপেক্ষ প্রদর্শন
    def stock_status(self):
        """স্টক অবস্থা দেখানো"""
        if self.stock > 50:
            return '✅ In Stock'
        elif self.stock > 10:
            return '⚠️ Low Stock'
        elif self.stock > 0:
            return '🔴 Very Low'
        else:
            return '❌ Out of Stock'
    stock_status.short_description = 'Stock Status'
    
    # ৩. HTML ফরম্যাটিং
    def colored_price(self):
        """রঙিন মূল্য দেখানো"""
        if self.discount > 0:
            return format_html(
                '<span style="color: red; text-decoration: line-through;">${}</span> '
                '<span style="color: green; font-weight: bold;">${}</span>',
                self.price,
                self.final_price()
            )
        return format_html('<span style="color: blue;">${}</span>', self.price)
    colored_price.short_description = 'Price'
    colored_price.allow_tags = True
    
    # ৪. বুলিয়ান ডিসপ্লে
    def is_available(self):
        """প্রোডাক্ট অ্যাভেইলেবল কিনা"""
        return self.is_active and self.stock > 0
    is_available.boolean = True  # চেকমার্ক/ক্রস দেখাবে
    is_available.short_description = 'Available'
    
    # ৫. সম্পর্কিত ডেটা অ্যাক্সেস
    def category_name(self):
        """ক্যাটেগরির নাম দেখানো"""
        return self.category.name if self.category else 'No Category'
    category_name.short_description = 'Category'
    category_name.admin_order_field = 'category__name'
    
    # ৬. ট্রান্সফর্মেশন
    def name_short(self):
        """নাম সংক্ষিপ্ত করা"""
        if len(self.name) > 30:
            return self.name[:27] + '...'
        return self.name
    name_short.short_description = 'Product Name'
    
    # ৭. টাইম ডেল্টা
    def days_since_created(self):
        """কত দিন আগে তৈরি"""
        from django.utils import timezone
        delta = timezone.now() - self.created_at
        return delta.days
    days_since_created.short_description = 'Days Old'
    days_since_created.admin_order_field = 'created_at'
    
    # ৮. ফরম্যাটেড ডেটা
    def formatted_created_at(self):
        """কাস্টম ডেট ফরম্যাট"""
        from django.utils import timezone
        return self.created_at.strftime('%b %d, %Y at %I:%M %p')
    formatted_created_at.short_description = 'Created'
    formatted_created_at.admin_order_field = 'created_at'

class ProductAdmin(admin.ModelAdmin):
    list_display = (
        'name_short',          # সংক্ষিপ্ত নাম
        'colored_price',       # রঙিন মূল্য
        'final_price',         # চূড়ান্ত মূল্য
        'stock_status',        # স্টক স্ট্যাটাস
        'is_available',        # অ্যাভেইলেবল (চেকমার্ক)
        'category_name',       # ক্যাটেগরি নাম
        'days_since_created',  # কত দিন আগে
        'formatted_created_at', # ফরম্যাটেড ডেট
    )
```

মডেল মেথডের জন্য গুরুত্বপূর্ণ অ্যাট্রিবিউটসমূহ:

📌 short_description:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: কলাম হেডার হিসেবে কী দেখাবে তা নির্ধারণ করে
· ডিফল্ট: মেথডের নাম (underscore → space)
· উদাহরণ: final_price.short_description = 'Final Price'

📌 admin_order_field:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: এই কলামে সর্ট করতে কোন ফিল্ড ব্যবহার করবে তা নির্ধারণ করে
· ডিফল্ট: None (সর্ট করা যায় না)
· উদাহরণ: final_price.admin_order_field = 'price'

📌 boolean:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: True হলে চেকমার্ক (✓), False হলে ক্রস (✗) দেখায়
· ডিফল্ট: False
· উদাহরণ: is_available.boolean = True

📌 allow_tags:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: HTML ট্যাগ নিরাপদে রেন্ডার করার অনুমতি দেয়
· ডিফল্ট: False
· উদাহরণ: colored_price.allow_tags = True

📌 empty_value_display:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· উদ্দেশ্য: খালি মানের জন্য কী দেখাবে
· ডিফল্ট: '-' (ড্যাশ)
· উদাহরণ: category_name.empty_value_display = 'None'

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.২.৩ ModelAdmin মেথড ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ModelAdmin ক্লাসের ভিতরে ডিফাইন করা মেথড list_display-এ ব্যবহার করা যায়। এর সুবিধা হলো আপনি request অ্যাক্সেস করতে পারেন:

```python
from django.contrib import admin
from django.utils.html import format_html
from django.urls import reverse

class PostAdmin(admin.ModelAdmin):
    list_display = (
        'title',
        'author',
        'custom_edit_link',      # ModelAdmin মেথড
        'admin_actions',         # ModelAdmin মেথড
        'status_badge',          # ModelAdmin মেথড
        'conditional_display',   # ModelAdmin মেথড
    )
    
    # ১. কাস্টম লিংক তৈরি
    def custom_edit_link(self, obj):
        """এডিট পেজের লিংক তৈরি"""
        url = reverse('admin:blog_post_change', args=[obj.id])
        return format_html('<a href="{}" class="button">✏️ Edit</a>', url)
    custom_edit_link.short_description = 'Edit'
    custom_edit_link.allow_tags = True
    
    # ২. একাধিক অ্যাকশন বাটন
    def admin_actions(self, obj):
        """একাধিক অ্যাকশন বাটন"""
        edit_url = reverse('admin:blog_post_change', args=[obj.id])
        delete_url = reverse('admin:blog_post_delete', args=[obj.id])
        view_url = obj.get_absolute_url() if hasattr(obj, 'get_absolute_url') else '#'
        
        return format_html(
            '<a href="{}" class="button" style="background: #79aec8;">Edit</a> '
            '<a href="{}" class="button" style="background: #ba2121; color: white;">Delete</a> '
            '<a href="{}" class="button" style="background: #417690;" target="_blank">View</a>',
            edit_url,
            delete_url,
            view_url
        )
    admin_actions.short_description = 'Actions'
    admin_actions.allow_tags = True
    
    # ৩. কন্ডিশনাল স্ট্যাটাস ব্যাজ
    def status_badge(self, obj):
        """স্ট্যাটাস অনুযায়ী রঙিন ব্যাজ"""
        status_colors = {
            'draft': '#ff9800',      # Orange
            'published': '#4caf50',   # Green
            'archived': '#9e9e9e',    # Gray
        }
        color = status_colors.get(obj.status, '#000000')
        return format_html(
            '<span style="background: {}; color: white; padding: 2px 10px; border-radius: 12px; font-size: 12px;">{}</span>',
            color,
            obj.get_status_display()
        )
    status_badge.short_description = 'Status'
    status_badge.allow_tags = True
    status_badge.admin_order_field = 'status'
    
    # ৪. ইউজার-ভিত্তিক কন্ডিশনাল ডিসপ্লে
    def conditional_display(self, obj):
        """সুপার ইউজারদের জন্য অতিরিক্ত তথ্য"""
        if self.request and self.request.user.is_superuser:
            return f"ID: {obj.id} | Views: {obj.views}"
        return "—"
    conditional_display.short_description = 'Admin Info'
    
    # ৫. কাস্টম মেথডে request অ্যাক্সেস
    def get_list_display(self, request):
        """ডাইনামিক list_display"""
        self.request = request  # অন্যান্য মেথডে request ব্যবহারের জন্য
        if request.user.is_superuser:
            return self.list_display + ('conditional_display',)
        return self.list_display
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.২.৪ Callable ফাংশন ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

মডেল বা ModelAdmin-এর বাইরে ডিফাইন করা ফাংশনও list_display-এ ব্যবহার করা যায়:

```python
# functions.py (আলাদা ফাইল)
from django.utils.html import format_html
from django.urls import reverse

def full_name_with_link(obj):
    """পূর্ণ নাম লিংক সহ"""
    if hasattr(obj, 'author') and obj.author:
        url = reverse('admin:auth_user_change', args=[obj.author.id])
        return format_html(
            '<a href="{}">{}</a>',
            url,
            obj.author.get_full_name() or obj.author.username
        )
    return '—'
full_name_with_link.short_description = 'Author (Full)'
full_name_with_link.admin_order_field = 'author__username'

def word_count(obj):
    """কন্টেন্টের শব্দ সংখ্যা"""
    if hasattr(obj, 'content'):
        return len(obj.content.split())
    return 0
word_count.short_description = 'Words'
word_count.admin_order_field = 'content'  # যদিও সর্ট করা সম্ভব নয়

def reading_time(obj):
    """পড়ার সময় (প্রতি মিনিটে ২০০ শব্দ)"""
    if hasattr(obj, 'content'):
        words = len(obj.content.split())
        minutes = max(1, round(words / 200))
        return f"{minutes} min"
    return '—'
reading_time.short_description = 'Read Time'

def excerpt(obj):
    """সংক্ষিপ্ত উদ্ধৃতি"""
    if hasattr(obj, 'content'):
        return obj.content[:100] + '...' if len(obj.content) > 100 else obj.content
    return '—'
excerpt.short_description = 'Excerpt'

# admin.py
from .functions import full_name_with_link, word_count, reading_time, excerpt

class PostAdmin(admin.ModelAdmin):
    list_display = (
        'title',
        full_name_with_link,   # Callable ফাংশন
        word_count,            # Callable ফাংশন
        reading_time,          # Callable ফাংশন
        excerpt,               # Callable ফাংশন
        'published_at',
    )
```

---

১১৩.৩ list_display-এ এডভান্সড টেকনিক

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৩.১ HTML এবং CSS ফরম্যাটিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

format_html() এবং mark_safe() ব্যবহার করে rich HTML কন্টেন্ট দেখানো যায়:

```python
from django.utils.html import format_html, mark_safe
from django.utils.safestring import SafeString

class ProductAdmin(admin.ModelAdmin):
    list_display = (
        'name',
        'thumbnail_preview',    # ইমেজ থাম্বনেইল
        'price_with_currency',  # কারেন্সি সহ মূল্য
        'stock_indicator',      # স্টক ইন্ডিকেটর (বার)
        'rating_stars',         # রেটিং স্টার
        'category_badge',       # ক্যাটেগরি ব্যাজ
        'status_toggle',        # টগল বাটন
        'progress_bar',         # প্রগ্রেস বার
    )
    
    def thumbnail_preview(self, obj):
        """ইমেজ থাম্বনেইল প্রিভিউ"""
        if hasattr(obj, 'image') and obj.image:
            return format_html(
                '<img src="{}" width="50" height="50" style="border-radius: 5px; object-fit: cover;" />',
                obj.image.url
            )
        return format_html(
            '<span style="color: #999; font-size: 20px;">🖼️</span>'
        )
    thumbnail_preview.short_description = 'Image'
    thumbnail_preview.allow_tags = True
    
    def price_with_currency(self, obj):
        """কারেন্সি সহ মূল্য"""
        return format_html(
            '<span style="font-weight: bold; color: #2e7d32;">$ {:.2f}</span>',
            obj.price
        )
    price_with_currency.short_description = 'Price'
    price_with_currency.admin_order_field = 'price'
    price_with_currency.allow_tags = True
    
    def stock_indicator(self, obj):
        """স্টক ইন্ডিকেটর বার"""
        if obj.stock > 100:
            width = 100
            color = '#4caf50'
        elif obj.stock > 50:
            width = 75
            color = '#8bc34a'
        elif obj.stock > 10:
            width = 50
            color = '#ff9800'
        elif obj.stock > 0:
            width = 25
            color = '#f44336'
        else:
            width = 0
            color = '#9e9e9e'
        
        return format_html(
            '<div style="background: #e0e0e0; border-radius: 10px; height: 20px; width: 100px; position: relative;">'
            '<div style="background: {}; border-radius: 10px; height: 20px; width: {}%; transition: width 0.3s;"></div>'
            '<span style="position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); font-size: 10px; font-weight: bold;">{}</span>'
            '</div>',
            color,
            width,
            obj.stock
        )
    stock_indicator.short_description = 'Stock'
    stock_indicator.admin_order_field = 'stock'
    stock_indicator.allow_tags = True
    
    def rating_stars(self, obj):
        """রেটিং স্টার দেখানো"""
        if not hasattr(obj, 'rating'):
            return '—'
        rating = obj.rating
        full_stars = int(rating)
        half_star = rating - full_stars >= 0.5
        empty_stars = 5 - full_stars - (1 if half_star else 0)
        
        stars = '⭐' * full_stars
        if half_star:
            stars += '✨'
        stars += '☆' * empty_stars
        
        return format_html(
            '<span style="font-size: 16px;">{} <span style="font-size: 12px; color: #666;">({:.1f})</span></span>',
            stars,
            rating
        )
    rating_stars.short_description = 'Rating'
    rating_stars.admin_order_field = 'rating'
    rating_stars.allow_tags = True
    
    def category_badge(self, obj):
        """ক্যাটেগরি ব্যাজ"""
        if hasattr(obj, 'category') and obj.category:
            colors = {
                'Electronics': '#2196f3',
                'Books': '#4caf50',
                'Clothing': '#e91e63',
                'Food': '#ff9800',
                'Default': '#9e9e9e'
            }
            color = colors.get(obj.category.name, colors['Default'])
            return format_html(
                '<span style="background: {}; color: white; padding: 3px 12px; border-radius: 15px; font-size: 11px; font-weight: bold;">{}</span>',
                color,
                obj.category.name
            )
        return '—'
    category_badge.short_description = 'Category'
    category_badge.allow_tags = True
    
    def status_toggle(self, obj):
        """অ্যাকটিভ/ইনঅ্যাকটিভ টগল বাটন"""
        if obj.is_active:
            return format_html(
                '<span style="background: #4caf50; color: white; padding: 4px 12px; border-radius: 4px; cursor: pointer;">✓ Active</span>'
            )
        return format_html(
            '<span style="background: #f44336; color: white; padding: 4px 12px; border-radius: 4px; cursor: pointer;">✗ Inactive</span>'
        )
    status_toggle.short_description = 'Status'
    status_toggle.admin_order_field = 'is_active'
    status_toggle.allow_tags = True
    
    def progress_bar(self, obj):
        """প্রগ্রেস বার (যেমন: কোর্স কমপ্লিশন)"""
        if hasattr(obj, 'progress'):
            progress = obj.progress
            return format_html(
                '<div style="background: #e0e0e0; border-radius: 10px; height: 20px; width: 120px; position: relative;">'
                '<div style="background: linear-gradient(90deg, #4caf50, #8bc34a); border-radius: 10px; height: 20px; width: {}%; transition: width 0.5s;"></div>'
                '<span style="position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); font-size: 11px; font-weight: bold; color: #333;">{}%</span>'
                '</div>',
                progress,
                progress
            )
        return '—'
    progress_bar.short_description = 'Progress'
    progress_bar.admin_order_field = 'progress'
    progress_bar.allow_tags = True
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৩.২ এগ্রিগেট ফাংশন (Count, Sum, Avg)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

get_queryset()-এ annotate() ব্যবহার করে এগ্রিগেট ডেটা দেখানো যায়:

```python
from django.db.models import Count, Sum, Avg, Q
from django.contrib import admin
from .models import Course, Enrollment, Review

class CourseAdmin(admin.ModelAdmin):
    list_display = (
        'title',
        'teacher',
        'student_count',        # মোট শিক্ষার্থী
        'active_students',      # সক্রিয় শিক্ষার্থী
        'completed_students',   # সম্পন্নকারী শিক্ষার্থী
        'average_rating',       # গড় রেটিং
        'total_reviews',        # মোট রিভিউ
        'revenue',              #总收入
        'completion_rate',      # কমপ্লিশন রেট
    )
    
    def get_queryset(self, request):
        """অ্যানোটেটেড কোয়েরিসেট"""
        qs = super().get_queryset(request)
        return qs.annotate(
            # মোট শিক্ষার্থী (Enrollment-এ যারা আছে)
            student_count=Count('enrollments', distinct=True),
            
            # সক্রিয় শিক্ষার্থী (যারা ড্রপআউট করেনি)
            active_students=Count(
                'enrollments',
                filter=Q(enrollments__is_active=True),
                distinct=True
            ),
            
            # সম্পন্নকারী শিক্ষার্থী
            completed_students=Count(
                'enrollments',
                filter=Q(enrollments__is_completed=True),
                distinct=True
            ),
            
            # গড় রেটিং
            average_rating=Avg('reviews__rating'),
            
            # মোট রিভিউ
            total_reviews=Count('reviews', distinct=True),
            
            #总收入 (পেমেন্ট থেকে)
            revenue=Sum('payments__amount', filter=Q(payments__status='completed')),
        )
    
    def student_count(self, obj):
        """মোট শিক্ষার্থী"""
        return obj.student_count or 0
    student_count.short_description = 'Total Students'
    student_count.admin_order_field = 'student_count'
    
    def active_students(self, obj):
        """সক্রিয় শিক্ষার্থী"""
        return obj.active_students or 0
    active_students.short_description = 'Active'
    active_students.admin_order_field = 'active_students'
    
    def completed_students(self, obj):
        """সম্পন্নকারী"""
        return obj.completed_students or 0
    completed_students.short_description = 'Completed'
    completed_students.admin_order_field = 'completed_students'
    
    def average_rating(self, obj):
        """গড় রেটিং"""
        if obj.average_rating:
            return f"{obj.average_rating:.1f} ★"
        return 'No reviews'
    average_rating.short_description = 'Avg Rating'
    average_rating.admin_order_field = 'average_rating'
    
    def total_reviews(self, obj):
        """মোট রিভিউ"""
        return obj.total_reviews or 0
    total_reviews.short_description = 'Reviews'
    total_reviews.admin_order_field = 'total_reviews'
    
    def revenue(self, obj):
        """总收入"""
        if obj.revenue:
            return f"${obj.revenue:.2f}"
        return '$0.00'
    revenue.short_description = 'Revenue'
    revenue.admin_order_field = 'revenue'
    
    def completion_rate(self, obj):
        """কমপ্লিশন রেট (%)"""
        if obj.student_count and obj.student_count > 0:
            rate = (obj.completed_students / obj.student_count) * 100
            color = '#4caf50' if rate > 70 else '#ff9800' if rate > 40 else '#f44336'
            return format_html(
                '<span style="color: {}; font-weight: bold;">{:.1f}%</span>',
                color,
                rate
            )
        return '0%'
    completion_rate.short_description = 'Completion Rate'
    completion_rate.admin_order_field = 'completed_students'
    completion_rate.allow_tags = True
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৩.৩ কন্ডিশনাল ডিসপ্লে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শর্ত অনুযায়ী ভিন্ন ডেটা দেখানো:

```python
class OrderAdmin(admin.ModelAdmin):
    list_display = (
        'order_id',
        'customer',
        'status_display',        # কন্ডিশনাল স্ট্যাটাস
        'priority_display',      # প্রায়োরিটি
        'amount_display',        # কন্ডিশনাল অ্যামাউন্ট
        'delivery_status',       # ডেলিভারি স্ট্যাটাস
        'age_display',           # অর্ডারের বয়স অনুযায়ী
        'special_offer',         # বিশেষ অফার
    )
    
    def status_display(self, obj):
        """স্ট্যাটাস অনুযায়ী ভিন্ন ডিসপ্লে"""
        statuses = {
            'pending': ('⏳ Pending', '#ff9800'),
            'processing': ('🔄 Processing', '#2196f3'),
            'shipped': ('📦 Shipped', '#8bc34a'),
            'delivered': ('✅ Delivered', '#4caf50'),
            'cancelled': ('❌ Cancelled', '#f44336'),
            'refunded': ('💰 Refunded', '#9e9e9e'),
        }
        status, color = statuses.get(obj.status, ('Unknown', '#000000'))
        return format_html(
            '<span style="background: {}; color: white; padding: 2px 10px; border-radius: 12px; font-size: 12px;">{}</span>',
            color,
            status
        )
    status_display.short_description = 'Status'
    status_display.admin_order_field = 'status'
    status_display.allow_tags = True
    
    def priority_display(self, obj):
        """প্রায়োরিটি অনুযায়ী রঙ"""
        if obj.priority == 'high':
            return format_html(
                '<span style="color: #f44336; font-weight: bold;">🔴 High</span>'
            )
        elif obj.priority == 'medium':
            return format_html(
                '<span style="color: #ff9800; font-weight: bold;">🟡 Medium</span>'
            )
        return format_html(
            '<span style="color: #4caf50; font-weight: bold;">🟢 Low</span>'
        )
    priority_display.short_description = 'Priority'
    priority_display.admin_order_field = 'priority'
    priority_display.allow_tags = True
    
    def amount_display(self, obj):
        """অ্যামাউন্টের উপর ভিত্তি করে কন্ডিশনাল ডিসপ্লে"""
        if obj.amount > 1000:
            return format_html(
                '<span style="color: #f44336; font-weight: bold;">$ {:.2f} 🔥</span>',
                obj.amount
            )
        elif obj.amount > 500:
            return format_html(
                '<span style="color: #ff9800; font-weight: bold;">$ {:.2f}</span>',
                obj.amount
            )
        return format_html(
            '<span style="color: #4caf50;">$ {:.2f}</span>',
            obj.amount
        )
    amount_display.short_description = 'Amount'
    amount_display.admin_order_field = 'amount'
    amount_display.allow_tags = True
    
    def delivery_status(self, obj):
        """ডেলিভারি সময় অনুযায়ী"""
        from django.utils import timezone
        if obj.delivered_at:
            return '✅ Delivered'
        elif obj.shipped_at:
            days = (timezone.now() - obj.shipped_at).days
            if days > 7:
                return '⚠️ Delayed'
            elif days > 3:
                return '🚚 In Transit'
            else:
                return '📦 Just Shipped'
        return '⏳ Not Shipped'
    delivery_status.short_description = 'Delivery'
    
    def age_display(self, obj):
        """অর্ডারের বয়স অনুযায়ী"""
        from django.utils import timezone
        days = (timezone.now() - obj.created_at).days
        if days > 30:
            return format_html(
                '<span style="color: #9e9e9e;">{} days (Old)</span>',
                days
            )
        elif days > 7:
            return format_html(
                '<span style="color: #ff9800;">{} days</span>',
                days
            )
        return format_html(
            '<span style="color: #4caf50; font-weight: bold;">{} days (New)</span>',
            days
        )
    age_display.short_description = 'Age'
    age_display.admin_order_field = 'created_at'
    age_display.allow_tags = True
    
    def special_offer(self, obj):
        """বিশেষ অফার চিহ্নিত"""
        if obj.amount > 500 and obj.status == 'pending':
            return '🎁 Free Shipping'
        elif obj.amount > 200:
            return '🛡️ 10% Off'
        return '—'
    special_offer.short_description = 'Special Offer'
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৩.৪ রিলেটেড ফিল্ড ডিসপ্লে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

__ (ডাবল আন্ডারস্কোর) ব্যবহার করে সম্পর্কিত মডেলের ফিল্ড দেখানো:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = (
        'title',
        'author__username',      # User মডেলের username
        'author__email',         # User মডেলের email
        'author__profile__bio',  # Profile মডেলের bio (নেস্টেড)
        'category__name',        # Category মডেলের name
        'category__parent__name', # Parent Category-র name (নেস্টেড)
        'author__first_name',    # প্রথম নাম
        'author__last_name',     # শেষ নাম
    )
    
    # রিলেটেড ফিল্ডে সর্টিং
    list_select_related = ('author', 'author__profile', 'category', 'category__parent')
```

সম্পর্কিত ফিল্ডের জন্য গুরুত্বপূর্ণ নোট:

1. সর্টিং: author__username দিয়ে সর্ট করতে admin_order_field লাগবে না — Django বুঝতে পারে
2. পারফরম্যান্স: list_select_related ব্যবহার করা আবশ্যক, নয়তো N+1 কোয়েরি সমস্যা হবে
3. নেস্টেড: category__parent__name — তিন স্তর পর্যন্ত যায়
4. লিমিটেশন: __ দিয়ে মেথড কল করা যায় না, শুধু ফিল্ড

ডেটাবেস কোয়েরি তুলনা:

```python
# list_select_related=False (ডিফল্ট) — ১৫টি পোস্টের জন্য:
# SELECT * FROM blog_post; (1 query)
# SELECT * FROM auth_user WHERE id=1; (1 query)
# SELECT * FROM auth_user WHERE id=2; (1 query)
# ... প্রতিটি পোস্টের জন্য আলাদা query
# মোট: 1 + N queries (N = পোস্ট সংখ্যা)

# list_select_related=True — ১৫টি পোস্টের জন্য:
# SELECT blog_post.*, auth_user.*, blog_category.* 
# FROM blog_post 
# LEFT JOIN auth_user ON blog_post.author_id = auth_user.id
# LEFT JOIN blog_category ON blog_post.category_id = blog_category.id;
# মোট: 1 query (JOIN ব্যবহার করে)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৩.৫ list_display-এ str এবং কাস্টম str

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

__str__ মেথড list_display-এ ব্যবহার করলে মডেলের ডিফল্ট স্ট্রিং রিপ্রেজেন্টেশন দেখায়:

```python
# models.py
class Category(models.Model):
    name = models.CharField(max_length=100)
    parent = models.ForeignKey('self', on_delete=models.SET_NULL, null=True, blank=True)
    
    def __str__(self):
        # Category: Electronics > Mobile > Smartphones
        if self.parent:
            return f"{self.parent} > {self.name}"
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    
    def __str__(self):
        # Post: "Django Tutorial" (Tech)
        return f'"{self.title}" ({self.category})'

# admin.py
class PostAdmin(admin.ModelAdmin):
    list_display = ('__str__', 'category', 'author', 'created_at')
    # এখানে '__str__' কলামে পোস্টের সম্পূর্ণ স্ট্রিং রিপ্রেজেন্টেশন দেখাবে
```

__str__ কাস্টমাইজ করার সুবিধা:

1. কাস্টম ফরম্যাট: যেকোনোভাবে ডেটা ফরম্যাট করতে পারেন
2. রিলেটেড ডেটা: সম্পর্কিত মডেলের ডেটা অন্তর্ভুক্ত করতে পারেন
3. কন্ডিশন: শর্ত অনুযায়ী ভিন্ন স্ট্রিং দিতে পারেন

```python
# models.py
class Order(models.Model):
    order_id = models.CharField(max_length=20)
    customer = models.ForeignKey(User, on_delete=models.CASCADE)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        status_icons = {
            'pending': '⏳',
            'shipped': '📦',
            'delivered': '✅',
            'cancelled': '❌',
        }
        icon = status_icons.get(self.status, '🔄')
        return f"{icon} #{self.order_id} - {self.customer.username} (${self.amount})"
```

---

১১৩.৪ ডাইনামিক list_display (get_list_display)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৪.১ ইউজার-ভিত্তিক ডাইনামিক ডিসপ্লে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

get_list_display() মেথড ওভাররাইড করে ইউজারের পারমিশন বা রোল অনুযায়ী ভিন্ন কলাম দেখানো:

```python
class PostAdmin(admin.ModelAdmin):
    # বেস list_display (সকলের জন্য)
    list_display = ('title', 'author', 'created_at')
    
    def get_list_display(self, request):
        """ইউজার-ভিত্তিক ডাইনামিক list_display"""
        
        # বেস কলাম (সবাই দেখতে পাবে)
        base_display = ['title', 'author', 'created_at']
        
        # সুপার ইউজার: অতিরিক্ত কলাম
        if request.user.is_superuser:
            base_display.extend([
                'views',
                'is_published',
                'is_featured',
                'admin_actions',
            ])
        
        # স্টাফ ইউজার: মাঝারি কলাম
        elif request.user.is_staff:
            base_display.extend([
                'views',
                'is_published',
                'edit_link',
            ])
        
        # সাধারণ ইউজার: শুধু বেস
        else:
            # ইউজার যদি দেখার অনুমতি না পায়, তাহলে খালি
            if not request.user.has_perm('blog.view_post'):
                return ['__str__']
        
        return tuple(base_display)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৪.২ কুয়েরি প্যারামিটার-ভিত্তিক ডাইনামিক ডিসপ্লে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

URL-এর query parameter অনুযায়ী ভিন্ন কলাম দেখানো:

```python
class ProductAdmin(admin.ModelAdmin):
    list_display = ('name', 'price', 'stock')
    
    def get_list_display(self, request):
        """query parameter অনুযায়ী ডাইনামিক ডিসপ্লে"""
        display = ['name', 'price', 'stock']
        
        # ?show=detailed দিলে অতিরিক্ত কলাম
        if request.GET.get('show') == 'detailed':
            display.extend(['category', 'created_at', 'is_active'])
        
        # ?show=compact দিলে কম কলাম
        elif request.GET.get('show') == 'compact':
            display = ['name', 'price']  # কম কলাম
        
        # ?format=export দিলে এক্সপোর্ট ফরম্যাট
        elif request.GET.get('format') == 'export':
            display = ['id', 'name', 'price', 'stock', 'category__name']
        
        return tuple(display)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৪.৩ মডেল-ভিত্তিক ডাইনামিক ডিসপ্লে

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অবজেক্টের অবস্থা অনুযায়ী ভিন্ন কলাম:

```python
class OrderAdmin(admin.ModelAdmin):
    list_display = ('order_id', 'customer', 'status', 'amount')
    
    def get_list_display(self, request):
        """অর্ডারের অবস্থা অনুযায়ী ডাইনামিক ডিসপ্লে"""
        # Base display
        display = ['order_id', 'customer', 'status', 'amount']
        
        # QuerySet থেকে সব অর্ডারের স্ট্যাটাস চেক
        qs = self.get_queryset(request)
        has_pending = qs.filter(status='pending').exists()
        has_shipped = qs.filter(status='shipped').exists()
        
        # পেন্ডিং অর্ডার থাকলে priority দেখাবে
        if has_pending:
            display.insert(2, 'priority')
        
        # শিপড অর্ডার থাকলে tracking দেখাবে
        if has_shipped:
            display.append('tracking_number')
        
        return tuple(display)
```

---

১১৩.৫ list_display পারফরম্যান্স অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৫.১ select_related এবং prefetch_related ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ForeignKey এবং ManyToManyField-এর জন্য properly optimize করা:

```python
class BlogAdmin(admin.ModelAdmin):
    list_display = (
        'title',
        'author__username',      # ForeignKey
        'author__profile__bio',  # নেস্টেড ForeignKey
        'categories__name',      # ManyToManyField
        'tags__name',            # ManyToManyField
        'comment_count',         # Reverse ForeignKey (Count)
    )
    
    def get_queryset(self, request):
        """অপটিমাইজড কোয়েরিসেট"""
        qs = super().get_queryset(request)
        return qs.select_related(
            'author',
            'author__profile',
        ).prefetch_related(
            'categories',
            'tags',
        ).annotate(
            comment_count=Count('comments')
        )
    
    # এখন comment_count ব্যবহার করা যাবে মেথডে
    def comment_count(self, obj):
        return obj.comment_count
    comment_count.short_description = 'Comments'
    comment_count.admin_order_field = 'comment_count'
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৫.২ only() এবং defer() ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

শুধু প্রয়োজনীয় ফিল্ড লোড করা:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'views', 'created_at')
    
    def get_queryset(self, request):
        """শুধু প্রয়োজনীয় ফিল্ড লোড"""
        qs = super().get_queryset(request)
        # শুধু list_display-এ ব্যবহৃত ফিল্ড লোড
        return qs.only('id', 'title', 'author_id', 'views', 'created_at')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৫.৩ ডেটাবেস ইনডেক্স ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

সর্টিং এবং ফিল্টারিং ফিল্ডে ডেটাবেস ইনডেক্স তৈরি করা:

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200, db_index=True)
    author = models.ForeignKey(User, on_delete=models.CASCADE, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    views = models.PositiveIntegerField(default=0, db_index=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, db_index=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['created_at', 'status']),
            models.Index(fields=['author', 'created_at']),
        ]
```

---

১১৩.৬ list_display-এর সীমাবদ্ধতা এবং সমাধান

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৬.১ সীমাবদ্ধতা ১: মেথডে আর্গুমেন্ট পাঠানো যায় না

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

list_display-এর মেথডগুলো শুধু self (ModelAdmin) এবং obj (মডেল অবজেক্ট) পায়। অতিরিক্ত আর্গুমেন্ট পাঠানো যায় না।

সমাধান: মেথডের ভিতরে প্রয়োজনীয় ডেটা অ্যাক্সেস করুন:

```python
class PostAdmin(admin.ModelAdmin):
    def get_list_display(self, request):
        self.request = request  # request সংরক্ষণ
        return self.list_display
    
    def conditional_display(self, obj):
        # request ব্যবহার
        if self.request.user.is_superuser:
            return obj.author.email
        return obj.author.username
    conditional_display.short_description = 'Author Info'
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৬.২ সীমাবদ্ধতা ২: সর্টিং সাপোর্ট না

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

কাস্টম মেথড ডিফল্টভাবে সর্টেবল নয়।

সমাধান: admin_order_field ব্যবহার করুন:

```python
class PostAdmin(admin.ModelAdmin):
    def full_name(self, obj):
        return f"{obj.author.first_name} {obj.author.last_name}"
    full_name.short_description = 'Full Name'
    full_name.admin_order_field = 'author__last_name'  # সর্টিংয়ের জন্য
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৬.৩ সীমাবদ্ধতা ৩: ManyToManyField-এর ডেটা দেখানো

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ManyToManyField সরাসরি list_display-এ ব্যবহার করা যায় না।

সমাধান: মেথড ব্যবহার করুন:

```python
class PostAdmin(admin.ModelAdmin):
    def categories_list(self, obj):
        return ', '.join([c.name for c in obj.categories.all()])
    categories_list.short_description = 'Categories'
    
    def tags_list(self, obj):
        return ', '.join([t.name for t in obj.tags.all()])
    tags_list.short_description = 'Tags'
    
    list_display = ('title', 'categories_list', 'tags_list')
```

পারফরম্যান্স ফিক্স: prefetch_related ব্যবহার:

```python
def get_queryset(self, request):
    return super().get_queryset(request).prefetch_related('categories', 'tags')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৬.৪ সীমাবদ্ধতা ৪: HTML escaping

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ডিফল্টভাবে HTML ট্যাগ escaping হয় (নিরাপত্তার জন্য)।

সমাধান: format_html() বা mark_safe() ব্যবহার করুন:

```python
from django.utils.html import format_html, mark_safe
from django.utils.safestring import SafeString

class ProductAdmin(admin.ModelAdmin):
    def colored_price(self, obj):
        # format_html ব্যবহার (সেফ)
        return format_html(
            '<span style="color: {}; font-weight: bold;">${}</span>',
            'green' if obj.price < 100 else 'red',
            obj.price
        )
    colored_price.allow_tags = True
    
    def safe_html(self, obj):
        # mark_safe ব্যবহার (সাবধান!)
        return mark_safe(f'<strong>{obj.title}</strong>')
```

⚠️ নিরাপত্তা সতর্কতা: mark_safe() ব্যবহার করার সময় user input-এ XSS vulnerability হতে পারে। সবসময় format_html() ব্যবহার করাই ভালো কারণ এটি auto-escape করে।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৩.৬.৫ সীমাবদ্ধতা ৫: লম্বা কোয়েরি টাইম

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

জটিল list_display অনেক কোয়েরি করতে পারে।

সমাধান: 
১. list_select_related ব্যবহার
২. get_queryset()-এ prefetch_related ব্যবহার
৩. only() ব্যবহার করে কম ফিল্ড লোড
৪. ডেটাবেস ইনডেক্স তৈরি

```python
class OrderAdmin(admin.ModelAdmin):
    list_display = ('customer', 'total_amount', 'items_count', 'status')
    list_select_related = ('customer', 'customer__profile')
    
    def get_queryset(self, request):
        return super().get_queryset(request).only(
            'id', 'customer_id', 'total_amount', 'status'
        ).prefetch_related('items')
```

---

১১৩.৭ অনুশীলন (Exercises)

Exercise 1:
একটি Student মডেল তৈরি করুন যার fields: name, email, age, grade, is_active, enrolled_date। list_display-এ নাম, ইমেইল, গ্রেড, এবং একটি কাস্টম মেথড age_group যোগ করুন যা বয়স অনুযায়ী "Child" (0-12), "Teen" (13-19), "Adult" (20+) দেখায়।

Exercise 2:
Product মডেলের জন্য list_display-এ একটি discount_badge যোগ করুন যা ৫০% এর বেশি ডিসকাউন্ট থাকলে "🔥 Big Sale" ব্যাজ দেখায়।

Exercise 3:
Post মডেলের জন্য get_list_display() ওভাররাইড করুন যাতে সুপার ইউজার সব কলাম দেখে, কিন্তু সাধারণ ইউজার শুধু title, author, created_at দেখে।

Exercise 4:
Order মডেলের জন্য list_display-এ একটি delivery_progress মেথড যোগ করুন যা প্রগ্রেস বার দেখায় (pending: 25%, processing: 50%, shipped: 75%, delivered: 100%)।

Exercise 5:
Course মডেলের জন্য get_queryset()-এ annotate ব্যবহার করে student_count এবং average_rating যোগ করুন এবং list_display-এ দেখান।

---

১১৩.৮ সারাংশ (Summary)

📝 অধ্যায় ১১৩-এর সারাংশ:

1. list_display হলো ModelAdmin-এর সবচেয়ে গুরুত্বপূর্ণ অ্যাট্রিবিউট
2. মডেল ফিল্ড সরাসরি ব্যবহার করা যায় — 'title', 'author', 'price'
3. মডেল মেথড ব্যবহার করা যায় — জটিল লজিক প্রয়োগের জন্য
4. ModelAdmin মেথড ব্যবহার করা যায় — request অ্যাক্সেস সহ
5. Callable ফাংশন ব্যবহার করা যায় — রি-ইউজেবল কোডের জন্য
6. short_description — কলাম হেডার কাস্টমাইজ করে
7. admin_order_field — সর্টিং ফিল্ড নির্ধারণ করে
8. boolean — True হলে চেকমার্ক/ক্রস দেখায়
9. allow_tags — HTML ট্যাগ রেন্ডার করতে দেয়
10. format_html() — সুরক্ষিতভাবে HTML তৈরি করে
11. __ (ডাবল আন্ডারস্কোর) — সম্পর্কিত ফিল্ড অ্যাক্সেস করতে
12. get_list_display() — ডাইনামিক কলাম নির্ধারণ করে
13. select_related এবং prefetch_related — পারফরম্যান্স অপটিমাইজ করে
14. annotate() — এগ্রিগেট ডেটা যোগ করে (Count, Sum, Avg)
15. কন্ডিশনাল ডিসপ্লে — শর্ত অনুযায়ী ভিন্ন ডেটা দেখায়
16. HTML/CSS ফরম্যাটিং — রঙ, ব্যাজ, বার, ইমেজ দেখানো যায়

---

১১৩.৯ সাধারণ ভুল (Common Mistakes)

⚠️ 1. list_display-এ ManyToManyField সরাসরি ব্যবহার:

```python
# ভুল — ManyToManyField সরাসরি ব্যবহার করা যায় না
list_display = ('title', 'categories')  # ❌

# সঠিক — মেথড ব্যবহার করুন
def categories_display(self, obj):
    return ', '.join([c.name for c in obj.categories.all()])
list_display = ('title', 'categories_display')  # ✅
```

⚠️ 2. allow_tags না দেওয়া:

```python
# ভুল — HTML ট্যাগ কাজ করবে না
def colored(self, obj):
    return f'<span style="color: red;">{obj.name}</span>'  # ❌

# সঠিক
def colored(self, obj):
    return format_html('<span style="color: red;">{}</span>', obj.name)  # ✅
colored.allow_tags = True
```

⚠️ 3. admin_order_field ভুলে যাওয়া:

```python
# ভুল — সর্টিং কাজ করবে না
def full_name(self, obj):
    return f"{obj.first_name} {obj.last_name}"  # ❌

# সঠিক
def full_name(self, obj):
    return f"{obj.first_name} {obj.last_name}"
full_name.admin_order_field = 'last_name'  # ✅
```

⚠️ 4. list_select_related না ব্যবহার:

```python
# ভুল — N+1 কোয়েরি সমস্যা
list_display = ('title', 'author__username', 'category__name')  # ❌

# সঠিক
list_display = ('title', 'author__username', 'category__name')
list_select_related = ('author', 'category')  # ✅
```

⚠️ 5. মেথডে expensive operation করা:

```python
# ভুল — প্রতি সারির জন্য expensive operation
def expensive(self, obj):
    return obj.complex_calculation()  # ❌

# সঠিক — get_queryset()-এ annotate ব্যবহার
def get_queryset(self, request):
    return super().get_queryset(request).annotate(
        calculated=...  # ✅
    )
```

---

১১৩.১০ পেশাদার টিপস (Professional Tips)

💡 1. list_display-এ django-admin-tools ব্যবহার করুন:

```python
def status_badge(self, obj):
    """বুটস্ট্র্যাপ-স্টাইল ব্যাজ"""
    return format_html(
        '<span class="badge badge-{}">{}</span>',
        'success' if obj.is_active else 'danger',
        'Active' if obj.is_active else 'Inactive'
    )
```

💡 2. টুলটিপ যোগ করুন:

```python
def long_content(self, obj):
    return format_html(
        '<span title="{}">{}</span>',
        obj.content[:200],
        obj.content[:50] + '...' if len(obj.content) > 50 else obj.content
    )
```

💡 3. লিংক তৈরি করুন:

```python
def edit_link(self, obj):
    return format_html(
        '<a href="{}" target="_blank">✏️ {}</a>',
        reverse('admin:app_model_change', args=[obj.id]),
        obj.title
    )
```

💡 4. ডেটা ফরম্যাটিং:

```python
def formatted_date(self, obj):
    from django.utils import timezone
    return obj.created_at.strftime('%b %d, %Y at %I:%M %p')
```

💡 5. list_display-এ ডিফল্ট মান:

```python
def safe_display(self, obj):
    return obj.some_field or '—'
safe_display.empty_value_display = 'Not provided'
```

💡 6. ডাইনামিক কলাম হেডার:

```python
def dynamic_header(self, obj):
    # কলাম হেডার কাস্টমাইজ
    pass
dynamic_header.short_description = lambda: f"Custom {timezone.now().year}"
```

💡 7. বাল্ক অপারেশন:

```python
def bulk_update_views(self, request, queryset):
    # list_display-এর সাথে bulk_update
    queryset.update(views=F('views') + 1)
```

---

১১৩.১১ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ list_display ব্যবহার:

```python
# Skillion/courses/admin.py
from django.contrib import admin
from django.db.models import Count, Avg, Sum, Q
from django.utils.html import format_html
from django.urls import reverse
from .models import Course, Enrollment, Review

class CourseAdmin(admin.ModelAdmin):
    # পূর্ণাঙ্গ list_display
    list_display = (
        # মৌলিক তথ্য
        'thumbnail_preview',
        'title_link',
        'teacher_info',
        
        # পরিসংখ্যান
        'student_count_display',
        'active_students_display',
        'completion_rate_display',
        'average_rating_display',
        'review_count_display',
        
        # আর্থিক তথ্য
        'price_display',
        'revenue_display',
        
        # স্ট্যাটাস
        'status_badge',
        'featured_badge',
        
        # সময়
        'days_since_created',
        
        # অ্যাকশন
        'admin_actions',
    )
    
    list_display_links = ('title_link',)
    list_filter = ('is_active', 'is_featured', 'status', 'teacher')
    search_fields = ('title', 'description', 'teacher__user__username')
    list_editable = ('is_active',)
    list_select_related = ('teacher', 'teacher__user')
    list_per_page = 25
    date_hierarchy = 'created_at'
    ordering = ('-created_at',)
    
    def get_queryset(self, request):
        """অ্যানোটেটেড কোয়েরিসেট"""
        qs = super().get_queryset(request)
        return qs.select_related('teacher', 'teacher__user').annotate(
            student_count=Count('enrollments', distinct=True),
            active_students=Count('enrollments', filter=Q(enrollments__is_active=True), distinct=True),
            completed_students=Count('enrollments', filter=Q(enrollments__is_completed=True), distinct=True),
            average_rating=Avg('reviews__rating'),
            review_count=Count('reviews', distinct=True),
            revenue=Sum('payments__amount', filter=Q(payments__status='completed')),
        )
    
    # ==================== কাস্টম কলাম ====================
    
    def thumbnail_preview(self, obj):
        """থাম্বনেইল প্রিভিউ"""
        if obj.thumbnail:
            return format_html(
                '<img src="{}" width="50" height="50" style="border-radius: 8px; object-fit: cover;" />',
                obj.thumbnail.url
            )
        return format_html(
            '<span style="font-size: 30px;">📚</span>'
        )
    thumbnail_preview.short_description = ''
    thumbnail_preview.allow_tags = True
    
    def title_link(self, obj):
        """টাইটেল লিংক"""
        return format_html(
            '<a href="{}" style="font-weight: bold;">{}</a>',
            reverse('admin:courses_course_change', args=[obj.id]),
            obj.title[:30] + '...' if len(obj.title) > 30 else obj.title
        )
    title_link.short_description = 'Course'
    title_link.admin_order_field = 'title'
    title_link.allow_tags = True
    
    def teacher_info(self, obj):
        """শিক্ষক তথ্য"""
        if obj.teacher and obj.teacher.user:
            return format_html(
                '<span style="font-weight: bold;">{}</span><br/>'
                '<span style="font-size: 11px; color: #666;">{}</span>',
                obj.teacher.user.get_full_name() or obj.teacher.user.username,
                obj.teacher.department or '—'
            )
        return '—'
    teacher_info.short_description = 'Teacher'
    teacher_info.admin_order_field = 'teacher__user__username'
    teacher_info.allow_tags = True
    
    # ==================== পরিসংখ্যান ====================
    
    def student_count_display(self, obj):
        """শিক্ষার্থী সংখ্যা"""
        count = obj.student_count or 0
        return format_html(
            '<span style="font-weight: bold; font-size: 14px;">{}</span>',
            count
        )
    student_count_display.short_description = 'Students'
    student_count_display.admin_order_field = 'student_count'
    student_count_display.allow_tags = True
    
    def active_students_display(self, obj):
        """সক্রিয় শিক্ষার্থী"""
        count = obj.active_students or 0
        color = '#4caf50' if count > 10 else '#ff9800'
        return format_html(
            '<span style="color: {};">{}</span>',
            color,
            count
        )
    active_students_display.short_description = 'Active'
    active_students_display.admin_order_field = 'active_students'
    active_students_display.allow_tags = True
    
    def completion_rate_display(self, obj):
        """কমপ্লিশন রেট ব্যাজ"""
        if obj.student_count and obj.student_count > 0:
            rate = (obj.completed_students / obj.student_count) * 100
            color = '#4caf50' if rate > 70 else '#ff9800' if rate > 40 else '#f44336'
            return format_html(
                '<span style="background: {}; color: white; padding: 2px 10px; border-radius: 12px; font-size: 12px; font-weight: bold;">{:.0f}%</span>',
                color,
                rate
            )
        return '—'
    completion_rate_display.short_description = 'Completion'
    completion_rate_display.admin_order_field = 'completed_students'
    completion_rate_display.allow_tags = True
    
    def average_rating_display(self, obj):
        """গড় রেটিং স্টার"""
        if obj.average_rating:
            rating = obj.average_rating
            full_stars = int(rating)
            empty_stars = 5 - full_stars
            stars = '⭐' * full_stars + '☆' * empty_stars
            return format_html(
                '<span style="font-size: 14px;">{} <span style="font-size: 11px; color: #666;">({:.1f})</span></span>',
                stars,
                rating
            )
        return '—'
    average_rating_display.short_description = 'Rating'
    average_rating_display.admin_order_field = 'average_rating'
    average_rating_display.allow_tags = True
    
    def review_count_display(self, obj):
        """রিভিউ সংখ্যা"""
        count = obj.review_count or 0
        if count > 0:
            return format_html(
                '<span style="color: #2196f3;">{} 💬</span>',
                count
            )
        return '—'
    review_count_display.short_description = 'Reviews'
    review_count_display.admin_order_field = 'review_count'
    review_count_display.allow_tags = True
    
    # ==================== আর্থিক ====================
    
    def price_display(self, obj):
        """মূল্য প্রদর্শন"""
        if obj.is_free:
            return format_html(
                '<span style="color: #4caf50; font-weight: bold;">FREE</span>'
            )
        if obj.discount_price:
            return format_html(
                '<span style="color: #f44336; text-decoration: line-through; font-size: 12px;">${}</span> '
                '<span style="color: #4caf50; font-weight: bold;">${}</span>',
                obj.price,
                obj.discount_price
            )
        return format_html(
            '<span style="font-weight: bold;">${}</span>',
            obj.price
        )
    price_display.short_description = 'Price'
    price_display.admin_order_field = 'price'
    price_display.allow_tags = True
    
    def revenue_display(self, obj):
        """总收入"""
        if obj.revenue:
            return format_html(
                '<span style="color: #2e7d32; font-weight: bold;">${:.2f}</span>',
                obj.revenue
            )
        return '$0.00'
    revenue_display.short_description = 'Revenue'
    revenue_display.admin_order_field = 'revenue'
    revenue_display.allow_tags = True
    
    # ==================== স্ট্যাটাস ====================
    
    def status_badge(self, obj):
        """স্ট্যাটাস ব্যাজ"""
        statuses = {
            'draft': ('📝 Draft', '#9e9e9e'),
            'published': ('📢 Published', '#4caf50'),
            'archived': ('📦 Archived', '#ff9800'),
        }
        status, color = statuses.get(obj.status, ('Unknown', '#000000'))
        return format_html(
            '<span style="background: {}; color: white; padding: 2px 12px; border-radius: 15px; font-size: 11px;">{}</span>',
            color,
            status
        )
    status_badge.short_description = 'Status'
    status_badge.admin_order_field = 'status'
    status_badge.allow_tags = True
    
    def featured_badge(self, obj):
        """ফিচার্ড ব্যাজ"""
        if obj.is_featured:
            return format_html(
                '<span style="color: #f44336;">⭐ Featured</span>'
            )
        return '—'
    featured_badge.short_description = 'Featured'
    featured_badge.admin_order_field = 'is_featured'
    featured_badge.allow_tags = True
    
    def days_since_created(self, obj):
        """কত দিন আগে তৈরি"""
        from django.utils import timezone
        days = (timezone.now() - obj.created_at).days
        if days < 1:
            return '🆕 Today'
        elif days < 7:
            return f'📅 {days}d ago'
        elif days < 30:
            return f'📅 {days}d ago'
        else:
            return f'📅 {days}d ago'
    days_since_created.short_description = 'Age'
    days_since_created.admin_order_field = 'created_at'
    days_since_created.allow_tags = True
    
    # ==================== অ্যাকশন ====================
    
    def admin_actions(self, obj):
        """অ্যাডমিন অ্যাকশন বাটন"""
        edit_url = reverse('admin:courses_course_change', args=[obj.id])
        delete_url = reverse('admin:courses_course_delete', args=[obj.id])
        return format_html(
            '<div style="display: flex; gap: 5px;">'
            '<a href="{}" style="background: #79aec8; color: white; padding: 2px 10px; border-radius: 3px; text-decoration: none; font-size: 11px;">✏️</a>'
            '<a href="{}" style="background: #ba2121; color: white; padding: 2px 10px; border-radius: 3px; text-decoration: none; font-size: 11px;">🗑️</a>'
            '</div>',
            edit_url,
            delete_url
        )
    admin_actions.short_description = 'Actions'
    admin_actions.allow_tags = True
    
    # ==================== ডাইনামিক মেথড ====================
    
    def get_list_display(self, request):
        """ইউজার-ভিত্তিক ডাইনামিক ডিসপ্লে"""
        display = [
            'thumbnail_preview',
            'title_link',
            'teacher_info',
            'student_count_display',
            'price_display',
            'status_badge',
            'admin_actions',
        ]
        
        # সুপার ইউজারের জন্য অতিরিক্ত কলাম
        if request.user.is_superuser:
            display.extend([
                'active_students_display',
                'completion_rate_display',
                'average_rating_display',
                'review_count_display',
                'revenue_display',
                'featured_badge',
                'days_since_created',
            ])
        
        # টিচারদের জন্য মাঝারি কলাম
        elif request.user.groups.filter(name='Teacher').exists():
            display.extend([
                'active_students_display',
                'completion_rate_display',
                'average_rating_display',
            ])
        
        return tuple(display)
```

---

১১৩.১২ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: list_display-এ মডেল মেথড এবং ModelAdmin মেথড ব্যবহারের মধ্যে পার্থক্য কী?
উত্তর: মডেল মেথড মডেল ক্লাসে ডিফাইন করা হয় এবং যেকোনো জায়গায় ব্যবহার করা যায় (মডেল ইনস্ট্যান্সের মাধ্যমে)। ModelAdmin মেথড শুধু অ্যাডমিনে ব্যবহার করা যায় এবং request অ্যাক্সেস করতে পারে। ModelAdmin মেথডে আপনি ইউজারের পারমিশন, সেশন, বা অন্যান্য রিকোয়েস্ট-ভিত্তিক ডেটা ব্যবহার করতে পারেন।

🎯 2. প্রশ্ন: admin_order_field কী এবং কেন ব্যবহার করবেন?
উত্তর: admin_order_field একটি কাস্টম মেথডের জন্য সর্টিং ফিল্ড নির্ধারণ করে। যখন আপনি list_display-এ একটি কাস্টম মেথড ব্যবহার করেন, ডিফল্টভাবে সেটি সর্টেবল হয় না। admin_order_field দিয়ে আপনি বলে দেন যে এই কলামে সর্ট করতে কোন মডেল ফিল্ড ব্যবহার করবে। যেমন: full_name.admin_order_field = 'last_name' — তাহলে full_name কলামে ক্লিক করলে last_name অনুযায়ী সর্ট হবে।

🎯 3. প্রশ্ন: select_related এবং prefetch_related-এর মধ্যে পার্থক্য কী?
উত্তর: select_related ForeignKey এবং OneToOneField-এর জন্য JOIN ব্যবহার করে, যা একক SQL কোয়েরিতে ডেটা আনে। prefetch_related ManyToManyField এবং reverse ForeignKey-এর জন্য আলাদা কোয়েরি চালায় এবং Python-এ ডেটা জয়েন করে। list_display-এ ForeignKey-এর জন্য list_select_related ব্যবহার করা ভালো, আর ManyToMany-এর জন্য get_queryset()-এ prefetch_related ব্যবহার করতে হয়।

🎯 4. প্রশ্ন: format_html() এবং mark_safe()-এর মধ্যে পার্থক্য কী?
উত্তর: format_html() নিরাপদভাবে HTML তৈরি করে — এটি আর্গুমেন্টগুলোকে auto-escape করে এবং টেমপ্লেটে |safe ব্যবহারের মতো কাজ করে। mark_safe() সরাসরি স্ট্রিংকে নিরাপদ হিসেবে চিহ্নিত করে — এটি ব্যবহার করলে XSS vulnerability হতে পারে যদি user input থাকে। সবসময় format_html() ব্যবহার করাই ভালো।

🎯 5. প্রশ্ন: ManyToManyField কীভাবে list_display-এ দেখাবেন?
উত্তর: ManyToManyField সরাসরি list_display-এ ব্যবহার করা যায় না। আপনাকে একটি কাস্টম মেথড তৈরি করতে হবে যা সম্পর্কিত অবজেক্টগুলোর নাম জয়েন করে স্ট্রিং রিটার্ন করে। যেমন: def categories_list(self, obj): return ', '.join([c.name for c in obj.categories.all()])। পারফরম্যান্সের জন্য get_queryset()-এ prefetch_related ব্যবহার করতে হবে।

🎯 6. প্রশ্ন: get_list_display() কেন ব্যবহার করবেন?
উত্তর: get_list_display() ওভাররাইড করে আপনি ডাইনামিকভাবে list_display নির্ধারণ করতে পারেন। যেমন: ইউজারের রোল অনুযায়ী ভিন্ন কলাম দেখানো, query parameter অনুযায়ী ডেটা ফরম্যাট করা, বা পারফরম্যান্সের জন্য কম কলাম দেখানো। এটি অ্যাডমিন ইন্টারফেসকে আরও ফ্লেক্সিবল করে।

🎯 7. প্রশ্ন: list_display-এ boolean ফিল্ড কীভাবে কাস্টমাইজ করবেন?
উত্তর: boolean ফিল্ড ডিফল্টভাবে আইকন (✅/❌ বা ✓/✗) দেখায়। আপনি কাস্টম মেথড তৈরি করে কাস্টমাইজ করতে পারেন। যেমন: def active_status(self, obj): return '🟢 Active' if obj.is_active else '🔴 Inactive'। মেথডের boolean অ্যাট্রিবিউট True দিলে চেকমার্ক/ক্রস দেখাবে, অথবা আপনি নিজের মতো HTML রিটার্ন করতে পারেন।

🎯 8. প্রশ্ন: list_display পারফরম্যান্স কীভাবে উন্নত করবেন?
উত্তর:

· list_select_related ব্যবহার করুন ForeignKey-এর জন্য
· get_queryset()-এ prefetch_related ব্যবহার করুন ManyToMany-এর জন্য
· only() ব্যবহার করে শুধু প্রয়োজনীয় ফিল্ড লোড করুন
· ডেটাবেসে ইনডেক্স তৈরি করুন (db_index=True)
· expensive operation get_queryset()-এ annotate করে করুন
· list_per_page কমিয়ে দিন (যেমন: 25)
· show_full_result_count False দিয়ে বড় ডেটাবেসে পারফরম্যান্স উন্নত করুন

🎯 9. প্রশ্ন: Skillion প্রজেক্টে list_display-এ কী কী কলাম দেখাবেন?
উত্তর: Skillion-এ Course মডেলের জন্য list_display-এ দেখাব: থাম্বনেইল, টাইটেল (লিংক সহ), শিক্ষক, শিক্ষার্থী সংখ্যা, সক্রিয় শিক্ষার্থী, কমপ্লিশন রেট, গড় রেটিং, মূল্য,总收入, স্ট্যাটাস, ফিচার্ড স্ট্যাটাস, তৈরি তারিখ। ইউজারের রোল অনুযায়ী ডাইনামিকভাবে কলাম কমিয়ে বা বাড়িয়ে দেব।

🎯 10. প্রশ্ন: list_display-এ কাস্টম HTML ব্যবহার করার সময় নিরাপত্তা কীভাবে নিশ্চিত করবেন?
উত্তর:

· সবসময় format_html() ব্যবহার করুন, কখনই সরাসরি স্ট্রিং কনক্যাটেনেশন করবেন না
· ইউজার ইনপুট কখনই সরাসরি HTML-এ ব্যবহার করবেন না
· mark_safe() ব্যবহার এড়িয়ে চলুন, বিশেষ করে ইউজার ইনপুটের সাথে
· অ্যাট্রিবিউট ভ্যালুতে " (উদ্ধৃতি) স্যানিটাইজ করুন
· CSS-এ user input ব্যবহার করবেন না (style injection হতে পারে)
· URL-এ javascript: প্রোটোকল ব্যবহার করা যাবে না

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৩ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১৩ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১৪-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই