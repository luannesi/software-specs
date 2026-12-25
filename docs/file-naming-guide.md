# File naming guide

## 1. The two formats

Every file falls into one of two categories: **temporal** (freezes a moment, event, or deliverable) or **evergreen** (a living document that keeps evolving).

* **Temporal, full (projects and series):**
  `YYYY-MM-DD_PROJECT_NNN_file-description_vNN.ext`
* **Temporal, short (standalone documents):**
  `YYYY-MM-DD_file-description_vNN.ext`
* **Evergreen (living document):**
  `file-description.ext`

---

## 2. Anatomy of the blocks

| Block | Format | Temporal | Evergreen | Rule |
| :--- | :--- | :---: | :---: | :--- |
| **Date** | `YYYY-MM-DD` | Required | Not used | ISO 8601. The **creation date** of the file. |
| **Project** | `ACRONYM` | Optional | Not used | 2 to 6 characters (e.g., `PRJ`, `FIN`, `LAB`). Keeps the context when the file leaves its folder. |
| **Sequence** | `001` to `999` | Optional | Not used | Zero-padded. Use only for batches, series, or several files on the same day. |
| **Description** | `kebab-case` | Required | Required | Short (2 to 5 words), all lowercase, without accents, separated by hyphens. |
| **Version** | `v01`, `v02` | Required* | Not used | Always two digits, starting at `v01`. *(Omit for immutable documents, such as invoices.)* |

---

## 3. Versioning and life cycle

### Temporal files (fixed date rule)
* **The date never changes after creation.** When revising the file on another day, keep the original date and increment only `vNN`. All versions stay grouped in the folder.
* **Approved version:** avoid terms such as `final` or `definitive`. If the process needs to highlight the official deliverable, append `_APROVADO` (approved) or `_OFICIAL` (official) to the last version only (e.g., `v03_APROVADO`).

```text
2026-12-23_PRJ_technical-proposal_v01.pdf   ← Created on Dec 23
2026-12-23_PRJ_technical-proposal_v02.pdf   ← Revised on Dec 26 (date kept)
2026-12-23_PRJ_technical-proposal_v03.pdf   ← Approved on Dec 29 (date kept)
```

### Evergreen files (living documents)
* **Immutable name:** never add a date or version. This preserves internal links in wikis, notes, repositories, and code references. History is the job of Git, the cloud service, or the notes tool.
* **Export (snapshot):** when an evergreen document must be sent externally or frozen for an audit, create a copy in the temporal format:
  `operation-manual.md` → `2026-12-23_PRJ_operation-manual_v01.pdf`

---

## 4. Compatibility rules

1. **Distinct separators:** use `_` only between **blocks** and `-` only between **words in the description**. Any script can then extract the metadata with a clean `split("_")`.
2. **ASCII only:** use only `a-z`, `0-9`, `-`, and `_`. No accents or cedillas.
3. **No spaces or reserved characters:** never use spaces or `/ \ : * ? " < > |`.
4. **Consistent lowercase:** prevents duplicates and errors between case-sensitive (Linux) and case-insensitive (Windows/macOS) systems.

---

## 5. Both formats in the same folder

In default alphabetical order, temporal files group at the top by date, and evergreen files follow, listed by subject:

```text
2026-12-10_ALPHA_kickoff-minutes_v01.md
2026-12-18_ALPHA_001_rgb-sensor-sample_v01.csv
2026-12-18_ALPHA_002_rgb-sensor-sample_v01.csv
2026-12-23_ALPHA_metrics-report_v01.pdf
2026-12-23_ALPHA_metrics-report_v02.pdf
2026-12-23_FIN_supplier-invoice.pdf
deployment-checklist.md
file-naming-guide.md
system-architecture.md
technical-decisions.md
```
