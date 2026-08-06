অধ্যায় ৭৯: Model Methods

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Model Meta Options সম্পর্কে বিস্তারিত জানলাম। এখন Model Methods (মডেল মেথড) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Model Methods হলো Django Model-এর আচরণ (Behavior)—এগুলি Model-এর ডেটা প্রসেসিং, ভ্যালিডেশন, এবং লজিক প্রয়োগ করে। এই অধ্যায়ে আমরা Model Methods-এর প্রতিটি দিক, প্রতিটি টাইপ, এবং প্রতিটি ব্যবহার অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Model Method কী এবং কেন এটি দরকার
• __str__() Method
• get_absolute_url() Method
• Custom Methods
• Property Methods (@property)
• Class Methods
• Static Methods
• Save Method Override
• Delete Method Override
• Model Methods-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭৯.১ Model Method কী?

৭৯.১.১ Model Method-এর সংজ্ঞা

Model Method (মডেল মেথড) হলো Django Model-এর Python Method যা Model-এর আচরণ (Behavior) এবং লজিক (Logic) ধারণ করে। এটি ডেটা প্রসেসিং, ভ্যালিডেশন, এবং অন্যান্য অপারেশন করে।

সহজ ভাষায়: Model Method হলো Model-এর ক্রিয়া—এটি ডেটা নিয়ে কাজ করে, যেমন: "এই পোস্টের Excerpt তৈরি করো", "এই পোস্টের URL বের করো" ইত্যাদি।

৭৯.১.2 Model Method-এর সাদৃশ্য (Analogy)

Model Method বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার একটি গাড়ি (Model) আছে। গাড়ির বিভিন্ন ক্রিয়া (Methods) আছে—"স্টার্ট করো", "থামো", "গতি বাড়াও" ইত্যাদি।

Model Method ঠিক তেমনই—এটি Model-এর ক্রিয়া এবং আচরণ নির্ধারণ করে।

৭৯.১.3 Model Method-এর প্রকারভেদ

```
Model Methods
│
├── Instance Methods
│   ├── __str__()
│   ├── get_absolute_url()
│   └── Custom Methods
│
├── Property Methods
│   └── @property
│
├── Class Methods
│   └── @classmethod
│
├── Static Methods
│   └── @staticmethod
│
└── Override Methods
    ├── save()
    └── delete()
```

---

৭৯.2 __str__() Method

৭৯.২.১ __str__() কী?

__str__() Model-এর String Representation (স্ট্রিং রিপ্রেজেন্টেশন) রিটার্ন করে। Admin, Shell, এবং Debugging-এ Object দেখানোর জন্য ব্যবহৃত হয়।

```python
from django.db import models
from django.contrib.auth.models import User

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        """String representation of the post."""
        return self.title

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    content = models.TextField()
    
    def __str__(self):
        return f"Comment by {self.author.username} on {self.post.title}"

class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    sku = models.CharField(max_length=50)
    
    def __str__(self):
        return f"{self.name} (${self.price})"
```

৭৯.২.2 __str__()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def str(self):
───────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String Representation তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
Object-এর String Representation রিটার্ন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Admin-এ Post object (1) দেখাত।

───────────
Word 1: def str
━━━━━━━━━━━━━━━━━━
অর্থ: String Method
উদ্দেশ্য: String Representation
Type: Special Method (Magic Method)

───────────
Line: return self.title
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title রিটার্ন করার জন্য।

───────────
Example Outputs:

```python
# Without __str__
post = Post.objects.get(id=1)
print(post)  # Post object (1)

# With __str__
post = Post.objects.get(id=1)
print(post)  # Hello World
```

---

৭৯.3 get_absolute_url() Method

৭৯.৩.১ get_absolute_url() কী?

get_absolute_url() Model-এর Absolute URL (সম্পূর্ণ URL) রিটার্ন করে। Template-এ এবং Redirect-এর জন্য ব্যবহৃত হয়।

```python
from django.db import models
from django.urls import reverse
from django.utils.text import slugify

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    
    def get_absolute_url(self):
        """
        Return absolute URL for this post.
        """
        return reverse('blog:detail', kwargs={'slug': self.slug})

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def get_absolute_url(self):
        return reverse('blog:category', kwargs={'slug': self.slug})

class Product(models.Model):
    name = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    
    def get_absolute_url(self):
        return reverse('shop:product', kwargs={'slug': self.slug})
```

৭৯.৩.2 get_absolute_url()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.urls import reverse
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
reverse() ফাংশন ইম্পোর্ট করার জন্য।

───────────
Line: def get_absolute_url(self):
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Absolute URL তৈরি করার জন্য।

───────────
Word 1: get_absolute_url
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Get Absolute URL
উদ্দেশ্য: সম্পূর্ণ URL

───────────
Line: return reverse('blog:detail', kwargs={'slug': self.slug})
───────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Reverse করে রিটার্ন করার জন্য।

───────────
Usage:

```python
# In views
def post_create(request):
    post = Post.objects.create(title='Hello')
    return redirect(post)  # Uses get_absolute_url()

# In templates
<a href="{{ post.get_absolute_url }}">{{ post.title }}</a>

# In admin
# get_absolute_url adds "View on site" button
```

---

৭৯.4 Custom Methods

৭৯.৪.১ Custom Instance Methods

```python
from django.db import models
from django.utils import timezone
from django.utils.text import slugify

class Post(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    excerpt = models.TextField(blank=True)
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default='draft')
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    published_at = models.DateTimeField(null=True, blank=True)
    
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('blog:detail', kwargs={'slug': self.slug})
    
    # Custom Methods
    def get_excerpt(self, length=150):
        """
        Get excerpt from content.
        """
        if self.excerpt:
            return self.excerpt
        if len(self.content) <= length:
            return self.content
        return self.content[:length].rsplit(' ', 1)[0] + '...'
    
    def increment_views(self):
        """
        Increment view count.
        """
        self.views += 1
        self.save(update_fields=['views'])
    
    def publish(self):
        """
        Publish the post.
        """
        self.status = 'published'
        self.published_at = timezone.now()
        self.save()
    
    def archive(self):
        """
        Archive the post.
        """
        self.status = 'archived'
        self.save()
    
    def is_published(self):
        """
        Check if post is published.
        """
        return self.status == 'published'
    
    def is_draft(self):
        """
        Check if post is draft.
        """
        return self.status == 'draft'
    
    def get_reading_time(self):
        """
        Calculate reading time in minutes.
        """
        words = len(self.content.split())
        minutes = words // 200
        return max(1, minutes)
    
    def get_comment_count(self):
        """
        Get number of approved comments.
        """
        return self.comments.filter(is_approved=True).count()
    
    def save(self, *args, **kwargs):
        """
        Override save method.
        """
        if not self.slug:
            self.slug = slugify(self.title)
        if self.status == 'published' and not self.published_at:
            self.published_at = timezone.now()
        super().save(*args, **kwargs)
```

৭৯.৪.2 Custom Methods-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def get_excerpt(self, length=150):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Excerpt তৈরি করার জন্য।

───────────
Word 1: length=150
━━━━━━━━━━━━━━━━━
অর্থ: Default Length
উদ্দেশ্য: Excerpt-এর দৈর্ঘ্য

───────────
Line: if self.excerpt: return self.excerpt
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Excerpt থাকলে তা রিটার্ন করে।

───────────
Line: return self.content[:length].rsplit(' ', 1)[0] + '...'
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Content থেকে Excerpt তৈরি করে।

───────────
Line: def increment_views(self):
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
View Count বাড়ানোর জন্য।

───────────
Line: self.views += 1
────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Views Count বাড়ায়।

───────────
Line: self.save(update_fields=['views'])
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শুধু views Field Update করে।

───────────
Word 1: update_fields=['views']
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Update Fields
উদ্দেশ্য: শুধু নির্দিষ্ট Field Update করে
Performance: Faster than full save

───────────
Line: def publish(self):
───────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Post Publish করার জন্য।

───────────
Line: self.status = 'published'
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Status পরিবর্তন করে।

───────────
Line: self.published_at = timezone.now()
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published At Set করে।

───────────
Usage:

```python
post = Post.objects.get(id=1)

# Get excerpt
excerpt = post.get_excerpt()

# Increment views
post.increment_views()

# Publish
post.publish()

# Check status
if post.is_published():
    print("Published")
```

---

৭৯.5 Property Methods (@property)

৭৯.৫.১ @property Decorator

@property Method-কে Attribute-এর মতো (Like Attribute) ব্যবহার করা যায়।

```python
from django.db import models
from django.utils import timezone

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    published_at = models.DateTimeField(null=True, blank=True)
    
    @property
    def is_published(self):
        """Check if post is published."""
        return self.published_at is not None
    
    @property
    def age(self):
        """Get post age in days."""
        if self.published_at:
            delta = timezone.now() - self.published_at
            return delta.days
        return None
    
    @property
    def reading_time(self):
        """Get reading time in minutes."""
        words = len(self.content.split())
        return max(1, words // 200)
    
    @property
    def comment_count(self):
        """Get number of comments."""
        return self.comments.filter(is_approved=True).count()
    
    @property
    def excerpt(self):
        """Get excerpt from content."""
        if len(self.content) <= 150:
            return self.content
        return self.content[:150].rsplit(' ', 1)[0] + '...'

# Usage
post = Post.objects.get(id=1)

# Property access (no parentheses)
print(post.is_published)  # True/False
print(post.age)           # 5
print(post.reading_time)  # 3
print(post.comment_count) # 10
print(post.excerpt)       # "Hello world..."
```

৭৯.৫.2 @property-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: @property
───────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Property Method তৈরি করার জন্য।

───────────
Word 1: @property
━━━━━━━━━━━━━━━━━
অর্থ: Property Decorator
উদ্দেশ্য: Method-কে Attribute-এর মতো ব্যবহার করা

───────────
Line: def is_published(self):
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Property Method তৈরি করার জন্য।

───────────
Line: return self.published_at is not None
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Status রিটার্ন করে।

───────────
Usage Comparison:

```python
# Without @property (method call)
post.is_published()  # Call with parentheses

# With @property (attribute access)
post.is_published    # No parentheses
```

৭৯.৫.3 @property with Setter

```python
class Product(models.Model):
    name = models.CharField(max_length=100)
    _price = models.DecimalField(max_digits=10, decimal_places=2, db_column='price')
    
    @property
    def price(self):
        """Get price."""
        return self._price
    
    @price.setter
    def price(self, value):
        """Set price with validation."""
        if value < 0:
            raise ValueError("Price cannot be negative")
        self._price = value
    
    @property
    def display_price(self):
        """Get formatted price."""
        return f"${self._price:,.2f}"

# Usage
product = Product.objects.get(id=1)

# Get price
print(product.price)  # 99.99

# Set price (with validation)
product.price = 49.99  # ✅ OK
# product.price = -10  # ❌ ValueError
product.save()

# Display price
print(product.display_price)  # $49.99
```

---

৭৯.6 Class Methods (@classmethod)

৭৯.৬.১ @classmethod Methods

@classmethod Class-লেভেল Methods তৈরি করে।

```python
from django.db import models
from django.utils import timezone

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    status = models.CharField(max_length=10, default='draft')
    created_at = models.DateTimeField(auto_now_add=True)
    
    @classmethod
    def get_published(cls):
        """Get all published posts."""
        return cls.objects.filter(status='published')
    
    @classmethod
    def get_drafts(cls):
        """Get all draft posts."""
        return cls.objects.filter(status='draft')
    
    @classmethod
    def get_recent(cls, limit=5):
        """Get recent posts."""
        return cls.objects.filter(status='published').order_by('-created_at')[:limit]
    
    @classmethod
    def get_by_status(cls, status):
        """Get posts by status."""
        return cls.objects.filter(status=status)
    
    @classmethod
    def create_from_dict(cls, data):
        """Create post from dictionary."""
        post = cls(
            title=data.get('title'),
            content=data.get('content'),
            status=data.get('status', 'draft')
        )
        post.save()
        return post

# Usage
published_posts = Post.get_published()
draft_posts = Post.get_drafts()
recent_posts = Post.get_recent(limit=10)
status_posts = Post.get_by_status('archived')

# Create from dict
data = {'title': 'Hello', 'content': 'World'}
post = Post.create_from_dict(data)
```

৭৯.৬.2 @classmethod-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: @classmethod
─────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Class Method তৈরি করার জন্য।

───────────
Word 1: @classmethod
━━━━━━━━━━━━━━━━━━━
অর্থ: Class Method Decorator
উদ্দেশ্য: Class-লেভেল Method

───────────
Line: def get_published(cls):
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Class Method তৈরি করার জন্য।

───────────
Word 1: cls
━━━━━━━━━━━━━
অর্থ: Class Reference
উদ্দেশ্য: Class-কে রেফারেন্স করে

───────────
Line: return cls.objects.filter(status='published')
───────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Posts রিটার্ন করে।

───────────
Difference:

```python
# Instance method
def publish(self):
    self.status = 'published'
    self.save()

# Class method
@classmethod
def get_published(cls):
    return cls.objects.filter(status='published')
```

---

৭৯.7 Static Methods (@staticmethod)

৭৯.৭.১ @staticmethod Methods

@staticmethod Class বা Instance-এর সাথে সম্পর্কিত নয় এমন Methods তৈরি করে।

```python
from django.db import models
from django.utils.text import slugify
import hashlib

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    
    @staticmethod
    def generate_slug(title):
        """Generate slug from title."""
        return slugify(title)
    
    @staticmethod
    def generate_sku(title):
        """Generate SKU from title."""
        return hashlib.md5(title.encode()).hexdigest()[:10].upper()
    
    @staticmethod
    def validate_content(content):
        """Validate content."""
        if not content:
            return False
        if len(content) < 10:
            return False
        return True
    
    @staticmethod
    def get_word_count(text):
        """Get word count."""
        return len(text.split())
    
    @staticmethod
    def truncate_text(text, length=100):
        """Truncate text."""
        if len(text) <= length:
            return text
        return text[:length].rsplit(' ', 1)[0] + '...'

# Usage
slug = Post.generate_slug("Hello World!")  # "hello-world"
sku = Post.generate_sku("Hello World!")    # "5EB63BBBE0"
valid = Post.validate_content("Hello")     # False
word_count = Post.get_word_count("Hello World")  # 2
truncated = Post.truncate_text("Long text...", 10)
```

---

৭৯.8 Save Method Override

৭৯.৮.১ save() Override

```python
from django.db import models
from django.utils.text import slugify
from django.utils import timezone

class Post(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True, blank=True)
    content = models.TextField()
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default='draft')
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    published_at = models.DateTimeField(null=True, blank=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def save(self, *args, **kwargs):
        """
        Override save method.
        """
        # Generate slug if not provided
        if not self.slug:
            self.slug = slugify(self.title)
            # Ensure unique slug
            original_slug = self.slug
            counter = 1
            while Post.objects.filter(slug=self.slug).exists():
                self.slug = f"{original_slug}-{counter}"
                counter += 1
        
        # Set published_at when status changes to published
        if self.status == 'published' and not self.published_at:
            self.published_at = timezone.now()
        
        # Reset published_at when status changes from published
        if self.status != 'published' and self.published_at:
            self.published_at = None
        
        # Call parent save
        super().save(*args, **kwargs)
```

৭৯.৮.2 save()-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
**Line: def save(self, *args, kwargs):
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
save() Method Override করার জন্য।

───────────
Word 1: save
━━━━━━━━━━━━━
অর্থ: Save Method
উদ্দেশ্য: Database-এ সংরক্ষণ

───────────
Line: if not self.slug:
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug না থাকলে তৈরি করে।

───────────
Line: self.slug = slugify(self.title)
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title থেকে Slug তৈরি করে।

───────────
Line: if self.status == 'published' and not self.published_at:
──────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published Status এবং Published At চেক করে।

───────────
Line: self.published_at = timezone.now()
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Published At Set করে।

───────────
**Line: super().save(*args, kwargs)
───────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Class-এর save() কল করে।

───────────
Important:

```python
# Always call super().save() at the end
# Or use update_fields for performance
```

---

৭৯.9 Delete Method Override

৭৯.৯.১ delete() Override

```python
from django.db import models
from django.utils import timezone

class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    class Meta:
        abstract = True

class Post(SoftDeleteModel):
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    def delete(self, using=None, keep_parents=False):
        """
        Soft delete instead of hard delete.
        """
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def hard_delete(self):
        """
        Hard delete (permanent).
        """
        super().delete()
    
    def restore(self):
        """
        Restore soft-deleted object.
        """
        self.is_deleted = False
        self.deleted_at = None
        self.save()
    
    @classmethod
    def get_active(cls):
        """Get all active (not deleted) objects."""
        return cls.objects.filter(is_deleted=False)
    
    @classmethod
    def get_deleted(cls):
        """Get all deleted objects."""
        return cls.objects.filter(is_deleted=True)

# Usage
post = Post.objects.get(id=1)

# Soft delete
post.delete()  # Sets is_deleted=True

# Restore
post.restore()  # Sets is_deleted=False

# Hard delete
post.hard_delete()  # Permanently deletes

# Get active posts
active_posts = Post.get_active()
```

---

৭৯.10 Model Methods-এর ব্যবহারিক উদাহরণ

৭৯.১০.১ Complete Blog Model with Methods

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.urls import reverse
from django.utils import timezone
from django.utils.text import slugify

class Post(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True, blank=True)
    content = models.TextField()
    excerpt = models.TextField(blank=True)
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default='draft')
    author = models.ForeignKey(User, on_delete=models.CASCADE, related_name='posts')
    views = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    published_at = models.DateTimeField(null=True, blank=True)
    
    # ========== Magic Methods ==========
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('blog:detail', kwargs={'slug': self.slug})
    
    # ========== Property Methods ==========
    @property
    def is_published(self):
        return self.status == 'published'
    
    @property
    def is_draft(self):
        return self.status == 'draft'
    
    @property
    def is_archived(self):
        return self.status == 'archived'
    
    @property
    def reading_time(self):
        words = len(self.content.split())
        return max(1, words // 200)
    
    @property
    def comment_count(self):
        return self.comments.filter(is_approved=True).count()
    
    @property
    def age(self):
        if self.published_at:
            delta = timezone.now() - self.published_at
            return delta.days
        return None
    
    # ========== Custom Instance Methods ==========
    def get_excerpt(self, length=150):
        if self.excerpt:
            return self.excerpt
        if len(self.content) <= length:
            return self.content
        return self.content[:length].rsplit(' ', 1)[0] + '...'
    
    def increment_views(self):
        self.views += 1
        self.save(update_fields=['views'])
    
    def publish(self):
        self.status = 'published'
        self.published_at = timezone.now()
        self.save()
    
    def archive(self):
        self.status = 'archived'
        self.save()
    
    def draft(self):
        self.status = 'draft'
        self.published_at = None
        self.save()
    
    # ========== Class Methods ==========
    @classmethod
    def get_published(cls):
        return cls.objects.filter(status='published')
    
    @classmethod
    def get_drafts(cls):
        return cls.objects.filter(status='draft')
    
    @classmethod
    def get_recent(cls, limit=5):
        return cls.objects.filter(status='published').order_by('-created_at')[:limit]
    
    @classmethod
    def get_popular(cls, limit=5):
        return cls.objects.filter(status='published').order_by('-views')[:limit]
    
    # ========== Static Methods ==========
    @staticmethod
    def generate_slug(title):
        return slugify(title)
    
    @staticmethod
    def truncate_text(text, length=100):
        if len(text) <= length:
            return text
        return text[:length].rsplit(' ', 1)[0] + '...'
    
    # ========== Override Methods ==========
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
            # Ensure unique slug
            original_slug = self.slug
            counter = 1
            while Post.objects.filter(slug=self.slug).exists():
                self.slug = f"{original_slug}-{counter}"
                counter += 1
        
        if self.status == 'published' and not self.published_at:
            self.published_at = timezone.now()
        
        if self.status != 'published' and self.published_at:
            self.published_at = None
        
        super().save(*args, **kwargs)
```

---

───────────

📝 সারাংশ (Summary)

· Model Methods Model-এর আচরণ নির্ধারণ করে
· __str__() String Representation
· get_absolute_url() Absolute URL
· @property Attribute-like Method
· @classmethod Class-লেভেল Method
· @staticmethod Independent Method
· save() Override Custom Save Logic
· delete() Override Soft Delete

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
__str__() ভুলে যাওয়া Admin-এ দেখানোর জন্য দরকার
get_absolute_url() ভুলে যাওয়া Redirect-এর জন্য দরকার
save()-এ super() ভুলে যাওয়া কল করতে হবে
update_fields না ব্যবহার Performance-এর জন্য ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. __str__() Implement করুন: সব Model-এ Implement করুন।

```python
def __str__(self):
    return self.title
```

২. get_absolute_url() Implement করুন: Redirect-এর জন্য।

```python
def get_absolute_url(self):
    return reverse('blog:detail', kwargs={'slug': self.slug})
```

৩. update_fields ব্যবহার করুন: Performance-এর জন্য।

```python
self.save(update_fields=['views'])
```

---

🏋️ ব্যায়াম (Exercises)

১. __str__() Method Implement করুন।

২. get_absolute_url() Method Implement করুন।

৩. Custom Method তৈরি করুন (get_excerpt)।

৪. @property ব্যবহার করে Method তৈরি করুন।

৫. save() Override করে Slug Auto-generate করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Complete Model Methods

```python
# models.py
from django.db import models
from django.urls import reverse
from django.utils.text import slugify

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(blank=True)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('post_detail', kwargs={'slug': self.slug})
    
    @property
    def excerpt(self):
        if len(self.content) <= 100:
            return self.content
        return self.content[:100] + '...'
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Model Methods:

```python
# courses/models.py
from django.db import models
from django.urls import reverse
from django.utils.text import slugify
from django.utils import timezone

class Course(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True, blank=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    is_active = models.BooleanField(default=True)
    enrollment_count = models.IntegerField(default=0)
    rating = models.FloatField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title
    
    def get_absolute_url(self):
        return reverse('courses:detail', kwargs={'slug': self.slug})
    
    @property
    def is_free(self):
        return self.price == 0
    
    @property
    def formatted_price(self):
        if self.is_free:
            return 'Free'
        return f"${self.price:,.2f}"
    
    @property
    def rating_stars(self):
        full = int(self.rating)
        half = self.rating - full >= 0.5
        empty = 5 - full - (1 if half else 0)
        return '★' * full + ('½' if half else '') + '☆' * empty
    
    def increment_enrollment(self):
        self.enrollment_count += 1
        self.save(update_fields=['enrollment_count'])
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)
    
    @classmethod
    def get_active(cls):
        return cls.objects.filter(is_active=True)
    
    @classmethod
    def get_popular(cls, limit=5):
        return cls.objects.filter(is_active=True).order_by('-enrollment_count')[:limit]

class Enrollment(models.Model):
    student = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
    is_completed = models.BooleanField(default=False)
    progress = models.IntegerField(default=0)
    
    @property
    def is_in_progress(self):
        return not self.is_completed and self.progress > 0
    
    @property
    def progress_percentage(self):
        return f"{self.progress}%"
    
    def complete(self):
        self.is_completed = True
        self.progress = 100
        self.save()
    
    def update_progress(self, value):
        if 0 <= value <= 100:
            self.progress = value
            if value == 100:
                self.is_completed = True
            self.save()
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: __str__() Method কী?

উত্তর: __str__() Model-এর String Representation রিটার্ন করে। Admin, Shell, Debugging-এ Object দেখানোর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ২: get_absolute_url() কী?

উত্তর: get_absolute_url() Model-এর Absolute URL রিটার্ন করে। Template-এ এবং Redirect-এর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৩: @property কী?

উত্তর: @property Method-কে Attribute-এর মতো ব্যবহার করতে দেয়। post.is_published (no parentheses)।

---

প্রশ্ন ৪: @classmethod কী?

উত্তর: @classmethod Class-লেভেল Method তৈরি করে। এটি cls প্যারামিটার পায় যা Class-কে রেফারেন্স করে।

---

প্রশ্ন ৫: @staticmethod কী?

উত্তর: @staticmethod Class বা Instance-এর সাথে সম্পর্কিত নয় এমন Method তৈরি করে। self বা cls প্যারামিটার পায় না।

---

প্রশ্ন ৬: save() Override কেন করবেন?

উত্তর: save() Override করে Slug Auto-generate, Status Validation, Published At Set ইত্যাদি করা যায়।

---

প্রশ্ন ৭: update_fields কী?

উত্তর: update_fields শুধু নির্দিষ্ট Field Update করে। Performance-এর জন্য ব্যবহার করা হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 79 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৮০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই