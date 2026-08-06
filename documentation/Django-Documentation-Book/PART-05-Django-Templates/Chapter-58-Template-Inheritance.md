অধ্যায় ৫৮: Template Inheritance

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Template Filters সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Template Inheritance (টেমপ্লেট ইনহেরিটেন্স) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Template Inheritance হলো Django Template System-এর সবচেয়ে গুরুত্বপূর্ণ এবং শক্তিশালী ফিচার। এটি পুনরায় ব্যবহারযোগ্য (Reusable) এবং সুসংগঠিত (Organized) Template তৈরি করতে সাহায্য করে। এই অধ্যায়ে আমরা Template Inheritance-এর প্রতিটি দিক, প্রতিটি সিনট্যাক্স, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Template Inheritance কী এবং কেন এটি দরকার
• Base Template
• Child Template
• {% extends %} Tag
• {% block %} Tag
• {{ block.super }}
• Multiple Blocks
• Nested Blocks
• Dynamic Block Names
• Template Inheritance Hierarchy
• Template Inheritance vs Include
• Template Inheritance-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫৮.১ Template Inheritance কী?

৫৮.১.১ Template Inheritance-এর সংজ্ঞা

Template Inheritance (টেমপ্লেট ইনহেরিটেন্স) হলো Django Template System-এর একটি পদ্ধতি যেখানে একটি Template অন্য Template-এর কাঠামো (Structure) এবং কন্টেন্ট (Content) উত্তরাধিকারসূত্রে পায়। এটি {% extends %} এবং {% block %} Tag ব্যবহার করে।

সহজ ভাষায়: Template Inheritance হলো পিতা-মাতা থেকে সন্তানের মতো—একটি Base Template (Parent) তৈরি করা হয় এবং অন্যান্য Templates (Children) সেটি থেকে Inheritance নেয়।

৫৮.১.2 Template Inheritance-এর সাদৃশ্য (Analogy)

Template Inheritance বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি বাড়ির ডিজাইন তৈরি করেছেন। বাড়ির একটি মূল কাঠামো (Base Template) আছে—দরজা, জানালা, ছাদ ইত্যাদি। আপনি এই কাঠামো ব্যবহার করে বিভিন্ন রুম (Child Templates) তৈরি করতে পারেন—বেডরুম, কিচেন, লিভিং রুম। প্রতিটি রুমের নিজস্ব বিশেষ বৈশিষ্ট্য আছে, কিন্তু মূল কাঠামো একই।

Template Inheritance ঠিক তেমনই—একটি Base Template তৈরি করা হয় এবং অন্যান্য Templates সেটি থেকে Inheritance নেয়।

৫৮.১.3 Template Inheritance-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
পুনরায় ব্যবহারযোগ্য একবার লিখে বারবার ব্যবহার করা যায়
সুসংগঠিত কোড সংগঠিত এবং রক্ষণাবেক্ষণযোগ্য
DRY কোড পুনরাবৃত্তি কমায়
নমনীয় Blocks দিয়ে কন্টেন্ট কাস্টমাইজ করা যায়
স্তরবদ্ধ Multiple Level Inheritance সম্ভব

৫৮.১.4 Template Inheritance Flow

```
Base Template (base.html)
│
├── Block: title
├── Block: meta
├── Block: content
├── Block: sidebar
└── Block: footer

Child Template (home.html)
│
├── {% extends 'base.html' %}
├── {% block title %}Home{% endblock %}
└── {% block content %}Home Content{% endblock %}

Grandchild Template (blog/detail.html)
│
├── {% extends 'home.html' %}
├── {% block title %}Blog Detail{% endblock %}
└── {% block content %}Blog Detail Content{% endblock %}
```

---

৫৮.2 Base Template

৫৮.২.১ Base Template তৈরি করা

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}My Site{% endblock %}</title>
    {% block meta %}
        <meta name="description" content="Welcome to My Site">
    {% endblock %}
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
    {% block extra_head %}{% endblock %}
</head>
<body>
    <header>
        <nav>
            <div class="logo">
                <a href="{% url 'home' %}">My Site</a>
            </div>
            <ul>
                <li><a href="{% url 'home' %}">Home</a></li>
                <li><a href="{% url 'about' %}">About</a></li>
                <li><a href="{% url 'blog:list' %}">Blog</a></li>
                {% if user.is_authenticated %}
                    <li><a href="{% url 'dashboard' %}">Dashboard</a></li>
                    <li><a href="{% url 'logout' %}">Logout</a></li>
                {% else %}
                    <li><a href="{% url 'login' %}">Login</a></li>
                    <li><a href="{% url 'register' %}">Register</a></li>
                {% endif %}
            </ul>
        </nav>
    </header>

    <main>
        {% block messages %}
            {% if messages %}
                <div class="messages">
                    {% for message in messages %}
                        <div class="alert alert-{{ message.tags }}">
                            {{ message }}
                        </div>
                    {% endfor %}
                </div>
            {% endif %}
        {% endblock %}

        {% block content %}
            <p>Default content</p>
        {% endblock %}
    </main>

    <aside>
        {% block sidebar %}
            <div class="sidebar">
                <h3>Sidebar</h3>
                <ul>
                    <li><a href="#">Link 1</a></li>
                    <li><a href="#">Link 2</a></li>
                </ul>
            </div>
        {% endblock %}
    </aside>

    <footer>
        {% block footer %}
            <p>&copy; {% now "Y" %} My Site. All rights reserved.</p>
        {% endblock %}
    </footer>

    <script src="{% static 'js/script.js' %}"></script>
    {% block extra_js %}{% endblock %}
</body>
</html>
```

৫৮.২.2 Base Template-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {% block title %}My Site{% endblock %}
────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title Block তৈরি করার জন্য যা Child Template-এ Override করা যায়।

⚙️ এই লাইন কী করে (What this line does):
title নামে একটি Block তৈরি করে যা Child Template-এ পরিবর্তন করা যায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Title কাস্টমাইজ করা যেত না।

───────────
Word 1: {% block title %}
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Block শুরু
উদ্দেশ্য: Block শুরু করার জন্য
Grammar: {% block block_name %}

───────────
Word 2: My Site
━━━━━━━━━━━━━━━
অর্থ: Default Content
উদ্দেশ্য: Block-এর Default Content

───────────
Word 3: {% endblock %}
━━━━━━━━━━━━━━━━━━━
অর্থ: Block শেষ
উদ্দেশ্য: Block শেষ করার জন্য

───────────
Line: {% block content %}{% endblock %}
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Content Block তৈরি করার জন্য যা Child Template-এ Override করা যায়।

───────────
Line: {% block sidebar %}{% endblock %}
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Sidebar Block তৈরি করার জন্য।

───────────
Line: {% block extra_js %}{% endblock %}
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Extra JavaScript Block তৈরি করার জন্য।

---

৫৮.3 Child Template

৫৮.৩.১ Child Template তৈরি করা

```html
<!-- home.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}Home - My Site{% endblock %}

{% block meta %}
    {{ block.super }}
    <meta property="og:title" content="Home - My Site">
    <meta property="og:description" content="Welcome to the home page">
{% endblock %}

{% block extra_head %}
    <link rel="stylesheet" href="{% static 'css/home.css' %}">
{% endblock %}

{% block content %}
    <div class="home-page">
        <h1>Welcome to My Site</h1>
        
        {% if user.is_authenticated %}
            <p>Welcome back, {{ user.username }}!</p>
        {% else %}
            <p>Welcome to our site!</p>
        {% endif %}
        
        <div class="featured-posts">
            <h2>Featured Posts</h2>
            {% for post in featured_posts %}
                <div class="post-card">
                    <h3><a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a></h3>
                    <p>{{ post.excerpt }}</p>
                </div>
            {% empty %}
                <p>No featured posts.</p>
            {% endfor %}
        </div>
    </div>
{% endblock %}

{% block sidebar %}
    <div class="sidebar">
        <h3>Categories</h3>
        <ul>
            {% for category in categories %}
                <li><a href="{% url 'blog:category' category.slug %}">{{ category.name }}</a></li>
            {% endfor %}
        </ul>
    </div>
{% endblock %}

{% block extra_js %}
    <script src="{% static 'js/home.js' %}"></script>
{% endblock %}
```

৫৮.৩.2 Child Template-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {% extends 'base.html' %}
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Base Template থেকে Inheritance নেওয়ার জন্য।

⚙️ এই লাইন কী করে (What this line does):
base.html Template থেকে Inheritance নেয়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Base Template ব্যবহার করা যেত না।

───────────
Word 1: {% extends 'base.html' %}
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Inheritance Tag
উদ্দেশ্য: Base Template থেকে Inheritance নেওয়ার জন্য
Grammar: {% extends 'template_name.html' %}

───────────
Line: {% block title %}Home - My Site{% endblock %}
───────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Title Block Override করার জন্য।

───────────
Line: {{ block.super }}
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Block-এর Content রাখার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
Parent Block-এর Content যোগ করে।

───────────
Word 1: block.super
━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Block Content
উদ্দেশ্য: Parent Block-এর Content রাখার জন্য
Grammar: {{ block.super }}

───────────
Line: {% block extra_head %}...{% endblock %}
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Extra Head Block Override করার জন্য।

───────────
Line: {% block content %}...{% endblock %}
─────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Content Block Override করার জন্য।

───────────
Line: {% block sidebar %}...{% endblock %}
──────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Sidebar Block Override করার জন্য।

───────────
Line: {% block extra_js %}...{% endblock %}
───────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Extra JS Block Override করার জন্য。

---

৫৮.4 Block Tag

৫৮.৪.১ Block Tag Syntax

```html
<!-- Basic Block -->
{% block block_name %}
    Default Content
{% endblock %}

<!-- Block with Content -->
{% block content %}
    <p>Default content</p>
{% endblock content %}

<!-- Empty Block -->
{% block extra_content %}{% endblock %}
```

৫৮.৪.২ Block Tag-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {% block block_name %}
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Block তৈরি করার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
block_name নামে একটি Block তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Block থাকত না।

───────────
Word 1: {% block
━━━━━━━━━━━━━━━━
অর্থ: Block শুরু
উদ্দেশ্য: Block শুরু করার জন্য

───────────
Word 2: block_name
━━━━━━━━━━━━━━━━━
অর্থ: Block Name
উদ্দেশ্য: Block শনাক্ত করার জন্য
Grammar: যেকোনো বৈধ নাম

───────────
Word 3: %}
━━━━━━━━━━━━━━━
অর্থ: Block শুরু শেষ
উদ্দেশ্য: Block শুরু শেষ করার জন্য

───────────
Line: {% endblock %}
────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Block শেষ করার জন্য।

───────────
Line: {% endblock content %}
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Block Name সহ শেষ করার জন্য।

───────────
Line: {% block extra_content %}{% endblock %}
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Empty Block তৈরি করার জন্য।

---

৫৮.5 {{ block.super }}

৫৮.৫.১ {{ block.super }} কী?

{{ block.super }} Parent Block-এর কন্টেন্ট (Content) Child Template-এ যোগ করে। এটি Parent Block-এর Content রাখতে এবং তার সাথে নতুন Content যোগ করতে সাহায্য করে।

```html
<!-- base.html -->
{% block title %}My Site{% endblock %}

<!-- child.html -->
{% block title %}
    {{ block.super }} - Home
{% endblock %}
<!-- Output: My Site - Home -->

<!-- child2.html -->
{% block title %}
    {{ block.super }} | Blog
{% endblock %}
<!-- Output: My Site | Blog -->

<!-- Example with Meta -->
{% block meta %}
    {{ block.super }}
    <meta name="author" content="John Doe">
{% endblock %}
```

৫৮.৫.2 {{ block.super }}-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {{ block.super }}
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Block-এর Content রাখার জন্য।

⚙️ **এই লাইন কী করে (What this line does):)
Parent Block-এর Content যোগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Parent Block-এর Content হারিয়ে যেত।

───────────
Word 1: block
━━━━━━━━━━━━━━━
অর্থ: Block Object
উদ্দেশ্য: বর্তমান Block-কে রেফারেন্স করার জন্য

───────────
Word 2: super
━━━━━━━━━━━━━━━
অর্থ: Parent Block
উদ্দেশ্য: Parent Block-এর Content পাওয়ার জন্য

───────────
Example:

```html
<!-- base.html -->
{% block title %}My Site{% endblock %}

<!-- child.html -->
{% block title %}
    {{ block.super }} - Home
{% endblock %}
<!-- Output: My Site - Home -->
```

---

৫৮.6 Multiple Blocks

৫৮.৬.১ Multiple Block উদাহরণ

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Site{% endblock %}</title>
    {% block meta %}{% endblock %}
    {% block styles %}
        <link rel="stylesheet" href="{% static 'css/base.css' %}">
    {% endblock %}
    {% block extra_head %}{% endblock %}
</head>
<body>
    {% block header %}
        <header>
            <h1>{% block site_name %}My Site{% endblock %}</h1>
        </header>
    {% endblock %}

    {% block navigation %}
        <nav>
            <ul>
                <li><a href="{% url 'home' %}">Home</a></li>
                <li><a href="{% url 'about' %}">About</a></li>
            </ul>
        </nav>
    {% endblock %}

    {% block messages %}
        {% if messages %}
            <div class="messages">
                {% for message in messages %}
                    <div class="alert alert-{{ message.tags }}">
                        {{ message }}
                    </div>
                {% endfor %}
            </div>
        {% endif %}
    {% endblock %}

    <main>
        {% block content %}
            <p>Default content</p>
        {% endblock %}
    </main>

    {% block sidebar %}
        <aside>
            <h3>Sidebar</h3>
            <ul>
                <li><a href="#">Link 1</a></li>
                <li><a href="#">Link 2</a></li>
            </ul>
        </aside>
    {% endblock %}

    {% block footer %}
        <footer>
            <p>&copy; {% now "Y" %} My Site</p>
        </footer>
    {% endblock %}

    {% block scripts %}
        <script src="{% static 'js/base.js' %}"></script>
    {% endblock %}
    {% block extra_js %}{% endblock %}
</body>
</html>
```

৫৮.৬.2 Child Template with Multiple Blocks

```html
<!-- blog/list.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}Blog - My Site{% endblock %}

{% block meta %}
    <meta name="description" content="Blog posts">
{% endblock %}

{% block styles %}
    {{ block.super }}
    <link rel="stylesheet" href="{% static 'css/blog.css' %}">
{% endblock %}

{% block site_name %}Blog{% endblock %}

{% block navigation %}
    {{ block.super }}
    <li><a href="{% url 'blog:create' %}">Create Post</a></li>
{% endblock %}

{% block content %}
    <div class="blog-list">
        <h1>Blog Posts</h1>
        {% for post in posts %}
            <article>
                <h2><a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a></h2>
                <p>{{ post.excerpt }}</p>
            </article>
        {% empty %}
            <p>No posts.</p>
        {% endfor %}
    </div>
{% endblock %}

{% block sidebar %}
    <aside>
        <h3>Categories</h3>
        <ul>
            {% for category in categories %}
                <li><a href="{% url 'blog:category' category.slug %}">{{ category.name }}</a></li>
            {% endfor %}
        </ul>
    </aside>
{% endblock %}

{% block extra_js %}
    <script src="{% static 'js/blog.js' %}"></script>
{% endblock %}
```

---

৫৮.7 Nested Blocks

৫৮.৭.১ Nested Block উদাহরণ

```html
<!-- base.html -->
{% block content %}
    <div class="container">
        {% block inner_content %}
            <p>Default inner content</p>
        {% endblock %}
    </div>
{% endblock %}

<!-- child.html -->
{% extends 'base.html' %}

{% block content %}
    <div class="container">
        <h1>Page Title</h1>
        {% block inner_content %}
            <p>Default child content</p>
        {% endblock %}
    </div>
{% endblock %}

<!-- grandchild.html -->
{% extends 'child.html' %}

{% block inner_content %}
    <p>Grandchild content</p>
    <ul>
        <li>Item 1</li>
        <li>Item 2</li>
    </ul>
{% endblock %}
```

৫৮.৭.2 Nested Block with {{ block.super }}

```html
<!-- base.html -->
{% block content %}
    <div class="base-content">
        {% block inner %}
            <p>Base inner</p>
        {% endblock %}
    </div>
{% endblock %}

<!-- child.html -->
{% extends 'base.html' %}

{% block content %}
    <div class="child-content">
        {{ block.super }}
        <p>Child content</p>
    </div>
{% endblock %}

<!-- Output: -->
<div class="child-content">
    <div class="base-content">
        <p>Base inner</p>
    </div>
    <p>Child content</p>
</div>
```

---

৫৮.8 Dynamic Block Names

৫৮.৮.১ Dynamic Block Example

```html
<!-- base.html -->
{% block body %}
    <div class="page-{{ page_type }}">
        {% block content %}{% endblock %}
    </div>
{% endblock %}

<!-- child.html -->
{% extends 'base.html' %}

{% block body %}
    <div class="blog-page">
        <h1>Blog</h1>
        {{ block.super }}
    </div>
{% endblock %}

<!-- Using Variables in Block Names -->
{% block title %}{{ page_title }}{% endblock %}

<!-- Dynamic Block with Context -->
{% block content %}
    <div class="{{ section_class }}">
        {{ block.super }}
    </div>
{% endblock %}
```

---

৫৮.9 Template Inheritance Hierarchy

৫৮.৯.১ Multiple Level Inheritance

```
Level 1: base.html
    ├── Block: title
    ├── Block: content
    ├── Block: sidebar
    └── Block: footer

Level 2: blog/base.html
    ├── {% extends 'base.html' %}
    ├── Block: title → Blog
    ├── Block: content → Blog Content
    └── Block: sidebar → Blog Sidebar

Level 3: blog/list.html
    ├── {% extends 'blog/base.html' %}
    ├── Block: title → Blog List
    ├── Block: content → Blog List Content
    └── Block: sidebar → Blog List Sidebar

Level 4: blog/detail.html
    ├── {% extends 'blog/list.html' %}
    ├── Block: title → Blog Detail
    └── Block: content → Blog Detail Content
```

৫৮.৯.2 Multiple Level Inheritance Example

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Site{% endblock %}</title>
</head>
<body>
    <header>{% block header %}Header{% endblock %}</header>
    <main>{% block content %}{% endblock %}</main>
    <footer>{% block footer %}Footer{% endblock %}</footer>
</body>
</html>

<!-- blog/base.html -->
{% extends 'base.html' %}

{% block title %}Blog - {{ block.super }}{% endblock %}

{% block header %}
    <h1>Blog</h1>
    <nav>
        <a href="{% url 'blog:list' %}">All Posts</a>
        <a href="{% url 'blog:create' %}">Create Post</a>
    </nav>
{% endblock %}

{% block content %}
    <div class="blog-content">
        {% block blog_content %}{% endblock %}
    </div>
{% endblock %}

{% block footer %}
    <p>&copy; {% now "Y" %} Blog</p>
{% endblock %}

<!-- blog/list.html -->
{% extends 'blog/base.html' %}

{% block title %}List - {{ block.super }}{% endblock %}

{% block blog_content %}
    <h2>All Posts</h2>
    <ul>
        {% for post in posts %}
            <li><a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a></li>
        {% endfor %}
    </ul>
{% endblock %}

<!-- blog/detail.html -->
{% extends 'blog/list.html' %}

{% block title %}Detail - {{ block.super }}{% endblock %}

{% block blog_content %}
    <h2>{{ post.title }}</h2>
    <p>{{ post.content }}</p>
    <a href="{% url 'blog:list' %}">Back to List</a>
{% endblock %}
```

---

৫৮.10 Template Inheritance vs Include

৫৮.১০.১ Inheritance

```html
<!-- Base Template -->
{% block content %}
    <p>Base content</p>
{% endblock %}

<!-- Child Template -->
{% extends 'base.html' %}
{% block content %}
    <p>Child content</p>
{% endblock %}
```

৫৮.১০.২ Include

```html
<!-- header.html -->
<header>
    <h1>My Site</h1>
</header>

<!-- main.html -->
{% include 'header.html' %}
<main>
    <p>Main content</p>
</main>
```

৫৮.১০.৩ Inheritance vs Include তুলনা

দিক Inheritance Include
Structure Parent-Child 부분 포함
Override Block Override Variable Passing
Reusability সম্পূর্ণ Structure ছোট অংশ
Use Case Site Layout Header, Footer, Sidebar

---

৫৮.11 Template Inheritance-এর ব্যবহারিক উদাহরণ

৫৮.১১.১ Complete Blog Template Structure

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Blog{% endblock %}</title>
    {% block meta %}{% endblock %}
    <link rel="stylesheet" href="{% static 'css/base.css' %}">
    {% block extra_head %}{% endblock %}
</head>
<body>
    <header>
        {% block header %}
            <h1>My Blog</h1>
            <nav>
                <a href="{% url 'home' %}">Home</a>
                <a href="{% url 'blog:list' %}">Blog</a>
                <a href="{% url 'about' %}">About</a>
            </nav>
        {% endblock %}
    </header>

    <main>
        {% block messages %}
            {% if messages %}
                <div class="messages">
                    {% for message in messages %}
                        <div class="alert">{{ message }}</div>
                    {% endfor %}
                </div>
            {% endif %}
        {% endblock %}

        {% block content %}{% endblock %}
    </main>

    <aside>
        {% block sidebar %}
            <h3>Sidebar</h3>
            <ul>
                <li><a href="#">Link</a></li>
            </ul>
        {% endblock %}
    </aside>

    <footer>
        {% block footer %}
            <p>&copy; {% now "Y" %} My Blog</p>
        {% endblock %}
    </footer>

    <script src="{% static 'js/base.js' %}"></script>
    {% block extra_js %}{% endblock %}
</body>
</html>
```

৫৮.১১.2 Blog List Template

```html
<!-- blog/list.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}Blog Posts - My Blog{% endblock %}

{% block meta %}
    <meta name="description" content="Latest blog posts">
{% endblock %}

{% block extra_head %}
    <link rel="stylesheet" href="{% static 'css/blog.css' %}">
{% endblock %}

{% block header %}
    <h1>Blog Posts</h1>
    <nav>
        <a href="{% url 'home' %}">Home</a>
        <a href="{% url 'blog:list' %}">Blog</a>
        <a href="{% url 'blog:create' %}">Create Post</a>
    </nav>
{% endblock %}

{% block content %}
    <div class="blog-list">
        {% for post in posts %}
            <article>
                <h2><a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a></h2>
                <p class="meta">
                    By {{ post.author }} on {{ post.created_at|date }}
                </p>
                <p>{{ post.excerpt }}</p>
                <a href="{% url 'blog:detail' post.slug %}">Read More</a>
            </article>
        {% empty %}
            <p>No posts yet.</p>
        {% endfor %}
    </div>
{% endblock %}

{% block sidebar %}
    <h3>Categories</h3>
    <ul>
        {% for category in categories %}
            <li><a href="{% url 'blog:category' category.slug %}">{{ category.name }}</a></li>
        {% endfor %}
    </ul>
{% endblock %}

{% block extra_js %}
    <script src="{% static 'js/blog.js' %}"></script>
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· Template Inheritance Base Template থেকে Child Template-এ Structure এবং Content পাস করে
· {% extends %} Child Template-এ Base Template নির্দেশ করে
· {% block %} Overrideযোগ্য Content Block তৈরি করে
· {{ block.super }} Parent Block-এর Content রাখে
· Multiple Blocks একাধিক Block ব্যবহার করা যায়
· Nested Blocks Block-এর ভিতরে Block ব্যবহার করা যায়
· Multiple Level Inheritance একাধিক স্তরে Inheritance সম্ভব
· Inheritance vs Include Inheritance সম্পূর্ণ Structure, Include অংশ

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
{% extends %} ভুলে যাওয়া ব্যবহার করতে হবে
{% block %} {% endblock %} ভুলে যাওয়া দিতে হবে
{{ block.super }} ভুলে যাওয়া Parent Content রাখতে ব্যবহার করুন
Block Name ভুল সঠিক নাম ব্যবহার করুন
extends-এর পর অন্য Content extends সবসময় প্রথম লাইনে

---

💡 পেশাদার টিপস (Professional Tips)

১. Base Template তৈরি করুন: সব পেজের জন্য Base Template ব্যবহার করুন।

2. Multiple Blocks ব্যবহার করুন: Title, Meta, Content, Sidebar আলাদা করুন।
3. {{ block.super }} ব্যবহার করুন: Parent Content রাখতে।
4. {% include %} ব্যবহার করুন: পুনরায় ব্যবহারযোগ্য অংশের জন্য।

---

🏋️ ব্যায়াম (Exercises)

১. একটি Base Template তৈরি করুন।

২. Base Template থেকে Inheritance নেওয়া একটি Child Template তৈরি করুন।

৩. Multiple Blocks ব্যবহার করুন।

৪. {{ block.super }} ব্যবহার করে Parent Content যোগ করুন।

৫. Multiple Level Inheritance তৈরি করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Complete Blog Templates

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Blog{% endblock %}</title>
    {% block meta %}{% endblock %}
    <link rel="stylesheet" href="{% static 'css/base.css' %}">
    {% block extra_head %}{% endblock %}
</head>
<body>
    <header>
        {% block header %}
            <h1>My Blog</h1>
            <nav>
                <a href="{% url 'home' %}">Home</a>
                <a href="{% url 'blog:list' %}">Blog</a>
            </nav>
        {% endblock %}
    </header>
    <main>
        {% block messages %}{% endblock %}
        {% block content %}{% endblock %}
    </main>
    <footer>
        {% block footer %}
            <p>&copy; {% now "Y" %} My Blog</p>
        {% endblock %}
    </footer>
    {% block extra_js %}{% endblock %}
</body>
</html>

<!-- blog/base.html -->
{% extends 'base.html' %}

{% block title %}Blog - {{ block.super }}{% endblock %}

{% block header %}
    <h1>Blog</h1>
    <nav>
        <a href="{% url 'blog:list' %}">All Posts</a>
        <a href="{% url 'blog:create' %}">Create Post</a>
    </nav>
{% endblock %}

{% block content %}
    <div class="blog-content">
        {% block blog_content %}{% endblock %}
    </div>
{% endblock %}

<!-- blog/list.html -->
{% extends 'blog/base.html' %}

{% block title %}List - {{ block.super }}{% endblock %}

{% block blog_content %}
    <h2>All Posts</h2>
    <ul>
        {% for post in posts %}
            <li><a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a></li>
        {% endfor %}
    </ul>
{% endblock %}
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Template Inheritance:

```html
<!-- base.html -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}Skillion{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
    {% block extra_head %}{% endblock %}
</head>
<body>
    <header>
        <nav>
            <div class="logo">
                <a href="{% url 'home' %}">Skillion</a>
            </div>
            <ul>
                <li><a href="{% url 'courses:list' %}">Courses</a></li>
                {% if user.is_authenticated %}
                    <li><a href="{% url 'dashboard' %}">Dashboard</a></li>
                    <li><a href="{% url 'logout' %}">Logout</a></li>
                {% else %}
                    <li><a href="{% url 'login' %}">Login</a></li>
                    <li><a href="{% url 'register' %}">Register</a></li>
                {% endif %}
            </ul>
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

    <script src="{% static 'js/base.js' %}"></script>
    {% block extra_js %}{% endblock %}
</body>
</html>

<!-- courses/base.html -->
{% extends 'base.html' %}

{% block title %}Courses - {{ block.super }}{% endblock %}

{% block content %}
    <div class="course-container">
        {% block course_content %}{% endblock %}
    </div>
{% endblock %}

<!-- courses/list.html -->
{% extends 'courses/base.html' %}

{% block title %}All Courses - {{ block.super }}{% endblock %}

{% block course_content %}
    <h1>All Courses</h1>
    <div class="course-grid">
        {% for course in courses %}
            <div class="course-card">
                <h2><a href="{% url 'courses:detail' course.slug %}">{{ course.title }}</a></h2>
                <p>{{ course.description|truncatewords:20 }}</p>
                <p class="price">${{ course.price }}</p>
            </div>
        {% endfor %}
    </div>
{% endblock %}
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Template Inheritance কী?

উত্তর: Template Inheritance হলো এমন একটি পদ্ধতি যেখানে একটি Template অন্য Template-এর Structure এবং Content উত্তরাধিকারসূত্রে পায়। {% extends %} এবং {% block %} Tag ব্যবহার করে।

---

প্রশ্ন ২: {% extends %} Tag কী করে?

উত্তর: {% extends %} Tag Child Template-এ Base Template নির্দেশ করে। এটি Template Inheritance-এর জন্য প্রয়োজন।

---

প্রশ্ন ৩: {% block %} Tag কী করে?

উত্তর: {% block %} Tag Overrideযোগ্য Content Block তৈরি করে। Child Template-এ এই Block Override করা যায়।

---

প্রশ্ন ৪: {{ block.super }} কী করে?

উত্তর: {{ block.super }} Parent Block-এর Content Child Template-এ যোগ করে। Parent Content রাখতে এবং নতুন Content যোগ করতে সাহায্য করে।

---

প্রশ্ন ৫: Multiple Level Inheritance কী?

উত্তর: Multiple Level Inheritance হলো একাধিক স্তরে Inheritance। যেমন: base.html → blog/base.html → blog/list.html → blog/detail.html।

---

প্রশ্ন ৬: Inheritance এবং Include-এর মধ্যে পার্থক্য কী?

উত্তর: Inheritance সম্পূর্ণ Structure পাস করে (Parent-Child), Include অংশ অন্তর্ভুক্ত করে। Inheritance Block Override করে, Include Variable Passing করে।

---

প্রশ্ন ৭: Template Inheritance-এর সুবিধা কী?

উত্তর: কোড পুনরায় ব্যবহারযোগ্য, সংগঠিত, DRY, এবং রক্ষণাবেক্ষণযোগ্য করে। Site Layout এক জায়গায় রেখে সব পেজে ব্যবহার করা যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 58 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই