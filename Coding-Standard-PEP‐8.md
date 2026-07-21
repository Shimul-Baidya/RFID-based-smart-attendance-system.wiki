# Python and FastAPI Coding Standards

**Prepared by:** Md. Ahad Siddiki, Zakia Binta Syeed, Jemima Rahman Appi

> “Using a disciplined style of programming will save you time whenever you have to read your program or debug it.”
> -- *CS 1110 Fall 2024 (2024)*

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Guiding Principles](#2-guiding-principles)
- [3. Layout Conventions](#3-layout-conventions)
  - [3.1 Indentation](#31-indentation)
  - [3.2 Maximum Line Length](#32-maximum-line-length)
  - [3.3 Blank Lines](#33-blank-lines)
  - [3.4 Whitespace and Punctuation](#34-whitespace-and-punctuation)
- [4. Import Statements](#4-import-statements)
- [5. Naming Conventions](#5-naming-conventions)
  - [5.1 Variables and Functions](#51-variables-and-functions)
  - [5.2 Constants](#52-constants)
  - [5.3 Classes](#53-classes)
  - [5.4 Methods and Instance Variables](#54-methods-and-instance-variables)
  - [5.5 Protected and Private Members](#55-protected-and-private-members)
  - [5.6 Naming Summary](#56-naming-summary)
- [6. Comparisons and Common Patterns](#6-comparisons-and-common-patterns)
  - [6.1 Prefer `!=` and `not in`](#61-prefer--and-not-in)
  - [6.2 Compare with `None` Using `is`](#62-compare-with-none-using-is)
  - [6.3 Boolean Comparisons](#63-boolean-comparisons)
- [7. Type Hints and Function Design](#7-type-hints-and-function-design)
  - [7.1 Function Signatures](#71-function-signatures)
  - [7.2 Common Type-Hint Patterns](#72-common-type-hint-patterns)
  - [7.3 Function Design Rules](#73-function-design-rules)
- [8. Comments and Documentation](#8-comments-and-documentation)
  - [8.1 Single-Line Comments](#81-single-line-comments)
  - [8.2 Inline Comments](#82-inline-comments)
  - [8.3 Docstrings](#83-docstrings)
- [9. Error Handling and Exceptions](#9-error-handling-and-exceptions)
  - [9.1 Raising Exceptions](#91-raising-exceptions)
  - [9.2 Catching Exceptions](#92-catching-exceptions)
  - [9.3 Custom Exceptions and Exception Chaining](#93-custom-exceptions-and-exception-chaining)
- [10. Security and Configuration](#10-security-and-configuration)
  - [10.1 Protecting Sensitive Information](#101-protecting-sensitive-information)
  - [10.2 Input Validation](#102-input-validation)
  - [10.3 Environment Variables](#103-environment-variables)
- [11. FastAPI Coding Standards](#11-fastapi-coding-standards)
  - [11.1 Project Structure](#111-project-structure)
  - [11.2 Router Organization](#112-router-organization)
  - [11.3 Schemas and Data Validation](#113-schemas-and-data-validation)
  - [11.4 Separating Routes and Business Logic](#114-separating-routes-and-business-logic)
  - [11.5 HTTP Error Handling](#115-http-error-handling)
  - [11.6 HTTP Status Codes](#116-http-status-codes)
- [12. Development Tools](#12-development-tools)
- [13. References](#13-references)

---

# 1. Introduction

This document defines the Python and FastAPI coding standards that will be followed throughout the project.

Following a shared coding standard makes the source code easier to:

- Read
- Understand
- Review
- Test
- Debug
- Maintain
- Extend

A common coding style also helps team members collaborate without unnecessary confusion. Everyone contributing to the project should follow these standards.

---

# 2. Guiding Principles

The following principles should guide all development work:

1. **Write readable code.** Code is read more often than it is written.
2. **Prefer simple solutions.** Avoid complicated or tricky code when a clear solution is available.
3. **Use meaningful names.** Names should describe the purpose of variables, functions, classes, and modules.
4. **Be consistent.** Follow the same naming, spacing, indentation, import, and documentation style throughout the project.
5. **Separate responsibilities.** Each function, class, and module should have a clear purpose.
6. **Use automated tools.** Formatters, linters, type checkers, and tests should be used to maintain code quality.

Project-wide consistency is more important than individual coding preferences.

---

# 3. Layout Conventions

## 3.1 Indentation

Python uses indentation to define code blocks.

The team must use **4 spaces** for each indentation level. Tabs and spaces must not be mixed because this can cause a `TabError`.

### Good Practice

```python
mark = 75

if mark >= 40:
    print("Passed")
else:
    print("Failed")
```

### Bad Practice

```python
mark = 75

if mark >= 40:
print("Passed")
else:
print("Failed")
```

Editors should be configured to insert four spaces when the Tab key is pressed.

---

## 3.2 Maximum Line Length

Code lines should normally be limited to **79 characters**. Comments and docstrings should preferably remain within **72 characters** when practical.

Long expressions should be divided across multiple lines using parentheses.

### Good Practice

```python
message = (
    "Welcome to the Python and FastAPI coding standards "
    "used by our development team."
)

print(message)
```

### Bad Practice

```python
message = "Welcome to the Python and FastAPI coding standards used by our development team, where every developer must follow the same rules."
```

Long conditions should also be divided clearly.

### Good Practice

```python
if (
    student.is_active
    and student.rfid_card is not None
    and student.course_id == selected_course_id
):
    mark_attendance(student)
```

### Bad Practice

```python
if student.is_active and student.rfid_card is not None and student.course_id == selected_course_id:
    mark_attendance(student)
```

---

## 3.3 Blank Lines

Blank lines should be used to separate logical sections of code.

Follow these rules:

- Use **two blank lines** between top-level functions.
- Use **two blank lines** between top-level classes.
- Use **one blank line** between methods inside a class.
- Use blank lines inside functions only when they separate logical steps.

```python
class Student:
    def add_student(self) -> None:
        print("Student added")

    def delete_student(self) -> None:
        print("Student deleted")


def mark_attendance() -> None:
    print("Attendance marked")


def generate_report() -> None:
    print("Report generated")
```

---

## 3.4 Whitespace and Punctuation

Spaces should be used around assignment, arithmetic, and comparison operators.

### Good Practice

```python
first_mark = 75
second_mark = 80
total_mark = first_mark + second_mark

is_passed = total_mark >= 80
```

### Bad Practice

```python
first_mark=75
second_mark=80
total_mark=first_mark+second_mark

is_passed=total_mark>=80
```

Do not add spaces around `=` when it is used for keyword arguments or default parameter values.

### Good Practice

```python
def create_student(
    name: str,
    is_active: bool = True,
) -> None:
    print(name, is_active)


create_student(
    name="Ayesha",
    is_active=True,
)
```

Do not place spaces immediately inside parentheses, brackets, or braces.

### Good Practice

```python
show_student("Ayesha", 21)

marks = [70, 80, 90]

student = {
    "name": "Ayesha",
    "roll": 371,
}
```

### Bad Practice

```python
show_student( "Ayesha", 21 )

marks = [ 70, 80, 90 ]

student = { "name": "Ayesha", "roll": 371 }
```

A comma or colon should normally have one space after it and no space before it.

```python
student_names = ["Ayesha", "Rahim", "Karim"]

student = {
    "name": "Ayesha",
    "age": 21,
}
```

Slices are an exception. Colons in slices normally do not have spaces around them.

```python
selected_students = students[0:5]
```

Spaces may be used in a slice when an arithmetic expression is involved.

```python
selected_students = students[start_index:end_index + 1]
```

---

# 4. Import Statements

Imports must be organized clearly.

## Rules

- Write one module import per line.
- Do not use wildcard imports such as `from module import *`.
- Place imports at the beginning of the file.
- Organize imports into three groups:
  1. Standard-library imports
  2. Third-party imports
  3. Local application imports
- Leave one blank line between import groups.
- Remove unused imports.
- Use absolute imports where practical.

### Good Practice

```python
# Standard-library imports
import logging
import os
from datetime import datetime

# Third-party imports
from fastapi import APIRouter, HTTPException, status
from pydantic import BaseModel

# Local application imports
from app.schemas.student_schema import StudentCreate
from app.services.student_service import create_student
```

### Bad Practice

```python
import logging, os
from fastapi import *
from app.schemas.student_schema import StudentCreate
```

Importing multiple specific items from the same module is acceptable.

```python
from fastapi import APIRouter, HTTPException, status
```

Long imports should be divided using parentheses.

```python
from app.schemas.student_schema import (
    StudentCreate,
    StudentResponse,
    StudentUpdate,
)
```

---

# 5. Naming Conventions

Names are an important communication tool in source code. They should clearly describe the purpose of an identifier.

Avoid unclear names such as:

```python
x
data
temp
value
do_it
process
```

These names may only be acceptable in very small and obvious contexts.

---

## 5.1 Variables and Functions

Variables and functions should use `snake_case`.

### Good Practice

```python
student_name = "Ayesha"
attendance_percentage = 85.5


def show_student_name() -> None:
    print(student_name)


show_student_name()
```

### Bad Practice

```python
s = "Ayesha"
attendancePercentage = 85.5


def show():
    print(s)


show()
```

Function names should normally begin with a verb because functions perform actions.

### Good Examples

```python
create_student()
assign_rfid_card()
mark_attendance()
generate_report()
find_student_by_roll()
```

---

## 5.2 Constants

Constants should use uppercase letters with underscores between words. This style is called `UPPER_SNAKE_CASE`.

### Good Practice

```python
MAX_LOGIN_ATTEMPTS = 5
DEFAULT_PAGE_SIZE = 20
ATTENDANCE_THRESHOLD = 75
```

### Bad Practice

```python
maxLoginAttempts = 5
defaultpagesize = 20
attendance_threshold = 75
```

Python does not prevent a constant from being reassigned. The uppercase naming convention communicates that the value should remain unchanged.

The `Final` type may also be used.

```python
from typing import Final


MAX_LOGIN_ATTEMPTS: Final[int] = 5
```

---

## 5.3 Classes

Class names should use `PascalCase`.

Each word should begin with a capital letter, without underscores between words.

### Good Practice

```python
class StudentProfile:
    def show_information(self) -> None:
        print("Student profile")


student = StudentProfile()
student.show_information()
```

### Bad Practice

```python
class student_profile:
    def show_information(self) -> None:
        print("Student profile")


student = student_profile()
student.show_information()
```

---

## 5.4 Methods and Instance Variables

Methods and instance variables should use `snake_case`.

### Good Practice

```python
class Student:
    def __init__(self, student_name: str) -> None:
        self.student_name = student_name

    def show_student_name(self) -> None:
        print(self.student_name)


student = Student("Ayesha")
student.show_student_name()
```

### Bad Practice

```python
class Student:
    def __init__(self, studentName):
        self.studentName = studentName

    def showStudentName(self):
        print(self.studentName)
```

---

## 5.5 Protected and Private Members

Python does not enforce access modifiers in the same way as Java or C++.

A single leading underscore indicates that a variable or method is intended for internal or protected use.

```python
class StudentService:
    def __init__(self) -> None:
        self._student_cache: dict[int, str] = {}

    def _clear_cache(self) -> None:
        self._student_cache.clear()
```

Two leading underscores activate name mangling and may be used for private-like members.

```python
class Account:
    def __init__(self, password_hash: str) -> None:
        self.__password_hash = password_hash

    def __verify_password(self, password: str) -> bool:
        return bool(password)
```

Double-leading underscores should be used sparingly. They are mainly useful for preventing accidental name conflicts in subclasses.

They should not be treated as a security mechanism.

---

## 5.6 Naming Summary

| Identifier | Convention | Example |
|---|---|---|
| Module | `snake_case` | `student_service.py` |
| Package | `snake_case` | `attendance_system/` |
| Variable | `snake_case` | `student_count` |
| Function | `snake_case` | `create_student()` |
| Method | `snake_case` | `mark_attendance()` |
| Class | `PascalCase` | `StudentProfile` |
| Exception class | `PascalCase` | `StudentNotFoundError` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Type alias | `PascalCase` | `StudentId` |
| Protected member | `_leading_underscore` | `_student_cache` |
| Name-mangled member | `__double_leading` | `__secret_key` |
| FastAPI file | `snake_case` | `student_controller.py` |
| API path | Lowercase plural noun | `/students` |
| Path parameter | `snake_case` | `/students/{student_id}` |
| Router tag | Title case | `Students` |

API paths should normally use plural resource names.

### Preferred

```text
/students
/students/{student_id}
/attendance-records
/rfid-cards
```

### Avoid

```text
/getStudents
/create_student
/studentData
```

HTTP methods already describe the operation, so action words are normally unnecessary in API paths.

---

# 6. Comparisons and Common Patterns

## 6.1 Prefer `!=` and `not in`

Use `!=` instead of writing `not ... ==`.

### Good Practice

```python
if student_status != "suspended":
    mark_attendance()
```

### Bad Practice

```python
if not student_status == "suspended":
    mark_attendance()
```

Use `not in` instead of writing `not ... in`.

### Good Practice

```python
if student_id not in suspended_student_ids:
    mark_attendance()
```

### Bad Practice

```python
if not student_id in suspended_student_ids:
    mark_attendance()
```

---

## 6.2 Compare with `None` Using `is`

`None` should be compared using `is` or `is not`.

### Good Practice

```python
student = find_student()

if student is None:
    print("Student not found")
```

### Bad Practice

```python
student = find_student()

if student == None:
    print("Student not found")
```

Use `is not None` when checking that a value exists.

```python
if student.rfid_card is not None:
    print("RFID card assigned")
```

---

## 6.3 Boolean Comparisons

Boolean values should normally be checked directly.

### Good Practice

```python
is_present = True

if is_present:
    print("Student is present")
```

### Bad Practice

```python
is_present = True

if is_present == True:
    print("Student is present")
```

For negative checks, use `not`.

```python
if not student.is_active:
    print("Student account is inactive")
```

---

# 7. Type Hints and Function Design

Type hints make function inputs, outputs, and data structures easier to understand.

They also allow tools such as `mypy`, Pyright, and IDEs to detect possible errors.

---

## 7.1 Function Signatures

Follow these rules:

- Add a type hint for each parameter.
- Add a return type.
- Use `None` when a function does not return a value.
- Use built-in generic types such as `list[str]` and `dict[str, int]`.
- Use `X | None` for nullable values in Python 3.10 and later.
- Divide long function signatures across multiple lines.

### Good Practice

```python
def send_email(
    recipient: str,
    subject: str,
    body: str,
    attachments: list[str] | None = None,
) -> bool:
    """Send an email and return whether it was successful."""
    return True
```

### Bad Practice

```python
def send_email(recipient, subject, body, attachments=None):
    return True
```

A function that returns nothing should explicitly use `None`.

```python
def display_student_name(student_name: str) -> None:
    print(student_name)
```

---

## 7.2 Common Type-Hint Patterns

| Pattern | Purpose |
|---|---|
| `X \| None` | A value may be of type `X` or `None` |
| `list[X]` | A list containing values of type `X` |
| `dict[K, V]` | A dictionary with key type `K` and value type `V` |
| `tuple[X, Y]` | A tuple with defined item types |
| `Final` | A value should not be reassigned |
| `TypeVar` | Generic functions or classes |
| `Protocol` | Structural typing with type safety |
| `TypedDict` | Defines the expected structure of a dictionary |
| `cast()` | Helps a type checker understand a value's type |

### Example Using `TypedDict`

```python
from typing import TypedDict


class StudentData(TypedDict):
    name: str
    roll: int
    is_active: bool


def display_student(student: StudentData) -> None:
    print(student["name"])
```

Advanced typing features should only be used when they improve clarity. They should not make simple code unnecessarily complicated.

---

## 7.3 Function Design Rules

A function should be focused, readable, and easy to test.

Follow these rules:

- A function should perform one main task.
- Keep functions short whenever practical.
- Use descriptive function names.
- Avoid unnecessary nesting.
- Prefer early returns when they improve readability.
- Avoid more than three or four parameters when practical.
- Use a `dataclass`, Pydantic model, or `TypedDict` for related values.
- Avoid Boolean flags that significantly change a function's behavior.
- Never use mutable objects as default parameter values.

### Good Practice

```python
def calculate_attendance_percentage(
    attended_classes: int,
    total_classes: int,
) -> float:
    if total_classes <= 0:
        raise ValueError(
            "total_classes must be greater than zero"
        )

    return attended_classes / total_classes * 100
```

### Bad Practice

```python
def attendance(
    student,
    classes,
    save,
    send_email,
    print_report,
):
    percentage = student.attended / classes * 100

    if save:
        database.save(percentage)

    if send_email:
        email_service.send(percentage)

    if print_report:
        print(percentage)

    return percentage
```

Separate unrelated responsibilities into different functions.

### Avoid Mutable Default Arguments

### Good Practice

```python
def add_student(
    student_name: str,
    student_names: list[str] | None = None,
) -> list[str]:
    if student_names is None:
        student_names = []

    student_names.append(student_name)
    return student_names
```

### Bad Practice

```python
def add_student(
    student_name: str,
    student_names: list[str] = [],
) -> list[str]:
    student_names.append(student_name)
    return student_names
```

The list in the bad example is created only once and may be unexpectedly shared between function calls.

---

# 8. Comments and Documentation

Comments and documentation should explain information that is not obvious from the code itself.

Comments should explain **why** something is done instead of repeating **what** the code already says.

---

## 8.1 Single-Line Comments

Single-line comments start with `#` followed by one space.

### Good Practice

```python
# Suspended students cannot submit attendance.
if student.is_suspended:
    raise PermissionError("Suspended student")
```

### Bad Practice

```python
# Check suspended
if student.is_suspended:
    raise PermissionError("Suspended student")
```

Avoid comments that simply repeat the code.

### Unnecessary Comment

```python
# Add one to student count.
student_count += 1
```

---

## 8.2 Inline Comments

Inline comments should be used sparingly.

They should be separated from the code by at least two spaces.

### Good Practice

```python
minimum_attendance = 75  # Department requirement
```

### Bad Practice

```python
minimum_attendance = 75 #attendance
```

If an explanation is long, place it on a separate line instead of using an inline comment.

---

## 8.3 Docstrings

Docstrings explain the purpose and behavior of modules, classes, methods, and functions.

Public modules, classes, and functions should normally include docstrings. The project should use **Google-style docstrings**.

### Rules

- Use triple double quotes.
- Start with a short summary.
- Leave a blank line before additional details.
- Document parameters under `Args`.
- Document returned values under `Returns`.
- Document expected exceptions under `Raises`.
- Do not repeat information already obvious from the signature.

### Good Practice

```python
def calculate_discount(
    price: float,
    rate: float,
) -> float:
    """Calculate the price after applying a discount.

    Args:
        price: Original price, which must be non-negative.
        rate: Discount rate between 0.0 and 1.0.

    Returns:
        The price after applying the discount.

    Raises:
        ValueError: If the price is negative or the rate is invalid.
    """
    if price < 0:
        raise ValueError(
            f"price must be non-negative, got {price}"
        )

    if not 0 <= rate <= 1:
        raise ValueError(
            f"rate must be between 0 and 1, got {rate}"
        )

    return price * (1 - rate)
```

### Bad Practice

```python
def calculate_discount(price, rate):
    return price * (1 - rate)
```

A short function may use a one-line docstring.

```python
def get_student_count() -> int:
    """Return the total number of registered students."""
    return 100
```

---

# 9. Error Handling and Exceptions

Errors should be handled in a way that makes failures understandable and traceable.

---

## 9.1 Raising Exceptions

Follow these rules:

- Raise specific exception types.
- Use clear and descriptive error messages.
- Validate data before processing it.
- Use custom exceptions for project-specific failures.
- Do not use exceptions for normal control flow.

### Good Practice

```python
def calculate_percentage(
    attended_classes: int,
    total_classes: int,
) -> float:
    if total_classes <= 0:
        raise ValueError(
            "total_classes must be greater than zero"
        )

    return attended_classes / total_classes * 100
```

### Bad Practice

```python
def calculate_percentage(attended_classes, total_classes):
    if total_classes <= 0:
        raise Exception("Error")

    return attended_classes / total_classes * 100
```

---

## 9.2 Catching Exceptions

Catch only the exceptions that the code expects.

### Good Practice

```python
try:
    student_roll = int(user_input)
except ValueError:
    print("Student roll must contain digits only")
```

### Bad Practice

```python
try:
    student_roll = int(user_input)
except:
    print("Something went wrong")
```

A bare `except:` also catches system-level exceptions such as `KeyboardInterrupt` and `SystemExit`.

Avoid catching `Exception` unless the error is logged and re-raised, or the application is at a top-level boundary.

### Good Practice

```python
import logging


logger = logging.getLogger(__name__)


try:
    attendance_service.mark_attendance(student_id)
except StudentNotFoundError:
    logger.warning(
        "Attendance failed because student %s was not found",
        student_id,
    )
    raise
```

Do not silently ignore unexpected errors.

### Bad Practice

```python
try:
    attendance_service.mark_attendance(student_id)
except Exception:
    pass
```

Use `contextlib.suppress()` only when an exception is expected and harmless.

```python
from contextlib import suppress


with suppress(FileNotFoundError):
    temporary_file.unlink()
```

---

## 9.3 Custom Exceptions and Exception Chaining

Custom exceptions should be used for project-specific errors.

```python
class AttendanceError(Exception):
    """Base exception for attendance-related failures."""


class StudentNotFoundError(AttendanceError):
    """Raised when a requested student does not exist."""


class RfidAlreadyAssignedError(AttendanceError):
    """Raised when an RFID card is already assigned."""
```

Exception chaining should be used when converting one exception into another.

```python
class GatewayError(Exception):
    """Raised when the payment gateway fails."""


class PaymentError(Exception):
    """Raised when a payment operation fails."""


def charge_payment(
    amount: float,
    card_id: str,
) -> None:
    try:
        gateway.charge(amount, card_id)
    except GatewayError as exc:
        raise PaymentError(
            f"Payment failed for card {card_id}"
        ) from exc
```

Using `from exc` preserves the original error information for debugging.

---

# 10. Security and Configuration

Security means protecting user information, application secrets, and system resources.

---

## 10.1 Protecting Sensitive Information

Passwords, secret keys, API tokens, and database credentials must not be written directly in source code.

### Good Practice

```python
import os


database_url = os.environ["DATABASE_URL"]
secret_key = os.environ["SECRET_KEY"]
```

### Bad Practice

```python
DATABASE_URL = (
    "postgresql://admin:12345@localhost/attendance"
)

SECRET_KEY = "my-secret-key"
```

Follow these rules:

- Store secrets in environment variables.
- Add `.env` to `.gitignore`.
- Never commit real credentials.
- Use `.env.example` to document required variable names.
- Never log passwords or secret tokens.
- Store passwords using a secure password-hashing algorithm.
- Do not store passwords as plain text.
- Apply minimum access permissions to accounts and services.

---

## 10.2 Input Validation

All external input should be validated before use.

External input includes:

- Form data
- URL parameters
- Query parameters
- JSON request bodies
- Uploaded files
- RFID values
- Database values from untrusted sources
- Environment variables

### Good Practice

```python
def validate_student_roll(
    student_roll: int,
) -> int:
    if student_roll <= 0:
        raise ValueError(
            "student_roll must be a positive number"
        )

    return student_roll
```

In FastAPI, Pydantic models should be used for request validation.

```python
from pydantic import BaseModel, Field


class StudentCreate(BaseModel):
    name: str = Field(
        min_length=1,
        max_length=100,
    )
    roll: int = Field(gt=0)
    email: str
```

Validation should enforce project requirements rather than only checking whether the program can execute.

---

## 10.3 Environment Variables

Environment-dependent and sensitive values should be managed using a settings class.

```python
from pydantic_settings import (
    BaseSettings,
    SettingsConfigDict,
)


class Settings(BaseSettings):
    app_name: str = (
        "RFID-Based Smart Attendance System"
    )
    database_url: str
    secret_key: str
    debug: bool = False

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
    )


settings = Settings()
```

Example `.env` file:

```text
DATABASE_URL=postgresql://username:password@localhost/attendance
SECRET_KEY=replace-with-a-secure-secret
DEBUG=false
```

The real `.env` file must not be committed.

### `.gitignore`

```text
.env
__pycache__/
*.py[cod]
.pytest_cache/
.mypy_cache/
.ruff_cache/
.venv/
```

A safe `.env.example` file may be committed.

```text
DATABASE_URL=
SECRET_KEY=
DEBUG=false
```

---

# 11. FastAPI Coding Standards

FastAPI code should follow all general Python standards described in this document.

FastAPI applications should also use a modular structure that separates routes, validation schemas, database models, and business logic.

---

## 11.1 Project Structure

The project should not place all application code inside `main.py`.

A recommended structure is:

```text
project/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── controllers/
│   │   ├── student_controller.py
│   │   ├── attendance_controller.py
│   │   └── rfid_controller.py
│   ├── models/
│   │   ├── student_model.py
│   │   ├── attendance_model.py
│   │   └── rfid_model.py
│   ├── schemas/
│   │   ├── student_schema.py
│   │   ├── attendance_schema.py
│   │   └── rfid_schema.py
│   ├── services/
│   │   ├── student_service.py
│   │   ├── attendance_service.py
│   │   └── rfid_service.py
│   └── exceptions/
│       └── attendance_exceptions.py
├── tests/
│   ├── test_students.py
│   ├── test_attendance.py
│   └── test_rfid.py
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

### Responsibilities

| Location | Responsibility |
|---|---|
| `main.py` | Creates and configures the FastAPI application |
| `controllers/` | Contains API routes and request handling |
| `models/` | Contains database or ORM models |
| `schemas/` | Contains Pydantic request and response models |
| `services/` | Contains business logic |
| `core/` | Contains configuration and security utilities |
| `exceptions/` | Contains project-specific exceptions |
| `tests/` | Contains automated tests |

---

## 11.2 Router Organization

Related endpoints should be grouped using `APIRouter`.

Each major resource should normally have its own controller file.

### `student_controller.py`

```python
from fastapi import APIRouter, HTTPException, status

from app.schemas.student_schema import (
    StudentCreate,
    StudentResponse,
)
from app.services import student_service


router = APIRouter(
    prefix="/students",
    tags=["Students"],
)


@router.post(
    "/",
    response_model=StudentResponse,
    status_code=status.HTTP_201_CREATED,
)
async def create_student(
    student_data: StudentCreate,
) -> StudentResponse:
    """Create a student profile."""
    return await student_service.create_student(
        student_data
    )


@router.get(
    "/{student_id}",
    response_model=StudentResponse,
)
async def get_student(
    student_id: int,
) -> StudentResponse:
    """Return a student by ID."""
    student = await student_service.get_student(
        student_id
    )

    if student is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Student not found",
        )

    return student
```

Routers should be registered in `main.py`.

```python
from fastapi import FastAPI

from app.controllers import (
    attendance_controller,
    rfid_controller,
    student_controller,
)


app = FastAPI(
    title="RFID-Based Smart Attendance System",
)

app.include_router(student_controller.router)
app.include_router(attendance_controller.router)
app.include_router(rfid_controller.router)
```

---

## 11.3 Schemas and Data Validation

Pydantic models should be used to validate request and response data.

Separate schemas should normally be created for:

- Creating a resource
- Updating a resource
- Returning a resource

```python
from pydantic import BaseModel, ConfigDict, Field


class StudentCreate(BaseModel):
    name: str = Field(
        min_length=1,
        max_length=100,
    )
    roll: int = Field(gt=0)
    batch: int = Field(gt=0)
    department: str = Field(
        min_length=1,
        max_length=100,
    )


class StudentUpdate(BaseModel):
    name: str | None = Field(
        default=None,
        min_length=1,
        max_length=100,
    )
    is_active: bool | None = None


class StudentResponse(BaseModel):
    id: int
    name: str
    roll: int
    batch: int
    department: str
    is_active: bool

    model_config = ConfigDict(
        from_attributes=True
    )
```

### Good Practice

```python
@router.post(
    "/",
    response_model=StudentResponse,
)
async def create_student(
    student_data: StudentCreate,
) -> StudentResponse:
    return await student_service.create_student(
        student_data
    )
```

### Bad Practice

```python
@router.post("/")
async def create_student(student):
    return await student_service.create_student(student)
```

---

## 11.4 Separating Routes and Business Logic

Controllers should handle HTTP-related responsibilities, including:

- Receiving requests
- Validating request data
- Calling a service
- Selecting a response model
- Selecting a status code
- Converting application errors into HTTP errors

Business logic should be placed in service modules.

### Controller

```python
@router.post(
    "/{student_id}/rfid",
    status_code=status.HTTP_201_CREATED,
)
async def assign_rfid_card(
    student_id: int,
    rfid_uid: str,
) -> dict[str, str]:
    await rfid_service.assign_card(
        student_id=student_id,
        rfid_uid=rfid_uid,
    )

    return {
        "message": "RFID card assigned successfully",
    }
```

### Service

```python
async def assign_card(
    student_id: int,
    rfid_uid: str,
) -> None:
    student = await student_repository.get_by_id(
        student_id
    )

    if student is None:
        raise StudentNotFoundError(
            f"Student {student_id} was not found"
        )

    existing_card = await rfid_repository.get_by_uid(
        rfid_uid
    )

    if existing_card is not None:
        raise RfidAlreadyAssignedError(
            f"RFID card {rfid_uid} is already assigned"
        )

    await rfid_repository.assign(
        student_id=student_id,
        rfid_uid=rfid_uid,
    )
```

A controller should not contain database queries and complex business rules when those responsibilities can be placed in services or repositories.

---

## 11.5 HTTP Error Handling

Use `HTTPException` when an HTTP request cannot be completed.

### Good Practice

```python
from fastapi import HTTPException, status


if student is None:
    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail="Student not found",
    )
```

### Bad Practice

```python
if student is None:
    return {
        "error": "Student not found",
    }
```

Returning an error dictionary without an appropriate status code may incorrectly produce a `200 OK` response.

Project-specific exceptions may be converted into HTTP responses using exception handlers.

```python
from fastapi import Request, status
from fastapi.responses import JSONResponse


@app.exception_handler(StudentNotFoundError)
async def handle_student_not_found(
    request: Request,
    exc: StudentNotFoundError,
) -> JSONResponse:
    return JSONResponse(
        status_code=status.HTTP_404_NOT_FOUND,
        content={
            "detail": str(exc),
        },
    )
```

---

## 11.6 HTTP Status Codes

Use meaningful HTTP status codes.

| Status Code | Usage in the Attendance System |
|---|---|
| `200 OK` | Successfully retrieved or updated a resource |
| `201 Created` | Created a student, RFID assignment, or attendance record |
| `204 No Content` | Deleted a resource successfully |
| `400 Bad Request` | Request cannot be processed because of invalid data |
| `401 Unauthorized` | Authentication is required or has failed |
| `403 Forbidden` | Authenticated user does not have permission |
| `404 Not Found` | Requested student or record does not exist |
| `409 Conflict` | RFID card or another unique value is already assigned |
| `422 Unprocessable Entity` | Request validation failed |
| `500 Internal Server Error` | Unexpected server-side failure |

Use FastAPI's named status constants rather than writing numeric values directly.

### Good Practice

```python
from fastapi import status


@router.post(
    "/",
    status_code=status.HTTP_201_CREATED,
)
async def create_student(
    student_data: StudentCreate,
) -> StudentResponse:
    return await student_service.create_student(
        student_data
    )
```

### Less Readable

```python
@router.post("/", status_code=201)
async def create_student(student_data: StudentCreate):
    return await student_service.create_student(
        student_data
    )
```

---

# 12. Development Tools

Automated tools should be used to enforce the coding standard.

| Tool | Purpose |
|---|---|
| Ruff | Linting, import checking, and formatting |
| Black | Automatic formatting when Ruff formatting is not used |
| isort | Import sorting when Ruff import sorting is not used |
| mypy or Pyright | Static type checking |
| pytest | Automated testing |
| pre-commit | Runs quality checks before a commit |
| Sphinx | Project and API documentation |

The team should configure one tool as the source of truth for each responsibility.

For example, do not configure both Ruff and isort to apply conflicting import rules.

A possible `pyproject.toml` configuration is:

```toml
[tool.ruff]
line-length = 79
target-version = "py310"

[tool.ruff.lint]
select = [
    "E",
    "F",
    "I",
    "B",
    "UP",
]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.mypy]
python_version = "3.10"
check_untyped_defs = true
disallow_untyped_defs = true
warn_return_any = true
warn_unused_ignores = true
```

Formatting and checking commands may be run as follows:

```bash
ruff check .
ruff format .
mypy app
pytest
```

---

# 13. References

1. Python Software Foundation. “PEP 8 – Style Guide for Python Code.”  
   <https://peps.python.org/pep-0008/>

2. Python Software Foundation. “Python Documentation.”  
   <https://docs.python.org/3/>

3. Python Software Foundation. “PEP 257 – Docstring Conventions.”  
   <https://peps.python.org/pep-0257/>

4. FastAPI. “FastAPI Documentation.”  
   <https://fastapi.tiangolo.com/>

5. Pydantic. “Pydantic Documentation.”  
   <https://docs.pydantic.dev/>

6. Ruff. “Ruff Documentation.”  
   <https://docs.astral.sh/ruff/>

7. Real Python. “How to Write Beautiful Python Code With PEP 8.”  
   <https://realpython.com/python-pep8/>

8. Cornell University, CS 1110. “Python Programming Style.”  
   <https://www.cs.cornell.edu/courses/cs1110/2024fa/materials/style/>

9. Stanford University. “Python Style Basics.”  
   <https://cs.stanford.edu/people/nick/py/python-style-basics.html>

10. Google. “Google Python Style Guide.”  
    <https://google.github.io/styleguide/pyguide.html>