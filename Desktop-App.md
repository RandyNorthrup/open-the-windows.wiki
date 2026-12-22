# Desktop App

`OpenTheWindows.exe` is the desktop app. It uses the same engine as the `otw` command line, so a
change made in one shows up in the other (for example in **History** and `otw history`).

> **Which version is this?** These pages show the app as it is on the `main` branch, which is newer
> than v0.3.0. If you run v0.3.0, see [If you use v0.3.0](#if-you-use-v030) for the old names.

![The Dashboard before the first check: the four steps, and a tile for every part of Windows you can change](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/dashboard-first.png)

## The idea in four steps

| Step | What you do | Where |
| --- | --- | --- |
| **1. Look** | Check this PC to see what is already set. Checking only reads; it changes nothing. | [Dashboard](Dashboard-and-Health-Checks) |
| **2. Choose** | Pick a profile for a sensible set, or open a page and tick the settings you want. | [Profiles](Profiles), [settings pages](Choosing-Settings) |
| **3. Review and apply** | See exactly what will change. Nothing happens until you confirm. | [Review and Apply](Review-and-Apply) |
| **4. Undo any time** | Every change is recorded with the value it replaced. | [History and Undo](History-and-Undo) |

One exception to step 4: Windows cannot put a removed app back by itself. Each app says how to get
it back, usually from the Microsoft Store.

## Every page

The menu on the left is grouped by what you want to do.

| Group | Page | Open it when you want to… | Guide |
| --- | --- | --- | --- |
| Overview | **Dashboard** | see how this PC is doing and where to start | [Dashboard and Health Checks](Dashboard-and-Health-Checks) |
| Overview | **Profiles** | set up a PC in one go, or copy one PC's settings to another | [Profiles](Profiles) |
| Change Windows | **Privacy** | stop ads, tracking, AI features and data collection | [Choosing Settings](Choosing-Settings) |
| Change Windows | **Security** | harden sign-in, networking and Defender | [Choosing Settings](Choosing-Settings) |
| Change Windows | **Performance** | stop background services, tasks and effects you do not need | [Choosing Settings](Choosing-Settings) |
| Change Windows | **Debloat** | remove preinstalled apps and optional features | [Choosing Settings](Choosing-Settings) |
| Change Windows | **Taskbar & Explorer** | tidy the taskbar, Start menu, Widgets and File Explorer | [Choosing Settings](Choosing-Settings) |
| Change Windows | **All settings** | search everything at once | [Choosing Settings](Choosing-Settings) |
| Updates | **Windows Update** | pause, hold, repair or hide updates now | [Windows Update Control](Windows-Update-Control) |
| Updates | **Update settings** | set lasting rules for updates, such as deferrals and restarts | [Choosing Settings](Choosing-Settings) |
| Watch and undo | **Startup apps** | stop apps starting at sign-in, or spot new ones | [Startup Apps, App Access and Persistence Watch](Startup-Apps-App-Access-and-Persistence-Watch) |
| Watch and undo | **App access** | see what used the camera, microphone or location | [Startup Apps, App Access and Persistence Watch](Startup-Apps-App-Access-and-Persistence-Watch#app-access) |
| Watch and undo | **History** | see what was changed, and undo it | [History and Undo](History-and-Undo) |
| This app | **Settings** | choose restore points, theme and more | [below](#settings) |
| This app | **How it works** | look up what a badge, level or result means | [below](#how-it-works) |
| This app | **About** | see the version, or check for a newer one | [below](#about) |

Not sure what to pick? [What Should I Use?](What-Should-I-Use) starts from what you want to
achieve.

## Good to know

- **It asks for administrator rights (UAC) each time it starts**, because Windows needs them to
  change machine settings.
- **Nothing is scanned on its own.** The app reads settings, scores baselines and reads the update
  status only when you select the button for it. **Startup apps**, **App access**, **Profiles** and
  **History** load their short lists when you open them.
- **A check is shared.** After **Check this PC**, every settings page already shows what is in
  place. You do not have to scan each page.
- **Buttons ending in "…" ask you something first.** They open a review, a confirmation or a file
  window before anything happens.
- **Hover for an explanation.** Buttons, badges and filters have a tooltip. A grayed-out button
  says in its tooltip what it needs.
- **Keyboard and screen readers.** Press <kbd>Alt</kbd> to see the shortcut letter of each button.
  Lists, badges and rings are named for screen readers.
- **If something goes wrong**, the app shows a message instead of closing, and writes details to
  `%LocalAppData%\OpenTheWindows\gui-errors.log`.

## Settings

![The Settings page: restore point, File Explorer restart, enterprise mode, theme and language](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/settings.png)

| Setting | Default | What it does | When to change it |
| --- | --- | --- | --- |
| **Create a System Restore point first** | On | Windows keeps a copy of its system state from before each apply. It is a second safety net beside History. | Leave it on. Turn it off only if System Restore is not allowed on the PC. |
| **Restart File Explorer when a change needs it** | Off | Pre-ticks the same option in the review window, so taskbar and File Explorer changes show at once. Open folders close; your apps stay open. | Turn it on if you often change the taskbar or File Explorer. |
| **Enterprise mode** | Off | Hides the **Home** and **Gamer** profiles | Turn it on for work PCs |
| **Theme** | System | Follow Windows, or always use light or dark | Any time; it applies at once |
| **Language** | en-US | English (United States) is the only language for now | |

Your choices are saved in `%LocalAppData%\OpenTheWindows\gui-settings.json`.

The dark theme:

![The Privacy page in the dark theme](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/privacy-dark.png)

## How it works

![The How it works page: the four steps, levels, risk badges, scan results, run results and common questions](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/guide.png)

A built-in help page. It explains the four steps, the levels, the risk badges, what a scan and a
run can say, and common questions. It works without a network connection.

## About

![The About page with the version, license and the update check](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/about.png)

Shows the version, the license (MIT) and the homepage. **Check for updates** makes one HTTPS
request to GitHub Releases and says whether a newer version exists. The app never checks on its
own and never downloads anything.

## If you use v0.3.0

The app was reorganized after v0.3.0. Everything v0.3.0 can do is still there, under these names:

| In v0.3.0 | Now |
| --- | --- |
| Updates | **Windows Update** |
| Updates entries (only through levels and profiles) | **Update settings** page |
| Shell | **Taskbar & Explorer** |
| Startup | **Startup apps** |
| Persistence watch | **Find out what adds itself**, on the Startup apps page |
| Revert run…, Revert entry… | **Undo run…**, **Undo setting…** |
| Pause (extended)… | **Pause for longer…** |
| Hold feature updates at a release | **Stay on a Windows release** |
| Show only not applied | **Only not applied** |
| Show every capability | **Show everything recorded** |

New since v0.3.0: the health check on the Dashboard (before, only `otw health` had it), the
**All settings** and **How it works** pages, and settings grouped by topic.
