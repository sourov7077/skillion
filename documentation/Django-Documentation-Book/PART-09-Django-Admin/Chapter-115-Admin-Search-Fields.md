━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৫: অ্যাডমিন অ্যাকশন কাস্টমাইজেশন (Admin Actions Customization)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা ফিল্টার এবং সার্চ কাস্টমাইজেশন শিখেছি। এই অধ্যায়ে আমরা অ্যাডমিনের আরেকটি অত্যন্ত শক্তিশালী ফিচার — অ্যাডমিন অ্যাকশন (Admin Actions) — এর বিস্তারিত আলোচনা করব। অ্যাকশন ব্যবহারকারীদের এক বা একাধিক রেকর্ড নির্বাচন করে তাদের উপর বাল্ক অপারেশন করার সুযোগ দেয়। এটি ডেটা ম্যানেজমেন্টকে অত্যন্ত দ্রুত এবং কার্যকর করে তোলে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• অ্যাডমিন অ্যাকশন কী এবং কেন গুরুত্বপূর্ণ
• বেসিক অ্যাকশন তৈরি করা
• অ্যাকশনে ডেটা প্রসেসিং
• অ্যাকশনে মেসেজ দেখানো
• অ্যাকশনে ইন্টারমিডিয়েট পেজ ব্যবহার
• অ্যাকশন কাস্টমাইজেশন (শর্ট_ডেস্ক্রিপশন, পারমিশন)
• ডিফল্ট ডিলিট অ্যাকশন কাস্টমাইজ করা
• অ্যাকশন থেকে ডেটা এক্সপোর্ট করা (CSV, Excel)
• অ্যাকশনে bulk_update ব্যবহার
• অ্যাকশনে ইমেইল পাঠানো
• ডাইনামিক অ্যাকশন (get_actions)
• অ্যাকশনে এরর হ্যান্ডলিং
• অ্যাকশন পারফরম্যান্স অপটিমাইজেশন
• অ্যাকশনের সীমাবদ্ধতা এবং সমাধান

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১৫.১ অ্যাডমিন অ্যাকশন কী?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.১.১ অ্যাকশনের সংজ্ঞা এবং গুরুত্ব

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অ্যাডমিন অ্যাকশন হলো Django অ্যাডমিনের একটি ফিচার যা ব্যবহারকারীদের চেঞ্জলিস্ট পৃষ্ঠায় এক বা একাধিক রেকর্ড নির্বাচন করে তাদের উপর বাল্ক অপারেশন করতে দেয়। ডিফল্টভাবে Django একটি "Delete selected items" অ্যাকশন প্রদান করে, কিন্তু আপনি নিজের কাস্টম অ্যাকশন তৈরি করতে পারেন।

অ্যাকশনের গুরুত্ব:
১. বাল্ক অপারেশন: একসাথে অনেক রেকর্ড আপডেট, ডিলিট, বা পরিবর্তন করা
২. সময় সাশ্রয়: পৃথকভাবে প্রতিটি রেকর্ড এডিট না করেই বাল্ক পরিবর্তন
৩. ডেটা প্রসেসিং: ডেটা এক্সপোর্ট, ইমেইল পাঠানো, রিপোর্ট তৈরি
৪. ওয়ার্কফ্লো অটোমেশন: নিয়মিত কাজগুলো স্বয়ংক্রিয় করা
৫. ডেটা ক্লিনআপ: পুরাতন বা অব্যবহৃত ডেটা মুছে ফেলা

Django Source Code থেকে:

```python
# django/contrib/admin/options.py

class ModelAdmin(BaseModelAdmin):
    actions = []
    
    def get_actions(self, request):
        """
        Return a dictionary mapping the names of the actions to (action, name, description).
        """
        actions = {}
        for action in self.actions:
            actions[action.__name__] = (action, action.__name__, action.short_description)
        return actions
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.১.২ ডিফল্ট ডিলিট অ্যাকশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django ডিফল্টভাবে "Delete selected items" অ্যাকশন প্রদান করে:

```python
class PostAdmin(admin.ModelAdmin):
    # ডিফল্ট ডিলিট অ্যাকশন স্বয়ংক্রিয়ভাবে উপলব্ধ
    pass
```

ফলাফল:

```
Action: [Delete selected items ▼] [Go]
☐ Post 1
☐ Post 2
☐ Post 3
```

ডিলিট অ্যাকশন কাস্টমাইজ করতে চাইলে:

```python
class PostAdmin(admin.ModelAdmin):
    actions = []  # সব অ্যাকশন সরান
    # অথবা
    actions = None  # ডিলিট অ্যাকশন সহ সব অ্যাকশন সরান
```

---

১১৫.২ বেসিক অ্যাকশন তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.২.১ একটি সাধারণ অ্যাকশন তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

সবচেয়ে সহজ অ্যাকশন হলো একটি ফাংশন যা queryset আপডেট করে:

```python
# admin.py
from django.contrib import admin
from .models import Post

def make_published(modeladmin, request, queryset):
    """
    নির্বাচিত পোস্টগুলোকে প্রকাশিত (published) হিসেবে চিহ্নিত করে
    """
    # queryset আপডেট
    updated = queryset.update(status='published')
    
    # ইউজারকে মেসেজ দেখান
    modeladmin.message_user(request, f"{updated} post(s) were successfully published.")

# short_description সেট করা আবশ্যক
make_published.short_description = "Mark selected posts as published"

class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'status', 'created_at')
    actions = [make_published]  # অ্যাকশন রেজিস্টার
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1: ফাংশন ডেফিনেশন
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def make_published(modeladmin, request, queryset):
```

· Parameter 1: modeladmin — বর্তমান ModelAdmin ইনস্ট্যান্স (যেমন: PostAdmin)
· Parameter 2: request — HTTPRequest অবজেক্ট (ইউজারের তথ্য, সেশন ইত্যাদি)
· Parameter 3: queryset — নির্বাচিত রেকর্ডগুলোর QuerySet
· উদ্দেশ্য: একটি অ্যাকশন ফাংশন ডিফাইন করা

Line 2: ডকস্ট্রিং
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
"""নির্বাচিত পোস্টগুলোকে প্রকাশিত (published) হিসেবে চিহ্নিত করে"""
```

· উদ্দেশ্য: ফাংশনের কাজ বর্ণনা করা (অপশনাল)

Line 3: queryset আপডেট
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
updated = queryset.update(status='published')
```

· queryset.update() — নির্বাচিত সব রেকর্ড আপডেট করে
· status='published' — status ফিল্ডকে 'published' সেট করে
· updated — কতটি রেকর্ড আপডেট হয়েছে তা রিটার্ন করে
· SQL: UPDATE blog_post SET status='published' WHERE id IN (1, 2, 3)

Line 4: মেসেজ দেখানো
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
modeladmin.message_user(request, f"{updated} post(s) were successfully published.")
```

· modeladmin.message_user() — Django অ্যাডমিনে মেসেজ দেখানোর মেথড
· Levels: message_user() ডিফল্টভাবে INFO লেভেল
· ফলাফল: অ্যাডমিন পৃষ্ঠায় "3 post(s) were successfully published." মেসেজ দেখাবে

Line 5: short_description
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
make_published.short_description = "Mark selected posts as published"
```

· উদ্দেশ্য: অ্যাকশন ড্রপডাউনে কী দেখাবে তা নির্ধারণ করে
· বাধ্যতামূলক: short_description না দিলে ফাংশনের নাম দেখাবে

Line 6-8: ModelAdmin-এ রেজিস্টার
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PostAdmin(admin.ModelAdmin):
    actions = [make_published]
```

· actions — অ্যাকশনগুলোর লিস্ট
· উদ্দেশ্য: অ্যাকশনটি ModelAdmin-এর সাথে রেজিস্টার করা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.২.২ একাধিক অ্যাকশন তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# admin.py
from django.contrib import admin
from .models import Post
from django.utils import timezone

# অ্যাকশন ১: পোস্ট প্রকাশ করা
def make_published(modeladmin, request, queryset):
    updated = queryset.update(status='published', published_at=timezone.now())
    modeladmin.message_user(request, f"{updated} post(s) published.")

make_published.short_description = "Publish selected posts"

# অ্যাকশন ২: পোস্ট ড্রাফটে নিয়ে যাওয়া
def make_draft(modeladmin, request, queryset):
    updated = queryset.update(status='draft', published_at=None)
    modeladmin.message_user(request, f"{updated} post(s) moved to draft.")

make_draft.short_description = "Move to draft"

# অ্যাকশন ৩: পোস্ট আর্কাইভ করা
def archive_posts(modeladmin, request, queryset):
    updated = queryset.update(status='archived')
    modeladmin.message_user(request, f"{updated} post(s) archived.")

archive_posts.short_description = "Archive selected posts"

# অ্যাকশন ৪: পোস্ট ডিলিট করা (কাস্টম)
def delete_posts(modeladmin, request, queryset):
    count = queryset.count()
    queryset.delete()
    modeladmin.message_user(request, f"{count} post(s) permanently deleted.")

delete_posts.short_description = "Permanently delete selected posts"

class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'status', 'published_at')
    actions = [make_published, make_draft, archive_posts, delete_posts]
```

ফলাফল:

```
Action: [Publish selected posts ▼] [Go]
        ├── Publish selected posts
        ├── Move to draft
        ├── Archive selected posts
        └── Permanently delete selected posts
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.২.৩ অ্যাকশনে ফাংশন আর্গুমেন্ট ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অ্যাকশন ফাংশনে অতিরিক্ত আর্গুমেন্ট পাঠানো যায় না, কিন্তু আপনি modeladmin এবং request থেকে প্রয়োজনীয় ডেটা নিতে পারেন:

```python
def custom_action(modeladmin, request, queryset):
    # request থেকে ইউজারের তথ্য
    user = request.user
    username = user.username
    
    # modeladmin থেকে ডেটা
    model_name = modeladmin.model._meta.verbose_name
    
    # queryset থেকে ডেটা
    count = queryset.count()
    ids = list(queryset.values_list('id', flat=True))
    
    # সব তথ্য ব্যবহার করে অপারেশন
    queryset.update(updated_by=user)
    modeladmin.message_user(
        request,
        f"{model_name} updated by {username}. IDs: {ids[:5]}..."
    )
```

---

১১৫.৩ অ্যাকশনে অ্যাডভান্সড টেকনিক

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৩.১ অ্যাকশনে ইন্টারমিডিয়েট পেজ ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

কখনও কখনও অ্যাকশন চালানোর আগে ইউজারের কাছ থেকে অতিরিক্ত তথ্য নেওয়া প্রয়োজন। তখন ইন্টারমিডিয়েট পেজ ব্যবহার করা হয়:

```python
from django.shortcuts import render
from django.http import HttpResponseRedirect
from django.contrib import messages
from django.urls import reverse

def export_posts_with_options(modeladmin, request, queryset):
    """
    এক্সপোর্ট অপশন সহ ইন্টারমিডিয়েট পেজ
    """
    # যদি POST রিকোয়েস্ট হয় (ফর্ম সাবমিট)
    if 'apply' in request.POST:
        # ফর্ম থেকে ডেটা নেওয়া
        format_type = request.POST.get('format', 'csv')
        include_comments = request.POST.get('include_comments', False)
        
        # এক্সপোর্ট লজিক
        if format_type == 'csv':
            return export_as_csv(queryset, include_comments)
        elif format_type == 'excel':
            return export_as_excel(queryset, include_comments)
        else:
            modeladmin.message_user(request, "Invalid format selected", level='ERROR')
            return HttpResponseRedirect(request.get_full_path())
    
    # GET রিকোয়েস্ট — ইন্টারমিডিয়েট পেজ দেখান
    context = {
        'posts': queryset,
        'count': queryset.count(),
        'action': 'export_posts',
    }
    return render(request, 'admin/export_options.html', context)

export_posts_with_options.short_description = "Export selected posts with options"

# টেমপ্লেট: admin/export_options.html
"""
<h2>Export Posts</h2>
<p>You have selected {{ count }} post(s).</p>
<form method="post">
    {% csrf_token %}
    <input type="hidden" name="action" value="export_posts">
    <div>
        <label>Format:</label>
        <select name="format">
            <option value="csv">CSV</option>
            <option value="excel">Excel</option>
            <option value="json">JSON</option>
        </select>
    </div>
    <div>
        <label><input type="checkbox" name="include_comments"> Include comments</label>
    </div>
    <button type="submit" name="apply">Export</button>
</form>
"""
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-3: ফাংশন ডেফিনেশন
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def export_posts_with_options(modeladmin, request, queryset):
```

· উদ্দেশ্য: ইন্টারমিডিয়েট পেজ সহ এক্সপোর্ট অ্যাকশন

Line 4-5: POST চেক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
if 'apply' in request.POST:
```

· উদ্দেশ্য: ফর্ম সাবমিট হয়েছে কিনা চেক করা
· 'apply' — ফর্মের submit বাটনের নাম

Line 6-7: ফর্ম ডেটা নেওয়া
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
format_type = request.POST.get('format', 'csv')
include_comments = request.POST.get('include_comments', False)
```

· request.POST.get() — ফর্ম ডেটা নিরাপদে পড়া
· ডিফল্ট ভ্যালু: ফর্মে না থাকলে ডিফল্ট ব্যবহার

Line 8-14: এক্সপোর্ট লজিক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
if format_type == 'csv':
    return export_as_csv(queryset, include_comments)
elif format_type == 'excel':
    return export_as_excel(queryset, include_comments)
else:
    modeladmin.message_user(request, "Invalid format selected", level='ERROR')
    return HttpResponseRedirect(request.get_full_path())
```

· return — HttpResponse রিটার্ন করে (CSV ফাইল, Excel ফাইল)
· level='ERROR' — এরর মেসেজ দেখানো
· HttpResponseRedirect — পেজ রিলোড করে

Line 15-23: ইন্টারমিডিয়েট পেজ রেন্ডার
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
context = {
    'posts': queryset,
    'count': queryset.count(),
    'action': 'export_posts',
}
return render(request, 'admin/export_options.html', context)
```

· queryset — নির্বাচিত রেকর্ডগুলো টেমপ্লেটে পাঠানো
· count — কতটি রেকর্ড সিলেক্ট করা হয়েছে
· action — ফর্মে action নাম পাঠানো

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৩.২ অ্যাকশনে CSV/Excel এক্সপোর্ট

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
import csv
from django.http import HttpResponse
import openpyxl
from openpyxl.styles import Font, PatternFill

def export_as_csv(modeladmin, request, queryset):
    """
    নির্বাচিত পোস্টগুলো CSV ফাইল হিসেবে এক্সপোর্ট
    """
    # HTTP রেসপন্স তৈরি — CSV হেডার সেট
    response = HttpResponse(content_type='text/csv')
    response['Content-Disposition'] = 'attachment; filename="posts_export.csv"'
    
    # CSV রাইটার তৈরি
    writer = csv.writer(response)
    
    # হেডার রো
    writer.writerow(['ID', 'Title', 'Content Preview', 'Status', 'Author', 'Created At'])
    
    # ডেটা রো
    for post in queryset:
        writer.writerow([
            post.id,
            post.title,
            post.content[:100] + '...' if len(post.content) > 100 else post.content,
            post.status,
            post.author.username,
            post.created_at.strftime('%Y-%m-%d %H:%M:%S'),
        ])
    
    return response

export_as_csv.short_description = "Export as CSV"

def export_as_excel(modeladmin, request, queryset):
    """
    নির্বাচিত পোস্টগুলো Excel ফাইল হিসেবে এক্সপোর্ট
    """
    # Excel workbook তৈরি
    wb = openpyxl.Workbook()
    ws = wb.active
    ws.title = "Posts"
    
    # হেডার স্টাইল
    header_font = Font(bold=True, color='FFFFFF')
    header_fill = PatternFill(start_color='4CAF50', end_color='4CAF50', fill_type='solid')
    
    # হেডার রো
    headers = ['ID', 'Title', 'Content', 'Status', 'Author', 'Created At']
    for col, header in enumerate(headers, 1):
        cell = ws.cell(row=1, column=col, value=header)
        cell.font = header_font
        cell.fill = header_fill
    
    # ডেটা রো
    for row, post in enumerate(queryset, 2):
        ws.cell(row=row, column=1, value=post.id)
        ws.cell(row=row, column=2, value=post.title)
        ws.cell(row=row, column=3, value=post.content[:500])
        ws.cell(row=row, column=4, value=post.status)
        ws.cell(row=row, column=5, value=post.author.username)
        ws.cell(row=row, column=6, value=post.created_at.strftime('%Y-%m-%d %H:%M:%S'))
    
    # কলামের প্রস্থ অটো-অ্যাডজাস্ট
    for column in ws.columns:
        max_length = 0
        column_letter = column[0].column_letter
        for cell in column:
            try:
                if len(str(cell.value)) > max_length:
                    max_length = len(str(cell.value))
            except:
                pass
        adjusted_width = min(max_length + 2, 50)
        ws.column_dimensions[column_letter].width = adjusted_width
    
    # HTTP রেসপন্স তৈরি
    response = HttpResponse(content_type='application/vnd.openxmlformats-officedocument.spreadsheetml.sheet')
    response['Content-Disposition'] = 'attachment; filename="posts_export.xlsx"'
    wb.save(response)
    return response

export_as_excel.short_description = "Export as Excel"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৩.৩ অ্যাকশনে bulk_update ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.db.models import F, Value, Case, When, CharField

def bulk_update_posts(modeladmin, request, queryset):
    """
    bulk_update ব্যবহার করে একাধিক ফিল্ড আপডেট
    """
    # ১. সরল bulk_update
    posts_to_update = []
    for post in queryset:
        post.views = F('views') + 1  # views বাড়ানো
        post.updated_at = timezone.now()
        posts_to_update.append(post)
    
    # bulk_update — একক SQL কোয়েরি
    Post.objects.bulk_update(posts_to_update, ['views', 'updated_at'])
    
    # ২. Conditional bulk_update (CASE WHEN)
    queryset.update(
        status=Case(
            When(views__gt=100, then=Value('popular')),
            When(views__gt=50, then=Value('trending')),
            default=Value('normal'),
            output_field=CharField(),
        )
    )
    
    count = queryset.count()
    modeladmin.message_user(request, f"{count} posts updated with bulk_update.")

