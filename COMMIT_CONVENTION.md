# Commit Convention

Use Conventional Commits for clear history and easier release notes.

## Format

```text
<type>[optional scope]: <short description>
```

Examples:

```text
feat(auth): add user login
fix(api): handle missing customer id
docs: update installation guide
refactor(database): simplify connection handling
test(auth): cover invalid password
chore: update dependencies
```

## Common types

| Type | Meaning |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code change without intended behavior change |
| `test` | Add or update tests |
| `chore` | Maintenance or tooling |
| `build` | Build system or dependencies |
| `ci` | CI configuration |
| `perf` | Performance improvement |
| `revert` | Revert a previous commit |

## Rules

- Use the imperative mood: `add`, `fix`, `update`.
- Keep the subject concise and specific.
- Do not end the subject with a period.
- Use an optional scope when it adds clarity.
- For breaking changes, document them clearly in the commit body and PR.
