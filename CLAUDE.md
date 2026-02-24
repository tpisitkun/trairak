# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Name:** trairak
**Owner:** tpisitkun
**State:** The repository is currently a blank slate. It has a minimal `README.md` and no application code. It was previously used for a Java project (`ChatGPTLifeStyleMed.java`) which has since been deleted.

This means new development here starts from scratch. When adding code, establish clear conventions from the beginning and document them in this file.

---

## Git Configuration

### Remote

The repository uses a local proxy remote:

```
http://local_proxy@127.0.0.1:23120/git/tpisitkun/trairak
```

### Branch Naming

Feature and AI-driven work branches follow the pattern:

```
claude/<description>-<session-id>
```

Example: `claude/add-claude-documentation-otmHo`

- **Always develop** on the designated feature branch.
- **Never push directly** to `master` without explicit permission.
- **Always use** `git push -u origin <branch-name>` for pushes.
- If a push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

### Commit Signing

Commits are signed via SSH. The git configuration enables `gpgsign = true` and sets `signingkey` from the global config. Do not skip signing (`--no-gpg-sign`) unless explicitly instructed.

### Commit Message Style

- Use the imperative mood in the subject line (e.g., "Add feature" not "Added feature").
- Keep the subject line under 72 characters.
- Add a blank line before any body text.
- Reference the session URL if operating as an AI agent:
  ```
  https://claude.ai/code/session_<id>
  ```

---

## Repository Structure

```
trairak/
├── README.md        # Minimal project title only
└── CLAUDE.md        # This file
```

No build system, test framework, database, CI/CD pipeline, or application code currently exists.

---

## Starting New Development

When the project gains a technology stack, update this file with:

1. **Build commands** — how to install dependencies and build the project.
2. **Test commands** — how to run the test suite (unit, integration, e2e).
3. **Lint/format commands** — linter and formatter invocations.
4. **Environment setup** — required environment variables or `.env` conventions.
5. **Database/migrations** — how to set up and migrate the database.
6. **CI/CD** — where the pipeline configuration lives and what it does.
7. **Code conventions** — language-specific style guides, naming conventions, file organization.

---

## General Conventions for AI Assistants

- **Read before modifying.** Always read a file before editing it.
- **Minimal changes.** Only change what is necessary for the task; avoid unrelated refactoring.
- **No speculative features.** Do not add features, error handling, or abstractions beyond what is explicitly requested.
- **Keep dependencies minimal.** Do not introduce new dependencies without a clear reason.
- **Document changes here.** If you establish a new pattern or add a new technology, update `CLAUDE.md` to reflect it.
- **Security first.** Do not introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
- **No secrets in code.** Never commit API keys, passwords, or tokens. Use environment variables.

---

## History

| Date       | Event                                      |
|------------|--------------------------------------------|
| 2020-02-09 | Initial commit                             |
| 2023-10-29 | `ChatGPTLifeStyleMed.java` uploaded        |
| 2023-10-29 | `ChatGPTLifeStyleMed.java` deleted         |
| 2026-02-24 | `CLAUDE.md` created (repository is empty)  |
