# Branch Strategy

Mirzaei Organization uses a lightweight, main-based workflow.

## Long-lived branch

- `main` — stable, reviewed code. Direct pushes should be blocked by repository or organization rulesets.

## Short-lived branches

Create branches from the latest `main`:

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality | `feature/123-user-login` |
| `bugfix/` | Non-urgent defect fix | `bugfix/145-login-error` |
| `hotfix/` | Urgent production fix | `hotfix/152-payment-timeout` |
| `docs/` | Documentation-only change | `docs/update-api-guide` |
| `refactor/` | Internal restructuring | `refactor/simplify-auth` |
| `test/` | Test additions or changes | `test/login-validation` |

## Workflow

1. Update local `main`.
2. Create a short-lived branch.
3. Make focused commits.
4. Push the branch.
5. Open a Pull Request targeting `main`.
6. Obtain the required review and pass required checks.
7. Merge using the repository's approved merge method.
8. Delete the branch after merging.

## Example

```bash
git switch main
git pull origin main
git switch -c feature/123-user-login
# make changes
git add .
git commit -m "feat(auth): add user login"
git push -u origin feature/123-user-login
```

Avoid long-lived feature branches. Rebase or merge the latest `main` into your branch as the project team agrees.

## Enforcement

This document is guidance. Enforce protection separately with GitHub Rulesets: require pull requests, require at least one approval where appropriate, block force pushes, and restrict deletion of the default branch.
