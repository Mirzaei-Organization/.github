# Contributing to Mirzaei Organization Projects

Thank you for contributing. Follow this workflow unless a project-specific `CONTRIBUTING.md` says otherwise.

## 1. Before starting

1. Check the project's Issues and project board.
2. Discuss substantial changes before investing significant effort.
3. For work linked to an Issue, reference its number in the branch and pull request.
4. Do not start work on `main`.

## 2. Branch workflow

Create a short-lived branch from the latest `main`:

```bash
git switch main
git pull origin main
git switch -c feature/123-user-login
```

Use the naming rules in `BRANCH_STRATEGY.md`. Commit and push your work, then open a Pull Request targeting `main`.

## 3. Pull Requests

- Keep each PR focused on one logical change.
- Explain what changed and why.
- Link the related Issue (for example, `Closes #123`).
- Describe how you tested the change.
- Add or update tests and documentation when appropriate.
- Request review from the appropriate teammate.
- Resolve review comments before merging.
- Do not merge your own PR unless the repository owner has explicitly approved that exception.

## 4. Code quality and security

- Follow the language and formatting conventions already used by the project.
- Do not commit passwords, API keys, tokens, private certificates, production connection strings, or personal data.
- Use environment variables or an approved secret-management solution for sensitive configuration.
- Avoid unrelated changes and generated files unless required by the project.
- Make sure relevant tests and CI checks pass.

## 5. Issues

Use the Bug Report template for defects and Feature Request template for proposed functionality. Search existing Issues before creating a duplicate. Include reproducible steps and relevant, sanitized logs when reporting a bug.

## 6. Questions

For project-specific questions, use the repository's Issues or agreed team communication channel. Do not publish confidential information in public Issues.
