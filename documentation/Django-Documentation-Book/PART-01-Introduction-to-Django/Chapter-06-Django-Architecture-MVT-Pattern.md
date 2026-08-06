অধ্যায় ৬: Django Architecture (MVT Pattern)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে জেনেছি, Django একটি ওয়েব ফ্রেমওয়ার্ক। কিন্তু একটি ফ্রেমওয়ার্ক কীভাবে কাজ করে? এর ভিতরের কাঠামো (Structure) কেমন? Django-র ডিজাইনাররা কেন এটিকে নির্দিষ্টভাবে সাজিয়েছেন?

এই অধ্যায়ে আমরা Django-র আর্কিটেকচার (Architecture) বা অভ্যন্তরীণ কাঠামো জানবো। বিশেষ করে, আমরা জানবো MVT (Model-View-Template) প্যাটার্ন সম্পর্কে। আমরা শেখাবো যেন আপনি কোনো কিছুই জানেন না—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• আর্কিটেকচার বলতে কী বোঝায় এবং কেন এটি গুরুত্বপূর্ণ
• MVT প্যাটার্নের প্রতিটি অংশের বিস্তারিত ব্যাখ্যা
• Model কী, কেন এটি দরকার, এবং এটি কীভাবে কাজ করে
• View কী, কেন এটি দরকার, এবং এটি কীভাবে কাজ করে
• Template কী, কেন এটি দরকার, এবং এটি কীভাবে কাজ করে
• Django-তে URL Dispatcher-এর ভূমিকা (যাকে কন্ট্রোলার বলা যায়)
• MVC (Model-View-Controller) এর সাথে MVT-এর তুলনা
• Django-তে একটি রিকোয়েস্ট কীভাবে প্রবাহিত হয় (Request Flow)
• প্রতিটি অংশের মধ্যে সম্পর্ক এবং যোগাযোগের পদ্ধতি

───────────

৬.১ আর্কিটেকচার কী?

৬.১.১ আর্কিটেকচার বলতে কী বোঝায়?

আর্কিটেকচার (Architecture) শব্দটি এসেছে স্থাপত্য শিল্প থেকে। একটি বাড়ির আর্কিটেকচার মানে হলো তার নকশা (Design) বা গঠন (Structure)—কোথায় কী থাকবে, কীভাবে সবকিছু সংযুক্ত থাকবে।

সফটওয়্যার আর্কিটেকচার (Software Architecture) হলো একটি সফটওয়্যারের সামগ্রিক গঠন ও নকশা। এটি নির্ধারণ করে:

· সফটওয়্যারটির বিভিন্ন অংশ কী কী হবে
· প্রতিটি অংশের কাজ কী হবে
· অংশগুলো কীভাবে একে অপরের সাথে যোগাযোগ করবে
· ডেটা কীভাবে এক জায়গা থেকে অন্য জায়গায় যাবে

৬.১.২ কেন আর্কিটেকচার গুরুত্বপূর্ণ?

আর্কিটেকচার গুরুত্বপূর্ণ কারণ:

১. সুসংগঠিত কোড (Organized Code)

· আর্কিটেকচার থাকলে কোড কোথায় রাখবেন তা জানেন
· কোড পড়তে ও বুঝতে সহজ হয়
· নতুন ডেভেলপার টিমে যোগ দিলে দ্রুত বুঝতে পারে

২. পুনরায় ব্যবহারযোগ্যতা (Reusability)

· একটি অংশ অন্য প্রকল্পে ব্যবহার করা যায়
· কোড ডুপ্লিকেশন কমে

৩. রক্ষণাবেক্ষণ (Maintenance)

· কোড পরিবর্তন করা সহজ হয়
· বাগ ফিক্স করা সহজ হয়
· নতুন ফিচার যোগ করা সহজ হয়

৪. টিমওয়ার্ক (Teamwork)

· টিমের সদস্যরা একই স্ট্রাকচার অনুসরণ করে
· কাজ ভাগ করে নেওয়া সহজ হয়

৫. স্কেলেবিলিটি (Scalability)

· অ্যাপ্লিকেশন বড় করলে আর্কিটেকচার সাহায্য করে
· নতুন ফিচার যোগ করলেও আর্কিটেকচার ঠিক থাকে

৬.১.৩ ওয়েব ফ্রেমওয়ার্কের আর্কিটেকচার

ওয়েব ফ্রেমওয়ার্কগুলোর সাধারণত একটি ডিজাইন প্যাটার্ন (Design Pattern) থাকে। এটি হলো একটি পরীক্ষিত সমাধান (Proven Solution) যা বারবার ব্যবহার করা যায়।

দুটি সবচেয়ে জনপ্রিয় ডিজাইন প্যাটার্ন হলো:

১. MVC (Model-View-Controller)

· পুরোনো এবং খুবই জনপ্রিয়
· Ruby on Rails, Laravel, Spring MVC ব্যবহার করে

২. MVT (Model-View-Template)

· Django-র নিজস্ব প্যাটার্ন
· MVC-র মতোই, কিন্তু একটু ভিন্ন

---

৬.২ Django-র MVT প্যাটার্ন

৬.২.১ MVT-এর পূর্ণরূপ

MVT মানে:

· M = Model (মডেল)
· V = View (ভিউ)
· T = Template (টেমপ্লেট)

৬.২.২ MVT-এর একটি সাদৃশ্য (Analogy)

MVT বোঝার জন্য একটি রেস্টুরেন্টের সাদৃশ্য দেওয়া যাক:

```
রেস্টুরেন্টে যা হয়:
১. আপনি (User) মেনু দেখেন → এটি Template
২. আপনি অর্ডার দেন (URL Request) → URL Dispatcher
৩. ওয়েটার অর্ডার নিয়ে রান্নাঘরে যায় → View
৪. রান্নাঘরে শেফ রেসিপি অনুযায়ী খাবার তৈরি করে → Model (ডেটা প্রসেসিং)
৫. রান্না শেষে ওয়েটার আপনার টেবিলে খাবার নিয়ে আসে → Template (HTML)

Django-তে যা হয়:
১. আপনি (User) ব্রাউজারে URL টাইপ করেন
২. URL Dispatcher (urls.py) দেখে কোন View-এ পাঠাবে
৩. View (views.py) ডেটা প্রসেস করে
৪. Model (models.py) ডেটাবেস থেকে ডেটা নিয়ে আসে
৫. Template (HTML) ডেটা দিয়ে HTML তৈরি করে ব্রাউজারে পাঠায়
```

৬.২.৩ MVT-এর প্রতিটি অংশের কাজ

অংশ কাজ ফাইল সাদৃশ্য
Model ডেটাবেসের সাথে কথা বলে models.py ডেটাবেস ম্যানেজার
View বিজনেস লজিক ধারণ করে views.py কন্ট্রোলার/ওয়েটার
Template ইউজার ইন্টারফেস তৈরি করে .html ফাইল মেনু/প্লেট

---

৬.৩ Model (মডেল)

৬.৩.১ Model কী?

Model হলো Django অ্যাপ্লিকেশনের ডেটা লেয়ার (Data Layer)। এটি ডেটাবেসের সাথে কাজ করে।

সহজ ভাষায়: Model হলো সেই অংশ যা ডেটাবেসে কীভাবে ডেটা সংরক্ষণ করা হবে, তা নির্ধারণ করে এবং ডেটাবেস থেকে ডেটা আনে, সংরক্ষণ করে, আপডেট করে, বা ডিলিট করে।

৬.৩.২ Model-এর কাজ

Model-এর প্রধান কাজগুলো হলো:

১. ডেটার স্ট্রাকচার নির্ধারণ করা

· ডেটাবেসে কী কী ফিল্ড (Field) থাকবে
· প্রতিটি ফিল্ড কী ধরনের ডেটা রাখবে (টেক্সট, নাম্বার, ডেট, ইত্যাদি)
· ফিল্ডগুলোর মধ্যে সম্পর্ক কী হবে

২. ডেটাবেসে ডেটা সংরক্ষণ করা

· নতুন ডেটা ডেটাবেসে সেভ করা
· ডেটা সেভ করার আগে যাচাই করা

৩. ডেটাবেস থেকে ডেটা আনা

· নির্দিষ্ট শর্ত অনুযায়ী ডেটা খোঁজা
· এক বা একাধিক রেকর্ড আনা
· সম্পর্কিত ডেটা আনা

৪. ডেটা আপডেট করা

· বিদ্যমান ডেটা পরিবর্তন করা
· পরিবর্তন ডেটাবেসে সেভ করা

৫. ডেটা ডিলিট করা

· ডেটাবেস থেকে ডেটা মুছে ফেলা

৬.৩.3 Model-এর উদাহরণ

Django-তে একটি Model তৈরি করা হয় models.py ফাইলে।

```python
# models.py (Skillion Project-এর জন্য)

from django.db import models

class Student(models.Model):
    # Model-এর ফিল্ডগুলো
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    date_of_birth = models.DateField()
    enrolled_date = models.DateTimeField(auto_now_add=True)
    is_active = models.BooleanField(default=True)
    
    def __str__(self):
        return f"{self.first_name} {self.last_name}"
    
    def get_full_name(self):
        return f"{self.first_name} {self.last_name}"
```

৬.৩.4 Model-এর উপাদানসমূহ

উপাদান ব্যাখ্যা উদাহরণ
Field ডেটাবেসের কলাম first_name, email
Field Type ডেটার ধরন CharField, EmailField, DateField
Field Options ফিল্ডের বিশেষ বৈশিষ্ট্য max_length, unique, default
Meta Class Model-এর মেটাডেটা db_table, ordering
Methods Model-এর ফাংশন str, get_full_name
Relationships অন্য Model-এর সাথে সম্পর্ক ForeignKey, ManyToManyField

৬.৩.5 Model কীভাবে ডেটাবেসে টেবিল তৈরি করে?

যখন আপনি একটি Model তৈরি করেন এবং মাইগ্রেশন (Migration) চালান, তখন Django সেই Model-এর জন্য ডেটাবেসে একটি টেবিল তৈরি করে।

```
Python Model:                           ডেটাবেস টেবিল:
class Student(models.Model):            CREATE TABLE students_student (
    first_name = models.CharField()      id INTEGER PRIMARY KEY,
    email = models.EmailField()          first_name VARCHAR(100),
    age = models.IntegerField()          email VARCHAR(254),
                                         age INTEGER
                                        );
```

৬.৩.6 Model-এর Internal Workflow (অভ্যন্তরীণ কাজ)

Django-তে একটি Model যখন ডেটা সেভ করে, তখন কী ঘটে:

```
Step 1:  আপনি কোড লেখেন → student.save()
Step 2:  Django Model-এর save() মেথড কল হয়
Step 3:  Django ডেটা ভ্যালিডেট করে (যাচাই করে)
Step 4:  Django pre_save সিগন্যাল পাঠায় (যদি থাকে)
Step 5:  Django SQL INSERT বা UPDATE কোয়েরি তৈরি করে
Step 6:  Django ডেটাবেসে কোয়েরি পাঠায়
Step 7:  ডেটাবেস ডেটা সংরক্ষণ করে
Step 8:  Django post_save সিগন্যাল পাঠায় (যদি থাকে)
Step 9:  Django সফলতার বার্তা দেয়
```

৬.৩.7 Model ব্যবহার না করলে কী হতো?

যদি Django-তে Model না থাকত, তাহলে:

১. আপনাকে নিজে SQL লিখতে হতো:

```sql
INSERT INTO students_student (first_name, email, age) 
VALUES ('John', 'john@email.com', 25);
```

২. ডেটাবেস কানেকশন নিজে ম্যানেজ করতে হতো:

```python
import sqlite3
conn = sqlite3.connect('database.db')
cursor = conn.cursor()
cursor.execute("INSERT INTO ...")
conn.commit()
```

৩. ডেটা ভ্যালিডেশন নিজে করতে হতো:

```python
if len(first_name) > 100:
    raise ValueError("First name too long")
if '@' not in email:
    raise ValueError("Invalid email")
```

৪. সম্পর্ক ম্যানেজ করা কঠিন হতো:

```python
# ডেটাবেস থেকে কোর্সের শিক্ষার্থীদের আনা
cursor.execute("SELECT * FROM students WHERE course_id = 5")
```

Model এই সব কাজ খুব সহজ করে দেয়।

৬.৩.8 Real Project Usage (Skillion-এ Model)

Skillion Project-এ Model-এর ব্যবহার:

```python
# Skillion/models.py

class Course(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    teacher = models.ForeignKey(Teacher, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    
    def get_students_count(self):
        return self.enrollment_set.count()

class Enrollment(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
    is_completed = models.BooleanField(default=False)
```

---

৬.৪ View (ভিউ)

৬.৪.১ View কী?

View হলো Django অ্যাপ্লিকেশনের বিজনেস লজিক (Business Logic) লেয়ার। এটি ব্যবহারকারীর রিকোয়েস্ট গ্রহণ করে, প্রয়োজনীয় ডেটা প্রসেস করে, এবং টেমপ্লেটে ডেটা পাঠায়।

সহজ ভাষায়: View হলো সেই অংশ যা "কী করতে হবে" তা নির্ধারণ করে। এটি Model থেকে ডেটা নিয়ে আসে, প্রয়োজনীয় প্রসেসিং করে, এবং Template-এ পাঠায়।

৬.৪.২ View-এর কাজ

View-এর প্রধান কাজগুলো হলো:

১. রিকোয়েস্ট গ্রহণ করা

· ব্যবহারকারী কী চায় তা বোঝা
· URL থেকে প্যারামিটার নেওয়া

২. ডেটা প্রসেস করা

· Model থেকে ডেটা আনা
· ডেটা ফিল্টার করা
· ডেটা সর্ট করা
· ডেটা ক্যালকুলেশন করা

৩. ডেটা টেমপ্লেটে পাঠানো

· Context (প্রসঙ্গ) তৈরি করা
· Template-এ ডেটা পাঠানো

৪. রেসপন্স তৈরি করা

· HTML পেজ রিটার্ন করা
· JSON রেসপন্স রিটার্ন করা
· Redirect করা
· Error পেজ রিটার্ন করা

৬.৪.৩ View-এর উদাহরণ

Django-তে View তৈরি করা হয় views.py ফাইলে।

Function-Based View (FBV):

```python
# views.py

from django.shortcuts import render
from .models import Course

def course_list(request):
    # ১. Model থেকে ডেটা আনা
    courses = Course.objects.filter(is_active=True)
    
    # ২. Context তৈরি করা
    context = {
        'courses': courses,
        'title': 'All Courses'
    }
    
    # ৩. Template-এ ডেটা পাঠানো
    return render(request, 'courses/list.html', context)
```

Class-Based View (CBV):

```python
from django.views.generic import ListView
from .models import Course

class CourseListView(ListView):
    model = Course
    template_name = 'courses/list.html'
    context_object_name = 'courses'
    
    def get_queryset(self):
        return Course.objects.filter(is_active=True)
```

৬.৪.৪ View-এর প্রকারভেদ

প্রকার বিবরণ উদাহরণ
Function-Based View (FBV) সাধারণ Python ফাংশন def my_view(request)
Class-Based View (CBV) Python ক্লাস class MyView(View)
Generic View রেডিমেড CBV ListView, DetailView
API View REST API-র জন্য APIView, ViewSet

৬.৪.5 View-এর Internal Workflow (অভ্যন্তরীণ কাজ)

Django-তে একটি View যখন রিকোয়েস্ট পায়, তখন কী ঘটে:

```
Step 1:  URL Dispatcher একটি View চিহ্নিত করে
Step 2:  Django View ফাংশন বা ক্লাস কল করে
Step 3:  View request অবজেক্ট পায়
Step 4:  View URL থেকে প্যারামিটার নেয় (যদি থাকে)
Step 5:  View Model থেকে ডেটা নিয়ে আসে
Step 6:  View ডেটা প্রসেস করে (প্রয়োজন অনুযায়ী)
Step 7:  View Context (ডেটা) তৈরি করে
Step 8:  View Template লোড করে
Step 9:  View Context দিয়ে Template রেন্ডার করে
Step 10: View HttpResponse তৈরি করে
Step 11: HttpResponse ক্লায়েন্টে পাঠায়
```

৬.৪.6 View ব্যবহার না করলে কী হতো?

যদি Django-তে View না থাকত, তাহলে:

১. URL সরাসরি HTML দেখাতে পারত না:

· কোন লজিক থাকত না
· শুধু স্ট্যাটিক পেজ দেখানো যেত

২. ডেটা প্রসেস করা যেত না:

· কারো প্রোফাইল দেখাতে হলে ডেটা আনা যেত না
· সার্চ করা যেত না

৩. ফর্ম প্রসেস করা যেত না:

· লগইন করা যেত না
· ডেটা সেভ করা যেত না

৪. অথেন্টিকেশন করা যেত না:

· কে লগইন করেছে তা বোঝা যেত না
· পারমিশন চেক করা যেত না

৬.৪.7 Real Project Usage (Skillion-এ View)

Skillion Project-এ View-এর ব্যবহার:

```python
# Skillion/views.py

from django.shortcuts import render, get_object_or_404
from django.contrib.auth.decorators import login_required
from .models import Course, Enrollment

def home(request):
    # হোমপেজ - সক্রিয় কোর্স দেখায়
    courses = Course.objects.filter(is_active=True)[:6]
    return render(request, 'home.html', {'courses': courses})

@login_required
def course_detail(request, course_id):
    # নির্দিষ্ট কোর্সের বিস্তারিত
    course = get_object_or_404(Course, id=course_id)
    is_enrolled = Enrollment.objects.filter(
        student=request.user.student, 
        course=course
    ).exists()
    return render(request, 'courses/detail.html', {
        'course': course,
        'is_enrolled': is_enrolled
    })

@login_required
def enroll_course(request, course_id):
    # কোর্সে এনরোল করা
    course = get_object_or_404(Course, id=course_id)
    Enrollment.objects.create(
        student=request.user.student,
        course=course
    )
    return redirect('course_detail', course_id=course_id)
```

---

৬.৫ Template (টেমপ্লেট)

৬.৫.১ Template কী?

Template হলো Django অ্যাপ্লিকেশনের প্রেজেন্টেশন লেয়ার (Presentation Layer)। এটি ব্যবহারকারীকে যা দেখানো হয় তা তৈরি করে।

সহজ ভাষায়: Template হলো সেই অংশ যা HTML তৈরি করে। এটি View থেকে ডেটা নিয়ে সেটিকে HTML-এ রূপান্তরিত করে এবং ব্যবহারকারীর ব্রাউজারে পাঠায়।

৬.৫.২ Template-এর কাজ

Template-এর প্রধান কাজগুলো হলো:

১. HTML তৈরি করা

· পেজের কাঠামো তৈরি করা
· CSS ও JavaScript যোগ করা

২. ডেটা প্রদর্শন করা

· View থেকে পাঠানো ডেটা HTML-এ দেখানো
· ডেটা ফরম্যাট করা (তারিখ, নাম্বার, ইত্যাদি)

৩. লজিক প্রয়োগ করা

· শর্ত অনুযায়ী কিছু দেখানো বা না দেখানো
· লুপ দিয়ে ডেটার তালিকা দেখানো

৪. লেআউট ম্যানেজ করা

· বেস টেমপ্লেট থেকে ইনহেরিট করা
· একাধিক পেজে একই লেআউট ব্যবহার করা

৬.৫.৩ Template-এর উদাহরণ

Django-তে Template তৈরি করা হয় .html ফাইলে (সাধারণত templates ফোল্ডারে)।

```html
<!-- templates/courses/list.html -->

{% extends "base.html" %}

{% block title %}{{ title }}{% endblock %}

{% block content %}
    <div class="container">
        <h1>{{ title }}</h1>
        <div class="row">
            {% for course in courses %}
                <div class="col-md-4">
                    <div class="card">
                        <div class="card-body">
                            <h5 class="card-title">{{ course.title }}</h5>
                            <p class="card-text">{{ course.description|truncatewords:20 }}</p>
                            <p class="card-text">Price: ${{ course.price }}</p>
                            <a href="{% url 'course_detail' course.id %}" 
                               class="btn btn-primary">View Details</a>
                        </div>
                    </div>
                </div>
            {% empty %}
                <p>No courses available.</p>
            {% endfor %}
        </div>
    </div>
{% endblock %}
```

৬.৫.৪ Template-এর উপাদানসমূহ

উপাদান সিনট্যাক্স কাজ উদাহরণ
Variable {{ variable }} ডেটা দেখানো {{ course.title }}
Tag {% tag %} লজিক প্রয়োগ {% if %} {% for %}
Filter {{ var\|filter }} ডেটা ফরম্যাট করা {{ date\|date:"D d M Y" }}
Comment {# comment #} মন্তব্য {# This is a comment #}
Inheritance {% extends %} বেস টেমপ্লেট থেকে নেওয়া {% extends "base.html" %}
Block {% block %} কন্টেন্টের জায়গা {% block content %}{% endblock %}
Include {% include %} অন্য টেমপ্লেট অন্তর্ভুক্ত {% include "header.html" %}

৬.৫.5 Template-এর Internal Workflow (অভ্যন্তরীণ কাজ)

Django-তে একটি Template যখন রেন্ডার হয়, তখন কী ঘটে:

```
Step 1:  View render() ফাংশন কল করে
Step 2:  Django Template Loader টেমপ্লেট খোঁজে
Step 3:  Django টেমপ্লেট ফাইল পড়ে
Step 4:  Django টেমপ্লেট পার্স করে (Token-এ ভাগ করে)
Step 5:  Django Context (ডেটা) প্রয়োগ করে
Step 6:  Django Variables-এর মান বসায়
Step 7:  Django Tags-কে Process করে
Step 8:  Django Filters প্রয়োগ করে
Step 9:  Django সম্পূর্ণ HTML স্ট্রিং তৈরি করে
Step 10: Django HttpResponse-এ HTML পাঠায়
```

৬.৫.6 Template ব্যবহার না করলে কী হতো?

যদি Django-তে Template না থাকত, তাহলে:

১. HTML নিজে তৈরি করতে হতো:

```python
def course_list(request):
    courses = Course.objects.all()
    html = "<html><body><ul>"
    for course in courses:
        html += f"<li>{course.title}</li>"
    html += "</ul></body></html>"
    return HttpResponse(html)
```

এটি খুব কষ্টকর এবং ভুল হওয়ার সম্ভাবনা বেশি।

২. ডিজাইন পরিবর্তন করা কঠিন হতো:

· HTML কোড Python কোডের সাথে মিশে থাকত
· ডিজাইনাররা কাজ করতে পারত না

৩. কোড পুনরায় ব্যবহার করা কঠিন হতো:

· প্রতিটি পেজের HTML আলাদা করে লিখতে হতো
· হেডার, ফুটার প্রতিটি পেজে কপি করতে হতো

৪. ডেটা ফরম্যাট করা কঠিন হতো:

· তারিখ, নাম্বার ফরম্যাট করা নিজে করতে হতো
· HTML এস্কেপ করা নিজে করতে হতো

৬.৫.7 Real Project Usage (Skillion-এ Template)

Skillion Project-এ Template-এর ব্যবহার:

base.html (সব পেজের বেস টেমপ্লেট):

```html
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}Skillion LMS{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    <nav>
        <a href="{% url 'home' %}">Home</a>
        {% if user.is_authenticated %}
            <a href="{% url 'dashboard' %}">Dashboard</a>
            <a href="{% url 'logout' %}">Logout</a>
        {% else %}
            <a href="{% url 'login' %}">Login</a>
            <a href="{% url 'register' %}">Register</a>
        {% endif %}
    </nav>
    
    <main>
        {% block content %}{% endblock %}
    </main>
    
    <footer>
        <p>&copy; 2025 Skillion LMS</p>
    </footer>
</body>
</html>
```

dashboard.html (শিক্ষার্থীর ড্যাশবোর্ড):

```html
{% extends "base.html" %}

{% block title %}My Dashboard{% endblock %}

{% block content %}
    <h1>Welcome, {{ user.student.first_name }}</h1>
    <h2>My Courses</h2>
    <ul>
        {% for enrollment in user.student.enrollment_set.all %}
            <li>
                <a href="{% url 'course_detail' enrollment.course.id %}">
                    {{ enrollment.course.title }}
                </a>
                {% if enrollment.is_completed %}✅{% endif %}
            </li>
        {% empty %}
            <p>You are not enrolled in any course.</p>
        {% endfor %}
    </ul>
    <a href="{% url 'course_list' %}">Browse Courses</a>
{% endblock %}
```

---

৬.৬ URL Dispatcher (urls.py)

৬.৬.১ URL Dispatcher কী?

URL Dispatcher হলো Django-র সেই অংশ যা নির্ধারণ করে কোন URL-এ কোন View কল হবে। এটি Django-র রাউটার (Router) বা কন্ট্রোলারের (Controller) মতো কাজ করে।

সহজ ভাষায়: URL Dispatcher হলো একটি ম্যাপ (Map) যা বলে, "যদি কেউ এই URL-এ আসে, তাহলে ঐ View-এ পাঠাও"।

৬.৬.২ URL Dispatcher-এর কাজ

URL Dispatcher-এর প্রধান কাজগুলো হলো:

১. URL Pattern নির্ধারণ করা

· কোন URL-এ কী আসবে তা নির্ধারণ করা
· URL-এ Variable (প্যারামিটার) ব্যবহার করা

২. View-এর সাথে ম্যাপ করা

· প্রতিটি URL Pattern-এর সাথে একটি View সংযুক্ত করা

৩. URL থেকে প্যারামিটার নেওয়া

· URL থেকে ID, Slug, ইত্যাদি নেওয়া
· View-এ প্যারামিটার হিসেবে পাঠানো

৪. URL নাম দেওয়া (Naming)

· প্রতিটি URL-এর একটি নাম দেওয়া
· টেমপ্লেটে নাম ব্যবহার করা

৬.৬.৩ URL Dispatcher-এর উদাহরণ

Django-তে URL Dispatcher তৈরি করা হয় urls.py ফাইলে।

```python
# myproject/urls.py (প্রজেক্টের প্রধান URL)

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('courses.urls')),
    path('accounts/', include('django.contrib.auth.urls')),
]
```

```python
# courses/urls.py (অ্যাপের URL)

from django.urls import path
from . import views

app_name = 'courses'

urlpatterns = [
    # home/ → views.home
    path('', views.home, name='home'),
    
    # courses/ → views.course_list
    path('courses/', views.course_list, name='course_list'),
    
    # courses/5/ → views.course_detail (id=5)
    path('courses/<int:course_id>/', views.course_detail, name='course_detail'),
    
    # courses/5/enroll/ → views.enroll_course
    path('courses/<int:course_id>/enroll/', views.enroll_course, name='enroll_course'),
    
    # category/django/ → views.category_view (slug='django')
    path('category/<slug:slug>/', views.category_view, name='category'),
]
```

৬.৬.4 URL Path Converters

Django-তে বিভিন্ন ধরনের Path Converter (পাথ কনভার্টার) আছে:

Converter ব্যবহার উদাহরণ
str যেকোনো স্ট্রিং (ডিফল্ট) <str:name>
int শুধু পূর্ণসংখ্যা <int:age>
slug শুধু অক্ষর, সংখ্যা, হাইফেন, আন্ডারস্কোর <slug:slug>
uuid UUID ফরম্যাট <uuid:user_id>
path যেকোনো পাথ (স্ল্যাশ সহ) <path:file_path>

৬.৬.5 URL Dispatcher-এর Internal Workflow

Django-তে একটি URL কীভাবে কাজ করে:

```
Step 1:  ব্যবহারকারী URL টাইপ করে → www.example.com/courses/5/
Step 2:  Django সমস্ত URL Pattern চেক করে
Step 3:  Django 'courses/5/' Pattern খোঁজে
Step 4:  Django Pattern খুঁজে পায় → courses/<int:course_id>/
Step 5:  Django course_id=5 পায়
Step 6:  Django সংশ্লিষ্ট View খোঁজে → views.course_detail
Step 7:  Django View কল করে → course_detail(request, course_id=5)
Step 8:  View কাজ করে এবং রেসপন্স দেয়
```

৬.৬.6 URL Dispatcher ব্যবহার না করলে কী হতো?

যদি Django-তে URL Dispatcher না থাকত, তাহলে:

১. URL নিজে পার্স করতে হতো:

```python
def handle_request(request):
    path = request.path
    if path == '/':
        return home(request)
    elif path.startswith('/courses/'):
        parts = path.split('/')
        course_id = parts[2]
        return course_detail(request, course_id)
```

এটি কষ্টকর এবং ভুল হওয়ার সম্ভাবনা বেশি।

২. URL পরিবর্তন করা কঠিন হতো:

· URL পরিবর্তন করলে সব জায়গায় পরিবর্তন করতে হতো
· টেমপ্লেটে URL হার্ডকোড করতে হতো

৩. রিভার্স রেজলভার কাজ করত না:

· {% url %} ট্যাগ কাজ করত না
· reverse() ফাংশন কাজ করত না

---

৬.7 Django-তে রিকোয়েস্ট ফ্লো (Request Flow)

৬.7.1 সম্পূর্ণ রিকোয়েস্ট ফ্লো

Django-তে একটি রিকোয়েস্ট কীভাবে প্রবাহিত হয়, তা ধাপে ধাপে দেখা যাক:

```
           ┌─────────────────────────────────────────────────────────────┐
           │                      Django Server                         │
           │                                                             │
User ─────▶│  ১. Request (GET /courses/5/)                              │
           │      ↓                                                     │
           │  ২. Middleware (Request Stage)                             │
           │      ↓                                                     │
           │  ৩. URL Dispatcher (urls.py)                               │
           │      ├─ Pattern Matching                                   │
           │      └─ Find View → course_detail                          │
           │      ↓                                                     │
           │  ৪. View (views.py)                                        │
           │      ├─ Get Parameters (course_id=5)                       │
           │      ├─ Model Query → Course.objects.get(id=5)             │
           │      ├─ Database (SQL Query)                               │
           │      ├─ Database Returns Data                              │
           │      ├─ Create Context                                     │
           │      └─ Call Template                                      │
           │      ↓                                                     │
           │  ৫. Template (HTML)                                        │
           │      ├─ Load Template File                                 │
           │      ├─ Apply Context                                      │
           │      ├─ Process Variables, Tags, Filters                   │
           │      └─ Generate HTML                                      │
           │      ↓                                                     │
           │  ৬. Response (HttpResponse)                                │
           │      ├─ Create HTTP Response                               │
           │      ├─ Add Headers                                        │
           │      └─ Return HTML Content                                │
           │      ↓                                                     │
           │  ৭. Middleware (Response Stage)                            │
           │      ↓                                                     │
           │  ৮. Response to User                                       │
           └─────────────────────────────────────────────────────────────┘
                     │
                     ▼
           User's Browser receives HTML
```

৬.7.2 ধাপে ধাপে ব্যাখ্যা

ধাপ ১: Request আসে

· ব্যবহারকারী ব্রাউজারে URL টাইপ করে: www.skillion.com/courses/5/
· ব্রাউজার সার্ভারে HTTP Request পাঠায়

ধাপ ২: Middleware (Request Stage)

· Request Middleware-এর মধ্য দিয়ে যায়
· Authentication Middleware চেক করে (কে লগইন করেছে)
· Session Middleware সেশন ডেটা লোড করে
· CSRF Middleware CSRF টোকেন চেক করে

ধাপ ৩: URL Dispatcher

· Django urls.py-তে Pattern খোঁজে
· courses/<int:course_id>/ Pattern মেলে
· course_id = 5 পায়
· views.course_detail View চিহ্নিত করে

ধাপ ৪: View

· View কল হয়: course_detail(request, course_id=5)
· View Model থেকে ডেটা আনে: Course.objects.get(id=5)
· Django ORM SQL Query তৈরি করে
· Database থেকে ডেটা আসে
· View Context তৈরি করে: {'course': course, 'is_enrolled': True}
· View Template কল করে: render(request, 'course_detail.html', context)

ধাপ ৫: Template

· Template Loader টেমপ্লেট ফাইল খোঁজে
· টেমপ্লেট পায়: templates/course_detail.html
· Django Context প্রয়োগ করে
· Variables-এর মান বসায়: {{ course.title }} → "Django Basics"
· Tags প্রসেস করে: {% if is_enrolled %} → True
· Filters প্রয়োগ করে: {{ course.price|floatformat:2 }} → "49.99"
· সম্পূর্ণ HTML তৈরি হয়

ধাপ ৬: Response

· Django HttpResponse তৈরি করে
· HTML কন্টেন্ট যোগ করে
· HTTP Status Code যোগ করে (200 OK)
· Headers যোগ করে (Content-Type: text/html)

ধাপ ৭: Middleware (Response Stage)

· Response Middleware-এর মধ্য দিয়ে যায়
· GZip Middleware কম্প্রেস করে (যদি সেট করা থাকে)

ধাপ ৮: Response পাঠানো হয়

· সার্ভার Response ক্লায়েন্টে পাঠায়
· ব্রাউজার HTML রেন্ডার করে
· ব্যবহারকারী পেজ দেখতে পায়

---

৬.8 MVC (Model-View-Controller) vs MVT (Model-View-Template)

৬.8.1 MVC কী?

MVC (Model-View-Controller) হলো সবচেয়ে জনপ্রিয় ডিজাইন প্যাটার্ন।

অংশ কাজ
Model ডেটাবেসের সাথে কাজ করে
View ইউজার ইন্টারফেস তৈরি করে (HTML)
Controller ইউজারের ইনপুট নেয়, Model ও View-এর মধ্যে সমন্বয় করে

৬.8.2 MVC-তে কাজের ধাপ

```
User → Controller → Model → Controller → View → User
```

৬.8.3 MVT-তে কাজের ধাপ

```
User → URL Dispatcher → View → Model → View → Template → User
```

৬.8.4 MVT এবং MVC-র মধ্যে পার্থক্য

দিক MVC MVT (Django)
Controller আছে (বড় অংশ) নেই (Django নিজে handle করে)
View ইউজার ইন্টারফেস (HTML) বিজনেস লজিক (Python)
Template নেই (View-এর অংশ) ইউজার ইন্টারফেস (HTML)
Routing Controller করে URL Dispatcher করে
কন্ট্রোল ডেভেলপারকে বেশি কন্ট্রোল দেয় Django বেশি কন্ট্রোল নেয়

৬.8.5 সাদৃশ্য (Analogy)

MVC (রেস্টুরেন্ট):

· Model: রান্নাঘর (খাবার তৈরি)
· View: প্লেটে খাবার সাজানো (প্রেজেন্টেশন)
· Controller: ওয়েটার (অর্ডার নেওয়া ও পরিবেশন করা)

MVT (Django-র রেস্টুরেন্ট):

· Model: রান্নাঘর (খাবার তৈরি)
· Template: প্লেটে খাবার সাজানো (প্রেজেন্টেশন)
· View: শেফ (রেসিপি অনুযায়ী খাবার তৈরির নির্দেশ দেওয়া)
· URL Dispatcher: ম্যানেজার (অর্ডার কোথায় যাবে তা বলা)

৬.8.6 Django কেন MVT ব্যবহার করে?

Django MVT ব্যবহার করার কারণ:

১. সহজতর (Simpler)

· ডেভেলপারদের কম জিনিস মনে রাখতে হয়
· Controller-এর কাজ Django নিজে করে নেয়

২. পুনরায় ব্যবহারযোগ্য (Reusable)

· View এবং Template আলাদা, তাই পুনরায় ব্যবহারযোগ্য

৩. Django-র ডিজাইন ফিলোসফি

· "Explicit is better than implicit"
· "Don't Repeat Yourself"

---

৬.9 সারাংশ ডায়াগ্রাম

```
╔═══════════════════════════════════════════════════════════════════════╗
║                         DJANGO MVT ARCHITECTURE                       ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║   ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐   ║
║   │    USER       │    │   BROWSER    │    │     REQUEST          │   ║
║   │   (ব্রাউজার)  │───▶│  (Chrome)    │───▶│  (HTTP Request)     │   ║
║   └──────────────┘    └──────────────┘    └──────────────────────┘   ║
║                           │                         │                ║
║                           │                         ▼                ║
║                           │               ┌──────────────────────┐   ║
║                           │               │   MIDDLEWARE         │   ║
║                           │               │  (Authentication,    │   ║
║                           │               │   Session, CSRF)     │   ║
║                           │               └──────────────────────┘   ║
║                           │                         │                ║
║                           │                         ▼                ║
║                           │               ┌──────────────────────┐   ║
║                           │               │   URL DISPATCHER     │   ║
║                           │               │   (urls.py)          │   ║
║                           │               └──────────────────────┘   ║
║                           │                         │                ║
║                           │                         ▼                ║
║                           │               ┌──────────────────────┐   ║
║                           │               │   VIEW (views.py)    │   ║
║                           │               │  • Business Logic    │   ║
║                           │               │  • Data Processing   │   ║
║                           │               └──────────────────────┘   ║
║                           │                    │           │         ║
║                           │                    │           ▼         ║
║                           │                    │    ┌─────────────────║
║                           │                    │    │ MODEL (models.py)║
║                           │                    │    │ • Database      ║
║                           │                    │    │ • Data Storage  ║
║                           │                    │    └─────────────────║
║                           │                    │           │         ║
║                           │                    │           ▼         ║
║                           │                    │    ┌─────────────────║
║                           │                    │    │  DATABASE       ║
║                           │                    │    │ (PostgreSQL/    ║
║                           │                    │    │  SQLite/MySQL)  ║
║                           │                    │    └─────────────────║
║                           │                    │                      ║
║                           │                    ▼                      ║
║                           │      ┌─────────────────────────────┐     ║
║                           │      │   TEMPLATE (HTML/CSS/JS)    │     ║
║                           │      │  • User Interface           │     ║
║                           │      │  • Data Rendering           │     ║
║                           │      └─────────────────────────────┘     ║
║                           │                         │                ║
║                           ▼                         ▼                ║
║   ┌──────────────┐    ┌──────────────────────────────────────┐       ║
║   │    USER       │◀───│           RESPONSE (HTML)            │       ║
║   │   (ব্রাউজার)  │    │       (HTTP Response)               │       ║
║   └──────────────┘    └──────────────────────────────────────┘       ║
║                                                                       ║
╚═══════════════════════════════════════════════════════════════════════╝
```

---

───────────

📝 সারাংশ (Summary)

· আর্কিটেকচার হলো সফটওয়্যারের গঠন ও নকশা, যা কোডকে সুসংহত ও রক্ষণাবেক্ষণযোগ্য করে
· MVT (Model-View-Template) হলো Django-র আর্কিটেকচার প্যাটার্ন
· Model (models.py) ডেটাবেসের সাথে কাজ করে, ডেটা সংরক্ষণ ও পরিচালনা করে
· View (views.py) বিজনেস লজিক ধারণ করে, Model থেকে ডেটা নিয়ে Template-এ পাঠায়
· Template (.html) ইউজার ইন্টারফেস তৈরি করে, ডেটা দিয়ে HTML তৈরি করে
· URL Dispatcher (urls.py) নির্ধারণ করে কোন URL-এ কোন View কল হবে
· Middleware Request ও Response-এর মাঝখানে কাজ করে
· Django-তে রিকোয়েস্ট ফ্লো: User → Middleware → URL Dispatcher → View → Model → Template → Response
· MVC (Model-View-Controller) এর সাথে MVT-এর পার্থক্য: MVC-তে Controller থাকে, MVT-তে তা URL Dispatcher দ্বারা প্রতিস্থাপিত হয়
· MVT-তে View হলো বিজনেস লজিক, Template হলো UI

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Model-এ বিজনেস লজিক রাখা বিজনেস লজিক View-এ রাখুন, Model শুধু ডেটা নিয়ে কাজ করবে
View-এ ডেটাবেস কোয়েরি লেখা Model-এ Method তৈরি করে View-তে কল করুন
Template-এ জটিল লজিক রাখা জটিল লজিক View-এ রাখুন, Template শুধু দেখানোর জন্য
URL-এ হার্ডকোড করা {% url %} ট্যাগ বা reverse() ব্যবহার করুন
MVT এবং MVC গুলিয়ে ফেলা MVT-তে View হলো লজিক, MVC-তে View হলো UI

---

💡 পেশাদার টিপস (Professional Tips)

১. Model-এ Methods যোগ করুন: Model-এ ডেটা প্রসেসিং মেথড রাখুন, যাতে View-কে হালকা রাখা যায়।

২. View-কে হালকা রাখুন: View-এ কম লজিক রাখুন, বেশি লজিক Model বা Utils-এ রাখুন।

৩. Template Inheritance ব্যবহার করুন: Base Template তৈরি করে সব পেজে ব্যবহার করুন।

৪. URL Naming করুন: প্রতিটি URL-এর নাম দিন, যাতে টেমপ্লেটে সহজে ব্যবহার করা যায়।

৫. Middleware বুঝুন: Middleware কীভাবে কাজ করে তা জানলে Debugging সহজ হয়।

---

🏋️ ব্যায়াম (Exercises)

১. MVT-এর প্রতিটি অংশের কাজ কী?

২. Django-তে একটি রিকোয়েস্ট কীভাবে প্রবাহিত হয়? ধাপে ধাপে লিখুন।

৩. MVC এবং MVT-এর মধ্যে ৩টি পার্থক্য লিখুন।

৪. Model, View, এবং Template-এর জন্য আলাদা আলাদা উদাহরণ দিন।

৫. URL Dispatcher কী কাজ করে?

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: MVT ডেমো অ্যাপ

একটি Django অ্যাপ তৈরি করুন যা MVT প্যাটার্ন ডেমনস্ট্রেট করে।

কী করতে হবে:

১. একটি Django প্রকল্প তৈরি করুন
২. একটি অ্যাপ তৈরি করুন (যেমন: blog)
৩. একটি Model তৈরি করুন (যেমন: Post with title, content, date)
৪. অ্যাডমিন প্যানেলে Model রেজিস্টার করুন
৫. একটি View তৈরি করুন যা সব Post দেখায়
৬. একটি Template তৈরি করুন যা Post-এর তালিকা দেখায়
৭. URL সেটআপ করুন
৮. সবকিছু কাজ করছে কিনা চেক করুন

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ MVT Architecture:

Skillion একটি Learning Management System (LMS)। এখানে MVT প্যাটার্ন কীভাবে কাজ করে:

Model (models.py):

```python
class Course(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    teacher = models.ForeignKey(User, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)

class Enrollment(models.Model):
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
```

View (views.py):

```python
def course_list(request):
    courses = Course.objects.filter(is_active=True)
    return render(request, 'courses/list.html', {'courses': courses})

def enroll_course(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    Enrollment.objects.create(student=request.user, course=course)
    return redirect('course_list')
```

Template (templates/courses/list.html):

```html
{% extends "base.html" %}
{% block content %}
    <h1>Available Courses</h1>
    {% for course in courses %}
        <div class="course-card">
            <h2>{{ course.title }}</h2>
            <p>{{ course.description }}</p>
            <p>Price: ${{ course.price }}</p>
            <a href="{% url 'enroll_course' course.id %}">Enroll</a>
        </div>
    {% endfor %}
{% endblock %}
```

URL Dispatcher (urls.py):

```python
urlpatterns = [
    path('courses/', views.course_list, name='course_list'),
    path('courses/<int:course_id>/enroll/', views.enroll_course, name='enroll_course'),
]
```

Skillion-তে MVT-এর সুবিধা:

1. Model: ডেটা সংরক্ষণ ও সম্পর্ক ম্যানেজ করা সহজ
2. View: বিজনেস লজিক পরিষ্কারভাবে আলাদা
3. Template: ডিজাইনাররা সহজে কাজ করতে পারে
4. URL Dispatcher: URL গুলো সুন্দর ও অর্থপূর্ণ

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Django-তে MVT কী?

উত্তর: MVT হলো Django-র আর্কিটেকচার প্যাটার্ন। MVT মানে:

· Model: ডেটাবেস লেয়ার, ডেটা সংরক্ষণ ও পরিচালনা করে
· View: বিজনেস লজিক লেয়ার, Model থেকে ডেটা নিয়ে Template-এ পাঠায়
· Template: প্রেজেন্টেশন লেয়ার, ইউজার ইন্টারফেস তৈরি করে

---

প্রশ্ন ২: MVC এবং MVT-এর মধ্যে পার্থক্য কী?

উত্তর: MVC-তে Controller থাকে যা ইউজারের ইনপুট নেয় এবং Model ও View-এর মধ্যে সমন্বয় করে। MVT-তে Controller-এর কাজ URL Dispatcher করে। MVC-তে View হলো UI, MVT-তে View হলো বিজনেস লজিক, এবং Template হলো UI।

---

প্রশ্ন ৩: Django-তে রিকোয়েস্ট ফ্লো কী?

উত্তর:

```
User → Middleware → URL Dispatcher → View → Model → Database → View → Template → Response → User
```

---

প্রশ্ন ৪: Django-তে Model কী কাজ করে?

উত্তর: Model ডেটাবেসের সাথে কাজ করে। এটি ডেটার স্ট্রাকচার নির্ধারণ করে, ডেটা সংরক্ষণ, আপডেট, ডিলিট, এবং ডেটাবেস থেকে ডেটা আনার কাজ করে। Django ORM Model-এর মাধ্যমে SQL কোয়েরি তৈরি করে।

---

প্রশ্ন ৫: Django-তে View কী কাজ করে?

উত্তর: View বিজনেস লজিক ধারণ করে। এটি URL Dispatcher থেকে রিকোয়েস্ট পায়, Model থেকে ডেটা নিয়ে আসে, ডেটা প্রসেস করে, Context তৈরি করে, এবং Template-এ পাঠায়। View HttpResponse রিটার্ন করে।

---

প্রশ্ন ৬: Django-তে Template কী কাজ করে?

উত্তর: Template ইউজার ইন্টারফেস তৈরি করে। এটি View থেকে ডেটা (Context) নেয়, HTML তৈরি করে, Variables-এর মান বসায়, Tags ও Filters প্রসেস করে, এবং সম্পূর্ণ HTML স্ট্রিং তৈরি করে যা ব্যবহারকারীকে দেখানো হয়।

---

প্রশ্ন ৭: Django-তে URL Dispatcher কী?

উত্তর: URL Dispatcher (urls.py) নির্ধারণ করে কোন URL-এ কোন View কল হবে। এটি URL Pattern-এর সাথে View-কে ম্যাপ করে, URL থেকে প্যারামিটার নেয়, এবং View-এ পাঠায়। এটি Django-র রাউটার বা কন্ট্রোলারের মতো কাজ করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 6 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই