---
title: "NASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-N: Which NAS Motherboard Is Best for a DIY NAS?"
lang: "en"
slug: "nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas"
canonical_url: "https://www.nasboost.com/nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas/"
tags: ["DIY NAS", "hardware selection", "home lab", "NAS", "NAS motherboard"]
---

## 1. Introduction: Choosing a NAS Motherboard for a Home NAS

This NASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-N comparison focuses on one scenario: a **home NAS**. That means 4–8 bays, file sharing and backups, a Plex or Jellyfin library, a few Docker containers and perhaps one or two lightweight VMs, running 24/7. Enterprise rack servers, heavy virtualization clusters and local AI training are out of scope because their power, cooling, noise and budget trade-offs are very different.

The four platforms and their base prices:

- [**NasBoost M13-N**](https://www.nasboost.com/product/nasboost-m13-n-nas-motherboard-itx/) — Intel N150, 6 SATA with hot-swap, dual 2.5GbE, DDR4 SO-DIMM, Mini-ITX, cooler included. **US$248.98**.
- [**CWWK M8 (N150)**](https://cwwk.com/products/nas-storage-cwwk-nas-motherboard-m8) — Intel N150, 8 SATA via 2× SFF-8643, dual 2.5GbE plus onboard 10GbE, DDR5 SO-DIMM. **US$340.62**.
- [**CWWK Q670 Plus**](https://www.cwwkipc.com/product/nas-storage/nas-motherboard/nas-b-q670-plus/) — LGA1700 Q670 platform, 8 native SATA, three M.2, dual-channel DDR5, PCIe 5.0 x16. **US$248.38**.
- [**NASBOOST C246-N**](https://www.nasboost.com/product/nasboost-c246-n-nas-motherboard-itx/) — LGA1151 C246 platform, 8 native SATA, three M.2 PCIe 3.0 x4, DDR4 ECC, 3× 2.5GbE plus 1GbE vPro, PCIe 3.0 x16 with bifurcation. **US$158.98**.

**Price note:** Prices are base USD prices at the time of publication; taxes and shipping are calculated at checkout.

**Short answer:** The **NasBoost M13-N** is the best fit for most low-power 6-bay home NAS builds. Choose the **CWWK M8 (N150)** for 8 bays with onboard 10GbE, the **NASBOOST C246-N** for 8-bay ECC value and expansion, and the **CWWK Q670 Plus** for maximum performance and long-term upgrade headroom.

![NasBoost M13-N N150 6-bay NAS motherboard](https://www.nasboost.com/wp-content/uploads/MI13-N_main1.png)

NasBoost M13-N: Intel N150 Mini-ITX NAS motherboard with 6× SATA, dual 2.5GbE and DDR4 SO-DIMM.

## 2. NAS Motherboard Specifications Compared

| Feature            | NasBoost M13-N                                            | CWWK M8 (N150)                                            | CWWK Q670 Plus                                | NASBOOST C246-N                                                     |
|--------------------|-----------------------------------------------------------|-----------------------------------------------------------|-----------------------------------------------|---------------------------------------------------------------------|
| **Board price**    | **US$248.98**                                             | **US$340.62**                                             | **US$248.38**                                 | **US$158.98**                                                       |
| **CPU**            | Intel N150, 4C/4T, up to 3.6GHz                           | Intel N150, 4C/4T, up to 3.6GHz                           | LGA1700, Intel 12th/13th/14th Gen, Q670       | LGA1151, Xeon E-2100/E-2200, 8th/9th Gen Core/Pentium/Celeron, C246 |
| **CPU power**      | 6W TDP                                                    | 6W TDP                                                    | 65W recommended, up to 125W                   | Depends on CPU; low-power T-series recommended                      |
| **Memory**         | 1× DDR4 SO-DIMM, max 32GB, single channel                 | 1× DDR5 SO-DIMM 4800, max 48GB per manual, single channel | 2× DDR5 U-DIMM, dual channel, max 96GB        | 2× DDR4 UDIMM, ECC/non-ECC, dual channel, max 64GB                  |
| **SATA**           | 6× SATA 3.0 (1 native + 5 via JMB585), hot-swap supported | 8× SATA 3.0 via 2× SFF-8643                               | 8× native SATA 3.0                            | 8× native SATA 3.0                                                  |
| **M.2 NVMe**       | 2× M.2 NVMe, PCIe 3.0 x1                                  | 2× M.2 2280 NVMe, PCIe 3.0 x1                             | 3× M.2: 2× PCIe 4.0 x4 + 1× PCIe 3.0 x4       | 3× M.2 2280 NVMe, PCIe 3.0 x4                                       |
| **Network**        | 2× Intel i226-V 2.5GbE                                    | 2× Intel i226-V 2.5GbE + 1× 10GbE                         | 2× Intel i226-V/i226-LM 2.5GbE, vPro          | 3× Intel i226-V 2.5GbE + 1× Intel i219-LM 1GbE, vPro                |
| **PCIe expansion** | 1× PCIe 3.0 x4 open-ended, x2 signal                      | 1× PCIe x1, shared with M.2 E Key WiFi                    | 1× PCIe 5.0 x16                               | 1× PCIe 3.0 x16, bifurcation support                                |
| **Display**        | HDMI 2.0 + DP 1.2, 4K@60Hz                                | HDMI + DP, 4K@60Hz                                        | HDMI 2.0 + DP 1.4, 4K@60Hz                    | 2× HDMI                                                             |
| **Fan headers**    | 3× 4-pin: 1 CPU + 2 SYS                                   | 1 CPU + 1 SYS                                             | 1 CPU + 1 SYS                                 | 3× 4-pin: 1 CPU + 2 SYS                                             |
| **Power**          | ATX 24+4                                                  | ATX per manual                                            | ATX 24+8, 500W+ recommended for 8 drives      | ATX 24+4                                                            |
| **Cooler**         | 115X, included                                            | Verify cooler bundle                                      | 115X/1700, CPU and cooler not included        | 115X, CPU and cooler not included                                   |
| **Form factor**    | Mini-ITX, 17×17cm                                         | Mini-ITX, 170×170mm per manual                            | Mini-ITX, 17×17cm                             | Mini-ITX, 17×17cm                                                   |
| **OS support**     | TrueNAS, Unraid, OMV, Proxmox, ESXi, Linux, fnOS, Windows | TrueNAS, Unraid, OMV, PVE, Windows, Linux; UEFI only      | TrueNAS, Unraid, OMV, Proxmox, Linux, Windows | Windows, Synology, Unraid, TrueNAS, PVE, ESXi, Linux, fnOS          |

**Key takeaway:** The M13-N is the simplest Mini ITX NAS motherboard for 4–6 bays, with DDR4 memory and a bundled cooler keeping total cost low. The CWWK M8 NAS motherboard is the only option with onboard 10GbE, but costs the most and uses DDR5 plus breakout cables. The CWWK Q670 NAS motherboard delivers the strongest performance and expansion, while the C246-N offers the lowest board price with 8 native SATA, ECC and PCIe bifurcation. CWWK specifications follow the official [CWWK M8 manual](https://www.cwwkipc.com/wp-content/uploads/2026/03/CWWK-NAS-B-M8-White-10GbE-8-Bay-NAS-Motherboard-User-BIOS-Manual.pdf) and [CWWK Q670 Plus manual](https://www.cwwkipc.com/wp-content/uploads/2026/04/CWWK-NAS-B-Q670-Plus.pdf); verify the exact listing revision before purchase.

## 3. CPU Performance and Power Efficiency

The M13-N and M8 use the [**Intel N150**](https://www.intel.com/content/www/us/en/products/sku/236846/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html) (4 cores / 4 threads), a low-power processor built for always-on systems. The **Q670 Plus** uses LGA1700 desktop CPUs, the performance ceiling of this group. The **C246-N** uses LGA1151 and supports Xeon E-2100/E-2200 and 8th/9th Gen Core; actual performance and power depend on the CPU, so a T-series model such as an i5-8500T is a sensible 24/7 choice.

### What workload fits each platform?

- **File sharing / SMB / NFS:** All four are ample; network and disks are the bottleneck.
- **Plex / Jellyfin:** N150 supports 4K hardware transcoding. The C246-N supports Quick Sync with an 8th/9th Gen CPU that has an iGPU; the Q670 Plus needs a non-F CPU with integrated graphics.
- **Docker and light services:** M13-N and M8 handle Pi-hole, Immich, Home Assistant, Nextcloud and backup tools comfortably with enough RAM.
- **Virtualization:** M13-N and M8 suit a few light VMs. C246-N is a good mid-range Proxmox/ECC platform; Q670 Plus is best for multiple VMs and databases.
- **Heavy workloads:** Compiling, CAD, local AI inference and many concurrent VMs belong on the Q670 Plus, with C246-N as the next step.

If you are looking for the **best N150 NAS motherboard** for a low-power home server, the N150 boards are the right class — but a 6W CPU TDP is not whole-system power. Idle draw also depends on NICs, memory, drives, fans and PSU.

## 4. Storage Expansion: 6 SATA vs 8 SATA

### Six SATA ports vs eight SATA ports

- **M13-N:** 6× SATA 3.0 (1 native + 5 via JMB585), **SATA hot-swap supported**, direct connectors, no breakout cables. Ideal for a **6 SATA NAS motherboard** build with 4–6 bays.
- **M8:** 8× SATA 3.0 via 2× SFF-8643; requires two SFF-8643-to-4×SATA cables, adding cost and cable clutter.
- **Q670 Plus:** 8× native SATA 3.0 with direct connectors — the cleanest 8-bay layout.
- **C246-N:** 8× native SATA 3.0 at the lowest board price, making it a strong **8 SATA NAS motherboard** value choice.

### M.2 NVMe and SATA layout

- **M13-N:** 2× M.2 NVMe at PCIe 3.0 x1 — boot drives, mirrored system drives or light cache.
- **M8:** 2× M.2 2280 NVMe at PCIe 3.0 x1 — system pool or limited cache.
- **Q670 Plus:** 3× M.2, two at PCIe 4.0 x4 and one at PCIe 3.0 x4 — fastest NVMe platform here.
- **C246-N:** 3× M.2 2280 NVMe at PCIe 3.0 x4 — more M.2 bandwidth and slots than M13-N or M8 at a much lower board price than Q670 Plus.

For RAID, ZFS and Unraid, the M13-N has no hardware RAID and relies on software RAID; its JMB585 works well with Linux-based NAS systems and supports hot-swap. The C246-N's ECC support and 8 native SATA are ideal for TrueNAS/ZFS and 8-bay Unraid builds. The Q670 Plus suits fast NVMe pools and virtualization, while the M8 fits 8-bay 10GbE builds with limited PCIe expansion.

**Which board for 4–8 bays?** 4–6 bays with low power and low total cost: M13-N. 8 bays with onboard 10GbE: M8. 8 bays with native SATA and ECC value: C246-N. 8 bays with the fastest NVMe and desktop performance: Q670 Plus. If you already need 8 drives, the 6-SATA M13-N is the wrong starting point.

## 5. Network Connectivity: 2.5GbE vs 10GbE

### 2.5GbE vs 10GbE NAS: what changes in practice?

- **M13-N:** Dual 2.5GbE. A single 10GbE NIC can be added via the PCIe x2 slot, using the only PCIe slot.
- **M8:** Dual 2.5GbE plus onboard 10GbE — the simplest route to a 10GbE NAS.
- **Q670 Plus:** Dual 2.5GbE including vPro; 10G/25G NIC possible via PCIe 5.0 x16.
- **C246-N:** 3× 2.5GbE plus a 1GbE vPro management port; 10G/40G NIC possible via PCIe 3.0 x16, but still one full-size slot.

2.5GbE gives roughly 312MB/s in practice; 10GbE gives roughly 1.25GB/s. Dual 2.5GbE is useful for redundancy, separate management/storage networks or link aggregation, but aggregation does not give one client 5GbE. For most home users 2.5GbE is enough. Choose 10GbE when you already have a 10GbE switch and client, edit video on the NAS, run NVMe or fast RAID arrays, back up server-to-NAS frequently, or have multiple heavy users.

Upgrades: M13-N's PCIe 3.0 x2 slot fits a single 10GbE NIC but then blocks an HBA. M8 already has 10GbE; its PCIe x1 is shared with the M.2 E Key WiFi slot and only suits low-bandwidth cards. Q670 Plus and C246-N both have a full-size x16 slot for a 10G NIC or HBA, but only one slot.

**M8 driver note:** CWWK states the onboard 10GbE controller has no official FreeBSD driver support, which affects TrueNAS CORE. Use Linux-based TrueNAS SCALE, Proxmox or Unraid, check kernel/switch compatibility, and use Cat6A or Cat7 cable for stable 10GBase-T.

## 6. Memory Support and Upgradeability

- **M13-N:** 1× DDR4 SO-DIMM, max 32GB, single channel.
- **M8:** 1× DDR5 SO-DIMM, max 48GB per manual, single channel.
- **Q670 Plus:** 2× DDR5 U-DIMM, max 96GB, dual channel.
- **C246-N:** 2× DDR4 UDIMM, ECC/non-ECC, max 64GB, dual channel.

**The DDR4 cost advantage matters in a home NAS.** M13-N uses cheaper DDR4 SO-DIMM and C246-N uses cheaper DDR4 UDIMM, while M8 uses DDR5 SO-DIMM and Q670 Plus uses two DDR5 U-DIMMs. The M13-N's DDR4 memory, bundled cooler and direct SATA keep a 4–6 bay build affordable. The C246-N adds dual-channel DDR4 and optional ECC for TrueNAS/ZFS without DDR5 prices. The M8 has more memory bandwidth but higher cost and remains single-channel. The Q670 Plus has the best memory subsystem (96GB dual channel) but the highest memory cost.

**Capacity guidance:** 32GB is fine for a small 4–6 bay NAS, Plex and several containers. 48GB helps on M8 but check the exact revision — some CWWK pages list 32GB while the manual lists 48GB. 64GB ECC on C246-N is a strong TrueNAS/ZFS value point. 96GB dual-channel on Q670 Plus suits Proxmox, multiple VMs and databases.

## 7. PCIe Expansion and Future Upgrades

M13-N uses PCIe 3.0 with an x2 signal on an open-ended x4 slot — enough for one 10GbE NIC or a modest SATA card, not a high-bandwidth platform. M8 has only a PCIe x1 slot shared with M.2 E Key WiFi. Q670 Plus offers PCIe 5.0 x16, the most future-proof option. C246-N combines a PCIe 3.0 x16 slot with bifurcation support.

The **C246-N** can add up to three extra NVMe drives with a compatible bifurcation adapter and BIOS split mode, or accept a 10G/40G NIC or GPU. NasBoost offers the [NasBoost CP4M-P NVMe expansion card](https://www.nasboost.com/product/nasboost-cp4m-p-pcie-to-m-2-expansion-card/) and [NasBoost CP8S-12G SAS HBA](https://www.nasboost.com/product/nasboost-cp8s-12g-lsi-3008-it-mode-hba-card/). Because there is only one PCIe slot, you can use one card at a time; actual NVMe detection depends on the BIOS bifurcation mode.

For HBA expansion: M13-N can physically take an HBA but is capped at x2 and loses its only slot. M8's x1 is too limited for a high-performance HBA. Q670 Plus and C246-N are the best expansion platforms, both with 8 native SATA and a full-size x16 slot. Long-term flexibility ranks: Q670 Plus first, C246-N best value, M13-N intentionally simple, M8 specialized around 8 SATA + 10GbE.

## 8. Power Consumption and 24/7 Operating Costs

Idle power matters most for a 24/7 NAS. The M13-N (N150, dual 2.5GbE, 6 SATA, DDR4) is expected to have the lowest idle draw; measured data will be added after testing. The M8 uses the same N150 but adds onboard 10GbE, 8 SATA circuitry and DDR5, so expect higher idle power. The Q670 Plus is a desktop platform and the highest power class; use a T-series CPU. The C246-N depends on CPU — a 35W T-series works for 24/7, but older platforms usually idle higher than N150, so enable C-state and ASPM in BIOS.

For a low power NAS motherboard, idle and light-load consumption dominate the annual bill; 3.5-inch HDDs are a major variable. Full-load power matters for transcoding, backups, parity checks and VMs.

**Annual kWh = average watts × 24 × 365 ÷ 1000**

| Average system power | kWh per year | Annual cost at €0.30/kWh |
|----------------------|--------------|--------------------------|
| 10W                  | 87.6 kWh     | €26.28                   |
| 20W                  | 175.2 kWh    | €52.56                   |
| 40W                  | 350.4 kWh    | €105.12                  |
| 60W                  | 525.6 kWh    | €157.68                  |
| 80W                  | 700.8 kWh    | €210.24                  |

Assumes 24/7 operation, average power including drives, and €0.30/kWh. Replace with your tariff.

**24/7 pick:** minimum power and cost — M13-N; 8 bays with onboard 10GbE — M8; ECC and expansion with low-power CPU — C246-N; heavy workloads — Q670 Plus with a T-series CPU.

## 9. NAS Operating System Compatibility

- **TrueNAS SCALE:** All four work. C246-N's ECC and 8 native SATA suit ZFS; Q670 Plus benefits from a recent kernel; N150 iGPU handles transcoding on M13-N/M8 (verify kernel support); Q670 Plus needs a CPU with iGPU for transcoding.
- **Unraid:** All four work. M13-N's JMB585 supports hot-swap; C246-N's 8 native SATA suit 8-bay arrays; verify all 8 SATA ports on M8; Q670 Plus needs no breakout cables.
- **OpenMediaVault:** All four supported. Check kernel driver support for M8's 10GbE; use a recent kernel on Q670 Plus for 12th–14th Gen graphics.
- **Proxmox VE:** Q670 Plus is strongest; C246-N is a strong value ECC/Proxmox platform; M13-N and M8 are for light workloads.

**Compatibility notes:** Intel i226-V is widely supported in modern Linux/Windows. M8 boots UEFI only (use GPT) and has no official FreeBSD driver for onboard 10GbE. C246-N vPro requires a compatible CPU (e.g., i5-8500/i7-8700 or Xeon E); Q670 Plus vPro requires an i5-1x500+ with iGPU (not F-series). On N150 boards, check VT-d, Wake-on-LAN, auto power-on and fan control in BIOS.

## 10. Total Cost of Building a DIY NAS

Compare full build cost, not just board price:

| Cost item         | NasBoost M13-N               | CWWK M8 (N150)                | CWWK Q670 Plus                     | NASBOOST C246-N                         |
|-------------------|------------------------------|-------------------------------|------------------------------------|-----------------------------------------|
| **Motherboard**   | **US$248.98**                | **US$340.62**                 | **US$248.38**                      | **US$158.98**                           |
| **CPU**           | Soldered N150                | Soldered N150                 | LGA1700 CPU required               | LGA1151 CPU required                    |
| **Cooler**        | Included                     | Verify bundle                 | Required, not included             | Required, not included                  |
| **Memory**        | 1× DDR4 SO-DIMM, lowest cost | 1× DDR5 SO-DIMM, higher cost  | 2× DDR5 U-DIMM, highest cost       | 2× DDR4 UDIMM, ECC optional, lower cost |
| **SATA cables**   | Direct, no breakout          | 2× SFF-8643 breakout cables   | Direct, no breakout                | Direct, no breakout                     |
| **10GbE**         | NIC optional                 | Onboard 10GbE                 | NIC optional                       | NIC optional, x16 slot available        |
| **Power supply**  | Standard ATX                 | ATX, verify revision          | ATX 24+8, 500W+ for 8 drives       | ATX 24+4                                |
| **Cost position** | Lowest for 4–6 bay low-power | Higher: board + DDR5 + cables | Highest for high-performance 8-bay | Strong value for 8-bay ECC              |

- **M13-N:** US$248.98 + included cooler + cheap DDR4 SO-DIMM + no SATA breakout cables = best total-cost position for a 4–6 bay low-power NAS.
- **M8:** US$340.62 board plus DDR5 and two SFF-8643 cables. Worth it only if you need 8 bays and onboard 10GbE.
- **Q670 Plus:** US$248.38 board looks close to M13-N, but CPU, cooler, two DDR5 U-DIMMs and a larger PSU make the total much higher. For performance and expansion.
- **C246-N:** US$158.98 board with 8 native SATA, three PCIe 3.0 x4 M.2 slots, ECC DDR4 and PCIe bifurcation. After adding CPU/cooler, cheap DDR4 and optional low-power T-series CPUs make it a strong-value 8-bay ECC platform. CP2M/CP4M cards are optional extras.

Also budget for a 10GbE switch, Cat6A/Cat7 cable, HBA, drive trays/backplanes and 3–5 years of electricity.

## 11. Which NAS Motherboard Should You Choose?

### Best for a low-power, low-total-cost home NAS

**NasBoost M13-N** — N150, 6 SATA with hot-swap, dual 2.5GbE, DDR4 SO-DIMM, bundled cooler and 17×17cm Mini-ITX. Ideal for a quiet 4–6 bay TrueNAS SCALE, Unraid or OMV system.

### Best for an 8-bay NAS

**C246-N** for 8 native SATA, ECC and high value; **M8 (N150)** for 8 bays with onboard 10GbE and low power; **Q670 Plus** for 8 bays with the fastest NVMe and desktop performance. The M13-N is not suitable for 8 bays.

### Best for 10GbE networking

**M8** is the simplest with onboard 10GbE. For a 6-bay case that only needs 10GbE, **M13-N + 10GbE NIC** is budget-friendly. For 10G/40G plus ECC and 8 native SATA, **C246-N** is the value base. For 10G/25G plus desktop performance and PCIe bandwidth, **Q670 Plus**.

### Best for virtualization and HomeLab

**Q670 Plus** is strongest for Proxmox and multiple VMs. **C246-N** is a cost-effective ECC Proxmox/TrueNAS platform with 64GB dual-channel DDR4 and PCIe x16. M13-N and M8 suit light Docker and a few VMs.

### Best for long-term expandability

**Q670 Plus**: CPU options, 96GB RAM, three M.2 and PCIe 5.0 x16. **C246-N**: exceptional value expansion with 8 native SATA, three M.2 x4, ECC and PCIe x16 bifurcation. M13-N is capped at 6 SATA / 32GB / one x2 slot; M8 is specialized around 8 SATA + 10GbE.

## 12. Final Verdict

### Overall comparison

- **NasBoost M13-N:** Best balance of low power, low total cost and 6-bay dual 2.5GbE. Pros: US$248.98, cheap DDR4, included cooler, SATA hot-swap, 3 fan headers, 115X cooler support. Cons: 5 of 6 SATA ports via JMB585, 32GB single-channel DDR4, M.2 at PCIe 3.0 x1, one PCIe x2 slot, no onboard 10GbE.
- **CWWK M8 (N150):** Best 8-bay + 10GbE + low-power combo. Pros: onboard 10GbE, dual 2.5GbE, 8 SATA. Cons: US$340.62, DDR5 cost, SFF-8643 cables, PCIe x1 shared with WiFi, no official FreeBSD 10GbE driver.
- **CWWK Q670 Plus:** Best performance and expansion. Pros: US$248.38, 8 native SATA, three M.2, dual-channel DDR5 up to 96GB, PCIe 5.0 x16, vPro. Cons: CPU, cooler and DDR5 required; high total cost and power; only two fan headers.
- **NASBOOST C246-N:** Best-value 8-bay/ECC/expansion platform. Pros: US$158.98, 8 native SATA, three M.2 PCIe 3.0 x4, DDR4 ECC up to 64GB, 3× 2.5GbE plus vPro 1GbE, PCIe 3.0 x16 bifurcation, 3 fan headers. Cons: CPU and cooler required, older LGA1151, power depends on CPU, one PCIe slot, NVMe expansion limited by BIOS split modes.

### Final buying recommendations

- **Buy M13-N:** 4–6 bays, low power and low total cost, DDR4 advantage and bundled cooler.
- **Buy M8:** must have 8 bays, onboard 10GbE and low-power N150, and accept higher cost, DDR5 and SFF-8643 cables.
- **Buy Q670 Plus:** need 8 native SATA, fast NVMe, dual-channel DDR5, desktop CPU and long-term Proxmox expansion.
- **Buy C246-N:** need 8 bays, ECC, three M.2 x4 slots and low board price, and will pair it with a low-power LGA1151 CPU and cooler.
- **Avoid M13-N:** if you need 8 drives, heavy virtualization or 64GB+ RAM.
- **Avoid M8:** if you are budget-sensitive, need a high-performance HBA or more PCIe expansion.
- **Avoid Q670 Plus:** if minimum electricity use and lowest total cost are your main goals.
- **Avoid C246-N:** if you do not want to source a CPU and cooler, or want a current-generation platform.

For most low-power 6-bay home NAS builds, the M13-N is the right-sized platform; for 8-bay 10GbE, the M8 is the specialized choice; for 8-bay ECC value, the C246-N is compelling; and for maximum performance and expansion, the Q670 Plus is the step up. In short, the **best DIY NAS motherboard** is the one that matches your drive count, network, ECC needs, software stack and total budget. For workload-based selection advice, see our guide on [how to choose a NAS motherboard by workload](https://www.nasboost.com/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/).
