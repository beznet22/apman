# APMan — Architecture Specification v2.0

**Version:** 2.0
**Date:** 2026-11-27
**Status:** Draft
**Audience:** Implementing engineer, reviewing architect, and the coding agent that will build this system
**Owner:** _to be assigned_

APMan (**Access Point & Hospitality Wi-Fi Manager**) is a Windows tray application that gives a
small hotel controlled guest Wi-Fi on its existing MikroTik hardware: per-stay access, per-device
caps, timed expiry, and a Telegram control surface for non-technical front-desk staff.

This document is the single source of truth. Every capability claim is either cited to a vendor
manual page or listed in the limits matrix in §1. Where something cannot work, it says so.

**This revision replaces v1 entirely.** v1 contained several defects that were not stylistic — two
of them prevented the application from functioning at all, and one was a data-loss bug. §12
records the decisions and the alternatives that were rejected.

---

## Table of contents

- [§0 Front matter, glossary, and reading guide](#0-front-matter)
- [§1 Objectives, capability limits, and non-goals](#1-objectives-capability-limits-and-non-goals)
- [§2 Network architecture and capacity](#2-network-architecture-and-capacity)
- [§3 Provisioning](#3-provisioning)
- [§4 Isolation, QoS, and the RouterOS API contract](#4-isolation-qos-and-the-routeros-api-contract)
- [§5 Data model, connections, secrets, and migration](#5-data-model-connections-secrets-and-migration)
- [§6 HTTP contract](#6-http-contract)
- [§7 Telegram UX and the guest portal page](#7-telegram-ux-and-the-guest-portal-page)
- [§8 Packaging, build, distribution, and the hotspot asset pipeline](#8-packaging-build-distribution-and-the-hotspot-asset-pipeline)
- [§9 Threat model](#9-threat-model)
- [§10 Operations and runbooks](#10-operations-and-runbooks)
- [§11 Test strategy](#11-test-strategy)
- [§12 References and decision log](#12-references-and-decision-log)
- [Appendix A — Verification gates](#appendix-a--verification-gates-for-the-implementing-build)

---

## §0 Front matter

### §0.1 Scope of this document

This is an architecture and implementation specification. It **describes** `pyproject.toml`, the
CI workflow, the database migration, and the hotspot page set. It does not create them. An
implementing engineer following this document will produce them.

### §0.2 Glossary

| Term | Meaning |
|---|---|
| **CAP** | Controlled Access Point. A MikroTik device whose radio is managed by a CAPsMAN controller. |
| **CAPsMAN** | The controller. This document uses the **legacy** `/caps-man` menu throughout, not `/interface/wifi`. |
| **datapath** | The CAPsMAN profile that decides how wireless client traffic is forwarded (bridge, horizon, VLAN, forwarding mode). |
| **horizon** | Bridge split-horizon value. Ports sharing a horizon never forward to each other. |
| **manager forwarding** | The CAPsMAN forwarding mode where all client traffic transits the controller. Configured as `local-forwarding=no`, which is the default. |
| **FastTrack** | RouterOS connection-tracking bypass that speeds up routed traffic — and bypasses several queue types. |
| **DPAPI** | Windows Data Protection API. Used here in machine scope to encrypt secrets at rest. |
| **walled garden** | The pre-authentication allowlist. Traffic listed here passes before a hotspot login. |
| **OUI / MAC** | Hardware address. Used here as the device identity for caps and approvals. |
| **WPA2-PSK** | Pre-shared-key Wi-Fi security. The only PSK mode the legacy CAPsMAN supports. |
| **LT** | MikroTik's long-term release channel. |

### §0.3 Reading guide

If you are implementing, read §5 (§data), §6 (HTTP), §7 (UX) and §8 (deployment) in that order —
they define the code. §2, §3 and §4 define what the network must look like before any code runs.
§1 and §9 tell you what the system deliberately does not do.

If you are reviewing, §12 is the fastest way to see what was decided and why.

---

## §1 Objectives, capability limits, and non-goals

### §1.1 Objectives

1. **Guest Wi-Fi without a hardware upgrade.** Everything runs on the existing RB951Ui-2HnD fleet.
   No new access points, no managed switch, no controller VM.
2. **Per-stay internet access, not per-hotel.** A stay is created at check-in, carries its own
   expiry and device cap, and dies at checkout. Access is granted to a *stay*, never to "the hotel
   Wi-Fi" in general.
3. **A Telegram-only control surface.** Front-desk staff operate the system from a phone. No web
   admin panel, no RDP, no CLI.
4. **Honest limits.** The system states what it cannot do. See §1.3.
5. **Reversible and observable.** Every change to the router is preceded by an export and a backup,
   and every page deployment is verifiable and reversible.

### §1.2 What "zero-typing" means here

Zero-typing applies to **daily operations**: check-in, extend, check-out, device approval, staff
revocation. Those are taps.

It does **not** apply to **inventory setup** — creating rooms, zones, and the hotel name is
inherently data entry and requires typing. v1 over-promised this and is corrected here. Inventory
work happens once per hotel, or occasionally when a wing is added.

### §1.3 Capability limits matrix

Every row is a hard constraint of the chosen hardware or software, with its source. Nothing in
this document may contradict this table.

| # | Limit | Consequence | Source |
|---|---|---|---|
| L1 | RouterOS **7.24.7 long-term** is the supported target. 7.25.2 (stable) is a tested alternative. | Provisioning commands are validated against 7.24.7. | [7.24.7 LT release](https://forum.mikrotik.com/t/7-24-7-long-term-is-released/274639) |
| L2 | Architecture is **MIPSBE**; the wireless driver lives in the **separate `wireless` package** since 7.13. | `wireless-<ver>-mipsbe.npk` must be installed and **must match the RouterOS version exactly**. | [Missing wireless interface](https://help.mikrotik.com/docs/spaces/RKB/pages/280657934/Missing+wireless+or+wifi+interface+after+update) |
| L3 | The radio is **2.4 GHz only**, **802.11b/g/n**, 2 chains, 300 Mbit/s nominal. | No 5 GHz. No 802.11ac/ax. No band steering. | [RB951Ui-2HnD product page](https://mikrotik.com/product/RB951Ui-2HnD) |
| L4 | Legacy CAPsMAN `authentication-types` accepts only `wpa-psk, wpa2-psk, wpa-eap, wpa2-eap`. | **WPA3 is impossible.** Staff and TV networks use WPA2-PSK. The guest network is open by design (§3.3). | [`/caps-man/security`](https://manual.mikrotik.com/docs/cli-reference/caps-man/security/) |
| L5 | **No 802.11r/k/v.** The legacy `wireless` stack does not implement fast transition, neighbour reports, or BSS transition management. | Roaming between CAPs is client-driven and may take a second or two. Do not claim seamless roaming. | [Wi-Fi package comparison](https://manual.mikrotik.com/docs/wireless/wifi/) |
| L6 | Ethernet ports are **10/100**, not gigabit; the CPU is a **single 600 MHz core** with **128 MB RAM**. | **100 Mbit/s is the hard ceiling per port.** With manager forwarding, every CAP's traffic transits RB951 #1, so the aggregate ceiling is the controller's port. See §2.3. | [RB951Ui-2HnD product page](https://mikrotik.com/product/RB951Ui-2HnD) |
| L7 | `local-forwarding=no` is the **default** and is kept. | CAPs carry no forwarding load, but **RB951 #1 carries all of it** — CPU and every byte. | [`/caps-man/datapath`](https://manual.mikrotik.com/docs/cli-reference/caps-man/datapath/) |
| L8 | `client-to-client-forwarding` **defaults to `no`** and only governs clients on the *same* virtual interface. | It is not an isolation mechanism on its own. `bridge-horizon` does the cross-SSID work. See §4.1. | [`/caps-man/datapath`](https://manual.mikrotik.com/docs/cli-reference/caps-man/datapath/) |
| L9 | **HotSpot is IPv4-only.** | No IPv6 addressing for guest clients. No IPv6 claims. | [HotSpot guide](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/) |
| L10 | FastTrack **bypasses simple queues** and queue trees parented on `global`. | Guest shaping (a hotspot `rate-limit`, which creates a simple queue) **silently stops working** if FastTrack is ever enabled. See §4.3. | [Queues](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/) |
| L11 | Supported scale: **3 SSIDs, ≤ 60 associated clients per AP**, rooms paginated. | Rooms are paged in the Telegram grid (10 per page). See §1.4. | [RB951Ui-2HnD product page](https://mikrotik.com/product/RB951Ui-2HnD) — 2.4 GHz, 2-chain, single core |
| L12 | The router serves the hotspot pages from its own flash. | APMan must **push** them; the router cannot read the Windows filesystem. See §8.1. | [Hotspot customisation](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation/) |

### §1.4 Scale guidance

| Parameter | Guidance | Reason |
|---|---|---|
| Rooms per hotel | ≤ 200, paged at 10 per screen | Callback payload limits (§7.5) and grid readability |
| Rooms per zone | ≤ 40 | Keeps a page meaningful |
| Devices per AP | ≤ 30 sustained, 60 absolute | 2.4 GHz single-radio contention |
| CAPs per controller | ≤ 6 on RB951 #1 | Manager forwarding puts all traffic through one 100 Mbit port and one CPU core |
| Concurrent stays | ≤ 100 active | Telegram message rate and router API call volume |
| Guest rate limit | 5 Mbit down / 2 Mbit up default | 100 Mbit port shared across all guests |

### §1.5 Non-goals

- **5 GHz.** The hardware has no 5 GHz radio.
- **WPA3.** The legacy CAPsMAN security enum has no WPA3 (§1.3 L4).
- **RADIUS, billing, captive-portal payments.** Out of scope; the hotspot gate is the product.
- **PMS / property-management integration.** Stays are entered by staff, not imported.
- **Per-SSID VLANs.** A *design choice*, not a hardware limit — legacy CAPsMAN supports
  `vlan-mode` and `vlan-id`. VLANs are declined because they require a VLAN-aware switch, which the
  stated deployment does not have, and because they multiply the addressing surface. §4.1 explains
  how isolation is achieved without them.
- **Public internet exposure of the front-desk PC.** The portal binds to the LAN only.
- **Guest identity verification.** APMan tracks MAC addresses; it does not know who a guest is.

---

## §2 Network architecture and capacity

### §2.1 Topology

```text
+----------------------------------+
|  Starlink router  (Wi-Fi off)    |
+----------------+-----------------+
                 | ether1  (WAN, DHCP client)
+----------------v-----------------+
|  RB951Ui-2HnD #1  (controller)   |
|  bridge-lan   192.168.88.1/22    |
|  CAPsMAN + HotSpot + queues      |
|  wlan1 disabled                  |
+-----+---------------------+------+
      | ether2-5 (LAN)      |
+-----v------------+   +-----v-------------------+
| RB951 #2..N      |   | Windows front desk      |
| CAP mode         |   | 192.168.88.10           |
| Level 4 licence  |   | APMan.exe  :5000        |
| 3 SSIDs          |   | SQLite + Telegram + tray|
+------------------+   +-------------------------+
```

RB951 #1's own radio is disabled so its single core does only controller work: CAPsMAN, hotspot,
NAT, queues, and the firewall. This matters — see §2.3.

### §2.2 Addressing

| Item | Value |
|---|---|
| LAN subnet | `192.168.88.0/22` |
| Gateway | `192.168.88.1` on `bridge-lan` |
| APMan host | static `192.168.88.10` |
| DHCP pool | `192.168.88.50` – `192.168.91.250` |
| WAN | `ether1`, DHCP client |
| DNS for clients | Router-resolved; the hotspot intercepts DNS on 64872 |

The `/22` is inherited from v1 and kept: it gives ~1000 addresses without subnetting work. It is
not a scale claim — §1.3 L11 bounds real capacity, not the address plan.

### §2.3 Hardware role table and package requirements

| Device | Role | Packages required | Licence | Forwards traffic? |
|---|---|---|---|---|
| RB951Ui-2HnD #1 | Controller: CAPsMAN, HotSpot, NAT, queues, firewall | `routeros-7.24.7-mipsbe.npk` **and** `wireless-7.24.7-mipsbe.npk` | 4 (factory) | **Yes — all of it** (manager forwarding) |
| RB951Ui-2HnD #2..N | CAP: radios only | `routeros-7.24.7-mipsbe.npk` **and** `wireless-7.24.7-mipsbe.npk` | **≥ 4 required** to be a CAP | No |
| Windows front desk | APMan.exe | none | n/a | No |

The `wireless` package is **not optional** and **not bundled** since RouterOS 7.13. Without it the
`/caps-man` menu and the radio interfaces simply do not exist, and every CAPsMAN command is inert.
This is the single most common provisioning failure and §3.1 handles it explicitly.

A CAP needs **Level 4** RouterOS licence or higher. Factory licence on RB951Ui-2HnD is 4, so this
is satisfied out of the box — but verify it, because licence transfers are possible.

### §2.4 Capacity table

| Constraint | Value | Why it matters |
|---|---|---|
| Port bandwidth | **100 Mbit/s** per Ethernet port | The controller is the choke point for every guest byte |
| Aggregate guest throughput | **≤ 100 Mbit/s**, realistically ~60–70 Mbit/s | Manager forwarding funnels all CAPs through one port |
| CPU | 1 × 600 MHz | Queueing, NAT, and CAPsMAN on one core |
| RAM | 128 MB | Sufficient; not a constraint here (v1 wrongly claimed flash pressure) |
| Flash | 128 MB NAND | Ample. The hotspot page set is ≤ 6 × 60 KiB (§8.1) |
| Wireless | 2.4 GHz, 2 chains, 300 Mbit/s nominal | Per-AP realistic ~60–90 Mbit/s at close range |
| Concurrent guests | ≤ 30 per AP sustained | Single-radio airtime |

**The 100 Mbit/s ceiling is the load-bearing number in this document.** If a hotel has a Starlink
plan above 100 Mbit/s, the controller port — not the WAN — becomes the bottleneck. State this to
the customer rather than discovering it under load.

---

## §3 Provisioning

All commands in this section require RouterOS 7.24.7 with the `wireless` package installed. Every
command is traceable to a `manual.mikrotik.com` page; the citations appear inline.

### §3.0 Before you change anything

1. **Verify the package version match.** RouterOS and `wireless` must be the same version. A
   mismatched `wireless` package will not load.
```routeros
   /system/resource/print
   /system/package/print
   ```
   Expect both `routeros` and `wireless` at `7.24.7`. See
   [Packages](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages/).

2. **Confirm there is a `flash` directory.** If the file list shows `flash`, all persistent files
   must live inside it; everything outside is a RAM disk and is lost on reboot.
```routeros
   /file/print where type=directory
   ```
   See [Files](https://manual.mikrotik.com/docs/system-information-and-utilities/files/).

3. **Export and back up before any mutation.**
```routeros
   /export file=pre-apman
   /system backup save name=pre-apman
   ```
   Copy both off the device. §3.5 covers restoration.

4. **Write down the current management path.** If you run the hotspot on the interface you manage
   the router through, you will lose access until you log in on the login page. Manage the router
   from `ether2-5`, or add an IP binding for your own machine first.

### §3.1 Main controller (RB951Ui-2HnD #1)

Execute from a clean, minimal configuration. The order matters: **the `wireless` package must be
verified before anything else**, because every `/caps-man` command below is inert without it.

#### §3.1.1 Verify the wireless package first

```routeros
/system/package/print
```

If `wireless` is absent, upload `wireless-7.24.7-mipsbe.npk`, reboot, and re-check. Do not proceed
to §3.1.5 until the radio interfaces appear:

```routeros
/interface/wireless/print
```

Citing: [Missing wireless interface after update](https://help.mikrotik.com/docs/spaces/RKB/pages/280657934/Missing+wireless+or+wifi+interface+after+update).

#### §3.1.2 Bridge, addressing, DHCP

```routeros
/interface bridge add name=bridge-lan
/interface bridge port
add bridge=bridge-lan interface=ether2
add bridge=bridge-lan interface=ether3
add bridge=bridge-lan interface=ether4
add bridge=bridge-lan interface=ether5

/interface wireless set wlan1 disabled=yes

/ip address add address=192.168.88.1/22 interface=bridge-lan
/ip dhcp-client add interface=ether1 disabled=no

/ip pool add name=apman-pool ranges=192.168.88.50-192.168.91.250
/ip dhcp-server add name=apman-dhcp interface=bridge-lan address-pool=apman-pool lease-time=12h disabled=no
/ip dhcp-server network add address=192.168.88.0/22 gateway=192.168.88.1 dns-server=192.168.88.1
```

The hotspot runs on the **bridge**, not on a bridge port — a hotspot server binds to one interface,
and serving several ports requires the bridge.
Citing: [`/ip/hotspot`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/).

#### §3.1.3 Firewall

The input chain must accept the WAN DHCP client **before** the blanket drop, or the router loses its
address on lease renewal. This ordering is the whole point of this section.

```routeros
/ip firewall filter
add chain=input action=accept connection-state=established,related
add chain=input action=accept protocol=udp dst-port=68 in-interface=ether1 \
    comment="WAN DHCP client - must precede the ether1 drop"
add chain=input action=accept in-interface=bridge-lan src-address=192.168.88.0/22 \
    comment="LAN administration"
add chain=input action=drop connection-state=invalid
add chain=input action=drop in-interface=ether1 comment="drop all other WAN input"

add chain=forward action=accept connection-state=established,related
add chain=forward action=drop connection-state=invalid
add chain=forward action=drop in-interface=ether1 connection-state=new \
    comment="no unsolicited inbound from WAN"

add chain=forward action=accept src-address=192.168.88.0/22 dst-address=192.168.88.10 \
    protocol=tcp dst-port=5000 comment="guests reach the APMan portal only"
add chain=forward action=drop src-address=192.168.88.0/22 dst-address=192.168.88.0/22 \
    comment="guests cannot reach other LAN hosts"

/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade
```

**Why the guest→LAN rules exist:** `bridge-horizon` and `client-to-client-forwarding` operate at
layer 2 between *wireless* clients. They do nothing about a wireless guest reaching a *wired* host —
the front-desk PC, a printer, a NAS. The two `forward` rules above close that gap. See §4.1 for what
each control actually covers.

Do **not** attempt to reimplement the hotspot's own blocking. A running hotspot injects dynamic NAT
and filter rules (`hs-unauth`, `hs-unauth-to`, `hs-input`) that already reject unauthenticated
traffic. Add APMan-specific exceptions to the `pre-hotspot` and `pre-hs-input` chains instead.
Citing: [HotSpot](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/).

#### §3.1.4 API service and user

**Transport decision:** plaintext `api` on 8728, restricted two ways — `available-from` **and** a
firewall rule. The reasoning is in §4.2 and D25: `api-ssl` without an installed certificate offers
only anonymous Diffie-Hellman ciphers, which real TLS clients refuse, so the application could not
connect at all.

```routeros
/ip service set api disabled=no port=8728 available-from=192.168.88.10/32
/ip service set api-ssl disabled=yes
/ip service set www disabled=yes
/ip service set www-ssl disabled=yes
/ip service set telnet disabled=yes
/ip service set ftp disabled=yes
/ip service set ssh disabled=yes

/ip firewall filter
add chain=input action=drop protocol=tcp dst-port=8728 \
    src-address=!192.168.88.10 comment="API only from the APMan host"
```

`available-from` is **not** access control on its own. The manual is explicit: a client from another
address can still open the TCP connection, the router then closes it, and the port stays visible.
The firewall drop above is the real control.
Citing: [`/ip/service`](https://manual.mikrotik.com/docs/cli-reference/ip/service/).

Create a dedicated API user with a minimal policy set — **not** `group=full`:

```routeros
/user group add name=apman policy=api,read,write,test
/user add name=apman-api password=<from settings> group=apman
```

If an entity with a different name already exists, replace it rather than adding alongside.

#### §3.1.5 CAPsMAN channels

```routeros
/caps-man channels add name=ch-2ghz band=2ghz-b/g/n width=20 
```

`/caps-man/channels` accepts `band, comment, extension-channel, frequency, name, tx-power, width,
save-selected`. **`country` and `installation` are not valid here** — v1 put them here and they do
not belong. They go on the configuration profile (§3.1.6).
Citing: [`/caps-man/channels`](https://manual.mikrotik.com/docs/wireless/abgn/capsman/).

Width is pinned to 20 MHz deliberately: in a hotel with overlapping APs, 40 MHz in 2.4 GHz creates
co-channel interference that costs more than it gains.

#### §3.1.6 CAPsMAN configuration profiles

Three profiles, one per SSID. **All three are visible** (`hide-ssid=no`): hiding the SSID is
client-UX only and buys no security — the manual says so directly.

```routeros
/caps-man configuration
add name=cfg-guest mode=ap ssid=APMan-Guest country=<site-country> installation=indoor \
    hide-ssid=no channel=ch-2ghz datapath=dp-guest security=sec-guest
add name=cfg-tv mode=ap ssid=APMan-TV country=<site-country> installation=indoor \
    hide-ssid=no channel=ch-2ghz datapath=dp-tv security=sec-tv
add name=cfg-staff mode=ap ssid=APMan-Staff country=<site-country> installation=indoor \
    hide-ssid=no channel=ch-2ghz datapath=dp-staff security=sec-staff
```

`country` must be set per site: it bounds permitted frequencies and transmit power, and leaving it
unset substitutes an FCC-compliant default that may be illegal elsewhere.
Citing: [`/caps-man/configuration`](https://manual.mikrotik.com/docs/wireless/abgn/capsman/).
The `hide-ssid` behaviour is documented on the same page: *"Changing this setting does not improve
the security of the wireless network."*

#### §3.1.7 CAPsMAN datapath

```routeros
/caps-man datapath
add name=dp-guest bridge=bridge-lan bridge-horizon=1 \
    client-to-client-forwarding=no local-forwarding=no
add name=dp-tv bridge=bridge-lan bridge-horizon=1 \
    client-to-client-forwarding=no local-forwarding=no
add name=dp-staff bridge=bridge-lan bridge-horizon=1 \
    client-to-client-forwarding=no local-forwarding=no
```

Three things to understand, because v1 got all three wrong:

- `bridge-horizon` must be **identical on all three** datapaths. Horizon works by refusing to forward
  between ports that share a horizon value, so different values defeat it. Same value across the
  three dynamic ports is what stops guest↔staff↔TV traffic.
- `client-to-client-forwarding=no` is the **default**. It is restated for explicitness, but it only
  governs clients on the *same* virtual interface — it is not the cross-SSID mechanism. Horizon is.
- `local-forwarding=no` is also the **default**, and it is a deliberate choice: CAPs forward nothing,
  and RB951 #1 forwards everything. That is why §2.4's 100 Mbit/s ceiling exists.

Citing: [`/caps-man/datapath`](https://manual.mikrotik.com/docs/cli-reference/caps-man/datapath/).

#### §3.1.8 CAPsMAN security

The guest network is **open**. Staff and TV are **WPA2-PSK**.

```routeros
# Guest: no authentication, no encryption at L2.
/caps-man security add name=sec-guest

# Staff and TV: WPA2-PSK, AES, no TKIP.
/caps-man security
add name=sec-staff authentication-types=wpa2-psk encryption=aes-ccm \
    group-encryption=aes-ccm disable-pmkid=yes passphrase=<from settings>
add name=sec-tv authentication-types=wpa2-psk encryption=aes-ccm \
    group-encryption=aes-ccm disable-pmkid=yes passphrase=<from settings>
```

**Why the guest network is open** (D26): an open SSID removes the join step entirely — the guest
taps the network name — and removes any shared secret to leak, which also blunts insider abuse. The
access control is not L2; it is the hotspot gate at L3/L4. Be clear about the cost: WPA2-PSK gives
per-client unicast encryption even when the PSK is public, because each station negotiates its own
PTK. An open SSID gives none. `bridge-horizon` stops guests *reaching* each other but cannot prevent
passive capture in range. This is an accepted, documented trade (D27), mitigated by isolation but
not eliminated by it.

**`disable-pmkid=yes` has a caveat.** The manual states: *"Disabling PMKID can cause compatibility
issues with client devices that make use of it."* If staff report that phones fail to associate
after this change, set `disable-pmkid=no` on the affected profile and re-test. Record the rollback:

```routeros
/caps-man security set sec-staff disable-pmkid=no
```

Citing: [`/caps-man/security`](https://manual.mikrotik.com/docs/cli-reference/caps-man/security/).

#### §3.1.9 CAPsMAN manager and provisioning

```routeros
/caps-man manager set enabled=yes upgrade-policy=require-same-version

/caps-man provisioning
add action=create-dynamic-enabled master-configuration=cfg-guest \
    slave-configurations=cfg-tv,cfg-staff
```

`upgrade-policy=require-same-version` is not cosmetic: it refuses to provision a CAP whose
RouterOS version differs from the controller's. That mechanically enforces the version-match rule
that §1.3 L2 states as a risk.
Citing: [`/caps-man/manager`](https://manual.mikrotik.com/docs/wireless/abgn/capsman/).

#### §3.1.10 Access lists for TV and Staff

An access list **defaults to allow**. A reject rule is therefore mandatory to get default-deny.

```routeros
/caps-man access-list
add interface=all ssid-regexp="APMan-TV" action=reject comment="DEFAULT_BLOCK_NON_TV"
add interface=all ssid-regexp="APMan-Staff" action=reject comment="DEFAULT_BLOCK_NON_STAFF"
```

Approved devices are inserted **above** these rules. Use `place-before` with the catch-all's id.

Citing: [`/caps-man/access-list`](https://manual.mikrotik.com/docs/cli-reference/caps-man/access-list/).

#### §3.1.11 HotSpot

```routeros
/ip hotspot profile add name=hsprof1 hotspot-address=192.168.88.1 \
    html-directory=hs-apman login-by=http-pap
/ip hotspot add name=hotspot1 interface=bridge-lan address-pool=apman-pool \
    profile=hsprof1 disabled=no idle-timeout=1h

/ip hotspot user profile
set default rate-limit="2M/5M" shared-users=1
```

Four decisions in that block:

- **`login-by=http-pap`.** The APMan portal submits a username and password to the hotspot on the
  guest's behalf. `http-chap` requires the browser to hash a challenge with JavaScript, which an
  API-driven login cannot do. `http-pap` is what makes a server-side login possible.
  Citing: [HotSpot login methods](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/).
- **`shared-users=1`.** One hotspot user per device MAC means one concurrent session per user. Setting
  it to `max_devices` — as v1 did — is contradictory: it implies one user per *stay*, which conflicts
  with per-MAC accounting. See §4.4.
  Citing: [`/ip/hotspot/user/profile`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/user/profile/).
- **`idle-timeout=1h`** on the server, not the default 5 minutes. Unauthenticated hosts are removed
  from `/ip/hotspot/host` after the idle timeout, and the device-approval screen reads from that
  list. Five minutes is too short for a staff member to walk to reception and tap a TV.
- **Walled garden** for the APMan portal, so the QR URL is reachable before login:

```routeros
/ip hotspot walled-garden ip add action=accept dst-address=192.168.88.10 \
    comment="APMan portal"
```

Both walled-garden forms exist — host-based (`/ip/hotspot/walled-garden`) and address-based
(`/ip/hotspot/walled-garden/ip`). The address form is used here because the portal is an IP, not a
hostname. Without it the entire guest flow fails: an unauthenticated client has everything rejected
except walled-garden traffic.

### §3.2 Secondary access points (CAPs)

```routeros
/system reset-configuration caps-mode=yes keep-users=yes
```

Verify on the controller that each CAP appeared:

```routeros
/caps-man remote-cap print
/caps-man radio print
```

A CAP whose version differs from the controller will not be provisioned while
`upgrade-policy=require-same-version` is set. Upgrade it to 7.24.7 with the matching `wireless`
package, exactly as in §3.0.

### §3.3 Captive portal

**The guest flow is: tap the SSID → the OS captive-portal sheet appears → enter the 6-digit
per-stay PIN (or tap 📷 to scan the in-room QR).**

There is no join QR. The guest network is open and visible (§3.1.8), so association requires no
credential at all. What used to be two QR scans is now one tap plus one PIN.

#### §3.3.1 What the router does, and what it does not

This is the part v1 got wrong, and it changes the design.

- **HTTP requests from unauthenticated clients are redirected** by the router's `wproxy` on port
  64874, which shows the hotspot login page.
- **HTTPS requests are not redirected.** The `hs-unauth` chain sends TCP 443 to `wproxy` on 64875,
  which *only* passes walled-garden HTTPS through. There is no redirect for HTTPS.
- Therefore a `<meta http-equiv="refresh">` to an `http://` URL fires only for plaintext HTTP.
  Modern clients probe over HTTPS first, so the redirect is a convenience, never a guarantee.

Citing: [HotSpot captive portal](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/).

The practical consequence: the PIN path must always work, the room card must carry the portal URL
and PIN, and the in-page camera scan exists because discovery cannot be relied upon.

#### §3.3.2 Headless login

The actual authentication is fully headless. `/ip/hotspot/active/login` logs in a device that is in
`/ip/hotspot/host`, *"without the login page"*:

```routeros
/ip/hotspot/active/login user=<stay-user> password=<stay-pass> ip=<client-ip> mac-address=<client-mac>
```

Arguments: `ip`, `mac-address`, `user`, `password`, `domain`.
Citing: [`/ip/hotspot/active/login`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/active/login/).

So APMan never needs the guest to submit a form to the router. The guest submits to APMan; APMan
talks to the router.

#### §3.3.3 The in-page camera button

**It uses HTML Media Capture, not `getUserMedia`.** `getUserMedia` is restricted to secure contexts;
in an insecure context `navigator.mediaDevices` is `undefined` and the call throws. A secure context
is HTTPS, `file://`, `localhost`, or `127.0.0.0/8` — a private `192.168.x.x` address does **not**
qualify, and the portal is `http://192.168.88.10:5000`.
Citing: [MDN `getUserMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia), [MDN secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts).

The working mechanism has no such gate:

```html
<input type="file" accept="image/*" capture="environment" hidden id="qr-input">
<label for="qr-input" class="btn">Scan QR code</label>
```

The spec exists to *"declaratively request use of a media capture mechanism, such as a camera, from
within a file upload control."*
Citing: [MDN `capture`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture).

`capture` is **mobile-only**. On desktop it degrades to a file picker, which is a dead end, so the
control is **hidden entirely on coarse-pointer devices' absence** — see §7.6.

#### §3.3.4 Two page sets, two jobs

There are two distinct surfaces and they must not be conflated.

| | Hotspot pages | APMan portal |
|---|---|---|
| Served by | RB951, files in `flash/hs-apman` | FastAPI on `192.168.88.10:5000` |
| When | Pre-authentication | Pre-authentication (walled-gardened) |
| Files | `login.html`, `alogin.html`, `status.html`, `logout.html`, `error.html`, `errors.txt` | Jinja2 templates |
| Purpose | Hand the guest to APMan | PIN entry, QR claim, device management |
| Selected by | `html-directory-override` | n/a |

The hotspot page's job is small: look good, and send the guest to the portal. The portal does the
work. Both are reachable only over HTTP, and the guest is offline when the hotspot page renders —
which is why §8.1 imposes a hard no-external-requests rule.

### §3.4 Windows host

```shell
netsh interface ip set address name="Ethernet" static 192.168.88.10 255.255.252.0 192.168.88.1
netsh interface ip set dns name="Ethernet" static 192.168.88.1
netsh advfirewall firewall add rule name="APMan Portal" dir=in action=allow protocol=TCP localport=5000
```

Bind Uvicorn to `192.168.88.10:5000`, **not** `0.0.0.0`. The portal must never be reachable from
`ether1`. DNS points at the router so client hostnames resolve through the hotspot's resolver.

### §3.5 Rollback

Restore in this order. Each step is independently usable.

1. **Hotspot pages** — the single most likely thing to break, and the one that locks guests out:
```routeros
   /ip/hotspot/reset-html hotspot1
   ```
2. **CAPsMAN config** — remove the objects this document created:
```routeros
   /caps-man provisioning remove [find]
   /caps-man configuration remove [find where name~"cfg-"]
   /caps-man datapath remove [find where name~"dp-"]
   /caps-man security remove [find where name~"sec-"]
   /caps-man channels remove [find where name="ch-2ghz"]
   /caps-man manager set enabled=no
   ```
3. **Firewall / services** — restore the pre-change export:
```routeros
   /import file-name=pre-apman.rsc
   ```
4. **Full restore** — only if 1–3 are insufficient:
```routeros
   /system backup load name=pre-apman
   ```
   A system backup restores the whole configuration including users and certificates. It requires a
   reboot and will disconnect you.

**Verification checklist after any change** — run all six and compare against expectation:

```routeros
/interface/wireless/print                 # radios present, not disabled on CAPs
/caps-man remote-cap/print                # every CAP present and running
/caps-man registration-table/print        # clients associated
/ip/hotspot/host/print                    # pre-auth devices visible
/ip/hotspot/active/print                  # authenticated sessions
/file/print where name~"hs-apman"         # page set present
```

---

## §4 Isolation, QoS, and the RouterOS API contract

### §4.1 Isolation truth table

No single control isolates guests. Three do, and each covers a different gap. This table is the
authoritative statement of what protects what.

| Control | Blocks | Does **not** block | Where configured |
|---|---|---|---|
| `client-to-client-forwarding=no` | Client→client traffic **on the same virtual interface, same AP** | Clients on *different* SSIDs; clients on different APs | `/caps-man/datapath` (§3.1.7) |
| `bridge-horizon` (identical on all three datapaths) | Traffic **between the three dynamic wireless bridge ports** — guest↔staff, guest↔TV, staff↔TV | Wireless→**wired** hosts; WAN→LAN | `/caps-man/datapath` (§3.1.7) |
| Firewall `forward` rules | Guest→**wired LAN** (front-desk PC, printers, NAS); WAN→LAN | Wireless↔wireless (that is horizon's job) | `/ip/firewall/filter` (§3.1.3) |
| Hotspot gate | **Any internet access** until a session exists | L2 visibility (see D27) | `/ip/hotspot` (§3.1.11) |

**The gap v1 left open:** horizon and `client-to-client-forwarding` are layer-2 controls between
*wireless* clients. A guest could still reach the wired front-desk PC on `192.168.88.10` — the very
machine running the portal — and anything else on the LAN. The §3.1.3 `forward` rules close it, and
they are not optional.

**What none of this does:** hide one guest's traffic from another guest listening in monitor mode.
The guest SSID is open (§3.1.8), so there is no L2 encryption. Isolation prevents *reaching*;
it does not prevent *observing*. That is recorded as an accepted risk in D27 and §9.

### §4.2 RouterOS API contract

APMan reaches the router over the RouterOS API. v1 asserted several things about this layer that
were wrong in ways that would prevent the application from connecting at all.

| Item | Contract | Source |
|---|---|---|
| Transport | Plaintext `api`, **TCP 8728**, `available-from=192.168.88.10/32`, **plus** a firewall `input` drop | [`/ip/service`](https://manual.mikrotik.com/docs/cli-reference/ip/service/) |
| Why not `api-ssl` | With `certificate=none`, `api-ssl` offers only **anonymous Diffie-Hellman**; real TLS clients refuse the handshake | same page |
| Login | **Plaintext only**: `=name=`, `=password=`. The legacy challenge-response path is rejected by current RouterOS | [API](https://manual.mikrotik.com/docs/developer-guides/api/) |
| Client option | `plaintext_login=True` is **mandatory** on RouterOS ≥ 6.43 | [`RouterOS-api`](https://pypi.org/project/RouterOS-api/) |
| Replies | `!done` terminates every sentence; `!re` is data; `!trap` is an error carrying a `category`; `!fatal` closes the connection; `!empty` is a no-data success | [API](https://manual.mikrotik.com/docs/developer-guides/api/) |
| Error handling | Branch on `!trap` `category` (0 missing item/command, 1 argument value, 2 interrupted, 3 scripting, 4 general, 5 API, 6 TTY, 7 `:return`). Never string-match the message | same page |
| Reads | Always send `.proplist`. Omitting it returns slow properties including performance counters, at a documented performance penalty — meaningful on a 600 MHz CPU | same page |
| Filtering | `print` has **no `where`**; use query words (`?key=value`). Query order is significant | same page |
| No regex | *"Regular expressions are not supported in API"* — the `~` operator will not work. Do client-side matching | same page |
| Updates | `set` accepts **no query**. `print` to collect `.id`, then `set` per item — two steps | same page |
| Concurrency | Tag every sentence with `.tag=` so replies cannot cross between the portal and the job queue | same page |
| Blocking | The library is synchronous. All calls go through `await asyncio.to_thread(...)` with a 5 s socket timeout | §7.1 |

### §4.3 QoS and FastTrack

Two shaping mechanisms, deliberately different, and one trap.

**Guests — hotspot profile `rate-limit` only.** No second queue.

```routeros
/ip hotspot user profile set default rate-limit="2M/5M" shared-users=1
```

The manual is explicit: *"A user rate limit creates a simple queue."* Adding our own queue for the
same traffic would shape it twice. Don't.
Citing: [`/ip/hotspot/user/profile`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/user/profile/).

**Staff and TV — mangle plus queue tree**, because they bypass the hotspot entirely (they are
`type=bypassed` IP bindings) and therefore get no hotspot queue.

```routeros
/ip firewall mangle
add chain=prerouting action=mark-connection new-connection-mark=staff-conn \
    src-mac-address=<staff-mac> dst-address-type=!local passthrough=yes
add chain=prerouting action=mark-packet new-packet-mark=staff-up \
    connection-mark=staff-conn passthrough=yes
add chain=postrouting action=mark-packet new-packet-mark=staff-down \
    connection-mark=staff-conn passthrough=yes

/queue tree
add name=staff-up parent=bridge-lan packet-mark=staff-up max-limit=2M
add name=staff-down parent=ether1 packet-mark=staff-down max-limit=4M
```

**`dst-address-type=!local` is mandatory.** The hotspot manual warns that a mangle rule which marks
all traffic from the hotspot network *"also marks the requests to the login page, and the page no
longer opens."* Excluding traffic to the router keeps the captive portal reachable. This is not a
style preference; omitting it breaks guest login.
Citing: [HotSpot](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/).

**The FastTrack trap.** FastTrack bypasses simple queues, and it bypasses queue trees whose parent
is `global`. So:

| Variant | FastTrack | Guest shaping | Staff/TV shaping | Verdict |
|---|---|---|---|---|
| A — queue tree `parent=global` | Must be **disabled** | Works | Works | Correct, but gives up NAT throughput on a 600 MHz CPU |
| B — queue tree parented on the interface | May stay **enabled** | Works | Works | **Chosen** (D16) |
| Any variant | FastTrack **enabled** | **Silently broken** | Broken for `parent=global` | Never do this |

The chosen design parents the queue trees on interfaces (`bridge-lan` for upload, `ether1` for
download), which the manual confirms is *not* bypassed: *"A queue tree with an interface as the parent
also limits FastTracked traffic."* FastTrack stays available for NAT throughput.
Citing: [Queues](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/).

> **Staging verification required.** Variant B is verified against the manual but has not been
> executed on this hardware. Confirm on a staging router that staff download shaping holds at
> 4 Mbit with FastTrack enabled before shipping.

**The rule that must never be violated:** do not enable FastTrack while guest shaping depends on a
hotspot `rate-limit`. It is a simple queue, and simple queues do not limit FastTracked connections.
Enabling FastTrack would silently uncap every guest — no error, no alert.

### §4.4 Per-device accounting

One hotspot user per **device MAC**, never one per stay.

- `shared-users=1` means one concurrent session per username. That is exactly right for a per-MAC
  user and exactly wrong for a per-stay user.
- v1 set `shared-users=max_devices` while also minting per-MAC users, which is self-contradictory:
  it allows N devices to share one identity, defeating the device cap the cap exists to enforce.

Device cap is therefore enforced in two places: APMan refuses to create more than `max_devices`
device users for a stay, and the router refuses a second session on the same username.

### §4.5 Revocation order

Revocation must be idempotent — running it twice must not error. Order matters, because several
steps depend on the previous one having completed.

1. **`/caps-man/access-list`** — remove the device's accept rule (TV/staff only). Blocks
   re-association first, so the device cannot reconnect while we are tearing down.
2. **`/ip/hotspot/ip-binding`** — remove the `bypassed` binding (TV/staff only).
3. **mangle + queue tree** — remove the mark and the queue (staff/TV only).
4. **`/ip/hotspot/active`** — remove the session by `mac-address`. This is the kick; the manual
   states *"Remove an entry to log the user out."*
5. **`/ip/hotspot/user`** — remove the user.
6. **Database** — mark the device or stay inactive.

Every step ignores "not found". A partial prior run must not block a retry.

### §4.6 Approving an already-connected device

Prefer `/ip/hotspot/host/make-binding` over delete-and-re-add. The command creates a binding for a
device that is currently in the host list, which is exactly the TV/staff approval case.
Citing: [HotSpot](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/).

Two device-list caveats that affect this screen:

- **Hosts disappear.** `idle-timeout` removes unauthenticated hosts; §3.1.11 raises it to 1 hour for
  this reason.
- **One MAC can hold two IPs.** `addresses-per-mac` defaults to **2**. When resolving a MAC to an IP
  from `/ip/hotspot/host`, expect two rows and pick deterministically — the most recent `uptime`.

---

## §5 Data model, connections, secrets, and migration

### §5.1 Timestamp convention

All timestamps are stored as **ISO-8601 UTC TEXT** in exactly this form:

```text
YYYY-MM-DDTHH:MM:SSZ
```

Fixed width makes lexicographic comparison equal chronological comparison, so `expires_at < ?` is
correct with no conversion. A `CHECK` validates the shape at write time, because SQLite's `TEXT`
affinity accepts any garbage otherwise.

**Do not use the stdlib `timestamp` converter.** It *"ignores UTC offsets in the database and always
returns a naive `datetime.datetime` object"* — which would silently reintroduce the local-time bug
this convention exists to prevent. Parse explicitly at the boundary; convert for display through
`zoneinfo`.
Citing: [`sqlite3` docs](https://docs.python.org/3.11/library/sqlite3.html).

The reusable check expression:

```sql
CHECK (ts GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z')
```

### §5.2 Schema

Nine tables. Every foreign key is real (enforced — see §5.3), every child key is indexed, and every
boolean is an `INTEGER` constrained to `(0,1)` because SQLite has no boolean type.

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE settings (
    key    TEXT PRIMARY KEY,
    value  TEXT NOT NULL
);

CREATE TABLE staff_admins (
    telegram_id  INTEGER PRIMARY KEY,
    name         TEXT NOT NULL,
    role         TEXT NOT NULL CHECK (role IN ('super_admin', 'reception')),
    added_at     TEXT NOT NULL
        CHECK (added_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z')
);

CREATE TABLE staff_wifi_devices (
    id                     INTEGER PRIMARY KEY,
    staff_name             TEXT NOT NULL,
    department             TEXT,
    mac                    TEXT NOT NULL,
    active                 INTEGER NOT NULL DEFAULT 1 CHECK (active IN (0, 1)),
    approved_by_telegram_id INTEGER REFERENCES staff_admins(telegram_id) ON DELETE SET NULL,
    approved_by_name       TEXT,
    added_at               TEXT NOT NULL
        CHECK (added_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z')
);

CREATE TABLE pairing_codes (
    code       TEXT PRIMARY KEY,
    purpose    TEXT NOT NULL CHECK (purpose IN ('staff', 'group')),
    role       TEXT CHECK (role IN ('super_admin', 'reception') OR role IS NULL),
    created_at TEXT NOT NULL
        CHECK (created_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z'),
    expires_at TEXT NOT NULL
        CHECK (expires_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z'),
    used_at    TEXT
);

CREATE TABLE rooms (
    id          INTEGER PRIMARY KEY,
    zone_name   TEXT NOT NULL,
    room_label  TEXT NOT NULL,
    sort_order  INTEGER NOT NULL DEFAULT 0,
    archived    INTEGER NOT NULL DEFAULT 0 CHECK (archived IN (0, 1)),
    created_at  TEXT NOT NULL
        CHECK (created_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z')
);

CREATE TABLE stays (
    id                    INTEGER PRIMARY KEY,
    room_id               INTEGER NOT NULL REFERENCES rooms(id) ON DELETE RESTRICT,
    room_label            TEXT NOT NULL,
    token                 TEXT NOT NULL UNIQUE,
    pin_code              TEXT NOT NULL,
    hotspot_username      TEXT NOT NULL UNIQUE,
    hotspot_password      TEXT NOT NULL,
    max_devices           INTEGER NOT NULL DEFAULT 2 CHECK (max_devices > 0),
    warned                INTEGER NOT NULL DEFAULT 0 CHECK (warned IN (0, 1)),
    active                INTEGER NOT NULL DEFAULT 1 CHECK (active IN (0, 1)),
    created_by_telegram_id INTEGER REFERENCES staff_admins(telegram_id) ON DELETE SET NULL,
    created_by_name       TEXT,
    created_at            TEXT NOT NULL
        CHECK (created_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z'),
    expires_at            TEXT NOT NULL
        CHECK (expires_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z')
);

CREATE TABLE devices (
    id            INTEGER PRIMARY KEY,
    stay_id       INTEGER NOT NULL REFERENCES stays(id) ON DELETE CASCADE,
    mac           TEXT NOT NULL,
    device_label  TEXT,
    ip            TEXT,
    active        INTEGER NOT NULL DEFAULT 1 CHECK (active IN (0, 1)),
    connected_at  TEXT NOT NULL
        CHECK (connected_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z'),
    last_seen     TEXT
);

CREATE TABLE tv_devices (
    id        INTEGER PRIMARY KEY,
    room_id   INTEGER REFERENCES rooms(id) ON DELETE RESTRICT,
    mac       TEXT NOT NULL UNIQUE,
    label     TEXT,
    active    INTEGER NOT NULL DEFAULT 1 CHECK (active IN (0, 1)),
    added_at  TEXT NOT NULL
        CHECK (added_at GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z')
);

CREATE TABLE audit_logs (
    id                 INTEGER PRIMARY KEY,
    timestamp          TEXT NOT NULL
        CHECK (timestamp GLOB '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z'),
    actor_telegram_id  INTEGER REFERENCES staff_admins(telegram_id) ON DELETE SET NULL,
    actor_name         TEXT,
    action             TEXT NOT NULL,
    details            TEXT
);
```

Indexes and uniqueness — these are not optional, and SQLite creates none of them for you:

```sql
CREATE UNIQUE INDEX ux_devices_stay_mac      ON devices(stay_id, mac);
CREATE INDEX        ix_devices_mac           ON devices(mac);
CREATE INDEX        ix_devices_stay          ON devices(stay_id);
CREATE INDEX        ix_stays_room            ON stays(room_id);
CREATE INDEX        ix_stays_active_expiry   ON stays(active, expires_at);
CREATE INDEX        ix_stays_created_by      ON stays(created_by_telegram_id);
CREATE UNIQUE INDEX ux_stays_active_pin      ON stays(pin_code) WHERE active = 1;
CREATE UNIQUE INDEX ux_rooms_label_live      ON rooms(lower(trim(room_label))) WHERE archived = 0;
CREATE UNIQUE INDEX ux_staff_mac_live        ON staff_wifi_devices(mac) WHERE active = 1;
CREATE INDEX        ix_staff_approved_by    ON staff_wifi_devices(approved_by_telegram_id);
CREATE INDEX        ix_tv_room               ON tv_devices(room_id);
CREATE INDEX        ix_audit_timestamp       ON audit_logs(timestamp);
CREATE INDEX        ix_audit_actor           ON audit_logs(actor_telegram_id);
```

**Every FK child column is indexed — all six of them.** SQLite does not create these for you, and
the omission is invisible until a parent row is deleted and the whole child table is linear-scanned
on a 600 MHz router-adjacent PC. The `approver`/`creator`/`actor` indexes also serve the audit
queries, which read by actor as often as by time.

Why each of the unusual ones exists:

- **`ux_devices_stay_mac`** — without it one device counts twice against `max_devices`. v1 lacked it.
- **`ux_stays_active_pin`** — a partial unique index, so two *concurrently active* stays cannot share
  a PIN, while an expired stay's PIN may be reused. v1 had no constraint at all.
- **`ux_rooms_label_live`** — the duplicate-label guard from §7.2, case- and whitespace-insensitive,
  scoped to non-archived rooms so an archived room does not block a reused name.
- **`ux_staff_mac_live`** — a replaced phone can be re-enrolled after the old row is deactivated.
  v1's plain `UNIQUE` made re-enrolment impossible without deleting history.
- **`ix_stays_active_expiry`** — the 60-second expiry sweep scans this constantly.

### §5.3 v1 schema defects and their fixes

This is the audit trail. Each row was a real defect in v1.

| # | Defect | Fix |
|---|---|---|
| 1 | **Foreign keys declared but never enforced.** `PRAGMA foreign_keys` is OFF by default, per connection, and v1 never set it. Every FK was decorative. | Enforce in the connection factory (§5.4); test asserts it returns 1. |
| 2 | **No index on child keys.** SQLite does not auto-index FKs, so every parent delete linear-scanned. | Explicit `CREATE INDEX` on `devices.stay_id`, `stays.room_id`. |
| 3 | **No `UNIQUE(stay_id, mac)`** — one device could be counted twice against `max_devices`. | `ux_devices_stay_mac`. |
| 4 | **`pin_code` could collide** across two concurrently active stays. | `ux_stays_active_pin` (partial). |
| 5 | **`stays.room_label` duplicated `rooms.room_label`** with no stated semantics. | Documented as a **snapshot** taken at check-in (§7.2). Never joined for display. |
| 6 | **`TEXT` timestamps accepted any garbage.** | ISO-8601 UTC + `GLOB` check on every timestamp column. |
| 7 | **`active INTEGER DEFAULT 1`** with no constraint. | `CHECK (active IN (0,1))` everywhere. |
| 8 | **`shared-users` contradicted the per-MAC model.** | `shared-users=1` (§4.4). |
| 9 | **No `tv_devices` table** despite TVs being a first-class entity in the UI. | Added, FK to `rooms`. |
| 10 | **No retention policy** — `audit_logs` grew unbounded. | Retention job on the same schedule as expiry (§5.6). |
| 11 | **`settings` was untyped** — any key, any value. | Typed accessors with defaults; key set documented in §5.7. |
| 12 | **`staff_wifi_devices.mac` was globally UNIQUE**, blocking re-enrolment of a replacement phone. | Partial unique index on `active = 1`. |
| 13 | **`pairing_codes` had no single-use marker.** | `used_at` column; redemption requires it to be NULL and sets it atomically. |
| 14 | **`audit_logs` and `created_by` were free text**, so a name change silently rewrote history. | `telegram_id` FK **plus** a denormalised name snapshot, so history stays readable after a rename. |

### §5.4 Connection bootstrap and topology

**One factory. Every connection goes through it.** Pragmas are per-connection in SQLite, so a
connection that skips the factory silently loses FK enforcement.

```python
MIN_SQLITE = (3, 51, 3)  # first release with the WAL-reset bug fix

def _configure(con: sqlite3.Connection, *, read_only: bool) -> sqlite3.Connection:
    con.execute("PRAGMA busy_timeout = 5000")
    if read_only:
        con.execute("PRAGMA query_only = ON")      # readers cannot escalate
    else:
        con.execute("PRAGMA foreign_keys = ON")    # must be outside a transaction
        con.execute("PRAGMA journal_mode = WAL")
        con.execute("PRAGMA synchronous = NORMAL")
    return con
```

**Topology: one dedicated writer, plus short-lived per-call readers.**

| Role | Lifetime | Why |
|---|---|---|
| Writer | One, owned by a single task | Serialises writes explicitly; avoids the multi-writer pattern the WAL-reset bug targeted |
| Readers | Short-lived, per call, read-only | Sidesteps `check_same_thread`; `query_only` makes the split enforceable rather than advisory |

Three failure modes this addresses, all documented on `sqlite.org`:

- **`check_same_thread=True` by default.** `asyncio.to_thread` moves work between threads, so a
  shared `Connection` raises. Per-call readers avoid it; the writer is pinned to one task.
- **The WAL-reset bug** affected SQLite ≤ 3.51.2 and needs two connections writing or checkpointing
  simultaneously. Assert the runtime version at startup and log it — `sqlite3.sqlite_version` is
  *not* pinned by `pyproject.toml`, it is whatever CPython was built against.
- **`WAL` and `-shm` are part of the database.** Copying only `apman.db` can lose committed
  transactions or corrupt the file. See §5.5.

`busy_timeout` is set explicitly because the default connect timeout is 5 s and concurrent job +
request writes would otherwise raise `database is locked`.

`synchronous=NORMAL` with WAL is chosen deliberately (D23): it is corruption-safe but **not durable**
across power loss. For a front-desk PC that is the right trade, and it is stated rather than assumed.

### §5.5 Backups

**Use the SQLite backup API. Never copy the file.**

```python
with sqlite3.connect(db_path) as src, sqlite3.connect(dest_path) as dst:
    src.backup(dst)
```

A `.db` copied without its `-wal` silently loses committed transactions — a data-loss bug, not a
style choice (D22). The backup API produces a consistent snapshot while the database is in use.

### §5.6 Retention

One recurring job owns both expiry and purge, so there is a single clock:

| Table | Retention | Rationale |
|---|---|---|
| `audit_logs` | 365 days | One hotel year of accountability |
| `pairing_codes` | 7 days after `expires_at` | They are short-lived by design |
| `stays` | 400 days after `expires_at` | Kept past audit retention for reconciliation |
| `devices` | cascades with `stays` | No independent value |
| `rooms` | never purged; `archived` instead | FK integrity and history |

Purge runs in the same 60-second sweep as expiry (§6.4), guarded so it executes at most once per
hour.

### §5.7 Secrets

**Machine-scope DPAPI.** Secrets are wrapped with `win32crypt.CryptProtectData` using
`CRYPTPROTECT_LOCAL_MACHINE`, and the blob is stored in `config.json` under
`C:\ProgramData\APMan\`.

| Decision | Consequence |
|---|---|
| Machine scope, not user scope | Works unattended at boot under a service account (D24 rationale in §12). User-scope DPAPI needs the user profile loaded, which a boot-time task may not have. |
| Encrypted at rest | A copied `config.json` is useless on another machine. |
| **Any local administrator can decrypt it** | This is the honest limit of machine-scope DPAPI. There is no unattended-secret scheme that resists local admin. State it in §9 rather than implying otherwise. |

Layered controls:

1. Dedicated local service account owns `C:\ProgramData\APMan\`.
2. Explicit ACLs: the service account Full, `Administrators` Full, `Users` none. Not inherited
   defaults.
3. **Log redaction is mandatory** — a filter drops any value whose key matches
   `token|password|passphrase|secret|pin`. A secret in a log file defeats the encryption.
4. The database itself holds no long-lived secrets. `hotspot_password` per stay is stored because the
   router needs it for login; it is scoped to one stay and dies with it.

### §5.8 Migration from v1

v1 databases exist in the field. The migration must not disconnect a live guest.

```text
user_version 0 -> 1
```

Steps, in order, inside one transaction:

1. **`PRAGMA foreign_key_check` BEFORE anything else.** v1 never enabled FKs, so orphan rows may
   already exist. Record them; do not fail on them.
2. Add `rooms.archived INTEGER NOT NULL DEFAULT 0`.
3. Add `stays.hotspot_username` and `stays.hotspot_password`.
4. **Backfill** from the existing `safe_user` values so every live session keeps working:
   `hotspot_username = <the name already on the router>`. Derive `hotspot_password` the same way.
5. Reconcile orphans recorded in step 1 — reassign to a real parent where possible, otherwise mark
   inactive. Never delete silently.
6. Create the new indexes and the `tv_devices` table.
7. **`PRAGMA foreign_key_check` AFTER.** Must return no rows, or the transaction rolls back.
8. Set `user_version = 1`.

The v1→v2 credential rename is the risky part: any path that recomputes `safe_user` from a room label
must be deleted, not renamed. See D19 and the §12 verification gate that greps for `safe_user`.

### §5.9 Settings keys

`settings` is a key/value store but **not** an untyped one. The full key set, with types and
defaults:

| Key | Type | Default |
|---|---|---|
| `hotel_name` | str | `"My Hotel"` |
| `setup_complete` | bool | `0` |
| `site_country` | str | required, no default |
| `guest_ssid` | str | `"APMan-Guest"` |
| `staff_ssid` | str | `"APMan-Staff"` |
| `tv_ssid` | str | `"APMan-TV"` |
| `default_devices` | int | `2` |
| `guest_rate_limit` | str | `"2M/5M"` |
| `staff_rate_limit` | str | `"2M/4M"` |
| `warn_minutes` | int | `30` |
| `alert_group_id` | int \| null | `null` |
| `alert_group_title` | str \| null | `null` |
| `github_repo` | str \| null | `null` |
| `auto_update_hour` | int | `3` |
| `hotspot_manifest_hash` | str \| null | `null` |
| `hotspot_file_hashes` | json \| null | `null` |
| `hotspot_directory_active` | str \| null | `null` |
| `last_pushed_version` | str \| null | `null` |

`hotspot_file_hashes` is the cache the §8.1 diff reads. `last_pushed_version` is **metadata for
display only** — it never gates a push (D33).

---

## §6 HTTP contract

The portal binds to `192.168.88.10:5000` and is reachable pre-authentication through the walled
garden (§3.1.11). It is the only thing a guest can reach before login.

### §6.1 Routes

| Method | Path | Request | Response | Errors |
|---|---|---|---|---|
| `GET` | `/portal` | — | 200 HTML, the PIN page | — |
| `POST` | `/claim-pin` | form: `pin` (6 digits) | 303 → `/portal?ok=1` on success | 400 malformed, 403 wrong PIN, 409 no active stay, 429 locked out |
| `GET` | `/claim/{token}` | path: stay token | 303 → `/portal?ok=1` | 404 unknown token, 410 expired |
| `POST` | `/claim-scan` | multipart: `image` | 303 → `/portal?ok=1` | 400 undecodable, 404 no QR, 413 too large |
| `GET` | `/healthz` | — | 200 JSON (see §10.3) | 503 degraded |
| `GET` | `/hs/{filename}` | path: allowlisted name | 200 static asset | 404 not in allowlist |

`/hs/{filename}` exists **only** to feed the `/tool/fetch` fallback documented in §8.1. It serves
exactly the six hotspot files and nothing else — an allowlist, not a directory traversal surface.

### §6.2 MAC resolution is server-side, always

The client MAC is resolved from `request.client.host` via `/ip/hotspot/host`. It is **never** taken
from a query parameter.

Any `mac` or `ip` query parameter is **advisory only** — used for logging and for a better error
message, never for authorisation. A guest who supplies someone else's MAC must not gain that
person's session.

Two router-side caveats this must handle:

- `addresses-per-mac` defaults to **2**, so one MAC can appear twice. Resolve deterministically —
  most recent `uptime`.
- The host entry can be gone if `idle-timeout` elapsed. Return a clear "reconnect to Wi-Fi" message
  rather than a generic failure.

### §6.3 Abuse controls

| Control | Limit | Scope |
|---|---|---|
| PIN attempts | 5 per stay per 15 min | Then 15 min lockout |
| PIN attempts | 20 per source IP per hour | Catches enumeration across stays |
| `/claim/{token}` | 30 requests per IP per hour | Token guessing |
| `/claim-scan` | 10 requests per IP per hour | Upload cost |
| Request body | 8 MiB max | Bounds an image upload |

Lockouts are recorded in `audit_logs` so reception can see them. A 6-digit PIN with 5 attempts per
15 minutes is not practically enumerable; the IP limit exists because the walled garden makes the
portal reachable from any associated device.

### §6.4 The expiry and retention sweep

One `job_queue.run_repeating(..., interval=60)` job owns three things:

1. **Expire stays** where `expires_at <= now() AND active = 1`. For each: revoke per §4.5, mark
   inactive, notify the front-desk group.
2. **Warn** stays crossing `warn_minutes` where `warned = 0`. Set `warned = 1` so it is sent once.
3. **Purge** per §5.6, at most hourly.

The sweep derives its work from SQLite, never from in-memory timers. PTB `JobQueue` jobs are not
persisted, so an OTA restart would otherwise drop every pending warning (D11 in v1's log, retained).

---

## §7 Telegram UX and the guest portal page

### §7.1 Runtime model

FastAPI and python-telegram-bot share **one asyncio event loop**.

- Uvicorn owns the loop. `lifespan` starts and stops the PTB application.
- **`run_polling()` must not be used** — it installs signal handlers and blocks. Instead call what it
  wraps: `initialize()` → `start()` → `updater.start_polling()`, and on shutdown `updater.stop()` →
  `stop()` → `shutdown()`.
- Every RouterOS call and every SQLite call goes through `await asyncio.to_thread(...)`. Both are
  blocking; a 5 s router timeout must not stall Telegram updates or the portal.
- The tray owns the main thread (pystray and tkinter need the Windows message pump), so Uvicorn runs
  in a worker thread and *that* thread creates the loop.
- Shutdown: keep the `uvicorn.Server` instance plus a `threading.Event`. The tray sets it; the worker
  calls `await server.shutdown()`.

### §7.2 Room and zone lifecycle

Rooms are **inventory**, not operations. They are created once and rarely changed — but when they
change, they must not disturb live guests.

#### Where each action lives

| Action | Location | Why |
|---|---|---|
| **➕ Add Room** | **Zone/Room Grid**, beside `⬅️ Wings/Floors` | The failure being fixed is "I'm checking in a guest and their room isn't in the grid." Put the affordance where that happens, with the zone already selected. |
| **➕ Add Zone** | Zone selector | Needed once, when a wing is added |
| **Rename / reorder / archive** | Rooms & Zones editor, promoted out of "System" | Bulk and occasionally destructive; deserves its own screen |
| **Assign TV MAC** | Stay screen or TV screen | Per-device, not per-entity |
| **Bulk create** | Onboarding wizard | Unchanged in intent from v1 |

#### Identity versus label — the prerequisite for safe rename

Rename is **supported and encouraged**; typos happen. But it requires the model to be split, and in
v1 it was not.

| Field | Role | Editable |
|---|---|---|
| `rooms.id` | Permanent identity; every FK points here | Never |
| `rooms.room_label` | Display text only | **Yes, freely** |
| `rooms.sort_order` | Grid ordering | Yes |
| `rooms.archived` | Soft-remove flag | Toggle |
| `stays.hotspot_username` | RouterOS credential, minted once per stay | **No** |
| `stays.hotspot_password` | RouterOS credential, minted once per stay | **No** |
| `stays.room_label` | Snapshot taken at check-in | **No** |

**Why this matters.** In v1, `room_label` seeded the RouterOS credential: a helper derived
`safe_user` from the label (`Royal Suite` → `royal_suite_EEFF`) and used it as **both the username
and the password**. But `room_label` was also the display string. So renaming a room at 22:00 to fix
a typo would change a live guest's username and password, and disconnect them. Splitting identity
from label makes rename a pure display change with **zero RouterOS contact** (D19).

#### Rules

- **Add Room is DB-only — zero RouterOS calls.** State this in the UI copy: it is safe to do
  mid-check-in because nothing on the router changes.
- **Pre-fill the current zone**, and auto-suggest the next sequential number so numeric rooms stay
  two taps.
- **Archive, never hard-delete** (D18). Blocked while an active stay exists ("check out first").
  Archived rooms keep `stays` FK integrity and audit history, and are restorable.
- **Rename is display-only** and is explicitly **allowed while a stay is active** — that is the
  entire point. It must not touch `stays.hotspot_username`, `stays.hotspot_password`,
  `stays.room_label`, or any RouterOS object.
- **Archived rooms are excluded** from the grid and from the add-room sequence, but still resolve for
  historical stay lookups. Provide a "Show archived" toggle in the editor.
- **Duplicate-label guard** on add *and* rename: case-insensitive, whitespace-normalised, checked
  against non-archived rooms only (`ux_rooms_label_live`).
- **Pagination must clamp**: `page = clamp(page, 1, max(1, ceil(n / PAGE)))`. Archiving the last room
  on a page must step back one, not strand the user on an empty page.
- **Adding and renaming are `ConversationHandler`s** — they carry typing state across messages, so
  they inherit the wizard's callback-data and restart-persistence concerns.
- **Cap enforcement** ties to §1.4. At the cap, refuse with a clear message rather than silently
  truncating the grid.

#### Credential minting

Minted **once, at stay creation**, never from the label:

- `hotspot_username` = `s` + zero-padded `stays.id` (e.g. `s0431`) — unique by construction,
  collision-free, and never recomputed.
- `hotspot_password` = 16 random characters from `secrets.choice`, stored only in the stay row.
- `pin_code` = 6 digits from `secrets.randbelow`, constrained unique among active stays by
  `ux_stays_active_pin`.

v1's unexplained `_EEFF` suffix is replaced: `Garden View` and `Garden-View` sanitise identically, so
any label-derived scheme needs a disambiguator. Deriving from `id` removes the problem entirely.

### §7.3 Operational screens

Button grids are fixed-width and emoji-free inside borders, so they render identically in every
Telegram client.

#### Dashboard

```text
APMan - GRAND ROYAL HOTEL
====================================
Active rooms      14 / 30
Guests online     22
Expiring < 30m     2
Smart TVs online  28
Staff Wi-Fi        6 active
Front-desk group  linked
Router            healthy (CPU 12%)
Version           2.0.0

[ Check-in Room  ] [ Active Rooms  ]
[ Quick Extend   ] [ Smart TVs     ]
[ Staff Wi-Fi    ] [ Print QRs     ]
[ Bot Admins     ] [ System        ]
```

#### Zone / room grid — with Add Room

```text
VIP SUITES - tap a vacant room
+---------------------+---------------------+
| Royal Suite         | Presidential        |
+---------------------+---------------------+
| Honeymoon Villa     | Ambassador          |
+---------------------+---------------------+
| < Wings / Floors    | + Add Room          |
+---------------------+---------------------+
```

Status is conveyed by a leading marker in the button **text**, not by colour alone:
`·` vacant, `>` active, `!` expiring soon. A room's button opens Stay Management if occupied.

#### Stay Management

Named **Stay Management**, not "Room Management". The room is an attribute of the stay; the actions
here are about the guest's session.

```text
ROYAL SUITE - ACTIVE STAY
====================================
Status      Active
Checkout    Sat 29 Nov 2026, 12:00
Devices     1 / 2 connected
  - Device 1, joined 14:15
Backup PIN  482 910

[ +1 Day ] [ +2 Days ] [ +3 Hours ]
[ +1 Device        ] [ Re-send QR ]
[ Check out & kick ] [ Back       ]
```

"+1 Device" raises `max_devices` and is audited. "Check out & kick" is a two-step confirm and runs
the §4.5 revocation order.

#### Staff Wi-Fi

```text
STAFF WI-FI - 6 approved, cap 2M/4M
====================================
> Chinedu (Front Desk)   active
> Amina (Manager)        active
· Tunde (Former Staff)   revoked

[ + Approve Staff Phone ]
[ Pause All Staff ] [ Revoke a Staff ]
[ Home ]
```

Approval uses the connected-device list from `/ip/hotspot/host`, so the operator taps a device
rather than typing a MAC. See §4.6 for the host-list caveats.

#### Bot admins and group

```text
BOT ADMINS AND FRONT-DESK GROUP
====================================
Group        Grand Royal Front Desk (linked)
Operators    Owner (super admin)
             Front Desk 1 (reception)
             Front Desk 2 (reception)

[ Link / Change Front-Desk Group ]
[ Invite Reception ] [ Remove Operator ]
[ Home ]
```

#### Rooms and Zones editor

```text
ROOMS AND ZONES
====================================
Zone: VIP Suites (4 rooms, 0 archived)

[ + Add Room ] [ + Add Zone ]
[ Rename     ] [ Reorder    ]
[ Archive    ] [ Show archived: off ]
[ Home ]
```

#### System and updates

```text
SYSTEM AND UPDATES
====================================
Version            2.0.0
Latest on GitHub   2.1.0 (update available)
Auto-update        03:00 OFF
Guest speed cap    2M / 5M
Staff speed cap    2M / 4M
Default devices    2
Hotspot pages      v2.0.0, current

[ Install Update ]
[ Auto-Update: OFF ] [ Edit Rooms/Zones ]
[ Speed & Limits   ] [ Re-push pages     ]
[ Home ]
```

"Re-push pages" is the manual escape hatch from §8.1. "Hotspot pages" shows the last-pushed
manifest hash state, so an operator can see at a glance whether the router matches the app.

### §7.4 Onboarding wizard

A single `ConversationHandler` backed by `PicklePersistence`, so an OTA restart mid-wizard resumes
where it left off.

1. **Claim ownership** — first `/start` becomes `super_admin`.
2. **Hotel identity** — name, country (required: it feeds `site_country` and CAPsMAN `country`).
3. **Router verification** — test the API, CAPsMAN, hotspot, and walled garden. Offer
   "auto-configure missing rules".
4. **Zones and rooms** — 1-tap numeric ranges (`101-110`), plus comma-separated named rooms.
5. **Default policies** — device cap, guest rate limit, staff rate limit.
6. **Push hotspot pages** — run §8.1 and report the result. **A failed push is a blocking error**,
   not a warning: without the pages the guest flow does not exist.
7. **Pair the team** — Staff/TV join QR (internal only, §7.5), front-desk group link, reception
   invite.

Step 6 is new relative to v1 and cannot be skipped.

### §7.5 QR codes — what each one is for

There is **no guest-facing join QR**, because the guest SSID is open (§3.1.8). A `WIFI:` QR survives
only for Staff and TV onboarding, where those networks are PSK-protected and the credential must be
handed to a known device.

| Code | Payload | Audience | Lifetime |
|---|---|---|---|
| Staff/TV join | `WIFI:T:WPA;S:APMan-Staff;P:<psk>;H:false;;` | Staff/TV enrolment only | Until the PSK rotates |
| Stay activation | `http://192.168.88.10:5000/claim/<token>` | One stay | Dies with the stay |

Verified constraint: the `WIFI:` payload configures a network and nothing else — there is no standard
combined WIFI+URL code, so one QR can never both join and activate.
Citing: [ZXing barcode contents](https://github.com/zxing/zxing/wiki/Barcode-Contents).

The Staff/TV QR is **never** presented as a guest credential, never printed as wall signage, and
never described as granting access.

**Callback data.** `callback_data` is capped at **64 bytes**, which long room labels can approach.
Use `CallbackDataCache` (`python-telegram-bot[callback-data]`) so the payload lives server-side and
the button carries a short token. The verified mechanics: build the app with
`.arbitrary_callback_data(True)`, handle `InvalidCallbackData` for stale buttons, and call
`context.drop_callback_data(query)` once a message is replaced.
Citing: `examples/arbitrarycallbackdatabot.py` (§12).

### §7.6 The portal page (guest-facing)

Two controls. Nothing else.

1. **A 6-digit PIN field** — always visible. `inputmode="numeric"`,
   `autocomplete="one-time-code"`, a real `<label>`, and `aria-live="polite"` for errors.
2. **A 📷 Scan button** — **mobile only**, hidden on desktop via
   `@media (hover: none) and (pointer: coarse)`.

```html
<form method="post" action="/claim-pin">
  <label for="pin">Enter the 6-digit code from your room card</label>
  <input id="pin" name="pin" inputmode="numeric" autocomplete="one-time-code"
         pattern="[0-9]{6}" maxlength="6" required>
  <button type="submit">Connect</button>
</form>

<input type="file" accept="image/*" capture="environment" hidden id="qr-input">
<label for="qr-input" class="scan">Scan QR code</label>
```

Why the scan control is hidden on desktop: `capture` is a mobile-only attribute, so on a desktop
browser it silently degrades to a file picker — a button that does nothing useful. The PIN is the
desktop path (D34).

Both paths resolve server-side. Neither requires HTTPS. Neither asks the guest to type a Wi-Fi
password, because there isn't one.

### §7.7 UI design specification

Prescriptive, so it can be tested rather than debated. Applies to the hotspot pages and the portal.

**Layout**

- Mobile-first: base layout designed at 360 px, fluid to ultrawide.
- Test matrix: 360×640, 390×844, 768×1024, 1280×800, 1920×1080, **and landscape phone 844×390** —
  the case most likely to break with a vertically centred card.
- Single centred card, `max-width: 28rem`, `border-radius: 1.25rem`, generous internal padding.
- On short landscape viewports the **card scrolls; it does not clip**, and the primary action stays
  reachable without scrolling.

**Visual**

- Calm, two-stop, low-saturation gradient (cool blue → warm sand). Do **not** use
  `background-attachment: fixed` — it causes repaint jank on mobile. Use a fixed pseudo-element
  layer instead.
- Dark variant via `prefers-color-scheme`.
- Rounded corners throughout; soft shadows, no hard borders.

**Motion**

- Card fade-and-rise on load, 150–250 ms, `ease-out`.
- Button press scale; focus-ring transition; a subtle success checkmark on claim.
- `transform` and `opacity` only — no layout-triggering properties, no `will-change`.
- **Hard cap: nothing over 300 ms, nothing looping, nothing that delays input.**
- Honour `prefers-reduced-motion: reduce` by disabling all of the above.

**Accessibility — non-negotiable on a page every guest must use**

- Contrast ≥ 4.5:1 body text, ≥ 3:1 large text and focus indicators.
- Visible focus states; fully keyboard operable.
- Errors announced via `aria-live="polite"` and never conveyed by colour alone.
- Touch targets ≥ 44×44 px.

**Constraints**

- **Zero external requests.** No fonts, no CDN, no analytics, no icon packs. Inline SVG only. The
  guest is offline when the hotspot page renders; any external request hangs until timeout.
- Every file ≤ **61439 bytes** (`/file` cap, §8.1). Aim for ≤ 40 KiB total for the page set.
- Renders within one second on a mid-range phone over 802.11n.
- Copy: one primary action per screen, plain language, hotel name from settings, never hard-coded.
  Say "Enter the 6-digit code from your room card", not "authenticate your session".

---

## §8 Packaging, build, distribution, and the hotspot asset pipeline

### §8.1 Hotspot assets — bundle, ship, push

One pipeline, specified end to end. Every link matters: a failure here means every guest sees a
broken login page.

| Stage | Where | Detail |
|---|---|---|
| **1. Author** | `assets/hotspot/` in the repo | Six files, each ≤ **61439 bytes**: `login.html`, `alogin.html`, `status.html`, `logout.html`, `error.html`, `errors.txt`. Each is one self-contained document — inline `<style>`, inline `<script>`, system fonts, inline SVG, **no external requests**. |
| **2. Build** | CI + PyInstaller | Minify per file, assert the size cap, bundle with `--add-data "assets/hotspot;assets/hotspot"`. Emit `manifest.json` mapping filename → sha256 → size. |
| **3. Verify** | CI gate | Each file parses as HTML; zero `http://`/`https://` in `src=`, `href=`, or `url()`; every file ≤ cap; manifest hashes match the artifacts. A failure here blocks the release. |
| **4. Ship** | `APMan-Setup.exe` | Assets and manifest travel inside the exe. Nothing is fetched at install time. |
| **5. Diff** | **Every startup**, over the RouterOS API | Three-way compare: bundled `manifest.json` ↔ cached hashes in `settings` ↔ live `/file/print` sizes. All agree → skip, **zero writes**. Any drift → push only the differing files. |
| **6. Push** | Same run | For each changed file: `/file/add name=flash/hs-apman-new/<file> contents=<contents>`. |
| **7. Verify** | After push | `/file/print where name~"hs-apman-new"` — assert every file exists at the manifest's size. Any mismatch **aborts before activation**. |
| **8. Activate** | Only after a clean verify | `/ip/hotspot/profile set hsprof1 html-directory-override=flash/hs-apman-new`. Record per-file hashes and the manifest hash in `settings`. **Re-assert this even when files are unchanged** — a reset clears the profile setting too. |
| **9. Roll back** | On any failure | `/ip/hotspot/reset-html hotspot1` restores MikroTik's defaults. Exposed as a tray item, a bot screen action (§7.3), and a runbook entry (§10.4). |

#### Three rules that make this safe

1. **Hash decides; version only records.** A version answers *"has the app changed?"*. A hash answers
   *"does the router hold these exact bytes?"* Only the second is a correctness question. The app
   version is stored in `settings.last_pushed_version` for logging, the tray, and the diagnostics
   bundle — and it **must never short-circuit the hash check**.

2. **Never push in place.** Write to a staging directory, verify every file, then flip
   `html-directory-override`. A partial write into the live directory leaves every guest device with
   a broken login page and no error anywhere.

3. **Verify state, not just files.** Confirm `html-directory-override` still points at the custom
   set. A working hash match can coexist with MikroTik's stock pages being served.

#### Why not version-gate

The version can stay identical while the router's files are wrong, in at least four ways:

| Case | What happens | Version check? |
|---|---|---|
| Factory reset or `/ip/hotspot/reset-html` | `flash/` wiped, stock pages served | Misses it |
| Interrupted push / power loss | Truncated or zero-length files (RouterOS's write-back cache makes this reachable) | Misses it |
| File deleted by hand in WinBox | File gone, override still set | Misses it |
| Developer edits `login.html`, forgets the bump | New asset never pushed | Misses it |

All four are **silent**. Hashing costs one `/file/print` per startup — milliseconds — against a
defect measured in lost guest access.

#### The 61439-byte cap

`/file`'s `contents` argument is limited to just under 60 KiB per call; larger content fails and reads
back empty. That is why the page set is **six files rather than one document** (D31). Chunked
appends via `/file/read` would work but add failure modes for no benefit at this size.
Citing: [`/file`](https://manual.mikrotik.com/docs/cli-reference/file/).

#### Placement

If the file list contains a `flash/` directory, the pages **must** live inside it. Everything outside
`flash` is a RAM disk and is lost on reboot.
Citing: [Files](https://manual.mikrotik.com/docs/system-information-and-utilities/files/).

#### Fallback

Because APMan serves the same assets at `/hs/{file}` (§6.1), a router can pull them directly:

```routeros
/tool/fetch url=http://192.168.88.10:5000/hs/login.html dst-path=flash/hs-apman/login.html
```

This is a **documented fallback only** — for debugging, or for a router whose API user lacks write
policy. The primary path is the API push above.

### §8.2 Project layout and dependencies

`pyproject.toml` carries everything; there is **no `requirements.txt`** (D7).

```toml
[project]
name = "apman"
version = "2.0.0"
requires-python = ">=3.11"
dependencies = [
  "fastapi==0.165.0",
  "uvicorn[standard]==0.54.0",
  "python-telegram-bot[job-queue,callback-data]==22.8",
  "python-multipart>=0.0.18",
  "jinja2>=3.1.5",
  "RouterOS-api==0.21.0",
  "qrcode[pil]>=8.0",
  "pystray>=0.19",
  "pillow>=11.0",
  "pywin32>=308; sys_platform == 'win32'",
]

[dependency-groups]
dev = ["pytest>=8.3", "ruff>=0.8", "pyinstaller>=6.11"]

[tool.uv]
required-version = ">=0.5"

[tool.ruff]
line-length = 100
target-version = "py311"

[tool.pytest.ini_options]
testpaths = ["tests"]
```

`.python-version` contains `3.11`.

Why each pin matters:

- **Python 3.11 floor** comes from FastAPI 0.165 (`Requires-Python >=3.11`), not from PTB, which
  alone allows 3.10.
- **`RouterOS-api` is MIT** — safe to ship inside a proprietary exe. `librouteros` is
  **GPL-2.0-or-later** and would contaminate the binary, so it is rejected on licensing grounds
  (D10).
- **`[job-queue]`** pulls `apscheduler>=3.10.4,<3.12.0`. Do not add APScheduler 4.x; it conflicts with
  PTB's pin.
- **`[callback-data]`** pulls `cachetools>=7.0.0,<8.0.0`, required by `CallbackDataCache` (§7.5).
- **`python-multipart`** is required for the `/claim-pin` form POST and the `/claim-scan` upload.
- **`uvicorn[standard]`** brings `httptools`, `watchfiles`, `websockets`; its `uvloop` dependency is
  platform-marked off Windows, so it is skipped rather than failing.
- **PTB is LGPL-3.0** — dynamic linking in a bundled exe is fine; do not vendor its source.

Install and run exclusively through `uv`:

```shell
uv sync --locked --all-extras --dev
uv run apman
```

### §8.3 Repository layout

```text
apman/
  assets/hotspot/          # 6 self-contained pages + manifest.json (bundled into the exe)
  main.py                  # entrypoint: tray on the main thread, uvicorn in a worker thread
  app.py                   # FastAPI instance + lifespan owning the PTB application
  db.py                    # connection factory, migrations, CRUD helpers
  mikrotik.py              # RouterOSClient protocol + real client (blocking, wrapped in to_thread)
  hotspot_assets.py        # §8.1 diff/push/verify/activate/rollback
  portal.py                # FastAPI routes
  bot_handlers.py          # PTB handlers: wizard, grids, stay/TV/staff/group management
  jobs.py                  # expiry sweep, warnings, retention, health, update check
  tray_ui.py               # pystray icon + tkinter settings dialog
  updater.py               # OTA download, verify, stage, swap
  templates/               # Jinja2 portal templates
  tests/
```

### §8.4 CI

```yaml
name: build
on:
  push:
    tags: ["v*"]

jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v10.4.0
        with:
          enable-cache: true
      - run: uv python install 3.11
      - run: uv sync --locked --all-extras --dev
      - run: uv run ruff check .
      - run: uv run pytest --cov=apman --cov-fail-under=80
      - run: uv run python -m tools.verify_hotspot_assets
      - run: uv run pyinstaller apman.spec --noconfirm
      - uses: softprops/action-gh-release@v2
        with:
          files: |
            dist/APMan.exe
            dist/version.json
```

`astral-sh/setup-uv` is pinned to the **full tag `v10.4.0`**. The action no longer publishes moving
major tags, so `@v8`-style references fail to resolve (D8).

### §8.5 Windows packaging and auto-start

- `APMan.exe` is a PyInstaller build with `--add-data "assets/hotspot;assets/hotspot"`.
  If a hidden import is missed, add `--collect-all <package>` for that package rather than switching
  to one-file mode.
- `APMan-Setup.exe` is Inno Setup, code-signed.
- **Auto-start:** a Task Scheduler job, trigger "at startup", running as the dedicated local service
  account, with restart-on-failure (3 attempts, 1 minute apart). A boot-time task is what makes
  machine-scope DPAPI necessary (§5.7) — user-scope DPAPI can fail to decrypt before the profile is
  loaded.
- **Watchdog:** a supervisor task re-launches the exe if it exits unexpectedly and logs the exit
  code. v1 had no watchdog; a crashed tray app meant silently no expiry enforcement.

### §8.6 OTA updates

```text
%ProgramData%\APMan\updates\   staging, ACL-restricted
%ProgramData%\APMan\backups\   pre-update DB snapshot (via the backup API)
```

1. Poll GitHub Releases every 6 hours (5 s timeout, fail silently when offline).
2. Download `APMan.exe` and `version.json` into the staging directory.
3. Verify: sha256 against `version.json`, and the Authenticode signature of the downloaded exe.
   **A failed check aborts the update and logs it** — no partial installs.
4. Back up the database with `Connection.backup` (§5.5), not a file copy.
5. Write a staged updater under `%ProgramData%`, not `%TEMP%`. `%TEMP%` is user-writable, which makes
   the v1 approach a privilege-escalation path.
6. The updater waits for `APMan.exe` to exit, swaps the binary, relaunches, and self-deletes.
7. On startup, `PRAGMA user_version` drives the migration (§5.8), and §8.1 re-diffs the hotspot
   pages.

Auto-update runs at a configurable hour (default 03:00 local) and never while a stay change is in
flight.

---

## §9 Threat model

Every row names the section that implements its mitigation. An orphan mitigation — one with no
section — is a defect.

| Asset | Adversary | Attack | Mitigation | Section |
|---|---|---|---|---|
| Guest privacy | Other guest | Passive capture on the open SSID | **None at L2** — accepted risk, recorded. Isolation prevents *reaching*, not *observing*. | §3.1.8, D27 |
| Guest privacy | Other guest | Direct access to another guest | `client-to-client-forwarding=no` + `bridge-horizon` | §4.1 |
| Wired LAN | Guest | Reach the front-desk PC or printers | `forward` rules: guest→LAN dropped except portal:5000 | §3.1.3, §4.1 |
| Internet access | Guest | Use Wi-Fi without paying/checking in | Hotspot gate — no session, no internet | §3.1.11 |
| Internet access | Guest | Share a stay token with a non-guest | Per-stay expiry, device cap, `created_by` attribution | §7.2, §7.5 |
| Portal | Guest | MAC spoofing to hijack a session | Server-side MAC resolution from `request.client.host`; query params advisory only | §6.2 |
| Portal | Guest | PIN enumeration | 5 attempts per stay / 15 min; 20 per IP / hour | §6.3 |
| Portal | Guest | Token enumeration | 30 requests per IP / hour; 256-bit tokens | §6.3 |
| Secrets | Local user | Read `config.json` | Machine-scope DPAPI + explicit ACLs + log redaction | §5.7 |
| Secrets | Local **administrator** | Decrypt the DPAPI blob | **None.** Documented, not hidden. | §5.7 |
| Update channel | Network attacker | Serve a malicious update | sha256 + Authenticode verification; staged in ACL-protected `%ProgramData%`, never `%TEMP%` | §8.6 |
| Router | WAN attacker | Reach the API or web UI | `input` drop on `ether1`; `api` bound by `available-from` **and** a firewall rule; `www`/`telnet`/`ftp`/`ssh` disabled | §3.1.4 |
| Router | Guest | Reach the API | Source-address firewall drop + minimal-policy API user | §3.1.4 |
| Router | Guest | Hit the router's own services | Hotspot's dynamic `hs-*` chains reject unauthenticated traffic | §3.1.3 |
| Ex-staff | Former employee | Retain Wi-Fi access | `/caps-man/access-list` reject + `ip-binding` removal + session kick, in order | §4.5 |
| Guest PII | Insider | Export MAC addresses | Retention policy; MACs purged with stays | §5.6 |
| Business | Operator | Starlink ToS restricts resale | **Product risk, not technical.** Disclose it; do not engineer around it. | below |

### §9.1 Guest personal data

APMan stores **MAC addresses** and room assignments. A MAC is pseudonymous personal data under GDPR
and comparable regimes.

- **Lawful basis:** legitimate interest in providing the service the guest is paying for.
- **Minimisation:** no names, no email, no phone numbers, no browsing data. Only MAC, room, and
  timestamps.
- **Retention:** `stays` are purged 400 days after expiry; `audit_logs` after 365 days (§5.6).
- **Access:** staff see room labels and device counts, not a searchable MAC database.
- **Disclosure:** the hotel is the data controller. APMan is a tool they operate.

### §9.2 Starlink terms of service

Reselling Starlink service — which is what selling Wi-Fi access to guests amounts to — may violate
the Starlink subscriber agreement depending on the plan and jurisdiction. **This is a product and
legal risk, not a technical one.** It is recorded here so it is not discovered later: the operator
must confirm their plan permits sharing before deploying, and APMan cannot mitigate it.

---

## §10 Operations and runbooks

### §10.1 Logging

| Property | Value |
|---|---|
| Location | `C:\ProgramData\APMan\logs\apman.log` |
| Format | JSON lines (one object per line) — machine-parsable for the diagnostics bundle |
| Rotation | 10 MB × 5 files |
| Level | `INFO` in production, `DEBUG` opt-in from the tray |
| **Redaction** | Any key whose name contains a token, password, passphrase, secret or PIN marker is replaced with `***` before the record is written |

Redaction is applied by a logging filter, not by discipline at call sites. A secret that reaches a
log file defeats §5.7 entirely.

What is logged: stay lifecycle, RouterOS calls (resource, count, duration, outcome), page push
results, API errors with their `!trap` category, and every auth failure.

### §10.2 Diagnostics bundle

The tray can export one zip containing: `apman.log`, the schema version, `sqlite3.sqlite_version`,
the settings key set with secrets stripped, a `/system/resource` and `/system/package` snapshot, the
hotspot manifest state, and the last 100 audit rows. **Never** `config.json`, never the database file
itself.

### §10.3 Health endpoint

`GET /healthz` returns:

```json
{
  "status": "ok",
  "db": {"ok": true, "schema": 1, "sqlite": "3.51.3"},
  "router": {"ok": true, "latency_ms": 12, "version": "7.24.7", "wireless_pkg": true},
  "telegram": {"ok": true, "last_update_age_s": 3},
  "hotspot_pages": {"in_sync": true, "override": "flash/hs-apman-new"},
  "active_stays": 14,
  "expiring_soon": 2
}
```

Returns `503` with `"status": "degraded"` when the database is unreachable, or when the router is
unreachable for more than 60 s. `sqlite` is the runtime version — compare it against §5.4's floor.

Health also runs **both** pragmas, because they check different things:

```sql
PRAGMA integrity_check;    -- does NOT check foreign keys
PRAGMA foreign_key_check;  -- returns one row per violation
```

Running only `integrity_check` would report `ok` on a referentially broken database.

### §10.4 Tray state machine

| State | Condition | Icon |
|---|---|---|
| Green | `/healthz` ok, router reachable, pages in sync | solid |
| Amber | Telegram down, **or** pages out of sync, **or** router latency > 2 s | half |
| Red | Router unreachable, **or** database unavailable | hollow |

Amber and red states raise a Telegram alert. The tray menu exposes: Settings, Open Telegram,
**Re-push pages** (§8.1 stage 5–8), Restart Services, Export diagnostics, Exit.

### §10.5 Runbooks

**Router down**
1. Ping `192.168.88.1` from the front-desk PC.
2. If unreachable: check the Starlink link, then power-cycle the router.
3. On router recovery, the next 60-second sweep re-syncs sessions from SQLite. Any guest whose
   session was lost will need to re-claim; their stay is still valid.
4. If the router returns with factory settings, the pages and CAPsMAN config are gone — re-run §3
   and §8.1. This is exactly the case the hash check catches automatically.

**Telegram down**
1. `/healthz` shows `telegram.ok = false`. Guest traffic and expiry are **unaffected** — the bot is a
   control surface, not a data path.
2. Check the token in Settings, and whether the bot was blocked.
3. Expiry still runs, so guests still get cut off on time. Staff lose visibility until it is fixed.

**Disk full**
1. Logs rotate at 50 MB total; the updater keeps 3 backups.
2. Prune `%ProgramData%\APMan\updates\` and old backups from the tray.
3. If the database cannot grow, writes fail — `/healthz` turns red and the tray alerts.

**Failed OTA**
1. The staged exe fails verification → the update aborts before swapping. Nothing is broken.
2. If the swap succeeded but the new build will not start, the supervisor records the exit code and
   the tray shows red. Restore the previous `APMan.exe` from `backups\`.
3. The database is untouched — migrations are transactional (§5.8).

**Mass expiry (a whole zone expired at once)**
1. This is normal at checkout time. Confirm it was expected by reading `audit_logs`.
2. If unintended, re-create the stays rather than editing `expires_at` directly — the latter skips
   audit and can leave router sessions inconsistent.
3. If the router and database disagree, run a full re-sync: revoke all, then re-claim active stays.

**Hardware replacement (DPAPI key loss)**
1. Machine-scope DPAPI is bound to the machine. A new PC **cannot** decrypt the old blob. Secrets
   must be re-entered in Settings.
2. Copy `apman.db` with its `-wal` and `-shm`, or better, restore from a backup taken with the
   backup API (§5.5).
3. Re-run §8.1 — a new machine's manifests may differ.

---

## §11 Test strategy

No physical router in CI. That is a design constraint, not an excuse.

### §11.1 Layout

```text
tests/
  conftest.py            # fake RouterOS client, temp DB, app fixture
  test_portal.py         # HTTP contract (§6), MAC resolution, abuse limits
  test_mikrotik.py       # command construction against the fake
  test_hotspot_assets.py # §8.1 diff/push/verify/rollback
  test_db.py             # constraints, pragmas, migrations
  test_bot_handlers.py   # PTB handlers, offline
```

### §11.2 RouterOS client boundary

`RouterOSClient` is a **Protocol**. The real implementation wraps `routeros_api` and is always called
through `asyncio.to_thread`. The fake records every call, so tests can assert *what was sent* — which
is the only way to prove things like "rename touches zero RouterOS objects".

Every read in the real client sends `.proplist`, and every sentence is tagged. The fake asserts both,
so a regression that drops `.proplist` fails a test rather than silently costing CPU on a 600 MHz
router (§4.2).

### §11.3 Database tests — mandatory

SQLite's defaults fail silently, so each of these guards a real failure mode.

- `PRAGMA foreign_keys` returns **1** on every connection from the factory, and an FK violation
  raises `sqlite3.IntegrityError`.
- Deleting a `rooms` row with dependent `stays` is **refused**; archiving is not.
- `UNIQUE(stay_id, mac)` rejects a duplicate device claim.
- A duplicate `pin_code` across two concurrently active stays is rejected; reuse after expiry is
  allowed.
- `CHECK` constraints reject a malformed timestamp and `active = 2`.
- **Timestamp ordering:** lexicographic `TEXT` comparison matches chronological order, including
  across a year boundary, with the `Z` suffix.
- **Readers cannot escalate:** a write attempted on a reader connection raises (`query_only`).
- **WAL resilience:** a database and its `-wal` are restored together, and the backup-API path
  preserves the last committed transaction — the file-copy failure mode is explicitly tested.
- `sqlite3.sqlite_version` meets §5.4's floor.
- **Migration from a v1-shaped fixture** (FKs never enabled, orphan rows present) runs
  `foreign_key_check` before and after, reconciles orphans, and completes.

### §11.4 Room lifecycle tests — mandatory

Each of these guards a silent-failure path.

- Add a room → it appears in the grid, **and the fake RouterOS client received zero calls**.
- **Rename while a stay is active** → `stays.hotspot_username` and `hotspot_password` are
  byte-identical, zero RouterOS calls, and the guest can still authenticate.
- Rename collision (`Garden View` vs `Garden-View`) → rejected by `ux_rooms_label_live`.
- Archive with an active stay → refused; archive without → succeeds and leaves the grid.
- Archive the last room on a page → page index clamps; the user is not stranded.
- Duplicate-label guard is case- and whitespace-insensitive.

### §11.5 Hotspot asset tests — mandatory

- **All four re-push triggers fire in isolation, with the app version held constant:** (a) the
  bundled hash changes; (b) a file is missing on the router; (c) a file's size drifts; (d)
  `html-directory-override` is unset.
- **No-op case:** all three sources agree → **zero** `file/add` calls.
- **Negative test:** set the app version equal to the recorded value **and** delete a file on the fake
  router — the push must still happen. A version-keyed implementation fails this.
- Every asset is ≤ 61439 bytes, contains no external URL, parses as HTML, and matches its manifest
  hash.

### §11.6 Portal and bot

- FastAPI through `httpx.AsyncClient`. Assert the §6.1 error codes, especially that a supplied `mac`
  query parameter cannot influence which session is granted (§6.2).
- PIN and token rate limits return 429 after the documented counts.
- PTB handlers tested directly with a fake update/context — no network, no real bot token.
- `ConversationHandler` flows resume after a simulated restart (`PicklePersistence`).

### §11.7 Coverage gate

`--cov-fail-under=80`, with `db.py`, `hotspot_assets.py` and `portal.py` required at **≥ 90%** — those
three hold every silent-failure path.

### §11.8 Physical acceptance checklist

Run on real hardware before shipping. Each step is observable without reading logs.

1. **Associate.** Tap `APMan-Guest`; no password prompt. Device appears in `/ip/hotspot/host` with
   **no** `A` flag.
2. **Discover.** The OS captive-portal sheet appears, or the portal is reachable at
   `http://192.168.88.10:5000/portal`.
3. **Claim.** Enter the stay PIN. Expect `active` list entry, `A` flag on the host, internet works.
4. **Cap.** Third device on a `max_devices=2` stay is refused, and the front-desk group is alerted.
5. **Isolation.** From the guest, `ping 192.168.88.10` succeeds; `ping` any other LAN host fails;
   another guest's IP is unreachable.
6. **Portal reachability.** From an unauthenticated client, the portal loads; any other HTTP site
   redirects to the hotspot page; any HTTPS site fails to load.
7. **Expiry.** Force `expires_at` into the past, wait ≤ 60 s: session kicked, user removed, stay
   inactive.
8. **Staff revocation.** Revoke a staff device: association rejected, session gone, queue gone.
9. **Page push.** Delete `flash/hs-apman-new/login.html` in WinBox, restart APMan: the file returns
   and `html-directory-override` still points at the custom set.
10. **Rollback.** Run `/ip/hotspot/reset-html hotspot1`: stock pages return, and the next APMan start
    restores the custom ones.

---

## §12 References and decision log

### §12.1 RouterOS documentation

All citations point at `manual.mikrotik.com`. **`help.mikrotik.com` is frozen** and receives no
further edits; it is cited only where a knowledge-base article has no counterpart yet.

- [API](https://manual.mikrotik.com/docs/developer-guides/api/)
- [`/caps-man/security`](https://manual.mikrotik.com/docs/cli-reference/caps-man/security/)
- [`/caps-man/datapath`](https://manual.mikrotik.com/docs/cli-reference/caps-man/datapath/)
- [`/caps-man/access-list`](https://manual.mikrotik.com/docs/cli-reference/caps-man/access-list/)
- [CAPsMAN (legacy, abgn)](https://manual.mikrotik.com/docs/wireless/abgn/capsman/)
- [`/ip/hotspot`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/)
- [`/ip/hotspot/host`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/host/)
- [`/ip/hotspot/active`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/active/)
- [`/ip/hotspot/active/login`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/active/login/)
- [`/ip/hotspot/user/profile`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/user/profile/)
- [`/ip/hotspot/ip-binding`](https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/ip-binding/)
- [HotSpot captive portal](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/)
- [HotSpot customisation](https://manual.mikrotik.com/docs/authentication-authorization-accounting/hotspot-captive-portal/hotspot-customisation/)
- [`/ip/service`](https://manual.mikrotik.com/docs/cli-reference/ip/service/)
- [`/file`](https://manual.mikrotik.com/docs/cli-reference/file/)
- [`/tool/fetch`](https://manual.mikrotik.com/docs/cli-reference/tool/fetch/)
- [Files](https://manual.mikrotik.com/docs/system-information-and-utilities/files/)
- [Queues](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/)
- [Packages](https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages/)
- [Wi-Fi driver packages](https://manual.mikrotik.com/docs/wireless/wifi/)
- [Missing wireless interface after update](https://help.mikrotik.com/docs/spaces/RKB/pages/280657934/Missing+wireless+or+wifi+interface+after+update) — knowledge-base article, no manual counterpart
- [RB951Ui-2HnD product page](https://mikrotik.com/product/RB951Ui-2HnD)
- [7.24.7 long-term release](https://forum.mikrotik.com/t/7-24-7-long-term-is-released/274639)
- [7.24.7 changelog](https://download.mikrotik.com/routeros/7.24.7/CHANGELOG)

### §12.2 Dependencies

| Package | Version | Licence | Purpose |
|---|---|---|---|
| [fastapi](https://pypi.org/project/fastapi/) | 0.165.0 | MIT | Portal HTTP layer. Requires Python ≥ 3.11. |
| [uvicorn](https://pypi.org/project/uvicorn/) | 0.54.0 | BSD-3-Clause | ASGI server |
| [python-telegram-bot](https://pypi.org/project/python-telegram-bot/) | 22.8 | LGPL-3.0-only | Bot. Bot API 10.0, asyncio-only. |
| [RouterOS-api](https://pypi.org/project/RouterOS-api/) | 0.21.0 | **MIT** | Blocking RouterOS client |
| [python-multipart](https://pypi.org/project/python-multipart/) | ≥ 0.0.18 | Apache-2.0 | Form POST and file upload |
| [jinja2](https://pypi.org/project/Jinja2/) | ≥ 3.1.5 | BSD-3-Clause | Portal templates |
| [qrcode](https://pypi.org/project/qrcode/) | ≥ 8.0 | BSD-3-Clause | QR PNG generation |
| [pystray](https://pypi.org/project/pystray/) | ≥ 0.19 | LGPL-3.0 | Tray icon |
| [pillow](https://pypi.org/project/pillow/) | ≥ 11.0 | MIT-CMU | Image backend for qrcode/pystray |
| [pywin32](https://pypi.org/project/pywin32/) | ≥ 308 | PSF-2.0 | DPAPI (`win32crypt`) |

Rejected: [librouteros](https://pypi.org/project/librouteros/) 4.2.2 — **GPL-2.0-or-later**, which
would contaminate a proprietary bundled binary.

### §12.3 Platform references

- [MDN `getUserMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia) — secure-context restriction
- [MDN secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts) — what qualifies
- [MDN `capture`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture) — HTML Media Capture
- [ZXing barcode contents](https://github.com/zxing/zxing/wiki/Barcode-Contents) — the `WIFI:` format
- [SQLite foreign keys](https://www.sqlite.org/foreignkeys.html)
- [SQLite WAL](https://www.sqlite.org/wal.html) — including the WAL-reset bug
- [SQLite PRAGMA](https://www.sqlite.org/pragma.html)
- [Python 3.11 `sqlite3`](https://docs.python.org/3.11/library/sqlite3.html)

### §12.4 PTB examples — verified inventory

Enumerated from `examples/` in the PTB repository. **Licence: CC0 1.0 Universal** —
[`examples/LICENSE.txt`](https://raw.githubusercontent.com/python-telegram-bot/python-telegram-bot/master/examples/LICENSE.txt).
These are reference patterns; read them, do not vendor them.

v1's table contained two errors, both corrected here: `customwebhookbot` is a **directory**, not a
`.py` file (so v1's link 404s), and `contexttypesbot.py` was missing entirely despite being the base
pattern for every handler.

| Example | APMan feature | What to take |
|---|---|---|
| [`echobot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/echobot.py) | `bot_handlers.py` skeleton | `Application` + `CommandHandler` wiring; the lifespan replaces `run_polling()` |
| [`contexttypesbot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/contexttypesbot.py) | **Every handler** | `ContextTypes.DEFAULT_TYPE` and the custom-context pattern |
| [`persistentconversationbot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/persistentconversationbot.py) | Onboarding wizard | `ConversationHandler` + `PicklePersistence`; resumes after an OTA restart |
| [`conversationbot2.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/conversationbot2.py) / [`conversationbot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/conversationbot.py) | Wizard alternatives | Multi-step state machines with and without persistence |
| [`nestedconversationbot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/nestedconversationbot.py) | Grid → stay navigation | Nested zone → room → action conversations |
| [`inlinekeyboard2.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/inlinekeyboard2.py) | Status buttons, 2-step confirms | Per-button dispatch; markers in button text; confirm/cancel guards |
| [`arbitrarycallbackdatabot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/arbitrarycallbackdatabot.py) | Long room labels | `arbitrary_callback_data(True)`, `InvalidCallbackData`, `drop_callback_data` |
| [`chatmemberbot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/chatmemberbot.py) | Group authorisation | `ChatMemberHandler` for "bot added to group", completing the group link |
| [`timerbot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/timerbot.py) | Expiry and warnings | `run_once` / `run_repeating` |
| [`errorhandlerbot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/errorhandlerbot.py) | Failure routing | `add_error_handler` forwarding to the linked group |
| [`deeplinking.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/deeplinking.py) | Reception invite codes | `/start <arg>` parsing for single-use pairing codes |
| [`customwebhookbot/starlettebot.py`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/examples/customwebhookbot/starlettebot.py) | Alternative transport | Polling → webhook on Starlette, which FastAPI is built on; lifespan unchanged |

Deliberately **not** used, so the omission is a decision: `inlinebot.py` (inline queries are not in
the UX), `pollbot.py` (no polls), `paymentbot.py` (no payments), `passportbot.py` (no identity
verification), `rawapibot.py` (we use `telegram.ext`), `webappbot.py` (no Web App, and it would
require HTTPS the portal cannot have).

The `.mmd` files (`conversationbot.mmd`, `conversationbot2.mmd`, `nestedconversationbot.mmd`) are
Mermaid flow diagrams — useful to embed when documenting the wizard and grid navigation.

### §12.5 Decision log

Each decision records the rejected alternative. A row without one is incomplete.

| # | Decision | Rationale | Rejected alternative |
|---|---|---|---|
| D1 | FastAPI + Uvicorn sharing one asyncio loop with PTB | PTB ≥ 20 is asyncio-only and not thread-safe; one loop removes cross-thread races | Flask in a second thread (v1) |
| D2 | Keep RB951Ui-2HnD; ROS 7.24.7 LT + `wireless` mipsbe + legacy `/caps-man` | `/interface/wifi` cannot run on MIPSBE at all — neither `wifi-qcom` (Wi-Fi 6) nor `wifi-qcom-ac` (Wi-Fi 5, ARM) applies | Buying ARM APs (breaks the core objective) |
| D3 | `bridge-horizon` for inter-SSID isolation | Exists in `/caps-man/datapath`; identical on all three datapaths; `client-to-client-forwarding` only covers same-interface traffic | VLAN per SSID (needs a managed switch); separate bridges (more subnets) |
| D4 | Guests: hotspot `rate-limit`; Staff/TV: mangle + queue tree | Simple queues cannot target MACs, and staff/TV bypass the hotspot entirely | Static DHCP reservations + simple queue by IP (adds a lease-reconciliation failure mode) |
| D5 | Document the FastTrack rule explicitly | Guest shaping is a simple queue, and simple queues do not limit FastTracked traffic — enabling FastTrack would silently uncap every guest | Rely on FastTrack being absent without stating the rule |
| D6 | DPAPI for secrets at rest | No passphrase to lose; machine-bound; standard for desktop apps | PBKDF2 passphrase at boot (blocks unattended restart); ACL-only plaintext (weakest) |
| D7 | uv + `pyproject.toml` + committed `uv.lock` | Reproducible builds; one tool for env, lock and run | `requirements.txt` + pip (v1) |
| D8 | Pin `astral-sh/setup-uv` to a full version tag (`v10.4.0`) | The action no longer publishes moving major tags; `@v8` fails to resolve | `@v8`-style moving tags |
| D9 | Python 3.11 floor | FastAPI 0.165 requires ≥ 3.11; PTB alone allows 3.10 | 3.10 (incompatible with FastAPI 0.165) |
| D10 | `RouterOS-api` (MIT) over `librouteros` (GPL-2.0-or-later) | MIT is safe to ship in a proprietary exe; GPL would contaminate the binary | `librouteros` — better config API, unacceptable licensing risk |
| D11 | Scheduler state derived from SQLite, never in memory | PTB `JobQueue` jobs are not persisted; an OTA restart would drop pending warnings | In-memory timers (silently lost on restart) |
| D12 | UTC storage, `zoneinfo` display | Avoids DST and UTC mixing between database, updater and UI | Naive local timestamps |
| D13 | Declare capability limits instead of marketing claims | Unverifiable claims are not testable, and were the source of most v1 defects | Aspirational framing |
| D14 | Drop hidden SSID as a security control | The manual states it does not improve security; it only affects client discovery | Keep it as a feature (v1) |
| D15 | Guest→wired-LAN restricted by firewall | `bridge-horizon` and `client-to-client-forwarding` are L2 controls between *wireless* clients; a guest could still reach the wired front-desk PC | Rely on horizon alone (leaves the LAN exposed) |
| D16 | FastTrack: interface-parented queue tree, FastTrack may stay on | The manual confirms an interface-parented queue tree *does* limit FastTracked traffic, so NAT throughput is preserved on a 600 MHz CPU | `parent=global` with FastTrack disabled — correct but gives up throughput |
| D17 | PTB examples are reference-only, never vendored | CC0 permits copying, but vendored code rots; six unused examples recorded as deliberate | Vendoring the examples |
| D18 | ➕ Add Room on the zone grid; archive, never hard-delete | Fixes the real failure (a room missing mid-check-in); archiving preserves FK integrity and history | Delete from the editor only (dead end at the worst moment); hard delete (destroys audit trail) |
| D19 | Split `rooms.id` (identity) from `room_label` (display); credentials minted per stay | In v1 the label seeded the RouterOS username *and* password, so a typo fix would disconnect a live guest | Keep label-derived `safe_user` and forbid renaming (leaves typos unfixable) |
| D20 | Rename the "Room Management" screen to **Stay Management**; separate Rooms & Zones editor | The screen held stay actions, not room CRUD; the misnomer is why room creation fell through | One screen with two responsibilities (high mis-tap risk) |
| D21 | Enforce FKs explicitly (`PRAGMA foreign_keys=ON` per connection) | SQLite defaults them off and v1 never enabled them, so every FK was decorative | Enforce in application code (two sources of truth; every new query path can forget) |
| D22 | Back up via the SQLite backup API, never a file copy | A `.db` copied without `-wal` silently loses committed transactions — data loss, not style | Copy `apman.db` (v1's approach) |
| D23 | `synchronous=NORMAL` with WAL | Corruption-safe, and the durability loss is acceptable for a front-desk PC — stated rather than assumed | `FULL` (fsync per commit on a slow disk); `OFF` (corruption risk) |
| D24 | Single dedicated writer + per-call readers, all via one factory | Sidesteps `check_same_thread`; avoids the multi-writer pattern the WAL-reset bug targeted; one place to assert pragmas | Shared pool with `check_same_thread=False` (needs locking, and is the risky pattern); connection-per-operation (pragma churn) |
| D25 | API transport: plaintext `api` 8728, bound by `available-from` **and** a firewall rule | `api-ssl` without a certificate serves only anonymous Diffie-Hellman, which real TLS clients refuse — the app could not connect at all | `api-ssl` 8729 with no certificate (broken); `api-ssl` with a CA cert (viable, but adds ACME renewal to an offline-capable PC) |
| D26 | Guest SSID open and unhidden | Removes the join step entirely and eliminates the shared secret to leak, blunting insider abuse. The gate is L3, not L2. | WPA2-PSK with a public PSK (per-client PTK encryption is real, but the password must still be distributed and is typed once per device — small gain, more friction); hidden SSID (no security value) |
| D27 | Accept cleartext L2 between guests, and record it | Isolation prevents *reaching*, not *observing*. Claiming otherwise would be false. | Implying isolation equals confidentiality |
| D28 | PIN is per-stay, not a shared room code | Inherits expiry, device cap and attribution | One PIN per room reused across stays (static secret, no expiry) |
| D29 | In-page camera uses `<input type="file" capture="environment">`, not `getUserMedia` | `getUserMedia` is secure-context-only and the portal is plain HTTP on a private address; HTML Media Capture has no such gate | Serving the portal over HTTPS (public CA + domain + ACME on an offline-capable PC, and HTTPS is not redirected anyway) |
| D30 | Hotspot pages pushed over the RouterOS API, staged and activated by flipping the override | Keeps deployment in one subsystem; staging means a partial write never reaches the live directory | `/tool/fetch` as primary (depends on the web server being up mid-setup, splits deployment); pushing in place (a partial write breaks every guest) |
| D31 | Every hotspot file ≤ 61439 bytes; six files, not one | `/file`'s `contents` is capped just under 60 KiB and silently truncates above it; splitting is cheap insurance | One monolithic page (would exceed the cap); chunked appends (more failure modes, no benefit at this size) |
| D32 | Zero external requests in guest-facing pages; everything inline | The guest is **offline** when the hotspot page renders, so any CDN, font, or icon pack hangs until timeout | A conventional build with separate CSS/JS (unreachable pre-auth) |
| D33 | Re-push decided by content hash on every startup; version is metadata only | A version answers "did the app change?"; a hash answers "does the router hold these bytes?" Only the second is correctness. Catches reset-html, factory reset, truncated writes, manual deletion, and an unbumped version — all silent otherwise | Version-keyed re-push (misses all of those); unconditional re-push every boot (flash wear, live-write window) |
| D34 | Scan control is mobile-only; desktop gets PIN only | `capture` is mobile-only, so on desktop it degrades to a file picker — a dead-end control | Showing it everywhere |

---

## Appendix A — Verification gates for the implementing build

These are acceptance checks for the implementation, mirroring how this document was validated.

| # | Gate | Fails if |
|---|---|---|
| A1 | **Banned-term grep** | Any of the v1-era artifacts listed in D1, D7, D14 and D20 survives outside its rejection row: a pip requirements file, a MAC-targeted queue, a full-privilege API group, the `/interface wifi` menu, a `%TEMP%` update script, a literal SSID passphrase, a sample PIN, or a "Room Management" label outside D20 |
| A2 | **Citation audit** | Any RouterOS link is not on `manual.mikrotik.com` (except the one knowledge-base article above) |
| A3 | **API-layer audit** | Any `api-ssl` mention omits the certificate requirement; `plaintext_login=True` is absent from client construction; a read omits `.proplist`; a `prerouting` mark rule lacks `dst-address-type=!local` |
| A4 | **Captive-portal audit** | The design claims HTTPS is redirected; the walled garden omits either form; the flow is not *open SSID → captive-portal sheet → PIN (primary) or scan (accelerator)* |
| A5 | **Credential-secrecy audit** | `getUserMedia` appears as an implementation (it may appear only in D29's rejection); any guest-facing `WIFI:` QR exists; any guest credential is described as confidential |
| A6 | **Guest-network posture audit** | `hide-ssid=yes` appears anywhere; the open-SSID trade from D27 is missing from §3.1.8, §9, or §12 |
| A7 | **Hotspot-asset audit** | Any asset exceeds 61439 bytes, references an external URL, fails to parse, or mismatches its manifest hash; §8.1 does not describe staging→verify→activate |
| A8 | **Hash-trigger test** | All four triggers do not fire individually with the app version constant; the all-agree case issues any `file/add`; the version can short-circuit a push |
| A9 | **SQL audit** | A `CREATE TABLE` in this document fails to execute; `foreign_key_check` returns rows; `integrity_check` is not `ok`; an FK child key lacks an index; a `CHECK` accepts a malformed sample |
| A10 | **Rename-safety audit** | Any *live code path* derives a credential from `room_label`. `safe_user` may appear only in §5.8 (backfill) and in rationale (D19, §7.2's explanation of the v1 bug) — never in a minting or update path. Also fails if §7.2 permits a rename to touch `stays.hotspot_username`, `stays.hotspot_password`, or any RouterOS object |
| A11 | **Structural** | Code fences are unbalanced or untagged; a table is ragged; an ASCII box group has unequal widths; a `§x.y` reference does not resolve |
| A12 | **Decision log** | Any D-row lacks a rejected alternative |
