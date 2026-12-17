# Security Policy

**Organization:** Software Development (https://github.com/0softwaredevelopment0)  
**Owner:** rizer001 (https://github.com/rizer001)  
**Applies to:** all repositories, members, and contributors of the organization

## 1. Purpose and Scope

This policy describes how we handle security across the organization: how to report vulnerabilities, how we respond, and the practices we follow to keep our code, accounts, and supply chain safe. It covers:

- Public vulnerability reporting (this section is suitable to publish as `SECURITY.md`).
- Internal practices for members: account security, access control, branch protection, secrets.
- Dependency and supply-chain rules.
- Incident response.

It applies to every repository in the organization, including launchers, plugins, tools, and libraries, unless a repository ships its own `SECURITY.md` that overrides parts of this policy.

## 2. Reporting a Vulnerability

**Please do not report security vulnerabilities through public issues, pull requests, or public Discord channels.** Public disclosure before a fix puts users at risk.

Use any of the private channels below:

| Channel | How |
|---|---|
| GitHub private vulnerability reporting (preferred) | Go to the affected repository → **Security** tab → **Report a vulnerability** |
| Email | dan.al.zhu@gmail.com |
| Discord | Direct message: **@rizer_001** or open a ticket in the **#private-tickets** channel: https://discord.com/invite/ASfVV3gCcM |
| Telegram | Direct message: https://t.me/rizer001 |

### What to include

- Affected repository, version, or commit.
- A clear description of the issue and its impact.
- Steps to reproduce, or a proof of concept (please keep it minimal and non-destructive).
- Any suggested fix or mitigation.
- How you would like to be credited, or whether you prefer to stay anonymous.

### What we ask of reporters

- Give us a reasonable amount of time to investigate and fix the issue before any public disclosure.
- Do not access, modify, or delete data that is not yours; do not degrade services for others.
- Do not perform social engineering, phishing, or physical attacks against maintainers or users.
- Test only against your own installations, accounts, and servers.

### Safe harbor

We consider good-faith security research that follows this policy to be authorized. We will not pursue or support legal action against researchers who act in good faith, avoid privacy violations and service disruption, and report promptly.

## 3. Our Response Commitment

We are an open-source project maintained by volunteers, so our response is **best effort, with no fixed deadlines**. In practice we aim to:

1. Acknowledge the report as soon as we can.
2. Assess severity and confirm whether the issue is valid.
3. Work on a fix, prioritizing by severity and exploitability (critical issues first).
4. Release the fix and publish a GitHub Security Advisory (with a CVE where appropriate).
5. Credit the reporter, unless they prefer otherwise.

We will keep the reporter informed of meaningful progress where possible. If a report is declined, we will try to explain why.

### Coordinated disclosure

We prefer coordinated disclosure: the details are made public once a fix is available, or when both sides agree it is appropriate. If a reporter has not heard back after a long period and the issue remains unfixed, they may contact us through a different channel from the list above before considering public disclosure.

## 4. Supported Versions

Unless a repository states otherwise:

- Security fixes are applied to the **latest stable release** and the **default branch**.
- Older releases are not guaranteed to receive fixes. Users should upgrade to the latest version.
- Pre-release, nightly, and fork builds are provided without security guarantees.

Repositories with a different support policy should document it in their own `SECURITY.md`.

## 5. Organization Account and Access Security

### 5.1 Authentication

- **Two-factor authentication (2FA) is required** for all organization members and outside collaborators. Enable the organization-level 2FA requirement in *Settings → Authentication security*.
- Prefer hardware security keys or passkeys; otherwise use an authenticator app. Avoid SMS where possible.
- Store recovery codes securely (password manager or offline).
- Use a unique, strong password managed by a password manager.

### 5.2 Roles and least privilege

- Grant the minimum role necessary: **Read** by default, **Triage/Write** for regular contributors, **Maintain/Admin** only when needed.
- Keep the number of organization **owners** small (at least two, to avoid a single point of failure, but no more than necessary).
- Use teams rather than per-user permissions where possible.
- Review members, outside collaborators, deploy keys, and installed GitHub Apps / OAuth apps **at least quarterly**, and remove anything unused.
- Remove access promptly when someone leaves or becomes inactive.

### 5.3 SSH keys, tokens, and apps

- Use SSH keys with a modern algorithm (Ed25519) and protect them with a passphrase.
- Prefer **fine-grained personal access tokens** with minimal scopes and short expiry. Avoid classic tokens with broad scopes.
- Restrict third-party app access; only approve apps that are needed and reviewed.
- Sign commits where practical (GPG/SSH/Sigstore) and enable "Vigilant mode".

## 6. Repository Security Settings

Enable the following for every repository (use organization-level defaults where available):

- **Branch protection / rulesets** on `main` and release branches:
  - Require pull requests before merging; at least one approving review.
  - Require status checks (build, tests, code scanning) to pass.
  - Dismiss stale approvals on new commits; require conversation resolution.
  - Block force pushes and branch deletion.
  - Require signed commits for release branches (recommended).
- **Private vulnerability reporting** turned on.
- **Dependabot alerts** and **Dependabot security updates** turned on.
- **Secret scanning** and **push protection** turned on.
- **Code scanning (CodeQL)** turned on for supported languages (Java, Kotlin, Python, JavaScript/TypeScript).
- A **CODEOWNERS** file for sensitive paths (build scripts, CI workflows, auth code, update/download logic).
- A `SECURITY.md` in the repository (or inherited from the organization-wide `.github` repository).
- Disable features that are not used (Wikis, Projects, Pages) to reduce attack surface.

## 7. Secrets Management

- **Never commit secrets**: API keys, tokens, passwords, private keys, signing certificates, Discord bot tokens, webhook URLs, server credentials.
- Store secrets in **GitHub Actions secrets** (organization or environment level), not in code, workflow files, or issue text.
- Use `.gitignore` and example config files (`config.example.yml`) instead of real configs.
- Rotate secrets on a regular schedule and **immediately** when exposure is suspected.
- If a secret is committed, treat it as compromised: revoke it first, then clean history. Removing it from the latest commit is not enough.
- Use environment protection rules and required reviewers for deployment secrets.

## 8. CI/CD and GitHub Actions Security

- Set the default `GITHUB_TOKEN` permissions to **read-only** and grant write permissions per job only when needed (`permissions:` block).
- **Pin third-party actions to a full commit SHA**, not a mutable tag or branch.
- Review workflow changes carefully; protect `.github/workflows/` with CODEOWNERS.
- Do not use `pull_request_target` with checkout of untrusted code. Never run untrusted PR code with access to secrets.
- Avoid injecting untrusted input (issue titles, branch names, PR bodies) directly into shell commands; pass them through environment variables.
- Restrict which actions are allowed at the organization level (GitHub-owned, verified creators, or an allow list).
- Require approval for workflows from first-time and outside contributors.
- Prefer OIDC or short-lived credentials over long-lived cloud credentials.
- Keep release artifacts reproducible where practical, and publish checksums (SHA-256) with binary releases such as launcher builds.

## 9. Dependency and Supply-Chain Rules

Our projects use Java, Kotlin, Python, TypeScript/JavaScript, and related ecosystems (Gradle/Maven, pip, npm/yarn).

- **Keep dependencies up to date.** Enable Dependabot version updates and review the PRs promptly. Security updates take priority.
- **Vet new dependencies** before adding: check maintenance activity, popularity, license, known advisories, and whether the functionality is worth an extra dependency.
- **Pin and lock versions.** Commit lockfiles (`package-lock.json`/`yarn.lock`, `requirements.txt` with hashes or a lock tool, Gradle dependency locking/version catalogs).
- **Verify integrity**: use checksum or signature verification for Gradle/Maven artifacts where available; use `npm ci` and `pip install --require-hashes` in CI.
- **Guard against typosquatting and dependency confusion**: double-check package names, use scoped/namespaced packages, and configure repositories with explicit priority for private/internal artifacts.
- **Avoid install-time scripts** from unreviewed packages; consider `--ignore-scripts` for npm in CI where feasible.
- **Use trusted repositories only** (Maven Central, official plugin portals, PyPI, npm). Be careful with ad-hoc JitPack or personal repositories; review them before use.
- **Generate an SBOM** (CycloneDX or SPDX) for releases where practical, and enable the GitHub dependency graph.
- **Review licenses** for compatibility with the project's license.
- **Forks and vendored code**: for forks of upstream projects (for example, launcher forks), track upstream security fixes and merge them promptly. Document divergences that affect security.
- **Minecraft ecosystem specifics**: be cautious with third-party plugins, mods, and libraries. Only depend on sources you can verify, and review code that handles network access, file system access, command execution, deserialization, or authentication.
- **Release signing**: sign release artifacts or provide verifiable checksums; protect the release process with the same access rules as the code.

## 10. Secure Development Practices

- Review all code changes through pull requests; security-sensitive changes should get a second reviewer.
- Validate and sanitize all external input: user input, network data, config files, command arguments, and file paths (prevent path traversal and unsafe deserialization).
- Use secure defaults, least privilege for plugin/command permissions, and proper authentication and authorization checks on every sensitive action.
- Use parameterized queries; never build SQL, shell commands, or file paths from raw user input.
- Use well-reviewed cryptographic libraries; never invent your own crypto, and do not log secrets or personal data.
- Handle errors without leaking internal details to users.
- Add tests for security-relevant behavior (permissions, input handling, update mechanisms).
- Run static analysis and linters in CI (CodeQL plus language-appropriate tools).

## 11. Incident Response

An **incident** is any confirmed or suspected compromise: leaked secrets, unauthorized access, malicious commits or releases, compromised maintainer accounts, exploited vulnerabilities, or a tampered dependency.

### 11.1 Roles

- **Incident lead:** an organization owner (default: rizer001) coordinates the response.
- **Responders:** maintainers of the affected repositories.

### 11.2 Process

1. **Detect and report.** Anyone who suspects an incident should report it immediately through the private channels in Section 2 (or internally via the maintainers' private channel).
2. **Contain.** Act quickly to limit damage:
   - Revoke or rotate exposed credentials and tokens.
   - Remove access for compromised accounts, apps, and keys.
   - Disable affected workflows, releases, or deployments.
   - Lock the affected branch or repository if necessary.
3. **Assess.** Determine what happened, what was accessed or changed, which versions and users are affected, and how long the exposure lasted. Check the organization audit log, commit history, Actions logs, and release assets.
4. **Eradicate and recover.**
   - Remove malicious code, revert bad commits, and rebuild from a known-clean state.
   - Re-issue clean releases; revoke or delete compromised release artifacts.
   - Enforce 2FA resets, rotate all potentially affected secrets, and re-verify members and apps.
5. **Notify.**
   - Publish a GitHub Security Advisory and request a CVE where relevant.
   - Inform affected users through the repository, release notes, and our Discord server and other community channels, with clear remediation steps.
   - Where personal data was involved, notify affected people as required by applicable law.
6. **Post-incident review.** Within a reasonable time after resolution, document the timeline, root cause, impact, and what worked or failed. Create follow-up tasks and update this policy and our tooling accordingly. Share a sanitized summary publicly where appropriate.

### 11.3 Compromised maintainer account (special case)

- Immediately change the password, revoke all sessions, tokens, and SSH keys, and re-enroll 2FA.
- Review recent commits, tags, releases, workflow changes, and org settings made by the account.
- Treat any releases published during the exposure window as untrusted until verified.

## 12. Handling of Security Advisories

- Fixes for private reports are developed in **private forks / temporary private forks** attached to the GitHub Security Advisory.
- Advisories include affected versions, patched versions, severity (CVSS), a description, workarounds, and credits.
- We publish the advisory when a fix is released, or by agreement with the reporter.

## 13. Third-Party Contributions

- External pull requests are reviewed like any other change, with extra care for build scripts, CI files, dependency updates, and obfuscated or binary content.
- Binary files, minified code, and large generated blobs are discouraged in PRs without a clear reason.
- Contributors must not include code that they do not have the right to submit.

## 14. Policy Maintenance

- This policy is reviewed **at least once a year** and after any significant incident.
- Changes are made through a pull request and reviewed by an organization owner.
- Questions or suggestions about this policy can be sent through the channels in Section 2.

---

*Last updated: December 17, 2026*
