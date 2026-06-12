# Mathom Wiki — Activity Log
_Append-only. Never edit past entries._

> Parse tip (PowerShell): `Select-String "^## \[" log.md | Select-Object -Last 5`

---

## [2026-05-26] setup | Wiki initialized

- **Type:** setup
- **Input:** LLM Wiki idea file (pasted by user)
- **Output:**
  - `d:\Mathom Wiki\CLAUDE.md` — schema file created
  - `Mathom Wiki\index.md` — master index initialized
  - `Mathom Wiki\log.md` — this log initialized
  - `Mathom Wiki\wiki\sources\` — directory created
  - `Mathom Wiki\wiki\entities\` — directory created
  - `Mathom Wiki\wiki\concepts\` — directory created
  - `Mathom Wiki\wiki\synthesis\` — directory created
  - `Mathom Wiki\raw\assets\` — directory created
- **Notes:** Fresh vault. No sources ingested yet. Wiki agent ready for first ingest.

---

## [2026-05-26] lint | Health check + wiki reset to clean baseline

- **Type:** lint
- **Input:** Full vault scan
- **Output:**
  - `wiki/synthesis/lint-2026-05-26.md` — lint report filed
  - `index.md` — reset to empty tables (all prior entries removed per user direction)
- **Notes:** All 4 previously-logged wiki pages were absent from disk; user confirmed they were removed intentionally. Index reset to clean slate. CLAUDE.md path discrepancy noted (old log entry references `d:\Mathom Wiki\CLAUDE.md`; file now lives at `d:\Mathom Wiki\Mathom Wiki\CLAUDE.md`). Welcome.md is an orphaned Obsidian default note — no action taken.

---

## [2026-06-12] ingest | Tech Village Lease + Short-Term Premium Email

- **Type:** ingest
- **Input:**
  - `raw/_tmp__lease_documents_20260612120957.pdf` — signed housing lease (46 pages)
  - `raw/image.png` — email from Rayne R. at Tech Village quoting short-term premium
- **Output:**
  - `wiki/sources/tech-village-lease-2026.md` — source page created
  - `wiki/sources/tech-village-short-term-premium-email.md` — source page created
  - `wiki/entities/tech-village-student-housing.md` — entity page created
  - `wiki/synthesis/tech-village-lease-key-facts.md` — synthesis/action-items page created
  - `wiki/entities/fox-cities.md` — updated (Tech Village added to Appleton entry)
  - `wiki/sources/plexus-fox-cities-housing-info.md` — updated (Tech Village confirmed)
  - `wiki/synthesis/plexus-fall-2026-intern-action-items.md` — updated (housing confirmed, link added)
  - `index.md` — updated (18 pages, 8 sources)
- **Notes:** ⚠️ CONTRADICTION FLAGGED: Pre-lease email from Rayne R. quotes short-term premium at $100/month; signed lease states $150/month. $250 total discrepancy. Recommend resolving with leasing office before first payment. Arbitration opt-out deadline: June 30, 2026.

---

## [2026-05-26] lint | Post-ingest health check (Pass 2)

- **Type:** lint
- **Input:** Full vault scan — 13 pages across 6 sources, 4 entities, 3 synthesis
- **Output:**
  - `wiki/entities/victoria-ghazal.md` — entity page created (was missing; mentioned on 3 pages)
  - `wiki/sources/usbank-summer-2026-intro-email.md` — added missing See Also link to first-day-logistics
  - `wiki/synthesis/plexus-fall-2026-intern-action-items.md` — added cross-link to usbank synthesis (combined timeline)
  - `wiki/synthesis/usbank-summer-2026-intern-action-items.md` — wording fix ("four" → "three source files")
  - `wiki/sources/plexus-fall-2026-internship-email.md` — Victoria Ghazal name linked to entity page
  - `wiki/synthesis/lint-2026-05-26.md` — Pass 2 results appended
  - `index.md` — victoria-ghazal added; stats updated to 14 pages
- **Notes:** All cross-links resolve. No contradictions. No stale claims. Open items: Plexus manufacturing site unknown; Kelly Dakins has no entity page (insufficient info); I-9 document list not captured.

---

## [2026-05-26] ingest | U.S. Bank Summer 2026 — Welcome & Intro Emails (×2 .msg)

- **Type:** ingest
- **Input:**
  - `raw/RE_ Welcome to U.S. Bank - Your first day details.msg`
  - `raw/RE_ Introduction - Summer Engineering Intern.msg`
- **Output:**
  - `wiki/sources/usbank-summer-2026-welcome-first-day.md` — source page created
  - `wiki/sources/usbank-summer-2026-intro-email.md` — source page created
  - `wiki/entities/john-bahe.md` — entity page created
  - `wiki/sources/usbank-summer-2026-first-day-logistics.md` — updated (Hopkins arrival time resolved to 8:30 a.m.; John Bahe's phone added)
  - `wiki/synthesis/usbank-summer-2026-intern-action-items.md` — updated (8:30 a.m., smart casual attire, parking, lunch, tech stack section added)
  - `wiki/entities/us-bank.md` — updated (team tech stack, John's phone)
  - `index.md` — updated (13 pages, 6 sources)
- **Notes:** Open question resolved — Hopkins Day 1 arrival time is 8:30 a.m. (per John Bahe's May 18 follow-up). Team context established: BI tools (Fabric/Power BI, Tableau, Alteryx) and data lake (Synapse, moving to Databricks + Snowflake). No contradictions with existing pages.

---

## [2026-05-26] ingest | U.S. Bank Summer 2026 — First Day Logistics

- **Type:** ingest
- **Input:** `raw/image.png` (screenshot of U.S. Bank first day logistics email; original .eml not saved)
- **Output:**
  - `wiki/sources/usbank-summer-2026-first-day-logistics.md` — source page created
  - `wiki/entities/us-bank.md` — entity page created
  - `wiki/synthesis/usbank-summer-2026-intern-action-items.md` — synthesis/checklist page created
  - `index.md` — updated (10 pages, 4 sources)
- **Notes:** Second employer identified — U.S. Bank Summer 2026 internship (starts June 1, 2026) is separate from and precedes the Plexus Fall 2026 internship (starts September 8, 2026). Key detail: intern must report to Hopkins office first on Day 1 before proceeding to Minneapolis orientation. Open question: what time to arrive at Hopkins — not specified in email.

---

## [2026-05-26] ingest | Plexus Fall 2026 Internship Documents (×3)

- **Type:** ingest
- **Input:**
  - `raw/IMPORTANT _ Fall 2026 Plexus Corp. Internship Information.eml`
  - `raw/Neenah and Fox Cities-Intern Housing Info.pdf`
  - `raw/Global Dress Code Policy.pdf`
- **Output:**
  - `wiki/sources/plexus-fall-2026-internship-email.md` — source page created
  - `wiki/sources/plexus-fox-cities-housing-info.md` — source page created
  - `wiki/sources/plexus-global-dress-code-policy.md` — source page created
  - `wiki/entities/plexus-corp.md` — entity page created
  - `wiki/entities/fox-cities.md` — entity page created
  - `wiki/synthesis/plexus-fall-2026-intern-action-items.md` — synthesis/checklist page created
  - `index.md` — updated (7 pages, 3 sources)
- **Notes:** First real ingest. Documents relate to a Fall 2026 internship at Plexus Corp. (Neenah, WI). Key open question: whether intern site is a manufacturing location (affects dress code / closed-toe shoe requirement). No contradictions found across the three documents.

---

## [2026-05-26] ingest | LLM Wiki — Idea File

- **Type:** ingest
- **Input:** LLM Wiki idea file (pasted in chat; no raw file saved)
- **Output:**
  - `wiki/sources/llm-wiki-idea-file.md` — source summary created
  - `wiki/concepts/llm-wiki-pattern.md` — concept page created
  - `wiki/concepts/knowledge-management.md` — concept page created
  - `wiki/entities/vannevar-bush.md` — entity page created
  - `index.md` — updated (4 pages, 1 source)
- **Notes:** Founding document ingested as wiki seed. Open question noted: full text of Bush's "As We May Think" (1945) may be worth ingesting. No contradictions (first ingest). Stub links created for: Obsidian, Obsidian Web Clipper, qmd, Marp, Memex, Ted Nelson, Tolkien Gateway — these can become pages when those topics come up.
