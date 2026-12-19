# GOVERNANCE - Current-Events Foundation Repo

## Track Isolation
This repository belongs to the **current-events track (Track B)** of the Global Restitution Alliance. It is structurally parallel to - but strictly separate from - the historical/reparations track (Track A). No historical-track content, naming, or docket conventions are imported here, and vice versa. Naming contract v1 (`<track>-<continent>-<offending-nation>-<location>-<event>`, lowercase hyphenated) is defined in `GlobalRestitutionAlliance/ops-meta-repo-registry`.

**Theater isolation (repo-specific hard rule):** Indonesian-administered West Papua and the independent State of Papua New Guinea are distinct jurisdictions. Actor registers separate the two theaters explicitly; no citation, filing, or summary may conflate them. The legacy historical repo `pacific-us-pg-papua-new-guinea-master-litigation` belongs to Track A and is out of scope here.

## Offending-Nation & Per-Nation Repo Split (owner directive 2026-12-18)
- This repo's offending-nation slot is `US`: the main culprit is **Freeport-McMoRan** (US corporate actor; PTFI/Grasberg). The December 2026 unrest chronology and response documents remain in this repo as the anchoring current event.
- Other offending nations documented in the dossier (France, Israel, Russia, UK, Serbia, Germany, Belgium, Switzerland) each received a dedicated foundation repo under naming contract v1 (`current-pacific-<ISO2>-id-west-papua-<event>`) - **created 2026-12-18** as siblings under `W:\Legal\CURRENT_EVENTS\`. PNG-theater items migrated with their nation registers (explicitly labeled). Remaining in this repo: OT-07 (Dutch legacy) and Bougainville-theater OT-08/09 (**distinct self-determining polity, not PNG-internal**; home pending owner decision) + PNG-proper OT-10.
- **Claim-ID stability:** IDs (CTX/TL/CAS/SEC/INT/FM/FR/IL/RU/OT series) are never reused or renumbered across the split. When a per-nation repo is created: its `actors/*.md` register migrates there; `claim_register.md` in this repo keeps pointer rows (ID → new repo path); both repos' `VERIFICATION_KEYS/sha256_manifest.txt` are regenerated; pipeline rows for that nation's sources move with it (event_id stays `WP-DEC2026` for unrest-anchored sources; nation-specific background sources keep their own rows).
- Until migration, the non-US registers in this repo remain the authoritative cross-theater context. Every downstream use inherits this repo's theater-isolation, allegation-discipline, defang, and victim-privacy rules.

## Custodial Roles (adapted from GRA Maintainer Council)
- **Evidence Custodian:** `03_Evidentiary_Exhibits/` - captures, CITATION_INDEX, Immutable_Ledger, hash integrity.
- **Knowledge Custodian:** `00_Master_Knowledge_Base/` - dossier/chronology/vector/actors; every fact citation-backed or explicitly labeled *user-reported/unverified*.
- **Procedural Counsel:** `01_Pleadings_and_Complaints/`, `03_Motions_and_Briefs/`, `06_Trial_and_Appellate_Prep/` - drafted work product and docket tracking.
- **Discovery Custodian:** `02_Discovery_and_Evidentiary/` - records-request matrix execution (jurisdiction-appropriate instruments).
- **Strategy/Red-Team:** `05_Strategic_Doctrines_and_Red_Team/`.
- **Pipeline Operator:** `pipeline/` - capture queue, statuses, source hunting.

## Verification Protocol (non-negotiable)
1. Every factual assertion in this repo must cite a locally hashed capture (`ID-WP-00XX`) or be explicitly labeled *user-reported/unverified* (claim tag `[U]`; allegations by named parties carry `[A]`).
2. Capture statuses: `NOT_STARTED` → `MISSING_NEEDS_SOURCE_URL` / `BLOCKED` → `CAPTURED_PENDING_REVIEW` → `INDEXED_PENDING_REVIEW` → `AUTHENTICATED_PENDING_REVIEW` → `VERIFIED`.
3. `VERIFIED` requires **(a)** a local hashed source artifact **and (b)** human/legal sign-off. Automated capture alone never yields `VERIFIED`.
4. No fabricated citations, docket IDs, record-group IDs, amounts, or authenticated-evidence claims - ever.
5. **Allegation discipline:** `[A]` items are positions of named parties (states, movements, NGOs). They must remain characterized as allegations in every downstream artifact; contested claims (e.g., RU-06 Biak basing reports vs. official denial) retain both sides on the record.
6. **Docket monitoring:** no forum selected yet. When one is, register the docket here, track filings as new `ID-WP-00XX` rows, and re-capture new filings per the current-events workflow.

## Auth Discipline
- Pushes use the `GlobalRestitutionAlliance` account only; GRA-only authorship (author AND committer) is enforced and verified post-push.
- Persistent `GH_TOKEN`/`GITHUB_TOKEN` user-level env overrides are prohibited (they previously caused account mixing).
- Repository history is single-lineage GRA content; contaminated identities were purged org-wide (see ops ledger). Pre-publication local commits carrying non-GRA identities are re-initialized before first push (this repo's scaffold history was reset 2026-12-18; nothing was ever pushed).
