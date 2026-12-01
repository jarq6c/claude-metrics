# claude-python-template

[![CI](https://github.com/jarq6c/claude-python-template/actions/workflows/ci.yml/badge.svg)](https://github.com/jarq6c/claude-python-template/actions/workflows/ci.yml)
[![Docs](https://github.com/jarq6c/claude-python-template/actions/workflows/docs.yml/badge.svg)](https://jarq6c.github.io/claude-python-template/)

A template for Python projects developed with [Claude Code](https://code.claude.com/docs).
It sets up a review-gated workflow: Claude proposes each change, the developer
reviews it on GitHub, and nothing moves forward without approval.

The template ships with a small working example, `example_package`, which
computes the Nash-Sutcliffe efficiency of simulated streamflow. It shows one
requirement carried from `SPEC.md` through code, tests, CI, and published
documentation: <https://jarq6c.github.io/claude-python-template/>.

## What's included

| Path | Purpose |
|---|---|
| `CLAUDE.md` | How Claude works: the development workflow, review gates, Git branching, pull request contents, and what needs approval. Claude Code loads it in every session. |
| `STYLE.md` | Style, standards, and coding conventions for Python code, tests, tooling, and documentation. |
| `SPEC.md` | The project's requirements, with IDs such as `REQ-001-NSE`, public interfaces, and checkable acceptance criteria. |
| `.claude/settings.json` | Claude Code permission rules and hooks (see below). |
| `pyproject.toml` | Package metadata, the pixi environments and tasks, and tool settings. |
| `pixi.lock` | Exact versions of every package in the development environment. |
| `src/example_package/` | The example package. |
| `tests/` | Tests for the example package, mapped to the acceptance criteria in `SPEC.md`. |
| `mkdocs.yml`, `docs/` | The documentation site, built with Zensical. API pages come from docstrings. |
| `.github/workflows/` | `ci.yml` runs the checks and builds the docs on every pull request. `docs.yml` publishes the docs to GitHub Pages from `main`. |
| `.flake8`, `.gitattributes`, `.gitignore` | Linter settings, lock file handling, and ignored files, including the local `HANDOFF.md`. |

## Getting started

Install [pixi](https://pixi.sh), then, from the repository:

```bash
pixi install
```

```bash
pixi run check
```

`pixi run check` runs the format check, lint, type check, and tests. Other tasks:

| Task | Runs |
|---|---|
| `pixi run format` | isort, then black, on `src` and `tests` |
| `pixi run docs` | Builds the documentation site into `site/`, failing on warnings |
| `pixi run build` | Builds the package and checks it with `twine` |

## How the workflow works

1. **Specify.** Write the requirements in `SPEC.md`. Claude never invents
   requirements; work the spec doesn't cover needs your explicit instructions.
2. **Design.** Claude proposes each change as a GitHub issue or draft pull
   request, then stops for your approval.
3. **Implement.** Claude makes only the approved change, on a new branch named
   `claude/<short-description>`.
4. **Review.** Claude opens one small pull request at a time, lists the
   decisions you need to review, and reports every check as passed, failed,
   skipped, not available, or not run. You resolve review threads; Claude
   replies with the commit that addressed each one.

Between sessions, Claude keeps notes in `HANDOFF.md`, a local file that is
never committed. It records the current state, the next action, blockers, and
open questions.

## Claude Code settings

**Permissions.** By default, Claude asks before every shell command and every
file edit. Reading and searching files does not prompt. `.claude/settings.json`
pre-approves nothing. Its only rules are a short `deny` list that blocks force
pushes, `git reset --hard`, recursive deletes, `pip`, `uv`, and reading `.env`
files. The deny rules match command text, so they are a backstop, not a
guarantee: the prompt is the main protection.

**Changing the defaults for yourself.** To stop prompts for commands you
trust, add your own rules to `.claude/settings.local.json`. This file is
ignored by Git, so your choices stay on your machine. Choosing **Yes, don't
ask again** at a prompt saves a rule there for you, or you can create the file
yourself:

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(pixi run check)"
    ]
  }
}
```

Allow exact commands rather than broad patterns: `Bash(pixi run *)`, for
example, would approve any command that pixi can run. Your local rules add to
the project's rules, and the project's `deny` rules still apply.

**Secret files.** Only `.env` and `.env.*` at the repository root are blocked
from reading. If your project keeps other secrets, such as `.env` files in
subfolders, private keys, or `~/.pypirc`, add matching `Read` rules to `deny`,
for example `"Read(./**/.env)"` or `"Read(./**/*.pem)"`.

**Hooks.**
- At the start of each session, the contents of `HANDOFF.md` are loaded into
  Claude's context.
- After each file Claude edits or writes, `pixi run format` runs, so code
  always matches `STYLE.md` and pull requests never contain formatting-only
  changes.

## Using this template

1. Click **Use this template** on GitHub to create a new repository.
2. Rename the example package for your project. Rename
   `src/example_package/`, then replace every remaining mention, which you can
   find with:

   ```bash
   git grep -n example_package
   ```

   Also update `authors` and `[project.urls]` in `pyproject.toml`, and
   `site_url` and `repo_url` in `mkdocs.yml`, which point at this repository.
3. Replace the example requirements in `SPEC.md` with your project's, and set
   its `Status` line as appropriate to `alpha`, `beta`, `candidate`, or
   `release`.
4. Adjust `STYLE.md` if your project uses different conventions.
5. To publish documentation, set **Settings → Pages → Source** to
   **GitHub Actions**.
6. Run `pixi install`, then start a Claude Code session and describe the first
   change.

## License

Apache License 2.0. See `LICENSE`.
