---
title: "NASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-N：DIY NASに最適なマザーボードは？"
emoji: "📝"
type: "tech"
topics: ["NAS", "NAS マザーボード", "ハードウェア選定", "ホームラボ", "自作 NAS"]
published: true
---

> この記事は [nasboost.com](https://www.nasboost.com/ja/nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas/) からの転載です。

## 1. はじめに：家庭用NAS向けマザーボード

本記事はNASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-Nを、同じ**家庭用NAS**シーンで比較します。4～8ベイ、ファイル共有・バックアップ、Plex/Jellyfin、軽量Dockerコンテナ、1～2台の軽量VM、24時間稼働が前提です。企業ラック、重度の仮想化、ローカルAIは対象外です。

- [**NasBoost M13-N**](https://www.nasboost.com/ja/product/nasboost-m13-n-nas-motherboard-itx/) — Intel N150、6 SATA（ホットスワップ対応）、デュアル2.5GbE、DDR4 SO-DIMM、Mini-ITX、クーラー付属。**248.98 US$**。
- [**CWWK M8 (N150)**](https://cwwk.com/products/nas-storage-cwwk-nas-motherboard-m8) — Intel N150、8 SATA（2×SFF-8643経由）、デュアル2.5GbE＋オンボード10GbE、DDR5 SO-DIMM。**340.62 US$**。
- [**CWWK Q670 Plus**](https://www.cwwkipc.com/product/nas-storage/nas-motherboard/nas-b-q670-plus/) — LGA1700 Q670、8ネイティブSATA、3×M.2、デュアルチャネルDDR5、PCIe 5.0 x16。**248.38 US$**。
- [**NASBOOST C246-N**](https://www.nasboost.com/ja/product/nasboost-c246-n-nas-motherboard-itx/) — LGA1151 C246、8ネイティブSATA、3×M.2 PCIe 3.0 x4、DDR4 ECC、3×2.5GbE＋1GbE vPro、PCIe 3.0 x16（バイファーケーション対応）。**158.98 US$**。

**価格注記：**価格は公開時点の米ドル基準価格です。税金と送料はチェックアウト時に計算されます。

**結論：**低消費電力の6ベイ家庭用NASなら**NasBoost M13-N**が最適。8ベイ＋10GbEなら**CWWK M8 (N150)**、8ベイECCと拡張性のコスパなら**NASBOOST C246-N**、最高性能と長期拡張なら**CWWK Q670 Plus**です。

![NasBoost M13-N N150 6ベイNASマザーボード](https://www.nasboost.com/wp-content/uploads/MI13-N_main1.png)

NasBoost M13-N：6×SATA、デュアル2.5GbE、DDR4 SO-DIMMを備えたIntel N150 Mini-ITX NASマザーボード。

## 2. 仕様比較

| 項目           | NasBoost M13-N                                     | CWWK M8 (N150)                               | CWWK Q670 Plus                           | NASBOOST C246-N                                     |
|--------------|----------------------------------------------------|----------------------------------------------|------------------------------------------|-----------------------------------------------------|
| **ボード価格**    | **248.98 US$**                                     | **340.62 US$**                               | **248.38 US$**                           | **158.98 US$**                                      |
| **CPU**      | Intel N150 4C/4T 最大3.6GHz                          | Intel N150 4C/4T 最大3.6GHz                    | LGA1700 Intel 12/13/14世代 Q670            | LGA1151 Xeon E-2100/E-2200、第8/9世代Core、C246          |
| **CPU電力**    | 6W TDP                                             | 6W TDP                                       | 65W推奨、最大125W                             | CPU依存、Tシリーズ推奨                                       |
| **メモリ**      | 1×DDR4 SO-DIMM 最大32GB シングル                         | 1×DDR5 SO-DIMM 4800 手動最大48GB シングル            | 2×DDR5 U-DIMM デュアル 最大96GB                | 2×DDR4 UDIMM ECC/非ECC デュアル 最大64GB                   |
| **SATA**     | 6×SATA 3.0（1ネイティブ＋5 JMB585）ホットスワップ対応               | 8×SATA 3.0（2×SFF-8643）                       | 8×ネイティブSATA 3.0                          | 8×ネイティブSATA 3.0                                     |
| **M.2 NVMe** | 2×M.2 NVMe PCIe 3.0 x1                             | 2×M.2 2280 NVMe PCIe 3.0 x1                  | 3×M.2（2×PCIe 4.0 x4＋1×PCIe 3.0 x4）       | 3×M.2 2280 NVMe PCIe 3.0 x4                         |
| **ネットワーク**   | 2×Intel i226-V 2.5GbE                              | 2×Intel i226-V 2.5GbE＋1×10GbE                | 2×Intel i226-V/i226-LM 2.5GbE vPro       | 3×Intel i226-V 2.5GbE＋1×Intel i219-LM 1GbE vPro     |
| **PCIe**     | 1×PCIe 3.0 x4オープン x2信号                             | 1×PCIe x1（M.2 EキーWiFiと共用）                    | 1×PCIe 5.0 x16                           | 1×PCIe 3.0 x16 バイファーケーション                           |
| **映像**       | HDMI 2.0＋DP 1.2 4K@60Hz                            | HDMI＋DP 4K@60Hz                              | HDMI 2.0＋DP 1.4 4K@60Hz                  | 2×HDMI                                              |
| **ファン**      | 3×4ピン（1 CPU＋2 SYS）                                 | 1 CPU＋1 SYS                                  | 1 CPU＋1 SYS                              | 3×4ピン（1 CPU＋2 SYS）                                  |
| **電源**       | ATX 24+4                                           | 手動ではATX                                      | ATX 24+8、8台で500W以上推奨                     | ATX 24+4                                            |
| **クーラー**     | 115X 付属                                            | 付属品を要確認                                      | 115X/1700 CPU・クーラー別売                     | 115X CPU・クーラー別売                                     |
| **フォーム**     | Mini-ITX 17×17cm                                   | Mini-ITX 170×170mm（手動）                       | Mini-ITX 17×17cm                         | Mini-ITX 17×17cm                                    |
| **OS対応**     | TrueNAS、Unraid、OMV、Proxmox、ESXi、Linux、fnOS、Windows | TrueNAS、Unraid、OMV、PVE、Windows、Linux（UEFIのみ） | TrueNAS、Unraid、OMV、Proxmox、Linux、Windows | Windows、Synology、Unraid、TrueNAS、PVE、ESXi、Linux、fnOS |

**要点：**M13-Nは4～6ベイ向けの最もシンプルなMini ITX NASマザーボードで、安価なDDR4と付属クーラーが総コストを抑えます。CWWK M8 NAS motherboardは唯一10GbEをオンボードしますが、最も高価でDDR5と変換ケーブルが必要です。CWWK Q670 NAS motherboardは最高の性能と拡張性を持ち、C246-Nは8ネイティブSATA、ECC、PCIeバイファーケーションを最小のボード価格で提供します。CWWK仕様は公式[M8マニュアル](https://www.cwwkipc.com/wp-content/uploads/2026/03/CWWK-NAS-B-M8-White-10GbE-8-Bay-NAS-Motherboard-User-BIOS-Manual.pdf)と[Q670 Plusマニュアル](https://www.cwwkipc.com/wp-content/uploads/2026/04/CWWK-NAS-B-Q670-Plus.pdf)に基づくため、購入前にリビジョンを確認してください。

## 3. CPU性能と電力効率

M13-NとM8は[**Intel N150**](https://www.intel.com/content/www/us/en/products/sku/236846/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html)（4コア/4スレッド）を搭載し、常時稼働向けです。Q670 PlusはLGA1700デスクトップで性能上限。C246-NはLGA1151でXeon E-2100/E-2200や第8/9世代Coreに対応し、24時間運用にはi5-8500TなどのTシリーズが適します。

- **ファイル共有：**4枚とも十分。ボトルネックはネットワークとディスク。
- **Plex/Jellyfin：**N150は4Kハードウェアトランスコード対応。C246-NはiGPU付きCPUでQuick Sync。Q670 PlusはFシリーズ以外のiGPU付きCPUが必要。
- **Docker：**M13-NとM8でもPi-hole、Immich、Home Assistant、NextcloudなどはRAM十分なら動作。
- **仮想化：**M13-N/M8は軽量VM数台向け。C246-NはProxmox/ECC向け、Q670 Plusは複数VMやDB向け。
- **重負荷：**コンパイル、CAD、ローカルAI、多数VMはQ670 Plusへ。

**ベストなN150 NASマザーボード**を探すならN150クラスが該当しますが、6W TDPはシステム全体の消費電力ではありません。NIC、RAM、ディスク、ファン、電源も影響します。

## 4. ストレージ拡張：6 SATA vs 8 SATA

- **M13-N：**6×SATA 3.0（1ネイティブ＋5 JMB585）、**SATAホットスワップ対応**、直結コネクタで変換ケーブル不要。4～6ベイの**6 SATA NASマザーボード**に最適。
- **M8：**8×SATA 3.0（2×SFF-8643）、ブレイクアウトケーブル2本が必要。
- **Q670 Plus：**8×ネイティブSATA 3.0、直結で最もシンプル。
- **C246-N：**8×ネイティブSATA 3.0を最安ボード価格で提供。**8 SATA NASマザーボード**のコスパが高い選択。

<!--THE END-->

- **M13-N：**2×M.2 NVMe PCIe 3.0 x1。ブート、ミラー、軽いキャッシュ向け。
- **M8：**2×M.2 2280 NVMe PCIe 3.0 x1。
- **Q670 Plus：**3×M.2（PCIe 4.0 x4×2＋PCIe 3.0 x4×1）で最速。
- **C246-N：**3×M.2 2280 NVMe PCIe 3.0 x4。M13-N/M8より帯域と本数が多く、Q670 Plusより安価。

RAID/ZFS/UnraidではM13-NはハードウェアRAID非対応でソフトウェアRAIDを使用。JMB585はLinux系NASで対応しホットスワップも可能です。C246-NのECCと8ネイティブSATAはTrueNAS/ZFSや8ベイUnraidに適し、Q670 Plusは高速NVMeプールと仮想化向け、M8は8ベイ10GbE向けですがPCIe拡張は限定的です。

**4～8ベイの選択：**4～6ベイ低消費・低コストはM13-N。8ベイ＋10GbE内蔵はM8。8ベイSATAネイティブ＋ECCはC246-N。8ベイ最速NVMe＋デスクトップ性能はQ670 Plus。8台必要な場合は6 SATAのM13-Nを選ばないでください。

## 5. ネットワーク：2.5GbE vs 10GbE

### 2.5GbE vs 10GbE NAS：実用上の違い

- **M13-N：**デュアル2.5GbE。PCIe x2スロットに10GbE NIC追加可能だが唯一のスロットを使用。
- **M8：**デュアル2.5GbE＋オンボード10GbEで最も簡単。
- **Q670 Plus：**デュアル2.5GbE（vPro対応）。PCIe 5.0 x16で10G/25G NIC可能。
- **C246-N：**3×2.5GbE＋1GbE vPro。PCIe 3.0 x16で10G/40G NIC可能だがフルサイズスロットは1本。

2.5GbEは実測約312MB/s、10GbEは約1.25GB/s。デュアル2.5GbEは冗長化、管理/ストレージ分離、リンクアグリゲーション向けですが、1クライアントに5GbEは提供しません。家庭用途は2.5GbEで十分な場合が多く、10GbEは10Gスイッチとクライアント、NAS上の動画編集、NVMe/高速RAID、サーバー間バックアップ、複数ヘビーユーザーがいる場合に有効です。

M13-NのPCIe x2は10GbE NIC1枚なら十分ですがHBAと併用不可。M8のPCIe x1はM.2 EキーWiFiと共用。Q670 PlusとC246-Nは10G NICまたはHBA用のx16スロットがありますが1本のみです。

**M8ドライバー注意：**CWWKはオンボード10GbEにFreeBSD公式ドライバーがないと記載（TrueNAS COREに影響）。TrueNAS SCALE、Proxmox、UnraidなどLinux系を使い、カーネルとスイッチ互換性を確認し、10GBase-T安定用にCat6A/Cat7ケーブルを使用してください。

## 6. メモリと拡張性

- **M13-N：**1×DDR4 SO-DIMM、最大32GB、シングルチャネル。
- **M8：**1×DDR5 SO-DIMM、手動最大48GB、シングルチャネル。
- **Q670 Plus：**2×DDR5 U-DIMM、最大96GB、デュアルチャネル。
- **C246-N：**2×DDR4 UDIMM、ECC/非ECC、最大64GB、デュアルチャネル。

**家庭用NASではDDR4のコスト優位が大きいです。**M13-NはDDR4 SO-DIMM、C246-NはDDR4 UDIMMでDDR5より安価。M8はDDR5 SO-DIMM、Q670 PlusはDDR5 U-DIMM×2です。M13-NはDDR4、付属クーラー、SATA直結で4～6ベイの総コストを抑えます。C246-NはDDR5価格なしでデュアルチャネルDDR4とECC対応が可能。M8は帯域は高いがコスト増でシングルのまま、Q670 Plusは96GBデュアルチャネルで最強ですがRAMコストも最大です。

**容量目安：**32GBで小規模4～6ベイNAS、Plex、数コンテナに十分。48GBはM8で余裕が出るがリビジョン確認（ページにより32GB/手動48GB）。C246-Nの64GB ECCはTrueNAS/ZFSに強い。Q670 Plusの96GBデュアルはProxmox、複数VM、DB向け。

## 7. PCIe拡張と将来性

M13-NはPCIe 3.0 x4オープンスロットでx2信号。10GbE NICや簡易SATAカード向けで高帯域向けではありません。M8はM.2 EキーWiFiと共用のPCIe x1のみ。Q670 PlusはPCIe 5.0 x16で最も将来性が高い。C246-NはPCIe 3.0 x16とバイファーケーション対応です。

**C246-N**は対応バイファーケーションアダプターとBIOS分割モードで最大3本の追加NVMeを増設可能。10G/40G NICやGPUも搭載できます。NasBoostは[NasBoost CP4M-P NVMe拡張カード](https://www.nasboost.com/ja/product/nasboost-cp4m-p-pcie-to-m-2-expansion-card/)と[NasBoost CP8S-12G SAS HBA](https://www.nasboost.com/ja/product/nasboost-cp8s-12g-lsi-3008-it-mode-hba-card/)を提供しています。PCIeスロットは1本なので同時に1枚のみ使用でき、NVMe認識数はBIOSの分割モードに依存します。

## 8. 消費電力と24時間運用コスト

24時間運用ではアイドル電力が重要です。M13-N（N150、デュアル2.5GbE、6 SATA、DDR4）が最も低い見込みで、実測値はテスト後に追記します。M8は10GbE、8 SATA回路、DDR5を追加するためアイドルは高め。Q670 Plusはデスクトップ最上位クラスでTシリーズCPU推奨。C246-NはCPU依存で、35W Tシリーズなら24時間運用可能ですが旧世代はN150よりアイドルが高めなのでBIOSでC-stateとASPMを有効にしてください。

**年間kWh＝平均消費電力(W)×24×365÷1000**

| 平均消費電力 | 年間kWh     | 年間コスト（0.30€/kWh） |
|--------|-----------|------------------|
| 10W    | 87.6 kWh  | 26.28€           |
| 20W    | 175.2 kWh | 52.56€           |
| 40W    | 350.4 kWh | 105.12€          |
| 60W    | 525.6 kWh | 157.68€          |
| 80W    | 700.8 kWh | 210.24€          |

24時間稼働、ディスク込み平均、0.30€/kWhを想定。実際の料金に置き換えてください。

## 9. NAS向けOS互換性

- **TrueNAS SCALE：**4枚とも対応。C246-NはECCと8 SATAでZFS向き。Q670 Plusは新しいカーネル推奨。M13-N/M8はN150 iGPUでトランスコード（カーネル確認）。Q670 PlusはiGPU付きCPUが必要。
- **Unraid：**4枚とも対応。M13-N/JMB585はホットスワップ対応。C246-Nは8ベイ向き。M8は8 SATA全認識を確認。Q670 Plusは変換ケーブル不要。
- **OpenMediaVault：**4枚とも対応。M8の10GbEドライバーとQ670 Plusの新カーネルに注意。
- **Proxmox VE：**Q670 Plusが最強。C246-NはECC/Proxmoxのコスパ良好。M13-N/M8は軽量向け。

**互換メモ：**Intel i226-Vは最新Linux/Windowsで対応良好。M8はUEFI専用（GPT）で10GbEのFreeBSD公式ドライバーなし。C246-NのvProは対応CPU（i5-8500/i7-8700、Xeon Eなど）、Q670 PlusのvProはi5-1x500以上でiGPU付き（F不可）。N150ではVT-d、WOL、自動起動、ファン制御をBIOSで確認してください。

## 10. DIY NASの総コスト

| 項目           | NasBoost M13-N    | CWWK M8 (N150)    | CWWK Q670 Plus   | NASBOOST C246-N       |
|--------------|-------------------|-------------------|------------------|-----------------------|
| **マザーボード**   | **248.98 US$**    | **340.62 US$**    | **248.38 US$**   | **158.98 US$**        |
| **CPU**      | N150はんだ付け         | N150はんだ付け         | LGA1700 CPU別途    | LGA1151 CPU別途         |
| **クーラー**     | 付属                | 要確認               | 別途               | 別途                    |
| **メモリ**      | 1×DDR4 SO-DIMM 最安 | 1×DDR5 SO-DIMM 高め | 2×DDR5 U-DIMM 最高 | 2×DDR4 UDIMM ECC任意 安め |
| **SATAケーブル** | 直結・変換不要           | SFF-8643×2必要      | 直結               | 直結                    |
| **10GbE**    | 必要時NIC追加          | オンボード10GbE        | 必要時NIC追加         | 必要時NIC追加、x16空き        |
| **電源**       | 標準ATX             | ATX、版要確認          | ATX 24+8、8台500W+ | ATX 24+4              |
| **コスト位置**    | 4～6ベイ低消費で最安       | ボード＋DDR5＋ケーブルで高め  | 8ベイ高性能で最高        | 8ベイECCで高コスパ           |

- **M13-N：**248.98 US$＋付属クーラー＋安価なDDR4＋変換ケーブル不要で4～6ベイの総コスト最良。
- **M8：**340.62 US$＋DDR5＋SFF-8643ケーブル。8ベイと10GbE内蔵が必須なら価値あり。
- **Q670 Plus：**248.38 US$はM13-Nに近いが、CPU、クーラー、DDR5 U-DIMM×2、大型電源で総額はかなり高い。性能・拡張向け。
- **C246-N：**158.98 US$＋CPU/クーラーだが、安いDDR4とECC任意で8ベイECC高コスパ。CP2M/CP4Mは任意追加。

10GbEスイッチ、Cat6A/Cat7ケーブル、HBA、ドライブトレイ、3～5年の電気代も考慮してください。

## 11. どのNASマザーボードを選ぶべきか

### 低消費・低総コストの家庭用NAS

**NasBoost M13-N** — N150、6 SATAホットスワップ、デュアル2.5GbE、DDR4 SO-DIMM、付属クーラー、17×17cm Mini-ITX。TrueNAS SCALE、Unraid、OMVの4～6ベイ向け。

### 8ベイNAS

**C246-N**は8ネイティブSATA、ECC、コスパ重視。**M8 (N150)**は8ベイ＋10GbE内蔵＋低消費。**Q670 Plus**は最速NVMeとデスクトップ性能。M13-Nは8ベイ非対応。

### 10GbE

**M8**がオンボード10GbEで最も簡単。6ベイ筐体に10GbEだけ欲しいなら**M13-N＋10GbE NIC**。ECCと8ネイティブSATAで10G/40Gなら**C246-N**。10G/25G＋デスクトップ性能なら**Q670 Plus**。

### 仮想化・ホームラボ

**Q670 Plus**がProxmoxと複数VMに最適。**C246-N**は64GBデュアルDDR4、ECC、PCIe x16でコスパ良好。M13-NとM8は軽量Dockerと少数VM向け。

### 長期拡張性

**Q670 Plus**：CPU選択、96GB RAM、M.2×3、PCIe 5.0 x16。**C246-N**：8ネイティブSATA、M.2×3、ECC、PCIe x16バイファーケーションを低価格で。M13-Nは6 SATA/32GB/x2スロット1本、M8は8 SATA＋10GbE特化。

## 12. 総評

- **NasBoost M13-N：**低消費・低総コスト・6ベイデュアル2.5GbEのバランス型。長所：248.98 US$、安価なDDR4、付属クーラー、SATAホットスワップ、ファン3本、115X対応。短所：6 SATA中5本JMB585、32GBシングル、M.2 PCIe 3.0 x1、PCIe x2スロット1本、10GbEなし。
- **CWWK M8 (N150)：**8ベイ＋10GbE＋低消費の組み合わせ。長所：10GbE内蔵、デュアル2.5GbE、8 SATA。短所：340.62 US$、DDR5コスト、SFF-8643ケーブル、PCIe x1共有、FreeBSD 10GbEドライバーなし。
- **CWWK Q670 Plus：**最高性能・拡張性。長所：248.38 US$、8ネイティブSATA、M.2×3、DDR5デュアル最大96GB、PCIe 5.0 x16、vPro。短所：CPU・クーラー・DDR5必要、総コストと電力高、ファン2本。
- **NASBOOST C246-N：**8ベイ/ECC/拡張の高コスパ。長所：158.98 US$、8ネイティブSATA、M.2 PCIe 3.0 x4×3、DDR4 ECC最大64GB、3×2.5GbE＋vPro 1GbE、PCIe 3.0 x16バイファーケーション、ファン3本。短所：CPU・クーラー別途、旧LGA1151、電力CPU依存、PCIe 1本、NVMe拡張はBIOS依存。

低消費6ベイ家庭用NASはM13-N、8ベイ10GbEはM8、8ベイECCコスパはC246-N、最高性能と拡張はQ670 Plusが目安です。**ベストなDIY NASマザーボード**はドライブ数、ネットワーク、ECC要件、ソフトウェア、予算に合うものです。ワークロード別の選び方は[ワークロード別NASマザーボード選び](https://www.nasboost.com/ja/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/)をご覧ください。
