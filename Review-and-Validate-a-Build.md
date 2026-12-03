## Run the checks in order

1. For the CSV route, run `check-sheet`. It flags parser and workbook issues before SQL runs. Add `--db` for target existence, Standard/valid status, lookup IDs and declared target domains. Resolve errors and document any accepted warnings.
2. Run **Actions → Build vocabulary → Run workflow**, enter the configured project ID, and leave **apply** unchecked. The build transaction rolls back after writing candidate artifacts. The workflow separately runs `init` first; this can initialize or refresh shared database objects. Use a development environment and do not interpret a dry run as a guarantee of zero database-side setup.
3. Download `sheet-check-<project>` when present, `review-<project>`, and `package-<project>`. In the workflow a failed sheet check is reported as a warning and does not stop the review build; reviewers still need to act on its findings.
4. Verify the source/version, rejected or deduplicated rows, new concepts, changes to names or types, retired IDs and relationships, inverse pairs, metadata and synonym changes, and ID continuity. Inspect a small set of known edge cases end to end in the candidate.
5. Read `validation.csv`, the detail CSVs under `validation/`, and `would_abort.txt` if present. The last file lists reasons an apply would be refused. A generated candidate or green job does not, by itself, approve an apply.

## What SQL validation covers

The [SQL check files](https://github.com/OHDSI/CustomVocabularyBuilder/tree/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks) declare their severity in the first line. The build rolls back on error-level violations; warnings still require interpretation. See the [Validation Check Index](Validation-Check-Index) for the current set.

- Check both referential integrity and meaning. An active Standard target is necessary for a standardization mapping, but it does not prove semantic equivalence.
- Inspect multi-target combinations, same-event/value semantics, direction and deeper hierarchy expressly; the named checks do not constitute a general completeness guarantee.
- For GIS, include an edge spanning component vocabularies. For MIMIC-IV, follow a source code through target, domain and intended ETL destination. Keep confirmed evidence separate from a proposed correction.
- Treat release artifacts as local review material until permissions are confirmed. See [Release Packages and Provenance](Release-Packages-and-Provenance).

**Release handoff:** compare the reviewed inputs with the actual apply inputs. The current workflow can fetch a live sheet again; reviewing a candidate does not freeze the source. If the sources change, review the new candidate.
