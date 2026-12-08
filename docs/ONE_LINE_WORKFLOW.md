# One-line workflow

Use this when a project repository already exists.

```text
请加载 research-relay-worker，执行 https://github.com/OWNER/PROJECT/issues/N；按 Issue 完成测试并提交 PR，等待 Controller 验收，不要自动合并。
```

## Controller sequence

1. Resolve the exact project repository from explicit user context.
2. Create a small, independently verifiable Issue in that repository.
3. Apply `relay:ready` only after the task is concrete enough to execute.
4. Post `<!-- relay:attempt attempt=1 -->` as the first claim epoch.
5. Give the Worker the exact Issue URL.
6. Review the resulting PR against the Issue contract and return `ACCEPT`, `REWORK`, or `INSUFFICIENT EVIDENCE`.
7. Never merge or close work without explicit user authorization.

## Worker sequence

1. Load `research-relay-worker`.
2. Read the Issue body, all comments, and referenced evidence.
3. Work on a dedicated task branch from the specified revision.
4. Run the required checks and produce reproducible evidence.
5. Submit a PR and wait for Controller review.

## Non-goals

This hub does not provide authentication, secret storage, task scheduling, or a mechanism that automatically wakes an authenticated ChatGPT session. GitHub events can trigger CI or a self-hosted runner; ChatGPT still requires a user message, configured automation, or a separately deployed authenticated service.
