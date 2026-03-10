# CLAUDE.md — AI Assistant Guide for cogent-app

This file provides context and conventions for AI assistants (Claude Code and others) working in this repository.

---

## Project Overview

**Repository:** `samarthbhasin/cogent-app`
**Status:** Newly initialized — no source code yet.

> Update this section once the project purpose, tech stack, and architecture are established.

---

## Repository Structure

```
cogent-app/
├── CLAUDE.md          # This file
└── .git/              # Git metadata
```

> Expand this tree as directories and files are added.

---

## Git Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assisted work: `claude/<task-id>-<short-description>`

### Commit Messages

Use the imperative mood and keep the subject line under 72 characters:

```
Add user authentication module
Fix null pointer in payment service
Refactor database connection pooling
```

For larger changes, include a body separated by a blank line explaining *why*, not just *what*.

### Push Protocol

Always push with tracking:

```bash
git push -u origin <branch-name>
```

Branch names for AI sessions must start with `claude/` and end with the session ID, e.g.:
`claude/claude-md-mmk6gjr672ewxgtk-DG8jD`

---

## Development Setup

> Fill in once the project stack is chosen. Template below:

### Prerequisites

- Node.js `>=X.X` / Python `>=X.X` / Go `>=X.X` / etc.
- Package manager: npm / yarn / pnpm / pip / etc.

### Install Dependencies

```bash
# e.g.
npm install
# or
pip install -r requirements.txt
```

### Environment Variables

Copy the example env file and fill in values:

```bash
cp .env.example .env
```

Key variables:

| Variable | Description | Required |
|----------|-------------|----------|
| `TBD`    | TBD         | Yes      |

### Run Locally

```bash
# e.g.
npm run dev
```

---

## Testing

> Fill in once a test framework is chosen.

### Run All Tests

```bash
# e.g.
npm test
# or
pytest
```

### Run a Single Test

```bash
# e.g.
npm test -- path/to/test.spec.ts
```

### Coverage

```bash
# e.g.
npm run test:coverage
```

---

## Linting & Formatting

> Fill in once linting tools are configured.

```bash
# e.g.
npm run lint
npm run format
```

---

## Code Conventions

> Define conventions once the stack is chosen. Common defaults:

- **Naming:** camelCase for variables/functions, PascalCase for classes/components, SCREAMING_SNAKE_CASE for constants.
- **File naming:** kebab-case for filenames.
- **Imports:** Absolute imports preferred over relative where tooling supports it.
- **Error handling:** Always handle errors explicitly; avoid silent catches.
- **Comments:** Write comments for *why*, not *what*. Self-documenting code is preferred.

---

## Build & Deployment

> Fill in once CI/CD and build pipeline are configured.

### Build

```bash
# e.g.
npm run build
```

### Docker

```bash
# e.g.
docker build -t cogent-app .
docker run -p 3000:3000 cogent-app
```

---

## Key Files & Entry Points

> Update as the project grows.

| File/Directory | Purpose |
|----------------|---------|
| TBD            | TBD     |

---

## AI Assistant Guidelines

### What to Do

- Read this file at the start of every session.
- Check `git status` and `git log --oneline -10` before making changes to understand current state.
- Keep changes minimal and focused — do not refactor code that is not directly related to the task.
- Run tests and linting before committing.
- Write clear, descriptive commit messages.
- Always develop on the designated feature branch; never push directly to `main`/`master`.

### What to Avoid

- Do not add unnecessary dependencies.
- Do not introduce secrets or credentials into source files.
- Do not generate or guess external URLs unless directly assisting with a programming task.
- Do not silently swallow errors.
- Do not over-engineer — prefer the simplest solution that meets requirements.
- Do not create documentation files unless explicitly requested.

### Security

- Validate all user input at system boundaries.
- Never commit `.env` files or secrets.
- Avoid command injection, SQL injection, XSS, and other OWASP Top 10 vulnerabilities.
- Prefer read-only operations when exploring the codebase.

---

## Updating This File

Update `CLAUDE.md` whenever:

- A new major dependency or framework is added.
- The directory structure changes significantly.
- New development, testing, or deployment workflows are introduced.
- Team conventions are established or changed.

Keep this file accurate and concise — it is the primary onboarding document for AI assistants.
