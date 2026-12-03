# MIMIC-IV

**Project:** `mimic4` · **Vocabulary:** `MIMIC4` · **Route:** configured mapping CSV. See [project settings](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/projects/mimic4/project.yml) for the class crosswalk, the configured ID split and the current reserved block. The old Tufts block end is not the source of truth.

MIMIC-IV is a critical-care data resource from the MIT Laboratory for Computational Physiology. The custom vocabulary connects MIMIC source codes and clinical meanings to OMOP. The historical curation draws on [MIMIC-IV](https://physionet.org/content/mimiciv/3.1/), the [MIMIC-IV demo](https://physionet.org/content/mimic-iv-demo/2.2/), the [Waveform Database](https://physionet.org/content/mimic4wdb/0.1.0/), and [prior OHDSI mapping work](https://github.com/OHDSI/MIMIC/tree/main/custom_mapping_csv). The [historical project README](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/legacy/MIMIC/readme.md#sources-utilized) retains fuller contributor attribution and the original curation background.

## What the mapping represents

- Source context matters. The original table and field distinguish a measurement item, a medication, a device or a value even when labels look similar. Preserve the source code, label and class; use a reviewed source-to-target relationship to standardize.
- Numeric item IDs, alphanumeric codes and longer text-derived codes all occur. Prefer a stable crosswalk and contextual keys. Use label and synonym matching to propose review candidates, not to silently pick production targets.
- Keep mapping, hierarchy and associative relationships separate. The curation table can include reviewed and unreviewed assertions and intentional exclusions. Inspect the published `Ontology/` relationship and metadata files rather than assuming one output row per input line.
- A curation `-1` marks exclusion from mappings. It is not a valid OMOP target, nor is an excluded row the same as a new Standard term with a reviewed no-match disposition.
- Treat confidence as curator metadata. Review completeness, ambiguous mappings, and handling of units/specimens remain important checkpoints.

## Historical snapshot (not a live Builder release)

Counts below were recomputed from the archived CSVs at the cited repository revision. The MIMIC4 vocabulary row identifies the snapshot as `2026-05-28`.

| Historical file or population | Rows |
| --- | ---: |
| Source mapping assertions/rows | 26,916 |
| Distinct source vocabulary/code pairs in the mapping | 24,394 |
| All `concept_delta.csv` rows, including metadata | 24,434 |
| Concepts in vocabulary `MIMIC4` (2,248 Standard, 22,146 non-standard) | 24,394 |
| Concept classes | 39 |
| Relationship deltas, including inverse rows | 57,888 |
| Synonyms | 12,024 |
| Mapping metadata | 26,696 |
| ETL-facing source-to-concept-map rows | 26,106 |

See [MIMIC-IV Developer Integration](MIMIC-IV-Developer-Integration) for installation and ETL checks. [Historical inputs and ontology](https://github.com/OHDSI/CustomVocabularyBuilder/tree/48c6361fc81011f69dddcd08c5a72c4722ee54a0/legacy/MIMIC)
