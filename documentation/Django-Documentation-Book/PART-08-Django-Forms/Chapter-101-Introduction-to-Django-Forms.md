━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০১: Introduction to Django Forms
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Custom Signals সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django-র অত্যন্ত গুরুত্বপূর্ণ এবং শক্তিশালী ফিচার—Forms—সম্পর্কে জানবো। Forms হলো Django-র একটি core ফিচার যা HTML ফর্ম তৈরি, ডেটা ভ্যালিডেশন, ডেটা প্রসেসিং, এবং ফর্ম রেন্ডারিং সহজ করে। এই অধ্যায়টি হলো Django Forms-এর ভূমিকা, যেখানে আমরা Forms-এর মৌলিক ধারণা, প্রয়োজনীয়তা, এবং কিভাবে এটি কাজ করে—তা অত্যন্ত বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Django Forms কী এবং কেন এটি অপরিহার্য
• 📋 HTML Forms বনাম Django Forms-এর তুলনা
• 🏗️ Django Forms-এর আর্কিটেকচার ও কাজের প্রক্রিয়া
• 🔄 Form-এর Lifecycle (রিকোয়েস্ট থেকে রেসপন্স)
• 📊 Form-এর উপাদানসমূহ (Fields, Widgets, Validators)
• 🛡️ Form-এর নিরাপত্তা (CSRF, XSS, SQL Injection)
• 🔍 Form-এর প্রকারভেদ (Form, ModelForm, FormSet)
• ⚙️ Form-এর Configuration (settings.py-তে)
• 💼 Skillion প্রজেক্টে Forms-এর ব্যবহারিক প্রয়োগ

───────────

১০১.১ Django Forms-এর পরিচয়

১০১.১.১ 🔍 Django Forms কী?

Django Forms হলো Django-র একটি শক্তিশালী ফিচার যা HTML ফর্ম তৈরি, ডেটা ভ্যালিডেশন, ডেটা প্রসেসিং, এবং ফর্ম রেন্ডারিং সহজ করে। এটি একটি Python ক্লাস যা ফর্মের ফিল্ড, ভ্যালিডেশন লজিক, এবং রেন্ডারিং লজিক ধারণ করে। Django Forms ব্যবহার করলে আপনি:

১. HTML ফর্ম অটোমেটিক্যালি জেনারেট করতে পারেন
২. ডেটা ভ্যালিডেশন অটোমেটিক্যালি করতে পারেন
৩. ভ্যালিডেশন এরর মেসেজ দেখাতে পারেন
৪. ডেটা ক্লিন ও প্রসেস করতে পারেন
৫. Model-এর সাথে সরাসরি সংযোগ স্থাপন করতে পারেন (ModelForm)

সহজ ভাষায়: Django Forms হলো HTML ফর্মের "স্মার্ট ভার্সন" —এটি শুধু ফর্ম দেখায় না, ডেটা ভ্যালিডেট করে, এরর দেখায়, এবং ডেটা প্রসেস করে।

---

১০১.১.২ 🎯 Django Forms কেন ব্যবহার করবেন?

Django Forms-এর ব্যবহার অপরিসীম, কারণ:

১. 🔄 অটোমেশন – HTML ফর্ম অটোমেটিক্যালি জেনারেট করে
२. 🛡️ নিরাপত্তা – CSRF, XSS, SQL Injection-এর মতো আক্রমণ থেকে রক্ষা করে
३. ✅ ভ্যালিডেশন – অটোমেটিক্যালি ডেটা ভ্যালিডেট করে
४. 📊 এরর হ্যান্ডলিং – সুন্দর এরর মেসেজ দেখায়
५. 🔄 ডেটা প্রসেসিং – ডেটা ক্লিন ও প্রসেস করে
६. 🔗 Model Integration – Model-এর সাথে সরাসরি কাজ করে (ModelForm)
७. 📝 কোড পুনঃব্যবহার – একবার লিখে অনেক জায়গায় ব্যবহার করা যায়

---

১০১.১.৩ 📊 HTML Forms বনাম Django Forms

বৈশিষ্ট্য HTML Forms Django Forms
ফর্ম তৈরি ম্যানুয়ালি HTML লিখতে হয় Python ক্লাস দিয়ে অটোমেটিক
ভ্যালিডেশন ম্যানুয়ালি JavaScript বা সার্ভার সাইড লিখতে হয় বিল্ট-ইন ভ্যালিডেশন
এরর হ্যান্ডলিং ম্যানুয়ালি করতে হয় অটোমেটিক এরর মেসেজ
CSRF Protection ম্যানুয়ালি যোগ করতে হয় বিল্ট-ইন
ডেটা প্রসেসিং ম্যানুয়ালি করতে হয় অটোমেটিক ক্লিনিং
Model Integration আলাদা কোড লিখতে হয় ModelForm দিয়ে সহজ
রেন্ডারিং ম্যানুয়ালি HTML লিখতে হয় টেমপ্লেটে সহজে রেন্ডার
কোড পুনঃব্যবহার কঠিন সহজ

---

১০১.২ Django Forms-এর আর্কিটেকচার

১০১.২.১ 🏗️ Forms-এর Componentসমূহ

Django Forms-এর প্রধান উপাদানগুলো হলো:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Django Form                                 │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                      Form Class                               │  │
│  │  • Fields (CharField, EmailField, IntegerField, etc.)        │  │
│  │  • Widgets (TextInput, EmailInput, Select, etc.)             │  │
│  │  • Validators (built-in and custom)                          │  │
│  │  • Clean methods (clean_<field>, clean())                   │  │
│  │  • Meta class (for ModelForm)                                │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                      │
│                              ▼                                      │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Form Instance                              │  │
│  │  • Bound Form (with data)                                    │  │
│  │  • Unbound Form (without data)                               │  │
│  │  • is_valid() method                                         │  │
│  │  • cleaned_data attribute                                    │  │
│  │  • errors attribute                                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                              │                                      │
│                              ▼                                      │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                   Form Rendering                             │  │
│  │  • as_p(), as_ul(), as_table()                               │  │
│  │  • Custom template rendering                                 │  │
│  │  • Widget rendering                                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

১০১.২.२ 🔄 Form-এর Lifecycle

Django Forms-এর সম্পূর্ণ Lifecycle নিচে দেওয়া হলো:

```
1. 📝 **Form Declaration** – Python ক্লাস হিসেবে Form ডিফাইন করা
   ↓
2. 🔄 **Form Instantiation** – ফর্মের ইনস্ট্যান্স তৈরি করা
   ├── Unbound Form (কোনো ডেটা ছাড়া) – GET রিকোয়েস্টের জন্য
   └── Bound Form (ডেটাসহ) – POST রিকোয়েস্টের জন্য
   ↓
3. ✅ **Validation** – `is_valid()` মেথড কল করা
   ├── Field-level validation
   ├── Form-level validation
   └── Custom validation
   ↓
4. 🧹 **Data Cleaning** – `cleaned_data` অ্যাট্রিবিউটে ক্লিন ডেটা পাওয়া
   ↓
5. 📊 **Data Processing** – ক্লিন ডেটা প্রসেস করা (সেভ, ইমেইল, ইত্যাদি)
   ↓
6. 🔄 **Response** – সফল হলে রিডাইরেক্ট, ব্যর্থ হলে এররসহ ফর্ম দেখানো
```

---

১০১.৩ Django Forms-এর উপাদানসমূহ

১০১.৩.१ 📋 Fields

Fields হলো Form-এর সবচেয়ে গুরুত্বপূর্ণ উপাদান। প্রতিটি Field একটি নির্দিষ্ট ধরণের ডেটা প্রতিনিধিত্ব করে।

```python
from django import forms

class ContactForm(forms.Form):
    # 📝 Text Fields
    name = forms.CharField(max_length=100, required=True)
    email = forms.EmailField(required=True)
    subject = forms.CharField(max_length=200, required=False)
    message = forms.CharField(widget=forms.Textarea, required=True)
    
    # 🔢 Number Fields
    age = forms.IntegerField(min_value=1, max_value=120, required=False)
    price = forms.DecimalField(max_digits=10, decimal_places=2, required=False)
    
    # ✅ Boolean Fields
    agree = forms.BooleanField(required=True)
    newsletter = forms.BooleanField(required=False, initial=True)
    
    # 📅 Date/Time Fields
    birth_date = forms.DateField(widget=forms.DateInput(attrs={'type': 'date'}), required=False)
    appointment = forms.DateTimeField(required=False)
    
    # 📂 File Fields
    attachment = forms.FileField(required=False)
    image = forms.ImageField(required=False)
    
    # 🏷️ Choice Fields
    GENDER_CHOICES = [
        ('', 'Select Gender'),
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]
    gender = forms.ChoiceField(choices=GENDER_CHOICES, required=True)
    
    # 🏷️ Multiple Choice Fields
    interests = forms.MultipleChoiceField(
        choices=[
            ('coding', 'Coding'),
            ('reading', 'Reading'),
            ('gaming', 'Gaming'),
            ('sports', 'Sports'),
        ],
        widget=forms.CheckboxSelectMultiple,
        required=False
    )
    
    # 🔗 URL Field
    website = forms.URLField(required=False)
    
    # 🔑 Password Field
    password = forms.CharField(widget=forms.PasswordInput, required=True)
    confirm_password = forms.CharField(widget=forms.PasswordInput, required=True)
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1: from django import forms
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Django-র forms মডিউল ইম্পোর্ট করার জন্য, যা Form ক্লাস ও বিভিন্ন Field টাইপ ধারণ করে।

⚙️ এই লাইন কী করে:

· django প্যাকেজ থেকে forms মডিউল ইম্পোর্ট করে
· forms.Form, forms.CharField, forms.EmailField ইত্যাদি ব্যবহারের সুযোগ দেয়

⚠️ এই লাইন না থাকলে: forms নামটি সংজ্ঞায়িত থাকত না; Form তৈরি করা সম্ভব হতো না।

───────────
📝 Line 1-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: from – 🔤 মডিউল থেকে ইম্পোর্ট করার কীওয়ার্ড
Word 2: django – 📦 Django ফ্রেমওয়ার্ক
Word 3: import – 🔤 ইম্পোর্ট কীওয়ার্ড
Word 4: forms – 📋 forms মডিউল

───────────────────────────────────────────────────────────────────────

📌 Line 3: class ContactForm(forms.Form):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ContactForm নামের একটি Form ক্লাস ডিফাইন করা, যা forms.Form থেকে ইনহেরিট করে।

⚙️ এই লাইন কী করে:

· ContactForm ক্লাস তৈরি করে
· এটি forms.Form-এর সাবক্লাস
· ফর্মের সব ফিল্ড এখানে ডিফাইন করা হয়

⚠️ এই লাইন না থাকলে: Form তৈরি করা সম্ভব হতো না।

───────────
📝 Line 3-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: ContactForm – 📛 ফর্মের নাম
Word 3: (forms.Form) – 🧬 ইনহেরিটেন্স

───────────────────────────────────────────────────────────────────────

📌 Line 5: name = forms.CharField(max_length=100, required=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: name ফিল্ড ডিফাইন করা, যা একটি টেক্সট ফিল্ড।

⚙️ এই লাইন কী করে:

· CharField টাইপের একটি ফিল্ড তৈরি করে
· max_length=100 – সর্বোচ্চ ১০০ অক্ষর
· required=True – এটি আবশ্যক (খালি রাখা যাবে না)

⚠️ এই লাইন না থাকলে: নাম ফিল্ড থাকত না; ইউজার নাম দিতে পারত না।

───────────
📝 Line 5-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: name – 📛 ফিল্ডের নাম
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: forms.CharField – 📝 ক্যারেক্টার ফিল্ড
Word 4: (max_length=100 – ⚙️ সর্বোচ্চ দৈর্ঘ্য ১০০
Word 5: , required=True) – ⚙️ আবশ্যক

───────────────────────────────────────────────────────────────────────

📌 Line 6: email = forms.EmailField(required=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: email ফিল্ড ডিফাইন করা, যা একটি ইমেইল ফিল্ড।

⚙️ এই লাইন কী করে:

· EmailField টাইপের একটি ফিল্ড তৈরি করে
· ইমেইল ফরম্যাট ভ্যালিডেট করে
· required=True – আবশ্যক

───────────
📝 Line 6-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: email – 📛 ফিল্ডের নাম
Word 2: forms.EmailField – 📧 ইমেইল ফিল্ড
Word 3: (required=True) – ⚙️ আবশ্যক

───────────────────────────────────────────────────────────────────────

📌 Line 7: subject = forms.CharField(max_length=200, required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: subject ফিল্ড ডিফাইন করা, যা ঐচ্ছিক (required=False)।

───────────

📌 Line 8: message = forms.CharField(widget=forms.Textarea, required=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: message ফিল্ড ডিফাইন করা, যা একটি Textarea উইজেট ব্যবহার করে।

⚙️ এই লাইন কী করে:

· CharField টাইপের ফিল্ড
· widget=forms.Textarea – HTML Textarea হিসেবে রেন্ডার হবে
· required=True – আবশ্যক

───────────
📝 Line 8-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: message – 📛 ফিল্ডের নাম
Word 2: forms.CharField – 📝 ক্যারেক্টার ফিল্ড
Word 3: (widget=forms.Textarea – 🖍️ Textarea উইজেট
Word 4: , required=True) – ⚙️ আবশ্যক

───────────────────────────────────────────────────────────────────────

📌 Line 11: age = forms.IntegerField(min_value=1, max_value=120, required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: age ফিল্ড ডিফাইন করা, যা একটি Integer ফিল্ড।

⚙️ এই লাইন কী করে:

· IntegerField টাইপের ফিল্ড
· min_value=1 – সর্বনিম্ন ১
· max_value=120 – সর্বোচ্চ ১২০
· required=False – ঐচ্ছিক

───────────

📌 Line 12: price = forms.DecimalField(max_digits=10, decimal_places=2, required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: price ফিল্ড ডিফাইন করা, যা একটি Decimal ফিল্ড।

⚙️ এই লাইন কী করে:

· DecimalField টাইপের ফিল্ড
· max_digits=10 – মোট ১০টি ডিজিট
· decimal_places=2 – দশমিকের পর ২টি ডিজিট

───────────

📌 Line 15: agree = forms.BooleanField(required=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: agree ফিল্ড ডিফাইন করা, যা একটি Checkbox।

⚙️ এই লাইন কী করে:

· BooleanField টাইপের ফিল্ড
· required=True – টিক দিতে হবে
· HTML-এ Checkbox হিসেবে রেন্ডার হয়

───────────

📌 Line 16: newsletter = forms.BooleanField(required=False, initial=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: newsletter ফিল্ড ডিফাইন করা, যা ডিফল্ট True।

⚙️ এই লাইন কী করে:

· initial=True – ডিফল্টভাবে টিক দেওয়া থাকবে

───────────

📌 Line 19: birth_date = forms.DateField(widget=forms.DateInput(attrs={'type': 'date'}), required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: birth_date ফিল্ড ডিফাইন করা, যা Date Input উইজেট ব্যবহার করে।

⚙️ এই লাইন কী করে:

· DateField টাইপের ফিল্ড
· widget=forms.DateInput(attrs={'type': 'date'}) – HTML5 date input
· required=False – ঐচ্ছিক

───────────

📌 Line 20: appointment = forms.DateTimeField(required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: appointment ফিল্ড ডিফাইন করা, যা DateTime ফিল্ড।

───────────

📌 Line 23: attachment = forms.FileField(required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: attachment ফিল্ড ডিফাইন করা, যা ফাইল আপলোডের জন্য।

───────────

📌 Line 24: image = forms.ImageField(required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: image ফিল্ড ডিফাইন করা, যা ইমেজ আপলোডের জন্য।

───────────

📌 Line 27-30: GENDER_CHOICES = [('', 'Select Gender'), ('M', 'Male'), ('F', 'Female'), ('O', 'Other')]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Gender-এর জন্য Choice তালিকা তৈরি করা।

───────────

📌 Line 31: gender = forms.ChoiceField(choices=GENDER_CHOICES, required=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: gender ফিল্ড ডিফাইন করা, যা একটি Select ড্রপডাউন।

───────────

📌 Line 34-40: interests = forms.MultipleChoiceField(choices=[...], widget=forms.CheckboxSelectMultiple, required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: interests ফিল্ড ডিফাইন করা, যা Multiple Choice Checkbox।

⚙️ এই লাইন কী করে:

· MultipleChoiceField – একাধিক মান নির্বাচন
· widget=forms.CheckboxSelectMultiple – Checkbox হিসেবে রেন্ডার
· required=False – ঐচ্ছিক

───────────

📌 Line 43: website = forms.URLField(required=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: website ফিল্ড ডিফাইন করা, যা URL ভ্যালিডেট করে।

───────────

📌 Line 46: password = forms.CharField(widget=forms.PasswordInput, required=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: password ফিল্ড ডিফাইন করা, যা Password Input উইজেট ব্যবহার করে।

───────────

📌 Line 47: confirm_password = forms.CharField(widget=forms.PasswordInput, required=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: confirm_password ফিল্ড ডিফাইন করা, যা পাসওয়ার্ড কনফার্মেশনের জন্য।

───────────

১০১.৪ Form-এ ভ্যালিডেশন

১০১.৪.१ ✅ Field-level Validation

```python
from django import forms
from django.core.exceptions import ValidationError

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100, required=True)
    email = forms.EmailField(required=True)
    age = forms.IntegerField(min_value=1, max_value=120, required=False)
    
    # 🔍 Field-level validation for 'name'
    def clean_name(self):
        """✅ Validate that name contains only letters and spaces."""
        name = self.cleaned_data.get('name')
        if not name.replace(' ', '').isalpha():
            raise ValidationError('Name should contain only letters and spaces.')
        return name
    
    # 🔍 Field-level validation for 'email'
    def clean_email(self):
        """✅ Validate that email is from allowed domains."""
        email = self.cleaned_data.get('email')
        allowed_domains = ['gmail.com', 'yahoo.com', 'outlook.com']
        domain = email.split('@')[-1]
        if domain not in allowed_domains:
            raise ValidationError(f'Email domain must be one of: {", ".join(allowed_domains)}')
        return email
    
    # 🔍 Field-level validation for 'age'
    def clean_age(self):
        """✅ Validate that age is reasonable."""
        age = self.cleaned_data.get('age')
        if age and age < 18:
            raise ValidationError('You must be at least 18 years old.')
        return age
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-3: Imports
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: প্রয়োজনীয় মডিউল ইম্পোর্ট করা।

───────────

📌 Line 10-15: def clean_name(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: name ফিল্ডের জন্য কাস্টম ভ্যালিডেশন।

⚙️ এই লাইন কী করে:

· cleaned_data থেকে name পায়
· চেক করে শুধু letters এবং spaces আছে কিনা
· না থাকলে ValidationError রেইজ করে
· ক্লিন ডেটা রিটার্ন করে

⚠️ এই লাইন না থাকলে: নামের ভুল ফরম্যাট ধরা পড়ত না।

───────────
📝 Line 10-15-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: clean_name – 📛 ফিল্ডের নাম (clean_<field>)
Word 3: (self) – 🧬 ইনস্ট্যান্স রেফারেন্স
Word 4: name = self.cleaned_data.get('name') – 📋 ক্লিন ডেটা থেকে নাম
Word 5: if not name.replace(' ', '').isalpha() – 🔍 চেক: শুধু letters ও spaces
Word 6: raise ValidationError(...) – ❌ এরর রেইজ
Word 7: return name – ✅ ক্লিন ডেটা রিটার্ন

───────────────────────────────────────────────────────────────────────

📌 Line 18-25: def clean_email(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: email ফিল্ডের জন্য কাস্টম ভ্যালিডেশন (allowed domains)।

───────────

📌 Line 28-33: def clean_age(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: age ফিল্ডের জন্য কাস্টম ভ্যালিডেশন (minimum age)।

───────────

১০১.৪.२ 🔄 Form-level Validation

```python
class ContactForm(forms.Form):
    password = forms.CharField(widget=forms.PasswordInput, required=True)
    confirm_password = forms.CharField(widget=forms.PasswordInput, required=True)
    
    # 🔄 Form-level validation (multiple fields)
    def clean(self):
        """✅ Validate that password and confirm_password match."""
        cleaned_data = super().clean()
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')
        
        if password and confirm_password and password != confirm_password:
            raise ValidationError('Passwords do not match.')
        
        return cleaned_data
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 5: def clean(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Form-level ভ্যালিডেশন (একাধিক ফিল্ডের মধ্যে সম্পর্ক)।

⚙️ এই লাইন কী করে:

· super().clean() – প্যারেন্টের clean() কল করে
· সব ফিল্ডের ডেটা পায়
· পাসওয়ার্ড দুটি মিলে কিনা চেক করে
· না মিললে ValidationError রেইজ করে

⚠️ এই লাইন না থাকলে: পাসওয়ার্ড মিল না থাকলেও ধরা পড়ত না।

───────────
📝 Line 5-13-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: clean – 📛 ফর্ম-লেভেল ক্লিন
Word 3: (self) – 🧬 ইনস্ট্যান্স রেফারেন্স
Word 4: cleaned_data = super().clean() – 📋 প্যারেন্টের clean() কল
Word 5: password = cleaned_data.get('password') – 🔑 পাসওয়ার্ড
Word 6: confirm_password = cleaned_data.get('confirm_password') – 🔑 কনফার্ম পাসওয়ার্ড
Word 7: if password and confirm_password and password != confirm_password – 🔍 চেক: মিলে কিনা
Word 8: raise ValidationError('Passwords do not match.') – ❌ এরর রেইজ
Word 9: return cleaned_data – ✅ ক্লিন ডেটা রিটার্ন

───────────────────────────────────────────────────────────────────────

১০১.৫ Form-এ Widgets

১০১.৫.१ 🖍️ Widgets কী?

Widgets হলো HTML ইনপুট এলিমেন্টের Python প্রতিনিধি। এগুলো ফর্ম ফিল্ডকে HTML-এ কীভাবে রেন্ডার করতে হবে—তা নির্ধারণ করে।

```python
from django import forms

class ProfileForm(forms.Form):
    # 📝 Text Input (ডিফল্ট)
    name = forms.CharField(max_length=100)
    
    # 📧 Email Input
    email = forms.EmailField(widget=forms.EmailInput(attrs={'placeholder': 'Enter your email'}))
    
    # 🔑 Password Input
    password = forms.CharField(widget=forms.PasswordInput(attrs={'class': 'form-control'}))
    
    # 📝 Textarea
    bio = forms.CharField(widget=forms.Textarea(attrs={'rows': 5, 'cols': 40}))
    
    # 📅 Date Input
    birth_date = forms.DateField(widget=forms.DateInput(attrs={'type': 'date'}))
    
    # 🏷️ Select Dropdown
    GENDER_CHOICES = [('M', 'Male'), ('F', 'Female')]
    gender = forms.ChoiceField(choices=GENDER_CHOICES, widget=forms.Select(attrs={'class': 'form-select'}))
    
    # ☑️ Checkbox Select Multiple
    interests = forms.MultipleChoiceField(
        choices=[('coding', 'Coding'), ('reading', 'Reading')],
        widget=forms.CheckboxSelectMultiple
    )
    
    # ⭕ Radio Select
    payment_method = forms.ChoiceField(
        choices=[('card', 'Credit Card'), ('paypal', 'PayPal')],
        widget=forms.RadioSelect
    )
    
    # 📂 File Input
    avatar = forms.ImageField(widget=forms.FileInput(attrs={'accept': 'image/*'}))
    
    # 🔢 Number Input
    age = forms.IntegerField(widget=forms.NumberInput(attrs={'min': 1, 'max': 120}))
    
    # 📋 Hidden Input
    user_id = forms.IntegerField(widget=forms.HiddenInput)
```

───────────

📖 Widget-এর প্রকারভেদ:

Widget নাম HTML এলিমেন্ট ব্যবহার
TextInput <input type="text"> টেক্সট ইনপুট
EmailInput <input type="email"> ইমেইল ইনপুট
PasswordInput <input type="password"> পাসওয়ার্ড ইনপুট
Textarea <textarea> মাল্টিলাইন টেক্সট
DateInput <input type="date"> তারিখ ইনপুট
Select <select> ড্রপডাউন
CheckboxSelectMultiple <input type="checkbox"> মাল্টিপল চেকবক্স
RadioSelect <input type="radio"> রেডিও বাটন
FileInput <input type="file"> ফাইল আপলোড
NumberInput <input type="number"> নাম্বার ইনপুট
HiddenInput <input type="hidden"> লুকানো ইনপুট
ClearableFileInput <input type="file"> ক্লিয়ারেবল ফাইল

───────────────────────────────────────────────────────────────────────

১০১.৬ Form-এ Error Handling

১০১.৬.१ 📊 Error Display

```python
# views.py
from django.shortcuts import render
from .forms import ContactForm

def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # ✅ ডেটা প্রসেস
            name = form.cleaned_data['name']
            email = form.cleaned_data['email']
            message = form.cleaned_data['message']
            # ইমেইল পাঠানো বা ডেটা সেভ
            return render(request, 'success.html', {'name': name})
    else:
        form = ContactForm()  # Unbound Form
    
    return render(request, 'contact.html', {'form': form})
```

```html
<!-- templates/contact.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us</title>
    <style>
        .error { color: red; }
        .errorlist { color: red; list-style: none; }
        .field { margin-bottom: 10px; }
    </style>
</head>
<body>
    <h1>Contact Us</h1>
    
    <!-- ✅ ফর্ম এরর দেখানো -->
    {% if form.errors %}
        <div class="error">
            <h3>Please correct the following errors:</h3>
            {{ form.errors }}
        </div>
    {% endif %}
    
    <form method="post">
        {% csrf_token %}
        
        <!-- ✅ ফিল্ড-বাই-ফিল্ড রেন্ডারিং -->
        <div class="field">
            {{ form.name.label_tag }}
            {{ form.name }}
            {% if form.name.errors %}
                <div class="errorlist">{{ form.name.errors }}</div>
            {% endif %}
        </div>
        
        <div class="field">
            {{ form.email.label_tag }}
            {{ form.email }}
            {% if form.email.errors %}
                <div class="errorlist">{{ form.email.errors }}</div>
            {% endif %}
        </div>
        
        <div class="field">
            {{ form.message.label_tag }}
            {{ form.message }}
            {% if form.message.errors %}
                <div class="errorlist">{{ form.message.errors }}</div>
            {% endif %}
        </div>
        
        <button type="submit">Send</button>
    </form>
</body>
</html>
```

───────────

📖 Error Display-এর পদ্ধতি:

পদ্ধতি বর্ণনা উদাহরণ
{{ form.errors }} সব এরর একসাথে <div class="error">{{ form.errors }}</div>
{{ form.field.errors }} নির্দিষ্ট ফিল্ডের এরর <div class="error">{{ form.name.errors }}</div>
{{ form.non_field_errors }} ফর্ম-লেভেল এরর <div class="error">{{ form.non_field_errors }}</div>
form.as_p() <p> ট্যাগে রেন্ডার {{ form.as_p }}
form.as_ul() <ul> ট্যাগে রেন্ডার {{ form.as_ul }}
form.as_table() <table> ট্যাগে রেন্ডার {{ form.as_table }}

───────────────────────────────────────────────────────────────────────

১০১.৭ Form-এর নিরাপত্তা (Security)

১০১.৭.१ 🛡️ CSRF Protection

Django Forms-এ CSRF (Cross-Site Request Forgery) Protection বিল্ট-ইন থাকে।

```html
<form method="post">
    {% csrf_token %}  <!-- ✅ CSRF Token -->
    {{ form.as_p }}
    <button type="submit">Submit</button>
</form>
```

CSRF Token কীভাবে কাজ করে:

1. সার্ভার একটি ইউনিক টোকেন জেনারেট করে
2. টোকেনটি ফর্মের সাথে পাঠানো হয়
3. ফর্ম সাবমিটের সময় টোকেনটি ভ্যালিডেট করা হয়
4. টোকেন মিললে ডেটা প্রসেস হয়, নইলে 403 Forbidden

---

১০১.৭.२ 🛡️ XSS Prevention

Django Forms অটোমেটিক্যালি HTML এস্কেপ করে, যা XSS (Cross-Site Scripting) আক্রমণ প্রতিরোধ করে।

```python
# views.py
def comment_view(request):
    if request.method == 'POST':
        form = CommentForm(request.POST)
        if form.is_valid():
            # ✅ Django অটোমেটিক্যালি HTML এস্কেপ করে
            comment = form.cleaned_data['comment']
            # comment = "<script>alert('XSS')</script>" → এস্কেপ হয়
            return render(request, 'success.html', {'comment': comment})
```

---

১০১.७.३ 🛡️ SQL Injection Prevention

Django ORM ব্যবহার করলে SQL Injection অটোমেটিক্যালি প্রতিরোধ হয়।

```python
# ✅ নিরাপদ (Django ORM ব্যবহার)
def search_view(request):
    query = request.GET.get('q')
    results = Post.objects.filter(title__icontains=query)  # ✅ Parameterized Query
    return render(request, 'results.html', {'results': results})

# ❌ অনিরাপদ (Raw SQL ব্যবহার করলে)
# cursor.execute(f"SELECT * FROM posts WHERE title LIKE '%{query}%'")  # ❌ SQL Injection ঝুঁকি
```

---

১০১.৮ Form-এর Configuration (settings.py)

```python
# settings.py

# 📋 Form-related settings
FORM_RENDERER = 'django.forms.renderers.DjangoTemplates'

# 🛡️ CSRF settings
CSRF_COOKIE_SECURE = True  # HTTPS-এ CSRF cookie
CSRF_COOKIE_HTTPONLY = True  # JavaScript থেকে CSRF cookie অ্যাক্সেস করা যাবে না
CSRF_TRUSTED_ORIGINS = ['https://example.com']  # Trusted origins

# 📧 Email settings (form submission-এর জন্য)
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-password'

# 📂 File upload settings
FILE_UPLOAD_MAX_MEMORY_SIZE = 2621440  # 2.5 MB
FILE_UPLOAD_PERMISSIONS = 0o644
FILE_UPLOAD_DIRECTORY_PERMISSIONS = 0o755
```

───────────────────────────────────────────────────────────────────────

১০১.৯ Skillion প্রজেক্টে Forms-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Forms-এর ব্যবহার:

```python
# courses/forms.py
from django import forms
from django.core.exceptions import ValidationError
from .models import Course, Enrollment, Review

class CourseForm(forms.ModelForm):
    """📚 Form for creating/updating courses."""
    
    class Meta:
        model = Course
        fields = ['title', 'description', 'price', 'category', 'is_published']
        widgets = {
            'title': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Course title'}),
            'description': forms.Textarea(attrs={'class': 'form-control', 'rows': 5}),
            'price': forms.NumberInput(attrs={'class': 'form-control', 'step': '0.01'}),
            'category': forms.Select(attrs={'class': 'form-select'}),
            'is_published': forms.CheckboxInput(attrs={'class': 'form-check-input'}),
        }
        labels = {
            'title': 'Course Title',
            'description': 'Course Description',
            'price': 'Price ($)',
            'category': 'Category',
            'is_published': 'Publish Course',
        }
        help_texts = {
            'title': 'Enter a descriptive title (max 200 characters)',
            'description': 'Provide a detailed description of the course',
            'price': 'Set the course price (0 for free)',
            'category': 'Select the appropriate category',
        }
    
    def clean_title(self):
        """✅ Validate that title is unique."""
        title = self.cleaned_data.get('title')
        if Course.objects.filter(title__iexact=title).exists():
            if self.instance and self.instance.title == title:
                return title
            raise ValidationError('A course with this title already exists.')
        return title
    
    def clean_price(self):
        """✅ Validate that price is not negative."""
        price = self.cleaned_data.get('price')
        if price is not None and price < 0:
            raise ValidationError('Price cannot be negative.')
        return price

class EnrollmentForm(forms.Form):
    """📋 Form for enrolling in a course."""
    agree_terms = forms.BooleanField(
        required=True,
        label='I agree to the terms and conditions',
        widget=forms.CheckboxInput(attrs={'class': 'form-check-input'})
    )
    promo_code = forms.CharField(
        required=False,
        max_length=20,
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Enter promo code'})
    )
    
    def clean_promo_code(self):
        """✅ Validate promo code."""
        promo_code = self.cleaned_data.get('promo_code')
        if promo_code:
            # ভ্যালিড promo code চেক
            if promo_code not in ['DISCOUNT10', 'FREE30']:
                raise ValidationError('Invalid promo code.')
        return promo_code

class ReviewForm(forms.ModelForm):
    """⭐ Form for submitting course reviews."""
    
    class Meta:
        model = Review
        fields = ['rating', 'comment']
        widgets = {
            'rating': forms.NumberInput(attrs={
                'class': 'form-control',
                'min': 1,
                'max': 5,
                'step': 1,
                'placeholder': 'Rating (1-5)'
            }),
            'comment': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 4,
                'placeholder': 'Write your review here...'
            }),
        }
        labels = {
            'rating': 'Rating (1-5)',
            'comment': 'Comment',
        }
        help_texts = {
            'rating': 'Rate the course from 1 (poor) to 5 (excellent)',
            'comment': 'Share your experience with this course',
        }
    
    def clean_rating(self):
        """✅ Validate rating range."""
        rating = self.cleaned_data.get('rating')
        if rating is not None and (rating < 1 or rating > 5):
            raise ValidationError('Rating must be between 1 and 5.')
        return rating
    
    def clean_comment(self):
        """✅ Validate comment length."""
        comment = self.cleaned_data.get('comment')
        if comment and len(comment) < 10:
            raise ValidationError('Comment must be at least 10 characters long.')
        if comment and len(comment) > 1000:
            raise ValidationError('Comment cannot exceed 1000 characters.')
        return comment

# accounts/forms.py
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User

class RegistrationForm(UserCreationForm):
    """👤 Form for user registration."""
    
    email = forms.EmailField(
        required=True,
        widget=forms.EmailInput(attrs={'class': 'form-control', 'placeholder': 'Enter your email'})
    )
    first_name = forms.CharField(
        required=True,
        max_length=30,
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'First name'})
    )
    last_name = forms.CharField(
        required=True,
        max_length=30,
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Last name'})
    )
    username = forms.CharField(
        required=True,
        max_length=150,
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Username'})
    )
    password1 = forms.CharField(
        required=True,
        widget=forms.PasswordInput(attrs={'class': 'form-control', 'placeholder': 'Password'})
    )
    password2 = forms.CharField(
        required=True,
        widget=forms.PasswordInput(attrs={'class': 'form-control', 'placeholder': 'Confirm password'})
    )
    
    class Meta:
        model = User
        fields = ['username', 'email', 'first_name', 'last_name', 'password1', 'password2']
    
    def clean_email(self):
        """✅ Validate that email is unique."""
        email = self.cleaned_data.get('email')
        if User.objects.filter(email=email).exists():
            raise forms.ValidationError('A user with this email already exists.')
        return email
    
    def save(self, commit=True):
        """✅ Save user with email."""
        user = super().save(commit=False)
        user.email = self.cleaned_data['email']
        user.first_name = self.cleaned_data['first_name']
        user.last_name = self.cleaned_data['last_name']
        if commit:
            user.save()
        return user

# views.py (Skillion-এ Form ব্যবহার)
from django.shortcuts import render, redirect
from django.contrib.auth import login
from .forms import CourseForm, EnrollmentForm, ReviewForm, RegistrationForm

def create_course_view(request):
    """📚 Create a new course."""
    if request.method == 'POST':
        form = CourseForm(request.POST, request.FILES)
        if form.is_valid():
            course = form.save(commit=False)
            course.created_by = request.user
            course.save()
            return redirect('course_detail', course_id=course.id)
    else:
        form = CourseForm()
    return render(request, 'courses/create.html', {'form': form})

def enroll_view(request, course_id):
    """📋 Enroll in a course."""
    course = Course.objects.get(id=course_id)
    if request.method == 'POST':
        form = EnrollmentForm(request.POST)
        if form.is_valid():
            # এনরোলমেন্ট তৈরি
            Enrollment.objects.create(
                course=course,
                student=request.user.student,
                status='active'
            )
            return redirect('course_detail', course_id=course.id)
    else:
        form = EnrollmentForm()
    return render(request, 'courses/enroll.html', {'form': form, 'course': course})

def register_view(request):
    """👤 Register a new user."""
    if request.method == 'POST':
        form = RegistrationForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)
            return redirect('home')
    else:
        form = RegistrationForm()
    return render(request, 'accounts/register.html', {'form': form})
```

───────────

📝 সারাংশ (Summary)

• 🎯 Django Forms হলো HTML ফর্ম তৈরি, ভ্যালিডেশন, এবং ডেটা প্রসেসিং-এর জন্য একটি শক্তিশালী টুল
• 📋 Fields – ফর্মের ডেটা টাইপ নির্ধারণ করে (CharField, EmailField, IntegerField, ইত্যাদি)
• 🖍️ Widgets – HTML ইনপুট এলিমেন্ট নির্ধারণ করে (TextInput, Textarea, Select, ইত্যাদি)
• ✅ Validation – Field-level (clean_<field>()) এবং Form-level (clean()) ভ্যালিডেশন
• 🛡️ Security – CSRF, XSS, SQL Injection-এর বিরুদ্ধে বিল্ট-ইন সুরক্ষা
• 🔄 Lifecycle – Form Declaration → Instantiation → Validation → Cleaning → Processing
• 📊 Error Handling – অটোমেটিক এরর মেসেজ ও রেন্ডারিং
• 🔗 ModelForm – Model-এর সাথে সরাসরি সংযোগ
• 💼 Skillion-এ Forms ব্যবহার: কোর্স ফর্ম, এনরোলমেন্ট ফর্ম, রিভিউ ফর্ম, রেজিস্ট্রেশন ফর্ম

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ CSRF Token ভুলে যাওয়া – ফর্মে {% csrf_token %} না দেওয়া। ✅ সমাধান: ফর্মের ভিতরে {% csrf_token %} দিন।

২. ❌ required=True ভুলে যাওয়া – আবশ্যক ফিল্ডে required=False দেওয়া। ✅ সমাধান: সঠিক required মান দিন।

৩. ❌ clean() মেথডে super() কল না করা – প্যারেন্টের clean() কল না করা। ✅ সমাধান: super().clean() কল করুন।

৪. ❌ Widget attrs ভুলে যাওয়া – CSS ক্লাস বা প্লেসহোল্ডার না দেওয়া। ✅ সমাধান: attrs ব্যবহার করুন।

৫. ❌ File upload-এ enctype ভুলে যাওয়া – ফর্মে enctype="multipart/form-data" না দেওয়া। ✅ সমাধান: ফর্ম ট্যাগে enctype যোগ করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📋 ModelForm ব্যবহার করুন – Model-এর সাথে সরাসরি কাজ করতে।

```python
class CourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ['title', 'description', 'price']
```

२. 🖍️ Widgets কাস্টমাইজ করুন – CSS ক্লাস ও প্লেসহোল্ডার যোগ করতে।

```python
widgets = {
    'title': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Enter title'})
}
```

३. ✅ clean_<field>() ব্যবহার করুন – ফিল্ড-লেভেল ভ্যালিডেশনের জন্য।

```python
def clean_email(self):
    email = self.cleaned_data.get('email')
    if not '@' in email:
        raise ValidationError('Invalid email')
    return email
```

४. 🔄 clean() ব্যবহার করুন – ফর্ম-লেভেল ভ্যালিডেশনের জন্য (একাধিক ফিল্ড)।

```python
def clean(self):
    password = self.cleaned_data.get('password')
    confirm = self.cleaned_data.get('confirm')
    if password != confirm:
        raise ValidationError('Passwords do not match')
    return self.cleaned_data
```

───────────

🏋️ ব্যায়াম (Exercises)

১. 📝 একটি ContactForm তৈরি করুন যাতে name, email, subject, message ফিল্ড থাকে।

```python
class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    subject = forms.CharField(max_length=200)
    message = forms.CharField(widget=forms.Textarea)
```

২. ✅ Field-level validation যোগ করুন যা email-এর domain চেক করে।

```python
def clean_email(self):
    email = self.cleaned_data.get('email')
    if not email.endswith('@gmail.com'):
        raise ValidationError('Only Gmail allowed')
    return email
```

৩. 🔄 Form-level validation যোগ করুন যা subject এবং message-এর সম্পর্ক চেক করে।

```python
def clean(self):
    subject = self.cleaned_data.get('subject')
    message = self.cleaned_data.get('message')
    if subject and message and subject in message:
        raise ValidationError('Subject should not be in message')
    return self.cleaned_data
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📝 যোগাযোগ ফর্ম (Contact Form)

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100, required=True)
    email = forms.EmailField(required=True)
    subject = forms.CharField(max_length=200, required=True)
    message = forms.CharField(widget=forms.Textarea, required=True)
    
    def clean_email(self):
        email = self.cleaned_data.get('email')
        if not email.endswith('@gmail.com'):
            raise forms.ValidationError('Only Gmail addresses are allowed.')
        return email

# views.py
def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # ডেটা প্রসেস
            return render(request, 'success.html', {'data': form.cleaned_data})
    else:
        form = ContactForm()
    return render(request, 'contact.html', {'form': form})

# contact.html
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Send</button>
</form>
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔍 Django Forms কী এবং কেন ব্যবহার করবেন?

উত্তর: Django Forms হলো Python ক্লাস যা HTML ফর্ম তৈরি, ডেটা ভ্যালিডেশন, এবং ডেটা প্রসেসিং সহজ করে। এটি অটোমেশন, নিরাপত্তা, এবং কোড পুনঃব্যবহারের জন্য ব্যবহার করা হয়।

---

প্রশ্ন ২: ✅ Field-level এবং Form-level ভ্যালিডেশনের মধ্যে পার্থক্য কী?

উত্তর: Field-level ভ্যালিডেশন (clean_<field>()) একটি নির্দিষ্ট ফিল্ডের জন্য কাজ করে। Form-level ভ্যালিডেশন (clean()) একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক করে।

---

প্রশ্ন ৩: 🖍️ Widgets কী এবং কেন ব্যবহার করবেন?

উত্তর: Widgets হলো HTML ইনপুট এলিমেন্টের Python প্রতিনিধি। এগুলো ফর্ম ফিল্ডকে HTML-এ কীভাবে রেন্ডার করতে হবে—তা নির্ধারণ করে।

---

প্রশ্ন ৪: 🛡️ Django Forms কীভাবে নিরাপত্তা প্রদান করে?

উত্তর: Django Forms CSRF Protection (টোকেন), XSS Prevention (HTML এস্কেপ), এবং SQL Injection Prevention (ORM ব্যবহার) প্রদান করে।

---

প্রশ্ন ৫: 🔗 ModelForm এবং সাধারণ Form-এর মধ্যে পার্থক্য কী?

উত্তর: ModelForm Model-এর সাথে সরাসরি সংযোগ স্থাপন করে এবং Model থেকে ফিল্ড অটো-জেনারেট করে। সাধারণ Form-এ ম্যানুয়ালি ফিল্ড ডিফাইন করতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০১ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০২-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই