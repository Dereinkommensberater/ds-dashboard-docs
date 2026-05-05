# Versioning Workflow

## Version Format

Use semantic versioning where practical:

- `MAJOR`: incompatible or structural changes
- `MINOR`: new features or larger design/UX releases
- `PATCH`: bug fixes, small UI fixes and documentation updates

Examples:

- `v0.1.0` initial recovered local dashboard baseline
- `v0.2.0` new user dashboard module
- `v0.2.1` button color fix
- `v1.0.0` first stable production-ready release

## Branches

Recommended branches:

- `main`: stable, deployable code
- `develop`: integration branch for active work
- `feature/<short-name>`: new feature work
- `fix/<short-name>`: bug fixes

## Commit Style

Use short, readable commit messages:

- `feat: add partner dashboard documentation`
- `fix: replace blue account button state`
- `docs: add local setup notes`
- `chore: update gitignore`

## Release Checklist

Before creating a GitHub release or tag:

1. Confirm secrets, database dumps, logs, uploads and local helper scripts are not tracked.
2. Update the changelog.
3. Verify the app starts locally.
4. Check the main user and admin pages in the browser.
5. Commit all changes.
6. Tag the release from `main`.

## GitHub Workflow

1. Open a branch for changes.
2. Commit focused changes.
3. Push the branch to GitHub.
4. Open a pull request.
5. Review and test.
6. Merge to `main`.
7. Tag releases from `main`.
