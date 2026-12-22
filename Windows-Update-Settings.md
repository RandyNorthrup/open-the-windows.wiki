# Windows Update Settings

Lasting rules for Windows Update: when updates arrive, restarts, what updates include, and sharing
downloads with other PCs. On the command line this category is called `updates`.

![The Update settings page](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/update-settings.png)

**When to use it:** when you want updates to behave differently every time, for example to arrive a
little later or not to restart the PC while you work. To pause updates for a while, stay on a
release, hide one update or repair updates, use [Windows Update Control](Windows-Update-Control).

**Where to start:** level *Basic*. Deferring updates also defers their security fixes, so keep
deferrals short.

**Command line:** `otw catalog list --category Updates` lists these settings, and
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
| [When updates arrive](#when-updates-arrive) | 8 |
| [Restarts and notifications](#restarts-and-notifications) | 7 |
| [What updates include](#what-updates-include) | 7 |
| [Sharing downloads with other PCs](#sharing-downloads-with-other-pcs) | 3 |

### When updates arrive

#### Defer feature updates by 30 days

🟢 Safe · Balanced level · takes effect at once

Holds new Windows feature (annual) updates for 30 days after Microsoft releases them, so early-rollout issues surface before the update reaches this device.

- **Why you might want it:** Feature updates are not security updates, so a short deferral costs nothing on the security side while avoiding day-one regressions. Documented Pro/Enterprise/Education; best-effort and unverified on Home.

<details><summary>Technical details</summary>

- Id: `updates.feature-updates.defer-30-days`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdates` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdatesPeriodInDays` = `30` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Defer feature updates by 90 days

🟢 Safe · Strict level · takes effect at once

Holds new Windows feature (annual) updates for 90 days after Microsoft releases them.

- **Why you might want it:** A quarter's deferral lets a feature release mature before it reaches this device without withholding any security patches. Documented Pro/Enterprise/Education; best-effort and unverified on Home.

<details><summary>Technical details</summary>

- Id: `updates.feature-updates.defer-90-days`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdates` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdatesPeriodInDays` = `90` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Defer feature updates by 180 days

🟡 Caution · Strict level · takes effect at once

Holds new Windows feature (annual) updates for 180 days after Microsoft releases them.

- **Why you might want it:** A long deferral keeps the device on the mature previous release for half a year. Combined with the annual cadence it can leave the device a full version behind, so it is a Strict-level choice. Security (quality) updates are unaffected.
- **Watch out for:** The device can stay a full Windows version behind the current release; ensure the running version does not reach end-of-servicing during the deferral window.

<details><summary>Technical details</summary>

- Id: `updates.feature-updates.defer-180-days`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdates` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdatesPeriodInDays` = `180` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Defer feature updates by 365 days

🟡 Caution · Strict level · takes effect at once

Holds new Windows feature (annual) updates for the maximum 365 days after Microsoft releases them.

- **Why you might want it:** The maximum supported feature deferral effectively skips a yearly release. Security (quality) updates still arrive, but the device must not be left on a release that reaches end-of-servicing during the window.
- **Watch out for:** The device can stay a full Windows version behind; the end-of-servicing warning must be heeded before the running release lapses.

<details><summary>Technical details</summary>

- Id: `updates.feature-updates.defer-365-days`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdates` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferFeatureUpdatesPeriodInDays` = `365` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Defer quality (security) updates by 7 days

🟠 Advanced · Strict level · takes effect at once

Holds the monthly quality (security) updates for 7 days after Microsoft releases them, so widespread install problems are known before this device patches.

- **Why you might want it:** A short quality deferral is a deliberate stability-over-immediacy trade for people who would rather wait a week than be first. It delays security fixes, so it is Advanced risk and Strict level; the maximum supported value is 30 days.
- **Watch out for:** Security updates are withheld for 7 days after release, leaving already-fixed vulnerabilities exposed on this device during that window.

<details><summary>Technical details</summary>

- Id: `updates.quality-updates.defer-7-days`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferQualityUpdates` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `DeferQualityUpdatesPeriodInDays` = `7` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Pin the feature release to 25H2

🟡 Caution · Strict level · takes effect at once

Keeps the device on Windows 11 25H2 (sets the TargetReleaseVersion trio) so it is not offered a newer feature release until 25H2 reaches end of servicing.

- **Why you might want it:** Pinning a specific supported release gives a stable, known platform. Both TargetReleaseVersionInfo and ProductVersion must be set for the pin to be honored; the pin expires at end-of-servicing and the device is then offered the newest applicable release.
- **Watch out for:** The device stays on 25H2 and is not offered a newer feature release until 25H2 reaches end of servicing; check 'otw updates status' for the days remaining.

<details><summary>Technical details</summary>

- Id: `updates.feature-release.pin-to-25h2`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `TargetReleaseVersion` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `TargetReleaseVersionInfo` = `25H2` (Sz)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ProductVersion` = `Windows 11` (Sz)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>
- Source: <https://learn.microsoft.com/windows/release-health/windows11-release-information>

</details>

#### Notify before installing updates

🟡 Caution · Balanced level · takes effect at once

Configures Automatic Updates so updates download automatically but Windows notifies you before installing them, letting you choose when the install and restart happen.

- **Why you might want it:** Keeps patches downloading in the background while giving control over the disruptive install/restart step. Documented Pro/Enterprise/Education; honored on Home only best-effort.
- **Watch out for:** Installs wait for you to act, so a patch can sit un-installed if you keep dismissing the notification; add a compliance deadline if you need guaranteed patching.

<details><summary>Technical details</summary>

- Id: `updates.automatic-updates.notify-before-install`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `NoAutoUpdate` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `AUOptions` = `3` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-wu-settings>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Auto-download and schedule daily install

🟡 Caution · Balanced level · takes effect at once

Configures Automatic Updates to download updates automatically and install them on a daily schedule (03:00), rather than waiting for you to trigger the install.

- **Why you might want it:** Keeps the machine reliably patched without manual intervention while confining installs to a chosen time; the scheduled alternative to notify-before-install. Documented Pro/Enterprise/Education.
- **Watch out for:** Updates install and can restart automatically on the schedule; pair with active hours or a compliance deadline to keep restarts out of the working day.

<details><summary>Technical details</summary>

- Id: `updates.automatic-updates.scheduled-install`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `NoAutoUpdate` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `AUOptions` = `4` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `ScheduledInstallDay` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `ScheduledInstallTime` = `3` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-wu-settings>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

### Restarts and notifications

#### Hide the organization name in update notifications

🟢 Safe · Balanced level · takes effect at once

On Microsoft Entra-joined devices, hides the organization name shown in Windows Update restart notifications.

- **Why you might want it:** A cosmetic, reversible preference with no functional effect; harmless on devices that are not Entra-joined.

<details><summary>Technical details</summary>

- Id: `updates.notifications.hide-organization-name`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Microsoft\WindowsUpdate\Orchestrator\Configurations`, `UsoDisableAADJAttribution` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-wu-settings>

</details>

#### Set active hours to 08:00-23:00

🟢 Safe · Balanced level · takes effect at once

Configures the Windows Update active-hours policy so automatic restarts do not happen between 08:00 and 23:00.

- **Why you might want it:** A sensible default that keeps update restarts out of the working day and evening; the exact hours can be tuned later. Documented Pro/Enterprise/Education.

<details><summary>Technical details</summary>

- Id: `updates.restart.active-hours-8-to-23`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `SetActiveHours` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ActiveHoursStart` = `8` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ActiveHoursEnd` = `23` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-restart>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Quality-update restart deadline (7 days, 2-day grace)

🟡 Caution · Balanced level · takes effect at once

Requires security (quality) updates to install within 7 days of being offered, with a 2-day grace period, and does not force a restart while you are actively using the device before the deadline.

- **Why you might want it:** Microsoft's recommended way to guarantee patching without surprise restarts: users control the restart until the deadline, after which the device restarts to stay secure.
- **Watch out for:** After the 7-day deadline plus the 2-day grace period, the device will restart to finish a quality update even outside active hours, with a 15-minute warning.

<details><summary>Technical details</summary>

- Id: `updates.restart.quality-deadline-7-grace-2`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22621 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `SetComplianceDeadline` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ConfigureDeadlineForQualityUpdates` = `7` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ConfigureDeadlineGracePeriod` = `2` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ConfigureDeadlineNoAutoRebootForQualityUpdates` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/wufb-compliancedeadlines>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Feature-update restart deadline (7 days, 7-day grace)

🟡 Caution · Balanced level · takes effect at once

Requires feature updates to install within 7 days of being offered, with a 7-day grace period, and does not force a restart while you are actively using the device before the deadline.

- **Why you might want it:** Applies the same deadline discipline to feature updates as to quality updates, with a longer grace period appropriate to the larger, less frequent feature update.
- **Watch out for:** After the 7-day deadline plus the 7-day grace period, the device will restart to finish a feature update even outside active hours, with a 15-minute warning.

<details><summary>Technical details</summary>

- Id: `updates.restart.feature-deadline-7-grace-7`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22621 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `SetComplianceDeadlineForFeatureUpdates` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ConfigureDeadlineForFeatureUpdates` = `7` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ConfigureDeadlineGracePeriodForFeatureUpdates` = `7` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ConfigureDeadlineNoAutoRebootForFeatureUpdates` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/wufb-compliancedeadlines>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Hide update notifications except restart warnings

🟢 Safe · Balanced level · takes effect at once

Sets the update notification level so Windows hides update notifications but still warns before a required restart.

- **Why you might want it:** Reduces update noise while keeping the one notification that matters — the restart warning — so a restart is never a complete surprise.

<details><summary>Technical details</summary>

- Id: `updates.notifications.hide-all-but-restart-warnings`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `SetUpdateNotificationLevel` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `UpdateNotificationLevel` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-restart>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Allow an 18-hour active-hours range

🟢 Safe · Balanced level · takes effect at once

Raises the maximum active-hours range to 18 hours so a wider working window can be protected from automatic update restarts.

- **Why you might want it:** By default Windows caps the active-hours span; this policy allows the full 18-hour maximum, useful alongside an active-hours policy on machines used across a long day. Documented Pro/Enterprise/Education.
- **Watch out for:** Only takes effect alongside an active-hours policy, and has no effect if 'No auto-restart with logged on users' or 'Always automatically restart at the scheduled time' is set.

<details><summary>Technical details</summary>

- Id: `updates.restart.active-hours-max-range-18`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `SetActiveHoursMaxRange` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ActiveHoursMaxRange` = `18` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-restart>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### No automatic restart while users are signed in

🟡 Caution · Balanced level · takes effect at once

Windows Update waits for a signed-in user to restart instead of restarting automatically to finish installing updates.

- **Why you might want it:** Prevents work loss from surprise restarts; updates still download and install, only the restart is deferred to the user.
- **Watch out for:** A machine can stay pending-restart (unpatched in memory) until someone restarts it; deadline policies override this.

<details><summary>Technical details</summary>

- Id: `updates.restart.no-auto-reboot-with-logged-on-users`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `NoAutoRebootWithLoggedOnUsers` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

### What updates include

#### Keep off-by-default new features off

🟢 Safe · Balanced level · takes effect at once

Turns on Temporary Enterprise Feature Control so features that ship disabled inside monthly cumulative updates stay off until a full feature update enables them.

- **Why you might want it:** Avoids surprise mid-cycle behavior changes on a managed device; the feature set only moves when the annual feature update lands. Documented for Windows 11 22H2 and later.

<details><summary>Technical details</summary>

- Id: `updates.features.keep-new-features-off`
- Changes: the whole PC
- For: Pro, Enterprise, Education; build 22621 or later
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `AllowTemporaryEnterpriseFeatureControl` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Don't send malware-removal infection reports

🟢 Safe · Balanced level · takes effect at once

Stops the monthly Malicious Software Removal Tool from sending infection details to Microsoft. The tool still runs and cleans; only the report is suppressed.

- **Why you might want it:** Removes a telemetry flow without weakening protection — the MSRT is not an antivirus and Microsoft Defender covers the same malware families continuously.

<details><summary>Technical details</summary>

- Id: `updates.msrt.do-not-report-infections`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\MRT`, `DontReportInfectionInformation` = `1` (Dword)
- Source: <https://support.microsoft.com/en-us/topic/remove-specific-prevalent-malware-with-windows-malicious-software-removal-tool-kb890830-ba51b71f-39cd-cdec-73eb-61979b0661e0>

</details>

#### Turn off Microsoft Store app auto-updates

🟠 Advanced · Strict level · takes effect at once

Sets the Microsoft Store policy so apps are not downloaded and installed automatically. You update Store apps manually from the Store's Library page.

- **Why you might want it:** Gives control over when Store apps change. It is a deliberate trade-off: Store apps stop patching themselves, so it is Advanced risk and Strict level, and you must remember to update them.
- **Watch out for:** Microsoft Store apps — including WebView2-based and security-relevant apps such as the Windows Security helpers, Photos and Terminal — stop updating themselves and can go stale until you update them manually.

<details><summary>Technical details</summary>

- Id: `updates.store.disable-app-auto-update`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsStore`, `AutoDownload` = `2` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-windowsstore>

</details>

#### Let me choose optional and preview updates

🟢 Safe · Balanced level · takes effect at once

Enables the 'Get the latest updates as soon as they're available' toggle and leaves the choice of optional and preview updates to you (AllowOptionalContent = 3).

- **Why you might want it:** On policy-managed devices optional updates are otherwise hidden; this restores user choice without forcing early rollouts on.

<details><summary>Technical details</summary>

- Id: `updates.optional-content.let-user-choose`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `SetAllowOptionalContent` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `AllowOptionalContent` = `3` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Get updates for other Microsoft products

🟢 Safe · Basic level · takes effect at once

Registers the Microsoft Update service with Automatic Updates so security and quality updates for other Microsoft products (.NET, Office MSI, SQL Server, Visual Studio) arrive through Windows Update.

- **Why you might want it:** Broadens patch coverage beyond the OS to the rest of the installed Microsoft stack, a security win; the same as the Settings toggle 'Receive updates for other Microsoft products'. Documented Pro/Enterprise/Education; the Settings toggle and the WUA API work on Home too.
- **Watch out for:** Turning this off later stops security updates for .NET, Office MSI and other Microsoft products from arriving through Windows Update.

<details><summary>Technical details</summary>

- Id: `updates.microsoft-update.enable`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`, `AllowMUUpdateService` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

#### Exclude drivers from Windows Update

🟡 Caution · Balanced level · takes effect at once

Stops Windows Update from offering driver updates together with quality updates. Drivers can still be installed manually or from the vendor.

- **Why you might want it:** Vendor drivers (GPU, audio, chipset) are often newer or better tuned than the ones Windows Update pushes, and a bad automatic driver is a common cause of regressions.
- **Watch out for:** New hardware may need a manually installed driver; security fixes shipped as driver updates are not offered automatically.

<details><summary>Technical details</summary>

- Id: `updates.drivers.exclude-from-quality-updates`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ExcludeWUDriversInQualityUpdate` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>
- Source: <https://learn.microsoft.com/windows/deployment/update/waas-configure-wufb>

</details>

#### Block Windows Insider preview builds

🟢 Safe · Balanced level · takes effect at once

Prevents the device from being enrolled in Windows Insider flighting and receiving preview builds.

- **Why you might want it:** Preview builds are unsupported on production machines and change behavior under any hardening profile.
- **Watch out for:** The Windows Insider Program page in Settings is disabled.

<details><summary>Technical details</summary>

- Id: `updates.insider.block-preview-builds`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ManagePreviewBuilds` = `1` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`, `ManagePreviewBuildsPolicyValue` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-update>

</details>

### Sharing downloads with other PCs

#### Delivery Optimization: no peer sharing (HTTP only)

🟢 Safe · Strict level · takes effect at once

Sets Delivery Optimization download mode to HTTP only (0), so update content comes only from Microsoft and is never shared with or from other devices.

- **Why you might want it:** The documented way to turn off peer-to-peer update sharing entirely — no LAN or internet peers — for privacy and predictable bandwidth. Windows Update itself is unaffected.

<details><summary>Technical details</summary>

- Id: `updates.delivery-optimization.http-only`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization`, `DODownloadMode` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/do/waas-delivery-optimization-reference>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-deliveryoptimization>

</details>

#### Delivery Optimization: simple mode (no cloud service)

🟡 Caution · Strict level · takes effect at once

Sets Delivery Optimization download mode to Simple (99) so it uses neither peers nor the Delivery Optimization cloud service — updates download directly from Microsoft.

- **Why you might want it:** For isolated or privacy-sensitive networks that want no contact with the Delivery Optimization cloud metadata service at all. Nothing breaks, but Microsoft Connected Cache and peer acceleration are lost.
- **Watch out for:** Delivery Optimization's cloud service, peer sharing and Microsoft Connected Cache are all disabled, so large updates download directly and can be slower.

<details><summary>Technical details</summary>

- Id: `updates.delivery-optimization.simple-mode`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization`, `DODownloadMode` = `99` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/do/waas-delivery-optimization-reference>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-deliveryoptimization>

</details>

#### Delivery Optimization: LAN peers only

🟢 Safe · Strict level · takes effect at once

Sets Delivery Optimization download mode to LAN (1) so update content is shared with devices on the same local network but never uploaded to the internet.

- **Why you might want it:** Stops upstream bandwidth use and internet peer connections while keeping the LAN caching benefit; Windows Update itself is unaffected.

<details><summary>Technical details</summary>

- Id: `updates.delivery-optimization.lan-only`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeliveryOptimization`, `DODownloadMode` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/deployment/do/waas-delivery-optimization-reference>
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-deliveryoptimization>

</details>
<!-- settings:end -->
