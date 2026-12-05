# Day 05: Closing CHG-0002 and Working the Nanjo Group Ticket Queue

> **Date:** 2026-12-04
> 
> **Goal:** Close CHG-0002 (PDU move and cabling rework) with a proper power-on and health check, then work the Nanjo Group ticket queue.
> 
> **Result:** ✅ CHG-0002 closed after a hard power-off review that turned up a second, undocumented outage. NJG-0004 (mapped drive via Group Policy) and NJG-0005 (lockout, unlock, reset) closed. NJG-0006 (DC registering an unreachable address) has a workaround in place and a permanent fix planned. Remote admin over RDP works from Pixie.

---

## Table of Contents

1. [Lab Snapshot](#1-lab-snapshot)
2. [CHG-0002: Final Checks Before Power-On](#2-chg-0002-final-checks-before-power-on)
3. [Hard Power-Off Review on Decarabia](#3-hard-power-off-review-on-decarabia)
4. [Bringing Mothman and Pixie Back](#4-bringing-mothman-and-pixie-back)
5. [NJG-0006: DC Registering an Unreachable Address](#5-njg-0006-dc-registering-an-unreachable-address)
6. [NJG-0004: Mapped Drive with Group Policy](#6-njg-0004-mapped-drive-with-group-policy)
7. [NJG-0005: Account Lockout, Unlock, and Reset](#7-njg-0005-account-lockout-unlock-and-reset)
8. [Stretch: Remote Admin over RDP](#8-stretch-remote-admin-over-rdp)
9. [Side Quest: Crossover Cable](#9-side-quest-crossover-cable)
10. [What I'd Do Differently](#10-what-id-do-differently)
11. [Result](#11-result)
12. [Follow-ups](#12-follow-ups)
13. [Skills Practiced and Cert Mapping](#13-skills-practiced-and-cert-mapping)

---

## 1. Lab Snapshot

Rack layout after CHG-0002, bottom to top:

| U | Item |
|:-:|---|
| 1–2 | Blank plates |
| 3 | **Pascal** (GS308E switch) |
| 4 | Half-U vent strip + half-U patch panel |
| 5 | Shelf with **Angel** (Raspberry Pi 3B+) |
| 6 | Vented plate |
| 7 | **Mothman** (Debian 13, headless) |
| 8 | **Jack Frost** (OS to be decided) |
| 9 | **Pixie** (Windows 11 Pro, temporary domain client) |
| 10 | **Decarabia** (Windows Server 2019 DC for `nicea.local`) |
| 11–12 | GeeekPi 7.84" touch panel |

The tiny PCs run from the rack PDU, now on the rear rails. Their power bricks sit side by side in a mesh basket on the back of the cart. The switches, panel, NAS, and travel router run from a separate power strip on the cart, so they stayed up during the change.

![Front of the rack before power-on, with all four tiny PCs labeled and off](images/rack_front_before_power_on.jpg)

---

## 2. CHG-0002: Final Checks Before Power-On

**Request (from Day 04):** Move the PDU from the front to the rear of the rack, rework the power-brick cabling, and rearrange the rack plates.

**Scope change:** The 1U hot-swap drive tray was removed from this change and logged as a follow-up. It isn't needed to restore service, and its power and data connections are still undecided.

| # | Criterion | Result | What it showed |
|:-:|---|---|---|
| 1 | PDU mounted at the rear, switch reachable | ✅ | Rocker switch at the rear-left |
| 2 | Bricks secured, no strained cords, vents clear | ✅ | Bricks side by side in a basket, not stacked, so they don't trap each other's heat |
| 3 | No loose power cabling at the front | ✅ | Only patch cables and plates at the front |
| 4 | Plates installed, all screws in | ✅ | Blank plates in empty spaces stop hot exhaust from drifting back to the front |

The PDU's wall cord is left long on purpose as a **service loop**, so the cart can roll away from the wall without pulling on the rack.

![Rear of the rack with the PDU on the rear rails](images/rack_rear_pdu.jpg)

![Power bricks side by side in a mesh basket on the back of the cart](images/brick_basket.jpg)

**Power-on order:** Decarabia first (wait for a full boot), then Mothman, then Pixie.

> 🧠 **Lesson:** A scope change mid-project is fine if it's written down with a reason. Pulling the drive tray out let this change close instead of dragging on.

---

## 3. Hard Power-Off Review on Decarabia

On Day 04, Decarabia was powered off at the PDU instead of being shut down from Windows. Since it's the only domain controller, it got a health check before anything else came back up. On first sign-in, Windows' Shutdown Event Tracker asked for a reason, and I logged it as an accidental power-down.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | System log, event IDs **41** (Kernel-Power) and **6008** (unexpected shutdown) | 6008 on **12/2** and on **12/3**, each followed by a 41 | 12/2 was the Day 04 PDU power-off. 💡 **12/3 was a second hard power-off that nobody had written down.** |
| 2 | What happened on 12/3? | The rack's wall outlet is controlled by a **light switch** | Root cause: switching off the room lights cuts power to the rack |
| 3 | `Get-Service NTDS, DNS, Netlogon, DHCPServer, RemoteAccess` | ✅ All five **Running** | Core DC services came back |
| 4 | `dcdiag /q` | ❌ Failed **DFSREvent** and **SystemLog** | Both tests fail on any recent warning or error, so a dirty shutdown can trip them |
| 5 | SystemLog failure | Expected | Caused by the 41/6008 errors from this boot |
| 6 | DFS Replication log | Events **2212 → 2218 → 2214**, plus 1206 and 1210 | 2212: dirty shutdown detected. 2218: recovery running. 2214: recovery finished. 1206/1210: routine startup. |
| 7 | Event 2214 message | ✅ *Successfully recovered from an unexpected shutdown … No user action is required.* | SYSVOL replication healed itself |

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,6008} -MaxEvents 5 | Format-List TimeCreated, Id, Message
Get-Service NTDS, DNS, Netlogon, DHCPServer, RemoteAccess | Format-List Name, Status
dcdiag /q
Get-WinEvent -LogName "DFS Replication" -MaxEvents 5 | Format-List TimeCreated, Id, LevelDisplayName, Message
```

> 📝 Short term: guard or tape over the light switch. Long term: move the rack to an unswitched outlet before running it 24/7. Re-run `dcdiag /q` after 24 hours for a clean pass.

> 🧠 **Lesson:** Read every event, not just the one you expect. The extra 6008 from 12/3 led to a real root cause (a switched outlet) that would have kept taking down the DC.

---

## 4. Bringing Mothman and Pixie Back

### Mothman

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Power on | Network boot (PXE) got an address, then **stalled at TFTP** | Mothman tries network boot before its own drive. Tftpd64 only runs while it's open on Decarabia, and it wasn't. |
| 2 | Waited | ✅ Fell back to its drive and reached the login prompt | No harm done. The real fix is putting the drive first in the boot order. |
| 3 | Kernel message `usb … error -71` | A device behind a USB hub never answered | Moved the keyboard straight to a front port, and it worked |
| 4 | Forgot the login name | Found the old `ssh` command in Decarabia's PowerShell history | 💡 `Get-Content (Get-PSReadLineOption).HistorySavePath \| Select-String ssh` |
| 5 | `ping -c 4 deb.debian.org` | ❌ *Temporary failure in name resolution* | DNS, or the whole path out? |
| 6 | `ping -c 4 8.8.8.8` | ❌ 100% packet loss | The whole path out was down, not just DNS |
| 7 | `ping 8.8.8.8` on Decarabia | ❌ | 💡 **Decarabia's USB Wi-Fi adapter (the NAT's upstream side) was unplugged during the power-down** |
| 8 | Plugged the adapter back in | ✅ Decarabia and Mothman reach the internet, and `deb.debian.org` resolves | NAT and DNS working |

### Pixie

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Signed in as Alfred (domain account) | ✅ Signed in | AD logon works after the reboot. The account is unlocked and the reset password works. Ticket closed. |
| 2 | `ipconfig` | First try: *not recognized* | A typo. Read errors literally. |
| 3 | `ipconfig` | ✅ **192.168.0.101**, gateway **192.168.0.1**, Wi-Fi disconnected | The reservation and dead-end gateway still block internet access |
| 4 | `nslookup nicea.local` | Resolves, but returns **two** addresses: 192.168.0.10 and one on the home network | Became NJG-0006 |

> 🧠 **Lesson:** This is the second time the NAT host's Wi-Fi adapter has been the cause (the first was Day 03). When a client can't get out, check the gateway host before the client. The adapter now needs a label or a strap.

---

## 5. NJG-0006: DC Registering an Unreachable Address

**Ticket:** Lookups for `nicea.local` from Pixie return an address lab clients can't reach, which can make DNS lookups and logons fail at random.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Identify: which machine owns the second address? | Guessed Mothman ❌, then **Decarabia** ✅ | Decarabia is the only machine on both the lab network and the home network (through its Wi-Fi adapter) |
| 2 | Theory | Decarabia registers its Wi-Fi address in DNS | Lab clients can't reach that address, so some lookups would point to a dead end. |
| 3 | Test: list the zone's A records | `RecordData` hid the IPs | Needed a calculated property to show them |
| 4 | Test again with the IP shown | The `@` (domain) and `Decarabia` records each had **both** addresses | ✅ Theory confirmed |
| 5 | Fix, part 1 | `ncpa.cpl` → Wi-Fi → IPv4 → Advanced → DNS → untick **Register this connection's addresses in DNS** | Stops the host record from being registered |
| 6 | Deleted both stale records with `Remove-DnsServerResourceRecord` | ✅ | Only the 192.168.0.10 records remain. |
| 7 | Pixie: `ipconfig /flushdns`, `nslookup nicea.local` | ✅ Only 192.168.0.10 | The fix works, at least for now. |
| 8 | Verify it holds: `Restart-Service Netlogon`, then re-test | ❌ The `@` record came back | 💡 **Netlogon** registers the domain's records for every DC address and ignores the adapter checkbox |
| 9 | Workaround: deleted the `@` record again | ✅ Only 192.168.0.10 | It will return on Netlogon's next refresh |

```powershell
Get-DnsServerResourceRecord -ZoneName nicea.local -RRType A | Format-List HostName, @{n='IP';e={$_.RecordData.IPv4Address}}
```

**Status:** 🔄 The host record is fixed for good. The domain record has a workaround. The permanent fix changes how the only DC registers itself in DNS, so it's planned as a separate change request.

> 🧠 **Lesson:** The fix looked done until I restarted the service and tested again. Verifying after a restart caught a problem that a quick re-test would have missed.

---

## 6. NJG-0004: Mapped Drive with Group Policy

**Request:** Alfred needs a drive mapped to the Staff share when he signs in to PIXIE.

**Acceptance criteria:**
1. A share on **Decarabia** that the `Nanjo-Staff` group can access.
2. A GPO linked to **Nanjo → Staff** that maps it as drive **S:**.
3. `gpresult /r` on PIXIE lists the GPO, and S: appears for Alfred.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | `Get-SmbShare` | Only the default shares (ADMIN$, C$, IPC$, NETLOGON, SYSVOL) | Nothing in the way |
| 2 | Created `C:\Shares\Staff` and shared it as **Staff** | ✅ | Change access for `Nanjo-Staff`, full control for Administrators |
| 3 | `icacls` grant for `Nanjo-Staff` | First try ❌ *invalid parameter* (a typo), then ✅ | NTFS modify rights, inherited by files and subfolders |
| 4 | Created GPO **Nanjo-Staff-DriveMap** and linked it to Staff | First try left a `>>` prompt, then ✅ | 💡 `>>` means PowerShell is waiting for an unclosed quote |
| 5 | GPMC → User Configuration → Preferences → Windows Settings → Drive Maps | Update, `\\Decarabia\Staff`, Reconnect, label **Staff**, letter **S** | Drive maps are set in the GUI |
| 6 | PIXIE: `gpupdate /force`, then sign out and back in | ✅ **S: (Staff)** in This PC | Drive maps apply at sign-in |
| 7 | `gpresult /r` | ✅ **Nanjo-Staff-DriveMap** under applied user GPOs | The GPO applied to Alfred's account. |
| 8 | Saved a file to S: as Alfred and found it in `C:\Shares\Staff` on Decarabia | ✅ | Tested end to end |

```powershell
New-Item -Path C:\Shares\Staff -ItemType Directory
New-SmbShare -Name Staff -Path C:\Shares\Staff -ChangeAccess "Nanjo-Staff" -FullAccess "Administrators"
icacls C:\Shares\Staff /grant "Nanjo-Staff:(OI)(CI)M"
New-GPO -Name "Nanjo-Staff-DriveMap" | New-GPLink -Target "OU=Staff,OU=Nanjo,DC=nicea,DC=local"
```

**Result:** ✅ All three criteria verified. Ticket closed.

> 🧠 **Lesson:** Access needs both a share permission and an NTFS permission, and the stricter of the two wins. Granting both to a group instead of a person keeps onboarding to one step: add the user to the group.

---

## 7. NJG-0005: Account Lockout, Unlock, and Reset

**Request:** Alfred is locked out and needs a password reset.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Checked the domain lockout policy | Threshold **0** | Accounts never locked, so there was nothing to unlock |
| 2 | Set a lab lockout threshold of **5** | ✅ Re-check reads 5 | Applies to every domain account, admins included |
| 3 | Bad sign-ins on PIXIE | *Invalid credentials*, then delays between attempts | Windows 11 slows down repeated guesses at the sign-in screen |
| 4 | Checked the account on the DC | **LockedOut: True, BadLogonCount: 5** | A real lockout. PIXIE's "locked out" message showed up late because of the delays. |
| 5 | `Unlock-ADAccount ayamaoka` | ✅ LockedOut: False, BadLogonCount: 0 | |
| 6 | `Set-ADAccountPassword` with `-Reset` and a hidden prompt | ✅ | The password never appears on screen |
| 7 | Alfred signed in on PIXIE | ✅ | |

```powershell
Get-ADDefaultDomainPasswordPolicy | Format-List LockoutThreshold, LockoutDuration, LockoutObservationWindow
Set-ADDefaultDomainPasswordPolicy -Identity nicea.local -LockoutThreshold 5
Get-ADUser ayamaoka -Properties LockedOut, BadLogonCount | Format-List LockedOut, BadLogonCount
Unlock-ADAccount ayamaoka
Set-ADAccountPassword ayamaoka -Reset -NewPassword (Read-Host -AsSecureString "New password")
```

> ⚠️ **Documented deviation (lab only):** Alfred's password was reset back to his simple test password with no forced change, because this is a test account on an isolated lab domain. **This is not something I would do normally.** In production, a reset gets a strong temporary password and "User must change password at next logon," after the user's identity is verified.

> 🧠 **Lesson:** Check the policy before working the ticket. The DC's `LockedOut` and `BadLogonCount` values are the source of truth, not the sign-in screen.

---

## 8. Stretch: Remote Admin over RDP

**Goal:** Stop managing Decarabia from the 1280x400 rack panel.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Checked the X13 laptop | Runs Ubuntu and has no Ethernet port | Usable later with Remmina (an RDP client) once I get a USB-C Ethernet adapter. RSAT is Windows-only. |
| 2 | Used Pixie as the admin client instead | | It's already on the lab network |
| 3 | Decarabia: `sysdm.cpl` → Remote | Remote Assistance left **off**. Remote Desktop set to **Allow**, with Network Level Authentication on. | NLA requires sign-in before a session starts |
| 4 | Pixie: `mstsc` → `Decarabia`, domain admin as `NICEA\username` | Hung at first, then credential trouble | ⚠️ The new lockout threshold applies to the admin account too, so I stopped guessing and confirmed the account first |
| 5 | Retried with the right credentials | ✅ Remote session to Decarabia | At Pixie's full screen resolution |

> 🧠 **Lesson:** A lockout policy protects every account, including the one you'd use to fix lockouts. Confirm the username and password before retrying.

---

## 9. Side Quest: Crossover Cable

I terminated a crossover cable, with **T568A** on one end and **T568B** on the other.

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Cable tester, near end | 1, 2, 3, 4, 5, 6, 7, 8 | Straight 1–8 sequence on the near end. |
| 2 | Cable tester, far end | 3, 6, 1, 4, 5, 2, 7, 8 | ✅ Pins 1-2 and 3-6 swapped: a correct crossover |
| 3 | "G" light dark | Normal | G is the shield, which only lights on shielded cable |

A crossover links two devices of the same type directly (PC to PC, or switch to switch) on older 10/100 Mbps gear. Modern ports have **Auto-MDI-X**, which swaps the pairs automatically, so a straight-through cable usually works too.

---

## 10. What I'd Do Differently

- **Take "before" photos at the start of every change.** I didn't have Day 04 photos to compare against.
- **Shut down the DC from Windows** before cutting power, and check what else gets unplugged (the Wi-Fi adapter) during physical work.
- **Know where the lab's power comes from.** A light switch controlling the outlet caused an outage I didn't know about.
- **Plan lockout testing around admin accounts.** Setting a threshold of 5 made every mistyped admin password count.

---

## 11. Result

![Front of the rack after CHG-0002, with all four tiny PCs and the switch powered on](images/rack_front_after.jpg)

![The rack and cart after the change](images/rack_cart_after.jpg)

![Rear view of the rack and cart after the change](images/rack_rear_after.jpg)

- ✅ CHG-0002 closed: PDU at the rear, bricks in a basket, plates in, every device back on, DC health reviewed.
- ✅ Root cause found for an undocumented outage: the rack's outlet is on a light switch.
- ✅ DFSR recovered on its own after the hard power-off (event 2214).
- ✅ NAT restored after re-plugging Decarabia's Wi-Fi adapter.
- ✅ NJG-0004: S: drive mapped by GPO for Nanjo-Staff, tested end to end.
- ✅ NJG-0005: lab lockout policy set, real lockout produced, unlocked, and reset.
- 🔄 NJG-0006: host record fixed; domain record has a workaround; permanent fix planned.
- ✅ Remote admin over RDP from Pixie to Decarabia.

---

## 12. Follow-ups

- [ ] Change request: stop Netlogon from registering Decarabia's Wi-Fi address (closes NJG-0006)
- [ ] Re-run `dcdiag /q` after 24 hours
- [ ] Guard the light switch; plan to move the rack to an unswitched outlet
- [ ] Label or strap Decarabia's USB Wi-Fi adapter
- [ ] Strap the PDU wall-cord service loop to a cart leg
- [ ] Mothman: put the drive first in the boot order; replace or power the USB hub
- [ ] Install the 1U hot-swap drive tray once power and data are decided
- [ ] Tidy the cabling in the brick basket
- [ ] Get a USB-C Ethernet adapter so the X13 laptop can join the lab network
- [ ] Stretch goals: Mothman reservation and `redircmp`, AD FS check, second new hire, Mothman domain join, AlmaLinux on Lilim

---

## 13. Skills Practiced and Cert Mapping

| Activity | A+ | Network+ | Security+ |
|---|:-:|:-:|:-:|
| Closing a change request against acceptance criteria | | ✅ | ✅ |
| Rack power, airflow, blanking plates, service loop | ✅ | ✅ | |
| Event Viewer review after an unexpected shutdown (41, 6008) | ✅ | | ✅ |
| DC health check with `dcdiag` and DFSR events | | ✅ | |
| Root cause of a power outage (switched outlet) | ✅ | | ✅ |
| PXE boot order and USB troubleshooting | ✅ | | |
| Isolating DNS vs. routing faults with ping and nslookup | ✅ | ✅ | |
| DNS records on a multihomed DC | | ✅ | |
| SMB share and NTFS permissions granted by group | ✅ | | ✅ |
| Group Policy drive maps, `gpupdate`, `gpresult` | ✅ | | ✅ |
| Account lockout policy, unlock, password reset | ✅ | | ✅ |
| Remote Desktop with Network Level Authentication | ✅ | ✅ | ✅ |
| Terminating and testing a T568A/T568B crossover cable | ✅ | ✅ | |
