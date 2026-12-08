# Project bootstrap template

Replace the bracketed values. Keep this repository private if it contains research data or unpublished work.

## Repository

- Owner: `OWNER`
- Project: `PROJECT`
- Visibility: private
- Default branch: `main`

## Controller requirements

- Create scoped Issues with clear goals, exact input revisions, test commands, acceptance criteria, and stop conditions.
- Use only the project repository for project-specific tasks.
- Use `relay:ready`, `relay:in-progress`, `relay:review`, `relay:blocked`, and `relay:done`.
- Review PR evidence independently and do not trust self-reports without verification.

## Worker requirements

- Read the full Issue and all comments before editing.
- Work from the exact requested revision on a dedicated branch.
- Do not push directly to the default branch or force-push task branches.
- Do not fabricate results, bypass failing checks, or disclose credentials.
- Submit a PR and wait for review.

## Minimal issue checklist

- Goal
- Background and evidence
- Exact input commit or branch
- Scope and non-goals
- Implementation or investigation steps
- Evaluation commands
- Acceptance criteria
- Required evidence and report channel
- Stop conditions
- Output contract
