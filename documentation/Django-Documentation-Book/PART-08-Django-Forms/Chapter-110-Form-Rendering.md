━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১১০: Form Rendering
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা ModelFormset সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর আরেকটি অত্যন্ত গুরুত্বপূর্ণ বিষয়—Form Rendering—সম্পর্কে জানবো। Form Rendering হলো ফর্মকে HTML-এ কীভাবে প্রদর্শন করা হয়—তার সম্পূর্ণ প্রক্রিয়া। এই অধ্যায়ে আমরা ফর্ম রেন্ডারিং-এর প্রতিটি দিক অত্যন্ত সহজ ও বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Form Rendering কী এবং কেন এটি অপরিহার্য
• 📋 ফর্ম রেন্ডারিং-এর পদ্ধতি (as_p, as_ul, as_table)
• 🖍️ ফিল্ড-বাই-ফিল্ড রেন্ডারিং
• 🎨 কাস্টম টেমপ্লেটে ফর্ম রেন্ডারিং
• 📊 Looping মাধ্যমে ফর্ম রেন্ডারিং
• 🧩 Widget-এর মাধ্যমে রেন্ডারিং কন্ট্রোল
• 🛡️ CSRF Token রেন্ডারিং
• ⚠️ Form Rendering-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Form Rendering-এর ব্যবহারিক প্রয়োগ

───────────

১১০.১ Form Rendering-এর পরিচয়

১১০.১.১ 🔍 Form Rendering কী?

Form Rendering হলো Django ফর্মকে HTML-এ রূপান্তরিত করার প্রক্রিয়া। Django ফর্ম রেন্ডারিং-এর জন্য একাধিক পদ্ধতি সরবরাহ করে, যা আপনাকে ফর্মটি কীভাবে প্রদর্শিত হবে—তা নিয়ন্ত্রণ করতে সাহায্য করে। আপনি ফর্মটি সম্পূর্ণ অটোমেটিকভাবে রেন্ডার করতে পারেন, অথবা প্রতিটি ফিল্ড আলাদাভাবে কাস্টমাইজ করতে পারেন।

সহজ ভাষায়: Form Rendering হলো ফর্মকে "সাজানো" —HTML-এ কীভাবে দেখাবে, তা নির্ধারণ করা।

---

১১০.১.২ 🎯 Form Rendering কেন গুরুত্বপূর্ণ?

Form Rendering-এর গুরুত্ব অপরিসীম, কারণ:

১. 👤 ইউজার এক্সপেরিয়েন্স – সুন্দর ও ব্যবহারযোগ্য ফর্ম তৈরি করা যায়
२. 🎨 কাস্টমাইজেশন – প্রতিটি ফিল্ড আলাদাভাবে সাজানো যায়
३. 📱 রেস্পন্সিভ ডিজাইন – Bootstrap বা অন্যান্য CSS ফ্রেমওয়ার্ক ব্যবহার করা যায়
४. 🔧 নিয়ন্ত্রণ – ফর্মের প্রতিটি অংশের উপর পূর্ণ নিয়ন্ত্রণ
५. ♻️ পুনঃব্যবহার – একই ফর্ম বিভিন্ন জায়গায় ভিন্নভাবে রেন্ডার করা যায়

---

১১০.১.৩ 📊 রেন্ডারিং পদ্ধতির তুলনা

পদ্ধতি বর্ণনা ব্যবহার
{{ form.as_p }} <p> ট্যাগে রেন্ডার দ্রুত ও সহজ
{{ form.as_ul }} <ul> ট্যাগে রেন্ডার লিস্ট স্টাইলের জন্য
{{ form.as_table }} <table> ট্যাগে রেন্ডার টেবিল লেআউটের জন্য
Field-by-Field প্রতিটি ফিল্ড আলাদা সম্পূর্ণ কাস্টমাইজেশন
Looping লুপ দিয়ে সব ফিল্ড সামঞ্জস্যপূর্ণ স্টাইল

───────────

১১০.২ ফর্ম রেন্ডারিং-এর পদ্ধতি

১১০.২.१ 📋 as_p - Paragraph ট্যাগে রেন্ডারিং

```html
<!-- templates/form_example.html -->
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Submit</button>
</form>
```

আউটপুট HTML:

```html
<form method="post">
    <input type="hidden" name="csrfmiddlewaretoken" value="...">
    <p>
        <label for="id_name">Name:</label>
        <input type="text" name="name" maxlength="100" required id="id_name">
    </p>
    <p>
        <label for="id_email">Email:</label>
        <input type="email" name="email" required id="id_email">
    </p>
    <p>
        <label for="id_message">Message:</label>
        <textarea name="message" cols="40" rows="10" required id="id_message"></textarea>
    </p>
    <button type="submit">Submit</button>
</form>
```

───────────

১১০.২.२ 📋 as_ul - List ট্যাগে রেন্ডারিং

```html
<!-- templates/form_example.html -->
<form method="post">
    {% csrf_token %}
    <ul>
        {{ form.as_ul }}
    </ul>
    <button type="submit">Submit</button>
</form>
```

আউটপুট HTML:

```html
<form method="post">
    <input type="hidden" name="csrfmiddlewaretoken" value="...">
    <ul>
        <li>
            <label for="id_name">Name:</label>
            <input type="text" name="name" maxlength="100" required id="id_name">
        </li>
        <li>
            <label for="id_email">Email:</label>
            <input type="email" name="email" required id="id_email">
        </li>
        <li>
            <label for="id_message">Message:</label>
            <textarea name="message" cols="40" rows="10" required id="id_message"></textarea>
        </li>
    </ul>
    <button type="submit">Submit</button>
</form>
```

───────────

১১০.২.৩ 📋 as_table - Table ট্যাগে রেন্ডারিং

```html
<!-- templates/form_example.html -->
<form method="post">
    {% csrf_token %}
    <table>
        {{ form.as_table }}
    </table>
    <button type="submit">Submit</button>
</form>
```

আউটপুট HTML:

```html
<form method="post">
    <input type="hidden" name="csrfmiddlewaretoken" value="...">
    <table>
        <tr>
            <th><label for="id_name">Name:</label></th>
            <td><input type="text" name="name" maxlength="100" required id="id_name"></td>
        </tr>
        <tr>
            <th><label for="id_email">Email:</label></th>
            <td><input type="email" name="email" required id="id_email"></td>
        </tr>
        <tr>
            <th><label for="id_message">Message:</label></th>
            <td><textarea name="message" cols="40" rows="10" required id="id_message"></textarea></td>
        </tr>
    </table>
    <button type="submit">Submit</button>
</form>
```

───────────

১১০.৩ ফিল্ড-বাই-ফিল্ড রেন্ডারিং

১১০.৩.१ 🖍️ প্রতিটি ফিল্ড আলাদাভাবে রেন্ডারিং

```html
<!-- templates/form_detail.html -->
<form method="post">
    {% csrf_token %}
    
    <!-- 📝 Name Field -->
    <div class="form-group">
        <label for="{{ form.name.id_for_label }}">{{ form.name.label }}</label>
        {{ form.name }}
        {% if form.name.errors %}
            <div class="error">{{ form.name.errors }}</div>
        {% endif %}
        {% if form.name.help_text %}
            <small class="help-text">{{ form.name.help_text }}</small>
        {% endif %}
    </div>
    
    <!-- 📧 Email Field -->
    <div class="form-group">
        <label for="{{ form.email.id_for_label }}">{{ form.email.label }}</label>
        {{ form.email }}
        {% if form.email.errors %}
            <div class="error">{{ form.email.errors }}</div>
        {% endif %}
        {% if form.email.help_text %}
            <small class="help-text">{{ form.email.help_text }}</small>
        {% endif %}
    </div>
    
    <!-- 💬 Message Field -->
    <div class="form-group">
        <label for="{{ form.message.id_for_label }}">{{ form.message.label }}</label>
        {{ form.message }}
        {% if form.message.errors %}
            <div class="error">{{ form.message.errors }}</div>
        {% endif %}
        {% if form.message.help_text %}
            <small class="help-text">{{ form.message.help_text }}</small>
        {% endif %}
    </div>
    
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

───────────

📖 ফিল্ড অ্যাট্রিবিউটসমূহের ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

অ্যাট্রিবিউট বর্ণনা উদাহরণ
{{ form.field.label }} ফিল্ডের লেবেল "Name:"
{{ form.field.label_tag }} লেবেল ট্যাগ (HTML) <label for="id_name">Name:</label>
{{ form.field.id_for_label }} লেবেলের জন্য ID "id_name"
{{ form.field.value }} ফিল্ডের বর্তমান মান "John"
{{ form.field.help_text }} হেল্প টেক্সট "Enter your full name"
{{ form.field.errors }} ভ্যালিডেশন এরর "This field is required."
{{ form.field.field }} ফিল্ড অবজেক্ট CharField অবজেক্ট
{{ form.field.widget }} উইজেট অবজেক্ট TextInput অবজেক্ট

───────────

১১০.৩.२ 🖍️ Bootstrap 5 দিয়ে ফিল্ড রেন্ডারিং

```html
<!-- templates/bootstrap_form.html -->
{% load widget_tweaks %}

<form method="post">
    {% csrf_token %}
    
    <!-- 📝 Name Field with Bootstrap -->
    <div class="mb-3">
        <label for="{{ form.name.id_for_label }}" class="form-label">
            {{ form.name.label }}
        </label>
        {{ form.name|add_class:"form-control" }}
        {% if form.name.errors %}
            <div class="invalid-feedback d-block">
                {{ form.name.errors }}
            </div>
        {% endif %}
        {% if form.name.help_text %}
            <div class="form-text">{{ form.name.help_text }}</div>
        {% endif %}
    </div>
    
    <!-- 📧 Email Field with Bootstrap -->
    <div class="mb-3">
        <label for="{{ form.email.id_for_label }}" class="form-label">
            {{ form.email.label }}
        </label>
        {{ form.email|add_class:"form-control" }}
        {% if form.email.errors %}
            <div class="invalid-feedback d-block">
                {{ form.email.errors }}
            </div>
        {% endif %}
        {% if form.email.help_text %}
            <div class="form-text">{{ form.email.help_text }}</div>
        {% endif %}
    </div>
    
    <!-- 💬 Message Field with Bootstrap -->
    <div class="mb-3">
        <label for="{{ form.message.id_for_label }}" class="form-label">
            {{ form.message.label }}
        </label>
        {{ form.message|add_class:"form-control" }}
        {% if form.message.errors %}
            <div class="invalid-feedback d-block">
                {{ form.message.errors }}
            </div>
        {% endif %}
        {% if form.message.help_text %}
            <div class="form-text">{{ form.message.help_text }}</div>
        {% endif %}
    </div>
    
    <!-- ✅ Submit Button -->
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

⚠️ Note: widget_tweaks ব্যবহারের জন্য django-widget-tweaks ইনস্টল করতে হবে:

```bash
pip install django-widget-tweaks
```

এবং settings.py-তে যোগ করতে হবে:

```python
INSTALLED_APPS = [
    ...
    'widget_tweaks',
]
```

───────────

১১০.৪ Looping মাধ্যমে ফর্ম রেন্ডারিং

১১০.৪.१ 🔄 সব ফিল্ড লুপ করে রেন্ডারিং

```html
<!-- templates/form_loop.html -->
<form method="post">
    {% csrf_token %}
    
    <!-- 🔄 সব ফিল্ড লুপ -->
    {% for field in form %}
        <div class="form-group">
            <!-- 📋 ফিল্ডের লেবেল -->
            <label for="{{ field.id_for_label }}" class="form-label">
                {{ field.label }}
                {% if field.field.required %}
                    <span class="required">*</span>
                {% endif %}
            </label>
            
            <!-- 📝 ফিল্ডের ইনপুট -->
            {{ field }}
            
            <!-- ❌ ফিল্ডের এরর -->
            {% if field.errors %}
                <div class="error">
                    {{ field.errors }}
                </div>
            {% endif %}
            
            <!-- 💡 ফিল্ডের হেল্প টেক্সট -->
            {% if field.help_text %}
                <small class="help-text">{{ field.help_text }}</small>
            {% endif %}
        </div>
    {% endfor %}
    
    <!-- 🗑️ Hidden ফিল্ড (যদি থাকে) -->
    {% for hidden in form.hidden_fields %}
        {{ hidden }}
    {% endfor %}
    
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

───────────

১১০.৪.२ 🔄 শর্তসাপেক্ষে ফিল্ড রেন্ডারিং

```html
<!-- templates/form_conditional.html -->
<form method="post">
    {% csrf_token %}
    
    {% for field in form %}
        <!-- ✅ শুধু visible ফিল্ড দেখাই -->
        {% if not field.is_hidden %}
            <div class="form-group">
                <label for="{{ field.id_for_label }}">{{ field.label }}</label>
                {{ field }}
                {% if field.errors %}
                    <div class="error">{{ field.errors }}</div>
                {% endif %}
            </div>
        {% endif %}
    {% endfor %}
    
    <!-- 🗑️ Hidden ফিল্ড -->
    {% for hidden in form.hidden_fields %}
        {{ hidden }}
    {% endfor %}
    
    <button type="submit">Submit</button>
</form>
```

───────────

১১০.৪.৩ 🔄 Bootstrap Grid দিয়ে লুপ রেন্ডারিং

```html
<!-- templates/form_grid.html -->
<form method="post">
    {% csrf_token %}
    
    <div class="row">
        {% for field in form %}
            <div class="col-md-6">
                <div class="mb-3">
                    <label for="{{ field.id_for_label }}" class="form-label">
                        {{ field.label }}
                    </label>
                    {{ field|add_class:"form-control" }}
                    {% if field.errors %}
                        <div class="invalid-feedback d-block">
                            {{ field.errors }}
                        </div>
                    {% endif %}
                </div>
            </div>
            {% if forloop.counter|divisibleby:2 %}
                </div><div class="row">
            {% endif %}
        {% endfor %}
    </div>
    
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

───────────

১১০.৫ Errors রেন্ডারিং

১১০.৫.१ ❌ ফর্ম এরর রেন্ডারিং

```html
<!-- templates/form_errors.html -->
<form method="post">
    {% csrf_token %}
    
    <!-- 📋 1. Non-field errors (form-level errors) -->
    {% if form.non_field_errors %}
        <div class="alert alert-danger">
            {% for error in form.non_field_errors %}
                <p>{{ error }}</p>
            {% endfor %}
        </div>
    {% endif %}
    
    <!-- 📋 2. সব ফিল্ডের এরর একসাথে -->
    {% if form.errors %}
        <div class="alert alert-danger">
            <strong>Please correct the following errors:</strong>
            <ul>
                {% for field, errors in form.errors.items %}
                    <li>{{ field }}: {{ errors|join:", " }}</li>
                {% endfor %}
            </ul>
        </div>
    {% endif %}
    
    <!-- 📋 3. ফিল্ড-বাই-ফিল্ড এরর -->
    {% for field in form %}
        <div class="form-group {% if field.errors %}has-error{% endif %}">
            <label for="{{ field.id_for_label }}">{{ field.label }}</label>
            {{ field }}
            {% if field.errors %}
                <div class="error">
                    {% for error in field.errors %}
                        <span class="help-block">{{ error }}</span>
                    {% endfor %}
                </div>
            {% endif %}
        </div>
    {% endfor %}
    
    <button type="submit">Submit</button>
</form>
```

───────────

১১০.৫.२ 🎨 Bootstrap 5 এরর স্টাইল

```html
<!-- templates/bootstrap_errors.html -->
<form method="post">
    {% csrf_token %}
    
    <!-- 📋 Non-field errors -->
    {% if form.non_field_errors %}
        <div class="alert alert-danger" role="alert">
            {% for error in form.non_field_errors %}
                {{ error }}
            {% endfor %}
        </div>
    {% endif %}
    
    <!-- 📋 ফিল্ড-বাই-ফিল্ড -->
    {% for field in form %}
        <div class="mb-3">
            <label for="{{ field.id_for_label }}" class="form-label">
                {{ field.label }}
            </label>
            {{ field|add_class:"form-control" }}
            
            <!-- ❌ এরর মেসেজ -->
            {% if field.errors %}
                <div class="invalid-feedback d-block">
                    {% for error in field.errors %}
                        {{ error }}
                    {% endfor %}
                </div>
            {% endif %}
            
            <!-- 💡 হেল্প টেক্সট -->
            {% if field.help_text %}
                <div class="form-text">{{ field.help_text }}</div>
            {% endif %}
        </div>
    {% endfor %}
    
    <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

───────────

১১০.৬ Widget Rendering

১১০.৬.१ 🖍️ Widget অ্যাট্রিবিউট অ্যাক্সেস

```html
<!-- templates/widget_rendering.html -->
<form method="post">
    {% csrf_token %}
    
    {% for field in form %}
        <div class="form-group">
            <label for="{{ field.id_for_label }}">{{ field.label }}</label>
            
            <!-- 📝 ফিল্ড রেন্ডার -->
            {{ field }}
            
            <!-- 🖍️ Widget অ্যাট্রিবিউট -->
            <p>Field type: {{ field.field.widget.input_type }}</p>
            <p>Widget class: {{ field.field.widget.__class__.__name__ }}</p>
            
            <!-- 🎨 Widget attrs -->
            {% if field.field.widget.attrs.class %}
                <p>CSS class: {{ field.field.widget.attrs.class }}</p>
            {% endif %}
            
            <!-- 💡 হেল্প টেক্সট -->
            {% if field.help_text %}
                <small class="help-text">{{ field.help_text }}</small>
            {% endif %}
        </div>
    {% endfor %}
    
    <button type="submit">Submit</button>
</form>
```

───────────

১১০.৬.२ 🖍️ কাস্টম Widget রেন্ডারিং

```python
# forms.py
from django import forms

class CustomTextInput(forms.TextInput):
    """
    🖍️ Custom widget with additional attributes.
    """
    def __init__(self, attrs=None):
        default_attrs = {
            'class': 'custom-input',
            'placeholder': 'Enter text...',
        }
        if attrs:
            default_attrs.update(attrs)
        super().__init__(default_attrs)
    
    def render(self, name, value, attrs=None, renderer=None):
        """
        🎨 Custom render method.
        """
        if value is None:
            value = ''
        final_attrs = self.build_attrs(self.attrs, attrs)
        return f'<input type="text" name="{name}" value="{value}" {self.flatatt(final_attrs)}>'
```

```html
<!-- templates/custom_widget.html -->
<form method="post">
    {% csrf_token %}
    
    {% for field in form %}
        <div class="form-group">
            <label for="{{ field.id_for_label }}">{{ field.label }}</label>
            {{ field }}
            <!-- 🖍️ Widget HTML দেখানো -->
            <pre>{{ field.field.widget.render|safe }}</pre>
        </div>
    {% endfor %}
    
    <button type="submit">Submit</button>
</form>
```

───────────

১১০.৭ Skillion প্রজেক্টে Form Rendering-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Form Rendering-এর ব্যবহার:

```html
<!-- templates/courses/course_form.html -->
{% extends 'base.html' %}
{% load static %}
{% load widget_tweaks %}

{% block content %}
<div class="container py-4">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card shadow">
                <div class="card-header bg-primary text-white">
                    <h3 class="mb-0">
                        {% if form.instance.pk %}
                            📚 Edit Course
                        {% else %}
                            📚 Create New Course
                        {% endif %}
                    </h3>
                </div>
                <div class="card-body">
                    <form method="post" enctype="multipart/form-data" novalidate>
                        {% csrf_token %}
                        
                        <!-- 📋 Non-field errors -->
                        {% if form.non_field_errors %}
                            <div class="alert alert-danger" role="alert">
                                {% for error in form.non_field_errors %}
                                    {{ error }}
                                {% endfor %}
                            </div>
                        {% endif %}
                        
                        <!-- 📝 Title Field -->
                        <div class="mb-3">
                            <label for="{{ form.title.id_for_label }}" class="form-label">
                                {{ form.title.label }}
                                {% if form.title.field.required %}
                                    <span class="text-danger">*</span>
                                {% endif %}
                            </label>
                            {{ form.title|add_class:"form-control"|attr:"placeholder:Enter course title" }}
                            {% if form.title.errors %}
                                <div class="invalid-feedback d-block">
                                    {% for error in form.title.errors %}
                                        {{ error }}
                                    {% endfor %}
                                </div>
                            {% endif %}
                            {% if form.title.help_text %}
                                <div class="form-text">{{ form.title.help_text }}</div>
                            {% endif %}
                        </div>
                        
                        <!-- 📝 Description Field -->
                        <div class="mb-3">
                            <label for="{{ form.description.id_for_label }}" class="form-label">
                                {{ form.description.label }}
                                {% if form.description.field.required %}
                                    <span class="text-danger">*</span>
                                {% endif %}
                            </label>
                            {{ form.description|add_class:"form-control"|attr:"rows:5"|attr:"placeholder:Describe your course..." }}
                            {% if form.description.errors %}
                                <div class="invalid-feedback d-block">
                                    {% for error in form.description.errors %}
                                        {{ error }}
                                    {% endfor %}
                                </div>
                            {% endif %}
                            {% if form.description.help_text %}
                                <div class="form-text">{{ form.description.help_text }}</div>
                            {% endif %}
                        </div>
                        
                        <div class="row">
                            <!-- 💰 Price Field -->
                            <div class="col-md-6">
                                <div class="mb-3">
                                    <label for="{{ form.price.id_for_label }}" class="form-label">
                                        {{ form.price.label }}
                                        {% if form.price.field.required %}
                                            <span class="text-danger">*</span>
                                        {% endif %}
                                    </label>
                                    {{ form.price|add_class:"form-control"|attr:"placeholder:0.00" }}
                                    {% if form.price.errors %}
                                        <div class="invalid-feedback d-block">
                                            {% for error in form.price.errors %}
                                                {{ error }}
                                            {% endfor %}
                                        </div>
                                    {% endif %}
                                    {% if form.price.help_text %}
                                        <div class="form-text">{{ form.price.help_text }}</div>
                                    {% endif %}
                                </div>
                            </div>
                            
                            <!-- 🏷️ Category Field -->
                            <div class="col-md-6">
                                <div class="mb-3">
                                    <label for="{{ form.category.id_for_label }}" class="form-label">
                                        {{ form.category.label }}
                                        {% if form.category.field.required %}
                                            <span class="text-danger">*</span>
                                        {% endif %}
                                    </label>
                                    {{ form.category|add_class:"form-select" }}
                                    {% if form.category.errors %}
                                        <div class="invalid-feedback d-block">
                                            {% for error in form.category.errors %}
                                                {{ error }}
                                            {% endfor %}
                                        </div>
                                    {% endif %}
                                    {% if form.category.help_text %}
                                        <div class="form-text">{{ form.category.help_text }}</div>
                                    {% endif %}
                                </div>
                            </div>
                        </div>
                        
                        <!-- 🖼️ Thumbnail Field -->
                        <div class="mb-3">
                            <label for="{{ form.thumbnail.id_for_label }}" class="form-label">
                                {{ form.thumbnail.label }}
                            </label>
                            {{ form.thumbnail|add_class:"form-control" }}
                            {% if form.thumbnail.errors %}
                                <div class="invalid-feedback d-block">
                                    {% for error in form.thumbnail.errors %}
                                        {{ error }}
                                    {% endfor %}
                                </div>
                            {% endif %}
                            {% if form.thumbnail.help_text %}
                                <div class="form-text">{{ form.thumbnail.help_text }}</div>
                            {% endif %}
                            {% if form.instance.thumbnail %}
                                <div class="mt-2">
                                    <img src="{{ form.instance.thumbnail.url }}" alt="Thumbnail" class="img-thumbnail" style="max-height: 100px;">
                                </div>
                            {% endif %}
                        </div>
                        
                        <!-- ✅ is_published Field -->
                        <div class="mb-3 form-check">
                            {{ form.is_published|add_class:"form-check-input" }}
                            <label for="{{ form.is_published.id_for_label }}" class="form-check-label">
                                {{ form.is_published.label }}
                            </label>
                            {% if form.is_published.errors %}
                                <div class="invalid-feedback d-block">
                                    {% for error in form.is_published.errors %}
                                        {{ error }}
                                    {% endfor %}
                                </div>
                            {% endif %}
                            {% if form.is_published.help_text %}
                                <div class="form-text">{{ form.is_published.help_text }}</div>
                            {% endif %}
                        </div>
                        
                        <!-- 🗑️ Hidden Fields -->
                        {% for hidden in form.hidden_fields %}
                            {{ hidden }}
                        {% endfor %}
                        
                        <!-- 📋 Submit Buttons -->
                        <div class="d-grid gap-2 d-md-flex justify-content-md-end">
                            <a href="{% url 'course_list' %}" class="btn btn-secondary me-md-2">
                                <i class="fas fa-times"></i> Cancel
                            </a>
                            <button type="submit" class="btn btn-primary">
                                <i class="fas fa-save"></i>
                                {% if form.instance.pk %}
                                    Update Course
                                {% else %}
                                    Create Course
                                {% endif %}
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
{% endblock %}

{% block extra_css %}
<style>
    .errorlist {
        color: #dc3545;
        list-style: none;
        padding-left: 0;
        margin-top: 5px;
        font-size: 0.875rem;
    }
    .form-text {
        color: #6c757d;
        font-size: 0.875rem;
    }
    .required {
        color: #dc3545;
    }
</style>
{% endblock %}
```

───────────

১১০.৭.১ 📋 Skillion-এ Formset Rendering

```html
<!-- templates/courses/manage_lessons.html -->
{% extends 'base.html' %}
{% load static %}
{% load widget_tweaks %}

{% block content %}
<div class="container py-4">
    <div class="card shadow">
        <div class="card-header bg-success text-white">
            <h3 class="mb-0">📖 Manage Lessons for "{{ course.title }}"</h3>
        </div>
        <div class="card-body">
            <form method="post" novalidate>
                {% csrf_token %}
                
                <!-- 📋 Management Form -->
                {{ formset.management_form }}
                
                <!-- 📋 Non-form errors -->
                {% if formset.non_form_errors %}
                    <div class="alert alert-danger">
                        {% for error in formset.non_form_errors %}
                            {{ error }}
                        {% endfor %}
                    </div>
                {% endif %}
                
                <!-- 📋 Lessons Table -->
                <div class="table-responsive">
                    <table class="table table-striped table-hover">
                        <thead class="table-dark">
                            <tr>
                                <th style="width: 30%;">Lesson Title</th>
                                <th style="width: 40%;">Content</th>
                                <th style="width: 10%;">Order</th>
                                <th style="width: 15%;">Video URL</th>
                                <th style="width: 5%;">Delete</th>
                            </tr>
                        </thead>
                        <tbody>
                            {% for form in formset %}
                                <tr>
                                    <td>
                                        {{ form.id }}
                                        {{ form.title|add_class:"form-control form-control-sm" }}
                                        {% if form.title.errors %}
                                            <div class="text-danger small">{{ form.title.errors }}</div>
                                        {% endif %}
                                    </td>
                                    <td>
                                        {{ form.content|add_class:"form-control form-control-sm"|attr:"rows:2" }}
                                        {% if form.content.errors %}
                                            <div class="text-danger small">{{ form.content.errors }}</div>
                                        {% endif %}
                                    </td>
                                    <td>
                                        {{ form.order|add_class:"form-control form-control-sm" }}
                                        {% if form.order.errors %}
                                            <div class="text-danger small">{{ form.order.errors }}</div>
                                        {% endif %}
                                    </td>
                                    <td>
                                        {{ form.video_url|add_class:"form-control form-control-sm" }}
                                        {% if form.video_url.errors %}
                                            <div class="text-danger small">{{ form.video_url.errors }}</div>
                                        {% endif %}
                                    </td>
                                    <td class="text-center">
                                        {% if form.instance.pk %}
                                            <div class="form-check">
                                                {{ form.DELETE|add_class:"form-check-input" }}
                                            </div>
                                        {% endif %}
                                    </td>
                                </tr>
                            {% endfor %}
                        </tbody>
                    </table>
                </div>
                
                <!-- 📋 Submit Buttons -->
                <div class="d-grid gap-2 d-md-flex justify-content-md-end mt-3">
                    <a href="{% url 'course_detail' course.id %}" class="btn btn-secondary me-md-2">
                        <i class="fas fa-arrow-left"></i> Back to Course
                    </a>
                    <button type="submit" class="btn btn-success">
                        <i class="fas fa-save"></i> Save Lessons
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>
{% endblock %}

{% block extra_js %}
<script>
    // 🎨 Dynamic formset (add/remove lessons)
    document.addEventListener('DOMContentLoaded', function() {
        // Add lesson button
        const addButton = document.createElement('button');
        addButton.type = 'button';
        addButton.className = 'btn btn-primary mt-3';
        addButton.innerHTML = '<i class="fas fa-plus"></i> Add Lesson';
        document.querySelector('.card-body').appendChild(addButton);
        
        let formCount = parseInt(document.getElementById('id_form-TOTAL_FORMS').value);
        
        addButton.addEventListener('click', function() {
            // Clone the last form
            const forms = document.querySelectorAll('tbody tr');
            const lastForm = forms[forms.length - 1];
            const newForm = lastForm.cloneNode(true);
            
            // Clear input values
            newForm.querySelectorAll('input, textarea').forEach(input => {
                if (input.type !== 'hidden') {
                    input.value = '';
                }
            });
            
            // Update form index
            const regex = new RegExp(`form-${forms.length - 1}-`, 'g');
            newForm.innerHTML = newForm.innerHTML.replace(regex, `form-${forms.length}-`);
            
            // Append new form
            document.querySelector('tbody').appendChild(newForm);
            
            // Update TOTAL_FORMS
            formCount++;
            document.getElementById('id_form-TOTAL_FORMS').value = formCount;
        });
    });
</script>
{% endblock %}
```

───────────

📝 সারাংশ (Summary)

• 🎯 Form Rendering হলো ফর্মকে HTML-এ রূপান্তরিত করার প্রক্রিয়া
• 📋 as_p – <p> ট্যাগে রেন্ডার
• 📋 as_ul – <ul> ট্যাগে রেন্ডার
• 📋 as_table – <table> ট্যাগে রেন্ডার
• 🖍️ Field-by-Field – প্রতিটি ফিল্ড আলাদাভাবে রেন্ডার
• 🔄 Looping – লুপ দিয়ে সব ফিল্ড রেন্ডার
• 🎨 Bootstrap – widget_tweaks দিয়ে ক্লাস যোগ
• ❌ Errors – ফর্ম ও ফিল্ড-লেভেল এরর রেন্ডার
• 💼 Skillion-এ Form Rendering: CourseForm, LessonFormset

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ CSRF Token ভুলে যাওয়া – ফর্মে {% csrf_token %} না দেওয়া। ✅ সমাধান: ফর্মের ভিতরে {% csrf_token %} দিন।

২. ❌ enctype ভুলে যাওয়া – ফাইল আপলোডের জন্য enctype="multipart/form-data" না দেওয়া। ✅ সমাধান: ফর্ম ট্যাগে enctype যোগ করুন।

৩. ❌ field.errors না দেখানো – ইউজার এরর দেখতে পায় না। ✅ সমাধান: {{ field.errors }} দেখান।

४. ❌ management_form ভুলে যাওয়া – Formset-এ management_form না দেওয়া। ✅ সমাধান: {{ formset.management_form }} দিন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 🎨 Bootstrap ব্যবহার করুন – widget_tweaks দিয়ে ক্লাস যোগ করুন।

```html
{{ field|add_class:"form-control" }}
```

२. ❌ Errors সব সময় দেখান – ইউজার ফিডব্যাকের জন্য।

```html
{% if field.errors %}
    <div class="error">{{ field.errors }}</div>
{% endif %}
```

३. 🔄 Looping ব্যবহার করুন – সামঞ্জস্যপূর্ণ স্টাইলের জন্য।

```html
{% for field in form %}
    <div class="form-group">{{ field }}</div>
{% endfor %}
```

४. 📋 Non-field errors দেখান – ফর্ম-লেভেল এররের জন্য।

```html
{% if form.non_field_errors %}
    <div class="alert alert-danger">{{ form.non_field_errors }}</div>
{% endif %}
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🎯 as_p, as_ul, as_table-এর মধ্যে পার্থক্য কী?

উত্তর: as_p <p> ট্যাগে, as_ul <ul> ট্যাগে, as_table <table> ট্যাগে ফর্ম রেন্ডার করে।

---

প্রশ্ন ২: 🖍️ ফিল্ড-বাই-ফিল্ড রেন্ডারিং কেন ব্যবহার করবেন?

উত্তর: সম্পূর্ণ কাস্টমাইজেশন, CSS ক্লাস যোগ, এবং প্রতিটি ফিল্ড আলাদাভাবে সাজানোর জন্য।

---

প্রশ্ন ৩: ❌ field.errors কীভাবে দেখাবেন?

উত্তর: {{ field.errors }} ব্যবহার করে বা লুপ করে {% for error in field.errors %}{{ error }}{% endfor %}।

---

প্রশ্ন ৪: 🛡️ CSRF Token কী এবং কেন ব্যবহার করবেন?

উত্তর: CSRF Token ফর্ম সাবমিটের সময় ক্রস-সাইট রিকোয়েস্ট ফোরজারি প্রতিরোধ করে। {% csrf_token %} দিয়ে যোগ করা যায়।

---

প্রশ্ন ৫: 🔄 Formset-এ management_form কী?

উত্তর: management_form Formset-এর মেটাডেটা ধারণ করে (TOTAL_FORMS, INITIAL_FORMS, ইত্যাদি)।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১১০ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১১১-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই