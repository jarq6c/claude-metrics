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
| `.github/rulesets/protect-main.json` | A branch ruleset for `main` that you import once (see [Protecting `main`](#protecting-main)). |
| `.github/CODEOWNERS` | A commented-out template for assigning reviewers to files (see [Going further](#going-further)). |
| `SECURITY.md` | How to report a vulnerability privately. |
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
  Claude's context, after a line giving the time the file was last modified.
  Claude reports that time to you and compares it with the file's own
  `Last updated` line. A later change you did not make is a warning sign: see
  [Dependencies and prompt injection](#going-further).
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
6. Protect `main` by importing the ruleset, as described in
   [Protecting `main`](#protecting-main).
7. Under **Settings → Advanced Security** (called **Code security** on some
   accounts), turn on **Dependabot alerts**, **Dependabot security updates**,
   and **Private vulnerability reporting**. `SECURITY.md` points reporters to
   the last one.
8. Run `pixi install`, then start a Claude Code session and describe the first
   change.

## Protecting `main`

Repositories created from a template do not copy its branch rules, so set
them up once in each new repository:

1. Open **Settings → Rules → Rulesets**.
2. Choose **New ruleset → Import a ruleset**, and select
   `.github/rulesets/protect-main.json` from your copy of this repository.
3. Review the rules and choose **Create**.

The ruleset applies to the default branch. It:

- requires every change to arrive through a pull request;
- requires the `check` job in `ci.yml` to pass before merging;
- requires 0 approvals, so a solo developer can merge their own pull
  requests without bypassing the rules;
- blocks deleting the branch and force pushing to it.

The `check` status appears after CI has run once. If the import cannot find
it, run CI on a pull request first, then add it under **Require status
checks to pass**.

**Working with a team.** Raise **Required approvals** to 1 or more, so every
change gets a second reader. Then consider **Dismiss stale pull request
approvals when new commits are pushed**, so an approval covers the final
code, and **Require review from Code Owners** (see below).

## Going further

The template leaves these practices off by default, because each adds setup
or extra pull requests. Consider them as your project grows.

**Assign code owners.** `.github/CODEOWNERS` lists who reviews which files.
Every line ships commented out. Uncomment the lines you want and replace
`@your-username` with your GitHub username or team. GitHub then requests a
review from the owners whenever a pull request changes their files. The most
useful entries cover the files that control what runs automatically:
`.claude/`, `.github/`, `pyproject.toml`, and `pixi.lock`. To make that
review required, turn on **Require review from Code Owners** in the ruleset.
Leave it off if you work alone: you cannot approve your own pull requests, so
it would block every merge.

**Pin GitHub Actions to commit SHAs.** The workflows refer to actions by
version tag, such as `actions/checkout@v7.0.1`. A tag can be moved to
different code after you start using it; a full commit SHA cannot. To pin,
replace each tag with its commit SHA and keep the tag in a comment, for
example `actions/checkout@<sha> # v7.0.1`. Then add a
`.github/dependabot.yml` that updates the `github-actions` ecosystem, so
Dependabot opens pull requests when new versions come out:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ["*"]
```

**Keep dependencies current.** `pixi.lock` keeps every package at the
version it was locked at, including any with known security problems. About
once a month, update it in its own pull request:

```bash
pixi update
```

```bash
pixi run check
```

Review the changes to `pixi.lock` in the pull request, and merge once CI
passes.

**Dependencies and prompt injection.** Code in a Python package runs when
the package is installed or imported, and `pixi run check` imports your
dependencies on every run. A compromised package, or one you add to try out,
can do two things that affect Claude. It can print text that tries to steer
Claude, which reaches Claude as command output. Or it can quietly edit files
that Git ignores and that Claude trusts, such as `HANDOFF.md`,
`.claude/settings.local.json`, or `~/.claude/settings.json`. Changes to
those files never appear in a pull request. To lower the risk:

- Try new packages away from your project: in a scratch pixi project in
  another folder, a cloud session, or a container.
- Prefer packages from conda-forge over `pypi-dependencies`. Installing a
  PyPI package from source runs its build code.
- When a pull request adds or updates a dependency, read the `pixi.lock`
  changes, not just `pyproject.toml`.
- Now and then, list the ignored files with `git status --ignored`, and read
  `.claude/settings.local.json` and `~/.claude/settings.json` for rules or
  hooks you did not add.
- Stay in the default permission mode, where Claude asks first, while you
  work on dependencies. Before approving, read any command that touches
  `.claude/`, `CLAUDE.md`, `HANDOFF.md`, the network, or `git push`.

**Check secret scanning.** Under **Settings → Advanced Security**, make sure
**Secret scanning** and **Push protection** are on. Push protection rejects
a push that contains a known kind of secret, such as an API key, before it
reaches GitHub.

## License

Apache License 2.0. See `LICENSE`.
