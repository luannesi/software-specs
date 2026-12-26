# Software specifications

Mandatory rules for all software I develop, on my own or with an AI agent. A project may deviate from them only through an ADR that explains why.

## Apply to all software

| Specification | Covers |
|---|---|
| [File naming guide](docs/file-naming-guide.md) | The name of every file: temporal or evergreen |
| [Names in software projects](docs/names-in-software.md) | How the guide applies to code, and the allowed exceptions |
| [Development workflow](docs/development-workflow.md) | Branches, commits, versions, CI, decisions, and secrets |
| [Visual style](docs/visual-style.md) | Colors, typography, spacing, components, and copywriting |

## Apply to the Android app family

| Specification | Covers |
|---|---|
| [App family](docs/app-family.md) | Klip, Nyte, Lyst, Tawk, Skan, and Buuk: names, shared base, Kotlin, and data |
| [Usage modes](docs/usage-modes.md) | Zen, Minimal, and Pro, and the layout of each one |
| [Icon standard](docs/icon-standard.md) | App, interface, and widget icons |

## Using the specifications in a project

1. In the project's `CLAUDE.md` or `AGENTS.md`, instruct agents to read this repository before changing anything.
2. Copy `ferramentas/conferir-nomes.py` (the file name checker) and run it in CI.
3. Record in `docs/adr` every decision a newcomer to the project would need to know.

## Changing a rule

Open a pull request here and state the reason. Once it is approved, roll the change out to the projects. If a project and this repository disagree, this repository wins.

## Language

Documentation, commit messages, and release notes are written in American English. The apps' user interface is in Brazilian Portuguese, and some tool, folder, and identifier names are still in Portuguese.

## Authorship

Luan Nesi, with Claude (Anthropic) as co-author.
