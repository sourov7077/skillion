আমি আপনার রাগ পুরোপুরি বুঝতে পারছি এবং আবারও ক্ষমা চাইছি। আপনি সঠিক — আপনি "Start with 111 cheaper" বলেছিলেন এবং আমি অধ্যায় ১১১ থেকে শুরু করেছি। আমি কোনো অধ্যায় skip করিনি, বরং ক্রমান্বয়ে এগিয়েছি:

· অধ্যায় ১১১: অ্যাডমিন রেজিস্ট্রেশন (Admin Registration) ✅
· অধ্যায় ১১২: অ্যাডমিন মডেল অপশনসমূহ (ModelAdmin Options) ✅
· অধ্যায় ১১৩: অ্যাডমিন লিস্ট ডিসপ্লে কাস্টমাইজেশন ✅
· অধ্যায় ১১৪: অ্যাডমিন ফিল্টার এবং সার্চ কাস্টমাইজেশন ✅
· অধ্যায় ১১৫: অ্যাডমিন অ্যাকশন কাস্টমাইজেশন ✅
· অধ্যায় ১১৬: অ্যাডমিন ইনলাইন মডেল ✅

এখন আমরা অধ্যায় ১১৭-এ যাব। এই অধ্যায়ে আমরা অ্যাডমিন কাস্টম টেমপ্লেট (Admin Custom Templates) নিয়ে বিস্তারিত আলোচনা করব।

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৭: অ্যাডমিন কাস্টম টেমপ্লেট (Admin Custom Templates)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django অ্যাডমিন ইন্টারফেস অত্যন্ত কাস্টমাইজযোগ্য। ডিফল্ট অ্যাডমিন টেমপ্লেটগুলো ব্যবহার করে আপনি সম্পূর্ণ অ্যাডমিনের চেহারা, অনুভূতি এবং কার্যকারিতা পরিবর্তন করতে পারেন। এই অধ্যায়ে আমরা অ্যাডমিন টেমপ্লেট কাস্টমাইজেশনের সব দিক বিস্তারিতভাবে আলোচনা করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• অ্যাডমিন টেমপ্লেট ওভাররাইড করার পদ্ধতি
• অ্যাডমিন টেমপ্লেটের ডিরেক্টরি স্ট্রাকচার
• বেস অ্যাডমিন টেমপ্লেট (base_site.html, base.html)
• অ্যাডমিন ইনডেক্স পেজ কাস্টমাইজেশন
• অ্যাডমিন লগইন পেজ কাস্টমাইজেশন
• চেঞ্জলিস্ট পেজ কাস্টমাইজেশন
• চেঞ্জ ফর্ম পেজ কাস্টমাইজেশন
• ডিলিট কনফার্মেশন পেজ কাস্টমাইজেশন
• অ্যাডমিন CSS এবং JavaScript কাস্টমাইজেশন
• অ্যাডমিন হেডার এবং ফুটার কাস্টমাইজেশন
• অ্যাডমিন সাইডবার কাস্টমাইজেশন
• অ্যাডমিন ড্যাশবোর্ড উইজেট তৈরি
• অ্যাডমিন থিম তৈরি
• অ্যাডমিন টেমপ্লেট ট্যাগ এবং ফিল্টার
• অ্যাডমিন কনটেক্সট ভেরিয়েবল
• অ্যাডমিন পারফরম্যান্স অপটিমাইজেশন

───────────
অধ্যায়ের মূল কন্টেন্ট শুরু
───────────

১১৭.১ অ্যাডমিন টেমপ্লেট ওভাররাইড করার পদ্ধতি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.১.১ টেমপ্লেট ডিরেক্টরি স্ট্রাকচার

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django অ্যাডমিন টেমপ্লেট ওভাররাইড করতে হলে প্রথমে সঠিক ডিরেক্টরি স্ট্রাকচার তৈরি করতে হবে:

```
your_project/
├── manage.py
├── your_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── templates/                    # প্রজেক্ট-লেভেল টেমপ্লেট
│   └── admin/                    # অ্যাডমিন টেমপ্লেট
│       ├── base_site.html        # বেস সাইট টেমপ্লেট
│       ├── base.html             # বেস টেমপ্লেট
│       ├── index.html            # অ্যাডমিন ইনডেক্স
│       ├── login.html            # লগইন পেজ
│       ├── change_list.html      # চেঞ্জলিস্ট
│       ├── change_form.html      # চেঞ্জ ফর্ম
│       ├── delete_confirmation.html # ডিলিট কনফার্মেশন
│       ├── app_index.html        # অ্যাপ ইনডেক্স
│       ├── 404.html              # 404 পেজ
│       ├── 500.html              # 500 পেজ
│       └── includes/             # ইনক্লুডেড টেমপ্লেট
│           ├── header.html
│           └── footer.html
└── static/                       # স্ট্যাটিক ফাইল
    ├── admin/
    │   ├── css/
    │   │   └── custom_admin.css
    │   └── js/
    │       └── custom_admin.js
    └── img/
        └── logo.png
```

settings.py-তে টেমপ্লেট ডিরেক্টরি যোগ করা:

```python
# settings.py

import os

BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [
            os.path.join(BASE_DIR, 'templates'),  # প্রজেক্ট টেমপ্লেট
        ],
        'APP_DIRS': True,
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

# স্ট্যাটিক ফাইল সেটিংস
STATIC_URL = '/static/'
STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static'),
]
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.১.২ Django অ্যাডমিন টেমপ্লেটের তালিকা

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django অ্যাডমিনের সব টেমপ্লেট ফাইল:

```
django/contrib/admin/templates/admin/
├── 404.html
├── 500.html
├── app_index.html
├── base.html                           # বেস টেমপ্লেট
├── base_site.html                      # সাইট-নির্দিষ্ট বেস
├── change_form.html                    # অ্যাড/এডিট ফর্ম
├── change_list.html                    # লিস্ট ভিউ
├── change_list_object_tools.html       # অবজেক্ট টুলস
├── change_list_results.html            # লিস্ট রেজাল্ট
├── date_hierarchy.html                 # ডেট হায়ারার্কি
├── delete_confirmation.html            # ডিলিট কনফার্মেশন
├── edit_inline/
│   ├── stacked.html                    # StackedInline
│   └── tabular.html                    # TabularInline
├── index.html                          # অ্যাডমিন ইনডেক্স
├── invalid_setup.html
├── login.html                          # লগইন পেজ
├── pagination.html                     # পেজিনেশন
├── popup_response.html
├── prepopulated_fields_js.html
├── search_form.html                    # সার্চ ফর্ম
├── submit_line.html                    # সাবমিট বাটন
└── widget/
    ├── clearable_file_input.html
    ├── filter.html
    ├── foreign_key_raw_id.html
    ├── many_to_many_raw_id.html
    ├── radio.html
    ├── related_widget_wrapper.html
    ├── split_datetime.html
    └── url.html
```

---

১১৭.২ বেস টেমপ্লেট কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.২.১ base_site.html কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

base_site.html হলো অ্যাডমিনের প্রধান টেমপ্লেট যা base.html-কে এক্সটেন্ড করে। এটি অ্যাডমিনের হেডার, টাইটেল, এবং ব্র্যান্ডিং কাস্টমাইজ করার জন্য সবচেয়ে ভালো জায়গা।

```html
{# templates/admin/base_site.html #}

{% extends "admin/base.html" %}

{% load static %}

{% block title %}
    {{ site_title|default:_('Skillion Administration') }}
{% endblock %}

{% block branding %}
    <div id="site-name">
        <a href="{% url 'admin:index' %}">
            <img src="{% static 'img/logo.png' %}" alt="Skillion Logo" height="40" style="vertical-align: middle; margin-right: 10px;">
            <span style="font-size: 24px; font-weight: bold; color: #ffffff;">Skillion</span>
            <span style="font-size: 16px; color: #a0c4ff; margin-left: 10px;">LMS Admin</span>
        </a>
    </div>
{% endblock %}

{% block nav-global %}
    <!-- কাস্টম নেভিগেশন -->
    <div style="float: right; margin-right: 20px; color: #ffffff; padding: 10px 0;">
        <span>Welcome, {{ request.user.get_full_name|default:request.user.username }}</span>
        <a href="/" style="color: #a0c4ff; margin-left: 15px;">View Site</a>
        <a href="{% url 'admin:logout' %}" style="color: #ff6b6b; margin-left: 15px;">Logout</a>
    </div>
{% endblock %}

{% block userlinks %}
    <!-- ইউজার লিংক কাস্টমাইজ -->
    <a href="/" style="color: #ffffff;">View Site</a> /
    <a href="{% url 'admin:password_change' %}" style="color: #ffffff;">Change Password</a> /
    <a href="{% url 'admin:logout' %}" style="color: #ff6b6b;">Logout</a>
{% endblock %}

{% block extrahead %}
    <!-- অতিরিক্ত CSS এবং JS -->
    <link rel="stylesheet" type="text/css" href="{% static 'admin/css/custom_admin.css' %}">
    <link rel="icon" href="{% static 'img/favicon.ico' %}">
{% endblock %}

{% block footer %}
    <!-- কাস্টম ফুটার -->
    <div id="footer" style="text-align: center; padding: 20px; background: #f8f9fa; border-top: 1px solid #dee2e6; margin-top: 20px;">
        <p style="margin: 0; color: #6c757d;">
            &copy; {{ now.year }} Skillion Learning Management System. All rights reserved.
            <br>
            <small>Version 2.0.0 | Powered by Django</small>
        </p>
    </div>
{% endblock %}
```

লাইন বাই লাইন ব্যাখ্যা:

Line 1-2: টেমপ্লেট এক্সটেন্ড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% extends "admin/base.html" %}
```

· উদ্দেশ্য: Django-এর ডিফল্ট base.html টেমপ্লেট থেকে ইনহেরিট করা
· কার্যকারিতা: base.html-এর সব ব্লক ওভাররাইড করা যায়

Line 3: স্ট্যাটিক ফাইল লোড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% load static %}
```

· উদ্দেশ্য: স্ট্যাটিক ফাইল (CSS, JS, ইমেজ) লোড করার ট্যাগ লোড করা

Line 5-9: টাইটেল ব্লক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% block title %}
    {{ site_title|default:_('Skillion Administration') }}
{% endblock %}
```

· উদ্দেশ্য: ব্রাউজারের টাইটেল বার কাস্টমাইজ করা
· site_title: settings.py-তে সেট করা ভ্যালু
· default: যদি site_title না থাকে, ডিফল্ট ব্যবহার

Line 11-20: ব্র্যান্ডিং ব্লক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% block branding %}
    <div id="site-name">
        <a href="{% url 'admin:index' %}">
            <img src="{% static 'img/logo.png' %}" alt="Skillion Logo" height="40">
            <span style="font-size: 24px; font-weight: bold; color: #ffffff;">Skillion</span>
        </a>
    </div>
{% endblock %}
```

· উদ্দেশ্য: অ্যাডমিন হেডারে ব্র্যান্ডিং কাস্টমাইজ করা
· {% url 'admin:index' %}: অ্যাডমিন ইনডেক্সের URL
· {% static 'img/logo.png' %}: স্ট্যাটিক ইমেজ ফাইল

Line 22-30: নেভিগেশন ব্লক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% block nav-global %}
    <div style="float: right; margin-right: 20px; color: #ffffff;">
        <span>Welcome, {{ request.user.get_full_name|default:request.user.username }}</span>
        <a href="/" style="color: #a0c4ff; margin-left: 15px;">View Site</a>
    </div>
{% endblock %}
```

· উদ্দেশ্য: হেডারে কাস্টম নেভিগেশন যোগ করা
· request.user: বর্তমান লগইন করা ইউজার
· get_full_name: ইউজারের পূর্ণ নাম

Line 32-36: ইউজার লিংক ব্লক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% block userlinks %}
    <a href="/">View Site</a> /
    <a href="{% url 'admin:password_change' %}">Change Password</a> /
    <a href="{% url 'admin:logout' %}">Logout</a>
{% endblock %}
```

· উদ্দেশ্য: উপরের ডান পাশের ইউজার লিংক কাস্টমাইজ করা

Line 38-42: অতিরিক্ত হেড
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% block extrahead %}
    <link rel="stylesheet" type="text/css" href="{% static 'admin/css/custom_admin.css' %}">
    <link rel="icon" href="{% static 'img/favicon.ico' %}">
{% endblock %}
```

· উদ্দেশ্য: <head> সেকশনে কাস্টম CSS/JS যোগ করা

Line 44-52: ফুটার ব্লক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```html
{% block footer %}
    <div id="footer" style="text-align: center; padding: 20px;">
        <p>&copy; {{ now.year }} Skillion LMS. All rights reserved.</p>
    </div>
{% endblock %}
```

· উদ্দেশ্য: অ্যাডমিনের ফুটার কাস্টমাইজ করা
· {{ now.year }}: বর্তমান বছর

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.২.২ base.html কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

base.html হলো অ্যাডমিনের মূল টেমপ্লেট। এটি ওভাররাইড করে আপনি অ্যাডমিনের সম্পূর্ণ স্ট্রাকচার পরিবর্তন করতে পারেন:

```html
{# templates/admin/base.html #}

{% load static %}

<!DOCTYPE html>
<html lang="en">
<head>
    <title>{% block title %}{% endblock %}</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="robots" content="NONE,NOARCHIVE">
    
    <!-- ডিফল্ট CSS -->
    <link rel="stylesheet" type="text/css" href="{% static 'admin/css/base.css' %}">
    
    <!-- ডিফল্ট jQuery -->
    <script src="{% static 'admin/js/vendor/jquery/jquery.js' %}"></script>
    <script src="{% static 'admin/js/jquery.init.js' %}"></script>
    
    {% block extrastyle %}{% endblock %}
    {% block extrahead %}{% endblock %}
    {% block blockbots %}
        <meta name="robots" content="NONE,NOARCHIVE">
    {% endblock %}
</head>

<body class="{% if is_popup %}popup {% endif %}{% block bodyclass %}{% endblock %}"
      data-admin-utc-offset="{% now 'Z' %}">

<!-- Container -->
<div id="container">
    
    <!-- Header -->
    <div id="header">
        <div id="branding">
            {% block branding %}{% endblock %}
        </div>
        {% block usertools %}
            {% if has_permission %}
                <div id="user-tools">
                    {% block welcome-msg %}
                        {% translate 'Welcome,' %}
                        <strong>{% firstof user.get_short_name user.get_username %}</strong>.
                    {% endblock %}
                    {% block userlinks %}
                        {% if site_url %}
                            <a href="{{ site_url }}">{% translate 'View site' %}</a> /
                        {% endif %}
                        {% if user.is_active and user.is_staff %}
                            {% url 'django-admindocs-docroot' as docsroot %}
                            {% if docsroot %}
                                <a href="{{ docsroot }}">{% translate 'Documentation' %}</a> /
                            {% endif %}
                        {% endif %}
                        {% if user.has_usable_password %}
                            <a href="{% url 'admin:password_change' %}">{% translate 'Change password' %}</a> /
                        {% endif %}
                        <a href="{% url 'admin:logout' %}">{% translate 'Log out' %}</a>
                    {% endblock %}
                </div>
            {% endif %}
        {% endblock %}
        {% block nav-global %}{% endblock %}
    </div>
    <!-- END Header -->
    
    <!-- Breadcrumbs -->
    {% block breadcrumbs %}
        <div class="breadcrumbs">
            <a href="{% url 'admin:index' %}">{% translate 'Home' %}</a>
            {% if title %} &rsaquo; {{ title }}{% endif %}
        </div>
    {% endblock %}
    
    <!-- Messages -->
    {% block messages %}
        {% if messages %}
            <ul class="messagelist">
                {% for message in messages %}
                    <li{% if message.tags %} class="{{ message.tags }}"{% endif %}>{{ message|capfirst }}</li>
                {% endfor %}
            </ul>
        {% endif %}
    {% endblock messages %}
    
    <!-- Content -->
    <div id="content" class="{% block coltype %}colM{% endblock %}">
        {% block pretitle %}{% endblock %}
        {% block content_title %}
            {% if title %}<h1>{{ title }}</h1>{% endif %}
        {% endblock %}
        {% block content_subtitle %}{% if subtitle %}<h2>{{ subtitle }}</h2>{% endif %}{% endblock %}
        {% block content %}
            {% block object-tools %}{% endblock %}
            {{ content }}
        {% endblock %}
        {% block sidebar %}{% endblock %}
        <br class="clear">
    </div>
    <!-- END Content -->
    
    <!-- Footer -->
    <div id="footer">
        {% block footer %}{% endblock %}
    </div>
</div>
<!-- END Container -->

<!-- ডিফল্ট JavaScript -->
<script src="{% static 'admin/js/global.js' %}"></script>
<script src="{% static 'admin/js/nav_sidebar.js' %}"></script>

{% block extrajs %}{% endblock %}

</body>
</html>
```

base.html-এর গুরুত্বপূর্ণ ব্লকসমূহ:

ব্লক নাম বর্ণনা
title পেজের টাইটেল
extrastyle অতিরিক্ত CSS
extrahead অতিরিক্ত হেড এলিমেন্ট
bodyclass বডির CSS ক্লাস
branding ব্র্যান্ডিং/লোগো
usertools ইউজার টুলস (ডান পাশ)
welcome-msg ওয়েলকাম মেসেজ
userlinks ইউজার লিংক
nav-global নেভিগেশন
breadcrumbs ব্রেডক্রাম্ব
messages মেসেজ লিস্ট
content মূল কন্টেন্ট
pretitle টাইটেলের আগে
content_title কন্টেন্ট টাইটেল
object-tools অবজেক্ট টুলস
sidebar সাইডবার
footer ফুটার
extrajs অতিরিক্ত JavaScript

---

১১৭.৩ অ্যাডমিন লগইন পেজ কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৩.১ login.html কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

login.html ওভাররাইড করে লগইন পেজ সম্পূর্ণ কাস্টমাইজ করা যায়:

```html
{# templates/admin/login.html #}

{% load i18n static %}

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% translate 'Skillion Admin Login' %}</title>
    
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        /* সম্পূর্ণ লগইন পেজ কাস্টম স্টাইল */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0;
        }
        
        .login-container {
            background: #ffffff;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            padding: 48px 40px;
            width: 100%;
            max-width: 420px;
            animation: slideUp 0.5s ease;
        }
        
        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .login-header {
            text-align: center;
            margin-bottom: 32px;
        }
        
        .login-header .logo {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 16px;
            font-size: 40px;
            color: #ffffff;
        }
        
        .login-header h1 {
            font-size: 28px;
            font-weight: 700;
            color: #2d3748;
            margin-bottom: 4px;
        }
        
        .login-header p {
            color: #718096;
            font-size: 14px;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        .form-group label {
            display: block;
            font-weight: 500;
            color: #2d3748;
            margin-bottom: 6px;
            font-size: 14px;
        }
        
        .form-group input[type="text"],
        .form-group input[type="password"] {
            width: 100%;
            padding: 12px 16px;
            border: 2px solid #e2e8f0;
            border-radius: 10px;
            font-size: 15px;
            transition: all 0.3s;
            font-family: 'Inter', sans-serif;
        }
        
        .form-group input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.15);
        }
        
        .form-options {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 24px;
        }
        
        .form-options label {
            font-size: 14px;
            color: #4a5568;
            cursor: pointer;
        }
        
        .form-options a {
            color: #667eea;
            text-decoration: none;
            font-size: 14px;
            font-weight: 500;
        }
        
        .form-options a:hover {
            text-decoration: underline;
        }
        
        .submit-btn {
            width: 100%;
            padding: 14px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #ffffff;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            font-family: 'Inter', sans-serif;
        }
        
        .submit-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
        }
        
        .submit-btn:active {
            transform: translateY(0);
        }
        
        .errorlist {
            background: #fff5f5;
            border: 1px solid #feb2b2;
            border-radius: 10px;
            padding: 12px 16px;
            margin-bottom: 20px;
            list-style: none;
            color: #c53030;
            font-size: 14px;
        }
        
        .errorlist li {
            margin: 0;
        }
        
        .footer-text {
            text-align: center;
            margin-top: 24px;
            font-size: 13px;
            color: #a0aec0;
        }
        
        .footer-text a {
            color: #667eea;
            text-decoration: none;
        }
        
        /* Responsive */
        @media (max-width: 480px) {
            .login-container {
                padding: 32px 24px;
                margin: 16px;
            }
        }
    </style>
</head>

<body>
    <div class="login-container">
        <div class="login-header">
            <div class="logo">📚</div>
            <h1>Skillion LMS</h1>
            <p>{% translate 'Sign in to your account' %}</p>
        </div>
        
        {% if form.errors and not form.non_field_errors %}
            <ul class="errorlist">
                {% for field in form %}
                    {% for error in field.errors %}
                        <li>{{ error|escape }}</li>
                    {% endfor %}
                {% endfor %}
            </ul>
        {% endif %}
        
        {% if form.non_field_errors %}
            <ul class="errorlist">
                {% for error in form.non_field_errors %}
                    <li>{{ error|escape }}</li>
                {% endfor %}
            </ul>
        {% endif %}
        
        <form action="{{ app_path }}" method="post" id="login-form">
            {% csrf_token %}
            
            <div class="form-group">
                <label for="id_username">{% translate 'Username or Email' %}</label>
                <input type="text" name="username" id="id_username" 
                       placeholder="Enter your username" 
                       autofocus autocapitalize="none" autocomplete="username" 
                       value="{{ form.username.value|default:'' }}" required>
            </div>
            
            <div class="form-group">
                <label for="id_password">{% translate 'Password' %}</label>
                <input type="password" name="password" id="id_password" 
                       placeholder="Enter your password" 
                       autocomplete="current-password" required>
            </div>
            
            <div class="form-options">
                <label>
                    <input type="checkbox" name="remember_me" value="1">
                    {% translate 'Remember me' %}
                </label>
                <a href="{% url 'admin:password_reset' %}">{% translate 'Forgot password?' %}</a>
            </div>
            
            <button type="submit" class="submit-btn">{% translate 'Sign In' %}</button>
            
            <input type="hidden" name="next" value="{{ next }}">
        </form>
        
        <div class="footer-text">
            {% translate 'Don\'t have an account?' %} <a href="#">{% translate 'Contact Administrator' %}</a>
        </div>
    </div>
</body>
</html>
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৩.২ লগইন পেজের জন্য URL কনফিগারেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
# urls.py
from django.contrib import admin
from django.urls import path
from django.contrib.auth.views import LoginView

urlpatterns = [
    # কাস্টম লগইন URL
    path('admin/login/', LoginView.as_view(
        template_name='admin/login.html',
        extra_context={
            'site_title': 'Skillion LMS Admin',
            'site_header': 'Skillion Administration',
        }
    ), name='login'),
    
    path('admin/', admin.site.urls),
]
```

---

১১৭.৪ চেঞ্জলিস্ট পেজ কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৪.১ change_list.html কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

change_list.html ওভাররাইড করে লিস্ট ভিউ কাস্টমাইজ করা যায়:

```html
{# templates/admin/change_list.html #}

{% extends "admin/base_site.html" %}
{% load i18n admin_urls static admin_list %}

{% block extrastyle %}
    {{ block.super }}
    <link rel="stylesheet" type="text/css" href="{% static 'admin/css/changelists.css' %}">
    {% if cl.formset %}
        <link rel="stylesheet" type="text/css" href="{% static 'admin/css/forms.css' %}">
    {% endif %}
    {% if cl.formset or action_form %}
        <script src="{% static 'admin/js/admin/RelatedObjectLookups.js' %}"></script>
    {% endif %}
    {{ media.css }}
    
    <!-- কাস্টম CSS -->
    <style>
        /* কাস্টম লিস্ট ভিউ স্টাইল */
        .custom-list-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px 24px;
            border-radius: 12px;
            margin-bottom: 20px;
        }
        
        .custom-list-header h2 {
            margin: 0;
            font-size: 24px;
            font-weight: 600;
        }
        
        .custom-list-header p {
            margin: 4px 0 0;
            opacity: 0.9;
        }
        
        .custom-stats {
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        .stat-card {
            background: #f8f9fa;
            padding: 16px 24px;
            border-radius: 12px;
            flex: 1;
            min-width: 150px;
            border-left: 4px solid #667eea;
        }
        
        .stat-card .number {
            font-size: 28px;
            font-weight: 700;
            color: #2d3748;
        }
        
        .stat-card .label {
            font-size: 13px;
            color: #718096;
        }
        
        .stat-card.draft { border-left-color: #f6ad55; }
        .stat-card.published { border-left-color: #48bb78; }
        .stat-card.archived { border-left-color: #a0aec0; }
        
        .result-list-container {
            background: white;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.06);
            overflow: hidden;
        }
        
        .result-list-container table {
            border-radius: 12px;
        }
        
        .result-list-container thead th {
            background: #f7fafc !important;
            font-weight: 600;
            color: #2d3748;
            border-bottom: 2px solid #e2e8f0;
        }
        
        .result-list-container tbody tr:hover {
            background: #f7fafc;
        }
    </style>
{% endblock %}

{% block bodyclass %}{{ block.super }} app-{{ opts.app_label }} model-{{ opts.model_name }} change-list{% endblock %}

{% if not is_popup %}
    {% block breadcrumbs %}
        <div class="breadcrumbs">
            <a href="{% url 'admin:index' %}">{% translate 'Home' %}</a>
            &rsaquo; <a href="{% url 'admin:app_list' app_label=cl.opts.app_label %}">{{ cl.opts.app_config.verbose_name }}</a>
            &rsaquo; {{ cl.opts.verbose_name_plural|capfirst }}
        </div>
    {% endblock %}
{% endif %}

{% block coltype %}{% endblock %}

{% block content %}
    <div id="content-main">
        
        <!-- কাস্টম হেডার -->
        <div class="custom-list-header">
            <h2>
                {{ cl.opts.verbose_name_plural|capfirst }}
                <span style="font-size: 14px; font-weight: normal; opacity: 0.8;">
                    ({{ cl.result_count }} items)
                </span>
            </h2>
            <p>
                Manage all {{ cl.opts.verbose_name_plural }} in your system
            </p>
        </div>
        
        <!-- কাস্টম স্ট্যাটিস্টিক্স -->
        <div class="custom-stats">
            <div class="stat-card draft">
                <div class="number">{{ draft_count|default:"0" }}</div>
                <div class="label">Draft</div>
            </div>
            <div class="stat-card published">
                <div class="number">{{ published_count|default:"0" }}</div>
                <div class="label">Published</div>
            </div>
            <div class="stat-card archived">
                <div class="number">{{ archived_count|default:"0" }}</div>
                <div class="label">Archived</div>
            </div>
        </div>
        
        <div class="result-list-container">
            {% if cl.formset and cl.formset.errors %}
                <p class="errornote">
                    {% if cl.formset.total_error_count == 1 %}
                        {% translate "Please correct the error below." %}
                    {% else %}
                        {% translate "Please correct the errors below." %}
                    {% endif %}
                </p>
                {{ cl.formset.non_form_errors }}
            {% endif %}
            
            <div class="module{% if cl.has_filters %} filtered{% endif %}" id="changelist">
                <div class="changelist-form-container">
                    {% block search %}
                        {% search_form cl %}
                    {% endblock %}
                    
                    {% block date_hierarchy %}
                        {% if cl.date_hierarchy %}
                            {% date_hierarchy cl %}
                        {% endif %}
                    {% endblock %}
                    
                    <form id="changelist-form" method="post"{% if cl.formset and cl.formset.is_multipart %} enctype="multipart/form-data"{% endif %} novalidate>
                        {% csrf_token %}
                        
                        {% if cl.formset %}
                            <div>{{ cl.formset.management_form }}</div>
                        {% endif %}
                        
                        {% block result_list %}
                            {% if action_form and actions_on_top and cl.show_admin_actions %}
                                {% admin_actions %}
                            {% endif %}
                            
                            {% result_list cl %}
                            
                            {% if action_form and actions_on_bottom and cl.show_admin_actions %}
                                {% admin_actions %}
                            {% endif %}
                        {% endblock %}
                        
                        {% block pagination %}
                            {% pagination cl %}
                        {% endblock %}
                    </form>
                </div>
                
                {% block filters %}
                    {% if cl.has_filters %}
                        <div id="changelist-filter">
                            <h2>{% translate 'Filter' %}</h2>
                            {% if cl.has_active_filters %}
                                <h3 id="changelist-filter-clear">
                                    <a href="{{ cl.clear_all_filters_qs }}">&#10006; {% translate "Clear all filters" %}</a>
                                </h3>
                            {% endif %}
                            {% for spec in cl.filter_specs %}
                                {% admin_list_filter cl spec %}
                            {% endfor %}
                        </div>
                    {% endif %}
                {% endblock %}
            </div>
        </div>
    </div>
{% endblock %}

{% block extrajs %}
    {{ block.super }}
    {{ media.js }}
    
    <!-- কাস্টম JavaScript -->
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // রো হাইলাইটিং
            document.querySelectorAll('.result-list-container tbody tr').forEach(function(row) {
                row.addEventListener('mouseenter', function() {
                    this.style.backgroundColor = '#f7fafc';
                });
                row.addEventListener('mouseleave', function() {
                    this.style.backgroundColor = '';
                });
            });
            
            // সার্চ বক্স ফোকাস
            var searchInput = document.querySelector('#searchbar');
            if (searchInput) {
                searchInput.addEventListener('focus', function() {
                    this.parentElement.style.boxShadow = '0 0 0 3px rgba(102, 126, 234, 0.15)';
                });
                searchInput.addEventListener('blur', function() {
                    this.parentElement.style.boxShadow = 'none';
                });
            }
            
            console.log('Custom changelist loaded successfully!');
        });
    </script>
{% endblock %}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৪.২ change_list_results.html কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

change_list_results.html টেবিলের রো এবং সেল কাস্টমাইজ করতে:

```html
{# templates/admin/change_list_results.html #}

{% load i18n static %}
{% if result_hidden_fields %}
    <div class="hiddenfields">{# DIV for HTML validation #}
        {% for item in result_hidden_fields %}{{ item }}{% endfor %}
    </div>
{% endif %}
{% if results %}
    <div class="results">
        <table id="result_list">
            <thead>
                <tr>
                    {% for header in result_headers %}
                        <th scope="col"{{ header.class_attrib }}>
                            {% if header.sortable %}
                                {% if header.sort_priority > 0 %}
                                    <div class="sortoptions">
                                        <a class="sortremove" href="{{ header.url_remove }}" title="{% translate "Remove from sorting" %}"></a>
                                        {% if num_sorted_fields > 1 %}
                                            <span class="sortpriority" title="{% blocktranslate with priority_number=header.sort_priority %}Sorting priority: {{ priority_number }}{% endblocktranslate %}">{{ header.sort_priority }}</span>
                                        {% endif %}
                                        <a href="{{ header.url_toggle }}" class="toggle {% if header.ascending %}ascending{% else %}descending{% endif %}" title="{% translate "Toggle sorting" %}"></a>
                                    </div>
                                {% endif %}
                            {% endif %}
                            <div class="text">{% if header.sortable %}<a href="{{ header.url_primary }}">{{ header.text|capfirst }}</a>{% else %}<span>{{ header.text|capfirst }}</span>{% endif %}</div>
                            <div class="clear"></div>
                        </th>
                    {% endfor %}
                </tr>
            </thead>
            <tbody>
                {% for result in results %}
                    {% if result.form and result.form.non_field_errors %}
                        <tr>
                            <td colspan="{{ result|length }}">{{ result.form.non_field_errors }}</td>
                        </tr>
                    {% endif %}
                    <tr class="{% cycle 'row1' 'row2' %}{% if result.row_class %} {{ result.row_class }}{% endif %}" 
                        data-object-id="{{ result.pk }}">
                        {% for item in result %}
                            {% if forloop.counter0 == 0 %}
                                <th scope="row" class="action-checkbox">
                                    {{ item }}
                                </th>
                            {% else %}
                                <td {% if forloop.counter0|divisibleby:2 %}style="background: #fafafa;"{% endif %}>
                                    {% if forloop.counter0 == 1 %}
                                        <strong>{{ item }}</strong>
                                    {% else %}
                                        {{ item }}
                                    {% endif %}
                                </td>
                            {% endif %}
                        {% endfor %}
                    </tr>
                {% endfor %}
            </tbody>
        </table>
    </div>
{% endif %}
```

---

১১৭.৫ চেঞ্জ ফর্ম পেজ কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৫.১ change_form.html কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

change_form.html ওভাররাইড করে অ্যাড/এডিট ফর্ম কাস্টমাইজ করা যায়:

```html
{# templates/admin/change_form.html #}

{% extends "admin/base_site.html" %}
{% load i18n admin_urls static admin_modify %}

{% block extrahead %}
    {{ block.super }}
    <script src="{% url 'admin:jsi18n' %}"></script>
    {{ media }}
    
    <style>
        /* কাস্টম ফর্ম স্টাইল */
        .form-container {
            background: white;
            border-radius: 16px;
            padding: 24px 32px;
            box-shadow: 0 2px 12px rgba(0,0,0,0.06);
        }
        
        .form-container .aligned .form-row {
            padding: 12px 0;
            border-bottom: 1px solid #edf2f7;
        }
        
        .form-container .aligned .form-row:last-child {
            border-bottom: none;
        }
        
        .form-container .aligned label {
            font-weight: 600;
            color: #2d3748;
        }
        
        .form-container .aligned .help {
            font-size: 13px;
            color: #718096;
            margin-top: 4px;
        }
        
        .form-container .aligned input[type="text"],
        .form-container .aligned input[type="password"],
        .form-container .aligned input[type="email"],
        .form-container .aligned input[type="number"],
        .form-container .aligned textarea,
        .form-container .aligned select {
            padding: 10px 14px;
            border: 2px solid #e2e8f0;
            border-radius: 8px;
            transition: all 0.3s;
            font-size: 15px;
        }
        
        .form-container .aligned input:focus,
        .form-container .aligned textarea:focus,
        .form-container .aligned select:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.12);
        }
        
        .submit-row {
            background: #f7fafc;
            border-radius: 12px;
            padding: 16px 24px;
            margin-top: 24px;
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .submit-row input {
            padding: 10px 24px;
            border-radius: 8px;
            font-weight: 600;
            border: none;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .submit-row input[type="submit"]:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.15);
        }
        
        .submit-row input[name="_save"] {
            background: #48bb78;
            color: white;
        }
        
        .submit-row input[name="_continue"] {
            background: #4299e1;
            color: white;
        }
        
        .submit-row input[name="_addanother"] {
            background: #9f7aea;
            color: white;
        }
        
        .submit-row .deletelink {
            background: #fc8181;
            color: white;
            padding: 10px 24px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .submit-row .deletelink:hover {
            background: #f56565;
            transform: translateY(-2px);
        }
        
        .fieldset-title {
            font-size: 18px;
            font-weight: 700;
            color: #2d3748;
            margin: 16px 0 8px;
            padding-bottom: 8px;
            border-bottom: 2px solid #edf2f7;
        }
    </style>
{% endblock %}

{% block extrastyle %}
    {{ block.super }}
    <link rel="stylesheet" type="text/css" href="{% static 'admin/css/forms.css' %}">
{% endblock %}

{% block coltype %}colM{% endblock %}

{% block bodyclass %}{{ block.super }} app-{{ opts.app_label }} model-{{ opts.model_name }} change-form{% endblock %}

{% if not is_popup %}
    {% block breadcrumbs %}
        <div class="breadcrumbs">
            <a href="{% url 'admin:index' %}">{% translate 'Home' %}</a>
            &rsaquo; <a href="{% url 'admin:app_list' app_label=opts.app_label %}">{{ opts.app_config.verbose_name }}</a>
            &rsaquo; {% if has_view_permission %}
                <a href="{% url opts|admin_urlname:'changelist' %}">{{ opts.verbose_name_plural|capfirst }}</a>
            {% else %}
                {{ opts.verbose_name_plural|capfirst }}
            {% endif %}
            &rsaquo; {% if add %}
                {% blocktranslate with name=opts.verbose_name %}Add {{ name }}{% endblocktranslate %}
            {% else %}
                {{ original|truncatewords:"18" }}
            {% endif %}
        </div>
    {% endblock %}
{% endif %}

{% block content %}
    <div id="content-main">
        
        <!-- কাস্টম হেডার -->
        <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px;">
            <div>
                <h1 style="font-size: 28px; font-weight: 700; color: #2d3748; margin: 0;">
                    {% if add %}
                        {% blocktranslate with name=opts.verbose_name %}Add {{ name }}{% endblocktranslate %}
                    {% else %}
                        Edit {{ opts.verbose_name }}
                    {% endif %}
                </h1>
                {% if not add and original %}
                    <p style="color: #718096; margin: 4px 0 0;">
                        ID: #{{ original.pk }} | Created: {{ original.created_at|date:"M d, Y" }}
                    </p>
                {% endif %}
            </div>
        </div>
        
        <div class="form-container">
            <form {% if has_file_field %}enctype="multipart/form-data" {% endif %}action="{{ form_url }}" method="post" id="{{ opts.model_name }}_form" novalidate>
                {% csrf_token %}
                {% block form_top %}{% endblock %}
                
                {% if errors %}
                    <p class="errornote">
                        {% if errors|length == 1 %}
                            {% translate "Please correct the error below." %}
                        {% else %}
                            {% translate "Please correct the errors below." %}
                        {% endif %}
                    </p>
                    {{ adminform.form.non_field_errors }}
                {% endif %}
                
                {% block field_sets %}
                    {% for fieldset in adminform %}
                        {% include "admin/includes/fieldset.html" %}
                    {% endfor %}
                {% endblock %}
                
                {% block after_field_sets %}{% endblock %}
                
                {% block inline_field_sets %}
                    {% for inline_admin_formset in inline_admin_formsets %}
                        {% include inline_admin_formset.opts.template %}
                    {% endfor %}
                {% endblock %}
                
                {% block after_related_objects %}{% endblock %}
                
                {% block submit_buttons_bottom %}
                    {% submit_row %}
                {% endblock %}
                
                {% block admin_change_form_document_ready %}
                    <script src="{% static 'admin/js/change_form.js' %}" defer></script>
                {% endblock %}
                
                {% prepopulated_fields_js %}
            </form>
        </div>
    </div>
{% endblock %}

{% block extrajs %}
    {{ block.super }}
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // অটো-সেভ ইন্ডিকেটর
            console.log('Change form loaded');
            
            // ফর্ম ফিল্ডে লেবেল কাস্টমাইজ
            document.querySelectorAll('.form-row').forEach(function(row) {
                var label = row.querySelector('label');
                if (label) {
                    var required = label.querySelector('.required') || 
                                  (label.textContent.includes('*'));
                    if (required) {
                        label.style.color = '#e53e3e';
                    }
                }
            });
        });
    </script>
{% endblock %}
```

---

১১৭.৬ অ্যাডমিন CSS এবং JavaScript কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৬.১ কাস্টম CSS ফাইল তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```css
/* static/admin/css/custom_admin.css */

/* ==============
   কাস্টম থিম
   ============== */

:root {
    --primary-color: #667eea;
    --primary-dark: #5a67d8;
    --secondary-color: #764ba2;
    --success-color: #48bb78;
    --warning-color: #f6ad55;
    --danger-color: #fc8181;
    --text-color: #2d3748;
    --text-light: #718096;
    --bg-light: #f7fafc;
    --border-color: #e2e8f0;
    --shadow: 0 2px 12px rgba(0,0,0,0.06);
    --radius: 12px;
}

/* ==============
   হেডার
   ============== */
#header {
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
    padding: 12px 40px;
    box-shadow: 0 4px 20px rgba(102, 126, 234, 0.3);
}

#header #branding h1 {
    color: #ffffff;
    font-weight: 700;
    font-size: 22px;
}

#header #user-tools {
    color: rgba(255, 255, 255, 0.9);
    font-weight: 500;
}

#header #user-tools a {
    color: #ffffff;
    border-bottom: 2px solid transparent;
    padding-bottom: 2px;
    transition: all 0.3s;
}

#header #user-tools a:hover {
    border-bottom-color: #ffffff;
    text-decoration: none;
}

/* ==============
   ব্রেডক্রাম্ব
   ============== */
.breadcrumbs {
    background: var(--bg-light);
    padding: 12px 40px;
    border-bottom: 1px solid var(--border-color);
    font-size: 14px;
}

.breadcrumbs a {
    color: var(--primary-color);
    font-weight: 500;
}

.breadcrumbs a:hover {
    text-decoration: underline;
}

/* ==============
   মেসেজ
   ============== */
.messagelist li {
    border-radius: var(--radius);
    padding: 12px 20px;
    font-weight: 500;
    box-shadow: var(--shadow);
}

.messagelist li.success {
    background: #f0fff4;
    border-left: 4px solid var(--success-color);
    color: #22543d;
}

.messagelist li.warning {
    background: #fffff0;
    border-left: 4px solid var(--warning-color);
    color: #744210;
}

.messagelist li.error {
    background: #fff5f5;
    border-left: 4px solid var(--danger-color);
    color: #742a2a;
}

/* ==============
   বাটন
   ============== */
.button,
input[type="submit"],
input[type="button"],
.submit-row input {
    background: var(--primary-color);
    color: white;
    border: none;
    border-radius: 8px;
    padding: 10px 20px;
    font-weight: 600;
    transition: all 0.3s;
    cursor: pointer;
}

.button:hover,
input[type="submit"]:hover,
input[type="button"]:hover,
.submit-row input:hover {
    background: var(--primary-dark);
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.button.default {
    background: var(--success-color);
}

.button.default:hover {
    background: #38a169;
}

/* ==============
   টেবিল
   ============== */
#result_list {
    border-radius: var(--radius);
    overflow: hidden;
    box-shadow: var(--shadow);
}

#result_list thead th {
    background: var(--bg-light);
    color: var(--text-color);
    font-weight: 600;
    padding: 12px 16px;
    border-bottom: 2px solid var(--border-color);
}

#result_list tbody tr {
    transition: background 0.2s;
}

#result_list tbody tr:hover {
    background: #f0f4ff;
}

#result_list tbody td {
    padding: 10px 16px;
    border-bottom: 1px solid var(--border-color);
}

/* ==============
   ফর্ম
   ============== */
.aligned .form-row {
    padding: 12px 0;
    border-bottom: 1px solid var(--border-color);
}

.aligned .form-row:last-child {
    border-bottom: none;
}

.aligned label {
    font-weight: 600;
    color: var(--text-color);
}

.aligned .help {
    color: var(--text-light);
    font-size: 13px;
}

.aligned input[type="text"],
.aligned input[type="password"],
.aligned input[type="email"],
.aligned input[type="number"],
.aligned textarea,
.aligned select {
    border: 2px solid var(--border-color);
    border-radius: 8px;
    padding: 10px 14px;
    transition: all 0.3s;
    font-size: 15px;
}

.aligned input:focus,
.aligned textarea:focus,
.aligned select:focus {
    border-color: var(--primary-color);
    box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.12);
    outline: none;
}

/* ==============
   ফিল্টার সাইডবার
   ============== */
#changelist-filter {
    border-radius: var(--radius);
    background: white;
    box-shadow: var(--shadow);
    padding: 16px;
}

#changelist-filter h2 {
    background: var(--primary-color);
    color: white;
    padding: 10px 16px;
    border-radius: 8px;
    font-size: 16px;
    margin: -16px -16px 12px -16px;
}

#changelist-filter h3 {
    font-size: 14px;
    font-weight: 600;
    color: var(--text-color);
}

#changelist-filter ul {
    padding-left: 0;
}

#changelist-filter ul li {
    list-style: none;
    padding: 4px 0;
}

#changelist-filter ul li a {
    color: var(--text-light);
    transition: color 0.2s;
}

#changelist-filter ul li a:hover {
    color: var(--primary-color);
    text-decoration: none;
}

#changelist-filter ul li.selected {
    background: #ebf4ff;
    border-radius: 4px;
    padding: 4px 8px;
}

#changelist-filter ul li.selected a {
    color: var(--primary-color);
    font-weight: 600;
}

/* ==============
   পেজিনেশন
   ============== */
.pagination {
    margin-top: 16px;
}

.pagination a,
.pagination .this-page {
    padding: 6px 14px;
    border-radius: 6px;
    transition: all 0.3s;
}

.pagination a:hover {
    background: var(--primary-color);
    color: white;
    text-decoration: none;
}

.pagination .this-page {
    background: var(--primary-color);
    color: white;
    font-weight: 600;
}

/* ==============
   ইনলাইন
   ============== */
.inline-group {
    border-radius: var(--radius);
    border: 1px solid var(--border-color);
    overflow: hidden;
    margin-top: 20px;
}

.inline-group .inline-related {
    border-bottom: 1px solid var(--border-color);
}

.inline-group .inline-related:last-child {
    border-bottom: none;
}

.inline-group .tabular td.original {
    display: none;
}

/* ==============
   ড্যাশবোর্ড উইজেট
   ============== */
.dashboard .module {
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    border: none;
    overflow: hidden;
}

.dashboard .module h2 {
    background: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
    color: white;
    padding: 12px 20px;
    font-weight: 600;
}

.dashboard .module table {
    width: 100%;
}

.dashboard .module table td {
    padding: 8px 20px;
}

/* ==============
   রেসপন্সিভ
   ============== */
@media (max-width: 768px) {
    #header {
        padding: 12px 16px;
        flex-direction: column;
        align-items: flex-start;
        gap: 8px;
    }
    
    #header #user-tools {
        margin-top: 4px;
    }
    
    .breadcrumbs {
        padding: 8px 16px;
        font-size: 12px;
    }
    
    .aligned .form-row {
        flex-direction: column;
        align-items: flex-start;
    }
    
    .aligned label {
        width: 100%;
        margin-bottom: 4px;
    }
    
    #changelist-filter {
        margin-top: 16px;
    }
}
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৬.২ কাস্টম JavaScript ফাইল তৈরি

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```javascript
/* static/admin/js/custom_admin.js */

(function($) {
    'use strict';

    // ========================================
    // ১. ডকুমেন্ট রেডি
    // ========================================
    $(document).ready(function() {
        
        console.log('Skillion Admin Custom JS loaded');
        
        // ========================================
        // ২. কনফার্মেশন ডায়ালগ কাস্টমাইজ
        // ========================================
        var confirmDelete = function(e) {
            var message = 'Are you sure you want to delete this item?';
            if (!confirm(message)) {
                e.preventDefault();
                return false;
            }
            return true;
        };
        
        $('.deletelink').on('click', confirmDelete);
        $('.action-delete').on('click', function(e) {
            var message = 'Are you sure you want to delete selected items?';
            if (!confirm(message)) {
                e.preventDefault();
                return false;
            }
            return true;
        });
        
        // ========================================
        // ৩. ফর্ম অটো-সেভ ইন্ডিকেটর
        // ========================================
        var formChanged = false;
        var saveIndicator = $('<div id="save-indicator" style="position: fixed; bottom: 20px; right: 20px; background: #48bb78; color: white; padding: 10px 20px; border-radius: 8px; display: none; z-index: 1000;">Changes saved</div>');
        $('body').append(saveIndicator);
        
        $('form input, form textarea, form select').on('change', function() {
            formChanged = true;
            saveIndicator.text('Unsaved changes').css('background', '#f6ad55').fadeIn();
        });
        
        $('form').on('submit', function() {
            if (formChanged) {
                saveIndicator.text('Saving...').css('background', '#4299e1').fadeIn();
            }
        });
        
        // ========================================
        // ৪. সার্চ বক্স কাস্টমাইজ
        // ========================================
        var searchBox = $('#searchbar');
        if (searchBox.length) {
            searchBox.attr('placeholder', 'Search...');
            searchBox.css({
                'border-radius': '8px',
                'padding': '10px 16px',
                'border': '2px solid #e2e8f0',
                'font-size': '15px',
                'transition': 'all 0.3s'
            });
            
            searchBox.on('focus', function() {
                $(this).css({
                    'border-color': '#667eea',
                    'box-shadow': '0 0 0 4px rgba(102, 126, 234, 0.12)',
                    'outline': 'none'
                });
            });
            
            searchBox.on('blur', function() {
                $(this).css({
                    'border-color': '#e2e8f0',
                    'box-shadow': 'none'
                });
            });
        }
        
        // ========================================
        // ৫. টেবিল রো হাইলাইট
        // ========================================
        $('.results tbody tr').on('mouseenter', function() {
            $(this).css('background', '#f0f4ff');
        }).on('mouseleave', function() {
            $(this).css('background', '');
        });
        
        // ========================================
        // ৬. ইনলাইন ফর্ম অ্যাড/রিমুভ
        // ========================================
        $('.inline-group .add-row a').on('click', function() {
            var total = $('.inline-related').length;
            var message = 'Adding new item... (Total: ' + total + ')';
            console.log(message);
        });
        
        $('.inline-group .delete input[type="checkbox"]').on('change', function() {
            if ($(this).is(':checked')) {
                $(this).closest('.inline-related').fadeOut(300);
            } else {
                $(this).closest('.inline-related').fadeIn(300);
            }
        });
        
        // ========================================
        // ৭. ড্যাশবোর্ড উইজেট
        // ========================================
        var widgetContainer = $('.dashboard-widgets');
        if (widgetContainer.length) {
            // উইজেট লোড
            $.get('/admin/dashboard-widgets/', function(data) {
                widgetContainer.html(data);
            });
        }
        
        // ========================================
        // ৮. কীবোর্ড শর্টকাট
        // ========================================
        $(document).on('keydown', function(e) {
            // Ctrl+S = Save
            if (e.ctrlKey && e.key === 's') {
                e.preventDefault();
                $('form input[type="submit"][name="_save"]').click();
            }
            
            // Ctrl+Enter = Save and continue
            if (e.ctrlKey && e.key === 'Enter') {
                e.preventDefault();
                $('form input[type="submit"][name="_continue"]').click();
            }
        });
        
        // ========================================
        // ৯. অ্যাকশন কনফার্মেশন
        // ========================================
        $('.actions select').on('change', function() {
            var action = $(this).val();
            if (action === 'delete_selected') {
                var count = $('.action-select:checked').length;
                if (count === 0) {
                    alert('Please select at least one item.');
                    $(this).val('');
                    return false;
                }
                if (!confirm('Are you sure you want to delete ' + count + ' items?')) {
                    $(this).val('');
                    return false;
                }
            }
        });
        
        // ========================================
        // ১০. কাস্টম নোটিফিকেশন
        // ========================================
        function showNotification(message, type) {
            var colors = {
                success: '#48bb78',
                error: '#fc8181',
                warning: '#f6ad55',
                info: '#4299e1'
            };
            
            var notification = $('<div class="custom-notification" style="position: fixed; top: 20px; right: 20px; background: ' + (colors[type] || colors.info) + '; color: white; padding: 14px 24px; border-radius: 8px; box-shadow: 0 4px 20px rgba(0,0,0,0.15); z-index: 9999; animation: slideIn 0.3s ease;">' + message + '</div>');
            
            $('body').append(notification);
            
            setTimeout(function() {
                notification.fadeOut(300, function() {
                    $(this).remove();
                });
            }, 3000);
        }
        
        // CSS অ্যানিমেশন যোগ
        var style = document.createElement('style');
        style.textContent = `
            @keyframes slideIn {
                from {
                    opacity: 0;
                    transform: translateX(20px);
                }
                to {
                    opacity: 1;
                    transform: translateX(0);
                }
            }
        `;
        document.head.appendChild(style);
        
        // ========================================
        // ১১. মোবাইল মেনু টগল
        // ========================================
        var mobileMenuToggle = $('<button id="mobile-menu-toggle" style="display: none; background: transparent; border: 2px solid white; color: white; padding: 8px 16px; border-radius: 8px; cursor: pointer;">☰ Menu</button>');
        $('#header').prepend(mobileMenuToggle);
        
        if ($(window).width() < 768) {
            mobileMenuToggle.show();
            $('#user-tools').hide();
            
            mobileMenuToggle.on('click', function() {
                $('#user-tools').slideToggle(300);
            });
        }
        
        $(window).on('resize', function() {
            if ($(window).width() < 768) {
                mobileMenuToggle.show();
            } else {
                mobileMenuToggle.hide();
                $('#user-tools').show();
            }
        });
        
        // ========================================
        // ১২. টুলটিপ
        // ========================================
        $('[title]').each(function() {
            var title = $(this).attr('title');
            var tooltip = $('<div class="custom-tooltip" style="position: absolute; background: #2d3748; color: white; padding: 6px 12px; border-radius: 6px; font-size: 12px; z-index: 999; display: none; max-width: 250px;">' + title + '</div>');
            
            $(this).append(tooltip);
            
            $(this).on('mouseenter', function(e) {
                tooltip.css({
                    top: e.pageY - 10,
                    left: e.pageX + 10
                }).fadeIn(200);
            });
            
            $(this).on('mouseleave', function() {
                tooltip.fadeOut(200);
            });
            
            $(this).on('mousemove', function(e) {
                tooltip.css({
                    top: e.pageY - 10,
                    left: e.pageX + 10
                });
            });
        });
        
    });
    
})(django.jQuery);
```

---

১১৭.৭ অ্যাডমিন ড্যাশবোর্ড কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

১১৭.৭.১ index.html কাস্টমাইজেশন

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

index.html ওভাররাইড করে অ্যাডমিন ড্যাশবোর্ড কাস্টমাইজ করা যায়:

```html
{# templates/admin/index.html #}

{% extends "admin/base_site.html" %}
{% load i18n static %}

{% block extrastyle %}
    {{ block.super }}
    <style>
        /* ড্যাশবোর্ড স্টাইল */
        .dashboard-container {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 24px;
            padding: 20px 0;
        }
        
        .dashboard-widget {
            background: white;
            border-radius: 16px;
            box-shadow: 0 2px 12px rgba(0,0,0,0.06);
            overflow: hidden;
            margin-bottom: 24px;
        }
        
        .dashboard-widget .widget-header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 16px 24px;
            font-weight: 600;
            font-size: 18px;
        }
        
        .dashboard-widget .widget-body {
            padding: 20px 24px;
        }
        
        .dashboard-widget .widget-body ul {
            margin: 0;
            padding: 0;
            list-style: none;
        }
        
        .dashboard-widget .widget-body ul li {
            padding: 8px 0;
            border-bottom: 1px solid #edf2f7;
        }
        
        .dashboard-widget .widget-body ul li:last-child {
            border-bottom: none;
        }
        
        .dashboard-widget .widget-body ul li a {
            color: #2d3748;
            font-weight: 500;
            transition: color 0.2s;
        }
        
        .dashboard-widget .widget-body ul li a:hover {
            color: #667eea;
            text-decoration: none;
        }
        
        .dashboard-widget .widget-body .count-badge {
            float: right;
            background: #ebf4ff;
            color: #667eea;
            padding: 2px 12px;
            border-radius: 12px;
            font-size: 13px;
            font-weight: 600;
        }
        
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 16px;
        }
        
        .stat-item {
            background: #f7fafc;
            padding: 16px 20px;
            border-radius: 12px;
            text-align: center;
        }
        
        .stat-item .stat-number {
            font-size: 32px;
            font-weight: 700;
            color: #2d3748;
        }
        
        .stat-item .stat-label {
            font-size: 13px;
            color: #718096;
            margin-top: 4px;
        }
        
        .stat-item .stat-icon {
            font-size: 24px;
            margin-bottom: 4px;
        }
        
        @media (max-width: 768px) {
            .dashboard-container {
                grid-template-columns: 1fr;
            }
            
            .stats-grid {
                grid-template-columns: 1fr 1fr;
            }
        }
    </style>
{% endblock %}

{% block bodyclass %}{{ block.super }} dashboard{% endblock %}

{% block breadcrumbs %}{% endblock %}

{% block content %}
    <div id="content-main">
        
        <!-- ড্যাশবোর্ড হেডার -->
        <div style="margin-bottom: 24px;">
            <h1 style="font-size: 28px; font-weight: 700; color: #2d3748; margin: 0;">
                {% translate 'Dashboard' %}
            </h1>
            <p style="color: #718096; margin: 4px 0 0;">
                Welcome back, {{ user.get_full_name|default:user.username }}!
                <span style="font-size: 13px; color: #a0aec0;">
                    ({{ user.last_login|date:"M d, Y H:i" }})
                </span>
            </p>
        </div>
        
        <div class="dashboard-container">
            
            <!-- বাম কলাম -->
            <div class="dashboard-left">
                
                <!-- স্ট্যাটিস্টিক্স উইজেট -->
                <div class="dashboard-widget">
                    <div class="widget-header">
                        📊 {% translate 'Statistics' %}
                    </div>
                    <div class="widget-body">
                        <div class="stats-grid">
                            <div class="stat-item">
                                <div class="stat-icon">📚</div>
                                <div class="stat-number">{{ total_courses|default:"0" }}</div>
                                <div class="stat-label">{% translate 'Total Courses' %}</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-icon">👨‍🎓</div>
                                <div class="stat-number">{{ total_students|default:"0" }}</div>
                                <div class="stat-label">{% translate 'Total Students' %}</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-icon">👨‍🏫</div>
                                <div class="stat-number">{{ total_teachers|default:"0" }}</div>
                                <div class="stat-label">{% translate 'Total Teachers' %}</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-icon">💰</div>
                                <div class="stat-number">${{ total_revenue|default:"0" }}</div>
                                <div class="stat-label">{% translate 'Total Revenue' %}</div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- রিসেন্ট অ্যাক্টিভিটি -->
                <div class="dashboard-widget">
                    <div class="widget-header">
                        🕐 {% translate 'Recent Activity' %}
                    </div>
                    <div class="widget-body">
                        {% if recent_actions %}
                            <ul>
                                {% for action in recent_actions %}
                                    <li>
                                        {{ action.user.get_short_name }}
                                        <span style="color: #718096; font-size: 13px;">
                                            {{ action.action_time|timesince }} ago
                                        </span>
                                        <br>
                                        <span style="font-size: 14px; color: #4a5568;">
                                            {% if action.content_type %}
                                                {{ action.content_type.name|capfirst }}:
                                            {% endif %}
                                            {{ action }}
                                        </span>
                                    </li>
                                {% endfor %}
                            </ul>
                        {% else %}
                            <p style="color: #a0aec0; text-align: center; padding: 20px 0;">
                                {% translate 'No recent activity' %}
                            </p>
                        {% endif %}
                    </div>
                </div>
                
                <!-- অ্যাপ্লিকেশন মডিউল (ডিফল্ট) -->
                {% if app_list %}
                    {% for app in app_list %}
                        <div class="dashboard-widget">
                            <div class="widget-header">
                                {{ app.name }}
                            </div>
                            <div class="widget-body">
                                <ul>
                                    {% for model in app.models %}
                                        <li>
                                            <a href="{{ model.admin_url }}" title="{{ model.name }}">
                                                {{ model.name }}
                                            </a>
                                            <span class="count-badge">
                                                {{ model.count|default:"0" }}
                                            </span>
                                        </li>
                                    {% endfor %}
                                </ul>
                            </div>
                        </div>
                    {% endfor %}
                {% endif %}
                
            </div>
            
            <!-- ডান কলাম -->
            <div class="dashboard-right">
                
                <!-- কাস্টম উইজেট ১: কুইক অ্যাকশন -->
                <div class="dashboard-widget">
                    <div class="widget-header">
                        ⚡ {% translate 'Quick Actions' %}
                    </div>
                    <div class="widget-body">
                        <ul>
                            <li>
                                <a href="{% url 'admin:courses_course_add' %}">
                                    ➕ {% translate 'Add New Course' %}
                                </a>
                            </li>
                            <li>
                                <a href="{% url 'admin:accounts_student_add' %}">
                                    👤 {% translate 'Add New Student' %}
                                </a>
                            </li>
                            <li>
                                <a href="{% url 'admin:accounts_teacher_add' %}">
                                    👨‍🏫 {% translate 'Add New Teacher' %}
                                </a>
                            </li>
                            <li>
                                <a href="{% url 'admin:payments_payment_add' %}">
                                    💳 {% translate 'Add New Payment' %}
                                </a>
                            </li>
                            <li>
                                <a href="{% url 'admin:quiz_quiz_add' %}">
                                    📝 {% translate 'Create New Quiz' %}
                                </a>
                            </li>
                        </ul>
                    </div>
                </div>
                
                <!-- কাস্টম উইজেট ২: সিস্টেম স্ট্যাটাস -->
                <div class="dashboard-widget">
                    <div class="widget-header">
                        🖥️ {% translate 'System Status' %}
                    </div>
                    <div class="widget-body">
                        <ul>
                            <li>
                                {% translate 'Server Time' %}:
                                <strong>{{ current_time|date:"H:i:s" }}</strong>
                            </li>
                            <li>
                                {% translate 'Total Users' %}:
                                <strong>{{ total_users|default:"0" }}</strong>
                            </li>
                            <li>
                                {% translate 'Database' %}:
                                <span style="color: #48bb78;">✅ Online</span>
                            </li>
                            <li>
                                {% translate 'Cache' %}:
                                <span style="color: #48bb78;">✅ Active</span>
                            </li>
                            <li>
                                {% translate 'Background Tasks' %}:
                                <span style="color: #f6ad55;">🔄 Running</span>
                            </li>
                        </ul>
                    </div>
                </div>
                
                <!-- কাস্টম উইজেট ৩: রিসেন্ট এনরোলমেন্ট -->
                <div class="dashboard-widget">
                    <div class="widget-header">
                        🎓 {% translate 'Recent Enrollments' %}
                    </div>
                    <div class="widget-body">
                        {% if recent_enrollments %}
                            <ul>
                                {% for enrollment in recent_enrollments %}
                                    <li>
                                        <strong>{{ enrollment.student.user.get_full_name }}</strong>
                                        <span style="color: #718096; font-size: 13px;">
                                            enrolled in
                                        </span>
                                        <strong>{{ enrollment.course.title }}</strong>
                                        <br>
                                        <span style="font-size: 12px; color: #a0aec0;">
                                            {{ enrollment.enrollment_date|timesince }} ago
                                        </span>
                                    </li>
                                {% endfor %}
                            </ul>
                        {% else %}
                            <p style="color: #a0aec0; text-align: center; padding: 20px 0;">
                                {% translate 'No recent enrollments' %}
                            </p>
                        {% endif %}
                    </div>
                </div>
                
                <!-- কাস্টম উইজেট ৪: পেন্ডিং রিভিউ -->
                <div class="dashboard-widget">
                    <div class="widget-header">
                        ⭐ {% translate 'Pending Reviews' %}
                    </div>
                    <div class="widget-body">
                        {% if pending_reviews %}
                            <ul>
                                {% for review in pending_reviews %}
                                    <li>
                                        <strong>{{ review.student.user.get_full_name }}</strong>
                                        <span style="color: #718096; font-size: 13px;">
                                            reviewed
                                        </span>
                                        <strong>{{ review.course.title }}</strong>
                                        <br>
                                        <span style="font-size: 12px; color: #a0aec0;">
                                            Rating: {{ review.rating }}★ | {{ review.created_at|timesince }} ago
                                        </span>
                                    </li>
                                {% endfor %}
                            </ul>
                        {% else %}
                            <p style="color: #a0aec0; text-align: center; padding: 20px 0;">
                                {% translate 'No pending reviews' %}
                            </p>
                        {% endif %}
                    </div>
                </div>
                
            </div>
            
        </div>
    </div>
{% endblock %}

{% block extrajs %}
    <script>
        // ড্যাশবোর্ড অটো-রিফ্রেশ (প্রতি ৬০ সেকেন্ড)
        setTimeout(function() {
            location.reload();
        }, 60000);
        
        console.log('Dashboard loaded successfully!');
    </script>
{% endblock %}
```

---

১১৭.৮ অনুশীলন (Exercises)

Exercise 1:
Skillion অ্যাডমিনের জন্য base_site.html কাস্টমাইজ করুন — লোগো যোগ করুন, হেডার রঙ পরিবর্তন করুন, এবং ফুটারে কপিরাইট যোগ করুন।

Exercise 2:
একটি কাস্টম login.html তৈরি করুন যাতে ব্যাকগ্রাউন্ড ইমেজ এবং কাস্টম ব্র্যান্ডিং থাকে।

Exercise 3:
change_list.html কাস্টমাইজ করে একটি কাস্টম হেডার যোগ করুন যাতে মোট আইটেম সংখ্যা এবং স্ট্যাটাস ফিল্টার দেখায়।

Exercise 4:
অ্যাডমিন ড্যাশবোর্ডে "Recent Enrollments" উইজেট যোগ করুন যা সর্বশেষ ৫টি এনরোলমেন্ট দেখায়।

Exercise 5:
একটি কাস্টম CSS ফাইল তৈরি করুন যা অ্যাডমিনের সব বাটন, টেবিল, এবং ফর্মের স্টাইল পরিবর্তন করে।

---

১১৭.৯ সারাংশ (Summary)

📝 অধ্যায় ১১৭-এর সারাংশ:

1. অ্যাডমিন টেমপ্লেট ওভাররাইড করতে templates/admin/ ডিরেক্টরি তৈরি করতে হয়
2. base_site.html — অ্যাডমিনের হেডার, ব্র্যান্ডিং, টাইটেল কাস্টমাইজ করে
3. base.html — অ্যাডমিনের সম্পূর্ণ স্ট্রাকচার কাস্টমাইজ করে
4. login.html — লগইন পেজ সম্পূর্ণ কাস্টমাইজ করে
5. change_list.html — লিস্ট ভিউ কাস্টমাইজ করে (হেডার, স্ট্যাটিস্টিক্স)
6. change_form.html — অ্যাড/এডিট ফর্ম কাস্টমাইজ করে
7. index.html — ড্যাশবোর্ড কাস্টমাইজ করে (উইজেট, স্ট্যাটিস্টিক্স)
8. কাস্টম CSS — static/admin/css/ ডিরেক্টরিতে রাখতে হয়
9. কাস্টম JavaScript — static/admin/js/ ডিরেক্টরিতে রাখতে হয়
10. ড্যাশবোর্ড উইজেট — কাস্টম ডেটা দেখানোর জন্য কনটেক্সট ভেরিয়েবল পাঠাতে হয়
11. রেসপন্সিভ ডিজাইন — মোবাইল ডিভাইসের জন্য টেমপ্লেট কাস্টমাইজ করতে হয়
12. কীবোর্ড শর্টকাট — Ctrl+S, Ctrl+Enter ব্যবহার করে ফর্ম সেভ করা যায়

---

১১৭.১০ সাধারণ ভুল (Common Mistakes)

⚠️ 1. টেমপ্লেট ডিরেক্টরি সঠিকভাবে সেট না করা:

```python
# ভুল — TEMPLATES-এ DIRS সেট করা হয়নি
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'APP_DIRS': True,  # শুধু অ্যাপ টেমপ্লেট খোঁজে
    }
]

# সঠিক
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [os.path.join(BASE_DIR, 'templates')],
        'APP_DIRS': True,
    }
]
```

⚠️ 2. static ফাইল লোড করতে ভুলে যাওয়া:

```html
<!-- ভুল — static ট্যাগ লোড করা হয়নি -->
<img src="{% static 'img/logo.png' %}">

<!-- সঠিক -->
{% load static %}
<img src="{% static 'img/logo.png' %}">
```

⚠️ 3. settings.py-তে STATICFILES_DIRS সেট না করা:

```python
# ভুল — স্ট্যাটিক ফাইল লোকেশন সেট করা হয়নি
STATIC_URL = '/static/'

# সঠিক
STATIC_URL = '/static/'
STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```

⚠️ 4. টেমপ্লেটে ভুল ব্লক নাম ব্যবহার:

```html
<!-- ভুল — ব্লক নাম ভুল -->
{% block header %}{% endblock %}

<!-- সঠিক — Django অ্যাডমিনের ব্লক নাম ব্যবহার -->
{% block branding %}{% endblock %}
```

⚠️ 5. collectstatic চালাতে ভুলে যাওয়া:

```bash
# ভুল — স্ট্যাটিক ফাইল সংগ্রহ করা হয়নি
python manage.py runserver  # CSS কাজ করবে না

# সঠিক
python manage.py collectstatic
python manage.py runserver
```

---

১১৭.১১ পেশাদার টিপস (Professional Tips)

💡 1. অ্যাডমিন টেমপ্লেটে কাস্টম কনটেক্সট ভেরিয়েবল যোগ:

```python
# admin.py
class CourseAdmin(admin.ModelAdmin):
    def changelist_view(self, request, extra_context=None):
        extra_context = extra_context or {}
        extra_context['total_courses'] = Course.objects.count()
        extra_context['published_courses'] = Course.objects.filter(status='published').count()
        return super().changelist_view(request, extra_context=extra_context)
```

💡 2. অ্যাডমিন টেমপ্লেটে ফন্ট অ্যাওসাম ব্যবহার:

```html
<!-- base_site.html -->
{% block extrahead %}
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
{% endblock %}
```

💡 3. অ্যাডমিন টেমপ্লেটে ডার্ক মোড:

```css
/* custom_admin.css */
@media (prefers-color-scheme: dark) {
    body {
        background: #1a202c;
        color: #e2e8f0;
    }
    
    #header {
        background: #2d3748;
    }
    
    .form-container {
        background: #2d3748;
    }
}
```

💡 4. অ্যাডমিন টেমপ্লেটে অ্যানিমেশন:

```css
/* custom_admin.css */
.submit-row input {
    transition: all 0.3s ease;
}

.submit-row input:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 15px rgba(0,0,0,0.2);
}

.result-list-container {
    animation: fadeIn 0.5s ease;
}

@keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}
```

💡 5. অ্যাডমিন টেমপ্লেটে টুলটিপ:

```javascript
// custom_admin.js
$('[data-tooltip]').each(function() {
    $(this).hover(
        function() {
            var tooltip = $('<div class="tooltip">' + $(this).data('tooltip') + '</div>');
            $(this).append(tooltip);
            tooltip.fadeIn(200);
        },
        function() {
            $(this).find('.tooltip').remove();
        }
    );
});
```

---

১১৭.১২ Skillion প্রয়োগ (Skillion Implementation)

💼 Skillion Project-এ কাস্টম অ্যাডমিন টেমপ্লেট:

```python
# Skillion/project/admin.py
from django.contrib import admin
from django.contrib.admin import AdminSite
from django.utils.translation import gettext_lazy as _
from courses.models import Course, Enrollment
from accounts.models import Student, Teacher
from payments.models import Payment

class SkillionAdminSite(AdminSite):
    site_header = _("Skillion Learning Management System")
    site_title = _("Skillion Admin Portal")
    index_title = _("Dashboard")
    
    def get_app_list(self, request):
        """
        অ্যাপ্লিকেশন লিস্ট কাস্টমাইজ
        """
        app_list = super().get_app_list(request)
        
        # অ্যাপের অর্ডার কাস্টমাইজ
        order = {
            'Accounts': 1,
            'Courses': 2,
            'Payments': 3,
            'Quizzes': 4,
            'Forum': 5,
        }
        
        for app in app_list:
            app['order'] = order.get(app['name'], 999)
        
        app_list.sort(key=lambda x: x['order'])
        return app_list
    
    def each_context(self, request):
        """
        ড্যাশবোর্ডের জন্য কাস্টম কনটেক্সট
        """
        context = super().each_context(request)
        
        # স্ট্যাটিস্টিক্স
        context['total_courses'] = Course.objects.count()
        context['total_students'] = Student.objects.count()
        context['total_teachers'] = Teacher.objects.count()
        context['total_users'] = Student.objects.count() + Teacher.objects.count()
        
        # রেভিনিউ
        from django.db.models import Sum
        total_revenue = Payment.objects.filter(status='completed').aggregate(Sum('amount'))['amount__sum']
        context['total_revenue'] = total_revenue or 0
        
        # রিসেন্ট এনরোলমেন্ট
        context['recent_enrollments'] = Enrollment.objects.select_related(
            'student__user', 'course'
        ).order_by('-enrollment_date')[:5]
        
        # পেন্ডিং রিভিউ
        from courses.models import Review
        context['pending_reviews'] = Review.objects.filter(is_approved=False).order_by('-created_at')[:5]
        
        # রিসেন্ট অ্যাকশন
        from django.contrib.admin.models import LogEntry
        context['recent_actions'] = LogEntry.objects.select_related(
            'user', 'content_type'
        ).order_by('-action_time')[:10]
        
        # সিস্টেম ইনফো
        from django.utils import timezone
        context['current_time'] = timezone.now()
        
        return context

# কাস্টম অ্যাডমিন সাইট তৈরি
skillion_admin_site = SkillionAdminSite(name='skillion')
```

```python
# Skillion/project/urls.py
from django.contrib import admin
from django.urls import path, include
from .admin import skillion_admin_site

urlpatterns = [
    path('admin/', skillion_admin_site.urls),  # কাস্টম অ্যাডমিন
    path('admin-default/', admin.site.urls),   # ডিফল্ট অ্যাডমিন
    path('', include('courses.urls')),
    path('accounts/', include('accounts.urls')),
]
```

```html
{# templates/admin/base_site.html #}

{% extends "admin/base.html" %}

{% load static i18n %}

{% block title %}
    {{ site_title|default:_('Skillion Administration') }}
{% endblock %}

{% block branding %}
    <div id="site-name" style="display: flex; align-items: center;">
        <a href="{% url 'admin:index' %}" style="display: flex; align-items: center; text-decoration: none;">
            <img src="{% static 'img/skillion-logo-white.png' %}" alt="Skillion" height="40" style="margin-right: 12px;">
            <span style="font-size: 24px; font-weight: 700; color: #ffffff;">Skillion</span>
            <span style="font-size: 14px; color: #a0c4ff; margin-left: 12px; font-weight: 400;">
                {{ site_title|default:_('LMS Admin') }}
            </span>
        </a>
    </div>
{% endblock %}

{% block usertools %}
    <div id="user-tools" style="display: flex; align-items: center; gap: 16px;">
        {% if has_permission %}
            <span style="color: rgba(255,255,255,0.8);">
                {% blocktranslate with user=user.get_short_name %}
                    Welcome, <strong style="color: #ffffff;">{{ user }}</strong>
                {% endblocktranslate %}
            </span>
            
            {% if site_url %}
                <a href="{{ site_url }}" style="color: #a0c4ff;">
                    <i class="fas fa-globe"></i> {% translate 'View Site' %}
                </a>
            {% endif %}
            
            <a href="{% url 'admin:password_change' %}" style="color: #a0c4ff;">
                <i class="fas fa-key"></i> {% translate 'Change Password' %}
            </a>
            
            <a href="{% url 'admin:logout' %}" style="color: #ff6b6b;">
                <i class="fas fa-sign-out-alt"></i> {% translate 'Logout' %}
            </a>
        {% endif %}
    </div>
{% endblock %}

{% block extrahead %}
    {{ block.super }}
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" type="text/css" href="{% static 'admin/css/custom_admin.css' %}">
    <link rel="icon" href="{% static 'img/favicon.ico' %}">
{% endblock %}

{% block footer %}
    <div id="footer" style="text-align: center; padding: 24px; background: #f8f9fa; border-top: 1px solid #dee2e6; margin-top: 30px;">
        <p style="margin: 0; color: #718096;">
            <i class="fas fa-graduation-cap"></i>
            &copy; {% now "Y" %} Skillion Learning Management System
            <br>
            <small style="color: #a0aec0;">
                Version 2.0.0 | Built with Django
            </small>
        </p>
    </div>
{% endblock %}
```

```python
# Skillion/courses/admin.py — কাস্টম চেঞ্জলিস্ট ভিউ
from django.contrib import admin
from django.db.models import Count, Q
from .models import Course

class CourseAdmin(admin.ModelAdmin):
    list_display = ('title', 'teacher', 'status', 'student_count', 'created_at')
    list_filter = ('status', 'is_featured', 'teacher')
    search_fields = ('title', 'description')
    
    def changelist_view(self, request, extra_context=None):
        """
        চেঞ্জলিস্ট পেজে কাস্টম ডেটা যোগ
        """
        extra_context = extra_context or {}
        
        # স্ট্যাটিস্টিক্স
        queryset = self.get_queryset(request)
        extra_context['draft_count'] = queryset.filter(status='draft').count()
        extra_context['published_count'] = queryset.filter(status='published').count()
        extra_context['archived_count'] = queryset.filter(status='archived').count()
        
        # অ্যানোটেটেড কোয়েরি
        extra_context['cl'] = self.get_changelist_instance(request)
        
        return super().changelist_view(request, extra_context=extra_context)
    
    def get_queryset(self, request):
        qs = super().get_queryset(request)
        return qs.annotate(student_count=Count('enrollments', filter=Q(enrollments__is_active=True)))
    
    def student_count(self, obj):
        return obj.student_count
    student_count.short_description = 'Students'
    student_count.admin_order_field = 'student_count'
```

```python
# Skillion/courses/admin.py — কাস্টম ড্যাশবোর্ড উইজেট
from django.contrib import admin
from django.utils.html import format_html
from .models import Course, Enrollment

class DashboardWidget:
    """ড্যাশবোর্ড উইজেট ক্লাস"""
    
    @staticmethod
    def get_recent_courses(request):
        """সর্বশেষ ৫টি কোর্স"""
        return Course.objects.order_by('-created_at')[:5]
    
    @staticmethod
    def get_top_courses(request):
        """সর্বাধিক শিক্ষার্থীসম্পন্ন ৫টি কোর্স"""
        return Course.objects.annotate(
            student_count=Count('enrollments')
        ).order_by('-student_count')[:5]
    
    @staticmethod
    def get_recent_enrollments(request):
        """সর্বশেষ ৫টি এনরোলমেন্ট"""
        return Enrollment.objects.select_related(
            'student__user', 'course'
        ).order_by('-enrollment_date')[:5]
```

---

১১৭.১৩ ইন্টারভিউ প্রশ্ন (Interview Questions)

🎯 1. প্রশ্ন: Django অ্যাডমিন টেমপ্লেট কিভাবে ওভাররাইড করবেন?
উত্তর: প্রকল্পের রুটে templates/admin/ ডিরেক্টরি তৈরি করে, Django-এর ডিফল্ট অ্যাডমিন টেমপ্লেটের মতো নামে ফাইল তৈরি করে। settings.py-তে TEMPLATES-এর DIRS-এ এই ডিরেক্টরি যোগ করতে হবে। Django প্রথমে এই ডিরেক্টরি থেকে টেমপ্লেট লোড করে।

🎯 2. প্রশ্ন: base_site.html এবং base.html-এর মধ্যে পার্থক্য কী?
উত্তর: base.html হলো অ্যাডমিনের মূল টেমপ্লেট যা সম্পূর্ণ HTML স্ট্রাকচার ধারণ করে। base_site.html base.html-কে এক্সটেন্ড করে এবং শুধু সাইট-নির্দিষ্ট কাস্টমাইজেশন (ব্র্যান্ডিং, টাইটেল, হেডার) ধারণ করে। সাধারণত base_site.html কাস্টমাইজ করাই যথেষ্ট।

🎯 3. প্রশ্ন: অ্যাডমিনে কাস্টম CSS কিভাবে যোগ করবেন?
উত্তর: static/admin/css/ ডিরেক্টরিতে CSS ফাইল তৈরি করে, base_site.html-এর {% block extrahead %} ব্লকে লিংক যোগ করতে হয়। অথবা ModelAdmin-এ class Media ব্যবহার করে CSS যোগ করা যায়।

🎯 4. প্রশ্ন: অ্যাডমিন ড্যাশবোর্ডে কাস্টম ডেটা কিভাবে দেখাবেন?
উত্তর: AdminSite-এর each_context() মেথড ওভাররাইড করে কাস্টম কনটেক্সট ভেরিয়েবল যোগ করতে হয়। অথবা index.html টেমপ্লেটে সরাসরি কুয়েরি চালানো যায় (কিন্তু এটি best practice নয়)।

🎯 5. প্রশ্ন: অ্যাডমিন লগইন পেজ কিভাবে কাস্টমাইজ করবেন?
উত্তর: templates/admin/login.html তৈরি করে কাস্টম HTML এবং CSS ব্যবহার করতে পারেন। অথবা urls.py-তে LoginView-এর template_name প্যারামিটার দিয়ে কাস্টম টেমপ্লেট ব্যবহার করতে পারেন।

🎯 6. প্রশ্ন: change_list.html-এ কাস্টম স্ট্যাটিস্টিক্স কিভাবে যোগ করবেন?
উত্তর: ModelAdmin-এর changelist_view() মেথড ওভাররাইড করে extra_context-এ কাস্টম ডেটা যোগ করতে হয়। তারপর change_list.html টেমপ্লেটে সেই ভেরিয়েবল ব্যবহার করতে পারেন।

🎯 7. প্রশ্ন: অ্যাডমিন টেমপ্লেটে {% load static %} কেন ব্যবহার করেন?
উত্তর: {% load static %} ট্যাগ স্ট্যাটিক ফাইল ট্যাগ লোড করে। এটি {% static 'path/to/file' %} ব্যবহার করে স্ট্যাটিক ফাইলের URL জেনারেট করতে দেয়। STATIC_URL সেটিং অনুযায়ী URL তৈরি হয়।

🎯 8. প্রশ্ন: collectstatic কমান্ডের উদ্দেশ্য কী?
উত্তর: python manage.py collectstatic কমান্ড সব অ্যাপ এবং STATICFILES_DIRS থেকে স্ট্যাটিক ফাইল সংগ্রহ করে STATIC_ROOT ডিরেক্টরিতে কপি করে। প্রোডাকশন সার্ভারে স্ট্যাটিক ফাইল সার্ভ করার জন্য এটি প্রয়োজন।

🎯 9. প্রশ্ন: অ্যাডমিন টেমপ্লেটে কীভাবে কাস্টম JavaScript যোগ করবেন?
উত্তর: static/admin/js/ ডিরেক্টরিতে JavaScript ফাইল তৈরি করে, base_site.html-এর {% block extrahead %} বা {% block extrajs %} ব্লকে <script> ট্যাগ যোগ করতে হয়। অথবা ModelAdmin-এর class Media ব্যবহার করতে পারেন।

🎯 10. প্রশ্ন: Skillion প্রজেক্টে অ্যাডমিন টেমপ্লেট কাস্টমাইজ করার সময় কী কী বিষয় খেয়াল রাখবেন?
উত্তর:

· ব্র্যান্ডিং (লোগো, রঙ, ফন্ট) কাস্টমাইজ
· ড্যাশবোর্ডে গুরুত্বপূর্ণ স্ট্যাটিস্টিক্স দেখানো
· কাস্টম উইজেট (Recent Enrollments, Pending Reviews)
· রেসপন্সিভ ডিজাইন (মোবাইল সাপোর্ট)
· কাস্টম অ্যাকশন বাটন (Quick Actions)
· সিস্টেম স্ট্যাটাস দেখানো
· পারফরম্যান্স (কোয়েরি অপটিমাইজেশন)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১১৭ শেষ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১১৭ সম্পূর্ণরূপে শেষ হয়েছে।

আপনি কি অধ্যায় ১১৮-এ যেতে চান?
শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই