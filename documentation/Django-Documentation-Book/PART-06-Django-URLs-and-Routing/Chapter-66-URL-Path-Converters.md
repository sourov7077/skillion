অধ্যায় ৬৬: URL Path Converters

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে URL Patterns সম্পর্কে বিস্তারিত জানলাম। এখন URL Path Converters (ইউআরএল পাথ কনভার্টার) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Path Converters হলো Django-র URL Dispatcher-এর একটি শক্তিশালী ফিচার যা URL থেকে প্যারামিটার (Parameter) ক্যাপচার করে এবং সঠিক ডেটা টাইপে (Data Type) রূপান্তর করে। এই অধ্যায়ে আমরা প্রতিটি Built-in Converter, Custom Converter, এবং তাদের ব্যবহার অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Path Converter কী এবং কেন এটি দরকার
• str Converter
• int Converter
• slug Converter
• uuid Converter
• path Converter
• Custom Path Converter তৈরি করা
• Converter Registration
• Converter-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬৬.১ Path Converter কী?

৬৬.১.১ Path Converter-এর সংজ্ঞা

Path Converter (পাথ কনভার্টার) হলো Django-র একটি কম্পোনেন্ট যা URL থেকে প্যারামিটার (Parameter) ক্যাপচার করে এবং সেটিকে নির্দিষ্ট ডেটা টাইপে (Data Type) রূপান্তর করে। এটি path() ফাংশনের সাথে ব্যবহার করা হয়।

সহজ ভাষায়: Path Converter হলো URL থেকে ডেটা নেওয়ার একটি উপায়—যেমন: "এই অংশটি Integer হবে", "এই অংশটি Slug হবে" ইত্যাদি।

৬৬.১.2 Path Converter-এর সাদৃশ্য (Analogy)

Path Converter বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি ফর্ম পূরণ করছেন। ফর্মে কিছু ফিল্ড আছে—নাম (String), বয়স (Integer), ইমেইল (Email) ইত্যাদি। প্রতিটি ফিল্ড নির্দিষ্ট টাইপের ডেটা গ্রহণ করে।

Path Converter ঠিক তেমনই—এটি URL-এর অংশকে নির্দিষ্ট টাইপে রূপান্তর করে।

৬৬.১.3 Path Converter-এর কাজ

```
URL: /blog/123/
         ↓
Path Converter: <int:post_id>
         ↓
Conversion: "123" → 123 (int)
         ↓
View: post_detail(request, post_id=123)
```

৬৬.১.4 Path Converter-এর প্রকারভেদ

```
Path Converters
│
├── str
│   └── (যেকোনো স্ট্রিং)
│
├── int
│   └── (পূর্ণসংখ্যা)
│
├── slug
│   └── (Slug)
│
├── uuid
│   └── (UUID)
│
├── path
│   └── (যেকোনো পাথ)
│
└── Custom
    └── (নিজের তৈরি)
```

---

৬৬.2 str Converter

৬৬.২.১ str Converter-এর সংজ্ঞা

str Converter যেকোনো স্ট্রিং (String) ক্যাপচার করে। এটি ডিফল্ট Converter।

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    # String parameter
    path('hello/<str:name>/', views.hello, name='hello'),
    
    # Username (string)
    path('user/<str:username>/', views.user_profile, name='user_profile'),
    
    # Search query (string)
    path('search/<str:query>/', views.search, name='search'),
]

# views.py
def hello(request, name):
    return HttpResponse(f"Hello, {name}!")

def user_profile(request, username):
    user = get_object_or_404(User, username=username)
    return render(request, 'profile.html', {'user': user})

def search(request, query):
    results = Post.objects.filter(title__icontains=query)
    return render(request, 'search.html', {'results': results, 'query': query})
```

৬৬.২.2 str Converter-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Regex [^/]+
Matches স্ল্যাশ ছাড়া যেকোনো অক্ষর
Default ডিফল্ট Converter
Example hello-world, john_doe, 123

৬৬.২.3 str Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('hello//', views.hello, name='hello')
───────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━
অর্থ: String Converter
উদ্দেশ্য: String Type Parameter
Regex: [^/]+

───────────
Word 2: str
━━━━━━━━━━━━━
অর্থ: Converter Type
উদ্দেশ্য: Parameter String হবে

───────────
Word 3: name
━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: View-এ Parameter Name

───────────
Line: def hello(request, name):
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
View Function যা String Parameter নেয়।

───────────
Word 1: name
━━━━━━━━━━━━━━
অর্থ: Parameter
উদ্দেশ্য: URL থেকে আসা String

───────────
Example URLs:

· /hello/John/ → name="John"
· /hello/John-Doe/ → name="John-Doe"
· /hello/123/ → name="123"

---

৬৬.3 int Converter

৬৬.৩.১ int Converter-এর সংজ্ঞা

int Converter পূর্ণসংখ্যা (Integer) ক্যাপচার করে এবং Python int-এ রূপান্তর করে।

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    # Integer parameter
    path('post/<int:post_id>/', views.post_detail, name='post_detail'),
    
    # Multiple integers
    path('archive/<int:year>/<int:month>/', views.archive, name='archive'),
    
    # Page number
    path('blog/<int:page>/', views.blog, name='blog'),
]

# views.py
def post_detail(request, post_id):
    post = get_object_or_404(Post, id=post_id)
    return render(request, 'post_detail.html', {'post': post})

def archive(request, year, month):
    posts = Post.objects.filter(created_at__year=year, created_at__month=month)
    return render(request, 'archive.html', {'posts': posts, 'year': year, 'month': month})

def blog(request, page):
    posts = Post.objects.all()[(page-1)*10:page*10]
    return render(request, 'blog.html', {'posts': posts, 'page': page})
```

৬৬.৩.2 int Converter-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Regex [0-9]+
Matches শুধু সংখ্যা (0-9)
Conversion String → int
Example 123, 456, 0

৬৬.৩.3 int Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('post//', views.post_detail, name='post_detail')
────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Integer Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━
অর্থ: Integer Converter
উদ্দেশ্য: Integer Type Parameter
Regex: [0-9]+

───────────
Word 2: int
━━━━━━━━━━━━━
অর্থ: Converter Type
উদ্দেশ্য: Parameter Integer হবে

───────────
Word 3: post_id
━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: View-এ Parameter Name

───────────
Line: def post_detail(request, post_id):
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
View Function যা Integer Parameter নেয়।

───────────
Word 1: post_id
━━━━━━━━━━━━━━━━
অর্থ: Parameter
উদ্দেশ্য: URL থেকে আসা Integer

───────────
Conversion Process:

1. URL: /post/123/
2. Converter: int → "123" → 123
3. View: post_detail(request, post_id=123)

───────────
Example URLs:

· /post/123/ → post_id=123
· /post/456/ → post_id=456
· /post/0/ → post_id=0
· /post/abc/ → ❌ Does not match

---

৬৬.4 slug Converter

৬৬.৪.১ slug Converter-এর সংজ্ঞা

slug Converter Slug ক্যাপচার করে। Slug হলো URL-বান্ধব (URL-friendly) স্ট্রিং।

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    # Slug parameter
    path('post/<slug:slug>/', views.post_detail, name='post_detail'),
    
    # Category with slug
    path('category/<slug:category_slug>/', views.category, name='category'),
    
    # Tag with slug
    path('tag/<slug:tag_slug>/', views.tag, name='tag'),
]

# views.py
def post_detail(request, slug):
    post = get_object_or_404(Post, slug=slug)
    return render(request, 'post_detail.html', {'post': post})

def category(request, category_slug):
    category = get_object_or_404(Category, slug=category_slug)
    posts = Post.objects.filter(category=category)
    return render(request, 'category.html', {'category': category, 'posts': posts})

def tag(request, tag_slug):
    tag = get_object_or_404(Tag, slug=tag_slug)
    posts = Post.objects.filter(tags=tag)
    return render(request, 'tag.html', {'tag': tag, 'posts': posts})
```

৬৬.৪.2 slug Converter-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Regex [-a-zA-Z0-9_]+
Matches অক্ষর, সংখ্যা, হাইফেন, আন্ডারস্কোর
Example hello-world, python_tutorial, django-4-2

৬৬.৪.3 slug Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('post//', views.post_detail, name='post_detail')
──────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━
অর্থ: Slug Converter
উদ্দেশ্য: Slug Type Parameter
Regex: [-a-zA-Z0-9_]+

───────────
Word 2: slug
━━━━━━━━━━━━━
অর্থ: Converter Type
উদ্দেশ্য: Parameter Slug হবে

───────────
Word 3: slug
━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: View-এ Parameter Name

───────────
Line: def post_detail(request, slug):
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
View Function যা Slug Parameter নেয়।

───────────
Word 1: slug
━━━━━━━━━━━━━
অর্থ: Parameter
উদ্দেশ্য: URL থেকে আসা Slug

───────────
Example URLs:

· /post/hello-world/ → slug="hello-world"
· /post/python-tutorial/ → slug="python-tutorial"
· /post/django-4-2/ → slug="django-4-2"
· /post/Hello World/ → ❌ Does not match (space not allowed)

---

৬৬.5 uuid Converter

৬৬.৫.১ uuid Converter-এর সংজ্ঞা

uuid Converter UUID (Universally Unique Identifier) ক্যাপচার করে।

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    # UUID parameter
    path('order/<uuid:order_id>/', views.order_detail, name='order_detail'),
    
    # User with UUID
    path('user/<uuid:user_id>/', views.user_detail, name='user_detail'),
]

# views.py
def order_detail(request, order_id):
    order = get_object_or_404(Order, id=order_id)
    return render(request, 'order_detail.html', {'order': order})

def user_detail(request, user_id):
    user = get_object_or_404(User, id=user_id)
    return render(request, 'user_detail.html', {'user': user})
```

৬৬.৫.2 uuid Converter-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Regex [0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}
Format xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
Example 123e4567-e89b-12d3-a456-426614174000

৬৬.৫.3 uuid Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('order//', views.order_detail, name='order_detail')
────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
UUID Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━━━
অর্থ: UUID Converter
উদ্দেশ্য: UUID Type Parameter

───────────
Word 2: uuid
━━━━━━━━━━━━━
অর্থ: Converter Type
উদ্দেশ্য: Parameter UUID হবে

───────────
Word 3: order_id
━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: View-এ Parameter Name

───────────
Example URL:
/order/123e4567-e89b-12d3-a456-426614174000/ → order_id=UUID

---

৬৬.6 path Converter

৬৬.৬.১ path Converter-এর সংজ্ঞা

path Converter যেকোনো পাথ (Path) ক্যাপচার করে, স্ল্যাশ সহ।

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    # Path parameter
    path('files/<path:file_path>/', views.file_view, name='file_view'),
    
    # Document path
    path('docs/<path:doc_path>/', views.document_view, name='document_view'),
]

# views.py
def file_view(request, file_path):
    # file_path can be: 'folder/subfolder/file.txt'
    file = get_file(file_path)
    return render(request, 'file.html', {'file': file})

def document_view(request, doc_path):
    # doc_path can be: 'docs/guide/chapter1.html'
    document = get_document(doc_path)
    return render(request, 'document.html', {'document': document})
```

৬৬.৬.2 path Converter-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Regex .+
Matches স্ল্যাশ সহ যেকোনো অক্ষর
Example folder/subfolder/file.txt

৬৬.৬.3 path Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: path('files//', views.file_view, name='file_view')
────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Path Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Path Converter
উদ্দেশ্য: Path Type Parameter
Regex: .+

───────────
Word 2: path
━━━━━━━━━━━━━
অর্থ: Converter Type
উদ্দেশ্য: Parameter Path হবে

───────────
Word 3: file_path
━━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: View-এ Parameter Name

───────────
Example URLs:

· /files/file.txt/ → file_path="file.txt"
· /files/folder/file.txt/ → file_path="folder/file.txt"
· /files/folder/subfolder/file.txt/ → file_path="folder/subfolder/file.txt"

---

৬৬.7 Custom Path Converter তৈরি করা

৬৬.৭.১ Custom Converter Structure

```python
# converters.py
class CustomConverter:
    """
    Custom Path Converter structure.
    """
    # Regex pattern
    regex = '[a-z]+'
    
    def to_python(self, value):
        """
        Convert string to Python value.
        """
        return value
    
    def to_url(self, value):
        """
        Convert Python value to string for URL.
        """
        return str(value)
```

৬৬.৭.২ Custom Converter উদাহরণ

```python
# converters.py
class FourDigitYearConverter:
    """
    Converter for 4-digit year.
    """
    regex = '[0-9]{4}'
    
    def to_python(self, value):
        """
        Convert string to int.
        """
        return int(value)
    
    def to_url(self, value):
        """
        Convert int to 4-digit string.
        """
        return f"{value:04d}"

class UsernameConverter:
    """
    Converter for username (3-20 chars, alphanumeric + underscore).
    """
    regex = '[a-zA-Z0-9_]{3,20}'
    
    def to_python(self, value):
        """
        Convert string to lowercase.
        """
        return value.lower()
    
    def to_url(self, value):
        """
        Convert string to lowercase.
        """
        return value.lower()

class SlugConverter:
    """
    Converter for custom slug.
    """
    regex = '[-\w]+'
    
    def to_python(self, value):
        return value
    
    def to_url(self, value):
        return value

class EmailConverter:
    """
    Converter for email address.
    """
    regex = '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'
    
    def to_python(self, value):
        return value.lower()
    
    def to_url(self, value):
        return value.lower()

class HexColorConverter:
    """
    Converter for hex color codes.
    """
    regex = '[0-9a-fA-F]{6}'
    
    def to_python(self, value):
        return f"#{value}"
    
    def to_url(self, value):
        return value.lstrip('#')
```

৬৬.৭.৩ Converter Registration

```python
# urls.py
from django.urls import path, register_converter
from . import converters

# Register converters
register_converter(converters.FourDigitYearConverter, 'yyyy')
register_converter(converters.UsernameConverter, 'username')
register_converter(converters.SlugConverter, 'custom_slug')
register_converter(converters.EmailConverter, 'email')
register_converter(converters.HexColorConverter, 'hexcolor')

urlpatterns = [
    # Using custom converters
    path('archive/<yyyy:year>/', views.archive, name='archive'),
    path('user/<username:username>/', views.user_profile, name='user_profile'),
    path('post/<custom_slug:slug>/', views.post_detail, name='post_detail'),
    path('user/<email:email>/', views.user_by_email, name='user_by_email'),
    path('color/<hexcolor:color>/', views.color_view, name='color_view'),
]
```

৬৬.৭.4 Custom Converter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: class FourDigitYearConverter:
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Converter তৈরি করার জন্য।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Custom Converter Class

───────────
Word 2: FourDigitYearConverter
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Converter Name
উদ্দেশ্য: Converter শনাক্ত করার জন্য

───────────
Line: regex = '[0-9]{4}'
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Pattern-এর Regex নির্ধারণ করার জন্য।

───────────
Word 1: regex
━━━━━━━━━━━━━━━
অর্থ: Regular Expression
উদ্দেশ্য: URL Pattern ম্যাচ করার জন্য

───────────
Line: def to_python(self, value):
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String থেকে Python Value-এ রূপান্তর করার জন্য।

───────────
Word 1: to_python
━━━━━━━━━━━━━━━━━
অর্থ: To Python
উদ্দেশ্য: String → Python Value

───────────
Line: return int(value)
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String থেকে Integer-এ রূপান্তর করার জন্য।

───────────
Line: def to_url(self, value):
──────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Python Value থেকে URL String-এ রূপান্তর করার জন্য।

───────────
Word 1: to_url
━━━━━━━━━━━━━━━
অর্থ: To URL
উদ্দেশ্য: Python Value → URL String

───────────
Line: return f"{value:04d}"
──────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Integer থেকে 4-digit String-এ রূপান্তর করার জন্য।

───────────
Line: register_converter(converters.FourDigitYearConverter, 'yyyy')
───────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Converter Register করার জন্য।

───────────
Word 1: register_converter
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Register Converter
উদ্দেশ্য: Custom Converter Register করার জন্য

───────────
Word 2: 'yyyy'
━━━━━━━━━━━━━━━
অর্থ: Converter Name
উদ্দেশ্য: Converter-এর নাম

───────────
Line: path('archive//', views.archive, name='archive')
─────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Converter ব্যবহার করার জন্য।

───────────
Word 1: 
━━━━━━━━━━━━━━━━━━━
অর্থ: Custom Converter
উদ্দেশ্য: Custom Converter প্রয়োগ করার জন্য

---

৬৬.8 Path Converter-এর ব্যবহারিক উদাহরণ

৬৬.৮.১ Complete Custom Converters

```python
# converters.py
class SlugConverter:
    """
    Custom slug converter.
    """
    regex = '[-\w]+'
    
    def to_python(self, value):
        return value
    
    def to_url(self, value):
        return value

class YearConverter:
    """
    Year converter (4 digits).
    """
    regex = '[0-9]{4}'
    
    def to_python(self, value):
        return int(value)
    
    def to_url(self, value):
        return f"{value:04d}"

class MonthConverter:
    """
    Month converter (01-12).
    """
    regex = '0[1-9]|1[0-2]'
    
    def to_python(self, value):
        return int(value)
    
    def to_url(self, value):
        return f"{value:02d}"

class DayConverter:
    """
    Day converter (01-31).
    """
    regex = '0[1-9]|[12][0-9]|3[01]'
    
    def to_python(self, value):
        return int(value)
    
    def to_url(self, value):
        return f"{value:02d}"

class UUIDConverter:
    """
    UUID converter.
    """
    regex = '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}'
    
    def to_python(self, value):
        import uuid
        return uuid.UUID(value)
    
    def to_url(self, value):
        return str(value)

# urls.py
from django.urls import path, register_converter
from . import converters

register_converter(converters.SlugConverter, 'slug')
register_converter(converters.YearConverter, 'year')
register_converter(converters.MonthConverter, 'month')
register_converter(converters.DayConverter, 'day')
register_converter(converters.UUIDConverter, 'uuid')

urlpatterns = [
    # Blog
    path('blog/<slug:slug>/', views.post_detail, name='post_detail'),
    path('category/<slug:slug>/', views.category, name='category'),
    
    # Archive
    path('archive/<year:year>/', views.year_archive, name='year_archive'),
    path('archive/<year:year>/<month:month>/', views.month_archive, name='month_archive'),
    path('archive/<year:year>/<month:month>/<day:day>/', views.day_archive, name='day_archive'),
    
    # Order
    path('order/<uuid:uuid>/', views.order_detail, name='order_detail'),
]
```

---

───────────

📝 সারাংশ (Summary)

· Path Converter URL থেকে Parameter ক্যাপচার ও রূপান্তর করে
· str Converter যেকোনো স্ট্রিং ক্যাপচার করে
· int Converter পূর্ণসংখ্যা ক্যাপচার করে
· slug Converter Slug ক্যাপচার করে
· uuid Converter UUID ক্যাপচার করে
· path Converter যেকোনো পাথ ক্যাপচার করে
· Custom Converter নিজের Converter তৈরি করা যায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Converter ভুল ব্যবহার সঠিক Converter ব্যবহার করুন
Regex ভুল Regex Test করুন
Registration ভুলে যাওয়া register_converter() ব্যবহার করুন
to_python/to_url ভুল সঠিক Implementation দিন

---

💡 পেশাদার টিপস (Professional Tips)

১. সঠিক Converter ব্যবহার করুন: Data Type অনুযায়ী Converter ব্যবহার করুন।

```python
path('post/<int:id>/', views.detail)  # Integer
path('user/<str:username>/', views.profile)  # String
path('category/<slug:slug>/', views.category)  # Slug
```

২. Custom Converter তৈরি করুন: প্রয়োজন হলে নিজের Converter তৈরি করুন।

```python
class YearConverter:
    regex = '[0-9]{4}'
    def to_python(self, value): return int(value)
    def to_url(self, value): return f"{value:04d}"
```

৩. Converter Registration: Custom Converter Register করতে ভুলবেন না।

```python
register_converter(YearConverter, 'year')
```

---

🏋️ ব্যায়াম (Exercises)

১. str Converter ব্যবহার করে Username Parameter তৈরি করুন।

২. int Converter ব্যবহার করে Post ID Parameter তৈরি করুন।

৩. slug Converter ব্যবহার করে Category Slug Parameter তৈরি করুন।

৪. Custom Year Converter তৈরি করুন।

५. Custom Email Converter তৈরি করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Converter Library

```python
# converters.py
class SlugConverter:
    regex = '[-\w]+'
    def to_python(self, value): return value
    def to_url(self, value): return value

class YearConverter:
    regex = '[0-9]{4}'
    def to_python(self, value): return int(value)
    def to_url(self, value): return f"{value:04d}"

class MonthConverter:
    regex = '0[1-9]|1[0-2]'
    def to_python(self, value): return int(value)
    def to_url(self, value): return f"{value:02d}"

class DayConverter:
    regex = '0[1-9]|[12][0-9]|3[01]'
    def to_python(self, value): return int(value)
    def to_url(self, value): return f"{value:02d}"

class HexColorConverter:
    regex = '[0-9a-fA-F]{6}'
    def to_python(self, value): return f"#{value}"
    def to_url(self, value): return value.lstrip('#')

class EmailConverter:
    regex = '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}'
    def to_python(self, value): return value.lower()
    def to_url(self, value): return value.lower()

# urls.py
from django.urls import path, register_converter
from . import converters

register_converter(converters.SlugConverter, 'slug')
register_converter(converters.YearConverter, 'year')
register_converter(converters.MonthConverter, 'month')
register_converter(converters.DayConverter, 'day')
register_converter(converters.HexColorConverter, 'hexcolor')
register_converter(converters.EmailConverter, 'email')

urlpatterns = [
    path('post/<slug:slug>/', views.post, name='post'),
    path('archive/<year:year>/<month:month>/<day:day>/', views.archive, name='archive'),
    path('color/<hexcolor:color>/', views.color, name='color'),
    path('user/<email:email>/', views.user, name='user'),
]
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Path Converters:

```python
# converters.py
class SlugConverter:
    regex = '[-\w]+'
    def to_python(self, value): return value
    def to_url(self, value): return value

class YearConverter:
    regex = '[0-9]{4}'
    def to_python(self, value): return int(value)
    def to_url(self, value): return f"{value:04d}"

class MonthConverter:
    regex = '0[1-9]|1[0-2]'
    def to_python(self, value): return int(value)
    def to_url(self, value): return f"{value:02d}"

# urls.py
from django.urls import path, register_converter
from . import converters

register_converter(converters.SlugConverter, 'slug')
register_converter(converters.YearConverter, 'year')
register_converter(converters.MonthConverter, 'month')

urlpatterns = [
    # Courses
    path('courses/', views.CourseListView.as_view(), name='list'),
    path('courses/<slug:slug>/', views.CourseDetailView.as_view(), name='detail'),
    path('courses/<slug:slug>/enroll/', views.enroll_course, name='enroll'),
    
    # Archive
    path('archive/<year:year>/', views.YearArchiveView.as_view(), name='year_archive'),
    path('archive/<year:year>/<month:month>/', views.MonthArchiveView.as_view(), name='month_archive'),
    
    # Category
    path('category/<slug:slug>/', views.CategoryView.as_view(), name='category'),
]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Path Converter কী?

উত্তর: Path Converter হলো URL থেকে Parameter ক্যাপচার ও রূপান্তর করার একটি উপায়। এটি URL-এর অংশকে নির্দিষ্ট ডেটা টাইপে রূপান্তর করে।

---

প্রশ্ন ২: Built-in Converters কী কী?

উত্তর: str, int, slug, uuid, path।

---

প্রশ্ন ৩: Custom Converter কীভাবে তৈরি করবেন?

উত্তর: regex, to_python(), to_url() মেথড সহ একটি Class তৈরি করে register_converter() দিয়ে Register করতে হয়।

---

প্রশ্ন ৪: int Converter কী করে?

উত্তর: int Converter URL থেকে Integer ক্যাপচার করে Python int-এ রূপান্তর করে। Regex: [0-9]+।

---

প্রশ্ন ৫: slug Converter কী করে?

উত্তর: slug Converter Slug ক্যাপচার করে। Regex: [-a-zA-Z0-9_]+।

---

প্রশ্ন ৬: path Converter কী করে?

উত্তর: path Converter যেকোনো পাথ ক্যাপচার করে (স্ল্যাশ সহ)। Regex: .+।

---

প্রশ্ন ৭: Custom Converter-এ to_python() এবং to_url() কেন দরকার?

উত্তর: to_python() String-কে Python Value-এ রূপান্তর করে, to_url() Python Value-কে URL String-এ রূপান্তর করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 66 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই