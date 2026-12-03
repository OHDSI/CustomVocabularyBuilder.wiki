The following table describes the [checked-in Builder conversion](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/sql/build.sql), not general equivalence rules for SKOS or OMOP. When a target is supplied, a recognized explicit `relationship_id` overrides predicate-based conversion.

| Predicate | Current fallback | Review point |
| --- | --- | --- |
| `exactMatch`, `closeMatch` | `Maps to` | Verify active Standard target and acceptable semantic loss; the predicate distinction remains useful in curation. |
| `broadMatch` | `Is a` | Source child to broader target. |
| `narrowMatch` | `Subsumes` | Source parent to narrower target. Check both direction and inverse. |
| `relatedMatch` | Depends on target domain, below. | An association is not a substitute for a standardization or hierarchical relationship. |
| `noMatch` | No external mapping; use target `0` (or blank) with an explicit source domain. | Review whether a new local Standard concept is warranted; a row alone does not prove equivalence is absent. |

The `skos:` prefix is optional for supported predicate strings. The `relatedMatch` fallback is:

| Target domain | OMOP relationship |
| --- | --- |
| Procedure | `Has asso proc` |
| Condition | `Has asso finding` |
| Measurement | `Has measurement` |
| Observation or Device | `Has relat context` |
| Visit | `Has asso visit` |

For another target domain, do not infer a relationship from this table. Provide an explicit, reviewed relationship when supported. Custom relationship definitions use `relationship_id,relationship_name,is_hierarchical,defines_ancestry,reverse_relationship_id`; the current closure is built using `Is a` edges, not arbitrary flagged edges.

### Domain and value decisions

- An explicit source domain is preferred when the mapping is ambiguous. With no explicit domain, the Builder can infer it only from one eligible plain `Maps to` to a Standard concept and no competing `Maps to` or `Maps to value`. Do not assume inheritance for cross-domain combinations or roll it up pair by pair. Hierarchical and associative targets do not supply a domain. Existing concepts keep their assigned domain; a new concept without a resolvable domain is skipped.
- `Maps to value` is an explicit OMOP relationship, not an automatic SKOS conversion. Use it for a reviewed decomposition of a source meaning into an event plus a value. It does not encode a list of mutually exclusive possible answers. Do not model permissible alternatives as multiple asserted values; define and review a separate value-set relationship if that is the intended semantics.
- Multiple mapping targets, missing value context and multi-hop hierarchies deserve manual review. Do not treat an automated pass as approval of these semantics. Proposed rules under discussion are not described here as already enforced.
