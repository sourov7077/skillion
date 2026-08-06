━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৮: Formset
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা ModelForm সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর আরেকটি অত্যন্ত শক্তিশালী ফিচার—Formset—সম্পর্কে জানবো। Formset হলো একাধিক ফর্মের একটি সংগ্রহ, যা আপনাকে একই পেজে একাধিক ফর্ম একসাথে প্রদর্শন ও প্রসেস করতে সাহায্য করে। এই অধ্যায়ে আমরা Formset-এর প্রতিটি দিক অত্যন্ত সহজ ও বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 Formset কী এবং কেন এটি অপরিহার্য
• 🏗️ Formset তৈরি করার সম্পূর্ণ পদ্ধতি
• 📋 Formset Factory-এর ব্যবহার (formset_factory, modelformset_factory)
• 📊 Management Form-এর গুরুত্ব
• 🔄 Formset-এ ডেটা প্রসেস করা
• ➕ Dynamic Formset (যোগ/অপসারণ)
• 🧩 Inline Formset (সম্পর্কিত মডেলের জন্য)
• ⚠️ Formset-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে Formset-এর ব্যবহারিক প্রয়োগ

───────────

১০৮.১ Formset-এর পরিচয়

১০৮.১.১ 🔍 Formset কী?

Formset হলো Django-র একটি ফিচার যা একাধিক ফর্মকে একটি গ্রুপে সংগঠিত করে। এটি আপনাকে একই পেজে একাধিক ফর্ম একসাথে দেখাতে এবং প্রসেস করতে সাহায্য করে। Formset ব্যবহার করলে আপনি:

· একাধিক রেকর্ড একসাথে তৈরি/আপডেট করতে পারেন
· একই ধরণের ফর্ম বারবার লিখতে হয় না
· ডায়নামিকভাবে ফর্ম যোগ/অপসারণ করতে পারেন

সহজ ভাষায়: Formset হলো ফর্মের "গুচ্ছ" —একাধিক ফর্ম একসাথে, একই পেজে।

---

১০৮.১.२ 🎯 Formset কেন ব্যবহার করবেন?

Formset-এর ব্যবহার অপরিসীম, কারণ:

১. 🚀 একাধিক রেকর্ড – একসাথে একাধিক রেকর্ড তৈরি/আপডেট করা যায়
२. 📋 কোড কমানো – একই ফর্ম বারবার লিখতে হয় না
३. 🔄 ডায়নামিক – ফর্ম যোগ/অপসারণ করা যায় (জাভাস্ক্রিপ্ট সহ)
४. 🔗 সম্পর্কিত ডেটা – Inline Formset দিয়ে সম্পর্কিত মডেলের ডেটা ম্যানেজ করা যায়
५. ⏱️ সময় সাশ্রয় – ইউজারের জন্য সময় বাঁচায় (একসাথে অনেক ডেটা দেওয়া যায়)

---

১০৮.১.३ 📊 Formset-এর প্রকারভেদ

Formset প্রকার বর্ণনা ব্যবহার
formset_factory সাধারণ Formset একাধিক সাধারণ ফর্ম
modelformset_factory ModelFormset একাধিক ModelForm
inlineformset_factory Inline Formset সম্পর্কিত মডেলের জন্য

---

১০৮.২ Formset তৈরি করা (formset_factory)

১০৮.২.१ 🏗️ formset_factory দিয়ে Formset তৈরি

```python
# forms.py
from django import forms
from django.forms import formset_factory

# 📝 ১. একটি সাধারণ ফর্ম তৈরি
class BookForm(forms.Form):
    title = forms.CharField(
        max_length=200,
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Book title'})
    )
    author = forms.CharField(
        max_length=100,
        widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Author name'})
    )
    price = forms.DecimalField(
        max_digits=10,
        decimal_places=2,
        widget=forms.NumberInput(attrs={'class': 'form-control', 'placeholder': '0.00'})
    )
    
    def clean_price(self):
        price = self.cleaned_data.get('price')
        if price is not None and price < 0:
            raise forms.ValidationError('Price cannot be negative.')
        return price

# 📋 ২. Formset তৈরি (২টি ফর্ম)
BookFormSet = formset_factory(BookForm, extra=2, max_num=5)

# 📋 ৩. Formset তৈরি (কাস্টম validation সহ)
class BaseBookFormSet(forms.BaseFormSet):
    def clean(self):
        """
        ✅ Formset-level validation.
        """
        # সব ফর্মের ডেটা চেক
        titles = []
        for form in self.forms:
            if form.cleaned_data:
                title = form.cleaned_data.get('title')
                if title:
                    if title in titles:
                        raise forms.ValidationError('Duplicate book titles are not allowed.')
                    titles.append(title)

BookFormSetWithValidation = formset_factory(
    BookForm,
    formset=BaseBookFormSet,
    extra=2,
    max_num=5
)
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: from django import forms এবং from django.forms import formset_factory
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: forms এবং formset_factory ইম্পোর্ট করা।

⚙️ এই লাইন কী করে:

· forms – ফর্ম তৈরির জন্য
· formset_factory – Formset তৈরির ফাংশন

───────────

📌 Line 5-6: class BookForm(forms.Form):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: একটি সাধারণ ফর্ম তৈরি করা, যা Formset-এ ব্যবহার হবে।

───────────

📌 Line 21: BookFormSet = formset_factory(BookForm, extra=2, max_num=5)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: BookForm-এর একটি Formset তৈরি করা।

⚙️ এই লাইন কী করে:

· formset_factory(BookForm) – BookForm-এর Formset তৈরি
· extra=2 – ২টি খালি ফর্ম অতিরিক্ত দেখাবে
· max_num=5 – সর্বোচ্চ ৫টি ফর্ম

⚠️ এই লাইন না থাকলে: Formset তৈরি করা সম্ভব হতো না।

───────────
📝 Line 21-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: BookFormSet – 📛 Formset-এর নাম
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: formset_factory – 🏭 Formset তৈরির ফাংশন
Word 4: (BookForm – 📝 কোন ফর্মের Formset
Word 5: , extra=2 – ➕ ২টি খালি ফর্ম
Word 6: , max_num=5) – 🔢 সর্বোচ্চ ৫টি ফর্ম

───────────────────────────────────────────────────────────────────────

📌 Line 24-34: class BaseBookFormSet(forms.BaseFormSet):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Formset-লেভেল ভ্যালিডেশন যোগ করার জন্য বেস Formset ক্লাস তৈরি করা।

⚙️ এই লাইন কী করে:

· forms.BaseFormSet থেকে ইনহেরিট করে
· clean() মেথড ওভাররাইড করে
· সব ফর্মের ডেটা একসাথে ভ্যালিডেট করে

───────────
📝 Line 24-34-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: BaseBookFormSet – 📛 বেস ফর্মসেটের নাম
Word 3: (forms.BaseFormSet) – 🧬 ইনহেরিটেন্স
Word 4: def clean(self): – 🔄 ফর্মসেট-লেভেল ক্লিন
Word 5: for form in self.forms: – 🔁 সব ফর্ম লুপ
Word 6: if form.cleaned_data: – ✅ ফর্ম ভ্যালিড কিনা
Word 7: title = form.cleaned_data.get('title') – 📛 টাইটেল
Word 8: if title in titles: – 🔍 ডুপ্লিকেট চেক
Word 9: raise forms.ValidationError(...) – ❌ এরর রেইজ

───────────────────────────────────────────────────────────────────────

১০৮.২.२ 📊 Management Form

Formset-এর সাথে একটি Management Form থাকে, যা Formset-এর মেটাডেটা ধারণ করে। এটি ফর্মসেটের জন্য অত্যন্ত গুরুত্বপূর্ণ।

```html
<!-- management form -->
{{ formset.management_form }}

<!-- এটি নিচের HTML তৈরি করে -->
<input type="hidden" name="form-TOTAL_FORMS" value="3" id="id_form-TOTAL_FORMS">
<input type="hidden" name="form-INITIAL_FORMS" value="1" id="id_form-INITIAL_FORMS">
<input type="hidden" name="form-MIN_NUM_FORMS" value="0" id="id_form-MIN_NUM_FORMS">
<input type="hidden" name="form-MAX_NUM_FORMS" value="5" id="id_form-MAX_NUM_FORMS">
```

Management Form-এর ফিল্ডসমূহ:

ফিল্ড বর্ণনা
TOTAL_FORMS ফর্মসেটে মোট কতটি ফর্ম আছে
INITIAL_FORMS প্রাথমিক (ইতিমধ্যে বিদ্যমান) ফর্মের সংখ্যা
MIN_NUM_FORMS সর্বনিম্ন ফর্মের সংখ্যা
MAX_NUM_FORMS সর্বোচ্চ ফর্মের সংখ্যা

---

১০৮.৩ Formset-এ ডেটা প্রসেস করা

১০৮.৩.১ 📋 Formset ডেটা প্রসেস (views.py)

```python
# views.py
from django.shortcuts import render, redirect
from .forms import BookForm, BookFormSetWithValidation

def create_books_view(request):
    """
    📚 Create multiple books using formset.
    """
    if request.method == 'POST':
        # 📝 POST ডেটা থেকে Formset তৈরি
        formset = BookFormSetWithValidation(request.POST)
        
        # ✅ Formset ভ্যালিডেশন
        if formset.is_valid():
            # ✅ সব ফর্মের ডেটা প্রসেস
            books_data = []
            for form in formset:
                if form.cleaned_data:
                    # প্রতিটি ফর্মের ডেটা
                    title = form.cleaned_data['title']
                    author = form.cleaned_data['author']
                    price = form.cleaned_data['price']
                    books_data.append({
                        'title': title,
                        'author': author,
                        'price': price,
                    })
            
            # 💾 ডেটা সেভ (বা অন্য কাজ)
            # Book.objects.bulk_create([Book(**data) for data in books_data])
            
            return redirect('book_list')
    else:
        # 📝 খালি Formset (GET রিকোয়েস্ট)
        formset = BookFormSetWithValidation()
    
    return render(request, 'books/create.html', {'formset': formset})
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: Imports
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
from django.shortcuts import render, redirect
from .forms import BookForm, BookFormSetWithValidation
```

───────────

📌 Line 4: def create_books_view(request):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: View ফাংশন ডিফাইন করা।

───────────

📌 Line 7: if request.method == 'POST':
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: POST রিকোয়েস্ট চেক করা (ফর্ম সাবমিট)।

───────────

📌 Line 9: formset = BookFormSetWithValidation(request.POST)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: POST ডেটা থেকে Formset তৈরি করা।

⚙️ এই লাইন কী করে:

· request.POST – সাবমিট করা ডেটা
· BookFormSetWithValidation – Formset ক্লাস
· ফর্মসেট ইনস্ট্যান্স তৈরি করে

───────────

📌 Line 12: if formset.is_valid():
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Formset ভ্যালিডেশন চেক করা।

⚙️ এই লাইন কী করে:

· সব ফর্মের ভ্যালিডেশন চালায়
· Formset-লেভেল ভ্যালিডেশন চালায়
· সব ঠিক থাকলে True, না হলে False

───────────

📌 Line 14-22: সব ফর্মের ডেটা প্রসেস
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```python
books_data = []
for form in formset:
    if form.cleaned_data:
        title = form.cleaned_data['title']
        author = form.cleaned_data['author']
        price = form.cleaned_data['price']
        books_data.append({
            'title': title,
            'author': author,
            'price': price,
        })
```

🔍 এই লাইনের উদ্দেশ্য: প্রতিটি ফর্মের ডেটা সংগ্রহ করা।

⚙️ এই লাইন কী করে:

· for form in formset – সব ফর্ম লুপ
· form.cleaned_data – প্রতিটি ফর্মের ক্লিন ডেটা
· books_data লিস্টে ডেটা যোগ

───────────

📌 Line 25: return redirect('book_list')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: সফল হলে book_list পেজে রিডাইরেক্ট করা।

───────────

📌 Line 27: formset = BookFormSetWithValidation()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: GET রিকোয়েস্টের জন্য খালি Formset তৈরি করা।

───────────

১০৮.৪ ModelFormset

১০৮.৪.१ 🏗️ modelformset_factory দিয়ে ModelFormset তৈরি

```python
# forms.py
from django.forms import modelformset_factory
from .models import Book

# 📋 ModelFormset তৈরি
BookModelFormSet = modelformset_factory(
    Book,
    fields=['title', 'author', 'price'],
    extra=2,
    max_num=5,
    widgets={
        'title': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Book title'}),
        'author': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Author name'}),
        'price': forms.NumberInput(attrs={'class': 'form-control', 'placeholder': '0.00'}),
    },
    labels={
        'title': 'Book Title',
        'author': 'Author Name',
        'price': 'Price ($)',
    },
    help_texts={
        'title': 'Enter the book title',
        'author': 'Enter the author name',
        'price': 'Enter the price',
    },
    error_messages={
        'title': {
            'required': 'Title is required.',
        },
    },
)

# 📋 ModelFormset with custom validation
class BaseBookModelFormSet(forms.BaseModelFormSet):
    def clean(self):
        """
        ✅ Formset-level validation for ModelFormset.
        """
        titles = []
        for form in self.forms:
            if form.cleaned_data:
                title = form.cleaned_data.get('title')
                if title:
                    if title in titles:
                        raise forms.ValidationError('Duplicate book titles are not allowed.')
                    titles.append(title)

BookModelFormSetWithValidation = modelformset_factory(
    Book,
    formset=BaseBookModelFormSet,
    fields=['title', 'author', 'price'],
    extra=2,
    max_num=5
)
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1: from django.forms import modelformset_factory
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: modelformset_factory ইম্পোর্ট করা।

───────────

📌 Line 4: BookModelFormSet = modelformset_factory(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Book মডেলের জন্য ModelFormset তৈরি করা।

⚙️ এই লাইন কী করে:

· model=Book – কোন মডেলের জন্য
· fields=['title', 'author', 'price'] – কোন ফিল্ডগুলো
· extra=2 – ২টি খালি ফর্ম
· max_num=5 – সর্বোচ্চ ৫টি
· widgets – উইজেট কাস্টমাইজেশন
· labels – লেবেল কাস্টমাইজেশন
· help_texts – হেল্প টেক্সট
· error_messages – এরর মেসেজ

───────────

১০৮.৪.२ 📋 ModelFormset ডেটা প্রসেস

```python
# views.py
from django.shortcuts import render, redirect
from .forms import BookModelFormSetWithValidation

def manage_books_view(request):
    """
    📚 Manage books using ModelFormset.
    """
    # 📋 সব বই লোড
    books = Book.objects.all()
    
    if request.method == 'POST':
        # 📝 POST ডেটা থেকে Formset তৈরি (queryset পাস)
        formset = BookModelFormSetWithValidation(
            request.POST,
            queryset=books
        )
        
        if formset.is_valid():
            # 💾 সব বই সেভ (তৈরি + আপডেট + ডিলিট)
            formset.save()
            return redirect('book_list')
    else:
        # 📝 GET রিকোয়েস্টের জন্য Formset (queryset পাস)
        formset = BookModelFormSetWithValidation(queryset=books)
    
    return render(request, 'books/manage.html', {'formset': formset})
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 9: books = Book.objects.all()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ডেটাবেস থেকে সব বই লোড করা।

───────────

📌 Line 12: formset = BookModelFormSetWithValidation(request.POST, queryset=books)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: POST ডেটা এবং queryset পাস করে Formset তৈরি করা।

⚙️ এই লাইন কী করে:

· request.POST – সাবমিট করা ডেটা
· queryset=books – ডেটাবেসের বইগুলো
· Formset তৈরি করে

───────────

📌 Line 16: formset.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: সব ফর্মের ডেটা ডেটাবেসে সেভ করা।

⚙️ এই লাইন কী করে:

· নতুন বই তৈরি
· বিদ্যমান বই আপডেট
· ডিলিট করা বই ডিলিট

⚠️ এই লাইন না থাকলে: ডেটা সেভ হতো না।

───────────

১০৮.৫ Inline Formset

১০৮.৫.१ 🏗️ inlineformset_factory দিয়ে Inline Formset তৈরি

```python
# models.py
class Course(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()

class Lesson(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='lessons')
    title = models.CharField(max_length=200)
    content = models.TextField()
    order = models.IntegerField(default=0)

# forms.py
from django.forms import inlineformset_factory

# 📋 Inline Formset তৈরি (Course-এর সাথে Lesson)
LessonInlineFormSet = inlineformset_factory(
    Course,           # প্যারেন্ট মডেল
    Lesson,           # চাইল্ড মডেল
    fields=['title', 'content', 'order'],
    extra=1,
    max_num=5,
    can_delete=True,  # 🗑️ ডিলিট অপশন
    widgets={
        'title': forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Lesson title'}),
        'content': forms.Textarea(attrs={'class': 'form-control', 'rows': 3}),
        'order': forms.NumberInput(attrs={'class': 'form-control', 'placeholder': '0'}),
    },
    labels={
        'title': 'Lesson Title',
        'content': 'Lesson Content',
        'order': 'Order',
    },
)

# views.py
def manage_lessons_view(request, course_id):
    """
    📖 Manage lessons for a course using Inline Formset.
    """
    course = get_object_or_404(Course, id=course_id)
    
    if request.method == 'POST':
        # 📝 Inline Formset তৈরি
        formset = LessonInlineFormSet(
            request.POST,
            instance=course  # 🔗 প্যারেন্ট ইনস্ট্যান্স পাস
        )
        
        if formset.is_valid():
            # 💾 সব লেসন সেভ
            formset.save()
            return redirect('course_detail', course_id=course.id)
    else:
        # 📝 GET রিকোয়েস্ট
        formset = LessonInlineFormSet(instance=course)
    
    return render(request, 'courses/manage_lessons.html', {
        'formset': formset,
        'course': course,
    })
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1: from django.forms import inlineformset_factory
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: inlineformset_factory ইম্পোর্ট করা।

───────────

📌 Line 4-5: LessonInlineFormSet = inlineformset_factory(...)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Course এবং Lesson-এর জন্য Inline Formset তৈরি করা।

⚙️ এই লাইন কী করে:

· Course – প্যারেন্ট মডেল
· Lesson – চাইল্ড মডেল
· fields=['title', 'content', 'order'] – কোন ফিল্ডগুলো
· extra=1 – ১টি খালি ফর্ম
· max_num=5 – সর্বোচ্চ ৫টি
· can_delete=True – ডিলিট অপশন
· widgets – উইজেট কাস্টমাইজেশন
· labels – লেবেল কাস্টমাইজেশন

───────────

📌 Line 27: formset = LessonInlineFormSet(request.POST, instance=course)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Inline Formset তৈরি করা।

⚙️ এই লাইন কী করে:

· request.POST – সাবমিট করা ডেটা
· instance=course – প্যারেন্ট ইনস্ট্যান্স (কোন কোর্সের)

───────────

📌 Line 31: formset.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: সব লেসন সেভ করা।

⚙️ এই লাইন কী করে:

· নতুন লেসন তৈরি
· বিদ্যমান লেসন আপডেট
· ডিলিট করা লেসন ডিলিট

───────────

১০৮.৬ Skillion প্রজেক্টে Formset-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে Formset-এর ব্যবহার:

```python
# courses/models.py
class Course(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()
    instructor = models.ForeignKey(User, on_delete=models.CASCADE)

class Lesson(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='lessons')
    title = models.CharField(max_length=200)
    content = models.TextField()
    order = models.IntegerField(default=0)
    video_url = models.URLField(blank=True)
    
    class Meta:
        ordering = ['order']

class Quiz(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='quizzes')
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)

class Question(models.Model):
    quiz = models.ForeignKey(Quiz, on_delete=models.CASCADE, related_name='questions')
    text = models.TextField()
    option_a = models.CharField(max_length=200)
    option_b = models.CharField(max_length=200)
    option_c = models.CharField(max_length=200)
    option_d = models.CharField(max_length=200)
    correct_answer = models.CharField(max_length=1, choices=[
        ('A', 'Option A'),
        ('B', 'Option B'),
        ('C', 'Option C'),
        ('D', 'Option D'),
    ])

# courses/forms.py
from django import forms
from django.forms import modelformset_factory, inlineformset_factory
from .models import Course, Lesson, Quiz, Question

# 📋 1. Lesson Inline Formset
class BaseLessonFormSet(forms.BaseInlineFormSet):
    def clean(self):
        """
        ✅ Validate that lesson orders are unique.
        """
        orders = []
        for form in self.forms:
            if form.cleaned_data:
                order = form.cleaned_data.get('order')
                if order is not None:
                    if order in orders:
                        raise forms.ValidationError('Duplicate lesson orders are not allowed.')
                    orders.append(order)
        return super().clean()

LessonFormSet = inlineformset_factory(
    Course,
    Lesson,
    formset=BaseLessonFormSet,
    fields=['title', 'content', 'order', 'video_url'],
    extra=1,
    max_num=20,
    can_delete=True,
    widgets={
        'title': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Lesson title'
        }),
        'content': forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 3,
            'placeholder': 'Lesson content'
        }),
        'order': forms.NumberInput(attrs={
            'class': 'form-control',
            'placeholder': '0'
        }),
        'video_url': forms.URLInput(attrs={
            'class': 'form-control',
            'placeholder': 'https://www.youtube.com/watch?v=...'
        }),
    },
    labels={
        'title': 'Lesson Title',
        'content': 'Lesson Content',
        'order': 'Order',
        'video_url': 'Video URL',
    },
    help_texts={
        'title': 'Enter a descriptive title',
        'content': 'Write the lesson content',
        'order': 'Order of the lesson',
        'video_url': 'Optional video URL',
    },
)

# 📋 2. Question Inline Formset
class BaseQuestionFormSet(forms.BaseInlineFormSet):
    def clean(self):
        """
        ✅ Validate that questions have correct answers.
        """
        for form in self.forms:
            if form.cleaned_data:
                correct = form.cleaned_data.get('correct_answer')
                if correct not in ['A', 'B', 'C', 'D']:
                    raise forms.ValidationError('Please select a valid correct answer.')
        return super().clean()

QuestionFormSet = inlineformset_factory(
    Quiz,
    Question,
    formset=BaseQuestionFormSet,
    fields=['text', 'option_a', 'option_b', 'option_c', 'option_d', 'correct_answer'],
    extra=1,
    max_num=10,
    can_delete=True,
    widgets={
        'text': forms.Textarea(attrs={
            'class': 'form-control',
            'rows': 2,
            'placeholder': 'Question text'
        }),
        'option_a': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Option A'
        }),
        'option_b': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Option B'
        }),
        'option_c': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Option C'
        }),
        'option_d': forms.TextInput(attrs={
            'class': 'form-control',
            'placeholder': 'Option D'
        }),
        'correct_answer': forms.Select(attrs={
            'class': 'form-select'
        }),
    },
    labels={
        'text': 'Question',
        'option_a': 'Option A',
        'option_b': 'Option B',
        'option_c': 'Option C',
        'option_d': 'Option D',
        'correct_answer': 'Correct Answer',
    },
)

# views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib.auth.decorators import login_required
from .models import Course, Quiz
from .forms import LessonFormSet, QuestionFormSet

@login_required
def manage_lessons_view(request, course_id):
    """
    📖 Manage lessons for a course.
    """
    course = get_object_or_404(Course, id=course_id, instructor=request.user)
    
    if request.method == 'POST':
        formset = LessonFormSet(request.POST, instance=course)
        if formset.is_valid():
            formset.save()
            return redirect('course_detail', course_id=course.id)
    else:
        formset = LessonFormSet(instance=course)
    
    return render(request, 'courses/manage_lessons.html', {
        'formset': formset,
        'course': course,
    })

@login_required
def manage_quiz_view(request, course_id):
    """
    📝 Create or edit a quiz with questions.
    """
    course = get_object_or_404(Course, id=course_id, instructor=request.user)
    
    # 📋 Quiz তৈরি বা GET
    quiz = Quiz.objects.filter(course=course).first()
    
    if request.method == 'POST':
        if quiz:
            # ✅ বিদ্যমান কুইজ আপডেট
            formset = QuestionFormSet(request.POST, instance=quiz)
        else:
            # ✅ নতুন কুইজ তৈরি
            quiz = Quiz.objects.create(
                course=course,
                title=f"Quiz for {course.title}",
                description="Answer all questions"
            )
            formset = QuestionFormSet(request.POST, instance=quiz)
        
        if formset.is_valid():
            formset.save()
            return redirect('course_detail', course_id=course.id)
    else:
        if quiz:
            formset = QuestionFormSet(instance=quiz)
        else:
            # নতুন কুইজের জন্য খালি ফর্মসেট
            quiz = Quiz.objects.create(
                course=course,
                title=f"Quiz for {course.title}",
                description="Answer all questions"
            )
            formset = QuestionFormSet(instance=quiz)
    
    return render(request, 'courses/manage_quiz.html', {
        'formset': formset,
        'course': course,
        'quiz': quiz,
    })

# templates/courses/manage_lessons.html
"""
<form method="post">
    {% csrf_token %}
    {{ formset.management_form }}
    
    {% for form in formset %}
        <div class="lesson-form">
            {{ form.id }}
            <div class="row">
                <div class="col-md-6">
                    {{ form.title.label_tag }}
                    {{ form.title }}
                </div>
                <div class="col-md-2">
                    {{ form.order.label_tag }}
                    {{ form.order }}
                </div>
                <div class="col-md-4">
                    {{ form.video_url.label_tag }}
                    {{ form.video_url }}
                </div>
            </div>
            <div class="row">
                <div class="col-md-12">
                    {{ form.content.label_tag }}
                    {{ form.content }}
                </div>
            </div>
            {% if form.instance.pk %}
                <div class="form-check">
                    {{ form.DELETE }}
                    <label class="form-check-label" for="{{ form.DELETE.id_for_label }}">
                        Delete this lesson
                    </label>
                </div>
            {% endif %}
            <hr>
        </div>
    {% endfor %}
    
    <button type="submit" class="btn btn-primary">Save Lessons</button>
</form>
"""
```

───────────

📝 সারাংশ (Summary)

• 🎯 Formset হলো একাধিক ফর্মের সংগ্রহ, যা একসাথে প্রদর্শন ও প্রসেস করে
• 🏗️ formset_factory – সাধারণ Formset তৈরি
• 🏗️ modelformset_factory – ModelFormset তৈরি (Model-এর সাথে)
• 🏗️ inlineformset_factory – Inline Formset তৈরি (সম্পর্কিত মডেলের জন্য)
• 📊 Management Form – Formset-এর মেটাডেটা ধারণ করে
• 🔄 formset.is_valid() – সব ফর্ম ভ্যালিডেট করে
• 💾 formset.save() – সব ডেটা ডেটাবেসে সেভ করে
• 🗑️ can_delete=True – ডিলিট অপশন যোগ করে
• 💼 Skillion-এ Formset ব্যবহার: LessonFormSet, QuestionFormSet

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ Management Form ভুলে যাওয়া – {{ formset.management_form }} টেমপ্লেটে না দেওয়া। ✅ সমাধান: management_form যোগ করুন।

২. ❌ queryset না পাস করা – ModelFormset-এ queryset পাস না করা। ✅ সমাধান: queryset=books পাস করুন।

৩. ❌ instance না পাস করা – Inline Formset-এ instance পাস না করা। ✅ সমাধান: instance=course পাস করুন।

৪. ❌ can_delete=True না দেওয়া – ডিলিট অপশন না থাকা। ✅ সমাধান: can_delete=True দিন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📋 Management Form সব সময় দিন:

```html
{{ formset.management_form }}
```

২. 📊 formset.is_valid() চেক করুন:

```python
if formset.is_valid():
    formset.save()
```

৩. 🗑️ can_delete=True ব্যবহার করুন:

```python
can_delete=True  # ডিলিট চেকবক্স যোগ
```

४. 📋 queryset পাস করতে ভুলবেন না:

```python
formset = BookModelFormSet(queryset=Book.objects.all())
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🎯 Formset কী এবং কেন ব্যবহার করবেন?

উত্তর: Formset হলো একাধিক ফর্মের সংগ্রহ, যা একই পেজে একাধিক ফর্ম দেখাতে ও প্রসেস করতে সাহায্য করে। একাধিক রেকর্ড একসাথে তৈরি/আপডেটের জন্য।

---

প্রশ্ন ২: 📋 Management Form কী?

উত্তর: Management Form Formset-এর মেটাডেটা ধারণ করে (TOTAL_FORMS, INITIAL_FORMS, MIN_NUM_FORMS, MAX_NUM_FORMS)।

---

প্রশ্ন ৩: 🔗 Inline Formset কী?

উত্তর: Inline Formset হলো সম্পর্কিত মডেলের জন্য (যেমন Course-এর সাথে Lesson), যা ForeignKey-এর মাধ্যমে সংযুক্ত।

---

প্রশ্ন ৪: 💾 formset.save() কী করে?

উত্তর: formset.save() সব ফর্মের ডেটা ডেটাবেসে সেভ করে (তৈরি, আপডেট, ডিলিট)।

---

প্রশ্ন ৫: 🗑️ can_delete=True কী করে?

উত্তর: can_delete=True ফর্মসেটে ডিলিট চেকবক্স যোগ করে, যা ইউজারকে ফর্ম ডিলিট করতে দেয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০৯-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই