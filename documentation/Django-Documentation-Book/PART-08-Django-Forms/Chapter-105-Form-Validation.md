━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৫: Form Validation
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Form Widgets সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর সবচেয়ে গুরুত্বপূর্ণ ফিচার—Form Validation—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। Form Validation হলো ফর্ম ডেটা যাচাই করার প্রক্রিয়া, যা নিশ্চিত করে যে ইউজারের দেওয়া ডেটা সঠিক, সম্পূর্ণ, এবং নিরাপদ। এই অধ্যায়ে আমরা Django-র Form Validation-এর প্রতিটি দিক, প্রতিটি পদ্ধতি, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Form Validation কী এবং কেন এটি অপরিহার্য
• 🔄 Validation-এর সম্পূর্ণ Flow (Field → Form → Model)
• ✅ Field-level Validation (clean_<field>())
• 🔄 Form-level Validation (clean())
• 🛡️ Built-in Validators (MaxLengthValidator, MinLengthValidator, ইত্যাদি)
• 🧩 Custom Validators তৈরি করা
• 📊 Error Messages কাস্টমাইজ করা
• ⚠️ ValidationError রেইজ করা
• 🔗 Model Validation (clean() মেথড)
• ⚠️ Form Validation-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Form Validation-এর ব্যবহারিক প্রয়োগ

───────────

১০৫.১ Form Validation-এর পরিচয়

১০৫.১.১ 🔍 Form Validation কী?

Form Validation হলো Django-র একটি প্রক্রিয়া যা ফর্ম সাবমিটের সময় ইউজারের দেওয়া ডেটা যাচাই করে। এটি নিশ্চিত করে যে ডেটা সঠিক ফরম্যাটে আছে, প্রয়োজনীয় ফিল্ডগুলো পূর্ণ হয়েছে, এবং ডেটা নিরাপদ। Validation-এর মাধ্যমে আমরা:

· ডেটার টাইপ চেক করি (টেক্সট, সংখ্যা, ইমেইল, ইত্যাদি)
· ডেটার দৈর্ঘ্য চেক করি (max_length, min_length)
· ডেটার রেঞ্জ চেক করি (min_value, max_value)
· ডেটার ফরম্যাট চেক করি (রেগুলার এক্সপ্রেশন)
· ডেটার ইউনিকনেস চেক করি (ডেটাবেসে নেই কিনা)
· একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক করি

সহজ ভাষায়: Form Validation হলো ফর্ম ডেটার "কোয়ালিটি চেক" —ইউজার যা দিয়েছে তা সঠিক কিনা, তা যাচাই করা।

---

১০৫.১.२ 🎯 Form Validation কেন গুরুত্বপূর্ণ?

Form Validation-এর গুরুত্ব অপরিসীম, কারণ:

১. 🛡️ নিরাপত্তা – XSS, SQL Injection-এর মতো আক্রমণ প্রতিরোধ করে
२. ✅ ডেটা ইন্টিগ্রিটি – ডেটাবেসে সঠিক ডেটা সংরক্ষণ নিশ্চিত করে
३. 👤 ইউজার এক্সপেরিয়েন্স – তাৎক্ষণিক ফিডব্যাক দিয়ে ইউজারকে সাহায্য করে
४. 📊 ডেটা কোয়ালিটি – অসম্পূর্ণ বা ভুল ডেটা গ্রহণ করা বন্ধ করে
५. ⚙️ ব্যবসায়িক লজিক – ব্যবসায়িক নিয়মাবলী প্রয়োগ করে

---

১০৫.১.३ 🔄 Validation-এর সম্পূর্ণ Flow

```
1️⃣ **Field-level Validation** (clean_<field>())
   ├── প্রতিটি ফিল্ডের জন্য আলাদা মেথড
   ├── ফিল্ড-নির্দিষ্ট ভ্যালিডেশন
   └── ValidationError রেইজ করতে পারে
   ↓
2️⃣ **Form-level Validation** (clean())
   ├── সব ফিল্ডের মধ্যে সম্পর্ক চেক
   ├── ফর্ম-লেভেল ভ্যালিডেশন
   └── ValidationError রেইজ করতে পারে
   ↓
3️⃣ **Model Validation** (Model.clean())
   ├── মডেল-লেভেল ভ্যালিডেশন
   └── (শুধু ModelForm-এ)
   ↓
4️⃣ **ডেটা সেভ** (save())
   └── সব ভ্যালিডেশন পাস করলে ডেটা সেভ হয়
```

---

১০৫.২ Field-level Validation

১০৫.২.१ ✅ clean_<field>() মেথড

clean_<field>() মেথড একটি নির্দিষ্ট ফিল্ডের জন্য কাস্টম ভ্যালিডেশন যোগ করে। এই মেথডের নাম হতে হবে clean_ + ফিল্ডের নাম।

```python
from django import forms
from django.core.exceptions import ValidationError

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
        # 1️⃣ ফিল্ডের মান পাওয়া
        username = self.cleaned_data.get('username')
        
        # 2️⃣ ভ্যালিডেশন: শুধু alphanumeric এবং underscore
        if not username.replace('_', '').isalnum():
            raise ValidationError(
                'Username can only contain letters, numbers, and underscore.'
            )
        
        # 3️⃣ ভ্যালিডেশন: ইউনিক (ডেটাবেসে নেই)
        from django.contrib.auth.models import User
        if User.objects.filter(username__iexact=username).exists():
            raise ValidationError(
                'A user with this username already exists.'
            )
        
        # 4️⃣ ক্লিন ডেটা রিটার্ন
        return username
    
    # 🔍 Field-level validation for 'email'
    def clean_email(self):
        """
        ✅ Validate that email is from allowed domains and unique.
        """
        email = self.cleaned_data.get('email')
        
        # 1️⃣ ভ্যালিডেশন: allowed domains
        allowed_domains = ['gmail.com', 'yahoo.com', 'outlook.com']
        domain = email.split('@')[-1].lower()
        if domain not in allowed_domains:
            raise ValidationError(
                f'Email domain must be one of: {", ".join(allowed_domains)}'
            )
        
        # 2️⃣ ভ্যালিডেশন: ইউনিক
        from django.contrib.auth.models import User
        if User.objects.filter(email__iexact=email).exists():
            raise ValidationError('A user with this email already exists.')
        
        return email
    
    # 🔍 Field-level validation for 'age'
    def clean_age(self):
        """
        ✅ Validate that age is reasonable.
        """
        age = self.cleaned_data.get('age')
        
        if age is not None and age < 18:
            raise ValidationError('You must be at least 18 years old.')
        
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

Line 9: def clean_username(self):

· def – 🔤 ফাংশন ডিফাইন
· clean_username – 📛 ফিল্ডের নাম (clean_<field>)
· (self) – 🧬 ইনস্ট্যান্স রেফারেন্স

Line 12: username = self.cleaned_data.get('username')

· self.cleaned_data – 📋 ক্লিন ডেটা ডিকশনারি
· .get('username') – 🔍 username ফিল্ডের মান

Line 15: if not username.replace('_', '').isalnum():

· username.replace('_', '') – 🔄 আন্ডারস্কোর বাদ দিয়ে
· .isalnum() – 🔍 চেক: শুধু alphanumeric

Line 16: raise ValidationError('Username can only contain letters, numbers, and underscore.')

· raise – ❌ এরর রেইজ
· ValidationError – 🚫 ভ্যালিডেশন এরর ক্লাস

Line 20: if User.objects.filter(username__iexact=username).exists():

· User.objects.filter() – 🔍 ডেটাবেসে খোঁজ
· username__iexact=username – 🔍 কেস-ইনসেনসিটিভ মিল
· .exists() – ✅ আছে কিনা

Line 21: raise ValidationError('A user with this username already exists.')

· ❌ ইউজার ইতিমধ্যে থাকলে এরর

Line 24: return username

· ✅ ভ্যালিড হলে ক্লিন ডেটা রিটার্ন

───────────

১০৫.২.२ 🛡️ Field-level Validation-এ Multiple Checks

```python
class PasswordForm(forms.Form):
    password = forms.CharField(widget=forms.PasswordInput)
    
    def clean_password(self):
        """
        ✅ Multiple validation checks for password.
        """
        password = self.cleaned_data.get('password')
        
        # 1️⃣ দৈর্ঘ্য চেক
        if len(password) < 8:
            raise ValidationError('Password must be at least 8 characters long.')
        
        # 2️⃣ সংখ্যা চেক
        if not any(char.isdigit() for char in password):
            raise ValidationError('Password must contain at least one number.')
        
        # 3️⃣ বড় হাতের অক্ষর চেক
        if not any(char.isupper() for char in password):
            raise ValidationError(
                'Password must contain at least one uppercase letter.'
            )
        
        # 4️⃣ ছোট হাতের অক্ষর চেক
        if not any(char.islower() for char in password):
            raise ValidationError(
                'Password must contain at least one lowercase letter.'
            )
        
        # 5️⃣ স্পেশাল ক্যারেক্টার চেক
        special_chars = '!@#$%^&*()_+-='
        if not any(char in special_chars for char in password):
            raise ValidationError(
                f'Password must contain at least one special character ({special_chars}).'
            )
        
        # 6️⃣ সাধারণ পাসওয়ার্ড চেক
        common_passwords = ['password', '12345678', 'qwerty', 'abc123']
        if password.lower() in common_passwords:
            raise ValidationError('Password is too common. Please choose a stronger password.')
        
        return password
```

───────────

১০৫.৩ Form-level Validation

১০৫.৩.१ 🔄 clean() মেথড

clean() মেথড ফর্ম-লেভেল ভ্যালিডেশন করে, যা একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক করে।

```python
class RegistrationForm(forms.Form):
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    email = forms.EmailField()
    confirm_email = forms.EmailField()
    
    # 🔄 Form-level validation (multiple fields)
    def clean(self):
        """
        ✅ Validate that:
        1. password and confirm_password match
        2. email and confirm_email match
        3. password is not in email
        """
        # 1️⃣ প্যারেন্টের clean() কল করুন
        cleaned_data = super().clean()
        
        # 2️⃣ ফিল্ডের মান পান
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')
        email = cleaned_data.get('email')
        confirm_email = cleaned_data.get('confirm_email')
        
        # 3️⃣ পাসওয়ার্ড মিল চেক
        if password and confirm_password and password != confirm_password:
            raise ValidationError('Passwords do not match.')
        
        # 4️⃣ ইমেইল মিল চেক
        if email and confirm_email and email != confirm_email:
            raise ValidationError('Emails do not match.')
        
        # 5️⃣ পাসওয়ার্ড ইমেইলে নেই কিনা চেক
        if password and email:
            # password এর অংশ email-এ আছে কিনা
            password_lower = password.lower()
            email_lower = email.lower()
            if password_lower in email_lower or email_lower in password_lower:
                raise ValidationError(
                    'Password should not be part of email or vice versa.'
                )
        
        # 6️⃣ ক্লিন ডেটা রিটার্ন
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

Line 6: def clean(self):

· def – 🔤 ফাংশন ডিফাইন
· clean – 📛 ফর্ম-লেভেল ক্লিন
· (self) – 🧬 ইনস্ট্যান্স রেফারেন্স

Line 10: cleaned_data = super().clean()

· super() – 🧬 প্যারেন্ট ক্লাস
· .clean() – 📋 প্যারেন্টের clean() কল
· cleaned_data – 📋 ক্লিন ডেটা

Line 13: password = cleaned_data.get('password')

· cleaned_data.get('password') – 🔑 পাসওয়ার্ড

Line 14: confirm_password = cleaned_data.get('confirm_password')

· cleaned_data.get('confirm_password') – 🔑 কনফার্ম পাসওয়ার্ড

Line 15: email = cleaned_data.get('email')

· cleaned_data.get('email') – 📧 ইমেইল

Line 16: confirm_email = cleaned_data.get('confirm_email')

· cleaned_data.get('confirm_email') – 📧 কনফার্ম ইমেইল

Line 19: if password and confirm_password and password != confirm_password:

· if – 🔍 চেক
· password and confirm_password – ✅ দুটোই আছে
· password != confirm_password – 🔍 মিলে না

Line 20: raise ValidationError('Passwords do not match.')

· ❌ এরর রেইজ

Line 23: if email and confirm_email and email != confirm_email:

· 🔍 ইমেইল মিল চেক

Line 24: raise ValidationError('Emails do not match.')

· ❌ এরর রেইজ

Line 27-33: if password and email:

· 🔍 পাসওয়ার্ড ইমেইলে নেই কিনা
· password_lower = password.lower() – 🔄 ছোট হাতের
· email_lower = email.lower() – 🔄 ছোট হাতের
· if password_lower in email_lower or email_lower in password_lower: – 🔍 চেক
· raise ValidationError(...) – ❌ এরর রেইজ

Line 36: return cleaned_data

· ✅ ক্লিন ডেটা রিটার্ন

───────────

১০৫.৩.२ 📊 Non-field Errors

Form-level Validation-এর এররগুলোকে Non-field Errors বলে, যা ফর্মের উপরে দেখানো হয়।

```python
class RegistrationForm(forms.Form):
    # ... ফিল্ড ...
    
    def clean(self):
        cleaned_data = super().clean()
        # ... ভ্যালিডেশন ...
        
        if password != confirm_password:
            # ✅ Non-field error
            raise ValidationError('Passwords do not match.')
        
        return cleaned_data

# views.py
def register_view(request):
    if request.method == 'POST':
        form = RegistrationForm(request.POST)
        if form.is_valid():
            # প্রসেস
            pass
        else:
            # ❌ Non-field errors
            non_field_errors = form.non_field_errors()
            # non_field_errors = ['Passwords do not match.']
```

───────────

১০৫.৪ Built-in Validators

১০৫.৪.१ 🛡️ Django-র Built-in Validators

Django অনেক Built-in Validator সরবরাহ করে, যা ফিল্ডে সরাসরি ব্যবহার করা যায়।

```python
from django import forms
from django.core.validators import (
    MaxValueValidator,
    MinValueValidator,
    MaxLengthValidator,
    MinLengthValidator,
    EmailValidator,
    URLValidator,
    RegexValidator,
    validate_email,
    validate_slug,
    validate_ipv4_address,
    validate_ipv6_address,
    validate_unicode_slug,
    validate_integer,
    validate_comma_separated_integer_list,
)

class ValidatorForm(forms.Form):
    # 1️⃣ MaxLengthValidator & MinLengthValidator
    username = forms.CharField(
        validators=[
            MinLengthValidator(3, 'Username must be at least 3 characters.'),
            MaxLengthValidator(150, 'Username cannot exceed 150 characters.')
        ]
    )
    
    # 2️⃣ MaxValueValidator & MinValueValidator
    age = forms.IntegerField(
        validators=[
            MinValueValidator(1, 'Age must be at least 1.'),
            MaxValueValidator(120, 'Age cannot exceed 120.')
        ]
    )
    
    # 3️⃣ RegexValidator
    phone = forms.CharField(
        validators=[
            RegexValidator(
                regex=r'^\+?1?\d{9,15}$',
                message='Enter a valid phone number (e.g., +1234567890)',
                code='invalid_phone'
            )
        ]
    )
    
    # 4️⃣ EmailValidator
    email = forms.EmailField(
        validators=[
            EmailValidator(
                message='Enter a valid email address.',
                code='invalid_email',
                whitelist=['gmail.com', 'yahoo.com']
            )
        ]
    )
    
    # 5️⃣ URLValidator
    website = forms.URLField(
        validators=[
            URLValidator(
                schemes=['https'],
                message='Please enter a valid HTTPS URL.'
            )
        ]
    )
    
    # 6️⃣ validate_slug
    slug = forms.SlugField(
        validators=[validate_slug]
    )
    
    # 7️⃣ validate_ipv4_address
    ip_address = forms.GenericIPAddressField(
        validators=[validate_ipv4_address]
    )
```

───────────

১০৫.৪.২ 🧩 Validator-এর সাথে Error Message

```python
class UserForm(forms.Form):
    username = forms.CharField(
        max_length=150,
        validators=[
            MinLengthValidator(
                limit_value=3,
                message='Username must be at least %(limit_value)d characters.'
            ),
            MaxLengthValidator(
                limit_value=150,
                message='Username cannot exceed %(limit_value)d characters.'
            )
        ],
        error_messages={
            'required': 'Username is required.',
            'max_length': 'Username cannot exceed 150 characters.',
            'min_length': 'Username must be at least 3 characters.',
        }
    )
```

───────────

১০৫.৫ Custom Validators

১০৫.৫.१ 🧩 Custom Validator তৈরি করা

```python
from django.core.exceptions import ValidationError
from django import forms

# 🧩 1. Simple custom validator (function)
def validate_even_number(value):
    """
    ✅ Validate that the number is even.
    """
    if value % 2 != 0:
        raise ValidationError('Number must be even.')

# 🧩 2. Custom validator with parameters
def validate_phone_number(value, country_code='+88'):
    """
    ✅ Validate phone number format.
    """
    import re
    if not re.match(r'^\+?1?\d{9,15}$', value):
        raise ValidationError('Enter a valid phone number.')
    
    if not value.startswith(country_code):
        raise ValidationError(f'Phone number must start with {country_code}.')

# 🧩 3. Custom validator class
class ValidatePasswordStrength:
    """
    ✅ Validate password strength.
    """
    def __init__(self, min_length=8, require_special=True):
        self.min_length = min_length
        self.require_special = require_special
    
    def __call__(self, value):
        if len(value) < self.min_length:
            raise ValidationError(
                f'Password must be at least {self.min_length} characters long.'
            )
        
        if not any(char.isdigit() for char in value):
            raise ValidationError('Password must contain at least one number.')
        
        if not any(char.isupper() for char in value):
            raise ValidationError(
                'Password must contain at least one uppercase letter.'
            )
        
        if self.require_special:
            special_chars = '!@#$%^&*()_+-='
            if not any(char in special_chars for char in value):
                raise ValidationError(
                    f'Password must contain at least one special character ({special_chars}).'
                )

# 🧩 4. Custom validator for unique constraint
def validate_unique_username(value):
    """
    ✅ Validate that username is unique.
    """
    from django.contrib.auth.models import User
    if User.objects.filter(username__iexact=value).exists():
        raise ValidationError('Username already exists.')

# 📝 Form-এ Validator ব্যবহার
class CustomValidatorForm(forms.Form):
    # ✅ Even number validator
    even_number = forms.IntegerField(
        validators=[validate_even_number]
    )
    
    # ✅ Phone number validator
    phone = forms.CharField(
        validators=[validate_phone_number]
    )
    
    # ✅ Password strength validator
    password = forms.CharField(
        widget=forms.PasswordInput,
        validators=[ValidatePasswordStrength(min_length=10, require_special=True)]
    )
    
    # ✅ Unique username validator
    username = forms.CharField(
        validators=[validate_unique_username],
        max_length=150
    )
```

───────────

📖 Custom Validator-এর বিস্তারিত ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 4-7: def validate_even_number(value):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই ফাংশনের উদ্দেশ্য: সংখ্যা জোড় কিনা ভ্যালিডেট করা।

⚙️ এই ফাংশন কী করে:

· value % 2 != 0 – চেক: জোড় কিনা
· বিজোড় হলে ValidationError রেইজ করে

───────────
📝 Line 4-7-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন
Word 2: validate_even_number – 📛 ফাংশনের নাম
Word 3: (value) – ⚙️ প্যারামিটার (ভ্যালিডেট করার মান)
Word 4: if value % 2 != 0: – 🔍 চেক: জোড় কিনা
Word 5: raise ValidationError('Number must be even.') – ❌ এরর রেইজ

───────────────────────────────────────────────────────────────────────

📌 Line 10-17: def validate_phone_number(value, country_code='+88'):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই ফাংশনের উদ্দেশ্য: ফোন নম্বর ফরম্যাট ভ্যালিডেট করা।

⚙️ এই ফাংশন কী করে:

· re.match(r'^\+?1?\d{9,15}$', value) – 🔍 রেগুলার এক্সপ্রেশন চেক
· not value.startswith(country_code) – 🔍 কান্ট্রি কোড চেক

───────────

📌 Line 20-45: class ValidatePasswordStrength:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই ক্লাসের উদ্দেশ্য: পাসওয়ার্ড স্ট্রেংথ ভ্যালিডেট করা।

⚙️ এই ক্লাস কী করে:

· __init__ – কনফিগারেশন প্যারামিটার নেয়
· __call__ – ভ্যালিডেশন লজিক ধারণ করে
· দৈর্ঘ্য, সংখ্যা, বড় হাতের অক্ষর, স্পেশাল ক্যারেক্টার চেক করে

───────────

১০৫.৬ Model Validation

১০৫.৬.१ 🔗 Model-এ clean() মেথড

ModelForm ব্যবহার করলে, মডেলের clean() মেথডও ভ্যালিডেশনে অংশ নেয়।

```python
# models.py
from django.db import models
from django.core.exceptions import ValidationError

class Course(models.Model):
    title = models.CharField(max_length=200)
    start_date = models.DateField()
    end_date = models.DateField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    
    def clean(self):
        """
        ✅ Model-level validation.
        """
        # 1️⃣ প্যারেন্টের clean() কল
        super().clean()
        
        # 2️⃣ start_date এবং end_date চেক
        if self.start_date and self.end_date:
            if self.end_date < self.start_date:
                raise ValidationError({
                    'end_date': 'End date cannot be before start date.'
                })
        
        # 3️⃣ price চেক
        if self.price is not None and self.price < 0:
            raise ValidationError({
                'price': 'Price cannot be negative.'
            })
    
    def save(self, *args, **kwargs):
        # ✅ save() করার আগে clean() কল
        self.full_clean()
        super().save(*args, **kwargs)

# forms.py
from django import forms
from .models import Course

class CourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ['title', 'start_date', 'end_date', 'price']
    
    # ✅ ModelForm-এ clean() মেথড
    def clean(self):
        cleaned_data = super().clean()
        # এখানে ফর্ম-লেভেল ভ্যালিডেশন
        return cleaned_data
    
    # ✅ ModelForm-এ clean_<field>() মেথড
    def clean_price(self):
        price = self.cleaned_data.get('price')
        if price is not None and price < 0:
            raise ValidationError('Price cannot be negative.')
        return price
```

───────────

📖 Model Validation-এর Flow:

```
1️⃣ Field-level Validation (clean_<field>())
   ↓
2️⃣ Form-level Validation (clean())
   ↓
3️⃣ Model-level Validation (Model.clean())
   ↓
4️⃣ save() → ডেটাবেসে সেভ
```

───────────

১০৫.৭ Error Messages কাস্টমাইজ করা

১০৫.৭.१ 📊 Field-level Error Messages

```python
class UserForm(forms.Form):
    username = forms.CharField(
        max_length=150,
        min_length=3,
        required=True,
        error_messages={
            'required': 'Please enter a username.',
            'max_length': 'Username cannot exceed 150 characters.',
            'min_length': 'Username must be at least 3 characters.',
            'invalid': 'Username contains invalid characters.',
        }
    )
    
    email = forms.EmailField(
        required=True,
        error_messages={
            'required': 'Email is required.',
            'invalid': 'Please enter a valid email address.',
        }
    )
    
    age = forms.IntegerField(
        min_value=1,
        max_value=120,
        required=False,
        error_messages={
            'min_value': 'Age must be at least 1.',
            'max_value': 'Age cannot exceed 120.',
            'invalid': 'Please enter a valid number.',
        }
    )
```

───────────

১০৫.৭.२ 📊 Form-level Error Messages

```python
class RegistrationForm(forms.Form):
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    
    def clean(self):
        cleaned_data = super().clean()
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')
        
        if password and confirm_password and password != confirm_password:
            # ✅ Non-field error with custom message
            raise ValidationError(
                'Passwords do not match. Please re-enter both passwords.'
            )
        
        return cleaned_data
```

───────────

১০৫.৭.३ 📊 Field-specific Error Messages in clean()

```python
class RegistrationForm(forms.Form):
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    
    def clean(self):
        cleaned_data = super().clean()
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')
        
        if password and confirm_password and password != confirm_password:
            # ✅ Field-specific error
            self.add_error('confirm_password', 'Passwords do not match.')
        
        return cleaned_data
```

───────────

১০৫.৭.४ 📊 Multiple Errors in clean()

```python
class RegistrationForm(forms.Form):
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    email = forms.EmailField()
    confirm_email = forms.EmailField()
    
    def clean(self):
        cleaned_data = super().clean()
        errors = []
        
        # 1️⃣ পাসওয়ার্ড মিল চেক
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')
        if password and confirm_password and password != confirm_password:
            self.add_error('confirm_password', 'Passwords do not match.')
        
        # 2️⃣ ইমেইল মিল চেক
        email = cleaned_data.get('email')
        confirm_email = cleaned_data.get('confirm_email')
        if email and confirm_email and email != confirm_email:
            self.add_error('confirm_email', 'Emails do not match.')
        
        # 3️⃣ পাসওয়ার্ড ইমেইলে নেই কিনা
        if password and email:
            password_lower = password.lower()
            email_lower = email.lower()
            if password_lower in email_lower or email_lower in password_lower:
                self.add_error(
                    None,  # Non-field error
                    'Password should not be part of email or vice versa.'
                )
        
        return cleaned_data
```

───────────

১০৫.৮ Skillion প্রজেক্টে Form Validation-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Form Validation-এর ব্যবহার:

```python
# courses/forms.py
from django import forms
from django.core.exceptions import ValidationError
from django.core.validators import MinValueValidator, MaxValueValidator
from .models import Course, Review

class CourseForm(forms.ModelForm):
    """
    📚 Form for creating/updating courses with comprehensive validation.
    """
    
    class Meta:
        model = Course
        fields = ['title', 'description', 'price', 'category', 'start_date', 'end_date', 'is_published']
        widgets = {
            'title': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Enter course title'}),
            'description': forms.Textarea(attrs={'class': 'form-control', 'rows': 5}),
            'price': forms.NumberInput(attrs={'class': 'form-control', 'step': '0.01'}),
            'category': forms.Select(attrs={'class': 'form-select'}),
            'start_date': forms.DateInput(attrs={'class': 'form-control', 'type': 'date'}),
            'end_date': forms.DateInput(attrs={'class': 'form-control', 'type': 'date'}),
            'is_published': forms.CheckboxInput(attrs={'class': 'form-check-input'}),
        }
        labels = {
            'title': 'Course Title',
            'description': 'Course Description',
            'price': 'Price ($)',
            'category': 'Category',
            'start_date': 'Start Date',
            'end_date': 'End Date',
            'is_published': 'Publish Course',
        }
        help_texts = {
            'title': 'Enter a descriptive title (3-200 characters)',
            'description': 'Provide a detailed description (min 20 characters)',
            'price': 'Set the course price (0 for free)',
            'start_date': 'When will the course start?',
            'end_date': 'When will the course end?',
        }
        error_messages = {
            'title': {
                'required': 'Title is required.',
                'max_length': 'Title cannot exceed 200 characters.',
            },
            'price': {
                'required': 'Price is required.',
                'invalid': 'Please enter a valid price.',
            },
        }
    
    # 🔍 Field-level validation: title
    def clean_title(self):
        """
        ✅ Validate that title is unique and meets length requirements.
        """
        title = self.cleaned_data.get('title')
        
        # 1️⃣ Trim spaces
        title = title.strip()
        
        # 2️⃣ Min length check
        if len(title) < 3:
            raise ValidationError('Title must be at least 3 characters long.')
        
        # 3️⃣ Unique check (excluding current instance)
        from .models import Course
        queryset = Course.objects.filter(title__iexact=title)
        if self.instance and self.instance.pk:
            queryset = queryset.exclude(pk=self.instance.pk)
        if queryset.exists():
            raise ValidationError('A course with this title already exists.')
        
        return title
    
    # 🔍 Field-level validation: description
    def clean_description(self):
        """
        ✅ Validate that description meets length requirements.
        """
        description = self.cleaned_data.get('description')
        
        if description:
            description = description.strip()
            if len(description) < 20:
                raise ValidationError(
                    'Description must be at least 20 characters long.'
                )
            if len(description) > 5000:
                raise ValidationError(
                    'Description cannot exceed 5000 characters.'
                )
        
        return description
    
    # 🔍 Field-level validation: price
    def clean_price(self):
        """
        ✅ Validate that price is not negative.
        """
        price = self.cleaned_data.get('price')
        
        if price is not None:
            if price < 0:
                raise ValidationError('Price cannot be negative.')
            if price > 999999.99:
                raise ValidationError('Price cannot exceed $999,999.99.')
        
        return price
    
    # 🔄 Form-level validation
    def clean(self):
        """
        ✅ Form-level validation for multiple fields.
        """
        cleaned_data = super().clean()
        
        start_date = cleaned_data.get('start_date')
        end_date = cleaned_data.get('end_date')
        
        # 1️⃣ Date validation
        if start_date and end_date:
            if end_date < start_date:
                raise ValidationError({
                    'end_date': 'End date cannot be before start date.'
                })
            
            # 2️⃣ Duration validation (max 365 days)
            from datetime import timedelta
            if (end_date - start_date) > timedelta(days=365):
                raise ValidationError({
                    'end_date': 'Course duration cannot exceed 365 days.'
                })
        
        return cleaned_data

class ReviewForm(forms.Form):
    """
    ⭐ Form for submitting course reviews with validation.
    """
    
    rating = forms.IntegerField(
        label="Rating",
        help_text="Rate the course from 1 to 5",
        validators=[
            MinValueValidator(1, message='Rating must be at least 1.'),
            MaxValueValidator(5, message='Rating cannot exceed 5.')
        ],
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'min': '1',
            'max': '5',
            'step': '1',
            'placeholder': '5'
        })
    )
    
    comment = forms.CharField(
        label="Review Comment",
        help_text="Share your experience (min 10 characters)",
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 4,
            'placeholder': 'Write your review here...'
        })
    )
    
    # 🔍 Field-level validation: comment
    def clean_comment(self):
        """
        ✅ Validate comment length and content.
        """
        comment = self.cleaned_data.get('comment')
        
        if comment:
            # 1️⃣ Trim spaces
            comment = comment.strip()
            
            # 2️⃣ Length check
            if len(comment) < 10:
                raise ValidationError(
                    'Comment must be at least 10 characters long.'
                )
            if len(comment) > 1000:
                raise ValidationError(
                    'Comment cannot exceed 1000 characters.'
                )
            
            # 3️⃣ Spam detection (simple)
            spam_keywords = ['spam', 'viagra', 'casino', 'lottery']
            comment_lower = comment.lower()
            for keyword in spam_keywords:
                if keyword in comment_lower:
                    raise ValidationError(
                        'Comment contains prohibited content.'
                    )
        
        return comment

class EnrollmentForm(forms.Form):
    """
    📋 Form for enrolling in a course with validation.
    """
    
    payment_method = forms.ChoiceField(
        choices=[
            ('card', '💳 Credit/Debit Card'),
            ('paypal', '📱 PayPal'),
            ('bank', '🏦 Bank Transfer'),
        ],
        required=True,
        label="Payment Method",
        widget=forms.RadioSelect(attrs={'class': 'form-check-input'})
    )
    
    promo_code = forms.CharField(
        required=False,
        max_length=20,
        label="Promo Code",
        help_text="Enter a promo code if you have one",
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'DISCOUNT10'
        })
    )
    
    agree_terms = forms.BooleanField(
        required=True,
        label="I agree to the Terms and Conditions",
        widget=forms.CheckboxInput(attrs={'class': 'form-check-input'})
    )
    
    # 🔍 Field-level validation: promo_code
    def clean_promo_code(self):
        """
        ✅ Validate promo code.
        """
        promo_code = self.cleaned_data.get('promo_code')
        
        if promo_code:
            # 1️⃣ Trim spaces
            promo_code = promo_code.strip()
            
            # 2️⃣ Valid promo codes
            valid_codes = {
                'DISCOUNT10': 10,
                'FREE30': 30,
                'SUMMER50': 50,
            }
            
            if promo_code.upper() not in valid_codes:
                raise ValidationError('Invalid promo code.')
            
            # 3️⃣ Store discount for later use
            self.discount = valid_codes[promo_code.upper()]
        
        return promo_code
    
    # 🔄 Form-level validation
    def clean(self):
        """
        ✅ Form-level validation.
        """
        cleaned_data = super().clean()
        
        payment_method = cleaned_data.get('payment_method')
        agree_terms = cleaned_data.get('agree_terms')
        
        # 1️⃣ Terms agreement check
        if agree_terms is False:
            raise ValidationError({
                'agree_terms': 'You must agree to the terms and conditions.'
            })
        
        # 2️⃣ Payment method validation
        if payment_method and payment_method == 'card':
            # Additional validation for card payment
            # In real scenario, check if card is valid
            pass
        
        return cleaned_data
```

───────────

📝 সারাংশ (Summary)

• 🎯 Form Validation ফর্ম ডেটা যাচাই করে নিশ্চিত করে যে ডেটা সঠিক ও নিরাপদ
• ✅ Field-level Validation (clean_<field>()) – একটি নির্দিষ্ট ফিল্ডের জন্য ভ্যালিডেশন
• 🔄 Form-level Validation (clean()) – একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক
• 🛡️ Built-in Validators – MaxLengthValidator, MinValueValidator, RegexValidator, ইত্যাদি
• 🧩 Custom Validators – নিজস্ব ভ্যালিডেটর ফাংশন বা ক্লাস তৈরি
• 📊 Error Messages – কাস্টমাইজেবল এরর মেসেজ
• ⚠️ ValidationError – ভ্যালিডেশন ফেইল করলে রেইজ করা হয়
• 🔗 Model Validation – Model.clean() মেথড দিয়ে মডেল-লেভেল ভ্যালিডেশন
• 💼 Skillion-এ Validation: কোর্স টাইটেল ইউনিক, ডেসক্রিপশন দৈর্ঘ্য, ডেট রেঞ্জ, রিভিউ কন্টেন্ট

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ clean() মেথডে super() না কল করা – প্যারেন্টের clean() কল না করা। ✅ সমাধান: super().clean() কল করুন।

২. ❌ clean_<field>()-এ return না করা – ক্লিন ডেটা রিটার্ন না করা। ✅ সমাধান: ক্লিন ডেটা রিটার্ন করুন।

৩. ❌ ValidationError-এ ভুল ফিল্ড উল্লেখ – ভুল ফিল্ডে এরর যোগ করা। ✅ সমাধান: সঠিক ফিল্ড নাম ব্যবহার করুন।

৪. ❌ Validators-এ message না দেওয়া – ডিফল্ট মেসেজ দেখায়। ✅ সমাধান: message প্যারামিটার ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. ✅ Field-level validation ব্যবহার করুন – প্রতিটি ফিল্ডের জন্য আলাদা clean_<field>() মেথড।

```python
def clean_username(self):
    username = self.cleaned_data.get('username')
    # ভ্যালিডেশন
    return username
```

२. 🔄 Form-level validation ব্যবহার করুন – একাধিক ফিল্ডের সম্পর্ক চেক করতে।

```python
def clean(self):
    cleaned_data = super().clean()
    # সম্পর্ক চেক
    return cleaned_data
```

३. 🛡️ Built-in validators ব্যবহার করুন – সাধারণ ভ্যালিডেশনের জন্য।

```python
validators=[MinLengthValidator(3)]
```

४. 📊 Custom error messages দিন – ইউজার-ফ্রেন্ডলি মেসেজের জন্য।

```python
error_messages={'required': 'Please enter your email.'}
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🔍 Field-level এবং Form-level Validation-এর মধ্যে পার্থক্য কী?

উত্তর: Field-level Validation (clean_<field>()) একটি নির্দিষ্ট ফিল্ডের জন্য কাজ করে। Form-level Validation (clean()) একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক করে।

---

প্রশ্ন ২: 🛡️ Validator এবং clean_<field>()-এর মধ্যে পার্থক্য কী?

উত্তর: Validator একটি ফাংশন বা ক্লাস যা validators প্যারামিটারে ব্যবহার করা যায়। clean_<field>() একটি মেথড যা ফর্ম ক্লাসের ভিতরে ডিফাইন করা হয়। Validator পুনঃব্যবহারযোগ্য, clean_<field>() ফর্ম-নির্দিষ্ট।

---

প্রশ্ন ৩: ⚠️ ValidationError কীভাবে রেইজ করবেন?

উত্তর: raise ValidationError('Error message') ব্যবহার করে। ফিল্ড-নির্দিষ্ট এররের জন্য: self.add_error('field_name', 'Error message')।

---

প্রশ্ন ৪: 🔗 Model Validation কীভাবে কাজ করে?

উত্তর: Model-এ clean() মেথড ডিফাইন করে, যা full_clean() কলের মাধ্যমে ট্রিগার হয়। ModelForm-এ এটি স্বয়ংক্রিয়ভাবে চলে।

---

প্রশ্ন ৫: 📊 Non-field error কী?

উত্তর: Non-field error হলো ফর্ম-লেভেল Validation-এর এরর, যা কোনো নির্দিষ্ট ফিল্ডের সাথে সম্পর্কিত নয়। form.non_field_errors() দিয়ে অ্যাক্সেস করা যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০৬-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই