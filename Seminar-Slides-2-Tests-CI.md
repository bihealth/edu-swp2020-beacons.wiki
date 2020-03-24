---
marp: true
---

# Tests and Continuous Integration

---

## Overview

- We have already seen how testing works with `pytest`.
- Two concepts related to tests are **static code analysis** and **continuous integration**

---

## Static Code Analysis

---

### PEP8

- Background: Changes to the Python language, standard library, and similar important things are goverened by PEPs (Python Extension Proposals).
- A notable PEP is PEP-8 which defines the official Python style:
    - https://www.python.org/dev/peps/pep-0008/

---

### Black Code Formatter (1)

- PEP-8 leaves many things open.
- [Black](https://github.com/psf/black) is a code formatter that is more strict and can
    1. adjust your code to its style, and
    2. check your code whether its conforming.
- This settles the "tabs vs. spaces" discussion once and for all.
- Many adjustments point possible errors (e.g., remove superflous parantheses, e.g., `(1)` becomes `1` while `(1,)` is untouched).

---

### Black Code Formatter (2)

```bash
host:~$ black -l 100 --check .
All done! ✨ 🍰 ✨
4 files would be left unchanged.
black -l 100 --diff .
--- the_module/sub.py	2020-03-24 08:40:53.877104 +0000
+++ the_module/sub.py	2020-03-24 08:41:00.688280 +0000
@@ -1,5 +1,6 @@
 """Just an example test module."""
 
+
 def f(x):
-    return x*x+0.5
+    return x * x + 0.5
 
reformatted the_module/sub.py
All done! ✨ 🍰 ✨
1 file reformatted, 3 files left unchanged.

host:~$ black -l 100 .
reformatted /home/mholtgre/Documents/github.com/edu-swp2020-beacons/the_module/sub.py
All done! ✨ 🍰 ✨
1 file reformatted, 3 files left unchanged.
```

---

### Flake8 (1)

- There are other kinds of analyses beyond code style that can find issues.
- This is commonly referred to as **static code analysis**.
- This is most powerful in statically typed languages (some languages are designed to allow good static analyses, e.g., Rust).
- For Python, there is a number of choices, a popular one is
    - [flake8](https://flake8.pycqa.org/en/latest/)


---

### Flake8 (2)

Example:

```bash
host:~$ flake8
./tests/test_sub.py:1:1: F401 'pytest' imported but unused
```

- In case you want to ignore a line:
    ```python
    import pytest *  # noqa
    ```
- You can also ignore whole files or error types (see Flake 8 documentation).
- I'd recommend to start out with the following `setup.cfg` setting:
    ```ini
    [flake8]
    exclude =
        MODULE/__init__.py
    ignore = E203, E266, E501, W503
    max-line-length = 100
    ```
