# Dashboard and Health Checks

The Dashboard answers three questions: is this PC healthy, how much of it is already set up, and
where should I start?

**When to use it:** first on any PC, and again after a big Windows update or after someone else
worked on the PC. It only reads. Nothing on the PC changes.

![The Dashboard after a check: a health summary, the things worth a look, and a tile per category](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/dashboard.png)

## Check this PC

1. Open **Dashboard**.
2. Select **Check this PC**. It takes about a minute, depending on the PC.
3. Read what is **worth a look** or **needs attention**. Open **Everything else that was checked**
   for the rest.
4. Select a tile, for example **Privacy**, to go to its settings.

The same check fills in every settings page, so you can see at once what is already in place.

### What the results mean

| Badge | Meaning | What to do |
| --- | --- | --- |
| **Good** | As it should be | Nothing |
| **Worth a look** | Not wrong, but weaker than it could be, or a convenience that has a cost | Decide whether it fits how you use the PC |
| **Needs attention** | A protection is off or missing | Fix it, unless you know why it is so |
| **For information** | A fact about the PC, neither good nor bad | Nothing |
| **Could not check** | Windows did not give an answer | Usually nothing. On the command line, use an elevated terminal. |

> A setting that is **not applied** is a choice, not a fault. No PC needs all of them.

## The whole page

![The full Dashboard: health, category tiles, security baselines and facts about this PC](https://raw.githubusercontent.com/RandyNorthrup/open-the-windows/main/assets/screenshots/dashboard-full.png)

| Part | What it shows |
| --- | --- |
| Health card | The 28 checks below, summed up in a ring |
| **What you can change** | One tile per category, with how many of its settings are in place |
| **Security baselines** | Select **Score this machine** to see how the PC compares with the DISA STIG, CIS and Microsoft baselines. See [Security Baseline Audits](Security-Baseline-Audits). |
| **This PC** | Windows version, edition, who the app runs as, and whether it is allowed to make changes. **Re-check** reads them again. |

## The health checks

On the command line, `otw health` runs the same checks:

```powershell
otw health
```

"Setting" is the setting in this app that improves the result, where there is one.

### Protection from malware

| Check | Why it matters | Good when | How to improve it |
| --- | --- | --- | --- |
| **Defender real-time protection** | Scans files and programs as they are opened, so malware is stopped before it runs | It is on | **Windows Security > Virus & threat protection**. If you use another antivirus, Defender steps back and this can be off. |
| **Tamper Protection** | Stops malware from switching Defender off | It is on | **Windows Security > Virus & threat protection > Manage settings** |
| **Defender exclusions** | Folders Defender skips. Malware can hide there. | There are none | Remove the ones you do not recognize in Windows Security |
| **Registered antivirus products** | There should be one antivirus Windows knows about | At least one is registered | Turn Defender on, or install one antivirus |
| **Smart App Control / WDAC** | Blocks apps that are unknown or not trusted | For information | **Windows Security > App & browser control** |

### Startup and hardware

| Check | Why it matters | Good when | How to improve it |
| --- | --- | --- | --- |
| **Secure Boot** | Lets only trusted software start before Windows does | It is on | Turn it on in the PC's firmware (UEFI) settings. If BitLocker is on, have its recovery key ready first. |
| **TPM present and ready** | The security chip that protects encryption keys and Windows Hello | TPM 2.0 is on and active | Turn it on in the firmware settings. It can be called PTT (Intel) or fTPM (AMD). |
| **BitLocker on the OS volume** | Encrypts the Windows drive, so a lost or stolen PC does not give up its files | It protects the Windows drive | **Settings > Privacy & security > Device encryption**, or **Manage BitLocker** on Pro. Save the recovery key somewhere other than this PC. |
| **Kernel DMA protection** | Blocks devices plugged into ports such as Thunderbolt from reading memory | It is available | Depends on the hardware and firmware |
| **Windows Recovery Environment** | The tools you use when Windows will not start | It is on | Run `reagentc /enable` as administrator |

### Isolation

| Check | Why it matters | Good when | Setting |
| --- | --- | --- | --- |
| **Virtualization-based security** | Keeps the most sensitive parts of Windows where malware cannot reach them | It is running | Security: *Enable virtualization-based security (VBS)* |
| **Core isolation (HVCI)** | Memory integrity checks drivers and system code before they run | It is on | Security: *Enable memory integrity (HVCI)*. Old drivers and some anti-cheat tools can clash with it, so read its side effects. |
| **LSA protection (RunAsPPL)** | Stops other programs reading your sign-in secrets | It is on | Security: *Enable LSA protection (RunAsPPL)* |
| **Vulnerable-driver blocklist** | Stops drivers with known security holes from loading | It is on | **Windows Security > Device security > Core isolation** |

### Network

| Check | Why it matters | Good when | How to improve it |
| --- | --- | --- | --- |
| **Firewall enabled on all profiles** | Blocks unwanted connections | It is on for domain, private and public networks | **Windows Security > Firewall & network protection** |
| **Remote Desktop exposure** | Lets someone sign in over the network | It is off. *Worth a look* when it is on with Network Level Authentication, *needs attention* without it. | Turn it off if you do not use it (Security: *Disable inbound Remote Desktop*), or harden it (*Harden Remote Desktop when enabled*) |
| **SMB hardening** | SMB version 1 is an old file-sharing protocol with known attacks | SMB version 1 is off | Security: *Remove the SMBv1 protocol* |
| **Host/port-proxy exposure** | Port-forwarding rules can send traffic to places you do not expect | There are no port-proxy rules | `netsh interface portproxy show all` lists them. Active hosts-file entries are counted for information. |
| **Remote-management services** | Services an administrator can use to manage this PC from another one | For information | |

### Accounts and records

| Check | Why it matters | Good when | How to improve it |
| --- | --- | --- | --- |
| **Local administrators** | Every administrator can change the whole PC, so fewer is safer | There are three or fewer | **Settings > Accounts > Other users**: change people who do not need it to *Standard user* |
| **Security event-log size** | A larger log keeps more history to look at after an incident | It can hold 32 MB or more | Security: *Enlarge Application, Security and System event logs* |
| **Sudo and Developer Mode** | Developer conveniences that loosen protections | Both are off | Fine to keep if you use them. Security: *Disable Sudo for Windows* |
| **Local security policy snapshot** | The password and lockout rules on this PC | For information | Security, under **Passwords and lockout** |
| **Windows Hello enrollment** | Sign-in with a PIN, face or fingerprint | For information | **Settings > Accounts > Sign-in options** |

### About this PC

| Check | Why it matters | Good when |
| --- | --- | --- |
| **Windows build in support** | This app needs Windows 11 | It is a Windows 11 build. For how long your release gets updates, see [Windows Update Control](Windows-Update-Control#status). |
| **Supported Windows edition** | This app needs a client edition | It is not Windows Server |
| **Device join state** | Whether the PC belongs to a workgroup or a domain | For information |
| **MDM enrollment** | Whether an organization manages the PC and may set some settings for you | For information |
