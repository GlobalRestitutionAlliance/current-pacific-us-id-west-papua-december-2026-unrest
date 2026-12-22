# pacific-us-west-papua-master-litigation

**Track:** `Current` (Track B) - **Continent:** `pacific` - **Offending nation:** `US` - **Location:** `ID-West-Papua` (Indonesian-administered West Papua and highland Papua provinces; trigger event Kendari, Southeast Sulawesi) - **Event:** December 2026 communal/political unrest wave + foreign corporate/military actor dossier, island of New Guinea

This repository is a **foundation repo for the GRA current-events track** - the structural twin of `north-america-us-ia-middletown-lead-azide-detonation-master-litigation`, adapted for a contemporary conflict / human-rights / corporate-accountability file. Naming contract v1 (`<track>-<continent>-<offending-nation>-<location>-<event>`, lowercase kebab-case): see `GlobalRestitutionAlliance/ops-meta-repo-registry`.

**Offending nation:** `US` - per owner directive 2026-12-18, the main culprit documented in this repo is **Freeport-McMoRan** (US corporate actor; PT Freeport Indonesia / Grasberg complex; `00_Master_Knowledge_Base/actors/freeport_mcmoran.md`). Other offending nations documented in this dossier (France, Israel, Russia, United Kingdom, Serbia, Germany, Belgium, Switzerland) each receive their own dedicated per-nation foundation repo under the same naming contract; their registers were migrated 2026-12-18 to dedicated sibling repos: FR -> `pacific-fr-west-papua-master-litigation`; IL -> `pacific-il-west-papua-master-litigation`; RU -> `pacific-ru-west-papua-master-litigation`; GB -> `pacific-gb-west-papua-master-litigation`; RS -> `pacific-rs-west-papua-master-litigation`; DE -> `pacific-de-west-papua-master-litigation`; BE -> `pacific-be-west-papua-master-litigation`; CH -> `pacific-ch-west-papua-master-litigation`. `actors/other_actors.md` remains here reduced to OT-07 (Dutch legacy) + Bougainville-theater OT-08/09 (distinct self-determining polity - not PNG; home pending owner decision) + PNG-proper OT-10. Split rules: `GOVERNANCE.md` § "Offending-Nation & Per-Nation Repo Split". Claim IDs are stable across the split.

## Event (as documented by user-provided material - ZERO captured artifacts yet)

On **2026-12-01**, a Papuan student dormitory at Halu Oleo University in **Kendari, Southeast Sulawesi** was firebombed after police dispersed an AMP-organized rally marking the 65th anniversary of the 1961 Morning Star declaration; one person was killed. A fabricated rumor that "18 Papuan students were killed" went viral overnight on Threads/X; by **2026-12-02** synchronized retaliatory riots erupted across **Jayapura, Wamena, Nduga, Manokwari, Timika (Mimika), and Sorong** in Indonesian-administered West Papua. The source material describes at least **62 dead** (at least **64** per AFP/The Guardian) and **69 injured** as of 2026-12-04, **>11,000 displaced**, deployment of 1,900 additional police and 13,751 military personnel on standby, and **≥5,334** non-Papuan migrants repatriated by 2026-12-15. The material also documents foreign corporate/military actors with footprints in West Papua and/or PNG: Freeport-McMoRan (US), Thales/Airbus/Dassault/Nexter/Naval Group/TotalEnergies (France), Elbit/IWI/Wintego/Intellexa (Israel), Rosoboronexport/Kazan Helicopters (Russia), BP (UK), Krušik (Serbia), plus Germany/Belgium/Switzerland hardware - each registered in `00_Master_Knowledge_Base/actors/`.

**Every fact above is USER-REPORTED / UNVERIFIED.** No primary source has been captured or hashed for this repository yet.

## Status

**PENDING_LEGAL_REVIEW - SCAFFOLD, ZERO CAPTURES.** Citation index: **0 rows** (`03_Evidentiary_Exhibits/CITATION_INDEX.csv`; reserved prefix **ID-WP-0001..**). Pipeline queue: **38 rows** (21 core + 17 contributed December 2026 leads, `WP-LEAD-0008/0033/0059..0073`; `pipeline/current_events_west_papua_2026.csv`). Knowledge base: **118 claim IDs** (CTX/TL/CAS/SEC/INT/FM/FR/IL/RU/OT series), all tagged `[U]` user-reported/unverified or `[A]` allegation, indexed in `00_Master_Knowledge_Base/claim_register.md`. **Nothing here is `VERIFIED`** - that requires a local hashed source artifact + human/legal sign-off per `GOVERNANCE.md`.

### Claim-tag legend (maps to GRA verification protocol)

| Tag | Meaning | GRA mapping |
| --- | --- | --- |
| `[U]` | Unverified - as provided (user-reported) | *user-reported/unverified*; pipeline `MISSING_NEEDS_SOURCE_URL` |
| `[P]` | Partially verified (element corroborated; details differ) | requires captured artifact; still `PENDING_LEGAL_REVIEW` |
| `[V]` | Verified | only after local hashed capture + human/legal sign-off |
| `[C]` | Contradicted (public record conflicts; retained with note) | conflict note mandatory |
| `[A]` | Allegation by a named party | never to be presented as established fact |

## Structure (Middletown-parallel, adapted)

```
README.md                              this file
00_Master_Knowledge_Base/              exec summary, chronology, casualties, security/international responses,
                                       colonial background, claim register, actors registry (CSV), vector matrix (CSV),
                                       actor allegation registers (actors/*.md) - all user-reported/unverified
01_Pleadings_and_Complaints/           drafted pleadings (future work product; none yet)
02_Discovery_and_Evidentiary/          records-request matrix (jurisdiction-appropriate instruments) - DRAFT, not submitted
03_Evidentiary_Exhibits/
  CITATION_INDEX.csv                   evidence index (sha256/bytes/provenance/capture method) - 0 rows yet
  Immutable_Ledger/                    hashed source artifacts - none yet (ID-WP-00XX naming reserved)
03_Motions_and_Briefs/                 drafted briefs (future work product; none yet)
05_Strategic_Doctrines_and_Red_Team/   adversarial/strategy analysis
06_Trial_and_Appellate_Prep/           merits-prep workspace (no forum selected yet)
07_Enforcement_and_Restitution/        enforcement planning (contingent)
99_Archives_and_Manifests/             archives
pipeline/                              source/capture queue (38 rows: 21 core + 17 contributed December 2026 leads)
VERIFICATION_KEYS/sha256_manifest.txt  repo-wide file hash manifest
Master_Chain_of_Custody_Log.md         custody log (captures; honest statuses - no "Verified Authenticated" claims)
GOVERNANCE.md / LICENSE.md / CONTRIBUTING.md / SECURITY.md
```

Adaptation notes vs. the Middletown twin: this is a **conflict/human-rights/corporate-accountability** file, not a single-agency administrative matter. `00_Master_Knowledge_Base/vector_matrix.csv` holds placeholder legal-theory vectors (V-01..V-06, all `NOT_STARTED`) pending counsel selection. `02_Discovery_and_Evidentiary/` uses jurisdiction-appropriate records instruments (U.S. FOIA for DOJ/FCPA artifacts; Indonesia UU KIP No. 14/2008 for Polri/TNI/BIN; UN/OHCHR access requests) instead of a single-agency FOIA matrix. No docket exists yet; when a forum is selected it is registered in `GOVERNANCE.md` and tracked as new ID-WP rows.

## Guardrails (project-wide)

- No fabricated citations, docket IDs, record-group IDs, amounts, or authenticated-evidence claims.
- No `VERIFIED` without a local hashed source artifact + human/legal sign-off.
- Captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED` / `PENDING_LEGAL_REVIEW`.
- **Theater separation (hard rule):** Indonesian-administered West Papua is NOT the independent State of Papua New Guinea. Never conflate the two theaters in any citation, filing, or summary. The legacy `pacific-us-pg-papua-new-guinea-master-litigation` repo is a different track/repository - no conflation there either.
- **Allegation discipline:** `[A]`-tagged claims are positions of named parties; downstream use must keep them as allegations.
- **Defang discipline:** abuse/malicious indicators (e.g., `ewestpapua[.]org`) remain defanged everywhere, including capture metadata and exhibits.
- **Victim-privacy discipline:** only publicly reported victim identifiers; no private personal data in exhibits unless legally necessary (flag `RESTRICTED`).
- **Auth discipline:** pushed with the `GlobalRestitutionAlliance` account only; GRA-only authorship (author AND committer) enforced and verified post-push.
- Current-events track is separate from the historical track - no conflation.

## Known internal reconciliation flags (adversarial review 2026-12-18)

- **PARTIAL casualty table:** per-location rows account for 54 of the 62/64+ headline dead; Timika/Mimika & Sorong row carries no count in the source material. Flagged in `00_Master_Knowledge_Base/casualties_displacement.md`.
- **UNRECONCILED repatriation math:** listed destinations sum to ~3,106-4,105 against the stated 5,334 total (short ≥1,229). Same file.
- Both are first-priority items in the verification queue (`pipeline/`, rows for SRC-004..008/019 equivalents).

## Next actions

1. Prioritize the 17 contributed December 2026 leads (WP-LEAD-0008/0033/0059..0073, QUEUED at the tail of the pipeline; they cover the event core incl. Jakarta UN-office protest transcripts) and the core rows: event-core tolls/trigger (Polri, AFP/Guardian, arrest coverage) → actor registers (Amnesty Security Lab 2024; Queen Mary/Tangguh 2025; Banti wreckage 2020; Freeport MoU/mud-rush/FCPA; Oksibil/Biak; Kiwirok/Krušik) → background (HRW 2006; Act of Free Choice records; Wamena 2019).
2. For each capture: save artifact → SHA-256 + bytes → `ID-WP-00XX` row in `CITATION_INDEX.csv` (`PENDING_LEGAL_REVIEW` + `NO_VERIFIED_WITHOUT_LOCAL_HASHED_ARTIFACT`) → update `pipeline/`, `Master_Chain_of_Custody_Log.md`, and `VERIFICATION_KEYS/sha256_manifest.txt` → flip claim tags in `claim_register.md` only on sign-off.
3. Legal-review the reconciliation flags; select vectors in `vector_matrix.csv` with counsel.

**2026-12-22 addition - US-oppression vector index:** `00_Master_Knowledge_Base/us_oppression_catalog.csv` (14 items, US-ITEM-0001..0014: 1945-1962 diplomatic pressure and NYA mediation, 1963-1969 AoFC acquiescence, 1967 contract-first Freeport COW, Grasberg extraction/displacement, ~US$60M security-force payments 1974-2004, Leahy/Det-88 training, Kissinger 1988 (1967 link debunked per compilation sec 15), Ajkwa tailings, 2018 ownership, 2025 mud rush, 2026 life-of-resource MoU) x 20 evidence families = **280 vectors** (US-VEC-0001..0280) in `.antigravity/knowledge/vector-index-us/`, generated by `pipeline/generate_vectors.py` (counts computed, never hard-coded). The December-unrest WPC-VEC index in `vector-index/` is untouched. All entries RESEARCH_QUEUE / PENDING_PRIMARY_SOURCE; anchors are leads, not captured evidence.
