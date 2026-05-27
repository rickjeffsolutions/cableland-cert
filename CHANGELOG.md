# CHANGELOG

All notable changes to CableLand Cert are documented here.

---

## [2.4.1] - 2026-05-09

- Fixed a regression in the FCC Part 1.767 renewal alert logic that was firing 90 days too early for stations in the Pacific licensing queue (#1337). Spent way too long on this one.
- Corrected ITU coordination record export format to include the updated SNS filing identifiers — several operators were getting rejections from the Bureau on upload
- Minor fixes

---

## [2.4.0] - 2026-03-22

- Overhauled the marine protected area buffer compliance engine to support variable exclusion zones per jurisdiction, which was long overdue given how inconsistently coastal authorities define "buffer" (#892)
- Added bulk renewal scheduling for antenna and repeater power certifications across multi-landing-point routes — you can now queue an entire cable system's cert calendar in one pass instead of station by station
- Improved the coastal access agreement expiry dashboard; operators can now filter by signatory authority type and sort by risk window
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Patched an edge case where overlapping jurisdictional boundaries (particularly in the Southeast Asia licensing zone) caused duplicate environmental impact certification entries to appear in the compliance summary report (#441)
- Updated the ITU/FCC cross-reference mappings to reflect the November 2025 frequency allocation revisions — this was blocking cert submission for a handful of repeater power records

---

## [2.3.0] - 2025-09-14

- Initial support for multi-jurisdiction filing workflows: operators managing stations across 10+ licensing authorities can now define a master cert timeline and let the system figure out the jurisdiction-specific deadlines instead of doing it manually in spreadsheets
- Reworked how submarine cable landing license documents are attached and versioned; old attachment model was getting brittle and causing sync issues when the same document applied to multiple stations (#731)
- Added configurable lead times for automatic renewal alerts — default is still 120 days but some operators needed longer windows for jurisdictions with slower approval pipelines
- Minor fixes