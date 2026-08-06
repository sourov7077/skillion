অধ্যায় ৫৫: Template Variables

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Django Template Language (DTL) সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Template Variables (টেমপ্লেট ভেরিয়েবল) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Template Variables হলো DTL-এর সবচেয়ে মৌলিক এবং গুরুত্বপূর্ণ উপাদান। এগুলি View থেকে Template-এ ডেটা পাঠানোর মাধ্যম। এই অধ্যায়ে আমরা Template Variables-এর প্রতিটি দিক, প্রতিটি সিনট্যাক্স, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Template Variable কী এবং কেন এটি দরকার
• Variable Syntax
• Variable Lookup Order
• Dictionary Access
• List Access
• Attribute Access
• Method Call
• Filter with Variables
• Default Values
• Variable Scope
• Context Processors
• Variable-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫৫.১ Template Variable কী?

৫৫.১.১ Template Variable-এর সংজ্ঞা

Template Variable (টেমপ্লেট ভেরিয়েবল) হলো Django Template-এ ডেটা প্রদর্শন (Data Display) করার উপায়। এটি View থেকে Template-এ পাঠানো Context Dictionary-এর Key-গুলোকে নির্দেশ করে।

সহজ ভাষায়: Template Variable হলো প্লেসহোল্ডার (Placeholder) যা ডেটা দিয়ে পূর্ণ হয়। এটি HTML-এ ডাইনামিক কন্টেন্ট যোগ করে।

৫৫.১.2 Template Variable-এর সাদৃশ্য (Analogy)

Template Variable বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি ফর্ম (Form) পূরণ করছেন। ফর্মে কিছু ফাঁকা জায়গা আছে—নাম, ঠিকানা, ফোন নম্বর। আপনি ডেটা দিয়ে ফর্মটি পূর্ণ করেন।

Template Variable ঠিক তেমনই—এটি HTML-এর ফাঁকা জায়গা যা ডেটা দিয়ে পূর্ণ হয়।

৫৫.১.3 Template Variable-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Dynamic ডেটা অনুযায়ী পরিবর্তন হয়
Flexible Dictionary, List, Object সব ধরনের ডেটা সাপোর্ট করে
Safe Auto-escaping (XSS Protection)
Simple শিখতে এবং ব্যবহার করতে সহজ

৫৫.১.4 Template Variable Flow

```
View → Context → Template → Variable → HTML
```

1. View Context Dictionary তৈরি করে
2. Template Variable Context-এর Key নির্দেশ করে
3. Template Engine Value বসায়
4. HTML তৈরি হয়

---

৫৫.2 Variable Syntax

৫৫.২.১ Basic Syntax

```html
<!-- Basic Variable -->
{{ variable }}

<!-- With Filter -->
{{ variable|filter }}

<!-- With Multiple Filters -->
{{ variable|filter1|filter2 }}

<!-- With Arguments -->
{{ variable|filter:"argument" }}
```

৫৫.২.2 Variable-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {{ variable }}
────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context থেকে variable-এর মান দেখানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
Context-এর variable কী-এর মান HTML-এ বসায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
ডেটা দেখানো যেত না।

🧠 Internal Django Behaviour:

1. Template Engine variable খোঁজে
2. Context Dictionary-তে খোঁজে
3. পাওয়া গেলে মান বসায়
4. না পেলে খালি স্ট্রিং (বা string_if_invalid) বসায়

───────────
Word 1: {{
━━━━━━━━━━━━━━━
অর্থ: Variable শুরু
উদ্দেশ্য: Variable শুরু করার জন্য
Grammar: {{ variable }}

───────────
Word 2: variable
━━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: কোন Variable দেখাতে হবে তা নির্ধারণ করে
Type: স্ট্রিং (String)

───────────
Word 3: }}
━━━━━━━━━━━━━━━
অর্থ: Variable শেষ
উদ্দেশ্য: Variable শেষ করার জন্য

───────────
Line: {{ variable|filter }}
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Applied Variable দেখানোর জন্য।

───────────
Word 1: |
━━━━━━━━━━━━━━━
অর্থ: Filter Operator
উদ্দেশ্য: Filter প্রয়োগ করার জন্য

───────────
Word 2: filter
━━━━━━━━━━━━━━━
অর্থ: Filter Name
উদ্দেশ্য: কোন Filter প্রয়োগ করতে হবে তা নির্ধারণ করে

---

৫৫.3 Variable Lookup Order

৫৫.৩.১ Lookup Order

Django Variable Lookup-এর জন্য একটি নির্দিষ্ট অর্ডার (Order) অনুসরণ করে:

```
1. Dictionary lookup (dict['key'])
2. Attribute lookup (obj.attribute)
3. List-index lookup (list[index])
4. Method call (obj.method())
5. Fallback to empty string
```

৫৫.৩.2 Lookup Order উদাহরণ

```python
# Context
context = {
    'user': {
        'name': 'John',
        'email': 'john@example.com'
    },
    'items': ['apple', 'banana', 'cherry'],
    'post': Post.objects.get(id=1),
}

# Template
{{ user.name }}        # 1. Dictionary lookup → 'John'
{{ user.email }}       # 1. Dictionary lookup → 'john@example.com'
{{ items.0 }}          # 3. List-index lookup → 'apple'
{{ post.title }}       # 2. Attribute lookup → post.title
{{ post.get_absolute_url }} # 4. Method call → post.get_absolute_url()
{{ unknown }}          # 5. Fallback → '' (empty string)
```

৫৫.৩.3 Lookup Order-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {{ user.name }}
─────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
user Dictionary থেকে name Key-এর মান দেখানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):

1. user খোঁজে (Dictionary)
2. name Key খোঁজে
3. মান বসায়

🧠 Internal Django Behaviour:

1. Template Engine user Variable খোঁজে
2. user Dictionary পায়
3. name Key-এর মান খোঁজে
4. 'John' পায় এবং বসায়

───────────
Word 1: user.name
━━━━━━━━━━━━━━━━━
অর্থ: Dictionary Key
উদ্দেশ্য: Dictionary থেকে Value নেওয়ার জন্য
Lookup: user['name']

───────────
Line: {{ items.0 }}
───────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
List-এর প্রথম আইটেম দেখানোর জন্য।

───────────
Word 1: items.0
━━━━━━━━━━━━━━━━
অর্থ: List Index
উদ্দেশ্য: List থেকে Index দিয়ে Value নেওয়ার জন্য
Lookup: items[0]

───────────
Line: {{ post.title }}
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object-এর Attribute দেখানোর জন্য।

───────────
Word 1: post.title
━━━━━━━━━━━━━━━━━
অর্থ: Object Attribute
উদ্দেশ্য: Object-এর Attribute নেওয়ার জন্য
Lookup: post.title

───────────
Line: {{ post.get_absolute_url }}
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Object-এর Method Call দেখানোর জন্য。

───────────
Word 1: post.get_absolute_url
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Method Call
উদ্দেশ্য: Object-এর Method কল করার জন্য
Lookup: post.get_absolute_url()

---

৫৫.4 Dictionary Access

৫৫.৪.১ Dictionary Variable

```python
# View
context = {
    'user': {
        'name': 'John Doe',
        'email': 'john@example.com',
        'age': 25,
        'address': {
            'city': 'Dhaka',
            'country': 'Bangladesh'
        }
    }
}
```

```html
<!-- Template -->
<p>Name: {{ user.name }}</p>
<p>Email: {{ user.email }}</p>
<p>Age: {{ user.age }}</p>
<p>City: {{ user.address.city }}</p>
<p>Country: {{ user.address.country }}</p>
```

৫৫.৪.2 Nested Dictionary

```python
# View
context = {
    'config': {
        'site': {
            'name': 'MySite',
            'description': 'Welcome to MySite',
            'settings': {
                'debug': True,
                'timezone': 'UTC'
            }
        }
    }
}
```

```html
<!-- Template -->
<p>Site: {{ config.site.name }}</p>
<p>Description: {{ config.site.description }}</p>
<p>Debug: {{ config.site.settings.debug }}</p>
<p>Timezone: {{ config.site.settings.timezone }}</p>
```

৫৫.৪.3 Dictionary with Default

```html
<!-- Using default filter -->
<p>{{ user.phone|default:"No phone" }}</p>
<p>{{ user.address.city|default:"No city" }}</p>

<!-- Using default_if_none -->
<p>{{ user.middle_name|default_if_none:"No middle name" }}</p>
```

---

৫৫.5 List Access

৫৫.৫.১ List Variable

```python
# View
context = {
    'fruits': ['apple', 'banana', 'cherry', 'date', 'elderberry'],
    'numbers': [10, 20, 30, 40, 50]
}
```

```html
<!-- Template -->
<p>First fruit: {{ fruits.0 }}</p>
<p>Second fruit: {{ fruits.1 }}</p>
<p>Last fruit: {{ fruits.4 }}</p>
<p>First number: {{ numbers.0 }}</p>
<p>Last number: {{ numbers.4 }}</p>

<!-- With length -->
<p>Total fruits: {{ fruits|length }}</p>
<p>Total numbers: {{ numbers|length }}</p>
```

৫৫.৫.2 List of Dictionaries

```python
# View
context = {
    'students': [
        {'name': 'John', 'age': 25, 'grade': 'A'},
        {'name': 'Alice', 'age': 22, 'grade': 'B'},
        {'name': 'Bob', 'age': 20, 'grade': 'C'}
    ]
}
```

```html
<!-- Template -->
{% for student in students %}
    <p>{{ student.name }} ({{ student.age }}) - Grade: {{ student.grade }}</p>
{% endfor %}
```

৫৫.৫.3 List of Objects

```python
# View
context = {
    'posts': Post.objects.filter(is_published=True)
}
```

```html
<!-- Template -->
{% for post in posts %}
    <h2>{{ post.title }}</h2>
    <p>{{ post.content|truncatewords:30 }}</p>
    <p>Author: {{ post.author.username }}</p>
    <p>Date: {{ post.created_at|date:"F d, Y" }}</p>
{% endfor %}
```

৫৫.৫.4 List Slicing

```html
<!-- First 3 items -->
{% for item in items|slice:":3" %}
    <p>{{ item }}</p>
{% endfor %}

<!-- Items 2 to 5 -->
{% for item in items|slice:"1:5" %}
    <p>{{ item }}</p>
{% endfor %}

<!-- Last 3 items -->
{% for item in items|slice:"-3:" %}
    <p>{{ item }}</p>
{% endfor %}
```

---

৫৫.6 Attribute Access

৫৫.৬.১ Object Attribute

```python
# Models
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    category = models.ForeignKey(Category, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
```

```html
<!-- Template -->
<h2>{{ post.title }}</h2>
<p>{{ post.content|linebreaks }}</p>
<p>Author: {{ post.author.username }}</p>
<p>Category: {{ post.category.name }}</p>
<p>Date: {{ post.created_at|date:"F d, Y" }}</p>
```

৫৫.৬.2 Related Objects

```html
<!-- One-to-Many -->
<h2>{{ post.title }}</h2>
<ul>
    {% for comment in post.comment_set.all %}
        <li>{{ comment.author }}: {{ comment.text }}</li>
    {% endfor %}
</ul>

<!-- Many-to-Many -->
<p>Tags:
    {% for tag in post.tags.all %}
        <span>{{ tag.name }}</span>
    {% endfor %}
</p>

<!-- Foreign Key -->
<p>Category: {{ post.category.name }}</p>
```

৫৫.৬.3 Attribute with Method

```html
<!-- Model Methods -->
<p>{{ post.get_absolute_url }}</p>
<p>{{ post.get_excerpt }}</p>
<p>{{ user.get_full_name }}</p>
<p>{{ user.email }}</p>

<!-- Custom Methods -->
<p>{{ post.get_comment_count }}</p>
<p>{{ post.get_rating }}</p>
```

---

৫৫.7 Method Call

৫৫.৭.১ Method Without Arguments

```python
# Model
class Post(models.Model):
    # ...
    def get_absolute_url(self):
        return reverse('post_detail', kwargs={'slug': self.slug})
    
    def get_excerpt(self, length=100):
        return self.content[:length] + '...'
    
    def get_comment_count(self):
        return self.comments.count()
```

```html
<!-- Template -->
<a href="{{ post.get_absolute_url }}">Read More</a>
<p>{{ post.get_excerpt }}</p>
<p>Comments: {{ post.get_comment_count }}</p>
```

৫৫.৭.2 Method with Arguments (Limited)

Note: Template-এ Method-এ Argument পাঠানো যায় না। Filter ব্যবহার করতে হয়।

```html
<!-- ❌ Cannot pass arguments -->
<!-- {{ post.get_excerpt:50 }} -->

<!-- ✅ Use filter for arguments -->
{{ post.content|truncatewords:50 }}
{{ post.content|truncatechars:100 }}
```

৫৫.৭.3 Safe Methods

```html
<!-- Methods that return HTML -->
<p>{{ post.content|safe }}</p>
<p>{{ post.rendered_content }}</p>

<!-- Methods that return URLs -->
<a href="{{ post.get_absolute_url }}">Read More</a>
<a href="{{ user.get_profile_url }}">Profile</a>

<!-- Methods that return boolean -->
{% if user.is_authenticated %}
    <p>Welcome, {{ user.username }}!</p>
{% endif %}

{% if post.is_published %}
    <p>Published</p>
{% endif %}
```

---

৫৫.8 Filter with Variables

৫৫.৮.১ Filters on Variables

```html
<!-- String Filters -->
{{ text|upper }}          <!-- HELLO WORLD -->
{{ text|lower }}          <!-- hello world -->
{{ text|title }}          <!-- Hello World -->
{{ text|capfirst }}       <!-- Hello world -->

<!-- Number Filters -->
{{ number|floatformat }}  <!-- 3.14 -->
{{ number|floatformat:2 }} <!-- 3.14 -->
{{ number|add:5 }}        <!-- 8 -->

<!-- Date Filters -->
{{ date|date:"Y-m-d" }}   <!-- 2024-01-01 -->
{{ date|timesince }}      <!-- 3 days ago -->

<!-- List Filters -->
{{ list|join:", " }}      <!-- item1, item2, item3 -->
{{ list|length }}         <!-- 3 -->

<!-- Default Filters -->
{{ value|default:"Default" }}
{{ value|default_if_none:"Default" }}
```

৫৫.৮.2 Chaining Filters

```html
<!-- Multiple Filters -->
{{ text|striptags|truncatewords:20|title }}

<!-- Example -->
{{ post.content|striptags|truncatewords:30|linebreaks }}

{{ user.name|default:"Guest"|title }}

{{ date|date:"F d, Y"|upper }}
```

৫৫.৮.3 Filter Arguments

```html
<!-- String Arguments -->
{{ text|truncatewords:20 }}
{{ text|truncatechars:50 }}
{{ text|slice:"0:10" }}

<!-- Number Arguments -->
{{ number|add:5 }}
{{ number|floatformat:2 }}

<!-- Date Arguments -->
{{ date|date:"Y-m-d" }}
{{ date|time:"H:i:s" }}

<!-- List Arguments -->
{{ list|join:", " }}
{{ list|slice:":3" }}
```

---

৫৫.9 Default Values

৫৫.৯.১ default Filter

```html
<!-- default filter -->
<p>{{ user.phone|default:"No phone" }}</p>
<p>{{ user.address|default:"No address" }}</p>
<p>{{ user.bio|default:"No bio" }}</p>

<!-- With empty string -->
<p>{{ user.middle_name|default:"" }}</p>
```

৫৫.৯.২ default_if_none Filter

```html
<!-- default_if_none (only for None) -->
<p>{{ user.middle_name|default_if_none:"No middle name" }}</p>
<p>{{ user.phone|default_if_none:"No phone" }}</p>

<!-- Difference -->
<!-- Empty string → default: "Default", default_if_none: "" -->
<!-- None → default: "Default", default_if_none: "Default" -->
```

৫৫.৯.৩ Conditional Default

```html
<!-- Using if tag -->
{% if user.name %}
    <p>{{ user.name }}</p>
{% else %}
    <p>Guest</p>
{% endif %}

<!-- Using firstof -->
<p>{% firstof user.name user.email "Guest" %}</p>

<!-- Using with -->
{% with user.name|default:"Guest" as display_name %}
    <p>{{ display_name }}</p>
{% endwith %}
```

---

৫৫.10 Variable Scope

৫৫.১০.১ Global Variables

```html
<!-- Available in all templates -->
{{ request.user }}
{{ user }}
{{ perms }}
{{ messages }}

<!-- From context processors -->
{{ debug }}
{{ request }}
{{ user }}
{{ perms }}
{{ messages }}
```

৫৫.১০.২ Local Variables

```html
<!-- for loop variables -->
{% for item in items %}
    <p>{{ forloop.counter }}: {{ item }}</p>
{% endfor %}

<!-- with tag variables -->
{% with total=items|length %}
    <p>Total: {{ total }}</p>
{% endwith %}

<!-- cycle variables -->
{% for item in items %}
    <p class="{% cycle 'odd' 'even' as row_class %}">{{ row_class }}</p>
{% endfor %}
```

৫৫.১০.৩ Block Variables

```html
<!-- Base Template -->
{% block title %}My Site{% endblock %}

<!-- Child Template -->
{% block title %}{{ page_title }} - My Site{% endblock %}

<!-- super block -->
{% block title %}
    {{ page_title }} - {{ block.super }}
{% endblock %}
```

---

৫৫.11 Context Processors

৫৫.১১.১ Built-in Context Processors

```python
# settings.py
TEMPLATES = [
    {
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

৫৫.১১.২ Available Variables

Context Processor Variables
debug debug, sql_queries
request request
auth user, perms
messages messages

৫৫.১১.৩ Custom Context Processor

```python
# context_processors.py
from datetime import datetime

def site_info(request):
    return {
        'site_name': 'MySite',
        'site_description': 'Welcome to MySite',
        'year': datetime.now().year,
    }

def categories(request):
    from myapp.models import Category
    return {
        'categories': Category.objects.all(),
    }

# settings.py
TEMPLATES = [
    {
        'OPTIONS': {
            'context_processors': [
                # ... built-in processors ...
                'myapp.context_processors.site_info',
                'myapp.context_processors.categories',
            ],
        },
    },
]

# Template
<p>{{ site_name }}</p>
<p>{{ site_description }}</p>
<p>&copy; {{ year }}</p>
{% for category in categories %}
    <li>{{ category.name }}</li>
{% endfor %}
```

---

৫৫.12 Variables-এর ব্যবহারিক উদাহরণ

৫৫.১২.১ Complete Blog Template

```html
<!-- blog/detail.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}{{ post.title }} - {{ block.super }}{% endblock %}

{% block meta %}
    <meta name="description" content="{{ post.excerpt|striptags|truncatewords:20 }}">
    <meta property="og:title" content="{{ post.title }}">
    <meta property="og:description" content="{{ post.excerpt|striptags|truncatewords:20 }}">
    <meta property="og:image" content="{{ post.image.url }}">
{% endblock %}

{% block content %}
    <article class="post-detail">
        <header class="post-header">
            <h1>{{ post.title }}</h1>
            
            <div class="post-meta">
                <span class="author">
                    By {{ post.author.get_full_name|default:post.author.username }}
                </span>
                <span class="date">
                    {{ post.created_at|date:"F d, Y" }}
                </span>
                <span class="category">
                    <a href="{% url 'blog:category' post.category.slug %}">
                        {{ post.category.name }}
                    </a>
                </span>
                <span class="reading-time">
                    {% with post.content|wordcount as words %}
                        {{ words|add:100|divide:200 }} min read
                    {% endwith %}
                </span>
            </div>
            
            {% if post.image %}
                <img src="{{ post.image.url }}" alt="{{ post.title }}" class="featured-image">
            {% endif %}
        </header>
        
        <div class="post-content">
            {{ post.content|safe }}
        </div>
        
        <footer class="post-footer">
            {% if post.tags.all %}
                <div class="tags">
                    <h3>Tags</h3>
                    {% for tag in post.tags.all %}
                        <a href="{% url 'blog:tag' tag.slug %}" class="tag">
                            #{{ tag.name }}
                        </a>
                    {% endfor %}
                </div>
            {% endif %}
            
            <div class="share">
                <h3>Share</h3>
                <a href="https://twitter.com/intent/tweet?text={{ post.title|urlencode }}&url={{ request.build_absolute_uri }}" target="_blank">
                    Twitter
                </a>
                <a href="https://facebook.com/sharer/sharer.php?u={{ request.build_absolute_uri }}" target="_blank">
                    Facebook
                </a>
                <a href="https://linkedin.com/sharing/share-offsite/?url={{ request.build_absolute_uri }}" target="_blank">
                    LinkedIn
                </a>
            </div>
        </footer>
        
        <section class="comments">
            <h3>Comments ({{ post.comments.count }})</h3>
            
            {% for comment in post.comments.all %}
                <div class="comment">
                    <div class="comment-meta">
                        <span class="author">{{ comment.author.get_full_name|default:comment.author.username }}</span>
                        <span class="date">{{ comment.created_at|date:"F d, Y" }}</span>
                    </div>
                    <div class="comment-content">
                        {{ comment.content|linebreaks }}
                    </div>
                </div>
            {% empty %}
                <p>No comments yet.</p>
            {% endfor %}
            
            {% if user.is_authenticated %}
                <form method="post" action="{% url 'blog:add_comment' post.slug %}">
                    {% csrf_token %}
                    {{ comment_form.as_p }}
                    <button type="submit">Post Comment</button>
                </form>
            {% else %}
                <p><a href="{% url 'login' %}?next={{ request.path }}">Login</a> to comment.</p>
            {% endif %}
        </section>
    </article>
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· Template Variable Context থেকে ডেটা দেখায়
· Syntax: {{ variable }}
· Lookup Order: Dictionary → Attribute → List Index → Method → Fallback
· Dictionary Access: {{ dict.key }}
· List Access: {{ list.0 }}
· Attribute Access: {{ object.attribute }}
· Method Call: {{ object.method }}
· Default Values: default, default_if_none
· Context Processors স্বয়ংক্রিয়ভাবে Variable যোগ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Variable-এ স্পেস {{ var }}
Dictionary-এ Key ভুল সঠিক Key ব্যবহার করুন
List-এ Index ভুল ০ থেকে শুরু হয়
Method-এ Argument পাঠানো Filter ব্যবহার করুন
Context Processor ভুলে যাওয়া Settings-এ যোগ করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. default Filter ব্যবহার করুন: Variable না থাকলে Default Value দেখান।

```html
<p>{{ user.name|default:"Guest" }}</p>
```

২. firstof ব্যবহার করুন: Multiple Fallback-এর জন্য।

```html
<p>{% firstof user.name user.email "Guest" %}</p>
```

৩. with ব্যবহার করুন: Complex Expression সরল করতে।

```html
{% with user.get_full_name|default:user.username as display_name %}
    <p>{{ display_name }}</p>
{% endwith %}
```

---

🏋️ ব্যায়াম (Exercises)

১. Context থেকে name Variable দেখান।

২. Dictionary থেকে user.email দেখান।

৩. List থেকে items.0 দেখান।

৪. Object-এর Attribute post.title দেখান।

৫. Method Call post.get_absolute_url দেখান।

৬. default Filter ব্যবহার করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Variable Demo

```python
# views.py
def variable_demo(request):
    context = {
        'name': 'John Doe',
        'user': {
            'name': 'Jane Doe',
            'email': 'jane@example.com',
            'age': 25,
            'address': {
                'city': 'Dhaka',
                'country': 'Bangladesh'
            }
        },
        'fruits': ['apple', 'banana', 'cherry'],
        'numbers': [10, 20, 30, 40, 50],
        'students': [
            {'name': 'John', 'age': 25, 'grade': 'A'},
            {'name': 'Alice', 'age': 22, 'grade': 'B'},
            {'name': 'Bob', 'age': 20, 'grade': 'C'}
        ],
        'date': datetime.now(),
        'long_text': 'This is a very long text that needs to be truncated in the template.'
    }
    return render(request, 'demo/variables.html', context)
```

```html
<!-- demo/variables.html -->
{% extends 'base.html' %}

{% block content %}
    <h1>Variable Demo</h1>
    
    <section>
        <h2>Simple Variable</h2>
        <p>{{ name }}</p>
    </section>
    
    <section>
        <h2>Dictionary Access</h2>
        <p>Name: {{ user.name }}</p>
        <p>Email: {{ user.email }}</p>
        <p>Age: {{ user.age }}</p>
        <p>City: {{ user.address.city }}</p>
        <p>Country: {{ user.address.country }}</p>
    </section>
    
    <section>
        <h2>List Access</h2>
        <p>First fruit: {{ fruits.0 }}</p>
        <p>Second fruit: {{ fruits.1 }}</p>
        <p>Last fruit: {{ fruits.4 }}</p>
        <p>Total fruits: {{ fruits|length }}</p>
    </section>
    
    <section>
        <h2>List of Dictionaries</h2>
        {% for student in students %}
            <p>{{ student.name }} ({{ student.age }}) - Grade: {{ student.grade }}</p>
        {% endfor %}
    </section>
    
    <section>
        <h2>Filters</h2>
        <p>Upper: {{ name|upper }}</p>
        <p>Lower: {{ name|lower }}</p>
        <p>Title: {{ name|title }}</p>
        <p>Truncate: {{ long_text|truncatewords:10 }}</p>
        <p>Date: {{ date|date:"F d, Y" }}</p>
        <p>Default: {{ unknown|default:"Default Value" }}</p>
    </section>
{% endblock %}
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Template Variables:

```html
<!-- courses/detail.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}{{ course.title }} - Skillion{% endblock %}

{% block content %}
    <div class="course-detail">
        <header class="course-header">
            <h1>{{ course.title }}</h1>
            <p class="subtitle">{{ course.subtitle|default:"Learn from experts" }}</p>
            
            <div class="course-meta">
                <span class="price">
                    {% if course.price == 0 %}
                        Free
                    {% else %}
                        ${{ course.price|floatformat:2 }}
                    {% endif %}
                </span>
                <span class="students">
                    {{ course.enrollment_count }} students enrolled
                </span>
                <span class="rating">
                    ★ {{ course.rating|floatformat:1 }} ({{ course.review_count }} reviews)
                </span>
                <span class="level">{{ course.level }}</span>
            </div>
            
            <div class="course-actions">
                {% if is_enrolled %}
                    <a href="{% url 'courses:learn' course.slug %}" class="btn btn-success">
                        Continue Learning
                    </a>
                    <span class="progress">
                        {{ progress|floatformat:0 }}% complete
                    </span>
                {% else %}
                    <a href="{% url 'courses:enroll' course.slug %}" class="btn btn-primary">
                        Enroll Now
                    </a>
                {% endif %}
            </div>
        </header>
        
        <div class="course-content">
            <section class="description">
                <h2>Description</h2>
                {{ course.description|safe }}
            </section>
            
            <section class="curriculum">
                <h2>Curriculum ({{ course.lessons.count }} lessons)</h2>
                {% for lesson in course.lessons.all %}
                    <div class="lesson">
                        <span class="lesson-number">{{ forloop.counter }}.</span>
                        <span class="lesson-title">{{ lesson.title }}</span>
                        <span class="lesson-duration">{{ lesson.duration }} min</span>
                        {% if is_enrolled %}
                            <a href="{% url 'courses:lesson' course.slug lesson.id %}" class="btn btn-sm btn-primary">
                                Watch
                            </a>
                        {% endif %}
                    </div>
                {% empty %}
                    <p>No lessons available.</p>
                {% endfor %}
            </section>
            
            <section class="reviews">
                <h2>Reviews ({{ course.reviews.count }})</h2>
                {% for review in course.reviews.all|slice:":5" %}
                    <div class="review">
                        <div class="review-meta">
                            <span class="author">{{ review.author.get_full_name|default:review.author.username }}</span>
                            <span class="rating">★ {{ review.rating }}</span>
                            <span class="date">{{ review.created_at|date:"F d, Y" }}</span>
                        </div>
                        <p>{{ review.content }}</p>
                    </div>
                {% empty %}
                    <p>No reviews yet.</p>
                {% endfor %}
            </section>
        </div>
    </div>
{% endblock %}
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Template Variable কী?

উত্তর: Template Variable হলো Context থেকে Template-এ ডেটা দেখানোর উপায়। Syntax: {{ variable }}।

---

প্রশ্ন ২: Variable Lookup Order কী?

উত্তর: Dictionary → Attribute → List Index → Method → Fallback।

---

প্রশ্ন ৩: Dictionary Access কীভাবে করবেন?

উত্তর: {{ dict.key }} ব্যবহার করে। যেমন: {{ user.name }}।

---

প্রশ্ন ৪: List Access কীভাবে করবেন?

উত্তর: {{ list.0 }} ব্যবহার করে। যেমন: {{ items.0 }}।

---

প্রশ্ন ৫: Method Call কীভাবে করবেন?

উত্তর: {{ object.method }} ব্যবহার করে। যেমন: {{ post.get_absolute_url }}।

---

প্রশ্ন ৬: default Filter কী করে?

উত্তর: Variable না থাকলে বা খালি থাকলে Default Value দেখায়।

---

প্রশ্ন ৭: Context Processor কী?

উত্তর: Context Processor স্বয়ংক্রিয়ভাবে Context-এ Variable যোগ করে। যেমন: user, request, messages।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 55 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই