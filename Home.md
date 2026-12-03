# Custom Vocabulary Builder

CustomVocabularyBuilder (CVB) builds OMOP-compatible vocabulary extensions from SSSOM-style mapping CSVs or prepared OMOP vocabulary delta tables. It gives curators a way to propose mappings, reviewers a way to inspect exactly what changes, and implementers a versioned package to use alongside a compatible OHDSI vocabulary release. It does not load patient data or deploy a clinical ETL.
____
| I want to… | Start here |
| --- | --- |
| Browse a custom vocabulary or find the package for local use | [Find and Use a Vocabulary](Find-and-Use-a-Vocabulary) |
| Add a vocabulary or update one without changing its published IDs | [Submit or Update a Vocabulary](Submit-or-Update-a-Vocabulary) |
| Prepare a workbook or resolve a mapping question | [Mapping Input Reference](Mapping-Input-Reference) |
| Review changes before anyone writes to the database | [Review and Validate a Build](Review-and-Validate-a-Build) |
| Run the Builder or maintain releases | [Run Locally](Run-Locally) · [Release Packages and Provenance](Release-Packages-and-Provenance) |
| Find project-specific scope, source context and caveats | [Vocabulary Catalogue](Vocabulary-Catalogue) |

The Builder produces packages; the [Custom Vocabulary Browser](https://github.com/OHDSI/CustomVocabularyBrowser) is a separate tool for inspecting vocabulary content. Use the package's `Mappings/` for the build input, `Ontology/` for generated vocabulary tables and `manifest.json` to identify the build. For the original TuftsCTSI/CVB design, see [Legacy and Migration](Legacy-and-Migration).
