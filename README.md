# Radxa Cubie A5E – Platform Notes & Findings

This document captures real-world findings from hands-on evaluation of the
**Radxa Cubie A5E (Allwinner A523 / A527 / sun55i)** using both the **Radxa
vendor OS** and **Armbian**.

These notes document **actual subsystem behavior**, limitations, and
architectural tradeoffs — not marketing claims.

**Last updated:** 2026-12-10 (evening bring-up)

---

## TL;DR (Current)

- **Hardware is fine. Images are the problem.** That year of pain is a major
  reason [ArgusOS](https://github.com/kaerka/project-argus) exists — even though
  A5E was never an initial Argus build target.
- **Near-term goal:** dual-NIC arm64 network appliance for
  [project-netpi](https://github.com/kaerka/project-netpi) (TelltaleDNS / Pi-hole
  via Docker). Pi 4 (`netpi-01`) stays production DNS until A5E is proven.
- **Long-term dual-NIC target on the same tray:** **VisionFive 2** (4 GB, dual
  GbE, dedicated M.2 NVMe) under ArgusOS. Better appliance hardware; RISC-V
  packaging cost (TelltaleDNS GHCR images are amd64/arm64 today).
- **2026-12-10 flash results:**
  - Armbian **Debian 13 Trixie Minimal** (rolling, build ~Nov 2026, U-Boot SPL
    `2026.10`): **hangs after** `DRAM: 4096 MiB`. No TF-A, no U-Boot proper.
    HDMI irrelevant (mainline HDMI still basically useless; serial is the console).
  - **Older Armbian** (2025-12 card / known-good SPL) **does boot** past DRAM on
    this same 4 GB board → regression in newer SPL/DRAM packaging, not PSU.
  - **Radxa vendor image** (Debian 11 + `5.15.147-*-aw2501`): both `eth0`/`eth1`
    present; Wi-Fi at `192.168.50.220`. Every year-ago “kludge” assessment
    **reconfirmed live** (see below).
- **Next image attempts:**
  1. Armbian Imager → **Armbian 26.11.0 Minimal (Ubuntu-based)** — only to also
     exercise Imager customization features (Debian preferred; Ubuntu accepted
     for this experiment). Imager **cannot** select historical releases or a
     local custom ISO.
  2. If that fails: **manually download** an older known-good / 1–2 month older
     Armbian image from Armbian repos and write the card outside the Imager.
  3. If that also fails: **A5E goes back in the box for another year**; pivot to
     **VF2** for the dual-NIC appliance path.
- **Power:** stick with **5 V 4 A non-PD USB-C** supply (toggle switch). Not the
  hang cause — SPL already printed `DRAM: 4096 MiB` on the bad image.
- **Storage:** 512 GB Samsung EVO Plus (Steam Deck offload backed up to
  `neptune:/home/kaerka/backups/`, 205G verified). No 2230 NVMe this round.

### Historical TL;DR (2025-12)

Armbian was clean but incomplete (no eth1 / PCIe / CSI). Radxa OS had hardware
enablement via BSP but was untrustworthy. Board parked as “maybe network.”

---

## Hardware Overview

- **SoC:** Allwinner A523 die / A527 package (sun55i)
- **CPU:** 8× ARM Cortex-A55
- **Memory:** 4 GB LPDDR4x (DRAM timing variants differ across 1/2/4 GB SKUs)
- **Storage:**
  - microSD (boot/root) — current plan
  - M.2 2230 NVMe (PCIe Gen2 x1, combo-PHY shared with USB3) — skipped for now
- **Networking:**
  - 2× Gigabit Ethernet (Maxio MAE0621A PHYs; one port supports PoE header)
  - Onboard Wi-Fi 6 (AIC8800, **SDIO**, not PCIe)
- **Camera:** MIPI CSI (4-lane on paper)
- **Power:** USB-C 5 V (no PD)
- **Console:** UART0 serial @ **115200 8N1** (required; do not rely on HDMI)

---

## Current decision tree (2026-12-10)

```text
Try Armbian 26.11.0 Minimal via Imager (Ubuntu; test Imager customizations)
        │
        ├─ boots + dual NIC OK → keep, fold into project-netpi
        │
        └─ SPL hang / no eth1 → manual older Armbian .img (Debian Trixie preferred)
                │
                ├─ works → freeze on that build; avoid broken rolling SPL
                │
                └─ fails → box A5E for ~1 year; move dual-NIC work to VF2 + Argus
```

### Bring-up checklist

- [x] Steam Deck data off 512 GB EVO → `neptune:/home/kaerka/backups/` (205G)
- [x] Radxa vendor image: dual eth nodes confirmed (`eth0`/`eth1`)
- [x] Current Trixie Minimal (Nov 2026 rolling): SPL hang after DRAM
- [x] Older Armbian: boots past DRAM on this 4 GB board
- [x] Armbian 26.11.0 Minimal (Ubuntu) via Imager — **same SPL hang**
      (`U-Boot SPL 2026.10-… Nov 16 2026` → `DRAM: 4096 MiB` → dead).
      Shares the broken bootloader with the Nov rolling Trixie image.
- [ ] Manual older Armbian if still attempting (must be **before** that Nov 16 SPL)
- [ ] Both NICs with carrier on a clean Armbian
- [ ] Docker CE + Compose; TelltaleDNS trial
- [ ] Or: box A5E / start VF2 path

---

## OS Images Evaluated

### 1. Radxa OS (Vendor Image) — reconfirmed 2026-12-10

**Host probed:** `radxa@192.168.50.220` (wlan0)  
**Stack:** Debian **11 (bullseye)**, kernel `5.15.147-12-aw2501`, ~1632 packages  
**Status:** Functional hardware bring-up tool. **Not** an appliance OS.

#### What works
- Both Ethernet NICs present and driven:
  - `eth0` → `sunxi_gmac`
  - `eth1` → `st_gmac` / DWMAC4 (Maxio MAE0621A)
- Wi-Fi (AIC8800 SDIO)
- PCIe host bridge enumerates (`lspci` shows Synopsys bridge)
- Board reachable over SSH; sudo usable once configured

#### Year-ago assessments — still correct

| Claim | 2026-12-10 live evidence |
|---|---|
| Boots despite a storm of errors | Dozens of `[ERR]`/`[WARN]` lines: pin bank power wrong, unknown pins, MMC clocks missing, TWI/axp OF mismatches, etc. System still reaches multi-user+GUI. |
| PCIe flaky | `failed to set regulator voltage`, then **`Speed change timeout`**, link settles Gen1 |
| Unnecessary desktop junk | `graphical.target` default, **sddm**, **cups**, firefox-esr, chromium-sunxi, xfce libs |
| Package integrity sketchy | `dpkg` status corrupt (`xserver-xorg-mesa-g57-…` missing Description field) |
| CSI is BSP/overlay land | Camera `.dtbo`s shipped disabled; no `/dev/video*` without them |
| Not trustworthy long-term | Confirmed — use only to prove silicon |

#### `rsetup` “multi-user” does not stick (clarified)

Not merely “GUI is default.” Via **`sudo rsetup`**, default was switched to
**multi-user** (symlink set), but the board **still came up graphical**.

Concrete vendor pull-in found on this image:

- `hdmi-toggle-once.service` is **`WantedBy=multi-user.target`**
- That unit **`Wants=display-manager.service`** (sddm) and runs after it

So multi-user boot still drags the display manager back. Not worth fixing on
this image; another data point that Radxa OS fights normal systemd expectations.

#### Summary
> Vendor BSP survival stack. Good for “do both PHYs exist?” Bad for DNS/firewall
> duty, updates, or anything you want to trust for a year.

---

### 2. Armbian

#### 2025-12 (Debian Trixie minimal) — known good boot on this 4 GB board

- Clean SPL → TF-A → U-Boot → kernel
- Serial console works; systemd sane; primary Ethernet + Wi-Fi worked
- Secondary Ethernet / PCIe / CSI incomplete on that vintage

See: `radxa-a5e-serial-console-boot-armbian-trixie-minimal-2025-12-14.txt`

#### 2026-12-10 — Debian 13 Trixie Minimal (rolling / ~Nov 2026)

Flashed via Armbian Imager to 512 GB EVO. Serial shows only:

```text
U-Boot SPL 2026.10_armbian-... (Nov 16 2026 - ...)
DRAM: 4096 MiB
<hang>
```

- No `Trying to boot from MMC1`, no BL31, no U-Boot proper
- Same symptom reported on Armbian forums for some 4 GB units with certain SPL
  builds (1/2/4 GB DRAM timings are not interchangeable; rolling U-Boot has been
  thrashing TPR/retry logic)
- **HDMI unplugged:** no change (expected — don’t use HDMI as progress UI)
- **PSU ruled out as primary cause:** 5 V 4 A non-PD; DRAM line already printed
- **Control:** reseating older Armbian card → boots past DRAM again

#### Armbian Imager limitations (Windows)

- Offers current board catalog builds (e.g. rolling Trixie Minimal, Ubuntu
  variants, desktop)
- **No historical release picker**
- **No “use my own ISO/img” path** for customization testing on an older file
- Therefore: Imager is fine for **current** catalog + its customization UI;
  older recovery images must be downloaded and written with another tool
  (balenaEtcher, `dd`, Rufus, etc.)

#### Armbian 26.11.0 Minimal (Ubuntu) — tried 2026-12-10, failed

Flashed via Armbian Imager (also to exercise Imager customization). Result:
**identical hang** to rolling Trixie — same SPL identity string:

```text
U-Boot SPL 2026.10_armbian-2026.10-S5508-P7b92-H5c9e-Veeee-Bd800-R448a (Nov 16 2026 - 18:31:09 +0000)
DRAM: 4096 MiB
```

So 26.11.0 is not a separate boot chain; it ships the same broken Nov 16 SPL.
**Imager catalog path is exhausted** for this board/SKU right now.

Remaining option if not boxing yet: manually download + write an **older**
Armbian Cubie A5E image whose SPL predates that build (Debian Trixie preferred).

#### HDMI on Armbian/mainline

Treat as **unsupported / not useful** for bring-up. Serial only.

#### Combo PHY note

PCIe/NVMe and USB3 share one combo PHY. With no NVMe installed, expect USB3
mode; `combophy_mode=usb3` in `armbianEnv.txt` can force it when a drive is
present but unused.

#### Summary
> Armbian remains the only sane long-lived OS candidate for A5E **if** you pin a
> SPL/build that boots this 4 GB SKU. Blindly taking newest rolling is currently
> unsafe.

---

## Storage notes (microSD vs NVMe)

- **2230 NVMe:** skipped (scarce / expensive); not required for DNS appliance trial
- **512 GB Samsung EVO Plus:** consumer (not High Endurance). Capacity helps wear
  leveling vs a small U3 card. Steam library backed up before wipe.
- Keep writes lean: volatile journald, zram, Docker `local` log caps
  (`project-netpi` posture)

---

## Yocto / meta-sunxi / Argus

- Mainline: `sun55i-a527-cubie-a5e.dts`, U-Boot `radxa-a5e_defconfig`
- [meta-sunxi](https://github.com/linux-sunxi/meta-sunxi): `sun55i.inc`, sibling
  machine `orange-pi-4a` (T527)
- **Do not** start Argus-on-A5E while Armbian still can’t stay booted
- If A5E is boxed again: put Argus dual-NIC energy into **VisionFive 2**

---

## Wi-Fi (SDIO, not PCIe)

- AIC8800 over SDIO + UART BT
- Works without PCIe; ~200–300 Mbps realistic
- Fine for control / SSH; not a substitute for the two copper GbE ports

---

## CSI / PCIe (unchanged conclusions)

- **CSI on clean Armbian:** assume absent
- **CSI on Radxa OS:** BSP/overlays only
- **PCIe on Radxa OS:** present, Gen1 after timeout noise
- **PCIe on Armbian:** improving in tree; unverified on this bring-up; unused

---

## Power Usage (2025-12, desktop, Wi-Fi only)

- Peak ≈ **6.32 W**
- Idle ≈ **2.91 W**

Current bring-up PSU: **5 V 4 A non-PD** with rocker switch (preferred).

---

## Practical Conclusions

### Keep using A5E if
- An Armbian build boots this 4 GB board **and** exposes both NICs
- Then: Ansible/`project-netpi`, Docker, lean SD writes

### Box A5E again if
- 26.11.0 Imager image fails **and** a manually written older image also fails
  (or boots without usable dual NIC)

### Then do instead
- **VisionFive 2** on the same tray: dual GbE + NVMe + ArgusOS long-term
- Keep **netpi-01** (Pi 4) on TelltaleDNS until the dual-NIC host is real

---

## Final Verdict

> Silicon: good (dual GbE, Wi-Fi, low power, 4 GB).  
> Radxa OS: still a noisy BSP desktop that even overrides multi-user via
> `hdmi-toggle-once` → sddm.  
> Armbian: right direction, but **newest rolling SPL can brick-boot 4 GB SKUs**
> at `DRAM: 4096 MiB`. Pin a known-good build or walk away.
>
> **Exit criteria for this week:** one clean Armbian boot with both NICs, or
> the board goes back in the box and VF2 becomes the dual-NIC project.

### Hardware reminder
1. 8-core arm64 (A55)
2. 4 GB RAM
3. microSD + optional M.2 2230 NVMe (skipped)
4. Built-in Wi-Fi (SDIO)
5. CSI MIPI (poor clean-OS story)
6. 4K VPU on paper
7. Small, ~5 V / few watts
8. Serial console (required)
9. Dual 1GbE, one with PoE header support
