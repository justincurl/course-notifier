# Efficiency Report: course-notifier

This report documents potential efficiency improvements identified in the course-notifier codebase.

## Issues Identified

### 1. Eager Initialization of External Services (High Impact)

**Location:** `notifier.py`, lines 25, 35-38

**Issue:** The Twilio client and email message objects are initialized at the start of the `notify()` function, regardless of whether a message will actually be sent. This creates unnecessary network connections and object allocations when `SEND_MESSAGE` remains False.

**Current Code:**
```python
client = Client(os.environ.get("TWILIO_SID"), os.environ.get("TWILIO_AUTH"))
# ...
message = MIMEMultipart("alternative")
msg_subject = "[Enrollment Update] "
message["From"] = sender_email
message["To"] = ', '.join(recipients)
```

**Recommendation:** Move the Twilio client initialization and email setup inside the `if SEND_MESSAGE:` block so these resources are only allocated when actually needed.

### 2. Redundant Data Structure (Medium Impact)

**Location:** `notifier.py`, lines 27-32

**Issue:** The `courses` list duplicates information already available in `url_mappings.keys()`.

**Current Code:**
```python
url_mappings = {
  'POL316': 'https://...',
  'POL423': 'https://...',
  'POL563': 'https://...',
}
courses = ['POL316', 'POL423', 'POL563']
```

**Recommendation:** Remove the redundant `courses` list and iterate over `url_mappings.keys()` or `url_mappings.items()` directly.

### 3. Inefficient Loop Iteration Pattern (Low Impact)

**Location:** `notifier.py`, lines 78, 98

**Issue:** Using `range(len())` pattern instead of more Pythonic and efficient `enumerate()` or `zip()`.

**Current Code:**
```python
for i in range(len(s_section)):
    enrollment_readable = s_enrollment[i].get_text().split()
    # ...
```

**Recommendation:** Use `enumerate()` or `zip()` for cleaner and more efficient iteration:
```python
for i, section in enumerate(s_section):
    enrollment_readable = s_enrollment[i].get_text().split()
```
Or better:
```python
for section, enrollment_elem, class_num in zip(s_section, s_enrollment, s_class_number):
    enrollment_readable = enrollment_elem.get_text().split()
```

### 4. Fixed Sleep Instead of Explicit Waits (Medium Impact)

**Location:** `notifier.py`, line 44

**Issue:** Using `time.sleep(2)` is inefficient as it always waits the full duration regardless of whether the page has loaded. This adds unnecessary delay to each course check.

**Current Code:**
```python
driver.get(url_mappings[course])
time.sleep(2)
```

**Recommendation:** Use Selenium's WebDriverWait with expected conditions for more efficient page loading:
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)
wait.until(EC.presence_of_element_located((By.CLASS_NAME, "course-title")))
```

### 5. String Concatenation in Loop (Low Impact)

**Location:** `notifier.py`, lines 69, 97-100

**Issue:** Using `+=` for string concatenation in a loop creates new string objects each iteration, which is inefficient for larger datasets.

**Current Code:**
```python
msg_subject += s_subject + " | "
# ...
msg_info += "===================\n..."
```

**Recommendation:** Use a list to collect strings and join at the end:
```python
msg_parts = []
for course in courses:
    msg_parts.append(f"===================\n{s_subject}: {s_course_title}\n")
msg_info = ''.join(msg_parts)
```

### 6. Variable Shadowing in Loops (Code Quality)

**Location:** `notifier.py`, lines 52, 61

**Issue:** The inner loops use `course` as the loop variable, which shadows the outer `course` variable from the main loop. This is confusing and could lead to bugs.

**Current Code:**
```python
for course in courses:  # outer loop
    # ...
    for course in s_course_title:  # shadows outer 'course'
```

**Recommendation:** Use distinct variable names for inner loops:
```python
for title_elem in s_course_title:
    # ...
```

### 7. Bare Except Clauses (Code Quality)

**Location:** `notifier.py`, lines 56, 65

**Issue:** Using bare `except:` catches all exceptions including system-exiting ones like `KeyboardInterrupt` and `SystemExit`.

**Recommendation:** Catch specific exceptions:
```python
except (AttributeError, TypeError) as e:
    s_course_title = "title error"
```

## Summary

| Issue | Impact | Effort to Fix |
|-------|--------|---------------|
| Eager initialization of external services | High | Low |
| Redundant data structure | Medium | Low |
| Fixed sleep instead of explicit waits | Medium | Medium |
| Inefficient loop iteration | Low | Low |
| String concatenation in loop | Low | Low |
| Variable shadowing | Code Quality | Low |
| Bare except clauses | Code Quality | Low |

## Recommended Fix for PR

The most impactful and straightforward fix is **Issue #1: Eager Initialization of External Services**. This change will reduce unnecessary network overhead and resource allocation when no notification needs to be sent, which is the common case (the app checks every 3 minutes but only sends notifications when enrollment changes).
