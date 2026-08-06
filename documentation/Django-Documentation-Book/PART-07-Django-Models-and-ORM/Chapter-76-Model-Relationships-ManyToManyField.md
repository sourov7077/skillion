অধ্যায় ৭৬: Model Relationships (ManyToManyField)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে ForeignKey সম্পর্কে বিস্তারিত জানলাম। এখন ManyToManyField (মেনি-টু-মেনি ফিল্ড) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। ManyToManyField হলো Django-র একটি Relationship Field যা Many-to-Many (অনেক-থেকে-অনেক) সম্পর্ক তৈরি করে। এই অধ্যায়ে আমরা ManyToManyField-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• ManyToManyField কী এবং কেন এটি দরকার
• ManyToManyField Syntax
• through Model
• symmetrical
• related_name
• related_query_name
• limit_choices_to
• ManyToManyField Methods
• Reverse Relations
• ManyToManyField-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৭৬.১ ManyToManyField কী?

৭৬.১.১ ManyToManyField-এর সংজ্ঞা

ManyToManyField (মেনি-টু-মেনি ফিল্ড) হলো Django-র একটি Relationship Field যা Many-to-Many (অনেক-থেকে-অনেক) সম্পর্ক তৈরি করে। এটি একটি Model-কে অন্য Model-এর সাথে সংযুক্ত করে, যেখানে উভয় Model-এর একাধিক সম্পর্ক থাকতে পারে।

সহজ ভাষায়: ManyToManyField হলো উভয়মুখী সংযোগ—একটি Post-এর একাধিক Tag থাকতে পারে এবং একটি Tag-ও একাধিক Post-এর সাথে সম্পর্কিত হতে পারে।

৭৬.১.2 ManyToManyField-এর সাদৃশ্য (Analogy)

ManyToManyField বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বইয়ের দোকান চালান। প্রতিটি বই (Book) একাধিক লেখক (Author) থাকতে পারে, এবং প্রতিটি লেখক একাধিক বই লিখতে পারেন।

ManyToManyField ঠিক তেমনই—এটি অনেক-থেকে-অনেক সম্পর্ক তৈরি করে।

৭৬.১.3 ManyToManyField-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Many-to-Many উভয় Model-এর একাধিক সম্পর্ক
Through Table Junction Table তৈরি করে
Reverse Relation related_name দিয়ে Reverse Access
Methods add(), remove(), clear(), set()

---

৭৬.2 ManyToManyField Syntax

৭৬.২.১ Basic Syntax

```python
# models.py
from django.db import models

class Tag(models.Model):
    name = models.CharField(max_length=50)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    
    # ManyToManyField
    tags = models.ManyToManyField(
        Tag,  # Related Model
        blank=True,  # Optional
    )
```

৭৬.২.2 ManyToManyField-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.db import models
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Model Module ইম্পোর্ট করার জন্য।

───────────
Lines 3-6: class Tag(models.Model):
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Related Model তৈরি করার জন্য।

───────────
Lines 8-10: class Post(models.Model):
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Main Model তৈরি করার জন্য।

───────────
Line 11: tags = models.ManyToManyField(Tag, blank=True)
───────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
ManyToManyField তৈরি করার জন্য।

───────────
Word 1: tags
━━━━━━━━━━━━━━
অর্থ: Field Name
উদ্দেশ্য: ManyToManyField-এর নাম

───────────
Word 2: models.ManyToManyField
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Many-to-Many Field
উদ্দেশ্য: Many-to-Many সম্পর্ক

───────────
Word 3: Tag
━━━━━━━━━━━━━
অর্থ: Related Model
উদ্দেশ্য: কোন Model-এর সাথে সম্পর্ক

───────────
Word 4: blank=True
━━━━━━━━━━━━━━━━━
অর্থ: Optional
উদ্দেশ্য: ফিল্ড খালি রাখা যায়

───────────
SQL Generated:

```sql
-- Main table
CREATE TABLE posts (
    id INTEGER PRIMARY KEY,
    title VARCHAR(200),
    content TEXT
);

-- Junction table (auto-created)
CREATE TABLE posts_tags (
    id INTEGER PRIMARY KEY,
    post_id INTEGER REFERENCES posts(id),
    tag_id INTEGER REFERENCES tags(id)
);
```

---

৭৬.3 through Model

৭৬.৩.১ through Model কী?

through Model Junction Table-এর জন্য Custom Model ব্যবহার করে। এটি Additional Fields যোগ করতে সাহায্য করে।

```python
# models.py
from django.db import models

class Tag(models.Model):
    name = models.CharField(max_length=50)

class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(
        Tag,
        through='PostTag',  # Custom through model
        related_name='posts'
    )

class PostTag(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    tag = models.ForeignKey(Tag, on_delete=models.CASCADE)
    
    # Extra fields
    added_at = models.DateTimeField(auto_now_add=True)
    added_by = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    is_primary = models.BooleanField(default=False)
    weight = models.IntegerField(default=0)
    
    class Meta:
        unique_together = [['post', 'tag']]
```

৭৬.৩.2 through Model-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: tags = models.ManyToManyField(Tag, through='PostTag', related_name='posts')
─────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Through Model ব্যবহার করার জন্য।

───────────
Word 1: through='PostTag'
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Through Model
উদ্দেশ্য: Custom Junction Table

───────────
Lines 10-15: class PostTag(models.Model):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Through Model তৈরি করার জন্য।

───────────
Line 11: post = models.ForeignKey(Post, on_delete=models.CASCADE)
───────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Post ForeignKey যোগ করার জন্য।

───────────
Line 12: tag = models.ForeignKey(Tag, on_delete=models.CASCADE)
───────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Tag ForeignKey যোগ করার জন্য।

───────────
Lines 14-16: Extra Fields
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Additional Data যোগ করার জন্য।

───────────
Line 18: unique_together = [['post', 'tag']]
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Duplicate Entry Prevent করার জন্য।

───────────
Usage:

```python
# Add with through model
post = Post.objects.get(id=1)
tag = Tag.objects.get(id=1)
user = User.objects.get(id=1)

# Create through model
post_tag = PostTag.objects.create(
    post=post,
    tag=tag,
    added_by=user,
    is_primary=True,
    weight=10
)

# Get through model data
post_tag = PostTag.objects.get(post=post, tag=tag)
print(post_tag.added_at)
print(post_tag.is_primary)
print(post_tag.weight)
```

---

৭৬.4 symmetrical

৭৬.৪.১ symmetrical কী?

symmetrical Self-Referential ManyToManyField-এ Symmetry নির্ধারণ করে।

```python
from django.db import models

class Person(models.Model):
    name = models.CharField(max_length=100)
    
    # Symmetrical (Default)
    friends = models.ManyToManyField(
        'self',
        symmetrical=True,  # If A is friend of B, B is friend of A
        blank=True
    )
    
    # Non-symmetrical
    followers = models.ManyToManyField(
        'self',
        symmetrical=False,  # A can follow B without B following A
        related_name='following',
        blank=True
    )
```

৭৬.৪.২ symmetrical-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: friends = models.ManyToManyField('self', symmetrical=True)
────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Symmetrical Relationship তৈরি করার জন্য।

───────────
Word 1: symmetrical=True
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Symmetrical
উদ্দেশ্য: A → B হলে B → A
Default: True

───────────
Usage:

```python
person1 = Person.objects.get(id=1)
person2 = Person.objects.get(id=2)

# Symmetrical (friends)
person1.friends.add(person2)
# person2.friends automatically contains person1

# Non-symmetrical (followers)
person1.followers.add(person2)
# person2.following contains person1
# person1.followers contains person2
```

---

৭৬.5 related_name

৭৬.৫.১ related_name with ManyToManyField

```python
from django.db import models

class Tag(models.Model):
    name = models.CharField(max_length=50)

class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(
        Tag,
        related_name='posts',  # Reverse relation name
        blank=True
    )

# Usage
tag = Tag.objects.get(id=1)
posts = tag.posts.all()  # All posts with this tag
```

৭৬.৫.2 Multiple ManyToManyFields

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=200)
    
    # Multiple ManyToManyFields to same model
    tags = models.ManyToManyField(
        'Tag',
        related_name='tagged_posts',
        blank=True
    )
    
    categories = models.ManyToManyField(
        'Category',
        related_name='categorized_posts',
        blank=True
    )
```

---

৭৬.6 related_query_name

৭৬.৬.১ related_query_name

```python
from django.db import models

class Tag(models.Model):
    name = models.CharField(max_length=50)

class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(
        Tag,
        related_name='posts',
        related_query_name='post'  # For filtering
    )

# Usage
posts = Post.objects.filter(post__name='Python')  # Using related_query_name
tags = Tag.objects.filter(post__title__icontains='Django')
```

---

৭৬.7 limit_choices_to

৭৬.৭.১ limit_choices_to

```python
from django.db import models

class Tag(models.Model):
    name = models.CharField(max_length=50)
    is_active = models.BooleanField(default=True)

class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(
        Tag,
        limit_choices_to={'is_active': True},  # Only active tags
        blank=True
    )

# In form/admin, only active tags will be shown
```

---

৭৬.8 ManyToManyField Methods

৭৬.৮.১ add()

```python
# Add single object
post = Post.objects.get(id=1)
tag = Tag.objects.get(id=1)
post.tags.add(tag)

# Add multiple objects
tag1 = Tag.objects.get(id=1)
tag2 = Tag.objects.get(id=2)
post.tags.add(tag1, tag2)

# Add by ID
post.tags.add(1, 2, 3)

# Add with through model (custom through)
post_tag = PostTag.objects.create(
    post=post,
    tag=tag,
    added_by=user,
    is_primary=True
)
```

৭৬.৮.২ remove()

```python
# Remove single object
post.tags.remove(tag)

# Remove multiple objects
post.tags.remove(tag1, tag2)

# Remove by ID
post.tags.remove(1, 2, 3)

# Remove all
post.tags.clear()
```

৭৬.৮.৩ clear()

```python
# Remove all related objects
post.tags.clear()
```

৭৬.৮.৪ set()

```python
# Replace all related objects
post.tags.set([tag1, tag2, tag3])

# Replace by IDs
post.tags.set([1, 2, 3])

# With through model
post.tags.set([tag1, tag2], through_defaults={'added_by': user})
```

---

৭৬.9 Reverse Relations

৭৬.৯.१ Reverse Relation Example

```python
# models.py
class Tag(models.Model):
    name = models.CharField(max_length=50)

class Post(models.Model):
    title = models.CharField(max_length=200)
    tags = models.ManyToManyField(
        Tag,
        related_name='posts',
        blank=True
    )

# views.py
def tag_detail(request, tag_id):
    tag = get_object_or_404(Tag, id=tag_id)
    
    # Reverse relation
    posts = tag.posts.all()  # All posts with this tag
    post_count = tag.posts.count()
    published_posts = tag.posts.filter(is_published=True)
    recent_posts = tag.posts.order_by('-created_at')[:5]
    
    return render(request, 'tag_detail.html', {
        'tag': tag,
        'posts': posts,
        'post_count': post_count,
        'published_posts': published_posts,
        'recent_posts': recent_posts,
    })
```

৭৬.৯.2 Prefetch Related Data

```python
# Without prefetch (N+1 queries)
tags = Tag.objects.all()
for tag in tags:
    posts = tag.posts.all()  # Query each time

# With prefetch (2 queries)
tags = Tag.objects.prefetch_related('posts').all()
for tag in tags:
    posts = tag.posts.all()  # Already prefetched

# Prefetch with filter
tags = Tag.objects.prefetch_related(
    Prefetch('posts', queryset=Post.objects.filter(is_published=True))
).all()
```

---

৭৬.10 ManyToManyField-এর ব্যবহারিক উদাহরণ

৭৬.১০.১ Complete Blog with ManyToManyField

```python
# models.py
from django.db import models
from django.contrib.auth.models import User
from django.utils.text import slugify

class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.name
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.name)
        super().save(*args, **kwargs)

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    content = models.TextField()
    
    # ForeignKey
    category = models.ForeignKey(
        Category,
        on_delete=models.SET_NULL,
        null=True,
        related_name='posts'
    )
    
    author = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='posts'
    )
    
    # ManyToManyField
    tags = models.ManyToManyField(
        Tag,
        related_name='posts',
        blank=True
    )
    
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return self.title
    
    def save(self, *args, **kwargs):
        if not self.slug:
            self.slug = slugify(self.title)
        super().save(*args, **kwargs)
```

৭৬.১০.2 View with ManyToManyField

```python
# views.py
from django.shortcuts import render, get_object_or_404
from django.db.models import Count, Q
from .models import Post, Tag, Category

def blog_home(request):
    # Get all tags with post count
    tags = Tag.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    )
    
    # Get all categories with post count
    categories = Category.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    )
    
    # Get posts with prefetched tags and category
    posts = Post.objects.filter(
        is_published=True
    ).select_related('author', 'category').prefetch_related('tags').order_by('-created_at')
    
    return render(request, 'blog/home.html', {
        'posts': posts,
        'tags': tags,
        'categories': categories,
    })

def tag_detail(request, slug):
    tag = get_object_or_404(Tag, slug=slug)
    
    # Get posts with this tag
    posts = tag.posts.filter(is_published=True).order_by('-created_at')
    
    # Get tag with post count
    tag_detail = Tag.objects.annotate(
        post_count=Count('posts', filter=Q(posts__is_published=True))
    ).get(id=tag.id)
    
    return render(request, 'blog/tag_detail.html', {
        'tag': tag_detail,
        'posts': posts,
    })

def post_detail(request, slug):
    post = get_object_or_404(
        Post,
        slug=slug,
        is_published=True
    )
    
    # Get related posts (same category, same tags)
    related_posts = Post.objects.filter(
        is_published=True
    ).filter(
        Q(category=post.category) |
        Q(tags__in=post.tags.all())
    ).exclude(id=post.id).distinct()[:5]
    
    return render(request, 'blog/post_detail.html', {
        'post': post,
        'related_posts': related_posts,
    })
```

---

───────────

📝 সারাংশ (Summary)

· ManyToManyField Many-to-Many সম্পর্ক তৈরি করে
· through Model Custom Junction Table
· symmetrical Self-Referential Relationship-এর জন্য
· related_name Reverse Relation-এর নাম
· related_query_name Filtering-এর জন্য নাম
· limit_choices_to Available Choices সীমাবদ্ধ করে
· Methods add(), remove(), clear(), set()

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
through Model ভুলে যাওয়া Extra Field দরকার হলে through ব্যবহার করুন
related_name ভুলে যাওয়া নামের সংঘর্ষ এড়াতে দিন
N+1 Query prefetch_related() ব্যবহার করুন
blank=True ভুলে যাওয়া Optional হলে দিন

---

💡 পেশাদার টিপস (Professional Tips)

১. through Model ব্যবহার করুন: Extra Fields দরকার হলে।

```python
tags = models.ManyToManyField(Tag, through='PostTag')
```

২. related_name ব্যবহার করুন: Reverse Relation-এর জন্য।

```python
tags = models.ManyToManyField(Tag, related_name='posts')
```

৩. prefetch_related() ব্যবহার করুন: ManyToMany Query Optimization-এর জন্য।

```python
posts = Post.objects.prefetch_related('tags').all()
```

---

🏋️ ব্যায়াম (Exercises)

১. Tag এবং Post Model তৈরি করুন (ManyToManyField)।

২. related_name ব্যবহার করুন।

৩. through Model ব্যবহার করে Extra Field যোগ করুন।

৪. Reverse Relation ব্যবহার করে Tag থেকে Post দেখান।

৫. prefetch_related() ব্যবহার করে Query Optimize করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog with ManyToManyField

```python
# models.py
from django.db import models

class Tag(models.Model):
    name = models.CharField(max_length=50)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    tags = models.ManyToManyField(Tag, related_name='posts', blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

# views.py
def tag_detail(request, tag_id):
    tag = get_object_or_404(Tag, id=tag_id)
    posts = tag.posts.all().order_by('-created_at')
    return render(request, 'tag.html', {'tag': tag, 'posts': posts})

# admin.py
admin.site.register(Tag)
admin.site.register(Post)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ ManyToManyField:

```python
# courses/models.py
from django.db import models
from django.contrib.auth.models import User

class Tag(models.Model):
    name = models.CharField(max_length=50)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Course(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    
    # ManyToMany relationships
    tags = models.ManyToManyField(
        Tag,
        related_name='courses',
        blank=True
    )
    
    prerequisites = models.ManyToManyField(
        'self',
        symmetrical=False,
        related_name='required_for',
        blank=True
    )
    
    teacher = models.ForeignKey(
        User,
        on_delete=models.CASCADE,
        related_name='taught_courses'
    )
    
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)

class Student(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    enrolled_courses = models.ManyToManyField(
        Course,
        through='Enrollment',
        related_name='students'
    )

class Enrollment(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
    is_completed = models.BooleanField(default=False)
    progress = models.IntegerField(default=0)
    
    class Meta:
        unique_together = [['student', 'course']]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: ManyToManyField কী?

উত্তর: ManyToManyField হলো Django-র একটি Relationship Field যা Many-to-Many সম্পর্ক তৈরি করে। উভয় Model-এর একাধিক সম্পর্ক থাকতে পারে।

---

প্রশ্ন ২: through Model কী?

উত্তর: through Model Junction Table-এর জন্য Custom Model। এটি Extra Fields যোগ করতে সাহায্য করে।

---

প্রশ্ন ৩: symmetrical কী?

উত্তর: symmetrical Self-Referential ManyToManyField-এ Symmetry নির্ধারণ করে। True হলে A→B হলে B→A হয়।

---

প্রশ্ন ৪: ManyToManyField-এর Methods কী কী?

উত্তর: add(), remove(), clear(), set()।

---

প্রশ্ন ৫: related_name কী?

উত্তর: related_name Reverse Relation-এর নাম নির্ধারণ করে। Child থেকে Parent-এ যাওয়ার নাম।

---

প্রশ্ন ৬: prefetch_related() কী করে?

উত্তর: prefetch_related() ManyToMany Query Optimization-এর জন্য Separate Query ব্যবহার করে, N+1 Query Problem সমাধান করে।

---

প্রশ্ন ৭: limit_choices_to কী?

উত্তর: limit_choices_to ManyToManyField-এ উপলব্ধ চয়েস সীমাবদ্ধ করে। Form/Admin-এ শুধু নির্দিষ্ট চয়েস দেখায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 76 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৭৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই