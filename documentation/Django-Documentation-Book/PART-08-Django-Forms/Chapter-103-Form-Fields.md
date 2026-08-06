━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৩: Form Fields
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Form Class সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর সবচেয়ে গুরুত্বপূর্ণ উপাদান—Form Fields—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। Form Fields হলো ফর্মের বিল্ডিং ব্লক। প্রতিটি ফিল্ড একটি নির্দিষ্ট ধরণের ডেটা প্রতিনিধিত্ব করে এবং তার নিজস্ব ভ্যালিডেশন, উইজেট, এবং আচরণ ধারণ করে। এই অধ্যায়ে আমরা Django-র সব Form Fields-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Form Fields কী এবং কেন এটি অপরিহার্য
• 📋 সব ধরণের Form Fields-এর বিস্তারিত ব্যাখ্যা
• ⚙️ প্রতিটি Field-এর প্যারামিটার ও তাদের ব্যবহার
• 🖍️ Field-এর সাথে Widget-এর সম্পর্ক
• ✅ Field-এর বিল্ট-ইন ভ্যালিডেশন
• 🔄 Field-এর Inheritance ও কাস্টমাইজেশন
• 📊 Field-এর Common Attributes (required, label, initial, help_text, error_messages)
• 🧩 কাস্টম Field তৈরি করা
• ⚠️ Form Fields-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Form Fields-এর ব্যবহারিক প্রয়োগ

───────────

১০৩.১ Form Fields-এর পরিচয়

১০৩.১.১ 🔍 Form Fields কী?

Form Fields হলো Django Form-এর মৌলিক উপাদান যা ফর্মের প্রতিটি ইনপুট এলিমেন্টকে প্রতিনিধিত্ব করে। প্রতিটি ফিল্ড একটি নির্দিষ্ট ডেটা টাইপ (যেমন টেক্সট, ইমেইল, সংখ্যা, তারিখ) ধারণ করে এবং তার নিজস্ব ভ্যালিডেশন লজিক, উইজেট, এবং আচরণ সংজ্ঞায়িত করে।

সহজ ভাষায়: Form Fields হলো ফর্মের "ইনপুট বক্স" —প্রতিটি ফিল্ড একটি নির্দিষ্ট ধরণের ডেটা গ্রহণ করে এবং তা ভ্যালিডেট করে।

---

১০৩.১.२ 🎯 Form Fields-এর গুরুত্ব

Form Fields-এর গুরুত্ব অপরিসীম, কারণ:

১. 📋 ডেটা টাইপ নির্ধারণ করে – কী ধরণের ডেটা গ্রহণ করবে তা নির্ধারণ করে
२. ✅ ভ্যালিডেশন প্রদান করে – বিল্ট-ইন ভ্যালিডেশন
३. 🖍️ রেন্ডারিং কন্ট্রোল করে – HTML ইনপুট এলিমেন্ট নির্ধারণ করে
४. 🔄 ডেটা ক্লিনিং করে – ডেটা প্রসেস করে
५. 📊 এরর মেসেজ প্রদান করে – কাস্টমাইজেবল এরর মেসেজ

---

১০৩.१.३ 📊 Field-এর কাঠামো

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Form Field                                   │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Field Type                                 │  │
│  │  • CharField, EmailField, IntegerField, etc.                 │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Parameters                                 │  │
│  │  • required, max_length, min_length, max_value, min_value    │  │
│  │  • label, help_text, initial, disabled                       │  │
│  │  • widget, validators, error_messages                        │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Validation                                 │  │
│  │  • Built-in validation (type checking, range checking)       │  │
│  │  • Custom validation (clean_<field>())                       │  │
│  │  • Validators (custom validator functions)                   │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Widget                                     │  │
│  │  • TextInput, EmailInput, Textarea, Select, etc.             │  │
│  │  • attrs (class, placeholder, etc.)                          │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

১০৩.২ টেক্সট ও ক্যারেক্টার ফিল্ডসমূহ

১০৩.২.१ 📝 CharField

CharField হলো সবচেয়ে বেশি ব্যবহৃত ফিল্ড। এটি ছোট থেকে মাঝারি টেক্সট ডেটা সংরক্ষণ করে।

```python
from django import forms

class ProfileForm(forms.Form):
    # 📝 Basic CharField
    name = forms.CharField()
    
    # 📝 CharField with max_length
    username = forms.CharField(max_length=150)
    
    # 📝 CharField with min_length
    password = forms.CharField(min_length=8, max_length=20)
    
    # 📝 CharField with strip (ট্রিম করা হবে)
    bio = forms.CharField(strip=True, required=False)
    
    # 📝 CharField with empty_value (খালি হলে ডিফল্ট)
    nickname = forms.CharField(empty_value='Anonymous')
    
    # 📝 CharField with widget
    comment = forms.CharField(
        widget=forms.Textarea,
        max_length=500,
        help_text='Maximum 500 characters'
    )
```

───────────

📖 CharField-এর প্যারামিটারসমূহ:

