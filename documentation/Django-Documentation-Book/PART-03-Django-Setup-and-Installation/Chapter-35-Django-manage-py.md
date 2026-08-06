অধ্যায় ৩৫: Django manage.py

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Django Project Structure সম্পর্কে বিস্তারিত জানলাম। এখন আমরা manage.py সম্পর্কে বিস্তারিত জানবো। manage.py হলো Django Project-এর হৃদয় (Heart)—এটি দিয়ে আমরা Project-এর সব প্রশাসনিক কাজ করি। এই অধ্যায়ে আমরা manage.py-এর প্রতিটি কমান্ড, প্রতিটি অপশন, এবং প্রতিটি কাজ বিস্তারিত জানবো।

📌 এই অধ্যায়ে যা যা শিখবেন:
• manage.py কী এবং কেন এটি দরকার
• manage.py-এর ফাইল কাঠামো
• manage.py-এর সব কমান্ড
• runserver কমান্ড
• startapp কমান্ড
• makemigrations কমান্ড
• migrate কমান্ড
• createsuperuser কমান্ড
• shell কমান্ড
• collectstatic কমান্ড
• test কমান্ড
• manage.py-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩৫.১ manage.py কী?

৩৫.১.১ manage.py-এর সংজ্ঞা

manage.py হলো Django Project-এর কমান্ড-লাইন ইউটিলিটি (Command-line Utility)। এটি Django-র django-admin টুলের একটি র‍্যাপার (Wrapper) যা Project-এর Settings ব্যবহার করে।

সহজ ভাষায়: manage.py হলো একটি কন্ট্রোল প্যানেল যা দিয়ে আপনি Django Project-এর সব কাজ করতে পারেন—সার্ভার চালানো, ডেটাবেস মাইগ্রেশন, অ্যাপ তৈরি, ইত্যাদি।

৩৫.১.2 manage.py-এর সাদৃশ্য (Analogy)

manage.py বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি রিমোট কন্ট্রোল আছে যা দিয়ে আপনি টিভি চালু/বন্ধ, চ্যানেল পরিবর্তন, ভলিউম কন্ট্রোল—সবকিছু করতে পারেন।

manage.py ঠিক তেমনই—এটি Django Project-এর রিমোট কন্ট্রোল।

৩৫.১.3 manage.py vs django-admin

দিক manage.py django-admin
Settings Project settings ব্যবহার করে Global settings ব্যবহার করে
Location Project Root-এ System-wide
Use Case Project-specific tasks Global tasks
Example python manage.py runserver django-admin startproject

---

৩৫.2 manage.py-এর ফাইল কাঠামো

৩৫.২.১ manage.py ফাইল

```python
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys

def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)

if __name__ == '__main__':
    main()
```

৩৫.২.2 manage.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: #!/usr/bin/env python
─────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Shebang লাইন—স্ক্রিপ্টটি executable করতে।

⚙️ এই লাইন কী করে (What this line does):
Unix/Linux সিস্টেমে ./manage.py দিয়ে চালানোর অনুমতি দেয়।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
./manage.py কাজ করত না (শুধু python manage.py কাজ করত)।

───────────
Lines 2-3: """Django's command-line utility..."""
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ফাইলের ডকুমেন্টেশন।

───────────
Lines 4-5: import os / import sys
───────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Operating System এবং System-সম্পর্কিত ফাংশন ব্যবহারের জন্য।

───────────
Lines 7-8: def main():
─────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Main ফাংশন তৈরি করার জন্য।

───────────
Line 9: os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
───────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Settings module নির্ধারণ করার জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django জানত না কোন settings ফাইল ব্যবহার করতে হবে।

───────────
Lines 10-17: try...except ImportError
─────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Django ইনস্টল না থাকলে Error দেখানোর জন্য।

───────────
Line 18: execute_from_command_line(sys.argv)
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Command-line arguments প্রসেস করে appropriate command চালানোর জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
কোনো কমান্ড চালানো যেত না।

───────────
Lines 20-21: if name == 'main': / main()
─────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Script সরাসরি চালালে main() কল করার জন্য।

---

৩৫.3 manage.py-এর সব কমান্ড

৩৫.৩.১ সব কমান্ড দেখতে

```bash
python manage.py help
```

৩৫.৩.2 কমান্ডের তালিকা

কমান্ড কাজ উদাহরণ
runserver Development server চালায় python manage.py runserver
startapp নতুন App তৈরি করে python manage.py startapp blog
makemigrations Migration files তৈরি করে python manage.py makemigrations
migrate Database-এ migration প্রয়োগ করে python manage.py migrate
createsuperuser Admin user তৈরি করে python manage.py createsuperuser
shell Python shell খোলে python manage.py shell
collectstatic Static files সংগ্রহ করে python manage.py collectstatic
test Tests চালায় python manage.py test
dbshell Database shell খোলে python manage.py dbshell
showmigrations Migration status দেখায় python manage.py showmigrations
sqlmigrate SQL দেখায় python manage.py sqlmigrate app 0001
dumpdata Data export করে python manage.py dumpdata app.Model
loaddata Data import করে python manage.py loaddata data.json
flush Database reset করে python manage.py flush
inspectdb Database থেকে models তৈরি python manage.py inspectdb
check Project check করে python manage.py check
compilemessages Translation compile করে python manage.py compilemessages
makemessages Translation messages তৈরি python manage.py makemessages
sendtestemail Test email পাঠায় python manage.py sendtestemail

---

৩৫.4 runserver কমান্ড

৩৫.৪.১ runserver-এর সিনট্যাক্স

```bash
python manage.py runserver [address:port] [options]
```

৩৫.৪.2 runserver-এর উদাহরণ

```bash
# ডিফল্ট (127.0.0.1:8000)
python manage.py runserver

# নির্দিষ্ট পোর্ট
python manage.py runserver 8080

# নির্দিষ্ট IP ও পোর্ট
python manage.py runserver 0.0.0.0:8000

# শুধু localhost
python manage.py runserver 127.0.0.1:8000

# IPv6
python manage.py runserver [::]:8000

# SSL সহ
python manage.py runserver --certificate cert.pem --key key.pem
```

৩৫.৪.3 runserver-এর অপশন

অপশন কাজ
--noreload Auto-reload বন্ধ
--nothreading Threading বন্ধ
--ipv6 IPv6 ব্যবহার
--certificate SSL certificate
--key SSL key

৩৫.৪.4 runserver-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py runserver
────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Development server চালানোর জন্য, যাতে ওয়েবসাইট ব্রাউজারে দেখা যায়।

⚙️ এই কমান্ড কী করে (What this command does):

1. Django development server শুরু করে
2. 127.0.0.1:8000-এ listening শুরু করে
3. Auto-reload সক্রিয় করে (কোড পরিবর্তন হলে restart)
4. Static files serve করে (DEBUG=True থাকলে)

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
ওয়েবসাইট দেখা যেত না।

🧠 Internal Django Behaviour:

1. django.core.management.commands.runserver থেকে Command ক্লাস চালায়
2. WSGI server (built-in) শুরু করে
3. manage.py-তে DJANGO_SETTINGS_MODULE সেট করে
4. Request-এর জন্য listening শুরু করে

───────────
Word 1: python
━━━━━━━━━━━━━━━━
অর্থ: Python Interpreter
উদ্দেশ্য: Python স্ক্রিপ্ট চালানোর জন্য

───────────
Word 2: manage.py
━━━━━━━━━━━━━━━━━
অর্থ: Django Management Script
উদ্দেশ্য: Django কমান্ড চালানোর জন্য

───────────
Word 3: runserver
━━━━━━━━━━━━━━━━━
অর্থ: Server চালানো
উদ্দেশ্য: Development server শুরু করার জন্য

৩৫.৪.5 runserver-এর আউটপুট

```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

March 13, 2024 - 10:30:15
Django version 4.2.0, using settings 'myproject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

৩৫.৪.6 runserver-এর আউটপুট-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: Watching for file changes with StatReloader
──────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Auto-reload সক্রিয় আছে জানানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
File changes monitor করা শুরু করে।

───────────
Line 2: Performing system checks...
─────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
System check শুরু হচ্ছে জানানোর জন্য।

⚙️ এই লাইন কী করে (What this line does):
Project-এর validity check করে।

───────────
Lines 3-5: System check identified no issues...
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
System check-এর ফলাফল দেখানোর জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Project-এ কোনো সমস্যা থাকলে জানা যেত না।

───────────
Lines 6-8: Django version... Starting development server...
──────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Server শুরু হয়েছে জানানোর জন্য।

---

৩৫.5 startapp কমান্ড

৩৫.৫.১ startapp-এর সিনট্যাক্স

```bash
python manage.py startapp app_name [directory]
```

৩৫.৫.2 startapp-এর উদাহরণ

```bash
# ডিফল্ট (apps/app_name)
python manage.py startapp blog

# নির্দিষ্ট ডিরেক্টরিতে
python manage.py startapp blog apps/blog

# templates, static সহ
python manage.py startapp blog --template /path/to/template
```

৩৫.৫.3 startapp-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py startapp blog
────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
নতুন Django App তৈরি করার জন্য, যাতে Project-এ নতুন ফিচার যোগ করা যায়।

⚙️ এই কমান্ড কী করে (What this command does):

1. blog নামে একটি ফোল্ডার তৈরি করে
2. App-এর জন্য প্রয়োজনীয় ফাইল তৈরি করে
3. Default কাঠামো তৈরি করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
অ্যাপ তৈরি করা কঠিন হতো।

🧠 Internal Django Behaviour:

1. django.core.management.commands.startapp থেকে Command ক্লাস চালায়
2. django/conf/app_template/ থেকে টেমপ্লেট ফাইল কপি করে
3. ফাইলের নাম এবং কন্টেন্ট পরিবর্তন করে (app name অনুযায়ী)

───────────
Word 1: startapp
━━━━━━━━━━━━━━━━━
অর্থ: অ্যাপ শুরু করা
উদ্দেশ্য: নতুন Django App তৈরি করার জন্য

───────────
Word 2: blog
━━━━━━━━━━━━━━━
অর্থ: App-এর নাম
উদ্দেশ্য: App শনাক্ত করার জন্য

৩৫.৫.4 startapp-এর ফলাফল

```
blog/
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── tests.py
├── views.py
├── migrations/
│   └── __init__.py
└── templates/
    └── blog/
```

৩৫.৫.5 startapp-এর অপশন

অপশন কাজ
--template Custom template ব্যবহার
--extension File extension নির্ধারণ

---

৩৫.6 makemigrations কমান্ড

৩৫.৬.১ makemigrations-এর সিনট্যাক্স

```bash
python manage.py makemigrations [app_name] [options]
```

৩৫.৬.2 makemigrations-এর উদাহরণ

```bash
# সব অ্যাপের জন্য
python manage.py makemigrations

# নির্দিষ্ট অ্যাপের জন্য
python manage.py makemigrations blog

# নাম দিয়ে
python manage.py makemigrations blog --name add_title

# খালি migration
python manage.py makemigrations blog --empty
```

৩৫.৬.3 makemigrations-এর অপশন

অপশন কাজ
--name Migration-এর নাম
--empty খালি migration
--no-input কনফার্মেশন ছাড়া
--check Migration দরকার কিনা চেক

৩৫.৬.4 makemigrations-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py makemigrations
─────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Model-এ পরিবর্তন অনুযায়ী Migration files তৈরি করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. Models-এ পরিবর্তন চেক করে
2. প্রয়োজনীয় migration files তৈরি করে
3. migrations/ ফোল্ডারে .py ফাইল তৈরি করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
ডেটাবেস আপডেট করা যেত না।

🧠 Internal Django Behaviour:

1. django.core.management.commands.makemigrations থেকে Command ক্লাস চালায়
2. Model state সংগ্রহ করে
3. Previous migration-এর সাথে তুলনা করে
4. নতুন migration file তৈরি করে
5. Autodetector ব্যবহার করে পরিবর্তন শনাক্ত করে

───────────
Word 1: makemigrations
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Migration তৈরি করা
উদ্দেশ্য: Model পরিবর্তনের জন্য migration file তৈরি করার জন্য

৩৫.৬.5 makemigrations-এর আউটপুট

```
Migrations for 'blog':
  blog/migrations/0001_initial.py
    - Create model Post
    - Create model Comment
    - Add field author to post
```

---

৩৫.7 migrate কমান্ড

৩৫.৭.১ migrate-এর সিনট্যাক্স

```bash
python manage.py migrate [app_name] [migration_name] [options]
```

৩৫.৭.2 migrate-এর উদাহরণ

```bash
# সব migration প্রয়োগ
python manage.py migrate

# নির্দিষ্ট অ্যাপের
python manage.py migrate blog

# নির্দিষ্ট migration
python manage.py migrate blog 0001

# ফেক মাইগ্রেশন
python manage.py migrate blog --fake

# সব অ্যাপের জন্য ফেক
python manage.py migrate --fake
```

৩৫.৭.3 migrate-এর অপশন

অপশন কাজ
--fake Database পরিবর্তন না করে migration mark করে
--fake-initial Initial migration fake করে
--no-input কনফার্মেশন ছাড়া
--database নির্দিষ্ট database

৩৫.৭.4 migrate-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py migrate
──────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Migration files database-এ প্রয়োগ করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. পেন্ডিং migration চেক করে
2. SQL queries তৈরি করে
3. Database-এ queries চালায়
4. Migration record আপডেট করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
ডেটাবেস আপডেট হতো না।

🧠 Internal Django Behaviour:

1. django.core.management.commands.migrate থেকে Command ক্লাস চালায়
2. django.db.migrations.executor.MigrationExecutor ব্যবহার করে
3. Database schema আপডেট করে
4. django_migrations টেবিল আপডেট করে

───────────
Word 1: migrate
━━━━━━━━━━━━━━━━
অর্থ: Migration প্রয়োগ করা
উদ্দেশ্য: Database-এ migration প্রয়োগ করার জন্য

৩৫.৭.5 migrate-এর আউটপুট

```
Operations to perform:
  Apply all migrations: admin, auth, blog, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying blog.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying sessions.0001_initial... OK
```

---

৩৫.8 createsuperuser কমান্ড

৩৫.৮.১ createsuperuser-এর সিনট্যাক্স

```bash
python manage.py createsuperuser [options]
```

৩৫.৮.2 createsuperuser-এর উদাহরণ

```bash
# ইন্টারঅ্যাকটিভ
python manage.py createsuperuser

# নন-ইন্টারঅ্যাকটিভ
python manage.py createsuperuser --username admin --email admin@example.com

# পাসওয়ার্ড সহ
python manage.py createsuperuser --username admin --email admin@example.com --password admin123
```

৩৫.৮.3 createsuperuser-এর অপশন

অপশন কাজ
--username ইউজারনেম
--email ইমেইল
--password পাসওয়ার্ড
--no-input কনফার্মেশন ছাড়া
--database নির্দিষ্ট database

৩৫.৮.4 createsuperuser-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py createsuperuser
──────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Admin panel-এ লগইন করার জন্য Superuser তৈরি করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. ইউজারনাম, ইমেইল, পাসওয়ার্ড ইনপুট নেয়
2. User model-এ নতুন user তৈরি করে
3. is_staff এবং is_superuser True সেট করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Admin panel-এ লগইন করা যেত না।

───────────
Word 1: createsuperuser
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Superuser তৈরি করা
উদ্দেশ্য: Admin user তৈরি করার জন্য

৩৫.৮.5 createsuperuser-এর আউটপুট

```
Username (leave blank to use 'admin'): admin
Email address: admin@example.com
Password: 
Password (again): 
Superuser created successfully.
```

---

৩৫.9 shell কমান্ড

৩৫.৯.১ shell-এর সিনট্যাক্স

```bash
python manage.py shell [options]
```

৩৫.৯.2 shell-এর উদাহরণ

```bash
# ডিফল্ট shell
python manage.py shell

# IPython
python manage.py shell -i ipython

# bpython
python manage.py shell -i bpython

# Python
python manage.py shell -i python
```

৩৫.৯.3 shell-এর অপশন

অপশন কাজ
-i বা --interface Shell interface
-c Command চালানো

৩৫.৯.4 shell-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py shell
───────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Django environment-এ Python shell খোলার জন্য, যাতে models এবং other Django components ব্যবহার করা যায়।

⚙️ এই কমান্ড কী করে (What this command does):

1. Django settings লোড করে
2. Python shell খোলে
3. Models এবং অন্যান্য components ইম্পোর্ট করা যায়

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Django environment-এ কোড টেস্ট করা কঠিন হতো।

───────────
Word 1: shell
━━━━━━━━━━━━━━
অর্থ: Shell
উদ্দেশ্য: Django environment-এ Python shell খোলার জন্য

৩৫.৯.5 shell-এ ব্যবহার

```python
>>> from blog.models import Post
>>> Post.objects.all()
<QuerySet [<Post: First Post>, <Post: Second Post>]>
>>> post = Post.objects.get(id=1)
>>> post.title
'First Post'
>>> post.save()
```

---

৩৫.10 collectstatic কমান্ড

৩৫.১০.১ collectstatic-এর সিনট্যাক্স

```bash
python manage.py collectstatic [options]
```

৩৫.১০.2 collectstatic-এর উদাহরণ

```bash
# সব static files সংগ্রহ
python manage.py collectstatic

# কোন input ছাড়া
python manage.py collectstatic --noinput

# Dry run
python manage.py collectstatic --dry-run
```

৩৫.১০.3 collectstatic-এর অপশন

অপশন কাজ
--noinput কনফার্মেশন ছাড়া
--dry-run শুধু দেখানো (করবে না)
--clear আগে files clear
--link Symbolic link তৈরি

৩৫.১০.4 collectstatic-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: python manage.py collectstatic
────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Static files (CSS, JS, Images) সংগ্রহ করার জন্য production-এ serve করার জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. সব apps থেকে static files সংগ্রহ করে
2. STATIC_ROOT ডিরেক্টরিতে কপি করে
3. Production server-এ serve করার জন্য প্রস্তুত করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Production-এ static files কাজ করত না।

───────────
Word 1: collectstatic
━━━━━━━━━━━━━━━━━━━
অর্থ: Static files সংগ্রহ করা
উদ্দেশ্য: Production-এর জন্য static files প্রস্তুত করার জন্য

---

৩৫.11 test কমান্ড

৩৫.১১.১ test-এর সিনট্যাক্স

```bash
python manage.py test [app_name] [options]
```

৩৫.১১.2 test-এর উদাহরণ

```bash
# সব test
python manage.py test

# নির্দিষ্ট অ্যাপ
python manage.py test blog

# নির্দিষ্ট test file
python manage.py test blog.tests

# Parallel test
python manage.py test --parallel

# Coverage সহ
python manage.py test --coverage
```

৩৫.১১.3 test-এর অপশন

অপশন কাজ
--parallel সমান্তরাল test
--keepdb Database রাখে
--failfast প্রথম fail-এ থামে
--verbosity Verbosity level

---

৩৫.12 manage.py-এর ব্যবহারিক উদাহরণ

৩৫.১২.১ সম্পূর্ণ সেটআপ

```bash
# ১. Project তৈরি
django-admin startproject myproject
cd myproject

# ২. App তৈরি
python manage.py startapp blog

# ৩. Migration
python manage.py makemigrations
python manage.py migrate

# ৪. Superuser
python manage.py createsuperuser

# ৫. Server চালানো
python manage.py runserver
```

৩৫.১২.2 Custom Management Command

```python
# blog/management/commands/cleanup.py
from django.core.management.base import BaseCommand
from blog.models import Post

class Command(BaseCommand):
    help = 'Clean up old posts'

    def add_arguments(self, parser):
        parser.add_argument('--days', type=int, default=30)

    def handle(self, *args, **options):
        days = options['days']
        # Cleanup logic
        self.stdout.write(self.style.SUCCESS(f'Cleaned up posts older than {days} days'))
```

```bash
python manage.py cleanup --days 60
```

---

───────────

📝 সারাংশ (Summary)

· manage.py Django Project-এর command-line utility
· runserver Development server চালায়
· startapp নতুন App তৈরি করে
· makemigrations Migration files তৈরি করে
· migrate Database-এ migration প্রয়োগ করে
· createsuperuser Admin user তৈরি করে
· shell Django environment-এ Python shell খোলে
· collectstatic Static files সংগ্রহ করে
· test Tests চালায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Virtual Environment-এ না থাকা Activate করতে হবে
runserver দিয়ে production Development server production-এ নয়
migrate ভুলে যাওয়া migrate চালাতে হবে
collectstatic ভুলে যাওয়া Production-এ collectstatic চালাতে হবে

---

💡 পেশাদার টিপস (Professional Tips)

১. runserver --noreload ব্যবহার করুন: পারফরম্যান্সের জন্য।

```bash
python manage.py runserver --noreload
```

২. shell-এ IPython ব্যবহার করুন: Better experience.

```bash
python manage.py shell -i ipython
```

৩. Custom management commands তৈরি করুন: Reusable tasks-এর জন্য।

---

🏋️ ব্যায়াম (Exercises)

১. python manage.py help চালান।

২. runserver দিয়ে সার্ভার চালান।

৩. startapp দিয়ে একটি অ্যাপ তৈরি করুন।

৪. makemigrations এবং migrate চালান।

৫. createsuperuser দিয়ে admin তৈরি করুন।

৬. shell খুলে একটি model query চালান।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: কাস্টম ম্যানেজমেন্ট কমান্ড

```python
# management/commands/populate.py
from django.core.management.base import BaseCommand
from django.contrib.auth.models import User
from blog.models import Post, Comment
import random

class Command(BaseCommand):
    help = 'Populate database with sample data'

    def add_arguments(self, parser):
        parser.add_argument('--users', type=int, default=5)
        parser.add_argument('--posts', type=int, default=10)

    def handle(self, *args, **options):
        self.stdout.write('Populating database...')
        
        # Create users
        users = []
        for i in range(options['users']):
            user = User.objects.create_user(
                username=f'user{i}',
                password='password123'
            )
            users.append(user)
            self.stdout.write(f'Created user: user{i}')
        
        # Create posts
        for i in range(options['posts']):
            post = Post.objects.create(
                title=f'Post {i}',
                content=f'Content for post {i}',
                author=random.choice(users)
            )
            self.stdout.write(f'Created post: Post {i}')
        
        self.stdout.write(self.style.SUCCESS('Database populated successfully!'))
```

```bash
python manage.py populate --users 10 --posts 20
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ manage.py:

```bash
# Skillion Project Setup
python manage.py runserver

# Apps তৈরি
python manage.py startapp courses
python manage.py startapp accounts
python manage.py startapp payments

# Migration
python manage.py makemigrations
python manage.py migrate

# Superuser
python manage.py createsuperuser

# Static files
python manage.py collectstatic

# Tests
python manage.py test courses
python manage.py test accounts

# Custom commands
python manage.py generate_certificates
python manage.py send_reminders
python manage.py calculate_stats
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: manage.py কী?

উত্তর: manage.py হলো Django Project-এর command-line utility যা Project-এর সব প্রশাসনিক কাজ করে।

---

প্রশ্ন ২: runserver কী করে?

উত্তর: runserver Django development server চালায়, যাতে ওয়েবসাইট ব্রাউজারে দেখা যায়।

---

প্রশ্ন ৩: makemigrations এবং migrate-এর মধ্যে পার্থক্য কী?

উত্তর: makemigrations migration files তৈরি করে, migrate database-এ প্রয়োগ করে।

---

প্রশ্ন ৪: createsuperuser কী করে?

উত্তর: createsuperuser Admin panel-এ লগইনের জন্য superuser তৈরি করে।

---

প্রশ্ন ৫: shell কমান্ড কেন ব্যবহার করবেন?

উত্তর: shell Django environment-এ Python shell খোলে, যাতে models এবং অন্যান্য components টেস্ট করা যায়।

---

প্রশ্ন ৬: collectstatic কী করে?

উত্তর: collectstatic সব static files সংগ্রহ করে STATIC_ROOT-এ কপি করে, production-এর জন্য প্রস্তুত করে।

---

প্রশ্ন ৭: Custom management command কীভাবে তৈরি করবেন?

উত্তর: app/management/commands/command_name.py ফাইল তৈরি করে BaseCommand থেকে Inheritance নিতে হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩৫ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 35 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩৬-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই