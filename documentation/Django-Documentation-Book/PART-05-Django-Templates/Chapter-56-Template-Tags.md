অধ্যায় ৫৬: Template Tags

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Template Variables সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Template Tags (টেমপ্লেট ট্যাগ) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Template Tags হলো Django Template Language-এর সবচেয়ে গুরুত্বপূর্ণ এবং শক্তিশালী অংশ। এগুলি Template-এ লজিক (Logic) যোগ করে—Condition, Loop, Inheritance, Inclusion, URL Generation ইত্যাদি। এই অধ্যায়ে আমরা প্রতিটি Built-in Template Tag-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Template Tag কী এবং কেন এটি দরকার
• Tag Syntax
• Control Tags (if, for, ifchanged)
• Inheritance Tags (extends, block)
• Inclusion Tags (include)
• URL Tags (url)
• Static Tags (static)
• CSRF Tag (csrf_token)
• Cycle Tag
• Firstof Tag
• Spaceless Tag
• With Tag
• Now Tag
• Lorem Tag
• regroup Tag
• widthratio Tag
• Load Tag
• Custom Tags
• Template Tags-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫৬.১ Template Tag কী?

৫৬.১.১ Template Tag-এর সংজ্ঞা

Template Tag (টেমপ্লেট ট্যাগ) হলো Django Template Language-এর একটি বিশেষ সিনট্যাক্স যা Template-এ লজিক (Logic) এবং কন্ট্রোল (Control) যোগ করে। Tag গুলো {% %} দিয়ে লেখা হয়।

সহজ ভাষায়: Template Tag হলো HTML-এর কমান্ড (Command) যা Template-এ Condition, Loop, Inheritance, Inclusion ইত্যাদি যোগ করে।

৫৬.১.2 Template Tag-এর সাদৃশ্য (Analogy)

Template Tag বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি রান্নার রেসিপি লিখছেন। রেসিপিতে কিছু নির্দেশনা আছে—"যদি ডিম থাকে, তাহলে যোগ করো", "প্রতিটি সবজির জন্য এই কাজ করো", "বাকি অংশ পরে যোগ করো" ইত্যাদি।

Template Tag ঠিক তেমনই—এটি Template-এ নির্দেশনা যোগ করে।

৫৬.১.3 Template Tag-এর প্রকারভেদ

```
Template Tags
│
├── Control Tags
│   ├── if, elif, else
│   ├── for, empty
│   └── ifchanged
│
├── Inheritance Tags
│   ├── extends
│   └── block
│
├── Inclusion Tags
│   └── include
│
├── URL Tags
│   └── url
│
├── Static Tags
│   └── static
│
├── CSRF Tag
│   └── csrf_token
│
├── Variable Tags
│   ├── with
│   ├── cycle
│   └── firstof
│
├── Formatting Tags
│   ├── spaceless
│   ├── now
│   ├── lorem
│   └── widthratio
│
├── Grouping Tags
│   └── regroup
│
└── Custom Tags
    └── load
```

---

৫৬.2 Tag Syntax

৫৬.২.১ Basic Syntax

```html
<!-- Simple Tag -->
{% tag %}

<!-- Tag with Arguments -->
{% tag argument %}

<!-- Tag with Multiple Arguments -->
{% tag arg1 arg2 arg3 %}

<!-- Tag with Content -->
{% tag %} ... {% endtag %}

<!-- Tag with Variables -->
{% tag variable %}
{% tag object.attribute %}
{% tag "string" %}
{% tag 123 %}
```

৫৬.২.2 Tag Syntax-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {% tag %}
────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Template-এ Logic বা Control যোগ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Tag-এর কাজ সম্পাদন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Template-এ Logic যোগ করা যেত না।

───────────
Word 1: {%
━━━━━━━━━━━━━━━
অর্থ: Tag শুরু
উদ্দেশ্য: Tag শুরু করার জন্য
Grammar: {% tag %}

───────────
Word 2: tag
━━━━━━━━━━━━━
অর্থ: Tag Name
উদ্দেশ্য: কোন Tag ব্যবহার করতে হবে তা নির্ধারণ করে

───────────
Word 3: %}
━━━━━━━━━━━━━━━
অর্থ: Tag শেষ
উদ্দেশ্য: Tag শেষ করার জন্য

───────────
Line: {% tag argument %}
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Argument সহ Tag ব্যবহার করার জন্য।

───────────
Word 1: argument
━━━━━━━━━━━━━━━━━
অর্থ: Tag Argument
উদ্দেশ্য: Tag-এ ডেটা পাঠানোর জন্য

───────────
Line: {% tag %} ... {% endtag %}
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Content সহ Tag ব্যবহার করার জন্য।

───────────
Word 1: endtag
━━━━━━━━━━━━━━━
অর্থ: Tag শেষ
উদ্দেশ্য: Tag শেষ করার জন্য

---

৫৬.3 Control Tags

৫৬.৩.১ if Tag

Syntax

```html
{% if condition %}
    <!-- True হলে এই কোড -->
{% elif condition2 %}
    <!-- condition False এবং condition2 True হলে -->
{% else %}
    <!-- সব False হলে -->
{% endif %}
```

Operators

Operator বিবরণ উদাহরণ
== সমান {% if x == 5 %}
!= অসমান {% if x != 5 %}
< ছোট {% if x < 5 %}
> বড় {% if x > 5 %}
<= ছোট বা সমান {% if x <= 5 %}
>= বড় বা সমান {% if x >= 5 %}
and এবং {% if x > 5 and y < 10 %}
or অথবা {% if x > 5 or y < 10 %}
not না {% if not x > 5 %}
in মধ্যে {% if x in list %}
not in মধ্যে নয় {% if x not in list %}
is একই {% if x is None %}
is not একই নয় {% if x is not None %}

if Tag উদাহরণ

```html
<!-- Basic if -->
{% if user.is_authenticated %}
    <p>Welcome, {{ user.username }}!</p>
{% endif %}

<!-- if-else -->
{% if user.is_authenticated %}
    <p>Welcome, {{ user.username }}!</p>
{% else %}
    <p>Please <a href="{% url 'login' %}">login</a>.</p>
{% endif %}

<!-- if-elif-else -->
{% if user.is_staff %}
    <a href="{% url 'admin:index' %}">Admin Panel</a>
{% elif user.is_teacher %}
    <a href="{% url 'teacher_dashboard' %}">Teacher Dashboard</a>
{% elif user.is_student %}
    <a href="{% url 'student_dashboard' %}">Student Dashboard</a>
{% else %}
    <a href="{% url 'home' %}">Home</a>
{% endif %}

<!-- Multiple conditions -->
{% if user.is_authenticated and user.is_staff %}
    <p>Welcome, Admin!</p>
{% endif %}

<!-- in operator -->
{% if user.role in 'admin,teacher' %}
    <p>You have special permissions.</p>
{% endif %}

<!-- not in operator -->
{% if user.role not in 'guest,visitor' %}
    <p>You are a registered user.</p>
{% endif %}

<!-- is operator -->
{% if user is None %}
    <p>No user found.</p>
{% endif %}

<!-- is not operator -->
{% if user is not None %}
    <p>User: {{ user.username }}</p>
{% endif %}

<!-- Nested if -->
{% if user.is_authenticated %}
    {% if user.is_staff %}
        <p>Admin</p>
    {% else %}
        <p>User</p>
    {% endif %}
{% else %}
    <p>Guest</p>
{% endif %}
```

৫৬.৩.2 for Tag

Syntax

```html
{% for variable in iterable %}
    <!-- প্রতিটি আইটেমের জন্য -->
{% empty %}
    <!-- খালি হলে -->
{% endfor %}
```

for Loop Variables

Variable বিবরণ
forloop.counter বর্তমান Iteration (১ থেকে শুরু)
forloop.counter0 বর্তমান Iteration (০ থেকে শুরু)
forloop.revcounter উল্টো Iteration (শেষ থেকে শুরু)
forloop.revcounter0 উল্টো Iteration (শেষ থেকে ০)
forloop.first প্রথম Iteration কিনা
forloop.last শেষ Iteration কিনা
forloop.parentloop Parent Loop-এর Object

for Tag উদাহরণ

```html
<!-- Basic for -->
<ul>
    {% for post in posts %}
        <li>{{ post.title }}</li>
    {% endfor %}
</ul>

<!-- for with empty -->
<ul>
    {% for post in posts %}
        <li>{{ post.title }}</li>
    {% empty %}
        <li>No posts found.</li>
    {% endfor %}
</ul>

<!-- for with counter -->
<ul>
    {% for post in posts %}
        <li>{{ forloop.counter }}. {{ post.title }}</li>
    {% endfor %}
</ul>

<!-- for with first and last -->
<ul>
    {% for post in posts %}
        <li class="{% if forloop.first %}first{% endif %} {% if forloop.last %}last{% endif %}">
            {{ post.title }}
        </li>
    {% endfor %}
</ul>

<!-- for with revcounter -->
<ul>
    {% for post in posts %}
        <li>{{ forloop.revcounter }}. {{ post.title }}</li>
    {% endfor %}
</ul>

<!-- Nested for -->
<table>
    {% for row in matrix %}
        <tr>
            {% for cell in row %}
                <td>{{ cell }}</td>
            {% endfor %}
        </tr>
    {% endfor %}
</table>

<!-- for with parentloop -->
{% for category in categories %}
    <h2>{{ category.name }}</h2>
    <ul>
        {% for post in category.posts.all %}
            <li>{{ forloop.parentloop.counter }}.{{ forloop.counter }} {{ post.title }}</li>
        {% endfor %}
    </ul>
{% endfor %}

<!-- for with dictsort -->
{% for post in posts|dictsort:"created_at" %}
    <p>{{ post.title }}</p>
{% endfor %}

<!-- for with dictsortreversed -->
{% for post in posts|dictsortreversed:"created_at" %}
    <p>{{ post.title }}</p>
{% endfor %}

<!-- for with regroup -->
{% regroup posts by category as category_list %}
{% for category in category_list %}
    <h2>{{ category.grouper }}</h2>
    <ul>
        {% for post in category.list %}
            <li>{{ post.title }}</li>
        {% endfor %}
    </ul>
{% endfor %}

<!-- for with slice -->
{% for post in posts|slice:":5" %}
    <p>{{ post.title }}</p>
{% endfor %}
```

৫৬.৩.3 ifchanged Tag

```html
<!-- ifchanged - Check if value changed -->
{% for post in posts %}
    {% ifchanged post.category %}
        <h2>{{ post.category.name }}</h2>
    {% endifchanged %}
    <p>{{ post.title }}</p>
{% endfor %}

<!-- ifchanged with multiple values -->
{% for item in items %}
    {% ifchanged item.date item.category %}
        <h3>{{ item.date }} - {{ item.category }}</h3>
    {% endifchanged %}
    <p>{{ item.name }}</p>
{% endfor %}

<!-- ifchanged with else -->
{% for item in items %}
    {% ifchanged item.category %}
        <h2>{{ item.category }}</h2>
    {% else %}
        <p>Same category</p>
    {% endifchanged %}
    <p>{{ item.name }}</p>
{% endfor %}
```

---

৫৬.4 Inheritance Tags

৫৬.৪.১ extends Tag

```html
<!-- Base Template (base.html) -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Site{% endblock %}</title>
</head>
<body>
    <header>
        <h1>My Site</h1>
    </header>
    <main>
        {% block content %}{% endblock %}
    </main>
    <footer>
        <p>&copy; 2024 My Site</p>
    </footer>
</body>
</html>

<!-- Child Template (home.html) -->
{% extends 'base.html' %}

{% block title %}Home - My Site{% endblock %}

{% block content %}
    <h2>Welcome to My Site</h2>
    <p>This is the home page.</p>
{% endblock %}
```

৫৬.৪.2 block Tag

```html
<!-- Multiple Blocks -->
{% block title %}Default Title{% endblock %}
{% block meta %}Default Meta{% endblock %}
{% block content %}Default Content{% endblock %}
{% block extra_js %}{% endblock %}

<!-- Override Blocks -->
{% extends 'base.html' %}

{% block title %}Custom Title{% endblock %}

{% block meta %}
    <meta name="description" content="Custom description">
{% endblock %}

{% block content %}
    <p>Custom content</p>
{% endblock %}

{% block extra_js %}
    <script src="custom.js"></script>
{% endblock %}

<!-- super Block -->
{% block title %}
    {{ block.super }} - Custom
{% endblock %}

<!-- Nested Blocks -->
{% block content %}
    <div class="container">
        {% block inner_content %}
            <p>Default inner content</p>
        {% endblock %}
    </div>
{% endblock %}
```

---

৫৬.5 Inclusion Tags

৫৬.৫.১ include Tag

```html
<!-- Basic Include -->
{% include 'header.html' %}

<!-- Include with Variables -->
{% include 'sidebar.html' with title="Categories" items=categories %}

<!-- Include with only -->
{% include 'sidebar.html' with title="Categories" items=categories only %}

<!-- Include Multiple -->
{% include 'header.html' %}
{% include 'content.html' %}
{% include 'footer.html' %}

<!-- Include with if -->
{% if user.is_authenticated %}
    {% include 'user_menu.html' %}
{% else %}
    {% include 'guest_menu.html' %}
{% endif %}
```

৫৬.৫.2 include Tag উদাহরণ

```html
<!-- header.html -->
<header>
    <h1>{{ site_name }}</h1>
    <nav>
        <a href="{% url 'home' %}">Home</a>
        <a href="{% url 'about' %}">About</a>
    </nav>
</header>

<!-- sidebar.html -->
<div class="sidebar">
    <h3>{{ title }}</h3>
    <ul>
        {% for item in items %}
            <li>{{ item.name }}</li>
        {% endfor %}
    </ul>
</div>

<!-- footer.html -->
<footer>
    <p>&copy; {% now "Y" %} {{ site_name }}</p>
</footer>

<!-- main.html -->
{% extends 'base.html' %}

{% block content %}
    {% include 'header.html' %}
    
    <main>
        <div class="content">
            {% block inner_content %}{% endblock %}
        </div>
        {% include 'sidebar.html' with title="Categories" items=categories %}
    </main>
    
    {% include 'footer.html' %}
{% endblock %}
```

---

৫৬.6 URL Tags

৫৬.৬.১ url Tag

```html
<!-- Basic URL -->
<a href="{% url 'home' %}">Home</a>

<!-- URL with Parameters -->
<a href="{% url 'post_detail' post.id %}">Read More</a>
<a href="{% url 'post_detail' slug=post.slug %}">Read More</a>

<!-- URL with Namespace -->
<a href="{% url 'blog:post_detail' post.id %}">Read More</a>

<!-- URL with Multiple Parameters -->
<a href="{% url 'archive' year=2024 month=1 %}">Archive</a>

<!-- URL in Variable -->
{% url 'post_detail' post.id as post_url %}
<a href="{{ post_url }}">Read More</a>

<!-- URL with Current Path -->
<a href="{% url 'home' %}?next={{ request.path }}">Home</a>
```

৫৬.৬.2 url Tag-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {% url 'home' %}
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Name থেকে URL তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
home নামের URL-এর পাথ তৈরি করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
URL হার্ডকোড করতে হতো।

───────────
Word 1: url
━━━━━━━━━━━━━━
অর্থ: URL Tag
উদ্দেশ্য: URL তৈরি করার জন্য

───────────
Word 2: 'home'
━━━━━━━━━━━━━━━
অর্থ: URL Name
উদ্দেশ্য: কোন URL তৈরি করতে হবে তা নির্ধারণ করে

───────────
Line: {% url 'post_detail' post.id %}
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameter সহ URL তৈরি করার জন্য।

───────────
Word 1: post.id
━━━━━━━━━━━━━━━━
অর্থ: URL Parameter
উদ্দেশ্য: URL-এ Parameter পাঠানোর জন্য

───────────
Line: {% url 'post_detail' slug=post.slug %}
─────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Keyword Argument সহ URL তৈরি করার জন্য।

───────────
Word 1: slug=post.slug
━━━━━━━━━━━━━━━━━━━
অর্থ: Keyword Argument
উদ্দেশ্য: Named Parameter পাঠানোর জন্য

───────────
Line: {% url 'blog:post_detail' post.id %}
───────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Namespace সহ URL তৈরি করার জন্য।

───────────
Word 1: blog:post_detail
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Namespaced URL
উদ্দেশ্য: blog App-এর post_detail URL নির্দেশ করে

───────────
Line: {% url 'post_detail' post.id as post_url %}
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
URL Variable-এ সংরক্ষণ করার জন্য।

───────────
Word 1: as post_url
━━━━━━━━━━━━━━━━━━━
অর্থ: Variable Assignment
উদ্দেশ্য: URL Variable-এ সংরক্ষণ করার জন্য

---

৫৬.7 Static Tags

৫৬.৭.১ static Tag

```html
<!-- Load static -->
{% load static %}

<!-- Static URL -->
<img src="{% static 'images/logo.png' %}" alt="Logo">
<link rel="stylesheet" href="{% static 'css/style.css' %}">
<script src="{% static 'js/script.js' %}"></script>

<!-- Static in Variable -->
{% static 'images/logo.png' as logo_url %}
<img src="{{ logo_url }}" alt="Logo">

<!-- Static with Subdirectories -->
<img src="{% static 'images/products/product1.jpg' %}" alt="Product">
<img src="{% static 'images/users/avatar.jpg' %}" alt="Avatar">

<!-- Static with Versioning -->
<link rel="stylesheet" href="{% static 'css/style.css' %}?v=1.0">
<script src="{% static 'js/script.js' %}?v=1.0"></script>
```

---

৫৬.8 CSRF Tag

৫৬.৮.১ csrf_token Tag

```html
<!-- CSRF Token -->
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Submit</button>
</form>

<!-- CSRF Token with AJAX -->
<form method="post" id="ajax-form">
    {% csrf_token %}
    <input type="text" name="data">
    <button type="submit">Submit</button>
</form>

<script>
    document.getElementById('ajax-form').addEventListener('submit', function(e) {
        e.preventDefault();
        var csrf = document.querySelector('[name=csrfmiddlewaretoken]').value;
        // AJAX request with CSRF token
    });
</script>
```

---

৫৬.9 Variable Tags

৫৬.৯.১ with Tag

```html
<!-- Single Variable -->
{% with total=items|length %}
    <p>Total: {{ total }}</p>
{% endwith %}

<!-- Multiple Variables -->
{% with name=user.name age=user.age %}
    <p>{{ name }} is {{ age }} years old</p>
{% endwith %}

<!-- Filter Result -->
{% with posts|length as total %}
    <p>{{ total }} posts found</p>
{% endwith %}

<!-- Complex Expression -->
{% with user.get_full_name|default:user.username as display_name %}
    <p>Welcome, {{ display_name }}!</p>
{% endwith %}

<!-- Nested with -->
{% with category=post.category %}
    <h2>{{ category.name }}</h2>
    {% with posts=category.posts.all %}
        <ul>
            {% for post in posts %}
                <li>{{ post.title }}</li>
            {% endfor %}
        </ul>
    {% endwith %}
{% endwith %}
```

৫৬.৯.2 cycle Tag

```html
<!-- Basic Cycle -->
{% for item in items %}
    <tr class="{% cycle 'row1' 'row2' 'row3' %}">
        <td>{{ item.name }}</td>
    </tr>
{% endfor %}

<!-- Cycle with Variable -->
{% for item in items %}
    <div class="{% cycle 'even' 'odd' as row_class %}">
        <p>{{ row_class }}: {{ item.name }}</p>
    </div>
{% endfor %}

<!-- Cycle with Reset -->
{% for item in items %}
    <div class="{% cycle 'even' 'odd' as row_class %}">
        <p>{{ row_class }}: {{ item.name }}</p>
    </div>
    {% if forloop.counter|divisibleby:3 %}
        {% cycle row_class %}
    {% endif %}
{% endfor %}

<!-- Cycle with Silent -->
{% for item in items %}
    <div class="{% cycle 'even' 'odd' %}">
        <p>{{ item.name }}</p>
    </div>
{% endfor %}
```

৫৬.৯.3 firstof Tag

```html
<!-- Basic firstof -->
<p>{% firstof var1 var2 var3 "Default" %}</p>

<!-- Equivalent to -->
{% if var1 %}
    {{ var1 }}
{% elif var2 %}
    {{ var2 }}
{% elif var3 %}
    {{ var3 }}
{% else %}
    Default
{% endif %}

<!-- firstof with Assignment -->
{% firstof var1 var2 var3 as first %}
<p>{{ first }}</p>

<!-- firstof with Filters -->
<p>{% firstof var1|default:"N/A" var2|default:"N/A" %}</p>
```

---

৫৬.10 Formatting Tags

৫৬.১০.১ spaceless Tag

```html
<!-- Remove whitespace between HTML tags -->
{% spaceless %}
    <div>
        <p>Hello</p>
        <p>World</p>
    </div>
{% endspaceless %}
<!-- Output: <div><p>Hello</p><p>World</p></div> -->

<!-- spaceless with content -->
{% spaceless %}
    <h1>
        {{ title }}
    </h1>
    <p>
        {{ content }}
    </p>
{% endspaceless %}
```

৫৬.১০.২ now Tag

```html
<!-- Current date/time -->
<p>Current: {% now "Y-m-d H:i:s" %}</p>
<p>Date: {% now "F d, Y" %}</p>
<p>Time: {% now "H:i" %}</p>
<p>Year: {% now "Y" %}</p>

<!-- In variable -->
{% now "Y-m-d" as current_date %}
<p>Today: {{ current_date }}</p>

<!-- Different Formats -->
<p>{% now "Y" %}</p>        <!-- 2024 -->
<p>{% now "m" %}</p>        <!-- 01 -->
<p>{% now "d" %}</p>        <!-- 01 -->
<p>{% now "F" %}</p>        <!-- January -->
<p>{% now "M" %}</p>        <!-- Jan -->
<p>{% now "D" %}</p>        <!-- Mon -->
<p>{% now "l" %}</p>        <!-- Monday -->
<p>{% now "H" %}</p>        <!-- 10 -->
<p>{% now "i" %}</p>        <!-- 30 -->
<p>{% now "s" %}</p>        <!-- 00 -->
<p>{% now "a" %}</p>        <!-- a.m. -->
<p>{% now "A" %}</p>        <!-- AM -->
```

৫৬.১০.৩ lorem Tag

```html
<!-- Generate lorem ipsum -->
{% lorem %}                    <!-- 1 paragraph -->
{% lorem 3 p %}                <!-- 3 paragraphs -->
{% lorem 2 w %}                <!-- 2 words -->
{% lorem 1 b %}                <!-- 1 sentence -->

<!-- Example -->
<div class="lorem">
    <h2>Lorem Ipsum</h2>
    {% lorem 2 p %}
</div>
```

৫৬.১০.৪ widthratio Tag

```html
<!-- Calculate ratio -->
{% widthratio value max_value 100 %}
<!-- (value / max_value) * 100 -->

<!-- Progress bar -->
<div class="progress">
    <div class="bar" style="width: {% widthratio progress total 100 %}%">
        {{ progress }}%
    </div>
</div>

<!-- With calculation -->
{% widthratio value 1 2 %}     <!-- value * 2 -->

<!-- Example -->
{% with value=25 max=100 %}
    <p>{% widthratio value max 100 %}%</p>
{% endwith %}
```

---

৫৬.11 Grouping Tags

৫৬.১১.১ regroup Tag

```html
<!-- Group posts by category -->
{% regroup posts by category as category_list %}
{% for category in category_list %}
    <h2>{{ category.grouper.name }}</h2>
    <ul>
        {% for post in category.list %}
            <li>{{ post.title }}</li>
        {% endfor %}
    </ul>
{% endfor %}

<!-- Group by date -->
{% regroup posts by created_at|date:"Y-m-d" as date_list %}
{% for date in date_list %}
    <h3>{{ date.grouper }}</h3>
    <ul>
        {% for post in date.list %}
            <li>{{ post.title }}</li>
        {% endfor %}
    </ul>
{% endfor %}

<!-- Group with sorting -->
{% regroup posts|dictsort:"category" by category as category_list %}
{% for category in category_list %}
    <h2>{{ category.grouper.name }}</h2>
    <ul>
        {% for post in category.list %}
            <li>{{ post.title }}</li>
        {% endfor %}
    </ul>
{% endfor %}
```

---

৫৬.12 Custom Tags

৫৬.১২.১ Simple Tag

```python
# templatetags/custom_tags.py
from django import template

register = template.Library()

@register.simple_tag
def current_time(format_string):
    import datetime
    return datetime.datetime.now().strftime(format_string)

@register.simple_tag
def multiply(a, b):
    return a * b

@register.simple_tag(takes_context=True)
def get_user_name(context):
    request = context.get('request')
    if request and request.user.is_authenticated:
        return request.user.get_full_name()
    return 'Guest'

# Template
{% load custom_tags %}
<p>{% current_time "Y-m-d H:i:s" %}</p>
<p>{% multiply 5 3 %}</p>
<p>{% get_user_name %}</p>
```

৫৬.১২.২ Inclusion Tag

```python
# templatetags/custom_tags.py
from django import template

register = template.Library()

@register.inclusion_tag('tags/sidebar.html')
def show_sidebar(categories, title="Categories"):
    return {
        'categories': categories,
        'title': title
    }

@register.inclusion_tag('tags/pagination.html', takes_context=True)
def show_pagination(context):
    return {
        'page_obj': context.get('page_obj'),
        'paginator': context.get('paginator'),
        'request': context.get('request')
    }

# Template
{% load custom_tags %}
{% show_sidebar categories %}
{% show_sidebar categories "Tags" %}
{% show_pagination %}
```

৫৬.১২.৩ Assignment Tag

```python
# templatetags/custom_tags.py
from django import template

register = template.Library()

@register.simple_tag
def get_total_posts():
    from myapp.models import Post
    return Post.objects.count()

@register.simple_tag
def get_user_count():
    from django.contrib.auth.models import User
    return User.objects.count()

# Template
{% load custom_tags %}
{% get_total_posts as total_posts %}
<p>Total Posts: {{ total_posts }}</p>

{% get_user_count as user_count %}
<p>Total Users: {{ user_count }}</p>
```

---

৫৬.13 Template Tags-এর ব্যবহারিক উদাহরণ

৫৬.১৩.১ Complete Blog Template

```html
<!-- blog/list.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}Blog - {{ block.super }}{% endblock %}

{% block content %}
    <div class="blog-page">
        <header class="blog-header">
            <h1>Blog</h1>
            <p class="subtitle">Latest posts from our team</p>
        </header>

        {% if messages %}
            <div class="messages">
                {% for message in messages %}
                    <div class="alert alert-{{ message.tags }}">
                        {{ message }}
                    </div>
                {% endfor %}
            </div>
        {% endif %}

        <div class="blog-grid">
            {% for post in posts %}
                <article class="post-card {% cycle 'first' 'second' 'third' %}">
                    {% if post.image %}
                        <img src="{{ post.image.url }}" alt="{{ post.title }}" class="post-image">
                    {% endif %}
                    
                    <div class="post-content">
                        <h2>
                            <a href="{% url 'blog:post_detail' post.slug %}">
                                {{ post.title }}
                            </a>
                        </h2>
                        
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
                        </div>
                        
                        <p class="excerpt">
                            {{ post.content|striptags|truncatewords:30 }}
                        </p>
                        
                        <div class="post-footer">
                            <a href="{% url 'blog:post_detail' post.slug %}" class="read-more">
                                Read More &rarr;
                            </a>
                            {% if post.tags.all %}
                                <div class="tags">
                                    {% for tag in post.tags.all %}
                                        <a href="{% url 'blog:tag' tag.slug %}" class="tag">
                                            #{{ tag.name }}
                                        </a>
                                    {% endfor %}
                                </div>
                            {% endif %}
                        </div>
                    </div>
                </article>
                {% if forloop.counter|divisibleby:3 and not forloop.last %}
                    <div class="clearfix"></div>
                {% endif %}
            {% empty %}
                <div class="empty-state">
                    <p>No posts found.</p>
                </div>
            {% endfor %}
        </div>

        {% if is_paginated %}
            <nav class="pagination">
                <ul>
                    {% if page_obj.has_previous %}
                        <li>
                            <a href="?page=1">&laquo; First</a>
                        </li>
                        <li>
                            <a href="?page={{ page_obj.previous_page_number }}">Previous</a>
                        </li>
                    {% endif %}

                    <li class="current">
                        Page {{ page_obj.number }} of {{ paginator.num_pages }}
                    </li>

                    {% if page_obj.has_next %}
                        <li>
                            <a href="?page={{ page_obj.next_page_number }}">Next</a>
                        </li>
                        <li>
                            <a href="?page={{ paginator.num_pages }}">Last &raquo;</a>
                        </li>
                    {% endif %}
                </ul>
            </nav>
        {% endif %}
    </div>
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· Template Tags Template-এ Logic যোগ করে
· if Tag Condition চেক করে
· for Tag Loop চালায়
· extends Tag Template Inheritance নেয়
· block Tag Content Block তৈরি করে
· include Tag অন্য Template অন্তর্ভুক্ত করে
· url Tag URL তৈরি করে
· static Tag Static URL তৈরি করে
· csrf_token CSRF Protection যোগ করে
· with Tag Variable অ্যাসাইন করে
· cycle Tag Value Cycle করে
· firstof Tag First Non-empty Value রিটার্ন করে
· now Tag Current Date/Time দেখায়
· regroup Tag Group করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Tag-এ স্পেস {% tag %}
endif ভুলে যাওয়া {% endif %}
endfor ভুলে যাওয়া {% endfor %}
endblock ভুলে যাওয়া {% endblock %}
{% load %} ভুলে যাওয়া Custom Tag-এর জন্য প্রয়োজন

---

💡 পেশাদার টিপস (Professional Tips)

১. {% url %} ব্যবহার করুন: URL হার্ডকোড এড়াতে।

```html
<a href="{% url 'home' %}">Home</a>
```

২. {% with %} ব্যবহার করুন: Complex Expression সরল করতে।

```html
{% with user.get_full_name|default:user.username as name %}
    <p>{{ name }}</p>
{% endwith %}
```

৩. {% firstof %} ব্যবহার করুন: Multiple Fallback-এর জন্য।

```html
<p>{% firstof user.name user.email "Guest" %}</p>
```

---

🏋️ ব্যায়াম (Exercises)

১. {% if %} ব্যবহার করে Authentication Check করুন।

২. {% for %} ব্যবহার করে Post List দেখান।

৩. {% extends %} এবং {% block %} ব্যবহার করুন।

৪. {% url %} ব্যবহার করে URL তৈরি করুন।

৫. {% cycle %} ব্যবহার করে Row Class পরিবর্তন করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Tag Demo

```html
<!-- tag_demo.html -->
{% extends 'base.html' %}
{% load static %}

{% block content %}
    <div class="tag-demo">
        <h1>Template Tag Demo</h1>
        
        <section class="if-demo">
            <h2>if Tag</h2>
            {% if user.is_authenticated %}
                <p>Welcome, {{ user.username }}!</p>
            {% else %}
                <p>Please login.</p>
            {% endif %}
        </section>
        
        <section class="for-demo">
            <h2>for Tag</h2>
            <ul>
                {% for item in items %}
                    <li>{{ forloop.counter }}. {{ item }}</li>
                {% empty %}
                    <li>No items</li>
                {% endfor %}
            </ul>
        </section>
        
        <section class="url-demo">
            <h2>url Tag</h2>
            <a href="{% url 'home' %}">Home</a>
            <a href="{% url 'about' %}">About</a>
        </section>
        
        <section class="cycle-demo">
            <h2>cycle Tag</h2>
            {% for item in items %}
                <p class="{% cycle 'odd' 'even' %}">{{ item }}</p>
            {% endfor %}
        </section>
        
        <section class="now-demo">
            <h2>now Tag</h2>
            <p>{% now "Y-m-d H:i:s" %}</p>
        </section>
    </div>
{% endblock %}
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Template Tags:

```html
<!-- courses/list.html -->
{% extends 'base.html' %}
{% load static %}
{% load custom_tags %}

{% block title %}Courses - Skillion{% endblock %}

{% block content %}
    <div class="course-list">
        <h1>All Courses</h1>
        
        <div class="filters">
            <form method="get">
                <input type="text" name="search" placeholder="Search courses..." value="{{ search }}">
                <select name="category">
                    <option value="">All Categories</option>
                    {% for category in categories %}
                        <option value="{{ category.slug }}" {% if current_category == category.slug %}selected{% endif %}>
                            {{ category.name }}
                        </option>
                    {% endfor %}
                </select>
                <select name="sort">
                    <option value="-created_at" {% if current_sort == "-created_at" %}selected{% endif %}>Newest</option>
                    <option value="price" {% if current_sort == "price" %}selected{% endif %}>Price: Low to High</option>
                    <option value="-price" {% if current_sort == "-price" %}selected{% endif %}>Price: High to Low</option>
                </select>
                <button type="submit">Apply</button>
            </form>
        </div>
        
        <div class="courses-grid">
            {% for course in courses %}
                <div class="course-card {% cycle 'first' 'second' 'third' %}">
                    <img src="{{ course.image.url }}" alt="{{ course.title }}" class="course-image">
                    <div class="course-info">
                        <h2><a href="{% url 'courses:detail' course.slug %}">{{ course.title }}</a></h2>
                        <p>{{ course.description|truncatewords:20 }}</p>
                        <div class="course-meta">
                            <span class="price">
                                {% if course.price == 0 %}
                                    Free
                                {% else %}
                                    ${{ course.price|floatformat:2 }}
                                {% endif %}
                            </span>
                            <span class="students">{{ course.enrollment_count }} students</span>
                            <span class="rating">★ {{ course.rating|floatformat:1 }}</span>
                        </div>
                        <a href="{% url 'courses:detail' course.slug %}" class="btn">View Course</a>
                    </div>
                </div>
                {% if forloop.counter|divisibleby:3 and not forloop.last %}
                    <div class="clearfix"></div>
                {% endif %}
            {% empty %}
                <div class="empty-state">
                    <p>No courses found.</p>
                    <a href="{% url 'courses:list' %}" class="btn">Clear Filters</a>
                </div>
            {% endfor %}
        </div>
        
        {% if is_paginated %}
            {% show_pagination %}
        {% endif %}
    </div>
{% endblock %}
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Template Tag কী?

উত্তর: Template Tag হলো DTL-এর একটি উপাদান যা Template-এ Logic যোগ করে। Syntax: {% tag %}।

---

প্রশ্ন ২: if এবং for Tag-এর মধ্যে পার্থক্য কী?

উত্তর: if Condition চেক করে, for Loop চালায়। if শর্ত অনুযায়ী কোড চালায়, for Iterable-এর উপর Iterate করে।

---

প্রশ্ন ৩: extends এবং include-এর মধ্যে পার্থক্য কী?

উত্তর: extends Template Inheritance নেয়, include অন্য Template অন্তর্ভুক্ত করে। extends Parent Template-এর Child তৈরি করে, include অংশ যোগ করে।

---

প্রশ্ন ৪: {% url %} Tag কী করে?

উত্তর: {% url %} Tag URL Name থেকে URL তৈরি করে। URL হার্ডকোড এড়াতে সাহায্য করে।

---

প্রশ্ন ৫: {% cycle %} Tag কী করে?

উত্তর: {% cycle %} Tag Value Cycle করে। Table Row Class পরিবর্তন করতে ব্যবহার করা হয়।

---

প্রশ্ন ৬: {% firstof %} Tag কী করে?

উত্তর: {% firstof %} First Non-empty Value রিটার্ন করে। Multiple Fallback-এর জন্য ব্যবহার করা হয়।

---

প্রশ্ন ৭: {% regroup %} Tag কী করে?

উত্তর: {% regroup %} Tag Iterable-কে Group করে। Category বা Date অনুযায়ী Group করতে ব্যবহার করা হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫৬ সম্পূর্ণরূপে শেষ হয়েছে。
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 56 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই