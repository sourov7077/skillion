অধ্যায় ৭৪: Model Field Options

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Model Fields সম্পর্কে বিস্তারিত জানলাম। এখন Model Field Options (মডেল ফিল্ড অপশন) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Field Options হলো Django Model Fields-এর বিশেষ বৈশিষ্ট্য (Properties) যা ফিল্ডের আচরণ, ভ্যালিডেশন, এবং ডেটাবেস কনফিগারেশন নির্ধারণ করে। এই অধ্যায়ে আমরা প্রতিটি Field Option-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি ব্যবহার অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Field Option কী এবং কেন এটি দরকার
• null
• blank
• default
• unique
• primary_key
• db_index
• editable
• choices
• help_text
• verbose_name
• error_messages
• validators
• db_column
• db_tablespace
• Field Options-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭৪.১ Field Option কী?

৭৪.১.১ Field Option-এর সংজ্ঞা

Field Option (ফিল্ড অপশন) হলো Django Model Field-এর একটি প্যারামিটার (Parameter) যা ফিল্ডের আচরণ (Behavior), ভ্যালিডেশন (Validation), এবং ডেটাবেস কনফিগারেশন (Database Configuration) নির্ধারণ করে।

সহজ ভাষায়: Field Option হলো ফিল্ডের বিশেষ বৈশিষ্ট্য—যেমন "এই ফিল্ডটি খালি রাখা যায় কি না", "এই ফিল্ডের ডিফল্ট মান কী", "এই ফিল্ডটি অনন্য হতে হবে কি না" ইত্যাদি।

৭৪.১.2 Field Option-এর সাদৃশ্য (Analogy)

Field Option বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি ফর্ম (Form) পূরণ করছেন। ফর্মের প্রতিটি ফিল্ডের কিছু বৈশিষ্ট্য আছে—"নাম 필্ডটি পূরণ করতে হবে", "ইমেইল ফিল্ডটি অনন্য হতে হবে", "বয়স ফিল্ডের ডিফল্ট মান ১৮" ইত্যাদি।

Field Option ঠিক তেমনই—এটি ফিল্ডের বৈশিষ্ট্য নির্ধারণ করে।

৭৪.১.3 Field Options-এর প্রকারভেদ

```
Field Options
│
├── Database Options
│   ├── null
│   ├── db_column
│   ├── db_index
│   └── db_tablespace
│
├── Validation Options
│   ├── blank
│   ├── choices
│   ├── validators
│   └── error_messages
│
├── Behavior Options
│   ├── default
│   ├── unique
│   ├── primary_key
│   └── editable
│
└── Display Options
    ├── help_text
    └── verbose_name
```

---

৭৪.2 null

৭৪.২.১ null Option-এর সংজ্ঞা

null (ন্যুল) Option নির্ধারণ করে যে ডেটাবেসে ফিল্ডটি NULL মান গ্রহণ করবে কিনা। এটি ডেটাবেস-লেভেল অপশন।

```python
from django.db import models

class Product(models.Model):
    # null=True - NULL অনুমোদিত
    description = models.TextField(null=True)
    
    # null=False - NULL অনুমোদিত নয় (ডিফল্ট)
    name = models.CharField(max_length=100, null=False)
    
    # With both null and blank
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        null=True,
        blank=True
    )
```

৭৪.২.2 null Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: description = models.TextField(null=True)
────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Description Field-এ NULL অনুমোদন করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
ডেটাবেসে description কলামে NULL মান রাখা যায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
NULL রাখা যেত না (NOT NULL)।

───────────
Word 1: null=True
━━━━━━━━━━━━━━━━━
অর্থ: Null Allowed
উদ্দেশ্য: ডেটাবেসে NULL অনুমোদন
Database: NULL
Default: False

───────────
SQL Generated:

```sql
-- null=True
CREATE TABLE products (
    description TEXT NULL
);

-- null=False
CREATE TABLE products (
    name VARCHAR(100) NOT NULL
);
```

৭৪.২.3 null vs blank

দিক null blank
Level Database Form/Validation
Meaning NULL allowed Empty allowed
Default False False
String Field ব্যবহার করবেন না ব্যবহার করুন
Number Field ব্যবহার করুন ব্যবহার করুন

```python
# String Field - null ব্যবহার করবেন না
name = models.CharField(max_length=100, blank=True)  # ✅ সঠিক
name = models.CharField(max_length=100, null=True)   # ❌ ভুল

# Number Field - null ব্যবহার করুন
price = models.IntegerField(null=True, blank=True)   # ✅ সঠিক
```

---

৭৪.3 blank

৭৪.৩.১ blank Option-এর সংজ্ঞা

blank (ব্ল্যাংক) Option নির্ধারণ করে যে ফর্মে ফিল্ডটি খালি (Empty) রাখা যাবে কিনা। এটি ফর্ম-লেভেল অপশন।

```python
from django.db import models

class Post(models.Model):
    # blank=True - খালি রাখা যায়
    excerpt = models.TextField(blank=True)
    
    # blank=False - খালি রাখা যায় না (ডিফল্ট)
    title = models.CharField(max_length=200, blank=False)
    
    # With null
    image = models.ImageField(
        upload_to='posts/',
        null=True,
        blank=True
    )
```

৭৪.৩.2 blank Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: excerpt = models.TextField(blank=True)
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Excerpt Field খালি রাখার অনুমোদন দেওয়ার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
ফর্মে excerpt ফিল্ড খালি রাখা যায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
ফর্মে খালি রাখা যেত না (Validation Error)।

───────────
Word 1: blank=True
━━━━━━━━━━━━━━━━━
অর্থ: Blank Allowed
উদ্দেশ্য: ফর্মে খালি রাখার অনুমোদন
Level: Form/Validation
Default: False

---

৭৪.4 default

৭৪.৪.১ default Option-এর সংজ্ঞা

default (ডিফল্ট) Option ফিল্ডের ডিফল্ট মান (Default Value) নির্ধারণ করে।

```python
from django.db import models
from datetime import datetime

class Product(models.Model):
    # Static default
    status = models.CharField(max_length=20, default='active')
    
    # Number default
    stock = models.IntegerField(default=0)
    
    # Boolean default
    is_active = models.BooleanField(default=True)
    
    # Callable default
    created_at = models.DateTimeField(default=datetime.now)
    
    # Lambda default
    slug = models.SlugField(default=lambda: 'default-slug')
    
    # Default with choices
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
    ]
    status = models.CharField(
        max_length=10,
        choices=STATUS_CHOICES,
        default='draft'
    )
```

৭৪.৪.2 default Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: status = models.CharField(max_length=20, default='active')
────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Status Field-এর ডিফল্ট মান নির্ধারণ করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
নতুন Object তৈরি হলে 'active' মান সেট হয়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
ডিফল্ট মান থাকত না (Error বা NULL)।

───────────
Word 1: default='active'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Default Value
উদ্দেশ্য: ডিফল্ট মান নির্ধারণ
Type: যেকোনো মান বা Callable

───────────
Line: created_at = models.DateTimeField(default=datetime.now)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Callable Default ব্যবহার করার জন্য।

───────────
Word 1: datetime.now
━━━━━━━━━━━━━━━━━━━
অর্থ: Callable Default
উদ্দেশ্য: Function কল করে মান তৈরি

───────────
⚠️ Important: default=datetime.now() (❌) vs default=datetime.now (✅)

```python
# ❌ ভুল - Function Call (migration-এ একবারই Set হয়)
created_at = models.DateTimeField(default=datetime.now())

# ✅ সঠিক - Function Reference (প্রতি বার Call হয়)
created_at = models.DateTimeField(default=datetime.now)
```

---

৭৪.5 unique

৭৪.৫.১ unique Option-এর সংজ্ঞা

unique (ইউনিক) Option নির্ধারণ করে যে ফিল্ডের মান অনন্য (Unique) হতে হবে কিনা।

```python
from django.db import models

class User(models.Model):
    # Single field unique
    username = models.CharField(max_length=50, unique=True)
    email = models.EmailField(unique=True)
    
    # Not unique
    first_name = models.CharField(max_length=50)
    last_name = models.CharField(max_length=50)

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
```

৭৪.৫.2 unique Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: username = models.CharField(max_length=50, unique=True)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Username Field Unique করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
ডেটাবেসে username কলামে UNIQUE Constraint যোগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
একই username একাধিক বার ব্যবহার করা যেত।

───────────
Word 1: unique=True
━━━━━━━━━━━━━━━━━
অর্থ: Unique Constraint
উদ্দেশ্য: ফিল্ড অনন্য হতে হবে
Database: UNIQUE
Default: False

───────────
SQL Generated:

```sql
CREATE TABLE users (
    username VARCHAR(50) UNIQUE,
    email VARCHAR(254) UNIQUE
);
```

৭৪.৫.3 unique_together

```python
class Enrollment(models.Model):
    student = models.ForeignKey('Student', on_delete=models.CASCADE)
    course = models.ForeignKey('Course', on_delete=models.CASCADE)
    
    class Meta:
        unique_together = [['student', 'course']]  # এক Student এক Course-এ একবার
```

---

৭৪.6 primary_key

৭৪.৬.১ primary_key Option-এর সংজ্ঞা

primary_key (প্রাইমারি কী) Option নির্ধারণ করে যে ফিল্ডটি Primary Key হবে কিনা।

```python
import uuid
from django.db import models

class Product(models.Model):
    # Custom primary key
    sku = models.CharField(max_length=20, primary_key=True)
    name = models.CharField(max_length=100)
    
class Order(models.Model):
    # UUID as primary key
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False
    )
    order_number = models.CharField(max_length=50)
    
class Post(models.Model):
    # Auto primary key (ডিফল্ট)
    id = models.AutoField(primary_key=True)  # Optional
    title = models.CharField(max_length=200)
```

৭৪.৬.2 primary_key Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: sku = models.CharField(max_length=20, primary_key=True)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
SKU কে Primary Key হিসেবে ব্যবহার করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
sku কলামকে Primary Key তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Django AutoField Primary Key তৈরি করত।

───────────
Word 1: primary_key=True
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Primary Key
উদ্দেশ্য: ফিল্ডকে Primary Key করা
Database: PRIMARY KEY
Default: False

───────────
SQL Generated:

```sql
CREATE TABLE products (
    sku VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100)
);
```

---

৭৪.7 db_index

৭৪.৭.১ db_index Option-এর সংজ্ঞা

db_index (ডিবি ইনডেক্স) Option নির্ধারণ করে যে ফিল্ডে Database Index তৈরি হবে কিনা।

```python
from django.db import models

class Post(models.Model):
    # With index
    title = models.CharField(max_length=200, db_index=True)
    
    # With index
    created_at = models.DateTimeField(db_index=True)
    
    # Without index
    content = models.TextField()
    
    # ForeignKey automatically indexed
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
```

৭৪.৭.২ db_index Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: title = models.CharField(max_length=200, db_index=True)
─────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title Field-এ Index তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
title কলামে Database Index তৈরি করে (Query দ্রুত হয়)।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
title দিয়ে Query ধীর হতো।

───────────
Word 1: db_index=True
━━━━━━━━━━━━━━━━━━━
অর্থ: Database Index
উদ্দেশ্য: Query Performance বাড়ায়
Database: INDEX
Default: False

───────────
SQL Generated:

```sql
CREATE INDEX posts_title_idx ON posts (title);
```

৭৪.৭.৩ Meta Indexes

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField()
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    
    class Meta:
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['author', 'created_at']),
            models.Index(fields=['title'], name='title_idx'),
        ]
```

---

৭৪.8 editable

৭৪.৮.১ editable Option-এর সংজ্ঞা

editable (এডিটেবল) Option নির্ধারণ করে যে ফর্মে ফিল্ডটি এডিট (Edit) করা যাবে কিনা।

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    # Not editable (admin/form-এ দেখাবে না)
    created_at = models.DateTimeField(
        auto_now_add=True,
        editable=False
    )
    updated_at = models.DateTimeField(
        auto_now=True,
        editable=False
    )
    
    # Not editable
    slug = models.SlugField(
        max_length=220,
        unique=True,
        editable=False
    )
```

৭৪.৮.২ editable Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: created_at = models.DateTimeField(auto_now_add=True, editable=False)
─────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Created At Field Editable না করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
Form/Admin-এ created_at ফিল্ড দেখায় না।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
User created_at Edit করতে পারত।

───────────
Word 1: editable=False
━━━━━━━━━━━━━━━━━━━
অর্থ: Not Editable
উদ্দেশ্য: Form-এ Edit না করা
Default: True

---

৭৪.9 choices

৭৪.৯.১ choices Option-এর সংজ্ঞা

choices (চয়েস) Option ফিল্ডের জন্য নির্দিষ্ট মান (Limited Choices) নির্ধারণ করে।

```python
from django.db import models

class Student(models.Model):
    # Choices as list of tuples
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
    
    # Choices as tuple of tuples
    STATUS_CHOICES = (
        ('active', 'Active'),
        ('inactive', 'Inactive'),
        ('suspended', 'Suspended'),
    )
    
    status = models.CharField(
        max_length=10,
        choices=STATUS_CHOICES,
        default='active'
    )
    
    # Choices from another model
    DEPARTMENT_CHOICES = [
        ('cs', 'Computer Science'),
        ('math', 'Mathematics'),
        ('phy', 'Physics'),
    ]
    department = models.CharField(
        max_length=10,
        choices=DEPARTMENT_CHOICES
    )
```

৭৪.৯.2 choices Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: GENDER_CHOICES = [('M', 'Male'), ('F', 'Female'), ('O', 'Other')]
───────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Gender Choices তৈরি করার জন্য।

───────────
Word 1: GENDER_CHOICES
━━━━━━━━━━━━━━━━━━━
অর্থ: Choices List
উদ্দেশ্য: নির্দিষ্ট মানের তালিকা
Format: [(value, display), ...]

───────────
Line: gender = models.CharField(max_length=1, choices=GENDER_CHOICES)
─────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Choices সহ Field তৈরি করার জন্য।

───────────
Word 1: choices=GENDER_CHOICES
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Choices
উদ্দেশ্য: নির্দিষ্ট মান নির্ধারণ

───────────
Usage:

```python
# In views
student = Student.objects.get(id=1)
print(student.get_gender_display())  # Male

# In template
{{ student.get_gender_display }}  # Female
```

---

৭৪.10 help_text

৭৪.১০.১ help_text Option-এর সংজ্ঞা

help_text (হেল্প টেক্সট) ফিল্ডের জন্য সাহায্য টেক্সট (Help Text) যোগ করে।

```python
from django.db import models

class Product(models.Model):
    name = models.CharField(
        max_length=100,
        help_text='Enter the product name (max 100 characters)'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        help_text='Enter the product price in USD'
    )
    
    description = models.TextField(
        help_text='Enter a detailed description of the product'
    )
```

৭৪.১০.২ help_text Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: name = models.CharField(max_length=100, help_text='Enter the product name')
────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Help Text যোগ করার জন্য।

───────────
Word 1: help_text='Enter the product name'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Help Text
উদ্দেশ্য: User-কে সাহায্য করা
Display: Form-এ Field-এর নিচে দেখায়

---

৭৪.11 verbose_name

৭৪.১১.১ verbose_name Option-এর সংজ্ঞা

verbose_name (ভার্বোস নাম) ফিল্ডের পড়ার মতো নাম (Human-readable Name) নির্ধারণ করে।

```python
from django.db import models

class Person(models.Model):
    first_name = models.CharField(
        max_length=50,
        verbose_name='First Name'
    )
    
    last_name = models.CharField(
        max_length=50,
        verbose_name='Last Name'
    )
    
    email = models.EmailField(
        verbose_name='Email Address'
    )
    
    # Verbose name with spaces
    date_of_birth = models.DateField(
        verbose_name='Date of Birth'
    )
```

৭৪.১১.২ verbose_name Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: first_name = models.CharField(max_length=50, verbose_name='First Name')
────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Human-readable Name সেট করার জন্য।

───────────
Word 1: verbose_name='First Name'
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Verbose Name
উদ্দেশ্য: পড়ার মতো নাম
Display: Form/Admin-এ দেখায়

───────────
Without verbose_name:

· Field: first_name
· Display: First name (Django auto-generates)

With verbose_name:

· Field: first_name
· Display: First Name (Custom)

---

৭৪.12 error_messages

৭৪.১২.১ error_messages Option-এর সংজ্ঞা

error_messages (এরর মেসেজ) ফিল্ডের এরর মেসেজ কাস্টমাইজ করে।

```python
from django.db import models

class User(models.Model):
    username = models.CharField(
        max_length=50,
        unique=True,
        error_messages={
            'unique': 'This username is already taken. Please choose another.',
            'max_length': 'Username must be 50 characters or less.',
            'required': 'Username is required.',
        }
    )
    
    email = models.EmailField(
        unique=True,
        error_messages={
            'unique': 'This email is already registered.',
            'invalid': 'Please enter a valid email address.',
            'required': 'Email address is required.',
        }
    )
```

৭৪.১২.২ error_messages Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: error_messages={'unique': 'This username is already taken.'}
──────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Error Message যোগ করার জন্য।

───────────
Word 1: error_messages
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Error Messages
উদ্দেশ্য: Custom Error Message
Keys: unique, invalid, required, max_length, min_length

---

৭৪.13 validators

৭৪.১৩.১ validators Option-এর সংজ্ঞা

validators (ভ্যালিডেটর) ফিল্ডের জন্য Custom Validation যোগ করে।

```python
from django.db import models
from django.core.exceptions import ValidationError

# Custom validators
def validate_phone(value):
    if not value.isdigit():
        raise ValidationError('Phone must contain only digits')
    if len(value) != 11:
        raise ValidationError('Phone must be 11 digits')
    if not value.startswith('01'):
        raise ValidationError('Phone must start with 01')

def validate_age(value):
    if value < 0:
        raise ValidationError('Age cannot be negative')
    if value > 150:
        raise ValidationError('Age cannot be greater than 150')

def validate_positive(value):
    if value < 0:
        raise ValidationError('Value must be positive')

class Person(models.Model):
    phone = models.CharField(
        max_length=11,
        validators=[validate_phone]
    )
    
    age = models.IntegerField(
        validators=[validate_age]
    )
    
    score = models.IntegerField(
        validators=[validate_positive]
    )
    
    # Multiple validators
    email = models.EmailField(
        validators=[
            validate_email_domain,
            validate_email_format
        ]
    )
```

৭৪.১৩.২ validators Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: phone = models.CharField(max_length=11, validators=[validate_phone])
─────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Validator যোগ করার জন্য।

───────────
Word 1: validators=[validate_phone]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Validators
উদ্দেশ্য: Custom Validation
Type: List of functions

───────────
Validator Function:

```python
def validate_phone(value):
    if not value.isdigit():
        raise ValidationError('Phone must contain only digits')
```

---

৭৪.14 db_column

৭৪.১৪.১ db_column Option-এর সংজ্ঞা

db_column (ডিবি কলাম) ডেটাবেসে কলামের নাম (Column Name) কাস্টমাইজ করে।

```python
from django.db import models

class Product(models.Model):
    # Field name: product_name, Database column: name
    product_name = models.CharField(
        max_length=100,
        db_column='name'
    )
    
    # Field name: price_usd, Database column: price
    price_usd = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        db_column='price'
    )
```

৭৪.১৪.২ db_column Option-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: product_name = models.CharField(max_length=100, db_column='name')
──────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Database Column Name কাস্টমাইজ করার জন্য।

───────────
Word 1: db_column='name'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Database Column
উদ্দেশ্য: ডেটাবেস কলামের নাম
Default: Field নাম

───────────
SQL Generated:

```sql
CREATE TABLE products (
    name VARCHAR(100)  -- db_column='name'
);
```

---

৭৪.15 Field Options-এর ব্যবহারিক উদাহরণ

৭৪.১৫.১ Complete Model with All Options

```python
# models.py
from django.db import models
from django.core.exceptions import ValidationError
import uuid

def validate_positive(value):
    if value < 0:
        raise ValidationError('Value must be positive')

def validate_phone(value):
    if not value.isdigit():
        raise ValidationError('Phone must contain only digits')
    if len(value) != 11:
        raise ValidationError('Phone must be 11 digits')

class Product(models.Model):
    STATUS_CHOICES = [
        ('draft', 'Draft'),
        ('published', 'Published'),
        ('archived', 'Archived'),
    ]
    
    # Primary Key
    id = models.UUIDField(
        primary_key=True,
        default=uuid.uuid4,
        editable=False
    )
    
    # Basic fields with options
    name = models.CharField(
        max_length=200,
        db_index=True,
        help_text='Enter the product name',
        verbose_name='Product Name',
        error_messages={
            'max_length': 'Name must be 200 characters or less.',
            'required': 'Product name is required.',
        }
    )
    
    sku = models.CharField(
        max_length=50,
        unique=True,
        help_text='Unique product identifier',
        verbose_name='SKU',
        error_messages={
            'unique': 'This SKU already exists.',
        }
    )
    
    description = models.TextField(
        blank=True,
        help_text='Enter a detailed description',
        verbose_name='Description'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        default=0.00,
        validators=[validate_positive],
        help_text='Enter the price in USD',
        verbose_name='Price'
    )
    
    stock = models.PositiveIntegerField(
        default=0,
        help_text='Current stock quantity',
        verbose_name='Stock'
    )
    
    status = models.CharField(
        max_length=10,
        choices=STATUS_CHOICES,
        default='draft',
        help_text='Product status',
        verbose_name='Status'
    )
    
    is_active = models.BooleanField(
        default=True,
        help_text='Check to activate this product',
        verbose_name='Active'
    )
    
    phone = models.CharField(
        max_length=11,
        blank=True,
        validators=[validate_phone],
        help_text='Contact phone number',
        verbose_name='Phone'
    )
    
    image = models.ImageField(
        upload_to='products/%Y/%m/%d/',
        blank=True,
        null=True,
        help_text='Upload product image',
        verbose_name='Image'
    )
    
    # Auto fields
    created_at = models.DateTimeField(
        auto_now_add=True,
        editable=False,
        db_index=True
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        editable=False
    )
    
    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Product'
        verbose_name_plural = 'Products'
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['status', 'is_active']),
        ]
    
    def __str__(self):
        return self.name
    
    def save(self, *args, **kwargs):
        if not self.sku:
            self.sku = self.generate_sku()
        super().save(*args, **kwargs)
    
    def generate_sku(self):
        import hashlib
        return hashlib.md5(self.name.encode()).hexdigest()[:10].upper()
```

---

───────────

📝 সারাংশ (Summary)

· Field Options ফিল্ডের আচরণ ও বৈশিষ্ট্য নির্ধারণ করে
· null Database NULL অনুমোদন
· blank Form খালি অনুমোদন
· default ডিফল্ট মান
· unique অনন্য হতে হবে
· primary_key Primary Key
· db_index Database Index
· editable Edit করা যাবে না
· choices নির্দিষ্ট মান
· help_text সাহায্য টেক্সট
· verbose_name পড়ার মতো নাম
· error_messages Custom Error Messages
· validators Custom Validation
· db_column Database Column Name

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
String Field-এ null=True null ব্যবহার করবেন না
Number Field-এ blank=True ছাড়া null null=True দিয়ে blank=True দিন
default-এ function call function reference দিন
unique_together ভুলে যাওয়া Meta-তে যোগ করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. String Field-এ blank=True ব্যবহার করুন: null ব্যবহার করবেন না।

```python
name = models.CharField(max_length=100, blank=True)  # ✅
```

২. Number Field-এ null=True, blank=True ব্যবহার করুন:

```python
price = models.IntegerField(null=True, blank=True)  # ✅
```

৩. choices ব্যবহার করুন: নির্দিষ্ট মানের জন্য।

```python
STATUS_CHOICES = [('draft', 'Draft'), ('published', 'Published')]
status = models.CharField(max_length=10, choices=STATUS_CHOICES)
```

---

🏋️ ব্যায়াম (Exercises)

১. null=True ব্যবহার করে একটি Field তৈরি করুন।

২. blank=True ব্যবহার করে একটি Field তৈরি করুন।

৩. default ব্যবহার করে একটি Field তৈরি করুন।

৪. unique=True ব্যবহার করে একটি Field তৈরি করুন।

৫. choices ব্যবহার করে একটি Field তৈরি করুন。

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Product Model with All Options

```python
# models.py
from django.db import models
from django.core.exceptions import ValidationError
import uuid

def validate_price(value):
    if value < 0:
        raise ValidationError('Price cannot be negative')

class Product(models.Model):
    CATEGORY_CHOICES = [
        ('electronics', 'Electronics'),
        ('clothing', 'Clothing'),
        ('books', 'Books'),
    ]
    
    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
    
    name = models.CharField(
        max_length=200,
        db_index=True,
        help_text='Enter product name',
        verbose_name='Product Name'
    )
    
    sku = models.CharField(max_length=50, unique=True)
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        validators=[validate_price],
        help_text='Enter price'
    )
    
    category = models.CharField(
        max_length=20,
        choices=CATEGORY_CHOICES,
        help_text='Select category'
    )
    
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Field Options:

```python
# courses/models.py
from django.db import models
from django.core.exceptions import ValidationError

def validate_price(value):
    if value < 0:
        raise ValidationError('Price cannot be negative')

class Course(models.Model):
    LEVEL_CHOICES = [
        ('beginner', 'Beginner'),
        ('intermediate', 'Intermediate'),
        ('advanced', 'Advanced'),
    ]
    
    title = models.CharField(
        max_length=200,
        db_index=True,
        help_text='Enter course title',
        verbose_name='Course Title'
    )
    
    slug = models.SlugField(
        max_length=220,
        unique=True,
        help_text='URL-friendly version of the title'
    )
    
    description = models.TextField(
        help_text='Enter course description',
        verbose_name='Description'
    )
    
    price = models.DecimalField(
        max_digits=10,
        decimal_places=2,
        default=0.00,
        validators=[validate_price],
        help_text='Enter course price',
        verbose_name='Price'
    )
    
    level = models.CharField(
        max_length=20,
        choices=LEVEL_CHOICES,
        default='beginner',
        help_text='Select course level'
    )
    
    is_active = models.BooleanField(
        default=True,
        help_text='Check to activate this course'
    )
    
    created_at = models.DateTimeField(
        auto_now_add=True,
        editable=False,
        db_index=True
    )
    
    updated_at = models.DateTimeField(
        auto_now=True,
        editable=False
    )
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['-created_at']),
            models.Index(fields=['is_active']),
        ]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: null=True এবং blank=True-এর মধ্যে পার্থক্য কী?

উত্তর: null=True ডেটাবেসে NULL অনুমোদন, blank=True ফর্মে খালি অনুমোদন। null ডেটাবেস-লেভেল, blank ফর্ম-লেভেল।

---

প্রশ্ন ২: String Field-এ কেন null=True ব্যবহার করবেন না?

উত্তর: String Field-এ null=True ব্যবহার করলে দুটি খালি মান হয়—NULL এবং খালি স্ট্রিং। Django তে খালি স্ট্রিং ব্যবহার করা ভালো।

---

প্রশ্ন ৩: default-এ function call এবং function reference-এর মধ্যে পার্থক্য কী?

উত্তর: default=datetime.now() function call (migration-এ একবার), default=datetime.now function reference (প্রতি বার কল হয়)।

---

প্রশ্ন ৪: choices Option কী করে?

উত্তর: choices ফিল্ডের জন্য নির্দিষ্ট মান নির্ধারণ করে। Form-এ Dropdown তৈরি করে। get_FIELD_display() দিয়ে Display Value পাওয়া যায়।

---

প্রশ্ন ৫: db_index কেন ব্যবহার করবেন?

উত্তর: db_index Database Index তৈরি করে, যা Query Performance বাড়ায়। বেশি Filter/Ordering করা ফিল্ডে ব্যবহার করা উচিত।

---

প্রশ্ন ৬: editable=False কী করে?

উত্তর: editable=False Form/Admin-এ ফিল্ড দেখায় না এবং Edit করা যায় না। Auto fields (created_at, updated_at) এর জন্য ব্যবহার করা হয়।

---

প্রশ্ন ৭: validators কী?

উত্তর: validators Custom Validation যোগ করে। ফাংশন লিস্ট আকারে দিতে হয়। ValidationError Raise করলে ফর্ম Invalid হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 74 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই