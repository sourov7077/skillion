অধ্যায় ৬৩: Custom Template Filters

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Custom Template Tags সম্পর্কে বিস্তারিত জানলাম। এখন Custom Template Filters (কাস্টম টেমপ্লেট ফিল্টার) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Custom Template Filters হলো Django-র একটি শক্তিশালী ফিচার যা আপনাকে নিজের ফিল্টার (Filter) তৈরি করতে দেয়। এই অধ্যায়ে আমরা Custom Template Filters-এর প্রতিটি দিক, প্রতিটি টাইপ, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Custom Filter কী এবং কেন এটি দরকার
• Filter Structure
• @register.filter
• Filter with Arguments
• Filter with Default Arguments
• Filter with Context
• Filter with Multiple Arguments
• Filter Chaining
• Filter-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬৩.১ Custom Filter কী?

৬৩.১.১ Custom Filter-এর সংজ্ঞা

Custom Template Filter (কাস্টম টেমপ্লেট ফিল্টার) হলো Django-র একটি বৈশিষ্ট্য যা আপনাকে নিজের ফিল্টার (Filter) তৈরি করতে দেয়। এটি Built-in Filters-এর মতো কাজ করে কিন্তু আপনার প্রয়োজনে কাস্টমাইজ করা যায়।

সহজ ভাষায়: Custom Filter হলো নিজের তৈরি ফিল্টার যা Template-এ Variable-এ প্রয়োগ করা যায়—ঠিক Django-র Built-in Filters-এর মতো (যেমন: upper, lower, date)।

৬৩.১.2 Custom Filter-এর সাদৃশ্য (Analogy)

Custom Filter বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি কাঁচা ডেটা (Raw Data) আছে। Built-in Filters হলো স্ট্যান্ডার্ড টুলস—যেমন: "বড় হাতের অক্ষরে রূপান্তর" (upper), "ছোট হাতের অক্ষরে রূপান্তর" (lower)। কিন্তু আপনি চান আপনার নিজের কাস্টম টুল—যেমন: "টাকার ফরম্যাট" (currency), "তারকা রেটিং" (stars)।

Custom Filter ঠিক তেমনই—আপনি নিজের তৈরি ফিল্টার যোগ করতে পারেন।

৬৩.১.3 Custom Filter-এর প্রকারভেদ

```
Custom Template Filters
│
├── Basic Filter
│   └── (একটি Argument)
│
├── Filter with Arguments
│   └── (একাধিক Argument)
│
├── Filter with Default Arguments
│   └── (Default Value)
│
├── Filter with Context
│   └── (Context অ্যাক্সেস)
│
└── Filter with Multiple Arguments
    └── (Tuple/List Argument)
```

৬৩.১.4 Custom Filter-এর ব্যবহার

ব্যবহার উদাহরণ
Currency Format `{{ price
Stars Rating `{{ rating
Excerpt `{{ text
Multiplication `{{ value

---

৬৩.2 Filter Structure

৬৩.২.১ Directory Structure

```
myapp/
├── templatetags/
│   ├── __init__.py
│   └── custom_filters.py
├── models.py
└── views.py
```

৬৩.২.২ Basic Filter Structure

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def upper(value):
    """Convert to uppercase."""
    return value.upper()

@register.filter
def currency(value):
    """Format as currency."""
    return f"${value:,.2f}"

@register.filter
def multiply(value, arg):
    """Multiply value by arg."""
    return value * arg
```

৬৩.২.৩ Filter Structure-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django import template
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Template Module ইম্পোর্ট করার জন্য।

───────────
Line: register = template.Library()
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Register Object তৈরি করার জন্য।

───────────
Line: @register.filter
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Function-কে Filter হিসেবে Register করার জন্য।

───────────
Word 1: @register.filter
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Filter Decorator
উদ্দেশ্য: Custom Filter তৈরি করার জন্য

───────────
Line: def upper(value):
──────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Function তৈরি করার জন্য।

───────────
Word 1: value
━━━━━━━━━━━━━━━
অর্থ: Filter Input
উদ্দেশ্য: Variable-এর মান
Type: যেকোনো ডেটা টাইপ

───────────
Line: return value.upper()
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Logic Implement করার জন্য।

───────────
Line: def currency(value):
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Function তৈরি করার জন্য।

───────────
Line: return f"${value:,.2f}"
─────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Logic Implement করার জন্য।

───────────
Line: def multiply(value, arg):
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Argument সহ Filter তৈরি করার জন্য。

───────────
Word 1: arg
━━━━━━━━━━━━━
অর্থ: Filter Argument
উদ্দেশ্য: Filter-এ Argument

---

৬৩.3 Basic Filter

৬৩.৩.১ Simple Filter তৈরি করা

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def reverse_string(value):
    """Reverse a string."""
    return value[::-1]

@register.filter
def capitalize_first(value):
    """Capitalize first letter."""
    if value:
        return value[0].upper() + value[1:]
    return value

@register.filter
def word_count(value):
    """Count words in text."""
    if not value:
        return 0
    return len(value.split())

@register.filter
def is_odd(value):
    """Check if number is odd."""
    try:
        return value % 2 != 0
    except (ValueError, TypeError):
        return False

@register.filter
def is_even(value):
    """Check if number is even."""
    try:
        return value % 2 == 0
    except (ValueError, TypeError):
        return False
```

৬৩.৩.2 Basic Filter ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<p>Reverse: {{ "hello"|reverse_string }}</p>
<p>Capitalize: {{ "hello world"|capitalize_first }}</p>
<p>Word Count: {{ "Hello World Python"|word_count }}</p>
<p>5 is odd: {{ 5|is_odd }}</p>
<p>4 is even: {{ 4|is_even }}</p>
```

৬৩.৩.3 Basic Filter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: @register.filter
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Register করার জন্য।

───────────
Line: def reverse_string(value):
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Function তৈরি করার জন্য।

───────────
Line: return value[::-1]
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
String Reverse করার Logic।

───────────
Line: {{ "hello"|reverse_string }}
──────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter প্রয়োগ করার জন্য।

───────────
Word 1: "hello"
━━━━━━━━━━━━━━━━
অর্থ: Input Value
উদ্দেশ্য: Filter-এ Input

───────────
Word 2: |
━━━━━━━━━━━━━━━
অর্থ: Filter Operator
উদ্দেশ্য: Filter প্রয়োগ করার জন্য

───────────
Word 3: reverse_string
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Filter Name
উদ্দেশ্য: কোন Filter প্রয়োগ করতে হবে তা নির্ধারণ করে

---

৬৩.4 Filter with Arguments

৬৩.৪.১ Argument সহ Filter তৈরি করা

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
def divide(value, arg):
    """Divide value by arg."""
    try:
        if float(arg) == 0:
            return value
        return float(value) / float(arg)
    except (ValueError, TypeError):
        return value

@register.filter
def add(value, arg):
    """Add arg to value."""
    try:
        return float(value) + float(arg)
    except (ValueError, TypeError):
        return value

@register.filter
def subtract(value, arg):
    """Subtract arg from value."""
    try:
        return float(value) - float(arg)
    except (ValueError, TypeError):
        return value

@register.filter
def truncate(value, length):
    """Truncate text to specified length."""
    if not value:
        return value
    try:
        length = int(length)
        if len(value) <= length:
            return value
        return value[:length].rsplit(' ', 1)[0] + '...'
    except (ValueError, TypeError):
        return value
```

৬৩.৪.2 Argument সহ Filter ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<p>5 × 3 = {{ 5|multiply:3 }}</p>
<p>10 ÷ 2 = {{ 10|divide:2 }}</p>
<p>5 + 3 = {{ 5|add:3 }}</p>
<p>10 - 3 = {{ 10|subtract:3 }}</p>
<p>{{ long_text|truncate:50 }}</p>
```

৬৩.৪.3 Argument সহ Filter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def multiply(value, arg):
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Argument সহ Filter তৈরি করার জন্য।

───────────
Word 1: value
━━━━━━━━━━━━━━━
অর্থ: Filter Input
উদ্দেশ্য: Variable-এর মান

───────────
Word 2: arg
━━━━━━━━━━━━━
অর্থ: Filter Argument
উদ্দেশ্য: Filter-এ Argument

───────────
Line: return float(value) * float(arg)
──────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Filter Logic Implement করার জন্য।

───────────
Line: {{ 5|multiply:3 }}
────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Argument সহ Filter প্রয়োগ করার জন্য।

───────────
Word 1: 5
━━━━━━━━━━━
অর্থ: Input Value

───────────
Word 2: |
━━━━━━━━━━━━━━━
অর্থ: Filter Operator

───────────
Word 3: multiply:3
━━━━━━━━━━━━━━━━━
অর্থ: Filter Name:Argument
উদ্দেশ্য: Filter এবং Argument

---

৬৩.5 Filter with Default Arguments

৬৩.৫.১ Default Argument সহ Filter তৈরি করা

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def truncate(value, length=100):
    """Truncate text to specified length (default 100)."""
    if not value:
        return value
    try:
        length = int(length)
        if len(value) <= length:
            return value
        return value[:length].rsplit(' ', 1)[0] + '...'
    except (ValueError, TypeError):
        return value

@register.filter
def excerpt(value, length=50):
    """Create excerpt (default 50)."""
    if not value:
        return value
    try:
        length = int(length)
        if len(value) <= length:
            return value
        return value[:length] + '...'
    except (ValueError, TypeError):
        return value

@register.filter
def currency(value, symbol='$'):
    """Format currency with symbol (default $)."""
    try:
        return f"{symbol}{float(value):,.2f}"
    except (ValueError, TypeError):
        return value

@register.filter
def pluralize(value, suffix='s'):
    """Add plural suffix (default s)."""
    try:
        if int(value) != 1:
            return suffix
        return ''
    except (ValueError, TypeError):
        return ''
```

৬৩.৫.2 Default Argument সহ Filter ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<p>{{ long_text|truncate }}</p>
<p>{{ long_text|truncate:50 }}</p>
<p>{{ text|excerpt }}</p>
<p>{{ text|excerpt:30 }}</p>
<p>{{ price|currency }}</p>
<p>{{ price|currency:'£' }}</p>
<p>{{ count|pluralize }}</p>
<p>{{ count|pluralize:'es' }}</p>
```

৬৩.৫.3 Default Argument Filter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def truncate(value, length=100):
──────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Default Argument সহ Filter তৈরি করার জন্য।

───────────
Word 1: length=100
━━━━━━━━━━━━━━━━━
অর্থ: Default Argument
উদ্দেশ্য: Argument না দিলে Default Value ব্যবহার করে

───────────
Line: {{ long_text|truncate }}
──────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Default Argument সহ Filter প্রয়োগ করার জন্য।

───────────
Line: {{ long_text|truncate:50 }}
─────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Custom Argument সহ Filter প্রয়োগ করার জন্য।

---

৬৩.6 Filter with Context

৬৩.৬.১ Context সহ Filter তৈরি করা

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def user_name(user):
    """Get user display name."""
    if not user:
        return 'Guest'
    if user.is_authenticated:
        return user.get_full_name() or user.username
    return 'Guest'

@register.filter
def user_avatar(user):
    """Get user avatar URL."""
    if not user or not user.is_authenticated:
        return '/static/images/default-avatar.png'
    if hasattr(user, 'profile') and user.profile.avatar:
        return user.profile.avatar.url
    return '/static/images/default-avatar.png'

@register.filter
def can_edit(user, obj):
    """Check if user can edit object."""
    if not user or not user.is_authenticated:
        return False
    if user.is_superuser:
        return True
    if hasattr(obj, 'author') and obj.author == user:
        return True
    if hasattr(obj, 'user') and obj.user == user:
        return True
    return False

@register.filter
def is_owner(user, obj):
    """Check if user is owner of object."""
    if not user or not user.is_authenticated:
        return False
    if hasattr(obj, 'author'):
        return obj.author == user
    if hasattr(obj, 'user'):
        return obj.user == user
    return False

@register.filter
def get_relative_url(request, path):
    """Get relative URL."""
    if request and request.path:
        return request.path + path
    return path
```

৬৩.৬.2 Context সহ Filter ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<p>Welcome, {{ user|user_name }}!</p>
<img src="{{ user|user_avatar }}" alt="Avatar">

{% if user|can_edit:post %}
    <a href="{% url 'post_edit' post.slug %}">Edit</a>
    <a href="{% url 'post_delete' post.slug %}">Delete</a>
{% endif %}

{% if user|is_owner:post %}
    <p>You are the owner of this post.</p>
{% endif %}
```

৬৩.৬.3 Context Filter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def user_name(user):
─────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User Object নিয়ে কাজ করার Filter তৈরি করার জন্য।

───────────
Line: if not user or not user.is_authenticated:
───────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User Authenticated কিনা চেক করার জন্য।

───────────
Line: return user.get_full_name() or user.username
───────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User Display Name রিটার্ন করার জন্য。

───────────
Line: {{ user|user_name }}
──────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
User Object-এ Filter প্রয়োগ করার জন্য।

───────────
Line: def can_edit(user, obj):
──────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Multiple Arguments সহ Filter তৈরি করার জন্য。

───────────
Line: {{ user|can_edit:post }}
──────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Multiple Arguments সহ Filter প্রয়োগ করার জন্য।

---

৬৩.7 Filter with Multiple Arguments

৬৩.৭.১ Multiple Arguments Filter তৈরি করা

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def replace(value, args):
    """Replace multiple characters in string."""
    # args format: "old,new" or "old1,new1;old2,new2"
    try:
        if ';' in args:
            # Multiple replacements
            for pair in args.split(';'):
                old, new = pair.split(',')
                value = value.replace(old, new)
        else:
            old, new = args.split(',')
            value = value.replace(old, new)
        return value
    except (ValueError, TypeError):
        return value

@register.filter
def slice_range(value, args):
    """Slice list with start, end, step."""
    try:
        start, end, step = args.split(',')
        start = int(start) if start else 0
        end = int(end) if end else len(value)
        step = int(step) if step else 1
        return value[start:end:step]
    except (ValueError, TypeError):
        return value

@register.filter
def format_date(value, format_string):
    """Format date with custom format."""
    try:
        from datetime import datetime
        if isinstance(value, datetime):
            return value.strftime(format_string)
        return value
    except:
        return value

@register.filter
def join_with(value, args):
    """Join list with custom separator and prefix/suffix."""
    try:
        separator, prefix, suffix = args.split(',')
        return prefix + separator.join(value) + suffix
    except (ValueError, TypeError):
        return value
```

৬৩.৭.2 Multiple Arguments Filter ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<p>{{ "Hello World"|replace:" ,-" }}</p>
<p>{{ "Hello World"|replace:" ,-;o,0" }}</p>
<p>{{ list|slice_range:"1,4,1" }}</p>
<p>{{ date|format_date:"%Y-%m-%d" }}</p>
<p>{{ list|join_with:",, ," }}</p>
```

৬৩.৭.3 Multiple Arguments Filter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: def replace(value, args):
───────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Multiple Arguments সহ Filter তৈরি করার জন্য।

───────────
Line: if ';' in args:
─────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Multiple Replacements চেক করার জন্য।

───────────
Line: old, new = pair.split(',')
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Argument Parsing করার জন্য।

───────────
Line: {{ "Hello World"|replace:" ,-" }}
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Multiple Arguments সহ Filter প্রয়োগ করার জন্য।

───────────
Word 1: "Hello World"
━━━━━━━━━━━━━━━━━━━
অর্থ: Input Value

───────────
Word 2: |
━━━━━━━━━━━━━━━
অর্থ: Filter Operator

───────────
Word 3: replace:" ,-"
━━━━━━━━━━━━━━━━━━━
অর্থ: Filter:Arguments
উদ্দেশ্য: Filter এবং Arguments (space → -, comma → -)

---

৬৩.8 Filter Chaining

৬৩.৮.১ Filter Chaining Example

```python
# templatetags/custom_filters.py
from django import template

register = template.Library()

@register.filter
def remove_html(value):
    """Remove HTML tags."""
    import re
    return re.sub(r'<[^>]+>', '', value)

@register.filter
def truncate(value, length=100):
    """Truncate text."""
    if len(value) <= length:
        return value
    return value[:length].rsplit(' ', 1)[0] + '...'

@register.filter
def highlight(value, word):
    """Highlight word in text."""
    return value.replace(word, f'<mark>{word}</mark>')

@register.filter
def currency(value):
    """Format currency."""
    return f"${value:,.2f}"

@register.filter
def add_tax(value, tax_rate=0.10):
    """Add tax to price."""
    return value * (1 + tax_rate)
```

৬৩.৮.২ Filter Chaining ব্যবহার

```html
<!-- Template -->
{% load custom_filters %}

<!-- Chain: remove_html → truncate → highlight -->
<p>{{ html_content|remove_html|truncate:50|highlight:"Python" }}</p>

<!-- Chain: currency → add_tax -->
<p>{{ price|currency|add_tax }}</p>

<!-- Chain: remove_html → truncate → title -->
<p>{{ content|remove_html|truncate:100|title }}</p>

<!-- Chain: multiple filters -->
<p>{{ text|striptags|truncatewords:20|title }}</p>
```

৬৩.৮.3 Filter Chaining-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: {{ html_content|remove_html|truncate:50|highlight:"Python" }}
────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক Filter Chain করার জন্য।

───────────
Flow:

1. html_content → remove_html → HTML Tags সরায়
2. → truncate:50 → ৫০ অক্ষরে ট্রাঙ্কেট করে
3. → highlight:"Python" → "Python" শব্দটি Highlight করে

───────────
Word 1: html_content
━━━━━━━━━━━━━━━━━━━
অর্থ: Input Value

───────────
Word 2: |remove_html
━━━━━━━━━━━━━━━━━━━
অর্থ: First Filter

───────────
Word 3: |truncate:50
━━━━━━━━━━━━━━━━━━━
অর্থ: Second Filter with Argument

───────────
Word 4: |highlight:"Python"
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Third Filter with Argument

---

৬৩.9 Custom Filter-এর ব্যবহারিক উদাহরণ

৬৩.৯.১ Complete Blog Filters

```python
# templatetags/blog_filters.py
from django import template
import re
from datetime import datetime

register = template.Library()

@register.filter
def reading_time(text):
    """Calculate reading time in minutes."""
    if not text:
        return 0
    words = len(text.split())
    minutes = words // 200
    return max(1, minutes)

@register.filter
def excerpt(text, length=150):
    """Create excerpt from text."""
    if not text:
        return ''
    text = re.sub(r'<[^>]+>', '', text)
    if len(text) <= length:
        return text
    return text[:length].rsplit(' ', 1)[0] + '...'

@register.filter
def comment_count(post):
    """Get comment count for post."""
    return post.comments.filter(is_approved=True).count()

@register.filter
def post_count(category):
    """Get post count for category."""
    return category.posts.filter(is_published=True).count()

@register.filter
def related_posts(post, limit=5):
    """Get related posts."""
    from myapp.models import Post
    return Post.objects.filter(
        category=post.category,
        is_published=True
    ).exclude(id=post.id)[:limit]

@register.filter
def format_date(date, format_string='%B %d, %Y'):
    """Format date with custom format."""
    if isinstance(date, datetime):
        return date.strftime(format_string)
    return date

@register.filter
def get_author_name(author):
    """Get author display name."""
    if author:
        return author.get_full_name() or author.username
    return 'Unknown'

@register.filter
def get_avatar_url(author):
    """Get author avatar URL."""
    if author and hasattr(author, 'profile') and author.profile.avatar:
        return author.profile.avatar.url
    return '/static/images/default-avatar.png'

@register.filter
def get_first_image(content):
    """Get first image URL from content."""
    if not content:
        return ''
    match = re.search(r'<img.*?src=["\'](.*?)["\']', content)
    if match:
        return match.group(1)
    return ''
```

৬৩.৯.2 Blog Filters ব্যবহার

```html
<!-- blog/detail.html -->
{% extends 'base.html' %}
{% load blog_filters %}

{% block content %}
    <article class="post-detail">
        <h1>{{ post.title }}</h1>
        
        <div class="post-meta">
            <img src="{{ post.author|get_avatar_url }}" alt="{{ post.author|get_author_name }}" class="author-avatar">
            <span class="author">{{ post.author|get_author_name }}</span>
            <span class="date">{{ post.created_at|format_date:"F d, Y" }}</span>
            <span class="reading-time">{{ post.content|reading_time }} min read</span>
            <span class="comments">{{ post|comment_count }} comments</span>
        </div>
        
        {% if post.content|get_first_image %}
            <img src="{{ post.content|get_first_image }}" alt="{{ post.title }}" class="featured-image">
        {% endif %}
        
        <div class="post-content">
            {{ post.content|safe }}
        </div>
        
        <div class="post-footer">
            <div class="category">
                <span>Category:</span>
                <a href="{% url 'blog:category' post.category.slug %}">{{ post.category.name }}</a>
                <span>({{ post.category|post_count }} posts)</span>
            </div>
            
            <div class="tags">
                <span>Tags:</span>
                {% for tag in post.tags.all %}
                    <a href="{% url 'blog:tag' tag.slug %}">#{{ tag.name }}</a>
                {% endfor %}
            </div>
        </div>
        
        <div class="related-posts">
            <h3>Related Posts</h3>
            {% for related in post|related_posts:3 %}
                <div class="related-post">
                    <a href="{% url 'blog:detail' related.slug %}">
                        <h4>{{ related.title }}</h4>
                        <p>{{ related.content|excerpt:100 }}</p>
                    </a>
                </div>
            {% empty %}
                <p>No related posts.</p>
            {% endfor %}
        </div>
    </article>
{% endblock %}
```

---

───────────

📝 সারাংশ (Summary)

· Custom Filter নিজের তৈরি Filter
· @register.filter Filter Register করার জন্য
· Filter with Arguments Argument সহ Filter
· Filter with Default Arguments Default Argument সহ Filter
· Filter with Context Context অ্যাক্সেস সহ Filter
· Filter with Multiple Arguments একাধিক Argument সহ Filter
· Filter Chaining একাধিক Filter Chain করা যায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
__init__.py ভুলে যাওয়া templatetags/ ফোল্ডারে প্রয়োজন
register ভুলে যাওয়া register = template.Library()
{% load %} ভুলে যাওয়া Template-এ Load করতে হবে
Argument Type ভুল TypeError Handle করুন
Return Type ভুল Appropriate Return করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Error Handling করুন: try-except ব্যবহার করুন।

```python
@register.filter
def safe_divide(value, arg):
    try:
        return float(value) / float(arg)
    except (ValueError, TypeError, ZeroDivisionError):
        return value
```

২. Default Argument ব্যবহার করুন: Flexible Filter-এর জন্য।

```python
@register.filter
def truncate(value, length=100):
    # ...
```

৩. Filter Chaining ব্যবহার করুন: Complex Transformation-এর জন্য।

```html
{{ text|striptags|truncatewords:20|title }}
```

---

🏋️ ব্যায়াম (Exercises)

১. String Reverse করার Filter তৈরি করুন।

২. Multiply করার Filter তৈরি করুন (Argument সহ)।

৩. Default Argument সহ Truncate Filter তৈরি করুন।

৪. User Display Name দেখানোর Filter তৈরি করুন।

৫. Multiple Arguments সহ Replace Filter তৈরি করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Complete Filter Library

```python
# templatetags/filters.py
from django import template
import re
from datetime import datetime

register = template.Library()

# String Filters
@register.filter
def reverse_string(value):
    return value[::-1]

@register.filter
def title_case(value):
    return value.title()

@register.filter
def camel_case(value):
    words = value.split()
    return words[0].lower() + ''.join(w.capitalize() for w in words[1:])

@register.filter
def snake_case(value):
    return re.sub(r'(?<!^)(?=[A-Z])', '_', value).lower()

# Number Filters
@register.filter
def currency(value, symbol='$'):
    try:
        return f"{symbol}{float(value):,.2f}"
    except:
        return value

@register.filter
def percentage(value, total):
    try:
        return (float(value) / float(total)) * 100
    except:
        return 0

@register.filter
def add_tax(value, tax_rate=0.10):
    try:
        return value * (1 + tax_rate)
    except:
        return value

# Date Filters
@register.filter
def format_date(value, format_string='%B %d, %Y'):
    if isinstance(value, datetime):
        return value.strftime(format_string)
    return value

@register.filter
def time_ago(value):
    from django.utils.timesince import timesince
    return timesince(value)

# List Filters
@register.filter
def first(value):
    if value:
        return value[0]
    return None

@register.filter
def last(value):
    if value:
        return value[-1]
    return None

@register.filter
def chunk(value, size):
    size = int(size)
    return [value[i:i+size] for i in range(0, len(value), size)]

# User Filters
@register.filter
def display_name(user):
    if user and user.is_authenticated:
        return user.get_full_name() or user.username
    return 'Guest'

@register.filter
def can_edit(user, obj):
    if not user or not user.is_authenticated:
        return False
    if user.is_superuser:
        return True
    if hasattr(obj, 'author') and obj.author == user:
        return True
    return False
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Custom Filters:

```python
# templatetags/skillion_filters.py
from django import template
from courses.models import Enrollment

register = template.Library()

@register.filter
def get_enrollment_progress(enrollment):
    """Get progress percentage for enrollment."""
    total = enrollment.course.lessons.count()
    completed = enrollment.completed_lessons.count()
    if total == 0:
        return 0
    return int((completed / total) * 100)

@register.filter
def is_enrolled(user, course):
    """Check if user is enrolled in course."""
    if not user or not user.is_authenticated:
        return False
    return Enrollment.objects.filter(
        student=user.student,
        course=course
    ).exists()

@register.filter
def get_course_progress(user, course):
    """Get course progress for user."""
    if not user or not user.is_authenticated:
        return 0
    enrollment = Enrollment.objects.filter(
        student=user.student,
        course=course
    ).first()
    if enrollment:
        return enrollment|get_enrollment_progress
    return 0

@register.filter
def format_price(price):
    """Format price with currency symbol."""
    if price == 0:
        return 'Free'
    return f"${price:,.2f}"

@register.filter
def get_course_count(category):
    """Get course count for category."""
    return category.courses.filter(is_active=True).count()

@register.filter
def get_student_count(course):
    """Get student count for course."""
    return course.enrollment_set.count()

@register.filter
def get_rating_stars(rating):
    """Convert rating to stars."""
    try:
        rating = float(rating)
        full = int(rating)
        half = rating - full >= 0.5
        empty = 5 - full - (1 if half else 0)
        return '★' * full + ('½' if half else '') + '☆' * empty
    except:
        return '☆☆☆☆☆'
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Custom Filter কী?

উত্তর: Custom Filter হলো নিজের তৈরি Filter যা Template-এ Variable-এ প্রয়োগ করা যায়।

---

প্রশ্ন ২: Filter-এ Argument কীভাবে পাঠাবেন?

উত্তর: {{ value|filter:argument }} সিনট্যাক্স ব্যবহার করে।

---

প্রশ্ন ৩: Default Argument সহ Filter কীভাবে তৈরি করবেন?

উত্তর: Function-এ Default Value দিয়ে। যেমন: def truncate(value, length=100):

---

প্রশ্ন ৪: Filter-এ Context কীভাবে অ্যাক্সেস করবেন?

উত্তর: Filter-এ সরাসরি Context অ্যাক্সেস করা যায় না। কিন্তু Context থেকে Data নিয়ে Filter-এ পাঠানো যায়।

---

প্রশ্ন ৫: Multiple Arguments Filter কীভাবে তৈরি করবেন?

উত্তর: Arguments কে String হিসেবে পাঠিয়ে Parse করতে হয়। যেমন: value|filter:"arg1,arg2,arg3"

---

প্রশ্ন ৬: Filter Chaining কী?

উত্তর: Filter Chaining হলো একাধিক Filter একসাথে ব্যবহার করা। যেমন: {{ value|filter1|filter2|filter3 }}

---

প্রশ্ন ৭: Custom Filter-এ Error Handling কেন দরকার?

উত্তর: Invalid Input বা TypeError এড়ানোর জন্য। try-except ব্যবহার করে Error Handle করা উচিত।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 63 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬৪-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই