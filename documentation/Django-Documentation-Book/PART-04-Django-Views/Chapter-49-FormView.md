অধ্যায় ৪৯: FormView

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে DeleteView সম্পর্কে বিস্তারিত জানলাম। এখন আমরা FormView সম্পর্কে বিস্তারিত জানবো। FormView হলো Django-র একটি Class-Based View যা ফর্ম (Form) রেন্ডার করে এবং প্রসেস করে। এটি Model-ভিত্তিক না হয়ে সাধারণ ফর্মের জন্য ব্যবহৃত হয়। এই অধ্যায়ে আমরা FormView-এর প্রতিটি দিক, প্রতিটি প্যারামিটার, এবং প্রতিটি অপশন বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• FormView কী এবং কেন এটি দরকার
• FormView-এর মৌলিক কাঠামো
• form_class Attribute
• template_name Attribute
• success_url Attribute
• get_form() Method
• get_form_kwargs() Method
• get_initial() Method
• form_valid() Method
• form_invalid() Method
• get_context_data() Method
• get_success_url() Method
• FormView-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৪৯.১ FormView কী?

৪৯.১.১ FormView-এর সংজ্ঞা

FormView হলো Django-র একটি Class-Based View যা ফর্ম (Form) রেন্ডার করে এবং প্রসেস করে। এটি django.views.generic.FormView ক্লাস থেকে Inheritance নেয়। এটি Model-ভিত্তিক নয়, তাই এটি ডেটাবেসে ডেটা সেভ করে না—আপনাকে নিজে সেভ করতে হবে।

সহজ ভাষায়: FormView হলো একটি ফর্ম হ্যান্ডলার যা ফর্ম দেখায়, ডেটা ভ্যালিডেট করে, এবং সফল হলে Redirect করে।

৪৯.১.2 FormView-এর সাদৃশ্য (Analogy)

FormView বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি অনলাইন ফর্ম পূরণ করছেন—কন্টাক্ট ফর্ম, সার্ভে ফর্ম, বা নিউজলেটার সাবস্ক্রিপশন। ফর্মটি দেখায়, আপনি ডেটা দেন, ভ্যালিডেশন হয়, এবং সফল হলে একটি ধন্যবাদ পেজ দেখায়।

FormView ঠিক তেমনই—এটি একটি ফর্ম হ্যান্ডেল করে কিন্তু ডেটাবেসে সেভ করার কাজটি আপনাকে করতে হয়।

৪৯.১.3 FormView-এর বৈশিষ্ট্য

বৈশিষ্ট্য বিবরণ
No Model Model-ভিত্তিক নয়
Form Rendering ফর্ম রেন্ডার করে
Data Validation ডেটা ভ্যালিডেট করে
Custom Processing ডেটা প্রসেস করার স্বাধীনতা
Redirect সফল হলে Redirect করে
Error Handling ভুল হলে ফর্ম ফিরিয়ে দেয়

৪৯.১.4 FormView-এর ব্যবহার

ব্যবহার উদাহরণ
Contact Form যোগাযোগ ফর্ম
Newsletter Signup নিউজলেটার সাবস্ক্রিপশন
Search Form সার্চ ফর্ম
Email Form ইমেইল পাঠানোর ফর্ম
Settings Form সেটিংস ফর্ম

---

৪৯.2 FormView-এর মৌলিক কাঠামো

৪৯.২.১ একটি সাধারণ FormView

```python
# views.py
from django.views.generic import FormView
from django.urls import reverse_lazy
from django.contrib import messages
from .forms import ContactForm

class ContactView(FormView):
    """
    Contact Form View.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def form_valid(self, form):
        """
        Form Valid হলে কাজ করে।
        """
        # Form Data
        name = form.cleaned_data['name']
        email = form.cleaned_data['email']
        message = form.cleaned_data['message']
        
        # Email পাঠানো
        send_contact_email(name, email, message)
        
        # Success Message
        messages.success(self.request, 'Your message has been sent!')
        
        return super().form_valid(form)

# urls.py
from django.urls import path
from .views import ContactView

urlpatterns = [
    path('contact/', ContactView.as_view(), name='contact'),
]
```

৪৯.২.2 FormView-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from django.views.generic import FormView
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
FormView ক্লাস ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
django.views.generic মডিউল থেকে FormView ক্লাস ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
FormView ব্যবহার করা যেত না।

🧠 Internal Django Behaviour:
FormView ক্লাস django.views.generic.edit.FormView-এ সংজ্ঞায়িত। এটি django.views.generic.edit.FormMixin এবং django.views.generic.base.TemplateResponseMixin থেকে Inheritance নেয়।

Class Hierarchy:

```
FormView
├── FormMixin
│   ├── get_form()
│   ├── get_form_kwargs()
│   ├── get_initial()
│   ├── form_valid()
│   └── form_invalid()
├── TemplateResponseMixin
│   └── render_to_response()
└── View
    └── dispatch()
```

───────────
Word 1: from
━━━━━━━━━━━━━━━
অর্থ: থেকে
উদ্দেশ্য: মডিউল থেকে ইম্পোর্ট করার জন্য

───────────
Word 2: django.views.generic
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Generic Views
উদ্দেশ্য: Generic CBVs ধারণ করে

───────────
Word 3: import FormView
━━━━━━━━━━━━━━━━━━━━━
অর্থ: FormView ক্লাস
উদ্দেশ্য: ফর্ম রেন্ডার ও প্রসেস করার জন্য

───────────
Line 2: from django.urls import reverse_lazy
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Lazy URL Reverse-এর জন্য।

───────────
Line 3: from django.contrib import messages
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Message Framework ইম্পোর্ট করার জন্য।

───────────
Lines 5-9: class ContactView(FormView):
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
একটি View তৈরি করার জন্য যা Contact Form হ্যান্ডেল করবে।

⚙️ এই লাইন কী করে (What this line does):
ContactView নামে একটি Class তৈরি করে যা FormView থেকে Inheritance নেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
View থাকত না।

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস
উদ্দেশ্য: Class তৈরি করার জন্য

───────────
Word 2: ContactView
━━━━━━━━━━━━━━━━━━━
অর্থ: View-এর নাম
উদ্দেশ্য: View শনাক্ত করার জন্য
Naming Convention: PascalCase, শেষে View

───────────
Word 3: (FormView)
━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: FormView থেকে Inheritance নেওয়ার জন্য

───────────
Lines 6-7: """ ... """
───────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Class-এর ডকুমেন্টেশন।

───────────
Line 8: form_class = ContactForm
────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Form ব্যবহার করতে হবে তা নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
form_class Class Attribute সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
FormView জানত না কোন Form রেন্ডার করতে হবে।

───────────
Word 1: form_class
━━━━━━━━━━━━━━━━━━
অর্থ: Form Class
উদ্দেশ্য: কোন Form ব্যবহার করতে হবে তা নির্ধারণ করে
Type: Form Class

───────────
Line 9: template_name = 'pages/contact.html'
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
কোন Template রেন্ডার করতে হবে তা নির্ধারণ করার জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
FormView জানত না কোন Template ব্যবহার করতে হবে।

───────────
Line 10: success_url = reverse_lazy('home')
────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করার জন্য।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
get_success_url() Method ব্যবহার করত, না থাকলে Error।

───────────
Lines 12-21: def form_valid(self, form):
────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Form Valid হলে কাজ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
Form Data প্রসেস করে এবং Email পাঠায়।

⚠️ **এই লাইন না থাকলে কী হতো (What would happen without it):)
Default form_valid() চলত (শুধু Redirect করত)।

───────────
Word 1: form_valid
━━━━━━━━━━━━━━━━━━━
অর্থ: Form Valid
উদ্দেশ্য: Form Valid হলে কাজ করার জন্য

───────────
Line 14-16: name = form.cleaned_data['name']
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Cleaned Data
উদ্দেশ্য: Validated Data পেতে
Type: Dictionary (dict)

───────────
Line 18: send_contact_email(...)
────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Email পাঠানোর জন্য।

───────────
Line 20: messages.success(...)
──────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Success Message যোগ করার জন্য।

───────────
Line 22: return super().form_valid(form)
────────────────────────────────────────────

🔍 **এই লাইনের উদ্দেশ্য (Why this line exists):)
Parent Class-এর form_valid() কল করে Redirect করার জন্য।

---

৪৯.3 FormView-এর গুরুত্বপূর্ণ Attributes

৪৯.৩.১ form_class Attribute

```python
class ContactView(FormView):
    form_class = ContactForm  # Custom Form ব্যবহার করে
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
```

৪৯.৩.২ template_name Attribute

```python
class NewsletterView(FormView):
    form_class = NewsletterForm
    template_name = 'pages/newsletter.html'  # Custom Template
    success_url = reverse_lazy('home')
```

৪৯.৩.৩ success_url Attribute

```python
class SearchView(FormView):
    form_class = SearchForm
    template_name = 'pages/search.html'
    success_url = reverse_lazy('search_results')  # Redirect to results
```

---

৪৯.4 get_form() Method

৪৯.৪.১ Form কাস্টমাইজ করা

```python
class CustomContactView(FormView):
    """
    Custom Form with extra initialization.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def get_form(self, form_class=None):
        """
        Form কাস্টমাইজ করে।
        """
        if form_class is None:
            form_class = self.get_form_class()
        
        # Form Instance
        form = form_class(**self.get_form_kwargs())
        
        # Add Extra Fields
        form.fields['subject'].required = True
        form.fields['subject'].initial = 'General Inquiry'
        
        # Change Labels
        form.fields['message'].label = "Your Message"
        
        # Add Help Text
        form.fields['email'].help_text = "We will never share your email."
        
        return form
```

---

৪৯.5 get_form_kwargs() Method

৪৯.৫.১ Form-এ অতিরিক্ত Argument পাঠানো

```python
class UserProfileFormView(FormView):
    """
    Form with extra arguments.
    """
    form_class = UserProfileForm
    template_name = 'accounts/profile_form.html'
    success_url = reverse_lazy('profile')
    
    def get_form_kwargs(self):
        """
        Form-এ অতিরিক্ত Argument পাঠায়।
        """
        kwargs = super().get_form_kwargs()
        
        # Current User পাঠায়
        kwargs['user'] = self.request.user
        
        return kwargs

# forms.py
class UserProfileForm(forms.Form):
    def __init__(self, *args, **kwargs):
        user = kwargs.pop('user', None)
        super().__init__(*args, **kwargs)
        
        if user:
            self.fields['email'].initial = user.email
```

---

৪৯.6 get_initial() Method

৪৯.৬.১ Initial Data সেট করা

```python
class ContactView(FormView):
    """
    Form with initial data.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def get_initial(self):
        """
        Initial Data সেট করে।
        """
        initial = super().get_initial()
        
        # Current User থেকে Initial Data
        if self.request.user.is_authenticated:
            initial['name'] = self.request.user.get_full_name()
            initial['email'] = self.request.user.email
        
        return initial
```

---

৪৯.7 form_valid() Method

৪৯.৭.১ Form Valid হলে কাজ করা

```python
class ContactView(FormView):
    """
    Contact Form View.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def form_valid(self, form):
        """
        Form Valid হলে কাজ করে।
        """
        # Cleaned Data
        name = form.cleaned_data['name']
        email = form.cleaned_data['email']
        subject = form.cleaned_data.get('subject', 'No Subject')
        message = form.cleaned_data['message']
        
        # Send Email
        try:
            send_mail(
                subject=f'Contact Form: {subject}',
                message=f'From: {name} ({email})\n\n{message}',
                from_email=email,
                recipient_list=['admin@example.com'],
                fail_silently=False,
            )
            messages.success(self.request, 'Your message has been sent!')
        except Exception as e:
            messages.error(self.request, f'Failed to send message: {str(e)}')
            return self.form_invalid(form)
        
        return super().form_valid(form)
```

---

৪৯.8 form_invalid() Method

৪৯.৮.১ Form Invalid হলে কাজ করা

```python
class ContactView(FormView):
    """
    Contact Form View with custom form_invalid.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def form_invalid(self, form):
        """
        Form Invalid হলে কাজ করে।
        """
        # Error Messages
        for field, errors in form.errors.items():
            for error in errors:
                messages.error(self.request, f"{field}: {error}")
        
        # Log error
        logger.error(f"Form invalid: {form.errors}")
        
        return super().form_invalid(form)
```

---

৪৯.9 get_context_data() Method

৪৯.৯.১ Context-এ অতিরিক্ত ডেটা যোগ করা

```python
class ContactView(FormView):
    """
    FormView with extra context.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        
        # Title
        context['title'] = 'Contact Us'
        
        # Contact Info
        context['address'] = '123 Main Street, Dhaka'
        context['phone'] = '+880 1234 567890'
        context['email'] = 'info@example.com'
        
        # Social Media Links
        context['social'] = {
            'facebook': 'https://facebook.com/example',
            'twitter': 'https://twitter.com/example',
            'linkedin': 'https://linkedin.com/example'
        }
        
        return context
```

---

৪৯.10 get_success_url() Method

৪৯.১০.১ Dynamic Success URL

```python
class ContactView(FormView):
    """
    FormView with dynamic success URL.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    
    def get_success_url(self):
        """
        Dynamic Success URL তৈরি করে।
        """
        # Query Parameter সহ Redirect
        return reverse('home') + '?contact=success'
        
        # অথবা Different URL
        # return reverse('thank_you')
```

---

৪৯.11 FormView-এর ব্যবহারিক উদাহরণ

৪৯.১১.১ Complete Contact Form

```python
# views.py
from django.views.generic import FormView
from django.contrib import messages
from django.urls import reverse_lazy
from django.core.mail import send_mail
from .forms import ContactForm

class ContactView(FormView):
    """
    Complete Contact Form View.
    """
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def get_initial(self):
        """
        Initial Data সেট করে।
        """
        initial = super().get_initial()
        
        if self.request.user.is_authenticated:
            initial['name'] = self.request.user.get_full_name()
            initial['email'] = self.request.user.email
        
        return initial
    
    def form_valid(self, form):
        """
        Form Valid হলে কাজ করে।
        """
        # Cleaned Data
        name = form.cleaned_data['name']
        email = form.cleaned_data['email']
        subject = form.cleaned_data['subject']
        message = form.cleaned_data['message']
        
        # Send Email
        try:
            send_mail(
                subject=f'Contact Form: {subject}',
                message=f'From: {name} ({email})\n\n{message}',
                from_email=email,
                recipient_list=['admin@example.com'],
                fail_silently=False,
            )
            messages.success(self.request, 'Your message has been sent successfully!')
        except Exception as e:
            messages.error(self.request, f'Failed to send message. Please try again.')
            return self.form_invalid(form)
        
        return super().form_valid(form)
    
    def form_invalid(self, form):
        """
        Form Invalid হলে কাজ করে।
        """
        messages.error(self.request, 'Please correct the errors below.')
        return super().form_invalid(form)
    
    def get_context_data(self, **kwargs):
        """
        Context-এ অতিরিক্ত ডেটা যোগ করে।
        """
        context = super().get_context_data(**kwargs)
        context['title'] = 'Contact Us'
        context['address'] = '123 Main Street, Dhaka'
        context['phone'] = '+880 1234 567890'
        context['email'] = 'info@example.com'
        return context
```

৪৯.১১.2 Newsletter Signup

```python
from django.views.generic import FormView
from django.contrib import messages
from django.urls import reverse_lazy
from .forms import NewsletterForm
from .models import Subscriber

class NewsletterView(FormView):
    """
    Newsletter Signup Form View.
    """
    form_class = NewsletterForm
    template_name = 'pages/newsletter.html'
    success_url = reverse_lazy('home')
    
    def form_valid(self, form):
        """
        Form Valid হলে কাজ করে।
        """
        email = form.cleaned_data['email']
        
        # Save Subscriber
        subscriber, created = Subscriber.objects.get_or_create(
            email=email,
            defaults={'is_active': True}
        )
        
        if created:
            messages.success(self.request, 'You have been subscribed!')
        else:
            messages.info(self.request, 'You are already subscribed.')
        
        return super().form_valid(form)
```

---

───────────

📝 সারাংশ (Summary)

· FormView ফর্ম রেন্ডার ও প্রসেস করে
· form_class কোন Form ব্যবহার করতে হবে তা নির্ধারণ করে
· template_name কোন Template ব্যবহার করতে হবে তা নির্ধারণ করে
· success_url সফল হলে কোথায় Redirect করতে হবে তা নির্ধারণ করে
· get_form() Form কাস্টমাইজ করে
· get_form_kwargs() Form-এ অতিরিক্ত Argument পাঠায়
· get_initial() Initial Data সেট করে
· form_valid() Form Valid হলে কাজ করে
· form_invalid() Form Invalid হলে কাজ করে
· get_context_data() Context-এ অতিরিক্ত ডেটা যোগ করে
· get_success_url() Dynamic Success URL তৈরি করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
form_class ভুলে যাওয়া দিতে হবে
success_url ভুলে যাওয়া দিতে হবে
form_valid()-এ super() ভুলে যাওয়া কল করতে হবে
get_context_data()-এ super() ভুলে যাওয়া কল করতে হবে
Model Save ভুলে যাওয়া নিজে Save করতে হবে

---

💡 পেশাদার টিপস (Professional Tips)

১. form_valid() ব্যবহার করুন: Email পাঠানো, Subscriber Save-এর জন্য।

```python
def form_valid(self, form):
    # Process data
    send_email(form.cleaned_data['email'])
    return super().form_valid(form)
```

২. get_initial() ব্যবহার করুন: Pre-populate Form-এর জন্য।

```python
def get_initial(self):
    initial = super().get_initial()
    initial['email'] = self.request.user.email
    return initial
```

৩. messages ব্যবহার করুন: User-কে Feedback দিন।

```python
messages.success(self.request, "Form submitted successfully!")
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি ContactView তৈরি করুন যা Contact Form হ্যান্ডেল করে।

২. form_valid() Override করে Email পাঠান।

৩. get_initial() Override করে User Data Pre-populate করুন।

৪. get_context_data() Override করে Contact Info যোগ করুন।

৫. Success Message যোগ করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: Contact Form

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100, required=True)
    email = forms.EmailField(required=True)
    subject = forms.CharField(max_length=200, required=True)
    message = forms.CharField(widget=forms.Textarea, required=True)
    
    def clean_email(self):
        email = self.cleaned_data['email']
        if not email.endswith('@example.com') and not email.endswith('@gmail.com'):
            raise forms.ValidationError("Please use a valid email address.")
        return email

# views.py
from django.views.generic import FormView
from django.contrib import messages
from django.urls import reverse_lazy
from django.core.mail import send_mail
from .forms import ContactForm

class ContactView(FormView):
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def get_initial(self):
        initial = super().get_initial()
        if self.request.user.is_authenticated:
            initial['name'] = self.request.user.get_full_name()
            initial['email'] = self.request.user.email
        return initial
    
    def form_valid(self, form):
        try:
            send_mail(
                subject=f"Contact: {form.cleaned_data['subject']}",
                message=f"From: {form.cleaned_data['name']} ({form.cleaned_data['email']})\n\n{form.cleaned_data['message']}",
                from_email=form.cleaned_data['email'],
                recipient_list=['admin@example.com'],
            )
            messages.success(self.request, "Your message has been sent!")
        except Exception:
            messages.error(self.request, "Failed to send message. Please try again.")
            return self.form_invalid(form)
        return super().form_valid(form)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ FormView:

```python
# pages/views.py
from django.views.generic import FormView
from django.contrib import messages
from django.urls import reverse_lazy
from django.core.mail import send_mail
from .forms import ContactForm, NewsletterForm

class ContactView(FormView):
    form_class = ContactForm
    template_name = 'pages/contact.html'
    success_url = reverse_lazy('home')
    
    def get_initial(self):
        initial = super().get_initial()
        if self.request.user.is_authenticated:
            initial['name'] = self.request.user.get_full_name()
            initial['email'] = self.request.user.email
        return initial
    
    def form_valid(self, form):
        try:
            send_mail(
                subject=f"Skillion Contact: {form.cleaned_data['subject']}",
                message=f"From: {form.cleaned_data['name']} ({form.cleaned_data['email']})\n\n{form.cleaned_data['message']}",
                from_email=form.cleaned_data['email'],
                recipient_list=['info@skillion.com'],
            )
            messages.success(self.request, "We'll get back to you soon!")
        except Exception:
            messages.error(self.request, "Please try again later.")
            return self.form_invalid(form)
        return super().form_valid(form)

class NewsletterView(FormView):
    form_class = NewsletterForm
    template_name = 'pages/newsletter.html'
    success_url = reverse_lazy('home')
    
    def form_valid(self, form):
        email = form.cleaned_data['email']
        # Subscribe logic
        messages.success(self.request, "You've been subscribed!")
        return super().form_valid(form)
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: FormView কী?

উত্তর: FormView হলো Django-র একটি Class-Based View যা ফর্ম রেন্ডার ও প্রসেস করে। এটি Model-ভিত্তিক নয়, তাই ডেটা সেভ করা নিজে করতে হয়।

---

প্রশ্ন ২: CreateView এবং FormView-এর মধ্যে পার্থক্য কী?

উত্তর: CreateView Model-ভিত্তিক এবং ডেটা সেভ করে। FormView Model-ভিত্তিক নয়, ডেটা প্রসেস করতে হয় নিজে।

---

প্রশ্ন ৩: form_valid() কী করে?

উত্তর: form_valid() Form Valid হলে কাজ করে। এতে Email পাঠানো, Subscriber Save, বা অন্য কাজ করা যায়।

---

প্রশ্ন ৪: get_initial() কী করে?

উত্তর: get_initial() Form-এর Initial Data সেট করে। User Data Pre-populate করতে ব্যবহার করা হয়।

---

প্রশ্ন ৫: get_form_kwargs() কী করে?

উত্তর: get_form_kwargs() Form-এ অতিরিক্ত Argument পাঠায়। যেমন: Current User।

---

প্রশ্ন ৬: FormView-তে Model Save কীভাবে করবেন?

উত্তর: form_valid() Method-এ form.cleaned_data থেকে ডেটা নিয়ে Model Save করতে পারেন।

---

প্রশ্ন ৭: FormView-তে Success Message কীভাবে যোগ করবেন?

উত্তর: form_valid() Method-এ messages.success() ব্যবহার করে Success Message যোগ করতে পারেন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৪৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 49 সম্পূর্ণরূপে শেষ করেছি。

আপনি কি অধ্যায় ৫০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই