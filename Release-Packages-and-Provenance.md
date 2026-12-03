## What to expect

| Path | Purpose |
| --- | --- |
| `Mappings/` | Exact input snapshots for that run. Sheet builds store numbered mapping CSVs and, if configured, the relationship-definition CSV. Prepared-delta builds snapshot the input delta CSVs here. |
| `Ontology/` | Generated/project delta tables, using the established CSV filenames. Use this extracted directory for Browser inspection. |
| `Provenance/input_rows.csv` | Sheet route only: per-input-row trace from file and row number to disposition, reason and output IDs where available. A prepared-delta package does not contain this row-level CSV; the release workflow can still create an empty `Provenance/` directory. |
| `manifest.json` | Project and release/candidate identifier, creation time, build commit, core vocabulary version, applicable abort reasons and MD5 checksums for listed inputs/outputs. Source URLs may be present. |

`Ontology/` files expected by the prepared-delta loader:

- `concept_delta.csv`, `concept_relationship_delta.csv`, `concept_ancestor_delta.csv`, `concept_synonym_delta.csv`
- `vocabulary_delta.csv`, `domain_delta.csv`, `concept_class_delta.csv`, `relationship_delta.csv`
- `source_to_concept_map.csv`, `mapping_metadata.csv`

The first eight correspond to vocabulary delta tables. The latter two carry derived ETL mappings and mapping-level metadata, respectively; neither substitutes for the original input. Prepare header-only files where the project has no rows for an expected file. Historical `restore.sql` and `update_log.csv` are not current prepared-delta inputs.

## What an approver should check

1. Verify input rights and the proposed visibility of the whole archive. Inspect original labels, free text, attribution, report columns, source URLs and any restricted vocabulary content. Code licensing does not authorize redistribution of third-party inputs.
2. Record the candidate commit, baseline vocabulary version and input checksums. A live source can change between dry run and apply; the pinned workflow does not enforce a byte-identical review-to-apply checksum gate. Use stable approved inputs where possible and do not proceed against changed inputs without review.
3. After an authorized apply, verify the release status, tag, commit, input and output checksums, and open `Ontology/` in the Browser. The apply workflow commits the build before publishing the release; if publication fails, verify the committed database state before deciding how to recover.
4. Preserve prior tags and manifests. Keep restricted sources in the authorized review process, not in the public archive. The workflow does not automatically redact them.

[Package writer](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/R/cvb.R) · [Release workflow](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/.github/workflows/build.yml)
