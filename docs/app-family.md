# App family

| App | Purpose | Repository | Identifier |
|---|---|---|---|
| **Klip** | Saves links, text, and images from other apps | `klip-app` | `br.luan.coletas` |
| **Nyte** | Dims the screen below the system minimum | `nyte-app` | `app.crepusculo` |
| **Lyst** | Shopping lists | `lyst-app` | `com.applistas` |
| **Tawk** | Transcribes and organizes meetings | `tawk-app` | `com.snowflakes.notes` |
| **Skan** | Scans documents and photos | `skan-app` | `br.luan.scancam` |
| **Buuk** | Practices reading and measures speed and comprehension | `buuk-app` | `br.luan.leitura` |

Published builds append `.teste` to the identifier. The suffix is historical and stays, because changing it would force users to uninstall and lose their data.

## Names

- Four letters: an altered spelling of a short English word that suggests the function: clip, night, list, talk, scan, book.
- An initial not used by another app.
- New app: propose three to five names, flag known trademark conflicts, and let Luan choose. Lyst and Tawk are already company names, and a book summary app is already called Buuk: check before publishing to a store.
- The visible name may change. The internal identifier never does: changing it forces an uninstall and erases data.

## Technology

- Kotlin, Jetpack Compose, and Material 3. Rules that do not depend on Android live in a pure Kotlin module, with tests.
- The `familia` module provides the theme, components, icons, modes, and Settings screen. It is copied unchanged into every repository with `ferramentas/base-familia.sh`, and CI fails if it diverges.
- Colors, text styles, spacing, and icons come only from the `familia` module.
- Anything useful to two apps belongs in `familia`.

## Data

- Data stays on the device. Nothing leaves it unless the user asks.
- The app works offline and without an account.
- Text in images is recognized on the device, with the model bundled in the app. Usage reporting in third-party libraries is disabled.
- Search matches the content, not only the title, ignores accents, and shows the matching excerpt.
- Updating never loses data: a new format can still read the old one, and a test guarantees it.

## Apps that talk to each other

- Sharing opens the `SendTo` dialog from the shared base: installed family apps first, then the phone's other apps.
- Sending uses the Android share mechanism. No app reads another app's data.
- A new app that receives content is added to `FamilyApp` and to the base manifest.

## Backup

- An app that stores user content offers a backup to the user's own private GitHub repository, off by default. The code and the screen come from the base: `RepoCopy` and `RepoCopyPage`.
- One repository per app, always private: `klip-data`, `lyst-data`, `tawk-data`, and `skan-data`. Code lives in `<app>-app`.
- Never mix data from different apps in one repository: a single shared key would expose everything.

## Syncing between people

- No server of our own: a private GitHub repository, with a key restricted to it. The app refuses public repositories.
- Merging versions yields the same result in any order. Deleting is also an edit.
- The key stays on the phone, excluded from backups.

## Builds

- Every version merged into `main` becomes a GitHub release with the APK under a fixed name, such as `klip.apk`.
- Pull requests update a pre-release tagged **teste**, signed with the same key, so it can be tested on a phone before merging.

## Identical in every app

- **Home screen** with the same layout, no exceptions: `MainScreen` and `ZenHome` from the shared base. No tabs, side menu, or floating button. See [usage modes](usage-modes.md).
- **Ajustes** (Settings) is a full screen, opened from the gear in the top-right corner. Mode comes first, appearance second.
- Lists are grouped by day. Tap opens, long press shows options, swipe deletes with Undo.
