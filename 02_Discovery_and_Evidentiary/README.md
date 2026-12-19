# 02_Discovery_and_Evidentiary

Records-request planning for a conflict/human-rights file. Unlike the Middletown twin (single-agency RCRA/FOIA matter), discovery here spans multiple jurisdictions and instruments:

| Jurisdiction | Instrument | Primary targets |
| --- | --- | --- |
| United States | FOIA; SEC/court records | DOJ FCPA file on PT Smelting (FM-12); defense-trade/export records |
| Indonesia | UU KIP No. 14/2008 (public transparency law); Komnas HAM channel | Polri toll/investigation records (CAS-01); TNI deployment records (SEC-02); BIN (OT-05 - likely exemption/BLOCKED) |
| United Nations | OHCHR / special-procedures access requests | West Papua entry for independent observers (INT-06/07) |
| Corporate | Securities filings; voluntary production | Freeport-McMoRan/PTFI MoU terms + security payments (FM-02/FM-10) |

**Files:**
- `records_request_matrix.csv` - request targets, instruments, linked claim IDs. **All rows `NOT_STARTED`; DRAFT - nothing submitted.**
- The full source-verification queue lives in `pipeline/current_events_west_papua_2026.csv` (30 rows, ordered).

Capture discipline per `CONTRIBUTING.md`: save artifact → SHA-256 + bytes → `ID-WP-00XX` row in `03_Evidentiary_Exhibits/CITATION_INDEX.csv` (`PENDING_LEGAL_REVIEW` + `NO_VERIFIED_WITHOUT_LOCAL_HASHED_ARTIFACT`) → update pipeline, custody log, manifests.

Guardrails: PENDING_LEGAL_REVIEW default. No fabricated citations/IDs/amounts. Blocked sources get a `BLOCKED` row with reason + workaround - never a fabricated substitute. GRA-account commits only.
