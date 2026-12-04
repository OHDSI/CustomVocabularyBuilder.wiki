This is the check set on the current [`main`](https://github.com/OHDSI/CustomVocabularyBuilder/tree/main/sql/checks). Error-level violations block apply; warnings need disposition. Each check declares its severity in its first line. A check that fails or times out is reported as `did not finish` with severity error, not skipped.

| Check | Severity | Scope |
| --- | --- | --- |
| [01](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/01_id_range.sql) | error | Reserved IDs and collisions with other projects or the core vocabulary |
| [02](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/02_concept_refs.sql) | error | Concept references (domain, vocabulary, class) |
| [03](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/03_concept_code_unique.sql) | error | Unique vocabulary/code pairs |
| [04](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/04_concept_validity.sql) | error | Concept validity dates and flags (an active concept ends on 2099-12-31) |
| [05](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/05_relationship_refs.sql) | error | Relationship references |
| [06](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/06_relationship_reverse.sql) | error | Inverse edges with matching validity, within the project |
| [07](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/07_relationship_validity.sql) | error | Relationship dates and flags (no future start dates) |
| [08](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/08_maps_to_target.sql) | error | Valid Standard `Maps to` and `Maps to value` targets; Standard concept mapping elsewhere; Classification source |
| [09](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/09_standard_self_map.sql) | error | Self-mapping of Standard terms |
| [10](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/10_nonstandard_unmapped.sql) | warning | Non-standard terms without a valid `Maps to` |
| [11](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/11_ancestor.sql) | error | Ancestor row integrity, direct `Is a` coverage and missing transitive ancestors |
| [12](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/12_synonym.sql) | error | Synonym text and references |
| [13](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/13_source_to_concept_map.sql) | warning | ETL map backing relationship |
| [14](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/14_vocabulary_metadata.sql) | error | Vocabulary metadata references |
| [15 (metadata fields)](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/15_mapping_metadata_fields.sql) | warning | Mapping metadata completeness and confidence range |
| [15 (metadata orphans)](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/15_mapping_metadata_orphans.sql) | warning | Mapping metadata whose source concept is not in the project |
| [15 (metadata unique)](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/15_mapping_metadata_unique.sql) | error | The same mapping recorded twice |
| [16](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/16_invalid_flagged_standard.sql) | error | Invalid concepts flagged Standard or Classification |
| [17 (structure)](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/17_replacement_structure.sql) | error | Several replacements of one kind, or a replacement that is missing or invalid |
| [17 (semantics)](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/17_replacement_semantics.sql) | warning | A replaced concept that is still valid, or a replacement without a `Maps to` |
| [18](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/18_duplicate_standard_names.sql) | warning | Duplicate Standard names |
| [19](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/19_maps_to_cardinality.sql) | warning | Multiple `Maps to` targets, or a target and its ancestor |
| [20](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/20_domain_differs_from_target.sql) | warning | Source domain differs from the domain inferred from its `Maps to` targets, or an unknown target domain |
| [21](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/21_standard_without_hierarchy.sql) | warning | Standard concepts without hierarchy |
| [22](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/22_relationship_cycles.sql) | error | Pairwise relationship cycles and inverse conflicts |
| [23](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/23_metadata_concepts.sql) | error | Special Metadata concept rules and duplicate `OMOP Extension` names |
| [24](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/24_transitive_cycles.sql) | error | Directed cycles of any length, self-loops included, in the project's `Is a`/`Subsumes` hierarchy and `Maps to` graph, including paths that leave the project through a core concept |
| [25](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/25_maps_to_value_structure.sql) | error | A `Maps to value` without exactly one valid Standard Measurement or Observation event, or an unusable value target |
| [26](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/26_maps_to_value_domain.sql) | warning | Measurement mapped to a value outside the Meas Value domain (a Builder convention, not an OMOP rule) |
| [28](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/28_domain_combination.sql) | error | `Maps to` targets whose domains cannot be combined, or a target that is missing or not a valid Standard concept |
| [29](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/29_ancestor_closure.sql) | error | Ancestor rows of the project's Standard concepts against the closure recomputed from valid `Is a` rows (missing pair, pair without a path, wrong separation) |
| [30](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/checks/30_hierarchy_compatibility.sql) | warning | `Is a` between different domains, or a relationship that defines ancestry other than `Is a`/`Subsumes` |

There is no check 27. Checks 24, 25, 26, 28, 29 and 30 were added after the first review, with the domain-inheritance rule in `build.sql` (see [Relationship and Domain Rules](Relationship-and-Domain-Rules)).

- **Scope.** Checks 06, 08 to 11, 13, 20 and 22 to 29 read only the project's own rows (`project_id`), against the project's effective concepts where they need the core vocabulary. A test fails if a check reads a delta table without that filter.
- **Check 22** is pairwise. Longer cycles, self-loops and cycles through the core vocabulary are check 24. Check 24 follows only the project's own relationship rows and the core paths they create; it does not report a cycle that already exists in the core vocabulary.
- **Check 19** warns about some multi-target structures. Combinations of target domains are checked by 28; `Maps to value` structure by 25 and 26.
- **Evidence.** `validation.csv` records, for each check, its `rule_id`, `scope`, `status` (pass, warn, fail or did not finish), `affected_rows`, `seconds` and `evidence_file`; the offending rows of each failed check are under `validation/`.
- **Not covered yet:** a comparison with the previous release that reports only newly introduced defects, a configurable table of allowed relationship and concept-class combinations, and drug-specific vocabulary checks.
