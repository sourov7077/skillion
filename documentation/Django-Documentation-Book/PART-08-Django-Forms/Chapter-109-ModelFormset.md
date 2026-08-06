━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৯: ModelFormset
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Formset সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর আরেকটি অত্যন্ত গুরুত্বপূর্ণ ফিচার—ModelFormset—সম্পর্কে জানবো। ModelFormset হলো ModelForm-এর একটি সংগ্রহ, যা আপনাকে একাধিক মডেল রেকর্ড একসাথে তৈরি, আপডেট এবং ডিলিট করতে সাহায্য করে। এই অধ্যায়ে আমরা ModelFormset-এর প্রতিটি দিক অত্যন্ত সহজ ও বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 ModelFormset কী এবং কেন এটি অপরিহার্য
• 🏗️ modelformset_factory দিয়ে ModelFormset তৈরি
• 📋 ModelFormset-এ queryset ব্যবহার
• 🔄 ModelFormset-এ ডেটা প্রসেস (তৈরি, আপডেট, ডিলিট)
• ✅ ModelFormset-এ ভ্যালিডেশন
• 📊 ModelFormset-এ কাস্টমাইজেশন (widgets, labels, help_texts)
• 🧩 ModelFormset-এ কাস্টম ফর্ম ব্যবহার
• ⚠️ ModelFormset-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে ModelFormset-এর ব্যবহারিক প্রয়োগ

───────────

১০৯.১ ModelFormset-এর পরিচয়

১০৯.১.১ 🔍 ModelFormset কী?

ModelFormset হলো Django-র একটি শক্তিশালী ফিচার যা ModelForm-এর একটি সংগ্রহ (collection) তৈরি করে। এটি আপনাকে একই মডেলের একাধিক রেকর্ড একসাথে তৈরি, আপডেট এবং ডিলিট করতে সাহায্য করে। ModelFormset সাধারণ Formset-এর মতো, কিন্তু এটি সরাসরি Model-এর সাথে সংযুক্ত থাকে।

সহজ ভাষায়: ModelFormset হলো ModelForm-এর "গুচ্ছ" —একাধিক মডেল রেকর্ড একসাথে ম্যানেজ করা যায়।

---

১০৯.১.२ 🎯 ModelFormset কেন ব্যবহার করবেন?

ModelFormset-এর ব্যবহার অপরিসীম, কারণ:

১. 🚀 একাধিক রেকর্ড – একসাথে একাধিক রেকর্ড তৈরি/আপডেট/ডিলিট
२. 📋 কোড কমানো – প্রতিটি রেকর্ডের জন্য আলাদা ফর্ম লিখতে হয় না
३. 🔄 ডেটাবেস ইন্টিগ্রেশন – সরাসরি Model-এর সাথে কাজ করে
४. 🗑️ বাল্ক ডিলিট – একসাথে একাধিক রেকর্ড ডিলিট
५. ⏱️ সময় সাশ্রয় – ইউজারের জন্য দ্রুত ডেটা এন্ট্রি

---

১০৯.১.३ 📊 Formset বনাম ModelFormset

বৈশিষ্ট্য Formset ModelFormset
ফর্ম টাইপ সাধারণ Form ModelForm
ডেটা সেভ ম্যানুয়ালি formset.save()
queryset ব্যবহার করা যায় না ব্যবহার করা যায়
ডেটাবেস সংযোগ নেই আছে
তৈরি/আপডেট/ডিলিট ম্যানুয়ালি অটোমেটিক
ব্যবহার সাধারণ ডেটা Model-ভিত্তিক ডেটা

---

১০৯.২ ModelFormset তৈরি করা

১০৯.২.१ 🏗️ modelformset_factory দিয়ে ModelFormset তৈরি

