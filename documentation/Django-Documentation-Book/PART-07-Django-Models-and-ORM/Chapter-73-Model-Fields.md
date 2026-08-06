অধ্যায় ৭৩: Model Fields

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Django ORM সম্পর্কে বিস্তারিত জানলাম। এখন Model Fields (মডেল ফিল্ড) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Model Fields হলো Django Model-এর বিল্ডিং ব্লক (Building Blocks)—এগুলি ডেটাবেসের কলাম নির্ধারণ করে। এই অধ্যায়ে আমরা প্রতিটি Field Type, প্রতিটি Option, এবং তাদের ব্যবহার অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Model Field কী এবং কেন এটি দরকার
• Field Types (String, Number, Date, File, etc.)
• Field Options (null, blank, default, etc.)
• Field Attributes
• Custom Fields
• Field-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭৩.১ Model Field কী?

৭৩.১.১ Model Field-এর সংজ্ঞা

Model Field (মডেল ফিল্ড) হলো Django Model-এর একটি Attribute যা ডেটাবেসের একটি কলাম (Column) কে প্রতিনিধিত্ব করে। প্রতিটি Field একটি নির্দিষ্ট ডেটা টাইপ (Data Type) এবং বৈশিষ্ট্য (Properties) ধারণ করে।

সহজ ভাষায়: Model Field হলো ডেটাবেস কলামের Python সংস্করণ—আপনি Python-এ Field তৈরি করেন, Django তা ডেটাবেস কলামে রূপান্তর করে।

৭৩.১.2 Model Field-এর সাদৃশ্য (Analogy)

Model Field বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি ফর্ম (Form) পূরণ করছেন। ফর্মে বিভিন্ন ফিল্ড আছে—নাম (টেক্সট), বয়স (সংখ্যা), জন্ম তারিখ (তারিখ), ছবি (ফাইল) ইত্যাদি। প্রতিটি ফিল্ড নির্দিষ্ট ধরনের ডেটা গ্রহণ করে।

Model Field ঠিক তেমনই—এটি ডেটাবেসের কলামের ধরন এবং বৈশিষ্ট্য নির্ধারণ করে।

৭৩.১.3 Field-এর কাজ

কাজ বিবরণ
Data Type ডেটার ধরন নির্ধারণ করে (String, Number, Date)
Database Column ডেটাবেসে কলাম তৈরি করে
Validation ডেটা ভ্যালিডেশন করে
Form Field Django Form-এ Field তৈরি করে
HTML Widget HTML Input তৈরি করে

---

৭৩.2 String Fields

৭৩.২.১ CharField

CharField ছোট থেকে মাঝারি আকারের টেক্সট (Text) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
from django.db import models

class Person(models.Model):
    # Basic CharField
    name = models.CharField(max_length=100)
    
    # With options
    title = models.CharField(
        max_length=200,
        blank=True,
        null=True,
        default='',
        help_text='Enter your title',
        verbose_name='Full Title'
    )
    
    # With choices
    GENDER_CHOICES = [
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]
    gender = models.CharField(
        max_length=1,
        choices=GENDER_CHOICES,
        default='O'
    )
```

CharField-এর প্যারামিটার:

প্যারামিটার বিবরণ উদাহরণ
max_length সর্বোচ্চ অক্ষর সংখ্যা (Required) max_length=100
blank খালি অনুমোদন blank=True
null NULL অনুমোদন null=True
default ডিফল্ট মান default=''
choices নির্দিষ্ট মান choices=GENDER_CHOICES
help_text সাহায্য টেক্সট help_text="Enter name"
verbose_name পড়ার মতো নাম verbose_name="Full Name"
db_index Index তৈরি db_index=True
unique অনন্য হতে হবে unique=True

৭৩.২.২ TextField

TextField বড় আকারের টেক্সট (Long Text) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    bio = models.TextField(blank=True)
    description = models.TextField(
        help_text='Enter a detailed description',
        verbose_name='Description'
    )
```

TextField vs CharField:

দিক CharField TextField
Size ছোট (max_length) বড় (unlimited)
Database VARCHAR TEXT
Form Input Field Textarea
Use Case নাম, শিরোনাম কন্টেন্ট, বিবরণ

৭৩.২.৩ SlugField

SlugField URL-বান্ধব (URL-friendly) স্ট্রিং সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(
        max_length=200,
        unique=True,
        allow_unicode=True,
        help_text='URL-friendly version of the title'
    )
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)
```

SlugField-এর প্যারামিটার:

প্যারামিটার বিবরণ উদাহরণ
max_length সর্বোচ্চ দৈর্ঘ্য max_length=200
unique অনন্য হতে হবে unique=True
allow_unicode ইউনিকোড অনুমোদন allow_unicode=True
db_index Index তৈরি db_index=True

৭৩.২.৪ EmailField

EmailField ইমেইল ঠিকানা সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class User(models.Model):
    email = models.EmailField(
        unique=True,
        max_length=254,
        help_text='Enter your email address',
        error_messages={
            'unique': 'This email is already registered.',
            'invalid': 'Please enter a valid email address.'
        }
    )
```

৭৩.২.৫ URLField

URLField URL (ওয়েব ঠিকানা) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Website(models.Model):
    name = models.CharField(max_length=100)
    url = models.URLField(
        max_length=200,
        help_text='Enter the website URL (e.g., https://example.com)'
    )
    icon = models.URLField(blank=True)
```

৭৩.২.৬ UUIDField

UUIDField UUID (Universally Unique Identifier) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
import uuid

class Order(models.Model):
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False
    )
    order_number = models.CharField(max_length=50)
```

---

৭৩.3 Number Fields

৭৩.৩.১ IntegerField

IntegerField পূর্ণসংখ্যা (Integer) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.IntegerField()
    stock = models.IntegerField(
        default=0,
        help_text='Current stock quantity'
    )
    discount = models.IntegerField(
        blank=True,
        null=True
    )
```

IntegerField Variants:

Field Range Use Case
IntegerField -2147483648 to 2147483647 সাধারণ সংখ্যা
BigIntegerField Very large বড় সংখ্যা
SmallIntegerField -32768 to 32767 ছোট সংখ্যা
PositiveIntegerField 0 to 2147483647 ধনাত্মক সংখ্যা
PositiveSmallIntegerField 0 to 32767 ছোট ধনাত্মক সংখ্যা

```python
class Product(models.Model):
    # Small integer
    rating = models.PositiveSmallIntegerField(
        default=0,
        help_text='Rating from 1 to 5'
    )
    
    # Positive integer
    stock = models.PositiveIntegerField(
        default=0,
        help_text='Stock quantity'
    )
    
    # Big integer
    sales_count = models.BigIntegerField(
        default=0,
        help_text='Total sales count'
    )
```

৭৩.৩.২ FloatField

FloatField দশমিক সংখ্যা (Floating Point) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Product(models.Model):
    name = models.CharField(max_length=100)
    weight = models.FloatField(
        help_text='Weight in kilograms'
    )
    temperature = models.FloatField(
        null=True,
        blank=True
    )
```

৭৩.৩.৩ DecimalField

DecimalField নির্ভুল দশমিক সংখ্যা (Decimal) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        help_text='Price in USD'
    )
    tax = models.DecimalField(
        max_digits=5,
        decimal_places=2,
        default=0.00
    )
    discount = models.DecimalField(
        max_digits=5,
        decimal_places=2,
        blank=True,
        null=True
    )
```

DecimalField-এর প্যারামিটার:

প্যারামিটার বিবরণ উদাহরণ
max_digits মোট অঙ্ক সংখ্যা max_digits=10
decimal_places দশমিকের পরে অঙ্ক decimal_places=2

৭৩.৩.৪ BooleanField

BooleanField সত্য/মিথ্যা (True/False) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    is_published = models.BooleanField(
        default=False,
        help_text='Check to publish this post'
    )
    is_featured = models.BooleanField(
        default=False,
        help_text='Check to feature this post'
    )
    is_active = models.BooleanField(
        default=True
    )
```

---

৭৩.4 Date/Time Fields

৭৩.৪.১ DateField

DateField তারিখ (Date) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Event(models.Model):
    name = models.CharField(max_length=100)
    date = models.DateField(
        help_text='Event date (YYYY-MM-DD)'
    )
    start_date = models.DateField(
        blank=True,
        null=True
    )
    end_date = models.DateField(
        blank=True,
        null=True
    )
```

৭৩.৪.২ DateTimeField

DateTimeField তারিখ ও সময় (Date and Time) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(
        auto_now_add=True,
        help_text='Created automatically'
    )
    updated_at = models.DateTimeField(
        auto_now=True,
        help_text='Updated automatically'
    )
    published_at = models.DateTimeField(
        blank=True,
        null=True,
        help_text='Publication date and time'
    )
```

DateTimeField-এর প্যারামিটার:

প্যারামিটার বিবরণ উদাহরণ
auto_now Save-এর সময় স্বয়ংক্রিয় Update auto_now=True
auto_now_add Create-এর সময় স্বয়ংক্রিয় Set auto_now_add=True

৭৩.৪.৩ TimeField

TimeField সময় (Time) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Schedule(models.Model):
    name = models.CharField(max_length=100)
    start_time = models.TimeField()
    end_time = models.TimeField()
    break_time = models.TimeField(
        blank=True,
        null=True
    )
```

৭৩.৪.৪ DurationField

DurationField সময়কাল (Duration) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Video(models.Model):
    title = models.CharField(max_length=100)
    duration = models.DurationField(
        help_text='Video duration (e.g., 0:30:00)'
    )
    total_time = models.DurationField(
        blank=True,
        null=True
    )
```

---

৭৩.5 File/Image Fields

৭৩.৫.১ FileField

FileField ফাইল (File) আপলোড ও সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Document(models.Model):
    title = models.CharField(max_length=100)
    file = models.FileField(
        upload_to='documents/%Y/%m/%d/',
        help_text='Upload a document file'
    )
    description = models.TextField(blank=True)
```

FileField-এর প্যারামিটার:

প্যারামিটার বিবরণ উদাহরণ
upload_to আপলোড ডিরেক্টরি upload_to='documents/'
max_length ফাইলের নামের দৈর্ঘ্য max_length=255
storage Storage System storage=MyStorage()

৭৩.৫.২ ImageField

ImageField ইমেজ (Image) আপলোড ও সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class Product(models.Model):
    name = models.CharField(max_length=100)
    image = models.ImageField(
        upload_to='products/%Y/%m/%d/',
        height_field='image_height',
        width_field='image_width',
        help_text='Upload a product image'
    )
    image_height = models.IntegerField(editable=False)
    image_width = models.IntegerField(editable=False)
    thumbnail = models.ImageField(
        upload_to='thumbnails/',
        blank=True,
        null=True
    )
```

ImageField-এর প্যারামিটার:

প্যারামিটার বিবরণ উদাহরণ
upload_to আপলোড ডিরেক্টরি upload_to='images/'
height_field Height সংরক্ষণের ফিল্ড height_field='height'
width_field Width সংরক্ষণের ফিল্ড width_field='width'

৭৩.৫.৩ FilePathField

FilePathField ফাইল সিস্টেমের পাথ (File Path) সংরক্ষণের জন্য ব্যবহৃত হয়।

```python
class StaticFile(models.Model):
    name = models.CharField(max_length=100)
    path = models.FilePathField(
        path='/static/images/',
        match='.*\.jpg$',
        recursive=True,
        allow_files=True,
        allow_folders=False
    )
```

---

৭৩.6 Relationship Fields

৭৩.৬.১ ForeignKey

ForeignKey One-to-Many সম্পর্ক তৈরি করে।

```python
class Category(models.Model):
    name = models.CharField(max_length=100)
    
class Post(models.Model):
    title = models.CharField(max_length=200)
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        related_name='posts',
        help_text='Select a category'
    )
```

৭৩.৬.২ ManyToManyField

ManyToManyField Many-to-Many সম্পর্ক তৈরি করে।

```python
class Tag(models.Model):
    name = models.CharField(max_length=50)

class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(
        Tag,
        related_name='posts',
        blank=True,
        help_text='Select tags for this post'
    )
```

৭৩.৬.৩ OneToOneField

OneToOneField One-to-One সম্পর্ক তৈরি করে।

```python
from django.contrib.auth.models import User

class Profile(models.Model):
    user = models.OneToOneField(
        User,
        on_delete=models.CASCADE,
        related_name='profile'
    )
    bio = models.TextField(blank=True)
    avatar = models.ImageField(upload_to='avatars/', blank=True)
```

---

৭৩.7 Field Options

৭৩.৭.১ Common Field Options

```python
class Product(models.Model):
    # null - Database NULL allowed
    description = models.TextField(null=True, blank=True)
    
    # blank - Form empty allowed
    notes = models.TextField(blank=True)
    
    # default - Default value
    status = models.CharField(max_length=20, default='active')
    
    # unique - Must be unique
    sku = models.CharField(max_length=50, unique=True)
    
    # primary_key - Primary key
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    
    # db_index - Create index
    name = models.CharField(max_length=100, db_index=True)
    
    # editable - Not editable
    created_at = models.DateTimeField(auto_now_add=True, editable=False)
    
    # choices - Limited choices
    GENDER_CHOICES = [('M', 'Male'), ('F', 'Female')]
    gender = models.CharField(max_length=1, choices=GENDER_CHOICES)
    
    # help_text - Help text
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        help_text='Enter the product price'
    )
    
    # verbose_name - Human-readable name
    product_name = models.CharField(
        max_length=100,
        verbose_name='Product Name'
    )
    
    # error_messages - Custom error messages
    email = models.EmailField(
        error_messages={
            'unique': 'This email is already registered.',
        }
    )
```

৭৩.৭.2 Field Options-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: description = models.TextField(null=True, blank=True)
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Description Field তৈরি করার জন্য।

───────────
Word 1: null=True
━━━━━━━━━━━━━━━━━
অর্থ: Database NULL অনুমোদন
উদ্দেশ্য: ডেটাবেসে NULL মান রাখা যায়
Use Case: ডেটাবেস-লেভেল

───────────
Word 2: blank=True
━━━━━━━━━━━━━━━━━
অর্থ: Form খালি অনুমোদন
উদ্দেশ্য: ফর্মে খালি রাখা যায়
Use Case: ফর্ম-লেভেল

───────────
Line: sku = models.CharField(max_length=50, unique=True)
────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Unique SKU Field তৈরি করার জন্য।

───────────
Word 1: unique=True
━━━━━━━━━━━━━━━━━
অর্থ: Unique Constraint
উদ্দেশ্য: মান অনন্য হতে হবে
SQL: UNIQUE

───────────
Line: name = models.CharField(max_length=100, db_index=True)
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Indexed Field তৈরি করার জন্য।

───────────
Word 1: db_index=True
━━━━━━━━━━━━━━━━━━━
অর্থ: Database Index
উদ্দেশ্য: Query Performance বাড়ায়

───────────
Line: created_at = models.DateTimeField(auto_now_add=True, editable=False)
─────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Auto Date Field তৈরি করার জন্য।

───────────
Word 1: auto_now_add=True
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Auto Add
উদ্দেশ্য: Create-এর সময় স্বয়ংক্রিয় Set

───────────
Word 2: editable=False
━━━━━━━━━━━━━━━━━━━
অর্থ: Not Editable
উদ্দেশ্য: Form-এ Edit করা যায় না

---

৭৩.8 Custom Fields

৭৩.৮.১ Custom Field তৈরি করা

```python
# fields.py
from django.db import models

class LowercaseCharField(models.CharField):
    """
    Custom field that stores strings in lowercase.
    """
    def get_prep_value(self, value):
        value = super().get_prep_value(value)
        if value is not None:
            value = value.lower()
        return value

class EncryptedTextField(models.TextField):
    """
    Custom field that encrypts data before storing.
    """
    def get_prep_value(self, value):
        if value is not None:
            value = encrypt(value)
        return value
    
    def from_db_value(self, value, expression, connection):
        if value is not None:
            value = decrypt(value)
        return value

# models.py
from .fields import LowercaseCharField, EncryptedTextField

class User(models.Model):
    username = LowercaseCharField(max_length=50, unique=True)
    email = LowercaseCharField(max_length=100)
    secret_data = EncryptedTextField()
```

---

৭৩.9 Model Fields-এর ব্যবহারিক উদাহরণ

৭৩.৯.১ Complete Blog Model

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.utils.text import slugify
import uuid

class Category(models.Model):
    name = models.CharField(
        max_length=100,
        help_text='Enter category name',
        verbose_name='Category Name'
    )
    slug = models.SlugField(
        max_length=120,
        unique=True,
        help_text='URL-friendly version of the name'
    )
    description = models.TextField(
        blank=True,
        help_text='Enter category description'
    )
    created_at = models.DateTimeField(
        auto_now_add=True,
        editable=False
    )
    
    class Meta:
        ordering = ['name']
        verbose_name_plural = 'Categories'
    
    def __str__(self):
        return self.name
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Tag(models.Model):
    name = models.CharField(
        max_length=50,
        unique=True,
        help_text='Enter tag name'
    )
    slug = models.SlugField(
        max_length=60,
        unique=True
    )
    
    def __str__(self):
        return self.name
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Post(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False
    )
    
    title = models.CharField(
        max_length=200,
        db_index=True,
        help_text='Enter the post title',
        verbose_name='Title'
    )
    
    slug = models.SlugField(
        max_length=220,
        unique=True,
        help_text='URL-friendly version of the title'
    )
    
    content = models.TextField(
        help_text='Enter the post content'
    )
    
    excerpt = models.TextField(
        blank=True,
        help_text='Short description of the post'
    )
    
    image = models.ImageField(
        upload_to='posts/%Y/%m/%d/',
        blank=True,
        null=True,
        help_text='Upload a featured image'
    )
    
    author = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='posts',
        help_text='Select the author'
    )
    
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='posts',
        help_text='Select a category'
    )
    
    tags = models.ManyToManyField(
        Tag,
        blank=True,
        related_name='posts',
        help_text='Select tags'
    )
    
    status = models.CharField(
        max_length=10,
        choices=STATUS_CHOICES,
        default='draft',
        help_text='Post status'
    )
    
    is_featured = models.BooleanField(
        default=False,
        help_text='Check to feature this post'
    )
    
    views = models.PositiveIntegerField(
        default=0,
        help_text='Number of views'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        editable=False
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        editable=False
    )
    
    published_at = models.DateTimeField(
        null=True,
        blank=True,
        help_text='Publication date and time'
    )
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['slug']),
            models.Index(fields=['status', 'is_featured']),
        ]
        verbose_name = 'Post'
        verbose_name_plural = 'Posts'
    
    def __str__(self):
        return self.title
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        if self.status == 'published' and not self.published_at:
            self.published_at = timezone.now()
        super().save(*args, **kwargs)
```

---

───────────

📝 সারাংশ (Summary)

· Model Field ডেটাবেস কলাম নির্ধারণ করে
· String Fields: CharField, TextField, SlugField, EmailField, URLField
· Number Fields: IntegerField, FloatField, DecimalField, BooleanField
· Date/Time Fields: DateField, DateTimeField, TimeField, DurationField
· File Fields: FileField, ImageField
· Relationship Fields: ForeignKey, ManyToManyField, OneToOneField
· Field Options: null, blank, default, unique, db_index, choices

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
null=True এবং blank=True গুলিয়ে ফেলা null ডেটাবেসের জন্য, blank ফর্মের জন্য
max_length ভুলে যাওয়া CharField-এ Required
DecimalField-এ max_digits ভুল সঠিক মান দিন
ImageField-এ Pillow না থাকা Pillow ইনস্টল করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. সঠিক Field Type ব্যবহার করুন: Data Type অনুযায়ী Field নির্বাচন করুন।

```python
# ❌ খারাপ
name = models.TextField()

# ✅ ভালো
name = models.CharField(max_length=100)
```

২. help_text ব্যবহার করুন: User-কে সাহায্য করতে।

```python
email = models.EmailField(help_text='Enter your email address')
```

৩. choices ব্যবহার করুন: নির্দিষ্ট মানের জন্য।

```python
STATUS_CHOICES = [('draft', 'Draft'), ('published', 'Published')]
status = models.CharField(max_length=10, choices=STATUS_CHOICES)
```

---

🏋️ ব্যায়াম (Exercises)

১. CharField তৈরি করুন।

২. TextField তৈরি করুন।

৩. DecimalField তৈরি করুন (Price)।

৪. DateTimeField তৈরি করুন (auto_now_add)।

৫. ForeignKey তৈরি করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Product Model

```python
# models.py
from django.db import models
from django.utils.text import slugify

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Product(models.Model):
    name = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.PositiveIntegerField(default=0)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    image = models.ImageField(upload_to='products/')
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Model Fields:

```python
# courses/models.py
from django.db import models
from django.contrib.auth.models import User
from django.utils.text import slugify

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Course(models.Model):
    LEVEL_CHOICES = [
        ('beginner', 'Beginner'),
        ('intermediate', 'Intermediate'),
        ('advanced', 'Advanced'),
    ]
    
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    level = models.CharField(max_length=20, choices=LEVEL_CHOICES)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    teacher = models.ForeignKey(User, on_delete=models.CASCADE)
    image = models.ImageField(upload_to='courses/', blank=True, null=True)
    is_active = models.BooleanField(default=True)
    enrollment_count = models.PositiveIntegerField(default=0)
    rating = models.FloatField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: CharField এবং TextField-এর মধ্যে পার্থক্য কী?

উত্তর: CharField max_length সহ ছোট টেক্সট, TextField বড় টেক্সট। CharField VARCHAR, TextField TEXT।

---

প্রশ্ন ২: null=True এবং blank=True-এর মধ্যে পার্থক্য কী?

উত্তর: null=True ডেটাবেসে NULL অনুমোদন, blank=True ফর্মে খালি অনুমোদন।

---

প্রশ্ন ৩: DecimalField-এর max_digits এবং decimal_places কী?

উত্তর: max_digits মোট অঙ্ক সংখ্যা, decimal_places দশমিকের পরে অঙ্ক।

---

প্রশ্ন ৪: auto_now এবং auto_now_add-এর মধ্যে পার্থক্য কী?

উত্তর: auto_now Save-এর সময় Update, auto_now_add Create-এর সময় Set।

---

প্রশ্ন ৫: ForeignKey-এ on_delete কী?

উত্তর: on_delete Parent ডিলিট হলে Child কী হবে তা নির্ধারণ করে। CASCADE, SET_NULL, PROTECT ইত্যাদি।

---

প্রশ্ন ৬: ManyToManyField-এ through কী?

উত্তর: through Intermediate Model নির্ধারণ করে, Custom Fields যোগ করতে।

---

প্রশ্ন ৭: ImageField-এ Pillow কেন দরকার?

উত্তর: Pillow Image প্রসেসিং লাইব্রেরি, ImageField-এর জন্য প্রয়োজন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 73 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই