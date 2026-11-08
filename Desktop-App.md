# Desktop App

`OpenTheWindows.exe` is the desktop app. It drives the same engine as the `otw` command line, so a
change made in one shows up in the other (for example in **History** and `otw history`).

The app asks for administrator rights (UAC) every time it starts. The window title shows the
version, and a navigation rail on the left lists the pages in this order:

| Page | What it is for |
| --- | --- |
| [Dashboard](#dashboard) | System check and security baseline scores |
| [Privacy](#privacy) | Privacy catalogue entries |
| [Updates](#updates) | Pause, resume, hold, repair and hide Windows updates |
| [Security](#security) | Security catalogue entries, with a baseline filter |
| [Performance](#performance) | Performance catalogue entries |
| [Debloat](#debloat) | App and feature removal entries |
| [Shell](#shell) | Explorer, taskbar and Start entries |
| [Startup](#startup) | Startup apps and the persistence watch *(new after v0.2.0)* |
| [App access](#app-access) | Recent camera, microphone and location use *(new after v0.2.0)* |
| [Profiles](#profiles) | Apply, import, export and capture profiles |
| [History](#history) | Past runs, revert a run or a single entry, undo everything |
| [Settings](#settings) | Restore point, Explorer restart, enterprise mode, theme |
| [About](#about) | Version, licence and the opt-in update check |

Pages that read live data (**Startup**, **App access**, **Profiles**, **History**) load it each
time you open them. Pages that probe the machine more heavily (**Dashboard** scores, category
**Scan**, **Updates** status) wait until you press their button.

If something unexpected goes wrong, the app shows a message instead of closing, and writes the
details to `%LocalAppData%\OpenTheWindows\gui-errors.log`.

## Dashboard

![The Dashboard: System check card and Security baselines card with a score per baseline](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/dashboard.png)

**System check** shows:

| Field | Meaning |
| --- | --- |
| Operating system | Product name, version, build and architecture |
| Edition | Edition id and installation type |
| Running as | The account and whether the session is elevated |
| Status | `Supported`, `UnsupportedWindowsVersion` or `UnsupportedServerSku` |
| Can apply changes | Yes when the session is elevated on a supported build |

Notes appear under the fields (for example when the session is not elevated). **Re-check** reads
the Windows version, edition and elevation again.

**Security baselines** scores this PC against each built-in baseline (DISA STIG, CIS and the
Microsoft Security Baseline). Select **Score this machine** to run it. Scoring is read-only. Each
baseline shows a progress bar, its score as `N / 100`, and a summary such as
`5 pass, 10 fail, 1 n/a, 0 manual, 0 unknown`. See [Security Baseline Audits](Security-Baseline-Audits)
for how the score is worked out.

## Privacy

![The Privacy page with the level dial, filters, the entry list and the detail pane](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/privacy.png)

Privacy, Security, Performance, Debloat and Shell share one page layout, described here once. The
catalogue has 116 Privacy entries (103 Verified). Entries that do not apply to this edition of
Windows are not listed.

### Top bar

| Control | What it does |
| --- | --- |
| *n of m selected* | How many entries on the page are ticked for applying |
| **Scan** *(new after v0.2.0)* | Reads which of these settings this PC already has. Nothing is changed. |
| **Review & apply…** | Opens the [review-and-apply dialog](#the-review-and-apply-dialog) for the ticked entries. Enabled once at least one entry is ticked. |

### Filters and the level dial

| Control | What it does |
| --- | --- |
| **Level** | Pre-selects the entries a profile at that level would apply: Verified entries only, with mutually exclusive variants settled. **Off** clears the selection; higher levels include everything below them. You can still tick or untick entries afterwards, including Draft entries. |
| Search (*Search titles, ids…*) | Filters by id, title, description, rationale or tag. Clearing it shows everything again. |
| Risk filter | *All risks*, or only Safe, Caution, Advanced or Breaking entries |
| **Show only not applied** *(new after v0.2.0)* | After a scan, lists only the entries this PC does not have yet |
| Scan summary | Before a scan: *Not scanned*. After: `n in place, n not applied, n managed by your organisation (scanned <time>).` |

Filtering never changes what is ticked.

### Entry list

Each row has a tick box, the title, the id, and badges:

| Badge | Meaning |
| --- | --- |
| Risk | Safe, Caution, Advanced or Breaking. See [Levels, Risk and Verification](Levels-Risk-and-Verification). |
| Restart | Shown when the change needs Explorer restarted, a sign-out or a reboot to take full effect |
| Draft | Not yet verified on a test machine, so the level dial never picks it. You can tick it yourself. |
| Scan state | After a scan: In place, Not applied, Managed, Not applicable or Unknown |

### Detail pane

Select a row to see the title and id, risk, restart need, status, **On this PC** (the scan state),
the description, **Why**, **Side effects**, **What it does** (each action, for example the exact
registry value), and **Sources** (documentation links you can select and copy).

## Updates

![The Updates page with status, pause presets, extended pause, feature-update hold, repair and hide controls](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/updates.png)

The Updates page controls Windows Update itself rather than listing catalogue entries. Nothing is
read until you select **Refresh status**, and every control stays disabled until then, so a
device managed by your organisation is never treated as unmanaged. When Windows Update is managed
by organisation policy, a banner says so and the pause, resume, hold and hide controls stay
read-only.

| Section | Controls |
| --- | --- |
| Status | **Version** (with edition), **End of servicing** (date and days left, with *approaching end of servicing* inside 90 days), **Pause** (paused until a date, or not paused), **Feature-update hold** (held at a release, or not held). **Refresh status** reads them. |
| Pause updates | **7 days**, **14 days**, **35 days**, and **Resume now** (enabled while updates are paused; it also ends a pause set in the Settings app) |
| Extended pause (beyond the supported maximum) | Choose **60**, **90**, **180** or **365** days, then **Pause (extended)…**. You are warned that no security updates arrive for the whole period. |
| Hold feature updates at a release *(new after v0.2.0)* | Pick a Windows 11 release, then **Hold…** (asks to confirm). **Clear hold** removes a hold this app set. |
| Repair Windows Update *(new after v0.2.0)* | **Repair…** stops the update services, renames the download cache and catalogue database aside (nothing is deleted) and starts the services again, after a confirmation |
| Hide a specific update | Type a KB id (for example `KB5063878`), then **Hide** or **Unhide**. **Refresh hidden** lists what the Windows Update Agent has hidden. |

A line under the status reports the outcome of every action, including when organisation policy
blocked it. Details for each feature are on [Windows Update Control](Windows-Update-Control).

## Security

Same layout as [Privacy](#privacy). The catalogue has 155 Security entries (119 Verified).

The Security page adds a **baseline filter**: *All baselines*, or one of the built-in baselines.
Choosing one lists only the entries that baseline's rules refer to.

## Performance

Same layout as [Privacy](#privacy). The catalogue has 61 Performance entries (48 Verified):
services, startup, power and visual-effect settings.

## Debloat

Same layout as [Privacy](#privacy). The catalogue has 68 Debloat entries (5 Verified): inbox app
removal, optional Windows features, and policies that stop apps coming back. Most are still Draft, so the level dial selects
few of them; tick Draft entries by hand if you want them.

Removing an app cannot be undone automatically. Revert reports it as *Not reversible*, and the
entry's **What it does** text says how to get the app back (for example from the Microsoft Store).

## Shell

Same layout as [Privacy](#privacy). The catalogue has 33 Shell entries (30 Verified): Explorer,
taskbar, Start and notification preferences. Most (29 of 33) need Explorer restarted to show; the
review-and-apply dialog offers that.

## Startup

> New after v0.2.0.

![The Startup page listing startup apps with their on/off state, and the persistence watch below](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/startup.png)

The list shows every app Windows starts at sign-in for all users and for the signed-in user, with
**On** or **Off**, its name, where it is registered, and its command line. Locations are shown as
*All users (registry)*, *All users (registry, 32-bit)*, *You (registry)*, *All users (Startup
folder)* and *You (Startup folder)*.

| Control | What it does |
| --- | --- |
| **Refresh** | Reads the startup apps again |
| **Turn on** | Lets the selected app start at sign-in again. Select an app that is off first. |
| **Turn off…** | Stops the selected app starting at sign-in, after a confirmation. It stays installed, and the change is recorded in **History** and can be reverted. |

Changes take effect at the next sign-in.

**Persistence watch** records every service, scheduled task, Run entry and Startup-folder item:

| Control | What it does |
| --- | --- |
| **Record baseline…** | Records every autostart now, after a confirmation. Replaces any earlier baseline. |
| **Compare** | Lists what is **New**, **Gone** or **Changed** since the baseline, with the kind (Service, Scheduled task, Run key, Startup folder), its name, and what it runs |

See [Startup Apps, App Access and Persistence Watch](Startup-Apps-App-Access-and-Persistence-Watch).

## App access

> New after v0.2.0.

![The App access page listing which apps used the camera, microphone and location, and when](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/app-access.png)

A read-only list of which apps used the camera, microphone or location, and when, from the
last-used times Windows records for each app. Apps using one right now are at the top
(**In use now**); the rest are newest first. Each row shows the capability, the time, the app
(a program path, or a Store app's package name) and whether it is a desktop or Store app.

| Control | What it does |
| --- | --- |
| **Show every capability** | Also lists contacts, calendar, documents and the other capabilities Windows records |
| **Refresh** | Reads the recorded use again |

## Profiles

![The Profiles page with the built-in profiles, their signing state and what each one changes](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/profiles.png)

A profile applies a curated set of entries in one step. The list shows the built-in profiles and
any you imported, each with its signing state (*Built-in*, *Unsigned*, *Signed (trusted)*,
*Signed (untrusted key)* or *Invalid signature*), whom it applies to (*Current user* or
*All users*) and its entry count on this PC (*n change(s) on this PC*).

Select a profile to see **What it changes** (each category's level and number of changes) and
**How it applies** (which risk tiers it allows, whether it includes Draft entries, whether it
creates a restore point and restarts Explorer, and its include and exclude counts).

| Control | What it does |
| --- | --- |
| **Capture this PC…** *(new after v0.2.0)* | Scans this PC and saves the Verified settings it already has as a profile file, to apply them on another PC. Nothing on this PC changes. |
| **Import…** | Loads a profile `.json` file, validates it and checks its signature |
| **Export…** | Saves the selected profile to a `.json` file |
| **Review & apply…** | Opens the [review-and-apply dialog](#the-review-and-apply-dialog) for the selected profile. Enabled for a valid profile. |

If the PC has the `RequireSignedProfiles` policy, an imported profile that is not signed by a
trusted key shows an error and cannot be applied. See [Profiles](Profiles).

## History

![The History page with past runs, their results and the entries of the selected run](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/history.png)

History lists every run recorded in this PC's journal, newest first: when it started, its label,
its result, how many entries it touched, and markers:

| Marker | Meaning |
| --- | --- |
| *revert* | The run is itself a revert of another run |
| *reverted* | A later revert undid some or all of this run |
| *Journal does not verify* / *Journal unreadable* | The journal failed its integrity check, so the run can never be replayed or reverted |

Run labels tell you where a change came from: `GUI Privacy` (a category page), `profile home`
(the Profiles page), a level or profile id (the command line), `updates-pause`,
`updates-target`, `startup-apps` and so on.

| Control | What it does |
| --- | --- |
| **Refresh** | Reloads the list |
| **Revert run…** | Restores the exact values the selected run changed, after a confirmation. Entries an earlier revert already undid are skipped. |
| **Revert entry…** *(new after v0.2.0)* | Under **Entries in this run**: undoes only the selected entry; the rest of the run stays applied |
| **Undo everything…** *(new after v0.2.0)* | Reverts every run that is not already reverted, newest first, after a confirmation |

If a revert is refused (for example because a later run changed the same settings), the message
gives the engine's reason. See [Safety and Reversibility](Safety-and-Reversibility#revert).

## Settings

![The Settings page with the restore point, Explorer restart, enterprise mode and theme options](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/settings.png)

| Setting | Default | What it does |
| --- | --- | --- |
| Create a System Restore point before applying | On | Requests a restore point before each apply |
| Restart Explorer automatically when a change needs it | Off | Pre-ticks **Restart Explorer when done** in the review-and-apply dialog |
| Enterprise mode (hide the consumer-only profiles) | Off | Hides the **Home** and **Gamer** profiles on the Profiles page |
| Theme | System | Follow Windows, or force Light or Dark. Applies at once. |
| Language | en-US | Only English ships today |

Settings are saved to `%LocalAppData%\OpenTheWindows\gui-settings.json`.

## About

Shows the product name, **Version**, **Licence** (MIT) and **Homepage**. **Check for updates**
makes one HTTPS request to GitHub Releases and reports whether a newer version exists. It never
runs on its own.

## The review-and-apply dialog

Every change from a category page or the Profiles page goes through this dialog.

1. **Planning.** A progress bar shows while the app reads this PC's current settings.
2. **Preview.** A summary says how many entries will change, for example `3 of 8 entries will change.`
   Each row shows what will happen, the risk, the id, a note, and the actions:

   | Plan label | Meaning |
   | --- | --- |
   | Will apply | It will be changed |
   | Already set | Already in place; nothing to do |
   | Managed by policy | Your organisation manages it; it is skipped |
   | Not applicable | It does not apply to this PC |
   | Blocked | A requirement is missing, for example an entry it depends on |
   | Refused | A safety rule forbids it |
   | Conflicts with another entry | Two selected entries cannot be applied together; the run cannot start |

3. **Confirm.** Select **Apply**. If the run includes **Advanced** entries, one dialog lists them
   all and asks you to continue. For each **Breaking** entry you must type its id to confirm.
4. **Applying.** The run happens on a background thread: journal first, then each change, each
   one re-read to verify it. A failure rolls the whole run back.
5. **Result.** The summary says `Applied n entr(y/ies).`, or that the run failed and was rolled
   back, with each entry's result and the **Restart requirement** (No restart, Restart Explorer,
   Sign out or Reboot).

| Control | When it shows |
| --- | --- |
| **Restart Explorer when done** | When the plan needs Explorer restarted. Pre-ticked by the Settings option, or by a profile that asks for it. |
| **Apply** | In the preview, when something will change and the plan has no errors |
| **Cancel** | While planning or previewing |
| **Restart Explorer now** | After a completed run that needs it, if you did not tick the option |
| **Close** | After the run |

The desktop app never overrides a setting your organisation manages; that needs the command
line's `--break-glass` flag. A System Restore point is requested when the Settings option is on
(and, for a profile, when the profile asks for one).
