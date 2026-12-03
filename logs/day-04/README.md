# Day 04: Cable Management Day (CHG-0002)

> **Date:** 2026-12-02
> 
> **Goal:** Move the rack's PDU from the front to the rear of the rack as a planned change, then continue the Nanjo Group ticket queue.
> 
> **Result:** 🔄 The day was reassigned to cable management. A pre-change check found that the PDU was also hiding the tiny PCs' power bricks, so CHG-0002 grew to cover the PDU move, a cabling rework, rack plates, and a new drive tray. NJG-0004 onward moved to the next session.

---

## Table of Contents

1. [Lab Snapshot](#1-lab-snapshot)
2. [CHG-0002: Move the PDU to the Rear](#2-chg-0002-move-the-pdu-to-the-rear)
3. [Cable Management Rework](#3-cable-management-rework)
4. [Side Question: Powering a Travel Router](#4-side-question-powering-a-travel-router)
5. [Result](#5-result)
6. [Follow-ups](#6-follow-ups)
7. [Skills Practiced and Cert Mapping](#7-skills-practiced-and-cert-mapping)

---

## 1. Lab Snapshot

| Gear | Power source | Affected by CHG-0002 |
|---|---|:-:|
| **Decarabia**, **Pixie**, **Jack Frost**, **Mothman** (tiny PCs) | Lenovo power bricks → rack PDU (NodeQore 1020J) | ✅ Yes |
| Switches (**Cerberus**, **Pascal**), GeeekPi panel, NAS | Separate surge-protected power strip on the side of the cart | ❌ No |

Because the network gear sat on separate power, only the four tiny PCs went down for the change.

---

## 2. CHG-0002: Move the PDU to the Rear

**Request:** Move the front-mounted PDU to the rear rails of the Tecmojo 12U rack.

**Why a change request:** Taking the PDU down powers off **Decarabia**, the only domain controller (AD, DNS, DHCP, NAT, TFTP).

### Pre-change checks

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | How is the PDU mounted? | Front rails | It has to come off the front |
| 2 | What's plugged into it? | Only the tiny PCs | Switches and panel stay up |
| 3 | What does the PDU do besides power? | 💡 **It hides the tangle of power bricks** at the bottom of the rack | Moving it would expose the mess. The original scope was incomplete. |
| 4 | Rear rails available? | ✅ Yes | The move is possible |

**Decision:** Go ahead, but expand the scope to rework the brick cabling in the same change instead of leaving a mess at the front.

### What went off-plan

| # | Step | Result | What it showed |
|:-:|---|---|---|
| 1 | Everything powered off before any cables were touched | ✅ | 🧯 No live work on power cabling |
| 2 | How Decarabia went down | ⚠️ PDU switched off, not a Windows shutdown | A hard power-off of the only DC. It needs an event-log and AD health check on the next boot. |

> 🧠 **Lesson:** The pre-change check found a second job the PDU was quietly doing. Changes have side effects, so the scope gets updated before work starts. A DC should also get a planned shutdown before its power is cut.

---

## 3. Cable Management Rework

| Item | Decision | Why |
|---|---|---|
| Velcro straps | **Loop (fuzzy) side out** on every strap | The hook side can't snag a neighboring bundle by accident, and every bundle offers the same loop surface when something *should* be attached |
| Cord labels | Skipped | The four Lenovo bricks are identical and interchangeable |
| Rack plates | One blank and one vented cover removed for repositioning | At least one makes room for the drive tray |
| 1U hot-swap drive tray (two 3.5" drives, 3D-printed) | Planned at **U2** | The bottom of the rack runs coolest, and heavy drives low keep the rack stable. Leave air space above the warm power bricks. |
| Video cable to the GeeekPi panel | ⚠️ 2–3 ft of slack | A ~1 ft DisplayPort-to-HDMI cable will replace the adapter plus long HDMI cable |

> 🧠 **Lesson:** Pick one cabling convention and use it everywhere. Small rules like loop-side-out keep a rack easy to change later.

---

## 4. Side Question: Powering a Travel Router

A **TP-Link Roam 6 (TL-WR1512X)** travel router was added to the cart.

| # | Option | Result | What it showed |
|:-:|---|---|---|
| 1 | USB port on a tiny PC | ❌ Ruled out | The router wants 5V/3A (about 15 W). A USB 3.0 port gives about 4.5 W, and the router would go dark whenever that PC shut down. |
| 2 | USB ports on the cart's power strip | ❌ Ruled out | 3A total shared across three ports leaves no headroom |
| 3 | Its own USB-C adapter on a strip outlet | ✅ Chosen | Full rated power and independent of the PCs |

The adapter's cable is too short, so a longer **USB-C to USB-C cable** is on the shopping list.

**Sorting spare USB-C cables:**
- USB-C on both ends: the spec requires at least 3A, which is enough.
- Markings like 60W, 100W, or 240W confirm the rating.
- Skip USB-C "extensions" with a female end, which are outside the spec.
- When unsure, run the router under load, or use an inline USB-C power meter.

> 🧠 **Lesson:** Match the power source to the device's rated draw, and don't let network gear depend on a PC staying on.

---

## 5. Result

- CHG-0002 scope defined, with acceptance criteria and a rollback plan.
- PDU removed from the front of the rack. Rack plates removed for repositioning.
- Cable standard set: Velcro, loop side out.
- Drive tray placement planned at U2.
- Travel router power plan decided.
- Shopping list: ~1 ft DisplayPort-to-HDMI cable, 3–4 ft USB-C to USB-C cable (3A / 60W+).

---

## 6. Follow-ups

- [ ] Finish CHG-0002: PDU on the rear rails, bricks secured, plates and drive tray installed
- [ ] Power on Decarabia first, then Mothman, then Pixie
- [ ] Hard power-off review on Decarabia: event IDs **41** and **6008**, core DC services running, `dcdiag /q`
- [ ] Post-change checks: `nicea.local` resolves, Pixie gets **192.168.0.101**, Mothman reaches the internet, Tftpd64 relaunched if needed
- [ ] Warm-up carried over: NetBIOS name, Workstations OU still protected
- [ ] Decide what the hot-swap drives connect to (power and data)
- [ ] Decide the travel router's role in the lab
- [ ] NJG-0004 (Group Policy), NJG-0005 (password reset + unlock), NJG-0006 (surprise ticket), then stretch goals

---

## 7. Skills Practiced and Cert Mapping

| Activity | A+ | Network+ | Security+ |
|---|:-:|:-:|:-:|
| Change request with scope, acceptance criteria, and rollback | | ✅ | ✅ |
| Pre-change checks that caught an unplanned side effect | ✅ | ✅ | ✅ |
| Rack power: PDU placement, separate power for network gear | ✅ | ✅ | |
| Rack cable management and labeling decisions | ✅ | ✅ | |
| Airflow and heat placement in a rack | ✅ | ✅ | |
| Physical safety: powering off before handling cabling | ✅ | | |
| Graceful vs. hard shutdown of a server; Event Viewer follow-up | ✅ | | ✅ |
| Video connectors: DisplayPort vs. HDMI | ✅ | | |
| USB-C power ratings and cable selection | ✅ | | |
