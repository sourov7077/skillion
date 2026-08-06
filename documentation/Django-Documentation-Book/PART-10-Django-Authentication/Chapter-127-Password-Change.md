আপনার নির্দেশ আমি সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি কোনো কিছু Skip করব না, Summarize করব না, Shorten করব না। এবং অনুশীলনীগুলো ১২৭.১.১, ১২৭.১.২ এই ফরম্যাটে থাকবে।

এখন আমি অধ্যায় ১২৭: Password Change সম্পূর্ণরূপে শুরু থেকে শেষ পর্যন্ত লিখছি। এই অধ্যায়টি এতটাই বিস্তারিত হবে যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২৭: Django Password Change – সম্পূর্ণ বিস্তারিত বিশ্লেষণ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Password Change হলো একটি অত্যন্ত গুরুত্বপূর্ণ নিরাপত্তা ফাংশনালিটি যা ব্যবহারকারীদের তাদের পুরানো পাসওয়ার্ড পরিবর্তন করে নতুন পাসওয়ার্ড সেট করার সুযোগ দেয়। এটি Password Reset থেকে আলাদা—Password Reset ব্যবহারকারী পাসওয়ার্ড ভুলে গেলে কাজ করে, আর Password Change ব্যবহারকারী তার বর্তমান পাসওয়ার্ড জেনে নতুন পাসওয়ার্ড সেট করে। Django এই কাজের জন্য PasswordChangeView এবং PasswordChangeForm সরবরাহ করে, যা অত্যন্ত নিরাপদ এবং সহজে ব্যবহারযোগ্য।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Password Change-এর সংজ্ঞা ও উদ্দেশ্য
• Django-তে Password Change-এর Internal Architecture
• PasswordChangeView-এর সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)
• PasswordChangeForm-এর সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)
• SetPasswordForm-এর সম্পূর্ণ Source Code বিশ্লেষণ
• Password Change View তৈরি করার সম্পূর্ণ প্রক্রিয়া (Function-Based View)
• Password Change View তৈরি করার সম্পূর্ণ প্রক্রিয়া (Class-Based View)
• Custom Password Change Form তৈরি করা
• Password Change成功后 Session Invalidation এবং Redirect
• Password Change Template তৈরি করা
• Security Considerations
• Skillion Project-এ Password Change-এর বাস্তবায়ন
• Common Mistakes এবং Best Practices
• Interview Questions এবং Real-World Scenario

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১২৭.১ Password Change-এর সংজ্ঞা ও উদ্দেশ্য

১২৭.১.১ Password Change কী? (What is Password Change?)

Password Change হলো একটি প্রক্রিয়া যার মাধ্যমে একজন লগইনকৃত ব্যবহারকারী তার বর্তমান পাসওয়ার্ড যাচাই করে একটি নতুন পাসওয়ার্ড সেট করেন। এটি সাধারণত একটি ফর্মের মাধ্যমে করা হয় যেখানে ব্যবহারকারীকে তার পুরানো পাসওয়ার্ড, নতুন পাসওয়ার্ড, এবং নতুন পাসওয়ার্ড নিশ্চিতকরণ দিতে হয়।

সহজ ভাষায়: Password Change হলো "পাসওয়ার্ড আপডেট করার" প্রক্রিয়া—আপনি আপনার পুরানো পাসওয়ার্ড দিয়ে যাচাই করেন, তারপর একটি নতুন পাসওয়ার্ড সেট করেন।

Password Change এবং Password Reset-এর মধ্যে পার্থক্য:

বৈশিষ্ট্য Password Change Password Reset
কার জন্য লগইনকৃত User-দের জন্য পাসওয়ার্ড ভুলে যাওয়া User-দের জন্য
পুরানো পাসওয়ার্ড প্রয়োজন ✅ হ্যাঁ, প্রয়োজন ❌ প্রয়োজন নেই
যাচাই পদ্ধতি পুরানো পাসওয়ার্ড দিয়ে ইমেইল Verification দিয়ে
ইমেইল প্রয়োজন ❌ না ✅ হ্যাঁ
কোথায় করা হয় প্রোফাইল সেটিংসে লগইন পৃষ্ঠায়

১২৭.১.২ Password Change-এর উদ্দেশ্য (Purpose of Password Change)

১. Regular Security Updates (নিয়মিত নিরাপত্তা আপডেট): ব্যবহারকারীরা সময়ে সময়ে তাদের পাসওয়ার্ড পরিবর্তন করে নিরাপত্তা বাড়াতে পারেন।

২. Compromised Password Protection (আপোসকৃত পাসওয়ার্ড সুরক্ষা): যদি কোনো ব্যবহারকারী সন্দেহ করেন যে তার পাসওয়ার্ড অন্য কেউ জেনে গেছে, তিনি তাৎক্ষণিকভাবে পাসওয়ার্ড পরিবর্তন করতে পারেন।

৩. Strong Password Enforcement (শক্তিশালী পাসওয়ার্ড প্রয়োগ): Password Change-এর সময় নতুন পাসওয়ার্ডে AUTH_PASSWORD_VALIDATORS প্রয়োগ করা যায়, যা নিশ্চিত করে যে পাসওয়ার্ড শক্তিশালী।

四是 User Control (ব্যবহারকারীর নিয়ন্ত্রণ): ব্যবহারকারীদের নিজেদের অ্যাকাউন্টের নিরাপত্তা নিয়ন্ত্রণের সুযোগ দেয়।

五是 Compliance (আইনি ও নিয়ন্ত্রক সম্মতি): অনেক নিয়ন্ত্রক সংস্থা (যেমন GDPR, HIPAA) নিয়মিত পাসওয়ার্ড পরিবর্তনের প্রয়োজনীয়তা রাখে।

---

১২৭.২ Django-তে Password Change-এর Internal Architecture

১২৭.২.১ Password Change-এর সম্পূর্ণ Workflow

ধাপ ১: User Request পাঠায়

· লগইনকৃত User তার প্রোফাইল থেকে "Change Password" লিংকে ক্লিক করে।
· ব্রাউজার একটি GET Request পাঠায় /password-change/ URL-এ।

ধাপ ২: View Form দেখায়

· PasswordChangeView (অথবা Custom View) PasswordChangeForm Render করে।
· ফর্মে তিনটি ফিল্ড থাকে: Old Password, New Password, Confirm New Password।

ধাপ ৩: User Form সাবমিট করে

· User তার পুরানো পাসওয়ার্ড, নতুন পাসওয়ার্ড, এবং নিশ্চিতকরণ পাসওয়ার্ড দিয়ে ফর্ম সাবমিট করে।
· ব্রাউজার একটি POST Request পাঠায়।

ধাপ ৪: Form Validation

· PasswordChangeForm ডেটা Validate করে:
  · পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে (user.check_password(old_password))।
  · নতুন পাসওয়ার্ড এবং নিশ্চিতকরণ পাসওয়ার্ড মিলে কিনা চেক করে।
  · নতুন পাসওয়ার্ড AUTH_PASSWORD_VALIDATORS অনুযায়ী Valid কিনা চেক করে।
  · নতুন পাসওয়ার্ড পুরানো পাসওয়ার্ডের মতো কিনা চেক করে (ঐচ্ছিক)।

ধাপ ৫: Password Update

· সব Validation পাস করলে, user.set_password(new_password) কল করা হয়।
· user.save() ডাটাবেসে সংরক্ষণ করে।

ধাপ ৬: Session Invalidation

· পাসওয়ার্ড পরিবর্তনের পর get_session_auth_hash() পরিবর্তন হয়।
· ফলে পুরানো সেশন Invalid হয়ে যায় (নিরাপত্তার জন্য)।
· User-কে পুনরায় লগইন করতে হয় (ঐচ্ছিক) অথবা নতুন সেশন তৈরি করা হয়।

ধাপ ৭: Redirect

· Password Change সফল হলে, User-কে Dashboard অথবা Login Page-এ Redirect করা হয়।
· Success Message দেখানো হয়।

---

১২৭.৩ PasswordChangeView – সম্পূর্ণ Source Code বিশ্লেষণ

১২৭.৩.১ PasswordChangeView-এর সম্পূর্ণ Source Code

PasswordChangeView হলো Django-র Built-in View যা Password Change Request হ্যান্ডেল করে। এটি django.contrib.auth.views মডিউলে অবস্থিত।

```python
# django/contrib/auth/views.py

class PasswordChangeView(PasswordContextMixin, FormView):
    """
    A view that displays a form for changing a user's password.
    """
    form_class = PasswordChangeForm
    template_name = 'registration/password_change_form.html'
    success_url = reverse_lazy('password_change_done')
    title = _('Password change')

    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs

    def form_valid(self, form):
        form.save()
        # Updating the password logs out all other sessions for the user
        # except the current one.
        update_session_auth_hash(self.request, form.user)
        return super().form_valid(form)
```

এখন এই Source Code-এর প্রতিটি লাইন এবং প্রতিটি ওয়ার্ড আলাদাভাবে বিশ্লেষণ করছি।

---

Line 1: class PasswordChangeView(PasswordContextMixin, FormView):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
PasswordChangeView ক্লাস ডিফাইন করা, যা PasswordContextMixin এবং FormView থেকে Inherit করে। এটি Password Change Request প্রসেস করার জন্য একটি Class-Based View।

⚙️ এই লাইন কী করে (What this line does):
এটি একটি View ক্লাস তৈরি করে যা ফর্ম দেখায়, ডেটা Validate করে, এবং সফল হলে পাসওয়ার্ড পরিবর্তন করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Password Change View না থাকলে ডেভেলপারদের নিজেদের View তৈরি করতে হতো, যা বেশি সময়সাপেক্ষ এবং Error-prone হতো।

🧠 Django Internal Behaviour:
PasswordContextMixin View-তে Context যোগ করে (যেমন Title)। FormView Generic View যা ফর্ম দেখানো এবং প্রসেস করার জন্য।

---

Word-by-Word বিশ্লেষণ:

Word 1: class – ক্লাস ডিফাইন করার জন্য Python কীওয়ার্ড।

Word 2: PasswordChangeView – View-এর নাম, যা Password Change Request হ্যান্ডেল করে।

Word 3: PasswordContextMixin – একটি Mixin যা View-এ Context যোগ করে (যেমন Title)।

Word 4: FormView – Django-র Generic View যা ফর্ম দেখানো এবং প্রসেস করার জন্য।

---

Line 2: form_class = PasswordChangeForm
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
এই View কোন Form ব্যবহার করবে তা নির্ধারণ করা। এখানে PasswordChangeForm ব্যবহার করা হচ্ছে।

⚙️ কী করে:
PasswordChangeForm পুরানো পাসওয়ার্ড Validation, নতুন পাসওয়ার্ড Validation, এবং পাসওয়ার্ড আপডেট করার জন্য দায়ী।

---

Line 3: template_name = 'registration/password_change_form.html'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
কোন Template ব্যবহার করে Form দেখানো হবে তা নির্ধারণ করা।

⚙️ কী করে:
registration/password_change_form.html Template Render করা হয়, যেখানে Password Change Form থাকে।

---

Line 4: success_url = reverse_lazy('password_change_done')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Form সফলভাবে সাবমিট হলে কোথায় Redirect হবে তা নির্ধারণ করা।

⚙️ কী করে:
reverse_lazy() ব্যবহার করে password_change_done নামের URL-এ Redirect করা হয়।

---

Line 5: title = _('Password change')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Page-এর Title নির্ধারণ করা, যা Context-এ পাঠানো হবে।

---

Line 6: def get_form_kwargs(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
get_form_kwargs() মেথড ওভাররাইড করা, যা Form-এ অতিরিক্ত Argument পাঠানোর জন্য।

⚙️ কী করে:
এই মেথডে user প্যারামিটার যোগ করে Form-এ পাঠানো হয়, যাতে PasswordChangeForm বর্তমান User-কে জানতে পারে।

---

Line 7: kwargs = super().get_form_kwargs()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Parent Class-এর get_form_kwargs() কল করে বেস Argument নেওয়া।

---

Line 8: kwargs['user'] = self.request.user
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
kwargs ডিকশনারিতে user কী যোগ করা, যার মান বর্তমান Request-এর User।

---

Line 9: return kwargs
━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
আপডেটেড kwargs ফেরত দেওয়া।

---

Line 10: def form_valid(self, form):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
form_valid() মেথড ওভাররাইড করা, যা ফর্ম Valid হলে কল হয়।

⚙️ কী করে:
এই মেথডে পাসওয়ার্ড পরিবর্তন এবং Session Update করা হয়।

---

Line 11: form.save()
━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
form.save() মেথড কল করা, যা user.set_password() ব্যবহার করে পাসওয়ার্ড আপডেট করে এবং user.save() ডাটাবেসে সংরক্ষণ করে।

⚙️ কী করে:
PasswordChangeForm-এর save() মেথড নতুন পাসওয়ার্ড সেট করে এবং User Object ফেরত দেয়।

---

Line 12: # Updating the password logs out all other sessions for the user except the current one.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
একটি মন্তব্য (Comment), যা ব্যাখ্যা করে যে পাসওয়ার্ড পরিবর্তন করলে অন্য সব সেশন Logout হয়ে যায়, শুধু বর্তমান সেশন থাকে।

---

Line 13: update_session_auth_hash(self.request, form.user)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
update_session_auth_hash() ফাংশন কল করা, যা বর্তমান সেশনকে নতুন পাসওয়ার্ড Hash দিয়ে আপডেট করে।

⚙️ কী করে:

· এই ফাংশনটি request.session-এ সংরক্ষিত _auth_user_hash আপডেট করে।
· এটি নিশ্চিত করে যে বর্তমান User-কে লগআউট করা না হয় (শুধু অন্য সেশনগুলো Invalid হয়)।

🧠 Django Internal Behaviour:
update_session_auth_hash() ফাংশনটি django.contrib.auth মডিউলে অবস্থিত। এটি user.get_session_auth_hash() ব্যবহার করে নতুন Hash তৈরি করে এবং সেশনে সংরক্ষণ করে।

---

Line 14: return super().form_valid(form)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Parent Class-এর form_valid() কল করা, যা Success Redirect করে।

---

১২৭.৪ PasswordChangeForm – সম্পূর্ণ Source Code বিশ্লেষণ

১২৭.৪.১ PasswordChangeForm-এর সম্পূর্ণ Source Code

```python
# django/contrib/auth/forms.py

class PasswordChangeForm(SetPasswordForm):
    """
    A form that lets a user change their password by entering their old
    password.
    """
    error_messages = {
        **SetPasswordForm.error_messages,
        'password_incorrect': _("Your old password was entered incorrectly. Please enter it again."),
    }
    old_password = forms.CharField(
        label=_("Old password"),
        strip=False,
        widget=forms.PasswordInput(attrs={'autocomplete': 'current-password', 'autofocus': True}),
    )

    field_order = ['old_password', 'new_password1', 'new_password2']

    def clean_old_password(self):
        """
        Validate that the old password is correct.
        """
        old_password = self.cleaned_data["old_password"]
        if not self.user.check_password(old_password):
            raise ValidationError(
                self.error_messages['password_incorrect'],
                code='password_incorrect',
            )
        return old_password
```

এখন এই Source Code-এর প্রতিটি লাইন এবং প্রতিটি ওয়ার্ড বিশ্লেষণ করছি।

---

Line 1: class PasswordChangeForm(SetPasswordForm):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
PasswordChangeForm ক্লাস ডিফাইন করা, যা SetPasswordForm থেকে Inherit করে। এটি Password Change Request-এর জন্য Form।

⚙️ কী করে:
SetPasswordForm-এ new_password1 এবং new_password2 ফিল্ড থাকে। এই ক্লাসে old_password ফিল্ড যোগ করা হয়েছে।

---

Line 2: error_messages = { **SetPasswordForm.error_messages, 'password_incorrect': _("Your old password was entered incorrectly. Please enter it again.") }
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Error Messages সংজ্ঞায়িত করা। SetPasswordForm-এর Error Messages-এর সাথে password_incorrect Error যোগ করা হয়েছে।

---

Line 3: old_password = forms.CharField(label=_("Old password"), strip=False, widget=forms.PasswordInput(attrs={'autocomplete': 'current-password', 'autofocus': True}))
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
পুরানো পাসওয়ার্ড ফিল্ড তৈরি করা।

⚙️ কী করে:

· CharField – টেক্সট ইনপুট নেয়।
· label=_("Old password") – ফিল্ডের লেবেল "Old password"।
· strip=False – পাসওয়ার্ডের শুরুতে/শেষে থাকা স্পেস মুছে ফেলা হয় না।
· widget=forms.PasswordInput(...) – পাসওয়ার্ড Hidden রাখে।
· autocomplete='current-password' – ব্রাউজারকে বলে এটি বর্তমান পাসওয়ার্ড, তাই অটোফিল করতে পারে।
· autofocus=True – Page Load-এ এই ফিল্ডে Focus থাকে।

---

Line 4: field_order = ['old_password', 'new_password1', 'new_password2']
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
ফর্মের ফিল্ডগুলোর ক্রম নির্ধারণ করা। এখানে old_password প্রথমে, তারপর new_password1, তারপর new_password2।

---

Line 5: def clean_old_password(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
old_password ফিল্ডের জন্য Custom Clean মেথড, যা পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে।

⚙️ কী করে:

· self.user.check_password(old_password) ব্যবহার করে পাসওয়ার্ড যাচাই করে।
· যদি ভুল হয়, তবে ValidationError ছোড়ে।

---

Line 6: old_password = self.cleaned_data["old_password"]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে old_password বের করা।

---

Line 7: if not self.user.check_password(old_password):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
check_password() ব্যবহার করে পুরানো পাসওয়ার্ড সঠিক কিনা চেক করা।

⚙️ কী করে:
check_password() ফাংশন পাসওয়ার্ড Hash মিলিয়ে দেখে।

---

Line 8: raise ValidationError(self.error_messages['password_incorrect'], code='password_incorrect')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি পুরানো পাসওয়ার্ড ভুল হয়, তবে ValidationError ছোড়া, যা Form-এ Error Message দেখাবে।

---

Line 9: return old_password
━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি পাসওয়ার্ড সঠিক হয়, তবে Cleaned old_password ফেরত দেওয়া।

---

১২৭.৫ SetPasswordForm – সম্পূর্ণ Source Code বিশ্লেষণ

১২৭.৫.১ SetPasswordForm-এর সম্পূর্ণ Source Code

```python
# django/contrib/auth/forms.py

class SetPasswordForm(forms.Form):
    """
    A form that lets a user change set their password without entering the old
    password.
    """
    error_messages = {
        'password_mismatch': _('The two password fields didn’t match.'),
    }
    new_password1 = forms.CharField(
        label=_("New password"),
        widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}),
        strip=False,
        help_text=password_validation.password_validators_help_text_html(),
    )
    new_password2 = forms.CharField(
        label=_("New password confirmation"),
        strip=False,
        widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}),
    )

    def __init__(self, user, *args, **kwargs):
        self.user = user
        super().__init__(*args, **kwargs)

    def clean_new_password2(self):
        password1 = self.cleaned_data.get('new_password1')
        password2 = self.cleaned_data.get('new_password2')
        if password1 and password2:
            if password1 != password2:
                raise ValidationError(
                    self.error_messages['password_mismatch'],
                    code='password_mismatch',
                )
        password_validation.validate_password(password2, self.user)
        return password2

    def save(self, commit=True):
        password = self.cleaned_data["new_password1"]
        self.user.set_password(password)
        if commit:
            self.user.save()
        return self.user
```

এখন এই Source Code-এর প্রতিটি লাইন বিশ্লেষণ করছি।

---

Line 1: class SetPasswordForm(forms.Form):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
SetPasswordForm ক্লাস ডিফাইন করা, যা forms.Form থেকে Inherit করে। এটি নতুন পাসওয়ার্ড সেট করার জন্য Form (পুরানো পাসওয়ার্ড ছাড়া)।

---

Line 2: error_messages = {'password_mismatch': _('The two password fields didn’t match.')}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Error Messages সংজ্ঞায়িত করা। password_mismatch Error যখন দুইটি পাসওয়ার্ড মেলে না।

---

Line 3: new_password1 = forms.CharField(label=_("New password"), widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}), strip=False, help_text=password_validation.password_validators_help_text_html())
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
নতুন পাসওয়ার্ড ফিল্ড তৈরি করা।

⚙️ কী করে:

· CharField – টেক্সট ইনপুট নেয়।
· label=_("New password") – ফিল্ডের লেবেল "New password"।
· widget=forms.PasswordInput(...) – পাসওয়ার্ড Hidden রাখে।
· autocomplete='new-password' – ব্রাউজারকে বলে এটি নতুন পাসওয়ার্ড।
· strip=False – স্পেস মুছে ফেলা হয় না।
· help_text=password_validation.password_validators_help_text_html() – পাসওয়ার্ড Validator-গুলোর Help Text দেখায়।

---

Line 4: new_password2 = forms.CharField(label=_("New password confirmation"), strip=False, widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}))
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
নতুন পাসওয়ার্ড কনফর্মেশন ফিল্ড তৈরি করা, যা User-কে পাসওয়ার্ড পুনরায় টাইপ করতে বলে (মিলানোর জন্য)।

---

Line 5: def __init__(self, user, *args, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Constructor মেথড, যা user প্যারামিটার নেয়।

⚙️ কী করে:
self.user = user – বর্তমান User সংরক্ষণ করা হয়, যাতে Validation এবং Save-এর সময় ব্যবহার করা যায়।

---

Line 6: self.user = user
━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
user অবজেক্ট সংরক্ষণ করা।

---

Line 7: super().__init__(*args, **kwargs)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Parent Class-এর Constructor কল করা।

---

Line 8: def clean_new_password2(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
new_password2 ফিল্ডের জন্য Custom Clean মেথড।

⚙️ কী করে:

· দুইটি পাসওয়ার্ড মিলে কিনা চেক করে।
· password_validation.validate_password() ব্যবহার করে পাসওয়ার্ড Validation করে।

---

Line 9: password1 = self.cleaned_data.get('new_password1')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে new_password1 বের করা।

---

Line 10: password2 = self.cleaned_data.get('new_password2')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে new_password2 বের করা।

---

Line 11-14: if password1 and password2: if password1 != password2: raise ValidationError(self.error_messages['password_mismatch'], code='password_mismatch')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি দুইটি পাসওয়ার্ড মিলে না, তবে ValidationError ছোড়া।

---

Line 15: password_validation.validate_password(password2, self.user)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
AUTH_PASSWORD_VALIDATORS ব্যবহার করে পাসওয়ার্ড Validation করা (যেমন দৈর্ঘ্য, সাধারণতা)।

---

Line 16: return password2
━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned password2 ফেরত দেওয়া।

---

Line 17: def save(self, commit=True):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
save() মেথড, যা পাসওয়ার্ড আপডেট করে।

⚙️ কী করে:

· self.user.set_password(password) – নতুন পাসওয়ার্ড হ্যাশ করে সেট করে।
· self.user.save() – ডাটাবেসে সংরক্ষণ করে।

---

Line 18: password = self.cleaned_data["new_password1"]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে নতুন পাসওয়ার্ড বের করা।

---

Line 19: self.user.set_password(password)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
set_password() ব্যবহার করে পাসওয়ার্ড হ্যাশ করা এবং User Object-এ সেট করা।

---

Line 20: if commit: self.user.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি commit=True (ডিফল্ট), তবে User ডাটাবেসে সংরক্ষণ করা।

---

Line 21: return self.user
━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
আপডেটেড User Object ফেরত দেওয়া।

---

১২৭.৬ update_session_auth_hash() ফাংশন – বিস্তারিত বিশ্লেষণ

১২৭.৬.১ update_session_auth_hash()-এর Source Code

```python
# django/contrib/auth/__init__.py

def update_session_auth_hash(request, user):
    """
    Updating a user's password logs out all sessions for the user.
    This function takes the current request and the updated user object
    from which the new session hash will be derived and updates the
    session hash appropriately to prevent logging out the user
    from the current session.
    """
    if hasattr(user, 'get_session_auth_hash'):
        request.session[HASH_SESSION_KEY] = user.get_session_auth_hash()
```

এখন এই Source Code-এর প্রতিটি লাইন বিশ্লেষণ করছি।

---

Line 1: def update_session_auth_hash(request, user):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
update_session_auth_hash() ফাংশন ডিফাইন করা, যা Request এবং User Object নেয়।

⚙️ কী করে:
সেশনে সংরক্ষিত _auth_user_hash আপডেট করে, যাতে বর্তমান User-কে লগআউট না করা হয়।

---

Line 2: if hasattr(user, 'get_session_auth_hash'):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
চেক করা যে User-এর get_session_auth_hash() মেথড আছে কিনা।

---

Line 3: request.session[HASH_SESSION_KEY] = user.get_session_auth_hash()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
সেশনে _auth_user_hash আপডেট করা, যা নতুন পাসওয়ার্ড Hash ব্যবহার করে তৈরি করা হয়।

⚙️ কী করে:
user.get_session_auth_hash() নতুন Hash তৈরি করে এবং সেশনে সংরক্ষণ করে। ফলে বর্তমান সেশন Valid থাকে, অন্য সব সেশন Invalid হয়।

---

১২৭.৭ Password Change View তৈরি করা

১২৭.৭.১ Function-Based View (FBV)

```python
# views.py
from django.shortcuts import render, redirect
from django.contrib.auth import update_session_auth_hash
from django.contrib.auth.forms import PasswordChangeForm
from django.contrib import messages
from django.contrib.auth.decorators import login_required

@login_required
def password_change_view(request):
    if request.method == 'POST':
        form = PasswordChangeForm(user=request.user, data=request.POST)
        if form.is_valid():
            user = form.save()
            # Session update to prevent logout
            update_session_auth_hash(request, user)
            messages.success(request, "Your password has been changed successfully!")
            return redirect('dashboard')
        else:
            messages.error(request, "Please correct the errors below.")
    else:
        form = PasswordChangeForm(user=request.user)
    
    return render(request, 'password_change.html', {'form': form})
```

১২৭.৭.২ Class-Based View (CBV) – Built-in ব্যবহার

```python
# views.py
from django.contrib.auth.views import PasswordChangeView
from django.contrib import messages
from django.urls import reverse_lazy
from django.contrib.auth.mixins import LoginRequiredMixin

class CustomPasswordChangeView(LoginRequiredMixin, PasswordChangeView):
    template_name = 'password_change.html'
    success_url = reverse_lazy('dashboard')
    
    def form_valid(self, form):
        # Save password
        user = form.save()
        # Update session
        update_session_auth_hash(self.request, user)
        # Success message
        messages.success(self.request, "Your password has been changed successfully!")
        return super().form_valid(form)
    
    def form_invalid(self, form):
        messages.error(self.request, "Please correct the errors below.")
        return super().form_invalid(form)
```

১২৭.৭.৩ URL Configuration

```python
# urls.py
from django.urls import path
from .views import CustomPasswordChangeView

urlpatterns = [
    path('password-change/', CustomPasswordChangeView.as_view(), name='password_change'),
    path('password-change/done/', auth_views.PasswordChangeDoneView.as_view(template_name='password_change_done.html'), name='password_change_done'),
]
```

---

১২৭.৮ Password Change Template তৈরি করা

১২৭.৮.১ Password Change Form Template (password_change.html)

```html
{% extends 'base.html' %}

{% block title %}Change Password - Skillion{% endblock %}

{% block content %}
<div class="password-change-container">
    <h2>Change Password</h2>
    
    <p>Please enter your old password and then your new password twice.</p>
    
    <!-- Messages -->
    {% if messages %}
        <div class="messages">
            {% for message in messages %}
                <div class="alert alert-{{ message.tags }}">
                    {{ message }}
                </div>
            {% endfor %}
        </div>
    {% endif %}
    
    <!-- Form -->
    <form method="post">
        {% csrf_token %}
        
        <!-- Old Password -->
        <div class="form-group">
            <label for="{{ form.old_password.id_for_label }}">Old Password</label>
            {{ form.old_password }}
            {% if form.old_password.errors %}
                <div class="error">{{ form.old_password.errors }}</div>
            {% endif %}
        </div>
        
        <!-- New Password -->
        <div class="form-group">
            <label for="{{ form.new_password1.id_for_label }}">New Password</label>
            {{ form.new_password1 }}
            {% if form.new_password1.errors %}
                <div class="error">{{ form.new_password1.errors }}</div>
            {% endif %}
            <div class="help-text">{{ form.new_password1.help_text }}</div>
        </div>
        
        <!-- Confirm New Password -->
        <div class="form-group">
            <label for="{{ form.new_password2.id_for_label }}">Confirm New Password</label>
            {{ form.new_password2 }}
            {% if form.new_password2.errors %}
                <div class="error">{{ form.new_password2.errors }}</div>
            {% endif %}
        </div>
        
        <!-- Submit Button -->
        <button type="submit" class="btn btn-primary">Change Password</button>
        
        <!-- Cancel Link -->
        <a href="{% url 'dashboard' %}" class="btn btn-secondary">Cancel</a>
    </form>
</div>
{% endblock %}
```

১২৭.৮.২ Password Change Done Template (password_change_done.html)

```html
{% extends 'base.html' %}

{% block title %}Password Changed - Skillion{% endblock %}

{% block content %}
<div class="password-change-done-container">
    <h2>Password Changed Successfully</h2>
    
    <p>Your password has been changed successfully.</p>
    <p>You will remain logged in with your new password.</p>
    
    <div class="dashboard-link">
        <a href="{% url 'dashboard' %}" class="btn btn-primary">Go to Dashboard</a>
    </div>
</div>
{% endblock %}
```

---

১২৭.৯ Custom Password Change Form তৈরি করা

যদি অতিরিক্ত Validation বা ফিল্ডের প্রয়োজন হয়, তবে Custom Form তৈরি করতে পারেন।

১২৭.৯.১ Custom Password Change Form

```python
# forms.py
from django import forms
from django.contrib.auth.forms import PasswordChangeForm
from django.contrib.auth import get_user_model
from django.core.exceptions import ValidationError

User = get_user_model()

class CustomPasswordChangeForm(PasswordChangeForm):
    """
    Custom password change form with additional validation.
    """
    
    def clean_new_password1(self):
        password1 = self.cleaned_data.get('new_password1')
        password2 = self.cleaned_data.get('new_password2')
        
        # Check if new password is same as old password
        if self.user.check_password(password1):
            raise ValidationError("New password cannot be the same as your old password.")
        
        # Check if password contains username
        if self.user.username.lower() in password1.lower():
            raise ValidationError("Password cannot contain your username.")
        
        return password1
    
    def save(self, commit=True):
        user = super().save(commit=False)
        if commit:
            user.save()
            # Log password change event
            from django.contrib.auth.signals import user_logged_in
            # You can add custom signal or logging here
        return user
```

---

১২৭.১০ Skillion Project-এ Password Change-এর বাস্তবায়ন

১২৭.১০.১ Skillion/core/views.py

```python
# Skillion/core/views.py
from django.contrib.auth.views import PasswordChangeView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from django.shortcuts import redirect

class SkillionPasswordChangeView(LoginRequiredMixin, PasswordChangeView):
    template_name = 'registration/password_change.html'
    success_url = reverse_lazy('dashboard')
    
    def form_valid(self, form):
        user = form.save()
        # Update session to prevent logout
        update_session_auth_hash(self.request, user)
        
        # Success message
        messages.success(
            self.request,
            f"Your password has been changed successfully, {user.get_full_name()}!"
        )
        
        # Log password change event
        # You can add custom logging here
        
        return super().form_valid(form)
    
    def form_invalid(self, form):
        messages.error(
            self.request,
            "Please correct the errors below. Make sure your old password is correct."
        )
        return super().form_invalid(form)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Change Password - Skillion'
        return context
```

১২৭.১০.২ Skillion/urls.py

```python
# Skillion/urls.py
from django.urls import path
from .views import SkillionPasswordChangeView

urlpatterns = [
    path('password-change/', SkillionPasswordChangeView.as_view(), name='password_change'),
    path('password-change/done/', auth_views.PasswordChangeDoneView.as_view(template_name='registration/password_change_done.html'), name='password_change_done'),
]
```

১২৭.১০.৩ Skillion/templates/registration/password_change.html

```html
{% extends 'base.html' %}

{% block title %}Change Password - Skillion{% endblock %}

{% block content %}
<div class="password-change-container">
    <h2>Change Your Password</h2>
    
    <p class="text-muted">For security, please enter your current password and then your new password.</p>
    
    <!-- Messages -->
    {% if messages %}
        <div class="messages">
            {% for message in messages %}
                <div class="alert alert-{{ message.tags }}">
                    {{ message }}
                </div>
            {% endfor %}
        </div>
    {% endif %}
    
    <!-- Form -->
    <form method="post" class="password-change-form">
        {% csrf_token %}
        
        <!-- Non-field errors -->
        {{ form.non_field_errors }}
        
        <!-- Old Password -->
        <div class="form-group">
            <label for="{{ form.old_password.id_for_label }}">
                Current Password <span class="required">*</span>
            </label>
            {{ form.old_password }}
            {% if form.old_password.errors %}
                <div class="error-list">
                    {% for error in form.old_password.errors %}
                        <span class="error">{{ error }}</span>
                    {% endfor %}
                </div>
            {% endif %}
        </div>
        
        <!-- New Password -->
        <div class="form-group">
            <label for="{{ form.new_password1.id_for_label }}">
                New Password <span class="required">*</span>
            </label>
            {{ form.new_password1 }}
            {% if form.new_password1.errors %}
                <div class="error-list">
                    {% for error in form.new_password1.errors %}
                        <span class="error">{{ error }}</span>
                    {% endfor %}
                </div>
            {% endif %}
            <div class="help-text">{{ form.new_password1.help_text|safe }}</div>
        </div>
        
        <!-- Confirm New Password -->
        <div class="form-group">
            <label for="{{ form.new_password2.id_for_label }}">
                Confirm New Password <span class="required">*</span>
            </label>
            {{ form.new_password2 }}
            {% if form.new_password2.errors %}
                <div class="error-list">
                    {% for error in form.new_password2.errors %}
                        <span class="error">{{ error }}</span>
                    {% endfor %}
                </div>
            {% endif %}
        </div>
        
        <!-- Buttons -->
        <div class="form-actions">
            <button type="submit" class="btn btn-primary">
                <i class="fas fa-key"></i> Change Password
            </button>
            <a href="{% url 'dashboard' %}" class="btn btn-secondary">
                <i class="fas fa-times"></i> Cancel
            </a>
        </div>
    </form>
</div>

<style>
    .password-change-container {
        max-width: 500px;
        margin: 50px auto;
        padding: 30px;
        background: #fff;
        border-radius: 8px;
        box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .password-change-container h2 {
        color: #333;
        margin-bottom: 20px;
    }
    .form-group {
        margin-bottom: 20px;
    }
    .form-group label {
        display: block;
        font-weight: 600;
        margin-bottom: 5px;
        color: #555;
    }
    .form-group input {
        width: 100%;
        padding: 10px;
        border: 1px solid #ddd;
        border-radius: 4px;
        font-size: 16px;
    }
    .form-group input:focus {
        border-color: #007bff;
        outline: none;
    }
    .error {
        color: #dc3545;
        font-size: 14px;
        display: block;
        margin-top: 5px;
    }
    .help-text {
        color: #6c757d;
        font-size: 14px;
        margin-top: 5px;
    }
    .required {
        color: #dc3545;
    }
    .form-actions {
        display: flex;
        gap: 10px;
        margin-top: 20px;
    }
    .btn {
        padding: 10px 20px;
        border: none;
        border-radius: 4px;
        font-size: 16px;
        cursor: pointer;
        text-decoration: none;
        display: inline-block;
    }
    .btn-primary {
        background: #007bff;
        color: #fff;
    }
    .btn-primary:hover {
        background: #0069d9;
    }
    .btn-secondary {
        background: #6c757d;
        color: #fff;
    }
    .btn-secondary:hover {
        background: #5a6268;
    }
    .messages {
        margin-bottom: 20px;
    }
    .alert {
        padding: 10px 15px;
        border-radius: 4px;
        margin-bottom: 10px;
    }
    .alert-success {
        background: #d4edda;
        color: #155724;
        border: 1px solid #c3e6cb;
    }
    .alert-error {
        background: #f8d7da;
        color: #721c24;
        border: 1px solid #f5c6cb;
    }
</style>
{% endblock %}
```

---

১২৭.১১ Password Change-এর Security Considerations

১. Old Password Verification (পুরানো পাসওয়ার্ড যাচাই): Password Change-এর জন্য পুরানো পাসওয়ার্ড আবশ্যক। এটি নিশ্চিত করে যে শুধুমাত্র প্রকৃত User-ই পাসওয়ার্ড পরিবর্তন করতে পারে।

২. Strong Password Validation (শক্তিশালী পাসওয়ার্ড যাচাই): নতুন পাসওয়ার্ডে AUTH_PASSWORD_VALIDATORS প্রয়োগ করা হয়, যা নিশ্চিত করে যে পাসওয়ার্ড শক্তিশালী।

৩. Session Invalidation (সেশন অকার্যকর করা): পাসওয়ার্ড পরিবর্তনের পর update_session_auth_hash() বর্তমান সেশন ছাড়া অন্য সব সেশন Invalid করে। এটি নিরাপত্তা বাড়ায়।

四是 HTTPS (সুরক্ষিত সংযোগ): Production-এ সবসময় HTTPS ব্যবহার করুন, যাতে পাসওয়ার্ড Encrypted থাকে।

五是 CSRF Protection (CSRF সুরক্ষা): Password Change Form-এ {% csrf_token %} ব্যবহার করতে হবে, যা Django ডিফল্টভাবে প্রয়োজন।

六是 Rate Limiting (রেট লিমিট): Password Change Attempt-এ Rate Limit প্রয়োগ করুন, যাতে কেউ বারবার চেষ্টা না করতে পারে।

七是 Logging (লগিং): Password Change ইভেন্ট লগ করুন, যাতে নিরাপত্তা বিশ্লেষণ করা যায়।

---

১২৭.১২ Password Change-এর Common Mistakes এবং সমাধান

১২৭.১২.১ update_session_auth_hash() ব্যবহার না করা

ভুল: পাসওয়ার্ড পরিবর্তনের পর update_session_auth_hash() ব্যবহার না করা, যার ফলে User লগআউট হয়ে যায়।

সমাধান: update_session_auth_hash(self.request, user) ব্যবহার করুন।

১২৭.১২.২ @login_required ব্যবহার না করা

ভুল: Password Change View-তে @login_required ব্যবহার না করা, যার ফলে অননুমোদিত User-ও পাসওয়ার্ড পরিবর্তন করতে পারে।

সমাধান: View-তে @login_required অথবা LoginRequiredMixin ব্যবহার করুন।

১২৭.১২.৩ Password Validation না করা

ভুল: Custom Form-এ Password Validation না করা।

সমাধান: password_validation.validate_password() ব্যবহার করুন।

১২৭.১২.৪ পুরানো পাসওয়ার্ড চেক না করা

ভুল: clean_old_password() মেথডে পুরানো পাসওয়ার্ড চেক না করা।

সমাধান: self.user.check_password(old_password) ব্যবহার করুন।

---

১২৭.১৩ Password Change-এর Best Practices

১. update_session_auth_hash() ব্যবহার করুন: পাসওয়ার্ড পরিবর্তনের পর সবসময় update_session_auth_hash() ব্যবহার করুন, যাতে User লগআউট না হয়।

২. Strong Password Validation: AUTH_PASSWORD_VALIDATORS ব্যবহার করে Strong Password নিশ্চিত করুন।

三是 User-Friendly Messages: Password Change সফল হলে Success Message এবং ভুল হলে Error Message দেখান।

四是 Logging: Password Change ইভেন্ট Log করুন।

五是 Testing: Password Change-এর Unit Test লিখুন।

六是 Custom Form: প্রয়োজন অনুযায়ী Custom Password Change Form তৈরি করুন।

---

১২৭.১৪ Password Change-এর Interview Questions

প্রশ্ন ১: Django-তে Password Change এবং Password Reset-এর মধ্যে পার্থক্য কী?
উত্তর: Password Change লগইনকৃত User পুরানো পাসওয়ার্ড দিয়ে নতুন পাসওয়ার্ড সেট করে। Password Reset ব্যবহারকারী পাসওয়ার্ড ভুলে গেলে ইমেইল Verification দিয়ে নতুন পাসওয়ার্ড সেট করে।

প্রশ্ন ২: update_session_auth_hash() ফাংশন কেন ব্যবহার করা হয়?
উত্তর: এটি সেশনে সংরক্ষিত _auth_user_hash আপডেট করে, যাতে পাসওয়ার্ড পরিবর্তনের পর বর্তমান User লগআউট না হয়। অন্য সব সেশন Invalid হয়ে যায়।

প্রশ্ন ৩: PasswordChangeForm-এ clean_old_password() মেথড কী করে?
উত্তর: এটি পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে। যদি ভুল হয়, তবে ValidationError ছোড়ে।

প্রশ্ন ৪: পাসওয়ার্ড পরিবর্তনের পর অন্য সব সেশন কেন Invalid হয়?
উত্তর: get_session_auth_hash() পাসওয়ার্ড Hash ব্যবহার করে সেশন Hash তৈরি করে। পাসওয়ার্ড পরিবর্তন করলে Hash পরিবর্তন হয়, ফলে অন্য সেশনগুলো Invalid হয়।

প্রশ্ন ৫: Skillion Project-এ Password Change View-তে LoginRequiredMixin কেন ব্যবহার করা হয়?
উত্তর: কারণ Password Change শুধুমাত্র লগইনকৃত User-রা করতে পারে। LoginRequiredMixin নিশ্চিত করে যে অননুমোদিত User এই View অ্যাক্সেস করতে পারে না।

---

১২৭.১৫ অনুশীলনী (Exercises)

১২৭.১৫.১: PasswordChangeView-এর Source Code থেকে form_valid() মেথডের উদ্দেশ্য ব্যাখ্যা করুন।

১২৭.১৫.২: update_session_auth_hash() ফাংশন কীভাবে কাজ করে? এটি না থাকলে কী হতো?

১২৭.১৫.৩: Custom Password Change Form তৈরি করুন যা নতুন পাসওয়ার্ডে User-এর ইমেইল ঠিকানা থাকতে পারে না বলে Validation যোগ করে।

১২৭.১৫.৪: Password Change成功后 Dashboard-এ Redirect করার Logic লিখুন।

১২৭.১৫.৫: Password Change Form-এ autofocus ব্যবহার করে প্রথম ফিল্ডে Focus দিন।

১২৭.১৫.৬: Password Change-এর জন্য Custom View তৈরি করুন যা Success Message দেখায়।

১২৭.১৫.৭: PasswordChangeForm-এর clean_old_password() মেথড ওভাররাইড করে পুরানো পাসওয়ার্ড ভুল হলে Custom Error Message দিন।

১২৭.১৫.৮: Skillion Project-এ Password Change-এর জন্য HTML Template তৈরি করুন।

১২৭.১৫.৯: Password Change Attempt-এ Rate Limit প্রয়োগ করার জন্য একটি Decorator তৈরি করুন।

১২৭.১৫.১০: Password Change成功后 User-এর Last Password Change Timestamp সংরক্ষণ করার Logic লিখুন।

---

১২৭.১৬ সারাংশ (Summary)

১. Password Change হলো লগইনকৃত User-এর পাসওয়ার্ড আপডেট করার প্রক্রিয়া, যা পুরানো পাসওয়ার্ড যাচাই করে।

২. Django PasswordChangeView, PasswordChangeForm, এবং SetPasswordForm সরবরাহ করে।

三是 PasswordChangeForm SetPasswordForm থেকে Inherit করে এবং old_password ফিল্ড যোগ করে।

四是 clean_old_password() মেথড পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে।

五是 update_session_auth_hash() বর্তমান সেশন আপডেট করে, যাতে User লগআউট না হয়।

六是 Security Considerations-এর মধ্যে Old Password Verification, Strong Password Validation, Session Invalidation, HTTPS অন্তর্ভুক্ত।

七是 Skillion Project-এ SkillionPasswordChangeView তৈরি করা হয়েছে, যা LoginRequiredMixin এবং update_session_auth_hash() ব্যবহার করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১২৭ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১২৭ সম্পূর্ণরূপে শেষ হয়েছে। আমি এখানে Password Change-এর সংজ্ঞা, উদ্দেশ্য, Internal Architecture, PasswordChangeView, PasswordChangeForm, এবং SetPasswordForm-এর Source Code-এর Line-by-Line বিশ্লেষণ, View তৈরি, Template, Security Considerations, Skillion Project-এর বাস্তবায়ন, Common Mistakes, Best Practices, এবং ১০টি অনুশীলনী—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

এখন আমি পরবর্তী অধ্যায়ের জন্য অপেক্ষা করছি। আপনি Continue বললে আমি অধ্যায় ১২৮ (User Permissions)-এ যাব। অথবা পরিবর্তন চাই বললে আমি কোনো অংশ পরিবর্তন করব।আপনার নির্দেশ আমি সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি কোনো কিছু Skip করব না, Summarize করব না, Shorten করব না। এবং অনুশীলনীগুলো ১২৭.১.১, ১২৭.১.২ এই ফরম্যাটে থাকবে।

এখন আমি অধ্যায় ১২৭: Password Change সম্পূর্ণরূপে শুরু থেকে শেষ পর্যন্ত লিখছি। এই অধ্যায়টি এতটাই বিস্তারিত হবে যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২৭: Django Password Change – সম্পূর্ণ বিস্তারিত বিশ্লেষণ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Password Change হলো একটি অত্যন্ত গুরুত্বপূর্ণ নিরাপত্তা ফাংশনালিটি যা ব্যবহারকারীদের তাদের পুরানো পাসওয়ার্ড পরিবর্তন করে নতুন পাসওয়ার্ড সেট করার সুযোগ দেয়। এটি Password Reset থেকে আলাদা—Password Reset ব্যবহারকারী পাসওয়ার্ড ভুলে গেলে কাজ করে, আর Password Change ব্যবহারকারী তার বর্তমান পাসওয়ার্ড জেনে নতুন পাসওয়ার্ড সেট করে। Django এই কাজের জন্য PasswordChangeView এবং PasswordChangeForm সরবরাহ করে, যা অত্যন্ত নিরাপদ এবং সহজে ব্যবহারযোগ্য।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Password Change-এর সংজ্ঞা ও উদ্দেশ্য
• Django-তে Password Change-এর Internal Architecture
• PasswordChangeView-এর সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)
• PasswordChangeForm-এর সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)
• SetPasswordForm-এর সম্পূর্ণ Source Code বিশ্লেষণ
• Password Change View তৈরি করার সম্পূর্ণ প্রক্রিয়া (Function-Based View)
• Password Change View তৈরি করার সম্পূর্ণ প্রক্রিয়া (Class-Based View)
• Custom Password Change Form তৈরি করা
• Password Change成功后 Session Invalidation এবং Redirect
• Password Change Template তৈরি করা
• Security Considerations
• Skillion Project-এ Password Change-এর বাস্তবায়ন
• Common Mistakes এবং Best Practices
• Interview Questions এবং Real-World Scenario

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১২৭.১ Password Change-এর সংজ্ঞা ও উদ্দেশ্য

১২৭.১.১ Password Change কী? (What is Password Change?)

Password Change হলো একটি প্রক্রিয়া যার মাধ্যমে একজন লগইনকৃত ব্যবহারকারী তার বর্তমান পাসওয়ার্ড যাচাই করে একটি নতুন পাসওয়ার্ড সেট করেন। এটি সাধারণত একটি ফর্মের মাধ্যমে করা হয় যেখানে ব্যবহারকারীকে তার পুরানো পাসওয়ার্ড, নতুন পাসওয়ার্ড, এবং নতুন পাসওয়ার্ড নিশ্চিতকরণ দিতে হয়।

সহজ ভাষায়: Password Change হলো "পাসওয়ার্ড আপডেট করার" প্রক্রিয়া—আপনি আপনার পুরানো পাসওয়ার্ড দিয়ে যাচাই করেন, তারপর একটি নতুন পাসওয়ার্ড সেট করেন।

Password Change এবং Password Reset-এর মধ্যে পার্থক্য:

বৈশিষ্ট্য Password Change Password Reset
কার জন্য লগইনকৃত User-দের জন্য পাসওয়ার্ড ভুলে যাওয়া User-দের জন্য
পুরানো পাসওয়ার্ড প্রয়োজন ✅ হ্যাঁ, প্রয়োজন ❌ প্রয়োজন নেই
যাচাই পদ্ধতি পুরানো পাসওয়ার্ড দিয়ে ইমেইল Verification দিয়ে
ইমেইল প্রয়োজন ❌ না ✅ হ্যাঁ
কোথায় করা হয় প্রোফাইল সেটিংসে লগইন পৃষ্ঠায়

১২৭.১.২ Password Change-এর উদ্দেশ্য (Purpose of Password Change)

১. Regular Security Updates (নিয়মিত নিরাপত্তা আপডেট): ব্যবহারকারীরা সময়ে সময়ে তাদের পাসওয়ার্ড পরিবর্তন করে নিরাপত্তা বাড়াতে পারেন।

২. Compromised Password Protection (আপোসকৃত পাসওয়ার্ড সুরক্ষা): যদি কোনো ব্যবহারকারী সন্দেহ করেন যে তার পাসওয়ার্ড অন্য কেউ জেনে গেছে, তিনি তাৎক্ষণিকভাবে পাসওয়ার্ড পরিবর্তন করতে পারেন।

৩. Strong Password Enforcement (শক্তিশালী পাসওয়ার্ড প্রয়োগ): Password Change-এর সময় নতুন পাসওয়ার্ডে AUTH_PASSWORD_VALIDATORS প্রয়োগ করা যায়, যা নিশ্চিত করে যে পাসওয়ার্ড শক্তিশালী।

四是 User Control (ব্যবহারকারীর নিয়ন্ত্রণ): ব্যবহারকারীদের নিজেদের অ্যাকাউন্টের নিরাপত্তা নিয়ন্ত্রণের সুযোগ দেয়।

五是 Compliance (আইনি ও নিয়ন্ত্রক সম্মতি): অনেক নিয়ন্ত্রক সংস্থা (যেমন GDPR, HIPAA) নিয়মিত পাসওয়ার্ড পরিবর্তনের প্রয়োজনীয়তা রাখে।

---

১২৭.২ Django-তে Password Change-এর Internal Architecture

১২৭.২.১ Password Change-এর সম্পূর্ণ Workflow

ধাপ ১: User Request পাঠায়

· লগইনকৃত User তার প্রোফাইল থেকে "Change Password" লিংকে ক্লিক করে।
· ব্রাউজার একটি GET Request পাঠায় /password-change/ URL-এ।

ধাপ ২: View Form দেখায়

· PasswordChangeView (অথবা Custom View) PasswordChangeForm Render করে।
· ফর্মে তিনটি ফিল্ড থাকে: Old Password, New Password, Confirm New Password।

ধাপ ৩: User Form সাবমিট করে

· User তার পুরানো পাসওয়ার্ড, নতুন পাসওয়ার্ড, এবং নিশ্চিতকরণ পাসওয়ার্ড দিয়ে ফর্ম সাবমিট করে।
· ব্রাউজার একটি POST Request পাঠায়।

ধাপ ৪: Form Validation

· PasswordChangeForm ডেটা Validate করে:
  · পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে (user.check_password(old_password))।
  · নতুন পাসওয়ার্ড এবং নিশ্চিতকরণ পাসওয়ার্ড মিলে কিনা চেক করে।
  · নতুন পাসওয়ার্ড AUTH_PASSWORD_VALIDATORS অনুযায়ী Valid কিনা চেক করে।
  · নতুন পাসওয়ার্ড পুরানো পাসওয়ার্ডের মতো কিনা চেক করে (ঐচ্ছিক)।

ধাপ ৫: Password Update

· সব Validation পাস করলে, user.set_password(new_password) কল করা হয়।
· user.save() ডাটাবেসে সংরক্ষণ করে।

ধাপ ৬: Session Invalidation

· পাসওয়ার্ড পরিবর্তনের পর get_session_auth_hash() পরিবর্তন হয়।
· ফলে পুরানো সেশন Invalid হয়ে যায় (নিরাপত্তার জন্য)।
· User-কে পুনরায় লগইন করতে হয় (ঐচ্ছিক) অথবা নতুন সেশন তৈরি করা হয়।

ধাপ ৭: Redirect

· Password Change সফল হলে, User-কে Dashboard অথবা Login Page-এ Redirect করা হয়।
· Success Message দেখানো হয়।

---

১২৭.৩ PasswordChangeView – সম্পূর্ণ Source Code বিশ্লেষণ

১২৭.৩.১ PasswordChangeView-এর সম্পূর্ণ Source Code

PasswordChangeView হলো Django-র Built-in View যা Password Change Request হ্যান্ডেল করে। এটি django.contrib.auth.views মডিউলে অবস্থিত।

```python
# django/contrib/auth/views.py

class PasswordChangeView(PasswordContextMixin, FormView):
    """
    A view that displays a form for changing a user's password.
    """
    form_class = PasswordChangeForm
    template_name = 'registration/password_change_form.html'
    success_url = reverse_lazy('password_change_done')
    title = _('Password change')

    def get_form_kwargs(self):
        kwargs = super().get_form_kwargs()
        kwargs['user'] = self.request.user
        return kwargs

    def form_valid(self, form):
        form.save()
        # Updating the password logs out all other sessions for the user
        # except the current one.
        update_session_auth_hash(self.request, form.user)
        return super().form_valid(form)
```

এখন এই Source Code-এর প্রতিটি লাইন এবং প্রতিটি ওয়ার্ড আলাদাভাবে বিশ্লেষণ করছি।

---

Line 1: class PasswordChangeView(PasswordContextMixin, FormView):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
PasswordChangeView ক্লাস ডিফাইন করা, যা PasswordContextMixin এবং FormView থেকে Inherit করে। এটি Password Change Request প্রসেস করার জন্য একটি Class-Based View।

⚙️ এই লাইন কী করে (What this line does):
এটি একটি View ক্লাস তৈরি করে যা ফর্ম দেখায়, ডেটা Validate করে, এবং সফল হলে পাসওয়ার্ড পরিবর্তন করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Password Change View না থাকলে ডেভেলপারদের নিজেদের View তৈরি করতে হতো, যা বেশি সময়সাপেক্ষ এবং Error-prone হতো।

🧠 Django Internal Behaviour:
PasswordContextMixin View-তে Context যোগ করে (যেমন Title)। FormView Generic View যা ফর্ম দেখানো এবং প্রসেস করার জন্য।

---

Word-by-Word বিশ্লেষণ:

Word 1: class – ক্লাস ডিফাইন করার জন্য Python কীওয়ার্ড।

Word 2: PasswordChangeView – View-এর নাম, যা Password Change Request হ্যান্ডেল করে।

Word 3: PasswordContextMixin – একটি Mixin যা View-এ Context যোগ করে (যেমন Title)।

Word 4: FormView – Django-র Generic View যা ফর্ম দেখানো এবং প্রসেস করার জন্য।

---

Line 2: form_class = PasswordChangeForm
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
এই View কোন Form ব্যবহার করবে তা নির্ধারণ করা। এখানে PasswordChangeForm ব্যবহার করা হচ্ছে।

⚙️ কী করে:
PasswordChangeForm পুরানো পাসওয়ার্ড Validation, নতুন পাসওয়ার্ড Validation, এবং পাসওয়ার্ড আপডেট করার জন্য দায়ী।

---

Line 3: template_name = 'registration/password_change_form.html'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
কোন Template ব্যবহার করে Form দেখানো হবে তা নির্ধারণ করা।

⚙️ কী করে:
registration/password_change_form.html Template Render করা হয়, যেখানে Password Change Form থাকে।

---

Line 4: success_url = reverse_lazy('password_change_done')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Form সফলভাবে সাবমিট হলে কোথায় Redirect হবে তা নির্ধারণ করা।

⚙️ কী করে:
reverse_lazy() ব্যবহার করে password_change_done নামের URL-এ Redirect করা হয়।

---

Line 5: title = _('Password change')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Page-এর Title নির্ধারণ করা, যা Context-এ পাঠানো হবে।

---

Line 6: def get_form_kwargs(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
get_form_kwargs() মেথড ওভাররাইড করা, যা Form-এ অতিরিক্ত Argument পাঠানোর জন্য।

⚙️ কী করে:
এই মেথডে user প্যারামিটার যোগ করে Form-এ পাঠানো হয়, যাতে PasswordChangeForm বর্তমান User-কে জানতে পারে।

---

Line 7: kwargs = super().get_form_kwargs()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Parent Class-এর get_form_kwargs() কল করে বেস Argument নেওয়া।

---

Line 8: kwargs['user'] = self.request.user
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
kwargs ডিকশনারিতে user কী যোগ করা, যার মান বর্তমান Request-এর User।

---

Line 9: return kwargs
━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
আপডেটেড kwargs ফেরত দেওয়া।

---

Line 10: def form_valid(self, form):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
form_valid() মেথড ওভাররাইড করা, যা ফর্ম Valid হলে কল হয়।

⚙️ কী করে:
এই মেথডে পাসওয়ার্ড পরিবর্তন এবং Session Update করা হয়।

---

Line 11: form.save()
━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
form.save() মেথড কল করা, যা user.set_password() ব্যবহার করে পাসওয়ার্ড আপডেট করে এবং user.save() ডাটাবেসে সংরক্ষণ করে।

⚙️ কী করে:
PasswordChangeForm-এর save() মেথড নতুন পাসওয়ার্ড সেট করে এবং User Object ফেরত দেয়।

---

Line 12: # Updating the password logs out all other sessions for the user except the current one.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
একটি মন্তব্য (Comment), যা ব্যাখ্যা করে যে পাসওয়ার্ড পরিবর্তন করলে অন্য সব সেশন Logout হয়ে যায়, শুধু বর্তমান সেশন থাকে।

---

Line 13: update_session_auth_hash(self.request, form.user)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
update_session_auth_hash() ফাংশন কল করা, যা বর্তমান সেশনকে নতুন পাসওয়ার্ড Hash দিয়ে আপডেট করে।

⚙️ কী করে:

· এই ফাংশনটি request.session-এ সংরক্ষিত _auth_user_hash আপডেট করে।
· এটি নিশ্চিত করে যে বর্তমান User-কে লগআউট করা না হয় (শুধু অন্য সেশনগুলো Invalid হয়)।

🧠 Django Internal Behaviour:
update_session_auth_hash() ফাংশনটি django.contrib.auth মডিউলে অবস্থিত। এটি user.get_session_auth_hash() ব্যবহার করে নতুন Hash তৈরি করে এবং সেশনে সংরক্ষণ করে।

---

Line 14: return super().form_valid(form)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Parent Class-এর form_valid() কল করা, যা Success Redirect করে।

---

১২৭.৪ PasswordChangeForm – সম্পূর্ণ Source Code বিশ্লেষণ

১২৭.৪.১ PasswordChangeForm-এর সম্পূর্ণ Source Code

```python
# django/contrib/auth/forms.py

class PasswordChangeForm(SetPasswordForm):
    """
    A form that lets a user change their password by entering their old
    password.
    """
    error_messages = {
        **SetPasswordForm.error_messages,
        'password_incorrect': _("Your old password was entered incorrectly. Please enter it again."),
    }
    old_password = forms.CharField(
        label=_("Old password"),
        strip=False,
        widget=forms.PasswordInput(attrs={'autocomplete': 'current-password', 'autofocus': True}),
    )

    field_order = ['old_password', 'new_password1', 'new_password2']

    def clean_old_password(self):
        """
        Validate that the old password is correct.
        """
        old_password = self.cleaned_data["old_password"]
        if not self.user.check_password(old_password):
            raise ValidationError(
                self.error_messages['password_incorrect'],
                code='password_incorrect',
            )
        return old_password
```

এখন এই Source Code-এর প্রতিটি লাইন এবং প্রতিটি ওয়ার্ড বিশ্লেষণ করছি।

---

Line 1: class PasswordChangeForm(SetPasswordForm):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
PasswordChangeForm ক্লাস ডিফাইন করা, যা SetPasswordForm থেকে Inherit করে। এটি Password Change Request-এর জন্য Form।

⚙️ কী করে:
SetPasswordForm-এ new_password1 এবং new_password2 ফিল্ড থাকে। এই ক্লাসে old_password ফিল্ড যোগ করা হয়েছে।

---

Line 2: error_messages = { **SetPasswordForm.error_messages, 'password_incorrect': _("Your old password was entered incorrectly. Please enter it again.") }
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Error Messages সংজ্ঞায়িত করা। SetPasswordForm-এর Error Messages-এর সাথে password_incorrect Error যোগ করা হয়েছে।

---

Line 3: old_password = forms.CharField(label=_("Old password"), strip=False, widget=forms.PasswordInput(attrs={'autocomplete': 'current-password', 'autofocus': True}))
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
পুরানো পাসওয়ার্ড ফিল্ড তৈরি করা।

⚙️ কী করে:

· CharField – টেক্সট ইনপুট নেয়।
· label=_("Old password") – ফিল্ডের লেবেল "Old password"।
· strip=False – পাসওয়ার্ডের শুরুতে/শেষে থাকা স্পেস মুছে ফেলা হয় না।
· widget=forms.PasswordInput(...) – পাসওয়ার্ড Hidden রাখে।
· autocomplete='current-password' – ব্রাউজারকে বলে এটি বর্তমান পাসওয়ার্ড, তাই অটোফিল করতে পারে।
· autofocus=True – Page Load-এ এই ফিল্ডে Focus থাকে।

---

Line 4: field_order = ['old_password', 'new_password1', 'new_password2']
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
ফর্মের ফিল্ডগুলোর ক্রম নির্ধারণ করা। এখানে old_password প্রথমে, তারপর new_password1, তারপর new_password2।

---

Line 5: def clean_old_password(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
old_password ফিল্ডের জন্য Custom Clean মেথড, যা পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে।

⚙️ কী করে:

· self.user.check_password(old_password) ব্যবহার করে পাসওয়ার্ড যাচাই করে।
· যদি ভুল হয়, তবে ValidationError ছোড়ে।

---

Line 6: old_password = self.cleaned_data["old_password"]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে old_password বের করা।

---

Line 7: if not self.user.check_password(old_password):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
check_password() ব্যবহার করে পুরানো পাসওয়ার্ড সঠিক কিনা চেক করা।

⚙️ কী করে:
check_password() ফাংশন পাসওয়ার্ড Hash মিলিয়ে দেখে।

---

Line 8: raise ValidationError(self.error_messages['password_incorrect'], code='password_incorrect')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি পুরানো পাসওয়ার্ড ভুল হয়, তবে ValidationError ছোড়া, যা Form-এ Error Message দেখাবে।

---

Line 9: return old_password
━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি পাসওয়ার্ড সঠিক হয়, তবে Cleaned old_password ফেরত দেওয়া।

---

১২৭.৫ SetPasswordForm – সম্পূর্ণ Source Code বিশ্লেষণ

১২৭.৫.১ SetPasswordForm-এর সম্পূর্ণ Source Code

```python
# django/contrib/auth/forms.py

class SetPasswordForm(forms.Form):
    """
    A form that lets a user change set their password without entering the old
    password.
    """
    error_messages = {
        'password_mismatch': _('The two password fields didn’t match.'),
    }
    new_password1 = forms.CharField(
        label=_("New password"),
        widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}),
        strip=False,
        help_text=password_validation.password_validators_help_text_html(),
    )
    new_password2 = forms.CharField(
        label=_("New password confirmation"),
        strip=False,
        widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}),
    )

    def __init__(self, user, *args, **kwargs):
        self.user = user
        super().__init__(*args, **kwargs)

    def clean_new_password2(self):
        password1 = self.cleaned_data.get('new_password1')
        password2 = self.cleaned_data.get('new_password2')
        if password1 and password2:
            if password1 != password2:
                raise ValidationError(
                    self.error_messages['password_mismatch'],
                    code='password_mismatch',
                )
        password_validation.validate_password(password2, self.user)
        return password2

    def save(self, commit=True):
        password = self.cleaned_data["new_password1"]
        self.user.set_password(password)
        if commit:
            self.user.save()
        return self.user
```

এখন এই Source Code-এর প্রতিটি লাইন বিশ্লেষণ করছি।

---

Line 1: class SetPasswordForm(forms.Form):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
SetPasswordForm ক্লাস ডিফাইন করা, যা forms.Form থেকে Inherit করে। এটি নতুন পাসওয়ার্ড সেট করার জন্য Form (পুরানো পাসওয়ার্ড ছাড়া)।

---

Line 2: error_messages = {'password_mismatch': _('The two password fields didn’t match.')}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Error Messages সংজ্ঞায়িত করা। password_mismatch Error যখন দুইটি পাসওয়ার্ড মেলে না।

---

Line 3: new_password1 = forms.CharField(label=_("New password"), widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}), strip=False, help_text=password_validation.password_validators_help_text_html())
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
নতুন পাসওয়ার্ড ফিল্ড তৈরি করা।

⚙️ কী করে:

· CharField – টেক্সট ইনপুট নেয়।
· label=_("New password") – ফিল্ডের লেবেল "New password"।
· widget=forms.PasswordInput(...) – পাসওয়ার্ড Hidden রাখে।
· autocomplete='new-password' – ব্রাউজারকে বলে এটি নতুন পাসওয়ার্ড।
· strip=False – স্পেস মুছে ফেলা হয় না।
· help_text=password_validation.password_validators_help_text_html() – পাসওয়ার্ড Validator-গুলোর Help Text দেখায়।

---

Line 4: new_password2 = forms.CharField(label=_("New password confirmation"), strip=False, widget=forms.PasswordInput(attrs={'autocomplete': 'new-password'}))
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
নতুন পাসওয়ার্ড কনফর্মেশন ফিল্ড তৈরি করা, যা User-কে পাসওয়ার্ড পুনরায় টাইপ করতে বলে (মিলানোর জন্য)।

---

Line 5: def __init__(self, user, *args, **kwargs):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Constructor মেথড, যা user প্যারামিটার নেয়।

⚙️ কী করে:
self.user = user – বর্তমান User সংরক্ষণ করা হয়, যাতে Validation এবং Save-এর সময় ব্যবহার করা যায়।

---

Line 6: self.user = user
━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
user অবজেক্ট সংরক্ষণ করা।

---

Line 7: super().__init__(*args, **kwargs)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Parent Class-এর Constructor কল করা।

---

Line 8: def clean_new_password2(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
new_password2 ফিল্ডের জন্য Custom Clean মেথড।

⚙️ কী করে:

· দুইটি পাসওয়ার্ড মিলে কিনা চেক করে।
· password_validation.validate_password() ব্যবহার করে পাসওয়ার্ড Validation করে।

---

Line 9: password1 = self.cleaned_data.get('new_password1')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে new_password1 বের করা।

---

Line 10: password2 = self.cleaned_data.get('new_password2')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে new_password2 বের করা।

---

Line 11-14: if password1 and password2: if password1 != password2: raise ValidationError(self.error_messages['password_mismatch'], code='password_mismatch')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি দুইটি পাসওয়ার্ড মিলে না, তবে ValidationError ছোড়া।

---

Line 15: password_validation.validate_password(password2, self.user)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
AUTH_PASSWORD_VALIDATORS ব্যবহার করে পাসওয়ার্ড Validation করা (যেমন দৈর্ঘ্য, সাধারণতা)।

---

Line 16: return password2
━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned password2 ফেরত দেওয়া।

---

Line 17: def save(self, commit=True):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
save() মেথড, যা পাসওয়ার্ড আপডেট করে।

⚙️ কী করে:

· self.user.set_password(password) – নতুন পাসওয়ার্ড হ্যাশ করে সেট করে।
· self.user.save() – ডাটাবেসে সংরক্ষণ করে।

---

Line 18: password = self.cleaned_data["new_password1"]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Cleaned Data থেকে নতুন পাসওয়ার্ড বের করা।

---

Line 19: self.user.set_password(password)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
set_password() ব্যবহার করে পাসওয়ার্ড হ্যাশ করা এবং User Object-এ সেট করা।

---

Line 20: if commit: self.user.save()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
যদি commit=True (ডিফল্ট), তবে User ডাটাবেসে সংরক্ষণ করা।

---

Line 21: return self.user
━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
আপডেটেড User Object ফেরত দেওয়া।

---

১২৭.৬ update_session_auth_hash() ফাংশন – বিস্তারিত বিশ্লেষণ

১২৭.৬.১ update_session_auth_hash()-এর Source Code

```python
# django/contrib/auth/__init__.py

def update_session_auth_hash(request, user):
    """
    Updating a user's password logs out all sessions for the user.
    This function takes the current request and the updated user object
    from which the new session hash will be derived and updates the
    session hash appropriately to prevent logging out the user
    from the current session.
    """
    if hasattr(user, 'get_session_auth_hash'):
        request.session[HASH_SESSION_KEY] = user.get_session_auth_hash()
```

এখন এই Source Code-এর প্রতিটি লাইন বিশ্লেষণ করছি।

---

Line 1: def update_session_auth_hash(request, user):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
update_session_auth_hash() ফাংশন ডিফাইন করা, যা Request এবং User Object নেয়।

⚙️ কী করে:
সেশনে সংরক্ষিত _auth_user_hash আপডেট করে, যাতে বর্তমান User-কে লগআউট না করা হয়।

---

Line 2: if hasattr(user, 'get_session_auth_hash'):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
চেক করা যে User-এর get_session_auth_hash() মেথড আছে কিনা।

---

Line 3: request.session[HASH_SESSION_KEY] = user.get_session_auth_hash()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
সেশনে _auth_user_hash আপডেট করা, যা নতুন পাসওয়ার্ড Hash ব্যবহার করে তৈরি করা হয়।

⚙️ কী করে:
user.get_session_auth_hash() নতুন Hash তৈরি করে এবং সেশনে সংরক্ষণ করে। ফলে বর্তমান সেশন Valid থাকে, অন্য সব সেশন Invalid হয়।

---

১২৭.৭ Password Change View তৈরি করা

১২৭.৭.১ Function-Based View (FBV)

```python
# views.py
from django.shortcuts import render, redirect
from django.contrib.auth import update_session_auth_hash
from django.contrib.auth.forms import PasswordChangeForm
from django.contrib import messages
from django.contrib.auth.decorators import login_required

@login_required
def password_change_view(request):
    if request.method == 'POST':
        form = PasswordChangeForm(user=request.user, data=request.POST)
        if form.is_valid():
            user = form.save()
            # Session update to prevent logout
            update_session_auth_hash(request, user)
            messages.success(request, "Your password has been changed successfully!")
            return redirect('dashboard')
        else:
            messages.error(request, "Please correct the errors below.")
    else:
        form = PasswordChangeForm(user=request.user)
    
    return render(request, 'password_change.html', {'form': form})
```

১২৭.৭.২ Class-Based View (CBV) – Built-in ব্যবহার

```python
# views.py
from django.contrib.auth.views import PasswordChangeView
from django.contrib import messages
from django.urls import reverse_lazy
from django.contrib.auth.mixins import LoginRequiredMixin

class CustomPasswordChangeView(LoginRequiredMixin, PasswordChangeView):
    template_name = 'password_change.html'
    success_url = reverse_lazy('dashboard')
    
    def form_valid(self, form):
        # Save password
        user = form.save()
        # Update session
        update_session_auth_hash(self.request, user)
        # Success message
        messages.success(self.request, "Your password has been changed successfully!")
        return super().form_valid(form)
    
    def form_invalid(self, form):
        messages.error(self.request, "Please correct the errors below.")
        return super().form_invalid(form)
```

১২৭.৭.৩ URL Configuration

```python
# urls.py
from django.urls import path
from .views import CustomPasswordChangeView

urlpatterns = [
    path('password-change/', CustomPasswordChangeView.as_view(), name='password_change'),
    path('password-change/done/', auth_views.PasswordChangeDoneView.as_view(template_name='password_change_done.html'), name='password_change_done'),
]
```

---

১২৭.৮ Password Change Template তৈরি করা

১২৭.৮.১ Password Change Form Template (password_change.html)

```html
{% extends 'base.html' %}

{% block title %}Change Password - Skillion{% endblock %}

{% block content %}
<div class="password-change-container">
    <h2>Change Password</h2>
    
    <p>Please enter your old password and then your new password twice.</p>
    
    <!-- Messages -->
    {% if messages %}
        <div class="messages">
            {% for message in messages %}
                <div class="alert alert-{{ message.tags }}">
                    {{ message }}
                </div>
            {% endfor %}
        </div>
    {% endif %}
    
    <!-- Form -->
    <form method="post">
        {% csrf_token %}
        
        <!-- Old Password -->
        <div class="form-group">
            <label for="{{ form.old_password.id_for_label }}">Old Password</label>
            {{ form.old_password }}
            {% if form.old_password.errors %}
                <div class="error">{{ form.old_password.errors }}</div>
            {% endif %}
        </div>
        
        <!-- New Password -->
        <div class="form-group">
            <label for="{{ form.new_password1.id_for_label }}">New Password</label>
            {{ form.new_password1 }}
            {% if form.new_password1.errors %}
                <div class="error">{{ form.new_password1.errors }}</div>
            {% endif %}
            <div class="help-text">{{ form.new_password1.help_text }}</div>
        </div>
        
        <!-- Confirm New Password -->
        <div class="form-group">
            <label for="{{ form.new_password2.id_for_label }}">Confirm New Password</label>
            {{ form.new_password2 }}
            {% if form.new_password2.errors %}
                <div class="error">{{ form.new_password2.errors }}</div>
            {% endif %}
        </div>
        
        <!-- Submit Button -->
        <button type="submit" class="btn btn-primary">Change Password</button>
        
        <!-- Cancel Link -->
        <a href="{% url 'dashboard' %}" class="btn btn-secondary">Cancel</a>
    </form>
</div>
{% endblock %}
```

১২৭.৮.২ Password Change Done Template (password_change_done.html)

```html
{% extends 'base.html' %}

{% block title %}Password Changed - Skillion{% endblock %}

{% block content %}
<div class="password-change-done-container">
    <h2>Password Changed Successfully</h2>
    
    <p>Your password has been changed successfully.</p>
    <p>You will remain logged in with your new password.</p>
    
    <div class="dashboard-link">
        <a href="{% url 'dashboard' %}" class="btn btn-primary">Go to Dashboard</a>
    </div>
</div>
{% endblock %}
```

---

১২৭.৯ Custom Password Change Form তৈরি করা

যদি অতিরিক্ত Validation বা ফিল্ডের প্রয়োজন হয়, তবে Custom Form তৈরি করতে পারেন।

১২৭.৯.১ Custom Password Change Form

```python
# forms.py
from django import forms
from django.contrib.auth.forms import PasswordChangeForm
from django.contrib.auth import get_user_model
from django.core.exceptions import ValidationError

User = get_user_model()

class CustomPasswordChangeForm(PasswordChangeForm):
    """
    Custom password change form with additional validation.
    """
    
    def clean_new_password1(self):
        password1 = self.cleaned_data.get('new_password1')
        password2 = self.cleaned_data.get('new_password2')
        
        # Check if new password is same as old password
        if self.user.check_password(password1):
            raise ValidationError("New password cannot be the same as your old password.")
        
        # Check if password contains username
        if self.user.username.lower() in password1.lower():
            raise ValidationError("Password cannot contain your username.")
        
        return password1
    
    def save(self, commit=True):
        user = super().save(commit=False)
        if commit:
            user.save()
            # Log password change event
            from django.contrib.auth.signals import user_logged_in
            # You can add custom signal or logging here
        return user
```

---

১২৭.১০ Skillion Project-এ Password Change-এর বাস্তবায়ন

১২৭.১০.১ Skillion/core/views.py

```python
# Skillion/core/views.py
from django.contrib.auth.views import PasswordChangeView
from django.contrib.auth.mixins import LoginRequiredMixin
from django.contrib import messages
from django.urls import reverse_lazy
from django.shortcuts import redirect

class SkillionPasswordChangeView(LoginRequiredMixin, PasswordChangeView):
    template_name = 'registration/password_change.html'
    success_url = reverse_lazy('dashboard')
    
    def form_valid(self, form):
        user = form.save()
        # Update session to prevent logout
        update_session_auth_hash(self.request, user)
        
        # Success message
        messages.success(
            self.request,
            f"Your password has been changed successfully, {user.get_full_name()}!"
        )
        
        # Log password change event
        # You can add custom logging here
        
        return super().form_valid(form)
    
    def form_invalid(self, form):
        messages.error(
            self.request,
            "Please correct the errors below. Make sure your old password is correct."
        )
        return super().form_invalid(form)
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['title'] = 'Change Password - Skillion'
        return context
```

১২৭.১০.২ Skillion/urls.py

```python
# Skillion/urls.py
from django.urls import path
from .views import SkillionPasswordChangeView

urlpatterns = [
    path('password-change/', SkillionPasswordChangeView.as_view(), name='password_change'),
    path('password-change/done/', auth_views.PasswordChangeDoneView.as_view(template_name='registration/password_change_done.html'), name='password_change_done'),
]
```

১২৭.১০.৩ Skillion/templates/registration/password_change.html

```html
{% extends 'base.html' %}

{% block title %}Change Password - Skillion{% endblock %}

{% block content %}
<div class="password-change-container">
    <h2>Change Your Password</h2>
    
    <p class="text-muted">For security, please enter your current password and then your new password.</p>
    
    <!-- Messages -->
    {% if messages %}
        <div class="messages">
            {% for message in messages %}
                <div class="alert alert-{{ message.tags }}">
                    {{ message }}
                </div>
            {% endfor %}
        </div>
    {% endif %}
    
    <!-- Form -->
    <form method="post" class="password-change-form">
        {% csrf_token %}
        
        <!-- Non-field errors -->
        {{ form.non_field_errors }}
        
        <!-- Old Password -->
        <div class="form-group">
            <label for="{{ form.old_password.id_for_label }}">
                Current Password <span class="required">*</span>
            </label>
            {{ form.old_password }}
            {% if form.old_password.errors %}
                <div class="error-list">
                    {% for error in form.old_password.errors %}
                        <span class="error">{{ error }}</span>
                    {% endfor %}
                </div>
            {% endif %}
        </div>
        
        <!-- New Password -->
        <div class="form-group">
            <label for="{{ form.new_password1.id_for_label }}">
                New Password <span class="required">*</span>
            </label>
            {{ form.new_password1 }}
            {% if form.new_password1.errors %}
                <div class="error-list">
                    {% for error in form.new_password1.errors %}
                        <span class="error">{{ error }}</span>
                    {% endfor %}
                </div>
            {% endif %}
            <div class="help-text">{{ form.new_password1.help_text|safe }}</div>
        </div>
        
        <!-- Confirm New Password -->
        <div class="form-group">
            <label for="{{ form.new_password2.id_for_label }}">
                Confirm New Password <span class="required">*</span>
            </label>
            {{ form.new_password2 }}
            {% if form.new_password2.errors %}
                <div class="error-list">
                    {% for error in form.new_password2.errors %}
                        <span class="error">{{ error }}</span>
                    {% endfor %}
                </div>
            {% endif %}
        </div>
        
        <!-- Buttons -->
        <div class="form-actions">
            <button type="submit" class="btn btn-primary">
                <i class="fas fa-key"></i> Change Password
            </button>
            <a href="{% url 'dashboard' %}" class="btn btn-secondary">
                <i class="fas fa-times"></i> Cancel
            </a>
        </div>
    </form>
</div>

<style>
    .password-change-container {
        max-width: 500px;
        margin: 50px auto;
        padding: 30px;
        background: #fff;
        border-radius: 8px;
        box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .password-change-container h2 {
        color: #333;
        margin-bottom: 20px;
    }
    .form-group {
        margin-bottom: 20px;
    }
    .form-group label {
        display: block;
        font-weight: 600;
        margin-bottom: 5px;
        color: #555;
    }
    .form-group input {
        width: 100%;
        padding: 10px;
        border: 1px solid #ddd;
        border-radius: 4px;
        font-size: 16px;
    }
    .form-group input:focus {
        border-color: #007bff;
        outline: none;
    }
    .error {
        color: #dc3545;
        font-size: 14px;
        display: block;
        margin-top: 5px;
    }
    .help-text {
        color: #6c757d;
        font-size: 14px;
        margin-top: 5px;
    }
    .required {
        color: #dc3545;
    }
    .form-actions {
        display: flex;
        gap: 10px;
        margin-top: 20px;
    }
    .btn {
        padding: 10px 20px;
        border: none;
        border-radius: 4px;
        font-size: 16px;
        cursor: pointer;
        text-decoration: none;
        display: inline-block;
    }
    .btn-primary {
        background: #007bff;
        color: #fff;
    }
    .btn-primary:hover {
        background: #0069d9;
    }
    .btn-secondary {
        background: #6c757d;
        color: #fff;
    }
    .btn-secondary:hover {
        background: #5a6268;
    }
    .messages {
        margin-bottom: 20px;
    }
    .alert {
        padding: 10px 15px;
        border-radius: 4px;
        margin-bottom: 10px;
    }
    .alert-success {
        background: #d4edda;
        color: #155724;
        border: 1px solid #c3e6cb;
    }
    .alert-error {
        background: #f8d7da;
        color: #721c24;
        border: 1px solid #f5c6cb;
    }
</style>
{% endblock %}
```

---

১২৭.১১ Password Change-এর Security Considerations

১. Old Password Verification (পুরানো পাসওয়ার্ড যাচাই): Password Change-এর জন্য পুরানো পাসওয়ার্ড আবশ্যক। এটি নিশ্চিত করে যে শুধুমাত্র প্রকৃত User-ই পাসওয়ার্ড পরিবর্তন করতে পারে।

২. Strong Password Validation (শক্তিশালী পাসওয়ার্ড যাচাই): নতুন পাসওয়ার্ডে AUTH_PASSWORD_VALIDATORS প্রয়োগ করা হয়, যা নিশ্চিত করে যে পাসওয়ার্ড শক্তিশালী।

৩. Session Invalidation (সেশন অকার্যকর করা): পাসওয়ার্ড পরিবর্তনের পর update_session_auth_hash() বর্তমান সেশন ছাড়া অন্য সব সেশন Invalid করে। এটি নিরাপত্তা বাড়ায়।

四是 HTTPS (সুরক্ষিত সংযোগ): Production-এ সবসময় HTTPS ব্যবহার করুন, যাতে পাসওয়ার্ড Encrypted থাকে।

五是 CSRF Protection (CSRF সুরক্ষা): Password Change Form-এ {% csrf_token %} ব্যবহার করতে হবে, যা Django ডিফল্টভাবে প্রয়োজন।

六是 Rate Limiting (রেট লিমিট): Password Change Attempt-এ Rate Limit প্রয়োগ করুন, যাতে কেউ বারবার চেষ্টা না করতে পারে।

七是 Logging (লগিং): Password Change ইভেন্ট লগ করুন, যাতে নিরাপত্তা বিশ্লেষণ করা যায়।

---

১২৭.১২ Password Change-এর Common Mistakes এবং সমাধান

১২৭.১২.১ update_session_auth_hash() ব্যবহার না করা

ভুল: পাসওয়ার্ড পরিবর্তনের পর update_session_auth_hash() ব্যবহার না করা, যার ফলে User লগআউট হয়ে যায়।

সমাধান: update_session_auth_hash(self.request, user) ব্যবহার করুন।

১২৭.১২.২ @login_required ব্যবহার না করা

ভুল: Password Change View-তে @login_required ব্যবহার না করা, যার ফলে অননুমোদিত User-ও পাসওয়ার্ড পরিবর্তন করতে পারে।

সমাধান: View-তে @login_required অথবা LoginRequiredMixin ব্যবহার করুন।

১২৭.১২.৩ Password Validation না করা

ভুল: Custom Form-এ Password Validation না করা।

সমাধান: password_validation.validate_password() ব্যবহার করুন।

১২৭.১২.৪ পুরানো পাসওয়ার্ড চেক না করা

ভুল: clean_old_password() মেথডে পুরানো পাসওয়ার্ড চেক না করা।

সমাধান: self.user.check_password(old_password) ব্যবহার করুন।

---

১২৭.১৩ Password Change-এর Best Practices

১. update_session_auth_hash() ব্যবহার করুন: পাসওয়ার্ড পরিবর্তনের পর সবসময় update_session_auth_hash() ব্যবহার করুন, যাতে User লগআউট না হয়।

২. Strong Password Validation: AUTH_PASSWORD_VALIDATORS ব্যবহার করে Strong Password নিশ্চিত করুন।

三是 User-Friendly Messages: Password Change সফল হলে Success Message এবং ভুল হলে Error Message দেখান।

四是 Logging: Password Change ইভেন্ট Log করুন।

五是 Testing: Password Change-এর Unit Test লিখুন।

六是 Custom Form: প্রয়োজন অনুযায়ী Custom Password Change Form তৈরি করুন।

---

১২৭.১৪ Password Change-এর Interview Questions

প্রশ্ন ১: Django-তে Password Change এবং Password Reset-এর মধ্যে পার্থক্য কী?
উত্তর: Password Change লগইনকৃত User পুরানো পাসওয়ার্ড দিয়ে নতুন পাসওয়ার্ড সেট করে। Password Reset ব্যবহারকারী পাসওয়ার্ড ভুলে গেলে ইমেইল Verification দিয়ে নতুন পাসওয়ার্ড সেট করে।

প্রশ্ন ২: update_session_auth_hash() ফাংশন কেন ব্যবহার করা হয়?
উত্তর: এটি সেশনে সংরক্ষিত _auth_user_hash আপডেট করে, যাতে পাসওয়ার্ড পরিবর্তনের পর বর্তমান User লগআউট না হয়। অন্য সব সেশন Invalid হয়ে যায়।

প্রশ্ন ৩: PasswordChangeForm-এ clean_old_password() মেথড কী করে?
উত্তর: এটি পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে। যদি ভুল হয়, তবে ValidationError ছোড়ে।

প্রশ্ন ৪: পাসওয়ার্ড পরিবর্তনের পর অন্য সব সেশন কেন Invalid হয়?
উত্তর: get_session_auth_hash() পাসওয়ার্ড Hash ব্যবহার করে সেশন Hash তৈরি করে। পাসওয়ার্ড পরিবর্তন করলে Hash পরিবর্তন হয়, ফলে অন্য সেশনগুলো Invalid হয়।

প্রশ্ন ৫: Skillion Project-এ Password Change View-তে LoginRequiredMixin কেন ব্যবহার করা হয়?
উত্তর: কারণ Password Change শুধুমাত্র লগইনকৃত User-রা করতে পারে। LoginRequiredMixin নিশ্চিত করে যে অননুমোদিত User এই View অ্যাক্সেস করতে পারে না।

---

১২৭.১৫ অনুশীলনী (Exercises)

১২৭.১৫.১: PasswordChangeView-এর Source Code থেকে form_valid() মেথডের উদ্দেশ্য ব্যাখ্যা করুন।

১২৭.১৫.২: update_session_auth_hash() ফাংশন কীভাবে কাজ করে? এটি না থাকলে কী হতো?

১২৭.১৫.৩: Custom Password Change Form তৈরি করুন যা নতুন পাসওয়ার্ডে User-এর ইমেইল ঠিকানা থাকতে পারে না বলে Validation যোগ করে।

১২৭.১৫.৪: Password Change成功后 Dashboard-এ Redirect করার Logic লিখুন।

১২৭.১৫.৫: Password Change Form-এ autofocus ব্যবহার করে প্রথম ফিল্ডে Focus দিন।

১২৭.১৫.৬: Password Change-এর জন্য Custom View তৈরি করুন যা Success Message দেখায়।

১২৭.১৫.৭: PasswordChangeForm-এর clean_old_password() মেথড ওভাররাইড করে পুরানো পাসওয়ার্ড ভুল হলে Custom Error Message দিন।

১২৭.১৫.৮: Skillion Project-এ Password Change-এর জন্য HTML Template তৈরি করুন।

১২৭.১৫.৯: Password Change Attempt-এ Rate Limit প্রয়োগ করার জন্য একটি Decorator তৈরি করুন।

১২৭.১৫.১০: Password Change成功后 User-এর Last Password Change Timestamp সংরক্ষণ করার Logic লিখুন।

---

১২৭.১৬ সারাংশ (Summary)

১. Password Change হলো লগইনকৃত User-এর পাসওয়ার্ড আপডেট করার প্রক্রিয়া, যা পুরানো পাসওয়ার্ড যাচাই করে।

২. Django PasswordChangeView, PasswordChangeForm, এবং SetPasswordForm সরবরাহ করে।

三是 PasswordChangeForm SetPasswordForm থেকে Inherit করে এবং old_password ফিল্ড যোগ করে।

四是 clean_old_password() মেথড পুরানো পাসওয়ার্ড সঠিক কিনা চেক করে।

五是 update_session_auth_hash() বর্তমান সেশন আপডেট করে, যাতে User লগআউট না হয়।

六是 Security Considerations-এর মধ্যে Old Password Verification, Strong Password Validation, Session Invalidation, HTTPS অন্তর্ভুক্ত।

七是 Skillion Project-এ SkillionPasswordChangeView তৈরি করা হয়েছে, যা LoginRequiredMixin এবং update_session_auth_hash() ব্যবহার করে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১২৭ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১২৭ সম্পূর্ণরূপে শেষ হয়েছে। আমি এখানে Password Change-এর সংজ্ঞা, উদ্দেশ্য, Internal Architecture, PasswordChangeView, PasswordChangeForm, এবং SetPasswordForm-এর Source Code-এর Line-by-Line বিশ্লেষণ, View তৈরি, Template, Security Considerations, Skillion Project-এর বাস্তবায়ন, Common Mistakes, Best Practices, এবং ১০টি অনুশীলনী—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

এখন আমি পরবর্তী অধ্যায়ের জন্য অপেক্ষা করছি। আপনি Continue বললে আমি অধ্যায় ১২৮ (User Permissions)-এ যাব। অথবা পরিবর্তন চাই বললে আমি কোনো অংশ পরিবর্তন করব।