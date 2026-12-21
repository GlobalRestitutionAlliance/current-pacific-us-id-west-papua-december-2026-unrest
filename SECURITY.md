# SECURITY POLICY - Current-Events Foundation Repo

## Threat Model
The repository preserves public-record evidence about an active conflict situation, communal violence, and alleged corporate/military transgressions involving living states, corporations, and named individuals. Primary risks: silent corruption/alteration of captures; citation-index drift; **misrepresentation of allegation status** (presenting `[A]`/`[U]` material as established fact); exposure of victim personal data; accidental activation of abuse indicators (malicious domains/links); and account/auth confusion (historically observed in this workspace: env-token overrides mixing accounts).

## Integrity Controls
1. **Hash manifest:** every file is covered by `VERIFICATION_KEYS/sha256_manifest.txt`; evidence files additionally carry SHA-256 + byte size in `03_Evidentiary_Exhibits/CITATION_INDEX.csv`.
2. **Chain of custody:** `Master_Chain_of_Custody_Log.md` records each capture (timestamp, path, digest, size, status). Statuses are honest (`Captured - pending legal review`); no "Verified Authenticated" claims without sign-off.
3. **Auth hygiene:** `GH_TOKEN`/`GITHUB_TOKEN` must be cleared per-command before GitHub operations; pushes are GRA-account only and verified post-push (author AND committer).
4. **Provenance preservation:** capture method and block reasons are recorded per artifact; no silent re-capture over a hashed artifact - new versions get new citation IDs.
5. **Defang discipline:** abuse/malicious indicators remain defanged in all text (e.g., `ewestpapua[.]org`); captures of such infrastructure are quarantined as `RESTRICTED` exhibits and never linked live.
6. **Victim privacy:** exhibits carry only publicly reported victim identifiers; private personal data requires legal-necessity justification and a `RESTRICTED` flag.

## Reporting a Vulnerability or Breach
1. **Do not create a public issue** for suspected evidence tampering, compromised keys/tokens, or unauthorized commits.
2. Submit a confidential report via GitHub Private Vulnerability Reporting / Security Advisories on `GlobalRestitutionAlliance/moana-melanesia-us-id-west-papua-december-2026-unrest-master-litigation`.
3. For suspected corruption of a hashed artifact: recompute its SHA-256 against the citation index and manifest, quarantine the file, and record the incident in the custody log.

## Reversion Protocol
If a malicious or corrupted commit reaches `main`:
1. Identify the last verified milestone via the custody log / manifest.
2. Restore affected files from the manifest-verified copies (local originals under `W:\Legal` are the working source of truth; GitHub is the publication layer).
3. Record the incident, root cause, and restoration in `Master_Chain_of_Custody_Log.md` and the ops ledger.
