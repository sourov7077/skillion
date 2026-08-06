━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯৪: Model Inheritance
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

পূর্ববর্তী অধ্যায়ে আমরা Data Migrations সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django-র অত্যন্ত গুরুত্বপূর্ণ এবং শক্তিশালী ফিচার—Model Inheritance—সম্পর্কে জানবো। Model Inheritance হলো Django-র একটি ফিচার যা আপনাকে এক মডেল থেকে আরেক মডেল তৈরি করতে দেয়, যা কোড পুনঃব্যবহার, সংগঠন এবং জটিল ডেটাবেস ডিজাইন সহজ করে। এই অধ্যায়ে আমরা Model Inheritance-এর প্রতিটি দিক, প্রতিটি প্রকার, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Model Inheritance কী এবং কেন এটি অপরিহার্য
• তিন ধরনের Model Inheritance: Abstract Base Classes, Multi-table Inheritance, Proxy Models
• প্রতিটি ধরনের বিস্তারিত ব্যাখ্যা ও ব্যবহার
• Abstract Base Classes-এর সম্পূর্ণ বিশ্লেষণ
• Multi-table Inheritance-এর সম্পূর্ণ বিশ্লেষণ
• Proxy Models-এর সম্পূর্ণ বিশ্লেষণ
• Meta Class Inheritance
• Field Inheritance
• Manager Inheritance
• Model Inheritance-এর সাধারণ ভুল ও সমাধান
• Skillion প্রজেক্টে Model Inheritance-এর ব্যবহারিক প্রয়োগ

───────────

৯৪.১ Model Inheritance-এর পরিচয়

৯৪.১.১ Model Inheritance কী?

Model Inheritance হলো Django-র একটি ফিচার যা আপনাকে একটি মডেল থেকে অন্য মডেল তৈরি করতে দেয়, যা প্যারেন্ট মডেলের সব ফিল্ড, মেথড এবং মেটা অপশন ইনহেরিট করে। এটি অবজেক্ট-ওরিয়েন্টেড প্রোগ্রামিং-এর ইনহেরিটেন্স কনসেপ্টকে Django-র ORM-এ নিয়ে আসে।

সহজ ভাষায়: Model Inheritance মানে হলো "একটি মডেলের সব বৈশিষ্ট্য আরেকটি মডেলে ব্যবহার করা"।

৯৪.১.২ Model Inheritance-এর প্রকারভেদ

Django তিন ধরনের Model Inheritance সমর্থন করে:

ধরন বর্ণনা ডেটাবেস আচরণ ব্যবহার ক্ষেত্র
Abstract Base Classes শুধু প্যারেন্টের ফিল্ড ও মেথড ইনহেরিট করে প্যারেন্টের জন্য টেবিল তৈরি হয় না সাধারণ ফিল্ড ও মেথড শেয়ার করা
Multi-table Inheritance প্যারেন্টের সব কিছু ইনহেরিট করে এবং নতুন টেবিল তৈরি করে প্যারেন্ট ও চাইল্ড উভয়ের জন্য টেবিল তৈরি হয় প্যারেন্টের সাথে সম্পর্কিত এক্সটেনশন
Proxy Models শুধু প্যারেন্টের আচরণ পরিবর্তন করে নতুন টেবিল তৈরি হয় না ভিন্ন ভিউ বা আচরণ প্রদান

---

৯৪.১.৩ Model Inheritance-এর সুবিধা

১. কোড পুনঃব্যবহার – সাধারণ ফিল্ড ও মেথড এক জায়গায় সংজ্ঞায়িত করা যায়।
২. সংগঠন – সম্পর্কিত মডেলগুলোকে গ্রুপ করা যায়।
৩. রক্ষণাবেক্ষণ – পরিবর্তন এক জায়গায় করলেই সব জায়গায় হয়।
৪. DRY Principle – Don't Repeat Yourself – পুনরাবৃত্তি এড়ানো যায়।
৫. জটিলতা কমানো – জটিল ডেটাবেস ডিজাইন সহজ হয়।

---

৯৪.২ Abstract Base Classes

৯৪.২.১ Abstract Base Class কী?

Abstract Base Class হলো এমন একটি মডেল যা ডেটাবেসে টেবিল তৈরি করে না, বরং অন্যান্য মডেলের জন্য বেস (ভিত্তি) হিসেবে কাজ করে। এটি শুধু ফিল্ড, মেথড এবং মেটা অপশন সংজ্ঞায়িত করে, যা চাইল্ড মডেলগুলো ইনহেরিট করে।

গুরুত্বপূর্ণ: Abstract Base Class-এর জন্য ডেটাবেসে আলাদা টেবিল তৈরি হয় না। শুধু চাইল্ড মডেলগুলোর জন্য টেবিল তৈরি হয়, যেখানে প্যারেন্টের সব ফিল্ড থাকে।

---

৯৪.২.২ Abstract Base Class তৈরি করা

```python
# models.py
from django.db import models

class TimeStampedModel(models.Model):
    """
    Abstract base class that provides created_at and updated_at fields.
    """
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True  # এটি অ্যাবস্ট্রাক্ট বানায়

class Post(TimeStampedModel):
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    def __str__(self):
        return self.title

class Comment(TimeStampedModel):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    text = models.TextField()
    
    def __str__(self):
        return f"Comment on {self.post.title}"
```

───────────
Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

Line 1-2: from django.db import models

· Django-র models মডিউল ইম্পোর্ট

Line 4: class TimeStampedModel(models.Model):

· TimeStampedModel নামের একটি মডেল ক্লাস ডিফাইন
· এটি models.Model থেকে ইনহেরিট করে

Line 5-6: ডকস্ট্রিং

· ক্লাসের উদ্দেশ্য ব্যাখ্যা করে

Line 7: created_at = models.DateTimeField(auto_now_add=True)

· created_at ফিল্ড – অবজেক্ট তৈরি হলে স্বয়ংক্রিয়ভাবে সময় সেট হয়

Line 8: updated_at = models.DateTimeField(auto_now=True)

· updated_at ফিল্ড – অবজেক্ট আপডেট হলে স্বয়ংক্রিয়ভাবে সময় সেট হয়

Line 10-11: class Meta: abstract = True

· Meta ক্লাসে abstract = True সেট করলে এটি অ্যাবস্ট্রাক্ট হয়
· Django এই ক্লাসের জন্য ডেটাবেসে টেবিল তৈরি করে না

Line 13: class Post(TimeStampedModel):

· Post মডেলটি TimeStampedModel থেকে ইনহেরিট করে
· created_at এবং updated_at ফিল্ড পায়

Line 14-15: title এবং content ফিল্ড

· Post-এর নিজস্ব ফিল্ড

Line 17-18: __str__ মেথড

· অবজেক্টের স্ট্রিং রিপ্রেজেন্টেশন

Line 20: class Comment(TimeStampedModel):

· Comment মডেলটিও TimeStampedModel থেকে ইনহেরিট করে

Line 21-22: post ForeignKey এবং text ফিল্ড

· Comment-এর নিজস্ব ফিল্ড

---

৯.৪.২.৩ Abstract Base Class-এর ডেটাবেস আচরণ

যখন আমরা python manage.py makemigrations এবং python manage.py migrate চালাই:

```sql
-- Post টেবিল (TimeStampedModel-এর ফিল্ড + Post-এর ফিল্ড)
CREATE TABLE blog_post (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    created_at datetime NOT NULL,
    updated_at datetime NOT NULL,
    title varchar(200) NOT NULL,
    content text NOT NULL
);

-- Comment টেবিল (TimeStampedModel-এর ফিল্ড + Comment-এর ফিল্ড)
CREATE TABLE blog_comment (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    created_at datetime NOT NULL,
    updated_at datetime NOT NULL,
    post_id integer NOT NULL REFERENCES blog_post(id),
    text text NOT NULL
);

-- TimeStampedModel-এর জন্য কোনো টেবিল তৈরি হয় না!
```

---

৯.৪.২.৪ Abstract Base Class-এ Meta Class Inheritance

Abstract Base Class-এর Meta ক্লাসও ইনহেরিট হয়, কিন্তু চাইল্ড মডেল ওভাররাইড করতে পারে।

```python
class BaseModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        abstract = True
        ordering = ['-created_at']  # ডিফল্ট অর্ডারিং

class Post(BaseModel):
    title = models.CharField(max_length=200)
    
    class Meta:
        ordering = ['title']  # প্যারেন্টের ordering ওভাররাইড করে

class Comment(BaseModel):
    text = models.TextField()
    # প্যারেন্টের ordering ['-created_at'] ইনহেরিট করে
```

গুরুত্বপূর্ণ: চাইল্ড মডেলের Meta ক্লাস প্যারেন্টের Meta ক্লাসের সাথে মার্জ হয়। যদি কোনো কনফ্লিক্ট হয়, চাইল্ডের Meta প্রাধান্য পায়।

---

৯.৪.২.৫ Abstract Base Class-এ সম্পর্ক (Relationships)

Abstract Base Class-এ ForeignKey, ManyToManyField, OneToOneField ব্যবহার করা যেতে পারে।

```python
class BaseModel(models.Model):
    created_by = models.ForeignKey(
        'auth.User', 
        on_delete=models.SET_NULL,
        null=True
    )
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        abstract = True

class Post(BaseModel):
    title = models.CharField(max_length=200)
    # created_by এবং created_at ইনহেরিট করে

class Comment(BaseModel):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    text = models.TextField()
    # created_by এবং created_at ইনহেরিট করে
```

---

৯.৪.২.৬ Abstract Base Class-এর ব্যবহার ক্ষেত্র

Scenario 1: টাইমস্ট্যাম্প শেয়ার করা

```python
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True
```

Scenario 2: সফট ডিলিট (Soft Delete)

```python
class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    def delete(self, using=None, keep_parents=False):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def hard_delete(self):
        super().delete()
    
    class Meta:
        abstract = True
```

Scenario 3: অডিট ট্রেইল (Audit Trail)

```python
class AuditModel(models.Model):
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='+')
    updated_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='+')
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        abstract = True
```

---

৯.৪.৩ Multi-table Inheritance

৯.৪.৩.১ Multi-table Inheritance কী?

Multi-table Inheritance হলো এমন একটি ইনহেরিটেন্স যেখানে প্যারেন্ট ও চাইল্ড উভয়ের জন্যই আলাদা টেবিল তৈরি হয়। চাইল্ড টেবিলে প্যারেন্ট টেবিলের সাথে সম্পর্ক স্থাপনের জন্য একটি OneToOneField থাকে। এটি প্যারেন্টের সব ফিল্ড, মেথড এবং মেটা অপশন ইনহেরিট করে, এবং নতুন ফিল্ড যোগ করার সুযোগ দেয়।

গুরুত্বপূর্ণ: Multi-table Inheritance-এ প্যারেন্ট এবং চাইল্ড উভয়ের জন্যই আলাদা টেবিল তৈরি হয়। চাইল্ড টেবিলে প্যারেন্টের সাথে সংযোগের জন্য OneToOneField থাকে।

---

৯.৪.৩.২ Multi-table Inheritance তৈরি করা

```python
# models.py
from django.db import models

class Place(models.Model):
    name = models.CharField(max_length=200)
    address = models.CharField(max_length=300)
    
    def __str__(self):
        return self.name

class Restaurant(Place):
    serves_hot_dogs = models.BooleanField(default=False)
    serves_pizza = models.BooleanField(default=False)
    
    def __str__(self):
        return f"{self.name} (Restaurant)"

class Park(Place):
    has_playground = models.BooleanField(default=False)
    area = models.IntegerField(help_text="Area in square meters")
    
    def __str__(self):
        return f"{self.name} (Park)"
```

───────────
Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

Line 4: class Place(models.Model):

· Place নামের একটি মডেল ডিফাইন (প্যারেন্ট)

Line 5-6: name এবং address ফিল্ড

· সাধারণ ফিল্ড

Line 8-9: __str__ মেথড

· অবজেক্টের স্ট্রিং রিপ্রেজেন্টেশন

Line 11: class Restaurant(Place):

· Restaurant মডেলটি Place থেকে ইনহেরিট করে (Multi-table Inheritance)

Line 12-13: serves_hot_dogs এবং serves_pizza ফিল্ড

· Restaurant-এর নিজস্ব ফিল্ড

Line 15-16: __str__ মেথড

· প্যারেন্টের মেথড ওভাররাইড করে

Line 18: class Park(Place):

· Park মডেলটিও Place থেকে ইনহেরিট করে

Line 19-20: has_playground এবং area ফিল্ড

· Park-এর নিজস্ব ফিল্ড

---

৯.৪.৩.৩ Multi-table Inheritance-এর ডেটাবেস আচরণ

যখন আমরা python manage.py makemigrations এবং python manage.py migrate চালাই:

```sql
-- Place টেবিল
CREATE TABLE blog_place (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    name varchar(200) NOT NULL,
    address varchar(300) NOT NULL
);

-- Restaurant টেবিল (Place-এর সাথে OneToOneField)
CREATE TABLE blog_restaurant (
    place_ptr_id integer NOT NULL PRIMARY KEY REFERENCES blog_place(id),
    serves_hot_dogs bool NOT NULL,
    serves_pizza bool NOT NULL
);

-- Park টেবিল (Place-এর সাথে OneToOneField)
CREATE TABLE blog_park (
    place_ptr_id integer NOT NULL PRIMARY KEY REFERENCES blog_place(id),
    has_playground bool NOT NULL,
    area integer NOT NULL
);
```

---

৯.৪.৩.৪ Multi-table Inheritance-এর ডেটা অ্যাক্সেস

চাইল্ড থেকে প্যারেন্ট অ্যাক্সেস:

```python
# Restaurant তৈরি
restaurant = Restaurant.objects.create(
    name="Pizza Palace",
    address="123 Main St",
    serves_hot_dogs=True,
    serves_pizza=True
)

# প্যারেন্ট অ্যাক্সেস
place = restaurant.place_ptr  # OneToOneField-এর মাধ্যমে
print(place.name)  # "Pizza Palace"

# অথবা
place = Place.objects.get(id=restaurant.id)
print(place.name)  # "Pizza Palace"
```

প্যারেন্ট থেকে চাইল্ড অ্যাক্সেস:

```python
# Place থেকে Restaurant অ্যাক্সেস
place = Place.objects.get(name="Pizza Palace")
try:
    restaurant = place.restaurant  # related_name ডিফল্ট (মডেলের নাম ছোট হাতে)
    print(restaurant.serves_pizza)  # True
except Restaurant.DoesNotExist:
    print("Not a restaurant")

# অথবা
restaurant = Restaurant.objects.get(place_ptr=place)
```

প্যারেন্ট থেকে সব চাইল্ড অ্যাক্সেস:

```python
# সব Place পেতে
places = Place.objects.all()
for place in places:
    if hasattr(place, 'restaurant'):
        print(f"{place.name} is a restaurant")
    elif hasattr(place, 'park'):
        print(f"{place.name} is a park")
    else:
        print(f"{place.name} is just a place")
```

---

৯.৪.৩.৫ Multi-table Inheritance-এর Meta Class Inheritance

Multi-table Inheritance-এ Meta ক্লাসও ইনহেরিট হয়, কিন্তু কিছু অপশন ওভাররাইড করা যায়।

```python
class Place(models.Model):
    name = models.CharField(max_length=200)
    
    class Meta:
        ordering = ['name']
        verbose_name = 'Place'

class Restaurant(Place):
    serves_pizza = models.BooleanField(default=False)
    
    class Meta:
        ordering = ['-name']  # ওভাররাইড করে
        verbose_name = 'Restaurant'  # ওভাররাইড করে
        # db_table = 'my_restaurant'  # চাইল্ডের টেবিল নাম
```

গুরুত্বপূর্ণ:

· db_table প্যারেন্ট ও চাইল্ড উভয়ের জন্য আলাদা হতে পারে।
· ordering, verbose_name ইত্যাদি ওভাররাইড করা যায়।
· abstract প্যারেন্টে True থাকলে চাইল্ডে False হয় (যদি না বলে)।

---

৯.৪.৩.৬ Multi-table Inheritance-এর সুবিধা ও অসুবিধা

সুবিধা:

1. প্যারেন্টের সব ফিল্ড ও মেথড পাওয়া যায়
2. প্যারেন্ট টেবিলে সব চাইল্ডের সাধারণ ডেটা থাকে
3. JOIN-এর মাধ্যমে সম্পর্কিত ডেটা পাওয়া যায়
4. পলিমরফিক কোয়েরি করা যায় (সব Place পেতে)

অসুবিধা:

1. অতিরিক্ত JOIN অপারেশন (পারফরম্যান্স ইমপ্যাক্ট)
2. অতিরিক্ত টেবিল (ডেটাবেস জটিলতা)
3. INSERT-এর জন্য দুটি টেবিলে ডেটা ঢোকাতে হয়
4. ডেটা ডুপ্লিকেশন (প্যারেন্টে সাধারণ ডেটা)

---

৯.৪.৩.৭ Multi-table Inheritance-এর ব্যবহার ক্ষেত্র

Scenario 1: ইউজার প্রোফাইল এক্সটেনশন

```python
class UserProfile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    location = models.CharField(max_length=100, blank=True)

class Student(UserProfile):
    student_id = models.CharField(max_length=20)
    courses = models.ManyToManyField('Course')

class Teacher(UserProfile):
    employee_id = models.CharField(max_length=20)
    department = models.CharField(max_length=100)
```

Scenario 2: কন্টেন্ট ম্যানেজমেন্ট

```python
class Content(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)
    is_published = models.BooleanField(default=False)

class Article(Content):
    body = models.TextField()
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)

class Video(Content):
    video_url = models.URLField()
    duration = models.IntegerField(help_text="Duration in seconds")

class Podcast(Content):
    audio_url = models.URLField()
    episode_number = models.IntegerField()
```

---

৯.৪.৪ Proxy Models

৯.৪.৪.১ Proxy Model কী?

Proxy Model হলো এমন একটি মডেল যা প্যারেন্ট মডেলের জন্য একটি ভিন্ন ইন্টারফেস প্রদান করে, কিন্তু ডেটাবেসে নতুন টেবিল তৈরি করে না। এটি শুধু প্যারেন্টের আচরণ (মেথড, ম্যানেজার, অর্ডারিং) পরিবর্তন করে, কিন্তু ডেটা স্টোরেজ একই থাকে।

গুরুত্বপূর্ণ: Proxy Model-এর জন্য ডেটাবেসে আলাদা টেবিল তৈরি হয় না। এটি প্যারেন্টের টেবিলই ব্যবহার করে, কিন্তু ভিন্ন আচরণ প্রদান করে।

---

৯.৪.৪.২ Proxy Model তৈরি করা

```python
# models.py
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    is_published = models.BooleanField(default=False)
    
    def __str__(self):
        return self.title

class PublishedPost(Post):
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def publish(self):
        self.is_published = True
        self.save()
    
    def __str__(self):
        return f"{self.title} (Published)"

class DraftPost(Post):
    class Meta:
        proxy = True
        ordering = ['created_at']
    
    def save_draft(self):
        self.is_published = False
        self.save()
```

───────────
Line-বাই-লাইন ব্যাখ্যা:
───────────────────────────────────

Line 4-10: Post মডেল

· সাধারণ মডেল

Line 12: class PublishedPost(Post):

· PublishedPost নামের Proxy Model তৈরি

Line 13-15: class Meta: proxy = True

· proxy = True সেট করলে এটি Proxy Model হয়
· কোনো নতুন টেবিল তৈরি হয় না

Line 16: ordering = ['-created_at']

· ডিফল্ট অর্ডারিং পরিবর্তন করে (নতুন তৈরি প্রথমে)

Line 18-19: def publish(self):

· নতুন মেথড যোগ করে

Line 21-22: __str__ ওভাররাইড করে

Line 24: class DraftPost(Post):

· আরেকটি Proxy Model

Line 25-27: proxy = True, ordering = ['created_at']

· ভিন্ন অর্ডারিং

Line 29-30: def save_draft(self):

· নতুন মেথড

---

৯.৪.৪.৩ Proxy Model-এর ডেটাবেস আচরণ

Proxy Model-এর জন্য কোনো নতুন টেবিল তৈরি হয় না।

```sql
-- শুধু Post টেবিল
CREATE TABLE blog_post (
    id integer NOT NULL PRIMARY KEY AUTOINCREMENT,
    title varchar(200) NOT NULL,
    content text NOT NULL,
    created_at datetime NOT NULL,
    is_published bool NOT NULL
);

-- PublishedPost বা DraftPost-এর জন্য কোনো টেবিল নেই!
```

---

৯.৪.৪.৪ Proxy Model-এর ডেটা অ্যাক্সেস

```python
# Post তৈরি
post = Post.objects.create(
    title="My First Post",
    content="This is my first post.",
    is_published=False
)

# Proxy Model দিয়ে অ্যাক্সেস
published_post = PublishedPost.objects.get(id=post.id)
published_post.publish()  # is_published = True
print(published_post)  # "My First Post (Published)"

# DraftPost দিয়ে অ্যাক্সেস
draft_post = DraftPost.objects.get(id=post.id)
print(draft_post)  # "My First Post"
draft_post.save_draft()  # is_published = False

# সব Post পেতে
all_posts = Post.objects.all()
published_posts = PublishedPost.objects.all()  # সব পোস্ট, কিন্তু PublishedPost ইন্টারফেসে
draft_posts = DraftPost.objects.all()  # সব পোস্ট, কিন্তু DraftPost ইন্টারফেসে
```

---

৯.৪.৪.৫ Proxy Model-এর ম্যানেজার

Proxy Model-এ কাস্টম ম্যানেজার ব্যবহার করা যায়।

```python
class PublishedPostManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)

class PublishedPost(Post):
    objects = PublishedPostManager()
    
    class Meta:
        proxy = True

# এখন PublishedPost.objects.all() শুধু প্রকাশিত পোস্ট রিটার্ন করবে
published_posts = PublishedPost.objects.all()  # শুধু is_published=True
```

একাধিক ম্যানেজার:

```python
class Post(models.Model):
    title = models.CharField(max_length=200)
    is_published = models.BooleanField(default=False)
    
    objects = models.Manager()  # ডিফল্ট ম্যানেজার

class PublishedPost(Post):
    class Meta:
        proxy = True
    
    # ডিফল্ট ম্যানেজার ওভাররাইড
    objects = PublishedPostManager()

# এখন
all_posts = Post.objects.all()  # সব পোস্ট
published_posts = PublishedPost.objects.all()  # শুধু প্রকাশিত
```

---

৯.৪.৪.৬ Proxy Model-এর ব্যবহার ক্ষেত্র

Scenario 1: ভিন্ন ভিউ বা আচরণ

```python
class User(models.Model):
    username = models.CharField(max_length=150)
    email = models.EmailField()
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)

class ActiveUser(User):
    class Meta:
        proxy = True
    
    def send_activation_email(self):
        # ইমেইল পাঠানোর লজিক
        pass

class AdminUser(User):
    class Meta:
        proxy = True
    
    def get_admin_url(self):
        return f"/admin/users/{self.id}/"
```

Scenario 2: ডিফল্ট অর্ডারিং পরিবর্তন

```python
class Task(models.Model):
    title = models.CharField(max_length=200)
    priority = models.IntegerField(default=0)
    due_date = models.DateField(null=True, blank=True)

class HighPriorityTask(Task):
    class Meta:
        proxy = True
        ordering = ['-priority', 'due_date']

class DueSoonTask(Task):
    class Meta:
        proxy = True
        ordering = ['due_date']

# HighPriorityTask.objects.all() → প্রায়োরিটি অনুযায়ী সাজানো
# DueSoonTask.objects.all() → ডিউ ডেট অনুযায়ী সাজানো
```

Scenario 3: কাস্টম মেথড যোগ করা

```python
class Product(models.Model):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField()

class DiscountedProduct(Product):
    class Meta:
        proxy = True
    
    def get_discounted_price(self, discount_percent):
        return self.price * (1 - discount_percent / 100)
    
    def is_in_stock(self):
        return self.stock > 0
```

---

৯.৪.৫ তিনটি Inheritance পদ্ধতির তুলনা

বৈশিষ্ট্য Abstract Base Classes Multi-table Inheritance Proxy Models
ডেটাবেস টেবিল শুধু চাইল্ডের প্যারেন্ট ও চাইল্ড উভয়ের শুধু প্যারেন্টের
ফিল্ড ইনহেরিট হ্যাঁ হ্যাঁ না (শুধু আচরণ)
মেথড ইনহেরিট হ্যাঁ হ্যাঁ হ্যাঁ
মেটা ইনহেরিট হ্যাঁ (মার্জ) হ্যাঁ (ওভাররাইড) হ্যাঁ (ওভাররাইড)
নতুন ফিল্ড যোগ হ্যাঁ হ্যাঁ না
কাস্টম ম্যানেজার হ্যাঁ হ্যাঁ হ্যাঁ
প্যারেন্ট কোয়েরি না হ্যাঁ (JOIN) হ্যাঁ (একই টেবিল)
JOIN প্রয়োজন না হ্যাঁ না
ডেটা ডুপ্লিকেশন না হ্যাঁ (প্যারেন্টে) না
ব্যবহার ক্ষেত্র সাধারণ ফিল্ড শেয়ার এক্সটেনশন আচরণ পরিবর্তন

---

৯.৪.৬ Model Inheritance-এর সাধারণ ভুল ও সমাধান

ভুল কারণ সমাধান
abstract = True ভুলে যাওয়া অ্যাবস্ট্রাক্টের পরিবর্তে সাধারণ মডেল তৈরি abstract = True যোগ করুন
Proxy Model-এ নতুন ফিল্ড যোগ Proxy Model-এ ফিল্ড যোগ করা যায় না Abstract বা Multi-table ব্যবহার করুন
Multi-table-এ JOIN ভুলে যাওয়া পারফরম্যান্স ইমপ্যাক্ট বুঝতে না পারা select_related() বা prefetch_related() ব্যবহার করুন
প্যারেন্টের ম্যানেজার ওভাররাইড ভুল ম্যানেজার ব্যবহার সঠিক ম্যানেজার ব্যবহার করুন
Meta Inheritance কনফ্লিক্ট প্যারেন্ট ও চাইল্ডের Meta কনফ্লিক্ট স্পষ্টভাবে ওভাররাইড করুন
Proxy Model-এ __str__ না ওভাররাইড ভুল স্ট্রিং রিপ্রেজেন্টেশন __str__ ওভাররাইড করুন

---

৯.৪.৭ Skillion প্রজেক্টে Model Inheritance-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Model Inheritance-এর ব্যবহার:

Abstract Base Classes:

```python
# common/models.py
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    created_by = models.ForeignKey('auth.User', on_delete=models.SET_NULL, null=True, related_name='+')
    
    class Meta:
        abstract = True

class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)
    
    def delete(self):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save()
    
    def hard_delete(self):
        super().delete()
    
    class Meta:
        abstract = True

# courses/models.py
class Course(TimeStampedModel, SoftDeleteModel):
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)

class Lesson(TimeStampedModel):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    content = models.TextField()
    order = models.IntegerField()
```

Multi-table Inheritance:

```python
# accounts/models.py
class UserProfile(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    bio = models.TextField(blank=True)
    profile_picture = models.ImageField(upload_to='profiles/', blank=True)
    phone = models.CharField(max_length=20, blank=True)

class Student(UserProfile):
    student_id = models.CharField(max_length=20, unique=True)
    enrolled_courses = models.ManyToManyField('courses.Course', through='enrollments.Enrollment')
    
    def get_courses(self):
        return self.enrolled_courses.all()

class Teacher(UserProfile):
    employee_id = models.CharField(max_length=20, unique=True)
    department = models.CharField(max_length=100)
    taught_courses = models.ManyToManyField('courses.Course', related_name='teachers')
    
    def get_courses(self):
        return self.taught_courses.all()
```

Proxy Models:

```python
# courses/models.py
class Course(models.Model):
    title = models.CharField(max_length=200)
    is_published = models.BooleanField(default=False)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    created_at = models.DateTimeField(auto_now_add=True)

class PublishedCourse(Course):
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def publish(self):
        self.is_published = True
        self.save()
    
    def get_enrolled_students_count(self):
        return self.enrollment_set.filter(status='active').count()

class DiscountedCourse(Course):
    class Meta:
        proxy = True
    
    def get_discounted_price(self, discount_percent):
        return self.price * (1 - discount_percent / 100)
```

---

───────────

📝 সারাংশ (Summary)

· Model Inheritance তিন ধরনের: Abstract Base Classes, Multi-table Inheritance, Proxy Models
· Abstract Base Classes: শুধু ফিল্ড ও মেথড ইনহেরিট করে, ডেটাবেসে টেবিল তৈরি হয় না
· Multi-table Inheritance: প্যারেন্ট ও চাইল্ড উভয়ের জন্য টেবিল তৈরি হয়, OneToOneField-এর মাধ্যমে সম্পর্কিত
· Proxy Models: নতুন টেবিল তৈরি হয় না, শুধু আচরণ পরিবর্তন করে
· Abstract Base Classes-এ abstract = True ব্যবহার করতে হয়
· Multi-table Inheritance-এ চাইল্ড টেবিলে প্যারেন্টের OneToOneField থাকে
· Proxy Models-এ proxy = True ব্যবহার করতে হয়
· Meta Class Inheritance সব ধরনে কাজ করে
· Manager Inheritance Proxy Models-এ বিশেষভাবে উপযোগী
· Abstract Base Classes সাধারণ ফিল্ড শেয়ারের জন্য, Multi-table Inheritance এক্সটেনশনের জন্য, Proxy Models আচরণ পরিবর্তনের জন্য

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. Abstract Base Class-এ abstract = True না দেওয়া – ডেটাবেসে অপ্রয়োজনীয় টেবিল তৈরি হয়। সমাধান: abstract = True দিন।

২. Proxy Model-এ নতুন ফিল্ড যোগ করা – Proxy Model-এ ফিল্ড যোগ করা যায় না। সমাধান: Abstract বা Multi-table ব্যবহার করুন।

৩. Multi-table Inheritance-এ JOIN না ব্যবহার করা – পারফরম্যান্স খারাপ হয়। সমাধান: select_related() ব্যবহার করুন।

৪. Meta Inheritance কনফ্লিক্ট – প্যারেন্ট ও চাইল্ডের Meta কনফ্লিক্ট। সমাধান: স্পষ্টভাবে ওভাররাইড করুন।

৫. Proxy Model-এ ম্যানেজার না পরিবর্তন করা – কাস্টম ম্যানেজারের সুবিধা না পাওয়া। সমাধান: কাস্টম ম্যানেজার যোগ করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. Abstract Base Classes ব্যবহার করুন সাধারণ ফিল্ড শেয়ারের জন্য:

```python
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    class Meta:
        abstract = True
```

২. Multi-table Inheritance ব্যবহার করুন যখন প্যারেন্টের টেবিলে JOIN প্রয়োজন:

```python
class Place(models.Model):
    name = models.CharField(max_length=200)
class Restaurant(Place):
    serves_pizza = models.BooleanField(default=False)
```

৩. Proxy Models ব্যবহার করুন বিভিন্ন ভিউ বা আচরণের জন্য:

```python
class PublishedPost(Post):
    class Meta:
        proxy = True
    def publish(self):
        self.is_published = True
        self.save()
```

৪. Proxy Models-এ কাস্টম ম্যানেজার ব্যবহার করুন:

```python
class PublishedPostManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)
```

৫. Multi-table Inheritance-এ select_related() ব্যবহার করুন:

```python
restaurants = Restaurant.objects.select_related('place_ptr').all()
```

───────────

🏋️ ব্যায়াম (Exercises)

১. একটি Abstract Base Class তৈরি করুন যা created_at এবং updated_at ফিল্ড প্রদান করে।

```python
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    class Meta:
        abstract = True
```

২. Multi-table Inheritance ব্যবহার করে একটি Place এবং Restaurant মডেল তৈরি করুন।

```python
class Place(models.Model):
    name = models.CharField(max_length=200)
class Restaurant(Place):
    serves_pizza = models.BooleanField(default=False)
```

৩. Proxy Model ব্যবহার করে PublishedPost তৈরি করুন যা শুধু প্রকাশিত পোস্ট দেখায়।

```python
class PublishedPostManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_published=True)
class PublishedPost(Post):
    objects = PublishedPostManager()
    class Meta:
        proxy = True
```

৪. Abstract Base Class ব্যবহার করে SoftDeleteModel তৈরি করুন।

```python
class SoftDeleteModel(models.Model):
    is_deleted = models.BooleanField(default=False)
    def delete(self):
        self.is_deleted = True
        self.save()
    class Meta:
        abstract = True
```

৫. Multi-table Inheritance-এ select_related() ব্যবহার করে কোয়েরি অপটিমাইজ করুন।

```python
restaurants = Restaurant.objects.select_related('place_ptr').all()
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: কন্টেন্ট ম্যানেজমেন্ট সিস্টেম

```python
# models.py
from django.db import models

# Abstract Base Class
class Content(models.Model):
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)
    is_published = models.BooleanField(default=False)
    
    class Meta:
        abstract = True
    
    def publish(self):
        self.is_published = True
        self.save()

# Multi-table Inheritance
class Article(Content):
    body = models.TextField()
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)

class Video(Content):
    video_url = models.URLField()
    duration = models.IntegerField()

class Podcast(Content):
    audio_url = models.URLField()
    episode_number = models.IntegerField()

# Proxy Models
class PublishedArticle(Article):
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def get_summary(self):
        return self.body[:200] + '...'

class PublishedVideo(Video):
    class Meta:
        proxy = True
        ordering = ['-created_at']
    
    def get_duration_minutes(self):
        return self.duration // 60
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Abstract Base Classes এবং Multi-table Inheritance-এর মধ্যে পার্থক্য কী?

উত্তর: Abstract Base Classes-এর জন্য প্যারেন্ট টেবিল তৈরি হয় না, শুধু চাইল্ড টেবিলে প্যারেন্টের ফিল্ড থাকে। Multi-table Inheritance-এ প্যারেন্ট ও চাইল্ড উভয়ের জন্য আলাদা টেবিল তৈরি হয় এবং OneToOneField-এর মাধ্যমে সম্পর্কিত হয়।

---

প্রশ্ন ২: Proxy Model কী এবং কখন ব্যবহার করবেন?

উত্তর: Proxy Model হলো এমন একটি মডেল যা প্যারেন্টের টেবিলই ব্যবহার করে, কিন্তু ভিন্ন আচরণ (মেথড, ম্যানেজার, অর্ডারিং) প্রদান করে। এটি ব্যবহার করবেন যখন ডেটাবেস স্কিমা পরিবর্তন না করে ভিন্ন ভিউ বা আচরণ চান।

---

প্রশ্ন ৩: Abstract Base Class-এ abstract = True কেন ব্যবহার করবেন?

উত্তর: abstract = True ব্যবহার করলে Django ওই মডেলের জন্য ডেটাবেসে টেবিল তৈরি করে না। এটি শুধু বেস ক্লাস হিসেবে কাজ করে, যা অন্যান্য মডেল ইনহেরিট করে।

---

প্রশ্ন ৪: Multi-table Inheritance-এ পারফরম্যান্স কীভাবে উন্নত করবেন?

উত্তর: select_related() ব্যবহার করে JOIN অপটিমাইজ করা যায়। উদাহরণ: Restaurant.objects.select_related('place_ptr').all()

---

প্রশ্ন ৫: Proxy Model-এ নতুন ফিল্ড যোগ করা যায় না কেন?

উত্তর: Proxy Model নতুন টেবিল তৈরি করে না, তাই নতুন ফিল্ড সংরক্ষণ করার জায়গা নেই। এটি শুধু প্যারেন্টের টেবিলই ব্যবহার করে।

---

প্রশ্ন ৬: Meta Class Inheritance কীভাবে কাজ করে?

উত্তর: Abstract Base Class-এ Meta মার্জ হয়; Multi-table Inheritance-এ Meta ওভাররাইড করা যায়; Proxy Model-এ Meta ওভাররাইড করা যায় কিন্তু db_table পরিবর্তন করা যায় না।

---

প্রশ্ন ৭: Manager Inheritance কী?

উত্তর: Proxy Model-এ কাস্টম ম্যানেজার ব্যবহার করা যায়, যা প্যারেন্টের ম্যানেজারকে ওভাররাইড করে। এটি ভিন্ন কোয়েরি বা ফিল্টার প্রদান করতে সাহায্য করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৯৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ৯৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই