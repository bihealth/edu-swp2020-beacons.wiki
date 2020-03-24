---
marp: true
---

# Python: beyond single files / notebooks

---

## The Python module system

- Modules are loaded from `sys.path()` (includes current working directory, `PYTHONPATH`)
- Modules can be files with a `.py` extension and directories containing a `__init__.py` file.

    ```python
    # one.py                      # client code
    X = "x"                       import one
                                  import two.sub
    # two/__init__.py (empty)
                                  print(one.X, two.sub.Y)
    # two/sub.py
    Y = "y"
    ```

- Modules allow to impose high-level structure on your code.


---

## `import`ing in Python

- Relative imports

    ```python
    # one.py                        # client.py
    X = "x"                         from . import one
                                    from .one import X
    # two/__init__.py (empty)
    from .sub import Y              from two import Y
                                    from two.sub import Y as Y2
    # two/sub.py
    Y = "y"                         # here: `Y is Y2` == True
    ```

- Importing and aliasing

    ```python
    from one import X
    from one import X as the_x
    import one as the_one
    ```

---

# Miscellaneous Python Things

---

## Mixins

- Python supports multi-class inheritance
- This is commonly used for providing so-called mixins for composing different aspects of a class (e.g., as used in Django)
    ```python
    class Greeter:
        def greet(self): print("Hello, %s" % self.get_user())

    class StaticGreeter:
        def get_user(self): return "User"

    class InputGreeter:
        def get_user(self): return input("Please enter your name: ")

    class MyGreeter2(Greeter, StaticGreeter):
        pass

    class MyGreeter2(Greeter, InputGreeter):
        pass
    ```

---

## Python Generators

```python
Type "help", "copyright", "credits" or "license" for more information.
>>> def f():
...     i = 0
...     while True:
...         yield i
...         i = i + 1
...
>>> x = f()
>>> x
<generator object f at 0x7ff08ccbd5f0>
>>> [x.next() for i in range(10)]
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> [x.next() for i in range(10)]
[10, 11, 12, 13, 14, 15, 16, 17, 18, 19]
>>> list(x)  # will not terminate
```

---

## Duck Typing

- Python is not **statically** typed (you don't have to specify types of your variables)
- But it is **strictly** typed (e.g., cannot do `"x" + 1`)
- Classicallly, this is called *duck typing*
    > If it walks like a duck and it quacks like a duck, then it must be a duck!
- NB: this can be seen to informal interfaces
- NB: `if` works on any "truthable" type (`0`, `None`, `False`, `""` evalute to `False`, everything else evalutes to `True`, see `__bool__()` and `__len__()` for exeptions)
- NB: Python 3.5+ has *type annotations* (module `typing`, `mypy` for static type checking)

---

## Semantic Versioning

- Not limited to Python!
- What does a version number tell you?
    ```
    v<MAJOR>.<MINOR>.<PATCH>
    ```
- An increase in ...
    - `MAJOR` means that backward compatibility can be broken
    - `MINOR` means that functionality may be added but, interface is backwards compatible
    - `PATCH` means that specified behaviour did not change (bugfix, documentation, ...)

---

## Context Managers

---

### Introducing Context Managers

- Problem: **Releasing resources reliably** (files etc.)

    ```python
    def maybe_raise(f):
        if condition:
            raise IOError("Something went wrong")
        return f.read()

    f = open("file.txt", "rt")
    maybe_raise(f)
    f.close()  # <-- never closed
    ```

- Solution: Python offers `with` keyword and context manager interface

    ```python
    with open("file.txt", "rt") as f:  # <-- close f when left
        maybe_raise(f)
    ```

- Means: implement `__enter__` & `__exit__` member methods.

---

### Context Managers: implementing with `yield`

- **"Batteries included"**: `import contextlib`, e.g., `from contextlib import contextmanager, closing`

- Using `@contextmanager`

    ```python
    @contextmanager
    def func(*args):
        resource = allocate_resource(...)
        try:
            yield resource
        finally:
            release_resource(resource)
    ```

- Using `closing`

    ```python
    with closing(open("file.txt", "rt")) as f:  # f.close() when left
        print(f.read())
    ```

---

## Exceptions in Python

- Custom exceptions inherit from `Exception`
- Best practice:
    - Create a `YourAppException` base class
    - Put subclasses this in a `yourapp.exception` module
    - Number/granularity of exceptions is an engineering tradeoff
    - Optimal granularity most probably not obvious at first

---

# Classic object oriented programming and patterns

*Some reminder about OOP and successful approaches within and beyond OOP*

---

## Object Oriented Programming (OOP)

- The precise definitions of OOP differ (in particular expectations)
- As the least common denominator, it refers to bundling data structures (objects) with their behaviour (methods)
- The following features are commonly expected today
    - subclassing/-type inheritance and allowing method overloading/polymorphism
    - object identity (`is` in Python)
    - information hiding (Python convention: prefix "hidden" attributes/methods with an underscore `_`)

---

## SOLID

- Single Responsibility Principle
- Open-Close Principle
- Liskov Substitution Principle
- Interface Segregation Principle
- Dependency Inversion Principle

([Wikipedia](https://en.wikipedia.org/wiki/SOLID) if your friend, as with so many things...)

---

### Single Responsibility Principle

> A class should only have a single responsibility, that is, only changes to one part of the software's specification should be able to affect the specification of the class.

- As with most things here, we're dealing with engineering trade-offs
    - Decompose your code into sensible units
    - Don't create "god classes"
    - Don't overdo it

---

### The Open-Close Principle

> Software entities (classes, modules, ...) should be open for extension but closed for modification.

- The presenter reads this as advocating to balance extendability and information hiding
    - Allow extension via subclassing
    - Do not allow unwanted modification
- The presenter also does not see this as universal truth

---

### The Liskov Substitution Principle (LSP)

> Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program.

OR

> If `S` is a subtype of `T`, then objects of type `T` may be replaced with objects of type `S` without altering the output of the program.

- Q: What does this mean?
    - A: `S` has to be "compatible" to `T` and e.g., may add methods, add optional parameters, or allow accept more argument types.
- Q: What about interfaces?
    - A: any class `C` implementing an interface `I` can be seen as a sub type of `T`
- Q: How/when is this useful?
    - A: innumerable places, e.g., abstract away whether a value comes from a file, database, over the networks, ...

---

### Interface Segregation Principle

> Many client-specific interfaces are better than one general-purpose interface

- Similar to Single Responsibility Principle
- Not so important in Python (interfaces only with type hints...)

---

### Dependency Inversion Principle

> One should "depend upon abstractions, [not] concretions."

- Not so important in Python
- In Python, mostly in connection with **dependency injection** and **inversion of control**
    In **dependency injection**, client code is handed instances and not creating them.
    ```python
    def work1(cfg, net_api, arg):         def work2(arg):
                                            cfg = Config.load("cfg.ini")
                                            api = Client.create(cfg)
      return net_api.work(cfg.key, arg)     return api.work(cfg.key, arg)
    ```
    In the example above, `work1` can be used in more places and is more flexible. This comes at the cost of a higher number of arguments.
- Again, an **engineering trade-off**

---

## Design Patterns

- Several *patterns* have been identified as being useful and reuseable approaches to common problems
- The "gang of four" introduced them in their seminal book ["Design Patterns"](https://en.wikipedia.org/wiki/Design_Patterns)
- Design (or programming) patterns can be language specific or agnostic
- The following list is by far not exhaustive
- You will find many more examples online
- Some remarks
    - Don't fall in love with certain patterns
    - Suffixes: `Builder` and `Factory` might be useful, don't overdo it
    - Singletons are mostly evil
- Python is so much more than OOP (*multi-paradigm*)

---

## The Builder Pattern

```python
class Data:
    def __init__(self, x1, x2, x3, ...):
        self.x1 = x1
        # ...

class DataBuilder:
    def __init__(self):
        self.x1 = None
        # ...

    def build(self)
        return Data(self.x1, ...)


if __name__ == "__main__":
    builder = DataBuilder()
    builder.x1 = 1
    # ...
    builder.build()
```

---

## The Decorator Pattern

- No connection to *Python decorators*
- **Problem:** too complex classes with too many methods
- **Solution:** create wrappers ("decorators") that extend the behaviour of other classes

    ```python
    class Compute:
        def run(self, x): return x * x

    class LoggingCompute:
        def __init__(self, inner): self.inner = inner
        def run(self, x):
            print("computing with %s" % x)
            return self.inner.run(x)

    class ComputeTwice:
        def __init__(self, inner): self.inner = inner
        def run_twice(self, x):
            return self.inner.run(self.inner.run(x))

    ```

---

# The Python Ecosystem

*Beyond the language.*

---

## Virtualenv

- The `virtualenv` package allows to create isolated environments
- You install `virtualenv` globally with `pip`, e.g., `sudo pip install virtualenv`, everything else goes into your virtualenv
- This is useful if you want/need to install multiple versions of the same package (e.g. in separate projects)
    ```shell
    host:~$ virtualenv my-venv
    host:~$ source my-venv/bin/activate
    (my-venv) host:~$ pip install package-name
    (my-venv) host:~$ cat >requirements.txt <<"EOF"
    attrs ==19.3.0
    django >=1.11,<2.0
    EOF
    (my-venv) host:~$ pip install -r requirements.txt
    ```

---

## Pipenv

- virtualenv `requirements.txt` files are nice
- but they do not fix your requirements 100%
- pipenv to the rescue
    ```shell
    host:~$ sudo pip install pipenv  # the only sudo
    host:~$ pipenv --python $(which python)  # create new Pipfile
    host:~$ pipenv shell
    (pipenv) host:~$ pipenv install "attrs ==19.3.0" "django >=1.11,<2.0"
    # will create Pipfile.lock
    ```
- The `Pipfile` defines requirements while `Pipfile.lock` fixes the versions.
- This makes the installation **reproducible**

---

## Testing with `pytest`

```python
import pytest

def f(x):
    return x * x

def test_foo():
    assert f(2) == 4
    assert f(1.5) == pytest.approx(1.0, 4.0)
    assert f(2) == 3
```

```bash
host:~$ pytest .
TODO: bang
```

---

## Package `attrs`

- The `attrs` package makes it easy to write data classes without boilerplate (`pip install attrs`) [attrs.org](https://www.attrs.org/en/stable/)
    ```python
    >>> import attr
    >>> @attr.s
    ... class Coordinates(object):
    ...     x = attr.ib()
    ...     y = attr.ib()
    >>> c1 = Coordinates(1, 2)
    >>> c1
    Coordinates(x=1, y=2)
    >>> c2 = Coordinates(x=2, y=1)
    >>> c2
    Coordinates(x=2, y=1)
    >>> c1 == c2
    False
    ```

---

