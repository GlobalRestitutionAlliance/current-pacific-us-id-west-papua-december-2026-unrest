# 03_Evidentiary_Exhibits

Evidence repository. `CITATION_INDEX.csv` (22-column schema; **0 rows yet** - reserved prefix **ID-WP-0001..**) + `Immutable_Ledger/` (hashed source artifacts). **Captures to date: ZERO.** All knowledge-base content is currently *user-reported/unverified*; nothing here is `VERIFIED` without a local hashed artifact + human/legal sign-off (`GOVERNANCE.md`).

## Exhibit naming (Immutable_Ledger)

```
ID-WP-<4-digit number>_<slug>.<ext>
e.g. ID-WP-0001_hrw-2006-freeport-security-payments-study.pdf
     ID-WP-0002_amnesty-security-lab-web-of-surveillance-2024.pdf
     ID-WP-0003_threads-post-olla-kambuay-screenshot.png
```

- Numbers assigned sequentially; never reused or renumbered. Slugs lowercase, hyphenated.
- Each artifact MUST have a matching `CITATION_INDEX.csv` row (`PENDING_LEGAL_REVIEW` + `NO_VERIFIED_WITHOUT_LOCAL_HASHED_ARTIFACT`) and a `Master_Chain_of_Custody_Log.md` entry before commit.

## Handling rules

1. **Chain of custody:** record source, capture date, capture method per artifact. For social-media captures: URL, capture time, capturing account, whether the original still exists.
2. **Defang discipline:** abuse/malicious indicators (e.g., `ewestpapua[.]org`) stay defanged in all filenames, metadata, and exhibit text - never store a live resolvable abuse domain.
3. **Victim privacy:** only publicly reported victim identifiers; private personal data requires legal-necessity justification and a `RESTRICTED` flag in the index's `quality_flag`.
4. **Allegations stay allegations:** exhibits supporting `[A]` claims must not be titled/summarized in adjudicative language ("proves", "guilty").
5. **Large binaries (>25 MB):** decide on git-lfs vs. external storage BEFORE adding; document split mirrors with combined SHA-256 if GitHub's 100 MB limit forces splitting (Middletown-twin precedent: US-IAA-0165 part1/part2/SPLIT_NOTE).
6. **No silent re-capture** over a hashed artifact - new versions get new citation IDs.

**Guardrails:** PENDING_LEGAL_REVIEW default. No fabricated citations/IDs/amounts/authenticated-evidence claims. GRA-account commits only. Current-events track (Track B) - separate from historical/reparations track.
