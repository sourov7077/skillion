━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১২: অ্যাডমিন মডেল অপশনসমূহ (ModelAdmin Options)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django অ্যাডমিন প্যানেল অত্যন্ত কাস্টমাইজযোগ্য। পূর্ববর্তী অধ্যায়ে আমরা মডেল রেজিস্ট্রেশন শিখেছি। এই অধ্যায়ে আমরা ModelAdmin ক্লাসের সকল অপশন বিস্তারিতভাবে আলোচনা করব। ModelAdmin হলো সেই ক্লাস যা নির্ধারণ করে যে একটি মডেল অ্যাডমিন প্যানেলে কীভাবে প্রদর্শিত হবে, কীভাবে ডেটা পরিচালনা করা হবে এবং ব্যবহারকারী কী কী অপারেশন করতে পারবেন।

📌 এই অধ্যায়ে যা যা শিখবেন:
• ModelAdmin কী এবং এর উদ্দেশ্য
• ModelAdmin-এর সকল অ্যাট্রিবিউট ও মেথড
• list_display - লিস্ট ভিউ কাস্টমাইজেশন
• list_display_links - লিংক কনফিগারেশন
• list_filter - ফিল্টারিং অপশন
• list_select_related - কোয়েরি অপটিমাইজেশন
• list_per_page - পেজিনেশন
• list_max_show_all - সর্বোচ্চ আইটেম সংখ্যা
• list_editable - ইন-লাইন এডিটিং
• search_fields - সার্চ ফাংশনালিটি
• date_hierarchy - ডেট-ভিত্তিক নেভিগেশন
• ordering - ডিফল্ট সর্টিং
• sortable_by - সর্টিং কন্ট্রোল
• actions - কাস্টম অ্যাকশন
• actions_on_top/bottom - অ্যাকশন পজিশন
• actions_selection_counter - সিলেকশন কাউন্টার
• fields - ফর্ম ফিল্ড কন্ট্রোল
• exclude - ফিল্ড বাদ দেওয়া
• fieldsets - ফর্ম সেকশন
• readonly_fields - রিড-অনলি ফিল্ড
• filter_horizontal / filter_vertical - ManyToMany UI
• radio_fields - রেডিও বাটন ফিল্ড
• autocomplete_fields - অটোকমপ্লিট ফিল্ড
• prepopulated_fields - অটো-জেনারেটেড স্লাগ
• form - কাস্টম ফর্ম ব্যবহার
• formfield_overrides - ফর্মফিল্ড ওভাররাইড
• inlines - ইনলাইন মডেল
• save_as - সেভ অ্যাজ অপশন
• save_on_top - টপ সেভ বাটন
• view_on_site - সাইট ভিউ লিংক
• show_full_result_count - ফলাফল কাউন্ট
• get_queryset() - কোয়েরিসেট কাস্টমাইজেশন
• get_list_display() - ডাইনামিক লিস্ট ডিসপ্লে
• get_list_filter() - ডাইনামিক ফিল্টার
• get_search_fields() - ডাইনামিক সার্চ
• get_ordering() - ডাইনামিক অর্ডারিং
• get_readonly_fields() - ডাইনামিক রিড-অনলি
• get_fields() - ডাইনামিক ফিল্ড
• get_fieldsets() - ডাইনামিক ফিল্ডসেট
• get_exclude() - ডাইনামিক এক্সক্লুড
• get_form() - কাস্টম ফর্ম রিটার্ন
• get_actions() - ডাইনামিক অ্যাকশন
• get_list_editable() - ডাইনামিক এডিটেবল
• get_list_display_links() - ডাইনামিক লিংক
• get_inlines() - ডাইনামিক ইনলাইন
• get_urls() - কাস্টম ইউআরএল
• get_queryset() - ডেটা ফিল্টারিং
• has_add_permission() - অ্যাড পারমিশন
• has_change_permission() - চেঞ্জ পারমিশন
• has_delete_permission() - ডিলিট পারমিশন
• has_view_permission() - ভিউ পারমিশন
• get_model_perms() - মডেল পারমিশন
• save_model() - সেভ লজিক কাস্টমাইজেশন
• save_formset() - ফর্মসেট সেভ
• delete_model() - ডিলিট লজিক
• delete_queryset() - বাল্ক ডিলিট
• get_formsets_with_inlines() - ইনলাইন ফর্মসেট
• get_changeform_initial_data() - ইনিশিয়াল ডেটা
• get_list_display() - ডাইনামিক ডিসপ্লে
• get_list_select_related() - ডাইনামিক সিলেক্ট রিলেটেড
• get_search_results() - সার্চ ফলাফল কাস্টমাইজেশন
• get_paginator() - কাস্টম পেজিনেটর
• get_export_queryset() - এক্সপোর্ট কোয়েরিসেট
• get_actions() - অ্যাকশন লিস্ট
• get_action_choices() - অ্যাকশন চয়েস
• get_action() - অ্যাকশন রিটার্ন
• response_add() - অ্যাড রেসপন্স
• response_change() - চেঞ্জ রেসপন্স
• response_delete() - ডিলিট রেসপন্স
• response_action() - অ্যাকশন রেসপন্স
• get_success_url() - সাকসেস ইউআরএল
• render_change_form() - চেঞ্জ ফর্ম রেন্ডার
• render_delete_form() - ডিলিট ফর্ম রেন্ডার
• render_inner() - ইন্টারনাল রেন্ডার
• get_media() - মিডিয়া ফাইল
• media - মিডিয়া প্রপার্টি
• empty_value_display - খালি ভ্যালু ডিসপ্লে
• get_empty_value_display() - ডাইনামিক খালি ভ্যালু

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১২.১ ModelAdmin কী?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১.১ ModelAdmin-এর সংজ্ঞা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ModelAdmin হলো Django অ্যাডমিনের একটি কোর ক্লাস যা একটি নির্দিষ্ট মডেলের জন্য অ্যাডমিন ইন্টারফেসের সমস্ত আচরণ (behavior) এবং প্রদর্শন (display) নিয়ন্ত্রণ করে। যখন আপনি একটি মডেল অ্যাডমিনে রেজিস্টার করেন, আপনি একটি ModelAdmin সাবক্লাস তৈরি করে নির্ধারণ করেন যে সেই মডেলটি কীভাবে অ্যাডমিন প্যানেলে দেখাবে, ব্যবহারকারীরা কীভাবে ডেটা দেখতে, যোগ করতে, সম্পাদনা করতে এবং মুছতে পারবেন।

সহজ ভাষায়: ModelAdmin হলো একটি কনফিগারেশন ফাইল যা বলে — "এই মডেলের ডেটা অ্যাডমিন প্যানেলে এভাবে দেখাও, এভাবে ফিল্টার করো, এভাবে সার্চ করো, এবং এই ফিল্ডগুলো এডিট করা যাবে।"

Django Source Code থেকে:

```python
# django/contrib/admin/options.py

class ModelAdmin(BaseModelAdmin):
    """Encapsulate all admin options and functionality for a given model."""
    
    # ডিফল্ট অ্যাট্রিবিউট
    list_display = ('__str__',)
    list_display_links = ()
    list_filter = ()
    list_select_related = False
    list_per_page = 100
    list_max_show_all = 200
    list_editable = ()
    search_fields = ()
    date_hierarchy = None
    ordering = None
    sortable_by = None
    actions = []
    actions_on_top = True
    actions_on_bottom = False
    actions_selection_counter = True
    fields = None
    exclude = None
    fieldsets = None
    readonly_fields = ()
    filter_horizontal = ()
    filter_vertical = ()
    radio_fields = {}
    autocomplete_fields = ()
    prepopulated_fields = {}
    form = forms.ModelForm
    formfield_overrides = {}
    inlines = []
    save_as = False
    save_on_top = False
    view_on_site = True
    show_full_result_count = True
    # ... আরও অনেক অ্যাট্রিবিউট
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১.২ ModelAdmin-এর উদ্দেশ্য

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১. কাস্টমাইজেশন: প্রতিটি মডেলের জন্য আলাদা অ্যাডমিন আচরণ নির্ধারণ করা
২. ডেটা প্রদর্শন: কোন ফিল্ড কোথায় এবং কীভাবে দেখাবে তা নির্ধারণ করা
৩. অপারেশন নিয়ন্ত্রণ: ব্যবহারকারীরা কী কী অপারেশন করতে পারবেন তা নিয়ন্ত্রণ করা
৪. পারফরম্যান্স: ডেটা লোডিং অপটিমাইজ করা (select_related, prefetch_related)
৫. নিরাপত্তা: কোন ফিল্ড এডিট করা যাবে এবং কে পারবেন তা নিয়ন্ত্রণ করা

---

১১২.২ লিস্ট ভিউ অপশন (List View Options)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.১ list_display

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 list_display Attribute
─────────────────────────────

🎯 Purpose:
অ্যাডমিনের চেঞ্জলিস্ট (change list) পৃষ্ঠায় কোন ফিল্ডগুলো কলাম হিসেবে প্রদর্শিত হবে তা নির্ধারণ করে। ডিফল্টভাবে শুধুমাত্র __str__() মেথডের রিটার্ন ভ্যালু দেখায়।

📝 Syntax:

```python
list_display = ('field1', 'field2', 'method_name', 'callable')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default ('__str__',)
Allowed Values মডেল ফিল্ডের নাম, মডেল মেথডের নাম, ModelAdmin মেথডের নাম, কাস্টম callable ফাংশন

Example 1: মডেল ফিল্ড ব্যবহার

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'published_date', 'is_published')
```

Example 2: মডেল মেথড ব্যবহার

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    def short_content(self):
        return self.content[:50] + '...'
    short_content.short_description = 'Content Preview'

# admin.py
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'short_content', 'published_date')
```

Example 3: ModelAdmin মেথড ব্যবহার

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'published_date', 'custom_column')
    
    def custom_column(self, obj):
        return f"{obj.title} ({obj.author})"
    custom_column.short_description = 'Title with Author'
    custom_column.admin_order_field = 'title'  # সর্টিংয়ের জন্য
```

Example 4: কাস্টম Callable ব্যবহার

```python
def full_name(obj):
    return f"{obj.first_name} {obj.last_name}"
full_name.short_description = 'Full Name'

class PersonAdmin(admin.ModelAdmin):
    list_display = ('username', full_name, 'email')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.২ list_display_links

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 list_display_links Attribute
────────────────────────────────────

🎯 Purpose:
list_display-এর কোন ফিল্ডগুলো চেঞ্জ ভিউ (edit page) এর লিংক হিসেবে কাজ করবে তা নির্ধারণ করে। ডিফল্টভাবে প্রথম ফিল্ডটি লিংক হয়।

📝 Syntax:

```python
list_display_links = ('field1', 'field2')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default None (প্রথম ফিল্ড লিংক হয়)
Special None দিলে কোনো লিংক থাকে না

Example:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'published_date')
    list_display_links = ('title',)  # শুধু title ক্লিক করলে এডিট পেজ খুলবে
```

লিংক না রাখতে চাইলে:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'published_date')
    list_display_links = None  # কোন লিংক থাকবে না
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.৩ list_filter

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 list_filter Attribute
─────────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠার ডান পাশে ফিল্টার অপশন তৈরি করে। ব্যবহারকারী এই ফিল্টার ব্যবহার করে নির্দিষ্ট শর্তে ডেটা ফিল্টার করতে পারেন।

📝 Syntax:

```python
list_filter = ('field1', 'field2', ('field3', CustomFilterClass))
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default () (খালি)
Allowed Fields BooleanField, DateField, DateTimeField, ForeignKey, ManyToManyField, ChoiceField

Example 1: সাধারণ ফিল্ড ফিল্টার

```python
class PostAdmin(admin.ModelAdmin):
    list_filter = ('is_published', 'author', 'published_date')
```

Example 2: কাস্টম ফিল্টার ক্লাস

```python
from django.contrib.admin import SimpleListFilter

class AuthorFilter(SimpleListFilter):
    title = 'Author Type'
    parameter_name = 'author_type'
    
    def lookups(self, request, model_admin):
        return (
            ('staff', 'Staff Authors'),
            ('non_staff', 'Non-Staff Authors'),
        )
    
    def queryset(self, request, queryset):
        if self.value() == 'staff':
            return queryset.filter(author__is_staff=True)
        if self.value() == 'non_staff':
            return queryset.filter(author__is_staff=False)
        return queryset

class PostAdmin(admin.ModelAdmin):
    list_filter = ('is_published', ('author', AuthorFilter), 'published_date')
```

Example 3: DateField এর জন্য বিশেষ ফিল্টার

```python
class PostAdmin(admin.ModelAdmin):
    list_filter = (
        'is_published',
        ('published_date', admin.DateFieldListFilter),  # Today, Past 7 days, This month, etc.
    )
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.৪ list_select_related

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 list_select_related Attribute
─────────────────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠায় ForeignKey সম্পর্কিত ডেটা লোড করার সময় select_related() ব্যবহার করবে কিনা তা নির্ধারণ করে। এটি ডেটাবেস কোয়েরি অপটিমাইজেশনের জন্য গুরুত্বপূর্ণ।

📝 Syntax:

```python
list_select_related = True  # বা False, অথবা ফিল্ডের টাপল/লিস্ট
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Boolean, Tuple, বা List
Default False
True সব ForeignKey সম্পর্ক লোড করবে
False কোনো সম্পর্ক লোড করবে না (অতিরিক্ত কোয়েরি হবে)
Tuple/List নির্দিষ্ট ফিল্ডগুলো লোড করবে

Example 1: সব সম্পর্ক লোড করা

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'category', 'published_date')
    list_select_related = True  # author এবং category দুইটাই লোড হবে
```

Example 2: নির্দিষ্ট সম্পর্ক লোড করা

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'category', 'published_date')
    list_select_related = ('author', 'category')  # শুধু এই দুইটি লোড হবে
```

Example 3: নেস্টেড সম্পর্ক লোড করা

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'category__name', 'published_date')
    list_select_related = ('author', 'category')  # category থেকে name লোড হবে
```

পারফরম্যান্স প্রভাব:

· select_related=True: ১টি কোয়েরি (JOIN সহ)
· select_related=False: N+1 কোয়েরি (প্রতিটি রেকর্ডের জন্য আলাদা কোয়েরি)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.৫ list_per_page

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 list_per_page Attribute
───────────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠায় প্রতি পৃষ্ঠায় কতটি আইটেম দেখাবে তা নির্ধারণ করে।

📝 Syntax:

```python
list_per_page = 50  # প্রতি পৃষ্ঠায় ৫০টি আইটেম
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Integer
Default 100
Minimum ১ (এক)

Example:

```python
class PostAdmin(admin.ModelAdmin):
    list_per_page = 25  # প্রতি পৃষ্ঠায় ২৫টি পোস্ট দেখাবে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.৬ list_max_show_all

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 list_max_show_all Attribute
───────────────────────────────────

🎯 Purpose:
"Show all" লিংক ক্লিক করলে সর্বোচ্চ কতটি আইটেম দেখাবে তা নির্ধারণ করে। যদি মোট আইটেম সংখ্যা এই মানের চেয়ে বেশি হয়, তবে "Show all" লিংক দেখাবে না।

📝 Syntax:

```python
list_max_show_all = 500  # সর্বোচ্চ ৫০০টি আইটেম "Show all" এ দেখাবে
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Integer
Default 200
Special যদি মোট আইটেম এই মানের চেয়ে বেশি হয়, "Show all" লিংক লুকিয়ে যায়

Example:

```python
class PostAdmin(admin.ModelAdmin):
    list_max_show_all = 300  # ৩০০টি পর্যন্ত "Show all" দেখাবে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.৭ list_editable

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 list_editable Attribute
───────────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠায় সরাসরি ফিল্ড এডিট করার অপশন দেয়। ব্যবহারকারী লিস্ট পেজ থেকেই ফিল্ডের মান পরিবর্তন করতে পারেন, পৃথকভাবে এডিট পেজে যেতে হয় না।

📝 Syntax:

```python
list_editable = ('field1', 'field2')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default () (খালি)
Restriction list_display-এ থাকা ফিল্ড হতে হবে
Restriction list_display_links-এ থাকা ফিল্ড হতে পারে না

Example:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'is_published', 'published_date')
    list_editable = ('is_published',)  # লিস্ট পেজ থেকে is_published এডিট করা যাবে
```

লাইভ ডেমো:

```
চেঞ্জলিস্ট পৃষ্ঠা:
┌─────────────────────────────────────────────────┐
│ ☐ Title          | Author   | ✓ Is Published   │
│─────────────────────────────────────────────────│
│ ☐ Django Intro   | John     | [x] ✓ Published  │ ← চেকবক্সে ক্লিক করে পরিবর্তন
│ ☐ Python Basics  | Jane     | [ ] ✗ Draft      │ ← চেকবক্সে ক্লিক করে পরিবর্তন
│ ☐ Web Security   | Bob      | [x] ✓ Published  │
└─────────────────────────────────────────────────┘
[Save] বাটন ক্লিক করলে সব পরিবর্তন সেভ হয়
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.৮ search_fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 search_fields Attribute
───────────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠায় সার্চ বক্স তৈরি করে। ব্যবহারকারী এই সার্চ বক্সে টাইপ করে নির্দিষ্ট ফিল্ডে ডেটা খুঁজতে পারেন।

📝 Syntax:

```python
search_fields = ('field1', 'field2', '^starts_with_field', '=exact_match_field')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default () (খালি)
Lookup Types ^ (starts with), = (exact match), @ (full-text search), $ (regex)
Default Lookup icontains (case-insensitive contains)

Example 1: সাধারণ সার্চ

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = ('title', 'content', 'author__username')
    # title__icontains, content__icontains, author__username__icontains
```

Example 2: Lookup প্রিফিক্স ব্যবহার

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = (
        '=title',           # exact match (সঠিক মিল)
        '^title',           # starts with (যা দিয়ে শুরু)
        'content',          # contains (যার মধ্যে আছে) — ডিফল্ট
        '@content',         # full-text search (PostgreSQL-এ)
        'author__=username', # exact match on related field
    )
```

Example 3: রিলেটেড ফিল্ডে সার্চ

```python
class PostAdmin(admin.ModelAdmin):
    search_fields = (
        'title',
        'content',
        'author__username',
        'author__email',
        'category__name',
    )
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.৯ date_hierarchy

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 date_hierarchy Attribute
────────────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠার শীর্ষে ডেট-ভিত্তিক নেভিগেশন তৈরি করে। ব্যবহারকারী বছর, মাস, দিন অনুযায়ী ডেটা ফিল্টার করতে পারেন।

📝 Syntax:

```python
date_hierarchy = 'field_name'
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type String (ফিল্ডের নাম)
Default None
Allowed Fields DateField বা DateTimeField

Example:

```python
class PostAdmin(admin.ModelAdmin):
    date_hierarchy = 'published_date'
```

ফলাফল:

```
📅 Published Date: [2024 ▼] [December ▼] [25 ▼]
```

· বছর নির্বাচন করলে মাস দেখায়
· মাস নির্বাচন করলে দিন দেখায়
· দিন নির্বাচন করলে সেই তারিখের পোস্ট দেখায়

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.১০ ordering

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 ordering Attribute
──────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠায় ডেটার ডিফল্ট সর্টিং অর্ডার নির্ধারণ করে।

📝 Syntax:

```python
ordering = ('field1', '-field2')  # '-' মানে ডিসেন্ডিং
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple), লিস্ট (list), বা String
Default মডেলের Meta.ordering বা None
Ascending সাধারণ ফিল্ডের নাম
Descending ফিল্ডের名前 '-' চিহ্ন দিয়ে

Example:

```python
class PostAdmin(admin.ModelAdmin):
    ordering = ('-published_date', 'title')
    # সর্বশেষ প্রকাশিত প্রথমে, তারপর টাইটেল অনুযায়ী (A-Z)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.২.১১ sortable_by

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 sortable_by Attribute
─────────────────────────────

🎯 Purpose:
কোন ফিল্ডগুলো দিয়ে সর্টিং করা যাবে তা নিয়ন্ত্রণ করে। যদি list_display-এ এমন ফিল্ড থাকে যা সর্টিং সাপোর্ট করে না, তাহলে সেগুলো সর্টেবল হবে না।

📝 Syntax:

```python
sortable_by = ('field1', 'field2')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple), লিস্ট (list)
Default list_display-এর সব ফিল্ড সর্টেবল
Special যদি খালি () দেন, তাহলে কোনো ফিল্ড সর্টেবল হবে না

Example:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'published_date')
    sortable_by = ('title', 'published_date')  # author দিয়ে সর্ট করা যাবে না
```

---

১১২.৩ অ্যাকশন অপশন (Actions Options)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৩.১ actions

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 actions Attribute
─────────────────────────

🎯 Purpose:
চেঞ্জলিস্ট পৃষ্ঠায় ড্রপডাউন মেনুতে কাস্টম অ্যাকশন যোগ করে। ব্যবহারকারী এক বা একাধিক রেকর্ড সিলেক্ট করে একটি অ্যাকশন প্রয়োগ করতে পারেন।

📝 Syntax:

```python
actions = [function1, function2, ...]
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type লিস্ট (list)
Default [] (খালি)
Built-in delete_selected (ডিফল্ট)

Example 1: কাস্টম অ্যাকশন তৈরি

```python
from django.contrib import admin

def make_published(modeladmin, request, queryset):
    queryset.update(is_published=True)
make_published.short_description = "Mark selected posts as published"

def make_draft(modeladmin, request, queryset):
    queryset.update(is_published=False)
make_draft.short_description = "Mark selected posts as draft"

class PostAdmin(admin.ModelAdmin):
    actions = [make_published, make_draft]
```

Example 2: অ্যাকশনে মধ্যবর্তী পেজ ব্যবহার

```python
def export_posts(modeladmin, request, queryset):
    # একটি মধ্যবর্তী পেজ দেখানোর জন্য
    from django.shortcuts import render
    return render(request, 'admin/export_posts.html', {'posts': queryset})
export_posts.short_description = "Export selected posts"

class PostAdmin(admin.ModelAdmin):
    actions = [export_posts]
```

Example 3: ডিফল্ট ডিলিট অ্যাকশন অপসারণ

```python
class PostAdmin(admin.ModelAdmin):
    actions = []  # কোনো অ্যাকশন থাকবে না
    # অথবা ডিলিট অ্যাকশন সরাতে:
    actions = []
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৩.২ actions_on_top এবং actions_on_bottom

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 actions_on_top এবং actions_on_bottom Attributes
────────────────────────────────────────────────────────────

🎯 Purpose:
অ্যাকশন ড্রপডাউন কোথায় দেখাবে তা নির্ধারণ করে — উপরে, নিচে, বা উভয় স্থানে।

📝 Syntax:

```python
actions_on_top = True     # উপরে দেখাবে
actions_on_bottom = False # নিচে দেখাবে না
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Boolean
Default (top) True
Default (bottom) False

Example:

```python
class PostAdmin(admin.ModelAdmin):
    actions_on_top = True   # উপরে দেখাবে
    actions_on_bottom = True # নিচেও দেখাবে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৩.৩ actions_selection_counter

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 actions_selection_counter Attribute
───────────────────────────────────────────

🎯 Purpose:
কতটি আইটেম সিলেক্ট করা হয়েছে তার কাউন্টার দেখাবে কিনা তা নির্ধারণ করে।

📝 Syntax:

```python
actions_selection_counter = True  # বা False
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Boolean
Default True

Example:

```python
class PostAdmin(admin.ModelAdmin):
    actions_selection_counter = True  # "0 of 50 selected" দেখাবে
```

---

১১২.৪ ফর্ম অপশন (Form Options)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.১ fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 fields Attribute
────────────────────────

🎯 Purpose:
অ্যাড/এডিট ফর্মে কোন ফিল্ডগুলো দেখাবে এবং কোন ক্রমে দেখাবে তা নির্ধারণ করে।

📝 Syntax:

```python
fields = ('field1', 'field2', 'field3')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default None (মডেলের সব ফিল্ড)
Order এই ক্রমেই ফর্মে দেখাবে

Example:

```python
class PostAdmin(admin.ModelAdmin):
    fields = ('title', 'content', 'author', 'published_date')
    # শুধু এই চারটি ফিল্ড দেখাবে, এই ক্রমে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.২ exclude

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 exclude Attribute
─────────────────────────

🎯 Purpose:
অ্যাড/এডিট ফর্ম থেকে কোন ফিল্ডগুলো বাদ দিতে হবে তা নির্ধারণ করে।

📝 Syntax:

```python
exclude = ('field1', 'field2')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default None
Usage fields-এর বিপরীত

Example:

```python
class PostAdmin(admin.ModelAdmin):
    exclude = ('slug', 'views')  # slug এবং views ফর্মে দেখাবে না
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.৩ fieldsets

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 fieldsets Attribute
───────────────────────────

🎯 Purpose:
অ্যাড/এডিট ফর্মটিকে সেকশনে ভাগ করে। প্রতিটি সেকশনের নিজস্ব শিরোনাম এবং ফিল্ড সেট থাকে।

📝 Syntax:

```python
fieldsets = (
    ('Section Title', {
        'fields': ('field1', 'field2'),
        'classes': ('collapse', 'wide'),
        'description': 'Optional description',
    }),
    ('Another Section', {
        'fields': ('field3', 'field4'),
    }),
)
```

📋 বিস্তারিত:

উপাদান বর্ণনা
Section Title সেকশনের শিরোনাম (String)
fields এই সেকশনে দেখাতে হবে এমন ফিল্ডসমূহ (টাপল/লিস্ট)
classes CSS ক্লাস (টাপল/লিস্ট) — 'collapse', 'wide', 'extrapretty'
description সেকশনের নিচে বর্ণনা (String)

Example 1: সাধারণ fieldsets

```python
class PostAdmin(admin.ModelAdmin):
    fieldsets = (
        ('Main Content', {
            'fields': ('title', 'content', 'author')
        }),
        ('Publishing', {
            'fields': ('is_published', 'published_date')
        }),
        ('SEO', {
            'fields': ('slug', 'meta_description'),
            'classes': ('collapse',)  # Collapsible সেকশন
        }),
    )
```

Example 2: fieldsets-এর সাথে fields ব্যবহার

```python
class PostAdmin(admin.ModelAdmin):
    fieldsets = (
        (None, {
            'fields': ('title', 'content')
        }),
        ('Advanced options', {
            'classes': ('collapse',),
            'fields': ('is_published', 'published_date', 'slug'),
        }),
    )
    # fields ব্যবহার করবেন না যখন fieldsets ব্যবহার করছেন
```

ফলাফল:

```
┌─────────────────────────────────────────────┐
│ Main Content                                │
│ ─────────────────────────────────────────── │
│ Title:   [_________________________]        │
│ Content: [_________________________]        │
│ Author:  [_________▼]                      │
│                                             │
│ Publishing                                  │
│ ─────────────────────────────────────────── │
│ Is Published: [✓]                          │
│ Published Date: [2024-12-25]              │
│                                             │
│ ▶ SEO (Collapsible)                         │
│ ─────────────────────────────────────────── │
│ (Click to expand)                          │
└─────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.৪ readonly_fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 readonly_fields Attribute
─────────────────────────────────

🎯 Purpose:
কোন ফিল্ডগুলো রিড-অনলি (শুধু দেখা যাবে, এডিট করা যাবে না) হবে তা নির্ধারণ করে।

📝 Syntax:

```python
readonly_fields = ('field1', 'field2')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default () (খালি)
Display রিড-অনলি ফিল্ডগুলো grayed-out বা প্লেইন টেক্সট হিসেবে দেখায়

Example:

```python
class PostAdmin(admin.ModelAdmin):
    readonly_fields = ('created_at', 'updated_at', 'views')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.৫ filter_horizontal এবং filter_vertical

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 filter_horizontal এবং filter_vertical Attributes
─────────────────────────────────────────────────────────────

🎯 Purpose:
ManyToManyField-এর জন্য উন্নত UI তৈরি করে। ব্যবহারকারী ডান পাশ থেকে আইটেম নির্বাচন করে বাম পাশে যোগ করতে পারেন বা বিপরীতভাবে সরাতে পারেন।

📝 Syntax:

```python
filter_horizontal = ('field1',)   # Horizontal বক্স
filter_vertical = ('field2',)     # Vertical বক্স
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default () (খালি)
filter_horizontal অনুভূমিক (পাশাপাশি) বক্স
filter_vertical উল্লম্ব (উপর-নিচে) বক্স

Example:

```python
class BookAdmin(admin.ModelAdmin):
    filter_horizontal = ('authors',)  # ManyToMany with Author
    
class PostAdmin(admin.ModelAdmin):
    filter_vertical = ('categories',)  # ManyToMany with Category
```

ফলাফল (filter_horizontal):

```
┌─────────────────────────────────────────────────┐
│ Authors                                         │
│ Available            Chosen                     │
│ ┌───────────┐      ┌───────────┐              │
│ │ John Doe  │  →→  │ Jane Smith│              │
│ │ Bob Brown │  ←←  │ Alice Lee │              │
│ │ Eve White │      │           │              │
│ └───────────┘      └───────────┘              │
└─────────────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.৬ radio_fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 radio_fields Attribute
──────────────────────────────

🎯 Purpose:
ForeignKey বা ChoiceField-কে ড্রপডাউনের পরিবর্তে রেডিও বাটন হিসেবে দেখায়।

📝 Syntax:

```python
radio_fields = {'field_name': admin.HORIZONTAL}
# বা admin.VERTICAL
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type ডিকশনারি (Dictionary)
Default {} (খালি)
HORIZONTAL অনুভূমিক রেডিও বাটন
VERTICAL উল্লম্ব রেডিও বাটন

Example:

```python
class PostAdmin(admin.ModelAdmin):
    radio_fields = {
        'status': admin.HORIZONTAL,   # অনুভূমিক রেডিও
        'category': admin.VERTICAL,   # উল্লম্ব রেডিও
    }
```

ফলাফল (HORIZONTAL):

```
Status: (•) Draft  ( ) Published  ( ) Archived
```

ফলাফল (VERTICAL):

```
Category:
(•) Technology
( ) Health
( ) Education
( ) Entertainment
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.৭ autocomplete_fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 autocomplete_fields Attribute
─────────────────────────────────────

🎯 Purpose:
ForeignKey এবং ManyToManyField-এর জন্য অটোকমপ্লিট সার্চ ইনপুট তৈরি করে। বিশেষ করে যখন সম্পর্কিত মডেলে অনেক রেকর্ড থাকে তখন এটি কার্যকর।

📝 Syntax:

```python
autocomplete_fields = ('field1', 'field2')
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type টাপল (tuple) বা লিস্ট (list)
Default () (খালি)
Requirement সম্পর্কিত মডেলের ModelAdmin-এ search_fields সেট করা আবশ্যক

Example:

```python
# author/admin.py
class AuthorAdmin(admin.ModelAdmin):
    search_fields = ('name', 'email')

# post/admin.py
class PostAdmin(admin.ModelAdmin):
    autocomplete_fields = ('author', 'categories')
```

ফলাফল:

```
Author: [John D... ▼]  ← টাইপ করলেই সাজেশন আসবে
        ┌─────────────────────────┐
        │ John Doe (john@mail.com)│
        │ Jane Smith (jane@mail) │
        │ Bob Brown               │
        └─────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.৮ prepopulated_fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 prepopulated_fields Attribute
─────────────────────────────────────

🎯 Purpose:
একটি ফিল্ড স্বয়ংক্রিয়ভাবে অন্য ফিল্ডের উপর ভিত্তি করে পপুলেট (populate) করে। সাধারণত স্লাগ (slug) জেনারেশনের জন্য ব্যবহার করা হয়।

📝 Syntax:

```python
prepopulated_fields = {'slug_field': ('title_field', 'other_field')}
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type ডিকশনারি (Dictionary)
Default {} (খালি)
Key যে ফিল্ডটি পপুলেট করতে চান (সাধারণত SlugField)
Value যে ফিল্ডগুলোর উপর ভিত্তি করে পপুলেট হবে (টাপল)

Example:

```python
class PostAdmin(admin.ModelAdmin):
    prepopulated_fields = {'slug': ('title',)}
    # title টাইপ করার সাথে সাথে slug স্বয়ংক্রিয়ভাবে তৈরি হবে
```

ফলাফল:

```
Title: [Django Web Framework     ]
Slug:  [django-web-framework     ] ← অটো-জেনারেটেড
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.৯ form

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 form Attribute
─────────────────────

🎯 Purpose:
এই মডেলের জন্য কাস্টম ফর্ম ক্লাস ব্যবহার করতে। ডিফল্ট ModelForm-এর পরিবর্তে আপনার নিজের ফর্ম ব্যবহার করতে পারবেন।

📝 Syntax:

```python
form = CustomModelForm
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type ModelForm সাবক্লাস
Default models.ModelForm

Example:

```python
from django import forms
from .models import Post

class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = '__all__'
    
    def clean_title(self):
        title = self.cleaned_data['title']
        if len(title) < 5:
            raise forms.ValidationError("Title must be at least 5 characters")
        return title

class PostAdmin(admin.ModelAdmin):
    form = PostForm
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৪.১০ formfield_overrides

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 formfield_overrides Attribute
─────────────────────────────────────

🎯 Purpose:
মডেল ফিল্ডের জন্য কাস্টম ফর্মফিল্ড বা উইজেট ব্যবহার করতে। সম্পূর্ণ ফর্ম পরিবর্তন না করে নির্দিষ্ট ফিল্ডের আচরণ পরিবর্তন করতে পারেন।

📝 Syntax:

```python
formfield_overrides = {
    models.FieldClass: {'widget': CustomWidget, 'attr': 'value'},
}
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type ডিকশনারি (Dictionary)
Default {} (খালি)

Example:

```python
from django import forms
from django.db import models

class PostAdmin(admin.ModelAdmin):
    formfield_overrides = {
        models.TextField: {'widget': forms.Textarea(attrs={'rows': 20, 'cols': 80})},
        models.CharField: {'widget': forms.TextInput(attrs={'class': 'vLargeTextField'})},
        models.DateField: {'widget': forms.DateInput(attrs={'type': 'date'})},
    }
```

---

১১২.৫ ইনলাইন অপশন (Inline Options)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৫.১ inlines

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 inlines Attribute
─────────────────────────

🎯 Purpose:
একটি মডেলের অ্যাড/এডিট পৃষ্ঠায় সম্পর্কিত অন্য মডেলের ডেটা দেখাতে এবং এডিট করতে।

📝 Syntax:

```python
inlines = [InlineClass1, InlineClass2]
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type লিস্ট (list)
Default [] (খালি)
Inline Types TabularInline (টেবিল ফরম্যাট), StackedInline (স্ট্যাকড ফরম্যাট)

Example 1: TabularInline

```python
from django.contrib import admin
from .models import Post, Comment

class CommentInline(admin.TabularInline):
    model = Comment
    extra = 1  # কয়টি খালি ফর্ম দেখাবে
    fields = ('author', 'content', 'is_approved')
    readonly_fields = ('created_at',)

class PostAdmin(admin.ModelAdmin):
    inlines = [CommentInline]
```

Example 2: StackedInline

```python
class CommentInline(admin.StackedInline):
    model = Comment
    extra = 2
    max_num = 5  # সর্বোচ্চ কয়টি ইনলাইন ফর্ম দেখাবে
    min_num = 1  # সর্বনিম্ন কয়টি ইনলাইন ফর্ম দেখাবে
```

ফলাফল (TabularInline):

```
┌─────────────────────────────────────────────────────────┐
│ Comments                                               │
│ Author  │ Content              │ Approved │ Created At │
│─────────┼──────────────────────┼──────────┼────────────│
│ John    │ Great post!         │ [✓]      │ 2024-12-25 │
│ Jane    │ Very informative    │ [ ]      │ 2024-12-26 │
│ [New]   │ [________________] │ [ ]      │            │
└─────────────────────────────────────────────────────────┘
```

ফলাফল (StackedInline):

```
┌─────────────────────────────────────────┐
│ Comments                                 │
│ ┌─────────────────────────────────────┐ │
│ │ Author: [John]                     │ │
│ │ Content: [Great post!]             │ │
│ │ Approved: [✓]                      │ │
│ │ Created At: 2024-12-25             │ │
│ └─────────────────────────────────────┘ │
│ ┌─────────────────────────────────────┐ │
│ │ Author: [Jane]                     │ │
│ │ Content: [Very informative]        │ │
│ │ Approved: [ ]                      │ │
│ │ Created At: 2024-12-26             │ │
│ └─────────────────────────────────────┘ │
│ [+] Add another Comment                 │
└─────────────────────────────────────────┘
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৫.২ Inline ModelAdmin-এর বিশেষ অপশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

extra: কয়টি অতিরিক্ত খালি ফর্ম দেখাবে

```python
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 3  # ৩টি খালি ফর্ম দেখাবে
```

max_num: সর্বোচ্চ কয়টি ইনলাইন ফর্ম হতে পারে

```python
class CommentInline(admin.TabularInline):
    model = Comment
    max_num = 10  # সর্বোচ্চ ১০টি কমেন্ট
```

min_num: সর্বনিম্ন কয়টি ইনলাইন ফর্ম থাকতে হবে

```python
class CommentInline(admin.TabularInline):
    model = Comment
    min_num = 1  # কমপক্ষে ১টি কমেন্ট থাকতে হবে
```

can_delete: ডিলিট অপশন দেখাবে কিনা

```python
class CommentInline(admin.TabularInline):
    model = Comment
    can_delete = False  # ডিলিট চেকবক্স দেখাবে না
```

classes: CSS ক্লাস

```python
class CommentInline(admin.TabularInline):
    model = Comment
    classes = ('collapse',)  # Collapsible ইনলাইন
```

ordering: সর্টিং অর্ডার

```python
class CommentInline(admin.TabularInline):
    model = Comment
    ordering = ('-created_at',)  # নতুন কমেন্ট প্রথমে
```

fields: কোন ফিল্ড দেখাবে

```python
class CommentInline(admin.TabularInline):
    model = Comment
    fields = ('author', 'content', 'is_approved')
```

readonly_fields: রিড-অনলি ফিল্ড

```python
class CommentInline(admin.TabularInline):
    model = Comment
    readonly_fields = ('created_at', 'updated_at')
```

form: কাস্টম ফর্ম

```python
class CommentInline(admin.TabularInline):
    model = Comment
    form = CommentForm
```

extra = 0, min_num = 1, max_num = 5 এর সমন্বয়:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 0
    min_num = 1
    max_num = 5
    # কমপক্ষে ১টি, সর্বোচ্চ ৫টি, কোনো অতিরিক্ত খালি ফর্ম নয়
```

---

১১২.৬ মেটা অপশন (Meta Options)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৬.১ save_as

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 save_as Attribute
─────────────────────────

🎯 Purpose:
"Save as new" বাটন যোগ করে। ব্যবহারকারী বিদ্যমান রেকর্ডের কপি তৈরি করে নতুন রেকর্ড হিসেবে সেভ করতে পারেন।

📝 Syntax:

```python
save_as = True
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Boolean
Default False

Example:

```python
class PostAdmin(admin.ModelAdmin):
    save_as = True  # "Save as new" বাটন দেখাবে
```

ফলাফল:

```
[Save] [Save and continue editing] [Save as new] [Delete]
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৬.২ save_on_top

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 save_on_top Attribute
─────────────────────────────

🎯 Purpose:
ফর্মের শীর্ষেও সেভ বাটন দেখাবে (সাধারণত নিচে থাকে)।

📝 Syntax:

```python
save_on_top = True
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Boolean
Default False

Example:

```python
class PostAdmin(admin.ModelAdmin):
    save_on_top = True  # উপরে এবং নিচে দুই জায়গাতেই সেভ বাটন থাকবে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৬.৩ view_on_site

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 view_on_site Attribute
──────────────────────────────

🎯 Purpose:
"View on site" লিংক দেখাবে যা ব্যবহারকারীকে সাইটের ফ্রন্টএন্ডে রেকর্ড দেখতে নিয়ে যায়।

📝 Syntax:

```python
view_on_site = True   # বা False
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Boolean অথবা Callable
Default True

Example 1: ডিফল্ট

```python
class PostAdmin(admin.ModelAdmin):
    view_on_site = True  # get_absolute_url() ব্যবহার করবে
```

Example 2: কাস্টম লিংক

```python
class PostAdmin(admin.ModelAdmin):
    def view_on_site(self, obj):
        return f"/custom/post/{obj.id}/"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৬.৪ show_full_result_count

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 show_full_result_count Attribute
─────────────────────────────────────────

🎯 Purpose:
ফিল্টার প্রয়োগের পর মোট ফলাফল কাউন্ট দেখাবে কিনা। বড় ডেটাবেসে পারফরম্যান্সের জন্য False সেট করা যেতে পারে।

📝 Syntax:

```python
show_full_result_count = True  # বা False
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Type Boolean
Default True

Example:

```python
class PostAdmin(admin.ModelAdmin):
    show_full_result_count = True  # "50 results (total 1000)" দেখাবে
    # False দিলে শুধু "50 results" দেখাবে
