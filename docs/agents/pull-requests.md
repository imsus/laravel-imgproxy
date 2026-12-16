# Pull requests

How the `pr` and `filling-tracker-fields` skills open a pull request in this repo.

**Template**: `.github/PULL_REQUEST_TEMPLATE.md`. A template committed in the repo always wins.

**Watch after opening**: ask. Offer to watch CI, reviews and comments once the PR is open.

**Branches**: `main` is protected. Changes land only through a pull request, commits must be signed, and the `ci` check must pass. Push a branch and open a PR; never push to `main`.

| Field | Fill rule |
| ----- | --------- |
| Reviewers | skip (solo maintainer, no CODEOWNERS) |
| Assignees | fixed: @me |
| Labels | infer: one of the release-note categories in `.github/release.yml` (`breaking`, `enhancement`, `bug`, `documentation`, `dependencies`, `maintenance`); `skip-changelog` keeps a PR out of the notes |
| Project › field | skip (no projects) |
| Milestone | skip |
| Linked issues | link the `.scratch/<feature>/` spec or ticket path in the body's Related Issues section; use `Closes #N` only for a GitHub issue a user filed |
| Draft | fixed: no |
