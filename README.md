# Python PEP-8 and PEP-257 style guide skills for AI coding agents

Use these three skills to make your AI coding agent write, format, and review Python code by published style guides.

- **For:** Python developers who use an agent that supports [Agent Skills](https://agentskills.io/), such as Claude Code, Codex, Gemini CLI, or GitHub Copilot
- **Last updated:** 22 December 2026

Agent Skills is an open format. Each skill is a folder with a `SKILL.md` file of instructions. The agent reads the file when your request matches its description, so you don't have to repeat your style rules in every conversation.

## Choose the skills you need

You can install one skill or all three.

### `pep8-python-style`

- **What it covers:** layout, imports, naming, comments, and common programming mistakes
- **Based on:** [PEP 8, the Python style guide](https://peps.python.org/pep-0008/)
- **Use it to:** write, clean up, or review Python code
- **Read the rules:** [PEP 8 skill file](pep8-python-style/SKILL.md)

### `pep257-python-docstrings`

- **What it covers:** what a docstring (the description inside a module, class, or function) should say, and how to lay it out
- **Based on:** [PEP 257, the Python docstring conventions](https://peps.python.org/pep-0257/)
- **Use it to:** write, correct, or review docstrings
- **Read the rules:** [PEP 257 skill file](pep257-python-docstrings/SKILL.md)

### `pep8-alternative-black`

- **What it covers:** automatic formatting with the Black program, so the same input always gives the same layout
- **Based on:** [Black's documentation](https://black.readthedocs.io/en/stable/), for version 26.12.0
- **Use it to:** format files, set up Black, or find out why a Black check fails
- **Read the rules:** [Black skill file](pep8-alternative-black/SKILL.md)

## Install the skills

You need Git and an agent that supports Agent Skills. The Black skill also needs an agent that can run commands, and a way to run Black, such as [uv](https://docs.astral.sh/uv/), pipx, or pip. Black 26.12.0 runs on Python 3.11 or later.

1. Download this repository and open its folder:

   ```shell
   git clone https://github.com/wega-syf/style-guide-skills.git
   cd style-guide-skills
   ```

2. Find the personal skills folder of your agent:

   - **Claude Code:** `~/.claude/skills`
   - **Codex, Gemini CLI, and GitHub Copilot:** `~/.agents/skills`
   - **Other agents:** look up the skills folder in the agent's documentation

   The `~` sign stands for your home folder.

3. Copy the skills to that folder. The commands below use `.agents/skills`, so change the first line if your agent uses another folder. Leave out the name of any skill you don't want.

   On Windows, in PowerShell:

   ```powershell
   $skills = "$HOME\.agents\skills"
   New-Item -ItemType Directory -Force $skills
   Copy-Item -Recurse -Force pep8-python-style, pep257-python-docstrings, pep8-alternative-black $skills
   ```

   On macOS or Linux:

   ```bash
   skills="$HOME/.agents/skills"
   mkdir -p "$skills"
   cp -R pep8-python-style pep257-python-docstrings pep8-alternative-black "$skills"
   ```

4. Ask your agent "What skills are available?" and check that the skills you copied are listed. If one is missing, restart the agent.

The skills now work in all your projects. To share them with your team instead, copy them to the same folder inside your project, such as `.agents/skills`, and commit them.

To update the skills later, run `git pull` in this repository and repeat step 3. This replaces any changes you made to the installed `SKILL.md` files.

## Use the skills

Describe the task in your own words, in any language. The agent chooses the skill. For example:

- "Review the names in `orders.py`."
- "Add docstrings to this module."
- "Format this file with Black."

To choose a skill yourself, name it in your request:

```text
Use the pep8-python-style skill to review orders.py.
```

Some agents also have a shortcut. For example, type `/pep8-python-style` in Claude Code or `$pep8-python-style` in Codex.

## Know which rules apply

Your project's own configuration and style come before the defaults in these skills. The skills divide the work like this:

- **Layout, if your project uses Black:** Black decides. Its result replaces the PEP 8 layout rules, such as the 79-character line limit.
- **Layout, if your project uses another formatter:** the agent uses that formatter.
- **Layout, if your project has no formatter:** the agent follows PEP 8 and the style already in the file. It uses Black only if you ask for formatting or for Black.
- **Names, imports, and programming practices:** PEP 8 covers these even if you use Black, because Black does not correct them.
- **Docstrings:** PEP 257 covers what they say and how they are laid out. If your project uses the Google, NumPy, or Sphinx format, the agent keeps it.

Check the agent's changes before you commit them. Skills guide the agent, but they do not guarantee that every rule is followed.
