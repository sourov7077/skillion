অধ্যায় ৩৮: Django wsgi.py / asgi.py

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে urls.py সম্পর্কে বিস্তারিত জানলাম। এখন আমরা wsgi.py এবং asgi.py সম্পর্কে বিস্তারিত জানবো। এই ফাইলগুলো Django Project-কে Production Server-এ চালানোর জন্য অত্যন্ত গুরুত্বপূর্ণ। WSGI এবং ASGI হলো Python Web Applications-এর জন্য Gateway Interface (গেটওয়ে ইন্টারফেস)।

এই অধ্যায়ে আমরা wsgi.py এবং asgi.py-এর প্রতিটি লাইন, প্রতিটি শব্দ, এবং প্রতিটি কাজ বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• WSGI কী এবং কেন এটি দরকার
• ASGI কী এবং কেন এটি দরকার
• wsgi.py ফাইলের কাঠামো
• asgi.py ফাইলের কাঠামো
• WSGI Server (Gunicorn, uWSGI)
• ASGI Server (Daphne, Uvicorn)
• wsgi.py-এর লাইন-বাই-লাইন ব্যাখ্যা
• asgi.py-এর লাইন-বাই-লাইন ব্যাখ্যা
• Production Deployment
• wsgi.py/asgi.py-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩৮.১ WSGI কী?

৩৮.১.১ WSGI-এর সংজ্ঞা

WSGI (Web Server Gateway Interface) হলো Python Web Applications এবং Web Servers-এর মধ্যে যোগাযোগের একটি স্ট্যান্ডার্ড (Standard Interface)। এটি Web Server (যেমন: Nginx, Apache) এবং Python Web Application (যেমন: Django) এর মধ্যে সংযোগ স্থাপন করে।

সহজ ভাষায়: WSGI হলো একটি ব্রিজ (Bridge) যা Web Server এবং Django Application-এর মধ্যে যোগাযোগ করে।

৩৮.১.২ WSGI-এর সাদৃশ্য (Analogy)

WSGI বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি রেস্তোরাঁয় খেতে যান। রেস্তোরাঁর ওয়েটার (Waiter) আপনার অর্ডার নেয় এবং রান্নাঘরে (Kitchen) পৌঁছে দেয়। রান্নাঘর খাবার তৈরি করে এবং ওয়েটার আপনার টেবিলে নিয়ে আসে।

WSGI ঠিক তেমনই—Web Server (ওয়েটার) Request নেয় এবং Django Application (রান্নাঘর) এ পাঠায়। Application Response তৈরি করে এবং Server তা ক্লায়েন্টে পাঠায়।

৩৮.১.৩ কেন WSGI দরকার?

WSGI দরকার কারণ:

১. স্ট্যান্ডার্ডাইজেশন: সব Python Web Framework একই ইন্টারফেস ব্যবহার করে।

২. সার্ভার স্বাধীনতা: যেকোনো WSGI-compatible Server ব্যবহার করা যায়।

৩. স্কেলেবিলিটি: একাধিক Server Process চালানো যায়।

৪. ডিপ্লয়মেন্ট সহজ: বিভিন্ন Production Environment-এ ডিপ্লয় করা যায়।

---

৩৮.2 ASGI কী?

৩৮.২.১ ASGI-এর সংজ্ঞা

ASGI (Asynchronous Server Gateway Interface) হলো WSGI-এর উত্তরসূরি (Successor)। এটি অ্যাসিনক্রোনাস (Asynchronous) এবং WebSocket সাপোর্ট করে।

সহজ ভাষায়: ASGI হলো WSGI-এর আপডেটেড ভার্সন যা Async এবং Real-time Features সাপোর্ট করে।

৩৮.২.২ WSGI vs ASGI

দিক WSGI ASGI
Synchronous ✅ ✅
Asynchronous ❌ ✅
WebSocket ❌ ✅
HTTP/2 ❌ ✅
Long Polling ❌ ✅
Performance ভালো খুব ভালো
Complexity সহজ জটিল

---

৩৮.3 wsgi.py ফাইল

৩৮.৩.১ wsgi.py-এর কাঠামো

```python
# myproject/wsgi.py
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
application = get_wsgi_application()
```

৩৮.৩.2 wsgi.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: import os
─────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
অপারেটিং সিস্টেম-সম্পর্কিত ফাংশন ব্যবহারের জন্য।

⚙️ এই লাইন কী করে (What this line does):
os মডিউল ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Environment variable সেট করা যেত না।

───────────
Word 1: import
━━━━━━━━━━━━━━━━
অর্থ: ইম্পোর্ট
উদ্দেশ্য: মডিউল আনার জন্য

───────────
Word 2: os
━━━━━━━━━━━━━━━
অর্থ: Operating System
উদ্দেশ্য: OS-সম্পর্কিত ফাংশন ব্যবহারের জন্য

───────────
Line 2: from django.core.wsgi import get_wsgi_application
─────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
WSGI application ফাংশন ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
get_wsgi_application ফাংশন ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
WSGI application তৈরি করা যেত না।

───────────
Word 1: from
━━━━━━━━━━━━━━━
অর্থ: থেকে
উদ্দেশ্য: মডিউল থেকে ইম্পোর্ট করার জন্য

───────────
Word 2: django.core.wsgi
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django WSGI Core
উদ্দেশ্য: Django-র WSGI মডিউল

───────────
Word 3: import get_wsgi_application
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: WSGI Application ফাংশন
উদ্দেশ্য: WSGI application তৈরির ফাংশন

───────────
Line 3: os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
───────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Settings module নির্ধারণ করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
DJANGO_SETTINGS_MODULE environment variable সেট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
Django জানত না কোন settings ফাইল ব্যবহার করতে হবে।

🧠 Internal Python Behaviour:

1. os.environ.setdefault() environment variable সেট করে
2. Variable না থাকলে সেট করে, থাকলে পরিবর্তন করে না
3. Django settings লোড করার সময় এই variable ব্যবহার করে

───────────
Word 1: os.environ
━━━━━━━━━━━━━━━━━━━
অর্থ: Environment Variables
উদ্দেশ্য: সিস্টেম এনভায়রনমেন্ট ভেরিয়েবল অ্যাক্সেস করার জন্য

───────────
Word 2: setdefault
━━━━━━━━━━━━━━━━━━━
অর্থ: ডিফল্ট মান সেট করা
উদ্দেশ্য: variable না থাকলে সেট করে, থাকলে পরিবর্তন করে না

───────────
Word 3: 'DJANGO_SETTINGS_MODULE'
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django Settings Module
উদ্দেশ্য: কোন settings ফাইল ব্যবহার করতে হবে তা বলে

───────────
Word 4: 'myproject.settings'
━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Settings module
উদ্দেশ্য: myproject/settings.py ফাইল নির্দেশ করে

───────────
Line 4: application = get_wsgi_application()
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
WSGI application তৈরি করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
WSGI application object তৈরি করে (যা web server ব্যবহার করে)।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
WSGI application থাকত না, Server চালানো যেত না।

🧠 Internal Django Behaviour:

1. get_wsgi_application() Django settings লোড করে
2. WSGIHandler অবজেক্ট তৈরি করে
3. Request-Response cycle handle করার জন্য প্রস্তুত করে

───────────
Word 1: application
━━━━━━━━━━━━━━━━━━━
অর্থ: WSGI Application
উদ্দেশ্য: WSGI application object
Grammar: নাম অবশ্যই application হতে হবে (WSGI স্ট্যান্ডার্ড)

───────────
Word 2: get_wsgi_application()
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: WSGI Application তৈরি করা
উদ্দেশ্য: WSGI application object তৈরি করার জন্য

---

৩৮.4 asgi.py ফাইল

৩৮.৪.১ asgi.py-এর কাঠামো

```python
# myproject/asgi.py
import os
from django.core.asgi import get_asgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
application = get_asgi_application()
```

৩৮.৪.2 asgi.py-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: import os
─────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
অপারেটিং সিস্টেম-সম্পর্কিত ফাংশন ব্যবহারের জন্য।

───────────
Line 2: from django.core.asgi import get_asgi_application
─────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ASGI application ফাংশন ইম্পোর্ট করার জন্য।

⚙️ এই লাইন কী করে (What this line does):
get_asgi_application ফাংশন ইম্পোর্ট করে।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ASGI application তৈরি করা যেত না।

───────────
Word 1: django.core.asgi
━━━━━━━━━━━━━━━━━━━━━
অর্থ: Django ASGI Core
উদ্দেশ্য: Django-র ASGI মডিউল

───────────
Word 2: get_asgi_application
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ASGI Application ফাংশন
উদ্দেশ্য: ASGI application তৈরির ফাংশন

───────────
Line 3: os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')
───────────────────────────────────────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
Settings module নির্ধারণ করার জন্য।

───────────
Line 4: application = get_asgi_application()
─────────────────────────────────────────────────

🔍 এই লাইনের উদ্দেশ্য (Why this line exists):
ASGI application তৈরি করার জন্য।

⚠️ এই লাইন না থাকলে কী হতো (What would happen without it):
ASGI application থাকত না, Async Server চালানো যেত না।

───────────
Word 1: application
━━━━━━━━━━━━━━━━━━━
অর্থ: ASGI Application
উদ্দেশ্য: ASGI application object
Grammar: নাম অবশ্যই application হতে হবে (ASGI স্ট্যান্ডার্ড)

───────────
Word 2: get_asgi_application()
━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ASGI Application তৈরি করা
উদ্দেশ্য: ASGI application object তৈরি করার জন্য

---

৩৮.5 WSGI Server (Gunicorn, uWSGI)

৩৮.৫.১ Gunicorn

Gunicorn (Green Unicorn) হলো একটি WSGI HTTP Server। এটি Django অ্যাপ্লিকেশন Production-এ চালানোর জন্য ব্যবহৃত হয়।

Gunicorn ইনস্টল করা

```bash
pip install gunicorn
```

Gunicorn দিয়ে Django চালানো

```bash
gunicorn myproject.wsgi:application

# নির্দিষ্ট পোর্টে
gunicorn myproject.wsgi:application --bind 0.0.0.0:8000

# Workers সহ
gunicorn myproject.wsgi:application --workers 4

# Logging সহ
gunicorn myproject.wsgi:application --access-logfile access.log --error-logfile error.log
```

৩৮.৫.2 Gunicorn-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Command: gunicorn myproject.wsgi:application
─────────────────────────────────────────────────

🔍 এই কমান্ডের উদ্দেশ্য (Why this command exists):
Django অ্যাপ্লিকেশন Production Server-এ চালানোর জন্য।

⚙️ এই কমান্ড কী করে (What this command does):

1. WSGI application লোড করে
2. HTTP Server শুরু করে
3. Request-এর জন্য listening শুরু করে

⚠️ এই কমান্ড না থাকলে কী হতো (What would happen without it):
Production-এ Django চালানো যেত না (runserver Production-এর জন্য নয়)।

───────────
Word 1: gunicorn
━━━━━━━━━━━━━━━━━
অর্থ: Green Unicorn
উদ্দেশ্য: WSGI Server
Grammar: gunicorn [options] module:application

───────────
Word 2: myproject.wsgi
━━━━━━━━━━━━━━━━━━━
অর্থ: WSGI module
উদ্দেশ্য: myproject/wsgi.py ফাইল নির্দেশ করে

───────────
Word 3: :
━━━━━━━━━━━━━━━
অর্থ: Separator
উদ্দেশ্য: Module এবং Application আলাদা করার জন্য

───────────
Word 4: application
━━━━━━━━━━━━━━━━━━━
অর্থ: WSGI Application
উদ্দেশ্য: wsgi.py-তে application ভেরিয়েবল নির্দেশ করে

৩৮.৫.3 uWSGI

uWSGI হলো আরেকটি WSGI Server। এটি Gunicorn-এর চেয়ে বেশি কনফিগারেবল।

```bash
pip install uwsgi

# uWSGI দিয়ে চালানো
uwsgi --http :8000 --wsgi-file myproject/wsgi.py

# INI ফাইল সহ
uwsgi --ini uwsgi.ini
```

uwsgi.ini

```ini
[uwsgi]
project = myproject
module = myproject.wsgi:application
http = :8000
processes = 4
threads = 2
stats = 127.0.0.1:9191
```

---

৩৮.6 ASGI Server (Daphne, Uvicorn)

৩৮.৬.১ Daphne

Daphne হলো একটি ASGI Server। এটি Django অ্যাপ্লিকেশন Async মোডে চালানোর জন্য ব্যবহৃত হয়।

```bash
pip install daphne

# Daphne দিয়ে চালানো
daphne myproject.asgi:application

# নির্দিষ্ট পোর্টে
daphne -b 0.0.0.0 -p 8000 myproject.asgi:application
```

৩৮.৬.2 Uvicorn

Uvicorn হলো আরেকটি ASGI Server। এটি খুব দ্রুত।

```bash
pip install uvicorn

# Uvicorn দিয়ে চালানো
uvicorn myproject.asgi:application --host 0.0.0.0 --port 8000

# Workers সহ
uvicorn myproject.asgi:application --workers 4
```

---

৩৮.7 Production Deployment

৩৮.৭.১ Nginx + Gunicorn Setup

```
User → Nginx (Port 80) → Gunicorn (Port 8000) → Django Application
```

nginx.conf

```nginx
server {
    listen 80;
    server_name myproject.com;

    location /static/ {
        alias /path/to/staticfiles/;
    }

    location /media/ {
        alias /path/to/media/;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

gunicorn.service (systemd)

```ini
[Unit]
Description=Gunicorn instance to serve Django
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/path/to/myproject
Environment="PATH=/path/to/venv/bin"
Environment="DJANGO_SETTINGS_MODULE=myproject.settings"
ExecStart=/path/to/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8000 myproject.wsgi:application

[Install]
WantedBy=multi-user.target
```

৩৮.৭.2 Nginx + Daphne Setup (ASGI)

nginx.conf (ASGI)

```nginx
server {
    listen 80;
    server_name myproject.com;

    location /static/ {
        alias /path/to/staticfiles/;
    }

    location /media/ {
        alias /path/to/media/;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

---

৩৮.8 wsgi.py/asgi.py-এর ব্যবহারিক উদাহরণ

৩৮.৮.১ Multiple Settings Files

```python
# wsgi.py
import os
from django.core.wsgi import get_wsgi_application

# Environment variable based settings
settings_module = os.environ.get('DJANGO_SETTINGS_MODULE', 'myproject.settings.dev')
os.environ.setdefault('DJANGO_SETTINGS_MODULE', settings_module)

application = get_wsgi_application()
```

৩৮.৮.2 Custom WSGI Middleware

```python
# wsgi.py
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')

class CustomWSGIMiddleware:
    def __init__(self, app):
        self.app = app
    
    def __call__(self, environ, start_response):
        # Request preprocessing
        print(f"Request: {environ.get('REQUEST_METHOD')} {environ.get('PATH_INFO')}")
        
        # Call application
        response = self.app(environ, start_response)
        
        # Response postprocessing
        print("Response sent")
        
        return response

application = get_wsgi_application()
application = CustomWSGIMiddleware(application)
```

৩৮.৮.3 ASGI with WebSocket

```python
# asgi.py
import os
from django.core.asgi import get_asgi_application
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.auth import AuthMiddlewareStack
from myapp import routing

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'myproject.settings')

application = ProtocolTypeRouter({
    'http': get_asgi_application(),
    'websocket': AuthMiddlewareStack(
        URLRouter(
            routing.websocket_urlpatterns
        )
    ),
})
```

---

───────────

📝 সারাংশ (Summary)

· WSGI Web Server Gateway Interface (Synchronous)
· ASGI Asynchronous Server Gateway Interface (Async + WebSocket)
· wsgi.py WSGI configuration ফাইল
· asgi.py ASGI configuration ফাইল
· Gunicorn WSGI Server (Production)
· uWSGI WSGI Server (Production)
· Daphne ASGI Server
· Uvicorn ASGI Server (দ্রুত)
· application WSGI/ASGI application object

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
runserver Production-এ ব্যবহার Gunicorn/uWSGI ব্যবহার করুন
WSGI vs ASGI গুলিয়ে ফেলা Async দরকার হলে ASGI
static files serve করা Nginx/Apache দিয়ে serve করুন
DEBUG=True Production-এ DEBUG=False দিন
ALLOWED_HOSTS খালি হোস্ট যোগ করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Production-এ Gunicorn ব্যবহার করুন: runserver Production-এর জন্য নয়।

```bash
gunicorn myproject.wsgi:application --workers 4
```

২. Nginx ব্যবহার করুন: Static files serve এবং Load Balancing-এর জন্য।

3. Environment variables ব্যবহার করুন: Settings আলাদা রাখুন।

```python
# wsgi.py
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 
                       os.environ.get('DJANGO_SETTINGS', 'myproject.settings.prod'))
application = get_wsgi_application()
```

---

🏋️ ব্যায়াম (Exercises)

১. wsgi.py ফাইল খুলে দেখুন।

২. asgi.py ফাইল খুলে দেখুন।

৩. Gunicorn ইনস্টল করুন।

৪. Gunicorn দিয়ে Django চালান।

৫. Daphne ইনস্টল করুন।

৬. Daphne দিয়ে Django চালান (ASGI)।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: সার্ভার এক্সপ্লোরার

```python
# explore_server.py
import os
import sys

def explore_wsgi():
    print("=" * 50)
    print("WSGI/ASGI EXPLORER")
    print("=" * 50)
    
    # wsgi.py চেক
    wsgi_path = 'myproject/wsgi.py'
    if os.path.exists(wsgi_path):
        print(f"\n✅ wsgi.py found: {wsgi_path}")
        with open(wsgi_path, 'r') as file:
            content = file.read()
            print("\nContent:")
            print(content)
    else:
        print(f"\n❌ wsgi.py not found: {wsgi_path}")
    
    # asgi.py চেক
    asgi_path = 'myproject/asgi.py'
    if os.path.exists(asgi_path):
        print(f"\n✅ asgi.py found: {asgi_path}")
        with open(asgi_path, 'r') as file:
            content = file.read()
            print("\nContent:")
            print(content)
    else:
        print(f"\n❌ asgi.py not found: {asgi_path}")
    
    # Server চেক
    print("\n" + "=" * 50)
    print("Server Info:")
    print("-" * 40)
    
    # Check Gunicorn
    try:
        import gunicorn
        print("✅ Gunicorn installed")
    except ImportError:
        print("❌ Gunicorn not installed")
    
    # Check Daphne
    try:
        import daphne
        print("✅ Daphne installed")
    except ImportError:
        print("❌ Daphne not installed")
    
    # Check Uvicorn
    try:
        import uvicorn
        print("✅ Uvicorn installed")
    except ImportError:
        print("❌ Uvicorn not installed")

if __name__ == "__main__":
    explore_wsgi()
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ wsgi.py/asgi.py:

```python
# skillion/wsgi.py
import os
from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 
                       os.environ.get('DJANGO_SETTINGS', 'skillion.settings.prod'))

application = get_wsgi_application()
```

```python
# skillion/asgi.py
import os
from django.core.asgi import get_asgi_application
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.auth import AuthMiddlewareStack
from channels.security.websocket import AllowedHostsOriginValidator

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 
                       os.environ.get('DJANGO_SETTINGS', 'skillion.settings.prod'))

# WebSocket routing
from courses.routing import websocket_urlpatterns

application = ProtocolTypeRouter({
    'http': get_asgi_application(),
    'websocket': AllowedHostsOriginValidator(
        AuthMiddlewareStack(
            URLRouter(websocket_urlpatterns)
        )
    ),
})
```

Deployment Script:

```bash
#!/bin/bash
# deploy.sh

echo "Deploying Skillion Project..."

# Activate virtual environment
source /path/to/venv/bin/activate

# Collect static files
python manage.py collectstatic --noinput

# Migrate database
python manage.py migrate

# Restart Gunicorn
sudo systemctl restart gunicorn

# Restart Nginx
sudo systemctl restart nginx

echo "Deployment complete!"
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: WSGI কী?

উত্তর: WSGI (Web Server Gateway Interface) হলো Python Web Applications এবং Web Servers-এর মধ্যে যোগাযোগের একটি স্ট্যান্ডার্ড ইন্টারফেস। এটি Synchronous Request-Response Cycle handle করে।

---

প্রশ্ন ২: ASGI কী?

উত্তর: ASGI (Asynchronous Server Gateway Interface) হলো WSGI-এর উত্তরসূরি। এটি Asynchronous এবং WebSocket সাপোর্ট করে।

---

প্রশ্ন ৩: wsgi.py এবং asgi.py-এর মধ্যে পার্থক্য কী?

উত্তর: wsgi.py WSGI configuration (Synchronous), asgi.py ASGI configuration (Asynchronous + WebSocket)। wsgi.py Production Server-এর জন্য, asgi.py Async Server-এর জন্য।

---

প্রশ্ন ৪: Gunicorn কী?

উত্তর: Gunicorn (Green Unicorn) হলো একটি WSGI HTTP Server। এটি Django অ্যাপ্লিকেশন Production-এ চালানোর জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৫: Production-এ runserver ব্যবহার করা কেন খারাপ?

উত্তর: runserver Development Server, Production-এর জন্য নিরাপদ নয়, পারফরম্যান্স খারাপ, এবং স্কেল করে না। Production-এ Gunicorn বা uWSGI ব্যবহার করতে হয়।

---

প্রশ্ন ৬: Nginx কেন ব্যবহার করবেন?

উত্তর: Nginx Static files serve করে, Load Balancing করে, SSL termination করে, এবং Reverse Proxy হিসেবে কাজ করে।

---

প্রশ্ন ৭: WSGI এবং ASGI কোনটি ব্যবহার করবেন?

উত্তর: সাধারণ ওয়েব অ্যাপ্লিকেশনের জন্য WSGI ব্যবহার করুন। Real-time features (WebSocket, Async) দরকার হলে ASGI ব্যবহার করুন।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩৮ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 38 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩৯-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই