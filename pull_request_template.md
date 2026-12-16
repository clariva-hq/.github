<!-- Default template for teapotintelligence repos that have no template of their own (see STANDARDS.md, rule 1). -->
## Summary
<!-- What does this PR change, and why? One or two sentences a reviewer can read first. -->

## Type of change
- [ ] Feature
- [ ] Bug fix
- [ ] Refactor (no behaviour change)
- [ ] Docs only
- [ ] CI / tooling
- [ ] Dependency update

## Related
<!-- Backlog item, decision, issue or earlier PR. Write "None" if there is none. -->

## What changed
-

## How it was tested
<!-- Commands run and their results. Say what was NOT tested, and why. -->
- [ ] Lint:
- [ ] Unit tests and coverage (at least 90%, or 90% of changed lines):
- [ ] Manual check:

## Risk and impact
<!-- Fill in each line, or write "None". -->
- **Breaking changes:**
- **Security / privacy:**
- **Cost:**

## Deployment and rollback
- Deploy steps:
- Rollback:

## Checklist
- [ ] The branch is not `main`, and the title says what the PR does (`feat:`, `fix:`, `chore:`, `docs:`)
- [ ] No secrets, keys or tokens in code, config, logs or this description
- [ ] Tests added or updated for changed code
- [ ] Every external dependency this PR adds, changes or touches (model, API, SDK, Action, image, runtime) is not
      deprecated, has no shutdown within 12 months (6 for one already in use), and the check is written down
      ([STANDARDS.md](https://github.com/teapotintelligence/.github/blob/main/STANDARDS.md#10-no-deprecated-dependencies-live-paths-are-checked), rule 10), or N/A
- [ ] A new live path that depends on a third party has a scheduled real-request check and reports failures to the
      error tracker (rule 10), or N/A
- [ ] The design follows SOLID ([STANDARDS.md](https://github.com/teapotintelligence/.github/blob/main/STANDARDS.md#9-design-solid-principles), rule 9), or N/A: docs, config or a script
- [ ] Docs updated if behaviour or setup changed
- [ ] CI is green and the Claude review has been read
