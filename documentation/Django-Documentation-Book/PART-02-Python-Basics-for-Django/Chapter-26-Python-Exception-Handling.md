অধ্যায় ২৬: Python Exception Handling

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

আমরা আগের অধ্যায়ে Modules and Packages সম্পর্কে বিস্তারিত জানলাম। এখন আমরা Exception Handling (এক্সেপশন হ্যান্ডলিং) সম্পর্কে জানবো। Exception Handling হলো প্রোগ্রামিংয়ের একটি গুরুত্বপূর্ণ ধারণা যা এরর (Error) ম্যানেজ করতে সাহায্য করে। Django-তে Exception Handling ব্যাপকভাবে ব্যবহৃত হয়—View-এর Error Handling, Form Validation, Database Errors—সব জায়গায়।

এই অধ্যায়ে আমরা Python-এর Exception Handling সম্পর্কে বিস্তারিত জানবো—একেবারে শূন্য থেকে।

📌 এই অধ্যায়ে যা যা শিখবেন:
• Exception কী এবং কেন এটি দরকার
• try-except ব্লক
• except-এ একাধিক Exception
• else ব্লক (try-এর সাথে)
• finally ব্লক
• raise (Exception তৈরি করা)
• Custom Exception (নিজের Exception)
• Exception Hierarchy
• Built-in Exceptions
• Assertions (assert)
• Exception Handling-এর ব্যবহারিক উদাহরণ
• Common Mistakes

───────────

২৬.১ Exception কী?

২৬.১.১ Exception-এর সংজ্ঞা

Exception (এক্সেপশন) হলো প্রোগ্রাম চলাকালীন এরর (Error) বা অস্বাভাবিক পরিস্থিতি (Abnormal Situation) যা প্রোগ্রামের স্বাভাবিক প্রবাহকে ব্যাহত করে। Exception Handling হলো এই Errors-কে ম্যানেজ (Manage) করার উপায়।

সহজ ভাষায়: Exception হলো প্রোগ্রামের ভুল বা সমস্যা যা প্রোগ্রামকে থামিয়ে দিতে পারে। Exception Handling দিয়ে আমরা এই সমস্যাগুলোকে নিয়ন্ত্রণ করতে পারি।

২৬.১.২ Exception-এর সাদৃশ্য (Analogy)

Exception বোঝার জন্য একটি সাদৃশ্য দেওয়া যাক:

কল্পনা করুন: আপনি একটি গাড়ি চালাচ্ছেন। হঠাৎ রাস্তায় একটি গর্ত (Pothole) দেখতে পেলেন। আপনি গাড়ি থামান, গর্তটি এড়িয়ে যান, এবং আবার গাড়ি চালানো শুরু করেন। গর্তটি হলো Exception, এবং আপনি যেভাবে গর্তটি এড়িয়ে গেলেন তা হলো Exception Handling।

Exception ঠিক তেমনই—এটি প্রোগ্রামের একটি সমস্যা যা আপনি হ্যান্ডেল করতে পারেন যাতে প্রোগ্রাম ক্র্যাশ না হয়।

২৬.১.৩ কেন Exception Handling দরকার?

Exception Handling দরকার কারণ:

১. প্রোগ্রাম ক্র্যাশ প্রতিরোধ: প্রোগ্রাম অপ্রত্যাশিতভাবে বন্ধ হয়ে যাওয়া থেকে রক্ষা করে।

২. ইউজার অভিজ্ঞতা: ইউজারকে অর্থপূর্ণ Error Message দেখানো যায়।

৩. ডিবাগিং: Error-এর কারণ খুঁজে পাওয়া সহজ হয়।

৪. রিসোর্স ক্লিনআপ: ফাইল, ডেটাবেস কানেকশন সঠিকভাবে বন্ধ করা যায়।

৫. গ্রেসফুল ডিগ্রেডেশন: প্রোগ্রামের কিছু অংশ কাজ না করলেও বাকি অংশ কাজ করতে পারে।

---

২৬.2 try-except ব্লক

২৬.২.১ try-except-এর সিনট্যাক্স

```python
try:
    # যে কোডে Exception হতে পারে
    risky_code()
except:
    # Exception হলে এই কোড চালায়
    handle_error()
```

২৬.২.২ try-except-এর উদাহরণ

```python
# ZeroDivisionError Handle
try:
    result = 10 / 0
    print(f"Result: {result}")
except ZeroDivisionError:
    print("Error: Cannot divide by zero!")

# ValueError Handle
try:
    num = int(input("Enter a number: "))
    print(f"You entered: {num}")
except ValueError:
    print("Error: Please enter a valid number!")

# সাধারণ Exception Handle
try:
    data = [1, 2, 3]
    print(data[10])
except IndexError:
    print("Error: Index out of range!")
```

২৬.২.3 try-except-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: try:
─────────────────
🔍 উদ্দেশ্য: Exception হতে পারে এমন কোড চালানোর জন্য
⚙️ কী করে: try ব্লকের কোড চালায়
⚠️ না থাকলে: Exception হ্যান্ডেল করা যেত না

───────────
Word 1: try
━━━━━━━━━━━━━━━
অর্থ: "চেষ্টা করা"
উদ্দেশ্য: Exception-প্রবণ কোড চালানোর জন্য
Grammar: try: (এরপর ইন্ডেন্টেড ব্লক)

───────────
Line 2: result = 10 / 0
───────────────────────────
🔍 উদ্দেশ্য: একটি অপারেশন করার জন্য
⚙️ কী করে: ১০ কে ০ দিয়ে ভাগ করার চেষ্টা করে
⚠️ না থাকলে: Exception হতো না

───────────
Line 3: except ZeroDivisionError:
─────────────────────────────────────
🔍 উদ্দেশ্য: নির্দিষ্ট Exception হ্যান্ডেল করার জন্য
⚙️ কী করে: ZeroDivisionError হলে এই ব্লক চালায়
⚠️ না থাকলে: Exception হ্যান্ডেল হতো না

───────────
Word 1: except
━━━━━━━━━━━━━━━━
অর্থ: "ছাড়া" বা "ব্যতীত"
উদ্দেশ্য: Exception হ্যান্ডেল করার জন্য
Grammar: except ExceptionType:

───────────
Word 2: ZeroDivisionError
━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: একটি Built-in Exception
উদ্দেশ্য: ০ দিয়ে ভাগ করার Error শনাক্ত করার জন্য

───────────
Line 4: print("Error: Cannot divide by zero!")
─────────────────────────────────────────────────
🔍 উদ্দেশ্য: Error Message দেখানোর জন্য
⚙️ কী করে: ইউজারকে অর্থপূর্ণ বার্তা দেখায়

২৬.২.4 একাধিক Exception হ্যান্ডেল করা

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
    print(f"Result: {result}")
except ValueError:
    print("Error: Please enter a valid number!")
except ZeroDivisionError:
    print("Error: Cannot divide by zero!")
except Exception as e:
    print(f"Unexpected error: {e}")
```

২৬.২.5 Exception Object ব্যবহার করা

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
    print(f"Result: {result}")
except ZeroDivisionError as e:
    print(f"Error: {e}")
    print(f"Error Type: {type(e).__name__}")
except ValueError as e:
    print(f"Error: {e}")
    print(f"Error Type: {type(e).__name__}")
```

২৬.২.6 একাধিক Exception একসাথে

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
    print(f"Result: {result}")
except (ValueError, ZeroDivisionError) as e:
    print(f"Error: {e}")
```

---

২৬.3 else ব্লক (try-এর সাথে)

২৬.৩.১ else ব্লক কী?

else ব্লক তখন চালায় যখন try ব্লকে কোনো Exception হয় না।

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ZeroDivisionError:
    print("Error: Cannot divide by zero!")
except ValueError:
    print("Error: Please enter a valid number!")
else:
    # কোনো Exception না হলে এই কোড চালায়
    print(f"Result: {result}")
    print("Successfully completed!")
```

২৬.৩.২ else ব্লক-এর ব্যবহার

```python
def divide_numbers(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        return "Error: Cannot divide by zero!"
    except TypeError:
        return "Error: Please enter numbers!"
    else:
        # সফল হলে
        print(f"{a} / {b} = {result}")
        return result

# টেস্ট
print(divide_numbers(10, 2))   # 10 / 2 = 5.0, 5.0
print(divide_numbers(10, 0))   # Error: Cannot divide by zero!
print(divide_numbers(10, "2")) # Error: Please enter numbers!
```

---

২৬.4 finally ব্লক

২৬.৪.১ finally ব্লক কী?

finally ব্লক সবসময় চালায়—Exception হোক বা না হোক। এটি সাধারণত রিসোর্স ক্লিনআপ (Resource Cleanup) এর জন্য ব্যবহৃত হয়।

```python
try:
    file = open("data.txt", "r")
    content = file.read()
    print(content)
except FileNotFoundError:
    print("Error: File not found!")
finally:
    # সবসময় চালায় (Exception হোক বা না হোক)
    print("Closing file...")
    try:
        file.close()
    except:
        pass  # ফাইল না থাকলে
```

২৬.৪.২ finally ব্লক-এর ব্যবহার

```python
def process_data():
    try:
        print("Opening database connection...")
        # ডেটাবেস কানেকশন খোলা
        print("Processing data...")
        raise ValueError("Something went wrong!")
        print("Data processed successfully!")
    except ValueError as e:
        print(f"Error: {e}")
    finally:
        # সবসময় চালায়
        print("Closing database connection...")

process_data()
# Opening database connection...
# Processing data...
# Error: Something went wrong!
# Closing database connection...
```

২৬.৪.3 try-except-else-finally সম্পূর্ণ উদাহরণ

```python
def safe_divide(a, b):
    try:
        print(f"Trying to divide {a} by {b}")
        result = a / b
    except ZeroDivisionError:
        print("Error: Cannot divide by zero!")
        return None
    except TypeError:
        print("Error: Please enter numbers!")
        return None
    else:
        print(f"Success: {a} / {b} = {result}")
        return result
    finally:
        print("Operation completed!")

# টেস্ট
print(safe_divide(10, 2))
# Trying to divide 10 by 2
# Success: 10 / 2 = 5.0
# Operation completed!
# 5.0

print(safe_divide(10, 0))
# Trying to divide 10 by 0
# Error: Cannot divide by zero!
# Operation completed!
# None

print(safe_divide(10, "2"))
# Trying to divide 10 by 2
# Error: Please enter numbers!
# Operation completed!
# None
```

---

২৬.5 raise (Exception তৈরি করা)

২৬.৫.১ raise কী?

raise দিয়ে নিজে Exception তৈরি (Raise) করা যায়। এটি প্রোগ্রামের লজিক অনুযায়ী Error তৈরি করতে সাহায্য করে।

```python
def validate_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative!")
    if age > 150:
        raise ValueError("Age cannot be greater than 150!")
    return f"Valid age: {age}"

# টেস্ট
try:
    print(validate_age(25))   # Valid age: 25
    print(validate_age(-5))   # ValueError: Age cannot be negative!
except ValueError as e:
    print(f"Error: {e}")

try:
    print(validate_age(200))  # ValueError: Age cannot be greater than 150!
except ValueError as e:
    print(f"Error: {e}")
```

২৬.৫.২ raise-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Lines 1-3: def validate_age(age):
─────────────────────────────────────
🔍 উদ্দেশ্য: বয়স যাচাই করার জন্য
⚙️ কী করে: বয়স Valid কিনা চেক করে

───────────
Line 4: if age < 0:
─────────────────────
🔍 উদ্দেশ্য: বয়স ঋণাত্মক কিনা চেক করার জন্য
⚙️ কী করে: age < 0 চেক করে

───────────
Line 5: raise ValueError("Age cannot be negative!")
─────────────────────────────────────────────────────
🔍 উদ্দেশ্য: নিজে Exception তৈরি করার জন্য
⚙️ কী করে: ValueError Exception Raise করে
⚠️ না থাকলে: Error হ্যান্ডেল করা যেত না

───────────
Word 1: raise
━━━━━━━━━━━━━━━
অর্থ: "উত্থাপন করা"
উদ্দেশ্য: Exception তৈরি করার জন্য
Grammar: raise ExceptionType("message")

───────────
Word 2: ValueError
━━━━━━━━━━━━━━━━━━━
অর্থ: একটি Built-in Exception
উদ্দেশ্য: ভুল মানের জন্য Exception

২৬.৫.3 raise-এর বিভিন্ন ব্যবহার

```python
# শুধু Exception Raise (পুনরায় Raise)
try:
    num = int(input("Enter a number: "))
    if num < 0:
        raise ValueError("Number cannot be negative!")
except ValueError as e:
    print(f"Caught: {e}")
    raise  # পুনরায় Raise

# Custom Message সহ
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError(f"Insufficient balance! Balance: {balance}, Requested: {amount}")
    return balance - amount

try:
    balance = 1000
    new_balance = withdraw(balance, 1500)
except ValueError as e:
    print(f"Error: {e}")

# raise without Exception (পুনরায় Raise)
try:
    print("Trying...")
    raise ValueError("Something went wrong!")
except ValueError:
    print("Caught an error!")
    raise  # পুনরায় Raise
```

---

২৬.6 Custom Exception (নিজের Exception)

২৬.৬.১ Custom Exception কী?

Custom Exception হলো আপনার নিজের তৈরি Exception Class। এটি Built-in Exceptions-এর মতো কাজ করে কিন্তু আপনার প্রয়োজনে কাস্টমাইজ করা যায়।

```python
# Custom Exception তৈরি
class InsufficientBalanceError(Exception):
    """Raised when account balance is insufficient"""
    pass

class NegativeAmountError(Exception):
    """Raised when amount is negative"""
    pass

class AccountNotFoundError(Exception):
    """Raised when account is not found"""
    def __init__(self, account_id):
        self.account_id = account_id
        self.message = f"Account {account_id} not found!"
        super().__init__(self.message)

# Custom Exception ব্যবহার
class BankAccount:
    def __init__(self, account_id, balance=0):
        self.account_id = account_id
        self.balance = balance
    
    def withdraw(self, amount):
        if amount < 0:
            raise NegativeAmountError("Amount cannot be negative!")
        if amount > self.balance:
            raise InsufficientBalanceError(
                f"Insufficient balance! Balance: {self.balance}, Requested: {amount}"
            )
        self.balance -= amount
        return self.balance
    
    def deposit(self, amount):
        if amount < 0:
            raise NegativeAmountError("Amount cannot be negative!")
        self.balance += amount
        return self.balance

# ব্যবহার
def get_account(account_id):
    accounts = {
        "A001": BankAccount("A001", 1000),
        "A002": BankAccount("A002", 500)
    }
    if account_id not in accounts:
        raise AccountNotFoundError(account_id)
    return accounts[account_id]

# টেস্ট
try:
    account = get_account("A003")  # Account NotFound
    account.withdraw(100)
except AccountNotFoundError as e:
    print(f"Error: {e}")
except InsufficientBalanceError as e:
    print(f"Error: {e}")
except NegativeAmountError as e:
    print(f"Error: {e}")

try:
    account = get_account("A001")
    account.withdraw(1500)  # Insufficient Balance
except InsufficientBalanceError as e:
    print(f"Error: {e}")
```

২৬.৬.2 Custom Exception-এর লাইন-বাই-লাইন ব্যাখ্যা

───────────
Line 1: class InsufficientBalanceError(Exception):
─────────────────────────────────────────────────────
🔍 উদ্দেশ্য: Custom Exception তৈরি করার জন্য
⚙️ কী করে: Exception Class থেকে Inheritance নেয়
⚠️ না থাকলে: Custom Exception থাকত না

───────────
Word 1: class
━━━━━━━━━━━━━━━━
অর্থ: ক্লাস তৈরি করার জন্য

───────────
Word 2: InsufficientBalanceError
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অর্থ: Exception-এর নাম
উদ্দেশ্য: Exception শনাক্ত করার জন্য
Grammar: PascalCase ব্যবহার করুন

───────────
Word 3: (Exception)
━━━━━━━━━━━━━━━━━━━━
অর্থ: Parent Class
উদ্দেশ্য: Exception থেকে Inheritance নেওয়ার জন্য

───────────
Line 2: pass
────────────────
🔍 উদ্দেশ্য: খালি Exception
⚠️ না থাকলে: Class-এর Body থাকত না

---

২৬.7 Exception Hierarchy

২৬.৭.১ Exception Hierarchy কী?

Python-এর Exceptions একটি হায়ারার্কি (Hierarchy) অনুসরণ করে। সব Exception BaseException থেকে Inheritance নেয়।

```
BaseException
├── SystemExit
├── KeyboardInterrupt
├── Exception
│   ├── StopIteration
│   ├── StopAsyncIteration
│   ├── ArithmeticError
│   │   ├── FloatingPointError
│   │   ├── OverflowError
│   │   └── ZeroDivisionError
│   ├── AssertionError
│   ├── AttributeError
│   ├── BufferError
│   ├── EOFError
│   ├── ImportError
│   ├── LookupError
│   │   ├── IndexError
│   │   └── KeyError
│   ├── MemoryError
│   ├── NameError
│   │   └── UnboundLocalError
│   ├── OSError
│   ├── RuntimeError
│   ├── SyntaxError
│   ├── SystemError
│   ├── TypeError
│   ├── ValueError
│   │   └── UnicodeError
│   └── ...
└── ...
```

২৬.৭.2 Exception Hierarchy-এর ব্যবহার

```python
# Parent Exception সব Child Exception ধরে
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except Exception as e:  # সব Exception ধরে
    print(f"Error: {e}")

# Specific Exception প্রথমে
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ZeroDivisionError as e:  # Specific
    print(f"ZeroDivisionError: {e}")
except ValueError as e:  # Specific
    print(f"ValueError: {e}")
except Exception as e:  # Generic (সবশেষে)
    print(f"Unexpected error: {e}")

# Parent Exception সব Child ধরে
try:
    data = [1, 2, 3]
    print(data[10])  # IndexError
except LookupError as e:  # IndexError-এর Parent
    print(f"LookupError: {e}")
```

২৬.৭.3 গুরুত্বপূর্ণ Built-in Exceptions

Exception বিবরণ উদাহরণ
ZeroDivisionError ০ দিয়ে ভাগ 10 / 0
ValueError ভুল মান int("abc")
TypeError ভুল টাইপ "5" + 3
IndexError ভুল ইনডেক্স list[10]
KeyError ভুল কী dict["key"]
FileNotFoundError ফাইল নেই open("no.txt")
NameError ভেরিয়েবল নেই print(x) (x নেই)
AttributeError Attribute নেই "".x()
ImportError ইম্পোর্ট ব্যর্থ import no_module
SyntaxError সিনট্যাক্স ভুল if x > 5 (কোলন নেই)
IndentationError ইন্ডেন্টেশন ভুল 
KeyboardInterrupt Ctrl+C চাপা 
MemoryError মেমোরি শেষ 

---

২৬.8 Assertions (assert)

২৬.৮.১ assert কী?

assert (অ্যাসার্ট) দিয়ে শর্ত চেক করা যায়। শর্ত False হলে AssertionError Exception Raise হয়। এটি ডিবাগিং এবং টেস্টিংয়ের জন্য ব্যবহৃত হয়।

```python
# assert ব্যবহার
def calculate_average(numbers):
    assert len(numbers) > 0, "List cannot be empty!"
    return sum(numbers) / len(numbers)

# টেস্ট
print(calculate_average([1, 2, 3, 4, 5]))  # 3.0
# print(calculate_average([]))  # AssertionError: List cannot be empty!

# assert-এর সিনট্যাক্স
assert condition, "Error message"

# উদাহরণ
age = 25
assert age >= 0, "Age cannot be negative!"
assert age <= 150, "Age cannot be greater than 150!"
```

২৬.৮.2 assert-এর ব্যবহার

```python
def divide(a, b):
    assert b != 0, "Cannot divide by zero!"
    return a / b

print(divide(10, 2))  # 5.0
# print(divide(10, 0))  # AssertionError: Cannot divide by zero!

def process_data(data):
    assert data is not None, "Data cannot be None!"
    assert len(data) > 0, "Data cannot be empty!"
    return data

print(process_data([1, 2, 3]))  # [1, 2, 3]
# print(process_data([]))  # AssertionError: Data cannot be empty!
# print(process_data(None))  # AssertionError: Data cannot be None!
```

২৬.৮.3 assert vs Exception

```python
# assert - ডিবাগিং ও টেস্টিংয়ের জন্য
def debug_function(x):
    assert x > 0, "x must be positive"
    return x ** 2

# Exception - প্রোডাকশন কোডের জন্য
def production_function(x):
    if x < 0:
        raise ValueError("x cannot be negative!")
    return x ** 2

# assert ডিসেবল করা যায় (python -O)
# python -O script.py - assert কাজ করে না
```

---

২৬.9 Exception Handling-এর ব্যবহারিক উদাহরণ

২৬.৯.১ ফাইল প্রসেসিং

```python
def read_file_safely(filename):
    try:
        with open(filename, 'r') as file:
            content = file.read()
            return content
    except FileNotFoundError:
        print(f"Error: File '{filename}' not found!")
        return None
    except PermissionError:
        print(f"Error: Permission denied to read '{filename}'!")
        return None
    except UnicodeDecodeError:
        print(f"Error: File '{filename}' is not a text file!")
        return None
    except Exception as e:
        print(f"Unexpected error: {e}")
        return None

def write_file_safely(filename, content):
    try:
        with open(filename, 'w') as file:
            file.write(content)
        return True
    except PermissionError:
        print(f"Error: Permission denied to write '{filename}'!")
        return False
    except Exception as e:
        print(f"Unexpected error: {e}")
        return False

# টেস্ট
content = read_file_safely("data.txt")
if content:
    print("File content:", content[:100])
else:
    print("Could not read file")

write_file_safely("new_file.txt", "Hello, World!")
```

২৬.৯.২ ডেটাবেস অপারেশন

```python
import sqlite3

class Database:
    def __init__(self, db_name):
        self.db_name = db_name
        self.connection = None
    
    def connect(self):
        try:
            self.connection = sqlite3.connect(self.db_name)
            print(f"Connected to {self.db_name}")
            return True
        except sqlite3.Error as e:
            print(f"Database connection error: {e}")
            return False
    
    def execute_query(self, query, params=None):
        try:
            if not self.connection:
                raise Exception("Database not connected!")
            
            cursor = self.connection.cursor()
            if params:
                cursor.execute(query, params)
            else:
                cursor.execute(query)
            self.connection.commit()
            return cursor.fetchall()
        except sqlite3.IntegrityError as e:
            print(f"Integrity Error: {e}")
            return None
        except sqlite3.OperationalError as e:
            print(f"Operational Error: {e}")
            return None
        except Exception as e:
            print(f"Unexpected error: {e}")
            return None
    
    def close(self):
        try:
            if self.connection:
                self.connection.close()
                print("Database closed")
        except Exception as e:
            print(f"Error closing database: {e}")

# ব্যবহার
db = Database("test.db")
if db.connect():
    # টেবিল তৈরি
    db.execute_query("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY,
            name TEXT NOT NULL,
            email TEXT UNIQUE NOT NULL
        )
    """)
    
    # ডেটা ইনসার্ট
    try:
        db.execute_query(
            "INSERT INTO users (name, email) VALUES (?, ?)",
            ("John Doe", "john@example.com")
        )
        db.execute_query(
            "INSERT INTO users (name, email) VALUES (?, ?)",
            ("Jane Doe", "jane@example.com")
        )
    except Exception as e:
        print(f"Insert error: {e}")
    
    # ডেটা পড়া
    users = db.execute_query("SELECT * FROM users")
    if users:
        for user in users:
            print(f"ID: {user[0]}, Name: {user[1]}, Email: {user[2]}")
    
    db.close()
```

২৬.৯.৩ API কল

```python
import requests
import json

def fetch_data_from_api(url, timeout=10):
    try:
        response = requests.get(url, timeout=timeout)
        response.raise_for_status()  # HTTP Error চেক
        
        try:
            data = response.json()
            return data
        except json.JSONDecodeError:
            print("Error: Invalid JSON response")
            return None
    
    except requests.exceptions.Timeout:
        print(f"Error: Request timed out after {timeout} seconds")
        return None
    except requests.exceptions.ConnectionError:
        print("Error: Network connection error")
        return None
    except requests.exceptions.HTTPError as e:
        print(f"HTTP Error: {e}")
        return None
    except requests.exceptions.RequestException as e:
        print(f"Request Error: {e}")
        return None

# টেস্ট
api_url = "https://api.github.com/users/octocat"
data = fetch_data_from_api(api_url)
if data:
    print(f"User: {data.get('login')}")
    print(f"Name: {data.get('name')}")
    print(f"Followers: {data.get('followers')}")
```

---

───────────

📝 সারাংশ (Summary)

· Exception হলো প্রোগ্রাম চলাকালীন Error বা অস্বাভাবিক পরিস্থিতি
· try-except Exception হ্যান্ডেল করার জন্য
· else ব্লক Exception না হলে চালায়
· finally ব্লক সবসময় চালায় (Exception হোক বা না হোক)
· raise নিজে Exception তৈরি করে
· Custom Exception নিজের তৈরি Exception Class
· Exception Hierarchy Exceptions-এর শ্রেণিবিন্যাস
· assert শর্ত চেক করে (False হলে AssertionError)

---

⚠️ সাধারণ ভুল (Common Mistakes)

ভুল সঠিক পদ্ধতি
Generic except ব্যবহার (except:) Specific Exception ব্যবহার করুন (except ValueError:)
Exception ইগনোর করা Exception লগ বা হ্যান্ডেল করুন
finally-এ Error না হ্যান্ডেল finally-তেও Exception হ্যান্ডেল করুন
assert প্রোডাকশনে ব্যবহার assert ডিবাগিংয়ের জন্য, Exception প্রোডাকশনের জন্য
Exception পুনরায় না Raise করা প্রয়োজন হলে raise ব্যবহার করুন

---

💡 পেশাদার টিপস (Professional Tips)

১. Specific Exception ব্যবহার করুন: Generic except: ব্যবহার করবেন না।

```python
# ❌ খারাপ
try:
    risky_code()
except:
    pass

# ✅ ভালো
try:
    risky_code()
except ValueError as e:
    print(f"ValueError: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```

২. Logging ব্যবহার করুন: Exception Log করুন।

```python
import logging
logging.basicConfig(level=logging.ERROR)

try:
    risky_code()
except Exception as e:
    logging.error(f"Error occurred: {e}")
    raise
```

৩. finally-এ Cleanup করুন: ফাইল, ডেটাবেস কানেকশন বন্ধ করুন।

---

🏋️ ব্যায়াম (Exercises)

১. ০ দিয়ে ভাগ করার Exception হ্যান্ডেল করুন।

২. ইনপুট নেওয়ার সময় ValueError হ্যান্ডেল করুন।

৩. Custom Exception তৈরি করুন (NegativeNumberError)।

৪. finally ব্যবহার করে ফাইল বন্ধ করুন।

৫. assert ব্যবহার করে শর্ত চেক করুন।

---

🛠️ মিনি প্রজেক্ট (Mini Project)

প্রজেক্ট: ক্যালকুলেটর (Exception Handling সহ)

```python
# Calculator with Exception Handling
class CalculatorError(Exception):
    pass

class DivisionByZeroError(CalculatorError):
    pass

class InvalidOperationError(CalculatorError):
    pass

class Calculator:
    @staticmethod
    def add(a, b):
        try:
            return a + b
        except TypeError:
            raise InvalidOperationError("Invalid input for addition")
    
    @staticmethod
    def subtract(a, b):
        try:
            return a - b
        except TypeError:
            raise InvalidOperationError("Invalid input for subtraction")
    
    @staticmethod
    def multiply(a, b):
        try:
            return a * b
        except TypeError:
            raise InvalidOperationError("Invalid input for multiplication")
    
    @staticmethod
    def divide(a, b):
        try:
            if b == 0:
                raise DivisionByZeroError("Cannot divide by zero!")
            return a / b
        except TypeError:
            raise InvalidOperationError("Invalid input for division")
    
    @staticmethod
    def power(a, b):
        try:
            return a ** b
        except TypeError:
            raise InvalidOperationError("Invalid input for power")

def main():
    print("=" * 50)
    print("CALCULATOR")
    print("=" * 50)
    
    operations = {
        "1": ("Add", Calculator.add),
        "2": ("Subtract", Calculator.subtract),
        "3": ("Multiply", Calculator.multiply),
        "4": ("Divide", Calculator.divide),
        "5": ("Power", Calculator.power)
    }
    
    while True:
        print("\nOperations:")
        for key, (name, _) in operations.items():
            print(f"{key}. {name}")
        print("6. Exit")
        
        choice = input("\nEnter your choice (1-6): ")
        
        if choice == "6":
            print("Goodbye!")
            break
        
        if choice not in operations:
            print("Invalid choice!")
            continue
        
        try:
            num1 = float(input("Enter first number: "))
            num2 = float(input("Enter second number: "))
            
            result = operations[choice][1](num1, num2)
            print(f"Result: {result}")
        
        except ValueError:
            print("Error: Please enter valid numbers!")
        except DivisionByZeroError as e:
            print(f"Error: {e}")
        except InvalidOperationError as e:
            print(f"Error: {e}")
        except Exception as e:
            print(f"Unexpected error: {e}")

if __name__ == "__main__":
    main()
```

---

💼 Skillion প্রয়োগ (Skillion Implementation)

Skillion Project-এ Exception Handling:

Skillion একটি Django প্রকল্প। Django-তে Exception Handling ব্যবহার করা হয়:

১. View-এ Exception Handling:

```python
# views.py
from django.shortcuts import render, get_object_or_404
from django.http import Http404
from django.contrib import messages

def course_detail(request, course_id):
    try:
        course = Course.objects.get(id=course_id)
        if not course.is_active:
            raise Http404("Course is not active")
        return render(request, 'courses/detail.html', {'course': course})
    except Course.DoesNotExist:
        messages.error(request, "Course not found!")
        return render(request, '404.html', status=404)
    except Exception as e:
        messages.error(request, f"An error occurred: {e}")
        return render(request, 'error.html', status=500)
```

২. Form-এ Exception Handling:

```python
# forms.py
class EnrollmentForm(forms.Form):
    student_id = forms.IntegerField()
    course_id = forms.IntegerField()
    
    def clean(self):
        cleaned_data = super().clean()
        try:
            student_id = cleaned_data.get('student_id')
            course_id = cleaned_data.get('course_id')
            
            student = Student.objects.get(id=student_id)
            course = Course.objects.get(id=course_id)
            
            if not course.is_active:
                raise forms.ValidationError("Course is not active")
            
            if Enrollment.objects.filter(student=student, course=course).exists():
                raise forms.ValidationError("Already enrolled")
            
        except Student.DoesNotExist:
            raise forms.ValidationError("Student not found")
        except Course.DoesNotExist:
            raise forms.ValidationError("Course not found")
        except Exception as e:
            raise forms.ValidationError(f"Unexpected error: {e}")
        
        return cleaned_data
```

৩. Utils-এ Exception Handling:

```python
# utils/validators.py
from django.core.exceptions import ValidationError

def validate_payment(amount, balance):
    try:
        if amount <= 0:
            raise ValidationError("Amount must be positive")
        if amount > balance:
            raise ValidationError("Insufficient balance")
        return True
    except ValidationError:
        raise
    except Exception as e:
        raise ValidationError(f"Payment validation error: {e}")

# utils/helpers.py
def safe_api_call(url, timeout=10):
    try:
        import requests
        response = requests.get(url, timeout=timeout)
        response.raise_for_status()
        return response.json()
    except requests.exceptions.Timeout:
        return {'error': 'Request timed out'}
    except requests.exceptions.ConnectionError:
        return {'error': 'Connection error'}
    except requests.exceptions.HTTPError:
        return {'error': 'HTTP error occurred'}
    except Exception as e:
        return {'error': f'Unexpected error: {e}'}
```

---

🎯 ইন্টারভিউ প্রশ্ন (Interview Questions)

প্রশ্ন ১: Exception Handling কী?

উত্তর: Exception Handling হলো প্রোগ্রাম চলাকালীন Errors বা অস্বাভাবিক পরিস্থিতি ম্যানেজ করার উপায়। try-except ব্লক ব্যবহার করে Exception হ্যান্ডেল করা যায়।

---

প্রশ্ন ২: try, except, else, finally-এর মধ্যে পার্থক্য কী?

উত্তর: try Exception-প্রবণ কোড চালায়। except Exception হ্যান্ডেল করে। else Exception না হলে চালায়। finally সবসময় চালায় (Exception হোক বা না হোক)।

---

প্রশ্ন ৩: raise কী করে?

উত্তর: raise দিয়ে নিজে Exception তৈরি করা যায়। এটি প্রোগ্রামের লজিক অনুযায়ী Error তৈরি করতে সাহায্য করে।

---

প্রশ্ন ৪: Custom Exception কী?

উত্তর: Custom Exception হলো নিজের তৈরি Exception Class। এটি Exception Class থেকে Inheritance নেয় এবং নিজের প্রয়োজন অনুযায়ী কাস্টমাইজ করা যায়।

---

প্রশ্ন ৫: assert কী?

উত্তর: assert দিয়ে শর্ত চেক করা যায়। শর্ত False হলে AssertionError Exception Raise হয়। ডিবাগিং এবং টেস্টিংয়ের জন্য ব্যবহৃত হয়।

---

প্রশ্ন ৬: Exception Hierarchy কী?

উত্তর: Exception Hierarchy হলো Exceptions-এর শ্রেণিবিন্যাস। সব Exception BaseException থেকে Inheritance নেয়। Specific Exception Parent Exception ধরে।

---

প্রশ্ন ৭: Generic except ব্যবহার করা কেন খারাপ?

উত্তর: Generic except (except:) সব Exception ধরে ফেলে, যা Debugging কঠিন করে এবং গুরুত্বপূর্ণ Errors লুকিয়ে ফেলে। Specific Exception ব্যবহার করা ভালো।

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
অধ্যায় ২৬ সম্পূর্ণরূপে শেষ হয়েছে।
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

---

আমি Chapter 26 সম্পূর্ণরূপে শেষ করেছি।

আপনি কি অধ্যায় ২৭-এ যেতে চান?

শুধু উত্তর দিন:
Continue
অথবা
পরিবর্তন চাই