## What to expect

| Path | Purpose |
| --- | --- |
| `Mappings/` | Exact input snapshots for that run. Sheet builds store numbered mapping CSVs and, if configured, the relationship-definition CSV. Prepared-delta builds snapshot the input delta CSVs here. |
| `Ontology/` | Generated/project delta tables, using the established CSV filenames. Use this extracted directory for Browser inspection. |
| `Provenance/input_rows.csv` | Sheet route only: per-input-row trace from file and row number to the concept and relationship it produced, its author, reviewer, predicate and justification, and its disposition (produced a new relationship, supported an existing one, defined a concept only, duplicate of an earlier row, or rejected with the reason). A prepared-delta package has no sheet rows to trace, so it does not contain this CSV; the project's pull request should say where the original mappings are kept. |
| `manifest.json` | Project and release/candidate identifier, creation time, build commit, core vocabulary version, applicable abort reasons and MD5 checksums for listed inputs/outputs. Source URLs may be present. |

`Ontology/` files expected by the prepared-delta loader:

- `concept_delta.csv`, `concept_relationship_delta.csv`, `concept_ancestor_delta.csv`, `concept_synonym_delta.csv`
- `vocabulary_delta.csv`, `domain_delta.csv`, `concept_class_delta.csv`, `relationship_delta.csv`
- `source_to_concept_map.csv`, `mapping_metadata.csv`

The first eight correspond to vocabulary delta tables. The latter two carry derived ETL mappings and mapping-level metadata, respectively; neither substitutes for the original input. Prepare header-only files where the project has no rows for an expected file. Historical `restore.sql` and `update_log.csv` are not current prepared-delta inputs.

## Release layout

An apply publishes a GitHub release containing a ZIP of `Mappings/`, `Ontology/`, `Provenance/` and `manifest.json`. The same files are also committed under `projects/<project>/` on a commit that carries the release tag, so a reviewer or the Browser can open an individual CSV at that tag without downloading the ZIP. The ZIP and the standalone files come from the same reviewed build. A project that sets `publish_mappings: false` in `project.yml` leaves the source mapping snapshots (`Mappings/`) out of both. The `Ontology/` CSVs are the Browser-compatible vocabulary tables; where each metadata field goes is in the [OMOP Metadata Crosswalk](OMOP-Metadata-Crosswalk). This publish step has not yet run on a real apply.

## What an approver should check

1. Verify input rights and the proposed visibility of the whole archive. Inspect original labels, free text, attribution, report columns, source URLs and any restricted vocabulary content. Code licensing does not authorize redistribution of third-party inputs.
2. Record the candidate commit, baseline vocabulary version and input checksums. A live source can change between dry run and apply; the pinned workflow does not enforce a byte-identical review-to-apply checksum gate. Use stable approved inputs where possible and do not proceed against changed inputs without review.
3. After an authorized apply, verify the release status, tag, commit, input and output checksums, and open `Ontology/` in the Browser. The apply workflow commits the build before publishing the release; if publication fails, verify the committed database state before deciding how to recover.
4. Preserve prior tags and manifests. Keep restricted sources in the authorized review process, not in the public archive. The workflow does not automatically redact them.

[Package writer](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/R/cvb.R) · [Release workflow](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/.github/workflows/build.yml)
