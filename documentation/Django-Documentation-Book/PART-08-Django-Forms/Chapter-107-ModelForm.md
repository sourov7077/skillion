━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৭: ModelForm
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 পূর্ববর্তী অধ্যায়ে আমরা Form Cleaning Methods সম্পর্কে বিস্তারিত জেনেছি। এখন আমরা Django Forms-এর সবচেয়ে শক্তিশালী এবং গুরুত্বপূর্ণ ফিচার—ModelForm—সম্পর্কে জানবো। ModelForm হলো Django-র একটি বিশেষ ফর্ম যা সরাসরি Model-এর সাথে সংযুক্ত থাকে। এটি Model-এর ফিল্ড থেকে স্বয়ংক্রিয়ভাবে ফর্ম তৈরি করে, ডেটা ভ্যালিডেট করে, এবং ডেটাবেসে সংরক্ষণ করে। এই অধ্যায়ে আমরা ModelForm-এর প্রতিটি দিক অত্যন্ত সহজ ও বিস্তারিতভাবে জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• 🎯 ModelForm কী এবং কেন এটি অপরিহার্য
• 🏗️ ModelForm তৈরি করার সম্পূর্ণ পদ্ধতি
• 📋 Meta Class-এর ব্যবহার (model, fields, exclude, widgets, labels, help_texts)
• 🔄 ModelForm-এ ডেটা সেভ করা (save() মেথড)
• ✅ ModelForm-এ ভ্যালিডেশন (clean_<field>(), clean())
• 🖍️ ModelForm-এ Widget কাস্টমাইজেশন
• 🔗 ModelForm-এ সম্পর্কিত মডেল (ForeignKey, ManyToManyField)
• 🧩 ModelForm-এ ইনহেরিটেন্স
• ⚠️ ModelForm-এর সাধারণ ভুল ও সমাধান
• 💼 Skillion প্রজেক্টে ModelForm-এর ব্যবহারিক প্রয়োগ

───────────

১০৭.১ ModelForm-এর পরিচয়

১০৭.১.১ 🔍 ModelForm কী?

ModelForm হলো Django-র একটি বিশেষ ফর্ম যা সরাসরি একটি Model-এর সাথে সংযুক্ত থাকে। এটি Model-এর ফিল্ড থেকে স্বয়ংক্রিয়ভাবে ফর্ম ফিল্ড তৈরি করে, ডেটা ভ্যালিডেট করে, এবং ডেটাবেসে সংরক্ষণ করে। ModelForm ব্যবহার করলে আপনাকে আলাদাভাবে ফর্ম ফিল্ড ডিফাইন করতে হয় না—Django Model থেকেই সব ফিল্ড নিয়ে আসে।

সহজ ভাষায়: ModelForm হলো ফর্মের "অটো-জেনারেটর" —আপনি একটি Model দিন, Django নিজেই ফর্ম তৈরি করে দেয়, ভ্যালিডেট করে, এবং ডেটাবেসে সেভ করে।

---

১০৭.১.२ 🎯 ModelForm কেন ব্যবহার করবেন?

ModelForm-এর ব্যবহার অপরিসীম, কারণ:

১. 🚀 দ্রুত ডেভেলপমেন্ট – ফর্ম ফিল্ড ম্যানুয়ালি লিখতে হয় না
२. 🔄 অটোমেশন – Model থেকে ফিল্ড, ভ্যালিডেশন, এবং সেভ লজিক অটো-জেনারেট হয়
३. 📋 কোড কমানো – কম কোড, বেশি কাজ
४. 🛡️ কনসিসটেন্সি – Model এবং Form সব সময় সিঙ্ক থাকে
५. 🔧 রক্ষণাবেক্ষণ – Model পরিবর্তন করলে Form স্বয়ংক্রিয়ভাবে আপডেট হয়
६. 💾 সহজ সেভ – form.save() এক লাইনেই ডেটাবেসে সেভ হয়

---

১০৭.১.३ 📊 Form বনাম ModelForm

বৈশিষ্ট্য Form ModelForm
ফিল্ড ডিফাইন ম্যানুয়ালি Model থেকে অটো
ভ্যালিডেশন ম্যানুয়ালি Model + ম্যানুয়াল
সেভ করা ম্যানুয়ালি form.save()
কোড বেশি কম
রক্ষণাবেক্ষণ কঠিন সহজ
নমনীয়তা বেশি কম (কিন্তু কাস্টমাইজেশন সম্ভব)
ব্যবহার সাধারণ ফর্ম Model-ভিত্তিক ফর্ম

---

১০৭.২ ModelForm তৈরি করা

১০৭.২.१ 🏗️ বেসিক ModelForm

```python
# models.py
from django.db import models

class Post(models.Model):
    """📝 Blog post model."""
    title = models.CharField(max_length=200)
    content = models.TextField()
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    is_published = models.BooleanField(default=False)
    
    def __str__(self):
        return self.title

# forms.py
from django import forms
from .models import Post

class PostForm(forms.ModelForm):
    """
    📝 ModelForm for Post model.
    🔄 Automatically generates form fields from Post model.
    """
    
    class Meta:
        model = Post  # 📌 কোন মডেলের জন্য ফর্ম
        fields = ['title', 'content', 'is_published']  # 📋 কোন ফিল্ডগুলো রাখব
        # অথবা
        # exclude = ['author', 'created_at', 'updated_at']  # 🚫 কোন ফিল্ড বাদ দেব

# views.py
from django.shortcuts import render, redirect
from .forms import PostForm

def create_post_view(request):
    """📝 Create a new post."""
    if request.method == 'POST':
        form = PostForm(request.POST)
        if form.is_valid():
            # ✅ ফর্ম সেভ (author সহ)
            post = form.save(commit=False)  # commit=False → এখনো সেভ করব না
            post.author = request.user  # 👤 author সেট করি
            post.save()  # 💾 ডেটাবেসে সেভ
            return redirect('post_detail', post_id=post.id)
    else:
        form = PostForm()  # 📝 খালি ফর্ম
    
    return render(request, 'create_post.html', {'form': form})
```

───────────

📖 Line-বাই-লাইন ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 Line 1-2: from django import forms এবং from .models import Post
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: forms মডিউল এবং Post মডেল ইম্পোর্ট করা।

───────────

📌 Line 4: class PostForm(forms.ModelForm):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: PostForm নামের একটি ModelForm ডিফাইন করা, যা forms.ModelForm থেকে ইনহেরিট করে।

⚙️ এই লাইন কী করে:

· PostForm ক্লাস তৈরি করে
· এটি forms.ModelForm-এর সাবক্লাস
· Model-এর সাথে সংযুক্ত ফর্ম

⚠️ এই লাইন না থাকলে: ModelForm তৈরি করা সম্ভব হতো না।

───────────
📝 Line 4-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: class – 🔤 ক্লাস কীওয়ার্ড
Word 2: PostForm – 📛 ফর্মের নাম
Word 3: (forms.ModelForm) – 🧬 ইনহেরিটেন্স (forms.ModelForm থেকে)

───────────────────────────────────────────────────────────────────────

📌 Line 8: class Meta:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: Meta ক্লাস ডিফাইন করা, যা ModelForm-এর কনফিগারেশন ধারণ করে।

⚙️ এই লাইন কী করে:

· Meta ক্লাস তৈরি করে
· model, fields, exclude, widgets, labels ইত্যাদি কনফিগার করে

⚠️ এই লাইন না থাকলে: ModelForm কাজ করত না; Model উল্লেখ করা সম্ভব হতো না।

───────────

📌 Line 9: model = Post
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: কোন মডেলের জন্য ফর্ম তৈরি হবে—তা নির্ধারণ করা।

⚙️ এই লাইন কী করে:

· Post মডেলের সাথে ফর্ম সংযুক্ত করে
· Django Post মডেল থেকে ফিল্ড নিয়ে ফর্ম তৈরি করে

⚠️ এই লাইন না থাকলে: ModelForm কোন মডেলের সাথে সংযুক্ত হবে—তা জানত না।

───────────
📝 Line 9-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: model – 📦 মডেল অ্যাট্রিবিউট
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: Post – 📛 মডেলের নাম

───────────────────────────────────────────────────────────────────────

📌 Line 10: fields = ['title', 'content', 'is_published']
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: ফর্মে কোন ফিল্ডগুলো রাখব—তা নির্ধারণ করা।

⚙️ এই লাইন কী করে:

· একটি লিস্ট আকারে ফিল্ডের নাম দেয়
· শুধু উল্লেখিত ফিল্ডগুলো ফর্মে আসবে
· বাকি ফিল্ডগুলো (যেমন author, created_at) ফর্মে থাকবে না

⚠️ এই লাইন না থাকলে: সব ফিল্ড ফর্মে আসত (যা আমরা চাই নাও হতে পারে)।

───────────
📝 Line 10-এর শব্দ-বাই-শব্দ বিশ্লেষণ:
─────────────────────────────────────────────────

Word 1: fields – 📋 ফিল্ড লিস্ট অ্যাট্রিবিউট
Word 2: = – 🔗 অ্যাসাইনমেন্ট
Word 3: ['title', 'content', 'is_published'] – 📋 ফিল্ডের নামের লিস্ট

───────────────────────────────────────────────────────────────────────

📌 Line 11: # exclude = ['author', 'created_at', 'updated_at']
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য: fields-এর বিকল্প পদ্ধতি—কোন ফিল্ডগুলো বাদ দেব।

⚙️ এই লাইন কী করে:

· exclude ব্যবহার করে ফিল্ড বাদ দেয়া যায়
· উল্লেখিত ফিল্ডগুলো ফর্মে আসবে না
· বাকি সব ফিল্ড আসবে

⚠️ fields এবং exclude একসাথে ব্যবহার করা যায় না।

───────────

১০৭.২.२ 📋 fields এবং exclude-এর ব্যবহার

```python
# ✅ পদ্ধতি ১: fields ব্যবহার (কোন ফিল্ডগুলো রাখব)
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = ['title', 'content', 'is_published']
        # শুধু title, content, is_published ফর্মে আসবে

# ✅ পদ্ধতি ২: exclude ব্যবহার (কোন ফিল্ডগুলো বাদ দেব)
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        exclude = ['author', 'created_at', 'updated_at']
        # author, created_at, updated_at বাদে সব ফর্মে আসবে

# ✅ পদ্ধতি ৩: সব ফিল্ড (__all__)
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = '__all__'
        # সব ফিল্ড ফর্মে আসবে

# ✅ পদ্ধতি ৪: খালি (কোনো ফিল্ড না)
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = []  # খালি ফর্ম (কাজে লাগে না সাধারণত)
```

───────────

১০৭.৩ ModelForm-এ Meta Class-এর অপশনসমূহ

১০৭.৩.१ 📋 Meta Class-এর সব অপশন

```python
class PostForm(forms.ModelForm):
    """
    📝 ModelForm with all Meta options.
    """
    
    class Meta:
        # 1️⃣ model: কোন মডেল
        model = Post
        
        # 2️⃣ fields: কোন ফিল্ডগুলো রাখব
        fields = ['title', 'content', 'is_published']
        
        # 3️⃣ exclude: কোন ফিল্ডগুলো বাদ দেব
        # exclude = ['author', 'created_at']
        
        # 4️⃣ widgets: ফিল্ডের উইজেট কাস্টমাইজ
        widgets = {
            'title': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Enter post title'
            }),
            'content': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 10,
                'placeholder': 'Write your post content...'
            }),
            'is_published': forms.CheckboxInput(attrs={
                'class': 'form-check-input'
            }),
        }
        
        # 5️⃣ labels: ফিল্ডের লেবেল কাস্টমাইজ
        labels = {
            'title': 'Post Title',
            'content': 'Post Content',
            'is_published': 'Publish this post',
        }
        
        # 6️⃣ help_texts: ফিল্ডের হেল্প টেক্সট
        help_texts = {
            'title': 'Enter a descriptive title (max 200 characters)',
            'content': 'Write your post content here (min 20 characters)',
            'is_published': 'Check this box to publish immediately',
        }
        
        # 7️⃣ error_messages: ফিল্ডের এরর মেসেজ
        error_messages = {
            'title': {
                'required': 'Title is required.',
                'max_length': 'Title cannot exceed 200 characters.',
            },
            'content': {
                'required': 'Content is required.',
            },
        }
        
        # 8️⃣ field_classes: ফিল্ডের ক্লাস কাস্টমাইজ
        # field_classes = {
        #     'title': MyCustomCharField,
        # }
        
        # 9️⃣ localized_fields: লোকালাইজড ফিল্ড
        # localized_fields = ['created_at', 'updated_at']
```

───────────

📖 প্রতিটি Meta অপশনের বিস্তারিত ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

1️⃣ model
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: Model ক্লাস
· বর্ণনা: কোন মডেলের জন্য ফর্ম তৈরি হবে
· উদাহরণ: model = Post

2️⃣ fields
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: list বা tuple
· বর্ণনা: কোন ফিল্ডগুলো ফর্মে রাখব
· উদাহরণ: fields = ['title', 'content']
· বিশেষ: '__all__' দিয়ে সব ফিল্ড আনা যায়

3️⃣ exclude
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: list বা tuple
· বর্ণনা: কোন ফিল্ডগুলো ফর্ম থেকে বাদ দেব
· উদাহরণ: exclude = ['author', 'created_at']
· বিশেষ: fields এবং exclude একসাথে ব্যবহার করা যায় না

4️⃣ widgets
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: dict
· বর্ণনা: ফিল্ডের HTML উইজেট কাস্টমাইজ
· উদাহরণ: widgets = {'title': forms.TextInput(attrs={'class': 'form-control'})}

5️⃣ labels
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: dict
· বর্ণনা: ফিল্ডের লেবেল কাস্টমাইজ
· উদাহরণ: labels = {'title': 'Post Title'}

6️⃣ help_texts
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: dict
· বর্ণনা: ফিল্ডের হেল্প টেক্সট কাস্টমাইজ
· উদাহরণ: help_texts = {'title': 'Enter a descriptive title'}

7️⃣ error_messages
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: dict
· বর্ণনা: ফিল্ডের এরর মেসেজ কাস্টমাইজ
· উদাহরণ: error_messages = {'title': {'required': 'Title is required.'}}

8️⃣ field_classes
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: dict
· বর্ণনা: ফিল্ডের ক্লাস কাস্টমাইজ (অ্যাডভান্সড)
· উদাহরণ: field_classes = {'title': MyCustomCharField}

9️⃣ localized_fields
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

· টাইপ: list
· বর্ণনা: কোন ফিল্ডগুলো লোকালাইজড হবে
· উদাহরণ: localized_fields = ['created_at']

───────────────────────────────────────────────────────────────────────

১০৭.৪ ModelForm-এ ভ্যালিডেশন

১০৭.৪.१ ✅ ModelForm-এ clean_<field>()

```python
class PostForm(forms.ModelForm):
    """
    📝 ModelForm with custom validation.
    """
    
    class Meta:
        model = Post
        fields = ['title', 'content', 'is_published']
    
    # ✅ Field-level validation for 'title'
    def clean_title(self):
        """
        ✅ Validate that title is unique and has proper format.
        """
        title = self.cleaned_data.get('title')
        
        # 1️⃣ ট্রিম
        title = title.strip()
        
        # 2️⃣ দৈর্ঘ্য চেক
        if len(title) < 5:
            raise forms.ValidationError('Title must be at least 5 characters long.')
        
        # 3️⃣ ইউনিক চেক (বর্তমান ইনস্ট্যান্স বাদে)
        from .models import Post
        queryset = Post.objects.filter(title__iexact=title)
        if self.instance and self.instance.pk:
            queryset = queryset.exclude(pk=self.instance.pk)
        if queryset.exists():
            raise forms.ValidationError('A post with this title already exists.')
        
        return title
    
    # ✅ Field-level validation for 'content'
    def clean_content(self):
        """
        ✅ Validate that content has minimum length.
        """
        content = self.cleaned_data.get('content')
        
        if content:
            content = content.strip()
            if len(content) < 20:
                raise forms.ValidationError(
                    'Content must be at least 20 characters long.'
                )
        
        return content
```

───────────

১০৭.৪.२ 🔄 ModelForm-এ clean()

```python
class PostForm(forms.ModelForm):
    """
    📝 ModelForm with form-level validation.
    """
    
    class Meta:
        model = Post
        fields = ['title', 'content', 'is_published']
    
    # 🔄 Form-level validation
    def clean(self):
        """
        ✅ Validate that published posts have content.
        """
        cleaned_data = super().clean()
        
        title = cleaned_data.get('title')
        content = cleaned_data.get('content')
        is_published = cleaned_data.get('is_published')
        
        # 1️⃣ প্রকাশিত পোস্টে কন্টেন্ট থাকতে হবে
        if is_published and not content:
            raise forms.ValidationError({
                'content': 'Published posts must have content.'
            })
        
        # 2️⃣ title এবং content-এর সম্পর্ক চেক
        if title and content:
            # title content-এর অংশ কিনা চেক
            if title.lower() in content.lower():
                # সতর্কতা (কিন্তু এরর না)
                pass
        
        return cleaned_data
```

───────────

১০৭.৫ ModelForm-এ save() মেথড

১০৭.৫.१ 💾 save() মেথডের ব্যবহার

```python
# views.py
def create_post_view(request):
    if request.method == 'POST':
        form = PostForm(request.POST)
        if form.is_valid():
            # ✅ পদ্ধতি ১: সরাসরি সেভ
            post = form.save()  # 💾 ডেটাবেসে সেভ
            return redirect('post_detail', post_id=post.id)
    
    # অথবা
    
def create_post_view_with_author(request):
    if request.method == 'POST':
        form = PostForm(request.POST)
        if form.is_valid():
            # ✅ পদ্ধতি ২: commit=False দিয়ে পরে সেভ
            post = form.save(commit=False)  # ⏸️ এখনো সেভ করি না
            post.author = request.user  # 👤 author সেট করি
            post.save()  # 💾 ডেটাবেসে সেভ
            return redirect('post_detail', post_id=post.id)
    
    # অথবা
    
def update_post_view(request, post_id):
    post = Post.objects.get(id=post_id)
    if request.method == 'POST':
        form = PostForm(request.POST, instance=post)  # 📝 instance পাস
        if form.is_valid():
            form.save()  # 💾 আপডেট সেভ
            return redirect('post_detail', post_id=post.id)
```

───────────

📖 save() মেথডের বিস্তারিত ব্যাখ্যা:

───────────────────────────────────────────────────────────────────────

📌 save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই মেথডের উদ্দেশ্য: ফর্মের ডেটা ডেটাবেসে সংরক্ষণ করা।

⚙️ এই মেথড কী করে:

1. ফর্মের ক্লিন ডেটা নেয়
2. Model ইনস্ট্যান্স তৈরি বা আপডেট করে
3. ডেটাবেসে সেভ করে
4. সেভ করা ইনস্ট্যান্স রিটার্ন করে

⚠️ এই মেথড না থাকলে: ডেটা ম্যানুয়ালি সেভ করতে হতো।

───────────
📌 save(commit=False)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই মেথডের উদ্দেশ্য: ডেটাবেসে সেভ না করে শুধু Model ইনস্ট্যান্স তৈরি করা।

⚙️ এই মেথড কী করে:

1. ফর্মের ডেটা থেকে Model ইনস্ট্যান্স তৈরি করে
2. ডেটাবেসে সেভ করে না (শুধু মেমোরিতে থাকে)
3. ইনস্ট্যান্স রিটার্ন করে (সেভ করা হয়নি)

⚠️ এই মেথড ব্যবহার করলে: author বা অন্যান্য ফিল্ড সেট করার সুযোগ পাই।

───────────
📌 save(commit=True) (ডিফল্ট)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই মেথডের উদ্দেশ্য: ডেটাবেসে সেভ করা।

⚙️ এই মেথড কী করে:

1. ফর্মের ডেটা থেকে Model ইনস্ট্যান্স তৈরি করে
2. ডেটাবেসে সেভ করে
3. সেভ করা ইনস্ট্যান্স রিটার্ন করে

───────────

১০৭.৫.२ 💾 save() মেথড ওভাররাইড

```python
class PostForm(forms.ModelForm):
    """
    📝 ModelForm with custom save method.
    """
    
    class Meta:
        model = Post
        fields = ['title', 'content', 'is_published']
    
    def save(self, commit=True):
        """
        💾 Custom save method.
        """
        # 1️⃣ ইনস্ট্যান্স তৈরি (কমিট ছাড়া)
        instance = super().save(commit=False)
        
        # 2️⃣ অতিরিক্ত কাজ
        # slug তৈরি (যদি না থাকে)
        if not instance.slug:
            from django.utils.text import slugify
            instance.slug = slugify(instance.title)
        
        # 3️⃣ কমিট করলে সেভ
        if commit:
            instance.save()
            
            # 4️⃣ ManyToMany সেভ (যদি থাকে)
            self.save_m2m()  # 🔗 ManyToMany ফিল্ড সেভের জন্য
        
        return instance
```

───────────

১০৭.৬ ModelForm-এ সম্পর্কিত ফিল্ড

১০৭.৬.१ 🔗 ForeignKey-এর সাথে ModelForm

```python
# models.py
class Comment(models.Model):
    post = models.ForeignKey(Post, on_delete=models.CASCADE)
    author = models.ForeignKey('auth.User', on_delete=models.CASCADE)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

# forms.py
class CommentForm(forms.ModelForm):
    """
    💬 ModelForm for Comment with ForeignKey.
    """
    
    class Meta:
        model = Comment
        fields = ['content']  # post এবং author ফর্মে নেই
        widgets = {
            'content': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 3,
                'placeholder': 'Write your comment...'
            }),
        }
    
    def save(self, post, author, commit=True):
        """
        💾 Custom save with post and author.
        """
        comment = super().save(commit=False)
        comment.post = post  # 🔗 post সেট
        comment.author = author  # 👤 author সেট
        if commit:
            comment.save()
        return comment

# views.py
def add_comment_view(request, post_id):
    post = Post.objects.get(id=post_id)
    if request.method == 'POST':
        form = CommentForm(request.POST)
        if form.is_valid():
            # ✅ post এবং author পাস করে সেভ
            comment = form.save(post=post, author=request.user)
            return redirect('post_detail', post_id=post.id)
```

───────────

১০৭.৬.२ 🔗 ManyToManyField-এর সাথে ModelForm

```python
# models.py
class Post(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    tags = models.ManyToManyField('Tag', blank=True)  # 🔗 ManyToMany

class Tag(models.Model):
    name = models.CharField(max_length=50)

# forms.py
class PostForm(forms.ModelForm):
    """
    📝 ModelForm with ManyToManyField.
    """
    
    class Meta:
        model = Post
        fields = ['title', 'content', 'tags']  # ✅ tags ফিল্ড
        widgets = {
            'tags': forms.SelectMultiple(attrs={
                'class': 'form-select',
                'size': '5'
            }),
            'title': forms.TextInput(attrs={'class': 'form-control'}),
            'content': forms.Textarea(attrs={'class': 'form-control', 'rows': 5}),
        }
    
    def save(self, commit=True):
        """
        💾 Save with ManyToMany handling.
        """
        instance = super().save(commit=False)
        
        if commit:
            instance.save()
            # ✅ ManyToMany ফিল্ড সেভ
            self.save_m2m()  # 🔗 tags সেভ
        
        return instance
```

───────────

১০৭.৭ Skillion প্রজেক্টে ModelForm-এর ব্যবহারিক প্রয়োগ

Skillion একটি Learning Management System (LMS)। এখানে ModelForm-এর ব্যবহার:

```python
# courses/models.py
from django.db import models
from django.contrib.auth.models import User

class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    
    def __str__(self):
        return self.name

class Course(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True, blank=True)
    description = models.TextField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
    category = models.ForeignKey(Category, on_delete=models.SET_NULL, null=True)
    instructor = models.ForeignKey(User, on_delete=models.CASCADE)
    thumbnail = models.ImageField(upload_to='courses/', blank=True)
    is_published = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return self.title

class Lesson(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='lessons')
    title = models.CharField(max_length=200)
    content = models.TextField()
    order = models.IntegerField(default=0)
    video_url = models.URLField(blank=True)
    
    class Meta:
        ordering = ['order']
    
    def __str__(self):
        return f"{self.course.title} - {self.title}"

# courses/forms.py
from django import forms
from django.utils.text import slugify
from .models import Course, Lesson, Category

class CourseForm(forms.ModelForm):
    """
    📚 ModelForm for creating/updating courses.
    """
    
    class Meta:
        model = Course
        fields = ['title', 'description', 'price', 'category', 'thumbnail', 'is_published']
        widgets = {
            'title': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Enter course title'
            }),
            'description': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 5,
                'placeholder': 'Describe your course...'
            }),
            'price': forms.NumberInput(attrs={
                'class': 'form-control',
                'step': '0.01',
                'placeholder': '0.00'
            }),
            'category': forms.Select(attrs={
                'class': 'form-select'
            }),
            'thumbnail': forms.ClearableFileInput(attrs={
                'class': 'form-control',
                'accept': 'image/*'
            }),
            'is_published': forms.CheckboxInput(attrs={
                'class': 'form-check-input'
            }),
        }
        labels = {
            'title': 'Course Title',
            'description': 'Course Description',
            'price': 'Price ($)',
            'category': 'Category',
            'thumbnail': 'Course Thumbnail',
            'is_published': 'Publish Course',
        }
        help_texts = {
            'title': 'Enter a descriptive title (max 200 characters)',
            'description': 'Provide a detailed description (min 20 characters)',
            'price': 'Set the course price (0 for free)',
            'category': 'Select the appropriate category',
            'thumbnail': 'Upload a thumbnail image (JPG, PNG, max 2MB)',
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
    
    def __init__(self, *args, **kwargs):
        """
        📌 Initialize form with dynamic category choices.
        """
        super().__init__(*args, **kwargs)
        # ক্যাটাগরি চয়েস ডায়নামিক
        self.fields['category'].choices = [
            ('', 'Select Category')
        ] + [(cat.id, cat.name) for cat in Category.objects.all()]
    
    def clean_title(self):
        """
        ✅ Validate that title is unique.
        """
        title = self.cleaned_data.get('title')
        title = title.strip()
        
        if len(title) < 5:
            raise forms.ValidationError('Title must be at least 5 characters long.')
        
        # ইউনিক চেক
        queryset = Course.objects.filter(title__iexact=title)
        if self.instance and self.instance.pk:
            queryset = queryset.exclude(pk=self.instance.pk)
        if queryset.exists():
            raise forms.ValidationError('A course with this title already exists.')
        
        return title
    
    def clean_description(self):
        """
        ✅ Validate description length.
        """
        description = self.cleaned_data.get('description')
        description = description.strip()
        
        if len(description) < 20:
            raise forms.ValidationError('Description must be at least 20 characters long.')
        
        return description
    
    def clean_price(self):
        """
        ✅ Validate price.
        """
        price = self.cleaned_data.get('price')
        
        if price is not None and price < 0:
            raise forms.ValidationError('Price cannot be negative.')
        
        return price
    
    def clean_thumbnail(self):
        """
        ✅ Validate thumbnail image.
        """
        thumbnail = self.cleaned_data.get('thumbnail')
        
        if thumbnail:
            # ফাইল সাইজ চেক (max 2MB)
            if thumbnail.size > 2 * 1024 * 1024:
                raise forms.ValidationError('Image size cannot exceed 2MB.')
            
            # ফাইল টাইপ চেক
            import os
            ext = os.path.splitext(thumbnail.name)[1].lower()
            if ext not in ['.jpg', '.jpeg', '.png', '.gif']:
                raise forms.ValidationError('Only JPG, PNG, and GIF images are allowed.')
        
        return thumbnail
    
    def save(self, instructor, commit=True):
        """
        💾 Save course with instructor and auto-generate slug.
        """
        course = super().save(commit=False)
        
        # 1️⃣ instructor সেট
        course.instructor = instructor
        
        # 2️⃣ slug তৈরি (যদি না থাকে)
        if not course.slug:
            course.slug = slugify(course.title)
            
            # ইউনিক slug তৈরি
            import random
            import string
            while Course.objects.filter(slug=course.slug).exists():
                random_suffix = ''.join(random.choices(string.digits, k=4))
                course.slug = f"{slugify(course.title)}-{random_suffix}"
        
        # 3️⃣ কমিট করলে সেভ
        if commit:
            course.save()
        
        return course

class LessonForm(forms.ModelForm):
    """
    📖 ModelForm for creating/updating lessons.
    """
    
    class Meta:
        model = Lesson
        fields = ['title', 'content', 'order', 'video_url']
        widgets = {
            'title': forms.TextInput(attrs={
                'class': 'form-control',
                'placeholder': 'Enter lesson title'
            }),
            'content': forms.Textarea(attrs={
                'class': 'form-control',
                'rows': 5,
                'placeholder': 'Write lesson content...'
            }),
            'order': forms.NumberInput(attrs={
                'class': 'form-control',
                'placeholder': '0'
            }),
            'video_url': forms.URLInput(attrs={
                'class': 'form-control',
                'placeholder': 'https://www.youtube.com/watch?v=...'
            }),
        }
        labels = {
            'title': 'Lesson Title',
            'content': 'Lesson Content',
            'order': 'Order',
            'video_url': 'Video URL',
        }
        help_texts = {
            'title': 'Enter a descriptive title',
            'content': 'Write the lesson content',
            'order': 'Order of the lesson in the course',
            'video_url': 'YouTube or Vimeo video URL (optional)',
        }
    
    def clean_order(self):
        """
        ✅ Validate order is non-negative.
        """
        order = self.cleaned_data.get('order')
        
        if order is not None and order < 0:
            raise forms.ValidationError('Order cannot be negative.')
        
        return order

# views.py
from django.shortcuts import render, redirect, get_object_or_404
from django.contrib.auth.decorators import login_required
from .forms import CourseForm, LessonForm
from .models import Course, Lesson

@login_required
def create_course_view(request):
    """
    📚 Create a new course.
    """
    if request.method == 'POST':
        form = CourseForm(request.POST, request.FILES)
        if form.is_valid():
            # ✅ instructor পাস করে সেভ
            course = form.save(instructor=request.user)
            return redirect('course_detail', course_id=course.id)
    else:
        form = CourseForm()
    
    return render(request, 'courses/create.html', {'form': form})

@login_required
def update_course_view(request, course_id):
    """
    📚 Update an existing course.
    """
    course = get_object_or_404(Course, id=course_id, instructor=request.user)
    
    if request.method == 'POST':
        form = CourseForm(request.POST, request.FILES, instance=course)
        if form.is_valid():
            # ✅ instructor পাস করে সেভ
            form.save(instructor=request.user)
            return redirect('course_detail', course_id=course.id)
    else:
        form = CourseForm(instance=course)
    
    return render(request, 'courses/update.html', {'form': form, 'course': course})

@login_required
def create_lesson_view(request, course_id):
    """
    📖 Create a new lesson for a course.
    """
    course = get_object_or_404(Course, id=course_id, instructor=request.user)
    
    if request.method == 'POST':
        form = LessonForm(request.POST)
        if form.is_valid():
            # ✅ lesson তৈরি
            lesson = form.save(commit=False)
            lesson.course = course  # 🔗 course সেট
            lesson.save()
            return redirect('course_detail', course_id=course.id)
    else:
        form = LessonForm()
    
    return render(request, 'courses/lesson_create.html', {'form': form, 'course': course})
```

───────────

📝 সারাংশ (Summary)

• 🎯 ModelForm হলো Model-এর সাথে সংযুক্ত ফর্ম, যা স্বয়ংক্রিয়ভাবে ফিল্ড তৈরি করে
• 🏗️ Meta Class দিয়ে model, fields, widgets, labels, help_texts কনফিগার করা যায়
• 📋 fields দিয়ে কোন ফিল্ড রাখব, exclude দিয়ে কোন ফিল্ড বাদ দেব
• 💾 save() দিয়ে ডেটাবেসে সেভ করা যায়
• 🔄 commit=False দিয়ে সেভ না করে ইনস্ট্যান্স তৈরি করা যায়
• ✅ clean_<field>() এবং clean() দিয়ে ভ্যালিডেশন ও ক্লিনিং করা যায়
• 🔗 ForeignKey ও ManyToManyField-এর সাথে ModelForm কাজ করে
• 💼 Skillion-এ ModelForm ব্যবহার: CourseForm, LessonForm

───────────

⚠️ সাধারণ ভুল (Common Mistakes)

১. ❌ fields বা exclude না দেওয়া – সব ফিল্ড ফর্মে আসে (অনিরাপদ)। ✅ সমাধান: fields বা exclude ব্যবহার করুন।

২. ❌ commit=False ব্যবহার করে save_m2m() না করা – ManyToMany সেভ হয় না। ✅ সমাধান: self.save_m2m() কল করুন।

৩. ❌ instance পাস না করা – আপডেটের সময় নতুন অবজেক্ট তৈরি হয়। ✅ সমাধান: instance=post পাস করুন।

৪. ❌ author বা instructor সেট না করা – NOT NULL constraint ভায়োলেট হয়। ✅ সমাধান: commit=False দিয়ে সেট করুন।

───────────

💡 পেশাদার টিপস (Professional Tips)

১. 📋 সব সময় fields ব্যবহার করুন – নিরাপত্তার জন্য।

```python
fields = ['title', 'content']
```

২. 💾 commit=False ব্যবহার করুন – অতিরিক্ত ফিল্ড সেট করতে।

```python
post = form.save(commit=False)
post.author = request.user
post.save()
```

৩. 🔗 ManyToMany-এর জন্য save_m2m() কল করুন – commit=False ব্যবহার করলে।

```python
form.save_m2m()
```

৪. ✅ clean() মেথডে super() কল করুন – প্যারেন্টের clean() কাজ করে।

```python
cleaned_data = super().clean()
```

───────────

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: 🎯 ModelForm এবং সাধারণ Form-এর মধ্যে পার্থক্য কী?

উত্তর: ModelForm Model-এর সাথে সংযুক্ত, ফিল্ড অটো-জেনারেট হয়, এবং save() মেথড থাকে। সাধারণ Form-এ সব ম্যানুয়ালি করতে হয়।

---

প্রশ্ন ২: 💾 save(commit=False) কেন ব্যবহার করবেন?

উত্তর: ডেটাবেসে সেভ না করে শুধু ইনস্ট্যান্স তৈরি করতে, যাতে অতিরিক্ত ফিল্ড (যেমন author) সেট করা যায়।

---

প্রশ্ন ৩: 📋 fields এবং exclude-এর মধ্যে পার্থক্য কী?

উত্তর: fields দিয়ে কোন ফিল্ড রাখব, exclude দিয়ে কোন ফিল্ড বাদ দেব। একসাথে ব্যবহার করা যায় না।

---

প্রশ্ন ৪: 🔗 ManyToManyField-এর সাথে ModelForm কীভাবে কাজ করে?

উত্তর: ModelForm ManyToManyField স্বয়ংক্রিয়ভাবে হ্যান্ডেল করে। save(commit=False) ব্যবহার করলে save_m2m() কল করতে হয়।

---

প্রশ্ন ৫: ✅ ModelForm-এ clean() মেথড কী করে?

উত্তর: clean() ফর্ম-লেভেল ভ্যালিডেশন করে, যা একাধিক ফিল্ডের মধ্যে সম্পর্ক চেক করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📘 অধ্যায় ১০৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আপনি কি অধ্যায় ১০৮-এ যেতে চান?

শুধু উত্তর দিন:
✅ Continue
অথবা
🔄 পরিবর্তন চাই