অধ্যায় ৭: Django's Philosophy

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Django-র আর্কিটেকচার জেনেছি। এখন প্রশ্ন হলো—Django-এর ডিজাইনাররা কোন চিন্তাভাবনা বা দর্শন (Philosophy) মাথায় রেখে এই ফ্রেমওয়ার্কটি তৈরি করেছেন? কেন তারা নির্দিষ্ট কিছু সিদ্ধান্ত নিয়েছেন? Django-কে অন্য ফ্রেমওয়ার্ক থেকে আলাদা করে কী?

এই অধ্যায়ে আমরা Django-এর দর্শন (Philosophy) বা ডিজাইন নীতি (Design Principles) জানবো। আমরা শেখাবো যেন আপনি কোনো কিছুই জানেন না—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Django-এর ১০টি মূল ডিজাইন নীতি (Design Principles)
• DRY (Don't Repeat Yourself) নীতি ও তার গুরুত্ব
• "Explicit is better than implicit" নীতি
• "Keep It Simple, Stupid" (KISS) নীতি
• "Batteries-included" দর্শন
• Django-এর স্লোগান ও তার অর্থ
• Django-এর ডিজাইন ডিসিশনের পেছনের কারণ
• Django-এর কমিউনিটি মান ও নীতিমালা
• Django-এর ভবিষ্যৎ দৃষ্টিভঙ্গি

───────────

৭.১ Django-এর দর্শন কী?

৭.১.১ দর্শন বলতে কী বোঝায়?

দর্শন (Philosophy) মানে হলো কোনো কিছুর মৌলিক বিশ্বাস, নীতি, বা চিন্তাভাবনা। যখন আমরা কোনো সফটওয়্যারের দর্শন নিয়ে কথা বলি, তখন আমরা বোঝাই—এই সফটওয়্যারটি কীভাবে ডিজাইন করা হয়েছে, ডিজাইনাররা কী ভেবেছেন, এবং ব্যবহারকারীদের জন্য তাদের কী প্রত্যাশা।

৭.১.২ Django-এর দর্শন কেন গুরুত্বপূর্ণ?

Django-এর দর্শন জানা গুরুত্বপূর্ণ কারণ:

১. সঠিকভাবে Django ব্যবহার করতে সাহায্য করে

· দর্শন জানলে বুঝতে পারেন কেন কিছু কাজ Django-তে নির্দিষ্টভাবে করতে হয়
· Django-র Best Practices অনুসরণ করতে পারেন

২. ডিজাইন ডিসিশন বুঝতে সাহায্য করে

· কেন Django কিছু ফিচার যোগ করেছে বা বাদ দিয়েছে তা বুঝতে পারেন
· কেন কিছু কাজ Django-তে সহজ এবং কিছু কঠিন তা বুঝতে পারেন

৩. সমস্যা সমাধানে সাহায্য করে

· কোনো সমস্যায় পড়লে দর্শন জানলে সমাধান খুঁজতে সহজ হয়
· Django-র ডকুমেন্টেশন ও কোড পড়তে সহজ হয়

৪. Django কমিউনিটিতে অংশগ্রহণে সাহায্য করে

· কমিউনিটির মান ও নীতিমালা বুঝতে পারেন
· Django-তে অবদান রাখতে চাইলে দর্শন জানা দরকার

---

৭.২ Django-এর স্লোগান (Slogan)

৭.২.১ Django-এর বিখ্যাত স্লোগান

Django-এর সবচেয়ে বিখ্যাত স্লোগানটি হলো:

"The web framework for perfectionists with deadlines."

৭.২.২ স্লোগানটির অর্থ

এই স্লোগানটির প্রতিটি অংশের অর্থ বোঝা যাক:

"Perfectionists" (পারফেকশনিস্ট বা পূর্ণতাবাদী)

· যারা মানসম্পন্ন কাজ করতে চান
· যারা কোডের গুণমান নিয়ে চিন্তা করেন
· যারা অ্যাপ্লিকেশনটি সঠিকভাবে কাজ করে তা নিশ্চিত করতে চান
· যারা ডিজাইন ও আর্কিটেকচার নিয়ে ভাবেন

"Deadlines" (ডেডলাইন বা সময়সীমা)

· যাদের কাজ শেষ করার নির্দিষ্ট সময় আছে
· যাদের দ্রুত কাজ করতে হয়
· যাদের প্রজেক্ট ডেলিভারি তারিখ মেনে চলতে হয়
· যারা ব্যবসায়িক চাপে কাজ করেন

স্লোগানটির সারমর্ম:
Django এমন একটি ফ্রেমওয়ার্ক যা আপনাকে দ্রুত (দেখুন: deadlines) এবং মানসম্পন্ন (দেখুন: perfectionists) ওয়েব অ্যাপ্লিকেশন তৈরি করতে সাহায্য করে। এটি দ্রুততার সাথে মান বজায় রাখার একটি ভারসাম্য তৈরি করে।

৭.২.৩ স্লোগানটি কীভাবে Django-কে প্রতিফলিত করে?

স্লোগানের অংশ Django-তে কীভাবে প্রতিফলিত হয়
Perfectionists উন্নত সিকিউরিটি, ক্লিন কোড, ভালো ডকুমেন্টেশন, বেস্ট প্র্যাকটিস
Deadlines দ্রুত ডেভেলপমেন্ট, Batteries-included, অ্যাডমিন প্যানেল, ORM

---

৭.৩ Django-এর ১০টি মূল ডিজাইন নীতি

Django-এর অফিসিয়াল ডকুমেন্টেশন ১০টি ডিজাইন নীতি উল্লেখ করেছে। এগুলো হলো Django-এর মৌলিক চিন্তাভাবনা।

৭.৩.১ নীতি ১: DRY (Don't Repeat Yourself)

DRY মানে "Don't Repeat Yourself" বা "নিজেকে পুনরাবৃত্তি করো না"।

এর মানে কী?

একই কোড বা একই লজিক বারবার না লিখে, সেটিকে একটি জায়গায় লিখে পুনরায় ব্যবহার করা।

উদাহরণ:

DRY না (খারাপ পদ্ধতি):

```python
# views.py - বারবার একই কোড
def student_list(request):
    students = Student.objects.filter(is_active=True)
    return render(request, 'students/list.html', {'students': students})

def teacher_list(request):
    teachers = Teacher.objects.filter(is_active=True)
    return render(request, 'teachers/list.html', {'teachers': teachers})

def course_list(request):
    courses = Course.objects.filter(is_active=True)
    return render(request, 'courses/list.html', {'courses': courses})
```

DRY (ভালো পদ্ধতি):

```python
# utils.py - একটি জায়গায় কোড
def get_active_objects(model):
    return model.objects.filter(is_active=True)

# views.py - পুনরায় ব্যবহার
def student_list(request):
    students = get_active_objects(Student)
    return render(request, 'students/list.html', {'students': students})

def teacher_list(request):
    teachers = get_active_objects(Teacher)
    return render(request, 'teachers/list.html', {'teachers': teachers})

def course_list(request):
    courses = get_active_objects(Course)
    return render(request, 'courses/list.html', {'courses': courses})
```

DRY-এর সুবিধা:

· কোড কম হয়
· কোড পড়তে ও বুঝতে সহজ হয়
· বাগ ফিক্স করা সহজ হয় (এক জায়গায় পরিবর্তন করলেই সব জায়গায় হয়)
· নতুন ফিচার যোগ করা সহজ হয়

Django-তে DRY-এর প্রয়োগ:

জায়গা কীভাবে DRY প্রয়োগ করা হয়
Models Model Inheritance, Abstract Models
Views Class-Based Views, Mixins
Templates Template Inheritance, Include
URLs URL Includes, URL Namespaces
Forms ModelForm, Form Inheritance

৭.৩.২ নীতি ২: Explicit is Better Than Implicit

"Explicit is better than implicit" মানে "স্পষ্টতা অস্পষ্টতার চেয়ে ভালো"।

এর মানে কী?

কোডে কী হচ্ছে তা স্পষ্টভাবে বোঝা উচিত। কোড পড়ে বোঝা উচিত যে এটি কী করছে, কীভাবে করছে, এবং কেন করছে। জাদুর মতো কিছু কাজ করা উচিত নয়—সবকিছুর পেছনে যুক্তি থাকা উচিত।

উদাহরণ:

Implicit (অস্পষ্ট, খারাপ পদ্ধতি):

```python
# কী হচ্ছে বোঝা যাচ্ছে না
result = process_data(input)
# process_data কী করছে? কীভাবে করছে? কোথায় সংরক্ষণ করছে?
```

Explicit (স্পষ্ট, ভালো পদ্ধতি):

```python
# কী হচ্ছে স্পষ্টভাবে বোঝা যাচ্ছে
student = Student.objects.get(id=student_id)
student.email = new_email
student.save()
# স্পষ্ট: Student Model থেকে ডেটা আনা হচ্ছে, ইমেইল পরিবর্তন করা হচ্ছে, সেভ করা হচ্ছে
```

Django-তে Explicit-এর প্রয়োগ:

জায়গা কীভাবে Explicit প্রয়োগ করা হয়
URLs প্রতিটি URL Pattern স্পষ্টভাবে উল্লেখ করা হয়
Settings সব সেটিংস স্পষ্টভাবে কনফিগার করা হয়
Models প্রতিটি ফিল্ড স্পষ্টভাবে উল্লেখ করা হয়
Views প্রতিটি View-এর কাজ স্পষ্টভাবে লেখা হয়

৭.৩.৩ নীতি ৩: Keep It Simple, Stupid (KISS)

KISS মানে "Keep It Simple, Stupid" বা "সহজ রাখো, বোকা"।

এর মানে কী?

সবসময় সহজ সমাধান খোঁজো। জটিল সমাধান এড়িয়ে চলো। কোড যত সহজ হবে, তা তত ভালো হবে।

উদাহরণ:

জটিল (খারাপ পদ্ধতি):

```python
# খুব জটিল উপায়ে ডেটা আনা
def get_student_courses(student_id):
    student = Student.objects.select_related('enrollment_set__course').prefetch_related('enrollment_set__course__teacher').get(id=student_id)
    courses = []
    for enrollment in student.enrollment_set.all():
        courses.append({
            'title': enrollment.course.title,
            'teacher': enrollment.course.teacher.name,
            'enrolled_date': enrollment.enrolled_date
        })
    return courses
```

সহজ (ভালো পদ্ধতি):

```python
# সহজ উপায়ে ডেটা আনা
def get_student_courses(student_id):
    student = Student.objects.get(id=student_id)
    return student.enrollment_set.select_related('course')
```

Django-তে KISS-এর প্রয়োগ:

জায়গা কীভাবে KISS প্রয়োগ করা হয়
ORM সহজ QuerySet API
Templates সহজ Template Language
Forms সহজ Form API
Admin সহজ Admin Interface

৭.৩.৪ নীতি ৪: Batteries-included

"Batteries-included" মানে "ব্যাটারি সংযুক্ত" বা "সবকিছু আগে থেকেই আছে"।

এর মানে কী?

Django-তে অনেক গুরুত্বপূর্ণ ফিচার আগে থেকেই আছে। আপনাকে আলাদাভাবে ইনস্টল করতে হয় না। এটি ব্যবহারের জন্য প্রস্তুত।

Django-তে যা আগে থেকেই আছে:

ফিচার কাজ
Admin Panel ডেটাবেস ম্যানেজ করা
Authentication লগইন, রেজিস্ট্রেশন
ORM ডেটাবেসের সাথে কাজ করা
Forms ইনপুট নেওয়া ও যাচাই করা
Sessions ব্যবহারকারীর অবস্থা রাখা
Caching পেজ দ্রুত লোড করা
Testing কোড টেস্ট করা
Internationalization বহুভাষিক সাপোর্ট

Batteries-included-এর সুবিধা:

সুবিধা ব্যাখ্যা
দ্রুত শুরু আলাদা কিছু ইনস্টল করতে হয় না
কম নির্ভরতা কম প্যাকেজ ব্যবহার করতে হয়
সুসংগততা সব ফিচার একসাথে ভালো কাজ করে
নিরাপত্তা ডিফল্ট সেটিংস নিরাপদ

৭.৩.৫ নীতি ৫: Loose Coupling

"Loose Coupling" মানে "ঢিলা সংযোগ" বা "দুর্বল সম্পর্ক"।

এর মানে কী?

একটি অংশের পরিবর্তন অন্য অংশকে প্রভাবিত করবে না। প্রতিটি অংশ স্বাধীনভাবে কাজ করতে পারে।

উদাহরণ:

Tight Coupling (শক্ত সম্পর্ক, খারাপ):

```python
# View সরাসরি Database Query করছে
def student_list(request):
    # সরাসরি SQL Query
    students = Student.objects.raw("SELECT * FROM students WHERE is_active = 1")
    return render(request, 'students.html', {'students': students})
```

Loose Coupling (ঢিলা সম্পর্ক, ভালো):

```python
# View Model-এর Method ব্যবহার করছে
def student_list(request):
    students = Student.get_active_students()  # Model-এর Method
    return render(request, 'students.html', {'students': students})

# models.py
class Student(models.Model):
    @classmethod
    def get_active_students(cls):
        return cls.objects.filter(is_active=True)
```

Django-তে Loose Coupling-এর প্রয়োগ:

অংশ কীভাবে Loose Coupling প্রয়োগ করা হয়
Model-View Model এবং View আলাদা
View-Template View এবং Template আলাদা
URL-View URL এবং View আলাদা
App অ্যাপগুলো আলাদা ও পুনরায় ব্যবহারযোগ্য

৭.৩.৬ নীতি ৬: Less Code

"Less Code" মানে "কম কোড"।

এর মানে কী?

কম কোড লিখে বেশি কাজ করা। কোড যত কম হবে, বাগ তত কম হবে, রক্ষণাবেক্ষণ তত সহজ হবে।

উদাহরণ:

বেশি কোড (খারাপ):

```python
# অনেক কোড লিখতে হচ্ছে
def create_student(request):
    if request.method == 'POST':
        name = request.POST.get('name')
        email = request.POST.get('email')
        age = request.POST.get('age')
        # ভ্যালিডেশন
        if not name:
            return render(request, 'error.html', {'error': 'Name required'})
        if not email:
            return render(request, 'error.html', {'error': 'Email required'})
        if '@' not in email:
            return render(request, 'error.html', {'error': 'Invalid email'})
        # সেভ করা
        student = Student(name=name, email=email, age=age)
        student.save()
        return redirect('student_list')
    return render(request, 'create_student.html')
```

কম কোড (ভালো):

```python
# কম কোডে কাজ শেষ
from django.views.generic import CreateView
from .models import Student
from .forms import StudentForm

class StudentCreateView(CreateView):
    model = Student
    form_class = StudentForm
    template_name = 'create_student.html'
    success_url = '/students/'
```

Django-তে Less Code-এর প্রয়োগ:

জায়গা কীভাবে Less Code প্রয়োগ করা হয়
Generic Views ListView, DetailView, CreateView
ModelForm Model থেকে Form তৈরি
ORM কম কোডে জটিল Query
Admin মিনিটে Admin তৈরি

৭.৩.৭ নীতি ৭: Consistency

"Consistency" মানে "সুসংগততা" বা "একতা"।

এর মানে কী?

সব জায়গায় একই প্যাটার্ন ও নিয়ম অনুসরণ করা। এক জায়গায় যে পদ্ধতি, অন্য জায়গায়ও সেই পদ্ধতি।

Django-তে Consistency-এর উদাহরণ:

জায়গা প্যাটার্ন
Model Fields সব Field-এর একই API
View Methods সব View-এর একই API
Template Tags সব Template Tag-এর একই সিনট্যাক্স
URL Patterns সব URL Pattern-এর একই ফরম্যাট

৭.৩.৮ নীতি ৮: Don't Repeat Yourself (পুনরাবৃত্তি)

(এটি পূর্বে আলোচিত DRY-এর সাথে সম্পর্কিত, তবে এখানে আলাদাভাবে উল্লেখ করা হয়েছে)

৭.৩.৯ নীতি ৯: Pythonic

"Pythonic" মানে "পাইথনিক" বা "পাইথনের মতো"।

এর মানে কী?

Django Python-এর স্টাইল ও দর্শন অনুসরণ করে। Python যেভাবে কোড লেখার জন্য উৎসাহিত করে, Django সেভাবেই লেখা।

Pythonic কোডের বৈশিষ্ট্য:

বৈশিষ্ট্য উদাহরণ
Readable কোড পড়তে সহজ
Simple জটিলতা এড়ানো
Explicit স্পষ্টতা
Elegant সুন্দর সমাধান

Django-তে Pythonic-এর উদাহরণ:

```python
# Pythonic style
students = Student.objects.filter(is_active=True).order_by('name')

# Non-Pythonic style (যা Django-তে নেই)
students = Student.objects.filter(is_active=True)
students = students.order_by('name')
```

৭.৩.১০ নীতি ১০: Testability

"Testability" মানে "টেস্টযোগ্যতা"।

এর মানে কী?

Django কোড টেস্ট করা সহজ। Django-তে বিল্ট-ইন টেস্টিং ফ্রেমওয়ার্ক আছে।

Django-তে Testability-এর প্রয়োগ:

```python
# tests.py
from django.test import TestCase
from .models import Student

class StudentModelTest(TestCase):
    def test_student_creation(self):
        student = Student.objects.create(
            name='John Doe',
            email='john@example.com'
        )
        self.assertEqual(student.name, 'John Doe')
        self.assertEqual(str(student), 'John Doe')
```

---

৭.4 Django-এর অন্যান্য গুরুত্বপূর্ণ নীতি

৭.৪.১ Convention Over Configuration

"Convention Over Configuration" মানে "কনফিগারেশনের চেয়ে কনভেনশন"।

এর মানে কী?

ডিফল্টভাবে কিছু নিয়ম (কনভেনশন) অনুসরণ করলে কম কনফিগারেশন করতে হয়। Django ডিফল্টভাবে অনেক কিছু সেটআপ করে দেয়।

উদাহরণ:

· Django অ্যাপের নাম অনুযায়ী ফোল্ডার তৈরি করে
· Models, Views, Templates-এর জন্য ডিফল্ট লোকেশন নির্ধারণ করে
· URL Pattern-এর জন্য ডিফল্ট নিয়ম আছে

৭.৪.২ Security First

"Security First" মানে "প্রথমে নিরাপত্তা"।

এর মানে কী?

Django ডিজাইন করা হয়েছে নিরাপত্তাকে প্রাধান্য দিয়ে। ডিফল্ট সেটিংস নিরাপদ থাকে।

Django-তে Security First-এর উদাহরণ:

ফিচার কীভাবে নিরাপত্তা দেয়
CSRF প্রতিটি ফর্মে CSRF টোকেন
XSS Template-এ অটো-এস্কেপিং
SQL Injection Parameterized Queries
Password হ্যাশড পাসওয়ার্ড
Debug Production-এ Debug Off

৭.৪.৩ Reusability

"Reusability" মানে "পুনরায় ব্যবহারযোগ্যতা"।

এর মানে কী?

Django অ্যাপগুলো পুনরায় ব্যবহারযোগ্য। একটি অ্যাপ অন্য প্রজেক্টেও ব্যবহার করা যায়।

Django-তে Reusability-এর উদাহরণ:

```python
# একটি অ্যাপ যা অন্য প্রজেক্টে ব্যবহার করা যায়
# blog/ - ব্লগ অ্যাপ
# polls/ - পোল অ্যাপ
# forum/ - ফোরাম অ্যাপ
```

---

৭.5 Django-এর কমিউনিটি নীতিমালা

৭.৫.১ Code of Conduct

Django কমিউনিটির একটি Code of Conduct (আচরণবিধি) আছে। এটি সব সদস্যকে সম্মানের সাথে আচরণ করতে উৎসাহিত করে।

আচরণবিধির মূল পয়েন্টগুলো:

পয়েন্ট বিবরণ
Respect সবাইকে সম্মান করা
Inclusion সবাইকে অন্তর্ভুক্ত করা
Harassment-free হয়রানি মুক্ত পরিবেশ
Professionalism পেশাদার আচরণ

৭.৫.২ Django Community Values

Django কমিউনিটির কিছু মূল মান রয়েছে:

১. Openness (উন্মুক্ততা)

· সবাই Django-তে অবদান রাখতে পারে
· সব ডিসিশন উন্মুক্তভাবে নেওয়া হয়

২. Inclusivity (অন্তর্ভুক্তি)

· সব ধরনের মানুষের জন্য Django কমিউনিটি উন্মুক্ত
· জাতি, ধর্ম, লিঙ্গ, ভাষা—কোনো ভেদাভেদ নেই

৩. Meritocracy (মেধাতন্ত্র)

· কাজের ভিত্তিতে সম্মান পাওয়া যায়
· অবদানের ভিত্তিতে সিদ্ধান্ত নেওয়া হয়

৪. Collaboration (সহযোগিতা)

· সবাই একসাথে কাজ করে
· সমস্যা সমাধানে সবাই সাহায্য করে

---

৭.6 Django-এর ডিজাইন ডিসিশনের পেছনের কারণ

৭.৬.১ কেন Django Python ব্যবহার করে?

কারণ ব্যাখ্যা
Readability Python কোড পড়তে সহজ
Productivity Python দিয়ে দ্রুত কাজ হয়
Community Python-এর বড় কমিউনিটি আছে
Ecosystem Python-এর অনেক লাইব্রেরি আছে

৭.৬.২ কেন Django MVT ব্যবহার করে MVC-র পরিবর্তে?

কারণ ব্যাখ্যা
Simplicity ডেভেলপারদের জন্য সহজতর
Reusability View ও Template আলাদা, পুনরায় ব্যবহারযোগ্য
Philosophy Django-র ডিজাইন ফিলোসফির সাথে মানানসই

৭.৬.৩ কেন Django "Batteries-included"?

কারণ ব্যাখ্যা
Developer Experience ডেভেলপারদের দ্রুত শুরু করতে সাহায্য করে
Consistency সব ফিচার একসাথে ভালো কাজ করে
Security ডিফল্ট সেটিংস নিরাপদ

---

৭.7 Django-এর ভবিষ্যৎ দৃষ্টিভঙ্গি

৭.৭.১ Django যেদিকে যাচ্ছে

Django-এর ভবিষ্যৎ দৃষ্টিভঙ্গি:

১. Async First

· Django ধীরে ধীরে Async-তে যাচ্ছে
· Async Views, Async ORM, Async Middleware

২. Type Hints

· Django কোডে Type Hints যোগ করা হচ্ছে
· Better IDE সাপোর্ট

৩. Performance

· পারফরম্যান্স উন্নত করা হচ্ছে
· Query Optimization

৪. Developer Experience

· Better Error Messages
· Improved Debugging

৭.৭.২ Django-এর লক্ষ্য

Django-এর মূল লক্ষ্য হলো:

"Make web development easier, faster, and more secure."

অর্থাৎ: "ওয়েব ডেভেলপমেন্টকে সহজ, দ্রুত, ও নিরাপদ করা।"

---

───────────

📝 সারাংশ (Summary)

· Django-এর স্লোগান: "The web framework for perfectionists with deadlines"
· DRY (Don't Repeat Yourself): একই কোড বারবার না লিখে পুনরায় ব্যবহার করা
· Explicit is better than implicit: কোডে কী হচ্ছে তা স্পষ্টভাবে বোঝা উচিত
· KISS (Keep It Simple, Stupid): সহজ সমাধান সবসময় ভালো
· Batteries-included: অনেক ফিচার আগে থেকেই আছে
· Loose Coupling: অংশগুলো আলাদা ও স্বাধীন
· Less Code: কম কোড লিখে বেশি কাজ
· Consistency: সব জায়গায় একই প্যাটার্ন
· Pythonic: Python-এর স্টাইল ও দর্শন অনুসরণ
· Testability: কোড টেস্ট করা সহজ
· Security First: নিরাপত্তাকে প্রাধান্য
· Reusability: অ্যাপগুলো পুনরায় ব্যবহারযোগ্য

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
DRY নীতি ভুলে যাওয়া একই কোড বারবার না লিখে পুনরায় ব্যবহার করুন
Implicit কোড লেখা Explicit কোড লিখুন, কী হচ্ছে তা স্পষ্ট করুন
জটিল সমাধান বেছে নেওয়া সহজ সমাধান খোঁজুন
Django-র ফিচার না ব্যবহার করা Batteries-included ফিচার ব্যবহার করুন
টাইট কাপলিং তৈরি করা Loose Coupling রাখুন

---

💡 পেশাদার টিপস (Professional Tips)

১. DRY অনুসরণ করুন: একই কোড বারবার লিখবেন না, পুনরায় ব্যবহারযোগ্য কোড লিখুন।

২. Explicit কোড লিখুন: কী হচ্ছে তা স্পষ্টভাবে বোঝা যায় এমন কোড লিখুন।

৩. সহজ রাখুন: জটিল সমাধান এড়িয়ে চলুন, সহজ সমাধান খোঁজুন।

৪. Django-র ফিচার ব্যবহার করুন: Batteries-included ফিচার ব্যবহার করুন, নিজে তৈরি করবেন না।

৫. টেস্ট লিখুন: Django-র টেস্টিং ফ্রেমওয়ার্ক ব্যবহার করে কোড টেস্ট করুন।

---

🏋️ ব্যায়াম (Exercises)

১. Django-এর স্লোগান কী? এর অর্থ কী?

২. DRY নীতি বলতে কী বোঝায়? একটি উদাহরণ দিন।

৩. "Explicit is better than implicit" বলতে কী বোঝায়?

৪. "Batteries-included" বলতে কী বোঝায়? Django-তে কী কী battery আছে?

৫. Django-এর ৫টি ডিজাইন নীতি লিখুন ও ব্যাখ্যা করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Django Philosophy Demonstrator

একটি Django অ্যাপ তৈরি করুন যা Django-এর ডিজাইন নীতিগুলো ডেমনস্ট্রেট করে।

কী করতে হবে:

১. একটি Django প্রকল্প তৈরি করুন
২. Django-র বিভিন্ন নীতি ব্যাখ্যা করে এমন কোড লিখুন
৩. প্রতিটি নীতির উদাহরণ দেখান
৪. প্রতিটি নীতির জন্য আলাদা ভিউ ও টেমপ্লেট তৈরি করুন
৫. URL সেটআপ করুন

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Django Philosophy:

Skillion একটি Learning Management System (LMS)। এখানে Django-র দর্শন কীভাবে প্রয়োগ করা হয়:

১. DRY (Don't Repeat Yourself):

```python
# Skillion/utils.py - পুনরায় ব্যবহারযোগ্য ফাংশন
def get_active_objects(model):
    return model.objects.filter(is_active=True)

# Skillion/views.py - পুনরায় ব্যবহার
def course_list(request):
    courses = get_active_objects(Course)
    return render(request, 'courses/list.html', {'courses': courses})
```

২. Explicit is better than implicit:

```python
# Skillion/views.py - স্পষ্ট কোড
def enroll_course(request, course_id):
    """শিক্ষার্থীকে একটি কোর্সে এনরোল করে"""
    course = get_object_or_404(Course, id=course_id)
    enrollment, created = Enrollment.objects.get_or_create(
        student=request.user.student,
        course=course
    )
    if created:
        messages.success(request, f'Successfully enrolled in {course.title}')
    else:
        messages.info(request, f'Already enrolled in {course.title}')
    return redirect('course_detail', course_id=course_id)
```

৩. Batteries-included:

```python
# Skillion - Django-র বিল্ট-ইন ফিচার ব্যবহার
from django.contrib.auth.models import User
from django.contrib.auth.decorators import login_required
from django.contrib import messages
from django.views.generic import ListView, DetailView, CreateView
```

৪. Security First:

```python
# Skillion/settings.py - নিরাপদ সেটিংস
SECURE_SSL_REDIRECT = True
CSRF_COOKIE_SECURE = True
SESSION_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000
```

৫. Reusability:

```python
# Skillion - অ্যাপগুলো আলাদা ও পুনরায় ব্যবহারযোগ্য
# courses/ - কোর্স সম্পর্কিত সবকিছু
# accounts/ - ইউজার সম্পর্কিত সবকিছু
# payments/ - পেমেন্ট সম্পর্কিত সবকিছু
# certificates/ - সার্টিফিকেট সম্পর্কিত সবকিছু
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Django-এর স্লোগান কী?

উত্তর: Django-এর স্লোগান হলো: "The web framework for perfectionists with deadlines." অর্থাৎ, "পারফেকশনিস্টদের জন্য ওয়েব ফ্রেমওয়ার্ক, যাদের ডেডলাইন আছে।"

---

প্রশ্ন ২: DRY নীতি কী?

উত্তর: DRY মানে Don't Repeat Yourself। অর্থাৎ, একই কোড বারবার না লিখে পুনরায় ব্যবহার করা। Django-তে Model Inheritance, Class-Based Views, Template Inheritance-এর মাধ্যমে DRY প্রয়োগ করা হয়।

---

প্রশ্ন ৩: "Explicit is better than implicit" বলতে কী বোঝায়?

উত্তর: এর অর্থ হলো কোডে কী হচ্ছে তা স্পষ্টভাবে বোঝা উচিত। কোনো জাদুর মতো কাজ করা উচিত নয়। Django-তে URL Patterns, Settings, Models—সবকিছু স্পষ্টভাবে উল্লেখ করা হয়।

---

প্রশ্ন ৪: "Batteries-included" বলতে কী বোঝায়?

উত্তর: এর অর্থ হলো Django-তে অনেক গুরুত্বপূর্ণ ফিচার আগে থেকেই আছে। অ্যাডমিন, অথেন্টিকেশন, ORM, ফর্ম, সেশন, ক্যাশিং—সবকিছু Django-তে বিল্ট-ইন।

---

প্রশ্ন ৫: Django-এর ৫টি ডিজাইন নীতি কী?

উত্তর:

1. DRY (Don't Repeat Yourself)
2. Explicit is better than implicit
3. KISS (Keep It Simple, Stupid)
4. Batteries-included
5. Loose Coupling

---

প্রশ্ন ৬: Django কেন Python ব্যবহার করে?

উত্তর: Django Python ব্যবহার করে কারণ Python কোড পড়তে সহজ (Readable), দ্রুত কাজ করা যায় (Productivity), Python-এর বড় কমিউনিটি আছে, এবং Python-এর অনেক লাইব্রেরি আছে (Ecosystem)।

---

প্রশ্ন ৭: Django-এর কমিউনিটি মান কী?

উত্তর: Django কমিউনিটির মান: Openness (উন্মুক্ততা), Inclusivity (অন্তর্ভুক্তি), Meritocracy (মেধাতন্ত্র), এবং Collaboration (সহযোগিতা)।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 7 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই