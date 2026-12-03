**Project:** `gis` · **Route:** mapping CSVs and relationship definitions · **Vocabulary IDs:** `OMOP SDOH`, `OMOP Exposome`, `OMOP GIS`.

These vocabulary components describe geographical and contextual information, social determinants of health, and exposures. The [GIS vocabulary documentation](https://ohdsi.github.io/GIS/vocabulary.html) is the starting point for the meaning and original sources of each component. The [project configuration](https://github.com/OHDSI/CustomVocabularyBuilder/blob/48c6361fc81011f69dddcd08c5a72c4722ee54a0/projects/gis/project.yml) defines the ordered tabs, the relationship-definition input, and controlled domain/class renames. Refer to the release manifest for the exact input versions.

**Keep the three components together.** Validate at least one relationship with endpoints from different vocabulary IDs, in the same project build and in the extracted package. A split by component without coordinated references can lose that relationship even when each subset looks valid. Compare active IDs, original codes, endpoint meaning, direction/inverses, and closure across a refresh.

**Provenance review:** check original code, source namespace, entity type and any external identifier independently of the OMOP vocabulary ID.

**Downstream use:** a vocabulary package does not install clinical extension tables or populate exposure histories. Verify the study's version of any GIS data model separately and restrict access to site-level location or exposure data as appropriate. Inspect historical source, mapping and hierarchy snapshots under [legacy/GIS](https://github.com/OHDSI/CustomVocabularyBuilder/tree/48c6361fc81011f69dddcd08c5a72c4722ee54a0/legacy/GIS), not as automatic substitutes for the active tabs.
