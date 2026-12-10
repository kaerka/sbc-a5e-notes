# Radxa Cubie A5E – Platform Notes & Findings

This document captures real-world findings from hands-on evaluation of the
**Radxa Cubie A5E (Allwinner A523 / A527 / sun55i)** using both the **Radxa
vendor OS** and **Armbian**.

These notes document **actual subsystem behavior**, limitations, and
architectural tradeoffs — not marketing claims.

**Last updated:** 2026-12-10

---

## TL;DR (Current)

- **Near-term role (tonight / tomorrow):** dual-NIC **arm64 network appliance**
  on Armbian — TelltaleDNS, Pi-hole, and friends via Docker under
  [project-netpi](https://github.com/kaerka/project-netpi). Approachable because
  GHCR arm64 images just work. Proves the dual-NIC story on this hardware after
  a year of OS frustration.
- **Longer-term dual-NIC target on the same tray:** **VisionFive 2** (4 GB,
  dual GbE, dedicated M.2 NVMe) under [ArgusOS](https://github.com/kaerka/project-argus).
  Better appliance hardware; RISC-V means packaging work (TelltaleDNS images are
  amd64/arm64 today).
- **Why Argus exists (context):** repeated A5E failures were **not** the silicon —
  they were Radxa BSP fragility and incomplete third-party images. That pain is a
  major reason ArgusOS was started (even though A5E was never an initial Argus
  build target). Argus hardens boards that already have a maintainable path;
  A5E still has to earn Armbian dual-NIC first.
- **Radxa OS:** still a vendor BSP survival stack — use only if something
  critical is missing elsewhere.
- **Armbian (2026):** the earlier “missing eth1 / PCIe / NVMe” picture is
  **stale**. Community builds and forum reports (early 2026) claim **both
  Gigabit NICs + NVMe** working; mainline DTS enables the second GMAC.
  **Re-flash and re-verify on this board before trusting that.**
- **CSI:** still treat as **not available on clean Armbian** unless re-proven.
  Camera work stays on Rock5 / NIO-class boards.
- **Storage for this bring-up:** skip M.2 2230 NVMe (only one drive, in use
  elsewhere; replacements expensive). Boot/root on a **512 GB Samsung EVO Plus**
  microSD (ex–Steam Deck game card; contents being copied off to
  `neptune:/home/kaerka/backups/` before wipe). Consumer card, not High
  Endurance — keep writes lean (volatile journald, zram, capped Docker logs);
  USB SSD later if the stack gets heavy.
- **Yocto on A5E:** optional later. `meta-sunxi` has `sun55i.inc` and sibling
  machine `orange-pi-4a` (T527). Mainline has `sun55i-a527-cubie-a5e.dts` +
  U-Boot `radxa-a5e_defconfig`. Do not block the Armbian appliance path on it.

### Historical TL;DR (2025-12 evaluation — superseded in places)

At first evaluation, Armbian was clean but incomplete (no PCIe/NVMe, no CSI,
secondary Ethernet missing / deferred). Radxa OS had NVMe + CSI via BSP but
was fragile. That led to parking the board as “controller / maybe network.”
Upstream and Armbian moved; the **near-term network path on A5E** plus
**long-term Argus path on VF2** is the active plan.

---

## Hardware Overview

- **SoC:** Allwinner A523 die / A527 package (sun55i)
- **CPU:** 8× ARM Cortex-A55
- **Memory:** 4 GB
- **Storage:**
  - microSD (boot/root) — **in use for current plan**
  - M.2 2230 NVMe (PCIe Gen2 x1, combo-PHY shared with USB3) — **skipped for now**
- **Networking:**
  - 2× Gigabit Ethernet (Maxio MAE0621A PHYs; one port supports PoE HAT/header)
  - Onboard Wi-Fi 6 (AIC8800, **SDIO**, not PCIe)
- **Camera:** MIPI CSI (4-lane on paper)
- **Power:** USB-C 5 V (no PD); low idle vs Jetson-class boards
- **Console:** serial @ 115200 8N1 (different UART story than other Radxa boards)

---

## Current plan (network appliance)

| Item | Choice |
|---|---|
| Near-term host | Cubie **A5E** — Armbian minimal/server, arm64 Docker (fast path) |
| Long-term host (same tray) | **VisionFive 2** — dual GbE + NVMe, ArgusOS hardened appliance |
| Role | Dual-homed LAN DNS / visibility / future monitoring stack |
| Related project | [project-netpi](https://github.com/kaerka/project-netpi) (Ansible + Docker; TelltaleDNS live on Pi 4) |
| Storage (A5E) | 512 GB Samsung EVO Plus microSD after Steam Deck offload backup; no 2230 NVMe |
| Later A5E OS option | Yocto via meta-sunxi + A5E machine (clone path from Orange Pi 4A) |
| Not doing now | ArgusOS-on-A5E as first step; CSI camera role on this board |

### Bring-up checklist (to fill in after flash)

- [ ] Armbian image name / date / branch (`current` vs `edge`)
- [ ] Both NICs present (`ip -br link`, both get carrier)
- [ ] PoE port behavior (if HAT installed)
- [ ] Wi-Fi still works (SDIO AIC8800)
- [ ] Docker CE + Compose install cleanly
- [ ] `lspci` / NVMe (optional; expected unused without drive)
- [ ] Power / thermal under DNS + light Docker load

---

## OS Images Evaluated

### 1. Radxa OS (Vendor Image)

**Status:** Functional but deeply flawed. Unchanged conclusion.

#### What works
- PCIe link trains
- NVMe enumerates and works
- CSI camera works (via BSP)
- Wi-Fi works
- Ethernet works

#### Major issues
- Extremely noisy and fragile boot
- Old, patched (“dirty”) U-Boot
- Runtime device tree mutation
- Invalid phandles, clock/regulator errors
- PCIe link instability and retries
- CSI works only via BSP (not upstream)
- systemd behavior overridden:
  - `multi-user.target` ignored
  - GUI starts anyway
  - `/etc/fstab` inconsistently honored
- Unnecessary packages (e.g. **CUPS installed by default**)
- General feeling: *boots because errors are ignored*

#### Summary
> Radxa OS is a **vendor BSP survival stack**, not a maintainable Linux system.
> Acceptable only when hardware enablement (legacy CSI, etc.) is required and
> correctness is secondary.

---

### 2. Armbian (Community / Debian Trixie)

**Status (2025-12):** Clean, stable, correct — but incomplete (eth1 / PCIe / CSI).  
**Status (2026-12):** Upstream + Armbian enablement advanced; **re-test required**.

#### What worked in 2025-12
- Clean SPL → TF-A → U-Boot → kernel boot chain
- Stable serial console (115200 8N1)
- SSH
- systemd behaves correctly
- `/etc/fstab` honored
- USB works
- Ethernet (**primary**) works
- Wi-Fi works (SDIO)

Example from that bring-up:

```
CPU:   Allwinner A523 (SUN55I)
Model: Radxa Cubie A5E
DRAM:  4 GiB
...
Net:   eth0: ethernet@4500000
Welcome to Armbian_community!
```

#### What was missing then (and may no longer be)

| Subsystem | 2025-12 Armbian | 2026 notes |
|---|---|---|
| Secondary Ethernet (GMAC200) | Absent / deferred probe | Mainline DTS enable landed; Armbian users report both NICs OK — **verify on this board** |
| PCIe / NVMe | No RC / empty `lspci` | Armbian PRs + forum reports claim NVMe works on edge/current — **verify if/when a 2230 is available** |
| CSI / MIPI | Not implemented | Still assume absent on clean Armbian unless proven |
| Wi-Fi (SDIO AIC8800) | Worked | Still vendorish driver; fine for control plane |

#### Combo PHY note
PCIe/NVMe and USB3 share one combo PHY. Armbian boot logic can prefer NVMe and
only enable USB3 when no NVMe is present; `combophy_mode=usb3` in
`armbianEnv.txt` forces USB3. With **no NVMe installed**, expect USB3 mode.

#### Summary
> Prefer Armbian for any long-lived A5E appliance. Do not trust 2025 “no eth1”
> notes without a fresh image test.

---

## Storage notes (microSD vs NVMe)

- **2230 NVMe:** capable in theory; skipped for this build (drive scarcity / cost).
- **512 GB Samsung EVO Plus (red):** consumer card (ex–Steam Deck game offload).
  Larger capacity helps wear leveling vs a small card; **U3/V30 is a speed
  class, not endurance**. Fine for lean Docker DNS; not a substitute for
  High Endurance / USB SSD if write-heavy stacks (Prometheus, ntopng, etc.)
  land on the same media.
- Keep SD writes low: volatile journald, zram (not disk swap), Docker
  `local` log driver with size caps (same posture as `project-netpi`).

---

## Yocto / meta-sunxi (future option)

Not blank slate, not turnkey either:

- Mainline: `sun55i-a527-cubie-a5e.dts`, U-Boot `radxa-a5e_defconfig`
- [meta-sunxi](https://github.com/linux-sunxi/meta-sunxi): `sun55i.inc`,
  machine **`orange-pi-4a`** (T527, same die family) as a clone starting point
- **ArgusOS** ([project-argus](https://github.com/kaerka/project-argus)) targets
  NIO / Q6A / VisionFive 2 — **not** A5E; do not force A5E into Argus for this
  network role

Reasonable sequence: Armbian appliance → optional thin Yocto machine later if
a locked image is worth the build cost.

---

## Wi-Fi Details (Why It Works Without PCIe)

Wi-Fi on the A5E is **NOT PCIe-based**.

- **Chipset:** AIC Semiconductor AIC8800 series
- **Bus:** **SDIO** (Wi-Fi) + UART (Bluetooth)
- **Driver:** vendor `aicbsp` / Armbian `radxa-aic8800` extension
- **SDIO clock:** ~150 MHz
- **Expected throughput:** ~200–300 Mbps (realistic)

Example dmesg (Armbian, 2025-12):

```
root@radxa-cubie-a5e:~# dmesg | grep -i sdio
[    1.931740] sdiohal:sdiohal_parse_dt adma_tx:1, adma_rx:1, pwrseq:0, irq type:data, gpio_num:0, blksize:840
[    1.934701] sdiohal:sdiohal_init ok
[    1.973935] mmc1: new high speed SDIO card at address 390b
[    7.942718] aicbsp: aicbsp_sdio_probe:1 vid:0xC8A1  did:0x0082
...
```

### Implications
- Wi-Fi works even with PCIe completely disabled / unused
- Performance is lower than PCIe Wi-Fi
- Acceptable for control traffic, not high-bandwidth streaming

---

## CSI Camera Status

### Radxa OS
- CSI works via Allwinner BSP
- Vendor camera stack; not upstream / libcamera-friendly

### Armbian
- Treat CSI as **absent** until re-proven
- This remains a **hard stop** for MIPI camera projects on a clean image

Camera + storage roles → Rock5 / NIO, not A5E.

---

## NVMe / PCIe Status

### Radxa OS (2025)
- PCIe RC enabled via BSP; NVMe works with link flakiness
- Not upstreamable as-is

### Armbian
- **2025-12:** no usable sun55i PCIe RC on the image tested (`lspci` empty)
- **2026:** Armbian has landed / iterated PCIe + combo PHY support for A523;
  community reports NVMe OK — **re-test when a 2230 is available**
- This appliance plan does **not** depend on NVMe

---

## Power Usage

Measured (desktop booted, Wi-Fi only, no Ethernet) — 2025-12:

- Peak: 1.228 A @ 5.143 V ≈ **6.32 W**
- Idle: 0.567 A @ 5.132 V ≈ **2.91 W**

> Attractive for always-on network / GPIO roles vs Jetson-class boards.

---

## Practical Conclusions

### Good for (today’s plan)
- Dual-NIC network appliance (DNS visibility, LAN services)
- Low-power always-on controller
- Armbian (and later optional Yocto) experimentation on sun55i

### Not good for (still)
- CSI / MIPI camera projects on clean Armbian
- Depending on scarce/expensive 2230 NVMe
- High-performance Wi-Fi
- Dropping ArgusAI workloads onto this board “because Yocto”

---

## Recommended Architecture

- **A5E:** network / dual-Ethernet appliance on Armbian; microSD for now
- **Pi 4 (`netpi-01`):** keep as current TelltaleDNS host until A5E is proven,
  then optional warm standby
- **Rock5 / NIO:** cameras, heavier storage, Argus AI path
- **Standardize on Armbian** for A5E appliance duty; Radxa OS only as a last
  resort enablement check

---

## Final Verdict

> The Cubie A5E’s hardware is fine; the year of pain was **images**, not the
> board. That frustration helped push ArgusOS into existence — even though
> Argus’s first machines were NIO / Q6A / VF2, not sun55i.
>
> **Tonight’s path:** Armbian on A5E + microSD, arm64 Docker, dual-NIC check,
> then `project-netpi` services (TelltaleDNS / Pi-hole).
>
> **Longer path on the same tray:** VisionFive 2 as the Argus-hardened dual-GbE
> + NVMe appliance, once RISC-V packaging is acceptable.
>
> CSI-on-clean-Armbian remains a hard stop; don’t reopen the camera brief on
> this board.

### Hardware reminder
1. 8-core arm64 (A55)
2. 4 GB RAM
3. microSD + optional M.2 2230 NVMe (skipped for now)
4. Built-in Wi-Fi (SDIO)
5. CSI MIPI (poor clean-OS story)
6. 4K VPU on paper
7. Small, ~5 V / few watts
8. Serial console (board-specific caveats)
9. Dual 1GbE, one with PoE header support