───────────────────────────────────────────────────────────────────────

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
max_length int None সর্বোচ্চ অক্ষর সংখ্যা
min_length int None সর্বনিম্ন অক্ষর সংখ্যা
strip bool True ইনপুটের শুরু-শেষের স্পেস ট্রিম করবে কিনা
empty_value str '' ফিল্ড খালি থাকলে এই মান ব্যবহার করবে
required bool True ফিল্ডটি আবশ্যক কিনা
label str None ফিল্ডের লেবেল
initial str None ডিফল্ট মান
help_text str None সাহায্য টেক্সট
widget Widget TextInput HTML উইজেট
validators list [] কাস্টম ভ্যালিডেটর
error_messages dict {} কাস্টম এরর মেসেজ
disabled bool False ডিজেবল কিনা

───────────

📝 CharField-এর উদাহরণ:

```python
class UserForm(forms.Form):
    username = forms.CharField(
        max_length=150,
        min_length=3,
        required=True,
        label="Username",
        help_text="Choose a unique username (3-150 characters)",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Enter username'
        }),
        error_messages={
            'required': 'Username is required.',
            'max_length': 'Username cannot exceed 150 characters.',
            'min_length': 'Username must be at least 3 characters.',
        }
    )
```

───────────

১০৩.২.२ 📧 EmailField

EmailField ইমেইল অ্যাড্রেস ভ্যালিডেট করে এবং স্ট্যান্ডার্ড ইমেইল ফরম্যাট চেক করে।

```python
class ContactForm(forms.Form):
    # 📧 Basic EmailField
    email = forms.EmailField()
    
    # 📧 EmailField with custom validation
    work_email = forms.EmailField(
        required=True,
        label="Work Email",
        help_text="Enter your work email address",
        widget=forms.EmailInput(attrs={
            'class': 'form-control',
            'placeholder': 'john@company.com'
        }),
        error_messages={
            'invalid': 'Please enter a valid email address.',
            'required': 'Email is required.',
        }
    )
```

───────────

📖 EmailField-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
max_length int None সর্বোচ্চ অক্ষর সংখ্যা
min_length int None সর্বনিম্ন অক্ষর সংখ্যা
required bool True আবশ্যক কিনা
label str None লেবেল
initial str None ডিফল্ট মান
help_text str None সাহায্য টেক্সট
widget Widget EmailInput HTML উইজেট
validators list [] কাস্টম ভ্যালিডেটর
error_messages dict {} কাস্টম এরর মেসেজ

───────────

১০৩.২.३ 🔗 URLField

URLField URL অ্যাড্রেস ভ্যালিডেট করে এবং সঠিক URL ফরম্যাট চেক করে।

```python
class LinkForm(forms.Form):
    # 🔗 Basic URLField
    website = forms.URLField()
    
    # 🔗 URLField with custom validation
    portfolio = forms.URLField(
        required=False,
        label="Portfolio URL",
        help_text="Enter your portfolio URL (optional)",
        widget=forms.URLInput(attrs={
            'class': 'form-control',
            'placeholder': 'https://example.com'
        }),
        error_messages={
            'invalid': 'Please enter a valid URL (e.g., https://example.com)',
        }
    )
```

───────────

১০৩.২.৪ 🔑 SlugField

SlugField URL-ফ্রেন্ডলি স্লাগ (শুধু অক্ষর, সংখ্যা, হাইফেন, আন্ডারস্কোর) ভ্যালিডেট করে।

```python
class PostForm(forms.Form):
    # 🔑 Basic SlugField
    slug = forms.SlugField()
    
    # 🔑 SlugField with custom validation
    post_slug = forms.SlugField(
        required=True,
        label="Post Slug",
        help_text="URL-friendly slug (letters, numbers, hyphens, underscores)",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'my-awesome-post'
        }),
        error_messages={
            'invalid': 'Slug can only contain letters, numbers, hyphens, and underscores.',
        }
    )
```

───────────

১০৩.২.৫ 🔤 RegexField

RegexField রেগুলার এক্সপ্রেশন ব্যবহার করে টেক্সট ভ্যালিডেট করে।

```python
class ValidationForm(forms.Form):
    # 🔤 Phone number validation
    phone = forms.RegexField(
        regex=r'^\+?1?\d{9,15}$',
        required=True,
        label="Phone Number",
        help_text="Enter a valid phone number (e.g., +1234567890)",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '+1234567890'
        }),
        error_messages={
            'invalid': 'Please enter a valid phone number.',
        }
    )
    
    # 🔤 US ZIP code validation
    zip_code = forms.RegexField(
        regex=r'^\d{5}(?:-\d{4})?$',
        required=False,
        label="ZIP Code",
        help_text="Enter a valid US ZIP code (e.g., 12345 or 12345-6789)",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '12345'
        })
    )
```

───────────

১০৩.২.৬ 📝 UUIDField

UUIDField ইউনিভার্সাল ইউনিক আইডেন্টিফায়ার (UUID) ভ্যালিডেট করে।

```python
import uuid

class TokenForm(forms.Form):
    # 📝 Basic UUIDField
    token = forms.UUIDField()
    
    # 📝 UUIDField with custom validation
    transaction_id = forms.UUIDField(
        required=True,
        label="Transaction ID",
        help_text="Enter the transaction UUID",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '123e4567-e89b-12d3-a456-426614174000'
        }),
        error_messages={
            'invalid': 'Please enter a valid UUID.',
        }
    )
```

───────────

১০৩.৩ সংখ্যাসূচক ফিল্ডসমূহ

১০৩.৩.१ 🔢 IntegerField

IntegerField পূর্ণসংখ্যা (integer) ডেটা ভ্যালিডেট করে।

```python
class AgeForm(forms.Form):
    # 🔢 Basic IntegerField
    age = forms.IntegerField()
    
    # 🔢 IntegerField with range validation
    age = forms.IntegerField(
        min_value=1,
        max_value=120,
        required=True,
        label="Age",
        help_text="Enter your age (1-120)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'placeholder': '25'
        }),
        error_messages={
            'required': 'Age is required.',
            'min_value': 'Age must be at least 1.',
            'max_value': 'Age cannot exceed 120.',
            'invalid': 'Please enter a valid number.',
        }
    )
    
    # 🔢 IntegerField with step (HTML5)
    quantity = forms.IntegerField(
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '1',
            'min': '0'
        })
    )
```

───────────

📖 IntegerField-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
max_value int None সর্বোচ্চ মান
min_value int None সর্বনিম্ন মান
required bool True আবশ্যক কিনা
label str None লেবেল
initial int None ডিফল্ট মান
help_text str None সাহায্য টেক্সট
widget Widget NumberInput HTML উইজেট
validators list [] কাস্টম ভ্যালিডেটর
error_messages dict {} কাস্টম এরর মেসেজ

───────────

১০৩.৩.२ 💰 DecimalField

DecimalField দশমিক সংখ্যা (decimal) ডেটা ভ্যালিডেট করে।

```python
class PriceForm(forms.Form):
    # 💰 Basic DecimalField
    price = forms.DecimalField()
    
    # 💰 DecimalField with precision
    price = forms.DecimalField(
        max_digits=10,
        decimal_places=2,
        required=True,
        label="Price ($)",
        help_text="Enter the price (up to 10 digits, 2 decimal places)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.01',
            'placeholder': '99.99'
        }),
        error_messages={
            'required': 'Price is required.',
            'invalid': 'Please enter a valid price.',
            'max_digits': 'Price cannot exceed 10 digits.',
            'decimal_places': 'Price can have at most 2 decimal places.',
        }
    )
    
    # 💰 DecimalField with min/max
    discount = forms.DecimalField(
        max_digits=5,
        decimal_places=2,
        min_value=0,
        max_value=100,
        required=False,
        label="Discount (%)",
        help_text="Enter discount percentage (0-100)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.01',
            'placeholder': '10.00'
        })
    )
```

───────────

📖 DecimalField-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
max_digits int None মোট ডিজিট সংখ্যা
decimal_places int None দশমিকের পর ডিজিট সংখ্যা
max_value Decimal None সর্বোচ্চ মান
min_value Decimal None সর্বনিম্ন মান
required bool True আবশ্যক কিনা
label str None লেবেল
initial Decimal None ডিফল্ট মান
widget Widget NumberInput HTML উইজেট

───────────

১০৩.৩.३ 📊 FloatField

FloatField ফ্লোটিং পয়েন্ট সংখ্যা ভ্যালিডেট করে।

```python
class MeasurementForm(forms.Form):
    # 📊 Basic FloatField
    temperature = forms.FloatField()
    
    # 📊 FloatField with range
    temperature = forms.FloatField(
        min_value=-100,
        max_value=100,
        required=True,
        label="Temperature (°C)",
        help_text="Enter temperature in Celsius (-100 to 100)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.1',
            'placeholder': '25.5'
        })
    )
```

───────────

১০৩.৪ বুলিয়ান ফিল্ডসমূহ

১০৩.৪.१ ✅ BooleanField

BooleanField চেকবক্স বা টগল সুইচের জন্য ব্যবহৃত হয়।

```python
class TermsForm(forms.Form):
    # ✅ Basic BooleanField
    agree = forms.BooleanField()
    
    # ✅ BooleanField with custom label
    agree = forms.BooleanField(
        required=True,
        label="I agree to the Terms and Conditions",
        help_text="You must agree to continue",
        widget=forms.CheckboxInput(attrs={
            'class': 'form-check-input'
        }),
        error_messages={
            'required': 'You must agree to the terms.',
        }
    )
    
    # ✅ BooleanField with initial value
    newsletter = forms.BooleanField(
        required=False,
        label="Subscribe to newsletter",
        initial=True,
        widget=forms.CheckboxInput(attrs={
            'class': 'form-check-input'
        })
    )
```

───────────

📖 BooleanField-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
required bool True আবশ্যক কিনা (True হলে টিক দিতে হবে)
label str None লেবেল
initial bool None ডিফল্ট মান
help_text str None সাহায্য টেক্সট
widget Widget CheckboxInput HTML উইজেট
error_messages dict {} কাস্টম এরর মেসেজ

───────────

১০৩.৪.२ 🔄 NullBooleanField

NullBooleanField তিনটি মান সমর্থন করে: True, False, None (অজানা)।

```python
class SurveyForm(forms.Form):
    # 🔄 Basic NullBooleanField
    interested = forms.NullBooleanField()
    
    # 🔄 NullBooleanField with custom label
    interested = forms.NullBooleanField(
        required=False,
        label="Are you interested in our services?",
        help_text="Select Yes, No, or Unknown",
        widget=forms.NullBooleanSelect(attrs={
            'class': 'form-select'
        })
    )
```

───────────

১০৩.৫ তারিখ ও সময় ফিল্ডসমূহ

১০৩.৫.१ 📅 DateField

DateField তারিখ ডেটা ভ্যালিডেট করে (YYYY-MM-DD ফরম্যাট)।

```python
class BirthdayForm(forms.Form):
    # 📅 Basic DateField
    birth_date = forms.DateField()
    
    # 📅 DateField with widget
    birth_date = forms.DateField(
        required=True,
        label="Birth Date",
        help_text="Enter your birth date",
        widget=forms.DateInput(attrs={
            'class': 'form-control',
            'type': 'date',
            'placeholder': 'YYYY-MM-DD'
        }),
        error_messages={
            'required': 'Birth date is required.',
            'invalid': 'Please enter a valid date (YYYY-MM-DD).',
        }
    )
    
    # 📅 DateField with custom input format
    event_date = forms.DateField(
        required=True,
        label="Event Date",
        input_formats=['%d/%m/%Y', '%Y-%m-%d'],
        widget=forms.DateInput(attrs={
            'class': 'form-control',
            'placeholder': 'DD/MM/YYYY'
        })
    )
```

───────────

১০৩.৫.२ ⏰ DateTimeField

DateTimeField তারিখ ও সময় ডেটা ভ্যালিডেট করে।

```python
class AppointmentForm(forms.Form):
    # ⏰ Basic DateTimeField
    appointment = forms.DateTimeField()
    
    # ⏰ DateTimeField with widget
    appointment = forms.DateTimeField(
        required=True,
        label="Appointment Date & Time",
        help_text="Select your appointment date and time",
        widget=forms.DateTimeInput(attrs={
            'class': 'form-control',
            'type': 'datetime-local'
        }),
        error_messages={
            'required': 'Appointment date and time is required.',
            'invalid': 'Please enter a valid date and time.',
        }
    )
    
    # ⏰ DateTimeField with custom input formats
    meeting = forms.DateTimeField(
        required=True,
        label="Meeting Time",
        input_formats=['%Y-%m-%d %H:%M', '%d/%m/%Y %H:%M', '%Y-%m-%dT%H:%M'],
        widget=forms.DateTimeInput(attrs={
            'class': 'form-control',
            'placeholder': 'YYYY-MM-DD HH:MM'
        })
    )
```

───────────

১০৩.৫.३ 🕐 TimeField

TimeField শুধু সময় ডেটা ভ্যালিডেট করে (HH:MM:SS ফরম্যাট)।

```python
class TimeForm(forms.Form):
    # 🕐 Basic TimeField
    start_time = forms.TimeField()
    
    # 🕐 TimeField with widget
    start_time = forms.TimeField(
        required=True,
        label="Start Time",
        help_text="Enter the start time",
        widget=forms.TimeInput(attrs={
            'class': 'form-control',
            'type': 'time'
        }),
        error_messages={
            'required': 'Start time is required.',
            'invalid': 'Please enter a valid time (HH:MM:SS).',
        }
    )
    
    # 🕐 TimeField with custom input formats
    end_time = forms.TimeField(
        required=False,
        label="End Time",
        input_formats=['%H:%M', '%I:%M %p'],
        widget=forms.TimeInput(attrs={
            'class': 'form-control',
            'placeholder': 'HH:MM'
        })
    )
```

───────────

১০৩.৫.४ ⏱️ DurationField

DurationField সময়ের ব্যবধান (duration) ভ্যালিডেট করে।

```python
class DurationForm(forms.Form):
    # ⏱️ Basic DurationField
    duration = forms.DurationField()
    
    # ⏱️ DurationField with help text
    duration = forms.DurationField(
        required=True,
        label="Duration",
        help_text="Enter duration in seconds or as timedelta (e.g., '1 day 2 hours')",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '3600'
        })
    )
```

───────────

১০৩.৬ পছন্দ ও নির্বাচন ফিল্ডসমূহ

১০৩.৬.१ 🏷️ ChoiceField

ChoiceField ড্রপডাউন বা রেডিও বাটন থেকে একটি মান নির্বাচনের জন্য।

```python
class SelectionForm(forms.Form):
    # 🏷️ Basic ChoiceField
    gender = forms.ChoiceField(choices=[('M', 'Male'), ('F', 'Female')])
    
    # 🏷️ ChoiceField with choices
    GENDER_CHOICES = [
        ('', 'Select Gender'),
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
        ('N', 'Prefer not to say'),
    ]
    gender = forms.ChoiceField(
        choices=GENDER_CHOICES,
        required=True,
        label="Gender",
        help_text="Select your gender",
        widget=forms.Select(attrs={
            'class': 'form-select'
        }),
        error_messages={
            'required': 'Please select your gender.',
        }
    )
    
    # 🏷️ ChoiceField with dynamic choices
    COUNTRY_CHOICES = [
        ('US', 'United States'),
        ('UK', 'United Kingdom'),
        ('BD', 'Bangladesh'),
        ('IN', 'India'),
        ('CA', 'Canada'),
    ]
    country = forms.ChoiceField(
        choices=COUNTRY_CHOICES,
        required=True,
        label="Country",
        widget=forms.Select(attrs={'class': 'form-select'})
    )
    
    # 🏷️ ChoiceField with RadioSelect widget
    payment_method = forms.ChoiceField(
        choices=[
            ('card', 'Credit/Debit Card'),
            ('paypal', 'PayPal'),
            ('bank', 'Bank Transfer'),
        ],
        required=True,
        label="Payment Method",
        widget=forms.RadioSelect(attrs={'class': 'form-check-input'})
    )
```

───────────

📖 ChoiceField-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
choices list/tuple [] পছন্দের তালিকা
required bool True আবশ্যক কিনা
label str None লেবেল
initial str None ডিফল্ট মান
help_text str None সাহায্য টেক্সট
widget Widget Select HTML উইজেট
error_messages dict {} কাস্টম এরর মেসেজ

───────────

১০৩.৬.२ ☑️ MultipleChoiceField

MultipleChoiceField একাধিক মান নির্বাচনের জন্য (চেকবক্স বা মাল্টি-সিলেক্ট)।

```python
class InterestsForm(forms.Form):
    # ☑️ Basic MultipleChoiceField
    interests = forms.MultipleChoiceField(
        choices=[
            ('coding', 'Coding'),
            ('reading', 'Reading'),
            ('gaming', 'Gaming'),
            ('sports', 'Sports'),
            ('music', 'Music'),
        ],
        required=False,
        label="Interests",
        help_text="Select your interests (you can select multiple)",
        widget=forms.CheckboxSelectMultiple(attrs={'class': 'form-check-input'})
    )
    
    # ☑️ MultipleChoiceField with SelectMultiple widget
    languages = forms.MultipleChoiceField(
        choices=[
            ('python', 'Python'),
            ('javascript', 'JavaScript'),
            ('java', 'Java'),
            ('csharp', 'C#'),
            ('php', 'PHP'),
        ],
        required=True,
        label="Programming Languages",
        help_text="Select languages you know",
        widget=forms.SelectMultiple(attrs={
            'class': 'form-select',
            'size': '5'
        })
    )
```

───────────

১০৩.৬.३ 🗂️ TypedChoiceField

TypedChoiceField ChoiceField-এর মতো, কিন্তু ভ্যালুকে নির্দিষ্ট টাইপে রূপান্তর করে।

```python
class TypedChoiceForm(forms.Form):
    # 🗂️ Basic TypedChoiceField
    age_range = forms.TypedChoiceField(
        choices=[
            ('1', 'Under 18'),
            ('2', '18-30'),
            ('3', '31-50'),
            ('4', 'Over 50'),
        ],
        coerce=int,  # ভ্যালুকে integer-এ রূপান্তর
        required=True,
        label="Age Range",
        widget=forms.Select(attrs={'class': 'form-select'})
    )
    
    # 🗂️ TypedChoiceField with empty_value
    status = forms.TypedChoiceField(
        choices=[
            ('', 'Select Status'),
            ('active', 'Active'),
            ('inactive', 'Inactive'),
            ('pending', 'Pending'),
        ],
        coerce=str,
        empty_value='',
        required=False,
        label="Status",
        widget=forms.Select(attrs={'class': 'form-select'})
    )
```

───────────

১০৩.৬.४ 🗂️ TypedMultipleChoiceField

TypedMultipleChoiceField MultipleChoiceField-এর মতো, কিন্তু ভ্যালুগুলোকে নির্দিষ্ট টাইপে রূপান্তর করে।

```python
class TypedMultipleForm(forms.Form):
    # 🗂️ Basic TypedMultipleChoiceField
    categories = forms.TypedMultipleChoiceField(
        choices=[
            (1, 'Technology'),
            (2, 'Science'),
            (3, 'Arts'),
            (4, 'Sports'),
        ],
        coerce=int,  # ভ্যালুগুলোকে integer-এ রূপান্তর
        required=True,
        label="Categories",
        widget=forms.CheckboxSelectMultiple(attrs={'class': 'form-check-input'})
    )
```

───────────

১০৩.৭ ফাইল আপলোড ফিল্ডসমূহ

১০৩.৭.१ 📂 FileField

FileField যেকোনো ধরনের ফাইল আপলোডের জন্য ব্যবহৃত হয়।

```python
class FileUploadForm(forms.Form):
    # 📂 Basic FileField
    file = forms.FileField()
    
    # 📂 FileField with validation
    file = forms.FileField(
        required=True,
        label="Upload File",
        help_text="Upload a file (max 5MB)",
        widget=forms.FileInput(attrs={
            'class': 'form-control'
        }),
        error_messages={
            'required': 'Please select a file.',
            'invalid': 'Invalid file.',
        }
    )
    
    # 📂 FileField with custom validation (in clean method)
    document = forms.FileField(
        required=True,
        label="Document",
        help_text="Upload a PDF or Word document",
        widget=forms.FileInput(attrs={
            'class': 'form-control',
            'accept': '.pdf,.doc,.docx'
        })
    )
    
    def clean_document(self):
        """✅ Validate file size and type."""
        file = self.cleaned_data.get('document')
        if file:
            # 1️⃣ File size validation (max 5MB)
            if file.size > 5 * 1024 * 1024:
                raise forms.ValidationError('File size cannot exceed 5MB.')
            
            # 2️⃣ File type validation
            import os
            ext = os.path.splitext(file.name)[1].lower()
            allowed_extensions = ['.pdf', '.doc', '.docx']
            if ext not in allowed_extensions:
                raise forms.ValidationError(
                    f'Only {", ".join(allowed_extensions)} files are allowed.'
                )
        return file
```

───────────

📖 FileField-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
required bool True আবশ্যক কিনা
label str None লেবেল
help_text str None সাহায্য টেক্সট
widget Widget FileInput HTML উইজেট
max_length int None ফাইলের নামের সর্বোচ্চ দৈর্ঘ্য
allow_empty_file bool False খালি ফাইল অনুমোদিত কিনা
error_messages dict {} কাস্টম এরর মেসেজ

───────────

১০৩.৭.२ 🖼️ ImageField

ImageField শুধু ইমেজ ফাইল আপলোডের জন্য ব্যবহৃত হয় (Pillow ইনস্টল থাকতে হবে)।

```python
class ImageUploadForm(forms.Form):
    # 🖼️ Basic ImageField
    image = forms.ImageField()
    
    # 🖼️ ImageField with validation
    image = forms.ImageField(
        required=True,
        label="Upload Image",
        help_text="Upload a JPG, PNG, or GIF image (max 2MB)",
        widget=forms.FileInput(attrs={
            'class': 'form-control',
            'accept': 'image/*'
        }),
        error_messages={
            'required': 'Please select an image.',
            'invalid': 'Please upload a valid image file.',
            'invalid_image': 'The file is not a valid image.',
        }
    )
    
    # 🖼️ ImageField with custom validation
    def clean_image(self):
        """✅ Validate image size and dimensions."""
        image = self.cleaned_data.get('image')
        if image:
            # 1️⃣ File size validation (max 2MB)
            if image.size > 2 * 1024 * 1024:
                raise forms.ValidationError('Image size cannot exceed 2MB.')
            
            # 2️⃣ Image dimensions validation
            from PIL import Image
            try:
                img = Image.open(image)
                width, height = img.size
                if width < 200 or height < 200:
                    raise forms.ValidationError(
                        'Image dimensions must be at least 200x200 pixels.'
                    )
                if width > 2000 or height > 2000:
                    raise forms.ValidationError(
                        'Image dimensions cannot exceed 2000x2000 pixels.'
                    )
            except Exception:
                raise forms.ValidationError('Invalid image file.')
        return image
```

───────────

১০৩.৮ কাস্টম ফিল্ড তৈরি করা

১০৩.৮.१ 🧩 কাস্টম Field তৈরি

```python
from django import forms
from django.core.exceptions import ValidationError

class PhoneNumberField(forms.CharField):
    """
    📞 Custom field for phone number validation.
    """
    def __init__(self, *args, **kwargs):
        self.country_code = kwargs.pop('country_code', None)
        super().__init__(*args, **kwargs)
    
    def clean(self, value):
        """
        ✅ Validate phone number format.
        """
        # 1️⃣ প্যারেন্টের clean() কল
        value = super().clean(value)
        
        if value:
            # 2️⃣ শুধু ডিজিট এবং + রাখি
            import re
            cleaned = re.sub(r'[^0-9+]', '', value)
            
            # 3️⃣ ভ্যালিডেশন
            if self.country_code:
                if not cleaned.startswith(self.country_code):
                    raise ValidationError(
                        f'Phone number must start with {self.country_code}'
                    )
            
            if len(cleaned) < 10:
                raise ValidationError('Phone number must be at least 10 digits.')
            
            if len(cleaned) > 15:
                raise ValidationError('Phone number cannot exceed 15 digits.')
        
        return cleaned

class USZipCodeField(forms.RegexField):
    """
    📮 Custom field for US ZIP code validation.
    """
    def __init__(self, *args, **kwargs):
        kwargs.setdefault('regex', r'^\d{5}(?:-\d{4})?$')
        kwargs.setdefault('error_messages', {
            'invalid': 'Enter a valid US ZIP code (e.g., 12345 or 12345-6789)'
        })
        super().__init__(*args, **kwargs)

class CreditCardField(forms.CharField):
    """
    💳 Custom field for credit card validation.
    """
    def clean(self, value):
        """
        ✅ Validate credit card number using Luhn algorithm.
        """
        value = super().clean(value)
        
        if value:
            # 1️⃣ স্পেস ও ড্যাশ বাদ
            import re
            card_number = re.sub(r'[\s-]', '', value)
            
            # 2️⃣ শুধু ডিজিট আছে কিনা
            if not card_number.isdigit():
                raise ValidationError('Credit card number must contain only digits.')
            
            # 3️⃣ Luhn algorithm
            def luhn_checksum(card_number):
                def digits_of(n):
                    return [int(d) for d in str(n)]
                digits = digits_of(card_number)
                odd_digits = digits[-1::-2]
                even_digits = digits[-2::-2]
                checksum = sum(odd_digits)
                for d in even_digits:
                    checksum += sum(digits_of(d * 2))
                return checksum % 10
            
            if luhn_checksum(card_number) != 0:
                raise ValidationError('Invalid credit card number.')
            
            # 4️⃣ কার্ড টাইপ চেক (ঐচ্ছিক)
            if len(card_number) < 13 or len(card_number) > 19:
                raise ValidationError('Credit card number must be 13-19 digits.')
        
        return card_number

# forms.py-তে ব্যবহার
class PaymentForm(forms.Form):
    phone = PhoneNumberField(
        country_code='+88',
        required=True,
        label="Phone Number",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '+8801712345678'
        })
    )
    
    zip_code = USZipCodeField(
        required=False,
        label="ZIP Code",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '12345'
        })
    )
    
    card_number = CreditCardField(
        required=True,
        label="Credit Card Number",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '1234 5678 9012 3456'
        })
    )
```

───────────

১০৩.৯ Skillion প্রজেক্টে Form Fields-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Form Fields-এর ব্যবহার:

```python
# courses/forms.py
from django import forms
from django.core.exceptions import ValidationError

class CourseForm(forms.Form):
    # 📝 Text fields
    title = forms.CharField(
        max_length=200,
        required=True,
        label="Course Title",
        help_text="Enter a descriptive title (max 200 characters)",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'e.g., Python for Beginners'
        })
    )
    
    description = forms.CharField(
        required=True,
        label="Course Description",
        help_text="Provide a detailed description of the course",
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 5,
            'placeholder': 'Describe your course...'
        })
    )
    
    # 💰 Number field
    price = forms.DecimalField(
        max_digits=10,
        decimal_places=2,
        required=True,
        label="Price ($)",
        help_text="Set the course price (0 for free)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.01',
            'min': '0',
            'placeholder': '49.99'
        })
    )
    
    # 🏷️ Choice field (dynamic choices in __init__)
    category = forms.ChoiceField(
        required=True,
        label="Category",
        help_text="Select the course category",
        widget=forms.Select(attrs={'class': 'form-select'})
    )
    
    # 🖼️ Image field
    thumbnail = forms.ImageField(
        required=False,
        label="Course Thumbnail",
        help_text="Upload a thumbnail image (JPG, PNG, max 2MB)",
        widget=forms.FileInput(attrs={
            'class': 'form-control',
            'accept': 'image/*'
        })
    )
    
    # ✅ Boolean field
    is_published = forms.BooleanField(
        required=False,
        label="Publish Course",
        help_text="Publish the course immediately after creation",
        widget=forms.CheckboxInput(attrs={'class': 'form-check-input'})
    )
    
    # 📅 Date field
    start_date = forms.DateField(
        required=False,
        label="Start Date",
        help_text="When will the course start?",
        widget=forms.DateInput(attrs={
            'class': 'form-control',
            'type': 'date'
        })
    )
    
    def __init__(self, *args, **kwargs):
        """📌 Initialize form with dynamic category choices."""
        super().__init__(*args, **kwargs)
        from .models import Category
        self.fields['category'].choices = [
            ('', 'Select Category')
        ] + [(cat.id, cat.name) for cat in Category.objects.filter(is_active=True)]
    
    def clean_thumbnail(self):
        """✅ Validate thumbnail image."""
        image = self.cleaned_data.get('thumbnail')
        if image:
            # 1️⃣ File size validation (max 2MB)
            if image.size > 2 * 1024 * 1024:
                raise ValidationError('Image size cannot exceed 2MB.')
            
            # 2️⃣ Image type validation
            import os
            ext = os.path.splitext(image.name)[1].lower()
            if ext not in ['.jpg', '.jpeg', '.png', '.gif']:
                raise ValidationError('Only JPG, PNG, and GIF images are allowed.')
        return image
    
    def clean_price(self):
        """✅ Validate price."""
        price = self.cleaned_data.get('price')
        if price is not None and price < 0:
            raise ValidationError('Price cannot be negative.')
        return price

class EnrollmentForm(forms.Form):
    # 💳 Payment method choice
    payment_method = forms.ChoiceField(
        choices=[
            ('card', 'Credit/Debit Card'),
            ('paypal', 'PayPal'),
            ('bank', 'Bank Transfer'),
        ],
        required=True,
        label="Payment Method",
        help_text="Select your preferred payment method",
        widget=forms.RadioSelect(attrs={'class': 'form-check-input'})
    )
    
    # 💰 Amount field (read-only)
    amount = forms.DecimalField(
        max_digits=10,
        decimal_places=2,
        required=True,
        label="Amount ($)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'readonly': 'readonly'
        })
    )
    
    # 📝 Promo code field
    promo_code = forms.CharField(
        max_length=20,
        required=False,
        label="Promo Code",
        help_text="Enter a promo code if you have one",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'DISCOUNT10'
        })
    )
    
    # ✅ Terms agreement
    agree_terms = forms.BooleanField(
        required=True,
        label="I agree to the Terms and Conditions",
        help_text="You must agree to continue",
        widget=forms.CheckboxInput(attrs={'class': 'form-check-input'})
    )
    
    def clean_promo_code(self):
        """✅ Validate promo code."""
        promo_code = self.cleaned_data.get('promo_code')
        if promo_code:
            # ভ্যালিড promo code চেক
            valid_codes = ['DISCOUNT10', 'FREE30', 'SUMMER50']
            if promo_code.upper() not in valid_codes:
                raise ValidationError('Invalid promo code.')
        return promo_code

class ReviewForm(forms.Form):
    # ⭐ Rating field
    rating = forms.IntegerField(
        min_value=1,
        max_value=5,
        required=True,
        label="Rating",
        help_text="Rate the course from 1 (poor) to 5 (excellent)",
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'min': '1',
            'max': '5',
            'step': '1',
            'placeholder': '5'
        })
    )
    
    # 📝 Comment field
    comment = forms.CharField(
        required=True,
        label="Review Comment",
        help_text="Share your experience with the course (min 10 characters)",
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 4,
            'placeholder': 'Write your review here...'
        })
    )
    
    def clean_comment(self):
        """✅ Validate comment length."""
        comment = self.cleaned_data.get('comment')
        if comment:
            if len(comment) < 10:
                raise ValidationError('Comment must be at least 10 characters long.')
            if len(comment) > 1000:
                raise ValidationError('Comment cannot exceed 1000 characters.')
        return comment
```

───────────

📝 সারাংশ (Summary)

• 🎯 Form Fields হলো ফর্মের মৌলিক উপাদান, প্রতিটি ফিল্ড একটি নির্দিষ্ট ডেটা টাইপ প্রতিনিধিত্ব করে
• 📝 CharField – টেক্সট ডেটা (max_length, min_length)
• 📧 EmailField – ইমেইল অ্যাড্রেস ভ্যালিডেট করে
• 🔗 URLField – URL অ্যাড্রেস ভ্যালিডেট করে
• 🔑 SlugField – URL-ফ্রেন্ডলি স্লাগ ভ্যালিডেট করে
• 🔢 IntegerField – পূর্ণসংখ্যা (min_value, max_value)
• 💰 DecimalField – দশমিক সংখ্যা (max_digits, decimal_places)
• ✅ BooleanField – সত্য/মিথ্যা (চেকবক্স)
• 📅 DateField – তারিখ ডেটা
• ⏰ DateTimeField – তারিখ ও সময়
• 🏷️ ChoiceField – ড্রপডাউন নির্বাচন
• ☑️ MultipleChoiceField – একাধিক নির্বাচন
• 📂 FileField – ফাইল আপলোড
• 🖼️ ImageField – ইমেজ আপলোড
• 🧩 Custom Field – নিজস্ব ফিল্ড তৈরি

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ max_length/ min_length ভুলে যাওয়া – CharField-এ দৈর্ঘ্য নির্ধারণ না করা। ✅ সমাধান: max_length ব্যবহার করুন।

২. ❌ min_value/ max_value ভুলে যাওয়া – IntegerField-এ রেঞ্জ নির্ধারণ না করা। ✅ সমাধান: min_value/ max_value ব্যবহার করুন।

৩. ❌ FileField-এ size validation না করা – বড় ফাইল আপলোড হওয়া। ✅ সমাধান: clean() মেথডে size চেক করুন।

४. ❌ ImageField-এ Pillow ইনস্টল না করা – ইমেজ প্রসেসিং কাজ করে না। ✅ সমাধান: pip install Pillow করুন।

५. ❌ ChoiceField-এ choices না দেওয়া – ফিল্ড খালি থাকে। ✅ সমাধান: choices লিস্ট দিন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📝 CharField-এ max_length ব্যবহার করুন:

```python
username = forms.CharField(max_length=150)
```

२. 💰 DecimalField-এ max_digits ও decimal_places ব্যবহার করুন:

```python
price = forms.DecimalField(max_digits=10, decimal_places=2)
```

३. 🖼️ ImageField-এ size validation যোগ করুন:

```python
def clean_image(self):
    image = self.cleaned_data.get('image')
    if image and image.size > 2*1024*1024:
        raise ValidationError('Image too large')
    return image
```

४. 🏷️ ChoiceField-এ dynamic choices ব্যবহার করুন:

```python
def __init__(self, *args, **kwargs):
    super().__init__(*args, **kwargs)
    self.fields['category'].choices = get_category_choices()
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 📝 CharField এবং TextField-এর মধ্যে পার্থক্য কী?

উত্তর: CharField ছোট টেক্সটের জন্য (max_length প্রয়োজন), TextField বড় টেক্সটের জন্য (max_length নেই)।

---

প্রশ্ন ২: 💰 IntegerField এবং DecimalField-এর মধ্যে পার্থক্য কী?

উত্তর: IntegerField পূর্ণসংখ্যার জন্য, DecimalField দশমিক সংখ্যার জন্য (max_digits, decimal_places)।

---

প্রশ্ন ৩: 🖼️ ImageField ব্যবহার করতে কী ইনস্টল করতে হবে?

উত্তর: Pillow (PIL) লাইব্রেরি ইনস্টল করতে হবে: pip install Pillow।

---

প্রশ্ন ৪: 🧩 কাস্টম Field কীভাবে তৈরি করবেন?

উত্তর: forms.Field বা forms.CharField থেকে ইনহেরিট করে clean() মেথড ওভাররাইড করতে হবে।

---

প্রশ্ন ৫: 📂 FileField-এ ফাইল সাইজ কীভাবে চেক করবেন?

উত্তর: clean_<field>() মেথডে instance.size ব্যবহার করে চেক করতে হবে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৩ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০৪-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই