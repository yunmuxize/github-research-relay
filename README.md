# GitHub Research Relay

A small, generic control-plane contract for coordinating research and engineering work through GitHub Issues and Pull Requests.

## Repository role

This repository is a public workflow hub. It contains only generic protocol documents and templates. Do not publish private research data, unpublished manuscripts, credentials, internal host addresses, or project-specific Issues here.

## Core protocol

- A Controller creates a scoped task Issue in the project repository, labels it `relay:ready`, and posts `<!-- relay:attempt attempt=1 -->`.
- A Worker claims one ready Issue, executes the documented scope, and submits a PR.
- The Controller reviews the PR and transitions the Issue to `relay:done`, `relay:blocked`, or back to `relay:ready` for rework.
- The Issue is the canonical task contract. The PR is the evidence and review surface.

## Labels

| Label | Meaning |
|---|---|
| `relay:ready` | Task is prepared and safe for Worker pickup. |
| `relay:in-progress` | A Worker has claimed the task. |
| `relay:review` | A PR is awaiting Controller review. |
| `relay:blocked` | Work requires clarification, recovery, or user action. |
| `relay:done` | Controller accepted the PR. |

See `docs/ONE_LINE_WORKFLOW.md` and `templates/PROJECT_BOOTSTRAP.md` for the complete contract.
