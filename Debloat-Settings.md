# Debloat Settings

Preinstalled apps, optional Windows features, and the policies that keep removed apps from coming
back.

![The Debloat page with a preinstalled app selected](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/debloat.png)

**When to use it:** on a new PC, to remove what you did not ask for.

**Where to start:** level *Off*. Tick only what you do not want.

> **Windows cannot put a removed app back by itself.** Apps are removed for every user of the PC.
> Each app below says how to get it back, usually from the Microsoft Store.

**Command line:** `otw catalog list --category Debloat` lists these settings, and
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
| [Keep removed apps away](#keep-removed-apps-away) | 2 |
| [Preinstalled apps](#preinstalled-apps) | 50 |
| [Optional Windows features](#optional-windows-features) | 15 |

### Keep removed apps away

#### Stop automatic installation of suggested apps

🟢 Safe · Basic level · takes effect at once

Turns off Content Delivery Manager features that silently install promoted third-party apps and pin suggestions in Start.

- **Why you might want it:** These are the Start-menu stubs (streaming, games, social) that appear after setup and after feature updates.

<details><summary>Technical details</summary>

- Id: `debloat.content-delivery.disable-app-suggestions`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SilentInstalledAppsEnabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `OemPreInstalledAppsEnabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `PreInstalledAppsEnabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SubscribedContent-338388Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-experience>

</details>

#### Persist inbox Store-app removal (official policy)

🟡 Caution · Strict level · needs you to sign out and in · **Draft**

Enables RemoveDefaultMicrosoftStorePackages for consumer inbox apps (Clipchamp, Copilot, Bing News/Weather, Solitaire, Feedback Hub, Office Hub, Teams, Xbox client/overlay/identity/TCUI). While the policy is on, those apps stay uninstalled and the Store cannot put them back. Enterprise and Education, 24H2+.

- **Why you might want it:** Appx removal is immediate but Windows re-offers packages after feature updates. This is Microsoft's supported persistence policy. It does not remove Calculator, Notepad, Paint, Photos, Camera or Terminal. Removals apply at sign-in, not mid-session. Complements the individual Appx entries.
- **Watch out for:** Selected inbox apps are uninstalled at the next sign-in and blocked from Store reinstall while the policy stays on. Local app data for those packages is removed. Calculator, Notepad, Paint, Photos, Camera and Terminal are not in this list.

<details><summary>Technical details</summary>

- Id: `debloat.policy.remove-inbox-store-packages`
- Changes: the whole PC
- For: Enterprise, Education; build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `Enabled` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `Clipchamp` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `Copilot` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `BingNews` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `BingWeather` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `MicrosoftSolitaireCollection` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `WindowsFeedbackHub` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `MicrosoftOfficeHub` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `MSTeams` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `GamingApp` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `XboxGamingOverlay` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `XboxIdentityProvider` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx\RemoveDefaultMicrosoftStorePackages`, `XboxTCUI` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/configuration/policy-based-inbox-app-removal/policy-based-inbox-app-removal>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-applicationmanagement>

</details>

### Preinstalled apps

#### Block silent re-install of OEM companion apps via device metadata

🟡 Caution · Balanced level · takes effect at once

Applies the Prevent Device Metadata From Network policy so Windows stops fetching device metadata that can silently re-install OEM companion apps (for example an LG monitor, Alienware, or Razer utility) after a hardware scan or update.

- **Why you might want it:** Removing an OEM stub is pointless if Windows re-installs it from device metadata on the next hardware scan. Device metadata retrieval is deprecated as of May 2025, so blocking it has little functional downside.
- **Watch out for:** Some devices may show a generic name or icon in Devices and Printers because rich device metadata is no longer downloaded.

<details><summary>Technical details</summary>

- Id: `debloat.apps.prevent-device-metadata-reinstall`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Device Metadata`, `PreventDeviceMetadataFromNetwork` = `1` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/ChrisTitusTech/winutil>
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>

</details>

#### Remove Cortana

🟢 Safe · Basic level · takes effect at once · **Draft**

Removes the deprecated Cortana app for all users and deprovisions it.

- **Why you might want it:** Cortana was deprecated in June 2023 and is no longer provisioned on Windows 11 24H2+; it only lingers on upgraded 22H2/23H2 images and has no remaining system role.
- **Watch out for:** No functional loss - Cortana's search integration was already removed from Windows.
- **Watch out for:** Not re-provisioned after removal (absent on clean 24H2+ images).
- **How to get it back:** Cortana is deprecated and no longer distributed; there is no supported reinstall path (it exists only on older upgraded images).

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-cortana`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.549981C3F5F10_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft News (MSN)

🟢 Safe · Basic level · takes effect at once

Removes the Microsoft News / MSN Start news app for all users and deprovisions it.

- **Why you might want it:** The MSN news app is an ad-supported content app with no system dependency; the Widgets feed uses a different component and is unaffected.
- **Watch out for:** The Widgets news feed uses the Web Experience pack, not this app, and keeps working.
- **Watch out for:** May be re-provisioned by a feature update, and the Store may re-offer it.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft News"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-bing-news`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.BingNews_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>

</details>

#### Remove MSN Weather

🟢 Safe · Basic level · takes effect at once

Removes the MSN Weather app for all users and deprovisions it.

- **Why you might want it:** MSN Weather is a standalone content app with no system dependency; the Widgets weather tile is independent.
- **Watch out for:** The Widgets weather tile is independent and keeps working.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "MSN Weather"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-bing-weather`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.BingWeather_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Bing web-search app

🟡 Caution · Balanced level · takes effect at once

Removes the Bing web-results app that backs web answers in Windows Search (24H2+).

- **Why you might want it:** This app only adds Bing web results to Start/Windows Search; removing it does not remove Windows Search itself. Remove only if you do not want web results in Start.
- **Watch out for:** Removes Bing web results from Start / Windows Search; Windows Search itself is unaffected.
- **Watch out for:** Many users want web results in Start search - remove only if you do not.
- **Watch out for:** In the EEA this is the officially uninstallable "Web Search from Microsoft Bing".
- **Watch out for:** May be re-provisioned by a feature update or re-offered by the Store.
- **How to get it back:** Reinstall from the Microsoft Store; a feature update also restores it.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-bing-search`
- Changes: the whole PC
- For: build 26100 or later
- App removal: `Microsoft.BingSearch_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Copilot app

🟢 Safe · Balanced level · takes effect at once

Removes the consumer Microsoft Copilot Store app for all users and deprovisions it.

- **Why you might want it:** The consumer Copilot app is an optional assistant; after removal the Copilot hardware key falls back to Search (or whatever SetCopilotHardwareKey specifies).
- **Watch out for:** The Copilot hardware key falls back to Search (or whatever SetCopilotHardwareKey specifies).
- **Watch out for:** Re-offered by Windows Update/Store and re-pinned after feature updates; the consumer Copilot app is not permanently removable without a policy or AppLocker rule.
- **How to get it back:** Microsoft Store: ms-windows-store://pdp/?productid=9NHT9RB2F4HD

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-copilot`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Copilot_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-windows-copilot>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Clipchamp

🟢 Safe · Balanced level · takes effect at once

Removes the Clipchamp video editor for all users and deprovisions it.

- **Why you might want it:** Clipchamp is an optional Store video editor on Microsoft's official inbox-removal list. Nothing in Windows depends on it.
- **Watch out for:** The Clipchamp video editor is gone. Reinstall from the Store.
- **How to get it back:** Microsoft Store: ms-windows-store://pdp/?productid=9P1J8S7CCWWT

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-clipchamp`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Clipchamp.Clipchamp_yxz26nhyzhsrt`
- Source: <https://learn.microsoft.com/en-us/windows/configuration/policy-based-inbox-app-removal/policy-based-inbox-app-removal>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft 365 Copilot (Office Hub)

🟢 Safe · Balanced level · takes effect at once

Removes the Microsoft 365 Copilot app (formerly the Microsoft 365 / Office hub) for all users and deprovisions it.

- **Why you might want it:** This is a launcher/hub for Microsoft 365; removing it does not affect installed Office desktop apps.
- **Watch out for:** On Entra/work accounts this is the Copilot-key default target; removing it makes the key fall back.
- **Watch out for:** Re-offered by Windows Update/Store and auto-installed for Microsoft 365 desktop users.
- **How to get it back:** Microsoft Store: ms-windows-store://pdp/?productid=9WZDNCRD29V9

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-microsoft-365-copilot`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.MicrosoftOfficeHub_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-windows-copilot>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove new Outlook for Windows

🟢 Safe · Balanced level · takes effect at once

Removes the new Outlook for Windows app for all users and deprovisions it.

- **Why you might want it:** The new Outlook is an optional mail client. Note that legacy Mail and Calendar reached end of life on 31 Dec 2024, so removing new Outlook can leave no built-in mail client.
- **Watch out for:** Legacy Mail and Calendar reached end of life on 31 Dec 2024, so removing new Outlook can leave no built-in mail client.
- **Watch out for:** On 24H2+ the deprovisioning sticks; on 23H2 (pre-March 2024) and Windows 10 it can be re-offered via the UScheduler\_Oobe updater.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Outlook for Windows"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-outlook-new`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.OutlookForWindows_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/microsoft-365-apps/outlook/get-started/control-install>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove legacy Mail and Calendar

🟢 Safe · Basic level · takes effect at once

Removes the legacy Mail, Calendar and People (windowscommunicationsapps) bundle for all users and deprovisions it.

- **Why you might want it:** The legacy Mail/Calendar apps reached end of life and only remain on upgraded machines; the new Outlook replaces them.
- **Watch out for:** Legacy Mail, Calendar and People are end of life and only present on upgraded machines.
- **Watch out for:** Removed from the Windows image in late 2024 and not re-provisioned.
- **How to get it back:** Legacy Mail and Calendar are end of life and no longer distributed; use the new Outlook for Windows instead.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-mail-calendar-people`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.windowscommunicationsapps_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/microsoft-365-apps/outlook/get-started/control-install>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove People app

🟢 Safe · Basic level · takes effect at once

Removes the standalone People app for all users and deprovisions it.

- **Why you might want it:** The People app was only a dependency of the legacy Mail/Calendar apps and has no remaining role.
- **Watch out for:** Was only a dependency of the legacy Mail/Calendar apps.
- **Watch out for:** Not re-provisioned after removal.
- **How to get it back:** Reinstall from the Microsoft Store if still listed; the People app is legacy.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-people`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.People_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Teams (new)

🟢 Safe · Balanced level · takes effect at once

Removes the new Microsoft Teams app (free/work) for all users and deprovisions it.

- **Why you might want it:** The bundled Teams app is optional; removing it clears the taskbar Chat/Teams entry and nothing else depends on it.
- **Watch out for:** Removes the taskbar Chat/Teams entry; nothing else depends on it.
- **Watch out for:** Re-provisioned by feature updates on consumer SKUs and re-offered by Windows Update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft Teams"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-teams`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `MSTeams_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Remove Teams personal (legacy Chat)

🟢 Safe · Basic level · takes effect at once

Removes the legacy personal Teams / Chat app (22H2/23H2) for all users and deprovisions it.

- **Why you might want it:** The old personal Teams/Chat app is superseded by the new Teams and has no dependencies.
- **Watch out for:** Legacy personal Teams/Chat (22H2/23H2); nothing depends on it.
- **Watch out for:** Not re-provisioned after removal.
- **How to get it back:** Reinstall the current Teams from the Microsoft Store; the legacy personal Teams is no longer distributed.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-teams-personal`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `MicrosoftTeams_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Sticky Notes

🟢 Safe · Balanced level · takes effect at once

Removes the Microsoft Sticky Notes app for all users and deprovisions it.

- **Why you might want it:** Sticky Notes is an optional notes app; notes synced to your Microsoft account remain available online.
- **Watch out for:** Local, unsynced notes are lost; notes synced to your Microsoft account remain.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft Sticky Notes"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-sticky-notes`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.MicrosoftStickyNotes_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft To Do

🟢 Safe · Balanced level · takes effect at once

Removes the Microsoft To Do app for all users and deprovisions it.

- **Why you might want it:** To Do is an optional task app with no system dependency; task data stays in your Microsoft account.
- **Watch out for:** No dependencies; To Do data stays in your Microsoft account.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft To Do"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-to-do`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Todos_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Get Help

🟠 Advanced · Strict level · takes effect at once

Removes the Get Help app for all users and deprovisions it.

- **Why you might want it:** Get Help is used by Windows troubleshooters and support links; remove it only if you do not use them.
- **Watch out for:** Settings > System > Troubleshoot troubleshooters launch Get Help; Windows Update and Activation "Get help" links stop working.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Get Help"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-get-help`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.GetHelp_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Tips

🟢 Safe · Basic level · takes effect at once

Removes the deprecated Tips (Get Started) app for all users and deprovisions it.

- **Why you might want it:** Tips was deprecated in November 2023 and cannot be uninstalled from Settings, but PowerShell/Appx removal works; only some "learn more" links use it.
- **Watch out for:** Some "learn more" / tips links stop working.
- **Watch out for:** Deprecated Nov 2023; may be re-provisioned by a feature update until removed from the image.
- **How to get it back:** Reinstall from the Microsoft Store if still listed; the Tips app is deprecated.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-tips`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Getstarted_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Remove Power Automate

🟢 Safe · Basic level · takes effect at once

Removes the Power Automate desktop app for all users and deprovisions it.

- **Why you might want it:** Power Automate is an optional automation app preinstalled on many images; it has no system dependency.
- **Watch out for:** No dependencies.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Power Automate"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-power-automate`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.PowerAutomateDesktop_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Windows Maps

🟢 Safe · Basic level · takes effect at once

Removes the Windows Maps app for all users and deprovisions it.

- **Why you might want it:** Maps was deprecated in April 2025 and removed from the Store in July 2025; only rare offline-maps consumers depend on it.
- **Watch out for:** Rarely, other apps' offline-maps features rely on it.
- **Watch out for:** Deprecated Apr 2025 and removed from the Store Jul 2025; not re-provisioned.
- **How to get it back:** Windows Maps was removed from the Microsoft Store in July 2025; there is no supported reinstall path.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-maps`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.WindowsMaps_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Windows Clock

🟢 Safe · Balanced level · takes effect at once

Removes the Windows Clock app (alarms, timers, focus sessions) for all users and deprovisions it.

- **Why you might want it:** The Clock app is optional; the only integration is the Focus sessions entry in Settings/notification center.
- **Watch out for:** The Focus sessions entry in Settings / notification center uses this app.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Windows Clock"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-clock`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.WindowsAlarms_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Windows Camera

🟠 Advanced · Strict level · takes effect at once

Removes the Windows Camera app for all users and deprovisions it.

- **Why you might want it:** Windows Hello enrollment does not need the Camera app, but several webcam features and OOBE checks do; remove only if you do not use them.
- **Watch out for:** Windows Hello enrollment does not need it, but Snipping Tool webcam/recording, Teams "test camera" links and the OOBE camera check use it; some Copilot+ Studio Effects entry points too.
- **Watch out for:** In the EEA this is the officially uninstallable Camera app.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Windows Camera"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-camera`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.WindowsCamera_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Windows Calculator

🟠 Advanced · Strict level · takes effect at once

Removes the Windows Calculator app for all users and deprovisions it.

- **Why you might want it:** Calculator has no functional dependencies, but most users expect it to be present - hence a cautious, opt-in removal.
- **Watch out for:** No functional dependencies, but most users expect Calculator to be present.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Windows Calculator"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-calculator`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.WindowsCalculator_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Notepad (Store)

🟠 Advanced · Strict level · takes effect at once

Removes the Store version of Notepad for all users and deprovisions it.

- **Why you might want it:** Notepad is the default .txt handler and the notepad.exe alias points to it; remove only if you use another editor. To keep Notepad but drop its AI features, use the DisableAIFeatures policy instead.
- **Watch out for:** Default .txt handler; the notepad.exe alias points to it (the classic Notepad is a separate Feature-on-Demand, Microsoft.Windows.Notepad.System).
- **Watch out for:** To keep Notepad but disable its AI features, set HKLM\\SOFTWARE\\Policies\\WindowsNotepad\\DisableAIFeatures=1 instead of removing it.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Windows Notepad"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-notepad`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.WindowsNotepad_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Remove Paint

🟠 Advanced · Strict level · takes effect at once

Removes the Paint app for all users and deprovisions it.

- **Why you might want it:** Paint is the default image editor and the mspaint.exe alias points to it; remove only if you use another editor. To keep Paint but drop its AI features, use the Paint policy keys instead.
- **Watch out for:** Default image editor; the mspaint.exe alias points to it.
- **Watch out for:** To keep Paint but disable its AI (Cocreator/Generative Fill/Image Creator/Generative Erase/Remove Background), set those Disable\* values under HKLM\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Policies\\Paint instead.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Paint"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-paint`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Paint_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Remove Snipping Tool

🟠 Advanced · Strict level · takes effect at once

Removes the Snipping Tool app for all users and deprovisions it.

- **Why you might want it:** Snipping Tool backs the screenshot and screen-recording shortcuts; remove only if you use another tool.
- **Watch out for:** Breaks PrtScn-to-Snipping-Tool, Win+Shift+S screenshots and built-in screen recording.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Snipping Tool"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-snipping-tool`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.ScreenSketch_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Sound Recorder

🟢 Safe · Balanced level · takes effect at once

Removes the Windows Sound Recorder app for all users and deprovisions it.

- **Why you might want it:** Sound Recorder is an optional recording app with no system dependency.
- **Watch out for:** No dependencies.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Windows Sound Recorder"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-sound-recorder`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.WindowsSoundRecorder_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Photos

🟠 Advanced · Strict level · takes effect at once

Removes the Microsoft Photos app for all users and deprovisions it.

- **Why you might want it:** Photos is the default image viewer for JPG/PNG/HEIC and more; Microsoft explicitly recommends against removing it. Install an alternative viewer first.
- **Watch out for:** Default image viewer for JPG/PNG/HEIC and more; Microsoft explicitly recommends against removing it - install an alternative viewer first (legacy Windows Photo Viewer is not registered on Windows 11).
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft Photos"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-photos`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Windows.Photos_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Windows Media Player

🟠 Advanced · Strict level · takes effect at once

Removes the Windows Media Player (Zune Music) app for all users and deprovisions it.

- **Why you might want it:** Media Player is the default music and video handler, especially after Films & TV is removed; remove only if you use another player.
- **Watch out for:** Default music and video handler (especially after Films & TV is removed).
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Windows Media Player"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-media-player`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.ZuneMusic_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Films & TV

🟢 Safe · Balanced level · takes effect at once

Removes the Films & TV (Movies & TV / Zune Video) app for all users and deprovisions it.

- **Why you might want it:** Films & TV has been dropped from new images and superseded by Media Player; video playback falls back to Media Player.
- **Watch out for:** Video playback default falls back to Media Player.
- **Watch out for:** Dropped from new images (2024/25) and not re-provisioned; Media Player supersedes it.
- **How to get it back:** Reinstall from the Microsoft Store (Media Player supersedes Films & TV).

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-movies-tv`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.ZuneVideo_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Xbox Title Callable UI

🟠 Advanced · Strict level · takes effect at once

Removes the Xbox Title Callable UI (TCUI) app for all users and deprovisions it.

- **Why you might want it:** TCUI provides Xbox Live sign-in flows and Store game-purchase dialogs and is reported to be needed by the Store, Photos and some games; remove only as part of a full Xbox opt-out.
- **Watch out for:** Reported to be needed by the Microsoft Store, Photos and some games; provides Xbox Live sign-in flows and Store game-purchase dialogs.
- **Watch out for:** Best removed together with the other Xbox components, and only if you do not use any Xbox/Game Pass features.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store; a feature update also restores it.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-xbox-tcui`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Xbox.TCUI_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Xbox Game Bar

🟠 Advanced · Strict level · takes effect at once

Removes the Xbox Game Bar (Xbox Gaming Overlay) app for all users and deprovisions it.

- **Why you might want it:** Game Bar backs Win+G, Game DVR capture and the controller bar; prefer disabling Game DVR over removal because removing it without neutralizing the ms-gamebar: protocol produces popups.
- **Watch out for:** Removes Win+G Game Bar, Game DVR capture and the controller bar; some games call the overlay.
- **Watch out for:** Removing it without neutralizing the ms-gamebar: protocol produces "ms-gamebar" popups - prefer disabling Game DVR over removal.
- **Watch out for:** May be re-provisioned by a feature update or the Store.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Xbox Game Bar"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-game-bar`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.XboxGamingOverlay_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Xbox Game Bar plugin (legacy)

🟢 Safe · Balanced level · takes effect at once · **Draft**

Removes the legacy Xbox Game Bar plugin (Xbox Game Overlay) for all users and deprovisions it.

- **Why you might want it:** The legacy Game Bar plugin is superseded by the Game Bar app and shares the same overlay/DVR dependencies.
- **Watch out for:** Legacy Game Bar plugin; same overlay/DVR dependencies as the Game Bar app.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store; a feature update also restores it.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-game-bar-plugin`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.XboxGameOverlay_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Xbox Identity Provider

🟠 Advanced · Strict level · takes effect at once

Removes the Xbox Identity Provider app for all users and deprovisions it.

- **Why you might want it:** The Xbox Identity Provider handles Xbox Live sign-in; removing it breaks a wide range of games and Store game purchases, so it is an opt-out only for non-gamers.
- **Watch out for:** Breaks Game Pass, the Xbox app, Minecraft, Forza, any Xbox Live-enabled game and Store game purchases.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store; a feature update also restores it.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-xbox-identity-provider`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.XboxIdentityProvider_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Xbox app

🟠 Advanced · Strict level · takes effect at once

Removes the Xbox app (Game Pass client) for all users and deprovisions it.

- **Why you might want it:** The Xbox app is the Game Pass PC client; removing it stops Game Pass installs but is otherwise optional.
- **Watch out for:** Game Pass PC game installs go through the Xbox app and Gaming Services.
- **Watch out for:** May be re-provisioned by a feature update or reinstalled from the Store.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Xbox"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-xbox-app`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.GamingApp_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Remove Gaming Services

🟠 Advanced · Strict level · takes effect at once

Removes the Gaming Services package for all users and deprovisions it.

- **Why you might want it:** Gaming Services underpins Game Pass installs and the Xbox app; the Store reinstalls it on demand when an Xbox feature next needs it.
- **Watch out for:** Required for Game Pass installs and the Xbox app.
- **Watch out for:** The Store reinstalls it on demand the next time an Xbox feature needs it.
- **How to get it back:** The Store reinstalls Gaming Services on demand the next time an Xbox feature needs it.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-gaming-services`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.GamingServices_8wekyb3d8bbwe`
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Phone Link

🟢 Safe · Strict level · takes effect at once

Removes the Phone Link (Your Phone) app for all users and deprovisions it.

- **Why you might want it:** Phone Link provides cross-device features (phone photos, mobile-device panel); it is safe to remove but opt-in because it loses those integrations.
- **Watch out for:** Removes cross-device features: phone photos in Snipping Tool/File Explorer and the Start "mobile device" panel (the Cross Device Experience Host also participates).
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Phone Link"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-phone-link`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.YourPhone_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Mixed Reality Portal

🟢 Safe · Basic level · takes effect at once

Removes the Mixed Reality Portal app for all users and deprovisions it.

- **Why you might want it:** Windows Mixed Reality has been removed from Windows, so the portal is dead weight on current builds.
- **Watch out for:** Only used by Windows Mixed Reality headsets, a feature that has itself been removed.
- **Watch out for:** Removed in 24H2 and not re-provisioned.
- **How to get it back:** Windows Mixed Reality was removed in 24H2; there is no supported reinstall path.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-mixed-reality-portal`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.MixedReality.Portal_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/removed-features>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Quick Assist

🟠 Advanced · Strict level · takes effect at once

Removes the Quick Assist remote-help app for all users and deprovisions it.

- **Why you might want it:** Quick Assist is used for remote help with family and helpdesk; many admins remove it for tech-support-scam prevention. Reinstall is via the Store (the old Feature-on-Demand no longer exists on Windows 11).
- **Watch out for:** Removes Quick Assist remote help (used with family and helpdesk); the older App.Support.QuickAssist Feature-on-Demand no longer exists on Windows 11, so reinstall is via the Store.
- **Watch out for:** Some admins remove it deliberately for tech-support-scam prevention.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Quick Assist"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-quick-assist`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `MicrosoftCorporationII.QuickAssist_8wekyb3d8bbwe`
- Source: <https://msendpointmgr.com/2025/10/29/how-to-remove-built-in-apps-for-windows-11-25h2/>
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove Remote Desktop (Store)

🟢 Safe · Balanced level · takes effect at once · **Draft**

Removes the Store Remote Desktop client for all users and deprovisions it.

- **Why you might want it:** The Store Remote Desktop client only matters if you use AVD/Windows 365/RDS; it is being replaced by the new Windows App.
- **Watch out for:** Only matters if you use Azure Virtual Desktop, Windows 365 or RDS; it is being replaced by the new "Windows App".
- **Watch out for:** Reinstallable from the Store.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Remote Desktop"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-remote-desktop`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.RemoteDesktop_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Family Safety

🟢 Safe · Balanced level · takes effect at once

Removes the Microsoft Family Safety app for all users and deprovisions it.

- **Why you might want it:** Family Safety manages child-account controls; keep it on devices with child accounts, otherwise it is optional.
- **Watch out for:** Removes Microsoft Family Safety features - keep on devices with child accounts.
- **Watch out for:** May be re-provisioned by a feature update.
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft Family Safety"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-family-safety`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `MicrosoftCorporationII.MicrosoftFamily_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Journal

🟢 Safe · Basic level · takes effect at once

Removes the Microsoft Journal (pen) app for all users and deprovisions it.

- **Why you might want it:** Journal is an optional pen/note app with no system dependency.
- **Watch out for:** No dependencies.
- **Watch out for:** Reinstallable from the Store (ships via OEM/Store).
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft Journal"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-journal`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.MicrosoftJournal_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Whiteboard

🟢 Safe · Basic level · takes effect at once · **Draft**

Removes the Microsoft Whiteboard app for all users and deprovisions it.

- **Why you might want it:** Whiteboard is an optional collaboration app with no system dependency.
- **Watch out for:** No dependencies.
- **Watch out for:** Reinstallable from the Store (ships via OEM/Store).
- **How to get it back:** Reinstall from the Microsoft Store, or \`winget install --source msstore "Microsoft Whiteboard"\`.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-whiteboard`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Whiteboard_8wekyb3d8bbwe`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Dev Home

🟢 Safe · Basic level · takes effect at once

Removes the Dev Home app for all users and deprovisions it.

- **Why you might want it:** Dev Home's retirement was announced and it was removed from the Store in 2025; its Dev Drive/WSL settings pages moved into Settings.
- **Watch out for:** Dev Drive and WSL settings pages have moved into Settings, so little is lost.
- **Watch out for:** Retirement announced and removed from the Store in 2025; not re-provisioned.
- **How to get it back:** Dev Home was removed from the Microsoft Store in 2025; there is no supported reinstall path.

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-dev-home`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.Windows.DevHome_8wekyb3d8bbwe`
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://learn.microsoft.com/en-us/windows/application-management/overview-windows-apps>

</details>

#### Remove Microsoft Solitaire Collection

🟢 Safe · Basic level · takes effect at once

Removes the Solitaire Collection app for all users and deprovisions it so new users do not get it.

- **Why you might want it:** Ad-supported game with no system dependencies; reinstall from the Store at any time.
- **How to get it back:** Microsoft Store: ms-windows-store://pdp/?productid=9WZDNCRFHWD2

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-solitaire-collection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.MicrosoftSolitaireCollection_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/windows/application-management/provisioned-apps-windows-client-os>
- Source: <https://learn.microsoft.com/powershell/module/dism/remove-appxprovisionedpackage>

</details>

#### Remove Feedback Hub

🟢 Safe · Basic level · takes effect at once

Removes the Feedback Hub app for all users and deprovisions it.

- **Why you might want it:** Only used to send feedback to Microsoft; nothing else depends on it.
- **How to get it back:** Microsoft Store: ms-windows-store://pdp/?productid=9NBLGGH4R32N

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-feedback-hub`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Microsoft.WindowsFeedbackHub_8wekyb3d8bbwe`
- Source: <https://learn.microsoft.com/windows/application-management/provisioned-apps-windows-client-os>

</details>

#### Remove Candy Crush Saga

🟢 Safe · Basic level · takes effect at once · **Draft**

Removes the Candy Crush Saga Store stub for all users and deprovisions it.

- **Why you might want it:** OEM and Content Delivery often pin this game; it has no system role. If the package is not installed the removal is already the desired state.
- **How to get it back:** Microsoft Store: search for Candy Crush Saga

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-candy-crush`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `king.com.CandyCrushSaga_kgqvnymyfvs32`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/windows/application-management/provisioned-apps-windows-client-os>

</details>

#### Remove Spotify stub

🟢 Safe · Balanced level · takes effect at once

Removes the Spotify Store stub for all users and deprovisions it.

- **Why you might want it:** OEM images often pin Spotify; it is not required by Windows. Reinstall from the Store if you use it.
- **Watch out for:** The Store Spotify stub is gone; a Win32 Spotify install is unaffected.
- **How to get it back:** Microsoft Store: search for Spotify

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-spotify`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `SpotifyAB.SpotifyMusic_zpdnekdrzrea0`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/windows/application-management/provisioned-apps-windows-client-os>

</details>

#### Remove TikTok stub

🟢 Safe · Basic level · takes effect at once

Removes the TikTok Store stub for all users and deprovisions it.

- **Why you might want it:** OEM and suggested-app delivery pin TikTok; Windows does not depend on it.
- **How to get it back:** Microsoft Store: search for TikTok

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-tiktok`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `BytedancePte.Ltd.TikTok_6yccndn6064se`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/windows/application-management/provisioned-apps-windows-client-os>

</details>

#### Remove Instagram stub

🟢 Safe · Basic level · takes effect at once

Removes the Instagram Store stub for all users and deprovisions it.

- **Why you might want it:** OEM and suggested-app delivery pin Instagram; Windows does not depend on it.
- **How to get it back:** Microsoft Store: search for Instagram

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-instagram`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Facebook.InstagramBeta_8xx8rvfyw5nnt`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/windows/application-management/provisioned-apps-windows-client-os>

</details>

#### Remove Disney+ stub

🟢 Safe · Balanced level · takes effect at once

Removes the Disney+ Store stub for all users and deprovisions it.

- **Why you might want it:** OEM images often pin Disney+; Windows does not depend on it.
- **How to get it back:** Microsoft Store: search for Disney+

<details><summary>Technical details</summary>

- Id: `debloat.apps.remove-disney-plus`
- Changes: the whole PC
- For: every supported Windows 11 PC
- App removal: `Disney.37853FC22B2CE_6rarf9sa4v8jt`
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/windows/application-management/provisioned-apps-windows-client-os>

</details>

### Optional Windows features

#### Disable Windows Recall

🟡 Caution · Balanced level · needs a restart of the PC

Disables the Recall optional feature so Windows stops taking and indexing periodic snapshots of the screen.

- **Why you might want it:** Recall continuously captures and indexes on-screen snapshots. Disabling the optional feature removes those bits and stops snapshotting. Present on Copilot+ PCs on 24H2+, and off by default on managed devices.
- **Watch out for:** Only applies to Copilot+ PCs on 24H2 or later, where Recall is present.
- **Watch out for:** Disabling the feature removes Recall; for a policy-level block (Paranoid) also apply privacy.recall.block-enablement.

<details><summary>Technical details</summary>

- Id: `debloat.features.disable-recall`
- Changes: the whole PC
- For: build 26100 or later
- Windows feature: `Recall` off
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove the Windows PowerShell 2.0 engine

🟡 Caution · Balanced level · needs a restart of the PC · **Draft**

Disables the Windows PowerShell 2.0 engine optional feature (root feature and engine sub-feature).

- **Why you might want it:** The PowerShell 2.0 engine is a well-known downgrade-attack surface: it bypasses modern logging and AMSI. Disabling it is a hardening win. Removed from 24H2 and disabled by default on recent clean installs.
- **Watch out for:** Scripts or tools that explicitly request the PowerShell 2.0 engine (-Version 2) stop working; almost nothing modern uses it.
- **Watch out for:** Already removed on 24H2 and disabled by default on recent clean installs.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-powershell-v2`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `MicrosoftWindowsPowerShellV2Root` off
- Windows feature: `MicrosoftWindowsPowerShellV2` off
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/removed-features>
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>

</details>

#### Remove the WMIC command-line tool

🟡 Caution · Balanced level · needs a restart of the PC

Removes the WMIC (Windows Management Instrumentation command-line) capability.

- **Why you might want it:** WMIC is a deprecated, frequently abused living-off-the-land binary. Removing the capability shrinks attack surface. Not preinstalled on 24H2; present on 22H2/23H2.
- **Watch out for:** Old scripts, installers or management tools that shell out to wmic.exe stop working; use PowerShell CIM cmdlets instead.
- **Watch out for:** Not preinstalled on 24H2; present on 22H2/23H2.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-wmic`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `WMIC~~~~` off
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>

</details>

#### Remove the VBScript engine

🟠 Advanced · Paranoid level · needs a restart of the PC

Removes the VBScript scripting engine capability.

- **Why you might want it:** The VBScript engine is a common malware and legacy-macro vector that Microsoft is deprecating. Removing it hardens the system but breaks legacy .vbs workflows. Preinstalled and on by default on 24H2.
- **Watch out for:** Removing breaks legacy .vbs scripts, some installers, older Office bridges and some OEM tools.
- **Watch out for:** Preinstalled and on by default on 24H2; Microsoft has scheduled it to become disabled by default.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-vbscript`
- Changes: the whole PC
- For: build 26100 or later
- Windows feature: `VBSCRIPT~~~~` off
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove WordPad

🟢 Safe · Basic level · needs a restart of the PC · **Draft**

Removes the WordPad rich-text editor capability.

- **Why you might want it:** WordPad is a rarely used, now-removed rich-text editor. Present as a Feature on Demand on 22H2/23H2; removed entirely in 24H2.
- **Watch out for:** Rich-text (.rtf) editing via WordPad is no longer available; use another editor.
- **Watch out for:** Already removed from Windows 11 24H2, so on that build this is a no-op.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-wordpad`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `Microsoft.Windows.WordPad~~~~` off
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/removed-features>

</details>

#### Remove Steps Recorder

🟡 Caution · Balanced level · needs a restart of the PC

Removes the Steps Recorder capability.

- **Why you might want it:** Steps Recorder is a deprecated support tool most users never open. Safe to remove; may still be present on current builds.
- **Watch out for:** Steps Recorder (psr.exe) is unavailable for capturing repro steps; it is deprecated by Microsoft.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-steps-recorder`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `App.StepsRecorder~~~~0.0.1.0` off
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Remove Internet Explorer 11

🟠 Advanced · Strict level · needs a restart of the PC · **Draft**

Removes the Internet Explorer 11 capability (the legacy IE engine used by Edge IE mode).

- **Why you might want it:** The Internet Explorer 11 capability provides the legacy IE engine used by Edge IE mode. Removing it hardens and declutters the system but breaks IE mode and some legacy apps, so it is opt-in at Strict.
- **Watch out for:** Removing the Internet Explorer 11 capability breaks Edge's IE mode and some legacy line-of-business apps that depend on the IE engine.
- **Watch out for:** Microsoft lists IE11 under preinstalled capabilities that should normally be kept.
- **Watch out for:** On Windows 11 25H2 (build 26200) Windows Update does not offer this capability back once it is removed (adding it fails with 0x8000FFFF), so a revert cannot restore it; it then needs Features on Demand installation media.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-internet-explorer`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `Browser.InternetExplorer~~~~0.0.11.0` off
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Remove legacy Windows Media Player

🟡 Caution · Balanced level · needs a restart of the PC

Turns off the legacy Windows Media Player optional feature, then removes its capability. Reverting adds the capability back first, which brings the feature back with it.

- **Why you might want it:** The legacy Windows Media Player is superseded by the modern Media Player app. Removing it declutters the system; preinstalled by default.
- **Watch out for:** Removing the legacy Windows Media Player also removes the Multimedia settings from advanced Power Options.
- **Watch out for:** The modern Media Player app is unaffected.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-media-player-legacy`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `WindowsMediaPlayer` off
- Windows feature: `Media.WindowsMediaPlayer~~~~0.0.12.0` off
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove the Math Recognizer

🟡 Caution · Balanced level · needs a restart of the PC

Removes the Math Recognizer (pen math input) capability.

- **Why you might want it:** The math input recognizer is only used for pen-based math entry. Removing it saves a small amount of space with no impact for most users. Preinstalled by default.
- **Watch out for:** The pen-based Math Input Panel / math recognition stops working; nothing else is affected.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-math-recognizer`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `MathRecognizer~~~~0.0.1.0` off
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove Windows Fax and Scan

🟢 Safe · Basic level · needs a restart of the PC

Removes the Windows Fax and Scan capability.

- **Why you might want it:** Windows Fax and Scan is a legacy tool most users never use. Not preinstalled after 22H2, so on current builds this simply ensures it is absent.
- **Watch out for:** Windows Fax and Scan is unavailable; scanning apps that rely on it stop working.
- **Watch out for:** Not preinstalled after 22H2, so on current builds this is usually a no-op.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-fax-scan`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `Print.Fax.Scan~~~~0.0.1.0` off
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove the XPS Viewer

🟢 Safe · Basic level · needs a restart of the PC

Removes the XPS Viewer capability.

- **Why you might want it:** The XPS Viewer opens the little-used .xps document format. Not preinstalled on current builds; this ensures it is absent.
- **Watch out for:** The XPS Viewer application is unavailable for opening .xps/.oxps files.
- **Watch out for:** Not preinstalled on current builds, so this is usually a no-op.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-xps-viewer`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `XPS.Viewer~~~~0.0.1.0` off
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove Microsoft XPS Document Writer (XPS Services)

🟡 Caution · Balanced level · needs a restart of the PC

Disables the Microsoft XPS Document Writer / XPS Services optional feature.

- **Why you might want it:** The XPS Document Writer prints to the little-used .xps format. Disabling the feature removes that virtual printer. Enabled by default.
- **Watch out for:** The Microsoft XPS Document Writer virtual printer is removed; apps that print to .xps/.oxps lose that target.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-xps-services`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `Printing-XPSServices-Features` off
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove PowerShell ISE

🟡 Caution · Strict level · needs a restart of the PC

Removes the Windows PowerShell ISE capability.

- **Why you might want it:** PowerShell ISE is a deprecated script editor superseded by VS Code. Removing it declutters the system; it is opt-in at Strict because some developers still use it. Preinstalled by default.
- **Watch out for:** Removes the PowerShell ISE script editor; developers who use it should skip this and use VS Code or the PowerShell extension instead.
- **Watch out for:** ISE is deprecated by Microsoft but still preinstalled.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-powershell-ise`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `Microsoft.Windows.PowerShell.ISE~~~~0.0.1.0` off
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Remove the Work Folders client

🟡 Caution · Balanced level · needs a restart of the PC

Disables the Work Folders client optional feature, used to sync files from an on-premises corporate file server.

- **Why you might want it:** Work Folders is an enterprise file-sync client that most home and small-business users never use; disabling it removes the capability and its background components. Reversible by re-enabling the feature.
- **Watch out for:** Machines that sync files from a corporate Work Folders server lose that sync until the feature is re-enabled.

<details><summary>Technical details</summary>

- Id: `debloat.features.remove-work-folders-client`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `WorkFolders-Client` off
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>

#### Disable the Internet Printing (IPP) client

🟠 Advanced · Paranoid level · needs a restart of the PC

Disables the Internet Printing Client optional feature, which prints to printers over HTTP/IPP.

- **Why you might want it:** Internet Printing over HTTP is rarely used on home networks and adds attack surface; disabling it removes the capability. Reversible by re-enabling the feature.
- **Watch out for:** Printing to IPP / Internet printers (including some network printers that only speak IPP) stops working until the feature is re-enabled.

<details><summary>Technical details</summary>

- Id: `debloat.features.disable-internet-printing-client`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `Printing-Foundation-InternetPrinting-Client` off
- Source: <https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/features-on-demand-non-language-fod>

</details>
<!-- settings:end -->
