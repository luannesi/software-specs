# Development workflow

## Changes

- `main` is always ready to publish. Nothing is merged without a pull request and passing CI.
- Short-lived branches prefixed with the type: `feat/subject`, `fix/subject`, `docs/subject`, `chore/subject`.
- Commit messages in English, following [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), one subject per commit.
- Luan is the commit author, using his GitHub noreply address, and Claude is the co-author on the last line of the message: `Co-Authored-By: Claude <noreply@anthropic.com>`.

## Versions

- `versionName` follows [semantic versioning](https://semver.org/), and `CHANGELOG.md` states what changed for users.
- Every published version has a `vX.Y.Z` tag and a release.

## Files in every repository

| File | Contents |
|---|---|
| `README.md` | What it is, how to install it, how to develop it, and authorship |
| `CHANGELOG.md` | Changes by version |
| `CONTRIBUTING.md` | Rules for contributors |
| `CLAUDE.md` | What an agent must read before changing anything |
| `project-status.md` | Current version and open items |
| `docs/adr/` | Decisions, one per file |

## Decisions (ADR)

An important decision becomes a file with context, decision, and consequences. An accepted ADR is not rewritten: a new decision supersedes the old one, and each links to the other.

## CI

CI checks file names, code style, tests, and static analysis. For apps, it also renders the screens in each mode and publishes an installable build.

## Secrets

- Keys, passwords, and tokens never enter Git, with no exceptions for test keys. They live in GitHub Actions secrets, with a copy stored elsewhere.
- Never ask for a password or token in a conversation with an agent.
- Personal email addresses stay out of commits and files. Use the GitHub noreply address.
- Before making a repository public, scan the entire history, including pull requests and tags. GitHub keeps pull request commits even after a branch is rewritten.

## Permissions

Request the minimum, at the moment it is needed, and keep working without the optional ones. On Android, do not use the Accessibility service without a real need: banking apps may refuse to run.
