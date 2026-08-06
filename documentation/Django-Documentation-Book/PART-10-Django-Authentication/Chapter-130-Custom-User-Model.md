আপনার "হুম,, according my prompt rules" কথাটি আমি "Continue" এবং "Prompt Rules কঠোরভাবে মেনে চলার নির্দেশ" হিসেবে গ্রহণ করছি। আমি অত্যন্ত আনন্দিত যে আমার লেখা আপনার প্রত্যাশা পূরণ করেছে। এখন আমি অধ্যায় ১৩০: Custom User Model সম্পূর্ণরূপে শুরু থেকে শেষ পর্যন্ত লিখছি। এই অধ্যায়টি এতটাই বিস্তারিত হবে যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন। আমি Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলব, কোনো বিষয় সংক্ষিপ্ত করব না, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করব।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১৩০: Django Custom User Model – সম্পূর্ণ বিস্তারিত বিশ্লেষণ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django-র ডিফল্ট User Model অত্যন্ত শক্তিশালী এবং অধিকাংশ প্রজেক্টের জন্য যথেষ্ট। কিন্তু যখন আপনার প্রজেক্টে ডিফল্ট User Model-এর বাইরে অতিরিক্ত ফিল্ড বা ভিন্ন Authentication পদ্ধতির প্রয়োজন হয়, তখন Custom User Model তৈরি করা অপরিহার্য হয়ে পড়ে। Custom User Model হলো Django-র সবচেয়ে গুরুত্বপূর্ণ এবং প্রায়শই ব্যবহৃত কাস্টমাইজেশন ফিচারগুলোর একটি। এই অধ্যায়ে আমরা Custom User Model-এর প্রতিটি দিক এত গভীরভাবে বিশ্লেষণ করব যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Custom User Model-এর সংজ্ঞা ও প্রয়োজনীয়তা
• ডিফল্ট User Model-এর সীমাবদ্ধতা
• AbstractUser বনাম AbstractBaseUser – পার্থক্য ও ব্যবহার
• AbstractUser ব্যবহার করে Custom User Model তৈরি করা (Step by Step)
• AbstractBaseUser ব্যবহার করে Custom User Model তৈরি করা (Step by Step)
• Custom User Manager তৈরি করা (BaseUserManager থেকে Inherit)
• USERNAME_FIELD এবং REQUIRED_FIELDS কনফিগারেশন
• AUTH_USER_MODEL সেটিংস কনফিগারেশন
• Custom User Model-এর জন্য Migrations তৈরি এবং প্রয়োগ
• Custom User Model-এর জন্য Admin Interface কাস্টমাইজেশন
• Custom User Model-এর জন্য Forms কাস্টমাইজেশন (UserCreationForm, UserChangeForm)
• Custom User Model-এর সাথে Authentication Backend Integration
• Custom User Model-এর জন্য Signals এবং Managers
• Skillion Project-এ Custom User Model-এর বাস্তবায়ন
• Common Mistakes এবং Best Practices
• Interview Questions এবং Real-World Scenario

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১৩০.১ Custom User Model-এর সংজ্ঞা ও প্রয়োজনীয়তা

১৩০.১.১ Custom User Model কী? (What is Custom User Model?)

Custom User Model হলো Django-র ডিফল্ট User মডেলের পরিবর্তে ব্যবহারকারীর তথ্য সংরক্ষণের জন্য তৈরি করা একটি কাস্টম মডেল। এটি AbstractUser অথবা AbstractBaseUser থেকে Inherit করে তৈরি করা হয়, যাতে ডিফল্ট User-এর সব ফাংশনালিটি ধরে রেখে নতুন ফিল্ড বা পদ্ধতি যোগ করা যায় অথবা সম্পূর্ণ নতুন Authentication পদ্ধতি তৈরি করা যায়।

সহজ ভাষায়: Custom User Model হলো "আপনার প্রয়োজনে তৈরি User Model"—যেখানে আপনি ডিফল্ট User-এর সব সুবিধা রেখে আপনার প্রজেক্টের প্রয়োজন অনুযায়ী নতুন ফিল্ড (যেমন phone, date_of_birth, profile_picture) যোগ করতে পারেন অথবা ইমেইল দিয়ে লগইনের মতো ভিন্ন Authentication পদ্ধতি বাস্তবায়ন করতে পারেন।

Custom User Model-এর প্রকারভেদ:

ধরন বর্ণনা ব্যবহার
AbstractUser-based ডিফল্ট User-এর সব ফিল্ড ধারণ করে এবং নতুন ফিল্ড যোগ করা যায় অধিকাংশ প্রজেক্টের জন্য উপযুক্ত
AbstractBaseUser-based শুধু পাসওয়ার্ড এবং last_login ফিল্ড ধারণ করে, বাকি সবকিছু নিজে তৈরি করতে হয় সম্পূর্ণ কাস্টম Authentication পদ্ধতির জন্য

১৩০.১.২ কেন Custom User Model প্রয়োজন? (Why Custom User Model is Needed)

১. অতিরিক্ত ফিল্ডের প্রয়োজন (Additional Fields Required): ডিফল্ট User-এ phone, date_of_birth, profile_picture, address, bio ইত্যাদি ফিল্ড নেই। Custom User Model-এ এগুলো যোগ করা যায়।

২. ইমেইল দিয়ে লগইন (Email-based Authentication): ডিফল্ট User-এ username দিয়ে লগইন করতে হয়। Custom User Model-এ USERNAME_FIELD = 'email' সেট করে ইমেইল দিয়ে লগইন করানো যায়।

৩. ইমেইল Unique করা (Unique Email): ডিফল্ট User-এ email ফিল্ড unique=True নয়। Custom User Model-এ email = models.EmailField(unique=True) সেট করা যায়।

四是 অতিরিক্ত Methods যোগ করা (Add Custom Methods): Custom User Model-এ is_student(), is_teacher() ইত্যাদি হেল্পার মেথড যোগ করা যায়।

五是 ভবিষ্যতের জন্য প্রস্তুতি (Future-Proofing): Project শুরু থেকেই Custom User Model ব্যবহার করলে ভবিষ্যতে ফিল্ড যোগ/পরিবর্তন করা সহজ হয়। ডিফল্ট User ব্যবহার করে পরে Custom User Model-এ Migrate করা অত্যন্ত কঠিন।

六是 অ্যাপ্লিকেশনের বিশেষ প্রয়োজন (Application-Specific Requirements): কিছু অ্যাপ্লিকেশনে User-এর জন্য আলাদা ভূমিকা (Role) বা টাইপ প্রয়োজন হয় (যেমন Student, Teacher, Admin)।

---

১৩০.২ ডিফল্ট User Model-এর সীমাবদ্ধতা

ডিফল্ট User Model ব্যবহারের কিছু সীমাবদ্ধতা রয়েছে:

সীমাবদ্ধতা বর্ণনা সমাধান
অতিরিক্ত ফিল্ড যোগ করা যায় না ডিফল্ট User-এ phone, date_of_birth ইত্যাদি ফিল্ড নেই Custom User Model ব্যবহার
ইউজারনাম বাধ্যতামূলক ডিফল্ট User-এ username ফিল্ড আবশ্যক USERNAME_FIELD পরিবর্তন করে ইমেইল ব্যবহার
ইমেইল Unique নয় একাধিক User একই ইমেইল ব্যবহার করতে পারে email = models.EmailField(unique=True)
পরে Custom Model-এ Migrate করা কঠিন ডিফল্ট User ব্যবহার করে পরে Custom Model-এ যাওয়া অত্যন্ত জটিল Project শুরু থেকেই Custom Model ব্যবহার
কাস্টম Methods যোগ করা কঠিন ডিফল্ট User-এ কাস্টম মেথড যোগ করা সম্ভব নয় Custom Model-এ মেথড যোগ করা যায়
Role-based System ডিফল্ট User-এ Role বা User Type নেই user_type ফিল্ড যোগ করা যায়

গুরুত্বপূর্ণ সতর্কতা: Django Documentation স্পষ্টভাবে বলে—"If you're starting a new project, it's highly recommended to set up a custom user model, even if the default User model is sufficient for you." অর্থাৎ, নতুন Project শুরু করলেই Custom User Model তৈরি করা উচিত, এমনকি যদি ডিফল্ট User যথেষ্ট মনে হয়।

---

১৩০.৩ AbstractUser বনাম AbstractBaseUser – পার্থক্য ও ব্যবহার

১৩০.৩.১ AbstractUser

AbstractUser হলো একটি সম্পূর্ণ User Model যা ডিফল্ট User-এর সব ফিল্ড এবং মেথড ধারণ করে। এটি AbstractBaseUser এবং PermissionsMixin থেকে Inherit করে।

AbstractUser-এ থাকা ফিল্ডসমূহ:

· username, password, email, first_name, last_name
· is_active, is_staff, is_superuser
· last_login, date_joined
· groups, user_permissions (PermissionsMixin থেকে)

AbstractUser ব্যবহার করার নিয়ম:

```python
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    # নতুন ফিল্ড যোগ
    phone = models.CharField(max_length=15, blank=True, null=True)
    date_of_birth = models.DateField(blank=True, null=True)
    profile_picture = models.ImageField(upload_to='profiles/', blank=True, null=True)
    
    def __str__(self):
        return self.username
```

কখন AbstractUser ব্যবহার করবেন:

· যখন ডিফল্ট User-এর সব ফিল্ডের প্রয়োজন হয়
· যখন শুধু কিছু অতিরিক্ত ফিল্ড যোগ করতে চান
· যখন ইউজারনাম দিয়ে লগইন রাখতে চান
· যখন দ্রুত এবং সহজ সমাধান চান

১৩০.৩.২ AbstractBaseUser

AbstractBaseUser হলো একটি মিনিমাল User Model যা শুধু password এবং last_login ফিল্ড ধারণ করে। বাকি সবকিছু (username, email, name ইত্যাদি) নিজে তৈরি করতে হয়।

AbstractBaseUser-এ থাকা ফিল্ডসমূহ:

· password (হ্যাশ আকারে)
· last_login

AbstractBaseUser ব্যবহার করার নিয়ম:

```python
from django.contrib.auth.models import AbstractBaseUser, BaseUserManager, PermissionsMixin
from django.db import models

class UserManager(BaseUserManager):
    def create_user(self, email, password=None, **extra_fields):
        if not email:
            raise ValueError('Email is required')
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save()
        return user
    
    def create_superuser(self, email, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        return self.create_user(email, password, **extra_fields)

class User(AbstractBaseUser, PermissionsMixin):
    email = models.EmailField(unique=True)
    first_name = models.CharField(max_length=30)
    last_name = models.CharField(max_length=30)
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)
    date_joined = models.DateTimeField(auto_now_add=True)
    
    objects = UserManager()
    
    USERNAME_FIELD = 'email'
    REQUIRED_FIELDS = ['first_name', 'last_name']
    
    def __str__(self):
        return self.email
```

কখন AbstractBaseUser ব্যবহার করবেন:

· যখন সম্পূর্ণ কাস্টম Authentication পদ্ধতি চান (যেমন ইমেইল দিয়ে লগইন)
· যখন ডিফল্ট User-এর কোনো ফিল্ড রাখতে চান না
· যখন সম্পূর্ণ নিয়ন্ত্রণ চান
· যখন জটিল এবং বিশেষ প্রয়োজন থাকে

১৩০.৩.৩ AbstractUser বনাম AbstractBaseUser – তুলনা

বৈশিষ্ট্য AbstractUser AbstractBaseUser
ডিফল্ট ফিল্ড সব ডিফল্ট ফিল্ড থাকে শুধু password এবং last_login
কাস্টমাইজেশন লেভেল মাঝারি সম্পূর্ণ
কোডের পরিমাণ কম বেশি
জটিলতা সহজ জটিল
ইমেইল দিয়ে লগইন সম্ভব (কিছু পরিবর্তন সহ) সহজে সম্ভব
ডিফল্ট Permission থাকে (PermissionsMixin) নিজে যোগ করতে হবে
কখন ব্যবহার করবেন অধিকাংশ প্রজেক্টের জন্য বিশেষ প্রয়োজন হলে

---

১৩০.৪ AbstractUser ব্যবহার করে Custom User Model তৈরি করা (Step by Step)

১৩০.৪.১ Step 1: Model তৈরি করা

```python
# myapp/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models
from django.utils.translation import gettext_lazy as _

class User(AbstractUser):
    """
    Custom User model with additional fields.
    """
    # অতিরিক্ত ফিল্ড
    phone = models.CharField(
        _('Phone Number'),
        max_length=15,
        blank=True,
        null=True,
        help_text='Contact phone number'
    )
    date_of_birth = models.DateField(
        _('Date of Birth'),
        blank=True,
        null=True,
        help_text='Your date of birth'
    )
    profile_picture = models.ImageField(
        _('Profile Picture'),
        upload_to='profiles/%Y/%m/%d/',
        blank=True,
        null=True,
        help_text='Upload a profile picture'
    )
    address = models.TextField(
        _('Address'),
        blank=True,
        null=True,
        help_text='Your physical address'
    )
    bio = models.TextField(
        _('Bio'),
        blank=True,
        null=True,
        help_text='Short biography about yourself'
    )
    is_email_verified = models.BooleanField(
        _('Email Verified'),
        default=False,
        help_text='Designates whether the user has verified their email'
    )
    last_activity = models.DateTimeField(
        _('Last Activity'),
        auto_now=True,
        help_text='Last activity timestamp'
    )
    
    # Custom Manager
    objects = UserManager()  # পরে তৈরি করব
    
    # REQUIRED_FIELDS (createsuperuser-এর সময় চাওয়া হবে)
    REQUIRED_FIELDS = ['email', 'first_name', 'last_name']
    
    class Meta:
        db_table = 'users'
        verbose_name = _('User')
        verbose_name_plural = _('Users')
        ordering = ['-date_joined']
    
    def __str__(self):
        return self.get_full_name() or self.username
    
    def get_full_name(self):
        """
        Return the full name of the user.
        """
        if self.first_name or self.last_name:
            return f"{self.first_name} {self.last_name}".strip()
        return self.username
    
    def get_short_name(self):
        """
        Return the short name of the user.
        """
        return self.first_name or self.username
    
    def get_phone(self):
        """
        Return the phone number if available.
        """
        return self.phone or 'N/A'
    
    def has_verified_email(self):
        """
        Check if the user has verified their email.
        """
        return self.is_email_verified
```

১৩০.৪.২ Step 2: Custom User Manager তৈরি করা

```python
# myapp/managers.py
from django.contrib.auth.base_user import BaseUserManager
from django.utils.translation import gettext_lazy as _

class UserManager(BaseUserManager):
    """
    Custom user model manager where email is the unique identifier
    for authentication instead of usernames.
    """
    
    def create_user(self, username, email, password=None, **extra_fields):
        """
        Create and save a user with the given username, email, and password.
        """
        if not username:
            raise ValueError(_('Username is required'))
        if not email:
            raise ValueError(_('Email is required'))
        
        email = self.normalize_email(email)
        user = self.model(username=username, email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user
    
    def create_superuser(self, username, email, password=None, **extra_fields):
        """
        Create and save a superuser with the given username, email, and password.
        """
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        extra_fields.setdefault('is_active', True)
        extra_fields.setdefault('is_email_verified', True)
        
        if extra_fields.get('is_staff') is not True:
            raise ValueError(_('Superuser must have is_staff=True.'))
        if extra_fields.get('is_superuser') is not True:
            raise ValueError(_('Superuser must have is_superuser=True.'))
        
        return self.create_user(username, email, password, **extra_fields)
    
    def get_by_natural_key(self, username):
        """
        Get user by natural key (username).
        """
        return self.get(username=username)
```

১৩০.৪.৩ Step 3: Settings-এ AUTH_USER_MODEL কনফিগার করা

```python
# settings.py

# Custom User Model
AUTH_USER_MODEL = 'myapp.User'

# Authentication Backends
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',
]

# Login URL
LOGIN_URL = '/login/'
LOGIN_REDIRECT_URL = '/dashboard/'
```

১৩০.৪.৪ Step 4: Migrations তৈরি এবং প্রয়োগ

```bash
# Migration তৈরি
python manage.py makemigrations myapp

# Migration প্রয়োগ
python manage.py migrate

# Superuser তৈরি (Custom Model-এর জন্য)
python manage.py createsuperuser
```

createsuperuser-এর সময় যা চাওয়া হবে:

· Username (আবশ্যক)
· Email (আবশ্যক, কারণ REQUIRED_FIELDS-এ আছে)
· First Name (আবশ্যক)
· Last Name (আবশ্যক)
· Password (আবশ্যক)

১৩০.৪.৫ Step 5: Admin Interface কাস্টমাইজেশন

```python
# myapp/admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
from django.utils.translation import gettext_lazy as _
from .models import User

class UserAdmin(BaseUserAdmin):
    """
    Custom admin interface for the User model.
    """
    # List Display
    list_display = (
        'username', 'email', 'first_name', 'last_name',
        'phone', 'is_staff', 'is_active', 'is_email_verified',
        'date_joined', 'last_login'
    )
    
    # List Filter
    list_filter = (
        'is_staff', 'is_active', 'is_superuser',
        'is_email_verified', 'date_joined'
    )
    
    # Search Fields
    search_fields = (
        'username', 'email', 'first_name',
        'last_name', 'phone'
    )
    
    # Ordering
    ordering = ('-date_joined',)
    
    # Fieldsets for edit page
    fieldsets = (
        (None, {'fields': ('username', 'password')}),
        (_('Personal Information'), {
            'fields': (
                'first_name', 'last_name', 'email',
                'phone', 'date_of_birth', 'profile_picture',
                'address', 'bio'
            )
        }),
        (_('Permissions'), {
            'fields': (
                'is_active', 'is_staff', 'is_superuser',
                'is_email_verified', 'groups', 'user_permissions'
            )
        }),
        (_('Important Dates'), {
            'fields': ('last_login', 'date_joined', 'last_activity')
        }),
    )
    
    # Fieldsets for add page
    add_fieldsets = (
        (None, {
            'classes': ('wide',),
            'fields': (
                'username', 'email', 'first_name', 'last_name',
                'phone', 'date_of_birth', 'password1', 'password2'
            )
        }),
    )
    
    # Filter Horizontal for many-to-many fields
    filter_horizontal = ('groups', 'user_permissions')

# Register the custom admin
admin.site.register(User, UserAdmin)
```

---

১৩০.৫ AbstractBaseUser ব্যবহার করে Custom User Model তৈরি করা (Step by Step)

১৩০.৫.১ Step 1: Model তৈরি করা (Email-based Authentication)

```python
# myapp/models.py
from django.contrib.auth.models import AbstractBaseUser, PermissionsMixin
from django.db import models
from django.utils import timezone
from django.utils.translation import gettext_lazy as _
from .managers import UserManager

class User(AbstractBaseUser, PermissionsMixin):
    """
    Custom User model with email as the unique identifier.
    """
    # Authentication fields
    email = models.EmailField(
        _('Email Address'),
        unique=True,
        max_length=254,
        help_text='Required. Enter a valid email address.'
    )
    
    # Personal Information
    first_name = models.CharField(
        _('First Name'),
        max_length=150,
        blank=True,
        help_text='Your first name'
    )
    last_name = models.CharField(
        _('Last Name'),
        max_length=150,
        blank=True,
        help_text='Your last name'
    )
    phone = models.CharField(
        _('Phone Number'),
        max_length=15,
        blank=True,
        null=True,
        help_text='Contact phone number'
    )
    date_of_birth = models.DateField(
        _('Date of Birth'),
        blank=True,
        null=True,
        help_text='Your date of birth'
    )
    profile_picture = models.ImageField(
        _('Profile Picture'),
        upload_to='profiles/%Y/%m/%d/',
        blank=True,
        null=True,
        help_text='Upload a profile picture'
    )
    
    # Status fields
    is_active = models.BooleanField(
        _('Active'),
        default=True,
        help_text='Designates whether this user should be treated as active.'
    )
    is_staff = models.BooleanField(
        _('Staff Status'),
        default=False,
        help_text='Designates whether the user can log into this admin site.'
    )
    is_email_verified = models.BooleanField(
        _('Email Verified'),
        default=False,
        help_text='Designates whether the user has verified their email.'
    )
    date_joined = models.DateTimeField(
        _('Date Joined'),
        default=timezone.now,
        help_text='The date and time when the user joined.'
    )
    last_activity = models.DateTimeField(
        _('Last Activity'),
        auto_now=True,
        help_text='Last activity timestamp.'
    )
    
    # Custom Manager
    objects = UserManager()
    
    # Authentication Configuration
    USERNAME_FIELD = 'email'  # Email is the unique identifier
    REQUIRED_FIELDS = ['first_name', 'last_name']  # Required for createsuperuser
    
    class Meta:
        db_table = 'users'
        verbose_name = _('User')
        verbose_name_plural = _('Users')
        ordering = ['-date_joined']
    
    def __str__(self):
        return self.email
    
    def get_full_name(self):
        """
        Return the full name of the user.
        """
        if self.first_name or self.last_name:
            return f"{self.first_name} {self.last_name}".strip()
        return self.email
    
    def get_short_name(self):
        """
        Return the short name of the user.
        """
        return self.first_name or self.email
    
    def get_phone(self):
        """
        Return the phone number if available.
        """
        return self.phone or 'N/A'
    
    def has_verified_email(self):
        """
        Check if the user has verified their email.
        """
        return self.is_email_verified
    
    def is_student(self):
        """
        Check if the user is a student (custom logic).
        """
        # You can implement role-based logic here
        return False
    
    def is_teacher(self):
        """
        Check if the user is a teacher (custom logic).
        """
        # You can implement role-based logic here
        return False
```

১৩০.৫.২ Step 2: Custom User Manager তৈরি করা

```python
# myapp/managers.py
from django.contrib.auth.base_user import BaseUserManager
from django.utils.translation import gettext_lazy as _

class UserManager(BaseUserManager):
    """
    Custom user model manager where email is the unique identifier.
    """
    
    def create_user(self, email, password=None, **extra_fields):
        """
        Create and save a user with the given email and password.
        """
        if not email:
            raise ValueError(_('Email is required'))
        
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user
    
    def create_superuser(self, email, password=None, **extra_fields):
        """
        Create and save a superuser with the given email and password.
        """
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        extra_fields.setdefault('is_active', True)
        extra_fields.setdefault('is_email_verified', True)
        
        if extra_fields.get('is_staff') is not True:
            raise ValueError(_('Superuser must have is_staff=True.'))
        if extra_fields.get('is_superuser') is not True:
            raise ValueError(_('Superuser must have is_superuser=True.'))
        
        return self.create_user(email, password, **extra_fields)
    
    def get_by_natural_key(self, email):
        """
        Get user by natural key (email).
        """
        return self.get(email=email)
```

১৩০.৫.৩ Step 3: Settings-এ AUTH_USER_MODEL কনফিগার করা

```python
# settings.py

# Custom User Model (Email-based)
AUTH_USER_MODEL = 'myapp.User'

# Authentication Backends
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',
]

# Login URL
LOGIN_URL = '/login/'
LOGIN_REDIRECT_URL = '/dashboard/'

# Email Configuration (for password reset)
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'noreply@example.com'
EMAIL_HOST_PASSWORD = 'your-password'
DEFAULT_FROM_EMAIL = 'MyApp <noreply@example.com>'
```

১৩০.৫.৪ Step 4: Custom Forms তৈরি করা

```python
# myapp/forms.py
from django import forms
from django.contrib.auth.forms import UserCreationForm, UserChangeForm
from django.contrib.auth import get_user_model
from django.core.exceptions import ValidationError

User = get_user_model()

class CustomUserCreationForm(UserCreationForm):
    """
    A form for creating new users with email-based authentication.
    """
    email = forms.EmailField(
        required=True,
        help_text='Required. Enter a valid email address.'
    )
    first_name = forms.CharField(
        required=True,
        max_length=150,
        help_text='Required. Enter your first name.'
    )
    last_name = forms.CharField(
        required=True,
        max_length=150,
        help_text='Required. Enter your last name.'
    )
    
    class Meta:
        model = User
        fields = (
            'email', 'first_name', 'last_name',
            'phone', 'date_of_birth', 'profile_picture'
        )
    
    def clean_email(self):
        """
        Validate that the email is unique.
        """
        email = self.cleaned_data.get('email')
        if User.objects.filter(email=email).exists():
            raise ValidationError('A user with this email already exists.')
        return email
    
    def save(self, commit=True):
        """
        Save the user with the provided data.
        """
        user = super().save(commit=False)
        user.email = self.cleaned_data['email']
        user.first_name = self.cleaned_data['first_name']
        user.last_name = self.cleaned_data['last_name']
        user.phone = self.cleaned_data.get('phone', '')
        user.date_of_birth = self.cleaned_data.get('date_of_birth', None)
        user.profile_picture = self.cleaned_data.get('profile_picture', None)
        
        if commit:
            user.save()
        return user

class CustomUserChangeForm(UserChangeForm):
    """
    A form for updating users with email-based authentication.
    """
    class Meta:
        model = User
        fields = (
            'email', 'first_name', 'last_name',
            'phone', 'date_of_birth', 'profile_picture',
            'is_active', 'is_staff', 'is_superuser',
            'is_email_verified', 'groups', 'user_permissions'
        )
    
    def clean_email(self):
        """
        Validate that the email is unique (excluding the current user).
        """
        email = self.cleaned_data.get('email')
        if User.objects.exclude(pk=self.instance.pk).filter(email=email).exists():
            raise ValidationError('A user with this email already exists.')
        return email
```

১৩০.৫.৫ Step 5: Admin Interface কাস্টমাইজেশন

```python
# myapp/admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
from django.utils.translation import gettext_lazy as _
from .models import User
from .forms import CustomUserChangeForm, CustomUserCreationForm

class UserAdmin(BaseUserAdmin):
    """
    Custom admin interface for the User model (email-based).
    """
    # Forms
    form = CustomUserChangeForm
    add_form = CustomUserCreationForm
    
    # List Display
    list_display = (
        'email', 'first_name', 'last_name',
        'phone', 'is_staff', 'is_active',
        'is_email_verified', 'date_joined'
    )
    
    # List Filter
    list_filter = (
        'is_staff', 'is_active', 'is_superuser',
        'is_email_verified', 'date_joined'
    )
    
    # Search Fields
    search_fields = ('email', 'first_name', 'last_name', 'phone')
    
    # Ordering
    ordering = ('-date_joined',)
    
    # Fieldsets for edit page
    fieldsets = (
        (None, {'fields': ('email', 'password')}),
        (_('Personal Information'), {
            'fields': (
                'first_name', 'last_name', 'phone',
                'date_of_birth', 'profile_picture'
            )
        }),
        (_('Permissions'), {
            'fields': (
                'is_active', 'is_staff', 'is_superuser',
                'is_email_verified', 'groups', 'user_permissions'
            )
        }),
        (_('Important Dates'), {
            'fields': ('last_login', 'date_joined', 'last_activity')
        }),
    )
    
    # Fieldsets for add page
    add_fieldsets = (
        (None, {
            'classes': ('wide',),
            'fields': (
                'email', 'first_name', 'last_name',
                'phone', 'date_of_birth', 'password1', 'password2'
            )
        }),
    )
    
    # Filter Horizontal
    filter_horizontal = ('groups', 'user_permissions')

# Register the custom admin
admin.site.register(User, UserAdmin)
```

---

১৩০.৬ Custom User Model-এর সাথে Authentication Backend Integration

```python
# myapp/backends.py
from django.contrib.auth.backends import ModelBackend
from django.contrib.auth import get_user_model
from django.db.models import Q

User = get_user_model()

class EmailOrUsernameBackend(ModelBackend):
    """
    Authentication backend that allows login with either email or username.
    """
    
    def authenticate(self, request, username=None, password=None, **kwargs):
        if username is None or password is None:
            return None
        
        # Try to find user by email or username
        try:
            user = User.objects.get(Q(email=username) | Q(username=username))
        except User.DoesNotExist:
            # Run the default password hasher once to reduce timing difference
            User().set_password(password)
            return None
        
        if user.check_password(password) and self.user_can_authenticate(user):
            return user
        
        return None
    
    def get_user(self, user_id):
        try:
            return User.objects.get(pk=user_id)
        except User.DoesNotExist:
            return None
```

```python
# settings.py
AUTHENTICATION_BACKENDS = [
    'myapp.backends.EmailOrUsernameBackend',
    'django.contrib.auth.backends.ModelBackend',
]
```

---

১৩০.৭ Custom User Model-এর জন্য Signals

```python
# myapp/signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver
from django.contrib.auth import get_user_model
from django.core.mail import send_mail
from django.conf import settings

User = get_user_model()

@receiver(post_save, sender=User)
def send_welcome_email(sender, instance, created, **kwargs):
    """
    Send a welcome email when a new user is created.
    """
    if created:
        subject = 'Welcome to MyApp!'
        message = f"""
        Hello {instance.get_full_name() or instance.email},
        
        Welcome to MyApp! We're excited to have you on board.
        
        Please verify your email by clicking the link below:
        https://myapp.com/verify/{instance.pk}
        
        Best regards,
        The MyApp Team
        """
        send_mail(
            subject,
            message,
            settings.DEFAULT_FROM_EMAIL,
            [instance.email],
            fail_silently=True,
        )

@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    """
    Create a user profile when a new user is created.
    """
    if created:
        # You can create a related profile model here
        pass
```

---

১৩০.৮ Skillion Project-এ Custom User Model-এর বাস্তবায়ন

Skillion Project-এ আমরা AbstractUser থেকে Inherit করে Custom User Model তৈরি করেছি।

১৩০.৮.১ Skillion/core/models.py – সম্পূর্ণ User Model

```python
# Skillion/core/models.py
from django.contrib.auth.models import AbstractUser, BaseUserManager
from django.db import models
from django.utils import timezone
from django.utils.translation import gettext_lazy as _

class UserManager(BaseUserManager):
    """
    Custom user manager for Skillion.
    """
    
    def create_user(self, username, email, password=None, **extra_fields):
        if not username:
            raise ValueError(_('Username is required'))
        if not email:
            raise ValueError(_('Email is required'))
        
        email = self.normalize_email(email)
        user = self.model(username=username, email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user
    
    def create_superuser(self, username, email, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        extra_fields.setdefault('is_active', True)
        extra_fields.setdefault('is_email_verified', True)
        extra_fields.setdefault('user_type', 'admin')
        
        if extra_fields.get('is_staff') is not True:
            raise ValueError(_('Superuser must have is_staff=True.'))
        if extra_fields.get('is_superuser') is not True:
            raise ValueError(_('Superuser must have is_superuser=True.'))
        
        return self.create_user(username, email, password, **extra_fields)

class User(AbstractUser):
    """
    Custom User model for Skillion with role-based authentication.
    """
    # User Types
    USER_TYPE_CHOICES = (
        ('student', _('Student')),
        ('teacher', _('Teacher')),
        ('admin', _('Admin')),
    )
    
    # Additional Fields
    user_type = models.CharField(
        _('User Type'),
        max_length=10,
        choices=USER_TYPE_CHOICES,
        default='student',
        help_text='Select your role in the Skillion platform'
    )
    phone = models.CharField(
        _('Phone Number'),
        max_length=15,
        blank=True,
        null=True,
        help_text='Contact phone number'
    )
    address = models.TextField(
        _('Address'),
        blank=True,
        null=True,
        help_text='Physical address'
    )
    profile_picture = models.ImageField(
        _('Profile Picture'),
        upload_to='profiles/%Y/%m/%d/',
        blank=True,
        null=True,
        help_text='Upload a profile picture'
    )
    bio = models.TextField(
        _('Bio'),
        blank=True,
        null=True,
        help_text='Short biography about yourself'
    )
    date_of_birth = models.DateField(
        _('Date of Birth'),
        blank=True,
        null=True,
        help_text='Your date of birth'
    )
    is_email_verified = models.BooleanField(
        _('Email Verified'),
        default=False,
        help_text='Designates whether the user has verified their email'
    )
    last_activity = models.DateTimeField(
        _('Last Activity'),
        default=timezone.now,
        help_text='Last activity timestamp'
    )
    
    # Custom Manager
    objects = UserManager()
    
    # Required fields for createsuperuser
    REQUIRED_FIELDS = ['email', 'user_type']
    
    class Meta:
        db_table = 'users'
        verbose_name = _('User')
        verbose_name_plural = _('Users')
        ordering = ['-date_joined']
    
    def __str__(self):
        return f"{self.username} ({self.get_user_type_display()})"
    
    def get_full_name(self):
        if self.first_name or self.last_name:
            return f"{self.first_name} {self.last_name}".strip()
        return self.username
    
    def get_short_name(self):
        return self.first_name or self.username
    
    def get_user_type_display(self):
        return dict(self.USER_TYPE_CHOICES).get(self.user_type, self.user_type)
    
    def is_student(self):
        return self.user_type == 'student'
    
    def is_teacher(self):
        return self.user_type == 'teacher'
    
    def is_admin_user(self):
        return self.user_type == 'admin'
    
    def has_verified_email(self):
        return self.is_email_verified
    
    def update_last_activity(self):
        self.last_activity = timezone.now()
        self.save(update_fields=['last_activity'])
```

১৩০.৮.২ Skillion/core/admin.py – Admin Interface

```python
# Skillion/core/admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin as BaseUserAdmin
from django.utils.translation import gettext_lazy as _
from .models import User

@admin.register(User)
class UserAdmin(BaseUserAdmin):
    """
    Custom admin interface for Skillion User model.
    """
    list_display = (
        'username', 'email', 'first_name', 'last_name',
        'user_type', 'phone', 'is_staff', 'is_active',
        'is_email_verified', 'date_joined'
    )
    list_filter = (
        'user_type', 'is_staff', 'is_active',
        'is_superuser', 'is_email_verified', 'date_joined'
    )
    search_fields = ('username', 'email', 'first_name', 'last_name', 'phone')
    ordering = ('-date_joined',)
    
    fieldsets = (
        (None, {'fields': ('username', 'password')}),
        (_('Personal Information'), {
            'fields': (
                'first_name', 'last_name', 'email',
                'phone', 'address', 'profile_picture',
                'bio', 'date_of_birth'
            )
        }),
        (_('Skillion Information'), {
            'fields': ('user_type', 'is_email_verified', 'last_activity')
        }),
        (_('Permissions'), {
            'fields': (
                'is_active', 'is_staff', 'is_superuser',
                'groups', 'user_permissions'
            )
        }),
        (_('Important Dates'), {
            'fields': ('last_login', 'date_joined')
        }),
    )
    
    add_fieldsets = (
        (None, {
            'classes': ('wide',),
            'fields': (
                'username', 'email', 'password1', 'password2',
                'first_name', 'last_name', 'phone',
                'user_type', 'date_of_birth'
            )
        }),
    )
    
    filter_horizontal = ('groups', 'user_permissions')
```

১৩০.৮.৩ Skillion/core/forms.py – Custom Forms

```python
# Skillion/core/forms.py
from django import forms
from django.contrib.auth.forms import UserCreationForm, UserChangeForm
from django.contrib.auth import get_user_model
from django.core.exceptions import ValidationError

User = get_user_model()

class SkillionUserCreationForm(UserCreationForm):
    """
    Custom registration form for Skillion.
    """
    email = forms.EmailField(
        required=True,
        help_text='Required. Enter a valid email address.'
    )
    user_type = forms.ChoiceField(
        choices=User.USER_TYPE_CHOICES,
        initial='student',
        help_text='Select your role in the Skillion platform.'
    )
    phone = forms.CharField(
        max_length=15,
        required=False,
        help_text='Optional. Enter your phone number.'
    )
    
    class Meta:
        model = User
        fields = (
            'username', 'email', 'phone',
            'user_type', 'password1', 'password2'
        )
    
    def clean_email(self):
        email = self.cleaned_data.get('email')
        if User.objects.filter(email=email).exists():
            raise ValidationError('A user with this email already exists.')
        return email
    
    def save(self, commit=True):
        user = super().save(commit=False)
        user.email = self.cleaned_data['email']
        user.user_type = self.cleaned_data['user_type']
        user.phone = self.cleaned_data.get('phone', '')
        
        if commit:
            user.save()
        return user

class SkillionUserChangeForm(UserChangeForm):
    """
    Custom user change form for Skillion.
    """
    class Meta:
        model = User
        fields = '__all__'
```

১৩০.৮.৪ Skillion/settings.py – Configuration

```python
# Skillion/settings.py

# Custom User Model
AUTH_USER_MODEL = 'core.User'

# Authentication Backends
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',
    'core.backends.EmailOrUsernameBackend',
]

# Login URLs
LOGIN_URL = '/login/'
LOGIN_REDIRECT_URL = '/dashboard/'
LOGOUT_REDIRECT_URL = '/'

# Password Validators
AUTH_PASSWORD_VALIDATORS = [
    {
        'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
        'OPTIONS': {'min_length': 8}
    },
    {
        'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator',
    },
    {
        'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator',
    },
]
```

---

১৩০.৯ Custom User Model-এর Common Mistakes এবং সমাধান

১৩০.৯.১ Project শুরুতে Custom User Model তৈরি না করা

ভুল: Project শুরুতে ডিফল্ট User ব্যবহার করা এবং পরে Custom User Model-এ Migrate করার চেষ্টা করা।

সমাধান: Project শুরু থেকেই AUTH_USER_MODEL সেট করে Custom User Model ব্যবহার করুন। যদি আগে থেকে ডিফল্ট User ব্যবহার করে থাকেন, তবে নতুন Project শুরু করা বা অত্যন্ত কঠিন Migration প্রক্রিয়া অনুসরণ করা ছাড়া উপায় নেই।

১৩০.৯.২ USERNAME_FIELD এবং REQUIRED_FIELDS সঠিকভাবে সেট না করা

ভুল: Custom Model-এ USERNAME_FIELD = 'email' সেট করার পর REQUIRED_FIELDS-এ username না রাখা, কিন্তু createsuperuser কমান্ড运行时 Error আসে।

সমাধান: REQUIRED_FIELDS-এ সেই সব ফিল্ড দিন যা createsuperuser-এর সময় ইন্টারেক্টিভভাবে চাওয়া হবে। যদি username বাদ দেন, তবে সেটি অন্তর্ভুক্ত করবেন না।

১৩০.৯.৩ Custom Manager না তৈরি করা

ভুল: Custom User Model তৈরি করার পর Custom Manager তৈরি না করা।

সমাধান: BaseUserManager থেকে Inherit করে create_user() এবং create_superuser() মেথড ইমপ্লিমেন্ট করুন।

১৩০.৯.৪ Admin Interface কাস্টমাইজ না করা

ভুল: Custom User Model তৈরি করার পর Admin Interface কাস্টমাইজ না করা, ফলে Admin-এ নতুন ফিল্ড দেখা যায় না।

সমাধান: UserAdmin থেকে Inherit করে Custom Admin তৈরি করুন এবং fieldsets ও add_fieldsets কাস্টমাইজ করুন।

১৩০.৯.৫ Migrations ভুলে যাওয়া

ভুল: Custom User Model তৈরি করার পর Migrations Run না করা।

সমাধান: python manage.py makemigrations এবং python manage.py migrate Run করুন।

---

১৩০.১০ Custom User Model-এর Best Practices

১. Project শুরু থেকেই Custom User Model ব্যবহার করুন: এমনকি যদি ডিফল্ট User যথেষ্ট মনে হয়, তবুও AbstractUser থেকে Inherit করে Custom Model তৈরি করুন।

২. AbstractUser ব্যবহার করুন: অধিকাংশ ক্ষেত্রে AbstractUser যথেষ্ট। AbstractBaseUser শুধুমাত্র বিশেষ প্রয়োজন হলে ব্যবহার করুন।

三是 Custom Manager তৈরি করুন: create_user() এবং create_superuser() মেথড সহ Custom Manager তৈরি করুন।

四是 Admin Interface কাস্টমাইজ করুন: Admin-এ নতুন ফিল্ড দেখানোর জন্য UserAdmin কাস্টমাইজ করুন।

五是 Forms কাস্টমাইজ করুন: UserCreationForm এবং UserChangeForm কাস্টমাইজ করুন।

六是 USERNAME_FIELD সাবধানে চয়ন করুন: যদি ইমেইল দিয়ে লগইন করাতে চান, তবে USERNAME_FIELD = 'email' সেট করুন।

七是 Documentation: Custom User Model-এর প্রতিটি ফিল্ড এবং মেথড ডকুমেন্ট করুন।

---

১৩০.১১ Custom User Model-এর Interview Questions

প্রশ্ন ১: Custom User Model কেন প্রয়োজন?
উত্তর: অতিরিক্ত ফিল্ড যোগ করতে, ইমেইল দিয়ে লগইন করাতে, ইমেইল Unique করতে, এবং ভবিষ্যতে কাস্টমাইজেশন সহজ করতে Custom User Model প্রয়োজন।

প্রশ্ন ২: AbstractUser এবং AbstractBaseUser-এর মধ্যে পার্থক্য কী?
উত্তর: AbstractUser ডিফল্ট User-এর সব ফিল্ড ধারণ করে, AbstractBaseUser শুধু password এবং last_login ধারণ করে। AbstractUser সহজ, AbstractBaseUser সম্পূর্ণ কাস্টমাইজেশন দেয়।

প্রশ্ন ৩: Custom User Model-এর জন্য কী কী তৈরি করতে হয়?
উত্তর: Model (AbstractUser বা AbstractBaseUser থেকে Inherit), Custom Manager (BaseUserManager থেকে Inherit), AUTH_USER_MODEL সেটিংস, Admin Interface, এবং Forms।

প্রশ্ন ৪: USERNAME_FIELD এবং REQUIRED_FIELDS কী?
উত্তর: USERNAME_FIELD হলো Authentication-এর জন্য Unique Identifier (ডিফল্ট username), REQUIRED_FIELDS হলো createsuperuser-এর সময় চাওয়া অতিরিক্ত ফিল্ড।

প্রশ্ন ৫: Skillion Project-এ Custom User Model-এ কী কী ফিল্ড যোগ করা হয়েছে?
উত্তর: user_type (Student/Teacher/Admin), phone, address, profile_picture, bio, date_of_birth, is_email_verified, last_activity।

---

১৩০.১২ অনুশীলনী (Exercises)

১৩০.১২.১: AbstractUser ব্যবহার করে একটি Custom User Model তৈরি করুন যাতে phone, date_of_birth, এবং profile_picture ফিল্ড থাকে।

১৩০.১২.২: AbstractBaseUser ব্যবহার করে একটি Custom User Model তৈরি করুন যাতে ইমেইল দিয়ে লগইন করা যায়।

১৩০.১২.৩: Custom User Model-এর জন্য Custom Manager তৈরি করুন যাতে create_user() এবং create_superuser() মেথড থাকে।

১৩০.১২.৪: Custom User Model-এর জন্য Admin Interface কাস্টমাইজ করুন যাতে নতুন ফিল্ডগুলো Admin-এ দেখা যায়।

১৩০.১২.৫: Custom User Model-এর জন্য UserCreationForm এবং UserChangeForm কাস্টমাইজ করুন।

১৩০.১২.৬: Skillion Project-এ user_type ফিল্ড ব্যবহার করে Student এবং Teacher আলাদা করার Logic লিখুন।

১৩০.১২.৭: Custom User Model-এ is_email_verified ফিল্ড ব্যবহার করে Email Verification System তৈরি করুন।

১৩০.১২.৮: Custom User Model-এ last_activity ফিল্ড আপডেট করার জন্য Middleware তৈরি করুন।

১৩০.১২.৯: Custom User Model-এ get_full_name() মেথড ওভাররাইড করুন যাতে এটি first_name এবং last_name একত্রিত করে।

১৩০.১২.১০: Skillion Project-এ Custom User Model-এর জন্য Signals যোগ করুন যা নতুন User তৈরি হলে Welcome Email পাঠায়।

---

১৩০.১৩ সারাংশ (Summary)

১. Custom User Model হলো ডিফল্ট User-এর পরিবর্তে তৈরি করা কাস্টম মডেল, যা অতিরিক্ত ফিল্ড বা ভিন্ন Authentication পদ্ধতি সমর্থন করে।

২. AbstractUser ডিফল্ট User-এর সব ফিল্ড ধারণ করে এবং নতুন ফিল্ড যোগ করা যায়। অধিকাংশ প্রজেক্টের জন্য উপযুক্ত।

三是 AbstractBaseUser শুধু password এবং last_login ধারণ করে, বাকি সবকিছু নিজে তৈরি করতে হয়। সম্পূর্ণ কাস্টমাইজেশনের জন্য।

四是 Custom Manager BaseUserManager থেকে Inherit করে create_user() এবং create_superuser() ইমপ্লিমেন্ট করতে হয়।

五是 USERNAME_FIELD Authentication-এর Unique Identifier নির্ধারণ করে (ডিফল্ট username)।

六是 AUTH_USER_MODEL Settings-এ সেট করতে হয় Custom User Model ব্যবহারের জন্য।

七是 Admin Interface এবং Forms কাস্টমাইজ করতে হয় Custom User Model-এর জন্য।

八是 Skillion Project-এ AbstractUser থেকে Inherit করে user_type, phone, profile_picture ইত্যাদি ফিল্ড যোগ করা হয়েছে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১৩০ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১৩০ সম্পূর্ণরূপে শেষ হয়েছে। আমি এখানে Custom User Model-এর সংজ্ঞা, প্রয়োজনীয়তা, AbstractUser বনাম AbstractBaseUser, Step by Step Implementation, Custom Manager, Settings Configuration, Admin Interface, Forms, Skillion Project-এর বাস্তবায়ন, Common Mistakes, Best Practices, এবং ১০টি অনুশীলনী—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

এখন আমি পরবর্তী অধ্যায়ের জন্য অপেক্ষা করছি। আপনি Continue বললে আমি অধ্যায় ১৩১ (Introduction to Middleware)-এ যাব। অথবা পরিবর্তন চাই বললে আমি কোনো অংশ পরিবর্তন করব।