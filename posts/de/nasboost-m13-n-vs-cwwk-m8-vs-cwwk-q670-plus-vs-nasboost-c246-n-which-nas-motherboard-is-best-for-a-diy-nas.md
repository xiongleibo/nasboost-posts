---
title: "NASBOOST M13-N vs. CWWK M8 vs. CWWK Q670 Plus vs. NASBOOST C246-N: Welches NAS-Mainboard ist ideal für ein DIY-NAS?"
lang: "de"
slug: "nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas"
canonical_url: "https://www.nasboost.com/de/nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas/"
tags: ["DIY-NAS", "Hardware-Auswahl", "Homelab", "NAS", "NAS-Mainboard"]
---

## 1. Einleitung: NAS-Mainboard für den Heimgebrauch

Dieser Vergleich von NASBOOST M13-N vs. CWWK M8 vs. CWWK Q670 Plus vs. NASBOOST C246-N konzentriert sich auf ein Szenario: ein **Home-NAS** mit 4–8 Laufwerksplätzen für Dateifreigabe, Backups, Plex/Jellyfin, einige Docker-Container und ein bis zwei leichte VMs im 24/7-Betrieb. Enterprise-Racks, schwere Virtualisierung und lokale KI sind nicht Gegenstand dieses Ratgebers.

