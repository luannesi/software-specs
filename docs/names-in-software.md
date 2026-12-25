# File names in software projects

Applies the [naming guide](file-naming-guide.md) to code repositories. The guide always applies; this document settles the cases it does not cover.

## Which format to use

| File | Format | Example |
|---|---|---|
| Documentation, scripts, own configuration | Evergreen | `apk-signing.md`, `gerar-icones.py` |
| Report, minutes, measurement | Temporal | `2026-12-23_SKAN_test-report_v01.pdf` |
| File the app delivers to the user | Temporal | `2026-12-23_contrato-de-locacao_v01.pdf` |
| Series generated at once | Temporal, with project and sequence | `2026-12-23_SKAN_001_contrato-de-locacao_v01.jpg` |
| Record that is never revised | Temporal, without version | `2026-12-23_KLIP_youtube-091011-ab12cd34.md` |

## Exceptions

Only names required by a language or tool are exempt:

- **GitHub, Git, and agents:** `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE`, `CLAUDE.md`, `AGENTS.md`, `pull_request_template.md`, and files starting with a dot.
- **Gradle and Android:** `build.gradle.kts`, `AndroidManifest.xml`, `libs.versions.toml`, and similar. Under `res/`, only `a-z`, `0-9`, and `_`.
- **Kotlin and Java:** the file is named after the class, such as `MainActivity.kt`.
- **ADR:** a four-digit number in front, so the decision can be cited: `0004-three-usage-modes.md`. The description follows the guide.
- **Published APK:** a fixed name, because the download address must not change: `skan.apk` in releases and `skan-teste.apk` in the pre-release. The version is in the tag and the release title.

## Reading the guide

- The "lowercase only" rule applies to the description. The project acronym and the `_APROVADO` and `_OFICIAL` marks are uppercase, as in the guide's examples.
- App acronyms: `KLIP`, `NYTE`, `LYST`, `TAWK`, `SKAN`.

## Repository names

In English, kebab-case, two to three words: `software-specs`.

## What already exists

Files internal to an app, which nobody sees, do not have to follow the guide. Names already stored on devices and in data repositories are not changed, so links do not break: the standard applies from adoption onward.

## Checking

`ferramentas/conferir-nomes.py` lists whatever violates the standard and fails in CI. To add an exception, change the script and this document together.
