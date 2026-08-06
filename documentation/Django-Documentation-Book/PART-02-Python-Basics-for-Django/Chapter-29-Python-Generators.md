অধ্যায় ২৯: Python Generators

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Decorators সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Generators (জেনারেটর) সম্পর্কে জানবো। Generators হলো Python-এর একটি অত্যন্ত শক্তিশালী এবং মেমোরি-দক্ষ (Memory-Efficient) ফিচার যা Iterators (ইটারেটর) তৈরি করতে ব্যবহৃত হয়। Django-তে Generators ব্যাপকভাবে ব্যবহৃত হয়—বড় ডেটাসেট প্রসেসিং, স্ট্রিমিং রেসপন্স, ব্যাচ অপারেশন—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Generators সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Generator কী এবং কেন এটি দরকার
• Generator Function তৈরি করা (yield)
• Generator Expression
• next() ফাংশন
• send() মেথড
• throw() মেথড
• close() মেথড
• Generator-এর মেমোরি দক্ষতা
• Generator-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২৯.১ Generator কী?

২৯.১.১ Generator-এর সংজ্ঞা

Generator (জেনারেটর) হলো একটি বিশেষ ধরনের Iterator (ইটারেটর) যা yield কীওয়ার্ড ব্যবহার করে তৈরি করা হয়। Generator ফাংশন চালানোর সময় একটি Generator Object রিটার্ন করে যা Lazy Evaluation (প্রয়োজন অনুযায়ী মান তৈরি) করে।

সহজ ভাষায়: Generator হলো একটি ফাংশন যা একাধিক মান তৈরি করতে পারে, কিন্তু সব মান একসাথে মেমোরিতে সংরক্ষণ করে না। এটি যখনই প্রয়োজন তখনই পরবর্তী মান তৈরি করে।

২৯.১.২ Generator-এর সাদৃশ্য (Analogy)

Generator বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি বই আছে। আপনি পুরো বই একসাথে পড়ার পরিবর্তে পৃষ্ঠা বাই পৃষ্ঠা পড়েন। প্রতিটি পৃষ্ঠা পড়ার পর আপনি পরবর্তী পৃষ্ঠায় যান। Generator ঠিক তেমনই—এটি একবারে একটি মান তৈরি করে, প্রয়োজনে পরবর্তী মান তৈরি করে।

২৯.১.৩ কেন Generator দরকার?

Generator দরকার কারণ:

১. মেমোরি দক্ষতা (Memory Efficiency): সব মান একসাথে মেমোরিতে সংরক্ষণ করে না।

২. Lazy Evaluation: প্রয়োজন না হলে মান তৈরি করে না।

৩. ইনফিনিট সিকোয়েন্স: অসীম সিকোয়েন্স তৈরি করা যায়।

৪. পারফরম্যান্স: বড় ডেটাসেট প্রসেসিংয়ে দ্রুত।

---

২৯.2 Generator Function তৈরি করা (yield)

২৯.২.১ yield কী?

yield কীওয়ার্ড Generator Function-এ মান রিটার্ন (Return) করে এবং ফাংশনের স্টেট (State) সংরক্ষণ করে। পরবর্তী বার ফাংশন কল করলে যেখানে থেমেছিল সেখান থেকে শুরু করে।

```python
# Generator Function
def count_up_to(n):
    i = 0
    while i < n:
        yield i
        i += 1

# Generator Object তৈরি
gen = count_up_to(5)

# Generator ব্যবহার
for num in gen:
    print(num)
# 0
# 1
# 2
# 3
# 4
```

২৯.২.2 yield-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-5: def count_up_to(n):
─────────────────────────────────

🔍 উদ্দেশ্য: Generator Function তৈরি করার জন্য
⚙️ কী করে: yield দিয়ে মান তৈরি করে
⚠️ না থাকলে: Generator থাকত না

───────────
Line 1: def count_up_to(n):
─────────────────────────────

🔍 উদ্দেশ্য: ফাংশন ডিফাইন করার জন্য
⚙️ কী করে: n প্যারামিটার নেয়

───────────
Line 2: i = 0
─────────────────

🔍 উদ্দেশ্য: কাউন্টার শুরু করার জন্য
⚙️ কী করে: i-তে ০ অ্যাসাইন করে

───────────
Line 3: while i < n:
───────────────────────

🔍 উদ্দেশ্য: লুপ চালানোর জন্য
⚙️ কী করে: i < n পর্যন্ত চলতে থাকে

───────────
Line 4: yield i
───────────────────

🔍 উদ্দেশ্য: মান রিটার্ন করার জন্য
⚙️ কী করে: i-এর মান রিটার্ন করে এবং স্টেট সংরক্ষণ করে
⚠️ না থাকলে: Generator হতো না

───────────
Word 1: yield
━━━━━━━━━━━━━━━
অর্থ: "উত্পাদন করা"
উদ্দেশ্য: Generator-এ মান তৈরি করার জন্য
Grammar: yield value

───────────
Line 5: i += 1
─────────────────

🔍 উদ্দেশ্য: কাউন্টার ইনক্রিমেন্ট করার জন্য
⚙️ কী করে: পরবর্তী Iteration-এর জন্য প্রস্তুত করে

───────────
Lines 7-8: gen = count_up_to(5)
───────────────────────────────────

🔍 উদ্দেশ্য: Generator Object তৈরি করার জন্য
⚙️ কী করে: ফাংশন কল করে Generator Object পায়

───────────
Lines 10-11: for num in gen:
───────────────────────────────

🔍 উদ্দেশ্য: Generator থেকে মান নেওয়ার জন্য
⚙️ কী করে: প্রতিটি yield-এর মান পায়

২৯.২.3 Generator-এর স্টেট সংরক্ষণ

```python
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
print(next(fib))  # 0
print(next(fib))  # 1
print(next(fib))  # 1
print(next(fib))  # 2
print(next(fib))  # 3
print(next(fib))  # 5
```

---

২৯.3 Generator Expression

২৯.৩.১ Generator Expression কী?

Generator Expression হলো List Comprehension-এর মতো, কিন্তু বন্ধনী () ব্যবহার করে তৈরি করা হয়। এটি Lazy Evaluation করে এবং মেমোরি দক্ষ।

```python
# List Comprehension (সব মান মেমোরিতে)
squares_list = [x**2 for x in range(10)]
print(squares_list)  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Generator Expression (মেমোরি দক্ষ)
squares_gen = (x**2 for x in range(10))
print(squares_gen)  # <generator object <genexpr> at 0x...>

# Generator ব্যবহার
for num in squares_gen:
    print(num, end=" ")
# 0 1 4 9 16 25 36 49 64 81
```

২৯.৩.2 Generator Expression-এর ব্যবহার

```python
# বড় ডেটাসেটের জন্য
large_gen = (x**2 for x in range(1000000))  # মেমোরি কম নেয়
# large_list = [x**2 for x in range(1000000)]  # মেমোরি বেশি নেয়

# শর্ত সহ Generator Expression
even_gen = (x for x in range(20) if x % 2 == 0)
for num in even_gen:
    print(num, end=" ")
# 0 2 4 6 8 10 12 14 16 18

# Nested Generator Expression
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened = (item for row in matrix for item in row)
for num in flattened:
    print(num, end=" ")
# 1 2 3 4 5 6 7 8 9
```

২৯.৩.3 Generator Expression vs List Comprehension

দিক List Comprehension Generator Expression
সিনট্যাক্স [expr for x in iter] (expr for x in iter)
মেমোরি সব মান সংরক্ষণ করে Lazy Evaluation
পারফরম্যান্স ধীর (বড় ডেটার জন্য) দ্রুত (বড় ডেটার জন্য)
পুনরায় ব্যবহার পুনরায় ব্যবহার করা যায় একবার ব্যবহার করা যায়
ইনডেক্স ইনডেক্স দিয়ে অ্যাক্সেস ইনডেক্স নেই

---

২৯.4 next() ফাংশন

২৯.৪.১ next() কী?

next() ফাংশন Generator-এর পরবর্তী মান নিয়ে আসে। Generator শেষ হলে StopIteration Exception Raise হয়।

```python
def count_up_to(n):
    i = 0
    while i < n:
        yield i
        i += 1

gen = count_up_to(3)

print(next(gen))  # 0
print(next(gen))  # 1
print(next(gen))  # 2
# print(next(gen))  # StopIteration

# StopIteration এড়ানোর জন্য
try:
    print(next(gen))
except StopIteration:
    print("Generator exhausted")
```

২৯.৪.2 next() with Default Value

```python
gen = count_up_to(3)

print(next(gen, "No more"))  # 0
print(next(gen, "No more"))  # 1
print(next(gen, "No more"))  # 2
print(next(gen, "No more"))  # No more (Default Value)
```

---

২৯.5 send() মেথড

২৯.৫.১ send() কী?

send() মেথড Generator-এ মান পাঠাতে (Send) পারে। এটি Generator-এর ভিতরে yield এক্সপ্রেশনের মাধ্যমে মান গ্রহণ করে।

```python
def echo():
    while True:
        received = yield
        print(f"Received: {received}")

gen = echo()
next(gen)  # Generator শুরু (yield পর্যন্ত)
gen.send("Hello")  # Received: Hello
gen.send("World")  # Received: World
gen.send("Python")  # Received: Python
```

২৯.৫.2 send() with Value

```python
def accumulator():
    total = 0
    while True:
        value = yield total
        total += value

acc = accumulator()
print(next(acc))  # 0 (Initialize)
print(acc.send(5))   # 5
print(acc.send(10))  # 15
print(acc.send(20))  # 35
```

---

২৯.6 throw() মেথড

২৯.৬.১ throw() কী?

throw() মেথড Generator-এ Exception পাঠাতে (Throw) পারে।

```python
def generator_with_exception():
    try:
        yield 1
        yield 2
    except ValueError:
        print("Caught ValueError")
        yield 3
    yield 4

gen = generator_with_exception()
print(next(gen))  # 1
print(next(gen))  # 2
print(gen.throw(ValueError))  # Caught ValueError / 3
print(next(gen))  # 4
```

---

২৯.7 close() মেথড

২৯.৭.১ close() কী?

close() মেথড Generator বন্ধ (Close) করে। এরপর Generator ব্যবহার করা যায় না।

```python
def simple_generator():
    try:
        yield 1
        yield 2
        yield 3
    except GeneratorExit:
        print("Generator closed")
        raise

gen = simple_generator()
print(next(gen))  # 1
print(next(gen))  # 2
gen.close()       # Generator closed
# print(next(gen))  # StopIteration
```

---

২৯.8 Generator-এর মেমোরি দক্ষতা

২৯.৮.১ মেমোরি তুলনা

```python
import sys

# List (সব মান মেমোরিতে)
def squares_list(n):
    return [i**2 for i in range(n)]

# Generator (Lazy Evaluation)
def squares_gen(n):
    for i in range(n):
        yield i**2

# তুলনা
n = 1000000

list_memory = sys.getsizeof(squares_list(n))
gen_memory = sys.getsizeof(squares_gen(n))

print(f"List memory: {list_memory} bytes")
print(f"Generator memory: {gen_memory} bytes")
print(f"Memory saved: {list_memory - gen_memory} bytes")
# List memory: 8,000,000+ bytes
# Generator memory: 112 bytes (প্রায়)

# পারফরম্যান্স তুলনা
import time

start = time.time()
list_result = sum(squares_list(n))
list_time = time.time() - start

start = time.time()
gen_result = sum(squares_gen(n))
gen_time = time.time() - start

print(f"List time: {list_time:.4f}s")
print(f"Generator time: {gen_time:.4f}s")
```

২৯.৮.২ ইনফিনিট সিকোয়েন্স

```python
# Infinite Fibonacci (List-এ সম্ভব নয়)
def infinite_fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = infinite_fibonacci()

# প্রথম ১০টি Fibonacci সংখ্যা
for i in range(10):
    print(next(fib), end=" ")
# 0 1 1 2 3 5 8 13 21 34
```

---

২৯.9 Generator-এর ব্যবহারিক উদাহরণ

২৯.৯.১ বড় ফাইল পড়া

```python
def read_large_file(file_path):
    """বড় ফাইল লাইন বাই লাইন পড়ে (মেমোরি দক্ষ)"""
    with open(file_path, 'r') as file:
        for line in file:
            yield line.strip()

# ব্যবহার
def process_large_file(file_path):
    total_lines = 0
    total_chars = 0
    
    for line in read_large_file(file_path):
        total_lines += 1
        total_chars += len(line)
        
        # প্রতি ১০০০ লাইনে প্রগ্রেস দেখান
        if total_lines % 1000 == 0:
            print(f"Processed {total_lines} lines")
    
    print(f"Total lines: {total_lines}")
    print(f"Total characters: {total_chars}")

# process_large_file("large_data.txt")
```

২৯.৯.২ ডেটা স্ট্রিমিং

```python
import random
import time

def data_stream():
    """Real-time ডেটা স্ট্রিম"""
    while True:
        yield {
            'timestamp': time.time(),
            'value': random.randint(1, 100),
            'status': random.choice(['active', 'idle', 'error'])
        }

# ব্যবহার
stream = data_stream()
for i in range(10):
    data = next(stream)
    print(f"Time: {data['timestamp']:.2f}, Value: {data['value']}, Status: {data['status']}")
    time.sleep(0.5)
```

২৯.৯.৩ পেজিনেশন

```python
def paginate(data, page_size=10):
    """ডেটা পেজিনেট করে"""
    for i in range(0, len(data), page_size):
        yield data[i:i + page_size]

# ব্যবহার
data = list(range(1, 101))  # ১ থেকে ১০০

for page_num, page in enumerate(paginate(data, 20), 1):
    print(f"Page {page_num}: {page[:5]}... ({len(page)} items)")
```

---

───────────

📝 সারাংশ (Summary)

· Generator হলো বিশেষ Iterator যা yield দিয়ে তৈরি হয়
· yield মান রিটার্ন করে এবং স্টেট সংরক্ষণ করে
· Generator Expression (expr for x in iter) দিয়ে তৈরি হয়
· next() পরবর্তী মান নিয়ে আসে
· send() Generator-এ মান পাঠায়
· throw() Generator-এ Exception পাঠায়
· close() Generator বন্ধ করে
· Memory Efficient: সব মান একসাথে মেমোরিতে রাখে না
· Lazy Evaluation: প্রয়োজন না হলে মান তৈরি করে না

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Generator পুনরায় ব্যবহার Generator একবার ব্যবহার করা যায়
next() ভুলে যাওয়া Generator শুরু করতে next() দরকার
Generator Expression-এ [] ব্যবহার () ব্যবহার করুন
yield এবং return গুলিয়ে ফেলা yield দিয়ে মান তৈরি, return দিয়ে শেষ

---

💡 পেশাদার টিপস (Professional Tips)

১. বড় ডেটাসেটের জন্য Generator ব্যবহার করুন: মেমোরি বাঁচাতে।

```python
# ❌ খারাপ (বড় ডেটাসেট)
data = [process(item) for item in large_dataset]

# ✅ ভালো
data = (process(item) for item in large_dataset)
```

২. Generator Expression ব্যবহার করুন: List Comprehension-এর পরিবর্তে।

3. yield from ব্যবহার করুন: অন্য Generator থেকে মান নিতে।

```python
def generator1():
    yield 1
    yield 2

def generator2():
    yield from generator1()  # 1, 2
    yield 3
    yield 4

for num in generator2():
    print(num)  # 1 2 3 4
```

---

🏋️ ব্যায়াম (Exercises)

১. ০ থেকে n পর্যন্ত সংখ্যা তৈরি করে এমন Generator তৈরি করুন।

২. Fibonacci সংখ্যা তৈরি করে এমন Generator তৈরি করুন।

৩. বড় ফাইল পড়ার জন্য Generator তৈরি করুন।

৪. Generator Expression ব্যবহার করে ১-১০ পর্যন্ত বর্গের Generator তৈরি করুন।

৫. send() ব্যবহার করে Accumulator Generator তৈরি করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ডেটা প্রসেসিং পাইপলাইন

```python
# Data Processing Pipeline with Generators
import time
import random

def read_data_source():
    """ডেটা সোর্স থেকে ডেটা পড়ে"""
    data = [
        {"id": i, "value": random.randint(1, 100), "timestamp": time.time()}
        for i in range(20)
    ]
    for item in data:
        time.sleep(0.1)  # সিমুলেট
        yield item

def filter_data(generator, min_value=50):
    """ডেটা ফিল্টার করে"""
    for item in generator:
        if item["value"] >= min_value:
            yield item

def transform_data(generator):
    """ডেটা ট্রান্সফর্ম করে"""
    for item in generator:
        item["processed"] = item["value"] * 2
        item["timestamp_readable"] = time.ctime(item["timestamp"])
        yield item

def aggregate_data(generator):
    """ডেটা এগ্রিগেট করে"""
    total = 0
    count = 0
    for item in generator:
        total += item["value"]
        count += 1
        yield item
    
    print(f"\nAggregation: {count} items, Total: {total}, Average: {total/count:.2f}")

def process_data():
    """Complete Data Pipeline"""
    print("Starting Data Processing Pipeline...")
    print("-" * 50)
    
    # Pipeline Chain
    pipeline = read_data_source()
    pipeline = filter_data(pipeline, min_value=30)
    pipeline = transform_data(pipeline)
    pipeline = aggregate_data(pipeline)
    
    # Process
    for item in pipeline:
        print(f"ID: {item['id']}, Value: {item['value']}, Processed: {item['processed']}")

process_data()
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Generators:

Skillion একটি Django প্রকল্প। Django-তে Generators ব্যবহার করা হয়:

১. বড় ডেটাসেট প্রসেসিং:

```python
# utils.py
def get_students_batch(course_id, batch_size=100):
    """শিক্ষার্থীদের ব্যাচ আকারে নিয়ে আসে"""
    students = Student.objects.filter(course_id=course_id).iterator()
    batch = []
    for student in students:
        batch.append(student)
        if len(batch) >= batch_size:
            yield batch
            batch = []
    if batch:
        yield batch

# views.py
def export_students(request, course_id):
    response = HttpResponse(content_type='text/csv')
    response['Content-Disposition'] = f'attachment; filename="students.csv"'
    
    writer = csv.writer(response)
    writer.writerow(['Name', 'Email', 'Grade'])
    
    for batch in get_students_batch(course_id):
        for student in batch:
            writer.writerow([student.name, student.email, student.grade])
    
    return response
```

২. Streaming Response:

```python
# views.py
def stream_courses(request):
    def event_stream():
        for course in Course.objects.filter(is_active=True).iterator():
            data = {
                'id': course.id,
                'title': course.title,
                'price': str(course.price)
            }
            yield f"data: {json.dumps(data)}\n\n"
            time.sleep(0.5)
    
    return StreamingHttpResponse(event_stream(), content_type='text/event-stream')
```

৩. Bulk Operations:

```python
# management/commands/update_courses.py
def update_courses_in_batches():
    courses = Course.objects.filter(is_active=True).iterator()
    
    batch = []
    for course in courses:
        # Process course
        course.price = course.price * 1.1  # ১০% বাড়ান
        batch.append(course)
        
        if len(batch) >= 100:
            Course.objects.bulk_update(batch, ['price'])
            batch = []
    
    if batch:
        Course.objects.bulk_update(batch, ['price'])
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Generator কী?

উত্তর: Generator হলো বিশেষ Iterator যা yield দিয়ে তৈরি হয়। এটি Lazy Evaluation করে এবং মেমোরি দক্ষ।

---

প্রশ্ন ২: yield এবং return-এর মধ্যে পার্থক্য কী?

উত্তর: yield মান রিটার্ন করে এবং স্টেট সংরক্ষণ করে (Generator)। return ফাংশন শেষ করে এবং মান রিটার্ন করে।

---

প্রশ্ন ৩: Generator Expression এবং List Comprehension-এর মধ্যে পার্থক্য কী?

উত্তর: Generator Expression (expr for x in iter) Lazy Evaluation করে (মেমোরি দক্ষ)। List Comprehension [expr for x in iter] সব মান মেমোরিতে সংরক্ষণ করে।

---

প্রশ্ন ৪: next() কী করে?

উত্তর: next() Generator-এর পরবর্তী মান নিয়ে আসে। শেষ হলে StopIteration Exception Raise হয়।

---

প্রশ্ন ৫: send() কী করে?

উত্তর: send() Generator-এ মান পাঠায়। Generator-এর ভিতরে yield এক্সপ্রেশনের মাধ্যমে মান গ্রহণ করে।

---

প্রশ্ন ৬: Generator কেন মেমোরি দক্ষ?

উত্তর: Generator সব মান একসাথে মেমোরিতে সংরক্ষণ করে না। এটি যখনই প্রয়োজন তখনই মান তৈরি করে (Lazy Evaluation)। বড় ডেটাসেট প্রসেসিংয়ের জন্য খুব ভালো।

---

প্রশ্ন ৭: Generator-এ close() কী করে?

উত্তর: close() Generator বন্ধ করে। এরপর Generator ব্যবহার করা যায় না। GeneratorExit Exception Raise হয়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২৯ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 29 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ৩০-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই