# Taskbar and Explorer Settings

How File Explorer, the taskbar, the Start menu, Settings and Widgets look and behave. On the
command line this category is called `shell`.

![The Taskbar & Explorer page](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/shell.png)

**When to use it:** to tidy the desktop, or to see file extensions and hidden files.

**Where to start:** tick what you like; these are matters of taste. Most need File Explorer
restarted to show, and the review window offers to do that.

**Command line:** `otw catalog list --category Shell` lists these settings, and
`otw catalog show <id>` explains one.

## How to read this page

Each setting shows its risk (🟢 Safe, 🟡 Caution, 🟠 Advanced, 🔴 Breaking), the lowest
[level](Levels-Risk-and-Verification) that includes it, and what it needs to take effect. **Draft**
means it is not verified on a test PC yet, so no level selects it. Open **Technical details** for
the id, the exact change and the documentation it is based on. How to pick and apply settings:
[Choosing Settings](Choosing-Settings).

## The settings

<!-- settings:start -->

| Topic | Settings |
| --- | --- |
| [File Explorer](#file-explorer) | 15 |
| [Taskbar](#taskbar) | 11 |
| [Start menu](#start-menu) | 5 |
| [Settings and Widgets](#settings-and-widgets) | 2 |

### File Explorer

#### Show file name extensions

🟢 Safe · Basic level · needs File Explorer restarted

Makes File Explorer show extensions for known file types.

- **Why you might want it:** Hidden extensions are a classic phishing aid ('invoice.pdf.exe'); showing them costs nothing.

<details><summary>Technical details</summary>

- Id: `shell.explorer.show-file-extensions`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `HideFileExt` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines>
- Source: <https://support.microsoft.com/windows/common-file-name-extensions-in-windows-da4a4430-8e76-89c5-59f7-1cdbbc75cb01>

</details>

#### Show hidden files and folders

🟢 Safe · Basic level · needs File Explorer restarted

Makes File Explorer display items marked hidden. Protected operating-system files stay hidden.

- **Why you might want it:** Lets you see dot-folders and app data that are hidden by default; does not reveal protected OS files, so it stays comparatively safe.

<details><summary>Technical details</summary>

- Id: `shell.explorer.show-hidden-files`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `Hidden` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Open File Explorer to This PC

🟢 Safe · Basic level · needs File Explorer restarted

Makes new File Explorer windows open on This PC instead of the Home / Quick Access page.

- **Why you might want it:** Lands you on your drives and folders rather than a recommendations page; a long-standing user preference.

<details><summary>Technical details</summary>

- Id: `shell.explorer.launch-to-this-pc`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `LaunchTo` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Use compact spacing in File Explorer

🟢 Safe · Basic level · needs File Explorer restarted

Enables compact view so list rows sit closer together, as in Windows 10.

- **Why you might want it:** Fits more items on screen for users who dislike the roomier Windows 11 spacing; off by default and purely a preference.

<details><summary>Technical details</summary>

- Id: `shell.explorer.enable-compact-mode`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `UseCompactMode` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Turn off item check boxes in File Explorer

🟢 Safe · Basic level · needs File Explorer restarted

Disables the hover check boxes File Explorer can show for selecting items.

- **Why you might want it:** Restores plain click selection for users who find the check boxes distracting; they are not shown by default.

<details><summary>Technical details</summary>

- Id: `shell.explorer.disable-item-checkboxes`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `AutoCheckSelect` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide recent files in Quick Access and Home

🟢 Safe · Balanced level · needs File Explorer restarted

Stops File Explorer's Home and Quick Access from listing recently used files.

- **Why you might want it:** Keeps a history of your recent documents off screen on shared or presented machines.
- **Watch out for:** The Explorer Home page becomes sparser.

<details><summary>Technical details</summary>

- Id: `shell.explorer.disable-recent-files`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer`, `ShowRecent` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide frequent folders in Quick Access and Home

🟢 Safe · Balanced level · needs File Explorer restarted

Stops File Explorer's Home and Quick Access from listing frequently used folders.

- **Why you might want it:** Prevents your commonly used folders from being advertised in Explorer, a small privacy and clutter improvement.
- **Watch out for:** The Explorer Home page becomes sparser.

<details><summary>Technical details</summary>

- Id: `shell.explorer.disable-frequent-folders`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer`, `ShowFrequent` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide Office and OneDrive files in Explorer Home

🟢 Safe · Balanced level · needs File Explorer restarted

Stops File Explorer's Home from showing recommended Office and OneDrive cloud files.

- **Why you might want it:** Removes cloud-file recommendations that pull from your Microsoft account, a privacy and clutter win.

<details><summary>Technical details</summary>

- Id: `shell.explorer.disable-cloud-files-quick-access`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer`, `ShowCloudFilesInQuickAccess` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide Gallery from the Explorer navigation pane

🟡 Caution · Basic level · needs File Explorer restarted

Removes the Gallery entry from the left-hand navigation pane in File Explorer.

- **Why you might want it:** Declutters the navigation pane for users who do not use the photo Gallery view. Editing a shell CLSID pin can be undone by feature updates, hence a small caution.
- **Watch out for:** A feature update may restore the entry.

<details><summary>Technical details</summary>

- Id: `shell.explorer.hide-gallery-nav-pane`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Classes\CLSID\{e88865ea-0e1c-4e20-9aa6-edcd0212c87c}`, `System.IsPinnedToNameSpaceTree` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Hide OneDrive from the Explorer navigation pane

🟡 Caution · Basic level · needs File Explorer restarted

Removes the personal OneDrive entry from the left-hand navigation pane in File Explorer.

- **Why you might want it:** Declutters the navigation pane without uninstalling OneDrive. Editing a shell CLSID pin can be undone by feature updates, hence a small caution.
- **Watch out for:** Only hides the navigation-pane entry; OneDrive stays installed and syncing.
- **Watch out for:** A feature update may restore the entry.

<details><summary>Technical details</summary>

- Id: `shell.explorer.hide-onedrive-nav-pane`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Classes\CLSID\{018D5C66-4533-4307-9B53-224DE2ED1FE6}`, `System.IsPinnedToNameSpaceTree` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Hide 3D Objects from the Explorer navigation pane

🟡 Caution · Basic level · needs File Explorer restarted

Removes the legacy 3D Objects folder from the File Explorer navigation pane.

- **Why you might want it:** Removes an obsolete folder that most users never open. Editing a shell CLSID pin can be undone by feature updates, hence a small caution.
- **Watch out for:** A feature update may restore the entry.

<details><summary>Technical details</summary>

- Id: `shell.explorer.hide-3d-objects-nav-pane`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Classes\CLSID\{0DB7E03F-FC29-4DC6-9020-FF41B59E513A}`, `System.IsPinnedToNameSpaceTree` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Restore the Windows 10 classic context menu

🟡 Caution · Basic level · needs File Explorer restarted

Registers an empty in-process handler under the shell CLSID so right-click shows the full classic context menu instead of the 'Show more options' shortcut.

- **Why you might want it:** Brings back the single, complete right-click menu that many users prefer. This is an undocumented shell hack: it removes the new menu and is reverted by deleting the key.
- **Watch out for:** The new context menu is hidden, including its top-level 'Open in Terminal', Share and Copilot entries.
- **Watch out for:** Undocumented registry hack; behavior on future Windows builds is not guaranteed.

<details><summary>Technical details</summary>

- Id: `shell.explorer.classic-context-menu`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32`, `(Default)` = `(empty)` (Sz)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Show highly detailed startup and shutdown messages

🟢 Safe · Strict level · needs you to sign out and in

Enables verbose status messages during sign-in, sign-out, startup and shutdown.

- **Why you might want it:** Surfaces exactly which step Windows is on when boot or sign-in is slow, which helps diagnose profile and Group Policy delays. Aimed at developers and administrators.

<details><summary>Technical details</summary>

- Id: `shell.explorer.verbose-status-messages`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `VerboseStatus` = `1` (Dword)
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Show technical details on the stop (BSoD) screen

🟢 Safe · Strict level · takes effect at once

Adds the technical bug-check parameters to the blue-screen crash display.

- **Why you might want it:** Puts the stop code parameters on screen so a crash can be read without a memory dump; a diagnostics aid for developers and administrators. Applies on the next stop error.

<details><summary>Technical details</summary>

- Id: `shell.explorer.detailed-bsod`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\CrashControl`, `DisplayParameters` = `1` (Dword)
- Source: <https://github.com/ChrisTitusTech/winutil>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide Home from the File Explorer navigation pane

🟢 Safe · Balanced level · needs File Explorer restarted

Removes the Home node from the File Explorer left navigation pane.

- **Why you might want it:** Home aggregates recent, favorite and cloud files; hiding it gives a cleaner, more predictable folder tree. Reversible by deleting the value.

<details><summary>Technical details</summary>

- Id: `shell.explorer.hide-home-from-nav-pane`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Classes\CLSID\{f874310e-b6b7-47dc-bc84-b9e6b38f5903}`, `System.IsPinnedToNameSpaceTree` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

### Taskbar

#### Turn off Widgets (news and interests)

🟢 Safe · Basic level · needs File Explorer restarted

Applies the policy that removes the Widgets board and taskbar button.

- **Why you might want it:** Widgets stream MSN news and ads and keep a WebView process alive; the taskbar toggle alone is reverted by feature updates.
- **Watch out for:** The Widgets board, its taskbar button and lock-screen widgets are unavailable.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.disable-widgets`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Dsh`, `AllowNewsAndInterests` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-newsandinterests>

</details>

#### Align the taskbar to the left

🟢 Safe · Basic level · needs File Explorer restarted

Moves the Start button and taskbar icons to the left edge instead of the center.

- **Why you might want it:** Restores the pre-Windows 11 muscle memory of a fixed bottom-left Start button; purely cosmetic and instantly reversible.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.left-alignment`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `TaskbarAl` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide the Chat (Microsoft Teams) taskbar button

🟢 Safe · Basic level · needs File Explorer restarted

Removes the consumer Teams Chat button from the taskbar on Windows 11 22H2.

- **Why you might want it:** Frees taskbar space for users who do not use consumer Teams; the toggle only applies to 22H2, as the button was removed outright in 23H2 (KB5031455+).
- **Watch out for:** Has no effect on 23H2 and later, where the Chat button was already removed from the taskbar.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.disable-chat-button`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `TaskbarMn` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Shrink the taskbar search box to an icon

🟢 Safe · Basic level · needs File Explorer restarted

Replaces the wide taskbar search box with a single search icon (mode 1). The value also supports 0 hidden, 2 box and 3 icon with label.

- **Why you might want it:** Reclaims a large amount of taskbar width while keeping search one click away; a per-user preference with no functional loss.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.search-box-mode`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Search`, `SearchboxTaskbarMode` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-search>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide the Task View taskbar button

🟢 Safe · Basic level · needs File Explorer restarted

Removes the Task View (virtual desktops / timeline) button from the taskbar.

- **Why you might want it:** Task View is still reachable with Win+Tab; hiding the button declutters the taskbar for users who never click it.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.disable-task-view-button`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `ShowTaskViewButton` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-start>

</details>

#### Never combine taskbar buttons (show labels)

🟢 Safe · Basic level · needs File Explorer restarted

Sets the primary taskbar to never combine buttons of the same app and to show window labels.

- **Why you might want it:** Labeled, uncombined buttons make it faster to pick a specific window; the 'never combine' option returned to the taskbar in 23H2.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.never-combine-buttons`
- Changes: the signed-in user's own settings
- For: build 22631 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `TaskbarGlomLevel` = `2` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Never combine taskbar buttons on other monitors

🟢 Safe · Basic level · needs File Explorer restarted

Sets the taskbars on secondary monitors to never combine buttons and to show window labels.

- **Why you might want it:** Applies the same uncombined, labeled layout to additional monitors, which have an independent setting from the primary taskbar.
- **Watch out for:** Only relevant on multi-monitor setups.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.never-combine-buttons-secondary`
- Changes: the signed-in user's own settings
- For: build 22631 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `MMTaskbarGlomLevel` = `2` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Add End task to the taskbar right-click menu

🟢 Safe · Basic level · needs File Explorer restarted

Enables the developer option that adds an 'End task' command to a running app's taskbar context menu.

- **Why you might want it:** Lets you force-kill a hung app straight from the taskbar without opening Task Manager; off by default under developer settings.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.enable-end-task`
- Changes: the signed-in user's own settings
- For: build 22631 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\TaskbarDeveloperSettings`, `TaskbarEndTask` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Taskbar click shows the last active window

🟢 Safe · Basic level · needs File Explorer restarted

Makes a click on a combined taskbar button switch straight to the last active window of that app instead of showing thumbnails.

- **Why you might want it:** Restores the classic single-click behavior that many long-time users prefer; absent by default.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.last-active-click`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `LastActiveClick` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Show seconds in the taskbar clock

🟢 Safe · Basic level · needs File Explorer restarted

Adds seconds to the system-tray clock.

- **Why you might want it:** Useful when timing things at a glance; off by default because Microsoft notes it costs a little extra CPU and battery. A personal preference, not applied unless chosen.
- **Watch out for:** Slightly higher CPU and battery use, as Windows warns in Settings.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.show-seconds-in-clock`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `ShowSecondsInSystemClock` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Show taskbar buttons only where the window is open (multi-monitor)

🟢 Safe · Balanced level · needs File Explorer restarted

Sets the multi-monitor taskbar so each application's button appears only on the taskbar of the monitor showing that window.

- **Why you might want it:** On multi-monitor setups this keeps each monitor's taskbar limited to its own windows, cutting clutter. Reversible.

<details><summary>Technical details</summary>

- Id: `shell.taskbar.multimonitor-buttons-active-only`
- Changes: the signed-in user's own settings
- For: build 22000 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `MMTaskbarMode` = `2` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

### Start menu

#### Hide recommendations and promoted apps in Start

🟢 Safe · Basic level · needs File Explorer restarted

Turns off the recommendation and app-promotion content in the Start menu for this user.

- **Why you might want it:** The Recommended section shows promoted Store apps and recently used files that many users consider ads or a privacy leak on shared screens.

<details><summary>Technical details</summary>

- Id: `shell.start.disable-recommendations`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `Start_IrisRecommendations` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-start>

</details>

#### Start menu 'More pins' layout

🟢 Safe · Basic level · needs File Explorer restarted

Switches the Start menu to the layout that shows an extra row of pins and a smaller recommended area.

- **Why you might want it:** Gives more room to pinned apps for people who pin heavily; a per-user layout preference, absent (default layout) by default.

<details><summary>Technical details</summary>

- Id: `shell.start.more-pins-layout`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `Start_Layout` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide the Phone Link panel in Start

🟢 Safe · Basic level · needs File Explorer restarted

Turns off the mobile-device companion panel that Phone Link adds to the Start menu.

- **Why you might want it:** Removes an unused side panel for people who do not link a phone; leaves the Phone Link app itself installed.

<details><summary>Technical details</summary>

- Id: `shell.start.disable-phone-link-panel`
- Changes: the signed-in user's own settings
- For: build 22631 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Start\Companions\Microsoft.YourPhone_8wekyb3d8bbwe`, `IsEnabled` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide recently added apps in Start

🟢 Safe · Basic level · needs File Explorer restarted

Removes newly installed apps from the Start menu's recommendations.

- **Why you might want it:** Keeps freshly installed apps from being highlighted in Start; a per-user preference.

<details><summary>Technical details</summary>

- Id: `shell.start.disable-recently-added`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Start`, `ShowRecentList` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Hide the most-used apps list in Start

🟢 Safe · Basic level · needs File Explorer restarted

Removes the frequently used apps entries from the Start menu's recommendations.

- **Why you might want it:** Prevents the Start menu from surfacing your most-used apps; a per-user preference.

<details><summary>Technical details</summary>

- Id: `shell.start.disable-most-used`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Start`, `ShowFrequentList` = `0` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

### Settings and Widgets

#### Hide the Settings Home page

🟢 Safe · Balanced level · needs you to sign out and in

Sets SettingsPageVisibility to hide:home so Settings opens on System instead of the promotional Home page (Microsoft 365, Game Pass and similar cards).

- **Why you might want it:** Cloud Content policies hide some 365 upsell cards but do not remove the Home page itself. Microsoft's Settings Page Visibility policy is the supported way to hide Home. Other Settings pages stay reachable.
- **Watch out for:** Settings no longer shows the Home page. Sign out (or reboot) for the navigation list to update.

<details><summary>Technical details</summary>

- Id: `shell.settings.hide-home`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22631 or later
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer`, `SettingsPageVisibility` = `hide:home` (Sz)
- Source: <https://learn.microsoft.com/en-us/windows/configuration/hide-show-pages-in-settings-app>
- Source: <https://pureinfotech.com/remove-settings-home-windows-11>

</details>

#### Hide Widgets on the lock screen

🟢 Safe · Basic level · takes effect at once

Applies DisableWidgetsOnLockScreen so the lock screen does not show the Widgets board, while leaving the taskbar Widgets policy alone.

- **Why you might want it:** Turning off Widgets entirely also kills lock-screen widgets. This policy is the finer control for keeping taskbar Widgets but dropping lock-screen weather/news. The policy value is absent by default.
- **Watch out for:** Lock-screen Widgets (weather, MSN feed) are hidden. The taskbar Widgets button is unchanged unless shell.taskbar.disable-widgets is also applied.

<details><summary>Technical details</summary>

- Id: `shell.widgets.disable-lock-screen`
- Changes: the whole PC
- For: build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Dsh`, `DisableWidgetsOnLockScreen` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-newsandinterests>
- Source: <https://www.anoopcnair.com/intune-settings-catalog-windows-11-25h2-update/>

</details>
<!-- settings:end -->
