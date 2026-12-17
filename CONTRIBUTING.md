# Contributing to Software Development (https://github.com/0softwaredevelopment0)

Thank you for your interest in contributing! This document describes how to contribute to any repository in the [0softwaredevelopment0](https://github.com/0softwaredevelopment0) organization. It applies to code, documentation, translations, bug reports, and ideas.

Individual repositories may add their own `CONTRIBUTING.md` with extra, project-specific rules. Where the two differ, the repository's own file wins.

## Table of contents

1. [Code of Conduct](#1-code-of-conduct)
2. [Ways to contribute](#2-ways-to-contribute)
3. [Contribution workflow (issue first)](#3-contribution-workflow-issue-first)
4. [Contributor License Agreement (CLA)](#4-contributor-license-agreement-cla)
5. [Development setup](#5-development-setup)
6. [Commit conventions](#6-commit-conventions)
7. [Code style](#7-code-style)
8. [Pull request requirements](#8-pull-request-requirements)
9. [AI-assisted contributions](#9-ai-assisted-contributions)
10. [Review process and response times](#10-review-process-and-response-times)
11. [Security issues](#11-security-issues)
12. [Getting help](#12-getting-help)

---

## 1. Code of Conduct

All contributors, maintainers, and community members must follow our organization's **Code of Conduct** (see `CODE_OF_CONDUCT.md` in the organization's `.github` repository or in the repository you are working in).

By participating, you agree to uphold it. Violations can be reported through the channels listed in [Section 12](#12-getting-help).

## 2. Ways to contribute

You do not have to write code to help:

- **Report bugs** with clear reproduction steps.
- **Suggest features** or improvements.
- **Improve documentation**, including typos, examples, and tutorials.
- **Translate** content into other languages.
- **Triage issues**: reproduce bugs, add information, point out duplicates.
- **Review pull requests** from other contributors.
- **Write code**: fixes, features, tests, refactoring, tooling.

## 3. Contribution workflow (issue first)

We use an **issue-first** workflow. **Pull requests must be linked to an issue that a maintainer has approved.** This avoids wasted effort on changes that do not fit the project.

### Step by step

1. **Search first.** Check open and closed issues and pull requests for duplicates.
2. **Open an issue.** Use the matching issue template (bug report, feature request, etc.). Describe the problem, your proposed solution, and, for bugs, how to reproduce it.
3. **Wait for approval.** A maintainer will review the issue and either:
   - label it as approved (for example `accepted` or `help wanted`) and, if needed, assign it to you,
   - ask for more information,
   - or decline it with an explanation.
4. **Claim the issue.** Comment that you would like to work on it. Only start once a maintainer confirms. If there is no activity for **14 days** after you claim an issue, a maintainer may reassign it.
5. **Fork the repository** and create a branch from the default branch:
   ```bash
   git clone https://github.com/<your-username>/<repository>.git
   cd <repository>
   git remote add upstream https://github.com/0softwaredevelopment0/<repository>.git
   git checkout -b <type>/<short-description>
   ```
6. **Make your changes** following [commit conventions](#6-commit-conventions) and [code style](#7-code-style).
7. **Sync with upstream** before opening your PR:
   ```bash
   git fetch upstream
   git rebase upstream/<default-branch>
   ```
8. **Open a pull request** that references the issue (for example `Closes #123`) and meets the [PR requirements](#8-pull-request-requirements).
9. **Respond to review feedback** and update your branch until the PR is approved and merged.

### Exceptions

You may open a PR without prior approval only for:

- Obvious typo and formatting fixes in documentation.
- Broken links.

Everything else without an approved issue may be closed without review. This is not personal; it keeps the project focused.

### Branch naming

Use `<type>/<short-description>` in lowercase with hyphens, for example `fix/crash-on-startup`, `feat/add-dark-theme`, `docs/update-readme`.

## 4. Contributor License Agreement (CLA)

Before we can merge your first contribution, you must sign our **Contributor License Agreement (CLA)**.

- The CLA confirms that you have the right to submit your contribution and grants the project the rights needed to distribute it under the repository's license.
- You retain the copyright to your contribution.
- You only need to sign **once** for the whole organization, unless the CLA changes.
- If you contribute on behalf of an employer or other entity, make sure you are authorized to do so; a corporate CLA may be required.
- A bot or maintainer will prompt you on your first pull request. **PRs from contributors who have not signed the CLA cannot be merged.**

If you have questions about the CLA, ask a maintainer before you start working.

## 5. Development setup

Each repository documents its own setup in its `README.md`. In general:

1. Install the required toolchain (for example JDK for Java/Kotlin, Python, Node.js, depending on the project).
2. Install dependencies using the project's build tool (Gradle, Maven, pip, npm, etc.).
3. Build the project and **run the existing tests** before making changes, to confirm your environment works.
4. Keep generated files, build output, IDE settings, and secrets **out of version control**.

If the setup instructions are missing or broken, fixing them is a welcome contribution.

## 6. Commit conventions

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Format

```
<type>(<optional scope>): <short summary>

<optional body: what changed and why>

<optional footer: Closes #123, BREAKING CHANGE: ...>
```

### Types

| Type | Use for |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting, whitespace (no logic change) |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `perf` | Performance improvement |
| `test` | Adding or fixing tests |
| `build` | Build system or dependency changes |
| `ci` | CI configuration changes |
| `chore` | Other maintenance tasks |
| `revert` | Reverting a previous commit |

### Rules

- Summary line: imperative mood ("add", not "added"), no trailing period, **72 characters or fewer**.
- Wrap body lines at about 72 characters and explain *why*, not just *what*.
- One logical change per commit. Do not mix unrelated changes.
- Reference the issue in the footer (`Closes #123`).
- Mark breaking changes with `!` after the type/scope or a `BREAKING CHANGE:` footer.
- Do not commit secrets, credentials, tokens, or personal data. If you do so by accident, tell a maintainer immediately and rotate the secret.
- Clean up your history (squash fixup or "WIP" commits) before requesting review, unless a maintainer says otherwise.

## 7. Code style

General principles apply to all repositories:

- **Follow the existing style** of the file and project. Consistency beats personal preference.
- **Use the project's formatter and linter** if one is configured, and run it before committing.
- Keep functions and classes small and focused. Prefer clear names over comments.
- Comment *why*, not *what*. Remove dead code and commented-out code.
- Handle errors explicitly; do not swallow exceptions silently.
- Do not introduce new dependencies without discussing them in the issue first. Dependencies must have a compatible license.

### Language guidelines

| Language | Guidelines |
|----------|-----------|
| **Java** | Follow the project's formatter config; 4-space indentation; `PascalCase` classes, `camelCase` methods and fields, `UPPER_SNAKE_CASE` constants. |
| **Kotlin** | Follow the [official Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html); use ktlint/detekt if configured. |
| **Python** | Follow [PEP 8](https://peps.python.org/pep-0008/); use type hints for new code; format with the configured tool (for example Black/Ruff). |
| **TypeScript / JavaScript** | Use the project's ESLint and Prettier configuration; prefer TypeScript for new code where the project uses it; avoid `any`. |
| **HTML / CSS** | Use semantic HTML, accessible markup, and consistent class naming; avoid inline styles. |
| **Bash** | Start with `set -euo pipefail` where appropriate; quote variables; run `shellcheck` on scripts. |

### Tests

- New features need tests. Bug fixes should include a test that fails without the fix whenever practical.
- All existing tests must pass.
- Do not reduce test coverage without a good reason.

### Documentation

- Update the README, docs, and changelog when behavior, configuration, or public APIs change.
- Public APIs need clear documentation comments.

## 8. Pull request requirements

Before requesting review, make sure your PR:

- [ ] Links to an **approved issue** (`Closes #123`).
- [ ] Is based on the latest default branch and has no merge conflicts.
- [ ] Has a clear title (Conventional Commits style) and a description explaining *what* and *why*.
- [ ] Is **focused**: one issue or concern per PR. Large PRs may be asked to be split.
- [ ] Passes all CI checks (build, tests, lint).
- [ ] Includes tests and documentation updates where relevant.
- [ ] Contains no secrets, large binaries, or unrelated changes.
- [ ] Has a signed **CLA** on file.
- [ ] Includes the AI disclosure if applicable ([Section 9](#9-ai-assisted-contributions)).
- [ ] Includes screenshots or recordings for UI changes.

Please mark work in progress as a **draft** pull request.

## 9. AI-assisted contributions

You may use AI tools (chat assistants, code completion, agents) when contributing, but **you are fully responsible** for everything you submit.

### Rules

1. **Disclose it.** If a significant part of your code, documentation, issue text, or PR description was generated by AI, say so in the PR description (name the tool if possible). Trivial use, such as autocomplete or spell-checking, needs no disclosure.
2. **Understand your submission.** You must be able to explain and defend every line you submit. "The AI wrote it" is not an acceptable answer to a review question.
3. **Test it yourself.** Run the code and the test suite. Untested AI output will be closed.
4. **Respect licenses and copyright.** Do not submit output that you suspect reproduces code under an incompatible license. You must be able to certify the right to submit the contribution, as required by the CLA.
5. **No unreviewed bulk output.** Large, generic, low-quality, or "drive-by" AI-generated pull requests and issues (including hallucinated bug reports or fake vulnerabilities) will be closed without review. Repeated offenses may lead to a block.
6. **Do not use autonomous agents to open issues or PRs** on our repositories without prior approval from a maintainer.
7. **Protect private data.** Never paste secrets, private code, or personal data into third-party AI tools.
8. **Keep human communication human.** Review discussions should be written by you, not copied from a chatbot.

Maintainers may use AI tools in their own work under the same standards.

## 10. Review process and response times

### What happens after you open a PR

1. **Automated checks** run (build, tests, linters). Fix failures before expecting a review.
2. **Triage:** a maintainer checks the issue link, CLA status, and the basics.
3. **Review:** one or more maintainers review the code and leave comments.
4. **Iteration:** you address the feedback by pushing new commits or amending, then reply to each comment or mark it resolved.
5. **Approval and merge:** once approved and all checks pass, a maintainer merges the PR (usually by squash or rebase merge, depending on the repository).

### Response times

We are a community-driven, volunteer-run organization. Response times are **best effort**, not guarantees:

| Event | Target |
|-------|--------|
| First response to a new issue or PR | within about 7 days |
| Follow-up review after you push changes | within about 7 days |
| Inactivity on a PR awaiting your changes | marked stale after **14 days**, closed after **30 days** (can be reopened) |

If you have not heard back after **two weeks**, feel free to leave a polite ping on the issue or PR, or reach out through the channels in [Section 12](#12-getting-help). Please do not ping maintainers repeatedly.

### Review principles

- Reviews focus on the **code and the ideas**, never on the person. Be respectful in both directions.
- Maintainers have the final say on scope, design, and merging. A decision not to merge is not a judgment of your worth as a contributor.
- Feedback should be specific and actionable. If something is unclear, ask.
- Contributors may not merge their own PRs unless explicitly allowed by repository rules.

## 11. Security issues

**Do not report security vulnerabilities in public issues or pull requests.**

Follow the organization's **Security Policy** (`SECURITY.md`), which lists the private reporting channels, including GitHub private vulnerability reporting.

## 12. Getting help

- **Questions about a project:** open a GitHub issue or discussion.
- **Community chat:** join our [Discord server](https://discord.com/invite/ASfVV3gCcM).
- **Private matters** (Code of Conduct reports, CLA questions, sensitive topics): email **dan.al.zhu@gmail.com** or use the private ticket channel on Discord.
- **Website:** <https://rizer001.opik.net/>

---

Thank you for helping make our projects better! 🎉
