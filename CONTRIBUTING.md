# CONTRIBUTION PROTOCOL - Current-Events Foundation Repo

## Who May Participate
- Human-rights, conflict, and corporate-accountability counsel
- Journalists and transparency researchers (New Guinea desk)
- Data engineers and OSINT/capture specialists
- Papuan and Melanesian community representatives (in-country and diaspora)
- International-law scholars and UN/Pacific-regional observers

## Contribution Rules
1. **GRA account commits:** repository history is maintained under the `GlobalRestitutionAlliance` account; contributors submit via pull request or supply artifacts for GRA-side capture/index.
2. **Primary-source standard:** all factual/evidentiary submissions MUST include the primary source URL, publication date, and capture method. Official statements (Polri/TNI/Kemenlu, court records, UN documents, corporate filings), rights-organization reports (HRW, Amnesty, YLBHI, PCC), and major-outlet reporting preferred; unverified social media is indexed only as leads, never as primary evidence.
3. **Theater labeling (repo-specific):** every submission MUST state its theater - `WEST-PAPUA (ID-administered)` or `PNG (independent)` - per the theater-isolation rule in `GOVERNANCE.md`. Submissions conflating the two are rejected.
4. **Capture discipline:** save the artifact, compute SHA-256 + byte size, add an `ID-WP-00XX` row to `03_Evidentiary_Exhibits/CITATION_INDEX.csv` with `PENDING_LEGAL_REVIEW` + `NO_VERIFIED_WITHOUT_LOCAL_HASHED_ARTIFACT`, then update `pipeline/`, `Master_Chain_of_Custody_Log.md`, and manifests.
5. **Hash integrity:** `VERIFICATION_KEYS/sha256_manifest.txt` and `Master_Chain_of_Custody_Log.md` must be refreshed with any evidence change.
6. **No anonymous direct pushes; no history rewrites** without explicit governance sign-off.
7. **Track isolation:** current-events material only - historical/reparations content belongs in Track A repositories.

## Submitting a Capture
1. Open an issue or PR describing: source URL, publication date, capture method, why it matters (vector ID from `00_Master_Knowledge_Base/vector_matrix.csv` and claim IDs from `00_Master_Knowledge_Base/claim_register.md` if applicable).
2. Attach or link the artifact; GRA-side operator hashes, indexes, and pushes.
3. Blocked sources (bot protection, paywalls, state censorship) get a `BLOCKED` pipeline row with the block reason and a workaround note - never a fabricated substitute.
4. **Defang rule:** malicious/abuse indicators in submissions (e.g., `ewestpapua[.]org`) must arrive defanged and stay defanged in all metadata.

## Statuses
`NOT_STARTED` | `MISSING_NEEDS_SOURCE_URL` | `BLOCKED` | `CAPTURED_PENDING_REVIEW` | `INDEXED_PENDING_REVIEW` | `AUTHENTICATED_PENDING_REVIEW` | `VERIFIED` (human/legal sign-off only)
