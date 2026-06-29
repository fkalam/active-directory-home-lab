# Active Directory Home Lab

**Author:** Fahim Kalam  
**GitHub:** https://github.com/fkalam  
**Date:** June 2026

---

## Overview

Built a home lab simulating a small enterprise Active Directory environment using Windows Server 2022 and VirtualBox. The project covers the full lifecycle: standing up a Domain Controller from scratch, creating users and organizational units, simulating real-world Active Directory attacks (LLMNR/NBT-NS poisoning, SMB relay, AS-REP roasting, Kerberoasting), and applying defensive hardening techniques to mitigate each attack.

Active Directory is present in virtually every enterprise Windows environment. This lab demonstrates hands-on understanding of how AD is structured, how attackers abuse its trust relationships and default configurations, and how defenders lock those attack paths down.

---

## Lab Architecture

```
[DC01 — Windows Server 2022]          [Kali Linux 2024.1 — Attacker VM]
  Hostname: WIN-PVDOMMF8SSJ             Tools: Responder, Impacket, Hashcat
  Domain:   fahim.local                 IP:    192.168.20.100 (internal)
  Role:     Domain Controller
  IP:       192.168.20.10 (internal)
        |
        |  (VirtualBox Internal Network — intnet)
        |
  Both VMs also have NAT adapters for host internet access.
  All attack traffic runs over the 192.168.20.x internal network.
```

---

## Tools & Environment

| Component | Details |
|---|---|
| Hypervisor | VirtualBox (Windows 11 host) |
| Domain Controller | Windows Server 2022 Evaluation — VM named DC01 |
| Attacker VM | Kali Linux 2024.1 |
| Host Hardware | Intel i5-12450H, 16 GB RAM |
| Domain | fahim.local |
| Attack Tools | Responder, Impacket (GetNPUsers, GetUserSPNs), Hashcat |

---

## Session 1 — Building the Domain Controller

**Goal:** Create the foundational infrastructure — a working Domain Controller running Active Directory for the `fahim.local` domain.

---

### Step 1 — Create the DC01 Virtual Machine

In VirtualBox, created a new VM configured as follows:

- **VM Name:** DC01
- **OS type:** Windows Server 2022 (64-bit)
- **Storage:** DC01.vdi — virtual disk attached to SATA Controller (AHCI), Port Count: 2
- **Network:** Internal network (isolated from host internet for lab purposes)

> *See screenshot: `00-dc01-vm-storage-config.png`*

---

### Step 2 — Attach the Windows Server 2022 ISO

Downloaded the **Windows Server 2022 Evaluation** ISO from Microsoft's Evaluation Center (no license required — 180-day eval). Attached the ISO (5.67 GB — OEM package) to DC01 via VirtualBox's Optical Disk Selector.

> *See screenshot: `00b-dc01-iso-attachment.png`*

---

### Step 3 — Install Windows Server 2022

Booted DC01 from the ISO and completed the Windows Server 2022 Evaluation installation:

- Selected **Windows Server 2022 Standard Evaluation (Desktop Experience)** — full GUI, necessary for Server Manager and ADUC
- Performed a clean installation on the DC01.vdi virtual disk
- Set the built-in Administrator password during setup

The machine was assigned the default Windows hostname `WIN-PVDOMMF8SSJ` at this stage.

---

### Step 4 — Install the Active Directory Domain Services Role

With Windows Server 2022 running, opened **Server Manager > Manage > Add Roles and Features** and added the **Active Directory Domain Services** role.

What gets installed along with AD DS:

| Component | Purpose |
|---|---|
| Active Directory Domain Services | The core AD role — manages users, computers, and authentication |
| Group Policy Management | Lets you push security settings and configurations to all domain machines |
| Remote Server Administration Tools | Admin GUI tools for managing AD remotely |
| Active Directory module for Windows PowerShell | Enables `Get-ADUser`, `New-ADUser`, and other AD PowerShell cmdlets |
| Active Directory Administrative Center | GUI for managing AD objects |
| AD DS Snap-Ins and Command-Line Tools | `dsa.msc`, `ntdsutil`, and other command-line admin tools |

> *See screenshot: `01-ad-ds-installation-progress.png`*

The installation completed with a **yellow warning flag (⚠)** in the Server Manager top bar — the signal that the server still needs to be promoted to a Domain Controller.

> *See screenshot: `02-ad-ds-installation-success.png`*

---

### Step 5 — Promote DC01 to Domain Controller

Clicked the **yellow flag notification** and selected **"Promote this server to a domain controller"**.

**Configuration selected:**

| Setting | Value |
|---|---|
| Deployment operation | Add a new forest |
| Root domain name | `fahim.local` |
| Forest functional level | Windows Server 2016 |
| Domain functional level | Windows Server 2016 |
| DNS Server | Installed automatically (required for AD) |
| Global Catalog | Enabled (required on first DC) |

**Why "Add a new forest":** This is the first DC in the environment — creating a brand new AD forest. In an enterprise, a forest already exists and you'd add a new DC to it instead.

**Why `fahim.local`:** The `.local` suffix is a private, non-routable domain name used in lab environments. In a real organization this would be something like `company.com`.

**Why DNS is required:** AD is entirely dependent on DNS. Every domain member locates the DC and authenticates via DNS records (SRV records for Kerberos, LDAP, etc.). Promoting a server to DC automatically installs DNS and registers these records.

DC01 restarted automatically. After restart, logged back in as `fahim.local\Administrator`.

> *See screenshot: `03-server-manager-post-promotion.png`*

---

### Session 1 Checkpoint

- **Forest root domain:** `fahim.local`
- **DNS:** Configured automatically, AD service records registered
- **ADUC:** Available and ready for user/OU creation
- **Domain is live** — machines can now be joined to `fahim.local`

---

## Session 2 — AD Structure, Attacker Setup & Attack Simulation

**Goal:** Build out the AD environment with realistic users and OUs, configure the attacker VM, and simulate four real-world AD attack techniques.

---

### Step 1 — Create Organizational Units (OUs)

Opened **Server Manager > Tools > Active Directory Users and Computers (ADUC)**.

Created the following OU structure under `fahim.local`:

```
fahim.local
├── _GROUPS
└── _USERS
    ├── IT
    ├── HR
    └── Sales
```

The underscore prefix on `_GROUPS` and `_USERS` pushes them to the top of the ADUC list for easy navigation — a common convention in real AD environments.

> *See screenshot: `04-ou-structure-users.png`*

---

### Step 2 — Create Domain User Accounts

Created three domain user accounts, one per department:

| Name | Username | Department OU | Password |
|---|---|---|---|
| Tony Stark | `tstark` | IT | Password1 |
| Steve Rogers | `srogers` | HR | Password1 |
| Bruce Banner | `bbanner` | Sales | Password1 |

Weak passwords (`Password1`) were intentional — they simulate the kind of weak credentials commonly found in real environments and are necessary for the offline cracking demonstrations later.

---

### Step 3 — Create the SQLService Account and Set an SPN

Created an additional user `SQLService` in `_USERS` to simulate a service account — the type of account Kerberoasting targets.

Set a **Service Principal Name (SPN)** on the account via PowerShell:

```powershell
setspn -a SQLService/DC01.fahim.local:60111 fahim.local\SQLService
```

Verified:

```powershell
setspn -T fahim.local -Q */*
```

Output confirmed: `SQLService/DC01.fahim.local:60111` registered under `CN=SQL Service,OU=_USERS,DC=fahim,DC=local`.

**Why SPNs matter for Kerberoasting:** Any authenticated domain user can request a Kerberos service ticket for any account with a registered SPN. That ticket is encrypted with the service account's password hash — making it available for offline cracking without any special privileges.

> *See screenshot: `05-sqlservice-spn-set.png`*

---

### Step 4 — Disable Windows Defender on DC01

Disabled real-time protection so attack tools aren't blocked:

```powershell
Set-MpPreference -DisableRealtimeMonitoring $true
```

Verified:

```powershell
Get-MpPreference | Select-Object DisableRealtimeMonitoring
# Returns: True
```

> *See screenshot: `06-defender-disabled.png`*

---

### Step 5 — Configure the Attacker VM (Kali Linux)

Added a second network adapter to both DC01 and Kali in VirtualBox, both set to **Internal Network (intnet)**. This creates an isolated segment for attack traffic while keeping the NAT adapters for internet access.

Assigned static IPs on the internal adapters:

- **DC01 (Ethernet 2):** `192.168.20.10/24`
- **Kali (eth1):** `192.168.20.100/24`

Verified connectivity:

```bash
ping 192.168.20.10
# 28 packets transmitted, 28 received, 0% packet loss
```

> *See screenshot: `07-kali-ping-dc01.png`*

---

### Attack 1 — LLMNR / NBT-NS Poisoning

**Tool:** Responder (pre-installed on Kali)

**How it works:** When a Windows machine tries to resolve a hostname via DNS and fails, it falls back to broadcasting a request over the local network using **LLMNR** (Link-Local Multicast Name Resolution) or **NBT-NS** (NetBIOS Name Service). Responder listens for these broadcasts, responds as if it's the requested host, and captures the **NTLMv2 hash** when the victim tries to authenticate.

```bash
sudo responder -I eth1 -dwv
```

Responder started listening on `eth1` (192.168.20.100) for LLMNR and NBT-NS broadcasts.

> *See screenshot: `08-responder-listening.png`*

When a domain user on the network attempts to access a non-existent share (e.g., `\\fakeserver\share`), Windows sends an LLMNR broadcast. Responder intercepts it and returns a fake response, capturing the NTLMv2 hash in the format:

```
[SMB] NTLMv2-SSP Username : FAHIM\tstark
[SMB] NTLMv2-SSP Hash     : tstark::FAHIM:1122334455667788:<hash>
```

The captured hash is then taken offline for cracking with Hashcat (`-m 5600` for NTLMv2).

**Why this works by default:** LLMNR and NBT-NS are enabled on all Windows machines out of the box. No credentials or special access are required to run this attack — just being on the same network segment.

---

### Attack 2 — SMB Relay

**Tools:** Responder + `ntlmrelayx.py` (Impacket)

**How it works:** Instead of cracking the captured NTLMv2 hash, the relay attack forwards it in real time to authenticate as the victim on another machine. If the victim account has local administrator rights on the target machine and **SMB signing is not enforced**, this grants immediate command execution or shell access without ever knowing the password.

```bash
# Disable SMB and HTTP in Responder (we're relaying, not capturing)
# Edit /etc/responder/Responder.conf: SMB = Off, HTTP = Off

sudo responder -I eth1 -dwv
sudo ntlmrelayx.py -tf targets.txt -smb2support
```

**Why this works:** SMB signing is disabled by default on Windows workstations (not servers). This means a relayed authentication attempt is accepted without any integrity verification — the target machine has no way to know the credentials were stolen in transit.

---

### Attack 3 — AS-REP Roasting

**Tool:** `impacket-GetNPUsers`

**How it works:** Kerberos requires users to pre-authenticate when requesting a ticket (TGT). If an account has **"Do not require Kerberos preauthentication"** enabled, any unauthenticated user can request an AS-REP for that account. The response contains data encrypted with the user's password hash — available for offline cracking.

For demonstration, Kerberos pre-authentication was disabled on `tstark` in ADUC (Account tab > Account options).

Ran the attack from Kali:

```bash
impacket-GetNPUsers fahim.local/tstark -dc-ip 192.168.20.10 -no-pass
```

The AS-REP hash was returned:

```
$krb5asrep$23$tstark@FAHIM.LOCAL:<hash>
```

Saved the hash and cracked it with Hashcat:

```bash
hashcat -m 18200 asrep_hash.txt /usr/share/wordlists/rockyou.txt --force
```

> *See screenshot: `09-asrep-hash-captured.png`*

**Result:** Password cracked — `Password1`

> *See screenshot: `10-asrep-hash-cracked.png`*

**Why this is dangerous:** No credentials are needed to run this attack — just a list of usernames. Accounts with pre-auth disabled are completely exposed to offline cracking with no lockout risk.

---

### Attack 4 — Kerberoasting

**Tool:** `impacket-GetUserSPNs`

**How it works:** Any authenticated domain user can request a **Kerberos service ticket (TGS)** for any account with a registered SPN. The ticket is encrypted with the service account's NTLM password hash. Take the ticket offline and crack it with Hashcat to recover the service account password.

```bash
impacket-GetUserSPNs fahim.local/Administrator:WinServ@2025! -dc-ip 192.168.20.10 -request
```

This targets the `SQLService` account whose SPN was registered in Step 3. The returned TGS hash is in the format:

```
$krb5tgs$23$*SQLService$FAHIM.LOCAL$SQLService/DC01.fahim.local:60111*<hash>
```

Crack offline with Hashcat:

```bash
hashcat -m 13100 kerberoast_hash.txt /usr/share/wordlists/rockyou.txt --force
```

**Why this is dangerous:** The attack requires only a valid domain user account — no admin rights. Service accounts often have weak passwords and elevated privileges (sometimes Domain Admin), making them the highest-value Kerberoasting targets.

---

## Session 3 — Defensive Hardening

**Goal:** Implement mitigations for each attack demonstrated in Session 2 and verify they are enforced.

---

### Mitigation 1 — Disable LLMNR via Group Policy

Opened **Group Policy Management > Default Domain Policy > Edit**.

Navigated to:
`Computer Configuration > Policies > Administrative Templates > Network > DNS Client`

Set **"Turn off multicast name resolution"** to **Enabled**.

> *See screenshot: `11-llmnr-gpo-disabled.png`*

**Why this works:** With LLMNR disabled via GPO, Windows machines no longer broadcast fallback name resolution requests over the network. Responder has nothing to intercept.

---

### Mitigation 2 — Disable NBT-NS

Ran via PowerShell on DC01:

```powershell
Get-WmiObject Win32_NetworkAdapterConfiguration | ForEach-Object { $_.SetTcpipNetbios(2) }
```

`SetTcpipNetbios(2)` = Disable NetBIOS over TCP/IP on all adapters.

**Why this works:** Disabling NBT-NS removes the second fallback protocol Responder uses. With both LLMNR and NBT-NS disabled, the poisoning attack vector is completely eliminated.

---

### Mitigation 3 — Enforce SMB Signing

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
```

Verified:

```powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature
# Returns: True
```

> *See screenshot: `12-smb-signing-enforced.png`*

**Why this works:** SMB signing cryptographically verifies the integrity of every SMB packet. A relayed authentication attempt fails because the attacker cannot sign packets with the victim's key — the relay attack is broken.

---

### Mitigation 4 — Require Kerberos Pre-Authentication on All Users

In ADUC, unchecked **"Do not require Kerberos preauthentication"** on all user accounts (tstark, srogers, bbanner, SQLService).

**Why this works:** With pre-auth required, users must prove their identity before AD will return any ticket data. Without a valid password, attackers cannot obtain an AS-REP to crack offline.

---

### Mitigation 5 — Strengthen the SQLService Account Password

```powershell
Set-ADAccountPassword -Identity SQLService -NewPassword (ConvertTo-SecureString "N0tS3cur3!@#2026verylong" -AsPlainText -Force)
```

> *See screenshot: `13-sqlservice-password-changed.png`*

**Why this works:** Kerberoasting captures a ticket encrypted with the service account's password hash. A 25+ character complex password makes offline cracking computationally infeasible — even with a GPU and the rockyou wordlist, the hash cannot be cracked in any reasonable timeframe.

---

### Applying the Policy

Force immediate GPO application across the domain:

```powershell
gpupdate /force
```

---

## Hardening Summary

| Attack | Root Cause | Mitigation Applied |
|---|---|---|
| LLMNR/NBT-NS Poisoning | Windows falls back to broadcast name resolution | Disabled LLMNR and NBT-NS via GPO and PowerShell |
| SMB Relay | SMB signing not required by default | Enforced SMB signing on DC01 via PowerShell |
| AS-REP Roasting | Pre-auth disabled on user accounts | Required Kerberos pre-auth on all accounts in ADUC |
| Kerberoasting | Weak password on service account with SPN | Changed SQLService password to 25-char complex string |

---

## Skills Demonstrated

- VirtualBox VM creation and network configuration (NAT + Internal Network dual-adapter setup)
- Windows Server 2022 installation and configuration
- Active Directory Domain Services (AD DS) role installation and Domain Controller promotion
- Active Directory Users and Computers — OU structure, user and service account management
- Service Principal Name (SPN) registration with `setspn`
- Kali Linux attacker VM configuration and network setup
- LLMNR/NBT-NS poisoning with Responder
- SMB relay attack with Impacket `ntlmrelayx.py`
- AS-REP Roasting with `impacket-GetNPUsers` — hash captured and cracked with Hashcat
- Kerberoasting with `impacket-GetUserSPNs`
- Group Policy Object (GPO) creation and enforcement
- SMB signing enforcement via PowerShell
- Kerberos pre-authentication hardening
- Service account password policy enforcement

---

## Screenshots

### Session 1

#### Step 1 — DC01 VM Storage Configuration
![DC01 Storage Settings](screenshots/00-dc01-vm-storage-config.png)

VirtualBox Settings for DC01 — Storage tab showing DC01.vdi attached to the SATA Controller (AHCI) with Port Count 2.

---

#### Step 2 — Attaching the Windows Server 2022 ISO
![Optical Disk Selector](screenshots/00b-dc01-iso-attachment.png)

VirtualBox Optical Disk Selector. The Windows Server 2022 OEM evaluation ISO (5.67 GB) attached to DC01.

---

#### Step 4 — AD DS Role Installation in Progress
![AD DS Installation Progress](screenshots/01-ad-ds-installation-progress.png)

Add Roles and Features Wizard showing AD DS role installation in progress on WIN-PVDOMMF8SSJ.

---

#### Step 4 (cont.) — Installation Complete, Promotion Required
![AD DS Installation Success](screenshots/02-ad-ds-installation-success.png)

AD DS role installed. Yellow flag (⚠) signals that DC promotion is required.

---

#### Step 5 — Post-Promotion Server Manager
![Server Manager Post-Promotion](screenshots/03-server-manager-post-promotion.png)

Server Manager dashboard after DC01 was promoted to Domain Controller for `fahim.local`.

---

### Session 2

#### OU Structure and Domain Users
![OU Structure](screenshots/04-ou-structure-users.png)

ADUC showing the completed OU structure — `_USERS` expanded with IT, HR, and Sales OUs. Bruce Banner visible in the Sales OU.

---

#### SQLService SPN Registration
![SQLService SPN](screenshots/05-sqlservice-spn-set.png)

PowerShell output of `setspn -T fahim.local -Q */*` confirming `SQLService/DC01.fahim.local:60111` is registered under the SQLService account. "Existing SPN Found!" confirms successful registration.

---

#### Windows Defender Disabled
![Defender Disabled](screenshots/06-defender-disabled.png)

PowerShell confirming `DisableRealtimeMonitoring: True` on DC01.

---

#### Kali Connectivity to DC01 Confirmed
![Kali Ping DC01](screenshots/07-kali-ping-dc01.png)

Kali successfully pinging DC01 at 192.168.20.10 — 0% packet loss over the internal network, confirming the attack path is live.

---

#### Responder Listening
![Responder Listening](screenshots/08-responder-listening.png)

Responder running on Kali's eth1 (192.168.20.100), listening for LLMNR and NBT-NS broadcasts on the internal network.

---

#### AS-REP Hash Captured
![AS-REP Hash Captured](screenshots/09-asrep-hash-captured.png)

`impacket-GetNPUsers` output showing the `$krb5asrep$23$tstark@FAHIM.LOCAL` hash returned for the tstark account — Kerberos pre-auth was disabled, so no credentials were required to obtain it.

---

#### AS-REP Hash Cracked
![AS-REP Hash Cracked](screenshots/10-asrep-hash-cracked.png)

Hashcat cracking the AS-REP hash offline. Status: Cracked, Recovered: 1/1. Password recovered: `Password1`.

---

### Session 3

#### LLMNR Disabled via GPO
![LLMNR GPO](screenshots/11-llmnr-gpo-disabled.png)

Group Policy Management Editor showing "Turn off multicast name resolution" set to **Enabled** in the Default Domain Policy — LLMNR is now disabled domain-wide.

---

#### SMB Signing Enforced
![SMB Signing](screenshots/12-smb-signing-enforced.png)

PowerShell confirming `RequireSecuritySignature: True` — SMB relay attacks are now blocked.

---

#### SQLService Password Strengthened
![SQLService Password](screenshots/13-sqlservice-password-changed.png)

`Set-ADAccountPassword` successfully changed the SQLService password to a 25-character complex string, making Kerberoasting offline cracking computationally infeasible.

---

## Future Improvements

- Integrate Splunk to forward Windows Security Event Logs from DC01 and detect these attacks in real time — connecting this lab directly to the Splunk SIEM lab
- Add a Windows 10 client VM joined to the domain to demonstrate LLMNR poisoning and SMB relay against a real workstation target
- Deploy Active Directory Certificate Services (AD CS) for PKI/certificate-based attack labs
- Test additional post-exploitation techniques: Pass-the-Hash, DCSync, Golden Ticket attacks
