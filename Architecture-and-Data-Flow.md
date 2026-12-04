```text
Configured mapping CSVs (+ optional relationship definitions)
or prepared vocabulary delta CSVs
  -> snapshot inputs
  -> stage in PostgreSQL
  -> transform mappings or load prepared deltas
  -> compare with previous project state and validate
  -> write review evidence and the package
  -> rollback for review, or commit for approved apply
```

| Layer | Role |
| --- | --- |
| `projects/<id>/project.yml` | Project ID, half-open ID range, vocabulary IDs, input route, class and rename configuration. |
| `bin/cvb`, `R/` | CLI, sheet validation, input preparation, transaction and packaging. |
| `sql/build.sql`, `sql/import_*.sql` | Sheet transformation or prepared delta comparison and guardrails. |
| `sql/checks/`, `sql/review/`, `sql/indexes.sql` | Validation severity, detailed differences, and the core-table indexes that `bin/cvb indexes` creates. |
| Baseline vocabulary | Reference concepts and lookup tables. The Builder reads the core tables, not clinical event tables. |
| Shared `*_delta` tables | Project-specific additions keyed by `project_id`; project views combine the core with that project's additions. |
| GitHub Actions | Review and explicitly gated apply/release automation. This is not a requirement to use the historical Tufts deployment. |

A project can contain more than one vocabulary ID. For GIS, one project preserves relationships among OMOP SDOH, OMOP Exposome and OMOP GIS. Do not assume each vocabulary ID has its own release or database schema.

The Builder is distinct from the Browser and from downstream clinical ETL. Project views and deltas can be reviewed before loading, and do not reclassify clinical records automatically. For the archived per-project scripts and directory layout, see [Legacy and Migration](Legacy-and-Migration).

[Builder source](https://github.com/OHDSI/CustomVocabularyBuilder/tree/main)
