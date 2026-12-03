This is the check set at the [documented source revision](https://github.com/OHDSI/CustomVocabularyBuilder/tree/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks). Error-level violations block apply; warnings need disposition.

| Check | Severity | Scope |
| --- | --- | --- |
| [01](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/01_id_range.sql) | error | Reserved IDs and collisions |
| [02](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/02_concept_refs.sql) | error | Concept references |
| [03](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/03_concept_code_unique.sql) | error | Unique vocabulary/code pairs |
| [04](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/04_concept_validity.sql) | error | Concept validity dates and flags |
| [05](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/05_relationship_refs.sql) | error | Relationship references |
| [06](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/06_relationship_reverse.sql) | error | Inverse edges and matching validity |
| [07](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/07_relationship_validity.sql) | error | Relationship dates and flags |
| [08](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/08_maps_to_target.sql) | error | Valid Standard Maps to targets |
| [09](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/09_standard_self_map.sql) | error | Self-mapping of Standard terms |
| [10](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/10_nonstandard_unmapped.sql) | warning | Non-standard terms without a valid Maps to |
| [11](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/11_ancestor.sql) | error | Ancestor row integrity and direct Is a coverage |
| [12](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/12_synonym.sql) | error | Synonym text and references |
| [13](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/13_source_to_concept_map.sql) | warning | ETL map backing relationship |
| [14](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/14_vocabulary_metadata.sql) | error | Vocabulary metadata references |
| [15](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/15_mapping_metadata.sql) | warning | Mapping metadata completeness and confidence |
| [16](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/16_invalid_flagged_standard.sql) | error | Invalid concepts flagged Standard or Classification |
| [17](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/17_replacement_links.sql) | warning | Replacement-link consistency |
| [18](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/18_duplicate_standard_names.sql) | warning | Duplicate Standard names |
| [19](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/19_maps_to_cardinality.sql) | warning | Multiple Maps to targets or a target and ancestor |
| [20](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/20_domain_differs_from_target.sql) | warning | Domain mismatch for a single non-self map |
| [21](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/21_standard_without_hierarchy.sql) | warning | Standard concepts without hierarchy |
| [22](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/22_relationship_cycles.sql) | error | Pairwise relationship cycles and inverse conflicts |
| [23](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/checks/23_metadata_concepts.sql) | error | Special Metadata concept rules |

Check 22 is pairwise, not proof that an arbitrarily long hierarchy has no cycle. Check 19 warns about some multi-target structures; it is not a complete validation policy for post-coordinated values or combinations of multiple target domains. New or proposed checks belong in the source and its review, not only in this index.
