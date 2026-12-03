# Mirzaei Organization – Development Standards

This repository contains shared contribution guidelines and GitHub templates for repositories in **Mirzaei Organization**.

## Included standards

- `CONTRIBUTING.md` — contribution workflow and team expectations
- `PULL_REQUEST_TEMPLATE.md` — pull request checklist
- `ISSUE_TEMPLATE/bug_report.md` — bug report form
- `ISSUE_TEMPLATE/feature_request.md` — feature request form
- `ISSUE_TEMPLATE/config.yml` — issue template settings
- `BRANCH_STRATEGY.md` — branch naming and workflow
- `COMMIT_CONVENTION.md` — commit message convention
- `RELEASE_PROCESS.md` — versioning and release process
- `CODE_OF_CONDUCT.md` — respectful collaboration

## How GitHub uses these files

For organization-wide default community health files, keep these files at the **root** of the special public repository named `.github`.

Correct:
```text
.github (repository)
├── README.md
├── CONTRIBUTING.md
├── PULL_REQUEST_TEMPLATE.md
├── CODE_OF_CONDUCT.md
└── ISSUE_TEMPLATE/
    ├── config.yml
    ├── bug_report.md
    └── feature_request.md
```

Do **not** put these files inside another `.github/` directory. A project repository can override an organization default by providing its own corresponding file.

## Important

These files provide shared defaults and guidance. They do not automatically enforce every rule. Configure branch rulesets, required reviews, permissions, and any CI checks separately in GitHub.

Keep this repository public if you want GitHub to use it as the organization's default community health files. Do not store secrets, private source code, credentials, or confidential internal procedures here.
