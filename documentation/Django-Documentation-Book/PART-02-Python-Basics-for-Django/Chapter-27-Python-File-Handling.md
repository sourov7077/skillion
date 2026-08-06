অধ্যায় ২৭: Python File Handling

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Exception Handling সম্পর্কে বিস্তারিত জানলাম। এখন আমরা File Handling (ফাইল হ্যান্ডলিং) সম্পর্কে জানবো। File Handling হলো প্রোগ্রামিংয়ের একটি গুরুত্বপূর্ণ ধারণা যা ফাইল (File) থেকে ডেটা পড়া এবং ফাইলে ডেটা লেখা সম্ভব করে। Django-তে File Handling ব্যাপকভাবে ব্যবহৃত হয়—Static Files, Media Files, Log Files, Configuration Files—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর File Handling সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• File কী এবং কেন এটি দরকার
• File Open করা (open())
• File Read করা (read, readline, readlines)
• File Write করা (write, writelines)
• File Append করা
• File Close করা (close())
• with Statement (Context Manager)
• File Modes (r, w, a, x, t, b)
• File Positions (seek, tell)
• File and Directory Operations (os, shutil)
• CSV File Handling
• JSON File Handling
• File Handling-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২৭.১ File কী?

২৭.১.১ File-এর সংজ্ঞা

File (ফাইল) হলো ডেটার একটি সংগ্রহ যা কম্পিউটারের স্টোরেজে (হার্ড ড্রাইভ, SSD) সংরক্ষিত থাকে। Python-এ File Handling দিয়ে আমরা ফাইল থেকে ডেটা পড়তে (Read) এবং ফাইলে ডেটা লিখতে (Write) পারি।

সহজ ভাষায়: File হলো একটি ডকুমেন্ট বা ডেটা স্টোরেজ যেখানে আপনি তথ্য সংরক্ষণ করতে পারেন এবং পরে পড়তে পারেন।

২৭.১.২ File-এর সাদৃশ্য (Analogy)

File বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনার কাছে একটি নোটবুক আছে। আপনি এতে লেখা রাখতে পারেন, পরে পড়তে পারেন, বা নতুন লেখা যোগ করতে পারেন। নোটবুক হলো File-এর মতো—এটি ডেটা সংরক্ষণের একটি মাধ্যম।

File ঠিক তেমনই—এটি ডেটা সংরক্ষণ ও পুনরুদ্ধারের একটি উপায়।

২৭.১.৩ কেন File Handling দরকার?

File Handling দরকার কারণ:

১. ডেটা সংরক্ষণ: প্রোগ্রাম চলাকালীন ডেটা ফাইলে সংরক্ষণ করা যায়।

২. ডেটা পুনরুদ্ধার: ফাইল থেকে ডেটা পড়ে প্রোগ্রামে আনা যায়।

৩. ডেটা শেয়ারিং: ফাইলের মাধ্যমে ডেটা অন্য প্রোগ্রামের সাথে শেয়ার করা যায়।

৪. কনফিগারেশন: সেটিংস এবং কনফিগারেশন ফাইলে সংরক্ষণ করা যায়।

৫. লগিং: প্রোগ্রামের কার্যকলাপ লগ ফাইলে সংরক্ষণ করা যায়।

---

২৭.2 File Open করা (open())

২৭.২.১ open() ফাংশন

open() ফাংশন দিয়ে ফাইল খোলা হয়। এটি একটি ফাইল অবজেক্ট (File Object) রিটার্ন করে।

```python
# ফাইল ওপেন করা
file = open("data.txt", "r")  # Read Mode
content = file.read()
print(content)
file.close()  # ফাইল বন্ধ করা
```

২৭.২.২ open() ফাংশন-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: file = open("data.txt", "r")
─────────────────────────────────────────

🔍 উদ্দেশ্য: ফাইল খোলার জন্য
⚙️ কী করে: data.txt ফাইলটি Read Mode-এ খোলে
⚠️ না থাকলে: ফাইল অ্যাক্সেস করা যেত না

