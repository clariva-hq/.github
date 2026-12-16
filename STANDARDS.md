# Engineering standards (Teapot Intelligence)

These rules apply to **every repository in the teapotintelligence organisation**, new and existing. Adopted 2026-11-18.

> **Company rename (2026-12-16).** The company was renamed from **Clariva** to **Teapot Intelligence**, and this GitHub
> org from `clariva-hq` to `teapotintelligence` (GitHub redirects the old repo URLs). Docs and links were updated in
> every repo. **The old name stays on purpose** where a live system depends on it: server paths (`/opt/clariva`),
> Docker names, cron files, bundle IDs, an HTTP header, npm package names, a CI runner label. Each repo lists its kept
> names in its main agent doc (`AGENTS.md`, `PLAN.md` or `handoff/PROJECT_STATE.md`). Dated logs and decision records
> keep the name that was true at the time. A "Clariva" anywhere else was missed: rename it on your next branch.

- A new repo isn't ready until it meets all of them.
- An existing repo that is missing one gets it on its next feature branch.
- Each repo implements the rules in its own files, because toolchains differ; the table under each rule shows how.

## The rules

### 1. PR template
Every repo has `.github/pull_request_template.md`, and every PR fills it in. Sections:
- summary;
- type of change;
- related items;
- what changed;
- how it was tested, **and what wasn't**;
- risk and impact;
- deploy and rollback;
- checklist.

Repos add sections for their stack (e.g. API/SSE risk for the backend, licensing for content). The template in this
repo is the fallback for repos that don't have their own.

### 2. Branch rules
- A GitHub ruleset on `main`:
  - changes only through a pull request;
  - the required CI checks must pass;
  - no force-push;
  - no deletion.
- Locally, the pre-commit `no-commit-to-branch` hook blocks commits on `main`.
- Work happens on feature branches (`feat/…`, `fix/…`, `chore/…`, `docs/…`).
- Keep the ruleset in the repo as `.github/rulesets/protect-main.json`, so it is reviewable and easy to re-apply.

### 3. `main` is the default branch

### 4. Claude reviews every PR
- **Workflow:** `.github/workflows/claude-review.yml` (`anthropics/claude-code-action`).
- **When it runs:**
  - when a PR is opened, reopened or marked ready;
  - again when the `claude-review` label is added;
  - never on draft or bot PRs.
- **Setup:** the Claude GitHub App is installed on the repo, and the `CLAUDE_CODE_OAUTH_TOKEN` org secret is available to it.
  The repo also needs the `claude-review` label, which GitHub doesn't create on its own:
  `gh label create claude-review -R teapotintelligence/<repo> --color 25076d --description "Re-run the Claude review"`.
- A human still reviews and merges. Claude's review is advice, not an approval.

### 5. CI/CD
GitHub Actions on every pull request and every push to `main`:
- lint and format check;
- unit tests with coverage (rule 7);
- secret scan with gitleaks, over the full history;
- Dependabot for dependencies and for GitHub Actions: weekly, grouped into one PR per ecosystem.

Deploy and release (CD) is a workflow once the repo ships something. Anything that creates cloud cost is run by the owner.

### 6. Latest linters
Use the current release, pinned in pre-commit and CI, and kept current by Dependabot and `pre-commit autoupdate`.

| Stack | Lint and format |
|---|---|
| Python | ruff (`ruff check`, `ruff format`) |
| TypeScript / web | biome |
| React Native | ESLint + Prettier, or biome |
| Swift | swift-format (with Xcode) or SwiftLint |

### 7. Unit tests, at least 90% coverage
- Unit tests for all code, with at least **90% coverage, enforced in CI**: the job fails below 90%.
- A repo below 90% today:
  - must cover at least 90% of the **changed lines** in every PR (e.g. `diff-cover`);
  - has a total floor that only goes up, tracked in its backlog until it reaches 90%.
- UI views may be excluded when the repo documents that decision. Everything else counts.

| Stack | Coverage tool |
|---|---|
| Python | pytest-cov (`--cov-fail-under`), diff-cover |
| Swift | Xcode coverage (`xccov`) with a gate script |
| TypeScript / React Native | Jest or Vitest coverage thresholds |

### 8. Mobile app rules
Repos with a mobile app also follow [MOBILE.md](MOBILE.md): no magic numbers in UI code, Dynamic Type, every
screen size on iOS and Android, accessibility basics. Each app repo links MOBILE.md from its `AGENTS.md`.

### 9. Design: SOLID principles
Long-lived application code (apps, services, shared packages and libraries) follows the SOLID principles (adopted
2026-12-05). They keep code easy to change, test and reuse across brands. Simple scripts, one-off migrations,
config and docs are out of scope.

| Principle | In practice |
|---|---|
| **S**ingle responsibility | A module, class or function has one reason to change. Keep I/O, business rules and UI apart. |
| **O**pen/closed | Add behaviour by adding code (a new implementation, a config entry, a brand setting), not by growing `if`/`switch` chains in existing code. |
| **L**iskov substitution | Any implementation of an interface can replace another without surprises: same inputs, same errors, same guarantees (e.g. a fake LLM or client in tests). |
| **I**nterface segregation | Small, focused interfaces. Callers depend only on what they use. |
| **D**ependency inversion | Code depends on abstractions (protocols, interfaces, injected clients and containers), not on concrete services, so they can be swapped and faked in tests. |

Apply them with judgement:
- In Python and TypeScript, small focused modules and functions, injected dependencies and typed protocols or
  interfaces count. Don't add class hierarchies or interfaces with one implementation only to "look SOLID".
- Each repo says how SOLID maps to its architecture in its `AGENTS.md` (for example: Clean Architecture layers on
  iOS; API routes, services and an injected container in the backend; a shared client package for app and website).
- The Claude review (rule 4) checks for SOLID problems, and the PR checklist asks for it.

### 10. No deprecated dependencies; live paths are checked
Adopted 2026-12-13, after a model shutdown announced months ahead took a live product down and no alert fired.

Applies to anything external: an AI model, an API or API version, an SDK or library, a GitHub Action, a base image, a
runtime (Node, Python, iOS/Android API level), a cloud service. Check the provider's deprecations or end-of-life page.

- **Choosing something (new, or a version change):** it must not be deprecated, and its announced shutdown or
  end-of-life date, if any, must be at least 12 months away. Otherwise pick the replacement the provider names, or
  another current option. (A runtime or image with a published end of life two years out is fine.)
- **Something already in use:** replace it once it is deprecated or its shutdown is less than 6 months away, and in
  any case before that date. A change that touches it is the time to check; the scheduled checks below catch the rest.
- **Write the check down** where the choice lives (the config or env file, or the decision log): what was checked,
  where, when, and any shutdown date already known.
- **Every live path that depends on a third party is tested end to end on a schedule**, not only by health checks:
  a scheduled workflow sends one real request (for example one real chat question a day) and fails loudly. A
  health check sees our server; only a real request sees the key, the model, the budget and the data.
- **Failures of an external dependency are reported** to the error tracker, not only logged.
- Automatic tracking of announced deprecations (an inventory, a regular check, reminders ahead of shutdown dates)
  is planned in each repo's backlog.

## Who changes what
- **Files in a repo** (workflows, configs, templates, docs) change through a PR, like any code.
- **GitHub settings** are changed by an org owner: rulesets, default branch, app installs, secrets and repo visibility.

## Checklist for a new repo
- [ ] `main` is the default branch, and the ruleset from `.github/rulesets/protect-main.json` is applied
- [ ] `.github/pull_request_template.md`
- [ ] `.github/workflows/ci.yml` (lint, tests with the 90% gate, gitleaks) and `.github/dependabot.yml` (grouped)
- [ ] `.github/workflows/claude-review.yml`, the Claude GitHub App given access, and the token secret available
- [ ] `.pre-commit-config.yaml` (no commits on `main`, gitleaks, the stack's linter)
- [ ] A README with setup, test and lint commands
- [ ] The ruleset's required checks match the CI job names
- [ ] Mobile apps: `AGENTS.md` links [MOBILE.md](MOBILE.md)
- [ ] `AGENTS.md` says how SOLID applies to the repo (rule 9), and the Claude review prompt checks for it
- [ ] Every external model, API, SDK and service checked against its deprecations page, with the check written down;
      a scheduled end-to-end check for each live path that depends on a third party (rule 10)

Repos with no code (like this one) need rules 1–5, with gitleaks as the only CI check.

## Changing these rules
Open a PR here. Say what changes and why, and which repos need updating.

Existing repos adopt a new or changed rule on their **next feature branch** (see the top of this file), and the PR
that adds it lists those repos. For rule 9 that means: the repo's `AGENTS.md` says how SOLID maps to its
architecture, its Claude review prompt checks for SOLID, and its own PR template (if it has one) carries the SOLID
checklist item.
