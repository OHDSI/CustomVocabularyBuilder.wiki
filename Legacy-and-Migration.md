The [archived TuftsCTSI/CVB documentation](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/legacy/README.md) explains the original per-vocabulary organization: **Builder** for transformation, **Mappings** for curation, **Ontology** for published deltas, and **Utilities** for supporting work. Those conceptual layers remain useful. The current repository uses shared scripts plus project YAML rather than requiring the former per-project code, Apps Script schedules or Tufts-hosted runner.

| Historical resource | Current use |
| --- | --- |
| `legacy/<name>/Mappings/` | Historical curation evidence. Preserve it for comparison and link to the exact revision. It is not necessarily the active build input. |
| `legacy/<name>/Ontology/` | Historical delta set; a current build input only when the configured route selects it. |
| `legacy/<name>/Builder/`, `Utilities/` | Historical pipeline and scripts. Consult to understand earlier results; do not run them as current setup instructions. |
| `restore.sql`, `update_log.csv` | Historical operational files; not required to load a current release. No general current rollback workflow is implied. |
| Old project ranges or counts | Snapshot evidence only. Use the checked-in project configuration and selected artifact for current values. |

**Migrating an existing vocabulary:** retain prior released IDs and inputs, reconcile any duplicate or retired codes, test on a dedicated dev schema, and compare representative mappings and hierarchy before authorizing a new release. A Builder migration should not silently retire a vocabulary or hide its earlier curation record.

For project-specific material, see [MIMIC-IV](MIMIC-IV), [MIMIC-IV Developer Integration](MIMIC-IV-Developer-Integration) and [HPO Historical Integration](HPO-Historical-Integration).