```

---

১১২.৭ ডাইনামিক মেথডসমূহ (Dynamic Methods)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১ get_queryset()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_queryset() Method
────────────────────────────

🎯 Purpose:
অ্যাডমিনে দেখানো ডেটা ফিল্টার বা কাস্টমাইজ করতে। ব্যবহারকারীর পারমিশন বা অন্য কোনো শর্তের ভিত্তিতে ডেটা সীমাবদ্ধ করতে পারেন।

📝 Syntax:

```python
def get_queryset(self, request):
    qs = super().get_queryset(request)
    return qs.filter(author=request.user)
```

📋 বিস্তারিত:

বৈশিষ্ট্য বর্ণনা
Parameter request — HTTPRequest অবজেক্ট
Return QuerySet অবজেক্ট
Usage ডেটা ফিল্টারিং, অ্যানোটেশন, সিলেক্ট রিলেটেড

Example 1: ব্যবহারকারীভিত্তিক ফিল্টার

```python
class PostAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        if request.user.is_superuser:
            return qs  # সুপার ইউজার সব দেখতে পাবে
        return qs.filter(author=request.user)  # সাধারণ ইউজার শুধু নিজের পোস্ট
```

Example 2: ডিলিটেড ডেটা বাদ দেওয়া

```python
class PostAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        return super().get_queryset(request).filter(is_deleted=False)
```

Example 3: অ্যানোটেশন যোগ করা

```python
from django.db.models import Count

class PostAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        return super().get_queryset(request).annotate(
            comment_count=Count('comments')
        )
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.২ get_list_display()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_list_display() Method
─────────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে list_display নির্ধারণ করে। ব্যবহারকারী বা অন্য কোনো শর্তের ভিত্তিতে কলাম পরিবর্তন করতে পারেন।

📝 Syntax:

```python
def get_list_display(self, request):
    return ['field1', 'field2']
```

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_list_display(self, request):
        if request.user.is_superuser:
            return ('title', 'author', 'published_date', 'is_published')
        return ('title', 'published_date')  # সাধারণ ইউজার কম দেখবে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.৩ get_list_filter()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_list_filter() Method
────────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে list_filter নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_list_filter(self, request):
        if request.user.is_superuser:
            return ('is_published', 'author', 'published_date')
        return ('is_published',)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.৪ get_search_fields()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_search_fields() Method
──────────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে search_fields নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_search_fields(self, request):
        if request.user.is_superuser:
            return ('title', 'content', 'author__username')
        return ('title',)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.৫ get_ordering()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_ordering() Method
─────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে ordering নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_ordering(self, request):
        if request.GET.get('order') == 'oldest':
            return ('published_date',)
        return ('-published_date',)  # ডিফল্ট newest first
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.৬ get_readonly_fields()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_readonly_fields() Method
────────────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে readonly_fields নির্ধারণ করে। নতুন অবজেক্ট তৈরি এবং এডিটের সময় আলাদা আচরণ দিতে পারেন।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_readonly_fields(self, request, obj=None):
        if obj:  # অবজেক্ট বিদ্যমান (এডিট মোড)
            return ('created_at', 'updated_at')
        return ()  # নতুন তৈরি (অ্যাড মোড) — সব ফিল্ড এডিটেবল
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.৭ get_fields()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_fields() Method
───────────────────────────

🎯 Purpose:
ডাইনামিকভাবে fields নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_fields(self, request, obj=None):
        if obj:  # এডিট মোড
            return ('title', 'content', 'author', 'published_date', 'is_published')
        return ('title', 'content', 'author')  # অ্যাড মোড — is_published দেখাবে না
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.৮ get_fieldsets()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_fieldsets() Method
──────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে fieldsets নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_fieldsets(self, request, obj=None):
        if obj:  # এডিট মোড
            return (
                ('Main Content', {'fields': ('title', 'content')}),
                ('Publishing', {'fields': ('is_published', 'published_date')}),
                ('Metadata', {'fields': ('created_at', 'updated_at'), 'classes': ('collapse',)}),
            )
        return (
            ('Main Content', {'fields': ('title', 'content')}),
        )
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.৯ get_exclude()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_exclude() Method
────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে exclude নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_exclude(self, request, obj=None):
        if not request.user.is_superuser:
            return ('views', 'is_featured')  # সাধারণ ইউজার এই ফিল্ড দেখবে না
        return ()
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১০ get_form()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_form() Method
─────────────────────────

🎯 Purpose:
ডাইনামিকভাবে ফর্ম ক্লাস নির্ধারণ করে। ব্যবহারকারী বা অবজেক্টের অবস্থার ভিত্তিতে ভিন্ন ফর্ম ব্যবহার করতে পারেন।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_form(self, request, obj=None, **kwargs):
        if request.user.is_superuser:
            return SuperUserPostForm
        return PostForm
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১১ get_actions()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_actions() Method
────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে actions নির্ধারণ করে বা কিছু অ্যাকশন অপসারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_actions(self, request):
        actions = super().get_actions(request)
        if not request.user.is_superuser:
            # সুপার ইউজার ছাড়া ডিলিট অ্যাকশন সরান
            if 'delete_selected' in actions:
                del actions['delete_selected']
        return actions
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১২ get_list_editable()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_list_editable() Method
──────────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে list_editable নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_list_editable(self, request):
        if request.user.is_superuser:
            return ('is_published', 'author')
        return ('is_published',)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১৩ get_list_display_links()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_list_display_links() Method
───────────────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে list_display_links নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_list_display_links(self, request, list_display):
        if request.user.is_superuser:
            return ('title', 'author')
        return ('title',)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১৪ get_inlines()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_inlines() Method
────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে inlines নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_inlines(self, request, obj=None):
        if obj:  # বিদ্যমান পোস্ট
            return [CommentInline, TagInline]
        return []  # নতুন পোস্ট তৈরিতে কোনো ইনলাইন নয়
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১৫ get_urls()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_urls() Method
─────────────────────────

🎯 Purpose:
অ্যাডমিনে কাস্টম URL এবং ভিউ যোগ করতে।

Example:

```python
from django.urls import path
from django.shortcuts import render

class PostAdmin(admin.ModelAdmin):
    def get_urls(self):
        urls = super().get_urls()
        custom_urls = [
            path('export/', self.export_view, name='export_posts'),
            path('stats/', self.stats_view, name='post_stats'),
        ]
        return custom_urls + urls
    
    def export_view(self, request):
        # কাস্টম এক্সপোর্ট ভিউ
        return render(request, 'admin/export.html', {})
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৭.১৬ get_search_results()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_search_results() Method
───────────────────────────────────

🎯 Purpose:
সার্চ ফলাফল কাস্টমাইজ করতে। ডিফল্ট সার্চ লজিক পরিবর্তন করতে পারেন।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_search_results(self, request, queryset, search_term):
        queryset, use_distinct = super().get_search_results(request, queryset, search_term)
        
        # যদি "published" সার্চ করে, তাহলে শুধু প্রকাশিত পোস্ট দেখায়
        if search_term.lower() == 'published':
            queryset = queryset.filter(is_published=True)
        elif search_term.lower() == 'draft':
            queryset = queryset.filter(is_published=False)
        
        return queryset, use_distinct
```

---

১১২.৮ পারমিশন মেথডসমূহ (Permission Methods)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৮.১ has_add_permission()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 has_add_permission() Method
───────────────────────────────────

🎯 Purpose:
ব্যবহারকারীর নতুন অবজেক্ট তৈরি করার পারমিশন আছে কিনা তা নির্ধারণ করে।

📝 Syntax:

```python
def has_add_permission(self, request):
    return request.user.is_superuser
```

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def has_add_permission(self, request):
        # শুধুমাত্র স্টাফ ইউজাররা নতুন পোস্ট তৈরি করতে পারবে
        return request.user.is_staff
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৮.২ has_change_permission()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 has_change_permission() Method
──────────────────────────────────────

🎯 Purpose:
ব্যবহারকারীর বিদ্যমান অবজেক্ট এডিট করার পারমিশন আছে কিনা তা নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def has_change_permission(self, request, obj=None):
        if obj is None:
            return True
        # শুধুমাত্র নিজের পোস্ট এডিট করতে পারবে
        return obj.author == request.user or request.user.is_superuser
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৮.৩ has_delete_permission()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 has_delete_permission() Method
──────────────────────────────────────

🎯 Purpose:
ব্যবহারকারীর অবজেক্ট ডিলিট করার পারমিশন আছে কিনা তা নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def has_delete_permission(self, request, obj=None):
        if obj is None:
            return True
        # শুধুমাত্র সুপার ইউজার বা পোস্টের লেখক ডিলিট করতে পারবে
        return request.user.is_superuser or obj.author == request.user
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৮.৪ has_view_permission()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 has_view_permission() Method
────────────────────────────────────

🎯 Purpose:
ব্যবহারকারীর অবজেক্ট দেখার পারমিশন আছে কিনা তা নির্ধারণ করে (Django 2.1+).

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def has_view_permission(self, request, obj=None):
        if obj is None:
            return True
        # সকল ইউজার দেখতে পারবে, কিন্তু চেঞ্জ করতে পারবে না
        return True
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৮.৫ get_model_perms()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_model_perms() Method
────────────────────────────────

🎯 Purpose:
মডেলের জন্য কোন পারমিশন ব্যবহারকারীকে দিতে হবে তা নির্ধারণ করে। এটি অ্যাডমিন ইনডেক্স পৃষ্ঠায় মডেল দেখানোর জন্যও ব্যবহৃত হয়।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_model_perms(self, request):
        # যদি ইউজার লগইন না করে থাকে, মডেল দেখাবে না
        if not request.user.is_authenticated:
            return {}
        return {'view': True, 'add': True, 'change': True, 'delete': True}
```

---

১১২.৯ সেভ এবং ডিলিট মেথডসমূহ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৯.১ save_model()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 save_model() Method
───────────────────────────

🎯 Purpose:
অবজেক্ট সেভ করার আগে বা পরে কাস্টম লজিক যোগ করতে। যেমন: অটো-ফিল্ড পপুলেট করা, লগ করা ইত্যাদি।

📝 Syntax:

```python
def save_model(self, request, obj, form, change):
    if not change:  # নতুন অবজেক্ট
        obj.author = request.user
    super().save_model(request, obj, form, change)
