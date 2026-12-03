# Release Process

Use Semantic Versioning when a project has a versioned public or deployable release.

## Version format

`MAJOR.MINOR.PATCH`

- MAJOR: incompatible changes
- MINOR: backward-compatible functionality
- PATCH: backward-compatible bug fixes

Examples: `1.0.0`, `1.1.0`, `1.1.1`.

## Release checklist

- [ ] Intended changes are merged into `main`
- [ ] Relevant automated tests and CI checks pass
- [ ] Configuration and database migration requirements are documented
- [ ] Security-sensitive changes have been reviewed
- [ ] User-facing documentation is updated
- [ ] Version number is selected
- [ ] Release notes summarize changes and known issues
- [ ] A Git tag is created (for example, `v1.2.0`)
- [ ] GitHub Release is published when appropriate

## Git tag example

```bash
git switch main
git pull origin main
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

Only authorized maintainers should publish official releases. Never include secrets or private customer data in release notes or attached assets.
