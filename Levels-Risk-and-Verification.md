# Levels, Risk and Verification

Every catalogue entry carries three labels that decide when it is used:

| Label | Question it answers | Values |
| --- | --- | --- |
| **Level** | How aggressive is it? | Basic, Balanced, Strict, Paranoid |
| **Risk** | What can it break? | Safe, Caution, Advanced, Breaking |
| **Status** | Has it been proven on real hardware? | Verified, Draft |

Level and risk are independent. A Basic entry can carry Caution risk, and a Strict entry can be
Safe.

## The level dial

There are six categories (Privacy, Updates, Security, Performance, Debloat, Shell), and each has
its own dial. Levels are ordered: a higher level includes every entry of the levels below it.

| Level | Meaning |
| --- | --- |
| **Off** | Nothing in the category is changed. Off is a dial position, never an entry's level. |
| **Basic** | Zero functional loss. Safe for any machine, including managed ones. |
| **Balanced** | The recommended default. Minor, well-understood trade-offs. |
| **Strict** | Accepts noticeable functional loss for privacy or security gains. |
| **Paranoid** | Maximum. Expects you to understand every side effect. |

Where you set the dial:

- **Desktop app:** the **Level** box on each category page ticks what a profile at that level
  would apply. You can then tick or untick entries by hand. See [Desktop App](Desktop-App#privacy).
- **Command line:** `--profile basic|balanced|strict|paranoid` sets every category to that level.
- **Profiles:** a profile file sets each category's dial separately. See [Profiles](Profiles).

A level selection uses **Verified** entries only (unless you add `--include-draft`). When two
selected entries are mutually exclusive variants (for example two lengths of the same deferral),
the higher-level one is kept, then the one earlier in the catalogue, so every level always gives a
plan that can be applied.

Entries that do not apply to this edition, build or architecture are reported as not applicable
and skipped.

## Risk tiers

| Risk | Meaning | What you must do to apply it |
| --- | --- | --- |
| **Safe** | No known side effects; silently reversible | Nothing extra |
| **Caution** | Documented, minor side effects (a feature disappears, a UI changes) | Nothing extra. The side effects are listed with the entry. |
| **Advanced** | Can break workflows or software; you need to understand the setting | Desktop app: confirm one dialog that lists every Advanced entry in the run. Command line: `--allow-advanced`, or a profile with `allowAdvanced`. |
| **Breaking** | Known to break something important for some users | Desktop app: type the entry's id. Command line: `--allow-breaking` (or a profile with `allowBreaking`) **and** type the id at the prompt, unless `--yes`. |

More rules around risk:

- Without the allow flag, an Advanced or Breaking entry is not applied. The plan shows it as
  blocked with the reason: `requires --allow-advanced (Advanced risk)` or
  `requires --allow-breaking (Breaking risk)`.
- Each flag covers its own tier: `--allow-breaking` does not also need `--allow-advanced`.
- A `--json` apply cannot prompt, so it must carry `--yes` when it includes Breaking entries.
- `otw remediate` never prompts. It applies Advanced or Breaking entries only with the matching
  flag or profile option.
- The built-in profiles never include or allow Breaking entries. `otw profile validate` enforces
  this for them.
- The catalogue itself enforces that Breaking entries are only at Strict or Paranoid, and Advanced
  entries are never at Basic.

## Verified and Draft

| Status | Meaning |
| --- | --- |
| **Verified** | Applied, confirmed by reading it back, and reverted to the prior value on Windows 11 Pro 25H2 (build 26200). Each Verified entry records where and when (`Verified on: 26200 Pro <date>` in `otw catalog show`). |
| **Draft** | Not yet verified, or it failed verification. Never selected by a level dial or a built-in profile. |

Entries stay Draft when verification failed or could not be done. For example: scheduled tasks
whose paths moved in 25H2, values that Windows itself blocks, keys administrators cannot write,
policies that only apply to Enterprise and Education, and app removals not yet exercised.

How to use Draft entries on purpose:

| Where | How |
| --- | --- |
| Level on the command line | `--include-draft`, for example `otw apply --profile strict --include-draft` |
| A single entry | `--only <id>` always includes it, Draft or not |
| A profile file | `"includeDraft": true` |
| Desktop app | Draft entries are listed with a **Draft** badge; tick them by hand |
| Profile capture | `otw profile capture --include-draft` also considers Draft entries |

## Catalogue counts

The built-in catalogue has **458 entries**: **336 Verified** and **122 Draft**. These counts are
taken from the catalogue files on the `main` branch.

| Category | Entries | Verified | Draft |
| --- | --- | --- | --- |
| Privacy | 116 | 103 | 13 |
| Updates | 25 | 25 | 0 |
| Security | 155 | 125 | 30 |
| Performance | 61 | 48 | 13 |
| Debloat | 68 | 5 | 63 |
| Shell | 33 | 30 | 3 |
| **Total** | **458** | **336** | **122** |

| Risk | Entries | Verified |
| --- | --- | --- |
| Safe | 203 | 146 |
| Caution | 179 | 140 |
| Advanced | 59 | 36 |
| Breaking | 17 | 8 |

| Level | Entries at this level | Verified at this level | Verified at or below this level |
| --- | --- | --- | --- |
| Basic | 149 | 109 | 109 |
| Balanced | 202 | 157 | 266 |
| Strict | 89 | 55 | 321 |
| Paranoid | 18 | 9 | 330 |

The last column is the pool a level draws from, before applicability, conflicts and the risk
gate. Of the Verified entries a Paranoid level can reach, 36 are Advanced and 8 are Breaking, so
they need the allow flags.

87 entries apply only to some editions (for example Pro, Enterprise and Education). On other
editions they are reported as not applicable, and the desktop app does not list them.

Browse the catalogue yourself:

```powershell
otw catalog list --category Security --level Balanced
otw catalog show security.crypto.disable-tls-10
```

## What an entry contains

Every entry is data, not code. `otw catalog show <id>` prints it.

| Field | Meaning |
| --- | --- |
| `id` | Stable id, for example `privacy.diagnostic-data.required-only` |
| `title`, `description`, `rationale` | What it does and why |
| `category`, `level`, `risk`, `status` | The labels on this page |
| `scope` | `Machine` (machine-wide) or `User` (the signed-in user's own settings) |
| `appliesTo` | Editions, minimum and maximum build, and architectures it is meant for |
| `actions` | What it changes, from a closed set of action kinds (below) |
| `requires` | What must happen for it to take full effect: `None`, `ExplorerRestart`, `SignOut` or `Reboot` |
| `dependsOn` | Entries it needs. An entry is blocked unless each dependency is applied in the same run or already in place. |
| `conflictsWith` | Entries it cannot be applied with |
| `managedBy` | The Policy CSP and Group Policy path that manage the same setting |
| `sideEffects` | What you will notice |
| `sources` | Documentation links (https) |
| `verifiedOn` | Build, edition and date of verification |
| `tags` | Search keywords |

Only nine action kinds exist: `Registry`, `Service`, `ScheduledTask`, `Appx`, `OptionalFeature`,
`DefenderPreference`, `PowerSetting`, `SecurityPolicy` and `Command`. `Command` actions may only
run `powercfg`, `auditpol` or `fsutil`, with exact argument shapes. Nothing else can execute.

A `Command` action's result cannot be read back by a scan, so a scan reports it as `Unknown`.
