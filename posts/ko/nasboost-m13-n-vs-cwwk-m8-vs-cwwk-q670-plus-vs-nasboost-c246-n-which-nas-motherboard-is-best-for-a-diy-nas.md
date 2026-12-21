---
title: "NASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-N: DIY NAS에 가장 적합한 메인보드는?"
lang: "ko"
slug: "nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas"
canonical_url: "https://www.nasboost.com/ko/nasboost-m13-n-vs-cwwk-m8-vs-cwwk-q670-plus-vs-nasboost-c246-n-which-nas-motherboard-is-best-for-a-diy-nas/"
tags: ["DIY NAS", "NAS", "NAS 메인보드", "하드웨어 선택", "홈랩"]
---

## 1. 소개: 홈 NAS용 메인보드 선택

이 글은 NASBOOST M13-N vs CWWK M8 vs CWWK Q670 Plus vs NASBOOST C246-N을 동일한 **홈 NAS** 사용 시나리오에서 비교합니다. 4~8베이, 파일 공유·백업, Plex/Jellyfin, 가벼운 Docker 컨테이너, 소수의 VM, 24시간 운영이 기준입니다. 엔터프라이즈 랙 서버, 무거운 가상화, 로컬 AI는 범위에서 제외합니다.

- [**NasBoost M13-N**](https://www.nasboost.com/ko/product/nasboost-m13-n-nas-motherboard-itx/) — Intel N150, 6 SATA(핫스왑 지원), 듀얼 2.5GbE, DDR4 SO-DIMM, Mini-ITX, 쿨러 포함. **248.98 US$**.
- [**CWWK M8 (N150)**](https://cwwk.com/products/nas-storage-cwwk-nas-motherboard-m8) — Intel N150, 8 SATA(2× SFF-8643), 듀얼 2.5GbE + 온보드 10GbE, DDR5 SO-DIMM. **340.62 US$**.
- [**CWWK Q670 Plus**](https://www.cwwkipc.com/product/nas-storage/nas-motherboard/nas-b-q670-plus/) — LGA1700 Q670, 8 네이티브 SATA, M.2 3개, 듀얼 채널 DDR5, PCIe 5.0 x16. **248.38 US$**.
- [**NASBOOST C246-N**](https://www.nasboost.com/ko/product/nasboost-c246-n-nas-motherboard-itx/) — LGA1151 C246, 8 네이티브 SATA, M.2 PCIe 3.0 x4 3개, DDR4 ECC, 3× 2.5GbE + 1GbE vPro, PCIe 3.0 x16 바이퍼케이션 지원. **158.98 US$**.

**가격 안내:** 가격은 게시 시점의 미국 달러 기준가이며 세금과 배송비는 결제 시 계산됩니다.

**짧은 답변:** 저전력 6베이 홈 NAS에는 **NasBoost M13-N**이 가장 적합합니다. 8베이 + 10GbE는 **CWWK M8 (N150)**, 8베이 ECC 가성비와 확장성은 **NASBOOST C246-N**, 최고 성능과 장기 확장은 **CWWK Q670 Plus**를 선택하세요.

![NasBoost M13-N N150 6베이 NAS 메인보드](https://www.nasboost.com/wp-content/uploads/MI13-N_main1.png)

NasBoost M13-N: 6× SATA, 듀얼 2.5GbE, DDR4 SO-DIMM을 갖춘 Intel N150 Mini-ITX NAS 메인보드.

## 2. 사양 비교

| 항목           | NasBoost M13-N                                            | CWWK M8 (N150)                                     | CWWK Q670 Plus                                | NASBOOST C246-N                                            |
|--------------|-----------------------------------------------------------|----------------------------------------------------|-----------------------------------------------|------------------------------------------------------------|
| **보드 가격**    | **248.98 US$**                                            | **340.62 US$**                                     | **248.38 US$**                                | **158.98 US$**                                             |
| **CPU**      | Intel N150 4C/4T 최대 3.6GHz                                | Intel N150 4C/4T 최대 3.6GHz                         | LGA1700 Intel 12/13/14세대 Q670                 | LGA1151 Xeon E-2100/E-2200, 8/9세대 Core, C246               |
| **CPU 전력**   | 6W TDP                                                    | 6W TDP                                             | 65W 권장, 최대 125W                               | CPU에 따라 다름, T 시리즈 권장                                       |
| **메모리**      | 1× DDR4 SO-DIMM 최대 32GB 단일 채널                             | 1× DDR5 SO-DIMM 4800 매뉴얼 최대 48GB 단일 채널             | 2× DDR5 U-DIMM 듀얼 채널 최대 96GB                  | 2× DDR4 UDIMM ECC/비ECC 듀얼 채널 최대 64GB                       |
| **SATA**     | 6× SATA 3.0(1 네이티브 + 5 JMB585), 핫스왑 지원                    | 8× SATA 3.0(2× SFF-8643)                           | 8× 네이티브 SATA 3.0                              | 8× 네이티브 SATA 3.0                                           |
| **M.2 NVMe** | 2× M.2 NVMe PCIe 3.0 x1                                   | 2× M.2 2280 NVMe PCIe 3.0 x1                       | 3× M.2(2× PCIe 4.0 x4 + 1× PCIe 3.0 x4)       | 3× M.2 2280 NVMe PCIe 3.0 x4                               |
| **네트워크**     | 2× Intel i226-V 2.5GbE                                    | 2× Intel i226-V 2.5GbE + 1× 10GbE                  | 2× Intel i226-V/i226-LM 2.5GbE vPro           | 3× Intel i226-V 2.5GbE + 1× Intel i219-LM 1GbE vPro        |
| **PCIe**     | 1× PCIe 3.0 x4 오픈 x2 신호                                   | 1× PCIe x1(M.2 E Key WiFi 공유)                      | 1× PCIe 5.0 x16                               | 1× PCIe 3.0 x16 바이퍼케이션                                     |
| **디스플레이**    | HDMI 2.0 + DP 1.2 4K@60Hz                                 | HDMI + DP 4K@60Hz                                  | HDMI 2.0 + DP 1.4 4K@60Hz                     | 2× HDMI                                                    |
| **팬 헤더**     | 3× 4핀(1 CPU + 2 SYS)                                      | 1 CPU + 1 SYS                                      | 1 CPU + 1 SYS                                 | 3× 4핀(1 CPU + 2 SYS)                                       |
| **전원**       | ATX 24+4                                                  | 매뉴얼 기준 ATX                                         | ATX 24+8, 8디스크 500W+ 권장                       | ATX 24+4                                                   |
| **쿨러**       | 115X 포함                                                   | 동봉 여부 확인                                           | 115X/1700 CPU·쿨러 별매                           | 115X CPU·쿨러 별매                                             |
| **폼팩터**      | Mini-ITX 17×17cm                                          | Mini-ITX 170×170mm(매뉴얼)                            | Mini-ITX 17×17cm                              | Mini-ITX 17×17cm                                           |
| **OS 지원**    | TrueNAS, Unraid, OMV, Proxmox, ESXi, Linux, fnOS, Windows | TrueNAS, Unraid, OMV, PVE, Windows, Linux(UEFI 전용) | TrueNAS, Unraid, OMV, Proxmox, Linux, Windows | Windows, Synology, Unraid, TrueNAS, PVE, ESXi, Linux, fnOS |

**핵심 요약:** M13-N은 4~6베이용 가장 단순한 Mini ITX NAS 메인보드이며 저렴한 DDR4와 동봉 쿨러로 총비용을 낮춥니다. CWWK M8 NAS motherboard는 유일하게 10GbE 온보드이지만 가장 비싸고 DDR5와 브레이크아웃 케이블이 필요합니다. CWWK Q670 NAS motherboard는 최고 성능과 확장성을, C246-N은 가장 낮은 보드 가격에 8 네이티브 SATA, ECC, PCIe 바이퍼케이션을 제공합니다. CWWK 사양은 공식 [M8 매뉴얼](https://www.cwwkipc.com/wp-content/uploads/2026/03/CWWK-NAS-B-M8-White-10GbE-8-Bay-NAS-Motherboard-User-BIOS-Manual.pdf)과 [Q670 Plus 매뉴얼](https://www.cwwkipc.com/wp-content/uploads/2026/04/CWWK-NAS-B-Q670-Plus.pdf) 기준이므로 구매 전 정확한 리비전을 확인하세요.

## 3. CPU 성능과 전력 효율

M13-N과 M8은 [**Intel N150**](https://www.intel.com/content/www/us/en/products/sku/236846/intel-processor-n150-6m-cache-up-to-3-60-ghz/specifications.html)(4코어/4스레드)을 사용해 상시 켜두는 시스템에 적합합니다. Q670 Plus는 LGA1700 데스크톱으로 성능 상한이며, C246-N은 LGA1151로 Xeon E-2100/E-2200과 8/9세대 Core를 지원합니다. 24시간 운영에는 i5-8500T 같은 T 시리즈가 적합합니다.

- **파일 공유:** 네 보드 모두 충분하며 병목은 네트워크와 디스크.
- **Plex/Jellyfin:** N150은 4K 하드웨어 트랜스코딩 지원. C246-N은 iGPU CPU로 Quick Sync. Q670 Plus는 F 시리즈가 아닌 iGPU CPU 필요.
- **Docker:** M13-N과 M8도 RAM이 충분하면 Pi-hole, Immich, Home Assistant, Nextcloud 등을 운영 가능.
- **가상화:** M13-N/M8은 가벼운 VM 소수, C246-N은 Proxmox/ECC, Q670 Plus는 다수 VM과 DB에 적합.
- **고부하:** 컴파일, CAD, 로컬 AI, 다수 VM은 Q670 Plus.

**최고의 N150 NAS 메인보드**를 찾는다면 이 N150 클래스가 해당하지만, 6W TDP는 시스템 전체 전력이 아닙니다. NIC, RAM, 디스크, 팬, 전원도 영향을 줍니다.

## 4. 스토리지 확장: 6 SATA vs 8 SATA

- **M13-N:** 6× SATA 3.0(1 네이티브 + 5 JMB585), **SATA 핫스왑 지원**, 변환 케이블 없는 직결. 4~6베이 **6 SATA NAS 메인보드**에 최적.
- **M8:** 8× SATA 3.0(2× SFF-8643), 브레이크아웃 케이블 2개 필요.
- **Q670 Plus:** 8× 네이티브 SATA 3.0 직결.
- **C246-N:** 가장 낮은 보드 가격에 8× 네이티브 SATA 3.0. **8 SATA NAS 메인보드** 가성비 선택.

<!--THE END-->

- **M13-N:** 2× M.2 NVMe PCIe 3.0 x1, 부팅/미러/캐시용.
- **M8:** 2× M.2 2280 NVMe PCIe 3.0 x1.
- **Q670 Plus:** 3× M.2(PCIe 4.0 x4 2개 + PCIe 3.0 x4 1개)로 가장 빠름.
- **C246-N:** 3× M.2 2280 NVMe PCIe 3.0 x4. M13-N/M8보다 대역폭과 슬롯이 많고 Q670 Plus보다 저렴.

RAID/ZFS/Unraid에서 M13-N은 하드웨어 RAID 없이 소프트웨어 RAID를 사용하며 JMB585는 Linux NAS와 핫스왑을 지원합니다. C246-N의 ECC와 8 네이티브 SATA는 TrueNAS/ZFS와 8베이 Unraid에 적합하고, Q670 Plus는 빠른 NVMe 풀과 가상화, M8은 8베이 10GbE에 적합하지만 PCIe 확장이 제한적입니다.

**4~8베이 선택:** 4~6베이 저전력·저비용은 M13-N. 8베이 + 10GbE 온보드는 M8. 8베이 네이티브 SATA + ECC는 C246-N. 8베이 최고속 NVMe + 데스크톱 성능은 Q670 Plus. 8디스크가 필요하면 6 SATA M13-N을 시작점으로 삼지 마세요.

## 5. 네트워크: 2.5GbE vs 10GbE

### 2.5GbE vs 10GbE NAS: 실제 차이

- **M13-N:** 듀얼 2.5GbE. PCIe x2 슬롯에 10GbE NIC 추가 가능하지만 유일한 슬롯 사용.
- **M8:** 듀얼 2.5GbE + 온보드 10GbE로 가장 간단.
- **Q670 Plus:** 듀얼 2.5GbE(vPro). PCIe 5.0 x16으로 10G/25G NIC 가능.
- **C246-N:** 3× 2.5GbE + 1GbE vPro. PCIe 3.0 x16으로 10G/40G NIC 가능하지만 풀사이즈 슬롯 1개.

2.5GbE는 실제 약 312MB/s, 10GbE는 약 1.25GB/s. 듀얼 2.5GbE는 이중화, 관리/스토리지 분리, 링크 어그리게이션에 유용하지만 단일 클라이언트에 5GbE를 주지 않습니다. 대부분의 홈 사용자는 2.5GbE로 충분하며, 10GbE는 10G 스위치와 클라이언트, NAS 직접 영상 편집, NVMe/고속 RAID, 서버 간 백업, 다수 헤비 사용자가 있을 때 유용합니다.

M13-N의 PCIe x2는 10GbE NIC 1개에는 충분하지만 HBA와 동시 사용 불가. M8의 PCIe x1은 M.2 E Key WiFi와 공유. Q670 Plus와 C246-N은 10G NIC 또는 HBA용 x16 슬롯이 있으나 하나뿐입니다.

**M8 드라이버 참고:** CWWK는 온보드 10GbE에 FreeBSD 공식 드라이버가 없다고 명시합니다(TrueNAS CORE 관련). Linux 기반 TrueNAS SCALE, Proxmox, Unraid를 사용하고 커널·스위치 호환성을 확인하며 안정적인 10GBase-T를 위해 Cat6A/Cat7 케이블을 사용하세요.

## 6. 메모리와 확장성

- **M13-N:** 1× DDR4 SO-DIMM, 최대 32GB, 단일 채널.
- **M8:** 1× DDR5 SO-DIMM, 매뉴얼 최대 48GB, 단일 채널.
- **Q670 Plus:** 2× DDR5 U-DIMM, 최대 96GB, 듀얼 채널.
- **C246-N:** 2× DDR4 UDIMM, ECC/비ECC, 최대 64GB, 듀얼 채널.

**홈 NAS에서는 DDR4의 비용 우위가 중요합니다.** M13-N은 DDR4 SO-DIMM, C246-N은 DDR4 UDIMM으로 DDR5보다 저렴합니다. M8은 DDR5 SO-DIMM, Q670 Plus는 DDR5 U-DIMM 2개를 사용합니다. M13-N은 DDR4, 동봉 쿨러, 직결 SATA로 4~6베이 총비용을 낮춥니다. C246-N은 DDR5 가격 없이 듀얼 채널 DDR4와 ECC 옵션을 제공합니다. M8은 대역폭은 높지만 비용이 높고 단일 채널이며, Q670 Plus는 96GB 듀얼 채널로 가장 강력하지만 RAM 비용이 가장 높습니다.

**용량 권장:** 32GB면 소규모 4~6베이 NAS, Plex, 일부 컨테이너에 충분. 48GB는 M8에 여유가 있지만 리비전 확인(일부 페이지 32GB, 매뉴얼 48GB). C246-N의 64GB ECC는 TrueNAS/ZFS에 강점. Q670 Plus의 96GB 듀얼 채널은 Proxmox, 다수 VM, DB에 적합합니다.

## 7. PCIe 확장과 향후 업그레이드

M13-N은 PCIe 3.0 x4 오픈 슬롯에 x2 신호로 10GbE NIC나 간단한 SATA 카드에는 충분하지만 고대역폭 플랫폼은 아닙니다. M8은 M.2 E Key WiFi와 공유되는 PCIe x1뿐입니다. Q670 Plus는 PCIe 5.0 x16으로 가장 미래지향적입니다. C246-N은 PCIe 3.0 x16과 바이퍼케이션을 지원합니다.

**C246-N**은 호환 바이퍼케이션 어댑터와 BIOS 분할 모드로 최대 3개의 추가 NVMe를 장착하거나 10G/40G NIC, GPU를 사용할 수 있습니다. NasBoost는 [NasBoost CP4M-P NVMe 확장 카드](https://www.nasboost.com/ko/product/nasboost-cp4m-p-pcie-to-m-2-expansion-card/)와 [NasBoost CP8S-12G SAS HBA](https://www.nasboost.com/ko/product/nasboost-cp8s-12g-lsi-3008-it-mode-hba-card/)를 제공합니다. PCIe 슬롯이 하나뿐이라 한 번에 한 장만 사용할 수 있으며 NVMe 인식 수는 BIOS 분할 모드에 따라 달라집니다.

## 8. 소비전력과 24시간 운영 비용

24시간 운영에서는 대기 전력이 가장 중요합니다. M13-N(N150, 듀얼 2.5GbE, 6 SATA, DDR4)이 가장 낮을 것으로 예상되며 실측값은 테스트 후 추가합니다. M8은 10GbE, 8 SATA 회로, DDR5가 더해져 대기 전력이 더 높을 수 있습니다. Q670 Plus는 데스크톱 최상위 클래스로 T 시리즈 CPU를 권장합니다. C246-N은 CPU에 따라 다르며 35W T 시리즈는 24시간 운영 가능하지만 구형 플랫폼은 N150보다 대기 전력이 높으므로 BIOS에서 C-state와 ASPM을 활성화하세요.

**연간 kWh = 평균 전력(W) × 24 × 365 ÷ 1000**

| 평균 시스템 전력 | 연간 kWh    | 연간 비용(0.30€/kWh) |
|-----------|-----------|------------------|
| 10W       | 87.6 kWh  | 26.28€           |
| 20W       | 175.2 kWh | 52.56€           |
| 40W       | 350.4 kWh | 105.12€          |
| 60W       | 525.6 kWh | 157.68€          |
| 80W       | 700.8 kWh | 210.24€          |

24시간 운영, 디스크 포함 평균, 0.30€/kWh 가정. 실제 요금으로 대체하세요.

## 9. NAS OS 호환성

- **TrueNAS SCALE:** 네 보드 모두 적합. C246-N은 ECC와 8 네이티브 SATA로 ZFS에 유리. Q670 Plus는 최신 커널 권장. M13-N/M8은 N150 iGPU 트랜스코딩(커널 확인). Q670 Plus는 iGPU CPU 필요.
- **Unraid:** 네 보드 모두 지원. M13-N/JMB585 핫스왑, C246-N 8베이, M8은 8 SATA 전체 인식 확인, Q670 Plus는 변환 케이블 불필요.
- **OpenMediaVault:** 모두 지원. M8 10GbE 드라이버와 Q670 Plus 최신 커널 확인.
- **Proxmox VE:** Q670 Plus가 가장 강력. C246-N은 ECC/Proxmox 가성비 플랫폼. M13-N/M8은 가벼운 용도.

**참고:** Intel i226-V는 최신 Linux/Windows에서 잘 지원됩니다. M8은 UEFI 전용(GPT)이며 10GbE FreeBSD 공식 드라이버가 없습니다. C246-N vPro는 호환 CPU(i5-8500/i7-8700, Xeon E 등)가 필요하고, Q670 Plus vPro는 i5-1x500 이상 iGPU CPU(F 제외)가 필요합니다. N150은 BIOS에서 VT-d, WOL, 자동 전원 켜기, 팬 제어를 확인하세요.

## 10. DIY NAS 총 조립 비용

| 비용 항목        | NasBoost M13-N      | CWWK M8 (N150)        | CWWK Q670 Plus       | NASBOOST C246-N          |
|--------------|---------------------|-----------------------|----------------------|--------------------------|
| **메인보드**     | **248.98 US$**      | **340.62 US$**        | **248.38 US$**       | **158.98 US$**           |
| **CPU**      | N150 온보드            | N150 온보드              | LGA1700 CPU 별매       | LGA1151 CPU 별매           |
| **쿨러**       | 포함                  | 동봉 확인                 | 별매                   | 별매                       |
| **메모리**      | 1× DDR4 SO-DIMM 최저가 | 1× DDR5 SO-DIMM 높은 비용 | 2× DDR5 U-DIMM 최고 비용 | 2× DDR4 UDIMM ECC 선택, 저렴 |
| **SATA 케이블** | 직결, 변환 불필요          | SFF-8643×2 필요         | 직결                   | 직결                       |
| **10GbE**    | 필요시 NIC 추가          | 온보드 10GbE             | 필요시 NIC 추가           | 필요시 NIC 추가, x16 여유       |
| **전원**       | 표준 ATX              | ATX, 리비전 확인           | ATX 24+8, 8디스크 500W+ | ATX 24+4                 |
| **비용 위치**    | 4~6베이 저전력 최저        | 보드+DDR5+케이블로 높음       | 8베이 고성능 최고           | 8베이 ECC 가성비              |

- **M13-N:** 248.98 US$ + 동봉 쿨러 + 저렴한 DDR4 + 변환 케이블 없음으로 4~6베이 총비용 최적.
- **M8:** 340.62 US$ + DDR5 + SFF-8643 케이블. 8베이와 10GbE 온보드가 필수일 때 가치 있음.
- **Q670 Plus:** 248.38 US$는 M13-N에 가깝지만 CPU, 쿨러, DDR5 U-DIMM 2개, 큰 전원으로 총액이 크게 높아짐. 성능·확장 지향.
- **C246-N:** 158.98 US$ + CPU/쿨러, 저렴한 DDR4와 ECC 옵션으로 8베이 ECC 가성비 우수. CP2M/CP4M은 선택 사항.

10GbE 스위치, Cat6A/Cat7 케이블, HBA, 드라이브 트레이, 3~5년 전기요금도 고려하세요.

## 11. 어떤 NAS 메인보드를 선택할까?

### 저전력·저총비용 홈 NAS

**NasBoost M13-N** — N150, 6 SATA 핫스왑, 듀얼 2.5GbE, DDR4 SO-DIMM, 동봉 쿨러, 17×17cm Mini-ITX. TrueNAS SCALE, Unraid, OMV의 4~6베이에 적합.

### 8베이 NAS

**C246-N**은 8 네이티브 SATA, ECC, 가성비. **M8 (N150)**은 8베이 + 10GbE 온보드 + 저전력. **Q670 Plus**는 최고속 NVMe와 데스크톱 성능. M13-N은 8베이에 부적합.

### 10GbE

**M8**이 온보드 10GbE로 가장 간단. 6베이 케이스에 10GbE만 원하면 **M13-N + 10GbE NIC**. ECC와 8 네이티브 SATA로 10G/40G는 **C246-N**. 10G/25G + 데스크톱 성능은 **Q670 Plus**.

### 가상화·홈랩

**Q670 Plus**가 Proxmox와 다수 VM에 최적. **C246-N**은 64GB 듀얼 DDR4, ECC, PCIe x16으로 가성비 좋음. M13-N/M8은 가벼운 Docker와 소수 VM용.

### 장기 확장성

**Q670 Plus**: CPU 선택, 96GB RAM, M.2 3개, PCIe 5.0 x16. **C246-N**: 8 네이티브 SATA, M.2×3, ECC, PCIe x16 바이퍼케이션을 저렴하게. M13-N은 6 SATA/32GB/x2 슬롯 1개, M8은 8 SATA + 10GbE 특화.

## 12. 최종 결론

- **NasBoost M13-N:** 저전력·저총비용·6베이 듀얼 2.5GbE의 균형. 장점: 248.98 US$, 저렴한 DDR4, 동봉 쿨러, SATA 핫스왑, 팬 헤더 3개, 115X 호환. 단점: 6 SATA 중 5개 JMB585, 32GB 단일 채널, M.2 PCIe 3.0 x1, PCIe x2 슬롯 1개, 10GbE 없음.
- **CWWK M8 (N150):** 8베이 + 10GbE + 저전력 조합. 장점: 10GbE 온보드, 듀얼 2.5GbE, 8 SATA. 단점: 340.62 US$, DDR5 비용, SFF-8643 케이블, PCIe x1 공유, FreeBSD 10GbE 드라이버 없음.
- **CWWK Q670 Plus:** 최고 성능과 확장성. 장점: 248.38 US$, 8 네이티브 SATA, M.2 3개, DDR5 듀얼 최대 96GB, PCIe 5.0 x16, vPro. 단점: CPU·쿨러·DDR5 필요, 높은 총비용과 전력, 팬 헤더 2개.
- **NASBOOST C246-N:** 8베이/ECC/확장 가성비. 장점: 158.98 US$, 8 네이티브 SATA, M.2 PCIe 3.0 x4 3개, DDR4 ECC 최대 64GB, 3× 2.5GbE + vPro 1GbE, PCIe 3.0 x16 바이퍼케이션, 팬 헤더 3개. 단점: CPU·쿨러 별매, 구형 LGA1151, 전력 CPU 의존, PCIe 슬롯 1개, NVMe 확장 BIOS 의존.

저전력 6베이 홈 NAS는 M13-N, 8베이 10GbE는 M8, 8베이 ECC 가성비는 C246-N, 최고 성능과 확장은 Q670 Plus가 기준입니다. **최고의 DIY NAS 메인보드**는 디스크 수, 네트워크, ECC 요구, 소프트웨어, 예산에 맞는 제품입니다. 워크로드별 선택은 [워크로드별 NAS 메인보드 선택 가이드](https://www.nasboost.com/ko/how-to-choose-a-nas-motherboard-by-workload-5-scenarios/)를 참고하세요.
