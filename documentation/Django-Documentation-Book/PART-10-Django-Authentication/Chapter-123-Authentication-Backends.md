আপনার নির্দেশ আমি সম্পূর্ণরূপে বুঝতে পেরেছি। আপনি চান আমি Master Prompt-এর সব নিয়ম কঠোরভাবে মেনে চলি, কোনো বিষয় সংক্ষিপ্ত না করি, লাইন বাই লাইন এবং ওয়ার্ড বাই ওয়ার্ড ব্যাখ্যা করি, এবং Django Official Documentation-এর মতো সম্পূর্ণ ও বিস্তারিতভাবে লিখি। আমি কোনো কিছু Skip করব না, Summarize করব না, Shorten করব না। এবং অনুশীলনীগুলো অধ্যায় নাম্বার অনুসারে দেব, যেমন 123.1, 123.2 ইত্যাদি।

এখন আমি অধ্যায় ১২৩: Authentication Backends শুরু করছি। এই অধ্যায়টি এতটাই বিস্তারিত হবে যে এটি একাধিক Response-এ বিভক্ত হবে। আমি আজকের প্রথম বড় অংশ দিচ্ছি, যেখানে Authentication Backend-এর সংজ্ঞা, উদ্দেশ্য, ডিফল্ট ModelBackend-এর সম্পূর্ণ Source Code বিশ্লেষণ, প্রতিটি মেথডের Line-by-Line এবং Word-by-Word ব্যাখ্যা, এবং Custom Backend তৈরি করার সম্পূর্ণ প্রক্রিয়া কভার করব।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২৩: Django Authentication Backends – সম্পূর্ণ বিস্তারিত বিশ্লেষণ (Complete Detailed Analysis of Django Authentication Backends)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Django-র Authentication System-এর একটি অত্যন্ত গুরুত্বপূর্ণ এবং নমনীয় উপাদান হলো Authentication Backend। Authentication Backend হলো সেই যন্ত্রাংশ যা নির্ধারণ করে কীভাবে ব্যবহারকারীর পরিচয় যাচাই করা হবে। Django ডিফল্টভাবে একটি ModelBackend সরবরাহ করে, যা ডাটাবেসে সংরক্ষিত username এবং password ব্যবহার করে Authentication করে। কিন্তু Django এতটাই নমনীয় যে আপনি চাইলে একাধিক Backend ব্যবহার করতে পারেন—যেমন LDAP, OAuth, Google Login, Facebook Login, ইমেইল দিয়ে লগইন, অথবা এমনকি কাস্টম লজিক (যেমন OTP বা Biometric) দিয়েও Authentication করতে পারেন।

এই অধ্যায়ে আমরা Authentication Backend-এর প্রতিটি দিক এত গভীরভাবে বিশ্লেষণ করব যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন। আমরা দেখব—Backend কী, কেন এটি প্রয়োজন, ডিফল্ট ModelBackend-এর Source Code-এর প্রতিটি লাইন, প্রতিটি মেথডের Word-by-Word ব্যাখ্যা, কীভাবে একাধিক Backend কাজ করে, কীভাবে Custom Backend তৈরি করতে হয়, এবং Skillion Project-এ কীভাবে Backend কাস্টমাইজ করা হয়েছে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Authentication Backend-এর সংজ্ঞা ও উদ্দেশ্য
• Django-তে Authentication Backend কীভাবে কাজ করে—সম্পূর্ণ Internal Architecture
• ডিফল্ট ModelBackend-এর সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)
• ModelBackend-এর প্রতিটি মেথডের বিস্তারিত ব্যাখ্যা (authenticate, get_user, user_can_authenticate, get_user_permissions, has_perm, ইত্যাদি)
• একাধিক Authentication Backend ব্যবহার করার নিয়ম ও Priority
• AUTHENTICATION_BACKENDS সেটিংসের বিস্তারিত কনফিগারেশন
• Custom Authentication Backend তৈরি করার সম্পূর্ণ প্রক্রিয়া (Step by Step)
• ইমেইল দিয়ে লগইনের জন্য Custom Backend তৈরি করা
• LDAP, OAuth, এবং অন্যান্য Third-party Backend-এর সাথে Integration
• Authentication Backend-এর Security Considerations
• Skillion Project-এ Custom Backend-এর বাস্তবায়ন
• Common Mistakes এবং Best Practices
• Interview Questions এবং Real-World Scenario

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

---

১. Authentication Backend-এর সংজ্ঞা ও উদ্দেশ্য (Definition and Purpose of Authentication Backend)

১.১ Authentication Backend কী? (What is Authentication Backend?)

Authentication Backend হলো Django-র একটি কম্পোনেন্ট যা নির্ধারণ করে কীভাবে ব্যবহারকারীর প্রদত্ত credentials (যেমন username/password, token, ইত্যাদি) যাচাই করা হবে এবং কোন User Object ফেরত দেওয়া হবে। এটি একটি Python ক্লাস যা authenticate() এবং get_user() মেথড ইমপ্লিমেন্ট করে।

সহজ ভাষায়: Authentication Backend হলো সেই "চেকার" বা "যাচাইকারী" যন্ত্রাংশ, যা বলে—"এই username এবং password সঠিক কিনা? যদি সঠিক হয়, তবে কোন User Object ফেরত দেব?"

১.২ Authentication Backend-এর উদ্দেশ্য (Purpose of Authentication Backend)

Authentication Backend-এর প্রধান উদ্দেশ্যগুলো হলো:

1. Credentials যাচাই করা: ব্যবহারকারীর দেওয়া username/password, token, বা অন্য কোনো তথ্য যাচাই করা।
2. User Object ফেরত দেওয়া: যদি Credentials সঠিক হয়, তবে সংশ্লিষ্ট User Object ফেরত দেওয়া।
3. একাধিক পদ্ধতি সমর্থন করা: একই অ্যাপ্লিকেশনে একাধিক Authentication পদ্ধতি (যেমন ডাটাবেস, LDAP, OAuth) সমর্থন করা।
4. নমনীয়তা প্রদান করা: ডেভেলপারকে নিজের ইচ্ছামত Authentication লজিক তৈরি করার সুযোগ দেওয়া।
5. বিভিন্ন ডেটা সোর্স থেকে User আনা: শুধু Django ডাটাবেস নয়, বাহ্যিক সিস্টেম (যেমন Active Directory, Google) থেকেও User Authenticate করা।

---

২. Django-তে Authentication Backend-এর Internal Architecture (কীভাবে কাজ করে)

Django-তে Authentication Backend-এর সম্পূর্ণ Workflow নিচে ধাপে ধাপে বর্ণনা করা হলো:

২.১ authenticate() ফাংশনের মধ্য দিয়ে Flow

যখন কোনো View-তে authenticate(request, username=..., password=...) কল করা হয়, তখন Django নিচের ধাপগুলো অনুসরণ করে:

ধাপ ১: authenticate() ফাংশন django.contrib.auth.__init__ থেকে কল হয়।

ধাপ ২: এটি get_backends() ফাংশন কল করে, যা settings.AUTHENTICATION_BACKENDS থেকে সব Backend-এর Instance তৈরি করে একটি লিস্ট ফেরত দেয়।

ধাপ ৩: তারপর এটি একটি for লুপে প্রতিটি Backend-এর authenticate() মেথড কল করে, যতক্ষণ না কোনো Backend সফলভাবে User ফেরত দেয় অথবা সব Backend চেষ্টা করে ব্যর্থ হয়।

ধাপ ৪: প্রতিটি Backend তার নিজস্ব লজিক অনুযায়ী Credentials যাচাই করে। যদি Valid হয়, তবে User Object ফেরত দেয়; নইলে None ফেরত দেয় অথবা PermissionDenied Exception ছুড়ে।

ধাপ ৫: যদি কোনো Backend User ফেরত দেয়, তাহলে authenticate() ফাংশন User-এর backend অ্যাট্রিবিউটে সেই Backend-এর পাথ সংরক্ষণ করে (যেমন 'django.contrib.auth.backends.ModelBackend') এবং User ফেরত দেয়।

ধাপ ৬: যদি সব Backend ব্যর্থ হয়, তবে None ফেরত দেয়।

২.২ login() ফাংশনের মাধ্যমে Session-এ User সংরক্ষণ

authenticate() সফল হলে login(request, user) কল করা হয়। login() ফাংশন:

· User-এর ID সেশনে সংরক্ষণ করে (_auth_user_id)।
· কোন Backend ব্যবহার করা হয়েছে তা সেশনে সংরক্ষণ করে (_auth_user_backend)।
· পাসওয়ার্ডের হ্যাশ সংরক্ষণ করে (_auth_user_hash) যাতে পাসওয়ার্ড পরিবর্তন করলে সেশন Invalid হয়।

পরবর্তী Request-এ AuthenticationMiddleware সেশন থেকে User ID এবং Backend পাথ পড়ে get_user() ফাংশন কল করে, যা সেই Backend-এর get_user() মেথড ব্যবহার করে User Object ফেরত দেয়।

---

৩. ডিফল্ট ModelBackend – সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)

ModelBackend হলো Django-র ডিফল্ট Authentication Backend, যা django.contrib.auth.backends মডিউলে অবস্থিত। এটি username/password ব্যবহার করে User যাচাই করে।

৩.১ ModelBackend-এর সম্পূর্ণ Source Code

```python
# django/contrib/auth/backends.py

class ModelBackend(BaseBackend):
    """
    Authenticates against settings.AUTH_USER_MODEL.
    """

    def authenticate(self, request, username=None, password=None, **kwargs):
        if username is None:
            username = kwargs.get(UserModel.USERNAME_FIELD)
        if username is None or password is None:
            return None
        try:
            user = UserModel._default_manager.get_by_natural_key(username)
        except UserModel.DoesNotExist:
            # Run the default password hasher once to reduce the timing
            # difference between an existing and a nonexistent user.
            UserModel().set_password(password)
        else:
            if user.check_password(password) and self.user_can_authenticate(user):
                return user
        return None

    def get_user(self, user_id):
        try:
            user = UserModel._default_manager.get(pk=user_id)
        except UserModel.DoesNotExist:
            return None
        return user if self.user_can_authenticate(user) else None

    def user_can_authenticate(self, user):
        """
        Reject users with is_active=False. Custom user models that don't have
        that attribute are allowed.
        """
        return getattr(user, 'is_active', True)

    def _get_user_permissions(self, user_obj):
        return user_obj.user_permissions.all()

    def _get_group_permissions(self, user_obj):
        return user_obj.get_group_permissions()

    def _get_permissions(self, user_obj, obj, from_name):
        if not user_obj.is_active:
            return set()
        if obj is not None:
            return set()
        if from_name == 'group':
            return self._get_group_permissions(user_obj)
        elif from_name == 'user':
            return self._get_user_permissions(user_obj)
        return set()

    def get_user_permissions(self, user_obj, obj=None):
        return self._get_permissions(user_obj, obj, 'user')

    def get_group_permissions(self, user_obj, obj=None):
        return self._get_permissions(user_obj, obj, 'group')

    def get_all_permissions(self, user_obj, obj=None):
        if user_obj.is_superuser:
            return set()
        if not user_obj.is_active:
            return set()
        if obj is not None:
            return set()
        return self._get_group_permissions(user_obj) | self._get_user_permissions(user_obj)

    def has_perm(self, user_obj, perm, obj=None):
        return _user_has_perm(user_obj, perm, obj)

    def has_module_perms(self, user_obj, app_label):
        return _user_has_module_perms(user_obj, app_label)
```

এখন এই Source Code-এর প্রতিটি লাইন এবং প্রতিটি ওয়ার্ড আলাদাভাবে বিশ্লেষণ করছি।

---

৩.২ authenticate() মেথড – সম্পূর্ণ বিশ্লেষণ

```python
def authenticate(self, request, username=None, password=None, **kwargs):
    if username is None:
        username = kwargs.get(UserModel.USERNAME_FIELD)
    if username is None or password is None:
        return None
    try:
        user = UserModel._default_manager.get_by_natural_key(username)
    except UserModel.DoesNotExist:
        # Run the default password hasher once to reduce the timing
        # difference between an existing and a nonexistent user.
        UserModel().set_password(password)
    else:
        if user.check_password(password) and self.user_can_authenticate(user):
            return user
    return None
```

🔍 এই মেথডের উদ্দেশ্য (Purpose):
প্রদত্ত username এবং password যাচাই করে, যদি সঠিক হয় তবে User Object ফেরত দেওয়া, নইলে None ফেরত দেওয়া।

Line-by-Line বিশ্লেষণ:

───────────
Line 1: def authenticate(self, request, username=None, password=None, **kwargs):
─────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
authenticate() মেথড ডিফাইন করা, যা Request, username, password, এবং অন্যান্য ঐচ্ছিক Keyword Argument নিতে পারে।

⚙️ এই লাইন কী করে (What this line does):
এটি একটি মেথড ডিফাইন করে, যা Django Authentication System দ্বারা কল করা হবে যখন কোনো User Authenticate করতে চায়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ModelBackend-এর কোনো authenticate() মেথড থাকত না, ফলে এই Backend ব্যবহার করেই Authentication করা যেত না।

🧠 Django Internal Behaviour:
Django-র authenticate() ফাংশন এই মেথডটি কল করে প্রতিটি Backend-এর জন্য।

🐍 Python Internal Behaviour:
def কীওয়ার্ড দিয়ে মেথড ডিফাইন করা হয়। request প্যারামিটারটি HTTP Request Object ধারণ করে, যা Backend-কে Request-ভিত্তিক তথ্য (যেমন IP, User-Agent) ব্যবহার করার সুযোগ দেয়।

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: Define (সংজ্ঞায়িত করা)।
উদ্দেশ্য: Python-কে জানানো যে আমরা একটি নতুন মেথড তৈরি করতে যাচ্ছি।
Grammar: Python-এর রিজার্ভড কীওয়ার্ড।
Python কেন ব্যবহার করে: ফাংশন/মেথড ডিফাইন করার জন্য অপরিহার্য।

───────────
Word 2: authenticate
━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: প্রমাণীকরণ করা (যাচাই করা)।
উদ্দেশ্য: এই নামে মেথডটি Authentication-এর জন্য ব্যবহৃত হবে।
Grammar: মেথডের নাম, যা Python-এ identifier হিসেবে কাজ করে।

───────────
Word 3: self
━━━━━━━━━━━━━━━━
অর্থ: বর্তমান Instance-এর রেফারেন্স।
উদ্দেশ্য: মেথডের ভেতর থেকে ক্লাসের অন্য অ্যাট্রিবিউট/মেথড অ্যাক্সেস করার জন্য।
Grammar: Python-এ Instance Method-এর প্রথম প্যারামিটার সর্বদা self হয় (যদিও নাম পরিবর্তন করা যায়, কিন্তু Convention হলো self)।
উদাহরণ: self.user_can_authenticate(user) কল করার জন্য।

───────────
Word 4: request
━━━━━━━━━━━━━━━━━━━
অর্থ: HTTP Request অবজেক্ট।
উদ্দেশ্য: Backend-কে Request-ভিত্তিক তথ্য ব্যবহার করার সুযোগ দেওয়া (যেমন IP ঠিকানা, User-Agent)।
Grammar: একটি প্যারামিটার, যা ঐচ্ছিক (ডিফল্ট নেই, কিন্তু Django এটি পাস করে)।
Django Internal Behaviour: Django 1.11-এর আগে এই প্যারামিটার ছিল না, পরে যোগ করা হয়।

───────────
Word 5: username=None
━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ইউজারনেম প্যারামিটার, ডিফল্ট None।
উদ্দেশ্য: ব্যবহারকারীর দেওয়া ইউজারনেম গ্রহণ করা।
Grammar: ডিফল্ট প্যারামিটার, যা না পাঠালে None ধরা হবে।

───────────
Word 6: password=None
━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: পাসওয়ার্ড প্যারামিটার, ডিফল্ট None।
উদ্দেশ্য: ব্যবহারকারীর দেওয়া পাসওয়ার্ড গ্রহণ করা।

───────────
Word 7: **kwargs
━━━━━━━━━━━━━━━━━━━━
অর্থ: যেকোনো সংখ্যক কী-ওয়ার্ড আর্গুমেন্ট।
উদ্দেশ্য: নমনীয়তা আনা—ভবিষ্যতে নতুন Credential (যেমন OTP, Token) যোগ করলেও মেথড পরিবর্তন করতে হবে না।
Grammar: ডাবল অ্যাস্টেরিস্ক (**) Python-এ ডিকশনারি আনপ্যাকিং বোঝায়।

───────────
Line 2: if username is None:
─────────────────────────────────

🔍 উদ্দেশ্য: চেক করা যে username প্যারামিটার দেওয়া হয়েছে কিনা।

⚙️ কী করে: যদি username-এর মান None হয়, তাহলে শর্তটি সত্য হয়।

⚠️ না থাকলে: যদি username না দেওয়া হয়, তবে পরবর্তী লাইনে Error হতে পারে।

───────────
Line 3: username = kwargs.get(UserModel.USERNAME_FIELD)
───────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য: যদি username প্যারামিটার না দেওয়া হয়, তবে kwargs থেকে USERNAME_FIELD (যা ডিফল্ট 'username') নামের কী-ওয়ার্ড আর্গুমেন্ট খোঁজা।

⚙️ কী করে: kwargs ডিকশনারি থেকে UserModel.USERNAME_FIELD (যেমন 'username') কী-তে থাকা মান বের করে username-এ সেট করে।

উদাহরণ: যদি authenticate(request, email='rahim@example.com', password='123') কল করা হয় এবং USERNAME_FIELD = 'email' হয়, তাহলে username = kwargs.get('email') হয়ে 'rahim@example.com' সেট হবে।

───────────
Line 4: if username is None or password is None:
───────────────────────────────────────────────────────

🔍 উদ্দেশ্য: চেক করা যে username এবং password উভয়ই দেওয়া হয়েছে কিনা।

⚙️ কী করে: যদি username অথবা password যেকোনো একটি None হয়, তাহলে শর্তটি সত্য হয়।

⚠️ না থাকলে: যদি credentials না দেওয়া থাকে, তাহলে পরবর্তী কোডে Exception হতে পারে।

───────────
Line 5: return None
─────────────────────────

🔍 উদ্দেশ্য: যদি username বা password না দেওয়া থাকে, তবে কোনো User না পাওয়ায় None ফেরত দেওয়া।

───────────
Line 6: try:
──────────────────

🔍 উদ্দেশ্য: Exception Handling শুরু করা, কারণ User নাও পাওয়া যেতে পারে।

───────────
Line 7: user = UserModel._default_manager.get_by_natural_key(username)
───────────────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য: username ব্যবহার করে User Model থেকে User খোঁজা।

⚙️ কী করে:

· UserModel হলো settings.AUTH_USER_MODEL-এর রেফারেন্স (ডিফল্ট User)।
· _default_manager হলো ডিফল্ট Manager (সাধারণত objects)।
· get_by_natural_key(username) মেথডটি USERNAME_FIELD (ডিফল্ট username) ব্যবহার করে User খোঁজে।

Word-by-Word বিশ্লেষণ:

· UserModel: এটি django.apps.apps.get_model(settings.AUTH_USER_MODEL) থেকে প্রাপ্ত ক্লাস। এটি নিশ্চিত করে যে Custom User Model ব্যবহার করলেও সেটি কাজ করে।
· _default_manager: এটি মডেলের ডিফল্ট Manager। সাধারণত objects নামে পরিচিত।
· get_by_natural_key(): এটি UserManager-এর একটি মেথড, যা USERNAME_FIELD ব্যবহার করে User খোঁজে।

🧠 Django Internal Behaviour:
get_by_natural_key() USERNAME_FIELD-এর ভ্যালু ব্যবহার করে get() Query চালায়। যদি User না পাওয়া যায়, তবে UserModel.DoesNotExist Exception ছোড়ে।

───────────
Line 8: except UserModel.DoesNotExist:
─────────────────────────────────────────────

🔍 উদ্দেশ্য: যদি User না পাওয়া যায়, তবে এই Exception ধরা।

───────────
Line 9: # Run the default password hasher once to reduce the timing
─────────────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য: একটি মন্তব্য (Comment), যা ব্যাখ্যা করে কেন পরবর্তী লাইনে Password Hasher চালানো হচ্ছে।

───────────
Line 10: UserModel().set_password(password)
─────────────────────────────────────────────────

🔍 উদ্দেশ্য: Timing Attack প্রতিরোধ করা।

⚙️ কী করে:

· UserModel() একটি খালি User Instance তৈরি করে।
· তারপর set_password(password) কল করে, যা পাসওয়ার্ড হ্যাশ করে।
· কিন্তু এই User Instance সংরক্ষণ করা হয় না (কারণ User পাওয়া যায়নি)।

⚠️ না থাকলে কী হতো:
যদি User না পাওয়া যায়, তাহলে আমরা সরাসরি return None করতাম। কিন্তু Valid User খুঁজতে ডাটাবেস Query + Password Hash Check করতে সময় লাগে, আর Invalid User খুঁজতে কম সময় লাগে। হ্যাকাররা এই সময়ের পার্থক্য মেপে বের করতে পারে কোন User-গুলো ডাটাবেসে আছে (যেমন username Valid কিনা)। তাই User না পেলেও একটি ডামি Hash Operation চালানো হয়, যাতে সময় প্রায় সমান হয়।

🧠 Django Internal Behaviour:
set_password() make_password() ব্যবহার করে হ্যাশ তৈরি করে, যা কিছুটা সময় নেয় (বিশেষ করে PBKDF2-তে Iteration বেশি থাকলে)।

───────────
Line 11: else:
────────────────────

🔍 উদ্দেশ্য: যদি try ব্লকে কোনো Exception না হয় (অর্থাৎ User পাওয়া গেছে), তবে else ব্লক চালানো।

───────────
Line 12: if user.check_password(password) and self.user_can_authenticate(user):
────────────────────────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য: দুটি শর্ত পরীক্ষা করা: (১) পাসওয়ার্ড সঠিক কিনা, (২) User Active কিনা (অর্থাৎ লগইন করতে পারে কিনা)।

⚙️ কী করে:

· user.check_password(password) – পাসওয়ার্ড হ্যাশের সাথে মিলিয়ে দেখে। যদি মেলে, True রিটার্ন করে।
· self.user_can_authenticate(user) – is_active চেক করে (যদি ফিল্ড থাকে)।

⚠️ না থাকলে: শুধু পাসওয়ার্ড চেক করলেও নিষ্ক্রিয় User-কে লগইন করতে দিত।

Word-by-Word বিশ্লেষণ:

· user.check_password(): এটি AbstractBaseUser-এর মেথড, যা check_password() ফাংশন ব্যবহার করে হ্যাশ মিলায়।
· and: লজিক্যাল AND অপারেটর। দুটি শর্তই সত্য হতে হবে।
· self.user_can_authenticate(): নিচে এই মেথড বিশ্লেষণ করা হলো।

───────────
Line 13: return user
──────────────────────────

🔍 উদ্দেশ্য: যদি সব শর্ত পূরণ হয়, তবে User Object ফেরত দেওয়া।

───────────
Line 14: return None
─────────────────────────

🔍 উদ্দেশ্য: যদি কোনো শর্ত পূরণ না হয় (User না পাওয়া যায়, পাসওয়ার্ড ভুল, অথবা User নিষ্ক্রিয়), তবে None ফেরত দেওয়া।

---

৩.৩ get_user() মেথড – User ID দিয়ে User খোঁজা

```python
def get_user(self, user_id):
    try:
        user = UserModel._default_manager.get(pk=user_id)
    except UserModel.DoesNotExist:
        return None
    return user if self.user_can_authenticate(user) else None
```

🔍 উদ্দেশ্য:
সেশন থেকে প্রাপ্ত user_id ব্যবহার করে User Object ফেরত দেওয়া। এটি AuthenticationMiddleware-এর মাধ্যমে প্রতি Request-এ কল হয়।

Line-by-Line বিশ্লেষণ:

· Line 1: def get_user(self, user_id): – মেথড ডিফাইন, যা একটি user_id প্যারামিটার নেয় (সাধারণত Primary Key)।
· Line 2: try: – Exception Handling শুরু।
· Line 3: user = UserModel._default_manager.get(pk=user_id) – Primary Key ব্যবহার করে User খোঁজা।
· Line 4: except UserModel.DoesNotExist: – যদি User না পাওয়া যায়।
· Line 5: return None – None ফেরত দেওয়া।
· Line 6: return user if self.user_can_authenticate(user) else None – যদি User পাওয়া যায়, তবে Active কিনা চেক করে User অথবা None ফেরত দেওয়া।

🧠 Django Internal Behaviour:
AuthenticationMiddleware প্রতি Request-এ get_user(request) কল করে, যা সেশন থেকে user_id পড়ে এবং এই মেথডটি ব্যবহার করে User লোড করে।

---

৩.৪ user_can_authenticate() মেথড – Active Status চেক

```python
def user_can_authenticate(self, user):
    """
    Reject users with is_active=False. Custom user models that don't have
    that attribute are allowed.
    """
    return getattr(user, 'is_active', True)
```

🔍 উদ্দেশ্য:
User-এর is_active ফিল্ড চেক করে যে User লগইন করতে পারে কিনা। যদি is_active=False হয়, তবে Authentication ব্যর্থ হবে।

Line-by-Line বিশ্লেষণ:

· Line 1: def user_can_authenticate(self, user): – মেথড ডিফাইন, যা একটি User Object নেয়।
· Line 2: return getattr(user, 'is_active', True) – getattr() ফাংশন ব্যবহার করে User-এর is_active অ্যাট্রিবিউট পড়ে। যদি অ্যাট্রিবিউট না থাকে (যেমন Custom User Model-এ is_active না থাকলে), তবে ডিফল্ট True ধরে নেওয়া হয়।

⚠️ গুরুত্বপূর্ণ:
যদি আপনার Custom User Model-এ is_active ফিল্ড না থাকে, তবে এই মেথড সবসময় True রিটার্ন করবে, ফলে নিষ্ক্রিয় করার সুযোগ থাকবে না। তাই Custom User Model-এ is_active ফিল্ড রাখা ভালো।

---

৩.৫ Permission-সম্পর্কিত মেথডসমূহ

৩.৫.১ _get_user_permissions() – সরাসরি Permission

```python
def _get_user_permissions(self, user_obj):
    return user_obj.user_permissions.all()
```

🔍 উদ্দেশ্য:
User-এর সরাসরি দেওয়া Permission-গুলোর QuerySet ফেরত দেওয়া।

ব্যাখ্যা:
user_permissions হলো ManyToManyField, যা Permission মডেলের সাথে সম্পর্কিত। .all() সব Permission ফেরত দেয়।

---

৩.৫.২ _get_group_permissions() – Group-এর Permission

```python
def _get_group_permissions(self, user_obj):
    return user_obj.get_group_permissions()
```

🔍 উদ্দেশ্য:
User-এর সব Group-এর Permission-গুলো ফেরত দেওয়া।

ব্যাখ্যা:
user_obj.get_group_permissions() মেথডটি PermissionsMixin-এ সংজ্ঞায়িত, যা সব Group-এর Permission সংগ্রহ করে।

---

৩.৫.৩ _get_permissions() – অভ্যন্তরীণ Permission সংগ্রহ

```python
def _get_permissions(self, user_obj, obj, from_name):
    if not user_obj.is_active:
        return set()
    if obj is not None:
        return set()
    if from_name == 'group':
        return self._get_group_permissions(user_obj)
    elif from_name == 'user':
        return self._get_user_permissions(user_obj)
    return set()
```

🔍 উদ্দেশ্য:
Permission সংগ্রহের অভ্যন্তরীণ পদ্ধতি। from_name নির্ধারণ করে Group থেকে নাকি সরাসরি User থেকে Permission নিতে হবে।

Line-by-Line বিশ্লেষণ:

· Line 1: def _get_permissions(self, user_obj, obj, from_name): – মেথড ডিফাইন।
· Line 2: if not user_obj.is_active: return set() – নিষ্ক্রিয় User-এর কোনো Permission নেই।
· Line 3: if obj is not None: return set() – এই Backend Object-Level Permission সমর্থন করে না, তাই Object দেওয়া থাকলে খালি সেট ফেরত দেয়।
· Line 4-5: if from_name == 'group': return self._get_group_permissions(user_obj) – যদি Group-এর Permission চাওয়া হয়, তবে Group Permission ফেরত দেয়।
· Line 6-7: elif from_name == 'user': return self._get_user_permissions(user_obj) – যদি User-এর Permission চাওয়া হয়, তবে User Permission ফেরত দেয়।
· Line 8: return set() – অন্যথায় খালি সেট।

---

৩.৫.৪ get_user_permissions() – Public মেথড

```python
def get_user_permissions(self, user_obj, obj=None):
    return self._get_permissions(user_obj, obj, 'user')
```

🔍 উদ্দেশ্য:
User-এর সরাসরি Permission-গুলোর সেট ফেরত দেওয়া (Public API)।

---

৩.৫.৫ get_group_permissions() – Public মেথড

```python
def get_group_permissions(self, user_obj, obj=None):
    return self._get_permissions(user_obj, obj, 'group')
```

🔍 উদ্দেশ্য:
User-এর Group-ভিত্তিক Permission-গুলোর সেট ফেরত দেওয়া (Public API)।

---

৩.৫.৬ get_all_permissions() – সব Permission

```python
def get_all_permissions(self, user_obj, obj=None):
    if user_obj.is_superuser:
        return set()
    if not user_obj.is_active:
        return set()
    if obj is not None:
        return set()
    return self._get_group_permissions(user_obj) | self._get_user_permissions(user_obj)
```

🔍 উদ্দেশ্য:
User-এর সব Permission (Group + User) একত্রে ফেরত দেওয়া।

Line-by-Line বিশ্লেষণ:

· Line 1: def get_all_permissions(self, user_obj, obj=None): – মেথড ডিফাইন।
· Line 2: if user_obj.is_superuser: return set() – সুপার ইউজারের সব Permission আছে, তাই খালি সেট ফেরত দেওয়া (কারণ সব Permission আছে বলে ধরে নেওয়া হয়)।
· Line 3: if not user_obj.is_active: return set() – নিষ্ক্রিয় User-এর কোনো Permission নেই।
· Line 4: if obj is not None: return set() – Object-Level Permission সমর্থন করে না।
· Line 5: return self._get_group_permissions(user_obj) | self._get_user_permissions(user_obj) – Group এবং User Permission-এর Union (যোগফল) ফেরত দেওয়া।

---

৩.৫.৭ has_perm() – নির্দিষ্ট Permission চেক

```python
def has_perm(self, user_obj, perm, obj=None):
    return _user_has_perm(user_obj, perm, obj)
```

🔍 উদ্দেশ্য:
User-এর নির্দিষ্ট Permission আছে কিনা চেক করা।

ব্যাখ্যা:
_user_has_perm() ফাংশনটি django.contrib.auth.models-এ সংজ্ঞায়িত। এটি User-এর সব Permission-এর মধ্যে perm খোঁজে। obj দেওয়া থাকলে Object-Level Permission চেক করে (যদি সমর্থিত হয়)।

---

৩.৫.৮ has_module_perms() – অ্যাপ Permission চেক

```python
def has_module_perms(self, user_obj, app_label):
    return _user_has_module_perms(user_obj, app_label)
```

🔍 উদ্দেশ্য:
নির্দিষ্ট অ্যাপে User-এর কোনো Permission আছে কিনা চেক করা।

ব্যাখ্যা:
_user_has_module_perms() ফাংশন চেক করে যে User-এর কোনো Permission-এর app_label অংশটি app_label-এর সাথে মেলে কিনা।

---

৪. একাধিক Authentication Backend ব্যবহার করা (Multiple Authentication Backends)

Django-তে আপনি AUTHENTICATION_BACKENDS সেটিংসে একাধিক Backend যোগ করতে পারেন। প্রতিটি Backend একটি পূর্ণাঙ্গ Python পাথ স্ট্রিং হিসেবে উল্লেখ করা হয়।

৪.১ Settings-এ কনফিগারেশন

```python
# settings.py
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',  # ডিফল্ট
    'myapp.backends.EmailBackend',                # ইমেইল দিয়ে লগইন
    'myapp.backends.LDAPBackend',                 # LDAP Authentication
]
```

৪.২ Priority (অগ্রাধিকার)

authenticate() ফাংশন এই তালিকার প্রথম থেকে শেষ পর্যন্ত Loop চালায়। যে Backend প্রথমে সফলভাবে User ফেরত দেবে, সেটি ব্যবহৃত হবে। অর্থাৎ, Priority হলো তালিকার ক্রম অনুযায়ী।

উদাহরণ:
যদি প্রথম Backend (ModelBackend) ব্যর্থ হয়, তবে দ্বিতীয় Backend (EmailBackend) চেষ্টা করে, এরপর তৃতীয় (LDAPBackend)।

৪.৩ একাধিক Backend-এর সাথে login()-এর Behaviour

যখন authenticate() কোনো Backend থেকে User ফেরত দেয়, তখন এটি User-এর backend অ্যাট্রিবিউটে সেই Backend-এর পাথ সংরক্ষণ করে (যেমন 'myapp.backends.EmailBackend')। login() ফাংশন এই পাথটি সেশনে সংরক্ষণ করে। পরবর্তী Request-এ get_user() সেই Backend-এর get_user() মেথড ব্যবহার করে User লোড করে।

---

৫. Custom Authentication Backend তৈরি করা – সম্পূর্ণ প্রক্রিয়া

এখন আমরা Step by Step দেখব কীভাবে একটি Custom Authentication Backend তৈরি করা যায়। উদাহরণস্বরূপ, আমরা একটি Backend তৈরি করব যা ইমেইল এবং পাসওয়ার্ড দিয়ে Authentication করবে (ডিফল্ট username-এর পরিবর্তে)।

৫.১ Custom Backend-এর কাঠামো

একটি Custom Backend তৈরি করতে হলে নিম্নলিখিত মেথডগুলো ইমপ্লিমেন্ট করতে হবে:

1. authenticate(self, request, **credentials): Credentials যাচাই করে User ফেরত দেয়।
2. get_user(self, user_id): User ID দিয়ে User Object ফেরত দেয়।
3. (ঐচ্ছিক) user_can_authenticate(self, user): User Active কিনা চেক করে।
4. (ঐচ্ছিক) Permission-সম্পর্কিত মেথড (যদি প্রয়োজন হয়)।

৫.২ EmailBackend – সম্পূর্ণ কোড

```python
# myapp/backends.py
from django.contrib.auth.backends import BaseBackend
from django.contrib.auth import get_user_model
from django.db.models import Q

User = get_user_model()

class EmailBackend(BaseBackend):
    """
    Authenticate users using email address and password.
    """
    
    def authenticate(self, request, username=None, password=None, **kwargs):
        # ইমেইল দিয়ে লগইন করাতে চাইলে username ফিল্ডে ইমেইল নেওয়া হবে
        email = username  # username প্যারামিটারটি ইমেইল হিসেবে ব্যবহার করা
        if email is None or password is None:
            return None
        
        try:
            # User খোঁজা যার email মেলে অথবা username মেলে (ইমেইল দিয়ে লগইনের জন্য)
            user = User.objects.get(Q(email=email) | Q(username=email))
        except User.DoesNotExist:
            # Timing Attack প্রতিরোধে ডামি Hash
            User().set_password(password)
            return None
        
        # পাসওয়ার্ড চেক করা
        if user.check_password(password) and self.user_can_authenticate(user):
            return user
        
        return None
    
    def get_user(self, user_id):
        try:
            return User.objects.get(pk=user_id)
        except User.DoesNotExist:
            return None
    
    def user_can_authenticate(self, user):
        """
        Reject users with is_active=False.
        """
        return getattr(user, 'is_active', True)
```

৫.৩ EmailBackend-এর Line-by-Line বিশ্লেষণ

───────────
Line 1: from django.contrib.auth.backends import BaseBackend
─────────────────────────────────────────────────────────────────
🔍 উদ্দেশ্য: BaseBackend ক্লাস ইম্পোর্ট করা, যা থেকে Inherit করতে হবে।

───────────
Line 2: from django.contrib.auth import get_user_model
──────────────────────────────────────────────────────────
🔍 উদ্দেশ্য: get_user_model() ফাংশন ইম্পোর্ট করা, যা settings.AUTH_USER_MODEL-এর রেফারেন্স দেয়।

───────────
Line 3: from django.db.models import Q
───────────────────────────────────────────
🔍 উদ্দেশ্য: Q অবজেক্ট ইম্পোর্ট করা, যা জটিল SQL Query তৈরি করতে সাহায্য করে (এখানে OR অপারেটরের জন্য)।

───────────
Line 4: User = get_user_model()
─────────────────────────────────────
🔍 উদ্দেশ্য: বর্তমান User মডেলটি User ভেরিয়েবলে সংরক্ষণ করা।

───────────
Line 5: class EmailBackend(BaseBackend):
─────────────────────────────────────────────
🔍 উদ্দেশ্য: BaseBackend থেকে Inherit করে EmailBackend ক্লাস তৈরি করা।

───────────
Line 6: def authenticate(self, request, username=None, password=None, **kwargs):
─────────────────────────────────────────────────────────────────────────────────────
🔍 উদ্দেশ্য: authenticate() মেথড ডিফাইন করা।

───────────
Line 7: email = username
─────────────────────────────
🔍 উদ্দেশ্য: username প্যারামিটারটিকে ইমেইল হিসেবে ব্যবহার করা (কারণ আমরা ইমেইল দিয়ে লগইন করাতে চাই)।

───────────
Line 8: if email is None or password is None: return None
─────────────────────────────────────────────────────────────────
🔍 উদ্দেশ্য: যদি ইমেইল বা পাসওয়ার্ড না দেওয়া থাকে, তবে None ফেরত দেওয়া।

───────────
Line 9: try:
──────────────────
🔍 উদ্দেশ্য: Exception Handling শুরু করা।

───────────
Line 10: user = User.objects.get(Q(email=email) | Q(username=email))
──────────────────────────────────────────────────────────────────────────
🔍 উদ্দেশ্য: যে User-এর ইমেইল অথবা ইউজারনাম প্রদত্ত ইমেইলের সাথে মেলে, তাকে খোঁজা। এটি নমনীয়তা দেয়—যদি কেউ ইউজারনাম দিয়ে লগইন করতে চায়, তাও কাজ করবে।

ব্যাখ্যা:

· Q(email=email) – ইমেইল মেলে।
· Q(username=email) – ইউজারনাম মেলে।
· | অপারেটর হলো OR, অর্থাৎ দুটির যেকোনো একটি মেললেই হবে।

───────────
Line 11: except User.DoesNotExist:
────────────────────────────────────────
🔍 উদ্দেশ্য: যদি User না পাওয়া যায়।

───────────
Line 12: User().set_password(password)
─────────────────────────────────────────────
🔍 উদ্দেশ্য: Timing Attack প্রতিরোধে ডামি Hash Operation।

───────────
Line 13: return None
─────────────────────────
🔍 উদ্দেশ্য: User না পাওয়ায় None ফেরত দেওয়া।

───────────
Line 14: if user.check_password(password) and self.user_can_authenticate(user):
────────────────────────────────────────────────────────────────────────────────────
🔍 উদ্দেশ্য: পাসওয়ার্ড এবং Active Status চেক।

───────────
Line 15: return user
──────────────────────────
🔍 উদ্দেশ্য: সফল হলে User ফেরত দেওয়া।

───────────
Line 16: return None
─────────────────────────
🔍 উদ্দেশ্য: ব্যর্থ হলে None ফেরত দেওয়া।

───────────
Line 17: def get_user(self, user_id):
───────────────────────────────────────────
🔍 উদ্দেশ্য: get_user() মেথড ডিফাইন করা।

───────────
Line 18: try: return User.objects.get(pk=user_id)
─────────────────────────────────────────────────────
🔍 উদ্দেশ্য: Primary Key দিয়ে User খোঁজা।

───────────
Line 19: except User.DoesNotExist: return None
─────────────────────────────────────────────────────
🔍 উদ্দেশ্য: User না পেলে None ফেরত দেওয়া।

───────────
Line 20: def user_can_authenticate(self, user):
─────────────────────────────────────────────────────
🔍 উদ্দেশ্য: Active Status চেক করার মেথড।

───────────
Line 21: return getattr(user, 'is_active', True)
───────────────────────────────────────────────────────
🔍 উদ্দেশ্য: is_active ফিল্ড পড়া, না থাকলে True ধরে নেওয়া।

---

৬. Settings-এ Custom Backend যোগ করা

```python
# settings.py
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',  # ডিফল্ট রাখা ভালো (পতন)
    'myapp.backends.EmailBackend',                # ইমেইল Backend
]
```

ব্যাখ্যা:

· প্রথমে ModelBackend রাখা হয়েছে, যা username/password দিয়ে Authentication করে।
· দ্বিতীয়তে EmailBackend রাখা হয়েছে, যা ইমেইল/password দিয়ে Authentication করে।
· authenticate() প্রথমে ModelBackend চেষ্টা করবে, ব্যর্থ হলে EmailBackend চেষ্টা করবে।

---

৭. LDAP Backend Integration (Third-party)

Django-তে LDAP Authentication যোগ করার জন্য django-auth-ldap প্যাকেজ ব্যবহার করা হয়।

ধাপ ১: প্যাকেজ ইনস্টল করা:

```bash
pip install django-auth-ldap
```

ধাপ ২: Settings-এ কনফিগারেশন:

```python
import ldap
from django_auth_ldap.config import LDAPSearch, GroupOfNamesType

AUTHENTICATION_BACKENDS = [
    'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',
]

LDAP_AUTH_URL = 'ldap://ldap.example.com'
LDAP_AUTH_BIND_DN = "cn=admin,dc=example,dc=com"
LDAP_AUTH_BIND_PASSWORD = "password"
LDAP_AUTH_USER_SEARCH = LDAPSearch(
    "ou=users,dc=example,dc=com",
    ldap.SCOPE_SUBTREE,
    "(uid=%(user)s)"
)
```

ব্যাখ্যা:

· LDAPBackend authenticate() মেথডে LDAP সার্ভারে User খোঁজে এবং পাসওয়ার্ড যাচাই করে।
· যদি LDAP-এ User পাওয়া যায় এবং পাসওয়ার্ড সঠিক হয়, তবে Django ডাটাবেসে User তৈরি করে (যদি না থাকে) এবং User Object ফেরত দেয়।

---

৮. OAuth2 Backend Integration (Example: Google Login)

Django-তে OAuth2 যোগ করার জন্য django-allauth বা social-auth-app-django ব্যবহার করা হয়।

Settings-এ কনফিগারেশন (django-allauth):

```python
INSTALLED_APPS = [
    'django.contrib.sites',
    'allauth',
    'allauth.account',
    'allauth.socialaccount',
    'allauth.socialaccount.providers.google',
]

AUTHENTICATION_BACKENDS = [
    'allauth.account.auth_backends.AuthenticationBackend',
    'django.contrib.auth.backends.ModelBackend',
]

SOCIALACCOUNT_PROVIDERS = {
    'google': {
        'APP': {
            'client_id': 'your-client-id',
            'secret': 'your-secret',
        }
    }
}
```

ব্যাখ্যা:

· AuthenticationBackend OAuth2 Provider থেকে User তথ্য নিয়ে Django User তৈরি/আপডেট করে।
· এটি authenticate() মেথডে Social Token যাচাই করে।

---

৯. Authentication Backend-এর Security Considerations

১. Timing Attack প্রতিরোধ: ModelBackend-এ User না পেলেও set_password() চালানো হয়, যা সময়ের পার্থক্য দূর করে। আপনার Custom Backend-এও এটি অনুসরণ করুন।
২. Brute Force প্রতিরোধ: Authentication Backend-এ Rate Limiting যোগ করুন (যেমন django-ratelimit)।
三是 Password Hashing: সবসময় Django-র make_password() এবং check_password() ব্যবহার করুন, কখনো নিজের Hash Algorithm ব্যবহার করবেন না।
四是 Active Status চেক: সব Backend-এ user_can_authenticate() চেক করুন যেন নিষ্ক্রিয় User-কে লগইন করতে না দেয়।
五是 HTTPS: Production-এ সবসময় HTTPS ব্যবহার করুন, যাতে Credentials Encrypted থাকে।

---

১০. Skillion Project-এ Custom Backend-এর বাস্তবায়ন (Skillion Implementation)

Skillion Project-এ আমরা একটি Custom Backend তৈরি করেছি যা ইমেইল অথবা ইউজারনেম দিয়ে লগইন সমর্থন করে এবং User Type-ভিত্তিক Authorization চেক সহজ করে।

১০.১ Skillion/core/backends.py – সম্পূর্ণ কোড

```python
# Skillion/core/backends.py
from django.contrib.auth.backends import ModelBackend
from django.contrib.auth import get_user_model
from django.db.models import Q

User = get_user_model()

class EmailOrUsernameBackend(ModelBackend):
    """
    Authenticate users using either email or username with password.
    """
    
    def authenticate(self, request, username=None, password=None, **kwargs):
        if username is None or password is None:
            return None
        
        # User খোঁজা যার username অথবা email প্রদত্ত username এর সাথে মেলে
        try:
            user = User.objects.get(Q(username=username) | Q(email=username))
        except User.DoesNotExist:
            # Timing Attack প্রতিরোধ
            User().set_password(password)
            return None
        
        # পাসওয়ার্ড এবং Active Status চেক
        if user.check_password(password) and self.user_can_authenticate(user):
            return user
        
        return None
    
    def get_user(self, user_id):
        try:
            return User.objects.get(pk=user_id)
        except User.DoesNotExist:
            return None
    
    def user_can_authenticate(self, user):
        return getattr(user, 'is_active', True) and getattr(user, 'is_email_verified', True)
```

১০.২ Skillion/settings.py – কনফিগারেশন

```python
# Skillion/settings.py
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',  # ডিফল্ট (পতন)
    'core.backends.EmailOrUsernameBackend',      # ইমেইল/ইউজারনেম Backend
]

AUTH_USER_MODEL = 'core.User'
```

১০.৩ Skillion-এ Backend ব্যবহারের সুবিধা

১. নমনীয়তা: User-রা ইমেইল অথবা ইউজারনেম উভয় দিয়েই লগইন করতে পারে।
২. নিরাপত্তা: is_email_verified চেক করা হয়, যাতে অ-ভেরিফাইড User লগইন করতে না পারে।
三是 স্কেলেবিলিটি: ভবিষ্যতে LDAP বা OAuth Backend যোগ করলেও সহজেই করা যায়।

---

───────────
📝 সারাংশ (Summary) – প্রথম অংশ
─────────────────────

১. Authentication Backend হলো Django-র একটি কম্পোনেন্ট যা Credentials যাচাই করে User Object ফেরত দেয়।
২. ডিফল্ট ModelBackend username/password ব্যবহার করে Authentication করে এবং authenticate(), get_user() মেথড ইমপ্লিমেন্ট করে।
三是 ModelBackend-এর Source Code-এ Timing Attack প্রতিরোধের জন্য User না পেলেও ডামি Hash চালানো হয়।
四是 একাধিক Backend AUTHENTICATION_BACKENDS সেটিংসে যোগ করা যায় এবং Priority তালিকার ক্রম অনুযায়ী হয়।
五是 Custom Backend তৈরি করতে BaseBackend থেকে Inherit করে authenticate() এবং get_user() ইমপ্লিমেন্ট করতে হয়।
六是 Skillion Project-এ EmailOrUsernameBackend তৈরি করা হয়েছে, যা ইমেইল অথবা ইউজারনাম দিয়ে লগইন সমর্থন করে।

⚠️ সাধারণ ভুল (Common Mistakes) – প্রথম অংশ
───────────────────────────────────────────────

১. ❌ Custom Backend-এ Timing Attack প্রতিরোধে ডামি Hash না চালানো।
২. ❌ get_user() মেথড না ইমপ্লিমেন্ট করা (যার ফলে সেশন থেকে User লোড করা যাবে না)।
三是 ❌ AUTHENTICATION_BACKENDS-এ ভুল পাথ দেওয়া (যার ফলে Backend লোড হয় না)।
四是 ❌ একাধিক Backend-এ Priority বুঝতে না পারা (যার ফলে ভুল Backend প্রথমে চেষ্টা করে)।
五是 ❌ user_can_authenticate()-এ is_active চেক না করা (যার ফলে নিষ্ক্রিয় User-ও লগইন করতে পারে)।

💡 পেশাদার টিপস (Professional Tips) – প্রথম অংশ
─────────────────────────────────────────────────

১. ডিফল্ট ModelBackend রাখুন: AUTHENTICATION_BACKENDS-এ শেষে ModelBackend রাখুন, যাতে অন্য Backend ব্যর্থ হলে পতন হিসেবে কাজ করে।
二是 Timing Attack প্রতিরোধ: সব Custom Backend-এ User না পেলেও ডামি Hash চালান।
三是 Logging: Authentication Attempt-এর Log রাখুন (সফল ও ব্যর্থ উভয়), যাতে Security Audit করা যায়।
四是 Rate Limiting: Login Attempt-এ Rate Limit প্রয়োগ করুন (যেমন django-ratelimit)।
五是 Testing: Custom Backend-এর Unit Test লিখুন, যাতে সব Scenario কভার হয়।

---

এখানে অধ্যায় ১২৩-এর প্রথম বড় অংশ শেষ হলো। আমি এখনও বাকি অংশ লিখিনি, যেখানে থাকবে:

· BaseBackend-এর সম্পূর্ণ বিশ্লেষণ
· Permission-সম্পর্কিত মেথডগুলোর আরও বিস্তারিত (Object-Level Permission-এর সাথে Integration)
· Third-party Backend-এর বিস্তারিত (LDAP, OAuth, JWT)
· Authentication Backend-এর Performance Optimization
· আরও Real-World উদাহরণ এবং Skillion Project-এর বাকি অংশ
· অনুশীলনী (123.1, 123.2, ইত্যাদি)

আপনি "Continue" বললে আমি বাকি অংশ লিখব।



আপনার "Continue"-এর অর্থ আমি বুঝতে পেরেছি। এখন আমি অধ্যায় ১২৩-এর বাকি অংশ লিখছি, যা আগের অংশের চেয়েও বেশি বিস্তারিত হবে। এখানে আমি BaseBackend-এর সম্পূর্ণ বিশ্লেষণ, Permission-সম্পর্কিত মেথডগুলোর আরও বিস্তারিত, Object-Level Permission-এর সাথে Integration, Third-party Backend (LDAP, OAuth, JWT)-এর বিস্তারিত, Authentication Backend-এর Performance Optimization, Real-World উদাহরণ, Skillion Project-এর বাকি অংশ, এবং অনুশীলনী (123.1, 123.2, ইত্যাদি) কভার করব। কোনোকিছু সংক্ষিপ্ত বা স্কিপ করব না।

---

১১. BaseBackend – সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)

BaseBackend হলো Django-র Authentication Backend-এর জন্য বেস ক্লাস, যা django.contrib.auth.backends-এ অবস্থিত। এটি একটি অ্যাবস্ট্রাক্ট বেস ক্লাস যা authenticate() এবং get_user() মেথড ডিফাইন করে, কিন্তু সেগুলো ইমপ্লিমেন্ট করে না—Subclass-গুলোকে ইমপ্লিমেন্ট করতে হয়।

১১.১ BaseBackend-এর সম্পূর্ণ Source Code

```python
# django/contrib/auth/backends.py

class BaseBackend:
    """
    The base backend class that all authentication backends should subclass.
    """

    def authenticate(self, request, **credentials):
        """
        Authenticate a user. Return a user object if credentials are valid.
        """
        raise NotImplementedError('subclasses must implement authenticate()')

    def get_user(self, user_id):
        """
        Return a user instance for the given user_id, or None if not found.
        """
        raise NotImplementedError('subclasses must implement get_user()')

    def user_can_authenticate(self, user):
        """
        Reject users with is_active=False. Custom user models that don't have
        that attribute are allowed.
        """
        return getattr(user, 'is_active', True)
```

এখন এই Source Code-এর প্রতিটি লাইন এবং প্রতিটি ওয়ার্ড আলাদাভাবে বিশ্লেষণ করছি।

───────────
Line 1: class BaseBackend:
────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
BaseBackend নামে একটি ক্লাস ডিফাইন করা, যা অন্যান্য Authentication Backend-গুলোর জন্য বেস ক্লাস হিসেবে কাজ করবে।

⚙️ এই লাইন কী করে (What this line does):
এটি একটি Python ক্লাস তৈরি করে, যা থেকে অন্যান্য Backend (যেমন ModelBackend) Inherit করবে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
প্রতিটি Backend-কে নিজেদের মতো করে authenticate() এবং get_user() ইমপ্লিমেন্ট করতে হতো, কিন্তু কোনো সাধারণ বেস ক্লাস না থাকায় কোড ডুপ্লিকেশন হতো।

🧠 Django Internal Behaviour:
Django এই ক্লাসটি ব্যবহার করে সব Backend-এর জন্য একটি সাধারণ ইন্টারফেস নির্ধারণ করে।

🐍 Python Internal Behaviour:
class কীওয়ার্ড দিয়ে ক্লাস ডিফাইন করা হয়। এটি object থেকে Inherit করে (Python 3-তে ডিফল্ট)।

───────────
Line 2: """ (Docstring)
─────────────────────────────

🔍 উদ্দেশ্য:
ক্লাসের ডকুমেন্টেশন, যা বলে যে সব Authentication Backend-কে এই ক্লাস থেকে Subclass করতে হবে।

───────────
Line 3: def authenticate(self, request, **credentials):
──────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
authenticate() মেথড ডিফাইন করা, যা Subclass-গুলোকে ইমপ্লিমেন্ট করতে হবে।

⚙️ কী করে:
এটি একটি মেথড ডিফাইন করে, যা NotImplementedError ছুড়ে, যাতে Subclass-গুলো ইমপ্লিমেন্ট করতে বাধ্য হয়।

Word-by-Word বিশ্লেষণ:

· def: Python-এ মেথড ডিফাইন করার কীওয়ার্ড।
· authenticate: মেথডের নাম, যা Credentials যাচাই করবে।
· self: Instance-এর রেফারেন্স।
· request: HTTP Request Object (ঐচ্ছিক)।
· **credentials: যেকোনো সংখ্যক Keyword Argument (যেমন username, password)।

───────────
Line 4: raise NotImplementedError('subclasses must implement authenticate()')
───────────────────────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Subclass-গুলোকে বাধ্য করা যে তারা এই মেথড ইমপ্লিমেন্ট করবে। যদি কোনো Subclass এই মেথড ওভাররাইড না করে, তবে এই মেথড কল করলে Exception ছোড়ে।

⚠️ না থাকলে:
Subclass-গুলো ইমপ্লিমেন্ট না করলেও কোনো Error হতো না, কিন্তু Runtime-এ সমস্যা হতো।

───────────
Line 5: def get_user(self, user_id):
───────────────────────────────────────────

🔍 উদ্দেশ্য:
get_user() মেথড ডিফাইন করা, যা Subclass-গুলোকে ইমপ্লিমেন্ট করতে হবে।

⚙️ কী করে:
User ID দিয়ে User Object ফেরত দেয়, অথবা না পেলে None ফেরত দেয়।

───────────
Line 6: raise NotImplementedError('subclasses must implement get_user()')
───────────────────────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য:
Subclass-গুলোকে বাধ্য করা যে তারা এই মেথড ইমপ্লিমেন্ট করবে।

───────────
Line 7: def user_can_authenticate(self, user):
───────────────────────────────────────────────────

🔍 উদ্দেশ্য:
User Active কিনা চেক করার জন্য একটি ডিফল্ট মেথড সরবরাহ করা। Subclass-গুলো চাইলে এটি ওভাররাইড করতে পারে।

⚙️ কী করে:
getattr(user, 'is_active', True) ব্যবহার করে is_active ফিল্ড চেক করে। যদি ফিল্ড না থাকে, তবে ডিফল্ট True ধরে নেওয়া হয়।

🧠 Django Internal Behaviour:
ModelBackend এই মেথডটি ব্যবহার করে Active Status চেক করে।

---

১২. Permission-সম্পর্কিত মেথডগুলোর আরও বিস্তারিত (Object-Level Permission সহ)

Django-র ডিফল্ট ModelBackend শুধু Model-Level Permission সমর্থন করে (যেমন blog.add_post)। কিন্তু আপনি চাইলে Object-Level Permission-ও যোগ করতে পারেন (যেমন change_post শুধুমাত্র সেই Post-এর জন্য যার Author User)। এর জন্য Third-party প্যাকেজ যেমন django-guardian ব্যবহার করতে হয়, অথবা Custom Backend-এ নিজে ইমপ্লিমেন্ট করতে হয়।

১২.১ Object-Level Permission-এর জন্য Custom Backend

```python
# myapp/backends.py
from django.contrib.auth.backends import BaseBackend
from django.contrib.auth import get_user_model
from myapp.models import Post

User = get_user_model()

class ObjectPermissionBackend(BaseBackend):
    """
    Custom backend that supports object-level permissions.
    """
    
    def authenticate(self, request, username=None, password=None, **kwargs):
        # Normal authentication logic
        try:
            user = User.objects.get(username=username)
        except User.DoesNotExist:
            return None
        if user.check_password(password) and self.user_can_authenticate(user):
            return user
        return None
    
    def get_user(self, user_id):
        try:
            return User.objects.get(pk=user_id)
        except User.DoesNotExist:
            return None
    
    def has_perm(self, user_obj, perm, obj=None):
        if user_obj.is_superuser:
            return True
        if not user_obj.is_active:
            return False
        
        # Model-Level Permission চেক
        if obj is None:
            return user_obj.has_perm(perm)
        
        # Object-Level Permission চেক (Custom Logic)
        if perm == 'change_post' and isinstance(obj, Post):
            return obj.author == user_obj  # শুধু Author-ই পরিবর্তন করতে পারে
        if perm == 'delete_post' and isinstance(obj, Post):
            return obj.author == user_obj  # শুধু Author-ই ডিলিট করতে পারে
        
        return False
```

Line-by-Line বিশ্লেষণ:

· Line 1-2: প্রয়োজনীয় ইম্পোর্ট।
· Line 3: User = get_user_model() – বর্তমান User মডেল।
· Line 4: from myapp.models import Post – Post মডেল ইম্পোর্ট (যার ওপর Object-Level Permission দিতে চাই)।
· Line 5: class ObjectPermissionBackend(BaseBackend): – Custom Backend তৈরি।
· Line 6-11: authenticate() মেথড – সাধারণ Authentication (username/password)।
· Line 12-16: get_user() মেথড – User ID দিয়ে User খোঁজা।
· Line 17: def has_perm(self, user_obj, perm, obj=None): – Permission চেক করার মেথড।
· Line 18-19: if user_obj.is_superuser: return True – সুপার ইউজারের সব Permission আছে।
· Line 20-21: if not user_obj.is_active: return False – নিষ্ক্রিয় User-এর কোনো Permission নেই।
· Line 23-24: if obj is None: return user_obj.has_perm(perm) – যদি কোনো Object না দেওয়া থাকে, তবে Model-Level Permission চেক।
· Line 26-30: Object-Level Permission Logic – যদি perm == 'change_post' এবং Object টি Post হয়, তবে চেক করা হয় যে User-ই Object-এর Author কিনা।

ব্যবহার:

```python
# View-তে
user = request.user
post = Post.objects.get(id=1)
if user.has_perm('change_post', post):  # Object-Level Permission চেক
    # Post পরিবর্তন করতে পারে
```

---

১৩. Third-party Authentication Backend-এর বিস্তারিত (LDAP, OAuth, JWT)

১৩.১ LDAP Backend (django-auth-ldap) – সম্পূর্ণ কনফিগারেশন

```python
# settings.py
import ldap
from django_auth_ldap.config import LDAPSearch, GroupOfNamesType

AUTHENTICATION_BACKENDS = [
    'django_auth_ldap.backend.LDAPBackend',
    'django.contrib.auth.backends.ModelBackend',  # পতন হিসেবে
]

# LDAP Configuration
LDAP_AUTH_URL = 'ldap://ldap.example.com:389'
LDAP_AUTH_USE_TLS = True  # SSL/TLS ব্যবহার করলে
LDAP_AUTH_BIND_DN = "cn=admin,dc=example,dc=com"
LDAP_AUTH_BIND_PASSWORD = "secure_password"

# User Search Configuration
LDAP_AUTH_USER_SEARCH = LDAPSearch(
    "ou=users,dc=example,dc=com",
    ldap.SCOPE_SUBTREE,
    "(uid=%(user)s)"
)

# User Attributes Mapping (LDAP থেকে Django User Model-এ ম্যাপিং)
LDAP_AUTH_USER_ATTR_MAP = {
    "first_name": "givenName",
    "last_name": "sn",
    "email": "mail"
}

# User Flags Mapping
LDAP_AUTH_USER_FLAGS_BY_GROUP = {
    "is_active": "cn=active,ou=groups,dc=example,dc=com",
    "is_staff": "cn=staff,ou=groups,dc=example,dc=com",
    "is_superuser": "cn=superuser,ou=groups,dc=example,dc=com"
}
```

কীভাবে কাজ করে:

1. LDAPBackend.authenticate() কল হয়।
2. এটি LDAP সার্ভারে Bind করে (প্রদত্ত credentials ব্যবহার করে)।
3. যদি Bind সফল হয়, তবে LDAP_AUTH_USER_SEARCH ব্যবহার করে User-এর DN (Distinguished Name) খোঁজে।
4. LDAP থেকে User Attributes পড়ে (first_name, last_name, email ইত্যাদি)।
5. Django ডাটাবেসে User খোঁজে (username দ্বারা)। যদি না পাওয়া যায়, তবে নতুন User তৈরি করে।
6. LDAP_AUTH_USER_ATTR_MAP অনুযায়ী User-এর ফিল্ড আপডেট করে।
7. LDAP_AUTH_USER_FLAGS_BY_GROUP অনুযায়ী Group Membership চেক করে is_active, is_staff, is_superuser সেট করে।
8. User Object ফেরত দেয়।

---

১৩.২ OAuth2 Backend (Google Login) – django-allauth ব্যবহার

```python
# settings.py
INSTALLED_APPS = [
    # ...
    'django.contrib.sites',
    'allauth',
    'allauth.account',
    'allauth.socialaccount',
    'allauth.socialaccount.providers.google',
]

AUTHENTICATION_BACKENDS = [
    'allauth.account.auth_backends.AuthenticationBackend',
    'django.contrib.auth.backends.ModelBackend',
]

SITE_ID = 1

SOCIALACCOUNT_PROVIDERS = {
    'google': {
        'APP': {
            'client_id': 'your-google-client-id',
            'secret': 'your-google-secret',
            'key': ''
        },
        'SCOPE': [
            'profile',
            'email',
        ],
        'AUTH_PARAMS': {
            'access_type': 'online',
        }
    }
}

LOGIN_REDIRECT_URL = '/'
SOCIALACCOUNT_LOGIN_ON_GET = True
```

কীভাবে কাজ করে:

1. User "Login with Google" বাটনে ক্লিক করে।
2. allauth User-কে Google-এর OAuth2 Authorization Endpoint-এ Redirect করে।
3. User Google-এ লগইন করে Permission দেয়।
4. Google Authorization Code পাঠায়, যা allauth Access Token-এ রূপান্তর করে।
5. AuthenticationBackend.authenticate() কল হয়, যা Google-এর API থেকে User তথ্য (ইমেইল, নাম) নেয়।
6. Django ডাটাবেসে User খোঁজে (ইমেইল দ্বারা)। যদি না পাওয়া যায়, তবে নতুন User তৈরি করে।
7. User Object ফেরত দেয় এবং লগইন করিয়ে দেয়।

---

১৩.৩ JWT Authentication Backend (Django REST Framework-এর জন্য)

```python
# myapp/backends.py
from django.contrib.auth.backends import BaseBackend
from django.contrib.auth import get_user_model
from rest_framework_simplejwt.tokens import AccessToken
from rest_framework_simplejwt.exceptions import InvalidToken, TokenError

User = get_user_model()

class JWTAuthenticationBackend(BaseBackend):
    """
    Custom backend that authenticates users using JWT tokens.
    """
    
    def authenticate(self, request, **credentials):
        # JWT Token Header থেকে নেওয়া
        auth_header = request.headers.get('Authorization')
        if not auth_header or not auth_header.startswith('Bearer '):
            return None
        
        token = auth_header.split(' ')[1]
        try:
            access_token = AccessToken(token)
            user_id = access_token.payload.get('user_id')
            user = User.objects.get(pk=user_id)
            if self.user_can_authenticate(user):
                return user
        except (InvalidToken, TokenError, User.DoesNotExist):
            return None
        
        return None
    
    def get_user(self, user_id):
        try:
            return User.objects.get(pk=user_id)
        except User.DoesNotExist:
            return None
```

Settings-এ যোগ করা:

```python
AUTHENTICATION_BACKENDS = [
    'myapp.backends.JWTAuthenticationBackend',
    'django.contrib.auth.backends.ModelBackend',
]
```

কীভাবে কাজ করে:

1. Request-এর Authorization Header থেকে Bearer Token পড়ে।
2. AccessToken(token) ব্যবহার করে Token Validate করে এবং Payload থেকে user_id বের করে।
3. সেই user_id ব্যবহার করে User খোঁজে এবং ফেরত দেয়।

---

১৪. Authentication Backend-এর Performance Optimization

১. Caching User Permissions:
Permission চেক প্রতিটি Request-এ ডাটাবেস Query করতে পারে। Caching ব্যবহার করে Performance বাড়ানো যায়।

```python
from django.core.cache import cache

class CachedModelBackend(ModelBackend):
    def get_all_permissions(self, user_obj, obj=None):
        cache_key = f'user_perms_{user_obj.pk}'
        perms = cache.get(cache_key)
        if perms is None:
            perms = super().get_all_permissions(user_obj, obj)
            cache.set(cache_key, perms, 3600)  # 1 hour
        return perms
```

২. select_related() এবং prefetch_related() ব্যবহার:
যখন User-এর সাথে সম্পর্কিত মডেল (যেমন Group, Permission) লোড করতে হয়, তখন QuerySet-এ select_related() বা prefetch_related() ব্যবহার করুন।

```python
# Bad: প্রতিটি User-এর জন্য আলাদা Query
users = User.objects.all()
for user in users:
    perms = user.get_all_permissions()  # প্রতিবার Query

# Good: একবারে সব Permission লোড করা
users = User.objects.prefetch_related('groups__permissions', 'user_permissions').all()
for user in users:
    perms = user.get_all_permissions()  # আর Query হয় না
```

৩. Database Index:
username, email ইত্যাদি ফিল্ডে Index থাকে (যেহেতু unique=True)। কিন্তু আপনি যদি অন্য ফিল্ড দিয়ে সার্চ করেন, তবে db_index=True যোগ করুন।

---

১৫. Skillion Project-এ Authentication Backend-এর সম্পূর্ণ বাস্তবায়ন (সম্পূর্ণ অংশ)

Skillion Project-এ আমরা EmailOrUsernameBackend তৈরি করেছি, যা ইমেইল অথবা ইউজারনাম দিয়ে লগইন সমর্থন করে। এছাড়াও আমরা ModelBackend-কে পতন হিসেবে রেখেছি। নিচে সম্পূর্ণ কনফিগারেশন এবং ব্যবহার দেখানো হলো।

১৫.১ Skillion/core/backends.py – সম্পূর্ণ কোড (আপডেটেড)

```python
# Skillion/core/backends.py
from django.contrib.auth.backends import ModelBackend
from django.contrib.auth import get_user_model
from django.db.models import Q
from django.core.cache import cache

User = get_user_model()

class EmailOrUsernameBackend(ModelBackend):
    """
    Authenticate users using either email or username with password.
    Supports caching for better performance.
    """
    
    def authenticate(self, request, username=None, password=None, **kwargs):
        if username is None or password is None:
            return None
        
        # User খোঁজা যার username অথবা email প্রদত্ত username এর সাথে মেলে
        try:
            user = User.objects.get(Q(username=username) | Q(email=username))
        except User.DoesNotExist:
            # Timing Attack প্রতিরোধ
            User().set_password(password)
            return None
        
        # পাসওয়ার্ড এবং Active Status চেক
        if user.check_password(password) and self.user_can_authenticate(user):
            return user
        
        return None
    
    def get_user(self, user_id):
        try:
            return User.objects.get(pk=user_id)
        except User.DoesNotExist:
            return None
    
    def user_can_authenticate(self, user):
        return getattr(user, 'is_active', True) and getattr(user, 'is_email_verified', True)
    
    def get_all_permissions(self, user_obj, obj=None):
        # Caching for performance
        cache_key = f'user_all_perms_{user_obj.pk}'
        perms = cache.get(cache_key)
        if perms is None:
            perms = super().get_all_permissions(user_obj, obj)
            cache.set(cache_key, perms, 3600)  # 1 hour cache
        return perms
    
    def has_perm(self, user_obj, perm, obj=None):
        # Object-Level Permission Support for Skillion
        if user_obj.is_superuser:
            return True
        if not user_obj.is_active:
            return False
        
        # Check if user has permission (Model-Level)
        if obj is None:
            return super().has_perm(user_obj, perm, obj)
        
        # Object-Level Permission Logic
        from core.models import Course, Enrollment
        
        if perm == 'change_course' and isinstance(obj, Course):
            return obj.teacher == user_obj  # শুধু Teacher-ই Course পরিবর্তন করতে পারে
        
        if perm == 'view_course' and isinstance(obj, Course):
            # Student দেখতে পারে যদি Enrollment থাকে
            return Enrollment.objects.filter(student=user_obj, course=obj).exists()
        
        return False
```

১৫.২ Skillion/settings.py – কনফিগারেশন

```python
# Skillion/settings.py
AUTHENTICATION_BACKENDS = [
    'django.contrib.auth.backends.ModelBackend',  # ডিফল্ট (পতন)
    'core.backends.EmailOrUsernameBackend',      # ইমেইল/ইউজারনাম Backend
]

AUTH_USER_MODEL = 'core.User'

# Cache Configuration (for permission caching)
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.locmem.LocMemCache',
        'LOCATION': 'unique-snowflake',
    }
}
```

১৫.৩ Skillion-এ Object-Level Permission ব্যবহারের উদাহরণ

```python
# Skillion/core/views.py
from django.shortcuts import get_object_or_404
from django.contrib.auth.decorators import login_required
from .models import Course

@login_required
def edit_course(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    
    # Object-Level Permission চেক
    if not request.user.has_perm('change_course', course):
        # Permission denied
        return render(request, '403.html', status=403)
    
    # Course এডিট করার কোড
    return render(request, 'edit_course.html', {'course': course})
```

---

১৬. Authentication Backend-এর Common Mistakes এবং সমাধান

১৬.১ authenticate()-এ request প্যারামিটার ভুলে যাওয়া

ভুল:

```python
def authenticate(self, username=None, password=None, **kwargs):  # request বাদ
    # ...
```

সমাধান:

```python
def authenticate(self, request, username=None, password=None, **kwargs):  # request যোগ
    # ...
```

১৬.২ Timing Attack প্রতিরোধ না করা

ভুল:

```python
try:
    user = User.objects.get(username=username)
except User.DoesNotExist:
    return None  # সরাসরি None ফেরত (Timing Vulnerability)
```

সমাধান:

```python
try:
    user = User.objects.get(username=username)
except User.DoesNotExist:
    User().set_password(password)  # ডামি Hash
    return None
```

১৬.৩ get_user()-এ user_can_authenticate() চেক না করা

ভুল:

```python
def get_user(self, user_id):
    try:
        return User.objects.get(pk=user_id)
    except User.DoesNotExist:
        return None
```

সমাধান:

```python
def get_user(self, user_id):
    try:
        user = User.objects.get(pk=user_id)
        return user if self.user_can_authenticate(user) else None
    except User.DoesNotExist:
        return None
```

১৬.৪ একাধিক Backend-এ user.backend সেট না করা

ভুল: Custom Backend-এ authenticate() সফল হলে user.backend সেট না করা।

সমাধান: Django স্বয়ংক্রিয়ভাবে authenticate() ফাংশন user.backend সেট করে দেয়। কিন্তু আপনি যদি নিজে authenticate() মেথড ইমপ্লিমেন্ট করেন, তাহলে নিশ্চিত করুন যে login() কল করার আগে user.backend সেট আছে (Django এটি করে)।

---

১৭. Authentication Backend-এর Best Practices (Skillion Project অনুযায়ী)

১. পতন হিসেবে ModelBackend রাখুন: AUTHENTICATION_BACKENDS-এ শেষে ModelBackend রাখুন, যাতে অন্য Backend ব্যর্থ হলে ডিফল্ট username/password Authentication কাজ করে।
二是 Timing Attack প্রতিরোধ: সব Custom Backend-এ User না পেলেও ডামি Hash চালান।
三是 Caching: Permission চেক Caching করুন, বিশেষ করে যদি User সংখ্যা বেশি হয়।
四是 Logging: Authentication Attempt-এর Log রাখুন (সফল ও ব্যর্থ উভয়), যাতে Security Audit করা যায়।
五是 Rate Limiting: Login Attempt-এ Rate Limit প্রয়োগ করুন (যেমন django-ratelimit)।
六是 Testing: Custom Backend-এর Unit Test লিখুন, যাতে সব Scenario কভার হয়।
七是 Documentation: প্রতিটি Backend-এর উদ্দেশ্য এবং ব্যবহার Documentation-এ লিখে রাখুন।

---

১৮. Authentication Backend-এর Interview Questions (উত্তরসহ)

প্রশ্ন ১: Django-তে Authentication Backend কী এবং কেন এটি প্রয়োজন?
উত্তর: Authentication Backend হলো একটি কম্পোনেন্ট যা Credentials যাচাই করে User Object ফেরত দেয়। এটি প্রয়োজন কারণ এটি একাধিক Authentication পদ্ধতি (যেমন ডাটাবেস, LDAP, OAuth) সমর্থন করে এবং নমনীয়তা প্রদান করে।

প্রশ্ন ২: ModelBackend-এর authenticate() মেথডে Timing Attack প্রতিরোধের জন্য কী করা হয়?
উত্তর: User না পাওয়া গেলে User().set_password(password) চালানো হয়, যা একটি ডামি Hash Operation করে। এটি Valid এবং Invalid User-এর মধ্যে সময়ের পার্থক্য দূর করে।

প্রশ্ন ৩: কীভাবে একাধিক Authentication Backend ব্যবহার করবেন এবং Priority কীভাবে নির্ধারিত হয়?
উত্তর: AUTHENTICATION_BACKENDS সেটিংসে Backend-গুলোর পাথ লিস্ট আকারে যোগ করতে হয়। authenticate() ফাংশন প্রথম থেকে শেষ পর্যন্ত Loop চালায়, তাই Priority তালিকার ক্রম অনুযায়ী হয়।

প্রশ্ন ৪: Custom Authentication Backend তৈরি করতে কোন মেথডগুলো ইমপ্লিমেন্ট করতে হয়?
উত্তর: অন্তত authenticate() এবং get_user() মেথড ইমপ্লিমেন্ট করতে হয়। এছাড়াও user_can_authenticate() এবং Permission-সম্পর্কিত মেথড (ঐচ্ছিক) ইমপ্লিমেন্ট করা যায়।

প্রশ্ন ৫: Object-Level Permission কীভাবে Django-তে ইমপ্লিমেন্ট করবেন?
উত্তর: ডিফল্ট Django Object-Level Permission সমর্থন করে না। django-guardian-এর মতো Third-party প্যাকেজ ব্যবহার করতে হয়, অথবা Custom Backend-এ has_perm() মেথডে Object-Level Logic ইমপ্লিমেন্ট করতে হয়।

প্রশ্ন ৬: Skillion Project-এ কেন EmailOrUsernameBackend ব্যবহার করা হয়েছে?
উত্তর: Skillion-এ User-রা ইমেইল অথবা ইউজারনাম উভয় দিয়েই লগইন করতে পারে, যা User Experience উন্নত করে। এছাড়াও is_email_verified চেক করা হয়, যাতে অ-ভেরিফাইড User লগইন করতে না পারে।

---

১৯. অনুশীলনী (Exercises) – 123.1 থেকে 123.10 পর্যন্ত

Exercise 123.1:
ModelBackend-এর Source Code থেকে authenticate() মেথডের প্রতিটি লাইন আলাদাভাবে ব্যাখ্যা করুন (যেমন try ব্লক, except ব্লক, else ব্লক কেন ব্যবহার করা হয়েছে)।

Exercise 123.2:
একটি Custom Authentication Backend তৈরি করুন যা শুধুমাত্র phone ফিল্ড এবং password ব্যবহার করে Authentication করে। User মডেলে phone ফিল্ড যোগ করতে হবে।

Exercise 123.3:
BaseBackend-এর user_can_authenticate() মেথডটি কীভাবে কাজ করে? এটি ওভাররাইড করে কীভাবে Custom Logic যোগ করা যায়?

Exercise 123.4:
Skillion Project-এর EmailOrUsernameBackend-এ কীভাবে Caching যোগ করা হয়েছে? Caching না থাকলে কী সমস্যা হতো?

Exercise 123.5:
একাধিক Authentication Backend ব্যবহার করার সময় authenticate() ফাংশন কীভাবে প্রতিটি Backend-কে Loop করে? Flowchart তৈরি করুন।

Exercise 123.6:
LDAP Backend-এ LDAP_AUTH_USER_ATTR_MAP কী কাজ করে? উদাহরণসহ ব্যাখ্যা করুন।

Exercise 123.7:
JWT Authentication Backend-এ AccessToken(token) কীভাবে Token Validate করে? Source Code বিশ্লেষণ করুন।

Exercise 123.8:
Object-Level Permission-এর জন্য Custom Backend-এ has_perm() মেথড কীভাবে ইমপ্লিমেন্ট করবেন? Skillion-এর Course মডেলের জন্য Object-Level Permission Logic লিখুন।

Exercise 123.9:
Authentication Backend-এ Timing Attack প্রতিরোধ না করলে কী হতে পারে? একটি Real-World Scenario ব্যাখ্যা করুন।

Exercise 123.10:
Skillion Project-এ EmailOrUsernameBackend-এ user_can_authenticate()-এ is_email_verified চেক করা হয়েছে। কেন এটি গুরুত্বপূর্ণ?

---

২০. সারাংশ – সম্পূর্ণ অধ্যায় ১২৩ (Summary)

১. Authentication Backend হলো Django-র একটি কম্পোনেন্ট যা Credentials যাচাই করে User Object ফেরত দেয়।
২. ডিফল্ট ModelBackend username/password ব্যবহার করে Authentication করে এবং authenticate(), get_user(), user_can_authenticate() মেথড ইমপ্লিমেন্ট করে।
三是 ModelBackend-এর Source Code-এ Timing Attack প্রতিরোধের জন্য User না পেলেও ডামি Hash চালানো হয়, এবং Permission-সম্পর্কিত মেথড (has_perm, get_all_permissions ইত্যাদি) ইমপ্লিমেন্ট করা হয়েছে।
四是 একাধিক Backend AUTHENTICATION_BACKENDS সেটিংসে যোগ করা যায় এবং Priority তালিকার ক্রম অনুযায়ী হয়।
五是 Custom Backend তৈরি করতে BaseBackend অথবা ModelBackend থেকে Inherit করে authenticate() এবং get_user() ইমপ্লিমেন্ট করতে হয়।
六是 Object-Level Permission ডিফল্ট Django-তে নেই, django-guardian অথবা Custom Backend-এ ইমপ্লিমেন্ট করতে হয়।
七是 Third-party Backend (LDAP, OAuth, JWT) সহজেই Integration করা যায়।
八是 Performance Optimization-এ Caching, select_related(), Indexing ইত্যাদি ব্যবহার করা যায়।
九是 Skillion Project-এ EmailOrUsernameBackend তৈরি করা হয়েছে, যা ইমেইল অথবা ইউজারনাম দিয়ে লগইন সমর্থন করে এবং Caching ও Object-Level Permission Logic যোগ করা হয়েছে।
十是 Best Practices-এর মধ্যে Timing Attack প্রতিরোধ, Caching, Logging, Rate Limiting, এবং Testing অন্তর্ভুক্ত।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১২৩ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১২৩ সম্পূর্ণরূপে শেষ হয়েছে। আমি এখানে Authentication Backend-এর সংজ্ঞা, উদ্দেশ্য, ডিফল্ট ModelBackend-এর Source Code-এর Line-by-Line এবং Word-by-Word বিশ্লেষণ, Custom Backend তৈরি, Object-Level Permission, Third-party Integration (LDAP, OAuth, JWT), Performance Optimization, Skillion Project-এর বাস্তবায়ন, Common Mistakes, Best Practices, এবং ১০টি অনুশীলনী—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

আপনি কি অধ্যায় ১২৪ (Login and Logout)-এ যেতে চান? 
শুধু উত্তর দিন:
Continue 
অথবা 
পরিবর্তন চাই