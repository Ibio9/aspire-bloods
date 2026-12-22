# Rules

Deploy: Vercel (web) + Railway (api, db)
Live: blood.aspireshield.com · api.blood.aspireshield.com
- Admin role only via ADMIN_EMAILS, checked per request
- Editing a released report versions, never overwrites
- Every admin view of patient data is audited, not just edits
- No hard deletes anywhere
- The pipeline is **UPLOADED → PARSED → RELEASED**, with CHANGES_REQUESTED as a loop back rather than a fourth forward stage. **A clean parse reaches the patient with no human step, significantly out-of-range results included.**
- A report carrying `holdReasons` cannot be released — by automation or by a person pressing a button — until those reasons are acknowledged in the same action.
- A mail provider being down is caught, audited as `ESCALATION_FAILED`, and the release proceeds.
- Never diagnostic. The bands show where the lab's range sits, nothing more. Never label anything good, healthy, bad, concerning or danger. The vocabulary is: in range, above range, below range, significantly out. Out-of-range still points calmly at the GP with contact details inline.
- Reference ranges live on the result, not the marker
- Optimal ranges: published guidance with a named source, or an explicit entry with low/high null and the reason. Never invent one, never extrapolate from a related marker.
- **Reference ranges and marker explanations are sourced or clinician-signed, never authored by a session.**
- **A RANDOX RANGE IS NEVER OVERWRITTEN BY A PUBLISHED ONE**: reference intervals are assay-specific and belong to the analyser, method and population a laboratory validated against.
- Inventing plausible Randox spellings to close it is still refused and is not to be revisited: the exception queue catches an ABSENT mapping and nothing catches a wrong one.
- Production still refuses to start with `RANDOX_TRANSPORT=live` while the code map is the checked-in placeholder. Do not weaken it.
- Nothing real goes near the sandbox: no real names, no real dates of birth.
- `scripts/backup.sh` runs as a Railway cron service against the PRIVATE `DATABASE_URL` — never a publicly-exposed Postgres, which is why it is not a GitHub Action.
- **Never `CLINIC_CONTACT_EMAIL`** — a backup failure is not something a patient is told about.
- Prisma records applied migrations by name, so deleting a directory a deployed database has already recorded turns the next `migrate deploy` into a drift error
- **The `supersedes` arrays in seed.ts are HISTORY and are not editable**: they are matched exactly against what is stored, so a find-and-replace that "tidied" them would strand every database still holding the old text, which would then be left alone for ever on the grounds that a human must have written it.
