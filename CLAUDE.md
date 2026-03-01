# CLAUDE.md — AI Assistant Guide for claude-marketing

## Project Overview

**Repository:** `Sloane-staffing/claude-marketing`
**Purpose:** Marketing website / campaign assets for Sloane Staffing
**Status:** New project — no source code exists yet. This file establishes conventions to follow as the codebase is built.

---

## Repository State

This repository is currently empty. When analyzing this repo, note:
- No framework, language, or toolchain has been committed yet
- All architectural decisions are still open
- This CLAUDE.md should be updated as soon as the first meaningful code is added

---

## Git Workflow

### Branching Strategy

- **`main`** — production-ready code only; never commit directly
- **`develop`** — integration branch for completed features
- **`feature/<short-description>`** — individual feature work
- **`fix/<short-description>`** — bug fixes
- **`claude/<task-id>`** — AI-assisted task branches (as used by Claude Code)

### Commit Conventions

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`

**Examples:**
```
feat(homepage): add hero banner component
fix(nav): correct mobile menu z-index
docs(readme): update local setup instructions
chore(deps): upgrade tailwind to v4
```

### Push Protocol

Always push with tracking:
```bash
git push -u origin <branch-name>
```

Never force-push to `main` or `develop`.

---

## Development Workflow

### Starting a Task

1. Pull the latest from `develop`:
   ```bash
   git fetch origin
   git checkout develop
   git pull origin develop
   ```
2. Create a feature branch:
   ```bash
   git checkout -b feature/<description>
   ```
3. Make changes, commit incrementally with clear messages
4. Push and open a Pull Request against `develop`

### Pull Requests

- Title must follow the commit convention format
- Include a short description of what changed and why
- Reference any related issues (`Closes #123`)
- At least one human review required before merging to `main`

---

## Code Conventions

These conventions should be followed as the codebase is established. Update this section once a framework is chosen.

### General

- Prefer readability over cleverness
- No dead code — remove unused variables, imports, and files
- Keep functions small and single-purpose
- Avoid premature abstraction — build for what's needed now

### Naming

| Entity | Convention | Example |
|---|---|---|
| Files/folders | kebab-case | `hero-banner.tsx` |
| Components | PascalCase | `HeroBanner` |
| Variables/functions | camelCase | `fetchCampaigns()` |
| Constants | SCREAMING_SNAKE | `MAX_RETRIES` |
| CSS classes | BEM or utility-first | depends on chosen framework |

### Comments

- Only comment non-obvious logic — don't describe what the code does, explain *why*
- Use `// TODO:` and `// FIXME:` tags for tracked issues

---

## Environment & Configuration

### Environment Variables

- Never commit secrets or API keys
- Use a `.env.local` file for local secrets (must be in `.gitignore`)
- Provide a `.env.example` with placeholder values for all required variables
- Document every required variable here as they are added:

| Variable | Description | Required |
|---|---|---|
| _(none yet)_ | _(add as project grows)_ | — |

---

## Testing

- Write tests alongside new features, not after
- All tests must pass before merging a PR
- Test commands will be documented here once a framework is chosen

**Placeholder:**
```bash
# Run all tests
npm test   # or yarn test / pnpm test / etc.
```

---

## Build & Deployment

To be documented once CI/CD and hosting are configured. Expected sections:

- Local development server command
- Production build command
- Deployment target (Vercel, Netlify, AWS, etc.)
- Environment promotion process (dev → staging → prod)

---

## Marketing-Specific Conventions

Since this is a marketing project:

- **Performance matters** — target Lighthouse score ≥ 90 on all pages
- **Accessibility** — aim for WCAG 2.1 AA compliance
- **SEO** — every page needs a unique `<title>`, `<meta description>`, and Open Graph tags
- **Analytics** — instrument events before, not after, launch
- **Copy changes** — treat marketing copy as code; all copy changes go through PR review
- **Images** — use modern formats (WebP/AVIF), include `alt` text, define explicit dimensions to avoid CLS

---

## AI Assistant Instructions

When working in this repository as an AI:

1. **Read this file first** before making any changes
2. **Update this file** whenever you establish a new convention, add a major dependency, or make an architectural decision
3. **Work on the designated branch** — never push to `main` or `develop` directly
4. **Keep changes minimal and focused** — only change what the task requires
5. **Do not add unnecessary files** — no extra READMEs, no demo files, no scaffolding beyond what's needed
6. **Security** — never generate or hardcode credentials; never commit `.env` files
7. **Commit incrementally** — small, logical commits with descriptive messages
8. **When in doubt about architecture**, ask rather than guess

---

## File Structure (Expected)

Update this section as the project structure is established. A typical marketing site structure:

```
claude-marketing/
├── CLAUDE.md              # This file
├── README.md              # Human-facing project overview
├── .env.example           # Environment variable template
├── .gitignore
├── package.json           # (or equivalent)
├── public/                # Static assets
│   └── images/
├── src/
│   ├── components/        # Reusable UI components
│   ├── pages/             # Page-level components or routes
│   ├── styles/            # Global styles / theme
│   ├── lib/               # Utility functions, API clients
│   └── content/           # Marketing copy, CMS data
└── tests/                 # Test files mirroring src/ structure
```

---

## Last Updated

- **Date:** 2026-03-01
- **By:** Claude Code (initial creation — empty repository)
- **Reason:** Foundational CLAUDE.md created to establish conventions before first code commit
