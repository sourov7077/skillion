━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৬: Form Cleaning Methods
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Form Validation সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর আরেকটি অত্যন্ত গুরুত্বপূর্ণ বিষয়—Form Cleaning Methods—সম্পর্কে জানবো। Cleaning Methods হলো সেই বিশেষ মেথডগুলো যা ফর্ম ডেটা পরিষ্কার (clean) ও প্রস্তুত (prepare) করে, যাতে ডেটা ডেটাবেসে সংরক্ষণের উপযোগী হয়। এই অধ্যায়ে আমরা Cleaning Methods-এর প্রতিটি দিক অত্যন্ত সহজ ও বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🧹 Cleaning Methods কী এবং কেন এটি অপরিহার্য
• 🔄 cleaned_data কী এবং কীভাবে কাজ করে
• ✅ clean_<field>() মেথড দিয়ে ফিল্ড ক্লিন করা
• 🔄 clean() মেথড দিয়ে ফর্ম ক্লিন করা
• 🛠️ ডেটা ট্রান্সফর্মেশন (রূপান্তর) করা
• 📊 ডেটা নরমালাইজেশন (স্বাভাবিককরণ) করা
• 🔗 Multiple Fields-এর ডেটা একত্রিত করা
• ⚠️ Cleaning Methods-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Cleaning Methods-এর ব্যবহারিক প্রয়োগ

───────────

১০৬.১ Cleaning Methods-এর পরিচয়

১০৬.১.১ 🔍 Cleaning Methods কী?

Cleaning Methods হলো Django-র সেই বিশেষ মেথডগুলো যা ফর্ম ডেটাকে পরিষ্কার (clean) ও প্রস্তুত (prepare) করে, যাতে ডেটা ডেটাবেসে সংরক্ষণের উপযোগী হয়। Cleaning-এর মাধ্যমে আমরা:

· ডেটার ফরম্যাট ঠিক করি (যেমন স্পেস ট্রিম করা)
· ডেটাকে রূপান্তর করি (যেমন ছোট হাতের অক্ষরে রূপান্তর)
· ডেটাকে স্বাভাবিক করি (যেমন ইউনিক ফরম্যাটে আনা)
· একাধিক ফিল্ডের ডেটা একত্রিত করি
· ডেটা ভ্যালিডেট করি (ভ্যালিডেশনও করা যায়)

সহজ ভাষায়: Cleaning Methods হলো ডেটার "প্রস্তুতকরণ প্রক্রিয়া" —ইউজার যা দিয়েছে, তা ডেটাবেসে সংরক্ষণের উপযোগী করে তোলা।

---

১০৬.১.२ 🎯 Cleaning Methods কেন গুরুত্বপূর্ণ?

Cleaning Methods-এর গুরুত্ব অপরিসীম, কারণ:

১. 🧹 ডেটা পরিষ্কার – অপ্রয়োজনীয় স্পেস, ক্যারেক্টার বাদ দেয়
२. 🔄 ডেটা রূপান্তর – ডেটাকে সঠিক ফরম্যাটে রূপান্তর করে
३. 📊 ডেটা নরমালাইজেশন – ডেটাকে ইউনিক ফরম্যাটে আনে (যেমন সব ইমেইল ছোট হাতের)
४. 🔗 ডেটা একত্রিতকরণ – একাধিক ফিল্ডের ডেটা একত্রিত করে
५. 🛡️ নিরাপত্তা – ইনজেকশন আক্রমণ প্রতিরোধ করে
६. 📋 ডেটা ইন্টিগ্রিটি – ডেটাবেসে সঠিক ডেটা সংরক্ষণ নিশ্চিত করে

---

১০৬.১.३ 🔄 Cleaning vs Validation

Cleaning Validation
ডেটা পরিষ্কার ও প্রস্তুত করে ডেটা যাচাই করে
ডেটা রূপান্তর, ট্রিম, ফরম্যাটিং ডেটা সঠিক কিনা চেক
"কীভাবে ডেটা সংরক্ষণ করব?" "ডেটা কি সঠিক?"
clean_<field>(), clean() clean_<field>(), clean()
সব সময় ডেটা পরিবর্তন করে শুধু চেক করে, পরিবর্তন করে না

গুরুত্বপূর্ণ: Cleaning এবং Validation একসাথে চলে। clean_<field>() এবং clean() মেথডগুলো উভয় কাজ করে—ভ্যালিডেটও করে, আবার ক্লিনও করে।

---

১০৬.২ cleaned_data কী?

১০৬.২.१ 📋 cleaned_data-এর পরিচয়

cleaned_data হলো একটি Python ডিকশনারি (Dictionary) যা ফর্মের ভ্যালিডেটেড ও ক্লিন ডেটা ধারণ করে। যখন আপনি form.is_valid() কল করেন, তখন Django সব ফিল্ডের ডেটা ভ্যালিডেট ও ক্লিন করে এবং cleaned_data-তে সংরক্ষণ করে।

সহজ ভাষায়: cleaned_data হলো ফর্মের "পাকা ডেটা" —ইউজার যা দিয়েছে, তা পরীক্ষা-নিরীক্ষা করে পাকা করা হয়েছে, এখন ব্যবহারের জন্য প্রস্তুত।

```python
# views.py
def contact_view(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            # ✅ cleaned_data থেকে ক্লিন ডেটা নেওয়া
            name = form.cleaned_data['name']        # "John Doe" (ট্রিম করা)
            email = form.cleaned_data['email']      # "john@example.com" (ছোট হাতের)
            message = form.cleaned_data['message']  # "Hello" (ট্রিম করা)
            
            # ❌ raw ডেটা ব্যবহার করবেন না
            # raw_name = request.POST.get('name')  # "  John Doe  " (অপরিষ্কার)
            
            # এখন ডেটা ব্যবহার করুন
            send_email(name, email, message)
```

---

১০৬.২.२ 📊 cleaned_data-এর বৈশিষ্ট্য

বৈশিষ্ট্য বর্ণনা
টাইপ Python Dictionary
কী (Key) ফিল্ডের নাম
মান (Value) ক্লিন ও ভ্যালিডেটেড ডেটা
অ্যাক্সেস form.cleaned_data['field_name']
নিরাপত্তা শুধু ভ্যালিড ফিল্ড থাকে
ব্যবহার ডেটা প্রসেসিং, ডেটাবেস সেভ

---

১০৬.৩ clean_<field>() মেথড

১০৬.৩.१ 🧹 clean_<field>() দিয়ে ফিল্ড ক্লিন করা

clean_<field>() মেথড একটি নির্দিষ্ট ফিল্ডের ডেটা পরিষ্কার ও প্রস্তুত করে। এই মেথডের নাম হতে হবে clean_ + ফিল্ডের নাম।

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea)
    
    # 🧹 Field cleaning for 'name'
    def clean_name(self):
        """
        ✅ Clean the name field:
        1. Remove extra spaces
        2. Capitalize each word
        """
        # 1️⃣ ফিল্ডের মান পাওয়া
        name = self.cleaned_data.get('name')
        
        # 2️⃣ শুরু-শেষের স্পেস ট্রিম করা
        name = name.strip()
        
        # 3️⃣ একাধিক স্পেসকে একক স্পেসে রূপান্তর
        import re
        name = re.sub(r'\s+', ' ', name)
        
        # 4️⃣ প্রতিটি শব্দের প্রথম অক্ষর বড় হাতের
        name = name.title()
        
        # 5️⃣ ক্লিন ডেটা রিটার্ন
        return name
    
    # 🧹 Field cleaning for 'email'
    def clean_email(self):
        """
        ✅ Clean the email field:
        1. Remove spaces
        2. Convert to lowercase
        3. Strip domain
        """
        email = self.cleaned_data.get('email')
        
        # 1️⃣ স্পেস বাদ দেওয়া
        email = email.strip()
        
        # 2️⃣ সব অক্ষর ছোট হাতের করা
        email = email.lower()
        
        # 3️⃣ ক্লিন ডেটা রিটার্ন
        return email
    
    # 🧹 Field cleaning for 'message'
    def clean_message(self):
        """
        ✅ Clean the message field:
        1. Remove extra spaces
        2. Remove special characters (optional)
        """
        message = self.cleaned_data.get('message')
        
        # 1️⃣ শুরু-শেষের স্পেস ট্রিম
        message = message.strip()
        
        # 2️⃣ একাধিক নিউলাইনকে একক নিউলাইনে রূপান্তর
        import re
        message = re.sub(r'\n\s*\n', '\n\n', message)
        
        # 3️⃣ অতিরিক্ত স্পেস ট্রিম
        message = re.sub(r' +', ' ', message)
        
        # 4️⃣ ক্লিন ডেটা রিটার্ন
        return message
```

───────────

📖 clean_name() মেথডের লাইন-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 7: def clean_name(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: name ফিল্ডের জন্য ক্লিনিং মেথড ডিফাইন করা।

⚙️ এই লাইন কী করে:

· clean_name – ফিল্ডের নাম (clean_ + field_name)
· self – ফর্ম ইনস্ট্যান্স
· এই মেথডটি is_valid() কলের সময় স্বয়ংক্রিয়ভাবে চলে

───────────
📝 Line 7-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: def – 🔤 ফাংশন ডিফাইন করার কীওয়ার্ড
Word 2: clean_name – 📛 ফিল্ডের নাম (clean_ + field_name)
Word 3: (self) – 🧬 ফর্ম ইনস্ট্যান্স রেফারেন্স

───────────────────────────────────────────────────────────────────────

📌 Line 11: name = self.cleaned_data.get('name')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: cleaned_data থেকে name ফিল্ডের মান পাওয়া।

⚙️ এই লাইন কী করে:

· self.cleaned_data – ফর্মের ক্লিন ডেটা ডিকশনারি
· .get('name') – name ফিল্ডের মান
· name ভেরিয়েবলে সংরক্ষণ

⚠️ এই লাইন না থাকলে: ফিল্ডের মান পাওয়া যেত না; ক্লিনিং করা সম্ভব হতো না।

───────────
📝 Line 11-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: name – 📛 ভেরিয়েবল
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: self.cleaned_data – 📋 ফর্মের ক্লিন ডেটা
Word 4: .get('name') – 🔍 name ফিল্ডের মান

───────────────────────────────────────────────────────────────────────

📌 Line 14: name = name.strip()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: name-এর শুরু ও শেষের স্পেস বাদ দেওয়া।

⚙️ এই লাইন কী করে:

· strip() মেথড কল করে
· শুরু ও শেষের স্পেস, ট্যাব, নিউলাইন বাদ দেয়
· "  John Doe  " → "John Doe"

⚠️ এই লাইন না থাকলে: ডেটাবেসে অপ্রয়োজনীয় স্পেস সংরক্ষিত হতো।

───────────
📝 Line 14-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: name – 📛 ভেরিয়েবল (আপডেট)
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: name.strip() – 🧹 শুরু-শেষের স্পেস বাদ

───────────────────────────────────────────────────────────────────────

📌 Line 17: import re এবং name = re.sub(r'\s+', ' ', name)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: একাধিক স্পেসকে একক স্পেসে রূপান্তর করা।

⚙️ এই লাইন কী করে:

· re মডিউল ইম্পোর্ট করে (রেগুলার এক্সপ্রেশন)
· re.sub(r'\s+', ' ', name) – একাধিক স্পেসকে একক স্পেসে রূপান্তর
· "John    Doe" → "John Doe"

⚠️ এই লাইন না থাকলে: একাধিক স্পেস সংরক্ষিত হতো।

───────────
📝 Line 17-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: import re – 🔧 রেগুলার এক্সপ্রেশন মডিউল
Word 2: re.sub – 🔄 রিপ্লেসমেন্ট ফাংশন
Word 3: r'\s+' – 🔍 এক বা একাধিক স্পেস
Word 4: ' ' – 🔄 একক স্পেস
Word 5: name – 📛 ইনপুট স্ট্রিং

───────────────────────────────────────────────────────────────────────

📌 Line 20: name = name.title()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: প্রতিটি শব্দের প্রথম অক্ষর বড় হাতের করা।

⚙️ এই লাইন কী করে:

· title() মেথড কল করে
· প্রতিটি শব্দের প্রথম অক্ষর বড় হাতের, বাকি ছোট হাতের
· "john doe" → "John Doe"

⚠️ এই লাইন না থাকলে: নাম ছোট হাতের থাকত (ডেটা নরমালাইজড হতো না)।

───────────
📝 Line 20-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: name – 📛 ভেরিয়েবল (আপডেট)
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: name.title() – 🔤 প্রতিটি শব্দের প্রথম অক্ষর বড়

───────────────────────────────────────────────────────────────────────

📌 Line 23: return name
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ক্লিন ডেটা রিটার্ন করা।

⚠️ এই লাইন না থাকলে: ক্লিন ডেটা সংরক্ষণ হতো না; cleaned_data-তে পুরোনো ডেটা থাকত।

───────────

১০৬.৩.२ 🧹 clean_<field>()-এ ডেটা ট্রান্সফর্মেশন

```python
class UserForm(forms.Form):
    username = forms.CharField(max_length=150)
    phone = forms.CharField(max_length=20)
    website = forms.URLField(required=False)
    
    # 🧹 username ক্লিনিং
    def clean_username(self):
        """
        ✅ Clean username:
        1. Remove spaces
        2. Convert to lowercase
        3. Replace spaces with underscores
        """
        username = self.cleaned_data.get('username')
        
        # 1️⃣ স্পেস ট্রিম
        username = username.strip()
        
        # 2️⃣ সব অক্ষর ছোট হাতের
        username = username.lower()
        
        # 3️⃣ স্পেসকে আন্ডারস্কোরে রূপান্তর
        username = username.replace(' ', '_')
        
        # 4️⃣ শুধু alphanumeric এবং underscore অনুমোদিত
        import re
        username = re.sub(r'[^a-z0-9_]', '', username)
        
        return username
    
    # 🧹 phone ক্লিনিং
    def clean_phone(self):
        """
        ✅ Clean phone number:
        1. Remove spaces, dashes, parentheses
        2. Keep only digits
        3. Add country code if missing
        """
        phone = self.cleaned_data.get('phone')
        
        # 1️⃣ স্পেস ট্রিম
        phone = phone.strip()
        
        # 2️⃣ শুধু ডিজিট রাখি
        import re
        phone = re.sub(r'\D', '', phone)
        
        # 3️⃣ কান্ট্রি কোড যোগ (যদি না থাকে)
        if not phone.startswith('88'):
            phone = '88' + phone
        
        return phone
    
    # 🧹 website ক্লিনিং
    def clean_website(self):
        """
        ✅ Clean website URL:
        1. Remove spaces
        2. Add https:// if missing
        3. Remove trailing slash
        """
        website = self.cleaned_data.get('website')
        
        if website:
            # 1️⃣ স্পেস ট্রিম
            website = website.strip()
            
            # 2️⃣ http:// বা https:// যোগ (যদি না থাকে)
            if not website.startswith(('http://', 'https://')):
                website = 'https://' + website
            
            # 3️⃣ শেষের স্ল্যাশ বাদ
            if website.endswith('/'):
                website = website[:-1]
        
        return website
```

───────────

১০৬.৪ clean() মেথড

১০৬.৪.१ 🔄 clean() দিয়ে ফর্ম ক্লিন করা

clean() মেথড ফর্ম-লেভেল ক্লিনিং করে, যা একাধিক ফিল্ডের ডেটা একত্রিত করে বা সম্পর্ক তৈরি করে।

```python
class RegistrationForm(forms.Form):
    first_name = forms.CharField(max_length=30)
    last_name = forms.CharField(max_length=30)
    email = forms.EmailField()
    password = forms.CharField(widget=forms.PasswordInput)
    confirm_password = forms.CharField(widget=forms.PasswordInput)
    
    # 🔄 Form-level cleaning
    def clean(self):
        """
        ✅ Clean the entire form:
        1. Combine first_name and last_name into full_name
        2. Check if passwords match
        3. Create a username from email
        """
        # 1️⃣ প্যারেন্টের clean() কল
        cleaned_data = super().clean()
        
        # 2️⃣ ফিল্ডের মান পাওয়া
        first_name = cleaned_data.get('first_name')
        last_name = cleaned_data.get('last_name')
        email = cleaned_data.get('email')
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')
        
        # 3️⃣ full_name তৈরি করা (first_name + last_name)
        if first_name and last_name:
            full_name = f"{first_name} {last_name}"
            cleaned_data['full_name'] = full_name  # ✅ নতুন ফিল্ড যোগ
        
        # 4️⃣ পাসওয়ার্ড মিল চেক
        if password and confirm_password and password != confirm_password:
            self.add_error('confirm_password', 'Passwords do not match.')
        
        # 5️⃣ email থেকে username তৈরি
        if email:
            username = email.split('@')[0]  # email এর আগের অংশ
            # অবৈধ ক্যারেক্টার বাদ
            import re
            username = re.sub(r'[^a-zA-Z0-9_]', '', username)
            cleaned_data['username'] = username  # ✅ নতুন ফিল্ড যোগ
        
        # 6️⃣ ক্লিন ডেটা রিটার্ন
        return cleaned_data
```

───────────

📖 clean() মেথডের লাইন-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 7: def clean(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ফর্ম-লেভেল ক্লিনিং মেথড ডিফাইন করা।

⚙️ এই লাইন কী করে:

· clean – ফর্ম-লেভেল ক্লিনিং মেথড
· এই মেথডটি is_valid() কলের সময় স্বয়ংক্রিয়ভাবে চলে
· সব ফিল্ডের clean_<field>() মেথডের পরে চলে

───────────

📌 Line 11: cleaned_data = super().clean()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: প্যারেন্টের clean() মেথড কল করা।

⚙️ এই লাইন কী করে:

· super().clean() – প্যারেন্ট ক্লাসের clean() কল
· সব ফিল্ডের ক্লিন ডেটা পায়
· cleaned_data ভেরিয়েবলে সংরক্ষণ

⚠️ এই লাইন না থাকলে: প্যারেন্টের ক্লিনিং কাজ হতো না।

───────────

📌 Line 14-18: ফিল্ডের মান পাওয়া
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ক্লিন ডেটা থেকে ফিল্ডের মান পাওয়া।

```python
first_name = cleaned_data.get('first_name')
last_name = cleaned_data.get('last_name')
email = cleaned_data.get('email')
password = cleaned_data.get('password')
confirm_password = cleaned_data.get('confirm_password')
```

───────────

📌 Line 21-23: full_name তৈরি করা
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: first_name এবং last_name একত্রিত করে full_name তৈরি করা।

⚙️ এই লাইন কী করে:

· f"{first_name} {last_name}" – ফরম্যাটেড স্ট্রিং
· cleaned_data['full_name'] – নতুন ফিল্ড যোগ
· ডেটাবেসে বা অন্যান্য জায়গায় ব্যবহারের জন্য

⚠️ এই লাইন না থাকলে: full_name আলাদাভাবে তৈরি করতে হতো।

───────────
📝 Line 21-23-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: if first_name and last_name: – 🔍 দুটো ফিল্ড আছে কিনা
Word 2: full_name = f"{first_name} {last_name}" – 🔗 first_name + last_name
Word 3: cleaned_data['full_name'] = full_name – 📋 cleaned_data-তে যোগ

───────────────────────────────────────────────────────────────────────

📌 Line 26-28: পাসওয়ার্ড মিল চেক
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: পাসওয়ার্ড এবং কনফার্ম পাসওয়ার্ড মিলে কিনা চেক করা।

⚙️ এই লাইন কী করে:

· password and confirm_password – দুটোই আছে কিনা
· password != confirm_password – মিলে না কিনা
· self.add_error() – confirm_password ফিল্ডে এরর যোগ

───────────

📌 Line 31-35: email থেকে username তৈরি
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: email থেকে username তৈরি করা।

⚙️ এই লাইন কী করে:

· email.split('@')[0] – @ এর আগের অংশ
· re.sub(r'[^a-zA-Z0-9_]', '', username) – অবৈধ ক্যারেক্টার বাদ
· cleaned_data['username'] = username – cleaned_data-তে যোগ

───────────

📌 Line 38: return cleaned_data
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ক্লিন ডেটা রিটার্ন করা।

⚠️ এই লাইন না থাকলে: ক্লিন ডেটা সংরক্ষণ হতো না।

───────────

১০৬.৫ ডেটা ট্রান্সফর্মেশন ও নরমালাইজেশন

১০৬.৫.१ 🔄 ডেটা ট্রান্সফর্মেশনের উদাহরণ

```python
class ProductForm(forms.Form):
    name = forms.CharField(max_length=200)
    sku = forms.CharField(max_length=50)
    price = forms.DecimalField(max_digits=10, decimal_places=2)
    tags = forms.CharField(required=False)
    
    # 🧹 name ক্লিনিং: ট্রিম ও টাইটেল কেস
    def clean_name(self):
        name = self.cleaned_data.get('name')
        name = name.strip()
        name = name.title()
        return name
    
    # 🧹 sku ক্লিনিং: বড় হাতের অক্ষরে রূপান্তর
    def clean_sku(self):
        sku = self.cleaned_data.get('sku')
        sku = sku.strip()
        sku = sku.upper()  # সব অক্ষর বড় হাতের
        sku = sku.replace(' ', '-')  # স্পেসকে হাইফেনে রূপান্তর
        return sku
    
    # 🧹 price ক্লিনিং: ডেসিমাল ফরম্যাট
    def clean_price(self):
        price = self.cleaned_data.get('price')
        if price is not None:
            # ২ দশমিক স্থানে রূপান্তর
            price = round(price, 2)
        return price
    
    # 🧹 tags ক্লিনিং: কমা দিয়ে পৃথক করা ট্যাগ
    def clean_tags(self):
        tags = self.cleaned_data.get('tags')
        if tags:
            tags = tags.strip()
            # কমা দিয়ে পৃথক করে লিস্টে রূপান্তর
            tags_list = [tag.strip() for tag in tags.split(',') if tag.strip()]
            # cleaned_data-তে লিস্ট সংরক্ষণ
            self.cleaned_data['tags_list'] = tags_list
            # স্ট্রিং আকারে রিটার্ন
            return ', '.join(tags_list)
        return ''
```

───────────

১০৬.৫.२ 📊 ডেটা নরমালাইজেশনের উদাহরণ

```python
class NormalizationForm(forms.Form):
    email = forms.EmailField()
    phone = forms.CharField(max_length=20)
    country = forms.CharField(max_length=100)
    date = forms.DateField()
    
    # 🧹 email নরমালাইজেশন: ছোট হাতের, স্পেস বাদ
    def clean_email(self):
        email = self.cleaned_data.get('email')
        email = email.strip()
        email = email.lower()  # সব অক্ষর ছোট হাতের
        # Gmail-এর জন্য ডট ও প্লাস উপেক্ষা
        if '@gmail.com' in email:
            local, domain = email.split('@')
            local = local.replace('.', '')  # ডট বাদ
            if '+' in local:
                local = local.split('+')[0]  # প্লাসের পরের অংশ বাদ
            email = f"{local}@{domain}"
        return email
    
    # 🧹 phone নরমালাইজেশন: E.164 ফরম্যাট
    def clean_phone(self):
        phone = self.cleaned_data.get('phone')
        phone = phone.strip()
        import re
        digits = re.sub(r'\D', '', phone)  # শুধু ডিজিট
        if len(digits) == 11 and digits.startswith('0'):
            digits = '88' + digits[1:]  # ০ বাদ দিয়ে ৮৮ যোগ
        elif len(digits) == 10:
            digits = '88' + digits
        return digits
    
    # 🧹 country নরমালাইজেশন: স্ট্যান্ডার্ড নাম
    def clean_country(self):
        country = self.cleaned_data.get('country')
        country = country.strip()
        country = country.title()  # টাইটেল কেস
        
        # দেশের নাম স্ট্যান্ডার্ডাইজেশন
        country_map = {
            'Us': 'United States',
            'Usa': 'United States',
            'U.s.a.': 'United States',
            'Uk': 'United Kingdom',
            'U.k.': 'United Kingdom',
            'Bd': 'Bangladesh',
        }
        return country_map.get(country, country)
    
    # 🧹 date নরমালাইজেশন: YYYY-MM-DD ফরম্যাট
    def clean_date(self):
        date = self.cleaned_data.get('date')
        # Django ইতিমধ্যে DateField-এ কনভার্ট করে
        # আমরা শুধু ফরম্যাট চেক করি
        if date:
            # strftime ব্যবহার করে ফরম্যাট চেক
            date_str = date.strftime('%Y-%m-%d')
        return date
```

───────────

১০৬.৬ Skillion প্রজেক্টে Cleaning Methods-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Cleaning Methods-এর ব্যবহার:

```python
# courses/forms.py
from django import forms
import re

class CourseForm(forms.Form):
    title = forms.CharField(max_length=200)
    description = forms.CharField(widget=forms.Textarea)
    price = forms.DecimalField(max_digits=10, decimal_places=2)
    tags = forms.CharField(required=False)
    slug = forms.SlugField(required=False)
    
    # 🧹 title ক্লিনিং
    def clean_title(self):
        """
        ✅ Clean course title:
        1. Remove extra spaces
        2. Capitalize each word
        3. Remove special characters (except basic)
        """
        title = self.cleaned_data.get('title')
        
        # 1️⃣ ট্রিম
        title = title.strip()
        
        # 2️⃣ একাধিক স্পেসকে একক স্পেসে
        title = re.sub(r'\s+', ' ', title)
        
        # 3️⃣ টাইটেল কেস
        title = title.title()
        
        # 4️⃣ অবাঞ্ছিত ক্যারেক্টার বাদ
        title = re.sub(r'[^a-zA-Z0-9\s\-:,.()]', '', title)
        
        return title
    
    # 🧹 description ক্লিনিং
    def clean_description(self):
        """
        ✅ Clean course description:
        1. Remove extra spaces
        2. Normalize line breaks
        3. Remove HTML tags
        """
        description = self.cleaned_data.get('description')
        
        # 1️⃣ ট্রিম
        description = description.strip()
        
        # 2️⃣ একাধিক নিউলাইনকে দুই নিউলাইনে
        description = re.sub(r'\n\s*\n', '\n\n', description)
        
        # 3️⃣ HTML ট্যাগ বাদ (সাধারণ)
        description = re.sub(r'<[^>]+>', '', description)
        
        return description
    
    # 🧹 price ক্লিনিং
    def clean_price(self):
        """
        ✅ Clean price:
        1. Round to 2 decimal places
        2. Ensure non-negative
        """
        price = self.cleaned_data.get('price')
        
        if price is not None:
            # ২ দশমিক স্থানে রাউন্ড
            price = round(price, 2)
            
            # নেগেটিভ চেক (ভ্যালিডেশন ও ক্লিনিং)
            if price < 0:
                price = 0.00
        
        return price
    
    # 🧹 tags ক্লিনিং
    def clean_tags(self):
        """
        ✅ Clean tags:
        1. Split by comma
        2. Strip each tag
        3. Convert to lowercase
        4. Remove duplicates
        """
        tags = self.cleaned_data.get('tags')
        
        if tags:
            # 1️⃣ কমা দিয়ে পৃথক
            tags_list = [tag.strip() for tag in tags.split(',') if tag.strip()]
            
            # 2️⃣ ছোট হাতের
            tags_list = [tag.lower() for tag in tags_list]
            
            # 3️⃣ ডুপ্লিকেট বাদ
            tags_list = list(dict.fromkeys(tags_list))
            
            # 4️⃣ cleaned_data-তে লিস্ট সংরক্ষণ
            self.cleaned_data['tags_list'] = tags_list
            
            # 5️⃣ স্ট্রিং আকারে রিটার্ন
            return ', '.join(tags_list)
        
        return ''
    
    # 🧹 slug ক্লিনিং (স্বয়ংক্রিয় তৈরি)
    def clean_slug(self):
        """
        ✅ Clean slug:
        1. If not provided, generate from title
        2. Convert to lowercase
        3. Replace spaces with hyphens
        4. Remove special characters
        """
        slug = self.cleaned_data.get('slug')
        title = self.cleaned_data.get('title')
        
        if not slug and title:
            # title থেকে slug তৈরি
            slug = title.lower()
            slug = re.sub(r'[^a-z0-9\s-]', '', slug)  # শুধু alphanumeric, space, hyphen
            slug = re.sub(r'\s+', '-', slug)  # স্পেসকে হাইফেনে
            slug = re.sub(r'-+', '-', slug)  # একাধিক হাইফেনকে একক হাইফেনে
            slug = slug.strip('-')  # শুরু-শেষের হাইফেন বাদ
        
        return slug

class ReviewForm(forms.Form):
    rating = forms.IntegerField(min_value=1, max_value=5)
    comment = forms.CharField(widget=forms.Textarea)
    
    # 🧹 comment ক্লিনিং
    def clean_comment(self):
        """
        ✅ Clean review comment:
        1. Remove extra spaces
        2. Remove profanity (simple)
        3. Normalize line breaks
        """
        comment = self.cleaned_data.get('comment')
        
        # 1️⃣ ট্রিম
        comment = comment.strip()
        
        # 2️⃣ অতিরিক্ত স্পেস বাদ
        comment = re.sub(r'\s+', ' ', comment)
        
        # 3️⃣ প্রফানিটি ফিল্টার (সিম্পল)
        profanity_list = ['badword1', 'badword2', 'curse']
        for word in profanity_list:
            if word in comment.lower():
                comment = comment.replace(word, '****')
        
        return comment

class EnrollmentForm(forms.Form):
    promo_code = forms.CharField(required=False, max_length=20)
    
    # 🧹 promo_code ক্লিনিং
    def clean_promo_code(self):
        """
        ✅ Clean promo code:
        1. Remove spaces
        2. Convert to uppercase
        3. Validate format
        """
        promo_code = self.cleaned_data.get('promo_code')
        
        if promo_code:
            # 1️⃣ ট্রিম
            promo_code = promo_code.strip()
            
            # 2️⃣ বড় হাতের
            promo_code = promo_code.upper()
            
            # 3️⃣ স্পেস বাদ
            promo_code = promo_code.replace(' ', '')
            
            # 4️⃣ ফরম্যাট চেক (ভ্যালিডেশন ও ক্লিনিং)
            if not re.match(r'^[A-Z0-9]{4,20}$', promo_code):
                self.add_error('promo_code', 'Invalid promo code format.')
        
        return promo_code
```

───────────

📝 সারাংশ (Summary)

• 🧹 Cleaning Methods ডেটা পরিষ্কার ও প্রস্তুত করে ডেটাবেস সংরক্ষণের উপযোগী করে
• 📋 cleaned_data হলো ফর্মের ভ্যালিডেটেড ও ক্লিন ডেটার ডিকশনারি
• ✅ clean_<field>() – একটি নির্দিষ্ট ফিল্ডের ডেটা ক্লিন করে
• 🔄 clean() – ফর্ম-লেভেল ডেটা ক্লিন করে (একাধিক ফিল্ড)
• 🛠️ ডেটা ট্রান্সফর্মেশন – ডেটার ফরম্যাট পরিবর্তন (যেমন ট্রিম, কেস পরিবর্তন)
• 📊 ডেটা নরমালাইজেশন – ডেটাকে ইউনিক ফরম্যাটে আনা
• 🔗 ডেটা একত্রিতকরণ – একাধিক ফিল্ডের ডেটা একত্রিত করে নতুন ফিল্ড তৈরি
• 💼 Skillion-এ Cleaning: টাইটেল ক্লিনিং, ট্যাগ ক্লিনিং, স্লাগ জেনারেশন, কমেন্ট ক্লিনিং

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ clean_<field>()-এ return না করা – ক্লিন ডেটা সংরক্ষণ হয় না। ✅ সমাধান: সব সময় return দিন।

২. ❌ clean() মেথডে super() না কল করা – প্যারেন্টের clean() কাজ করে না। ✅ সমাধান: super().clean() কল করুন।

৩. ❌ cleaned_data-তে নতুন ফিল্ড যোগ করতে ভুলে যাওয়া – নতুন ফিল্ড cleaned_data-তে থাকে না। ✅ সমাধান: cleaned_data['new_field'] = value দিন।

৪. ❌ মিউটেবল ডেটা পরিবর্তন করা – লিস্ট বা ডিকশনারি পরিবর্তন করলে সমস্যা। ✅ সমাধান: কপি করে কাজ করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 🧹 সব সময় strip() ব্যবহার করুন – শুরু-শেষের স্পেস বাদ দিতে।

```python
name = name.strip()
```

२. 🔤 কেস নরমালাইজ করুন – ইমেইল ছোট হাতের, নাম টাইটেল কেস।

```python
email = email.lower()
name = name.title()
```

३. 🔗 একাধিক ফিল্ড একত্রিত করুন – full_name বা username তৈরি করতে।

```python
full_name = f"{first_name} {last_name}"
cleaned_data['full_name'] = full_name
```

४. 🔄 cleaned_data-তে নতুন ফিল্ড যোগ করুন – পরবর্তী ব্যবহারের জন্য।

```python
cleaned_data['username'] = username
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🧹 Cleaning Methods কী এবং কেন ব্যবহার করবেন?

উত্তর: Cleaning Methods ডেটা পরিষ্কার ও প্রস্তুত করে ডেটাবেস সংরক্ষণের উপযোগী করে। এটি ডেটা ট্রিম, কেস পরিবর্তন, ফরম্যাটিং ইত্যাদি করে।

---

প্রশ্ন ২: 📋 cleaned_data কী?

উত্তর: cleaned_data হলো ফর্মের ভ্যালিডেটেড ও ক্লিন ডেটার ডিকশনারি। এটি form.is_valid() কলের পরে তৈরি হয়।

---

প্রশ্ন ৩: ✅ clean_<field>() এবং clean() মেথডের মধ্যে পার্থক্য কী?

উত্তর: clean_<field>() একটি নির্দিষ্ট ফিল্ডের ডেটা ক্লিন করে। clean() ফর্ম-লেভেল ডেটা ক্লিন করে, যা একাধিক ফিল্ডের মধ্যে সম্পর্ক তৈরি করে।

---

প্রশ্ন ৪: 🔄 cleaned_data-তে কীভাবে নতুন ফিল্ড যোগ করবেন?

উত্তর: clean() মেথডে cleaned_data['new_field'] = value ব্যবহার করে নতুন ফিল্ড যোগ করা যায়।

---

প্রশ্ন ৫: 🛠️ ডেটা ট্রান্সফর্মেশন কী?

উত্তর: ডেটা ট্রান্সফর্মেশন হলো ডেটার ফরম্যাট পরিবর্তন করা, যেমন স্পেস ট্রিম করা, কেস পরিবর্তন করা, বা স্পেসকে আন্ডারস্কোরে রূপান্তর করা।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০৭-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই