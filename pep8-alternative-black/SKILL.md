---
name: pep8-alternative-black
description: Deterministic Python formatting with the Black program (pinned to version 26.12.0) as the alternative to applying PEP 8 layout rules by hand. Use this skill whenever Python code (.py, .pyi, notebooks) should be formatted by a tool, in any language the user writes in, for example "format this file", "run black", "rapikan format kode ini", "make the formatting consistent", "set up a formatter", "why did black change this", or "black --check fails in CI". Also use it before editing Python in any project that already uses Black ([tool.black] in pyproject.toml, a black hook in .pre-commit-config.yaml, or black in the dependencies or CI), even if the user never mentions Black. It covers layout only; naming, import order, and programming practices stay with PEP 8.
metadata:
  black-version: "26.12.0"
  docs-checked: "2026-12-22"
---

# Deterministic Python Formatting (Black 26.12.0)

**Written for Black 26.12.0**, checked against the documentation on 2026-12-22.

Sources: [getting started](https://black.readthedocs.io/en/stable/getting_started.html), [current style](https://black.readthedocs.io/en/stable/the_black_code_style/current_style.html), [usage](https://black.readthedocs.io/en/stable/usage_and_configuration/the_basics.html), [stability policy](https://black.readthedocs.io/en/stable/the_black_code_style/index.html). The `stable` links always show the newest release, so they may describe a later version than this skill.

PEP 8 leaves many layout choices open, so two agents can format the same code differently and both be right. Black makes those choices itself: the same input, version, and options always give the same output. **Run the program and accept its result. Don't imitate Black by hand**, because a hand-made imitation loses that guarantee.

## When to use Black

| Situation | Action |
|---|---|
| The project uses Black | Use the project's version and options, not this skill's defaults. |
| The project uses another formatter (`ruff format`, YAPF, autopep8) | Use that one. Two formatters undo each other's changes. |
| No formatter, and the user asks for formatting or for Black | Use Black 26.12.0 with default options. |
| No formatter, and the user asks for something else | Follow the file's existing style. Suggest Black if useful, but don't run it on their files. |

Where Black applies, its output replaces the layout rules of PEP 8 and of any PEP 8 skill, such as the 79-character limit. The other PEP 8 rules still apply (see "What Black does not do").

## Workflow

**1. Find the version and options.** Look in `pyproject.toml` (`[tool.black]`, dependencies), `.pre-commit-config.yaml` (`rev`), lock files, and CI. If nothing pins a version, use `26.12.0`.

**2. Choose one command** and use it for every step. In the examples below, `black` stands for this command.

| Available | Command |
|---|---|
| Black in the project's environment | `python -m black` or `uv run black` |
| uv | `uvx black@26.12.0` |
| pipx | `pipx run black==26.12.0` |
| pip only | `python -m pip install black==26.12.0` in a virtual environment |

Black 26.12.0 needs Python 3.11 or later to run, but it can format code written for older versions. Ask before you add Black to the project's dependencies.

**3. Preview** with `black --check --diff <paths>`. Skip this for a file you have just created.

**4. Format** with `black <paths>`. Pass only the files you were asked about. `black .` rewrites the whole project.

**5. Verify** with `black --check <paths>`. Finish only when the exit code is 0 **and** the summary counts the files you expected. Then report the Black version, the options, and the files changed.

Don't edit the layout after step 4. If you change the code again, run Black again.

### Exit codes

| Code | Meaning | What to do |
|---|---|---|
| 0 | Success, or no files were found | Read the summary (see below). |
| 1 | With `--check`: files would change. Otherwise, or if the message says so: the running version does not match `required-version` | Format the files, or run the required version. |
| 2 | Wrong command, such as a path that doesn't exist | Fix the command. |
| 123 | Black could not format a file, usually because of a syntax error | Fix the syntax. The file was left untouched. |

**Exit code 0 does not prove that a file was checked.** Black also returns 0 with "No Python files are present to be formatted" in these cases:

- The path is excluded, or listed in `.gitignore`. Name the file explicitly to include it.
- The file is a notebook and the Jupyter extra is missing. Use `uvx --from "black[jupyter]==26.12.0" black <notebook>`.

`--diff` without `--check` returns 0 even when files would change.

## Keep the result deterministic

- **Pin the version.** Black keeps its style stable within a calendar year, but the first release of a new year may change it. Never run an unpinned `uvx black` or `pip install black`.
- **Keep options in `pyproject.toml`**, not on the command line, so that people, agents, and CI get the same result.
- **Avoid `--preview` and `--unstable`.** The stability policy does not cover them.
- **Keep the default safety check.** Don't use `--fast`, which skips the check that the code still means the same.
- **Watch for personal settings.** If the project root has no `pyproject.toml`, Black reads a user-level file: `~\.black` on Windows, `~/.config/black` elsewhere. Run with `-v` to see which configuration is used.

When the user asks to set up Black, start with this. Add other options only if they ask for them:

```toml
[tool.black]
required-version = "26.12.0"
```

Black takes its target Python versions from `requires-python` in `[project]`. Set `target-version` only if that field is missing and the output must support specific versions.

### What still depends on the input

Black ignores most existing layout, but not all of it. Two versions of the same code can therefore give different output:

- **Magic trailing comma.** A comma after the last element keeps one element per line, even when everything fits on one line. Remove the comma to let Black join the lines.
- **Blank lines.** Black limits them, but keeps single blank lines that the author placed inside functions.
- **Comments and long strings.** Black does not rewrap them, so they can pass the line limit.

```python
# Trailing comma: stays split
COLORS = [
    "red",
    "green",
]

# No trailing comma: joined, because it fits
SIZES = ["small", "large"]
```

## Style to expect

Use this list to write code that Black will barely change, and to explain its diffs. Don't use it to format by hand.

| Topic | Black's rule |
|---|---|
| Line length | 88 characters |
| Long lines | Split at the outer brackets. If the content still doesn't fit, one element per line with a trailing comma |
| Closing bracket | On its own line, level with the start of the statement |
| Strings | Double quotes, unless that adds backslash escapes. Prefixes in lowercase, except `R` |
| Backslash line breaks | Replaced with parentheses where possible |
| Binary operators | Line breaks go before the operator |
| Powers | `x**2` for simple operands, `x ** f(y)` otherwise |
| Slices | `items[a:b]`, but `items[a + 1 : b]` for complex expressions |
| Numbers | `0xAB`, `1e10` |
| Blank lines | Two around top-level functions and classes, one around methods |
| Docstrings | Indentation and outer whitespace are fixed; the text is not rewrapped |
| Stub files (`.pyi`) | More compact, with `...` on the signature line |

## What Black does not do

Black does not change what the code does, so a file can pass `--check` and still break PEP 8. Handle these separately, with a linter or the PEP 8 rules:

- Names, such as a function called `HitungTotal`
- Import order, and `import os, sys` on one line
- `x == None`, bare `except:`, unused imports, and missing docstrings

If a tool sorts imports, run it **before** Black. For isort, set `profile = "black"`.

Linters need settings that agree with Black. For Flake8:

```ini
[flake8]
max-line-length = 88
extend-ignore = E203,E701
```

E203 rejects Black's slice spacing, and E701 rejects one-line `...` bodies.

## Existing projects

**Small change in a file that Black has never formatted:** don't reformat the whole file, because the real change gets lost in the diff. Follow the existing style. If the user wants the new lines formatted, use `black --line-ranges=10-25 <file>`. This works on one file at a time, may touch nearby lines, and skips Black's own stability check, so read the diff.

**Adopting Black for the whole project:** do it only when the user asks.
1. Add the configuration above.
2. Run the tests, run Black, then run the tests again.
3. Keep the formatting in its own commit, with no other changes.
4. Put the full commit hash in `.git-blame-ignore-revs`, so `git blame` can skip it.
5. Add `black --check .` to CI, with the version pinned.

**Layout that carries meaning**, such as an aligned matrix: protect it with `# fmt: skip` on the statement, or with `# fmt: off` and `# fmt: on` around the block. Use these rarely, and never just because you dislike the result. Keep the ones already in the code.

```python
IDENTITY = [
    1, 0,
    0, 1,
]  # fmt: skip
```

## Updating this skill to a newer Black

1. Read the [change log](https://black.readthedocs.io/en/stable/change_log.html), especially "Stable style" in the first release of a new year.
2. Replace every `26.12.0` in this file, and update `docs-checked`.
3. Run the new version on the examples above, and correct any rule that changed.

A project that pins an older version keeps it until the user decides to upgrade.
