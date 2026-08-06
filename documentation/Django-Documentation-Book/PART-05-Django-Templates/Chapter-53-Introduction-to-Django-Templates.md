অধ্যায় ৫৩: Introduction to Django Templates

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে View Mixins সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Django Templates (জ্যাঙ্গো টেমপ্লেট) সম্পর্কে বিস্তারিত জানবো। Templates হলো Django-র Presentation Layer (প্রেজেন্টেশন লেয়ার)—এটি ব্যবহারকারীকে যা দেখানো হয় তা তৈরি করে। এই অধ্যায়ে আমরা Django Templates-এর মৌলিক ধারণা, কাঠামো, এবং কাজের পদ্ধতি বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Template কী এবং কেন এটি দরকার
• Django Template System-এর ওভারভিউ
• Template Configuration (settings.py)
• Template Loaders
• Template Context
• Template Variables
• Template Tags
• Template Filters
• Template Inheritance
• Template Include
• Template-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫৩.১ Template কী?

৫৩.১.১ Template-এর সংজ্ঞা

Template (টেমপ্লেট) হলো Django অ্যাপ্লিকেশনের প্রেজেন্টেশন লেয়ার (Presentation Layer)। এটি একটি টেক্সট ফাইল (সাধারণত HTML) যা ডাইনামিক কন্টেন্ট (Dynamic Content) তৈরি করে। Template-এ Variables, Tags, এবং Filters ব্যবহার করে ডেটা প্রদর্শন করা হয়।

সহজ ভাষায়: Template হলো একটি HTML ফাইল যাতে কিছু বিশেষ সিনট্যাক্স আছে যা Django ডেটা দিয়ে পূর্ণ করে। এটি ব্যবহারকারীকে দেখানো পেজ তৈরি করে।

৫৩.১.2 Template-এর সাদৃশ্য (Analogy)

Template বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি রেস্তোরাঁর মেনু তৈরি করতে চান। মেনুর একটি ছাঁচ (Template) আছে—যেখানে খাবারের নাম, দাম, এবং বিবরণের জন্য ফাঁকা জায়গা আছে। আপনি প্রতিটি খাবারের ডেটা দিয়ে ছাঁচটি পূর্ণ করেন।

Template ঠিক তেমনই—এটি HTML-এর একটি ছাঁচ যা ডেটা দিয়ে পূর্ণ করা হয়।

৫৩.১.3 Template-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
Separation of Concerns Design এবং Logic আলাদা
Reusability Inheritance এবং Include দিয়ে পুনরায় ব্যবহার
Dynamic ডেটা অনুযায়ী পরিবর্তন হয়
Secure Auto-escaping (XSS Protection)
Extensible Custom Tags এবং Filters তৈরি করা যায়

৫৩.১.4 Template-এর কাজ

```
View → Context → Template → HTML → User
```

1. View ডেটা (Context) তৈরি করে
2. Template Loader Template খোঁজে
3. Template Engine Context প্রয়োগ করে
4. HTML তৈরি হয়
5. User-কে দেখানো হয়

---

৫৩.2 Django Template System-এর ওভারভিউ

৫৩.২.১ Template System-এর উপাদান

```
Django Template System
│
├── Template Loader
│   ├── AppDirectoriesLoader
│   └── FileSystemLoader
│
├── Template Engine
│   ├── Django Templates (DTL)
│   └── Jinja2 (Optional)
│
├── Template Language
│   ├── Variables: {{ variable }}
│   ├── Tags: {% tag %}
│   ├── Filters: {{ variable|filter }}
│   └── Comments: {# comment #}
│
└── Template Context
    ├── Context
    ├── RequestContext
    └── Context Processors
```

৫৩.২.2 Template Processing Flow

```
1. View calls render(request, 'template.html', context)
                ↓
2. Template Loader searches for template
                ↓
3. Template Engine loads the template
                ↓
4. Template is parsed (tokens)
                ↓
5. Context is applied
                ↓
6. Variables are replaced
                ↓
7. Tags are processed
                ↓
8. Filters are applied
                ↓
9. HTML is generated
                ↓
10. HttpResponse is created
```

---

৫৩.3 Template Configuration (settings.py)

৫৩.৩.১ TEMPLATES Settings

```python
# settings.py
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [
            BASE_DIR / 'templates',  # Project-level templates
        ],
        'APP_DIRS': True,  # App-level templates (app/templates/)
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
            'debug': True,  # Template debug mode
            'loaders': [
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],
            'string_if_invalid': '',  # Invalid variable placeholder
        },
    },
]
```

৫৩.৩.2 TEMPLATES Settings-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: TEMPLATES = [...]
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template System কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Template Engine, Loaders, Context Processors কনফিগার করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Template কাজ করত না।

───────────
Word 1: TEMPLATES
━━━━━━━━━━━━━━━━━
অর্থ: Templates
উদ্দেশ্য: Template System কনফিগার করার জন্য
Type: লিস্ট (List)

───────────
Line: 'BACKEND': 'django.template.backends.django.DjangoTemplates'
──────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template Engine ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Django Template Engine (DTL) ব্যবহার করে।

───────────
Word 1: BACKEND
━━━━━━━━━━━━━━━━━
অর্থ: Backend Engine
উদ্দেশ্য: কোন Template Engine ব্যবহার করতে হবে তা নির্ধারণ করে
Options: DjangoTemplates, Jinja2

───────────
Line: 'DIRS': [BASE_DIR / 'templates']
───────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template Search Paths নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Project-level templates/ ফোল্ডার যোগ করে।

───────────
Word 1: DIRS
━━━━━━━━━━━━━━━
অর্থ: Directories
উদ্দেশ্য: Template Search Paths
Type: লিস্ট (List)

───────────
Line: 'APP_DIRS': True
──────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
App-level Templates খোঁজার জন্য।

⚙️ এই লাইন কী করে (What this line does):
প্রতিটি App-এর templates/ ফোল্ডার খোঁজে।

───────────
Word 1: APP_DIRS
━━━━━━━━━━━━━━━━━
অর্থ: App Directories
উদ্দেশ্য: App-level Templates খোঁজার জন্য
Type: Boolean (True/False)

───────────
Line: 'context_processors': [...]
────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context Processors কনফিগার করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Template-এ অতিরিক্ত Context যোগ করে।

───────────
Word 1: context_processors
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Processors
উদ্দেশ্য: Template-এ অতিরিক্ত Context যোগ করার জন্য
Type: লিস্ট (List)

───────────
Line: 'django.template.context_processors.debug'
────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Debug তথ্য Context-এ যোগ করে。

───────────
Line: 'django.template.context_processors.request'
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Request Object Context-এ যোগ করে।

───────────
Line: 'django.contrib.auth.context_processors.auth'
────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User এবং Permission Context-এ যোগ করে।

───────────
Line: 'django.contrib.messages.context_processors.messages'
────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Messages Context-এ যোগ করে।

───────────
Line: 'debug': True
───────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template Debug Mode চালু করে।

───────────
Line: 'loaders': [...]
──────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template Loaders কনফিগার করার জন্য।

───────────
Line: 'string_if_invalid': ''
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Invalid Variable-এর Placeholder নির্ধারণ করে।

---

৫৩.4 Template Loaders

৫৩.৪.১ Template Loader কী?

Template Loader Template খোঁজে এবং লোড করে।

```python
# Default Loaders
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'OPTIONS': {
            'loaders': [
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],
        },
    },
]
```

৫৩.৪.2 Custom Loader

```python
# Custom Loader
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'OPTIONS': {
            'loaders': [
                ('django.template.loaders.cached.Loader', [
                    'django.template.loaders.filesystem.Loader',
                    'django.template.loaders.app_directories.Loader',
                ]),
            ],
        },
    },
]
```

৫৩.৪.3 Template Search Order

```
1. DIRS (Project-level templates)
   └── BASE_DIR / 'templates'
           ↓
2. APP_DIRS (App-level templates)
   └── app/templates/app/
           ↓
3. Built-in Templates (Django Admin, etc.)
```

---

৫৩.5 Template Context

৫৩.৫.১ Context কী?

Context হলো Template-এ পাঠানো ডেটা (Data)। এটি একটি Dictionary যা Template-এ Variable হিসেবে পাওয়া যায়।

```python
# View
def home(request):
    context = {
        'title': 'Home Page',
        'user': request.user,
        'posts': Post.objects.all(),
        'is_authenticated': request.user.is_authenticated,
        'year': 2024,
    }
    return render(request, 'home.html', context)
```

৫৩.৫.2 RequestContext

```python
from django.template import RequestContext

def my_view(request):
    # RequestContext automatically includes request, user, messages, etc.
    context = {
        'title': 'My Page',
    }
    return render(request, 'my_page.html', context)
    # RequestContext is used by default with render()
```

৫৩.৫.3 Context Processors

```python
# Built-in Context Processors
'django.template.context_processors.debug'      # debug, sql_queries
'django.template.context_processors.request'    # request
'django.contrib.auth.context_processors.auth'   # user, perms
'django.contrib.messages.context_processors.messages'  # messages

# Custom Context Processor
def site_info(request):
    return {
        'site_name': 'MySite',
        'site_description': 'Welcome to MySite',
        'year': datetime.now().year,
    }

# settings.py
TEMPLATES = [
    {
        'OPTIONS': {
            'context_processors': [
                # ... built-in processors ...
                'myapp.context_processors.site_info',
            ],
        },
    },
]
```

---

৫৩.6 Template Variables

৫৩.৬.১ Variables Syntax

```html
<!-- Basic Variable -->
<h1>{{ title }}</h1>
<p>Welcome, {{ user.username }}</p>

<!-- Dictionary Access -->
<p>Name: {{ user.first_name }} {{ user.last_name }}</p>
<p>Email: {{ user.email }}</p>

<!-- List Access -->
<ul>
    {% for post in posts %}
        <li>{{ post.title }}</li>
    {% endfor %}
</ul>

<!-- Method Call -->
<p>{{ user.get_full_name }}</p>
<p>{{ post.get_absolute_url }}</p>

<!-- Attribute Access -->
<p>{{ post.author.username }}</p>
<p>{{ post.category.name }}</p>

<!-- Default Value -->
<p>{{ user.email|default:"No email" }}</p>

<!-- Length -->
<p>Total posts: {{ posts|length }}</p>
```

৫৩.৬.2 Variables-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: <h1>{{ title }}</h1>
─────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Title Variable দেখানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
Context-এর title Variable-এর মান HTML-এ বসায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Title দেখানো যেত না।

───────────
Word 1: {{
━━━━━━━━━━━━━━━
অর্থ: Variable শুরু
উদ্দেশ্য: Variable শুরু করার জন্য
Grammar: {{ variable }}

───────────
Word 2: title
━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: কোন Variable দেখাতে হবে তা নির্ধারণ করে

───────────
Word 3: }}
━━━━━━━━━━━━━━━
অর্থ: Variable শেষ
উদ্দেশ্য: Variable শেষ করার জন্য

───────────
Line: <p>Welcome, {{ user.username }}</p>
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User-এর Username দেখানোর জন্য।

───────────
Word 1: user.username
━━━━━━━━━━━━━━━━━━━
অর্থ: Attribute Access
উদ্দেশ্য: Object-এর Attribute অ্যাক্সেস করার জন্য
Grammar: object.attribute

───────────
Line: {{ user.get_full_name }}
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Method Call দেখানোর জন্য।

───────────
Word 1: user.get_full_name
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Method Call
উদ্দেশ্য: Object-এর Method কল করার জন্য
Grammar: object.method

---

৫৩.7 Template Tags

৫৩.৭.১ Tags Syntax

```html
{% tag %}
{% tag variable %}
{% tag variable1 variable2 %}
{% tag %} ... {% endtag %}
```

৫৩.৭.2 Common Template Tags

```html
<!-- if tag -->
{% if user.is_authenticated %}
    <p>Welcome, {{ user.username }}!</p>
{% else %}
    <p>Please login.</p>
{% endif %}

<!-- for tag -->
{% for post in posts %}
    <div class="post">
        <h2>{{ post.title }}</h2>
        <p>{{ post.content }}</p>
    </div>
{% empty %}
    <p>No posts found.</p>
{% endfor %}

<!-- for loop with variables -->
{% for post in posts %}
    <p>Index: {{ forloop.counter }}</p>
    <p>First: {{ forloop.first }}</p>
    <p>Last: {{ forloop.last }}</p>
    <p>Parent loop: {{ forloop.parentloop.counter }}</p>
{% endfor %}

<!-- url tag -->
<a href="{% url 'post_detail' post.slug %}">Read More</a>
<a href="{% url 'blog:post_detail' post.id %}">Read More</a>

<!-- block tag -->
{% block content %}
    Default content
{% endblock %}

<!-- extends tag -->
{% extends 'base.html' %}

<!-- include tag -->
{% include 'header.html' %}
{% include 'sidebar.html' with categories=categories %}

<!-- load tag -->
{% load static %}
{% load custom_filters %}

<!-- static tag -->
<img src="{% static 'images/logo.png' %}" alt="Logo">

<!-- csrf_token -->
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
</form>

<!-- comment tag -->
{# This is a comment #}
{% comment %}
    This is a multi-line comment
    It will not be rendered
{% endcomment %}

<!-- with tag -->
{% with total=posts|length %}
    <p>Total: {{ total }}</p>
{% endwith %}

<!-- now tag -->
<p>Current time: {% now "Y-m-d H:i:s" %}</p>

<!-- lorem tag -->
{% lorem 3 p %}

<!-- regroup tag -->
{% regroup posts by category as category_list %}
{% for category in category_list %}
    <h2>{{ category.grouper }}</h2>
    {% for post in category.list %}
        <p>{{ post.title }}</p>
    {% endfor %}
{% endfor %}
```

৫৩.৭.3 for Loop Variables

Variable বিবরণ
forloop.counter বর্তমান Iteration (১ থেকে শুরু)
forloop.counter0 বর্তমান Iteration (০ থেকে শুরু)
forloop.revcounter উল্টো Iteration (শেষ থেকে শুরু)
forloop.revcounter0 উল্টো Iteration (শেষ থেকে ০)
forloop.first প্রথম Iteration কিনা
forloop.last শেষ Iteration কিনা
forloop.parentloop Parent Loop-এর Object

---

৫৩.8 Template Filters

৫৩.৮.১ Filters Syntax

```html
{{ variable|filter }}
{{ variable|filter:argument }}
{{ variable|filter1|filter2 }}
```

৫৩.৮.2 Common Template Filters

```html
<!-- String Filters -->
<p>{{ text|upper }}</p>  <!-- HELLO WORLD -->
<p>{{ text|lower }}</p>  <!-- hello world -->
<p>{{ text|title }}</p>  <!-- Hello World -->
<p>{{ text|capfirst }}</p>  <!-- Hello world -->
<p>{{ text|truncatewords:10 }}</p>  <!-- First 10 words -->
<p>{{ text|truncatechars:50 }}</p>  <!-- First 50 characters -->
<p>{{ text|slice:":10" }}</p>  <!-- First 10 characters -->
<p>{{ text|default:"No text" }}</p>  <!-- Default if empty -->
<p>{{ text|default_if_none:"No text" }}</p>  <!-- Default if None -->
<p>{{ text|striptags }}</p>  <!-- Remove HTML tags -->
<p>{{ text|escape }}</p>  <!-- Escape HTML -->
<p>{{ text|safe }}</p>  <!-- Mark as safe (no escaping) -->
<p>{{ text|linebreaks }}</p>  <!-- Convert newlines to <br> -->
<p>{{ text|linebreaksbr }}</p>  <!-- Convert newlines to <br> -->

<!-- Number Filters -->
<p>{{ number|floatformat }}</p>  <!-- 3.14 -->
<p>{{ number|floatformat:2 }}</p>  <!-- 3.14 -->
<p>{{ number|floatformat:0 }}</p>  <!-- 3 -->
<p>{{ number|add:5 }}</p>  <!-- 8 -->
<p>{{ number|add:"5" }}</p>  <!-- 8 -->
<p>{{ number|addslashes }}</p>  <!-- Add slashes -->

<!-- Date Filters -->
<p>{{ date|date:"Y-m-d" }}</p>  <!-- 2024-01-01 -->
<p>{{ date|date:"D d M Y" }}</p>  <!-- Mon 01 Jan 2024 -->
<p>{{ date|time:"H:i:s" }}</p>  <!-- 10:30:00 -->
<p>{{ date|timesince }}</p>  <!-- 3 days ago -->
<p>{{ date|timeuntil }}</p>  <!-- 2 days from now -->

<!-- List Filters -->
<p>{{ list|join:", " }}</p>  <!-- item1, item2, item3 -->
<p>{{ list|length }}</p>  <!-- 3 -->
<p>{{ list|first }}</p>  <!-- item1 -->
<p>{{ list|last }}</p>  <!-- item3 -->
<p>{{ list|slice:":2" }}</p>  <!-- [item1, item2] -->
<p>{{ list|random }}</p>  <!-- Random item -->
<p>{{ list|dictsort:"name" }}</p>  <!-- Sort by name -->
<p>{{ list|dictsortreversed:"name" }}</p>  <!-- Reverse sort by name -->

<!-- Other Filters -->
<p>{{ value|filesizeformat }}</p>  <!-- 1.5 MB -->
<p>{{ value|pluralize }}</p>  <!-- s or empty -->
<p>{{ value|pluralize:"es" }}</p>  <!-- es or empty -->
<p>{{ value|pluralize:"y,ies" }}</p>  <!-- y or ies -->
<p>{{ value|urlize }}</p>  <!-- Convert URLs to links -->
<p>{{ value|urlizetrunc:30 }}</p>  <!-- Truncate URLs -->
<p>{{ value|wordcount }}</p>  <!-- Word count -->
<p>{{ value|wordwrap:80 }}</p>  <!-- Word wrap -->
```

৫৩.৮.3 Custom Filters

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def multiply(value, arg):
    """Multiply value by arg."""
    return value * arg

@register.filter
def is_even(value):
    """Check if value is even."""
    return value % 2 == 0

@register.filter
def format_currency(value):
    """Format currency."""
    return f"${value:,.2f}"

@register.filter(name='custom_upper')
def custom_upper(value):
    """Custom upper filter."""
    return value.upper()

# Template
{% load custom_filters %}
<p>{{ number|multiply:5 }}</p>
<p>{{ number|is_even }}</p>
<p>{{ price|format_currency }}</p>
<p>{{ text|custom_upper }}</p>
```

---

৫৩.9 Template Inheritance

৫৩.৯.১ Base Template (base.html)

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}My Site{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
    {% block extra_head %}{% endblock %}
</head>
<body>
    <header>
        <nav>
            <a href="{% url 'home' %}">Home</a>
            <a href="{% url 'about' %}">About</a>
            {% if user.is_authenticated %}
                <a href="{% url 'dashboard' %}">Dashboard</a>
                <a href="{% url 'logout' %}">Logout</a>
            {% else %}
                <a href="{% url 'login' %}">Login</a>
                <a href="{% url 'register' %}">Register</a>
            {% endif %}
        </nav>
    </header>

    <main>
        {% block messages %}
            {% if messages %}
                <ul class="messages">
                    {% for message in messages %}
                        <li class="{{ message.tags }}">{{ message }}</li>
                    {% endfor %}
                </ul>
            {% endif %}
        {% endblock %}

        {% block content %}
            <p>Default content</p>
        {% endblock %}
    </main>

    <footer>
        <p>&copy; {% now "Y" %} My Site</p>
    </footer>

    <script src="{% static 'js/script.js' %}"></script>
    {% block extra_js %}{% endblock %}
</body>
</html>
```

৫৩.৯.2 Child Template

```html
<!-- home.html -->
{% extends 'base.html' %}

{% load static %}

{% block title %}{{ title }} - My Site{% endblock %}

{% block extra_head %}
    <link rel="stylesheet" href="{% static 'css/home.css' %}">
{% endblock %}

{% block content %}
    <div class="home-page">
        <h1>{{ title }}</h1>
        
        {% if user.is_authenticated %}
            <p>Welcome back, {{ user.username }}!</p>
        {% else %}
            <p>Welcome to our site!</p>
        {% endif %}
        
        <div class="posts">
            {% for post in posts %}
                <div class="post">
                    <h2><a href="{% url 'post_detail' post.slug %}">{{ post.title }}</a></h2>
                    <p class="meta">
                        By {{ post.author.get_full_name }} 
                        on {{ post.created_at|date:"F d, Y" }}
                    </p>
                    <p>{{ post.excerpt }}</p>
                    <a href="{% url 'post_detail' post.slug %}" class="read-more">Read More</a>
                </div>
            {% empty %}
                <p>No posts found.</p>
            {% endfor %}
        </div>
    </div>
{% endblock %}

{% block extra_js %}
    <script src="{% static 'js/home.js' %}"></script>
{% endblock %}
```

৫৩.৯.3 Multiple Inheritance

```html
<!-- base.html -->
{% block content %}
    {% block article %}
        <article>Default article</article>
    {% endblock %}
    
    {% block sidebar %}
        <aside>Default sidebar</aside>
    {% endblock %}
{% endblock %}

<!-- child.html -->
{% extends 'base.html' %}

{% block article %}
    <article>
        <h1>{{ post.title }}</h1>
        <p>{{ post.content }}</p>
    </article>
{% endblock %}

{% block sidebar %}
    <aside>
        <h3>Related Posts</h3>
        <ul>
            {% for related in related_posts %}
                <li><a href="{% url 'post_detail' related.slug %}">{{ related.title }}</a></li>
            {% endfor %}
        </ul>
    </aside>
{% endblock %}
```

---

৫৩.10 Template Include

৫৩.১০.১ Include Tag

```html
<!-- header.html -->
<header>
    <h1>{{ site_name }}</h1>
    <nav>
        <a href="{% url 'home' %}">Home</a>
        <a href="{% url 'about' %}">About</a>
    </nav>
</header>

<!-- footer.html -->
<footer>
    <p>&copy; {% now "Y" %} {{ site_name }}</p>
</footer>

<!-- main.html -->
{% include 'header.html' %}
<main>
    {% block content %}{% endblock %}
</main>
{% include 'footer.html' %}
```

৫৩.১০.2 Include with Variables

```html
<!-- sidebar.html -->
<div class="sidebar">
    <h3>{{ title }}</h3>
    <ul>
        {% for item in items %}
            <li>{{ item }}</li>
        {% endfor %}
    </ul>
</div>

<!-- main.html -->
{% include 'sidebar.html' with title="Categories" items=categories %}
{% include 'sidebar.html' with title="Tags" items=tags %}

<!-- include only -->
{% include 'sidebar.html' with title="Categories" items=categories only %}
```

---

───────────

📝 সারাংশ (Summary)

· Template Presentation Layer যা HTML তৈরি করে
· Variables {{ variable }} দিয়ে ডেটা দেখায়
· Tags {% tag %} দিয়ে Logic যোগ করে
· Filters {{ variable|filter }} দিয়ে ডেটা ফরম্যাট করে
· Inheritance {% extends %} দিয়ে Template পুনরায় ব্যবহার করে
· Include {% include %} দিয়ে অংশ অন্তর্ভুক্ত করে
· Context View থেকে Template-এ ডেটা পাঠায়
· Context Processors স্বয়ংক্রিয়ভাবে Context যোগ করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Variable-এ স্পেস {{ var }}
Filter-এ স্পেস {{ var\|filter }}
Tag-এ কোলন ভুলে যাওয়া {% if condition %}
Inheritance-এ block ভুলে যাওয়া {% block %}
Static files Load ভুলে যাওয়া {% load static %}

---

💡 পেশাদার টিপস (Professional Tips)

১. Base Template তৈরি করুন: সব পেজের জন্য Base Template ব্যবহার করুন।

2. {% include %} ব্যবহার করুন: পুনরায় ব্যবহারযোগ্য অংশের জন্য।
3. Filters ব্যবহার করুন: ডেটা ফরম্যাট করার জন্য।
4. {% url %} ব্যবহার করুন: URL হার্ডকোড এড়াতে।

---

🏋️ ব্যায়াম (Exercises)

১. একটি Base Template তৈরি করুন।

২. Home Page Template তৈরি করুন (Inheritance)।

৩. Template-এ Variable দেখান।

৪. Template-এ Loop ব্যবহার করুন।

৫. Template-এ Filter ব্যবহার করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Blog Templates

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Blog{% endblock %}</title>
</head>
<body>
    <header>
        <h1>My Blog</h1>
        <nav>
            <a href="{% url 'home' %}">Home</a>
            <a href="{% url 'about' %}">About</a>
        </nav>
    </header>
    <main>
        {% block content %}{% endblock %}
    </main>
    <footer>
        <p>&copy; 2024 My Blog</p>
    </footer>
</body>
</html>

<!-- home.html -->
{% extends 'base.html' %}
{% block title %}Home{% endblock %}
{% block content %}
    <h2>Latest Posts</h2>
    {% for post in posts %}
        <article>
            <h3>{{ post.title }}</h3>
            <p>{{ post.created_at|date:"F d, Y" }}</p>
            <p>{{ post.content|truncatewords:30 }}</p>
            <a href="{% url 'post_detail' post.slug %}">Read More</a>
        </article>
    {% empty %}
        <p>No posts yet.</p>
    {% endfor %}
{% endblock %}
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Templates:

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}Skillion{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    <header>
        <nav>
            <a href="{% url 'home' %}">Skillion</a>
            <a href="{% url 'courses:list' %}">Courses</a>
            {% if user.is_authenticated %}
                <a href="{% url 'dashboard' %}">Dashboard</a>
                <a href="{% url 'logout' %}">Logout</a>
            {% else %}
                <a href="{% url 'login' %}">Login</a>
                <a href="{% url 'register' %}">Register</a>
            {% endif %}
        </nav>
    </header>
    <main>
        {% block messages %}
            {% if messages %}
                <div class="messages">
                    {% for message in messages %}
                        <div class="alert alert-{{ message.tags }}">{{ message }}</div>
                    {% endfor %}
                </div>
            {% endif %}
        {% endblock %}
        {% block content %}{% endblock %}
    </main>
    <footer>
        <p>&copy; {% now "Y" %} Skillion</p>
    </footer>
</body>
</html>
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Django Template কী?

উত্তর: Template হলো Presentation Layer যা HTML তৈরি করে। এটি Variables, Tags, এবং Filters ব্যবহার করে ডাইনামিক কন্টেন্ট তৈরি করে।

---

প্রশ্ন ২: Variable এবং Tag-এর মধ্যে পার্থক্য কী?

উত্তর: Variable {{ }} দিয়ে ডেটা দেখায়, Tag {% %} দিয়ে Logic যোগ করে (if, for, block)।

---

প্রশ্ন ৩: Template Inheritance কী?

উত্তর: Template Inheritance {% extends %} দিয়ে Base Template থেকে Inheritance নেয়। {% block %} দিয়ে কন্টেন্ট ওভাররাইড করা যায়।

---

প্রশ্ন ৪: Filter কী?

উত্তর: Filter {{ variable|filter }} দিয়ে ডেটা ফরম্যাট করে। যেমন: upper, lower, date, truncatewords।

---

প্রশ্ন ৫: Context Processor কী?

উত্তর: Context Processor স্বয়ংক্রিয়ভাবে Context-এ ডেটা যোগ করে। যেমন: user, request, messages।

---

প্রশ্ন ৬: {% include %} এবং {% extends %}-এর মধ্যে পার্থক্য কী?

উত্তর: {% extends %} পুরো Template Inheritance নেয়, {% include %} একটি অংশ অন্তর্ভুক্ত করে।

---

প্রশ্ন ৭: {% url %} Tag কী করে?

উত্তর: {% url %} Tag URL Name থেকে URL তৈরি করে। এটি URL হার্ডকোড এড়াতে সাহায্য করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 53 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই