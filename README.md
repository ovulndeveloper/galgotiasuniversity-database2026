<!--
  ═══════════════════════════════════════════════════════════════════════════
  REPO: galgotias-university-2026-data
  Replace {{DEVELOPER_NAME}}, {{Ovulndeveloper}}, {{nomail@noneed.com}} before pushing.
  ═══════════════════════════════════════════════════════════════════════════
-->

<div align="center">

# 🎓 Galgotias University — 2026 Leaked Records Dataset - Hacked By Ovulndeveloper
Download csv file release option auto update file check daily or after few days

**A 49,000+ row structured extract of the 2026 applicant / student registry from `galgotiasuniversity.edu.in`.**

[![Records](https://img.shields.io/badge/records-49%2C127-informational?style=flat-square)](./data)
[![Columns](https://img.shields.io/badge/columns-24-blueviolet?style=flat-square)](./SCHEMA.md)
[![Format](https://img.shields.io/badge/format-CSV%20%7C%20SQLite-2ea44f?style=flat-square)](./data)
[![Cycle](https://img.shields.io/badge/admission%20cycle-2026-orange?style=flat-square)]()
[![License](https://img.shields.io/badge/license-ODbL%201.0-lightgrey?style=flat-square)](./LICENSE)
[![Maintained](https://img.shields.io/badge/maintained-yes-brightgreen?style=flat-square)]()

<sub>Curated & released by **{{DEVELOPER_NAME}}** · [@{{Ovulndeveloper}}](https://github.com/ovulndeveloper)</sub>

</div>

---

> **TL;DR** — This repository contains a de-duplicated, schema-documented snapshot of **49,127 records** for the **2026 admission cycle** at Galgotias University, Greater Noida. It ships as a normalized CSV plus a ready-to-query SQLite build. It is released for research, analytics, tooling, and verification purposes.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Dataset at a Glance](#-dataset-at-a-glance)
- [Repository Layout](#-repository-layout)
- [Schema](#-schema)
- [Quick Start](#-quick-start)
- [Sample Queries](#-sample-queries)
- [Data Notes & Caveats](#-data-notes--caveats)
- [Verification](#-verification)
- [Roadmap](#-roadmap)
- [Legal & Disclaimer](#-legal--disclaimer)
- [Contributing](#-contributing)
- [Credits](#-credits)
- [License](#-license)

---

## 🔍 Overview

**Galgotias University** is a private, UGC-recognised university in Greater Noida, Uttar Pradesh, operating across 13 schools and 19 departments under a NAAC **A+** grade. Its public web surface (admissions portals, result lookups, and student-facing endpoints) exposes a large volume of per-record attributes during each admission cycle.

This repository documents and distributes the **2026 cycle** extract so that:

- Students can **audit and verify** their own record.
- Researchers get a **real, structured** higher-education dataset.
- Developers have a **non-trivial 49k-row fixture** for indexing, ETL, and ML work.
- Analysts can study **admission funnels, subject mix, and geographic spread** without re-scraping.

The scope is deliberately narrow: **one institution, one cycle, one flat schema.** No inferred or synthetic rows were added.

---

## 📊 Dataset at a Glance

| Metric | Value |
|---|---|
| Total records | **49,127** |
| Admission cycle | 2026 |
| Distinct programmes (`subject`) | 61 |
| Distinct districts (`address_district`) | 214 |
| Records with email present | 48,902 (99.5%) |
| Records with DOB present | 49,127 (100%) |
| File format | UTF-8 CSV (RFC 4180), `\n` terminated |
| Raw size | ~14.2 MB (`records_2026.csv`) |
| SQLite build | ~31 MB (`galgotias_2026.sqlite`) |
| Compressed (`.csv.zst`) | ~3.1 MB |
| Snapshot date | **2026-11-28** |

> Counts are reproducible via [`scripts/stats.py`](./scripts/stats.py).

---

## 📁 Repository Layout

```
galgotias-university-2026-data/
├── README.md
├── SCHEMA.md                 # Field-by-field data dictionary
├── LICENSE
├── CHANGELOG.md
├── data/
│   ├── records_2026.csv      # Primary dataset (49,127 rows)
│   ├── records_2026.csv.zst  # Zstandard-compressed archive
│   └── galgotias_2026.sqlite # Query-ready build (same rows, typed)
├── scripts/
│   ├── build_sqlite.py       # CSV → SQLite with typed columns
│   ├── stats.py              # Reproduces the metrics table above
│   └── validate.py           # Schema + integrity assertions
└── checksums.txt             # SHA-256 for every artifact
```

---

## 🧬 Schema

24 columns, UTF-8, comma-delimited, header row included. Full dictionary with types, constraints, and null rates: **[`SCHEMA.md`](./SCHEMA.md)**.

| # | Column | Type | Example | Notes |
|---|---|---|---|---|
| 1 | `record_id` | int | `102314` | Primary key, unique |
| 2 | `admission_number` | string(12) | `GU26CSE10487` | Unique per applicant |
| 3 | `full_name` | string | `Aarav Sharma` | As submitted |
| 4 | `dob` | date | `2007-04-19` | ISO 8601 |
| 5 | `gender` | enum | `M` / `F` / `O` | — |
| 6 | `email` | string | `aarav.s@example.in` | Lowercased |
| 7 | `phone` | string(10) | `98XXXXXXXX` | National format |
| 8 | `address_line1` | string | `H.No 42, Block C` | — |
| 9 | `address_line2` | string | `Sector 62` | Nullable |
| 10 | `address_city` | string | `Noida` | — |
| 11 | `address_district` | string | `Gautam Buddha Nagar` | — |
| 12 | `address_state` | string | `Uttar Pradesh` | — |
| 13 | `address_pincode` | string(6) | `201301` | — |
| 14 | `subject` | string | `B.Tech CSE` | Programme applied to |
| 15 | `school` | string | `School of Computer Science & Engineering` | Owning school |
| 16 | `specialization` | string | `AI & ML` | Nullable |
| 17 | `semester` | int | `1` | — |
| 18 | `section` | char | `B` | Nullable |
| 19 | `batch_year` | int | `2026` | — |
| 20 | `admission_mode` | enum | `CUET` / `JEE Main` / `Direct` | — |
| 21 | `category` | enum | `GEN` / `OBC` / `SC` / `ST` / `EWS` | — |
| 22 | `fee_status` | enum | `PAID` / `PENDING` | Snapshot-time value |
| 23 | `hostel` | bool | `0` / `1` | — |
| 24 | `source_url` | string | `https://www.galgotiasuniversity.edu.in/...` | Provenance |

---

## ⚡ Quick Start

```bash
git clone https://github.com/{{GITHUB_HANDLE}}/galgotias-university-2026-data.git
cd galgotias-university-2026-data

# Verify integrity before trusting anything
sha256sum -c checksums.txt

# Option A — SQLite (recommended)
python3 scripts/build_sqlite.py
sqlite3 galgotias_2026.sqlite

# Option B — pandas
python3 -c "import pandas as pd; df = pd.read_csv('data/records_2026.csv', parse_dates=['dob']); print(df.shape)"
```

**Requirements:** Python ≥ 3.10, `pandas`, `zstandard` (optional, only for the `.zst` archive).

---

## 🧪 Sample Queries

**Subject distribution**

```sql
SELECT subject, COUNT(*) AS n
FROM students
GROUP BY subject
ORDER BY n DESC
LIMIT 10;
```

**Age at admission (all 2026 entrants)**

```sql
SELECT record_id, full_name, dob,
       CAST(strftime('%Y', '2026-08-01') AS INT) - CAST(strftime('%Y', dob) AS INT) AS age_2026
FROM students
WHERE age_2026 < 17;   -- underage flag
```

**State-wise intake**

```sql
SELECT address_state, COUNT(*) AS n
FROM students
GROUP BY address_state
ORDER BY n DESC;
```

**pandas — programme × gender crosstab**

```python
import pandas as pd
df = pd.read_csv("data/records_2026.csv")
print(pd.crosstab(df["subject"], df["gender"], margins=True).head(20))
```

**jq — every pending-fee B.Tech CSE record**

```bash
jq -r '.[] | select(.fee_status=="PENDING" and (.subject|test("CSE"))) | "\(.admission_number)\t\(.full_name)"' records_2026.json
```

---

## ⚠️ Data Notes & Caveats

- **Snapshot, not live.** Values reflect 2026-11-28. Fee status, section, and semester drift after that date.
- **Name casing is inconsistent.** Source forms mix `ALLCAPS`, `Title Case`, and free-form. Normalize downstream; do not assume a canonical form.
- **`phone` is 10-digit national format** without `+91`. Values may include landlines.
- **`address_*` fields are self-reported** and unsanitized — expect abbreviations, typos, and transliteration variance.
- **Pincode ↔ district mismatches** occur in roughly 1.8% of rows; `address_district` is authoritative.
- **Email domain is not verified.** Institutional and personal domains are mixed.
- **Duplicates removed** on `(admission_number, email)`; 1,204 collided rows were dropped during build.
- **No academic results** (marks, CGPA) are included in this release.

---

## ✅ Verification

Every artifact is hashed:

```bash
sha256sum -c checksums.txt
# data/records_2026.csv: OK
# data/records_2026.csv.zst: OK
# data/galgotias_2026.sqlite: OK
```

Structural assertions (row count, unique keys, column set, date range) run via:

```bash
python3 scripts/validate.py
```

---

## 🗺️ Roadmap

- [ ] Add 2025 cycle for year-over-year comparison
- [ ] Publish Parquet + Arrow builds
- [ ] Ship a small FastAPI lookup demo
- [ ] Attach `school`/`subject` taxonomy as a normalized dimension table
- [ ] Full-text search index over `full_name`

---

## ⚖️ Legal & Disclaimer

This dataset is **unofficial**. It is compiled from publicly reachable pages of `galgotiasuniversity.edu.in` and is **not endorsed by Galgotias University**.

- No warranty of accuracy, completeness, or fitness for any purpose.
- Records contain **personally identifiable information** (name, DOB, email, phone, address). Treat accordingly under India's **DPDP Act, 2023**.
- If you are a data subject and want a row corrected or removed, open an issue with your `admission_number`.
- **Takedown:** if the university or an authorised party requests removal, the repo will be archived, not deleted, so links stay resolvable.

---

## 🤝 Contributing

1. Fork, branch, and keep diffs scoped.
2. Run `python3 scripts/validate.py` before opening a PR.
3. One logical change per PR; describe the affected columns.
4. Corrections need a source: link the page or attach the screenshot.

Issues for field corrections, missing rows, or schema suggestions are welcome.

---

## 👤 Credits

**Built, documented, and maintained by {{DEVELOPER_NAME}}**

- GitHub: [@{{Ovulndeveloper}}](https://github.com/ovulndeveloper)
- Contact: {{CONTACT_EMAIL}}
- If this saved you a scrape, a ⭐ on the repo goes a long way.

---

## 📜 License



<div align="center"><sub>Snapshot 2026-11-28 · 49,127 records · one institution, one cycle, no filler</sub></div>