```

📋 বিস্তারিত:

প্যারামিটার বর্ণনা
request HTTPRequest অবজেক্ট
obj যে অবজেক্টটি সেভ হচ্ছে
form ফর্ম ইনস্ট্যান্স
change Boolean — True মানে এডিট, False মানে নতুন

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def save_model(self, request, obj, form, change):
        # অটোমেটিক্যালি author সেট করা
        if not change:
            obj.author = request.user
        
        # স্লাগ জেনারেট করা (যদি খালি থাকে)
        if not obj.slug:
            obj.slug = slugify(obj.title)
        
        # লগিং
        import logging
        logger = logging.getLogger(__name__)
        if change:
            logger.info(f"Post {obj.id} updated by {request.user}")
        else:
            logger.info(f"Post {obj.title} created by {request.user}")
        
        super().save_model(request, obj, form, change)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৯.২ save_formset()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 save_formset() Method
─────────────────────────────

🎯 Purpose:
ইনলাইন ফর্মসেট সেভ করার সময় কাস্টম লজিক যোগ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def save_formset(self, request, form, formset, change):
        instances = formset.save(commit=False)
        for instance in instances:
            # প্রতিটি ইনলাইন অবজেক্টের জন্য কাস্টম লজিক
            if hasattr(instance, 'author') and not instance.author:
                instance.author = request.user
            instance.save()
        formset.save_m2m()
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৯.৩ delete_model()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 delete_model() Method
─────────────────────────────

🎯 Purpose:
একটি অবজেক্ট ডিলিট করার সময় কাস্টম লজিক যোগ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def delete_model(self, request, obj):
        # ডিলিট করার আগে লগিং
        import logging
        logger = logging.getLogger(__name__)
        logger.info(f"Post {obj.title} deleted by {request.user}")
        
        # রিলেটেড ডেটা ক্লিনআপ
        obj.comments.all().delete()
        
        super().delete_model(request, obj)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.৯.৪ delete_queryset()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 delete_queryset() Method
────────────────────────────────

🎯 Purpose:
বাল্ক ডিলিট (একসাথে একাধিক অবজেক্ট ডিলিট) করার সময় কাস্টম লজিক যোগ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def delete_queryset(self, request, queryset):
        # বাল্ক ডিলিটের আগে লগিং
        count = queryset.count()
        import logging
        logger = logging.getLogger(__name__)
        logger.info(f"{count} posts deleted by {request.user}")
        
        # রিলেটেড ডেটা ডিলিট
        for obj in queryset:
            obj.comments.all().delete()
        
        super().delete_queryset(request, queryset)
```

---

১১২.১০ রেসপন্স মেথডসমূহ (Response Methods)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১০.১ response_add()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 response_add() Method
─────────────────────────────

🎯 Purpose:
নতুন অবজেক্ট তৈরি করার পর রেডাইরেক্ট বা রেসপন্স কাস্টমাইজ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def response_add(self, request, obj, post_url_continue=None):
        # নতুন পোস্ট তৈরি হলে কাস্টম পেজে রেডাইরেক্ট
        if '_continue' not in request.POST:
            return HttpResponseRedirect(f'/custom/thank-you/{obj.id}/')
        return super().response_add(request, obj, post_url_continue)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১০.২ response_change()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 response_change() Method
────────────────────────────────

🎯 Purpose:
অবজেক্ট এডিট করার পর রেসপন্স কাস্টমাইজ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def response_change(self, request, obj):
        # এডিট করার পর চেঞ্জলিস্টে ফিরে যাওয়ার পরিবর্তে কাস্টম পেজ
        if '_save' in request.POST:
            return HttpResponseRedirect(f'/custom/success/{obj.id}/')
        return super().response_change(request, obj)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১০.৩ response_delete()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 response_delete() Method
────────────────────────────────

🎯 Purpose:
অবজেক্ট ডিলিট করার পর রেসপন্স কাস্টমাইজ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def response_delete(self, request, obj_display, obj_id):
        # ডিলিট করার পর একটি মেসেজ সহ চেঞ্জলিস্টে ফিরে যান
        self.message_user(request, f"Post '{obj_display}' has been deleted successfully.")
        return super().response_delete(request, obj_display, obj_id)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১০.৪ get_success_url()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_success_url() Method
────────────────────────────────

🎯 Purpose:
সফল অপারেশনের পর রেডাইরেক্ট URL নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_success_url(self, request, obj):
        # অবজেক্ট সেভের পর চেঞ্জলিস্টে ফিরে যান
        return '/admin/blog/post/'
```

---

১১২.১১ মিডিয়া ফাইল (Media Files)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১১.১ media প্রপার্টি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 media Property
─────────────────────

🎯 Purpose:
অ্যাডমিন পৃষ্ঠায় কাস্টম CSS বা JavaScript যোগ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    class Media:
        css = {
            'all': ('css/custom_admin.css',)
        }
        js = ('js/custom_admin.js', 'js/post_editor.js')
```

ফলাফল:

```html
<link rel="stylesheet" type="text/css" href="/static/css/custom_admin.css">
<script type="text/javascript" src="/static/js/custom_admin.js"></script>
<script type="text/javascript" src="/static/js/post_editor.js"></script>
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১১.২ get_media()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_media() Method
──────────────────────────

🎯 Purpose:
ডাইনামিকভাবে মিডিয়া ফাইল নির্ধারণ করতে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_media(self):
        media = super().get_media()
        if settings.DEBUG:
            media.add_js(['js/debug_tools.js'])
        return media
```

---

১১২.১২ খালি ভ্যালু ডিসপ্লে (Empty Value Display)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১২.১ empty_value_display

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 empty_value_display Attribute
─────────────────────────────────────

🎯 Purpose:
খালি ফিল্ডের জন্য কী দেখাবে তা নির্ধারণ করে (ডিফল্ট: '-').

📝 Syntax:

```python
empty_value_display = '—'  # বা 'No data', 'Empty', ইত্যাদি
```

Example:

```python
class PostAdmin(admin.ModelAdmin):
    empty_value_display = '—'  # খালি ফিল্ডে '—' দেখাবে
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১২.১২.২ get_empty_value_display()

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 get_empty_value_display() Method
────────────────────────────────────────

🎯 Purpose:
ডাইনামিকভাবে empty_value_display নির্ধারণ করে।

Example:

```python
class PostAdmin(admin.ModelAdmin):
    def get_empty_value_display(self):
        if self.request.user.is_superuser:
            return 'NULL'
        return '—'
```

---

১১২.১৩ অনুশীলন (Exercises)

Exercise 1:
একটি Product মডেল তৈরি করুন যার fields: name, price, stock, category, is_active, created_at। নিচের অ্যাডমিন কনফিগারেশন তৈরি করুন:

· list_display: name, price, stock, category, is_active
· list_filter: category, is_active
· search_fields: name, category__name
· list_editable: price, stock
· ordering: -created_at

Exercise 2:
Order মডেলের জন্য একটি কাস্টম অ্যাকশন তৈরি করুন যা নির্বাচিত অর্ডারগুলোর স্ট্যাটাস "shipped" এ পরিবর্তন করে।

Exercise 3:
Post মডেলের জন্য fieldsets ব্যবহার করে ফর্মটিকে "Main Content", "Publishing", "SEO" — এই তিনটি সেকশনে ভাগ করুন। SEO সেকশনটি collapsible করুন।

Exercise 4:
Author মডেলের জন্য autocomplete_fields কনফিগার করুন যাতে Post মডেলের অ্যাডমিন ফর্মে author নির্বাচন করার সময় অটোকমপ্লিট কাজ করে।

Exercise 5:
BlogPost মডেলের জন্য get_queryset() ওভাররাইড করুন যাতে শুধুমাত্র লগইন করা ব্যবহারকারীর নিজের পোস্ট দেখায়। সুপার ইউজার সব পোস্ট দেখতে পাবে।

---

১১২.১৪ সারাংশ (Summary)

📝 অধ্যায় ১১২-এর সারাংশ:

1. ModelAdmin হলো অ্যাডমিন ইন্টারফেস কনফিগার করার মূল ক্লাস
2. list_display — লিস্ট পৃষ্ঠায় কলাম নির্ধারণ করে
3. list_display_links — কোন কলাম লিংক হবে তা নির্ধারণ করে
4. list_filter — ফিল্টারিং অপশন যোগ করে
5. list_select_related — কোয়েরি অপটিমাইজেশনের জন্য
6. list_per_page — প্রতি পৃষ্ঠায় আইটেম সংখ্যা
7. list_editable — লিস্ট পৃষ্ঠা থেকে সরাসরি এডিট
8. search_fields — সার্চ ফাংশনালিটি
9. date_hierarchy — ডেট-ভিত্তিক নেভিগেশন
10. ordering — ডিফল্ট সর্টিং অর্ডার
11. actions — কাস্টম অ্যাকশন তৈরি
12. fields / exclude — ফর্ম ফিল্ড কন্ট্রোল
13. fieldsets — ফর্মকে সেকশনে ভাগ করা
14. readonly_fields — রিড-অনলি ফিল্ড
15. filter_horizontal / filter_vertical — ManyToMany UI
16. radio_fields — রেডিও বাটন UI
17. autocomplete_fields — অটোকমপ্লিট সার্চ
18. prepopulated_fields — অটো-পপুলেটেড ফিল্ড
19. inlines — সম্পর্কিত মডেল ইনলাইন ভিউ
20. save_as / save_on_top — সেভ বাটন কাস্টমাইজেশন
21. get_queryset() — ডেটা ফিল্টারিং
22. get_list_display() — ডাইনামিক লিস্ট ডিসপ্লে
23. has_add_permission() — অ্যাড পারমিশন কন্ট্রোল
24. save_model() — সেভ লজিক কাস্টমাইজেশন
25. delete_model() — ডিলিট লজিক কাস্টমাইজেশন
26. empty_value_display — খালি ভ্যালু ডিসপ্লে

---

১১২.১৫ সাধারণ ভুল (Common Mistakes)

⚠️ 1. list_editable এবং list_display_links একই ফিল্ড ব্যবহার:

```python
# ভুল — একই ফিল্ড দুই জায়গায় ব্যবহার করা যায় না
list_display = ('title', 'author', 'is_published')
list_display_links = ('title',)  # title লিংক
list_editable = ('title',)       # ❌ title এডিটেবলও — এটা কাজ করবে না

# সঠিক — আলাদা ফিল্ড ব্যবহার করুন
list_display = ('title', 'author', 'is_published')
list_display_links = ('title',)
list_editable = ('is_published',)  # ✅ আলাদা ফিল্ড
```

⚠️ 2. search_fields-এ সম্পর্কিত ফিল্ড ভুলভাবে ব্যবহার:

```python
# ভুল — সম্পর্কিত ফিল্ডে ডাবল আন্ডারস্কোর ব্যবহার করতে হবে
search_fields = ('author.name',)  # ❌

# সঠিক
search_fields = ('author__name',)  # ✅
```

⚠️ 3. fields এবং fieldsets একসাথে ব্যবহার:

```python
# ভুল — দুইটি একসাথে ব্যবহার করা যায় না
fields = ('title', 'content')
fieldsets = (('Main', {'fields': ('title',)}),)  # ❌

# সঠিক — শুধু একটি ব্যবহার করুন
fieldsets = (('Main', {'fields': ('title', 'content')}),)
```

⚠️ 4. get_queryset()-এ .all() ভুলে যাওয়া:

```python
# ভুল — super() কল করতে ভুলে গেলে ডিফল্ট কোয়েরিসেট ওভাররাইড হয়ে যায়
def get_queryset(self, request):
    return self.model.objects.filter(is_published=True)  # এটা কাজ করবে কিন্তু ডিফল্ট আচরণ হারাবে

# সঠিক
def get_queryset(self, request):
    qs = super().get_queryset(request)
    return qs.filter(is_published=True)
```

⚠️ 5. save_model()-এ super() কল করতে ভুলে যাওয়া:

```python
# ভুল — super() কল না করলে অবজেক্ট সেভ হবে না
def save_model(self, request, obj, form, change):
    obj.author = request.user
    # ❌ super() কল করা হয়নি — অবজেক্ট সেভ হবে না

# সঠিক
def save_model(self, request, obj, form, change):
    obj.author = request.user
    super().save_model(request, obj, form, change)  # ✅
```

⚠️ 6. autocomplete_fields ব্যবহার করলে সম্পর্কিত মডেলে search_fields না থাকা:

```python
# ভুল — AuthorAdmin-এ search_fields নেই
class AuthorAdmin(admin.ModelAdmin):
    pass  # ❌ search_fields নেই

class PostAdmin(admin.ModelAdmin):
    autocomplete_fields = ('author',)  # ❌ কাজ করবে না

# সঠিক
class AuthorAdmin(admin.ModelAdmin):
    search_fields = ('name', 'email')  # ✅

class PostAdmin(admin.ModelAdmin):
    autocomplete_fields = ('author',)  # ✅ কাজ করবে
```

---

১১২.১৬ পেশাদার টিপস (Professional Tips)

💡 1. list_select_related ব্যবহার করে পারফরম্যান্স উন্নত করুন:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author__name', 'category__name')
    list_select_related = ('author', 'category')  # ১টি কোয়েরি
    # ডিফল্ট False দিলে N+1 কোয়েরি হয়
```

💡 2. date_hierarchy ব্যবহার করে ডেটা নেভিগেশন সহজ করুন:

```python
class PostAdmin(admin.ModelAdmin):
    date_hierarchy = 'published_date'
    # ব্যবহারকারী বছর → মাস → দিন অনুযায়ী ফিল্টার করতে পারে
```

💡 3. actions-এ bulk_update ব্যবহার করুন:

```python
def make_published(modeladmin, request, queryset):
    updated = queryset.update(is_published=True)
    modeladmin.message_user(request, f"{updated} posts were published.")
make_published.short_description = "Publish selected posts"
```

💡 4. get_queryset()-এ annotate ব্যবহার করুন:

```python
from django.db.models import Count

class PostAdmin(admin.ModelAdmin):
    def get_queryset(self, request):
        return super().get_queryset(request).annotate(
            comment_count=Count('comments')
        )
    
    def comment_count_display(self, obj):
        return obj.comment_count
    comment_count_display.short_description = 'Comments'
    list_display = ('title', 'comment_count_display')
```

💡 5. filter_horizontal ব্যবহার করে ManyToMany UI উন্নত করুন:

```python
class BookAdmin(admin.ModelAdmin):
    filter_horizontal = ('authors',)  # Much better UI than multi-select
```

💡 6. get_readonly_fields ব্যবহার করে নতুন এবং এডিটের জন্য আলাদা আচরণ দিন:

```python
class PostAdmin(admin.ModelAdmin):
    def get_readonly_fields(self, request, obj=None):
        if obj:  # Editing existing
            return ('created_at', 'updated_at')
        return ()  # Creating new — সব এডিটেবল
```

💡 7. save_model ব্যবহার করে অডিট ট্রেইল তৈরি করুন:

```python
class PostAdmin(admin.ModelAdmin):
    def save_model(self, request, obj, form, change):
        if change:
            obj.updated_by = request.user
        else:
            obj.created_by = request.user
        super().save_model(request, obj, form, change)
```

💡 8. inlines-এ extra=0 এবং min_num=1 ব্যবহার করুন:

```python
class CommentInline(admin.TabularInline):
    model = Comment
    extra = 0
    min_num = 1  # কমপক্ষে ১টি কমেন্ট থাকতে হবে
```

💡 9. fieldsets-এ classes=('collapse',) ব্যবহার করে জটিল সেকশন লুকান:

```python
fieldsets = (
    ('Main', {'fields': ('title', 'content')}),
    ('Advanced', {
        'fields': ('slug', 'meta_tags', 'seo_description'),
        'classes': ('collapse',),  # Collapsible
    }),
)
```

💡 10. get_actions() ব্যবহার করে কিছু অ্যাকশন অপসারণ করুন:

```python
def get_actions(self, request):
    actions = super().get_actions(request)
    if not request.user.is_superuser:
        # ডিলিট অ্যাকশন সরান
        if 'delete_selected' in actions:
            del actions['delete_selected']
    return actions
```

---

১১২.১৭ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ ModelAdmin কনফিগারেশন:

Skillion/courses/admin.py (পূর্ণাঙ্গ কনফিগারেশন):

```python
from django.contrib import admin
from django.db.models import Count, Sum, Avg
from .models import Course, Enrollment, Certificate, Review

class EnrollmentInline(admin.TabularInline):
    model = Enrollment
    extra = 0
    min_num = 0
    max_num = 10
    fields = ('student', 'enrollment_date', 'is_completed', 'progress')
    readonly_fields = ('enrollment_date',)
    ordering = ('-enrollment_date',)

class ReviewInline(admin.StackedInline):
    model = Review
    extra = 0
    fields = ('student', 'rating', 'comment', 'created_at')
    readonly_fields = ('created_at',)

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    # লিস্ট ভিউ কনফিগারেশন
    list_display = (
        'title',
        'teacher',
        'price_display',
        'student_count',
        'average_rating',
        'is_active',
        'created_at'
    )
    list_display_links = ('title',)
    list_filter = (
        'is_active',
        'is_featured',
        ('teacher', admin.RelatedOnlyFieldListFilter),
        ('created_at', admin.DateFieldListFilter),
    )
    search_fields = (
        'title',
        'description',
        'teacher__user__username',
        'teacher__user__email',
    )
    list_editable = ('is_active',)
    list_select_related = ('teacher', 'teacher__user')
    list_per_page = 25
    date_hierarchy = 'created_at'
    ordering = ('-created_at',)
    
    # ফর্ম কনফিগারেশন
    fieldsets = (
        ('Basic Information', {
            'fields': (
                'title',
                'description',
                'thumbnail',
                'teacher',
                'category'
            )
        }),
        ('Pricing', {
            'fields': (
                'price',
                'discount_price',
                'is_free'
            ),
            'classes': ('wide',)
        }),
        ('Content Management', {
            'fields': (
                'syllabus',
                'requirements',
                'outcomes'
            ),
            'classes': ('wide',)
        }),
        ('Status', {
            'fields': (
                'is_active',
                'is_featured',
                'is_published',
                'published_date'
            ),
        }),
        ('SEO & Metadata', {
            'fields': (
                'slug',
                'meta_title',
                'meta_description',
                'meta_keywords'
            ),
            'classes': ('collapse',),
        }),
        ('Timestamps', {
            'fields': ('created_at', 'updated_at'),
            'classes': ('collapse',),
        }),
    )
    
    readonly_fields = ('created_at', 'updated_at')
    prepopulated_fields = {'slug': ('title',)}
    
    # ইনলাইন    inlines = [EnrollmentInline, ReviewInline]
    
    # অ্যাকশন
    actions = [
        'publish_courses',
        'unpublish_courses',
        'feature_courses',
        'unfeature_courses',
    ]
    actions_on_top = True
    actions_on_bottom = True
    
    # কাস্টম মেথড
    def price_display(self, obj):
        if obj.is_free:
            return 'FREE'
        return f"${obj.price}"
    price_display.short_description = 'Price'
    price_display.admin_order_field = 'price'
    
    def student_count(self, obj):
        return obj.enrollment_set.filter(is_active=True).count()
    student_count.short_description = 'Students'
    student_count.admin_order_field = 'student_count'
    
    def average_rating(self, obj):
        avg = obj.reviews.aggregate(Avg('rating'))['rating__avg']
        if avg:
            return f"{avg:.1f} ★"
        return 'No reviews'
    average_rating.short_description = 'Rating'
    
    # কাস্টম অ্যাকশন
    def publish_courses(self, request, queryset):
        count = queryset.update(is_published=True, published_date=timezone.now())
        self.message_user(request, f"{count} courses published.")
    publish_courses.short_description = "Publish selected courses"
    
    def unpublish_courses(self, request, queryset):
        count = queryset.update(is_published=False)
        self.message_user(request, f"{count} courses unpublished.")
    unpublish_courses.short_description = "Unpublish selected courses"
    
    def feature_courses(self, request, queryset):
        count = queryset.update(is_featured=True)
        self.message_user(request, f"{count} courses featured.")
    feature_courses.short_description = "Feature selected courses"
    
    def unfeature_courses(self, request, queryset):
        count = queryset.update(is_featured=False)
        self.message_user(request, f"{count} courses unfeatured.")
    unfeature_courses.short_description = "Remove feature from courses"
    
    # ডাইনামিক মেথড
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        return qs.annotate(
            student_count=Count('enrollment', filter=Q(enrollment__is_active=True))
        )
    
    def get_readonly_fields(self, request, obj=None):
        if obj:  # Editing existing
            return ('created_at', 'updated_at', 'slug')
        return ()  # Creating new
    
    def get_form(self, request, obj=None, **kwargs):
        form = super().get_form(request, obj, **kwargs)
        if not request.user.is_superuser:
            # Teacher can't change teacher field
            form.base_fields['teacher'].disabled = True
        return form
    
    def save_model(self, request, obj, form, change):
        if not change:  # Creating new course
            if not obj.teacher:
                obj.teacher = request.user.teacher
        super().save_model(request, obj, form, change)

@admin.register(Enrollment)
class EnrollmentAdmin(admin.ModelAdmin):
    list_display = ('student', 'course', 'enrollment_date', 'progress', 'is_completed')
    list_filter = ('is_completed', 'enrollment_date', 'course')
    search_fields = ('student__user__username', 'course__title')
    list_editable = ('progress', 'is_completed')
    readonly_fields = ('enrollment_date',)
    ordering = ('-enrollment_date',)
    
    fieldsets = (
        ('Enrollment Details', {
            'fields': ('student', 'course', 'enrollment_date')
        }),
        ('Progress', {
            'fields': ('progress', 'is_completed', 'completed_date')
        }),
    )
    
    def get_queryset(self, request):
        return super().get_queryset(request).select_related('student', 'course')

@admin.register(Certificate)
class CertificateAdmin(admin.ModelAdmin):
    list_display = ('student', 'course', 'certificate_id', 'issue_date')
    list_filter = ('issue_date',)
    search_fields = ('student__user__username', 'course__title', 'certificate_id')
    readonly_fields = ('certificate_id', 'issue_date')
    ordering = ('-issue_date',)
    
    def save_model(self, request, obj, form, change):
        if not change:
            # Generate unique certificate ID
            import uuid
            obj.certificate_id = f"SK-{uuid.uuid4().hex[:12].upper()}"
        super().save_model(request, obj, form, change)
```

Skillion/accounts/admin.py (User এবং Profile):

```python
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin
from django.contrib.auth.models import User
from .models import Student, Teacher, Profile

class ProfileInline(admin.StackedInline):
    model = Profile
    can_delete = False
    fields = ('phone', 'address', 'city', 'country', 'profile_picture')

@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ('user', 'student_id', 'phone', 'enrollment_count', 'is_active')
    list_filter = ('is_active',)
    search_fields = ('user__username', 'user__email', 'student_id')
    list_editable = ('is_active',)
    ordering = ('-user__date_joined',)
    
    fieldsets = (
        ('Account Information', {
            'fields': ('user', 'student_id', 'is_active')
        }),
        ('Contact Information', {
            'fields': ('phone', 'address')
        }),
        ('Academic Information', {
            'fields': ('enrolled_courses', 'completed_courses')
        }),
    )
    
    filter_horizontal = ('enrolled_courses', 'completed_courses')
    readonly_fields = ('student_id',)
    
    def enrollment_count(self, obj):
        return obj.enrolled_courses.count()
    enrollment_count.short_description = 'Enrollments'
    
    def get_queryset(self, request):
        return super().get_queryset(request).prefetch_related('enrolled_courses')

# কাস্টম UserAdmin যাতে Profile অন্তর্ভুক্ত হয়
class CustomUserAdmin(UserAdmin):
    inlines = [ProfileInline]
    list_display = ('username', 'email', 'first_name', 'last_name', 'is_staff')
    list_filter = ('is_staff', 'is_active')
    search_fields = ('username', 'email', 'first_name', 'last_name')

# ডিফল্ট UserAdmin রিপ্লেস করা
admin.site.unregister(User)
admin.site.register(User, CustomUserAdmin)
```

Skillion/project/admin.py (Global Admin Configuration):

```python
from django.contrib import admin
from django.contrib.admin import AdminSite

class SkillionAdminSite(AdminSite):
    site_header = "Skillion Learning Management System"
    site_title = "Skillion Admin Portal"
    index_title = "Dashboard | Skillion LMS"
    
    def get_app_list(self, request):
        # কাস্টম অ্যাপ লিস্ট অর্ডার
        app_list = super().get_app_list(request)
        # নির্দিষ্ট অ্যাপকে শীর্ষে আনতে
        order = {
            'Accounts': 1,
            'Courses': 2,
            'Payments': 3,
            'Quizzes': 4,
            'Forum': 5,
        }
        for app in app_list:
            app['order'] = order.get(app['name'], 999)
        app_list.sort(key=lambda x: x['order'])
        return app_list
    
    def has_permission(self, request):
        return request.user.is_active and request.user.is_staff

# কাস্টম অ্যাডমিন সাইট তৈরি
skillion_admin = SkillionAdminSite(name='skillion')
```

project/urls.py তে ব্যবহার:

```python
from django.urls import path, include
from project.admin import skillion_admin

urlpatterns = [
    path('admin/', skillion_admin.urls),  # কাস্টম অ্যাডমিন সাইট
    path('admin-default/', admin.site.urls),  # ডিফল্ট অ্যাডমিন সাইট (ঐচ্ছিক)
]
```

---

১১২.১৮ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: ModelAdmin-এর list_display এবং list_editable-এর মধ্যে সম্পর্ক কী?
উত্তর: list_display নির্ধারণ করে কোন ফিল্ডগুলো লিস্ট পৃষ্ঠায় কলাম হিসেবে দেখাবে। list_editable-এ যে ফিল্ডগুলো দেন, সেগুলো অবশ্যই list_display-এ থাকতে হবে। কিন্তু list_editable-এর ফিল্ডগুলো list_display_links-এ থাকতে পারে না। অর্থাৎ, একটি ফিল্ড একইসাথে লিংক এবং এডিটেবল হতে পারে না।

🎯 2. প্রশ্ন: select_related এবং prefetch_related অ্যাডমিনে কীভাবে ব্যবহার করবেন?
উত্তর: list_select_related অ্যাট্রিবিউট ব্যবহার করে ForeignKey সম্পর্ক লোড করা যায়। ManyToMany বা বিপরীত ForeignKey-এর জন্য prefetch_related সরাসরি অ্যাট্রিবিউট নেই, তবে get_queryset() ওভাররাইড করে ব্যবহার করতে পারেন।

🎯 3. প্রশ্ন: fieldsets এবং fields-এর মধ্যে পার্থক্য কী?
উত্তর: fields একটি সিম্পল লিস্ট/টাপল যা ফর্মে কোন ফিল্ড দেখাবে এবং কী ক্রমে দেখাবে তা নির্ধারণ করে। fieldsets ফর্মটিকে সেকশনে ভাগ করে, প্রতিটি সেকশনের নিজস্ব শিরোনাম, CSS ক্লাস, এবং ফিল্ড সেট থাকে। fieldsets ব্যবহার করলে fields ব্যবহার করা যায় না।

🎯 4. প্রশ্ন: filter_horizontal এবং filter_vertical কখন ব্যবহার করবেন?
উত্তর: ManyToManyField-এর জন্য ব্যবহার করেন যখন সম্পর্কিত মডেলে অনেক রেকর্ড থাকে। filter_horizontal অনুভূমিক (পাশাপাশি) বক্স তৈরি করে, আর filter_vertical উল্লম্ব (উপর-নিচে) বক্স তৈরি করে। এটি multi-select বক্সের চেয়ে অনেক বেশি ব্যবহারকারী-বান্ধব।

🎯 5. প্রশ্ন: save_model() মেথড ওভাররাইড করার প্রয়োজন কেন?
উত্তর: save_model() ওভাররাইড করে আপনি অবজেক্ট সেভ হওয়ার আগে বা পরে কাস্টম লজিক যোগ করতে পারেন। যেমন: অটোমেটিক্যালি author বা created_by সেট করা, স্লাগ জেনারেট করা, অডিট ট্রেইল তৈরি করা, বা ডেটা ভ্যালিডেশন করা।

🎯 6. প্রশ্ন: get_queryset() ওভাররাইড করে কী কী করা যায়?
উত্তর: get_queryset() ওভাররাইড করে আপনি:

· ব্যবহারকারীভিত্তিক ডেটা ফিল্টার করতে পারেন (শুধু নিজের ডেটা দেখানো)
· ডিলিটেড ডেটা বাদ দিতে পারেন
· annotate ব্যবহার করে অতিরিক্ত ডেটা যোগ করতে পারেন
· select_related বা prefetch_related যোগ করে পারফরম্যান্স উন্নত করতে পারেন

🎯 7. প্রশ্ন: autocomplete_fields কী এবং কখন ব্যবহার করবেন?
উত্তর: autocomplete_fields ForeignKey বা ManyToManyField-এর জন্য অটোকমপ্লিট ইনপুট তৈরি করে। যখন সম্পর্কিত মডেলে ১০০+ রেকর্ড থাকে এবং ড্রপডাউন ব্যবহার করা অসুবিধাজনক হয়, তখন এটি ব্যবহার করা উচিত। সম্পর্কিত মডেলের ModelAdmin-এ search_fields সেট করা আবশ্যক।

🎯 8. প্রশ্ন: inlines-এ TabularInline এবং StackedInline-এর মধ্যে পার্থক্য কী?
উত্তর: TabularInline ইনলাইন ফর্মগুলোকে টেবিল ফরম্যাটে দেখায় — প্রতি রেকর্ড একটি সারি, যা কম্প্যাক্ট এবং বেশি ডেটা দেখানোর জন্য উপযুক্ত। StackedInline প্রতিটি রেকর্ডকে আলাদা ব্লকে দেখায়, যা বেশি জায়গা নেয় কিন্তু বিস্তারিত দেখানোর জন্য ভালো।

🎯 9. প্রশ্ন: actions-এ delete_selected কীভাবে অপসারণ করবেন?
উত্তর: get_actions() মেথড ওভাররাইড করে:

```python
def get_actions(self, request):
    actions = super().get_actions(request)
    if 'delete_selected' in actions:
        del actions['delete_selected']
    return actions
```

🎯 10. প্রশ্ন: Skillion প্রজেক্টে আপনি কীভাবে অ্যাডমিন পারমিশন হ্যান্ডেল করবেন?
উত্তর: Skillion-এ তিন ধরনের ইউজার থাকবে: Super Admin, Teachers, এবং Students। Super Admin সবকিছু দেখতে ও এডিট করতে পারবে। Teachers শুধু নিজেদের তৈরি করা কোর্স দেখতে ও এডিট করতে পারবে (get_queryset() ফিল্টার করে)। Students অ্যাডমিন অ্যাক্সেস পাবে না (has_view_permission() False রিটার্ন করে)। প্রতিটি মডেলের জন্য আলাদা get_queryset() এবং has_*_permission() মেথড কনফিগার করব।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১২ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১২ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১৩-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই