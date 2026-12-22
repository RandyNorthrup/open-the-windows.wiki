# Security Settings

Protection for passwords, sign-in, Microsoft Defender, the network, remote access and more. Many
settings carry the control ids of the Microsoft Security Baseline, DISA STIG or CIS.

![The Security page filtered to one baseline](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/security.png)

**When to use it:** to make a PC harder to attack, or to meet a published standard.

**Where to start:** level *Basic* at home, *Balanced* on a work PC. Test *Strict* on one PC first:
older printers, file servers and business apps can depend on what it turns off. To see how a PC
compares with a standard without changing it, use [Security Baseline Audits](Security-Baseline-Audits).

**Command line:** `otw catalog list --category Security` lists these settings, and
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
| [Passwords and lockout](#passwords-and-lockout) | 5 |
| [Sign-in and lock screen](#sign-in-and-lock-screen) | 11 |
| [User Account Control](#user-account-control) | 13 |
| [Credential and identity protection](#credential-and-identity-protection) | 20 |
| [Microsoft Defender](#microsoft-defender) | 10 |
| [Attack surface reduction](#attack-surface-reduction) | 18 |
| [Exploit and app control](#exploit-and-app-control) | 17 |
| [Network and firewall](#network-and-firewall) | 18 |
| [Remote access](#remote-access) | 9 |
| [Removable media and AutoPlay](#removable-media-and-autoplay) | 8 |
| [Encryption and startup](#encryption-and-startup) | 9 |
| [Audit logging](#audit-logging) | 14 |
| [Other hardening](#other-hardening) | 3 |

### Passwords and lockout

#### Enforce password history (remember 24 passwords)

🟢 Safe · Balanced level · takes effect at once

Sets the account password-history length to 24 so a user cannot immediately reuse a recent password.

- **Why you might want it:** Remembering 24 passwords, combined with a minimum password age, prevents users from cycling straight back to a favorite password after a forced change. CIS Windows 11 Benchmark 1.1.1.
- **Watch out for:** Only meaningful for local accounts; Microsoft-account and Azure AD sign-ins are governed by their own identity provider.

<details><summary>Technical details</summary>

- Id: `security.account.password-history`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Local security policy: `PasswordHistorySize` = `24`
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/enforce-password-history>

</details>

#### Set a minimum password age of 1 day

🟢 Safe · Balanced level · takes effect at once

Requires a password to be at least one day old before it can be changed again.

- **Why you might want it:** Without a minimum age a user can change their password 24 times in a row to flush the password history and return to the original password. One day defeats that while staying invisible in normal use. CIS Windows 11 Benchmark 1.1.3.
- **Watch out for:** A user who genuinely needs to change a just-changed password must wait a day or have an administrator reset it.

<details><summary>Technical details</summary>

- Id: `security.account.password-min-age`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Local security policy: `MinimumPasswordAge` = `1`
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/minimum-password-age>

</details>

#### Require a minimum password length of 14

🟡 Caution · Balanced level · takes effect at once

Sets the minimum length for local-account passwords to 14 characters.

- **Why you might want it:** Fourteen characters is the long-standing CIS/Microsoft baseline minimum and makes offline password cracking dramatically harder. CIS Windows 11 Benchmark 1.1.4.
- **Watch out for:** Applies at the next password change; existing shorter passwords keep working until then. Users who prefer short passwords will have to choose a longer one.
- **Watch out for:** Only affects local accounts; it does not change the password rules of a Microsoft or Azure AD account.

<details><summary>Technical details</summary>

- Id: `security.account.password-length`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Local security policy: `MinimumPasswordLength` = `14`
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/minimum-password-length>

</details>

#### Require password complexity

🟡 Caution · Balanced level · takes effect at once

Enables the built-in password-complexity requirement (mix of character classes, not based on the account name).

- **Why you might want it:** Complexity requirements block the weakest passwords (the user name, single-class passwords) and are part of every recognized Windows hardening baseline. CIS Windows 11 Benchmark 1.1.5.
- **Watch out for:** Applies at the next password change. Users must choose passwords with mixed character classes; consider a passphrase policy alongside this.
- **Watch out for:** Only affects local accounts.

<details><summary>Technical details</summary>

- Id: `security.account.password-complexity`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Local security policy: `PasswordComplexity` = `1`
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/password-must-meet-complexity-requirements>

</details>

#### Lock accounts after 5 failed sign-ins

🟠 Advanced · Balanced level · takes effect at once

Locks a local account for 15 minutes after 5 failed sign-in attempts, counting failed attempts over a 15-minute window (LockoutBadCount, LockoutDuration and ResetLockoutCount).

- **Why you might want it:** An account-lockout threshold turns online password guessing into a slow, noisy attack. Windows 11 now enables a 10/10/10 lockout by default; 5 attempts with a 15-minute lockout and 15-minute reset window is the CIS Level 1 baseline. CIS Windows 11 Benchmark 1.2.
- **Watch out for:** A user (or an administrator) who mistypes a password 5 times is locked out for 15 minutes; there is no local-console exemption, so keep an alternative administrative access path.
- **Watch out for:** The lockout threshold is set first so the duration and reset window can be applied; revert restores each captured prior value in reverse order.

<details><summary>Technical details</summary>

- Id: `security.account.lockout`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Local security policy: `LockoutBadCount` = `5`
- Local security policy: `LockoutDuration` = `15`
- Local security policy: `ResetLockoutCount` = `15`
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/account-lockout-policy>

</details>

### Sign-in and lock screen

#### Lock the machine after 15 minutes idle

🟡 Caution · Balanced level · takes effect at once

Sets the machine inactivity limit to 900 seconds (InactivityTimeoutSecs) so Windows locks automatically after 15 minutes with no input.

- **Why you might want it:** Stops an unattended, unlocked session from being used. STIG, Microsoft baseline, CIS and ACSC all cap this at 15 minutes.
- **Watch out for:** The screen locks during long reads or presentations; the user cannot set a longer idle limit than the policy allows.

<details><summary>Technical details</summary>

- Id: `security.logon.inactivity-lock`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `InactivityTimeoutSecs` = `900` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000070/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Require a password when the PC wakes

🟢 Safe · Basic level · takes effect at once

Requires a password on resume from sleep on both AC and battery power by setting ACSettingIndex and DCSettingIndex to 1 under the wake power-policy GUID.

- **Why you might want it:** Without this, a device woken from sleep goes straight to the desktop. Microsoft baseline, STIG and CIS require a password on wake.

<details><summary>Technical details</summary>

- Id: `security.logon.require-password-on-wake`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Power\PowerSettings\0e796bdb-100d-47d6-a2d5-f7d2daa51f51`, `ACSettingIndex` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Power\PowerSettings\0e796bdb-100d-47d6-a2d5-f7d2daa51f51`, `DCSettingIndex` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000145/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Do not display the last signed-in user

🟡 Caution · Strict level · takes effect at once

Hides the previously signed-in username on the logon screen (DontDisplayLastUserName = 1) so it must be typed each time.

- **Why you might want it:** Removes a free username for an attacker at the console. CIS and ACSC recommend it. This is friction on single-user PCs, so it is a Strict-tier control.
- **Watch out for:** Users must type their username at every sign-in; Windows Hello still works after the name is entered, but the convenience flow is interrupted.

<details><summary>Technical details</summary>

- Id: `security.logon.hide-last-username`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `DontDisplayLastUserName` = `1` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Require Ctrl+Alt+Del to sign in

🟢 Safe · Strict level · takes effect at once

Requires the secure attention sequence before the logon prompt appears by setting DisableCAD to 0.

- **Why you might want it:** Ctrl+Alt+Del invokes the trusted logon path, defeating credential-harvesting fake logon screens. Microsoft baseline and CIS require it.
- **Watch out for:** Adds a keystroke before sign-in; on tablets and Windows Hello face-unlock devices this is extra friction.

<details><summary>Technical details</summary>

- Id: `security.logon.require-ctrl-alt-del`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `DisableCAD` = `0` (Dword)
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Require sign-in before shutting down

🟡 Caution · Strict level · takes effect at once

Removes the shutdown control from the sign-in screen by setting ShutdownWithoutLogon to 0.

- **Why you might want it:** Stops someone at the lock screen from shutting the machine down (a minor availability and forensics protection). CIS recommends it.
- **Watch out for:** The power/shutdown button is removed from the lock screen; users must sign in first, which is inconvenient on laptops.

<details><summary>Technical details</summary>

- Id: `security.logon.disable-shutdown-without-logon`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `ShutdownWithoutLogon` = `0` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Disable automatic sign-in after a restart (ARSO)

🟡 Caution · Balanced level · takes effect at once

Turns off Automatic Restart Sign-On (DisableAutomaticRestartSignOn = 1) so Windows does not silently sign the last user back in and relaunch their apps after an update restart.

- **Why you might want it:** ARSO restores the interactive session without re-authenticating, which weakens the value of the lock screen after an update. STIG, Microsoft baseline and CIS disable it.
- **Watch out for:** After a Windows Update restart the machine lands on the lock screen instead of auto-relaunching the previous apps; BitLocker devices lose the auto sign-in convenience.

<details><summary>Technical details</summary>

- Id: `security.logon.disable-auto-restart-signon`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `DisableAutomaticRestartSignOn` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000325/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Disable lock-screen camera, slideshow and app notifications

🟢 Safe · Balanced level · takes effect at once

Blocks the lock-screen camera (NoLockScreenCamera), the lock-screen slideshow (NoLockScreenSlideshow) and app notifications on the lock screen (DisableLockScreenAppNotifications) so no content or previews are shown before sign-in.

- **Why you might want it:** Notification previews and slideshow images can leak information from a locked device; the lock-screen camera is an unauthenticated entry point. Microsoft baseline (camera/slideshow), STIG and CIS set these.
- **Watch out for:** No notification previews, slideshow or camera are available on the lock screen.

<details><summary>Technical details</summary>

- Id: `security.logon.harden-lock-screen`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization`, `NoLockScreenCamera` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization`, `NoLockScreenSlideshow` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `DisableLockScreenAppNotifications` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000005/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Restrict Windows Ink and voice activation above the lock screen

🟡 Caution · Balanced level · takes effect at once

Keeps the Windows Ink Workspace enabled but not available above the lock screen (AllowWindowsInkWorkspace = 1) and blocks apps from being activated by voice while the device is locked (LetAppsActivateWithVoiceAboveLock = 2).

- **Why you might want it:** Ink and voice surfaces above the lock screen can be abused to interact with a locked device. STIG, Microsoft baseline and CIS restrict them.
- **Watch out for:** Pen users can no longer open the Ink Workspace from the lock screen; voice assistants cannot activate apps while locked.

<details><summary>Technical details</summary>

- Id: `security.logon.restrict-ink-and-voice-above-lock`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsInkWorkspace`, `AllowWindowsInkWorkspace` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppPrivacy`, `LetAppsActivateWithVoiceAboveLock` = `2` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000385/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Do not show the network selection UI at logon

🟡 Caution · Strict level · takes effect at once

Removes the network (Wi-Fi) selection UI from the sign-in screen by setting DontDisplayNetworkSelectionUI to 1.

- **Why you might want it:** The lock-screen network UI lets an unauthenticated person reconfigure connectivity. STIG and CIS remove it.
- **Watch out for:** A laptop joining a new Wi-Fi network cannot pick it from the lock screen; the user must sign in first using cached or local credentials.

<details><summary>Technical details</summary>

- Id: `security.logon.hide-network-selection-ui`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `DontDisplayNetworkSelectionUI` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000120/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Block showing account details on the sign-in screen

🟢 Safe · Balanced level · takes effect at once

Prevents the sign-in screen from displaying account details such as the email address (BlockUserFromShowingAccountDetailsOnSignin = 1).

- **Why you might want it:** Hides the account's email/identity from anyone at the lock screen. Microsoft baseline and CIS set it.
- **Watch out for:** The account email is no longer shown on the sign-in screen.

<details><summary>Technical details</summary>

- Id: `security.logon.block-account-details-on-signin`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `BlockUserFromShowingAccountDetailsOnSignin` = `1` (Dword)
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Remove "Run as different user" from context menus

🟡 Caution · Strict level · takes effect at once

Suppresses the "Run as different user" shell verb for batch, command, executable and MMC files by setting SuppressionPolicy to 4096 on each file class.

- **Why you might want it:** Removes an easy path to launch processes under other credentials from Explorer. STIG and the Microsoft Security Guide recommend it.
- **Watch out for:** The "Run as different user" entry disappears from the right-click menu for scripts, executables and MMC consoles.

<details><summary>Technical details</summary>

- Id: `security.logon.remove-run-as-different-user`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Classes\batfile\shell\runasuser`, `SuppressionPolicy` = `4096` (Dword)
- Registry: `HKLM\SOFTWARE\Classes\cmdfile\shell\runasuser`, `SuppressionPolicy` = `4096` (Dword)
- Registry: `HKLM\SOFTWARE\Classes\exefile\shell\runasuser`, `SuppressionPolicy` = `4096` (Dword)
- Registry: `HKLM\SOFTWARE\Classes\mscfile\shell\runasuser`, `SuppressionPolicy` = `4096` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000039/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

### User Account Control

#### Keep User Account Control enabled

🟢 Safe · Basic level · needs a restart of the PC

Ensures Admin Approval Mode (UAC) is on for all administrators by pinning EnableLUA to 1.

- **Why you might want it:** With UAC off, administrator processes run fully elevated and Store apps, Edge and other AppContainer sandboxes stop working. The app never sets this to 0; it only asserts the secure value.

<details><summary>Technical details</summary>

- Id: `security.uac.enable-admin-approval-mode`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `EnableLUA` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000270/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Apply UAC to the built-in Administrator account

🟢 Safe · Basic level · takes effect at once

Puts the built-in Administrator account into Admin Approval Mode by setting FilterAdministratorToken to 1, so it also gets elevation prompts.

- **Why you might want it:** Without this, the built-in Administrator (if enabled) runs everything fully elevated with no prompt. STIG, Microsoft baseline and CIS all enable it.
- **Watch out for:** If the built-in Administrator account is enabled, it now receives UAC prompts instead of running silently elevated.

<details><summary>Technical details</summary>

- Id: `security.uac.filter-administrator-token`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `FilterAdministratorToken` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000245/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Prompt admins for consent on the secure desktop

🟢 Safe · Basic level · takes effect at once

Sets the elevation prompt for administrators to "prompt for consent on the secure desktop" (ConsentPromptBehaviorAdmin = 2).

- **Why you might want it:** The default (5) only prompts for non-Windows binaries; value 2 prompts for every elevation on the isolated secure desktop. Paranoid presets can raise this to 1 (prompt for credentials).
- **Watch out for:** Administrators get a consent dialog for elevations that previously ran silently.

<details><summary>Technical details</summary>

- Id: `security.uac.admin-consent-prompt`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `ConsentPromptBehaviorAdmin` = `2` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000250/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Prompt standard users for credentials on the secure desktop

🟡 Caution · Balanced level · takes effect at once

Sets the elevation prompt for standard users to "prompt for credentials on the secure desktop" (ConsentPromptBehaviorUser = 1), so a standard user can still elevate by entering an admin password.

- **Why you might want it:** The org-hardening value is 0 (automatically deny), but on a single-user home PC where the account is a standard user that blocks all installs. Value 1 keeps elevation possible while still using the secure desktop. Strict/org presets use 0.
- **Watch out for:** The stricter org value (0) would auto-deny all standard-user elevation, blocking installs on single-user standard-account PCs; this entry uses 1 to preserve elevation on the secure desktop.

<details><summary>Technical details</summary>

- Id: `security.uac.standard-user-prompt`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `ConsentPromptBehaviorUser` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000255/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Detect application installations and prompt for elevation

🟢 Safe · Basic level · takes effect at once

Enables installer detection heuristics (EnableInstallerDetection = 1) so setup programs trigger a UAC prompt.

- **Why you might want it:** Ensures legacy installers are elevated through UAC rather than silently failing or writing to virtualized locations. STIG, Microsoft baseline and CIS enable it.

<details><summary>Technical details</summary>

- Id: `security.uac.installer-detection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `EnableInstallerDetection` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000260/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Only elevate UIAccess apps from secure locations

🟢 Safe · Basic level · takes effect at once

Requires UIAccess applications to run from secure locations (EnableSecureUIAPaths = 1) before they can bypass the secure desktop.

- **Why you might want it:** Prevents malware in a user-writable path from claiming UIAccess to interact with elevated windows. STIG, Microsoft baseline and CIS enable it.

<details><summary>Technical details</summary>

- Id: `security.uac.secure-uiaccess-paths`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `EnableSecureUIAPaths` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000265/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Show UAC prompts on the secure desktop

🟡 Caution · Basic level · takes effect at once

Switches to the secure desktop when prompting for elevation (PromptOnSecureDesktop = 1), isolating the prompt from other running software.

- **Why you might want it:** The secure desktop stops other processes from spoofing or auto-clicking the UAC dialog. STIG, Microsoft baseline and CIS enable it.
- **Watch out for:** Some remote-control tools (certain VNC/RMM agents) cannot see or interact with the UAC prompt unless they run as SYSTEM.

<details><summary>Technical details</summary>

- Id: `security.uac.secure-desktop-prompt`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `PromptOnSecureDesktop` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000250/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Virtualize file and registry write failures

🟢 Safe · Basic level · takes effect at once

Redirects legacy apps' writes to protected file and registry locations into per-user virtualized stores (EnableVirtualization = 1).

- **Why you might want it:** Lets older applications run as a standard user without silently corrupting system-wide state or demanding elevation. STIG, Microsoft baseline and CIS enable it.

<details><summary>Technical details</summary>

- Id: `security.uac.virtualize-write-failures`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `EnableVirtualization` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000275/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Only elevate signed and validated executables

🔴 Breaking · Paranoid level · takes effect at once

Requires that any executable requesting elevation is signed and its signature validates (ValidateAdminCodeSignatures = 1).

- **Why you might want it:** Blocks elevation of unsigned or tampered binaries. This is a Paranoid-tier control because it also blocks legitimate unsigned tools.
- **Watch out for:** Breaks elevation of any unsigned installer or tool, including many open-source utilities, portable apps and developer builds.

<details><summary>Technical details</summary>

- Id: `security.uac.validate-admin-code-signatures`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `ValidateAdminCodeSignatures` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Do not enumerate administrator accounts on elevation

🟢 Safe · Basic level · takes effect at once

Stops the credential UI from listing administrator account names when a standard user elevates (EnumerateAdministrators = 0).

- **Why you might want it:** Not showing admin usernames removes free reconnaissance for an attacker at the elevation prompt. STIG, Microsoft baseline and CIS set it.

<details><summary>Technical details</summary>

- Id: `security.uac.hide-admin-enumeration`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\CredUI`, `EnumerateAdministrators` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000200/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Hide the password reveal button

🟢 Safe · Balanced level · takes effect at once

Removes the eye/reveal button from password fields (DisablePasswordReveal = 1) so entered passwords cannot be shown as plaintext.

- **Why you might want it:** Prevents shoulder-surfing of typed passwords. Microsoft baseline and CIS set it; low UX cost.
- **Watch out for:** Users can no longer un-mask a password field to check what they typed.

<details><summary>Technical details</summary>

- Id: `security.uac.disable-password-reveal`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\CredUI`, `DisablePasswordReveal` = `1` (Dword)
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Prevent security questions for local accounts

🟡 Caution · Balanced level · takes effect at once

Blocks the use of security questions as a recovery method for local accounts (NoLocalPasswordResetQuestions = 1).

- **Why you might want it:** Security questions are weak, guessable recovery factors. Microsoft baseline and CIS set it. Users must rely on other recovery methods.
- **Watch out for:** Users cannot set or use security questions to reset a local password and need another recovery method.

<details><summary>Technical details</summary>

- Id: `security.uac.disable-local-password-reset-questions`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `NoLocalPasswordResetQuestions` = `1` (Dword)
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Enable UAC Administrator protection (24H2+)

🟠 Advanced · Strict level · needs a restart of the PC

Selects the new "Admin Approval Mode with Administrator protection" type (TypeOfAdminApprovalMode = 2), giving each elevation a just-in-time, system-managed shadow admin token gated by Windows Hello.

- **Why you might want it:** Administrator protection removes the always-available admin token from the interactive session, so malware cannot silently reuse it. Rolled out on Windows 11 24H2/25H2; verify the feature is present on the build before applying.
- **Watch out for:** Elevated apps run under a separate system-managed admin profile, so per-user paths and HKCU state differ in the elevated context; some legacy admin tools and installers that assume the same profile break.
- **Watch out for:** Windows Hello is required to authorize each elevation prompt.

<details><summary>Technical details</summary>

- Id: `security.uac.administrator-protection`
- Changes: the whole PC
- For: build 26100 or later
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `TypeOfAdminApprovalMode` = `2` (Dword)
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/whats-new-windows-11-version-24h2>

</details>

### Credential and identity protection

#### Enable virtualization-based security (VBS)

🟠 Advanced · Balanced level · needs a restart of the PC

Turns on the hypervisor-backed secure environment (Secure Boot required) that isolates security features such as memory integrity and Credential Guard from the normal OS. Does not set the UEFI lock, so it can be reverted.

- **Why you might want it:** VBS is the foundation the Microsoft baseline and STIG build credential and code-integrity protection on. New Windows 11 22H2+ installs enable it on capable hardware; upgraded machines often lack it.
- **Watch out for:** Small performance cost, worse on older CPUs that lack MBEC/GMET hardware acceleration.
- **Watch out for:** Impairs older VirtualBox/VMware nested-virtualization paths and some anti-cheat or kernel drivers.
- **Watch out for:** Requiring platform security with DMA protection (value 3) silently disables VBS on machines without an IOMMU.

<details><summary>Technical details</summary>

- Id: `security.credentials.virtualization-based-security`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard`, `EnableVirtualizationBasedSecurity` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard`, `RequirePlatformSecurityFeatures` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000070/>

</details>

#### Enable memory integrity (HVCI)

🟠 Advanced · Balanced level · needs a restart of the PC

Turns on hypervisor-enforced code integrity (Core isolation > Memory integrity), which checks that kernel-mode code is signed and unmodified before it runs. Does not set the UEFI lock.

- **Why you might want it:** HVCI blocks a large class of kernel exploits and unsigned driver attacks; it is part of the Microsoft baseline and STIG. Needs VBS running underneath it.
- **Watch out for:** Unsigned or outdated drivers block enablement or cause a bugcheck; Windows lists the offending driver in the UI.
- **Watch out for:** Recovery from a boot failure may require a WinRE registry edit; a UEFI-locked variant needs Secure Boot disabled to recover.

<details><summary>Technical details</summary>

- Id: `security.credentials.memory-integrity`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity`, `Enabled` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000080/>

</details>

#### Enable kernel-mode hardware-enforced stack protection

🟠 Advanced · Balanced level · needs a restart of the PC

Turns on CET shadow stacks for kernel-mode code so return addresses cannot be silently overwritten by exploits. Requires memory integrity (HVCI) running and a CET-capable CPU.

- **Why you might want it:** Shadow stacks defeat a common ROP-style kernel exploitation technique. Windows enables it by default on new installs with capable hardware; there is no Group Policy surface, so it is set through the registry key the Windows Security toggle writes.
- **Watch out for:** Incompatible kernel drivers (older anti-cheat, some AV, virtual device drivers) can cause a bugcheck or make the feature refuse to enable; Windows Security shows the blocking driver.

<details><summary>Technical details</summary>

- Id: `security.credentials.kernel-shadow-stacks`
- Changes: the whole PC
- For: build 22621 or later
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\KernelShadowStacks`, `Enabled` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity>
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/exploit-protection-reference>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Enable Credential Guard (no UEFI lock)

🟠 Advanced · Strict level · needs a restart of the PC · **Draft**

Runs the LSA credential store inside the VBS-isolated environment (LSAIso) so domain and cached secrets cannot be read or replayed from LSASS. Uses the value that does not set a firmware lock, so it can be reverted. Enterprise and Education only.

- **Why you might want it:** Credential Guard is the primary defense against pass-the-hash and pass-the-ticket credential theft (Microsoft baseline, STIG CAT I, ACSC high priority). It requires VBS and Secure Boot and is only licensed on Enterprise/Education.
- **Watch out for:** Breaks Kerberos DES and unconstrained delegation, TGT extraction, and NTLMv1 (removed in 24H2 regardless).
- **Watch out for:** MS-CHAPv2 with saved domain credentials (PEAP-MSCHAPv2 Wi-Fi/VPN) prompts every time or fails; CredSSP credential delegation and third-party SSO that hooks LSA can break.
- **Watch out for:** Not supported on Exchange servers and offers no benefit on domain controllers.

<details><summary>Technical details</summary>

- Id: `security.credentials.credential-guard`
- Changes: the whole PC
- For: Enterprise, Education; build 22621 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard`, `LsaCfgFlags` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000075/>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Enable Credential Guard with UEFI lock

🔴 Breaking · Paranoid level · needs a restart of the PC · **Draft**

Enables Credential Guard and persists the setting in a UEFI variable so it cannot be turned off remotely by simply clearing the registry. Enterprise and Education only. Disabling it later requires firmware access.

- **Why you might want it:** The UEFI-locked variant is the Microsoft baseline recommendation for high-assurance devices because malware or a rushed rollback cannot silently disable credential isolation. It requires VBS and Secure Boot and is only licensed on Enterprise/Education.
- **Watch out for:** All of the Credential Guard breakage (NTLMv1, Kerberos DES, unconstrained delegation, MS-CHAPv2 saved credentials, CredSSP, LSA-hooking SSO).
- **Watch out for:** The UEFI lock requires firmware access and the LSA opt-out tool to disable Credential Guard later.

<details><summary>Technical details</summary>

- Id: `security.credentials.credential-guard-uefi-lock`
- Changes: the whole PC
- For: Enterprise, Education; build 22621 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard`, `LsaCfgFlags` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000075/>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Disable WDigest clear-text credential caching

🟢 Safe · Basic level · takes effect at once

Sets UseLogonCredential to 0 so the legacy WDigest provider does not keep clear-text passwords in LSASS memory. This is the safe default on Windows 8.1 and later, pinned explicitly.

- **Why you might want it:** When WDigest caches plain-text credentials, a memory dump of LSASS yields passwords directly (a favorite of Mimikatz). Disabled by default on Windows 11; setting 0 keeps it that way even if something re-enables it.

<details><summary>Technical details</summary>

- Id: `security.credentials.wdigest-cleartext`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest`, `UseLogonCredential` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000038/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Block custom SSPs and APs from loading into LSASS

🟡 Caution · Balanced level · needs a restart of the PC

Sets AllowCustomSSPsAPs to 0 so third-party security support providers and authentication packages cannot load into the LSA process.

- **Why you might want it:** Custom SSPs/APs are a classic credential-theft persistence mechanism; the Microsoft 22H2 baseline disables them. Legitimate third-party providers are rare on standalone Windows 11.
- **Watch out for:** Third-party security support providers and authentication packages (some SSO, smart-card middleware, legacy AV) fail to load.

<details><summary>Technical details</summary>

- Id: `security.credentials.custom-ssp-ap`
- Changes: the whole PC
- For: build 22621 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `AllowCustomSSPsAPs` = `0` (Dword)
- Source: <https://techcommunity.microsoft.com/category/security-baselines/discussions/security-baselines>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Set LAN Manager authentication level to NTLMv2 only

🟡 Caution · Basic level · takes effect at once

Sets LmCompatibilityLevel to 5 so the machine sends only NTLMv2 and refuses inbound LM and NTLMv1 authentication. Windows 11 defaults to 3 (send NTLMv2 only) but still accepts weaker inbound protocols.

- **Why you might want it:** LM and NTLMv1 are trivially crackable and enable relay attacks; the STIG rates this CAT I. Level 5 additionally refuses weak inbound authentication to the local SMB server and services.
- **Watch out for:** Breaks inbound authentication from very old clients (Windows XP/2003, some ancient NAS or printers) that only speak LM/NTLMv1; outbound authentication is unaffected.

<details><summary>Technical details</summary>

- Id: `security.credentials.lan-manager-auth-level`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `LmCompatibilityLevel` = `5` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000205/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Do not store the LAN Manager hash

🟢 Safe · Basic level · takes effect at once

Sets NoLMHash to 1 so Windows never stores the weak LM hash of account passwords. This is the Windows 11 default, pinned explicitly.

- **Why you might want it:** The LM hash is easily cracked; not storing it removes a credential-theft target. The STIG rates it CAT I. Default is already 1.

<details><summary>Technical details</summary>

- Id: `security.credentials.no-lm-hash`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `NoLMHash` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000195/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Require NTLMv2 and 128-bit NTLM session security

🟡 Caution · Basic level · takes effect at once

Sets NTLMMinClientSec and NTLMMinServerSec to 0x20080000 (537395200) so both the NTLM client and server require NTLMv2 session security and 128-bit encryption.

- **Why you might want it:** Without a minimum, NTLM can negotiate down to weak session security; the Microsoft baseline and STIG require NTLMv2 plus 128-bit. Legacy apps that negotiate without these are very rare on Windows 11.
- **Watch out for:** Breaks legacy applications that negotiate NTLM without 128-bit or NTLMv2 session security (very rare on Windows 11).

<details><summary>Technical details</summary>

- Id: `security.credentials.ntlm-min-session-security`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0`, `NTLMMinClientSec` = `537395200` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0`, `NTLMMinServerSec` = `537395200` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000215/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Limit blank-password accounts to console logon

🟢 Safe · Basic level · takes effect at once

Sets LimitBlankPasswordUse to 1 so local accounts with a blank password can only be used at the physical console, never over the network. This is the Windows 11 default, pinned explicitly.

- **Why you might want it:** Prevents a blank-password local account from being used for remote logon; the STIG and CIS require it. Default is already 1.

<details><summary>Technical details</summary>

- Id: `security.credentials.limit-blank-password-use`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `LimitBlankPasswordUse` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000015/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Block Microsoft accounts for logon (organizational profiles)

🔴 Breaking · Strict level · takes effect at once · **Draft**

Sets NoConnectedUser to 3 and DisableUserAuth to 1 so users cannot add or sign in with a consumer Microsoft account and consumer MSA authentication is blocked. Scoped to Enterprise/Education; never applied on a Home preset.

- **Why you might want it:** Organizations that require domain or Entra identities disable consumer Microsoft accounts to keep credentials and data under management (Microsoft baseline, STIG). On personal PCs this breaks core Microsoft sign-in, so it is limited to managed editions.
- **Watch out for:** Breaks Microsoft account sign-in, Microsoft Store purchases, Xbox, and personal OneDrive.
- **Watch out for:** Should never be applied on a Home/personal preset; see the privacy documentation cross-reference.

<details><summary>Technical details</summary>

- Id: `security.identity.block-microsoft-accounts`
- Changes: the whole PC
- For: Enterprise, Education
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `NoConnectedUser` = `3` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\MicrosoftAccount`, `DisableUserAuth` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000005/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Disable PKU2U online-identity authentication

🟡 Caution · Balanced level · takes effect at once

Sets AllowOnlineID to 0 so this computer does not accept PKU2U authentication requests that use online identities.

- **Why you might want it:** PKU2U lets unmanaged peer devices authenticate to each other with online identities, which the baseline and STIG disable on managed machines. On Entra-joined or Microsoft-account workgroup PCs this is used for peer RDP/SMB, so it should be reviewed there rather than blindly enforced.
- **Watch out for:** Breaks peer authentication between Entra-joined or Microsoft-account devices (for example RDP or SMB to another Entra-joined PC using Entra credentials).

<details><summary>Technical details</summary>

- Id: `security.credentials.pku2u-online-id`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\pku2u`, `AllowOnlineID` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000185/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Allow delegation of non-exportable credentials (Remote Credential Guard)

🟢 Safe · Balanced level · takes effect at once

Sets AllowProtectedCreds to 1 so this RDP host permits the safer Remote Credential Guard and Restricted Admin delegation modes that never send reusable credentials to the remote session.

- **Why you might want it:** Enabling protected-credential delegation lets RDP sessions avoid exposing passwords on the remote host, mitigating credential theft from compromised servers. No downside on standalone machines.

<details><summary>Technical details</summary>

- Id: `security.credentials.allow-protected-creds`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\CredentialsDelegation`, `AllowProtectedCreds` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000068/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Harden credential delegation and Encryption Oracle Remediation

🟡 Caution · Balanced level · takes effect at once

Sets AllowDefaultCredentials to 0 so default credentials are not delegated, and AllowEncryptionOracle to 0 (Force Updated Clients) so CredSSP refuses to talk to hosts missing the CVE-2018-0886 patch.

- **Why you might want it:** Delegating default credentials and permitting the CredSSP encryption oracle both enable credential theft and man-in-the-middle attacks; the Microsoft baseline sets Encryption Oracle Remediation to Force Updated Clients.
- **Watch out for:** Encryption Oracle Remediation set to Force Updated Clients blocks CredSSP (for example RDP) to hosts that never received the 2018 CVE-2018-0886 update.

<details><summary>Technical details</summary>

- Id: `security.credentials.credential-delegation`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\CredentialsDelegation`, `AllowDefaultCredentials` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\CredSSP\Parameters`, `AllowEncryptionOracle` = `0` (Dword)
- Source: <https://github.com/scipag/HardeningKitty>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Apply UAC token filtering to local accounts over the network

🟡 Caution · Balanced level · takes effect at once

Sets LocalAccountTokenFilterPolicy to 0 so local administrator accounts receive a filtered (standard-user) token when logging on over the network. This is the Windows default; value 1 is a pass-the-hash enabler.

- **Why you might want it:** Leaving local admins with a full remote token makes pass-the-hash lateral movement trivial; the Microsoft baseline, STIG and CIS enforce token filtering. Many RMM and home-lab tools set 1, so a value of 1 should be flagged as a finding.
- **Watch out for:** Breaks remote administration that relies on a local admin account (PsExec, WinRM, admin$ shares) — common in RMM and home-lab workflows that intentionally set the value to 1.

<details><summary>Technical details</summary>

- Id: `security.credentials.local-account-token-filter`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `LocalAccountTokenFilterPolicy` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000037/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Disable MPR credential notifications to network providers

🟡 Caution · Balanced level · takes effect at once

Sets EnableMPR to 0 so the Multiple Provider Router does not forward logon credential notifications to registered network providers.

- **Why you might want it:** MPR notifications let a rogue network provider harvest credentials at logon; the Microsoft 23H2 baseline disables them.
- **Watch out for:** Third-party network providers that rely on MPR credential notifications (some legacy SSO, password-sync or file-sync clients) stop receiving logon notifications.

<details><summary>Technical details</summary>

- Id: `security.credentials.mpr-notifications`
- Changes: the whole PC
- For: build 22621 or later
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`, `EnableMPR` = `0` (Dword)
- Source: <https://techcommunity.microsoft.com/category/security-baselines/discussions/security-baselines>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Do not store passwords for network authentication

🔴 Breaking · Paranoid level · takes effect at once

Sets DisableDomainCreds to 1 so Windows will not save passwords or credentials for network authentication in Credential Manager.

- **Why you might want it:** Stored network credentials can be extracted and replayed; refusing to store them removes that target. This is a high-impact hardening reserved for the strictest profile.
- **Watch out for:** Breaks Credential Manager for domain and network credentials: saved mapped-drive passwords, saved RDP credentials, and some application SSO; users must re-enter passwords each session.

<details><summary>Technical details</summary>

- Id: `security.credentials.no-network-credential-storage`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `DisableDomainCreds` = `1` (Dword)
- Source: <https://github.com/scipag/HardeningKitty>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Harden Windows Hello anti-spoofing and PIN length

🟡 Caution · Balanced level · takes effect at once

Enables enhanced anti-spoofing for facial recognition (EnhancedAntiSpoofing=1) and sets a minimum Hello PIN length of 6, strengthening the local biometric and PIN sign-in.

- **Why you might want it:** Enhanced anti-spoofing rejects photo-based facial-recognition attacks and a 6-digit minimum PIN resists guessing; both are recommended by the Microsoft baseline, STIG and ACSC. Requiring a TPM (a stricter option) is left out of this baseline entry because it blocks Hello on machines without one.
- **Watch out for:** Enhanced anti-spoofing disables Windows Hello Face on cameras that lack IR/liveness support.
- **Watch out for:** A minimum PIN length of 6 forces users whose PIN is shorter to reset it.

<details><summary>Technical details</summary>

- Id: `security.identity.windows-hello-hardening`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Biometrics\FacialFeatures`, `EnhancedAntiSpoofing` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\PassportForWork\PINComplexity`, `MinimumPINLength` = `6` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000195/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Enable LSA protection (RunAsPPL)

🟡 Caution · Balanced level · needs a restart of the PC

Runs the Local Security Authority as a protected process so unsigned code cannot inject into it or read credentials from its memory. Uses the value that does not set a UEFI lock, so it can be reverted.

- **Why you might want it:** Mitigates credential dumping (Mirror of Microsoft Security Baseline and STIG). Windows 11 22H2+ enables it on new installs; upgraded machines often lack it.
- **Watch out for:** Unsigned or improperly signed LSA plug-ins, authentication packages and some third-party credential providers fail to load until updated.

<details><summary>Technical details</summary>

- Id: `security.credentials.lsa-protection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `RunAsPPL` = `2` (Dword)
- Source: <https://learn.microsoft.com/windows-server/security/credentials-protection-and-management/configuring-additional-lsa-protection>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-localsecurityauthority>

</details>

### Microsoft Defender

#### Ensure Microsoft Defender real-time protection is on

🟢 Safe · Basic level · takes effect at once · **Draft**

Pins Microsoft Defender Antivirus real-time protection, behavior monitoring, on-access (IOAV) scanning and script scanning to the enabled state.

- **Why you might want it:** Real-time protection is the core of Defender. Setting the Disable\* preferences to 0 keeps protection on even if another tool tried to turn it off. Never disabled here; the engine refuses a value that would turn protection off.
- **Watch out for:** No effect when a third-party antivirus is registered as active; Defender then runs in passive mode.

<details><summary>Technical details</summary>

- Id: `security.defender.real-time-protection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `DisableRealtimeMonitoring` = `False`
- Microsoft Defender: `DisableBehaviorMonitoring` = `False`
- Microsoft Defender: `DisableIOAVProtection` = `False`
- Microsoft Defender: `DisableScriptScanning` = `False`
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-00-000045/>

</details>

#### Defender cloud protection: advanced MAPS, block at first sight

🟡 Caution · Basic level · takes effect at once

Sets cloud-delivered protection (MAPS) reporting to Advanced, keeps Block at First Sight on, and extends the cloud check timeout to 50 seconds.

- **Why you might want it:** Cloud-delivered protection is required by several ASR rules (obfuscated scripts, prevalence/age, ransomware) and greatly improves detection of new threats. The 50-second extended timeout lets the cloud finish verdicts before a file runs.
- **Watch out for:** Sends file metadata and URLs to the Microsoft cloud, a privacy trade-off.
- **Watch out for:** No effect unless Defender is the active antivirus.

<details><summary>Technical details</summary>

- Id: `security.defender.cloud-protection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `MAPSReporting` = `2`
- Microsoft Defender: `DisableBlockAtFirstSeen` = `False`
- Microsoft Defender: `CloudExtendedTimeout` = `50`
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/specify-cloud-protection-level-microsoft-defender-antivirus>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Defender cloud-delivered protection block level: High

🟡 Caution · Balanced level · takes effect at once

Raises the cloud block level to High, so Defender is more aggressive about blocking rare or suspicious files based on cloud reputation.

- **Why you might want it:** High is the Microsoft baseline value. It blocks more unknown files at the cost of more false positives on rare or unsigned software; the higher levels (High+, Zero tolerance) are reserved for stricter profiles.
- **Watch out for:** More false positives on rare, new or unsigned software; developer and line-of-business machines may need exclusions.

<details><summary>Technical details</summary>

- Id: `security.defender.cloud-block-level-high`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `CloudBlockLevel` = `2`
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/specify-cloud-protection-level-microsoft-defender-antivirus>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Defender: submit safe samples automatically

🟡 Caution · Balanced level · takes effect at once

Sets sample submission to send safe samples automatically (value 1), rather than always prompting, never sending, or sending all files.

- **Why you might want it:** Sending safe samples improves detection of novel malware while excluding documents by design. Authored as an explicit choice at Balanced so privacy-leaning profiles can switch it to never send.
- **Watch out for:** Uploads binaries considered safe samples to Microsoft; documents are excluded from automatic submission at this level.

<details><summary>Technical details</summary>

- Id: `security.defender.submit-samples-safe`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `SubmitSamplesConsent` = `1`
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/specify-cloud-protection-level-microsoft-defender-antivirus>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Enable Defender potentially unwanted application (PUA) blocking

🟡 Caution · Basic level · takes effect at once

Turns on Defender PUA protection in block mode and enables the matching PUA blocking in Microsoft Edge SmartScreen.

- **Why you might want it:** PUA protection blocks bundleware, adware, crypto-miners and some remote-admin tools that are not outright malware. Users can still allow individual detections.
- **Watch out for:** May flag bundleware, adware, crypto-miners, some remote-admin tools and cracks as unwanted; the user can allow individual detections.

<details><summary>Technical details</summary>

- Id: `security.defender.pua-protection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `PUAProtection` = `1`
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Defender network protection (audit)

🟡 Caution · Balanced level · takes effect at once

Enables network protection in audit mode, logging (event 1125) when any process connects to a low-reputation domain or IP without blocking it.

- **Why you might want it:** Network protection extends SmartScreen-style web/IP reputation to every process, not just Edge. Audit first to measure impact before switching to block.
- **Watch out for:** Audit mode only logs (event 1125); nothing is blocked. Used to measure impact before enabling block.

<details><summary>Technical details</summary>

- Id: `security.defender.network-protection-audit`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `EnableNetworkProtection` = `2`
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Defender network protection (block)

🟠 Advanced · Strict level · takes effect at once

Enables network protection in block mode, blocking (event 1126) any process from reaching low-reputation domains and IP addresses.

- **Why you might want it:** Blocking low-reputation destinations for all applications stops many phishing, C2 and drive-by connections. Deploy after the audit variant confirms no legitimate breakage.
- **Watch out for:** Blocks low-reputation domains and IPs for all applications; can block legitimate sites, APIs and captive portals, and conflicts with some VPN filter drivers.

<details><summary>Technical details</summary>

- Id: `security.defender.network-protection-block`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `EnableNetworkProtection` = `1`
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Controlled folder access (audit)

🟡 Caution · Balanced level · takes effect at once

Enables controlled folder access in audit mode, logging (event 1124) when an untrusted application would write to a protected folder without blocking it.

- **Why you might want it:** Controlled folder access guards Documents, Pictures, Desktop and similar folders against ransomware. Audit first because the block mode is high-friction.
- **Watch out for:** Audit mode only logs (event 1124); no writes are blocked.

<details><summary>Technical details</summary>

- Id: `security.defender.controlled-folder-access-audit`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `EnableControlledFolderAccess` = `2`
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Controlled folder access (block)

🟠 Advanced · Strict level · takes effect at once

Enables controlled folder access in block mode, blocking (event 1123) untrusted applications from writing to protected folders.

- **Why you might want it:** Block mode stops ransomware and other untrusted apps from modifying user data folders. Ship an allow-list UI, because any app not on Microsoft's trusted list is blocked.
- **Watch out for:** High friction: any application not on Microsoft's trusted list is blocked from writing to Documents, Pictures, Desktop, Videos, Music and Favorites (game saves, backup/sync agents, developer tools, scanners). Needs an allow-list.

<details><summary>Technical details</summary>

- Id: `security.defender.controlled-folder-access-block`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `EnableControlledFolderAccess` = `1`
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Defender scan coverage: removable drives, archives, email

🟡 Caution · Balanced level · takes effect at once

Enables scanning of removable drives, archives and email, and requires a signature check before running a scan.

- **Why you might want it:** By default Defender skips removable drives and email during scheduled scans. Enabling this coverage catches malware on USB media and in mail stores.
- **Watch out for:** Scanning removable drives slows USB copies; email scanning adds overhead.

<details><summary>Technical details</summary>

- Id: `security.defender.scan-options`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Microsoft Defender: `DisableRemovableDriveScanning` = `False`
- Microsoft Defender: `DisableArchiveScanning` = `False`
- Microsoft Defender: `DisableEmailScanning` = `False`
- Microsoft Defender: `CheckForSignaturesBeforeRunningScan` = `True`
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

### Attack surface reduction

#### ASR: block abuse of exploited vulnerable signed drivers

🟡 Caution · Basic level · takes effect at once

Attack Surface Reduction rule that blocks writing known-vulnerable signed drivers to disk.

- **Why you might want it:** Stops bring-your-own-vulnerable-driver attacks at the point the driver is written. Complements the vulnerable-driver blocklist and WDAC. Very low breakage, so applied in block mode from Basic.
- **Watch out for:** Blocks writing known-vulnerable signed drivers to disk; already-loaded drivers are unaffected. Complements the vulnerable-driver blocklist and WDAC.

<details><summary>Technical details</summary>

- Id: `security.asr.vulnerable-drivers`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `56a863a9-875e-4185-98a7-b882c64b5ce5` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block credential theft from LSASS

🟡 Caution · Basic level · takes effect at once

Attack Surface Reduction rule that blocks processes from reading credential material out of LSASS memory.

- **Why you might want it:** Stops classic credential-dumping tools such as Mimikatz. Audit mode is very noisy, so this ships in block mode; it is largely redundant when LSA protection (RunAsPPL) is already on.
- **Watch out for:** Noisy in audit mode (many benign LSASS handle opens); blocks memory reads, not process launch. Incompatible with Quest DirSync password sync. Largely redundant when LSA protection (RunAsPPL) is already enabled.

<details><summary>Technical details</summary>

- Id: `security.asr.lsass`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `9e6c4e1f-7d60-472f-ba1a-a39ef669e4b2` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block persistence through WMI event subscription (audit)

🟠 Advanced · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks malware from establishing persistence via permanent WMI event subscriptions. Applied in audit mode first.

- **Why you might want it:** Permanent WMI event subscriptions are a stealthy persistence technique. Configuration Manager and some management/backup agents also use WMI subscriptions, so this is audited before any block.
- **Watch out for:** Audited first because Configuration Manager (ConfigMgr/SCCM) relies heavily on WMI; monitoring, backup and OEM agents using permanent WMI event subscriptions can break in block mode.

<details><summary>Technical details</summary>

- Id: `security.asr.wmi-persistence`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `e6db77e5-3df2-4cf1-b95a-636979351e5b` = `2` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block Adobe Reader from creating child processes

🟡 Caution · Basic level · takes effect at once

Attack Surface Reduction rule that blocks Adobe Reader from spawning child processes.

- **Why you might want it:** Malicious PDFs commonly abuse Reader to launch payloads. Blocking child processes stops that path with low breakage.
- **Watch out for:** Breaks Adobe Reader plug-ins or updates that spawn child processes (rare).

<details><summary>Technical details</summary>

- Id: `security.asr.adobe-reader-child`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `7674ba52-37eb-4a4f-a9a1-f0f9a1619a2c` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block Office apps from creating child processes

🟠 Advanced · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks all Office applications from spawning child processes.

- **Why you might want it:** Macro malware routinely launches cmd or PowerShell from Office. This is one of the most valuable ASR rules, but also the one most often needing per-app exclusions, so it ships at Balanced.
- **Watch out for:** Blocks Office macros and add-ins that launch cmd, PowerShell or other applications; the most common rule needing per-app exclusions. Enforced only when Office is installed under Program Files.

<details><summary>Technical details</summary>

- Id: `security.asr.office-child-process`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `d4f940ab-401b-4efc-aadc-ad5f3c50688a` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block executable content from email and webmail

🟡 Caution · Basic level · takes effect at once

Attack Surface Reduction rule that blocks running executable content dropped from an email client or webmail.

- **Why you might want it:** Stops users from directly executing attachments (.exe/.dll/.ps1/.vbs/.js) out of Outlook or webmail. Low breakage, because saving to disk and running with SmartScreen still works.
- **Watch out for:** Blocks running executable content directly from Outlook or webmail; users can still save to disk and run with SmartScreen.

<details><summary>Technical details</summary>

- Id: `security.asr.email-executable`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `be9ba2d9-53ea-4cdc-84e5-9b1eeee46550` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block untrusted executables by prevalence, age or trust (audit)

🟠 Advanced · Strict level · takes effect at once

Attack Surface Reduction rule that blocks executables that fail a prevalence, age or trusted-list check. Applied in audit mode first.

- **Why you might want it:** Blocks brand-new, rare or unsigned executables, a strong ransomware and commodity-malware control. It is high breakage for developers and line-of-business software, so it is audited before any block and left out of the Microsoft baseline.
- **Watch out for:** High breakage for developers and line-of-business software: new, unsigned or low-prevalence executables are blocked. Audited first; requires cloud protection.

<details><summary>Technical details</summary>

- Id: `security.asr.executable-prevalence`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `01443614-cd74-433a-b99e-2ecdc07bfc25` = `2` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/specify-cloud-protection-level-microsoft-defender-antivirus>

</details>

#### ASR: block execution of potentially obfuscated scripts

🟡 Caution · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks execution of scripts Defender judges to be potentially obfuscated.

- **Why you might want it:** Obfuscation is a hallmark of malicious scripts. Requires AMSI and cloud protection; can false-positive on minified or packed legitimate scripts, so it ships at Balanced.
- **Watch out for:** False positives on minified or packed legitimate scripts (some installers, PowerShell modules, build scripts). Requires AMSI and cloud protection.

<details><summary>Technical details</summary>

- Id: `security.asr.obfuscated-scripts`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `5beb7efe-fd9a-4556-801d-275e5ffc04cc` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/specify-cloud-protection-level-microsoft-defender-antivirus>

</details>

#### ASR: block JS/VBScript from launching downloaded executables

🟡 Caution · Basic level · takes effect at once

Attack Surface Reduction rule that blocks JavaScript and VBScript from launching downloaded executable content.

- **Why you might want it:** A common drive-by and phishing technique is a script that downloads and runs a payload. Blocking that chain stops it with low breakage.
- **Watch out for:** Blocks JavaScript/VBScript that downloads and launches executables; rare line-of-business installers can break.

<details><summary>Technical details</summary>

- Id: `security.asr.script-launch-executable`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `d3e037e1-3eb8-44c8-a917-57927947596d` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block Office apps from creating executable content

🟡 Caution · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks Office applications from writing executable files or scripts to disk.

- **Why you might want it:** Malicious macros often drop payloads to disk. Blocking that is effective and not affected by where Office is installed, so it ships at Balanced.
- **Watch out for:** Blocks Office macros/add-ins writing executables or scripts to disk.

<details><summary>Technical details</summary>

- Id: `security.asr.office-executable-content`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `3b576869-a4ec-4529-8536-b80a7769e899` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block Office apps from injecting into other processes

🟠 Advanced · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks Office applications from injecting code into other processes.

- **Why you might want it:** Process injection lets macro malware run inside a trusted process. Blocking it is strong, but it conflicts with a few security products and needs an Office restart, so it ships at Balanced with a compatibility check.
- **Watch out for:** Incompatible with BeyondTrust Privilege Guard (pre-September 2024 platform) and Heimdal; requires an Office restart. Skip if those products are present.

<details><summary>Technical details</summary>

- Id: `security.asr.office-injection`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `75668c1f-73b5-4cf0-bb93-3ecf5cb7cc84` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block Office communication apps from creating child processes

🟠 Advanced · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks Office communication applications (such as Outlook) from spawning child processes.

- **Why you might want it:** Blocks Outlook from launching payloads. Some legitimate Outlook add-ins launch helper processes, so it ships at Balanced.
- **Watch out for:** Breaks Outlook add-ins that launch helper processes (document-management, CRM, PDF and print plug-ins). Enforced only for Program Files installs.

<details><summary>Technical details</summary>

- Id: `security.asr.office-comm-child`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `26190899-1602-49e8-8b27-eb1d0a1ce869` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block process creation from PsExec and WMI commands (audit)

🟠 Advanced · Strict level · takes effect at once

Attack Surface Reduction rule that blocks process creation originating from PsExec and WMI commands. Applied in audit mode first.

- **Why you might want it:** Lateral movement frequently uses PsExec and remote WMI to create processes. This rule is high impact for management tooling, so it is audited first and not enabled in block until Paranoid.
- **Watch out for:** Audited first: do not enable in block on ConfigMgr-managed devices (the client uses WMI). Breaks PsExec-based deployment, many RMM tools and remote WMI process creation.

<details><summary>Technical details</summary>

- Id: `security.asr.psexec-wmi`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `d1e49aac-8f56-4280-b9ba-993a6d77406c` = `2` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block rebooting the machine into Safe Mode

🟡 Caution · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks configuring a Safe Mode reboot via bcdedit or bootcfg.

- **Why you might want it:** Some malware reboots into Safe Mode to evade security tooling that does not run there. Safe Mode stays reachable via WinRE or Shift-restart.
- **Watch out for:** Blocks bcdedit/bootcfg from scheduling a Safe Mode boot; Safe Mode remains reachable via WinRE or Shift-restart. Some AV-removal and imaging tools fail. No user notification.

<details><summary>Technical details</summary>

- Id: `security.asr.safe-mode-reboot`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `33ddedf1-c6e0-47cb-833e-de6133960387` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>

</details>

#### ASR: block untrusted, unsigned processes that run from USB

🟡 Caution · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks untrusted and unsigned processes from running directly off USB or SD media.

- **Why you might want it:** Removable media is a common malware vector. Copying a file to a local disk and running it there is still allowed, so breakage is limited to portable apps run in place.
- **Watch out for:** Blocks untrusted, unsigned processes running directly from USB/SD media (portable apps); copying to a local disk and running is still allowed.

<details><summary>Technical details</summary>

- Id: `security.asr.usb-untrusted`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `b2b3f03d-6a65-4f7b-a9c7-1c7ef74a9ba4` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: block use of copied or impersonated system tools

🟡 Caution · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks running renamed or copied Windows system binaries.

- **Why you might want it:** Attackers copy or rename tools such as cmd.exe or powershell.exe to dodge detection. Blocking impersonated system tools closes that gap.
- **Watch out for:** Blocks renamed or copied Windows binaries (e.g. a copy of cmd.exe or powershell.exe); some IT toolkits ship such copies.

<details><summary>Technical details</summary>

- Id: `security.asr.copied-system-tools`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `c0033c00-d16d-4114-a5a0-dc9b3a7d2ceb` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>

</details>

#### ASR: block Win32 API calls from Office macros

🟡 Caution · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks Office VBA macros from calling Win32 APIs.

- **Why you might want it:** Malicious macros use Win32 API declarations to reach OS functionality directly. Blocking those calls stops a common shellcode path; only legacy macros that declare Win32 APIs are affected.
- **Watch out for:** Legacy VBA macros that declare Win32 APIs (Declare statements) fail; rare.

<details><summary>Technical details</summary>

- Id: `security.asr.office-macro-win32`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `92e97fa1-2edf-4476-bdd6-9dd0b4dddc7b` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>

</details>

#### ASR: use advanced protection against ransomware

🟡 Caution · Balanced level · takes effect at once

Attack Surface Reduction rule that blocks unknown or low-reputation files resembling ransomware, using cloud reputation.

- **Why you might want it:** Adds a cloud-backed ransomware-specific verdict on top of the other rules. May block internal builds until their reputation grows, so it ships at Balanced and needs cloud protection.
- **Watch out for:** Blocks unknown or low-reputation files resembling ransomware; may block internal builds until their reputation grows. Requires cloud protection.

<details><summary>Technical details</summary>

- Id: `security.asr.ransomware`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows Defender\Windows Defender Exploit Guard\ASR\Rules`, `c1db55ab-c21a-4637-bb3f-a12568109d35` = `1` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-reference>
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/specify-cloud-protection-level-microsoft-defender-antivirus>

</details>

### Exploit and app control

#### Disable Sudo for Windows

🟢 Safe · Basic level · takes effect at once

Sets the Sudo for Windows policy to Disabled so the sudo command cannot elevate from the console. Sudo is off by default; this pins the disabled state against later changes.

- **Why you might want it:** Sudo's inline and input-closed modes let an unelevated process drive the elevated one through the shared console, a privilege-escalation vector Microsoft documents. The 24H2 security baseline sets it Disabled.
- **Watch out for:** Developers who use sudo to elevate in place lose that convenience; the forceNewWindow mode (value 1) is the safer alternative if it is required.

<details><summary>Technical details</summary>

- Id: `security.feature.disable-sudo`
- Changes: the whole PC
- For: build 26100 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Sudo`, `Enabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/advanced-settings/sudo/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Enforce SEHOP (Structured Exception Handling Overwrite Protection)

🟢 Safe · Basic level · needs a restart of the PC

Pins the system-wide SEHOP kernel mitigation on, which validates the exception-handler chain to block SEH-overwrite exploits.

- **Why you might want it:** SEHOP defeats a classic stack-based exploit technique. It is on by default on 64-bit Windows 11; this pins DisableExceptionChainValidation to 0 so it cannot be silently turned off. The STIG rates a missing SEHOP setting CAT I.

<details><summary>Technical details</summary>

- Id: `security.exploit.enable-sehop`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\kernel`, `DisableExceptionChainValidation` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-00-000150/>
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/exploit-protection-reference>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Keep DEP, heap-termination and safe shell-protocol handling on for Explorer

🟢 Safe · Basic level · needs File Explorer restarted

Ensures File Explorer keeps Data Execution Prevention on, terminates on heap corruption, and does not use the legacy pre-XP-SP2 shell-protocol behavior.

- **Why you might want it:** These policies pin Explorer's built-in exploit mitigations to their safe defaults. Mirrors the Microsoft baseline and STIG WN11-CC-000215/000220/000225.

<details><summary>Technical details</summary>

- Id: `security.exploit.explorer-mitigations`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Explorer`, `NoDataExecutionPrevention` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Explorer`, `NoHeapTerminationOnCorruption` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer`, `PreXPSP2ShellProtocolBehavior` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000215/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Require Microsoft-signed DLLs in svchost.exe

🟡 Caution · Balanced level · needs a restart of the PC

Turns on the svchost.exe mitigation policy so service-host processes only load Microsoft-signed DLLs and enforce ACG/CFG.

- **Why you might want it:** Blocks unsigned code injection into shared service-host processes. Recommended by the Microsoft Security Guide and CIS; off by default.
- **Watch out for:** Third-party services hosted in svchost.exe that ship unsigned DLLs (some legacy VPN or print-monitor services) fail to start.

<details><summary>Technical details</summary>

- Id: `security.exploit.svchost-mitigation-policy`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SCMConfig`, `EnableSvchostMitigationPolicy` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://github.com/scipag/HardeningKitty>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Audit loading of untrusted (non-system) fonts

🟠 Advanced · Strict level · needs a restart of the PC

Logs, without blocking, any process that loads a font from outside %windir%\\Fonts, so you can measure impact before enforcing a block.

- **Why you might want it:** Audit-first step for the untrusted-font mitigation. Off by default; pair with the block variant after confirming nothing legitimate is flagged.
- **Watch out for:** Audit-only: applications that load fonts from outside the system Fonts folder are logged (Win32k audit events) but not blocked; use this to preview compatibility before applying the Paranoid block variant.

<details><summary>Technical details</summary>

- Id: `security.exploit.audit-untrusted-fonts`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\MitigationOptions`, `MitigationOptions_FontBocking` = `2000000000000` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/exploit-protection-reference>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Block loading of untrusted (non-system) fonts

🔴 Breaking · Paranoid level · needs a restart of the PC

Prevents processes from loading fonts outside %windir%\\Fonts, closing a historical font-parsing exploit surface.

- **Why you might want it:** Enforcement mode for untrusted-font blocking. Font parsing moved to user mode long ago, so value is limited while breakage can be high; audit first. Off by default.
- **Watch out for:** Applications that load their own fonts from outside the system Fonts folder (many design, PDF and publishing tools) break.

<details><summary>Technical details</summary>

- Id: `security.exploit.block-untrusted-fonts`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\MitigationOptions`, `MitigationOptions_FontBocking` = `1000000000000` (Sz)
- Source: <https://learn.microsoft.com/en-us/defender-endpoint/exploit-protection-reference>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Turn on SmartScreen for the shell and block bypass

🟡 Caution · Basic level · takes effect at once

Enables Windows Defender SmartScreen for Explorer and sets it to Block so users cannot click Run anyway on unrecognized downloads.

- **Why you might want it:** SmartScreen checks the reputation of downloaded executables. Block (Warn and prevent bypass) mirrors the Microsoft baseline and STIG WN11-CC-000210.
- **Watch out for:** Unknown-reputation downloads are blocked outright; users must unblock trusted files via the file's Properties or Unblock-File.
- **Watch out for:** File names, hashes and URLs are sent to Microsoft for reputation checks.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.smartscreen-shell-block`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `EnableSmartScreen` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `ShellSmartScreenLevel` = `Block` (Sz)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000210/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Enforce SmartScreen in Microsoft Edge without override

🟡 Caution · Balanced level · takes effect at once

Turns on Edge SmartScreen and its potentially-unwanted-app blocking, and removes the user's ability to override SmartScreen warnings for sites and downloads.

- **Why you might want it:** Mirrors the Microsoft Edge security baseline and STIG WN11-CC-000230/000235/000238.
- **Watch out for:** Users can no longer click through SmartScreen warnings in Edge to open flagged sites or keep flagged downloads.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.edge-smartscreen`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `SmartScreenEnabled` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `SmartScreenPuaEnabled` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `PreventSmartScreenPromptOverride` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `PreventSmartScreenPromptOverrideForFiles` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Edge`, `SmartScreenForTrustedDownloadsEnabled` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000230/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Always preserve Mark-of-the-Web zone information

🟢 Safe · Basic level · takes effect at once

Forces the Attachment Manager to keep zone-identifier (Mark-of-the-Web) metadata on files saved from the internet, so SmartScreen, Office Protected View and macro blocking keep working.

- **Why you might want it:** Mark-of-the-Web is what lets Windows and Office treat downloaded files as untrusted. Preserved by default; this policy prevents it being turned off so downloaded files stay marked.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.preserve-mark-of-the-web`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Attachments`, `SaveZoneInformation` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Disable the App Installer ms-appinstaller: protocol

🟡 Caution · Basic level · takes effect at once

Blocks the ms-appinstaller: URL scheme, plus experimental features and hash override, so web pages cannot one-click-install MSIX/AppX packages.

- **Why you might want it:** The ms-appinstaller handler was abused to deliver malware; Microsoft disabled it by default in late 2023 and this policy keeps it off regardless of client updates. winget is unaffected. Mirrors the Windows 11 24H2 baseline.
- **Watch out for:** Web pages can no longer install MSIX/AppX apps with a single click; installs must go through winget or a downloaded package.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.disable-appinstaller-protocol`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppInstaller`, `EnableMSAppInstallerProtocol` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppInstaller`, `EnableExperimentalFeatures` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\AppInstaller`, `EnableHashOverride` = `0` (Dword)
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Disable Windows Script Host (VBScript/JScript)

🔴 Breaking · Strict level · takes effect at once

Turns off Windows Script Host so .vbs, .js and .wsf scripts can no longer run via wscript.exe or cscript.exe.

- **Why you might want it:** Windows Script Host is a common malware execution path. Disabling it removes that surface but breaks legitimate scripts, so it is a Strict-tier opt-in. Enabled by default.
- **Watch out for:** All .vbs/.js/.wsf scripts stop running: logon scripts, printer-mapping scripts, and older installers (some Office, Adobe, Autodesk and HP setups) that rely on VBScript, plus slmgr.vbs and ospp.vbs activation scripts.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.disable-windows-script-host`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows Script Host\Settings`, `Enabled` = `0` (Dword)
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Restrict Windows Installer: no user control, no scripting elevation

🟢 Safe · Basic level · takes effect at once

Sets Windows Installer EnableUserControl and SafeForScripting to 0 so standard users cannot change protected install properties and scripts cannot drive installs with elevated rights.

- **Why you might want it:** Closes two Windows Installer privilege-escalation avenues. Mirrors the Microsoft baseline and STIG WN11-CC-000310/000320.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.installer-restrict-user-control`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer`, `EnableUserControl` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer`, `SafeForScripting` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000310/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Disable Windows Developer Mode

🟡 Caution · Balanced level · takes effect at once

Blocks turning on Developer Mode, which otherwise allows deploying and running unsigned or unpackaged apps without a developer license.

- **Why you might want it:** Developer Mode relaxes app-trust checks. Off by default; this policy prevents it being enabled. CIS-recommended.
- **Watch out for:** Enabling Developer Mode in Settings is blocked; UWP/MSIX debugging in Visual Studio that relies on Developer Mode stops working.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.disable-developer-mode`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx`, `AllowDevelopmentWithoutDevLicense` = `0` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Block sideloading of trusted MSIX/AppX apps

🔴 Breaking · Paranoid level · takes effect at once

Sets AllowAllTrustedApps to 0 so signed MSIX/AppX packages cannot be installed from outside the Microsoft Store.

- **Why you might want it:** Sideloading lets any signed package install outside the Store. Blocking it is a Paranoid-tier control because many legitimate apps ship as signed MSIX.
- **Watch out for:** Installing signed MSIX/AppX packages from outside the Store (winget MSIX sources, PowerToys and other MSIX apps) is blocked.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.disable-msix-sideloading`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Appx`, `AllowAllTrustedApps` = `0` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Disable the Secondary Logon service

🟠 Advanced · Strict level · takes effect at once

Stops and disables the Secondary Logon (seclogon) service, which backs runas and Run as different user.

- **Why you might want it:** Secondary Logon can be abused to launch processes under other credentials. Disabling it removes that surface where Run as different user is not needed.
- **Watch out for:** runas.exe and Shift+right-click Run as different user stop working; a few installers and admin tools that rely on Secondary Logon fail.

<details><summary>Technical details</summary>

- Id: `security.appcontrol.disable-secondary-logon`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `seclogon` set to Disabled (normally Manual)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://stigaview.com/products/win11/v2r8/>

</details>

#### Enable PowerShell script block logging

🟢 Safe · Balanced level · takes effect at once

Logs the content of every PowerShell script block that runs (Event ID 4104), including de-obfuscated code.

- **Why you might want it:** The single most useful PowerShell forensic control; required by the Microsoft baseline and STIG. Slight log volume increase.

<details><summary>Technical details</summary>

- Id: `security.powershell.script-block-logging`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging`, `EnableScriptBlockLogging` = `1` (Dword)
- Source: <https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_logging_windows>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-windowspowershell>

</details>

#### Never let Windows Installer install with elevated privileges

🟢 Safe · Basic level · takes effect at once

Explicitly disables the AlwaysInstallElevated policy for the machine so MSI packages run with the invoking user's rights.

- **Why you might want it:** AlwaysInstallElevated is a well-known local privilege escalation; the STIG rates it CAT I. Setting 0 pins the safe state even if another tool enables it.

<details><summary>Technical details</summary>

- Id: `security.installer.disable-always-install-elevated`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer`, `AlwaysInstallElevated` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-applicationmanagement>
- Source: <https://learn.microsoft.com/windows/win32/msi/alwaysinstallelevated>

</details>

### Network and firewall

#### Disable LLMNR name resolution

🟡 Caution · Balanced level · takes effect at once

Turns off Link-Local Multicast Name Resolution, a fallback name-resolution protocol that answers to anyone on the local network.

- **Why you might want it:** LLMNR enables classic credential-relay/poisoning attacks (Responder). DNS keeps working; mDNS is untouched.
- **Watch out for:** Devices reachable only by LLMNR (some NAS/printers without DNS or mDNS names) may stop resolving by name.

<details><summary>Technical details</summary>

- Id: `security.network.disable-llmnr`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`, `EnableMulticast` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-dnsclient>
- Source: <https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines>

</details>

#### Block insecure guest logons to SMB shares

🟡 Caution · Balanced level · takes effect at once

Prevents the SMB client from using unauthenticated guest access to shares.

- **Why you might want it:** Guest logons cannot be signed or encrypted, so a network attacker can tamper with data in transit. Windows Enterprise already blocks them; Home/Pro allow them.
- **Watch out for:** Consumer NAS boxes and shares configured for guest (no-password) access stop being reachable until they get an account.

<details><summary>Technical details</summary>

- Id: `security.smb.disable-insecure-guest-auth`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\LanmanWorkstation`, `AllowInsecureGuestAuth` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows-server/storage/file-server/enable-insecure-guest-logons-smb2-and-smb3>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-lanmanworkstation>

</details>

#### Remove the SMBv1 protocol

🟡 Caution · Basic level · needs a restart of the PC

Ensures the legacy SMBv1 optional feature (client and server) is not installed.

- **Why you might want it:** SMBv1 has no signing or encryption and is the WannaCry/EternalBlue vector. Windows 11 does not install it by default, but users can re-add it for old devices.
- **Watch out for:** Legacy NAS, printers or scanners that only speak SMBv1 become unreachable until replaced or updated.

<details><summary>Technical details</summary>

- Id: `security.network.remove-smbv1`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `SMB1Protocol` off
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-00-000160/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Require SMB signing (client and server)

🟡 Caution · Balanced level · takes effect at once

Forces the SMB client and server to sign every connection so traffic cannot be tampered with in transit.

- **Why you might want it:** Blocks SMB relay and man-in-the-middle tampering. Windows 11 24H2 requires signing by default; older builds and upgraded machines often do not.
- **Watch out for:** Third-party servers that do not sign SMB (older NAS, some Samba configs, scan-to-SMB MFPs) fail with a signing-mismatch error.
- **Watch out for:** Small throughput reduction on 1 GbE and faster links.

<details><summary>Technical details</summary>

- Id: `security.network.require-smb-signing`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters`, `RequireSecuritySignature` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters`, `EnableSecuritySignature` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters`, `RequireSecuritySignature` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters`, `EnableSecuritySignature` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000100/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Disable multicast DNS (mDNS)

🟠 Advanced · Strict level · takes effect at once

Turns off the Windows mDNS responder so the machine no longer answers or issues .local multicast queries.

- **Why you might want it:** mDNS is an attacker-spoofable name-resolution channel similar to LLMNR. Disabling it removes another local poisoning surface; requires a Dnscache service restart.
- **Watch out for:** Breaks discovery of Bonjour/AirPrint printers, Chromecast/AirPlay devices, HomeKit, Sonos and hostname.local resolution.

<details><summary>Technical details</summary>

- Id: `security.network.disable-mdns`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters`, `EnableMDNS` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Disable NetBIOS over TCP/IP on public networks

🟡 Caution · Balanced level · takes effect at once

Uses the Configure NetBIOS settings policy to turn off NetBIOS name resolution on networks classified as public.

- **Why you might want it:** NetBIOS name resolution is spoofable (NBT-NS poisoning). Disabling it on public networks removes the attack surface where it is riskiest while keeping workgroup name resolution on trusted LANs.
- **Watch out for:** Legacy name resolution and Network Neighborhood browsing over public networks stop working.

<details><summary>Technical details</summary>

- Id: `security.network.disable-netbios-public`
- Changes: the whole PC
- For: build 22631 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`, `EnableNetbios` = `3` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000035/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Disable NetBIOS over TCP/IP on all networks

🟠 Advanced · Strict level · needs a restart of the PC

Turns off NetBIOS name resolution on every network and sets the node type to P-node so the machine never broadcasts NetBIOS queries.

- **Why you might want it:** Fully removes the NBT-NS poisoning surface (the 25H2 baseline default). P-node prevents broadcast name resolution entirely.
- **Watch out for:** Name resolution by NetBIOS name (old NAS/printers, UNC names in workgroups without DNS or mDNS) and Network Neighborhood browsing break on all networks.

<details><summary>Technical details</summary>

- Id: `security.network.disable-netbios-all`
- Changes: the whole PC
- For: build 22631 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`, `EnableNetbios` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\NetBT\Parameters`, `NodeType` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Disable WPAD proxy auto-discovery

🟡 Caution · Balanced level · takes effect at once

Sets the documented Disable WPAD switch so WinHTTP no longer auto-discovers a proxy via DHCP/DNS.

- **Why you might want it:** WPAD auto-discovery lets a network attacker advertise a malicious proxy and intercept traffic. Home networks do not use WPAD.
- **Watch out for:** Networks that rely on WPAD/PAC proxy auto-discovery lose Internet until a proxy is set manually.

<details><summary>Technical details</summary>

- Id: `security.network.disable-wpad`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp`, `DisableWpad` = `1` (Dword)
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Turn off smart multi-homed name resolution

🟡 Caution · Balanced level · takes effect at once

Stops Windows from sending DNS queries out every interface in parallel, so only the preferred interface's DNS is used.

- **Why you might want it:** Parallel multi-homed resolution leaks DNS queries outside a VPN tunnel and lets a rogue interface answer first. Disabling it prevents the leak.
- **Watch out for:** Slower or failed name resolution in multi-NIC or VPN setups where the primary DNS is unreachable.

<details><summary>Technical details</summary>

- Id: `security.network.disable-smart-multihomed-resolution`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`, `DisableSmartNameResolution` = `1` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Allow and auto-upgrade to DNS over HTTPS

🟡 Caution · Balanced level · takes effect at once

Sets the DoH policy to allow encrypted DNS and auto-upgrade to it whenever the configured resolver is known to support DoH.

- **Why you might want it:** Encrypts DNS queries against on-path tampering and eavesdropping. Allow/auto-upgrade is safe because it falls back to plaintext when the resolver is not DoH-capable.
- **Watch out for:** Encrypted DNS can bypass local DNS-filtering appliances.

<details><summary>Technical details</summary>

- Id: `security.network.dns-over-https-allow`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient`, `DoHPolicy` = `2` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows-server/networking/dns/doh-client-support>

</details>

#### Harden the TCP/IP stack (source routing, ICMP redirects, name release)

🟢 Safe · Basic level · needs a restart of the PC

Applies the MSS network hardening values: block IPv4/IPv6 source routing, ignore ICMP redirects, and refuse NetBIOS name-release requests.

- **Why you might want it:** These MSS-legacy settings block classic spoofing and route-hijack tricks. No realistic breakage on modern networks.

<details><summary>Technical details</summary>

- Id: `security.network.disable-ip-source-routing`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`, `DisableIPSourceRouting` = `2` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`, `EnableICMPRedirect` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters`, `DisableIPSourceRouting` = `2` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\NetBT\Parameters`, `NoNameReleaseOnDemand` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000020/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Enable Safe DLL search mode

🟢 Safe · Basic level · needs a restart of the PC

Pins Safe DLL search mode so the system directories are searched before the current directory when a process loads a DLL.

- **Why you might want it:** Mitigates DLL-preloading/hijack attacks that drop a malicious DLL in the working directory. Enabled by default; this pins the safe state.

<details><summary>Technical details</summary>

- Id: `security.network.safe-dll-search-mode`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager`, `SafeDllSearchMode` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Restrict anonymous and null-session access

🟡 Caution · Basic level · needs a restart of the PC

Blocks anonymous enumeration of SAM accounts and shares, removes Everyone-includes-anonymous, restricts remote SAM access to administrators, and disables null-session fallback.

- **Why you might want it:** Anonymous/null-session access lets an unauthenticated attacker enumerate accounts and shares for reconnaissance. The STIG rates several of these CAT I.
- **Watch out for:** Old multi-function printers that scan-to-share via null sessions, and legacy apps that enumerate shares anonymously, stop working.

<details><summary>Technical details</summary>

- Id: `security.network.restrict-anonymous-access`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `RestrictAnonymous` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `RestrictAnonymousSAM` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `EveryoneIncludesAnonymous` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `RestrictRemoteSAM` = `O:BAG:BAD:(A;;RC;;;BA)` (Sz)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters`, `RestrictNullSessAccess` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0`, `allownullsessionfallback` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-SO-000145/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Enable Windows Firewall on all profiles

🟢 Safe · Basic level · takes effect at once

Turns the Windows Defender Firewall on for the Domain, Private and Public profiles via policy.

- **Why you might want it:** A running firewall on every profile is the baseline network defense. Policy values keep it enabled even if a tool or malware tries to turn it off.

<details><summary>Technical details</summary>

- Id: `security.firewall.enable-all-profiles`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\DomainProfile`, `EnableFirewall` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PrivateProfile`, `EnableFirewall` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile`, `EnableFirewall` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-00-000135/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Firewall default: block inbound, allow outbound

🟢 Safe · Basic level · takes effect at once

Sets the default action to block unsolicited inbound connections and allow outbound on all three firewall profiles.

- **Why you might want it:** Blocking inbound by default is the core firewall posture; anything not explicitly allowed is dropped.

<details><summary>Technical details</summary>

- Id: `security.firewall.default-inbound-block`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\DomainProfile`, `DefaultInboundAction` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PrivateProfile`, `DefaultInboundAction` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile`, `DefaultInboundAction` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\DomainProfile`, `DefaultOutboundAction` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PrivateProfile`, `DefaultOutboundAction` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile`, `DefaultOutboundAction` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Enable firewall logging (dropped and successful) on all profiles

🟢 Safe · Basic level · takes effect at once

Logs dropped packets and successful connections with a 16 MB log file on each firewall profile.

- **Why you might want it:** Firewall logs are essential forensic data after a network intrusion. Disk impact is negligible.
- **Watch out for:** Firewall log files grow up to 16 MB per profile.

<details><summary>Technical details</summary>

- Id: `security.firewall.enable-logging`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\DomainProfile\Logging`, `LogDroppedPackets` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\DomainProfile\Logging`, `LogSuccessfulConnections` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\DomainProfile\Logging`, `LogFileSize` = `16384` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PrivateProfile\Logging`, `LogDroppedPackets` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PrivateProfile\Logging`, `LogSuccessfulConnections` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PrivateProfile\Logging`, `LogFileSize` = `16384` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile\Logging`, `LogDroppedPackets` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile\Logging`, `LogSuccessfulConnections` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile\Logging`, `LogFileSize` = `16384` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Public profile: ignore local firewall rules

🟡 Caution · Balanced level · takes effect at once

On the Public profile, applies only domain/GPO firewall and IPsec rules and ignores locally created rules.

- **Why you might want it:** Prevents apps (and malware) from opening inbound holes on untrusted networks by adding their own local rules.
- **Watch out for:** Apps can no longer add their own inbound firewall rules on the Public profile; some games/VoIP prompts will not appear.

<details><summary>Technical details</summary>

- Id: `security.firewall.public-no-local-merge`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile`, `AllowLocalPolicyMerge` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile`, `AllowLocalIPsecPolicyMerge` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Firewall notifications: prompt on Private/Domain, silent on Public

🟡 Caution · Balanced level · takes effect at once

Keeps the allow-an-app prompt on the Domain and Private profiles and suppresses it on the Public profile so blocked apps are dropped silently.

- **Why you might want it:** Matches the Microsoft baseline: users get prompts on trusted networks but untrusted networks never surface a prompt that could be click-allowed.
- **Watch out for:** The Public profile no longer prompts when a program starts listening; it is blocked silently.

<details><summary>Technical details</summary>

- Id: `security.firewall.public-suppress-notifications`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\DomainProfile`, `DisableNotifications` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PrivateProfile`, `DisableNotifications` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsFirewall\PublicProfile`, `DisableNotifications` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

### Remote access

#### Turn off Remote Assistance (solicited and offered)

🟢 Safe · Basic level · takes effect at once

Disables both solicited and unsolicited (offered) Windows Remote Assistance.

- **Why you might want it:** Classic Remote Assistance is an unnecessary remote-control surface; the STIG rates it CAT I. Quick Assist is a separate Store app and is unaffected.
- **Watch out for:** Classic Windows Remote Assistance (msra) invitations stop; Quick Assist is unaffected.

<details><summary>Technical details</summary>

- Id: `security.remote.disable-remote-assistance`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `fAllowToGetHelp` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `fAllowUnsolicited` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000155/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Disable inbound Remote Desktop

🟠 Advanced · Strict level · takes effect at once

Denies inbound Remote Desktop connections to this machine.

- **Why you might want it:** RDP is a top ransomware entry point. On a PC that never accepts remote sessions, denying connections removes the exposure entirely.
- **Watch out for:** Users who rely on inbound Remote Desktop lose access to this PC.

<details><summary>Technical details</summary>

- Id: `security.remote.disable-rdp`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server`, `fDenyTSConnections` = `1` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Harden Remote Desktop when enabled

🟡 Caution · Balanced level · takes effect at once

Requires Network Level Authentication, the TLS security layer, high encryption and secure RPC for RDP, always prompts for a password, and disables drive redirection and saved passwords.

- **Why you might want it:** When RDP must stay on, these settings raise the bar against unauthenticated and downgrade attacks and reduce the data exposed to a session.
- **Watch out for:** Drive and clipboard redirection are disabled for RDP sessions; pre-Vista clients cannot connect (NLA).

<details><summary>Technical details</summary>

- Id: `security.remote.harden-rdp`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `UserAuthentication` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `SecurityLayer` = `2` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `MinEncryptionLevel` = `3` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `fEncryptRPCTraffic` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `fPromptForPassword` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `fDisableCdm` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`, `DisablePasswordSaving` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000280/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Harden WinRM authentication (client and service)

🟡 Caution · Basic level · takes effect at once

Disables Basic, unencrypted and Digest authentication on the WinRM client and service, and disables the service RunAs credential store.

- **Why you might want it:** Basic/unencrypted WinRM sends credentials in the clear and enables relay; disabling it forces Kerberos/NTLM over encrypted channels. The STIG rates the core settings CAT I.
- **Watch out for:** HTTP-Basic or unencrypted WinRM to non-domain hosts stops working; use HTTPS with Kerberos or NTLM instead.

<details><summary>Technical details</summary>

- Id: `security.remote.harden-winrm`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WinRM\Client`, `AllowBasic` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WinRM\Client`, `AllowUnencryptedTraffic` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WinRM\Client`, `AllowDigest` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WinRM\Service`, `AllowBasic` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WinRM\Service`, `AllowUnencryptedTraffic` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WinRM\Service`, `DisableRunAs` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000330/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Block inbound remote printing (PrintNightmare)

🟡 Caution · Balanced level · takes effect at once

Disables the spooler's remote RPC endpoint so this machine cannot accept inbound remote print jobs; local printing continues.

- **Why you might want it:** The remote spooler RPC endpoint is the PrintNightmare RCE vector. Disabling it closes the inbound attack surface without stopping local printing.
- **Watch out for:** This PC can no longer share its printers over the network; local printing continues.

<details><summary>Technical details</summary>

- Id: `security.remote.block-inbound-remote-printing`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers`, `RegisterSpoolerRemoteRpcEndPoint` = `2` (Dword)
- Source: <https://support.microsoft.com/en-us/topic/kb5005652-manage-new-point-and-print-default-driver-installation-behavior-cve-2021-34481-873642bf-2634-49c5-a23b-6d8e9a302872>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Restrict Point and Print driver installation

🟡 Caution · Balanced level · takes effect at once

Restricts printer driver installation from print servers to administrators, requires warnings/elevation, and enforces Redirection Guard and RPC privacy for the spooler.

- **Why you might want it:** Point and Print without restrictions let a malicious print server push a driver and gain SYSTEM (PrintNightmare). These are the Microsoft-recommended mitigations.
- **Watch out for:** Standard users can no longer install printer drivers from print servers or network printers without an administrator.

<details><summary>Technical details</summary>

- Id: `security.remote.point-and-print-restrictions`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint`, `RestrictDriverInstallationToAdministrators` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint`, `NoWarningNoElevationOnInstall` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint`, `UpdatePromptSettings` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers`, `RedirectionGuardPolicy` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers`, `CopyFilesPolicy` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Print`, `RpcAuthnLevelPrivacyEnabled` = `1` (Dword)
- Source: <https://support.microsoft.com/en-us/topic/kb5005652-manage-new-point-and-print-default-driver-installation-behavior-cve-2021-34481-873642bf-2634-49c5-a23b-6d8e9a302872>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Turn off HTTP printing and print-driver downloads over HTTP

🟢 Safe · Basic level · takes effect at once

Blocks downloading print drivers over HTTP, printing to HTTP printers, and web-services print wizards.

- **Why you might want it:** HTTP printing and Internet driver/metadata downloads fetch content from untrusted hosts. Disabling them removes those download paths.
- **Watch out for:** Web Point-and-Print and IPP-over-HTTP setups stop; device icons/metadata are not fetched from the Internet.

<details><summary>Technical details</summary>

- Id: `security.remote.disable-http-printing`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers`, `DisableWebPnPDownload` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Printers`, `DisableHTTPPrinting` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer`, `NoWebServices` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000105/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Prevent standard users from installing printer drivers

🟡 Caution · Balanced level · takes effect at once

Requires administrator rights to add printer drivers to the machine.

- **Why you might want it:** Printer driver installation runs privileged code; limiting it to administrators reduces a local privilege-escalation avenue. Mopria/IPP class drivers still work for users.
- **Watch out for:** Standard users need an administrator to add printers that require a driver.

<details><summary>Technical details</summary>

- Id: `security.remote.prevent-user-printer-drivers`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Print\Providers\LanMan Print Services\Servers`, `AddPrinterDrivers` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Remove legacy network clients (Telnet, TFTP, Simple TCP/IP)

🟡 Caution · Balanced level · needs a restart of the PC

Ensures the Telnet client, TFTP client and Simple TCP/IP Services optional features are not installed.

- **Why you might want it:** These legacy clients speak unauthenticated, cleartext protocols and are common living-off-the-land tools. They are not needed on a modern workstation.
- **Watch out for:** Only affects machines that actually use the Telnet, TFTP or Simple TCP/IP clients.

<details><summary>Technical details</summary>

- Id: `security.remote.remove-legacy-network-clients`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Windows feature: `TelnetClient` off
- Windows feature: `TFTP` off
- Windows feature: `SimpleTCP` off
- Source: <https://stigaview.com/products/win11/v2r8/WN11-00-000110/>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

### Removable media and AutoPlay

#### Deny execute from removable disks

🟠 Advanced · Strict level · needs a restart of the PC

Blocks executing programs directly from removable disk devices via the Removable Storage Access policy (Deny\_Execute on the removable disk class).

- **Why you might want it:** Stops malware on a USB stick from being run in place while still allowing read and write. A measured step below a full block.
- **Watch out for:** Portable applications launched from a USB drive stop working; copy them to a local disk first.

<details><summary>Technical details</summary>

- Id: `security.media.removable-deny-execute`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices\{53f5630d-b6bf-11d0-94f2-00a0c91efb8b}`, `Deny_Execute` = `1` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Deny write to removable disks and portable devices

🔴 Breaking · Paranoid level · needs a restart of the PC

Blocks writing to removable disks and to portable devices (phones, cameras, media players) via the Removable Storage Access policy (Deny\_Write on the removable disk and WPD classes).

- **Why you might want it:** A data-loss-prevention control that stops copying files onto USB media and connected devices. Reading remains allowed.
- **Watch out for:** Users can no longer copy files to USB sticks, external drives, phones or cameras. Legitimate transfers must use another channel.

<details><summary>Technical details</summary>

- Id: `security.media.removable-deny-write`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices\{53f5630d-b6bf-11d0-94f2-00a0c91efb8b}`, `Deny_Write` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices\{6AC27878-A6FA-4155-BA85-F98F491D4F33}`, `Deny_Write` = `1` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Deny all access to removable storage

🔴 Breaking · Paranoid level · needs a restart of the PC

Blocks all read, write and execute access to every removable storage class via the Removable Storage Access policy (Deny\_All).

- **Why you might want it:** A full lockdown of removable media for high-security or DLP scenarios. Nothing on removable devices can be opened.
- **Watch out for:** USB sticks, external drives, optical media, phones and cameras become completely inaccessible until the policy is reverted.

<details><summary>Technical details</summary>

- Id: `security.media.removable-deny-all`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\RemovableStorageDevices`, `Deny_All` = `1` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Require BitLocker to write to removable drives

🔴 Breaking · Strict level · needs a restart of the PC

Denies write access to removable data drives that are not protected by BitLocker To Go (RDVDenyWriteAccess), without requiring the drive to belong to this organization (RDVDenyCrossOrg cleared).

- **Why you might want it:** Ensures data copied to USB drives is encrypted, so a lost stick does not leak files. Users must encrypt a drive before writing to it.
- **Watch out for:** Writing to a removable drive requires encrypting it with BitLocker To Go first; other operating systems may be unable to read such drives.

<details><summary>Technical details</summary>

- Id: `security.media.bitlocker-deny-write-removable`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `RDVDenyWriteAccess` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `RDVDenyCrossOrg` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>

</details>

#### Block Thunderbolt, FireWire and SBP-2 DMA devices

🔴 Breaking · Paranoid level · needs a restart of the PC

Uses Device Installation Restrictions to deny installation of Thunderbolt (PCI\\CC\_0C0A) and 1394/FireWire (PCI\\CC\_0C0010) controllers by device ID, and the SBP-2 device class, retroactively.

- **Why you might want it:** These external buses allow direct memory access that can read RAM (including credentials). Relevant only where hardware Kernel DMA Protection is unavailable; skip when it is on.
- **Watch out for:** Thunderbolt docks and eGPUs, FireWire audio interfaces and SBP-2 devices stop installing and working.

<details><summary>Technical details</summary>

- Id: `security.media.block-dma-device-classes`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions`, `DenyDeviceIDs` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions`, `DenyDeviceIDsRetroactive` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions\DenyDeviceIDs`, `1` = `PCI\CC_0C0A` (Sz)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions\DenyDeviceIDs`, `2` = `PCI\CC_0C0010` (Sz)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions`, `DenyDeviceClasses` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceInstall\Restrictions\DenyDeviceClasses`, `1` = `{d48179be-ec20-11d1-b6b8-00c04fa372a7}` (Sz)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Block new DMA devices while the machine is locked

🟠 Advanced · Balanced level · needs a restart of the PC

Sets DisableExternalDMAUnderLock so Thunderbolt and other DMA-capable devices attached while the computer is locked are not enumerated until the user signs in.

- **Why you might want it:** Closes the drive-by DMA attack window on a locked machine while still allowing DMA devices once the user is present. Complements hardware Kernel DMA Protection.
- **Watch out for:** A Thunderbolt device that needs a DMA-remapping-incompatible driver will not start until the user signs in.

<details><summary>Technical details</summary>

- Id: `security.media.dma-disable-under-lock`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `DisableExternalDMAUnderLock` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Block all incompatible external DMA devices

🔴 Breaking · Strict level · needs a restart of the PC

Sets the Kernel DMA Protection DeviceEnumerationPolicy to 0 so external DMA-capable devices whose drivers are not DMA-remapping compatible are never enumerated, even after sign-in.

- **Why you might want it:** The strictest DMA posture: incompatible Thunderbolt/PCIe devices are blocked outright rather than allowed after unlock. Requires hardware Kernel DMA Protection support.
- **Watch out for:** Thunderbolt or PCIe devices whose drivers do not support DMA remapping will not work at all.

<details><summary>Technical details</summary>

- Id: `security.media.dma-enumeration-policy`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Kernel DMA Protection`, `DeviceEnumerationPolicy` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Disable AutoRun and AutoPlay for all drives

🟢 Safe · Basic level · takes effect at once

Turns off AutoRun for every drive type and disables AutoRun commands, so inserting media never launches anything automatically.

- **Why you might want it:** Removes a classic malware delivery path; the user still opens media by hand.

<details><summary>Technical details</summary>

- Id: `security.autoplay.disable-autorun`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer`, `NoDriveTypeAutoRun` = `255` (Dword)
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer`, `NoAutorun` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-autoplay>
- Source: <https://learn.microsoft.com/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines>

</details>

### Encryption and startup

#### Disable TLS 1.0 in Schannel

🔴 Breaking · Strict level · needs a restart of the PC

Disables the TLS 1.0 protocol for both client and server in Schannel (Enabled=0, DisabledByDefault=1 for each role).

- **Why you might want it:** TLS 1.0 is deprecated and vulnerable; Windows 24H2 and later already disable it by default. This pins it off so it cannot be silently re-enabled.
- **Watch out for:** Old applications or appliances pinned to TLS 1.0 (legacy management consoles, old SQL/ODBC drivers, printer and IoT web UIs, some VPN clients) can no longer connect.

<details><summary>Technical details</summary>

- Id: `security.crypto.disable-tls-10`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Client`, `Enabled` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Client`, `DisabledByDefault` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Server`, `Enabled` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.0\Server`, `DisabledByDefault` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-10-11-deprecation-in-windows>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Disable TLS 1.1 in Schannel

🔴 Breaking · Strict level · needs a restart of the PC

Disables the TLS 1.1 protocol for both client and server in Schannel (Enabled=0, DisabledByDefault=1 for each role).

- **Why you might want it:** TLS 1.1 is deprecated alongside TLS 1.0 and is disabled by default on Windows 24H2 and later. This pins it off so it cannot be silently re-enabled.
- **Watch out for:** Applications or appliances pinned to TLS 1.1 stop connecting; use TLS 1.2 or 1.3 instead.

<details><summary>Technical details</summary>

- Id: `security.crypto.disable-tls-11`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.1\Client`, `Enabled` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.1\Client`, `DisabledByDefault` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.1\Server`, `Enabled` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.1\Server`, `DisabledByDefault` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-10-11-deprecation-in-windows>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Disable SSL 3.0 in Schannel

🟠 Advanced · Strict level · needs a restart of the PC

Disables the legacy SSL 3.0 protocol for both client and server in Schannel (Enabled=0, DisabledByDefault=1 for each role).

- **Why you might want it:** SSL 3.0 is obsolete and vulnerable (POODLE). It is already off by default on Windows 11; pinning it prevents accidental re-enablement.
- **Watch out for:** Extremely old hosts that only speak SSL 3.0 become unreachable; such systems are unsafe to talk to anyway.

<details><summary>Technical details</summary>

- Id: `security.crypto.disable-ssl-30`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Client`, `Enabled` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Client`, `DisabledByDefault` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Server`, `Enabled` = `0` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\SSL 3.0\Server`, `DisabledByDefault` = `1` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/win32/secauthn/tls-10-11-deprecation-in-windows>
- Source: <https://www.cyber.gov.au/business-government/secure-design/hardening-technology/hardening-microsoft-windows-11-workstations>

</details>

#### Require FIPS-compliant algorithms only

🔴 Breaking · Paranoid level · needs a restart of the PC

Enables the FIPS Algorithm Policy so Windows and .NET only use FIPS 140-validated cryptographic algorithms.

- **Why you might want it:** Mandated in some regulated environments. Microsoft no longer recommends FIPS mode for general use because it breaks software that relies on non-validated algorithms.
- **Watch out for:** Applications that use MD5, RC4 or other non-validated crypto throw errors; some VPN and SSH clients break; BitLocker recovery-password behavior changes. Enable only where regulation requires it.

<details><summary>Technical details</summary>

- Id: `security.crypto.fips-mode`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\FipsAlgorithmPolicy`, `Enabled` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://cyber.trackr.live/stig/Windows_11/2/8>

</details>

#### Strengthen system object protections

🟢 Safe · Basic level · needs a restart of the PC

Requires case insensitivity for non-Windows subsystems (ObCaseInsensitive) and strengthens the default permissions of internal system objects (ProtectionMode).

- **Why you might want it:** Prevents case-sensitivity tricks against object names and tightens default ACLs on shared kernel objects. Both are Microsoft baseline and STIG defaults; setting them pins the safe state.

<details><summary>Technical details</summary>

- Id: `security.crypto.system-objects-hardening`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Kernel`, `ObCaseInsensitive` = `1` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager`, `ProtectionMode` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Set BitLocker to encrypt with XTS-AES-256

🟠 Advanced · Strict level · takes effect at once

Sets the BitLocker Group Policy so operating-system, fixed-data and removable-data drives are encrypted with XTS-AES-256 instead of the XTS-AES-128 default. Only affects volumes encrypted after the policy is applied.

- **Why you might want it:** XTS-AES-256 is the strongest built-in BitLocker cipher and is imperceptibly slower on modern CPUs. The policy alone does not turn BitLocker on; it only chooses the cipher used when a drive is encrypted.
- **Watch out for:** Applies only to drives encrypted after the change; existing volumes keep their current cipher until they are decrypted and re-encrypted.
- **Watch out for:** You must enable BitLocker yourself (this app does not run manage-bde); this policy only governs the cipher used when you do.

<details><summary>Technical details</summary>

- Id: `security.boot.bitlocker-encryption-method`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `EncryptionMethodWithXtsOs` = `7` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `EncryptionMethodWithXtsFdv` = `7` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `EncryptionMethodWithXtsRdv` = `7` (Dword)
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Require a TPM plus startup PIN for BitLocker

🟠 Advanced · Strict level · takes effect at once

Turns on the BitLocker pre-boot authentication policy so operating-system drives require both a TPM and a startup PIN before Windows loads.

- **Why you might want it:** A pre-boot PIN blocks DMA/cold-boot and 'evil maid' key-extraction attacks that a TPM-only configuration allows. The policy takes effect the next time BitLocker is enabled or reconfigured on the OS drive.
- **Watch out for:** A PIN prompt appears at every boot, which breaks unattended reboots, Wake-on-LAN patching and remote management.
- **Watch out for:** You must enable BitLocker yourself (this app does not run manage-bde); this policy only governs the pre-boot authentication method.

<details><summary>Technical details</summary>

- Id: `security.boot.bitlocker-require-tpm-pin`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `UseAdvancedStartup` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\FVE`, `UseTPMPIN` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-00-000031/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Let the boot-start driver policy block bad drivers (ELAM)

🟢 Safe · Basic level · needs a restart of the PC

Sets the Early Launch Antimalware boot-start driver initialization policy to allow good, unknown and bad-but-boot-critical drivers, so known-bad boot drivers are blocked at startup.

- **Why you might want it:** ELAM lets the anti-malware driver vet other boot-start drivers before they load, blocking known-bad rootkits. Value 3 is Microsoft's recommended setting; the stricter value 8 (good only) can prevent boot.

<details><summary>Technical details</summary>

- Id: `security.boot.early-launch-antimalware`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Policies\EarlyLaunch`, `DriverLoadPolicy` = `3` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000085/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

#### Disallow S1-S3 standby to protect keys in RAM

🔴 Breaking · Paranoid level · takes effect at once

Disables the S1-S3 sleep (standby) power states on AC and battery, so the machine can only hibernate or shut down. Prevents encryption keys from lingering in powered RAM during sleep.

- **Why you might want it:** Keys held in RAM during S1-S3 standby are exposed to cold-boot and DMA attacks; requiring hibernate or shutdown clears them. Modern Standby (S0 low-power idle) devices ignore this setting.
- **Watch out for:** Laptops can no longer sleep and must hibernate or shut down instead, affecting battery life and resume speed.
- **Watch out for:** Modern Standby (S0 low-power idle) devices ignore this policy.

<details><summary>Technical details</summary>

- Id: `security.boot.disable-standby-s1-s3`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Power\PowerSettings\abfc2519-3608-4c2a-94ea-171b0ed546ab`, `ACSettingIndex` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Power\PowerSettings\abfc2519-3608-4c2a-94ea-171b0ed546ab`, `DCSettingIndex` = `0` (Dword)
- Source: <https://www.cisecurity.org/benchmark/microsoft_windows_desktop>
- Source: <https://github.com/scipag/HardeningKitty>

</details>

### Audit logging

#### Enlarge Application, Security and System event logs

🟢 Safe · Basic level · takes effect at once

Raises the maximum size of the Application (32 MB), Security (192 MB) and System (32 MB) event logs via policy so recent events are not overwritten too quickly.

- **Why you might want it:** The default logs are small enough that a noisy day or an attacker generating events can push forensic evidence out of the buffer. Larger logs retain roughly a week of activity. Costs about 260 MB of disk.
- **Watch out for:** Consumes roughly 260 MB of additional disk for the log files.

<details><summary>Technical details</summary>

- Id: `security.audit.event-log-size`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Application`, `MaxSize` = `32768` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\Security`, `MaxSize` = `196608` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\EventLog\System`, `MaxSize` = `32768` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Force advanced audit subcategory settings

🟢 Safe · Basic level · takes effect at once

Sets SCENoApplyLegacyAuditPolicy so Windows honors the advanced (subcategory) audit policy and ignores the nine legacy audit categories.

- **Why you might want it:** Without this, a legacy category policy can silently override the granular subcategory auditing this catalog configures. Required by the Microsoft baseline and STIG.

<details><summary>Technical details</summary>

- Id: `security.audit.force-subcategory-policy`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, `SCENoApplyLegacyAuditPolicy` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Record command lines in process creation events

🟡 Caution · Basic level · takes effect at once

Includes the full command line of each new process in Security event 4688.

- **Why you might want it:** Command lines are essential for spotting living-off-the-land and script-based attacks. Pair with Process Creation auditing.
- **Watch out for:** Command lines that carry secrets (passwords passed as arguments) are written to the Security log, so keep read access to that log restricted.

<details><summary>Technical details</summary>

- Id: `security.audit.process-cmdline`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit`, `ProcessCreationIncludeCmdLine_Enabled` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Enable PowerShell module logging

🟡 Caution · Balanced level · takes effect at once

Turns on pipeline execution logging for all PowerShell modules (ModuleNames set to \*), recording Event ID 4103.

- **Why you might want it:** Captures the commands and parameters PowerShell runs, complementing script block logging. Can be verbose on hosts that use PowerShell heavily.
- **Watch out for:** Increases event log volume noticeably on machines that use PowerShell heavily.

<details><summary>Technical details</summary>

- Id: `security.audit.powershell-module-logging`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging`, `EnableModuleLogging` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging\ModuleNames`, `*` = `*` (Sz)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Enable PowerShell transcription

🟡 Caution · Balanced level · takes effect at once

Writes a transcript of every PowerShell session (including an invocation header) so console input and output are captured to text.

- **Why you might want it:** Transcripts give a plain-text record of interactive and scripted PowerShell activity for incident response.
- **Watch out for:** With no OutputDirectory set, transcripts land in the user's Documents folder, which the user can read and delete; point OutputDirectory at a protected location for tamper resistance. Transcripts can contain secrets typed at the console.

<details><summary>Technical details</summary>

- Id: `security.audit.powershell-transcription`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription`, `EnableTranscripting` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\Transcription`, `EnableInvocationHeader` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit credential validation

🟢 Safe · Basic level · takes effect at once

Enables success and failure auditing for the Account Logon / Credential Validation subcategory via auditpol.

- **Why you might want it:** Records authentication attempts validated by the local SAM, a primary signal for password guessing and lateral movement. Required by the Microsoft baseline and STIG.
- **Watch out for:** Adds authentication events to the Security log; mitigated by the larger Security log size.

<details><summary>Technical details</summary>

- Id: `security.audit.account-logon`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Credential Validation /success:enable /failure:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit account and group management

🟢 Safe · Basic level · takes effect at once

Enables auditing for Account Management subcategories: Security Group Management (success), User Account Management (success and failure) and Other Account Management Events (success).

- **Why you might want it:** Tracks creation, deletion and membership changes to users and groups, a core detection for privilege abuse and persistence. Required by the Microsoft baseline and STIG.
- **Watch out for:** Adds account and group change events to the Security log.

<details><summary>Technical details</summary>

- Id: `security.audit.account-management`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Security Group Management /success:enable`
- Command: `auditpol.exe /set /subcategory:User Account Management /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:Other Account Management Events /success:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit process creation and Plug and Play

🟢 Safe · Basic level · takes effect at once

Enables success auditing for the Detailed Tracking subcategories Process Creation and Plug and Play Events via auditpol.

- **Why you might want it:** Process Creation (event 4688) is the backbone of endpoint forensics; Plug and Play events flag newly attached hardware. Required by the Microsoft baseline and STIG.
- **Watch out for:** Process creation auditing adds an event for every launched process; mitigated by the larger Security log size.

<details><summary>Technical details</summary>

- Id: `security.audit.detailed-tracking`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Process Creation /success:enable`
- Command: `auditpol.exe /set /subcategory:Plug and Play Events /success:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit logon and logoff activity

🟢 Safe · Basic level · takes effect at once

Enables auditing for Logon/Logoff subcategories: Logon (success and failure), Logoff (success), Account Lockout (failure), Special Logon (success), Group Membership (success) and Other Logon/Logoff Events (success and failure).

- **Why you might want it:** Interactive and network logon events, lockouts and privileged (special) logons are central to detecting intrusion and brute-force attempts. Required by the Microsoft baseline and STIG.
- **Watch out for:** Adds logon and logoff events to the Security log.

<details><summary>Technical details</summary>

- Id: `security.audit.logon-logoff`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Logon /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:Logoff /success:enable`
- Command: `auditpol.exe /set /subcategory:Account Lockout /failure:enable`
- Command: `auditpol.exe /set /subcategory:Special Logon /success:enable`
- Command: `auditpol.exe /set /subcategory:Group Membership /success:enable`
- Command: `auditpol.exe /set /subcategory:Other Logon/Logoff Events /success:enable /failure:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit security policy changes

🟢 Safe · Basic level · takes effect at once

Enables auditing for Policy Change subcategories: Audit Policy Change (success), Authentication Policy Change (success), Authorization Policy Change (success), MPSSVC Rule-Level Policy Change (success and failure) and Other Policy Change Events (failure).

- **Why you might want it:** Changes to audit, authentication and firewall rule policy are classic attacker attempts to blind defenders. Required by the Microsoft baseline and STIG.
- **Watch out for:** Adds policy-change events to the Security log.

<details><summary>Technical details</summary>

- Id: `security.audit.policy-change`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Audit Policy Change /success:enable`
- Command: `auditpol.exe /set /subcategory:Authentication Policy Change /success:enable`
- Command: `auditpol.exe /set /subcategory:Authorization Policy Change /success:enable`
- Command: `auditpol.exe /set /subcategory:MPSSVC Rule-Level Policy Change /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:Other Policy Change Events /failure:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit sensitive privilege use

🟢 Safe · Basic level · takes effect at once

Enables success and failure auditing for the Privilege Use / Sensitive Privilege Use subcategory via auditpol.

- **Why you might want it:** Flags use of powerful rights such as debug, take-ownership and load-driver, common in privilege escalation. Required by the Microsoft baseline and STIG.
- **Watch out for:** Sensitive privilege use can be moderately noisy on busy systems; mitigated by the larger Security log size.

<details><summary>Technical details</summary>

- Id: `security.audit.privilege-use`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Sensitive Privilege Use /success:enable /failure:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit core system events

🟢 Safe · Basic level · takes effect at once

Enables auditing for System subcategories: Other System Events (success and failure), Security State Change (success), Security System Extension (success), System Integrity (success and failure) and IPsec Driver (failure).

- **Why you might want it:** Covers startup and shutdown, loading of security extensions such as drivers and authentication packages, and integrity failures. Required by the Microsoft baseline and STIG.
- **Watch out for:** Adds system and integrity events to the Security log.

<details><summary>Technical details</summary>

- Id: `security.audit.system`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Other System Events /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:Security State Change /success:enable`
- Command: `auditpol.exe /set /subcategory:Security System Extension /success:enable`
- Command: `auditpol.exe /set /subcategory:System Integrity /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:IPsec Driver /failure:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit removable storage and object access

🟢 Safe · Basic level · takes effect at once

Enables success and failure auditing for the Object Access subcategories Removable Storage and Other Object Access Events via auditpol.

- **Why you might want it:** Removable Storage auditing records every file access on USB media without needing SACLs; Other Object Access covers scheduled tasks and COM. Required by the Microsoft baseline and STIG.
- **Watch out for:** Removable Storage auditing logs each file access on USB media.

<details><summary>Technical details</summary>

- Id: `security.audit.object-access`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:Removable Storage /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:Other Object Access Events /success:enable /failure:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

#### Audit file share, registry and handle access

🟠 Advanced · Balanced level · takes effect at once

Enables the noisier Object Access subcategories from the STIG set: File Share (success and failure), Detailed File Share (failure), Registry (success and failure), Handle Manipulation (failure), Kernel Object (success and failure) and SAM (success and failure).

- **Why you might want it:** Extends auditing to file shares, registry and SAM access for deeper forensics. These only fire where object SACLs exist but can be noisy on busy systems, so they sit above the baseline.
- **Watch out for:** Registry, handle and kernel-object auditing can generate high event volume on busy systems even though it only fires where SACLs are set.

<details><summary>Technical details</summary>

- Id: `security.audit.object-access-detailed`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `auditpol.exe /set /subcategory:File Share /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:Detailed File Share /failure:enable`
- Command: `auditpol.exe /set /subcategory:Registry /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:Handle Manipulation /failure:enable`
- Command: `auditpol.exe /set /subcategory:Kernel Object /success:enable /failure:enable`
- Command: `auditpol.exe /set /subcategory:SAM /success:enable /failure:enable`
- Source: <https://stigaview.com/products/win11/v2r8/>
- Source: <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/security-compliance-toolkit-10>

</details>

### Other hardening

#### Do not index encrypted files in Windows Search

🟡 Caution · Balanced level · takes effect at once

Turns off Windows Search indexing of EFS/BitLocker-encrypted files and stores so their contents are not written into the plaintext search index.

- **Why you might want it:** Indexing encrypted items copies their content into the unencrypted search database, defeating the encryption. The STIG and Microsoft baseline require this disabled.
- **Watch out for:** Encrypted files no longer appear in Windows Search results and must be located manually.

<details><summary>Technical details</summary>

- Id: `security.misc.disable-index-encrypted-files`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\Windows Search`, `AllowIndexingEncryptedStoresOrItems` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000305/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>

</details>

#### Block RSS enclosure downloads and clear-text feed auth

🟢 Safe · Balanced level · takes effect at once

Prevents the Windows RSS platform from automatically downloading feed enclosures (attachments) and from sending Basic authentication credentials in clear text over HTTP.

- **Why you might want it:** Auto-downloaded enclosures are an unsolicited file-delivery path, and clear-text Basic auth over HTTP exposes credentials. Both are required off by the STIG and Microsoft baseline.

<details><summary>Technical details</summary>

- Id: `security.misc.harden-rss-feeds`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Internet Explorer\Feeds`, `DisableEnclosureDownload` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Internet Explorer\Feeds`, `AllowBasicAuthInClear` = `0` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000295/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-24h2-security-baseline/4252801>

</details>

#### Disable Internet Explorer and its COM automation

🟡 Caution · Balanced level · takes effect at once

Sets the policies that block launching the retired Internet Explorer engine through COM automation and mark Internet Explorer as disabled. Edge IE mode is unaffected.

- **Why you might want it:** The legacy MSHTML/IE engine remains a scripting and exploit surface reachable through COM automation; blocking it removes that path. DisableInternetExplorerLaunchViaCOM ships in the 25H2 baseline.
- **Watch out for:** Legacy line-of-business apps that automate Internet Explorer through COM stop working; migrate them to Microsoft Edge IE mode.

<details><summary>Technical details</summary>

- Id: `security.misc.disable-ie-com`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Internet Explorer\Main`, `NotifyDisableIEOptions` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Internet Explorer\Main`, `DisableInternetExplorerLaunchViaCOM` = `1` (Dword)
- Source: <https://stigaview.com/products/win11/v2r8/WN11-CC-000391/>
- Source: <https://techcommunity.microsoft.com/blog/microsoft-security-baselines/windows-11-version-25h2-security-baseline/4456231>
- Source: <https://github.com/scipag/HardeningKitty>

</details>
<!-- settings:end -->
