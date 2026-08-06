অধ্যায় ৫৭: Template Filters

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Template Tags সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Template Filters (টেমপ্লেট ফিল্টার) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Template Filters হলো Django Template Language-এর একটি অপরিহার্য অংশ যা ডেটা ফরম্যাটিং (Data Formatting) এবং ট্রান্সফরমেশন (Transformation) করে। এই অধ্যায়ে আমরা প্রতিটি Built-in Filter-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Template Filter কী এবং কেন এটি দরকার
• Filter Syntax
• String Filters
• Number Filters
• Date Filters
• List Filters
• HTML Filters
• URL Filters
• Custom Filters
• Filter Chaining
• Filter Arguments
• Filters-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৫৭.১ Template Filter কী?

৫৭.১.১ Filter-এর সংজ্ঞা

Template Filter (টেমপ্লেট ফিল্টার) হলো Django Template Language-এর একটি ফাংশন যা Variable-এর মান পরিবর্তন (Modify) বা ফরম্যাট (Format) করে। Filter গুলো {{ variable|filter }} সিনট্যাক্সে লেখা হয়।

সহজ ভাষায়: Template Filter হলো ডেটা প্রসেসর যা Variable-এর মান পরিবর্তন করে—টেক্সট বড়/ছোট করা, সংখ্যা ফরম্যাট করা, তারিখ পরিবর্তন করা ইত্যাদি।

৫৭.১.2 Filter-এর সাদৃশ্য (Analogy)

Filter বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি কাঁচা ডেটা (Raw Data) আছে—যেমন: "hello world". আপনি এটি প্রসেস (Process) করতে চান—বড় হাতের ("HELLO WORLD"), টাইটেল ("Hello World"), অথবা ট্রাঙ্কেট ("hello...")।

Filter ঠিক তেমনই—এটি কাঁচা ডেটা নিয়ে বিভিন্ন ফরম্যাটে রূপান্তর করে।

৫৭.১.3 Filter-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
সহজ শিখতে এবং ব্যবহার করতে সহজ
শক্তিশালী অনেক Built-in Filter আছে
চেইনযোগ্য একাধিক Filter একসাথে ব্যবহার করা যায়
এক্সটেনসিবল Custom Filter তৈরি করা যায়
নিরাপদ Auto-escaping সাপোর্ট করে

---

৫৭.2 Filter Syntax

৫৭.২.১ Basic Syntax

```html
<!-- Simple Filter -->
{{ variable|filter }}

<!-- Filter with Arguments -->
{{ variable|filter:"argument" }}

<!-- Multiple Filters -->
{{ variable|filter1|filter2 }}

<!-- Filter with Multiple Arguments -->
{{ variable|filter:"arg1,arg2" }}
```

৫৭.২.2 Filter Syntax-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {{ variable|filter }}
────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Variable-এ Filter প্রয়োগ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Filter Function কল করে Variable-এর মান পরিবর্তন করে।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Variable Raw Data দেখাত।

───────────
Word 1: {{
━━━━━━━━━━━━━━━
অর্থ: Variable শুরু
উদ্দেশ্য: Variable শুরু করার জন্য

───────────
Word 2: variable
━━━━━━━━━━━━━━━━━
অর্থ: Variable Name
উদ্দেশ্য: কোন Variable-এ Filter প্রয়োগ করতে হবে তা নির্ধারণ করে

───────────
Word 3: |
━━━━━━━━━━━━━━━
অর্থ: Filter Operator
উদ্দেশ্য: Filter প্রয়োগ করার জন্য

───────────
Word 4: filter
━━━━━━━━━━━━━━━
অর্থ: Filter Name
উদ্দেশ্য: কোন Filter প্রয়োগ করতে হবে তা নির্ধারণ করে

───────────
Word 5: }}
━━━━━━━━━━━━━━━
অর্থ: Variable শেষ
উদ্দেশ্য: Variable শেষ করার জন্য

───────────
Line: {{ variable|filter:"argument" }}
──────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Argument সহ Filter প্রয়োগ করার জন্য।

───────────
Word 1: "argument"
━━━━━━━━━━━━━━━━━━━
অর্থ: Filter Argument
উদ্দেশ্য: Filter-এ Argument পাঠানোর জন্য

───────────
Line: {{ variable|filter1|filter2 }}
────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক Filter প্রয়োগ করার জন্য।

───────────
Word 1: filter1|filter2
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Filter Chain
উদ্দেশ্য: একাধিক Filter প্রয়োগ করার জন্য

---

৫৭.3 String Filters

৫৭.৩.১ Case Conversion Filters

```html
<!-- upper - Convert to uppercase -->
{{ "hello world"|upper }}
<!-- Output: HELLO WORLD -->

<!-- lower - Convert to lowercase -->
{{ "HELLO WORLD"|lower }}
<!-- Output: hello world -->

<!-- title - Convert to title case -->
{{ "hello world"|title }}
<!-- Output: Hello World -->

<!-- capfirst - Capitalize first character -->
{{ "hello world"|capfirst }}
<!-- Output: Hello world -->

<!-- Example -->
<p>{{ user.name|title }}</p>
<p>{{ user.email|lower }}</p>
<p>{{ post.title|capfirst }}</p>
```

৫৭.৩.২ Truncation Filters

```html
<!-- truncatewords - Truncate after certain words -->
{{ long_text|truncatewords:10 }}
<!-- Output: First 10 words... -->

<!-- truncatechars - Truncate after certain characters -->
{{ long_text|truncatechars:50 }}
<!-- Output: First 50 characters... -->

<!-- truncatechars_html - HTML safe truncation -->
{{ html_content|truncatechars_html:100 }}
<!-- Output: HTML safe first 100 characters... -->

<!-- truncatewords_html - HTML safe word truncation -->
{{ html_content|truncatewords_html:20 }}
<!-- Output: HTML safe first 20 words... -->

<!-- Example -->
<p>{{ post.content|truncatewords:30 }}</p>
<p>{{ post.content|truncatechars:100 }}</p>
<p>{{ post.content|truncatewords_html:20 }}</p>
```

৫৭.৩.৩ Default Filters

```html
<!-- default - Default value if empty -->
{{ value|default:"Default Value" }}
<!-- Output: "Default Value" if value is empty -->

<!-- default_if_none - Default if None -->
{{ value|default_if_none:"Default Value" }}
<!-- Output: "Default Value" if value is None -->

<!-- Example -->
<p>{{ user.phone|default:"No phone" }}</p>
<p>{{ user.bio|default:"No bio" }}</p>
<p>{{ user.middle_name|default_if_none:"No middle name" }}</p>
```

৫৭.৩.4 Slice Filter

```html
<!-- slice - Slice string -->
{{ text|slice:":10" }}
<!-- Output: First 10 characters -->

{{ text|slice:"10:" }}
<!-- Output: From 10 to end -->

{{ text|slice:"5:10" }}
<!-- Output: Characters 5 to 9 -->

{{ text|slice:"-5:" }}
<!-- Output: Last 5 characters -->

<!-- Example -->
<p>{{ post.content|slice:":100" }}</p>
```

৫৭.৩.5 Word Processing Filters

```html
<!-- wordcount - Count words -->
{{ text|wordcount }}
<!-- Output: Number of words -->

<!-- wordwrap - Wrap text at certain width -->
{{ text|wordwrap:80 }}
<!-- Output: Text wrapped at 80 characters -->

<!-- pluralize - Add plural suffix -->
{{ count|pluralize }}
<!-- Output: "s" if count != 1 -->

{{ count|pluralize:"es" }}
<!-- Output: "es" if count != 1 -->

{{ count|pluralize:"y,ies" }}
<!-- Output: "y" or "ies" based on count -->

<!-- Example -->
<p>Word count: {{ post.content|wordcount }}</p>
<p>{{ count }} comment{{ count|pluralize }}</p>
<p>{{ count }} cat{{ count|pluralize:"y,ies" }}</p>
```

৫৭.৩.6 URL Processing Filters

```html
<!-- urlize - Convert URLs to links -->
{{ text|urlize }}
<!-- Output: <a href="http://example.com">http://example.com</a> -->

<!-- urlizetrunc - Truncate URLs -->
{{ text|urlizetrunc:30 }}
<!-- Output: Truncated URLs (30 chars) -->

<!-- Example -->
<p>{{ comment.content|urlize }}</p>
<p>{{ comment.content|urlizetrunc:30 }}</p>
```

৫৭.৩.7 Other String Filters

```html
<!-- addslashes - Add slashes -->
{{ text|addslashes }}
<!-- Output: "It\'s a test" -->

<!-- center - Center text -->
{{ text|center:80 }}
<!-- Output: Text centered in 80 characters -->

<!-- cut - Remove characters -->
{{ text|cut:" " }}
<!-- Output: Removes all spaces -->

<!-- join - Join list -->
{{ list|join:", " }}
<!-- Output: "item1, item2, item3" -->

<!-- length - Length -->
{{ text|length }}
<!-- Output: Number of characters -->

<!-- make_list - Convert to list -->
{{ text|make_list }}
<!-- Output: ['h', 'e', 'l', 'l', 'o'] -->

<!-- phone2numeric - Convert letters to numbers -->
{{ text|phone2numeric }}
<!-- Output: "1-800-555-1212" -->

<!-- slugify - Create slug -->
{{ text|slugify }}
<!-- Output: "hello-world" -->

<!-- striptags - Remove HTML tags -->
{{ text|striptags }}
<!-- Output: Text without HTML tags -->

<!-- escape - Escape HTML -->
{{ text|escape }}
<!-- Output: Escaped HTML -->

<!-- safe - Mark as safe -->
{{ html|safe }}
<!-- Output: Rendered HTML -->

<!-- linebreaks - Convert newlines to <br> -->
{{ text|linebreaks }}
<!-- Output: <p>Line1</p><p>Line2</p> -->

<!-- linebreaksbr - Convert newlines to <br> -->
{{ text|linebreaksbr }}
<!-- Output: Line1<br>Line2<br> -->

<!-- removetags - Remove specific tags -->
{{ text|removetags:"p div" }}
<!-- Output: Text without <p> and <div> tags -->

<!-- unordered_list - Create HTML list -->
{{ list|unordered_list }}
<!-- Output: <ul><li>item1</li><li>item2</li></ul> -->
```

৫৭.৩.8 String Filter উদাহরণ

```html
<!-- Complete String Filter Example -->
<div class="post-excerpt">
    <h3>{{ post.title|title }}</h3>
    <p>{{ post.content|striptags|truncatewords:30|linebreaks }}</p>
    <p class="meta">
        By {{ post.author.get_full_name|default:post.author.username|title }}
        on {{ post.created_at|date:"F d, Y" }}
    </p>
    <p>Comments: {{ post.comments.count }} comment{{ post.comments.count|pluralize }}</p>
    <p>Tags: 
        {% for tag in post.tags.all %}
            <a href="{% url 'blog:tag' tag.slug %}">#{{ tag.name|slugify }}</a>
        {% endfor %}
    </p>
    <a href="{{ post.get_absolute_url }}">Read More</a>
</div>
```

---

৫৭.4 Number Filters

৫৭.৪.১ Formatting Filters

```html
<!-- floatformat - Format float number -->
{{ number|floatformat }}
<!-- Output: 3.14 (default 2 decimal places) -->

{{ number|floatformat:2 }}
<!-- Output: 3.14 (2 decimal places) -->

{{ number|floatformat:0 }}
<!-- Output: 3 (0 decimal places) -->

{{ number|floatformat:-2 }}
<!-- Output: 3.14 (2 decimal places, no trailing zeros) -->

<!-- Example -->
<p>Price: ${{ product.price|floatformat:2 }}</p>
<p>Rating: {{ product.rating|floatformat:1 }}</p>
<p>Discount: {{ discount|floatformat }}%</p>
```

৫৭.৪.২ Mathematical Filters

```html
<!-- add - Add value -->
{{ number|add:5 }}
<!-- Output: number + 5 -->

{{ number|add:"5" }}
<!-- Output: number + 5 -->

<!-- Example -->
<p>Total: {{ price|add:tax }}</p>
<p>New Price: {{ price|add:10 }}</p>
```

৫৭.৪.৩ Other Number Filters

```html
<!-- filesizeformat - Format file size -->
{{ size|filesizeformat }}
<!-- Output: 1.5 MB, 2.3 GB, etc. -->

<!-- get_digit - Get digit at position -->
{{ number|get_digit:1 }}
<!-- Output: First digit of number -->

<!-- Example -->
<p>File size: {{ file.size|filesizeformat }}</p>
<p>First digit: {{ number|get_digit:1 }}</p>
```

৫৭.৪.4 Number Filter উদাহরণ

```html
<!-- Complete Number Filter Example -->
<div class="product">
    <h3>{{ product.name }}</h3>
    <p class="price">${{ product.price|floatformat:2 }}</p>
    <p class="discount">Save {{ product.discount|floatformat }}%</p>
    <p class="stock">In Stock: {{ product.stock }}</p>
    <p class="rating">★ {{ product.rating|floatformat:1 }}</p>
    <p class="size">Size: {{ product.size|filesizeformat }}</p>
</div>
```

---

৫৭.5 Date Filters

৫৭.৫.১ Date Formatting Filters

```html
<!-- date - Format date -->
{{ date|date:"Y-m-d" }}
<!-- Output: 2024-01-01 -->

{{ date|date:"F d, Y" }}
<!-- Output: January 01, 2024 -->

{{ date|date:"D d M Y" }}
<!-- Output: Mon 01 Jan 2024 -->

{{ date|date:"l, F j, Y" }}
<!-- Output: Monday, January 1, 2024 -->

{{ date|date:"Y-m-d H:i:s" }}
<!-- Output: 2024-01-01 10:30:00 -->

<!-- time - Format time -->
{{ time|time:"H:i:s" }}
<!-- Output: 10:30:00 -->

{{ time|time:"H:i" }}
<!-- Output: 10:30 -->

{{ time|time:"g:i A" }}
<!-- Output: 10:30 AM -->

<!-- Example -->
<p>Published: {{ post.created_at|date:"F d, Y" }}</p>
<p>Updated: {{ post.updated_at|date:"Y-m-d H:i" }}</p>
```

৫৭.৫.২ Date Format Strings

Format Output উদাহরণ
Y Year (4 digits) 2024
y Year (2 digits) 24
m Month (2 digits) 01
n Month (no leading zero) 1
F Month (full) January
M Month (short) Jan
d Day (2 digits) 01
j Day (no leading zero) 1
D Day (short) Mon
l Day (full) Monday
H Hour (24-hour) 10
h Hour (12-hour) 10
i Minutes 30
s Seconds 00
a AM/PM (lower) a.m.
A AM/PM (upper) AM
T Timezone UTC
O Timezone offset +0600
U Unix timestamp 1704114000

৫৭.৫.৩ Relative Date Filters

```html
<!-- timesince - Time since -->
{{ date|timesince }}
<!-- Output: 3 days ago -->

{{ date|timesince:reference_date }}
<!-- Output: 3 days, 2 hours ago -->

<!-- timeuntil - Time until -->
{{ date|timeuntil }}
<!-- Output: 2 days from now -->

{{ date|timeuntil:future_date }}
<!-- Output: 2 days, 3 hours -->

<!-- naturalday - Natural day -->
{{ date|naturalday }}
<!-- Output: today, yesterday, tomorrow, etc. -->

<!-- naturaltime - Natural time -->
{{ date|naturaltime }}
<!-- Output: 3 minutes ago, 2 hours ago, etc. -->

<!-- timezone - Apply timezone -->
{{ date|timezone:"America/New_York" }}
<!-- Output: Date in specified timezone -->

<!-- Example -->
<p>Published {{ post.created_at|timesince }} ago</p>
<p>Expires {{ post.expires_at|timeuntil }}</p>
<p>Updated {{ post.updated_at|naturaltime }}</p>
```

৫৭.৫.4 Date Filter উদাহরণ

```html
<!-- Complete Date Filter Example -->
<div class="post-meta">
    <span class="published">
        Published: {{ post.created_at|date:"F d, Y" }}
    </span>
    <span class="updated">
        Updated: {{ post.updated_at|date:"M d, Y" }}
    </span>
    <span class="age">
        ({{ post.created_at|timesince }} ago)
    </span>
    <span class="time">
        {{ post.created_at|time:"g:i A" }}
    </span>
    {% if post.is_published %}
        <span class="status">Published</span>
    {% else %}
        <span class="status">Draft</span>
    {% endif %}
</div>
```

---

৫৭.6 List Filters

৫৭.৬.১ List Processing Filters

```html
<!-- join - Join list elements -->
{{ list|join:", " }}
<!-- Output: "item1, item2, item3" -->

{{ list|join:" - " }}
<!-- Output: "item1 - item2 - item3" -->

{{ list|join:"" }}
<!-- Output: "item1item2item3" -->

<!-- length - List length -->
{{ list|length }}
<!-- Output: 3 -->

<!-- first - First element -->
{{ list|first }}
<!-- Output: "item1" -->

<!-- last - Last element -->
{{ list|last }}
<!-- Output: "item3" -->

<!-- slice - Slice list -->
{{ list|slice:":2" }}
<!-- Output: ["item1", "item2"] -->

{{ list|slice:"1:3" }}
<!-- Output: ["item2", "item3"] -->

{{ list|slice:"-2:" }}
<!-- Output: ["item2", "item3"] -->

<!-- random - Random element -->
{{ list|random }}
<!-- Output: Random element from list -->

<!-- dictsort - Sort by key -->
{{ list|dictsort:"name" }}
<!-- Output: Sorted by name -->

<!-- dictsortreversed - Sort by key (reverse) -->
{{ list|dictsortreversed:"name" }}
<!-- Output: Sorted by name (reverse) -->

<!-- unordered_list - Create HTML list -->
{{ list|unordered_list }}
<!-- Output: <ul><li>item1</li><li>item2</li></ul> -->

<!-- Example -->
<p>Tags: {{ post.tags.all|join:", " }}</p>
<p>Total: {{ items|length }} items</p>
<p>First: {{ items|first }}</p>
<p>Random: {{ items|random }}</p>
```

৫৭.৬.2 List Filter উদাহরণ

```html
<!-- Complete List Filter Example -->
<div class="post-tags">
    <h3>Tags</h3>
    <ul>
        {% for tag in post.tags.all %}
            <li>{{ tag.name }}</li>
        {% endfor %}
    </ul>
    <p>Displayed as: {{ post.tags.all|join:", " }}</p>
</div>

<div class="related-posts">
    <h3>Related Posts</h3>
    <ul>
        {% for related in related_posts|slice:":5" %}
            <li>{{ related.title }}</li>
        {% endfor %}
    </ul>
    <p>Showing first {{ related_posts|slice:":5"|length }} of {{ related_posts|length }}</p>
</div>

<div class="categories">
    <h3>Categories</h3>
    {% for category in categories|dictsort:"name" %}
        <a href="{% url 'blog:category' category.slug %}">{{ category.name }}</a>
    {% endfor %}
</div>
```

---

৫৭.7 HTML Filters

৫৭.৭.১ HTML Processing Filters

```html
<!-- escape - Escape HTML -->
{{ html|escape }}
<!-- Output: &lt;script&gt;alert(&#39;xss&#39;)&lt;/script&gt; -->

<!-- safe - Mark as safe (no escaping) -->
{{ html|safe }}
<!-- Output: <script>alert('xss')</script> (dangerous!) -->

<!-- striptags - Remove HTML tags -->
{{ html|striptags }}
<!-- Output: Text without HTML tags -->

<!-- linebreaks - Convert newlines to <br> and <p> -->
{{ text|linebreaks }}
<!-- Output: <p>Line1</p><p>Line2</p> -->

<!-- linebreaksbr - Convert newlines to <br> -->
{{ text|linebreaksbr }}
<!-- Output: Line1<br>Line2<br> -->

<!-- removetags - Remove specific tags -->
{{ html|removetags:"p div" }}
<!-- Output: HTML without <p> and <div> tags -->

<!-- truncatechars_html - HTML safe truncation -->
{{ html|truncatechars_html:100 }}
<!-- Output: HTML safe first 100 characters -->

<!-- truncatewords_html - HTML safe word truncation -->
{{ html|truncatewords_html:20 }}
<!-- Output: HTML safe first 20 words -->

<!-- Example -->
<p>{{ comment.content|linebreaks }}</p>
<p>{{ post.content|striptags|truncatewords:30 }}</p>
<p>{{ post.content|safe }}</p>
```

৫৭.৭.2 HTML Filter উদাহরণ

```html
<!-- Complete HTML Filter Example -->
<div class="comment">
    <div class="comment-meta">
        <span class="author">{{ comment.author.get_full_name|default:comment.author.username }}</span>
        <span class="date">{{ comment.created_at|date:"F d, Y" }}</span>
    </div>
    <div class="comment-content">
        {{ comment.content|linebreaks|urlize|safe }}
    </div>
    {% if comment.is_approved %}
        <span class="status approved">Approved</span>
    {% else %}
        <span class="status pending">Pending</span>
    {% endif %}
</div>

<div class="post-content">
    {{ post.content|safe }}
    
    <div class="post-excerpt">
        <p>{{ post.content|striptags|truncatewords:30 }}</p>
        <a href="{% url 'blog:post_detail' post.slug %}">Read More</a>
    </div>
</div>
```

---

৫৭.8 Custom Filters

৫৭.৮.১ Simple Custom Filter

```python
# templatetags/custom_filters.py
from django import template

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

@register.filter
def split(value, arg):
    """Split string by argument."""
    return value.split(arg)

@register.filter
def join_with(value, arg):
    """Join list with argument."""
    return arg.join(value)
```

৫৭.৮.২ Custom Filter ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<p>Price: {{ price|format_currency }}</p>
<p>Excerpt: {{ text|excerpt:50 }}</p>
<p>Rating: {{ rating|stars }}</p>
<p>5 × 3 = {{ 5|multiply:3 }}</p>
<p>4 is even: {{ 4|is_even }}</p>
<p>{{ text|custom_upper }}</p>

<!-- Example -->
<div class="product">
    <h3>{{ product.name|title }}</h3>
    <p class="price">{{ product.price|format_currency }}</p>
    <p class="rating">{{ product.rating|stars }}</p>
    <p class="excerpt">{{ product.description|excerpt:100 }}</p>
</div>
```

৫৭.৮.3 Filter with Context

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def user_avatar(user):
    """Get user avatar URL."""
    if hasattr(user, 'profile') and user.profile.avatar:
        return user.profile.avatar.url
    return '/static/images/default-avatar.png'

@register.filter
def can_edit(user, obj):
    """Check if user can edit object."""
    if user.is_superuser:
        return True
    if hasattr(obj, 'author') and obj.author == user:
        return True
    return False

@register.filter
def get_display_name(user):
    """Get user display name."""
    if user.is_authenticated:
        return user.get_full_name() or user.username
    return 'Guest'

# Template
{% load custom_filters %}

<img src="{{ user|user_avatar }}" alt="Avatar">
<p>Display name: {{ user|get_display_name }}</p>
{% if user|can_edit:post %}
    <a href="{% url 'blog:post_edit' post.slug %}">Edit</a>
{% endif %}
```

---

৫৭.9 Filter Chaining

৫৭.৯.১ Multiple Filters

```html
<!-- Basic Chaining -->
{{ text|striptags|truncatewords:20|title }}
<!-- Order: striptags → truncatewords → title -->

<!-- Date Chaining -->
{{ date|date:"F d, Y"|upper }}
<!-- Order: date → upper -->

<!-- String Chaining -->
{{ text|truncatechars:100|lower }}
<!-- Order: truncatechars → lower -->

<!-- Example -->
<p>{{ post.content|striptags|truncatewords:30|linebreaks }}</p>
<p>{{ user.name|default:"Guest"|title }}</p>
<p>{{ date|date:"F d, Y"|upper }}</p>
```

৫৭.৯.2 Complex Chaining

```html
<!-- Complex Chaining Example -->
<div class="post-excerpt">
    {{ post.content|striptags|truncatewords:20|title|linebreaks }}
</div>

<div class="comment-meta">
    By {{ comment.author.get_full_name|default:comment.author.username|title }}
    on {{ comment.created_at|date:"F d, Y"|upper }}
</div>

<div class="product-price">
    ${{ product.price|floatformat:2 }} 
    (Save {{ product.discount|floatformat }}%)
</div>
```

---

৫৭.10 Filter Arguments

৫৭.১০.১ String Arguments

```html
<!-- String Argument -->
{{ text|truncatewords:20 }}
{{ text|truncatechars:50 }}
{{ text|slice:"0:10" }}

<!-- Multiple Arguments -->
{{ list|join:", " }}
{{ text|truncatechars:100|upper }}

<!-- Example -->
<p>{{ post.content|truncatewords:30 }}</p>
<p>{{ post.content|truncatechars:100 }}</p>
<p>{{ tags|join:", " }}</p>
```

৫৭.১০.2 Integer Arguments

```html
<!-- Integer Argument -->
{{ number|floatformat:2 }}
{{ number|add:5 }}
{{ list|slice:":3" }}

<!-- Example -->
<p>${{ product.price|floatformat:2 }}</p>
<p>{{ product.rating|floatformat:1 }}</p>
<p>{{ total|add:10 }}</p>
```

---

৫৭.11 Filters-এর ব্যবহারিক উদাহরণ

৫৭.১১.১ Complete Blog Template with Filters

```html
<!-- blog/detail.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}{{ post.title|title }} - {{ block.super }}{% endblock %}

{% block meta %}
    <meta name="description" content="{{ post.content|striptags|truncatewords:20 }}">
    <meta property="og:title" content="{{ post.title|title }}">
    <meta property="og:description" content="{{ post.content|striptags|truncatewords:20 }}">
    {% if post.image %}
        <meta property="og:image" content="{{ post.image.url }}">
    {% endif %}
{% endblock %}

{% block content %}
    <article class="post-detail">
        <header class="post-header">
            <h1>{{ post.title|title }}</h1>
            
            <div class="post-meta">
                <span class="author">
                    By {{ post.author.get_full_name|default:post.author.username|title }}
                </span>
                <span class="date">
                    {{ post.created_at|date:"F d, Y" }}
                </span>
                <span class="category">
                    <a href="{% url 'blog:category' post.category.slug %}">
                        {{ post.category.name|title }}
                    </a>
                </span>
                <span class="reading-time">
                    {% with post.content|wordcount as words %}
                        {{ words|add:100|divide:200 }} min read
                    {% endwith %}
                </span>
                <span class="comments">
                    {{ post.comments.count }} comment{{ post.comments.count|pluralize }}
                </span>
            </div>
            
            {% if post.image %}
                <img src="{{ post.image.url }}" alt="{{ post.title|title }}" class="featured-image">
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
                            #{{ tag.name|lower }}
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
                        <span class="author">{{ comment.author.get_full_name|default:comment.author.username|title }}</span>
                        <span class="date">{{ comment.created_at|date:"F d, Y" }}</span>
                    </div>
                    <div class="comment-content">
                        {{ comment.content|linebreaks|urlize|safe }}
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

· Template Filter Variable-এর মান ফরম্যাট বা পরিবর্তন করে
· Syntax: {{ variable|filter }}
· String Filters: upper, lower, title, truncatewords, truncatechars, default, join, slice, slugify, striptags, linebreaks, urlize
· Number Filters: floatformat, add, filesizeformat
· Date Filters: date, time, timesince, timeuntil, naturalday, naturaltime
· List Filters: join, length, first, last, random, dictsort
· HTML Filters: escape, safe, striptags, linebreaks
· Custom Filters: নিজের Filter তৈরি করা যায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Filter-এ স্পেস {{ var\|filter }}
Argument ভুল {{ var\|filter:"arg" }}
Chain Order ভুল সঠিক অর্ডার মেনে চলুন
safe Filter Overuse সাবধান! XSS Risk
Custom Filter Load ভুলে যাওয়া {% load %} ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Filter Chain ব্যবহার করুন: একাধিক Filter একসাথে ব্যবহার করুন।

```html
{{ text|striptags|truncatewords:20|title }}
```

২. default Filter ব্যবহার করুন: Variable না থাকলে Default Value দেখান।

```html
<p>{{ user.name|default:"Guest" }}</p>
```

৩. date Filter ব্যবহার করুন: Date ফরম্যাট করতে।

```html
{{ post.created_at|date:"F d, Y" }}
```

---

🏋️ ব্যায়াম (Exercises)

১. upper Filter ব্যবহার করে Text বড় করুন।

২. truncatewords Filter ব্যবহার করে Text ট্রাঙ্কেট করুন।

৩. date Filter ব্যবহার করে Date ফরম্যাট করুন।

৪. join Filter ব্যবহার করে List যোগ করুন।

৫. Custom Filter তৈরি করুন যা Text-কে Reverse করে।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Filter Demo

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def multiply(value, arg):
    try:
        return float(value) * float(arg)
    except:
        return value

@register.filter
def format_currency(value):
    try:
        return f"${float(value):,.2f}"
    except:
        return value

@register.filter
def stars(value):
    try:
        rating = float(value)
        full = int(rating)
        half = rating - full >= 0.5
        empty = 5 - full - (1 if half else 0)
        return '★' * full + ('½' if half else '') + '☆' * empty
    except:
        return '☆☆☆☆☆'
```

```html
<!-- filter_demo.html -->
{% extends 'base.html' %}
{% load custom_filters %}

{% block content %}
    <div class="filter-demo">
        <h1>Template Filter Demo</h1>
        
        <section>
            <h2>String Filters</h2>
            <p>Upper: {{ "hello"|upper }}</p>
            <p>Lower: {{ "HELLO"|lower }}</p>
            <p>Title: {{ "hello world"|title }}</p>
            <p>Truncate: {{ long_text|truncatewords:10 }}</p>
        </section>
        
        <section>
            <h2>Number Filters</h2>
            <p>Floatformat: {{ 3.14159|floatformat:2 }}</p>
            <p>Currency: {{ 1234.56|format_currency }}</p>
            <p>Multiply: {{ 5|multiply:3 }}</p>
        </section>
        
        <section>
            <h2>Date Filters</h2>
            <p>Date: {{ date|date:"F d, Y" }}</p>
            <p>Time: {{ date|time:"H:i:s" }}</p>
            <p>Timesince: {{ date|timesince }}</p>
        </section>
        
        <section>
            <h2>List Filters</h2>
            <p>Join: {{ list|join:", " }}</p>
            <p>Length: {{ list|length }}</p>
            <p>First: {{ list|first }}</p>
            <p>Random: {{ list|random }}</p>
        </section>
        
        <section>
            <h2>Custom Filters</h2>
            <p>Stars: {{ 4.5|stars }}</p>
            <p>Format Currency: {{ 1234.56|format_currency }}</p>
        </section>
    </div>
{% endblock %}
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Template Filters:

```html
<!-- courses/detail.html -->
{% extends 'base.html' %}
{% load static %}

{% block title %}{{ course.title|title }} - Skillion{% endblock %}

{% block content %}
    <div class="course-detail">
        <header class="course-header">
            <h1>{{ course.title|title }}</h1>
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
                    {{ course.enrollment_count }} student{{ course.enrollment_count|pluralize }}
                </span>
                <span class="rating">
                    ★ {{ course.rating|floatformat:1 }}
                    ({{ course.review_count }} review{{ course.review_count|pluralize }})
                </span>
                <span class="level">{{ course.level|title }}</span>
                <span class="duration">
                    {{ course.duration }} hour{{ course.duration|pluralize }}
                </span>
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
                <h2>Curriculum ({{ course.lessons.count }} lesson{{ course.lessons.count|pluralize }})</h2>
                {% for lesson in course.lessons.all %}
                    <div class="lesson {% cycle 'odd' 'even' %}">
                        <span class="lesson-number">{{ forloop.counter }}.</span>
                        <span class="lesson-title">{{ lesson.title|title }}</span>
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
                            <span class="author">{{ review.author.get_full_name|default:review.author.username|title }}</span>
                            <span class="rating">★ {{ review.rating }}</span>
                            <span class="date">{{ review.created_at|date:"F d, Y" }}</span>
                        </div>
                        <p>{{ review.content|linebreaks|urlize|safe }}</p>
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

প্রশ্ন ১: Template Filter কী?

উত্তর: Template Filter হলো DTL-এর একটি উপাদান যা Variable-এর মান ফরম্যাট বা পরিবর্তন করে। Syntax: {{ variable|filter }}।

---

প্রশ্ন ২: upper এবং lower Filter-এর মধ্যে পার্থক্য কী?

উত্তর: upper Text-কে বড় হাতের অক্ষরে রূপান্তর করে, lower ছোট হাতের অক্ষরে রূপান্তর করে।

---

প্রশ্ন ৩: truncatewords এবং truncatechars-এর মধ্যে পার্থক্য কী?

উত্তর: truncatewords নির্দিষ্ট সংখ্যক শব্দের পরে ট্রাঙ্কেট করে, truncatechars নির্দিষ্ট সংখ্যক অক্ষরের পরে ট্রাঙ্কেট করে।

---

প্রশ্ন ৪: date Filter কী করে?

উত্তর: date Filter Date ফরম্যাট করে। যেমন: {{ date|date:"F d, Y" }}।

---

প্রশ্ন ৫: safe Filter কী করে?

উত্তর: safe Filter HTML Escape বন্ধ করে। Content নিরাপদ হলে ব্যবহার করা উচিত (সাবধান!)।

---

প্রশ্ন ৬: Custom Filter কীভাবে তৈরি করবেন?

উত্তর: templatetags/ ফোল্ডারে Python ফাইল তৈরি করে @register.filter ব্যবহার করতে হয়।

---

প্রশ্ন ৭: Filter Chain কী?

উত্তর: Filter Chain হলো একাধিক Filter একসাথে ব্যবহার করা। যেমন: {{ text|striptags|truncatewords:20|title }}।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৫৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 57 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই