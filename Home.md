# Open the Windows

![Open the Windows](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/open-the-windows-logo.png)

**Open the Windows** is a free, open-source (MIT) control panel for Windows 11. It covers
**privacy**, **Windows Update**, **security hardening**, **performance**, **debloat** and the
**taskbar and File Explorer**. Every setting is explained, shows its risk, and can be undone, except
a removed app, which you install again. There is no paid tier and no telemetry.

It ships as two programs that drive the same engine:

| Program | What it is |
| --- | --- |
| `OpenTheWindows.exe` | The desktop app. It asks for administrator rights (UAC) when it starts. |
| `otw.exe` | The command-line tool, for scripts, scheduled tasks and Intune. |

![The Dashboard after a check: what is worth a look, and how many settings are in place](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/dashboard.png)

**New here?** Read [Getting Started](Getting-Started), then [What Should I Use?](What-Should-I-Use).

## What it does

- **Health check:** looks at 28 things that matter for a healthy, safe PC, and says in plain words
  what to do about each. It only reads.
- **Privacy:** turns off diagnostic data, ads, activity history, Recall and Copilot features and
  similar tracking, selectively, by level.
- **Windows Update:** pauses, resumes and holds updates with guardrails: a 35-day pause by default,
  an extended pause behind a warning, end-of-servicing warnings, per-update hide, a feature-update
  hold at a chosen release, and a supervised repair for a stuck update client.
- **Security:** applies hardening mapped to the Microsoft Security Baseline, DISA STIG and CIS
  control ids, and scores the PC against those baselines without changing anything.
- **Performance and debloat:** trims background services and tasks, and removes preinstalled apps,
  with a note on how each app comes back.
- **Taskbar & Explorer:** File Explorer, taskbar, Start menu and Widgets preferences.
- **Startup apps, app access and persistence watch:** turn startup apps on and off, see which apps
  used the camera, microphone or location, and spot new autostarts since a baseline.
- **Safety:** every change is journaled before it happens and verified after. A failed run rolls
  back, and any run can be undone later. Drift can be found and fixed on a schedule, and actions
  are written to the Windows Event Log.

The built-in catalog has **455 entries**. **429** are `Verified` (proven on Windows 11 Pro 25H2
hardware); the other **26** are `Draft` and are only used when you ask for them. See [Levels, Risk and Verification](Levels-Risk-and-Verification).

## What it never does

These are product rules, and the most important ones are enforced in code (see
[Safety and Reversibility](Safety-and-Reversibility#code-level-refusals)):

- It **never permanently breaks Windows Update**: no `WaaSMedicSvc` or `wuauserv` permission hacks
  and no Disabled start types. Windows reverts those, and they break the Microsoft Store and
  Defender. Pausing, holding and deferring updates are supported features instead.
- It **never disables Microsoft Defender, UAC or protected services** such as `TrustedInstaller`,
  `SecurityHealthService`, `WinDefend`, `wscsvc` and `EventLog`.
- It **never blocks Microsoft endpoints in the hosts file**.
- It **never removes Edge or WebView2**.
- It **never fights MDM or Group Policy**: a setting your organization manages is reported and left
  alone unless an administrator passes the explicit `--break-glass` flag.
- It **never ships placebo tweaks**: every catalog entry is data with its documentation sources,
  a risk tier and a level.

## Quick links

### Use it

| If you want to... | Read |
| --- | --- |
| Install it and make a first change | [Getting Started](Getting-Started) |
| Start from what you want to achieve | [What Should I Use?](What-Should-I-Use) |
| Learn the desktop app page by page | [Desktop App](Desktop-App) |
| Check the PC and understand each result | [Dashboard and Health Checks](Dashboard-and-Health-Checks) |
| Pick settings one by one | [Choosing Settings](Choosing-Settings) |
| Know what happens when you apply | [Review and Apply](Review-and-Apply) |
| Undo something | [History and Undo](History-and-Undo) |
| Set up a whole PC in one go | [Profiles](Profiles) |
| Pause, hold, hide or repair Windows Update | [Windows Update Control](Windows-Update-Control) |
| Manage startup apps, app access and autostarts | [Startup Apps, App Access and Persistence Watch](Startup-Apps-App-Access-and-Persistence-Watch) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

### Look up a setting

Every setting, with why you might want it, what to watch out for and what it changes:

| Page | Settings |
| --- | --- |
| [Privacy Settings](Privacy-Settings) | 115 |
| [Security Settings](Security-Settings) | 155 |
| [Performance Settings](Performance-Settings) | 60 |
| [Debloat Settings](Debloat-Settings) | 67 |
| [Taskbar and Explorer Settings](Taskbar-and-Explorer-Settings) | 33 |
| [Windows Update Settings](Windows-Update-Settings) | 25 |

### Understand it, or run it at work

| If you want to... | Read |
| --- | --- |
| Understand levels, risks and Draft settings | [Levels, Risk and Verification](Levels-Risk-and-Verification) |
| Know how changes are recorded and kept safe | [Safety and Reversibility](Safety-and-Reversibility) |
| Look up a command, option or exit code | [Command-Line Reference](Command-Line-Reference) |
| Score a PC against STIG, CIS or Microsoft baselines | [Security Baseline Audits](Security-Baseline-Audits) |
| Deploy across many PCs | [Enterprise Deployment](Enterprise-Deployment) |

## Version note

The current release is **v0.3.0**, the first signed release. This wiki follows the `main` branch, so
it shows the redesigned desktop app that comes with the next release. In v0.3.0 the same functions
are there, but some pages and buttons have other names; see
[If you use v0.3.0](Desktop-App#if-you-use-v030).
