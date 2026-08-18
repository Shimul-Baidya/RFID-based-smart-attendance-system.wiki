# Continuous Integration using GitHub Actions

Continuous Integration (CI) is a software practice where developers frequently push code to a shared repository. It helps detect errors early and makes it easier to combine changes from different team members.

For our **RFID-based Smart Attendance System**, we selected **GitHub Actions** as the Continuous Integration tool. It can automatically run our tests whenever code is pushed to the repository or a pull request is created.

## Benefits

- Detects errors early
- Automatically runs tests
- Helps prevent broken code from being merged
- Makes team collaboration easier
- Easy integration with GitHub
- Easy integration with Python and `pytest`

## Why GitHub Actions?

We selected **GitHub Actions** because our project is managed using GitHub. It is directly integrated with GitHub and does not require a separate CI server.

We only need to create a workflow file inside our repository. GitHub Actions can then automatically run our `pytest` unit tests whenever a developer pushes code or creates a pull request.

This is useful for our Smart Attendance System because changes in RFID reading, student information, attendance calculation, or other project features can be tested automatically.

## Steps

### Step 1: Create GitHub Actions Workflow

Create a `.github/workflows` directory in the root of the project.

```text
.github/
└── workflows/
    └── ci.yml
```

Inside the `workflows` directory, create a file named `ci.yml`.

```yaml
name: Smart Attendance CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Set Up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Unit Tests
        run: pytest
```

### Step 2: Create requirements.txt

If `requirements.txt` is not already present, it can be created using:

```bash
pip freeze > requirements.txt
```

The file should contain the libraries required for the project, including `pytest`.

Example:

```text
fastapi
pytest
uvicorn
```

### Step 3: Commit and Push Changes

After adding the workflow file, commit and push the changes to GitHub.

```bash
git add .
git commit -m "Add GitHub Actions CI"
git push origin <branch-name>
```

### Step 4: Monitor GitHub Actions

Go to the **Actions** tab of the GitHub repository.

GitHub Actions will automatically run the workflow whenever new code is pushed or a pull request is created.

If all unit tests pass, the workflow will show success. If any test fails, GitHub Actions will show the failed step and error details.

## Folder Structure

```text
smart-attendance-system/
├── app/
│   ├── main.py
│   ├── rfid_reader.py
│   ├── attendance.py
│   └── student.py
│
├── tests/
│   ├── test_rfid_reader.py
│   ├── test_attendance.py
│   └── test_student.py
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── requirements.txt
└── README.md
```

## References

1. GitHub Docs — [Continuous Integration with GitHub Actions](https://docs.github.com/en/actions/get-started/continuous-integration)
2. GitHub Docs — [Building and Testing Python](https://docs.github.com/en/actions/tutorials/build-and-test-code/python)