```python
# models.py
from django.db import models

class Book(models.Model):
    """📚 Book model."""
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    isbn = models.CharField(max_length=13, unique=True, blank=True)
    published_date = models.DateField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return self.title

# forms.py
from django import forms
from django.forms import modelformset_factory
from .models import Book

# 📋 1. বেসিক ModelFormset
BookModelFormSet = modelformset_factory(
    Book,                      # 📦 মডেল
    fields=['title', 'author', 'price', 'isbn'],  # 📋 ফিল্ড
    extra=2,                   # ➕ অতিরিক্ত খালি ফর্ম
    max_num=5,                 # 🔢 সর্বোচ্চ ফর্ম সংখ্যা
    can_delete=True,           # 🗑️ ডিলিট অপশন
)

# 📋 2. ModelFormset with widgets and labels
BookModelFormSetWithWidgets = modelformset_factory(
    Book,
    fields=['title', 'author', 'price', 'isbn', 'published_date'],
    extra=2,
    max_num=5,
    can_delete=True,
    widgets={
        'title': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Enter book title'
        }),
        'author': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Enter author name'
        }),
        'price': forms.NumberInput(attrs={
            'class': 'form-control',
            'step': '0.01',
            'placeholder': '0.00'
        }),
        'isbn': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': '978-3-16-148410-0'
        }),
        'published_date': forms.DateInput(attrs={
            'class': 'form-control',
            'type': 'date'
        }),
    },
    labels={
        'title': 'Book Title',
        'author': 'Author Name',
        'price': 'Price ($)',
        'isbn': 'ISBN Number',
        'published_date': 'Published Date',
    },
    help_texts={
        'title': 'Enter the full title of the book',
        'author': 'Enter the author\'s full name',
        'price': 'Enter the price in USD',
        'isbn': 'Enter the 13-digit ISBN',
        'published_date': 'Select the publication date',
    },
    error_messages={
        'title': {
            'required': 'Title is required.',
            'max_length': 'Title cannot exceed 200 characters.',
        },
        'price': {
            'required': 'Price is required.',
            'invalid': 'Please enter a valid price.',
        },
    },
)

# 📋 3. ModelFormset with custom formset class (validation)
class BaseBookFormSet(forms.BaseModelFormSet):
    """
    📌 Custom ModelFormset with formset-level validation.
    """
    def clean(self):
        """
        ✅ Formset-level validation.
        """
        # 1️⃣ প্যারেন্টের clean() কল
        super().clean()
        
        # 2️⃣ সব ফর্মের ডেটা চেক
        titles = []
        isbns = []
        
        for form in self.forms:
            if form.cleaned_data:
                # ডুপ্লিকেট টাইটেল চেক
                title = form.cleaned_data.get('title')
                if title:
                    if title in titles:
                        raise forms.ValidationError(
                            'Duplicate book titles are not allowed.'
                        )
                    titles.append(title)
                
                # ডুপ্লিকেট ISBN চেক
                isbn = form.cleaned_data.get('isbn')
                if isbn:
                    if isbn in isbns:
                        raise forms.ValidationError(
                            'Duplicate ISBN numbers are not allowed.'
                        )
                    isbns.append(isbn)
        
        return self.cleaned_data

# 📋 4. ModelFormset with custom formset class
BookModelFormSetWithValidation = modelformset_factory(
    Book,
    formset=BaseBookFormSet,  # 🧩 কাস্টম ফর্মসেট ক্লাস
    fields=['title', 'author', 'price', 'isbn'],
    extra=2,
    max_num=5,
    can_delete=True,
)
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: from django import forms এবং from django.forms import modelformset_factory
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: forms এবং modelformset_factory ইম্পোর্ট করা।

⚙️ এই লাইন কী করে:

· forms – ফর্ম তৈরির জন্য
· modelformset_factory – ModelFormset তৈরির ফাংশন

───────────

📌 Line 5-17: class Book(models.Model):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Book মডেল তৈরি করা।

───────────

📌 Line 20: BookModelFormSet = modelformset_factory(Book, fields=['title', 'author', 'price', 'isbn'], extra=2, max_num=5, can_delete=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Book মডেলের জন্য বেসিক ModelFormset তৈরি করা।

⚙️ এই লাইন কী করে:

· model=Book – কোন মডেলের জন্য
· fields=['title', 'author', 'price', 'isbn'] – কোন ফিল্ডগুলো
· extra=2 – ২টি খালি ফর্ম
· max_num=5 – সর্বোচ্চ ৫টি ফর্ম
· can_delete=True – ডিলিট অপশন

───────────
📝 Line 20-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: BookModelFormSet – 📛 ফর্মসেটের নাম
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: modelformset_factory – 🏭 ModelFormset তৈরির ফাংশন
Word 4: (Book – 📦 মডেল
Word 5: , fields=['title', 'author', 'price', 'isbn'] – 📋 ফিল্ড
Word 6: , extra=2 – ➕ খালি ফর্ম
Word 7: , max_num=5 – 🔢 সর্বোচ্চ
Word 8: , can_delete=True – 🗑️ ডিলিট অপশন

───────────────────────────────────────────────────────────────────────

📌 Line 23-49: BookModelFormSetWithWidgets = modelformset_factory(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Widgets, labels, help_texts, error_messages সহ ModelFormset তৈরি করা।

───────────

📌 Line 52-78: class BaseBookFormSet(forms.BaseModelFormSet):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: কাস্টম ফর্মসেট ক্লাস তৈরি করা (ভ্যালিডেশন যোগ করতে)।

⚙️ এই লাইন কী করে:

· forms.BaseModelFormSet থেকে ইনহেরিট করে
· clean() মেথড ওভাররাইড করে
· ফর্মসেট-লেভেল ভ্যালিডেশন যোগ করে

───────────
📝 Line 52-78-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: BaseBookFormSet – 📛 ফর্মসেটের নাম
Word 3: (forms.BaseModelFormSet) – 🧬 ইনহেরিটেন্স
Word 4: def clean(self): – 🔄 ফর্মসেট-লেভেল ক্লিন
Word 5: super().clean() – 📋 প্যারেন্টের clean() কল
Word 6: for form in self.forms: – 🔁 সব ফর্ম লুপ
Word 7: if form.cleaned_data: – ✅ ফর্ম ভ্যালিড কিনা
Word 8: title = form.cleaned_data.get('title') – 📛 টাইটেল
Word 9: if title in titles: – 🔍 ডুপ্লিকেট চেক
Word 10: raise forms.ValidationError(...) – ❌ এরর রেইজ

───────────

১০৯.৩ ModelFormset-এ queryset ব্যবহার

১০৯.৩.१ 📋 queryset দিয়ে ModelFormset তৈরি

```python
# views.py
from django.shortcuts import render, redirect
from .forms import BookModelFormSetWithWidgets

def manage_books_view(request):
    """
    📚 Manage books using ModelFormset.
    """
    # 📋 1. সব বই লোড
    books = Book.objects.all()
    
    # 📋 2. শুধু কিছু বই (filtered queryset)
    # books = Book.objects.filter(price__gt=10)
    
    # 📋 3. খালি queryset (শুধু নতুন বই তৈরি)
    # books = Book.objects.none()
    
    if request.method == 'POST':
        # 📝 POST ডেটা থেকে Formset তৈরি (queryset পাস)
        formset = BookModelFormSetWithWidgets(
            request.POST,
            queryset=books  # 📋 কোন রেকর্ডগুলো
        )
        
        if formset.is_valid():
            # 💾 সব বই সেভ (তৈরি + আপডেট + ডিলিট)
            formset.save()
            return redirect('book_list')
    else:
        # 📝 GET রিকোয়েস্টের জন্য Formset (queryset পাস)
        formset = BookModelFormSetWithWidgets(queryset=books)
    
    return render(request, 'books/manage.html', {'formset': formset})
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: Imports
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.shortcuts import render, redirect
from .forms import BookModelFormSetWithWidgets
```

───────────

📌 Line 4: def manage_books_view(request):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: View ফাংশন ডিফাইন করা।

───────────

📌 Line 8: books = Book.objects.all()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডেটাবেস থেকে সব বই লোড করা।

⚙️ এই লাইন কী করে:

· Book.objects.all() – সব বইয়ের QuerySet
· books ভেরিয়েবলে সংরক্ষণ

───────────

📌 Line 11: # books = Book.objects.filter(price__gt=10)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ফিল্টার করা queryset ব্যবহার করা (মূল্য ১০-এর বেশি)।

───────────

📌 Line 14: # books = Book.objects.none()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: খালি queryset (শুধু নতুন বই তৈরি করতে)।

───────────

📌 Line 18: formset = BookModelFormSetWithWidgets(request.POST, queryset=books)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: POST ডেটা এবং queryset পাস করে Formset তৈরি করা।

⚙️ এই লাইন কী করে:

· request.POST – সাবমিট করা ডেটা
· queryset=books – ডেটাবেসের বইগুলো
· Formset তৈরি করে

───────────

📌 Line 21: if formset.is_valid():
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Formset ভ্যালিডেশন চেক করা।

───────────

📌 Line 23: formset.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: সব ফর্মের ডেটা ডেটাবেসে সেভ করা।

⚙️ এই লাইন কী করে:

· নতুন বই তৈরি
· বিদ্যমান বই আপডেট
· ডিলিট চিহ্নিত বই ডিলিট

───────────

১০৯.৪ ModelFormset-এ ডেটা প্রসেস

১০৯.৪.१ 📋 ModelFormset-এ তৈরি, আপডেট ও ডিলিট

```python
# views.py (বিস্তারিত)
def manage_books_view(request):
    """
    📚 Manage books with create, update, delete.
    """
    books = Book.objects.all()
    
    if request.method == 'POST':
        formset = BookModelFormSetWithWidgets(
            request.POST,
            queryset=books
        )
        
        if formset.is_valid():
            # 💾 1. সব ডেটা সেভ
            saved_books = formset.save()
            
            # 📊 2. কনফার্মেশন মেসেজ
            created_count = 0
            updated_count = 0
            deleted_count = 0
            
            for form in formset:
                if form.cleaned_data:
                    if form.instance.pk and form not in formset.deleted_forms:
                        # ✅ আপডেট
                        updated_count += 1
                    elif not form.instance.pk and form not in formset.deleted_forms:
                        # ✅ নতুন তৈরি
                        created_count += 1
            
            # 🗑️ 3. ডিলিট (formset.save() ইতিমধ্যে ডিলিট করেছে)
            deleted_count = len(formset.deleted_forms)
            
            # 📧 4. মেসেজ
            messages.success(
                request,
                f'Created: {created_count}, Updated: {updated_count}, Deleted: {deleted_count}'
            )
            
            return redirect('book_list')
        else:
            # ❌ এরর
            messages.error(request, 'Please correct the errors below.')
    else:
        formset = BookModelFormSetWithWidgets(queryset=books)
    
    return render(request, 'books/manage.html', {'formset': formset})
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 18: saved_books = formset.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: সব ডেটা সেভ করা এবং সেভ করা ইনস্ট্যান্স লিস্ট রিটার্ন করা।

───────────

📌 Line 21-31: তৈরি, আপডেট গণনা
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
created_count = 0
updated_count = 0

for form in formset:
    if form.cleaned_data:
        if form.instance.pk and form not in formset.deleted_forms:
            updated_count += 1
        elif not form.instance.pk and form not in formset.deleted_forms:
            created_count += 1
```

🔍 এই লাইনের উদ্দেশ্য: কয়টি তৈরি এবং কয়টি আপডেট হয়েছে—তা গণনা করা।

⚙️ এই লাইন কী করে:

· form.instance.pk – PK থাকলে বিদ্যমান রেকর্ড (আপডেট)
· not form.instance.pk – PK না থাকলে নতুন রেকর্ড (তৈরি)
· form not in formset.deleted_forms – ডিলিট নয়

───────────

📌 Line 34: deleted_count = len(formset.deleted_forms)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: কয়টি ডিলিট হয়েছে—তা গণনা করা।

───────────

📌 Line 37-39: messages.success()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: সফল মেসেজ দেখানো।

───────────

১০৯.৫ ModelFormset-এ ভ্যালিডেশন

১০৯.৫.१ ✅ ModelFormset-এ কাস্টম ভ্যালিডেশন

```python
# forms.py
class BaseBookFormSet(forms.BaseModelFormSet):
    """
    📌 Custom ModelFormset with comprehensive validation.
    """
    
    def clean(self):
        """
        ✅ Formset-level validation.
        """
        # 1️⃣ প্যারেন্টের clean() কল
        super().clean()
        
        # 2️⃣ ডেটা সংগ্রহ
        titles = []
        isbns = []
        total_price = 0
        
        for form in self.forms:
            if form.cleaned_data:
                # ডুপ্লিকেট টাইটেল চেক
                title = form.cleaned_data.get('title')
                if title:
                    if title in titles:
                        raise forms.ValidationError(
                            f'Duplicate book title: "{title}" is not allowed.'
                        )
                    titles.append(title)
                
                # ডুপ্লিকেট ISBN চেক
                isbn = form.cleaned_data.get('isbn')
                if isbn:
                    if isbn in isbns:
                        raise forms.ValidationError(
                            f'Duplicate ISBN: "{isbn}" is not allowed.'
                        )
                    isbns.append(isbn)
                
                # মোট মূল্য (ঐচ্ছিক)
                price = form.cleaned_data.get('price')
                if price:
                    total_price += price
        
        # 3️⃣ বাজেট চেক (ঐচ্ছিক)
        if total_price > 1000:
            raise forms.ValidationError(
                f'Total price (${total_price}) exceeds the budget limit ($1000).'
            )
        
        return self.cleaned_data
    
    def clean_title(self, form, title):
        """
        ✅ Field-level validation for title.
        """
        if len(title) < 3:
            raise forms.ValidationError('Title must be at least 3 characters long.')
        return title
    
    def clean_isbn(self, form, isbn):
        """
        ✅ Field-level validation for ISBN.
        """
        import re
        if not re.match(r'^978-?[0-9]{1,10}-?[0-9]{1,10}-?[0-9]{1,10}$', isbn):
            raise forms.ValidationError('Invalid ISBN format.')
        return isbn

# ⚠️ Note: Field-level validation in ModelFormset is done in the form class,
# not in the formset class. The above is just for demonstration.
```

───────────

১০৯.৫.२ ✅ ModelFormset-এ ফর্ম-লেভেল ভ্যালিডেশন

```python
# forms.py
from django import forms
from .models import Book

class BookForm(forms.ModelForm):
    """
    📝 Custom ModelForm for Book with validation.
    """
    
    class Meta:
        model = Book
        fields = ['title', 'author', 'price', 'isbn']
    
    # ✅ Field-level validation
    def clean_title(self):
        title = self.cleaned_data.get('title')
        if len(title) < 3:
            raise forms.ValidationError('Title must be at least 3 characters long.')
        return title
    
    def clean_isbn(self):
        isbn = self.cleaned_data.get('isbn')
        if isbn:
            import re
            if not re.match(r'^978-?[0-9]{1,10}-?[0-9]{1,10}-?[0-9]{1,10}$', isbn):
                raise forms.ValidationError('Invalid ISBN format.')
        return isbn

# 📋 ModelFormset with custom form
BookModelFormSetWithCustomForm = modelformset_factory(
    Book,
    form=BookForm,  # 🧩 কাস্টম ফর্ম
    extra=2,
    max_num=5,
    can_delete=True,
)
```

───────────

১০৯.৬ Skillion প্রজেক্টে ModelFormset-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে ModelFormset-এর ব্যবহার:

```python
# courses/models.py
from django.db import models
from django.contrib.auth.models import User

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    is_active = models.BooleanField(default=True)
    
    def __str__(self):
        return self.name

class Course(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)
    instructor = models.ForeignKey(User, on_delete=models.CASCADE)
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return self.title

# courses/forms.py
from django import forms
from django.forms import modelformset_factory
from .models import Category, Course

# 📋 1. Category ModelFormset
class CategoryForm(forms.ModelForm):
    """
    📂 Custom ModelForm for Category.
    """
    
    class Meta:
        model = Category
        fields = ['name', 'slug', 'description', 'is_active']
        widgets = {
            'name': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Category name'
            }),
            'slug': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'category-slug'
            }),
            'description': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Category description'
            }),
            'is_active': forms.CheckboxInput(attrs={
                'class': 'form-check-input'
            }),
        }
        labels = {
            'name': 'Category Name',
            'slug': 'Slug',
            'description': 'Description',
            'is_active': 'Active',
        }
        help_texts = {
            'slug': 'URL-friendly name (letters, numbers, hyphens)',
            'description': 'Brief description of the category',
        }
    
    def clean_name(self):
        name = self.cleaned_data.get('name')
        if len(name) < 2:
            raise forms.ValidationError('Category name must be at least 2 characters long.')
        return name
    
    def clean_slug(self):
        slug = self.cleaned_data.get('slug')
        if slug:
            import re
            if not re.match(r'^[a-z0-9-]+$', slug):
                raise forms.ValidationError(
                    'Slug can only contain lowercase letters, numbers, and hyphens.'
                )
        return slug

class BaseCategoryFormSet(forms.BaseModelFormSet):
    """
    📌 Custom ModelFormset for Category with validation.
    """
    
    def clean(self):
        """
        ✅ Validate that category names are unique.
        """
        super().clean()
        
        names = []
        for form in self.forms:
            if form.cleaned_data and form not in self.deleted_forms:
                name = form.cleaned_data.get('name')
                if name:
                    if name in names:
                        raise forms.ValidationError(
                            f'Duplicate category name: "{name}" is not allowed.'
                        )
                    names.append(name)
        
        return self.cleaned_data

# 📋 Category ModelFormset
CategoryFormSet = modelformset_factory(
    Category,
    form=CategoryForm,
    formset=BaseCategoryFormSet,
    extra=2,
    max_num=10,
    can_delete=True,
)

# courses/views.py
from django.shortcuts import render, redirect
from django.contrib import messages
from django.contrib.auth.decorators import login_required
from .forms import CategoryFormSet
from .models import Category

@login_required
def manage_categories_view(request):
    """
    📂 Manage categories using ModelFormset.
    """
    # 📋 শুধু active ক্যাটাগরি দেখাই (বা সব)
    categories = Category.objects.all()
    
    if request.method == 'POST':
        formset = CategoryFormSet(request.POST, queryset=categories)
        
        if formset.is_valid():
            # 💾 সব ক্যাটাগরি সেভ
            saved_categories = formset.save()
            
            # 📊 কাউন্ট
            created = 0
            updated = 0
            
            for form in formset:
                if form.cleaned_data and form not in formset.deleted_forms:
                    if form.instance.pk:
                        updated += 1
                    else:
                        created += 1
            
            deleted = len(formset.deleted_forms)
            
            messages.success(
                request,
                f'✅ Categories saved! Created: {created}, Updated: {updated}, Deleted: {deleted}'
            )
            
            return redirect('manage_categories')
        else:
            messages.error(request, '❌ Please correct the errors below.')
    else:
        formset = CategoryFormSet(queryset=categories)
    
    return render(request, 'courses/manage_categories.html', {
        'formset': formset,
        'total': categories.count(),
    })

# templates/courses/manage_categories.html
"""
{% extends 'base.html' %}
{% load static %}

{% block content %}
<div class="container">
    <h1>📂 Manage Categories</h1>
    <p>Total categories: {{ total }}</p>
    
    <form method="post">
        {% csrf_token %}
        
        {{ formset.management_form }}
        
        <table class="table table-striped">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Slug</th>
                    <th>Description</th>
                    <th>Active</th>
                    <th>Delete</th>
                </tr>
            </thead>
            <tbody>
                {% for form in formset %}
                    <tr>
                        <td>
                            {{ form.id }}
                            {{ form.name }}
                            {{ form.name.errors }}
                        </td>
                        <td>
                            {{ form.slug }}
                            {{ form.slug.errors }}
                        </td>
                        <td>
                            {{ form.description }}
                            {{ form.description.errors }}
                        </td>
                        <td class="text-center">
                            {{ form.is_active }}
                        </td>
                        <td class="text-center">
                            {% if form.instance.pk %}
                                {{ form.DELETE }}
                            {% endif %}
                        </td>
                    </tr>
                {% endfor %}
            </tbody>
        </table>
        
        {% if formset.non_form_errors %}
            <div class="alert alert-danger">
                {{ formset.non_form_errors }}
            </div>
        {% endif %}
        
        <button type="submit" class="btn btn-primary">💾 Save Categories</button>
        <a href="{% url 'dashboard' %}" class="btn btn-secondary">Cancel</a>
    </form>
</div>
{% endblock %}
"""

# 📋 Another example: Bulk Course Price Update
class CoursePriceForm(forms.ModelForm):
    """
    📝 Form for updating course price.
    """
    
    class Meta:
        model = Course
        fields = ['id', 'title', 'price']
        widgets = {
            'title': forms.TextInput(attrs={'readonly': 'readonly', 'class': 'form-control'}),
            'price': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'min': '0'
            }),
        }

class BaseCoursePriceFormSet(forms.BaseModelFormSet):
    """
    📌 Formset for bulk price update.
    """
    
    def clean(self):
        """
        ✅ Validate total price.
        """
        super().clean()
        
        total_price = 0
        for form in self.forms:
            if form.cleaned_data and form not in self.deleted_forms:
                price = form.cleaned_data.get('price')
                if price:
                    total_price += price
        
        if total_price > 10000:
            raise forms.ValidationError(
                f'Total price (${total_price}) exceeds the limit ($10000).'
            )
        
        return self.cleaned_data

CoursePriceFormSet = modelformset_factory(
    Course,
    form=CoursePriceForm,
    formset=BaseCoursePriceFormSet,
    fields=['price'],
    extra=0,  # কোনো খালি ফর্ম নেই (শুধু আপডেট)
    can_delete=False,
)

@login_required
def bulk_price_update_view(request):
    """
    💰 Bulk update course prices.
    """
    courses = Course.objects.filter(instructor=request.user)
    
    if request.method == 'POST':
        formset = CoursePriceFormSet(request.POST, queryset=courses)
        
        if formset.is_valid():
            formset.save()
            messages.success(request, '✅ Prices updated successfully!')
            return redirect('my_courses')
        else:
            messages.error(request, '❌ Please correct the errors below.')
    else:
        formset = CoursePriceFormSet(queryset=courses)
    
    return render(request, 'courses/bulk_price_update.html', {'formset': formset})
```

───────────

📝 সারাংশ (Summary)

• 🎯 ModelFormset হলো ModelForm-এর সংগ্রহ, যা একাধিক মডেল রেকর্ড একসাথে ম্যানেজ করে
• 🏗️ modelformset_factory দিয়ে ModelFormset তৈরি করা হয়
• 📋 fields দিয়ে কোন ফিল্ডগুলো রাখব নির্ধারণ করা হয়
• 📋 queryset দিয়ে কোন রেকর্ডগুলো দেখাব নির্ধারণ করা হয়
• 🗑️ can_delete=True দিয়ে ডিলিট অপশন যোগ করা হয়
• 💾 formset.save() সব ডেটা ডেটাবেসে সেভ করে (তৈরি, আপডেট, ডিলিট)
• ✅ BaseModelFormSet থেকে ইনহেরিট করে কাস্টম ভ্যালিডেশন যোগ করা যায়
• 💼 Skillion-এ ModelFormset ব্যবহার: CategoryFormSet, CoursePriceFormSet

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ queryset না পাস করা – ModelFormset-এ queryset পাস না করা। ✅ সমাধান: queryset=books পাস করুন।

২. ❌ management_form ভুলে যাওয়া – টেমপ্লেটে management_form না দেওয়া। ✅ সমাধান: {{ formset.management_form }} দিন।

৩. ❌ can_delete=True না দেওয়া – ডিলিট অপশন না থাকা। ✅ সমাধান: can_delete=True দিন।

৪. ❌ BaseModelFormSet-এ super().clean() না কল করা – প্যারেন্টের clean() কাজ করে না। ✅ সমাধান: super().clean() কল করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📋 queryset ফিল্টার করে ব্যবহার করুন:

```python
formset = BookFormSet(queryset=Book.objects.filter(price__gt=10))
```

২. 🗑️ can_delete=True ব্যবহার করুন:

```python
can_delete=True  # ডিলিট চেকবক্স যোগ
```

৩. 📊 formset.save() এর আগে ভ্যালিডেট করুন:

```python
if formset.is_valid():
    formset.save()
```

৪. 📋 management_form সব সময় দিন:

```html
{{ formset.management_form }}
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🎯 ModelFormset এবং সাধারণ Formset-এর মধ্যে পার্থক্য কী?

উত্তর: ModelFormset Model-এর সাথে সংযুক্ত, save() মেথড আছে, এবং queryset ব্যবহার করতে পারে। সাধারণ Formset-এ এগুলো নেই।

---

প্রশ্ন ২: 📋 ModelFormset-এ queryset কীভাবে ব্যবহার করবেন?

উত্তর: formset = BookFormSet(queryset=Book.objects.all()) ব্যবহার করে queryset পাস করা যায়।

---

প্রশ্ন ৩: 🗑️ ModelFormset-এ ডিলিট কীভাবে কাজ করে?

উত্তর: can_delete=True দিয়ে ডিলিট চেকবক্স যোগ করা হয়। চেক করলে formset.save()-এ সেই রেকর্ড ডিলিট হয়।

---

প্রশ্ন ৪: 💾 formset.save() কী করে?

উত্তর: formset.save() সব ফর্মের ডেটা ডেটাবেসে সেভ করে (তৈরি, আপডেট, ডিলিট)।

---

প্রশ্ন ৫: ✅ ModelFormset-এ কাস্টম ভ্যালিডেশন কীভাবে যোগ করবেন?

উত্তর: BaseModelFormSet থেকে ইনহেরিট করে clean() মেথড ওভাররাইড করতে হবে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১১০-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই