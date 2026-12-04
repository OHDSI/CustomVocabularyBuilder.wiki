## 1. Identify the source and reserve IDs

Give the project a short ID containing only lowercase ASCII letters, digits and underscores. Record the vocabulary name and ID, scope, source and version, and the upstream reuse terms. For an update, get the last published mapping and delta package first; do not allocate a fresh range for the same vocabulary. For a new project, coordinate an unused half-open block, update `projects/<id>/project.yml` and the root README together. See [Concept IDs and Lifecycle](Concept-IDs-and-Lifecycle).

## 2. Choose the input route

| Route | Submit | When to use it |
| --- | --- | --- |
| Mapping CSV | Project YAML and the mapping input, starting from the [starter files](https://github.com/OHDSI/CustomVocabularyBuilder/tree/main/docs/starter). For local runs use `--file mapping.csv`; for the configured workflow use the approved CSV export URL(s) in `sheet`. | Curators maintain editable source assertions and want Builder to generate vocabulary tables. |
| Prepared deltas | Project YAML with `legacy_dir` pointing at the prepared CSV folder, and no `sheet`. Use the filenames in [Release Packages and Provenance](Release-Packages-and-Provenance). | The vocabulary already has an OMOP-shaped delta set, established IDs, or project-specific transformation logic. |

An XLSX workbook may be used for curation, but the CLI reads CSV, not XLSX. Export the correct tab, retain source codes as text, and inspect the CSV before submission. The current GitHub workflow fetches configured CSV URLs without signing in. A Git-tracked workbook or CSV is not automatically used by that workflow unless the project is configured to read the intended input. Do not broaden permissions for restricted inputs just to make the workflow succeed.

## 3. Check locally and open a pull request

For a mapping CSV, run `bin/cvb check-sheet <project> --file mapping.csv` from the repository root after the project is configured. It reports problems by sheet and row; a mapping row with a blank or invalid `mapping_justification` is an error. For either route, describe source versions, significant semantic changes, the expected ID policy and a representative set of acceptance examples in the PR. For an update, explain every intended retirement. Keep project-level proposals separate from accepted mapping rules.

## 4. Review and request release

Run the [dry run](Review-and-Validate-a-Build) with apply unchecked. Review the candidate files and address any blocking conditions. After approval, a maintainer can use the gated apply workflow. Do not use `import-legacy` as the standard submission process; it bypasses the normal review and validation path.

A step-by-step version with the starter files is [Adding a Vocabulary](Adding-a-Vocabulary); every mapping field is in the [Mapping Field Reference](Mapping-Field-Reference).