───────────
Word 1: file
━━━━━━━━━━━━━━━
অর্থ: ফাইল অবজেক্ট
উদ্দেশ্য: ফাইল রেফারেন্স সংরক্ষণের জন্য

───────────
Word 2: =
━━━━━━━━━━━━━━━
অর্থ: অ্যাসাইনমেন্ট অপারেটর

───────────
Word 3: open
━━━━━━━━━━━━━━━
অর্থ: "খোলা"
উদ্দেশ্য: ফাইল খোলার জন্য
Grammar: open(filename, mode)

───────────
Word 4: ("data.txt", "r")
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: ফাইলের নাম এবং মোড
উদ্দেশ্য: কোন ফাইল এবং কীভাবে খুলতে হবে তা নির্ধারণ করে

───────────
Word 5: "data.txt"
━━━━━━━━━━━━━━━━━━
অর্থ: ফাইলের নাম
উদ্দেশ্য: কোন ফাইল খুলতে হবে তা নির্ধারণ করে

───────────
Word 6: "r"
━━━━━━━━━━━━━━
অর্থ: Read Mode
উদ্দেশ্য: ফাইল পড়ার জন্য খোলা

───────────
Line 2: content = file.read()
─────────────────────────────────

🔍 উদ্দেশ্য: ফাইলের কন্টেন্ট পড়ার জন্য
⚙️ কী করে: পুরো ফাইল পড়ে content-এ সংরক্ষণ করে

───────────
Line 3: file.close()
───────────────────────

🔍 উদ্দেশ্য: ফাইল বন্ধ করার জন্য
⚙️ কী করে: ফাইল রিসোর্স মুক্ত করে
⚠️ না থাকলে: Memory Leak হতে পারে

২৭.২.3 File Modes

Mode বিবরণ ব্যবহার
r Read (পড়া) ফাইল থেকে পড়ার জন্য
w Write (লেখা) ফাইলে লেখার জন্য (পুরোনো ডেটা মুছে)
a Append (যোগ) ফাইলের শেষে যোগ করার জন্য
x Exclusive Create নতুন ফাইল তৈরি (যদি থাকে Error)
t Text Mode টেক্সট ফাইলের জন্য (ডিফল্ট)
b Binary Mode বাইনারি ফাইলের জন্য
r+ Read and Write পড়া ও লেখা দুটোই
w+ Write and Read লেখা ও পড়া দুটোই (পুরোনো মুছে)
a+ Append and Read যোগ ও পড়া

```python
# বিভিন্ন Mode-এ ফাইল খোলা
file1 = open("data.txt", "r")   # Read
file2 = open("data.txt", "w")   # Write (পুরোনো মুছে)
file3 = open("data.txt", "a")   # Append
file4 = open("new.txt", "x")    # Exclusive Create
file5 = open("data.txt", "rb")  # Binary Read
file6 = open("data.txt", "rt")  # Text Read (ডিফল্ট)
```

---

২৭.3 File Read করা

২৭.৩.১ read() - পুরো ফাইল পড়া

```python
# পুরো ফাইল পড়া
file = open("data.txt", "r")
content = file.read()
print(content)
file.close()

# নির্দিষ্ট সংখ্যক অক্ষর পড়া
file = open("data.txt", "r")
content = file.read(10)  # প্রথম ১০ অক্ষর
print(content)
file.close()
```

২৭.৩.২ readline() - একটি লাইন পড়া

```python
# একটি লাইন পড়া
file = open("data.txt", "r")
line1 = file.readline()   # প্রথম লাইন
line2 = file.readline()   # দ্বিতীয় লাইন
print(line1, end="")
print(line2, end="")
file.close()

# সব লাইন পড়া (Loop দিয়ে)
file = open("data.txt", "r")
for line in file:
    print(line, end="")
file.close()
```

২৭.৩.৩ readlines() - সব লাইন পড়া (লিস্টে)

```python
# সব লাইন লিস্টে পড়া
file = open("data.txt", "r")
lines = file.readlines()  # লিস্ট
for line in lines:
    print(line, end="")
file.close()

# লাইন সংখ্যা
print(f"Total lines: {len(lines)}")
```

২৭.৩.4 File Read-এর উদাহরণ

```python
# data.txt
# Hello World
# Python Programming
# File Handling

# পড়ার বিভিন্ন উপায়
with open("data.txt", "r") as file:
    # পুরো ফাইল
    content = file.read()
    print("Full content:")
    print(content)

with open("data.txt", "r") as file:
    # লাইন বাই লাইন
    print("Line by line:")
    for line in file:
        print(f"Line: {line.strip()}")

with open("data.txt", "r") as file:
    # লিস্টে
    lines = file.readlines()
    print(f"Total lines: {len(lines)}")
    for i, line in enumerate(lines, 1):
        print(f"{i}: {line.strip()}")
```

---

২৭.4 File Write করা

২৭.৪.১ write() - ফাইলে লেখা

```python
# ফাইলে লেখা (পুরোনো ডেটা মুছে)
file = open("output.txt", "w")
file.write("Hello, World!\n")
file.write("Python Programming\n")
file.close()

# একাধিক লাইন লেখা
file = open("output.txt", "w")
file.write("Line 1\n")
file.write("Line 2\n")
file.write("Line 3\n")
file.close()
```

২৭.৪.২ writelines() - লিস্ট থেকে লেখা

```python
# লিস্ট থেকে লেখা
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]
file = open("output.txt", "w")
file.writelines(lines)
file.close()

# স্ট্রিং লিস্ট
data = ["Apple", "Banana", "Cherry"]
with open("fruits.txt", "w") as file:
    for fruit in data:
        file.write(f"{fruit}\n")
```

২৭.৪.৩ Append (যোগ) করা

```python
# ফাইলের শেষে যোগ করা
file = open("output.txt", "a")
file.write("Appended line 1\n")
file.write("Appended line 2\n")
file.close()

# with ব্যবহার করে Append
with open("output.txt", "a") as file:
    file.write("Appended with with\n")
```

---

২৭.5 with Statement (Context Manager)

২৭.৫.১ with কী?

with স্টেটমেন্ট ফাইল স্বয়ংক্রিয়ভাবে বন্ধ (Close) করে দেয়। এটি Exception হোক বা না হোক, ফাইল বন্ধ হয়।

```python
# with ব্যবহার
with open("data.txt", "r") as file:
    content = file.read()
    print(content)

# ফাইল স্বয়ংক্রিয়ভাবে বন্ধ হয়
# file.close() দরকার হয় না
```

২৭.৫.২ with-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: with open("data.txt", "r") as file:
─────────────────────────────────────────────────

🔍 উদ্দেশ্য: ফাইল খোলার জন্য (স্বয়ংক্রিয় বন্ধ)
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
অর্থ: ফাইল খোলার ফাংশন
উদ্দেশ্য: ফাইল অবজেক্ট তৈরি করার জন্য

───────────
Word 3: as file
━━━━━━━━━━━━━━━━
অর্থ: ফাইল অবজেক্টের নাম
উদ্দেশ্য: ফাইল রেফারেন্স সংরক্ষণের জন্য

───────────
Lines 2-3: content = file.read()
───────────────────────────────────
🔍 উদ্দেশ্য: ফাইল পড়ার জন্য
⚠️ না থাকলে: ফাইল বন্ধ হয়ে যেত

২৭.৫.3 with-এর বিভিন্ন ব্যবহার

```python
# একাধিক ফাইল
with open("input.txt", "r") as input_file, open("output.txt", "w") as output_file:
    content = input_file.read()
    output_file.write(content.upper())

# Exception-এর পরেও ফাইল বন্ধ হয়
try:
    with open("data.txt", "r") as file:
        content = file.read()
        raise ValueError("Something went wrong!")
except ValueError:
    print("Error occurred, but file is closed automatically")
    # ফাইল ইতিমধ্যে বন্ধ হয়েছে
```

---

২৭.6 File Positions (seek, tell)

২৭.৬.১ tell() - বর্তমান পজিশন

tell() ফাইলের বর্তমান পজিশন (Position) দেখায়।

```python
with open("data.txt", "r") as file:
    print(file.tell())  # 0 (শুরুতে)
    content = file.read(5)
    print(f"Read: {content}")
    print(f"Position: {file.tell()}")  # 5
```

২৭.৬.২ seek() - পজিশন পরিবর্তন

seek() ফাইলের পজিশন পরিবর্তন (Change) করে।

```python
with open("data.txt", "r") as file:
    # শুরুতে যাওয়া
    file.seek(0)
    print(file.read(5))  # প্রথম ৫ অক্ষর
    
    # ১০ নম্বর পজিশনে যাওয়া
    file.seek(10)
    print(file.read(5))  # ১০ থেকে ৫ অক্ষর
    
    # শেষ থেকে যাওয়া
    file.seek(0, 2)  # ২ = SEEK_END
    print(file.tell())  # ফাইলের আকার
```

২৭.৬.3 seek() - বিভিন্ন মোড

```python
# seek(offset, whence)
# whence: 0 = শুরু থেকে, 1 = বর্তমান থেকে, 2 = শেষ থেকে

with open("data.txt", "rb") as file:
    # শুরু থেকে ৫ পজিশন
    file.seek(5, 0)
    print(file.read(5))
    
    # বর্তমান থেকে ৩ পজিশন
    file.seek(3, 1)
    print(file.read(5))
    
    # শেষ থেকে -১০ পজিশন (শেষ থেকে ১০ অক্ষর আগে)
    file.seek(-10, 2)
    print(file.read(10))
```

---

২৭.7 File and Directory Operations

২৭.৭.১ os Module

os মডিউল দিয়ে ফাইল এবং ডিরেক্টরি অপারেশন করা যায়।

```python
import os

# বর্তমান ডিরেক্টরি
print(os.getcwd())  # Current Working Directory

# ডিরেক্টরি লিস্ট
print(os.listdir("."))  # Current Directory-এর ফাইল

# ফাইল আছে কিনা
print(os.path.exists("data.txt"))  # True/False

# ফাইল বা ডিরেক্টরি
print(os.path.isfile("data.txt"))  # True
print(os.path.isdir("data.txt"))   # False

# ফাইলের আকার
print(os.path.getsize("data.txt"))  # Bytes

# ফাইল রিনেম
os.rename("old.txt", "new.txt")

# ফাইল ডিলিট
os.remove("new.txt")

# ডিরেক্টরি তৈরি
os.mkdir("new_folder")

# ডিরেক্টরি ডিলিট
os.rmdir("new_folder")
```

২৭.৭.২ path Module

```python
import os

# পাথ জয়েন
path = os.path.join("folder", "subfolder", "file.txt")
print(path)  # folder/subfolder/file.txt

# ফাইলের নাম
print(os.path.basename("/path/to/file.txt"))  # file.txt

# ডিরেক্টরি নাম
print(os.path.dirname("/path/to/file.txt"))  # /path/to

# ফাইল এক্সটেনশন
filename = "data.txt"
print(os.path.splitext(filename))  # ('data', '.txt')

# Absolute Path
print(os.path.abspath("data.txt"))

# Real Path
print(os.path.realpath("data.txt"))
```

২৭.৭.৩ shutil Module

shutil মডিউল দিয়ে ফাইল কপি, মুভ, এবং আর্কাইভ করা যায়।

```python
import shutil

# ফাইল কপি
shutil.copy("source.txt", "destination.txt")

# ফাইল মুভ
shutil.move("source.txt", "new_location.txt")

# ডিরেক্টরি কপি
shutil.copytree("source_folder", "destination_folder")

# ডিরেক্টরি ডিলিট
shutil.rmtree("folder_to_delete")

# ফাইল সংকুচিত (ZIP)
shutil.make_archive("archive", "zip", "folder_to_compress")
```

---

২৭.8 CSV File Handling

২৭.৮.১ CSV কী?

CSV (Comma-Separated Values) হলো ডেটা সংরক্ষণের একটি সাধারণ ফরম্যাট। প্রতিটি লাইন একটি রেকর্ড এবং কলামগুলো কমা (,) দিয়ে আলাদা করা হয়।

২৭.৮.২ CSV Read করা

```python
import csv

# CSV পড়া
with open("students.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)  # ['Name', 'Age', 'Grade']
        # ['John', '25', 'A']
        # ['Alice', '22', 'B']

# Header সহ CSV পড়া
with open("students.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["Name"], row["Age"], row["Grade"])
```

২৭.৮.৩ CSV Write করা

```python
import csv

# CSV লেখা
data = [
    ["Name", "Age", "Grade"],
    ["John", 25, "A"],
    ["Alice", 22, "B"],
    ["Bob", 20, "C"]
]

with open("output.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(data)

# DictWriter ব্যবহার
data = [
    {"Name": "John", "Age": 25, "Grade": "A"},
    {"Name": "Alice", "Age": 22, "Grade": "B"}
]

with open("output.csv", "w", newline="") as file:
    fieldnames = ["Name", "Age", "Grade"]
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(data)
```

---

২৭.9 JSON File Handling

২৭.৯.১ JSON কী?

JSON (JavaScript Object Notation) হলো ডেটা বিনিময়ের একটি জনপ্রিয় ফরম্যাট। এটি Python Dictionary-এর মতো দেখতে।

২৭.৯.২ JSON Read করা

```python
import json

# JSON পড়া
with open("data.json", "r") as file:
    data = json.load(file)  # Python Dict
    print(data)
    print(data["name"])
    print(data["age"])

# JSON স্ট্রিং পড়া
json_string = '{"name": "John", "age": 25}'
data = json.loads(json_string)
print(data["name"])  # John
```

২৭.৯.৩ JSON Write করা

```python
import json

# JSON লেখা
data = {
    "name": "John",
    "age": 25,
    "city": "Dhaka",
    "courses": ["Python", "Django"]
}

with open("output.json", "w") as file:
    json.dump(data, file, indent=4)  # Indent দিয়ে সুন্দর

# JSON স্ট্রিং তৈরি
json_string = json.dumps(data, indent=4)
print(json_string)
```

---

২৭.10 File Handling-এর ব্যবহারিক উদাহরণ

২৭.১০.১ নোট টেকার

```python
# Simple Note Taker
class NoteTaker:
    def __init__(self, filename="notes.txt"):
        self.filename = filename
    
    def add_note(self, note):
        with open(self.filename, "a") as file:
            file.write(f"{note}\n")
        print("Note added successfully!")
    
    def read_notes(self):
        try:
            with open(self.filename, "r") as file:
                notes = file.readlines()
                if not notes:
                    print("No notes found!")
                    return
                print("\nYour Notes:")
                for i, note in enumerate(notes, 1):
                    print(f"{i}. {note.strip()}")
        except FileNotFoundError:
            print("No notes found!")
    
    def delete_note(self, index):
        try:
            with open(self.filename, "r") as file:
                notes = file.readlines()
            
            if index < 1 or index > len(notes):
                print("Invalid note number!")
                return
            
            deleted = notes.pop(index - 1)
            with open(self.filename, "w") as file:
                file.writelines(notes)
            
            print(f"Deleted: {deleted.strip()}")
        except FileNotFoundError:
            print("No notes found!")

# ব্যবহার
notes = NoteTaker()

while True:
    print("\n" + "=" * 40)
    print("NOTE TAKER")
    print("=" * 40)
    print("1. Add Note")
    print("2. View Notes")
    print("3. Delete Note")
    print("4. Exit")
    
    choice = input("\nEnter your choice (1-4): ")
    
    if choice == "1":
        note = input("Enter your note: ")
        notes.add_note(note)
    elif choice == "2":
        notes.read_notes()
    elif choice == "3":
        notes.read_notes()
        try:
            index = int(input("Enter note number to delete: "))
            notes.delete_note(index)
        except ValueError:
            print("Invalid input!")
    elif choice == "4":
        print("Goodbye!")
        break
    else:
        print("Invalid choice!")
```

২৭.১০.২ স্টুডেন্ট ডেটাবেস (CSV)

```python
import csv

class StudentDatabase:
    def __init__(self, filename="students.csv"):
        self.filename = filename
        self._ensure_file_exists()
    
    def _ensure_file_exists(self):
        try:
            with open(self.filename, "r") as file:
                pass
        except FileNotFoundError:
            with open(self.filename, "w", newline="") as file:
                writer = csv.writer(file)
                writer.writerow(["ID", "Name", "Age", "Grade"])
    
    def add_student(self, student_id, name, age, grade):
        with open(self.filename, "a", newline="") as file:
            writer = csv.writer(file)
            writer.writerow([student_id, name, age, grade])
        print(f"Student {name} added successfully!")
    
    def get_all_students(self):
        students = []
        with open(self.filename, "r") as file:
            reader = csv.DictReader(file)
            for row in reader:
                students.append(row)
        return students
    
    def find_student(self, student_id):
        with open(self.filename, "r") as file:
            reader = csv.DictReader(file)
            for row in reader:
                if row["ID"] == student_id:
                    return row
        return None
    
    def delete_student(self, student_id):
        students = []
        found = False
        with open(self.filename, "r") as file:
            reader = csv.reader(file)
            header = next(reader)
            for row in reader:
                if row[0] == student_id:
                    found = True
                    continue
                students.append(row)
        
        if not found:
            print(f"Student {student_id} not found!")
            return False
        
        with open(self.filename, "w", newline="") as file:
            writer = csv.writer(file)
            writer.writerow(header)
            writer.writerows(students)
        
        print(f"Student {student_id} deleted successfully!")
        return True

# ব্যবহার
db = StudentDatabase()

while True:
    print("\n" + "=" * 40)
    print("STUDENT DATABASE")
    print("=" * 40)
    print("1. Add Student")
    print("2. View All Students")
    print("3. Search Student")
    print("4. Delete Student")
    print("5. Exit")
    
    choice = input("\nEnter your choice (1-5): ")
    
    if choice == "1":
        student_id = input("Enter student ID: ")
        name = input("Enter name: ")
        age = input("Enter age: ")
        grade = input("Enter grade: ")
        db.add_student(student_id, name, age, grade)
    
    elif choice == "2":
        students = db.get_all_students()
        if students:
            print("\nAll Students:")
            print("-" * 40)
            for student in students:
                print(f"ID: {student['ID']}, Name: {student['Name']}, Age: {student['Age']}, Grade: {student['Grade']}")
        else:
            print("No students found!")
    
    elif choice == "3":
        student_id = input("Enter student ID to search: ")
        student = db.find_student(student_id)
        if student:
            print(f"Found: ID: {student['ID']}, Name: {student['Name']}, Age: {student['Age']}, Grade: {student['Grade']}")
        else:
            print("Student not found!")
    
    elif choice == "4":
        student_id = input("Enter student ID to delete: ")
        db.delete_student(student_id)
    
    elif choice == "5":
        print("Goodbye!")
        break
    
    else:
        print("Invalid choice!")
```

---

───────────

📝 সারাংশ (Summary)

· File হলো ডেটা সংরক্ষণের মাধ্যম
· open() দিয়ে ফাইল খোলা হয়
· Modes: r (read), w (write), a (append), x (exclusive)
· read() পুরো ফাইল পড়ে, readline() একটি লাইন পড়ে
· write() ফাইলে লেখে, writelines() লিস্ট থেকে লেখে
· with স্টেটমেন্ট ফাইল স্বয়ংক্রিয়ভাবে বন্ধ করে
· tell() বর্তমান পজিশন দেখায়, seek() পজিশন পরিবর্তন করে
· CSV মডিউল CSV ফাইল হ্যান্ডেল করে
· JSON মডিউল JSON ফাইল হ্যান্ডেল করে
· os এবং shutil ফাইল এবং ডিরেক্টরি অপারেশন করে

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
ফাইল বন্ধ না করা with ব্যবহার করুন
ভুল Mode ব্যবহার সঠিক Mode ব্যবহার করুন (r vs w)
ফাইল না থাকলে Error try-except ব্যবহার করুন
Encoding ভুল encoding="utf-8" ব্যবহার করুন
CSV-তে newline না দেওয়া newline="" ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. with ব্যবহার করুন: ফাইল স্বয়ংক্রিয়ভাবে বন্ধ করতে with ব্যবহার করুন।

```python
# ❌ খারাপ
file = open("data.txt", "r")
content = file.read()
file.close()

# ✅ ভালো
with open("data.txt", "r") as file:
    content = file.read()
```

২. Encoding উল্লেখ করুন: UTF-8 এনকোডিং ব্যবহার করুন।

```python
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()
```

৩. Exception Handling করুন: ফাইল অপারেশনে Exception হ্যান্ডেল করুন।

```python
try:
    with open("data.txt", "r") as file:
        content = file.read()
except FileNotFoundError:
    print("File not found!")
except PermissionError:
    print("Permission denied!")
```

---

🏋️ ব্যায়াম (Exercises)

১. একটি টেক্সট ফাইল তৈরি করুন এবং তাতে ৫টি লাইন লিখুন।

২. ফাইলটি পড়ে প্রতিটি লাইন প্রিন্ট করুন।

৩. ফাইলের শেষে ৩টি লাইন যোগ করুন (Append)।

৪. CSV ফাইল তৈরি করুন এবং তাতে ডেটা লিখুন।

৫. JSON ফাইল তৈরি করুন এবং তাতে ডেটা লিখুন।

৬. os মডিউল ব্যবহার করে ফাইলের আকার চেক করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ফাইল ম্যানেজার

```python
import os
import shutil
import json
import csv

class FileManager:
    def __init__(self):
        self.current_dir = os.getcwd()
    
    def list_files(self):
        files = os.listdir(self.current_dir)
        print(f"\nFiles in {self.current_dir}:")
        print("-" * 40)
        for file in files:
            if os.path.isdir(os.path.join(self.current_dir, file)):
                print(f"[DIR]  {file}")
            else:
                size = os.path.getsize(os.path.join(self.current_dir, file))
                print(f"[FILE] {file} ({size} bytes)")
    
    def change_dir(self, dir_name):
        new_path = os.path.join(self.current_dir, dir_name)
        if os.path.isdir(new_path):
            self.current_dir = new_path
            print(f"Changed to {self.current_dir}")
        else:
            print(f"Directory {dir_name} not found!")
    
    def create_dir(self, dir_name):
        try:
            os.mkdir(os.path.join(self.current_dir, dir_name))
            print(f"Directory {dir_name} created!")
        except FileExistsError:
            print(f"Directory {dir_name} already exists!")
    
    def delete_file(self, file_name):
        file_path = os.path.join(self.current_dir, file_name)
        try:
            if os.path.isfile(file_path):
                os.remove(file_path)
                print(f"File {file_name} deleted!")
            else:
                print(f"File {file_name} not found!")
        except Exception as e:
            print(f"Error: {e}")
    
    def read_file(self, file_name):
        file_path = os.path.join(self.current_dir, file_name)
        try:
            with open(file_path, "r") as file:
                content = file.read()
                print(f"\nContent of {file_name}:")
                print("-" * 40)
                print(content)
        except FileNotFoundError:
            print(f"File {file_name} not found!")
        except Exception as e:
            print(f"Error: {e}")
    
    def write_file(self, file_name, content):
        file_path = os.path.join(self.current_dir, file_name)
        try:
            with open(file_path, "w") as file:
                file.write(content)
            print(f"File {file_name} written successfully!")
        except Exception as e:
            print(f"Error: {e}")

def main():
    fm = FileManager()
    
    while True:
        print("\n" + "=" * 50)
        print("FILE MANAGER")
        print(f"Current Directory: {fm.current_dir}")
        print("=" * 50)
        print("1. List Files")
        print("2. Change Directory")
        print("3. Create Directory")
        print("4. Delete File")
        print("5. Read File")
        print("6. Write File")
        print("7. Exit")
        
        choice = input("\nEnter your choice (1-7): ")
        
        if choice == "1":
            fm.list_files()
        elif choice == "2":
            dir_name = input("Enter directory name: ")
            fm.change_dir(dir_name)
        elif choice == "3":
            dir_name = input("Enter directory name: ")
            fm.create_dir(dir_name)
        elif choice == "4":
            file_name = input("Enter file name: ")
            fm.delete_file(file_name)
        elif choice == "5":
            file_name = input("Enter file name: ")
            fm.read_file(file_name)
        elif choice == "6":
            file_name = input("Enter file name: ")
            print("Enter content (type 'END' on a new line to finish):")
            lines = []
            while True:
                line = input()
                if line == "END":
                    break
                lines.append(line)
            content = "\n".join(lines)
            fm.write_file(file_name, content)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid choice!")

if __name__ == "__main__":
    main()
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ File Handling:

Skillion একটি Django প্রকল্প। Django-তে File Handling ব্যবহার করা হয়:

১. Static Files:

```python
# settings.py
STATIC_URL = '/static/'
STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```

২. Media Files:

```python
# settings.py
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')

# models.py
class Course(models.Model):
    thumbnail = models.ImageField(upload_to='courses/thumbnails/')
    video = models.FileField(upload_to='courses/videos/')
```

৩. Log Files:

```python
# settings.py
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'level': 'DEBUG',
            'class': 'logging.FileHandler',
            'filename': os.path.join(BASE_DIR, 'logs', 'debug.log'),
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'DEBUG',
            'propagate': True,
        },
    },
}
```

৪. File Upload:

```python
# views.py
def upload_file(request):
    if request.method == 'POST':
        uploaded_file = request.FILES['file']
        # ফাইল সেভ
        with open(f'uploads/{uploaded_file.name}', 'wb+') as destination:
            for chunk in uploaded_file.chunks():
                destination.write(chunk)
        messages.success(request, 'File uploaded successfully!')
    return render(request, 'upload.html')
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: File Handling কী?

উত্তর: File Handling হলো ফাইল থেকে ডেটা পড়া এবং ফাইলে ডেটা লেখার প্রক্রিয়া। Python-এ open() ফাংশন দিয়ে ফাইল খোলা হয়।

---

প্রশ্ন ২: File Modes কী কী?

উত্তর: r (Read), w (Write), a (Append), x (Exclusive Create), t (Text), b (Binary), r+ (Read/Write), w+ (Write/Read), a+ (Append/Read)।

---

প্রশ্ন ৩: with স্টেটমেন্ট কেন ব্যবহার করবেন?

উত্তর: with ফাইল স্বয়ংক্রিয়ভাবে বন্ধ করে দেয়। Exception হোক বা না হোক, ফাইল বন্ধ হয়। এটি Memory Leak প্রতিরোধ করে।

---

প্রশ্ন ৪: read() এবং readline()-এর মধ্যে পার্থক্য কী?

উত্তর: read() পুরো ফাইল পড়ে, readline() একটি লাইন পড়ে। readlines() সব লাইন লিস্টে পড়ে।

---

প্রশ্ন ৫: CSV এবং JSON-এর মধ্যে পার্থক্য কী?

উত্তর: CSV ডেটা টেবুলার ফরম্যাটে সংরক্ষণ করে (কমা দিয়ে আলাদা)। JSON ডেটা Dictionary-এর মতো ফরম্যাটে সংরক্ষণ করে (Key-Value পেয়ার)।

---

প্রশ্ন ৬: tell() এবং seek() কী করে?

উত্তর: tell() ফাইলের বর্তমান পজিশন দেখায়। seek() ফাইলের পজিশন পরিবর্তন করে।

---

প্রশ্ন ৭: File Handling-এ Exception Handling কেন দরকার?

উত্তর: ফাইল না থাকলে (FileNotFoundError), পারমিশন না থাকলে (PermissionError), বা অন্য কোনো সমস্যা হলে প্রোগ্রাম ক্র্যাশ হতে পারে। Exception Handling দিয়ে এই সমস্যাগুলো ম্যানেজ করা যায়।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২৭ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 27 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২৮-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই