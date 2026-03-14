# Mukula Digital — GitHub Architecture Design
### Complete Technical Ecosystem Blueprint

**Version:** 1.0
**Date:** March 2026
**Prepared for:** Mukula Digital founding team
**Scope:** Full GitHub organization structure, workflows, Claude Code integration, and operational standards

---

## TABLE OF CONTENTS

1. [GitHub Ecosystem Architecture](#1-github-ecosystem-architecture)
2. [Repository Internal Structure](#2-repository-internal-structure)
3. [Claude Code Integration Architecture](#3-claude-code-integration-architecture)
4. [Team Collaboration Workflow](#4-team-collaboration-workflow)
5. [GitHub Projects and Issue Tracking](#5-github-projects-and-issue-tracking)
6. [Environment Management and Security](#6-environment-management-and-security)
7. [Deployment and Hosting Integration](#7-deployment-and-hosting-integration)
8. [CI/CD Basics](#8-cicd-basics)
9. [Documentation System](#9-documentation-system)
10. [Essential Git Commands Reference](#10-essential-git-commands-reference)
11. [Future Expansion Roadmap](#11-future-expansion-roadmap)

---

---

# 1. GitHub Ecosystem Architecture

## 1.1 Organization vs Personal Account

| Account Type | Use Case | When to Use |
|---|---|---|
| **GitHub Organization** | Mukula Digital company work | All client projects, products, internal tools — anything belonging to the company |
| **Personal Account** | Individual experiments, learning | Personal side projects, learning repos, nothing business-critical |
| **Sub-organization (future)** | Unseen Minority NGO (if they need independence) | When the NGO needs its own GitHub presence separate from Mukula Digital |

**Ruling principle:** Anything created in the context of Mukula Digital work lives in the `MukulaDigital` GitHub Organization. This protects the company's IP, enables team access control, and keeps everything in one place.

Unseen Minority NGO sits in a unique position: they are an affiliate client receiving the Foundation Sprint product. Their repos should live under the Mukula Digital org in a clearly namespaced structure, with the option to transfer to their own org later.

---

## 1.2 Full GitHub Ecosystem Tree

```
MukulaDigital (GitHub Organization)
│
├── 🏢 COMPANY
│   ├── mukula-digital-website          # Public company website
│   ├── mukula-digital-brand            # Brand assets, logos, design tokens
│   └── mukula-digital-ops              # Internal ops docs, SOPs, playbooks
│
├── 📦 PRODUCTS — Foundation Sprint
│   ├── foundation-sprint-framework     # The core FS methodology and templates
│   ├── foundation-sprint-portal        # Client portal web app (future SaaS)
│   └── foundation-sprint-docs          # Documentation for FS delivery
│
├── 📦 PRODUCTS — Brand & Web Launch
│   ├── brand-web-launch-framework      # BWL methodology and templates
│   └── brand-web-launch-starter        # Starter template delivered to clients
│
├── 👥 CLIENT PROJECTS
│   ├── client-unseen-minority-web       # Unseen Minority NGO website
│   ├── client-unseen-minority-ops       # Unseen Minority ops documentation
│   ├── client-acme-corp-web             # Example: future client website
│   └── client-acme-corp-foundation      # Example: future client FS delivery
│
├── 🛠️ INTERNAL TOOLS
│   ├── internal-crm-dashboard           # Internal client relationship tracking
│   ├── internal-project-tracker         # Project management tool
│   └── internal-finance-dashboard       # Revenue and payments tracking
│
├── 🚀 SAAS PRODUCTS (Future)
│   ├── saas-foundation-sprint-app       # Foundation Sprint as a SaaS platform
│   ├── saas-client-portal               # Multi-client delivery portal
│   └── saas-ai-strategy-tool            # AI-assisted strategy product
│
├── 🤖 AI & EXPERIMENTS
│   ├── ai-experiments                   # Prototypes, tests, prompt engineering
│   ├── ai-automation-workflows          # n8n/Zapier/custom automation scripts
│   └── ai-agent-research                # Research into AI agent architectures
│
├── 📚 SHARED LIBRARIES
│   ├── shared-ui-components             # Reusable React/HTML component library
│   ├── shared-design-system             # Tokens, themes, Tailwind config
│   └── shared-utils                     # Utility functions used across projects
│
└── 📖 KNOWLEDGE BASE
    ├── knowledge-base                   # Central docs, research, company wiki
    ├── engineering-standards            # Coding standards, architecture decisions
    └── onboarding                       # New team member onboarding materials
```

---

## 1.3 Naming Convention System

All repositories follow a strict naming convention. Consistent names make the org navigable without clicking into each repo.

**Pattern:** `[category]-[descriptor]-[type]`

- All lowercase
- Hyphens only (no underscores, no camelCase)
- No special characters or spaces
- Maximum 40 characters

| Category Prefix | Meaning | Examples |
|---|---|---|
| `mukula-digital-` | Core company repos | `mukula-digital-website`, `mukula-digital-brand` |
| `client-` | Client delivery projects | `client-unseen-minority-web`, `client-acme-corp-foundation` |
| `foundation-sprint-` | Foundation Sprint product repos | `foundation-sprint-framework`, `foundation-sprint-portal` |
| `brand-web-launch-` | Brand & Web Launch product repos | `brand-web-launch-framework` |
| `internal-` | Internal tools and dashboards | `internal-crm-dashboard`, `internal-finance-dashboard` |
| `saas-` | SaaS products under development | `saas-foundation-sprint-app` |
| `ai-` | AI experiments and tools | `ai-experiments`, `ai-automation-workflows` |
| `shared-` | Shared libraries and design systems | `shared-ui-components`, `shared-design-system` |
| `knowledge-` | Documentation and knowledge repos | `knowledge-base`, `knowledge-engineering` |

---

> **Section 1 Key Rules**
> - All company work lives in the `MukulaDigital` GitHub Organization — never in personal accounts
> - Every repo name uses lowercase hyphens and starts with a category prefix
> - Unseen Minority repos use the `client-unseen-minority-` prefix for now; they can be transferred to their own org when the time comes

---

---

# 2. Repository Internal Structure

## 2.1 Client Website Project
*(Used for: Foundation Sprint or Brand & Web Launch delivery)*

```
client-acme-corp-web/
│
├── .github/
│   ├── workflows/
│   │   └── deploy.yml              # Auto-deploy on push to main
│   └── PULL_REQUEST_TEMPLATE.md    # PR checklist template
│
├── public/                         # Static assets served directly
│   ├── images/
│   ├── fonts/
│   └── favicon.ico
│
├── src/                            # All source code lives here
│   ├── components/                 # Reusable UI components
│   ├── pages/                      # Page-level components or routes
│   ├── styles/                     # CSS, Tailwind config, global styles
│   ├── lib/                        # Utility functions and helpers
│   └── data/                       # Static content, config, CMS data
│
├── docs/                           # Project-specific documentation
│   ├── design-decisions.md         # Why certain choices were made
│   └── client-notes.md             # Client requirements and feedback log
│
├── .env.example                    # Template showing required env vars (safe to commit)
├── .gitignore
├── CLAUDE.md                       # Claude Code context file (critical)
├── README.md
└── package.json
```

**Folder explanations:**
- `public/` — Files here are served as-is; the browser can access them directly
- `src/` — Your actual code; everything that gets compiled or processed
- `components/` — Reusable pieces of UI (buttons, navbars, cards)
- `pages/` — The distinct screens or routes of the website
- `docs/` — Not the deployed docs, but developer notes for this specific repo
- `.env.example` — Shows what environment variables exist without revealing their values

---

## 2.2 Internal SaaS Tool or Dashboard

```
internal-crm-dashboard/
│
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       └── lint-check.yml
│
├── backend/                        # Server-side code
│   ├── api/                        # API route handlers
│   ├── models/                     # Database models and schemas
│   ├── services/                   # Business logic layer
│   ├── middleware/                 # Auth, logging, validation
│   └── config/                     # App configuration (reads from env)
│
├── frontend/                       # Client-side code
│   ├── components/
│   ├── pages/
│   ├── hooks/                      # Custom React hooks
│   ├── store/                      # State management
│   └── styles/
│
├── database/
│   ├── migrations/                 # Database schema changes over time
│   └── seeds/                      # Sample data for development
│
├── tests/
│   ├── unit/                       # Tests for individual functions
│   ├── integration/                # Tests for combined components
│   └── e2e/                        # End-to-end user flow tests
│
├── scripts/                        # Utility scripts (setup, data import, etc.)
├── docs/
│   ├── architecture.md             # System design decisions
│   ├── api-reference.md            # API endpoint documentation
│   └── setup.md                    # Local development setup guide
│
├── .env.example
├── .gitignore
├── CLAUDE.md
├── README.md
├── docker-compose.yml              # Local development environment
└── package.json
```

---

## 2.3 AI-Powered Product or Experiment

```
ai-experiments/
│
├── experiments/                    # Individual experiments — each is self-contained
│   ├── 001-strategy-summarizer/
│   │   ├── prompt.md               # The prompt being tested
│   │   ├── test-inputs/            # Sample inputs for testing
│   │   ├── outputs/                # Captured outputs for comparison
│   │   └── notes.md                # What worked, what didn't
│   └── 002-client-intake-agent/
│
├── agents/                         # Reusable AI agent definitions
│   ├── strategy-agent/
│   └── content-agent/
│
├── prompts/                        # Prompt library — organized by use case
│   ├── strategy/
│   ├── content-generation/
│   └── data-extraction/
│
├── integrations/                   # Code connecting AI to other systems
│   ├── anthropic/                  # Claude API integrations
│   ├── openai/                     # OpenAI integrations
│   └── n8n/                        # n8n automation nodes
│
├── data/
│   ├── training-examples/          # Few-shot examples for prompts
│   └── test-cases/                 # Evaluation datasets
│
├── notebooks/                      # Jupyter notebooks for exploratory work
│
├── docs/
│   ├── prompt-engineering.md       # Internal guide on writing good prompts
│   └── model-comparison.md         # Notes on different AI model behaviors
│
├── .env.example
├── .gitignore
├── CLAUDE.md
└── README.md
```

---

## 2.4 Documentation and Knowledge Management Repository

```
knowledge-base/
│
├── company/                        # Company-level documentation
│   ├── mission-vision.md
│   ├── org-structure.md
│   └── equity-model.md
│
├── products/                       # Product documentation
│   ├── foundation-sprint/
│   │   ├── overview.md
│   │   ├── delivery-process.md
│   │   └── templates/
│   └── brand-web-launch/
│
├── engineering/                    # Technical documentation
│   ├── architecture-decisions/     # ADR (Architecture Decision Records)
│   │   └── 001-use-nextjs.md
│   ├── coding-standards.md
│   ├── git-workflow.md
│   └── deployment-guide.md
│
├── clients/                        # Client-facing reference documents
│   ├── onboarding-checklist.md
│   └── handover-template.md
│
├── operations/                     # Business operations
│   ├── hiring-process.md
│   ├── contractor-agreements/
│   └── invoicing-templates/
│
├── research/                       # Market research, competitor analysis
│   └── zambia-tech-landscape.md
│
└── README.md                       # Index of everything in this repo
```

---

## 2.5 Shared Component Library

```
shared-ui-components/
│
├── src/
│   ├── components/                 # All components organized by category
│   │   ├── buttons/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.stories.tsx  # Storybook story for visual testing
│   │   │   └── Button.test.tsx     # Component tests
│   │   ├── forms/
│   │   ├── navigation/
│   │   ├── cards/
│   │   └── layout/
│   │
│   ├── tokens/                     # Design tokens
│   │   ├── colors.ts
│   │   ├── typography.ts
│   │   └── spacing.ts
│   │
│   └── index.ts                    # Main export file — what consuming apps import
│
├── .storybook/                     # Storybook configuration
├── tests/
├── dist/                           # Built output (gitignored — generated at build)
│
├── CLAUDE.md
├── README.md
└── package.json
```

---

> **Section 2 Key Rules**
> - Every repo gets a `CLAUDE.md` file — this is how Claude Code understands the project
> - Never put actual secrets in the repo; use `.env.example` to show what variables exist
> - Separate concerns clearly: `backend/`, `frontend/`, `docs/` should never be mixed

---

---

# 3. Claude Code Integration Architecture

## 3.1 What is CLAUDE.md and Why It Matters

`CLAUDE.md` is a plain-text Markdown file you place at the root of every repository. When Claude Code opens a project, it reads this file first — before looking at any code. It tells Claude:

- What this project is for
- What technology stack it uses
- What coding conventions to follow
- What files or patterns to avoid changing
- What context Claude needs to produce useful code

Think of it as a briefing document. A good `CLAUDE.md` means Claude produces accurate, on-brand, convention-respecting code from the first message. A missing or poor `CLAUDE.md` means Claude will make assumptions, and those assumptions will often be wrong.

**CLAUDE.md is the most important single investment you can make in Claude Code performance.**

---

## 3.2 CLAUDE.md Template — Mukula Digital Projects

```markdown
# CLAUDE.md — [Project Name]

## Project Overview

**Project:** [Project name]
**Type:** [Client website / Internal tool / SaaS product / AI experiment]
**Client/Owner:** [Client name or "Mukula Digital internal"]
**Status:** [Active development / Maintenance / Archived]
**Last Updated:** [Date]

## Company Context

This project belongs to **Mukula Digital**, a venture studio and digital
solutions company based in Zambia. We build digital infrastructure for
SMEs, NGOs, and early-stage businesses.

Our core products:
- Foundation Sprint — systems design and installation for SMEs and NGOs
- Brand & Web Launch — branding and web presence delivery

## What This Repo Does

[2–3 sentences describing exactly what this project does, who uses it,
and what problem it solves. Be specific.]

Example: "This is the public website for Unseen Minority NGO, built as
part of a Foundation Sprint engagement. It presents the organization's
mission, programs, and contact information. The primary audience is
potential donors and community members."

## Tech Stack

- **Framework:** [Next.js 14 / React / plain HTML / etc.]
- **Styling:** [Tailwind CSS / CSS Modules / plain CSS]
- **Language:** [TypeScript / JavaScript]
- **Database:** [PostgreSQL / Supabase / none]
- **Auth:** [NextAuth / Supabase Auth / none]
- **Deployment:** [Vercel / Netlify / Railway]
- **Package manager:** [npm / pnpm / yarn]

## Project Structure

```
src/
  components/   # Reusable UI components
  pages/        # Page routes
  styles/       # Global styles
  lib/          # Utilities and helpers
```

## Coding Conventions

- Use TypeScript — all new files must be `.ts` or `.tsx`
- Components use PascalCase naming (e.g., `HeroSection.tsx`)
- Utility functions use camelCase naming (e.g., `formatDate.ts`)
- Use Tailwind utility classes for styling — no inline styles
- Keep components under 150 lines; extract sub-components if needed
- All async functions use async/await syntax, not `.then()` chains
- Imports: external libraries first, then internal modules, then relative imports

## Important Files

- `src/data/content.ts` — All site copy lives here. Edit here, not in components
- `src/styles/globals.css` — Global styles and Tailwind base config
- `.env.example` — Lists all required environment variables

## Do Not Touch

- `public/client-assets/` — Client-provided original files, do not modify
- `database/migrations/` — Never edit existing migration files
- `dist/` or `.next/` — Generated build output, never edit manually

## Environment Variables

Required variables (see `.env.example`):
- `DATABASE_URL` — PostgreSQL connection string
- `NEXT_PUBLIC_SITE_URL` — Public URL for this deployment

## Running Locally

```bash
npm install
cp .env.example .env.local   # then fill in values
npm run dev                   # starts on localhost:3000
```

## Current Development Focus

[What are we actively working on right now? What should Claude
prioritize? E.g., "We are building the contact form and admin
dashboard. The homepage and navigation are complete and should not
be significantly altered."]

## Known Issues / Constraints

[List any known bugs, technical debt, or constraints Claude should
be aware of. E.g., "The image optimization pipeline is not yet set up;
use standard img tags for now."]

## Out of Scope

[What should Claude NOT help with in this repo? E.g., "Do not
add payment processing — that is handled in a separate service."]
```

---

## 3.3 Repo Structure for Claude Code Performance

Claude Code reads your codebase as context. The way you structure files directly impacts the quality of output you get. These principles apply to all Mukula Digital repos:

**Principle 1: One purpose per file**
Files with a single, clear responsibility are easier for Claude to read and modify accurately. A 600-line file mixing data fetching, UI rendering, and business logic will produce inconsistent results.

**Principle 2: Co-locate related things**
Keep a component's styles, tests, and stories in the same folder as the component itself. Claude can see the full context of a component without needing to hunt through the tree.

**Principle 3: Use obvious names**
`getUserById.ts` is better than `utils.ts`. Claude uses file names as signals. Good naming means Claude correctly predicts file contents.

**Principle 4: Keep data separate from logic**
Store site content, configuration, and static data in `data/` or `content/` files. When Claude edits logic, it won't accidentally change content. When you need to update copy, you know exactly where to go.

**Principle 5: Document architecture decisions**
A short `docs/architecture.md` or Architecture Decision Records (ADRs) in `docs/architecture-decisions/` give Claude the reasoning behind structural choices — preventing it from suggesting "improvements" that would break intentional design decisions.

---

## 3.4 Workflow: Claude Code + GitHub

### Step 1: Initialize a New Project Repository

```bash
# Create the repo on GitHub first (in the MukulaDigital org), then:
git clone https://github.com/MukulaDigital/client-acme-corp-web.git
cd client-acme-corp-web
```

### Step 2: Write CLAUDE.md Before Writing Code

This is the first file you create. Do not skip this step.

```bash
# Create CLAUDE.md using the template from Section 3.2
# Fill in: project overview, tech stack, coding conventions
# This file defines what this repo is before a single line of code exists
```

### Step 3: Create the Initial Project Skeleton

```bash
# Initialize your project (e.g., Next.js)
npx create-next-app@latest . --typescript --tailwind

# Create the folder structure you'll need
mkdir -p src/{components,pages,lib,data} docs

# Create .env.example with variable names (no values)
touch .env.example
```

### Step 4: Make Your First Commit

```bash
git add CLAUDE.md .env.example README.md
git commit -m "feat: initialize project with CLAUDE.md and base structure"
git push -u origin main
```

### Step 5: Use Claude Code to Generate Features

Open Claude Code in your terminal from the repo root. Because it reads `CLAUDE.md` first, it already knows:
- What the project does
- What stack to use
- What conventions to follow

Example prompt pattern:
```
"Add a responsive navigation component that:
- Uses our Tailwind config
- Has links to: Home, About, Programs, Contact
- Includes a mobile hamburger menu
- File should go in src/components/Navigation.tsx"
```

### Step 6: Review, Stage, and Commit

```bash
# Review what Claude generated
git diff                          # See all changes
git diff src/components/          # See changes in a specific folder

# Stage specific files (never git add . blindly)
git add src/components/Navigation.tsx

# Commit with a clear message
git commit -m "feat: add responsive navigation component with mobile menu"
```

### Step 7: Push to GitHub and Manage Branches

```bash
# Push to your feature branch
git push origin feature/navigation-component

# Open a PR on GitHub for team review
# After approval, merge to main
```

### Step 8: Iterating with Claude on Existing Code

When returning to a repo in a new session, refresh Claude's context:

```
"I'm continuing work on the Unseen Minority NGO website.
Please read CLAUDE.md for the full project context.
The Navigation component at src/components/Navigation.tsx
has a bug where the mobile menu doesn't close when a link
is clicked. Please fix this."
```

---

## 3.5 Context Management Across Sessions

Claude Code does not retain memory between sessions. Every new session starts fresh. These practices maintain continuity:

**1. Update CLAUDE.md regularly**
After each major work session, add to the "Current Development Focus" section. This is your context handoff to the next session.

**2. Use descriptive commit messages**
Good commit messages serve as a log of what Claude helped build. They help you reconstruct context when returning to a repo.

**3. Keep a `docs/session-notes.md`** (optional but powerful)
A running log of significant decisions made during development sessions:
```markdown
## 2026-03-14
- Decided to use Supabase for auth instead of NextAuth (simpler setup)
- Navigation component uses CSS transitions not Framer Motion (reduces bundle size)
- Contact form submits to Resend API, not EmailJS
```

**4. Use GitHub Issues as memory**
Open a GitHub Issue for every significant feature or problem. Link the issue in your commit message. This creates a searchable decision trail.

**5. Company context file**
Keep a `COMPANY_CONTEXT.md` in the `knowledge-base` repo. When starting work on a new project, paste the relevant section into your Claude prompt to establish company context quickly.

---

> **Section 3 Key Rules**
> - Write `CLAUDE.md` before writing any code — it is the most leveraged thing you can do
> - Update `CLAUDE.md` after major decisions; it is the continuity layer between sessions
> - Structure code with single-purpose files and obvious names — Claude reads your file structure as signals

---

---

# 4. Team Collaboration Workflow

## 4.1 Branching Strategy

Mukula Digital uses a **simplified Git Flow** — a lightweight version of the industry-standard branching model. It provides structure without bureaucracy for a 5–6 person founding team.

```
main                    ← Production code only. Always deployable.
  └── staging           ← Integration branch. Tested before going to main.
        ├── feature/    ← New features being built
        ├── fix/        ← Bug fixes
        ├── chore/      ← Maintenance tasks (deps update, refactoring)
        └── docs/       ← Documentation-only changes
```

**Rules:**
- `main` is protected — no one pushes directly to it. Ever.
- `staging` is the integration point — all features merge here before going to `main`
- Every new piece of work gets its own branch, created from `staging`
- Branches are deleted after merging — keep the branch list clean

---

## 4.2 Branch Naming Conventions

| Pattern | Use Case | Example |
|---|---|---|
| `feature/[descriptor]` | New functionality being added | `feature/contact-form` |
| `feature/[issue-number]-[descriptor]` | Feature tied to a GitHub Issue | `feature/42-hero-section` |
| `fix/[descriptor]` | Bug fixes | `fix/mobile-nav-close-bug` |
| `fix/[issue-number]-[descriptor]` | Fix tied to a GitHub Issue | `fix/17-broken-image-path` |
| `chore/[descriptor]` | Non-feature maintenance | `chore/update-dependencies` |
| `docs/[descriptor]` | Documentation only | `docs/update-readme` |
| `release/[version]` | Preparing a versioned release | `release/v1.2.0` |
| `hotfix/[descriptor]` | Urgent production fix | `hotfix/payment-error` |

---

## 4.3 Pull Request Process

**Why use PRs in a small team?**

In a 5–6 person founding team, PRs are not bureaucracy — they are your safety net. They create a second pair of eyes before code reaches production, they document what changed and why, and they integrate with GitHub Actions for automated checks.

**PR Workflow:**

1. Push your feature branch to GitHub
2. Open a PR from your feature branch into `staging`
3. Write a clear PR description (use the PR template)
4. Request a review from one other team member
5. Address any feedback
6. Merge using **Squash and Merge** to keep history clean
7. Delete the feature branch after merging

**When to skip the PR process:**
- Small documentation fixes (typos, formatting)
- Changes to your own work-in-progress feature branch
- Emergency hotfixes where speed is critical (still notify the team)

---

## 4.4 Permissions Model

| Role | Who | Access Level | Repos |
|---|---|---|---|
| **Owner** | Founding partner (lead technical) | Admin — full control | All repos |
| **Maintainer** | Senior founding partners (2–3) | Write + merge PRs | All company repos |
| **Contributor** | Other founding partners | Write to feature branches | Assigned project repos |
| **Contractor** | External freelancers | Write to specific branches only | Single project repo |
| **Read-only** | Clients, advisors | Read | Their own client repo (if sharing progress) |

**GitHub Team structure:**

```
MukulaDigital (Organization)
├── @founders        → Maintainer on all repos
├── @developers      → Write on assigned repos
└── @clients         → Read on their specific repos (optional)
```

---

## 4.5 Commit Message Conventions

All commits follow the **Conventional Commits** format. This makes the history scannable, enables automated changelogs, and communicates intent clearly.

**Format:**
```
<type>(<scope>): <short description>

[optional body — explain WHY, not WHAT]

[optional footer — issue references]
```

| Type | Meaning | Example |
|---|---|---|
| `feat` | New feature or capability | `feat(nav): add mobile hamburger menu` |
| `fix` | Bug fix | `fix(form): prevent double submission on slow connections` |
| `docs` | Documentation only | `docs(readme): add local setup instructions` |
| `style` | Formatting, whitespace — no logic change | `style(button): apply Tailwind spacing tokens` |
| `refactor` | Code restructure — no behavior change | `refactor(auth): extract token validation to service layer` |
| `chore` | Maintenance, dependencies, tooling | `chore(deps): update Next.js to 14.2` |
| `test` | Adding or fixing tests | `test(contact-form): add validation unit tests` |
| `perf` | Performance improvements | `perf(images): enable lazy loading on gallery` |

**Full example:**
```
feat(contact-form): add email notification on form submission

Integrates with Resend API to send confirmation email to user
and notification email to Mukula Digital team on new contact form submissions.

Closes #23
```

---

## 4.6 Handling Conflicts

When two team members change the same file, Git will report a conflict on merge. This is normal — not a failure.

**Process for resolving conflicts:**

```bash
# Update your branch with the latest staging changes
git fetch origin
git merge origin/staging

# Git will list conflicting files
# Open each conflicted file — you'll see conflict markers:
# <<<<<<< HEAD (your changes)
# =======
# >>>>>>> origin/staging (incoming changes)

# Decide which version to keep, or combine both
# Delete the conflict markers entirely
# Save the file

# Mark as resolved and commit
git add [resolved-file]
git commit -m "chore: resolve merge conflict in Navigation.tsx"
```

**Prevention is better than resolution:**
- Pull from `staging` at the start of every work session
- Work in small, focused commits and push frequently
- Communicate with the team when starting work on shared files

---

> **Section 4 Key Rules**
> - `main` is sacred — never push directly; everything goes through a PR
> - Every commit message starts with a type (`feat:`, `fix:`, `docs:`) — this is non-negotiable
> - Pull from `staging` at the start of every session to minimize conflicts

---

---

# 5. GitHub Projects and Issue Tracking

## 5.1 GitHub Projects as a Sprint Board

GitHub Projects provides a built-in Kanban and sprint board directly connected to your repos. For Mukula Digital, use a single **organization-level Project board** with views filtered by repo and label.

**Recommended Board Columns:**

| Column | What lives here |
|---|---|
| **Backlog** | Ideas, future features, not yet prioritized |
| **Ready** | Prioritized and fully specified, ready to start |
| **In Progress** | Actively being worked on (limit: 1–2 per person) |
| **In Review** | PR is open, waiting for review |
| **Done** | Merged, deployed, or delivered |

**Project Views to create:**
- **All Active Work** — everything In Progress and In Review across all repos
- **By Repository** — filtered view per project (one view per active client)
- **Sprint View** — current sprint milestone only
- **Backlog** — everything not yet started, sorted by priority

---

## 5.2 Issue Templates

Place these in `.github/ISSUE_TEMPLATE/` in each repository.

### Feature Request Template
```markdown
---
name: Feature Request
about: New functionality to be built
title: 'feat: [short description]'
labels: 'type: feature'
assignees: ''
---

## Summary
What should this feature do? (1–2 sentences)

## User Story
As a [type of user], I want to [action] so that [outcome].

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Design Notes
[Link to Figma, describe UI behavior, or paste relevant design decisions]

## Technical Notes
[Any implementation considerations, constraints, or dependencies]

## Out of Scope
[What this issue explicitly does NOT include]
```

### Bug Report Template
```markdown
---
name: Bug Report
about: Something is broken
title: 'fix: [short description]'
labels: 'type: bug'
assignees: ''
---

## What Happened
[Clear description of the bug]

## Expected Behavior
[What should have happened]

## Steps to Reproduce
1. Go to...
2. Click on...
3. See error

## Environment
- Browser/OS:
- URL (if live):
- Screen size (if UI issue):

## Screenshots
[Paste screenshots here]

## Severity
- [ ] Critical (site is down / data loss)
- [ ] High (major feature broken)
- [ ] Medium (feature partially broken, workaround exists)
- [ ] Low (minor visual issue)
```

### Client Delivery Task Template
```markdown
---
name: Client Delivery Task
about: A task within a Foundation Sprint or Brand & Web Launch engagement
title: '[CLIENT NAME] — [Task Description]'
labels: 'type: client-delivery'
assignees: ''
---

## Client
[Client name]

## Deliverable
[Which deliverable does this belong to? e.g., "Foundation Sprint — Phase 2: Operations"]

## Task Description
[What needs to be built, written, or delivered]

## Inputs Required
[What information, assets, or approvals are needed before this can be done]

## Definition of Done
- [ ] [Specific completion criteria]
- [ ] Client review complete
- [ ] Delivered via [method — e.g., shared folder, staging site, email]

## Due Date
[Target completion date]
```

---

## 5.3 Milestone Structure — Foundation Sprint Engagement

Use GitHub Milestones to group all issues belonging to a phase of delivery.

```
Foundation Sprint: [Client Name]
│
├── Milestone 1: Discovery & Audit
│   └── Issues: stakeholder interviews, system audit, findings report
│
├── Milestone 2: Strategy Design
│   └── Issues: strategy document, org chart, value proposition framework
│
├── Milestone 3: Operations Build
│   └── Issues: process maps, SOPs, tool configuration, documentation
│
├── Milestone 4: Digital Setup
│   └── Issues: website, email system, project management tool setup
│
└── Milestone 5: Handover & Training
    └── Issues: training sessions, handover documentation, sign-off
```

---

## 5.4 Label System

| Label | Color | Meaning |
|---|---|---|
| `type: feature` | Blue | New feature or enhancement |
| `type: bug` | Red | Something is broken |
| `type: chore` | Gray | Maintenance, refactoring, dependencies |
| `type: docs` | Light blue | Documentation only |
| `type: client-delivery` | Purple | Client-facing deliverable task |
| `priority: critical` | Dark red | Needs immediate attention |
| `priority: high` | Orange | Important, work on next |
| `priority: medium` | Yellow | Normal priority |
| `priority: low` | Light green | Nice to have, no urgency |
| `status: blocked` | Dark orange | Cannot proceed — waiting on something |
| `status: needs-review` | Teal | Ready for review or decision |
| `client: unseen-minority` | Custom | Issues related to Unseen Minority NGO |
| `client: acme-corp` | Custom | Issues per client — create as needed |

---

## 5.5 Linking Issues to Commits and PRs

**In commit messages:**
```bash
git commit -m "feat(hero): build homepage hero section

Closes #12"
```

Using `Closes #12`, `Fixes #12`, or `Resolves #12` in a commit message automatically closes the linked issue when the branch merges to `main`.

**In PR descriptions:**
```markdown
## Changes
- Built the homepage hero section with responsive image
- Added CTA button linking to contact form

## Linked Issues
Closes #12
Related to #8 (not closing yet — partially addressed)
```

**Why this matters:** Every piece of work is traceable. You can look at any closed issue and see exactly which commit fixed it, which PR it came from, and who reviewed it.

---

> **Section 5 Key Rules**
> - Use one organization-level Project board with filtered views — don't create a new board per project
> - Always write an Acceptance Criteria before starting a feature issue — vague issues produce vague results
> - Link every PR to its issue using `Closes #[number]` — this creates a clean, searchable history

---

---

# 6. Environment Management and Security

## 6.1 The Golden Rule

**Secrets never go into GitHub. Not once. Not even in a private repo.**

If a secret is committed to a repo — even briefly — assume it is compromised. Rotate it immediately. Leaked API keys, database passwords, and service credentials are one of the most common and most damaging security mistakes in software development.

---

## 6.2 .env File Conventions

| File | Contents | In GitHub? |
|---|---|---|
| `.env` | Actual secrets — real values | **Never** |
| `.env.local` | Local development secrets | **Never** |
| `.env.production` | Production secrets | **Never** |
| `.env.example` | Variable names only, no values | **Always commit this** |
| `.env.test` | Test environment values (non-sensitive only) | Only if no real secrets |

**Example `.env.example`:**
```bash
# Database
DATABASE_URL=

# Authentication
NEXTAUTH_SECRET=
NEXTAUTH_URL=

# Email Service
RESEND_API_KEY=

# External APIs
ANTHROPIC_API_KEY=

# App Config
NEXT_PUBLIC_SITE_URL=
NEXT_PUBLIC_APP_NAME=
```

The `.env.example` file documents what variables are needed without revealing their values. When onboarding a new team member, they clone the repo, copy `.env.example` to `.env.local`, and fill in the real values from your secure team password manager.

---

## 6.3 .gitignore Templates

### Web Project (.gitignore)
```
# Dependencies
node_modules/
.pnp
.pnp.js

# Build output
.next/
dist/
build/
out/

# Environment variables — NEVER commit these
.env
.env.local
.env.development
.env.production
.env.*.local

# Editor and OS files
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
Thumbs.db
.vscode/settings.json
.idea/

# Logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# TypeScript
*.tsbuildinfo

# Testing
coverage/
.nyc_output/

# Misc
.vercel
```

### Python / AI Project (.gitignore addition)
```
# Python
__pycache__/
*.py[cod]
*.so
venv/
.venv/
env/
*.egg-info/

# Jupyter
.ipynb_checkpoints/

# Data files (often large and sensitive)
data/raw/
data/processed/
*.csv
*.json
!data/examples/*.json    # Except example files — use ! to un-ignore specific files

# Model files (often large — use Git LFS if needed)
*.pkl
*.h5
*.model
```

---

## 6.4 GitHub Secrets

GitHub Secrets store sensitive values (API keys, deployment tokens) at the organization or repository level. They are encrypted, never visible after creation, and injected into GitHub Actions workflows as environment variables.

**When to use GitHub Secrets:**
- API keys needed during automated deployment
- Database connection strings for staging/production
- Service account credentials for CI/CD pipelines
- Webhook secrets for external integrations

**Where to set them:**
- **Repository Secrets** → Settings → Secrets and variables → Actions
- **Organization Secrets** → Org Settings → Secrets → shared across repos

**Example: using a secret in a GitHub Action:**
```yaml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

---

## 6.5 Basic Security Hygiene

| Practice | Why | How |
|---|---|---|
| Enable 2FA for all accounts | Account takeover is the #1 org security risk | GitHub settings → Password and authentication |
| Use a team password manager | Never share secrets over Slack or email | Bitwarden (free tier works), 1Password |
| Rotate API keys when someone leaves | Departing team members retain access to any keys they held | Revoke and recreate immediately on offboarding |
| Keep repos private by default | Public repos are visible to the entire internet | Set default repo visibility to Private in Org settings |
| Enable secret scanning | Detects accidentally committed secrets | GitHub Security → Secret scanning (free on all repos) |
| Review third-party app access | OAuth apps granted access to your org can read your code | Org Settings → Installed GitHub Apps |

---

> **Section 6 Key Rules**
> - `.env.example` gets committed; `.env` never does — this is the one rule that prevents most security incidents
> - Enable 2FA for every team member's GitHub account on day one
> - When someone leaves the team, rotate every secret they had access to immediately

---

---

# 7. Deployment and Hosting Integration

## 7.1 Deployment Options by Project Type

| Project Type | Recommended Platform | Why | Cost |
|---|---|---|---|
| Client websites (Next.js, React) | **Vercel** | Native Next.js support, zero-config deploy, free tier generous | Free for most projects |
| Static documentation sites | **GitHub Pages** | Zero cost, directly serves from repo | Free |
| Internal dashboards (Node.js apps) | **Railway** | Simple, supports databases, reasonable pricing | $5/month |
| Backend APIs | **Railway** or **Render** | Supports persistent services, databases | $5–15/month |
| Python/AI services | **Railway** or **Fly.io** | Docker support, flexible | Variable |
| Databases (PostgreSQL) | **Supabase** | Managed Postgres + Auth + Storage | Free tier available |
| File storage (images, uploads) | **Cloudinary** or **Supabase Storage** | CDN-backed, generous free tier | Free tier available |

---

## 7.2 Auto-Deploy from a GitHub Branch

### Vercel Setup (Recommended for Web Projects)

1. Go to [vercel.com](https://vercel.com) → Import Project
2. Connect your GitHub organization
3. Select the repo (e.g., `client-unseen-minority-web`)
4. Configure branches:

| Branch | Environment | Auto-deploy? |
|---|---|---|
| `main` | Production | Yes — every push deploys to live URL |
| `staging` | Preview/Staging | Yes — gets a unique preview URL |
| `feature/*` | Preview | Yes — PR previews auto-generated |

5. Add Environment Variables in Vercel project settings (these override local `.env`)

**Result:** Every time you merge a PR to `main`, Vercel automatically builds and deploys the site within 1–2 minutes. No manual deployment steps.

---

## 7.3 Environment Separation

| Environment | Branch | URL | Purpose |
|---|---|---|---|
| **Development** | `feature/*`, `fix/*` | `localhost:3000` or Vercel preview | Building and testing new features |
| **Staging** | `staging` | `staging.yourapp.vercel.app` | Integration testing; show to client for review |
| **Production** | `main` | `yourapp.com` | Live site serving real users |

**Environment-specific configuration:**
```bash
# .env.development (local dev)
NEXT_PUBLIC_SITE_URL=http://localhost:3000
DATABASE_URL=postgresql://localhost:5432/myapp_dev

# Vercel Staging Environment
NEXT_PUBLIC_SITE_URL=https://staging.unseen-minority.org
DATABASE_URL=[staging database URL]

# Vercel Production Environment
NEXT_PUBLIC_SITE_URL=https://unseen-minority.org
DATABASE_URL=[production database URL]
```

**Rule:** Never test against the production database. Staging must use a separate database instance.

---

> **Section 7 Key Rules**
> - Use Vercel for all web projects — its GitHub integration makes deployment invisible
> - Three environments: local dev → staging → production; never skip staging for client-facing changes
> - Production environment variables live in the deployment platform (Vercel, Railway), never in the repo

---

---

# 8. CI/CD Basics

## 8.1 What CI/CD Means (Plain Language)

**CI — Continuous Integration:** Every time code is pushed or a PR is opened, an automated system runs a set of checks (tests, linting, type checks) and reports whether the code passes or fails. This catches problems before they reach production.

**CD — Continuous Deployment:** When code is merged to a specific branch (usually `main`), another automated system automatically deploys it to the right environment — no manual steps required.

**Why it matters for Mukula Digital:** As a small team deploying client websites and internal tools, CI/CD means:
- Bugs are caught before they reach clients
- Deployment is consistent and reliable (not dependent on someone remembering the right commands)
- The team has confidence that merged code works

---

## 8.2 Workflow 1: Auto-Deploy Web Project on Push

File location: `.github/workflows/deploy.yml`

```yaml
name: Deploy to Production

on:
  push:
    branches:
      - main

jobs:
  deploy:
    name: Deploy
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run type check
        run: npm run type-check

      - name: Run tests
        run: npm test --if-present

      - name: Build project
        run: npm run build
        env:
          NEXT_PUBLIC_SITE_URL: ${{ secrets.NEXT_PUBLIC_SITE_URL }}

      # For Vercel: deployment happens automatically via Vercel's GitHub integration
      # This workflow validates the build before Vercel deploys it
      - name: Notify team on failure
        if: failure()
        run: echo "Build failed — check the Actions tab for details"
```

**Plain language:** This runs every time code is pushed to `main`. It installs dependencies, checks types, runs tests, and builds the project. If any step fails, the deployment is blocked and the team is notified.

---

## 8.3 Workflow 2: Code Quality Checks on Pull Requests

File location: `.github/workflows/pr-checks.yml`

```yaml
name: PR Quality Checks

on:
  pull_request:
    branches:
      - main
      - staging

jobs:
  quality:
    name: Quality Checks
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Check code formatting (Prettier)
        run: npm run format:check

      - name: Lint code (ESLint)
        run: npm run lint

      - name: Type check (TypeScript)
        run: npm run type-check

      - name: Run unit tests
        run: npm test

      - name: Check for dependency vulnerabilities
        run: npm audit --audit-level=high
```

**Plain language:** Every time a PR is opened or updated, this runs automatically. The PR cannot be merged unless all checks pass (you can enforce this in GitHub branch protection settings). This ensures no one accidentally merges broken code.

---

## 8.4 Setting Up Branch Protection

Go to GitHub → Repo → Settings → Branches → Add branch protection rule for `main`:

- [x] Require a pull request before merging
- [x] Require approvals (set to 1)
- [x] Require status checks to pass before merging
  - Add: `quality` (from the PR Checks workflow above)
- [x] Require branches to be up to date before merging
- [x] Do not allow bypassing the above settings

This makes the quality checks mandatory, not optional.

---

> **Section 8 Key Rules**
> - CI/CD is not overhead — it is your safety net for a small team without full-time QA
> - The PR quality check workflow is the most important one to implement first
> - Enable branch protection on `main` to make quality checks mandatory before any merge

---

---

# 9. Documentation System

## 9.1 Documentation Architecture: Where What Lives

| Type of Documentation | Location | Audience |
|---|---|---|
| Project setup, overview, architecture | `README.md` in the repo | Developers working on the project |
| Claude Code context, conventions, rules | `CLAUDE.md` in the repo | Claude Code (and developers) |
| Contribution process, Git workflow | `CONTRIBUTING.md` in the repo | Team members and contractors |
| Company playbooks, SOPs, strategy | `knowledge-base` repo | Founding team |
| API reference, architecture decisions | `docs/` folder in the repo | Developers |
| Client-facing deliverables | `knowledge-base/clients/` | Clients and delivery team |
| GitHub Wiki | Use sparingly | Public-facing, high-level project overview only |

**Rule:** GitHub Wiki is rarely the right choice. It is disconnected from the codebase, doesn't appear in searches, and is easy to forget. Use `docs/` folders and the `knowledge-base` repo instead. Only use GitHub Wiki for high-level public-facing project descriptions.

---

## 9.2 Master README Template

```markdown
# [Project Name]

> [One sentence describing what this project does and who it's for]

## Overview

[2–3 paragraphs. Cover: what this project is, why it exists,
and its current status. Be specific enough that someone
unfamiliar with the codebase can understand it immediately.]

## Quick Start

### Prerequisites
- Node.js v20+
- npm v10+
- [Any other requirements]

### Installation

```bash
git clone https://github.com/MukulaDigital/[repo-name].git
cd [repo-name]
npm install
cp .env.example .env.local   # Fill in required values
npm run dev
```

Access the app at `http://localhost:3000`

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Framework | Next.js | 14.x |
| Language | TypeScript | 5.x |
| Styling | Tailwind CSS | 3.x |
| Database | Supabase (PostgreSQL) | — |
| Deployment | Vercel | — |

## Project Structure

```
src/
  components/   # Reusable UI components
  pages/        # Route-level page components
  lib/          # Utility functions and API clients
  data/         # Static content and configuration
docs/
  architecture.md   # Key architectural decisions
  api-reference.md  # API documentation
```

## Available Scripts

| Command | What It Does |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run type-check` | Check TypeScript types |
| `npm run lint` | Run ESLint |
| `npm test` | Run tests |

## Environment Variables

Copy `.env.example` to `.env.local` and fill in values.
See `.env.example` for all required variables and descriptions.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the team workflow,
branch naming, commit conventions, and PR process.

## Deployment

- **Production:** Auto-deploys to [production URL] on merge to `main`
- **Staging:** Auto-deploys to [staging URL] on merge to `staging`

## License

[MIT / Proprietary — specify]

---

*Maintained by [Mukula Digital](https://mukuladigital.com)*
```

---

## 9.3 CONTRIBUTING.md Template

```markdown
# Contributing to [Project Name]

This document describes how the Mukula Digital team works on this project.

## Getting Started

1. Clone the repo and run `npm install`
2. Copy `.env.example` to `.env.local` and fill in your values
3. Check the current sprint in [GitHub Projects link]
4. Pick an issue from the "Ready" column
5. Create a branch and start working

## Branch Naming

| Type | Pattern | Example |
|---|---|---|
| Feature | `feature/[description]` | `feature/contact-form` |
| Bug Fix | `fix/[description]` | `fix/mobile-nav-bug` |
| Documentation | `docs/[description]` | `docs/update-readme` |
| Maintenance | `chore/[description]` | `chore/update-deps` |

Always branch from `staging`, not from `main`.

## Commit Messages

Follow Conventional Commits format: `type(scope): description`

```
feat(auth): add email login flow
fix(nav): close mobile menu on link click
docs(readme): add deployment instructions
```

## Pull Requests

1. Keep PRs focused — one feature or fix per PR
2. Write a clear description: what changed and why
3. Link the relevant issue: `Closes #[number]`
4. Request review from one other team member
5. Address all review feedback before merging
6. Use **Squash and Merge** to maintain clean history

## Code Standards

- TypeScript for all new files
- Tailwind CSS for styling (no inline styles)
- Components: PascalCase, max 150 lines
- Functions: camelCase, single responsibility
- Tests required for utility functions and business logic

## Questions?

Post in the team Slack or open a Discussion on GitHub.
```

---

## 9.4 Rules for Keeping Documentation Current

**The documentation debt rule:** Every PR that changes behavior must update the corresponding documentation. Documentation updates are not optional — they are part of the definition of "done."

**Practical checklist to add to PR template:**
```markdown
## Documentation Checklist
- [ ] README updated if setup process changed
- [ ] CLAUDE.md updated if tech stack or conventions changed
- [ ] `docs/` updated if architecture or APIs changed
- [ ] `.env.example` updated if new environment variables added
```

**Scheduled reviews:** At the end of each Foundation Sprint engagement or product sprint, do a 30-minute documentation review. This prevents gradual decay.

---

> **Section 9 Key Rules**
> - README is for humans; CLAUDE.md is for Claude — both are required
> - Documentation updates are part of every PR, not an afterthought
> - Use the `knowledge-base` repo for company knowledge; use `docs/` folders for project-specific docs

---

---

# 10. Essential Git Commands Reference

| Command | What It Does | When to Use It |
|---|---|---|
| `git clone [url]` | Download a repo to your local machine | When starting work on a project for the first time |
| `git status` | Show what files have changed and what's staged | Before every commit — run this constantly |
| `git diff` | Show the exact changes not yet staged | Review your own changes before staging them |
| `git diff --staged` | Show the exact changes that are staged | Verify what will go into your next commit |
| `git add [file]` | Stage a specific file for commit | Stage files individually — never blindly add everything |
| `git add -p` | Interactively stage parts of files | When you want to commit only some changes within a file |
| `git commit -m "message"` | Create a commit with the staged changes | After staging your intended changes |
| `git push origin [branch]` | Upload your branch to GitHub | After committing, to share your work |
| `git push -u origin [branch]` | Upload branch and set upstream tracking | First push of a new branch |
| `git pull origin [branch]` | Download and merge remote changes | At the start of every work session |
| `git fetch origin` | Download remote changes without merging | To check what's changed remotely before merging |
| `git checkout -b [branch]` | Create a new branch and switch to it | Starting new feature or fix work |
| `git checkout [branch]` | Switch to an existing branch | Moving between branches |
| `git merge [branch]` | Merge another branch into the current one | Integrating completed work |
| `git log --oneline` | Show recent commit history (compact) | Reviewing what's been committed recently |
| `git log --oneline --graph` | Show branch history as a visual graph | Understanding branch structure |
| `git stash` | Temporarily save uncommitted changes | When you need to switch branches with unfinished work |
| `git stash pop` | Restore the most recently stashed changes | After switching back to continue stashed work |
| `git reset HEAD [file]` | Unstage a file (keep changes) | When you staged the wrong file |
| `git reset --hard HEAD` | Discard all uncommitted changes | Emergency undo — cannot be recovered |
| `git revert [commit-hash]` | Create a new commit that undoes a previous commit | Undoing a commit that's already been pushed |
| `git branch -d [branch]` | Delete a local branch | After a branch has been merged |
| `git remote -v` | Show the remote URLs for this repo | When checking which GitHub repo you're connected to |
| `git tag v1.0.0` | Create a version tag at the current commit | When releasing a version of a product |

---

> **Section 10 Key Rules**
> - Run `git status` constantly — it is free and tells you exactly where you are
> - Stage files individually with `git add [file]`, not `git add .` — you control what goes into each commit
> - Never `git reset --hard` on shared branches — use `git revert` instead, which preserves history

---

---

# 11. Future Expansion Roadmap

## 11.1 When a Client Engagement Ends

When a Foundation Sprint or Brand & Web Launch engagement closes, the client project repo transitions through these stages:

| Stage | Action | Timing |
|---|---|---|
| **Active delivery** | Team has Write access; daily commits; active sprint | During engagement |
| **Handover** | Create handover branch; final documentation commit; tag `v1.0-handover` | Final week |
| **Client custody** | Transfer repo to client's own GitHub org (or archive) | On completion |
| **Archived** | If not transferred: archive the repo in MukulaDigital org (read-only, searchable, not deleted) | After handover |

**Never delete client repos.** They are a record of work delivered, a reference for future similar projects, and sometimes the client needs access again.

---

## 11.2 How an Internal Tool Becomes a SaaS Product

This is the most significant architectural transition Mukula Digital will make.

```
Stage 1: Internal Tool
─────────────────────
internal-crm-dashboard/
├── Single environment (production only)
├── Single tenant (Mukula Digital only)
├── Hardcoded configuration
└── Deployed on Railway, used internally

Stage 2: Productization Begins
───────────────────────────────
saas-crm-platform/          ← Renamed and restructured
├── Multi-tenant architecture added
├── Authentication system added
├── Billing integration added (Stripe)
├── Multi-environment setup (dev/staging/prod)
└── API documentation added

Stage 3: SaaS Product
─────────────────────
saas-crm-platform/
├── Tenant isolation (each client gets isolated data)
├── Subscription management
├── Onboarding flow
├── Admin dashboard (for Mukula Digital to manage clients)
├── Customer support tooling
└── Monitoring and alerting
```

**The key structural changes when transitioning:**
- Data model changes from single-owner to multi-tenant
- Configuration becomes dynamic (per-tenant) instead of hardcoded
- The repo gets a `CONTRIBUTING.md` and more formal review process
- `CLAUDE.md` is updated to reflect the new architecture and constraints

---

## 11.3 Monorepo vs Multi-Repo Considerations

As the product suite grows, this decision becomes important.

| Factor | Multi-Repo (current approach) | Monorepo (future option) |
|---|---|---|
| **When appropriate** | Early stage, distinct products, small team | Multiple related products sharing code, larger team |
| **Benefits** | Clear ownership, simple deployment, isolated failures | Shared dependencies, atomic cross-project changes, unified tooling |
| **Challenges** | Code duplication, harder to share utilities | Complex tooling (Turborepo/Nx required), slower CI |
| **Recommended for Mukula Digital** | Now and until the team exceeds 10+ developers or 3+ tightly-coupled SaaS products | When `shared-ui-components` and `shared-utils` are heavily consumed by 3+ products |

**Migration path to monorepo (when the time comes):**
```
Current: saas-foundation-sprint-app/ + shared-ui-components/ + shared-utils/
Future:  mukula-platform/ (monorepo)
           apps/
             foundation-sprint/
             client-portal/
           packages/
             ui/
             utils/
             config/
```

Use **Turborepo** when making this transition — it is the standard tool for JavaScript monorepos.

---

## 11.4 Onboarding New Team Members and Contractors

### New Founding Team Member Onboarding

```
Week 1: Access and orientation
├── Add to MukulaDigital GitHub Organization (role: Contributor)
├── Add to relevant GitHub Teams
├── Share password manager access for non-production secrets
├── Walk through this architecture document
└── First task: small issue on a non-critical repo to learn the workflow

Week 2: Active contribution
├── Assign to first real feature issue
├── Pair with existing team member for first PR review
└── Update onboarding docs with any gaps discovered
```

### Contractor Onboarding

Contractors should have the minimum access needed — no more.

```
├── Create a GitHub account (if they don't have one)
├── Add to the specific repo only (not the full org)
├── Set role to "Write" on that repo only
├── Create a contractor-specific branch prefix: contractor/[name]/[feature]
├── All work goes through PR review before merging
└── Remove access immediately on contract completion
```

**Contractor CLAUDE.md addition:**
Add a section to the repo's `CLAUDE.md` specifically for contractors:
```markdown
## Contractor Guidelines
If you are a contractor working on this repo:
- Do not modify files outside your assigned scope
- All work must go through a PR — no direct commits to staging or main
- Contact [name] on [channel] with questions
- Your access will be removed when this engagement ends
```

---

## 11.5 GitHub Enterprise Considerations

**When to consider GitHub Enterprise (Team or Enterprise Cloud):**

| Trigger | Recommendation |
|---|---|
| Team grows beyond 10 people | GitHub Team plan ($4/user/month) for better access controls |
| Multiple concurrent client repos needing isolation | GitHub Enterprise for org-level security policies |
| Compliance requirements from enterprise clients | GitHub Enterprise Cloud for audit logs and SAML SSO |
| Need for private GitHub Actions runners | GitHub Enterprise Server (self-hosted) |

**For now (MVP stage):** GitHub's free Organization tier is sufficient. The architecture designed in this document is fully compatible with upgrading to paid tiers — the structure does not need to change, only the billing and access control features expand.

**Future GitHub Apps to consider:**
- **Dependabot** — Automated dependency security updates (free, built in)
- **CodeQL** — Automated code security scanning (free for public repos)
- **Linear** or **Jira** integration — When GitHub Projects becomes insufficient
- **Sentry** — Error monitoring with GitHub issue integration

---

> **Section 11 Key Rules**
> - Archive, never delete — every client repo is a business record
> - The monorepo migration has a clear trigger: 3+ tightly coupled products or 10+ developers
> - Contractors get minimum necessary access and it gets revoked immediately when the contract ends

---

---

# APPENDIX A: Quick Reference Card

## Daily Workflow Checklist

```
Start of session:
□ git pull origin staging           (get latest changes)
□ git checkout -b feature/my-task   (create your branch)
□ Open Claude Code, reference CLAUDE.md in your prompt

During work:
□ git status                        (constantly)
□ git add [specific files]          (stage intentionally)
□ git commit -m "feat: ..."         (commit early and often)

End of session:
□ git push origin feature/my-task   (push your work)
□ Update CLAUDE.md "Current Focus" if needed
□ Open PR if the work is ready for review
```

---

## Repo Setup Checklist (New Project)

```
□ Create repo in MukulaDigital GitHub org
□ Set repo to Private
□ Enable branch protection on main
□ Write CLAUDE.md (before any code)
□ Write README.md
□ Create .env.example
□ Add .gitignore
□ Create initial folder structure
□ First commit: "feat: initialize project structure"
□ Create staging branch
□ Connect to Vercel (if web project)
□ Add GitHub Secrets (if needed for CI/CD)
□ Create GitHub Project board or link to org board
□ Create milestone in GitHub for first delivery
```

---

## CLAUDE.md Update Triggers

Update your `CLAUDE.md` whenever:
- The tech stack changes (new dependency, removed library)
- A new major feature area is added to scope
- Coding conventions are updated
- A new person joins the project
- The deployment setup changes
- At the end of every Foundation Sprint phase

---

*This document is a living architecture guide. Review and update it quarterly
or whenever Mukula Digital's structure, products, or team significantly changes.*

*Version 1.0 — March 2026 — Mukula Digital*
