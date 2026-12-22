# What Should I Use?

Start from what you want to achieve. Every answer here can be previewed first, and everything except
a removed app can be undone from [History](History-and-Undo).

## I just want a good setup

| You are… | Do this |
| --- | --- |
| at home, and want less noise without surprises | **Profiles > Home** |
| a gamer | **Profiles > Gamer**, then read its Performance and Debloat changes before you apply |
| a developer | **Profiles > Developer** |
| an enthusiast who likes a clean, lean PC | **Profiles > Power User** |
| someone who puts privacy above convenience | **Profiles > Privacy Max**. Expect some cloud features to stop working. |
| setting up a company PC | **Profiles > Enterprise Workstation**, on a test PC first |
| setting up a shared PC or a kiosk | **Profiles > Kiosk / Shared**, on a test PC first |

Select the profile, read **How far it goes** and **Good to know**, then **Review & apply…**. More on
[Profiles](Profiles).

## I want to fix one thing

| I want to… | Go to |
| --- | --- |
| get rid of Copilot, Recall and other AI features | **All settings**, search `copilot` or `recall`. They are under [AI, Copilot and Recall](Privacy-Settings#ai-copilot-and-recall). |
| stop ads and suggestions in Windows | **Privacy**: [Ads, tips and suggestions](Privacy-Settings#ads-tips-and-suggestions) |
| send less data to Microsoft | **Privacy**: [Diagnostic data and feedback](Privacy-Settings#diagnostic-data-and-feedback) |
| stop the web showing up in Start search | **Privacy**: [Search and activity history](Privacy-Settings#search-and-activity-history) |
| remove apps I never installed | **Debloat**: [Preinstalled apps](Debloat-Settings#preinstalled-apps) |
| hide Widgets, or tidy the taskbar and Start | **Taskbar & Explorer** |
| see file extensions in File Explorer | **Taskbar & Explorer**: *Show file name extensions* |
| stop apps opening when I sign in | **Startup apps**: select the app, then **Turn off…** |
| find out what an installer added | **Startup apps**: **Record baseline…** before you install, **Compare** after |
| know which app used my camera or microphone | **App access** |

## I want to control updates

| I want to… | Go to |
| --- | --- |
| have no updates during a trip or a deadline | **Windows Update > Pause updates**, up to 35 days |
| stay on my Windows release and still get security updates | **Windows Update > Stay on a Windows release** (not on Windows Home) |
| skip one update that causes trouble | **Windows Update > Hide one update** |
| fix updates that are stuck or keep failing | **Windows Update > Repair Windows Update** |
| get updates a little later, every time | **Update settings**: [When updates arrive](Windows-Update-Settings#when-updates-arrive) |
| stop surprise restarts | **Update settings**: [Restarts and notifications](Windows-Update-Settings#restarts-and-notifications) |
| keep Windows from replacing my drivers | **Update settings**: [What updates include](Windows-Update-Settings#what-updates-include) |

## I want a safer PC

1. **Dashboard > Check this PC.** Fix what *needs attention*, then decide about what is *worth a
   look*. Each check is explained on [Dashboard and Health Checks](Dashboard-and-Health-Checks).
2. **Security**, level **Basic**, then **Review & apply…**.
3. Try **Balanced** once *Basic* has worked for you for a while.
4. If you must follow a standard, select **Score this machine** on the Dashboard and use the
   baseline filter on the Security page. See [Security Baseline Audits](Security-Baseline-Audits).

## I look after more than one PC

| I want to… | Read |
| --- | --- |
| copy a good setup to other PCs | [Capture a PC as a profile](Profiles#capture-a-pc-as-a-profile) |
| apply it without clicking | [Command-Line Reference](Command-Line-Reference) |
| keep PCs that way after Windows updates | [Enterprise Deployment](Enterprise-Deployment#scheduled-remediation-and-audit-tasks) |
| allow only profiles we signed | [Signing profiles](Profiles#signing-profiles) |

## Which level?

| Level | Choose it when |
| --- | --- |
| **Basic** | The PC belongs to someone else, or you do not want to notice anything |
| **Balanced** | It is your own PC and you accept small trade-offs. The best place to start. |
| **Strict** | Privacy or security matters more to you than some convenience, and you will read the side effects |
| **Paranoid** | You know what each setting does and accept that features stop working |

A higher level is not "better". It gives up more. See
[Levels, Risk and Verification](Levels-Risk-and-Verification).

## When not to use this app

- **Your organization manages the PC.** Ask your administrator. Managed settings are left alone.
- **Windows is broken.** Repair Windows first; settings do not fix damaged system files.
- **You want to turn off Defender or stop updates for good.** This app does not do that, on purpose.
  See [What it never does](Home#what-it-never-does).
