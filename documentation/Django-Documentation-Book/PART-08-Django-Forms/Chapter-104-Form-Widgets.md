━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৪: Form Widgets
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Form Fields সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর অপরিহার্য উপাদান—Form Widgets—সম্পর্কে অত্যন্ত বিস্তারিতভাবে জানবো। Widgets হলো HTML ইনপুট এলিমেন্টের Python প্রতিনিধি, যা ফর্ম ফিল্ডকে কীভাবে রেন্ডার করতে হবে—তা নির্ধারণ করে। এই অধ্যায়ে আমরা Django-র সব Widgets-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং এর অভ্যন্তরীণ কাজের প্রক্রিয়া অত্যন্ত গভীরভাবে বিশ্লেষণ করব।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Form Widgets কী এবং কেন এটি অপরিহার্য
• 📋 সব ধরণের Widgets-এর বিস্তারিত ব্যাখ্যা
• ⚙️ প্রতিটি Widget-এর প্যারামিটার ও তাদের ব্যবহার
• 🖍️ Widget-এর সাথে Field-এর সম্পর্ক
• 🎨 Widget-এর CSS Class ও Attribute কাস্টমাইজেশন
• 🔄 Widget-এর Inheritance ও কাস্টমাইজেশন
• 🧩 কাস্টম Widget তৈরি করা
• 📊 Widget-এর Render Methods
• ⚠️ Form Widgets-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Form Widgets-এর ব্যবহারিক প্রয়োগ

───────────

১০৪.১ Form Widgets-এর পরিচয়

১০৪.১.১ 🔍 Form Widgets কী?

Form Widgets হলো Django-র HTML ইনপুট এলিমেন্টের Python প্রতিনিধি। প্রতিটি Widget একটি নির্দিষ্ট HTML এলিমেন্টে (যেমন <input>, <textarea>, <select>) রূপান্তরিত হয় এবং ফর্ম ফিল্ডের রেন্ডারিং ও আচরণ নির্ধারণ করে।

সহজ ভাষায়: Widgets হলো ফর্ম ফিল্ডের "HTML ইঞ্জিন" —এটি বলে দেয় ফিল্ডটি কীভাবে ব্রাউজারে দেখাবে এবং কীভাবে ইউজার ইন্টারঅ্যাক্ট করবে।

---

১০৪.১.२ 🎯 Widgets-এর গুরুত্ব

Widgets-এর গুরুত্ব অপরিসীম, কারণ:

১. 🖍️ রেন্ডারিং কন্ট্রোল – HTML এলিমেন্ট নির্ধারণ করে
२. 🎨 CSS কাস্টমাইজেশন – CSS ক্লাস ও স্টাইল যোগ করা যায়
३. 📋 অ্যাট্রিবিউট কন্ট্রোল – placeholder, required, disabled ইত্যাদি যোগ করা যায়
৪. 🔧 আচরণ কন্ট্রোল – ইনপুটের আচরণ (যেমন password masking) নির্ধারণ করে
५. ♻️ পুনঃব্যবহারযোগ্য – একবার কাস্টমাইজ করে অনেক জায়গায় ব্যবহার করা যায়

---

১০৪.১.३ 📊 Widget-এর কাঠামো

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Form Widget                                  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Widget Type                                │  │
│  │  • TextInput, EmailInput, PasswordInput, Textarea, etc.      │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Attributes                                 │  │
│  │  • attrs (class, id, placeholder, required, disabled, etc.)  │  │
│  └───────────────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Rendering Methods                          │  │
│  │  • render() - মূল রেন্ডারিং মেথড                           │  │
│  │  • render_option() - Select-এর জন্য                         │  │
│  │  • value_from_datadict() - ডেটা পার্সিং                     │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

১০৪.২ ইনপুট উইজেটসমূহ

১০৪.২.१ 📝 TextInput

TextInput হলো সবচেয়ে মৌলিক Widget, যা <input type="text"> রেন্ডার করে।

```python
from django import forms

class TextInputForm(forms.Form):
    # 📝 Basic TextInput
    name = forms.CharField(widget=forms.TextInput())
    
    # 📝 TextInput with attributes
    username = forms.CharField(
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'id': 'username-field',
            'placeholder': 'Enter your username',
            'required': 'required',
            'autofocus': 'autofocus',
            'maxlength': '150',
            'style': 'border: 2px solid blue;',
        })
    )
    
    # 📝 TextInput with custom CSS class
    email = forms.EmailField(
        widget=forms.TextInput(attrs={
            'class': 'form-control form-control-lg',
            'placeholder': 'Enter your email'
        })
    )
```

