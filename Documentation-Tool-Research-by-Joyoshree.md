# Research on Sphinx Documentation Tool

After looking into Sphinx for our project, I learnt Sphinx is solely built for Python , it's Libraries  and Frameworks. Also I found that it’s a pretty powerful tool, especially if we want our documentation to look professional.

## The Good Stuff:

The main advantage is that Sphinx is built for large projects. It can automatically generate API docs straight from our Python code, which saves a lot of manual writing. It also handles cross-referencing really well—so we can link functions and sections easily. Plus, we can export the final docs as a website (HTML) or even a PDF, which is great for handing over a manual to management.

## Basic Code format

```python
def add(a: int, b: int) -> int:
    """
    Add two numbers.

    Args:
        a (int): First number.
        b (int): Second number.

    Returns:
        int: Sum of the numbers.
    """
    return a + b


def divide(a, b):
    """
    Divide two numbers.

    Args:
        a (int): Dividend.
        b (int): Divisor.

    Raises:
        ZeroDivisionError:
            If b is zero.

    Returns:
        float: Division result.
    """
    if b == 0:
        raise ZeroDivisionError("Division by zero")
    return a / b

```
## Learning Resources I Used:

- Official Website: https://www.sphinx-doc.org/
- Quickstart Guide: https://www.sphinx-doc.org/en/master/usage/quickstart.html
- Read the Docs Theme: https://sphinx-rtd-theme.readthedocs.io/