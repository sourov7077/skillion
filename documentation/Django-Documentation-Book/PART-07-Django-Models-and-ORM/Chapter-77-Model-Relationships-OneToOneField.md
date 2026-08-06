অধ্যায় ৭৭: Model Relationships (OneToOneField)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে ManyToManyField সম্পর্কে বিস্তারিত জানলাম। এখন OneToOneField (ওয়ান-টু-ওয়ান ফিল্ড) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। OneToOneField হলো Django-র একটি Relationship Field যা One-to-One (এক-থেকে-এক) সম্পর্ক তৈরি করে। এই অধ্যায়ে আমরা OneToOneField-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• OneToOneField কী এবং কেন এটি দরকার
• OneToOneField Syntax
• on_delete Options
• related_name
• parent_link
• OneToOneField Methods
• Reverse Relations
• OneToOneField-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭৭.১ OneToOneField কী?

৭৭.১.১ OneToOneField-এর সংজ্ঞা

OneToOneField (ওয়ান-টু-ওয়ান ফিল্ড) হলো Django-র একটি Relationship Field যা One-to-One (এক-থেকে-এক) সম্পর্ক তৈরি করে। এটি একটি Model-কে অন্য Model-এর সাথে সংযুক্ত করে, যেখানে প্রতিটি Record অন্য Model-এর একটি Record-এর সাথে সম্পর্কিত।

সহজ ভাষায়: OneToOneField হলো এক-থেকে-এক সংযোগ—একটি User-এর একটি Profile থাকতে পারে এবং একটি Profile শুধু একটি User-এর হতে পারে।

৭৭.১.2 OneToOneField-এর সাদৃশ্য (Analogy)

OneToOneField বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: প্রতিটি ব্যক্তি (Person) এর একটি পাসপোর্ট (Passport) থাকে, এবং প্রতিটি পাসপোর্ট শুধু একটি ব্যক্তির হতে পারে।

OneToOneField ঠিক তেমনই—এটি এক-থেকে-এক সম্পর্ক তৈরি করে।

৭৭.১.3 OneToOneField-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
One-to-One প্রতিটি Record অন্য Model-এর এক Record-এর সাথে সম্পর্কিত
Primary Key Optionally primary_key=True
Reverse Relation related_name দিয়ে Reverse Access
Parent Link Inheritance-এর জন্য parent_link

৭৭.১.4 OneToOneField vs ForeignKey

দিক OneToOneField ForeignKey
Relationship One-to-One One-to-Many
Unique স্বয়ংক্রিয় Unique unique=True দিতে হবে
Reverse One object Many objects
Use Case Profile, Settings Posts, Comments

---

৭৭.2 OneToOneField Syntax

৭৭.২.১ Basic Syntax

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(
        User,  # Related Model
        on_delete=models.CASCADE,  # Delete Behavior
        related_name='profile',  # Reverse relation name
    )
    bio = models.TextField(blank=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True)
    phone = models.CharField(max_length=15, blank=True)
    address = models.TextField(blank=True)
    
    def __str__(self):
        return f"{self.user.username}'s Profile"
```

৭৭.২.2 OneToOneField-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.db import models
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model Module ইম্পোর্ট করার জন্য।

───────────
Line 2: from django.contrib.auth.models import User
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User Model ইম্পোর্ট করার জন্য।

───────────
Lines 4-6: class Profile(models.Model):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Profile Model তৈরি করার জন্য।

───────────
Line 7: user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='profile')
──────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
OneToOneField তৈরি করার জন্য।

───────────
Word 1: user
━━━━━━━━━━━━━━
অর্থ: Field Name
উদ্দেশ্য: OneToOneField-এর নাম

───────────
Word 2: models.OneToOneField
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: One-to-One Field
উদ্দেশ্য: One-to-One সম্পর্ক

───────────
Word 3: User
━━━━━━━━━━━━━
অর্থ: Related Model
উদ্দেশ্য: কোন Model-এর সাথে সম্পর্ক

───────────
Word 4: on_delete=models.CASCADE
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Delete Behavior
উদ্দেশ্য: Parent ডিলিট হলে Child ডিলিট হবে

───────────
Word 5: related_name='profile'
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Reverse Relation Name
উদ্দেশ্য: User থেকে Profile-এ যাওয়ার নাম

───────────
SQL Generated:

```sql
CREATE TABLE profiles (
    id INTEGER PRIMARY KEY,
    user_id INTEGER UNIQUE REFERENCES auth_user(id),
    bio TEXT,
    phone VARCHAR(15)
);
```

---

৭৭.3 on_delete Options

৭৭.৩.১ on_delete with OneToOneField

```python
from django.db import models
from django.contrib.auth.models import User

# CASCADE - User deleted → Profile deleted
class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='profile'
    )
    bio = models.TextField()

# PROTECT - User cannot be deleted if Profile exists
class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.PROTECT,
        related_name='profile'
    )
    bio = models.TextField()

# SET_NULL - User deleted → Profile.user becomes NULL
class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.SET_NULL,
        null=True,
        related_name='profile'
    )
    bio = models.TextField()

# SET_DEFAULT - User deleted → Profile.user becomes default
class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.SET_DEFAULT,
        default=1,  # Default user ID
        related_name='profile'
    )
    bio = models.TextField()
```

---

৭৭.4 related_name

৭৭.৪.১ related_name with OneToOneField

```python
from django.db import models
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='profile'  # Reverse relation name
    )
    bio = models.TextField()

# Usage
user = User.objects.get(id=1)
profile = user.profile  # Get profile
print(profile.bio)

# Create profile
profile = Profile.objects.create(
    user=user,
    bio='Hello World'
)
```

৭৭.৪.২ Without related_name

```python
class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE
        # No related_name
    )

# Usage
user = User.objects.get(id=1)
profile = user.profile  # Still works (default)
# Django uses model name lowercase
```

---

৭৭.5 parent_link

৭৭.৫.১ parent_link কী?

parent_link Inheritance-এ Parent Model-এর Link তৈরি করে।

```python
from django.db import models
from django.contrib.auth.models import User

class Profile(User):
    # parent_link creates link to parent User
    user_ptr = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        parent_link=True,
        related_name='profile'
    )
    bio = models.TextField()
    avatar = models.ImageField(upload_to='avatars/')

# Usage
profile = Profile.objects.create(
    username='john_doe',
    email='john@example.com',
    bio='Hello World'
)

# Access User fields
print(profile.username)  # john_doe
print(profile.email)     # john@example.com
print(profile.bio)       # Hello World
```

---

৭৭.6 OneToOneField Methods

৭৭.৬.१ Forward Methods

```python
# Get related object
user = User.objects.get(id=1)
profile = user.profile  # Get profile

# Set related object
profile = Profile.objects.create(user=user, bio='Hello')
# or
user.profile = profile
user.save()

# Remove relation (set to NULL if null=True)
user.profile = None
user.save()
```

৭৭.৬.२ Reverse Methods

```python
# Get user from profile
profile = Profile.objects.get(id=1)
user = profile.user  # Get user

# Create with reverse
user = User.objects.create(username='john')
profile = Profile.objects.create(user=user, bio='Hello')

# Or use related_name
profile = Profile.objects.create(bio='Hello')
profile.user = user
profile.save()
```

---

৭৭.7 Reverse Relations

৭৭.৭.१ Reverse Relation Example

```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='profile'
    )
    bio = models.TextField()
    avatar = models.ImageField(upload_to='avatars/')
    phone = models.CharField(max_length=15)
    address = models.TextField()
    birth_date = models.DateField(null=True, blank=True)

class Settings(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='settings'
    )
    theme = models.CharField(max_length=20, default='light')
    language = models.CharField(max_length=10, default='en')
    notifications = models.BooleanField(default=True)

# views.py
def user_profile(request, user_id):
    user = get_object_or_404(User, id=user_id)
    
    # Get related objects
    profile = user.profile  # OneToOne
    settings = user.settings  # OneToOne
    
    return render(request, 'profile.html', {
        'user': user,
        'profile': profile,
        'settings': settings,
    })
```

---

৭৭.8 OneToOneField-এর ব্যবহারিক উদাহরণ

৭৭.৮.१ Complete User Profile

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.db.models.signals import post_save
from django.dispatch import receiver

class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='profile'
    )
    bio = models.TextField(max_length=500, blank=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True, null=True)
    phone = models.CharField(max_length=15, blank=True)
    address = models.TextField(max_length=200, blank=True)
    birth_date = models.DateField(null=True, blank=True)
    website = models.URLField(blank=True)
    twitter = models.CharField(max_length=50, blank=True)
    github = models.CharField(max_length=50, blank=True)
    linkedin = models.CharField(max_length=50, blank=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return f"{self.user.username}'s Profile"
    
    def get_full_name(self):
        return self.user.get_full_name()
    
    def get_avatar_url(self):
        if self.avatar:
            return self.avatar.url
        return '/static/images/default-avatar.png'

class UserSettings(models.Model):
    THEME_CHOICES = [
        ('light', 'Light'),
        ('dark', 'Dark'),
        ('system', 'System'),
    ]
    
    LANGUAGE_CHOICES = [
        ('en', 'English'),
        ('bn', 'Bengali'),
        ('hi', 'Hindi'),
    ]
    
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='settings'
    )
    theme = models.CharField(
        max_length=10,
        choices=THEME_CHOICES,
        default='light'
    )
    language = models.CharField(
        max_length=10,
        choices=LANGUAGE_CHOICES,
        default='en'
    )
    email_notifications = models.BooleanField(default=True)
    push_notifications = models.BooleanField(default=True)
    newsletter = models.BooleanField(default=False)
    privacy = models.CharField(
        max_length=10,
        choices=[
            ('public', 'Public'),
            ('private', 'Private'),
            ('friends', 'Friends Only'),
        ],
        default='public'
    )
    
    def __str__(self):
        return f"{self.user.username}'s Settings"

# Signals - Auto create profile and settings
@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)
        UserSettings.objects.create(user=instance)

@receiver(post_save, sender=User)
def save_user_profile(sender, instance, **kwargs):
    instance.profile.save()
    instance.settings.save()
```

৭৭.৮.2 View with OneToOneField

```python
# views.py
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from .models import Profile, UserSettings
from .forms import ProfileForm, SettingsForm

@login_required
def profile_view(request, username):
    user = get_object_or_404(User, username=username)
    profile = user.profile
    settings = user.settings
    
    return render(request, 'accounts/profile.html', {
        'user': user,
        'profile': profile,
        'settings': settings,
    })

@login_required
def profile_edit(request):
    profile = request.user.profile
    settings = request.user.settings
    
    if request.method == 'POST':
        profile_form = ProfileForm(request.POST, request.FILES, instance=profile)
        settings_form = SettingsForm(request.POST, instance=settings)
        
        if profile_form.is_valid() and settings_form.is_valid():
            profile_form.save()
            settings_form.save()
            messages.success(request, 'Profile updated successfully!')
            return redirect('profile', username=request.user.username)
    else:
        profile_form = ProfileForm(instance=profile)
        settings_form = SettingsForm(instance=settings)
    
    return render(request, 'accounts/profile_edit.html', {
        'profile_form': profile_form,
        'settings_form': settings_form,
    })
```

৭৭.৮.3 Admin

```python
# admin.py
from django.contrib import admin
from django.contrib.auth.admin import UserAdmin
from django.contrib.auth.models import User
from .models import Profile, UserSettings

class ProfileInline(admin.StackedInline):
    model = Profile
    can_delete = False

class SettingsInline(admin.StackedInline):
    model = UserSettings
    can_delete = False

class CustomUserAdmin(UserAdmin):
    inlines = [ProfileInline, SettingsInline]

admin.site.unregister(User)
admin.site.register(User, CustomUserAdmin)
admin.site.register(Profile)
admin.site.register(UserSettings)
```

---

───────────

📝 সারাংশ (Summary)

· OneToOneField One-to-One সম্পর্ক তৈরি করে
· on_delete Parent ডিলিট হলে কী হবে তা নির্ধারণ করে
· CASCADE Parent ডিলিট হলে Child ডিলিট হয়
· related_name Reverse Relation-এর নাম
· parent_link Inheritance-এ Parent Link
· Reverse Relation User থেকে Profile-এ যাওয়া

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
on_delete ভুলে যাওয়া সব OneToOneField-এ on_delete দিন
related_name ভুলে যাওয়া নামের সংঘর্ষ এড়াতে দিন
null=True ভুলে যাওয়া Optional হলে দিন
Signal ভুলে যাওয়া Auto Create-এর জন্য Signal দরকার

---

💡 পেশাদার টিপস (Professional Tips)

১. Signal ব্যবহার করুন: User তৈরি হলে Auto Profile তৈরি করুন।

```python
@receiver(post_save, sender=User)
def create_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)
```

২. related_name ব্যবহার করুন: Reverse Relation-এর জন্য।

```python
user = models.OneToOneField(User, related_name='profile')
```

৩. Inline Admin ব্যবহার করুন: Admin-এ Profile দেখানোর জন্য।

```python
class ProfileInline(admin.StackedInline):
    model = Profile
```

---

🏋️ ব্যায়াম (Exercises)

১. User এবং Profile Model তৈরি করুন (OneToOneField)।

২. on_delete=CASCADE ব্যবহার করুন।

৩. related_name ব্যবহার করুন।

৪. Signal ব্যবহার করে Auto Profile তৈরি করুন।

৫. Admin-এ Inline দেখান।

---

🛠️ मिनि प्रজেক্ট (Mini Project)

প্রজেক্ট: User Profile

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.db.models.signals import post_save

class Profile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='profile')
    bio = models.TextField(blank=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True)
    phone = models.CharField(max_length=15, blank=True)

def create_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)

post_save.connect(create_profile, sender=User)

# views.py
def profile(request):
    profile = request.user.profile
    return render(request, 'profile.html', {'profile': profile})

# admin.py
class ProfileInline(admin.StackedInline):
    model = Profile

class UserAdmin(admin.ModelAdmin):
    inlines = [ProfileInline]
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ OneToOneField:

```python
# accounts/models.py
from django.db import models
from django.contrib.auth.models import User
from django.db.models.signals import post_save

class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='profile'
    )
    bio = models.TextField(max_length=500, blank=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True, null=True)
    phone = models.CharField(max_length=15, blank=True)
    address = models.TextField(max_length=200, blank=True)
    birth_date = models.DateField(null=True, blank=True)
    role = models.CharField(
        max_length=20,
        choices=[
            ('student', 'Student'),
            ('teacher', 'Teacher'),
            ('admin', 'Admin'),
        ],
        default='student'
    )
    is_verified = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return f"{self.user.username}'s Profile"

class Student(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='student'
    )
    student_id = models.CharField(max_length=20, unique=True)
    enrolled_courses = models.ManyToManyField(
        'courses.Course',
        through='enrollments.Enrollment',
        related_name='students'
    )
    progress = models.IntegerField(default=0)
    
    def __str__(self):
        return f"{self.user.username} (Student)"

class Teacher(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='teacher'
    )
    teacher_id = models.CharField(max_length=20, unique=True)
    department = models.CharField(max_length=100)
    designation = models.CharField(max_length=100)
    specialization = models.CharField(max_length=200)
    courses = models.ManyToManyField(
        'courses.Course',
        related_name='teachers'
    )
    
    def __str__(self):
        return f"{self.user.username} (Teacher)"

# Signals
@receiver(post_save, sender=User)
def create_user_profile(sender, instance, created, **kwargs):
    if created:
        Profile.objects.create(user=instance)

@receiver(post_save, sender=User)
def save_user_profile(sender, instance, **kwargs):
    instance.profile.save()
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: OneToOneField কী?

উত্তর: OneToOneField হলো Django-র একটি Relationship Field যা One-to-One সম্পর্ক তৈরি করে। প্রতিটি Record অন্য Model-এর একটি Record-এর সাথে সম্পর্কিত।

---

প্রশ্ন ২: OneToOneField এবং ForeignKey-এর মধ্যে পার্থক্য কী?

উত্তর: OneToOneField One-to-One সম্পর্ক (এক User → এক Profile), ForeignKey One-to-Many সম্পর্ক (এক Category → অনেক Post)।

---

প্রশ্ন ৩: on_delete Options কী কী?

উত্তর: CASCADE, PROTECT, SET_NULL, SET_DEFAULT, SET(), DO_NOTHING, RESTRICT।

---

প্রশ্ন ৪: related_name কী?

উত্তর: related_name Reverse Relation-এর নাম নির্ধারণ করে। User থেকে Profile-এ যাওয়ার নাম।

---

প্রশ্ন ৫: Signal কেন ব্যবহার করবেন?

উত্তর: Signal User তৈরি হলে Auto Profile তৈরি করতে। post_save Signal ব্যবহার করা হয়।

---

প্রশ্ন ৬: parent_link কী?

উত্তর: parent_link Inheritance-এ Parent Model-এর Link তৈরি করে। Multi-table Inheritance-এর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৭: OneToOneField-এ null=True কী?

উত্তর: null=True Profile-এ User NULL হতে পারে (যদি SET_NULL ব্যবহার করা হয়)।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 77 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই