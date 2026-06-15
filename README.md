# ServerDoctor Wiki

**Read-only analysis, diagnostics and monitoring for Minecraft servers and proxies.**
ServerDoctor analyzes, evaluates, recommends and warns — it never changes anything on your server.

The same engine runs on **Paper / Folia** and **Velocity**, shipped as a single jar. The
analysis core is platform-neutral; thin adapters wire it into each platform. A strict
architecture boundary (enforced as a build breaker) guarantees the analysis layer can never
reach into a platform SDK, and the platform adapters stay strictly read-only.

## What it does

- **Five scanners** — Plugin, Dependency, Conflict, Performance, Security.
- **Recommendations** — actionable suggestions derived from findings (never executed automatically).
- **Performance history** — TPS/MSPT/RAM snapshots persisted over time.
- **Pluggable storage** — In-Memory, SQLite, PostgreSQL, MariaDB, MongoDB.
- **Public API + event bus** — other plugins can read results and register their own scanners.
- **PlaceholderAPI** support on Paper/Folia.
- **Update checker** against GitHub releases.

## Start here

- [Installation](Installation.md) — build and install on Paper/Folia and Velocity
- [Configuration](Configuration.md) — `config.yml`, choosing a storage backend, credentials
- [Storage Backends](Storage-Backends.md) — per-backend details and when to use which
- [Commands](Commands.md) — every subcommand, aliases, permissions
- [Scanners](Scanners.md) — what each scanner checks and its thresholds
- [PlaceholderAPI](PlaceholderAPI.md) — available placeholders
- [Developer API](Developer-API.md) — integrate from your own plugin
- [Architecture](Architecture.md) — modules and the read-only guarantees
- [Building from Source](Building-from-Source.md)
- [FAQ](FAQ.md)

## Compatibility

| | |
|---|---|
| Server | Paper / Folia 1.21.x |
| Proxy | Velocity 3.4.x |
| Java | 21 |
| Version | 0.6.0 |
| License | MIT |
