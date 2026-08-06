অধ্যায় ৩০: Python Context Managers

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Generators সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Context Managers (কনটেক্সট ম্যানেজার) সম্পর্কে জানবো। Context Managers হলো Python-এর একটি গুরুত্বপূর্ণ ফিচার যা রিসোর্স ম্যানেজমেন্ট (Resource Management) সহজ করে। Django-তে Context Managers ব্যাপকভাবে ব্যবহৃত হয়—ডেটাবেস কানেকশন, ফাইল অপারেশন, লকিং, ট্রানজেকশন—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Context Managers সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Context Manager কী এবং কেন এটি দরকার
• with স্টেটমেন্ট
• __enter__ এবং __exit__ মেথড
• contextlib মডিউল
• @contextmanager ডেকোরেটর
• Nested Context Managers
• Context Manager-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

৩০.১ Context Manager কী?

৩০.১.১ Context Manager-এর সংজ্ঞা

Context Manager (কনটেক্সট ম্যানেজার) হলো একটি অবজেক্ট (Object) যা with স্টেটমেন্টের সাথে ব্যবহার করা হয়। এটি রিসোর্স (Resource) সেটআপ এবং ক্লিনআপের জন্য একটি ক্লিন এবং সংগঠিত উপায় সরবরাহ করে।

সহজ ভাষায়: Context Manager হলো একটি ব্যবস্থাপক যা একটি রিসোর্স (ফাইল, ডেটাবেস কানেকশন) খোলে, কাজ করে, এবং তারপর স্বয়ংক্রিয়ভাবে তা বন্ধ করে দেয়।

৩০.১.২ Context Manager-এর সাদৃশ্য (Analogy)

Context Manager বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি হোটেল রুম বুক করেন। আপনি চেক-ইন করেন (Setup), রুম ব্যবহার করেন (Work), এবং চেক-আউট করেন (Cleanup)। Context Manager ঠিক তেমনই—এটি রিসোর্স খোলে, ব্যবহার করে, এবং স্বয়ংক্রিয়ভাবে বন্ধ করে।

৩০.১.৩ কেন Context Manager দরকার?

Context Manager দরকার কারণ:

১. রিসোর্স ক্লিনআপ (Resource Cleanup): ফাইল, ডেটাবেস কানেকশন স্বয়ংক্রিয়ভাবে বন্ধ হয়।

২. Exception Handling: Exception হোক বা না হোক, রিসোর্স ক্লিনআপ হয়।

৩. ক্লিন কোড: try-finally-এর চেয়ে ক্লিনার এবং পঠনযোগ্য।

৪. এক্সটেনসিবিলিটি: নিজের Context Manager তৈরি করা যায়।

---

৩০.2 with স্টেটমেন্ট

৩০.২.১ with স্টেটমেন্ট-এর সিনট্যাক্স

```python
with context_manager as variable:
    # Context Manager-এর ভিতরের কোড
    statement(s)
```

৩০.২.২ with স্টেটমেন্ট-এর উদাহরণ

```python
# ফাইল অপারেশন (সবচেয়ে সাধারণ)
with open("data.txt", "r") as file:
    content = file.read()
    print(content)
# ফাইল স্বয়ংক্রিয়ভাবে বন্ধ হয়

# ডেটাবেস কানেকশন
import sqlite3
with sqlite3.connect("database.db") as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users")
    result = cursor.fetchall()
    print(result)
# কানেকশন স্বয়ংক্রিয়ভাবে বন্ধ হয়

# Lock
import threading
lock = threading.Lock()
with lock:
    # Critical Section
    print("Thread-safe operation")
# লক স্বয়ংক্রিয়ভাবে মুক্তি পায়
```

৩০.২.3 with-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: with open("data.txt", "r") as file:
─────────────────────────────────────────────────

🔍 উদ্দেশ্য: Context Manager শুরু করার জন্য
⚙️ কী করে: ফাইল খোলে এবং file ভেরিয়েবলে রেফারেন্স দেয়
⚠️ না থাকলে: ফাইল ম্যানুয়ালি বন্ধ করতে হতো

───────────
Word 1: with
━━━━━━━━━━━━━━━
অর্থ: "সাথে"
উদ্দেশ্য: Context Manager শুরু করার জন্য
Grammar: with expression as variable:

───────────
Word 2: open("data.txt", "r")
━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Context Manager (File Object)
উদ্দেশ্য: ফাইল খোলার জন্য

───────────
Word 3: as file
━━━━━━━━━━━━━━━━
অর্থ: ভেরিয়েবল
উদ্দেশ্য: Context Manager-এর রেফারেন্স সংরক্ষণের জন্য

───────────
Lines 2-3: content = file.read()
───────────────────────────────────

🔍 উদ্দেশ্য: Context Manager-এর ভিতরের কাজ
⚠️ না থাকলে: ফাইল বন্ধ হয়ে যেত

---

৩০.3 __enter__ এবং __exit__ মেথড

৩০.৩.১ Context Manager Protocol

Context Manager-এর জন্য দুটি মেথড ইমপ্লিমেন্ট করতে হয়:

· __enter__(): Context-এ প্রবেশ করার সময় কল হয়
· __exit__(): Context থেকে বের হওয়ার সময় কল হয়

```python
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None
    
    def __enter__(self):
        print("Entering context")
        self.file = open(self.filename, self.mode)
        return self.file
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Exiting context")
        if self.file:
            self.file.close()
        return False  # Exception propagate করতে

# ব্যবহার
with FileManager("data.txt", "r") as file:
    content = file.read()
    print(content)
# Entering context
# (file content)
# Exiting context
```

৩০.৩.2 __enter__ এবং __exit__-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-5: class FileManager:
─────────────────────────────────

🔍 উদ্দেশ্য: Custom Context Manager তৈরি করার জন্য
⚙️ কী করে: __enter__ এবং __exit__ মেথড ইমপ্লিমেন্ট করে

───────────
Line 6: def enter(self):
───────────────────────────────

🔍 উদ্দেশ্য: Context-এ প্রবেশ করার জন্য
⚙️ কী করে: ফাইল খোলে এবং রিটার্ন করে
⚠️ না থাকলে: Context Manager কাজ করত না

───────────
Word 1: def
━━━━━━━━━━━━━━━
অর্থ: ডিফাইন

───────────
Word 2: enter
━━━━━━━━━━━━━━━━━
অর্থ: Magic Method
উদ্দেশ্য: Context-এ প্রবেশের সময় কাজ করার জন্য

───────────
Line 8: return self.file
────────────────────────────

🔍 উদ্দেশ্য: Context Manager-এর মান রিটার্ন করার জন্য
⚙️ কী করে: as file-এ এই মান যায়

───────────
Line 10: def exit(self, exc_type, exc_val, exc_tb):
────────────────────────────────────────────────────────────

🔍 উদ্দেশ্য: Context থেকে বের হওয়ার জন্য
⚙️ কী করে: ফাইল বন্ধ করে
⚠️ না থাকলে: ক্লিনআপ হতো না

───────────
Word 1: exit
━━━━━━━━━━━━━━━━━
অর্থ: Magic Method
উদ্দেশ্য: Context থেকে বের হওয়ার সময় কাজ করার জন্য

───────────
Words: exc_type, exc_val, exc_tb
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Exception Information
উদ্দেশ্য: Exception হ্যান্ডেল করার জন্য

───────────
Line 13: return False
─────────────────────────

🔍 উদ্দেশ্য: Exception propagate করার জন্য
⚠️ না থাকলে: Exception ইগনোর হতো

৩০.৩.3 Context Manager-এ Exception Handling

```python
class DatabaseConnection:
    def __init__(self, db_name):
        self.db_name = db_name
        self.connection = None
    
    def __enter__(self):
        print(f"Connecting to {self.db_name}")
        self.connection = sqlite3.connect(self.db_name)
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Closing database connection")
        if self.connection:
            self.connection.close()
        
        if exc_type:
            print(f"Exception occurred: {exc_val}")
            return False  # Exception propagate
        return True

# ব্যবহার
try:
    with DatabaseConnection("test.db") as conn:
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM non_existent_table")
        data = cursor.fetchall()
except Exception as e:
    print(f"Caught: {e}")
```

---

৩০.4 contextlib মডিউল

৩০.৪.১ contextlib কী?

contextlib মডিউল Context Manager তৈরি করার জন্য সহজ (Helper) ফাংশন এবং ডেকোরেটর সরবরাহ করে।

৩০.৪.২ @contextmanager ডেকোরেটর

@contextmanager ডেকোরেটর দিয়ে Generator ব্যবহার করে Context Manager তৈরি করা যায়।

```python
from contextlib import contextmanager

@contextmanager
def file_manager(filename, mode):
    print(f"Opening {filename}")
    file = open(filename, mode)
    try:
        yield file
    finally:
        print(f"Closing {filename}")
        file.close()

# ব্যবহার
with file_manager("data.txt", "r") as file:
    content = file.read()
    print(content)
# Opening data.txt
# (file content)
# Closing data.txt
```

৩০.৪.3 @contextmanager-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: from contextlib import contextmanager
─────────────────────────────────────────────────

🔍 উদ্দেশ্য: contextmanager ইম্পোর্ট করার জন্য
⚙️ কী করে: ডেকোরেটর ব্যবহারের জন্য

───────────
Line 3: @contextmanager
───────────────────────────

🔍 উদ্দেশ্য: ডেকোরেটর প্রয়োগ করার জন্য
⚙️ কী করে: Generator-কে Context Manager-এ রূপান্তর করে

───────────
Lines 4-10: def file_manager(filename, mode):
─────────────────────────────────────────────────

🔍 উদ্দেশ্য: Context Manager তৈরি করার জন্য
⚙️ কী করে: Generator ফাংশন

───────────
Line 6: print(f"Opening {filename}")
─────────────────────────────────────────

🔍 উদ্দেশ্য: Setup কাজের জন্য

───────────
Line 7: file = open(filename, mode)
───────────────────────────────────────

🔍 উদ্দেশ্য: রিসোর্স খোলার জন্য

───────────
Lines 8-9: try: yield file
───────────────────────────────

🔍 উদ্দেশ্য: Context-এ মান রিটার্ন করার জন্য
⚠️ না থাকলে: Context Manager কাজ করত না

───────────
Word 1: yield
━━━━━━━━━━━━━━━
অর্থ: Generator-এ মান রিটার্ন
উদ্দেশ্য: Context Manager-এ মান দেওয়ার জন্য

───────────
Lines 10-11: finally: file.close()
─────────────────────────────────────

🔍 উদ্দেশ্য: Cleanup কাজের জন্য
⚠️ না থাকলে: ফাইল বন্ধ হতো না

৩০.৪.4 contextmanager-এর আরও উদাহরণ

```python
from contextlib import contextmanager
import time

@contextmanager
def timer(name):
    """টাইমার Context Manager"""
    print(f"Starting {name}")
    start = time.time()
    try:
        yield
    finally:
        end = time.time()
        print(f"{name} took {end - start:.4f} seconds")

# ব্যবহার
with timer("sleep"):
    time.sleep(1)
# Starting sleep
# sleep took 1.0001 seconds

@contextmanager
def temporary_change(obj, attr, value):
    """অবজেক্টের Attribute অস্থায়ীভাবে পরিবর্তন"""
    old_value = getattr(obj, attr)
    setattr(obj, attr, value)
    try:
        yield
    finally:
        setattr(obj, attr, old_value)

# ব্যবহার
class Config:
    debug = False

config = Config()
print(config.debug)  # False

with temporary_change(config, "debug", True):
    print(config.debug)  # True

print(config.debug)  # False
```

---

৩০.5 Nested Context Managers

৩০.৫.১ একাধিক Context Manager

```python
# একাধিক with
with open("input.txt", "r") as input_file:
    with open("output.txt", "w") as output_file:
        content = input_file.read()
        output_file.write(content.upper())

# একই লাইনে
with open("input.txt", "r") as input_file, open("output.txt", "w") as output_file:
    content = input_file.read()
    output_file.write(content.upper())
```

৩০.৫.2 Nested Context Manager-এর উদাহরণ

```python
from contextlib import contextmanager

@contextmanager
def log_context(name):
    print(f"Entering {name}")
    try:
        yield
    finally:
        print(f"Exiting {name}")

# Nested
with log_context("outer"):
    print("Outer work")
    with log_context("inner"):
        print("Inner work")
    print("Back to outer")
# Entering outer
# Outer work
# Entering inner
# Inner work
# Exiting inner
# Back to outer
# Exiting outer
```

---

৩০.6 Context Manager-এর ব্যবহারিক উদাহরণ

৩০.৬.১ ডেটাবেস ট্রানজেকশন

```python
import sqlite3
from contextlib import contextmanager

@contextmanager
def transaction(db_name):
    """ডেটাবেস ট্রানজেকশন Context Manager"""
    conn = sqlite3.connect(db_name)
    cursor = conn.cursor()
    try:
        yield cursor
        conn.commit()
        print("Transaction committed")
    except Exception as e:
        conn.rollback()
        print(f"Transaction rolled back: {e}")
        raise
    finally:
        conn.close()

# ব্যবহার
with transaction("test.db") as cursor:
    cursor.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)")
    cursor.execute("INSERT INTO users (name) VALUES ('John')")
    cursor.execute("INSERT INTO users (name) VALUES ('Alice')")
    # যদি Exception না হয়, commit হয়
```

৩০.৬.২ ডিরেক্টরি পরিবর্তন

```python
import os
from contextlib import contextmanager

@contextmanager
def change_directory(path):
    """অস্থায়ীভাবে ডিরেক্টরি পরিবর্তন"""
    current_dir = os.getcwd()
    print(f"Current: {current_dir}")
    try:
        os.chdir(path)
        print(f"Changed to: {os.getcwd()}")
        yield
    finally:
        os.chdir(current_dir)
        print(f"Restored to: {os.getcwd()}")

# ব্যবহার
with change_directory("/tmp"):
    print(f"Working in: {os.getcwd()}")
    # এই ডিরেক্টরিতে কাজ
```

৩০.৬.৩ Redirect Output

```python
import sys
from contextlib import contextmanager

@contextmanager
def redirect_output(filename):
    """আউটপুট ফাইলে Redirect"""
    original_stdout = sys.stdout
    with open(filename, "w") as file:
        sys.stdout = file
        try:
            yield
        finally:
            sys.stdout = original_stdout

# ব্যবহার
with redirect_output("output.txt"):
    print("This goes to file")
    print("This also goes to file")
```

৩০.৬.৪ লগিং টাইম

```python
import time
from contextlib import contextmanager

@contextmanager
def timed(name):
    start = time.perf_counter()
    try:
        yield
    finally:
        elapsed = time.perf_counter() - start
        print(f"{name}: {elapsed:.4f} seconds")

# ব্যবহার
with timed("sleep"):
    time.sleep(1)
# sleep: 1.0001 seconds

# Nested
with timed("outer"):
    time.sleep(0.5)
    with timed("inner"):
        time.sleep(0.5)
# inner: 0.5001 seconds
# outer: 1.0002 seconds
```

---

───────────

📝 সারাংশ (Summary)

· Context Manager রিসোর্স সেটআপ এবং ক্লিনআপের জন্য ব্যবহৃত হয়
· with স্টেটমেন্ট Context Manager ব্যবহার করে
· __enter__ Context-এ প্রবেশের সময় কল হয়
· __exit__ Context থেকে বের হওয়ার সময় কল হয়
· @contextmanager Generator দিয়ে Context Manager তৈরি করে
· Nested Context Managers একাধিক Context Manager ব্যবহার করা যায়
· Exception Handling: __exit__-এ Exception হ্যান্ডেল করা যায়

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
__exit__-এ Exception ইগনোর Exception Propagate বা হ্যান্ডেল করুন
yield-এর পর Cleanup ভুলে যাওয়া finally ব্যবহার করুন
Nested Context Manager-এ ভুল সঠিক অর্ডার মেনে চলুন
with-এ as ভুলে যাওয়া দরকার হলে as ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. @contextmanager ব্যবহার করুন: Custom Context Manager সহজে তৈরি করতে।

```python
from contextlib import contextmanager

@contextmanager
def my_context():
    # Setup
    try:
        yield
    finally:
        # Cleanup
```

২. Nested Context Manager-এ এক লাইন ব্যবহার করুন: জটিলতা কমাতে।

```python
with open("input.txt") as inf, open("output.txt", "w") as outf:
    data = inf.read()
    outf.write(data)
```

৩. Exception Handle করুন: __exit__ বা @contextmanager-এ Exception হ্যান্ডেল করুন।

---

🏋️ ব্যায়াম (Exercises)

১. ফাইল খোলার জন্য Context Manager তৈরি করুন (Class-ভিত্তিক)।

২. @contextmanager ব্যবহার করে ফাইল খোলার Context Manager তৈরি করুন।

৩. টাইমার Context Manager তৈরি করুন।

৪. ডিরেক্টরি পরিবর্তনের Context Manager তৈরি করুন।

৫. ডেটাবেস ট্রানজেকশন Context Manager তৈরি করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: রিসোর্স ম্যানেজার

```python
import time
import sqlite3
from contextlib import contextmanager

class ResourceManager:
    """Resource Manager with Context Managers"""
    
    @staticmethod
    @contextmanager
    def file_manager(filename, mode):
        """File Manager"""
        print(f"Opening {filename} in {mode} mode")
        file = open(filename, mode)
        try:
            yield file
        finally:
            print(f"Closing {filename}")
            file.close()
    
    @staticmethod
    @contextmanager
    def timer(name):
        """Timer"""
        print(f"Starting {name}")
        start = time.perf_counter()
        try:
            yield
        finally:
            elapsed = time.perf_counter() - start
            print(f"{name} took {elapsed:.4f} seconds")
    
    @staticmethod
    @contextmanager
    def database(db_name):
        """Database Connection"""
        print(f"Connecting to {db_name}")
        conn = sqlite3.connect(db_name)
        cursor = conn.cursor()
        try:
            yield cursor
            conn.commit()
            print("Changes committed")
        except Exception as e:
            conn.rollback()
            print(f"Rolled back: {e}")
            raise
        finally:
            print(f"Closing {db_name}")
            conn.close()
    
    @staticmethod
    @contextmanager
    def transaction(cursor):
        """Database Transaction"""
        try:
            yield cursor
        except Exception:
            cursor.connection.rollback()
            raise

# ব্যবহার
print("=" * 50)
print("FILE MANAGER")
print("=" * 50)
with ResourceManager.file_manager("data.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write("Python Context Managers")

print("\n" + "=" * 50)
print("TIMER")
print("=" * 50)
with ResourceManager.timer("sleep"):
    time.sleep(1)

print("\n" + "=" * 50)
print("DATABASE")
print("=" * 50)
with ResourceManager.database("test.db") as cursor:
    cursor.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)")
    cursor.execute("INSERT INTO users (name) VALUES ('John')")
    cursor.execute("INSERT INTO users (name) VALUES ('Alice')")
    
    cursor.execute("SELECT * FROM users")
    for row in cursor.fetchall():
        print(row)
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Context Managers:

Skillion একটি Django প্রকল্প। Django-তে Context Managers ব্যবহার করা হয়:

১. ডেটাবেস ট্রানজেকশন:

```python
# utils.py
from django.db import transaction
from contextlib import contextmanager

@contextmanager
def atomic_transaction():
    """Atomic Database Transaction"""
    try:
        with transaction.atomic():
            yield
    except Exception as e:
        print(f"Transaction error: {e}")
        raise

# views.py
def enroll_student(request, course_id):
    with atomic_transaction():
        course = Course.objects.select_for_update().get(id=course_id)
        if course.available_seats > 0:
            Enrollment.objects.create(
                student=request.user.student,
                course=course
            )
            course.available_seats -= 1
            course.save()
        else:
            raise ValueError("No seats available")
    return redirect('dashboard')
```

২. ক্যাশ ক্লিনআপ:

```python
# utils.py
from django.core.cache import cache
from contextlib import contextmanager

@contextmanager
def cache_context(key_prefix):
    """Cache Context Manager"""
    try:
        yield
    finally:
        # Cleanup cache
        cache.delete_pattern(f"{key_prefix}_*")

# views.py
def update_course(request, course_id):
    with cache_context("course"):
        course = Course.objects.get(id=course_id)
        # Update course
        course.save()
        # Cache automatically cleared
    return redirect('course_detail', course_id=course_id)
```

৩. ফাইল আপলোড:

```python
# utils.py
import os
from contextlib import contextmanager

@contextmanager
def temp_file(file_path):
    """Temporary File Manager"""
    try:
        yield file_path
    finally:
        if os.path.exists(file_path):
            os.remove(file_path)
            print(f"Removed temp file: {file_path}")

# views.py
def process_upload(request):
    if request.method == 'POST':
        uploaded_file = request.FILES['file']
        temp_path = f"/tmp/{uploaded_file.name}"
        
        with open(temp_path, 'wb+') as destination:
            for chunk in uploaded_file.chunks():
                destination.write(chunk)
        
        with temp_file(temp_path) as file_path:
            # Process file
            result = process_file(file_path)
            return JsonResponse({'result': result})
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Context Manager কী?

উত্তর: Context Manager হলো একটি Object যা with স্টেটমেন্টের সাথে ব্যবহার করা হয়। এটি রিসোর্স সেটআপ এবং ক্লিনআপের জন্য ব্যবহৃত হয়।

---

প্রশ্ন ২: __enter__ এবং __exit__ কী করে?

উত্তর: __enter__ Context-এ প্রবেশের সময় কল হয় (Setup), __exit__ Context থেকে বের হওয়ার সময় কল হয় (Cleanup)।

---

প্রশ্ন ৩: @contextmanager কী?

উত্তর: @contextmanager একটি ডেকোরেটর যা Generator দিয়ে Context Manager তৈরি করে। yield-এর আগে Setup, পরে Cleanup।

---

প্রশ্ন ৪: with স্টেটমেন্ট কেন ব্যবহার করবেন?

উত্তর: with রিসোর্স স্বয়ংক্রিয়ভাবে ক্লিনআপ করে, Exception হ্যান্ডেল করে, এবং কোড ক্লিনার করে।

---

প্রশ্ন ৫: __exit__-এ Exception কীভাবে হ্যান্ডেল করবেন?

উত্তর: __exit__-এ exc_type, exc_val, exc_tb প্যারামিটার পায়। False রিটার্ন করলে Exception Propagate হয়, True রিটার্ন করলে ইগনোর হয়।

---

প্রশ্ন ৬: Nested Context Manager কী?

উত্তর: Nested Context Manager হলো একাধিক Context Manager একসাথে ব্যবহার করা। যেমন: with A as a, B as b: বা নেস্টেড with।

---

প্রশ্ন ৭: Context Manager-এর ব্যবহারিক প্রয়োগ কী?

উত্তর: ফাইল অপারেশন, ডেটাবেস কানেকশন, লকিং, ট্রানজেকশন, টাইমার, ডিরেক্টরি পরিবর্তন, রিডাইরেক্ট আউটপুট।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ৩০ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 30 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩১-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই