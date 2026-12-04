# Mapping Input Reference

This is a summary of the CSV reader on the current `main`. The full field-by-field reference, with types, accepted values, when a cell may be blank, aliases and examples, is the [Mapping Field Reference](Mapping-Field-Reference); where each field ends up is in the [OMOP Metadata Crosswalk](OMOP-Metadata-Crosswalk). The [starter mapping](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/docs/starter/mapping.csv) is a runnable shape example; the [sheet validator](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/R/check_sheet.R) separately warns about missing workbook-style columns.

| Field | Input rule and use |
| --- | --- |
| `source_code` | Required, nonblank. A stable source ID, read as text. Aliases: `source_concept_code`, `subject_id`. The effective vocabulary and normalized code identify the term. |
| `source_description` | Required, nonblank term label. Alias: `subject_label`. |
| `source_concept_id` | Published numeric CVB ID when known; blank or `0` for a new term. Review disagreements in the ID continuity report. |
| `source_vocabulary_id` | Defaults to the first project vocabulary. A project configured with `force_vocabulary: true` uses that vocabulary regardless of the row value. |
| `source_domain` | Explicit OMOP domain, or inherited from the concept's `Maps to` targets (see [domain rules](Relationship-and-Domain-Rules)). Alias: `source_domain_id`. Rows for one code that give different explicit domains stop the build. |
| `source_concept_class_id` | Explicit concept class; alias `source_concept_class`. If blank, Builder uses the configured class for `source_code_set`, otherwise `Suppl Concept`. |
| `source_code_set` | Key for project class selection. Alias: `source_system` in the current reader. Do not assume these represent separate provenance fields in the generated delta. |
| `source_description_synonym` | Alternative labels separated by double pipes, for example `Label A\|\|Label B`. |
| `target_concept_id` | Numeric OMOP ID. Alias: `object_id`. Use `0` or blank when there is no target; use explicit `noMatch` when asserting that a search found none. |
| `target_concept_code`, `target_vocabulary_id` | Alternative for referring to a concept in the same build; the target vocabulary defaults to the row's effective source vocabulary. Use explicit relationship/domain when inference cannot resolve this reference. |
| `relationship_id`, `predicate_id` | Supply a valid relationship or a supported predicate when there is a target. Explicit relationship takes precedence. |
| `confidence` | Numeric score from 0 to 1. It records mapping confidence, not demonstrated correctness. |
| `author_label`, `reviewer_label` | Provenance labels; aliases `author_name`, `reviewer_name`. Include authorized attribution only, not contact details. |
| `mapping_justification` | **Required on every mapping row** (a row with a target): a SEMAPV identifier such as `semapv:ManualMappingCuration`. A blank or invalid value is an error reported with the sheet and row, and the build stops. Nothing is filled in by default, so the value records what was actually done. |
| `mapping_tool`, `mapping_tool_version` | Mapping provenance; optional. |

Header matching ignores case and surrounding whitespace. Where aliases are both present, blank may be filled by the other column; conflicting values are errors. The reader ignores columns it does not know. The exact input files are kept in `Mappings/` of every package, so an extra column such as an ORCID or affiliation survives there and in `Provenance/`, but it does not reach `mapping_metadata.csv`.

**No match is a curation decision.** A blank target alone does not document a search. A legacy `-1` denotes exclusion from mappings in historical MIMIC curation, not an OMOP target or a synonym for a reviewed no-match row. Do not pass it through as if it were a supported current Builder status.
