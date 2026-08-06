অধ্যায় ৬৭: URL Regex

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে URL Path Converters সম্পর্কে বিস্তারিত জানলাম। এখন URL Regex (ইউআরএল রেজেক্স) সম্পর্কে অত্যন্ত বিস্তারিত জানবো। Regex (Regular Expression) হলো URL Pattern তৈরি করার একটি শক্তিশালী (Powerful) এবং নমনীয় (Flexible) উপায়। এই অধ্যায়ে আমরা URL Regex-এর প্রতিটি দিক, প্রতিটি সিনট্যাক্স, এবং প্রতিটি অপশন অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Regex কী এবং কেন এটি দরকার
• re_path() ফাংশন
• Regex Syntax
• Named Groups
• Optional Parameters
• Complex Regex Patterns
• Regex vs path()
• Regex-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৬৭.১ Regex কী?

৬৭.১.১ Regex-এর সংজ্ঞা

Regex (Regular Expression) হলো একটি প্যাটার্ন (Pattern) যা টেক্সটের সাথে ম্যাচ (Match) করতে ব্যবহৃত হয়। URL Regex হলো URL-এর সাথে ম্যাচ করার জন্য ব্যবহৃত একটি প্যাটার্ন।

সহজ ভাষায়: Regex হলো একটি সার্চ প্যাটার্ন যা URL-এর সাথে তুলনা করা হয়। এটি re_path() ফাংশনের সাথে ব্যবহার করা হয়।

৬৭.১.2 Regex-এর সাদৃশ্য (Analogy)

Regex বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি লাইব্রেরিতে বই খুঁজছেন। আপনি একটি সার্চ ফিল্টার ব্যবহার করেন—"সব বই যাদের নাম 'P' দিয়ে শুরু হয়" অথবা "সব বই যাদের নামে 'thon' আছে"।

Regex ঠিক তেমনই—এটি URL-এর সাথে ম্যাচ করার জন্য একটি ফিল্টার।

৬৭.১.3 Regex-এর প্রকারভেদ

```
Regex Characters
│
├── Literal Characters
│   └── (blog/, about/, contact/)
│
├── Character Classes
│   ├── [0-9] (Digits)
│   ├── [a-z] (Lowercase)
│   ├── [A-Z] (Uppercase)
│   └── [a-zA-Z0-9] (Alphanumeric)
│
├── Quantifiers
│   ├── * (0 or more)
│   ├── + (1 or more)
│   ├── ? (0 or 1)
│   └── {n} (Exactly n)
│
└── Groups
    ├── ( ) (Group)
    └── (?P<name>) (Named Group)
```

---

৬৭.2 re_path() ফাংশন

৬৭.২.১ re_path() Syntax

```python
re_path(route, view, kwargs=None, name=None)
```

৬৭.২.2 re_path() উদাহরণ

```python
from django.urls import re_path
from . import views

urlpatterns = [
    # Simple regex
    re_path(r'^blog/$', views.blog, name='blog'),
    
    # With parameter
    re_path(r'^blog/(?P<id>\d+)/$', views.post_detail, name='post_detail'),
    
    # With multiple parameters
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive, name='archive'),
    
    # With optional parameter
    re_path(r'^blog/(?:(?P<page>\d+)/)?$', views.blog, name='blog'),
    
    # Complex regex
    re_path(r'^user/(?P<username>[a-zA-Z0-9_]{3,20})/$', views.user_profile, name='user_profile'),
]
```

৬৭.২.3 re_path() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: from django.urls import re_path
─────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
re_path() ফাংশন ইম্পোর্ট করার জন্য।

───────────
Word 1: re_path
━━━━━━━━━━━━━━━━
অর্থ: Regex Path
উদ্দেশ্য: Regex URL Pattern তৈরি করার জন্য

───────────
Line: re_path(r'^blog/$', views.blog, name='blog')
──────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Simple Regex Pattern তৈরি করার জন্য।

───────────
Word 1: r
━━━━━━━━━━━━━
অর্থ: Raw String
উদ্দেশ্য: Escape Characters এড়ানোর জন্য
Grammar: r'pattern'

───────────
Word 2: ^
━━━━━━━━━━━━━
অর্থ: Start of String
উদ্দেশ্য: URL-এর শুরু নির্ধারণ করে

───────────
Word 3: blog/
━━━━━━━━━━━━━━━
অর্থ: Literal Text
উদ্দেশ্য: URL-এর Static অংশ

───────────
Word 4: $
━━━━━━━━━━━━━
অর্থ: End of String
উদ্দেশ্য: URL-এর শেষ নির্ধারণ করে

───────────
Line: re_path(r'^blog/(?P<id>\d+)/$', views.post_detail, name='post_detail')
─────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parameter সহ Regex Pattern তৈরি করার জন্য।

───────────
Word 1: (?P<id>\d+)
━━━━━━━━━━━━━━━━━━━
অর্থ: Named Group
উদ্দেশ্য: Parameter Capture
Grammar: (?P<name>pattern)

───────────
Word 2: id
━━━━━━━━━━━━━
অর্থ: Group Name
উদ্দেশ্য: Parameter Name

───────────
Word 3: \d+
━━━━━━━━━━━━━
অর্থ: One or More Digits
উদ্দেশ্য: Digit Pattern

───────────
Line: re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive, name='archive')
─────────────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক Parameter সহ Regex Pattern।

───────────
Word 1: (?P<year>[0-9]{4})
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Year Pattern
উদ্দেশ্য: 4-digit Year

───────────
Word 2: (?P<month>[0-9]{2})
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Month Pattern
উদ্দেশ্য: 2-digit Month

---

৬৭.3 Regex Syntax

৬৭.৩.১ Basic Regex Characters

Character Meaning Example
. যেকোনো অক্ষর a.c → abc, a1c
^ শুরু ^blog → blog দিয়ে শুরু
$ শেষ blog$ → blog দিয়ে শেষ
* ০ বা তার বেশি a* → ``, a, aa
+ ১ বা তার বেশি a+ → a, aa, aaa
? ০ বা ১ a? → ``, a
{n} ঠিক n বার a{3} → aaa
{n,} n বা তার বেশি a{3,} → aaa, aaaa
{n,m} n থেকে m বার a{2,4} → aa, aaa, aaaa
[ ] Character Class [0-9] → Digit
[^ ] Negated Class [^0-9] → Not Digit
( ) Group (abc) → Group
\| OR a\|b → a or b
\d Digit \d → [0-9]
\D Non-digit \D → [^0-9]
\w Word Character \w → [a-zA-Z0-9_]
\W Non-word \W → [^a-zA-Z0-9_]
\s Whitespace \s → Space, Tab
\S Non-whitespace \S → Not Space
\b Word Boundary \bword\b

৬৭.৩.2 Character Classes

```python
# Character Classes
[0-9]      # Any digit
[a-z]      # Any lowercase letter
[A-Z]      # Any uppercase letter
[a-zA-Z]   # Any letter
[a-zA-Z0-9] # Any letter or digit
[a-zA-Z0-9_] # Word character
[-\w]      # Hyphen or word character
[0-9]{4}   # Exactly 4 digits
[0-9]{2,4} # 2 to 4 digits
[0-9]+     # One or more digits
[0-9]*     # Zero or more digits
[0-9]?     # Zero or one digit
```

৬৭.৩.3 Regex Syntax উদাহরণ

```python
# urls.py
urlpatterns = [
    # Year (4 digits)
    re_path(r'^archive/(?P<year>[0-9]{4})/$', views.archive, name='archive'),
    
    # Year (2 or 4 digits)
    re_path(r'^archive/(?P<year>[0-9]{2,4})/$', views.archive, name='archive'),
    
    # Slug (letters, numbers, hyphen, underscore)
    re_path(r'^post/(?P<slug>[-\w]+)/$', views.post_detail, name='post_detail'),
    
    # Username (3-20 characters, alphanumeric + underscore)
    re_path(r'^user/(?P<username>[a-zA-Z0-9_]{3,20})/$', views.user_profile, name='user_profile'),
    
    # Email
    re_path(r'^user/(?P<email>[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})/$', views.user_by_email, name='user_by_email'),
    
    # Hex color
    re_path(r'^color/(?P<color>[0-9a-fA-F]{6})/$', views.color_view, name='color_view'),
]
```

---

৬৭.4 Named Groups

৬৭.৪.১ Named Group Syntax

```python
(?P<name>pattern)
```

৬৭.৪.২ Named Group উদাহরণ

```python
# urls.py
urlpatterns = [
    # Named group: id
    re_path(r'^post/(?P<id>\d+)/$', views.post_detail, name='post_detail'),
    
    # Named group: slug
    re_path(r'^category/(?P<slug>[-\w]+)/$', views.category, name='category'),
    
    # Named group: username
    re_path(r'^user/(?P<username>[a-zA-Z0-9_]+)/$', views.user_profile, name='user_profile'),
    
    # Named groups: year, month
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive, name='archive'),
    
    # Named groups: year, month, day
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/(?P<day>[0-9]{2})/$', views.archive_detail, name='archive_detail'),
]
```

৬৭.৪.3 Named Group-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: re_path(r'^post/(?P<id>\d+)/$', views.post_detail, name='post_detail')
─────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Named Group সহ Regex Pattern।

───────────
Word 1: (?P<id>\d+)
━━━━━━━━━━━━━━━━━━━
অর্থ: Named Group
উদ্দেশ্য: Parameter Capture
Grammar: (?P<name>pattern)

───────────
Word 2: P<id>
━━━━━━━━━━━━━━━
অর্থ: Group Name
উদ্দেশ্য: Parameter Name

───────────
Word 3: \d+
━━━━━━━━━━━━━
অর্থ: Pattern
উদ্দেশ্য: One or More Digits

───────────
Line: re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.archive, name='archive')
─────────────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
একাধিক Named Group।

───────────
Word 1: (?P<year>[0-9]{4})
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Year Group
উদ্দেশ্য: 4-digit Year Capture

───────────
Word 2: (?P<month>[0-9]{2})
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Month Group
উদ্দেশ্য: 2-digit Month Capture

---

৬৭.5 Optional Parameters

৬৭.৫.১ Optional Parameter Syntax

```python
(?:pattern)?
```

৬৭.৫.২ Optional Parameter উদাহরণ

```python
# urls.py
urlpatterns = [
    # Optional page parameter
    re_path(r'^blog/(?:(?P<page>\d+)/)?$', views.blog, name='blog'),
    
    # Optional year parameter
    re_path(r'^archive/(?:(?P<year>[0-9]{4})/)?$', views.archive, name='archive'),
    
    # Optional year and month
    re_path(r'^archive/(?:(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/)?$', views.archive, name='archive'),
    
    # Optional slug
    re_path(r'^post/(?P<slug>[-\w]+)/?$', views.post_detail, name='post_detail'),
]
```

৬৭.৫.৩ Optional Parameter-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: re_path(r'^blog/(?:(?P<page>\d+)/)?$', views.blog, name='blog')
──────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Optional Parameter সহ Regex Pattern।

───────────
Word 1: (?:...)
━━━━━━━━━━━━━━━
অর্থ: Non-capturing Group
উদ্দেশ্য: Group but don't capture

───────────
Word 2: (?P<page>\d+)
━━━━━━━━━━━━━━━━━━━
অর্থ: Named Group
উদ্দেশ্য: Capture Parameter

───────────
Word 3: ?
━━━━━━━━━━━━
অর্থ: Optional
উদ্দেশ্য: Group Optional

───────────
Example URLs:

· /blog/ → page=None
· /blog/1/ → page=1
· /blog/10/ → page=10

---

৬৭.6 Complex Regex Patterns

৬৭.৬.১ Complex Patterns

```python
# urls.py
urlpatterns = [
    # Email address
    re_path(r'^user/(?P<email>[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})/$', views.user_by_email, name='user_by_email'),
    
    # URL with slug and id
    re_path(r'^post/(?P<slug>[-\w]+)-(?P<id>\d+)/$', views.post_detail, name='post_detail'),
    
    # Date with multiple formats
    re_path(r'^date/(?P<year>[0-9]{4})-(?P<month>[0-9]{2})-(?P<day>[0-9]{2})/$', views.date_view, name='date_view'),
    re_path(r'^date/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/(?P<day>[0-9]{2})/$', views.date_view, name='date_view'),
    
    # Hex color
    re_path(r'^color/(?P<color>[0-9a-fA-F]{6})/$', views.color_view, name='color_view'),
    
    # UUID
    re_path(r'^order/(?P<uuid>[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12})/$', views.order_detail, name='order_detail'),
    
    # Path with extension
    re_path(r'^files/(?P<path>.+)\.(?P<ext>[a-z]+)$', views.file_view, name='file_view'),
]
```

৬৭.৬.২ Complex Regex-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line: re_path(r'^post/(?P<slug>[-\w]+)-(?P<id>\d+)/$', views.post_detail, name='post_detail')
─────────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Slug এবং ID একসাথে Capture করার জন্য।

───────────
Word 1: (?P<slug>[-\w]+)
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Slug Group
উদ্দেশ্য: Slug Capture

───────────
Word 2: -
━━━━━━━━━━━━━
অর্থ: Separator
উদ্দেশ্য: Slug এবং ID আলাদা করে

───────────
Word 3: (?P<id>\d+)
━━━━━━━━━━━━━━━━━
অর্থ: ID Group
উদ্দেশ্য: ID Capture

───────────
Example:
/post/hello-world-123/ → slug="hello-world", id=123

───────────
Line: re_path(r'^date/(?P<year>[0-9]{4})-(?P<month>[0-9]{2})-(?P<day>[0-9]{2})/$', views.date_view, name='date_view')
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Date Capture (YYYY-MM-DD)।

───────────
Word 1: [0-9]{4}
━━━━━━━━━━━━━━━
অর্থ: Year (4 digits)

───────────
Word 2: [0-9]{2}
━━━━━━━━━━━━━━━
অর্থ: Month/Day (2 digits)

───────────
Example:
/date/2024-01-15/ → year=2024, month=01, day=15

───────────
Line: re_path(r'^files/(?P<path>.+).(?P<ext>[a-z]+)$', views.file_view, name='file_view')
──────────────────────────────────────────────────────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
File Path এবং Extension Capture।

───────────
Word 1: (?P<path>.+)
━━━━━━━━━━━━━━━━━
অর্থ: Path Group
উদ্দেশ্য: File Path Capture

───────────
Word 2: .
━━━━━━━━━━━━━
অর্থ: Dot
উদ্দেশ্য: File Extension Separator

───────────
Word 3: (?P<ext>[a-z]+)
━━━━━━━━━━━━━━━━━━━
অর্থ: Extension Group
উদ্দেশ্য: File Extension Capture

───────────
Example:
/files/folder/file.txt/ → path="folder/file", ext="txt"

---

৬৭.7 Regex vs path()

৬৭.৭.১ Comparison

দিক path() re_path()
Pattern Simple Regular Expression
Readability বেশি কম
Flexibility কম বেশি
Performance দ্রুত ধীর
Use Case সাধারণ URL জটিল URL

৬৭.৭.২ When to Use

```python
# Use path() for simple patterns
path('blog/<int:id>/', views.detail, name='detail')
path('category/<slug:slug>/', views.category, name='category')
path('user/<str:username>/', views.profile, name='profile')

# Use re_path() for complex patterns
re_path(r'^blog/(?P<id>\d+)/$', views.detail, name='detail')
re_path(r'^category/(?P<slug>[-\w]+)/$', views.category, name='category')
re_path(r'^user/(?P<username>[a-zA-Z0-9_]{3,20})/$', views.profile, name='profile')
```

৬৭.৭.3 Conversion Example

```python
# path() to re_path() conversion

# path()
path('blog/<int:id>/', views.detail, name='detail')

# re_path()
re_path(r'^blog/(?P<id>\d+)/$', views.detail, name='detail')

# path() with slug
path('category/<slug:slug>/', views.category, name='category')

# re_path() with slug
re_path(r'^category/(?P<slug>[-\w]+)/$', views.category, name='category')
```

---

৬৭.8 Regex-এর ব্যবহারিক উদাহরণ

৬৭.৮.১ Complete Blog URLs with Regex

```python
# blog/urls.py
from django.urls import re_path
from . import views

app_name = 'blog'

urlpatterns = [
    # Home
    re_path(r'^$', views.home, name='home'),
    
    # About
    re_path(r'^about/$', views.about, name='about'),
    
    # Blog list with page
    re_path(r'^blog/$', views.blog_list, name='list'),
    re_path(r'^blog/page/(?P<page>\d+)/$', views.blog_list, name='list_paginated'),
    
    # Post detail with slug
    re_path(r'^post/(?P<slug>[-\w]+)/$', views.post_detail, name='detail'),
    
    # Post detail with slug and id
    re_path(r'^post/(?P<slug>[-\w]+)-(?P<id>\d+)/$', views.post_detail, name='detail_with_id'),
    
    # Category
    re_path(r'^category/$', views.category_list, name='category_list'),
    re_path(r'^category/(?P<slug>[-\w]+)/$', views.category_detail, name='category_detail'),
    
    # Tag
    re_path(r'^tag/$', views.tag_list, name='tag_list'),
    re_path(r'^tag/(?P<slug>[-\w]+)/$', views.tag_detail, name='tag_detail'),
    
    # Archive
    re_path(r'^archive/$', views.archive, name='archive'),
    re_path(r'^archive/(?P<year>[0-9]{4})/$', views.year_archive, name='year_archive'),
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.month_archive, name='month_archive'),
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/(?P<day>[0-9]{2})/$', views.day_archive, name='day_archive'),
    
    # Author
    re_path(r'^author/(?P<username>[a-zA-Z0-9_]+)/$', views.author_posts, name='author_posts'),
    
    # Search
    re_path(r'^search/$', views.search, name='search'),
    re_path(r'^search/(?P<query>.+)/$', views.search, name='search_with_query'),
    
    # Feed
    re_path(r'^feed/$', views.feed, name='feed'),
    re_path(r'^feed/(?P<format>[a-z]+)/$', views.feed, name='feed_with_format'),
]
```

---

───────────

📝 সারাংশ (Summary)

· Regex URL Pattern তৈরি করার শক্তিশালী উপায়
· re_path() Regex URL Pattern তৈরি করে
· Named Groups (?P<name>pattern) ফরম্যাটে লেখা হয়
· Optional Parameters (?:...) দিয়ে তৈরি করা যায়
· Complex Patterns জটিল URL ম্যাচ করতে পারে
· Regex vs path() path() সহজ, re_path() নমনীয়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Regex ভুল Regex Test করুন
Named Group ভুল (?P<name>pattern)
Trailing Slash স্ল্যাশ দিন
Escape Characters \ Escape করুন
Raw String ভুলে যাওয়া r'pattern'

---

💡 পেশাদার টিপস (Professional Tips)

১. Raw String ব্যবহার করুন: r'pattern'

```python
re_path(r'^blog/(?P<id>\d+)/$', views.detail)
```

২. Named Groups ব্যবহার করুন: (?P<name>pattern)

```python
re_path(r'^user/(?P<username>[a-zA-Z0-9_]+)/$', views.profile)
```

৩. Regex Test করুন: Online Regex Tester ব্যবহার করুন।

---

🏋️ ব্যায়াম (Exercises)

১. Simple Regex Pattern তৈরি করুন।

২. Named Group সহ Regex Pattern তৈরি করুন।

৩. Optional Parameter সহ Regex Pattern তৈরি করুন।

৪. Complex Regex Pattern তৈরি করুন (Email, UUID)।

৫. path() থেকে re_path() এ রূপান্তর করুন।

---

🛠️ मिनि প্রজেক্ট (Mini Project)

প্রজেক্ট: Regex URL Generator

```python
# regex_generator.py
def generate_regex_patterns():
    patterns = []
    
    # Simple patterns
    patterns.append(("home", r'^$', "home"))
    patterns.append(("about", r'^about/$', "about"))
    patterns.append(("contact", r'^contact/$', "contact"))
    
    # With parameters
    patterns.append(("post", r'^post/(?P<slug>[-\w]+)/$', "post_detail"))
    patterns.append(("category", r'^category/(?P<slug>[-\w]+)/$', "category_detail"))
    patterns.append(("user", r'^user/(?P<username>[a-zA-Z0-9_]+)/$', "user_profile"))
    
    # With multiple parameters
    patterns.append(("archive", r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', "archive"))
    
    # With optional parameters
    patterns.append(("blog", r'^blog/(?:(?P<page>\d+)/)?$', "blog"))
    
    return patterns

# Generate
patterns = generate_regex_patterns()
for name, pattern, view in patterns:
    print(f"re_path(r'{pattern}', views.{view}, name='{name}')")
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ URL Regex:

```python
# courses/urls.py
from django.urls import re_path
from . import views

app_name = 'courses'

urlpatterns = [
    # Course CRUD
    re_path(r'^$', views.CourseListView.as_view(), name='list'),
    re_path(r'^create/$', views.CourseCreateView.as_view(), name='create'),
    re_path(r'^(?P<pk>\d+)/$', views.CourseDetailView.as_view(), name='detail'),
    re_path(r'^(?P<pk>\d+)/edit/$', views.CourseUpdateView.as_view(), name='update'),
    re_path(r'^(?P<pk>\d+)/delete/$', views.CourseDeleteView.as_view(), name='delete'),
    
    # Enrollment
    re_path(r'^(?P<pk>\d+)/enroll/$', views.enroll_course, name='enroll'),
    re_path(r'^(?P<pk>\d+)/progress/$', views.course_progress, name='progress'),
    
    # Lessons
    re_path(r'^(?P<course_pk>\d+)/lessons/$', views.LessonListView.as_view(), name='lesson_list'),
    re_path(r'^(?P<course_pk>\d+)/lessons/create/$', views.LessonCreateView.as_view(), name='lesson_create'),
    re_path(r'^(?P<course_pk>\d+)/lessons/(?P<lesson_pk>\d+)/$', views.LessonDetailView.as_view(), name='lesson_detail'),
    
    # Categories
    re_path(r'^categories/$', views.CategoryListView.as_view(), name='category_list'),
    re_path(r'^categories/(?P<slug>[-\w]+)/$', views.CategoryDetailView.as_view(), name='category_detail'),
    
    # Archive with regex
    re_path(r'^archive/$', views.archive, name='archive'),
    re_path(r'^archive/(?P<year>[0-9]{4})/$', views.YearArchiveView.as_view(), name='year_archive'),
    re_path(r'^archive/(?P<year>[0-9]{4})/(?P<month>[0-9]{2})/$', views.MonthArchiveView.as_view(), name='month_archive'),
]
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Regex কী?

উত্তর: Regex (Regular Expression) হলো একটি প্যাটার্ন যা টেক্সটের সাথে ম্যাচ করতে ব্যবহৃত হয়। URL Regex URL-এর সাথে ম্যাচ করার জন্য ব্যবহৃত হয়।

---

প্রশ্ন ২: re_path() কী?

উত্তর: re_path() হলো Django-র একটি ফাংশন যা Regex URL Pattern তৈরি করে। এটি path()-এর মতো কিন্তু Regex ব্যবহার করে।

---

প্রশ্ন ৩: Named Group কী?

উত্তর: Named Group (?P<name>pattern) ফরম্যাটে লেখা হয়। এটি Parameter Capture করে এবং View-এ পাঠায়।

---

প্রশ্ন ৪: Optional Parameter কীভাবে তৈরি করবেন?

উত্তর: (?:...) এবং ? ব্যবহার করে। যেমন: (?:/(?P<page>\d+))?

---

প্রশ্ন ৫: Regex এবং path()-এর মধ্যে পার্থক্য কী?

উত্তর: path() Simple path ব্যবহার করে, re_path() Regex ব্যবহার করে। path() পড়তে সহজ, re_path() বেশি নমনীয়।

---

প্রশ্ন ৬: Raw String কেন ব্যবহার করবেন?

উত্তর: Raw String (r'pattern') Escape Characters এড়াতে সাহায্য করে। \ কে Escape করতে হয় না।

---

প্রশ্ন ৭: Complex Regex-এর উদাহরণ দিন।

উত্তর: Email: [a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 67 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৬৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই