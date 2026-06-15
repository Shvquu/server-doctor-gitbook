# PlaceholderAPI

On Paper/Folia, if [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
is installed, ServerDoctor registers an expansion with the identifier `serverdoctor`. No extra
download is needed — the expansion is built in and self-registers when PlaceholderAPI is
enabled.

## Available placeholders

| Placeholder | Returns |
|---|---|
| `%serverdoctor_tps%` | TPS (1-minute), 2 decimals, or `n/a` |
| `%serverdoctor_mspt%` | MSPT, 2 decimals, or `n/a` |
| `%serverdoctor_memory%` | `used/maxMB` (e.g. `2048/4096MB`) |
| `%serverdoctor_memory_used%` | Used memory in MB |
| `%serverdoctor_memory_max%` | Max memory in MB |
| `%serverdoctor_players%` | Online players in the latest snapshot |
| `%serverdoctor_conflicts%` | Number of detected conflicts |
| `%serverdoctor_security_risks%` | Number of security/maintenance risks |
| `%serverdoctor_recommendations%` | Number of generated recommendations |
| `%serverdoctor_status%` | Overall severity of the latest report, or `UNKNOWN` |

Values come from a fresh performance snapshot and the most recent diagnostic report.

## Notes

- The expansion persists across PlaceholderAPI reloads.
- Not available on Velocity (PlaceholderAPI is a Bukkit plugin).
