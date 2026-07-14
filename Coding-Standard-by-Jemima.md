# Coding Standards

**Author:** Jemima Rahman Appi

## Table of Contents

- [Introduction](#introduction)
- [1. Guiding Principles](#1-guiding-principles)
- [2. Imports](#2-imports)
- [3. Naming Conventions](#3-naming-conventions)
- [4. Function Signatures](#4-function-signatures)
- [5. Common Patterns](#5-common-patterns)
- [6. Docstrings](#6-docstrings)
- [7. Function Design](#7-function-design)
- [8. Error Handling & Exceptions](#8-error-handling--exceptions)
- [9. Catching Exceptions](#9-catching-exceptions)

---

# Introduction

This document explains the Python coding standards used in our software project.

Following the same coding style makes code easier to read, understand, test, and maintain. It also helps team members work together without confusion.

Everyone working on the project should follow these standards.

---

# 1. Guiding Principles

Follow these basic rules when writing code:

- Write code that is easy to read. Remember, people will read your code more often than they write it.

- Be clear and simple. Avoid writing complex or tricky code when a simple solution works.

- Be consistent. Follow the same style throughout the project instead of using personal preferences.

- Use automatic tools. Linters and code formatters can automatically keep your code clean and consistent.

---

# 2. Imports

Imports should be organized neatly.

## Rules

- Write one import statement per line.
- Arrange imports in the following order:
  1. Standard Python libraries
  2. Third-party libraries
  3. Local project modules
- Leave one blank line between each group.
- Use `ruff` and `isort` to automatically sort imports.
- Do not use wildcard imports (`from module import *`).

### ✓ Good

<img width="455" height="360" alt="image" src="https://github.com/user-attachments/assets/9a72ab3c-2150-4818-bc18-c7cf4fc8c408" />

### ✗ Bad

<img width="481" height="281" alt="image" src="https://github.com/user-attachments/assets/9816eee2-0260-4ae0-9afc-51be69d6cae5" />


# 3. Naming Conventions

Names are the primary communication tool in code. Choose names that clearly describe what a variable, function, or class does.

| Identifier | Convention & Example |
|------------|----------------------|
| module / package | `snake_case` → `data_loader.py`, `auth_utils/` |
| variable | `snake_case` → `user_count`, `file_path` |
| function / method | `snake_case` → `get_user()`, `parse_config()` |
| class | `PascalCase` → `UserProfile`, `HttpClient` |
| constant | `UPPER_SNAKE` → `MAX_RETRIES`, `DEFAULT_TIMEOUT` |
| type alias | `PascalCase` → `UserId = int`, `Headers = dict[str, str]` |
| private attribute | `_leading_underscore` → `_cache`, `_token` |
| name-mangled | `__double_leading` → `__secret` (use sparingly) |

### ✓ Good

<img width="531" height="324" alt="image" src="https://github.com/user-attachments/assets/8d76d6ae-0c13-4cbe-b584-903d5863703b" />

### ✗ Bad

<img width="499" height="296" alt="image" src="https://github.com/user-attachments/assets/903389be-f3a1-4514-a84f-57a8da524415" />

---

---

# 4. Function Signatures

Always specify the types of function inputs and outputs.

## Rules

- Add type hints for every parameter.
- Add the return type.
- If the function returns nothing, use `None`.
- Use built-in generic types like `list[str]` and `dict[str, int]`.

```python
def send_email(
    recipient: str,
    subject: str,
    body: str,
    attachments: list[str] | None = None,
) -> bool:
    """Send an email. Returns True on success."""
    return True
```

### ✓ Good

The example above follows the coding standard.

### ✗ Bad

```python
def send_email(
    recipient,
    subject,
    body,
    attachments=None,
):
    return True
```

---

# 5. Common Patterns

| Pattern | Usage |
|---------|-------|
| `X \| None` | Preferred over `Optional[X]` in Python 3.10+ |
| `list[X]` / `dict[K, V]` | Built-in generics (Python 3.9+); no typing import needed |
| `TypeVar` | Generic functions and classes with shared type constraints |
| `Protocol` | Structural subtyping (duck typing with type safety) |
| `TypedDict` | Type-safe dictionary shapes for configs and API payloads |
| `Final` | Mark constants that must not be reassigned |
| `cast()` | Last resort when mypy cannot infer a type; add a comment why |

---

# 6. Docstrings

A docstring explains what a module, class, or function does.

## Rules

- Every public module, class, and function should have a docstring.
- Use Google-style docstrings.
- The first line should briefly describe the function.
- Leave one blank line before writing more details.

```python
def calculate_discount(price: float, rate: float) -> float:
    """Calculate the discounted price.

    Args:
        price: Original price in USD, must be non-negative.
        rate: Discount rate between 0.0 and 1.0.

    Returns:
        The price after applying the discount.

    Raises:
        ValueError: If rate is outside [0, 1] or price is negative.
    """

    if price < 0:
        raise ValueError(f"price must be non-negative, got {price}")

    if not 0 <= rate <= 1:
        raise ValueError(f"rate must be in [0, 1], got {rate}")

    return price * (1 - rate)


# Test cases
print(calculate_discount(100.0, 0.20))
print(calculate_discount(250.0, 0.10))
```

### ✓ Good

<img width="846" height="89" alt="image" src="https://github.com/user-attachments/assets/751997fd-e995-4ea4-a4aa-53cdd3a78502" />

### ✗ Bad

<img width="907" height="94" alt="image" src="https://github.com/user-attachments/assets/5e7f6634-1fb7-4240-8e9c-0ef2270832e2" />


---

# 7. Function Design

A good function should be simple and easy to understand.

## Rules

- A function should perform only one task.
- Keep functions short whenever possible.
- Try to use fewer than four parameters. If more are needed, use a `dataclass` or `TypedDict`.
- Avoid using Boolean flags (`True` or `False`) to change function behavior. Instead, create separate functions.
- Never use mutable objects like lists or dictionaries as default parameter values.

### ✓ Good

<img width="714" height="288" alt="image" src="https://github.com/user-attachments/assets/efabbc10-b4e3-4f2c-898b-e5460dc20018" />

### ✗ Bad

<img width="825" height="164" alt="image" src="https://github.com/user-attachments/assets/0455065a-f34d-471f-baf7-ec46b476ffa3" />

---

# 8. Error Handling & Exceptions

Errors should be handled carefully so that problems are easy to find and fix.

## Raising Exceptions

### Rules

- Raise specific exceptions, not just `Exception`.
- Write clear error messages that explain the problem.
- Create custom exception classes for project-specific errors.
- Use exception chaining (`raise ... from ...`) to keep the original error information.

```python
from dataclasses import dataclass


@dataclass
class Receipt:
    transaction_id: str
    amount: float


class GatewayError(Exception):
    """Raised when the payment gateway fails."""


class PaymentError(Exception):
    """Raised when a payment operation fails."""


class Gateway:
    def charge(self, amount: float, card_id: str) -> Receipt:
        if card_id == "INVALID":
            raise GatewayError("Card declined")

        return Receipt(
            transaction_id="TXN12345",
            amount=amount,
        )


gateway = Gateway()


def charge(amount: float, card_id: str) -> Receipt:
    if amount <= 0:
        raise ValueError(
            f"amount must be positive, got {amount}"
        )

    try:
        return gateway.charge(amount, card_id)

    except GatewayError as exc:
        raise PaymentError(
            f"Charge failed for card {card_id}"
        ) from exc


# Test
try:
    receipt = charge(150.0, "CARD123")
    print("Payment Successful!")
    print(receipt)

except PaymentError as e:
    print(e)
```

---

# 9. Catching Exceptions

## Rules

- Catch the specific exception you expect.
- Never use a bare `except:` statement.
- Always log the error or raise it again.
- Use `contextlib.suppress()` only when an error is expected and harmless.

### ✓ Good

<img width="509" height="181" alt="image" src="https://github.com/user-attachments/assets/4bff0783-ff9f-4aca-b2ce-13945817b9c9" />
### ✗ Bad

<img width="561" height="171" alt="image" src="https://github.com/user-attachments/assets/dd7f20e6-53d8-4152-8e0b-a94199953914" />

---