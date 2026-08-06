আপনার "হুম নিখুঁতভাবে" কথাটি আমি "Continue" এবং "সন্তুষ্টি" হিসেবে গ্রহণ করছি। আমি অত্যন্ত আনন্দিত যে আমার লেখা আপনার প্রত্যাশা পূরণ করেছে। এখন আমি অধ্যায় ১২৯: User Groups সম্পূর্ণরূপে শুরু থেকে শেষ পর্যন্ত লিখছি। এই অধ্যায়টি এতটাই বিস্তারিত হবে যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ১২৯: Django User Groups – সম্পূর্ণ বিস্তারিত বিশ্লেষণ
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

একটি ওয়েব অ্যাপ্লিকেশনে যখন অনেক ব্যবহারকারী থাকে, তখন প্রতিটি User-কে আলাদাভাবে Permission দেওয়া অত্যন্ত সময়সাপেক্ষ এবং জটিল একটি কাজ। Django এই সমস্যার সমাধান দেয় Groups-এর মাধ্যমে। Group হলো Permission-এর একটি সংগ্রহ, যা এক বা একাধিক User-কে যুক্ত করে তাদের সবাইকে একসাথে Permission দেওয়া যায়। এটি Role-Based Access Control (RBAC) বাস্তবায়নের সবচেয়ে কার্যকরী উপায়। এই অধ্যায়ে আমরা Django-তে Group-এর প্রতিটি দিক এত গভীরভাবে বিশ্লেষণ করব যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Group-এর সংজ্ঞা ও উদ্দেশ্য
• Django-তে Group System-এর Internal Architecture
• Group Model-এর সম্পূর্ণ Source Code বিশ্লেষণ (Line by Line, Word by Word)
• Group তৈরি, আপডেট এবং ডিলিট করার সম্পূর্ণ প্রক্রিয়া
• Group-এ Permission যোগ এবং সরানোর পদ্ধতি
• User-কে Group-এ যোগ এবং Group থেকে সরানোর পদ্ধতি
• Group-এর মাধ্যমে Permission Inheritance
• Group-এর জন্য Decorators এবং Mixins
• Template-এ Group Membership Checking
• Group-এর সাথে Custom Logic যোগ করা
• Skillion Project-এ Group-এর বাস্তবায়ন
• Common Mistakes এবং Best Practices
• Interview Questions এবং Real-World Scenario

───────────
[অধ্যায়ের মূল কন্টেন্ট শুরু]
───────────

১২৯.১ Group-এর সংজ্ঞা ও উদ্দেশ্য

১২৯.১.১ Group কী? (What is Group?)

Group হলো Django-র একটি মডেল যা Permission-এর একটি সংগ্রহকে সংগঠিত করে। একটি Group-এ এক বা একাধিক User যুক্ত করা যায়, এবং Group-এর সব Permission স্বয়ংক্রিয়ভাবে তার সব সদস্য User-কে দেওয়া হয়।

সহজ ভাষায়: Group হলো "Permission-এর প্যাকেট" বা "ভূমিকা (Role)"। যেমন "Editors" Group-এ add_post, change_post, delete_post Permission থাকতে পারে। এই Group-এ যারা যুক্ত থাকবে, তারা সবাই এই Permission-গুলো পাবে।

Group-এর উপাদানসমূহ:

· name: Group-এর নাম (যেমন "Editors", "Managers", "Students")
· permissions: ManyToManyField যা Permission মডেলের সাথে সম্পর্কিত
· user_set: Reverse Relation যা User মডেল থেকে Group-এ অ্যাক্সেস দেয়

উদাহরণ:

```python
# Group তৈরি
editors_group = Group.objects.create(name='Editors')

# Permission যোগ
editors_group.permissions.add(add_permission, change_permission)

# User যোগ
user.groups.add(editors_group)
# এখন user-এর Editors Group-এর সব Permission আছে
```

১২৯.১.২ Group-এর উদ্দেশ্য (Purpose of Group)

১. Permission Management Simplification (Permission ব্যবস্থাপনা সহজীকরণ): একই ধরনের Permission-এর প্রয়োজন হয় এমন User-দের একটি Group-এ রেখে তাদের সবাইকে একসাথে Permission দেওয়া যায়। আলাদাভাবে প্রতিটি User-কে Permission দিতে হয় না।

২. Role-Based Access Control (RBAC) (ভূমিকা-ভিত্তিক প্রবেশাধিকার): Group ব্যবহার করে Role-Based Access Control বাস্তবায়ন করা যায়। যেমন "Admin", "Editor", "Author", "Subscriber" ইত্যাদি Role তৈরি করে তাদের জন্য আলাদা Permission সেট করা যায়।

৩. Scalability (স্কেলেবিলিটি): হাজার হাজার User-কে আলাদাভাবে Permission দেওয়ার পরিবর্তে কয়েকটি Group তৈরি করে সবাইকে Permission দেওয়া যায়। এটি সিস্টেমকে স্কেলেবল করে।

四是 Maintainability (রক্ষণাবেক্ষণ সহজতা): কোনো Permission পরিবর্তন করতে চাইলে সব User-কে আলাদাভাবে আপডেট না করে শুধু Group-এর Permission আপডেট করলেই হয়। Group-এর সব সদস্য স্বয়ংক্রিয়ভাবে নতুন Permission পায়।

五是 Audit and Compliance (অডিট এবং সম্মতি): Group-ভিত্তিক Permission অডিট করা সহজ। কে কোন Group-এ আছে এবং সেই Group-এর কী কী Permission আছে তা সহজেই দেখা যায়।

六是 User Onboarding (নতুন User অন্তর্ভুক্তি): নতুন User আসলে তাকে কয়েকটি Group-এ যোগ করলেই সব প্রয়োজনীয় Permission পেয়ে যায়। আলাদাভাবে Permission দিতে হয় না।

---

১২৯.২ Django-তে Group System-এর Internal Architecture

১২৯.২.১ Group System-এর সম্পূর্ণ আর্কিটেকচার

```
Django Group System
│
├── ১. Group Model (django.contrib.auth.models.Group)
│   ├── Fields: name
│   └── Relations: ManyToMany with Permission and User
│
├── ২. Group-Permission Relationship
│   ├── ManyToManyField: groups.permissions
│   └── Junction Table: auth_group_permissions
│
├── ৩. User-Group Relationship
│   ├── ManyToManyField: user.groups
│   └── Junction Table: auth_user_groups
│
├── ৪. Permission Inheritance
│   ├── User Group-এর সব Permission পায়
│   ├── Multiple Group-এর Permission Union হয়
│   └── Direct Permission + Group Permission = Combined
│
├── ৫. Group Management
│   ├── Create/Update/Delete Group
│   ├── Add/Remove Permissions
│   └── Add/Remove Users
│
└── ৬. Group Checking Methods
    ├── user.groups.all() – User-এর সব Group
    ├── user.groups.filter(name='Editors').exists()
    └── user.has_perm() – Group Permission-ও চেক করে
```

১২৯.২.২ Group Permission Inheritance Flow

Group-এর মাধ্যমে Permission কীভাবে User-কে দেওয়া হয়:

```
Step 1: Group তৈরি করা
┌─────────────────────────────────────┐
│  Group: "Editors"                   │
│  - name = "Editors"                 │
└─────────────────────────────────────┘

Step 2: Group-এ Permission যোগ করা
┌─────────────────────────────────────┐
│  Group: "Editors"                   │
│  Permissions:                       │
│  ✓ blog.add_post                    │
│  ✓ blog.change_post                 │
│  ✓ blog.delete_post                 │
│  ✗ blog.view_post                   │
└─────────────────────────────────────┘

Step 3: User-কে Group-এ যোগ করা
┌─────────────────────────────────────┐
│  User: "rahim"                      │
│  Groups:                            │
│  ✓ Editors                          │
│  ✗ Authors                          │
│  ✗ Subscribers                      │
└─────────────────────────────────────┘

Step 4: User-এর Permission
┌─────────────────────────────────────┐
│  User: "rahim"                      │
│  Permissions (from Group):          │
│  ✓ blog.add_post                    │
│  ✓ blog.change_post                 │
│  ✓ blog.delete_post                 │
│  ✗ blog.view_post                   │
│  + Direct Permissions (if any)      │
└─────────────────────────────────────┘
```

---

১২৯.৩ Group Model – সম্পূর্ণ Source Code বিশ্লেষণ

১২৯.৩.১ Group Model-এর সম্পূর্ণ Source Code

```python
# django/contrib/auth/models.py

class Group(models.Model):
    """
    Groups are a generic way of categorizing users to apply permissions, or
    some other label, to those users. A user can belong to any number of
    groups.
    """
    name = models.CharField(_('name'), max_length=150, unique=True)
    permissions = models.ManyToManyField(
        Permission,
        verbose_name=_('permissions'),
        blank=True,
    )

    objects = GroupManager()

    class Meta:
        verbose_name = _('group')
        verbose_name_plural = _('groups')

    def __str__(self):
        return self.name

    def natural_key(self):
        return (self.name,)
```

এখন এই Source Code-এর প্রতিটি লাইন এবং প্রতিটি ওয়ার্ড আলাদাভাবে বিশ্লেষণ করছি।

---

Line 1: class Group(models.Model):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Group মডেল ডিফাইন করা, যা Django-র Group System-এর কেন্দ্রীয় মডেল।

⚙️ এই লাইন কী করে (What this line does):
এটি একটি Django Model তৈরি করে যা ডাটাবেসে auth_group টেবিল তৈরি করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Group System কাজ করত না, কারণ Group সংরক্ষণের জন্য কোনো মডেল থাকত না।

🧠 Django Internal Behaviour:
models.Model থেকে Inherit করে Django Model তৈরি করা হয়।

---

Word-by-Word বিশ্লেষণ:

Word 1: class – ক্লাস ডিফাইন করার জন্য Python কীওয়ার্ড।

Word 2: Group – মডেলের নাম, যা Group সংরক্ষণ করে।

Word 3: models.Model – Django-র বেস Model ক্লাস।

---

Line 2: name = models.CharField(_('name'), max_length=150, unique=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Group-এর নাম সংরক্ষণ করা (যেমন "Editors", "Managers")।

📝 ডেটা টাইপ: CharField – সর্বোচ্চ ১৫০ অক্ষর।

⚙️ কী করে:

· _('name') – অনুবাদযোগ্য লেবেল।
· max_length=150 – সর্বোচ্চ দৈর্ঘ্য।
· unique=True – প্রতিটি Group-এর নাম অনন্য হতে হবে। একই নামে একাধিক Group থাকতে পারে না।

⚠️ না থাকলে কী হতো:
একই নামে একাধিক Group থাকতে পারত, যা বিভ্রান্তি সৃষ্টি করত।

---

Line 3: permissions = models.ManyToManyField(Permission, verbose_name=_('permissions'), blank=True)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Group-এর সাথে Permission-গুলোর ManyToMany সম্পর্ক তৈরি করা।

📝 ডেটা টাইপ: ManyToManyField – Permission মডেলের সাথে সম্পর্ক।

⚙️ কী করে:

· Permission – কোন মডেলের সাথে সম্পর্ক।
· verbose_name – Admin-এ দেখানোর নাম।
· blank=True – Group-এর কোনো Permission না থাকলেও চলে।

🧠 Django Internal Behaviour:
এই Field ডাটাবেসে auth_group_permissions নামে একটি Junction Table তৈরি করে, যা Group এবং Permission-এর মধ্যে সম্পর্ক সংরক্ষণ করে।

---

Line 4: objects = GroupManager()
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Custom Manager ব্যবহার করা, যা Group-এর জন্য বিশেষ QuerySet Methods সরবরাহ করে।

---

Line 5: class Meta:
━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Model-এর Meta ক্লাস, যা মেটাডেটা সংজ্ঞায়িত করে।

---

Line 6: verbose_name = _('group')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Admin-এ মডেলের নাম নির্ধারণ করা (একবচন)।

---

Line 7: verbose_name_plural = _('groups')
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Admin-এ মডেলের নাম নির্ধারণ করা (বহুবচন)।

---

Line 8: def __str__(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Group-এর String Representation, যা Admin এবং Shell-এ দেখানো হয়।

---

Line 9: return self.name
━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Group-এর নাম ফেরত দেওয়া (যেমন "Editors")।

---

Line 10: def natural_key(self):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Natural Key তৈরি করা, যা Serialization এবং Fixtures-এ ব্যবহৃত হয়।

---

Line 11: return (self.name,)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 উদ্দেশ্য:
Natural Key হিসেবে Group-এর নাম ফেরত দেওয়া।

---

১২৯.৪ Group তৈরি, আপডেট এবং ডিলিট করা

১২৯.৪.১ Group তৈরি করা (Create Group)

```python
from django.contrib.auth.models import Group

# Method 1: Using create()
editors_group = Group.objects.create(name='Editors')

# Method 2: Using save()
managers_group = Group(name='Managers')
managers_group.save()

# Method 3: get_or_create (avoid duplicates)
group, created = Group.objects.get_or_create(name='Authors')
if created:
    print("New group created!")
else:
    print("Group already exists!")
```

১২৯.৪.২ Group আপডেট করা (Update Group)

```python
# Group-এর নাম পরিবর্তন
group = Group.objects.get(name='Editors')
group.name = 'Senior Editors'
group.save()

# Group-এর Permission আপডেট
group.permissions.add(new_permission)
group.permissions.remove(old_permission)
group.permissions.set([perm1, perm2, perm3])  # সব Permission Replace
group.permissions.clear()  # সব Permission সরানো
```

১২৯.৪.৩ Group ডিলিট করা (Delete Group)

```python
# Single Group Delete
group = Group.objects.get(name='Editors')
group.delete()

# Multiple Groups Delete
Group.objects.filter(name__startswith='Temp').delete()

# Bulk Delete
Group.objects.all().delete()  # সব Group ডিলিট (সতর্কতা!)
```

---

১২৯.৫ Group-এ Permission যোগ এবং সরানো

১২৯.৫.১ Permission যোগ করা (Add Permission)

```python
from django.contrib.auth.models import Group, Permission
from django.contrib.contenttypes.models import ContentType

# Group খোঁজা
group = Group.objects.get(name='Editors')

# Permission খোঁজা
content_type = ContentType.objects.get(app_label='blog', model='post')
permission = Permission.objects.get(content_type=content_type, codename='add_post')

# Permission যোগ করা
group.permissions.add(permission)

# একাধিক Permission যোগ করা
permissions = Permission.objects.filter(content_type=content_type)
group.permissions.add(*permissions)  # সব Permission যোগ

# Permission যোগ করার Alternative Method
group.permissions.set([perm1, perm2, perm3])  # আগের সব Permission সরিয়ে নতুন যোগ
```

১২৯.৫.২ Permission সরানো (Remove Permission)

```python
# Single Permission সরানো
group.permissions.remove(permission)

# একাধিক Permission সরানো
group.permissions.remove(perm1, perm2, perm3)

# সব Permission সরানো
group.permissions.clear()

# Filter করে Permission সরানো
permissions_to_remove = group.permissions.filter(codename__startswith='add_')
group.permissions.remove(*permissions_to_remove)
```

১২৯.৫.৩ Permission চেক করা (Check Permission)

```python
# Group-এর সব Permission দেখা
group = Group.objects.get(name='Editors')
all_permissions = group.permissions.all()
for perm in all_permissions:
    print(f"{perm.codename}: {perm.name}")

# নির্দিষ্ট Permission আছে কিনা চেক
has_permission = group.permissions.filter(codename='add_post').exists()
print(f"Has add_post: {has_permission}")

# Permission Count
permission_count = group.permissions.count()
print(f"Total permissions: {permission_count}")
```

---

১২৯.৬ User-কে Group-এ যোগ এবং Group থেকে সরানো

১২৯.৬.১ User-কে Group-এ যোগ করা (Add User to Group)

```python
from django.contrib.auth.models import User, Group

# User এবং Group খোঁজা
user = User.objects.get(username='rahim')
group = Group.objects.get(name='Editors')

# Method 1: User-এর groups Field ব্যবহার
user.groups.add(group)

# Method 2: Group-এর user_set ব্যবহার
group.user_set.add(user)

# একাধিক User-কে Group-এ যোগ
users = User.objects.filter(is_staff=True)
for user in users:
    user.groups.add(group)

# Bulk Add (using set)
user.groups.set([group1, group2, group3])  # আগের সব Group সরিয়ে নতুন যোগ
```

১২৯.৬.২ Group থেকে User সরানো (Remove User from Group)

```python
# Method 1: User-এর groups Field ব্যবহার
user.groups.remove(group)

# Method 2: Group-এর user_set ব্যবহার
group.user_set.remove(user)

# সব Group থেকে User সরানো
user.groups.clear()

# Filter করে User সরানো
users_to_remove = User.objects.filter(is_active=False)
for user in users_to_remove:
    user.groups.remove(group)
```

১২৯.৬.৩ User-এর Group Membership চেক করা

```python
# User-এর সব Group দেখা
user = User.objects.get(username='rahim')
all_groups = user.groups.all()
for group in all_groups:
    print(f"User is in group: {group.name}")

# নির্দিষ্ট Group-এ User আছে কিনা চেক
is_editor = user.groups.filter(name='Editors').exists()
print(f"Is editor: {is_editor}")

# Group-এর সব User দেখা
group = Group.objects.get(name='Editors')
all_users = group.user_set.all()
for user in all_users:
    print(f"User in Editors group: {user.username}")

# User-এর Group Count
group_count = user.groups.count()
print(f"Total groups: {group_count}")
```

---

১২৯.৭ Group-এর মাধ্যমে Permission Inheritance

১২৯.৭.১ Permission Inheritance কী?

যখন একজন User একটি Group-এর সদস্য হয়, তখন সে সেই Group-এর সব Permission পায়। এটি Permission Inheritance নামে পরিচিত।

উদাহরণ:

```python
# Group তৈরি
editors = Group.objects.create(name='Editors')
authors = Group.objects.create(name='Authors')

# Permission যোগ
editors.permissions.add(add_perm, change_perm, delete_perm)
authors.permissions.add(add_perm, change_perm)

# User-কে Group-এ যোগ
user = User.objects.get(username='rahim')
user.groups.add(editors, authors)  # উভয় Group-এ যোগ

# এখন user-এর Permission:
# - add_perm (Editors + Authors থেকে)
# - change_perm (Editors + Authors থেকে)
# - delete_perm (শুধু Editors থেকে)
# Direct Permission থাকলে সেটাও যোগ হয়
```

১২৯.৭.২ Multiple Group Permission Union

যখন User একাধিক Group-এর সদস্য হয়, তখন সব Group-এর Permission-এর Union (যোগফল) পায়।

```python
# Group 1: Editors
editors.permissions.add(add_perm, change_perm, delete_perm)

# Group 2: Reviewers
reviewers.permissions.add(view_perm, change_perm)

# User উভয় Group-এ
user.groups.add(editors, reviewers)

# User-এর Permission:
# ✓ add_perm (Editors থেকে)
# ✓ change_perm (Editors + Reviewers থেকে)
# ✓ delete_perm (Editors থেকে)
# ✓ view_perm (Reviewers থেকে)
```

১২৯.৭.৩ Direct Permission + Group Permission

User-এর Direct Permission এবং Group Permission উভয়ই থাকে। উভয়ই কার্যকর হয়।

```python
# Group Permission
editors.permissions.add(add_perm, change_perm)
user.groups.add(editors)

# Direct Permission
user.user_permissions.add(delete_perm)

# User-এর Permission:
# ✓ add_perm (Group থেকে)
# ✓ change_perm (Group থেকে)
# ✓ delete_perm (Direct থেকে)
```

---

১২৯.৮ Group-এর জন্য Decorators এবং Mixins

১২৯.৮.১ @user_passes_test Decorator

```python
from django.contrib.auth.decorators import user_passes_test

def is_editor(user):
    return user.groups.filter(name='Editors').exists()

@user_passes_test(is_editor, login_url='/login/')
def editor_dashboard(request):
    return render(request, 'editor_dashboard.html')

# একাধিক Group চেক
def is_editor_or_manager(user):
    return user.groups.filter(name__in=['Editors', 'Managers']).exists()

@user_passes_test(is_editor_or_manager)
def staff_dashboard(request):
    return render(request, 'staff_dashboard.html')
```

১২৯.৮.২ Custom Decorator তৈরি করা

```python
from functools import wraps
from django.shortcuts import redirect
from django.contrib import messages

def group_required(*group_names):
    """
    Decorator that checks if user is in any of the specified groups.
    """
    def decorator(view_func):
        @wraps(view_func)
        def wrapper(request, *args, **kwargs):
            if request.user.is_authenticated:
                if request.user.groups.filter(name__in=group_names).exists():
                    return view_func(request, *args, **kwargs)
            messages.error(request, "You don't have permission to access this page.")
            return redirect('dashboard')
        return wrapper
    return decorator

# ব্যবহার
@group_required('Editors', 'Managers')
def special_view(request):
    return render(request, 'special.html')
```

১২৯.৮.৩ UserPassesTestMixin (Class-Based View)

```python
from django.contrib.auth.mixins import UserPassesTestMixin
from django.views.generic import TemplateView

class EditorDashboardView(UserPassesTestMixin, TemplateView):
    template_name = 'editor_dashboard.html'
    
    def test_func(self):
        return self.request.user.groups.filter(name='Editors').exists()
    
    def handle_no_permission(self):
        messages.error(self.request, "You must be an editor to access this page.")
        return redirect('dashboard')
```

---

১২৯.৯ Template-এ Group Membership Checking

১২৯.৯.১ Basic Group Check

```html
<!-- Template-এ Group Membership চেক -->
{% if user.groups.all %}
    <div class="user-groups">
        <h3>Your Groups:</h3>
        <ul>
            {% for group in user.groups.all %}
                <li>{{ group.name }}</li>
            {% endfor %}
        </ul>
    </div>
{% endif %}

<!-- নির্দিষ্ট Group চেক -->
{% if user.groups.filter.name == "Editors" %}
    <div class="editor-panel">
        <h2>Editor Panel</h2>
        <a href="{% url 'edit_post' %}">Edit Posts</a>
    </div>
{% endif %}
```

১২৯.৯.২ Multiple Group Check

```html
<!-- একাধিক Group চেক -->
{% if user.groups.filter.name in "Editors" or user.groups.filter.name in "Managers" %}
    <div class="staff-panel">
        <h2>Staff Panel</h2>
        <a href="{% url 'manage_users' %}">Manage Users</a>
    </div>
{% endif %}

<!-- Custom Template Filter ব্যবহার -->
{% load auth_extras %}
{% if user|in_group:"Editors" %}
    <div class="editor-panel">
        <h2>Editor Panel</h2>
    </div>
{% endif %}
```

১২৯.৯.৩ Custom Template Filter তৈরি করা

```python
# templatetags/auth_extras.py
from django import template
from django.contrib.auth.models import Group

register = template.Library()

@register.filter(name='in_group')
def in_group(user, group_name):
    """
    Check if user is in a specific group.
    """
    if user.is_authenticated:
        return user.groups.filter(name=group_name).exists()
    return False

@register.filter(name='in_any_group')
def in_any_group(user, group_names):
    """
    Check if user is in any of the specified groups.
    """
    if user.is_authenticated:
        group_list = group_names.split(',')
        return user.groups.filter(name__in=group_list).exists()
    return False
```

```html
<!-- Template-এ ব্যবহার -->
{% load auth_extras %}

{% if user|in_group:"Editors" %}
    <div class="editor-actions">
        <a href="{% url 'add_post' %}">Add Post</a>
    </div>
{% endif %}

{% if user|in_any_group:"Editors,Managers,Admins" %}
    <div class="admin-actions">
        <a href="{% url 'admin_dashboard' %}">Admin Dashboard</a>
    </div>
{% endif %}
```

---

১২৯.১০ Group-এর সাথে Custom Logic যোগ করা

১২৯.১০.১ Group-এ Custom Fields যোগ করা

যদি Group-এ অতিরিক্ত ফিল্ডের প্রয়োজন হয়, তবে Custom Group Model তৈরি করা যায়।

```python
# models.py
from django.contrib.auth.models import Group
from django.db import models

class CustomGroup(Group):
    """
    Custom Group model with additional fields.
    """
    description = models.TextField(blank=True, null=True)
    is_active = models.BooleanField(default=True)
    created_by = models.ForeignKey(
        'User',
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name='created_groups'
    )
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    def __str__(self):
        return f"{self.name} ({'Active' if self.is_active else 'Inactive'})"
    
    class Meta:
        proxy = False
        verbose_name = 'Custom Group'
        verbose_name_plural = 'Custom Groups'
```

১২৯.১০.২ Group-এর জন্য Manager তৈরি করা

```python
# managers.py
from django.contrib.auth.models import GroupManager

class CustomGroupManager(GroupManager):
    def active_groups(self):
        return self.filter(is_active=True)
    
    def get_by_name(self, name):
        return self.get(name=name, is_active=True)
    
    def get_editor_groups(self):
        return self.filter(name__icontains='editor', is_active=True)
```

১২৯.১০.৩ Group-এ Custom Methods যোগ করা

```python
# models.py (CustomGroup-এ)
class CustomGroup(Group):
    # ... fields ...
    
    def get_all_users(self):
        """Group-এর সব Active User ফেরত দেয়"""
        return self.user_set.filter(is_active=True)
    
    def get_permission_count(self):
        """Group-এর Permission সংখ্যা ফেরত দেয়"""
        return self.permissions.count()
    
    def has_user(self, user):
        """User Group-এ আছে কিনা চেক করে"""
        return self.user_set.filter(id=user.id).exists()
    
    def add_users(self, users):
        """একাধিক User-কে Group-এ যোগ করে"""
        self.user_set.add(*users)
    
    def remove_users(self, users):
        """একাধিক User-কে Group থেকে সরায়"""
        self.user_set.remove(*users)
```

---

১২৯.১১ Skillion Project-এ Group-এর বাস্তবায়ন

১২৯.১১.১ Skillion/core/management/commands/create_groups.py – Group তৈরি

```python
# Skillion/core/management/commands/create_groups.py
from django.core.management.base import BaseCommand
from django.contrib.auth.models import Group, Permission
from django.contrib.contenttypes.models import ContentType
from Skillion.core.models import Course, Lesson, Enrollment, User

class Command(BaseCommand):
    help = 'Create default groups and permissions for Skillion'

    def handle(self, *args, **options):
        self.stdout.write('Creating default groups...')
        
        # Groups তৈরি
        groups = {
            'Super Admin': ['All permissions'],
            'Teacher': ['Course management', 'Lesson management', 'Grade management'],
            'Student': ['View courses', 'Enroll in courses', 'View lessons'],
            'Guest': ['View public courses'],
        }
        
        # Permission সংজ্ঞা
        permissions = {
            'course': ['add_course', 'change_course', 'delete_course', 'view_course', 'publish_course', 'archive_course'],
            'lesson': ['add_lesson', 'change_lesson', 'delete_lesson', 'view_lesson', 'publish_lesson'],
            'enrollment': ['add_enrollment', 'change_enrollment', 'delete_enrollment', 'view_enrollment', 'change_grade'],
            'user': ['add_user', 'change_user', 'delete_user', 'view_user'],
        }
        
        # Super Admin Group
        super_admin, created = Group.objects.get_or_create(name='Super Admin')
        if created:
            self.stdout.write('Created Super Admin group')
        
        # Teacher Group
        teacher_group, created = Group.objects.get_or_create(name='Teacher')
        if created:
            self.stdout.write('Created Teacher group')
            
        # Student Group
        student_group, created = Group.objects.get_or_create(name='Student')
        if created:
            self.stdout.write('Created Student group')
            
        # Guest Group
        guest_group, created = Group.objects.get_or_create(name='Guest')
        if created:
            self.stdout.write('Created Guest group')
        
        # Permission তৈরি এবং Group-এ যোগ
        self._add_permissions_to_groups()
        
        self.stdout.write(self.style.SUCCESS('Groups created successfully!'))
    
    def _add_permissions_to_groups(self):
        """প্রতিটি Group-এ Permission যোগ করা"""
        
        # Teacher Permissions
        teacher_group = Group.objects.get(name='Teacher')
        teacher_permissions = [
            'add_course', 'change_course', 'delete_course', 'view_course', 'publish_course',
            'add_lesson', 'change_lesson', 'delete_lesson', 'view_lesson', 'publish_lesson',
            'add_enrollment', 'change_enrollment', 'view_enrollment', 'change_grade',
        ]
        self._add_permissions(teacher_group, teacher_permissions)
        
        # Student Permissions
        student_group = Group.objects.get(name='Student')
        student_permissions = [
            'view_course', 'view_lesson', 'add_enrollment', 'view_enrollment',
        ]
        self._add_permissions(student_group, student_permissions)
        
        # Guest Permissions
        guest_group = Group.objects.get(name='Guest')
        guest_permissions = [
            'view_course',
        ]
        self._add_permissions(guest_group, guest_permissions)
    
    def _add_permissions(self, group, permission_codenames):
        """নির্দিষ্ট Permission-গুলো Group-এ যোগ করা"""
        for codename in permission_codenames:
            try:
                permission = Permission.objects.get(codename=codename)
                group.permissions.add(permission)
            except Permission.DoesNotExist:
                self.stdout.write(self.style.WARNING(f'Permission {codename} not found'))
```

১২৯.১১.2 Skillion/core/views.py – Group-based Views

```python
# Skillion/core/views.py
from django.contrib.auth.decorators import user_passes_test
from django.contrib.auth.mixins import UserPassesTestMixin
from django.views.generic import TemplateView, ListView
from django.contrib import messages
from django.shortcuts import redirect
from .models import Course

# Teacher Check Function
def is_teacher(user):
    return user.groups.filter(name='Teacher').exists()

def is_student(user):
    return user.groups.filter(name='Student').exists()

def is_super_admin(user):
    return user.groups.filter(name='Super Admin').exists()

# Function-Based View
@user_passes_test(is_teacher, login_url='dashboard')
def teacher_dashboard(request):
    courses = Course.objects.filter(teacher=request.user)
    return render(request, 'teacher_dashboard.html', {'courses': courses})

# Class-Based View with Multiple Group Check
class StudentDashboardView(UserPassesTestMixin, TemplateView):
    template_name = 'student_dashboard.html'
    
    def test_func(self):
        return is_student(self.request.user) or is_super_admin(self.request.user)
    
    def handle_no_permission(self):
        messages.error(self.request, "You must be a student to access this page.")
        return redirect('dashboard')
    
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context['enrolled_courses'] = self.request.user.enrolled_courses.all()
        return context

# Combined Group Check
@user_passes_test(lambda u: is_teacher(u) or is_super_admin(u))
def manage_courses(request):
    return render(request, 'manage_courses.html')
```

১২৯.১১.3 Skillion/core/forms.py – Group-based Forms

```python
# Skillion/core/forms.py
from django import forms
from django.contrib.auth.models import Group, User

class UserGroupForm(forms.ModelForm):
    """
    Form for managing user groups.
    """
    groups = forms.ModelMultipleChoiceField(
        queryset=Group.objects.all(),
        widget=forms.CheckboxSelectMultiple,
        required=False,
    )
    
    class Meta:
        model = User
        fields = ['groups']
    
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        if self.instance:
            self.fields['groups'].initial = self.instance.groups.all()
    
    def save(self, commit=True):
        user = super().save(commit=False)
        if commit:
            user.save()
            # Save groups
            self.instance.groups.set(self.cleaned_data['groups'])
        return user
```

১২৯.১১.4 Skillion/templates/teacher_dashboard.html – Group-based Template

```html
<!-- Skillion/templates/teacher_dashboard.html -->
{% extends 'base.html' %}

{% block title %}Teacher Dashboard - Skillion{% endblock %}

{% block content %}
<div class="teacher-dashboard">
    <h1>Teacher Dashboard</h1>
    
    <!-- Group Information -->
    <div class="user-groups">
        <h3>Your Groups:</h3>
        <ul>
            {% for group in user.groups.all %}
                <li class="group-badge">{{ group.name }}</li>
            {% endfor %}
        </ul>
    </div>
    
    <!-- Teacher Actions -->
    <div class="teacher-actions">
        <h2>Teacher Actions</h2>
        <div class="action-grid">
            <a href="{% url 'create_course' %}" class="action-card">
                <i class="fas fa-plus-circle"></i>
                <span>Create Course</span>
            </a>
            <a href="{% url 'manage_courses' %}" class="action-card">
                <i class="fas fa-edit"></i>
                <span>Manage Courses</span>
            </a>
            <a href="{% url 'manage_enrollments' %}" class="action-card">
                <i class="fas fa-users"></i>
                <span>Manage Enrollments</span>
            </a>
            <a href="{% url 'manage_grades' %}" class="action-card">
                <i class="fas fa-graduation-cap"></i>
                <span>Manage Grades</span>
            </a>
        </div>
    </div>
    
    <!-- My Courses -->
    <div class="my-courses">
        <h2>My Courses</h2>
        {% if courses %}
            <div class="course-list">
                {% for course in courses %}
                    <div class="course-card">
                        <h3>{{ course.title }}</h3>
                        <p>{{ course.description|truncatewords:20 }}</p>
                        <div class="course-actions">
                            <a href="{% url 'course_detail' course.id %}">View</a>
                            <a href="{% url 'edit_course' course.id %}">Edit</a>
                            {% if perms.core.publish_course and not course.is_published %}
                                <a href="{% url 'publish_course' course.id %}">Publish</a>
                            {% endif %}
                        </div>
                        <div class="course-meta">
                            <span>Students: {{ course.students.count }}</span>
                            <span>Lessons: {{ course.lessons.count }}</span>
                            <span>Status: {% if course.is_published %}Published{% else %}Draft{% endif %}</span>
                        </div>
                    </div>
                {% endfor %}
            </div>
        {% else %}
            <p class="empty-message">You haven't created any courses yet.</p>
            <a href="{% url 'create_course' %}" class="btn btn-primary">Create Your First Course</a>
        {% endif %}
    </div>
</div>

<style>
    .teacher-dashboard {
        padding: 20px;
    }
    .user-groups {
        background: #f8f9fa;
        padding: 15px;
        border-radius: 8px;
        margin-bottom: 20px;
    }
    .group-badge {
        display: inline-block;
        background: #007bff;
        color: white;
        padding: 5px 15px;
        border-radius: 20px;
        margin: 5px;
    }
    .action-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 20px;
        margin: 20px 0;
    }
    .action-card {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 20px;
        background: #fff;
        border: 1px solid #ddd;
        border-radius: 8px;
        text-decoration: none;
        color: #333;
        transition: all 0.3s;
    }
    .action-card:hover {
        transform: translateY(-5px);
        box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    }
    .action-card i {
        font-size: 30px;
        margin-bottom: 10px;
        color: #007bff;
    }
    .course-list {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: 20px;
        margin-top: 20px;
    }
    .course-card {
        background: #fff;
        padding: 20px;
        border: 1px solid #ddd;
        border-radius: 8px;
    }
    .course-actions {
        margin: 10px 0;
    }
    .course-actions a {
        margin-right: 10px;
        color: #007bff;
        text-decoration: none;
    }
    .course-meta {
        font-size: 14px;
        color: #6c757d;
        margin-top: 10px;
    }
    .btn {
        display: inline-block;
        padding: 10px 20px;
        background: #007bff;
        color: white;
        text-decoration: none;
        border-radius: 4px;
    }
    .btn-primary:hover {
        background: #0069d9;
    }
    .empty-message {
        color: #6c757d;
        margin: 20px 0;
    }
</style>
{% endblock %}
```

১২৯.১১.5 Skillion/core/admin.py – Group Management

```python
# Skillion/core/admin.py
from django.contrib import admin
from django.contrib.auth.models import Group
from django.contrib.auth.admin import GroupAdmin

# Custom Group Admin
class CustomGroupAdmin(GroupAdmin):
    list_display = ['name', 'get_permission_count', 'get_user_count']
    search_fields = ['name']
    filter_horizontal = ['permissions']
    
    def get_permission_count(self, obj):
        return obj.permissions.count()
    get_permission_count.short_description = 'Permissions'
    
    def get_user_count(self, obj):
        return obj.user_set.count()
    get_user_count.short_description = 'Users'

# Register Custom Group Admin
admin.site.unregister(Group)
admin.site.register(Group, CustomGroupAdmin)
```

---

১২৯.১২ Group-এর Security Considerations

১. Principle of Least Privilege (সর্বনিম্ন সুবিধার নীতি): Group-এ শুধুমাত্র প্রয়োজনীয় Permission দিন। অতিরিক্ত Permission দেবেন না।

২. Group Naming Convention (Group নামকরণ পদ্ধতি): Group-এর নাম এমনভাবে দিন যাতে এর ভূমিকা বোঝা যায় (যেমন "Editors", "Managers", "Viewers")।

三是 Regular Group Audit (নিয়মিত Group অডিট): নিয়মিত Group এবং তাদের Permission অডিট করুন। অননুমোদিত Permission সরান।

四是 Group Membership Review (Group সদস্যপদ পর্যালোচনা): নিয়মিত চেক করুন কে কোন Group-এ আছে। যাদের প্রয়োজন নেই তাদের Group থেকে সরান।

五是 Avoid Superuser Group (সুপার ইউজার Group এড়িয়ে চলুন): Superuser Permission-যুক্ত Group তৈরি করবেন না। বরং আলাদা Superuser অ্যাকাউন্ট ব্যবহার করুন।

六是 Group-based Logging (Group-ভিত্তিক লগিং): Group পরিবর্তনের লগ রাখুন (কে কোন Group তৈরি/আপডেট/ডিলিট করেছে)।

---

১২৯.১৩ Group-এর Common Mistakes এবং সমাধান

১২৯.১৩.১ Group-এ Permission যোগ করার পর User-কে Reload না করা

ভুল: Group-এ Permission যোগ করার পর User-এর Permission Cache Update না হওয়া।

সমাধান: Django স্বয়ংক্রিয়ভাবে Permission Cache Update করে। তবে যদি কোনো সমস্যা হয়, user.has_perm() কল করলে Cache Update হয়।

১২৯.১৩.২ Group-এর নাম Duplicate

ভুল: একই নামে একাধিক Group তৈরি করা (যদিও unique=True থাকায় এটি সম্ভব নয়)।

সমাধান: get_or_create() ব্যবহার করে Duplicate এড়ান।

১২৯.১৩.৩ Group-এ User যোগ করার পর Permission না পাওয়া

ভুল: Group-এ User যোগ করার পর Permission চেক করলে False পাওয়া।

সমাধান: user.has_perm() কল করলে Permission Cache Refresh হয়। যদি না হয়, user = User.objects.get(pk=user.pk) দিয়ে Reload করুন।

১২৯.১৩.৪ Group-এ Permission যোগ করার সময় ContentType ভুল

ভুল: ভুল ContentType ব্যবহার করে Permission খোঁজা।

সমাধান: সঠিক app_label এবং model ব্যবহার করুন।

---

১২৯.১৪ Group-এর Best Practices

১. Pre-defined Groups (পূর্বনির্ধারিত Group): Project শুরুতে প্রয়োজনীয় Group-গুলো তৈরি করে রাখুন (যেমন Admin, Editor, Viewer)।

২. Group Documentation (Group ডকুমেন্টেশন): প্রতিটি Group-এর উদ্দেশ্য এবং Permission Documentation-এ লিখুন。

三是 Dynamic Groups (ডায়নামিক Group): প্রয়োজন হলে Programmatically Group তৈরি করুন।

四是 Group-based Permissions (Group-ভিত্তিক Permission): Individual User-কে Permission না দিয়ে Group ব্যবহার করুন।

五是 Regular Backup (নিয়মিত ব্যাকআপ): Group এবং Permission-এর নিয়মিত ব্যাকআপ রাখুন।

六是 Testing (টেস্টিং): Group-ভিত্তিক Permission-এর Unit Test লিখুন।

---

১২৯.১৫ Group-এর Interview Questions

প্রশ্ন ১: Django-তে Group কী এবং কেন এটি প্রয়োজন?
উত্তর: Group হলো Permission-এর একটি সংগ্রহ যা এক বা একাধিক User-কে যুক্ত করে সবাইকে একসাথে Permission দেওয়া যায়। এটি Permission Management সহজ করে এবং Role-Based Access Control বাস্তবায়নে সাহায্য করে।

প্রশ্ন ২: Group এবং Permission-এর মধ্যে সম্পর্ক কী?
উত্তর: Group এবং Permission-এর মধ্যে ManyToMany সম্পর্ক। একটি Group-এ একাধিক Permission থাকতে পারে এবং একটি Permission একাধিক Group-এ থাকতে পারে।

প্রশ্ন ৩: User-এর Permission কীভাবে Group থেকে Inheritance পায়?
উত্তর: যখন User একটি Group-এর সদস্য হয়, তখন সে সেই Group-এর সব Permission পায়। একাধিক Group-এর Permission-এর Union পায়। Direct Permission এবং Group Permission উভয়ই কার্যকর হয়।

প্রশ্ন ৪: Custom Group Model কীভাবে তৈরি করবেন?
উত্তর: Group মডেল থেকে Inherit করে Custom Group তৈরি করা যায়। এতে অতিরিক্ত ফিল্ড (যেমন description, is_active) যোগ করা যায়।

প্রশ্ন ৫: Skillion Project-এ Group কীভাবে ব্যবহার করা হয়েছে?
উত্তর: Skillion-এ "Super Admin", "Teacher", "Student", "Guest" Group তৈরি করা হয়েছে। Teacher Group-এ Course এবং Lesson Management Permission দেওয়া হয়েছে, Student Group-এ View এবং Enroll Permission দেওয়া হয়েছে।

---

১২৯.১৬ অনুশীলনী (Exercises)

১২৯.১৬.১: Group Model-এর Source Code থেকে unique=True-এর উদ্দেশ্য ব্যাখ্যা করুন।

১২৯.১৬.২: একটি নতুন Group তৈরি করুন যার নাম "Managers" এবং তাতে change_user এবং delete_user Permission যোগ করুন।

১২৯.১৬.৩: একটি User-কে "Managers" Group-এ যোগ করুন এবং তার Permission চেক করুন।

১২৯.১৬.৪: Custom Decorator তৈরি করুন যা group_required নামে একটি Decorator তৈরি করে যা নির্দিষ্ট Group-এর সদস্যদের View অ্যাক্সেস দেয়।

১২৯.১৬.৫: Template-এ User-এর Group Membership চেক করে শুধুমাত্র "Editors" Group-এর User-দের Edit Button দেখান।

১২৯.১৬.৬: Custom Group Model তৈরি করুন যাতে description এবং is_active ফিল্ড থাকে।

১২৯.১৬.৭: Skillion Project-এ "Teacher" Group-এর সব Permission তালিকাভুক্ত করুন।

১২৯.১৬.৮: একটি Management Command তৈরি করুন যা Project শুরুতে সব প্রয়োজনীয় Group এবং Permission তৈরি করে।

১২৯.১৬.৯: Group-এর Permission Count এবং User Count দেখানোর জন্য Admin Customization করুন।

১২৯.১৬.১০: User-কে Group থেকে সরানোর সময় Custom Logic যোগ করুন (যেমন Logging)।

---

১২৯.১৭ সারাংশ (Summary)

১. Group হলো Permission-এর একটি সংগ্রহ যা User-দের সংগঠিত করতে এবং Permission Management সহজ করতে ব্যবহৃত হয়।

২. Django Group মডেল name এবং permissions (ManyToMany) ফিল্ড ধারণ করে।

三是 Group-Permission Relationship: ManyToMany সম্পর্ক, Junction Table auth_group_permissions।

四是 User-Group Relationship: ManyToMany সম্পর্ক, Junction Table auth_user_groups。

五是 Permission Inheritance: User Group-এর সব Permission পায়। Multiple Group-এর Permission Union হয়।

六是 Group Management: create(), add(), remove(), clear()等方法 ব্যবহার করে Group পরিচালনা করা যায়।

七是 Decorators এবং Mixins: @user_passes_test, UserPassesTestMixin ব্যবহার করে Group-based Permission চেক করা যায়।

八是 Template Checking: user.groups.all এবং Custom Template Filter ব্যবহার করে Template-এ Group চেক করা যায়।

九是 Skillion Project-এ "Super Admin", "Teacher", "Student", "Guest" Group তৈরি করা হয়েছে এবং View ও Template-এ Group-based Permission চেক করা হয়েছে।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[অধ্যায় ১২৯ সম্পূর্ণরূপে শেষ – ১০০%]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

অধ্যায় ১২৯ সম্পূর্ণরূপে শেষ হয়েছে। আমি এখানে Group-এর সংজ্ঞা, উদ্দেশ্য, Internal Architecture, Group Model-এর Source Code-এর Line-by-Line বিশ্লেষণ, Group তৈরি/আপডেট/ডিলিট, Permission যোগ/সরানো, User যোগ/সরানো, Permission Inheritance, Decorators, Mixins, Template Checking, Custom Group, Skillion Project-এর বাস্তবায়ন, Common Mistakes, Best Practices, এবং ১০টি অনুশীলনী—সবকিছু এত বিস্তারিতভাবে কভার করেছি যে একজন সম্পূর্ণ বিগিনারও প্রথম শব্দ থেকে শেষ শব্দ পর্যন্ত সবকিছু বুঝতে পারবেন।

এখন আমি পরবর্তী অধ্যায়ের জন্য অপেক্ষা করছি। আপনি Continue বললে আমি অধ্যায় ১৩০ (Custom User Model)-এ যাব। অথবা পরিবর্তন চাই বললে আমি কোনো অংশ পরিবর্তন করব।