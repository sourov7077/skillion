অধ্যায় ৫৪: Django Template Language (DTL)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Introduction to Django Templates সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Django Template Language (DTL) সম্পর্কে বিস্তারিত জানবো। DTL হলো Django-র নিজস্ব Template Language যা HTML-এ লজিক যোগ করতে ব্যবহৃত হয়। এই অধ্যায়ে আমরা DTL-এর প্রতিটি অংশ, প্রতিটি সিনট্যাক্স, এবং প্রতিটি ফিচার অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• DTL কী এবং কেন এটি দরকার
• Variables ({{ }})
• Tags ({% %})
• Filters ({{ | }})
• Comments ({# #})
• Auto-escaping
• Safe and Escape
• Template Inheritance (পুনরালোচনা)
• Include Tag (পুনরালোচনা)
• Cycle Tag
• Firstof Tag
• Spaceless Tag
• With Tag
• Now Tag
• Lorem Tag
• regroup Tag
• widthratio Tag
• DTL-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫৪.১ DTL কী?

৫৪.১.১ DTL-এর সংজ্ঞা

Django Template Language (DTL) হলো Django-র অফিসিয়াল টেমপ্লেট ল্যাঙ্গুয়েজ। এটি একটি পাওয়ারফুল (Powerful) এবং নিরাপদ (Secure) টেমপ্লেট সিস্টেম যা HTML-এ ডাইনামিক কন্টেন্ট যোগ করতে ব্যবহৃত হয়।

সহজ ভাষায়: DTL হলো Django-র টেমপ্লেট ভাষা যা HTML ফাইলে লজিক এবং ডেটা যোগ করতে সাহায্য করে।

৫৪.১.2 DTL-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
নিরাপদ Auto-escaping (XSS Protection)
সহজ শিখতে এবং ব্যবহার করতে সহজ
পাওয়ারফুল Variables, Tags, Filters
এক্সটেনসিবল Custom Tags এবং Filters তৈরি করা যায়
পৃথক Python কোড থেকে আলাদা

৫৪.১.3 DTL-এর উপাদান

```
Django Template Language (DTL)
│
├── Variables: {{ variable }}
│   ├── Simple: {{ name }}
│   ├── Dictionary: {{ user.name }}
│   └── List: {{ items.0 }}
│
├── Tags: {% tag %}
│   ├── Control: {% if %}, {% for %}
│   ├── Inheritance: {% extends %}, {% block %}
│   ├── Inclusion: {% include %}
│   ├── URL: {% url %}
│   └── Custom: {% load %}
│
├── Filters: {{ variable|filter }}
│   ├── String: {{ text|upper }}
│   ├── Number: {{ num|floatformat }}
│   ├── Date: {{ date|date }}
│   └── List: {{ list|join }}
│
└── Comments: {# comment #}
```

---

৫৪.2 Variables ({{ }})

৫৪.২.১ Variable Syntax

```html
<!-- Simple Variable -->
{{ variable }}

<!-- Dictionary Access -->
{{ user.name }}
{{ user.email }}

<!-- List Access -->
{{ items.0 }}
{{ items.1 }}

<!-- Method Call -->
{{ user.get_full_name }}
{{ post.get_absolute_url }}

<!-- Attribute Access -->
{{ post.author.username }}
{{ post.category.name }}

<!-- Default Value -->
{{ value|default:"Default" }}

<!-- Length -->
{{ items|length }}
```

৫৪.২.2 Variable Lookup Order

```
1. Dictionary lookup (user.name → user['name'])
2. Attribute lookup (user.name → user.name)
3. List-index lookup (items.0 → items[0])
4. Method call (user.get_full_name → user.get_full_name())
5. Fallback to empty string
```

৫৪.২.3 Variable-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: <p>{{ name }}</p>
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Context থেকে name Variable-এর মান দেখানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
Context-এর name কী-এর মান HTML-এ বসায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
নাম দেখানো যেত না।

───────────
Word 1: {{
━━━━━━━━━━━━━━━
অর্থ: Variable শুরু
উদ্দেশ্য: Variable শুরু করার জন্য
Grammar: {{ variable }}

───────────
Word 2: name
━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: কোন Variable দেখাতে হবে তা নির্ধারণ করে

───────────
Word 3: }}
━━━━━━━━━━━━━━━
অর্থ: Variable শেষ
উদ্দেশ্য: Variable শেষ করার জন্য

───────────
Line: <p>{{ user.name }}</p>
────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
User Object-এর name Attribute দেখানোর জন্য।

───────────
Word 1: user.name
━━━━━━━━━━━━━━━━━
অর্থ: Attribute Access
উদ্দেশ্য: Object-এর Attribute অ্যাক্সেস করার জন্য
Lookup Order: Dictionary → Attribute → List Index → Method

───────────
Line: <p>{{ items.0 }}</p>
─────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
List-এর প্রথম আইটেম দেখানোর জন্য।

───────────
Word 1: items.0
━━━━━━━━━━━━━━━━
অর্থ: List Index
উদ্দেশ্য: List-এর Index দিয়ে অ্যাক্সেস করার জন্য

───────────
Line: <p>{{ post.get_absolute_url }}</p>
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Method Call দেখানোর জন্য।

───────────
Word 1: post.get_absolute_url
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Method Call
উদ্দেশ্য: Object-এর Method কল করার জন্য

---

৫৪.3 Tags ({% %})

৫৪.৩.১ Tag Syntax

```html
{% tag %}
{% tag variable %}
{% tag variable1 variable2 %}
{% tag %} ... {% endtag %}
```

৫৪.৩.2 Control Tags

if Tag

```html
{% if condition %}
    <!-- True হলে এই কোড -->
{% elif condition2 %}
    <!-- condition False এবং condition2 True হলে -->
{% else %}
    <!-- সব False হলে -->
{% endif %}
```

```html
{% if user.is_authenticated %}
    <p>Welcome, {{ user.username }}!</p>
{% else %}
    <p>Please <a href="{% url 'login' %}">login</a>.</p>
{% endif %}

{% if user.is_staff %}
    <a href="{% url 'admin:index' %}">Admin Panel</a>
{% elif user.is_teacher %}
    <a href="{% url 'teacher_dashboard' %}">Teacher Dashboard</a>
{% else %}
    <a href="{% url 'student_dashboard' %}">Student Dashboard</a>
{% endif %}

{% if posts and posts|length > 0 %}
    <ul>
        {% for post in posts %}
            <li>{{ post.title }}</li>
        {% endfor %}
    </ul>
{% endif %}

{% if not user.is_authenticated %}
    <p>Please login</p>
{% endif %}
```

if Tag Operators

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

for Tag

```html
{% for item in items %}
    <!-- প্রতিটি আইটেমের জন্য -->
{% empty %}
    <!-- খালি হলে -->
{% endfor %}
```

```html
<ul>
    {% for post in posts %}
        <li>
            <h2>{{ post.title }}</h2>
            <p>Index: {{ forloop.counter }}</p>
            <p>First: {{ forloop.first }}</p>
            <p>Last: {{ forloop.last }}</p>
            <p>{{ post.content|truncatewords:30 }}</p>
        </li>
    {% empty %}
        <li>No posts found.</li>
    {% endfor %}
</ul>
```

for Loop Variables

```html
{% for item in items %}
    <p>Counter: {{ forloop.counter }}</p>      <!-- 1, 2, 3, ... -->
    <p>Counter0: {{ forloop.counter0 }}</p>    <!-- 0, 1, 2, ... -->
    <p>RevCounter: {{ forloop.revcounter }}</p> <!-- n, n-1, ... -->
    <p>RevCounter0: {{ forloop.revcounter0 }}</p> <!-- n-1, n-2, ... -->
    <p>First: {{ forloop.first }}</p>           <!-- True/False -->
    <p>Last: {{ forloop.last }}</p>             <!-- True/False -->
    <p>Parentloop: {{ forloop.parentloop.counter }}</p>
{% endfor %}
```

for Tag with dictsort

```html
<!-- Sort by name -->
{% for post in posts|dictsort:"title" %}
    <p>{{ post.title }}</p>
{% endfor %}

<!-- Reverse sort by created_at -->
{% for post in posts|dictsortreversed:"created_at" %}
    <p>{{ post.title }}</p>
{% endfor %}
```

for Tag with regroup

```html
<!-- Group posts by category -->
{% regroup posts by category as category_list %}
{% for category in category_list %}
    <h2>{{ category.grouper }}</h2>
    <ul>
        {% for post in category.list %}
            <li>{{ post.title }}</li>
        {% endfor %}
    </ul>
{% endfor %}
```

৫৪.৩.3 URL Tags

url Tag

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
```

৫৪.৩.4 Static Tags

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
```

৫৪.৩.5 CSRF Tag

```html
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Submit</button>
</form>
```

৫৪.৩.6 Cycle Tag

```html
<!-- Cycle through values -->
{% for item in items %}
    <tr class="{% cycle 'row1' 'row2' 'row3' %}">
        <td>{{ item.name }}</td>
        <td>{{ item.value }}</td>
    </tr>
{% endfor %}

<!-- Cycle with variable -->
{% for item in items %}
    <div class="{% cycle 'even' 'odd' as row_class %}">
        <p>{{ row_class }}: {{ item.name }}</p>
    </div>
{% endfor %}
```

৫৪.৩.7 Firstof Tag

```html
<!-- First non-empty value -->
{% firstof var1 var2 var3 "Default" %}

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

<!-- With assignment -->
{% firstof var1 var2 var3 as first %}
<p>{{ first }}</p>
```

৫৪.৩.8 Spaceless Tag

```html
<!-- Remove whitespace between HTML tags -->
{% spaceless %}
    <div>
        <p>Hello</p>
        <p>World</p>
    </div>
{% endspaceless %}
<!-- Output: <div><p>Hello</p><p>World</p></div> -->
```

৫৪.৩.9 With Tag

```html
<!-- Assign variable -->
{% with total=items|length %}
    <p>Total: {{ total }}</p>
{% endwith %}

<!-- Multiple variables -->
{% with name=user.name age=user.age %}
    <p>{{ name }} is {{ age }} years old</p>
{% endwith %}

<!-- Filter result -->
{% with posts|length as total %}
    <p>{{ total }} posts found</p>
{% endwith %}
```

৫৪.৩.10 Now Tag

```html
<!-- Current date/time -->
<p>Current: {% now "Y-m-d H:i:s" %}</p>
<p>Date: {% now "F d, Y" %}</p>
<p>Time: {% now "H:i" %}</p>
<p>Year: {% now "Y" %}</p>

<!-- In variable -->
{% now "Y-m-d" as current_date %}
<p>Today: {{ current_date }}</p>
```

Now Format Strings

Format Output
Y 2024
m 01-12
d 01-31
F January-December
M Jan-Dec
D Mon-Sun
l Monday-Sunday
H 00-23
i 00-59
s 00-59
a a.m./p.m.
A AM/PM

৫৪.৩.11 Lorem Tag

```html
<!-- Generate lorem ipsum -->
{% lorem %}                    <!-- 1 paragraph -->
{% lorem 3 p %}                <!-- 3 paragraphs -->
{% lorem 2 w %}                <!-- 2 words -->
{% lorem 1 b %}                <!-- 1 sentence -->

<!-- Example -->
<div class="lorem">
    {% lorem 2 p %}
</div>
```

৫৪.৩.12 widthratio Tag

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
```

---

৫৪.4 Filters ({{ | }})

৫৪.৪.১ Filter Syntax

```html
{{ variable|filter }}
{{ variable|filter:argument }}
{{ variable|filter1|filter2 }}
```

৫৪.৪.2 String Filters

```html
<!-- Case conversion -->
{{ text|upper }}           <!-- HELLO WORLD -->
{{ text|lower }}           <!-- hello world -->
{{ text|title }}           <!-- Hello World -->
{{ text|capfirst }}        <!-- Hello world -->

<!-- Truncation -->
{{ text|truncatewords:10 }} <!-- First 10 words -->
{{ text|truncatechars:50 }} <!-- First 50 characters -->
{{ text|truncatechars_html:50 }} <!-- HTML safe -->

<!-- Slicing -->
{{ text|slice:":10" }}      <!-- First 10 characters -->
{{ text|slice:"10:" }}      <!-- From 10 to end -->
{{ text|slice:"5:10" }}     <!-- 5 to 9 -->

<!-- Default -->
{{ text|default:"No text" }}       <!-- Default if empty -->
{{ text|default_if_none:"No text" }} <!-- Default if None -->

<!-- HTML -->
{{ text|striptags }}        <!-- Remove HTML tags -->
{{ text|escape }}           <!-- Escape HTML -->
{{ text|safe }}             <!-- Mark as safe -->
{{ text|linebreaks }}       <!-- Convert newlines to <br> -->
{{ text|linebreaksbr }}     <!-- Convert newlines to <br> -->
{{ text|removetags:"p div" }} <!-- Remove specific tags -->

<!-- Word processing -->
{{ text|wordcount }}        <!-- Word count -->
{{ text|wordwrap:80 }}      <!-- Word wrap at 80 chars -->
{{ text|pluralize }}        <!-- Add 's' if plural -->
{{ text|pluralize:"es" }}   <!-- Add 'es' if plural -->
{{ text|pluralize:"y,ies" }} <!-- y → ies -->

<!-- URL processing -->
{{ text|urlize }}           <!-- Convert URLs to links -->
{{ text|urlizetrunc:30 }}   <!-- Truncate URLs -->

<!-- Other -->
{{ text|addslashes }}       <!-- Add slashes -->
{{ text|center:80 }}        <!-- Center in 80 chars -->
{{ text|cut:" " }}          <!-- Remove spaces -->
{{ text|join:" / " }}       <!-- Join list -->
{{ text|length }}           <!-- Length -->
{{ text|make_list }}        <!-- Convert to list -->
{{ text|phone2numeric }}    <!-- Convert letters to numbers -->
{{ text|slugify }}          <!-- Create URL-friendly slug -->
```

৫৪.৪.3 Number Filters

```html
<!-- Formatting -->
{{ number|floatformat }}        <!-- 3.14 -->
{{ number|floatformat:2 }}      <!-- 3.14 -->
{{ number|floatformat:0 }}      <!-- 3 -->
{{ number|floatformat:-2 }}     <!-- 3.14 (no trailing zeros) -->

<!-- Operations -->
{{ number|add:5 }}              <!-- 8 -->
{{ number|add:"5" }}            <!-- 8 -->
{{ number|addslashes }}         <!-- Add slashes -->

<!-- Other -->
{{ number|filesizeformat }}     <!-- 1.5 MB -->
{{ number|length }}             <!-- Length -->
{{ number|pluralize }}          <!-- s or empty -->
{{ number|get_digit:1 }}        <!-- First digit -->
```

৫৪.৪.4 Date Filters

```html
<!-- Date formatting -->
{{ date|date:"Y-m-d" }}         <!-- 2024-01-01 -->
{{ date|date:"D d M Y" }}       <!-- Mon 01 Jan 2024 -->
{{ date|date:"l, F j, Y" }}     <!-- Monday, January 1, 2024 -->
{{ date|date:"Y-m-d H:i:s" }}   <!-- 2024-01-01 10:30:00 -->

<!-- Time formatting -->
{{ time|time:"H:i:s" }}         <!-- 10:30:00 -->
{{ time|time:"H:i" }}           <!-- 10:30 -->
{{ time|time:"g:i A" }}         <!-- 10:30 AM -->

<!-- Relative dates -->
{{ date|timesince }}            <!-- 3 days ago -->
{{ date|timesince:now }}        <!-- 3 days, 2 hours ago -->
{{ date|timeuntil }}            <!-- 2 days from now -->
{{ date|timeuntil:future_date }} <!-- 2 days, 3 hours -->

<!-- Timezone -->
{{ date|timezone:"America/New_York" }}

<!-- Natural day -->
{{ date|naturalday }}           <!-- today, yesterday, etc. -->
{{ date|naturaltime }}          <!-- 3 minutes ago, etc. -->
```

৫৪.৪.5 List Filters

```html
<!-- Join -->
{{ list|join:", " }}           <!-- item1, item2, item3 -->
{{ list|join:" - " }}          <!-- item1 - item2 - item3 -->

<!-- Length -->
{{ list|length }}              <!-- 3 -->

<!-- First/Last -->
{{ list|first }}               <!-- item1 -->
{{ list|last }}                <!-- item3 -->

<!-- Slicing -->
{{ list|slice:":2" }}          <!-- [item1, item2] -->
{{ list|slice:"1:3" }}         <!-- [item2, item3] -->

<!-- Random -->
{{ list|random }}              <!-- Random item -->

<!-- Sorting -->
{{ list|dictsort:"name" }}     <!-- Sort by name -->
{{ list|dictsortreversed:"name" }} <!-- Reverse sort by name -->

<!-- Unordered list -->
{{ list|unordered_list }}      <!-- <ul><li>item1</li>...</ul> -->
```

৫৪.৪.6 Custom Filters

```python
# templatetags/custom_filters.py
from django import template
import re

register = template.Library()

@register.filter
def multiply(value, arg):
    """Multiply value by arg."""
    try:
        return float(value) * float(arg)
    except (ValueError, TypeError):
        return value

@register.filter
def is_even(value):
    """Check if value is even."""
    try:
        return value % 2 == 0
    except (ValueError, TypeError):
        return False

@register.filter
def format_currency(value):
    """Format currency."""
    try:
        return f"${float(value):,.2f}"
    except (ValueError, TypeError):
        return value

@register.filter
def excerpt(value, length=100):
    """Create excerpt from text."""
    if not value:
        return ""
    if len(value) <= length:
        return value
    return value[:length].rsplit(' ', 1)[0] + '...'

@register.filter
def stars(value):
    """Convert rating to stars."""
    try:
        rating = float(value)
        full = int(rating)
        half = rating - full >= 0.5
        empty = 5 - full - (1 if half else 0)
        return '★' * full + ('½' if half else '') + '☆' * empty
    except (ValueError, TypeError):
        return '☆☆☆☆☆'

@register.filter(name='custom_upper')
def custom_upper(value):
    """Custom upper filter."""
    return value.upper()

# Template
{% load custom_filters %}
<p>{{ price|format_currency }}</p>
<p>{{ text|excerpt:50 }}</p>
<p>{{ rating|stars }}</p>
<p>{{ 5|multiply:3 }}</p>
<p>{{ 4|is_even }}</p>
```

---

৫৪.5 Comments

৫৪.৫.১ Single Line Comment

```html
{# This is a single line comment #}

{# 
    This is a multi-line comment
    It can span multiple lines
    But must be within one set of braces
#}
```

৫৪.৫.२ Multi-line Comment

```html
{% comment %}
    This is a multi-line comment
    It can span multiple lines
    It will not be rendered in the output
    You can use {% if %} inside comment
{% endcomment %}

{% comment "Optional note" %}
    This comment has a note
{% endcomment %}
```

৫৪.৫.৩ Comment-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {# This is a comment #}
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Code-এ Comment যোগ করার জন্য যা Output-এ দেখানো হবে না।

⚙️ **এই লাইন কী করে (What this line does):)
Comment ইগনোর করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Comment Output-এ দেখাত।

───────────
Word 1: {#
━━━━━━━━━━━━━━━
অর্থ: Comment শুরু
উদ্দেশ্য: Comment শুরু করার জন্য

───────────
Word 2: #}
━━━━━━━━━━━━━━━
অর্থ: Comment শেষ
উদ্দেশ্য: Comment শেষ করার জন্য

───────────
Line: {% comment %} ... {% endcomment %}
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Multi-line Comment যোগ করার জন্য।

───────────
Word 1: {% comment %}
━━━━━━━━━━━━━━━━━━━
অর্থ: Comment শুরু
উদ্দেশ্য: Multi-line Comment শুরু করার জন্য

───────────
Word 2: {% endcomment %}
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Comment শেষ
উদ্দেশ্য: Multi-line Comment শেষ করার জন্য

---

৫৪.6 Auto-escaping

৫৪.৬.১ Auto-escaping কী?

Auto-escaping স্বয়ংক্রিয়ভাবে HTML Special Characters-কে Escape করে, যা XSS (Cross-Site Scripting) আক্রমণ থেকে রক্ষা করে।

```html
<!-- Auto-escaping enabled (default) -->
{{ text }}  <!-- <script>alert('xss')</script> → &lt;script&gt;... -->

<!-- Disable auto-escaping -->
{% autoescape off %}
    {{ text }}  <!-- <script>alert('xss')</script> (dangerous!) -->
{% endautoescape %}

<!-- Enable auto-escaping -->
{% autoescape on %}
    {{ text }}  <!-- Escaped -->
{% endautoescape %}
```

৫৪.৬.2 Safe and Escape Filters

```html
<!-- safe filter (mark as safe) -->
{{ html_content|safe }}  <!-- Render HTML -->

<!-- escape filter (force escape) -->
{{ html_content|escape }}  <!-- Escape HTML -->

<!-- Example -->
{% autoescape off %}
    {{ user_input|escape }}  <!-- Escaped even in off mode -->
    {{ trusted_content|safe }}  <!-- Not escaped -->
{% endautoescape %}
```

৫৪.৬.3 Auto-escaping-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {{ text|safe }}
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Content-কে Safe হিসেবে চিহ্নিত করার জন্য (Escape করবে না)।

⚙️ **এই লাইন কী করে (What this line does):)
Auto-escaping bypass করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Content Escape হতো।

───────────
Line: {{ text|escape }}
───────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Content-কে Force Escape করার জন্য।

───────────
Line: {% autoescape off %}
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Auto-escaping বন্ধ করার জন্য (সাবধান!)।

───────────
Line: {% autoescape on %}
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Auto-escaping চালু করার জন্য (ডিফল্ট)।

---

৫৪.7 DTL-এর ব্যবহারিক উদাহরণ

৫৪.৭.১ Complete Blog Template

```html
<!-- blog/list.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}Blog - {{ block.super }}{% endblock %}

{% block extra_head %}
    <link rel="stylesheet" href="{% static 'css/blog.css' %}">
{% endblock %}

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
                <article class="post-card">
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

{% block extra_js %}
    <script src="{% static 'js/blog.js' %}"></script>
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· DTL Django-র Template Language
· Variables {{ }} দিয়ে ডেটা দেখায়
· Tags {% %} দিয়ে Logic যোগ করে
· Filters {{ \| }} দিয়ে ডেটা ফরম্যাট করে
· Comments {# #} দিয়ে Comment যোগ করে
· Auto-escaping XSS থেকে রক্ষা করে
· safe Filter Auto-escaping bypass করে
· escape Filter Force Escape করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Variable-এ স্পেস {{ var }}
Filter-এ স্পেস {{ var\|filter }}
Tag-এ কোলন ভুলে যাওয়া {% if condition %}
Auto-escaping ভুলে যাওয়া {{ var\|safe }} বা {% autoescape off %}
{% load %} ভুলে যাওয়া Custom Filter-এর জন্য প্রয়োজন

---

💡 পেশাদার টিপস (Professional Tips)

১. {% with %} ব্যবহার করুন: জটিল Expression সরল করতে।

```html
{% with user.get_full_name as full_name %}
    <p>{{ full_name }}</p>
{% endwith %}
```

২. {% firstof %} ব্যবহার করুন: Multiple Fallback-এর জন্য।

```html
<p>{% firstof user.name user.email "Guest" %}</p>
```

৩. Filters Chain করুন: একাধিক Filter একসাথে ব্যবহার করুন।

```html
{{ text|striptags|truncatewords:20|title }}
```

---

🏋️ ব্যায়াম (Exercises)

১. Variable ব্যবহার করে User Name দেখান।

২. {% if %} ব্যবহার করে Authentication Check করুন।

৩. {% for %} ব্যবহার করে Post List দেখান।

৪. Filter ব্যবহার করে Date ফরম্যাট করুন।

৫. Custom Filter তৈরি করুন যা Text-কে Upper করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: DTL Demo

```html
<!-- demo.html -->
{% extends 'base.html' %}
{% load static %}

{% block content %}
    <div class="demo">
        <h1>DTL Demo</h1>
        
        <section class="variables">
            <h2>Variables</h2>
            <p>Name: {{ name }}</p>
            <p>User: {{ user.username }}</p>
            <p>Email: {{ user.email }}</p>
        </section>
        
        <section class="tags">
            <h2>Tags</h2>
            {% if user.is_authenticated %}
                <p>Welcome, {{ user.username }}!</p>
            {% else %}
                <p>Please login.</p>
            {% endif %}
            
            <ul>
                {% for item in items %}
                    <li>{{ forloop.counter }}. {{ item }}</li>
                {% empty %}
                    <li>No items</li>
                {% endfor %}
            </ul>
        </section>
        
        <section class="filters">
            <h2>Filters</h2>
            <p>Upper: {{ text|upper }}</p>
            <p>Lower: {{ text|lower }}</p>
            <p>Title: {{ text|title }}</p>
            <p>Truncate: {{ long_text|truncatewords:10 }}</p>
            <p>Date: {{ date|date:"F d, Y" }}</p>
        </section>
    </div>
{% endblock %}
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ DTL:

```html
<!-- courses/list.html -->
{% extends 'base.html' %}
{% load static %}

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
                <div class="course-card">
                    <img src="{{ course.image.url }}" alt="{{ course.title }}" class="course-image">
                    <div class="course-info">
                        <h2><a href="{% url 'courses:detail' course.slug %}">{{ course.title }}</a></h2>
                        <p>{{ course.description|truncatewords:20 }}</p>
                        <div class="course-meta">
                            <span class="price">${{ course.price|floatformat:2 }}</span>
                            <span class="students">{{ course.enrollment_count }} students</span>
                            <span class="rating">★ {{ course.rating|floatformat:1 }}</span>
                        </div>
                        <a href="{% url 'courses:detail' course.slug %}" class="btn">View Course</a>
                    </div>
                </div>
            {% empty %}
                <div class="empty-state">
                    <p>No courses found.</p>
                    <a href="{% url 'courses:list' %}" class="btn">Clear Filters</a>
                </div>
            {% endfor %}
        </div>
        
        {% if is_paginated %}
            <div class="pagination">
                {% if page_obj.has_previous %}
                    <a href="?page=1">&laquo;</a>
                    <a href="?page={{ page_obj.previous_page_number }}">‹</a>
                {% endif %}
                
                <span class="current">Page {{ page_obj.number }} of {{ paginator.num_pages }}</span>
                
                {% if page_obj.has_next %}
                    <a href="?page={{ page_obj.next_page_number }}">›</a>
                    <a href="?page={{ paginator.num_pages }}">&raquo;</a>
                {% endif %}
            </div>
        {% endif %}
    </div>
{% endblock %}
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: DTL কী?

উত্তর: Django Template Language হলো Django-র অফিসিয়াল Template Language যা HTML-এ ডাইনামিক কন্টেন্ট যোগ করতে ব্যবহৃত হয়।

---

প্রশ্ন ২: Variable এবং Tag-এর মধ্যে পার্থক্য কী?

উত্তর: Variable {{ }} দিয়ে ডেটা দেখায়, Tag {% %} দিয়ে Logic যোগ করে (if, for, block)।

---

প্রশ্ন ৩: Filter কী?

উত্তর: Filter {{ variable|filter }} দিয়ে ডেটা ফরম্যাট করে। যেমন: upper, lower, date, truncatewords।

---

প্রশ্ন ৪: Auto-escaping কী?

উত্তর: Auto-escaping স্বয়ংক্রিয়ভাবে HTML Special Characters-কে Escape করে, যা XSS আক্রমণ থেকে রক্ষা করে।

---

প্রশ্ন ৫: {% autoescape off %} কী করে?

উত্তর: Auto-escaping বন্ধ করে। Content Escape হয় না (সাবধান!)।

---

প্রশ্ন ৬: {% firstof %} Tag কী করে?

উত্তর: {% firstof %} প্রথম Non-empty Value রিটার্ন করে।

---

প্রশ্ন ৭: Custom Filter কীভাবে তৈরি করবেন?

উত্তর: templatetags/ ফোল্ডারে একটি Python ফাইল তৈরি করে @register.filter ব্যবহার করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 54 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৫৫-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই