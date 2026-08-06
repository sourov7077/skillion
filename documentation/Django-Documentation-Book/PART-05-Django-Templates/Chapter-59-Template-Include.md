অধ্যায় ৫৯: Template Include

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Template Inheritance সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Template Include (টেমপ্লেট ইনক্লুড) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Template Include হলো Django Template System-এর একটি গুরুত্বপূর্ণ ফিচার যা পুনরায় ব্যবহারযোগ্য (Reusable) Template অংশ তৈরি করতে সাহায্য করে। এই অধ্যায়ে আমরা Template Include-এর প্রতিটি দিক, প্রতিটি সিনট্যাক্স, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Template Include কী এবং কেন এটি দরকার
• {% include %} Tag
• Include with Variables
• Include with only
• Include with Context
• Include with Dynamic Template Name
• Include vs Inheritance
• Include-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫৯.১ Template Include কী?

৫৯.১.১ Template Include-এর সংজ্ঞা

Template Include (টেমপ্লেট ইনক্লুড) হলো Django Template System-এর একটি পদ্ধতি যেখানে একটি Template অন্য Template-এর অংশ (Part) অন্তর্ভুক্ত করে। এটি {% include %} Tag ব্যবহার করে।

সহজ ভাষায়: Template Include হলো পাজল (Puzzle) এর মতো—একটি বড় Template-এর ছোট ছোট অংশ আলাদা করে তৈরি করা হয় এবং পরে একসাথে জোড়া দেওয়া হয়।

৫৯.১.2 Template Include-এর সাদৃশ্য (Analogy)

Template Include বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি গাড়ি তৈরি করছেন। গাড়ির বিভিন্ন পার্টস (Parts) আছে—ইঞ্জিন, চাকা, স্টিয়ারিং, সিট ইত্যাদি। প্রতিটি পার্ট আলাদাভাবে তৈরি করা হয় এবং পরে একসাথে জোড়া দেওয়া হয়।

Template Include ঠিক তেমনই—একটি পেজের বিভিন্ন অংশ (Header, Footer, Sidebar) আলাদা Template-এ তৈরি করা হয় এবং পরে প্রধান Template-এ অন্তর্ভুক্ত করা হয়।

৫৯.১.3 Template Include-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
পুনরায় ব্যবহারযোগ্য একবার লিখে বারবার ব্যবহার করা যায়
মডুলার কোড ছোট ছোট অংশে ভাগ করা যায়
সুসংগঠিত প্রতিটি অংশ আলাদা এবং স্বাধীন
নমনীয় Variables দিয়ে কাস্টমাইজ করা যায়
সহজ শিখতে এবং ব্যবহার করতে সহজ

৫৯.১.4 Include vs Inheritance

দিক Include Inheritance
Structure অংশ অন্তর্ভুক্ত সম্পূর্ণ Structure
Override Variable Passing Block Override
Use Case Header, Footer, Sidebar Site Layout
Flexibility বেশি নমনীয় কম নমনীয়

---

৫৯.2 {% include %} Tag

৫৯.২.১ Basic Syntax

```html
<!-- Basic Include -->
{% include 'header.html' %}

<!-- Include with Variables -->
{% include 'sidebar.html' with title="Categories" items=categories %}

<!-- Include with only -->
{% include 'sidebar.html' with title="Categories" only %}

<!-- Include with Dynamic Template Name -->
{% include template_name %}
```

৫৯.২.২ {% include %} Tag-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {% include 'header.html' %}
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
header.html Template অন্তর্ভুক্ত করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
header.html Template-এর Content বর্তমান Template-এ যোগ করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Header অংশ আলাদা করে লিখতে হতো।

───────────
Word 1: {% include
━━━━━━━━━━━━━━━━━
অর্থ: Include শুরু
উদ্দেশ্য: Include Tag শুরু করার জন্য
Grammar: {% include 'template_name.html' %}

───────────
Word 2: 'header.html'
━━━━━━━━━━━━━━━━━━━
অর্থ: Template Name
উদ্দেশ্য: কোন Template অন্তর্ভুক্ত করতে হবে তা নির্ধারণ করে

───────────
Word 3: %}
━━━━━━━━━━━━━━━
অর্থ: Include শেষ
উদ্দেশ্য: Include Tag শেষ করার জন্য

───────────
Line: {% include 'sidebar.html' with title="Categories" items=categories %}
───────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Variables সহ Include করার জন্য।

───────────
Word 1: with
━━━━━━━━━━━━━━━
অর্থ: With
উদ্দেশ্য: Include-এ Variables পাঠানোর জন্য

───────────
Word 2: title="Categories"
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Variable Assignment
উদ্দেশ্য: Include-এ Variable পাঠানোর জন্য

───────────
Word 3: items=categories
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Variable Assignment
উদ্দেশ্য: Include-এ Variable পাঠানোর জন্য

───────────
Line: {% include 'sidebar.html' with title="Categories" only %}
────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শুধু specified Variables সহ Include করার জন্য।

───────────
Word 1: only
━━━━━━━━━━━━━━━
অর্থ: শুধু
উদ্দেশ্য: শুধু specified Variables পাঠানোর জন্য
Grammar: with var1=value1 var2=value2 only

---

৫৯.3 Include with Variables

৫৯.৩.১ Passing Variables to Include

```html
<!-- header.html -->
<header>
    <h1>{{ site_name }}</h1>
    <nav>
        <a href="{% url 'home' %}">Home</a>
        <a href="{% url 'about' %}">About</a>
        <a href="{% url 'contact' %}">Contact</a>
    </nav>
</header>

<!-- sidebar.html -->
<div class="sidebar">
    <h3>{{ title }}</h3>
    <ul>
        {% for item in items %}
            <li><a href="{{ item.url }}">{{ item.name }}</a></li>
        {% endfor %}
    </ul>
</div>

<!-- footer.html -->
<footer>
    <p>&copy; {% now "Y" %} {{ site_name }}</p>
</footer>

<!-- main.html -->
{% include 'header.html' with site_name="My Site" %}

<main>
    <h1>Welcome</h1>
    <p>Main content</p>
</main>

{% include 'sidebar.html' with title="Categories" items=categories %}
{% include 'sidebar.html' with title="Tags" items=tags %}

{% include 'footer.html' with site_name="My Site" %}
```

৫৯.৩.2 Include with Variables উদাহরণ

```html
<!-- card.html -->
<div class="card">
    <div class="card-header">
        <h3>{{ title }}</h3>
    </div>
    <div class="card-body">
        <p>{{ content }}</p>
        {% if button_text and button_url %}
            <a href="{{ button_url }}" class="btn">{{ button_text }}</a>
        {% endif %}
    </div>
</div>

<!-- main.html -->
{% include 'card.html' with title="Welcome" content="This is a welcome message" button_text="Learn More" button_url="/about/" %}

{% include 'card.html' with title="Contact" content="Get in touch with us" button_text="Contact Us" button_url="/contact/" %}

<!-- user_card.html -->
{% include 'card.html' with title=user.name content=user.bio button_text="Profile" button_url=user.get_absolute_url %}
```

৫৯.৩.3 Include with Context Variables

```html
<!-- context.html -->
<div class="context-demo">
    <p>Name: {{ name }}</p>
    <p>Age: {{ age }}</p>
    <p>City: {{ city }}</p>
    <p>Email: {{ email }}</p>
</div>

<!-- main.html -->
{% with name="John" age=25 city="Dhaka" email="john@example.com" %}
    {% include 'context.html' %}
{% endwith %}

<!-- Or with view context -->
{% include 'context.html' with name=user.name age=user.age city=user.city email=user.email %}
```

---

৫৯.4 Include with only

৫৯.৪.১ only Keyword

```html
<!-- sidebar.html -->
<div class="sidebar">
    <h3>{{ title }}</h3>
    <ul>
        {% for item in items %}
            <li><a href="{{ item.url }}">{{ item.name }}</a></li>
        {% endfor %}
    </ul>
    <p>User: {{ user.username }}</p>
    <p>Site: {{ site_name }}</p>
</div>

<!-- main.html -->
<!-- Without only - সব Context Variable পাওয়া যায় -->
{% include 'sidebar.html' with title="Categories" items=categories %}

<!-- With only - শুধু specified Variables পাওয়া যায় -->
{% include 'sidebar.html' with title="Categories" items=categories only %}
<!-- user এবং site_name পাওয়া যাবে না -->

<!-- With only and multiple variables -->
{% include 'sidebar.html' with title="Tags" items=tags site_name="My Site" only %}
```

৫৯.৪.2 only Keyword-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {% include 'sidebar.html' with title="Categories" only %}
────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
শুধু specified Variables Include-এ পাঠানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
title Variable ছাড়া অন্য কোনো Variable Include-এ পাঠায় না।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
সব Context Variable Include-এ পাওয়া যেত।

───────────
Word 1: only
━━━━━━━━━━━━━━━
অর্থ: শুধু
উদ্দেশ্য: শুধু specified Variables পাঠানোর জন্য
Grammar: with var1=value1 var2=value2 only

───────────
Example:

```html
<!-- Without only -->
{% include 'sidebar.html' with title="Categories" items=categories %}
<!-- sidebar.html-এ user, site_name সব পাওয়া যায় -->

<!-- With only -->
{% include 'sidebar.html' with title="Categories" items=categories only %}
<!-- sidebar.html-এ শুধু title এবং items পাওয়া যায় -->
```

---

৫৯.5 Include with Context

৫৯.৫.১ Accessing Parent Context

```html
<!-- parent.html -->
<div class="parent">
    <h1>{{ page_title }}</h1>
    <p>User: {{ user.username }}</p>
    <p>Site: {{ site_name }}</p>
    
    {% include 'child.html' %}
</div>

<!-- child.html -->
<div class="child">
    <p>Parent Title: {{ page_title }}</p>
    <p>User: {{ user.username }}</p>
    <p>Site: {{ site_name }}</p>
    <p>Child Data: {{ child_data }}</p>
</div>

<!-- main.html -->
{% with page_title="Home" site_name="My Site" child_data="Child Content" %}
    {% include 'parent.html' %}
{% endwith %}
```

৫৯.৫.2 Modifying Context in Include

```html
<!-- include_with_context.html -->
{% with user_name=user.get_full_name|default:user.username %}
    <p>Welcome, {{ user_name }}!</p>
    <p>Your email: {{ user.email }}</p>
    <p>Your role: {{ user.role|title }}</p>
{% endwith %}

<!-- main.html -->
{% include 'include_with_context.html' %}

<!-- Or with custom context -->
{% include 'include_with_context.html' with user=current_user %}
```

---

৫৯.6 Include with Dynamic Template Name

৫৯.৬.১ Dynamic Template Name

```html
<!-- main.html -->
{% with template_name="sidebar.html" %}
    {% include template_name %}
{% endwith %}

<!-- Or with variable from context -->
{% include sidebar_template %}

<!-- Or with conditional -->
{% if user.is_authenticated %}
    {% include "user_menu.html" %}
{% else %}
    {% include "guest_menu.html" %}
{% endif %}

<!-- Or with variable in URL -->
{% include request.path|add:".html" %}
```

৫৯.৬.২ Dynamic Template Name উদাহরণ

```python
# views.py
def dynamic_page(request, page_type):
    context = {
        'template_name': f'{page_type}.html',
        'page_data': get_page_data(page_type)
    }
    return render(request, 'main.html', context)
```

```html
<!-- main.html -->
{% include template_name %}

<!-- Or with multiple options -->
{% if template_name %}
    {% include template_name %}
{% else %}
    {% include "default.html" %}
{% endif %}
```

---

৫৯.7 Include vs Inheritance

৫৯.৭.১ When to Use Include

```html
<!-- Use Include for reusable parts -->
{% include 'header.html' %}
{% include 'sidebar.html' %}
{% include 'footer.html' %}

<!-- Use Include for components -->
{% include 'card.html' with title="Title" content="Content" %}
{% include 'button.html' with text="Click Me" url="/action/" %}
```

৫৯.৭.২ When to Use Inheritance

```html
<!-- Use Inheritance for site layout -->
{% extends 'base.html' %}

{% block content %}
    <!-- Page specific content -->
{% endblock %}
```

৫৯.৭.৩ Include vs Inheritance তুলনা

দিক Include Inheritance
Structure অংশ অন্তর্ভুক্ত সম্পূর্ণ Structure
Variables with/only দিয়ে পাঠানো যায় Block Override
Reusability Component Level Layout Level
Use Case Header, Footer, Sidebar, Cards Site Layout

---

৫৯.8 Include-এর ব্যবহারিক উদাহরণ

৫৯.৮.১ Complete Blog with Include

```html
<!-- header.html -->
<header class="site-header">
    <div class="container">
        <div class="logo">
            <a href="{% url 'home' %}">{{ site_name|default:"My Blog" }}</a>
        </div>
        <nav class="main-nav">
            <ul>
                <li><a href="{% url 'home' %}">Home</a></li>
                <li><a href="{% url 'blog:list' %}">Blog</a></li>
                <li><a href="{% url 'about' %}">About</a></li>
                {% if user.is_authenticated %}
                    <li><a href="{% url 'dashboard' %}">Dashboard</a></li>
                    <li><a href="{% url 'logout' %}">Logout</a></li>
                {% else %}
                    <li><a href="{% url 'login' %}">Login</a></li>
                    <li><a href="{% url 'register' %}">Register</a></li>
                {% endif %}
            </ul>
        </nav>
    </div>
</header>

<!-- footer.html -->
<footer class="site-footer">
    <div class="container">
        <p>&copy; {% now "Y" %} {{ site_name|default:"My Blog" }}</p>
        <nav>
            <a href="{% url 'privacy' %}">Privacy</a>
            <a href="{% url 'terms' %}">Terms</a>
            <a href="{% url 'contact' %}">Contact</a>
        </nav>
    </div>
</footer>

<!-- sidebar.html -->
<aside class="sidebar">
    <div class="widget">
        <h3>Categories</h3>
        <ul>
            {% for category in categories %}
                <li><a href="{% url 'blog:category' category.slug %}">{{ category.name }}</a></li>
            {% endfor %}
        </ul>
    </div>
    <div class="widget">
        <h3>Recent Posts</h3>
        <ul>
            {% for post in recent_posts %}
                <li><a href="{% url 'blog:detail' post.slug %}">{{ post.title }}</a></li>
            {% endfor %}
        </ul>
    </div>
    <div class="widget">
        <h3>Tags</h3>
        <div class="tag-cloud">
            {% for tag in tags %}
                <a href="{% url 'blog:tag' tag.slug %}" class="tag">{{ tag.name }}</a>
            {% endfor %}
        </div>
    </div>
</aside>

<!-- card.html -->
<div class="card">
    {% if image %}
        <div class="card-image">
            <img src="{{ image }}" alt="{{ title }}">
        </div>
    {% endif %}
    <div class="card-body">
        <h3>{{ title }}</h3>
        {% if subtitle %}
            <p class="subtitle">{{ subtitle }}</p>
        {% endif %}
        <p>{{ content|truncatewords:20 }}</p>
        {% if button_text and button_url %}
            <a href="{{ button_url }}" class="btn">{{ button_text }}</a>
        {% endif %}
    </div>
</div>

<!-- main.html -->
{% extends 'base.html' %}

{% block content %}
    {% include 'header.html' with site_name="My Blog" %}
    
    <div class="main-content">
        <div class="content-area">
            <h1>Welcome to My Blog</h1>
            
            <div class="cards-grid">
                {% for post in featured_posts %}
                    {% include 'card.html' with 
                        title=post.title 
                        content=post.excerpt 
                        button_text="Read More" 
                        button_url=post.get_absolute_url 
                        image=post.image.url 
                    %}
                {% endfor %}
            </div>
        </div>
        
        {% include 'sidebar.html' with categories=categories recent_posts=recent_posts tags=tags %}
    </div>
    
    {% include 'footer.html' with site_name="My Blog" %}
{% endblock %}
```

৫৯.৮.2 Component Library

```html
<!-- button.html -->
<button class="btn btn-{{ type|default:'primary' }} {{ extra_class }}">
    {{ text }}
    {% if icon %}
        <span class="icon">{{ icon }}</span>
    {% endif %}
</button>

<!-- alert.html -->
<div class="alert alert-{{ type|default:'info' }}" role="alert">
    {% if dismissible %}
        <button type="button" class="close" data-dismiss="alert">&times;</button>
    {% endif %}
    {{ message }}
</div>

<!-- modal.html -->
<div class="modal fade" id="{{ id }}" tabindex="-1" role="dialog">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-header">
                <h5 class="modal-title">{{ title }}</h5>
                <button type="button" class="close" data-dismiss="modal">&times;</button>
            </div>
            <div class="modal-body">
                {{ body }}
            </div>
            <div class="modal-footer">
                {% if cancel_text %}
                    <button type="button" class="btn btn-secondary" data-dismiss="modal">{{ cancel_text }}</button>
                {% endif %}
                {% if confirm_text %}
                    <button type="button" class="btn btn-primary">{{ confirm_text }}</button>
                {% endif %}
            </div>
        </div>
    </div>
</div>

<!-- form_group.html -->
<div class="form-group">
    <label for="{{ id }}">{{ label }}</label>
    <input type="{{ type|default:'text' }}" 
           class="form-control{% if errors %} is-invalid{% endif %}" 
           id="{{ id }}" 
           name="{{ name }}" 
           value="{{ value }}" 
           placeholder="{{ placeholder }}"
           {% if required %}required{% endif %}>
    {% if errors %}
        <div class="invalid-feedback">{{ errors }}</div>
    {% endif %}
    {% if help_text %}
        <small class="form-text text-muted">{{ help_text }}</small>
    {% endif %}
</div>

<!-- main.html -->
<div class="container">
    {% include 'alert.html' with type="success" message="Operation successful!" dismissible=True %}
    
    <form>
        {% include 'form_group.html' with id="name" label="Name" type="text" name="name" placeholder="Enter your name" required=True %}
        {% include 'form_group.html' with id="email" label="Email" type="email" name="email" placeholder="Enter your email" required=True %}
        {% include 'form_group.html' with id="message" label="Message" type="textarea" name="message" placeholder="Enter your message" %}
        
        {% include 'button.html' with text="Submit" type="primary" icon="→" %}
        {% include 'button.html' with text="Cancel" type="secondary" extra_class="ml-2" %}
    </form>
</div>
```

---

───────────

📝 সারাংশ (Summary)

· Template Include অন্য Template-এর অংশ অন্তর্ভুক্ত করে
· {% include %} Tag Include-এর জন্য
· with Variables পাঠানোর জন্য
· only শুধু specified Variables পাঠানোর জন্য
· Dynamic Template Name Variable দিয়ে Template Name নির্ধারণ করা যায়
· Include vs Inheritance Include অংশ, Inheritance সম্পূর্ণ Structure

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Include-এ Variables ভুলে যাওয়া with ব্যবহার করুন
only ভুলে যাওয়া প্রয়োজন হলে only ব্যবহার করুন
Template Name ভুল সঠিক নাম ব্যবহার করুন
Context Variable Access সঠিক Variable ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Components তৈরি করুন: পুনরায় ব্যবহারযোগ্য অংশ Include করুন।

```html
{% include 'card.html' with title="Title" content="Content" %}
```

২. only ব্যবহার করুন: Include-এ Context সীমিত করতে।

```html
{% include 'sidebar.html' with categories=categories only %}
```

৩. Dynamic Include ব্যবহার করুন: Variable দিয়ে Template Name নির্ধারণ করুন।

```html
{% include template_name %}
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি Header Include তৈরি করুন।

২. Include-এ Variables পাঠান।

৩. only Keyword ব্যবহার করুন।

৪. Dynamic Template Name ব্যবহার করুন।

৫. Component Library তৈরি করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Component Library

```html
<!-- components/button.html -->
<button class="btn btn-{{ type|default:'primary' }} {{ extra_class }}">
    {{ text }}
    {% if icon %}
        <span class="icon">{{ icon }}</span>
    {% endif %}
</button>

<!-- components/alert.html -->
<div class="alert alert-{{ type|default:'info' }}">
    {{ message }}
    {% if dismissible %}
        <button type="button" class="close">&times;</button>
    {% endif %}
</div>

<!-- components/card.html -->
<div class="card">
    <div class="card-header">
        {{ title }}
    </div>
    <div class="card-body">
        {{ body }}
    </div>
</div>

<!-- components/form_group.html -->
<div class="form-group">
    <label for="{{ id }}">{{ label }}</label>
    <input type="{{ type|default:'text' }}" 
           class="form-control" 
           id="{{ id }}" 
           name="{{ name }}" 
           value="{{ value }}" 
           placeholder="{{ placeholder }}">
</div>

<!-- main.html -->
<div class="container">
    <h1>Component Library</h1>
    
    <h2>Buttons</h2>
    {% include 'components/button.html' with text="Primary" type="primary" %}
    {% include 'components/button.html' with text="Secondary" type="secondary" %}
    {% include 'components/button.html' with text="Success" type="success" icon="✓" %}
    
    <h2>Alerts</h2>
    {% include 'components/alert.html' with message="Success message" type="success" %}
    {% include 'components/alert.html' with message="Error message" type="danger" dismissible=True %}
    
    <h2>Cards</h2>
    {% include 'components/card.html' with title="Card Title" body="Card body content" %}
    
    <h2>Form</h2>
    <form>
        {% include 'components/form_group.html' with id="name" label="Name" type="text" name="name" placeholder="Enter name" %}
        {% include 'components/form_group.html' with id="email" label="Email" type="email" name="email" placeholder="Enter email" %}
        {% include 'components/button.html' with text="Submit" type="primary" %}
    </form>
</div>
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Template Include:

```html
<!-- includes/header.html -->
<header class="site-header">
    <nav class="navbar navbar-expand-lg navbar-light bg-light">
        <div class="container">
            <a class="navbar-brand" href="{% url 'home' %}">Skillion</a>
            <div class="collapse navbar-collapse">
                <ul class="navbar-nav mr-auto">
                    <li class="nav-item">
                        <a class="nav-link" href="{% url 'courses:list' %}">Courses</a>
                    </li>
                </ul>
                <ul class="navbar-nav">
                    {% if user.is_authenticated %}
                        <li class="nav-item dropdown">
                            <a class="nav-link dropdown-toggle" href="#" id="userDropdown">
                                {{ user.get_full_name|default:user.username }}
                            </a>
                            <div class="dropdown-menu">
                                <a class="dropdown-item" href="{% url 'dashboard' %}">Dashboard</a>
                                <a class="dropdown-item" href="{% url 'profile' %}">Profile</a>
                                <div class="dropdown-divider"></div>
                                <a class="dropdown-item" href="{% url 'logout' %}">Logout</a>
                            </div>
                        </li>
                    {% else %}
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'login' %}">Login</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link" href="{% url 'register' %}">Register</a>
                        </li>
                    {% endif %}
                </ul>
            </div>
        </div>
    </nav>
</header>

<!-- includes/footer.html -->
<footer class="site-footer">
    <div class="container">
        <div class="row">
            <div class="col-md-4">
                <h5>About Skillion</h5>
                <p>Empowering learners worldwide</p>
            </div>
            <div class="col-md-4">
                <h5>Links</h5>
                <ul>
                    <li><a href="{% url 'about' %}">About</a></li>
                    <li><a href="{% url 'contact' %}">Contact</a></li>
                    <li><a href="{% url 'privacy' %}">Privacy</a></li>
                </ul>
            </div>
            <div class="col-md-4">
                <h5>Follow Us</h5>
                <a href="#">Facebook</a>
                <a href="#">Twitter</a>
                <a href="#">LinkedIn</a>
            </div>
        </div>
        <p>&copy; {% now "Y" %} Skillion. All rights reserved.</p>
    </div>
</footer>

<!-- includes/course_card.html -->
<div class="course-card">
    <div class="card">
        <img src="{{ course.image.url }}" class="card-img-top" alt="{{ course.title }}">
        <div class="card-body">
            <h5 class="card-title">{{ course.title }}</h5>
            <p class="card-text">{{ course.description|truncatewords:15 }}</p>
            <div class="course-meta">
                <span class="price">
                    {% if course.price == 0 %}Free{% else %}${{ course.price }}{% endif %}
                </span>
                <span class="rating">★ {{ course.rating }}</span>
            </div>
            <a href="{% url 'courses:detail' course.slug %}" class="btn btn-primary">View Course</a>
        </div>
    </div>
</div>

<!-- courses/list.html -->
{% extends 'base.html' %}

{% block content %}
    {% include 'includes/header.html' %}
    
    <div class="container mt-4">
        <h1>All Courses</h1>
        <div class="row">
            {% for course in courses %}
                <div class="col-md-4">
                    {% include 'includes/course_card.html' with course=course %}
                </div>
            {% endfor %}
        </div>
    </div>
    
    {% include 'includes/footer.html' %}
{% endblock %}
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Template Include কী?

উত্তর: Template Include হলো Django Template System-এর একটি পদ্ধতি যেখানে একটি Template অন্য Template-এর অংশ অন্তর্ভুক্ত করে। {% include %} Tag ব্যবহার করে।

---

প্রশ্ন ২: {% include %} Tag কী করে?

উত্তর: {% include %} Tag অন্য Template-এর Content বর্তমান Template-এ অন্তর্ভুক্ত করে। Header, Footer, Sidebar ইত্যাদি পুনরায় ব্যবহার করতে সাহায্য করে।

---

প্রশ্ন ৩: Include-এ Variables কীভাবে পাঠাবেন?

উত্তর: with Keyword ব্যবহার করে Variables পাঠানো যায়। যেমন: {% include 'file.html' with var1=value1 var2=value2 %}।

---

প্রশ্ন ৪: only Keyword কী করে?

উত্তর: only Keyword শুধু specified Variables Include-এ পাঠায়। Parent Context-এর অন্যান্য Variables পাওয়া যায় না।

---

প্রশ্ন ৫: Include এবং Inheritance-এর মধ্যে পার্থক্য কী?

উত্তর: Include অংশ অন্তর্ভুক্ত করে (Header, Footer), Inheritance সম্পূর্ণ Structure পাস করে (Base Template)। Include Component Level, Inheritance Layout Level।

---

প্রশ্ন ৬: Dynamic Template Name কী?

উত্তর: Dynamic Template Name হলো Variable দিয়ে Template Name নির্ধারণ করা। যেমন: {% include template_name %}।

---

প্রশ্ন ৭: Include-এর সুবিধা কী?

উত্তর: কোড পুনরায় ব্যবহারযোগ্য, মডুলার, সুসংগঠিত, এবং নমনীয় করে। Component Library তৈরি করতে সাহায্য করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 59 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই