━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৮: অ্যাডমিন পারমিশন এবং নিরাপত্তা (Admin Permissions and Security)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা অ্যাডমিন টেমপ্লেট কাস্টমাইজেশন সম্পর্কে শিখেছি। এই অধ্যায়ে আমরা অ্যাডমিনের সবচেয়ে গুরুত্বপূর্ণ দিক — পারমিশন এবং নিরাপত্তা — নিয়ে বিস্তারিত আলোচনা করব। Django অ্যাডমিন একটি শক্তিশালী টুল, কিন্তু সঠিক পারমিশন এবং নিরাপত্তা কনফিগারেশন না করলে এটি একটি নিরাপত্তা ঝুঁকি তৈরি করতে পারে। এই অধ্যায়ে আমরা অ্যাডমিন অ্যাক্সেস কন্ট্রোল, ইউজার পারমিশন, গ্রুপ ম্যানেজমেন্ট, এবং বিভিন্ন নিরাপত্তা অনুশীলন শিখব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Django পারমিশন সিস্টেমের ওভারভিউ
• ডিফল্ট মডেল পারমিশন (add, change, delete, view)
• কাস্টম পারমিশন তৈরি করা
• ইউজার এবং গ্রুপ পারমিশন ম্যানেজমেন্ট
• অ্যাডমিনে পারমিশন চেক করা
• ModelAdmin-এ has_*_permission() মেথড
• get_queryset() দিয়ে ডেটা ফিল্টারিং
• অ্যাডমিন অ্যাক্সেস লিমিটেশন
• CSRF সুরক্ষা
• SQL ইনজেকশন প্রতিরোধ
• XSS প্রতিরোধ
• অ্যাডমিন URL সুরক্ষা
• অ্যাডমিন লগিং এবং অডিট ট্রেইল
• অ্যাডমিন রেট লিমিটিং
• অ্যাডমিন সেশন নিরাপত্তা
• অ্যাডমিন ডিলিট প্রোটেকশন
• অ্যাডমিন ব্যাকআপ এবং রিকভারি
• Skillion প্রজেক্টে পারমিশন ইমপ্লিমেন্টেশন

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১৮.১ Django পারমিশন সিস্টেমের ওভারভিউ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.১.১ পারমিশন কী এবং কেন প্রয়োজন?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পারমিশন (Permission) হলো Django-এর একটি বিল্ট-ইন ফিচার যা নির্ধারণ করে কোন ইউজার কোন কাজ করতে পারবেন। Django-এর পারমিশন সিস্টেম django.contrib.auth অ্যাপের অংশ এবং এটি মডেল-ভিত্তিক (model-based) পারমিশন প্রদান করে।

পারমিশনের গুরুত্ব:
১. নিরাপত্তা: অননুমোদিত অ্যাক্সেস প্রতিরোধ করে
২. নিয়ন্ত্রণ: বিভিন্ন ইউজারের জন্য বিভিন্ন লেভেলের অ্যাক্সেস দেওয়া যায়
৩. অডিট: কে কী করছে তা ট্র্যাক করা যায়
৪. ওয়ার্কফ্লো: বিভিন্ন রোলের জন্য বিভিন্ন কাজের অনুমতি দেওয়া যায়
৫. ডেটা সুরক্ষা: সংবেদনশীল ডেটা শুধুমাত্র অনুমোদিত ইউজার দেখতে পারে

Django Source Code থেকে:

```python
# django/contrib/auth/models.py

class Permission(models.Model):
    """
    The permissions system provides a way to assign permissions
    to specific users and groups of users.
    """
    name = models.CharField(_('name'), max_length=255)
    content_type = models.ForeignKey(
        ContentType,
        models.CASCADE,
        verbose_name=_('content type'),
    )
    codename = models.CharField(_('codename'), max_length=100)
    
    class Meta:
        unique_together = [['content_type', 'codename']]
        ordering = ['content_type__app_label', 'content_type__model', 'codename']
    
    def __str__(self):
        return "%s | %s" % (self.content_type, self.name)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.১.২ ডিফল্ট মডেল পারমিশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django প্রতিটি মডেলের জন্য স্বয়ংক্রিয়ভাবে ৪টি ডিফল্ট পারমিশন তৈরি করে:

পারমিশন কোডনেম বর্ণনা ব্যবহার
add_modelname নতুন অবজেক্ট তৈরি ইউজার নতুন ডেটা যোগ করতে পারে
change_modelname বিদ্যমান অবজেক্ট এডিট ইউজার ডেটা পরিবর্তন করতে পারে
delete_modelname অবজেক্ট ডিলিট ইউজার ডেটা মুছতে পারে
view_modelname অবজেক্ট দেখুন (Django 2.1+) ইউজার ডেটা দেখতে পারে

উদাহরণ: Post মডেলের জন্য পারমিশন:

· blog.add_post — নতুন পোস্ট তৈরি
· blog.change_post — পোস্ট এডিট
· blog.delete_post — পোস্ট ডিলিট
· blog.view_post — পোস্ট দেখুন

```python
# পারমিশন চেক করার উদাহরণ
from django.contrib.auth.models import Permission
from django.contrib.contenttypes.models import ContentType
from blog.models import Post

# ১. ইউজারের পারমিশন চেক
if user.has_perm('blog.add_post'):
    # ইউজার নতুন পোস্ট তৈরি করতে পারে
    pass

# ২. গ্রুপের পারমিশন চেক
if user.groups.filter(name='Editors').exists():
    # ইউজার Editors গ্রুপের সদস্য
    pass

# ৩. পারমিশন অবজেক্ট পাওয়া
content_type = ContentType.objects.get_for_model(Post)
permission = Permission.objects.get(
    content_type=content_type,
    codename='add_post'
)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.১.৩ কাস্টম পারমিশন তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ডিফল্ট ৪টি পারমিশনের বাইরে আপনার নিজের কাস্টম পারমিশন তৈরি করতে পারেন:

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    status = models.CharField(max_length=20, choices=STATUS_CHOICES)
    
    class Meta:
        permissions = [
            # কাস্টম পারমিশন
            ("can_publish_post", "Can publish posts"),
            ("can_archive_post", "Can archive posts"),
            ("can_feature_post", "Can feature posts"),
            ("can_view_analytics", "Can view post analytics"),
            ("can_export_posts", "Can export posts"),
            ("can_manage_comments", "Can manage comments on posts"),
        ]
```

মাইগ্রেশন তৈরি এবং প্রয়োগ:

```bash
python manage.py makemigrations
python manage.py migrate
```

কাস্টম পারমিশন ব্যবহার:

```python
# admin.py
class PostAdmin(admin.ModelAdmin):
    # কাস্টম পারমিশন চেক
    def has_publish_permission(self, request, obj=None):
        return request.user.has_perm('blog.can_publish_post')
    
    def has_archive_permission(self, request, obj=None):
        return request.user.has_perm('blog.can_archive_post')
```

---

১১৮.২ ইউজার এবং গ্রুপ পারমিশন ম্যানেজমেন্ট

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.২.১ অ্যাডমিনে পারমিশন অ্যাসাইন করা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অ্যাডমিন প্যানেলে ইউজার পারমিশন সেট করা:

```python
# admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin, GroupAdmin
from django.contrib.auth.models import User, Group

# কাস্টম UserAdmin
class CustomUserAdmin(UserAdmin):
    list_display = ('username', 'email', 'first_name', 'last_name', 'is_staff', 'is_superuser')
    list_filter = ('is_staff', 'is_superuser', 'is_active', 'groups')
    search_fields = ('username', 'email', 'first_name', 'last_name')
    ordering = ('-date_joined',)
    
    fieldsets = UserAdmin.fieldsets + (
        ('Skillion Permissions', {
            'fields': ('user_permissions',),
            'classes': ('collapse',),
            'description': 'Additional permissions for this user.',
        }),
    )

# কাস্টম GroupAdmin
class CustomGroupAdmin(GroupAdmin):
    list_display = ('name', 'permission_count')
    search_fields = ('name',)
    
    def permission_count(self, obj):
        return obj.permissions.count()
    permission_count.short_description = 'Permissions'

# রেজিস্টার
admin.site.unregister(User)
admin.site.unregister(Group)
admin.site.register(User, CustomUserAdmin)
admin.site.register(Group, CustomGroupAdmin)
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-3: ইমপোর্ট
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin, GroupAdmin
from django.contrib.auth.models import User, Group
```

· উদ্দেশ্য: Django-এর ডিফল্ট UserAdmin এবং GroupAdmin কাস্টমাইজ করার জন্য
· User: ডিফল্ট ইউজার মডেল
· Group: ডিফল্ট গ্রুপ মডেল

Line 5-18: CustomUserAdmin
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CustomUserAdmin(UserAdmin):
    list_display = ('username', 'email', 'first_name', 'last_name', 'is_staff', 'is_superuser')
```

· উদ্দেশ্য: ইউজার লিস্টে কাস্টম কলাম দেখানো
· is_staff: অ্যাডমিন অ্যাক্সেস আছে কিনা
· is_superuser: সব পারমিশন আছে কিনা

```python
    fieldsets = UserAdmin.fieldsets + (
        ('Skillion Permissions', {
            'fields': ('user_permissions',),
            'classes': ('collapse',),
            'description': 'Additional permissions for this user.',
        }),
    )
```

· উদ্দেশ্য: ইউজার এডিট ফর্মে কাস্টম সেকশন যোগ করা
· user_permissions: ইউজারের অতিরিক্ত পারমিশন
· classes=('collapse',): Collapsible সেকশন

Line 20-27: CustomGroupAdmin
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CustomGroupAdmin(GroupAdmin):
    list_display = ('name', 'permission_count')
    
    def permission_count(self, obj):
        return obj.permissions.count()
    permission_count.short_description = 'Permissions'
```

· উদ্দেশ্য: গ্রুপ লিস্টে পারমিশন সংখ্যা দেখানো
· permission_count: কাস্টম কলাম

Line 29-31: রেজিস্টার
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
admin.site.unregister(User)
admin.site.unregister(Group)
admin.site.register(User, CustomUserAdmin)
admin.site.register(Group, CustomGroupAdmin)
```

· unregister(): ডিফল্ট অ্যাডমিন রেজিস্ট্রেশন সরানো
· register(): কাস্টম অ্যাডমিন রেজিস্ট্রেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.২.২ গ্রুপ এবং পারমিশন তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# management/commands/create_groups.py
from django.core.management.base import BaseCommand
from django.contrib.auth.models import Group, Permission
from django.contrib.contenttypes.models import ContentType
from django.apps import apps

class Command(BaseCommand):
    help = 'Create default groups and permissions for Skillion'

    def handle(self, *args, **kwargs):
        # ১. গ্রুপ তৈরি
        groups = {
            'Super Admin': {
                'permissions': [],  # সব পারমিশন
                'description': 'Full system access'
            },
            'Admin': {
                'permissions': ['add', 'change', 'delete', 'view'],
                'description': 'Administrative access'
            },
            'Teacher': {
                'permissions': ['add', 'change', 'view'],
                'description': 'Teacher access'
            },
            'Student': {
                'permissions': ['view'],
                'description': 'Student access'
            },
            'Editor': {
                'permissions': ['add', 'change', 'view'],
                'description': 'Content editor access'
            },
            'Viewer': {
                'permissions': ['view'],
                'description': 'Read-only access'
            },
        }

        # ২. প্রতিটি গ্রুপ তৈরি
        for group_name, group_data in groups.items():
            group, created = Group.objects.get_or_create(name=group_name)
            
            if created:
                self.stdout.write(f'Created group: {group_name}')
            
            # ৩. পারমিশন অ্যাসাইন
            if group_data['permissions']:
                self.assign_permissions(group, group_data['permissions'])
            
            self.stdout.write(f'Group {group_name} configured successfully')

    def assign_permissions(self, group, permission_types):
        """গ্রুপে পারমিশন অ্যাসাইন করা"""
        # সব মডেলের জন্য পারমিশন
        for model in apps.get_models():
            content_type = ContentType.objects.get_for_model(model)
            
            for perm_type in permission_types:
                codename = f"{perm_type}_{model._meta.model_name}"
                try:
                    permission = Permission.objects.get(
                        content_type=content_type,
                        codename=codename
                    )
                    group.permissions.add(permission)
                except Permission.DoesNotExist:
                    # কাস্টম পারমিশন চেক
                    if model._meta.permissions:
                        for perm in model._meta.permissions:
                            if perm[0] == codename:
                                permission = Permission.objects.get(
                                    content_type=content_type,
                                    codename=codename
                                )
                                group.permissions.add(permission)
                    continue
```

ব্যবহার:

```bash
python manage.py create_groups
```

---

১১৮.৩ ModelAdmin-এ পারমিশন কন্ট্রোল

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৩.১ has_*_permission() মেথড

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ModelAdmin-এ ৪টি প্রধান পারমিশন মেথড ওভাররাইড করা যায়:

```python
from django.contrib import admin
from .models import Post

class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'status', 'created_at')
    list_filter = ('status', 'author')
    search_fields = ('title', 'content')
    
    # ১. ভিউ পারমিশন
    def has_view_permission(self, request, obj=None):
        """
        ইউজার ডেটা দেখতে পারে কিনা
        """
        # সুপার ইউজার সব দেখতে পারে
        if request.user.is_superuser:
            return True
        
        # লগইন করা ইউজার দেখতে পারে
        if request.user.is_authenticated:
            return True
        
        return False
    
    # ২. অ্যাড পারমিশন
    def has_add_permission(self, request):
        """
        ইউজার নতুন ডেটা যোগ করতে পারে কিনা
        """
        # শুধু স্টাফ ইউজাররা যোগ করতে পারে
        return request.user.is_staff and request.user.has_perm('blog.add_post')
    
    # ৩. চেঞ্জ পারমিশন
    def has_change_permission(self, request, obj=None):
        """
        ইউজার ডেটা এডিট করতে পারে কিনা
        """
        # সুপার ইউজার সব এডিট করতে পারে
        if request.user.is_superuser:
            return True
        
        # ইউজার শুধু নিজের পোস্ট এডিট করতে পারে
        if obj and obj.author == request.user:
            return True
        
        # ইউজারের চেঞ্জ পারমিশন আছে কিনা
        return request.user.has_perm('blog.change_post')
    
    # ৪. ডিলিট পারমিশন
    def has_delete_permission(self, request, obj=None):
        """
        ইউজার ডেটা ডিলিট করতে পারে কিনা
        """
        # শুধু সুপার ইউজার ডিলিট করতে পারে
        if request.user.is_superuser:
            return True
        
        # ইউজার শুধু নিজের ড্রাফট ডিলিট করতে পারে
        if obj and obj.author == request.user and obj.status == 'draft':
            return True
        
        return False
```

লাইন বাই লাইন ব্যাখ্যা:

Line 8-17: has_view_permission()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def has_view_permission(self, request, obj=None):
    if request.user.is_superuser:
        return True
    if request.user.is_authenticated:
        return True
    return False
```

· উদ্দেশ্য: ইউজার ডেটা দেখতে পারে কিনা
· obj=None: যদি obj দেওয়া থাকে, নির্দিষ্ট অবজেক্টের জন্য চেক
· is_superuser: সুপার ইউজার সব দেখতে পারে
· is_authenticated: লগইন করা ইউজার দেখতে পারে

Line 19-25: has_add_permission()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def has_add_permission(self, request):
    return request.user.is_staff and request.user.has_perm('blog.add_post')
```

· উদ্দেশ্য: ইউজার নতুন ডেটা যোগ করতে পারে কিনা
· is_staff: অ্যাডমিন অ্যাক্সেস আছে কিনা
· has_perm(): নির্দিষ্ট পারমিশন আছে কিনা

Line 27-39: has_change_permission()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def has_change_permission(self, request, obj=None):
    if request.user.is_superuser:
        return True
    if obj and obj.author == request.user:
        return True
    return request.user.has_perm('blog.change_post')
```

· উদ্দেশ্য: ইউজার ডেটা এডিট করতে পারে কিনা
· obj: নির্দিষ্ট অবজেক্টের জন্য চেক
· obj.author == request.user: ইউজার শুধু নিজের ডেটা এডিট করতে পারে

Line 41-50: has_delete_permission()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def has_delete_permission(self, request, obj=None):
    if request.user.is_superuser:
        return True
    if obj and obj.author == request.user and obj.status == 'draft':
        return True
    return False
```

· উদ্দেশ্য: ইউজার ডেটা ডিলিট করতে পারে কিনা
· obj.status == 'draft': শুধু ড্রাফট ডিলিট করা যায়

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৩.২ get_queryset() দিয়ে ডেটা ফিল্টারিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

get_queryset() ওভাররাইড করে ইউজারভিত্তিক ডেটা ফিল্টার করা যায়:

```python
class PostAdmin(admin.ModelAdmin):
    list_display = ('title', 'author', 'status', 'created_at')
    
    def get_queryset(self, request):
        """
        ইউজারভিত্তিক ডেটা ফিল্টার
        """
        qs = super().get_queryset(request)
        
        # সুপার ইউজার সব ডেটা দেখে
        if request.user.is_superuser:
            return qs
        
        # স্টাফ ইউজার সব ডেটা দেখে কিন্তু শুধু নিজের ডেটা এডিট করতে পারে
        if request.user.is_staff:
            return qs
        
        # সাধারণ ইউজার শুধু নিজের ডেটা দেখে
        return qs.filter(author=request.user)
    
    def get_queryset_with_permissions(self, request):
        """
        পারমিশনভিত্তিক ডেটা ফিল্টার
        """
        qs = super().get_queryset(request)
        
        # view পারমিশন চেক
        if not request.user.has_perm('blog.view_post'):
            return qs.none()  # কোনো ডেটা দেখাবে না
        
        # change পারমিশন থাকলে সব ডেটা
        if request.user.has_perm('blog.change_post'):
            return qs
        
        # শুধু view পারমিশন থাকলে শুধু প্রকাশিত ডেটা
        return qs.filter(status='published')
```

---

১১৮.৪ অ্যাডমিন অ্যাক্সেস লিমিটেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৪.১ অ্যাডমিন URL সুরক্ষা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# urls.py
from django.contrib import admin
from django.urls import path
from django.contrib.auth.decorators import login_required, user_passes_test

# ১. শুধু স্টাফ ইউজারদের জন্য অ্যাডমিন
def staff_only(user):
    return user.is_staff

urlpatterns = [
    # অ্যাডমিন URL সুরক্ষিত
    path('admin/', admin.site.urls),
    
    # অথবা কাস্টম অ্যাডমিন URL
    path('secure-admin/', login_required(
        user_passes_test(staff_only)(admin.site.urls)
    )),
    
    # অথবা ডিফল্ট অ্যাডমিন URL পরিবর্তন
    # settings.py: ADMIN_URL = 'secure-admin/'
]

# settings.py
# ADMIN_URL = 'secure-admin/'  # কাস্টম অ্যাডমিন URL
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৪.২ IP-ভিত্তিক অ্যাক্সেস কন্ট্রোল

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# middleware.py
from django.http import HttpResponseForbidden

class AdminIPWhitelistMiddleware:
    """
    অ্যাডমিন অ্যাক্সেস শুধু নির্দিষ্ট IP থেকে অনুমোদন
    """
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        # শুধু অ্যাডমিন URL-এর জন্য চেক
        if request.path.startswith('/admin/'):
            # অনুমোদিত IP লিস্ট
            allowed_ips = [
                '127.0.0.1',      # লোকালহোস্ট
                '192.168.1.100',  # অফিস IP
                '10.0.0.50',      # VPN IP
            ]
            
            # ইউজারের IP
            user_ip = request.META.get('REMOTE_ADDR')
            
            # সুপার ইউজার সব জায়গা থেকে অ্যাক্সেস পাবে
            if request.user.is_superuser:
                return self.get_response(request)
            
            # IP চেক
            if user_ip not in allowed_ips:
                return HttpResponseForbidden("Access denied. Your IP is not authorized.")
        
        return self.get_response(request)

# settings.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'your_project.middleware.AdminIPWhitelistMiddleware',  # যোগ
    # ...
]
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৪.৩ অ্যাডমিন রেট লিমিটিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# middleware.py
from django.core.cache import cache
from django.http import HttpResponseTooManyRequests
from django.utils.timezone import now

class AdminRateLimitMiddleware:
    """
    অ্যাডমিন রিকোয়েস্ট রেট লিমিট
    """
    def __init__(self, get_response):
        self.get_response = get_response
        self.rate_limit = 60  # প্রতি মিনিটে সর্বোচ্চ ৬০টি রিকোয়েস্ট
    
    def __call__(self, request):
        if request.path.startswith('/admin/'):
            # ইউজার আইডি বা IP
            user_key = f"admin_rate_limit_{request.user.id or request.META.get('REMOTE_ADDR')}"
            
            # কাউন্ট
            count = cache.get(user_key, 0)
            
            if count >= self.rate_limit:
                return HttpResponseTooManyRequests(
                    "Too many requests. Please wait before trying again."
                )
            
            # কাউন্ট ইনক্রিমেন্ট
            cache.set(user_key, count + 1, 60)  # ৬০ সেকেন্ড এক্সপাইর
        
        return self.get_response(request)
```

---

১১৮.৫ অ্যাডমিন নিরাপত্তা অনুশীলন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৫.১ CSRF সুরক্ষা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# settings.py

# CSRF সুরক্ষা
CSRF_COOKIE_SECURE = True  # HTTPS-এ CSRF কুকি পাঠাবে
CSRF_COOKIE_HTTPONLY = True  # JavaScript থেকে CSRF কুকি অ্যাক্সেসযোগ্য নয়
CSRF_USE_SESSIONS = True  # CSRF টোকেন সেশনে সংরক্ষণ
CSRF_COOKIE_SAMESITE = 'Lax'  # CSRF কুকি সুরক্ষা
CSRF_TRUSTED_ORIGINS = [
    'https://skillion.com',
    'https://www.skillion.com',
]
```

```html
<!-- টেমপ্লেটে CSRF টোকেন -->
<form method="post">
    {% csrf_token %}
    <!-- ফর্ম ফিল্ড -->
</form>

<!-- AJAX রিকোয়েস্টে CSRF টোকেন -->
<script>
    function getCookie(name) {
        let cookieValue = null;
        if (document.cookie && document.cookie !== '') {
            const cookies = document.cookie.split(';');
            for (let i = 0; i < cookies.length; i++) {
                const cookie = cookies[i].trim();
                if (cookie.substring(0, name.length + 1) === (name + '=')) {
                    cookieValue = decodeURIComponent(cookie.substring(name.length + 1));
                    break;
                }
            }
        }
        return cookieValue;
    }
    
    const csrftoken = getCookie('csrftoken');
    
    fetch('/admin/api/endpoint/', {
        method: 'POST',
        headers: {
            'X-CSRFToken': csrftoken,
            'Content-Type': 'application/json',
        },
        body: JSON.stringify(data),
    });
</script>
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৫.২ XSS (Cross-Site Scripting) প্রতিরোধ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# ১. টেমপ্লেটে auto-escape ব্যবহার
# {% autoescape on %} — ডিফল্ট

# ২. |escape ফিল্টার
{{ user_input|escape }}
{{ user_input|escapejs }}

# ৩. Safe স্ট্রিং ব্যবহার না করা
# {% autoescape off %} ব্যবহার করবেন না

# ৪. format_html() ব্যবহার
from django.utils.html import format_html

class PostAdmin(admin.ModelAdmin):
    def safe_display(self, obj):
        # format_html auto-escape করে
        return format_html('<span style="color: {};">{}</span>', 
                          obj.color, 
                          obj.title)  # auto-escaped
    
    def unsafe_display(self, obj):
        # ❌ সরাসরি HTML — XSS ঝুঁকি
        return f'<span>{obj.user_input}</span>'
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৫.৩ SQL ইনজেকশন প্রতিরোধ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# ১. Django ORM ব্যবহার (স্বয়ংক্রিয়ভাবে সুরক্ষিত)
Post.objects.filter(title__icontains=user_input)  # ✅ সুরক্ষিত

# ২. Raw SQL ব্যবহার করলে প্যারামিটারাইজড কোয়েরি
from django.db import connection

def search_posts(search_term):
    with connection.cursor() as cursor:
        # ✅ প্যারামিটারাইজড কোয়েরি
        cursor.execute(
            "SELECT * FROM blog_post WHERE title LIKE %s",
            [f'%{search_term}%']
        )
        return cursor.fetchall()

# ৩. ❌ কখনই সরাসরি SQL স্ট্রিং কনক্যাটেনেট করবেন না
# cursor.execute(f"SELECT * FROM blog_post WHERE title LIKE '%{search_term}%'")  # ❌
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৫.৪ অ্যাডমিন সেশন নিরাপত্তা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# settings.py

# সেশন নিরাপত্তা
SESSION_COOKIE_SECURE = True  # HTTPS-এ সেশন কুকি
SESSION_COOKIE_HTTPONLY = True  # JavaScript থেকে অ্যাক্সেসযোগ্য নয়
SESSION_COOKIE_SAMESITE = 'Lax'  # সেশন কুকি সুরক্ষা
SESSION_SAVE_EVERY_REQUEST = True  # প্রতিটি রিকোয়েস্টে সেশন আপডেট
SESSION_EXPIRE_AT_BROWSER_CLOSE = True  # ব্রাউজার বন্ধ হলে সেশন শেষ
SESSION_COOKIE_AGE = 3600  # ১ ঘন্টা

# অ্যাডমিন সেশন কনফিগারেশন
ADMIN_SESSION_TIMEOUT = 30  # ৩০ মিনিট নিষ্ক্রিয় থাকলে লগআউট
```

```python
# middleware.py
from django.utils.timezone import now
from django.contrib.auth import logout

class AdminSessionTimeoutMiddleware:
    """
    অ্যাডমিন সেশন টাইমআউট
    """
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        if request.path.startswith('/admin/'):
            if request.user.is_authenticated:
                last_activity = request.session.get('last_activity')
                timeout = 30 * 60  # ৩০ মিনিট
                
                if last_activity:
                    elapsed = (now() - last_activity).total_seconds()
                    if elapsed > timeout:
                        logout(request)
                        return HttpResponseRedirect('/admin/login/')
                
                request.session['last_activity'] = now()
        
        return self.get_response(request)
```

---

১১৮.৬ অ্যাডমিন লগিং এবং অডিট ট্রেইল

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৬.১ অ্যাকশন লগিং

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# admin.py
from django.contrib import admin
from django.contrib.admin.models import LogEntry, ADDITION, CHANGE, DELETION
from django.contrib.contenttypes.models import ContentType
from django.utils.html import escape

class LoggingAdmin(admin.ModelAdmin):
    """
    অ্যাকশন লগিং সহ ModelAdmin
    """
    
    def log_addition(self, request, object, message):
        """নতুন অবজেক্ট তৈরি লগ"""
        LogEntry.objects.log_action(
            user_id=request.user.pk,
            content_type_id=ContentType.objects.get_for_model(object).pk,
            object_id=object.pk,
            object_repr=str(object),
            action_flag=ADDITION,
            change_message=message,
        )
    
    def log_change(self, request, object, message):
        """অবজেক্ট এডিট লগ"""
        LogEntry.objects.log_action(
            user_id=request.user.pk,
            content_type_id=ContentType.objects.get_for_model(object).pk,
            object_id=object.pk,
            object_repr=str(object),
            action_flag=CHANGE,
            change_message=message,
        )
    
    def log_deletion(self, request, object, object_repr):
        """অবজেক্ট ডিলিট লগ"""
        LogEntry.objects.log_action(
            user_id=request.user.pk,
            content_type_id=ContentType.objects.get_for_model(object).pk,
            object_id=object.pk,
            object_repr=object_repr,
            action_flag=DELETION,
            change_message='',
        )
    
    def save_model(self, request, obj, form, change):
        """সেভের সময় লগ"""
        if change:
            # এডিট লগ
            message = f"Changed {obj._meta.verbose_name}: {obj}"
            self.log_change(request, obj, message)
        else:
            # নতুন তৈরি লগ
            message = f"Added {obj._meta.verbose_name}: {obj}"
            self.log_addition(request, obj, message)
        super().save_model(request, obj, form, change)
    
    def delete_model(self, request, obj):
        """ডিলিটের সময় লগ"""
        object_repr = str(obj)
        self.log_deletion(request, obj, object_repr)
        super().delete_model(request, obj)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৬.২ কাস্টম অডিট লগ ভিউ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# admin.py
from django.contrib import admin
from django.contrib.admin.models import LogEntry
from django.utils.html import format_html

class LogEntryAdmin(admin.ModelAdmin):
    """
    লগ এন্ট্রি অ্যাডমিন ভিউ
    """
    list_display = (
        'action_time',
        'user_link',
        'content_type',
        'object_repr',
        'action_flag_display',
        'change_message_preview',
    )
    list_filter = (
        'action_time',
        'user',
        'content_type',
        'action_flag',
    )
    search_fields = (
        'object_repr',
        'change_message',
    )
    date_hierarchy = 'action_time'
    ordering = ('-action_time',)
    list_per_page = 50
    readonly_fields = ('action_time', 'user', 'content_type', 'object_repr', 'action_flag', 'change_message')
    
    def has_add_permission(self, request):
        """লগ যোগ করা যাবে না"""
        return False
    
    def has_change_permission(self, request, obj=None):
        """লগ পরিবর্তন করা যাবে না"""
        return False
    
    def has_delete_permission(self, request, obj=None):
        """শুধু সুপার ইউজার লগ ডিলিট করতে পারে"""
        return request.user.is_superuser
    
    def user_link(self, obj):
        """ইউজার লিংক"""
        if obj.user:
            return format_html(
                '<a href="/admin/auth/user/{}/">{}</a>',
                obj.user.id,
                obj.user.username
            )
        return '—'
    user_link.short_description = 'User'
    user_link.admin_order_field = 'user__username'
    
    def action_flag_display(self, obj):
        """অ্যাকশন ফ্ল্যাগ ডিসপ্লে"""
        flags = {
            1: '🟢 Added',
            2: '🟡 Changed',
            3: '🔴 Deleted',
        }
        return flags.get(obj.action_flag, 'Unknown')
    action_flag_display.short_description = 'Action'
    
    def change_message_preview(self, obj):
        """চেঞ্জ মেসেজ প্রিভিউ"""
        if len(obj.change_message) > 50:
            return obj.change_message[:50] + '...'
        return obj.change_message
    change_message_preview.short_description = 'Message'

# লগ এন্ট্রি রেজিস্টার
admin.site.register(LogEntry, LogEntryAdmin)
```

---

১১৮.৭ অ্যাডমিন ডিলিট প্রোটেকশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৭.১ সফট ডিলিট (Soft Delete)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# models.py
from django.db import models
from django.utils import timezone

class SoftDeleteManager(models.Manager):
    """ডিলিটেড না থাকা অবজেক্ট দেখায়"""
    def get_queryset(self):
        return super().get_queryset().filter(is_deleted=False)
    
    def all_with_deleted(self):
        """সব অবজেক্ট (ডিলিটেড সহ)"""
        return super().get_queryset()
    
    def deleted_only(self):
        """শুধু ডিলিটেড অবজেক্ট"""
        return super().get_queryset().filter(is_deleted=True)

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    objects = SoftDeleteManager()  # ডিফল্ট ম্যানেজার
    
    def soft_delete(self):
        """সফট ডিলিট"""
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def restore(self):
        """রিস্টোর"""
        self.is_deleted = False
        self.deleted_at = None
        self.save()
    
    class Meta:
        indexes = [
            models.Index(fields=['is_deleted']),
            models.Index(fields=['deleted_at']),
        ]
```

```python
# admin.py
from django.contrib import admin
from django.utils.html import format_html

class SoftDeleteAdmin(admin.ModelAdmin):
    """
    সফট ডিলিট সাপোর্ট সহ ModelAdmin
    """
    list_display = ('title', 'is_deleted_status', 'deleted_at', 'created_at')
    list_filter = ('is_deleted', 'created_at')
    search_fields = ('title', 'content')
    
    def get_queryset(self, request):
        """ডিলিটেড অবজেক্ট বাদ"""
        qs = super().get_queryset(request)
        if request.user.is_superuser:
            # সুপার ইউজার সব দেখে (ডিলিটেড সহ)
            return qs.all_with_deleted()
        return qs.filter(is_deleted=False)
    
    def is_deleted_status(self, obj):
        """ডিলিট স্ট্যাটাস ব্যাজ"""
        if obj.is_deleted:
            return format_html(
                '<span style="color: #e53e3e; font-weight: bold;">🗑️ Deleted</span>'
            )
        return format_html(
            '<span style="color: #48bb78; font-weight: bold;">✓ Active</span>'
        )
    is_deleted_status.short_description = 'Status'
    
    def delete_model(self, request, obj):
        """সফট ডিলিট"""
        obj.soft_delete()
        self.message_user(request, f'"{obj}" has been moved to trash.')
    
    def delete_queryset(self, request, queryset):
        """বাল্ক সফট ডিলিট"""
        count = 0
        for obj in queryset:
            obj.soft_delete()
            count += 1
        self.message_user(request, f'{count} items moved to trash.')
    
    actions = ['restore_items', 'permanently_delete_items']
    
    def restore_items(self, request, queryset):
        """ট্রাশ থেকে রিস্টোর"""
        count = 0
        for obj in queryset:
            obj.restore()
            count += 1
        self.message_user(request, f'{count} items restored from trash.')
    restore_items.short_description = 'Restore selected items from trash'
    
    def permanently_delete_items(self, request, queryset):
        """পার্মানেন্ট ডিলিট"""
        count = queryset.count()
        queryset.delete()
        self.message_user(request, f'{count} items permanently deleted.')
    permanently_delete_items.short_description = 'Permanently delete selected items'
```

---

১১৮.৮ অ্যাডমিন ব্যাকআপ এবং রিকভারি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৮.৮.১ অ্যাডমিন ডেটা ব্যাকআপ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# management/commands/backup_admin.py
from django.core.management.base import BaseCommand
from django.core.management import call_command
from django.utils import timezone
import os

class Command(BaseCommand):
    help = 'Backup admin data'

    def add_arguments(self, parser):
        parser.add_argument(
            '--path',
            type=str,
            help='Backup directory path',
            default='backups/',
        )
        parser.add_argument(
            '--apps',
            type=str,
            help='Apps to backup',
            default='auth,admin,contenttypes,sessions',
        )

    def handle(self, *args, **kwargs):
        backup_path = kwargs['path']
        apps = kwargs['apps'].split(',')
        
        # টাইমস্ট্যাম্প
        timestamp = timezone.now().strftime('%Y%m%d_%H%M%S')
        filename = f'admin_backup_{timestamp}.json'
        filepath = os.path.join(backup_path, filename)
        
        # ব্যাকআপ ডিরেক্টরি তৈরি
        os.makedirs(backup_path, exist_ok=True)
        
        # ডেটা ডাম্প
        call_command(
            'dumpdata',
            *apps,
            output=filepath,
            indent=2,
            natural_foreign=True,
            natural_primary=True,
        )
        
        self.stdout.write(
            self.style.SUCCESS(f'Admin data backed up to: {filepath}')
        )
```

```python
# management/commands/restore_admin.py
from django.core.management.base import BaseCommand
from django.core.management import call_command
import os

class Command(BaseCommand):
    help = 'Restore admin data from backup'

    def add_arguments(self, parser):
        parser.add_argument(
            'backup_file',
            type=str,
            help='Backup file to restore'
        )

    def handle(self, *args, **kwargs):
        backup_file = kwargs['backup_file']
        
        if not os.path.exists(backup_file):
            self.stdout.write(
                self.style.ERROR(f'Backup file not found: {backup_file}')
            )
            return
        
        # রিস্টোর
        call_command(
            'loaddata',
            backup_file,
            verbosity=1,
        )
        
        self.stdout.write(
            self.style.SUCCESS(f'Admin data restored from: {backup_file}')
        )
```

ব্যবহার:

```bash
# ব্যাকআপ
python manage.py backup_admin

# রিস্টোর
python manage.py restore_admin backups/admin_backup_20240101_120000.json
```

---

১১৮.৯ অনুশীলন (Exercises)

Exercise 1:
Post মডেলের জন্য কাস্টম পারমিশন তৈরি করুন: can_feature_post, can_pin_post, can_archive_post। তারপর অ্যাডমিনে এই পারমিশন চেক করে ফিচার দেখান।

Exercise 2:
একটি Teacher এবং Student গ্রুপ তৈরি করুন। Teacher গ্রুপের সদস্যরা শুধু নিজেদের কোর্স এডিট করতে পারে, Student গ্রুপের সদস্যরা শুধু দেখতে পারে।

Exercise 3:
অ্যাডমিনে লগইন করার চেষ্টা ৫ বার ব্যর্থ হলে ১৫ মিনিটের জন্য লক করুন।

Exercise 4:
অ্যাডমিনের সব অ্যাকশন লগ করুন এবং একটি কাস্টম অ্যাডমিন ভিউ তৈরি করুন যাতে সব লগ দেখা যায়।

Exercise 5:
Skillion প্রজেক্টের জন্য সফট ডিলিট ইমপ্লিমেন্ট করুন যাতে ডিলিট করা ডেটা ট্র্যাশে যায় এবং রিস্টোর করা যায়।

---

১১৮.১০ সারাংশ (Summary)

📝 অধ্যায় ১১৮-এর সারাংশ:

1. Django পারমিশন সিস্টেম মডেল-ভিত্তিক এবং ৪টি ডিফল্ট পারমিশন (add, change, delete, view) প্রদান করে
2. কাস্টম পারমিশন তৈরি করা যায় Meta.permissions ব্যবহার করে
3. UserAdmin এবং GroupAdmin কাস্টমাইজ করে পারমিশন ম্যানেজ করা যায়
4. has_*_permission() মেথড ওভাররাইড করে অ্যাডমিন অ্যাক্সেস কন্ট্রোল করা যায়
5. get_queryset() ব্যবহার করে ইউজারভিত্তিক ডেটা ফিল্টার করা যায়
6. CSRF সুরক্ষা ডিফল্টভাবে সক্রিয়, কিন্তু সঠিকভাবে কনফিগার করতে হবে
7. XSS প্রতিরোধে auto-escape এবং format_html() ব্যবহার করতে হবে
8. SQL ইনজেকশন প্রতিরোধে Django ORM ব্যবহার করতে হবে
9. অ্যাডমিন সেশন নিরাপত্তার জন্য SESSION_COOKIE_SECURE, HTTPONLY ব্যবহার করতে হবে
10. অ্যাকশন লগিং LogEntry ব্যবহার করে অডিট ট্রেইল রাখা যায়
11. সফট ডিলিট ব্যবহার করে ডেটা নিরাপদে সংরক্ষণ করা যায়
12. ব্যাকআপ এবং রিস্টোর কমান্ড তৈরি করে ডেটা সুরক্ষিত রাখা যায়

---

১১৮.১১ সাধারণ ভুল (Common Mistakes)

⚠️ 1. has_*_permission()-এ super() কল করতে ভুলে যাওয়া:

```python
# ভুল — super() কল করা হয়নি
def has_add_permission(self, request):
    return request.user.is_superuser

# সঠিক
def has_add_permission(self, request):
    if request.user.is_superuser:
        return True
    return super().has_add_permission(request)
```

⚠️ 2. পারমিশন চেক না করে অ্যাকশন যোগ করা:

```python
# ভুল — সকল ইউজার অ্যাকশন ব্যবহার করতে পারে
actions = [delete_all_posts]

# সঠিক — get_actions() এ পারমিশন চেক
def get_actions(self, request):
    actions = super().get_actions(request)
    if not request.user.is_superuser:
        del actions['delete_all_posts']
    return actions
```

⚠️ 3. get_queryset()-এ ডেটা ফিল্টার না করা:

```python
# ভুল — সকল ইউজার সব ডেটা দেখে
def get_queryset(self, request):
    return super().get_queryset(request)

# সঠিক — ইউজারভিত্তিক ফিল্টার
def get_queryset(self, request):
    qs = super().get_queryset(request)
    if not request.user.is_superuser:
        return qs.filter(author=request.user)
    return qs
```

⚠️ 4. CSRF টোকেন টেমপ্লেটে না দেওয়া:

```html
<!-- ভুল — CSRF টোকেন নেই -->
<form method="post">
    <input type="text" name="title">
</form>

<!-- সঠিক -->
<form method="post">
    {% csrf_token %}
    <input type="text" name="title">
</form>
```

⚠️ 5. সেশনের নিরাপত্তা সেটিংস না দেওয়া:

```python
# ভুল — সেশন নিরাপত্তা সেটিংস নেই
SESSION_COOKIE_SECURE = False

# সঠিক
SESSION_COOKIE_SECURE = True  # HTTPS
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = 'Lax'
```

---

১১৮.১২ পেশাদার টিপস (Professional Tips)

💡 1. পারমিশন চেকে ডেকোরেটর ব্যবহার:

```python
from django.contrib.auth.decorators import permission_required

@permission_required('blog.can_publish_post')
def publish_post(request, post_id):
    # পারমিশন চেক করে
    pass
```

💡 2. ডায়নামিক পারমিশন তৈরি:

```python
from django.contrib.auth.models import Permission

def create_dynamic_permission(model, codename, name):
    content_type = ContentType.objects.get_for_model(model)
    permission, created = Permission.objects.get_or_create(
        content_type=content_type,
        codename=codename,
        defaults={'name': name}
    )
    return permission
```

💡 3. অ্যাডমিন লগে ইউজার তথ্য:

```python
def log_user_action(request, message):
    LogEntry.objects.log_action(
        user_id=request.user.pk,
        content_type_id=None,
        object_id=None,
        object_repr=message,
        action_flag=CHANGE,
        change_message=f"User action: {message}",
    )
```

💡 4. অ্যাডমিন টু-ফ্যাক্টর অথেন্টিকেশন:

```bash
# pip install django-otp
# pip install django-otp-admin
```

💡 5. অ্যাডমিন অ্যাক্সেস লগ:

```python
import logging
logger = logging.getLogger(__name__)

class AdminAccessMiddleware:
    def __call__(self, request):
        if request.path.startswith('/admin/'):
            logger.info(
                f"Admin access: User={request.user.username}, "
                f"IP={request.META.get('REMOTE_ADDR')}, "
                f"Path={request.path}"
            )
        return self.get_response(request)
```

---

১১৮.১৩ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ পারমিশন ইমপ্লিমেন্টেশন:

```python
# Skillion/accounts/models.py
from django.db import models
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    """Skillion কাস্টম ইউজার"""
    USER_TYPES = (
        ('admin', 'Admin'),
        ('teacher', 'Teacher'),
        ('student', 'Student'),
        ('editor', 'Editor'),
    )
    
    user_type = models.CharField(max_length=20, choices=USER_TYPES, default='student')
    phone = models.CharField(max_length=20, blank=True)
    profile_picture = models.ImageField(upload_to='profiles/', null=True, blank=True)
    
    class Meta:
        permissions = [
            ("can_manage_courses", "Can manage all courses"),
            ("can_manage_users", "Can manage all users"),
            ("can_view_reports", "Can view reports"),
            ("can_manage_payments", "Can manage payments"),
            ("can_issue_certificates", "Can issue certificates"),
            ("can_moderate_content", "Can moderate content"),
        ]
```

```python
# Skillion/accounts/admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin
from django.contrib.auth.models import Group
from .models import User

class CustomUserAdmin(UserAdmin):
    list_display = ('username', 'email', 'user_type', 'is_staff', 'is_active')
    list_filter = ('user_type', 'is_staff', 'is_active', 'groups')
    search_fields = ('username', 'email', 'phone')
    ordering = ('-date_joined',)
    
    fieldsets = UserAdmin.fieldsets + (
        ('Skillion Profile', {
            'fields': ('user_type', 'phone', 'profile_picture')
        }),
        ('Skillion Permissions', {
            'fields': ('user_permissions',),
            'classes': ('collapse',),
        }),
    )
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        if request.user.is_superuser:
            return qs
        # অ্যাডমিনরা সব ইউজার দেখে, কিন্তু শুধু এডিট করতে পারে
        return qs

admin.site.register(User, CustomUserAdmin)
```

```python
# Skillion/courses/admin.py
from django.contrib import admin
from django.contrib.auth.models import Group
from .models import Course, Enrollment

class CourseAdmin(admin.ModelAdmin):
    list_display = ('title', 'teacher', 'status', 'student_count')
    list_filter = ('status', 'is_featured')
    search_fields = ('title', 'description', 'teacher__username')
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        
        # সুপার ইউজার: সব কোর্স
        if request.user.is_superuser:
            return qs
        
        # টিচার: শুধু নিজের কোর্স
        if request.user.user_type == 'teacher':
            return qs.filter(teacher=request.user)
        
        # স্টুডেন্ট: সব কোর্স দেখতে পারে (ভিউ অনলি)
        if request.user.user_type == 'student':
            return qs.filter(status='published')
        
        return qs.none()
    
    def has_add_permission(self, request):
        """শুধু টিচার এবং অ্যাডমিন কোর্স যোগ করতে পারে"""
        return request.user.user_type in ['teacher', 'admin'] or request.user.is_superuser
    
    def has_change_permission(self, request, obj=None):
        """টিচার শুধু নিজের কোর্স এডিট করতে পারে"""
        if request.user.is_superuser:
            return True
        
        if obj and request.user.user_type == 'teacher':
            return obj.teacher == request.user
        
        return False
    
    def has_delete_permission(self, request, obj=None):
        """শুধু সুপার ইউজার কোর্স ডিলিট করতে পারে"""
        return request.user.is_superuser
    
    def has_view_permission(self, request, obj=None):
        """সব লগইন ইউজার কোর্স দেখতে পারে"""
        return request.user.is_authenticated

class EnrollmentAdmin(admin.ModelAdmin):
    list_display = ('student', 'course', 'progress', 'is_completed')
    list_filter = ('is_completed', 'is_active')
    search_fields = ('student__username', 'course__title')
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        
        if request.user.is_superuser:
            return qs
        
        # টিচার: শুধু নিজের কোর্সের এনরোলমেন্ট
        if request.user.user_type == 'teacher':
            return qs.filter(course__teacher=request.user)
        
        # স্টুডেন্ট: শুধু নিজের এনরোলমেন্ট
        if request.user.user_type == 'student':
            return qs.filter(student=request.user)
        
        return qs.none()
    
    def has_add_permission(self, request):
        """শুধু অ্যাডমিন এনরোলমেন্ট যোগ করতে পারে"""
        return request.user.is_superuser or request.user.user_type == 'admin'
```

```python
# Skillion/accounts/middleware.py
from django.shortcuts import redirect
from django.urls import reverse

class AdminAccessMiddleware:
    """
    অ্যাডমিন অ্যাক্সেস কন্ট্রোল
    """
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        if request.path.startswith('/admin/'):
            # সুপার ইউজার সব অ্যাক্সেস পায়
            if request.user.is_superuser:
                return self.get_response(request)
            
            # স্টাফ ইউজার অ্যাক্সেস চেক
            if request.user.is_authenticated:
                # অ্যাডমিন ইউজার
                if request.user.user_type == 'admin':
                    return self.get_response(request)
                
                # টিচার — কিছু অ্যাডমিন অ্যাক্সেস
                if request.user.user_type == 'teacher':
                    # শুধু course এবং enrollment অ্যাপ
                    if any(path in request.path for path in ['/courses/', '/enrollments/']):
                        return self.get_response(request)
                    return redirect(reverse('admin:index'))
                
                # স্টুডেন্ট — অ্যাডমিন অ্যাক্সেস নেই
                if request.user.user_type == 'student':
                    return redirect('/')
            
            # লগইন না থাকলে লগইন পেজ
            return redirect('/admin/login/')
        
        return self.get_response(request)
```

```python
# Skillion/accounts/management/commands/setup_permissions.py
from django.core.management.base import BaseCommand
from django.contrib.auth.models import Group, Permission
from django.contrib.contenttypes.models import ContentType
from django.apps import apps

class Command(BaseCommand):
    help = 'Setup Skillion permissions'

    def handle(self, *args, **kwargs):
        # গ্রুপ তৈরি
        groups = {
            'Super Admin': ['*'],  # সব পারমিশন
            'Admin': ['add', 'change', 'delete', 'view'],
            'Teacher': ['add', 'change', 'view'],
            'Editor': ['add', 'change', 'view'],
            'Student': ['view'],
            'Guest': [],
        }
        
        for group_name, permissions in groups.items():
            group, created = Group.objects.get_or_create(name=group_name)
            
            if created:
                self.stdout.write(f'Created group: {group_name}')
            
            # পারমিশন অ্যাসাইন
            if permissions != ['*']:
                for model in apps.get_models():
                    ct = ContentType.objects.get_for_model(model)
                    for perm_type in permissions:
                        codename = f"{perm_type}_{model._meta.model_name}"
                        try:
                            perm = Permission.objects.get(content_type=ct, codename=codename)
                            group.permissions.add(perm)
                        except Permission.DoesNotExist:
                            continue
            else:
                # Super Admin: সব পারমিশন
                for perm in Permission.objects.all():
                    group.permissions.add(perm)
            
            self.stdout.write(f'Configured group: {group_name}')
```

---

১১৮.১৪ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: Django-এর ডিফল্ট পারমিশনগুলো কী কী?
উত্তর: Django প্রতিটি মডেলের জন্য ৪টি ডিফল্ট পারমিশন তৈরি করে: add_modelname (নতুন অবজেক্ট তৈরি), change_modelname (অবজেক্ট এডিট), delete_modelname (অবজেক্ট ডিলিট), view_modelname (অবজেক্ট দেখুন — Django 2.1+ থেকে)। এগুলো django.contrib.auth অ্যাপের অংশ।

🎯 2. প্রশ্ন: কাস্টম পারমিশন কীভাবে তৈরি করবেন?
উত্তর: মডেলের Meta ক্লাসে permissions অ্যাট্রিবিউট ব্যবহার করে। যেমন:

```python
class Post(models.Model):
    class Meta:
        permissions = [
            ("can_publish_post", "Can publish posts"),
        ]
```

তারপর python manage.py makemigrations এবং python manage.py migrate চালাতে হবে।

🎯 3. প্রশ্ন: ModelAdmin-এ has_add_permission() এবং has_change_permission()-এর মধ্যে পার্থক্য কী?
উত্তর: has_add_permission() ইউজার নতুন অবজেক্ট তৈরি করতে পারে কিনা তা চেক করে (শুধু request পায়)। has_change_permission() ইউজার বিদ্যমান অবজেক্ট এডিট করতে পারে কিনা তা চেক করে (request এবং obj পায়, যা নির্দিষ্ট অবজেক্ট-ভিত্তিক চেক করতে দেয়)।

🎯 4. প্রশ্ন: get_queryset() কীভাবে পারমিশনের সাথে কাজ করে?
উত্তর: get_queryset() ওভাররাইড করে ইউজারভিত্তিক ডেটা ফিল্টার করা যায়। যেমন: টিচার শুধু নিজের কোর্স দেখতে পাবে, স্টুডেন্ট শুধু প্রকাশিত কোর্স দেখতে পাবে। এটি ডেটা-লেভেল পারমিশন প্রয়োগ করে।

🎯 5. প্রশ্ন: CSRF সুরক্ষা কীভাবে কাজ করে?
উত্তর: CSRF (Cross-Site Request Forgery) সুরক্ষা প্রতিটি POST ফর্মে একটি ইউনিক টোকেন যোগ করে। Django টোকেন যাচাই করে এবং ভুল টোকেন থাকলে রিকোয়েস্ট রিজেক্ট করে। টোকেন কুকি এবং সেশন উভয় জায়গায় সংরক্ষিত থাকে।

🎯 6. প্রশ্ন: XSS প্রতিরোধের উপায় কী?
উত্তর:

· টেমপ্লেটে auto-escape ব্যবহার করা (ডিফল্ট)
· |escape এবং |escapejs ফিল্টার ব্যবহার
· format_html() ব্যবহার করে HTML তৈরি করা
· mark_safe() খুব সাবধানে ব্যবহার
· ইউজার ইনপুট কখনই সরাসরি HTML-এ ব্যবহার না করা

🎯 7. প্রশ্ন: অ্যাডমিনে লগিং কেন প্রয়োজন?
উত্তর:

· অডিট ট্রেইল রাখার জন্য (কে কী করছে)
· নিরাপত্তা বিশ্লেষণের জন্য
· সমস্যা ডিবাগিংয়ের জন্য
· কমপ্লায়েন্সের জন্য (যেমন: GDPR)
· ব্যাকআপ এবং রিকভারির জন্য

🎯 8. প্রশ্ন: সফট ডিলিট কী এবং কেন ব্যবহার করবেন?
উত্তর: সফট ডিলিট ডেটা ডিলিট না করে শুধু is_deleted=True ফ্ল্যাগ সেট করে। এটি ডেটা হারানো থেকে রক্ষা করে এবং প্রয়োজনে ডেটা রিস্টোর করা যায়। এটি ডেটা ইন্টিগ্রিটি এবং অডিট ট্রেইল বজায় রাখতে সাহায্য করে।

🎯 9. প্রশ্ন: Skillion প্রজেক্টে আপনি কীভাবে পারমিশন হ্যান্ডেল করবেন?
উত্তর: Skillion-এ ৫ ধরনের ইউজার থাকবে: Super Admin, Admin, Teacher, Editor, Student। Super Admin সব পারমিশন পায়। Admin ইউজার এবং পেমেন্ট ম্যানেজ করে। Teacher নিজের কোর্স ম্যানেজ করতে পারে। Editor কন্টেন্ট এডিট করতে পারে। Student শুধু দেখতে পারে (view only)। get_queryset() এবং has_*_permission() ব্যবহার করে ডেটা-লেভেল পারমিশন প্রয়োগ করব।

🎯 10. প্রশ্ন: অ্যাডমিন নিরাপত্তার জন্য ৫টি best practice বলুন।
উত্তর: 
১. অ্যাডমিন URL ডিফল্ট /admin/ থেকে পরিবর্তন করুন
২. শক্তিশালী পাসওয়ার্ড পলিসি প্রয়োগ করুন
৩. সেশন টাইমআউট সেট করুন
৪. CSRF এবং XSS সুরক্ষা নিশ্চিত করুন
৫. অ্যাকশন লগিং এবং অডিট ট্রেইল রাখুন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৮ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১৮ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১৯-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই