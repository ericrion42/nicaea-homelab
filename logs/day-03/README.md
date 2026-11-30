# Day 03: Active Directory "New Hire" Ticket Run

> **Date:** 2026-11-29
> **Goal:** Practice data center technician habits (read the ticket, verify before acting, change one thing at a time, document) by working an Active Directory onboarding as a series of tickets.
> **Result:** ✅ Pixie rebuilt as a domain client, an OU structure created for the lab's fictional company (the **Nanjo Group**), new hire **Alfred Yamaoka** onboarded, and Pixie joined to **nicea.local** with Alfred signing in on his domain account. Along the way, a "non-existent domain" DNS error was traced to the domain name being misspelled in the lab's own documentation.

---

## Table of Contents

1. [Lab Snapshot](#1-lab-snapshot)
2. [Display Fix: "No Signal" on Decarabia](#2-display-fix-no-signal-on-decarabia)
3. [Ticket 0: Rebuild Pixie as a Domain Client](#3-ticket-0-rebuild-pixie-as-a-domain-client)
4. [Ticket 0 (cont.): Activation and Internet Block](#4-ticket-0-cont-activation-and-internet-block)
5. [DDS-0001: OU Structure](#5-dds-0001-ou-structure)
6. [CHG-0001: Rename DDS to Nanjo](#6-chg-0001-rename-dds-to-nanjo)
7. [NJG-0002: Onboard a New Hire](#7-njg-0002-onboard-a-new-hire)
8. [NJG-0003: Join Pixie to the Domain](#8-njg-0003-join-pixie-to-the-domain)
9. [Troubleshooting: "Non-existent domain"](#9-troubleshooting-non-existent-domain)
10. [Side Project: AlmaLinux on Lilim (On Hold)](#10-side-project-almalinux-on-lilim-on-hold)
11. [Result](#11-result)
12. [Follow-ups](#12-follow-ups)
13. [Skills Practiced and Cert Mapping](#13-skills-practiced-and-cert-mapping)

---

## 1. Lab Snapshot

| Machine | Sticker | Role today |
|---|:-:|---|
| **Decarabia** | 1 | Windows Server 2019 DC for **nicea.local**: AD DS, DNS, DHCP, NAT (RRAS), TFTP at 192.168.0.10 |
| **Pixie** | 2 | Rebuilt as a **Windows 11 Pro** domain client (**temporary**, for this lab only) |
| **Mothman** | 4 | Debian 13, headless, 192.168.0.104 (unchanged) |

**Fictional company:** the **Nanjo Group** (Kei Nanjo's family company in *Revelations: Persona*). Tickets use the **NJG-** prefix.

---

## 2. Display Fix: "No Signal" on Decarabia

**Goal:** Give Decarabia its own screen (the GeeekPi 7.84" 1280x400 rack panel) through a DisplayPort adapter, so the main monitor can stay on whichever machine is being installed.

**Symptom:** No picture from Decarabia on any cable or adapter.

| Step | Test | Result | What it showed |
|:-:|---|---|---|
| 1 | Several cables and adapters → GeeekPi | No signal | Could be the cable, adapter, panel, or PC |
| 2 | Decarabia's other DisplayPort output | No signal | Probably not one bad port |
| 3 | GeeekPi → laptop over plain HDMI | ✅ Picture | **The panel works** |
| 4 | Decarabia → known-good monitor | No signal | The problem is Decarabia |
| 5 | Checked the wireless keyboard/mouse combo | **Power switch OFF** | Nothing could wake the display |
| 6 | Turned it on, woke Decarabia | ✅ Picture on both screens | Fixed |
| 7 | Re-tested the "failed" adapter | ✅ Works | Step 1 was a **false negative** |
| 8 | Power plan (`powercfg.cpl`) | Display off: 10 min · Sleep: Never | It was **display off**, not system sleep. The session was locked, not signed out, so all services kept running. |

> 🧠 **Lesson:** Confirm the source is awake and sending video before blaming cables. Swap in known-good parts to isolate the fault, and re-test anything ruled out under bad conditions.

---

## 3. Ticket 0: Rebuild Pixie as a Domain Client

**Why:** The AD lab needs a Windows client that can join a domain. **Home editions can't join a domain**, so the client needs Pro.

### Verify before acting

The inventory listed Pixie as "no OS," but booting it showed an existing install:

| Check | Command | Result |
|---|---|---|
| Version | `winver` | Windows 11 Pro 24H2 (build 26100.6584) |
| Domain | `sysdm.cpl` | WORKGROUP |

That install had an unknown history and was on **24H2, whose Home/Pro support ended October 13, 2026**. It had also been forced onto an unsupported CPU (the i3-6100T isn't on Windows 11's list). **Decision:** wipe it and do a clean install from trusted media. **Windows 10 Pro** was kept as a fallback USB.

### Media

| Step | Detail |
|---|---|
| Old Windows 11 USB checked | `dism /Get-WimInfo /WimFile:D:\sources\install.esd /index:6` showed **10.0.22000 (21H2)**, so not used |
| New ISO | Microsoft's Windows 11 page → **Download Windows 11 Disk Image (ISO) for x64 devices**, version **26H2** (`Windows11_Client_x64_en-us_26300_9457.iso`) |
| Hash check | `(Get-FileHash <iso> -Algorithm SHA256).Hash -eq "<published hash>"` → ✅ **True** |
| USB | **Rufus**: GPT / UEFI (non CSM). ✅ Remove 4GB+ RAM / Secure Boot / TPM 2.0 requirement · ✅ Remove online Microsoft account requirement · ✅ Disable BitLocker automatic device encryption · ⬜ Windows CA 2023 bootloaders (old firmware) |

**Build number → version:** 22000 = 21H2 · 26100 = 24H2 · 26200 = 25H2 · 26300 = 26H2

### USB stick gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Disk Management couldn't delete partitions (only **Help** on right-click) | It protects EFI/recovery partitions | `diskpart` → `list disk` → `select disk N` → **`detail disk`** (confirm USB) → `clean` |
| Media Creation Tool didn't list the stick | After `clean` there was no partition or drive letter | `create partition primary` → `format fs=fat32 quick` → `assign` |
| `dism` "can't find path" | Moved to another PC, so the **drive letter changed**, and the stick had `install.esd`, not `install.wim` | Checked File Explorer first |

### Install

| Step | Note |
|---|---|
| **F12** → `UEFI: USB Disk 3.0 PMAP, Partition 2` | Rufus's boot partition |
| Drive screen: Disk 0 (100 MB EFI, 16 MB MSR, 890 MB recovery, 237.5 GB Windows) and Disk 1 (USB) | Identified by size. Deleted only Disk 0's partitions. |
| Setup picked **Windows 11 Pro** without asking | A **Pro key stored in Pixie's firmware** |
| 🥪 File copy + restarts | Hands-off |

> 🧠 **Lesson:** Verify before acting. The inventory said "no OS," but the machine said otherwise. Two commands documented what was there before anything was wiped.

---

## 4. Ticket 0 (cont.): Activation and Internet Block

### Activation

| Observation | Explanation |
|---|---|
| Activation: key present, but **"can't connect"** | No internet path |
| Pixie had been on the switch all along | It had a DHCP lease, but… |
| **Decarabia's USB Wi-Fi adapter was unplugged** | That adapter is the NAT's public side, so the lab had no internet |
| Plugged it back in | ✅ Internet back → Activation **Active** |

> 🧠 **Lesson:** A client's "can't connect" was caused by a device on a **different machine**. Check the whole path: client → switch → gateway/NAT host → upstream link.

### Blocking Pixie's internet

Pixie runs an OS on unsupported hardware, so it shouldn't reach the internet. It still needs the DC (same subnet).

| Step | Action | Result |
|:-:|---|---|
| 1 | DHCP → Address Leases → 192.168.0.101 → **Add to Reservation** | Reservation created |
| 2 | Give the reservation its own **003 Router** = `192.168.0.1` (old router, now a dead end) | A reservation inherits the scope's router, so it has to be **overridden**. Blanking it doesn't work. |
| 3 | GUI **OK button was off-screen** on the 1280x400 panel | Switched to PowerShell |
| 4 | `Set-DhcpServerv4OptionValue -ReservedIP 192.168.0.101 -Router 192.168.0.1` | ✅ (a first typo put the router IP in `-ReservedIP`. The error message pointed right at it.) |
| 5 | Pixie: `ipconfig /release` · `ipconfig /renew` | Gateway **192.168.0.1** |
| 6 | `ping 192.168.0.10` / `ping 8.8.8.8` | ✅ DC replies / ✅ internet times out |

> 🧠 **Lesson:** Reservations can carry **per-device options**. Same-subnet traffic doesn't use the gateway. When the GUI fails, use the CLI. Not airtight: a local admin could set a gateway by hand, and an RRAS filter would be stronger.

---

## 5. DDS-0001: OU Structure

**Request:** Create a place in AD for staff accounts and workstations, separate from the default containers.

**Verify before acting (ADUC):** The domain shows **nicea.local**. Default items: Builtin, Computers, Domain Controllers (contains DECARABIA), ForeignSecurityPrincipals, Managed Service Accounts, Users.

> **Containers vs. OUs:** Computers and Users are **containers**, and **GPOs can't link to containers**. Domain Controllers is the only default **OU**.

**Action:** `nicea.local` → New → OU **DDS** → inside it, **Staff** and **Workstations**, all **protected from accidental deletion**.

```powershell
Get-ADOrganizationalUnit -Filter * -Properties ProtectedFromAccidentalDeletion | Format-List Name, DistinguishedName, ProtectedFromAccidentalDeletion
```

✅ All three protected. The built-in **Domain Controllers** OU showed `False`. That's how it was created and it's out of scope, so it was **noted, not changed**.

**Reading a DN:** `OU=Staff,OU=DDS,DC=nicea,DC=local`. **DC = Domain Component** (a piece of the DNS name), not "domain controller."

---

## 6. CHG-0001: Rename DDS to Nanjo

**Request:** The lab company is now the **Nanjo Group**. Rename the top-level OU.

**Action:** ADUC → right-click **DDS** → **Rename** → `Nanjo` (no space, so it's easier in PowerShell).

✅ Verified: `OU=Staff,OU=Nanjo,DC=nicea,DC=local`, still protected.

> 🧠 **Lesson:** Deletion protection blocks **delete** and **move**, not **rename**. A rename keeps the same object, so child OUs come along.

---

## 7. NJG-0002: Onboard a New Hire

**Request:** New hire **Alfred Yamaoka** (`ayamaoka`) joins the Staff team. Create his account and a **Nanjo-Staff** global security group, then add him to it.

**Verify before acting:**

```powershell
Get-ADUser -Filter "SamAccountName -eq 'ayamaoka'"
Get-ADGroup -Filter "Name -eq 'Nanjo-Staff'"
```

Both blank, so both names were free.

| Step | Result |
|---|---|
| New User with an all-lowercase + number password | ❌ **Password policy error**: domain complexity requires **3 of 4** character types |
| Added a capital letter | ✅ Created |
| ADUC froze ("Not Responding") | Waited instead of stacking clicks. It recovered. |
| New Group **Nanjo-Staff** (Global, Security) → added Alfred | ✅ |

> ⚠️ **Documented deviation (lab only):** password never expires, no forced change at next logon, simple password, for a temporary test account on an isolated lab domain. **This is not something I would do normally.** A real new hire gets a strong temporary password and **must change it at next logon**.

**Verification:**

```powershell
Get-ADUser ayamaoka -Properties Enabled | Format-List Name, Enabled, DistinguishedName
Get-ADGroupMember Nanjo-Staff | Select-Object Name, SamAccountName
Get-ADGroup Nanjo-Staff | Format-List Name, GroupScope, GroupCategory, DistinguishedName
```

✅ Enabled · `CN=Alfred Yamaoka,OU=Staff,OU=Nanjo,DC=nicea,DC=local` · member of Nanjo-Staff (Global / Security).

> 💡 On the narrow 1280x400 screen, PowerShell **silently dropped table columns**. **`Format-List`** shows every property on its own line.

---

## 8. NJG-0003: Join Pixie to the Domain

**Request:** Join Alfred's workstation, PIXIE, to the domain. Its computer account goes in **Nanjo → Workstations**, and Alfred signs in with his domain account.

**DNS check first:** a domain join depends on DNS. This check turned into the main troubleshooting story of the day (see [Section 9](#9-troubleshooting-non-existent-domain)). With the correct name, `nslookup nicea.local` → ✅ **192.168.0.10**.

| # | Action | Result | Note |
|:-:|---|---|---|
| 1 | `sysdm.cpl` → Domain → name typed with a **dash** | ❌ "DC could not be contacted" | Needs the dot: `nicea.local` |
| 2 | Correct name | ✅ Credential prompt | The prompt itself proves the DC was found |
| 3 | Credentials | ❌ "User name or password is incorrect" | Checked the admin username on Decarabia |
| 4 | Correct domain admin | ✅ **"Welcome to the nicea.local domain"** | |
| 5 | ADUC → Workstations | Empty | ✅ Expected: new computers land in **`CN=Computers`** |
| 6 | ADUC → Computers | **DESKTOP-37TK613** | 💡 The name typed during setup **didn't stick**. `hostname` confirmed it. |
| 7 | `sysdm.cpl` → rename to **PIXIE** → restart | ✅ AD updated | |
| 8 | Move to Workstations | ✅ `CN=PIXIE,OU=Workstations,OU=Nanjo,DC=nicea,DC=local` | |
| 9 | Sign in as Alfred → `whoami` | ✅ `nicea\ayamaoka` | |

**Server Manager side note:** ⚠️ flags appeared for post-deployment configuration, including **AD FS (federation service)**. They were **not run**. The flags are reminders, not errors, and running a wizard on the only DC without a ticket is a bad idea. Whether AD FS was installed on purpose is a follow-up.

> 🧠 **Lessons:** Check `hostname` before joining. Only "Welcome to the domain" proves the join worked. Moving new computers into the right OU is a normal onboarding step (`redircmp` can automate it).

---

## 9. Troubleshooting: "Non-existent domain"

**Symptom:** `nslookup nicaea.local` on Pixie → **Server: UnKnown, Address: 192.168.0.10 · Non-existent domain**.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Same lookup on **Decarabia** | Same failure | Not a client problem |
| 2 | DNS Manager → Forward Lookup Zones | Zones + Host (A) record present | The configuration looked fine |
| 3 | `nslookup nicaea.local 127.0.0.1` | Non-existent domain | The DNS service itself says no |
| 4 | DNS server → Interfaces | All IP addresses | Not a binding issue |
| 5 | Theory: the OU rename broke it | ❌ Ruled out | OUs don't touch DNS |
| 6 | `Resolve-DnsName nicaea.local -Server 127.0.0.1` | "DNS name does not exist" | Confirmed with a second tool |
| 7 | `Get-DnsClientServerAddress -AddressFamily IPv4` | Normal | Client settings fine |
| 8 | **`Get-DnsServerZone`** | Zone is **`nicea.local`** | 💡 **N-I-C-E-A, no second "a"** |
| 9 | `(Get-ADDomain).DNSRoot` | `nicea.local` | ✅ Confirmed by AD |

**Root cause:** The domain was always **`nicea.local`**. The lab's documentation (going back to the Day 01 log) said **`nicaea.local`**, and every lookup used that spelling. **DNS was right the whole time.**

> 🧠 **Lessons:**
> - **Read error messages literally.** "Can't find nicaea.local" was exactly true.
> - **Verify against the system, not the documentation.** `Get-DnsServerZone` and `Get-ADDomain` are the source of truth. Notes and memory aren't.
> - **Copy-paste names instead of retyping them.** "Confirmed" should mean checked by a command, not by eye.

---

## 10. Side Project: AlmaLinux on Lilim (On Hold)

To learn the **RHEL family** (`dnf`, SELinux, firewalld) alongside Debian and Ubuntu:

- Picked **AlmaLinux 10** (the Pi 400 is officially tested). Rocky Linux's Pi images are community-maintained.
- Downloaded `AlmaLinux-10-RaspberryPi-gpt-10.3-20261117.aarch64.raw.xz` (minimal image) and verified its SHA256 against `CHECKSUM` → ✅ True.
- **Next:** flash it to a 32 GB microSD with Raspberry Pi Imager (Use custom, no OS customisation), then change the default password and set the hostname.

---

## 11. Result

- **Pixie:** Windows 11 Pro 26H2, activated, **joined to nicea.local** as **PIXIE** in **Nanjo → Workstations**, DHCP reservation at **192.168.0.101** with **no internet**.
- **AD:** `Nanjo` → `Staff` (user **Alfred Yamaoka**, group **Nanjo-Staff**) and `Workstations` (PIXIE).
- **Alfred** signs in to PIXIE with his domain account (`whoami` → `nicea\ayamaoka`).
- **Domain name corrected** everywhere to **nicea.local**.

---

## 12. Follow-ups

- [ ] **NJG-0004:** Group Policy (mapped drive or wallpaper), verified with `gpupdate /force` and `gpresult /r`
- [ ] **NJG-0005:** Password reset + account unlock. Check the domain's **lockout threshold** first, since a domain that never locks has nothing to unlock.
- [ ] **NJG-0006 (optional):** Surprise troubleshooting ticket
- [ ] Find out whether **AD FS** was installed on purpose (`Get-WindowsFeature ADFS-Federation`)
- [ ] Confirm the domain's **NetBIOS name**: `Get-ADDomain | Format-List DNSRoot, NetBIOSName`
- [ ] Fix the domain spelling in the **Day 01** log
- [ ] DHCP reservation for **Mothman** (.104)
- [ ] Check RRAS still lists the Wi-Fi adapter as the public interface
- [ ] Better admin access to Decarabia than the 1280x400 panel (RDP from the laptop)
- [ ] Optional: `redircmp` so new computers land in Workstations automatically
- [ ] Possible ticket: protect the **Domain Controllers** OU from accidental deletion
- [ ] Flash AlmaLinux to Lilim
- [ ] Pixie's **permanent OS** after the AD lab (planned: Proxmox VE)

---

## 13. Skills Practiced and Cert Mapping

| Activity | A+ | Network+ | Security+ |
|---|:-:|:-:|:-:|
| Isolating a "no signal" fault with known-good swaps | ✅ | | |
| Power plans; locked vs. signed-out sessions | ✅ | | |
| `diskpart`, GPT partition layout, bootable USB (Rufus) | ✅ | | |
| Windows editions, versions, activation, `winver` / `dism` | ✅ | | |
| SHA256 hash verification of downloads | ✅ | | ✅ |
| DHCP reservations and per-device options | | ✅ | |
| Default gateway, same-subnet traffic, NAT path troubleshooting | | ✅ | |
| Restricting an unsupported OS's internet access | | ✅ | ✅ |
| AD: OUs, users, security groups, distinguished names | ✅ | | ✅ |
| Domain password complexity policy | | | ✅ |
| Documented deviation from a security baseline | | | ✅ |
| Domain join, computer accounts, `whoami` | ✅ | ✅ | |
| DNS troubleshooting: `nslookup`, `Resolve-DnsName`, zones | ✅ | ✅ | |
| PowerShell administration when the GUI fails | ✅ | ✅ | |
| Ticket workflow: verify, scope, change requests | ✅ | | ✅ |

**Resume angle:** *"Ran an Active Directory onboarding as a ticket queue on Windows Server 2019: built OUs, users, and security groups, joined a rebuilt Windows 11 client to the domain, and isolated it from the internet with a per-device DHCP option. Traced a 'non-existent domain' DNS failure to a misspelled domain name in the lab's own documentation by verifying against `Get-DnsServerZone` and `Get-ADDomain`."*