───────────

📖 TextInput-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
attrs dict {} HTML অ্যাট্রিবিউট (class, id, placeholder, ইত্যাদি)

───────────

📝 TextInput-এর HTML Output:

```html
<!-- Basic TextInput -->
<input type="text" name="name" required id="id_name">

<!-- TextInput with attributes -->
<input type="text" name="username" 
       class="form-control" 
       id="username-field" 
       placeholder="Enter your username" 
       required 
       autofocus 
       maxlength="150" 
       style="border: 2px solid blue;">
```

───────────

১০৪.২.२ 📧 EmailInput

EmailInput <input type="email"> রেন্ডার করে, যা মোবাইল ডিভাইসে ইমেইল-অপ্টিমাইজড কিবোর্ড দেখায়।

```python
class EmailWidgetForm(forms.Form):
    # 📧 Basic EmailInput
    email = forms.EmailField(widget=forms.EmailInput())
    
    # 📧 EmailInput with attributes
    work_email = forms.EmailField(
        widget=forms.EmailInput(attrs={
            'class': 'form-control',
            'placeholder': 'work@company.com',
            'required': 'required',
            'autocomplete': 'email'
        })
    )
```

───────────

📧 EmailInput-এর HTML Output:

```html
<!-- Basic EmailInput -->
<input type="email" name="email" required id="id_email">

<!-- EmailInput with attributes -->
<input type="email" name="work_email" 
       class="form-control" 
       placeholder="work@company.com" 
       required 
       autocomplete="email" 
       id="id_work_email">
```

───────────

১০৪.২.৩ 🔗 URLInput

URLInput <input type="url"> রেন্ডার করে, যা URL-অপ্টিমাইজড কিবোর্ড দেখায়।

```python
class URLWidgetForm(forms.Form):
    # 🔗 Basic URLInput
    website = forms.URLField(widget=forms.URLInput())
    
    # 🔗 URLInput with attributes
    portfolio = forms.URLField(
        required=False,
        widget=forms.URLInput(attrs={
            'class': 'form-control',
            'placeholder': 'https://your-portfolio.com',
            'autocomplete': 'url'
        })
    )
```

───────────

১০৪.২.৪ 🔑 PasswordInput

PasswordInput <input type="password"> রেন্ডার করে, যা ইনপুটের অক্ষর মেস্ক করে।

```python
class PasswordWidgetForm(forms.Form):
    # 🔑 Basic PasswordInput
    password = forms.CharField(widget=forms.PasswordInput())
    
    # 🔑 PasswordInput with attributes
    password = forms.CharField(
        widget=forms.PasswordInput(attrs={
            'class': 'form-control',
            'placeholder': 'Enter your password',
            'required': 'required',
            'autocomplete': 'new-password'
        })
    )
    
    # 🔑 PasswordInput with render_value (show password value)
    confirm_password = forms.CharField(
        widget=forms.PasswordInput(attrs={
            'class': 'form-control',
            'placeholder': 'Confirm password'
        }, render_value=True)  # ✅ ভ্যালু দেখাবে (পুনরায় লোডে)
    )
```

───────────

📖 PasswordInput-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
attrs dict {} HTML অ্যাট্রিবিউট
render_value bool False ফর্ম পুনরায় লোডে ভ্যালু দেখাবে কিনা

───────────

১০৪.২.५ 🔢 NumberInput

NumberInput <input type="number"> রেন্ডার করে, যা সংখ্যা ইনপুটের জন্য অপটিমাইজড।

```python
class NumberWidgetForm(forms.Form):
    # 🔢 Basic NumberInput
    age = forms.IntegerField(widget=forms.NumberInput())
    
    # 🔢 NumberInput with attributes
    age = forms.IntegerField(
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'min': '1',
            'max': '120',
            'step': '1',
            'placeholder': 'Enter your age'
        })
    )
    
    # 🔢 NumberInput for decimal
    price = forms.DecimalField(
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.01',
            'min': '0',
            'placeholder': '0.00'
        })
    )
```

───────────

১০৪.২.৬ 📅 DateInput

DateInput <input type="date"> রেন্ডার করে, যা ক্যালেন্ডার পিকার দেখায়।

```python
class DateWidgetForm(forms.Form):
    # 📅 Basic DateInput
    birth_date = forms.DateField(widget=forms.DateInput())
    
    # 📅 DateInput with type="date"
    birth_date = forms.DateField(
        widget=forms.DateInput(attrs={
            'class': 'form-control',
            'type': 'date',  # HTML5 date picker
            'min': '1900-01-01',
            'max': '2024-12-31'
        })
    )
    
    # 📅 DateInput with custom input format
    event_date = forms.DateField(
        widget=forms.DateInput(attrs={
            'class': 'form-control',
            'placeholder': 'DD/MM/YYYY'
        }, format='%d/%m/%Y')  # ✅ কাস্টম ফরম্যাট
    )
```

───────────

📖 DateInput-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
attrs dict {} HTML অ্যাট্রিবিউট
format str None ইনপুট ফরম্যাট (যেমন '%d/%m/%Y')

───────────

১০৪.২.৭ ⏰ DateTimeInput

DateTimeInput <input type="datetime-local"> রেন্ডার করে, যা তারিখ ও সময় পিকার দেখায়।

```python
class DateTimeWidgetForm(forms.Form):
    # ⏰ Basic DateTimeInput
    appointment = forms.DateTimeField(widget=forms.DateTimeInput())
    
    # ⏰ DateTimeInput with type="datetime-local"
    appointment = forms.DateTimeField(
        widget=forms.DateTimeInput(attrs={
            'class': 'form-control',
            'type': 'datetime-local',  # HTML5 datetime picker
            'step': '60'  # 1 minute steps
        })
    )
    
    # ⏰ DateTimeInput with custom format
    meeting = forms.DateTimeField(
        widget=forms.DateTimeInput(attrs={
            'class': 'form-control',
            'placeholder': 'YYYY-MM-DD HH:MM'
        }, format='%Y-%m-%d %H:%M')
    )
```

───────────

১০৪.২.৮ 🕐 TimeInput

TimeInput <input type="time"> রেন্ডার করে, যা টাইম পিকার দেখায়।

```python
class TimeWidgetForm(forms.Form):
    # 🕐 Basic TimeInput
    start_time = forms.TimeField(widget=forms.TimeInput())
    
    # 🕐 TimeInput with type="time"
    start_time = forms.TimeField(
        widget=forms.TimeInput(attrs={
            'class': 'form-control',
            'type': 'time',  # HTML5 time picker
            'step': '60'  # 1 minute steps
        })
    )
    
    # 🕐 TimeInput with custom format
    end_time = forms.TimeField(
        widget=forms.TimeInput(attrs={
            'class': 'form-control',
            'placeholder': 'HH:MM'
        }, format='%H:%M')
    )
```

───────────

১০৪.৩ টেক্সট এরিয়া ও ফাইল উইজেটসমূহ

১০৪.৩.१ 📄 Textarea

Textarea <textarea> রেন্ডার করে, যা মাল্টিলাইন টেক্সট ইনপুটের জন্য।

```python
class TextareaForm(forms.Form):
    # 📄 Basic Textarea
    bio = forms.CharField(widget=forms.Textarea())
    
    # 📄 Textarea with attributes
    bio = forms.CharField(
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 5,
            'cols': 40,
            'placeholder': 'Tell us about yourself...',
            'maxlength': '500',
            'style': 'resize: vertical;'
        })
    )
    
    # 📄 Textarea with custom rows
    message = forms.CharField(
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 10,
            'placeholder': 'Write your message here...'
        })
    )
    
    # 📄 Textarea with readonly
    feedback = forms.CharField(
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'readonly': 'readonly',
            'rows': 3
        })
    )
```

───────────

📄 Textarea-এর HTML Output:

```html
<!-- Basic Textarea -->
<textarea name="bio" cols="40" rows="10" required id="id_bio"></textarea>

<!-- Textarea with attributes -->
<textarea name="bio" 
          class="form-control" 
          rows="5" 
          cols="40" 
          placeholder="Tell us about yourself..." 
          maxlength="500" 
          style="resize: vertical;" 
          id="id_bio"></textarea>
```

───────────

১০৪.৩.२ 📂 FileInput

FileInput <input type="file"> রেন্ডার করে, যা ফাইল আপলোডের জন্য।

```python
class FileInputForm(forms.Form):
    # 📂 Basic FileInput
    file = forms.FileField(widget=forms.FileInput())
    
    # 📂 FileInput with attributes
    document = forms.FileField(
        widget=forms.FileInput(attrs={
            'class': 'form-control',
            'accept': '.pdf,.doc,.docx',
            'multiple': 'multiple'  # একাধিক ফাইল
        })
    )
    
    # 📂 FileInput for images
    image = forms.ImageField(
        widget=forms.FileInput(attrs={
            'class': 'form-control',
            'accept': 'image/*',
            'capture': 'environment'  # মোবাইল ক্যামেরা
        })
    )
```

───────────

১০৪.৩.३ 🖼️ ClearableFileInput

ClearableFileInput FileInput-এর মতো, কিন্তু একটি ক্লিয়ার চেকবক্স যোগ করে।

```python
class ClearableFileInputForm(forms.Form):
    # 🖼️ Basic ClearableFileInput
    file = forms.FileField(widget=forms.ClearableFileInput())
    
    # 🖼️ ClearableFileInput with attributes
    document = forms.FileField(
        widget=forms.ClearableFileInput(attrs={
            'class': 'form-control',
            'accept': '.pdf,.doc'
        })
    )
    
    # 🖼️ ClearableFileInput with custom clear label
    image = forms.ImageField(
        widget=forms.ClearableFileInput(attrs={
            'class': 'form-control',
            'accept': 'image/*'
        })
    )
```

───────────

🖼️ ClearableFileInput-এর HTML Output:

```html
<!-- ClearableFileInput -->
<input type="file" name="file" id="id_file">
Currently: <a href="/media/file.pdf">file.pdf</a>
<input type="checkbox" name="file-clear" id="file-clear_id">
<label for="file-clear_id">Clear</label>
```

───────────

১০৪.৪ চয়েস ও সিলেক্ট উইজেটসমূহ

১০৪.৪.१ 🏷️ Select

Select <select> ড্রপডাউন রেন্ডার করে।

```python
class SelectWidgetForm(forms.Form):
    # 🏷️ Basic Select
    GENDER_CHOICES = [('M', 'Male'), ('F', 'Female')]
    gender = forms.ChoiceField(choices=GENDER_CHOICES, widget=forms.Select())
    
    # 🏷️ Select with attributes
    country = forms.ChoiceField(
        choices=[
            ('', 'Select Country'),
            ('US', 'United States'),
            ('UK', 'United Kingdom'),
            ('BD', 'Bangladesh'),
            ('IN', 'India'),
        ],
        widget=forms.Select(attrs={
            'class': 'form-select',
            'id': 'country-select',
            'required': 'required'
        })
    )
    
    # 🏷️ Select with disabled option
    status = forms.ChoiceField(
        choices=[
            ('active', 'Active'),
            ('inactive', 'Inactive'),
            ('pending', 'Pending'),
        ],
        widget=forms.Select(attrs={
            'class': 'form-select',
            'disabled': 'disabled'
        })
    )
```

───────────

📖 Select-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
attrs dict {} HTML অ্যাট্রিবিউট
choices list [] পছন্দের তালিকা

───────────

🏷️ Select-এর HTML Output:

```html
<!-- Basic Select -->
<select name="gender" id="id_gender">
    <option value="M">Male</option>
    <option value="F">Female</option>
</select>

<!-- Select with attributes -->
<select name="country" class="form-select" id="country-select" required>
    <option value="">Select Country</option>
    <option value="US">United States</option>
    <option value="BD">Bangladesh</option>
</select>
```

───────────

১০৪.৪.২ ☑️ SelectMultiple

SelectMultiple <select multiple> রেন্ডার করে, যা একাধিক মান নির্বাচনের জন্য।

```python
class SelectMultipleForm(forms.Form):
    # ☑️ Basic SelectMultiple
    interests = forms.MultipleChoiceField(
        choices=[
            ('coding', 'Coding'),
            ('reading', 'Reading'),
            ('gaming', 'Gaming'),
        ],
        widget=forms.SelectMultiple()
    )
    
    # ☑️ SelectMultiple with attributes
    languages = forms.MultipleChoiceField(
        choices=[
            ('python', 'Python'),
            ('javascript', 'JavaScript'),
            ('java', 'Java'),
            ('csharp', 'C#'),
        ],
        widget=forms.SelectMultiple(attrs={
            'class': 'form-select',
            'size': '4',
            'multiple': 'multiple'
        })
    )
```

───────────

১০৪.৪.३ ⭕ RadioSelect

RadioSelect <input type="radio"> রেডিও বাটন রেন্ডার করে।

```python
class RadioSelectForm(forms.Form):
    # ⭕ Basic RadioSelect
    GENDER_CHOICES = [('M', 'Male'), ('F', 'Female')]
    gender = forms.ChoiceField(
        choices=GENDER_CHOICES,
        widget=forms.RadioSelect()
    )
    
    # ⭕ RadioSelect with attributes
    payment_method = forms.ChoiceField(
        choices=[
            ('card', 'Credit/Debit Card'),
            ('paypal', 'PayPal'),
            ('bank', 'Bank Transfer'),
        ],
        widget=forms.RadioSelect(attrs={
            'class': 'form-check-input'
        })
    )
    
    # ⭕ RadioSelect with inline display
    size = forms.ChoiceField(
        choices=[
            ('S', 'Small'),
            ('M', 'Medium'),
            ('L', 'Large'),
            ('XL', 'Extra Large'),
        ],
        widget=forms.RadioSelect(attrs={
            'class': 'form-check-input',
            'style': 'display: inline-block; margin-right: 10px;'
        })
    )
```

───────────

⭕ RadioSelect-এর HTML Output:

```html
<!-- RadioSelect -->
<div id="id_gender">
    <div>
        <label for="id_gender_0">
            <input type="radio" name="gender" value="M" id="id_gender_0"> Male
        </label>
    </div>
    <div>
        <label for="id_gender_1">
            <input type="radio" name="gender" value="F" id="id_gender_1"> Female
        </label>
    </div>
</div>
```

───────────

১০৪.৪.४ ☑️ CheckboxSelectMultiple

CheckboxSelectMultiple <input type="checkbox"> চেকবক্স রেন্ডার করে, যা একাধিক মান নির্বাচনের জন্য।

```python
class CheckboxSelectMultipleForm(forms.Form):
    # ☑️ Basic CheckboxSelectMultiple
    interests = forms.MultipleChoiceField(
        choices=[
            ('coding', 'Coding'),
            ('reading', 'Reading'),
            ('gaming', 'Gaming'),
            ('sports', 'Sports'),
        ],
        widget=forms.CheckboxSelectMultiple()
    )
    
    # ☑️ CheckboxSelectMultiple with attributes
    skills = forms.MultipleChoiceField(
        choices=[
            ('python', 'Python'),
            ('javascript', 'JavaScript'),
            ('django', 'Django'),
            ('react', 'React'),
            ('sql', 'SQL'),
        ],
        widget=forms.CheckboxSelectMultiple(attrs={
            'class': 'form-check-input'
        })
    )
```

───────────

☑️ CheckboxSelectMultiple-এর HTML Output:

```html
<!-- CheckboxSelectMultiple -->
<div id="id_interests">
    <div>
        <label for="id_interests_0">
            <input type="checkbox" name="interests" value="coding" id="id_interests_0"> Coding
        </label>
    </div>
    <div>
        <label for="id_interests_1">
            <input type="checkbox" name="interests" value="reading" id="id_interests_1"> Reading
        </label>
    </div>
</div>
```

───────────

১০৪.৫ বুলিয়ান ও হিডেন উইজেটসমূহ

১০৪.৫.१ ✅ CheckboxInput

CheckboxInput <input type="checkbox"> রেন্ডার করে, যা বুলিয়ান ফিল্ডের জন্য।

```python
class CheckboxInputForm(forms.Form):
    # ✅ Basic CheckboxInput
    agree = forms.BooleanField(widget=forms.CheckboxInput())
    
    # ✅ CheckboxInput with attributes
    agree = forms.BooleanField(
        widget=forms.CheckboxInput(attrs={
            'class': 'form-check-input',
            'id': 'terms-checkbox',
            'required': 'required'
        })
    )
    
    # ✅ CheckboxInput with custom checked value
    newsletter = forms.BooleanField(
        required=False,
        widget=forms.CheckboxInput(attrs={
            'class': 'form-check-input',
            'checked': 'checked'  # ডিফল্ট চেকড
        })
    )
```

───────────

১০৪.৫.२ 🔄 NullBooleanSelect

NullBooleanSelect তিনটি মান (Unknown, Yes, No) সহ Select ড্রপডাউন রেন্ডার করে।

```python
class NullBooleanSelectForm(forms.Form):
    # 🔄 Basic NullBooleanSelect
    interested = forms.NullBooleanField(widget=forms.NullBooleanSelect())
    
    # 🔄 NullBooleanSelect with attributes
    interested = forms.NullBooleanField(
        widget=forms.NullBooleanSelect(attrs={
            'class': 'form-select'
        })
    )
```

───────────

🔄 NullBooleanSelect-এর HTML Output:

```html
<select name="interested" class="form-select" id="id_interested">
    <option value="1">Unknown</option>
    <option value="2">Yes</option>
    <option value="3">No</option>
</select>
```

───────────

১০৪.৫.३ 🙈 HiddenInput

HiddenInput <input type="hidden"> রেন্ডার করে, যা ইউজারের কাছে দৃশ্যমান নয়।

```python
class HiddenInputForm(forms.Form):
    # 🙈 Basic HiddenInput
    user_id = forms.IntegerField(widget=forms.HiddenInput())
    
    # 🙈 HiddenInput with value
    user_id = forms.IntegerField(
        widget=forms.HiddenInput(attrs={
            'value': '12345'
        })
    )
    
    # 🙈 HiddenInput with multiple
    csrf_token = forms.CharField(
        widget=forms.HiddenInput(attrs={
            'value': 'abc123xyz'
        })
    )
```

───────────

১০৪.৬ মাল্টি-ওয়ালিউ ও কম্পোজিট উইজেটসমূহ

১০৪.৬.১ 📊 SplitDateTimeWidget

SplitDateTimeWidget তারিখ ও সময় আলাদা দুটি ইনপুটে বিভক্ত করে।

```python
class SplitDateTimeWidgetForm(forms.Form):
    # 📊 Basic SplitDateTimeWidget
    appointment = forms.DateTimeField(widget=forms.SplitDateTimeWidget())
    
    # 📊 SplitDateTimeWidget with attributes
    appointment = forms.DateTimeField(
        widget=forms.SplitDateTimeWidget(attrs={
            'class': 'form-control',
            'placeholder': 'YYYY-MM-DD'
        }, date_attrs={
            'class': 'form-control',
            'type': 'date'
        }, time_attrs={
            'class': 'form-control',
            'type': 'time'
        })
    )
    
    # 📊 SplitDateTimeWidget with custom formats
    meeting = forms.DateTimeField(
        widget=forms.SplitDateTimeWidget(
            date_format='%d/%m/%Y',
            time_format='%H:%M'
        )
    )
```

───────────

📖 SplitDateTimeWidget-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
attrs dict {} সাধারণ অ্যাট্রিবিউট
date_attrs dict {} তারিখ ইনপুটের অ্যাট্রিবিউট
time_attrs dict {} সময় ইনপুটের অ্যাট্রিবিউট
date_format str None তারিখ ফরম্যাট
time_format str None সময় ফরম্যাট

───────────

📊 SplitDateTimeWidget-এর HTML Output:

```html
<input type="text" name="appointment_0" class="form-control" placeholder="YYYY-MM-DD" id="id_appointment_0">
<input type="text" name="appointment_1" class="form-control" placeholder="HH:MM:SS" id="id_appointment_1">
```

───────────

১০৪.৬.२ 🔢 SplitHiddenDateTimeWidget

SplitHiddenDateTimeWidget SplitDateTimeWidget-এর মতো, কিন্তু হিডেন ইনপুট হিসেবে।

```python
class SplitHiddenDateTimeWidgetForm(forms.Form):
    # 🔢 Basic SplitHiddenDateTimeWidget
    created_at = forms.DateTimeField(widget=forms.SplitHiddenDateTimeWidget())
```

───────────

১০৪.৬.३ 🔢 SelectDateWidget

SelectDateWidget তারিখের জন্য তিনটি পৃথক Select ড্রপডাউন (দিন, মাস, বছর) রেন্ডার করে।

```python
class SelectDateWidgetForm(forms.Form):
    # 📅 Basic SelectDateWidget
    birth_date = forms.DateField(widget=forms.SelectDateWidget())
    
    # 📅 SelectDateWidget with years range
    birth_date = forms.DateField(
        widget=forms.SelectDateWidget(
            years=range(1900, 2025),
            attrs={
                'class': 'form-select',
                'style': 'display: inline-block; width: auto;'
            }
        )
    )
    
    # 📅 SelectDateWidget with empty_label
    birth_date = forms.DateField(
        widget=forms.SelectDateWidget(
            years=range(1950, 2010),
            empty_label=("Choose Year", "Choose Month", "Choose Day"),
            attrs={'class': 'form-select'}
        )
    )
```

───────────

📖 SelectDateWidget-এর প্যারামিটারসমূহ:

প্যারামিটার টাইপ ডিফল্ট বর্ণনা
years list/range None বছরের তালিকা
months list None মাসের তালিকা
empty_label tuple None খালি লেবেল (বছর, মাস, দিন)
attrs dict {} HTML অ্যাট্রিবিউট

───────────

১০৪.৭ কাস্টম উইজেট তৈরি করা

১০৪.৭.१ 🧩 সিম্পল কাস্টম Widget

```python
from django import forms
from django.utils.safestring import mark_safe

class StarRatingWidget(forms.Widget):
    """
    ⭐ Custom widget for star rating.
    """
    template_name = 'widgets/star_rating.html'
    
    def __init__(self, attrs=None, max_stars=5):
        self.max_stars = max_stars
        super().__init__(attrs)
    
    def get_context(self, name, value, attrs):
        context = super().get_context(name, value, attrs)
        context['max_stars'] = self.max_stars
        context['value'] = value or 0
        return context
    
    def value_from_datadict(self, data, files, name):
        """📊 Get value from POST data."""
        value = data.get(name)
        if value:
            try:
                return int(value)
            except (TypeError, ValueError):
                pass
        return None

class StarRatingForm(forms.Form):
    rating = forms.IntegerField(
        widget=StarRatingWidget(max_stars=5, attrs={
            'class': 'star-rating'
        })
    )
```

───────────

📖 StarRatingWidget-এর HTML Template:

```html
<!-- templates/widgets/star_rating.html -->
<div class="star-rating-widget" {{ widget.attrs }}>
    <input type="hidden" name="{{ widget.name }}" value="{{ widget.value|default:0 }}" id="id_{{ widget.name }}">
    <div class="stars">
        {% for i in max_stars|make_list %}
            <span class="star" data-value="{{ forloop.counter }}">
                {% if forloop.counter <= widget.value %}
                    ⭐
                {% else %}
                    ☆
                {% endif %}
            </span>
        {% endfor %}
    </div>
</div>
```

───────────

১০৪.৭.२ 🧩 জটিল কাস্টম Widget (Multiple Inputs)

```python
class PhoneNumberWidget(forms.MultiWidget):
    """
    📞 Custom widget for phone number with country code.
    """
    def __init__(self, attrs=None):
        widgets = [
            forms.Select(attrs=attrs, choices=[
                ('+1', 'US (+1)'),
                ('+44', 'UK (+44)'),
                ('+88', 'BD (+88)'),
                ('+91', 'IN (+91)'),
            ]),
            forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Phone number'})
        ]
        super().__init__(widgets, attrs)
    
    def decompress(self, value):
        """📊 Decompress value into list of values."""
        if value:
            # value format: "+88 1712345678"
            parts = value.split(' ', 1)
            if len(parts) == 2:
                return parts
            return ['', value]
        return ['', '']
    
    def value_from_datadict(self, data, files, name):
        """📊 Get value from POST data."""
        country_code = data.get(name + '_0')
        phone_number = data.get(name + '_1')
        if country_code and phone_number:
            return f"{country_code} {phone_number}"
        return None

class PhoneNumberForm(forms.Form):
    phone = forms.CharField(
        widget=PhoneNumberWidget(attrs={
            'class': 'form-control'
        })
    )
```

───────────

📞 PhoneNumberWidget-এর HTML Output:

```html
<div class="phone-number-widget">
    <select name="phone_0" class="form-control">
        <option value="+1">US (+1)</option>
        <option value="+88">BD (+88)</option>
    </select>
    <input type="text" name="phone_1" class="form-control" placeholder="Phone number">
</div>
```

───────────

১০৪.৮ Skillion প্রজেক্টে Form Widgets-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Form Widgets-এর ব্যবহার:

```python
# courses/forms.py
from django import forms

class CourseForm(forms.Form):
    # 📝 TextInput with Bootstrap classes
    title = forms.CharField(
        widget=forms.TextInput(attrs={
            'class': 'form-control form-control-lg',
            'placeholder': 'Enter course title',
            'autofocus': 'autofocus'
        })
    )
    
    # 📄 Textarea with Bootstrap classes
    description = forms.CharField(
        widget=forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 5,
            'placeholder': 'Describe your course...'
        })
    )
    
    # 💰 NumberInput with Bootstrap classes
    price = forms.DecimalField(
        widget=forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.01',
            'min': '0',
            'placeholder': '0.00'
        })
    )
    
    # 🏷️ Select with Bootstrap classes
    category = forms.ChoiceField(
        widget=forms.Select(attrs={
            'class': 'form-select',
            'id': 'category-select'
        })
    )
    
    # 🖼️ ClearableFileInput for thumbnail
    thumbnail = forms.ImageField(
        required=False,
        widget=forms.ClearableFileInput(attrs={
            'class': 'form-control',
            'accept': 'image/*'
        })
    )
    
    # ✅ CheckboxInput with Bootstrap classes
    is_published = forms.BooleanField(
        required=False,
        widget=forms.CheckboxInput(attrs={
            'class': 'form-check-input'
        })
    )
    
    # 📅 DateInput with HTML5 date picker
    start_date = forms.DateField(
        required=False,
        widget=forms.DateInput(attrs={
            'class': 'form-control',
            'type': 'date'
        })
    )
    
    # ☑️ CheckboxSelectMultiple for interests
    interests = forms.MultipleChoiceField(
        choices=[
            ('programming', 'Programming'),
            ('design', 'Design'),
            ('business', 'Business'),
            ('data_science', 'Data Science'),
        ],
        required=False,
        widget=forms.CheckboxSelectMultiple(attrs={
            'class': 'form-check-input'
        })
    )

class EnrollmentForm(forms.Form):
    # ⭕ RadioSelect for payment method
    payment_method = forms.ChoiceField(
        choices=[
            ('card', '💳 Credit/Debit Card'),
            ('paypal', '📱 PayPal'),
            ('bank', '🏦 Bank Transfer'),
        ],
        widget=forms.RadioSelect(attrs={
            'class': 'form-check-input'
        })
    )
    
    # 📝 TextInput for promo code
    promo_code = forms.CharField(
        required=False,
        widget=forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Enter promo code'
        })
    )
    
    # ✅ CheckboxInput for terms
    agree_terms = forms.BooleanField(
        widget=forms.CheckboxInput(attrs={
            'class': 'form-check-input'
        })
    )
```

───────────

📝 সারাংশ (Summary)

• 🎯 Widgets হলো HTML ইনপুট এলিমেন্টের Python প্রতিনিধি
• 📝 TextInput – <input type="text"> রেন্ডার করে
• 📧 EmailInput – <input type="email"> রেন্ডার করে
• 🔑 PasswordInput – <input type="password"> রেন্ডার করে
• 📄 Textarea – <textarea> রেন্ডার করে
• 📂 FileInput – <input type="file"> রেন্ডার করে
• 🏷️ Select – <select> ড্রপডাউন রেন্ডার করে
• ☑️ CheckboxSelectMultiple – চেকবক্স রেন্ডার করে
• ⭕ RadioSelect – রেডিও বাটন রেন্ডার করে
• ✅ CheckboxInput – <input type="checkbox"> রেন্ডার করে
• 🧩 Custom Widget – নিজস্ব Widget তৈরি করা যায়
• 🎨 attrs – CSS ক্লাস, প্লেসহোল্ডার, ইত্যাদি কাস্টমাইজ করা যায়

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ attrs-এ class না দেওয়া – CSS স্টাইল কাজ করে না। ✅ সমাধান: attrs={'class': 'form-control'} ব্যবহার করুন।

২. ❌ PasswordInput-এ render_value ভুলে যাওয়া – ফর্ম রিলোডে ভ্যালু যায়। ✅ সমাধান: render_value=True ব্যবহার করুন।

৩. ❌ DateInput-এ type='date' না দেওয়া – ক্যালেন্ডার পিকার আসে না। ✅ সমাধান: attrs={'type': 'date'} ব্যবহার করুন।

৪. ❌ FileInput-এ accept না দেওয়া – সব ফাইল আপলোড হয়। ✅ সমাধান: attrs={'accept': 'image/*'} ব্যবহার করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 🎨 সব Widget-এ CSS ক্লাস যোগ করুন:

```python
widget=forms.TextInput(attrs={'class': 'form-control'})
```

२. 📧 EmailInput-এ autocomplete যোগ করুন:

```python
widget=forms.EmailInput(attrs={'autocomplete': 'email'})
```

३. 📅 DateInput-এ HTML5 type ব্যবহার করুন:

```python
widget=forms.DateInput(attrs={'type': 'date'})
```

४. 🔑 PasswordInput-এ autocomplete যোগ করুন:

```python
widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'})
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🎯 Widget এবং Field-এর মধ্যে পার্থক্য কী?

উত্তর: Field ডেটা টাইপ ও ভ্যালিডেশন নির্ধারণ করে, Widget HTML রেন্ডারিং ও আচরণ নির্ধারণ করে।

---

প্রশ্ন ২: 🔑 PasswordInput-এ render_value কী করে?

উত্তর: render_value=True করলে ফর্ম পুনরায় লোডে পাসওয়ার্ডের ভ্যালু দেখায় (ডিফল্ট False)।

---

প্রশ্ন ৩: 🧩 কাস্টম Widget কীভাবে তৈরি করবেন?

উত্তর: forms.Widget থেকে ইনহেরিট করে render() বা get_context() মেথড ওভাররাইড করতে হবে।

---

প্রশ্ন ৪: 📂 FileInput এবং ClearableFileInput-এর মধ্যে পার্থক্য কী?

উত্তর: ClearableFileInput-এ ফাইল ক্লিয়ার করার জন্য একটি চেকবক্স থাকে।

---

প্রশ্ন ৫: 🖍️ Widget-এ CSS ক্লাস কীভাবে যোগ করবেন?

উত্তর: attrs={'class': 'form-control'} ব্যবহার করে CSS ক্লাস যোগ করা যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৪ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০৫-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই