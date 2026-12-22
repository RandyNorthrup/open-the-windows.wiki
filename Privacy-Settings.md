# Privacy Settings

What Windows collects, suggests and shares: ads, diagnostic data, AI features, app permissions,
search, sync and Microsoft Edge.

![The Privacy page with the settings grouped by topic](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/privacy.png)

**When to use it:** when you want fewer ads and suggestions, or want to send less data to Microsoft.

**Where to start:** level *Balanced*. Go to *Strict* only after reading what each setting costs you.
App permissions deserve a careful look: turning off the camera or microphone for all apps also stops
video calls.

**Command line:** `otw catalog list --category Privacy` lists these settings, and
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
| [AI, Copilot and Recall](#ai-copilot-and-recall) | 13 |
| [Ads, tips and suggestions](#ads-tips-and-suggestions) | 25 |
| [Diagnostic data and feedback](#diagnostic-data-and-feedback) | 25 |
| [App permissions](#app-permissions) | 14 |
| [Search and activity history](#search-and-activity-history) | 8 |
| [Typing, speech and handwriting](#typing-speech-and-handwriting) | 11 |
| [Account and cloud sync](#account-and-cloud-sync) | 8 |
| [Microsoft Edge](#microsoft-edge) | 11 |

### AI, Copilot and Recall

#### Block Windows Recall from being enabled

🟡 Caution · Paranoid level · needs a restart of the PC

Sets AllowRecallEnablement=0 so the Recall optional component is unavailable, its bits are removed, and any saved snapshots are deleted. Stronger than turning off snapshot saving alone.

- **Why you might want it:** DisableAIDataAnalysis stops snapshot saving but leaves Recall available for a user to turn back on. Microsoft's Allow Recall to be enabled policy, when disabled, removes the feature and deletes snapshots. Complements the optional-feature removal. The policy value is absent by default (Recall stays available on unmanaged Copilot+ PCs).
- **Watch out for:** Recall cannot be turned on by the user; existing snapshots are deleted; a reboot is required for removal of the optional component.

<details><summary>Technical details</summary>

- Id: `privacy.recall.block-enablement`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI`, `AllowRecallEnablement` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-recall>

</details>

#### Disable the Settings agentic search experience

🟢 Safe · Strict level · takes effect at once · **Draft**

Applies DisableSettingsAgent so Settings search stays on static and semantic index results and does not call an AI model for natural-language suggestions.

- **Why you might want it:** Windows 11 25H2 added an agentic Settings search experience that uses an on-device AI model. This policy turns that path off. Documented for Enterprise and Education; the policy value is absent by default.
- **Watch out for:** Natural-language AI suggestions in Settings search are unavailable; ordinary Settings search still works.

<details><summary>Technical details</summary>

- Id: `privacy.ai.disable-settings-agent`
- Changes: the whole PC
- For: Enterprise, Education; build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI`, `DisableSettingsAgent` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>

</details>

#### Deny apps access to Windows AI models

🟡 Caution · Strict level · takes effect at once

Force-denies packaged Windows apps access to on-device text and image generation models through the App Privacy LetAppsAccessSystemAIModels policy.

- **Why you might want it:** Inbox and Store apps can call Windows system AI models (Cocreator, Image Creator, and similar) even when the user never opens Copilot. Force Deny is the same App Privacy pattern as camera and microphone. The policy value is absent by default (user choice).
- **Watch out for:** Store and inbox apps cannot use Windows text/image generation APIs; Paint Cocreator, Photos generative features and similar buttons that depend on those models stop working.

<details><summary>Technical details</summary>

- Id: `privacy.ai.deny-system-ai-models`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessSystemAIModels` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>
- Source: <https://www.elevenforum.com/t/enable-or-disable-text-and-image-generation-for-apps-in-windows-11.26022/>

</details>

#### Hide AI Actions in File Explorer

🟢 Safe · Balanced level · needs File Explorer restarted

Sets the Explorer HideAIActionsMenu preference so the AI Actions section is omitted from the File Explorer context menu.

- **Why you might want it:** Windows 11 25H2 added an AI Actions flyout on right-click (Paint, Photos, Microsoft 365 Copilot). The supported Settings path is Apps > Actions; this preference hides the parent menu. Absent by default. Complements turning individual App Actions off.
- **Watch out for:** The AI Actions section no longer appears on the File Explorer right-click menu. Individual App Actions in Settings > Apps > Actions are unchanged.

<details><summary>Technical details</summary>

- Id: `privacy.ai.hide-explorer-actions`
- Changes: the whole PC
- For: build 26100 or later
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer`, `HideAIActionsMenu` = `1` (Dword)
- Source: <https://www.windowscentral.com/microsoft/windows-11/how-to-manage-ai-actions-in-file-explorer-on-windows-11/>
- Source: <https://www.askvg.com/how-to-enable-or-disable-ai-actions-in-file-explorer-context-menu-in-windows-11/>

</details>

#### Keep agent workspaces turned off

🟡 Caution · Paranoid level · takes effect at once · **Draft**

Sets DisableAgentWorkspaces to Force Disable so Windows will not create the experimental agent account and isolated agent desktop used by Copilot Actions.

- **Why you might want it:** Experimental agentic features are off by default; this policy keeps them off so an administrator or a later Windows build cannot silently enable agent workspaces. Documented for Enterprise and Education and still preview on some builds. The policy value is absent by default (user in control).
- **Watch out for:** Copilot Actions and other features that require an agent workspace cannot run. The experimental agentic-features toggle in Settings cannot enable them.

<details><summary>Technical details</summary>

- Id: `privacy.ai.disable-agent-workspaces`
- Changes: the whole PC
- For: Enterprise, Education; build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI`, `DisableAgentWorkspaces` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://support.microsoft.com/en-us/windows/ai/ai-features/experimental-agentic-features>

</details>

#### Uninstall unused Microsoft Copilot via policy

🟢 Safe · Balanced level · takes effect at once

Enables the RemoveMicrosoftCopilotApp policy so Windows uninstalls the consumer Copilot app when it was not user-installed and has not been launched in 28 days. Users can still reinstall it from the Store.

- **Why you might want it:** Appx removal takes Copilot off immediately but the Store can offer it again. This is Microsoft's supported uninstall policy (24H2+). It does not cover a Copilot the user installed themselves. Complements debloat.apps.remove-copilot. The policy value is absent by default.
- **Watch out for:** Copilot is uninstalled only when both Copilot packages are present, the app was not installed by the user, and it has not been launched in the last 28 days. The user can reinstall it from the Store.

<details><summary>Technical details</summary>

- Id: `privacy.ai.remove-copilot-app-policy`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI`, `RemoveMicrosoftCopilotApp` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-windows-copilot>

</details>

#### Disable Windows Recall

🟢 Safe · Basic level · takes effect at once

Sets the WindowsAI policy that disables Recall snapshots (Copilot+ PCs) so no screen history is captured or analyzed.

- **Why you might want it:** Recall stores continuous screenshots of activity; even encrypted, it is an unwanted data store for privacy-focused and managed devices. The policy is harmless on devices without Recall.
- **Watch out for:** Recall and its timeline are unavailable.

<details><summary>Technical details</summary>

- Id: `privacy.recall.disable`
- Changes: the whole PC
- For: build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI`, `DisableAIDataAnalysis` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://learn.microsoft.com/windows/client-management/manage-recall>

</details>

#### Turn off Windows Copilot (legacy policy)

🟢 Safe · Balanced level · takes effect at once

Applies the per-user TurnOffWindowsCopilot policy that disabled the 2023 Copilot sidebar.

- **Why you might want it:** Stops the legacy Copilot pane from appearing. Microsoft has deprecated this policy: the new Microsoft Copilot app is a separate package, so on 24H2 and later it is largely a no-op but remains harmless. The policy value is absent by default.
- **Watch out for:** Deprecated control for the 2023 Copilot sidebar; on Windows 11 24H2 and later, where Copilot is a separate app, it has little or no effect.

<details><summary>Technical details</summary>

- Id: `privacy.ai.disable-copilot`
- Changes: the signed-in user's own settings
- For: Pro, Enterprise, Education; build 22621 or later
- Registry: `HKCU\Software\Policies\Microsoft\Windows\WindowsCopilot`, `TurnOffWindowsCopilot` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-windows-copilot>

</details>

#### Hide the Copilot taskbar button

🟢 Safe · Basic level · needs File Explorer restarted

Hides the Copilot button on the taskbar (Windows 11 22H2/23H2).

- **Why you might want it:** Removes the taskbar entry point for Copilot. Cosmetic; on newer builds the button was already removed, so the setting is a harmless no-op there.
- **Watch out for:** Applies to the 22H2/23H2 taskbar Copilot button; on newer builds, where the button was removed, it has no effect.

<details><summary>Technical details</summary>

- Id: `privacy.ai.hide-copilot-button`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `ShowCopilotButton` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-windows-copilot>

</details>

#### Disable Click to Do

🟡 Caution · Balanced level · takes effect at once

Applies the DisableClickToDo policy that turns off Click to Do screen OCR and entity extraction (Win+Q / Win+click).

- **Why you might want it:** Click to Do runs on-device AI over whatever is on screen to extract text and entities; disabling it removes those entry points. Only meaningful on Copilot+ PCs. The policy value is absent by default.
- **Watch out for:** Click to Do entry points in the Snipping Tool and Start are removed. Does not affect Click to Do surfaced inside Recall.

<details><summary>Technical details</summary>

- Id: `privacy.ai.disable-click-to-do`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsAI`, `DisableClickToDo` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-click-to-do>

</details>

#### Disable Paint AI features

🟢 Safe · Balanced level · takes effect at once

Applies the Paint policies that hide Cocreator, Generative fill and Image Creator.

- **Why you might want it:** These Paint features send prompts and images to Microsoft's generative-AI service; the policies hide the buttons. Ordinary Paint editing is unaffected. The policy values are absent by default.
- **Watch out for:** The Cocreator, Generative fill and Image Creator buttons are hidden in Paint.

<details><summary>Technical details</summary>

- Id: `privacy.ai.disable-paint-ai`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22621 or later
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Paint`, `DisableCocreator` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Paint`, `DisableGenerativeFill` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Paint`, `DisableImageCreator` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Disable Notepad AI features

🟢 Safe · Balanced level · takes effect at once

Applies the Notepad DisableAIFeatures policy that hides the Rewrite and Summarize features (which call Copilot).

- **Why you might want it:** Notepad's Rewrite/Summarize send text to Copilot; the policy removes the AI menu. Plain text editing is unaffected. The policy value is absent by default.
- **Watch out for:** Notepad's AI (Rewrite/Summarize) menu is hidden.
- **Watch out for:** This registry value is not documented by Microsoft; it ships with the Notepad Store app's ADMX and is community-verified (Win11Debloat).

<details><summary>Technical details</summary>

- Id: `privacy.ai.disable-notepad-ai`
- Changes: the whole PC
- For: build 22000 or later
- Registry: `HKLM\SOFTWARE\Policies\WindowsNotepad`, `DisableAIFeatures` = `1` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Remap the Copilot key away from Copilot

🟢 Safe · Balanced level · takes effect at once

Sets the Copilot hardware key (or Win+C) to launch a chosen app instead of Copilot; the example value targets Microsoft 365 (Office).

- **Why you might want it:** Pressing the Copilot key otherwise opens Copilot and can send context to the cloud; remapping points it at a local or chosen app. Change the AUMID to your preferred app. The policy value is absent by default.
- **Watch out for:** The Copilot key (or Win+C) opens the specified app instead of Copilot. The example value targets Microsoft 365 (Office); if that app is not installed the key does nothing until you set an installed app's AUMID.

<details><summary>Technical details</summary>

- Id: `privacy.ai.remap-copilot-key`
- Changes: the signed-in user's own settings
- For: Pro, Enterprise, Education; build 22621 or later
- Registry: `HKCU\Software\Policies\Microsoft\Windows\CopilotKey`, `SetCopilotHardwareKey` = `Microsoft.MicrosoftOfficeHub_8wekyb3d8bbwe!Microsoft.MicrosoftOfficeHub` (Sz)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsai>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/manage-windows-copilot>

</details>

### Ads, tips and suggestions

#### Stop websites from reading your language list

🟢 Safe · Basic level · takes effect at once

Sets the Accept-Language opt-out so Windows no longer offers your full language-preference list to websites.

- **Why you might want it:** The language list is a browser-fingerprinting signal; a single preferred language is still sent, so sites keep working.
- **Watch out for:** Some sites may initially guess the wrong language until you select one.

<details><summary>Technical details</summary>

- Id: `privacy.ads.disable-language-list`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Control Panel\International\User Profile`, `HttpAcceptLanguageOptOut` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Turn off app-launch tracking for Start and search

🟢 Safe · Basic level · takes effect at once

Stops Windows from tracking which apps you launch to rank Start menu and search results.

- **Why you might want it:** The data stays local, but the ranking signal is pure convenience; disabling it removes an on-device activity log with no functional loss.
- **Watch out for:** Start's 'Most used' apps list stops updating.

<details><summary>Technical details</summary>

- Id: `privacy.ads.disable-app-launch-tracking`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `Start_TrackProgs` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Turn off recent items and jump-list tracking

🟡 Caution · Balanced level · takes effect at once

Stops Windows from recording recently opened documents that feed jump lists and Start's Recommended area.

- **Why you might want it:** Recency tracking is a local usage log; turning it off trades the recent-files convenience for less on-device history.
- **Watch out for:** Jump lists and recently opened files disappear from Start and the taskbar.

<details><summary>Technical details</summary>

- Id: `privacy.ads.disable-recent-items-tracking`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `Start_TrackDocs` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-start>

</details>

#### Turn off Microsoft account notifications in Start

🟢 Safe · Basic level · takes effect at once

Disables the account-related reminders (sign-in, backup and subscription prompts) shown above the Start menu user tile.

- **Why you might want it:** These prompts advertise Microsoft account and subscription features; disabling them does not change how the account works.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Sophia / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-account-notifications`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `Start_AccountNotifications` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SystemSettings\AccountNotifications`, `EnableAccountNotifications` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Turn off 'Suggested' promotional notifications

🟢 Safe · Basic level · takes effect at once

Disables the 'Suggested' toast notifications and Windows Backup reminders that promote Microsoft services.

- **Why you might want it:** These toasts are advertisements for Microsoft features rather than system alerts; other notifications are unaffected.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Sophia / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-suggested-notifications`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Notifications\Settings\Windows.SystemToast.Suggested`, `Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Notifications\Settings\Windows.SystemToast.BackupReminder`, `Enabled` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Hide sync-provider ads in File Explorer

🟢 Safe · Basic level · needs File Explorer restarted

Turns off the 'sync provider notifications' that show OneDrive and Microsoft 365 promotions inside File Explorer.

- **Why you might want it:** These banners advertise OneDrive; hiding them does not affect OneDrive itself.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Sophia / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-file-explorer-ads`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `ShowSyncProviderNotifications` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Turn off mobile-device (Phone Link) suggestions

🟢 Safe · Basic level · takes effect at once

Disables the 'Show me suggestions for using my mobile device with Windows' prompts.

- **Why you might want it:** A purely promotional nudge toward Phone Link; Phone Link itself still works if you open it.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Sophia / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-phone-link-suggestions`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Mobility`, `OptedIn` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Turn off 'finish setting up this device' suggestions

🟢 Safe · Basic level · takes effect at once

Disables the post-update 'get even more out of Windows' and 'finish setting up this device' (SCOOBE) prompts.

- **Why you might want it:** These full-screen prompts push Microsoft account, OneDrive and Edge; skipping them changes nothing you have already set up.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Sophia / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-finish-setup-suggestions`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\UserProfileEngagement`, `ScoobeSystemSettingEnabled` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Stop the Settings app from fetching online tips

🟡 Caution · Balanced level · takes effect at once

Applies the policy that stops the Settings app from downloading online help tips from Microsoft.

- **Why you might want it:** Removes a connection to Microsoft content services from the Settings app; local settings are unaffected.
- **Watch out for:** The Settings app no longer shows inline online help content.

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-settings-online-tips`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer`, `AllowOnlineTips` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-settings>

</details>

#### Turn off the Windows welcome experience after updates

🟢 Safe · Basic level · takes effect at once

Disables the 'Windows welcome experience' screens shown after updates and occasionally at sign-in to highlight new features.

- **Why you might want it:** These screens are feature marketing highlights; disabling them does not affect updates themselves.

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-welcome-experience`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SubscribedContent-310093Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Turn off account-state upsell content

🟡 Caution · Balanced level · takes effect at once · **Draft**

Applies the Cloud Content policy that removes Microsoft account and Microsoft 365 upsell content from Settings and other surfaces.

- **Why you might want it:** Removes subscription upsell prompts; the content-delivery manager honors this policy only on Enterprise and Education editions.
- **Watch out for:** Documented for Enterprise and Education editions; ignored by the content-delivery manager on Home and Pro.

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-account-state-content`
- Changes: the whole PC
- For: Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent`, `DisableConsumerAccountStateContent` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Hide notification content on the lock screen

🟡 Caution · Balanced level · takes effect at once

Applies the policy that stops app toast notifications from appearing on the lock screen.

- **Why you might want it:** Notification text on the lock screen is visible to anyone near the device; hiding it is a shoulder-surfing safeguard. Notifications still appear once you sign in.
- **Watch out for:** Notifications are hidden on the lock screen and appear only after you sign in.

<details><summary>Technical details</summary>

- Id: `privacy.nags.disable-lock-screen-toasts`
- Changes: the signed-in user's own settings
- For: Pro, Enterprise, Education
- Registry: `HKCU\Software\Policies\Microsoft\Windows\CurrentVersion\PushNotifications`, `NoToastApplicationNotificationOnLockScreen` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-wpn>

</details>

#### Turn off Microsoft consumer experiences

🟡 Caution · Balanced level · takes effect at once · **Draft**

Applies the Cloud Content policy that stops Start suggestions, promoted app installs (such as Candy Crush) and membership notifications.

- **Why you might want it:** Prevents automatic installation and promotion of consumer apps; the policy takes effect only on Enterprise and Education editions.
- **Watch out for:** Documented for Enterprise and Education editions; ignored by the content-delivery manager on Home and Pro.

<details><summary>Technical details</summary>

- Id: `privacy.content.disable-consumer-features`
- Changes: the whole PC
- For: Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent`, `DisableWindowsConsumerFeatures` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off cloud-optimized content

🟡 Caution · Balanced level · takes effect at once · **Draft**

Applies the policy that stops Windows from fetching server-driven 'cloud optimized' content and falls back to local content.

- **Why you might want it:** Removes another server-driven suggestion channel; effective on Enterprise and Education editions.
- **Watch out for:** Documented for Enterprise and Education editions; Microsoft notes it is most effective when applied within 15 minutes of installation or in the image.

<details><summary>Technical details</summary>

- Id: `privacy.content.disable-cloud-optimized-content`
- Changes: the whole PC
- For: Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\CloudContent`, `DisableCloudOptimizedContent` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off Windows tips and suggestions

🟢 Safe · Basic level · takes effect at once

Disables the 'Get tips and suggestions when using Windows' notifications and the soft-landing tip pages.

- **Why you might want it:** These tips are promotional and interruptive; nothing depends on them.

<details><summary>Technical details</summary>

- Id: `privacy.content.disable-tips`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SubscribedContent-338389Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SoftLandingEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Turn off suggested content in the Settings app

🟢 Safe · Basic level · takes effect at once

Disables the promoted 'suggested content' banners shown across the Settings app.

- **Why you might want it:** These banners advertise Microsoft features inside Settings; hiding them does not change any setting.

<details><summary>Technical details</summary>

- Id: `privacy.content.disable-settings-suggestions`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SubscribedContent-338393Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SubscribedContent-353694Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SubscribedContent-353696Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Remove the Recommended section from Start

🟡 Caution · Balanced level · needs File Explorer restarted

Applies the policy that hides the entire 'Recommended' area of the Start menu, including personalized website suggestions.

- **Why you might want it:** The Recommended area surfaces suggested and recent content; removing it is a bigger change because it also hides your recent files.
- **Watch out for:** Recently opened files and recently added apps also disappear from Start.

<details><summary>Technical details</summary>

- Id: `privacy.content.hide-start-recommended-section`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22621 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Explorer`, `HideRecommendedSection` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Explorer`, `HideRecommendedPersonalizedSites` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-start>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Turn off all Windows Spotlight features

🟡 Caution · Balanced level · takes effect at once · **Draft**

Applies the user policy that turns off every Windows Spotlight feature, including lock-screen images, tips and suggestions.

- **Why you might want it:** A single master switch for Spotlight; effective on Enterprise and Education editions, where the lock screen falls back to a static picture.
- **Watch out for:** The lock screen shows a static picture and Spotlight tips stop.
- **Watch out for:** Documented for Enterprise and Education editions.

<details><summary>Technical details</summary>

- Id: `privacy.spotlight.disable-all-features`
- Changes: the signed-in user's own settings
- For: Enterprise, Education
- Registry: `HKCU\Software\Policies\Microsoft\Windows\CloudContent`, `DisableWindowsSpotlightFeatures` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off Windows Spotlight on the lock screen (policy)

🟡 Caution · Balanced level · takes effect at once · **Draft**

Applies the Cloud Content policy that disables Windows Spotlight specifically on the lock screen.

- **Why you might want it:** Targets the lock-screen Spotlight images and overlay; effective on Enterprise and Education editions.
- **Watch out for:** The lock screen shows a static picture instead of rotating Spotlight images.
- **Watch out for:** Documented for Enterprise and Education editions.

<details><summary>Technical details</summary>

- Id: `privacy.spotlight.disable-lock-screen-policy`
- Changes: the signed-in user's own settings
- For: Enterprise, Education
- Registry: `HKCU\Software\Policies\Microsoft\Windows\CloudContent`, `ConfigureWindowsSpotlight` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off the Spotlight desktop background collection

🟡 Caution · Balanced level · takes effect at once · **Draft**

Applies the policy that removes the 'Windows spotlight' desktop-background option (daily Bing images and 'Learn about this picture').

- **Why you might want it:** Stops daily server-supplied desktop wallpapers and the associated desktop icon.
- **Watch out for:** The 'Windows spotlight' desktop-background option is removed.
- **Watch out for:** Documented for Enterprise and Education editions; community tools also apply it on Home and Pro, where the effect is not Microsoft-verified.

<details><summary>Technical details</summary>

- Id: `privacy.spotlight.disable-desktop-collection`
- Changes: the signed-in user's own settings
- For: Enterprise, Education; build 22621 or later
- Registry: `HKCU\Software\Policies\Microsoft\Windows\CloudContent`, `DisableSpotlightCollectionOnDesktop` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Block third-party content in Windows Spotlight

🟡 Caution · Balanced level · takes effect at once

Applies the policy that stops Windows Spotlight from suggesting third-party (non-Microsoft) content.

- **Why you might want it:** Removes promoted third-party suggestions from Spotlight; effective on Pro and above.
- **Watch out for:** Lock screen and Spotlight stop showing Microsoft partner/third-party promotional suggestions; Windows Spotlight images from Microsoft still rotate unless the master Spotlight toggle is also applied.

<details><summary>Technical details</summary>

- Id: `privacy.spotlight.disable-third-party-suggestions`
- Changes: the signed-in user's own settings
- For: Pro, Enterprise, Education
- Registry: `HKCU\Software\Policies\Microsoft\Windows\CloudContent`, `DisableThirdPartySuggestions` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off lock-screen fun facts and tips

🟢 Safe · Basic level · takes effect at once

Turns off the 'fun facts, tips and tricks' overlay text shown on the Windows Spotlight lock screen.

- **Why you might want it:** Removes the promotional overlay text while leaving the rotating images available; this is the all-edition preference.

<details><summary>Technical details</summary>

- Id: `privacy.spotlight.disable-lock-screen-tips`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `RotatingLockScreenOverlayEnabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `SubscribedContent-338387Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Turn off rotating Spotlight images on the lock screen

🟡 Caution · Balanced level · takes effect at once

Turns off the rotating Windows Spotlight images on the lock screen so it shows a single static picture.

- **Why you might want it:** Spotlight images are downloaded from Microsoft; a static picture avoids that. This is the all-edition preference.
- **Watch out for:** The lock screen shows a single static picture instead of rotating Spotlight images.

<details><summary>Technical details</summary>

- Id: `privacy.spotlight.disable-lock-screen-spotlight`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\ContentDeliveryManager`, `RotatingLockScreenEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Disable the advertising ID

🟢 Safe · Basic level · takes effect at once

Turns off the per-user advertising identifier that apps use to show personalized ads.

- **Why you might want it:** Apps can still show ads; they just cannot correlate them across apps through the ID. No functional loss.

<details><summary>Technical details</summary>

- Id: `privacy.advertising-id.disable`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\AdvertisingInfo`, `Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Turn off tailored experiences

🟢 Safe · Basic level · takes effect at once

Stops Microsoft from using diagnostic data to personalize tips, ads and recommendations for this user.

- **Why you might want it:** Pure marketing personalization; nothing depends on it.

<details><summary>Technical details</summary>

- Id: `privacy.tailored-experiences.disable`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Privacy`, `TailoredExperiencesWithDiagnosticDataEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-experience>
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

### Diagnostic data and feedback

#### Limit diagnostic data to Required

🟢 Safe · Basic level · takes effect at once

Sets the diagnostic data policy to Required (formerly Basic) so Windows sends only the data needed to keep the device secure and up to date, instead of Optional data (app usage, browsing, inking and typing).

- **Why you might want it:** Required is the lowest level honored on Home and Pro; 'Diagnostic data off' (0) is only honored on Enterprise, Education and IoT. Windows Update, Defender and Store keep working at Required.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostic-data.required-only`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `AllowTelemetry` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/privacy/configure-windows-diagnostic-data-in-your-organization>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-system>

</details>

#### Do not upload diagnostic logs and memory dumps

🟢 Safe · Basic level · takes effect at once

Prevents Windows from uploading additional diagnostic logs and crash memory dumps as part of diagnostic data.

- **Why you might want it:** Logs and dumps can contain file names, paths and memory contents; they are not needed for updates or security.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostic-data.limit-log-collection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `LimitDiagnosticLogCollection` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `LimitDumpCollection` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-system>

</details>

#### Turn off feedback requests

🟢 Safe · Basic level · takes effect at once

Stops Windows from asking for feedback (the Feedback Hub prompts) and disables the feedback notification policy.

- **Why you might want it:** Feedback prompts are interruptions that upload usage context; nothing depends on them.

<details><summary>Technical details</summary>

- Id: `privacy.feedback.disable-notifications`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `DoNotShowFeedbackNotifications` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-experience>

</details>

#### Disable the ProgramDataUpdater scheduled task

🟢 Safe · Balanced level · takes effect at once · **Draft**

Disables the Application Experience task that collects program telemetry for the Customer Experience Improvement Program (CEIP).

- **Why you might want it:** The task only gathers program inventory when CEIP is enabled and has no effect otherwise; disabling it stops that collection at the Balanced level.
- **Watch out for:** No effect while CEIP is disabled; feature updates may re-enable the task.

<details><summary>Technical details</summary>

- Id: `privacy.task.program-data-updater`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Application Experience\ProgramDataUpdater` off
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Disable Customer Experience Improvement Program tasks

🟢 Safe · Basic level · takes effect at once

Disables the CEIP Consolidator and UsbCeip scheduled tasks that collect and upload Customer Experience Improvement Program data.

- **Why you might want it:** These tasks are dormant when CEIP is disabled (CEIPEnable=0); disabling them provides a belt-and-braces stop with no functional loss.
- **Watch out for:** These tasks are already dormant when CEIP is off; feature updates may re-enable them.

<details><summary>Technical details</summary>

- Id: `privacy.task.ceip`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Customer Experience Improvement Program\Consolidator` off
- Scheduled task: `\Microsoft\Windows\Customer Experience Improvement Program\UsbCeip` off
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Disable the Autochk Proxy scheduled task

🟢 Safe · Basic level · takes effect at once

Disables the Autochk\\Proxy task that uploads autochk SQM data for Customer Experience Improvement Program participants.

- **Why you might want it:** The task only uploads SQM data for CEIP participants and is a no-op when CEIP is off; disabling it removes the upload path at the Basic level.
- **Watch out for:** No effect while CEIP is disabled; feature updates may re-enable the task.

<details><summary>Technical details</summary>

- Id: `privacy.task.autochk-proxy`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Autochk\Proxy` off
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Disable Feedback Hub SIUF scheduled tasks

🟢 Safe · Balanced level · takes effect at once

Disables the Feedback\\Siuf DmClient and DmClientOnScenarioDownload tasks that drive Feedback Hub telemetry and diagnostic-scenario downloads.

- **Why you might want it:** These tasks upload feedback scenario data and fetch diagnostic-scenario definitions; disabling them stops that traffic. Re-enable them if you want to file feedback through the Feedback Hub.
- **Watch out for:** Feedback Hub scenario downloads stop; re-enable if you want to submit feedback. Feature updates may re-enable the tasks.

<details><summary>Technical details</summary>

- Id: `privacy.task.feedback-siuf`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Feedback\Siuf\DmClient` off
- Scheduled task: `\Microsoft\Windows\Feedback\Siuf\DmClientOnScenarioDownload` off
- Source: <https://github.com/undergroundwires/privacy.sexy>
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Disable the Windows Error Reporting upload task

🟡 Caution · Strict level · takes effect at once

Disables the Windows Error Reporting\\QueueReporting task that uploads queued Windows Error Reporting reports to Microsoft.

- **Why you might want it:** Queued WER reports can contain file paths and memory contents. Disabling the upload task pairs with turning Windows Error Reporting off and is offered at the Strict level.
- **Watch out for:** Queued Windows Error Reporting reports are no longer uploaded; pair with turning WER off. Feature updates may re-enable the task.

<details><summary>Technical details</summary>

- Id: `privacy.task.wer-queue-reporting`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Windows Error Reporting\QueueReporting` off
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Disable the Device Census scheduled tasks

🟡 Caution · Strict level · takes effect at once

Disables the Device Information\\Device and Device User tasks that run DeviceCensus.exe to build the device census sent to Microsoft.

- **Why you might want it:** DeviceCensus collects hardware and configuration inventory for diagnostics. Offered only at the Strict level for unmanaged devices, because Windows Update for Business reporting depends on it.
- **Watch out for:** Windows Update for Business update reporting relies on DeviceCensus; leave these enabled on managed devices. Feature updates may re-enable the tasks.

<details><summary>Technical details</summary>

- Id: `privacy.task.device-census`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Device Information\Device` off
- Scheduled task: `\Microsoft\Windows\Device Information\Device User` off
- Source: <https://learn.microsoft.com/en-us/windows/deployment/update/wufb-reports-prerequisites>
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Never auto-submit file samples to Defender cloud

🟠 Advanced · Paranoid level · takes effect at once

Sets Microsoft Defender's automatic sample submission to 'Never send' through policy, so suspicious files are never uploaded for analysis. Cloud lookups (MAPS) stay on, but Block at First Sight, which needs sample submission, stops working.

- **Why you might want it:** Automatic sample submission can upload copies of files, which may contain personal data, to Microsoft. Turning it off is a real privacy gain but also a real protection loss: Microsoft documents that Block at First Sight requires sample submission to be enabled, so brand-new malware is no longer blocked within seconds of first being seen. That is why this is a Paranoid, Advanced-risk choice rather than a default.
- **Watch out for:** Block at First Sight is disabled: a never-seen-before malicious file is no longer held and analyzed in the cloud before it can run.
- **Watch out for:** Windows Security shows a warning that automatic sample submission is off.
- **Watch out for:** Overrides 'Send safe samples automatically' (security.defender.submit-samples-safe); the two are mutually exclusive.

<details><summary>Technical details</summary>

- Id: `privacy.defender.never-submit-samples`
- Changes: the whole PC
- For: build 22000 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Spynet`, `SubmitSamplesConsent` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-defender>
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/cloud-protection-microsoft-defender-antivirus>
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/configure-block-at-first-sight-microsoft-defender-antivirus>

</details>

#### Disable the DiagTrack ETW autologgers

🟠 Advanced · Paranoid level · needs a restart of the PC

Sets the Start value of the AutoLogger-Diagtrack-Listener and SQMLogger ETW autologger sessions to 0 so the DiagTrack and CEIP kernel trace sessions do not start at boot.

- **Why you might want it:** Removes the low-level trace sessions that feed diagnostic and CEIP telemetry. Redundant once diagnostic data is Required and CEIP is off; the writes are unsupported and may be reset by cumulative updates.
- **Watch out for:** Redundant once diagnostic data is Required and CEIP is off.
- **Watch out for:** Unsupported; cumulative updates may reset the autologger start values.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Sophia / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.disable-autologgers`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger\AutoLogger-Diagtrack-Listener`, `Start` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\WMI\Autologger\SQMLogger`, `Start` = `0` (Dword)
- Source: <https://github.com/undergroundwires/privacy.sexy>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Suppress diagnostic data setting change notifications

🟢 Safe · Balanced level · takes effect at once

Sets the policy that stops Windows from showing notifications when the diagnostic data setting changes.

- **Why you might want it:** Removes an interruption notification. It does not change what diagnostic data is collected.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.optin-change-notification`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `DisableTelemetryOptInChangeNotification` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-system>

</details>

#### Do not send device name in diagnostic data

🟢 Safe · Basic level · takes effect at once

Sets the policy that keeps the device name out of diagnostic data (the private default), so a tool cannot turn it on unnoticed.

- **Why you might want it:** Sending the device name is off by default; this entry ensures it stays off. Windows Update for Business reports show device names only when it is enabled.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.device-name`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `AllowDeviceNameInDiagnosticData` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-system>
- Source: <https://learn.microsoft.com/en-us/windows/deployment/update/wufb-reports-prerequisites>

</details>

#### Disable OneSettings downloads

🔴 Breaking · Paranoid level · takes effect at once

Sets the policy that stops Windows from downloading configuration from the OneSettings remote configuration service.

- **Why you might want it:** OneSettings periodically fetches remote configuration. Disabling it is a paranoid, last-resort measure: Microsoft warns that apps using the service may stop working and Windows Update for Business reports may be incorrect. It does not stop diagnostic uploads.
- **Watch out for:** Microsoft warns that apps using the OneSettings service may stop working.
- **Watch out for:** Windows Update for Business reports data may be incorrect or missing.
- **Watch out for:** Does not stop diagnostic data uploads.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.disable-onesettings`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `DisableOneSettingsDownloads` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-system>
- Source: <https://learn.microsoft.com/en-us/windows/deployment/update/wufb-reports-prerequisites>

</details>

#### Audit OneSettings connection attempts

🟢 Safe · Basic level · takes effect at once

Enables the policy that logs OneSettings connection attempts to the Microsoft-Windows-Privacy-Auditing/Operational event log.

- **Why you might want it:** A transparency feature that records when Windows contacts the OneSettings service; useful for auditing what phones home. It does not block any connection.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.onesettings-auditing`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DataCollection`, `EnableOneSettingsAuditing` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-system>

</details>

#### Skip the first-logon privacy settings experience (OOBE)

🟡 Caution · Strict level · takes effect at once

Sets the policy that skips the out-of-box / first-logon privacy settings page so users are not prompted to configure privacy options.

- **Why you might want it:** Intended for managed or automated deployments where the privacy toggles are configured centrally. Because users are not asked, the individual privacy settings must be applied separately.
- **Watch out for:** Users are not shown the first-logon privacy settings page, so the individual privacy toggles must be configured separately.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.privacy-experience`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\OOBE`, `DisablePrivacyExperience` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Set Windows feedback frequency to Never

🟢 Safe · Basic level · takes effect at once

Sets the SIUF feedback frequency values (NumberOfSIUFInPeriod and PeriodInNanoSeconds) to 0 so Windows never asks the current user for feedback.

- **Why you might want it:** Stops Feedback Hub prompts for the current user. Deleting both values restores the automatic frequency.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.feedback-frequency`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Siuf\Rules`, `NumberOfSIUFInPeriod` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Siuf\Rules`, `PeriodInNanoSeconds` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Turn off tailored experiences with diagnostic data (policy)

🟢 Safe · Balanced level · takes effect at once

Sets the Cloud Content policy that stops Windows from using diagnostic data to personalize tips, ads and recommendations for the current user.

- **Why you might want it:** The enforced policy version of the tailored experiences setting. Complements the per-user preference toggle by locking the behavior via policy.

<details><summary>Technical details</summary>

- Id: `privacy.diagnostics.tailored-experiences-policy`
- Changes: the signed-in user's own settings
- For: Pro, Enterprise, Education
- Registry: `HKCU\Software\Policies\Microsoft\Windows\CloudContent`, `DisableTailoredExperiencesWithDiagnosticData` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off the Windows Customer Experience Improvement Program

🟢 Safe · Basic level · takes effect at once

Sets the policy that disables the Windows Customer Experience Improvement Program (SQM), making the Consolidator, UsbCeip, KernelCeipTask and related tasks no-ops.

- **Why you might want it:** CEIP is legacy telemetry superseded by DiagTrack; turning it off has no functional side effects.

<details><summary>Technical details</summary>

- Id: `privacy.ceip.disable-sqm`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\SQMClient\Windows`, `CEIPEnable` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-icm>

</details>

#### Turn off Application Telemetry (AIT)

🟢 Safe · Basic level · takes effect at once

Sets the Application Compatibility policy that turns off Application Telemetry (the aitagent application-impact telemetry).

- **Why you might want it:** Stops the application-impact telemetry agent from reporting to Microsoft; no functional side effects.

<details><summary>Technical details</summary>

- Id: `privacy.ceip.disable-application-telemetry`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat`, `AITEnable` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-appcompat>

</details>

#### Turn off the Inventory Collector

🟡 Caution · Balanced level · takes effect at once

Sets the Application Compatibility policy that turns off the Inventory Collector, which sends application, device and driver inventory to Microsoft as part of Appraiser.

- **Why you might want it:** Stops inventory data being sent to Microsoft. Microsoft notes inventory feeds app-compatibility decisions, so this can reduce feature-update compatibility evaluation quality.
- **Watch out for:** Can reduce the quality of feature-update compatibility evaluation (safeguard holds); impact on Windows 11 is not fully verified.

<details><summary>Technical details</summary>

- Id: `privacy.ceip.disable-inventory-collector`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat`, `DisableInventory` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-appcompat>

</details>

#### Turn off Steps Recorder

🟢 Safe · Balanced level · takes effect at once

Sets the Application Compatibility policy that turns off Steps Recorder (psr.exe) user-action recording.

- **Why you might want it:** Steps Recorder records user actions for feedback and is deprecated; turning it off has no functional impact on supported builds.
- **Watch out for:** Steps Recorder is deprecated and removed from newer builds.

<details><summary>Technical details</summary>

- Id: `privacy.ceip.disable-steps-recorder`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppCompat`, `DisableUAR` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-appcompat>

</details>

#### Disable Windows Error Reporting

🟠 Advanced · Strict level · takes effect at once

Sets the policy that disables Windows Error Reporting so crash reports and dumps are not sent to Microsoft's Watson endpoints.

- **Why you might want it:** Stops crash reports and 'check for solutions'. Local Windows Reliability history is unaffected, but Windows Update for Business reports lose feature-update failure detail.
- **Watch out for:** No 'check for solutions' after crashes.
- **Watch out for:** Windows Update for Business reports lose feature-update failure detail.
- **Watch out for:** Local Windows Reliability history is unaffected.

<details><summary>Technical details</summary>

- Id: `privacy.wer.disable`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Error Reporting`, `Disabled` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-errorreporting>
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-windows-11-endpoints>

</details>

#### Do not send additional data in error reports

🟢 Safe · Balanced level · takes effect at once

Sets the policy that automatically declines Windows Error Reporting second-level data requests, so extra data is never sent after an initial report.

- **Why you might want it:** Prevents follow-up data collection while leaving basic error reporting intact; no functional side effects.

<details><summary>Technical details</summary>

- Id: `privacy.wer.no-additional-data`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Error Reporting`, `DontSendAdditionalData` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-errorreporting>

</details>

#### Do not auto-approve sending OS crash dumps

🟢 Safe · Basic level · takes effect at once

Ensures the Windows Error Reporting policy that would automatically send operating-system crash dumps is not enabled.

- **Why you might want it:** Keeps OS dumps from being sent without consent. This is the private default; the entry ensures it is not overridden.

<details><summary>Technical details</summary>

- Id: `privacy.wer.no-auto-approve-os-dumps`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Error Reporting`, `AutoApproveOSDumps` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-errorreporting>

</details>

### App permissions

#### Turn off location for this device

🟠 Advanced · Strict level · takes effect at once

Applies the machine policy that turns off the Windows location service and the Windows location provider for the whole device.

- **Why you might want it:** Master location kill switch; the single largest privacy control for location. Reversible by removing the policy.
- **Watch out for:** Automatic time-zone, Find My Device, Maps, weather and any app that needs location stop working.
- **Watch out for:** Wi-Fi/IP-based location for apps is disabled device-wide.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.disable-location-device`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors`, `DisableLocation` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\LocationAndSensors`, `DisableWindowsLocationProvider` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-system>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-locationprovideradm>

</details>

#### Deny Store apps access to the camera

🟠 Advanced · Strict level · takes effect at once

Force-denies packaged (Store) apps access to the camera through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from the camera regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Store versions of Teams, Zoom, Camera and similar apps cannot use the webcam.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-camera`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessCamera` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps access to the microphone

🟠 Advanced · Strict level · takes effect at once

Force-denies packaged (Store) apps access to the microphone through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from the microphone regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Voice typing, calls and dictation in Store apps are blocked.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-microphone`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessMicrophone` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps access to contacts

🟡 Caution · Balanced level · takes effect at once

Force-denies packaged (Store) apps access to the contacts list through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from reading contacts regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Mail, People and other Store apps cannot read the contacts list.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-contacts`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessContacts` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps access to the calendar

🟡 Caution · Balanced level · takes effect at once

Force-denies packaged (Store) apps access to calendar appointments through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from reading the calendar regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Mail and Calendar apps cannot read or write appointments.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-calendar`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessCalendar` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps access to account information

🟡 Caution · Balanced level · takes effect at once

Force-denies packaged (Store) apps access to your name, picture and other account information through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from reading account information regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Apps cannot read your name, picture or other account information.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-account-info`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessAccountInfo` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps access to call history

🟡 Caution · Balanced level · takes effect at once

Force-denies packaged (Store) apps access to call history through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from reading call history regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Phone Link and similar Store apps cannot read call history.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-call-history`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessCallHistory` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps access to notifications

🟡 Caution · Balanced level · takes effect at once

Force-denies packaged (Store) apps the ability to read your notifications through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from reading notifications regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Notification-mirroring features such as Phone Link cannot read notifications.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-notifications`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessNotifications` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps access to app diagnostics

🟡 Caution · Balanced level · takes effect at once

Force-denies packaged (Store) apps the ability to read diagnostic information about other running apps through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from inspecting other apps regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Some Store system utilities that inspect other running apps stop working.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-app-diagnostics`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsGetDiagnosticInfo` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny Store apps control of radios

🟠 Advanced · Strict level · takes effect at once

Force-denies packaged (Store) apps the ability to turn Bluetooth and Wi-Fi radios on or off through the App Privacy policy.

- **Why you might want it:** Blocks UWP apps from controlling radios regardless of per-app settings. Classic desktop apps are unaffected.
- **Watch out for:** Store apps cannot turn Bluetooth or Wi-Fi radios on or off.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.deny-apps-radios`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsAccessRadios` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Deny apps location access (per-user consent)

🟡 Caution · Balanced level · takes effect at once

Sets the per-user consent store so apps are denied location access, matching the Settings > Privacy & security > Location global toggle.

- **Why you might want it:** Per-user equivalent of the location toggle; the device location service itself is unaffected. Microsoft documents the location consent key.
- **Watch out for:** Apps requesting location are denied; the device location service is unaffected.

<details><summary>Technical details</summary>

- Id: `privacy.permissions.location-consent-deny`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\location`, `Value` = `Deny` (Sz)
- Source: <https://learn.microsoft.com/en-us/troubleshoot/windows-client/shell-experience/cannot-set-timezone-automatically>
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Deny apps camera access (per-user consent)

🟡 Caution · Balanced level · takes effect at once

Sets the per-user consent store so apps are denied camera access, matching the Settings > Privacy & security > Camera global toggle.

- **Why you might want it:** Per-user equivalent of the camera toggle. Community tools set this key; Microsoft documents the location consent schema but not the camera key.
- **Watch out for:** Store apps requesting the camera are denied via the per-user toggle.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy).

<details><summary>Technical details</summary>

- Id: `privacy.permissions.camera-consent-deny`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\webcam`, `Value` = `Deny` (Sz)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Deny apps microphone access (per-user consent)

🟡 Caution · Balanced level · takes effect at once

Sets the per-user consent store so apps are denied microphone access, matching the Settings > Privacy & security > Microphone global toggle.

- **Why you might want it:** Per-user equivalent of the microphone toggle. Community tools set this key; Microsoft documents the location consent schema but not the microphone key.
- **Watch out for:** Store apps requesting the microphone are denied via the per-user toggle.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy).

<details><summary>Technical details</summary>

- Id: `privacy.permissions.microphone-consent-deny`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\microphone`, `Value` = `Deny` (Sz)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Turn off background apps (per-user global)

🟡 Caution · Balanced level · takes effect at once

Sets the per-user global toggle that stops packaged apps from running in the background.

- **Why you might want it:** Reduces background activity and data use. This is the reversible Settings-equivalent toggle, not the machine force-deny policy (which Microsoft warns breaks core notifications). Community tools set this key.
- **Watch out for:** Mail, messaging, Phone Link, Widgets and Store updates may not update or notify in the background.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.permissions.disable-background-apps`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\BackgroundAccessApplications`, `GlobalUserDisabled` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

### Search and activity history

#### Disable activity history collection and upload

🟡 Caution · Balanced level · takes effect at once

Stops Windows from collecting the user's activity history (Timeline data) and from uploading it to Microsoft.

- **Why you might want it:** Activity history is a detailed log of documents and apps used; cross-device resume needs it, most users do not.
- **Watch out for:** Cross-device 'resume where you left off' and the activity-based Settings > Privacy > Activity history list stop working.

<details><summary>Technical details</summary>

- Id: `privacy.activity-history.disable`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `PublishUserActivities` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `UploadUserActivities` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-privacy>
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Disable web results in Start search

🟡 Caution · Balanced level · needs File Explorer restarted

Applies the user policy that removes Bing web results and suggestions from Start menu search.

- **Why you might want it:** Every keystroke in Start is otherwise sent to Bing; local file/app search is unaffected.
- **Watch out for:** Web results, search highlights and Bing suggestions disappear from Start search.

<details><summary>Technical details</summary>

- Id: `privacy.start.disable-web-search`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Policies\Microsoft\Windows\Explorer`, `DisableSearchBoxSuggestions` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-search>
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Don't use Bing or web results in Windows Search

🟡 Caution · Balanced level · needs File Explorer restarted

Applies the Windows Search policies that stop Windows from sending typed queries to Bing and from showing web results in the search box.

- **Why you might want it:** Windows Search otherwise sends what you type to Bing and mixes web results with local files; local file, app and settings search is unaffected. Both policy values are absent by default.
- **Watch out for:** The 'Search the web' rows and Bing web results disappear from Windows Search; only local apps, files and settings are shown.
- **Watch out for:** ConnectedSearchUseWeb is officially documented for Enterprise/Education; on Home and Pro the web-results removal relies on the legacy DisableWebSearch policy.

<details><summary>Technical details</summary>

- Id: `privacy.search.disable-web-results`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Search`, `DisableWebSearch` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Search`, `ConnectedSearchUseWeb` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-search>

</details>

#### Turn off search highlights

🟢 Safe · Basic level · needs File Explorer restarted

Turns off the Bing-driven 'highlights' content (trending topics and events) shown in the search box and search home.

- **Why you might want it:** Search highlights fetch dynamic content from Microsoft/Bing; turning them off keeps the search box static. Purely cosmetic and nothing depends on it. This is the per-user Settings toggle, so it also works on Home; the equivalent machine policy (EnableDynamicContentInWSB) is Pro and above.
- **Watch out for:** The search box and search home no longer show trending or highlight content.

<details><summary>Technical details</summary>

- Id: `privacy.search.disable-search-highlights`
- Changes: the signed-in user's own settings
- For: build 22000 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SearchSettings`, `IsDynamicSearchBoxEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-search>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Disable Cortana (policy)

🟢 Safe · Balanced level · takes effect at once

Applies the AllowCortana=0 policy so the legacy Cortana assistant cannot run and cannot drive search behaviors.

- **Why you might want it:** Cortana was removed as an inbox app in Windows 11 23H2, but the policy remains and still gates a few older search behaviors. No functional loss on modern builds. The policy value is absent by default.
- **Watch out for:** On 23H2 and later Cortana is already gone, so this policy is largely a no-op and harmless.

<details><summary>Technical details</summary>

- Id: `privacy.search.disable-cortana`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Search`, `AllowCortana` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off search history on this device

🟢 Safe · Basic level · takes effect at once

Stops Windows Search from storing your recent searches on this device.

- **Why you might want it:** Recent-search history is kept locally and suggested in the search box; disabling it removes that on-device record. Search itself keeps working.
- **Watch out for:** Recent searches are no longer suggested in the search box.

<details><summary>Technical details</summary>

- Id: `privacy.search.disable-device-history`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SearchSettings`, `IsDeviceSearchHistoryEnabled` = `0` (Dword)
- Source: <https://github.com/undergroundwires/privacy.sexy>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Turn off cloud content search

🟡 Caution · Balanced level · takes effect at once

Applies AllowCloudSearch=0 so Windows Search does not query Microsoft-account or work-account cloud content (OneDrive, SharePoint, Outlook).

- **Why you might want it:** Cloud content search sends queries to Microsoft/365 services to surface cloud files in Start; disabling it keeps search local. The policy value is absent by default.
- **Watch out for:** OneDrive, SharePoint and Outlook cloud results no longer appear in Windows Search.

<details><summary>Technical details</summary>

- Id: `privacy.search.disable-cloud-search`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Search`, `AllowCloudSearch` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-search>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Turn off the activity feed (policy)

🟡 Caution · Balanced level · takes effect at once

Applies EnableActivityFeed=0 to stop Windows from building the local activity feed (the Timeline store).

- **Why you might want it:** The activity feed is the local store behind Timeline and cross-device resume; disabling it stops that collection. Complements the activity-history publish and upload policies. The policy value is absent by default.
- **Watch out for:** Some 'recent activity' surfaces (for example Phone Link 'continue' or activity-based providers) may lose data. The Timeline UI is already removed in Windows 11.

<details><summary>Technical details</summary>

- Id: `privacy.activity.disable-activity-feed-policy`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `EnableActivityFeed` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

### Typing, speech and handwriting

#### Turn off Improve inking and typing

🟢 Safe · Basic level · takes effect at once

Disables the Diagnostics & feedback setting that sends samples of typed and handwritten text to Microsoft to improve recognition.

- **Why you might want it:** Keystroke and ink samples are among the most sensitive telemetry; local typing and handwriting are unaffected. Microsoft documents the toggle but not this exact key.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Win11Debloat / winutil).

<details><summary>Technical details</summary>

- Id: `privacy.input.improve-inking-typing-off`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Input\TIPC`, `Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Disable inking and typing recognition data collection (policy)

🟢 Safe · Balanced level · takes effect at once

Applies the machine policy that stops Windows from collecting inking and typing samples to improve handwriting and typing recognition.

- **Why you might want it:** Group Policy equivalent of the 'Improve inking and typing' toggle, enforced for all users. Local recognition still works.

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-linguistic-data-collection`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\TextInput`, `AllowLinguisticDataCollection` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-textinput>

</details>

#### Turn off automatic learning of inking and typing (policy)

🟡 Caution · Balanced level · takes effect at once

Applies the machine policy that turns off automatic learning of handwriting and text patterns for all users (custom dictionary / implicit collection).

- **Why you might want it:** Enforces the personal-dictionary opt-out through Group Policy so it cannot be re-enabled per user.
- **Watch out for:** Personal dictionary and text-prediction learning stop for all users.

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-automatic-learning-policy`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\InputPersonalization`, `RestrictImplicitInkCollection` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\InputPersonalization`, `RestrictImplicitTextCollection` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-globalization>

</details>

#### Turn off online speech recognition

🟡 Caution · Basic level · takes effect at once

Sets the per-user preference so voice typing and dictation no longer send audio to Microsoft's cloud speech services.

- **Why you might want it:** Online speech is off by default unless the user accepted it; on-device speech recognition is unaffected.
- **Watch out for:** Voice typing (Win+H) and online dictation stop working until re-enabled.

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-online-speech-recognition`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Speech_OneCore\Settings\OnlineSpeechPrivacy`, `HasAccepted` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-speech>

</details>

#### Disallow online speech recognition (policy)

🟡 Caution · Balanced level · takes effect at once

Applies the machine policy that prevents users from enabling online (cloud) speech recognition.

- **Why you might want it:** Group Policy enforcement of the online-speech opt-out; users cannot turn voice typing back on.
- **Watch out for:** Users can no longer enable voice typing or online dictation.

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-online-speech-recognition-policy`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\InputPersonalization`, `AllowInputPersonalization` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Turn off speech model updates

🟠 Advanced · Strict level · takes effect at once

Applies the machine policy that stops background download of updated speech recognition and text-to-speech models.

- **Why you might want it:** Prevents periodic speech-data downloads; existing models keep working but are never refreshed.
- **Watch out for:** Speech recognition and text-to-speech models are never refreshed with newer versions.

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-speech-model-updates`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Speech`, `AllowSpeechModelUpdate` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-speech>

</details>

#### Turn off handwriting personalization data sharing

🟢 Safe · Basic level · takes effect at once

Applies the policy that stops Windows from sharing handwriting personalization data used to improve recognition.

- **Why you might want it:** Prevents upload of handwriting samples with no loss of local functionality. Microsoft documents the ADMX setting but not this exact key.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy).

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-handwriting-data-sharing`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\TabletPC`, `PreventHandwritingDataSharing` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-icm>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Turn off handwriting recognition error reporting

🟢 Safe · Basic level · takes effect at once

Applies the policy that stops Windows from reporting handwriting recognition errors to Microsoft.

- **Why you might want it:** Prevents upload of ink error reports with no loss of local functionality. Microsoft documents the ADMX setting but not this exact key.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy).

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-handwriting-error-reports`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\HandwritingErrorReports`, `PreventHandwritingErrorReports` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-errorreporting>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Turn off voice activation for apps

🟡 Caution · Balanced level · takes effect at once

Applies the machine policy that force-denies apps the ability to listen for wake words (such as 'Hey Cortana' or 'Hey Copilot'), including above the lock screen.

- **Why you might want it:** Stops always-listening wake-word detection for all apps; apps can still be opened manually.
- **Watch out for:** Wake-word activation (Hey Cortana / Hey Copilot) stops for all apps, on-screen and above the lock screen.

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-voice-activation`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsActivateWithVoice` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Turn off Microsoft IME cloud candidates

🟡 Caution · Balanced level · takes effect at once

Disables cloud candidate suggestions and proactive key detection for the Microsoft Japanese IME so keystrokes are not sent to Microsoft's suggestion service.

- **Why you might want it:** Stops East-Asian IME text from reaching Microsoft's cloud; local candidates keep working with fewer suggestions. Community tools set these keys; Microsoft documents the CSP but not the registry values.
- **Watch out for:** Fewer candidate suggestions in the Japanese IME (region-specific).
- **Watch out for:** Microsoft documents the behavior but not these exact registry values; community-verified (privacy.sexy).

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-ime-cloud-candidates`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\IME\15.0\IMEJP\MSIME`, `EnableCloudCandidate` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\IME\15.0\IMEJP\MSIME`, `EnableProactiveKeyDetection` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-textinput>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Turn off inking and typing personalization

🟡 Caution · Balanced level · takes effect at once

Stops Windows from collecting inking and typing data and contacts to build a personal dictionary and improve suggestions.

- **Why you might want it:** Keystroke and handwriting samples are among the most sensitive telemetry; local spell-check keeps working.
- **Watch out for:** Personalized typing suggestions and the personal dictionary stop learning.

<details><summary>Technical details</summary>

- Id: `privacy.input.disable-inking-typing-personalization`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\InputPersonalization`, `RestrictImplicitInkCollection` = `1` (Dword)
- Registry: `HKCU\Software\Microsoft\InputPersonalization`, `RestrictImplicitTextCollection` = `1` (Dword)
- Registry: `HKCU\Software\Microsoft\InputPersonalization\TrainedDataStore`, `HarvestContacts` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-textinput>

</details>

### Account and cloud sync

#### Prevent OneDrive from being used for file storage

🟡 Caution · Strict level · needs you to sign out and in

Applies DisableFileSyncNGSC so the OneDrive sync client cannot be used. Files already in the cloud stay there; Explorer no longer syncs. This is the supported policy, not an uninstall of OneDriveSetup.exe.

- **Why you might want it:** Hiding the navigation-pane pin leaves OneDrive running. Microsoft's Prevent the usage of OneDrive for file storage policy stops the client without deleting cloud data and reverts by deleting the policy. Full uninstall is not in the command allow-list.
- **Watch out for:** OneDrive does not sync. Known Folder Move, Files On-Demand and the OneDrive Explorer overlay stop. Files already in the cloud are not deleted. Sign out (or reboot) for Explorer to pick this up.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-onedrive`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\OneDrive`, `DisableFileSyncNGSC` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/sharepoint/use-group-policy#prevent-the-usage-of-onedrive-for-file-storage>
- Source: <https://learn.microsoft.com/en-us/sharepoint/disable-one-drive-for-business>

</details>

#### Turn off Cross Device Resume

🟢 Safe · Strict level · needs you to sign out and in

Sets IsResumeAllowed=0 so Windows does not offer to resume phone or PC activity on this device via Cross Device Resume.

- **Why you might want it:** Cross Device Resume is a later hand-off surface than the classic CDP 'Continue experiences' policy. This preference turns the Resume offer off without disabling Phone Link wholesale. Absent by default.
- **Watch out for:** The Resume / pick-up-where-you-left-off offer no longer appears. Phone Link itself stays installed unless a separate debloat entry removes it.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-cross-device-resume`
- Changes: the signed-in user's own settings
- For: build 26100 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\CrossDeviceResume\Configuration`, `IsResumeAllowed` = `0` (Dword)
- Source: <https://github.com/mxk/windows-secure-group-policy>
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Turn off settings sync (Enterprise State Roaming)

🟡 Caution · Strict level · takes effect at once

Sets the SettingSync policy to disable syncing of Windows settings, themes, saved passwords, language and other preferences to the Microsoft account, and prevents the user from turning sync back on.

- **Why you might want it:** Settings sync roams personalization, credentials (saved passwords/Wi-Fi) and other data through Microsoft's cloud. Enterprise State Roaming needs Entra ID P1, but the consumer Microsoft-account sync works across editions, and the policy is honored on Home even though the GPO editor is Pro and above. Disabling it keeps those settings on the device.
- **Watch out for:** Windows settings, themes and saved credentials no longer roam between devices.
- **Watch out for:** In the Windows Backup app, 'Remember my preferences' is grayed out.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-settings-sync`
- Changes: the whole PC
- For: build 22000 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\SettingSync`, `DisableSettingSync` = `2` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\SettingSync`, `DisableSettingSyncUserOverride` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-settingsync>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off settings sync toggles (per-user)

🟢 Safe · Balanced level · takes effect at once

Turns off the per-user 'Remember my preferences' sync switches by setting SyncPolicy to off and disabling each sync group (personalization, language, accessibility, credentials, Windows settings and browser settings).

- **Why you might want it:** This is the Settings-app equivalent of turning off sync for the interactive user, for editions or scenarios where the machine-wide policy is not applied. Microsoft documents the behavior but not these exact registry values; the keys are community-verified.
- **Watch out for:** Microsoft documents the behavior but not this exact registry value; community-verified (privacy.sexy / Sophia / winutil).
- **Watch out for:** Windows settings, themes and saved credentials no longer roam between devices for this user.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-settings-sync-pref`
- Changes: the signed-in user's own settings
- For: build 22000 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SettingSync`, `SyncPolicy` = `5` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SettingSync\Groups\Personalization`, `Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SettingSync\Groups\Language`, `Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SettingSync\Groups\Accessibility`, `Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SettingSync\Groups\Credentials`, `Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SettingSync\Groups\Windows`, `Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\SettingSync\Groups\BrowserSettings`, `Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-settingsync>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

#### Turn off cloud clipboard sync across devices

🟢 Safe · Balanced level · takes effect at once

Sets the policy that blocks the clipboard from syncing across devices through the Microsoft account. Local clipboard history (Win+V) is unaffected.

- **Why you might want it:** Cross-device clipboard uploads clipboard contents to Microsoft's cloud so they can roam to other signed-in devices. Disabling it keeps clipboard data on the device.
- **Watch out for:** Clipboard contents no longer roam to other devices; local clipboard history (Win+V) still works.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-cross-device-clipboard`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22000 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `AllowCrossDeviceClipboard` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-privacy>

</details>

#### Turn off Find My Device

🟡 Caution · Balanced level · takes effect at once

Sets the FindMyDevice policy to off so Windows stops periodically uploading the device location to the Microsoft account.

- **Why you might want it:** Find My Device periodically reports the device's location to account.microsoft.com so a lost device can be located. Disabling it stops the location uploads. This is a genuine anti-theft trade-off, so it is offered as a user decision.
- **Watch out for:** A lost or stolen device can no longer be located or locked from account.microsoft.com.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-find-my-device`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22000 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FindMyDevice`, `AllowFindMyDevice` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-experience>

</details>

#### Turn off Messaging cloud sync

🟢 Safe · Balanced level · takes effect at once

Sets the Messaging policy that stops text messages (SMS/MMS) from being backed up and synced to the Microsoft account.

- **Why you might want it:** Messaging cloud sync copies text-message content to Microsoft's cloud so it can roam between devices. Disabling it keeps messages on the device.
- **Watch out for:** Text messages are no longer backed up to or synced from the Microsoft account.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-message-sync`
- Changes: the whole PC
- For: build 22000 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Messaging`, `AllowMessageSync` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-messaging>

</details>

#### Turn off shared experiences and nearby-sharing hand-off

🟡 Caution · Strict level · takes effect at once

Sets the EnableCdp policy to off, disabling the Connected Devices Platform used for 'Continue experiences on this device' cross-device app hand-off (Project Rome) and related nearby-sharing features.

- **Why you might want it:** The Connected Devices Platform advertises the device and exchanges activity so apps can hand off between devices. Disabling the policy stops that cross-device advertising. The CDPSvc/CDPUserSvc services are deliberately left alone (disabling them would break Nearby Share, cloud clipboard and Phone Link outright).
- **Watch out for:** Cross-device app hand-off ('Continue on this device') is turned off; some Nearby Sharing and Phone Link features may be affected.

<details><summary>Technical details</summary>

- Id: `privacy.sync.disable-shared-experiences`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22000 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `EnableCdp` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>
- Source: <https://github.com/undergroundwires/privacy.sexy>

</details>

### Microsoft Edge

#### Turn off Copilot in Microsoft Edge

🟢 Safe · Balanced level · takes effect at once

Applies the Edge policies that hide the Copilot/Discover sidebar and stop Copilot from reading page content in the browser or in Microsoft 365 Copilot.

- **Why you might want it:** Edge Copilot is a separate surface from the Windows Copilot app. These policies leave Edge installed (the product never removes Edge or WebView2) and only turn off Copilot integration. The policy values are absent by default.
- **Watch out for:** The Copilot/Discover sidebar is hidden in Edge. Copilot cannot read the current page in Edge or send it to Microsoft 365 Copilot. Browsing itself is unchanged.

<details><summary>Technical details</summary>

- Id: `privacy.edge.disable-copilot`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `HubsSidebarEnabled` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `CopilotPageContext` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `CopilotCDPPageContext` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/hubssidebarenabled>
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/copilotpagecontext>
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/copilotcdppagecontext>

</details>

#### Turn off Microsoft Edge diagnostic data

🟡 Caution · Strict level · takes effect at once

Sets the Microsoft Edge DiagnosticData policy to Off (0) so Edge sends no crash or usage diagnostic data to Microsoft.

- **Why you might want it:** 0 = Off, 1 = Required, 2 = Optional. Edge honors this policy natively from Edge 122 on Windows; earlier versions followed the Windows diagnostic-data level. Microsoft recommends Required (1), so full Off is offered only at the Strict level.
- **Watch out for:** Microsoft does not recommend fully disabling Edge diagnostic data; crash and usage reporting to Microsoft stops.

<details><summary>Technical details</summary>

- Id: `privacy.edge.diagnostic-data`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `DiagnosticData` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/diagnosticdata>
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>

</details>

#### Stop Edge personalization reporting

🟢 Safe · Basic level · takes effect at once

Sets PersonalizationReportingEnabled to 0 so Microsoft Edge stops sending browsing history, favorites, collections and usage data used for ad and content personalization.

- **Why you might want it:** Disables the personalization data feed with no functional side effects; browsing is unaffected. Available since Edge 80.

<details><summary>Technical details</summary>

- Id: `privacy.edge.personalization-reporting`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `PersonalizationReportingEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/personalizationreportingenabled>
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>

</details>

#### Disable Edge feedback collection

🟢 Safe · Balanced level · takes effect at once

Sets UserFeedbackAllowed to 0 so the 'Send feedback' UI and feedback prompts in Microsoft Edge are removed.

- **Why you might want it:** Feedback submissions upload usage context and screenshots on demand; disabling the surface removes an interruption with no functional loss.
- **Watch out for:** The Send feedback UI and feedback prompts are removed from Edge.

<details><summary>Technical details</summary>

- Id: `privacy.edge.user-feedback`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `UserFeedbackAllowed` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Turn off the Edge shopping assistant

🟢 Safe · Basic level · takes effect at once

Sets EdgeShoppingAssistantEnabled to 0 so Microsoft Edge stops coupon, price-tracking and shopping-comparison features.

- **Why you might want it:** The shopping assistant inspects the pages you visit to surface offers; disabling it removes that page inspection with no impact on normal browsing.
- **Watch out for:** Coupon and price-tracking features are removed from Edge.

<details><summary>Technical details</summary>

- Id: `privacy.edge.shopping-assistant`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `EdgeShoppingAssistantEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Restrict the Edge experimentation and configuration service

🟠 Advanced · Paranoid level · takes effect at once

Sets ExperimentationAndConfigurationServiceControl to RestrictedMode (0) so Microsoft Edge does not download experiment or configuration payloads from Microsoft.

- **Why you might want it:** 0 = RestrictedMode, 1 = ConfigurationsOnly (default for managed devices), 2 = Full. Microsoft does not recommend RestrictedMode because it also stops site-compatibility fixes, so it is offered only at the Paranoid level. Available since Edge 77.
- **Watch out for:** Edge stops receiving Microsoft-delivered site-compatibility configuration payloads, which can cause rendering issues on sites that rely on them.

<details><summary>Technical details</summary>

- Id: `privacy.edge.experimentation-config`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `ExperimentationAndConfigurationServiceControl` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/experimentationandconfigurationservicecontrol>
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>

</details>

#### Hide the Edge first-run experience

🟢 Safe · Basic level · takes effect at once

Sets HideFirstRunExperience to 1 so Microsoft Edge skips the first-run onboarding flow, its data-collection prompts and default import offers.

- **Why you might want it:** The first-run experience prompts for personalization, sign-in and data import; hiding it avoids those prompts. It does not change how Edge browses.
- **Watch out for:** The first-run onboarding, personalization and import prompts are skipped.

<details><summary>Technical details</summary>

- Id: `privacy.edge.hide-first-run`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `HideFirstRunExperience` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>

</details>

#### Turn off Edge Spotlight recommendations

🟢 Safe · Basic level · takes effect at once

Sets SpotlightExperiencesAndRecommendationsEnabled to 0 so Microsoft Edge stops Bing background images, text and suggestions on the new-tab page.

- **Why you might want it:** Spotlight content is fetched and personalized from Microsoft services; disabling it produces a quieter new-tab page with no functional loss.
- **Watch out for:** Bing background images and suggestions are removed from the new-tab page.

<details><summary>Technical details</summary>

- Id: `privacy.edge.spotlight`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `SpotlightExperiencesAndRecommendationsEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Turn off Edge feature nags and promotions

🟢 Safe · Basic level · takes effect at once

Disables Microsoft Edge feature recommendations, Edge Insider promotions, default-browser campaigns and the Acrobat subscription button.

- **Why you might want it:** These surfaces nag the user to enable Edge features or Microsoft subscriptions and can call promotion services; turning them off removes the prompts without affecting browsing. The deprecated PromotionalTabsEnabled value is intentionally not written.
- **Watch out for:** Feature recommendations, Insider promotions, default-browser campaigns and the Acrobat subscription button no longer appear in Edge.

<details><summary>Technical details</summary>

- Id: `privacy.edge.recommendations`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `ShowRecommendationsEnabled` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `MicrosoftEdgeInsiderPromotionEnabled` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `DefaultBrowserSettingsCampaignEnabled` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `ShowAcrobatSubscriptionButton` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Disable Edge Collections

🟡 Caution · Strict level · takes effect at once

Sets EdgeCollectionsEnabled to 0 so the Microsoft Edge Collections feature is unavailable.

- **Why you might want it:** Collections can sync saved content through Microsoft services. Disabling it removes that cloud surface; this is offered at the Strict level because it removes a feature some users rely on.
- **Watch out for:** The Collections feature is removed from Edge.

<details><summary>Technical details</summary>

- Id: `privacy.edge.collections`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `EdgeCollectionsEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>

</details>

#### Disable the Microsoft Edge web widget

🟢 Safe · Balanced level · takes effect at once

Sets WebWidgetAllowed to 0 so the Microsoft Edge web widget (the Edge-powered desktop widget) is disabled.

- **Why you might want it:** The web widget surfaces a personalized Edge-powered feed on the desktop; disabling it removes that content feed with no impact on the browser itself.
- **Watch out for:** The Microsoft Edge web widget is disabled.

<details><summary>Technical details</summary>

- Id: `privacy.edge.web-widget`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `WebWidgetAllowed` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies>

</details>
<!-- settings:end -->
