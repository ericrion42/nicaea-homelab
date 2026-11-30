# Day 02: PXE Booting Debian onto Mothman

> **Date:** 2026-11-28
> 
> **Goal:** Put an OS on the rack machines that don't have one yet, starting with Mothman.
> 
> **Result:** ✅ Mothman installed Debian 13 over the network from Decarabia, Decarabia now provides DHCP, NAT, and PXE for the lab, and Mothman can be managed over SSH.

---

## Table of Contents

1. [Rack Numbering](#1-rack-numbering)
2. [The Plan](#2-the-plan)
3. [Network Layout (No Router)](#3-network-layout-no-router)
4. [Decarabia: Static IP and DNS](#4-decarabia-static-ip-and-dns)
5. [Decarabia: DHCP Server](#5-decarabia-dhcp-server)
6. [Decarabia: NAT with Routing and Remote Access](#6-decarabia-nat-with-routing-and-remote-access)
7. [Decarabia: TFTP and PXE Boot Files](#7-decarabia-tftp-and-pxe-boot-files)
8. [Mothman: BIOS and Network Boot](#8-mothman-bios-and-network-boot)
9. [Debian Installer Choices](#9-debian-installer-choices)
10. [Troubleshooting Log](#10-troubleshooting-log)
11. [Result](#11-result)
12. [Follow-ups](#12-follow-ups)
13. [Skills Practiced and Cert Mapping](#13-skills-practiced-and-cert-mapping)

---

## 1. Rack Numbering

Each in-rack PC got a numbered sticker.

| Sticker | Alias | Hardware |
|:-:|---|---|
| 1 | Decarabia | Lenovo m910q Tiny, i5-6500T, 16 GB |
| 2 | Pixie | Lenovo m710q Tiny, i3-6100T, 8 GB |
| 3 | Jack Frost | Lenovo m710q Tiny, i3-6100T, 8 GB |
| 4 | Mothman | Lenovo m710q Tiny, Pentium, 4 GB |

---

<table>
<tr>
<td><img src="images/new_layout_01.jpg" width="250"><br>New rack layout</td>
<td><img src="images/new_layout_02.jpg" width="250"><br>New rack layout</td>
<td><img src="images/new_layout_03.jpg" width="250"><br>New rack layout</td>
</tr>
</table>

## 2. The Plan

Decarabia already runs Windows Server 2019, so the other three machines needed an OS.

| Machine | OS | Role |
|---|---|---|
| Pixie | Proxmox VE | Cluster node 1 |
| Jack Frost | Proxmox VE | Cluster node 2 |
| Mothman | Debian 13 (no desktop) | Light server and future cluster **QDevice** |

**Why a QDevice?** A two-node Proxmox cluster can lose quorum if one node goes down. A QDevice on a third machine gives the cluster a tie-breaking vote, and a low-power junker like Mothman can handle that job.

Mothman went first since it should be the quickest win. Instead of using a USB stick, we installed it over the network with **PXE** to practice the networking.

---

## 3. Network Layout (No Router)

The old router was removed, so **Decarabia** now provides all the lab network services.

```text
        Internet
           │
     (home Wi-Fi, 2.4 GHz)
           │
 ┌─────────┴──────────┐
 │  Decarabia (#1)    │  Wi-Fi  = public side (DHCP from home network)
 │  Windows Server    │  Ethernet = 192.168.0.10/24 (lab side)
 │  AD DS · DNS ·     │
 │  DHCP · NAT · TFTP │
 └─────────┬──────────┘
           │
   Patch panel ── Switch
           │
     Mothman (#4)  192.168.0.104 (DHCP)
```

| Service | Where | Details |
|---|---|---|
| DNS | Decarabia | Already installed as part of the domain controller |
| DHCP | Decarabia | Scope 192.168.0.100 to 192.168.0.200 |
| NAT / routing | Decarabia | Shares Wi-Fi internet with the wired lab |
| TFTP | Decarabia | Tftpd64, serving `C:\TFTP` |

> **Cabling note:** A patch panel is passive. Each device's panel port needs its own patch cable to the switch.
> 
> **Wi-Fi note:** Decarabia's USB Wi-Fi adapter was moved to **2.4 GHz** (adapter Properties → Advanced → channel mode). It gets through walls better than 5 GHz but is slower.

---

## 4. Decarabia: Static IP and DNS

Set on the **Ethernet** adapter (`ncpa.cpl` → Ethernet → Properties → IPv4):

| Setting | Value | Why |
|---|---|---|
| IP address | 192.168.0.10 | A DHCP server can't hand itself an address |
| Subnet mask | 255.255.255.0 (/24) | |
| Default gateway | *(blank)* | The old gateway, 192.168.0.1, was the router that is gone. Leave it blank, because Windows won't accept 0.0.0.0. |
| DNS | 127.0.0.1 | Decarabia is a domain controller, so it runs its own DNS |

> 📝 Microsoft recommends a DC's **own IP** (192.168.0.10) as primary DNS and 127.0.0.1 as secondary. This is a follow-up item.

---

## 5. Decarabia: DHCP Server

**Install:** Server Manager → Manage → Add Roles and Features → **DHCP Server**.

> ⚠️ **Gotcha:** The Next and Install buttons stayed grayed out on the Features page. The roles that were already ticked are the ones that are already installed, so the wizard saw no changes. **DHCP Server itself wasn't ticked.** Ticking it fixed the problem.
> 
> **Post-install:** In Server Manager, click the yellow flag and then **Complete DHCP configuration**. This authorizes the server in Active Directory using a domain admin account.
> 
> **New Scope** (Tools → DHCP → Decarabia → IPv4 → New Scope):

| Wizard page | Value |
|---|---|
| Name | Lab |
| Description | Lab clients and PXE boot, Decarabia NAT |
| Range | 192.168.0.100 to 192.168.0.200, length 24 (101 addresses) |
| Exclusions | None. Decarabia's .10 is outside the range. |
| Lease | 8 days (default) |
| Router (003) | 192.168.0.10 |
| DNS (006) | 192.168.0.10 only. Removed 192.168.1.254, the home router, so clients only use the DC. |
| WINS | Skipped, since it's legacy |
| Activate | Yes |

Addresses .1 to .99 are kept free for static devices such as servers and switches.

---

## 6. Decarabia: NAT with Routing and Remote Access

**What NAT does:** When Mothman sends a packet from 192.168.0.104, Decarabia rewrites the source address to its own Wi-Fi address and records the connection in a table. When the reply comes back, Decarabia uses that table to forward it to Mothman. Outside devices can't start a connection to lab machines unless a port is forwarded.

**Install:** Add Roles and Features → **Remote Access**. Under Role Services (a few pages later), tick **Routing**. This also ticks **DirectAccess and VPN (RAS)**, which Routing depends on. Leave **Web Application Proxy** unticked.

**Configure:** Tools → **Routing and Remote Access** (not Remote Access Management) → right-click Decarabia → Configure and Enable → **Network address translation (NAT)**.

| Interface | Role |
|---|---|
| Wi-Fi (DHCP from home network) | **Public** (internet side) |
| Ethernet (192.168.0.10) | Private (lab side) |

A warning said RRAS was "unable to open ports… in Windows Firewall." Those ports are for **incoming VPN connections**, which this lab doesn't use, so the warning was safe to ignore. A **green up arrow** next to Decarabia means routing is running.

---

## 7. Decarabia: TFTP and PXE Boot Files

### Downloads

| File | Source |
|---|---|
| Tftpd64 4.74 (standard installer) | Philippe Jounin's (PJO2) official GitHub: https://github.com/PJO2/tftpd64/releases |
| `netboot.tar.gz` | `https://deb.debian.org/debian/dists/trixie/main/installer-amd64/current/images/netboot/` |
| 7-Zip (Windows x64) | https://www.7-zip.org |

> 💡 Server 2019 has `tar` built in, so `tar -xf netboot.tar.gz` also works without 7-Zip.
> 
> ⚠️ **Downloads on Server 2019:** Google search wouldn't load because of **IE Enhanced Security Configuration**, which is on by default. You can turn it off in Server Manager → Local Server, or download on another PC and copy the files over on a USB stick, which is what we did.

### Tftpd64 settings

| Setting | Value |
|---|---|
| Install location | `C:\Program Files\Tftpd64` (program only) |
| Boot files folder | `C:\TFTP`. Files go here, not in Program Files, to avoid permission problems. |
| Global tab → DHCP Server | **Unticked**, because Windows DHCP handles it |
| TFTP base directory | `C:\TFTP` |
| Server interface | 192.168.0.10 |
| Firewall | Allowed |

### DHCP PXE options

In the DHCP console, open the Lab scope → Scope Options → Configure Options:

| Option | Value |
|---|---|
| 066 Boot Server Host Name | 192.168.0.10 |
| 067 Bootfile Name | `pxelinux.0` |

### Final `C:\TFTP` layout

```text
C:\TFTP
├── pxelinux.0            (~42 KB, real file from the mirror)
├── ldlinux.c32           (~116 KB, real file from the mirror)
├── pxelinux.cfg\
│   └── default           (hand-written, 124 bytes)
└── debian-installer\
    └── amd64\
        ├── linux
        └── initrd.gz
```

### `pxelinux.cfg\default`

This file uses SYSLINUX config format. Each keyword goes on its own line, and indentation doesn't matter.

```text
DEFAULT install
LABEL install
  KERNEL debian-installer/amd64/linux
  APPEND vga=788 initrd=debian-installer/amd64/initrd.gz --- quiet
```

---

## 8. Mothman: BIOS and Network Boot

| Key / setting | Value |
|---|---|
| BIOS setup | F1 |
| Boot menu | F12 |
| Startup → CSM | Enabled |
| Startup → Boot Mode | Legacy Only, because `pxelinux.0` is BIOS-only and not UEFI |
| PXE Option ROM | Enabled (handles legacy PXE) |
| PXE IPv4/IPv6 Network Stack | Left disabled. These are only for UEFI network boot. |
| Boot device for PXE | **IBA CL** (Intel Boot Agent) |

When it worked, the boot screen showed the client MAC, the client IP, and the gateway IP (192.168.0.10), then started loading the Debian installer.

---

## 9. Debian Installer Choices

| Prompt | Choice | Reason |
|---|---|---|
| Hostname | `mothman` | |
| Domain | `nicea.local` | Only used for local DNS search. Debian doesn't join AD here. |
| Mirror | `deb.debian.org`, HTTP | apt checks signatures, so HTTPS isn't required. FTP is no longer supported. |
| Release | Trixie (stable) | Forky is testing and Sid is unstable |
| Root password | **Blank** | Locks root and gives the first user sudo, which is the safer habit |
| Partitioning | Guided, entire disk, **LVM**, all files in one partition | Easy to resize later. Encrypted LVM was skipped because it would ask for a passphrase at every boot. |
| Automatic security updates | Yes | Patches itself. Kernel updates still need a reboot. |
| non-free-firmware | Yes | CPU microcode and NIC firmware |
| contrib / non-free | No | Not needed |
| Source repos | No | Faster updates |
| Security + release updates | Yes | Backports: No |
| Software | **SSH server + standard system utilities**. Desktop/GNOME unticked. | Headless server, saves RAM |
| GRUB | Yes, on Mothman's disk. OS prober: No. | Debian is the only OS on the disk |

<table>
<tr>
<td><img src="images/debian_install_01.jpg" width="250"><br>Debian installer starting over PXE</td>
<td><img src="images/debian_install_02.jpg" width="250"><br>Debian install in progress</td>
<td><img src="images/debian_install_03.jpg" width="250"><br>Debian install in progress</td>
</tr>
<tr>
<td><img src="images/debian_failure_01.jpg" width="250"><br>Install failure: the clock-skew problem</td>
<td><img src="images/debian_success_01.jpg" width="250"><br>Debian 13 installed on Mothman</td>
</tr>
</table>
---

## 10. Troubleshooting Log

| # | Symptom | Cause | Fix |
|:-:|---|---|---|
| 1 | Shutdown Event Tracker appeared on Decarabia | Hard power-off while running | Chose **Other (Unplanned)** and entered a comment ("manual power-off by admin"). Left Problem ID blank. |
| 2 | Mothman stopped after showing the gateway IP, with a blinking cursor | Decarabia was at the login screen. **Standard Tftpd64 is an app, not a service**, so it only runs while someone is signed in. | Signed in and opened Tftpd64. A locked screen is fine, but signing out isn't. |
| 3 | Tftpd64 log: `pxelinux.0 sent 1 blk, 0 bytes` | Debian's archive stores `pxelinux.0`, `ldlinux.c32` and `pxelinux.cfg` as **symlinks**. 7-Zip on Windows extracted them as **0-byte files**. | Downloaded the real files from the mirror: `pxelinux.0` from `debian-installer/amd64/` and `ldlinux.c32` from `debian-installer/amd64/boot-screens/` |
| 4 | Peer returned an error and the TFTP transfer was aborted | Normal. PXE clients often request a file once to get its size and then cancel. | None needed |
| 5 | `Unable to locate configuration file` | `pxelinux.cfg/default` was also an empty symlink | Wrote the `default` file by hand (see Section 7) |
| 6 | Notepad saved `default.txt` | Notepad adds `.txt` | `ren C:\TFTP\pxelinux.cfg\default.txt default`. Opening `notepad C:\TFTP\pxelinux.cfg\default.` with a trailing dot avoids this in the first place. |
| 7 | "Failed to download a file from the mirror" | Unreliable Wi-Fi, made worse by problem 9 | Retried and switched mirrors |
| 8 | "Select and install software" failed at about 14–15%, then **grub-pc failed to install** | apt had no usable package lists | See problem 9 |
| 9 | `Unable to locate package` (popularity-contest, tasksel…). `/target/etc/apt/sources.list` lines were commented out with "**failed to verify**". | **Mothman's clock said April 16, 2022.** With the wrong date, valid signatures looked invalid, so the installer turned off every source. The CMOS battery is probably dead. | Alt+F2 → `date -s "2026-11-28 23:18"` (UTC), then ran **Configure the package manager** to rebuild sources, then software and GRUB |
| 10 | After the final reboot, the installer could start again | Mothman tries network boot first | F12 → boot from the SATA drive |

**Useful installer consoles:**

| Keys | Screen |
|---|---|
| Alt+F1 | Installer menu |
| Alt+F2 | Shell |
| Alt+F4 | Live log |

```sh
date                               # check the clock
tail -n 30 /var/log/syslog         # recent log lines
cat /target/etc/apt/sources.list   # see which apt sources are enabled
```

> 🧠 **Lesson:** "Failed to verify" or certificate/signature errors on old hardware → **check the clock first.**

---

## 11. Result

- Mothman runs **Debian 13 (Trixie)** with kernel 6.12, no desktop.
- It got **192.168.0.104** from Decarabia's DHCP scope.
- `sudo apt update` reaches `deb.debian.org` through Decarabia's NAT, and signatures verify.
- SSH from Decarabia works:

```text
ssh <user>@192.168.0.104
```

On first connect, type `yes` to save Mothman's host key fingerprint.

---

## 12. Follow-ups

- [ ] Make a **DHCP reservation** for Mothman at .104 (DHCP console → Address Leases → right-click → Add to Reservation)
- [ ] Set Mothman's **BIOS clock** and replace the **CMOS battery**
- [ ] Put Mothman's **SATA drive first** in the boot order
- [ ] Switch to the **Tftpd64 Service edition** so TFTP runs without anyone signed in
- [ ] Set Decarabia's DNS to 192.168.0.10 primary, 127.0.0.1 secondary
- [x] Confirm the AD domain's full DNS name → **`nicea.local`** (confirmed Day 03 with `(Get-ADDomain).DNSRoot`)
- [ ] Next OS installs: **Proxmox VE on Pixie and Jack Frost**, then cluster them with Mothman as QDevice *(Pixie is temporarily running Windows 11 Pro as an AD test client; see Day 03)*

---

## 13. Skills Practiced and Cert Mapping

| Activity | A+ | Network+ | Security+ |
|---|:-:|:-:|:-:|
| Static IP, subnetting (/24), gateway and DNS settings | ✅ | ✅ | |
| Windows Server DHCP: scope, options 003/006/066/067, AD authorization | | ✅ | |
| NAT and routing with RRAS | | ✅ | ✅ |
| PXE network boot (DHCP + TFTP) | ✅ | ✅ | |
| BIOS/UEFI settings: CSM, legacy boot, boot order | ✅ | | |
| Linux install: LVM, GRUB, apt sources | ✅ | | |
| Locked root account, sudo, automatic security updates | | | ✅ |
| SSH remote administration and host key verification | ✅ | ✅ | ✅ |
| Troubleshooting from logs (Tftpd64, syslog) | ✅ | ✅ | |
| Clock skew breaking signature verification | | | ✅ |


## EXTRAS

<table>
<tr>
<td><img src="images/senior_technician_01.jpg" width="250"><br>Senior technician on duty</td>
<td><img src="images/shortest_cable_ever.jpg" width="250"><br>The shortest cable ever</td>
</tr>
</table>
**Resume angle:** *"Built a Windows Server 2019 network services host (AD DS, DNS, DHCP, NAT, TFTP) and used PXE to deploy Debian to bare-metal clients. Diagnosed failures from TFTP and installer logs, including symlink extraction issues and clock skew breaking package signature verification."*
