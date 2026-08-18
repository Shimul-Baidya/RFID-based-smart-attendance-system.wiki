## Unit Testing Tool: pytest

Unit testing is applied to individual parts of a software product. For our Python project, we selected `pytest` as the unit testing tool.

## Benefits

- Simple syntax
- Less boilerplate code
- Easy test discovery
- Easy to maintain
- Works well with GitHub Actions

## Why pytest?

Python also has a built-in testing library called `unittest`. However, we selected `pytest` because it is simpler to write and requires less code. It also provides useful features such as fixtures and parameterized testing.

## Steps

1. Install pytest.

```bash
pip install pytest
```

2. Create a `tests` folder.

3. Create test files such as `test_customer.py`.

4. Write test functions starting with `test_`.

```python
def test_add():
    assert add(2, 3) == 5
```

5. Run the tests.

```bash
pytest
```

6. If all tests pass, pytest will show the tests as passed. Otherwise, it will show the failed test and error details.

---

Suppose we have a function that checks whether an RFID card belongs to a registered student:
```python
def is_registered_card(card_id, registered_cards):
    return card_id in registered_cards
```
The pytest unit test can be:
```python
def test_registered_card():
    registered_cards = ["RFID001", "RFID002", "RFID003"]

    result = is_registered_card("RFID001", registered_cards)

    assert result is True
```
## References

1. pytest Documentation — [Get Started with pytest](https://docs.pytest.org/en/latest/getting-started.html)