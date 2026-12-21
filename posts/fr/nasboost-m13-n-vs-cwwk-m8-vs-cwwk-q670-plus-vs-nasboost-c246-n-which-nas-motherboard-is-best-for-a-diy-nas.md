---
title: "NASBOOST M13-N vs. CWWK M8 vs. CWWK Q670 Plus vs. NASBOOST C246-N : quelle carte mère NAS pour un NAS DIY ?"
lang: "fr"
slug: "nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas"
canonical_url: "https://www.nasboost.com/fr/nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas/"
tags: ["carte mère NAS", "choix du matériel", "homelab", "NAS", "NAS DIY"]
---

## 1. Introduction : carte mère NAS pour la maison

Cette comparaison NASBOOST M13-N vs. CWWK M8 vs. CWWK Q670 Plus vs. NASBOOST C246-N se concentre sur un usage : un **NAS domestique** de 4 à 8 baies pour le partage de fichiers, les sauvegardes, Plex/Jellyfin, quelques conteneurs Docker et une ou deux VM légères, en fonctionnement 24/7. Les serveurs en rack d'entreprise, la virtualisation lourde et l'IA locale ne sont pas couverts.

- [**NasBoost M13-N**](https://www.nasboost.com/fr/product/nasboost-m13-n-nas-motherboard-itx/) — Intel N150, 6 SATA avec hot-swap, double 2,5GbE, DDR4 SO-DIMM, Mini-ITX, ventirad inclus. **248,98 US$**.
- [**CWWK M8 (N150)**](https://cwwk.com/products/nas-storage-cwwk-nas-motherboard-m8) — Intel N150, 8 SATA via 2× SFF-8643, double 2,5GbE plus 10GbE intégré, DDR5 SO-DIMM. **340,62 US$**.
- [**CWWK Q670 Plus**](https://www.cwwkipc.com/product/nas-storage/nas-motherboard/nas-b-q670-plus/) — plateforme LGA1700 Q670, 8 SATA natifs, trois M.2, DDR5 double canal, PCIe 5.0 x16. **248,38 US$**.
- [**NASBOOST C246-N**](https://www.nasboost.com/fr/product/nasboost-c246-n-nas-motherboard-itx/) — LGA1151 C246, 8 SATA natifs, trois M.2 PCIe 3.0 x4, DDR4 ECC, 3× 2,5GbE plus 1GbE vPro, PCIe 3.0 x16 avec bifurcation. **158,98 US$**.

**Note tarifaire :** Les prix sont des prix de base en dollars américains au moment de la publication ; taxes et livraison sont calculées au paiement.

**Réponse courte :** Le **NasBoost M13-N** convient à la plupart des NAS domestiques 6 baies basse consommation. Choisissez le **CWWK M8 (N150)** pour 8 baies avec 10GbE intégré, le **NASBOOST C246-N** pour le rapport qualité-prix ECC et l'extension, et le **CWWK Q670 Plus** pour la performance maximale.

![Carte mère NAS NasBoost M13-N N150 6 baies](https://www.nasboost.com/wp-content/uploads/MI13-N_main1.png)

NasBoost M13-N : carte mère NAS Mini-ITX Intel N150 avec 6× SATA, double 2,5GbE et DDR4 SO-DIMM.

## 2. Caractéristiques comparées

| Caractéristique      | NasBoost M13-N                                            | CWWK M8 (N150)                                              | CWWK Q670 Plus                                | NASBOOST C246-N                                            |
|----------------------|-----------------------------------------------------------|-------------------------------------------------------------|-----------------------------------------------|------------------------------------------------------------|
| **Prix carte**       | **248,98 US$**                                            | **340,62 US$**                                              | **248,38 US$**                                | **158,98 US$**                                             |
| **CPU**              | Intel N150, 4C/4T, jusqu'à 3,6GHz                         | Intel N150, 4C/4T, jusqu'à 3,6GHz                           | LGA1700, Intel 12e/13e/14e gén., Q670         | LGA1151, Xeon E-2100/E-2200, Core 8e/9e gén., C246         |
| **Consommation CPU** | TDP 6W                                                    | TDP 6W                                                      | 65W recommandé, jusqu'à 125W                  | Selon CPU ; série T recommandée                            |
| **Mémoire**          | 1× DDR4 SO-DIMM, max 32GB, simple canal                   | 1× DDR5 SO-DIMM 4800, max 48GB selon manuel, simple canal   | 2× DDR5 U-DIMM, double canal, max 96GB        | 2× DDR4 UDIMM, ECC/non-ECC, double canal, max 64GB         |
| **SATA**             | 6× SATA 3.0 (1 natif + 5 via JMB585), hot-swap            | 8× SATA 3.0 via 2× SFF-8643                                 | 8× SATA 3.0 natifs                            | 8× SATA 3.0 natifs                                         |
| **M.2 NVMe**         | 2× M.2 NVMe, PCIe 3.0 x1                                  | 2× M.2 2280 NVMe, PCIe 3.0 x1                               | 3× M.2 : 2× PCIe 4.0 x4 + 1× PCIe 3.0 x4      | 3× M.2 2280 NVMe, PCIe 3.0 x4                              |
| **Réseau**           | 2× Intel i226-V 2,5GbE                                    | 2× Intel i226-V 2,5GbE + 1× 10GbE                           | 2× Intel i226-V/i226-LM 2,5GbE, vPro          | 3× Intel i226-V 2,5GbE + 1× Intel i219-LM 1GbE, vPro       |
| **PCIe**             | 1× PCIe 3.0 x4 ouvert, signal x2                          | 1× PCIe x1, partagé avec WiFi M.2 E-Key                     | 1× PCIe 5.0 x16                               | 1× PCIe 3.0 x16, bifurcation                               |
| **Affichage**        | HDMI 2.0 + DP 1.2, 4K@60Hz                                | HDMI + DP, 4K@60Hz                                          | HDMI 2.0 + DP 1.4, 4K@60Hz                    | 2× HDMI                                                    |
| **Ventilateurs**     | 3× 4-pin : 1 CPU + 2 SYS                                  | 1 CPU + 1 SYS                                               | 1 CPU + 1 SYS                                 | 3× 4-pin : 1 CPU + 2 SYS                                   |
| **Alimentation**     | ATX 24+4                                                  | ATX selon manuel                                            | ATX 24+8, 500W+ conseillé pour 8 disques      | ATX 24+4                                                   |
| **Ventirad**         | 115X, inclus                                              | À confirmer auprès du vendeur                               | 115X/1700, CPU et ventirad séparés            | 115X, CPU et ventirad séparés                              |
| **Format**           | Mini-ITX, 17×17cm                                         | Mini-ITX, 170×170mm selon manuel                            | Mini-ITX, 17×17cm                             | Mini-ITX, 17×17cm                                          |
| **Systèmes**         | TrueNAS, Unraid, OMV, Proxmox, ESXi, Linux, fnOS, Windows | TrueNAS, Unraid, OMV, PVE, Windows, Linux ; UEFI uniquement | TrueNAS, Unraid, OMV, Proxmox, Linux, Windows | Windows, Synology, Unraid, TrueNAS, PVE, ESXi, Linux, fnOS |

**À retenir :** La M13-N est la carte NAS Mini-ITX la plus simple pour 4–6 baies, avec DDR4 économique et ventirad inclus. La CWWK M8 NAS motherboard est la seule avec 10GbE intégré, mais la plus chère avec DDR5 et câbles breakout. La CWWK Q670 NAS motherboard offre le meilleur couple performance/extension, tandis que la C246-N affiche le prix carte le plus bas avec 8 SATA natifs, ECC et bifurcation PCIe. Les spécifications CWWK suivent le [manuel M8 officiel](https://www.cwwkipc.com/wp-content/uploads/2026/03/CWWK-NAS-B-M8-White-10GbE-8-Bay-NAS-Motherboard-User-BIOS-Manual.pdf) et le [manuel Q670 Plus](https://www.cwwkipc.com/wp-content/uploads/2026/04/CWWK-NAS-B-Q670-Plus.pdf) ; vérifiez la révision exacte avant achat.

## 3. Performances CPU et efficacité énergétique

La M13-N et la M8 utilisent l'[**Intel N150**](https://www.intel.com/content/www/us/en/products/sku/236846/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html) (4 cœurs / 4 threads) pour les systèmes toujours allumés. La Q670 Plus est la plateforme bureau LGA1700 et le plafond de performance. La C246-N utilise LGA1151 avec Xeon E-2100/E-2200 et Core 8e/9e gén. ; pour le 24/7, une série T comme i5-8500T est adaptée.

- **Partage de fichiers :** les quatre suffisent ; réseau et disques limitent.
- **Plex/Jellyfin :** N150 avec transcodage matériel 4K ; C246-N avec Quick Sync (CPU avec iGPU) ; Q670 Plus nécessite un CPU non-F.
- **Docker :** M13-N et M8 gèrent Pi-hole, Immich, Home Assistant et Nextcloud avec assez de RAM.
- **Virtualisation :** M13-N/M8 pour quelques VM légères ; C246-N comme plateforme Proxmox/ECC ; Q670 Plus pour plusieurs VM et bases de données.
- **Charges lourdes :** compilation, CAO, IA locale et nombreuses VM vont sur la Q670 Plus.

La **meilleure carte mère NAS N150** pour un serveur domestique économe se trouve dans cette classe, mais un TDP de 6W ne signifie pas 6W système : NIC, RAM, disques, ventilateurs et alimentation comptent.

## 4. Stockage : 6 SATA vs. 8 SATA

- **M13-N :** 6× SATA 3.0 (1 natif + 5 via JMB585), **hot-swap SATA pris en charge**, connecteurs directs sans câbles breakout — idéale comme **carte mère NAS 6 SATA** pour 4–6 baies.
- **M8 :** 8× SATA 3.0 via 2× SFF-8643 ; deux câbles breakout nécessaires.
- **Q670 Plus :** 8× SATA 3.0 natifs directs.
- **C246-N :** 8× SATA 3.0 natifs au prix carte le plus bas — excellente **carte mère NAS 8 SATA**.

<!--THE END-->

- **M13-N :** 2× M.2 NVMe PCIe 3.0 x1 pour système, miroir ou cache léger.
- **M8 :** 2× M.2 2280 NVMe PCIe 3.0 x1.
- **Q670 Plus :** 3× M.2, deux PCIe 4.0 x4 et un PCIe 3.0 x4 — plateforme NVMe la plus rapide.
- **C246-N :** 3× M.2 2280 NVMe PCIe 3.0 x4, plus de bande passante et d'emplacements que M13-N/M8 à prix bien inférieur à Q670 Plus.

Pour RAID, ZFS et Unraid, la M13-N n'a pas de RAID matériel et utilise le RAID logiciel ; le JMB585 est compatible NAS Linux avec hot-swap. La C246-N avec ECC et 8 SATA natifs convient à TrueNAS/ZFS et Unraid 8 baies. La Q670 Plus vise les pools NVMe rapides et la virtualisation ; la M8 les configurations 8 baies + 10GbE avec extension PCIe limitée.

**Choix 4–8 baies :** 4–6 baies basse consommation et coût : M13-N. 8 baies avec 10GbE intégré : M8. 8 baies SATA natif et ECC : C246-N. 8 baies NVMe rapide et performance bureau : Q670 Plus. Si vous avez déjà besoin de 8 disques, ne partez pas sur la M13-N 6 SATA.

## 5. Réseau : 2,5GbE vs. 10GbE

### 2,5GbE vs. 10GbE NAS : ce qui change vraiment

- **M13-N :** double 2,5GbE ; une carte 10GbE peut être ajoutée via PCIe x2, occupant le seul slot.
- **M8 :** double 2,5GbE plus 10GbE intégré — la voie la plus simple vers un NAS 10GbE.
- **Q670 Plus :** double 2,5GbE avec vPro ; carte 10G/25G via PCIe 5.0 x16.
- **C246-N :** 3× 2,5GbE plus 1GbE vPro ; carte 10G/40G via PCIe 3.0 x16, mais un seul slot full-size.

Le 2,5GbE donne environ 312MB/s réels ; le 10GbE environ 1,25GB/s. Le double 2,5GbE sert à la redondance, aux réseaux séparés ou à l'agrégation, mais n'apporte pas 5GbE à un seul client. Pour la plupart des foyers, 2,5GbE suffit ; le 10GbE se justifie avec switch et client 10G, montage vidéo sur le NAS, pools NVMe/RAID rapides, sauvegardes fréquentes ou plusieurs utilisateurs lourds.

Le slot PCIe x2 de la M13-N accepte une carte 10GbE mais bloque un HBA. Sur la M8, PCIe x1 partage le signal avec le WiFi M.2 E-Key. Q670 Plus et C246-N offrent un x16 full-size pour carte 10G ou HBA, mais un seul slot.

**Note pilote M8 :** CWWK indique que le contrôleur 10GbE intégré n'a pas de pilote officiel FreeBSD (important pour TrueNAS CORE). Utilisez TrueNAS SCALE, Proxmox ou Unraid sous Linux, vérifiez noyau et switch, et employez du câble Cat6A/Cat7 pour un 10GBase-T stable.

## 6. Mémoire et évolutivité

- **M13-N :** 1× DDR4 SO-DIMM, max 32GB, simple canal.
- **M8 :** 1× DDR5 SO-DIMM, max 48GB selon manuel, simple canal.
- **Q670 Plus :** 2× DDR5 U-DIMM, max 96GB, double canal.
- **C246-N :** 2× DDR4 UDIMM, ECC/non-ECC, max 64GB, double canal.

**L'avantage coût du DDR4 compte dans un NAS domestique.** La M13-N utilise du DDR4 SO-DIMM et la C246-N du DDR4 UDIMM, moins chers que le DDR5 ; la M8 utilise du DDR5 SO-DIMM et la Q670 Plus deux DDR5 U-DIMM. La M13-N reste la moins chère avec DDR4, ventirad inclus et SATA direct. La C246-N ajoute double canal DDR4 et ECC optionnel pour TrueNAS/ZFS sans prix DDR5. La M8 reste simple canal avec un coût mémoire plus élevé ; la Q670 Plus a le meilleur sous-système (96GB double canal) mais le coût RAM le plus élevé.

**Capacité :** 32GB suffisent pour un petit NAS 4–6 baies, Plex et quelques conteneurs. 48GB aident sur M8, mais vérifiez la révision (certaines pages indiquent 32GB, le manuel 48GB). 64GB ECC sur C246-N sont un atout TrueNAS/ZFS. 96GB double canal sur Q670 Plus conviennent à Proxmox, plusieurs VM et bases de données.

## 7. Extension PCIe et évolutivité

La M13-N utilise PCIe 3.0 avec signal x2 sur un slot x4 ouvert : assez pour une carte 10GbE ou une carte SATA simple, pas pour du haut débit. La M8 n'a qu'un PCIe x1 partagé avec WiFi M.2 E-Key. La Q670 Plus offre PCIe 5.0 x16. La C246-N combine PCIe 3.0 x16 et bifurcation.

La **C246-N** peut ajouter jusqu'à trois NVMe supplémentaires avec un adaptateur de bifurcation compatible et le mode split du BIOS, ou recevoir une carte 10G/40G ou un GPU. NasBoost propose la [carte NasBoost CP4M-P NVMe](https://www.nasboost.com/fr/product/nasboost-cp4m-p-pcie-to-m-2-expansion-card/) et le [HBA SAS NasBoost CP8S-12G](https://www.nasboost.com/fr/product/nasboost-cp8s-12g-lsi-3008-it-mode-hba-card/). Avec un seul slot PCIe, une seule carte à la fois ; la détection NVMe dépend du mode de bifurcation du BIOS.

## 8. Consommation et coût 24/7

En 24/7, la consommation au repos domine. La M13-N (N150, double 2,5GbE, 6 SATA, DDR4) devrait être la plus basse ; les mesures seront ajoutées après test. La M8 ajoute 10GbE intégré, électronique 8 SATA et DDR5, donc consomme davantage au repos. La Q670 Plus est la classe la plus haute (série T conseillée). La C246-N dépend du CPU : une série T 35W convient au 24/7, mais les plateformes anciennes consomment souvent plus au repos que N150 ; activez C-state et ASPM dans le BIOS.

**kWh/an = watts moyens × 24 × 365 ÷ 1000**

| Consommation moyenne | kWh/an    | Coût/an à 0,30 €/kWh |
|----------------------|-----------|----------------------|
| 10W                  | 87,6 kWh  | 26,28 €              |
| 20W                  | 175,2 kWh | 52,56 €              |
| 40W                  | 350,4 kWh | 105,12 €             |
| 60W                  | 525,6 kWh | 157,68 €             |
| 80W                  | 700,8 kWh | 210,24 €             |

Hypothèses : 24/7, moyenne avec disques, 0,30 €/kWh. Adaptez à votre tarif.

## 9. Compatibilité systèmes NAS

- **TrueNAS SCALE :** les quatre conviennent. C246-N avec ECC et 8 SATA natifs pour ZFS ; Q670 Plus avec noyau récent ; iGPU N150 pour transcodage sur M13-N/M8 ; Q670 Plus nécessite CPU avec iGPU.
- **Unraid :** les quatre conviennent. M13-N/JMB585 hot-swap ; C246-N pour 8 baies ; vérifier les 8 ports SATA sur M8 ; Q670 Plus sans câbles breakout.
- **OpenMediaVault :** toutes compatibles ; vérifier le pilote 10GbE sur M8 et un noyau récent sur Q670 Plus.
- **Proxmox VE :** Q670 Plus la plus puissante ; C246-N plateforme ECC économique ; M13-N/M8 pour charges légères.

**Notes :** Intel i226-V est bien pris en charge sous Linux/Windows modernes. La M8 ne démarre qu'en UEFI (GPT) et n'a pas de pilote FreeBSD officiel pour le 10GbE. Le vPro de la C246-N exige un CPU compatible (i5-8500/i7-8700, Xeon E) ; le vPro de la Q670 Plus exige un i5-1x500+ avec iGPU (pas F). Sur N150, vérifiez VT-d, WOL, allumage auto et contrôle ventilateurs dans le BIOS.

## 10. Coût total d'un NAS DIY

| Poste             | NasBoost M13-N                  | CWWK M8 (N150)                    | CWWK Q670 Plus                        | NASBOOST C246-N                            |
|-------------------|---------------------------------|-----------------------------------|---------------------------------------|--------------------------------------------|
| **Carte mère**    | **248,98 US$**                  | **340,62 US$**                    | **248,38 US$**                        | **158,98 US$**                             |
| **CPU**           | N150 soudé                      | N150 soudé                        | CPU LGA1700 requis                    | CPU LGA1151 requis                         |
| **Ventirad**      | Inclus                          | À confirmer                       | Séparé                                | Séparé                                     |
| **Mémoire**       | 1× DDR4 SO-DIMM, la moins chère | 1× DDR5 SO-DIMM, plus chère       | 2× DDR5 U-DIMM, la plus chère         | 2× DDR4 UDIMM, ECC optionnel, moins chère  |
| **Câbles SATA**   | Directs, sans breakout          | 2× câbles SFF-8643                | Directs                               | Directs                                    |
| **10GbE**         | Carte optionnelle               | 10GbE intégré                     | Carte optionnelle                     | Carte optionnelle, x16 libre               |
| **Alimentation**  | ATX standard                    | ATX, vérifier révision            | ATX 24+8, 500W+ pour 8 disques        | ATX 24+4                                   |
| **Position coût** | La plus basse en 4–6 baies      | Plus élevée : carte, DDR5, câbles | La plus élevée en 8 baies/performance | Excellent rapport qualité-prix 8 baies ECC |

- **M13-N :** 248,98 US$ + ventirad + DDR4 économique + aucun câble breakout = meilleur coût total pour 4–6 baies.
- **M8 :** 340,62 US$ + DDR5 + câbles SFF-8643 ; rentable seulement si 8 baies et 10GbE intégré sont indispensables.
- **Q670 Plus :** 248,38 US$ proches de la M13-N, mais CPU, ventirad, deux DDR5 U-DIMM et alimentation plus grosse rendent le total bien plus élevé.
- **C246-N :** 158,98 US$ + CPU/ventirad, mais DDR4 économique et ECC optionnel ; excellent choix 8 baies ECC. CP2M/CP4M sont des extras optionnels.

Prévoyez aussi switch 10GbE, câble Cat6A/Cat7, HBA, tiroirs et 3–5 ans d'électricité.

## 11. Quelle carte NAS choisir ?

### Meilleur NAS domestique basse consommation et bas coût

**NasBoost M13-N** — N150, 6 SATA avec hot-swap, double 2,5GbE, DDR4 SO-DIMM, ventirad inclus et Mini-ITX 17×17cm. Idéale pour TrueNAS SCALE, Unraid ou OMV en 4–6 baies.

### Meilleur NAS 8 baies

**C246-N** pour 8 SATA natifs, ECC et rapport qualité-prix ; **M8 (N150)** pour 8 baies avec 10GbE intégré et basse consommation ; **Q670 Plus** pour NVMe rapide et performance bureau. La M13-N ne convient pas à 8 baies.

### Meilleur pour 10GbE

**M8** est la voie la plus simple avec 10GbE intégré. Pour un boîtier 6 baies qui a seulement besoin de 10GbE : **M13-N + carte 10GbE**. Pour 10G/40G avec ECC et 8 SATA natifs : **C246-N**. Pour 10G/25G avec performance bureau : **Q670 Plus**.

### Meilleur pour virtualisation et homelab

**Q670 Plus** est la plus puissante pour Proxmox et plusieurs VM. **C246-N** est une plateforme ECC/Proxmox très rentable avec 64GB DDR4 double canal et PCIe x16. M13-N et M8 conviennent au Docker léger et à quelques VM.

### Meilleur pour l'évolutivité

**Q670 Plus** : CPU au choix, 96GB RAM, trois M.2, PCIe 5.0 x16. **C246-N** : 8 SATA natifs, trois M.2 x4, ECC et bifurcation PCIe x16 à petit prix. M13-N s'arrête à 6 SATA/32GB/un slot x2 ; M8 est spécialisée 8 SATA + 10GbE.

## 12. Verdict final

- **NasBoost M13-N :** meilleur équilibre basse consommation, coût total et 6 baies double 2,5GbE. Plus : 248,98 US$, DDR4 économique, ventirad inclus, hot-swap SATA, 3 connecteurs ventilateur. Moins : 5 des 6 SATA via JMB585, 32GB simple canal, M.2 PCIe 3.0 x1, un slot PCIe x2, pas de 10GbE intégré.
- **CWWK M8 (N150) :** meilleur combo 8 baies + 10GbE + basse consommation. Plus : 10GbE intégré, double 2,5GbE, 8 SATA. Moins : 340,62 US$, coût DDR5, câbles SFF-8643, PCIe x1 partagé avec WiFi, pas de pilote FreeBSD officiel 10GbE.
- **CWWK Q670 Plus :** meilleures performances et extension. Plus : 248,38 US$, 8 SATA natifs, trois M.2, DDR5 double canal jusqu'à 96GB, PCIe 5.0 x16, vPro. Moins : CPU, ventirad et deux DDR5 U-DIMM requis ; coût et consommation élevés ; seulement deux connecteurs ventilateur.
- **NASBOOST C246-N :** meilleur rapport qualité-prix 8 baies/ECC/extension. Plus : 158,98 US$, 8 SATA natifs, trois M.2 PCIe 3.0 x4, DDR4 ECC jusqu'à 64GB, 3× 2,5GbE plus vPro 1GbE, PCIe 3.0 x16 avec bifurcation, 3 connecteurs. Moins : CPU et ventirad séparés, LGA1151 ancien, consommation selon CPU, un slot PCIe, extension NVMe selon BIOS.

Pour la plupart des NAS domestiques 6 baies basse consommation, la M13-N est le bon format ; pour 8 baies 10GbE, la M8 ; pour 8 baies ECC, la C246-N ; pour performance et extension maximales, la Q670 Plus. La **meilleure carte mère NAS DIY** est celle qui correspond à vos disques, réseau, besoin d'ECC, logiciels et budget. Pour choisir selon la charge : [choisir une carte mère NAS selon la charge de travail](https://www.nasboost.com/fr/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/).
