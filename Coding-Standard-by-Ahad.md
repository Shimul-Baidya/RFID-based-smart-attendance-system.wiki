# Python and FastAPI Coding Style Guidelines

**Author:** Md. Ahad Siddiki

> “Using a disciplined style of programming will save you time whenever you have to read your program or debug it.”  
> — *CS 1110 Fall 2024 (2024)*

## Table of Contents

- [1. Python](#1-python)
  - [1.1 Tab vs Spaces](#11-tab-vs-spaces)
  - [1.2 Line Length](#12-line-length)
  - [1.3 Blank Lines](#13-blank-lines)
  - [1.4 Import Statements](#14-import-statements)
  - [1.5 Parentheses: No Spaces](#15-parentheses-no-spaces)
  - [1.6 Space After a Comma or Colon](#16-space-after-a-comma-or-colon)
    - [1.6.1 Slice Exception](#161-slice-exception)
  - [1.7 Prefer `!=` and `not in`](#17-prefer--and-not-in)
  - [1.8 Compare with `None` Using `is` or `is not`](#18-compare-with-none-using-is-or-is-not)
  - [1.9 Boolean Comparisons](#19-boolean-comparisons)
  - [1.10 Avoid Bare `except`](#110-avoid-bare-except)
- [2. FastAPI](#2-fastapi)
  - [2.1 Generic Project Structure](#21-generic-project-structure)
  - [2.2 Naming Convention](#22-naming-convention)
  - [2.3 Router Organization](#23-router-organization)
  - [2.4 Schemas and Type Hints](#24-schemas-and-type-hints)
  - [2.5 Error Handling](#25-error-handling)
  - [2.6 Configuration and Environment Variables](#26-configuration-and-environment-variables)
- [References](#references)

---

## 1. Python

### 1.1 Tab vs Spaces

Python uses indentation to structure code. The development team should not mix tabs and spaces because doing so can trigger the following error:

```text
TabError: inconsistent use of tabs and spaces in indentation
```

The team should use one indentation style consistently. Spaces are preferred. If tabs and spaces are mixed, the program may produce indentation errors. In this project, team members should always use **4 spaces** for each indentation level.

### 1.2 Line Length

In Python, it is good practice to keep each line of code short and readable. A long line can make the code difficult to understand.

For this project, the team should try to keep each line within **79 characters**. This convention is a historical artifact of older computers displaying only 80 characters per line in a command prompt. It is now considered a natural length for a single line of code (CS 1110 Fall 2024, 2024).

If a line becomes too long, it should be divided into multiple lines. Parentheses can be used to break long conditions or expressions into readable parts.

**Bad practice:**

```python
if (width == 0 and
        height == 0
        and color == "red" and
        emphasis == "strong" or highlight > 100):
    pass
```

**Good practice:**

```python
if (
    width == 0
    and height == 0
    and color == "red"
    and emphasis == "strong"
    or highlight > 100
):
    pass
```

### 1.3 Blank Lines

Because Python is whitespace-significant, blank lines should be used to separate different parts of the code and make the program easier to read.

- Functions and class definitions should be separated by **two blank lines**.
- Methods within a class definition should be separated by **one blank line**.

```python
class Student:
    def add_student(self):
        print("Student added")

    def delete_student(self):
        print("Student deleted")


def mark_attendance():
    print("Attendance marked")


def generate_report():
    print("Report generated")
```

### 1.4 Import Statements

In Python, import statements should usually be written on separate lines. This makes the code cleaner and easier to read. The development team should avoid importing multiple modules on one line.

Imports should be organized into three groups:

1. Standard-library imports
2. Related third-party imports
3. Local application imports

A blank line should be placed between each group. Local application imports refer to modules developed within the project, such as controllers, schemas, services, and database modules.

**Good practice:**

```python
# Standard-library imports
import math
import os
import sys

# Third-party imports
from fastapi import APIRouter

# Local application imports
from app.schemas.student_schema import StudentCreate
from app.services.student_service import create_student
```

**Bad practice:**

```python
import os, sys, math
```

Different modules should normally be imported on separate lines. However, when importing multiple specific items from the same module, using commas is acceptable.

```python
from subprocess import PIPE, Popen
```

The `from` keyword should be limited to imports that are used heavily within the current module and are guaranteed not to collide with existing functions or variables.

### 1.5 Parentheses: No Spaces

The left and right parentheses and square brackets should not have spaces separating them from their contents. The left parenthesis for a function call should be placed directly next to the function name.

```python
run_along(1, 2 * 3, "hi")
bark()
lst = [1, 2, z * 6]
print(lst)
```

### 1.6 Space After a Comma or Colon

A comma or colon should have one space after it but no space before it. This matches standard English formatting for commas and colons.

```python
test1(1, "hello", 42)
list1 = [1, 2, 3]
dict1 = {"a": 1, "b": 2}
```

#### 1.6.1 Slice Exception

Slices are an exception to the rule of placing a space after a colon. It is acceptable for a colon in a slice to have no spaces around it.

```python
s[start:end + 1]
```

### 1.7 Prefer `!=` and `not in`

The following forms are equivalent, but the shorter `!=` and `not in` forms are preferred.

```python
# Not preferred
if not s == "donut":
    ...

# Preferred
if s != "donut":
    ...

# Not preferred
if not "donut" in foods:
    ...

# Preferred
if "donut" not in foods:
    ...
```

### 1.8 Compare with `None` Using `is` or `is not`

In Python, `None` is a special singleton object. The `is` operator checks whether two variables refer to the same object, while `==` checks whether their values are equal.

**Good practice:**

```python
email = None

if email is None:
    print("Email is missing")
```

**Bad practice:**

```python
email = None

if email == None:
    print("Email is missing")
```

### 1.9 Boolean Comparisons

Boolean values should be checked directly instead of being compared with `True` or `False`.

**Good practice:**

```python
is_present = True

if is_present:
    print("Student is present")
```

**Bad practice:**

```python
is_present = True

if is_present == True:
    print("Student is present")
```

### 1.10 Avoid Bare `except`

Specific exceptions should be used instead of a bare `except` statement.

**Good practice:**

```python
try:
    number = int("abc")
except ValueError:
    print("This is not a number")
```

**Bad practice:**

```python
try:
    number = int("abc")
except:
    print("Something went wrong")
```

---

## 2. FastAPI

FastAPI code should follow general Python coding conventions. The following core practices will be used to keep the project organized and maintainable (FastAPI, 2026).

### 2.1 Generic Project Structure

The application should be divided into separate modules instead of placing all code inside `main.py`. The following is a draft project structure:

```text
project/
├── app/
│   ├── main.py
│   ├── database.py
│   ├── controllers/
│   ├── models/
│   ├── schemas/
│   └── services/
└── tests/
```

- `main.py` creates the FastAPI application.
- `controllers/` contains API routes.
- `models/` contains database models.
- `schemas/` contains request and response models.
- `services/` contains business logic.
- `tests/` contains test files.

### 2.2 Naming Convention

FastAPI code should follow normal Python naming rules.

| Component | Style | Example |
|---|---|---|
| Files | `snake_case` | `user_controller.py` |
| Functions | `snake_case` | `create_user()` |
| Variables | `snake_case` | `user_id` |
| Classes | `PascalCase` | `UserCreate` |
| API paths | lowercase | `/users` |

### 2.3 Router Organization

Related API endpoints should be grouped using `APIRouter`.

```python
from fastapi import APIRouter

router = APIRouter(
    prefix="/users",
    tags=["Users"],
)
```

Routers should be included in `main.py`.

```python
from fastapi import FastAPI

from app.controllers import user_controller

app = FastAPI()

app.include_router(user_controller.router)
```

### 2.4 Schemas and Type Hints

Pydantic models should be used to validate request and response data. Function parameters should include type hints.

**Good practice:**

```python
from pydantic import BaseModel


class UserCreate(BaseModel):
    name: str
    email: str


@router.post("/")
async def create_user(user: UserCreate):
    return await user_service.create_user(user)
```

**Bad practice:**

Do not accept unstructured data without type hints.

```python
@router.post("/")
async def create_user(user):
    return await user_service.create_user(user)
```

### 2.5 Error Handling

Use meaningful HTTP status codes and raise `HTTPException` when a request cannot be completed.

**Good practice:**

```python
from fastapi import HTTPException, status

if student is None:
    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail="Student not found",
    )
```

**Bad practice:**

```python
if student is None:
    return {
        "error": "Student not found",
    }
```

**Suggested status codes for this project:**

| Status Code | Use in the Attendance System |
|---|---|
| `200 OK` | Successful retrieval or update |
| `201 Created` | Student or attendance record created |
| `204 No Content` | Resource deleted successfully |
| `400 Bad Request` | Request data cannot be processed |
| `401 Unauthorized` | User is not authenticated |
| `403 Forbidden` | User does not have permission |
| `404 Not Found` | Requested student or record does not exist |
| `409 Conflict` | RFID card is already assigned |

### 2.6 Configuration and Environment Variables

Sensitive or environment-dependent values should not be written directly inside source code. Database URLs, secret keys, and similar values should be loaded from environment variables or a settings class. FastAPI documents the use of Pydantic Settings for this purpose.

**Good practice:**

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    database_url: str
    secret_key: str

    model_config = SettingsConfigDict(
        env_file=".env",
    )


settings = Settings()
```

**Bad practice:**

```python
DATABASE_URL = (
    "postgresql://admin:12345@localhost/attendance"
)
SECRET_KEY = "my-secret-key"
```

The `.env` file should be listed in `.gitignore` and must not be pushed to a public Git repository. A separate `.env.example` file may be committed to show the required variable names without exposing real secrets.

---

## References

1. CS 1110 Fall 2024. (2024). *Python Programming Style*. Available at: <https://www.cs.cornell.edu/courses/cs1110/2024fa/materials/style/#code-layout> (Accessed 24 June 2026).
2. Stanford University. (2025). *Python Style Basics*. Available at: <https://cs.stanford.edu/people/nick/py/python-style-basics.html>.
3. FastAPI. (2026). *FastAPI Documentation*. Available at: <https://fastapi.tiangolo.com/> (Accessed 3 July 2026).