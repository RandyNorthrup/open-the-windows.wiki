# Levels, Risk and Verification

Every setting in the catalog (an *entry*) carries three labels that decide when it is used:

| Label | Question it answers | Values |
| --- | --- | --- |
| **Level** | How aggressive is it? | Basic, Balanced, Strict, Paranoid |
| **Risk** | What can it break? | Safe, Caution, Advanced, Breaking |
| **Status** | Has it been proven on real hardware? | Verified, Draft |

Level and risk are independent. A Basic entry can carry Caution risk, and a Strict entry can be
Safe.

## The level dial

There are six categories (Privacy, Updates, Security, Performance, Debloat, Shell), and each has
its own dial. In the desktop app, Updates is the **Update settings** page and Shell is **Taskbar &
Explorer**. Levels are ordered: a higher level includes every entry of the levels below it.

| Level | Meaning |
| --- | --- |
| **Off** | Nothing in the category is changed. Off is a dial position, never an entry's level. |
| **Basic** | The gentlest set, for any PC. Little that you use every day changes. |
| **Balanced** | The recommended starting point, with minor, well-understood trade-offs. |
| **Strict** | More privacy and protection. You will notice some features are gone. |
| **Paranoid** | The maximum. Read the side effects first: features will stop working. |

Where you set the dial:

- **Desktop app:** the **Level** buttons on each settings page tick what a profile at that level
  would apply. You can then tick or untick entries by hand. See [Choosing Settings](Choosing-Settings).
- **Command line:** `--profile basic|balanced|strict|paranoid` sets every category to that level.
- **Profiles:** a profile file sets each category's dial separately. See [Profiles](Profiles).

A level selection uses **Verified** entries only (unless you add `--include-draft`). When two
selected entries are mutually exclusive variants (for example two lengths of the same deferral),
the higher-level one is kept, then the one earlier in the catalog, so every level always gives a
plan that can be applied.

Entries that do not apply to this edition, build or architecture are reported as not applicable
and skipped.

## Risk tiers

| Risk | Meaning | What you must do to apply it |
| --- | --- | --- |
| **Safe** | The mildest changes. Any effect is small and listed with the setting, such as an app that is removed. | Nothing extra |
| **Caution** | A minor trade-off, listed with the setting, such as a feature that disappears | Nothing extra |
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
- The catalog itself enforces that Breaking entries are only at Strict or Paranoid, and Advanced
  entries are never at Basic.

## Verified and Draft

| Status | Meaning |
| --- | --- |
| **Verified** | Applied, confirmed by reading it back, and reverted to the prior value on Windows 11 Pro 25H2 (build 26200) hardware. An app removal cannot be undone, so for those it means the app was removed for every user and deprovisioned, and the revert reported it as not reversible. Each Verified entry records where and when (`Verified on: 26200 Pro <date>` in `otw catalog show`). |
| **Draft** | Not yet verified, or it failed verification. Never selected by a level dial or a built-in profile. |

Entries stay Draft when they could not be proven on the test PC: policies that only apply to
Enterprise and Education, apps no longer in the Microsoft Store, components 25H2 no longer has,
settings the test hardware lacks, Internet Explorer 11 (Windows Update does not offer it back
once removed), and Defender real-time protection (it can only be tested with Tamper Protection
turned off).

How to use Draft entries on purpose:

| Where | How |
| --- | --- |
| Level on the command line | `--include-draft`, for example `otw apply --profile strict --include-draft` |
| A single entry | `--only <id>` always includes it, Draft or not |
| A profile file | `"includeDraft": true` |
| Desktop app | Draft entries are listed with a **Draft** badge; tick them by hand |
| Profile capture | `otw profile capture --include-draft` also considers Draft entries |

## Catalog counts

The built-in catalog has **455 entries**: **429 Verified** and **26 Draft**. These counts are
taken from the catalog files on the `main` branch.

| Category | Entries | Verified | Draft |
| --- | --- | --- | --- |
| Privacy | 115 | 106 | 9 |
| Updates | 25 | 25 | 0 |
| Security | 155 | 151 | 4 |
| Performance | 60 | 56 | 4 |
| Debloat | 67 | 58 | 9 |
| Shell | 33 | 33 | 0 |
| **Total** | **455** | **429** | **26** |

| Risk | Entries | Verified |
| --- | --- | --- |
| Safe | 200 | 191 |
| Caution | 179 | 166 |
| Advanced | 59 | 57 |
| Breaking | 17 | 15 |

| Level | Entries at this level | Verified at this level | Verified at or below this level |
| --- | --- | --- | --- |
| Basic | 147 | 142 | 142 |
| Balanced | 201 | 188 | 330 |
| Strict | 89 | 83 | 413 |
| Paranoid | 18 | 16 | 429 |

The last column is the pool a level draws from, before applicability, conflicts and the risk
gate. Of the Verified entries a Paranoid level can reach, 57 are Advanced and 15 are Breaking, so
they need the allow flags.

87 entries apply only to some editions (for example Pro, Enterprise and Education). On other
editions they are reported as not applicable, and the desktop app does not list them.

Every setting is explained in the settings reference: [Privacy](Privacy-Settings),
[Security](Security-Settings), [Performance](Performance-Settings), [Debloat](Debloat-Settings),
[Taskbar and Explorer](Taskbar-and-Explorer-Settings) and
[Windows Update](Windows-Update-Settings). Or browse the catalog on the command line:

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
