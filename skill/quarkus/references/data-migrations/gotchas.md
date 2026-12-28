# Quarkus Data Migrations Gotchas

Common Flyway and Liquibase pitfalls, symptoms, and fixes.

## Migration history safety

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Validation fails with checksum mismatch | An applied migration file was edited after execution | Restore the original file if possible; otherwise create a new migration and use `repair()`, which realigns the stored checksums, only as a deliberate recovery step |
| Flyway fails with an unsupported database error | The Flyway module for the database is missing | Add it, for example `org.flywaydb:flyway-mysql` for MariaDB. See [api.md](./api.md#extension-entry-points) |
| Team databases diverge after a rebase | Older migration files were renamed, deleted, or reordered | Treat applied migrations as append-only and add a new versioned file instead |
| Validation fails after editing an executed Liquibase changeSet | An applied changeSet was modified after execution | Keep applied changeSets unchanged and add a new changeSet for the change |

## Baseline mistakes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with `Found non-empty schema(s) "public" but no schema history table` | The schema already has tables, for example from Hibernate ORM, from hand-written SQL, or from Liquibase | For an existing schema, set a baseline (see [configuration.md](./configuration.md#baseline-existing-schemas-flyway)). Do not use Flyway and Liquibase in the same schema |
| Flyway marks a schema as initialized but expected objects are missing | `baseline-on-migrate` was enabled on the wrong database or at the wrong version | Use baseline only when onboarding an existing schema you already trust, and choose an explicit baseline version |
| First migration never runs on a legacy database | Baseline created history without matching the actual schema state | Compare the real schema to the intended baseline before enabling automatic baseline |

## Reactive and datasource wiring

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Flyway or Liquibase does not run for an otherwise reactive application | Only the reactive client is configured | Add JDBC datasource support and the matching JDBC driver extension because both tools use JDBC internally |
| Named datasource migrations hit the wrong schema | Flyway or Liquibase properties were configured on the default datasource instead of the named one | Use `quarkus.flyway.<name>.*` or `quarkus.liquibase.<name>.*` keys and `@FlywayDataSource("name")` or `@LiquibaseDataSource("name")` for injection |

## Validation and startup surprises

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Startup fails with missing or future migration errors | The history table references scripts not present in configured locations | Restore the expected files, correct `locations`, or after review use `ignore-missing-migrations`, `ignore-future-migrations`, or `ignore-migration-patterns` |
| Migration succeeds locally but fails in another environment | Database-specific SQL or schema assumptions differ | Test migrations against the same database family and schema layout used by the target environment |
| Expected Liquibase changeSet does not run | Context or label filter excludes it | Check `quarkus.liquibase.contexts` and `quarkus.liquibase.labels`, and pass `createContexts()` and `createLabels()` in programmatic calls |
| Liquibase validation does not run at startup | `validate-on-migrate` is only used when `migrate-at-start=true` | Enable `quarkus.liquibase.migrate-at-start=true` or call `liquibase.validate()` programmatically |

## Liquibase parsing and identifiers

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Liquibase change log is rejected during parsing | `secure-parsing` is enabled by default and rejects insecure files | Use standard changeLog constructs; disable `quarkus.liquibase.secure-parsing` only for trusted change logs |
| Duplicate changeSet identifier fails | Two changeSets share the same identifier | Make identifiers unique; set `quarkus.liquibase.allow-duplicated-changeset-identifiers=true` only when unavoidable |

## Clean and dev-mode hazards

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Local development keeps wiping data unexpectedly | `%dev.quarkus.flyway.clean-at-start=true` or `%dev.quarkus.liquibase.clean-at-start=true` is active | Limit `clean-at-start` to disposable environments and disable it for shared databases |
| Flyway cleanup is blocked when you expected it to work | `clean-disabled=true` or database permissions prevent clean | Reserve clean for dev/test and do not rely on it as a production recovery path |
| `column "createdat" does not exist`, although the migration creates `created_at` | Hibernate uses the field names as column names by default | Set the naming strategy, see [../data-orm/configuration.md](../data-orm/configuration.md#table-and-column-names) |
| Tables are missing in dev mode or tests after you add the first migration file | With a Flyway migration file, or with the Liquibase extension, Quarkus no longer creates the tables from the entities in a Dev Services database | Put the whole schema into the migrations. See [patterns.md](./patterns.md#pattern-transition-from-hibernate-generated-schema-to-flyway) |
| Modified Flyway migration does not take effect in dev mode | The migration was already applied and only the script file changed | Set `%dev.quarkus.flyway.clean-at-start=true` so dev-mode restart cleans before rerunning migrations |

## Native image and resource locations

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Liquibase change log is missing in a native executable | Change log resolves from `search-path` or another filesystem path; Liquibase native images read embedded classpath resources only | Keep Liquibase change logs and included files under `src/main/resources` |
| Flyway filesystem migrations are missing in a native executable | `filesystem:` locations are not embedded as classpath resources | Keep migrations under `src/main/resources` or deploy the filesystem directory with the executable |

## Oracle Dev Services caveat

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Multi-schema Oracle Dev Services migrations fail with privilege errors | The `quarkus` user cannot perform required DDL across schemas | Run `ALTER SESSION SET CONTAINER=quarkus; GRANT DBA TO quarkus;` through `quarkus.datasource.devservices.init-privileged-script-path` or grant the needed privileges before startup |

## See Also

- [./configuration.md](./configuration.md) - The startup, validation, context, and label flags behind most of these failures
- [./patterns.md](./patterns.md) - Safer rollout patterns for dev, CI, and production
- [../data-orm/README.md](../data-orm/README.md) - Naming strategies and schema generation
