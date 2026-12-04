The following table describes the [checked-in Builder conversion](https://github.com/OHDSI/CustomVocabularyBuilder/blob/main/sql/build.sql), not general equivalence rules for SKOS or OMOP. When a target is supplied, a recognized explicit `relationship_id` overrides predicate-based conversion.

| Predicate | Current fallback | Review point |
| --- | --- | --- |
| `exactMatch`, `closeMatch` | `Maps to` | Verify active Standard target and acceptable semantic loss; the predicate distinction remains useful in curation. |
| `broadMatch` | `Is a` | Source child to broader target. |
| `narrowMatch` | `Subsumes` | Source parent to narrower target. Check both direction and inverse. |
| `relatedMatch` | Depends on target domain, below. | An association is not a substitute for a standardization or hierarchical relationship. |
| `noMatch` | No external mapping; use target `0` (or blank) with an explicit source domain. The row is reported as `reviewed: no match`. | Review whether a new local Standard concept is warranted; a row alone does not prove equivalence is absent. |

The `skos:` prefix is optional for supported predicate strings. The `relatedMatch` fallback is:

| Target domain | OMOP relationship |
| --- | --- |
| Procedure | `Has asso proc` |
| Condition | `Has asso finding` |
| Measurement | `Has measurement` |
| Observation or Device | `Has relat context` |
| Visit | `Has asso visit` |

For another target domain, do not infer a relationship from this table. Provide an explicit, reviewed relationship when supported. Custom relationship definitions use `relationship_id,relationship_name,is_hierarchical,defines_ancestry,reverse_relationship_id`; the current closure is built using `Is a` edges, not arbitrary flagged edges.

### Domain inheritance

An explicit `source_domain` is used as given. When a concept has none, the build resolves its domain from its plain `Maps to` targets that are Standard concepts; `Maps to value` targets never contribute. `domain_resolution.csv` in the review files shows how every concept was resolved.

| Distinct target domains | Result |
| --- | --- |
| One | That domain is used. |
| Measurement with Condition, Device or Drug; Procedure with Condition; Condition with Device or Drug; Observation with Device or Drug | Prohibited pair: nothing is inherited and the concept needs an explicit domain and review. |
| Any other combination | The highest priority wins: Measurement, then Procedure, Condition, Drug, Device, Observation. |
| A domain that is unknown | Needs review; nothing is inherited. |

Different explicit domains for one code abort the build. An existing concept keeps its published domain; a new concept whose domain cannot be resolved is skipped. Check 20 warns when a source domain differs from the inferred one, and check 28 rejects target domains that cannot be combined, or a target that is missing or not Standard.

### Values, Standard status and hierarchy

- `Maps to value` is an explicit OMOP relationship, not an automatic SKOS conversion. Use it for a reviewed decomposition of a source meaning into an event plus a value. It does not encode a list of mutually exclusive possible answers. A source concept with a value needs exactly one valid Standard Measurement or Observation event target (check 25). A Measurement mapped to a value outside the Meas Value domain is a warning (check 26), a Builder convention and not an OMOP rule. Observation values may come from any appropriate domain.
- A Standard concept must not map to another concept (check 08). When the sheet maps an existing Standard concept to a different concept, the build makes it non-Standard and lists it in `standard_status_changes.csv`. A row that maps a concept to itself is the Standard-concept convention and does not count. A non-Standard concept is never promoted.
- `noMatch` with no relationship is recorded in `input_rows.csv` as `reviewed: no match`, which distinguishes it from an unreviewed concept without a mapping.
- The ancestor table is built from `Is a` rows only (check 30 warns about other relationships that define ancestry). A cycle in the hierarchy, including one that passes through a core concept, stops the apply (check 24).
- Multiple mapping targets, missing value context and multi-hop hierarchies still deserve manual review. An automated pass is not approval of these semantics.
