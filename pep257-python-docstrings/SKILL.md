---
name: pep257-python-docstrings
description: Python docstring conventions based on PEP 257 (one-line and multi-line docstrings, summary lines, and what to document for modules, scripts, functions, classes, and subclasses). Use this skill whenever writing, adding, fixing, or reviewing docstrings in Python code (.py, .pyi, notebooks), in any language the user writes in and even if they never mention PEP 257, for example "document this function", "add docstrings", "is this docstring OK", "explain this module at the top of the file", or when pydocstyle, flake8-docstrings, or ruff reports D codes. Also use it when writing new public Python modules, classes, or functions, since those need docstrings.
---

# Python Docstrings (PEP 257)

Source: <https://peps.python.org/pep-0257/> (public domain).

A docstring is a string literal that is the first statement in a module, class, function, or method. Python stores it as `__doc__`, and `help()`, editors, and documentation tools display it. Write it for someone who will use the object without reading its code.

PEP 257 covers what a docstring says and how it is laid out, not its markup. Its rules are conventions, so use judgment when one would make the docstring less clear.

## Order of precedence

When these conflict, follow the higher one:

1. The project's configuration and documented style (`pyproject.toml`, `ruff.toml`, `setup.cfg`, `.pydocstyle`), including a named convention such as Google or NumPy.
2. The docstring format already used in the file, then in the project.
3. PEP 257.

PEP 257 does not define a section syntax. Google, NumPy, and Sphinx (`:param x:`) layouts are all compatible with it. Never mix two layouts in one project.

## Workflow

**Writing docstrings:** read the body first, and the callers if the intent is unclear. Document only what the code does. If you can't tell why something behaves as it does, ask or say so; a confident wrong docstring is worse than none.

**Editing code that has a docstring:** update the docstring in the same change if the arguments, return value, exceptions, or side effects changed.

**Adding docstrings to existing code:** start with the public API. Don't change the code itself while documenting it. If you find a bug, report it instead of documenting it as intended behavior.

**Reviewing docstrings:** report in this order: statements that contradict the code, missing information a caller needs, missing docstrings, then formatting. Give the line, the problem, and the fix.

**Check whether the docstring is used at runtime before you reword it.** These edits can change program behavior:
- Text passed on as `__doc__`, for example `argparse.ArgumentParser(description=__doc__)`.
- Frameworks that turn docstrings into command help or API descriptions, such as Click, Typer, and FastAPI.
- Doctest examples (`>>>`), which run as tests.
- Adding an `r` prefix, which turns escapes such as `\n` into literal text.

## What needs a docstring

- Every module.
- Every function and class the module exports.
- Every public method, including `__init__`.
- Packages: use the module docstring of `__init__.py`.

Non-public functions and methods don't need one. PEP 8 asks for a comment after the `def` line that says what a non-public method does.

A string literal directly after a simple assignment in a module, class, or `__init__` is an "attribute docstring". Some documentation tools extract it, but Python does not store it in `__doc__`.

## Format

- Always use `"""triple double quotes"""`, even on one line.
- Use `r"""..."""` if the docstring contains backslashes.
- Indent the whole docstring to the level of its opening quotes.
- PEP 8 limits docstring lines to 72 characters.

### One-line docstrings

Use them for really obvious cases.

```python
# Correct
def count_active(users):
    """Return the number of active users."""
    return sum(user.active for user in users)
```

- Put the opening and closing quotes on the same line.
- Leave no blank line before or after the docstring.
- Write a phrase that ends in a period.
- Phrase it as a command, not a description: "Return the...", not "Returns the...".
- Don't repeat the signature. Introspection already shows the parameters, but not the meaning of the return value, so describe that in words.

```python
# Wrong: repeats the signature and says nothing about the result
def count_active(users):
    """count_active(users) -> int"""
```

### Multi-line docstrings

1. A summary line that follows the one-line rules. It must fit on one line, because indexing tools extract it.
2. A blank line.
3. The details.
4. The closing quotes on a line of their own.

```python
def fetch_orders(customer_id, limit=50, *, include_cancelled=False):
    """Return a customer's most recent orders, newest first.

    The result is a list of Order objects, empty if the customer has
    never ordered. Each call queries the database.

    Arguments:
    customer_id -- ID of the customer to look up
    limit -- maximum number of orders to return (default 50)

    Keyword arguments:
    include_cancelled -- also return cancelled orders (default False)

    Raise LookupError if the customer does not exist.
    """
```

The summary may start on the same line as the opening quotes or on the next line. Follow the file.

## What to document

| Object | Include |
|---|---|
| Function or method | Behavior, arguments, return value, side effects, exceptions raised, restrictions on when it can be called. Include only what applies. |
| Class | Behavior, public methods, and instance variables |
| `__init__` | The constructor and its arguments |
| Module | The classes, exceptions, functions, and other objects it exports, with one line for each |
| Package (`__init__.py`) | The same as a module, plus the modules and subpackages it exports |
| Script | Its function, command-line syntax, environment variables, and files |

### Functions and methods

- Say which arguments are optional.
- Say whether keyword arguments are part of the interface. If they are, renaming one breaks callers.
- Describe one argument per line.
- Write argument names exactly as they appear in the code. Don't put them in capitals, because Python names are case-sensitive.

### Classes

- Leave one blank line after the class docstring, even a one-line docstring.
- Document each method in its own docstring. In the class docstring, only list them.
- If the class is meant to be subclassed and has an extra interface for subclasses, list that interface separately.

```python
class RateLimiter:
    """Limit how often an action can run.

    Public methods:
    acquire -- wait until the action may run
    reset -- forget all previous runs

    Instance variables:
    max_calls -- number of runs allowed per period
    period -- length of the period in seconds
    """

    def __init__(self, max_calls, period=60):
        """Create a limiter that allows max_calls runs per period."""
        self.max_calls = max_calls
        self.period = period
```

### Subclasses

If most behavior is inherited, say so and summarize the differences. Use these verbs precisely:

- **Override:** the method replaces the superclass method and does not call it.
- **Extend:** the method calls the superclass method and adds its own behavior.

```python
class LoggingRateLimiter(RateLimiter):
    """Limit how often an action can run, and log each reset.

    Behaves like RateLimiter, except that reset() is extended to write
    a log entry.
    """
```

### Modules

Keep each entry shorter than the summary line of the object itself.

```python
"""Read and validate customer orders.

Classes:
Order -- a single validated order

Exceptions:
OrderError -- raised when an order fails validation

Functions:
load_orders -- read orders from a CSV file
"""
```

### Scripts

Write the docstring so the script can print it as its usage message, for example for `-h` or when arguments are missing. It should be enough for a new user to run the script, and a complete quick reference for an experienced one.

```python
"""Export customer orders to CSV.

Usage: export_orders.py [-h] [--since DATE] OUTPUT

Arguments:
OUTPUT -- path of the CSV file to write; overwritten if it exists
--since DATE -- only export orders from DATE on (YYYY-MM-DD)

Environment variables:
ORDERS_DB_URL -- database to read from (required)
"""
```

If `argparse` already generates the usage text, don't keep a second copy by hand.

## Indentation when displayed

Documentation tools remove the indentation that all lines after the first have in common, and drop blank lines at the start and end. Relative indentation inside the docstring survives, so indented lists and examples are safe. In code, use `inspect.getdoc(obj)` or `inspect.cleandoc(text)` to get the cleaned text instead of processing `__doc__` by hand.

## Checking with a linter

If the project already runs a docstring linter, use its configuration. Otherwise, if Ruff is available, this checks the PEP 257 rules:

```shell
ruff check --select D --config "lint.pydocstyle.convention = 'pep257'" path/
```

| Codes | Meaning |
|---|---|
| D100–D107 | Missing docstring |
| D200 | A one-line docstring is spread over several lines |
| D201, D202 | Blank line before or after a function docstring |
| D204 | No blank line after a class docstring |
| D205 | No blank line between summary and details |
| D207, D208 | Docstring indented too little or too much |
| D209 | Closing quotes of a multi-line docstring are not on their own line |
| D300, D301 | Not `"""`, or backslashes without `r"""` |
| D400 | Summary does not end in a period |
| D401 | Summary is not phrased as a command |
| D402 | Summary repeats the signature |

A linter can't tell whether a docstring is true. Don't silence D100–D107 with filler such as `"""Init."""` or `"""Process data."""`; write something a caller can use.

## Not violations

Don't report these as PEP 257 errors as long as the project is consistent:

- Google, NumPy, or Sphinx sections instead of `name -- description`.
- A summary that starts on the line after the opening quotes.
- No docstring on a non-public function, method, or class.
- A one-line docstring on a public function whose behavior really is obvious.
- Types left out of the docstring when the signature has annotations.
