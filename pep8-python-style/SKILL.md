---
name: pep8-python-style
description: Python code style guide based on PEP 8 (indentation, line length, imports, whitespace, naming, comments, docstrings, exceptions, type annotations). Use this skill whenever writing, editing, cleaning up, refactoring, or reviewing Python code (.py, .pyi, notebooks), in any language the user writes in and even if they never mention PEP 8, for example "clean up this script", "review my Python", "are these variable names OK", "fix the lint errors", "make it pythonic", or when flake8, pycodestyle, or ruff reports E, W, or N codes.
---

# Python Code Style (PEP 8)

Source: <https://peps.python.org/pep-0008/> (public domain).

Code is read far more often than it is written. Every rule below serves readability and consistency, so use judgment when a rule would make the code harder to read.

## Order of precedence

When these conflict, follow the higher one:

1. Backwards compatibility. Don't break a public API just to comply with PEP 8.
2. The project's own style guide and configuration (`pyproject.toml`, `setup.cfg`, `.flake8`, `ruff.toml`, `.editorconfig`).
3. Consistency within the same function or module, then within the project.
4. PEP 8.

A rule can also be ignored when the code must support older Python versions, or when old code has no other reason to be touched.

## Workflow

**Writing new code:** check the project configuration and the style of neighboring files first, then apply the rules below.

**Editing existing code:** follow the file's style. Limit changes to the part you were asked about, because mass reformatting buries the real change in the diff.

**Cleaning up code:** separate two kinds of change.
- Safe: whitespace, blank lines, line breaks, comments.
- May change behavior or the API: renaming public names, moving imports, changing `==` to `is`, changing `if x` to `if x is not None`, narrowing an `except`. Check usages first and tell the user about these.

**Reviewing code:** put likely bugs first (see "Programming recommendations"), then naming, then formatting. Give the line, the problem, and the fix. Don't report things PEP 8 leaves to the author (see "Not violations").

If the project already uses a formatter or linter, run it instead of checking formatting by hand.

## Layout

**Indentation**
- 4 spaces per level. Use tabs only in files already indented with tabs; never mix the two.
- Continuation lines: align with the opening delimiter, or use a hanging indent. With a hanging indent, put no arguments on the first line.
- In a multiline `def`, add an extra level so the arguments stand apart from the body.

```python
# Correct
total = compute_total(price, quantity,
                      discount)

total = compute_total(
    price, quantity,
    discount,
)

def compute_total(
        price, quantity,
        discount=0):
    return price * quantity - discount

# Wrong: arguments on the first line, but the next line is not aligned
total = compute_total(price, quantity,
    discount)
```

**Line length**
- Maximum 79 characters; 72 for docstrings and comments.
- A team may agree to raise the code limit to 99, with docstrings and comments still wrapped at 72.
- Break lines inside parentheses, brackets, or braces. Use a backslash only where those can't be used, such as multiple context managers in one `with` before Python 3.10.

**Binary operators:** in new code, break before the operator so it stays next to its operand.

```python
income = (gross_wages
          + interest
          - tax_withheld)
```

**Blank lines**
- Two around top-level functions and classes.
- One between methods in a class.
- Sparingly inside functions, to separate logical sections.

**Encoding:** UTF-8 with no encoding declaration. The standard library requires ASCII identifiers and recommends English words; open source projects with a global audience are encouraged to do the same.

## Module order and imports

1. Module comments and docstring
2. `from __future__ import ...`
3. Module dunders (`__all__`, `__version__`, `__author__`)
4. Imports, in three groups separated by a blank line: standard library, third party, local
5. Constants and globals

```python
"""Module summary."""

from __future__ import annotations

__all__ = ['load_data']

import os
from subprocess import PIPE, Popen

import requests

from mypkg import sibling

MAX_RETRIES = 3
```

- One module per line: `import os` and `import sys`, not `import os, sys`. `from x import a, b` is fine.
- Prefer absolute imports. Explicit relative imports (`from . import sibling`) are acceptable in packages with complex layouts.
- Avoid `from x import *`, except to republish an internal interface as part of a public API.
- If class names clash, import the module and use `module.ClassName`.

## Whitespace

| Situation | Correct | Wrong |
|---|---|---|
| Inside parentheses, brackets, braces | `f(a[1], {b: 2})` | `f( a[ 1 ], { b: 2 } )` |
| Trailing comma before a closing parenthesis | `(0,)` | `(0, )` |
| Before a comma, semicolon, or colon | `print(x, y)` | `print(x , y)` |
| Before call or index brackets | `f(1)`, `d['k']` | `f (1)`, `d ['k']` |
| Aligning `=` across lines | `x = 1` | `x     = 1` |
| Mixed operator priorities (suggestion) | `x*2 - 1`, `(a+b) * (a-b)` | `x * 2 - 1` |
| Keyword argument or unannotated default | `f(a=1)`, `def f(a=1)` | `f(a = 1)` |
| Annotated default | `def f(a: int = 1)` | `def f(a: int=1)` |
| Return arrow | `def f() -> int:` | `def f()->int:` |
| Variable annotation | `code: int = 0` | `code:int=0`, `code : int` |

- Put one space on each side of assignments (`=`, `+=`), comparisons (`==`, `<`, `in`, `is`), and Booleans (`and`, `or`, `not`).
- With mixed priorities, consider spaces only around the lowest-priority operators. Use the same amount on both sides, never more than one.
- In slices, treat the colon as the lowest-priority operator, with equal space on both sides. When a parameter is omitted, omit its space too: `a[1:9]`, `a[lo+n : hi+n]`, `a[: f(x)]`.
- No trailing whitespace.
- Avoid several statements on one line (`a(); b()`). Never write `if/else` or `try/finally` with each clause squeezed onto one line.

**Trailing commas**
- Required for one-element tuples; write them with parentheses: `('a',)`.
- Helpful when each item is on its own line and the closing bracket is on the next, because diffs stay small.
- Don't use one when the closing bracket is on the same line: `['a', 'b',]`.

## Strings

- Single and double quotes are equivalent. Pick one and be consistent.
- If the string contains a quote character, use the other kind to avoid backslashes.
- Triple-quoted strings always use `"""`.
- Don't write literals that depend on trailing whitespace.

## Comments and docstrings

- A comment that contradicts the code is worse than no comment. Update them together.
- Write complete sentences and capitalize the first word, unless it is an identifier that starts with a lowercase letter.
- PEP 8 asks for comments in English unless you are certain every reader will share your language. Follow the language the project already uses.
- Block comments: indent to the level of the code and start each line with `# `. Separate paragraphs with a line containing a single `#`.
- Inline comments: use sparingly, at least two spaces after the code. Explain why, not the obvious.
- Write docstrings for all public modules, functions, classes, and methods. Non-public methods only need a comment after the `def` line.

```python
"""Return the list of active users."""

"""Return the list of active users.

Suspended users are not included.
"""
```

## Naming

| Kind | Convention | Example |
|---|---|---|
| Package | short, lowercase, preferably no underscores | `mypkg` |
| Module | short, lowercase, underscores if they help | `data_loader` |
| Class | CapWords | `OrderItem` |
| Exception | CapWords, with an `Error` suffix if it is an error | `ValidationError` |
| Function, method, variable | lowercase with underscores | `compute_total` |
| Constant | uppercase with underscores | `MAX_OVERFLOW` |
| Type variable | short CapWords; `_co` or `_contra` for variance | `T`, `VT_co` |
| Non-public | one leading underscore | `_cache` |
| Clash with a keyword | one trailing underscore | `class_` |

- Capitalize every letter of an acronym in CapWords: `HTTPServerError`, not `HttpServerError`.
- Never use `l`, `O`, or `I` as single-character names; they look like 1 and 0.
- First argument: `self` for instance methods, `cls` for class methods.
- `__name` (two leading underscores) triggers name mangling. Use it only to avoid name clashes in classes designed to be subclassed.
- Never invent your own `__dunder__` names.
- Use `mixedCase` only where it is already the prevailing style.
- Public names should reflect usage, not implementation.

## Interface design

- Decide whether each attribute is public or non-public. If in doubt, choose non-public; opening it up later is easier than closing it.
- Expose simple data as a plain attribute, without getters or setters. If it later needs logic, use `@property`, but not for expensive operations.
- Declare a module's public API with `__all__`; an empty list means there is none. Internal names still get a leading `_`.
- Treat imported names as an implementation detail unless they are documented as part of the API.

## Programming recommendations

These are the rules most often tied to real bugs, so check them first in a review.

| Use | Avoid | Why |
|---|---|---|
| `x is None`, `x is not None` | `x == None`, `not x is None` | `None` is a singleton |
| `if x is not None:` for arguments that default to `None` | `if x:` | `[]`, `0`, and `''` are also false |
| `if active:` | `if active == True:`, `if active is True:` | The comparison is redundant |
| `if not items:` | `if len(items) == 0:` | Empty sequences are false |
| `isinstance(x, int)` | `type(x) is int` | Subclasses are recognized too |
| `s.startswith('ab')` | `s[:2] == 'ab'` | Cleaner, with no length to miscount |
| `def f(x): return 2*x` | `f = lambda x: 2*x` | The function name shows in tracebacks |
| `''.join(parts)` in performance-sensitive code | repeated `s += part` | Linear time on every Python implementation |

**Exceptions**
- Derive from `Exception`, not `BaseException`.
- Design hierarchies around what went wrong, not where it was raised.
- Catch specific exceptions. A bare `except:` also catches `SystemExit` and `KeyboardInterrupt`; to catch all program errors, use `except Exception:`.
- Keep the `try` body as small as possible and put the follow-up work in `else`.
- Use `raise X from Y` to keep the original traceback. With `from None`, carry the important details into the new message.
- For operating system errors, use classes such as `FileNotFoundError` instead of checking `errno`.
- Avoid `return`, `break`, or `continue` that jumps out of a `finally` block, because it cancels the active exception.

```python
# Correct
try:
    value = collection[key]
except KeyError:
    return key_not_found(key)
else:
    return handle_value(value)

# Wrong: also catches a KeyError raised inside handle_value()
try:
    return handle_value(collection[key])
except KeyError:
    return key_not_found(key)
```

**Return statements:** be consistent within a function. If any `return` returns a value, every path must be explicit, including a `return None` at the end.

```python
def safe_sqrt(x):
    if x >= 0:
        return math.sqrt(x)
    return None
```

**Resources:** use `with` for local resources. If a context manager does more than acquire and release a resource, invoke it through a clearly named method: `with conn.begin_transaction():`, not `with conn:`.

**Ordering comparisons:** implement all six operations (`__eq__`, `__ne__`, `__lt__`, `__le__`, `__gt__`, `__ge__`), or use `functools.total_ordering`.

**Type annotations:** use PEP 484 syntax for functions and PEP 526 for variables. Annotations are optional, so don't add them across a file unless asked.

## Not violations

PEP 8 allows the following, so don't report them as errors as long as they are consistent:

- Single quotes or double quotes.
- Breaking before or after a binary operator in existing code.
- A closing bracket lined up with the items or with the start of the opening line.
- Hanging indents other than 4 spaces on continuation lines.
- Extra indentation, or none, on multiline `if` conditions.
- Lines up to 99 characters where the team has agreed on it.