bulk_update_posts.short_description = "Bulk update posts"
```

বulk_update-এর সুবিধা:

· প্রতিটি রেকর্ডের জন্য আলাদা UPDATE কোয়েরি না চালিয়ে একক কোয়েরি
· অনেক দ্রুত (১০০০+ রেকর্ডের জন্য)
· ডেটাবেসের উপর কম চাপ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৩.৪ অ্যাকশনে ইমেইল পাঠানো

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.core.mail import send_mail
from django.conf import settings
from django.template.loader import render_to_string

def send_email_to_authors(modeladmin, request, queryset):
    """
    নির্বাচিত পোস্টগুলোর লেখকদের ইমেইল পাঠানো
    """
    # ইউনিক লেখকদের লিস্ট
    authors = queryset.values_list('author__email', flat=True).distinct()
    author_emails = [email for email in authors if email]
    
    if not author_emails:
        modeladmin.message_user(request, "No authors with email found.", level='ERROR')
        return
    
    # ইমেইল কন্টেন্ট তৈরি
    subject = "Important Update About Your Posts"
    post_titles = [post.title for post in queryset]
    context = {
        'posts': queryset,
        'titles': ', '.join(post_titles[:5]),
        'count': queryset.count(),
        'site_url': settings.SITE_URL,
    }
    message = render_to_string('admin/email_template.txt', context)
    html_message = render_to_string('admin/email_template.html', context)
    
    # ইমেইল পাঠানো
    try:
        send_mail(
            subject=subject,
            message=message,
            from_email=settings.DEFAULT_FROM_EMAIL,
            recipient_list=author_emails,
            fail_silently=False,
            html_message=html_message,
        )
        modeladmin.message_user(
            request,
            f"Email sent to {len(author_emails)} author(s)."
        )
    except Exception as e:
        modeladmin.message_user(
            request,
            f"Failed to send email: {str(e)}",
            level='ERROR'
        )

send_email_to_authors.short_description = "Send email to authors"
```

---

১১৫.৪ অ্যাকশন কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৪.১ অ্যাকশনে পারমিশন কন্ট্রোল

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অ্যাকশনে allowed_permissions অ্যাট্রিবিউট ব্যবহার করে কে অ্যাকশন ব্যবহার করতে পারবে তা নির্ধারণ করা যায়:

```python
def delete_all_posts(modeladmin, request, queryset):
    """শুধু সুপার ইউজাররা ব্যবহার করতে পারবে"""
    if not request.user.is_superuser:
        modeladmin.message_user(request, "You don't have permission to delete all posts.", level='ERROR')
        return
    count = queryset.count()
    queryset.delete()
    modeladmin.message_user(request, f"{count} posts deleted.")

delete_all_posts.short_description = "Delete all selected posts"
delete_all_posts.allowed_permissions = ('delete',)  # delete পারমিশন প্রয়োজন

class PostAdmin(admin.ModelAdmin):
    actions = [delete_all_posts]
    
    # অথবা get_actions() ওভাররাইড করে
    def get_actions(self, request):
        actions = super().get_actions(request)
        if not request.user.is_superuser:
            # সুপার ইউজার না হলে ডিলিট অ্যাকশন সরান
            if 'delete_selected' in actions:
                del actions['delete_selected']
        return actions
```

allowed_permissions-এর ভ্যালুসমূহ:

· 'add' — add পারমিশন প্রয়োজন
· 'change' — change পারমিশন প্রয়োজন
· 'delete' — delete পারমিশন প্রয়োজন
· 'view' — view পারমিশন প্রয়োজন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৪.২ অ্যাকশনে এরর হ্যান্ডলিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.db import IntegrityError, transaction
from django.core.exceptions import ValidationError

def safe_bulk_operation(modeladmin, request, queryset):
    """
    এরর হ্যান্ডলিং সহ বাল্ক অপারেশন
    """
    success_count = 0
    error_count = 0
    error_messages = []
    
    # ট্রানজেকশন ব্যবহার — কোথাও ভুল হলে সব রোলব্যাক
    with transaction.atomic():
        try:
            for obj in queryset:
                try:
                    # প্রতিটি অবজেক্টের জন্য ভ্যালিডেশন
                    obj.full_clean()
                    obj.save()
                    success_count += 1
                except ValidationError as e:
                    error_count += 1
                    error_messages.append(f"{obj.id}: {e.messages}")
                except Exception as e:
                    error_count += 1
                    error_messages.append(f"{obj.id}: {str(e)}")
            
            # সফল হলে মেসেজ
            if success_count > 0:
                modeladmin.message_user(
                    request,
                    f"{success_count} objects updated successfully."
                )
            
            # এরর থাকলে মেসেজ
            if error_count > 0:
                modeladmin.message_user(
                    request,
                    f"{error_count} objects failed. Errors: {', '.join(error_messages[:5])}...",
                    level='WARNING'
                )
                
        except IntegrityError as e:
            # ডেটাবেস ইন্টিগ্রিটি এরর
            modeladmin.message_user(
                request,
                f"Database integrity error: {str(e)}",
                level='ERROR'
            )
        except Exception as e:
            # অন্যান্য এরর
            modeladmin.message_user(
                request,
                f"Unexpected error: {str(e)}",
                level='ERROR'
            )

safe_bulk_operation.short_description = "Safe bulk operation"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৪.৩ অ্যাকশনে কাস্টম মেসেজ লেভেল

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.contrib import messages

def custom_action_with_messages(modeladmin, request, queryset):
    """
    বিভিন্ন লেভেলের মেসেজ দেখানো
    """
    count = queryset.count()
    
    # ১. INFO মেসেজ (ডিফল্ট)
    modeladmin.message_user(request, f"Processing {count} items...")
    
    # ২. SUCCESS মেসেজ (সবুজ)
    modeladmin.message_user(
        request,
        f"Successfully processed {count} items!",
        level='SUCCESS'
    )
    
    # ৩. WARNING মেসেজ (হলুদ)
    if count > 100:
        modeladmin.message_user(
            request,
            f"Warning: Processing {count} items may take time.",
            level='WARNING'
        )
    
    # ৪. ERROR মেসেজ (লাল)
    if count == 0:
        modeladmin.message_user(
            request,
            "No items selected!",
            level='ERROR'
        )
    
    # ৫. Django messages framework ব্যবহার
    messages.add_message(
        request,
        messages.INFO,
        "This is an info message using messages framework."
    )

custom_action_with_messages.short_description = "Action with messages"
```

মেসেজ লেভেলসমূহ:

· DEBUG — ডিবাগ তথ্য
· INFO — সাধারণ তথ্য (ডিফল্ট)
· SUCCESS — সফল অপারেশন
· WARNING — সতর্কতা
· ERROR — এরর

---

১১৫.৫ ডাইনামিক অ্যাকশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৫.১ get_actions() ওভাররাইড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

get_actions() মেথড ওভাররাইড করে ডাইনামিকভাবে অ্যাকশন নির্ধারণ করা যায়:

```python
class PostAdmin(admin.ModelAdmin):
    # বেস অ্যাকশন
    actions = [make_published, make_draft]
    
    def get_actions(self, request):
        """
        ইউজারের রোল অনুযায়ী ডাইনামিক অ্যাকশন
        """
        actions = super().get_actions(request)
        
        # সুপার ইউজার: সব অ্যাকশন
        if request.user.is_superuser:
            # অতিরিক্ত অ্যাকশন যোগ
            actions.update({
                'delete_all': (delete_all_posts, 'delete_all', 'Delete all selected posts'),
                'export_csv': (export_as_csv, 'export_csv', 'Export as CSV'),
            })
            return actions
        
        # এডিটর: নির্বাচিত অ্যাকশন
        if request.user.groups.filter(name='Editor').exists():
            # কিছু অ্যাকশন সরান
            if 'delete_selected' in actions:
                del actions['delete_selected']
            return actions
        
        # সাধারণ ইউজার: শুধু ভিউ
        return {}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৫.২ ডাইনামিক অ্যাকশন পারমিশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class DynamicActionAdmin(admin.ModelAdmin):
    actions = [custom_action]
    
    def get_actions(self, request):
        actions = super().get_actions(request)
        
        # ইউজার ভেরিফাইড হলে অ্যাকশন যোগ
        if request.user.is_authenticated:
            actions['my_action'] = (my_action, 'my_action', 'My Custom Action')
        
        # কুয়েরি প্যারামিটার অনুযায়ী অ্যাকশন
        if request.GET.get('show_all'):
            actions['export_all'] = (export_all, 'export_all', 'Export All')
        
        return actions
```

---

১১৫.৬ ডিফল্ট ডিলিট অ্যাকশন কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৬.১ ডিলিট অ্যাকশন ওভাররাইড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.contrib.admin.actions import delete_selected

def custom_delete_selected(modeladmin, request, queryset):
    """
    কাস্টম ডিলিট অ্যাকশন — ডিলিটের আগে চেক
    """
    # ১. কনফিগারেশন চেক
    if queryset.filter(status='published').exists():
        modeladmin.message_user(
            request,
            "Cannot delete published posts. Unpublish them first.",
            level='ERROR'
        )
        return
    
    # ২. কাউন্ট দেখানো
    count = queryset.count()
    
    # ৩. লগিং
    import logging
    logger = logging.getLogger(__name__)
    logger.info(f"User {request.user.username} deleted {count} posts.")
    
    # ৪. রিলেটেড ডেটা ক্লিনআপ
    for obj in queryset:
        # কমেন্ট ডিলিট
        obj.comments.all().delete()
        # ট্যাগ রিমুভ
        obj.tags.clear()
    
    # ৫. ডিলিট
    queryset.delete()
    
    # ৬. মেসেজ
    modeladmin.message_user(
        request,
        f"{count} post(s) and their comments permanently deleted."
    )

custom_delete_selected.short_description = "Delete selected posts (custom)"

class PostAdmin(admin.ModelAdmin):
    # ডিফল্ট ডিলিট অ্যাকশন রিপ্লেস
    actions = [custom_delete_selected]
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৬.২ সফট ডিলিট (Soft Delete)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def soft_delete_posts(modeladmin, request, queryset):
    """
    পোস্ট ডিলিট না করে is_deleted=True সেট করা
    """
    updated = queryset.update(is_deleted=True, deleted_at=timezone.now())
    modeladmin.message_user(request, f"{updated} post(s) moved to trash.")

soft_delete_posts.short_description = "Move to trash"

def restore_posts(modeladmin, request, queryset):
    """
    ট্রাশ থেকে পোস্ট রিস্টোর
    """
    updated = queryset.update(is_deleted=False, deleted_at=None)
    modeladmin.message_user(request, f"{updated} post(s) restored from trash.")

restore_posts.short_description = "Restore from trash"

class PostAdmin(admin.ModelAdmin):
    actions = [soft_delete_posts, restore_posts]
    
    def get_queryset(self, request):
        # ডিলিটেড পোস্ট বাদ দিয়ে বাকি দেখান
        return super().get_queryset(request).filter(is_deleted=False)
```

---

১১৫.৭ অ্যাকশন পারফরম্যান্স অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৭.১ বাল্ক অপারেশন অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def optimized_bulk_action(modeladmin, request, queryset):
    """
    অপটিমাইজড বাল্ক অপারেশন
    """
    # ১. update() ব্যবহার — সবচেয়ে দ্রুত
    queryset.update(status='published')
    
    # ২. bulk_update() ব্যবহার
    posts = []
    for post in queryset:
        post.views = F('views') + 1
        posts.append(post)
    Post.objects.bulk_update(posts, ['views'])
    
    # ৩. F() এক্সপ্রেশন ব্যবহার
    queryset.update(views=F('views') + 1)
    
    # ৪. Case/When ব্যবহার — কন্ডিশনাল আপডেট
    from django.db.models import Case, When, Value, CharField
    queryset.update(
        status=Case(
            When(views__gt=100, then=Value('popular')),
            When(views__gt=50, then=Value('trending')),
            default=Value('normal'),
            output_field=CharField(),
        )
    )

optimized_bulk_action.short_description = "Optimized bulk action"
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৫.৭.২ লার্জ ডেটাবেসে অ্যাকশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def process_large_dataset(modeladmin, request, queryset):
    """
    বড় ডেটাবেসের জন্য চাঙ্ক-ভিত্তিক প্রসেসিং
    """
    total = queryset.count()
    chunk_size = 100
    processed = 0
    
    for i in range(0, total, chunk_size):
        chunk = queryset[i:i+chunk_size]
        # চাঙ্ক প্রসেস
        for obj in chunk:
            # প্রসেসিং লজিক
            obj.process()
        processed += chunk.count()
        
        # প্রোগ্রেস দেখানো (ঐচ্ছিক)
        print(f"Progress: {processed}/{total}")
    
    modeladmin.message_user(request, f"Processed {processed} items in chunks.")

process_large_dataset.short_description = "Process in chunks"
```

---

১১৫.৮ অনুশীলন (Exercises)

Exercise 1:
Product মডেলের জন্য একটি অ্যাকশন তৈরি করুন যা নির্বাচিত প্রোডাক্টের দাম ১০% বাড়ায়।

Exercise 2:
Order মডেলের জন্য একটি অ্যাকশন তৈরি করুন যা নির্বাচিত অর্ডারের স্ট্যাটাস "shipped" এ পরিবর্তন করে এবং shipping date সেট করে।

Exercise 3:
Student মডেলের জন্য একটি অ্যাকশন তৈরি করুন যা নির্বাচিত শিক্ষার্থীদের ইমেইলে একটি নোটিফিকেশন পাঠায়।

Exercise 4:
Post মডেলের জন্য একটি ইন্টারমিডিয়েট পেজ সহ অ্যাকশন তৈরি করুন যা ব্যবহারকারীকে জিজ্ঞাসা করে "Are you sure you want to publish these posts?"

Exercise 5:
Course মডেলের জন্য একটি অ্যাকশন তৈরি করুন যা নির্বাচিত কোর্সগুলোকে CSV ফাইল হিসেবে এক্সপোর্ট করে।

---

১১৫.৯ সারাংশ (Summary)

📝 অধ্যায় ১১৫-এর সারাংশ:

1. অ্যাডমিন অ্যাকশন ব্যবহারকারীদের বাল্ক অপারেশন করতে দেয়
2. ডিফল্ট ডিলিট অ্যাকশন Django স্বয়ংক্রিয়ভাবে প্রদান করে
3. কাস্টম অ্যাকশন তৈরি করতে ফাংশন ডিফাইন করতে হয়
4. short_description অ্যাকশনের নাম নির্ধারণ করে
5. message_user() ব্যবহার করে মেসেজ দেখানো যায়
6. ইন্টারমিডিয়েট পেজ ব্যবহার করে অতিরিক্ত ডেটা নেওয়া যায়
7. CSV/Excel এক্সপোর্ট করা যায় অ্যাকশনের মাধ্যমে
8. bulk_update() ব্যবহার করে পারফরম্যান্স উন্নত করা যায়
9. get_actions() ওভাররাইড করে ডাইনামিক অ্যাকশন তৈরি করা যায়
10. allowed_permissions ব্যবহার করে অ্যাকশনে পারমিশন কন্ট্রোল করা যায়
11. এরর হ্যান্ডলিং এবং ট্রানজেকশন ব্যবহার করা উচিত
12. বড় ডেটাবেসে চাঙ্ক-ভিত্তিক প্রসেসিং করা উচিত

---

১১৫.১০ সাধারণ ভুল (Common Mistakes)

⚠️ 1. queryset.update() ভুলে যাওয়া:

```python
# ভুল — প্রতিটি অবজেক্ট সেভ (ধীর)
for obj in queryset:
    obj.status = 'published'
    obj.save()

# সঠিক — bulk update (দ্রুত)
queryset.update(status='published')
```

⚠️ 2. short_description না দেওয়া:

```python
# ভুল — অ্যাকশনের নাম ফাংশনের নাম হবে
def my_action(modeladmin, request, queryset):
    pass

# সঠিক
def my_action(modeladmin, request, queryset):
    pass
my_action.short_description = "My Action"
```

⚠️ 3. return না করা:

```python
# ভুল — কিছু রিটার্ন করলে ইন্টারমিডিয়েট পেজ কাজ করবে না
def my_action(modeladmin, request, queryset):
    if 'apply' in request.POST:
        # ❌ কিছু রিটার্ন করা হয়নি

# সঠিক
def my_action(modeladmin, request, queryset):
    if 'apply' in request.POST:
        return HttpResponse(...)
    return render(request, 'admin/page.html')
```

⚠️ 4. এরর হ্যান্ডলিং না করা:

```python
# ভুল — এরর হলে ক্র্যাশ
def delete_all(modeladmin, request, queryset):
    queryset.delete()

# সঠিক — এরর হ্যান্ডলিং সহ
def delete_all(modeladmin, request, queryset):
    try:
        queryset.delete()
    except Exception as e:
        modeladmin.message_user(request, f"Error: {e}", level='ERROR')
```

⚠️ 5. permission চেক না করা:

```python
# ভুল — সবাই অ্যাকশন ব্যবহার করতে পারে
def sensitive_action(modeladmin, request, queryset):
    # ডেটা ডিলিট
    queryset.delete()

# সঠিক — পারমিশন চেক
def sensitive_action(modeladmin, request, queryset):
    if not request.user.is_superuser:
        modeladmin.message_user(request, "Permission denied", level='ERROR')
        return
    queryset.delete()
```

---

১১৫.১১ পেশাদার টিপস (Professional Tips)

💡 1. অ্যাকশনে progress bar দেখান:

```python
def long_running_action(modeladmin, request, queryset):
    total = queryset.count()
    for i, obj in enumerate(queryset):
        # process obj
        if i % 10 == 0:
            modeladmin.message_user(request, f"Progress: {i}/{total}")
```

💡 2. অ্যাকশন লগ করুন:

```python
import logging
logger = logging.getLogger(__name__)

def logged_action(modeladmin, request, queryset):
    count = queryset.count()
    queryset.update(status='published')
    logger.info(f"User {request.user.username} published {count} posts.")
```

💡 3. অ্যাকশনে bulk_create ব্যবহার:

```python
def duplicate_posts(modeladmin, request, queryset):
    new_posts = []
    for post in queryset:
        new_posts.append(Post(
            title=f"{post.title} (Copy)",
            content=post.content,
            status='draft',
        ))
    Post.objects.bulk_create(new_posts)
```

💡 4. অ্যাকশনে select_related ব্যবহার:

```python
def action_with_select_related(modeladmin, request, queryset):
    # queryset ইতিমধ্যে select_related লোড করা
    for obj in queryset.select_related('author', 'category'):
        # ফরেনকি ডেটা আগে থেকে লোড করা আছে
        print(obj.author.username)
```

💡 5. অ্যাকশনে কাস্টম বাটন স্টাইল:

```python
def action_with_css(modeladmin, request, queryset):
    # CSS ক্লাস ব্যবহার
    pass
action_with_css.short_description = "Custom Action"
action_with_css.attrs = {'style': 'background: #4CAF50; color: white;'}
```

---

১৫.১২ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ অ্যাকশন ব্যবহার:

```python
# Skillion/courses/admin.py
from django.contrib import admin
from django.contrib import messages
from django.http import HttpResponse
import csv
from .models import Course, Enrollment, Certificate

def publish_courses(modeladmin, request, queryset):
    """নির্বাচিত কোর্স প্রকাশ করা"""
    count = 0
    for course in queryset:
        if course.status == 'draft':
            course.status = 'published'
            course.published_at = timezone.now()
            course.save()
            count += 1
    modeladmin.message_user(request, f"{count} courses published.")
publish_courses.short_description = "Publish selected courses"

def unpublish_courses(modeladmin, request, queryset):
    """নির্বাচিত কোর্স আনপাবলিশ করা"""
    count = queryset.update(status='draft', published_at=None)
    modeladmin.message_user(request, f"{count} courses unpublished.")
unpublish_courses.short_description = "Unpublish selected courses"

def feature_courses(modeladmin, request, queryset):
    """নির্বাচিত কোর্স ফিচার্ড করা"""
    count = queryset.update(is_featured=True)
    modeladmin.message_user(request, f"{count} courses featured.")
feature_courses.short_description = "Feature selected courses"

def unfeature_courses(modeladmin, request, queryset):
    """নির্বাচিত কোর্স আনফিচার্ড করা"""
    count = queryset.update(is_featured=False)
    modeladmin.message_user(request, f"{count} courses unfeatured.")
unfeature_courses.short_description = "Unfeature selected courses"

def export_courses_csv(modeladmin, request, queryset):
    """নির্বাচিত কোর্স CSV এক্সপোর্ট"""
    response = HttpResponse(content_type='text/csv')
    response['Content-Disposition'] = 'attachment; filename="courses_export.csv"'
    
    writer = csv.writer(response)
    writer.writerow(['ID', 'Title', 'Teacher', 'Price', 'Status', 'Students', 'Created At'])
    
    for course in queryset.select_related('teacher__user'):
        student_count = course.enrollments.filter(is_active=True).count()
        writer.writerow([
            course.id,
            course.title,
            course.teacher.user.username if course.teacher else '',
            course.price,
            course.status,
            student_count,
            course.created_at.strftime('%Y-%m-%d'),
        ])
    
    return response
export_courses_csv.short_description = "Export selected courses as CSV"

def send_reminder_to_students(modeladmin, request, queryset):
    """নির্বাচিত কোর্সের শিক্ষার্থীদের রিমাইন্ডার ইমেইল"""
    from django.core.mail import send_mass_mail
    
    emails = []
    for course in queryset:
        enrollments = course.enrollments.filter(is_active=True)
        for enrollment in enrollments:
            if enrollment.student.user.email:
                emails.append((
                    f"Reminder: {course.title}",
                    f"Dear {enrollment.student.user.username},\n\nThis is a reminder about your course: {course.title}",
                    'noreply@skillion.com',
                    [enrollment.student.user.email]
                ))
    
    if emails:
        send_mass_mail(emails, fail_silently=False)
        modeladmin.message_user(request, f"Reminder sent to {len(emails)} students.")
    else:
        modeladmin.message_user(request, "No students found.", level='WARNING')
send_reminder_to_students.short_description = "Send reminder to students"

def duplicate_course(modeladmin, request, queryset):
    """নির্বাচিত কোর্স ডুপ্লিকেট"""
    new_courses = []
    for course in queryset:
        new_course = Course(
            title=f"{course.title} (Copy)",
            description=course.description,
            price=course.price,
            teacher=course.teacher,
            status='draft',
        )
        new_courses.append(new_course)
    
    created = Course.objects.bulk_create(new_courses)
    modeladmin.message_user(request, f"{len(created)} courses duplicated.")
duplicate_course.short_description = "Duplicate selected courses"

def bulk_update_price(modeladmin, request, queryset):
    """নির্বাচিত কোর্সের দাম বাল্ক আপডেট"""
    if 'apply' in request.POST:
        percentage = float(request.POST.get('percentage', 10))
        increase = request.POST.get('increase', True)
        
        if increase:
            for course in queryset:
                course.price = course.price * (1 + percentage / 100)
                course.save()
            modeladmin.message_user(request, f"Prices increased by {percentage}%.")
        else:
            for course in queryset:
                course.price = course.price * (1 - percentage / 100)
                course.save()
            modeladmin.message_user(request, f"Prices decreased by {percentage}%.")
        
        return
    else:
        # ইন্টারমিডিয়েট পেজ
        from django.shortcuts import render
        return render(request, 'admin/bulk_price_update.html', {
            'courses': queryset,
            'count': queryset.count(),
        })
bulk_update_price.short_description = "Bulk update price"

class CourseAdmin(admin.ModelAdmin):
    list_display = ('title', 'teacher', 'price', 'status', 'is_featured')
    list_filter = ('status', 'is_featured', 'teacher')
    search_fields = ('title', 'description')
    
    # অ্যাকশন রেজিস্টার
    actions = [
        publish_courses,
        unpublish_courses,
        feature_courses,
        unfeature_courses,
        export_courses_csv,
        send_reminder_to_students,
        duplicate_course,
        bulk_update_price,
    ]
    
    actions_on_top = True
    actions_on_bottom = True
    
    def get_actions(self, request):
        """ইউজার-ভিত্তিক ডাইনামিক অ্যাকশন"""
        actions = super().get_actions(request)
        
        # টিচারদের জন্য কিছু অ্যাকশন লিমিটেড
        if request.user.groups.filter(name='Teacher').exists():
            # ডিলিট অ্যাকশন সরান
            if 'delete_selected' in actions:
                del actions['delete_selected']
            # পাবলিশ অ্যাকশন সরান
            if 'publish_courses' in actions:
                del actions['publish_courses']
        
        # সুপার ইউজারদের জন্য অতিরিক্ত অ্যাকশন
        if request.user.is_superuser:
            actions['export_all'] = (export_all_courses, 'export_all', 'Export all courses')
        
        return actions

def export_all_courses(modeladmin, request, queryset):
    """সব কোর্স এক্সপোর্ট (শুধু সুপার ইউজার)"""
    return export_courses_csv(modeladmin, request, Course.objects.all())
export_all_courses.short_description = "Export all courses"
```

Skillion/enrollments/admin.py:

```python
from django.contrib import admin
from .models import Enrollment

def complete_enrollments(modeladmin, request, queryset):
    """নির্বাচিত এনরোলমেন্ট কমপ্লিট করা"""
    count = queryset.update(is_completed=True, completed_at=timezone.now())
    modeladmin.message_user(request, f"{count} enrollments completed.")
complete_enrollments.short_description = "Mark as completed"

def drop_enrollments(modeladmin, request, queryset):
    """নির্বাচিত এনরোলমেন্ট ড্রপ করা"""
    count = queryset.update(is_active=False, dropped_at=timezone.now())
    modeladmin.message_user(request, f"{count} enrollments dropped.")
drop_enrollments.short_description = "Drop selected enrollments"

def send_certificate(modeladmin, request, queryset):
    """নির্বাচিত এনরোলমেন্টের জন্য সার্টিফিকেট তৈরি"""
    from .models import Certificate
    created = 0
    for enrollment in queryset:
        if enrollment.is_completed and not Certificate.objects.filter(enrollment=enrollment).exists():
            Certificate.objects.create(
                enrollment=enrollment,
                student=enrollment.student,
                course=enrollment.course,
            )
            created += 1
    modeladmin.message_user(request, f"{created} certificates created.")
send_certificate.short_description = "Generate certificates"

class EnrollmentAdmin(admin.ModelAdmin):
    list_display = ('student', 'course', 'progress', 'is_completed')
    list_filter = ('is_completed', 'is_active')
    search_fields = ('student__user__username', 'course__title')
    
    actions = [complete_enrollments, drop_enrollments, send_certificate]
```

---

১১৫.১৩ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: অ্যাডমিন অ্যাকশন কী এবং কেন ব্যবহার করবেন?
উত্তর: অ্যাডমিন অ্যাকশন হলো Django অ্যাডমিনের একটি ফিচার যা ব্যবহারকারীদের চেঞ্জলিস্ট পৃষ্ঠায় এক বা একাধিক রেকর্ড নির্বাচন করে তাদের উপর বাল্ক অপারেশন করতে দেয়। এটি ব্যবহার করলে সময় সাশ্রয় হয়, ডেটা ম্যানেজমেন্ট সহজ হয়, এবং নিয়মিত কাজগুলো অটোমেটেড করা যায়।

🎯 2. প্রশ্ন: অ্যাকশন ফাংশনের তিনটি প্যারামিটার কী কী?
উত্তর:

· modeladmin — বর্তমান ModelAdmin ইনস্ট্যান্স (যেমন: PostAdmin)
· request — HTTPRequest অবজেক্ট (ইউজারের তথ্য, সেশন ইত্যাদি)
· queryset — নির্বাচিত রেকর্ডগুলোর QuerySet

🎯 3. প্রশ্ন: অ্যাকশনে কীভাবে ইউজারকে মেসেজ দেখাবেন?
উত্তর: modeladmin.message_user() মেথড ব্যবহার করে। যেমন:

```python
modeladmin.message_user(request, "Success message")
```

এবং level প্যারামিটার ব্যবহার করে মেসেজের লেভেল নির্ধারণ করা যায় (INFO, SUCCESS, WARNING, ERROR)।

🎯 4. প্রশ্ন: অ্যাকশনে ইন্টারমিডিয়েট পেজ কীভাবে ব্যবহার করবেন?
উত্তর: অ্যাকশন ফাংশনে POST চেক করে। GET রিকোয়েস্টে টেমপ্লেট রেন্ডার করে, POST রিকোয়েস্টে ডেটা প্রসেস করে। ফর্মে action নামের হিডেন ফিল্ড ব্যবহার করে অ্যাকশন নাম পাঠাতে হয়।

🎯 5. প্রশ্ন: bulk_update() এবং update()-এর মধ্যে পার্থক্য কী?
উত্তর: update() সরাসরি SQL UPDATE চালায়, খুব দ্রুত কিন্তু model.save() ট্রিগার হয় না (pre_save/post_save সিগন্যাল কাজ করে না)। bulk_update() Python লেভেলে আপডেট করে, model.save() ট্রিগার হয়, কিন্তু একাধিক অবজেক্ট আপডেটের জন্য দ্রুত। সাধারণত update() বেশি দ্রুত।

🎯 6. প্রশ্ন: get_actions() ওভাররাইড করে কী কী করা যায়?
উত্তর:

· ইউজারের রোল অনুযায়ী ডাইনামিক অ্যাকশন দেখানো
· কিছু অ্যাকশন সরিয়ে ফেলা (যেমন: ডিলিট অ্যাকশন)
· পারমিশন ভিত্তিক অ্যাকশন যোগ/সরানো
· কুয়েরি প্যারামিটার অনুযায়ী অ্যাকশন পরিবর্তন

🎯 7. প্রশ্ন: অ্যাকশনে কীভাবে এরর হ্যান্ডলিং করবেন?
উত্তর: try-except ব্যবহার করে। IntegrityError, ValidationError, Exception ধরা যায়। transaction.atomic() ব্যবহার করে ট্রানজেকশন রোলব্যাক করা যায়। এরর হলে message_user() দিয়ে ইউজারকে জানানো যায়।

🎯 8. প্রশ্ন: ডিফল্ট ডিলিট অ্যাকশন কীভাবে কাস্টমাইজ করবেন?
উত্তর: delete_selected ফাংশন ওভাররাইড করে বা নতুন অ্যাকশন তৈরি করে। যেমন: ডিলিটের আগে চেক করা, রিলেটেড ডেটা ক্লিনআপ করা, লগিং করা ইত্যাদি। actions লিস্টে কাস্টম ডিলিট অ্যাকশন যোগ করতে হবে।

🎯 9. প্রশ্ন: অ্যাকশনে পারমিশন কীভাবে কন্ট্রোল করবেন?
উত্তর:

· allowed_permissions অ্যাট্রিবিউট ব্যবহার করে: allowed_permissions = ('delete',)
· get_actions() ওভাররাইড করে: ইউজারের রোল চেক করে অ্যাকশন যোগ/সরানো
· অ্যাকশন ফাংশনের ভিতরে চেক: if not request.user.is_superuser: return

🎯 10. প্রশ্ন: Skillion প্রজেক্টে আপনি কী কী অ্যাকশন ব্যবহার করবেন?
উত্তর:

· Course: Publish, Unpublish, Feature, Unfeature, Export CSV, Duplicate, Bulk Price Update
· Enrollment: Complete, Drop, Generate Certificate, Send Reminder
· Payment: Mark as Completed, Refund, Export
· Student: Activate, Deactivate, Send Welcome Email
· Certificate: Regenerate, Email Certificate

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৫ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১৫ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১৬-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই