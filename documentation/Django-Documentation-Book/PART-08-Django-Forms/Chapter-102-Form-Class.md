━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০২: Form Class
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Django Forms-এর ভূমিকা সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর সবচেয়ে মৌলিক ও গুরুত্বপূর্ণ উপাদান—Form Class—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। Form Class হলো Django-র Form সিস্টেমের মেরুদণ্ড। এটি একটি Python ক্লাস যা ফর্মের ফিল্ড, ভ্যালিডেশন লজিক, এবং আচরণ সংজ্ঞায়িত করে। এই অধ্যায়ে আমরা Form Class-এর প্রতিটি দিক, প্রতিটি মেথড, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Form Class কী এবং কেন এটি অপরিহার্য
• 🏗️ Form Class তৈরি করার সম্পূর্ণ পদ্ধতি
• 📋 Form Class-এর অ্যাট্রিবিউটসমূহ (fields, widgets, labels, help_texts, error_messages)
• ⚙️ Form Class-এর মেথডসমূহ (clean(), clean_<field>(), is_valid(), save())
• 🔄 Bound ও Unbound Form-এর ধারণা
• 📊 Form Class-এ ডেটা অ্যাক্সেস (cleaned_data, data, errors)
• 🧩 Form Class-এ Meta Class (শুধু ModelForm-এ নয়, Form-এও)
• 🔗 Form Class-এ ইনহেরিটেন্স ও কাস্টমাইজেশন
• ⚠️ Form Class-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Form Class-এর ব্যবহারিক প্রয়োগ

───────────

১০২.১ Form Class-এর পরিচয়

১০২.১.১ 🔍 Form Class কী?

Form Class হলো Django-র একটি Python ক্লাস যা django.forms.Form থেকে ইনহেরিট করে। এটি ফর্মের কাঠামো, ফিল্ড, ভ্যালিডেশন লজিক, এবং রেন্ডারিং আচরণ সংজ্ঞায়িত করে। Form Class-এর প্রতিটি অ্যাট্রিবিউট একটি ফর্ম ফিল্ডকে প্রতিনিধিত্ব করে, এবং প্রতিটি মেথড ভ্যালিডেশন বা ডেটা প্রসেসিং লজিক ধারণ করে।

সহজ ভাষায়: Form Class হলো ফর্মের "ব্লুপ্রিন্ট" —এটি বলে দেয় ফর্মে কী কী ফিল্ড থাকবে, সেগুলো কীভাবে ভ্যালিডেট হবে, এবং কীভাবে ডেটা প্রসেস হবে।

---

১০২.১.২ 🎯 Form Class-এর গুরুত্ব

Form Class-এর গুরুত্ব অপরিসীম, কারণ:

১. 📋 কাঠামো সংজ্ঞায়িত করে – ফর্মের ফিল্ড ও তাদের টাইপ নির্ধারণ করে
२. ✅ ভ্যালিডেশন লজিক ধারণ করে – ডেটা কীভাবে ভ্যালিডেট হবে তা নির্ধারণ করে
३. 🔄 ডেটা প্রসেসিং করে – ক্লিন ডেটা কীভাবে প্রসেস হবে তা নির্ধারণ করে
४. 🖍️ রেন্ডারিং কন্ট্রোল করে – ফর্ম কীভাবে HTML-এ রেন্ডার হবে তা নির্ধারণ করে
५. 🔒 নিরাপত্তা প্রদান করে – CSRF, XSS-এর বিরুদ্ধে সুরক্ষা
६. ♻️ পুনঃব্যবহারযোগ্য – একবার লিখে অনেক জায়গায় ব্যবহার করা যায়

---

১০২.১.३ 📊 Form Class-এর উপাদানসমূহ

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Form Class                                   │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Fields                                     │  │
│  │  • CharField, EmailField, IntegerField, etc.                 │  │
│  │  • required, max_length, min_value, etc.                    │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Widgets                                    │  │
│  │  • TextInput, EmailInput, PasswordInput, Textarea, etc.      │  │
│  │  • attrs (class, placeholder, etc.)                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Labels & Help Texts                        │  │
│  │  • label (field label)                                       │  │
│  │  • help_text (help text)                                     │  │
│  │  • label_suffix (suffix after label)                         │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Validation Methods                         │  │
│  │  • clean_<field>() (field-level validation)                  │  │
│  │  • clean() (form-level validation)                           │  │
│  │  • is_valid() (validation trigger)                           │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Data Access                                │  │
│  │  • cleaned_data (validated data)                             │  │
│  │  • data (raw data)                                           │  │
│  │  • errors (validation errors)                                │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Meta Class (Optional)                      │  │
│  │  • model, fields, exclude, widgets, labels, help_texts       │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

১০২.২ Form Class তৈরি করা

১০২.২.१ 🏗️ বেসিক Form Class

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    """
    📌 A simple contact form with basic fields.
    🔍 This form collects user information and message.
    """
    # 📝 Field definitions
    name = forms.CharField(
        max_length=100,
        required=True,
        label="Your Name",
        help_text="Enter your full name",
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'John Doe'})
    )
    
    email = forms.EmailField(
        required=True,
        label="Email Address",
        help_text="We'll never share your email",
        widget=forms.EmailInput(attrs={'class': 'form-control', 'placeholder': 'john@example.com'})
    )
    
    subject = forms.CharField(
        max_length=200,
        required=False,
        label="Subject",
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Subject of your message'})
    )
    
    message = forms.CharField(
        required=True,
        label="Message",
        widget=forms.Textarea(attrs={'class': 'form-control', 'rows': 5, 'placeholder': 'Your message here...'})
    )
    
    # 📧 Optional newsletter subscription
    subscribe = forms.BooleanField(
        required=False,
        label="Subscribe to newsletter",
        initial=True,
        widget=forms.CheckboxInput(attrs={'class': 'form-check-input'})
    )
    
    # 🏷️ Category choice
    CATEGORY_CHOICES = [
        ('general', 'General Inquiry'),
        ('support', 'Technical Support'),
        ('sales', 'Sales Question'),
        ('feedback', 'Feedback'),
    ]
    category = forms.ChoiceField(
        choices=CATEGORY_CHOICES,
        required=True,
        label="Category",
        widget=forms.Select(attrs={'class': 'form-select'})
    )
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1: from django import forms
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Django-র forms মডিউল ইম্পোর্ট করার জন্য।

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

🔍 এই লাইনের উদ্দেশ্য: ContactForm নামের একটি Form Class ডিফাইন করা, যা forms.Form থেকে ইনহেরিট করে।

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
Word 3: (forms.Form) – 🧬 ইনহেরিটেন্স (forms.Form থেকে)

───────────────────────────────────────────────────────────────────────

📌 Line 4-6: ডকস্ট্রিং
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ফর্মের উদ্দেশ্য ও ব্যবহার ডকুমেন্ট করা।

───────────

📌 Line 8-14: name = forms.CharField(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: name ফিল্ড ডিফাইন করা, যা একটি টেক্সট ফিল্ড।

⚙️ এই লাইন কী করে:

· CharField টাইপের একটি ফিল্ড তৈরি করে
· max_length=100 – সর্বোচ্চ ১০০ অক্ষর
· required=True – আবশ্যক
· label="Your Name" – ফর্মে দেখানোর লেবেল
· help_text="Enter your full name" – হেল্প টেক্সট
· widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'John Doe'}) – HTML উইজেট

⚠️ এই লাইন না থাকলে: নাম ফিল্ড থাকত না; ইউজার নাম দিতে পারত না।

───────────
📝 Line 8-14-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: name – 📛 ফিল্ডের নাম
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: forms.CharField – 📝 ক্যারেক্টার ফিল্ড
Word 4: (max_length=100 – ⚙️ সর্বোচ্চ দৈর্ঘ্য ১০০
Word 5: , required=True – ⚙️ আবশ্যক
Word 6: , label="Your Name" – 📋 লেবেল
Word 7: , help_text="Enter your full name" – 💡 হেল্প টেক্সট
Word 8: , widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'John Doe'}) – 🖍️ উইজেট

───────────────────────────────────────────────────────────────────────

📌 Line 16-22: email = forms.EmailField(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: email ফিল্ড ডিফাইন করা, যা একটি ইমেইল ফিল্ড।

⚙️ এই লাইন কী করে:

· EmailField টাইপের ফিল্ড
· ইমেইল ফরম্যাট ভ্যালিডেট করে
· widget=forms.EmailInput – HTML5 email input

───────────
📝 Line 16-22-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: email – 📛 ফিল্ডের নাম
Word 2: forms.EmailField – 📧 ইমেইল ফিল্ড
Word 3: (required=True – ⚙️ আবশ্যক
Word 4: , label="Email Address" – 📋 লেবেল
Word 5: , help_text="We'll never share your email" – 💡 হেল্প টেক্সট
Word 6: , widget=forms.EmailInput(attrs={'class': 'form-control', 'placeholder': 'john@example.com'}) – 🖍️ উইজেট

───────────────────────────────────────────────────────────────────────

📌 Line 24-29: subject = forms.CharField(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: subject ফিল্ড ডিফাইন করা, যা ঐচ্ছিক (required=False)।

───────────

📌 Line 31-37: message = forms.CharField(widget=forms.Textarea(...))
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: message ফিল্ড ডিফাইন করা, যা Textarea উইজেট ব্যবহার করে।

⚙️ এই লাইন কী করে:

· widget=forms.Textarea – HTML Textarea
· attrs={'rows': 5} – ৫ লাইন উচ্চতা
· required=True – আবশ্যক

───────────

📌 Line 40-47: subscribe = forms.BooleanField(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: subscribe ফিল্ড ডিফাইন করা, যা একটি Checkbox।

⚙️ এই লাইন কী করে:

· BooleanField টাইপের ফিল্ড
· required=False – ঐচ্ছিক
· initial=True – ডিফল্টভাবে টিক দেওয়া
· widget=forms.CheckboxInput – Checkbox

───────────

📌 Line 50-57: CATEGORY_CHOICES = [...]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Category-এর জন্য Choice তালিকা তৈরি করা।

───────────

📌 Line 58-63: category = forms.ChoiceField(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: category ফিল্ড ডিফাইন করা, যা একটি Select ড্রপডাউন।

───────────

১০২.৩ Form Class-এর অ্যাট্রিবিউটসমূহ

১০২.৩.१ 📋 Field Attributes-এর বিস্তারিত

```python
from django import forms

class UserForm(forms.Form):
    # 1️⃣ required – ফিল্ডটি আবশ্যক কিনা
    username = forms.CharField(required=True)  # ✅ আবশ্যক
    bio = forms.CharField(required=False)      # ⭕ ঐচ্ছিক
    
    # 2️⃣ max_length / min_length – সর্বোচ্চ/সর্বনিম্ন দৈর্ঘ্য
    title = forms.CharField(max_length=100, min_length=5)
    
    # 3️⃣ max_value / min_value – সর্বোচ্চ/সর্বনিম্ন মান
    age = forms.IntegerField(max_value=120, min_value=1)
    price = forms.DecimalField(max_digits=10, decimal_places=2)
    
    # 4️⃣ initial – ডিফল্ট মান
    country = forms.CharField(initial='Bangladesh')
    newsletter = forms.BooleanField(initial=True)
    
    # 5️⃣ label – লেবেল টেক্সট
    email = forms.EmailField(label='Your Email Address')
    
    # 6️⃣ help_text – হেল্প টেক্সট
    password = forms.CharField(
        widget=forms.PasswordInput,
        help_text='Minimum 8 characters'
    )
    
    # 7️⃣ error_messages – কাস্টম এরর মেসেজ
    age = forms.IntegerField(
        error_messages={
            'required': 'Please enter your age.',
            'min_value': 'You must be at least 1 year old.',
            'max_value': 'You cannot be older than 120 years.',
            'invalid': 'Please enter a valid number.',
        }
    )
    
    # 8️⃣ widget – HTML উইজেট
    message = forms.CharField(
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 5,
            'placeholder': 'Enter your message...'
        })
    )
    
    # 9️⃣ choices – পছন্দের তালিকা
    GENDER_CHOICES = [
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]
    gender = forms.ChoiceField(choices=GENDER_CHOICES)
    
    # 🔟 disabled – ফিল্ডটি ডিজেবল কিনা
    user_id = forms.IntegerField(disabled=True, initial=0)
    
    # 1️⃣1️⃣ validators – কাস্টম ভ্যালিডেটর
    def validate_username(value):
        if not value.isalnum():
            raise forms.ValidationError('Username must be alphanumeric.')
    
    username = forms.CharField(validators=[validate_username])
```

───────────

📖 প্রতিটি অ্যাট্রিবিউটের বিস্তারিত ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

1️⃣ required
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: bool
· ডিফল্ট: True
· বর্ণনা: ফিল্ডটি আবশ্যক কিনা। True হলে খালি রাখা যাবে না।
· উদাহরণ: required=True (আবশ্যক), required=False (ঐচ্ছিক)

2️⃣ max_length / min_length
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: int
· বর্ণনা: CharField-এর জন্য সর্বোচ্চ/সর্বনিম্ন অক্ষর সংখ্যা।
· উদাহরণ: max_length=100, min_length=5

3️⃣ max_value / min_value
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: int বা float
· বর্ণনা: IntegerField/DecimalField-এর জন্য সর্বোচ্চ/সর্বনিম্ন মান।
· উদাহরণ: max_value=120, min_value=1

4️⃣ initial
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: যেকোনো টাইপ
· বর্ণনা: ফিল্ডের ডিফল্ট মান।
· উদাহরণ: initial='Bangladesh', initial=True

5️⃣ label
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: str
· বর্ণনা: ফর্মে ফিল্ডের লেবেল টেক্সট।
· উদাহরণ: label='Your Email Address'

6️⃣ help_text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: str
· বর্ণনা: ফিল্ডের সাহায্য টেক্সট।
· উদাহরণ: help_text='Minimum 8 characters'

7️⃣ error_messages
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: dict
· বর্ণনা: কাস্টম এরর মেসেজ।
· উদাহরণ: {'required': 'Please enter your age.'}

8️⃣ widget
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: Widget instance
· বর্ণনা: HTML উইজেট (TextInput, Textarea, Select, ইত্যাদি)।
· উদাহরণ: widget=forms.Textarea(attrs={'rows': 5})

9️⃣ choices
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: list of tuples
· বর্ণনা: ChoiceField-এর জন্য পছন্দের তালিকা।
· উদাহরণ: choices=[('M', 'Male'), ('F', 'Female')]

🔟 disabled
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: bool
· বর্ণনা: ফিল্ডটি ডিজেবল কিনা (ইউজার পরিবর্তন করতে পারবে না)।
· উদাহরণ: disabled=True

1️⃣1️⃣ validators
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: list of callable
· বর্ণনা: কাস্টম ভ্যালিডেটর ফাংশন।
· উদাহরণ: validators=[validate_username]

───────────────────────────────────────────────────────────────────────

১০২.৪ Form Class-এর মেথডসমূহ

১০২.৪.१ ✅ clean_<field>() – Field-level Validation

```python
class RegistrationForm(forms.Form):
    username = forms.CharField(max_length=150)
    email = forms.EmailField()
    age = forms.IntegerField(min_value=1, max_value=120)
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    
    # 🔍 Field-level validation for 'username'
    def clean_username(self):
        """
        ✅ Validate that username is unique and contains only valid characters.
        """
        username = self.cleaned_data.get('username')
        
        # 1️⃣ চেক: শুধু alphanumeric এবং underscore
        if not username.replace('_', '').isalnum():
            raise forms.ValidationError('Username can only contain letters, numbers, and underscore.')
        
        # 2️⃣ চেক: ইউনিক (ডেটাবেসে নেই)
        from django.contrib.auth.models import User
        if User.objects.filter(username__iexact=username).exists():
            raise forms.ValidationError('A user with this username already exists.')
        
        return username
    
    # 🔍 Field-level validation for 'email'
    def clean_email(self):
        """
        ✅ Validate that email is from allowed domains.
        """
        email = self.cleaned_data.get('email')
        
        # 1️⃣ চেক: allowed domains
        allowed_domains = ['gmail.com', 'yahoo.com', 'outlook.com', 'example.com']
        domain = email.split('@')[-1].lower()
        if domain not in allowed_domains:
            raise forms.ValidationError(
                f'Email domain must be one of: {", ".join(allowed_domains)}'
            )
        
        # 2️⃣ চেক: ইউনিক (ডেটাবেসে নেই)
        from django.contrib.auth.models import User
        if User.objects.filter(email__iexact=email).exists():
            raise forms.ValidationError('A user with this email already exists.')
        
        return email
    
    # 🔍 Field-level validation for 'age'
    def clean_age(self):
        """
        ✅ Validate that age is reasonable.
        """
        age = self.cleaned_data.get('age')
        
        if age is not None and age < 18:
            raise forms.ValidationError('You must be at least 18 years old.')
        
        return age
```

───────────

📖 clean_<field>() মেথডের বিস্তারিত ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 সিনট্যাক্স: def clean_<field_name>(self):

🔍 এই মেথডের উদ্দেশ্য: একটি নির্দিষ্ট ফিল্ডের জন্য কাস্টম ভ্যালিডেশন যোগ করা।

⚙️ এই মেথড কী করে:

1. cleaned_data থেকে ফিল্ডের মান পায়
2. ভ্যালিডেশন চেক করে
3. যদি ভ্যালিড হয়, ক্লিন ডেটা রিটার্ন করে
4. যদি ইনভ্যালিড হয়, ValidationError রেইজ করে

⚠️ এই মেথড না থাকলে: ফিল্ডের ডিফল্ট ভ্যালিডেশনই চলত; কাস্টম ভ্যালিডেশন যোগ করা যেত না।

───────────
📝 clean_username() মেথডের শব্দ-বাই-শব্দ বিশ্লেষণ:
────────────────────────────────────────────────────────────

Line 8: def clean_username(self):

· def – 🔤 ফাংশন ডিফাইন
· clean_username – 📛 ফিল্ডের নাম (clean_<field>)
· (self) – 🧬 ইনস্ট্যান্স রেফারেন্স

Line 11: username = self.cleaned_data.get('username')

· self.cleaned_data – 📋 ক্লিন ডেটা ডিকশনারি
· .get('username') – 🔍 username ফিল্ডের মান

Line 14: if not username.replace('_', '').isalnum():

· username.replace('_', '') – 🔄 আন্ডারস্কোর বাদ দিয়ে
· .isalnum() – 🔍 চেক: শুধু alphanumeric

Line 15: raise forms.ValidationError(...)

· raise – ❌ এরর রেইজ
· forms.ValidationError – 🚫 ভ্যালিডেশন এরর

Line 18: if User.objects.filter(username__iexact=username).exists():

· User.objects.filter() – 🔍 ডেটাবেসে খোঁজ
· username__iexact=username – 🔍 কেস-ইনসেনসিটিভ মিল
· .exists() – ✅ আছে কিনা

Line 19: raise forms.ValidationError('A user with this username already exists.')

· ❌ ইউজার ইতিমধ্যে থাকলে এরর

Line 21: return username

· ✅ ভ্যালিড হলে ক্লিন ডেটা রিটার্ন

───────────────────────────────────────────────────────────────────────

১০২.৪.२ 🔄 clean() – Form-level Validation

```python
class RegistrationForm(forms.Form):
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    
    # 🔄 Form-level validation (multiple fields)
    def clean(self):
        """
        ✅ Validate that password and confirm_password match.
        ✅ Also validate that password meets complexity requirements.
        """
        # 1️⃣ প্যারেন্টের clean() কল করুন
        cleaned_data = super().clean()
        
        # 2️⃣ ফিল্ডের মান পান
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')
        
        # 3️⃣ পাসওয়ার্ড মিল চেক
        if password and confirm_password and password != confirm_password:
            raise forms.ValidationError('Passwords do not match.')
        
        # 4️⃣ পাসওয়ার্ড কমপ্লেক্সিটি চেক
        if password:
            if len(password) < 8:
                raise forms.ValidationError('Password must be at least 8 characters long.')
            
            if not any(char.isdigit() for char in password):
                raise forms.ValidationError('Password must contain at least one number.')
            
            if not any(char.isupper() for char in password):
                raise forms.ValidationError('Password must contain at least one uppercase letter.')
            
            if not any(char.islower() for char in password):
                raise forms.ValidationError('Password must contain at least one lowercase letter.')
        
        # 5️⃣ ক্লিন ডেটা রিটার্ন
        return cleaned_data
```

───────────

📖 clean() মেথডের বিস্তারিত ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 সিনট্যাক্স: def clean(self):

🔍 এই মেথডের উদ্দেশ্য: ফর্ম-লেভেল ভ্যালিডেশন (একাধিক ফিল্ডের মধ্যে সম্পর্ক)।

⚙️ এই মেথড কী করে:

1. super().clean() – প্যারেন্টের clean() কল করে
2. সব ফিল্ডের ডেটা পায়
3. একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক করে
4. ভ্যালিড হলে ক্লিন ডেটা রিটার্ন করে
5. ইনভ্যালিড হলে ValidationError রেইজ করে

⚠️ এই মেথড না থাকলে: ফর্ম-লেভেল ভ্যালিডেশন যোগ করা যেত না।

───────────
📝 clean() মেথডের শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────────

Line 5: def clean(self):

· def – 🔤 ফাংশন ডিফাইন
· clean – 📛 ফর্ম-লেভেল ক্লিন
· (self) – 🧬 ইনস্ট্যান্স রেফারেন্স

Line 9: cleaned_data = super().clean()

· super() – 🧬 প্যারেন্ট ক্লাস
· .clean() – 📋 প্যারেন্টের clean() কল
· cleaned_data – 📋 ক্লিন ডেটা

Line 12: password = cleaned_data.get('password')

· cleaned_data.get('password') – 🔑 পাসওয়ার্ড

Line 13: confirm_password = cleaned_data.get('confirm_password')

· cleaned_data.get('confirm_password') – 🔑 কনফার্ম পাসওয়ার্ড

Line 16: if password and confirm_password and password != confirm_password:

· if – 🔍 চেক
· password and confirm_password – ✅ দুটোই আছে
· password != confirm_password – 🔍 মিলে না

Line 17: raise forms.ValidationError('Passwords do not match.')

· ❌ এরর রেইজ

Line 20-32: পাসওয়ার্ড কমপ্লেক্সিটি চেক

· if password: – ✅ পাসওয়ার্ড আছে
· len(password) < 8 – 🔍 ৮ অক্ষরের কম
· any(char.isdigit() for char in password) – 🔍 সংখ্যা আছে
· any(char.isupper() for char in password) – 🔍 বড় হাতের অক্ষর
· any(char.islower() for char in password) – 🔍 ছোট হাতের অক্ষর

Line 35: return cleaned_data

· ✅ ক্লিন ডেটা রিটার্ন

───────────────────────────────────────────────────────────────────────

১০২.৪.३ ✅ is_valid() মেথড

```python
# views.py
def register_view(request):
    if request.method == 'POST':
        form = RegistrationForm(request.POST)
        
        # ✅ is_valid() মেথড কল করলে সব ভ্যালিডেশন চলে
        if form.is_valid():
            # ✅ ডেটা ভ্যালিড, প্রসেস করুন
            username = form.cleaned_data['username']
            email = form.cleaned_data['email']
            # ইউজার তৈরি করুন
            return redirect('success')
        else:
            # ❌ ডেটা ইনভ্যালিড, এররসহ ফর্ম দেখান
            print(form.errors)  # 📋 এরর প্রিন্ট
    else:
        form = RegistrationForm()  # 📝 Unbound Form
    
    return render(request, 'register.html', {'form': form})
```

───────────

📖 is_valid() মেথডের বিস্তারিত ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

🔍 এই মেথডের উদ্দেশ্য: ফর্মের ডেটা ভ্যালিডেট করা।

⚙️ এই মেথড কী করে:

1. সব ফিল্ডের ভ্যালিডেশন চালায়
2. Field-level (clean_<field>()) ভ্যালিডেশন চালায়
3. Form-level (clean()) ভ্যালিডেশন চালায়
4. সব ভ্যালিডেশন পাস করলে True রিটার্ন করে
5. কোনো ভ্যালিডেশন ফেইল করলে False রিটার্ন করে

⚠️ এই মেথড না থাকলে: ভ্যালিডেশন চালানো যেত না।

───────────
📝 is_valid() মেথডের Workflow:
─────────────────────────────────────────

```
1. is_valid() কল করা হয়
   ↓
2. ফিল্ড-লেভেল ভ্যালিডেশন (clean_<field>())
   ├── clean_username()
   ├── clean_email()
   ├── clean_age()
   └── (সব ফিল্ডের জন্য)
   ↓
3. ফর্ম-লেভেল ভ্যালিডেশন (clean())
   ↓
4. সব ভ্যালিডেশন পাস → True
5. কোনো ভ্যালিডেশন ফেইল → False
```

───────────

১০২.৪.४ 💾 save() মেথড (ModelForm-এ)

```python
# forms.py (ModelForm)
from django.forms import ModelForm
from .models import User

class UserForm(ModelForm):
    class Meta:
        model = User
        fields = ['username', 'email', 'first_name', 'last_name']
    
    # 💾 save() মেথড ওভাররাইড
    def save(self, commit=True):
        """
        💾 Save the form data to the database.
        """
        # 1️⃣ ফর্ম ডেটা থেকে User ইনস্ট্যান্স তৈরি
        user = super().save(commit=False)
        
        # 2️⃣ অতিরিক্ত ডেটা সেট
        user.is_active = True
        
        # 3️⃣ commit=True হলে ডেটাবেসে সেভ
        if commit:
            user.save()
        
        return user

# views.py
def create_user_view(request):
    if request.method == 'POST':
        form = UserForm(request.POST)
        if form.is_valid():
            # ✅ save() কল করলে ডেটাবেসে সেভ হয়
            user = form.save()
            return redirect('success')
```

───────────

১০২.৫ Bound ও Unbound Form

১০২.৫.१ 📊 Bound Form (ডেটাসহ)

```python
# 📝 Bound Form – ডেটাসহ তৈরি
form = ContactForm(request.POST)  # POST ডেটাসহ

# ✅ is_valid() চেক করা যায়
if form.is_valid():
    # ✅ cleaned_data অ্যাক্সেস করা যায়
    name = form.cleaned_data['name']
    
# ❌ errors অ্যাক্সেস করা যায় (যদি থাকে)
if form.errors:
    print(form.errors)
```

---

১০২.৫.२ 📝 Unbound Form (ডেটা ছাড়া)

```python
# 📝 Unbound Form – ডেটা ছাড়া তৈরি
form = ContactForm()  # কোনো ডেটা নেই

# ❌ is_valid() চেক করা যায় না (False রিটার্ন করে)
if form.is_valid():  # False
    pass

# ❌ cleaned_data অ্যাক্সেস করা যায় না
# name = form.cleaned_data['name']  # AttributeError

# ✅ ফর্ম রেন্ডার করা যায় (খালি ফর্ম)
return render(request, 'contact.html', {'form': form})
```

---

১০২.৫.३ 🔄 Bound vs Unbound Comparison

বৈশিষ্ট্য Bound Form Unbound Form
ডেটা আছে? ✅ হ্যাঁ ❌ না
is_valid() ✅ চালানো যায় ❌ চালানো যায় না (False)
cleaned_data ✅ অ্যাক্সেস করা যায় ❌ অ্যাক্সেস করা যায় না
errors ✅ অ্যাক্সেস করা যায় (যদি থাকে) ❌ খালি
রেন্ডারিং ✅ ডেটাসহ রেন্ডার হয় ✅ খালি রেন্ডার হয়
ব্যবহার POST রিকোয়েস্ট GET রিকোয়েস্ট (প্রথমবার)

───────────────────────────────────────────────────────────────────────

১০২.৬ Form Class-এ ডেটা অ্যাক্সেস

১০২.৬.१ 📋 cleaned_data – ভ্যালিডেটেড ডেটা

```python
# views.py
def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # ✅ cleaned_data – শুধু ভ্যালিড ডেটা
            name = form.cleaned_data['name']        # ✅ "John Doe"
            email = form.cleaned_data['email']      # ✅ "john@example.com"
            message = form.cleaned_data['message']  # ✅ "Hello"
            
            # ⚠️ যদি ফিল্ড ইনভ্যালিড হয়, cleaned_data-তে থাকবে না
            # age = form.cleaned_data.get('age')    # ✅ None (যদি ইনভ্যালিড হয়)
            
            # ডেটা প্রসেস
            send_email(name, email, message)
            return redirect('success')
```

---

১০২.৬.२ 📊 data – Raw ডেটা

```python
# views.py
def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        
        # 📊 data – Raw POST ডেটা (ভ্যালিডেটেড নয়)
        raw_name = form.data.get('name')        # 📝 "John Doe"
        raw_email = form.data.get('email')      # 📝 "john@example.com"
        
        # ⚠️ raw ডেটা ভ্যালিডেটেড নয়, সরাসরি ব্যবহার করবেন না
        # ❌ raw_name ব্যবহার করবেন না (XSS ঝুঁকি)
        # ✅ cleaned_data ব্যবহার করুন
```

---

১০২.৬.३ ❌ errors – ভ্যালিডেশন এরর

```python
# views.py
def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # প্রসেস
            pass
        else:
            # ❌ errors – সব ভ্যালিডেশন এরর
            print(form.errors)  # {'email': ['Enter a valid email address.']}
            
            # ❌ নির্দিষ্ট ফিল্ডের এরর
            email_errors = form.errors.get('email')  # ['Enter a valid email address.']
            
            # ❌ নন-ফিল্ড এরর (form-level)
            non_field_errors = form.non_field_errors()  # []
```

───────────

১০২.৭ Form Class-এ ইনহেরিটেন্স

১০২.৭.१ 🧩 Base Form থেকে ইনহেরিট

```python
# forms.py
class BaseForm(forms.Form):
    """
    📌 Base form with common fields and validation.
    """
    name = forms.CharField(max_length=100, required=True)
    email = forms.EmailField(required=True)
    
    def clean_email(self):
        """✅ Common email validation."""
        email = self.cleaned_data.get('email')
        if not email.endswith('@example.com'):
            raise forms.ValidationError('Only example.com emails are allowed.')
        return email

class ContactForm(BaseForm):
    """
    📌 Contact form inheriting from BaseForm.
    🔍 Adds message field and custom validation.
    """
    message = forms.CharField(widget=forms.Textarea, required=True)
    subject = forms.CharField(max_length=200, required=False)
    
    def clean(self):
        """✅ Form-level validation for contact form."""
        cleaned_data = super().clean()
        subject = cleaned_data.get('subject')
        message = cleaned_data.get('message')
        
        if subject and message and subject in message:
            raise forms.ValidationError('Subject should not be in message.')
        
        return cleaned_data

class FeedbackForm(BaseForm):
    """
    📌 Feedback form inheriting from BaseForm.
    🔍 Adds rating field.
    """
    rating = forms.IntegerField(
        min_value=1,
        max_value=5,
        required=True,
        widget=forms.NumberInput(attrs={'class': 'form-control'})
    )
    feedback = forms.CharField(
        widget=forms.Textarea,
        required=True
    )
    
    def clean_rating(self):
        """✅ Validate rating."""
        rating = self.cleaned_data.get('rating')
        if rating is not None and rating < 3:
            raise forms.ValidationError('Please provide a rating of 3 or higher.')
        return rating
```

───────────

📖 Inheritance-এর সুবিধা:

1. ♻️ কোড পুনঃব্যবহার – সাধারণ ফিল্ড ও ভ্যালিডেশন একবার লিখে সব জায়গায় ব্যবহার
2. 📂 সংগঠন – সম্পর্কিত ফর্মগুলোকে গ্রুপ করা
3. 🔧 রক্ষণাবেক্ষণ – পরিবর্তন এক জায়গায় করলেই সব জায়গায় হয়
4. 🧩 এক্সটেনশন – বেস ফর্মে নতুন ফিল্ড/মেথড যোগ করা

───────────────────────────────────────────────────────────────────────

১০২.৮ Form Class-এর সাধারণ ভুল ও সমাধান

❌ ভুল 🧐 কারণ ✅ সমাধান
clean() মেথডে super() না কল করা প্যারেন্টের clean() কল না করা super().clean() কল করুন
clean_<field>()-এ return না করা ক্লিন ডেটা রিটার্ন না করা ক্লিন ডেটা রিটার্ন করুন
required=True ভুলে যাওয়া আবশ্যক ফিল্ডে required=False সঠিক required মান দিন
widget attrs ভুলে যাওয়া CSS ক্লাস না দেওয়া attrs ব্যবহার করুন
error_messages কাস্টম না করা ডিফল্ট এরর মেসেজ error_messages ব্যবহার করুন
is_valid() চেক না করা ইনভ্যালিড ডেটা প্রসেস সব সময় is_valid() চেক করুন

---

১০২.৮.१ ❌ clean() মেথডে super() না কল করলে

```python
# ❌ ভুল
def clean(self):
    password = self.cleaned_data.get('password')
    confirm = self.cleaned_data.get('confirm')
    if password != confirm:
        raise ValidationError('Passwords do not match')
    return self.cleaned_data

# ✅ সঠিক
def clean(self):
    cleaned_data = super().clean()  # ✅ super() কল
    password = cleaned_data.get('password')
    confirm = cleaned_data.get('confirm')
    if password != confirm:
        raise ValidationError('Passwords do not match')
    return cleaned_data
```

---

১০২.৮.२ ❌ clean_<field>()-এ return না করলে

```python
# ❌ ভুল
def clean_email(self):
    email = self.cleaned_data.get('email')
    if not email.endswith('@gmail.com'):
        raise ValidationError('Only Gmail allowed')
    # ❌ return নেই

# ✅ সঠিক
def clean_email(self):
    email = self.cleaned_data.get('email')
    if not email.endswith('@gmail.com'):
        raise ValidationError('Only Gmail allowed')
    return email  # ✅ return
```

---

১০২.৯ Skillion প্রজেক্টে Form Class-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Form Class-এর ব্যবহার:

```python
# courses/forms.py
from django import forms
from django.core.exceptions import ValidationError
from .models import Course, Review

class BaseCourseForm(forms.Form):
    """
    📌 Base form with common course fields.
    """
    title = forms.CharField(
        max_length=200,
        required=True,
        label="Course Title",
        help_text="Enter a descriptive title",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'e.g., Python for Beginners'
        })
    )
    
    description = forms.CharField(
        required=True,
        label="Course Description",
        help_text="Provide a detailed description",
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 5,
            'placeholder': 'Describe your course...'
        })
    )
    
    price = forms.DecimalField(
        max_digits=10,
        decimal_places=2,
        required=True,
        label="Price ($)",
        help_text="Set the course price (0 for free)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.01',
            'min': '0'
        })
    )
    
    category = forms.ChoiceField(
        required=True,
        label="Category",
        widget=forms.Select(attrs={'class': 'form-select'})
    )
    
    def __init__(self, *args, **kwargs):
        """📌 Initialize form with dynamic category choices."""
        super().__init__(*args, **kwargs)
        from .models import Category
        self.fields['category'].choices = [
            ('', 'Select Category')
        ] + [(cat.id, cat.name) for cat in Category.objects.filter(is_active=True)]
    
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

class CreateCourseForm(BaseCourseForm):
    """
    📌 Form for creating a new course.
    🔍 Extends BaseCourseForm with additional fields.
    """
    thumbnail = forms.ImageField(
        required=False,
        label="Course Thumbnail",
        help_text="Upload a thumbnail image",
        widget=forms.FileInput(attrs={
            'class': 'form-control',
            'accept': 'image/*'
        })
    )
    
    is_published = forms.BooleanField(
        required=False,
        label="Publish Course",
        help_text="Publish the course immediately",
        widget=forms.CheckboxInput(attrs={'class': 'form-check-input'})
    )

class UpdateCourseForm(BaseCourseForm):
    """
    📌 Form for updating an existing course.
    🔍 Includes instance for uniqueness check.
    """
    def __init__(self, *args, **kwargs):
        self.instance = kwargs.pop('instance', None)
        super().__init__(*args, **kwargs)

class ReviewForm(forms.Form):
    """
    ⭐ Form for submitting course reviews.
    """
    rating = forms.IntegerField(
        required=True,
        label="Rating",
        help_text="Rate the course from 1 to 5",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'min': 1,
            'max': 5,
            'step': 1
        })
    )
    
    comment = forms.CharField(
        required=True,
        label="Review Comment",
        help_text="Share your experience",
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 4,
            'placeholder': 'Write your review here...'
        })
    )
    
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

# views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib.auth.decorators import login_required
from .forms import CreateCourseForm, UpdateCourseForm, ReviewForm
from .models import Course, Review

@login_required
def create_course_view(request):
    """📚 Create a new course."""
    if request.method == 'POST':
        form = CreateCourseForm(request.POST, request.FILES)
        if form.is_valid():
            # ✅ ডেটা প্রসেস
            course = Course(
                title=form.cleaned_data['title'],
                description=form.cleaned_data['description'],
                price=form.cleaned_data['price'],
                category_id=form.cleaned_data['category'],
                thumbnail=form.cleaned_data.get('thumbnail'),
                is_published=form.cleaned_data.get('is_published', False),
                created_by=request.user
            )
            course.save()
            return redirect('course_detail', course_id=course.id)
    else:
        form = CreateCourseForm()
    
    return render(request, 'courses/create.html', {'form': form})

@login_required
def update_course_view(request, course_id):
    """📚 Update an existing course."""
    course = get_object_or_404(Course, id=course_id, created_by=request.user)
    
    if request.method == 'POST':
        form = UpdateCourseForm(request.POST, request.FILES, instance=course)
        if form.is_valid():
            # ✅ ডেটা আপডেট
            course.title = form.cleaned_data['title']
            course.description = form.cleaned_data['description']
            course.price = form.cleaned_data['price']
            course.category_id = form.cleaned_data['category']
            if form.cleaned_data.get('thumbnail'):
                course.thumbnail = form.cleaned_data['thumbnail']
            course.save()
            return redirect('course_detail', course_id=course.id)
    else:
        # 📝 ফর্মে existing ডেটা পপুলেট
        form = UpdateCourseForm(initial={
            'title': course.title,
            'description': course.description,
            'price': course.price,
            'category': course.category_id,
        }, instance=course)
    
    return render(request, 'courses/update.html', {'form': form, 'course': course})

@login_required
def add_review_view(request, course_id):
    """⭐ Add a review for a course."""
    course = get_object_or_404(Course, id=course_id)
    
    if request.method == 'POST':
        form = ReviewForm(request.POST)
        if form.is_valid():
            # ✅ রিভিউ তৈরি
            Review.objects.create(
                course=course,
                user=request.user,
                rating=form.cleaned_data['rating'],
                comment=form.cleaned_data['comment']
            )
            return redirect('course_detail', course_id=course.id)
    else:
        form = ReviewForm()
    
    return render(request, 'courses/review.html', {'form': form, 'course': course})
```

───────────

📝 সারাংশ (Summary)

• 🎯 Form Class হলো Django-র Form সিস্টেমের মেরুদণ্ড, যা ফর্মের কাঠামো ও আচরণ সংজ্ঞায়িত করে
• 📋 Fields – ফর্মের ডেটা টাইপ নির্ধারণ করে (CharField, EmailField, IntegerField, ইত্যাদি)
• 🖍️ Widgets – HTML ইনপুট এলিমেন্ট নির্ধারণ করে (TextInput, Textarea, Select, ইত্যাদি)
• 📋 Labels & Help Texts – ফর্মের লেবেল ও সাহায্য টেক্সট
• ✅ clean_<field>() – ফিল্ড-লেভেল ভ্যালিডেশন
• 🔄 clean() – ফর্ম-লেভেল ভ্যালিডেশন (একাধিক ফিল্ডের মধ্যে সম্পর্ক)
• ✅ is_valid() – সব ভ্যালিডেশন ট্রিগার করে
• 📊 cleaned_data – ভ্যালিডেটেড ডেটা
• 📝 Bound Form – ডেটাসহ ফর্ম (POST রিকোয়েস্ট)
• 📝 Unbound Form – ডেটা ছাড়া ফর্ম (GET রিকোয়েস্ট)
• 🧩 Inheritance – বেস ফর্ম থেকে ইনহেরিট করে কোড পুনঃব্যবহার
• 💼 Skillion-এ Form Class ব্যবহার: CreateCourseForm, UpdateCourseForm, ReviewForm

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ clean() মেথডে super() না কল করা – প্যারেন্টের clean() কল না করা। ✅ সমাধান: super().clean() কল করুন।

২. ❌ clean_<field>()-এ return না করা – ক্লিন ডেটা রিটার্ন না করা। ✅ সমাধান: ক্লিন ডেটা রিটার্ন করুন।

৩. ❌ required=True ভুলে যাওয়া – আবশ্যক ফিল্ডে required=False দেওয়া। ✅ সমাধান: সঠিক required মান দিন।

৪. ❌ is_valid() চেক না করা – ইনভ্যালিড ডেটা প্রসেস। ✅ সমাধান: সব সময় is_valid() চেক করুন।

५. ❌ widget attrs ভুলে যাওয়া – CSS ক্লাস বা প্লেসহোল্ডার না দেওয়া। ✅ সমাধান: attrs ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📋 Base Form তৈরি করুন – সাধারণ ফিল্ড ও ভ্যালিডেশন এক জায়গায় রাখতে।

```python
class BaseForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
```

२. ✅ clean_<field>() ব্যবহার করুন – ফিল্ড-লেভেল ভ্যালিডেশনের জন্য।

```python
def clean_email(self):
    email = self.cleaned_data.get('email')
    if not email.endswith('@gmail.com'):
        raise ValidationError('Only Gmail allowed')
    return email
```

३. 🔄 clean() ব্যবহার করুন – ফর্ম-লেভেল ভ্যালিডেশনের জন্য।

```python
def clean(self):
    password = self.cleaned_data.get('password')
    confirm = self.cleaned_data.get('confirm')
    if password != confirm:
        raise ValidationError('Passwords do not match')
    return self.cleaned_data
```

४. 🖍️ Widgets কাস্টমাইজ করুন – CSS ক্লাস ও প্লেসহোল্ডার যোগ করতে।

```python
widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Enter title'})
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

৪. 🧩 Base Form তৈরি করুন এবং তা থেকে ContactForm ও FeedbackForm ইনহেরিট করুন।

```python
class BaseForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()

class ContactForm(BaseForm):
    message = forms.CharField(widget=forms.Textarea)

class FeedbackForm(BaseForm):
    rating = forms.IntegerField(min_value=1, max_value=5)
```

───────────

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: 📝 যোগাযোগ ফর্ম (Contact Form)

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(
        max_length=100,
        required=True,
        label="Your Name",
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'John Doe'})
    )
    email = forms.EmailField(
        required=True,
        label="Email Address",
        widget=forms.EmailInput(attrs={'class': 'form-control', 'placeholder': 'john@example.com'})
    )
    subject = forms.CharField(
        max_length=200,
        required=False,
        label="Subject",
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Subject'})
    )
    message = forms.CharField(
        required=True,
        label="Message",
        widget=forms.Textarea(attrs={'class': 'form-control', 'rows': 5, 'placeholder': 'Your message...'})
    )
    
    def clean_email(self):
        email = self.cleaned_data.get('email')
        if not email.endswith('@gmail.com'):
            raise forms.ValidationError('Only Gmail addresses are allowed.')
        return email
    
    def clean(self):
        cleaned_data = super().clean()
        subject = cleaned_data.get('subject')
        message = cleaned_data.get('message')
        if subject and message and subject in message:
            raise forms.ValidationError('Subject should not be in message.')
        return cleaned_data

# views.py
def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # ডেটা প্রসেস
            name = form.cleaned_data['name']
            email = form.cleaned_data['email']
            subject = form.cleaned_data.get('subject', 'No Subject')
            message = form.cleaned_data['message']
            # ইমেইল পাঠান বা ডেটা সেভ করুন
            return render(request, 'success.html', {'name': name})
    else:
        form = ContactForm()
    return render(request, 'contact.html', {'form': form})
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔍 Form Class কী এবং কীভাবে তৈরি করবেন?

উত্তর: Form Class হলো forms.Form থেকে ইনহেরিট করা একটি Python ক্লাস যা ফর্মের ফিল্ড ও ভ্যালিডেশন সংজ্ঞায়িত করে। class MyForm(forms.Form): দিয়ে তৈরি করা হয়।

---

প্রশ্ন ২: ✅ clean_<field>() এবং clean() মেথডের মধ্যে পার্থক্য কী?

উত্তর: clean_<field>() একটি নির্দিষ্ট ফিল্ডের জন্য ভ্যালিডেশন করে। clean() ফর্ম-লেভেল ভ্যালিডেশন করে, যা একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক করে।

---

প্রশ্ন ৩: 📊 cleaned_data এবং data-এর মধ্যে পার্থক্য কী?

উত্তর: cleaned_data ভ্যালিডেটেড ডেটা ধারণ করে (শুধু ভ্যালিড ফিল্ড)। data raw ডেটা ধারণ করে (ভ্যালিডেটেড নয়)।

---

প্রশ্ন ৪: 📝 Bound এবং Unbound Form-এর মধ্যে পার্থক্য কী?

উত্তর: Bound Form ডেটাসহ তৈরি হয় (যেমন Form(request.POST)), is_valid() চালানো যায়। Unbound Form ডেটা ছাড়া তৈরি হয় (যেমন Form()), is_valid() চালানো যায় না।

---

প্রশ্ন ৫: 🧩 Form Class-এ Inheritance কীভাবে কাজ করে?

উত্তর: একটি বেস Form Class থেকে অন্য Form Class ইনহেরিট করতে পারে। চাইল্ড ক্লাস প্যারেন্টের সব ফিল্ড ও মেথড পায় এবং নতুন ফিল্ড/মেথড যোগ করতে পারে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০২ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০৩-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই