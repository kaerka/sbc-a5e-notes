# Radxa Cubie A5E – Platform Notes & Findings

This document captures real-world findings from hands-on evaluation of the
**Radxa Cubie A5E (Allwinner A523 / A527 / sun55i)** using both the **Radxa
vendor OS** and **Armbian**.

These notes document **actual subsystem behavior**, limitations, and
architectural tradeoffs — not marketing claims.

**Last updated:** 2026-12-29 (local LLM test + thermal limits)

---

## What we actually learned (2025-12 → 2026-12-10)

Not “never buy a board.” More precise:

| Lesson | Evidence this week |
|---|---|
| **Board / card / PSU ≠ boot** | Same 4 GB A5E + same EVO + same 5 V 4 A supply: older SPL boots, Nov 16 `2026.10` SPL hangs after `DRAM: 4096 MiB`. Failure mode is **image packaging**, especially SPL/DRAM timing for this SKU. |
| **“Newest Armbian” is unsafe on immature SoCs** | Imager catalog (rolling Trixie + 26.11.0 Ubuntu) shares one broken SPL. Community trunk.68 boots. Pin known-good bootloaders; do not treat “current” as recovery. |
| **Hold U-Boot independently of the kernel** | Blind upgrades can reintroduce the DRAM hang. On trunk.68: `apt-mark hold linux-u-boot-radxa-cubie-a5e-edge`; upgrade `linux-image`/`linux-dtb` only. |
| **Vendor image answers “does the silicon exist?”** | Radxa OS: both GbE PHYs present. Confirms copper is real. Does **not** make it an appliance OS (BSP noise, desktop pull-ins, sketchy packages). |
| **Clean OS answers “can we live here?”** | Armbian/mainline: sane userspace, but **GMAC200 still probe-fails (-110)** a year later. Driver + DT enable landed; PHY power/timing (and possibly `PCK600` vs Wi‑Fi) still incomplete. |
| **First-boot locale trap** | `Detected timezone: null` → answer **N** to location-based language. Answering Y can grind through entire locale sets (e.g. long `ar_*` `localedef` run). |
| **Console** | Serial @ 115200 remains the recovery/SPL truth path. On **`6.18.67-current-sunxi64`**, **HDMI console also works** (confirmed 2026-12-11) — earlier “HDMI useless on Armbian” was true for 6.16/bring-up hangs, not for this current kernel. |

### What this is *not*

- **Not** proof that “all Radxa” or “all Allwinner” is doomed. This is a **young sun55i (A523/A527)** board with dual external GbE PHYs, combo PHY, and SDIO Wi‑Fi — a high enablement surface. Rockchip Radxa boards and mature sunxi boards are a different bet.
- **Not** a reason to put Argus energy into owning A5E right now. The transferable Argus lesson: if dual-NIC appliance duty needs a **trustable** OS in days, pick a platform where mainline already treats both MACs as boring. Otherwise you inherit BSP or you become the BSP.

### So was the rabbit hole worth it?

**Partially.** We separated silicon-good from image-bad, locked a bootable Armbian pin (trunk.68), and narrowed eth1 to a known class of bugs (PHY ramp / soft-reboot / `PCK600`) instead of “Armbian has no eth1 at all.” That is progress. It is still a weak ROI if the goal is production DNS this month — netpi-01 already serves that; VF2 remains the cleaner dual-NIC + NVMe tray target.

---

## TL;DR (Current)

- **Hardware is fine. Images are the problem.** That year of pain is a major
  reason [ArgusOS](https://github.com/kaerka/project-argus) exists — even though
  A5E was never an initial Argus build target.
- **Near-term goal:** stand up **netpi-02** on this A5E under
  [project-netpi](https://github.com/kaerka/project-netpi). Throughput gate
  cleared; soak + DHCP dual-DNS still open. Pi 4 (`netpi-01` @ `.2`) stays
  production primary DNS.
- **Long-term dual-NIC target on the same tray:** **VisionFive 2** (4 GB, dual
  GbE, dedicated M.2 NVMe) under ArgusOS. Better appliance hardware; RISC-V
  packaging cost (TelltaleDNS GHCR images are amd64/arm64 today).
- **2026-12-10 flash / boot results:**
  - Armbian **Debian 13 Trixie Minimal** (rolling ~Nov 2026) and **26.11.0
    Ubuntu Minimal** (Imager): **hang after** `DRAM: 4096 MiB` — shared broken
    `U-Boot SPL 2026.10` (Nov 16 2026).
  - **Armbian community `26.2.0-trunk.68` Trixie Minimal** (manual `dd`,
    edge `6.16.0-edge-sun55iw3`): **boots** to first-boot + SSH. Cyan/blue LED
    during bring-up. Host: `kaerka@192.168.50.220` (wlan0), keys + nopasswd
    sudo. First-boot tip: answer **N** to “Set user language based on your
    location?” when timezone detects as `null`. (This session answered Y once
    → long `localedef` through `ar_*` and friends; leave it or come back later.)
  - **Dual NIC still incomplete on trunk.68:** only `end0`
    (`dwmac-sun8i` / `4500000.ethernet`, renamed from `eth0`) exists; no
    carrier until a cable is plugged. Second MAC
    `sun55i-gmac200` @ `4510000.ethernet` **fails probe** with
    `deferred probe timeout` / **errno -110**. AXP717 @ `i2c 0-0034` *does*
    load; failure is PHY/probe timing, not “PMIC missing.” Same eth1 class
    as 2025-12 / forum reports.
  - **Radxa vendor image** (Debian 11 + `5.15.147-*-aw2501`): both `eth0`/`eth1`
    present; Wi-Fi at `192.168.50.220`. Every year-ago “kludge” assessment
    **reconfirmed live** (see below).
- **Status vs exit criteria:** clean Armbian boot = **yes**; both NICs = **yes**
  on `6.18.67-current-sunxi64`. After relocate: **both copper @ 1000 Mb/s full
  duplex** (`end0` `.201`, `end1` `.41`, same `192.168.50.0/24` DHCP for smoke
  test; `wlan0` still `.220`). Wi‑Fi kept via rebuilt `aic8800-sdio` DKMS.
- **Update path that worked:** do **not** reflash Imager/Nov images (bad SPL).
  Keep trunk.68 userspace + **held** U-Boot; install
  `linux-image/dtb/headers-current-sunxi64` only (family moved off stuck
  `edge-sun55iw3` 6.16). Blind `apt full-upgrade` can still overwrite SPL.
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
- **Console:** UART0 serial @ **115200 8N1** (always available). HDMI console
  works on `6.18.67-current-sunxi64`; still prefer serial for early boot /
  SPL failures.

---

## Current decision tree (2026-12-10)

```text
Imager catalog (Nov rolling Trixie + 26.11.0 Ubuntu) → SPL hang after DRAM
        │
        └─ Manual Armbian 26.2.0-trunk.68 Trixie Minimal
                │
                ├─ boots + SSH (wlan0 .220) ✓
                │     ├─ U-Boot package held
                │     ├─ DT overlay: cldo4 regulator-enable-ramp-delay (pending reboot)
                │     └─ eth1 / gmac200 still -110 on this cold boot
                │
                └─ kernel/dtb bump to linux-*-current-sunxi64 6.18.67
                      (U-Boot held; aic8800 DKMS rebuilt)
                        → end0 + end1 + wlan0 ✓ (2026-12-11)
```

### Bring-up checklist

- [x] Steam Deck data off 512 GB EVO → `neptune:/home/kaerka/backups/` (205G)
- [x] Radxa vendor image: dual eth nodes confirmed (`eth0`/`eth1`)
- [x] Current Trixie Minimal (Nov 2026 rolling): SPL hang after DRAM
- [x] Older Armbian: boots past DRAM on this 4 GB board
- [x] Armbian 26.11.0 Minimal (Ubuntu) via Imager — **same SPL hang**
      (`U-Boot SPL 2026.10-… Nov 16 2026` → `DRAM: 4096 MiB` → dead).
      Shares the broken bootloader with the Nov rolling Trixie image.
- [x] Manual **26.2.0-trunk.68** Trixie Minimal — boots; SSH
      `kaerka@192.168.50.220` (keys + nopasswd sudo)
- [x] Hold `linux-u-boot-radxa-cubie-a5e-edge`; install
      `sun55i-a527-gmac200-phy-ramp.dtbo` (`overlays=gmac200-phy-ramp`)
- [x] First warm reboot: overlay **failed to load**
      (`/dtb/overlay/…` vs file in `/dtb/allwinner/overlay/`; also wrong
      `fdtfile=…radxa-a5e.dtb`)
- [x] Fixed: `fdtfile=sun55i-a527-cubie-a5e.dtb`; overlay also in
      `/boot/dtb/overlay/` + `user_overlays`; **patched**
      `regulator-enable-ramp-delay=<150000>` into base cubie DTB
      (backup `.bak-trunk68`)
- [x] Second warm reboot: ramp prop **live**; gmac200 still -110 on 6.16
- [x] Install `linux-{image,dtb,headers}-current-sunxi64` **6.18.67** with
      both `linux-u-boot-radxa-cubie-a5e-{edge,current}` **held**; FAT `/boot`
      backup at `~/boot-backup-6.16.0-edge-sun55iw3`
- [x] Rebuild `aic8800-sdio` DKMS for 6.18.67 (Wi‑Fi kept)
- [x] Soft reboot → `end0` + `end1` + `wlan0`; gmac200 binds MAE0621A PHY
- [x] HDMI console works on this 6.18 current kernel (serial still fine)
- [x] Clean reboot with overlays removed from `armbianEnv.txt`
- [x] Golden image (online): `~/backups/a5e-golden-2026-12-11-6.18-dual-nic/`
      (pre-partition 4 MiB SPL/U-Boot + bootfs + rootfs tar + sfdisk)
- [x] Skip offline full-card `dd` (empty-space tax; golden is enough)
- [x] Relocate board for dual copper (neptune UART ended). Access: SSH on
      wlan0 `.220` / copper IPs; HDMI if needed.
- [x] `end0` + `end1` carrier @ **1 GbE full duplex**; DHCP on LAN
      (`end0` `192.168.50.201`, `end1` `192.168.50.41` — both on same /24 for
      bring-up; one on wifi-router 4-port switch, one on 24p switch).
- [x] Static IPs via netplan: `end0` `.3` (+ GW metric 100), `end1` `.4` (no GW);
      wlan0 `.220` rescue DHCP metric 600
- [x] Ansible `project-netpi` → netpi-02: hostname, Docker, **iperf3**,
      TelltaleDNS bound to `192.168.50.3:53` (UI `:8053`)
- [x] TelltaleDNS **cluster `home`**: netpi-01 primary, netpi-02 eligible
      replica; both up / config v2 in sync (~6 ms RTT); failover manual
- [x] Throughput: per-port iperf3 matrix (mercury 10G + netpi-01 ↔ both
      A5E ports). See [Throughput (iperf3)](#throughput-iperf3-2026-12-11).
- [ ] Point DHCP at `.2` + `.3` as DNS; optional failover drill in UI
- [ ] Technitium auth on `.4`
- [ ] Optional later: drop old `edge-sun55iw3` packages once stable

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

#### Armbian 26.2.0-trunk.68 Trixie Minimal — boots (2026-12-10 night)

Manual write (`dd` of community `…_minimal.img.xz`). Identity on-box:

- `VERSION=26.2.0-trunk.68` / Debian 13 Trixie
- Kernel `6.16.0-edge-sun55iw3` (`BOARD=radxa-cubie-a5e`, `fdtfile=sun55i-a527-radxa-a5e.dtb`)
- SSH: `kaerka@192.168.50.220` over **wlan0** (DHCP)
- First-boot: when `Detected timezone: null`, prefer **N** on location-based
  language. This run hit **Y** once → multi-minute `localedef` through large
  locale sets (`ar_*`, …). Harmless but slow; fine to leave overnight/dinner.

Networking on this build:

| Port | Kernel node | Status |
|---|---|---|
| GMAC0 | `4500000.ethernet` → `end0` (`dwmac-sun8i`, RGMII-ID, Generic PHY) | Interface present; **no link** until cable |
| GMAC200 | `4510000.ethernet` (`sun55i-gmac200`, DT `okay`) | **Probe fail -110** after deferred timeout; supplier wait includes `i2c:0-0034` |
| Wi-Fi | AIC8800 SDIO → `wlan0` | Up at `.220` |

So trunk.68 clears the SPL/DRAM hang but **does not** clear the historical
Armbian eth1 gap. Vendor image still the only one that enumerated both copper
ports on this board.

##### Incorporating “last year” fixes without a new image

The year of work **is** largely already in trunk.68’s kernel (GMAC200 driver +
DT enable + PHY reset on PJ16). What’s still wrong matches
[Armbian forum topic 55353](https://forum.armbian.com/topic/55353-radxa-cubie-a5e-second-ethernet-port-not-work-after-update/):
same `gmac200` **-110** on cold boot.

Concrete gaps / levers on this running board:

| Lever | Notes |
|---|---|
| **Missing DT prop** | Mainline / `current-sunxi64` 6.18 DTB already include `regulator-enable-ramp-delay` on `cldo4`. Temporary trunk.68 overlay/`user_overlays` were for 6.16 only; removed from `armbianEnv.txt` after the 6.18 bump (redundant). `*-fixup.scr` missing is normal when Armbian ships no fixup for that prefix. |
| **Soft reboot + ramp on 6.16** | Insufficient alone (`gmac200` still -110). |
| **`CONFIG_SUN55I_PCK600`** | Enabled in `current-sunxi64` 6.18.67; dual NIC works **and** Wi‑Fi still up with DKMS `aic8800-sdio` (forum “PCK600 kills Wi‑Fi” not reproduced here). |
| **Kernel/DTB apt only** | **Done:** `linux-{image,dtb,headers}-current-sunxi64` 26.11.0-trunk.163 / **6.18.67**. `edge-sun55iw3` is stuck at 6.16 in apt — wrong package family now. Keep **both** `linux-u-boot-radxa-cubie-a5e-{edge,current}` held. |
| **Rollback** | Restore `~/boot-backup-6.16.0-edge-sun55iw3/{Image,uInitrd,dtb}` onto FAT `/boot` if needed. |
| **Full reflash** | Avoid unless SPL is known-good on this 4 GB SKU. |

#### HDMI on Armbian/mainline

- **6.16 / SPL-hang era:** not useful for bring-up (hangs before a framebuffer;
  unplugging HDMI changed nothing on the bad Nov SPL).
- **`6.18.67-current-sunxi64` (2026-12-11):** **HDMI console works** live on
  this board. Serial remains the fallback if Wi‑Fi/SSH or graphics misbehaves.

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

- Mainline: `sun55i-a527-cubie-a5e.dts` (includes `regulator-enable-ramp-delay`
  on `cldo4`), U-Boot `radxa-a5e_defconfig`
- [meta-sunxi](https://github.com/linux-sunxi/meta-sunxi): `sun55i.inc`, sibling
  machine `orange-pi-4a` (T527)
- Armbian **can** stay booted now (trunk.68). That alone does **not** justify
  Argus-on-A5E: dual GbE still not boring on clean kernels.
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

## Thermals (2026-12-29)

No heatsink or fan. **TODO: add one.**

| State | Hottest sensor |
|---|---:|
| Idle, a few minutes after load | ~50.5 °C |
| SmolLM2-135M benchmark | 89.9 °C |
| Qwen2.5-1.5B benchmark (~1 min of inference) | **95.3 °C**, 96 °C on a repeat |

CPU trip points on this kernel: `passive` at 70, 90, 95 and 100 °C, `critical`
(shutdown) at 110 °C. The passive points are where the kernel can start slowing
the CPU.

Clocks were logged every 2 s during the repeat 1.5B run:

| During inference | Samples | Slower cluster (max 1416 MHz) | Faster cluster (max 1800 MHz) |
|---|---:|---:|---:|
| Below 90 °C | 10 | 1327 MHz avg | 1675 MHz avg |
| 90 °C and up | 19 | 1211 MHz avg | 1352 MHz avg |

It went from 64 °C to 91 °C in about 14 seconds. The faster cluster averaged
about 19% lower once hot, and fell to 1008 MHz late in the run. That is strong
evidence of thermal throttling. Clocks also vary with the governor, so a rerun
with a heatsink is still needed to show how much speed it costs.

Avoid long all-core jobs on this board until it has cooling.

---

## Local LLM test (Oktin, 2026-12-29)

[Oktin](https://github.com/oktin-labs/oktin) v0.1.4.1, prebuilt
`oktin-linux-aarch64-musl`, CPU only, q4, 3 runs each at `nice -n 10`, with
TelltaleDNS and Technitium still running. The author wanted results from
boards with 8 GB or less, and had no ARM hardware to test on.

| | SmolLM2-135M | Qwen2.5-1.5B | Qwen2.5-1.5B (receipt run) |
|---|---:|---:|---:|
| Median decode | 26.98 tok/s | 4.09 tok/s | 4.04 tok/s |
| Avg time to first token | 0.71 s | 4.42 s | 4.71 s |
| Peak RSS | 90 MB | 891 MB | 840 MB |
| Load from microSD | 3.9 s | 87 s | **112 s** |
| Q8B decode, for comparison | 156.95 tok/s | 24.39 tok/s | 24.39 tok/s |

These are probably low because of the heat (see above). Memory is not the limit: a
1.5B model fits easily next to the DNS services, but about 4 tok/s is slow for
chat.

**Findings for upstream:**

- The small-board RAM reserve works: 3483 MB available minus a 977 MB reserve
  gave the expected 2506 MB budget (receipt run: 3470 gave 2493).
- The low-memory load check only uses its 512 MB floor at 4096 MB total or
  more. This 4 GB board reports 3909 MB, so it gets the 256 MB floor.
- The 1.5B model took 87 s and then 112 s to load. The default startup timeout
  is 120 s, so it only just fits. For slow cards: `export OKTIN_DAEMON_START_TIMEOUT_SECS=600`.
- The bandwidth probe reported 0.52 and 0.66 GB/s; 4.09 tok/s implies about 3.5 GB/s.

Q8B results, commands and safety review:
[q8b-notes](https://github.com/kaerka/q8b-notes/blob/main/docs/05-llm-inference.md).

- [x] Run `verify_hardware.sh` while logging clocks
- [x] File the upstream receipt: [oktin-labs/oktin#97](https://github.com/oktin-labs/oktin/issues/97)
- [ ] Repeat after adding a heatsink

---

## Practical Conclusions

### Keep using A5E if
- Armbian boots this 4 GB board **and** exposes both NICs — **met** on
  `6.18.67-current-sunxi64` with held U-Boot from trunk.68
- Next: copper carrier test, then Ansible/`project-netpi`, Docker, lean SD writes

### Box A5E again if
- Copper/link or long-term package churn re-breaks dual NIC / Wi‑Fi after the
  `current-sunxi64` move, and fixing it costs more than VF2 bring-up

### Then do instead
- **VisionFive 2** on the same tray: dual GbE + NVMe + ArgusOS long-term
- Keep **netpi-01** (Pi 4) on TelltaleDNS until the dual-NIC host is real

---

## Final Verdict

> Silicon: good (dual GbE, Wi-Fi, low power, 4 GB).  
> Radxa OS: still a noisy BSP desktop — hardware existence proof only.  
> Armbian path that works on this 4 GB SKU: **trunk.68 userspace + held U-Boot
> + `linux-*-current-sunxi64` 6.18.67**. Imager/Nov SPL still hangs; stock
> trunk.68 `edge-sun55iw3` 6.16 still lacks working eth1. After the bump:
> **`end0` + `end1` + `wlan0`**, and **HDMI console** too.
>
> Significant learning is **not** “avoid every Radxa/Allwinner chipset.” It is:
> pin bootloaders separately from kernels; the apt family name can move
> (`sun55iw3` → `sunxi64`); DKMS Wi‑Fi must be rebuilt across that jump.
>
> **Copper gate cleared (2026-12-11):** both ports 1 GbE full duplex.
> **iperf cleared:** both ports ~wire-rate as 1G endpoints (see below).
> Remaining before production-adjacent DNS: soak + point DHCP at `.2`+`.3`;
> Technitium on `.4` still later.

---

## Early addressing plan — netpi-02 (A5E)

Hostname intent: **`netpi-02`**. Both copper ports stay on the **internal**
`192.168.50.0/24` LAN for now (larger dual-homed / edge plans later).
Throughput per port is measured (below); soak / DHCP dual-DNS still open.

| Address | Host / IF role | Services (intent) |
|---|---|---|
| `192.168.50.2` | **netpi-01** (Pi 4) — existing | TelltaleDNS cluster **`home` primary** |
| `192.168.50.3` | **netpi-02** `end0` | TelltaleDNS cluster **`home` replica** (eligible); iperf3; **default GW** |
| `192.168.50.4` | **netpi-02** `end1` | [Technitium](https://technitium.com/dns/) authoritative for `homelab.kaerka.com`; DHCP **future**; iperf3 |
| `192.168.50.220` | netpi-02 `wlan0` | Rescue SSH (DHCP); secondary default metric 600 |

Notes:

- **Applied (netplan → networkd, 2026-12-11):** statics as above. One useful
  default via `end0` metric 100. **wlan0:** keep address for rescue SSH, but
  **do not install DHCP routes** (`UseRoutes=false` / `RoutesToDNS=false` via
  networkd drop-in). A DHCP `/32` host route to netpi-01 (`.2`) via `wlan0`
  was sending A5E→Pi iperf reverse over Wi‑Fi (~0.12 Gbit/s). After the fix,
  that path is copper again (~0.90 Gbit/s).
- Stack is **netplan**, not NetworkManager (`nmtui` N/A unless NM is installed).
  Armbian catch-all `10-dhcp-all-interfaces.yaml` (`match: e*`) must stay
  disabled/narrowed so it doesn’t re-DHCP the copper ports.
- Same L2 for both IPs is intentional for this phase: two service endpoints,
  not a router.
- Telltale cluster (2026-12-11): shared config from primary; per-node DNS
  listeners stay `.2:53` / `.3:53`. Cluster mTLS on `:8443`. Technitium on
  `.4` still separate later — don’t collide with those binds.
### Throughput (iperf3, 2026-12-11)

Matrix runner: `project-netpi/scripts/iperf/` →
`results/20261211T144231Z/` (+ `diag-20261211T145657Z/` after the wlan0
route fix). TCP, 30 s. Mercury is `192.168.50.10` @ 10G via the router
(not the local 24p switch).

| Path | Forward | Reverse | Notes |
|---|---:|---:|---|
| mercury → A5E `.3` (`end0`) | **0.94** | 0.88–0.89 | P1 and P4 same ceiling |
| mercury → A5E `.4` (`end1`) | **0.94** | 0.89 | Matches end0 |
| mercury → Pi `.2` | **0.94** | **0.94** | Symmetric baseline |
| Pi `.2` → A5E `.3` / `.4` | **0.94** | **~0.12 → ~0.90** | Reverse was Wi‑Fi host-route; fixed |

Gbit/s rounded from `summary.tsv` / diag JSON. Both A5E copper ports are
fine 1G endpoints; no need for more iperf before DHCP dual-DNS / soak unless
something regresses after a reboot (re-check `ip route get 192.168.50.2`
stays on `end0`, not `wlan0`).

### Hardware reminder
1. 8-core arm64 (A55)
2. 4 GB RAM
3. microSD + optional M.2 2230 NVMe (skipped)
4. Built-in Wi-Fi (SDIO)
5. CSI MIPI (poor clean-OS story)
6. 4K VPU on paper
7. Small, ~5 V / few watts
8. Serial console (required for recovery); HDMI OK on 6.18 current
9. Dual 1GbE, one with PoE header support