- [**NasBoost M13-N**](https://www.nasboost.com/de/product/nasboost-m13-n-nas-motherboard-itx/) — Intel N150, 6× SATA mit Hot-Swap, dual 2,5GbE, DDR4 SO-DIMM, Mini-ITX, Kühler enthalten. **248,98 US$**.
- [**CWWK M8 (N150)**](https://cwwk.com/products/nas-storage-cwwk-nas-motherboard-m8) — Intel N150, 8× SATA über 2× SFF-8643, dual 2,5GbE plus 10GbE onboard, DDR5 SO-DIMM. **340,62 US$**.
- [**CWWK Q670 Plus**](https://www.cwwkipc.com/product/nas-storage/nas-motherboard/nas-b-q670-plus/) — LGA1700/Q670, 8× native SATA, drei M.2, Dual-Channel-DDR5, PCIe 5.0 x16. **248,38 US$**.
- [**NASBOOST C246-N**](https://www.nasboost.com/de/product/nasboost-c246-n-nas-motherboard-itx/) — LGA1151/C246, 8× native SATA, drei M.2 mit PCIe 3.0 x4, DDR4-ECC, 3× 2,5GbE plus 1GbE vPro, PCIe 3.0 x16 mit Bifurcation. **158,98 US$**.

**Preishinweis:** Die Preise sind Basispreise in US-Dollar zum Veröffentlichungszeitpunkt; Steuern und Versand werden an der Kasse berechnet.

**Kurzantwort:** Für die meisten stromsparenden 6-Bay-Home-NAS ist das **NasBoost M13-N** die beste Wahl. Für 8 Laufwerke mit 10GbE onboard nimm das **CWWK M8 (N150)**, für 8-Bay-ECC-Preis-Leistung und Erweiterbarkeit das **NASBOOST C246-N** und für maximale Leistung sowie langfristige Upgrades das **CWWK Q670 Plus**.

![NasBoost M13-N N150 6-Bay-NAS-Mainboard](https://www.nasboost.com/wp-content/uploads/MI13-N_main1.png)

NasBoost M13-N: Intel-N150-Mini-ITX-NAS-Mainboard mit 6× SATA, dual 2,5GbE und DDR4 SO-DIMM.

## 2. Technische Daten im Vergleich

| Merkmal              | NasBoost M13-N                                            | CWWK M8 (N150)                                                | CWWK Q670 Plus                                | NASBOOST C246-N                                            |
|----------------------|-----------------------------------------------------------|---------------------------------------------------------------|-----------------------------------------------|------------------------------------------------------------|
| **Mainboard-Preis**  | **248,98 US$**                                            | **340,62 US$**                                                | **248,38 US$**                                | **158,98 US$**                                             |
| **CPU**              | Intel N150, 4C/4T, bis 3,6GHz                             | Intel N150, 4C/4T, bis 3,6GHz                                 | LGA1700, Intel 12./13./14. Gen, Q670          | LGA1151, Xeon E-2100/E-2200, Intel Core 8./9. Gen, C246    |
| **CPU-Leistung**     | 6W TDP                                                    | 6W TDP                                                        | 65W empfohlen, bis 125W                       | CPU-abhängig; T-Serie empfohlen                            |
| **RAM**              | 1× DDR4 SO-DIMM, max. 32GB, Single-Channel                | 1× DDR5 SO-DIMM 4800, max. 48GB laut Handbuch, Single-Channel | 2× DDR5 U-DIMM, Dual-Channel, max. 96GB       | 2× DDR4 UDIMM, ECC/non-ECC, Dual-Channel, max. 64GB        |
| **SATA**             | 6× SATA 3.0 (1× nativ + 5× JMB585), Hot-Swap unterstützt  | 8× SATA 3.0 über 2× SFF-8643                                  | 8× native SATA 3.0                            | 8× native SATA 3.0                                         |
| **M.2 NVMe**         | 2× M.2 NVMe, PCIe 3.0 x1                                  | 2× M.2 2280 NVMe, PCIe 3.0 x1                                 | 3× M.2: 2× PCIe 4.0 x4 + 1× PCIe 3.0 x4       | 3× M.2 2280 NVMe, PCIe 3.0 x4                              |
| **Netzwerk**         | 2× Intel i226-V 2,5GbE                                    | 2× Intel i226-V 2,5GbE + 1× 10GbE                             | 2× Intel i226-V/i226-LM 2,5GbE, vPro          | 3× Intel i226-V 2,5GbE + 1× Intel i219-LM 1GbE, vPro       |
| **PCIe**             | 1× PCIe 3.0 x4 offen, x2-Signal                           | 1× PCIe x1, geteilt mit M.2 E-Key-WiFi                        | 1× PCIe 5.0 x16                               | 1× PCIe 3.0 x16, Bifurcation                               |
| **Display**          | HDMI 2.0 + DP 1.2, 4K@60Hz                                | HDMI + DP, 4K@60Hz                                            | HDMI 2.0 + DP 1.4, 4K@60Hz                    | 2× HDMI                                                    |
| **Lüfteranschlüsse** | 3× 4-Pin: 1 CPU + 2 SYS                                   | 1 CPU + 1 SYS                                                 | 1 CPU + 1 SYS                                 | 3× 4-Pin: 1 CPU + 2 SYS                                    |
| **Stromversorgung**  | ATX 24+4                                                  | ATX laut Handbuch                                             | ATX 24+8, 500W+ für 8 Laufwerke empfohlen     | ATX 24+4                                                   |
| **Kühler**           | 115X, enthalten                                           | Lieferumfang prüfen                                           | 115X/1700, CPU und Kühler separat             | 115X, CPU und Kühler separat                               |
| **Formfaktor**       | Mini-ITX, 17×17cm                                         | Mini-ITX, 170×170mm laut Handbuch                             | Mini-ITX, 17×17cm                             | Mini-ITX, 17×17cm                                          |
| **OS-Support**       | TrueNAS, Unraid, OMV, Proxmox, ESXi, Linux, fnOS, Windows | TrueNAS, Unraid, OMV, PVE, Windows, Linux; nur UEFI           | TrueNAS, Unraid, OMV, Proxmox, Linux, Windows | Windows, Synology, Unraid, TrueNAS, PVE, ESXi, Linux, fnOS |

**Kernaussage:** Das M13-N ist das schlankste Mini-ITX-NAS-Mainboard für 4–6 Laufwerke und punktet mit günstigem DDR4 sowie mitgeliefertem Kühler. Das CWWK M8 NAS Mainboard ist die einzige Option mit 10GbE onboard, kostet aber am meisten und benötigt DDR5 plus Breakout-Kabel. Das CWWK Q670 NAS Mainboard bietet die stärkste Leistung und Erweiterung, während das C246-N mit 8× native SATA, ECC und PCIe-Bifurcation den niedrigsten Boardpreis bietet. CWWK-Angaben folgen dem offiziellen [CWWK-M8-Handbuch](https://www.cwwkipc.com/wp-content/uploads/2026/03/CWWK-NAS-B-M8-White-10GbE-8-Bay-NAS-Motherboard-User-BIOS-Manual.pdf) und [CWWK-Q670-Plus-Handbuch](https://www.cwwkipc.com/wp-content/uploads/2026/04/CWWK-NAS-B-Q670-Plus.pdf); prüfe vor dem Kauf die exakte Revision.

## 3. CPU-Leistung und Energieeffizienz

M13-N und M8 nutzen den [**Intel N150**](https://www.intel.com/content/www/us/en/products/sku/236846/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html) (4 Kerne / 4 Threads) für stromsparende Always-on-Systeme. Der Q670 Plus ist die LGA1700-Desktop-Plattform und die Leistungsspitze. Der C246-N nutzt LGA1151 mit Xeon E-2100/E-2200 und Core 8./9. Gen.; für 24/7 empfiehlt sich eine T-Serie wie i5-8500T.

- **Dateifreigabe:** Alle vier sind ausreichend; Netzwerk und Festplatten limitieren.
- **Plex/Jellyfin:** N150 mit 4K-Hardware-Transcoding; C246-N mit Quick Sync (CPU mit iGPU); Q670 Plus nur mit Non-F-CPU.
- **Docker:** M13-N und M8 schaffen typische Container wie Pi-hole, Immich, Home Assistant und Nextcloud bei ausreichend RAM.
- **Virtualisierung:** M13-N/M8 für wenige leichte VMs; C246-N als solide Proxmox/ECC-Plattform; Q670 Plus für mehrere VMs und Datenbanken.
- **Schwere Lasten:** Kompilieren, CAD, lokale KI und viele VMs gehören auf den Q670 Plus.

Die **beste N150-NAS-Mainboard**-Basis für einen stromsparenden Heimserver sind die N150-Boards. 6W CPU-TDP bedeuten aber nicht 6W Gesamtsystem; Idle-Leistung hängt von NICs, RAM, Laufwerken, Lüftern und Netzteil ab.

## 4. Speichererweiterung: 6 SATA vs. 8 SATA

- **M13-N:** 6× SATA 3.0 (1× nativ + 5× JMB585), **SATA-Hot-Swap unterstützt**, direkte Anschlüsse ohne Adapterkabel – ideal als **6-SATA-NAS-Mainboard** für 4–6 Laufwerke.
- **M8:** 8× SATA 3.0 über 2× SFF-8643, zwei Breakout-Kabel nötig.
- **Q670 Plus:** 8× native SATA 3.0 mit Direktanschluss.
- **C246-N:** 8× native SATA 3.0 zum niedrigsten Boardpreis – starkes **8-SATA-NAS-Mainboard** für Preis-Leistung.

<!--THE END-->

- **M13-N:** 2× M.2 NVMe, PCIe 3.0 x1 — Bootlaufwerk, gespiegeltes System oder leichter Cache.
- **M8:** 2× M.2 2280 NVMe, PCIe 3.0 x1 — Systempool oder begrenzter Cache.
- **Q670 Plus:** 3× M.2, 2× PCIe 4.0 x4 + 1× PCIe 3.0 x4 — schnellste NVMe-Plattform.
- **C246-N:** 3× M.2 2280 NVMe, PCIe 3.0 x4 — mehr M.2-Bandbreite und Slots als M13-N/M8 bei deutlich niedrigerem Preis als Q670 Plus.

Für RAID, ZFS und Unraid hat das M13-N kein Hardware-RAID und setzt auf Software-RAID; der JMB585 unterstützt Linux-NAS-Systeme und Hot-Swap. C246-N mit ECC und 8× native SATA ist ideal für TrueNAS/ZFS und 8-Bay-Unraid. Q670 Plus eignet sich für schnelle NVMe-Pools und Virtualisierung, M8 für 8-Bay-10GbE mit begrenzter PCIe-Erweiterung.

**4–8 Bay-Wahl:** 4–6 Bay stromsparend und günstig: M13-N. 8 Bay mit 10GbE onboard: M8. 8 Bay mit native SATA und ECC-Preis-Leistung: C246-N. 8 Bay mit schnellster NVMe und Desktop-Leistung: Q670 Plus. Wer 8 Laufwerke braucht, sollte nicht beim 6-SATA-M13-N starten.

## 5. Netzwerk: 2,5GbE vs. 10GbE

### 2,5GbE vs. 10GbE NAS: Was ändert sich praktisch?

- **M13-N:** Dual 2,5GbE; eine 10GbE-NIC per PCIe-x2-Slot nachrüstbar, belegt den einzigen Slot.
- **M8:** Dual 2,5GbE plus 10GbE onboard – der einfachste Weg zum 10GbE-NAS.
- **Q670 Plus:** Dual 2,5GbE inkl. vPro; 10G/25G-NIC per PCIe 5.0 x16 möglich.
- **C246-N:** 3× 2,5GbE plus 1GbE-vPro-Management; 10G/40G-NIC per PCIe 3.0 x16, aber nur ein Full-Size-Slot.

2,5GbE liefert praktisch rund 312MB/s, 10GbE rund 1,25GB/s. Dual 2,5GbE dient Redundanz, getrennten Netzen oder Link Aggregation, bringt aber einem einzelnen Client kein 5GbE. Für die meisten Heimnutzer reicht 2,5GbE; 10GbE lohnt sich bei 10G-Switch und Client, Video-Editing direkt auf dem NAS, NVMe-/RAID-Arrays, häufige Server-Backups oder mehrere schwere Nutzer.

Upgrade-Hinweis: Der PCIe-3.0-x2-Slot des M13-N reicht für eine einzelne 10GbE-NIC, blockiert dann aber einen HBA. Beim M8 ist PCIe x1 mit M.2-E-Key-WiFi geteilt. Q670 Plus und C246-N bieten einen Full-Size-x16-Slot für 10G-NIC oder HBA, aber nur einen Slot.

**M8-Treiberhinweis:** Laut CWWK hat der onboard 10GbE-Controller keine offizielle FreeBSD-Treiberunterstützung (relevant für TrueNAS CORE). Nutze Linux-basierte Systeme wie TrueNAS SCALE, Proxmox oder Unraid, prüfe Kernel- und Switch-Kompatibilität und verwende Cat6A/Cat7-Kabel für stabiles 10GBase-T.

## 6. Arbeitsspeicher und Aufrüstbarkeit

- **M13-N:** 1× DDR4 SO-DIMM, max. 32GB, Single-Channel.
- **M8:** 1× DDR5 SO-DIMM, max. 48GB laut Handbuch, Single-Channel.
- **Q670 Plus:** 2× DDR5 U-DIMM, max. 96GB, Dual-Channel.
- **C246-N:** 2× DDR4 UDIMM, ECC/non-ECC, max. 64GB, Dual-Channel.

**Der DDR4-Kostenvorteil zählt im Home-NAS.** M13-N nutzt günstigeren DDR4 SO-DIMM, C246-N günstigeren DDR4 UDIMM; M8 nutzt DDR5 SO-DIMM, Q670 Plus zwei DDR5 U-DIMMs. M13-N bleibt mit DDR4, mitgeliefertem Kühler und direkten SATA-Anschlüssen im 4–6-Bay-Budget am günstigsten. C246-N bietet Dual-Channel-DDR4 und optional ECC für TrueNAS/ZFS ohne DDR5-Preise. M8 bleibt Single-Channel mit höheren Speicherkosten; Q670 Plus hat das stärkste Speichersystem, aber die höchsten RAM-Kosten.

**Kapazität:** 32GB reichen für kleines 4–6-Bay-NAS, Plex und einige Container. 48GB helfen beim M8, aber Revision prüfen (manche Seiten nennen 32GB, das Handbuch 48GB). 64GB ECC beim C246-N sind ein starkes TrueNAS/ZFS-Argument. 96GB Dual-Channel beim Q670 Plus eignen sich für Proxmox, mehrere VMs und Datenbanken.

## 7. PCIe-Erweiterung und Zukunftssicherheit

Das M13-N nutzt PCIe 3.0 mit x2-Signal im offenen x4-Slot – genug für eine 10GbE-NIC oder eine einfache SATA-Karte, aber keine High-Bandwidth-Plattform. Das M8 hat nur PCIe x1, geteilt mit M.2-E-Key-WiFi. Der Q670 Plus bietet PCIe 5.0 x16. Das C246-N kombiniert PCIe 3.0 x16 mit Bifurcation.

Das **C246-N** kann mit passendem Bifurcation-Adapter und BIOS-Split-Modus bis zu drei zusätzliche NVMe-Laufwerke aufnehmen oder eine 10G/40G-NIC bzw. GPU. NasBoost bietet die [NasBoost CP4M-P NVMe-Erweiterungskarte](https://www.nasboost.com/de/product/nasboost-cp4m-p-pcie-to-m-2-expansion-card/) und den [NasBoost CP8S-12G SAS-HBA](https://www.nasboost.com/de/product/nasboost-cp8s-12g-lsi-3008-it-mode-hba-card/). Wegen des einzigen PCIe-Slots geht nur eine Karte gleichzeitig; die NVMe-Erkennung hängt vom BIOS-Bifurcation-Modus ab.

## 8. Stromverbrauch und 24/7-Betriebskosten

Im 24/7-Betrieb zählt vor allem der Idle-Verbrauch. Das M13-N (N150, dual 2,5GbE, 6 SATA, DDR4) dürfte am niedrigsten liegen; Messwerte folgen nach dem Test. Das M8 ergänzt 10GbE onboard, 8-SATA-Elektronik und DDR5 und liegt voraussichtlich höher. Der Q670 Plus ist die höchste Leistungsklasse (T-Serie nutzen). Beim C246-N hängt der Verbrauch von der CPU ab; eine 35W-T-Serie ist 24/7-tauglich, ältere Plattformen idlen aber meist höher als N150 – C-State und ASPM im BIOS aktivieren.

**Jahres-kWh = Durchschnittsleistung (W) × 24 × 365 ÷ 1000**

| Durchschnittsleistung | kWh pro Jahr | Kosten/Jahr bei 0,30 €/kWh |
|-----------------------|--------------|----------------------------|
| 10W                   | 87,6 kWh     | 26,28 €                    |
| 20W                   | 175,2 kWh    | 52,56 €                    |
| 40W                   | 350,4 kWh    | 105,12 €                   |
| 60W                   | 525,6 kWh    | 157,68 €                   |
| 80W                   | 700,8 kWh    | 210,24 €                   |

Annahmen: 24/7-Betrieb, Durchschnitt inkl. Laufwerke, 0,30 €/kWh. Eigene Tarife einsetzen.

## 9. Kompatibilität mit NAS-Betriebssystemen

- **TrueNAS SCALE:** Alle vier geeignet. C246-N mit ECC und 8× native SATA für ZFS; Q670 Plus mit neuem Kernel; N150-iGPU für Transcoding bei M13-N/M8; Q670 Plus braucht CPU mit iGPU.
- **Unraid:** Alle vier geeignet. M13-N/JMB585 mit Hot-Swap; C246-N für 8-Bay; beim M8 alle 8 SATA-Ports prüfen; Q670 Plus ohne Adapterkabel.
- **OpenMediaVault:** Alle unterstützt; M8-10GbE-Treiber und neuer Kernel beim Q670 Plus beachten.
- **Proxmox VE:** Q670 Plus am stärksten; C246-N als günstige ECC-Plattform; M13-N/M8 für leichte Lasten.

**Hinweise:** Intel i226-V ist unter modernem Linux/Windows gut unterstützt. Das M8 bootet nur per UEFI (GPT) und hat keinen offiziellen FreeBSD-Treiber für 10GbE. C246-N-vPro benötigt kompatible CPU (z. B. i5-8500/i7-8700, Xeon E); Q670-Plus-vPro benötigt i5-1x500+ mit iGPU (kein F). Bei N150 VT-d, WOL, Auto-Power-on und Lüftersteuerung im BIOS prüfen.

## 10. Gesamtkosten eines DIY-NAS

| Kostenposition     | NasBoost M13-N             | CWWK M8 (N150)                  | CWWK Q670 Plus                  | NASBOOST C246-N                        |
|--------------------|----------------------------|---------------------------------|---------------------------------|----------------------------------------|
| **Mainboard**      | **248,98 US$**             | **340,62 US$**                  | **248,38 US$**                  | **158,98 US$**                         |
| **CPU**            | N150 verlötet              | N150 verlötet                   | LGA1700-CPU nötig               | LGA1151-CPU nötig                      |
| **Kühler**         | Enthalten                  | Lieferumfang prüfen             | Separat                         | Separat                                |
| **RAM**            | 1× DDR4 SO-DIMM, günstig   | 1× DDR5 SO-DIMM, teurer         | 2× DDR5 U-DIMM, am teuersten    | 2× DDR4 UDIMM, ECC optional, günstiger |
| **SATA-Kabel**     | Direkt, keine Adapter      | 2× SFF-8643-Breakout nötig      | Direkt                          | Direkt                                 |
| **10GbE**          | NIC optional               | 10GbE onboard                   | NIC optional                    | NIC optional, x16 frei                 |
| **Netzteil**       | ATX Standard               | ATX, Revision prüfen            | ATX 24+8, 500W+ für 8 Laufwerke | ATX 24+4                               |
| **Kostenposition** | Günstigstes 4–6-Bay-System | Teurer durch Board, DDR5, Kabel | Am teuersten bei 8 Bay/Leistung | Starkes Preis-Leistungs-8-Bay-ECC      |

- **M13-N:** 248,98 US$ + Kühler + günstiges DDR4 + keine Adapterkabel = beste Gesamtkosten für 4–6 Bay.
- **M8:** 340,62 US$ + DDR5 + SFF-8643-Kabel; lohnt nur bei zwingend 8 Bay und 10GbE onboard.
- **Q670 Plus:** 248,38 US$ wirken nah an M13-N, aber CPU, Kühler, zwei DDR5 U-DIMMs und größeres Netzteil machen das Gesamtsystem deutlich teurer.
- **C246-N:** 158,98 US$ + CPU/Kühler, aber günstiges DDR4 und optional ECC; starkes 8-Bay-ECC-Preis-Leistungs-Board. CP2M/CP4M sind optionale Extras.

Zusätzlich 10GbE-Switch, Cat6A/Cat7-Kabel, HBA, Laufwerksschienen und 3–5 Jahre Strom einplanen.

## 11. Welches NAS-Mainboard passt zu dir?

### Stromsparend und günstig

**NasBoost M13-N** — N150, 6 SATA mit Hot-Swap, dual 2,5GbE, DDR4 SO-DIMM, Kühler, 17×17cm Mini-ITX. Ideal für leises 4–6-Bay-NAS mit TrueNAS SCALE, Unraid oder OMV.

### 8-Bay-NAS

**C246-N** für 8× native SATA, ECC und Preis-Leistung; **M8 (N150)** für 8 Bay mit 10GbE onboard und niedriger Leistung; **Q670 Plus** für schnellste NVMe und Desktop-Leistung. Das M13-N hat nur 6 SATA.

### 10GbE

**M8** ist mit onboard 10GbE am einfachsten. Für 6-Bay nur mit 10GbE: **M13-N + 10GbE-NIC**. Für 10G/40G mit ECC und 8× native SATA: **C246-N**. Für 10G/25G und Desktop-Leistung: **Q670 Plus**.

### Virtualisierung/Homelab

**Q670 Plus** für Proxmox und mehrere VMs; **C246-N** als günstige ECC-Plattform mit 64GB Dual-Channel-DDR4 und PCIe x16; M13-N und M8 für leichte Container und wenige VMs.

### Langfristige Erweiterbarkeit

**Q670 Plus**: CPU-Optionen, 96GB RAM, drei M.2, PCIe 5.0 x16. **C246-N**: 8× native SATA, drei M.2 x4, ECC und PCIe-x16-Bifurcation zum kleinen Preis. M13-N endet bei 6 SATA/32GB/einem x2-Slot; M8 ist auf 8 SATA + 10GbE spezialisiert.

## 12. Fazit

- **NasBoost M13-N:** Beste Balance aus niedriger Leistung, niedrigen Gesamtkosten und 6-Bay-Dual-2,5GbE. Pro: 248,98 US$, günstiges DDR4, Kühler, SATA-Hot-Swap, 3 Lüfteranschlüsse. Contra: 5 von 6 SATA über JMB585, 32GB Single-Channel, M.2 PCIe 3.0 x1, ein PCIe-x2-Slot, kein 10GbE onboard.
- **CWWK M8 (N150):** Beste 8-Bay-10GbE-Stromspar-Kombination. Pro: 10GbE onboard, dual 2,5GbE, 8 SATA. Contra: 340,62 US$, DDR5-Kosten, SFF-8643-Kabel, PCIe x1 mit WiFi geteilt, kein offizieller FreeBSD-10GbE-Treiber.
- **CWWK Q670 Plus:** Beste Leistung und Erweiterung. Pro: 248,38 US$, 8× native SATA, drei M.2, Dual-Channel-DDR5 bis 96GB, PCIe 5.0 x16, vPro. Contra: CPU, Kühler und DDR5 nötig; hohe Gesamtkosten und Leistungsaufnahme; nur zwei Lüfteranschlüsse.
- **NASBOOST C246-N:** Bestes Preis-Leistungs-8-Bay-ECC-Board. Pro: 158,98 US$, 8× native SATA, drei M.2 PCIe 3.0 x4, DDR4-ECC bis 64GB, 3× 2,5GbE plus vPro 1GbE, PCIe 3.0 x16 mit Bifurcation, 3 Lüfteranschlüsse. Contra: CPU/Kühler nötig, ältere LGA1151-Plattform, Verbrauch CPU-abhängig, ein PCIe-Slot, NVMe-Erweiterung BIOS-abhängig.

Fazit: Für die meisten stromsparenden 6-Bay-Home-NAS ist das M13-N richtig; für 8-Bay-10GbE das M8; für 8-Bay-ECC-Preis-Leistung das C246-N; für maximale Leistung und Erweiterung das Q670 Plus. Das **beste DIY-NAS-Mainboard** passt zu Laufwerkszahl, Netzwerk, ECC-Bedarf, Software und Budget. Mehr zur Auswahl nach Workload: [NAS-Mainboard nach Workload auswählen](https://www.nasboost.com/de/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/).
