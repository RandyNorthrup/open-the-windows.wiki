# Choosing Settings

Seven pages of the desktop app list settings, and they all work the same way: **Privacy**,
**Security**, **Performance**, **Debloat**, **Taskbar & Explorer**, **Update settings**, and **All
settings**, which has everything.

**When to use them:** when you want to decide setting by setting. If you would rather set up a whole
PC in one go, start with a [profile](Profiles).

![The Privacy page: levels at the top, settings grouped by topic, and the selected setting explained on the right](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/privacy.png)

## How to use a page

1. Select **Scan** to see what this PC already has. You can skip this if you ran **Check this PC**
   on the Dashboard. Scanning only reads.
2. Pick a **level** to tick a sensible set, or leave it at **Off** and tick settings yourself.
3. Select a setting to read what it does, why you might want it and what to watch out for. Untick
   anything you do not want.
4. Select **Review & apply…** to see exactly what will change. Nothing changes until you confirm
   there. See [Review and Apply](Review-and-Apply).

## The pages

### Privacy

Choose what Windows collects, suggests and shares: ads, diagnostic data, AI features, app
permissions and more. **Start with** *Balanced*. Every setting: [Privacy Settings](Privacy-Settings).

### Security

![The Security page, filtered to the settings the CIS baseline asks for](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/security.png)

Harden sign-in, networking, Microsoft Defender and app control. **Start with** *Basic* at home and
*Balanced* on a work PC. Test *Strict* on one PC before you use it on many. The extra **baseline
filter** lists only what a published baseline asks for; see
[Security Baseline Audits](Security-Baseline-Audits). Every setting:
[Security Settings](Security-Settings).

### Performance

![The Performance page, listing background services](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/performance.png)

Trim background services, scheduled tasks and visual effects that most PCs do not need. **Start
with** *Balanced*. Results differ from PC to PC, so change a few at a time and see whether you
notice a difference. Every setting: [Performance Settings](Performance-Settings).

### Debloat

![The Debloat page with Clipchamp selected: how to get it back is shown before you remove it](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/debloat.png)

Remove preinstalled apps and optional Windows features you do not use. **Start with** *Off*, and
tick only what you do not want. Every setting: [Debloat Settings](Debloat-Settings).

> **Windows cannot put a removed app back by itself.** Read **How to undo it** first: it says where
> to get the app again, usually from the Microsoft Store. Apps are removed for every user of the PC.

### Taskbar & Explorer

![The Taskbar & Explorer page](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/shell.png)

Tidy File Explorer, the taskbar, the Start menu and Widgets. These are matters of taste, so tick
what you like. Most need File Explorer restarted to show; the review window offers that. Every
setting: [Taskbar and Explorer Settings](Taskbar-and-Explorer-Settings).

### Update settings

![The Update settings page](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/update-settings.png)

Lasting rules for how updates arrive: deferrals, restarts, drivers, notifications and sharing with
other PCs. **Start with** *Basic*. To pause updates for a while, or to repair updates that are
stuck, use the [Windows Update](Windows-Update-Control) page instead. Every setting:
[Windows Update Settings](Windows-Update-Settings).

### All settings

![The All settings page searching for copilot](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/all-settings.png)

Every setting in one place. **Use it when** you know what you want but not where it lives: type
`copilot`, `onedrive`, `telemetry` or `widgets` and see everything about it.

## Every control

| Control | What it does |
| --- | --- |
| **Scan** | Reads which of the listed settings this PC already has. Nothing is changed. |
| **Review & apply…** | Opens the [review window](Review-and-Apply) for the ticked settings. It turns on once you tick at least one. |
| *n of m selected* | How many settings on the page are ticked |
| **Level** | Ticks what a profile at that level would apply. **Off** clears the ticks; each level includes everything below it. You can still tick or untick afterwards. See [Levels, Risk and Verification](Levels-Risk-and-Verification). |
| **Search settings** | Looks in titles, descriptions, tags and ids |
| **All risks** | Shows only settings with one risk |
| **All baselines** | On **Security** and **All settings**: shows only what a published baseline asks for |
| **Only not applied** | After a scan, hides what this PC already has |
| **Clear** | Clears the search and the filters. It shows up only while something is filtered. |
| Line under the filters | What the last scan found, and when |

Searching and filtering never change what is ticked. If you filter, ticked settings that are out of
sight are still ticked, and the review window lists them all.

Settings that do not exist on your edition of Windows are not listed.

## The badges

| Badge | Meaning |
| --- | --- |
| **In place** | This PC already has the setting |
| **Not applied** | This PC does not have it. That is a choice, not a fault. |
| **Managed** | Your organization controls it, so this app leaves it alone |
| **Not applicable** | It does not exist on this edition or build of Windows |
| **Unknown** | The current value could not be read |
| **Safe**, **Caution**, **Advanced**, **Breaking** | How much it can disturb. See [risk tiers](Levels-Risk-and-Verification#risk-tiers). |
| **Restart Explorer**, **Sign out**, **Reboot** | What is needed before the change takes full effect |
| **Draft** | Not yet verified on a test PC, so levels and profiles do not select it. You can still tick it. |

## The explanation on the right

| Part | What it tells you |
| --- | --- |
| Description | What the setting does |
| **Why you might want it** | The reason people change it |
| **Watch out for** | Every known side effect |
| **Good to know** | What its badges mean |
| **How to undo it** | From History, or how to get a removed app back |
| **Technical details and sources** | The id, the exact registry values, services or apps it changes, and links to documentation |
