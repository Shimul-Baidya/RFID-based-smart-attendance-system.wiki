## 1. Consistency

Consistency means following the same coding style throughout the whole project. If the naming style, spacing, indentation, and comment style are the same everywhere, the code becomes easier to read and understand.

In Python, consistency is very important because many people may work on the same project. If everyone follows the same standard, the code looks clean and organized.

## 2. Naming Conventions

Naming conventions help us write meaningful names for variables, functions, classes, and constants. Good names make the code easier to understand.

### 2.1 Variables and Functions

Variables and functions should be written in lowercase letters, with underscores between words. This naming style is called snake_case.

**Example:**

```python
# Good Practice
student_name = "Ayesha"


def show_student_name():
    print(student_name)


show_student_name()


# Bad Practice
s = "Ayesha"


def show():
    print(s) show()
```

### 2.2 Constants

Constants are values that are not expected to change while the program is running. They should be written in uppercase letters, with underscores between words

**Example:**

```python
# Good Practice
student_name = "Ayesha"


def show_student_name():
    print(student_name)


show_student_name()


# Bad Practice
s = "Ayesha"


def show():
    print(s) show()
```

### 2.3 Classes

Class names should be written in PascalCase. Each word should begin with a capital letter, without underscores between the words.

**Example:**

```python
# Good Practice
class StudentProfile:

    def show_info(self):
        print("Student profile")


student = StudentProfile()
student.show_info()


# Bad Practice
class studentprofile:

    def show_info(self):
        print("Student profile")


student = studentprofile()
student.show_info()
```

### 2.4 Methods and Instance Variables

Methods and instance variables should be written in snake_case.

**Example:**

```python
# Good Practice
class Student:
    def __init__(self):
        self.student_name = "Ayesha"

    def show_student_name(self):
        print(self.student_name)


student = Student()
student.show_student_name()


# Bad Practice
class StudentBad:
    def __init__(self):
        self.studentName = "Ayesha"

    def showStudentName(self):
        print(self.studentName)


student = StudentBad()
student.showStudentName()
```

### 2.5 Protected and Private Variables and Methods

A single leading underscore indicates that a variable or method is intended for internal or protected use. Two leading underscores apply name mangling and are used for private-like members.

**Example:**

```python
class ExampleClass:
    def __init__(self):
        self.public_variable = "Public"
        self._protected_variable = "Protected"
        self.__private_variable = "Private"

    def public_method(self):
        print("This is a public method")

    def _protected_method(self):
        print("This is a protected method")

    def __private_method(self):
        print("This is a private method")
```

## 3. Layout Conventions

Layout conventions help keep the code neat and readable.

### 3.1 Indentation

Python uses indentation to define code blocks. PEP 8 recommends using 4 spaces for indentation.

**Example:**

```python
# Good Practice
mark = 75

if mark >= 40:
    print("Passed")
else:
    print("Failed")


# Bad Practice
mark = 75

if mark >= 40:
print("Passed")
else:
print("Failed")
```

### 3.2 Maximum Line Length

Long lines should be avoided. If a line becomes too long, it should be divided into smaller lines.

**Example:**

```python
# Good Practice
message = (
    "Welcome to the Python coding standard report."
)

print(message)


# Bad Practice
message = "Welcome to the Python coding standard report."

print(message)
```

### 3.3 Whitespace Around Operators

Spaces should be used around operators to make expressions clean.

**Example:**

```python
# Good Practice
a = 10
b = 5
sum_result = a + b

print(sum_result)


# Bad Practice
a=10
b=5
sum_result=a+b

print(sum_result)
```

## 4. Comments and Documentation

Comments and documentation help explain the code. They are useful when the logic is not very clear.

### 4.1 Single-Line Comments

Single-line comments start with the # symbol.

**Example:**

```python
# Good Practice
# Print the student's name
student_name = "Ayesha"
print(student_name)


# Bad Practice
# Name
student_name = "Ayesha"
print(student_name)
```

### 4.2 Inline Comments

Inline comments are written beside the code. They should be short and meaningful.

**Example:**

```python
# Good Practice
age = 21  # Student age

print(age)


# Bad Practice
age = 21 #age

print(age)
```

### 4.3 Docstrings

Docstrings are written inside triple quotes. They explain what a function or class does.

**Example:**

```python
# Good Practice
def greet_student():
    """
    Print a greeting message for a student.
    """
    print("Welcome, student!")


greet_student()


# Bad Practice
def greet():
    print("Welcome, student!")


greet()
```

## 5. Security

Security means protecting the program and user data. Passwords and secret information should not be written directly in the code. User input should also be checked before using it.

**Example:**

```python
# Good Practice
password = input("Enter password: ")

if len(password) < 6:
    print("Password is too short")
else:
    print("Password accepted")


# Bad Practice
password = "12345"

print(password)
```

## 6. References

1. Python Software Foundation. [“PEP 8 – Style Guide for Python Code.”](https://peps.python.org/pep-0008/?utm_source=chatgpt.com)
2. [Python Official Documentation.](https://docs.python.org/3/)
3. Real Python. [“How to Write Beautiful Python Code With PEP 8.”](https://realpython.com/python-pep8/)
4. [W3Schools Python](https://www.w3schools.com/python/) Tutorial.
5. [GeeksforGeeks](https://www.geeksforgeeks.org/python/pep-8-coding-style-guide-python/) Python Coding Standards.