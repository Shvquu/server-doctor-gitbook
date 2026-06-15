# Building from Source

## Requirements

- **JDK 21** (Temurin/OpenJDK)
- Gradle 8.8+ — or just use the included wrapper (`./gradlew`)

## Build the plugin

```bash
gradle :serverdoctor-universal:shadowJar
```

Output: `serverdoctor-universal/build/libs/serverdoctor-0.6.0.jar` — the universal jar that
runs on both Paper/Folia and Velocity.

## Run the tests

```bash
gradle test
```

This runs the JUnit 5 suite and the ArchUnit architecture tests. Coverage includes
version/severity logic, the `AnalysisResult` builder, scanner-registry capability gating, the
event bus (including error isolation), the scanner thresholds, the recommendation engine, the
analysis engine end-to-end, and storage round-trips. The ArchUnit rules enforce the
boundaries described in [Architecture](Architecture.md).

## Dependencies of note

- `org.xerial:sqlite-jdbc` — SQLite
- `com.zaxxer:HikariCP` — connection pool for the SQL backends
- `org.postgresql:postgresql`, `org.mariadb.jdbc:mariadb-java-client` — SQL drivers
- `org.mongodb:mongodb-driver-sync` — MongoDB
- `org.yaml:snakeyaml` — config parsing on Velocity
- `io.papermc.paper:paper-api`, `com.velocitypowered:velocity-api` — `compileOnly`
- `me.clip:placeholderapi` — `compileOnly` (optional integration)

Versions are managed in `gradle/libs.versions.toml`.

## Publishing the API (JitPack)

`jitpack.yml` publishes `serverdoctor-common` and `serverdoctor-api` to Maven Local, so other
projects can depend on the API through JitPack. See [Developer API](Developer-API.md).

## Module layout

See [Architecture](Architecture.md) for what each module does and how they depend on one another.
