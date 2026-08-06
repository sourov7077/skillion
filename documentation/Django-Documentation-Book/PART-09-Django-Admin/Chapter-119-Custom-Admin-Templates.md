━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৯: অ্যাডমিন কাস্টম ফর্ম এবং ফর্মসেট (Admin Custom Forms and Formsets)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা অ্যাডমিন পারমিশন এবং নিরাপত্তা সম্পর্কে শিখেছি। এই অধ্যায়ে আমরা অ্যাডমিনের অত্যন্ত গুরুত্বপূর্ণ একটি ফিচার — কাস্টম ফর্ম এবং ফর্মসেট — নিয়ে বিস্তারিত আলোচনা করব। Django অ্যাডমিন ডিফল্টভাবে মডেলের উপর ভিত্তি করে ফর্ম তৈরি করে, কিন্তু আপনি চাইলে সম্পূর্ণ কাস্টম ফর্ম এবং ফর্মসেট ব্যবহার করতে পারেন যা ডেটা ভ্যালিডেশন, প্রসেসিং, এবং ইউজার ইন্টারফেসের উপর সম্পূর্ণ কন্ট্রোল দেয়।

📌 এই অধ্যায়ে যা যা শিখবেন:
• অ্যাডমিনে কাস্টম ফর্ম ব্যবহারের পদ্ধতি
• ModelForm কাস্টমাইজেশন
• ফর্ম ফিল্ড কাস্টমাইজেশন (widgets, help_text, labels)
• কাস্টম ফর্ম ভ্যালিডেশন (clean(), clean_<field>())
• ফর্মে কাস্টম মেথড যোগ করা
• অ্যাডমিনে ফর্ম ভ্যালিডেশন এরর হ্যান্ডলিং
• ইনলাইন ফর্মসেট কাস্টমাইজেশন
• BaseInlineFormSet ব্যবহার
• ফর্মসেট ভ্যালিডেশন
• ফর্মসেটে কাস্টম লজিক
• get_form() মেথড ওভাররাইড
• formfield_for_foreignkey() এবং formfield_for_manytomany()
• formfield_overrides ব্যবহার
• ফর্মে কাস্টম উইজেট ব্যবহার
• ফর্মে JavaScript এবং CSS যোগ করা
• ফর্ম পারফরম্যান্স অপটিমাইজেশন
• Skillion প্রজেক্টে কাস্টম ফর্ম ইমপ্লিমেন্টেশন

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১৯.১ অ্যাডমিনে কাস্টম ফর্ম ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.১.১ কেন কাস্টম ফর্ম ব্যবহার করবেন?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django অ্যাডমিন ডিফল্টভাবে ModelForm ব্যবহার করে যা মডেলের ফিল্ডের উপর ভিত্তি করে ফর্ম তৈরি করে। কিন্তু অনেক সময় ডিফল্ট ফর্ম যথেষ্ট নয়। কাস্টম ফর্ম ব্যবহারের কারণ:

১. কাস্টম ভ্যালিডেশন: জটিল ভ্যালিডেশন লজিক যোগ করা
২. অতিরিক্ত ফিল্ড: মডেলে নেই এমন ফিল্ড যোগ করা
৩. কাস্টম উইজেট: বিশেষ UI এলিমেন্ট ব্যবহার করা
৪. ডেটা ট্রান্সফর্মেশন: সেভের আগে ডেটা পরিবর্তন করা
৫. ডাইনামিক ফিল্ড: ইউজারের ইনপুটের উপর ভিত্তি করে ফিল্ড পরিবর্তন করা

Django Source Code থেকে:

```python
# django/contrib/admin/options.py

class ModelAdmin(BaseModelAdmin):
    form = forms.ModelForm  # ডিফল্ট ফর্ম
    
    def get_form(self, request, obj=None, **kwargs):
        """Return a Form class for use in the admin change form."""
        if self.form:
            return self.form
        # ডিফল্ট ModelForm তৈরি
        return modelform_factory(self.model, **defaults)
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.১.২ বেসিক কাস্টম ফর্ম তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# forms.py
from django import forms
from django.core.exceptions import ValidationError
from django.utils import timezone
from .models import Post, Comment

class PostForm(forms.ModelForm):
    """
    Post মডেলের জন্য কাস্টম ফর্ম
    """
    
    # ১. অতিরিক্ত ফিল্ড (মডেলে নেই)
    confirm_publish = forms.BooleanField(
        label="I confirm this post is ready for publication",
        required=False,
        help_text="Check this box to confirm you want to publish this post."
    )
    
    # ২. কাস্টম উইজেট সহ ফিল্ড
    content = forms.CharField(
        widget=forms.Textarea(attrs={
            'rows': 20,
            'cols': 80,
            'class': 'vLargeTextField',
            'placeholder': 'Write your post content here...'
        }),
        help_text="Write your post content. Minimum 100 characters."
    )
    
    # ৩. কাস্টম চয়েস ফিল্ড
    priority = forms.ChoiceField(
        choices=[
            ('low', 'Low Priority'),
            ('medium', 'Medium Priority'),
            ('high', 'High Priority'),
        ],
        widget=forms.RadioSelect,
        initial='medium',
        required=True,
    )
    
    class Meta:
        model = Post
        fields = '__all__'  # অথবা ['title', 'content', 'author', 'status']
        # exclude = ('slug',)  # অথবা exclude ব্যবহার
        
        # ৪. উইজেট কাস্টমাইজেশন
        widgets = {
            'title': forms.TextInput(attrs={
                'class': 'vTextField',
                'placeholder': 'Enter post title...',
                'style': 'font-size: 18px; font-weight: bold;'
            }),
            'status': forms.Select(attrs={
                'class': 'vSelectField'
            }),
            'published_at': forms.DateTimeInput(attrs={
                'type': 'datetime-local',
                'class': 'vDateTimeField'
            }),
        }
        
        # ৫. লেবেল কাস্টমাইজেশন
        labels = {
            'title': 'Post Title',
            'content': 'Post Content',
            'author': 'Author',
            'status': 'Publication Status',
            'published_at': 'Publish Date and Time',
        }
        
        # ৬. হেল্প টেক্সট
        help_texts = {
            'title': 'Choose a clear and descriptive title for your post.',
            'content': 'Write your post content here. Use proper formatting.',
            'status': 'Select the current status of this post.',
        }
    
    # ৭. ফিল্ড-লেভেল ভ্যালিডেশন
    def clean_title(self):
        """টাইটেল ভ্যালিডেশন"""
        title = self.cleaned_data.get('title')
        
        # খালি চেক
        if not title:
            raise ValidationError("Title cannot be empty.")
        
        # দৈর্ঘ্য চেক
        if len(title) < 5:
            raise ValidationError("Title must be at least 5 characters long.")
        
        # অনন্য চেক (যদি বিদ্যমান পোস্টের জন্য)
        if self.instance and self.instance.pk:
            # এডিট মোডে
            if Post.objects.filter(title=title).exclude(pk=self.instance.pk).exists():
                raise ValidationError("A post with this title already exists.")
        else:
            # নিউ পোস্ট
            if Post.objects.filter(title=title).exists():
                raise ValidationError("A post with this title already exists.")
        
        return title
    
    def clean_content(self):
        """কন্টেন্ট ভ্যালিডেশন"""
        content = self.cleaned_data.get('content')
        
        if len(content) < 100:
            raise ValidationError(
                f"Content must be at least 100 characters long. "
                f"Current length: {len(content)} characters."
            )
        
        # স্প্যাম চেক
        spam_words = ['viagra', 'casino', 'porn', 'lottery', 'click here']
        for word in spam_words:
            if word in content.lower():
                raise ValidationError(f"Content contains spam word: {word}")
        
        return content
    
    def clean_published_at(self):
        """পাবলিশ ডেট ভ্যালিডেশন"""
        published_at = self.cleaned_data.get('published_at')
        status = self.cleaned_data.get('status')
        
        if status == 'published' and not published_at:
            raise ValidationError("Published posts must have a publish date.")
        
        if published_at and published_at < timezone.now():
            raise ValidationError("Publish date cannot be in the past.")
        
        return published_at
    
    # ৮. ফর্ম-লেভেল ভ্যালিডেশন
    def clean(self):
        """একাধিক ফিল্ডের সম্মিলিত ভ্যালিডেশন"""
        cleaned_data = super().clean()
        title = cleaned_data.get('title')
        content = cleaned_data.get('content')
        status = cleaned_data.get('status')
        confirm_publish = cleaned_data.get('confirm_publish')
        
        # টাইটেল এবং কন্টেন্টের সম্পর্ক
        if title and content:
            if title.lower() in content.lower():
                self.add_error('content', "Content should not contain the title verbatim.")
        
        # পাবলিশ কনফার্মেশন
        if status == 'published' and not confirm_publish:
            self.add_error('confirm_publish', "You must confirm before publishing.")
        
        return cleaned_data
    
    # ৯. কাস্টম সেভ লজিক
    def save(self, commit=True):
        """সেভ করার আগে ডেটা ট্রান্সফর্ম"""
        instance = super().save(commit=False)
        
        # পাবলিশ ডেট স্বয়ংক্রিয় সেট
        if self.cleaned_data.get('status') == 'published':
            if not instance.published_at:
                instance.published_at = timezone.now()
        
        # স্লাগ জেনারেট
        if not instance.slug:
            from django.utils.text import slugify
            instance.slug = slugify(instance.title)
        
        if commit:
            instance.save()
            self.save_m2m()  # ManyToMany ফিল্ডের জন্য
        
        return instance
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-2: ইমপোর্ট
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django import forms
from django.core.exceptions import ValidationError
```

· উদ্দেশ্য: ফর্ম এবং ভ্যালিডেশন ক্লাস ইমপোর্ট করা
· ValidationError: ভ্যালিডেশন এরর রেইজ করার জন্য

Line 4-6: ক্লাস ডেফিনেশন
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class PostForm(forms.ModelForm):
```

· উদ্দেশ্য: Post মডেলের জন্য কাস্টম ফর্ম তৈরি
· ModelForm: মডেল-ভিত্তিক ফর্মের বেস ক্লাস

Line 8-14: অতিরিক্ত ফিল্ড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
confirm_publish = forms.BooleanField(
    label="I confirm this post is ready for publication",
    required=False,
    help_text="Check this box to confirm you want to publish this post."
)
```

· উদ্দেশ্য: মডেলে নেই এমন একটি বুলিয়ান ফিল্ড যোগ করা
· required=False: ঐচ্ছিক ফিল্ড
· help_text: ইউজারকে সাহায্য করার জন্য টেক্সট

Line 16-23: কাস্টম উইজেট সহ ফিল্ড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
content = forms.CharField(
    widget=forms.Textarea(attrs={
        'rows': 20,
        'cols': 80,
        'class': 'vLargeTextField',
    }),
    help_text="Write your post content. Minimum 100 characters."
)
```

· উদ্দেশ্য: কাস্টম Textarea উইজেট ব্যবহার করা
· attrs: HTML অ্যাট্রিবিউট (rows, cols, class)

Line 25-34: কাস্টম চয়েস ফিল্ড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
priority = forms.ChoiceField(
    choices=[
        ('low', 'Low Priority'),
        ('medium', 'Medium Priority'),
        ('high', 'High Priority'),
    ],
    widget=forms.RadioSelect,
    initial='medium',
    required=True,
)
```

· উদ্দেশ্য: রেডিও বাটন সহ চয়েস ফিল্ড
· widget=forms.RadioSelect: ড্রপডাউনের পরিবর্তে রেডিও বাটন
· initial='medium': ডিফল্ট ভ্যালু

Line 36-53: Meta ক্লাস
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class Meta:
    model = Post
    fields = '__all__'
    widgets = {
        'title': forms.TextInput(attrs={'class': 'vTextField'}),
    }
    labels = {
        'title': 'Post Title',
    }
    help_texts = {
        'title': 'Choose a clear and descriptive title.',
    }
```

· model: কোন মডেলের জন্য ফর্ম
· fields: কোন ফিল্ড দেখাবে ('__all__' সব ফিল্ড)
· widgets: নির্দিষ্ট ফিল্ডের জন্য উইজেট কাস্টমাইজ
· labels: ফিল্ডের লেবেল কাস্টমাইজ
· help_texts: ফিল্ডের হেল্প টেক্সট

Line 55-66: clean_title() মেথড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def clean_title(self):
    title = self.cleaned_data.get('title')
    if not title:
        raise ValidationError("Title cannot be empty.")
    if len(title) < 5:
        raise ValidationError("Title must be at least 5 characters.")
    if Post.objects.filter(title=title).exists():
        raise ValidationError("A post with this title already exists.")
    return title
```

· উদ্দেশ্য: টাইটেল ফিল্ডের ভ্যালিডেশন
· clean_<field_name>(): নির্দিষ্ট ফিল্ডের জন্য ভ্যালিডেশন মেথড
· self.cleaned_data.get(): পরিষ্কার করা ডেটা পাওয়া
· raise ValidationError: এরর রেইজ করা
· return title: ক্লিন করা ডেটা রিটার্ন

Line 68-82: clean_content() মেথড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def clean_content(self):
    content = self.cleaned_data.get('content')
    if len(content) < 100:
        raise ValidationError("Content must be at least 100 characters.")
    spam_words = ['viagra', 'casino']
    for word in spam_words:
        if word in content.lower():
            raise ValidationError(f"Content contains spam word: {word}")
    return content
```

· উদ্দেশ্য: কন্টেন্ট ভ্যালিডেশন
· স্প্যাম চেক: স্প্যাম ওয়ার্ড খোঁজা

Line 84-96: clean() মেথড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def clean(self):
    cleaned_data = super().clean()
    title = cleaned_data.get('title')
    content = cleaned_data.get('content')
    status = cleaned_data.get('status')
    confirm_publish = cleaned_data.get('confirm_publish')
    
    if title and content and title.lower() in content.lower():
        self.add_error('content', "Content should not contain the title.")
    
    if status == 'published' and not confirm_publish:
        self.add_error('confirm_publish', "You must confirm before publishing.")
    
    return cleaned_data
```

· উদ্দেশ্য: ফর্ম-লেভেল ভ্যালিডেশন (একাধিক ফিল্ডের সম্পর্ক)
· super().clean(): প্যারেন্ট ক্লাসের clean() কল
· self.add_error(): নির্দিষ্ট ফিল্ডে এরর যোগ করা

Line 98-112: save() মেথড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def save(self, commit=True):
    instance = super().save(commit=False)
    if self.cleaned_data.get('status') == 'published':
        if not instance.published_at:
            instance.published_at = timezone.now()
    if not instance.slug:
        instance.slug = slugify(instance.title)
    if commit:
        instance.save()
        self.save_m2m()
    return instance
```

· উদ্দেশ্য: সেভ করার আগে ডেটা ট্রান্সফর্ম
· commit=False: ডেটাবেসে সেভ না করে শুধু ইনস্ট্যান্স তৈরি
· instance.save(): ডেটাবেসে সেভ
· save_m2m(): ManyToMany ফিল্ড সেভ

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.১.৩ অ্যাডমিনে কাস্টম ফর্ম ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# admin.py
from django.contrib import admin
from .models import Post
from .forms import PostForm

class PostAdmin(admin.ModelAdmin):
    # ১. কাস্টম ফর্ম ব্যবহার
    form = PostForm
    
    # ২. ফর্ম কাস্টমাইজেশন
    fieldsets = (
        ('Main Content', {
            'fields': ('title', 'content')
        }),
        ('Publication', {
            'fields': ('status', 'published_at', 'confirm_publish')
        }),
        ('Metadata', {
            'fields': ('author', 'priority', 'category'),
            'classes': ('collapse',)
        }),
    )
    
    # ৩. ফর্মে কাস্টম কনটেক্সট যোগ
    def get_form(self, request, obj=None, **kwargs):
        """
        ফর্ম ক্লাস কাস্টমাইজ
        """
        form = super().get_form(request, obj, **kwargs)
        
        # ইউজারভিত্তিক ফিল্ড কাস্টমাইজ
        if not request.user.is_superuser:
            # সাধারণ ইউজার priority ফিল্ড দেখতে পারে না
            if 'priority' in form.base_fields:
                del form.base_fields['priority']
        
        # obj থাকলে (এডিট মোডে) কিছু ফিল্ড ডিসেবল
        if obj:
            form.base_fields['author'].disabled = True
            form.base_fields['created_at'].disabled = True
        
        return form
    
    # ৪. ForeignKey ফিল্ড কাস্টমাইজ
    def formfield_for_foreignkey(self, db_field, request, **kwargs):
        """
        ForeignKey ফিল্ডের জন্য কাস্টম কোয়েরিসেট
        """
        if db_field.name == "author":
            # শুধু স্টাফ ইউজার দেখানো
            kwargs["queryset"] = User.objects.filter(is_staff=True)
        return super().formfield_for_foreignkey(db_field, request, **kwargs)
    
    # ৫. ManyToMany ফিল্ড কাস্টমাইজ
    def formfield_for_manytomany(self, db_field, request, **kwargs):
        """
        ManyToMany ফিল্ডের জন্য কাস্টম কোয়েরিসেট
        """
        if db_field.name == "tags":
            # শুধু অ্যাকটিভ ট্যাগ দেখানো
            kwargs["queryset"] = Tag.objects.filter(is_active=True)
        return super().formfield_for_manytomany(db_field, request, **kwargs)
    
    # ৬. ফর্মফিল্ড ওভাররাইড
    formfield_overrides = {
        models.TextField: {'widget': forms.Textarea(attrs={'rows': 10, 'cols': 80})},
        models.CharField: {'widget': forms.TextInput(attrs={'class': 'vTextField'})},
        models.DateTimeField: {'widget': forms.DateTimeInput(attrs={'type': 'datetime-local'})},
        models.BooleanField: {'widget': forms.CheckboxInput(attrs={'class': 'vBooleanField'})},
    }

admin.site.register(Post, PostAdmin)
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-4: ইমপোর্ট এবং ক্লাস
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.contrib import admin
from .models import Post
from .forms import PostForm

class PostAdmin(admin.ModelAdmin):
    form = PostForm  # কাস্টম ফর্ম ব্যবহার
```

· form = PostForm: ModelAdmin-এ কাস্টম ফর্ম সেট করা

Line 6-18: fieldsets
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
fieldsets = (
    ('Main Content', {
        'fields': ('title', 'content')
    }),
    ('Publication', {
        'fields': ('status', 'published_at', 'confirm_publish')
    }),
)
```

· উদ্দেশ্য: ফর্মটিকে সেকশনে ভাগ করা
· confirm_publish: কাস্টম ফর্মের ফিল্ড

Line 20-37: get_form() ওভাররাইড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def get_form(self, request, obj=None, **kwargs):
    form = super().get_form(request, obj, **kwargs)
    if not request.user.is_superuser:
        if 'priority' in form.base_fields:
            del form.base_fields['priority']
    if obj:
        form.base_fields['author'].disabled = True
    return form
```

· উদ্দেশ্য: ফর্ম ডাইনামিকভাবে কাস্টমাইজ করা
· super().get_form(): ডিফল্ট ফর্ম পাওয়া
· base_fields: ফর্মের ফিল্ড ডিকশনারি
· disabled = True: ফিল্ড ডিসেবল করা

Line 39-48: formfield_for_foreignkey()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def formfield_for_foreignkey(self, db_field, request, **kwargs):
    if db_field.name == "author":
        kwargs["queryset"] = User.objects.filter(is_staff=True)
    return super().formfield_for_foreignkey(db_field, request, **kwargs)
```

· উদ্দেশ্য: ForeignKey ফিল্ডের কোয়েরিসেট কাস্টমাইজ
· db_field.name: ফিল্ডের নাম চেক
· kwargs["queryset"]: কাস্টম কোয়েরিসেট সেট

Line 50-59: formfield_for_manytomany()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def formfield_for_manytomany(self, db_field, request, **kwargs):
    if db_field.name == "tags":
        kwargs["queryset"] = Tag.objects.filter(is_active=True)
    return super().formfield_for_manytomany(db_field, request, **kwargs)
```

· উদ্দেশ্য: ManyToMany ফিল্ডের কোয়েরিসেট কাস্টমাইজ

Line 61-67: formfield_overrides
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
formfield_overrides = {
    models.TextField: {'widget': forms.Textarea(attrs={'rows': 10, 'cols': 80})},
    models.CharField: {'widget': forms.TextInput(attrs={'class': 'vTextField'})},
}
```

· উদ্দেশ্য: নির্দিষ্ট মডেল ফিল্ড টাইপের জন্য কাস্টম উইজেট
· models.TextField: TextField-এর জন্য কাস্টম Textarea

---

১১৯.২ ফর্মসেট কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.২.১ BaseInlineFormSet ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# forms.py
from django.forms.models import BaseInlineFormSet
from django.core.exceptions import ValidationError

class CommentFormSet(BaseInlineFormSet):
    """
    Comment মডেলের জন্য কাস্টম ফর্মসেট
    """
    
    # ১. ফর্মসেট লেভেল ভ্যালিডেশন
    def clean(self):
        """
        সব ফর্মের ডেটা একসাথে ভ্যালিডেট
        """
        super().clean()
        
        # ১.১. ডুপ্লিকেট অথর চেক
        authors = []
        for form in self.forms:
            if form.cleaned_data and not form.cleaned_data.get('DELETE', False):
                author = form.cleaned_data.get('author')
                if author:
                    if author in authors:
                        raise ValidationError("Duplicate author names are not allowed.")
                    authors.append(author)
        
        # ১.২. খালি কন্টেন্ট চেক
        empty_content_count = 0
        for form in self.forms:
            if form.cleaned_data and not form.cleaned_data.get('DELETE', False):
                content = form.cleaned_data.get('content')
                if not content or len(content.strip()) == 0:
                    empty_content_count += 1
                    if empty_content_count > 1:
                        raise ValidationError("Multiple comments with empty content.")
        
        # ১.৩. মোট কমেন্ট সংখ্যা চেক
        total_comments = 0
        for form in self.forms:
            if form.cleaned_data and not form.cleaned_data.get('DELETE', False):
                total_comments += 1
        if total_comments > 10:
            raise ValidationError("A post can have at most 10 comments.")
    
    # ২. ফর্মসেট সেভ লজিক
    def save(self, commit=True):
        """
        ফর্মসেট সেভ করার সময় কাস্টম লজিক
        """
        instances = super().save(commit=False)
        
        # প্রতিটি ইনস্ট্যান্স প্রসেস
        for instance in instances:
            # অটো-ফিল্ড পপুলেট
            if hasattr(instance, 'author_ip'):
                instance.author_ip = self.request.META.get('REMOTE_ADDR')
            
            # স্প্যাম চেক
            if self.is_spam(instance.content):
                instance.is_approved = False
            
            # সেভ
            instance.save()
        
        # ManyToMany সেভ
        if commit:
            for instance in instances:
                instance.save_m2m()
        
        return instances
    
    def is_spam(self, content):
        """স্প্যাম ডিটেক্ট"""
        spam_keywords = ['viagra', 'casino', 'porn', 'lottery']
        for keyword in spam_keywords:
            if keyword in content.lower():
                return True
        return False
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.২.২ ইনলাইনে কাস্টম ফর্মসেট ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# admin.py
from django.contrib import admin
from .models import Post, Comment
from .forms import CommentFormSet

class CommentInline(admin.TabularInline):
    """
    Comment ইনলাইন — কাস্টম ফর্মসেট সহ
    """
    model = Comment
    formset = CommentFormSet  # কাস্টম ফর্মসেট
    
    # ১. ফর্মসেট কনফিগারেশন
    extra = 1
    max_num = 10
    min_num = 0
    can_delete = True
    can_add = True
    
    # ২. ফিল্ড কনফিগারেশন
    fields = ('author', 'content', 'is_approved')
    readonly_fields = ('created_at',)
    ordering = ('-created_at',)
    
    # ৩. ফর্মসেটে request পাস
    def get_formset(self, request, obj=None, **kwargs):
        """
        ফর্মসেট ক্লাস কাস্টমাইজ
        """
        formset = super().get_formset(request, obj, **kwargs)
        formset.request = request  # ফর্মসেটে request যোগ
        return formset
    
    # ৪. ফর্মসেট সেভ ওভাররাইড
    def save_formset(self, request, form, formset, change):
        """
        ফর্মসেট সেভ করার সময় কাস্টম লজিক
        """
        # ফর্মসেটে request যোগ
        formset.request = request
        
        # ফর্মসেট সেভ
        instances = formset.save(commit=False)
        
        # প্রতিটি ইনস্ট্যান্স প্রসেস
        for instance in instances:
            # প্যারেন্ট সেট
            instance.post = form.instance
            
            # অটো-ফিল্ড
            if not instance.author_ip:
                instance.author_ip = request.META.get('REMOTE_ADDR')
            
            # স্প্যাম চেক
            if self.is_spam(instance.content):
                instance.is_approved = False
            
            # সেভ
            instance.save()
        
        # ডিলিট করা অবজেক্ট ডিলিট
        for obj in formset.deleted_objects:
            obj.delete()
        
        # ManyToMany সেভ
        formset.save_m2m()
    
    def is_spam(self, content):
        """স্প্যাম চেক"""
        spam_keywords = ['viagra', 'casino', 'porn']
        for keyword in spam_keywords:
            if keyword in content.lower():
                return True
        return False
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-4: ইমপোর্ট এবং ক্লাস
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
class CommentInline(admin.TabularInline):
    model = Comment
    formset = CommentFormSet  # কাস্টম ফর্মসেট
```

· formset = CommentFormSet: কাস্টম ফর্মসেট ব্যবহার

Line 6-12: ইনলাইন কনফিগারেশন
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
extra = 1
max_num = 10
min_num = 0
can_delete = True
can_add = True
```

· extra: কয়টি খালি ফর্ম
· max_num: সর্বোচ্চ কয়টি
· min_num: সর্বনিম্ন কয়টি
· can_delete: ডিলিট করতে পারবে কিনা
· can_add: যোগ করতে পারবে কিনা

Line 20-25: get_formset()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def get_formset(self, request, obj=None, **kwargs):
    formset = super().get_formset(request, obj, **kwargs)
    formset.request = request  # request যোগ
    return formset
```

· উদ্দেশ্য: ফর্মসেটে request অ্যাক্সেস যোগ করা

Line 27-49: save_formset()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
def save_formset(self, request, form, formset, change):
    instances = formset.save(commit=False)
    for instance in instances:
        instance.post = form.instance
        instance.save()
    for obj in formset.deleted_objects:
        obj.delete()
    formset.save_m2m()
```

· উদ্দেশ্য: ফর্মসেট সেভ করার সময় কাস্টম লজিক
· commit=False: ডেটাবেসে সেভ না করে ইনস্ট্যান্স তৈরি
· form.instance: প্যারেন্ট অবজেক্ট
· deleted_objects: ডিলিট করা অবজেক্ট

---

১১৯.৩ ফর্মে কাস্টম উইজেট এবং JavaScript

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.৩.১ কাস্টম উইজেট তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# widgets.py
from django import forms
from django.utils.safestring import mark_safe

class StarRatingWidget(forms.Widget):
    """
    স্টার রেটিং উইজেট
    """
    template_name = 'widgets/star_rating.html'
    
    def __init__(self, attrs=None, max_stars=5):
        self.max_stars = max_stars
        super().__init__(attrs)
    
    def get_context(self, name, value, attrs):
        context = super().get_context(name, value, attrs)
        context['max_stars'] = self.max_stars
        context['value'] = value or 0
        return context
    
    def render(self, name, value, attrs=None, renderer=None):
        context = self.get_context(name, value, attrs)
        # HTML তৈরি
        html = f'<div class="star-rating" data-max-stars="{self.max_stars}">'
        for i in range(1, self.max_stars + 1):
            checked = 'checked' if value and int(value) >= i else ''
            html += f'''
                <input type="radio" name="{name}" value="{i}" id="{name}_{i}" {checked}>
                <label for="{name}_{i}" title="{i} star">★</label>
            '''
        html += '</div>'
        return mark_safe(html)
    
    class Media:
        css = {
            'all': ('css/star_rating.css',)
        }
        js = ('js/star_rating.js',)

class ColorPickerWidget(forms.TextInput):
    """
    কালার পিকার উইজেট
    """
    class Media:
        css = {
            'all': ('css/colorpicker.css',)
        }
        js = ('js/colorpicker.js',)
    
    def __init__(self, attrs=None):
        default_attrs = {'type': 'color', 'class': 'color-picker'}
        if attrs:
            default_attrs.update(attrs)
        super().__init__(default_attrs)

class TagInputWidget(forms.TextInput):
    """
    ট্যাগ ইনপুট উইজেট (কমা দিয়ে পৃথক)
    """
    template_name = 'widgets/tag_input.html'
    
    def __init__(self, attrs=None, separator=','):
        self.separator = separator
        super().__init__(attrs)
    
    def format_value(self, value):
        """ভ্যালু ফরম্যাট করা"""
        if value and isinstance(value, list):
            return self.separator.join(value)
        return value
    
    def value_from_datadict(self, data, files, name):
        """ডেটা থেকে ভ্যালু পাওয়া"""
        value = data.get(name, '')
        if value:
            return [tag.strip() for tag in value.split(self.separator) if tag.strip()]
        return []
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.৩.২ ফর্মে কাস্টম উইজেট ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# forms.py
from django import forms
from .models import Product, Review
from .widgets import StarRatingWidget, ColorPickerWidget, TagInputWidget

class ProductForm(forms.ModelForm):
    """Product মডেলের জন্য কাস্টম ফর্ম"""
    
    # ১. কাস্টম উইজেট ব্যবহার
    rating = forms.IntegerField(
        widget=StarRatingWidget(max_stars=5),
        required=True,
        help_text="Rate this product from 1 to 5 stars."
    )
    
    color = forms.CharField(
        widget=ColorPickerWidget(attrs={'style': 'width: 50px; height: 50px;'}),
        required=True,
        help_text="Select a color for the product."
    )
    
    tags = forms.CharField(
        widget=TagInputWidget(separator=','),
        required=False,
        help_text="Enter tags separated by commas."
    )
    
    class Meta:
        model = Product
        fields = '__all__'
    
    def clean_tags(self):
        """ট্যাগ ভ্যালিডেশন"""
        tags = self.cleaned_data.get('tags')
        if tags and len(tags) > 10:
            raise forms.ValidationError("Maximum 10 tags allowed.")
        return tags

class ReviewForm(forms.ModelForm):
    """Review মডেলের জন্য কাস্টম ফর্ম"""
    
    rating = forms.IntegerField(
        widget=StarRatingWidget(max_stars=5),
        required=True,
    )
    
    class Meta:
        model = Review
        fields = ('rating', 'comment', 'product')
```

```html
{# templates/widgets/star_rating.html #}
<div class="star-rating">
    <div class="stars">
        {% for i in max_stars|rjust:max_stars %}
            <input type="radio" name="{{ widget.name }}" value="{{ forloop.counter }}" 
                   id="{{ widget.name }}_{{ forloop.counter }}"
                   {% if value == forloop.counter %}checked{% endif %}>
            <label for="{{ widget.name }}_{{ forloop.counter }}" 
                   title="{{ forloop.counter }} star">
                ★
            </label>
        {% endfor %}
    </div>
    <span class="rating-text">{{ value }} of {{ max_stars }} stars</span>
</div>

<style>
    .star-rating {
        display: inline-block;
        direction: rtl;
        font-size: 24px;
    }
    .star-rating input {
        display: none;
    }
    .star-rating label {
        color: #ddd;
        cursor: pointer;
        transition: color 0.2s;
    }
    .star-rating label:hover,
    .star-rating label:hover ~ label,
    .star-rating input:checked ~ label {
        color: #f5a623;
    }
    .star-rating .rating-text {
        font-size: 14px;
        color: #666;
        margin-left: 10px;
    }
</style>
```

---

১১৯.৪ ফর্ম পারফরম্যান্স অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.৪.১ কোয়েরি অপটিমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# forms.py
from django import forms
from django.db.models import Prefetch
from .models import Post, Comment, Tag

class OptimizedPostForm(forms.ModelForm):
    """
    অপটিমাইজড কাস্টম ফর্ম
    """
    
    class Meta:
        model = Post
        fields = '__all__'
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        
        # ১. select_related ব্যবহার
        if self.instance and self.instance.pk:
            self.fields['author'].queryset = User.objects.select_related('profile')
        
        # ২. prefetch_related ব্যবহার
        self.fields['tags'].queryset = Tag.objects.prefetch_related('posts')
        
        # ৩. only() ব্যবহার — শুধু প্রয়োজনীয় ফিল্ড
        self.fields['category'].queryset = Category.objects.only('id', 'name')
        
        # ৪. ডেটার সংখ্যা সীমিত
        self.fields['author'].queryset = self.fields['author'].queryset[:100]

class OptimizedCommentFormSet(BaseInlineFormSet):
    """
    অপটিমাইজড ফর্মসেট
    """
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        
        # ৫. প্রিফেচ ডেটা
        self.queryset = self.queryset.select_related('author').prefetch_related('replies')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৯.৪.২ ডেটাবেস ইনডেক্স ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200, db_index=True)
    author = models.ForeignKey(User, on_delete=models.CASCADE, db_index=True)
    status = models.CharField(max_length=20, choices=STATUS_CHOICES, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['status', 'created_at']),
            models.Index(fields=['author', 'status']),
        ]
```

---

১১৯.৫ অনুশীলন (Exercises)

Exercise 1:
Course মডেলের জন্য একটি কাস্টম ফর্ম তৈরি করুন যাতে:

· title এবং description ফিল্ডের জন্য কাস্টম ভ্যালিডেশন (title কমপক্ষে ১০ অক্ষর, description কমপক্ষে ৫০ অক্ষর)
· price ফিল্ডের জন্য নেগেটিভ ভ্যালু চেক
· start_date এবং end_date ফিল্ডের সম্পর্ক চেক (end_date start_date-এর পরে হতে হবে)

Exercise 2:
Enrollment মডেলের জন্য একটি কাস্টম ফর্মসেট তৈরি করুন যা:

· ডুপ্লিকেট স্টুডেন্ট চেক করে (একই স্টুডেন্ট একই কোর্সে একাধিকবার এনরোল করতে পারে না)
· progress ফিল্ডের মান ০-১০০ এর মধ্যে থাকে তা চেক করে

Exercise 3:
StarRatingWidget-এর মতো একটি ThumbRatingWidget তৈরি করুন যা থাম্ব আপ/থাম্ব ডাউন রেটিং দেয়।

Exercise 4:
একটি কাস্টম ফর্মে Google reCAPTCHA যোগ করুন যাতে স্প্যাম প্রতিরোধ হয়।

Exercise 5:
Skillion প্রজেক্টের জন্য CourseForm তৈরি করুন যা Course মডেলের সব ফিল্ড কাস্টমাইজ করে এবং অতিরিক্ত ফিল্ড is_featured যোগ করে।

---

১১৯.৬ সারাংশ (Summary)

📝 অধ্যায় ১১৯-এর সারাংশ:

1. কাস্টম ফর্ম ModelForm-এর সাবক্লাস তৈরি করে
2. অতিরিক্ত ফিল্ড মডেলে নেই এমন ফিল্ড যোগ করা যায়
3. clean_<field>() মেথড ফিল্ড-লেভেল ভ্যালিডেশন করে
4. clean() মেথড ফর্ম-লেভেল ভ্যালিডেশন করে (একাধিক ফিল্ডের সম্পর্ক)
5. save() মেথড ওভাররাইড করে ডেটা ট্রান্সফর্ম করা যায়
6. formfield_for_foreignkey() ForeignKey ফিল্ডের কোয়েরিসেট কাস্টমাইজ করে
7. formfield_for_manytomany() ManyToMany ফিল্ডের কোয়েরিসেট কাস্টমাইজ করে
8. formfield_overrides মডেল ফিল্ড টাইপের জন্য কাস্টম উইজেট সেট করে
9. BaseInlineFormSet ইনলাইন ফর্মসেট কাস্টমাইজ করে
10. get_formset() ফর্মসেট ক্লাস কাস্টমাইজ করে
11. save_formset() ফর্মসেট সেভ করার সময় কাস্টম লজিক যোগ করে
12. কাস্টম উইজেট তৈরি করে সম্পূর্ণ কাস্টম UI এলিমেন্ট ব্যবহার করা যায়

---

১১৯.৭ সাধারণ ভুল (Common Mistakes)

⚠️ 1. clean() মেথডে super() কল করতে ভুলে যাওয়া:

```python
# ভুল — super() কল করা হয়নি
def clean(self):
    title = self.cleaned_data.get('title')
    # ...

# সঠিক
def clean(self):
    cleaned_data = super().clean()
    title = cleaned_data.get('title')
    # ...
```

⚠️ 2. save() মেথডে commit=False ভুলে যাওয়া:

```python
# ভুল — commit=False ব্যবহার না করা
def save(self, commit=True):
    instance = super().save(commit=True)
    # instance ইতিমধ্যে সেভ হয়ে গেছে
    return instance

# সঠিক
def save(self, commit=True):
    instance = super().save(commit=False)
    # instance পরিবর্তন
    if commit:
        instance.save()
    return instance
```

⚠️ 3. formfield_overrides-এ ভুল ফিল্ড টাইপ:

```python
# ভুল — models.CharField-এর জন্য Textarea ব্যবহার
formfield_overrides = {
    models.CharField: {'widget': forms.Textarea()},  # ❌
}

# সঠিক — models.TextField-এর জন্য Textarea
formfield_overrides = {
    models.TextField: {'widget': forms.Textarea()},  # ✅
}
```

⚠️ 4. formset-এ clean() মেথডে self.forms ব্যবহার:

```python
# ভুল — ফর্মের ইনডেক্স ব্যবহার
for i in range(len(self.forms)):
    form = self.forms[i]

# সঠিক
for form in self.forms:
    if form.cleaned_data:
        # process
```

⚠️ 5. কাস্টম উইজেটে Media ক্লাস না দেওয়া:

```python
# ভুল — Media ক্লাস নেই
class CustomWidget(forms.Widget):
    def render(self, name, value, attrs=None):
        return '<div>Custom Widget</div>'

# সঠিক
class CustomWidget(forms.Widget):
    class Media:
        css = {'all': ('css/custom.css',)}
        js = ('js/custom.js',)
```

---

১১৯.৮ পেশাদার টিপস (Professional Tips)

💡 1. ফর্মে কাস্টম এরর মেসেজ:

```python
error_messages = {
    'title': {
        'required': 'Please enter a title.',
        'min_length': 'Title is too short.',
    },
}
```

💡 2. ডাইনামিক ফিল্ড যোগ/সরানো:

```python
def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)
    if self.instance and self.instance.pk:
        self.fields['new_field'].widget.attrs['readonly'] = True
    else:
        self.fields.pop('new_field')
```

💡 3. ফর্মে কাস্টম ক্লিন মেথড:

```python
def clean(self):
    cleaned_data = super().clean()
    # আপনি এখানে যেকোনো জটিল লজিক যোগ করতে পারেন
    return cleaned_data
```

💡 4. ফর্মে কাস্টম হেল্প টেক্সট:

```python
help_texts = {
    'title': 'Choose a clear title',
    'content': 'Write detailed content',
}
```

💡 5. ফর্মে কাস্টম লেবেল:

```python
labels = {
    'title': 'Post Title',
    'content': 'Post Content',
}
```

---

১১৯.৯ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ কাস্টম ফর্ম এবং ফর্মসেট:

```python
# Skillion/courses/forms.py
from django import forms
from django.core.exceptions import ValidationError
from django.utils import timezone
from .models import Course, Module, Lesson, Enrollment

class CourseForm(forms.ModelForm):
    """Course মডেলের জন্য কাস্টম ফর্ম"""
    
    # অতিরিক্ত ফিল্ড
    confirm_terms = forms.BooleanField(
        label="I agree to the terms and conditions",
        required=True,
        help_text="You must agree to the terms to publish this course."
    )
    
    class Meta:
        model = Course
        fields = '__all__'
        widgets = {
            'description': forms.Textarea(attrs={'rows': 10, 'class': 'vLargeTextField'}),
            'syllabus': forms.Textarea(attrs={'rows': 15, 'class': 'vLargeTextField'}),
            'requirements': forms.Textarea(attrs={'rows': 5, 'class': 'vLargeTextField'}),
            'outcomes': forms.Textarea(attrs={'rows': 5, 'class': 'vLargeTextField'}),
        }
        help_texts = {
            'title': 'Choose a clear and descriptive title for your course.',
            'description': 'Write a compelling description that attracts students.',
            'price': 'Set a fair price for your course.',
            'discount_price': 'Optional: Set a discounted price.',
        }
    
    def clean_title(self):
        """টাইটেল ভ্যালিডেশন"""
        title = self.cleaned_data.get('title')
        if len(title) < 10:
            raise ValidationError("Course title must be at least 10 characters.")
        if Course.objects.filter(title=title).exclude(pk=self.instance.pk).exists():
            raise ValidationError("A course with this title already exists.")
        return title
    
    def clean_price(self):
        """প্রাইস ভ্যালিডেশন"""
        price = self.cleaned_data.get('price')
        if price and price < 0:
            raise ValidationError("Price cannot be negative.")
        if price and price > 10000:
            raise ValidationError("Price cannot exceed $10,000.")
        return price
    
    def clean(self):
        """ফর্ম-লেভেল ভ্যালিডেশন"""
        cleaned_data = super().clean()
        price = cleaned_data.get('price')
        discount_price = cleaned_data.get('discount_price')
        status = cleaned_data.get('status')
        confirm_terms = cleaned_data.get('confirm_terms')
        
        # ডিসকাউন্ট চেক
        if discount_price and price:
            if discount_price > price:
                self.add_error('discount_price', "Discount price cannot be greater than regular price.")
            if discount_price < 0:
                self.add_error('discount_price', "Discount price cannot be negative.")
        
        # পাবলিশ কনফার্মেশন
        if status == 'published' and not confirm_terms:
            self.add_error('confirm_terms', "You must agree to terms before publishing.")
        
        return cleaned_data
    
    def save(self, commit=True):
        """সেভ লজিক"""
        instance = super().save(commit=False)
        
        # স্লাগ জেনারেট
        if not instance.slug:
            from django.utils.text import slugify
            instance.slug = slugify(instance.title)
        
        # পাবলিশ ডেট
        if self.cleaned_data.get('status') == 'published' and not instance.published_at:
            instance.published_at = timezone.now()
        
        if commit:
            instance.save()
            self.save_m2m()
        
        return instance

class ModuleForm(forms.ModelForm):
    """Module মডেলের জন্য কাস্টম ফর্ম"""
    
    class Meta:
        model = Module
        fields = '__all__'
        widgets = {
            'description': forms.Textarea(attrs={'rows': 5}),
        }
    
    def clean_order(self):
        """অর্ডার ভ্যালিডেশন"""
        order = self.cleaned_data.get('order')
        if order and order < 0:
            raise ValidationError("Order cannot be negative.")
        return order

class LessonForm(forms.ModelForm):
    """Lesson মডেলের জন্য কাস্টম ফর্ম"""
    
    class Meta:
        model = Lesson
        fields = '__all__'
        widgets = {
            'video_url': forms.URLInput(attrs={'class': 'vURLField'}),
            'content': forms.Textarea(attrs={'rows': 10}),
        }
    
    def clean_video_url(self):
        """ভিডিও URL ভ্যালিডেশন"""
        url = self.cleaned_data.get('video_url')
        if url:
            # শুধু YouTube এবং Vimeo অনুমোদিত
            allowed_domains = ['youtube.com', 'youtu.be', 'vimeo.com']
            if not any(domain in url for domain in allowed_domains):
                raise ValidationError("Only YouTube and Vimeo videos are supported.")
        return url
    
    def clean_duration(self):
        """ডিউরেশন ভ্যালিডেশন"""
        duration = self.cleaned_data.get('duration')
        if duration and duration < 0:
            raise ValidationError("Duration cannot be negative.")
        if duration and duration > 3600:
            raise ValidationError("Duration cannot exceed 60 minutes.")
        return duration

class EnrollmentFormSet(BaseInlineFormSet):
    """Enrollment ফর্মসেট কাস্টম"""
    
    def clean(self):
        """এনরোলমেন্ট ভ্যালিডেশন"""
        super().clean()
        
        # ডুপ্লিকেট স্টুডেন্ট চেক
        students = []
        for form in self.forms:
            if form.cleaned_data and not form.cleaned_data.get('DELETE', False):
                student = form.cleaned_data.get('student')
                if student:
                    if student in students:
                        raise ValidationError("Duplicate student enrollment is not allowed.")
                    students.append(student)
        
        # মোট এনরোলমেন্ট চেক
        total = len(students)
        if total > 100:
            raise ValidationError("A course can have at most 100 students.")
    
    def save(self, commit=True):
        """এনরোলমেন্ট সেভ লজিক"""
        instances = super().save(commit=False)
        
        for instance in instances:
            # অটো-ফিল্ড
            if not instance.enrollment_date:
                instance.enrollment_date = timezone.now()
            
            # ডিফল্ট প্রগ্রেস
            if instance.progress is None:
                instance.progress = 0
            
            instance.save()
        
        if commit:
            for instance in instances:
                instance.save_m2m()
        
        return instances
```

```python
# Skillion/courses/admin.py
from django.contrib import admin
from .models import Course, Module, Lesson, Enrollment
from .forms import CourseForm, ModuleForm, LessonForm, EnrollmentFormSet

class ModuleInline(admin.TabularInline):
    """Module ইনলাইন"""
    model = Module
    form = ModuleForm
    extra = 1
    max_num = 10
    fields = ('title', 'order', 'is_published')
    ordering = ('order',)

class LessonInline(admin.TabularInline):
    """Lesson ইনলাইন"""
    model = Lesson
    form = LessonForm
    extra = 1
    max_num = 30
    fields = ('title', 'video_url', 'duration', 'is_free_preview', 'order')
    ordering = ('order',)

class EnrollmentInline(admin.TabularInline):
    """Enrollment ইনলাইন"""
    model = Enrollment
    formset = EnrollmentFormSet  # কাস্টম ফর্মসেট
    extra = 0
    max_num = 100
    fields = ('student', 'progress', 'is_completed')
    readonly_fields = ('enrollment_date',)
    ordering = ('-enrollment_date',)

@admin.register(Course)
class CourseAdmin(admin.ModelAdmin):
    form = CourseForm  # কাস্টম ফর্ম
    list_display = ('title', 'teacher', 'price', 'status', 'student_count')
    list_filter = ('status', 'is_featured', 'is_free')
    search_fields = ('title', 'description', 'teacher__username')
    inlines = [ModuleInline, EnrollmentInline]
    
    def get_form(self, request, obj=None, **kwargs):
        """ডাইনামিক ফর্ম কাস্টমাইজ"""
        form = super().get_form(request, obj, **kwargs)
        
        # টিচাররা শুধু নিজের কোর্স এডিট করতে পারে
        if request.user.user_type == 'teacher':
            form.base_fields['teacher'].disabled = True
            form.base_fields['teacher'].initial = request.user
        
        # সুপার ইউজাররা সব ফিল্ড দেখে
        if not request.user.is_superuser:
            if 'is_featured' in form.base_fields:
                del form.base_fields['is_featured']
        
        return form
    
    def formfield_for_foreignkey(self, db_field, request, **kwargs):
        """ForeignKey ফিল্ড কাস্টমাইজ"""
        if db_field.name == "teacher":
            # শুধু টিচার ইউজার দেখান
            from accounts.models import User
            kwargs["queryset"] = User.objects.filter(user_type='teacher')
        return super().formfield_for_foreignkey(db_field, request, **kwargs)

@admin.register(Module)
class ModuleAdmin(admin.ModelAdmin):
    form = ModuleForm
    list_display = ('title', 'course', 'order', 'lesson_count')
    list_filter = ('course', 'is_published')
    search_fields = ('title', 'course__title')
    inlines = [LessonInline]
    
    def lesson_count(self, obj):
        return obj.lessons.count()
    lesson_count.short_description = 'Lessons'
```

```html
{# templates/admin/courses/course/change_form.html #}
{% extends "admin/change_form.html" %}
{% load static %}

{% block extrahead %}
    {{ block.super }}
    <link rel="stylesheet" type="text/css" href="{% static 'admin/css/course_form.css' %}">
    <script src="{% static 'admin/js/course_form.js' %}"></script>
{% endblock %}

{% block field_sets %}
    {{ block.super }}
    <!-- কাস্টম সেকশন -->
    <div class="module custom-section">
        <h2>Course Preview</h2>
        <div id="course-preview">
            <h3 id="preview-title">{{ adminform.form.title.value|default:"Course Title" }}</h3>
            <p id="preview-description">{{ adminform.form.description.value|default:"Course description will appear here..." }}</p>
            <div id="preview-price">${{ adminform.form.price.value|default:"0" }}</div>
        </div>
    </div>
{% endblock %}

<script>
    document.addEventListener('DOMContentLoaded', function() {
        // লাইভ প্রিভিউ আপডেট
        const titleField = document.querySelector('#id_title');
        const descriptionField = document.querySelector('#id_description');
        const priceField = document.querySelector('#id_price');
        const previewTitle = document.querySelector('#preview-title');
        const previewDescription = document.querySelector('#preview-description');
        const previewPrice = document.querySelector('#preview-price');
        
        titleField.addEventListener('input', function() {
            previewTitle.textContent = this.value || 'Course Title';
        });
        
        descriptionField.addEventListener('input', function() {
            previewDescription.textContent = this.value || 'Course description will appear here...';
        });
        
        priceField.addEventListener('input', function() {
            previewPrice.textContent = '$' + (this.value || '0');
        });
    });
</script>
```

```css
/* static/admin/css/course_form.css */
.custom-section {
    background: #f8f9fa;
    border-radius: 8px;
    padding: 20px;
    margin: 20px 0;
}

#course-preview {
    background: white;
    border-radius: 8px;
    padding: 20px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}

#preview-title {
    font-size: 24px;
    font-weight: 700;
    color: #2d3748;
    margin: 0 0 8px;
}

#preview-description {
    color: #718096;
    margin: 0 0 12px;
}

#preview-price {
    font-size: 20px;
    font-weight: 600;
    color: #48bb78;
}
```

---

১১৯.১০ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: অ্যাডমিনে কাস্টম ফর্ম কীভাবে ব্যবহার করবেন?
উত্তর: ModelForm-এর সাবক্লাস তৈরি করে forms.py-এ ফর্ম ডিফাইন করতে হয়। তারপর ModelAdmin-এ form = CustomForm সেট করতে হয়। ফর্মে অতিরিক্ত ফিল্ড, কাস্টম ভ্যালিডেশন, কাস্টম উইজেট ইত্যাদি যোগ করা যায়।

🎯 2. প্রশ্ন: clean() এবং clean_<field>() মেথডের মধ্যে পার্থক্য কী?
উত্তর: clean_<field>() একটি নির্দিষ্ট ফিল্ডের জন্য ভ্যালিডেশন করে। এটি শুধু সেই ফিল্ডের ডেটা অ্যাক্সেস করতে পারে। clean() ফর্ম-লেভেল ভ্যালিডেশন করে এবং একাধিক ফিল্ডের সম্পর্ক চেক করতে পারে। clean() মেথডে self.cleaned_data থেকে সব ফিল্ডের ডেটা অ্যাক্সেস করা যায়।

🎯 3. প্রশ্ন: formfield_for_foreignkey() কেন ব্যবহার করবেন?
উত্তর: ForeignKey ফিল্ডের জন্য ড্রপডাউনে কোন অপশন দেখাবে তা কাস্টমাইজ করতে। যেমন: শুধু অ্যাকটিভ ইউজার দেখানো, শুধু নির্দিষ্ট গ্রুপের ইউজার দেখানো, অথবা ইউজারের পারমিশন অনুযায়ী ডেটা ফিল্টার করা।

🎯 4. প্রশ্ন: BaseInlineFormSet কী এবং কেন ব্যবহার করবেন?
উত্তর: BaseInlineFormSet ইনলাইন ফর্মসেটের বেস ক্লাস। এটি ওভাররাইড করে ইনলাইন ফর্মগুলোর সম্মিলিত ভ্যালিডেশন এবং সেভ লজিক কাস্টমাইজ করা যায়। যেমন: ডুপ্লিকেট ডেটা চেক, মোট সংখ্যা চেক, অথবা সম্পর্কিত ডেটা প্রসেসিং।

🎯 5. প্রশ্ন: formfield_overrides কী কাজ করে?
উত্তর: নির্দিষ্ট মডেল ফিল্ড টাইপের জন্য কাস্টম উইজেট বা ফর্মফিল্ড সেট করে। যেমন: সব TextField-এর জন্য কাস্টম Textarea উইজেট ব্যবহার করা, অথবা সব CharField-এর জন্য CSS ক্লাস যোগ করা।

🎯 6. প্রশ্ন: কাস্টম উইজেটে Media ক্লাস কী কাজ করে?
উত্তর: Media ক্লাস উইজেটের জন্য প্রয়োজনীয় CSS এবং JavaScript ফাইল নির্ধারণ করে। Django স্বয়ংক্রিয়ভাবে এই ফাইলগুলো ফর্ম পৃষ্ঠায় যোগ করে। css এবং js ডিকশনারি ব্যবহার করে ফাইল লোড করা যায়।

🎯 7. প্রশ্ন: অ্যাডমিনে কাস্টম ফর্মে কীভাবে JavaScript যোগ করবেন?
উত্তর:

· ফর্ম ক্লাসে class Media ব্যবহার করে
· admin.py-তে class Media ব্যবহার করে
· টেমপ্লেটে সরাসরি <script> ট্যাগ ব্যবহার করে
· extrahead ব্লক ওভাররাইড করে

🎯 8. প্রশ্ন: save() মেথডে commit=False কেন ব্যবহার করবেন?
উত্তর: commit=False ডেটাবেসে সেভ না করে শুধু মডেল ইনস্ট্যান্স তৈরি করে। এটি সেভের আগে ডেটা ট্রান্সফর্ম, অটো-ফিল্ড পপুলেট, বা ভ্যালিডেশন চেকের জন্য ব্যবহার করা হয়। তারপর প্রয়োজন মতো ইনস্ট্যান্স পরিবর্তন করে instance.save() কল করা হয়।

🎯 9. প্রশ্ন: Skillion প্রজেক্টে আপনি কী কী কাস্টম ফর্ম ব্যবহার করবেন?
উত্তর:

· CourseForm — কোর্স তৈরির জন্য কাস্টম ভ্যালিডেশন এবং অতিরিক্ত ফিল্ড
· ModuleForm — মডিউল অর্ডার ভ্যালিডেশন
· LessonForm — ভিডিও URL ভ্যালিডেশন
· EnrollmentFormSet — ডুপ্লিকেট এনরোলমেন্ট চেক
· StudentForm — স্টুডেন্ট প্রোফাইল আপডেট

🎯 10. প্রশ্ন: কাস্টম ফর্মে পারফরম্যান্স কীভাবে উন্নত করবেন?
উত্তর:

· select_related() এবং prefetch_related() ব্যবহার
· only() ব্যবহার করে শুধু প্রয়োজনীয় ফিল্ড লোড
· queryset লিমিট ([:100])
· ডেটাবেস ইনডেক্স তৈরি
· অপ্রয়োজনীয় ফিল্ড বাদ দেওয়া
· bulk_create এবং bulk_update ব্যবহার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৯ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১৯ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১২০-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই