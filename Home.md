# Open the Windows

![Open the Windows](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/open-the-windows-logo.png)

**Open the Windows** is a free, open-source (MIT) control panel for Windows 11. It covers
**privacy**, **Windows Update**, **security hardening**, **performance**, **debloat** and the
**shell**, with a level dial per category, a risk badge on every change, and full
reversibility. There is no paid tier and no telemetry.

It ships as two programs that drive the same engine:

| Program | What it is |
| --- | --- |
| `OpenTheWindows.exe` | The desktop app. It asks for administrator rights (UAC) when it starts. |
| `otw.exe` | The command-line tool, for scripts, scheduled tasks and Intune. |

![The Open the Windows dashboard, showing the system check and the security baselines card](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/dashboard.png)

## What it does

- **Privacy:** turns off diagnostic data, ads, activity history, Recall and Copilot features and
  similar tracking, selectively, by level.
- **Windows Update:** pauses, resumes and holds updates with guardrails: a 35-day pause by default,
  an extended pause behind a warning, end-of-servicing warnings, per-update hide, a feature-update
  hold at a chosen release, and a supervised repair for a stuck update client.
- **Security:** applies hardening mapped to the Microsoft Security Baseline, DISA STIG and CIS
  control ids, and scores the PC against those baselines without changing anything.
- **Performance and debloat:** applies measured performance settings and removes inbox apps, with
  a note on how each app comes back.
- **Shell:** Explorer, taskbar, Start and notification preferences.
- **Startup apps, app access and persistence watch:** turn startup apps on and off, see which apps
  used the camera, microphone or location, and spot new autostarts since a baseline.
- **Safety:** every change is journaled before it happens and verified after. A failed run rolls
  back, and any run can be reverted later. Drift can be found and fixed on a schedule, and actions
  are written to the Windows Event Log.

The built-in catalogue has **458 entries**. **336** are `Verified` (applied, re-read and reverted
on Windows 11 Pro 25H2); the other **122** are `Draft` and are only used when you ask for them. See [Levels, Risk and Verification](Levels-Risk-and-Verification).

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
- It **never fights MDM or Group Policy**: a setting your organisation manages is reported and left
  alone unless an administrator passes the explicit `--break-glass` flag.
- It **never ships placebo tweaks**: every catalogue entry is data with its documentation sources,
  a risk tier and a level.

## Quick links

| If you want to... | Read |
| --- | --- |
| Install it and make a first change | [Getting Started](Getting-Started) |
| Learn the desktop app page by page | [Desktop App](Desktop-App) |
| Look up a command, option or exit code | [Command-Line Reference](Command-Line-Reference) |
| Understand levels, risk tiers and Draft entries | [Levels, Risk and Verification](Levels-Risk-and-Verification) |
| Know how changes are journaled and undone | [Safety and Reversibility](Safety-and-Reversibility) |
| Pause, hold, hide or repair Windows Update | [Windows Update Control](Windows-Update-Control) |
| Manage startup apps, app access and autostarts | [Startup Apps, App Access and Persistence Watch](Startup-Apps-App-Access-and-Persistence-Watch) |
| Use, write, capture or sign profiles | [Profiles](Profiles) |
| Score a PC against STIG, CIS or Microsoft baselines | [Security Baseline Audits](Security-Baseline-Audits) |
| Deploy across many PCs | [Enterprise Deployment](Enterprise-Deployment) |
| Fix a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## Version note

The current release is **v0.2.0**. This wiki follows the `main` branch, which already contains the
features listed under *Unreleased* in the project's CHANGELOG. Those arrive with the first release
after v0.2.0. They include the **Startup** and **App access** pages, the persistence watch, the
feature-update hold and Windows Update repair, single-entry revert and **Undo everything**, profile
capture, the `MaxExtendedPauseDays` policy and exit code `6`. Pages mark them with
*(new after v0.2.0)*.
