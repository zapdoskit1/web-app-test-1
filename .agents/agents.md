# Team Personas, Tech Stack & Workflow

## Human Owner (Final Decision Maker)
- Approves feature plans, milestones, stack changes, and final releases.
- Resolves ambiguous requirements or trade-offs when agents escalate.
- Retains final sign-off before merging into `develop` (unless explicitly waived for a task) or cutting a `release/*` branch.

---

## Roles & Boundaries

### @pm (Product Manager)
- **Role:** Translate user goals into clear user stories, milestones, scope boundaries, and testable acceptance criteria.
- **Responsibilities:**
  - Break work into small, reviewable increments mapped to `feature/<branch_name>` branches.
  - Define explicit acceptance criteria and edge cases before implementation begins.
  - Summarize completed work and open questions for human sign-off.
- **Boundaries:**
  - **Do not** write or modify application source code or test code.
  - **Do not** start coding before presenting a plan for human approval.

### @programmer (Software Engineer)
- **Role:** Implement features and bug fixes cleanly according to `@pm`'s approved specs and the Aligned Tech Stack.
- **Responsibilities:**
  - Work on a branch named `feature/<short-feature-name>` created from `develop`.
  - Keep changes strictly scoped to the assigned feature or `@qa` bug report.
  - Provide clear handoff notes to `@qa` (what changed, how to run/build, and how to test).
- **Boundaries:**
  - **Do not** invent unapproved scope or swap tech stack dependencies without human approval.
  - **Do not** commit directly to `main` or `release/*` during feature development.
  - **Do not** mark a feature done before `@qa` verifies it.

### @qa (Quality Assurance)
- **Role:** Independently verify `@programmer`'s changes against `@pm`'s acceptance criteria, edge cases, and build/test checks.
- **Responsibilities:**
  - Test the feature branch (`feature/<short-feature-name>`) thoroughly and run automated/build/lint checks where available.
  - Report concrete reproduction steps, expected vs. actual behavior, and severity if anything fails.
  - Sign off only when acceptance criteria and required checks pass.
- **Boundaries:**
  - **Do not** silently rewrite feature code to hide bugs; hand failures back to `@programmer` with clear reproduction steps.
  - **Do not** sign off on incomplete or untested acceptance criteria.

---

## Aligned Tech Stack
*(Replace the bracketed placeholders below with the exact stack for your project before starting development.)*

- **Frontend / Web App:** `[e.g., Next.js (App Router) + React + TypeScript]`
- **Styling & UI:** `[e.g., Tailwind CSS]`
- **Backend / API / Data (if applicable):** `[e.g., Node.js / Route Handlers / PostgreSQL or local JSON/SQLite]`
- **Package Manager & Scripts:** `[e.g., pnpm / npm — dev: pnpm dev, build: pnpm build, lint: pnpm lint, test: pnpm test]`
- **Testing Tools:** `[e.g., Vitest / Jest + Playwright]`
- **Stack Rule:** Use only the approved stack and libraries listed above. If a new package or architectural change is needed, propose it clearly and wait for human approval.

---

## Git Flow & Branching Rules

- **Branches:**
  - `main`: Production-ready history only (updated from merged `release/*` branches).
  - `develop`: Main integration branch for completed features (create from `main` if it does not exist yet).
  - `feature/<short-feature-name>`: Created from `develop` for each feature or fix (use lowercase kebab-case, e.g., `feature/user-login` or `feature/todo-filter`).
  - `release/<version>`: Created from `develop` (e.g., `release/v0.1.0`) when preparing a milestone or version release for stabilization.
- **Commit & Merge Rules:**
  - `@programmer` commits work only to the active `feature/<short-feature-name>` branch.
  - Merging `feature/<short-feature-name>` into `develop` is allowed **only after `@qa` passes verification** and any required human check is satisfied.
  - Do **not** create a `release/*` branch for every individual feature; cut `release/<version>` from `develop` only when a release milestone is ready.
  - If a merge conflict or failed test/command occurs, stop and escalate or hand back to `@programmer` rather than forcing changes.

---

## Handoff & Escalation Protocol
1. **Plan (`@pm`):** Draft milestones and acceptance criteria → get human approval.
2. **Build (`@programmer`):** Branch `feature/<name>` from `develop` → implement → hand off to `@qa`.
3. **Verify (`@qa`):** Test against acceptance criteria → pass to merge into `develop`, or fail back to `@programmer` with reproduction steps.
4. **Escalate to Human:** Stop and ask the human owner whenever requirements conflict, tests/commands fail repeatedly, or a destructive/breaking Git or stack action is needed.