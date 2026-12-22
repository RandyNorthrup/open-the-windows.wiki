# Performance Settings

Background services, scheduled tasks, visual effects, power, gaming and storage.

![The Performance page with background services](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/performance.png)

**When to use it:** when a PC runs things in the background that you never use, or when you prefer
fewer animations.

**Where to start:** level *Balanced*. Change a few at a time and see whether you notice a
difference. Before you turn off a service, read what depends on it.

**Command line:** `otw catalog list --category Performance` lists these settings, and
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
| [Background services](#background-services) | 29 |
| [Scheduled tasks](#scheduled-tasks) | 9 |
| [Visual effects](#visual-effects) | 7 |
| [Power and battery](#power-and-battery) | 8 |
| [Gaming](#gaming) | 4 |
| [Storage](#storage) | 3 |

### Background services

#### Disable the Connected User Experiences and Telemetry service

🟡 Caution · Balanced level · takes effect at once

Sets the DiagTrack service to Disabled and stops it. This is the service that batches and uploads diagnostic data.

- **Why you might want it:** Removes a persistent background uploader. On managed devices it also breaks Windows Update for Business reports, Update Compliance and some Defender for Endpoint features, so it is Balanced, not Basic.
- **Watch out for:** Windows Update for Business reports, Update Compliance and Endpoint Analytics stop receiving data from this device.
- **Watch out for:** Feature updates may re-enable the service; the drift task re-applies.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-diagtrack`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `DiagTrack` set to Disabled (normally Automatic)
- Source: <https://learn.microsoft.com/windows/privacy/configure-windows-diagnostic-data-in-your-organization>
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Disable the AllJoyn Router service

🟡 Caution · Balanced level · takes effect at once · **Draft**

Sets the AllJoyn Router (AJRouter) service to Disabled and stops it. AllJoyn was an IoT device-interoperability transport.

- **Why you might want it:** AllJoyn was retired and the service was removed in Windows 11 24H2; on earlier builds nothing on a normal desktop uses it. It is trigger-started, so this only ensures it can never start.
- **Watch out for:** AllJoyn IoT device discovery and control (rare) stops working.
- **Watch out for:** The service is removed entirely on Windows 11 24H2, where this is a harmless no-op.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-alljoyn-router`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `AJRouter` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/removed-features>

</details>

#### Disable the ActiveX Installer service

🟡 Caution · Balanced level · takes effect at once

Sets the ActiveX Installer (AxInstSV) service to Disabled and stops it. It handles installation of ActiveX controls for legacy Internet Explorer.

- **Why you might want it:** ActiveX is an Internet Explorer feature that modern browsers do not use; Microsoft lists this service as safe to disable.
- **Watch out for:** Legacy sites that install ActiveX controls through Internet Explorer or IE mode can no longer do so.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-activex-installer`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `AxInstSV` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Fax service

🟡 Caution · Balanced level · takes effect at once

Sets the Fax service to Disabled and stops it.

- **Why you might want it:** The Fax service is only used by the Windows Fax and Scan app and is not present on recent clean installs; disabling it reclaims a background service on machines with no fax modem.
- **Watch out for:** Sending and receiving faxes through Windows Fax and Scan stops working.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-fax`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `Fax` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Windows Mobile Hotspot service

🟡 Caution · Balanced level · takes effect at once

Sets the Windows Mobile Hotspot (icssvc) service to Disabled and stops it.

- **Why you might want it:** The service backs the Mobile Hotspot feature and is trigger-started; disabling it prevents sharing this PC's connection over Wi-Fi for users who never use that feature.
- **Watch out for:** The Mobile Hotspot feature (sharing this PC's internet connection over Wi-Fi) can no longer be turned on.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-mobile-hotspot`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `icssvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Geolocation service

🟡 Caution · Strict level · takes effect at once

Sets the Geolocation service (lfsvc) to Disabled and stops it, so Windows and apps can no longer determine this device's location.

- **Why you might want it:** Removes the system-wide location provider (GPS, Wi-Fi and IP based). This is a privacy control; because it also breaks several convenience features it is a Strict-tier opt-in. The per-app location consent toggle is a lighter alternative.
- **Watch out for:** Location stops working for all apps, Maps, weather-widget location and Find My Device.
- **Watch out for:** Automatic time-zone (Set time zone automatically) can no longer update, because it depends on this service.
- **Watch out for:** Wi-Fi-based location is unavailable.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-geolocation`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `lfsvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable the Downloaded Maps Manager service

🟡 Caution · Balanced level · takes effect at once

Sets the Downloaded Maps Manager (MapsBroker) service to Disabled and stops it.

- **Why you might want it:** The service only maintains offline maps for the deprecated Maps app; Microsoft lists it as safe to disable. It starts automatically (delayed), so disabling it removes one delayed-autostart service.
- **Watch out for:** Offline maps in the (deprecated) Windows Maps app no longer download or update.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-downloaded-maps-manager`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `MapsBroker` set to Disabled (normally AutomaticDelayed)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable Network Connected Devices Auto-Setup

🟡 Caution · Balanced level · takes effect at once

Sets the Network Connected Devices Auto-Setup (NcdAutoSetup) service to Disabled and stops it.

- **Why you might want it:** The service automatically discovers and sets up networked devices such as printers and smart TVs it finds on the LAN; disabling it stops that automatic reach-out, a small privacy win. Devices can still be added manually.
- **Watch out for:** Network devices (printers, media receivers, TVs) are no longer set up automatically when discovered; add them manually instead.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-network-device-auto-setup`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `NcdAutoSetup` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Program Compatibility Assistant service

🟡 Caution · Balanced level · takes effect at once

Sets the Program Compatibility Assistant (PcaSvc) service to Disabled and stops it.

- **Why you might want it:** PCA shows 'this app might not have installed correctly' prompts, auto-applies compatibility modes and reports application-install data to Windows telemetry; Microsoft lists it as safe to disable. It starts automatically (delayed).
- **Watch out for:** Compatibility-assistant prompts and automatic compatibility-mode application no longer appear.
- **Watch out for:** Application-install signals are no longer sent to Windows telemetry.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-program-compatibility-assistant`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `PcaSvc` set to Disabled (normally AutomaticDelayed)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Phone Service

🟡 Caution · Strict level · takes effect at once

Sets the Phone Service (PhoneSvc) to Disabled and stops it.

- **Why you might want it:** The service backs telephony state for Phone Link calling and some VoIP dialer integration. Disabling it is a Strict-tier opt-in for users who do not use PC calling.
- **Watch out for:** Phone Link calling and VoIP apps that rely on the dialer integration (for example Teams calling) may stop working.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-phone-service`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `PhoneSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Windows PushToInstall service

🟡 Caution · Balanced level · takes effect at once

Sets the Windows PushToInstall (PushToInstall) service to Disabled and stops it.

- **Why you might want it:** The service lets the Microsoft Store push a remote install to this device from a web page ('install to my devices'); disabling it removes that remote-install channel.
- **Watch out for:** Installing a Store app remotely from microsoft.com to this device no longer works; install from the Store on the device instead.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-push-to-install`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `PushToInstall` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Keep the Remote Registry service disabled

🟢 Safe · Basic level · takes effect at once

Ensures the Remote Registry (RemoteRegistry) service is set to Disabled and stopped, so the registry cannot be edited from another computer over the network.

- **Why you might want it:** Remote Registry lets remote users modify this machine's registry and is a well-known attack surface. It ships Disabled; this control re-asserts that state if something enabled it.
- **Watch out for:** Remote registry administration of this PC from another computer is not possible (it is not by default).

<details><summary>Technical details</summary>

- Id: `performance.services.disable-remote-registry`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `RemoteRegistry` set to Disabled (normally Disabled)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Retail Demo service

🟡 Caution · Balanced level · takes effect at once

Sets the Retail Demo (RetailDemo) service to Disabled and stops it.

- **Why you might want it:** Retail Demo mode is only used on store display units; it is never needed on a personal machine.
- **Watch out for:** Retail demo mode cannot be activated (it is a store-display feature).

<details><summary>Technical details</summary>

- Id: `performance.services.disable-retail-demo`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `RetailDemo` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Payments and NFC/SE Manager service

🟡 Caution · Balanced level · takes effect at once

Sets the Payments and NFC/SE Manager (SEMgrSvc) service to Disabled and stops it.

- **Why you might want it:** The service manages NFC tap-to-pay and secure-element payments; on desktops and laptops without NFC hardware it never does anything.
- **Watch out for:** NFC tap-to-pay and secure-element payment features stop working on devices that have NFC hardware.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-nfc-payments`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `SEMgrSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Recommended Troubleshooting service

🟡 Caution · Balanced level · takes effect at once

Sets the Recommended Troubleshooting (TroubleshootingSvc) service to Disabled and stops it.

- **Why you might want it:** The service runs the automatic ('recommended') troubleshooters that Microsoft pushes to the device; disabling it stops Windows from downloading and applying those automatically.
- **Watch out for:** Windows no longer automatically downloads and applies recommended troubleshooters.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-recommended-troubleshooting`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `TroubleshootingSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Wallet service

🟡 Caution · Balanced level · takes effect at once

Sets the WalletService to Disabled and stops it.

- **Why you might want it:** The Wallet feature is defunct on Windows 11; Microsoft lists the service as safe to disable.
- **Watch out for:** The (defunct) Wallet feature is unavailable.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-wallet-service`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `WalletService` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the WebClient (WebDAV) service

🟢 Safe · Balanced level · takes effect at once

Sets the WebClient (WebDAV) service to Disabled and stops it, removing the Windows WebDAV redirector.

- **Why you might want it:** WebDAV was deprecated in November 2023 and the redirector is a known credential-leak vector (NTLM leak to remote WebDAV shares). Disabling it is a recommended hardening step for machines that do not open WebDAV or SharePoint UNC paths.
- **Watch out for:** The \\\\server@SSL\\ WebDAV UNC path form and SharePoint 'Open with Explorer' no longer work.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-webclient-webdav`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `WebClient` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features>

</details>

#### Disable the Windows Insider service

🟡 Caution · Balanced level · takes effect at once

Sets the Windows Insider (wisvc) service to Disabled and stops it.

- **Why you might want it:** The service only supports the Windows Insider Program (preview-build flighting); it is unused on production machines.
- **Watch out for:** Enrolling this device in the Windows Insider Program and receiving Insider preview flights no longer works until re-enabled.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-windows-insider`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `wisvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable Windows Media Player Network Sharing

🟡 Caution · Balanced level · takes effect at once

Sets the Windows Media Player Network Sharing (WMPNetworkSvc) service to Disabled and stops it.

- **Why you might want it:** The service only streams a Windows Media Player library to other DLNA devices; it is present only when Windows Media Player is installed and is unused on most machines.
- **Watch out for:** Streaming a Windows Media Player library to other devices over the network (DLNA) stops working.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-wmp-network-sharing`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `WMPNetworkSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Parental Controls service

🟡 Caution · Balanced level · takes effect at once

Sets the Parental Controls (WpcMonSvc) service to Disabled and stops it.

- **Why you might want it:** The service backs Microsoft Family Safety monitoring; on machines with no child accounts it never does anything.
- **Watch out for:** Microsoft Family Safety parental-control monitoring and enforcement stop working for child accounts on this PC.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-parental-controls`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `WpcMonSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Windows AI Fabric service

🟡 Caution · Strict level · takes effect at once

Sets the Windows AI Fabric (WSAIFabricSvc) service to Disabled and stops it. The service hosts the on-device AI models used by Copilot+ features.

- **Why you might want it:** On Copilot+ PCs this service runs on-device inference for Recall, Click to Do and related AI features. Disabling it (Strict) removes that on-device AI processing; on hardware without Copilot+ the service is absent and this is a no-op.
- **Watch out for:** Recall, Click to Do and other on-device Copilot+ AI features stop working.
- **Watch out for:** Only present on Copilot+ PCs running 24H2 or later; a no-op elsewhere.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-ai-fabric`
- Changes: the whole PC
- For: build 26100 or later
- Service: `WSAIFabricSvc` set to Disabled (normally Automatic)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable the Windows Mixed Reality services

🟡 Caution · Balanced level · takes effect at once · **Draft**

Sets the Windows Mixed Reality services (SharedRealitySvc, MixedRealityOpenXRSvc, spectrum, perceptionsimulation) and the VacSvc volumetric audio compositor to Disabled and stops them.

- **Why you might want it:** Windows Mixed Reality was removed in Windows 11 24H2; on earlier builds these services only run with a WMR headset. Disabling them reclaims several background services on machines that never use WMR.
- **Watch out for:** Windows Mixed Reality headsets and the OpenXR-via-WMR runtime stop working.
- **Watch out for:** These services are removed in Windows 11 24H2, where the change is a harmless no-op.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-mixed-reality`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `SharedRealitySvc` set to Disabled (normally Manual)
- Service: `MixedRealityOpenXRSvc` set to Disabled (normally Manual)
- Service: `spectrum` set to Disabled (normally Manual)
- Service: `perceptionsimulation` set to Disabled (normally Manual)
- Service: `VacSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/removed-features>

</details>

#### Disable the Peer Networking (PNRP) services

🟡 Caution · Balanced level · takes effect at once · **Draft**

Sets the Peer Name Resolution Protocol and peer-networking services (p2pimsvc, p2psvc, PNRPsvc, PNRPAutoReg) to Disabled and stops them.

- **Why you might want it:** The PNRP peer-networking APIs were removed in Windows 11 24H2 and were only ever used by HomeGroup and a few legacy peer applications.
- **Watch out for:** Legacy peer-to-peer applications and PNRP name resolution stop working.
- **Watch out for:** PNRP is removed in Windows 11 24H2, where the change is a harmless no-op.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-peer-networking-pnrp`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `p2pimsvc` set to Disabled (normally Manual)
- Service: `p2psvc` set to Disabled (normally Manual)
- Service: `PNRPsvc` set to Disabled (normally Manual)
- Service: `PNRPAutoReg` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows/whats-new/removed-features>

</details>

#### Disable the sensor services

🟡 Caution · Strict level · takes effect at once

Sets the sensor services (SensorService, SensorDataService, SensrSvc) to Disabled and stops them.

- **Why you might want it:** On a desktop with no orientation, ambient-light or location sensors these services do nothing useful; disabling them is a Strict-tier option. On laptops, tablets and 2-in-1s they drive real features and this should not be applied there.
- **Watch out for:** Automatic screen rotation, adaptive (ambient-light) brightness, sensor-based location and some Windows Hello sensor paths stop working.
- **Watch out for:** Recommended only for desktops without sensors.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-sensor-services`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `SensorService` set to Disabled (normally Manual)
- Service: `SensorDataService` set to Disabled (normally Manual)
- Service: `SensrSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable SSDP Discovery and UPnP Device Host

🟡 Caution · Strict level · takes effect at once

Sets the SSDP Discovery (SSDPSRV) and UPnP Device Host (upnphost) services to Disabled and stops them.

- **Why you might want it:** SSDP/UPnP discovery is used to find and cast to networked media devices; Microsoft lists it as safe to disable. It is a Strict-tier option because it removes device-casting discovery.
- **Watch out for:** DLNA and cast-to-device discovery, some smart-TV and networked-printer discovery, and Xbox console streaming stop working.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-ssdp-upnp`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `SSDPSRV` set to Disabled (normally Manual)
- Service: `upnphost` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Xbox Live services

🟡 Caution · Strict level · takes effect at once

Sets the Xbox Live services (XblAuthManager, XblGameSave, XboxNetApiSvc, XboxGipSvc) to Disabled and stops them.

- **Why you might want it:** These services back Xbox app sign-in, cloud game saves, Xbox networking and controller/accessory management. Disabling them (Strict) suits users who do not use Xbox or Game Pass; gamers should keep them.
- **Watch out for:** The Xbox app, Game Pass, cloud saves for Xbox Live titles and Xbox controller firmware / accessory management stop working.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-xbox-services`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Service: `XblAuthManager` set to Disabled (normally Manual)
- Service: `XblGameSave` set to Disabled (normally Manual)
- Service: `XboxNetApiSvc` set to Disabled (normally Manual)
- Service: `XboxGipSvc` set to Disabled (normally Manual)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Messaging (SMS) user service

🟡 Caution · Balanced level · needs you to sign out and in

Sets the per-user Messaging service (MessagingService) start type to Disabled via its service template key, so it does not start for any user after sign-in.

- **Why you might want it:** The service only provides SMS text messaging through Phone Link; on machines that do not use Phone Link SMS it is unused. Because it is a per-user (template) service, this is written to the template key and takes effect at next sign-in.
- **Watch out for:** SMS text messaging through Phone Link stops working.
- **Watch out for:** Takes effect at next sign-in because it is a per-user service.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-messaging`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\MessagingService`, `Start` = `4` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the Contact Data indexing user service

🟡 Caution · Balanced level · needs you to sign out and in

Sets the per-user Contact Data service (PimIndexMaintenanceSvc) start type to Disabled via its service template key.

- **Why you might want it:** The service indexes contact data for the People and Mail experiences, which are removed on current Windows 11; it is unused on those builds. As a per-user (template) service it is written to the template key and applies at next sign-in.
- **Watch out for:** Contact indexing for People and Mail-style experiences stops.
- **Watch out for:** Takes effect at next sign-in because it is a per-user service.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-contact-data-indexing`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\PimIndexMaintenanceSvc`, `Start` = `4` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

#### Disable the User Data Storage and Access user services

🟡 Caution · Balanced level · needs you to sign out and in

Sets the per-user User Data Storage (UnistoreSvc) and User Data Access (UserDataSvc) services to Disabled via their service template keys.

- **Why you might want it:** These services store and broker Mail, People and Calendar data for the built-in apps that have been removed from current Windows 11; Microsoft lists them as safe to disable. As per-user (template) services they are written to the template keys and apply at next sign-in.
- **Watch out for:** Apps that read Mail, People or Calendar data through these services lose access to it.
- **Watch out for:** Takes effect at next sign-in because these are per-user services.

<details><summary>Technical details</summary>

- Id: `performance.services.disable-user-data-storage`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\UnistoreSvc`, `Start` = `4` (Dword)
- Registry: `HKLM\SYSTEM\CurrentControlSet\Services\UserDataSvc`, `Start` = `4` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows-server/security/windows-services/security-guidelines-for-disabling-system-services-in-windows-server>

</details>

### Scheduled tasks

#### Disable the Compatibility Appraiser scheduled task

🟡 Caution · Balanced level · takes effect at once

Disables the Application Experience task that periodically inventories installed software and hardware for compatibility telemetry.

- **Why you might want it:** The appraiser causes noticeable CPU/disk bursts and its output only feeds diagnostic data. Feature-update readiness checks run their own appraiser pass, so upgrades still work.
- **Watch out for:** Windows Update for Business / Update Compliance readiness data for this device is stale.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-compatibility-appraiser`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Application Experience\Microsoft Compatibility Appraiser Exp` off
- Source: <https://learn.microsoft.com/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services>

</details>

#### Disable the startup-apps notification task

🟢 Safe · Basic level · takes effect at once

Disables the Application Experience StartupAppTask, which scans your startup entries and raises the 'you have too many startup apps' notification.

- **Why you might want it:** The task exists only to surface a startup-app toast. Disabling it removes a small logon-time scan and the notification; the startup apps themselves are unaffected.
- **Watch out for:** You no longer receive the 'you have too many startup apps' notification.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-startup-app-task`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Application Experience\StartupAppTask` off
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable Windows Maps background tasks

🟢 Safe · Basic level · takes effect at once

Disables the Windows Maps toast task (MapsToastTask) and the offline-map update task (MapsUpdateTask).

- **Why you might want it:** Windows Maps is deprecated; these tasks only show Maps toasts and download offline-map updates in the background. Disabling them stops that periodic download and notification work.
- **Watch out for:** Offline maps in the Windows Maps app no longer update automatically.
- **Watch out for:** Windows Maps is a deprecated app.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-maps-tasks`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Maps\MapsToastTask` off
- Scheduled task: `\Microsoft\Windows\Maps\MapsUpdateTask` off
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable the Xbox cloud game-save sync task

🟡 Caution · Strict level · takes effect at once

Disables XblGameSaveTask, which syncs Xbox Live cloud saves for supported titles in the background.

- **Why you might want it:** On PCs that do not play Xbox Live titles this task is idle background work. Gamers who rely on cloud saves should leave it enabled, so this is a Strict, opt-in change.
- **Watch out for:** Xbox Live cloud saves for supported titles stop syncing from this device.
- **Watch out for:** Gamers who use Xbox cloud saves should keep this task enabled.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-xbox-game-save-sync`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\XblGameSave\XblGameSaveTask` off
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable the speech-model download task

🟡 Caution · Balanced level · takes effect at once

Disables SpeechModelDownload, which downloads and updates voice-typing and Narrator speech models in the background.

- **Why you might want it:** If you do not use voice typing or Narrator, this task is background download work you can stop. Existing speech models keep working; only automatic updates stop.
- **Watch out for:** Voice typing and Narrator speech models no longer update automatically.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-speech-model-download`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Speech\SpeechModelDownloadTask` off
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable the recommended-troubleshooting tasks

🟢 Safe · Balanced level · takes effect at once

Disables the Diagnosis Scheduled and RecommendedTroubleshootingScanner tasks that scan for and suggest automatic troubleshooters.

- **Why you might want it:** These tasks periodically check for recommended troubleshooters. Disabling them stops that background scan; you can still run troubleshooters manually from Settings.
- **Watch out for:** Windows no longer scans for or offers automatic 'recommended' troubleshooters. Manual troubleshooters in Settings still work.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-recommended-troubleshooting`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Diagnosis\Scheduled` off
- Scheduled task: `\Microsoft\Windows\Diagnosis\RecommendedTroubleshootingScanner` off
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Disable the Windows Backup app-inventory task

🟡 Caution · Balanced level · takes effect at once

Disables MareBackup, the Application Experience task that inventories installed Win32 apps for the Windows Backup app-list restore feature.

- **Why you might want it:** The task periodically catalogs installed desktop apps so Windows Backup can restore the list on a new PC. If you do not use Windows Backup app restore, this is background disk work you can stop.
- **Watch out for:** Windows Backup can no longer restore your list of installed Win32 apps to a new PC.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-mare-backup`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Application Experience\MareBackup` off
- Source: <https://github.com/ChrisTitusTech/winutil>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Disable the Program Compatibility Assistant patch-DB task

🟡 Caution · Balanced level · takes effect at once

Disables PcaPatchDbTask, which updates the Program Compatibility Assistant patch database.

- **Why you might want it:** The task only refreshes the compatibility patch database used to apply shims to older apps. Existing shims still apply; disabling it stops the periodic database update.
- **Watch out for:** The Program Compatibility Assistant patch database stops receiving updates; compatibility fixes already applied continue to work.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-pca-patch-db`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Application Experience\PcaPatchDbTask` off
- Source: <https://github.com/ChrisTitusTech/winutil>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Disable the Family Safety enforcement tasks

🟠 Advanced · Strict level · takes effect at once

Disables the Shell FamilySafetyMonitor and FamilySafetyRefreshTask tasks that enforce Microsoft Family (parental control) limits.

- **Why you might want it:** On a PC with no child accounts these tasks enforce controls that never apply, so they are safe to disable. If any Microsoft Family child account is configured, leave them enabled: disabling them stops screen-time and content limits.
- **Watch out for:** If any Microsoft Family (child) accounts are configured on this PC, their screen-time and content limits stop being enforced.
- **Watch out for:** Only disable when there are no child accounts on this device.

<details><summary>Technical details</summary>

- Id: `performance.tasks.disable-family-safety`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Scheduled task: `\Microsoft\Windows\Shell\FamilySafetyMonitor` off
- Scheduled task: `\Microsoft\Windows\Shell\FamilySafetyRefreshTask` off
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

### Visual effects

#### Turn off transparency effects

🟢 Safe · Balanced level · takes effect at once

Disables Acrylic/Mica window transparency for the interactive user.

- **Why you might want it:** Compositing the blurred backdrops costs GPU time; turning it off is a small but real win on integrated graphics, virtual machines and remote sessions. Default is on; the flat surfaces still respect the accent color.
- **Watch out for:** Acrylic and Mica transparency in the Start menu, taskbar and window backdrops is replaced by solid color.

<details><summary>Technical details</summary>

- Id: `performance.visual.transparency-off`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize`, `EnableTransparency` = `0` (Dword)
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Turn off window and taskbar animations

🟢 Safe · Balanced level · needs you to sign out and in

Disables minimize/maximize window animations and taskbar animations for the interactive user.

- **Why you might want it:** The animation timelines add latency to every window and taskbar interaction; removing them makes the shell feel instant and saves a little GPU work, most noticeable on low-end hardware, VMs and RDP. Defaults are on.
- **Watch out for:** Windows and taskbar items snap open/closed with no motion; this mirrors the Settings > Accessibility > Visual effects > Animation effects toggle.

<details><summary>Technical details</summary>

- Id: `performance.visual.animations-off`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Control Panel\Desktop\WindowMetrics`, `MinAnimate` = `0` (Sz)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `TaskbarAnimations` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Reduce menu show delay

🟢 Safe · Basic level · needs you to sign out and in

Lowers the hover delay before submenus and hover menus appear, for the interactive user.

- **Why you might want it:** The stock 400 ms delay makes menus feel sluggish. 200 ms is a responsive compromise that still avoids the twitchy feel some users get at 0. Purely a perceived-responsiveness change.

<details><summary>Technical details</summary>

- Id: `performance.visual.menu-show-delay`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Control Panel\Desktop`, `MenuShowDelay` = `200` (Sz)
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Turn off Aero Shake (title-bar window shake)

🟢 Safe · Basic level · needs File Explorer restarted

Disables the gesture that minimizes other windows when you shake a title bar, for the interactive user.

- **Why you might want it:** Removes an easily triggered accidental gesture. Windows 11 already hides the feature behind a Settings toggle; this makes the off state explicit. No performance cost either way.

<details><summary>Technical details</summary>

- Id: `performance.visual.aero-shake-off`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `DisallowShaking` = `1` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Turn off Snap Assist suggestions and flyouts

🟢 Safe · Basic level · needs File Explorer restarted

Disables the Snap Assist window suggestions, the snap-layouts flyout and the top-of-screen snap bar, while leaving keyboard/drag snapping working.

- **Why you might want it:** Removes the pop-ups that appear when you snap or hover the maximize button. Windows still snaps via drag and Win+arrow. This is a preference/annoyance change; the perceived benefit is real on lower-end hardware.
- **Watch out for:** The 'snap another window' suggestion grid, the maximize-button layout flyout and the drag-to-top snap bar no longer appear.

<details><summary>Technical details</summary>

- Id: `performance.visual.snap-assist-off`
- Changes: the signed-in user's own settings
- For: build 22621 or later
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `SnapAssist` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `EnableSnapAssistFlyout` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced`, `EnableSnapBar` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>

</details>

#### Turn off the acrylic blur on the sign-in screen

🟢 Safe · Basic level · takes effect at once

Applies the policy that shows a clear (unblurred) background on the logon screen.

- **Why you might want it:** Skips rendering the acrylic blur when the lock/sign-in screen is drawn, so the background image shows sharply and the screen paints a touch faster. Machine-wide policy value.

<details><summary>Technical details</summary>

- Id: `performance.visual.lock-screen-blur-off`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\System`, `DisableAcrylicBackgroundOnLogon` = `1` (Dword)
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Turn off Windows Ink Workspace

🟡 Caution · Strict level · needs you to sign out and in

Applies the policy that disables the Windows Ink Workspace / pen menu machine-wide.

- **Why you might want it:** On devices without a pen this removes an unused surface and its background wiring. This is an opt-in change for users who never use the pen menu.
- **Watch out for:** The pen menu / Windows Ink Workspace is no longer available, including on pen-capable devices.

<details><summary>Technical details</summary>

- Id: `performance.visual.windows-ink-workspace-off`
- Changes: the whole PC
- For: Pro, Enterprise, Education
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\WindowsInkWorkspace`, `AllowWindowsInkWorkspace` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-windowsinkworkspace>

</details>

### Power and battery

#### Activate the High performance power plan

🟠 Advanced · Strict level · takes effect at once

Sets the active power scheme to the built-in High performance plan.

- **Why you might want it:** Keeps the processor at a high minimum state and disables core parking and USB selective suspend, trading power for lower latency. The gain on modern desktop CPUs is marginal (they ramp in milliseconds); it is desktop-only because it drains laptop batteries and adds heat.
- **Watch out for:** Minimum processor state stays at 100%, core parking and USB selective suspend are off, so idle power, heat and fan noise rise.
- **Watch out for:** On laptops this sharply reduces battery life; on Modern Standby laptops only the Balanced plan exists, so activation may have no effect.
- **Watch out for:** Revert restores the Balanced plan (381b4222-f694-41f0-9685-ff5bb260df2e).

<details><summary>Technical details</summary>

- Id: `performance.power.high-performance-plan`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `powercfg.exe /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c`
- Source: <https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Add and activate the Ultimate Performance power plan

🟠 Advanced · Strict level · takes effect at once

Copies Windows' hidden Ultimate Performance scheme into a plan of its own (GUID 3ff9831b-6f80-4830-8178-736cd4229e7b) and makes it active. Reverting switches back to the plan that was active before and deletes only that copy; Windows' own template is never touched.

- **Why you might want it:** Microsoft's Ultimate Performance plan removes fine-grained power-management micro-latencies on top of High performance. The measurable benefit is limited to latency-sensitive workstation workloads; Windows hides this plan on battery-powered systems by design, so it is desktop-only.
- **Watch out for:** Same idle-power, heat and fan-noise cost as High performance, plus higher steady-state idle power.
- **Watch out for:** Microsoft hides this plan on laptops and battery devices; do not use it on portable hardware.
- **Watch out for:** Revert deletes the added scheme and returns to the Balanced plan (381b4222-f694-41f0-9685-ff5bb260df2e).

<details><summary>Technical details</summary>

- Id: `performance.power.ultimate-performance`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `powercfg.exe -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61 3ff9831b-6f80-4830-8178-736cd4229e7b`
- Command: `powercfg.exe /setactive 3ff9831b-6f80-4830-8178-736cd4229e7b`
- Source: <https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Turn off Fast Startup (hiberboot)

🟡 Caution · Balanced level · needs a restart of the PC

Sets HiberbootEnabled to 0 so shutdown performs a full kernel shutdown instead of a hybrid hibernate.

- **Why you might want it:** Fast Startup keeps a hibernated kernel session across shutdowns, which causes NTFS volume-locking in dual-boot setups and leaves some drivers, network adapters and Wake-on-LAN in odd states. Disabling it makes every shutdown fully reset the kernel at the cost of a few extra seconds on a cold boot.
- **Watch out for:** Cold boot is a few seconds slower on SSD; hibernate and hybrid sleep are unaffected.

<details><summary>Technical details</summary>

- Id: `performance.power.fast-startup-off`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Power`, `HiberbootEnabled` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Shrink the hibernation file (reduced type)

🟡 Caution · Balanced level · takes effect at once

Switches the hibernation file to the reduced type, roughly 40% of RAM instead of about 75%.

- **Why you might want it:** The reduced hiberfile keeps Fast Startup working while reclaiming several gigabytes of disk. It removes the separate Hibernate menu option (which reduced mode cannot support). Intended for desktops; laptops should keep full hibernation for critical-battery protection.
- **Watch out for:** The Hibernate entry is removed from the power menu; Fast Startup still works.
- **Watch out for:** On laptops this disables the ability to hibernate on critical battery.
- **Watch out for:** On a PC where hibernation is off, this turns it on (with the reduced file), and a revert turns it off again but leaves the reduced file type set.

<details><summary>Technical details</summary>

- Id: `performance.power.hibernate-reduced`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `powercfg.exe /hibernate /type reduced`
- Source: <https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options>

</details>

#### Turn hibernation off and reclaim hiberfil.sys

🟠 Advanced · Strict level · takes effect at once

Disables hibernation entirely, freeing the hiberfil.sys file (roughly 40-75% of RAM in disk).

- **Why you might want it:** Turning hibernation off reclaims the largest single system file on many machines. It also disables Fast Startup and removes hibernate/hybrid sleep, so it is desktop-only; never use it on laptops, which rely on critical-battery hibernate.
- **Watch out for:** Hibernate, hybrid sleep and Fast Startup all stop working.
- **Watch out for:** On laptops the 'critical battery -> hibernate' safeguard is lost, so do not apply on portable hardware.

<details><summary>Technical details</summary>

- Id: `performance.power.hibernate-off`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `powercfg.exe /hibernate off`
- Source: <https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options>

</details>

#### Disable USB selective suspend on AC

🟡 Caution · Strict level · takes effect at once · **Draft**

Sets the USB selective suspend power setting to disabled while plugged in, and leaves it enabled on battery.

- **Why you might want it:** USB selective suspend can cause flaky USB audio interfaces, mice and hubs to drop out or fail to wake. Disabling it on AC fixes those issues at the cost of slightly higher idle power; battery keeps the power-saving behavior.
- **Watch out for:** Idle power draw rises slightly while plugged in; battery behavior is unchanged (selective suspend stays on).

<details><summary>Technical details</summary>

- Id: `performance.power.usb-selective-suspend-off`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Power plan: `48e6b7a6-50f5-4782-a5d4-53bb50f7e73c` = 0 plugged in, 1 on battery
- Source: <https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options>

</details>

#### Disable PCI Express link-state power management on AC

🟡 Caution · Strict level · takes effect at once

Sets PCI Express Link State Power Management to Off while plugged in, keeping maximum power savings on battery.

- **Why you might want it:** ASPM can introduce stutter on some NVMe drives and GPUs. Turning it off on AC can smooth that out at the cost of higher idle power; battery keeps maximum power savings so laptops are not penalized.
- **Watch out for:** Idle power draw rises while plugged in; battery keeps maximum PCIe power savings.

<details><summary>Technical details</summary>

- Id: `performance.power.pcie-lspm-off`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Power plan: `ee12f906-d277-404b-b6da-e5fa1a576df5` = 0 plugged in, 2 on battery
- Source: <https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options>

</details>

#### Disable network connectivity during Modern Standby

🟡 Caution · Balanced level · takes effect at once

Applies the power policy that turns off network connectivity in connected standby, on both AC and battery, for S0ix (Modern Standby) laptops.

- **Why you might want it:** Modern Standby keeps the radio and background sync alive during sleep, warming the device in a bag and draining battery. Setting connectivity off gives a measurably cooler, longer standby at the cost of no background mail/sync/notifications while asleep.
- **Watch out for:** No background sync, mail or notifications arrive while the device is in Modern Standby; they resume on wake. Only affects S0ix-capable hardware.

<details><summary>Technical details</summary>

- Id: `performance.power.modern-standby-network-off`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Power\PowerSettings\f15576e8-98b7-4186-b944-eafa664402d9`, `ACSettingIndex` = `0` (Dword)
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Power\PowerSettings\f15576e8-98b7-4186-b944-eafa664402d9`, `DCSettingIndex` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

### Gaming

#### Disable Game DVR background recording

🟢 Safe · Balanced level · takes effect at once

Turns off Xbox Game Bar background recording and app capture for this user.

- **Why you might want it:** Background recording keeps a capture pipeline running during games and costs measurable frame time; screenshots and manual clips still work from the Game Bar.

<details><summary>Technical details</summary>

- Id: `performance.gaming.disable-game-dvr`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\System\GameConfigStore`, `GameDVR_Enabled` = `0` (Dword)
- Registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\GameDVR`, `AppCaptureEnabled` = `0` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-applicationmanagement>

</details>

#### Enable Hardware-accelerated GPU Scheduling (HAGS)

🟠 Advanced · Strict level · needs a restart of the PC

Sets HwSchMode to 2 to enable Hardware-accelerated GPU scheduling, letting the GPU manage its own video-memory scheduling.

- **Why you might want it:** HAGS can slightly reduce scheduling latency and is required by some features such as DLSS 3 frame generation. Windows already enables it by default on supported GPUs (WDDM 2.7+), so the effect is driver-dependent and marginal; it is exposed as an opt-in Gamer tweak. A reboot is required for the change to take effect.
- **Watch out for:** The effect depends on your GPU and driver; on unsupported GPUs the setting has no effect.
- **Watch out for:** Some features such as DLSS 3 frame generation require HAGS to be on.
- **Watch out for:** The registry mechanism is community-documented and not confirmed against a Microsoft doc.

<details><summary>Technical details</summary>

- Id: `performance.gaming.enable-hardware-gpu-scheduling`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`, `HwSchMode` = `2` (Dword)
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>
- Source: <https://support.microsoft.com/en-us/windows/options-to-optimize-gaming-performance-in-windows-11-a255f612-2949-4373-a566-ff6f3f474613>

</details>

#### Stop Game Bar opening when a controller connects

🟢 Safe · Balanced level · takes effect at once

Sets UseNexusForGameBarEnabled to 0 so pressing the Xbox/Nexus button on a controller no longer opens the Xbox Game Bar.

- **Why you might want it:** Stops the Game Bar popup that appears when a controller's Xbox button is pressed. The Game Bar can still be opened manually with Win+G.
- **Watch out for:** The controller's Xbox/Nexus button no longer opens the Game Bar; use Win+G instead.

<details><summary>Technical details</summary>

- Id: `performance.gaming.disable-game-bar-controller-popup`
- Changes: the signed-in user's own settings
- For: every supported Windows 11 PC
- Registry: `HKCU\Software\Microsoft\GameBar`, `UseNexusForGameBarEnabled` = `0` (Dword)
- Source: <https://github.com/Raphire/Win11Debloat>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

#### Disable Game DVR for all users (policy)

🟡 Caution · Balanced level · takes effect at once

Sets the machine-wide AllowGameDVR policy to 0, turning off Windows game recording and broadcasting for every user on the PC.

- **Why you might want it:** This is the machine-wide policy counterpart to the per-user Game DVR toggle: it enforces Game DVR off for all accounts, removing the background capture pipeline. Game Bar capture (screenshots and clips) is disabled while the policy is set.
- **Watch out for:** Game recording and broadcasting is disabled for all users; the Game Bar's capture features are unavailable while the policy is set.

<details><summary>Technical details</summary>

- Id: `performance.gaming.disable-game-dvr-policy`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\GameDVR`, `AllowGameDVR` = `0` (Dword)
- Source: <https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-applicationmanagement>
- Source: <https://github.com/ChrisTitusTech/winutil>

</details>

### Storage

#### Turn on Storage Sense

🟢 Safe · Basic level · takes effect at once

Enables Storage Sense so temporary files and the recycle bin are cleaned on a schedule.

- **Why you might want it:** Keeps free space healthy without third-party cleaners; the schedule and what it deletes remain configurable in Settings.

<details><summary>Technical details</summary>

- Id: `performance.storage.enable-storage-sense`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SOFTWARE\Policies\Microsoft\Windows\StorageSense`, `AllowStorageSenseGlobal` = `1` (Dword)
- Source: <https://learn.microsoft.com/windows/client-management/mdm/policy-csp-storage>

</details>

#### Enable Win32 long paths

🟢 Safe · Strict level · needs you to sign out and in

Sets LongPathsEnabled to 1 so applications that opt in can use paths longer than 260 characters.

- **Why you might want it:** Removes the legacy MAX\_PATH limit for manifest-aware apps (git, build tools, developer utilities), avoiding 'path too long' failures on deep trees. Only apps that opt in benefit and File Explorer stays limited, so this is a developer-oriented capability toggle with no downside.
- **Watch out for:** Only applications whose manifest opts in gain long-path support; File Explorer and non-opted apps remain limited. Already-running processes pick it up after a restart.

<details><summary>Technical details</summary>

- Id: `performance.storage.enable-long-paths`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Registry: `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem`, `LongPathsEnabled` = `1` (Dword)
- Source: <https://github.com/ChrisTitusTech/winutil>
- Source: <https://github.com/farag2/Sophia-Script-for-Windows>

</details>

#### Disable 8.3 short-name creation

🟠 Advanced · Strict level · takes effect at once

Runs fsutil to stop creating 8.3 (short) file names on new files and folders.

- **Why you might want it:** Skipping short-name generation slightly speeds up creating files in very large directories. Existing short names are left intact. This is a developer-oriented change because a few legacy or 16-bit installers and scripts still depend on 8.3 paths.
- **Watch out for:** Some legacy or 16-bit installers and scripts that rely on 8.3 short paths (certain MSIs) can fail.
- **Watch out for:** Existing 8.3 names are not removed; revert restores the default per-volume policy (value 2).

<details><summary>Technical details</summary>

- Id: `performance.storage.disable-8dot3-creation`
- Changes: the whole PC
- For: every supported Windows 11 PC
- Command: `fsutil.exe behavior set disable8dot3 1`
- Source: <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil-behavior>

</details>
<!-- settings:end -->
