A **registered project** has a configuration in the repository. A **published release** has an independently identifiable tag and package manifest. Do not infer the latter from the former. Ranges below are exact half-open intervals in this source revision.

| Project | Scope | Configured input route | Reserved ID range |
| --- | --- | --- | --- |
| [GIS / SDOH / Exposome](GIS-SDOH-and-Exposome) | Three linked vocabulary IDs | Three ordered mapping CSVs and a relationship-definition CSV | `[2051500000, 2052500000)` |
| [MIMIC-IV](MIMIC-IV) | Critical-care source terms and mappings | Configured mapping CSV | `[2061500000, 2063500000)` |
| [Psychiatry](Psychiatry) | Psychiatry custom terminology | Configured mapping CSV | `[2071500000, 2072500000)` |
| [Waveform](Waveform) | Waveform custom terminology | Prepared deltas | `[2081500000, 2082500000)` |
| [DICOM Imaging](DICOM-Imaging) | DICOM vocabulary | Prepared deltas | `[2128000000, 2128100000)` |
| [HPO Historical Integration](HPO-Historical-Integration) | HPO source terms and reviewed OMOP alignments | Archived curation reference; no registered Builder project in this revision | Not listed |

Use [GitHub Releases](https://github.com/OHDSI/CustomVocabularyBuilder/releases) to establish release availability and the manifest to establish source and baseline versions. Do not use this list to allocate or overwrite an existing ID block.

Each project page separates project scope, input provenance, validation points and downstream considerations. [Project configurations](https://github.com/OHDSI/CustomVocabularyBuilder/tree/48c6361fc81011f69dddcd08c5a72c4722ee54a0/projects)