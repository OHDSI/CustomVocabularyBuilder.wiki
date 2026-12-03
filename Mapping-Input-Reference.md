# Mapping Input Reference

This reference describes the CSV reader on the documented Builder revision. It is not a new workbook contract and does not require new columns. The [starter mapping](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/docs/starter/mapping.csv) is a runnable shape example; the [sheet validator](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/R/check_sheet.R) separately warns about missing workbook-style columns.

| Field | Input rule and use |
| --- | --- |
| `source_code` | Required, nonblank. A stable source ID, read as text. Aliases: `source_concept_code`, `subject_id`. The effective vocabulary and normalized code identify the term. |
| `source_description` | Required, nonblank term label. Alias: `subject_label`. |
| `source_concept_id` | Published numeric CVB ID when known; blank or `0` for a new term. Review disagreements in the ID continuity report. |
| `source_vocabulary_id` | Defaults to the first project vocabulary. A project configured with `force_vocabulary: true` uses that vocabulary regardless of the row value. |
| `source_domain` | Explicit OMOP domain or eligible inference. Alias: `source_domain_id`. See [domain rules](Relationship-and-Domain-Rules). |
| `source_concept_class_id` | Explicit concept class; alias `source_concept_class`. If blank, Builder uses the configured class for `source_code_set`, otherwise `Suppl Concept`. |
| `source_code_set` | Key for project class selection. Alias: `source_system` in the current reader. Do not assume these represent separate provenance fields in the generated delta. |
| `source_description_synonym` | Alternative labels separated by double pipes, for example `Label A\|\|Label B`. |
| `target_concept_id` | Numeric OMOP ID. Alias: `object_id`. Use `0` or blank when there is no target; use explicit `noMatch` when asserting that a search found none. |
| `target_concept_code`, `target_vocabulary_id` | Alternative for referring to a concept in the same build; the target vocabulary defaults to the row's effective source vocabulary. Use explicit relationship/domain when inference cannot resolve this reference. |
| `relationship_id`, `predicate_id` | Supply a valid relationship or a supported predicate when there is a target. Explicit relationship takes precedence. |
| `confidence` | Numeric score from 0 to 1. It records mapping confidence, not demonstrated correctness. |
| `author_label`, `reviewer_label` | Provenance labels; aliases `author_name`, `reviewer_name`. Include authorized attribution only, not contact details. |
| `mapping_justification`, `mapping_tool`, `mapping_tool_version` | Mapping provenance. Use a SEMAPV identifier for justification when available; the sheet validator warns on other forms. |

Header matching ignores case and surrounding whitespace. Where aliases are both present, blank may be filled by the other column; conflicting values are errors. The reader ignores other columns. A field can be useful in a review workbook without being consumed by the Builder; do not assume that a column survives to `mapping_metadata.csv`.

**No match is a curation decision.** A blank target alone does not document a search. A legacy `-1` denotes exclusion from mappings in historical MIMIC curation, not an OMOP target or a synonym for a reviewed no-match row. Do not pass it through as if it were a supported current Builder status.
