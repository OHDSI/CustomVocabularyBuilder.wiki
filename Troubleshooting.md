| Symptom | What to check | Safe next action |
| --- | --- | --- |
| CLI cannot find `R/cvb.R` | Working directory | Change to the repository root and retry the check. |
| Missing R package or JDBC driver | R/JDK installed in the running environment; approved dependency source and driver location | Install in the intended workspace or use approved local packages/drivers. Do not weaken network controls. |
| Project not found | Folder name and `project_id`; both use the same ID | Check the project configuration and selected Git ref. |
| CSV cannot be read | Correct tab/export link, CSV rather than XLSX or HTML; permissions | Test a local approved CSV via `--file`. Do not make restricted content public. |
| Alias collision or unknown predicate | Canonical and alias columns disagree; relationship undefined | Make the values agree or keep one spelling. Check [mapping rules](Relationship-and-Domain-Rules). |
| Concept is skipped | Missing code, label, target/relationship, or a domain that cannot be inferred | Inspect row dispositions or build summary. Correct the source, not the generated CSV. |
| Existing ID differs | Wrong project/vocabulary, code normalization, or an outdated workbook | Compare to the last published package and `id_continuity.csv`; do not allocate over it. |
| Too many retirements | Wrong sheet, partial source, or deliberate bulk change | Compare full inputs against the prior version; do not bypass the guard. |
| TLS/permission error | Approved endpoint, trust settings, core read/write separation, and delta-schema permissions | Follow site configuration; do not disable verification to proceed. |
| Browser fails to load | Selected the ZIP root rather than `Ontology/`, missing tables, unsupported package layout | Extract the full archive, select `Ontology/`, and record the release/Browser versions if still failing. |
| Candidate and release differ | Commit, baseline, live input, apply-time database state | Compare manifests and re-review changes. Do not call the release the reviewed candidate without evidence. |
| `would abort`: N mapping rows have a blank or invalid `mapping_justification` | `review/justification_issues.csv` (sheet, row, value) | Fill in a SEMAPV identifier such as `semapv:ManualMappingCuration` for what was actually done. Nothing is defaulted. |
| `would abort`: Is a cycle, or check 24 fails | `validation/24_transitive_cycles.csv`; `Is a` rows that point to themselves or loop back, including through a core concept | Remove or restructure the offending `Is a` rows in the sheet. |
| `would abort`: sheet IDs belong to a concept with another code or vocabulary | `id_continuity.csv` | Correct the `source_concept_id`, or clear it; the build matches by code. |
| Check `did not finish` | `validation.csv` status and the error in `validation/<check>.csv`; `CVB_CHECK_TIMEOUT` | Run that check alone with `CVB_CHECKS`; check that `bin/cvb indexes` has been run on the core tables. |
| A Standard concept became non-Standard | `standard_status_changes.csv` | Expected when the sheet maps it to another concept. Remove the mapping to keep it Standard. |
| A run is stuck on connecting, or `CREATE OR REPLACE VIEW` waits | `pg_stat_activity` for sessions left by a cancelled run | Cancelled GitHub runs can leave database sessions holding locks. Ask the database owner to end the orphaned sessions. |
