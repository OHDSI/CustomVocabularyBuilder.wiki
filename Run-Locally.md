## Before running

Use a shell at the root of a checkout. On Windows, a compatible Bash/Linux environment with R and Java is one option; the commands below use a Unix-style shell. Install R, a compatible JDK, and the R packages `DatabaseConnector`, `SqlRender`, `yaml`, and `jsonlite`. Database runs need the PostgreSQL JDBC driver (`DATABASECONNECTOR_JAR_FOLDER` can point at an approved local driver; the default directory is `~/.cvb/jdbc`).

```bash
Rscript -e 'install.packages(c("DatabaseConnector", "SqlRender", "yaml", "jsonlite"))'
PROJECT=mimic4  # Change this to your configured project ID.
bin/cvb check-sheet "$PROJECT" --file mapping.csv
```

Set `PROJECT` to your configured project ID and use an actual CSV path. The check without `--db` does not connect to PostgreSQL. For the configured sheet, omit `--file`; this can fetch the CSV from the network.

## Development database

Provide approved `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` and deployment-approved TLS settings in your environment or secret store. Do not paste secrets into the command history or repository. `CVB_CORE` defaults to `vocabulary`; `CVB_SCHEMA` defaults to the core schema. Use an existing, separately writable delta schema where practical, and grant no write access to the baseline vocabulary tables. CVB does not create schemas. Initialization creates or refreshes Builder objects and registers projects.

```bash
bin/cvb init
bin/cvb check-sheet "$PROJECT" --file mapping.csv --db
bin/cvb build "$PROJECT" --file mapping.csv --dry-run
```

For a project configured to use prepared deltas, omit the sheet check and `--file`; the configured `legacy_dir` is the input. For multi-tab projects, use the configured ordered sources unless you intend to replace the mapping input for the run; do not accidentally build a full update from one tab.

## Indexes and timeouts

Run `bin/cvb indexes` once against a database with a large core vocabulary. It creates four indexes on the core tables (`concept_relationship` on `(concept_id_1, relationship_id)` and `(concept_id_2, relationship_id)`, `concept_ancestor` on `(ancestor_concept_id)`, and `concept` on `(vocabulary_id, concept_code)`) with `CREATE INDEX CONCURRENTLY IF NOT EXISTS`, so it is safe to repeat and does not block readers, but the account needs permission to create indexes on those tables. The checks set `enable_nestloop = off` for their own session and reset it afterwards. Environment variables: `CVB_CHECK_TIMEOUT` (seconds allowed per check, default 900) and `CVB_CHECKS` (a regular expression that runs only the matching checks, for example `CVB_CHECKS='^24'`).

## After the dry run

Review `release/<project>/review/` and `release/<project>/package/`. Stop on an unexpected rejection, retirement or apply blocker. `bin/cvb validate <project>` checks the installed project state, not the rolled-back candidate. `bin/cvb export <project>` writes current delta CSVs separately from the candidate package. **Do not remove `--dry-run` as a troubleshooting step**; an apply can write changes. See [Troubleshooting](Troubleshooting).
